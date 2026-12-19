# openSkydive for HarmonyOS PC

*   **Author:** Kai
*   **Status:** Reviewed; ready for Phase 0 (review record in
    [2026-12-19-harmonyos-pc-review/](2026-12-19-harmonyos-pc-review/README.md))
*   **Date:** 2026-12-19

--------------------------------------------------------------------------------

## Overview

openSkydive is a desktop agent for macOS, Windows and Linux. A person presses a
hotkey, says or types a task, and an agent reads the apps on screen and clicks
and types through them to do it. A glass overlay at the top of the screen shows
each step, and Esc Esc stops the agent at any time.

This document specifies a fourth version, for HarmonyOS PC (Huawei's laptops and
desktops; the minimum HarmonyOS version is the one Phase 0 runs on). It describes every part a HarmonyOS PC build
needs, which of them exist today, the interfaces between them, and the Phase 0
checks that decide whether the build is possible. The later phases are outlined
here and specified after Phase 0 records its results.

The release looks the same as the other three: a fourth "Download for HarmonyOS"
button in the README's Download section and a fourth installer attached to every
GitHub release, listed in `SHA256SUMS`.

### Terms

*   **computer-use** (also called jiuwen-cua): openJiuwen's open-source
    computer-use project (`github.com/openJiuwen-ai/computer-use`). It contains
    the engine (`computer_use_engine`), the agent package
    (`computer_use_agent`), the MCP server (`computer_use_mcp`) and one native
    driver per desktop system. openJiuwen is the agent framework it builds on.
*   **MCP** (Model Context Protocol): the tool protocol between an agent and a
    tool server. openSkydive uses it twice: its bridge talks to the computer-use
    MCP server, and other agents can drive openSkydive through its own MCP
    listener.
*   **jiuwenswarm**: another openJiuwen app (`openJiuwen-ai/jiuwenswarm`). Its
    HarmonyOS PC app ships a Python runtime today (`scripts/build-harmony.sh`,
    `scripts/harmony_entry.py`). This plan follows its packaging.
*   **Orbit**: ThinkFlowLab's agent workbench (`ThinkFlowLab/orbit`). Its
    `apps/harmony/` folder is an ArkTS HarmonyOS app with a web view.
*   **HAP and HNP**: a HAP (`.hap`) is a HarmonyOS app package. An HNP is a
    HarmonyOS native package: command-line programs and libraries that travel
    inside a HAP and are installed with it. jiuwenswarm ships Python as an HNP
    (`build-harmony.sh:142,157-158`).
*   **Overlay parts**: the bar (the input field at the top of the screen), the
    pill (the line under it that shows the current step), the guide layer
    (markers drawn over the target app) and the screen ring (a coloured edge
    around the screen, amber while the agent waits for an answer).
*   **Safety parts**: the gate (`gate.py`) decides whether each model-written
    call runs, must be confirmed by the person, or is refused. The arbiter
    (`arbiter.py`) keeps the run's pause, resume and stop state and admits the
    next step only while no pause or stop is in force. Hands-off (`hands_off.py`) pauses the
    agent when the person touches the mouse or keyboard. Private mode
    (`scope.py`) limits the agent to the one app the person shares.

## The Problem

openSkydive cannot run on HarmonyOS PC today. Each of its three parts lacks a
HarmonyOS build:

1.  **The driver.** openSkydive sees and controls apps through computer-use. Its
    desktop drivers exist for macOS (Swift), Windows (C#) and Linux (Python)
    only. `computer_use_engine/paths.py` (`native_driver`) and
    `computer_use_engine/native/connection.py:189` refuse any other platform. The
    public HarmonyOS code, merged on 2026-12-19 (`b8f8411`), is a phone backend
    that a second computer drives over hdc (Huawei's debug bridge). It rejects
    window selection and menus
    (`os_adapter/harmonyos/src/computer_use_harmonyos/pipeline.py:52-59`) and
    every mouse button except left (`pipeline.py:280-281`). A HarmonyOS PC driver
    may exist in a private repository. On 2026-12-19, no branch, tag or merge
    request on GitHub or GitCode had one.
2.  **The app shell.** The overlay, hotkeys, tray and settings are a Tauri 2 app
    (Rust and TypeScript). Tauri has no HarmonyOS target in its mainline
    releases. A community OHOS branch is reported to run on a MateBook Pro with
    HarmonyOS 7 (a woshipm.com write-up; unverified).
3.  **The bridge.** The agent runs in a Python 3.12 process that the app
    starts. Eighteen of its files read `sys.platform` (38 reads at `7312caf`).
    Python on HarmonyOS may report `linux` (unverified). If it does, the bridge
    takes its Linux and X11 paths. Those paths do not exist on HarmonyOS.

The person affected is a HarmonyOS PC owner who wants a computer-use agent on
their own machine. A search of GitHub, GitCode and Huawei's developer site on
2026-12-19 found no computer-use agent for HarmonyOS PC. Xiaoyi (Huawei's
assistant) has document and meeting features on HarmonyOS PC; the same search
found no public statement that it operates other apps' interfaces on a PC.

## Goals

1.  **A downloadable installer.** Every openSkydive release from the first
    HarmonyOS version on has a HarmonyOS PC installer as a GitHub release asset,
    with its line in `SHA256SUMS`, and the README Download section has a fourth
    button for it beside macOS, Windows and Linux. The release workflow
    (`.github/workflows/build.yml`) builds, signs and attaches it with no manual
    step. Releases are created as drafts that a person publishes
    (`build.yml:160`); a failed HarmonyOS job leaves the asset out of the draft
    and shows as a failed job on the tag's run.
2.  **Same behaviour as the other three.** On a HarmonyOS PC, the five live
    demos (`inbox`, `calc`, `form`, `export`, `whiteboard`, run by
    `qa/demo/run_demo.py`; `CONTRIBUTING.md` requires them before every merge)
    pass on the build under review.
3.  **Safety parts work before the agent does.** The gate, the arbiter, Esc Esc,
    hands-off and Private mode behave on HarmonyOS as their tests define them on
    the other systems. A build where any of them cannot work is not released.
4.  **One driver, upstream.** The HarmonyOS PC driver lives in computer-use
    (public), beside the macOS, Windows and Linux drivers, and openSkydive pins it
    by commit as it pins the others (`scripts/computer-use.ref`). openSkydive
    contains no private driver code. If upstream does not accept the driver in
    time, openSkydive pins a public fork branch by commit, which
    `scripts/computer-use.ref` already allows. The pin move to a commit with
    HarmonyOS support lands first, as its own change that passes the five live
    demos on macOS, Windows and Linux.
5.  **Phase 0 decides go or stop.** Before any product code, the Phase 0 spikes
    answer every Open Question whose answer can stop the project, and record the
    result in this document.
6.  **Same model choice.** Every model provider in openSkydive's Settings
    (`src/settings/`) works on HarmonyOS, with keys kept in the system's secure
    store.

## Non-Goals

1.  **HarmonyOS phones and tablets.** Phones are a separate product shape
    (touch, one app in front). The phone backend in computer-use is not used here.
2.  **Driving a HarmonyOS PC from another computer.** The agent runs on the
    HarmonyOS PC it controls. hdc from a Mac is a development and test tool only.
3.  **AppGallery listing in the first version.** Distribution starts as a GitHub
    download. A store listing is a later decision that depends on Huawei's review
    policy for apps that control other apps. OQ2 can bring it back into scope.
4.  **The local vision model** (`locate`, GUI-Actor-2B). It is optional on the
    other systems and needs PyTorch or MLX, which are not known to run on
    HarmonyOS. The shell sets `OPENSKYDIVE_LOCATE=off`, which turns off every
    bridge feature that needs it (`locate_model.py:40,205-206`).
5.  **Using Huawei's on-device GUI agent** (Xiaoyi, internal name Jarvis, as
    jiuwenswarm's `xiaoyi_gui_tool.py` uses it). It would bypass openSkydive's
    own agent, gate and overlay.

Voice input depends on OQ11.

## Critical User Journeys (CUJs)

### CUJ 1: Download and first launch

*   **Given**: A HarmonyOS PC on the minimum supported HarmonyOS version or later, and the
    openSkydive README.
*   **When**: The person presses "Download for HarmonyOS", installs the file and
    opens openSkydive.
*   **Then**: The setup window asks for the permissions the driver needs (opening
    the system page for each) and a model key, and skips any it already has. The
    "First launch" table row for HarmonyOS describes every system prompt the
    person sees. The download matches its `SHA256SUMS` line.

### CUJ 2: Run a task

*   **Given**: openSkydive set up, a model key stored, two app windows open.
*   **When**: The person presses the hotkey, types "Add a row for Sarah's two
    monitors to the purchase sheet" and presses Enter.
*   **Then**: The pill shows each step. The agent reads, clicks and types in the
    window of the app the task names. Before a call the gate marks as needing
    confirmation (for example sending a message), the screen ring turns amber and
    the agent waits for an answer. The overlay does not appear in the screenshots
    sent to the model.

### CUJ 3: Take back control

*   **Given**: A task in progress.
*   **When**: The person moves the mouse or types, or presses Esc twice within
    1000 ms (`esc_esc.rs:5`).
*   **Then**: Touching the mouse or keyboard pauses the agent until the person
    resumes it. Esc Esc stops the run, and the arbiter admits no later step of
    that run (`test_arbiter.py:66`).

### CUJ 4: Another agent drives openSkydive (MCP)

*   **Given**: openSkydive running on a HarmonyOS PC, and an MCP client on the
    same machine.
*   **When**: The client calls `run_task` with a task.
*   **Then**: The task runs in the app with the same overlay, gate and stop as a
    task typed by the person.

## Technical Plan (Architecture)

### Shape on HarmonyOS PC

openSkydive runs as four kinds of process. All four must start and run inside
the installed app on HarmonyOS. Paths are at openSkydive `7312caf` and
computer-use `8f79c0b` (the pinned commit) unless marked. The diagram assumes
that a native child of the bundled Python can make the system calls the driver
needs, and that the bridge can read idle time itself. OQ17 tests both; until it
does, the shape is provisional.

```text
HarmonyOS PC, one installed app
+------------------------------------------------------------------+
| 1. Shell (native)                                                |
|    overlay windows, hotkeys, tray, settings, key store,          |
|    MCP listener on 127.0.0.1 (remote.rs)                         |
|    hosts the overlay UI (src/, TypeScript) in a web view         |
|      |                                                           |
|      | stdin/stdout, one JSON event per line                     |
|      | (protocol/fixtures.jsonl)                                 |
|      v                                                           |
| 2. Bridge (Python 3.12 from the bundled runtime)                 |
|    agent, gate, arbiter, hands-off, scope                        |
|      |                                                           |
|      | MCP over stdio: sys.executable -m computer_use_mcp        |
|      | (computer_use_agent/config.py:63-71)                      |
|      v                                                           |
| 3. computer-use MCP server and its worker (Python)               |
|    the worker runs model-written Python against the SDK          |
|    (interface_adapter/mcp/runtime.py)                            |
|      |                                                           |
|      | engine requests on the wire protocol                      |
|      | (computer_use_engine/native/port.py:36)                   |
|      v                                                           |
| 4. HarmonyOS PC driver   NEW                                     |
|    a native child process, as on macOS, Windows and Linux        |
+------|-----------------------------------------------------------+
       v
  HarmonyOS system services: window manager, accessibility,
  input injection, screen capture, permissions
```

The driver is a separate process because Esc Esc and patch 0003 depend on
ending a worker and every process it started (`jiuwen_agent.py:216-218`). An
in-process driver, as the upstream phone backend is
(`os_adapter/harmonyos/src/computer_use_harmonyos/`, re-exported by
`computer_use_engine/devices/harmony_phone.py`, `b8f8411`), would leave no
process to end.

The app must be allowed to start nested child processes, including a Python
interpreter that runs code the model writes (OQ5). The agent starts the MCP
server with `sys.executable` (`computer_use_agent/config.py:63-71`). That value
comes from how the interpreter is started. OQ5 records it inside the bridge
and checks that `subprocess` can run it.

The MCP server and the processes it starts do not inherit the bridge's
environment. `computer_use_agent/connection.py:128-146` builds theirs from OS
basics, the `COMPUTER_USE_*` variables, a fixed desktop list (`_DESKTOP_ENV`,
`:20-31`) and `config.env`. Every other variable that processes 3 and 4 need on
HarmonyOS (the certifi variables, and any loader variable such as
`LD_LIBRARY_PATH` or `PYTHONHOME` that OQ5 finds) is added to `config.env` by
the bridge through `with_driver_env` (`jiuwen_agent.py:77-84`). jiuwenswarm
passes children a full copy of its environment (`harmony_entry.py:93`). Its
evidence that nested Python works does not cover this case.

### Platform detection

The bridge, the agent package and the engine each choose behaviour by
`sys.platform` in their own process. Examples: `native_driver`
(`computer_use_engine/paths.py:260-288`), `connection.py:189`,
`build_idle_probe` (`computer_use_agent/activity.py:87-96`) and the system prompt
(`computer_use_agent/prompt.py:171`). If Python on HarmonyOS reports `linux`
(OQ8), each of these takes its Linux path, and `native_driver` starts the Linux
AT-SPI driver.

The shell sets `COMPUTER_USE_PLATFORM=harmonyos` for every child it starts.
The name has the `COMPUTER_USE_` prefix so that it reaches processes 3 and 4
with no bridge change: the agent passes variables with that prefix to the MCP
server (`computer_use_agent/connection.py:138-140`). jiuwenswarm uses the same method with its own variable
(`JIUWENSWARM_RUNTIME_PLATFORM=harmony`, `scripts/harmony_entry.py:154`).
computer-use reads the variable in one function that its engine and agent
package import. The required `bridge` CI job installs no computer-use
(`.github/workflows/tests.yml:114,118`), and the bridge imports computer-use only from
function bodies, directly or through `jiuwen_rails` (imported at
`jiuwen_agent.py:265`). The few bridge files that branch therefore read the variable
themselves. Every branch that runs on HarmonyOS gets an
explicit `harmonyos` case; none may fall through to Linux. computer-use accepting
`COMPUTER_USE_PLATFORM` as a public variable is part of the upstream change.

### The driver contract

The contract lists the engine requests the driver must answer and the
capabilities it must report. Phase 0.1 records each item as provided, partial or
missing. Items 1 to 9 are driver work; item 10 is engine work.

1.  **App and window list.** Running apps with names and process ids, each
    app's windows with title and frame, and which window has focus
    (`directory`, `app_changes` in `NativePort`).
2.  **Read a chosen window.** The accessibility tree of a window chosen by
    app and title, with roles, names, values, states and frames, and a
    screenshot of that window at a known scale (`begin_read`, `nodes`,
    `query_nodes`, `capture`, `wait_for_change`). The phone backend rejects
    window selection (`os_adapter/harmonyos/src/computer_use_harmonyos/pipeline.py:52-59`, `b8f8411`).
3.  **App input.** Every SDK method in `_INPUT_NAMES`
    (`bridge/openskydive_bridge/code_loop.py:67`), including right click,
    drag, Unicode typing and keys with modifiers. A new method that sends input
    is added to `_INPUT_NAMES` and to the gate's method sets before release.
4.  **Global input.** Input not tied to an app, which the gate guards
    (`GLOBAL_INPUT_METHODS`, `gate.py:220`) and the MCP server enables with
    `--allow-global-input`.
5.  **Foreground.** Bring an app or window forward, report when focus moved
    elsewhere, and return focus after a step (`reopen_application`,
    `finish_foreground_return`). The bridge's `foreground.py` reads the front app
    with ctypes on Windows, `/usr/bin/lsappinfo` on macOS (`foreground.py:88-91`)
    and `x11.py` on Linux.
6.  **Points and coordinates.** `locate_point`, and one coordinate space for
    window frames, screenshots and input. Item 6a is that space on one display;
    item 6b is the same space across several displays.
7.  **Capabilities.** The driver reports what it supports (`capabilities`),
    including whether it gives text found in pictures (`nativeVisualText`,
    `computer_use_engine/client/computer.py:761-774`). Without that text the
    prompt turns visual references off, as it does on Linux (`prompt.py:171`).
8.  **Held input is released when a worker resets.** Esc Esc depends on it
    (`jiuwen_agent.py:216-218`).
9.  **Processes a call started end with it.** `driver_patches.require()` refuses
    to start the agent without patch 0003 (`driver_patches.py:17`,
    `real_agent.py:160`). The patch changes shared engine and worker files, reads
    `/proc` and uses `killpg`. The HarmonyOS runtime applies openSkydive's
    patches like the other runtimes, and patch 0003 needs a HarmonyOS case that
    lists and ends those processes.
10. **Platform name.** The driver reports `platform` in its hello message
    (`computer_use_engine/native/connection.py:127`), and the engine branches
    on that string, not on `sys.platform`, in about 30 files. The Rust read engine
    rejects an observation whose platform is not `macos`, `windows` or `linux`
    (`computer_use_engine/interaction/read/accessibility/src/wire_value.rs:113-117`),
    and `facts/query.rs:201-205` and `facts/provider.rs:55,473` treat any other
    value as unreachable. The PC
    driver reports `harmonyos`, and the upstream change adds a `harmonyos` case
    to each of those branches in Python and Rust. Reporting `linux` is not an
    option: it sends reads down the AT-SPI paths (`facts/provider.rs:92-103`).
    Item 10 is never a stop, because the fork route of Goal 4 can always do
    this engine work; Phase 0.1 records whether the computer-use maintainers
    accept `harmonyos` as a platform value.

The phone backend gets its input and pictures through hdc shell tools
(`uitest uiInput`, `hidumper`, a UITest extension: `input.py:173`,
`arkui.py:17`, `frames.py:39`, `b8f8411`). An installed app does not run with
hdc shell rights (inference). The PC driver must reach the same functions
through APIs an installed app may use (OQ4).

### Outside the driver: computer-use agent package

These run in the bridge's process and are not driver calls:

1.  **Idle time.** `build_idle_probe` (`computer_use_agent/activity.py:87-96`)
    reads the time since the last real input through ctypes on macOS, Windows
    and X11, and returns nothing elsewhere. `hands_off.py:106-115` then switches
    pause-on-input off. Goal 3 needs a HarmonyOS case here (OQ6).
2.  **The agent's own input.** Pause-on-input ignores the agent's input by
    time windows around each act (`hands_off.py:90-94`). On HarmonyOS, injected
    input must either not reset the idle time or fall inside those windows (OQ6).
3.  **Model-code deny list.** `code_loop.py:71-74` refuses model code that
    names OS input libraries (Quartz, AppKit, pyautogui, pynput). Any HarmonyOS
    input binding Python can import is added there.

### Shell

The shell is `src-tauri/` today. On HarmonyOS it must provide everything below,
whichever option Phase 0.3 chooses. It starts the bundled interpreter by a path
that `sys.executable` then reports, and sets the bridge's environment:
`COMPUTER_USE_PLATFORM=harmonyos`, `OPENSKYDIVE_LOCATE=off`, `SSL_CERT_FILE` and
`REQUESTS_CA_BUNDLE` pointing at certifi's bundle (see Build item 2), and any
loader variable the interpreter needs to start (OQ5).

#### Windows

`build_overlay_windows` (`src-tauri/src/app.rs:811-892`) builds seven overlay
windows: three with a web view (`BAR`, `INK`, `MASCOT`, `app.rs:812-864`) and
four ring strips without one (`app.rs:869-890`, drawn by `ring.rs`). The welcome
window (`app.rs:766`) and the settings window are ordinary windows. Each overlay
window needs:

| Need | Bar | Ink | Mascot | Ring strips |
| --- | --- | --- | --- | --- |
| Borderless | yes | yes | yes | yes |
| Background | transparent, glass where the system offers it | transparent | transparent | solid colour (`set_background_color`, `opaque_layer`, `app.rs:909-916`) |
| Always on top, absent from the taskbar, on all workspaces | yes | yes | yes | yes |
| Mouse | clicks pass through except on its controls, switched at run time (`click_through`, `app.rs:407`) | never takes the mouse (`keep_click_through`, `app.rs:867`) | takes clicks | never takes the mouse (`app.rs:889`, `show_click_through` at `:935`) |
| Focus | takes keyboard focus and returns it (`src/ui/shellSync.ts`) | not focusable (`app.rs:843`) | focusable, not focused when shown (`focused(false)`) | not focusable (`app.rs:878`) |
| A click works without first focusing the window (`accept_first_mouse`) | yes (`app.rs:824`) | n/a | yes (`app.rs:861`) | n/a |
| Excluded from screen capture (`content_protected`) | yes | yes | yes | yes |

Capture exclusion is required because the engine can capture the whole desktop
(`computer_use_engine/interaction/read/acquisition/images/desktop/passes/collect_desktop_pixels.py:24-25`),
and because the bar, ink and mascot can lie over the window the agent captures
(inference). Without it the model sees the overlay (OQ3).

#### System functions

1.  Global hotkey while another app has focus (`shortcuts.rs`), and Esc Esc
    (`esc_esc.rs`). While a task runs, the shell holds Esc as a global shortcut
    so that Esc Esc can stop it, and a held shortcut never reaches other apps.
    The bridge asks the shell to let Esc go while a step presses keys, and to
    take it again when the step ends (`key_hold.rs:1-3`). The shell therefore
    releases and takes Esc at run time, once per step that presses keys (OQ7).
2.  Return focus to the person's app after the bar is used (`focus.rs`).
3.  Tray item with a menu.
4.  Key store. `keys.rs` uses the `keyring` crate, which has no HarmonyOS
    backend (`src-tauri/Cargo.toml`). `login_env.rs` reads keys from a login
    shell, which a HarmonyOS app does not have (OQ10).
5.  Start at login (`login_item.rs`), update check (`update.rs:62-66` names an
    asset per system; `Os::current()` at `update.rs:54` maps any unknown system
    to Linux and would offer the `.deb`), setup checks (`doctor.rs`) and the
    permissions window (`permissions.rs`, macOS only today).
6.  Child processes: the bridge, and `running_apps.rs`'s own Python.
7.  MCP listener on 127.0.0.1 with a token file readable only by openSkydive
    (`remote.rs:186-203`, `:244`), and the `openSkydive --mcp` entry
    (`mcp_mode.rs`). An MCP client in another app does not read the token: it
    starts `openSkydive --mcp`. That command runs inside openSkydive's sandbox,
    reads the token there and relays the client's stdio (OQ9). It starts the
    bridge's MCP server with no added environment (`mcp_mode.rs:148-149`), as
    the doctor (`doctor.rs:415`) and `running_apps.rs:26` start Python. On
    HarmonyOS each of these sets the same environment as the bridge start.
    Each also sets `OPENSKYDIVE_MCP_FILE`, which the shell (`app.rs:1467`) and
    `app_link.py:11` both read, so that both sides use one token path.

#### Overlay UI host interface

The UI in `src/` invokes about 40 distinct Tauri commands (37 written as
`invoke("name")` literals, 41 counting calls through wrappers)
and listens to Tauri events. It reaches Tauri through the `Shell` interface
(declared in `src/transport/tauriTransport.ts`, implemented in
`src/transport/tauriShell.ts`), a direct `invoke` import
(`src/settings/tauriSettingsApi.ts:1`, 17 settings commands: 13 `invoke`
literals and 4 calls through `notesCall`) and the `inTauri()`
check (`src/main.ts:28,34,37`). Its `Platform` type is
`"mac" | "windows" | "linux"` (`src/core/shortcuts.ts:16`), with the Rust source
of truth in `src-tauri/src/shortcuts.rs:19-45,70-80`. The UI gains a `harmonyos`
platform.

#### Shell options (Phase 0.3 decides)

Two options can host the existing overlay UI. Both need every item above.

**Shell A: a Tauri 2 OHOS port.**

*   **Mechanism**: `src-tauri/` stays the one shell for all four systems. Rust is
    built for `aarch64-unknown-linux-ohos` (a Rust tier-2 target) with the
    OpenHarmony SDK's native toolchain from DevEco, and loads as a library inside
    a HarmonyOS app that has a web view. The shell has 45 `cfg(target_os)` uses
    in 7 files, 37 `cfg(unix)`/`cfg(windows)` attributes in 10 files, and
    `cfg!(windows)` checks in `app.rs:142`, `doctor.rs:405,415`,
    `mcp_mode.rs:52,149` and `running_apps.rs:26`. If the target sets
    `target_os = "linux"` and `target_family = "unix"` (OQ8), all of them match
    HarmonyOS. Each one that runs there gets an explicit HarmonyOS case.
    `remote.rs`'s owner-only token file mode is one of them, and its HarmonyOS
    case is an acceptance point for Shell A.
*   **Which port**: none is named yet. The woshipm.com write-up reports a
    community OHOS branch running on a MateBook Pro with HarmonyOS 7
    (unverified). Phase 0.3 searches GitHub and GitCode for a Tauri 2 OHOS port,
    records its repository and commit, and builds a minimal app that hosts
    `src/` from it.
*   **Pros**: One shell codebase. The overlay UI keeps its Tauri commands and
    events unchanged.
*   **Cons**: A port outside mainline Tauri, with an unknown maintainer. Tauri's
    `content_protected`, `set_ignore_cursor_events`, tray and global-shortcut
    plugin may have no OHOS implementation, and each missing one is
    Rust-to-ArkTS code in the port.
*   **Fails when**: No port builds for `aarch64-unknown-linux-ohos`, the port
    stops tracking Tauri 2, or its window layer cannot set the window needs.

**Shell B: native ArkTS shell with ArkWeb.**

*   **Mechanism**: A new HarmonyOS app (`harmonyos/` beside `src-tauri/`) in
    ArkTS. ArkWeb hosts the three web-view overlay windows from `src/`; the four
    ring strips are drawn in ArkTS. ArkTS calls HarmonyOS window, hotkey and
    key-store APIs directly, provides the UI's host interface through a
    JavaScript adapter, and starts the bridge as a child process. Orbit's
    `apps/harmony/` gives the project layout and the ArkWeb `javaScriptProxy`
    pattern (`entry/src/main/ets/shell/OrbitWeb.ets:308`). It does not give
    signing (`build-profile.json5` has `"signingConfigs": []`), a PC device type
    (`entry/src/main/module.json5:7` lists `phone` and `tablet`) or child
    processes.
*   **Pros**: Direct access to every HarmonyOS API, with no port in between. The
    tools are Huawei's own (DevEco, hvigor).
*   **Cons**: A second shell. Settings, history, hotkeys, keys, the MCP listener
    and the rest of the 31 Rust files in `src-tauri/src/` are written again in
    ArkTS and must change in step with every shell change on the other systems.
*   **Fails when**: The two shells drift apart, or the JavaScript adapter cannot
    keep up with the overlay's event rate during a task.

### Bridge changes

With `OPENSKYDIVE_LOCATE=off`, the locate and `watch_and_click` features are
off: `jiuwen_local_tools.py:147-150` offers them only when
`locate_model.choose()` returns a backend. Their modules are still imported
(`jiuwen_agent.py:222` imports `jiuwen_local_tools`, which imports
`watch_click`, which imports `shell_ui` at `watch_click.py:65`). They must
import cleanly on HarmonyOS. Their reads that run at import compare with
`win32` or `darwin` and are false on HarmonyOS: the module constants
`QUICK_CLICK` (`watch_click.py:243`) and `_PIPE_THREAD` (`screen_stream.py:139`),
and the `system=sys.platform` default arguments (`locate_model.py:163,197`,
`run_log.py:33`). The HarmonyOS tests set the platform before import, because
setting it after import does not change those defaults.
Each of the 18 bridge files that read `sys.platform` has a row below:

| File | HarmonyOS case |
| --- | --- |
| `foreground.py` | The front-app reader returns the driver's answer (contract item 5) or None, never `_x11_front` (`foreground.py:176-178`). `jiuwen_agent.py:234-237` calls the reader on every build. Windows uses ctypes (`foreground.py:95-135`), macOS `/usr/bin/lsappinfo` (`:88-91`, with `/usr/bin/open` at `:74` to bring an app back), Linux `x11.py` |
| `pointer.py` | Its ctypes calls (`pointer.py:168-185`) are replaced by driver calls or a HarmonyOS API (OQ4 decides which); `screen_size` returns overlay points |
| `jiuwen_agent.py` | `area_possible` (`:96`) answers false on HarmonyOS |
| `app_link.py:60-65`, `mcp_server.py`, `run_log.py` | Data folder, token file and run logs in a folder only openSkydive can read (OQ9). jiuwenswarm's last `HOME` fallback, `/storage/Users/currentUser` (`harmony_entry.py:151`), is shared and does not qualify |
| `stdio.py:36` | Pipe reading as on Linux and macOS (the branch is Windows-only) |
| `shell_ui.py`, `x11.py` | Imported but never called on HarmonyOS; a test checks that importing them opens no X11 connection |
| `local_status.py` | With locate off, `status()` returns at `:92-95` with locate and `watch_and_click` off and the reason "turned off with OPENSKYDIVE_LOCATE", before it uses the platform it read at `:90`. No HarmonyOS case; a test checks that result |
| `jiuwen_local_tools.py` | Offers no locate or `watch_and_click` tool on HarmonyOS (`:147-153`) |
| `locate_model.py`, `locate_torch.py`, `watch_click.py`, `watch_area.py`, `area_stream.py`, `frame_source.py`, `screen_stream.py`, `screen_text.py`, `same_control.py`, `desk_input.py` | Not called with `OPENSKYDIVE_LOCATE=off`. A test sets the platform to `harmonyos`, checks that the tool list offers none of their tools, and imports each one without starting a process |

`jiuwen_agent.py` needs no change to pass `COMPUTER_USE_PLATFORM` on: the agent
already passes every `COMPUTER_USE_*` variable from the bridge's environment to
the MCP server (`computer_use_agent/connection.py:138-140`).

The system prompt chooses visual references by `sys.platform`
(`prompt.py:171`) and is built before the driver reports capabilities
(`jiuwen_agent.py:246`). On HarmonyOS it turns visual references off, as on
Linux, unless 0.1 records that the driver gives `nativeVisualText`.

### Build, signing and distribution

1.  **Runtime.** The bundled runtime is one CPython 3.12
    (`scripts/bundle-runtime.sh:35,42-43`, which installs it with
    `uv python install 3.12`). openSkydive knows of no CPython build for
    `aarch64-linux-ohos` (the C toolchain's name for the target Rust calls
    `aarch64-unknown-linux-ohos`). The first candidate is the CPython 3.12 in
    jiuwenswarm's HNP, whose packages sit in `lib/python3.12/site-packages`
    (`build-harmony.sh:97`) (OQ13). The runtime build installs openjiuwen's whole
    requirement set and then removes `scripts/left-out-packages.txt`
    (`bundle-runtime.sh:55-67`). Every native package in that set must therefore
    install for the target, including ones removed later, such as kiwisolver and
    contourpy. Phase 4 chooses between that order and an explicit list installed
    with `--no-deps`, as jiuwenswarm installs itself before its `harmony`
    dependency list (`pyproject.toml:63-103`, comment at `:66`).
    The Rust read engine `_ax_read` is required: `require_read_engine()` raises
    without it
    (`computer-use: computer_use_engine/interaction/read/accessibility/_native.py:11-23`),
    and every `nodes` read decodes through it (`native/transport.py:765`). It is
    built for `aarch64-unknown-linux-ohos`. `scripts/read_engine_build.py` has no
    ohos target (`:31-37`) and names glibc Linux as its Linux host (`:25-28`);
    OpenHarmony's C library is musl-based (inference).
2.  **Packaging.** jiuwenswarm packs a runtime folder built outside the script
    (`build-harmony.sh:18,25,90-101`) with `hnpcli pack` on the device (`:27,142`)
    and copies the result into its app project (`:157-158`). Its step 4
    (`:188-205`) asks the person to sign and build in DevEco by hand; the
    `hvigorw assembleHap` line (`:202`) is printed advice. Neither jiuwenswarm nor
    Orbit shows signing with no person present (OQ14). HarmonyOS has no system CA
    store, and
    `harmony_entry.py:160-176` sets `SSL_CERT_FILE` and `REQUESTS_CA_BUNDLE` from
    certifi; openSkydive's shell does the same, or every HTTPS model call fails.
3.  **Build machine.** HNP packing runs with `hnpcli` on the device
    (`build-harmony.sh:27,142`). Whether a GitHub Actions runner runs on
    HarmonyOS PC, and whether `hnpcli` and hvigor run from another host, are
    unknown (OQ16). OQ16 chooses one of three layouts: one job on a self-hosted
    HarmonyOS PC runner; HNP packing on that runner and the hvigor build and
    signing on a hosted runner; or a build by hand per release. A self-hosted
    runner takes only `v*` tag runs. The signing material sits in a GitHub
    environment whose deployment rule allows only `v*` tags, with no required
    reviewer, so that no person approves the run. Each job starts from a clean
    workspace. Nightly and manual builds (`build.yml:6-12`) skip the HarmonyOS
    job.
    The `release` job (`ubuntu-latest`, `needs: build`, `build.yml:131-160`)
    does not wait for the HarmonyOS job. A separate `release-harmonyos` job runs
    on the same tag after `release`, uploads the HarmonyOS package and adds its
    line to `SHA256SUMS`, so that a failed or unapproved HarmonyOS build leaves
    the macOS, Windows and Linux release unchanged.
4.  **Release asset.** `release-harmonyos` uploads the HarmonyOS package with `gh release upload`
    and `SHA256SUMS` (`.github/workflows/build.yml:157-159`) and to `update.rs`'s
    asset names. The README gets a fourth button
    (`brand/download-harmonyos.svg`, drawn like the three existing
    `brand/download-*.svg`), a badge and a "First launch" row. The file type and
    install steps depend on OQ2.

## Open Questions

Each question has the Phase 0 spike that answers it, the evidence the spike
records in this document, and what each answer means. "Stop" ends the plan;
"descope" removes a feature and states the limit in the README. All spikes run
on one retail HarmonyOS PC; its HarmonyOS version becomes the minimum supported
version.

| OQ | Question | Spike | Evidence | Result |
| --- | --- | --- | --- | --- |
| OQ1 | Does a HarmonyOS PC driver exist, and does it meet the contract? | 0.1 | Each contract item marked provided, partial or missing, with the API or code that provides it | Driver exists: partial and missing items become driver work. No driver: 0.2 checks each item. Item 1, 2, 3, 5, 6a, 8 or 9 impossible: stop. Item 4, 6b or 7 impossible: descope that feature, stated in the README |
| OQ2 | How can a person install the app from a downloaded file, and can that package list OQ4's permission? | 0.2 | The spike package, signed with a release-type profile (not the DevEco debug signature), installed on the retail device; the route that worked; whether that profile can list OQ4's permission | Retail sideload: Goal 1 as written. Developer mode only: developer preview, and AppGallery (Non-Goal 3) is decided again. Enterprise certificate only: enterprise preview, same AppGallery decision. AppGallery only, or a release profile for a downloaded package cannot list OQ4's permission: Non-Goal 3 is reopened; without a listing, stop. Permission granted by Huawei per app: the grant, and the distribution route it covers, are recorded before Phase 1 starts |
| OQ3 | Can a third-party app make each overlay window as the Windows table needs? | 0.2 | Each need in each column tried in the spike app; a capture of an app window lying under a spike overlay window, checked for overlay pixels | All needs met: go. No capture exclusion: the driver offers no desktop capture and reports that in its capabilities, and window captures under the overlay must show no overlay pixels, else stop. No transparency, no always-on-top, no click-through or no non-focusable ink: stop. Taskbar or all-workspaces missing: descope, stated in the README |
| OQ4 | Which API and permission let an installed app read other apps' interfaces and send them input? | 0.2 | A spike call that reads another app's tree and clicks in it, succeeding under some signing profile (a debug profile that lists the permission is allowed), and the permission it needed. `AccessibilityExtensionAbility` offers `retrieve` and `gesture` (unverified on PC). Whether a release profile can list the permission is recorded under OQ2 | User-grantable permission: go. Restricted permission with an application process: go once granted for the route OQ2 chose, an entry condition of Phase 1. System-only, or the call fails under every profile: stop |
| OQ5 | May an installed app start nested child processes, including Python that runs model-written code? | 0.2 | ArkTS starts the bundled Python (the mechanism recorded). That Python starts a second one with exactly the environment `connection.py:128-146` builds, which imports `pydantic_core`, `PIL`, `regex` and `_ax_read` and starts a native child. The variables the runtime needed, and `sys.executable` inside the bridge | Yes: go, with the needed variables added through `with_driver_env`. No: stop |
| OQ6 | Can an app read system-wide idle time, and does injected input reset it? | 0.2 | Read idle time; inject a click; read idle time again at each 100 ms until 3.5 s (`ACTIVE_WITHIN` 3.0 s plus `OWN_SLACK` 0.5 s, `hands_off.py:18,27`); compare with the rule `hands_off.py:90-94` uses for the agent's own input | Readable, and injected input does not reset it or resets it only inside the window: go. Readable, but injected input resets it outside the window: stop until the driver can report the agent's own input events, then go. Not readable: stop (Goal 3) |
| OQ7 | Can an app hold Esc and its own hotkey as global shortcuts while another app has focus, release and take Esc again within one step, and does injected Esc skip its own shortcut? | 0.2 | Esc and the hotkey received while the target app is in front; release and take of Esc timed over 100 steps; an Esc sent through the input API while Esc is released, checked in the target app and in the spike's shortcut handler | All of it: go. Esc held, but release and take fail or injected Esc triggers the shortcut: the agent may not press Esc on HarmonyOS, the gate refuses Esc key presses, and the README states it. No global Esc: stop (Goal 3) |
| OQ8 | What do `sys.platform`, `os.uname()` and the Rust target (`target_os`, `target_family`, `target_env`) report? | 0.2 | Printed values on the device | Recorded; detection uses `COMPUTER_USE_PLATFORM` whatever the values are |
| OQ9 | Can an MCP client in another app start `openSkydive --mcp`, and which folder only openSkydive can read? | 0.2 | A second spike app starts the first app's command-line entry and exchanges stdio with it; the first app writes and reads a file in its private folder | Both: CUJ 4 as written. No private folder: stop (the token and keys need one). No command-line entry for other apps: CUJ 4 is descoped |
| OQ10 | Which secure store keeps model keys? | 0.2 | A key written and read back by the spike app | Found: go. None: stop (Goal 6) |
| OQ11 | Can the app use HarmonyOS's speech service? | 0.2 | A spoken phrase transcribed in the spike app | Yes: voice in the first version. No: typing only |
| OQ12 | Which shell option meets the shell needs? | 0.3 | For each option: OQ3's window checks, OQ7's hotkey, OQ10's key store, the tray, and starting the bridge as a child process | One passes all: that option. Both: Shell A (one codebase). Shell A has no buildable port: Shell A fails. Neither: stop |
| OQ13 | Is there a CPython 3.12 for the target, and do the native packages install and import? | 0.2 | The source and version used, starting with jiuwenswarm's HNP; openjiuwen's full requirement set installed for the target; `python -c "import pydantic_core, PIL, regex"` and the `_ax_read` import on the device | All install and import: go. pydantic-core or `_ax_read` fails: stop until built. Another package fails: stop until built, or Phase 4 uses the `--no-deps` list without it |
| OQ14 | Can the release build sign the package with no person present? | 0.2 | `hvigorw assembleHap` on the runner with the signing profile supplied from the environment | Yes: Goal 1 as written. No: the release needs one signing step by hand; Goal 1 is restated |
| OQ15 | Can the five live demos run on HarmonyOS? | 0.2 | A browser that gives the driver an accessibility tree for the demo pages (`qa/demo/pages/*.html`), a calculator whose display the driver reads, and the desk checks of `qa/demo/demo_platform.py` (idle time, process list, front app) | All five: Goal 2 as written. Some: the others are replaced by HarmonyOS tasks of the same kind, stated in `qa/demo/README.md`. None: stop (Goal 2) |
| OQ16 | Where can the HarmonyOS build run? | 0.2 | The Actions runner installed and registered on the device, running one job that calls `hnpcli pack` and `hvigorw assembleHap`; `hnpcli` and signed `hvigorw` tried on a hosted macOS or Linux runner | Runner works on the device: one self-hosted job. Runner fails, but packing and signing work on a hosted runner: a hosted job. Device-only tools and no runner: a build by hand per release, and Goal 1 is restated |
| OQ17 | Which process can make each system call? | 0.2 | The tree read, input, capture, window list and focus calls made from a native child of the bundled Python, started as process 4 would be; idle time read from inside the bridge's Python; for any call that fails there, the same call from ArkTS or an extension, relayed to the native child, with the delay per call | All from the native child and idle time from the bridge: the shape as drawn. Some only through ArkTS: the driver relays those calls to an ArkTS part of the app, contract check 8 is rerun with the relay process ended, and 0.4 restates the shape and contract items 8 and 9. No route for a call that contract items 1-3 or 5 need: stop |

## Alternatives Considered

### Rejected: drive the HarmonyOS PC from another computer over hdc

*   **Mechanism**: The upstream phone backend, unchanged, run on a Mac or Linux
    computer that controls the HarmonyOS PC over USB or Wi-Fi.
*   **Pros**: Code exists today (`b8f8411`). No HarmonyOS build of openSkydive is
    needed.
*   **Cons**: Needs a second computer, developer mode and hdc. The overlay would
    be on the wrong screen.
*   **Reason for rejection**: Non-Goal 2 excludes running the agent on another
    computer. It stays a development and test tool.

### Rejected: phone backend on the PC itself through hdc loopback

*   **Mechanism**: The HarmonyOS PC connects hdc to itself, and openSkydive runs
    the phone backend against `127.0.0.1`.
*   **Pros**: Least new driver code.
*   **Cons**: The phone backend is built for one app in front and touch input.
    It rejects window selection and menus (`pipeline.py:52-59`) and every mouse
    button except left (`pipeline.py:280-281`), and has no hover. It needs
    developer mode. Whether hdc can connect to its own machine on HarmonyOS PC is
    unverified.
*   **Reason for rejection**: It cannot do window choice, menus or right-click,
    which CUJ 2 and the demos need. This reason stands whatever OQ2 finds about
    developer mode.

### Rejected: Huawei's on-device GUI agent (Xiaoyi)

*   **Mechanism**: openSkydive sends each task to Huawei's agent through the
    Xiaoyi Open Platform channel, as jiuwenswarm's `xiaoyi_gui_tool.py` does.
*   **Pros**: No driver to build. Huawei's agent may already have the system
    rights OQ4 asks about (unverified).
*   **Cons**: openSkydive's model choice, gate, pause, stop and Private mode do
    not apply to steps that Huawei's agent plans and clicks. It needs a Xiaoyi
    agent session, and its PC support is not documented.
*   **Reason for rejection**: It removes the safety parts Goal 3 requires and the
    model choice Goal 6 requires.

### Rejected: rewrite the bridge in ArkTS

*   **Mechanism**: Port the agent, gate, arbiter, hands-off and MCP server from
    Python to ArkTS, so that no Python runtime ships.
*   **Pros**: No HNP, no nested Python processes, a smaller download.
*   **Cons**: Two implementations of every safety rule, each with its own tests.
    computer-use's agent and SDK are Python. The worker runs model-written
    Python; an ArkTS bridge would change the model's tool as well.
*   **Reason for rejection**: Goal 3 requires the safety parts to behave as their
    existing tests define. A second implementation would have to reproduce
    them. Goal 4 keeps the driver and its SDK upstream in Python.
    jiuwenswarm shows a Python runtime can ship on HarmonyOS PC.

## Non-Functional Requirements

*   **Security and privacy**: The agent sees and acts on everything on screen.
    The HarmonyOS permission that allows this (OQ4) is granted by the person,
    shown in the setup window, and named in the README's "What leaves your
    computer" section with the new release. Model keys go to the system's secure
    store, never to a file or log (`redact.py` applies unchanged). The MCP token
    file stays readable by openSkydive only; other apps reach the listener
    through `openSkydive --mcp` (OQ9).
*   **Performance**: Each of the five demo tasks takes no more than 1.5 times as
    long on HarmonyOS as on Linux, with the same model, measured as
    `docs/benchmarks.md` measures the other systems (proposed target). Where a
    device can run both systems, both are measured on it.
*   **Rollout**: The HarmonyOS asset ships marked "preview" on its README button
    and in the release notes until the five demos pass on two consecutive
    releases and OQ2's answer allows a public install. Removing it from a release
    leaves the other systems' assets unchanged.

## Detailed Implementation Plan

Phase 0 is specified here. Phases 1 to 5 are outlined with the constraints
already known; each is specified in this document after Phase 0 records its
results, because those results can change or cancel them. A phase starts when
the one before it meets its exit criteria. Paths are in openSkydive unless
marked `computer-use:`.

### Phase 0: Spikes (no product code)

Exit criteria: every row of the Open Questions table has its evidence and result
recorded in this document, and no result is "stop". A result "stop until X"
counts as stop while X is not shown. A result "go once X" is recorded as an
entry condition of the phase that needs X, with the date it was last checked;
that phase does not start while the condition is open.

#### 0.1 Driver contract check

*   **Scope**: The HarmonyOS PC driver, if one exists (OQ1).
*   **Find it**: ask the computer-use maintainers (the openJiuwen-ai GitHub
    organisation and its GitCode mirror) whether a HarmonyOS PC driver exists
    and where. If no driver is shown within two weeks of asking, record "no
    driver found" with the date and the people asked.
*   **Item 10**: ask the same maintainers whether computer-use accepts
    `harmonyos` as a platform value, and record the answer.
*   **Work**: Mark each of contract items 1 to 9 as provided, partial or
    missing, with the API or code that provides it. With no driver, 0.2's
    contract checks answer each item.

#### 0.2 Platform spike app

*   **Scope**: An ArkTS app that is not shipped, built from Orbit's
    `apps/harmony/` layout with the PC device type (`2in1`) added to
    `module.json5`, signed with a release-type profile, on one retail HarmonyOS
    PC. A second spike app plays the outside MCP client and the target app.
*   **Contract checks** (OQ1 when there is no driver, OQ4):
    1.  List running apps and their windows with process id, title, frame and
        focus.
    2.  Read another app's window tree, and capture that window at a known
        scale.
    3.  Click, right-click, drag, type Unicode text and press keys with
        modifiers in another app.
    4.  Send input not tied to an app.
    5.  Bring another app's window forward, detect when focus moves away, and
        give focus back.
    6.  Compare window frames, capture pixels and input points on two displays.
    7.  Record whether any API returns text found in pictures.
    8.  Hold a key and a mouse button through the input API, end the process
        that holds them, and confirm both are released.
    9.  From the bundled Python, start a group of nested processes, read
        `/proc/<pid>/stat` of each descendant, and end the group with
        `start_new_session=True` and `os.killpg`, as patch 0003 does
        (`0003-end-what-a-call-leaves-running.patch:62,444`).
    Every contract check runs from a native child of the bundled Python
    (OQ17).
*   **Platform checks**, one per Open Question:
    *   OQ2: install the signed package from a file.
    *   OQ3: each need in the Windows table, per window kind, and a capture of
        the target app under an overlay window.
    *   OQ5: start the bundled Python from ArkTS, and a second Python from it
        with the environment `connection.py` builds.
    *   OQ6: the idle-time procedure in the table.
    *   OQ7: the hotkey and Esc while the target app has focus, Esc released
        and taken per step, and an injected Esc.
    *   OQ8: print `sys.platform`, `os.uname()` and the Rust `cfg` values.
    *   OQ9: the second app starts the first app's command-line entry; the
        first app writes and reads a file in its private folder.
    *   OQ10: write and read back a key in the secure store.
    *   OQ11: transcribe a spoken phrase.
    *   OQ13: build `_ax_read` from the pinned computer-use commit with
        `cargo build --target aarch64-unknown-linux-ohos` against the OQ13
        interpreter's headers, outside product code, recording the toolchain,
        the commands and whether the interpreter loads abi3 (`cp311`)
        extensions. Record the CPython 3.12 source or recipe, and import
        `_ax_read`, `pydantic_core`, `PIL` and `regex`.
    *   OQ14: build and sign the package on the runner with no person present.
    *   OQ16: install the Actions runner on the device; try `hnpcli` and
        signed `hvigorw` on a hosted runner.
    *   OQ17: the calls in the table from a native child of the bundled
        Python and idle time from the bridge's Python; any failing call again
        through ArkTS with a relay.
    *   OQ15: open the demo pages in each available browser, read their trees
        through contract check 2's tree reader, and read a calculator's display.

#### 0.3 Shell choice

*   **Scope**: Shell A and Shell B (OQ12).
*   **Work**: Search GitHub and GitCode for a Tauri 2 OHOS port and record its
    repository, commit and toolchain versions; with none that builds for
    `aarch64-unknown-linux-ohos`, Shell A fails. In each option that builds, run
    OQ3's window checks, OQ7's hotkey, OQ10's key store, the tray and starting
    the bridge as a child process. Record the choice by the rule in OQ12.

#### 0.4 Record and re-plan

*   **Scope**: This document.
*   **Work**: Write the results into the Open Questions table, record the
    minimum HarmonyOS version, update the goals and CUJs for any descope, and
    specify Phases 1 to 5 file by file.

### Phase 1 outline: computer-use (upstream)

*   Add `computer-use: computer_use_engine/runtime_platform.py` with one detection
    function that reads `COMPUTER_USE_PLATFORM`.
*   Give every `sys.platform` branch in the engine, agent package, MCP server
    and build scripts an explicit HarmonyOS case. Known sites:
    `computer-use: computer_use_engine/paths.py`,
    `native/connection.py`, `client/computer.py`, `compile/store.py`,
    `interface_adapter/mcp/server.py`, `interface_adapter/mcp/diagnostics.py`,
    `computer_use_agent/activity.py`, `computer_use_agent/prompt.py`,
    `setup.py`, `scripts/native.py` and `scripts/backend_artifacts.py`. The list
    is complete only after a search at the new commit. `os.name` checks that
    split `posix` from `nt` need no change.
*   Add a `harmonyos` case to every branch on the driver's hello `platform`
    (contract item 10), in the engine's Python and in the Rust read engine.
*   Add an ohos target to `computer-use: scripts/read_engine_build.py`
    (`_TARGETS`, the platform map and `HOST_REQUIREMENT`), and the same for
    `scripts/cloud_build/backend_artifact.py:41`.
*   Add the driver under `computer-use: os_adapter/harmonyos_pc/` as a native
    child process with its own tests, under a package name that does not
    collide with the phone backend's `computer_use_harmonyos`.
*   Move openSkydive's pin (`scripts/computer-use.ref`, `SETUP_VERSION` in
    `scripts/start.sh`) and rebase the patches (`scripts/computer-use-patches/`).
    Patch 0003's `leftover.py` gets a HarmonyOS case for listing and ending a
    call's processes, and the patches' CI job gains a check of it with the
    platform set to `harmonyos`.
*   Check the bridge's parsing of read results against computer-use merge
    request #122, which changed how read results are shown
    (`scripts/computer-use-patches/README.md:51-53`).
*   Pass the five live demos (`--agents jiuwen+local`, as `CONTRIBUTING.md`
    requires) and `scripts/test-live.sh` on macOS, Windows and Linux before any
    HarmonyOS change in openSkydive.

### Phase 2 outline: bridge

*   Add the runtime's variables to `config.env` through `with_driver_env`
    (OQ5).
*   Give the files in the Bridge changes table their HarmonyOS case, reading
    `COMPUTER_USE_PLATFORM` without importing computer-use at module level.
*   Add HarmonyOS input methods and input libraries to `_INPUT_NAMES`, the gate's
    method sets and the deny list, loosening no rule (`AGENTS.md`).
*   Give each change a test that states its input and expected result,
    including the arbiter and scope tests.

### Phase 3 outline: shell

*   Build the option Phase 0.3 chose, with every item in the Shell section,
    including the four variables the shell sets for the bridge.
*   Add the `harmonyos` platform to the UI, `shortcuts.rs` and `update.rs`'s
    `Os::current()`.
*   Write any new protocol events first in `protocol/fixtures.jsonl`.
*   Run the shell against a development runtime on the device (the OQ13 build,
    unpackaged), so that the bridge can start before Phase 4.

### Phase 4 outline: build and release

*   Write the HarmonyOS runtime build from the OQ13 recipe, using openSkydive's
    runtime steps (`scripts/bundle-runtime.sh`,
    `scripts/computer_use_patches.py apply`, `prune_runtime.py`,
    `check_runtime.py`, `check_left_out.py`) and jiuwenswarm's `hnpcli pack`
    step.
*   Sign by OQ14's result.
*   Build `_ax_read` for the target in the runtime build.
*   Add the HarmonyOS build job in OQ16's layout and the `release-harmonyos`
    job, and add the asset to
    `SHA256SUMS`, `update.rs` and `scripts/tests/test_release_checksums.py`.

### Phase 5 outline: docs and QA

*   Add the README button marked "preview", the badge, the "First launch" row and
    the "What leaves your computer" text.
*   Write `docs/harmonyos.md` with the sections of `docs/linux.md`.
*   Add a HarmonyOS branch to `qa/demo/demo_platform.py` and a HarmonyOS column to
    `qa/demo/README.md`'s platform table (`:205-212`).
*   State in `CONTRIBUTING.md` that the five live demos run with
    `--agents jiuwen` on HarmonyOS (Non-Goal 4).

### Verification Plan

*   **Phase 0**: Each Open Questions row has its evidence (a screenshot, a log or
    a printed value from the spike app, with the device and HarmonyOS version)
    and its result in this document.
*   **Release**: On a HarmonyOS PC, CUJ 1 to 4 pass, and the five live demos pass
    through `qa/demo/run_demo.py --agents jiuwen` with `--bridge-python` set to
    the installed package's Python, with no overlay pixels in the agent's
    screenshots. On macOS, Windows and Linux, the five live demos pass after the
    pin move. The existing safety tests keep every assertion; the change adds
    HarmonyOS cases and removes or weakens none.
