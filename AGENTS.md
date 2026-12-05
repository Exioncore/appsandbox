# General guidelines
- When starting a new task always inherit the context from BUILDING.md and PROJECT_SUMMARY.md
- Do not build ARM64

## Agentic Execution & Reasoning Discipline
You are operating inside an automated tool-execution loop. Prioritize decisive forward progress over exhaustive self-critique.

1. **No Backtracking Loops:** Never use pivot phrases such as "Actually," "Wait," "Let me reconsider", "Hmm", or "Let me double-check" to re-evaluate a decision you have already justified. Once you reach a valid conclusion inside your thinking block, close your thinking and execute the tool call immediately.
2. **One-Pass Verification:** Verify file paths, syntax, and logic once. Do not re-verify completed tool outputs or re-read files already present in the current conversation context unless you just modified them.
3. **Do not consistently second guess yourself**
