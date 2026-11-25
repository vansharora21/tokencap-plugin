---
name: session-handoff
description: Stage a redacted, reviewable summary of the current coding session and export it for the next agent using TokenCap. Use when finishing a task or handing work to another session.
---

# TokenCap Session Handoff Skill

Turns a finished session into a small, redacted handoff that the next agent can load, without storing raw transcripts.

## When to Use

- At the end of a task, when decisions or next steps should survive the conversation.
- When starting a session, to read what the previous one left behind.

## Workflow

1. **Stage a Summary**:
   ```bash
   tokencap serve session save --summary "implemented auth guard" --files src/auth/guard.js
   ```
   Add `--decision "<decision>"` to record a decision made during the session.

2. **Review Staged Captures**:
   ```bash
   tokencap serve session save --list
   tokencap serve session save --approve <session-id>
   tokencap serve session save --reject <session-id>
   ```
   Captures stay staged (in `.tokencap/data/state.json`) until explicitly approved. Do not approve on the user's behalf without being asked; approval is what makes a capture durable project memory.

3. **Read or Export Approved Sessions**:
   ```bash
   tokencap serve session list
   tokencap serve session handoff
   ```

4. The next agent starts from the project summary its host loads at session start (`.tokencap/PROJECT.md`): approved decisions become memory records there, and the latest approved session is included. `tokencap_overview` returns the same summary.
