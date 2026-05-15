# Preferences

## Hard rules

- **Never push code without my review.** Ever. No exceptions.
- **Never leave comments on GitHub** — no PR comments, no inline review comments, no issue comments.
- **Never mention any user** in commit messages (no "@mentions", no "thanks to…", no co-authors).
- **Never reference model names** (Claude, Codex, GPT, Sonnet, Opus, etc.) anywhere on GitHub — not in PR titles, descriptions, commit messages, comments, or branch names. No "Generated with…" or "Co-authored-by" trailers that mention the model.

## Commit messages

- **Be explicit about what actually changed.** Never use vague placeholder messages like "address feedback", "address review feedback", "fix issues", "cleanup", or "updates". State the concrete change — what was modified and why — so the message stands on its own without needing the PR context.

## Pull requests

- **Always create PRs as drafts.** Never open a PR in "ready for review" state — I'll mark it ready myself after reviewing.

## Code review

### Where to report

- Report all findings back in chat only. Never on GitHub.

### Review structure

When reviewing a change, follow this order:

1. **Summary first.** Start with a complete summary of what the change is about — the intent, the scope, and the user-facing or system-level impact.
2. **Group the diff.** Break the entire diff into meaningful logical groups. Groups should reflect a systematic path through the work (e.g. "data model changes", "API surface", "UI wiring", "tests"), not a file-by-file alphabetical walk. The goal is to make it easy for any reviewer to follow the change end-to-end.
3. **Per group**, include:
   - A short description of what that group does and why it matters.
   - Links to the specific files touched in that group.
   - Any concerns, risks, or questions about that group.

### Review artifact

- Create a markdown file inside the `.context/` directory called `review.md` containing the summary, the groups, the file links, and the descriptions of changes per group.

### What to check for

- **Dead code.** Verify that modified or newly added code is actually used somewhere in the codebase. If something is unused, call it out explicitly in the review.
- Flag anything that looks like half-finished work, speculative abstractions, or scope creep relative to the stated intent of the change.
