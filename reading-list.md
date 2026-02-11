---
description: "Suggest technical + strategic reading based on your learnings and recent work"
---

Generate a personalized reading list based on what the user is working on right now AND their accumulated learnings.

**1. Analyze the user's knowledge from two sources:**

**Recent context (highest priority):** Review the current conversation for:
- What problems they've been solving
- What technologies and patterns they've been working with
- What bugs they just fixed or features they just built
- What questions or uncertainties came up

**Accumulated learnings:** Read these files:
- @~/.claude/learnings/index.md (engineering patterns)
- @~/.claude/learnings/bugs.md (recent bug patterns)
- @~/.claude/learnings/architecture.md (design decisions)
- ~/Downloads/wuwt-wisdom-export.json (reading wisdom, if exists)

**2. Identify themes and gaps:**

- What is the user actively working on right now? (prioritize this)
- What patterns appear repeatedly across learnings?
- What domains is the user working in?
- What concepts from reading wisdom could be deepened?
- Where are there related topics the user hasn't explored?
- What did they just encounter that they could learn more deeply about?

**3. Search for paired articles per theme:**

For each major theme, find TWO articles:

1. **Technical article**: Implementation details, code patterns, best practices
   - Official docs, engineering blogs, tutorials
   - Deepens hands-on understanding

2. **Strategic abstraction**: The principle behind the pattern, applicable beyond code
   - Business strategy, organizational design, systems thinking
   - Shows how the same concept applies in management, operations, or other domains
   - Examples: "message passing" → coordination theory; "defensive timeouts" → fail-fast organizational decisions; "multi-signal classification" → decision-making under uncertainty

Use web search to find 2-4 theme pairs (4-8 articles total) from reputable sources. Every recommendation MUST include a working URL — use markdown link format `[Title](url)`.

**IMPORTANT:** Use WebSearch ONLY — do NOT fetch or download article pages. Base your recommendations and descriptions on search result snippets alone. This keeps token usage low and avoids unnecessary permissions.

**4. Present the reading list:**

Format as:

```
## Your Learning Themes
- [Theme 1]: X learnings captured
- [Theme 2]: Y learnings captured

## Suggested Reading

### [Theme 1]

**Technical:** [Article Title](https://actual-url.com) - [Source]
Why: [How it deepens the technical pattern]

**Strategic:** [Article Title](https://actual-url.com) - [Source]
Why: [How this principle applies beyond code - in teams, orgs, or other domains]

### [Theme 2]

**Technical:** [Article Title](https://actual-url.com) - [Source]
Why: [Technical connection]

**Strategic:** [Article Title](https://actual-url.com) - [Source]
Why: [Cross-domain application]
```

**5. Save as HTML:**

Write the reading list to `~/Downloads/reading-list.html` as a styled standalone HTML page:
- Light purple/indigo gradient background (`#f5f3ff` → `#ede9fe` → `#e0e7ff`)
- White cards with hover shadows, 720px max-width centered
- Gradient heading text (`#7c3aed` → `#4f46e5`)
- Theme pills across the top
- Each article as a card with type badge (purple for Technical, amber for Strategic), linked title, source, and "Why" explanation
- Use `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif` font stack
- All CSS inline in a `<style>` block, no external dependencies
- Include today's date in the header

**6. Offer to track:**

Ask: "Want me to save any of these to check later?"

The goal is compound learning: coding informs reading, reading informs coding.
