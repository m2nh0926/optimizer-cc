# optimizer-cc

Auto-optimize AI agent and skill prompts for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

A 2-layer system that automatically improves `.md` prompt files using **Generator-Evaluator separation** — inspired by Anthropic's [Harness Design for Long-Running Apps](https://www.anthropic.com/engineering/harness-design-long-running-apps).

## What It Does

| Command | Layer | What It Checks | How |
|---------|-------|----------------|-----|
| `/auto-improve` | 1 | Structure & completeness | Binary assertions (eval.json) |
| `/auto-refine` | 2 | Quality & depth | Reference-based rubric (auto-generated) |

Both commands use **separate Generator and Evaluator agents** — the Evaluator never sees what the Generator changed, preventing self-evaluation bias.

### Works on any `.md` file

- **Skills** (SKILL.md) — slash command definitions
- **Agents** (.md) — agent prompt files
- **Documents** — any structured markdown

## How It Works

### `/auto-improve` — Structure Verification

```
/auto-improve path/to/SKILL.md
```

1. Reads the target `.md` + `eval.json` (auto-generated if missing)
2. **Evaluator** scores binary assertions (PASS/FAIL)
3. **Generator** fixes the highest-impact failure (one atomic change)
4. **Evaluator** re-scores blindly
5. Score improved → `git commit` / Not improved → `git rollback`
6. Repeat until threshold or max loops

### `/auto-refine` — Reference-Based Quality

```
/auto-refine path/to/agent.md --refs path/to/refs/
```

1. **Evaluator** reads all reference files → auto-generates a rubric with few-shot anchors
2. **Evaluator** scores the target against the rubric
3. **Generator** improves the lowest-scoring dimension
4. **Evaluator** re-scores blindly
5. Commit or rollback
6. Repeat

References can be anything — past good outputs, well-written prompts, style guides, anti-patterns.

## Install

```bash
# Clone
git clone https://github.com/m2nh0926/optimizer-cc.git

# Symlink agents to your Claude Code config
ln -s "$(pwd)/optimizer-cc/.claude/agents/prompt-tuner.md" ~/.claude/agents/
ln -s "$(pwd)/optimizer-cc/.claude/agents/prompt-evaluator.md" ~/.claude/agents/

# Symlink commands
ln -s "$(pwd)/optimizer-cc/.claude/commands/auto-improve.md" ~/.claude/commands/
ln -s "$(pwd)/optimizer-cc/.claude/commands/auto-refine.md" ~/.claude/commands/
```

## Quick Start

### Improve a skill

```bash
# In a Claude Code session:
/auto-improve ~/.claude/skills/my-skill

# Generate eval.json only (inspect before running loop)
/auto-improve ~/.claude/skills/my-skill --gen-eval-only

# Dry run (score without modifying)
/auto-improve ~/.claude/skills/my-skill --dry-run
```

### Refine with references

```bash
# Prepare references
mkdir -p ~/.claude/skills/my-skill/refs
cp good-output-example.md ~/.claude/skills/my-skill/refs/
cp style-guide.md ~/.claude/skills/my-skill/refs/

# Run refinement
/auto-refine ~/.claude/skills/my-skill --refs refs/
```

### Improve an agent prompt

```bash
/auto-improve ~/.claude/agents/my-agent.md
/auto-refine ~/.claude/agents/my-agent.md --refs refs/
```

## Options

| Flag | Command | Description |
|------|---------|-------------|
| `--max-loops N` | both | Max iterations (default: 20 for improve, 15 for refine) |
| `--dry-run` | both | Score only, no git changes |
| `--gen-eval-only` | auto-improve | Generate eval.json and stop |
| `--regenerate-rubric` | auto-refine | Force rubric regeneration |

## Project Structure

```
optimizer-cc/
├── .claude/
│   ├── agents/
│   │   ├── prompt-tuner.md        # Generator — modifies target
│   │   └── prompt-evaluator.md    # Evaluator — scores target
│   └── commands/
│       ├── auto-improve.md        # /auto-improve command
│       └── auto-refine.md         # /auto-refine command
├── docs/
│   └── architecture.md            # Full system design
├── eval/
│   ├── schema.json                # eval.json schema
│   └── examples/                  # Example eval.json files
├── examples/
│   └── example-skill/             # Test skill with eval
└── README.md
```

## Pipeline: Skill & Agent Creation

The optimization commands can be composed into a creation pipeline:

```
Requirements → Generate → /auto-improve → /auto-refine → Done
```

When creating new skills or agents, run `/auto-improve` first (structure), then `/auto-refine` with similar existing skills/agents as references (quality).

## Design Principles

- **Generator-Evaluator separation** — self-evaluation has positive bias; always use separate agents
- **Atomic changes** — one modification per iteration for clear cause-effect
- **Strategic pivot** — if stuck (3+ rollbacks), change approach entirely
- **References over rules** — few-shot examples from real outputs beat hand-written rubrics
- **Model-aware** — harness components encode assumptions about model limits; re-evaluate on upgrades

## Acknowledgments

- Architecture inspired by Anthropic's [Harness Design for Long-Running Apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- Improvement loop pattern from Karpathy's autoresearch concept
- Evolved from [autoimprove-cc](https://github.com/VoidLight00/autoimprove-cc)

## License

MIT
