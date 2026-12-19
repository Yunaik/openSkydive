Lint: /Users/kai/code/ThinkFlowLab/openSkydive-harmonyos-pc/docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md (resolved version, 2026-12-19)

"Terms"
1. SO-CLAUSE: "It ships a Python runtime inside a HarmonyOS PC app today, so it is the working example for packaging"
   Rewrite: "Its HarmonyOS PC app ships a Python runtime today (...). This plan follows its packaging."
2. HOLD: "holds the run's pause, resume and stop state and admits the next step only while nothing holds it"
   Rewrite: "keeps the run's pause, resume and stop state and admits the next step only while no pause or stop is in force"

"The Problem"
3. TRAILING-REVEAL: "takes its Linux and X11 paths, which do not exist on HarmonyOS"
   Rewrite: "takes its Linux and X11 paths. Those paths do not exist on HarmonyOS."

"Platform detection"
4. SO-CLAUSE: "The bridge does not import computer-use at module level, so the required bridge CI job ... keeps passing"
   Rewrite: "The required bridge CI job installs no computer-use (...), and the bridge imports computer-use only inside functions. The few bridge files that branch therefore read the variable themselves."

"Overlay windows"
5. SO-CLAUSE: "so without this the model sees the overlay"
   Rewrite: "Without this flag the model sees the overlay (OQ3)."

"Shell options"
6. SO-CLAUSE: "all of them match HarmonyOS, so each one that runs there gets an explicit HarmonyOS case"
   Rewrite: "all of them match HarmonyOS. Each one that runs there gets an explicit HarmonyOS case."

"Build, signing and distribution"
7. TRAILING-REVEAL: "lists Pillow and pydantic, which suggests both build there"
   Rewrite: "lists Pillow and pydantic. Both probably build there (inference)."
8. SO-CLAUSE: "builds the package with hvigorw assembleHap, so signing can run from a script"
   Rewrite: "... (`:202`). Signing can therefore run from a script."
9. SO-CLAUSE: "HNP packing runs on a HarmonyOS PC, so the release job runs on a self-hosted HarmonyOS PC runner"
   Rewrite: "The release job runs on a self-hosted HarmonyOS PC runner, because HNP packing runs on a HarmonyOS PC."
10. HOLD: "a GitHub environment with required reviewers that holds the signing material"
    Rewrite: "that stores the signing material"

"Open Questions"
11. SO-CLAUSE: "local web pages in a browser and a calculator, so their HarmonyOS version needs"
    Rewrite: "... (`qa/demo/README.md:75-96`). Their HarmonyOS version needs"

"Alternatives Considered"
12. HOLD: "This holds whatever OQ2 finds about developer mode."
    Rewrite: "This reason stands whatever OQ2 finds about developer mode."
13. SO-CLAUSE: "Python to ArkTS, so no Python runtime is shipped"
    Rewrite: "so that no Python runtime ships" (purpose clause)
14. TRAILING-REVEAL: "behave as their existing tests define, which a second implementation would have to reproduce"
    Rewrite: "behave as their existing tests define. A second implementation would have to reproduce them."

Clean: Overview, Goals, Non-Goals, CUJs 1-4, Shape, The driver contract, Outside the driver, System functions, Overlay UI host interface, Bridge changes, Non-Functional Requirements, Detailed Implementation Plan (Phase 0, Phase 1-5 outlines), Verification Plan.
Total: 14 hits in 9 of 24 sections.
