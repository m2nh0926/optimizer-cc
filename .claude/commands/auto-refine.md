---
name: auto-refine
description: Layer 2 — 레퍼런스 기반 품질 고도화 루프. rubric을 레퍼런스에서 자동 생성.
allowed-tools:
  - Agent
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
---

# /auto-refine — Reference-Based Quality Refinement

레퍼런스 파일들에서 품질 패턴을 추출하여 rubric을 자동 생성하고,
대상 .md 파일을 레퍼런스 수준으로 끌어올린다.

## Usage

```
/auto-refine <target-path> --refs <refs-directory>
/auto-refine <target-path> --refs <refs-directory> --max-loops 20
/auto-refine <target-path> --refs <refs-directory> --dry-run
/auto-refine <target-path> --refs <refs-directory> --regenerate-rubric
```

## Argument Parsing

Parse `$ARGUMENTS`:

1. **First argument** = `target_path` (required)
   - Same resolution as /autoimprove

2. **`--refs`** = refs directory path (required)
   - Directory containing reference files
   - At least 1 reference file required

3. **Option flags**:
   - `--max-loops N`: max iterations (default: 15)
   - `--dry-run`: score only, no git commit/rollback
   - `--regenerate-rubric`: force re-generate rubric.json even if it exists

## Reference Files

References can be **any format**:

- `.md` files: past good outputs, well-written prompts, style guides
- Anti-pattern files: examples of what NOT to do (filename should contain "anti" or "bad")
- Any text file that represents quality patterns

The Evaluator analyzes all refs to extract quality dimensions and few-shot anchors.

## Execution Flow

### 1. Path Validation

Resolve target_path. Verify refs directory exists and contains at least 1 file.

### 2. Rubric Generation

Check for `<target_dir>/eval/rubric.json`.

**If missing (or --regenerate-rubric):**

Run **prompt-evaluator** in rubric generation mode:
```
Agent: prompt-evaluator
  mode: "autorefine"
  refs_path: <refs directory>
  task: "generate_rubric"
```

The Evaluator:
1. Reads all reference files
2. Identifies quality patterns and anti-patterns
3. Extracts dimensions (categories of quality)
4. Creates few-shot anchors from reference content
5. Saves rubric.json

### 3. Git Status Check

Same as /autoimprove.

### 4. Initial Scoring

Run **prompt-evaluator**:
```
Agent: prompt-evaluator
  target_path: <resolved path>
  mode: "autorefine"
  rubric_path: <rubric.json path>
  refs_path: <refs directory>
```

Record initial score per dimension and weighted total.

### 5. Improvement Loop

For each iteration:

**a. Run prompt-tuner (Generator):**
```
Agent: prompt-tuner
  target_path: <resolved path>
  eval_report: <evaluator's dimension scores + suggestions>
  mode: "autorefine"
  improve_log: <improve-log.md path>
```

Tuner targets the **lowest-scoring dimension** (weighted).

**b. Run prompt-evaluator (Evaluator):**
```
Agent: prompt-evaluator
  target_path: <resolved path>
  mode: "autorefine"
  rubric_path: <rubric.json path>
  refs_path: <refs directory>
```

**c. Compare weighted scores:**
- Improved → git commit
- Same/worse → git rollback

**d. Record in improve-log.md:**
```markdown
### Iteration <N>
- Weighted Score: <prev>% → <new>%
- Dimension Targeted: <dimension name> (<prev score> → <new score>)
- Action: COMMIT | ROLLBACK
- Changed/Attempted: <one-line from tuner report>
```

**e. Pivot logic:**
- 3 consecutive rollbacks on same dimension → switch to different dimension
- 3 consecutive rollbacks on different dimensions → try restructure strategy
- 5 total consecutive rollbacks → plateau, stop

### 6. Summary

```
AutoRefine Complete: <target name>
  References: <N> files in <refs path>
  Rubric: <N> dimensions
  Initial Score: <X>%
  Final Score: <Y>%
  Iterations: <N> (commits: <C> / rollbacks: <R>)
  Dimension Breakdown:
    <dim1>: <initial> → <final>
    <dim2>: <initial> → <final>
  Log: <improve-log.md path>
```

## rubric.json Format

```json
{
  "generated_from": ["ref-file-1.md", "ref-file-2.md"],
  "generated_at": "<ISO 8601>",
  "pass_threshold": 75,
  "dimensions": [
    {
      "name": "dimension_name",
      "weight": 1-3,
      "description": "What this dimension measures",
      "anchors": {
        "low": "Example of poor quality (score ~3)",
        "mid": "Example of acceptable quality (score ~5)",
        "high": "Example of excellent quality (score ~8)"
      }
    }
  ]
}
```

## Rules

1. **Generator-Evaluator separation** — same as /autoimprove
2. **References are immutable** — never modify files in refs/
3. **rubric.json is immutable during loop** — regenerate only with --regenerate-rubric
4. **Rubric comes from references** — never hand-write rubric dimensions
5. **Anti-pattern files are negative examples** — used to define "low" anchors
6. **No human prompts during loop** — fully autonomous
