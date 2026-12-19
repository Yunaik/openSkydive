# Stage 7: Critic Review

*   **Target:** `docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md`, FeatureRange lines 1-487
*   **Reviewers:** egm-design (feature-spec-standard): completed, 0 Blockers, 8 Major, 6 Nits.
    egm-structural (feature-spec-standard): completed, 0 Blockers, 3 Major, 7 Nits.
    egm-style (persona rules): completed, 0 Blockers, 7 Major, 15 Nits.
*   **Date:** 2026-12-19
*   **Verdict:** Not yet passing the feature-spec standard. No Blockers. After
    deduplication: 14 Major, 17 Nits.

Ids: `D` = design, `S` = structural, `T` = style (`T` for tone), then the
reviewer's own number.

## Major

1.  **The go/no-go gate covers only the driver** (D1, D5). Other open questions
    end the project just as surely: sideloading from GitHub, the overlay
    (transparent, click-through, out of capture), spawning nested Python
    processes, the permission to read and control other apps, system-wide idle
    time, swallowing Esc while another app has focus, and whether injected input
    resets the idle counter. The last three are not even Open Questions. Widen
    Phase 0 to every question that can stop the project, each with a named
    spike, the evidence it must produce, and a kill or descope result.
2.  **Developer mode cuts both ways** (D2, T7). hdc loopback is rejected because
    developer mode rules out a public download, but the Open Question on install
    says the chosen path may need developer mode too. State what happens then
    (developer preview, AppGallery back in scope, or stop) and re-check the
    rejection on its other reasons.
3.  **Moving the computer-use pin is unplanned in the feature spec** (D3).
    Upstream after `8f79c0b` changed read output (upstream #122), which the
    bridge parses as text, and every patch must be rebased. Make the pin move
    its own change, passing the live tests on macOS, Windows and Linux, before
    any HarmonyOS work depends on it. (The Detailed Implementation Plan already
    orders it this way; the spec sections do not say so.)
4.  **The two driver shapes affect safety** (D4; also Stage 5 #2). Esc Esc and
    patch 0003 assume a separate worker process that can be killed. An
    in-process pipeline has none. Require the out-of-process shape, or require
    reset behaviour that holds for both.
5.  **`cfg(unix)` also matches HarmonyOS** (D6). `src-tauri/src/` has 43
    `cfg(unix|windows)` uses in 12 files, including `remote.rs`'s owner-only
    token file mode, which NFR Security relies on, and `login_env.rs`. Extend the
    "no fall-through" rule to `cfg(unix)` and `cfg(not(windows))`, with a CI
    check on the ohos target.
6.  **Signing material on a self-hosted runner** (D7). No mitigation is given.
    Limit the runner to tag and release events, use a GitHub environment with
    required reviewers, wipe the workspace, and say whether the DevEco signing
    step is automated (Goal 1 says the release workflow builds and attaches it).
7.  **Capture exclusion may be stricter than needed** (D8). If the model only
    sees single-window captures, the overlay is not in them. State where model
    screenshots come from, and keep the hard requirement only for full-screen
    capture paths.
8.  **No Risks and Mitigations section** (S1). Risks are spread across Open
    Questions, the "Fails when" lines and NFRs, with no mitigations. Add one
    section: risk, impact, mitigation, gate.
9.  **Open Questions is incomplete** (S2). `sys.platform` on HarmonyOS, the Rust
    target's `target_os`/`target_env`, and the shell choice appear as unknowns
    in the body but not in the list. Phase 0 says the spike "answers four Open
    Questions", which do not match the list.
10. **The shell decision sits in Alternatives Considered** (S3). "Open decision"
    is a live fork, not a rejected option, and the Technical Plan's Shell section
    points forward to it. Move Shell A and B under Technical Plan > Shell as
    options decided in Phase 0.
11. **Acceptance criteria that cannot be checked** (T1). "Picks the right
    window", "before a risky step" (cite the gate rule in `gate.py`), "within
    the time the other systems allow" (give the number and its test).
12. **Seven forms of uncertainty marker** (T2). Use two: "(unverified)" for
    unchecked external claims and "(inference)" for deductions, once per claim.
13. **The contract check has no actor** (T3, T4, T5). Goal 5 reads as if the
    driver confirms itself. Name who records each item. Name the detection
    function and its module. In contract item 3, "through `execute`, ..." is
    ambiguous; cite `_INPUT_NAMES` (`code_loop.py:67`).
14. **Undefined terms** (T6; also Stage 6 #3, #4). jiuwenswarm, Orbit's
    `apps/harmony`, HNP, MCP, the pill, and how openJiuwen, jiuwen-cua and
    computer-use relate. Define each at first use.

## Nits

1.  Patch 0002 is described as required; `driver_patches.REQUIRED`
    (`driver_patches.py:17`, not :18) lists only 0003. The HarmonyOS build must
    apply patches through `scripts/computer_use_patches.py` (D-N1).
2.  "70 in 12 files": `target_os` is 45 in 7 files; `cfg(unix|windows)` is 43 in
    12. Correct it or say how it was counted (D-N2).
3.  "About 44 call sites" is 38; "about 30 Tauri commands" needs an exact count
    (D-N3, T9, S-N1).
4.  `scripts/read_engine_build.py:32-36` is in computer-use, not openSkydive.
    `gate.py:220` is `GLOBAL_INPUT_METHODS`, not `execute_global` (D-N4).
5.  The 1.5x performance target needs reference hardware (or the same device) and
    a unit, per step or per task (D-N5, T21).
6.  Rollout: say what ends the preview label beyond two releases. Data folder:
    `/storage/Users/currentUser` is shared, not app-private; say which folder,
    since it decides who can read the MCP token (D-N6).
7.  Bridge counts: the table lists 21 files with `x11.py`; Phase 2 step 8 lists
    20 without it; `shell_ui.py` is both "not used" and given a case (S-N1).
8.  Open Questions comes before the CUJs and the Technical Plan it cites (S-N2).
9.  Number the Open Questions (OQ1..n) so they can be cited (S-N3).
10. Bold labels act as sub-headings in Shell, and a numbered list restarts at 5
    under one (S-N4).
11. The divider before NFRs isolates them; drop it or move NFRs after the
    Technical Plan (S-N5).
12. The woshipm.com write-up has no URL; one path is shortened with `...`
    (S-N6).
13. Wrapping, "(Proposed target" capital, "(Detailed Implementation)" vs the
    section title (S-N7).
14. "Not verified by us", "we found no ...": give search scope and date (T8).
15. Small wording: "so that" for a consequence (T10), "3.11 to 3.13" vs
    "3.11-3.13" (T11), "the five live demos' equivalents" (T12), "and the others
    in Settings" (T13), "three programs" includes the driver (T22).
16. Decide or move: Voice non-goal is conditional (T14); patches "made
    unnecessary upstream" or not (T16); "glass where available" (T17).
17. Unsourced claims: Tauri OHOS "future", "HarmonyOS developers already use",
    "normal users do not turn on", "Huawei's agent already has system rights";
    mark unverified or cite (T19). Also "hand-made folder" (T18), "Xiaoyi /
    Jarvis" (T20), the contract preamble sentence (T15).
