# VenueOS | Product requirements

**John Kollannur** · Draft 0.1 · 31 December 2026 · Desktop web application

## 1. The question this release answers

**What changes if we move a merchandise stand away from the entrance to a concert floor?**

An event organiser can sketch a layout, watch a simulated crowd move towards the floor, then move one obstacle and rerun the same crowd. VenueOS shows where people spent time, how many arrived and how long the journey took. A first-time visitor can try the whole experiment using a built-in example without an account.

The first release covers one phase of an event, movement from an entrance area to one destination. The stand occupies space. Nobody stops to shop. This distinction lets the organiser isolate the effect of its position.

> VenueOS is an experimental model. Results describe simulated movement under simplified rules. They cannot establish safe venue capacities, evacuation times or suitability for a real event.

## 2. The first experiment

1. Open **Concert floor**. The example contains 100 attendees, a stage, two barriers and a merchandise stand near a gap between the barriers.
2. Select **Run A**. Watch the crowd pass through the gap. Pause to inspect movement, then resume until the run ends.
3. Switch to **Heatmap**. Identify cells where attendees spent the most time.
4. Select **Try another layout**. Move the stand away from the gap. The crowd, starting positions, destination and time limit stay fixed.
5. Select **Run B**. Compare the two heatmaps and results side by side. The original layout remains visible.

A successful comparison is useful even if moving the stand makes no measurable difference. The interface reports observed values without declaring a winner.

## 3. First-release requirements

Each row describes a user-visible capability and a check for accepting it. All ten belong to the first release.

| ID | Capability | Acceptance check |
| --- | --- | --- |
| V01 | Start from an example | Opening the app loads a labelled 2D concert floor. A visitor can start the first run without entering data. |
| V02 | Edit the layout | Before a run, add, move or remove rectangular obstacles on a fixed grid. Restore the example with one action. |
| V03 | Configure the crowd | Choose 1–100 attendees and an integer seed. The example defaults to 100 attendees and seed 42. |
| V04 | Validate before starting | Reject overlapping objects, out-of-bounds objects, blocked starting cells and unreachable destinations. Highlight the issue and keep the layout editable. |
| V05 | Simulate movement | Each attendee follows a valid route. No attendee crosses an obstacle, leaves the grid, swaps places in a single step or shares an occupied cell. |
| V06 | Watch and control a run | Show moving attendees, elapsed simulation time and arrival count. Pause freezes the clock and all positions. Resume continues from that state. Reset clears the active run and retains its layout. |
| V07 | Finish predictably | End when everyone arrives or 300 simulated seconds elapse. Display the reason, arrivals, unfinished journeys and mean travel time. |
| V08 | Inspect a heatmap | Toggle between the final layout and cumulative occupancy. Show a numerical legend and the exact value for a selected cell. |
| V09 | Compare two layouts | Preserve A while editing B. Run B with the same starting conditions. Show both layouts, heatmaps on one scale and results in aligned columns. |
| V10 | Reuse an experiment | Export a layout and its settings as JSON. Importing it restores the same inputs. Invalid files produce a clear error without replacing the current layout. |

## 4. Simulation rules

These defaults keep the first model small enough to test. They are modelling choices, not measurements of real crowds.

- **Space.** Use a 60 × 40 grid. Keep a fixed 10 × 10 starting area and a destination strip on the opposite side. Reserve both against editing. The stage and barriers are blocked cells.
- **Time.** Advance the model by 0.5 simulated seconds per step. Each attendee may wait or move one cell up, down, left or right. Rendering speed does not change the simulation clock.
- **Routing.** Plan a shortest walkable route to the nearest reachable destination cell. Use a fixed order to break equal-cost ties. Ignore other attendees during route planning.
- **Conflicts.** Only cells empty at the start of a step can receive a move. If several attendees request the same cell, the lowest attendee ID moves and the others wait. This rule can favour lower IDs and create artificial delays.
- **Arrival.** Record the first step on which an attendee reaches the destination and remove them from the active crowd. Count each attendee once.
- **Repeatability.** Use the seed to assign distinct starting positions. Reuse the exact positions and IDs for B. Changing the seed or count starts a new comparison.
- **Limits.** All attendees start together, move at the same speed and share one goal. The model excludes shopping behaviour, social groups, emergency behaviour and physical contact forces.

## 5. What the results mean

| Measure | Calculation | Display rule |
| --- | --- | --- |
| Arrivals | Number reaching the destination by the end | Show the count alongside total attendees. |
| Unfinished | Total attendees minus arrivals | Keep visible even when zero. |
| Mean travel time | Sum of arrival times divided by arrivals | Use simulated seconds. Show “No arrivals” if nobody finished. |
| Cell occupancy | Add 0.5 attendee-seconds to each occupied cell at the start of every step | Use the larger peak across both runs as the shared colour maximum. |
| Change | Result B minus result A | Show signed differences in the original units. Omit the time difference if either mean is unavailable. |

**Interpretation matters.** A lower mean can occur when fewer people finish. If arrival counts differ, flag that the means cover different groups. A bright cell can indicate a busy route or a long wait. The heatmap alone cannot distinguish the two.

## 6. Tests and performance

| Test | Expected outcome |
| --- | --- |
| One attendee, straight route four cells away | Arrives after four moves, or 2.0 simulated seconds. |
| One attendee, four-cell route with its midpoint blocked and space above | A six-move detour takes 3.0 simulated seconds. |
| Two attendees request the same empty cell | Exactly one moves. The other remains in place. |
| Solid wall separates the start from the destination | Validation identifies the unreachable area before the run begins. |
| One arrival at 10 seconds, one at 20 seconds and one unfinished | Show 2 of 3 arrivals, 1 unfinished and a 15-second mean. |
| Run the same layout twice with the same seed and engine build | Positions at each step, arrival times and heatmap values match. |
| Import an invalid file during comparison | Both existing layouts and their results remain available. |

**Provisional performance target.** Aim for at least 30 frames per second on average during the 100-attendee example. Measure three runs at normal playback speed. Record the browser, hardware, build and per-run averages. Report engine step time separately from browser frame rate. Publish measured results even if the target is missed.

**Usability check.** Ask a first-time tester to move the stand, compare two runs and explain the arrival counts without guidance. Record where they hesitate and fix any issue that prevents completion.

## 7. Delivery order

| Milestone | Working result | Requirements |
| --- | --- | --- |
| 1. Engine | A command-line program routes one attendee around a barrier and reports the exact journey time. | V04, V05, V07 |
| 2. Crowd | The engine handles 100 attendees, resolves conflicts and reproduces results from a seed. | V03, V05, V07 |
| 3. Interactive map | A visitor can load the example, edit the stand and watch a run in the browser. | V01–V06 |
| 4. Comparison | A visitor can compare two runs, inspect the heatmaps and reload a saved scenario. | V07–V10 |

### Implementation direction

Start with the README’s C++20 engine and test it independently. Use React, TypeScript and Canvas for the editor and playback. A small FastAPI endpoint can run the engine and return the recorded steps. The browser can play those steps locally, so pause and reset need no server connection. Label this as playback of a computed run.

### Deferred features

The README describes the longer-term product. Revisit WebSockets for live control, PostgreSQL for saved histories and 3D rendering after the comparison works. Multiple destinations, vendor queues, advanced collision models, user accounts and distributed analytics are outside this release.

## 8. Release checklist

- [ ] All ten acceptance checks pass on a clean checkout using the documented setup.
- [ ] Automated tests cover routing, conflicts, termination, repeatability and metric calculations.
- [ ] The repository includes the example layouts, seed, benchmark method and measured results.
- [ ] A short screen recording shows the first run, the stand moving and the comparison.
- [ ] The README distinguishes shipped features from future plans and explains the model’s limitations.
