# OriginChainDB Benchmarking

This repository will benchmark each OriginChain query shape independently and
then exercise them together in a hybrid workload. Implementations will use
Python and the OriginChain Python SDK where the SDK exposes the required
operation.

## Suites

| Directory | Query shape | Selected benchmark or dataset |
| --- | --- | --- |
| [`sql/`](sql/) | Row and SQL operations | YCSB Core Workloads |
| [`vector/`](vector/) | Approximate nearest-neighbor search | ANN-Benchmarks SIFT1M |
| [`fts/`](fts/) | Full-text retrieval | BEIR SciFact |
| [`graph/`](graph/) | Graph algorithms | LDBC Graphalytics on wiki-Talk |
| [`nl/`](nl/) | Natural-language database queries | BIRD Mini-Dev, financial database |
| [`hybrid/`](hybrid/) | Mixed SQL, graph, vector, FTS, and NL | Extended LDBC SNB SF0.1 |

Each suite owns its schema, loader, runner, and results. There is no shared
code package initially. We can extract common code later if duplication makes
that worthwhile.

## Namespace Plan

Each suite uses an isolated namespace in the same OriginChain instance:

```text
bench_sql_ycsb
bench_vector_sift
bench_fts_scifact
bench_graph_wikitalk
bench_nl_bird_financial
bench_hybrid_snb
```

The namespace names are provisional until implementation confirms the naming
rules supported by the target instance.

## Reporting Principle

Adapted workloads must be labelled as adapted or compatible runs rather than
official benchmark results. Every result should include the dataset version,
OriginChain configuration and version, client location, concurrency, runtime,
rate limits, and errors.
