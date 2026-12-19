# Stage 9: Implementation Readiness

*   **Target:** `docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md`, DetailedRange lines 488-699
*   **Reviewers:** egm-implementation-readiness (implementation-readiness-standard): completed, 3 Blockers, 10 Major, 5 Nits.
    egm-codebase-details (implementation-readiness-standard): completed, 3 Blockers, 15 Major, 4 Nits.
    egm-style (persona rules): completed, 0 Blockers, 8 Major, 8 Nits.
*   **Date:** 2026-12-19
*   **Verdict:** NOT READY. After deduplication: 4 Blockers, 14 Major, 11 Nits.
    The Elephant confirmed Blockers 1-3 in the code before writing this report.

## Blockers

1.  **`CUA_PLATFORM` never reaches the MCP server.** `McpConnection._serve`
    (`computer_use_agent/connection.py:128-145`, same at b8f8411) passes only the
    default environment, `COMPUTER_USE_*` variables and `_DESKTOP_ENV` (lines
    19-30). `CUA_PLATFORM` is dropped, so the engine in process 3 falls back to
    `sys.platform` and takes Linux paths. Fix: name it `COMPUTER_USE_PLATFORM`
    (inherited by the existing prefix rule, no upstream change to `_serve`), and
    state that the shell sets it.
2.  **`system.py` breaks the required `bridge` CI job.** `bridge/pyproject.toml`
    has `dependencies = []`; the job installs `.[dev,mcp]` only
    (`.github/workflows/tests.yml:114`) and has no computer-use (line 118). Routing
    every platform read through a re-export of `computer_use_engine.platform`
    makes those modules fail at import. Fix: the bridge reads the variable
    itself with a `sys.platform` fallback (a few lines, no computer-use import),
    or narrow per Stage 5/8 and keep computer-use imports lazy as today.
3.  **The five demos are pointed at the wrong runner.** `scripts/test-live.sh`
    runs `pytest -m live` in dry run and needs macOS permissions (lines 2-7). The
    demos run through `qa/demo/run_demo.py --items inbox,calc,form,export,whiteboard`
    (`qa/demo/README.md:75-96`, `CONTRIBUTING.md:85-87`): local HTML pages in
    Chrome or Edge plus a calculator, with off-macOS pieces in
    `qa/demo/demo_platform.py`. `jiuwen+local` needs the local model (Non-Goal 4),
    so HarmonyOS uses `--agents jiuwen`. Fix item 19, the Verification Plan and
    the "which apps replace the demos" Open Question.
4.  **The driver shape is undecided** (both reviewers; also Stage 5 #2, Stage 8
    #4). Child process (`native_driver`, `connection.py:243-268`) and in-process
    port (like upstream `devices/harmony_phone.py`) need different engine code,
    so item 2 cannot be written. Decide out-of-process now, as Stage 8 proposes.

## Major

1.  **Engine branches missed** (both). `paths.py:70, 113-122, 212, 224, 261-262`;
    `connection.py:191, 209, 219, 243, 300`; `client/computer.py:83`;
    `interface_adapter/mcp/diagnostics.py:86`; `computer_use_agent/cli/input.py:55`;
    `setup.py:132-137`; `scripts/native.py`; patch 0003's `leftover.py` tables.
    Each needs a named HarmonyOS case.
2.  **Patch behaviour is not driver code.** 0002 and 0003 change shared engine and
    worker files, and `driver_patches.py:17` requires `leftover.py`
    `REVISION >= 6` everywhere (`real_agent.py:160` refuses without it). Say the
    standard patches are applied to the HarmonyOS runtime in item 15.
3.  **Detection rule open** (both). Fix the accepted variable value, precedence,
    behaviour on an unknown value, and drop or define the marker. Add upstream
    tests for `platform.py`, `paths.py`, `connection.py`.
4.  **`system_prompt(routing: bool = False)`** (`prompt.py:169-176`) cannot see
    driver capabilities. Specify the new parameter and caller, the idle API, and
    a test that injected input does not reset idle time.
5.  **Bridge cases are either/or.** `foreground.py`/`pointer.py` ("driver calls or
    a HarmonyOS API"), the data, token and log folders, `screen_size`'s source,
    `x11.py`, and the `system` parameter defaults in `area_stream.py`,
    `desk_input.py:251-253`, `frame_source.py:91,115` and others.
6.  **Doctor checks in the wrong process.** `bridge/.../doctor.py` checks runtime,
    model and ping; the key store is the shell's (`keys.rs`, `src-tauri/src/doctor.rs`).
    Say which doctor runs each check and its result shape.
7.  **Tests name files, not cases** (both). No inputs or expected results; ten
    modified modules have no listed test; `test_arbiter.py`/`test_scope.py`
    missing though Verification names them; no Phase 1 tests.
8.  **`gate.py` method sets.** New methods must be placed in `_INPUT_CALL` (14),
    `GLOBAL_INPUT_METHODS` (220), `KEYS_TO_FRONT` (239), `POINTER_METHODS` (240)
    or `AIMING_METHODS` (243): a safety decision the plan leaves open.
9.  **Shortcuts source of truth is Rust.** `src-tauri/src/shortcuts.rs:19-45, 70-80`;
    `Platform::current()` maps ohos to Linux. Give the HarmonyOS keys.
10. **Item 14a's cfg rule does not match its files.** `backend.rs`, `mcp_mode.rs`,
    `remote.rs`, `update.rs:283-289`, `running_apps.rs:26` use `cfg(unix|windows)`;
    `agent.rs:209` and `voice/mod.rs` are not listed; `Cargo.toml:40-41` gtk and
    unconditional `keyring`. Name the secure-store backend and the app project
    location. (Stage 8 #5: put this under Shell A only.)
11. **Item 14b misses two seams.** `src/settings/tauriSettingsApi.ts:1` imports
    `invoke` directly; `src/main.ts:28,34,37` selects by `inTauri()`. List the
    commands and events the ArkTS shim must provide.
12. **Phase 0 outcomes incomplete** (both). "Partial", items 1 and 9, a failed
    capture-exclusion spike, developer-mode install, both or neither shell
    passing; spike omits permission, MCP reach, idle, secure store.
13. **Phases cannot be tried on a device before Phase 4.** Phase 3 needs the
    runtime that Phase 4 builds. Add a development-runtime checkpoint or reorder.
14. **Build and release open.** Runner vs cross toolchain, `<ext>`, `_ax_read`,
    whether `release` waits, how the README marks "preview" (no per-asset flag),
    a performance step. Reuse jiuwenswarm: `hnpcli pack` (`build-harmony.sh:27,
    142,157-158`), `hvigorw assembleHap` (202), and the certifi CA override
    (`harmony_entry.py:160-176`), without which every HTTPS model call fails.
    Relate item 15 to `bundle-runtime.sh`, `computer_use_patches.py apply`,
    `check_left_out.py`.

## Nits

1.  `SETUP_VERSION` is 6 (`scripts/start.sh:32`); give 7.
2.  Items 9 and 12 are conditional; tie each to a Phase 0 output.
3.  Line numbers are at 8f79c0b; at b8f8411 `computer.py:726-774` is 743-785 and
    `prompt.py:171` is 172.
4.  `scripts/tests/test_release_checksums.py` `INSTALLERS` (line 10) is Modify.
5.  Item 6: add the read-output parsing check (`computer-use-patches/README.md:51-53`).
6.  Item 18: map `docs/building.md`, `docs/plan.md` "## Parts", `CONTRIBUTING.md`.
7.  "Gate" means both phase exit and `gate.py`; use "exit criteria" for phases,
    each phase stating its own.
8.  Phase 0 items 1-3 collide with steps 1-19; number them 0.1-0.3.
9.  "Five live demos" vs "five demo tasks"; "bridge" for the Python process and
    the ArkTS shim; "pass unchanged, with a HarmonyOS case added".
10. Fragments and loose words: items 1, 3, 12, 15, 18; "the permission",
    "throwaway", "rises", `<ext>`; "Drafted with EGM" footer.
11. Counts: 38 `sys.platform` reads; `target_os` 45-47 uses in 7-8 files, not "70
    in 12".
