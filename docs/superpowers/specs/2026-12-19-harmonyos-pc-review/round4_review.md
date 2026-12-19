# Round 4 review: design and codebase accuracy (2026-12-19)

Target: `2026-12-19-harmonyos-pc-design.md` after commit `bc81380`. Two reviewers with no drafting context: design (egm-design) and codebase accuracy (egm-codebase-details). Each finding was checked in the code before it was applied. All are applied.

Key: D = design reviewer, C = codebase reviewer.

| Finding | Severity | Claim | Evidence checked | Fix |
| --- | --- | --- | --- | --- |
| D1 | Blocker | Phase 0 tests system calls from the ArkTS spike, but the design makes them from driver process 4 and idle time from the bridge | jiuwenswarm's Python talks to ArkTS only over stdout and ports (`harmony_entry.py:18-23`); `hands_off.py` reads idle time in process | OQ17 added; every contract check runs from a native child of the bundled Python; the shape is provisional until OQ17 |
| C1 | Blocker | `local_status.py` row describes code that never runs with locate off | `local_status.py:92-95` returns before `watch_unavailable` (`:102`) | Row restated; test checks the early "turned off" result |
| D2 | Major | No result for a release-signed download that cannot list OQ4's permission | OQ2 results named no such case | OQ2 asks it and has results; OQ4's grant names the route |
| D3, C3 | Major | Item 10 cannot be recorded in Phase 0 and can never be a stop | Item 10 is engine work (`wire_value.rs:113-117`) | Item 10 removed from OQ1's stops; 0.1 records the maintainers' answer |
| D4, C3 | Major | Phase 0 needs `_ax_read` for the target but builds none | `read_engine_build.py:31-37` has no ohos target | 0.2 builds it with cargo against the OQ13 interpreter and records abi3 loading |
| C2 | Major | Check 9 used `setpgid`; patch 0003 uses `start_new_session=True` and `killpg` | `0003-end-what-a-call-leaves-running.patch:62,444` | Check 9 uses the patch's calls |
| C4 | Major | A loader variable the interpreter needs must also reach the bridge and the other starts | Shell listed a fixed four | Shell sets the bridge's environment including OQ5's loader variables; the other starts use the same |
| C-M1, D6 | Major | Required reviewers are a manual step against Goal 1; drafts can publish without the asset | `build.yml:160` creates a draft | Environment limited to `v*` tags with no reviewer; Goal 1 states the draft behaviour |
| D5 | Nit | OQ6 sampled to 2 s; the rule spans 3.5 s | `hands_off.py:18,27` | Sample to 3.5 s |
| C nits 1-9 | Nit | `lsappinfo`, import-time defaults, 17 settings commands, `provider.rs` arms, `jiuwen_rails`, `--no-deps` wording, `HOME` fallback, file count, module name | Each checked | All applied; module named `runtime_platform.py` |
