
# French Language Engine

This repository is not a flashcard deck.

It is a **stateful conversational fluency engine** designed to move from A1 → conversational fluency in structured phases.

The goal is production fluency — not passive recognition.

---

# Philosophy

Fluency is not knowing many words.
Fluency is being able to produce sentences automatically under constraint.

This engine builds:

• Core verb automaticity  
• Connector-driven flow  
• Gradual tense expansion  
• Controlled vocabulary activation  
• Structured grammar unlocking  

The system separates lexical knowledge from grammar state so an agent can generate conversations that are:

- Constrained to known structures
- Gradually progressive
- Adaptive over time

---

# Architecture Overview

## 1️⃣ Lexical Layer (data/)

### master_vocabulary.csv
All lexical items (words + phrases).

Used for:
- Controlled dialogue generation
- Vocabulary activation
- Difficulty filtering

### master_verbs.csv
Infinitive verbs only.
This prevents conjugated forms from polluting the core lexicon.

### conjugation_drills.csv
Practice layer only.
Used when drilling tense control.

---

## 2️⃣ Grammar State (grammar_state.json)

This file controls what the engine is allowed to use.

Example fields:

- tenses_unlocked
- structures_unlocked
- core_verbs_target
- connectors_target

The agent must constrain generation to unlocked grammar unless explicitly introducing new material.

This prevents overwhelming the learner.

---

## 3️⃣ Session Memory (logs/)

conversation_log.jsonl

Append-only log of sessions containing:
- Topic
- Vocabulary used
- Errors observed
- Grammar introduced
- Suggested state updates

This creates longitudinal progression.

---

# Learning Phases

## Phase 1 – Present Tense Stabilization

Goal:
Automatic control of:

être, avoir, aller, faire, vouloir, pouvoir

Focus:
- Full sentences
- Negation
- Basic questions
- 30–50 high-frequency words

No tense expansion yet.

---

## Phase 2 – Connector Layer

Add:
- mais
- parce que
- donc
- alors
- quand
- si

This turns short answers into flowing speech.

---

## Phase 3 – Narrative Control

Unlock:
- passé composé
- time markers (hier, aujourd’hui, demain)

Now conversation becomes story-capable.

---

## Phase 4 – Opinion & Hypothesis

Add:
- futur proche
- conditional structures
- soft subjunctive exposure

This builds conversational depth.

---

# Agent Usage Model

Each session should:

1. Generate a short controlled dialogue (topic-based)
2. Prompt production (no recognition-only drills)
3. Introduce minimal new material
4. Log observed weaknesses
5. Suggest updates to grammar_state.json

Production > Recognition

---

# Design Principles

• No vocabulary dumping  
• No premature advanced grammar  
• No random drill generation  
• Gradual lexical density increase  
• Controlled complexity growth  

This repository is designed to scale over years if needed.

---

# Your Current Level

Self-assessed: A1

Initial objective:
Re-activate core verbs in present tense and build automatic sentence production.

---

# Long-Term Goal

Conversational fluency.

Meaning:
- Ability to sustain spontaneous dialogue
- Ability to narrate past events
- Ability to express opinions
- Ability to paraphrase when missing vocabulary
- Reduced internal translation

---

# Next Step

Commit this repository to GitHub.

Begin Phase 1 sessions.

We build automaticity first.
Fluency follows structure.
