---
name: tokencap-context
description: TokenCap context for OpenAI Codex. Prevents full repo rescans by using the project summary in AGENTS.md and the local TokenCap MCP tools (TokenCap v3.4).
---

# TokenCap Context Skill for Codex

Equips Codex agents with TokenCap's Self-Loading Universal Context Layer to eliminate blind repository crawling and token waste.

## Usage Protocol

1. **Project summary**:
   `tokencap make` puts the project summary in a marked section of `AGENTS.md`, which Codex loads at session start, so it is already in context. If `.tokencap/` is missing, run `tokencap make` first. After substantial repository drift, run `tokencap make --rebuild`.
2. **Files for the task**:
   Call the TokenCap MCP tool `tokencap_files` with the task; it returns the files to read, ranked, in the chat. Without MCP, `tokencap ask "<task>"` writes the same list to `.tokencap/context.md`.
3. **Deep Queries & Architecture**:
   - Query targeted logic: `tokencap ask "<question>"`
   - Check risk & blast radius: `tokencap ask impact <file>:<symbol>`
   - Check architecture rules: `tokencap analyze constitution`
   - Review pending changes: `tokencap analyze review` and `tokencap analyze tests --gaps`
   - Or query the local TokenCap MCP server (`tokencap serve --mcp`) through `tokencap_search`, `tokencap_overview`, `tokencap_files`, `tokencap_impact`, and `tokencap_review`.
4. **Session Handoff**:
   Stage a summary for the next agent with `tokencap serve session save --summary "<outcome>" --files <paths>`. Captures stay staged until explicitly approved.

Use the seven core commands (`make`, `ask`, `analyze`, `serve`, `update`, `help`, `version`). Legacy top-level commands such as `tokencap impact` and `tokencap mcp` are compatibility aliases only.
