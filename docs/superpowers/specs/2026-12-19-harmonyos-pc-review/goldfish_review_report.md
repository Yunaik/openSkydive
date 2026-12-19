# Goldfish Annotated Review Report

Status: resolved

**Target:** `docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md` (full file)
**Findings:** the 24 action items in `consolidated_review_report.md` (A = action item).
**Decision:** the author chose "Resolve, A5 first" on 2026-12-19: the document
becomes the Phase 0 design, and every PROPOSE FIX below is applied.

Severity: High = Blocker, Medium = Major, Low = Nit.

| Item | Severity | Suggestion | Justification and edit |
| --- | --- | --- | --- |
| A5 | Medium | PROPOSE FIX | Phase 0 results can rewrite or cancel Phases 1-5. The Detailed Implementation Plan details Phase 0 only; Phases 1-5 become a one-paragraph outline each with the constraints already known. |
| A1 | High | PROPOSE FIX | Confirmed: `McpConnection._serve` (`computer_use_agent/connection.py:128-145`) passes only `COMPUTER_USE_*` and `_DESKTOP_ENV`. The variable becomes `COMPUTER_USE_PLATFORM`. |
| A2 | High | PROPOSE FIX | Confirmed: `tests.yml:114,118`, `bridge/pyproject.toml` `dependencies = []`. `system.py` is removed; the bridge reads the variable itself in the few files that branch. |
| A3 | High | PROPOSE FIX | Confirmed: `scripts/test-live.sh:2-7`; demos run by `qa/demo/run_demo.py` with `demo_platform.py`. The demo Open Question is rewritten; Phase 5 names `demo_platform.py`. |
| A4 | High | PROPOSE FIX | The driver is a separate process on the existing wire protocol. The in-process option is removed from the diagram and contract. |
| A6 | Medium | PROPOSE FIX | One numbered Open Questions list (OQ1-OQ12), placed after the Technical Plan, each with spike, evidence and go/descope/stop result. No separate Risks section. |
| A7 | Medium | PROPOSE FIX | Capture exclusion stays required (`collect_desktop_pixels.py:24-25`). Descope result added to its OQ. S7-7 is rejected. |
| A8 | Medium | PROPOSE FIX | The shell sets `OPENSKYDIVE_LOCATE=off`; the bridge table lists only the files reached on HarmonyOS. |
| A9 | Medium | PROPOSE FIX | Shell A and B move under Technical Plan > Shell as options decided in Phase 0. |
| A10 | Medium | PROPOSE FIX | Build section starts from jiuwenswarm's `build-harmony.sh` and `harmony_entry.py:160-176`; runner restricted to release tags behind a reviewed GitHub environment. |
| A11 | Medium | PROPOSE FIX | The `cfg(unix)` rule is stated under Shell A only, with `remote.rs`'s token mode as an acceptance point. |
| A12 | Medium | PROPOSE FIX | Goal 4 states that the pin move lands first, with the read-output parsing check. |
| A13 | Medium | PROPOSE FIX | Goal 4 gives the fork-branch fallback. |
| A14 | Medium | PROPOSE FIX | CUJ 2 and 3 cite `gate.py`'s confirm decision, the 1000 ms Esc Esc window (`esc_esc.rs:5`) and the arbiter's stop rule (`test_arbiter.py:66`). Performance target names the same device and per-task unit. |
| A15 | Medium | PROPOSE FIX | A Terms section defines HNP, MCP, jiuwenswarm, Orbit (`ThinkFlowLab/orbit` `apps/harmony`), the overlay parts, Private mode, the arbiter and the computer-use names. |
| A16-A20 | Medium | DECLINE | Superseded by A5: they add detail to Phases 1-5, which are now written after Phase 0. The known constraints from A16 (engine branches), A17 (patches apply to the runtime) and A20 (device checkpoint) are kept as one line each in the outline. |
| A21 | Low | PROPOSE FIX | Counts corrected at `7312caf`: 38 `sys.platform` reads in 18 bridge files; 45 `target_os` uses in 7 Rust files and 37 `cfg(unix)`/`cfg(windows)` attributes in 10; 37 distinct Tauri commands invoked from `src/`. |
| A22 | Low | PROPOSE FIX | OQs numbered; Open Questions after the Technical Plan; H4s replace bold labels; NFR divider removed; Phase 0 numbered 0.1-0.4; "exit criteria" for phases. |
| A23 | Low | PROPOSE FIX | Two uncertainty markers only, "(unverified)" and "(inference)"; actors named; `_INPUT_NAMES` cited instead of copied; footer removed. |
| A24 | Low | PROPOSE FIX | `read_engine_build.py` marked computer-use; `gate.py:220` named `GLOBAL_INPUT_METHODS`; `driver_patches.py:17`. Others are Phase 1-5 detail (declined with A16-A20). |

No item is CONTEST or ESCALATE.

Counts: 19 fixes applied, 0 contested, 0 escalated, 5 declined (A16-A20, superseded by A5), 0 unaddressed.
