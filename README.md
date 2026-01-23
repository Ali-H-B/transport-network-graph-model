# Transport Network Graph Modeling – London Underground

## Overview
This project models a selected section of the London Underground as a weighted graph using Python. Stations are represented as nodes, and connections between stations are represented as edges with associated distances.

The project was originally developed as part of academic coursework to demonstrate foundational programming and data-structure concepts, and has been prepared here for public presentation.

## Problem Context
Transport networks can be naturally represented as graphs, where nodes correspond to locations and edges correspond to connections between them. Representing real-world systems in this way allows for analysis of connectivity, structure, and potential optimisation problems.

kjhkjhkj
This project focuses on constructing and visualising such a graph for a subset of the London Underground network.

## Approach
- Each station is represented as a node
- Adjacent stations on the same Underground line are connected by edges
- Edge weights represent approximate distances between stations (in miles)
- Distances were estimated using average values obtained from Google Maps
- The graph is visualised to illustrate structure, connectivity, and relative layout

The graph is also checked for overall connectivity to ensure all stations are reachable.

## Technologies Used
- Python
- Jupyter Notebook (Google Colab compatible)
- NetworkX
- Matplotlib
- Github2

## Output
The notebook produces a visual representation of the transport network, showing stations as nodes and connections as weighted edges, with distances annotated between stations.

## Key Concepts Demonstrated
- Graph data structures
- Weighted edges
- Iterative graph construction
- Programmatic visualisation
- Basic network analysis (connectivity)

## Assumptions and Limitations
- Only a subset of the London Underground network is modeled
- Distances are approximate averages and not exact track lengths
- The visual layout prioritises readability over geographic accuracy
- The project is intended for conceptual demonstration rather than operational use

## Future Improvements
If revisiting or extending this project, potential enhancements include:
- Implementing shortest-path algorithms (e.g. Dijkstra’s algorithm)
- Journey optimisation between arbitrary stations
- Separating data definition from visualisation logic
- Scaling the model to include additional lines and stations
- Comparing different graph layout strategies

## Notes
This is an academic project designed to demonstrate foundational programming and modeling concepts rather than production-level optimisation or full network accuracy.
