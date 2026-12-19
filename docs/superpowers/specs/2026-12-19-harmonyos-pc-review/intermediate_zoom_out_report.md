# Stage 8: Intermediate Zoom Out

*   **Target:** `docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md` (lines 1-699, unedited)
*   **Reviewer:** egm-zoom-out (fresh context), standard `zoom-out-standard.md`, with the Stage 5-7 reports
*   **Date:** 2026-12-19
*   **Verdict:** 0 Blockers, 6 Major, 3 Nits. The earlier remedies are mostly sound
    one by one; applied together they would roughly double the document and
    polish phases Phase 0 may cancel. Reject Critic #7 as written.

## Findings

1.  **Major (missed by all): wrong altitude for what is known.** Phases 1-5
    (lines 507-695) all depend on Phase 0 answers (driver exists and its shape,
    shell A or B, install path, overlay flags, nested processes). Step 14b alone
    rewrites 31 Rust files in ArkTS. Make this document the Phase 0 design: goals,
    numbered Open Questions with spikes, driver contract, rejected alternatives.
    Cut Phases 1-5 to one line each, detailed after Phase 0. This removes Critic
    N2, N3, N7, Comprehension #5 and Stage 5 #6 instead of fixing them.
2.  **Major: one list, not three.** Critic #1, #8, #9, Stage 5 #2 and
    Comprehension #1, #2 would create Open Questions, a Risks table and a wider
    spike list of the same unknowns. Keep one numbered list (OQ1..n), each with
    its spike, required evidence and result (go, descope, stop). That list is the
    risk register; reject a separate Risks section. Fold in the "no driver"
    feasibility branch, the "partial" rule and the 2/3/5/8 reason, and the
    missing unknowns (`sys.platform`, `target_env`, idle time, Esc swallowing,
    injected input and idle).
3.  **Major: reject Critic #7.** The pinned engine captures the desktop:
    `port.capture(..., kind="desktop")` in
    `computer_use_engine/interaction/read/acquisition/images/desktop/passes/collect_desktop_pixels.py:24-25`.
    The overlay can reach the model, so capture exclusion stays required. Descope
    result if the spike finds no exclusion API: the HarmonyOS driver offers no
    desktop capture and reports that in its capabilities.
4.  **Major: pick the out-of-process driver now** (merges Critic #4 and Stage 5
    #2). Esc Esc (`jiuwen_agent.py:216-218`) and patch 0003 need a killable worker.
    Contract item 9 requires 0003 behaviour only
    (`driver_patches.py:17`); 0002 is rebase work.
5.  **Major: limit Critic #5 to Shell A, and defer it.** The `cfg(unix)` rule and
    an ohos CI cross-build matter only for Shell A. Put the `remote.rs` token file
    mode in step 14a's acceptance criteria; no general rule or CI job before the
    shell choice.
6.  **Major (missed reuse): start Phase 4 from jiuwenswarm's flow.**
    `build-harmony.sh` packs with `hnpcli pack` (line 142, hnpcli on the device at
    line 27) and builds with `hvigorw assembleHap` (line 202), so signing is
    scriptable. HNP packing needs a HarmonyOS PC: choose a self-hosted HarmonyOS
    PC runner and drop the Linux cross-toolchain option unless proven. Critic #6
    shrinks to one sentence: GitHub environment with required reviewers, release
    tags only, signing through hvigorw.
7.  **Nit: accept Stage 5 #1, #3, #7 together; drop the step 11 ban.** The
    import-time reads at `locate_model.py:163,197` are default argument values
    only, so `OPENSKYDIVE_LOCATE=off` is safe. Detection is `CUA_PLATFORM` in one
    upstream function, imported directly, no `system.py`, about seven bridge
    files change.
8.  **Nit (missed by all): no fallback if upstream rejects the driver.** Goal 4
    needs one sentence: pin a public fork branch by commit, which
    `scripts/computer-use.ref` already supports.
9.  **Nit: Critic #2 needs one sentence.** The hdc-loopback rejection stands on
    its other reasons (`pipeline.py:52-59, 280-281`). Put the developer-preview
    result in the install Open Question.

## Remedies that stand unchanged

Critic #3, #10, #11, #12, #13, #14; Comprehension #3, #4.
