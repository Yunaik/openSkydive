# A continuous agent at Skydive's pace: goals, candidate designs and tests

* **Author:** Yunaik
* **Status:** Draft
* **Date:** 2026-12-18

--------------------------------------------------------------------------------

## Overview

This proposal describes the v3 prototype as of 18 December 2026. Code references and pilot observations
refer to the development snapshot at `a00b7ba` unless a section names another revision. This document
and its two illustrations can be read independently of that snapshot.

openSkydive is a desktop agent. It sees the screen and sends clicks and keys. The goal for v3 is to act
while the user speaks and to finish tasks at or near Skydive’s estimated pace. We never run Skydive.

We compare six v3 agent variants with v1 and v2 on one Mac. Each task has a speed result when its
evidence and success checks pass. A separate decision determines whether a design qualifies for v3.
A task winner can still lack voice input or require a hosted decision model.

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
6. **Measurable.** Give each claim a benchmark and a time breakdown. Measure v1 and v2 where they accept the same input. Identify unavailable baselines.
7. **Demos, videos and live QA.** Record every scored desktop run. The recordings are the proof and the source of
   the demos.
8. **Open, local serving.** The model of the chosen design can run on a person's own computer with open serving
   software. The engine is the one with the shortest measured step on that computer: MLX, Ollama, llama.cpp,
   vllm-omni and sglang-omni are all candidates.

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

Every speed number appears next to the pass rate for the same runs. The measurement rules below
define the observed endpoints. Simulated calls on the speech bench cannot certify a desktop target.

## Non-Goals

* **Running Skydive.** It stays an assumed clock.
* **Any hardware other than one Mac.** Designs that need a GPU server stay assumed rows in the plots.
* **Accuracy on OSWorld-Verified.** That is a separate run. Accuracy here means the pass bar T6 on the tasks
  below.
* **A fixed serving engine.** No engine is required. Goal 8 picks by measured speed.
* **Changing the product's default agent.** v2 stays the default until a v3 design meets the targets.
* **Loosening the safety files or their tests.** A stricter rule is allowed.
* **Tasks beyond the task list below.**
* **Edited demo clips.** The per-run videos are the proof. Demo clips are cut from them later.

## Open Questions

* **Fallback model for design F.** Fara-7B is the first model to try. The order after it, if Fara-7B fails the
  pass bar, is not set. Candidates: Holo-3.1-4B (failed the three pilot tasks), a 0.8B to 9B GUI agent model, a larger
  model at a lower frame rate.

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
* **Decision.** Fara-7B is the first local experiment. The outcome rules apply to every candidate.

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

To qualify for v3, demonstrate continuous screen input, listening during work, a spoken response, safe interruption and a locally served decision model on the Mac. Verify the microphone and speaker in a separately authorized live check. List any remote speech service. Require the existing safety checks, T6 on the required goal tasks and T9 on corrected mail. Each required timing target must reach at least Close. Missing required evidence leaves the candidate unqualified.

Rank qualifying designs by the number of required tasks where every applicable target reaches Matches. Give each task one vote. Report ties. If nobody qualifies, report “No eligible v3 design”, list each missing target and keep v2 as the default. Fara-7B is the first local experiment.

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

Use Claude Haiku 5.5 for v1, v2 and the B planner rows, including hybrid. Keep the planner model
fixed across those comparisons. D and E use Gemini 4 Live. `v3-o2` uses the realtime model with text
on the desktop. F uses a local server. The first Fara-7B comparison considers MLX, Ollama, llama.cpp,
vllm-omni and sglang-omni on this Mac.

For desktop D and E, OpenRouter forwards recorded speech to ElevenLabs Scribe. Google receives the text, app accessibility information and window images. List the speech bench’s direct audio route separately. For F, disclose any remote transcription beside the local vision result. Label a run fully local only when all inference, transcription and speech output stay on the Mac.

Before sending a frame, restrict the sweep to loopback addresses on this Mac. Reject redirects and external destinations. Use the same model version, quantization, prompt, decoding settings and 20 recorded frames from synthetic test pages for every comparable engine. Record incompatible engines separately. Validate replies against the expected operation on each frame before ranking. After a warm-up, run three passes and rank qualifying engines by median elapsed time to a complete usable reply. Break ties by the 95th percentile and report a tie if still equal. Report missing model timing fields as unavailable. Confirm the selected engine on the real tasks before claiming a speed advantage.

### Run plan

Keep eight named rows. Link B and hybrid to the same desktop evidence when the resolved agent, model, tools and input path match. Compare their separate speech bench results. Schedule another hybrid desktop row once the talker runs there.

Pilot v2, B, D, E and F on typed mail, form and both click modes. Pilot recorded mail and mail-correct on each distinct listening path. Use one seed and one warm repetition after startup. Budget separately for T1 verification replays, recorder calibration and pilots. Check every additional task and input path before scoring it. Record pilot failures. Advance a pair when the setup and evidence checks pass, even if the agent failed its pilot task. Keep pilots outside the final scores.

Estimate time from the actual schedule, including startup, judgment and recording. Before any paid call or bounded session, reserve its maximum permitted charge against the approved round limit. Include transcription, live connections and retries. If the limit or a required upper bound is missing, skip paid execution. Stop before exceeding the cap and show incomplete coverage. Desktop input, paid calls and publication each require authorization.

Derive the count from the frozen schedule. For example, seven distinct typed configurations across
14 typed variants and three distinct listening configurations across six spoken variants would give
116 combinations, or 1,392 trials at 12 per combination. This example excludes calibration, T1 replays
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
* **Rejected.** Goal 8 asks for a person's own computer. A tunnel to a server doubled the step time to 467 ms in
  that same measurement. The GPU row stays in the plots as an assumed clock.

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

1. Cloud planner rows use the model v2 uses, Haiku 5.5, for a like-for-like comparison. D and E use Gemini 4 Live
   by design.
2. T6 applies to goal tasks. T5 and T8 grade the two click modes. The target table and the trial
   schedule define the remaining requirements.
3. Try Fara-7B first on the Mac. Select an engine using the controlled sweep.
4. Keep v2 as the default until a v3 design qualifies. A benchmark result alone makes no product change.

### Order of work

The builder’s `bridge/openskydive_bridge/v3_agents.py:48` uses `or` in `listens`. Its saved copy at
`target/mutator-backup/bridge/openskydive_bridge/v3_agents.py:48` uses `and`. The two copies differ
only at this operator. With `or`, a typed trial can try to open a missing recording. An unsupported
agent can also enter the voice path when a recording is present.

Before integration, preserve both copies. Compare the builder’s voice selector with the mutation backup. Restore only the verified operator change in a separate implementation task. Require both an eligible agent and a nonempty recording path. Confirm that typed runs work without a voice file and unsupported agents ignore a supplied recording. Test the Fara path with a recording and document its remote transcription.

Review the four commits against the design checkout. Compare remaining edits with the Codex copy and retain only reviewed differences. Repeat the affected tests and quality checks. Keep the protected arbiter review outstanding until a person records the result. Follow the run schedule above after the offline checks pass.
