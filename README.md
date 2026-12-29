# Learn with GenAI — Case Study Demo

A public case study of resource cleanup after request failures.

## Boundary graph

![Boundary graph with normal and negative scenario branches](docs/assets/boundary-matrix-graph.svg)

[Open the graph and scenario notes](GRAPH.md) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Editable Canvas](docs/assets/boundary-matrix-graph.canvas)

Green = normal scenario. Pink = negative scenario. Dashed = planned. Colors indicate scenario type. Outcomes and their source are listed in the graph notes.

## What went wrong

The application should release its SQLite connections and workers when a request finishes or fails. After failures in the original application, some resources stayed open.


## What I verified

I compared the resource behavior before and after a local cleanup change. I used the same nine regression tests to evaluate the change in the test environment.

[MatrixBound Case Study Demos](https://github.com/Ste5anSec/MatrixBound-demo)
