# VenueOS | Software architecture

**Proposed design · MVP · 31 December 2026**  
Companion to the [product requirements](requirements.md) · V01–V10

## 1. Design at a glance

VenueOS compares two concert-floor layouts using the same crowd. The C++ engine computes one complete run at a time. FastAPI passes the results to the browser, where the user can pause playback, move a merchandise stand and compare both runs without losing the original.

The key design decision is to **separate simulation time from playback time**. A slow browser can skip drawing a frame without changing who wins a contested cell or how long a journey takes.

```mermaid
flowchart TD
    Editor[React layout editor] -->|Scenario| API[FastAPI]
    API -->|JSON on stdin| Engine[C++ executable]
    Engine -->|Result on stdout| API
    API -->|Completed run| Store[Browser state for A and B]
    Store --> Canvas[Canvas playback]
    Store --> Compare[Heatmaps and comparison]
    Editor <-->|Import and export| File[Local JSON file]
```

| Boundary | Owns | Does not own |
| --- | --- | --- |
| React, TypeScript and Canvas | Editor, request state, playback clock, file import and export, comparison | Routing or movement decisions |
| Python and FastAPI | Request shape, process limits, translating failures to HTTP responses | Simulation rules or saved sessions |
| C++20 and CMake | Geometry validation, route selection, movement, arrival times and occupancy | Network connections or rendering |

A browser refresh clears the working session. Users can export each scenario and rerun it later. The MVP stores no accounts or run history on the server.

## 2. One run, end to end

```mermaid
sequenceDiagram
    actor User
    participant UI as React
    participant API as FastAPI
    participant Engine as C++
    User->>UI: Run A
    UI->>API: POST /api/v1/simulations
    API->>Engine: Send scenario and close stdin
    Engine->>Engine: Validate grid and compute routes
    alt Invalid layout
        Engine-->>API: Domain error
        API-->>UI: 422 with affected object or cell
        UI-->>User: Highlight issue and retain edits
    else Valid layout
        Engine->>Engine: Simulate up to 600 steps
        Engine-->>API: Frames and metrics
        API-->>UI: 200 with completed run
        UI-->>User: Play locally and enable comparison
    end
```

**Run A** stores an immutable copy of its inputs and result. **Try another layout** copies A’s geometry into a separate B draft. Only obstacles can change within a comparison. An edit invalidates B’s old result. Changing the crowd size or seed starts a new experiment after confirmation.

**Run B** uses the same model version, seed, attendee count and fixed map features. Check that frame zero matches A exactly before showing differences. If engine builds differ, ask the user to rerun A.

## 3. Engine design

Build a small library named `venueos_core` and link it into a command-line executable and a test binary. Keep JSON parsing in the executable. The first engine test should run without Python, a browser or a web server.

| C++ component | Responsibility |
| --- | --- |
| `Scenario` and `Rect` | Hold typed inputs. Expand the selected map template into fixed features and editable obstacles. |
| `Grid` | Convert coordinates to cell indices, reject overlaps and enumerate walkable neighbours. |
| `DistanceField` | Calculate the shortest distance from each walkable cell to the destination strip. |
| `Agent` | Store a stable ID, current cell and optional arrival step. |
| `Simulation` | Own the grid, field and agents. Advance one step or run to completion. |
| `RunResult` | Store frames, occupancy counts, arrival steps and end reason. Derive summary metrics. |
| `main.cpp` | Read one request, invoke the library, write one response and exit. |

### Routing decision

Use **multi-source breadth-first search (BFS)** for the first release. Every attendee moves at equal cost towards the same destination strip. Put all destination cells in one queue at distance zero, then visit each walkable neighbour once. A cell left unvisited is unreachable.

For each agent, select the first neighbour with distance exactly one less than its current cell. Resolve ties in the order **east, north, south, west**. If the chosen cell is occupied, wait. This intentionally simple rule allows queues to form. A personal route search for every attendee would repeat much of the same work.

For a grid with V cells and E neighbour links, constructing the field costs O(V + E) time and O(V) space. Each agent checks at most four neighbours per step. Rebuild the field only when starting a new layout. Reconsider A* for individual destinations or Dijkstra’s algorithm for unequal movement costs.

### Deterministic update

Use integer steps throughout the engine. One step represents 0.5 simulated seconds. A run lasts at most 600 steps. Frame 0 contains the initial positions.

1. Mark every active cell as occupied. Add one occupancy tick to each of those cells.
2. Read positions from this snapshot. Each active agent proposes one downhill neighbour, ignoring other agents during route selection.
3. Reject proposals into cells occupied at the start. For each remaining target, accept only the lowest agent ID. This also applies to destination cells.
4. Apply accepted moves together. Record arrivals at the new step number and remove those agents. Others retain their positions.
5. Append the new frame. Stop when all agents arrive or the step limit is reached. If both occur together, report completion.

No swaps or double occupancy are possible under these rules. An agent cannot immediately enter a just-vacated cell. This introduces extra waiting, and the ID tie-break can favour some agents. Describe both limitations alongside published results.

## 4. Data contract

### Input

Use the same scenario object for local files, the HTTP body and the executable’s standard input. Version 1 fixes the stage, starting area and destination through the template. The obstacle array replaces the template’s editable objects in full.

```json
{
  "schemaVersion": 1,
  "template": "concert-floor-v1",
  "attendeeCount": 100,
  "seed": 42,
  "obstacles": [
    {"id": "upper", "x": 30, "y": 0, "width": 1, "height": 16},
    {"id": "lower", "x": 30, "y": 24, "width": 1, "height": 16},
    {"id": "stand", "x": 27, "y": 16, "width": 3, "height": 6}
  ]
}
```

Coordinates start at the top left. East increases x and south increases y. Cell index equals `60 * y + x`. A rectangle includes its origin and excludes the edges at `x + width` and `y + height`.

| Fixed feature | Inclusive cell coordinates |
| --- | --- |
| Floor | x = 0–59, y = 0–39 |
| Starting area | x = 2–11, y = 15–24 |
| Destination strip | x = 56, y = 16–23 |
| Blocked stage | x = 57–59, y = 14–25 |

Accept 1–100 attendees and a 32-bit unsigned integer seed. Choose distinct starting cells by shuffling the 100 row-major starting cells with a seeded C++ generator, taking the first N, then sorting by cell index before assigning IDs from zero. With 100 attendees, every starting cell is used and the seed has no effect. Record the engine build because shuffle implementations can vary.

Require unique object IDs, positive integer dimensions and in-bounds integer coordinates. Reject overlaps with other obstacles and fixed features. Reject a scenario if any selected starting cell cannot reach the strip. The engine enforces these rules even when run directly.

### Output

A successful simulation returns one JSON object. Array positions correspond to stable agent IDs or row-major cell indices.

| Field | Meaning |
| --- | --- |
| `schemaVersion`, `engineBuild` | Integer contract version and string build identifier |
| `stepSeconds`, `endReason` | 0.5 and either `all_arrived` or `time_limit` |
| `frames` | Initial frame plus one per step. Each frame contains N cell indices. Use null from an agent’s arrival onwards. |
| `arrivalSteps` | N integers or null for unfinished journeys |
| `occupancyTicks` | 2,400 non-negative integers, one per cell |
| `summary` | Object with `arrived`, `unfinished` and `meanTravelSeconds`. Use null for the mean when nobody arrives. |

At most 601 × 100 = 60,100 position entries are returned per run. This bound makes one JSON response a reasonable starting point. Measure actual response size and latency before adding streaming.

### Process and error handling

Run one fixed executable using an argument array without a shell. Send JSON over stdin, reserve stdout for JSON and route diagnostics to stderr. Use a bounded subprocess timeout, initially 10 wall-clock seconds. Kill and reap timed-out children. The 300-second simulated limit is independent of this timeout.

| Outcome | HTTP behaviour | Browser response |
| --- | --- | --- |
| Valid run, including simulated time limit | 200 | Store the result and begin playback. |
| Invalid request or engine validation exit 2 | 422 | Show the error and retain the draft. |
| Executable unavailable or busy | 503 | Offer retry without clearing A. |
| Process deadline exceeded | 504 | Explain that computation timed out. |
| Crash, unexpected exit or malformed output | 500 | Show a generic failure. Keep diagnostics in server logs. |

Normalise validation failures to a stable shape such as the following.

```json
{"code":"OVERLAP","message":"Stand overlaps the stage.","objectId":"stand","cell":[57,16]}
```

Use a single local API worker and admit one simulation at a time. Run blocking process work outside the event loop. For an import, parse into a temporary draft and call `POST /api/v1/validate` using the same executable with a fixed `--validate` flag. Only replace the current scenario after a 200 response and confirmation. A failed import leaves both runs intact.

## 5. Playback and comparison

- **Clock.** Use a browser animation callback and elapsed playback time to select the frame. Interpolate between adjacent occupied positions for smooth drawing. Display the last discrete frame’s arrival count. Never derive metrics from rendered pixels.
- **Controls.** Pause freezes the playback clock. Resume excludes paused time. Reset discards the active result and retains its draft. Resetting B preserves A. Resetting A clears the dependent comparison. Ignore late responses using a request ID.
- **Heatmaps.** Multiply ticks by 0.5 to display attendee-seconds. Use the larger peak across A and B for both legends. A selected cell displays its exact value. High occupancy can reflect repeated visits or waiting.
- **Comparison.** Compute B minus A using unrounded values. Show unfinished counts beside the means. Warn when completion counts differ. Display “No arrivals” for a missing mean and omit its difference.

## 6. Verification and delivery

### Reference experiment

Use the input above for A. For B, change only the stand’s y coordinate from 16 to 7. A small independent Python model produced the following reference values using the movement rules above. These are checks for the future C++ implementation, not measured application performance or real crowd predictions.

| Check | Layout A | Layout B |
| --- | ---: | ---: |
| Arrivals | 100 | 100 |
| Mean simulated travel time | 56.0 s | 29.0 s |
| Last arrival | 101.5 s | 41.5 s |

If the results differ, inspect neighbour ordering, initial IDs and whether agents enter newly vacated cells. Test the smaller cases first. Do not tune movement rules to reproduce a preferred outcome.

### Build sequence

| Milestone | Deliverable and exit test | PRD |
| --- | --- | --- |
| 1. C++ core | One agent takes four steps across an open grid and six around a midpoint obstacle. A solid wall returns a validation error. | V04, V05, V07 |
| 2. Crowd and CLI | Test contested cells, no swaps, time limits, zero arrivals and repeatability. Check both reference layouts. | V03–V05, V07 |
| 3. Browser and API | Load the example, edit obstacles, run the real binary and test pause, resume, reset and failed requests. | V01–V07 |
| 4. Comparison | Verify shared heatmap scale, matching starts, import round trips and recovery from invalid files. | V08–V10 |

Use CTest for engine tests, pytest for API integration and Vitest for browser state and metrics. Verify that total occupancy ticks equal the sum of arrival steps, counting the final step number for every unfinished agent. Each completed frame must have unique non-null positions.

For the 100-attendee example, record three playback trials at normal speed. Target 30 FPS on average. Publish browser, hardware, build, individual trial averages, engine computation time and response size. Report measured results separately from the provisional target.

### Repository layout

| Path | Contents |
| --- | --- |
| `engine/` | CMake build, public headers, implementation, CLI and tests |
| `shared/examples/` | Reference JSON layouts and invalid test cases reused across layers |
| `backend/` | FastAPI routes, typed request models, subprocess adapter and integration tests |
| `frontend/` | React editor, Canvas renderer, playback controls and comparison views |
| `docs/` | Product requirements, architecture and reproducible benchmark notes |

Start with the engine and example files. Add the other directories when their milestones begin. For local development, proxy browser requests under `/api` to FastAPI. For a later hosted demo, serve the browser build and API on one origin and package the compiled engine beside the API.

Keep databases, accounts, live WebSockets, 3D rendering and distributed processing outside this release. Revisit these decisions when a user needs persistent history, mid-run interaction or larger scenarios.

> VenueOS models a simplified movement experiment. It cannot establish safe capacity, real evacuation times or operational crowd safety.
