Lint: docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md, text changed for the fresh review's 3 blockers and 9 majors (2026-12-19).

"Shape on HarmonyOS PC"
1. SO-CLAUSE: "comes from how the interpreter is started, so OQ5 records it inside the bridge"
   Rewrite: "comes from how the interpreter is started. OQ5 records it inside the bridge ..."
2. SO-CLAUSE: "a full copy of its environment (harmony_entry.py:93), so its evidence ... does not cover this case"
   Rewrite: "... (`harmony_entry.py:93`). Its evidence that nested Python works does not cover this case."

"System functions"
3. TRAILING-REVEAL: "sets the same four variables as the bridge start, and OPENSKYDIVE_MCP_FILE, which the shell ... both read, so that ..."
   Rewrite: two sentences: "... as the bridge start. Each also sets `OPENSKYDIVE_MCP_FILE`, which the shell and `app_link.py:11` both read, so that both sides use one token path."

Clean: Platform detection, The driver contract (items 6, 10), Windows, Bridge changes, Build items 1, 3, 4, Open Questions rows OQ1, OQ4, OQ5, OQ7, OQ13, OQ16, Phase 0 exit criteria, 0.1, 0.2, Phase 1, 2, 4 outlines.
Total: 3 hits in 2 of 19 sections.
