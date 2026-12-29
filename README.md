# erasure

English | [简体中文](README.zh-CN.md)

Pure-Lin zero-GC SIMD `GF(2^8)` Reed-Solomon (`k + m`) erasure coding and low-latency packet-level forward error correction (FEC) library. Zero external dependencies, compatible with native (`x86_64` / `aarch64`), `wasm32-wasi`, `js-none`, and `--bare` targets.

> **Security Warning:** `gf256` uses precomputed `.rodata` lookup tables and nibble-split `U8x16.Shuffle` (`TBL`/`PSHUFB`) tables that are **not constant-time**. This library is strictly for public erasure-coded data streams and FEC packets. **Never** use it with cryptographic keys or secret values.

## Features

- **`GF(2^8)` Kernel (`src/gf256.lin`, `@file:NoGC`)**:
  - Standard irreducible polynomial `0x11D` (`x^8 + x^4 + x^3 + x^2 + 1`, primitive generator `2`).
  - Precomputed `.rodata` `GF_EXP` (512B), `GF_LOG` (256B), `GF_INV` (256B), and 16-byte nibble multiplication tables (`GF_MUL_LO_TABLES` / `GF_MUL_HI_TABLES`).
  - Hardware-vectorized `MulSlice` and `MulAddSlice` via `core.simd.U8x16.Shuffle` (`TBL` on ARM64, `PSHUFB` on x86_64) plus `U64` word-level `XorSlice`, with overflow-safe subtraction bounds (`n - i >= 32`, `n - i >= 16`, `n - i >= 8`).
  - Portable pure-Lin scalar fallbacks for `wasm32`, `js-none`, and `--bare`.
- **Systematic Cauchy Reed-Solomon (`src/rs.lin` `@file:NoGC` + `src/rs_gc.lin`)**:
  - Supports any `1 <= dataShards`, `1 <= parityShards`, `dataShards + parityShards <= 255`.
  - Cauchy parity matrix `C[p][d] = 1 / (p ^ (m + d))` guarantees every `k × k` submatrix of `[I_k ; C]` is invertible over `GF(2^8)`.
  - Zero-allocation L1-cache-blocked (4KB chunk) `Encode`, `Verify`, and stack-matrix `Reconstruct` (`dataShards <= 32`; heap fallback up to `254`).
  - Standalone `@NoGC` helpers (`BuildCauchyMatrixInto`, `InvertMatrixGf256`, `EncodeParityRows`, `VerifyParityRows`, `ReconstructStack`) compile cleanly under `--bare` (`riscv32-none`, etc.).
- **Packet-Level Streaming FEC (`src/fec.lin` `@file:NoGC` + `src/fec_gc.lin`)**:
  - Fixed 8-byte big-endian wire header:
    - Byte `0`: `magic` (`0xE5` XOR FEC, `0xE6` RS FEC)
    - Bytes `1..3`: `groupId` (`U16` BE)
    - Byte `3`: `index` (`0 .. totalData + totalParity - 1`)
    - Byte `4`: `totalData` (`1 .. 254`)
    - Byte `5`: `totalParity` (`1 .. 254`)
    - Bytes `6..8`: `origLen` (`U16` BE, `0 .. 65507`)
  - Parity packets carry a 2-byte length-parity prefix to restore **exact** original lengths for variable-length packet groups (including 0-byte packets).
  - `XorFecEncode` / `XorFecEncodeParityInto` / `XorFecRecover`: zero-matrix-overhead single-packet loss recovery.
  - `RsPacketFecEncode` / `RsPacketFecRecover`: multi-packet burst loss recovery (e.g., 15%–30% loss).

## Usage

```lin
import erasure

fun Example() {
	let enc = match erasure.RsEncoder.New(4, 2) {
		.Ok(e) => e
		.Err(err) => panic err.message
	}
	// Provide 6 equal-length Slice[U8] shards (4 data + 2 parity).
	// enc.Encode(shards)
	// enc.Verify(shards)
	// enc.Reconstruct(shards, presentMask)
}
```

## Benchmarks

Measured with `lin bench --samples 5 .` on `aarch64-macos` (`lin 0.22.0-dev`, throughput counted over `dataShards * shardSize` input bytes):

| Benchmark | Median | +/- | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchEncode_4_2_64KB` | `23.3 us` | `0.7%` | `10.48 GB/s` | `0 B` | `0` |
| `BenchEncode_10_4_64KB` | `117.2 us` | `0.5%` | `5.21 GB/s` | `0 B` | `0` |
| `BenchReconstruct_10_4_4Lost_64KB` | `120.9 us` | `0.3%` | `5.05 GB/s` | `0 B` | `0` |
| `BenchXorFec_1KB` | `1.1 us` | `0.7%` | `6.79 GB/s` | `0 B` | `0` |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
