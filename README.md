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
4. **Presents a reading list** organized by theme

The idea: a lesson learned debugging Chrome extensions should inform how you think about coordination problems everywhere. Technical depth paired with strategic abstraction compounds your learning across domains.

## Example Output

```
## Your Learning Themes
- Message passing & cross-context communication: 5 learnings captured
- Defensive timeouts & fail-fast patterns: 3 learnings captured

## Suggested Reading

### Message Passing & Cross-Context Communication

**Technical:** [Chrome Extension Message Passing Architecture](https://developer.chrome.com/docs/extensions/develop/concepts/messaging) - Chrome Developers
Why: Deepens understanding of content script isolation patterns you've encountered

**Strategic:** [Coordination in Distributed Teams](https://hbr.org/example) - Harvard Business Review
Why: Message bridges in code mirror coordination protocols in organizations -
     same pattern, different domain
```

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
