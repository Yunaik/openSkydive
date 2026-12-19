# Rhetoric lint: design_draft.md (openSkydive for HarmonyOS PC)

Headings read as a sequence: clean (colons scope topics, no semicolons, no reveals).

"The Problem" (lines 37-38)
1. REGISTER: "may exist in a private repository; it is not public"
   Rewrite: "A HarmonyOS PC driver may exist in a private repository. No public branch or merge request has one."

"The Problem" (lines 44-46)
2. SO-CLAUSE: "reports `linux` (inference, not verified), so the bridge would take its Linux and X11 paths, which do not exist on HarmonyOS"
   Rewrite: "If it does, the bridge takes its Linux and X11 paths. Those paths do not exist on HarmonyOS."

"The Problem" (line 49)
3. WEASEL (unsourced absolute): "No such agent exists for HarmonyOS PC today"
   Rewrite: "We found no computer-use agent for HarmonyOS PC."

"Goals" (line 72)
4. CARRY: "openSkydive carries no private driver code"
   Rewrite: "openSkydive contains no private driver code."

"Shape on HarmonyOS PC" (lines 207-210)
5. META-CATALOGUE/REGISTER: "Two consequences follow from this shape." (announces a count, states no finding)
   Rewrite: drop the sentence; start with "The app must be allowed to start nested child processes..." and "The Python processes must also find...".

"Platform detection" (lines 219-220)
6. TRAILING-REVEAL: "each of these takes its Linux path, and `native_driver` starts the AT-SPI driver"
   Rewrite: "each of these takes its Linux path. `native_driver` then starts the Linux AT-SPI driver."

"Platform detection" (lines 224-227)
7. SO-CLAUSE: "..., so detection does not depend on what the interpreter reports"
   Rewrite: "..., so that detection does not depend on what the interpreter reports" (purpose clause).

"The driver contract" (lines 280-282)
8. TRAILING-REVEAL: "through APIs an installed app may use, and the permission each needs is an Open Question"
   Rewrite: two sentences; "The permission each API needs is an Open Question."

"Outside the driver" (lines 290-291)
9. TRAILING-REVEAL: "then turns pause-on-input off, which fails Goal 3"
   Rewrite: "`hands_off.py:106-115` then switches pause-on-input off. Goal 3 needs a HarmonyOS case here."

"Shell" (lines 314-315)
10. SO-CLAUSE: "Required on HarmonyOS, so the model never sees the overlay"
    Rewrite: "Required on HarmonyOS, so that the model never sees the overlay."

"Build, signing and distribution" (lines 363-364)
11. TRAILING-REVEAL: "lists Pillow and pydantic, which suggests both build there (inference)"
    Rewrite: "lists Pillow and pydantic. This suggests both build there (inference)."

"Rejected: drive from another computer" (lines 426-427)
12. ANTITHESIS (negated identity as the reason): "It is not a HarmonyOS PC version of openSkydive"
    Rewrite: "Non-Goal 2 excludes running the agent on another computer."

"Rejected: Xiaoyi" (lines 447-448)
13. SO-CLAUSE: "Huawei's agent plans and clicks, so openSkydive's model choice ... do not apply"
    Rewrite: "openSkydive's model choice, gate, pause, stop and Private mode do not apply to steps that Huawei's agent plans and clicks."

"Rejected: rewrite the bridge in ArkTS" (lines 459-460)
14. SO-CLAUSE: "the worker runs model-written Python, so the model's tool changes too"
    Rewrite: "The worker runs model-written Python. An ArkTS bridge would change the model's tool as well."

"Non-Functional Requirements" (lines 480-481)
15. MIRRORED: "Removing it from a release removes nothing on the other systems"
    Rewrite: "Removing it from a release leaves the other systems' assets unchanged."

Clean: Overview, Goals (except 4), Non-Goals, Open Questions, CUJ 1-4, Shell list items 1-3 and 5-11, Bridge changes table, Alternatives Shell A and B, Rejected hdc loopback, Detailed Implementation Plan, Verification Plan. No em dashes, no VOCAB signals.

Total: 15 hits in 12 of 24 sections.
