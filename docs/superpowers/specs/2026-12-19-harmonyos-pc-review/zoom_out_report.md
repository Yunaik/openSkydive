# Stage 5: Initial Zoom Out Review

*   **Target:** `docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md` (lines 1-699)
*   **Reviewer:** egm-zoom-out (fresh context), standard `zoom-out-standard.md`
*   **Date:** 2026-12-19
*   **Verdict:** Passes the context check. 0 Blockers, 3 Major, 4 Nits.

Checked by the Elephant after the report: 38 `sys.platform` reads in
`bridge/openskydive_bridge/*.py` (the doc says about 44); `OPENSKYDIVE_LOCATE=off`
makes `locate_model.choose()` return `Unavailable` (`locate_model.py:40,205-206`).

## Findings

### 1. Major: ten bridge files need no HarmonyOS case

*   **Scope:** Bridge changes table, last two rows; Phase 2 step 8; step 11's
    `test_system.py` rule.
*   **Finding:** The locate and `watch_and_click` subtree (`jiuwen_local_tools.py`,
    `local_status.py`, `locate_model.py`, `locate_torch.py`, `frame_source.py`,
    `area_stream.py`, `screen_stream.py`, `watch_area.py`, `watch_click.py`,
    `same_control.py`, `screen_text.py`, possibly `desk_input.py`) runs only when
    `locate_model.choose(env)` returns a backend (`jiuwen_local_tools.py:147-150`).
    `OPENSKYDIVE_LOCATE=off` already turns it off. Explicit cases and a repo-wide
    `sys.platform` ban add work for code that never runs on HarmonyOS.
*   **Suggested fix:** The shell sets `OPENSKYDIVE_LOCATE=off` on HarmonyOS. Step 8
    narrows to `foreground.py`, `pointer.py`, `app_link.py`, `mcp_server.py`,
    `run_log.py`, `stdio.py`, `jiuwen_agent.py` (and `shell_ui.py` checked unused).
    The detection test covers those modules only, or is dropped.

### 2. Major: the driver gate is unclear about whether the driver exists

*   **Scope:** Goal 5; first Open Question; driver contract; Phase 0 step 1;
    Phase 1 step 3.
*   **Finding:** Goal 5 and Phase 0 check the contract against an existing driver.
    Phase 1 step 3 creates the driver. If no driver exists, "missing" items are
    work, and the stop rule stops the plan on day one. The driver, the largest
    part, is one bullet and leaves its shape (child process or in-process
    pipeline) open.
*   **Suggested fix:** Two branches. (a) A driver exists: the check is a gap list.
    (b) No driver exists: the gate is a platform-API feasibility check (can an
    installed app list windows, read trees, inject input, capture and focus, with
    a permission it can get). Decide the driver shape at the same gate.

### 3. Major: two ways to detect HarmonyOS

*   **Scope:** Platform detection; Phase 1 step 1.
*   **Finding:** `CUA_PLATFORM` plus "a HarmonyOS-specific marker". Every Python
    process descends from the shell and inherits the variable; no CUJ has a
    process started outside it. `CUA_PLATFORM` is also a new public upstream
    variable, which the doc should state.
*   **Suggested fix:** Use the variable only; add a marker only if the spike finds
    a process without it. State that jiuwen-cua accepts `CUA_PLATFORM` publicly.

### 4. Nit: copied input-method list

*   **Scope:** Driver contract item 3.
*   **Finding:** About 25 method names copied from `_INPUT_NAMES` will drift.
*   **Suggested fix:** Cite `code_loop.py:67` and keep the rule; drop the copy.

### 5. Nit: Orbit's `apps/harmony` cited without a path

*   **Scope:** Shell B mechanism.
*   **Finding:** Not locatable from the doc. If it has a working DevEco, hvigor and
    signing pipeline, it is the reuse source for Shell B and Phase 4.
*   **Suggested fix:** Name the repository and path, and what can be reused.

### 6. Nit: call-site count

*   **Scope:** Platform detection.
*   **Finding:** 38 reads in 18 files, not about 44.
*   **Suggested fix:** Correct it, or drop it once finding 1 narrows the scope.

### 7. Nit: `system.py` re-export adds a layer

*   **Scope:** Phase 2 step 7.
*   **Finding:** The bridge imports computer-use directly in 14 modules.
*   **Suggested fix:** Import `computer_use_engine.platform.current` directly, unless
    the wrapper adds a test fallback, which the doc then states.

## What holds up

The rejected alternatives follow from the goals. Leaving the shell choice open
until the spike is justified. Moving the pin and rerunning the demos on the other
three systems first isolates that change. "No rule loosened" matches `AGENTS.md`.
