# Claude Code Reading List Skill

A Claude Code slash command that generates personalized technical + strategic reading recommendations based on your recent work and accumulated engineering learnings.

## What It Does

When you run `/reading-list`, Claude Code:

1. **Reviews your recent context** - what you've been building, debugging, and discussing in the current session (highest priority)
2. **Reads your learnings** from `~/.claude/learnings/` (bug patterns, architecture decisions, code review insights)
3. **Identifies themes** - what you're actively working on, what patterns recur, where there are gaps
4. **Searches for paired articles** per theme:
   - **Technical**: Implementation details, code patterns, best practices
   - **Strategic**: The same principle abstracted beyond code - applied to management, organizational design, or systems thinking
5. **Saves a styled HTML reading list** to `~/Downloads/reading-list.html`

The idea: a lesson learned debugging Chrome extensions should inform how you think about coordination problems everywhere. Technical depth paired with strategic abstraction compounds your learning across domains.

## Example Output

The skill generates a standalone HTML file with purple/indigo gradient styling, theme pills, and article cards with linked titles:

![Reading list example](https://img.shields.io/badge/output-styled_HTML-7c3aed?style=flat-square)

Each article card includes:
- **Type badge** (Technical or Strategic)
- **Linked title** to the source
- **Source and date**
- **Why** - how it connects to your specific learnings

## Installation

Copy `reading-list.md` into your Claude Code commands directory:

```bash
# For personal use (available in all projects)
cp reading-list.md ~/.claude/commands/reading-list.md

# For a specific project (available to all contributors)
cp reading-list.md .claude/commands/reading-list.md
```

Then run `/reading-list` in Claude Code.

## Prerequisites

This skill reads from a learnings directory at `~/.claude/learnings/`. It expects:

- `index.md` - overview of engineering patterns
- `bugs.md` - bug fix patterns
- `architecture.md` - architecture decisions

If these don't exist yet, the skill will still work but will have less context to draw from. You can start with empty files and build them up over time as you capture learnings.

## Part Of

This skill is one piece of a compound engineering workflow where coding informs reading, and reading informs coding. The `/capture` command saves new learnings; `/reading-list` turns those learnings into further study.

## License

MIT
