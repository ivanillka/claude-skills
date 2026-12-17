# claude-skills

Portable Agent Skills for coding pipelines that care about **CI minutes and token cost**.

## Skills

### `cursor-cost-saving`

Batch related coding prompts into a single PR to cut CI runs and token spend. Covers the
prompt-runner + Cursor loop, the batching rule, cost levers, fail-closed CI with an infra-flake
escape hatch, worktree-safe prompt boilerplate, and idempotency hashing for re-imports.

- **When it helps:** you drive an agent-coding pipeline (prompt-runner + Cursor, or any
  worktree + gates + CI + review loop) and want fewer CI runs and less rework.
- **Structure:** `skills/cursor-cost-saving/SKILL.md` (single file, no runtime deps).

## Install

### Claude Code / Cursor (skill at repo root or `skills/`)

```bash
npx skills add ivanillka/claude-skills --skill cursor-cost-saving
```

or copy it manually:

```bash
mkdir -p ~/.claude/skills
cp -R skills/cursor-cost-saving ~/.claude/skills/
```

### Register this repo as a plugin marketplace

```bash
claude plugin marketplace add ivanillka/claude-skills
```

## Spec compliance

Each `SKILL.md` follows the Agent Skills specification: `name` (lowercase/hyphens, ≤64) and
`description` (what + when, ≤1024) are required; `license`, `compatibility`, `metadata`, and
`allowed-tools` are optional. Skills are self-contained folders; scripts and references go in
`scripts/` and `references/` when a skill grows past a single file.

## License

MIT — see [LICENSE](LICENSE).
