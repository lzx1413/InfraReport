# GitHub Stars 合并报告 - 2026-12-06

**合并日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库数量**: 12

## 目录

1. [ByteDance-Seed/VeOmni](#ByteDance-Seed-VeOmni)
2. [ModelTC/LightX2V](#ModelTC-LightX2V)
3. [aigc-apps/VideoX-Fun](#aigc-apps-VideoX-Fun)
4. [flashinfer-ai/flashinfer](#flashinfer-ai-flashinfer)
5. [hao-ai-lab/FastVideo](#hao-ai-lab-FastVideo)
6. [huggingface/diffusers](#huggingface-diffusers)
7. [modelscope/DiffSynth-Engine](#modelscope-DiffSynth-Engine)
8. [modelscope/DiffSynth-Studio](#modelscope-DiffSynth-Studio)
9. [sgl-project/sglang](#sgl-project-sglang)
10. [vipshop/cache-dit](#vipshop-cache-dit)
11. [vllm-project/vllm](#vllm-project-vllm)
12. [vllm-project/vllm-omni](#vllm-project-vllm-omni)

---

<a id="ByteDance-Seed-VeOmni"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2330
- **最后更新**: 2026-12-07T02:53:23Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3060
- **最后更新**: 2026-12-07T03:02:12Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2354
- **最后更新**: 2026-12-07T02:58:16Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7068
- **最后更新**: 2026-12-07T01:27:35Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 3
- **主要提交者**: eigen, Ziang Li, Akaash Parthasarathy

## AI分析总结

## FlashInfer 昨日提交分析

### 1. 主要更新类型
- **Bug修复**：1 项（KDA prefill 分发错误）
- **性能优化**：2 项（Blackwell MoE W4A16、MLA Cake 后端自动选择）
- **重构**：1 项（MegaMoE staging 辅助函数共享）

### 2. 关键变更点及与项目方向的关系
- **KDA prefill 修复 (#10409)**：修复了 `flashinfer.recurrent_kda` 普通多 token prefill 中四类静默返回错误结果或绑定失败的问题，涉及 cuDNN 无界门控误用、`backend="auto"` 误将 prefill 分派到 decode 内核、SM103 特定调度选择器及架构无关的分发检查。修复后正确结果或抛出清晰错误。
- **Blackwell W4A16 MoE 优化 (#10108)**：针对 SM100/SM103 NVFP4 W4A16 CuTe DSL MoE 后端（含分布式 MegaMoE）在非融合确定性 FP32 finalize 契约下的深度优化，包括 NVFP4 在线解码指令级优化、单 warp FC1 gather、TMEM staging、短 K GEMM2 泛化等。
- **MegaMoE 重构 (#10155)**：统一批量化与 BF16 staging 使用相同的 EPLB mapper，将 BF16 launcher 移入 MegaMoE 后端、block-scale 设备辅助函数移入 `flashinfer.quantization`，减少重复代码。
- **MLA Cake 自动选择扩展 (#10442)**：在 B200 上为更多 BF16 sink decode 桶（不同 page size 和 seq len 组合）提供 Cake 后端，基于严格的调优门槛（median 比例 ≤0.98 等）。

### 3. 对项目的影响和潜在意义
- KDA 修复提升了 `recurrent_kda` 的正确性和可靠性，消除静默错误这一对推理库尤为危险的问题，增强了用户信任。
- MoE 性能优化直接提升 Blackwell 平台上 W4A16 量化推理吞吐，是 FlashInfer 核心竞争力（高性能 GPU 内核）的体现。
- 重构降低 MegaMoE 代码重复度，为后续维护和 SM107 等新硬件支持铺路。
- Cake 自动选择扩展使 `backend="auto"` 在更多场景自动选中更快后端，用户无需手动调优即可获益。

### 4. 值得关注的技术点
- **NVFP4 在线解码技巧**：通过 `{sh, sh}` 半字 unpack 让 ptxas 将 scale 广播折叠进 `HMUL2.BF16_V2`，消除 `PRMT`/`SHF` 开销，引用了 "Faster Than Light NVFP4 Decode" 的方法。
- **寄存器压力管理**：通过提升 `-maxrregcount`（96→128/176）配合 warp 复用实现单 warp decode FC1 gather。
- **早期 SMEM 释放**：`consumer_release` 提前到 `fence_view_async_tmem_store()` 之前，改善流水线重叠。
- **严谨的性能验证方法**：Cake 扩展要求每轮 median、每 round、以及 6 轮中至少 5 轮的多重门槛全部满足，体现了对调优数据质量的严格要求。
- **KDA 修复中的 FP64 参考基准**：用 FP64 token recurrence 计算相对 L2 误差来判定正确性（阈值 5e-2），方法论严谨。

### 5. 基于 README 项目背景的发展影响
FlashInfer 的定位是"High-Performance GPU Kernels for Inference"，这四条提交精准对应其核心使命：**正确性**（KDA 修复保证内核结果可靠）、**性能**（Blackwell MoE 优化和 MLA 自动选择扩展直接提升推理吞吐与延迟）、**可维护性**（MegaMoE 重构为多硬件演进奠定基础）。项目正深度投入 Blackwell（SM100/SM103）生态，涵盖 MoE、MLA、KDA 等主流推理负载，同时通过 `backend="auto"` 智能分发降低用户使用门槛，这些提交共同强化了 FlashInfer 作为高性能推理内核库在新硬件代际上的领先性和工程成熟度。

## 详细提交记录

### [5013c18](https://github.com/flashinfer-ai/flashinfer/commit/5013c1838edb77ab845811e76de91d5b63fe9d37)

- **作者**: eigen
- **时间**: 2026-12-06T15:36:20Z
- **提交信息**: fix(kda): fix wrong results and binding errors in KDA prefill dispatch (#10409)

This PR fixes four problems in `flashinfer.recurrent_kda` ordinary
multi-token prefill that returned wrong results silently or failed
inside the TVM-FFI binding. With this PR, these calls return correct
results or raise a clear error. We reproduced all four problems on GB300
(sm_103a). Problem 3 is specific to SM103 because its schedule selector
is SM103-only; the other three are in architecture-independent dispatch
checks. We did not measure B200 (sm_100a).

Terms used below: "main" is FlashInfer main at 4240c662, this PR is a
single commit on top of it, and "both trees" means main and this PR. The
worst-head relative error is the largest per-head relative L2 error of
the output against an FP64 token recurrence; a head counts as wrong when
its relative error is above 5e-2. A compact FP32 or BF16 state is a [B,
H, 128, 128] state without `ssm_state_indices`. An FP32 or BF16 state
pool is a state pool used with `ssm_state_indices`.

## What was wrong and what changes

1. **cuDNN and the unbounded gate.** With `use_gate_in_kernel=True` and
`lower_bound=None`, `backend="cudnn"` and `cudnn_recurrent_kda` ran
cuDNN's bounded gate `lower_bound * sigmoid(...)` instead of the
unbounded gate `-exp(A_log) * softplus(g + dt_bias)`. On main the output
was wrong from the first token, with worst-head relative error 0.59 (1
head), 0.58 (8 heads) and 0.60 (64 heads) at 8192 tokens, for a compact
FP32 state, an FP32 state pool and a BF16 state pool. Both entry points
now raise `ValueError` for this gate, and `backend="auto"` offers cuDNN
only the bounded in-kernel gate. Bounded-gate cuDNN calls
(`lower_bound=-5`) are unchanged: worst-head relative error 4.4e-3 to
4.5e-3, the same to full precision on both trees.

2. **`backend="auto"` multi-token prefill falling into decode.** If no
prefill backend accepted a packed multi-token call, `auto` passed it to
the decode kernels, which advance one token per sequence. This happened
with the unbounded gate and a compact FP32 state (one packed 8192-token
sequence). The output was wrong from the second token, with worst-head
relative error 0.60 (1 head), 0.59 (8 heads) and 9.0 (64 heads). Such a
call now raises `ValueError` ("found no prefill backend ..."). With an
FP32 state pool, the same call reached Cake's BF16-state kernels and
failed the binding's dtype check (problem 4). It now raises the same
`ValueError`. With a compact BF16 state or a BF16 state pool, Cake
serves the call, and the results are correct on both trees with the same
latency. Single-token decode calls (T=1; 1, 8 and 64 heads; both gates)
are unchanged: they are correct on both trees, with the same worst-head
relative errors. If the wide-head policy prefers Cake but Cake cannot
read the inputs (for example a token-strided V), `auto` now keeps the
eligible CuTe DSL launch.

3. **Cake on SM103: tensor-core state-decay schedule.** On SM103,
`backend="cake"` selected the tensor-core state-decay N32 schedule
(`m128_tensor_state_decay`) for direct-M128 work with uniform sequences,
at least 64 heads, at least 96 sequence x head tasks, a maximum sequence
length that is a multiple of 32 and at least 256, and no checkpoints. It
did so in the generated kernels, which also serve state pools, and in
the public kernels, which take a compact state. This schedule gives
wrong outputs from token 32 whenever the recurrent state outlives a
32-token chunk.

On main, with the bounded gate and one sequence, the output was wrong
for every state form we tried (FP32 and BF16 state pools with packed and
fixed layouts, and a compact BF16 state with a packed layout) at 96 x
2048, 96 x 8192 (packed only), 120 x 8192, 152 x 512, 152 x 2048 and 152
x 8192 (heads x tokens). In each of these calls every head was wrong,
and the first wrong token was 32 (in the second 32-token chunk). The
worst-head relative error ranged from 0.90 (96 x 8192) to 2.7e3 (152 x
8192). Main was correct at 96 x 8192 with a fixed layout, which takes
another route. It was also correct at 64 and 88 heads (one sequence,
8192 tokens), where the selector does not take the schedule.

This PR stops selecting the schedule
(`_FLASH_KDA_N32_TENSOR_STATE_DECAY_ENABLED = False`), so that work now
uses scalar state decay. With this PR all of these calls are correct
(worst-head relative error 4.4e-3 to 4.6e-3).

At the same six shapes (bounded gate, one packed sequence),
`backend="auto"` with cuDNN available never ran Cake on either tree: a
compact BF16 state at 96 heads ran cuDNN, a compact FP32 state at 96
heads ran CuTe DSL persistent, every other call ran CuTe DSL kernels,
and all results were correct. `auto` could still reach the schedule on
main: for example, with a compact BF16 state at 96 heads and cuDNN
unavailable, `auto` picks Cake, and that output was wrong from token 32
(worst-head relative error 2.5e3 at 96 x 2048 and 0.90 at 96 x 8192);
with this PR it is correct.

4. **Cake state pools reaching BF16-only kernels.** FP32 state pools
reached BF16-state kernels and failed the binding's dtype check. This
happened with the unbounded gate at every head count tested (1, 8, 16,
64 and 152 heads; packed and fixed layout; `backend="cake"` and
`"auto"`). It also happened with the bounded gate and a fixed layout at
38, 48, 52 and 76 heads (`lower_bound=-5`) and at 64 and 96 heads
(`lower_bound=-3`). Eligibility now refuses FP32 state with the
unbounded gate, because the `recurrent_kda` Cake dispatcher has
BF16-state modules only for that gate. Explicit `backend="cake"` then
raises `ValueError`, and `auto` raises the `ValueError` from problem 2.
With an FP32 state pool and the bounded gate, a generated-selector miss
now runs the generated direct-M128 FP32 kernels, and a call with no FP32
kernel raises a clear error. All six bounded-gate FP32 state pool calls
above are now correct. Bounded-gate FP32 state pool calls with a fixed
layout at 32 and 64 heads (`lower_bound=-5`) were correct on both trees.
A BF16 state pool at 64 heads with `lower_bound=-3` (outside the M64
portfolio) failed a size check in the legacy M64 ABI and now runs the
indexed M128 ABI correctly. At 96 heads it was already correct.

## Performance

**Table 1 (latency in microseconds, lower is better).** Explicit
`backend="cake"` at the shapes where SM103 selected the tensor-core
state-decay schedule. One packed sequence, state pool with
`ssm_state_indices`. On main these outputs are wrong. With this PR they
are correct. cuDNN uses the same FP32 pool. CuTe DSL persistent takes a
compact FP32 state (it has no state-pool form) and runs the tokens as
one packed sequence.

| Heads x tokens | main Cake, FP32 pool (wrong output) | this PR Cake,
FP32 pool | main Cake, BF16 pool (wrong output) | this PR Cake, BF16
pool | cuDNN, FP32 pool | CuTe DSL persistent, compact FP32 |
|---|---:|---:|---:|---:|---:|---:|
| 96 x 2048 | 106.0 | 110.7 | 104.7 | 109.5 | 126.8 | 102.1 |
| 96 x 8192 | 388.5 | 407.5 | 386.8 | 406.4 | 458.1 | 372.7 |
| 120 x 8192 | 389.2 | 408.2 | 387.3 | 406.9 | 460.4 | 372.9 |
| 152 x 512 | 36.3 | 37.2 | 34.9 | 36.0 | 44.9 | 36.1 |
| 152 x 2048 | 107.4 | 111.8 | 105.9 | 110.6 | 129.5 | 105.6 |
| 152 x 8192 | 390.4 | 409.1 | 388.5 | 407.8 | 469.1 | 380.4 |

Correct scalar decay is 2.5% to 5.1% slower than the wrong schedule.
Cake is 1.12x to 1.21x faster than cuDNN on the same FP32 pool. CuTe DSL
persistent with a compact FP32 state is 1.03x to 1.09x faster than Cake
with an FP32 pool.

**Table 2 (latency in microseconds, lower is better).** FP32 state pool,
fixed layout (B=1, 8192 tokens), explicit `backend="cake"`. On main
these calls fail the binding's dtype check. cuDNN runs the same tokens
as one packed sequence with the same FP32 pool. `auto` uses the same
fixed layout and FP32 pool as Cake; at these shapes `backend="auto"`
behaves the same with and without this PR. CuTe DSL persistent needs a
head count divisible by 8.

| Heads | main Cake | this PR Cake | cuDNN, FP32 pool | auto, FP32 pool
| CuTe DSL persistent, compact FP32 |
|---|---:|---:|---:|---:|---:|
| 38 | dtype error | 411.5 | 307.2 | 328.7 | not supported |
| 48 | dtype error | 406.8 | 391.4 | 352.0 | 366.4 |
| 52 | dtype error | 411.1 | 345.9 | 359.4 | not supported |
| 76 | dtype error | 411.6 | 405.3 | 416.7 | not supported |

These calls now work with explicit Cake and return correct results. At
these shapes Cake is not the fastest backend (cuDNN is faster at all
four), and `auto` does not select it.

Environment: NVIDIA GB300 (sm_103a), driver 580.159.03, CUDA 13.4
container with CUDA 13.5 runtime and NVRTC wheels (13.5.37), PyTorch
2.14.1+cu130, cuDNN 9.24.0 with cuDNN frontend 1.34.0, CuTe DSL 4.8.1.
Head dim 128, BF16 q/k/v/g/beta, in-kernel gate with `lower_bound=-5`,
beta logits, q/k L2 norm. We did not measure B200 (sm_100a).

Timing: we capture each call in a CUDA graph and time its replay with
`flashinfer.testing.bench_gpu_time` (CUPTI, cold L2, 100 ms warmup, 1000
ms of repeats), taking the median of each round. We ran main and this PR
in ABBA order (main, PR, PR, main) on one GPU. Each table value is the
mean of that tree's two round medians. The cuDNN, auto and CuTe DSL
persistent columns come from the two rounds of this PR; on main the same
calls ran within 0.2% of these latencies. The two rounds of every row
agree within 0.15%.

## Tests

- Before/after check: we ran the same 142 `recurrent_kda` calls on main
and with this PR, and checked each against an FP64 token recurrence.
With this PR no call is wrong, and no pool slot other than the indexed
one changes. Among the 142 calls:
- 70 are correct on both trees, with the same worst-head relative errors
to full precision (outputs unchanged).
  - 29 that were wrong on main are now correct (problem 3).
- 12 that were wrong on main now raise `ValueError` (problem 1: 9;
problem 2: 3).
- 30 that failed in the binding on main (29 dtype checks, 1 size check)
are now correct (7) or raise `ValueError` (23).
- 1 raises the same `NotImplementedError` on both trees (`backend="ptx"`
does not take `ssm_state_indices`).
- New tests (10):
- `test_frozen_sm103_h96_long_lived_state_matches_reference` (generated
and public kernels, fixed and packed; it replaces
`test_frozen_sm103_tensor_state_decay_matches_scalar_control`)
  - `test_cake_fp32_pool_outside_its_route_portfolio_matches_reference`
- `test_cake_fp32_pool_selector_miss_does_not_reach_bf16_state_kernels`
-
`test_cake_bf16_pool_outside_the_m64_portfolio_runs_the_indexed_public_kernel`
-
`test_frozen_prefill_state_pool_eligibility_rejects_unbounded_fp32_pool`
  - `test_auto_prefill_without_a_backend_does_not_reach_decode`
  - `test_auto_wide_head_prefill_keeps_cute_when_cake_rejects_strided_v`
  - `test_cudnn_backend_refuses_the_unbounded_in_kernel_gate`
  - `test_auto_offers_cudnn_only_its_bounded_in_kernel_gate`
  - `test_kda_in_kernel_gate_requires_lower_bound`
- The SM103 regression test keeps the state alive across chunks
(`dt_bias - 6`) at 96 heads. The existing tests missed the schedule bug,
because their gates (about -2.5 nats per token) decay the carried state
by about exp(-80) per chunk.
- Three existing tests expected a multi-token prefill to reach the
decode kernels. They are rewritten to expect `ValueError`:
`test_frozen_prefill_auto_skips_cake_when_state_contract_is_ineligible`,
`test_multi_token_gqa_without_a_prefill_backend_does_not_reach_decode`
(prefill file) and
`test_prefill_without_a_backend_does_not_fall_back_to_decode` (layout
file).
- Four existing tests that expected the tensor-core state-decay schedule
now expect it off by default and on only with
`_FLASH_KDA_N32_TENSOR_STATE_DECAY_ENABLED`:
`test_generated_prefill_runtime_specialization_helpers`,
`test_n32_tensor_state_decay_policy_matches_measured_region`,
`test_sm103_uniform_n32_tensor_state_decay_reaches_m128_ffi` and
`test_frozen_uniform_piece_prefill_repeats_and_matches_direct_control`.
- On FlashInfer main, 28 of the 29 cases of the ten new tests and the
three rewritten tests fail. The one that passes is the bounded-gate
cuDNN control case
`test_auto_offers_cudnn_only_its_bounded_in_kernel_gate[True--5.0-cudnn]`.
- On GB300 with this PR, with no failures:
  - `tests/kda/test_recurrent_kda_prefill.py`: 337 passed.
  - `tests/kda/test_recurrent_kda_prefill_layout.py`: 21 passed.
- The cuDNN backend, cuDNN auto-dispatch, workspace, PTX, persistent and
SM120 files: 391 passed, 121 skipped. The TIRx file was skipped at
collection because `tvm` is not installed.
- `tests/kda/test_recurrent_kda.py` and
`tests/kda/test_recurrent_kda_fp32_state.py`: 98 passed, 5 skipped.
  - The route-predicate and trained-gate-distribution files: 50 passed.
  - `tests/cpu/kda`: 2765 passed, 1 skipped.
- The indexed-pool, padding and SM103 v-tile prefill files: 79 passed, 3
skipped.
- An earlier revision of this PR also passed the decode files (700
passed, 2 xfailed) and the batch-invariant files (312 passed). The final
revision does not change those paths.
- The pre-commit hooks pass on the changed files.

Suggested CI targets: tests/kda/test_recurrent_kda_prefill.py
tests/kda/test_recurrent_kda_prefill_layout.py
tests/kda/test_recurrent_kda_cudnn_backend.py
tests/kda/test_cudnn_auto_dispatch.py
tests/cpu/kda/test_cudnn_linear_attention_contract.py


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* KDA calls now report an error when an in-kernel gate is enabled
without a required lower bound, rather than proceeding with invalid
settings.
* Unsupported multi-token prefills now fail clearly instead of falling
through to decode paths.
* KDA backend selection now avoids routes that cannot handle the
supplied inputs and uses eligible alternatives to preserve correct
results.
  * Corrected state handling for long sequences on supported hardware.

* **Documentation**
* Clarified KDA gate requirements, backend selection, and unsupported
prefill behavior.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [2842ff6](https://github.com/flashinfer-ai/flashinfer/commit/2842ff6c3909f6f76a6f26d1cbf68635644744b8)

- **作者**: Ziang Li
- **时间**: 2026-12-06T11:47:26Z
- **提交信息**: perf(moe): optimize Blackwell W4A16 split CuTe DSL MoE and MegaMoE (#10108)

## 📌 Description

@humansand

Performance optimizations for both Blackwell (SM100/SM103) NVFP4
**W4A16** CuTe DSL MoE backends (Split CuTe DSL W4A16 MoE and
distributed W4A16 MegaMoE) under the non-fused deterministic FP32
finalize contract (`use_fused_finalize=False` /
`enable_in_kernel_fc2_reduce=False`) with MoE routing weights applied at
the combine stage (`apply_routing_weights_before_fc2=False`).

- **Scope & Design Choices — Split CuTe DSL W4A16 MoE**
(`moe_w4a16_utils.py`, `moe_w4a16.py`, `moe_w4a16_kernel.py`,
`moe_finalize.py`, `tuner.py`):
- **NVFP4 online decode (`moe_w4a16_utils.py`, `moe_w4a16.py`,
`moe_w4a16_kernel.py`):** Pairwise `E4M3x2 -> BF16x2` scale decode
(`_cvt_e4m3x2_to_bf16x2` + `_e2m1x16_with_bf16x2_scale` with `{sh, sh}`
halfword unpack so `ptxas` folds scale broadcast into `HMUL2.BF16_V2`
with zero `PRMT`/`SHF` while keeping 8 output regs per inline-asm block,
following [Faster Than Light NVFP4
Decode](https://humansand.ai/blog/faster-than-light-nvfp4-decode)),
unconditional `transform_fragment_size = 128`,
`tcgen05.St32x32bOp(Repetition(16))`, and early raw-SMEM release
(`a_load2trans_pipeline.consumer_release` before
`fence_view_async_tmem_store()`).
- **Decode FC1 gather & TMEM staging (`moe_w4a16_kernel.py`):**
Single-warp decode FC1 gather (`gather_rows <= 16`) reusing warp 7
inside a 512-thread CTA (lifting `-maxrregcount=96` to 128 transform /
176 epilogue regs) with dynamic-N gather pruning; free-TMEM accumulator
staging (up to 8 stages, matching static `tile_info` depth up to 6) for
short-K non-activated GEMM2 while preserving the full decoded-weight
ring.
- **Generalized short-K GEMM2 M-tile work units (`moe_w4a16_kernel.py`,
folding & generalizing #9505):** Pure compile-time
`_select_m_tiles_per_unit()` groups up to 4 consecutive M tiles across
both 1-CTA and 2-CTA short-K non-activated GEMM2 tiles whenever M is
cluster-aligned and `2 * tiles * acc_cols + 2 * a_tmem_cols <= 512`
within an 8-stage weight budget, reusing each activation K stage across
M tiles and factoring non-gated epilogue store into
`_store_non_gated_tile`.
- **Warp-folded STSM gated epilogue & cohesive low-latency mode
(`moe_w4a16_kernel.py`):** Vectorized warp-folded `STSM` writeback for
gated GEMM1 (`cta_tile_m == 128`), and a single mode flag
`is_low_latency_tile = mma_tiler_mnk[1] < 64` grouping low-latency vs
high-N prefill behavior: (1) 4-warp gather dynamic-N pruning for `N <
64` vs branch-free constant-tx TMA loop for `N >= 64`, (2) predicated
SIMT partial-N store for `N < 64` vs unconditional TMA store for `N >=
64`, and (3) standalone-finalize GEMM2 PDL signal after
`activation_tma_warp` for `N < 64` vs after `mma_warp` `producer_tail`
for `N >= 64`.
- **Cluster-ordered dynamic counter tile scheduler superseding CLC
(`moe_w4a16.py`, `moe_w4a16_kernel.py`, `megamoe_kernel.py`):** Replaces
`ClcDynamicPersistentTileScheduler` / `PipelineClcFetchAsync` with a
unified 2-way scheduler (`use_dynamic_scheduler` for multi-wave
activated GEMM1 when `num_problem_clusters > max_active_clusters`,
static otherwise) using native CuTe DSL 4.8.0 primitives
(`cute.arch.atomic_add`, `cute.arch.store`,
`cute.arch.store_async_dsmem`,
`cute.arch.mbarrier_arrive_and_expect_tx(..., relaxed=True,
scope=CLUSTER)`, `cute.arch.mbarrier_arrive(..., scope=CLUSTER)`) plus
`_mbarrier_wait_acquire_cluster`
(`mbarrier.try_wait.parity.acquire.cluster.shared::cta.b64`). For
multi-CTA clusters, CTA 0 keeps its claimed offset in registers and
broadcasts only to remote peer CTAs (`0 < lane_idx < cluster_size`)
through a 2-bank × 8-slot (16-slot, 208B SMEM) ping-pong ring where each
peer emits a single `.release.cluster` empty arrival per 8-slot bank and
CTA 0 awaits bank reuse / completed banks at exit with
`.acquire.cluster` — establishing full cross-CTA PTX memory ordering
while amortizing SM100+ `.release.cluster` barriers (`MEMBAR.ALL.GPU` +
`ERRBAR` + `CGAERRBAR`) to zero net overhead (`-0.06%` across 88 matched
frozen cells vs pre-fix). Caps dynamic work distribution at runtime
`num_m_units * num_non_exiting_tiles` (avoiding empty EP route-buffer
padding), enforces `cluster_shape_mn[1] == 1` across all tactic entry
points, supports both `raster_along_m` orders via compile-time
`num_m_clusters` division, overlaps the self-resetting `done_ptr`
barrier (`acq_rel` + `release` zero-reset) ahead of
`tile_info_pipeline.producer_tail()` behind the final wave's epilogue,
and guards PDL launch ordering when `not gather_input`. Outside CUDA
Graph capture, counters are per-stream (`_sched_counters_by_stream`
keyed by `(device, stream_id)` for standard streams; thread-lifetime
`threading.local()` ownership with completion-event retirement in
`_retired_sched_counters` for `CU_STREAM_PER_THREAD` so recycled thread
IDs cannot alias in-flight GPU work). Inside CUDA Graph capture,
counters come from an O(1) pre-zeroed capture pool
(`_CaptureCounterPool`, refilled asynchronously via completion-event
gating on a dedicated private non-blocking `CUstream` outside PyTorch's
stream pool so eager launches never stall) acquired before `moe_sort` to
preserve PDL overlap while adding **0 extra fill/memset graph nodes**.
- **Register-budget deterministic finalize (`moe_finalize.py`,
`moe_w4a16.py`):** Decode slot-batch preload (`min(top_k, 8)`) with
mid-decode CTA widening (`128 <= T <= 512` to reduce PDL contention) and
general register-budget / CTA-divisibility prefill tiling
(`_select_finalize_config` using `expected_active_slots`, `2 * top_k +
(8 + 4 * slot_batch) * v <= 128` for dense local routing and
`max_v_sparse = max(1, (80 - 2 * top_k) // 12)` for sparse EP — zero
hardcoded hidden sizes, zero spills).
- **Autotuner topology coverage (`tuner.py`):** Completed the 3×3
Cartesian product in `_W4A16_GEMM_TOPOLOGY_PAIRS` (no new kernel shapes
compiled; unlocks mixed `(128,(1,1)) <-> (128,(2,1))` and `(128,(1,1))
<-> (256,(2,1))` GEMM1/GEMM2 pairs).

- **Scope & Design Choices — Distributed W4A16 MegaMoE**
(`bf16_nvfp4/*`, `bf16_nvfp4_bf16_cutedsl/backend.py`,
`pre_unification/kernel_helpers.py`):
- Direct live alpha/norm tensor binding (`_live_fc1_alpha`,
`_live_fc2_alpha`, `_live_fc1_norm_const`) when tensors match the
workspace device, dtype, shape, and contiguity and do not alias any
mutable workspace buffer (`workspace.fc1_alpha`, `workspace.fc2_alpha`,
`workspace.fc1_norm_const`, `workspace.x`, `workspace.topk_idx`,
`workspace.topk_weights`, `workspace.combine_output` — retaining ordered
workspace `copy_()` for peer-device, host, noncontiguous, or
workspace-aliased tensors) plus immutable per-value scalar epilogue
buffers (`workspace._epilogue_scalar_buffers`, pre-populated in
`_allocate_workspace` and isolated from `workspace.<name>` fallback-copy
/ graph-replay writes), eliminating per-forward `torch._foreach_copy_`
(`multi_tensor_apply_kernel`: 208 → 0 launches).
- Skip dead FC2 epilogue `wait_only_named_barrier` in `epi_warps` mode
and redundant `fence_acq_rel_sys()` in `reuse_dispatch_warps` mode;
1-CTA M128 dynamic MMA N alignment `16 -> 8`; runtime 256-bit vectorized
`stage_inputs`.
- Packed `f32x2` SiTU + packed BF16→FP32 PTX in `Bf16TopkReduce`,
eliminating all baseline `kimi-k3` local-memory spills (`STACK: 40 -> 0,
LDL: 9 -> 0, STL: 16 -> 0`).
- Adaptive compact dispatch pull buffers in `reuse_dispatch_warps`
(`active_dispatch_warps = 1 if hidden_bytes >= 12288 else 2`, keeping 4
in `epi_warps` decode), raw-first deep SMEM pipeline staging (`raw=7..8,
act=4` at N32/N64; `raw=6, act=3` at N128), and streamlined BF16
`dispatch_pull` (sharing existing `ptx_helpers`
`fns_b32`/`tma_load_1d_raw`/`tma_store_1d` ops via lazy shim re-exports
and skipping dead cross-NVLink routing-weight reads when weights apply
at combine). Dispatch dedup is intentionally omitted after `#5374`
removed carrier metadata from `TokenInPullTokenBackPush`.

- **Contracts, Reuse & Deliberate Non-Goals:**
- Zero-tolerance bit-exact W4A16 numerical contract preserved (**0 bit
diffs** vs `upstream/main` / reference) and **0 register/stack spills**
(`LOCAL=0`, `STACK=0`, `LDL=0`, `STL=0`) across all compiled GEMM1,
GEMM2, `moe_finalize`, and MegaMoE cubins.
- Reuses existing `Sm100W4A16GroupedGemmKernel`, `moe_unpermute`, and
`W4A16TokenComm` pipelines without introducing shape-specific `if-else`
dispatch; vendored `kernels/cutedsl_megamoe/pre_unification/*` files are
untouched; MegaMoE remains at 2 dequant WGs / 5 total WGs / 640 threads.
- Non-goals: W4A4 / W4A8 / MXFP8 kernels, fused atomic finalize
(`use_fused_finalize=True`), `apply_routing_weights_before_fc2=True`
tuning, and MegaMoE dispatch deduplication are out of scope (existing
correctness paths remain intact).

---

## 🔥 Before-PR (`76f90ef94`) vs Current (`1896433d2`) Speedup Heatmap

![Blackwell W4A16 MoE Before-PR vs Current Speedup
Heatmap](https://raw.githubusercontent.com/zianglih/flashinfer/c9a797160e5e39e2751cc397bdf53bd3b520901d/pr10108/plots/w4a16-speedup-heatmap-1896433d2.png)

*(Red/White/Green diverging palette `#b2182b -> #ffffff -> #1a9850`
matching #7290; colors saturate at ±12% with unclipped labels; `*` marks
>1% two-pass C→A→A→C repeat spread on either arm. Tokens `1–2` are shown
separately and excluded from the aggregate Decode `4–512` and All `>=4`
geomeans.)*

### Derived Geomean Summary (Before PR `76f90ef94` vs Current
`1896433d2`)

| Backend / Campaign | Decode `4–512` | Prefill `4096–16384` | All `>=4`
| Scope |
|---|---:|---:|---:|---|
| **Split W4A16 — Native (re-tuned)** | **+7.62%** (TP **+10.12%**, EP
**+5.17%**) | **+4.12%** (TP **+3.09%**, EP **+5.16%**) | **+6.65%** (TP
**+8.16%**, EP **+5.17%**) | 8 jobs × 13 tokens (`1896433d2` on
`hu-wtc-126`; all 8/8 jobs positive on decode & prefill; `T=1..2` up to
**+26.4%**) |
| **Split W4A16 — Frozen (control tactics)** | **+7.03%** (TP
**+9.62%**, EP **+4.51%**) | **+3.72%** (TP **+3.22%**, EP **+4.22%**) |
**+6.12%** (TP **+7.83%**, EP **+4.43%**) | All 8/8 jobs positive on
both decode & prefill (`T=1..2` up to **+23.3%**) |
| **MegaMoE W4A16 — Real EP** | **+3.06%** | **+8.91%** | **+4.62%** | 3
presets (`ep8-v3`, `ep4-v41-flash`, `ep8-kimi-k3`) × 13 tokens
(`b301832b4` on `hu-pdx-129`, unaffected by `1896433d2`; 33 cells `>=4`;
all 3/3 presets positive on decode & prefill) |

---

## 📊 Complete Raw Benchmark Evidence

### Environment, Workloads & Methodology
- **Hardware:** 8× NVIDIA B300 SXM6 AC (SM103, 148 SMs, driver
`595.91.07`) — Split C→A→A→C (`1896433d2` vs `76f90ef94` and direct
pre-fix `b301832b4` vs `1896433d2` overhead audit) measured concurrently
across all 8 GPUs (1 GPU/job) on `hu-wtc-126`; MegaMoE real-EP C→A→A→C
(`b301832b4` vs `76f90ef94`; `1896433d2` touches only
`moe_w4a16_kernel.py`) measured via `torchrun` + NVSHMEM with all 4
C→A→A→C phases of all 3 presets (decode & prefill) on `hu-pdx-129`.
- **Container:** `nvcr.io/nvidia/pytorch:26.05-py3`
(`sha256:222d8b18e671be5c3ef91cb41727a2572a0b23f59ded6c39f373a96946f6f2ba`,
latest CUDA 13.2 NGC PyTorch release).
- **Software stack:** PyTorch `2.12.0a0+5aff3928d8.nv26.05`, CUDA `13.2`
(`nvcc 13.2.78`), `nvidia-cutlass-dsl[cu13]==4.8.0`,
`cupti-python==13.2.0` (`nvidia-cuda-cupti==13.2.86`),
`nvshmem4py-cu13==0.3.1` (`nvidia-nvshmem-cu13==3.6.5`),
`cuda-core==1.2.2`, `apache-tvm-ffi==0.1.16`.
- **Tested commits:** Control `76f90ef9495ddf8260f208409889a40cd5cb27e6`
(`upstream/main`) vs Candidate
`1896433d264d5b89a95491d1f8cd7882c819827b` (Split) and
`b301832b41b7bede829ad5edc16c80b7299cd0b4` (MegaMoE, identical MegaMoE
sources).
- **Environment variables:** `FLASHINFER_CUDA_ARCH_LIST=10.3a`,
`FLASHINFER_CUTE_DSL_STRICT_CACHE_KEY=1`,
`FLASHINFER_DIST_AWARE_AUTOTUNE=0`, `TRTLLM_ENABLE_PDL=1`,
`OMP_NUM_THREADS=1`.
- **Workloads (PR #7290 shapes):**
- Split W4A16 (8 jobs): `v3` (`H=7168, I=2048, E=256, K=8, SwiGLU`)
TP8/EP8, `v41-flash` (`H=4096, I=2048, E=128, K=8, SwiGLU`) TP4/EP4,
`kimi-k3` (`H=6144, I=3072, E=256, K=16, SiTU`) TP8/EP8, `nemo3-ultra`
(`H=2048, I=5120, E=512, K=22, ReLU2`) TP8/EP8.
- MegaMoE W4A16 (3 real-EP presets): `ep8-v3`, `ep4-v41-flash`,
`ep8-kimi-k3`.
  - Token grid: `1,2,4,8,16,32,64,128,256,512,4096,8192,16384`.
- **Timing methodology:** Same-GPU / same-node interleaved C→A→A→C
(`control = sqrt(C1 * C2)`, `candidate = sqrt(A1 * A2)`, `speedup = 100
* (control / candidate - 1)`), cold-L2 CUDA graphs with CUPTI (`--warmup
10 --iters 100`).
- **Copy-paste benchmark commands:**
  ```bash
  # Split W4A16 (example: DeepSeek V3 TP8)
CUDA_VISIBLE_DEVICES=0 FLASHINFER_CUDA_ARCH_LIST=10.3a
FLASHINFER_CUTE_DSL_STRICT_CACHE_KEY=1 TRTLLM_ENABLE_PDL=1 \
python benchmarks/bench_moe_deepseek.py --functional-api --model v3 --ep
1 --tp 8 \
--quant-family nvfp4 --swap-ab --no-fused-finalize
--include-activation-quant \
--num-tokens 1,2,4,8,16,32,64,128,256,512,4096,8192,16384 --warmup 10
--iters 100

  # MegaMoE W4A16 real EP (example: DeepSeek V3 EP8 decode)
FLASHINFER_CUDA_ARCH_LIST=10.3a FLASHINFER_CUTE_DSL_STRICT_CACHE_KEY=1
FLASHINFER_DIST_AWARE_AUTOTUNE=0 TRTLLM_ENABLE_PDL=1 \
python -m torch.distributed.run --nnodes=1 --nproc_per_node=8
--master_addr=127.0.0.1 --master_port=29521 \
benchmarks/bench_cute_dsl_moe_distributed.py --model deepseek-v3
--num-gpus 8 \
--parallel-modes ep --variants w4a16_megamoe --num-tokens
1,2,4,8,16,32,64,128,256,512 \
--warmup 10 --iters 100 --timing cupti --cuda-graph
--precomputed-routing --no-fused-finalize --megamoe-knobs auto
  ```

<details>
<summary>Speedup matrix — Split W4A16 native (104 cells, `1896433d2`) &
MegaMoE real EP (39 cells, `b301832b4`)</summary>

**Legend:** 🟩 `>= +8%` · 🟢 `+3%..+8%` · 🟦 `+1%..+3%` · ⚪ `-1%..+1%` · 🟡
`-3%..-1%` · 🟥 `< -3%`

#### Split CuTe DSL W4A16 MoE (Native Re-tuned C→A→A→C, `1896433d2` vs
`76f90ef94`)

| Workload | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 4096 |
8192 | 16384 | Decode `4–512` | Prefill `4k–16k` | All `>=4` |

|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `tp-v3` | 🟩 +22.6% | 🟩 +16.3% | 🟢 +5.6% | 🟩 +15.1% | 🟩 +12.8% | 🟩
+11.3% | 🟩 +13.3% | 🟩 +12.5% | 🟩 +13.0% | 🟩 +10.5% | 🟢 +5.5% | 🟢 +7.0% |
🟢 +5.4% | **🟩 +11.7%** | **🟢 +6.0%** | **🟩 +10.1%** |
| `ep-v3` | 🟩 +8.3% | 🟢 +7.3% | 🟩 +9.5% | 🟩 +11.7% | 🟢 +4.7% | 🟢 +3.4% |
🟦 +2.3% | 🟢 +3.8% | 🟦 +1.7% | 🟢 +4.2% | 🟦 +2.7% | 🟢 +5.2% | 🟦 +1.9% |
**🟢 +5.1%** | **🟢 +3.3%** | **🟢 +4.6%** |
| `tp-v41-flash` | 🟩 +10.6% | 🟢 +7.7% | 🟡 -1.4% | 🟩 +15.5% | 🟢 +5.2% | 🟢
+6.7% | 🟢 +5.5% | 🟢 +7.8% | 🟢 +6.1% | 🟢 +5.2% | 🟢 +3.8% | 🟥 -4.5% | 🟢
+6.3% | **🟢 +6.2%** | **🟦 +1.8%** | **🟢 +5.0%** |
| `ep-v41-flash` | 🟡 -2.5% | 🟩 +9.1% | 🟩 +11.3% | 🟩 +8.5% | 🟢 +7.8% | 🟢
+3.5% | 🟡 -1.5% | 🟦 +1.1% | ⚪ -0.2% | ⚪ +0.2% | 🟢 +3.2% | 🟩 +8.3% | 🟦
+2.3% | **🟢 +3.7%** | **🟢 +4.6%** | **🟢 +4.0%** |
| `tp-kimi-k3` | 🟩 +24.0% | 🟩 +26.4% | 🟩 +23.1% | 🟩 +16.6% | 🟩 +12.5% |
🟩 +9.6% | 🟩 +8.3% | 🟩 +8.8% | 🟩 +8.2% | 🟩 +10.0% | 🟢 +4.1% | 🟦 +1.5% | 🟢
+3.5% | **🟩 +12.0%** | **🟢 +3.0%** | **🟩 +9.5%** |
| `ep-kimi-k3` | 🟢 +3.4% | 🟩 +11.2% | 🟢 +6.4% | 🟢 +6.4% | 🟢 +5.3% | 🟦
+2.5% | 🟦 +1.3% | 🟦 +2.2% | 🟢 +4.0% | 🟩 +8.9% | 🟩 +8.2% | 🟢 +5.6% | 🟢
+6.4% | **🟢 +4.6%** | **🟢 +6.7%** | **🟢 +5.2%** |
| `tp-nemo3-ultra` | 🟩 +22.5% | 🟩 +25.5% | 🟩 +17.9% | 🟩 +13.3% | 🟩
+10.9% | 🟩 +9.2% | 🟩 +8.6% | 🟩 +8.6% | 🟩 +12.2% | 🟢 +4.5% | 🟦 +2.0% | 🟦
+2.1% | ⚪ +0.9% | **🟩 +10.6%** | **🟦 +1.7%** | **🟩 +8.1%** |
| `ep-nemo3-ultra` | 🟢 +4.6% | 🟩 +8.1% | 🟩 +12.1% | 🟢 +6.9% | 🟢 +4.2% |
🟢 +3.2% | 🟢 +4.2% | 🟢 +7.9% | 🟩 +9.8% | 🟩 +9.9% | 🟢 +5.3% | 🟢 +4.0% | 🟩
+9.0% | **🟢 +7.2%** | **🟢 +6.1%** | **🟢 +6.9%** |
| **TP geomean** | 🟩 +19.8% | 🟩 +18.7% | 🟩 +10.9% | 🟩 +15.1% | 🟩 +10.3%
| 🟩 +9.2% | 🟩 +8.9% | 🟩 +9.4% | 🟩 +9.8% | 🟢 +7.5% | 🟢 +3.8% | 🟦 +1.4% |
🟢 +4.0% | **🟩 +10.1%** | **🟢 +3.1%** | **🟩 +8.2%** |
| **EP geomean** | 🟢 +3.4% | 🟩 +8.9% | 🟩 +9.8% | 🟩 +8.3% | 🟢 +5.5% | 🟢
+3.2% | 🟦 +1.5% | 🟢 +3.7% | 🟢 +3.8% | 🟢 +5.7% | 🟢 +4.8% | 🟢 +5.8% | 🟢
+4.9% | **🟢 +5.2%** | **🟢 +5.2%** | **🟢 +5.2%** |
| **All Split geomean** | 🟩 +11.3% | 🟩 +13.7% | 🟩 +10.4% | 🟩 +11.7% | 🟢
+7.9% | 🟢 +6.1% | 🟢 +5.2% | 🟢 +6.5% | 🟢 +6.8% | 🟢 +6.6% | 🟢 +4.3% | 🟢
+3.6% | 🟢 +4.4% | **🟢 +7.6%** | **🟢 +4.1%** | **🟢 +6.7%** |

#### Distributed W4A16 MegaMoE (Real EP C→A→A→C, `b301832b4` vs
`76f90ef94`)

| Workload | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 4096 |
8192 | 16384 | Decode `4–512` | Prefill `4k–16k` | All `>=4` |

|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ep8-v3` | 🟥 -8.4% | ⚪ -0.4% | 🟡 -1.3% | 🟩 +9.7% | 🟦 +2.6% | 🟩 +9.6% |
🟢 +5.8% | 🟥 -3.2% | 🟩 +9.8% | 🟢 +3.4% | 🟩 +18.2% | 🟩 +16.6% | 🟩 +17.2% |
**🟢 +4.4%** | **🟩 +17.3%** | **🟢 +7.8%** |
| `ep4-v41-flash` | 🟩 +10.8% | 🟥 -15.6% | 🟦 +1.5% | ⚪ -0.6% | 🟡 -2.2% |
🟩 +9.4% | 🟢 +7.6% | 🟦 +2.1% | 🟢 +3.4% | 🟢 +3.6% | 🟩 +8.0% | 🟢 +6.3% | 🟢
+3.3% | **🟢 +3.0%** | **🟢 +5.9%** | **🟢 +3.8%** |
| `ep8-kimi-k3` | 🟢 +7.2% | 🟡 -2.2% | 🟥 -7.2% | 🟥 -4.9% | ⚪ +0.8% | 🟢
+4.5% | 🟢 +7.3% | 🟦 +1.7% | 🟢 +6.9% | 🟢 +5.7% | 🟢 +3.6% | 🟢 +5.2% | 🟢
+3.2% | **🟦 +1.7%** | **🟢 +4.0%** | **🟦 +2.3%** |
| **All MegaMoE geomean** | 🟦 +2.9% | 🟥 -6.3% | 🟡 -2.4% | 🟦 +1.2% | ⚪
+0.4% | 🟢 +7.8% | 🟢 +6.9% | ⚪ +0.2% | 🟢 +6.7% | 🟢 +4.2% | 🟩 +9.8% | 🟩
+9.2% | 🟢 +7.7% | **🟢 +3.1%** | **🟩 +8.9%** | **🟢 +4.6%** |

</details>

<details>
<summary>Raw 104-cell Split W4A16 C→A→A→C table (Native re-tuned,
`1896433d2` vs `76f90ef94`)</summary>

### native
| job | tokens | control us | candidate us | speedup | C1 / A1 / A2 / C2
us |
|---|---:|---:|---:|---:|---|
| ep-v3 | 1 | 28.400 | 26.232 | +8.26% | 28.384 / 26.209 / 26.256 /
28.416 |
| ep-v3 | 2 | 33.080 | 30.824 | +7.32% | 33.168 / 30.832 / 30.816 /
32.992 |
| ep-v3 | 4 | 47.696 | 43.544 | +9.54% | 47.809 / 43.568 / 43.520 /
47.584 |
| ep-v3 | 8 | 61.079 | 54.704 | +11.65% | 59.104 / 54.720 / 54.688 /
63.120 |
| ep-v3 | 16 | 67.592 | 64.536 | +4.74% | 67.536 / 64.529 / 64.544 /
67.648 |
| ep-v3 | 32 | 96.688 | 93.464 | +3.45% | 96.688 / 93.489 / 93.440 /
96.688 |
| ep-v3 | 64 | 126.280 | 123.385 | +2.35% | 126.529 / 123.520 / 123.249
/ 126.032 |
| ep-v3 | 128 | 131.344 | 126.552 | +3.79% | 131.392 / 126.464 / 126.640
/ 131.296 |
| ep-v3 | 256 | 137.369 | 135.064 | +1.71% | 137.168 / 135.088 / 135.040
/ 137.569 |
| ep-v3 | 512 | 145.553 | 139.624 | +4.25% | 145.377 / 139.665 / 139.584
/ 145.729 |
| ep-v3 | 4096 | 281.121 | 273.753 | +2.69% | 280.785 / 273.809 /
273.698 / 281.457 |
| ep-v3 | 8192 | 565.538 | 537.697 | +5.18% | 547.553 / 538.994 /
536.403 / 584.114 |
| ep-v3 | 16384 | 1142.270 | 1120.664 | +1.93% | 1171.556 / 1149.269 /
1092.772 / 1113.716 |
| tp-v3 | 1 | 27.064 | 22.080 | +22.57% | 27.056 / 22.080 / 22.080 /
27.072 |
| tp-v3 | 2 | 29.880 | 25.688 | +16.32% | 29.904 / 25.744 / 25.633 /
29.856 |
| tp-v3 | 4 | 33.808 | 32.016 | +5.60% | 33.808 / 32.033 / 32.000 /
33.808 |
| tp-v3 | 8 | 52.496 | 45.600 | +15.12% | 52.512 / 45.568 / 45.632 /
52.480 |
| tp-v3 | 16 | 73.368 | 65.016 | +12.85% | 73.425 / 65.104 / 64.929 /
73.312 |
| tp-v3 | 32 | 103.921 | 93.409 | +11.25% | 103.808 / 93.425 / 93.392 /
104.033 |
| tp-v3 | 64 | 137.585 | 121.401 | +13.33% | 137.617 / 121.473 / 121.330
/ 137.553 |
| tp-v3 | 128 | 146.137 | 129.889 | +12.51% | 146.130 / 129.889 /
129.889 / 146.145 |
| tp-v3 | 256 | 155.257 | 137.433 | +12.97% | 155.249 / 137.410 /
137.457 / 155.266 |
| tp-v3 | 512 | 173.209 | 156.761 | +10.49% | 173.233 / 156.817 /
156.705 / 173.185 |
| tp-v3 | 4096 | 475.844 | 450.923 | +5.53% | 475.892 / 450.995 /
450.851 / 475.796 |
| tp-v3 | 8192 | 866.954 | 810.430 | +6.97% | 860.856 / 811.078 /
809.783 / 873.095 |
| tp-v3 | 16384 | 1722.496 | 1633.787 | +5.43% | 1713.934 / 1647.597 /
1620.093 / 1731.101 |
| ep-v41-flash | 1 | 8.864 | 9.088 | -2.46% | 8.864 / 9.088 / 9.088 /
8.864 |
| ep-v41-flash | 2 | 20.257 | 18.560 | +9.14% | 20.257 / 18.560 / 18.560
/ 20.256 |
| ep-v41-flash | 4 | 36.416 | 32.712 | +11.32% | 36.448 / 32.768 /
32.656 / 36.385 |
| ep-v41-flash | 8 | 47.144 | 43.448 | +8.51% | 47.105 / 43.441 / 43.456
/ 47.184 |
| ep-v41-flash | 16 | 63.472 | 58.872 | +7.81% | 63.744 / 58.832 /
58.913 / 63.201 |
| ep-v41-flash | 32 | 118.416 | 114.401 | +3.51% | 118.240 / 114.465 /
114.336 / 118.592 |
| ep-v41-flash | 64 | 189.337 | 192.289 | -1.54% | 189.281 / 192.306 /
192.273 / 189.393 |
| ep-v41-flash | 128 | 252.617 | 249.761 | +1.14% | 252.242 / 249.522 /
250.001 / 252.993 |
| ep-v41-flash | 256 | 289.522 | 290.081 | -0.19% | 289.986 / 289.793 /
290.370 / 289.058 |
| ep-v41-flash | 512 | 293.938 | 293.466 | +0.16% | 293.810 / 293.474 /
293.457 / 294.065 |
| ep-v41-flash | 4096 | 434.962 | 421.370 | +3.23% | 435.859 / 422.259 /
420.482 / 434.066 |
| ep-v41-flash | 8192 | 703.449 | 649.273 | +8.34% | 710.517 / 653.012 /
645.556 / 696.452 |
| ep-v41-flash | 16384 | 1496.640 | 1463.655 | +2.25% | 1440.218 /
1453.817 / 1473.561 / 1555.273 |
| tp-v41-flash | 1 | 21.840 | 19.744 | +10.62% | 21.856 / 19.776 /
19.712 / 21.825 |
| tp-v41-flash | 2 | 25.320 | 23.512 | +7.69% | 25.296 / 23.488 / 23.536
/ 25.345 |
| tp-v41-flash | 4 | 37.568 | 38.101 | -1.40% | 37.537 / 38.609 / 37.601
/ 37.600 |
| tp-v41-flash | 8 | 59.736 | 51.704 | +15.53% | 59.776 / 51.712 /
51.696 / 59.696 |
| tp-v41-flash | 16 | 88.488 | 84.128 | +5.18% | 88.416 / 84.128 /
84.128 / 88.560 |
| tp-v41-flash | 32 | 138.144 | 129.448 | +6.72% | 138.400 / 129.376 /
129.520 / 137.889 |
| tp-v41-flash | 64 | 204.265 | 193.665 | +5.47% | 204.273 / 193.681 /
193.649 / 204.257 |
| tp-v41-flash | 128 | 276.545 | 256.609 | +7.77% | 276.561 / 256.881 /
256.337 / 276.529 |
| tp-v41-flash | 256 | 315.673 | 297.570 | +6.08% | 315.377 / 297.729 /
297.410 / 315.969 |
| tp-v41-flash | 512 | 323.241 | 307.297 | +5.19% | 323.410 / 307.250 /
307.346 / 323.074 |
| tp-v41-flash | 4096 | 539.258 | 519.763 | +3.75% | 538.482 / 512.227 /
527.410 / 540.034 |
| tp-v41-flash | 8192 | 890.691 | 932.443 | -4.48% | 894.917 / 931.524 /
933.364 / 886.484 |
| tp-v41-flash | 16384 | 1879.161 | 1767.561 | +6.31% | 1884.313 /
1788.888 / 1746.488 / 1874.023 |
| ep-kimi-k3 | 1 | 10.832 | 10.480 | +3.36% | 10.848 / 10.496 / 10.464 /
10.816 |
| ep-kimi-k3 | 2 | 25.928 | 23.320 | +11.18% | 25.920 / 23.344 / 23.296
/ 25.937 |
| ep-kimi-k3 | 4 | 52.351 | 49.184 | +6.44% | 53.696 / 49.153 / 49.216 /
51.040 |
| ep-kimi-k3 | 8 | 69.249 | 65.080 | +6.40% | 69.025 / 65.073 / 65.088 /
69.473 |
| ep-kimi-k3 | 16 | 101.761 | 96.608 | +5.33% | 101.697 / 96.193 /
97.025 / 101.825 |
| ep-kimi-k3 | 32 | 162.002 | 158.082 | +2.48% | 162.017 / 157.986 /
158.178 / 161.986 |
| ep-kimi-k3 | 64 | 221.786 | 219.018 | +1.26% | 221.682 / 218.769 /
219.266 / 221.890 |
| ep-kimi-k3 | 128 | 284.763 | 278.506 | +2.25% | 284.835 / 278.482 /
278.530 / 284.691 |
| ep-kimi-k3 | 256 | 325.443 | 312.819 | +4.04% | 325.315 / 312.771 /
312.866 / 325.571 |
| ep-kimi-k3 | 512 | 351.715 | 323.043 | +8.88% | 351.971 / 323.043 /
323.043 / 351.459 |
| ep-kimi-k3 | 4096 | 552.332 | 510.695 | +8.15% | 530.517 / 516.196 /
505.252 / 575.045 |
| ep-kimi-k3 | 8192 | 971.888 | 919.972 | +5.64% | 977.496 / 885.591 /
955.688 / 966.312 |
| ep-kimi-k3 | 16384 | 2005.832 | 1885.184 | +6.40% | 1999.681 /
1886.304 / 1884.064 / 2012.001 |
| tp-kimi-k3 | 1 | 25.632 | 20.672 | +23.99% | 25.633 / 20.704 / 20.640
/ 25.632 |
| tp-kimi-k3 | 2 | 35.416 | 28.024 | +26.38% | 35.392 / 28.017 / 28.032
/ 35.441 |
| tp-kimi-k3 | 4 | 47.144 | 38.296 | +23.10% | 46.976 / 38.304 / 38.288
/ 47.312 |
| tp-kimi-k3 | 8 | 73.280 | 62.856 | +16.58% | 72.977 / 62.800 / 62.912
/ 73.584 |
| tp-kimi-k3 | 16 | 107.057 | 95.193 | +12.46% | 107.249 / 95.137 /
95.248 / 106.865 |
| tp-kimi-k3 | 32 | 166.345 | 151.825 | +9.56% | 166.274 / 151.857 /
151.793 / 166.417 |
| tp-kimi-k3 | 64 | 239.033 | 220.737 | +8.29% | 239.138 / 220.673 /
220.801 / 238.929 |
| tp-kimi-k3 | 128 | 310.546 | 285.402 | +8.81% | 310.386 / 285.346 /
285.458 / 310.706 |
| tp-kimi-k3 | 256 | 350.762 | 324.226 | +8.18% | 350.834 / 324.210 /
324.241 / 350.690 |
| tp-kimi-k3 | 512 | 374.834 | 340.834 | +9.98% | 374.978 / 340.802 /
340.866 / 374.690 |
| tp-kimi-k3 | 4096 | 695.420 | 668.342 | +4.05% | 682.181 / 664.084 /
672.628 / 708.916 |
| tp-kimi-k3 | 8192 | 1227.600 | 1209.426 | +1.50% | 1180.216 / 1223.799
/ 1195.222 / 1276.887 |
| tp-kimi-k3 | 16384 | 2454.039 | 2371.661 | +3.47% | 2452.240 /
2370.589 / 2372.733 / 2455.839 |
| ep-nemo3-ultra | 1 | 23.680 | 22.640 | +4.59% | 23.680 / 22.624 /
22.656 / 23.680 |
| ep-nemo3-ultra | 2 | 27.904 | 25.824 | +8.05% | 28.032 / 25.824 /
25.824 / 27.776 |
| ep-nemo3-ultra | 4 | 39.040 | 34.824 | +12.11% | 38.912 / 34.992 /
34.656 / 39.169 |
| ep-nemo3-ultra | 8 | 47.552 | 44.488 | +6.89% | 47.552 / 44.480 /
44.497 / 47.552 |
| ep-nemo3-ultra | 16 | 81.888 | 78.592 | +4.19% | 81.953 / 78.657 /
78.528 / 81.825 |
| ep-nemo3-ultra | 32 | 95.824 | 92.840 | +3.21% | 95.872 / 92.561 /
93.120 / 95.776 |
| ep-nemo3-ultra | 64 | 125.312 | 120.288 | +4.18% | 125.312 / 120.320 /
120.257 / 125.312 |
| ep-nemo3-ultra | 128 | 135.472 | 125.560 | +7.89% | 135.824 / 125.233
/ 125.889 / 135.120 |
| ep-nemo3-ultra | 256 | 144.673 | 131.736 | +9.82% | 144.881 / 132.001
/ 131.472 / 144.464 |
| ep-nemo3-ultra | 512 | 156.857 | 142.672 | +9.94% | 156.865 / 142.608
/ 142.737 / 156.849 |
| ep-nemo3-ultra | 4096 | 396.113 | 376.053 | +5.33% | 395.745 / 374.242
/ 377.874 / 396.481 |
| ep-nemo3-ultra | 8192 | 709.595 | 682.339 | +3.99% | 708.963 / 691.091
/ 673.698 / 710.227 |
| ep-nemo3-ultra | 16384 | 1507.367 | 1382.474 | +9.03% | 1538.326 /
1405.909 / 1359.429 / 1477.031 |
| tp-nemo3-ultra | 1 | 24.464 | 19.968 | +22.51% | 24.512 / 19.969 /
19.967 / 24.416 |
| tp-nemo3-ultra | 2 | 32.416 | 25.824 | +25.53% | 32.416 / 25.856 /
25.792 / 32.416 |
| tp-nemo3-ultra | 4 | 41.969 | 35.584 | +17.94% | 41.953 / 35.584 /
35.584 / 41.985 |
| tp-nemo3-ultra | 8 | 58.200 | 51.360 | +13.32% | 58.240 / 51.312 /
51.408 / 58.160 |
| tp-nemo3-ultra | 16 | 83.465 | 75.240 | +10.93% | 83.441 / 75.216 /
75.264 / 83.489 |
| tp-nemo3-ultra | 32 | 110.320 | 101.032 | +9.19% | 110.304 / 101.088 /
100.977 / 110.337 |
| tp-nemo3-ultra | 64 | 133.305 | 122.712 | +8.63% | 133.377 / 122.704 /
122.720 / 133.233 |
| tp-nemo3-ultra | 128 | 143.304 | 131.985 | +8.58% | 143.344 / 132.001
/ 131.969 / 143.264 |
| tp-nemo3-ultra | 256 | 157.120 | 140.096 | +12.15% | 157.120 / 140.112
/ 140.080 / 157.120 |
| tp-nemo3-ultra | 512 | 167.505 | 160.273 | +4.51% | 167.585 / 160.161
/ 160.385 / 167.424 |
| tp-nemo3-ultra | 4096 | 507.002 | 496.873 | +2.04% | 507.474 / 497.729
/ 496.017 / 506.530 |
| tp-nemo3-ultra | 8192 | 929.749 | 910.995 | +2.06% | 933.107 / 903.474
/ 918.579 / 926.403 |
| tp-nemo3-ultra | 16384 | 1907.563 | 1889.741 | +0.94% | 1881.047 /
1921.175 / 1858.822 / 1934.454 |
job native ep-v3: decode=+5.13%, prefill=+3.26%
job native tp-v3: decode=+11.73%, prefill=+5.97%
job native ep-v41-flash: decode=+3.75%, prefill=+4.57%
job native tp-v41-flash: decode=+6.23%, prefill=+1.76%
job native ep-kimi-k3: decode=+4.61%, prefill=+6.73%
job native tp-kimi-k3: decode=+12.02%, prefill=+3.00%
job native ep-nemo3-ultra: decode=+7.24%, prefill=+6.10%
job native tp-nemo3-ultra: decode=+10.60%, prefill=+1.68%
geomean native tp decode 4-512: +10.12% over 32 cells
geomean native ep decode 4-512: +5.17% over 32 cells
geomean native all decode 4-512: +7.62% over 64 cells
geomean native tp prefill 4096-16384: +3.09% over 12 cells
geomean native ep prefill 4096-16384: +5.16% over 12 cells
geomean native all prefill 4096-16384: +4.12% over 24 cells
geomean native tp all >=4: +8.16% over 44 cells
geomean native ep all >=4: +5.17% over 44 cells
geomean native all all >=4: +6.65% over 88 cells

</details>

<details>
<summary>Raw 104-cell Split W4A16 C→A→A→C table (Frozen control tactics,
`1896433d2` vs `76f90ef94`)</summary>

### frozen
| job | tokens | control us | candidate us | speedup | C1 / A1 / A2 / C2
us |
|---|---:|---:|---:|---:|---|
| ep-v3 | 1 | 28.400 | 26.208 | +8.36% | 28.384 / 26.208 / 26.209 /
28.416 |
| ep-v3 | 2 | 33.080 | 30.640 | +7.96% | 33.168 / 30.625 / 30.656 /
32.992 |
| ep-v3 | 4 | 47.696 | 44.560 | +7.04% | 47.809 / 44.544 / 44.576 /
47.584 |
| ep-v3 | 8 | 61.079 | 54.752 | +11.56% | 59.104 / 54.688 / 54.817 /
63.120 |
| ep-v3 | 16 | 67.592 | 64.248 | +5.21% | 67.536 / 64.256 / 64.240 /
67.648 |
| ep-v3 | 32 | 96.688 | 93.424 | +3.49% | 96.688 / 93.505 / 93.344 /
96.688 |
| ep-v3 | 64 | 126.280 | 124.297 | +1.60% | 126.529 / 124.401 / 124.193
/ 126.032 |
| ep-v3 | 128 | 131.344 | 126.568 | +3.77% | 131.392 / 126.657 / 126.480
/ 131.296 |
| ep-v3 | 256 | 137.369 | 139.625 | -1.62% | 137.168 / 139.873 / 139.377
/ 137.569 |
| ep-v3 | 512 | 145.553 | 140.512 | +3.59% | 145.377 / 140.512 / 140.512
/ 145.729 |
| ep-v3 | 4096 | 281.121 | 273.161 | +2.91% | 280.785 / 273.345 /
272.976 / 281.457 |
| ep-v3 | 8192 | 565.538 | 537.474 | +5.22% | 547.553 / 537.875 /
537.074 / 584.114 |
| ep-v3 | 16384 | 1142.270 | 1114.923 | +2.45% | 1171.556 / 1108.613 /
1121.269 / 1113.716 |
| tp-v3 | 1 | 27.064 | 22.000 | +23.02% | 27.056 / 21.984 / 22.016 /
27.072 |
| tp-v3 | 2 | 29.880 | 25.832 | +15.67% | 29.904 / 25.824 / 25.840 /
29.856 |
| tp-v3 | 4 | 33.808 | 31.264 | +8.14% | 33.808 / 31.232 / 31.296 /
33.808 |
| tp-v3 | 8 | 52.496 | 45.616 | +15.08% | 52.512 / 45.520 / 45.712 /
52.480 |
| tp-v3 | 16 | 73.368 | 64.809 | +13.21% | 73.425 / 64.784 / 64.833 /
73.312 |
| tp-v3 | 32 | 103.921 | 93.473 | +11.18% | 103.808 / 93.377 / 93.569 /
104.033 |
| tp-v3 | 64 | 137.585 | 123.697 | +11.23% | 137.617 / 123.618 / 123.777
/ 137.553 |
| tp-v3 | 128 | 146.137 | 134.201 | +8.89% | 146.130 / 134.401 / 134.001
/ 146.145 |
| tp-v3 | 256 | 155.257 | 138.689 | +11.95% | 155.249 / 138.706 /
138.673 / 155.266 |
| tp-v3 | 512 | 173.209 | 162.953 | +6.29% | 173.233 / 162.977 / 162.929
/ 173.185 |
| tp-v3 | 4096 | 475.844 | 451.308 | +5.44% | 475.892 / 451.284 /
451.332 / 475.796 |
| tp-v3 | 8192 | 866.954 | 815.990 | +6.25% | 860.856 / 817.127 /
814.854 / 873.095 |
| tp-v3 | 16384 | 1722.496 | 1603.124 | +7.45% | 1713.934 / 1657.901 /
1550.156 / 1731.101 |
| ep-v41-flash | 1 | 8.864 | 8.856 | +0.09% | 8.864 / 8.848 / 8.864 /
8.864 |
| ep-v41-flash | 2 | 20.257 | 18.432 | +9.90% | 20.257 / 18.432 / 18.433
/ 20.256 |
| ep-v41-flash | 4 | 36.416 | 33.128 | +9.93% | 36.448 / 33.120 / 33.136
/ 36.385 |
| ep-v41-flash | 8 | 47.144 | 42.656 | +10.52% | 47.105 / 42.656 /
42.657 / 47.184 |
| ep-v41-flash | 16 | 63.472 | 60.088 | +5.63% | 63.744 / 59.984 /
60.192 / 63.201 |
| ep-v41-flash | 32 | 118.416 | 118.137 | +0.24% | 118.240 / 118.160 /
118.113 / 118.592 |
| ep-v41-flash | 64 | 189.337 | 189.369 | -0.02% | 189.281 / 189.489 /
189.249 / 189.393 |
| ep-v41-flash | 128 | 252.617 | 257.505 | -1.90% | 252.242 / 257.505 /
257.506 / 252.993 |
| ep-v41-flash | 256 | 289.522 | 291.097 | -0.54% | 289.986 / 291.266 /
290.929 / 289.058 |
| ep-v41-flash | 512 | 293.938 | 293.153 | +0.27% | 293.810 / 293.137 /
293.169 / 294.065 |
| ep-v41-flash | 4096 | 434.962 | 432.267 | +0.62% | 435.859 / 442.179 /
422.578 / 434.066 |
| ep-v41-flash | 8192 | 703.449 | 660.273 | +6.54% | 710.517 / 677.188 /
643.780 / 696.452 |
| ep-v41-flash | 16384 | 1496.640 | 1475.463 | +1.44% | 1440.218 /
1470.281 / 1480.664 / 1555.273 |
| tp-v41-flash | 1 | 21.840 | 19.456 | +12.26% | 21.856 / 19.424 /
19.487 / 21.825 |
| tp-v41-flash | 2 | 25.320 | 22.832 | +10.90% | 25.296 / 22.816 /
22.849 / 25.345 |
| tp-v41-flash | 4 | 37.568 | 34.272 | +9.62% | 37.537 / 34.273 / 34.272
/ 37.600 |
| tp-v41-flash | 8 | 59.736 | 53.216 | +12.25% | 59.776 / 53.216 /
53.216 / 59.696 |
| tp-v41-flash | 16 | 88.488 | 84.712 | +4.46% | 88.416 / 84.928 /
84.496 / 88.560 |
| tp-v41-flash | 32 | 138.144 | 127.672 | +8.20% | 138.400 / 127.600 /
127.744 / 137.889 |
| tp-v41-flash | 64 | 204.265 | 192.729 | +5.99% | 204.273 / 192.961 /
192.497 / 204.257 |
| tp-v41-flash | 128 | 276.545 | 257.937 | +7.21% | 276.561 / 257.953 /
257.921 / 276.529 |
| tp-v41-flash | 256 | 315.673 | 297.753 | +6.02% | 315.377 / 298.001 /
297.506 / 315.969 |
| tp-v41-flash | 512 | 323.241 | 306.985 | +5.30% | 323.410 / 306.977 /
306.993 / 323.074 |
| tp-v41-flash | 4096 | 539.258 | 515.722 | +4.56% | 538.482 / 516.370 /
515.074 / 540.034 |
| tp-v41-flash | 8192 | 890.691 | 874.170 | +1.89% | 894.917 / 875.813 /
872.530 / 886.484 |
| tp-v41-flash | 16384 | 1879.161 | 1806.001 | +4.05% | 1884.313 /
1813.530 / 1798.504 / 1874.023 |
| ep-kimi-k3 | 1 | 10.832 | 10.088 | +7.38% | 10.848 / 10.096 / 10.080 /
10.816 |
| ep-kimi-k3 | 2 | 25.928 | 23.560 | +10.05% | 25.920 / 23.537 / 23.584
/ 25.937 |
| ep-kimi-k3 | 4 | 52.351 | 49.032 | +6.77% | 53.696 / 49.041 / 49.024 /
51.040 |
| ep-kimi-k3 | 8 | 69.249 | 63.929 | +8.32% | 69.025 / 63.968 / 63.889 /
69.473 |
| ep-kimi-k3 | 16 | 101.761 | 96.473 | +5.48% | 101.697 / 96.513 /
96.433 / 101.825 |
| ep-kimi-k3 | 32 | 162.002 | 158.265 | +2.36% | 162.017 / 157.986 /
158.545 / 161.986 |
| ep-kimi-k3 | 64 | 221.786 | 219.938 | +0.84% | 221.682 / 219.953 /
219.922 / 221.890 |
| ep-kimi-k3 | 128 | 284.763 | 278.570 | +2.22% | 284.835 / 278.146 /
278.994 / 284.691 |
| ep-kimi-k3 | 256 | 325.443 | 314.155 | +3.59% | 325.315 / 313.987 /
314.322 / 325.571 |
| ep-kimi-k3 | 512 | 351.715 | 331.194 | +6.20% | 351.971 / 331.410 /
330.978 / 351.459 |
| ep-kimi-k3 | 4096 | 552.332 | 496.716 | +11.20% | 530.517 / 496.020 /
497.412 / 575.045 |
| ep-kimi-k3 | 8192 | 971.888 | 967.473 | +0.46% | 977.496 / 973.001 /
961.976 / 966.312 |
| ep-kimi-k3 | 16384 | 2005.832 | 1899.192 | +5.61% | 1999.681 /
1877.264 / 1921.376 / 2012.001 |
| tp-kimi-k3 | 1 | 25.632 | 20.792 | +23.28% | 25.633 / 20.800 / 20.784
/ 25.632 |
| tp-kimi-k3 | 2 | 35.416 | 28.840 | +22.80% | 35.392 / 28.832 / 28.848
/ 35.441 |
| tp-kimi-k3 | 4 | 47.144 | 39.616 | +19.00% | 46.976 / 39.649 / 39.584
/ 47.312 |
| tp-kimi-k3 | 8 | 73.280 | 61.224 | +19.69% | 72.977 / 61.217 / 61.232
/ 73.584 |
| tp-kimi-k3 | 16 | 107.057 | 95.425 | +12.19% | 107.249 / 95.329 /
95.521 / 106.865 |
| tp-kimi-k3 | 32 | 166.345 | 152.664 | +8.96% | 166.274 / 152.784 /
152.544 / 166.417 |
| tp-kimi-k3 | 64 | 239.033 | 222.122 | +7.61% | 239.138 / 222.081 /
222.162 / 238.929 |
| tp-kimi-k3 | 128 | 310.546 | 290.553 | +6.88% | 310.386 / 290.401 /
290.706 / 310.706 |
| tp-kimi-k3 | 256 | 350.762 | 325.258 | +7.84% | 350.834 / 325.363 /
325.154 / 350.690 |
| tp-kimi-k3 | 512 | 374.834 | 352.194 | +6.43% | 374.978 / 351.954 /
352.434 / 374.690 |
| tp-kimi-k3 | 4096 | 695.420 | 669.212 | +3.92% | 682.181 / 672.484 /
665.956 / 708.916 |
| tp-kimi-k3 | 8192 | 1227.600 | 1248.434 | -1.67% | 1180.216 / 1260.007
/ 1236.967 / 1276.887 |
| tp-kimi-k3 | 16384 | 2454.039 | 2371.765 | +3.47% | 2452.240 /
2373.727 / 2369.805 / 2455.839 |
| ep-nemo3-ultra | 1 | 23.680 | 22.016 | +7.56% | 23.680 / 22.016 /
22.016 / 23.680 |
| ep-nemo3-ultra | 2 | 27.904 | 26.120 | +6.83% | 28.032 / 26.113 /
26.128 / 27.776 |
| ep-nemo3-ultra | 4 | 39.040 | 35.560 | +9.79% | 38.912 / 35.520 /
35.600 / 39.169 |
| ep-nemo3-ultra | 8 | 47.552 | 44.576 | +6.68% | 47.552 / 44.672 /
44.480 / 47.552 |
| ep-nemo3-ultra | 16 | 81.888 | 79.936 | +2.44% | 81.953 / 79.808 /
80.064 / 81.825 |
| ep-nemo3-ultra | 32 | 95.824 | 92.736 | +3.33% | 95.872 / 92.784 /
92.689 / 95.776 |
| ep-nemo3-ultra | 64 | 125.312 | 121.017 | +3.55% | 125.312 / 120.977 /
121.057 / 125.312 |
| ep-nemo3-ultra | 128 | 135.472 | 125.344 | +8.08% | 135.824 / 125.344
/ 125.345 / 135.120 |
| ep-nemo3-ultra | 256 | 144.673 | 132.560 | +9.14% | 144.881 / 132.624
/ 132.497 / 144.464 |
| ep-nemo3-ultra | 512 | 156.857 | 144.121 | +8.84% | 156.865 / 144.176
/ 144.065 / 156.849 |
| ep-nemo3-ultra | 4096 | 396.113 | 375.033 | +5.62% | 395.745 / 375.025
/ 375.042 / 396.481 |
| ep-nemo3-ultra | 8192 | 709.595 | 686.904 | +3.30% | 708.963 / 704.147
/ 670.083 / 710.227 |
| ep-nemo3-ultra | 16384 | 1507.367 | 1425.703 | +5.73% | 1538.326 /
1433.670 / 1417.781 / 1477.031 |
| tp-nemo3-ultra | 1 | 24.464 | 20.400 | +19.92% | 24.512 / 20.368 /
20.432 / 24.416 |
| tp-nemo3-ultra | 2 | 32.416 | 27.864 | +16.34% | 32.416 / 27.872 /
27.856 / 32.416 |
| tp-nemo3-ultra | 4 | 41.969 | 36.384 | +15.35% | 41.953 / 36.416 /
36.352 / 41.985 |
| tp-nemo3-ultra | 8 | 58.200 | 50.920 | +14.30% | 58.240 / 50.928 /
50.912 / 58.160 |
| tp-nemo3-ultra | 16 | 83.465 | 74.744 | +11.67% | 83.441 / 74.721 /
74.768 / 83.489 |
| tp-nemo3-ultra | 32 | 110.320 | 100.448 | +9.83% | 110.304 / 100.337 /
100.560 / 110.337 |
| tp-nemo3-ultra | 64 | 133.305 | 123.112 | +8.28% | 133.377 / 123.136 /
123.089 / 133.233 |
| tp-nemo3-ultra | 128 | 143.304 | 131.784 | +8.74% | 143.344 / 131.808
/ 131.761 / 143.264 |
| tp-nemo3-ultra | 256 | 157.120 | 149.712 | +4.95% | 157.120 / 149.696
/ 149.728 / 157.120 |
| tp-nemo3-ultra | 512 | 167.505 | 162.240 | +3.24% | 167.585 / 162.208
/ 162.272 / 167.424 |
| tp-nemo3-ultra | 4096 | 507.002 | 506.954 | +0.01% | 507.474 / 497.618
/ 516.466 / 506.530 |
| tp-nemo3-ultra | 8192 | 929.749 | 901.786 | +3.10% | 933.107 / 900.883
/ 902.691 / 926.403 |
| tp-nemo3-ultra | 16384 | 1907.563 | 1897.481 | +0.53% | 1881.047 /
1901.734 / 1893.238 / 1934.454 |
job frozen ep-v3: decode=+4.27%, prefill=+3.52%
job frozen tp-v3: decode=+10.71%, prefill=+6.37%
job frozen ep-v41-flash: decode=+2.91%, prefill=+2.83%
job frozen tp-v41-flash: decode=+7.35%, prefill=+3.49%
job frozen ep-kimi-k3: decode=+4.44%, prefill=+5.67%
job frozen tp-kimi-k3: decode=+10.96%, prefill=+1.87%
job frozen ep-nemo3-ultra: decode=+6.44%, prefill=+4.88%
job frozen tp-nemo3-ultra: decode=+9.47%, prefill=+1.20%
geomean frozen tp decode 4-512: +9.62% over 32 cells
geomean frozen ep decode 4-512: +4.51% over 32 cells
geomean frozen all decode 4-512: +7.03% over 64 cells
geomean frozen tp prefill 4096-16384: +3.22% over 12 cells
geomean frozen ep prefill 4096-16384: +4.22% over 12 cells
geomean frozen all prefill 4096-16384: +3.72% over 24 cells
geomean frozen tp all >=4: +7.83% over 44 cells
geomean frozen ep all >=4: +4.43% over 44 cells
geomean frozen all all >=4: +6.12% over 88 cells

</details>

<details>
<summary>Raw 104-cell Split W4A16 cluster-sync overhead audit (Frozen
tactics, pre-fix `b301832b4` vs `1896433d2`)</summary>

### frozen
| job | tokens | control us | candidate us | speedup | C1 / A1 / A2 / C2
us |
|---|---:|---:|---:|---:|---|
| ep-v3 | 1 | 27.056 | 27.040 | +0.06% | 27.040 / 27.040 / 27.040 /
27.072 |
| ep-v3 | 2 | 31.024 | 31.040 | -0.05% | 31.040 / 31.040 / 31.041 /
31.008 |
| ep-v3 | 4 | 45.352 | 45.480 | -0.28% | 45.312 / 45.505 / 45.456 /
45.393 |
| ep-v3 | 8 | 54.973 | 54.144 | +1.53% | 55.552 / 54.192 / 54.096 /
54.400 |
| ep-v3 | 16 | 64.729 | 64.744 | -0.02% | 64.705 / 64.768 / 64.720 /
64.752 |
| ep-v3 | 32 | 93.456 | 93.392 | +0.07% | 93.472 / 93.408 / 93.376 /
93.440 |
| ep-v3 | 64 | 124.424 | 124.257 | +0.13% | 124.433 / 124.225 / 124.288
/ 124.416 |
| ep-v3 | 128 | 127.288 | 127.232 | +0.04% | 127.313 / 127.217 / 127.248
/ 127.264 |
| ep-v3 | 256 | 135.088 | 135.120 | -0.02% | 135.056 / 135.089 / 135.152
/ 135.121 |
| ep-v3 | 512 | 139.681 | 139.616 | +0.05% | 139.777 / 139.680 / 139.552
/ 139.585 |
| ep-v3 | 4096 | 273.337 | 273.944 | -0.22% | 273.521 / 273.984 /
273.904 / 273.153 |
| ep-v3 | 8192 | 547.926 | 569.920 | -3.86% | 539.859 / 570.225 /
569.615 / 556.115 |
| ep-v3 | 16384 | 1115.380 | 1096.660 | +1.71% | 1116.277 / 1100.035 /
1093.295 / 1114.484 |
| tp-v3 | 1 | 21.824 | 21.888 | -0.29% | 21.824 / 21.857 / 21.920 /
21.825 |
| tp-v3 | 2 | 25.464 | 25.464 | +0.00% | 25.456 / 25.521 / 25.408 /
25.472 |
| tp-v3 | 4 | 31.465 | 31.456 | +0.03% | 31.457 / 31.424 / 31.488 /
31.473 |
| tp-v3 | 8 | 45.472 | 45.488 | -0.04% | 45.472 / 45.441 / 45.536 /
45.472 |
| tp-v3 | 16 | 64.808 | 64.760 | +0.07% | 64.816 / 64.784 / 64.737 /
64.800 |
| tp-v3 | 32 | 94.320 | 94.209 | +0.12% | 94.401 / 94.273 / 94.145 /
94.240 |
| tp-v3 | 64 | 122.689 | 122.720 | -0.03% | 122.753 / 122.657 / 122.785
/ 122.624 |
| tp-v3 | 128 | 129.953 | 130.001 | -0.04% | 129.953 / 129.953 / 130.049
/ 129.953 |
| tp-v3 | 256 | 137.897 | 137.889 | +0.01% | 137.969 / 137.874 / 137.904
/ 137.825 |
| tp-v3 | 512 | 156.569 | 156.513 | +0.04% | 156.561 / 156.481 / 156.544
/ 156.577 |
| tp-v3 | 4096 | 451.907 | 451.882 | +0.01% | 452.516 / 451.731 /
452.034 / 451.298 |
| tp-v3 | 8192 | 804.068 | 807.547 | -0.43% | 793.958 / 800.198 /
814.963 / 814.307 |
| tp-v3 | 16384 | 1575.766 | 1598.960 | -1.45% | 1567.309 / 1591.500 /
1606.454 / 1584.269 |
| ep-v41-flash | 1 | 8.896 | 8.880 | +0.18% | 8.896 / 8.896 / 8.864 /
8.896 |
| ep-v41-flash | 2 | 18.248 | 18.280 | -0.17% | 18.240 / 18.320 / 18.240
/ 18.257 |
| ep-v41-flash | 4 | 33.256 | 33.097 | +0.48% | 33.184 / 33.057 / 33.136
/ 33.328 |
| ep-v41-flash | 8 | 43.272 | 43.384 | -0.26% | 43.296 / 43.377 / 43.392
/ 43.248 |
| ep-v41-flash | 16 | 58.864 | 58.817 | +0.08% | 58.992 / 58.816 /
58.817 / 58.736 |
| ep-v41-flash | 32 | 114.584 | 114.512 | +0.06% | 114.625 / 114.656 /
114.368 / 114.544 |
| ep-v41-flash | 64 | 192.632 | 192.296 | +0.17% | 192.705 / 192.321 /
192.272 / 192.560 |
| ep-v41-flash | 128 | 254.753 | 254.857 | -0.04% | 254.642 / 255.090 /
254.625 / 254.864 |
| ep-v41-flash | 256 | 288.873 | 288.761 | +0.04% | 288.946 / 288.450 /
289.072 / 288.800 |
| ep-v41-flash | 512 | 293.889 | 293.729 | +0.05% | 294.034 / 293.554 /
293.904 / 293.745 |
| ep-v41-flash | 4096 | 419.269 | 429.430 | -2.37% | 417.203 / 418.322 /
440.832 / 421.346 |
| ep-v41-flash | 8192 | 663.269 | 645.048 | +2.82% | 678.308 / 643.268 /
646.833 / 648.563 |
| ep-v41-flash | 16384 | 1433.737 | 1494.845 | -4.09% | 1438.039 /
1494.952 / 1494.739 / 1429.448 |
| tp-v41-flash | 1 | 19.456 | 19.472 | -0.08% | 19.456 / 19.520 / 19.424
/ 19.456 |
| tp-v41-flash | 2 | 23.136 | 23.120 | +0.07% | 23.168 / 23.168 / 23.072
/ 23.104 |
| tp-v41-flash | 4 | 36.032 | 39.440 | -8.64% | 36.064 / 39.312 / 39.568
/ 36.000 |
| tp-v41-flash | 8 | 51.760 | 51.832 | -0.14% | 51.776 / 51.856 / 51.809
/ 51.744 |
| tp-v41-flash | 16 | 85.424 | 85.336 | +0.10% | 85.441 / 85.408 /
85.264 / 85.408 |
| tp-v41-flash | 32 | 129.488 | 129.408 | +0.06% | 129.504 / 129.441 /
129.376 / 129.472 |
| tp-v41-flash | 64 | 193.704 | 193.696 | +0.00% | 193.696 / 193.760 /
193.633 / 193.712 |
| tp-v41-flash | 128 | 256.576 | 256.761 | -0.07% | 256.961 / 256.689 /
256.833 / 256.192 |
| tp-v41-flash | 256 | 297.272 | 297.393 | -0.04% | 296.977 / 297.617 /
297.169 / 297.568 |
| tp-v41-flash | 512 | 307.081 | 307.353 | -0.09% | 306.786 / 307.474 /
307.233 / 307.376 |
| tp-v41-flash | 4096 | 511.102 | 511.337 | -0.05% | 509.283 / 512.290 /
510.385 / 512.928 |
| tp-v41-flash | 8192 | 864.812 | 877.074 | -1.40% | 841.109 / 889.107 /
865.203 / 889.183 |
| tp-v41-flash | 16384 | 1815.050 | 1815.560 | -0.03% | 1798.681 /
1806.487 / 1824.678 / 1831.568 |
| ep-kimi-k3 | 1 | 10.048 | 10.032 | +0.16% | 10.080 / 9.984 / 10.080 /
10.016 |
| ep-kimi-k3 | 2 | 23.880 | 23.968 | -0.37% | 23.872 / 24.000 / 23.936 /
23.889 |
| ep-kimi-k3 | 4 | 48.352 | 48.192 | +0.33% | 48.256 / 48.160 / 48.224 /
48.448 |
| ep-kimi-k3 | 8 | 65.105 | 65.160 | -0.08% | 65.153 / 65.232 / 65.088 /
65.056 |
| ep-kimi-k3 | 16 | 95.584 | 95.441 | +0.15% | 95.520 / 95.473 / 95.409
/ 95.648 |
| ep-kimi-k3 | 32 | 157.905 | 157.937 | -0.02% | 157.985 / 157.890 /
157.984 / 157.826 |
| ep-kimi-k3 | 64 | 218.874 | 218.849 | +0.01% | 218.850 / 218.850 /
218.849 / 218.898 |
| ep-kimi-k3 | 128 | 278.346 | 278.713 | -0.13% | 277.970 / 278.114 /
279.313 / 278.723 |
| ep-kimi-k3 | 256 | 312.859 | 313.033 | -0.06% | 312.546 / 313.394 /
312.673 / 313.171 |
| ep-kimi-k3 | 512 | 323.067 | 323.289 | -0.07% | 323.187 / 323.218 /
323.361 / 322.947 |
| ep-kimi-k3 | 4096 | 515.239 | 516.695 | -0.28% | 499.845 / 518.804 /
514.594 / 531.108 |
| ep-kimi-k3 | 8192 | 907.489 | 874.723 | +3.75% | 960.792 / 865.366 /
884.180 / 857.143 |
| ep-kimi-k3 | 16384 | 1884.808 | 1883.036 | +0.09% | 1885.024 /
1872.127 / 1894.008 / 1884.592 |
| tp-kimi-k3 | 1 | 20.640 | 20.656 | -0.08% | 20.608 / 20.672 / 20.640 /
20.672 |
| tp-kimi-k3 | 2 | 27.081 | 27.136 | -0.20% | 27.056 / 27.137 / 27.136 /
27.105 |
| tp-kimi-k3 | 4 | 39.519 | 39.808 | -0.73% | 39.264 / 39.824 / 39.792 /
39.776 |
| tp-kimi-k3 | 8 | 62.240 | 61.816 | +0.69% | 62.561 / 61.809 / 61.823 /
61.921 |
| tp-kimi-k3 | 16 | 95.713 | 95.600 | +0.12% | 95.873 / 95.585 / 95.616
/ 95.553 |
| tp-kimi-k3 | 32 | 151.728 | 151.872 | -0.09% | 151.825 / 151.825 /
151.920 / 151.632 |
| tp-kimi-k3 | 64 | 219.880 | 219.864 | +0.01% | 219.969 / 219.825 /
219.904 / 219.792 |
| tp-kimi-k3 | 128 | 285.425 | 285.273 | +0.05% | 285.474 / 285.250 /
285.296 / 285.376 |
| tp-kimi-k3 | 256 | 323.817 | 323.953 | -0.04% | 323.858 / 323.906 /
324.000 / 323.776 |
| tp-kimi-k3 | 512 | 341.833 | 341.809 | +0.01% | 341.634 / 341.745 /
341.873 / 342.033 |
| tp-kimi-k3 | 4096 | 655.851 | 644.073 | +1.83% | 643.075 / 642.867 /
645.281 / 668.881 |
| tp-kimi-k3 | 8192 | 1259.680 | 1237.584 | +1.79% | 1252.599 / 1232.182
/ 1243.010 / 1266.802 |
| tp-kimi-k3 | 16384 | 2374.198 | 2368.863 | +0.23% | 2371.916 /
2373.973 / 2363.764 / 2376.483 |
| ep-nemo3-ultra | 1 | 22.288 | 22.320 | -0.14% | 22.272 / 22.336 /
22.304 / 22.304 |
| ep-nemo3-ultra | 2 | 25.568 | 25.560 | +0.03% | 25.568 / 25.551 /
25.568 / 25.568 |
| ep-nemo3-ultra | 4 | 34.992 | 34.984 | +0.02% | 34.977 / 34.976 /
34.992 / 35.008 |
| ep-nemo3-ultra | 8 | 43.528 | 43.472 | +0.13% | 43.504 / 43.520 /
43.424 / 43.552 |
| ep-nemo3-ultra | 16 | 78.112 | 78.208 | -0.12% | 78.129 / 78.176 /
78.240 / 78.097 |
| ep-nemo3-ultra | 32 | 93.128 | 93.088 | +0.04% | 93.056 / 93.057 /
93.119 / 93.200 |
| ep-nemo3-ultra | 64 | 120.920 | 121.016 | -0.08% | 120.800 / 120.977 /
121.056 / 121.040 |
| ep-nemo3-ultra | 128 | 125.136 | 125.488 | -0.28% | 125.329 / 125.424
/ 125.552 / 124.944 |
| ep-nemo3-ultra | 256 | 131.649 | 132.008 | -0.27% | 131.665 / 132.177
/ 131.840 / 131.632 |
| ep-nemo3-ultra | 512 | 142.248 | 142.704 | -0.32% | 142.209 / 142.225
/ 143.184 / 142.288 |
| ep-nemo3-ultra | 4096 | 376.663 | 375.200 | +0.39% | 377.777 / 375.169
/ 375.231 / 375.552 |
| ep-nemo3-ultra | 8192 | 688.710 | 666.466 | +3.34% | 699.602 / 669.618
/ 663.328 / 677.987 |
| ep-nemo3-ultra | 16384 | 1432.468 | 1433.250 | -0.05% | 1447.062 /
1432.549 / 1433.952 / 1418.022 |
| tp-nemo3-ultra | 1 | 20.160 | 20.144 | +0.08% | 20.160 / 20.128 /
20.160 / 20.160 |
| tp-nemo3-ultra | 2 | 27.400 | 27.392 | +0.03% | 27.376 / 27.392 /
27.392 / 27.424 |
| tp-nemo3-ultra | 4 | 35.696 | 35.696 | -0.00% | 35.776 / 35.681 /
35.712 / 35.616 |
| tp-nemo3-ultra | 8 | 51.968 | 51.944 | +0.05% | 51.936 / 51.936 /
51.952 / 52.000 |
| tp-nemo3-ultra | 16 | 75.064 | 75.216 | -0.20% | 75.120 / 75.232 /
75.200 / 75.009 |
| tp-nemo3-ultra | 32 | 100.232 | 100.304 | -0.07% | 100.032 / 100.337 /
100.272 / 100.432 |
| tp-nemo3-ultra | 64 | 122.704 | 122.648 | +0.05% | 122.816 / 122.657 /
122.639 / 122.592 |
| tp-nemo3-ultra | 128 | 132.121 | 132.087 | +0.03% | 132.081 / 132.064
/ 132.111 / 132.161 |
| tp-nemo3-ultra | 256 | 140.512 | 140.416 | +0.07% | 140.609 / 140.321
/ 140.512 / 140.417 |
| tp-nemo3-ultra | 512 | 160.120 | 160.224 | -0.06% | 160.112 / 160.353
/ 160.096 / 160.129 |
| tp-nemo3-ultra | 4096 | 495.904 | 496.351 | -0.09% | 494.753 / 495.185
/ 497.519 / 497.058 |
| tp-nemo3-ultra | 8192 | 906.042 | 895.736 | +1.15% | 907.331 / 904.290
/ 887.263 / 904.755 |
| tp-nemo3-ultra | 16384 | 1886.552 | 1889.153 | -0.14% | 1895.493 /
1890.053 / 1888.255 / 1877.654 |
job frozen ep-v3: decode=+0.19%, prefill=-0.82%
job frozen tp-v3: decode=+0.02%, prefill=-0.63%
job frozen ep-v41-flash: decode=+0.07%, prefill=-1.25%
job frozen tp-v41-flash: decode=-1.14%, prefill=-0.49%
job frozen ep-kimi-k3: decode=+0.02%, prefill=+1.17%
job frozen tp-kimi-k3: decode=+0.00%, prefill=+1.28%
job frozen ep-nemo3-ultra: decode=-0.11%, prefill=+1.21%
job frozen tp-nemo3-ultra: decode=-0.02%, prefill=+0.31%
geomean frozen tp decode 4-512: -0.29% over 32 cells
geomean frozen ep decode 4-512: +0.04% over 32 cells
geomean frozen all decode 4-512: -0.12% over 64 cells
geomean frozen tp prefill 4096-16384: +0.11% over 12 cells
geomean frozen ep prefill 4096-16384: +0.07% over 12 cells
geomean frozen all prefill 4096-16384: +0.09% over 24 cells
geomean frozen tp all >=4: -0.18% over 44 cells
geomean frozen ep all >=4: +0.05% over 44 cells
geomean frozen all all >=4: -0.06% over 88 cells

</details>

<details>
<summary>Raw 39-cell MegaMoE real-EP C→A→A→C table (`b301832b4` vs
`76f90ef94`)</summary>

| preset | tokens | control us | candidate us | speedup | C1 / A1 / A2 /
C2 us |
|---|---:|---:|---:|---:|---|
| `ep8-v3` | 1 | 80.113 | 87.455 | -8.40% | 81.216 / 95.681 / 79.936 /
79.024 |
| `ep8-v3` | 2 | 91.849 | 92.195 | -0.38% | 87.905 / 93.809 / 90.609 /
95.969 |
| `ep8-v3` | 4 | 107.704 | 109.153 | -1.33% | 107.425 / 109.217 /
109.089 / 107.984 |
| `ep8-v3` | 8 | 127.487 | 116.231 | +9.68% | 126.737 / 118.224 /
114.272 / 128.241 |
| `ep8-v3` | 16 | 136.643 | 133.213 | +2.58% | 137.921 / 136.017 /
130.466 / 135.377 |
| `ep8-v3` | 32 | 165.009 | 150.544 | +9.61% | 164.513 / 149.809 /
151.282 / 165.506 |
| `ep8-v3` | 64 | 179.082 | 169.288 | +5.79% | 183.536 / 176.034 /
162.801 / 174.737 |
| `ep8-v3` | 128 | 174.414 | 180.218 | -3.22% | 177.986 / 185.905 /
174.705 / 170.914 |
| `ep8-v3` | 256 | 190.292 | 173.258 | +9.83% | 187.923 / 171.665 /
174.866 / 192.690 |
| `ep8-v3` | 512 | 197.139 | 190.656 | +3.40% | 198.625 / 192.578 /
188.753 / 195.665 |
| `ep8-v3` | 4096 | 469.052 | 396.858 | +18.19% | 468.611 / 396.979 /
396.738 / 469.493 |
| `ep8-v3` | 8192 | 787.423 | 675.389 | +16.59% | 786.825 / 686.837 /
664.131 / 788.021 |
| `ep8-v3` | 16384 | 1478.554 | 1261.180 | +17.24% | 1467.064 / 1258.999
/ 1263.365 / 1490.133 |
| `ep4-v41-flash` | 1 | 75.704 | 68.342 | +10.77% | 75.314 / 71.233 /
65.569 / 76.097 |
| `ep4-v41-flash` | 2 | 69.444 | 82.265 | -15.59% | 67.232 / 82.482 /
82.049 / 71.729 |
| `ep4-v41-flash` | 4 | 93.821 | 92.424 | +1.51% | 98.751 / 92.241 /
92.608 / 89.137 |
| `ep4-v41-flash` | 8 | 106.217 | 106.852 | -0.59% | 106.512 / 98.465 /
115.953 / 105.922 |
| `ep4-v41-flash` | 16 | 138.540 | 141.587 | -2.15% | 147.441 / 137.713
/ 145.569 / 130.177 |
| `ep4-v41-flash` | 32 | 199.985 | 182.859 | +9.37% | 198.193 / 179.985
/ 185.779 / 201.794 |
| `ep4-v41-flash` | 64 | 268.396 | 249.530 | +7.56% | 278.019 / 249.490
/ 249.571 / 259.107 |
| `ep4-v41-flash` | 128 | 332.362 | 325.382 | +2.15% | 335.651 / 318.341
/ 332.579 / 329.106 |
| `ep4-v41-flash` | 256 | 354.145 | 342.379 | +3.44% | 359.766 / 342.483
/ 342.275 / 348.611 |
| `ep4-v41-flash` | 512 | 371.955 | 359.044 | +3.60% | 380.850 / 362.517
/ 355.605 / 363.268 |
| `ep4-v41-flash` | 4096 | 551.196 | 510.194 | +8.04% | 551.991 /
503.013 / 517.477 / 550.402 |
| `ep4-v41-flash` | 8192 | 903.264 | 850.047 | +6.26% | 890.312 /
831.447 / 869.064 / 916.405 |
| `ep4-v41-flash` | 16384 | 1691.903 | 1637.088 | +3.35% | 1686.408 /
1634.677 / 1639.502 / 1697.415 |
| `ep8-kimi-k3` | 1 | 93.952 | 87.613 | +7.24% | 93.937 / 92.241 /
83.217 / 93.968 |
| `ep8-kimi-k3` | 2 | 105.429 | 107.817 | -2.22% | 110.656 / 106.545 /
109.105 / 100.449 |
| `ep8-kimi-k3` | 4 | 112.584 | 121.380 | -7.25% | 108.593 / 119.169 /
123.633 / 116.721 |
| `ep8-kimi-k3` | 8 | 137.836 | 144.915 | -4.89% | 134.321 / 141.649 /
148.257 / 141.442 |
| `ep8-kimi-k3` | 16 | 149.710 | 148.469 | +0.84% | 153.937 / 155.074 /
142.146 / 145.600 |
| `ep8-kimi-k3` | 32 | 231.977 | 222.065 | +4.46% | 232.482 / 220.019 /
224.131 / 231.474 |
| `ep8-kimi-k3` | 64 | 321.619 | 299.706 | +7.31% | 321.636 / 300.162 /
299.250 / 321.602 |
| `ep8-kimi-k3` | 128 | 374.178 | 367.958 | +1.69% | 370.611 / 376.994 /
359.138 / 377.780 |
| `ep8-kimi-k3` | 256 | 404.026 | 378.056 | +6.87% | 401.060 / 375.138 /
380.997 / 407.014 |
| `ep8-kimi-k3` | 512 | 413.826 | 391.403 | +5.73% | 410.916 / 387.825 /
395.014 / 416.757 |
| `ep8-kimi-k3` | 4096 | 610.990 | 589.583 | +3.63% | 609.908 / 585.651
/ 593.541 / 612.073 |
| `ep8-kimi-k3` | 8192 | 1101.085 | 1047.018 | +5.16% | 1104.041 /
1054.807 / 1039.286 / 1098.137 |
| `ep8-kimi-k3` | 16384 | 2116.674 | 2050.909 | +3.21% | 2109.981 /
2039.165 / 2062.720 / 2123.389 |

</details>

---

## 🧪 Verification & Limitations

- **Bit-exact cross-tree & stress audits:**
- Split W4A16: **0 bit diffs** (`max_abs=0.0`) across all **104/104**
cells (8 jobs × 13 token buckets, `T=1..16384`), plus
`raster_along_m=False` (1-CTA & 2-CTA, PDL `False`/`True`) and bit-exact
`assert_w4a16_bits` in
`test_dynamic_counter_concurrent_streams_and_graphs[False/True]`.
- Cluster-sync ping-pong bank verification at `1896433d2`: exhaustive
state-machine proof across all claim counts `C=0..500` (lockstep,
max-lead, skewed schedules; 0 races, 0 deadlocks, 0 unawaited arrivals)
+ 7 boundary-wave 2-CTA GPU stress cases (`C<8` through `C~70`, ReLU2 &
SwiGLU, both `raster_along_m` orders, 1,400 NaN-poisoned CUDA Graph
replays + reference checks, all bit-exact).
- MegaMoE W4A16: **0 bit diffs** (`max_abs=0.0`) across full-hidden
real-EP checks and all 1-GPU / 4-GPU reference & batch-invariance suites
at `b301832b4`.
- **PTX, cubin spill, CUDA Graph, counter-pool & PTDS audits (`cuobjdump
--dump-resource-usage` + `--dump-sass`, `torch.profiler`):**
- Split W4A16 (GEMM1, GEMM2, `moe_finalize`): PTX at `1896433d2`
confirms `mbarrier.try_wait.parity.acquire.cluster.shared::cta.b64` and
`mbarrier.arrive.release.cluster.shared::cluster.b64`; **0 spills**
(`STACK:0`, `LOCAL:0`, `LDL=0`, `STL=0`) across all compiled cubins
(46/46 baseline sweep + all 6 re-audited `1896433d2` cubins).
- MegaMoE W4A16: `v3-N32-epi_warps` re-verified at `b301832b4`
(post-dedup removal) at `REG:96`, `STACK:0`, `LOCAL:0`, `LDL=0`, `STL=0`
(all 9/9 `v3`/`v41-flash`/`kimi-k3` × `N32/N64/N128` cubins zero-spill).
- High-EP CUDA Graph `torch.profiler` check (`ep-nemo3-ultra` T=256):
**0 `FillFunctor` / `memset` nodes**.
- O(1) `_CaptureCounterPool` rollover & private non-blocking `CUstream`
audit (320 unique slots, `retired_chunks=1`, `ready_chunks=0`,
`remaining=191`; refill stream disjoint from PyTorch's stream pool) and
deterministic `CU_STREAM_PER_THREAD` retirement probe
(`600_000_000`-cycle GPU sleep: `tid_same=True`, `distinct_ptrs=True`,
`in_flight=1`, `after_sync=0`).
- **Compute Sanitizer `2026.3.0.0` (`cuda_sanitizer_api 13.4.57`) full
Split W4A16 sweep (`scripts/sanitize_cute_dsl_moe_swap_ab.py`, commit
`1896433d2` across 4× 8-GPU B300 nodes `hu-wtc-{240,58,126,48}`, CUDA
13.2, `nvcr.io/nvidia/pytorch:26.05-py3`):**
- Scope: `w4a16`, `O3`, emulated EP8 (`H=6144, I=2048, E=256, K=8`),
`local_tokens={1, 8, 1024}`, all **41/41** shape-valid tactics × eager &
CUDA Graph replay × `random` & `skewed` routing, checking owned
`Sm100W4A16GroupedGemmKernel`, `_MoeFinalizeKernel`, and native
`routingIndices`/`routingInitExpertCounts` (`-O3 -lineinfo`).
- **`memcheck`** (`3/3` passed, `41/41` tactics each,
`-g-tmem-access-check`, `--check-bulk-copy yes`,
`--track-stream-ordered-races all`): **`ERROR SUMMARY: 0 errors`**
(`t1`: 75.8s, `t8`: 77.2s, `t1024`: 69.6s).
- **`synccheck`** (`3/3` passed, `41/41` tactics each,
`--missing-barrier-init-is-fatal yes`): **`ERROR SUMMARY: 0 errors`**
(`t1`: 35.2s, `t8`: 41.6s, `t1024`: 53.3s).
- **`racecheck`** (`24/24` shards passed, `41/41` tactics per token
count, `--racecheck-detect-level info --racecheck-report all
--racecheck-memcpy-async yes --racecheck-num-workers 16`): **`RACECHECK
SUMMARY: 0 hazards displayed (0 errors, 0 warnings)`** (max shard wall:
`t1` 121.4s, `t8` 137.7s, `t1024` 4290.6s).
  - **Total:** **30/30 passed, 0 errors, 0 hazards**.
- **Pytest suites (SM103 B300, CUDA 13.2,
`nvcr.io/nvidia/pytorch:26.05-py3`):**
  ```bash
# Split W4A16 + finalize + cache_key + can_implement + concurrent
streams, graphs & CU_STREAM_PER_THREAD exit (re-run at 1896433d2 on
hu-wtc-126)
  pytest -q tests/cpu/moe/test_cute_dsl_moe_can_implement.py \
    tests/moe/test_cute_dsl_moe_cache_key.py \
tests/moe/test_cute_dsl_fused_moe.py -k "w4a16 or unpermute or finalize
or can_implement or cache_key"
# Result: 259 passed, 6 skipped, 0 failed (includes
test_dynamic_counter_concurrent_streams_and_graphs[False/True] and
test_dynamic_counter_per_thread_stream_thread_exit)

# Post-rebase #9713 SwiGLU parameter sensitivity sanity (b301832b4 on
hu-pdx-129)
pytest -q tests/moe/test_cute_dsl_fused_moe.py -k
"swiglu_parameter_sensitivity"
  # Result: 8 passed, 0 failed

# MegaMoE 1-GPU suites + shim export_manifest integrity + scalar
override & workspace-aliased scale tests (b301832b4 on hu-pdx-129; W4A16
MegaMoE sanity 32 passed also re-run on hu-wtc-126)
  pytest -q tests/moe_ep/test_nvfp4_cutedsl_kernel_vs_reference.py \
    tests/moe_ep/test_a16_megamoe_batch_invariant.py \
    tests/moe_ep/test_mega_cuda_graph.py \
    tests/moe_ep/test_provider_package.py
# Result: 186 passed, 5 skipped, 0 failed (includes
test_w4a16_scalar_epilogue_survives_captured_tensor_override and
test_w4a16_aliased_workspace_epilogue_scales)

  # MegaMoE 4-GPU multi-rank suite (b301832b4 on hu-pdx-129)
python -m torch.distributed.run --nnodes=1 --nproc_per_node=4
--master_addr=127.0.0.1 --master_port=29511 \
-m pytest -q tests/moe_ep/test_moe_ep_nvfp4_cutedsl_mega_multirank.py -k
"w4a16 or bf16_nvfp4"
# Result: 14 passed, 20 skipped per rank, 0 failed (all 4 ranks green;
skipped cases are 8-rank-only or non-W4A16 tests)
  ```
- **Lint, typing & formatting:** `mypy==1.17.1` (exact
`.pre-commit-config.yaml` scope, 2,123 files), `ruff==0.12.8 check`,
`ruff==0.12.8 format --check`, and `git diff --check 76f90ef94..HEAD`
pass with zero errors across all 16 modified files at `1896433d2`.
- **Limitations & untested scope:**
- Benchmarks and GPU tests were executed on SM103 (B300) with CUDA 13.2
(`nvidia-cutlass-dsl==4.8.0`); SM100 (B200) hardware and pre-CUDA-13.2
fallback paths were not separately benchmarked in this pass (fallback
`e2m1x16_e4m3_to_bf16x16` path is unchanged).
- MegaMoE real-EP benchmarks were not re-run after `1896433d2` because
`1896433d2` modifies only Split `moe_w4a16_kernel.py`.
- 8-rank multi-node MegaMoE pytest cases were skipped in the 4-GPU
`torchrun` test run (`20 skipped`).

## 🔍 Related Issues

- Blog post: [Faster Than Light NVFP4
Decode](https://humansand.ai/blog/faster-than-light-nvfp4-decode)
- Benchmark shapes & contracts: #7290
- Generalizes and folds short-K GEMM2 work-unit M-tile grouping from
#9505

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] `mypy`, `ruff check`, and `ruff format --check` verified on all
modified files.

## 🧪 Tests

- [x] Existing Split W4A16 (`1896433d2`) and MegaMoE W4A16 (`b301832b4`)
suites verified, plus permanent public-API GPU regression tests
(`test_dynamic_counter_concurrent_streams_and_graphs`,
`test_dynamic_counter_per_thread_stream_thread_exit`,
`test_w4a16_scalar_epilogue_survives_captured_tensor_override`,
`test_w4a16_aliased_workspace_epilogue_scales`).
- [ ] This PR requires **full-scope** CI, not targeted tests.

Suggested CI test targets: `tests/moe/test_cute_dsl_fused_moe.py
tests/moe/test_cute_dsl_moe_cache_key.py
tests/cpu/moe/test_cute_dsl_moe_can_implement.py
tests/moe_ep/test_nvfp4_cutedsl_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_nvfp4_cutedsl_mega_multirank.py
tests/moe_ep/test_a16_megamoe_batch_invariant.py
tests/moe_ep/test_mega_cuda_graph.py
tests/moe_ep/test_provider_package.py`

### [7719f1e](https://github.com/flashinfer-ai/flashinfer/commit/7719f1e8e7f8f162250761a86693897f70b447ac)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-06T10:34:53Z
- **提交信息**: refactor(moe_ep): share MegaMoE staging helpers (#10155)

<!-- .github/pull_request_template.md -->

## 📌 Description

Use the same EPLB mapper for packed and BF16 staging. Move the BF16
launcher into the MegaMoE backend and the block-scale device helpers
into `flashinfer/quantization`.

## 🔍 Related Issues

Depends on #10154.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_mega_routing_staging.py
tests/moe_ep/test_sm107_preparation.py
tests/moe_ep/test_moe_ep_sm107_block_scaled_mega_multirank.py
tests/moe_ep/test_sm100_auto_multirank.py
tests/moe_ep/test_provider_package.py
tests/moe_ep/test_fused_quant_stage.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM100, SM103 and SM107; at least two GPUs for
multirank tests
- CUDA Toolkit: CUDA 13.x
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
`nvidia-cutlass-dsl[cu13]`; `nvshmem4py-cu13` for multirank tests;
`deep_gemm` for the optional reference case

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

<!-- Required for experimental PRs. Replace the commented lines below
with your targets.
Do not delete the fence or change its `experimental-tests` tag — the
experimental-track
watcher reads it verbatim to decide which targets to ask CI for. -->

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

Assisted by Codex.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added fused BF16 activation quantization and route staging for
supported MegaMoE workflows, including NVFP4 and MXFP8 formats.
* Added optional route validation, padding handling, and expert-load
mapping.
* **Documentation**
* Clarified staging behavior and how to select Torch staging in
supported workflows.
* Added attribution and license information for bundled MegaMoE
components.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [e50e8b0](https://github.com/flashinfer-ai/flashinfer/commit/e50e8b05f39ba231a03d93dbf38dd8b60a53d591)

- **作者**: eigen
- **时间**: 2026-12-06T03:24:23Z
- **提交信息**: perf(mla): backend="auto" offers Cake for more BF16 sink decode buckets on B200 (#10442)

Add _CAKE_MLA_AUTO_OFFERS rows for BF16 MLA decode with one query
token, on the devices and buckets listed below.

Split-KV rows with attention sinks (page 32 / 64), B200:
  B200, page 32, max_seq_len bucket 32768: batches 1-3 (was batch 1)
  B200, page 32, max_seq_len bucket 262144: batch 1
  B200, page 64, max_seq_len bucket 32768: batches 1-3 (was batch 1)
  B200, page 64, max_seq_len bucket 65536: batches 1-3 (was batch 1)
  B200, page 64, max_seq_len bucket 131072: batch 1
  B200, page 64, max_seq_len bucket 262144: batch 1

Each row passed the offer rule on every planned cell of its tuning
bucket: median Cake / best other backend <= 0.98, every round <= 1.00,
and <= 1 - max(0.02, noise) in at least 5 of 6 rounds. Existing rows
are unchanged except where a new adjacent bucket extends them.

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4873
- **最后更新**: 2026-12-05T12:41:06Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35049
- **最后更新**: 2026-12-07T01:39:05Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [modelscope/DiffSynth-Engine](https://github.com/modelscope/DiffSynth-Engine)

## 仓库信息

- **描述**: None
- **语言**: Python
- **星标数**: 430
- **最后更新**: 2026-11-25T20:48:06Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Studio"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13470
- **最后更新**: 2026-12-06T12:49:48Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39477
- **最后更新**: 2026-12-07T03:30:48Z

## 提交统计

- **昨日提交总数**: 54
- **提交者数量**: 27
- **主要提交者**: Muqi Li, CrazyCoder, BanszNeo

## AI分析总结

## 1. 主要更新类型

- **性能优化（Perf）**：约 12 条，集中在扩散模型（Kandinsky 6、SANA-Video、FLUX.2）的推理加速，以及缓存/链接器卸载路径优化。
- **Bug 修复（Fix）**：约 20 条，覆盖内存缓存、多模态、扩散、路由器、NPU、PD 分离等多个子系统。
- **功能新增（Feat）**：约 10 条，包括 Mooncake HBM 借出、扩散 LoRA 按请求选择、AMD HIP VMM、NPU Engram 卸载等。
- **重构（Refactor）**：5 条，集中于模型配置/量化方法解析的统一。
- **测试、CI、文档、杂项**：其余为测试加强、CI 车道优化与文档补充。

## 2. 关键变更点与项目方向的关系

- **扩散模型成为投入重心**：大量 Perf/Fix 提交针对 Kandinsky 6 VSR/SR、SANA-Video、FLUX.2、Z-Image、Minimax-H3 等，说明项目正把 SGLang 的"多模态与生成式模型快速推理"定位从 LLM 扩展到扩散模型，涵盖 FP8 优化、CFG 分支复用、按请求精度控制、LoRA 按请求选择等。
- **内存与缓存体系持续硬化**：hybrid SWA + Mamba 窗口保留、KV 预算统计、linker offload 顺序与 all-reduce 跳过、Mooncake HBM 借出等，直接服务于大模型长上下文与 PD 分离场景下的资源效率。
- **多后端适配**：AMD（nightly benchmark、HIP VMM、MXFP4 cookbook）与 NPU（Engram 卸载、KDA gate、cache layer-split、DSV4.1）提交体现对国产/异构硬件生态的持续投入。
- **路由与服务层健壮性**：sgl-router 默认重试一次、跳过无效退避、tokenizer worker 加载插件，提升线上服务质量。

## 3. 对项目的影响和潜在意义

- 扩散模型性能优化可显著降低图像/视频生成的端到端延迟，扩大 SGLang 在生成式多模态市场的竞争力。
- 缓存与 Mooncake HBM 借用机制有助于提升集群级显存利用率，强化分布式推理的经济性。
- 大量边界条件修复（如请求窗口增长、音视频选择上限、token-ID 校验）提升了系统在真实负载下的稳定性与安全性。
- CI 按改动类型分流（VLM 车道、AMD 隔日跑模型）可加速迭代、降低资源开销。

## 4. 值得关注的技术点

- **按请求粒度的精度/性能调控**：如 diffusion 的 per-step precision、per-request LoRA 选择，体现细粒度调度思路。
- **FP8/低精度贯穿**：FP8 Ulysses 交换、cuDNN attention 图捕获、MXFP4 文档，低精度推理仍是核心主线。
- **模型配置解析集中化**：将量化方法、GDK 替换、共享专家融合等决策收敛到 per-model resolver/model scope，降低配置漂移风险。
- **Revert 提交**（31 号）提示 hybrid prompt checkpoint 刷新修复存在回归，相关内存缓存改动需谨慎验证。

## 5. 对项目发展的综合影响

这些提交表明 SGLang 正沿 README 所述"LLM 与多模态模型快速推理"的主线双向推进：一方面深化 LLM 推理基础设施（缓存、PD 分离、路由、多硬件），另一方面大力拓展扩散模型这一新增长点。性能与稳定性修复并重，配合 CI/文档优化，有助于项目在保持高吞吐推理优势的同时，向更广泛的生成式多模态工作负载和更多硬件平台扩展，进一步巩固其作为高性能推理引擎的生态地位。

## 详细提交记录

### [22a889b](https://github.com/sgl-project/sglang/commit/22a889b3015e5f8399580ed61485b3995e2d90ad)

- **作者**: Yonghao Zhuang
- **时间**: 2026-12-06T23:28:06Z
- **提交信息**: [Fix] mem_cache: Bound and price hybrid SWA + Mamba window retention when checkpoints stall (#51685)

### [3c27306](https://github.com/sgl-project/sglang/commit/3c273067904b46626aad4284ce52f59c2948812f)

- **作者**: Yonghao Zhuang
- **时间**: 2026-12-06T23:27:54Z
- **提交信息**: [Fix] mem_cache: Carry running requests' window growth across admission passes (#51682)

### [58859cd](https://github.com/sgl-project/sglang/commit/58859cd81a40909faa7fdf85aa1ac00dbbb32d3b)

- **作者**: Tarrun Pitta
- **时间**: 2026-12-06T17:46:49Z
- **提交信息**: [Fix] diffusion: Gate per-request torch profiling behind a server opt-in (#52370)

Co-authored-by: Mick <mickjagger19@icloud.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4c2b1ae](https://github.com/sgl-project/sglang/commit/4c2b1aed53357e46a5470bc626c4c753172a0998)

- **作者**: Mick
- **时间**: 2026-12-06T17:44:55Z
- **提交信息**: [Fix] model: Import add_prefix from its new module in ModernBERT (#55506)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [94f9a6e](https://github.com/sgl-project/sglang/commit/94f9a6e0bb71f8ad4d14a76351a6867b94d832b2)

- **作者**: Mick
- **时间**: 2026-12-06T17:43:48Z
- **提交信息**: [Test] diffusion/minimax-h3: Guard TP fallback for LoRA projections (#54471)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [85558c9](https://github.com/sgl-project/sglang/commit/85558c9a71c46cfeaec54a733ff7ed1a83e4bd34)

- **作者**: Mick
- **时间**: 2026-12-06T17:43:11Z
- **提交信息**: [Fix] multimodal: Bound decoded audio and video selections (#55425)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [46018fb](https://github.com/sgl-project/sglang/commit/46018fb90f18557ed741c3f4475f7f7e2be82ced)

- **作者**: Mick
- **时间**: 2026-12-06T17:42:03Z
- **提交信息**: [Feat] mm: Bit-exact GPU resize for Qwen-VL image preprocessing (#55512)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1645549](https://github.com/sgl-project/sglang/commit/16455492208beb0172770adb0d334703c2b99baa)

- **作者**: Bingxu Chen
- **时间**: 2026-12-06T17:17:04Z
- **提交信息**: [CI] [AMD] nightly-benchmark: Run each model every other day (#55758)

### [bf3bddd](https://github.com/sgl-project/sglang/commit/bf3bddd6e138a1310a7fb25315c4dfa086a7f361)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-06T16:18:33Z
- **提交信息**: [Perf] diffusion: Convert Kandinsky 6 SR output pixels directly to FP16 on CPU (#55398)

### [32dde82](https://github.com/sgl-project/sglang/commit/32dde82cacd5475a9253c0951fd09617aedbad80)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-06T16:18:26Z
- **提交信息**: [Perf] diffusion: Reuse the first SANA-Video self-attention residual across serial CFG branches (#55382)

### [89fca46](https://github.com/sgl-project/sglang/commit/89fca461396b4325c901fc7b407a947751eba9e9)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-06T16:18:19Z
- **提交信息**: [Perf] diffusion: Reuse conditioning at each Kandinsky 6 VSR decoder resolution (#55350)

### [a214454](https://github.com/sgl-project/sglang/commit/a214454fc991bfe5b5fdf464cc9793e2b95a6ab3)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-06T16:18:13Z
- **提交信息**: [Perf] Diffusion: reduce single-tile Hann stitching cost in Kandinsky 6 VSR (#55342)

### [6b16611](https://github.com/sgl-project/sglang/commit/6b16611ecb52734f0be49d05692a902c61bb9540)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-06T16:16:47Z
- **提交信息**: [Perf] Diffusion: capture dense cuDNN attention in FLUX.2 Klein B200 graphs (#55300)

### [4e6ad88](https://github.com/sgl-project/sglang/commit/4e6ad88d85f16d5b5133a65b1456befce9b8b262)

- **作者**: Cheng Wan
- **时间**: 2026-12-06T16:11:59Z
- **提交信息**: [Refactor] bailing: Resolve the per-layer shared-expert exception with the layout (#55791)

### [436aaf0](https://github.com/sgl-project/sglang/commit/436aaf05c23fb61b8ad17316c3a376a6334896c8)

- **作者**: Cheng Wan
- **时间**: 2026-12-06T16:11:31Z
- **提交信息**: [Refactor] qwen: Decide shared-expert fusion once per model (#55790)

### [6cde7ae](https://github.com/sgl-project/sglang/commit/6cde7aecb9ebec3165aba35ffd430a051537e0d9)

- **作者**: Cheng Wan
- **时间**: 2026-12-06T16:10:32Z
- **提交信息**: [Refactor] gdn: Resolve GDN kernel substitutions in the per-model resolver (#55789)

### [03c898d](https://github.com/sgl-project/sglang/commit/03c898d43e9807fcca2b7993be87590f723f6fe2)

- **作者**: Cheng Wan
- **时间**: 2026-12-06T16:09:49Z
- **提交信息**: [Refactor] model-config: Resolve flash_rl's FP8 method with the model config (#55788)

### [53bf6d9](https://github.com/sgl-project/sglang/commit/53bf6d95d8a8d7b6794d298c5818274bd203c861)

- **作者**: Cheng Wan
- **时间**: 2026-12-06T16:09:19Z
- **提交信息**: [Refactor] model-execution: Bind each model's quantization method in its model scope (#55787)

### [da99d0a](https://github.com/sgl-project/sglang/commit/da99d0aaec22e939f5fac2c62c2e12074b07782f)

- **作者**: Richi Dubey
- **时间**: 2026-12-06T15:58:42Z
- **提交信息**: [Fix] diffusion/vae: Handle inference tensors during in-place normalization (#53230)

Co-authored-by: Richi Dubey <richid@nvidia.com>

### [283da12](https://github.com/sgl-project/sglang/commit/283da12c575e23dcccf86ab24e7b3809ea622f18)

- **作者**: BanszNeo
- **时间**: 2026-12-06T15:58:33Z
- **提交信息**: [Fix] diffusion: Align SANA-Video 2.0 request sizes to the 32-pixel latent grid (#53936)

### [b55ef98](https://github.com/sgl-project/sglang/commit/b55ef98c425aeb0eea203a128dbcfa5f4dd24efa)

- **作者**: BanszNeo
- **时间**: 2026-12-06T15:58:25Z
- **提交信息**: [Fix] diffusion/lora: Map native Z-Image attention.qkv/attention.out LoRA keys (#53937)

### [40764f7](https://github.com/sgl-project/sglang/commit/40764f78efeceb7bf801def2639f5ea04723cb27)

- **作者**: CrazyCoder
- **时间**: 2026-12-06T15:58:16Z
- **提交信息**: [Perf] lora: Eliminate 4 unused cross-target vocab buffers in init_embedding_buffer (#53423)

### [176f9e2](https://github.com/sgl-project/sglang/commit/176f9e2b7e60fc5ffe01dcf923fcb300ab4bb2e8)

- **作者**: Michael
- **时间**: 2026-12-06T15:58:08Z
- **提交信息**: [Fix] score: Reject token-ID items with a text query (#53639)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [67897c4](https://github.com/sgl-project/sglang/commit/67897c4f828e179539357f32135c071e461e16c7)

- **作者**: ChangLiu0709
- **时间**: 2026-12-06T15:57:59Z
- **提交信息**: [Doc] [AMD] cookbook: Qwen3.8-Flash-Next, add the MXFP4 option on MI355X with the v1.0.0 image recipe (#55406)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Zijie Xia <zijie.xia@radixark.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: zijiexia <37504505+zijiexia@users.noreply.github.com>

### [f3ed89a](https://github.com/sgl-project/sglang/commit/f3ed89ad254fc6077befd39de8e1015181d82452)

- **作者**: Dan Jiang
- **时间**: 2026-12-06T15:57:50Z
- **提交信息**: [Doc] cookbook: Enable the Hunyuan reasoning and tool-call parsers for Hy4-flash (#52950)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [da601b2](https://github.com/sgl-project/sglang/commit/da601b2bbd5ecfe3ee79d11ebdd9a647f4545816)

- **作者**: Haojie Song
- **时间**: 2026-12-06T15:57:41Z
- **提交信息**: [Test] hicache: Run the unified transfer-lifecycle cases on a fake device for events and streams (#46801)

### [0a5ee7b](https://github.com/sgl-project/sglang/commit/0a5ee7bdd41fc7f0544d14210a7f212e98c8d67b)

- **作者**: Shuwen Wang
- **时间**: 2026-12-06T15:48:08Z
- **提交信息**: [Fix] mem_cache: Keep linker offload ACKs in queue order (#54455)

### [b8ba104](https://github.com/sgl-project/sglang/commit/b8ba10431f6ffd3ad42140ad54084c53a4ce225f)

- **作者**: Mick
- **时间**: 2026-12-06T15:38:38Z
- **提交信息**: [Perf] diffusion: Opt-in FP8 Ulysses exchanges for 16-bit attention (#55161)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9930a29](https://github.com/sgl-project/sglang/commit/9930a293ee2bfc0ee0c0f76726a7f4b611420687)

- **作者**: Shuwen Wang
- **时间**: 2026-12-06T15:22:31Z
- **提交信息**: [Doc] mooncake: Document HBM lending and MOONCAKE_HBM_SEGMENT_SIZE (#55796)

### [28cb54b](https://github.com/sgl-project/sglang/commit/28cb54b4ad732da7eb369a50d4d5ae2dafcf0ad4)

- **作者**: Shuwen Wang
- **时间**: 2026-12-06T14:46:54Z
- **提交信息**: [Feat] mooncake: Lend unused engine HBM to the Mooncake pool (#53975)

### [b47c28b](https://github.com/sgl-project/sglang/commit/b47c28bdcea1db3606f9c9cb59db1f70f03e7f30)

- **作者**: Shuwen Wang
- **时间**: 2026-12-06T14:25:51Z
- **提交信息**: Revert "[Fix] mem_cache: Refresh the hybrid prompt checkpoint when a request finishes" (#55654)

### [7f29d53](https://github.com/sgl-project/sglang/commit/7f29d5363ddab4d6362dd0ebdc8d5792fd23119d)

- **作者**: Cheng Wan
- **时间**: 2026-12-06T14:17:54Z
- **提交信息**: [Chore] layer-boundary: Trim redundant comments and tests (#55784)

### [2a024fa](https://github.com/sgl-project/sglang/commit/2a024fa096a4c8bbb06d775053a3ea6097a5ce99)

- **作者**: Simon Guo
- **时间**: 2026-12-06T13:23:10Z
- **提交信息**: [Test] validation: Strengthen logprob and weight-update assertions (#55357)

### [5bd6a3d](https://github.com/sgl-project/sglang/commit/5bd6a3dd0c7dc0cfe5635fa03a727c4dc6a40f34)

- **作者**: Shuwen Wang
- **时间**: 2026-12-06T09:39:05Z
- **提交信息**: [Perf] unified_cache: Skip the per-step linker offload all-reduce when nothing is in flight (#53974)

### [f1c2990](https://github.com/sgl-project/sglang/commit/f1c2990388d8420080308565955f4a5343336973)

- **作者**: Shuwen Wang
- **时间**: 2026-12-06T09:38:07Z
- **提交信息**: [Perf] mooncake: Stage linker loads as whole-object reads plus one scatter kernel (#53973)

### [94c0c02](https://github.com/sgl-project/sglang/commit/94c0c02d4f75d382be3c9bec2cca14f66e4ad9a9)

- **作者**: Devashish Lal
- **时间**: 2026-12-06T09:15:45Z
- **提交信息**: [Fix] http_server: Load plugins in tokenizer workers (#54329)

### [6c383e7](https://github.com/sgl-project/sglang/commit/6c383e7e85130cc1702a2050bd26aa87f5926f59)

- **作者**: Chengze Fan
- **时间**: 2026-12-06T06:25:37Z
- **提交信息**: [Feat] [AMD] weight-cache: Add HIP VMM support to vmm_fd (#54956)

Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [f60e7c7](https://github.com/sgl-project/sglang/commit/f60e7c719429d71f4b28fa99dab3fb095d2de5c3)

- **作者**: Mick
- **时间**: 2026-12-06T06:10:50Z
- **提交信息**: [Feat] diffusion/lora: Select LoRA adapters per request (#55146)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [55a0b6d](https://github.com/sgl-project/sglang/commit/55a0b6d1cd7b34c08e11d79f29fad50d4e6572df)

- **作者**: Mick
- **时间**: 2026-12-06T04:39:15Z
- **提交信息**: [CI] pr-test: Run VLM-only changes on a VLM lane instead of every base stage (#55505)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5673adb](https://github.com/sgl-project/sglang/commit/5673adbb70841ddf3d7cc12bf16ad619187897dd)

- **作者**: Mick
- **时间**: 2026-12-06T04:38:47Z
- **提交信息**: [Fix] diffusion/minimax-h3: Accept --task, --target and --conditions in sglang generate (#55631)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f482a3b](https://github.com/sgl-project/sglang/commit/f482a3b200a66cb25a996b3e07d753d4af20e181)

- **作者**: Kelon
- **时间**: 2026-12-06T03:43:06Z
- **提交信息**: [Feat] [NPU] Engram: offload DSV4.1 tables to the memfabric acc_offload host pool(A3/A5) (#52723)

Signed-off-by: james88liu <liujianxing1@huawei.com>
Co-authored-by: james88liu <liujianxing1@huawei.com>
Co-authored-by: Serena2416 <179586981+Serena2416@users.noreply.github.com>
Co-authored-by: Serena24 <1258802966@qq.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [1dbd06f](https://github.com/sgl-project/sglang/commit/1dbd06fca99b49a9753b78b26a966ab092d51bb2)

- **作者**: Shangming Cai
- **时间**: 2026-12-06T03:28:13Z
- **提交信息**: [Fix] sgl-router: Skip the retry backoff with no untried worker (#55699)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [b9eb64e](https://github.com/sgl-project/sglang/commit/b9eb64eb679783155cd454d8c467087d9fa41b80)

- **作者**: sanqiannianyiqian
- **时间**: 2026-12-06T03:13:15Z
- **提交信息**: [Fix] [NPU] attention: Copy the packed KDA gate into contiguous memory (#54559)

### [77c6cee](https://github.com/sgl-project/sglang/commit/77c6cee6e316b7e3d74705c7704b18bec0ef4c70)

- **作者**: Estrella-xx
- **时间**: 2026-12-06T03:05:29Z
- **提交信息**: [Feat] [NPU] dsv4: Adapt to support the cache layer-split feature (#53724)

### [e96477a](https://github.com/sgl-project/sglang/commit/e96477a7f216d1eba7b46979232eccc6a29dad8c)

- **作者**: Yucheng Hu
- **时间**: 2026-12-06T02:22:16Z
- **提交信息**: [Fix] mem_cache: Count the multimodal and draft KV ring reservations in the KV budget hint (#53286)

### [9b43893](https://github.com/sgl-project/sglang/commit/9b438936fac7384ed391588f8ede93bdca593f07)

- **作者**: Mick
- **时间**: 2026-12-06T02:22:09Z
- **提交信息**: [Feat] diffusion: Per-step precision for quality="high" requests (#55149)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ad7023a](https://github.com/sgl-project/sglang/commit/ad7023ae4faa3271b11c01df44d5f622f714c6b5)

- **作者**: Sun lnke
- **时间**: 2026-12-06T02:22:03Z
- **提交信息**: [Fix] multimodal: Use value-based pickling for Modality under SafeUnpickler (#54664)

### [c4f581d](https://github.com/sgl-project/sglang/commit/c4f581dc9234767641accf786a32d1b0b38e8246)

- **作者**: Chengze Fan
- **时间**: 2026-12-06T02:21:50Z
- **提交信息**: [Fix] parser: Load a Jinja chat template without a tokenizer (#55473)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ccf41a8](https://github.com/sgl-project/sglang/commit/ccf41a8c84a3185037ac28c74733c9e0ad63d926)

- **作者**: Sun lnke
- **时间**: 2026-12-06T02:21:37Z
- **提交信息**: [Fix] disaggregation: Clamp routed_experts_start_len to prompt length on PD decode (#51942)

Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [f13bb0e](https://github.com/sgl-project/sglang/commit/f13bb0e00f015bd04128cd4bff7b3975bad7f020)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-06T02:21:24Z
- **提交信息**: [Fix] xing4_0: Skip out-of-stage mHC weights during pipeline parallel loading (#53906)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [12e8c8f](https://github.com/sgl-project/sglang/commit/12e8c8f074c152963c4adadf2dce6578f648dc95)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-06T02:21:11Z
- **提交信息**: [Fix] speculative: DSpark RoPE head-count under TP>1 (#53025)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [27fc45f](https://github.com/sgl-project/sglang/commit/27fc45fb395c4922207a4e2d792b2b71e4d2a3f0)

- **作者**: Shengbo Teng
- **时间**: 2026-12-06T02:20:57Z
- **提交信息**: [Fix] connector: Keep S3 downloads within the local model directory (#53039)

### [3527ae5](https://github.com/sgl-project/sglang/commit/3527ae568a5f53a9a47860f189807f6ce85cbe6e)

- **作者**: Muqi Li
- **时间**: 2026-12-06T02:20:44Z
- **提交信息**: [Fix] models: Keep the checkpoint name in Qwen2 legacy weight loading fallback (#53030)

### [e83ccb1](https://github.com/sgl-project/sglang/commit/e83ccb15a2461c6227fb23cef03043e921923475)

- **作者**: Shangming Cai
- **时间**: 2026-12-06T01:50:50Z
- **提交信息**: [Feat] sgl-router: Retry a failed request once by default (#55696)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1316
- **最后更新**: 2026-12-03T17:46:31Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 1
- **主要提交者**: DefTruth

## AI分析总结

## 仓库 'vipshop/cache-dit' 昨日提交分析

### 1. 主要更新类型
本次提交全部属于**文档更新**类别，不涉及任何代码逻辑变更、功能新增、Bug修复或性能优化。

### 2. 关键变更点及与项目整体方向的关系
- **PR #1478 合并**：将开发分支（dev）的文档改动合并至主分支，是常规的开发流程操作。
- **两次 README.md 更新**：调整了项目主页的文档内容，可能涉及项目介绍、安装说明、使用示例或功能描述的优化。
- **`chore: update docs`**：提交信息明确标注为文档维护性改动，通常包括格式修正、链接更新或描述措辞的调整。
- 这些变更与项目整体方向（DiT推理引擎）直接相关——README 是用户了解 cache-dit 核心能力（缓存、并行、量化、CPU卸载）的首要入口，文档质量直接影响项目的可采用性。

### 3. 对项目的影响和潜在意义
- **短期影响较小**：无代码变更，不影响引擎的运行时行为和性能指标。
- **长期价值显著**：文档的持续打磨降低了新用户的上手门槛，有助于提升 PyPI 下载量和社区采纳率。考虑到该项目已有较多下载量，文档维护是支撑生态增长的重要基础设施。
- **信号意义**：在功能开发间隙进行文档维护，说明团队在推进开发的同时注重项目呈现的规范化，属于健康的开源项目管理节奏。

### 4. 值得关注的技术点
- 提交 #1478 显示项目采用 **dev → main 的分支合并流程**，体现了规范的协作开发模式。
- README 的更新频率较高（单日两次），建议关注是否涉及**版本号变更或新功能预告**，这可能是下一批功能发布的前兆。
- 可通过对比 README 前后版本，判断是否新增了对新模型架构、量化方案或并行策略的说明，从而预判开发方向。

### 5. 基于项目背景的影响评估
cache-dit 作为面向 DiT 的 PyTorch 原生推理引擎，其核心竞争力在于缓存、并行、量化和CPU卸载等技术能力的持续演进。昨日的纯文档更新表明项目当前处于**功能稳定期或文档打磨阶段**，为后续的功能迭代铺路。对于关注该项目的技术人员而言，此类提交可视为项目活跃度的正面信号，但无需深入分析代码影响；真正值得关注的是后续是否出现涉及核心推理管线的实质性提交。

## 详细提交记录

### [ba3576d](https://github.com/vipshop/cache-dit/commit/ba3576d862bf4b442461efc7625f1fbcfd2a3acc)

- **作者**: DefTruth
- **时间**: 2026-12-06T05:35:10Z
- **提交信息**: Merge pull request #1478 from vipshop/dev

chore: update docs

### [36c7355](https://github.com/vipshop/cache-dit/commit/36c73557a08974f3646ae96ac42a6aa32caf2fc0)

- **作者**: DefTruth
- **时间**: 2026-12-06T05:33:56Z
- **提交信息**: Update README.md

### [50be5b5](https://github.com/vipshop/cache-dit/commit/50be5b518d8e6e674daf2c43136adbd719ce902f)

- **作者**: DefTruth
- **时间**: 2026-12-06T05:33:28Z
- **提交信息**: Update README.md

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98345
- **最后更新**: 2026-12-07T03:25:40Z

## 提交统计

- **昨日提交总数**: 31
- **提交者数量**: 28
- **主要提交者**: Maroon Ayoub, evan7ang, aoshen02

## AI分析总结

# vLLM 昨日提交分析（31 条）

## 1. 主要更新类型分布

- **性能优化**：约 11 条（35%），占比最高
- **Bug 修复**：约 6 条
- **功能新增**：约 8 条
- **重构**：约 3 条
- **其他**（Recipe 配方验证、依赖同步等）：约 3 条

整体呈现"性能为主、修复与功能并进"的健康节奏，符合项目"Easy, fast, and cheap LLM serving"的定位。

## 2. 关键变更点及与项目方向的关系

- **KV Offload / 分层卸载成为最大主线**（约 9 条）：包括将 per-request 状态移出 ReqContext、`create_store_job` 替换为 `claim_hits`、后台初始化分层 tier、P2P 中止 ack 追踪修复、FS tier 懒分配 CPU block、SWA block 扫描优化、promotion 延迟释放的 key 泄漏修复等。这直接服务于"cheap serving"目标——通过 KV Cache 分层卸载降低显存成本、支撑更长上下文与更大吞吐。
- **Qwen4-35B-A3B（MoE 新架构）深度调优**（约 10 条）：横跨 SM90/SM100/SM11x-12x/GFX1151 多硬件的 GEMM plans、NVFP4 KV cache、MTP draft 量化配置继承、monokernel FlyDSL 持久化 launch、fp32 GDN SSM 状态、ROCm fp16 服务路径等。这是近期围绕新模型的系统性性能攻坚。
- **ROCm/AMD 生态强化**（约 8 条）：MI355X PD 配方、OCTAVE KV、DeepSeek v4.1 的 FP8 KV cache、AITER 构建兼容性修复，体现多硬件支持战略。
- **基础架构改进**：Fast Start 预加载守护进程重构、PP 中间张量 spec 统一、API server 进程不再创建 CUDA context、CPU SVE128/256 向量化、模型文件死代码清理。

## 3. 对项目的影响和潜在意义

- KV Offload 多条提交形成连续演进（状态管理解耦、API 替换、后台初始化、性能与正确性修复），说明该子系统正从原型走向生产化，长期将显著降低大规模部署的显存门槛。
- Qwen4Exp 系列调优表明社区正快速把新一代 MoE 模型推到"开箱即用的高性能"水平，覆盖从消费级 RTX PRO 到数据中心 H100/B200/MI355X 的全谱硬件。
- API server 进程避免 CUDA context、PP spec 统一等改动提升了服务稳定性与多进程架构的健壮性，利好生产环境。

## 4. 值得关注的技术点

- **`claim_hits` 替代 `create_store_job`**：KV 命中查询从任务式改为声明式，简化 serving tier 交互路径。
- **monokernel + FlyDSL 持久化 launch**：减少 kernel 启动开销，是 MoE decode/MTP 的前沿优化手段。
- **fp32 SSM 状态的 GDN ReplaySSM**：精度与性能的权衡处理，避免递归状态精度漂移。
- **后台初始化 tiering secondary tiers**：消除启动阻塞，改善首 token 延迟。
- **AI 辅助协作显著**：大量提交带 Claude/Codex/vllm-agent 共同署名，反映 AI 工具已深度嵌入 vLLM 开发流程。

## 5. 对项目发展的整体影响

这些提交共同推进了 README 所述三大目标：**Fast**（Qwen4Exp/ROCm 全面性能优化、GEMM plans、monokernel）、**Cheap**（KV Offload 分层卸载体系持续完善、FP8/NVFP4 量化 KV cache）、**Easy**（模型 Recipe 验证、死代码清理、进程架构修复降低运维复杂度）。项目正同时在"新模型快速适配"与"底层 serving 基础设施生产化"两条轨道上加速，多硬件（NVIDIA/AMD/ARM/CPU）覆盖进一步巩固其作为通用 LLM serving 引擎的地位。

## 详细提交记录

### [a430165](https://github.com/vllm-project/vllm/commit/a43016526df7be761f82ed02cb6a0cfaf0d52264)

- **作者**: Pranav Kumar
- **时间**: 2026-12-06T20:46:17Z
- **提交信息**: [Bugfix][Multimodal] Normalize negative-stride audio inputs (#72227)

Signed-off-by: Pranav Kumar <61365721+PRANAV16181@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [b338d20](https://github.com/vllm-project/vllm/commit/b338d2085f78c39e0085b80daf79ba70f7021fc0)

- **作者**: WMC
- **时间**: 2026-12-06T14:09:05Z
- **提交信息**: [ROCm][Perf][Qwen4Exp] Add tuned FP8 MoE config for gfx1151 (#72143)

Signed-off-by: weimin023 <tnwilly@gmail.com>

### [2b43e59](https://github.com/vllm-project/vllm/commit/2b43e59e83d22b5a5fc66461dffe85ec79fee92a)

- **作者**: sssqqeer
- **时间**: 2026-12-06T13:45:50Z
- **提交信息**: [KV Offload] Keep per-request manager state out of ReqContext (#70021)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3fabb1f](https://github.com/vllm-project/vllm/commit/3fabb1fa5209d47ebc726f3704699713fa2c4155)

- **作者**: Or Ozeri
- **时间**: 2026-12-06T13:39:00Z
- **提交信息**: [KV Offload] Replace create_store_job with claim_hits for serving tiers (#70760)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0193fcf](https://github.com/vllm-project/vllm/commit/0193fcf33869ab5d92455edf2eabe75e96cd6d77)

- **作者**: Devon Krisman
- **时间**: 2026-12-06T13:16:56Z
- **提交信息**: [Recipe] Qwen4-35B-A3B: verify RTX PRO 6000 (#72211)

Signed-off-by: Devon Krisman <git@krisman.dev>

### [8a2b2f0](https://github.com/vllm-project/vllm/commit/8a2b2f0de14ca4c3f4c8d1ce71ef0493c8d4a3a1)

- **作者**: Thien Tran
- **时间**: 2026-12-06T11:26:09Z
- **提交信息**: [Perf][Qwen4Exp] Add SM90 TP=1 skinny GEMM plans for Qwen4-35B-A3B (#72187)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [afbbf81](https://github.com/vllm-project/vllm/commit/afbbf81cf8c307dc1f8c3bd48aa7918413737a81)

- **作者**: Sergey Shlyapnikov
- **时间**: 2026-12-06T10:44:48Z
- **提交信息**: [Recipe][ROCm] MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode (#71808)

Signed-off-by: Sergei Shliapnikov <sergei.shliapnikov@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e634a0d](https://github.com/vllm-project/vllm/commit/e634a0db6740950448dad3d682c399db26d175e2)

- **作者**: Vadim Gimpelson
- **时间**: 2026-12-06T10:24:07Z
- **提交信息**: [Qwen][GDN] Keep fp32 precision in GDN ReplaySSM with an fp32 SSM state (#71166)

Signed-off-by: Vadim Gimpelson <vadim.gimpelson@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [66fd3b4](https://github.com/vllm-project/vllm/commit/66fd3b409bb3795eb98251b1432d2a1252cf0e87)

- **作者**: Isotr0py
- **时间**: 2026-12-06T09:46:37Z
- **提交信息**: [Refactor][Fast Start] Reorganize preload daemon implementation layout (#70301)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c13fd3a](https://github.com/vllm-project/vllm/commit/c13fd3a3d4016292d189b35f1640b03a78ff7161)

- **作者**: evan7ang
- **时间**: 2026-12-06T08:48:28Z
- **提交信息**: [KV Offload] Carry Request.session_id into ReqContext (#70251)

Signed-off-by: evan7ang <the404notrain@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [92e881e](https://github.com/vllm-project/vllm/commit/92e881e34e886a70cf919cc62ade32a97ce10f80)

- **作者**: Ankit Raj
- **时间**: 2026-12-06T08:46:57Z
- **提交信息**: [Bugfix][KV Offload] Drop the retained key when a promotion's chunk release is deferred (#71923)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8e8a0cc](https://github.com/vllm-project/vllm/commit/8e8a0cc6af4a7cd0051fd2428f0c37c6dc9b34f2)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-06T08:46:20Z
- **提交信息**: [Perf][KV Offload] Stop the stale SWA block scan at the offload limit (#71901)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b7b6111](https://github.com/vllm-project/vllm/commit/b7b6111b4b612f8ef9ed2ca03fbab0a73e9c3439)

- **作者**: Amit Etelis
- **时间**: 2026-12-06T08:45:56Z
- **提交信息**: [KV Offload] Initialize Tiering secondary tiers in the background (#69997)

Signed-off-by: Amit <amitpro456@gmail.com>
Signed-off-by: Amit Etelis <78765897+AmitEtelis@users.noreply.github.com>
Signed-off-by: <>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [19d5513](https://github.com/vllm-project/vllm/commit/19d5513c311412275c2e054e2ed4221a8f93c1a1)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-06T07:58:29Z
- **提交信息**: [Bugfix][KV Offload][P2P] Track pending abort acks after a crossed TransferDone (#56471)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7898659](https://github.com/vllm-project/vllm/commit/7898659c2207fe540ed4ee2974ad52b452a967c8)

- **作者**: Yutthana Boonpalit
- **时间**: 2026-12-06T07:17:37Z
- **提交信息**: [ROCm] OCTAVE KV on GFX1151 (#65696)

Signed-off-by: wildwestoat <oatyootna@gmail.com>
Signed-off-by: Yutthana Boonpalit <26018075+wildwestoat@users.noreply.github.com>
Signed-off-by: tjtanaa <tunjian.tan@embeddedllm.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: tjtanaa <tunjian.tan@embeddedllm.com>

### [f7a4f89](https://github.com/vllm-project/vllm/commit/f7a4f8988459adfc072dea305e6c0f5e2bef7757)

- **作者**: Mehmet Cagri
- **时间**: 2026-12-06T06:51:41Z
- **提交信息**: [ROCm][DSv4.1] Enable Tensor scale FP8 KV Cache for Sparse MLA of Mono Kernel (#67560)

Signed-off-by: Mehmet Cagri Kaymak <mehmet.kaymak@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9119f26](https://github.com/vllm-project/vllm/commit/9119f26f10443295eefd48f117f03b0fa94fb66a)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-06T06:28:43Z
- **提交信息**: [ROCm][Bugfix] Keep clamped FP8 MoE off AITER builds that drop swiglu_limit (#70626)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c0e3533](https://github.com/vllm-project/vllm/commit/c0e35334b8c4c904f45bd41eea3035a6634377d4)

- **作者**: Varun Sundar Rabindranath
- **时间**: 2026-12-06T05:53:06Z
- **提交信息**: [Tiered-Offloading][Performance] : Lazy CPU block allocation for FS tier  (#60128)

Signed-off-by: Varun Sundar Rabindranath <vsundarr@redhat.com>

### [c13c100](https://github.com/vllm-project/vllm/commit/c13c1002d38a6d3d45a71a34472999d0da584be8)

- **作者**: Yassien Wasfy
- **时间**: 2026-12-06T05:43:13Z
- **提交信息**: [Model] Support Sirocco-ASR-v1 checkpoints in Cohere ASR (#71707)

Signed-off-by: yassienashrafwasfy <yassienashraf2025@gmail.com>
Signed-off-by: Isotr0py <2037008807@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Codex (gpt-6.2-sol) <noreply@openai.com>
Co-authored-by: Isotr0py <2037008807@qq.com>

### [7f302bd](https://github.com/vllm-project/vllm/commit/7f302bd2a97bb2d2ad904207a5729c855963070f)

- **作者**: Runguo Li
- **时间**: 2026-12-06T04:41:11Z
- **提交信息**: [Perf][Qwen4Exp] Optimize SM100 decode hc_down_silu PDL prefetch and H=2048 skinny GEMM plans (#71876)

Signed-off-by: RunguoLi <li19107254665@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f41d544](https://github.com/vllm-project/vllm/commit/f41d5445e102d272b2ed0cc164c45c0e34132525)

- **作者**: JartX
- **时间**: 2026-12-06T04:27:22Z
- **提交信息**: [ROCm][Model] Qwen4Exp: serve the AMD path in fp16 (#60650)

Signed-off-by: JartX <sagformas@epdcenter.es>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d3e7c0f](https://github.com/vllm-project/vllm/commit/d3e7c0f650a5101f6e097cb165e15e7d1c698a97)

- **作者**: Hongxia Yang
- **时间**: 2026-12-06T03:59:48Z
- **提交信息**: [Bugfix][ROCm][Qwen4Exp][1/N] MTP draft inherits the target's --quantization-config (#71967)

Signed-off-by: Hongxia Yang <hongxia.yang@amd.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [69e5373](https://github.com/vllm-project/vllm/commit/69e537313b17bf5d29bed0dc7adf3b780fdb6d7a)

- **作者**: Hongxia Yang
- **时间**: 2026-12-06T03:59:15Z
- **提交信息**: [Perf][ROCm][Qwen4Exp][2/N] --monokernel: Qwen4-35B-A3B decode and MTP verify steps as persistent FlyDSL launches (#71973)

Signed-off-by: Hongxia Yang <hongxia.yang@amd.com>
Co-authored-by: wufann <36477220+wufann@users.noreply.github.com>
Co-authored-by: billishyahao <bill.he@amd.com>
Co-authored-by: jiacao-amd <jiahui.cao@amd.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [698c955](https://github.com/vllm-project/vllm/commit/698c955d19dee3157e8880b3c04b996226f200e6)

- **作者**: Hongxia Yang
- **时间**: 2026-12-06T03:39:05Z
- **提交信息**: [Perf][ROCm][Qwen4Exp][3/N] No Triton JIT during serving for GDN state gather/scatter and QSA index expand (#71992)

Signed-off-by: Hongxia Yang <hongxia.yang@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4f086f5](https://github.com/vllm-project/vllm/commit/4f086f584f278420bc675d92c0dbaf97b92f9173)

- **作者**: Thien Tran
- **时间**: 2026-12-06T03:38:11Z
- **提交信息**: [Qwen4Exp] Support the NVFP4 KV cache for QSA on SM11x-12x (#72087)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [21fd1df](https://github.com/vllm-project/vllm/commit/21fd1df9f6d5fd68fdec4d5f4a3e6e1fffb717f6)

- **作者**: almayne
- **时间**: 2026-12-06T03:36:03Z
- **提交信息**: [CPU] Added SVE128 and SVE256 support to vectorizer backend.  (#50573)

Signed-off-by: Anna Mayne <anna.mayne@arm.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [b0372ea](https://github.com/vllm-project/vllm/commit/b0372ea0b95e8da4efe08d27e61c42d782f8bffa)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-06T03:21:17Z
- **提交信息**: [Refactor][Models] Remove dead code from modeling files (#72092)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Antigravity <noreply@google.com>

### [904c9d6](https://github.com/vllm-project/vllm/commit/904c9d607ac380798c413f948bc39ac0548798d8)

- **作者**: aoshen02
- **时间**: 2026-12-06T03:02:16Z
- **提交信息**: [Bugfix] Do not create CUDA contexts in API server processes (#67756)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [9ce1215](https://github.com/vllm-project/vllm/commit/9ce12152c1038cdd16b711e5de53a8623a5a4d62)

- **作者**: weishu
- **时间**: 2026-12-06T02:28:04Z
- **提交信息**: [KV Connector] Sync the builtin LMCache MP connector with LMCache v0.5.8 (#68540)

Signed-off-by: deng451e <838677410@qq.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Yihua Cheng <yihua@tensormesh.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [fd19765](https://github.com/vllm-project/vllm/commit/fd19765228218521640b0821ce5a8d34f033ae9f)

- **作者**: Ｍａｒｋ
- **时间**: 2026-12-06T01:02:54Z
- **提交信息**: [Perf][Qwen4Exp] Add SM120 low-latency skinny GEMM plans and lm_head padding (#71869)

Signed-off-by: hyudryu <hydryu@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ca91696](https://github.com/vllm-project/vllm/commit/ca91696c6bf8e61c2b58723a3bc383eb60d9ec7f)

- **作者**: Yifei Wang
- **时间**: 2026-12-06T00:06:43Z
- **提交信息**: [PP] Unify intermediate tensor specs across the model runner and transports (#71947)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: LostFox11 <LostFox11@163.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-07
**监控日期**: 2026-12-06
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8172
- **最后更新**: 2026-12-07T03:13:38Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 5
- **主要提交者**: tjp_zju, Rahul Steiger, YuXuanZhou

## AI分析总结

# vllm-omni 昨日提交分析（6 条）

## 1. 主要更新类型

- **性能优化**：2 条内核相关提交（cuDNN 和 TRTLLM selected-block attention），占比最大
- **Bug 修复**：1 条超时处理修复
- **重构**：1 条部署配置整合
- **CI/构建**：1 条依赖安装
- **测试**：1 条稳定性测试用例

整体以底层计算优化和基础设施完善为主，无新增大功能。

## 2. 关键变更点与项目方向的关系

- **selected-block attention 内核**（#8338、#8337）：分别适配 NVIDIA cuDNN 和 TensorRT-LLM 的 selected-block attention 算子，直接服务于项目"fast serving"的核心目标，是多模态推理性能提升的关键基础设施。
- **部署配置整合**（#11326）：在 MRV2 成为默认后合并部署 profiles，简化配置管理，与项目"Easy...serving"的定位一致。
- **headless 阶段超时修复**（#11660）：确保部署阶段正确遵守超时，提升部署流程的可靠性。
- **Silero VAD 安装**（#11610）：为 duplex（全双工）夜间基准测试准备依赖，支撑语音场景的持续性能追踪。
- **MiniMax-H3-Image 稳定性测试**（#11405）：在 H800 和 A3 硬件上增加图像模型测试，扩展硬件兼容性验证覆盖面。

## 3. 对项目的影响和潜在意义

- 内核级 attention 优化可显著降低多模态推理延迟，是性能竞争力的核心来源。
- 部署流程修复与重构降低了运维复杂度，增强生产环境可用性。
- 测试与 CI 的持续完善为高频迭代提供质量保障，尤其在多硬件（H800/A3）和多模态（语音/图像）场景上。

## 4. 值得关注的技术点

- **selected-block attention**：一种选择性计算部分 KV 块的注意力机制，能大幅减少长序列推理的计算量，同时适配 cuDNN 和 TRTLLM 两条后端路径，体现了内核抽象层的设计灵活性。
- **MRV2 默认化后的配置收敛**：说明项目正在简化部署入口，降低用户上手门槛。
- **duplex 基准测试**：全双工语音交互是 vllm-omni 的差异化场景，其基准测试体系建设值得关注。

## 5. 对项目发展的综合影响

这些提交共同推进了 vllm-omni 作为"易用、快速、低成本"全模态模型服务平台的愿景：内核优化夯实性能底座，部署重构简化使用体验，测试与 CI 扩展保障多硬件多模态场景的稳定性。项目正从功能构建阶段稳步转向性能调优与工程成熟度提升阶段，为更大规模的生产部署做准备。

## 详细提交记录

### [17e2de2](https://github.com/vllm-project/vllm-omni/commit/17e2de27fdd66ebf923622446fce1e12a8d245b1)

- **作者**: tjp_zju
- **时间**: 2026-12-06T15:49:49Z
- **提交信息**: [CI/Build] Install Silero VAD for duplex nightly benchmarks (#11610)

Signed-off-by: tjp_zju <tom_zju@users.noreply.github.com>
Signed-off-by: wangyu <410167048@qq.com>
Co-authored-by: tjp_zju <tom_zju@users.noreply.github.com>
Co-authored-by: Kimi Code <noreply@anthropic.com>
Co-authored-by: wangyu <410167048@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [4915649](https://github.com/vllm-project/vllm-omni/commit/49156496e8c97cc1926c476c69eb14fb8a22b097)

- **作者**: YuXuanZhou
- **时间**: 2026-12-06T15:16:03Z
- **提交信息**: [Bugfix] Honor the stage timeout when headless stages fetch the deployment ID (#11660)

Signed-off-by: Qiuzhi Developer <198601147+YZYY95K@users.noreply.github.com>
Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: Qiuzhi Developer <198601147+YZYY95K@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [c95e181](https://github.com/vllm-project/vllm-omni/commit/c95e1813f30e840b90897a4d392da4f0a0c742f5)

- **作者**: amy-why-3459
- **时间**: 2026-12-06T13:25:25Z
- **提交信息**: [Refactor] Consolidate deployment profiles after MRV2 default (#11326)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Signed-off-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>

### [4993753](https://github.com/vllm-project/vllm-omni/commit/49937539305893cbd71e793a119a736bf28379e0)

- **作者**: Rahul Steiger
- **时间**: 2026-12-06T08:44:05Z
- **提交信息**: [Kernel] Add cuDNN selected-block attention adapter (#8338)

Signed-off-by: Rahul Steiger <rsteiger@nvidia.com>

### [6793ded](https://github.com/vllm-project/vllm-omni/commit/6793dedca04686cc093ba21f1c5f362df0ba08c9)

- **作者**: Rahul Steiger
- **时间**: 2026-12-06T06:37:34Z
- **提交信息**: [Kernel] Add TRTLLM selected-block attention plumbing (#8337)

Signed-off-by: Rahul Steiger <rsteiger@nvidia.com>

### [4bf2048](https://github.com/vllm-project/vllm-omni/commit/4bf204870361fbeea2f49d9a5816e4c7d77fed5f)

- **作者**: wangwei1254
- **时间**: 2026-12-06T01:01:32Z
- **提交信息**: [TEST] Add MiniMax-H3-Image stability cases for H800 and A3 (#11405)

Signed-off-by: wangwei1254 <wangwei1254@h-partners.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

---
