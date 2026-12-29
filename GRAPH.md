# Learn with GenAI / Public case / Boundary graph

![Rules with normal and negative branches](docs/assets/boundary-matrix-graph.svg)

[SVG](docs/assets/boundary-matrix-graph.svg) · [Editable Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas) · [Graph data](docs/graph-scenarios.json)

Green identifies normal scenarios and pink identifies negative scenarios. Colors do not mean pass or fail. Thin links group related catalog entries and do not indicate execution order.

Dashed, hollow branches are PLANNED. Solid branches link to existing public summaries, demo source or a recorded trace. They do not claim a fresh execution.

This public graph uses only information already present in the case README. Full MatrixBound code, private matrices and internal automation remain excluded.

## Rule entries

### RESOURCE-CLEANUP

Release connections and workers after completion or failure.

The public case describes nine regression tests evaluating a local cleanup change.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Request completes normally. | Connections and workers are released. | PLANNED |
| negative | Request fails. | Resources are released. The public summary reports resources left open in the original app. | PUBLIC SUMMARY |

[Source](https://github.com/Ste5anSec/genai-lifecycle-demo/blob/f8162a0fb89a2392cdb35776010396c5ec2fd320/README.md)
