Student: Pema RASOANAIVO\
Group: 4IRC 

# ocaml-maxflow-project

This project implements the **Ford–Fulkerson algorithm** in OCaml. I built it for my 4IR coursework to compute a maximum flow through a directed network and visualize the result with Graphviz.

## what's a maximum flow? 🌊

Imagine a network of one-way pipes. Each pipe has a **capacity**, and every intermediate junction must send out as much flow as it receives. The goal is to send as much flow as possible from a chosen **source** to a chosen **sink**.

![Example input network with edge capacities](graphs/graph1.svg)

The example above starts at node **0** and ends at node **5**. The numbers on the arrows are the input capacities.

## project content 📚

- **Graph input** — read a directed graph from a text file and interpret each edge label as an integer capacity.
- **Residual graph** — track how much additional flow can still travel along each edge. Reverse edges let the algorithm undo part of an earlier routing choice.
- **Ford–Fulkerson** — use depth-first search to find an **augmenting path**, then send as much additional flow along that path as its tightest edge allows. Repeat until no such path remains. [Algorithm source](src/fordfulk.ml)
- **Result export** — write a Graphviz DOT file with a `flow/capacity` label on each original edge. For example, `3/8` means the edge carries 3 units out of a capacity of 8. [Input and export source](src/gfile.ml)

#### ▶️ how to run?

From the repository root, build the executable and run it on the first [example graph](graphs/graph1.txt):

```sh
dune build src/ftest.exe
dune exec ./src/ftest.exe -- graphs/graph1.txt 0 5 result.dot
```

The arguments are the **input graph**, **source node ID**, **sink node ID**, and **output file**. The result is written to `result.dot`. To render it as an image:

```sh
dot -Tsvg result.dot -o result.svg
```

The repository also includes a `make demo` shortcut that runs the same example and prints the DOT output in the terminal.

#### 📝 input format

Each node line gives its coordinates and ID. Each edge line gives its source, destination, edge ID, and capacity.

```text
n 20 300 0
n 200 200 2
e 0 2 0 8
```

Here, the edge from node **0** to node **2** has a capacity of **8**. Use distinct source and sink IDs and nonnegative integer capacities. For custom inputs, use at most one edge per unordered pair of vertices. The solver uses the reverse direction to track residual flow.

## technologies used ⚙️

| Tool | Role |
| --- | --- |
| OCaml | Graph representation, file handling, and the max-flow algorithm |
| Dune | Build and run the executable |
| Graphviz | Optional rendering of the DOT result as an SVG |
| GNU Make | Optional build and demo shortcuts |

The repository's [GitHub Actions workflow](.github/workflows/workflow.yml) uses **OCaml 4.14.0** on Ubuntu.
