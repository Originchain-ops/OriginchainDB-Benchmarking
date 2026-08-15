# Vector Benchmark: ANN-Benchmarks SIFT1M

## Selection

Use the SIFT1M dataset and protocol from
[ANN-Benchmarks](https://github.com/erikbern/ann-benchmarks).

- Benchmark source: [ANN-Benchmarks](https://github.com/erikbern/ann-benchmarks)
- Dataset origin: [Texmex SIFT datasets](http://corpus-texmex.irisa.fr/)
- Prepared dataset: [sift-128-euclidean.hdf5](http://ann-benchmarks.com/sift-128-euclidean.hdf5)
- Benchmark paper: [ANN-Benchmarks](https://arxiv.org/abs/1807.05614)

The prepared dataset contains 1,000,000 training vectors, 10,000 query vectors,
and exact top-100 neighbors. Each vector has 128 dimensions and uses Euclidean
distance.

## OriginChain Scope

Planned namespace: `bench_vector_sift`.

Load the training vectors into OriginChain and query the fixed test vectors
through the Python SDK. Sweep the OriginChain search-quality or index parameters
that are exposed by the service rather than reporting one arbitrarily selected
configuration.

## What It Measures

- Recall@10 against the supplied exact neighbors
- Queries per second
- p50, p95, and p99 query latency
- Index/load time and storage footprint
- Recall versus throughput frontier

The primary run uses all one million vectors. A 100,000-vector subset may be
used during development but must be labelled as `SIFT100K`, not `SIFT1M`.

ANN-Benchmarks now describes itself as no longer actively maintained, but SIFT1M
remains useful here because OriginChain publishes results based on the same
benchmark family. A later suite may add the newer
[VIBE benchmark](https://github.com/vector-index-bench/vibe).
