# Conversational-FR  
### Building French Fluency with AI + Structured Memory

This repository documents a public experiment:

> Can conversational fluency be accelerated by combining AI voice sessions with version-controlled learning state?

Instead of treating language practice as disposable chat history, this project treats it as a **stateful system**.

---

## 🎯 Goal

Reach confident conversational French (A1 → B2) using:

- Short focused voice sessions  
- Structured correction loops  
- Persistent grammar state  
- Immutable session logs  
- Git as long-term memory  

This is not just language learning.

It is an experiment in **human-AI co-learning architecture**.

---

## 🧠 Core Idea

ChatGPT provides short-term conversational memory.  
GitHub provides long-term structured memory.

Each session works like this:

1. Start with a small “bootstrap” summary of current level and focus.
2. Practice conversational French (10–20 minutes).
3. End the session with structured YAML output:
   - New vocabulary
   - Error patterns
   - Corrections
   - Next session focus
   - Level estimate
   - Confidence level
4. Commit the log.
5. Update `grammar_state.yaml` if needed.

**Short-term memory → Voice session**  
**Long-term memory → Repo**  
**Progress dashboard → grammar_state.yaml**  
**History → logs/**  

---

## 📂 Repository Architecture
```
/state/
grammar_state.yaml
session_bootstrap.md

/logs/
YYYY-MM-DD.yaml
```
---

### `/state/grammar_state.yaml`

A living summary of:

- Current level
- Active grammar focus
- Recurring error patterns
- Correction style
- Session behavior rules
- Fluency phase

This file stays small and intentional.

---

### `/logs/YYYY-MM-DD.yaml`

Immutable per-session records containing:

- New vocabulary
- Grammar mistake patterns
- Corrections applied
- Focus for next session
- Difficulty estimate
- Confidence level
- Progress notes

Each session becomes a structured data point.

---

## 🔁 Why Not Just Use Chat History?

Long chat threads:

- Drift in tone and pace
- Lose correction consistency
- Hit context limits
- Mix learning state with noise

This project avoids that by:

- Using one focused session per block
- Rehydrating deliberately
- Logging consistently
- Restarting when drift occurs

Structure beats accumulation.

---

## 🤖 Why No VPS / Autonomous Agents?

Because simplicity scales better at this stage.

This system runs on:

- A ChatGPT subscription
- Manual Git commits
- Small YAML files

No background servers.  
No 24/7 automation.  
No infrastructure complexity.

If automation becomes necessary later, it can be layered on top.

---

## 📈 What This Repository Explores

- AI as a conversational tutor
- State persistence across sessions
- Structured feedback loops
- Language learning as version control
- Error pattern tracking over time
- Confidence measurement

It is both a fluency project and a systems design experiment.

---

## 🚀 Who This Is For

- Language learners curious about AI
- Engineers who think in systems
- Builders experimenting with AI companions
- Anyone interested in persistent memory architectures

---

## 🛠 Current Status

- Level: Early A1/A2  
- Session format: 10–20 minute voice blocks  
- Logging format: YAML  
- State model: Manual rehydration  

---

## 📌 Philosophy

Language learning improves when:

- Feedback is immediate
- Errors are tracked structurally
- Progress is versioned
- Sessions are intentional
- State is persistent

This repository is a working example of that principle.