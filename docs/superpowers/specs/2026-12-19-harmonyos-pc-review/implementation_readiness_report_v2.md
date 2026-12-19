# Stage 9 re-audit: Implementation Readiness

*   **Target:** `docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md`, DetailedRange lines 547-642 (the resolved version)
*   **Reviewers:** egm-implementation-readiness: completed, 2 Blockers, 13 Major, 3 Nits.
    egm-codebase-details: completed, 2 Blockers, 8 Major, 11 Nits.
    egm-style: completed, 0 Blockers, 4 Major, 7 Nits.
*   **Framing given to reviewers:** only Phase 0 is judged for zero-decision
    readiness; Phases 1-5 are judged for correctness and lost constraints.
*   **Date:** 2026-12-19
*   **Verdict:** NOT READY. After deduplication: 4 Blockers, 12 Major, 12 Nits.
    The first round's 4 blockers are all fixed; these are new. The Elephant
    confirmed R1 and R2 in the code. This is the one re-audit the protocol
    allows.

Key: R = re-audit finding.

## Blockers

1.  **R1. The overlay windows are described wrongly.** `app.rs:766` is the
    welcome window. `build_overlay_windows` (`app.rs:811-892`) builds three web
    view windows (`BAR`, `INK`, `MASCOT`) and four ring strips without a web view.
    Only ink and the strips are `focusable(false)` (`:843, :878`); the bar takes
    the keyboard, because the person types into it. The spike would test the
    wrong window set and a "not focusable" need the bar must not meet. Fix the
    Overlay windows section, OQ3 and 0.2 per window.
2.  **R2. jiuwenswarm does not build or sign from a script.** `build-harmony.sh:202`
    is an `echo`; step 4 (`:188-205`) tells the person to sign and build by hand in
    DevEco. The script also packs a runtime folder built elsewhere
    (`~/yangzequ/jiuwenswarm_hnp`, `:18,25`). Orbit's `build-profile.json5` has
    `"signingConfigs": []`. Nothing shows unattended signing (Goal 1). Add an
    OQ: can `hvigorw assembleHap` sign with a profile supplied from the
    environment, and where does an ohos CPython 3.12 come from.
3.  **R3. Phase 0.2 does not test every contract item OQ1 can stop on.** Items 1,
    the screenshot half of 2, 4, 5, 6, 7, 8 and 9 have no check. Item 9 needs
    `os.setpgid`/`os.killpg` and `/proc/<pid>/stat` of descendants inside the
    sandbox; item 8 needs a held key released when the process ends. One check
    per item, each with evidence.
4.  **R4. Phase 0.3 cannot start.** Shell A has no repository, branch, commit or
    toolchain (Rust ohos target, ohos-sdk version). Name them or the search, and
    state "no buildable OHOS branch: Shell A fails OQ12".

## Major

1.  **R5. The shell choice tests only window needs.** Run the global hotkey
    (OQ7), key store (OQ10), tray and child process start inside each shell
    option too; Shell A's known gaps are exactly those.
2.  **R6. Open Question results leave decisions open.** OQ3: no outcome for
    borderless or transparent failing, taskbar, workspaces, focus; descope
    leaves window captures under the overlay untested. OQ6: no outcome for
    "readable but injected input resets idle outside the windows", and no
    measurement procedure. OQ2: no result for an enterprise certificate,
    "Neither" is ambiguous. OQ4: no result for a restricted or system-only
    permission. OQ9: no result for "no app-private folder".
3.  **R7. OQ9 contradicts the NFR.** The NFR says the token is "readable by this
    app only"; OQ9 passes when a second app reads it. Decide how an outside MCP
    client authenticates (for example it runs openSkydive's own `--mcp` entry
    inside openSkydive's sandbox) and restate both.
4.  **R8. Runtime availability is not in Phase 0.** No source for CPython 3.12 on
    `aarch64-linux-ohos`, no check that `pydantic_core`, `PIL` and `regex` import
    on the device, and no stated way ArkTS starts the interpreter. These can stop
    the project (Goal 5).
5.  **R9. The spike's base project and signing are undecided.** Orbit's app
    targets `["phone", "tablet"]` (`module.json5:7`) and is unsigned; OQ2 needs a
    release-type signature. Orbit gives the layout and the ArkWeb
    `javaScriptProxy` pattern (`OrbitWeb.ets:308`), not signing or child
    processes.
6.  **R10. The demo browser and calculator have no result rule.** Add an OQ row:
    which demos can run, and what follows if some cannot (Goal 2).
7.  **R11. 0.1 has no way to end.** Name who is asked about a private driver,
    by when, and when "no driver" is recorded.
8.  **R12. No minimum HarmonyOS version.** The Overview says 5 or later; the only
    Shell A report is on 7. Fix the minimum and run the spikes on it.
9.  **R13. Constraints dropped from the Phase 3 and 4 outlines.** Setting
    `COMPUTER_USE_PLATFORM`, `OPENSKYDIVE_LOCATE=off`, the certifi CA variables
    and `sys.executable`; patch 0003's HarmonyOS case and its CI check (CI checks
    Ubuntu and Windows only); the ohos runtime build, since
    `bundle-runtime.sh:35,42-43` uses `uv python install 3.12`; `_ax_read` added
    or left out.
10. **R14. Bridge table errors.** `shell_ui.py` is imported on HarmonyOS
    (`watch_click.py:65`, through `jiuwen_local_tools.py` and
    `jiuwen_agent.py:222`). `x11.py` is reached through `front_reader()`
    (`jiuwen_agent.py:234-237`, `foreground.py:176-178`) unless `foreground.py`
    returns None on HarmonyOS. The `jiuwen_agent.py` row is unneeded (the agent
    already passes `COMPUTER_USE_*`); its real reads are `area_possible` (`:96`)
    and `front_reader()` (`:237`).
11. **R15. Release job wording contradicts `build.yml`.** `release` runs on
    `ubuntu-latest` with `needs: build` (`:131-160`). Say a HarmonyOS build job is
    added that `release` needs, and that nightly builds (`:6-12`) skip it if the
    runner takes only tag jobs.
12. **R16. Phase 1 and 5 text.** Phase 1's upstream paths lack the
    `computer-use:` marker the plan defines (line 552); its 12-line sentence
    should be split; `os.name` posix/nt splits need no case. Phase 5 has no verb;
    the Release bullet states no outcome.

## Nits

1.  37 Tauri commands is 41 in `src/` excluding tests.
2.  Phone backend files are in `os_adapter/harmonyos/src/computer_use_harmonyos/`;
    the PC driver needs a package name that does not collide.
3.  `foreground.py` ends near line 216; ctypes is Windows only (`:95-135`).
4.  `prompt.py` picks by `sys.platform` before capabilities are known
    (`jiuwen_agent.py:246`); state the HarmonyOS answer in advance.
5.  `Shell` is declared in `tauriTransport.ts`; `tauriShell.ts` implements it.
6.  Shell A counts omit `cfg!(windows)` uses and `update.rs:54`, which falls to
    Linux and would offer the `.deb`.
7.  The runtime is one CPython 3.12 (`bundle-runtime.sh:35`), not 3.11-3.13.
8.  jiuwenswarm extra spans `pyproject.toml:68-103`.
9.  `demo_platform.py` is code; the table is `qa/demo/README.md:205-212`.
10. Say whether the release demos run against a development venv or the
    installed package (`run_demo.py:844` `--bridge-python`).
11. Rollout's "preview" mark and `CONTRIBUTING.md`'s `jiuwen+local` exception are
    in no phase.
12. Style: "mark ... as provided"; "disposable" and "not shipped" repeat; key the
    0.2 list by OQ; "five demos" vs "five live demos"; "0.2's" vs "Phase 0.3";
    say what upstream #122 is; Phase 3's runtime sentence as a requirement.

## Resolution (2026-12-19)

Status: resolved. The author chose "Apply all fixes". Every finding R1-R16 and
every Nit was applied to the target, except Nit 1's exact count, which is stated
as both counting methods (37 literals, 41 with wrappers). Decisions made by the
Elephant while applying: an outside MCP client authenticates by starting
`openSkydive --mcp`, which reads the token inside openSkydive's sandbox (R7);
the spike device's HarmonyOS version becomes the minimum (R12); a two-week limit
ends the driver search (R11); `_ax_read` is left out on HarmonyOS. No further
re-audit is allowed by the protocol; these fixes are unreviewed.
