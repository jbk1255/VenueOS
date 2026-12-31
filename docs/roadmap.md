# VenueOS | Development roadmap

**4 January – 30 May 2027** · Solo development · 8–10 hours per week  
[Product requirements](requirements.md) · [Software architecture](architecture.md)

## Release goal

A visitor opens a concert floor, watches 100 simulated attendees move through it, relocates a merchandise stand and compares two runs. Both layouts use identical starting positions. The visitor can explain the change in journey times using the heatmaps and arrival counts, then export either layout.

**Target a working comparison by 25 April and a reproducible portfolio release by 30 May.** The dates are planning estimates. Advance when the milestone checks pass. Record actual completion dates in GitHub.

| Milestone | Target | Demonstration | Requirements |
| --- | --- | --- | --- |
| M1 · First route | 31 Jan | One attendee takes a six-step detour | V04, V05, V07 |
| M2 · Crowd engine | 28 Feb | Two repeatable 100-person runs from the terminal | V03–V05, V07 |
| M3 · Browser simulation | 4 Apr | Edit a layout and play the run in a browser | V01–V07 |
| M4 · Layout comparison | 25 Apr | Move the stand and compare heatmaps side by side | V08, V09 |
| M5 · Portfolio release | 30 May | Export, reload and reproduce the experiment from a clean checkout | V10 and regression checks for V01–V10 |

The 21 weeks provide an estimated 168–210 hours, including study, testing and documentation. Weeks 8, 13 and 20 are lighter so university deadlines or difficult bugs have somewhere to go. No prior C++ experience is assumed.

## First week | 4–10 January

Start with one executable and one test. Leave browser and API setup until the engine produces usable results.

- [ ] **Session 1 · 60–90 min** — Check the C++ compiler, CMake and Git. Create a branch and build a C++20 program that prints the floor dimensions.
- [ ] **Session 2 · 90 min** — Learn structs, constructors and value semantics. Define a cell with integer x and y coordinates.
- [ ] **Session 3 · 90 min** — Learn vectors and bounds checking. Build a grid with configurable test dimensions and a 60 × 40 production floor.
- [ ] **Session 4 · 90 min** — Split declarations and definitions. Build the core library separately from the executable.
- [ ] **Session 5 · 90 min** — Register a CTest executable. Verify that (0, 0) maps to 0, (59, 39) maps to 2399 and (60, 0) is rejected.
- [ ] **Session 6 · 60–90 min** — Rebuild in a clean directory, document the commands and merge once the tests pass.

From the repository root, the first milestone should support these commands once the CMake project exists.

```sh
cmake -S engine -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

## M1 | First route

| Week | Build | Check before moving on |
| --- | --- | --- |
| 1 · 4–10 Jan | Complete the sessions above. | The executable and tests build from a clean directory. |
| 2 · 11–17 Jan | Add rectangles, blocked cells and four-way neighbours. Practise const references and range-based loops. | Corners have two neighbours on an open grid. Overlaps and invalid bounds fail. |
| 3 · 18–24 Jan | Use a queue for multi-source BFS from the destination strip. Fix tie order to east, north, south, west. | Verify distances on a hand-drawn grid. A solid wall produces an unreachable-start error. |
| 4 · 25–31 Jan | Add a single agent and half-second steps. Print its route. Run the CMake build and CTest in GitHub Actions. | From (0,1) to (4,1) on a 5 × 3 grid takes 2 seconds. Blocking (2,1) increases it to 3 seconds. |

**Save the evidence.** Include the two terminal traces and a short explanation of why one shared BFS field works for equal-cost movement towards a common destination.

## M2 | Crowd engine

| Week | Build | Check before moving on |
| --- | --- | --- |
| 5 · 1–7 Feb | Generate distinct starting cells and stable IDs. Record frame zero. | Repeat a 25-agent run with the same seed. Check that zero and 101 attendees are rejected. |
| 6 · 8–14 Feb | Separate proposed moves from accepted moves. Resolve conflicts from a snapshot. | Lowest ID wins a contested cell. No swaps, duplicate positions or moves into just-vacated cells. |
| 7 · 15–21 Feb | Record frames, arrival steps, occupancy ticks and end reason. Read one JSON scenario from stdin and write the result to stdout. | Stop on completion or step 600. Zero arrivals give a null mean. Diagnostics stay on stderr. |
| 8 · 22–28 Feb | **Buffer and verification.** Save both reference layouts under shared/examples. Compare against the architecture checks. | Repeat runs match. Total occupancy ticks equal all completed journey steps plus the steps spent by unfinished attendees. |

**Reference check.** With 100 attendees, seed 42 and the documented stand placement, the independent model gave mean journey times of 56.0 seconds for A and 29.0 seconds for B. These are simulated reference values. Investigate differences before publishing measurements. At 100 attendees all starting cells are occupied, so test seed variation with a smaller crowd.

## M3 | Browser simulation

| Week | Build | Check before moving on |
| --- | --- | --- |
| 9 · 1–7 Mar | Add FastAPI validation and simulation endpoints. Launch the fixed engine binary with a timeout. | pytest exercises a real run, validation failure, timeout and malformed engine output. |
| 10 · 8–14 Mar | Set up React, TypeScript, Vite and Canvas. Load the example and draw a static first frame from the API. | Browser and engine agree on grid corners, starting positions, stage and barriers. |
| 11 · 15–21 Mar | Animate recorded frames with a local clock. Add pause, resume, reset, elapsed time and arrival count. | Pausing freezes all movement. Playback finishes with the engine’s exact totals. |
| 12 · 22–28 Mar | Add, move and delete rectangles. Edit crowd count and seed. Restore the example. | Invalid placements are highlighted without losing edits. A valid edit changes the next run. |
| 13 · 29 Mar–4 Apr | **Buffer and integration.** Handle stale responses, failed runs and reset during loading. Add Vitest state tests. | From a fresh browser session, run the example and an edited layout without using the terminal after startup. |

**Save the evidence.** Record a short clip showing an edit and playback. Label the animation as playback of a computed simulation. The engine does not stream live updates.

## M4 | Layout comparison

| Week | Build | Check before moving on |
| --- | --- | --- |
| 14 · 5–11 Apr | Draw cumulative occupancy in attendee-seconds. Add a legend, view toggle and selectable cells. | A cell occupied for three half-second steps displays 1.5 attendee-seconds. |
| 15 · 12–18 Apr | Preserve A, create an editable B copy and display both using one colour scale. | Moving the stand leaves A untouched. Reject different starting frames or engine builds. |
| 16 · 19–25 Apr | Show arrivals, unfinished journeys, means and signed B minus A differences. | Warn when arrival counts differ. Hide undefined differences. Confirm before changing the crowd or seed. |

**Demo checkpoint.** Ask someone to move the stand and explain both results without coaching. Record where they hesitate. A bright cell indicates accumulated occupancy and can reflect either many visits or long waits.

## M5 | Portfolio release

| Week | Build | Check before moving on |
| --- | --- | --- |
| 17 · 26 Apr–2 May | Export either scenario as versioned JSON. Validate imports in a temporary draft. | Round-trip both files. A broken import leaves the comparison intact. |
| 18 · 3–9 May | Run the ten PRD acceptance checks. Integrate engine, API and UI tests into CI. | Record pass or fail for each ID. File a reproducible issue for every failure. |
| 19 · 10–16 May | Measure three normal-speed playback trials with 100 agents. Record engine runtime, response size and browser FPS separately. | Publish each trial, hardware, browser and build. Explain any miss against the provisional 30 FPS average target. |
| 20 · 17–23 May | **Buffer and fixes.** Address failed checks and usability issues. Freeze feature scope. | A fresh checkout can reproduce A and B by following the README. |
| 21 · 24–30 May | Update the README, include example files and measured results, record the demo and tag the release. | The release checklist below passes. Otherwise keep the build labelled as a preview. |

## Release checklist

- [ ] V01–V10 pass and the automated checks are green.
- [ ] A second person can run the example using the documented setup.
- [ ] The README separates shipped features, measured performance and planned work.
- [ ] The demo shows the original layout, the stand moving, the same crowd and both heatmaps.
- [ ] The comparison explains that simplified movement rules cannot establish real venue safety or capacity.
- [ ] The release includes source, example JSON files, benchmark method and known limitations.

## Keeping the schedule manageable

Use one GitHub milestone per phase. Turn each weekly row into an issue with its check as the acceptance criterion. Split work into 60–90 minute sessions and end each session by writing the next test or action.

If time slips, use the buffer weeks first. Preserve the engine tests and the comparison. Reduce visual polish and postpone public hosting before cutting required behaviour. If the comparison works but import or validation remains unfinished, publish a clearly labelled preview and keep the remaining issues open.

Leave 3D, accounts, PostgreSQL, live WebSockets, shopping queues and distributed analytics for later. Revisit them only after a working comparison reveals a specific need.
