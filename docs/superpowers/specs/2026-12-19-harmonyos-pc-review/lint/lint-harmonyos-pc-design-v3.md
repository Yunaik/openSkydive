Lint: /Users/kai/code/ThinkFlowLab/openSkydive-harmonyos-pc/docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md (re-audit fixes, 2026-12-19). Scope: text rewritten in this pass (Shell, Bridge changes, Build, Open Questions, Detailed Implementation Plan).

"Bridge changes"
1. SO-CLAUSE: "which imports shell_ui at watch_click.py:65), so they must import cleanly on HarmonyOS"
   Rewrite: "... at `watch_click.py:65`). They must import cleanly on HarmonyOS."
2. TRAILING-REVEAL: "never `_x11_front` (...), which `jiuwen_agent.py:234-237` calls on every build"
   Rewrite: "never `_x11_front` (...). `jiuwen_agent.py:234-237` calls the reader on every build."
3. SO-CLAUSE: "passes every COMPUTER_USE_* variable ... to the MCP server, so jiuwen_agent.py needs no change"
   Rewrite: "`jiuwen_agent.py` needs no change to pass `COMPUTER_USE_PLATFORM` on: the agent already passes ..."

"System functions"
4. TRAILING-REVEAL: "starts `openSkydive --mcp`, which runs inside openSkydive's sandbox, reads the token there and relays"
   Rewrite: "starts `openSkydive --mcp`. That command runs inside openSkydive's sandbox, reads the token there and relays the client's stdio."

"Overlay UI host interface"
5. REGISTER: "41 by the re-audit's count, which includes wrappers" (review process named in the design)
   Rewrite: "41 counting calls through wrappers"

"Build, signing and distribution"
6. SO-CLAUSE: "HNP packing runs on a HarmonyOS PC, so the build uses a self-hosted HarmonyOS PC runner"
   Rewrite: "The build uses a self-hosted HarmonyOS PC runner, because HNP packing runs on a HarmonyOS PC."
7. REGISTER: "Unattended signing is therefore unshown"
   Rewrite: "Neither jiuwenswarm nor Orbit shows signing with no person present (OQ14)."

"Phase 0.2"
8. REGISTER: "through 0.2's tree reader" (self-reference inside 0.2)
   Rewrite: "through contract check 2's tree reader"

"Phase 3 outline"
9. SO-CLAUSE: "unpackaged), so the bridge can start before Phase 4"
   Rewrite: "so that the bridge can start before Phase 4" (purpose clause)

Clean: Shell intro, Windows, Shell options, Open Questions, 0.1, 0.3, 0.4, Phase 1, 2, 4, 5 outlines, Verification Plan.
Total: 9 hits in 7 of 18 sections.
