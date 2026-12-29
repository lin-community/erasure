# erasure

[English](README.md) | 简体中文

纯 Lin 零 GC SIMD `GF(2^8)` Reed-Solomon（`k + m`）纠删码与低延迟包级前向纠错（FEC）单库。零外部依赖，兼容原生（`x86_64` / `aarch64`）、`wasm32-wasi`、`js-none` 与 `--bare` 裸机目标。

> **安全警告：** `gf256` 使用预计算 `.rodata` 查找表与半字节拆分 `U8x16.Shuffle`（`TBL`/`PSHUFB`）查表加速，**并非常数时间实现**。本库仅用于公开纠删码数据流与 FEC 报文，**严禁**用于任何密码学密钥或秘密数据。

## 核心能力

- **`GF(2^8)` 有限域核（`src/gf256.lin`，`@file:NoGC`）**：
  - 标准不可约多项式 `0x11D`（`x^8 + x^4 + x^3 + x^2 + 1`，生成元 `2`）。
  - 预计算 `.rodata` 表：`GF_EXP`（512B）、`GF_LOG`（256B）、`GF_INV`（256B）以及半字节乘法表（`GF_MUL_LO_TABLES` / `GF_MUL_HI_TABLES`）。
  - `MulSlice` / `MulAddSlice` 在 ARM64 与 x86_64 上直接下沉至 `core.simd.U8x16.Shuffle`（`TBL` / `PSHUFB`），`XorSlice` 采用 `U64` 字级异或；全部指针循环严守无溢出减法边界（`n - i >= 32` / `16` / `8`）。
  - 在 `wasm32`、`js-none` 与 `--bare` 上提供纯 Lin 便携回退实现。
- **系统 Cauchy Reed-Solomon 纠删码（`src/rs.lin` `@file:NoGC` + `src/rs_gc.lin`）**：
  - 支持任意 `1 <= dataShards`、`1 <= parityShards`、`dataShards + parityShards <= 255`。
  - Cauchy 校验矩阵 `C[p][d] = 1 / (p ^ (m + d))` 保证 `[I_k ; C]` 的任意 `k × k` 子矩阵可逆（MDS 性质）。
  - 4KB 分块 L1 缓存友好 `Encode`、`Verify` 与栈矩阵零分配 `Reconstruct`（`dataShards <= 32`；更大 `k` 自动回退至堆矩阵求逆）。
  - 独立 `@NoGC` 接口（`BuildCauchyMatrixInto`、`InvertMatrixGf256`、`EncodeParityRows`、`VerifyParityRows`、`ReconstructStack`）支持 `--bare`（如 `riscv32-none`）零 GC 直接调用。
- **包级流式 FEC（`src/fec.lin` `@file:NoGC` + `src/fec_gc.lin`）**：
  - 定长 8 字节大端头部：`magic`（`0xE5` XOR / `0xE6` RS）、`groupId`（`U16`）、`index`（`U8`）、`totalData`（`U8`）、`totalParity`（`U8`）、`origLen`（`U16`，上限 `65507`）。
  - 校验包内置 2 字节长度异或/校验前缀，支持变长包组（含 0 字节空包）逐字节与精确长度还原。
  - `XorFecEncode` / `XorFecEncodeParityInto` / `XorFecRecover`：单包丢失零矩阵开销恢复。
  - `RsPacketFecEncode` / `RsPacketFecRecover`：多包突发丢包（如 15%–30% 丢包）精确还原。

## 基准测试

实测环境：`aarch64-macos`、`lin 0.22.0-dev`、`lin bench --samples 5 .`（吞吐率按输入数据字节数 `dataShards * shardSize` 计算）：

| 基准项 | 中位数 | +/- | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchEncode_4_2_64KB` | `23.3 us` | `0.7%` | `10.48 GB/s` | `0 B` | `0` |
| `BenchEncode_10_4_64KB` | `117.2 us` | `0.5%` | `5.21 GB/s` | `0 B` | `0` |
| `BenchReconstruct_10_4_4Lost_64KB` | `120.9 us` | `0.3%` | `5.05 GB/s` | `0 B` | `0` |
| `BenchXorFec_1KB` | `1.1 us` | `0.7%` | `6.79 GB/s` | `0 B` | `0` |

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
