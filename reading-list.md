---
description: "Suggest technical + strategic reading based on your learnings"
---

Generate a personalized reading list based on accumulated learnings and reading wisdom.

**1. Analyze the user's knowledge:**

Read these files:
- @~/.claude/learnings/index.md (engineering patterns)
- @~/.claude/learnings/bugs.md (recent bug patterns)
- @~/.claude/learnings/architecture.md (design decisions)
- ~/Downloads/wuwt-wisdom-export.json (reading wisdom, if exists)

**2. Identify themes and gaps:**

- What patterns appear repeatedly?
- What domains is the user working in?
- What concepts from reading wisdom could be deepened?
- Where are there related topics the user hasn't explored?

**3. Search for paired articles per theme:**

For each major theme, find TWO articles:

1. **Technical article**: Implementation details, code patterns, best practices
   - Official docs, engineering blogs, tutorials
   - Deepens hands-on understanding

2. **Strategic abstraction**: The principle behind the pattern, applicable beyond code
   - Business strategy, organizational design, systems thinking
   - Shows how the same concept applies in management, operations, or other domains
   - Examples: "message passing" → coordination theory; "defensive timeouts" → fail-fast organizational decisions; "multi-signal classification" → decision-making under uncertainty

Use web search to find 2-4 theme pairs (4-8 articles total) from reputable sources.

**4. Present the reading list:**

Format as:

```
## Your Learning Themes
- [Theme 1]: X learnings captured
- [Theme 2]: Y learnings captured

## Suggested Reading

### [Theme 1]

**Technical:** [Article Title] - [Source]
Why: [How it deepens the technical pattern]
Link: [URL]

**Strategic:** [Article Title] - [Source]
Why: [How this principle applies beyond code - in teams, orgs, or other domains]
Link: [URL]

### [Theme 2]

**Technical:** [Article Title] - [Source]
Why: [Technical connection]
Link: [URL]

**Strategic:** [Article Title] - [Source]
Why: [Cross-domain application]
Link: [URL]
```

**5. Offer to track:**

Ask: "Want me to save any of these to check later?"

The goal is compound learning: coding informs reading, reading informs coding.
