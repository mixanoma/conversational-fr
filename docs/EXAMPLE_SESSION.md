
# Example Session (Phase 1)

Topic: Daily Routine

Agent generates:
- Short dialogue using present tense only
- 5 production prompts
- 1 connector introduction

User responds in French.

Agent logs:
{
  "date": "YYYY-MM-DD",
  "topic": "daily routine",
  "verbs_used": ["être", "aller"],
  "errors_observed": ["verb agreement"],
  "new_material": ["parce que"],
  "suggested_updates": {"negation_ne_pas": true}
}

Session appended to logs/conversation_log.jsonl
