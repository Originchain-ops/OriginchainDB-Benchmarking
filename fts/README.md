# Full-Text Benchmark: BEIR SciFact

## Selection

Use the SciFact split distributed by the
[BEIR information-retrieval benchmark](https://github.com/beir-cellar/beir).

- Benchmark source: [BEIR](https://github.com/beir-cellar/beir)
- Dataset page: [SciFact](https://github.com/allenai/scifact)
- Prepared download: [scifact.zip](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/scifact.zip)
- Benchmark paper: [BEIR](https://arxiv.org/abs/2104.08663)

SciFact contains approximately 5,000 scientific documents and 300 test queries
with relevance judgments. Its small size makes it suitable for validating the
loader, BM25 behavior, and evaluator before moving to a larger BEIR dataset.

## OriginChain Scope

Planned namespace: `bench_fts_scifact`.

Index each corpus document using OriginChain FTS and execute the standard test
queries through the Python SDK. The initial run uses BM25 mode and preserves the
BEIR query and relevance files unchanged.

## What It Measures

- NDCG@10 as the primary quality metric
- Recall@10 and Recall@100
- Mean reciprocal rank
- Indexing throughput
- p50, p95, and p99 query latency
- Queries per second under concurrency

Quality and performance will be reported separately. Query preprocessing,
language analyzer settings, and BM25 parameters must be recorded because they
can materially change quality.

After SciFact is stable, FiQA is the preferred next dataset because its 57,000
documents provide a more meaningful performance run while remaining manageable.
