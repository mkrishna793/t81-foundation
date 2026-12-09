# Inference Comparison Benchmark Results

**Generated:** 2026-12-09  
**Commit:** `517264f1`  
**Runner:** ip-10-0-130-228 · 4 CPUs @ 3909 MHz  
**Build:** Release · `-O3 -march=native`

> Throughput in weight-elements/second (higher is better).  
> T81 ternary: weights in {-1, 0, +1} — multiply replaced by conditional ADD/SUB or skip.  
> NEON: same compute pattern, 4-wide SIMD (AArch64). Int8: 8-bit weights, scalar MUL.

## Dot Product

| N | FP32 | FP16-sim | Int8 | T81 Scalar | T81 NEON | NEON vs FP32 | NEON vs Int8 |
|---|------|----------|------|------------|----------|--------------|--------------|
| 64 | 3.66 Gops/s | 918.48 Mops/s | 9.87 Gops/s | 1.16 Gops/s | N/A | N/A | N/A |
| 256 | 2.65 Gops/s | 981.45 Mops/s | 10.13 Gops/s | 1.35 Gops/s | N/A | N/A | N/A |
| 1,024 | 2.06 Gops/s | 958.70 Mops/s | 10.20 Gops/s | 1.40 Gops/s | N/A | N/A | N/A |
| 4,096 | 1.96 Gops/s | 963.52 Mops/s | 10.24 Gops/s | 1.42 Gops/s | N/A | N/A | N/A |
| 16,384 | 1.93 Gops/s | 962.39 Mops/s | 10.24 Gops/s | 1.42 Gops/s | N/A | N/A | N/A |

## Matrix Multiply (1×N · N×N → 1×N)

| N | FP32 | FP16-sim | Int8 | T81 Scalar | T81 NEON | NEON vs FP32 | NEON vs Int8 |
|---|------|----------|------|------------|----------|--------------|--------------|
| 64 | 18.28 Gops/s | 4.06 Gops/s | 12.24 Gops/s | 3.37 Gops/s | N/A | N/A | N/A |
| 128 | 15.01 Gops/s | 4.21 Gops/s | 12.91 Gops/s | 3.41 Gops/s | N/A | N/A | N/A |
| 256 | 10.85 Gops/s | 4.30 Gops/s | 13.24 Gops/s | 3.43 Gops/s | N/A | N/A | N/A |
| 512 | 17.68 Gops/s | 4.32 Gops/s | 13.44 Gops/s | 3.24 Gops/s | N/A | N/A | N/A |

## Scaled Dot-Product Attention (head_dim=64)

| Seq len | FP32 | T81 Ternary | T81 vs FP32 |
|---------|------|-------------|-------------|
| 32 | 2.48 Gops/s | 1.14 Gops/s | **0.46×** |
| 64 | 2.44 Gops/s | 1.12 Gops/s | **0.46×** |
| 128 | 2.62 Gops/s | 1.15 Gops/s | **0.44×** |

## Transformer Layer Forward Pass (dim=256, heads=4, mlp=512)

| Seq len | FP32 (tok/s) | T81 Ternary (tok/s) | T81 vs FP32 |
|---------|-------------|---------------------|-------------|
| 32 | 17634 ops/s | 2404 ops/s | **0.14×** |
| 64 | 16772 ops/s | 2337 ops/s | **0.14×** |
| 128 | 14944 ops/s | 2286 ops/s | **0.15×** |

## Weight Loading — Memory Efficiency

| Weights | FP32 bytes | FP16 bytes | Int8 bytes | Ternary bytes | Ternary/FP32 |
|---------|------------|------------|------------|---------------|--------------|
| 1,024 | 4096 | 2048 | 1024 | 256 | 0.06× |
| 4,096 | 16384 | 8192 | 4096 | 1024 | 0.06× |
| 16,384 | 65536 | 32768 | 16384 | 4096 | 0.06× |
| 65,536 | 262144 | 131072 | 65536 | 16384 | 0.06× |

## Key Takeaways

- **NEON ternary dot product:** no-multiply 4-wide SIMD (vcgtq_f32 + vbslq_f32).
  Beats scalar FP32 at large N once working set exceeds L1 cache.
- **Int8** fills the quantization ladder between FP16 and ternary.
  SDOT/SMULL autovectorization gives very high throughput at small N.
- **Matmul:** FP32/int8 autovectorize to fused MACs; ternary NEON cmp+sel
  still trails. Next step: tiled inner loop to keep output row in registers.
- **Transformer layer:** end-to-end tokens/second through attention + SwiGLU MLP.
  Ternary weight projections (Q,K,V,O,gate,up,down) — no float multiply.
- **Memory:** ternary = 16× fewer bytes than FP32, 8× vs FP16, 4× vs Int8.
  A 7B model: FP32=28 GB, FP16=14 GB, Int8=7 GB, Ternary=1.75 GB.

## Methodology

- **FP32:** `float` multiply-accumulate via inner loop.
- **FP16-sim:** `uint16_t` weights promoted to `float` per element (no AVX-512 FP16 MACs).
- **Int8:** `int8_t` weights, scalar MUL to `int32` accumulator. Compiler autovectorizes.
- **T81 Ternary (scalar):** weights in {-1,0,+1}, branch to ADD/SUB/skip. No float multiply.
- **T81 Ternary (NEON):** same compute pattern, 4 elements/cycle via `vcgtq_f32` + `vbslq_f32`.
  No `vmulq_f32` — the ternary constraint eliminates all multiplies. AArch64 only.
- All benchmarks compiled with `-O3 -march=native`, mean of 2 repetitions.
- Results committed automatically by the `inference-bench` CI workflow.

For the VM packed-trit dispatch path see `BM_NativeWeightsExecution.cpp`.
