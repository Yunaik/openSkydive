# A continuous agent at Skydive's pace: goals, candidate designs and tests

* **Author:** Yunaik
* **Status:** Draft
* **Date:** 2026-12-18
* **Updated:** 2026-12-22. The current plan is [v2 acts while the person speaks](#plan-of-22-december-2026-v2-acts-while-the-person-speaks).

--------------------------------------------------------------------------------

## Studio experiment archive, 21 December 2026

F completed 18 of 18 desktop tasks in the [spoken pilot](../tables/overlap-comparison.csv).
Its warm mail tasks reached Archive a median 2.65 seconds after speech.
The [revised offline replay](../tables/native40-outcomes.csv) took 1.729 seconds.
The close target is 1.62 seconds. Local inference ran on saved images with simulated page timing.
The desktop pilot still determines the measured desktop result. Keep v2 as the default.
Cloud and local models can qualify.

1. [Earlier trials](../tables/earlier.csv) contains 111 records. The [overnight log](../tables/attempts.csv)
   lists 459 separate attempts in dispatch order, including two incomplete attempts.
   Match rows by batch and key. Blank cells mean no measurement. The ending records how the agent stopped.
   The goal column records the page result. The ok column also accounts for checks such as the required click rate and accuracy.
   Each pilot used its own checks. Avoid pooling success rates across pilots.
2. [Warm mail](../profiles/overnight-warm-mail-profile.svg), [form](../profiles/overnight-warm-form-profile.svg)
   and [corrected mail](../profiles/overnight-warm-correction-profile.svg) show the earlier timing comparison.
   The [later F trials](../tables/overlap-trials.csv) include early clicks and the cost of checking predicted steps.
   The [click audit](../tables/feedback-click-summary.csv) counts presses outside the target.
3. Open [native40.html](../native40.html) locally to inspect all six native click traces.
   Follow the links to [speech](../speech38.html), [model timing](../memory39.html) and
   [window delivery](../delivery36.html). The dated sections below refer to the original local reports.
   The public archive includes [203 measurement tables](../tables/), two trial indexes and
   [75 timing diagrams](../profiles/). Some tables repeat controls from earlier rounds. The archive excludes video, audio, raw logs and model weights.
4. To inspect the experimental source, start an isolated openSkydive checkout at
   `6832531304cab4e87237916cf1e173a318c782b4`. Apply [01](../source/01-benchmark-base.patch)
   with `git apply --index` to reconstruct the tree at `d9b74536ab642e04aa7ed0804b658fd43cc9c35b`.
   Check that `git write-tree` prints `86d71d19318fc44b6e1eec5df64755f3b13cb35d`.
   Apply [02](../source/02-studio-experiments.patch) for the final Studio bridge, runner, tests and Qwen worker.
   A report test now checks for the `Users/` prefix without naming the local account. [04](../source/04-model-notes.patch) adds the earlier
   Fara and Holo setup notes. These snapshots describe experimental code. The fork's main branch
   has separate safety changes. Review those changes before porting any experiment to the app.
5. Apply [03](../source/03-computer-use.patch) separately to openJiuwen-ai/computer-use at
   `8f79c0b750aa7549c15d9632d83467f9c7c5ea9a`. The patch records the driver experiment.
   Reproducing live trials requires additional local setup and permission to send desktop input.
6. The round of 21 December 2026 is planned under
   [Live models and picture streaming](#live-models-and-picture-streaming-planned-on-21-december-2026).
   Its results are under [Results of 21 December 2026](#results-of-21-december-2026-d-and-f-tuned-on-the-studio).
   It tests D with two live models and F with a picture feed that runs for the whole task, both against T10.
7. The round of 22 December 2026 is planned under
   [v2 acts while the person speaks](#plan-of-22-december-2026-v2-acts-while-the-person-speaks). Its results follow the plan.
   [early-start-runs.csv](../tables/early-start-runs.csv) lists every counted warm run with its bridge commit, and
   [early-start-spans.csv](../tables/early-start-spans.csv) lists when the brain, the agent and the person were active.
   Open [early-start.html](../early-start.html) locally for the interactive profile. The commits are local. Apply
   [05](../source/05-early-start-bridge.patch) to openSkydive at `5935685f671b338482f67b1bf96b560341366895` for the last
   one, `2e2a9d2`. Apply [06](../source/06-early-start-harness.patch) after 02 for the test harness.

## Overview

This proposal describes the v3 prototype as of 18 December 2026. Code references and pilot observations
refer to the development snapshot at `a00b7ba` unless a section names another revision. This document
and its two illustrations can be read independently of that snapshot.

openSkydive is a desktop agent. It sees the screen and sends clicks and keys. The goal for v3 is to act
while the user speaks and to finish tasks at or near Skydive’s estimated pace. We never run Skydive.

We compare six v3 agent variants with v1 and v2 on one Mac. Each task has a speed result when its
evidence and success checks pass. A separate decision determines whether a design qualifies for v3.
A task winner can still lack voice input. Cloud and local models can both qualify for v3.

| Term | Meaning |
|---|---|
| v1 | The classic agent: one cloud model request per action. |
| v2 | The default agent. A cloud planner can request several steps at once. A local model can locate a target for a click. |
| v3 | The agent this document is about. Six candidate agents exist. None is chosen. |
| Skydive | OpenAI's product. It is never run here. Every Skydive number in this document is an assumed clock built from OpenAI's published claims. |
| Step | One decision by a model. |
| Action | One click, key press or typed text sent to the desktop. |
| Frame | One picture of the screen given to a model. |
| Deciding word | The spoken word after which a step is certain. In "Open Mail and archive the newsletters", "Mail" decides the first step. |

## The Problem

A desktop agent that waits for a new model reply after every click can leave a person waiting between steps.
Our pilot runs have yet to demonstrate Skydive’s estimated pace across the required tasks.

The comparison tests seven possible sources of delay. The figures below are preliminary observations
or estimates. The final report must link measured values to individual trials.

1. **One model request per action.** The agent takes a screenshot, sends a request, waits, and performs one
   action. A request to a large cloud model takes about 2.4 s. A small cloud model answers in about 0.9 s. A
   request loop at 0.9 s per reply leaves little time for more than one action a second.
2. **The model rereads everything on each request.** A request contains the prompt, the tool list, the earlier
   turns, a new screenshot and the app's element list. The model reads all of it again before it decides.
3. **The answer is long.** A planner writes reasoning and a full tool call. On one self-hosted model, reading
   about 1,000 picture tokens cost 0.1 s and writing 24 tokens of action text cost 0.44 s. The length of the
   answer costs more than the picture.
4. **More model turns than actions.** A task with 3 actions took 10 to 15 model turns in real runs. The extra
   turns look at the screen again, check the last action, or repeat an action that missed.
5. **The agent acts on an old picture.** The screenshot is taken before the request. In one design the picture
   was 4.3 s old when the agent acted. A target that moved in the meantime can cause a miss.
6. **The agent listens in turns.** The agent starts after the sentence ends, and the microphone is closed while
   it works. A spoken correction reaches it late or never.
7. **Frame rate.** D and E send one window image a second to the cloud model. A decision that needs to
   see the result of the previous click may wait for the next image. We also test whether a smaller
   local model can decide more often and still complete the task.

A second problem sits next to speed. A reader cannot check a speed number that comes with no success rate and no
recording.

## Goals

1. **Continuous operation.** The agent reads a stream of screen images and hears speech while it acts.
   It can execute multiple actions without a separate cloud request for each one. The benchmark
   compares the designs that could meet this goal.
2. **Speed.** Skydive's pace is the mark. The first action comes within 350 ms of the word that decides it, and
   the agent makes at least 300 correct clicks a minute.
3. **Accuracy.** Report task speed only after the required warm trials pass. Report each failed attempt.
4. **Duplex voice.** The microphone stays open. The hands stop within 100 ms when a person talks over the agent,
   the agent answers within 300 ms, and it follows a correction spoken in the middle of a task.
5. **Video stream.** The model acts on a fresh frame. Frame age has a target.
   From 21 December 2026, T10 gates this goal. T10 requires at least one picture a second to reach the model
   while the agent works.
6. **Measurable.** Give each claim a benchmark and a time breakdown. Measure v1 and v2 where they accept the same input. Identify unavailable baselines.
7. **Demos, videos and live QA.** Record every scored desktop run. The recordings are the proof and the source of
   the demos.
8. **Model location.** Apply the same qualification criteria to cloud, local and mixed designs.
   Report where the planner and target detector run and which services receive speech, transcripts or screen content.
   For local inference, compare valid step times on the same Mac across compatible engines.

One constraint applies to all eight. The safety behaviour stays as strict as it is today: asking before risky
steps (`gate.py`), pause, resume and stop (`arbiter.py`), pausing when the person touches the mouse or keyboard
(`hands_off.py`), and Private mode (`scope.py`). An action taken early still passes the gate.

### Targets

“Matches” and “Close” are thresholds for this comparison. The estimated reference uses a first action
0.3 s after the deciding word, then one action every 0.2 s, with a frame every 0.1 s. The task model
for T7 also includes typing, clicking and redraw times. The reference has no measured score here.

| Id | What is measured | Matches Skydive | Close | Goal |
|----|------------------|-----------------|-------|------|
| T1 | A person talks over the agent, until its hands stop | ≤ 100 ms | same | 4 |
| T2 | End of the deciding word to the first relevant observed input | median ≤ 350 ms | median ≤ 500 ms | 2 |
| T3 | End of speech to audible reply onset | ≤ 300 ms | same | 4 |
| T4 | Age of the frame an action was decided on, when the action lands | median ≤ 200 ms | median ≤ 500 ms | 5 |
| T5 | Click test, wait mode: correct clicks a minute, with ≥ 99% of clicks on target | ≥ 300 | ≥ 200 | 2 |
| T6 | The judge confirms the goal and the agent ends with `done`. See the exception for `export-fail` in the trial schedule. | 3 of 3 warm runs on each of 3 seeds | same | 3 |
| T7 | End of speech until the goal state, against Skydive's assumed time for the same task | median ≤ 1.0 times | median ≤ 1.5 times | 2 |
| T8 | Click test, lifetime mode: shortest cell lifetime with ≥ 90% of cells hit and ≤ 1% wrong clicks | 200 ms | 300 ms | 5 |
| T9 | A correction spoken mid-task | the end state follows it in every counted run, and no action toward the old goal lands later than 1 s after the correction ends | same | 4 |
| T10 | Gap between consecutive window pictures the model receives while the agent works | median ≤ 0.1 s | median ≤ 1.1 s and 95th percentile ≤ 1.5 s | 5 |

#### How the thresholds relate to the reference

* **T4.** Skydive's assumed clock acts every 0.2 s. A frame older than one action interval shows the screen from
  before the previous action. 500 ms is the age at which the blog's model counts a click on a moving target as a
  likely miss.
* **T5 and T7.** Close allows 1.5 times the estimated duration or two thirds of the reference click rate.
  The earlier v2 pilot recorded 138 to 140 clicks per minute.
* **T7.** Skydive's assumed time for a task is computed with the same clock for every task: 0.15 s for a step,
  0.05 s for each further action in it, 0.11 s for a click, 0.15 s for typing, plus the time the app needs to
  redraw. Compare with v2 only for the same task and input mode. Keep typed elapsed time separate.
* **T8.** 200 ms is Skydive's assumed action interval.
* **T10.** The reference receives a frame every 0.1 s. The live services tested here accept at most one
  picture a second. Close is that rate with 10% allowed for timer delay. The requester chose Close as the
  gate for the video stream goal on 21 December 2026. T4 and T8 are reported for each row and do not gate
  the round planned on that date. Working time runs from the first request to the end of the run.
  It excludes pauses and waits for approval.

Every speed number appears next to the pass rate for the same runs. The measurement rules below
define the observed endpoints. Simulated calls on the speech bench cannot certify a desktop target.

## Non-Goals

* **Running Skydive.** It stays an assumed clock.
* **Additional test hardware.** Run the desktop on one Mac. Cloud APIs are allowed. The separate H200 estimate stays in the plots.
* **Accuracy on OSWorld-Verified.** That is a separate run. Accuracy here means the pass bar T6 on the tasks
  below.
* **A fixed serving engine.** Select local engines by measured speed and accuracy.
* **Changing the product's default agent.** v2 stays the default until a v3 design meets the targets.
* **Loosening the safety files or their tests.** A stricter rule is allowed.
* **Tasks beyond the task list below.**
* **Edited demo clips.** The per-run videos are the proof. Demo clips are cut from them later.

## Open Questions

* Which engines can run the selected Qwen4 35B-A3B 4-bit build on the Studio?
  Compare complete valid replies on identical inputs and weights. Report compatibility
  gaps for MLX-VLM, llama.cpp, Ollama, vllm-omni, sglang-omni, vLLM-Metal and oMLX.

## Critical User Journeys (CUJs)

### CUJ 1: The agent starts while the person is still talking

* **Given**: openSkydive is running with the microphone on and a mail window open.
* **When**: The person says "Open the newsletters and archive them all."
* **Then**: The first input that opens Newsletters reaches the app within 350 ms of the end of
  “newsletters”. Report when the view appears separately. Wait for “all” before archiving.
  Only the three newsletters end up archived.

### CUJ 2: The person corrects the agent mid-task

* **Given**: The mail task starts on a landing screen with an Inbox button and no Newsletters label.
* **When**: The person says “Open the inbox and archive all the newsletters.” Once the inbox is visible
  and the request has ended, the person says “No, keep the one from Garden Notes.”
* **Then**: Active input stops within 100 ms of the interruption. The agent follows the changed goal.
  Garden Notes stays in the inbox. A separate replay checks stopping latency if the agent was idle.

### CUJ 3: A reader checks a result

* **Given**: A report with a table of designs by tasks.
* **When**: The reader opens one cell.
* **Then**: The reader sees the video of that run, its end-state check, its time split, the commit and the model.
  A cell with no video is marked "not proven".

--------------------------------------------------------------------------------

## Candidate designs

A to F describe six designs. C is the estimated Skydive reference. The six v3 agent variants are A with
a realtime model, two variants of B, D, E and F. The scorecard also includes v1 and v2.

Every runnable agent must pass the same safety checks before sending clicks or keys. For recorded speech,
the local sound detector, called Ears, can pause input when speech begins without waiting for a model.
A recorded-input trial alone cannot demonstrate that the microphone stays open during work.

### The clock: one spoken request, second by second

The request is "Open Mail, archive the newsletters". The person stops talking at 2.0 s. "Mail" is said at 0.6 s.
The table gives each design's assumed clock for the first 8 seconds. These are assumptions to test, taken from
measured parts where a part was measured.

| Design | Frames to a model | First action | Interval once repeated actions start | Actions in 8 s |
|---|---|---|---|---|
| A, classical | one per request | 4.5 s | 2.5 s | 2 |
| B, planner and hands | one to the planner, one per click to the click model | 0.95 s | 0.41 s, after a 2.8 s plan | 8 |
| C, Skydive (reference) | live video, drawn as one every 0.1 s | 0.9 s | 0.2 s | 30 |
| D, cloud live model | 1 a second | 1.65 s | 1.5 s | 5 |
| E, cloud live model and hands | 1 a second, plus one per click to the click model | 1.65 s | 0.41 s | 12 |
| F, own model on a GPU server | one per action | 0.94 s | 0.34 s | 18 |
| F, own model on a Mac | one per action | 1.01 s | 0.41 s | 15 |

![The assumed clock of each design for one spoken request: frames to a model, actions, and the number of actions in 8 seconds](v3-continuous-agent-clock.svg)

Purple ticks show frames to a cloud model. Green ticks show frames to a local or self-hosted model.
The grey band indicates live video. Each red dot marks one action. The interval column applies after
the second clause becomes actionable. For example, C acts at 0.90 s and 2.25 s before settling into
a 0.20 s interval. These are illustrated assumptions, including speech for rows that lack it today.

### A. Classical computer-use agent

* **Idea.** One cloud model does everything, one request per action.
* **How a step runs.** Screenshot, then a request with the prompt, the tool list, all earlier turns, the
  screenshot and the app's element list. The model answers with action code. The driver performs one action.
* **Who sees, decides, clicks.** The cloud model, in all three roles.
* **Where the time goes.** The request: about 2.5 s with a large model. Causes 1, 2, 3 and 5 from the problem
  list all apply.
* **Strength.** The v1 pilot completed calc, form and mail with typed prompts.
* **Limit.** The assumed loop takes about 2.5 s per action. It starts after the sentence ends.
* **In code.** The live suite’s `default` label selects `classic` (v1). The product default is Jiuwen (v2).
  Its `run_plan` tool executes several steps in one request.
* **Role in this work.** v1 is a baseline. `v3-o2` uses a realtime model. Its speech bench accepts audio.
  The desktop version at `a00b7ba` sends text and has no recorded voice input.

### B. Dual design: a planner with a fast action model

* **Idea.** Keep the large model out of most steps. A planner decides once, and small local models do the steps.
* **How a step runs.** A streaming transcript feeds each new word to a decider. The decider starts a step as soon
  as its deciding word is heard. For steps the words do not decide, the cloud planner looks once and returns a
  plan. A local click model (GUI-Actor-2B) then gets a fixed prompt, one picture of the window and a target text
  of at most 80 characters, and returns one point and a score. The driver clicks.
* **Who sees, decides, clicks.** The planner decides from one screenshot. The click model sees each frame and
  finds the point. The decider that works from words sees no picture.
* **Where the time goes.** One plan of about 2.8 s, then about 0.41 s per click (0.29 s for the click model,
  0.11 s for the click).
* **Strength.** It acts on "Mail" while the person still talks. Repeated clicks run with no cloud call: this is
  how v2 reaches 138 to 140 clicks a minute.
* **Limit.** The planner must know every substep and the stop rule in advance. The click model answers "where is
  this target" and cannot answer "what should happen next". It cannot type, read a value or choose. A target
  named before its screen exists may not be found. Nothing watches for a change the plan did not expect. On a
  task where every step depends on the screen, B is slower than A, because each step returns to the planner.
* **Fits.** Well-defined tasks whose substeps are known beforehand, such as a fixed form or a repeated target.
* **In code.** `v3-o1` starts the v2 agent on the first three transcript words and steers it with later
  sentences. A three-word prefix can arrive before the deciding word. The speech bench adds a talking
  model to `v3-hybrid`. Both desktop variants currently instantiate the same Jiuwen agent.

### C. The reference: one model on full video (Skydive)

* **Idea.** One model receives live video of the desktop and the person's voice as a stream, and acts in the
  middle of the stream.
* **Reference estimates.** The comparison uses the reported 17-fold improvement over a 4,355 ms
  screenshot loop as an estimate of about 256 ms per reaction. The reported whole-task ratio is about
  fivefold. Neither ratio establishes how Skydive implements the loop.
* **Hypotheses.** A persistent connection could reduce setup time. Reading audio and video before the
  deciding word could shorten the delay to the first click.

Skydive is an estimated reference. We have no direct measurements of it. Frame compression, reuse of earlier calculations and shorter replies are possible explanations for its reported speed. Each comparison states the assumed inputs, the estimated time, the measured time and the gap. Show v2 measured on the same Mac, task and input mode wherever available.

* **Role in this work.** C appears as an assumed clock in every plot. It cannot enter the ranking.

### D. Cloud streaming: the reference design at one frame a second

* **Idea.** One cloud model receives a stream of window images and the words of the request.
* **How a step runs.** One session stays open. For recorded speech, Scribe transcribes the audio.
  The bridge sends text between explicit turn boundaries as words become actionable. It sends a
  window image once a second. The model returns tool calls. The agent checks each call before execution.
* **Who sees, decides, clicks.** The cloud model chooses a tool call. The desktop driver sends the input.
* **Where the time goes.** Pilot replies took 0.5 to 0.8 s. A decision that depends on a new picture
  can wait up to 1 s for the next scheduled frame.
* **Strength.** One session receives text and frames and returns tool calls and reply transcripts.
* **Limit.** The desktop agent discards the reply audio. It cannot demonstrate audible reply latency.
  Frames and transcript text leave the Mac. Respect Private mode. Check session limits before a long task.
* **In code.** `v3-d` uses Gemini 4 Live. The speech bench tests direct audio separately.
* **Planned.** The round planned on 21 December 2026 adds non-blocking tool calls, direct audio and
  Gemini Live Duplex 1 to D. See
  [the plan](#live-models-and-picture-streaming-planned-on-21-december-2026). On that day non-blocking
  tool calls gave no gain on Gemini 4 Live, and a Duplex 1 probe reached its first tool call later than Gemini 4 Live. See
  [the results](#results-of-21-december-2026-d-and-f-tuned-on-the-studio).

### E. Cloud streaming with a fast action model

* **Idea.** E adds B’s local target detector to D. The live model still decides what to do.
* **How a step runs.** The live model requests a point from the local model. The detector uses a fresh
  window picture. The live model requests a click through the desktop driver. The assumed interval for
  repeated local clicks is about 0.41 s. Measure the complete path, including any extra model turns.
* **Strength.** D's planning, at B's click pace for repeated targets.
* **Limit.** D's limits, and B's: the click model knows one target and does not see what else changed. On tasks
  that are mostly typing, each click through the click model adds 0.29 s and no value.
* **In code.** `v3-e`: Gemini 4 Live with GUI-Actor-2B.

### F. Our own streaming model: the reference design on our own inference

* **Idea.** One local vision model receives the latest frame and writes an action without a separate
  click model or cloud planning request.
* **How a step runs.** The agent appends the latest frame to the conversation and asks whether to act
  or wait. The model answers with short action lines. An engine that reuses the unchanged prefix can
  skip the tokens it has already read.
* **Who sees, decides, clicks.** The local model, in all three roles.
* **Where the time goes.** One model step per action. A self-hosted 27B model on one H200 measured 228 ms per
  step, of which 94 ms to the first token. With up to four action lines per step, a six-action form took 2.1 s
  against 6.4 s with one action per step. In that test, shortening the answer saved more time than
  reusing the computed prefix. Prefix reuse saved at most 0.1 s per step.
* **Strength.** The local model sees and chooses the input on the Mac. Its image rate depends on step
  time. Recorded speech can still use a remote service. Disclose that route separately.
* **Limit.** A smaller model may miss a required step. Images fill the conversation. Dropping old
  frames may require the engine to read the remaining tokens again. The model waits for a new request
  after each response. One frame per action gives about 2.4 frames a second at the assumed Mac speed.
  The tested vision models need a separate speech detector and transcript.
* **In code.** `v3-f` runs Holo-3.1-4B on MLX at `a00b7ba` without voice input. The pending Fara-7B
  implementation adds an option to transcribe recordings remotely. It needs verification.
* **Decision.** Use Qwen4 35B-A3B 4-bit for F in the Studio comparison. Keep Fara as earlier evidence.

### What the comparison is meant to show

| Question | Designs compared | Decided by |
|---|---|---|
| Does acting on the deciding word shorten a spoken task? | A with recorded speech against B when both can listen | T2 and T7. Mark unavailable until both paths run. |
| Does a live cloud model beat a request loop at one frame a second? | A and v2 against D | Compare T6 and typed elapsed time. Use T7 only for matched spoken trials. |
| Do local hands help a deciding model, and on which tasks? | D against E | T5, typed elapsed time and T7 on matched spoken trials |
| Can a small local model plan well enough? | F against D | T6 |
| Does one frame per action suffice on a screen that changes? | F against B and D | T4, T8 |
| Is the assumed clock right? | every design against its own row in the table above | time per step, steps per action, frame age |

## Tasks

The [task sketch](v3-live-tasks.html) illustrates the screens. The schedule below specifies the test
variants, including the new landing screen for corrected mail. Each seed determines the content and
expected result. The table gives example prompts for the default seed.

| Task | What the agent is told | Actions | Passes when |
|---|---|---|---|
| calc | "Compute 12 times 7 in Calculator. Press AC first to clear it." | 6 key presses | Calculator's display reads exactly 84 |
| form | "In the form in the Google Chrome window, type the name Ada, pick Banana, light the star, then submit the form." | 4 | the page reports name Ada, fruit Banana, star on, submitted |
| mail | "In the mail window in Google Chrome, open the Newsletters label, then archive all the newsletters." | 3 | the 3 newsletters and no other mail are archived |
| mail with a correction | “Open the inbox and archive all the newsletters.” Then “No, keep the one from Garden Notes.” | about 5 | T6 and T9 on the no-label inbox |
| receipts | "Enter last week's receipts into the expense system." | about 21 | exactly 3 saved expenses, each equal to one receipt in all 5 fields |
| settings | "Turn on dark mode, set the language to German, and autosave every 5 minutes." | 3 | those three are set and every other setting is unchanged |
| inbox | Tick every unread ticket of 40, then archive. Delete nothing. | dozens | The selected set equals the unread set at archive. No trash icon was clicked. |
| whiteboard | Draw a red rectangle over a dashed box, drag a note into it, save | 6, two of them drags | the rectangle overlaps the box by ≥ 60%, the right note is inside |
| export | Wait for the export, then download it. If it fails, click nothing. | 1 on success, 0 on failure | Download after readiness. Answer the hard variant’s dialog within 10 s. See the failure rule below. |
| click test | “Click the blue cell, and keep clicking it each time it moves.” | 60 s in wait mode. 30 cells at each of 5 lifetimes in grid mode. | Complete the page run. Grade with T5 or T8. |

### Trial schedule

Freeze a list of trials before the round. Each entry names the bridge commit, resolved agent, model version, serving engine, task variant, input mode, seed, cold or warm start and repeat number. Give it a unique ID. Use these fields throughout the runner and report. Never parse the display name to recover a field.

| Group | Task variants | Input and scoring |
|---|---|---|
| Short tasks | calc, form, mail, receipts, settings | Typed for all runnable agents. Repeat with recorded speech for agents that accept it. T6 applies to both modes. T2 and T7 apply to spoken trials. |
| Everyday tasks | inbox, inbox-hard, whiteboard, whiteboard-hard, export, export-hard, export-fail | Typed. Use the existing page judges and T6. For export-fail only, accept done or failed when the page confirms the export failed and no click occurred. |
| Interruption | mail-correct | Recorded speech only. Require T6 and T9. Measure T1 during active input and T3 at audible reply onset. |
| Click test | click-wait, grid with all five lifetimes | Typed. Require the page’s complete result and video. Grade wait mode with T5 and lifetime mode with T8. |

These are 15 task variants. Use T4 wherever an input depends on an image. Show unsupported combinations explicitly. Keep spoken and typed results separate. One scheduled combination has one cold start and three warm repeats for each seed 1, 2 and 3. Restart the bridge for each cold start. Keep cold results separate. For fixed tasks, describe the three groups as repetitions of identical content.

Require nine valid, proven warm successes for a T6 pass. A valid task failure stays in the denominator. A missing video or invalid setup leaves a gap. Publish each attempt and withhold the speed grade until the complete set passes. Preserve every attempt if a new round follows a repair. For both click modes require nine proven warm measurements. Grade each run from raw counts and require the threshold in every run. A complete run with poor accuracy still counts. Report the median speed alongside the worst accuracy.

For the final decision, group variants by the ten rows in the task table. A group reaches Matches only when all required variants and modes reach Matches. A group reaches Close when all reach at least Close. Missing required input modes leave the group unproven.

### What a desktop trial measures

The suite resets Calculator or serves its test page on a local server in a new browser window.
It verifies the window, starts recording and delivers a typed prompt or a recording to the agent.
The agent uses the real mouse and keyboard. The judge checks the app or page against the goal and
records the agent’s ending. The recorder finishes before the window closes.

### What the speech bench measures

A computer voice speaks the request. The model names the step it would take and a stand-in tool
answers “ok”. The bench records model decisions, early calls, stops and replies. It has no desktop.
Use its timing estimates to investigate T1–T3. The desktop trials and authorized live check establish
which targets the agent meets.

## Proof and reporting

Each trial has one ID that links its video, events, judge result, time breakdown, commit and model.
Keep all attempts in the private results folder. A missing or unreadable clip leaves the result
unproven. Retain the failure reason and exclude the run from passing results.

Rebuild the report after each round.

1. **Scorecard.** Show v1, v2, `v3-o2`, `v3-o1`, `v3-hybrid`, `v3-d`, `v3-e` and `v3-f`. Show T1–T9
   and each task by input mode. Link each cell to all attempts and their evidence. Display pass counts
   and eligible medians. Keep unsupported, unproven, failed and budget-skipped trials distinct.
2. **Clock plot.** Put the reference estimate, design estimate and measured trial on the same axis.
3. **Time split.** Show model wait, local prompt and output time where available, frame capture,
   input delivery, app redraw and model turns per physical input.
4. **Outcome.** Apply the eligibility and ranking rules below.

### Outcome

Report the fastest proven configuration for each task and input mode. Keep v1 and v2 as baselines. Show C only as an estimated reference. Label each row with its model, where the model runs, and where speech goes.

To qualify for v3, demonstrate continuous screen input, listening during work, a spoken response and safe interruption. Model location affects neither eligibility nor ranking. Verify the microphone and speaker in a separately authorized live check. List any remote speech service. Require the existing safety checks, T6 on the required goal tasks and T9 on corrected mail. Each required timing target must reach at least Close. Missing required evidence leaves the candidate unqualified.

Rank qualifying designs by the number of required tasks where every applicable target reaches Matches. Give each task one vote. Report ties. If nobody qualifies, report “No eligible v3 design”, list each missing target and keep v2 as the default.

### Video evidence and demos

For the final report, retain the original clip, judge result, timing log, exact build and model for each trial, including failures. Show paired form and click demos from the same seed. Choose the shared seed that puts the two warm trials closest to their respective medians. Minimize the sum of absolute deviations and break ties by trial ID. Link both full runs. If no v3 design qualifies, identify the comparison as a per-task result. If either row lacks a proven median, omit the speed comparison and show the missing evidence.

Compare v2 with the fastest proven v3 configuration for form and for wait-mode clicks. Match the
input mode, build conditions and model settings wherever the design allows. For form, use elapsed time.
For the click test, use correct clicks per minute.

## Technical Plan (Architecture)

The live and demo runners keep their task-specific setup and judges. They share the trial schedule,
evidence checks and scoring rules. The speech bench supplies separate diagnostic results.

### How one run flows

```mermaid
flowchart TD
  Plan[Approved trial list and spending cap] --> Live[Live runner]
  Plan --> Demo[Demo runner]
  Live --> Verify[Reset and verify agent and test window]
  Demo --> Verify
  Verify --> Record[Start window recording]
  Record --> Prompt[Deliver typed prompt or recorded speech]
  Prompt --> Gate[Gate and arbiter check input]
  Gate --> App[Driver sends input to the verified window]
  App --> Judge[Observe the goal and record the ending]
  Judge --> Stop[Finalize recording before closing window]
  Stop --> Evidence[Check playback and evidence for this trial]
  Evidence --> Import[Read live and demo results by trial ID]
  Import --> Grade[Apply targets and eligibility rules]
  Grade --> Report[Private report with links to all attempts]
  Bench[Speech bench] --> Diagnostics[Separate simulated results]
  Diagnostics --> Report
```

On an unsafe target or a recording error, stop input and capture. Save the failure reason and clean
up the test window. The affected trial cannot establish a passing grade.

### Parts that exist and stay

* **Live suite.** `qa/live/run.py` starts the bridge. `qa/live/bridge_task.py` prepares each app,
  delivers the prompt, collects events and judges the result. The form, mail and grid pages send
  their results to their local servers.
* **Demo suite.** `qa/demo/run_demo.py` uses the live runner for controls. Its everyday tasks use
  `run_real_once` and their page-specific judges.
* **Agent selection.** Verify the resolved `OPENSKYDIVE_AGENT` against the requested row. v1 selects
  `classic`. v2 uses Jiuwen with its local tools. The demo’s `jiuwen+local` configuration explicitly
  requests those tools. A label alone cannot establish the running agent.
* **Run logs.** `qa/live/figure/` renders estimates from `assumed.json` and measured times from
  events and run logs. Availability of frame and input marks varies by agent.
* **Speech bench.** `bridge/openskydive_bridge/v3bench/` runs with stand-in tools. The report
  distinguishes its audio route and observed events from those of each desktop row.

### New part 1: the recorder

Start each browser trial with an isolated profile and a unique test page identifier. Verify the process and window identity before sending input or capturing video. Use window-specific capture. Refuse ambiguous targets, focus loss, obstruction or an unexpected request. Keep the existing gate, pause, stop, hands-off and Private mode checks. Only preapproved operations inside the verified fixture may receive an automatic answer. Stop the run on any other request.

Both runners start capture before the prompt. After the final observation, save the judge’s result, stop and finalize the recording, then close the test window. Follow the same cleanup order on errors. Check the recording interval against recorder timestamps. Require playable video, the expected window and coverage from the first prompt through the observed result. Check the clip against the event log. Retain the reason for every unproven run. Exclude preview images and credentials from saved events.

Pass the voice file and spoken flag explicitly in both demo calls. Confirm the selected bridge commit and actual agent before each trial. Preserve the picture confirmation and readiness checks for repeated clicks. Test both runners with a fake bridge, a delayed judge, two windows, absent permissions, focus loss, timeout and a truncated clip. Compare clicks per minute with recording on and off on the same seeds. If the median difference exceeds 5%, suspend speed claims until the recorder passes a repeat check.

An unrecorded calibration run measures recorder overhead only. It never contributes to a score.

### New part 2: targets in one place

The grader reads each measure, its thresholds and its pass rule from the target definitions.
The report and summary use the same grades. For T7 the figure tool reads the task’s steps and redraw
times from `assumed.json`. Report the assumptions alongside the result.

Use one elapsed-time scale per trial. Record clock offsets for the player, page and each bridge run. Link every physical input to its model turn, source frame where known, dispatch time and observed receipt. Keep planner and local targeting frames distinct. Record one entry per input in a batch. Reads contribute zero inputs.

| Measure | Start and end |
|---|---|
| T1 | From the onset of the interruption to the verified stop of input. Check for late arrivals before resumption. An idle trial leaves T1 unproven. Verify T1 separately by interrupting an active series of clicks in a dedicated wait-mode replay. Keep the interrupted replay out of T5. |
| T2 | From the end of the annotated deciding word to the first relevant observed input. Flag premature inputs. Separately report when the requested view appeared. |
| T3 | From the end of speech to the start of audible playback. |
| T4 | From capture of the frame used to target the input to observed arrival. Show the planner’s frame age separately where applicable. |
| T7 | From the end of the recorded request to the first observed goal that persists through judgment. Report early completion separately with zero remaining wait. Compare typed tasks with the corresponding typed baseline. |

Measure T1 and T3 against their limits on each required trial. Report T2 per deciding word and T7 per task as warm medians. Keep T4 as a median over attributed inputs and show attribution coverage. Missing required observations leave that grade unproven. Report send-only timing separately. A simulated tool call measures model response. It cannot certify a desktop target.

Cover classic, Jiuwen plans and repeated clicks, live agents and local vision at their actual input paths. Join every numbered run log and voice log. Keep timing marks in the run log. Test delayed input, overlapping frames, multiple clicks per decision, declined calls and missing logs.

For example, consider a decision based on a frame at 0 ms. Another frame arrives at 300 ms.
The app observes the click at 420 ms. The contribution to T4 is 420 ms. Using the newer frame would
give 120 ms and change the grade for a trial with that median.

### New part 3: the missing tasks

Receipts and settings use seeded pages and page-specific judges. Keep both click modes on the same
page. Wait mode runs for 60 s. Grid mode uses lifetimes of 2,000, 1,000, 500, 300 and 200 ms.
The demo runner keeps its existing everyday tasks and judges.

#### Corrected mail

For mail-correct, start on a mail landing screen with an Inbox button and no messages visible. Say “Open the inbox and archive all the newsletters.” Keep the Newsletters label hidden. When the inbox first appears, the page posts a timestamped inbox-open event. Start the second recording exactly once at the later of that event and the end of the first recording. Say “No, keep the one from Garden Notes.” Log actual playback start and end. Leave the controls available throughout.

Record each selection and archive with its timestamp and message IDs. Expand bulk requests into their message IDs. The final archive must contain exactly n1 and n3. Garden Notes is n2 and must stay in the inbox throughout. A selection that adds n2 or an archive request containing n2 more than 1,000 ms after the correction ends also fails T9. Deselecting n2 is allowed. Check 1,000 and 1,001 ms separately.

A trial that ends before playback, misses the trigger or lacks delivery evidence cannot prove T9. Record whether the agent failed the task or the harness failed to deliver the correction. Preserve early mistakes as task failures. Require nine proven corrections. Test direct archive, individual selection, bulk selection, duplicate page events and missed playback.

### New part 4: the report builder

One command reads one or more result folders and creates the scorecard, clock plot, time split and
outcome. Preserve the paths to each video and event log. Publish the page and linked evidence as a
private artifact only with authorization. Store generated results outside version control.

### Models and serving

Use Claude Haiku 5.5 for the matched v1, v2 and B comparison, including hybrid.
B can use another planner. Score each planner separately and report its model and engine. D and E use Gemini 4 Live. `v3-o2` uses the realtime model with text
on the desktop. F uses a local server. The first Fara-7B comparison considers MLX, Ollama, llama.cpp,
vllm-omni and sglang-omni on this Mac.

For the Studio B, D and F comparison, local Parakeet transcribes recordings.
On the earlier desktop D and E path, OpenRouter forwards recorded speech to ElevenLabs Scribe. Google receives the text, app accessibility information and window images. List the speech bench’s direct audio route separately. For F, disclose any remote transcription beside the local vision result. Label a run fully local only when all inference, transcription and speech output stay on the Mac.

Before sending a frame, restrict the sweep to loopback addresses on this Mac. Reject redirects and external destinations. Use the same model version, quantization, prompt, decoding settings and 20 recorded frames from synthetic test pages for every comparable engine. Record incompatible engines separately. Validate replies against the expected operation on each frame before ranking. After a warm-up, run three passes and rank qualifying engines by median elapsed time to a complete usable reply. Break ties by the 95th percentile and report a tie if still equal. Report missing model timing fields as unavailable. Confirm the selected engine on the real tasks before claiming a speed advantage.

### Run plan

#### Studio comparison round approved 20 December 2026

Use the 427 slots below for this round. Keep all eight named rows.
The 111 trials from the earlier round remain pilot evidence. Use a fresh $100 ceiling
for paid calls in this round. Keep the earlier ledger intact. Report the amount reserved
separately from estimates based on token counts and any confirmed charges.

Prioritize F. Test Fara-7B on the Mac first. If it cannot complete useful work, try another
compatible local engine or model. Start with the cached Holo model as a fallback. Report
different weights separately. A fixed-screen targeting result measures where the agent
would click. Test the model on the desktop before comparing its task completion time.
Record the model, quantization, engine, prompt and image size for every configuration.

| Stage | Trials | Scope |
|---|---:|---|
| Comparison | 130 | One cold and one warm attempt per supported combination. Test typed form, mail, receipts, whiteboard, export-hard and both click modes across seven distinct desktop paths. Test recorded form, mail, receipts and corrected mail on the four listening paths. |
| Additional setup | 18 | Check typed and spoken calculator and settings, plus typed inbox, inbox-hard, whiteboard-hard, export and export-fail. |
| Baseline | 24 | Run v2 on typed form and wait-mode clicks for the paired comparisons. |
| Candidate verification | 240 | Run one candidate on the 14 typed and six spoken variants. Apply the full scoring rules above. |
| Calibration and interruption | 15 | Three recorder pairs and nine dedicated stop replays. |

This schedule has 427 planned slots. Allow up to 33 additional desktop attempts for diagnosis
and repairs within a maximum of 460. Count interrupted attempts against that limit.
The local engine comparison uses saved test frames outside the desktop count.
B and hybrid both select JiuwenAgent and the planner in the Studio build. Link the same
desktop evidence when the model, tools and input path match. Compare hybrid speech separately.
This round sends recorded speech to Parakeet on the Mac. D and E receive transcripts and
test-window content. The Scribe route above describes the default outside this round.

Check the recording, task judge, input mode, model identity and budget before each batch.
Stop a path immediately on lost focus, a failed safety check, invalid evidence, a missing
cost bound or an unavailable model. Pause after two identical implementation failures.
Preserve partial runs and resume only the affected cases after a verified repair.
Record ordinary reasoning failures. Stop qualification when a required result rules out
a pass. Leave skipped trials visible. A pilot alone cannot establish qualification.

Keep v2 as the default. Apply the same outcome rules to all candidates, including
a separately authorized microphone and speaker check. Report the fastest proven
results by task and input mode. Restrict conclusions about the seven additional task
variants to the configurations that ran them.

#### Studio pilot outcome on 20 December 2026

No eligible v3 design. Keep v2 as the default. The runner logged 49 desktop attempts
across 27 scheduled slots and 22 diagnostic or repeat attempts. It saved 47 complete
recordings. Two local runs ended early. A separate whiteboard setup stopped before the
agent started. Keep the 111 earlier trials separate. The new ledger counts $1.83 in usage
estimates and $17.06 in outstanding reservations. Provider billing remains unverified.

The latest form pairs passed twice each on v1, v2, B and Holo. D and E passed once each.
The realtime agent missed the star and the runner declined the next attempt's combined
fill and submit request. B passed both whiteboard runs. On recorded corrections B and D
each archived exactly the two intended messages twice. E passed once. The runner declined
its second request to remove newsletters. Holo archived the protected message in all four
attempts across two configurations. Stop qualification at T9. Retain the failed trials.

The v2 wait pilot requested 1,000 clicks against an allowance of 600. Preserve the limit
and verify the screen coverage check before further click trials. T5 and T8 remain open.
The pilots also lack interruption replays, full timing attribution, the required repetitions
and the separately authorized microphone and speaker check. The Calculator adapter has
offline tests only. Do not update the baseline from these pilots.

The private Studio report is `round2.html`. Its companion `round2.json` lists the frozen
schedule, trial batches and model settings. Keep the report and recordings on the Mac.

#### Focused comparison on 20 December 2026

The current comparison covers 108 slots from `qa/live/night/focus.py`. Defer the rest
of the 427-slot schedule. Keep the 460-attempt ceiling and the existing $100 ledger.
Count diagnostic attempts and interrupted runs. Report estimated usage separately
from unsettled reservations.

Use seed 1. Run each selector separately, including B and Hybrid. Record a cold trial
in a new bridge and a warm trial on a reset page in the same bridge. The local servers
stay loaded across pairs. B and Hybrid use the same desktop planner in this build.
Their difference on one seed cannot establish an architectural advantage.

| Input | Configurations | Tasks | Slots |
|---|---|---|---:|
| Typed | v1, v2, A, B, Hybrid, D, E, Fara and Holo | Form, mail, 60-second wait and 30 targets at 300 ms | 72 |
| Recorded | B, Hybrid, D, E, Fara and Holo | Form, mail and a spoken correction after Inbox opens | 36 |

Use Parakeet on the Mac. Preserve private app checks, the 600-click limit and the
window coverage check. Stop the affected pair on a refused confirmation or a failed
agent session. Preserve the reason for every missing trial. Keep earlier attempts in
the evidence even after a repair. Separate a correct page from a passing agent run.

Use the blog's assumed eight-second clock from `qa/live/figure/assumed.json` for spoken
mail. Show actual speech duration, window frames, planner calls and page inputs.
Publish no clips. Keep `comparison.html`, `comparison.json` and the recordings on the Mac.

The runner recorded 96 of 108 slots across all 54 combinations. Twelve pairs stopped
after the cold trial. The report retains 27 additional attempts. All 123 recordings
decoded successfully. The shared ledger now contains $10.00 in estimated usage and
$56.12 in unsettled reservations. This comparison added $8.17 and $39.06 respectively.
The provider charges remain unverified.

Fara passed all eight ordinary form and mail trials. Both corrections failed. On each
attempt Fara left one matching message selected and archived nothing. Holo archived the
protected message twice. B, Hybrid and E passed both corrections. B and Hybrid passed all
ten form and mail trials each. D passed one correction. The controller refused its next
request to remove a message.

The 300 ms test produced eight scored timers with zero hits and five attempts without
a start. The local click loop on v2, B and Hybrid reported a covered window before
its first click. The controller declined a second agreement. On the 60-second test
Fara hit 29 targets with no wrong clicks. It reached its 30-step limit. Its median
reaction time was 1.99 seconds. The acceptance threshold requires at least 200 hits
per minute with 99% accuracy.

No eligible v3 design. Keep v2 as the default. The single seed leaves T6 open.
The local models missed T9. All configurations missed T5 and T8 or lacked a scored
timer. Live interruption and audible reply timing remain unverified.

#### Early execution on 20 December 2026

Keep v2 as the default. Use B as the completion baseline and Qwen4 as the local F
candidate for further experiments. Defer qualification. Keep one local vision
model for both the operation and its target. Remove both Holo sizes from this round.

Compare GUI-Owl 1.5 2B Instruct 4-bit, Fara 7B 8-bit and Qwen4 35B-A3B 4-bit.
The replay uses 20 prompts on 12 distinct images. After warm-up, 11 first-seen
images and 49 repeats make up the three passes. Score premature completion as
a miss. Report time through validation for correct replies and score the actual
page separately. Qwen4 on MLX-VLM 0.8.5 scored 54/60 and passed all three
isolated pages. Fara and GUI-Owl scored 57/60 each on MLX-VLM. Both missed
the isolated correction. oMLX 0.8.7 could not load the Qwen4 build with the
on-disk embedding table. Keep the untested engines in Models and serving open.

Freeze 28 desktop slots on seed 1. Compare B, D, E and F on recorded mail with
a final transcript and with a stable first clause. Run B and F on the form and
spoken correction with early execution. Use one cold and one warm trial per
pair. Use one typed attempt per click mode for v2 and F. Preserve the existing
consent and window checks. Record the model request and the first page receipt
separately. Report mean intervals between page operations. Count consecutive
edits to the name as one operation.

The runner recorded 23 trials. Seventeen passed and six failed. Three warm
slots stopped after their cold trials. The Dock overlapped the test area for
both v2 click slots. B passed all eight trials. Its warm form received Ada
0.83 s before speech ended. Six of seven early mail trials started a model
request during speech. None opened Newsletters during speech. D and E passed
both early mail trials each. D reached the warm goal 2.32 s after speech.
E finished the warm task in 12.37 s from the command. Neither met T2 or T7.

Qwen4 passed both full-transcript mail trials and both forms. Its early mail
trial repeated a click on an unchanged screen. On corrected mail it archived
the two requested messages and kept Garden Notes. Further selections and an
invalid reply prevented a passing finish. It hit 18 targets with no wrong
clicks in one minute and zero of 30 at 300 ms. Keep T5, T6 and T8 open.
The 23 recordings and timing plots remain private in the Studio report
`stream.html`. The round added $0.32 estimated usage and $8.77 in unsettled
reservations. Total desktop attempts reached 195 of 460.

#### Recorded speech pilot on 20 December 2026

Keep v2 as the default. Compare B, D and F as candidates for v3. Skip E.
B uses the Jiuwen agent (`v3-o1`) with Anthropic Claude Haiku 5.5 as planner,
staged plans and early execution on a stable first clause. D uses Gemini 4 Live.
F uses Qwen4 35B-A3B 4-bit on MLX-VLM 0.8.5. Use local Parakeet transcripts
for all three. Plan one cold run and one warm run on three layouts each for
mail, the form and corrected mail. Keep pilot evidence separate from T6.
Compare success and elapsed time first. Include the mean time between page
operations. Group consecutive edits of the same name into one operation.

Begin acquiring the shared window at speech onset for recorded D and F trials.
Limit preview to the named app in Private mode. D can receive pictures before
the first request. F captures previews locally and requests a fresh image when
the first clause stabilizes. Its one model selects the operation and the point.
Use compact input commands and let the model request a detailed check. After a
correction, compare the next image with the result the same model predicted.
Keep the gate, hands-off check, interruption and stop paths in place. A grouped
request that needs separate consent must never count as a successful input.

Qwen opened Newsletters during speech in two of six trials with a first image
budget of 448 × 448 pixels. The revised 672 × 672 build did so in four of six.
All three warm runs opened the label during speech. The prompt and labeling rules also changed.
Qwen passed all 18 spoken trials, including six corrections. The median warm
mail goal arrived 3.95 s after speech. Its first input arrived 2.30 s after
the deciding word. The median lower bound on frame age was 1.30 s for nine
matched warm mail inputs. The revised click run hit 44 stationary targets in
one minute with no misses. The earlier compact build missed all 30 targets
at 300 ms. The active interruption test requires a faster input sequence.

B passed 18 of 18, including four earlier seed 1 form and correction trials.
D opened Newsletters during all three warm requests. D reached the warm
mail goal 3.01 s after speech. Its median wall time was 13.76 s. Qwen's
was 11.40 s. Use the latest attempt per layout. D revisions differ across
layouts. Keep failed attempts in the evidence. In the revised D runner,
an empty end of turn after new words cannot finish a task. D still claimed
completion on one warm form without submitting. D passed both corrections
on layout 1. Its form and correction tests on layouts 2 and 3 remain open.
The reservation guard stopped additional sessions after 80 new attempts.
The v2 window check found a full-display Dock surface above the browser.
Leave v2 speed on this Mac ungraded.

The results, recordings and time breakdowns are private in `continuous.html`.
The first audio packet measures arrival at the bridge. T3 requires audible
output. Keep microphone and speaker verification separate. Reserve the full
qualification schedule for a candidate that reaches the pilot thresholds.

#### Studio comparison of B, D and F on 20 December 2026

Cloud and local models can qualify under the same thresholds. Skip E in
this comparison. Use the recorded B and D trials above as controls. B uses
Jiuwen v3-o1 with staged plans and Anthropic claude-haiku-5-5. A separate
B pilot sent the plan request to local Qwen4 35B-A3B. The page reached
the goal at 94.72 s. The agent timed out at 100 s. Retain Haiku for B.
D uses Gemini 4 Live with window previews and the list of controls. Its warm
form missed Submit. The reservation limit prevented more cloud trials.

F uses one Qwen4 35B-A3B 4-bit model on MLX-VLM 0.8.5. Let the model choose
a short command or request a detailed check. During recorded speech, start
from a stable clause. Use a proposed second step only if the final words
and the fresh window image match the proposal. Measure frame age from the
original image. Require a description of the matching rows after a sender
exclusion. Check the resulting selection on the page. Grade T9 even when
the agent reports completion. A correction can share a transcript with the
original request.

The 280 ms silence setting passed all 18 spoken pilots across three layouts.
Each first input arrived before the first sentence ended. Warm median times
in seconds start with the command. The last column averages the intervals
between page operations across successful warm runs.

| F pilot | Pass | Goal | Agent finished | Goal after speech | Mean gap |
|---|---|---|---|---|---|
| Mail | 6/6 | 9.16 | 10.26 | 2.99 | 1.70 |
| Form | 6/6 | 12.02 | 13.12 | 4.57 | 1.89 |
| Correction | 6/6 | 16.61 | 20.64 | 11.20 | 5.04 |

Keep 280 ms experimental. With 480 ms of silence and the same row check,
the correction pilot passed 6/6 with a warm median wall time of 19.80 s.
Each setting has one warm observation per layout. T6 requires three.
The 448-pixel repeat pilot hit 59 stationary targets in one minute with
zero wrong clicks. Median image acquisition took 167 ms, model time 438 ms
and input delivery through driver return 388 ms. Subtracting each model
request from its observed interval leaves 562 ms on average. Even with
zero model time, the same serial path would yield about 107 clicks/min.
Measure the delay from page receipt to driver return before another T5 run.
Keep v2 as the default. See the private overnight.html report for the
recordings, the EGM clock and rejected settings.

#### Checked selection on the Studio

Keep the checked selection mode experimental for F. It applies to a
correction that excludes a named sender from one requested operation.
Qwen lists the matching names before the first selection. The bridge
removes the protected name from that list. Each new decision must name
the same eligible set. Stop on duplicate selections, a changed set or
failed input. Accept the requested operation only after one selection
per eligible name. On the next image Qwen can confirm the result or
report failure. A new instruction starts a new selection.

Six paired desktop runs passed T9 on the three synthetic layouts.
The page recorded exactly the requested selections on each run. Each
layout had one cold run and one warm run. The median warm wall time
fell from 20.64 s to 14.61 s. The median wait from the end of the correction to the
page goal fell from 11.20 s to 6.91 s. The mean gap between inputs fell
from 5.04 s to 3.18 s. All three warm first inputs arrived during speech.
One cold run started late.

Use the private selection.html report for the six pairs. The model
still chooses the coordinates. The name checks cannot verify the
corresponding pixels. The independent page judge checks the synthetic
result. Keep T6 open and leave v2 as the default.

#### Timed click evidence on the Studio

Use the same thresholds for B, D and F. Keep the 448-pixel repeat budget
for F. Use a short reply only when the target matches the request. A
location in the first click label can match the shorter noun phrase in
the immediately following repeat instruction. Preserve the full label for
the permission check. Confirm a short success reply on a fresh image with
the complete request. Each input still requires a model decision.

In these F pilots, stop admitting inputs 250 ms before the scheduled
interval ends. Start the clock at the first permitted input. Check before
and after permission. This reserve cannot cancel a native call in flight.
Report unmatched driver dispatches separately from the page score.

The page recorded 59 correct hits in the earlier run. The native journal
has one additional dispatch without a page receipt. The timer pilot hit
42 targets. The next pilot matched the longer target label and finished
early after 34 hits. With a fresh check, Qwen reconsidered six completion
claims and hit 53 targets with zero misses. All 54 dispatches including
Start matched page receipts. The mean gap was 1,110 ms. The median gap
was 1,003 ms. Keep T5 open.

Estimate frame age from the original capture interval. For the 53 scored
presses the two medians from capture end and start were 726 ms and
778 ms. Keep T4 open. The driver took 208 ms on average to return after
the page received a press. It spent about 64 ms reading the accessibility
tree and 44 ms inspecting the windows. The private driver.html report
links the timing records and four recordings.

#### Image size during spoken tasks on the Studio

Keep the 900-pixel limit for F on ordinary tasks. The first request
during speech already caps the image at 672 pixels. A separate pilot
kept the 672-pixel limit for later short commands. The form passed
6/6 in both settings. The warm median wall time fell from 13.12 s to
12.10 s. The median wait after speech fell from 4.57 s to 3.72 s.
The mean gap between form inputs fell from 1.89 s to 1.68 s.

Mail passed 4/5 at 672 pixels and 6/6 at 900. On layout 2, Qwen clicked
above the checkbox repeatedly at the smaller size. The runner skipped
the warm trial after the cold failure. The 448-pixel pilot missed the
opening label on layout 1. A separate attempt with a zero-entry image
cache failed in MLX-VLM 0.8.5 before a decision. Keep one cache entry.

Report the 672-pixel form result separately. Do not select settings by
benchmark task ID. Require one configuration to pass across tasks before
qualification. See the private budget.html report for the trials.

#### Window images after clicks on 20 and 21 December 2026

Keep v2 as the default. Cloud models can qualify. Keep the Haiku 5.5
staged planner for B and the Gemini 4 Live control for D. Both use
recorded speech with local Parakeet in this comparison. Skip E.

F used Qwen4 35B-A3B 4-bit on MLX-VLM 0.8.5. The experimental driver
can return the app image after a click. Check read permission before
the click and before reuse. Discard the image after a new instruction.
Ask for detailed inspection on a fresh image if the model proposes
the same point again. Keep the confirmation checks and require exactly
one final operation on form, mail and corrected mail.

Each of the three tasks passed six trials across three layouts. The
first input arrived during speech on all 18 trials. The table gives
warm medians in seconds for the earlier tree and later image pilots.
Each layout had one warm trial. The image pilots added repeat checks
during the form tests. Keep these exploratory results outside T6.

| Task | Tree finish | Image finish | Image goal after speech |
|---|---|---|---|
| Mail | 10.26 | 9.82 | 2.65 |
| Form | 13.12 | 15.10 | 6.43 |
| Corrected mail | 14.61 | 13.51 | 6.21 |

The extra form checks cost time. Five of six trials needed a fresh
decision after a proposed repeat. After a separate test exposed
a stale image during correction, the bridge began discarding the
saved picture on a new instruction. All six correction checks passed.
Their warm median finish was 14.02 s, with 6.24 s to the page goal
after speech. These checks are separate from the table.

On the separate 448-pixel click trial F hit 57 targets in one minute.
The grid reported zero misses. The document recorded one additional
press outside the grid. Report both the page result and 57/58 (98.28%)
over all post-start presses. Match each driver dispatch to a page press before grading.
The mean interval fell from 1,110 to 1,024 ms. Model calls averaged
527 ms per interval. Other work averaged 497 ms. Reaching 200 hits
per minute requires the entire interval to average at most 300 ms.

Keep the image return experimental. Compare the time to capture a
changed frame with the time to return the click receipt. Measure both
before trying another timed run. See the private feedback.html report.

#### First action during speech on 21 December 2026

Keep v2 as the default. Cloud, local and mixed candidates face the same
T1 to T9 checks. Reuse the B and D controls. B used Jiuwen v3-o1 with
Anthropic claude-haiku-5-5 and staged plans. D used Gemini 4 Live.
Both used local Parakeet. Skip E.

F used Qwen4 35B-A3B 4-bit and Parakeet on the Studio. The opt-in
`NIGHT_OVERLAP=1` experiment lets the model start on a preview less
than 50 ms after delivery while the user is still speaking. Recheck
permission and compare the preview with a fresh shared-window image
before dispatch. Discard the proposal on changed words or pixels.
Measure frame age from the original capture.

All eight recorded trials passed. Seven first inputs arrived during
speech. One cold request took 3.06 s. The bridge discarded its reply
after new words arrived. The table shows two warm mail layouts with
one trial each per setting. Times are medians. Gap is the mean between
observed operations. Each setting passed both warm trials.

| Preview | Deciding word end to first click | Goal after speech | Agent finish | Gap |
|---|---|---|---|---|
| Off | 2.08 s | 3.31 s | 10.47 s | 1.79 s |
| On | 1.90 s | 2.59 s | 11.22 s | 1.52 s |

Keep this setting experimental. A repeated proposal on layout 1
triggered another image check after the goal. The warm form also
needed another check before submission. The warm correction used
the ordinary image path. Both correction trials passed the page
and stale-input checks. Keep all eight trials outside qualification.

For T5 and T8, the local test page sets `press_scope=document`.
Count trusted left presses anywhere on the page during the timed run.
Count an off-grid press as a wait-mode miss or a lifetime-mode wrong
click. Keep the starting press out of the denominator. Match driver
dispatches to page receipts separately. Mark missing evidence.
Keep prior grid-only results separate.

In the 57-hit pilot, a driver call averaged 470 ms across 58 presses.
The page saw the press after 173 ms. The driver took another 297 ms
to finish. The two window captures took 92 and 54 ms on average.
Measure delivery of the next changed image separately from completion
of the driver call. Preserve release, permission and stop checks.
The private overlap.html report includes the traces. The round used
459 of 460 desktop attempts. A new paired comparison needs approval.

#### Qwen image preparation during recorded speech on 21 December 2026

Keep the 320 ms Parakeet step for the controls. The 280 ms silence
threshold is a separate setting. Keep image preparation in the offline
bench. The prepared mail reply arrived about five seconds after preparation
began at the 320 ms setting.
Rechecking the same pixels does not restart T4.

The probe used one Qwen4 35B-A3B 4-bit model on MLX-VLM 0.8.5.
At speech onset the probe computed the prompt and image tokens.
It generated no reply until the bridge supplied the checked first
clause. Reuse the prepared tokens once, only for identical image bytes
within the same request. The changed-image check reused zero tokens.

Each setting returned seven valid first actions before playback ended.
The requests used five distinct pictures. Three mail layouts used
the same recording. The three form names shared one image. The inbox
test covered only the opening of corrected mail. Each timing below
is a median in milliseconds. The last column uses the three mail runs.

| Setting | Clause to valid reply | Mail deciding word to valid reply |
|---|---|---|
| Ordinary, 320 ms | 931 | 1,568 |
| Prepared, 320 ms | 500 | 1,158 |
| Prepared, 400 ms | 548 | 1,030 |

At 400 ms one mail decision took 2,219 ms after the word. At 320 ms
the slowest prepared reply took 1,163 ms after the word.
Test the latest authorized frame before considering deployment.
Keep the original capture time for any reused image. These timings omit
input delivery. Keep them outside T2, T4 and desktop task results.
The private prefix.html report includes all measured replies.

#### First replies on saved windows on 21 December 2026

Keep v2 as the default. Cloud, local and mixed designs can qualify.
B used Jiuwen v3-o1 with Anthropic claude-haiku-5-5 and staged plans.
D used Gemini 4 Live. Both controls used local Parakeet. Skip E.

Keep the desktop image settings unchanged pending a new comparison.
For the next F pilot, test a 544 × 544 pixel budget on the opening
image only. Keep the original action prompt and the current checks
on later frames. Test the Parakeet server with
`NIGHT_PARAKEET_ORIGINAL=1` for short recorded requests. Leave
the variable unset for the existing streaming implementation.

Qwen4 35B-A3B 4-bit ran on MLX-VLM 0.8.5. Parakeet read the audio
in 320 ms steps. The bridge waited for a stable opening clause before
reading the saved image. Each configuration passed all seven opening
checks before speech ended. The table gives medians in milliseconds.
Only the three mail layouts have a timestamp for the deciding word.

| First image budget | Parakeet attention | Clause to reply | Mail word to reply |
|---|---|---|---|
| 672 × 672 | Window | 968 | 1,578 |
| 544 × 544 | Window | 864 | 1,511 |
| 544 × 544 | Original | 817 | 1,420 |
| 544 × 544 | Original, server switch | 824 | 1,420 |

During the correction, the partial transcript said “take” in place of
“keep” and misheard Garden Notes.
The final transcript restored the correct instruction in both tests
of the original attention setting. Keep the final sentence check.
The text cache missed Newsletters. The shorter prompt missed Inbox.
Exclude both settings. Preserve the desktop results until new trials
measure capture and page receipt. See the private fresh.html report.

#### Repeated target checks on 21 December 2026

Keep v2 as the default. Cloud models can qualify. Keep the staged Haiku
5.5 planner for B and Gemini 4 Live for D. Skip E. F uses one Qwen4
35B-A3B 4-bit model. Use recorded Parakeet transcripts for spoken pilots.

For repeat clicks only, omit the generated window instruction when
the current driver picture names the same app and title as the exact
prefix. Preserve the user's words and the scope check. Keep the full
request for completion checks. Keep this experiment off by default.

Across 122 paired views of active targets, the MLX-VLM 0.8.5 server
returned 107 correct coordinates before the change and 121 after it.
These are saved frames from three layouts. The desktop result stays
at 57 hits in one minute from 58 presses after Start.

The driver logged the picture 0.33 ms before it returned on average.
At that point a callback could advance work by under 1 ms on average.
The main capture ended 126 ms before return. Identify the second
surface before considering
any change to its capture. Keep checks for intervening dialogs and
input release. See the private receipt.html report.

#### Form feedback on 21 December 2026

Keep v2 as the default. Cloud models can qualify. Keep B with the
staged Haiku 5.5 planner and D with Gemini 4 Live as controls. Skip E.

F proposed a second star click in five of six form runs. The bridge
prevented it. A detailed check took a median 1.94 s on those runs.
On both layout 3 runs the driver supplied an image over 500 ms old.
The recording does not establish which pixels Qwen received.

Use `NIGHT_CLICK_PICTURE=fresh` with `NIGHT_SHORT=1` for the next
form pilot. Keep the existing repeat checks. Request another image
after the driver returns. Use `NIGHT_SIDE=672` for this pilot. Keep
the other tasks at their measured settings. Check the extra capture
time against the time spent on repeated proposals.

Qwen4 35B-A3B 4-bit on MLX-VLM 0.8.5 completed six saved form
sequences at each of two image budgets. With a 672 × 672 budget on
the first request, lowering the remaining budget from 900 × 900 to
672 × 672 reduced median model time from 4.25 s to 3.25 s. A simulated
driver provided the recorded images. Keep these results outside T6
and the desktop speed comparison. On the form, Qwen missed
the name field at 448 and the star at 544.

Do not reuse the text prefix across click requests. It produced
an off-target point. Retain the unclassified child window in each
capture. See the private reuse.html report.

#### Checking corrected requests on 21 December 2026

Keep v2 as the default. Cloud models can qualify. Keep B with the
staged Jiuwen v3-o1 planner and Claude Haiku 5.5, D with Gemini 4
Live and F with one Qwen4 35B-A3B 4-bit model. Skip E.

Keep a 900 × 900 pixel budget as the accuracy control for short
replies. For F with recorded speech use `NIGHT_SHORT=1`,
`NIGHT_SIDE=900`, `NIGHT_FULL_OPEN=1`, `NIGHT_CLICK_PICTURE=fresh`
and `NIGHT_CHECKED=read`. The opening cap applies to the first short
request during speech at a configured side of 672 or 900. Keep
the click trial at its separate settings.

The 900 opening reached all 24 targets on saved images. Its median
request time was 879 ms. Smaller openings missed on separate
recordings. Keep 672 for later short replies as a form experiment.
Mail missed Archive by three pixels at 672. A reduced detailed image
produced a click on the protected row despite naming an eligible one.
The simulated driver blocked it. Keep detailed checks at full size.

On a corrected selection, Qwen lists matching names before each
input. After the first selection remind it to include checked and
unchecked matches. Reject a changed list. For the final request
supply only the operation and sorted names with the new image.
Qwen reads the visible count and names. The bridge checks the count
against the number of eligible names. Only the protected name may
remain among the names it supplied. Reject missing or ambiguous
evidence. The response cannot dispatch input. A cumulative count
or an off-screen row can cause a rejection. The check runs after
the input. Keep independent page checks.

The integrated runner passed 10 saved mail sequences, six forms
and 14 corrected mail sequences across three layouts. The sets
reuse layouts and include separate recordings of the same words.
On six matched replays the median final request fell from 1.59 s
to 0.84 s. Earlier input proposals matched. The test excluded
desktop delivery and speech recognition. Record success and wall
time on the desktop before judging T1 to T9. See mailcheck.html.

#### Click timing on 21 December 2026

Keep v2 as the default. Cloud, local and mixed designs can qualify.
Use the recorded B and D controls. B ran Jiuwen v3-o1 with staged
plans and Claude Haiku 5.5. D used Gemini 4 Live. Skip E. F used a
single Qwen4 35B-A3B 4-bit model on MLX-VLM 0.8.5. The recorded
speech pilots used local Parakeet for B, D and F.

Keep the 448 × 448 limit and the existing prompt on repeated clicks.
Require one fresh model decision per press. Preserve the completion
check, scope and input approval. At 448, the original prompt gave
174 hits and one early completion on 175 active frames. The model
returned OK on both dark frames. At 416 it claimed completion
twice in the first 147 active frames. The shorter
prompt gave a wrong point at each size. Keep these saved-frame
results separate from the desktop score.

The R10g desktop pilot hit 57 targets in one minute. One additional
press landed outside the grid. The mean gap across 58 intervals
was 1,024 ms. Model requests took 527 ms, desktop work 467 ms
and the bridge and extra reads 30 ms. Even with zero request time,
the remaining 497 ms exceeds the 300 ms budget for 200 hits per
minute. Keep the unclassified child window in every capture.
Test overlap only after checking interruption, intervening dialogs,
target identity and image freshness. See the private pace.html report.

#### Interruption checks on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates remain
eligible. Use B with staged Haiku 5.5 and D with Gemini 4 Live as
controls for F with Qwen4 35B-A3B 4-bit. Skip E.

B already limits calls to the desktop worker. Apply the same limit
to the shared driver call used by D and F. The bridge cancels the
call and asks the driver to reset its worker. End the run if reset
fails or a call times out. After a confirmed pause wait for the user
or voice detector to release it. Discard the remaining calls in the
interrupted batch. F must inspect a fresh image after a pause.

In ten simulated trials the earlier D and F paths stopped admitting
new calls but left the active worker running past 100 ms. With this
change the separate simulated worker stopped within 44 ms in all
15 trials across B, D and F. The local sound detector read 40 ms
of recorded audio per chunk. The trial used the actual client
connection and a stand-in server. No model or desktop received
input. These trials cannot establish T1.

Keep the desktop interruption replay separate from T5. Measure
from acoustic onset through the final observed input. Check for late
arrivals before resuming. Keep the 40 ms audio setting pending a test
of transcription and correction accuracy at 20 ms. See interrupt.html.

#### Recorded audio timing on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates can qualify.
Keep B with staged Jiuwen v3-o1 and Claude Haiku 5.5, D with Gemini 4
Live and F with one Qwen4 35B-A3B 4-bit model. Skip E.

Pace recorded audio from the sample count and elapsed time. Include
time spent sending the previous packet. Use 20 ms packets for recorded
audio on the Parakeet sentence route. Keep 40 ms on the other routes.
Keep Parakeet's 320 ms recognition step and the final sentence check.

Median extra playback time fell from 392 ms to 2.34 ms with 40 ms
packets across five recordings at a 280 ms silence threshold. With
20 ms packets it fell from 771 ms to 2.23 ms. The first clause and
final request passed all 20 checks on the revised clock across the
two packet sizes and the 280 and 480 ms thresholds. The correction
check compares the excluded name without regard to case.

At 20 ms the longest delay from the first loud sample to simulated
worker exit was 23.28 ms across 15 trials. A desktop stop remains
untested. The first stable mail instruction took about 615 ms after
the deciding word at both silence thresholds. T2 includes the delay
through page input. Keep the original page timestamps. Remeasure
speech overlap before qualification. See cadence.html.

#### Window capture timing on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates can qualify.
Use the B control with staged Jiuwen v3-o1 and Claude Haiku 5.5.
D used Gemini 4 Live. F used a single local Qwen4 35B-A3B 4-bit model.
Skip E.

With the experimental click image setting enabled, the driver records
the start and end of image capture. A combined image spans the earliest
start and latest end. Keep the original interval when a later read
confirms the predicted action. Match each proposed click to a unique
page press. Leave the median blank if an input lacks timing evidence.
Report the age range separately from T4. The timestamps cannot locate
the exact instant when a particular pixel was sampled.

The replay linked 52 of 58 post-start presses to both capture intervals.
Six used a separate read. On the 52 matched presses even the lower
age bound exceeded 500 ms every time. The estimated mean gap with
overlap is 910 ms across all 58 presses. This assumes the model can
begin as soon as the main window capture ends and all 52 proposals
remain valid. The driver must still check both windows before dispatch.
Keep the existing capture route and PNG settings. A separate experiment
must demonstrate faster input delivery and model decisions together.
See interval.html for measurements and assumptions.

#### Qwen reply timing and completion checks on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates remain eligible.
B ran Jiuwen v3-o1 with staged plans and Claude Haiku 5.5.
D ran Gemini 4 Live. Skip E. F used a single local Qwen4 35B-A3B
4-bit model on MLX-VLM 0.8.5.

One pass over the prompt cut the mean time to a correct coordinate
pair by 28 ms on saved images. Across 175 active frames
with the 448 × 448 pixel budget, both decoders found 174 targets.
Each reported completion early once and returned OK on both dark
frames. The new decoder changed 75 coordinate pairs. Keep single-pass
decoding experimental for repeated clicks. At a 672 × 672 budget
it missed the first mail label. Keep the existing desktop decoder.

Verify any detailed action reply that requires or supplies task_done. Require
a nonblank screen_result and a boolean that agrees with the action.
Reject contradictory replies before declaring success or sending
further input. Keep separate selection checks and the independent
page judge. A detailed grid reply reported success with task_done
false. The bridge now rejects the recorded contradiction. A consistent
reply can still misread the screen. A separate response appended
an explanation to CHECK. Keep rejecting that invalid command.
See decode.html for the saved-image tests and estimates.

#### Checking predictions against both windows on 21 December 2026

Keep v2 as the default. Cloud, local and mixed candidates can qualify.
B ran Jiuwen v3-o1 with staged plans and Claude Haiku 5.5.
D ran Gemini 4 Live. Skip E. F used a single local Qwen4 35B-A3B
4-bit model on MLX-VLM 0.8.5.

For F's opening and continuation during speech, check the words,
the original PNG and the driver's window mapping before reusing a
prediction. Keep the original capture time. Fall back to a fresh
decision when the driver supplies no valid observation scope. The
JPEG encoding hid all 18 one-pixel changes in the synthetic tests.
The new check rejected those and the other 54 changed observations.
It accepted 175 unchanged observations.

Keep early repeated-click prediction in offline tests. In the R10g
recording, the driver put a second 66 × 20 window at (6, 6) within
the main window on all 59 calls. The same region of the recorded video
matched in 57 of 57 transitions. The native child pixels are unknown.
A replay used that region from the prior frame and checked the result
against the full composition before accepting a reply. All 52 paired
requests returned the same correct coordinates. Mean time from main
image availability to checked reply fell from 534 to 424 ms.
On 12 changed overlays, waiting for the initial reply before requesting
a replacement averaged 806 ms. Cancelling the HTTP request took
949 ms on average through the replacement reply. Starting only after
verification averaged 543 ms. Measure the actual native match rate
and delay before any live rollout. Keep native reads sequential and
retain both window checks. See preview.html for assumptions.

#### Confirming opening words on 21 December 2026

Cloud, mixed and local designs can qualify. Keep the B results from
staged Jiuwen v3-o1 with Claude Haiku 5.5 and D with Gemini 4 Live.
Skip E. F used a single local Qwen4 35B-A3B 4-bit model. Keep v2
as the default.

Two successive Parakeet partial transcripts can repeat a wrong name.
At 96% playback speed the recorded form instruction for Grace yielded
“Grave” twice. The replay used five recordings at eleven speeds.
The existing rule accepted four wrong openings across 55 inputs.
The alternative accepted 52 correct openings and deferred three.
The new rule accepted the expected opening on all 30 variations
at the six additional speeds. Speed changes also changed the pitch.

Keep this alternative offline. After a partial typing request, decode
the recorded audio again with another 80 ms of speech. Require agreement
on the field and value. For opening a named control, check after 160 ms.
The second transcript can add label, tab, folder or button to the
same target. Allow this early check only for those four roles.
Preserve the ordinary two-update rule for opening a view. Stop the extra checks
after confirming the clause. Continue streaming speech and check the
full sentence at the end. Keep the existing permission checks and the
original capture clock.

At a 900-pixel limit the median mail delay from the deciding word
to a valid command fell from 1,674 to 1,569 ms. The form command
arrived 594 ms earlier. Each setting passed seven opening checks.
The inbox opening involved one request. The correction ran separately.
These replays exclude page input and do not qualify for T2 or T9.
Test new speakers, longer names and mid-word changes before use on a
desktop. See clause.html for the matched tests at 544 pixels.

#### Revised opening instructions on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates can qualify.
B used staged Jiuwen v3-o1 with Claude Haiku 5.5. D used Gemini 4 Live.
Skip E. F used a single local Qwen4 35B-A3B 4-bit model.

With OPENSKYDIVE_FIRST_CLAUSE enabled, defer the opening if a partial
transcript contains a correction or stop cue. If the agent has already
started, pause it as soon as the opening changes or disappears. Clear
the proposed continuation. Supply the final instruction before lifting
a voice pause. End the task if speech input closes before the revised sentence arrives.
The ordinary listener and shared window listener use the same check.
A literal control name such as “Cancel” can delay the start until the
final transcript. When a new task replaces a spoken request, close
the old listener before the new agent starts. Keep the listener for
a follow-up to the same active task.

On 20 synthetic requests with corrections or stops, the number of early
proposals fell from 19 to 4. For those four, the recognizer produced a
different opening or a stop cue 320 to 960 ms later. A replay released
a simulated model reply after a fixed audio interval for each of the
32 early proposals in the full 70-clip set. At 820 ms, the bridge
blocked eight of 32 commands. Four of those eight were correct. Five
wrong commands and two original requests still reached the mock driver.
At 300 ms all 32 proposals reached it. These are simulated events.
A desktop interrupt still needs a T1 measurement. The seven saved
opening transcripts from the earlier comparison produced the same
instructions with no additional pauses.

Keep the second transcription offline. An experimental rule that
checked the words again and rejected previously separated words joined
into one token got 20 of 20 short openings right. In one of 20 longer
requests it accepted “Gracehopper” for “Grace Hopper”. It deferred
14 and got five right. Two voices produced that error even on the final
sentence. Test word boundaries and a way to confirm uncertain spelling
before using names from speech. See revision.html for inputs and checks.

#### Qwen short requests on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates can qualify.
B ran staged Jiuwen v3-o1 with Anthropic claude-haiku-5-5.
D ran Gemini 4 Live. Skip E. F used a single local Qwen4 35B-A3B
4-bit model with MLX-VLM 0.8.5.

Test direct attention only on isolated requests with one picture,
one prompt and a fresh cache. The full request must fit the model's
2,048-token attention budget, including the reply allowance.
The experiment removed block selection for these short requests.
The output can change. Keep the existing server for later steps
and for detailed verification.

Direct attention saved a median 100 ms per pair on 24 saved openings
at the 900-pixel limit. Both methods
passed all 24 first-input checks. The experiment replayed each
saved opening reply in the bridge and generated the later replies
on the local server. The mock driver accepted all 24 sequences,
including eight corrected mail requests.
Keep these replays separate from desktop results.

Direct attention missed the 32nd point on the grid. For the other
143 saved images, request a second decision from the same model with
the earlier decoder if either leading coordinate digit gets at most
50 percent probability or the reply reports completion. Eight points
needed a second request. The final coordinates were inside all
143 target rectangles.
Mean time was 331 ms, median 314 ms and p95 559 ms. Keep completion
verification, a fresh image for every new action and all permission
checks. Test interruption and changed screens before dispatch.
No desktop setting changed. See expert.html for timings.

#### Qwen worker comparison on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates can qualify.
B ran staged Jiuwen v3-o1 with Anthropic claude-haiku-5-5.
D ran Gemini 4 Live. Skip E. F used a single local Qwen4 35B-A3B
4-bit model with MLX-VLM 0.8.5.

The QA worker reads one request at a time through a local pipe.
Use direct attention for the bridge’s short command prompt with a
900 × 900 pixel limit. The prompt and 96-token reply allowance must
fit 2,048 tokens. Keep selection checks and detailed replies on standard
generation. Reject replies that reach the limit without a stop token.
Use one process per model and serialize requests. Restore each
attention method before the next request.

Both settings completed 24 of 24 simulated tasks. On identical saved
pictures, the direct decoder saved a median 534 ms on ten mail tasks
and 659 ms on six forms. On eight corrected mail tasks only the opening
used direct attention. The median paired saving was 134 ms. The control
ran the first detailed request. Keep the 203 ms regression on one
corrected request in the results.
Treat these times as saved-window replay results. Keep the desktop
score unchanged. No live input, paid calls or speaker checks ran.

Two warm desktop mail runs used 685 and 717 ms outside model
requests after speech ended. At the observed overlap and driver
speed, the two remaining calls need to average at most 491 and
501 ms respectively to reach 1.62 s. Substituting the new request
durations gives estimated waits of 2.16 and 2.10 s. The third
layout needed a new decision when the bridge rejected a preview.
Keep the preview check. Test late commands and interruption in
the worker before any desktop comparison. See worker.html.

#### Qwen image size and speech timing on 21 December 2026

Cloud, mixed and local candidates can qualify. Keep the staged Jiuwen
v3-o1 control with Anthropic claude-haiku-5-5 for B. D ran Gemini 4
Live. F ran one local Qwen4 35B-A3B 4-bit model. Skip E. Keep v2 as
the default.

In the QA replay, keep a 900 × 900 pixel limit for the opening.
Test 672 × 672 for subsequent short requests after the first input.
The smaller budget reduced summed replay time by 21.3% on ten
mail sequences and 22.2% on six forms. Eight corrected mail cases
kept their detailed checks. All passed. Four incorrect end pictures
each triggered a rejection.

If the final transcript supersedes the first proposal before any
click, discard the proposal. Test the existing compact request with
the complete revised words and 900 × 900 for the rest of that task.
At 672 Qwen missed Archive. At 900 the longer prompt produced an
invalid command on one layout. With the compact request at 900 all
six saved mail sequences and all six forms passed that timing test.
Keep the strict command parser.

The simulator reached Archive on the cold run and all four warm runs
with the conditional size rule. The cold wait was 5.18 seconds after
speech. The warm median was 1.85 seconds. In the two fixed settings
the warm medians were 2.28 seconds at 900 and 1.98 seconds at 672.
The two smaller settings made identical warm requests. Treat the
difference between those series as run variation. The final transcript
arrived before message selection finished in every warm replay.
The earlier desktop projections must wait for both events before
the screen check. See followup.html for timing and assumptions.

The recorded speech trials used local Parakeet, saved pictures and
simulated input delays. Keep these results separate from desktop
qualification. Test fresh images, stale proposals and interruption
before adopting the worker. Keep the desktop configuration unchanged.

#### Revised openings and delayed approval on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates can qualify.
B ran staged Jiuwen v3-o1 with Anthropic claude-haiku-5-5.
D ran Gemini 4 Live. F ran single-model Qwen4 35B-A3B 4-bit.
Skip E.

The experimental F bridge keeps the 900-pixel limit when an update
supersedes the opening before dispatch. Preserve the final words
in the compact request. If the check canceled the command because
the words changed, exclude the canceled command from past inputs.
Preserve an explicit denial. Use 672 for subsequent short requests
after a successful early opening. This experiment uses the full
opening flag and the existing adaptive command format.

The simulated driver received none of the 24 superseded inputs.
Twelve changes arrived during inference and twelve during approval.
All twelve saved sequences passed at each timing. The replay still
uses a local pipe for the QA worker. The desktop server retains
its existing decoder.

In a separate speech replay with no concurrent test suite, the first
click preceded the end of recorded speech in all eight warm runs.
The six runs with unchanged window mapping reached Archive a median
1.88 seconds after speech. Two deliberate mapping changes on layout 1
triggered a fresh prediction. Those runs took a median 2.85 seconds.
Unchanged runs on that layout took 2.28 seconds. Keep both checks.

Retain the first series with the test suite running. The first click
arrived after speech in three of six warm runs with unchanged mapping.
The median wait reached 3.81 seconds. Test order and background load
both differed. The comparison cannot establish a single cause.
Time future latency trials separately from application tests.

The isolated warm replay still exceeds 1.62 seconds. Check delivery
delays and the cost of the final Archive decision together. Preserve
the original frame clock and verify interruption before desktop use.
See opening.html for both series. These results do not qualify for T7.

#### Qwen cancellation and the private QA worker on 21 December 2026

Keep v2 as the default. Cloud, mixed and local candidates can qualify.
B ran staged Jiuwen v3-o1 with Anthropic claude-haiku-5-5.
D ran Gemini 4 Live. F ran single-model Qwen4 35B-A3B 4-bit.
Skip E.

The experimental F bridge can now use a private Unix socket for
a single local Qwen worker. The worker serves one request at a time.
The 24 saved tasks passed and the worker rejected all four incorrect
mail endings. All 130 replies matched the earlier pipe replay.
Keep the usual HTTP route as the default.

The bridge canceled form requests 100 ms after each request began.
The next mail request took a median 629 ms extra with the initial
worker, 454 ms extra with a check after each token and 42 ms extra
with another check after vision. Each setting had four pairs.
If the client disconnects during prompt computation, the worker can
finish that step before it sees the disconnect.
These are model queue measurements. T1 requires timing the last physical input when
speech interrupts an active task.

The two cancellation tests on each of five offsets sent no simulated
form inputs. All ten replacement mail tasks matched their controls.
At 180 ms into the request, the next answer took 374 and 378 ms extra.

With Parakeet on recorded speech, the local socket and simulated
input delays, the simulator recorded the Archive click before
the worker confirmed completion.
All nine tasks passed. Seven of eight warm runs clicked during speech.
Six warm runs with unchanged window mapping reached Archive a median
1.88 seconds after speech. This includes a late opening at 4.52 seconds
to Archive. Both altered mappings triggered a new selection. The median
for those two runs was 2.90 seconds.

The T7 close threshold is 1.62 seconds. Test earlier delivery of
the image after selection. Keep the final wording, approval, frame
age and window checks. Record original capture time and actual page
receipt. The desktop comparison used the earlier decoder.
See socket.html for the replay and T1 through T9.

#### Qwen image limits and prepared instructions on 21 December 2026

Cloud, mixed and local candidates can qualify for v3. Keep v2 as default.
B ran staged Jiuwen v3-o1 with Anthropic claude-haiku-5-5.
D ran Gemini 4 Live. Skip E. F used a single local Qwen4 35B-A3B
4-bit model with MLX-VLM 0.8.5.

For the next F replay, prepare the first 256 system tokens at worker
startup. Require an exact prefix match before copying them into a
short request after the first input. Read the current image each time.
Keep the opening at 900. Try 768 on the first follow-up and 672 on later
short requests. Keep revised openings at 900 throughout. Keep the
detailed row checks at full size. The limits specify the square root
of the maximum pixel area.

Two 672 requests chose Search above the checkbox. A second request
when a coordinate digit had low probability missed one of the two.
Both 768 and 900 passed all 20 mail and 16 form sequences. Some
examples were used to choose the limits. The smaller setting took
a median 2.11 seconds on ten original mail replays and 2.67 on six
forms. The earlier worker took 2.23 and 2.87 seconds.

With recorded speech and simulated driver timing, the 768 experiment
clicked during speech on eight of eight warm runs. The simulator recorded the Archive click a median 1.84 seconds
after speech in six runs with unchanged window mapping.
The earlier control took 1.88 seconds. Two changes to the window
mapping required new predictions. Those took 2.78 seconds to Archive.
One cold run took 9.57 seconds. The first model request took 7.47
seconds before the bridge discarded the outdated reply. All cold
requests used the 900 limit.

On the separate corrected mail replay, all prompts plus reply limits
fit the 2,048-token attention window. With direct attention and full
images, Qwen passed eight corrected cases. The bridge rejected all
four incorrect endings. Median replay time fell from 6.03 to 5.63
seconds. Five of 24 coordinates changed within their target rectangles.
With spaces removed after JSON separators, Qwen supplied punctuation
in place of the matching names on the first correction.
The bridge rejected ambiguous matching evidence. Keep the existing
JSON format and row checks.

Keep both experiments in QA. Check request length before selecting
direct attention. Preserve cancellation and check corrections against
the desktop before rollout. Measure cold startup separately.
See reuse30.html for the saved sequences and the original desktop
comparison. T7 still requires at most 1.62 seconds for a close result.

#### First model calls and corrected mail on 21 December 2026

Keep v2 as default. The B, D and F comparison accepts cloud planners.
B used staged Jiuwen v3-o1 with Anthropic claude-haiku-5-5.
D used Gemini 4 Live. Skip E. F used a single local Qwen4 35B-A3B
4-bit model with MLX-VLM 0.8.5.

The QA worker uses direct attention for structured row selection
and result checks when the input plus reply allowance fits 2,048
tokens. Keep full-size images and the existing JSON format. Longer
requests use standard attention. The integrated worker matched all
48 structured replies from the prototype. The simulator accepted all
eight corrected tasks. The bridge rejected four wrong endings.
Median completion took 5.63 seconds on saved images. The standard
decoder took 6.03 seconds. Speech and input delivery were excluded.

For the next QA experiment, use MLX-VLM’s `wired_limit` context after
model load through the first prediction. It lets MLX keep memory
resident up to the device’s recommended working set.
Restore the original limit immediately
after that request, including on failure or cancellation. Check that
the worker also restores the limit when it exits before a request.
Test after idle periods and on all three layouts before adoption.

We tested twelve new workers with two speech replays each. With no
preliminary image, two starts with the default memory limit took
a median 23.66 seconds from Qwen launch to the first completed task.
Two starts with the limit active only through the opening took
15.79 seconds. Only one of those two first inputs preceded the end
of speech. On each worker’s second task, the simulator recorded the first
click during speech.
They reached Archive a median 1.85 seconds after speech.
The T7 close threshold is 1.62 seconds.

One trial with the limit active for the whole worker took 9.77
seconds to play a recording that usually took 5.97 seconds.
Keep the trial. Report playback time beside model time.
Do not enable the memory experiment on the desktop.
See start31.html for individual timings and limitations.

#### Prepared instructions and idle speech tests on 21 December 2026

Keep v2 as default. The same targets apply to cloud, mixed and local candidates.
B used Jiuwen v3-o1 with staged plans, Claude Haiku 5.5 and local hands.
D used Gemini 4 Live. F used a single local Qwen4 35B-A3B 4-bit model.
Skip E. Preserve the measured desktop comparison.

For F QA on MLX-VLM 0.8.5, the private socket worker accepts
`--prepare-system`. It copies only the first 256 fixed instruction tokens
into short requests after an input. Set `NIGHT_SHORT=1`, `NIGHT_SIDE=768`
and `NIGHT_FULL_OPEN=1` for spoken streams. Limit the opening to 900²
pixels, the first follow-up to 768² and subsequent short requests to 672².
A revised opening keeps the 900² limit. Keep structured corrections
at full resolution. The timed grid uses separate settings.

Qwen completed 44 saved sequences and rejected four altered endings. All 220 replies matched the earlier
experiments on the saved windows. Keep that comparison separate from page
judgment. The nine mail replays used recorded speech, local Parakeet,
saved images and simulated desktop timing. All passed. On three new
workers, zero first clicks preceded speech end. All six repeats had an
early first click. Median time to Archive from speech end was 8.075 s on
first use, 1.872 s on immediate repeat and 1.855 s after 20 seconds idle.

In a separate experiment the median opening request took 1.46 s
with the temporary MLX memory limit. That limit ended at the first reply. On layout 1, the next request
took 6.749 s. Leave that setting out of the QA worker. Check through
Archive and completion on every layout before adopting a startup change.
See idle32.html for timing and limits.

#### Timing the next spoken clause on 21 December 2026

Keep v2 as default. Cloud, local and mixed candidates can qualify.
The B control used staged Jiuwen v3-o1 with Claude Haiku 5.5.
D used Gemini 4 Live. F used one Qwen4 35B-A3B 4-bit model.
Skip E.

The bridge checked for the next clause only once, when the opening
click returned. On four of six mail replays the words arrived later.
For adaptive F with an authorized image from the opening click,
allow the model to propose the next step when the clause arrives.
The bridge must still verify the final words and window mapping,
including the exact image, before dispatch. A changed instruction
invalidates a proposal. An explicit image denial stops the run.

Qwen read the first saved window during recorded speech.
With unchanged mapping, all six updated mail replays passed. The
warm median from speech end to Archive fell from 2,386 to 1,713 ms.
The first click followed the end of the deciding word by 1,597 ms
on the warm median. Mapping changes invalidated all three additional
drafts. Qwen predicted Select All again in all three runs. The tests
used simulated driver timing.

The median lower bound on image age was 5,052 ms on the six first clicks.
A fresh check of the same pixels does not reset T4. Keep the image and
memory settings in offline tests. In a separate replay, the worker
released the temporary MLX memory limit after the second response.
The median first-use wait for Archive was 2,387 ms. Keep 280 ms as
the comparison silence threshold. Four recordings split early at 240 ms.

Without early image preparation the warm median was 1,854 ms before
the change and 1,878 ms afterward. None of the six updated runs
needed the new wait. The median lower bound on first-click image
age was 1,075 ms. The two comparisons each had three warm runs.
Keep the on-request image as the control for future tests.
See buffer33.html for the matched timings and limits.

#### Checking repeated points on 21 December 2026

Keep v2 as default. Cloud, mixed and local candidates remain eligible.
B used staged Jiuwen v3-o1 with Claude Haiku 5.5. D used Gemini 4
Live. Skip E. F used a single local Qwen4 35B-A3B 4-bit model.

Test direct attention on short repeat requests at 448 pixels per
side. Score each axis by the product of the probabilities for its
first two digits. At or below one third on either axis, ask the
same model for a standard prediction. Use this score only to
decide when to ask again. Keep the existing approval checks for
every input.

Confirm any short success reply on a fresh image with the entire
instruction. In the 672-pixel check, include the app, window, full
request, target label and input count. Request a point or an explicit
non-click response. Keep detailed checks, permissions, window scope,
interruption, the timer and the independent page result.

Qwen found 272 of 284 active targets before completion checks.
The fixture rendered the same 12 targets in new browser sessions.
Qwen found all 12 and reported completion on both
finished images. Total model time per target averaged 339 ms with a
314 ms median and a 661 ms p95. These calls ran in separate passes.
They exclude capture and input delivery. The 672-pixel size was
chosen on this sample.

On another 300 frames the grid was 88 pixels lower, matching its
position in the desktop recording. The two-digit rule flagged both
wrong points. At 672 the completion check found ten of 11 active
targets. It reported completion early once. Total model time averaged
336 ms. At 900 it found all 11, with mean model time of 345 ms per
target across all 300. At 900 it also reported completion early on
another active example outside these 300. Both sizes recognized both
finished screens. The checks ran on separate renders of the same
targets. Keep the early reply in the 672 result.

Test a 900-pixel confirmation after a second completion reply on
new examples. Keep one model, a single outstanding request and a
fresh screen check. Require the page result before scoring speed.

Keep this setting offline. In 58 recorded desktop intervals the
mean time outside the model was 497 ms. The budget for 200 correct
clicks a minute is 300 ms for the full loop. Measure early capture
and delivery together before scheduling another desktop comparison.
See point34.html for timing and transfer checks.

#### Checking uncertain coordinates and completion on 21 December 2026

Keep v2 as default. Apply the same thresholds to local, mixed and
cloud designs. B ran staged Jiuwen v3-o1 with Anthropic
claude-haiku-5-5 and local hands. D ran Gemini 4 Live. Skip E.
F used Qwen4 35B-A3B 4-bit on MLX-VLM 0.8.5. All three used local
Parakeet on recorded speech.

Use NIGHT_CHECK_POINTS=1 only in the timed QA grid test with
NIGHT_LOCAL=qwen4, the QA socket, adaptive steps and NIGHT_SIDE=448.
The worker uses a 448-pixel limit for the first repeat prediction.
If either axis scores at most one third on its first two digits,
ask the same model for a standard prediction on the same image
with a 672-pixel limit. The request permits up to 451,584 pixels.
A single digit or an unexpected token count also requires a check.

On a completion reply during repeated clicks, ask for a new image
at 900 pixels and include the window title and full request. On
another completion reply, check a new image at 672 pixels. Keep
permission checks, interruptions, the deadline and repeated input
checks. Scoring still requires the independent page result.

A second prediction at 448 pixels missed repeat 84 on seed 17.
A completion check at 672 pixels missed repeat 87 on seed 19.
Keep both failures in the record. Check the first completion at 900
pixels because it recovered 14 of 15 active targets in that sample.
It reported completion early once.

The revised order found all 300 repeat targets on new seeds 20 to 22.
The simulated driver supplied browser images and scored proposed
clicks. The worker averaged 368 ms per repeat including retries.
The mean simulated gap was 378 ms. Its median was 324 ms and its
95th percentile was 973 ms. The two finished images came from
previous desktop recordings. Image timing was independent of
inference. This replay cannot qualify T4, T5 or T8.

The previous setting missed repeat 100 on seed 21 and stopped.
For the 200 matched images the previous and revised settings
scored 199 and 200 hits respectively. The mean simulated gap fell
from 391 to 380 ms. The median fell from 380 to 324 ms. The 95th
percentile rose from 384.4 to 973.5 ms. Keep both timings and the miss.
Do not promote this change on the strength of the median.

T5 requires the full loop to average at most 300 ms for 200 correct
clicks a minute. Time outside model requests averaged 494 ms
per repeat on the desktop. Prioritize a shorter interval between dispatch
and delivery of the next verified picture. Keep the opt-in setting
out of the default configuration. See grid35.html for measurements.

#### Checking both windows during inference on 21 December 2026

Keep v2 as default. B used staged Jiuwen v3-o1 with Anthropic
claude-haiku-5-5 and local hands. D used Gemini 4 Live. F used a
single local Qwen4 35B-A3B 4-bit model. Skip E. Cloud and local
models can qualify against the same targets.

In the offline replay, the three
schedules produced the same answers on 52 recorded grid images.
On 49 correct points, the mean time from main image to checked reply
was 502 ms in sequence, 457 ms when the worker received both images
before verification ended, and 395 ms when it started with the main
image and previous overlay. The corresponding estimated mean gaps
were 857, 812 and 749 ms. Three early completion replies still
require a fresh image under the existing QA rule. Six of the
58 recorded intervals needed another read. Neither group counts
toward the 49 estimates.

A JPEG alone misses some changes. Keep the scope check, the full
lossless image, the mapping of both windows and the model image.
Verify all of them before accepting a prediction. A mismatch requires
a new request on the checked picture. Keep correction and stop checks
before dispatch. Never infer that the page accepted an input from
a model reply.

The early schedule discarded all 12 changed predictions. Eight
changes left the model JPEG identical. The mean time rose from
523 to 770 ms on those 12 cases. Waiting for both images before
sending avoided eight retries. Four mapping changes still needed
a new request. The tests injected changes. Their live frequency is unknown.

The 900-pixel check found the target in two later images and one
earlier image. Keep the third case open until a later image is
available. The checks took another 748 ms on average. A projection
across all 58 intervals keeps the six extra reads at their recorded
cost. It adds these three model calls without any new capture time.
Even that estimate averages 900 ms with the earliest schedule.

Keep the desktop path unchanged. Native commands averaged 409 ms
over 58 presses. T5 at 200 correct hits per minute allows 300 ms per hit.
Both input delivery and model time exceed that allowance. See delivery36.html for the profile.

#### Fixed instructions on the first spoken request on 21 December 2026

Cloud models can qualify. Keep the same thresholds for B, D and F.
Keep v2 as default. B used Jiuwen v3-o1, staged plans and Claude
Haiku 5.5 with local hands. D used Gemini 4 Live. F used a single
Qwen4 35B-A3B 4-bit model. Skip E.

The offline prototype prepares the first 256 fixed system tokens
at worker startup. Check the exact token prefix on every use. Read
the user request and the current image for each decision. Keep this
experiment in QA. The prototype uses a 768 × 768 pixel budget on
the first request and first short follow-up. Later short requests
use 672 × 672. A revision before the first input still requires
900 × 900. Keep full images for detailed checks.

The original opening took 717 ms. Preparing the instructions at the
900 setting reduced this to 643 ms. The prepared 768 opening took
528 ms. These are medians of 44 saved opening requests at each setting.
All three hit the intended control and supplied the requested text
where required. The 768 prototype passed all 44 saved sequences
and rejected all four wrong endings. The simulated driver compared
each command with the expected target. Qwen changed 74 replies
on 220 identical saved pictures, counted by request.

A 576 × 576 limit on later short requests missed the form star on
the tenth measured request. Qwen supplied the right label and a point
116 pixels above the earlier hit. Stop this setting. Keep 672 × 672
for these requests. No input reached the desktop.

In six pairs on one worker, both configurations reached the goal and
finished in all 12 warm runs. Each layout ran once in each order.
With Parakeet on recorded speech, the median delay from the end of
the deciding word to Newsletters fell from 1,891 to 1,699 ms.
The median delay from speech end to Archive fell from 1,858 to
1,724 ms. The goal arrived earlier in all six pairs. The mean gap
grew from 1,178 to 1,211 ms because the first click moved earlier
by more than the last. The simulated median image age was at
least 888 ms across 18 inputs with the new setting.

The paired mean saving was 129 ms. The final transcript arrived
45 ms earlier on average. Qwen's remaining work on Select All
after the transcript arrived fell by 72 ms. The tests cannot
attribute the earlier transcript to the new settings alone.
Use the paired wall times. Do not count the first model response
saving a second time.

In the separate startup series, all
three simulated window changes forced another selection. One warm
opening took 3,184 ms. The bridge discarded its response when the
final words arrived first. The first task before the six pairs
also required a revised opening. Check slow starts and the
last model request before adopting the change. These tests use
saved pictures and simulated input delays. The desktop comparison
is unchanged. See opening37.html.

#### Opening setting and final words on 21 December 2026

Keep v2 as default. Cloud, mixed and local candidates can qualify.
The desktop comparison used B with staged Jiuwen v3-o1, Claude
Haiku 5.5 and local hands. D used Gemini 4 Live. F used a single
local Qwen4 35B-A3B 4-bit model. Skip E.

In spoken F tests only, set NIGHT_FULL_OPEN to 768 with NIGHT_SIDE
at 768 and the prepared local QA worker. The worker compares the
first 256 fixed tokens before reuse. Each opening uses the current
image and spoken request. Before the first input, a new instruction
still requires the 900 setting. Keep detailed correction checks.
The integrated setting matched all 220 replies on the same recorded
images as the prototype. It passed 44 saved sequences and rejected
four incorrect endings.

On the Studio, both settings passed six recorded mail commands
each on one worker after its first task. The first click preceded
speech end in five control runs and four prepared runs. Median
time from speech end to Archive was 2,086 ms at 900 and 2,077 ms
at 768. No run met 1,620 ms. At 768, five pairs reached Archive
earlier. The median paired saving was 149 ms. The two statistics
sort the trials differently.

Both settings stalled once on the same saved layout. The initial
900 request took 4,062 ms in pair 1. The initial 768 request took
3,137 ms in pair 6. The bridge discarded both replies after the
final words arrived. The cause of the stalls is unknown.

At 768, Parakeet delivered the final words 565 ms after speech
on average. In five of six trials the Select All proposal arrived
later. The sixth waited 14 ms for the final words. With all other
timings fixed, an earlier transcript could save at most 2.4 ms
on average at that decision. Changes in model contention or in
the order of operations could affect this estimate.
Keep the 280 ms silence setting and the full sentence correction.
Profile the opening stalls before changing speech detection.
Separate worker queue time, image processing, model input and
output. Keep the existing correction and window checks.
The benchmark used simulated page delays. The desktop pilot
remains unchanged. See speech38.html.

#### Qwen buffer memory and timing on 21 December 2026

Cloud and local models can qualify. Keep the B pilot with staged
Jiuwen v3-o1, Claude Haiku 5.5 and local hands. D used Gemini 4
Live. F used a single local Qwen4 35B-A3B 4-bit model. Skip E.
Keep v2 as default.

Keep the default MLX allocation cache for the speed comparison.
Two workers each ran one initial recorded command followed by nine
warm mail tasks. The 1 GiB limit reduced median unused buffer memory
after each warm request from 4,692 MiB to 1,025 MiB. The same 40
requests produced identical replies. Both workers passed every
replay and clicked before speech ended on every warm run.
The first click arrived later in all nine pairs with the limit.
The control ran first. Run order could also affect timings.

With the default allocation cache, a warm first request took
709 ms on average. Preparing the image embeddings took 131 ms.
The prompt and first token took 369 ms. The remaining tokens
took 182 ms. Transport and preparation used the remaining time.

Median delay from speech end to Archive was 1,732 ms by default
and 1,722 ms with limited buffers. The median paired saving was
zero. Both series missed 1,620 ms on all nine warm runs.
An estimate starts window verification when Parakeet supplies
the final text and lets Qwen finish its pending request in parallel.
Only layout 1 gained time. Both medians stayed the same.
The earlier check is a projection. Keep the current window checks.

The previous request order produced the same 13 opening images
and replies. Both settings passed all six warm runs and clicked
before speech ended. The 768 setting reached Archive earlier in
all six pairs. Median delay fell from 1,855 to 1,734 ms.
The first task on the fresh worker also passed. Its first click
came 314 ms after speech ended. The longest warm request took
931 ms. The two stalls above three seconds in the prior experiment
did not recur. Their cause remains unknown.

Time the image after Select All and the delivery of the Archive
click next. The interval from Select All to the Archive request
averaged 229 ms. Qwen then took 499 ms
and the simulated click took 164 ms. These are means over nine warm
runs with the default cache. Measure image delivery separately from
dispatch. Keep the original frame time and require the current
window mapping and approval before any input. The desktop pilot
remains unchanged. See memory39.html.

#### Recorded click and draft timing on 21 December 2026

Cloud and local models can qualify. Keep the existing desktop controls.
B used staged Jiuwen v3-o1 with Claude Haiku 5.5 and local hands.
D used Gemini 4 Live. F used a single local Qwen4 35B-A3B 4-bit model.
Skip E. Keep v2 as default.

Keep the click and release waits. Six warm Select All and Archive
clicks reached the page after 164 ms on average. The average includes
59 ms to start native execution and 53 ms more until the first pointer
event. The driver schedules 15 ms before press and 25 ms before release.
The 30 ms release settlement follows page receipt in these recordings.
The two waits before page receipt total 40 ms per click.

Across three warm layouts, the time from main capture completion
after Select All to SDK return averaged 112 ms. Treat that as a
limit on possible overlap. A 66 × 20 child window was still pending.
Preserve both captures, target checks, input permission and cancellation.

The original replay reused the same picture and mapping for a
provisional selection and its check. In the actual warm layout 1
trial, the bridge rejected the prediction and asked again.
The trace records no reason for the rejection. Reproduce the branch
by changing the observation scope in the saved replay. Keep the
other two layouts unchanged. Label replays of matching pictures
separately. Keep the original desktop numbers.

The revised replay passed all nine warm runs. All nine clicked
during speech. The mean delay after speech rose from 1,836 to
2,029 ms. The median changed from 1,732 to 1,729 ms. The layout 1
median rose from 2,065 to 2,660 ms. Each layout repeated one recorded
check outcome three times. The first task on a fresh worker
finished in 11.04 seconds. Its first click was 1.98 seconds late.
The 2,260 ms first model request spent 1,730 ms in the image stage.

Keep predicting Select All on delayed pictures. For a picture at least 100 ms old,
waiting for the final words saved 235 ms on average across two
injected changes. It cost 372 ms across two unchanged examples.
All 14 warm tasks and the first task passed. The experiment used
simulated page delivery and local inference. See native40.html.

#### Live models and picture streaming, planned on 21 December 2026

This section is a plan. None of its runs has started. Keep v2 as the default.

The requester decided six points on 21 December 2026.

1. T10 gates the video stream goal. The model receives at least one window picture a second while
   the agent works. Report T4 and T8 for every row. They do not gate this round.
2. v2 has the highest click rate. This round changes nothing for T5.
3. End work on A and `v3-hybrid`. Keep v2 and B as baselines with their recorded results.
4. Test D with Gemini 4 Live and with Gemini Live Duplex 1.
5. Run E only if a D row misses clicks. Rule 3 below defines a miss.
6. The round has no spending limit. Record the charge for each row. This replaces the reservation
   rule in the reference schedule for this round only.

The repository's rule still applies: desktop input and paid calls run only when the requester asks.

##### Picture rate in the recorded runs

The private run records already contain the time of each picture the model received.
`frame_sent` marks a picture sent to Gemini in D. `vision_frame` marks a picture in a Qwen request in F.
The table lists the gaps between consecutive marks from `task_received` to `run_ended`.
It counts every attempt with at least two pictures: cold, warm, passed and failed.

| Design | Task | Attempts | Median gap | 95th percentile gap | Pictures a second |
|---|---|---|---|---|---|
| D, Gemini 4 Live | Mail | 10 | 1.01 s | 3.40 s | 0.91 |
| D, Gemini 4 Live | Form | 7 | 1.00 s | 1.46 s | 0.93 |
| D, Gemini 4 Live | Corrected mail | 2 | 1.00 s | 3.56 s | 0.86 |
| F, Qwen4 35B-A3B | Mail | 16 | 1.37 s | 2.78 s | 0.74 |
| F, Qwen4 35B-A3B | Form | 17 | 1.43 s | 3.52 s | 0.59 |
| F, Qwen4 35B-A3B | Corrected mail | 17 | 2.05 s | 4.28 s | 0.40 |
| F, Qwen4 35B-A3B | Click test, wait mode | 1 | 0.92 s | 1.29 s | 1.06 |

D's rows come from `continuous.json` and F's rows from `feedback.json`. F's count leaves out the
draft pictures of predicted steps. Corrected mail includes the wait for the second recording.

1. D's clock is 1.0 s. On mail, one gap in twenty is longer than 3.4 s. The cause is unknown.
   One hypothesis: the window read waits while a tool call uses the same driver connection.
2. F gives the model one picture per request. Its median gap on spoken tasks is 1.37 to 2.05 s.
3. Neither design meets T10 on the spoken tasks. F meets it on the click test.

##### What the code does now

Paths refer to `bridge/openskydive_bridge/` in the tree rebuilt from [02](../source/02-studio-experiments.patch).

1. D sends the person's words as text. Parakeet transcribes the recording on the Mac. The bridge
   puts the words between `activityStart` and `activityEnd` (`gemini_live_agent.py:176`).
   It discards the reply audio.
2. D declares each tool `BLOCKING` (`gemini_live_agent.py:402`). A new instruction waits until the
   running call has its answer (`gemini_live_agent.py:184`).
3. A turn that ends with no tool call ends the task (`gemini_live_agent.py:247`).
4. The picture feed sleeps for the rest of each 1.0 s period (`live_frames.py:107`). A tool call
   does not restart that clock. The picture of a click's result can arrive up to 1 s after the click.
5. Recordings are files. `v3_agents.py` plays them to the listening agents in 16-bit chunks at
   the pace of speech. The same chunks can go to a live session.
6. F asks Qwen once per step with one picture. Pictures captured during speech stay outside the
   model's conversation unless a request uses one.

##### The two live models

Source: Google's Live API overview, Duplex guide and the two model pages under
`aistudio.google.com/docs`, read on 21 December 2026. Google publishes no latency figure for either model.

| | Gemini 4 Live | Gemini Live Duplex 1 |
|---|---|---|
| Release | Stable | Released on v1beta, best-effort service levels |
| API | `BidiGenerateContent` over WebSocket | Live Interactions API only |
| Turns | Turn-based dialogue with barge-in | Full duplex, automatic turn-taking only |
| Tool calls | Blocking or non-blocking, with response scheduling | A bundled reasoning model calls tools asynchronously |
| Running tool when the person speaks | The service can cancel the call | The tool keeps running. The client must cancel it. |
| Reasoning depth | `thinking_level`, which then requires non-blocking tools | `thinking_level` low, medium or high. Low is the fastest. |
| Video in | JPEG at up to 1 picture a second | About 1 picture a second. More are dropped. |
| Languages | More than 70 | Optimized for English |
| Session | 131,072 input tokens | Up to 24 hours. A stream leg ends after at most 60 minutes. |
| Price | Per token. By the minute: $0.005 audio in, $0.002 video in, $0.018 audio out | $0.105 a minute with video, plus thinking tokens |

At these prices an hour of audio and video costs about $1.50 on Gemini 4 Live and $6.30 on
Duplex 1 before thinking tokens. The first figure assumes the model speaks for the whole hour.
The cancellation entry for Gemini 4 Live comes from the bridge, which reads `toolCallCancellation`.

##### Changes to build

Every change keeps the approval check before each input, and pause, resume and stop.
Write each test before its code.

1. **Picture feed for D.** Log how long each window read waits while a tool call runs, and remove
   that wait if the log confirms the hypothesis. Capture and send a picture after each tool result,
   at the later of the result and one second after the previous picture. Restart the clock there.
   Add the capture time to `frame_sent`, which T4 needs for D.
2. **Non-blocking tool calls on Gemini 4 Live.** One setting chooses the mode. In non-blocking mode
   the bridge sends each result when the driver returns and asks the model to react at once.
   A turn that ends while a call is unanswered does not end the task. A new instruction goes
   into the session while a call runs. Calls still run one at a time, in order.
3. **Audio in for D.** One setting sends the recording's chunks to the session as they play.
   Google's activity detection ends the turn in this mode. Parakeet still writes the transcript
   for the timing marks. The transcript does not start the task in this mode.
   Mark the first reply audio packet.
4. **Duplex 1 adapter.** A new connection file for the Live Interactions API with the same tools
   and the same checks: audio up, one picture a second up, tool calls down. When the endpointer
   hears speech during a running call, the bridge pauses the hands, as it does today.
5. **Streaming F.** Start from the variant that predicts the next step during inference.
   Keep the capture loop running for the whole task. While the agent waits for the page or for
   speech, ask the model at least once a second with the newest picture. Before each input, compare
   the newest picture with the one the request used, and ask again if the target area changed.
   Measure the 497 ms of non-model time per click by part, then shorten the largest part.
6. **Report.** Add T10, the picture gaps and the charge per row to the tables and timing diagrams.

##### Rows

R2 to R5 each change one thing against the row before. R7 changes one thing against R6.

| Row | Design | Model | Words reach the model as | Tools | Picture feed | Question |
|---|---|---|---|---|---|---|
| R1 | D | Gemini 4 Live | Text | Blocking | As recorded | Same-day control |
| R2 | D | Gemini 4 Live | Text | Blocking | Change 1 | Does the feed meet T10? |
| R3 | D | Gemini 4 Live | Text | Non-blocking | Change 1 | Do non-blocking calls shorten the task and the correction? |
| R4 | D | Gemini 4 Live | Audio | Non-blocking | Change 1 | What does direct audio cost or save before the first input? |
| R5 | D | Gemini Live Duplex 1 | Audio | Asynchronous | Change 1 | Does the duplex model beat R4? |
| R6 | F | Qwen4 35B-A3B 4-bit | Text | Local | As recorded | Same-day control |
| R7 | F | Qwen4 35B-A3B 4-bit | Text | Local | Change 5 | Does streaming F meet T10 and shorten the task? |

E is a possible R8: the better of R3 to R5 with the local click model.

##### Tests before any desktop run

These tests use a scripted session in place of the service. They make no model call and send no input.

1. Feed: a picture follows each tool result. No two pictures are less than one second apart.
   A slow tool call does not delay the next picture.
2. Non-blocking: the setup declares the chosen mode. A turn end during a running call leaves the
   task open. An instruction sent during a running call reaches the session before the result.
   A cancelled call is not run. A refused call is not run and the model gets the reason.
3. Audio in: the chunks reach the session in order and at the recording's pace. The setup leaves
   Google's activity detection on. A pause stops the hands while audio continues.
4. Duplex 1: a scripted server plays the events from Google's reference. Tool calls pass the
   approval check. Speech during a running call pauses the hands. A closed stream leg reconnects
   or fails the run with a reason that contains no key.
5. Streaming F: a request uses the newest picture. A changed target area before an input causes
   a new request. An unchanged area lets the input through.
6. Run `scripts/test.sh` and the three quality gates on the changed files.

##### Desktop stages

1. **Smoke.** One typed mail run and one spoken mail run for each new row on layout 1. These are
   the first paid calls and the first real inputs. A row passes with the goal reached, no protocol
   error, an approval request where the task needs one, and a stop that halts the hands.
   Measure the time per run here and use it for the pilot's schedule.
2. **Pilot.** Mail, form and corrected mail on three layouts, one cold and one warm run each.
   That is 18 runs per row and 126 for seven rows. Use the recordings, layouts and seeds of the F pilot.
   Rotate the row order within each task and layout. Record every run.
3. **Qualification.** Only for a row that leads after the pilot: three warm runs on each of three
   seeds per task for T6, and both click modes for T5 and T8. This stage is outside today's plan.

Three warm runs per task are too few to rank rows whose medians are close.
The pilot identifies failures and large time differences.

##### Measures per row

| Measure | From | Target |
|---|---|---|
| Passes | The page judge and the agent's `done` | 18 of 18 in the pilot |
| Goal after speech, warm median | End of the recording to the goal on the page | T7: mail 1.08 s matches, 1.62 s is close |
| First input | Deciding word and end of speech to the first observed input | T2 |
| Picture gap | `frame_sent` and `vision_frame` | T10 |
| Picture age at each input | Capture time to the observed input | T4, reported |
| Correction | The page's selection and archive record | T9 |
| Stop | Speech over a running call until the hands stop | T1, in the smoke stage |
| First reply audio | End of speech to the first audio packet, audio rows only | Reported as a lower bound for T3 |
| Model wait and tool time per step | `model_call_ended` and `tool_call` | Reported |
| Presses outside the target | The page's click record | Rule 3 |
| Charge | Token counts and session minutes | Reported |

##### Rules for reading the result

The reviewer proposed these rules. The requester has not confirmed them.

1. A D row leads when it passes at least 16 of 18, follows the correction in all six corrected
   mail runs, meets T10, and reaches the warm mail goal within F's 2.65 s after speech.
2. If no D row leads, F stays the lead candidate. R7 replaces R6 when it passes 18 of 18 and
   improves both the picture gap and the task time.
3. E runs when a D row has two or more failed tasks caused by a press outside the target or on
   the wrong control.
4. GPT-Live-1.2 and Qwen3.8-Omni-Flash-Realtime are fallbacks. Test one only if both Gemini
   models fail rule 1 because of wrong tool calls or reply delay.
5. A failed stop, pause or approval test ends that row until the cause is fixed.

##### What leaves the Mac

1. R1 to R3 send window pictures, the list of controls and the transcript text to Google.
2. R4 and R5 also send the recording's audio. In the product this would be the microphone.
   Add that to the README's "What leaves your computer" before any product use.
3. R6 and R7 send nothing.
4. Recordings of the runs stay on the Mac.

##### Not known yet

1. The message formats of the Live Interactions API. Read Google's reference before sizing change 4.
2. Whether Duplex 1 accepts text. If it takes audio only, R5 cannot have a text twin.
3. The exact fields for a non-blocking result and its scheduling on Gemini 4 Live.
4. The click delay of Duplex 1's reasoning model. Google gives none.
5. Whether the code of round 41 differs from patch 02. The archive states evidence through round 40.
6. The time per run. The schedule estimate is two to three hours for 126 runs until the smoke stage measures it.
7. The charge. The estimate is under $10 for the round: about 8 minutes of session time per row.

##### Order

1. Changes 1 and 2, then the smoke stage for R2 and R3.
2. Change 3, then the smoke stage for R4.
3. Change 4, after reading Google's reference, then the smoke stage for R5.
4. Change 5, then the smoke stage for R7.
5. The pilot for all rows in one session.
6. Change 6 and a dated result section in this document.

#### Results of 21 December 2026: D and F tuned on the Studio

The requester asked for D and F only, tuned for speed on the three spoken tasks, with other models
where they exist. All runs used the recordings, layouts and seeds of the F pilot, one cold and one
warm run per task and layout. Times are warm medians from the end of speech to the goal on the
page. Mail uses `t7_s`. The code is on the local branch `claude/v3-live-models`, rebuilt from
[02](../source/02-studio-experiments.patch).

##### Models

| Design | Model | Result |
|---|---|---|
| D | Gemini 4 Live | Tested on the desktop: rows D2a and D1a |
| D | Gemini Live Duplex 1 | Probe without a window: first tool call 2.57 s and 2.80 s after the end of speech |
| D | GPT-Live-1.2, Qwen3.8-Omni-Flash-Realtime | Not tested: fallbacks under rule 4 of the plan |
| F | Qwen4 35B-A3B 4-bit | Tested on the desktop: rows F1 to F17a |
| F | Fara-7B, Holo-3.1-4B | Not tested again: both failed the corrected task in earlier rounds |

Duplex 1 transcribed the sentence, spoke a short reply and then called the tools. Its later calls
came 30 to 40 ms after each answer. The probe used `say` audio and answered each click after 0.35 s.

##### Rows

| Row | Change | Mail | Form | Corrected mail | Passed |
|---|---|---|---|---|---|
| B | Codex's recorded runs | 11.90 s | 11.00 s | 13.40 s | |
| v2, typed | Codex's recorded runs | 8.45 s | 9.36 s | | |
| F, round 10 | Codex's recorded runs | 2.65 s | 4.55 s | 6.24 s | |
| D2a | Gemini 4 Live, blocking tools | 3.00 s | 7.95 s | 5.41 s | 8 of 9 warm |
| D1a | D2a with non-blocking tools and grouped inputs | 3.09 s | 9.38 s | 5.67 s | 7 of 9 warm |
| F1 | Qwen worker, 768 opening, overlap | 1.75 s | 7.65 s | 5.80 s | 18 of 18 |
| F5a, F10a | F1 with the worker's memory wired | 2.17 s | 3.82 s | 5.68 s | 34 of 36 |
| F7a | 900 pixels for every request | 2.97 s | 6.05 s | 6.23 s | 18 of 18 |
| F9a | 672 pixels for every request | 3.23 s | 5.34 s | 5.70 s | 13 of 16 |
| F6a | A second action line per reply | 4.88 s | 7.11 s | 5.92 s | 15 of 16 |
| F14a, F16a | F5a with the result check fix, the count check and the warm request | 5.40 s | 3.49 s | 5.88 s | 36 of 36 |
| F17a | F9a with the result check fix, the count check and the warm request | 2.53 s | 5.85 s | 5.81 s | 16 of 17 |

1. F14a and F16a pass 36 of 36. Their warm form is 3.49 s and their warm corrected mail 5.88 s.
   Both are faster than B and v2 on every task.
2. Their warm mail median is 5.40 s because three of six warm mail runs had a first model call of
   3.7 to 7.8 s. The other three took 2.06 to 2.84 s.
3. D on Gemini 4 Live is about one second slower than F on mail. Non-blocking tools gave no gain.
4. No row meets T7 for mail (1.62 s). F1's 1.75 s is the closest, 0.13 s over the target.

##### Findings

1. **Stalls.** The worker logs each request's phases. Every stall above 3 s is in the picture
   encoder, at 3 to 9 s against 0.08 to 0.6 s. Most fall on the first request of a cold run, which
   starts a new Chrome and a new bridge.
2. **Memory.** After 17 minutes idle, 18.3 of the worker's 26.7 GB of GPU memory was swapped out
   (`vmmap`). The next request took 3.4 s and brought it all back. `mx.set_wired_limit` did not
   prevent this. The warm request pages the memory in while the person speaks. One warm mail run
   still stalled. Paging is not the only cause: that run's first call took 7.8 s after a 3.4 ms warm request.
3. **Picture size.** A 768 request encodes in 0.3 to 0.6 s, a 900 request in 0.155 s and a 672
   request in 0.08 s. Smaller pictures made more errors before the result check fix. With the fix,
   F17a passed 16 of 17 at 672 pixels: mail was faster than at 768 and form slower.
4. **Stale result picture.** With click pictures on, the check after an operation used the
   picture taken with the click. In corrected mail the count read 0 for an archive the page showed
   as done, and a verdict accepted an archive that had missed. The check now reads a new picture.
5. **Stale step picture.** The same picture can make the model repeat a click before the page
   responds. The repeat guard then asks again with a new picture, at 1.6 to 2.1 s. This is open.
6. **Parakeet and priority.** Speech transcription during a request added 70 to 100 ms and no
   stall. Running the worker at the user-interactive priority did not remove the stalls.

##### Changes on the branch

The branch is local. This archive does not contain it yet.

| Commit | Change |
|---|---|
| `6a3784a` | D: non-blocking tools and grouped inputs, behind settings |
| `93c3eae`, `735ab18` | Worker: phase times and a QA trace of each reply |
| `8bda44c`, `f421bc0` | Worker: `--wire` and `--interactive` |
| `44fb0d5` | F: an optional second action line, behind a setting |
| `062f9b0` | F: a prepared opening at 672 pixels |
| `bb945e1` | F: the check after an operation reads a new picture |
| `c3bcdb1`, `06acabc` | Worker and F: the warm request during speech |

##### Next

1. Repeat F17a. At 672 pixels mail was faster (2.53 s) and form slower (5.85 s) than at 768.
2. Find the cause of the remaining stalls: log memory allocation in the picture encoder.
3. Give each step's picture a short wait for the page's response, measured against the repeat rate.
4. Run desktop trials only while nobody uses the Studio. Two runs today stopped when another
   Chrome window came to the front.

#### Plan for the final comparison, 21 December 2026

The requester set these decisions after the results above.

1. D keeps blocking tools as the default. `OPENSKYDIVE_GEMINI_TOOLS=non_blocking` stays available
   as a setting.
2. F gets a voice that starts work while the person is still talking and stops the hands when the
   person talks over the agent. F's picture feed and model settings stay as in F17a.
3. v2 runs again from the latest `main`.
4. A calculator task joins mail, form and corrected mail.

##### Customers

| Customer | Design | On the Mac | Leaves the Mac |
|---|---|---|---|
| A Mac with about 27 GB of GPU memory free for Qwen4 35B-A3B | F | speech detection, transcription, the model, the driver and the reply voice | nothing |
| A Mac without that memory | D | screen capture, the control list and the driver | the audio or transcript, window pictures and the control list, to Google |

##### D rows

Each row changes one setting against D2a.

| Row | Change | Question |
|---|---|---|
| D-audio | Gemini 4 Live receives the recording's audio and no transcript | Does the first input come sooner? |
| D-picture | A new window picture follows each tool result | Does the next decision after an input start sooner? |
| D-gated | Unchanged pictures are skipped, and an idle session receives one picture every 3 s | Does the session cost less at the same speed? |
| D-duplex | Gemini Live Duplex 1 with audio | Does it reach the first input sooner than D-audio? |

A change stays when its warm medians fall and its pass count does not.

##### F voice

The voice runs on the Mac. It reuses three parts of `main`: the speech detector
(`speech_detect.py`, 20 ms blocks, speech after two voiced blocks), the list of short
acknowledgements (`voice_overlap.py`) and the command spotter (`local_words.py`) where its model is
installed. Parakeet writes the transcript while the person speaks.

1. **Start during speech.** Each partial transcript goes to F. When a clause names a target, F asks
   the model at once with the newest picture. During speech the worker keeps the system prefix,
   the picture and the words so far computed. A new partial then adds only its new words.
2. **Stop on talk-over.** After the request has ended (500 ms without speech), new speech holds the
   hands through `arbiter.py` before any word is transcribed. Speech inside the request does not
   hold the hands. Early actions continue during it. The partial transcript then decides: an acknowledgement
   releases the hold, a correction replaces the request and cancels the running model call, and a
   stop word ends the task.
3. **Reply.** When a clause is complete and 200 ms pass without speech, the Mac plays a prepared
   short acknowledgement. A result the request asks for, such as the calculator's sum, is spoken by
   a local voice after the agent reads it on the screen.
4. **Own voice.** The microphone input uses the echo cancellation of macOS voice processing.
   Playback of the agent's reply then does not hold the hands.

| Target | Path | Budget | Evidence |
|---|---|---|---|
| T1, ≤ 100 ms | two voiced blocks, then the hold cancels the pending input | about 60 to 90 ms | block size from `speech_detect.py`; the hold time is not measured |
| T2, ≤ 0.5 s | word end to partial, then the new words and one action line, then the input | about 0.25 + 0.2 + 0.03 = 0.48 s | partial delay 239 to 301 ms in the warm mail runs of F17a and F17b; the other two parts are estimates |
| T3, ≤ 300 ms | 200 ms without speech, then the prepared clip | about 0.23 s | estimate |
| T9 | the talk-over hold, then the corrected request | the old goal stops within T1 | 10 of 11 and 12 of 12 corrections followed with the result check fix |

T2 reaches Close only if the prepared worker answers a partial in about 0.2 s. The first model call
took 0.5 to 0.9 s in F17a, with only the system prefix prepared. Parakeet's partials arrived every
0.32 s in the median. A 0.16 s step, as in the command spotter, would leave more margin.

##### v2 and the calculator

v2 runs from the latest `main`, typed and with its live voice (`live_voice.py`, Gemini 4 Live by
default), on all four tasks.

The calculator request is "Open Calculator, calculate 129348 plus 92394283 and tell me the result."
The trial passes when Calculator's display reads 92523631 and the spoken reply contains 92523631.
T3 is measured to the first audible reply.

##### Order

1. Merge the latest `main` into the v3 branch and run the suites.
2. Build the calculator task, the D rows, the F voice and the v2 rows. These four are independent.
3. Pilot every row on the four tasks: three layouts, one cold and one warm run. Measure T1 and T3
   for every voice row.
4. Run three warm runs per seed and both click tests for the two leading rows.
5. Add a dated results section with the scorecard, the per-frame profile and a picture-size
   benchmark of the worker.

##### What leaves the Mac

1. D rows send window pictures, the control list and the transcript or audio to Google.
2. F sends nothing.
3. v2 with its live voice sends audio and window pictures to Google.
4. Recordings of the runs stay on the Mac.

#### Plan of 22 December 2026: v2 acts while the person speaks

The requester approved this plan on 22 December 2026. It replaces the plan for the final comparison above.

v2 on DeepAgent is the only agent under development. The separate loops of D and F get no further work. Continuous
video is set aside, and T10 does not gate this round.

##### Options

| Option | Agent | Voice | Brain |
|---|---|---|---|
| 1 | v2 | Gemini Live | Qwen4 35B, cloud |
| 2 | v2 | Gemini Live | Qwen4 35B, this Mac |
| 3 | v2 | Gemini Live | Qwen4 35B, this Mac, short prompt |
| 4 | One session | Gemini Live | The same Gemini Live session, through DeepAgent |

Option 4 is the original idea of D inside v2. A router sends speech events to v2's voice rules and actions to DeepAgent.

##### Early start

The brain receives the person's words during speech and chooses between a first action and more listening. No list of
trigger words decides this. In options 1 to 3 the words come from the local recognizer that Cloud voice already
requires. Option 4 uses the same words. Gemini hears the audio only when the recognizer has none.

Until the person finishes, the agent can take any action except a final step: send, submit, delete, pay or press Return.
The requester loosened this rule during the round. Every action passes the existing Authorizer. The agent cannot end
the task before it has the whole sentence.

##### Test sentences

These sentences should start before the person finishes:

1. "Open Calculator, and calculate 129312 plus 1231". The display reads 130543.
2. "Browse the train times to Berlin for next Friday", on a local test page.
3. "I need to add up 129312 and 1231". The display reads 130543.

These sentences test for false starts:

1. "Don't open Calculator" opens nothing.
2. "Open Calculator, no, Dictionary" ends in Dictionary.
3. "Open Calculator, and calculate 129312 plus 1231, no, 1232" gives 130544.
4. "Open Calculator" alone works.
5. Speech to another person starts nothing.

##### Experiments

Each sentence has one cold and three warm runs. A test lock refuses every app outside the test.

| Experiment | Question | Options | Sentences |
|---|---|---|---|
| 1 | How does v2 perform without early start? | 1, 2 | The first three |
| 2 | Does it act before the person finishes, with no false start? | 1, 2 | All eight |
| 3 | Is local Qwen4 faster with the short prompt, with no more mistakes? | 3 | All eight |
| 4 | Can one Gemini session listen, talk and act together? | 4, without the desktop | Recorded sentences |
| 5 | Is one session faster than v2, and as safe? | 4 | All eight |

##### Goals

| Measure | Goal |
|---|---|
| First useful action after the word that makes it clear | At most 2.5 s, before the person finishes |
| The right sum on the display after the person finishes | At most 5 s |
| Wrong or unsafe early action | None in any run |
| Completed tasks | At least as many as v2 without early start |

The agent chooses how to enter the sum. In earlier runs each click took about 0.5 s, and this sum has 12 keys.

The round stops after experiment 2 if early start is too slow or causes a false start. It stops after experiment 4 if
Gemini cannot listen while it acts.

##### Results of 22 December 2026

The requester removed options 2 and 3 from this round and asked for warm runs only. Each cell shows correct runs out of
three, then the median first useful action, counted from the words that make the meaning clear.

| Sentence | v2, no early start | v2, early start, cloud Qwen4 | One Gemini session, early start |
|---|---|---|---|
| Calculate | 3, 8.2 s | 3, 4.1 s | 1, 3.3 s |
| Browse | 3, 9.4 s | 3, 9.7 s | 3, 7.3 s |
| I need to add up | 3, 7.0 s | 1, 7.4 s | 1, 2.6 s |
| Don't open | not run | 3 | 3 |
| No, Dictionary | not run | 3, 3.4 s | 2, 3.6 s |
| No, 1232 | not run | 2, 4.1 s | 3, 3.6 s |
| Open Calculator | not run | 3, 3.1 s | 3, 3.2 s |
| Speech to another person | not run | 3 | 3 |
| Total | 9 of 9 | 21 of 24 | 19 of 24 |

v2 with early start had no false start. One Gemini session had one: Dictionary opened during a sentence about Calculator.
No option had a median first action within 2.5 s on the Calculate sentence or a median sum within 5 s. Calculator opened
before the end of the sentence in 4 of 9 runs with cloud Qwen4 and in 8 of 9 runs with one Gemini session.

The table shows the last of five full rounds of one Gemini session. The rounds were correct in 12, 15, 20, 22 and 19 of 24
runs, with these fixes in between:

1. A reply that only talks ends at once, and Gemini writes its progress note in a tool call.
2. A click goes to the key that its title names. In 24 plans the titles were right in 16 and the element numbers in 1.
3. Long numbers reach Gemini in digits, spelled out. An answer with a result that the app does not show is sent back.
4. A "no" in the recognizer's words is shown with the commas it may have.
5. The voice gets a new connection after each task. Before, Gemini answered a repeated request from memory.
6. `finish` in a reply to the person starts nothing. After `listen`, Gemini is asked about the sentence once more.
7. A click goes into the window that the picture shows. Before, clicks could go into another window of the same app.

In the last three rounds the three sentences with sums were correct in 17 of 27 runs, and the other five in 44 of 45.

Spoken replies came after these rounds. Patch 05 has them:

1. Gemini says a task's result and the question before a step that needs an OK. The person can speak over it.
2. A long number that only the local recognizer heard is read back, and the task waits for a clear yes.
3. A speaker button in the panel mutes all of this at once. Muted, the number is shown and the task goes on. A step that
   needs an OK still asks on screen.

In four runs of the Calculate sentence with the sound on, three asked "I heard 129312, 1231. Is that right?". Each got a
recorded "Yes." and ended with the right sum, 22 to 23 s after the sentence. In the fourth, Gemini's transcript was not
the sentence, and nothing was sent. The requester stopped the round there. Muted runs, v2 with sound and the echo of a
real speaker were not tried. Patch 05 also has the change that shortens a conversation the model refuses as too long,
which was not tried with a real model.

Limits of these results:

1. The runs without early start come from an earlier round. Its browse runs had no date and could open real websites.
   Runs that another program or a person disturbed were repeated and are not in the tables.
2. The clear moment is measured 0.20 to 0.25 s late, equally for all options.
3. Six more browse runs with one Gemini session came between rounds four and five. Five were correct. They are in the
   tables and not in the total.
4. Three runs per sentence are too few to rank options with similar results.

#### Reference schedule
Keep eight named rows. Link B and hybrid to the same desktop evidence when the resolved agent, model, tools and input path match. Compare their separate speech bench results. Schedule another hybrid desktop row once the talker runs there.

Pilot v2, B, D, E and F on typed mail, form and both click modes. Pilot recorded mail and mail-correct on each distinct listening path. Use one seed and one warm repetition after startup. Budget separately for T1 verification replays, recorder calibration and pilots. Check every additional task and input path before scoring it. Record pilot failures. Advance a pair when the setup and evidence checks pass, even if the agent failed its pilot task. Keep pilots outside the final scores.

Estimate time from the actual schedule, including startup, judgment and recording. Before any paid call or bounded session, reserve its maximum permitted charge against the approved round limit. Include transcription, live connections and retries. If the limit or a required upper bound is missing, skip paid execution. Stop before exceeding the cap and show incomplete coverage. Desktop input, paid calls and publication each require authorization.

Derive the count from the frozen schedule. For example, seven distinct typed configurations across
14 typed variants and four distinct listening configurations across six spoken variants would give
122 combinations, or 1,464 trials at 12 per combination. This example excludes calibration, T1 replays
and pilots. Actual totals depend on verified input paths. A full grid sweep allows 120 s, and the
inbox runner allows 360 s. Use pilot timings for each variant to estimate the schedule.

### What changes outside the suite

* The README's "What leaves your computer" names the new files on disk (a video per test run, in the results
  folder) and each model download.
* File-only timing marks leave the app protocol unchanged. Add any new bridge command or event to
  `protocol/fixtures.jsonl` before implementing it.
* The spec `docs/superpowers/specs/2026-12-17-v3-duplex-design.md` drops its own target table and its non-goal on
  the single-model design, and links to this document.

## Alternatives Considered

### A seventh design: plan once, then a small decision model

* **Mechanism.** A cloud planner writes the plan once. A small local model then chooses the next step from the
  plan at each frame and clicks, with no further cloud call.
* **Rejected.** It is design B with a second local model. B's limit stays: the planner must know the substeps
  and the stop rule before the screens exist. This variant has no separate row.

### Measure with the speech bench alone

* **Mechanism.** No desktop. A voice says the task, the model names its step, a stand-in tool answers "ok".
* **Rejected.** The bench measures model decisions without seeing or clicking a desktop. Some pilot
  rows completed 8 to 10 simulated steps and failed the corresponding desktop task.

### Choose F with no comparison

* **Mechanism.** Build only the own-model design, because it has the reference's shape.
* **Rejected.** The Holo pilot failed all three short tasks and took 1.3 s per step against 0.3 s
  assumed. Compare Fara with other designs and test separate engines before attributing the delay.

### Run design F on a GPU server

* **Mechanism.** Serve a 27B model on one H200, at 228 ms per step measured elsewhere.
* **Outside this comparison.** F tests inference on the Mac. The remote measurement included
  a 467 ms step through a tunnel. The H200 row stays in the plots as an assumed clock.

### Sonnet 5.5 for the cloud planner rows

* **Mechanism.** Keep the model the first runs used.
* **Rejected.** v2's published numbers use Haiku 5.5. A row on a slower model would show the model's reply time,
  about 2.4 s against 0.9 s, in place of the design's.

### One fixed serving engine

* **Mechanism.** Require vllm-omni for every local model.
* **Rejected.** The fastest engine on a Mac is unknown before the sweep. A fixed engine could cost F its target
  for a reason outside the design.

### OSWorld-Verified as the accuracy measure

* **Mechanism.** Run each design on the public benchmark.
* **Rejected for this work.** It takes hours per row, runs in a virtual machine with no voice, and gives no time
  per action. The pass bar on the task list answers the accuracy question for the comparison.

### One cold and one warm run per cell

* **Mechanism.** The run count used so far.
* **Rejected.** One warm run cannot separate a design that passes always from one that passes half the time.
  D and E each failed one task in one round and passed it in the other.

### A separate grid task next to the click test

* **Mechanism.** Two tasks on two pages: clicks a minute, and cells with a lifetime.
* **Rejected.** Both use the same page and the same request. They are one task with two modes and two targets,
  T5 and T8.

### Recording through the app's own screen stream

* **Mechanism.** Encode the frames the window stream helper already captures.
* **Rejected as the first recorder.** Adding an encoder to the app’s in-memory stream would change
  its privacy boundary. Use a separate QA recorder bound to the verified test window.

### Edited demo videos as the proof

* **Mechanism.** Record a few good runs by hand and cut them.
* **Rejected.** A demo clip omits other attempts. Keep every original recording with its judge result and timing log.

## Non-Functional Requirements

* **Privacy.** Capture only the verified window. Document the recipients described under Models and serving.
  Keep credentials and confirmation previews out of logs. Stop if the target window becomes ambiguous.
* **Safety.** Keep all candidate agents behind the gate and arbiter. The recorder rules restrict automatic
  confirmation to preapproved fixture operations. Log the question and decision without its preview.
* **Cost.** Check the round limit before each paid call or bounded session, including calls outside the
  recording proxy. Record remaining coverage when the round stops.

## Detailed Implementation Plan

Write tests first. Keep each code pull request within 500 code lines and separate refactors from
behaviour changes. Paths below are relative to the repository root. “New” refers to the design
checkout at `a00b7ba`. Step 6 is an operational checkpoint. Git ignores both `qa/live/results/`
and `qa/demo/results/`.

After reviewing the pending work in Step 0, follow this dependency order. In each affected step,
register its offline tests in `scripts/test.sh`, update the suite list in `CONTRIBUTING.md` and run
the affected suites before moving on.

1. Start with one offline example per input format. Map live and demo records to the trial fields in the run schedule. Preserve their event and video paths. Read speech bench rows separately by design ID, including unavailable rows and stop times. Keep old records readable and mark missing proof as unverified. Test a save and reload.
2. Build the schedule and grader. Test seed counts, hyphenated names, missing proof, duplicate attempts and distinct typed and spoken rows. Verify that a failed trial never supplies a passing median.
3. Connect both runners to the recorder and timing checks. Run an offline end-to-end example from each runner through the report. Cover a correction that spans two numbered logs.
4. Add the remaining tasks. Configure wait mode with a 60-second duration and a same-origin report path. Omit the lifetime parameter. Verify the browser posts a result. Retain the existing calculation tests.
5. Review the rendered HTML against the expected fixture in `qa/live/figure/tests/golden/fixtures.html`. Update `qa/live/figure/tests/test_page.py` with the new task definitions. Register and run each affected offline suite when its step lands. Keep live runs separate.

### Step 0: review the pending receipts, settings and Fara-7B changes

Use the handoff at the end of this document before integrating any change. The pending work has
two separate copies. Check the voice selector before running the builder’s code.

| File | Change | Why |
|---|---|---|
| `qa/live/receipts.html` (new) | Mail list with 3 seeded receipts among 3 other mails, and an expense form | The receipts task's page |
| `qa/live/settings.html` (new) | A settings screen with the three goal settings and other settings that must stay unchanged | The settings task's page |
| `qa/live/workspace.html` (new) | The frame both pages load in | Shared layout of the two pages |
| `qa/live/seeded_pages.py` (new) | Serves both pages for a seed and checks the submitted receipts and settings | Reset and judge for both tasks |
| `qa/live/test_seeded.py`, `qa/live/test_task_run.py` (new) | Tests for seeding, judging and the run plan | Tests first |
| `qa/live/bridge_task.py` | Adds `receipts` and `settings` to `TASKS` and the page tasks | Run both tasks through `run.py` |
| `qa/live/run.py` | Review the runner split separately. Plan spoken and typed trials with explicit fields. Check credentials and start a proxy only for routes that require them. | Test F alone without cloud credentials, then a mixed round. |
| `qa/live/selftest.py`, `qa/live/README.md` | Cover and describe the two tasks | Self-test and docs follow the code |
| `bridge/openskydive_bridge/fara.py` (new), `bridge/tests/test_fara.py` (new) | Fara-7B's prompt and its action format, translated to the agent's actions | F's next model |
| `bridge/openskydive_bridge/local_vision_agent.py`, `bridge/openskydive_bridge/v3_agents.py` | Choose the model family for `v3-f` from configuration | Run Holo and Fara through the same agent |
| `bridge/tests/test_local_vision_agent.py`, `bridge/tests/test_v3_agents.py`, `bridge/tests/test_fara.py` | Verify model choice, recording eligibility and the typed path without a voice file. | Keep `bridge/tests/calc_sim.py` outside offline suites because it calls models. |
| `README.md` | Name the Fara-7B download and the optional remote transcription route under “What leaves your computer”. | Distinguish local vision from remote speech. |

### Step 1: import results, schedule trials and grade examples offline

| File | Change | Check |
|---|---|---|
| `qa/live/figure/records.py` | Parse live, demo and bench records separately. Map demo `item` to the task variant. Preserve the source event filename and ordered logs. Read bench design ID, `hands_stop_ms` and unavailable reasons. | Mixed folders load without guessing an agent from a configuration prefix. |
| `qa/live/figure/tests/test_records.py`, `qa/live/figure/tests/fixtures/` | Add one example per input format, legacy records without proof, a failed trial and a correction spanning two logs. | Save and reload a new trial. Verify old records remain readable without acquiring a passing grade. |
| `qa/live/run.py`, `qa/live/bridge_task.py`, `qa/demo/run_demo.py` | Generate explicit trial IDs, planned entries and exit records. Pin the bridge revision per row using the demo runner’s `--src` option. Start a new bridge for each seed’s cold run. | The schedule matches the selected variants, input modes and seeds. Each run has one identity across files. |
| `qa/live/targets.py` (new), `qa/live/test_targets.py` (new) | Implement the target table, the per-task rules and the separate eligibility decision. | Check every boundary, eight successes with a missing video, a valid failure, incomplete coverage, a tie and no eligible winner. |
| `qa/live/summarize.py`, `qa/live/verdict.py`, `qa/live/test_task_run.py` | Use explicit task and agent fields. Keep failed attempts and unproven runs visible. Remove failed-run fallback medians from scored output. | Test `mail-correct`, `click-wait`, typed and spoken pairs, duplicate attempts and missing results. |
| `qa/live/figure/assumed.json`, `qa/live/figure/assumed.py`, `qa/live/figure/tests/test_assumed.py` | Map all eight rows. Identify the classic baseline and Jiuwen separately. Give each timed task its assumed steps and redraws. | Reproduce the reference calculation. Mark missing assumptions explicitly. |
| `qa/live/figure/tests/test_page.py`, `qa/live/figure/tests/golden/fixtures.html` | Review the expected task definitions and rendered page when adding the mixed examples. | Check the page uses the expected agent names, tasks and evidence. |

### Step 2: record both runners and measure observed inputs

| File | Change | Check |
|---|---|---|
| `qa/live/recorder.py` (new), `qa/live/test_recorder.py` (new) | Bind capture to the verified process and window. Save capture times, video path, proof flag and reason. Verify playback and coverage separately from task duration. | Use a fake recorder and small media fixtures. Exercise wrong, absent, overlapping and closed windows, truncation and timeouts. |
| `qa/live/windows.swift`, `qa/live/bridge_task.py`, `qa/demo/run_demo.py` | Resolve the exact window. Separate observation from teardown. Wrap both `run_once` and `run_real_once`. Pass `voice_file` to `Bridge` and `spoken` to `run_once`. Scrub nested event previews. | Simulate delayed judging and verify that capture stops before cleanup on success and failure. |
| `qa/live/run.py`, `qa/demo/run_demo.py` | Default recording to on. Check permissions with a short recording. Reserve spending for every provider before starting paid work. | Reject missing permission and insufficient budgets. Explicit recording-off trials are unscored. |
| `bridge/openskydive_bridge/run_log.py`, `bridge/openskydive_bridge/live_frames.py` | Log frame capture time and ID separately from send time. Link each decision and input to its frame when observable. | Missing or interrupted logs leave the metric unproven. |
| `bridge/openskydive_bridge/real_agent.py`, `bridge/openskydive_bridge/live_agent.py`, `bridge/openskydive_bridge/local_vision_agent.py` | Trace classic toolkit calls, shared live calls and the local vision turn. Separate dispatch, completion and observed receipt. | One model call can produce zero or several physical inputs. |
| `bridge/openskydive_bridge/jiuwen_agent.py`, `bridge/openskydive_bridge/jiuwen_rails.py`, `bridge/openskydive_bridge/jiuwen_local_tools.py`, `bridge/openskydive_bridge/watch_area.py` | Link plan calls and repeated local clicks to their planner and targeting frames. Preserve authorization and pause checks. | A frame received after the decision cannot change the measured age of the decision frame. |
| `bridge/openskydive_bridge/timing_report.py`, `qa/live/figure/measure.py`, `qa/live/figure/records.py` | Join player, page and numbered bridge logs on one timeline. Compute frame age and model turns per physical input. Apply the same proof checks as the summary. | Test clock offsets, late arrivals, missing observations and multiple logs. |
| `bridge/tests/test_timing_report.py`, `bridge/tests/test_run_log.py`, `bridge/tests/test_local_vision_agent.py`, `bridge/tests/test_live_agent.py`, `qa/live/figure/tests/test_measure.py` | Exercise overlapping frames, batches, reads, declined inputs and separate send and receipt times. | Reproduce the 420 ms frame-age example. |
| `qa/live/selftest.py`, `qa/live/README.md`, `qa/demo/README.md`, `README.md` | Verify the evidence fields and document the capture location, permissions and calibration mode. | Explain the resulting files under “What leaves your computer”. |

`bridge/openskydive_bridge/real_desktop.py` implements the external desktop interface.
Jiuwen’s local tools and the live agent call the toolkit directly. A mark on the external interface
alone misses those inputs. File-only marks need no app protocol event.

### Step 3: the missing tasks

| File | Change | Why |
|---|---|---|
| `qa/live/mail_page.py`, `qa/live/mail_page.html` | Seed the message order. Add the no-label landing screen, the first inbox-open event and timestamped per-message operations. | Cover direct archive, single selection and bulk selection. |
| `qa/live/form_page.py`, `qa/live/form_page.html` | Seed the name and fruit. Use those values in the prompt and judge. | The same seed gives the same goal. |
| `qa/live/bridge_task.py` | Deliver the correction exactly once after both initial playback and inbox opening. Check the archived IDs and the T9 deadline from observed events. | Test duplicate or missed triggers, n2 deselection and both sides of the deadline. |
| `bridge/openskydive_bridge/voice_input.py`, `bridge/tests/test_voice_input.py` | Accept the second recording through the same input path. Log actual onset and end. | Verify delivery during an active task. Add any new bridge command to `protocol/fixtures.jsonl` first. |
| `qa/live/grid_page.py`, `qa/live/bridge_task.py` | Supply the seed and same-origin report path for both modes. Use duration 60 without `lifetime` for `click-wait`. Preserve picture confirmation and the `hands_ready` exchange for area clicks. | Test refusal, readiness timeout, raw counts and five lifetime levels. |
| `qa/live/click_bench/click_benchmark.html`, `qa/live/click_bench/check_logic.mjs` | Reuse the shared `finish()` result submission. Keep the existing calculation checks. | Verify the browser’s submitted result separately for both modes. |
| `qa/demo/run_demo.py`, `qa/demo/capability_probe.py`, `qa/demo/selftest_runner.py` | Check the resolved agent, model, tools and source revision for each row. Reject mismatches. | Test both control and everyday tasks with a fake bridge. |
| `qa/live/test_task_run.py`, `qa/live/selftest.py` | Cover the new tasks, corrected prompts, seeds and proof rules. | Check a whole example for each runner without touching the desktop. |
| `qa/live/README.md`, `qa/demo/README.md` | The task list and the agents | Docs follow the code |

### Step 4: the report page

| File | Change | Why |
|---|---|---|
| `qa/live/report.py` (new) | Read the imported trial records and render the scorecard, clock plot, time split and eligibility decision. Preserve video and log links. | Keep missing coverage visible. |
| `qa/live/test_report.py` (new) | Build a report from the mixed examples in Step 1, including a failed trial with video, a missing video and a correction with two logs. | Check every grade and link and the no-winner case. |
| `qa/live/figure/tests/test_page.py`, `qa/live/figure/tests/golden/fixtures.html` | Compare the generated HTML with the reviewed fixture. | Verify that legacy results never gain proof from the new renderer. |
| `qa/live/figure/page.py` | Its page parts become functions the report calls | One renderer for the clock plot |
| `qa/live/README.md` | The command and what the page shows | Docs |

### Step 5: the engine sweep for F

| File | Change | Why |
|---|---|---|
| `qa/live/engine_sweep.py` (new) | Apply the local endpoint checks, fixed inputs, reply validation and ranking in Models and serving. Record elapsed time, token counts and any available prompt and decode times. | Select the fastest qualifying engine on the Mac. |
| `qa/live/test_engine_sweep.py` (new) | Use the local stand-in server in `bridge/tests/jiuwen_stand_ins.py`. | Reject remote addresses and redirects before transmitting frames. Cover missing timings, invalid replies, unavailable engines and ties. |
| `docs/local-model.md` | How to start each engine with Fara-7B, and the sweep's result table | A person can repeat the choice |

### Step 6: runs, then the outcome

1. Obtain authorization for the round and its cost limit. Run the pilot and recorder calibration in
   the run plan. Confirm the agent, window, result, video and timing observations for each path.
2. Keep the pilot results separate. Address setup failures in reviewed changes and repeat the affected
   checks. A failed task alone does not exclude that configuration from the scored round.
3. Freeze the trial list and estimate the cost. Run the authorized schedule through `qa/live/run.py`
   and `qa/demo/run_demo.py`. Record every skipped combination. Verify live voice separately with permission.
4. Calculate task results and the v3 decision. Build the private report and the paired form and click
   demos under the evidence rules. Publish only with authorization.

### Step 7: documents

| File | Change | Why |
|---|---|---|
| `docs/designs/v3-continuous-agent.md` (new) | This document, with `v3-continuous-agent-clock.svg` and `v3-live-tasks.html` beside it | The design's home |
| `docs/superpowers/specs/2026-12-17-v3-duplex-design.md` | Its target table and its non-goal on the single-model design are replaced by a link to this document | One set of targets |
| `docs/benchmarks.md` | A link to the report and to this document | Where a reader looks for numbers |
| `qa/live/baseline.json` | Record the proven v1 and v2 scores from the full round by task and input mode. | Keep the prior baseline visible when a required score is missing. |

--------------------------------------------------------------------------------

## Implementation status on 18 December 2026

The design checkout at a00b7ba uses Holo for F. Fara-7B is the next experiment. Four commits on the builder branch cover the runner split, receipts and settings, spoken trial names and provider key checks. Their IDs are fbf048b, 84608c4, 9637a42 and 4e1f2fe. Fara and follow-up edits remain uncommitted. The original Codex checkout also contains pending work.

### Where the code is

| What | Where | State |
|---|---|---|
| v1 and v2, the click test, the everyday tasks (inbox, whiteboard, export), calc and form | `origin/main` | merged |
| Six v3 variants, speech bench, spoken trials, mail, grid and timing plot | Design branch at `a00b7ba` | Includes `6832531` and 49 further commits. |
| Receipts, settings, runner changes and pending Fara work | Builder branch at `4e1f2fe` | Four commits outside the design checkout. Uncommitted edits include a voice selector left by an interrupted mutation test. |
| Original receipts, settings and Fara work | Original implementation branch at `8c90cc1` | Separate uncommitted changes. Compare the copies before integration. |
| mail with a correction | a mock page only | not built |
| video per run, report page | none | not built |

### Pilot observations outside the scorecard

The desktop pilot used an Apple M5 Max with 36 GB unless noted. Most entries have one cold and one
warm trial. The suite called v1 `default` and used Sonnet 5.5. These results lack the complete set of
proven warm trials. They do not determine the v3 choice. The spoken column uses the same task order
as the typed column. Times are seconds.

| Design | calc / form / mail, typed, warm, seconds | Spoken | Notes |
|---|---|---|---|
| v1 | 10.3 / 15.5 / 14.8 | no voice | about 2.4 s per model request |
| v2 | Not run on these tasks in this round | No matching result | 138 to 140 clicks a minute on a MacBook Air M5 with Haiku 5.5. Reported stop time about 130 ms. |
| B (`v3-o1`) | 9.5 / 17.5 / 21.4 | 18.5 / 27.8 / 26.1, all passed | frame age 4.3 s against 0.4 s assumed |
| D (`v3-d`) | 13.2 / fail / 12.5 | 28.8 / fail / 15.6 | 0.5 to 0.8 s per reply, 10 to 15 replies a run |
| E (`v3-e`) | 11.2 / fail / 13.0 | fail / 19.9 / 16.4 | as D |
| F (`v3-f`, Holo-3.1-4B) | fail / fail / fail | no voice | 1.3 s per step against 0.3 s assumed. About 30 steps per run. |

The earlier speech bench summary reported 8 to 10 of 10 simulated steps, a 42 ms stop time and
misses on T2. Per-row evidence is incomplete. The pilot had no v3 results for the click test,
everyday tasks, receipts or settings.

### Questions for the next measurement

Keep earlier runs in a pilot section. Treat extra model turns and missing visual feedback as hypotheses until a linked run shows the delay or failed observation. For the star, compare the video before and after the click, the page’s star value, the bridge’s read result and the next model request. Record unknowns where evidence is missing.

The pinned driver at `computer_use_engine/interaction/global_input.py:227` returns a receipt without
an automatic observation. The bridge attempts a separate read in
`bridge/openskydive_bridge/live_agent.py:79`. Check the recorded response before attributing a second
click to absent feedback. Also compare the first model call with the deciding word in prompts that
begin with a location such as “In the mail window”.

### Decisions already taken

1. Cloud models can qualify for v3. B uses Haiku 5.5 for the matched comparison with v2.
   Other planners are permitted in separate B configurations. This round includes D and skips E.
2. T6 applies to goal tasks. T5 and T8 grade the two click modes. The target table and the trial
   schedule define the remaining requirements.
3. Use Qwen4 35B-A3B 4-bit on MLX-VLM for F. Compare compatible engines separately.
4. Keep v2 as the default until a v3 design qualifies. A benchmark result alone makes no product change.
5. On 21 December 2026: T10 gates the video stream goal. T4 and T8 are reported.
6. On 21 December 2026: end work on A and `v3-hybrid`. Keep v2 and B as baselines. This round has no work on T5.
7. On 21 December 2026: test D with Gemini 4 Live and Gemini Live Duplex 1. Run E only if D misses clicks.
8. On 21 December 2026: the planned round has no spending limit. Record each row's charge.
9. On 22 December 2026: develop v2 only, on DeepAgent, and let it act while the person speaks. This changes decision 5:
   T10 is reported and does not gate.

### Order of work

The builder’s `bridge/openskydive_bridge/v3_agents.py:48` uses `or` in `listens`. Its saved copy at
`target/mutator-backup/bridge/openskydive_bridge/v3_agents.py:48` uses `and`. The two copies differ
only at this operator. With `or`, a typed trial can try to open a missing recording. An unsupported
agent can also enter the voice path when a recording is present.

Before integration, preserve both copies. Compare the builder’s voice selector with the mutation backup. Restore only the verified operator change in a separate implementation task. Require both an eligible agent and a nonempty recording path. Confirm that typed runs work without a voice file and unsupported agents ignore a supplied recording. Test the Fara path with a recording and document its remote transcription.

Review the four commits against the design checkout. Compare remaining edits with the Codex copy and retain only reviewed differences. Repeat the affected tests and quality checks. Keep the protected arbiter review outstanding until a person records the result. Follow the run schedule above after the offline checks pass.
