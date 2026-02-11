# Sparse Erdos-Renyi DAGs - Interactive Visual Explainer

An interactive web visualization that explains **Sparse Erdos-Renyi Directed Acyclic Graphs** through hands-on exploration.

## Live Demo

[View the interactive explainer](https://YOUR-USERNAME.github.io/erdos-renyi-dag/)

*(Replace YOUR-USERNAME with your GitHub username)*

## What's Inside

This single-page app breaks down a seemingly complex concept into four simple building blocks:

- **Erdos-Renyi model** - the simplest random graph: each edge exists with probability *p*
- **Sparse** - low *p* means few edges, creating a loosely connected network
- **Directed** - edges are one-way arrows
- **Acyclic (DAG)** - no cycles, things only flow forward

## Features

- **Interactive DAG generator** - adjust nodes (5-25) and edge probability, generate new random graphs in real time
- **Hover exploration** - hover over any node to highlight its incoming and outgoing connections
- **Longest path detection** - the longest directed path is computed and highlighted in blue
- **Sparse vs Dense comparison** - side-by-side visualization showing p=0.10 vs p=0.70
- **Live stats** - node count, edge count, density, and longest path length

## Tech

Pure HTML/CSS/JavaScript - no frameworks, no dependencies. Rendering is done with the Canvas API.

## Why This Matters

Random DAGs model real-world dependency structures in:

- Industrial process scheduling and IoT pipelines
- Bayesian networks and causal inference
- Software package dependency analysis
- Critical path estimation in project management

## Author

Built by **Diego** - Senior Data Scientist working on industrial IoT data pipelines.

## License

MIT
