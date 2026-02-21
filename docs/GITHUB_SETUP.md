# Quick start (GitHub)

## Create repo (GitHub UI)
1. Create a new repository (e.g., `french-language-engine`)
2. Clone it locally
3. Copy this folder’s contents into the repo root
4. Commit + push

## Recommended .gitignore
- ignore OS noise:
  - `.DS_Store`
  - `Thumbs.db`

## Suggested workflow
- Treat CSVs + grammar_state.json as canonical.
- Append session entries to `logs/conversation_log.jsonl` (never rewrite history).
