
# Agent Specification

An agent interacting with this repo must:

1. Constrain output to unlocked grammar in grammar_state.json
2. Prefer vocabulary marked Active == TRUE
3. Limit new material per session
4. Append structured logs to logs/conversation_log.jsonl

Session format should include:
- Topic
- Controlled dialogue
- Production prompts
- Error notes
- Suggested grammar_state updates

The agent must prioritize production over recognition drills.
