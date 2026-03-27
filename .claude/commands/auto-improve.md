---
name: auto-improve
description: Layer 1 — binary assertion 기반 구조 검증 루프. Generator-Evaluator 분리.
allowed-tools:
  - Agent
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
---

# /auto-improve — Structure Verification Loop

Binary assertions로 대상 .md 파일의 구조적 완성도를 자동 개선한다.
Generator(prompt-tuner)와 Evaluator(prompt-evaluator)가 분리되어 동작한다.

## Usage

```
/auto-improve <target-path>
/auto-improve <target-path> --gen-eval-only
/auto-improve <target-path> --max-loops 30
/auto-improve <target-path> --dry-run
```

## Argument Parsing

Parse `$ARGUMENTS`:

1. **First argument** = `target_path` (required)
   - Directory: look for SKILL.md inside
   - File: use directly (.md file)
   - No path: use current directory's SKILL.md

2. **Option flags**:
   - `--gen-eval-only`: generate eval.json only, don't run loop
   - `--max-loops N`: max iterations (default: 20)
   - `--dry-run`: score only, no git commit/rollback

## Execution Flow

### 1. Path Validation

```
Resolve target_path:
  - Directory → find SKILL.md or main .md file
  - File → verify it exists and is .md
  - Create eval/ directory if missing
```

### 2. eval.json Check

Check for `<target_dir>/eval/eval.json`.

**If missing**: Auto-generate by analyzing the target .md.

Analysis categories for **skills**:
- Structure: required sections, heading hierarchy
- Trigger: activation conditions, input format
- Workflow: step-by-step process, branching, output format
- Rules: constraints, Do NOT items
- Completeness: examples, code blocks, edge cases

Analysis categories for **agents**:
- Structure: required sections, frontmatter
- Role definition: persona clarity, expertise scope
- Instruction specificity: vague vs concrete directives
- Constraints: forbidden patterns, boundaries
- Context handling: project-specific branching, memory references

Generate 15-25 assertions across categories.

Save to `<target_dir>/eval/eval.json`.

If `--gen-eval-only`, stop here.

### 3. Git Status Check

If not `--dry-run`:
- Verify target_path is inside a git repository
- Warn if uncommitted changes exist

### 4. Initial Scoring

Run **prompt-evaluator** agent:
```
Agent: prompt-evaluator
  target_path: <resolved path>
  mode: "autoimprove"
  eval_path: <eval.json path>
```

Record initial score.

### 5. Improvement Loop

For each iteration (up to max_loops):

**a. Run prompt-tuner (Generator):**
```
Agent: prompt-tuner
  target_path: <resolved path>
  eval_report: <evaluator's last report>
  mode: "autoimprove"
  improve_log: <improve-log.md path>
```

**b. Run prompt-evaluator (Evaluator):**
```
Agent: prompt-evaluator
  target_path: <resolved path>
  mode: "autoimprove"
  eval_path: <eval.json path>
```

**c. Compare scores:**
- Score improved → `git add <target> && git commit -m "autoimprove: <prev>% → <new>% (iter <N>)"`
- Score same or worse → `git checkout -- <target>`

**d. Record in improve-log.md:**
```markdown
### Iteration <N>
- Score: <prev>% → <new>%
- Action: COMMIT | ROLLBACK
- Changed/Attempted: <one-line from tuner report>
```

**e. Check termination:**
- Score 100% → done
- `pass_threshold` reached → done
- 5 consecutive rollbacks → plateau, done
- max_loops reached → done

### 6. Summary

```
AutoImprove Complete: <target name>
  Initial Score: <X>%
  Final Score: <Y>%
  Iterations: <N> (commits: <C> / rollbacks: <R>)
  Log: <improve-log.md path>
```

## eval.json Format

```json
{
  "target_name": "<name>",
  "target_path": "<relative path to .md>",
  "target_type": "skill | agent | document",
  "layer1": {
    "pass_threshold": 90,
    "tests": [
      {
        "id": "struct-01",
        "description": "Test group description",
        "assertions": [
          "Binary assertion that can be TRUE or FALSE"
        ]
      }
    ]
  }
}
```

## Rules

1. **Generator and Evaluator are always separate agents** — never evaluate in the same context as modification
2. **Evaluator runs blind** — does not see what the tuner changed, only sees the current file state
3. **One change per iteration** — atomic modifications only
4. **eval.json is immutable** — never modify test criteria during the loop
5. **No human prompts during loop** — fully autonomous
6. **improve-log.md always up to date** — every iteration recorded
