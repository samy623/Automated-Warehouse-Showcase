# Automated warehouse

*[Version française](https://github.com/samy623/Entrepot-Automatique-Showcase)*

C++ simulation of a fleet of autonomous robots moving through a dynamic warehouse. Project built for a course at Université Laval.

> The source code was written in an academic setting and stays private. This repository presents the problem, the approach and the concepts applied.

## The problem

Several robots must move through a warehouse to carry out their tasks. Each robot must find the shortest route between its position and its destination.

## The approach

```mermaid
flowchart LR
  P[Warehouse layout] --> G[Graph: intersections and aisles]
  G --> D[Dijkstra from the robot's position]
  D --> T[Shortest route]
```

- The warehouse is modelled as a **graph**: waypoints are vertices and aisles are weighted edges.
- Routes are computed with **Dijkstra's algorithm**.

## C++ concepts applied

- **STL** containers and algorithms.
- Memory management with **smart pointers**.
- Object-oriented design to separate the warehouse, the robots and the simulation.

## Technologies

C++, STL.

---

Samy Mouchrek · [Portfolio](https://samy623.github.io) · [LinkedIn](https://www.linkedin.com/in/samymouchrek/)
