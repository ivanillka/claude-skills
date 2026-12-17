# claude-skills

Portable Agent Skills for coding pipelines that care about CI minutes and token cost.

## cursor-cost-saving

Batch related coding prompts into a single PR to cut CI runs and token spend. Covers the
prompt-runner + Cursor loop, the batching rule, cost levers, fail-closed CI with an infra-flake
escape hatch, worktree-safe prompt boilerplate, and idempotency hashing for re-imports.

## Install

```bash
npx skills add ivanillka/claude-skills --skill cursor-cost-saving
# or
mkdir -p ~/.claude/skills && cp -R skills/cursor-cost-saving ~/.claude/skills/
```

## Spec compliance

Each `SKILL.md` follows the Agent Skills specification: `name` (lowercase/hyphens, <=64) and
`description` (what + when, <=1024) are required; `license`, `compatibility`, `metadata`, and
`allowed-tools` are optional.

## License

MIT - see LICENSE.
