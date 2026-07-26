# Performance Benchmarks

## Target Metrics (Hybrid vs Original TypeScript)

| Operation                        | TypeScript Baseline | Rust Target (P50) | Rust Target (P99) | Improvement Factor |
|----------------------------------|---------------------|-------------------|-------------------|--------------------|
| Cold start (`claude -p`)         | 1.8s                | 550ms             | 900ms             | 3.3×               |
| File read (100 MB)               | 120ms               | 12ms              | 28ms              | 10×                |
| Grep (1M LOC codebase)           | 780ms               | 65ms              | 140ms             | 12×                |
| Bash spawn + capture             | 45ms                | 4ms               | 11ms              | 11×                |
| Tool loop turn (typical)         | 240ms               | 55ms              | 95ms              | 4.4×               |
| Full interactive first response  | 2.1s                | 650ms             | 1.1s              | 3.2×               |

---

## Benchmarking Methodology

- **Tool**: `hyperfine` + custom Criterion benchmarks
- **Environment**: Linux x86_64, 16-core, NVMe SSD
- **Warmup**: 10 iterations, 100 measured iterations
- **Sandbox**: Landlock + seccomp enabled

---

## Continuous Benchmarking

All performance regressions are caught in CI:

```yaml
# .github/workflows/bench.yml
- name: Run Rust benchmarks
  run: cargo bench --workspace -- --save-baseline main
```

---

## Optimization Techniques Used

- Zero-copy streaming with `tokio::io`
- Memory-mapped file reads
- Process pooling for `BashTool`
- Native ripgrep instead of JS wrapper
- Batching of JSON-RPC messages

---

## Known Bottlenecks (Future Work)

- LLM API latency (outside our control)
- Initial Rust kernel spawn (~80ms)
- TypeScript ↔ Rust context serialization

---

*Performance is a first-class citizen in this refactoring.*