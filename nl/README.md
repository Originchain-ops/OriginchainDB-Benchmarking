# Natural-Language Benchmark: BIRD Mini-Dev

## Selection

Use the `financial` database from
[BIRD-SQL Mini-Dev](https://github.com/bird-bench/mini_dev), a benchmark for
database-grounded natural-language-to-SQL evaluation.

- Benchmark site: [BIRD](https://bird-bench.github.io/)
- Mini-Dev source: [bird-bench/mini_dev](https://github.com/bird-bench/mini_dev)
- Dataset download: [BIRD Mini-Dev package](https://bird-bench.oss-cn-beijing.aliyuncs.com/minidev.zip)
- Hugging Face dataset: [birdsql/bird_mini_dev](https://huggingface.co/datasets/birdsql/bird_mini_dev)
- Benchmark paper: [BIRD-SQL](https://arxiv.org/abs/2305.03111)

The `financial` database contributes 32 natural-language questions in Mini-Dev.
Starting with one database keeps the OriginChain schema in one namespace and
makes failures attributable to a known SQL compatibility boundary.

## OriginChain Scope

Planned namespace: `bench_nl_bird_financial`.

Import the financial database into OriginChain, submit each natural-language
question through the Python SDK's natural-language query method, and compare the
returned rows with the result of the BIRD reference query.

Before scoring, classify each reference query as:

- Supported unchanged by OriginChain SQL
- Supported after a documented dialect-only rewrite
- Unsupported because required semantics are unavailable

The primary score covers the compatible subset and must always include the
coverage ratio. Excluding unsupported questions without reporting coverage
would inflate accuracy.

## What It Measures

- Execution accuracy
- Soft F1 over result rows
- Compatible-question coverage
- Planning and end-to-end latency
- Cold-plan versus cached-plan latency
- Error and invalid-plan rate

This evaluates OriginChain's natural-language database interface, not the
quality of a standalone text-to-SQL model. Model/provider, prompt settings,
schema hints, and cache state must be fixed and reported.
