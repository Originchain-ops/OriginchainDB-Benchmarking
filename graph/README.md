# Graph Benchmark: LDBC Graphalytics

## Selection

Use the [LDBC Graphalytics](https://ldbcouncil.org/benchmarks/graphalytics/)
protocol with the `wiki-Talk` directed graph.

- Benchmark overview: [LDBC Graphalytics](https://ldbcouncil.org/benchmarks/graphalytics/)
- Algorithms: [Graphalytics algorithms](https://ldbcouncil.org/benchmarks/graphalytics/algorithms/)
- Dataset catalog: [Graphalytics datasets](https://ldbcouncil.org/benchmarks/graphalytics/datasets/)
- Dataset download: [wiki-Talk.tar.zst](https://datasets.ldbcouncil.org/graphalytics/wiki-Talk.tar.zst)
- Benchmark specification: [Graphalytics specification](https://arxiv.org/pdf/2011.15028.pdf)

`wiki-Talk` contains approximately 2 million vertices and 5 million directed
edges. The Graphalytics package includes algorithm inputs and reference outputs.

## OriginChain Scope

Planned namespace: `bench_graph_wikitalk`.

Graphalytics defines six algorithms: BFS, PageRank, weakly connected
components, community detection by label propagation, local clustering
coefficient, and single-source shortest paths. We will run only algorithms for
which OriginChain provides equivalent semantics.

The expected initial overlap is:

- Breadth-first search
- PageRank
- Weakly connected components, subject to semantic verification
- Single-source shortest paths, mapped to the appropriate weighted or
  unweighted OriginChain operation

Unsupported algorithms remain documented as unsupported and are not replaced
with superficially similar algorithms.

## What It Measures

- Load time and graph storage footprint
- Algorithm wall-clock time
- Result correctness against Graphalytics reference outputs
- Traversal latency for multiple start vertices
- Throughput for concurrent interactive traversals

This is a Graphalytics-compatible subset, not an audited official Graphalytics
result, because it runs through a managed service and only the overlapping
algorithms are included.
