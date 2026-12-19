# Consolidated EGM review: HarmonyOS PC design

*   **Target:** `docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md` (699 lines, unedited during the review)
*   **Date:** 2026-12-19
*   **Stages:** 5 zoom out, 6 comprehension, 7 critic (design, structural,
    style), 8 intermediate zoom out, 9 implementation readiness (readiness,
    codebase details, style). All 10 reviewers completed; none was skipped.
*   **Verdict:** The feature spec has no blockers. The Detailed Implementation
    Plan has 4 blockers.

Key: A = action item, `S5`..`S9` = stage, then the finding number in that
stage's report.

## Blockers (implementation plan)

*   **A1. Rename the platform variable to `COMPUTER_USE_PLATFORM`.**
    `computer_use_agent/connection.py:128-145` passes only `COMPUTER_USE_*`
    variables and a fixed list to the MCP server, so `CUA_PLATFORM` never reaches
    it. Sources: S9-B1.
*   **A2. Keep computer-use imports out of bridge module top levels.** The
    required `bridge` CI job has no computer-use (`tests.yml:114,118`), so a
    bridge-wide `system.py` re-export fails at import. The bridge reads the
    variable itself with a `sys.platform` fallback. Sources: S9-B2, S5-7, S8-7.
*   **A3. Point the demos at `qa/demo/run_demo.py`.** The HarmonyOS work is a case
    in `qa/demo/demo_platform.py` (browser, calculator, idle, front app) and
    `--agents jiuwen`. `scripts/test-live.sh` is a macOS dry run. The "which apps
    replace the demos" Open Question rests on a wrong premise. Sources: S9-B3.
*   **A4. Choose the out-of-process driver.** Esc Esc and patch 0003 need a
    killable worker; the two shapes need different engine code. Sources: S9-B4,
    S5-2, S7-4, S8-4.

## Major (decisions for the author)

*   **A5. Make this the Phase 0 design.** Phases 1-5 depend on Phase 0 answers;
    cut them to one line each until Phase 0 records results. This makes many
    count and file-list fixes unnecessary. Sources: S8-1. Conflicts with A16-A20
    below, which add detail to those phases: choose A5 first.
*   **A6. One numbered Open Questions list is the gate and the risk register.**
    Each OQ has a spike, required evidence and a go, descope or stop result.
    Add the missing unknowns: no-driver feasibility, sideloading and developer
    mode, the overlay, nested processes, the permission, idle time, Esc
    swallowing, injected input and idle, `sys.platform`, `target_env`, MCP
    reach, secure store, and the shell choice. Define "partial" and the reason for
    the 2/3/5/8 stop set. No separate Risks section. Sources: S5-2, S6-1, S6-2,
    S7-1, S7-2, S7-8, S7-9, S8-2, S8-9, S9-M12.
*   **A7. Keep capture exclusion required.** The engine captures the desktop
    (`collect_desktop_pixels.py:24-25`). Descope result: the driver offers no
    desktop capture and says so. Sources: S8-3, rejecting S7-7.
*   **A8. Narrow the bridge change to about seven files.** Set
    `OPENSKYDIVE_LOCATE=off` on HarmonyOS (`locate_model.py:40,205-206`); drop the
    `system.py` module and the repo-wide `sys.platform` ban. Sources: S5-1, S5-3,
    S5-7, S8-7.
*   **A9. Move the shell choice under Technical Plan > Shell.** Alternatives keeps
    rejected options only. Sources: S7-10.
*   **A10. Start packaging from jiuwenswarm.** `hnpcli pack`, `hvigorw
    assembleHap`, the certifi CA override (`harmony_entry.py:160-176`); a
    self-hosted HarmonyOS PC runner limited to release tags behind a GitHub
    environment with reviewers. Sources: S8-6, S7-6, S9-M14.
*   **A11. Put the `cfg(unix)` rule under Shell A only.** Include `remote.rs`'s
    owner-only token mode in step 14a's acceptance. Sources: S7-5, S8-5, S9-M10.
*   **A12. Say the pin move comes first** in the spec sections, as step 6 already
    does, plus the read-output parsing check. Sources: S7-3, S9-N5.
*   **A13. Give a fallback if upstream rejects the driver:** pin a public fork
    branch by commit. Sources: S8-8.
*   **A14. Make acceptance criteria checkable:** "right window", "risky step" (cite
    the `gate.py` rule), the stop deadline in ms, the 1.5x target's hardware and
    unit. Sources: S7-11, S7-N5.
*   **A15. Define terms:** HNP, Orbit's `apps/harmony` (path), jiuwenswarm, MCP,
    the pill, Private mode, the arbiter, and how openJiuwen, jiuwen-cua and
    computer-use relate. Sources: S5-5, S6-3, S6-4, S6-6, S6-7, S7-14.

## Major (only if A5 is declined)

*   **A16. Engine coverage:** every `sys.platform` read in `paths.py`,
    `connection.py`, `computer.py:83`, `diagnostics.py:86`, `cli/input.py:55`,
    `setup.py`, `scripts/native.py`, `leftover.py`. Sources: S9-M1.
*   **A17. Patches apply to the HarmonyOS runtime;** contract item 9 requires
    only 0003's behaviour. Sources: S9-M2, S7-N1, S8-4.
*   **A18. Specify the interfaces left open:** `system_prompt` capabilities,
    `gate.py` method sets, Rust `shortcuts.rs` keys, doctor checks per process,
    the ArkTS shim's command list including `tauriSettingsApi.ts` and `main.ts`.
    Sources: S9-M4, S9-M6, S9-M8, S9-M9, S9-M11.
*   **A19. Test cases with inputs and results,** including Phase 1 and
    `test_arbiter.py`/`test_scope.py`. Sources: S9-M7.
*   **A20. A device checkpoint before Phase 4** (a development runtime). Sources:
    S9-M13.

## Nits

*   **A21. Correct counts:** 38 `sys.platform` reads (not about 44); `target_os`
    45-47 uses (not "70 in 12"); bridge file list 20 vs 21 with `x11.py`.
    Sources: S5-6, S6-5, S7-N2, S7-N3, S7-N7, S9-N11.
*   **A22. Structure:** number the OQs, move Open Questions after the Technical
    Plan, H4s instead of bold labels, drop the NFR divider, Phase 0 numbered
    0.1-0.3, "exit criteria" instead of "gate" for phases. Sources: S7-N8 to
    S7-N11, S9-N7, S9-N8.
*   **A23. Wording:** one uncertainty marker convention; name actors; cite
    `_INPUT_NAMES` instead of copying it; the remaining fragments and loose words.
    Sources: S5-4, S7-12, S7-13, S7-N14 to S7-N17, S9-N9, S9-N10.
*   **A24. Small facts:** `SETUP_VERSION` 7, `test_release_checksums.py` Modify,
    `read_engine_build.py` is in computer-use, `gate.py:220` is
    `GLOBAL_INPUT_METHODS`, line numbers at b8f8411. Sources: S7-N4, S9-N1, S9-N3,
    S9-N4, S9-N6.

## Traceability

Every finding in the five stage reports maps to one item above. Each item's
Sources line gives the findings it consolidates. S7-7 is rejected by S8-3 and
replaced by A7.

Stage reports in `egm-review/`: `zoom_out_report.md`, `comprehension_report.md`,
`critic_report.md`, `intermediate_zoom_out_report.md`,
`implementation_readiness_report.md`.
