# Stage 6: Comprehension Test

*   **Target:** `docs/superpowers/specs/2026-12-19-harmonyos-pc-design.md` (FeatureRange 1-487, DetailedRange 488-699)
*   **Reviewer:** egm-comprehension (fresh context), no document standard
*   **Date:** 2026-12-19
*   **Verdict:** 0 Blockers, 4 Major, 6 Nits. Every section could be paraphrased.

### What this proposes

A fourth openSkydive build for HarmonyOS PC, released like the others (a GitHub
release asset in `SHA256SUMS` and a fourth README button). It needs a new
HarmonyOS PC driver in public jiuwen-cua against a nine-item driver contract;
HarmonyOS cases in the Python bridge and agent, all through one detection
function so nothing falls through to Linux; and a shell that can draw a
transparent, click-through overlay kept out of screenshots, built on Tauri's
community OHOS branch (Shell A) or as a native ArkTS app with ArkWeb (Shell B).
Work is gated: first a driver contract check and a platform spike on a real
device, then upstream computer-use changes and the pin bump, then bridge, shell,
build and release, and docs. The safety parts (gate, arbiter, hands-off, Private
mode) must work before anything ships.

### How the existing system works, per this document

openSkydive runs four kinds of process. A Tauri shell (Rust, TypeScript UI in a
webview) has the overlay, hotkeys, tray, key store and an MCP listener on
127.0.0.1. It starts a Python bridge and talks to it in JSON lines over
stdin/stdout. The bridge runs the agent and its safety parts, and starts the
computer-use MCP server through `sys.executable`; that server's worker runs
model-written Python against the SDK. The engine sends requests to a native
driver per OS (Swift, C#, Python AT-SPI), which openSkydive pins by commit and
patches locally. Every layer picks behaviour by `sys.platform` or
`cfg(target_os)`. The only public HarmonyOS code is a phone backend that another
computer drives over hdc.

## Findings

1.  **Major: what Phase 0 checks if there is no driver.** Open Questions, Goal 5,
    Phase 0 item 1, Phase 1 item 3. The plan checks the contract against a driver
    that may exist only privately, then creates `os_adapter/harmonyos_pc/`. A
    reader cannot tell whether the private driver is published or a new one is
    written, or what Phase 0 does when no driver is found. Write the "no driver"
    branch down.
2.  **Major: the stop rule leaves out "partial" and items 1, 4, 6, 7, 9.** Phase 0
    item 1. Only "missing among 2, 3, 5 or 8" stops the plan. Item 1 (window
    list), 6 (coordinates) and 9 (patch behaviour, which Esc Esc needs) look as
    essential. State what "partial" does and why the set is 2, 3, 5, 8.
3.  **Major: "HNP" is undefined.** Build item 2, Rejected: rewrite the bridge,
    Phase 4 item 15. Its relation to `.hap` matters, because the install Open
    Question is about `.hap` while the runtime ships as an HNP.
4.  **Major: "Orbit" is undefined.** Shell B mechanism. Cited as evidence that the
    Shell B structure works, with no repository or path.
5.  **Nit: file counts disagree.** The Bridge changes table lists 21 files
    including `x11.py`; Phase 2 item 8 lists 20 without it. Item 8 gives
    `shell_ui.py` a case; the table says it is not used.
6.  **Nit: overlay parts are not described.** "The bar, the pill, the guide layer
    and the screen ring": one line each on what they show.
7.  **Nit: Private mode and the arbiter are assumed known.** Goal 3. Define them in
    one clause each.
8.  **Nit: two spellings of the ohos target.** `aarch64-unknown-linux-ohos` (Rust)
    and `aarch64-linux-ohos` (Python/C). Say both are deliberate.
9.  **Nit: `current()` with no marker.** Phase 1 item 1. State that `CUA_PLATFORM`
    alone is enough if the spike finds no marker.
10. **Nit: "the reviewed build" and "before a merge".** Goal 2. Name the live-demo
    gate (`scripts/test-live.sh`, `qa/`).
