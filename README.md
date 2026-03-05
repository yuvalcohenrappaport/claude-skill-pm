# PM — Product Manager Co-Pilot

A Claude Code skill for discovery-first product thinking, inspired by Marty Cagan's "Inspired."

## What it does

Guides you through **Product Discovery** before jumping into delivery. Evaluates ideas through the Four Risks framework, runs interactive discovery interviews, and generates professional PM documents.

## Actions

| Command | Description |
|---------|-------------|
| `/PM [idea]` | Full discovery flow (default) |
| `/PM assess [topic]` | Generate Opportunity Assessment |
| `/PM letter [topic]` | Generate Customer Letter |
| `/PM storymap [topic]` | Generate Story Map |
| `/PM canvas [topic]` | Generate Startup Canvas |
| `/PM prioritize` | Prioritize backlog (RICE/MoSCoW) |
| `/PM roadmap` | Now/Next/Later roadmap |
| `/PM status` | Dashboard summary |

## Install

Copy `PM.md` to `~/.claude/commands/PM.md`:

```bash
mkdir -p ~/.claude/commands
cp PM.md ~/.claude/commands/PM.md
```

## License

MIT
