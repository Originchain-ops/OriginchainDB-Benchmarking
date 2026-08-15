# Hybrid Benchmark: Extended LDBC SNB

## Selection

Use scale factor 0.1 of the
[LDBC Social Network Benchmark (SNB)](https://ldbcouncil.org/benchmarks/snb/)
as the base dataset.

- Benchmark overview: [LDBC SNB](https://ldbcouncil.org/benchmarks/snb/)
- Dataset catalog: [LDBC SNB datasets](https://ldbcouncil.org/benchmarks/snb/datasets/)
- Initial dataset: [SNB Interactive SF0.1 CSV](https://datasets.ldbcouncil.org/snb-interactive-v1/social_network-sf0.1-CsvBasic-LongDateFormatter.tar.zst)
- Data generator: [LDBC SNB Datagen](https://github.com/ldbc/ldbc_snb_datagen_spark)
- Benchmark specification: [LDBC SNB specification](https://arxiv.org/abs/2001.02299)

LDBC SNB provides people, forums, posts, comments, tags, places, organizations,
and their relationships. It supplies relational fields, graph structure, and
natural text in one coherent social-network dataset.

## OriginChain Extension

Planned namespace: `bench_hybrid_snb`.

The original LDBC SNB is a graph benchmark, not a five-modality benchmark. This
suite will preserve the source data and add two deterministic projections:

- Full-text indexes over post and comment content
- Vector embeddings generated from the same post and comment content with one
  pinned embedding model and version

Natural-language questions will be derived from a fixed subset of LDBC queries
whose expected results can be generated before the timed run.

## Planned Query Mix

The final mix will include:

- SQL filters, joins, and aggregates over people and messages
- Graph neighborhood and path queries
- Vector similarity over message embeddings
- Full-text search over message content
- Natural-language forms of selected deterministic queries
- Concurrent updates followed by reads through multiple query shapes

## What It Measures

- Per-shape throughput and latency while all shapes share one dataset
- Mixed-workload throughput and latency
- Quality metrics for vector and full-text retrieval
- Natural-language execution accuracy
- Visibility and consistency after cross-shape updates
- Error and rate-limit behavior under mixed concurrency

Results will be labelled `LDBC-SNB-derived hybrid workload`, not official LDBC
SNB results. There is no broadly accepted benchmark that combines all five
OriginChain query shapes, so the workload definition, mix, embeddings, and
expected outputs must be versioned in this repository.
