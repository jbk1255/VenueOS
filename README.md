# VenueOS

An interactive venue planning and crowd simulation platform designed to
model attendee behaviour, visualise crowd movement and evaluate venue
layouts through computational simulation.

**Project Status:** Early Development

## Overview

VenueOS is an independent software engineering project that explores
agent-based crowd simulation, graph algorithms, spatial optimisation
and real-time data visualisation.

The platform aims to provide event organisers with an interactive
environment to design virtual venues, configure event scenarios and
analyse how attendees interact with their surroundings.

Potential applications include concerts, music festivals, sporting
events, exhibitions and other large-scale public gatherings.

## Motivation

Large-scale events involve complex interactions between venue layouts,
attendee movement, infrastructure placement and resource availability.

Decisions such as the placement of entrances, merchandise stalls,
food vendors and seating areas can significantly influence attendee
experiences and operational efficiency.

VenueOS aims to explore these interactions through configurable
simulations, allowing users to experiment with alternative venue
configurations and observe their simulated outcomes.

## Planned Features

### Venue Editor

- Interactive 2D venue layout editor
- Configurable venue dimensions and boundaries
- Drag-and-drop infrastructure placement
- Custom entrances, exits and restricted areas
- Configurable stages, seating areas and vendor locations
- Venue configuration import and export

### Crowd Simulation Engine

- Custom simulation engine developed in C++
- Agent-based attendee modelling
- Graph-based pathfinding algorithms
- Dynamic obstacle avoidance
- Collision avoidance between attendees
- Spatial partitioning for efficient neighbour detection
- Configurable attendee behaviour and movement preferences
- Queue formation and service modelling

### Real-Time Visualisation

- Live attendee movement visualisation
- Simulation playback controls
- Adjustable simulation speed
- Crowd density heatmaps
- Dynamic congestion visualisation

### Analytics

- Attendee movement statistics
- Average queue and waiting times
- Venue utilisation metrics
- Congestion identification
- Historical simulation results
- Comparative scenario analysis

## Planned Technology Stack

| Component | Technology |
|-----------|------------|
| Simulation Engine | C++20 |
| Build System | CMake |
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| 2D Visualisation | HTML Canvas |
| 3D Visualisation | Three.js |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Real-Time Communication | WebSockets |
| Testing | GoogleTest, Pytest, Vitest |
| Containerisation | Docker |
| CI/CD | GitHub Actions |

## Proposed System Architecture

```mermaid
flowchart TD
    A[React and TypeScript Frontend]
    B[FastAPI Backend]
    C[C++ Simulation Engine]
    D[(PostgreSQL)]
    E[Analytics Processing]

    A <-->|REST API and WebSockets| B
    B <-->|Simulation Commands and Results| C
    B <--> D
    C --> E
    E --> D
```

The system is designed around a modular architecture that separates
simulation computation, application logic, data persistence and
visualisation.

The simulation engine will operate independently of the user interface,
allowing simulation algorithms to be developed, tested and benchmarked
in isolation.

## Core Algorithms and Concepts

The project intends to explore the following algorithms and
computer science concepts.

- A* pathfinding
- Dijkstra's shortest path algorithm
- Flow field pathfinding
- Spatial partitioning
- Agent-based modelling
- Collision detection and avoidance
- Fixed-timestep simulation
- Multithreading and concurrent processing
- Real-time client-server communication
- Computational complexity and performance optimisation

## Development Roadmap

### Phase 1 — Simulation Foundations

- [ ] Configure C++ development environment and build system
- [ ] Implement venue representation
- [ ] Implement attendee representation
- [ ] Implement coordinate and movement systems
- [ ] Develop fixed-timestep simulation loop
- [ ] Establish automated unit testing

### Phase 2 — Navigation and Crowd Behaviour

- [ ] Implement A* pathfinding
- [ ] Implement obstacle avoidance
- [ ] Implement multi-agent simulation
- [ ] Implement collision avoidance
- [ ] Introduce spatial partitioning
- [ ] Benchmark simulation performance

### Phase 3 — Interactive Visualisation

- [ ] Establish React and TypeScript frontend
- [ ] Develop interactive 2D venue editor
- [ ] Implement attendee movement rendering
- [ ] Introduce simulation playback controls
- [ ] Implement crowd density heatmaps

### Phase 4 — Full-Stack Integration

- [ ] Develop FastAPI backend
- [ ] Design PostgreSQL database schema
- [ ] Integrate simulation engine with backend
- [ ] Establish WebSocket communication
- [ ] Implement venue and simulation persistence

### Phase 5 — Analytics and Optimisation

- [ ] Implement queue modelling
- [ ] Develop simulation analytics dashboard
- [ ] Implement scenario comparison
- [ ] Optimise simulation performance
- [ ] Conduct scalability and integration testing

### Phase 6 — Advanced Features and Deployment

- [ ] Introduce 3D venue visualisation
- [ ] Implement advanced attendee behaviour
- [ ] Containerise application components
- [ ] Establish automated deployment workflows
- [ ] Deploy a publicly accessible demonstration

## Getting Started

VenueOS is currently in the early stages of development.

Build instructions, installation requirements and example simulation
scenarios will be provided as the initial implementation becomes
available.

## Limitations

VenueOS is an experimental simulation platform. Its models and outputs
have not been validated for operational crowd management, emergency
planning or safety-critical decision-making.

## Author

**John Kollannur**

- GitHub: [@jbk1255](https://github.com/jbk1255)

## Licence

This project is licensed under the MIT Licence.
See the [LICENSE](LICENSE) file for details.
