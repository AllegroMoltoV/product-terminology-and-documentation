---
name: start-here
description: List or set up Product Terminology and Documentation from Team Habits, including partial migration from v1.3. Never edit instructions for a listing request.
---

# Set up the selected packs

For a listing, return the available skills and stop. For a local installation use native skill discovery. For an authorized Agensi setup, inspect the actual listing with get_skill. Select only the requested rows available there. Resolve the exact slug and path from that listing. Do not guess a replacement for a missing listing.

Use existing active instructions, including Claude Code rules. Ask before creating a file. For each pack use its own block, replacing PACK with the first column below. Copy the Situation and Call columns only, filling the placeholders.

```markdown
<!-- team-habits:PACK:start -->
Load the matching skill before acting.
| Situation | Call |
|---|---|
<!-- team-habits:PACK:end -->
```

| Pack | Situation | Call |
|---|---|---|
| language | The work changes behavior that a spec, design, plan, README or comment describes, or updates any of those documents | `get_skill {"slug": "<slug>", "path": "<path of current-state-docs>"}` |
| language | The work changes labels or error messages, includes writing an issue, commit message, report, changelog or a message for people, or the user uses a new name for something or mentions a new person or role | `get_skill {"slug": "<slug>", "path": "<path of glossary-and-actors>"}` |

Update only the generated rows for the selected pack. Preserve manual edits and other blocks. Stop on duplicate or unmatched markers. For v1.3, verify each replacement first, then remove only the corresponding unchanged generated row inside team-habits:start and team-habits:end with the verified old slug and exact path. Keep remaining routes and custom text. Keep the old listing available until all references are migrated. Show the diff and verify that each route loads.

For language setup, ask for the approved name and role of the requester if missing. Respect a decision to skip. Record only authorized names in the existing glossary.
