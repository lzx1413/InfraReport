# GitHub Stars 合并报告 - 2026-12-12

**合并日期**: 2026-12-13
**监控日期**: 2026-12-12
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


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2344
- **最后更新**: 2026-12-11T11:51:10Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3090
- **最后更新**: 2026-12-13T03:35:59Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2361
- **最后更新**: 2026-12-13T04:26:21Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7103
- **最后更新**: 2026-12-12T23:32:30Z

## 提交统计

- **昨日提交总数**: 17
- **提交者数量**: 4
- **主要提交者**: feih-nv, Adrian, Akaash Parthasarathy

## AI分析总结

# FlashInfer 昨日提交总结

## 主要更新类型

昨日工作以**性能优化**为核心，辅以**测试/CI 治理、功能新增与 Bug 修复**：性能方面覆盖 Rubin Decode 共享专家裁剪、cuDNN prefill 图复用、ragged prefill split-KV 修复、auto 后端调度放宽、MoE 通信重叠与编译缓存复用；测试方面系统性精简 PR 常规 lane 的笛卡尔全网格；功能方面新增 Rubin GenPhase Decode N64 配置与稀疏 MLA decode 预编译 API；另修复 NVFP4 预量化 MoE 量 scale 兼容性及 vLLM 互操作断言等问题。

## 关键变更

**性能线**：Rubin (SM107) Decode 按 forward 实际行数裁剪共享专家计算，128 行 MXFP8×MXFP4 前向降至 75.53 µs（7.2%）；cuDNN paged-prefill 从每 batch 一图改为按 short-chunk 类共享图，配合设备端选 split 数降低开销；修复 ragged prefill 中 cuDNN 选中 split-KV 却未实际分割的形状覆盖问题，最坏提速约 8 倍；放宽 cuDNN 9.29 门控至 9.24，让默认 PyTorch 环境用户获得优化；`backend="auto"` 基于实测数据扩大 cuDNN paged prefill 准入范围（Rubin、Hopper 短批次等）；MoE 路由交换与激活拉取重叠（EP4 提速约 5–8%）；N64 路由专家准入。

**测试与 CI 线**：四个 PR 将注意力、MoE、MLA 测试全网格移至 nightly `--full`，PR lane 改用 pairwise 覆盖（MLA decode 19,008 → 96 例），并新增 `valid_pairwise_product_cases` 助手修复 skip 吞掉有效配对的漏洞；新增 trtllm-gen MoE 权重准备的 49 个 CPU 直测，并借此修复缓存键缺设备维度的 Bug；H100 测试矩阵支持 `gpu_mode` 字段且向后兼容。

**工程化**：cuDNN-FE 编译缓存纳入 FlashInfer 自身缓存目录以支持容器持久化；新增稀疏 MLA decode 内核并行预编译 API，复用 GPU-less worker 池，缓解 CUDA graph 捕获时的编译冷启动；移除过严 host 断言恢复 vLLM 向后兼容。

## 项目影响

运行时收益直接惠及 vLLM/SGLang 等下游的高频小 batch、长 KV 场景；版本门控放宽与 auto 调度扩展扩大了优化的实际覆盖面；测试网格瘦身显著缩短 PR 反馈时间（B200 nightly 单个 MoE 测试曾占 5,841 秒）且不牺牲 nightly 覆盖；缓存持久化与预编译 API 降低生产部署摩擦；Rubin 相关提交完善了 Blackwell 家族新硬件的 MoE 支持矩阵。

## 值得关注的技术点

- **pairwise skip 漏洞修复**：为每个有效全网格行包含的值对补充首个有效行，防止配对丢失，思路严谨。
- **cuDNN 后端语义陷阱**：per-request 长度才触发 split-KV 计划，累计长度加宽松形状覆盖会导致计划被降级执行。
- **数据驱动的调度规则**：auto 后端按 head 数、cache/query 长度设细致阈值，是高性能内核库的核心工程实践。
- **多进程并发控制**：MLA 预编译使用专用锁避免阻塞 BF16 autotune，多 rank 场景下一编译多复用。
- **CUDA graph 可重放性**：图类设计用零长度序列填充实现 batch 共享，缓冲区只增不减。
- **高质量测试验证**：故意破坏 10 处缓存键逻辑均被捕获，体现变异测试的严谨设计。

## 总体评价

这些工作共同表明 FlashInfer 已进入精细化运营阶段：在多架构（Hopper、Blackwell、Rubin）与多后端（cuDNN、trtllm-gen、CUTLASS）上持续挖掘性能收益，同时通过 CI 治理和工程化改进夯实迭代效率与生产可用性，进一步巩固其作为下游推理框架底层内核供应商的技术领先地位。

## 详细提交记录

### [22e2fef](https://github.com/flashinfer-ai/flashinfer/commit/22e2fef3ab57f922a926462a9e98c23bd9e93672)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-12T18:27:12Z
- **提交信息**: perf(moe_ep): bound shared expert work for Rubin Decode (#10764)

## 📌 Description

Schedule Rubin GenPhase Decode shared-expert work using the forward's
row count. Stage through the last shared tile and reduce only the output
rows used by the call.

In the original Rubin EP4 benchmark, a 128-row MXFP8×MXFP4 graph forward
with an 864-row workspace went from 81.41 to 75.53 µs (7.2%).

## 🔍 Related Issues

Follow-up to #10326.

## 🚀 Pull Request Checklist

- [x] Ran pre-commit on the changed files.

## 🧾 Test Coverage Requirements

- GPU architecture: SM107
- CUDA Toolkit: CUDA 13
- Environment variables: none
- Optional packages: CuTe DSL


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved shared-expert execution for partial-token workloads.
Processing now respects the active row count when it differs from output
or workspace capacity.
* Staging is limited to the required rows, preserving workspace regions
beyond the staged data.
* Improved handling of zero-token inputs across supported execution
paths.
  * Autotuning correctness checks now compare only active output rows.
  * Requested output rows not covered by execution are zeroed.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Akaash Parthasarathy <akaashp@nvidia.com>

### [e6ef468](https://github.com/flashinfer-ai/flashinfer/commit/e6ef468cd7ecd78036bd35bcb720618dfcc12115)

- **作者**: Yang Xu
- **时间**: 2026-12-12T08:23:35Z
- **提交信息**: perf(cudnn): one paged-prefill graph per short-chunk class on SM100/SM103 (#10428)

**Draft.** This depends on cuDNN-FE NVIDIA/cudnn-frontend#3229 (the
split count is chosen on the device, `SPLIT_KV_RUNTIME`), #3230 (empty
declared rows cost no setup, decode or combine work) and #3236 (portable
compiled-cache tier). It is feature-gated on the `SPLIT_KV_RUNTIME`
knob, so an older cuDNN-FE keeps today's exact declarations.

## What this does

On SM100 / SM103, the bounded cuDNN paged-prefill path in
`BatchPrefillWithPagedKVCacheWrapper` (auto backend, D128) declares
**one graph per short-chunk class**. Today it declares one graph per
batch.

- **Batch 1 keeps its own graph.** cuDNN-FE compiles a batch-one kernel
for it, and b1 is the most frequent step in our vLLM trace.
- **From batch 2, a class shares one graph at the class batch.** Rows
past the live batch are zero-length sequences: lengths 0, indptr
repeated, block-table rows zeroed. The kernel picks the split count from
each launch's live lengths.
- **Class capacity** (`cudnn_class_batch`) follows where cuDNN-FE splits
the KV loop:
  - 16 when the class Q bound packs GQA heads (strictly fewer Q tiles);
- otherwise one wave of unpacked units (`sm_count // (num_qo_heads × Q
tiles)`, which is 4 for 32 heads on 148 SMs);
  - larger batches keep the exact declaration.
- **Unchanged:** Q bounds (64, or tile-rounded) and the power-of-two KV
bound are today's.
- **CUDA graphs:** fixed-batch wrappers declare the same class graph.
- Owned lengths, block table and padded offsets are sized once for every
class a fixed batch can reach, and only grow; each plan refreshes them,
so a retained capture of any class replays the current step.
  - Class graphs declare no per-wrapper total, so wrappers share them.
  - Caller-owned block tables keep exact batches.

## Graph set per wrapper config

The example config is 32 / 8 heads, D128, BF16, page 64. Each line below
is per KV power-of-two bucket; KV is a runtime extent, so buckets add
graphs, not kernels.

| steps | graph | engine / kernel |
|---|---|---|
| b1, q ≤ 64 | dedicated b1 graph (1, 64, kv) | single-Q, device split,
GQA-packed, batch-one |
| b1, 64 < q ≤ 128 | dedicated b1 graph (1, 128, kv) | single-Q, device
split, unpacked, batch-one |
| b2-16, q ≤ 64 | class graph (16, 64, kv) | single-Q, device split,
GQA-packed |
| b2-4, 64 < q ≤ 128 | class graph (4, 128, kv) | single-Q, device
split, unpacked |
| b5-16 at 64 < q ≤ 128, b > 16, and q > 128 | exact declarations as
today | B200: backend for b5-16 q ≤ 128, FROST multi-Q for fresh
prompts; B300: FROST multi-Q |

**Kernel menu (what warmup precompiles).** This is the FlashInfer auto
domain for this config (batch ≤ 256, ≤ 16384 tokens, KV ≤ 65536),
enumerated cold.

| GPU | today (cuDNN-FE #3227) | with this PR | compile, cold |
|---|---|---|---|
| B200 | 6 kernels | 6 kernels: 4 single-Q split (packed / unpacked ×
batch-one / not) + 2 multi-Q (batch-one / not) | 25 s |
| B300 | 5 kernels | 5 kernels: 4 single-Q split + 1 multi-Q | 36 s |

- **The menu does not grow, but each split kernel now serves a whole
class.** Its count follows the live lengths, so the menu does not depend
on which batches show up at runtime. That is the property warmup
precompile needs.
- **Graph count over the same domain: 1566 → 1518.** The domain is
dominated by fresh-prompt and b > 16 steps, which keep exact
declarations. Within b2-16 short chunks, about 96 per-batch graphs
become 2 class graphs per KV bucket.

## Warmup: `flashinfer.cudnn.precompile_cudnn_paged_prefill`

It runs one representative step per graph class through the auto
wrapper: batch one at both Q bounds, the two short-chunk classes, and
fresh prompts at batch 1 and 2. That compiles the whole menu above
before the first request.

First-request latency in a fresh process, for 7 requests whose lengths,
batches and KV extents differ from the warmup's:

| | B200 | B300 |
|---|---|---|
| first request, no warmup | 7.2-7.7 s | 23.6-27.3 s |
| first request, after warmup | 4-6 ms | 4-7 ms |
| compile stall over the 7 requests, no warmup | 26 s | 36-50 s |
| compile stall over the 7 requests, after warmup | 0.03 s | 0.05 s |
| warmup at init, empty compiled cache | 26.5 s (6 kernels) | 33-51 s (5
kernels) |
| warmup at init, persisted compiled cache | 3.4-3.7 s | 20-36 s (node
I/O-bound) |

After warmup, no request compiles anything
(`test_precompile_covers_later_requests`). On the B300 node, plain
Python import also took 21-48 s, against 5-8 s on B200.

## Shipping the kernels in the jit-cache provider wheels

- **Build.** `flashinfer.cudnn.aot_bundle.build_cudnn_frontend_bundle`
compiles a config set's paged-prefill kernels on a GPU of the provider's
architecture and keeps cuDNN-FE's portable entries
(NVIDIA/cudnn-frontend#3236).
- **Package.** `FLASHINFER_JIT_CACHE_CUDNN_BUNDLE` stages that bundle
into `flashinfer-jit-cache-<arch>` under `jit_cache/cudnn_frontend/`.
- **Load.** Before the first cuDNN handle, FlashInfer seeds cuDNN-FE's
compiled cache from every installed bundle. cuDNN-FE accepts an entry
only when it was built with the identical cuDNN-FE, CuTe DSL and
tvm-ffi, on the same compute capability.
- **Shim.** It now accepts a provider that carries only a cuDNN-FE
bundle.

Gate: fresh venv and fresh caches, pinned cuDNN-FE 1.35.0 wheel, first
requests with **no warmup call**:

| | B200 (sm100a) | B300 (sm103a) |
|---|---|---|
| bundle entries seeded / rejected | 24 / 0 | 20 / 0 |
| cuDNN-FE compiled-cache misses on requests | 0 (6 hits) | 0 (5 hits) |
| first request, with / without the provider wheel | 1.06 s / 4.57 s |
1.44 s / 3.96 s |
| 7 distinct-class requests, total | 2.0 s / 22.6 s | 2.7 s / 16.9 s |
| provider wheel size | 2.0 MB | 1.7 MB |

- Outputs match a float32 reference (max abs error 0.0049, bf16).
- The gate's provider wheels carried only the cuDNN-FE bundle;
FlashInfer's own AOT modules were not built for it.
- This should land after flashinfer-ai/flashinfer#10425, so FlashInfer's
compiled-cache location is configured before seeding (both hook cuDNN
handle creation).

## Gates (B200 1000 W and B300)

Class graphs vs generic per-shape graphs, b ≥ 2, same build,
interleaved, ABBA. Results are GPU kernel time.

| | vLLM trace | 120-step synthetic |
|---|---|---|
| B200 | 1.9% slower mean (worst 2.3% slower) | 0.1% faster (worst 1.5%
slower) |
| B300 | 1.1% faster (worst 0.0%) | 0.0% (worst 1.7% slower) |

The dedicated b1 graph is within ±1.2% of the per-shape b1 graph on both
GPUs.

**Captured replay** through fixed-batch CUDA-graph wrappers, class vs
per-shape at b ≥ 2: geomean 1.1% slower on B200 (worst 1.9%) and 1.2%
slower on B300 (worst 2.0%). `test_cudnn_paged_auto_boundaries.py`: 52
passed on B200 and B300.

## Tests

- `test_cudnn_class_batch` (CPU): capacity rule, covering batch one,
packed, unpacked, MHA, past the class, and longer chunks.
- `test_short_chunk_class_shares_one_graph` (SM100 / SM103): batches 3
and 7 plan one graph key at batch 16 and match FA2.
- The existing `test_paged_auto_boundary_replay` short-batch cases now
run through class graphs. They are checked against FA2, an FP64 oracle
and CUDA-graph replay.
- `test_captured_class_graph_replans_within_retained_buffers`: a fixed
batch-3 CUDA-graph wrapper captures the q64 class, replays a replan,
moves to the q128 class with the same owned pointers, and shares its key
with a batch-5 wrapper.
- Local SM100: `test_cudnn_paged_auto_boundaries.py`,
`test_cudnn_wrapper_regressions.py` and
`test_cudnn_paged_full_prefill_auto.py` give 387 passed and 1 failed.
The failure is
`test_ragged_cpu_prefixes_avoid_sync_and_preserve_device_bindings[cutlass]`:
an explicit cutlass-backend test that fails in this environment's
cutlass JIT arch detection.

<sub>claude::5dc4a02a-5eca-4de5-b4c9-70f443adcf88 — "F6S task from
spectraweaver guide" (F10Ib). Written by an AI agent (Claude Code) for
Yang Xu.</sub>

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an option to precompile cuDNN paged-prefill kernels for
representative configurations before requests arrive.
* Eligible short-query batches can share compatible CUDA graphs, while
retaining exact batch sizing where needed.
* cuDNN compiled kernels can be bundled and reused across processes
through the configured cache.
* Paged-prefill planning supports padded graph capacity for supported
short-query batch classes.
* **Documentation**
* Added guidance on paged-prefill graph classes, warmup, and
compiled-kernel caching.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2b188b0](https://github.com/flashinfer-ai/flashinfer/commit/2b188b010111fb7f16778e8ced53dd98f659bff1)

- **作者**: Yang Xu
- **时间**: 2026-12-12T06:24:50Z
- **提交信息**: test: cut small-op regular grids to code paths and real configs (#10656)

## 📌 Description

Shrinks the regular (PR) lane of six small-op test files to the cases
that select distinct kernels or match real callers. `--full` (nightly)
still collects every original case: no axis value was removed.

Regular-lane cases per file:

| file | regular before -> after | `--full` |
|---|---|---|
| `tests/utils/test_activation.py` | 2737 -> 313 | 2737 (unchanged) |
| `tests/model_optimizations/test_dsv3_fused_routing.py` | 5769 -> 328 |
5769 |
| `tests/model_optimizations/test_cake_tinygemm2_wgmma.py` | 2652 ->
1500 | 2652 |
| `tests/model_optimizations/test_cake_tinygemm2_tcgen05.py` | 5554 ->
2116 | 5554 |
| `tests/norm/test_rmsnorm_fp4_quant_cute_dsl.py` | 1011 -> 371 | 1011 |
| `tests/norm/test_add_rmsnorm_fp4_quant_cute_dsl.py` | 1225 -> 541 |
1225 |

What the regular lane keeps:

- **activation** (`silu/gelu/gelu_tanh_and_mul`): pairwise over dim x
batch x seq x PDL. Every vector width (dims 855/1710/3420/others select
1/2/4/8) and both the split and one-block-per-row launches are still
exercised. Only `batch * seq` reaches the kernel. Two extra 128-row
cases (dim 1710 and 3420, PDL off) keep the unrolled split kernel at
vector widths 2 and 4 with PDL off. The small-batch split test and the
CUDA-graph test are unchanged.
- **fused_topk_deepseek**: each score x bias dtype pair is a separate
template instantiation. All 9 pairs run on the DeepSeek-V3 config (256
experts, 8 groups, topk_group 4, top-8) and on the >128-expert
single-group kernel. Every other valid grouped (topk_group, top-k) runs
in fp32, the dtype SGLang passes, and in bf16. In the replay tests the
regular lane drops only cases that skip. Cake-vs-default rotates the
dtype pairs across config x profile and runs each config once at T = 1,
4096 and 65536.
- **tinygemm2 wgmma (SM90)**: on a cold cache nearly all of this test's
time is one nvcc build per program. In the H100 CI run, 455 s of the
parity test's 461 s was spent in the first case of each of the 84
programs. The regular lane builds 45 programs. These are the bias+PDL
program of every stem, the variant SGLang's GPT-OSS router calls, plus
the programs the dispatch and subnormal tests build anyway. Each kept
program still runs every shape.
- **tinygemm2 tcgen05 (SM100)**: the parity test runs every program on
half the shapes, and each shape runs on 18 programs: every tile, with
both PDL modes, both bias modes and both input distributions.
`routes_bitwise` runs the smallest and largest shape of each
(capability, tile) window group. The CPU-only windows test, which checks
every route, is unchanged.
- **CuTe-DSL rmsnorm/add_rmsnorm + FP4 quant**: every multi-axis test
with at least 32 cases uses pairwise. Pairwise keeps every hidden_size x
dtype pair, so every compiled kernel variant is still built. Only the
batch/seq combinations shrink, and those are runtime arguments.

The tests use the existing `parametrize_product(..., regular=...)`
helper. Test bodies are unchanged.

## 🔍 Related Issues

Part of the test-grid reduction effort (regular lane cut to expected
usage, full grid nightly).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually on the changed files and fixed any
reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/utils/test_activation.py
tests/model_optimizations/test_dsv3_fused_routing.py
tests/model_optimizations/test_cake_tinygemm2_wgmma.py
tests/model_optimizations/test_cake_tinygemm2_tcgen05.py
tests/norm/test_rmsnorm_fp4_quant_cute_dsl.py
tests/norm/test_add_rmsnorm_fp4_quant_cute_dsl.py`

Validation: the regular lane was run on H100 NVL. The SM100 files were
run on an SM100 part with 68 SMs, for functionality only. Each run used
a cold JIT cache, and the times are pytest wall time.

| file | before | after |
|---|---|---|
| test_activation.py (H100) | 2737 passed, 67.5 s | 307 passed, 13.6 s |
| test_dsv3_fused_routing.py (H100) | 646 passed / 5123 skipped, 114.1 s
| 191 passed / 137 skipped, 36.4 s |
| test_cake_tinygemm2_wgmma.py (H100) | 2652 passed, 491.9 s | 1500
passed, 250.4 s |
| test_cake_tinygemm2_tcgen05.py (SM100, functional) | not run (on H100
all GPU cases skip) | 2116 passed |
| both rmsnorm FP4 files (SM100, functional) | not run | 912 passed |

`pytest --collect-only --full` counts match the original totals for all
six files.

With a warm JIT cache the wgmma saving mostly disappears, because its
cost is program builds.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM90 (wgmma, activation, routing default backend);
SM100/SM103 (tcgen05, CuTe-DSL FP4 norm, Cake routing)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cutlass-dsl (CuTe-DSL norm tests)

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

### Changes after review

- activation: two PDL-off split-kernel cases (+6 across the three
tests).
- tcgen05 parity: the selection rotates PDL / bias / wide across tiles
per shape (same 252 cases).
- SM100 (68-SM dev part, functionality only), new head:
`test_cake_tinygemm2_tcgen05.py` 2116 passed.
- A100 (H100 was occupied), new head: `test_activation.py` 163 passed /
150 skipped (PDL-on cases skip below SM90); the PDL-off split-kernel
cases run here.

- The PR lane gives up some coverage; `--full` keeps all of it:
- wgmma: 39 programs, mostly `_NOBIAS_PDL` and no-PDL bias variants of
stems the router does not pick. Each one differs from a kept program
only in the bias epilogue or the PDL instructions.
  - dsv3: the 7 mixed dtype pairs on the non-DSV3 grouped configs.
- tcgen05: end-to-end bitwise checks for most routed shapes. Their
routing decisions are still asserted by the windows test.
- Gap noticed but not changed: the FP4 norm tests use neither 7168
(DeepSeek) nor 2880 (GPT-OSS) as a hidden size, though both are real
vLLM NVFP4 targets.
- AI assistance: the grid analysis, the edits and the measurements were
done with Claude Code.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- note to self: claude::2a1ffc5e-8fc2-45e3-8d42-0a6788a7c0cc —
"Spectraweaver guide worker GRIDCUT brief" -->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Reduced test-matrix runtime by selecting representative parameter
combinations while retaining coverage across key shapes, configurations,
data types, and execution paths.
* Added support-based filtering for routing tests so unsupported
combinations are excluded from test runs.
* Applied pairwise parameter coverage to normalization and activation
tests, preserving their existing test cases and assertions.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8466dd3](https://github.com/flashinfer-ai/flashinfer/commit/8466dd3d3b4e493808b8deb3a945283f5d80a9b6)

- **作者**: Yang Xu
- **时间**: 2026-12-12T06:09:20Z
- **提交信息**: test(moe): generate only runnable trtllm-gen MoE cases; cut the regular grid (#10657)

## 📌 Description

The trtllm-gen fused MoE test grids are Cartesian products that
`skip_checks` filters at run time. On the B200 nightly (`--full`), 5,599
of the 6,385 nodes in `tests/moe/test_trtllm_gen_fused_moe.py` skip, and
1,018 of the 1,176 nodes in the three
`..._routing_renormalize_{bf16,fp8,fp4}.py` files skip. In
`test_deepseekv3_routing`, 4,714 of 4,800 nodes skip (98%). The file is
the largest single test unit on B200 (5,841 s, 81% of the per-file cap).

Every `skip_checks` reason except the arch gate depends only on the
parameters (compatible impls / intermediate sizes / activations per
routing config, layout compatibility, Geglu and fp32-logits quant
limits, MXINT4 alignment). This PR moves them to collection time and
cuts the regular (PR) lane. The full runnable grid stays under `--full`.

- `tests/moe/utils.py`: `skip_checks` is split into a pure
`static_skip_reason(...)` and the device part (arch gate, Prims-TS
availability, SM103 MxFP4xBf16 xfail). The reasons are the same, so the
collection filter and the runtime skip cannot drift.
- `tests/moe/trtllm_gen_fused_moe_utils.py`: `moe_parametrize(params,
regular=, pairwise=, valid=, fixed=)` is built on `parametrize_product`.
It enumerates the product and drops what `static_skip_reason` (or a
test-specific `valid`) rejects. `--full` then runs every remaining
combination. The regular lane keeps the combinations its filter accepts,
optionally reduced to a pairwise cover. `pairwise=<keys>` covers the
named keys jointly, so every (quant, weight layout, activation) kernel
combination stays and is paired with each routing config, token count
and logits dtype.
- Regular lane: one `intermediate_size` per routing config (the model
size where there is one: 768 Qwen3-30B-A3B, 512 Qwen3-Next, 2688
Nemotron-3 Super, 384 for the 2048-expert config, 1024 for DSv3 and
Llama4). The token boundary pair {8, 3072} is kept. The bias and
non-gated Relu2 shape sweeps use a pairwise cover. `test_moe_lora_delta`
filters its in-test skips with `valid=`.
- `intermediate_size=2048` is removed from `test_mxfp4_moe_gemm_bias` /
`test_fp4_moe_gemm_bias`. Swiglu skips I > 1024, so those 27 nodes never
ran.
- Dead rows found: `Situ_*` in `test_deepseekv3_routing` never ran,
because no routing config lists Situ (1,920 nodes). They are now never
generated.

| file | before (regular = full) | after regular | after `--full` |
|---|---|---|---|
| test_trtllm_gen_fused_moe.py | 6,385 | 349 | 786 |
| …renormalize_bf16.py | 288 | 7 | 16 |
| …renormalize_fp8.py | 456 | 18 | 112 |
| …renormalize_fp4.py | 432 | 9 | 30 |

`--full` after = exactly the B200 nightly pass counts (786 / 16 / 112 /
30). A classification run with the compute capability patched to (10, 0)
shows no `skip_checks` skip left in the converted grids. In the regular
lane, every converted function keeps 100% of its kernel triples, and
100% of triple × routing config / num_tokens / logits dtype /
zero-hidden-states pairs. The regular lane loses some (triple,
intermediate_size) cells and tokens=768 for Llama4 / FP8 per-channel.
`--full` and `tests/moe/test_unified_moe_fuzz.py` still cover them.

Time (estimated; no per-test B200 junit exists, so this is B200 file
time × kept / passing nodes):
- Regular lane on B200: about 10,760 s → about 3,900 s (fused_moe 5,841
→ ~2,590 s; renormalize bf16 665 → ~290, fp8 1,939 → ~310, fp4 2,319 →
~700).
- Nightly `--full`: same runnable cases, minus about 6,600 skip nodes of
overhead.
- Non-SM10x GPUs: these files are all-skip; the big file's pytest
session time on an L40S went 8.45 s → 2.72 s (same host, loaded;
measured).

Validation:
- `pytest --collect-only` regular / `--full` counts above.
- Functional run on SM100: not done yet (no GPU lease was available).
Needs `/bot run` on B200 before merge.
- `pre-commit run` on the changed files.

This change was prepared with AI assistance (Claude Code).

## 🔍 Related Issues

Part of the test-cost work tracked in #3605. An alternative of deleting
`intermediate_size` values was considered; this PR keeps them under
`--full` instead.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually on the changed files and fixed any
reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.). (Sampled on SM100; full
B200 run requested below.)
- [ ] This PR requires **full-scope** CI, not targeted tests.

Suggested CI test targets: `tests/moe/test_trtllm_gen_fused_moe.py
tests/moe/test_trtllm_gen_fused_moe_routing_renormalize_bf16.py
tests/moe/test_trtllm_gen_fused_moe_routing_renormalize_fp8.py
tests/moe/test_trtllm_gen_fused_moe_routing_renormalize_fp4.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 (B200 / B300); other archs skip.
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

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

### Changes after review

- `moe_parametrize`: forwards `moe_gemm_backend` to
`static_skip_reason`; keeps all rows when the pairwise projection has
one axis; rejects `pytest.param` marks; returns an empty parameter set
if nothing survives.
- `test_moe_lora_delta`: the collection predicate and the runtime guard
share `_lora_skip_reason`.
- Collected counts unchanged.

- Node ids change to `<param ids>-case-N`, where N is the index in the
runnable `--full` list. Any id-keyed allow/deny list needs updating.
- `static_skip_reason` is the single source of truth. Widening a
compatibility list automatically adds the new combinations to both
lanes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- note to self: claude::2a1ffc5e-8fc2-45e3-8d42-0a6788a7c0cc —
"Spectraweaver guide worker GRIDCUT brief" -->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Refined MoE test matrices across routing, quantization, layouts,
activations, shapes, bias options, and LoRA scenarios.
* Added pairwise coverage for selected configurations and compatibility
filtering to focus tests on runnable combinations.
  * Updated renormalization test coverage for BF16, FP4, and FP8 cases.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [12405bd](https://github.com/flashinfer-ai/flashinfer/commit/12405bdddb04e975c076f88f2c1d250ac16cd1ce)

- **作者**: Yang Xu
- **时间**: 2026-12-12T05:53:37Z
- **提交信息**: test(attention): pairwise regular grids for block-sparse and trtllm-gen prefill (#10655)

<!-- .github/pull_request_template.md -->

## 📌 Description

`tests/attention/test_block_sparse.py` (11,016 cases) and
`tests/attention/test_trtllm_gen_attention_prefill.py`
(15,260 cases) ran their full Cartesian grids in every PR run. This PR
keeps those grids under `--full` (nightly).
The regular lane now runs a pairwise subset that keeps every axis value
and every valid value pair.

**New helper.** `tests/infra/test_helpers/parametrize.py` gets
`valid_pairwise_product_cases(is_valid, required=())`,
a `regular=` selector for `parametrize_product`. It:
- drops pairwise rows that the test body would skip (for example
`num_qo_heads % num_kv_heads != 0`, `M % R != 0`,
`skips_softmax` with mixed Q/KV dtypes, `s_qo > s_kv`, cute-dsl with
head_dim_qk 192);
- adds the first valid row for every value pair that some valid
full-grid row contains, so skips cannot hide a pair;
- appends explicit must-keep cases.
- tracks covered pairs by axis/value index, so unhashable values (dicts,
lists) work.

Plain pairwise loses pairs when its rows land on skipped combinations;
this helper fixes that.
`tests/cpu/infra/test_valid_pairwise_product_cases.py` covers it.

**Block-sparse** (`BlockSparseAttentionWrapper`,
`VariableBlockSparseAttentionWrapper`):
- `test_block_sparse_attention`: 10,368 -> 78 cases (39 rows x {auto,
vsa_blackwell}). Pinned rows:
  - the CUDA-core decode path (`R * group_size < 4` without a mask);
- the `vsa_blackwell` cases (R == C == 128, head_dim 128, no mask; group
size 1/4/16, which covers pack_gqa; num_qo_heads 1/4/16 and num_kv_heads
1/4/16 each appear in a runnable vsa_blackwell row).
- `mask_inside_block` stays on both values. On SM90 it selects fa2
(custom mask) vs fa3.
- `test_variable_block_sparse_attention_wrapper`: 648 -> 22.

**trtllm-gen prefill:**
- `test_trtllm_batch_prefill`: 8,960 -> 75. All 7 Q/KV/O dtype triples
(incl. fp8 and nvfp4 output, nvfp4 KV),
head_dim 128/256, all 10 batch/page/head shapes, sinks, skip-softmax,
causal, HND/NHD, shared/separate paged-KV
  index.
- `test_trtllm_gen_prefill` (`trtllm_ragged_attention_deepseek`): 5,184
-> 44. Both backends, DeepSeek 192/128 and
  128/128 MLA dims.
- `test_trtllm_batch_prefill_head_dim_512`: 576 -> 15.
- The tiny-KV contract tests, arch-specific cubin variants and small
tests are unchanged.

| File | Regular before -> after | `--full` before -> after |
|---|---|---|
| `tests/attention/test_block_sparse.py` | 11,016 -> 100 | 11,016 ->
11,016 |
| `tests/attention/test_trtllm_gen_attention_prefill.py` | 15,260 -> 674
| 15,260 -> 15,260 |

Pair coverage of runnable rows, regular vs full: 245/245, 135/135,
521/521, 254/254, 237/237 value pairs for the
five converted tests.

Wall time ([M] measured, [E] estimated):
- block-sparse on H100: CI 211 s [M] -> ~5-10 s [E] from warm-equivalent
junit sums (local before 94.6 s vs after
  9.7 s, excluding JIT-build cases).
- trtllm prefill on H100 is all skips: 36 s [M] -> ~2 s [E].
- On Blackwell the three converted trtllm tests go from 14,720 to 134
cases. There is no B200 per-file baseline, so
  the expected saving is ~99% of their runtime [E].

The PR lane gives up 3-way and higher interactions; nightly `--full`
still covers them.

## 🔍 Related Issues

Part of the test-grid reduction effort (regular lane = expected usage;
full grid stays nightly).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run on the changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/attention/test_block_sparse.py
tests/attention/test_block_sparse_cutile.py
tests/attention/test_trtllm_gen_attention_prefill.py
tests/cpu/infra/test_valid_pairwise_product_cases.py
tests/infra/test_sharding/test_pytest_plugin.py`

Validation, after-grid:
- H100: `test_block_sparse.py` 60 passed / 38 skipped (the skips are
vsa_blackwell).
- SM100: `test_block_sparse.py` 63 passed / 35 skipped (the 3 pinned
vsa_blackwell rows pass).
- SM100: `test_trtllm_gen_attention_prefill.py` 593 passed / 82 skipped,
0 failed. Skips: arch-specific cubin variants
and fp16-softmax, cute-dsl head_dim 192, one head_dim 512 window case.
`test_trtllm_batch_prefill` was rerun on the
  final grid: 75 / 75 passed.
- `--collect-only --full` matches the original item counts for both
files.
- The SM100 runs used a non-B200 SM100 part, for function only; no
timing from them is quoted as Blackwell
  performance.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM90 (block-sparse fa3 path); SM100/SM103
(trtllm-gen prefill, vsa_blackwell); any for the CPU helper test
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `quack-kernels` for the vsa_blackwell cases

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

### Changes after review

- `valid_pairwise_product_cases` tracks coverage by value index
(unhashable values now work; new CPU test).
- Pinned two more vsa_blackwell rows: `num_kv_heads=16` and
`num_qo_heads=1` (+2 cases).
- SM100 (68-SM dev part, functionality only), new head:
`test_block_sparse_attention` 44 passed / 34 skipped; all 5 pinned
vsa_blackwell rows pass. CPU helper test: 3 passed.

- `valid_pairwise_product_cases` is generic and can replace plain
`pairwise_product_cases` wherever a grid has
  skip-only combinations.
- No axis value was removed, so the nightly grid is identical.
- The `todo(Siyuan)` comment on `window_left` was reworded only because
the line moved (the guardword hook rejects
  lowercase `todo`).
- Prepared with AI assistance (Claude Code). Usage evidence and per-axis
rationale were checked against vLLM/SGLang
  call sites and the wrapper dispatch code.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- note to self: claude::2a1ffc5e-8fc2-45e3-8d42-0a6788a7c0cc —
"Spectraweaver guide worker GRIDCUT brief" -->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded coverage for attention test scenarios, including block-sparse
and prefill configurations.
* Added checks that selected parameter combinations are valid, unique,
cover required cases and valid value pairs, and reject invalid required
cases.
* Refined test-case selection to exercise representative valid
combinations while excluding incompatible configurations, including
mismatched data types and unsupported sequence or head-dimension
combinations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ba0645f](https://github.com/flashinfer-ai/flashinfer/commit/ba0645f3552f761a67634f45db2a5bf129979177)

- **作者**: Yang Xu
- **时间**: 2026-12-12T05:48:10Z
- **提交信息**: test(moe): direct CPU tests for trtllm-gen MoE weight-prep helpers; key permute cache by device (#10650)

<!-- .github/pull_request_template.md -->

## 📌 Description

Adds direct CPU tests for the trtllm-gen MoE weight-preparation helpers.
Until now these helpers were only exercised indirectly, through
Blackwell-only end-to-end MoE tests. The PR also fixes a latent
cache-key gap that the tests found.

**Commit 1: `test(moe)`** adds
`tests/cpu/moe/test_trtllm_moe_weight_prep_helpers.py`: 49 cases,
0.2–0.4 s, no GPU needed.
- `get_shuffle_matrix_a_row_indices` and
`get_shuffle_matrix_sf_a_row_indices` are checked against an independent
loop reference. The sweep is M ∈ {128, 256, 768} × `epilogue_tile_m` ∈
{64, 128, 256}, covering the 16-row and 32-row block maps. A literal
check pins the 32-row map, and unaligned M is rejected.
- `get_reorder_rows_for_gated_act_gemm_row_indices` is checked against a
reference interleave of the two halves. Odd M is rejected.
- `_maybe_get_cached_w3_w1_permute_indices` must equal
`reorder[shuffle]` for gated and non-gated GEMMs, with `num_elts_per_sf`
∈ {None, 16, 32}. `get_w2_permute_indices_with_cache` must equal the
plain shuffle.
- Cache behaviour:
  - A repeat call returns the cached object.
- Each key argument (shape, `epilogue_tile_m`, `num_elts_per_sf`,
`is_gated_act_gemm`) creates a separate entry.
  - The w3_w1 and w2 namespaces do not collide in a shared dict.
- `deduce_trtllm_gen_tensor_dtype` has every branch covered:
  - bf16.
  - fp8 without a scale gives E4m3; fp8 with a scale gives MxE4m3.
- uint8 is told apart as NVFP4 (scale numel = n/16) or MXFP4 (n/32) for
2-D and 3-D shapes.
- A missing scale raises an error, and unsupported dtypes raise
`ValueError`.

I broke the helpers on purpose in 10 ways and the tests caught all 10:
- Each of the cache-key fields dropped from the key.
- w2 cached under the w3_w1 namespace.
- An inverted shuffle mapping.
- The block size of 32 replaced by 16.
- The gated reorder halves swapped.
- The NVFP4/MXFP4 threshold flipped.

**Commit 2: `fix(moe)`** adds `dst_*_weight.device` to both
permute-indices cache keys. Both helpers move the indices onto the
weight's device before caching them, but the key had no device. A dict
shared across devices would therefore return indices that live on the
first caller's device. This is latent today: in-tree callers, vLLM and
SGLang all keep one dict per device-local layer. The fix makes the key
match what the cached value depends on.
`test_cache_key_separates_devices` (CPU vs `meta`) fails without the fix
and passes with it.

## 🔍 Related Issues

Part of the test-coverage tracker #3605.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Ran on the changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.). `pytest
tests/cpu/moe/test_trtllm_moe_weight_prep_helpers.py` gives 49 passed
with `CUDA_VISIBLE_DEVICES=` (no GPU visible).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/cpu/moe/test_trtllm_moe_weight_prep_helpers.py
tests/moe/test_trtllm_gen_fused_moe.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: none for the new tests (CPU lane). The end-to-end
check of the cache-key change needs SM100
(`tests/moe/test_trtllm_gen_fused_moe.py`).
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
  none

## Reviewer Notes

- The cache-key change is in its own commit, so it can be dropped if you
prefer to keep this PR test-only.
- The new tests compare against literal and loop references instead of
calling the helpers a second time, so a bug shared by the helper and its
reference cannot cancel out.

AI-assisted (Claude Code).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<sub>note to self: claude::13558f99-3f54-4e48-bdf2-f49b557af3cc —
"TESTRFC task brief" · cwd /home/scratch.yanxu_libs/flashinfer ·
workspace /data/yanxu/worktrees/testrfc-moeprep</sub>


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved MoE weight preparation across devices by keeping
permutation-cache entries separate for tensors on different devices.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d836066](https://github.com/flashinfer-ai/flashinfer/commit/d836066f6e594458c38c2e249bc1b9d3ee7dcb61)

- **作者**: Yang Xu
- **时间**: 2026-12-12T05:48:01Z
- **提交信息**: test(mla): pairwise regular grid for trtllm-gen MLA decode tests (#10654)

## 📌 Description

`tests/attention/test_trtllm_gen_mla.py` collected 20,800 nodes on every
lane. `test_trtllm_batch_decode_mla` alone was a 19,008-node Cartesian
product of three backends and every option. Each backend runs on one
architecture family and rejects most options, so on any single GPU most
of these nodes skip: H100 CI ran 111 of 20,789 nodes, and B200 nightly
passed 8,396 and skipped 12,375.

This PR moves three tests to `parametrize_product`, so the regular lane
runs a reduced grid and `--full` keeps the complete Cartesian product.

- `test_trtllm_batch_decode_mla` (19,008 -> 96): pairwise inside each
backend's supported domain. trtllm-gen gets 35 cases over all axes.
cute-dsl gets 27, using DeepSeek dims with `enable_pdl=None`, no
skip-softmax and shared page indices. xqa gets 33, using 128 heads, fp8
and q_len 1. Every batch size from 1 to 1024 runs with every head count
(128/64/32) on trtllm-gen. Those are the axes that move the
swaps/keeps-MmaAb, 2CTA and KV-split thresholds in `fmhaKernels.cuh`.
Two extra cases: the LSE-guard fallback (batch 1024, 128 heads, q_len 2,
bf16), and the LSE check on the smaller MLA dimensions (32 heads, batch
2, bf16, separate page indices).
- `test_trtllm_batch_decode_mla_sparse` (1,344 -> 23): pairwise.
- `test_trtllm_batch_decode_grouped_mla` (60 -> 12): an explicit list.
Each head count (8/16/32) runs on both sides of the grouped kernel's
`ceil(q_len*heads/64)` CTA buckets (headDimPerCtaV 128 / 256 / 512), and
each head count is tested with both dtypes.

The test bodies are unchanged. `--full` still collects 20,800 nodes. The
regular lane collects 519.

## 🔍 Related Issues

Part of the test-grid reduction effort for the regular CI lane.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --files
tests/attention/test_trtllm_gen_mla.py` and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.). The changed tests pass
on SM100. Unrelated failures on the 68-SM dev part are listed below.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

  Suggested CI test targets: `tests/attention/test_trtllm_gen_mla.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100/SM103 (trtllm-gen, cute-dsl), SM120/SM121
(xqa)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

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

### Changes after review

- Added a regular trtllm-gen case that checks LSE on the smaller MLA
dimensions (+1 case).
- SM100 (68-SM dev part, functionality only), new head:
`test_trtllm_batch_decode_mla` 63 passed / 33 skipped (xqa); the new LSE
case passes.

### Validation

| | before | after |
|---|---|---|
| collected, regular | 20,800 | 519 |
| collected, `--full` | 20,800 | 20,800 |
| H100 NVL, regular lane (pytest time) | 24.5 s, 117 pass / 20,683 skip
| ~5 s, 117 pass (estimate; the passing tests are unchanged and the H100
was not free to measure) |
| SM100 (68-SM dev part, functionality only) | not run | 405 pass / 88
skip / 25 fail, 240 s |
| B200 regular lane (estimate) | ~357 s (nightly `--full` time; regular
= full before) | ~17-60 s (estimate: removes 7,995 of 8,396 passing
nodes; cold-cache module loads keep part of the cost) |

On SM100 all three changed tests pass: main 62 pass + 33 xqa skips,
sparse 23, grouped 12. The 25 failures are all in tests this PR does not
change; we believe they are device/toolkit-specific (not re-run on
B200):
- The CAKE BF16 route tests expect B200/B300 SM-count route tables
(148/152 SMs) and get different routes on the 68-SM part.
- The CGA-selection test also depends on SM count.
- Two `load_inline` tests failed to compile because `cusparse.h` is
missing from the local toolkit.

Coverage trade-off: the regular lane covers every pair of axis values
within each backend, but not every triple. The nightly `--full` lane
still runs the complete grid. xqa regular cases were not run because no
SM12x GPU was available.

This PR was prepared with AI assistance (Claude Code). The changes,
measurements and estimates are labelled in the PR text.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- note to self: claude::2a1ffc5e-8fc2-45e3-8d42-0a6788a7c0cc —
"Spectraweaver guide worker GRIDCUT brief" -->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Updated dense MLA coverage to use backend-specific parameter
combinations, including two additional TRTLLM-GEN cases.
* Changed grouped MLA tests to use selected pairwise combinations of
data type, head count, and query length.
* Replaced exhaustive parameter combinations in sparse MLA tests with
pairwise coverage.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c42d859](https://github.com/flashinfer-ai/flashinfer/commit/c42d8599d4f49ca4211f8ae1cb2a6808bbc5cfe4)

- **作者**: Yang Xu
- **时间**: 2026-12-12T05:47:56Z
- **提交信息**: perf(attention): ragged auto D64 / D512 on cuDNN from 9.24 (drop the 9.29 gate) (#10772)

<!-- .github/pull_request_template.md -->

## 📌 Description

Follow-up to #10755. That PR sent ragged-prefill `auto` at D64 and D512
to cuDNN on SM10x (and D512 on SM120), gated on cuDNN 9.29, because it
was measured only on 9.29 and 9.30. Most users run the cuDNN version
their PyTorch wheel pins (9.24-class), so that gate kept the change from
reaching them.

This PR drops the 9.29 gate (`_cudnn_ragged_auto_wide_head_dims`). The
ragged cuDNN path keeps its existing floor, cuDNN 9.24 for fp16 / bf16
(`_cudnn_supports_direct_seqlens`).

**Why it holds on 9.24.** Re-measured on cuDNN 9.24.0.43, recording
which plan executed:
- D64 runs on a cuDNN-FE (FROST) kernel on every SM10x part.
- D512 runs on a backend engine on SM100 / SM103 that 9.24 already has,
and on an FE kernel on SM107 and SM120.
- FE 1.34.0 (FlashInfer's minimum), 1.35.0 and develop select the same
plans with the same times, so no FE-version gate is needed either.

### Measurements

Same 54-cell ragged grid as #10755: bf16, causal, NHD, CUDA-graph replay
(median of 5 x 20), every provider through FlashInfer's wrapper; 9 cells
per head dim. cuDNN 9.24.0.43 (PyPI wheel) with cuDNN-FE develop unless
noted. FA2 is FlashInfer's default for these cells on 9.24 today
(CUTLASS's `auto` domain excludes D64; it does not serve D512).

| GPU | FE | D | cuDNN / FA2 (gm) | cuDNN / CUTLASS (gm) | cells cuDNN
beats FA2 | worst cuDNN / FA2 | plan |
|---|---|---|---|---|---|---|---|
| B200 | develop | 64 | 0.60 | 0.77 | 9/9 | 0.85 | FE kernel |
| B200 | develop | 512 | 0.52 | - | 9/9 | 0.68 | backend engine |
| B200 | 1.35.0 | 64 / 512 | 0.60 / 0.51 | 0.76 / - | 9/9, 9/9 | 0.83 /
0.67 | same |
| B200 | 1.34.0 | 64 / 512 | 0.60 / 0.52 | 0.76 / - | 9/9, 9/9 | 0.83 /
0.67 | same |
| B300 | develop | 64 | 0.50 | 0.72 | 9/9 | 0.77 | FE kernel |
| B300 | develop | 512 | 0.49 | - | 9/9 | 0.69 | backend engine |
| Rubin (SM107) | develop | 64 | 0.50 | 0.63 | 8/9 | 1.05 | FE kernel |
| Rubin (SM107) | develop | 512 | 0.19 | - | 9/9 | 0.36 | FE kernel |
| RTX PRO 6000 (SM120) | develop | 512 | 0.49 | - | 9/9 | 0.59 | FE
kernel |

Output matches FA2 within 0.016 everywhere. On 9.29 / 9.30, #10755
measured D64 at 0.50-0.60x FA2 and D512 at 0.45-0.52x; 9.24 lands in the
same range (Rubin D512 is faster on 9.24). The one losing cell is the
Rubin D64 cell #10755 already reported (64 x 512 fresh, 1.05x).

## 🔍 Related Issues

Follow-up to #10755.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run on the changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed:
`test_auto_takes_cudnn_for_wide_head_dims` and
`test_auto_wide_head_dims_match_reference` no longer skip below cuDNN
9.29.
- [x] All tests are passing (`unittest`, etc.):
`tests/attention/test_auto_backend_upgrade.py` on cuDNN 9.24.0.43, 85
passed on B200, B300 and Rubin with both FE develop and FE 1.34.0; 25
passed (60 skipped, D512 only) on RTX PRO 6000. The reference test
covers D64 / D512 x bf16 / fp16 x causal / non-causal / window / sinks x
GQA / MHA.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_auto_backend_upgrade.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 / SM107 (D64 + D512); SM120 (D512)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cudnn-frontend (FlashInfer's minimum), cuDNN >= 9.24

## Reviewer Notes

- AI assistance: written with Claude Code (Claude Opus 5.5).
Measurements were run on ComputeLab B200, B300, Rubin and RTX PRO 6000
nodes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<sub>note to self: claude::53224545-9bd3-4a87-a65e-e2d689c95c1e —
"AUTOSCORE lead brief"</sub>


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Automatic prefill backend selection now considers cuDNN for supported
wide head dimensions on SM100-, SM103-, SM107-, and SM120-series GPUs
without the previous version-based eligibility check. This can make
cuDNN available for more configurations; existing backend and numerical
behavior checks remain unchanged.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [50d81f2](https://github.com/flashinfer-ai/flashinfer/commit/50d81f2e062fc0659b9d515bca032273743439cb)

- **作者**: Yang Xu
- **时间**: 2026-12-12T05:42:19Z
- **提交信息**: perf(cudnn): split-KV for long-KV ragged prefill steps that fill under one wave (#10757)

<!-- .github/pull_request_template.md -->

## 📌 Description

Through `BatchPrefillWithRaggedKVCacheWrapper(backend="cudnn")` (and
ragged `auto`, which routes here on SM10x), long-KV prefill steps with
few query tiles ran up to ~8x slower than the same cuDNN kernel called
directly. Example: b1 q512 kv65536, 16 heads per rank, MLA d192/128.

**Root cause.** cuDNN offers its split-KV prefill plans only when the
graph declares **per-request** mask lengths. It does not offer them for
cumulative lengths (`cu_seq_lens`). Under an execute-time **shape
override** it still selects the split-KV plan but runs it unsplit: about
17 KB of workspace instead of ~17 MB, and the unsplit time. FlashInfer
declared cumulative lengths inside the broad b=4096 override envelope. A
step whose query tiles fill only part of the GPU therefore ran on a
fraction of the SMs.

**Change.** A ragged plan now builds a graph with no shape override and
with per-request lengths when all of these hold:
- KV is long: `max_kv >= max(4 * max_q, 4096)`.
- The step fits in one wave: `batch * heads * ceil(max_q / 128) <= SM
count`.
- SM10x, fp16/bf16, non-CUDA-graph-mode plan.
- The step would otherwise fall into the broad envelope. The bounded
envelope (b<=4, kv<=32768) already splits and is left alone.

Origins and lengths go in wrapper-owned buffers, one set per batch size,
kept for the wrapper's lifetime. Every later `plan()` refreshes the set
for its batch, including explicit-length plans and plans where `auto`
leaves cuDNN, so a capture taken before a replan reads the latest
compatible plan and never freed memory. The CPU-indptr mirrors
(`_stage_cudnn_indptr`) now keep outgrown storage too. Declared lengths
are power-of-two classes, so a serving stream reuses graphs.

**Kernel time with CUDA-graph replay** (cuDNN 9.29.0.40, FE 1.32.0; B200
1000 W, B300 SXM6 1100 W):

| shape (b, q, kv, heads, d) | B200 before → after (ms) | B300 before →
after (ms) |
|---|---|---|
| 1, 512, 65536, h8, 192/128 | 1.058 → 0.163 (6.5x) | 1.031 → 0.158
(6.5x) |
| 1, 1024, 131072, h8, 192/128 | 2.092 → 0.578 (3.6x) | 2.029 → 0.577
(3.5x) |
| 1, 512, 65536, h16, 192/128 | 1.076 → 0.322 (3.3x) | 1.047 → 0.304
(3.4x) |
| 1, 1024, 131072, h16, 192/128 | 2.125 → 1.267 (1.7x) | 2.068 → 1.161
(1.8x) |

Over 37 MLA / GQA / d256 prefill shapes, the ratio of FlashInfer to the
best direct cuDNN call (geomean, worst):
- B200: 1.43 (7.51) → 1.24 (1.84).
- B300: 1.47 (8.78) → 1.28 (1.82).

FlashInfer now matches a direct cuDNN call with the same packed (THD)
layout: geomean 0.97 on B200, 0.99 on B300. The remaining ~1.2x against
a direct dense (BSHD) call is inside cuDNN's ragged kernels (same plan,
slower THD path). FlashInfer cannot remove it.

Shapes the condition does not select build the same graphs as before.
Eager timings follow the same pattern.

**Backend 9.24 (the version torch 2.14 pins).** The path adds no version
gate. It sits behind main's existing ragged cuDNN gate (backend >=
9.24), so torch-pinned users reach it. Re-measured on cuDNN 9.24.0.43,
B200 + B300, same 37 shapes, CUDA-graph replay:

- **FE develop (1.36.0.dev, FROST plans):** FROST serves the d128
split-KV kernels for packed lengths. FlashInfer / best direct call,
geomean (worst): B200 1.47 (7.47) → 1.26 (1.87), B300 1.51 (8.66) → 1.30
(2.17). This PR vs main: geomean 0.86 on both GPUs; worst row 1.008
(B200) and 1.030 (B300), both on shapes this PR does not touch. `auto`
picks cuDNN on every shape before and after.

| shape (b, q, kv, heads, d) | plan | B200 main → PR (ms) | B300 main →
PR (ms) |
  |---|---|---|---|
| 1, 512, 65536, h8, 192/128 | FROST d128 single_q, SPLIT_KV=4 | 1.067 →
0.157 (6.8x) | 1.021 → 0.139 (7.3x) |
| 1, 1024, 131072, h8, 192/128 | FROST d128 single_q, SPLIT_KV=2 | 2.102
→ 0.628 (3.3x) | 2.016 → 0.468 (4.3x) |
| 1, 512, 65536, h16, 192/128 | FROST d128 single_q, SPLIT_KV=2 | 1.087
→ 0.304 (3.6x) | 1.040 → 0.263 (4.0x) |
| 1, 1024, 131072, h16, 192/128 | eng10, unsplit | 2.147 → 2.122 | 2.056
→ 2.060 |

The last row does not improve on 9.24: neither FROST nor eng10 offers a
split plan for packed lengths at that shape there (backend 9.29 does:
1.27 ms).
- **FE 1.32 (no FROST for these shapes):** eng10 serves the one-wave
shapes unsplit, the same kernel main runs. This PR vs main on those
rows: -4.5% to +0.8%. Neutral, so no FE-version gate is needed either.
- **Correctness on 9.24 + FE develop:** a tail probe with a NaN /
bit-pattern tail after packed Q/K/V and a sentinel tail after O/LSE,
eager and graph, 9 shapes × 2 tails per GPU. All clean: tails untouched,
no non-finite output, max error ≤ 6.1e-5. FROST and eng8/eng10 plans
both served.

## 🔍 Related Issues

Adjacent to #10253 (ragged `auto` on cuDNN where its bounded split
applies). This PR covers the steps outside that bounded envelope.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Ran on the changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed. New
`test_long_kv_one_wave_uses_per_request_lengths` covers the MLA b1
kv65536 and GQA b2 kv50000 cases. It checks against FA2, checks the plan
uses per-request lengths and no override, and checks that a second step
in the same length class does not rebuild. Retained-capture tests:
`test_long_kv_one_wave_replan_refreshes_capture` (fresh device indptr,
explicit O/V first, explicit lengths with device or CPU indptr),
`test_long_kv_one_wave_capture_refreshed_when_auto_leaves_cudnn`, and
`test_long_kv_one_wave_capture_survives_batch_changes`. Each captures a
one-wave plan, replans, and checks that the replay reads the latest
compatible plan from live storage. All five fail on 49046e991 (mismatch
or illegal memory access).
- [x] All tests are passing. Ran the 11 cuDNN-prefill / auto-backend
test files on B200 and B300:
- B200: 14 failed / 1387 passed after vs 13 / 1386 on base `9f83c83b6`.
The extra failure was this PR's own test with a parameter error, since
fixed. The rest of the failure set is identical to base (cutlass /
paged-9.24 environment cases).
  - B300: 9 / 1300 vs 9 / 1298, identical failure set.
- 11 cuDNN-prefill / auto-backend files at 7925d79c3 (cuDNN 9.29): B200
1395 passed, B300 1307 passed. The only failures are the same set as on
main (cutlass JIT-build and paged-9.24 environment cases).
- cuDNN 9.24.0.43 + FE develop, 4 files (override, auto-backend, wrapper
regressions, prepared graph): B200 444 passed / 49 skipped, B300 360
passed / 133 skipped. The 10 failures per GPU are all the cutlass JIT
build failing in my environment. The override test file has no failures.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/attention/test_cudnn_ragged_shape_override.py
tests/attention/test_cudnn_prepared_graph.py
tests/attention/test_cudnn_wrapper_regressions.py
tests/attention/test_auto_backend_upgrade.py
tests/attention/test_cudnn_prefill.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 (the path is SM10x-only; other archs
run the unchanged path)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cudnn-frontend>=1.29 with cuDNN>=9.24 (shape-override
support); the 9.24 split-KV gains need an FE with FROST packed-length
plans (develop)

## Reviewer Notes

- Graph count: a step on this path builds one graph per (batch, pow2 q,
pow2 kv) class rather than sharing the b=4096 envelope. The path only
fires for long-KV steps under one wave, so in serving that is mostly
b<=4 long-context chunks.
- Not verified: Hopper and SM12x. The path is gated off there because
the split behaviour was measured only on SM10x.
- AI-assisted (Claude Code). Investigation by Yang Xu + Roman Anders,
FlashInfer/cuDNN team.

<sub>note to self: claude::3b03412f-7c60-4103-8ab4-4774c09c00fc —
"FIRAGOVH task briefs"</sub>

🤖 Generated with [Claude Code](https://claude.com/claude-code)



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added automatic handling for eligible long-context ragged attention
workloads, including reuse across sequence lengths within the same size
range.
* **Bug Fixes**
* Improved reliability when replaying captured CUDA Graphs after changes
to batch sizes, sequence lengths, input formats, or selected execution
backend.
* Preserved required attention metadata when cached graph plans are
replaced or evicted.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4ef9c74](https://github.com/flashinfer-ai/flashinfer/commit/4ef9c7463856d92683ab5f31ba31523237b79e64)

- **作者**: Yang Xu
- **时间**: 2026-12-12T05:36:43Z
- **提交信息**: perf(attention): widen paged prefill auto to cuDNN on Rubin, short batches and Hopper; finer short-Q declarations (#10756)

<!-- .github/pull_request_template.md -->

## 📌 Description

This widens where `BatchPrefillWithPagedKVCacheWrapper(backend="auto")`
runs cuDNN. Every change below follows cells where cuDNN measured
fastest on both cuDNN stacks.

**Blackwell (`_blackwell_paged_auto_cudnn`)**
- **Rubin (SM107):** admitted with the same rule as B200 / B300, except
short-query batches, which stay on FA2.
  - SM107's short-row plans do not pack or split yet.
- Rubin keeps exact graph declarations; it does not use the SM100 /
SM103 buckets.
- **Work floor:** halved from 4 Mi to 2 Mi attended pairs.
- **Short-query batches** (every request ≤ 128 tokens) still need a
power-of-two group and at most 64 requests. Changes:
- The longest request must be at least 16 tokens; 32 at D256 and at D64
past 16 requests; more than 64 at D128 past 16 requests
(`_short_queries_fit_cudnn`). Below these, cuDNN's unsplit short-row
plans lose to FA2 (see the short-query sweep below).
- NHD caches are now admitted up to 32K. Above 32K they stay on FA2: NHD
has no short-row plan yet, and cuDNN loses there 1.8-5.4x.
- HND caches longer than 32K are admitted at D64 and D256 too (D128 only
before).
- Caches shorter than 4K are admitted only with a group of 8 or more at
D ≥ 128. Before, every group was admitted from 2K. Below 4K, cuDNN loses
to FA2 at group 4 and at D64 (1.01-2.17x) and wins at group ≥ 8 with D ≥
128 (0.36-0.64x).

**Hopper (`_hopper_paged_auto_cudnn`, still gated to H100 80GB HBM3 and
causal H200 by device name)**
- **Short batches:** batches of ≤ 64-token requests are admitted when
causal, with a group ≥ 4 and a longest request of at least 32 tokens.
The planner picks FA2 for these, so FA2-planned plans now try the
Blackwell rule first and then Hopper's
(`_fa2_planned_paged_auto_cudnn`).
- **Head counts:** `hq` from 8 (was 16).
- **Work floor:** 4 Mi paired rows x heads (was 16 Mi).
- **Backend floor:** the rule now also needs cuDNN 9.26 or newer
(`_cudnn_has_hopper_d256_prefill_engine`). Its long-query wins come from
a backend engine that 9.26 added; see "cuDNN 9.24" below. This also
applies to the cells main already sends to cuDNN on Hopper.

**SM100 / SM103 bucketed declarations**
- Short-Q chunks now declare Q as 16 / 32 / 64 (`max(16, pow2(max_q))`).
Before, every chunk ≤ 64 tokens declared 64.
- **Why:** cuDNN sizes the packed GQA grid from the declared Q. Measured
with explicit `backend="cudnn"` and a patched declaration, B200, 4 x
kv65552:
- gpt-oss (32 / 4, D64) at q16: 71.5 us declared exact, 242 us declared
64 (3.4x).
  - D256 group 8 at q16: 1.65x.
  - The same holds on B300 within 5%.
- **Why the floor of 16:** a declared Q below 16 selects a much slower
plan, 5-100x. For example, D128 group 4 at q8 runs 1370 us declared
exact against 179 us declared 16. The floor avoids that.
- That backend sensitivity is reported to cuDNN separately.

### Measurements

- Setup: bf16, causal, CUDA-graph replay (median of 5 x 20 replays),
every provider through FlashInfer's own wrapper with CPU metadata and
`seq_lens` (the vLLM argument set).
- Shapes: 168 per GPU.
- Models: Llama-3.2-1B, gpt-oss TP2, Llama-3.1-8B, Llama-70B TP4,
Qwen3-235B TP4, Qwen2.5-14B (G5), and two D256 configs (G8, G2).
- Families: fresh prompts, prefix hits, short chunks over 2k-64k caches,
mixed batches.
  - Variants: HND page 16, NHD page 16 and HND page 64.
- Stacks:
  - **rel**: cuDNN-FE 1.35.0 + cuDNN 9.29.0.40 (PyPI).
  - **dev**: cuDNN-FE develop + cuDNN 9.30 nightly.
- "auto / FA2" is the geomean, over all 168 cells, of `auto` time
divided by FA2 time from the same run.

| GPU | stack | cells auto runs on cuDNN, main -> this PR | auto / FA2
(gm), main -> this PR | cells on cuDNN where cuDNN beats FA2 |
|---|---|---|---|---|
| B200 | rel | 140 -> 153 | 0.42 -> 0.39 | 152/153 |
| B200 | dev | 140 -> 153 | 0.42 -> 0.38 | 152/153 |
| B300 | rel | 140 -> 153 | 0.38 -> 0.36 | 152/153 |
| B300 | dev | 140 -> 153 | 0.38 -> 0.36 | 152/153 |
| Rubin (SM107) | rel | 0 -> 119 | 1.00 -> 0.46 | 118/119 |
| Rubin (SM107) | dev | 0 -> 119 | 1.00 -> 0.45 | 118/119 |
| H100 80GB HBM3 | rel | 30 -> 49 | 0.72 -> 0.70 | 47/49 |
| H200 | rel | 30 -> 49 | 0.72 -> 0.70 | 47/49 |
| H200 | dev | 30 -> 49 | 0.72 -> 0.70 | 47/49 |

Examples (rel, us):

| GPU | shape | FA2 | cuDNN | auto (this PR) |
|---|---|---|---|---|
| B200 | gpt-oss, 4 x q16 over kv65552 | 135 | 70.5 | 71.5 (main: FA2) |
| B200 | Llama-8B, 4 x q256 over kv16640 | 918 | 223 | 252 |
| Rubin | Llama-8B, q2048 over kv34816 | 2027 | 483 | 481 (main: FA2) |
| H200 | D256 G8, 8 x q64 over kv4160 | 192 (FA3 166) | 99.9 | 99.8
(main: FA2) |

**Short-query sweep (added after review).** A dedicated grid of uniform
short batches: per GPU and stack, 288 cells on B200 / B300 (D64 / D128 /
D256, 8-64 requests, q 1-128, kv 4K-16K) and 240 on H100 / H200 (D256,
groups 4 / 8, 4-32 requests, q 1-64). It showed that the first
revision's short-query rule admitted cells that lose to FA2: on B200 /
B300 every batch with q < 16, D256 at q16, D64 past 16 requests at q16
and D128 past 16 requests up to q64 (up to 4.3x on B200); on Hopper q <
32 (up to 2.2x on H200). With the tightened rules, re-swept on both
stacks:

| GPU | cells auto runs on cuDNN | cells above 1.05x FA2 | worst auto /
FA2 |
|---|---|---|---|
| B200 (rel / dev) | 138 / 138 | 0 / 0 | 0.84 / 0.83 |
| B300 (rel / dev) | 138 / 138 | 0 / 0 | 0.85 / 0.86 |
| H100 (rel / dev) | 96 / 96 | 0 / 1 | 1.04 / 1.14 |
| H200 (rel / dev) | 96 / 96 | 0 / 0 | 1.00 / 1.02 |

The one H100 cell above 1.05 is D256 group 4, 4 x q32 over kv4096 (50.7
us vs FA2 44.4 us). On B200 at q128 with D128 groups 4 / 8, auto's cuDNN
plan runs 1.7-2x slower than an explicit `backend="cudnn"` plan of the
same batch. It still beats FA2 by ~1.8x, and main has the same gap. It
is left as a follow-up.

**Tail cells: re-routed cells that are now slower than main by more than
10%.** The majority rule decided these; they are left as follow-ups.
- **D256 group 2, 4 x q16 over kv65552:** now on cuDNN, 1.10-1.12x
slower than main's FA2 (B200 rel, B300 dev).
- **B300 Llama-8B (G4), 32 x q32 over kv2080:** main's bucketed cuDNN
plan ran it at 0.66x FA2. The exact declaration is 1.01x FA2, so this PR
leaves it on FA2.
- **H100 / H200 D256 group 2, q128 over kv65664, batch 1:** cuDNN 1643
us against FA3 2200 us (H200 rel), so it beats main's FA3. FA2 runs it
in 247 us, and the auto planner never picks FA2 there; that is a
separate FA2-vs-FA3 issue.

### cuDNN 9.24 (the backend PyTorch pins)

Most users run the cuDNN version their PyTorch wheel pins (9.24-class),
so the rules were re-measured on cuDNN 9.24.0.43 with the same 168
cells, FlashInfer at this PR's head and cuDNN-FE develop (1.36.0). B200
was also run with released FE 1.35.0 and 1.34.0 (FlashInfer's minimum);
its results match develop within 1%. Each run records which plan
executed. Every engine library loaded came from 9.24.

| GPU | cells auto runs on cuDNN | cells beating FA2 (FA3 on Hopper) |
gm speedup over FA2/FA3 | plans |
|---|---|---|---|---|
| B200 | 148 | 148 | 2.89x | 109 FE kernels, 39 backend engines |
| B300 | 148 | 148 | 3.14x | 117 FE kernels, 31 backend engines |
| Rubin (SM107) | 119 | 117 | (matches 9.29 / 9.30) | all FE kernels |
| H100, before the 9.26 gate | 46 | 20 | 0.84x | 36 FE kernel, 10
backend |
| H200, before the 9.26 gate | 46 | 26 | 0.96x | 36 FE kernel, 10
backend |

- On Blackwell and Rubin the rule holds on 9.24 as it does on 9.29 /
9.30. Output matches FA2 within 0.016 everywhere. (B200 / B300 count 148
cells here against 153 in the table above: that earlier table predates
the last short-query tightening.)
- **Hopper does not hold on 9.24.** H100, D256 cells this rule admits,
cuDNN vs the better of FA2 / FA3:

| cuDNN | wins | gm | plan for long square prefill |
|---|---|---|---|
| 9.24.0.43 | 20/46 | 0.84x | group 2: backend `eng8`, 0.07-0.47x; group
8: FE kernel, 0.83-0.95x |
| 9.26.0.51 / 9.27.0.42 | 44/46 | 1.26x | backend `eng9` |
| 9.28.1.4 / 9.30 | 44/46 | 1.23x | backend `eng9` |

Short query over long caches (for example 8 x q64 over kv4160) runs on
the FE kernel and wins on 9.24 too (1.2-1.5x), but the long-query cells
need `eng9`, so the Hopper rule now requires cuDNN 9.26. 9.25 was not
measured: that run failed in cuBLAS warmup on its node.
- The PR's GPU tests pass on 9.24 + FE develop on B200 / H100 / H200,
and on B300 at this head (cd74ffab6: 275 passed). In those runs, the
three `test_no_cuda_initialization` cases failed only because my harness
ran the CPU tests in the same process as the GPU tests; they pass in
their own CPU process. On Rubin, two explicit-`backend="cudnn"` cases of
`test_prefill_scales_capture_replay` (ragged, tensor scales, bf16 /
fp16) fail because cuDNN 9.24 cannot compile its SM107 ragged engines
(NVRTC failure). They do not involve `auto`, which runs FE kernels on
Rubin.

**Not measured:** fp16, non-causal outside the existing Hopper rule, H20
(still queued), and the H100 dev stack. On the H100 dev stack, main's
baseline came from a node that later failed.

## 🔍 Related Issues

- **Overlaps open PRs:**
- #10247 (SM10x wrapper auto: trtllm-gen first). That PR decides cuDNN
vs trtllm-gen; this one widens cuDNN vs FA2 on main. They will conflict
in `_blackwell_paged_auto_cudnn`; whichever lands second rebases.
- #7559 (SM107 short prefixes, stale since 10-29). This PR admits Rubin
outside short-query batches only.
- #10428 (class graphs, draft). This PR changes the short-Q declaration
that #10428 keeps at 64.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Ran on the changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed:
- Updated: CPU admission tests for both rules; GPU boundary and replay
cases (`test_cudnn_paged_auto_boundaries.py`,
`test_cudnn_paged_hopper_auto.py`).
- Added: `test_paged_auto_short_query_classes`,
`test_short_queries_need_sixteen_tokens`,
`test_wide_short_batches_need_longer_queries`; boundary cases for the
short-query floors; `test_cudnn_paged_auto_numerics.py` (run() output +
base-2 LSE vs an FP64 oracle, bf16/fp16, every newly routed class,
B200/B300/Rubin/H100/H200); the boundary/replay test now also runs on
SM107.
- [x] All tests are passing:
- B200 / B300, rel and dev: GPU 340 / 306 passed, the rest skipped; CPU
709 passed.
- H100 80GB HBM3, rel and dev: `test_cudnn_paged_hopper_auto.py` +
`test_cudnn_paged_auto_boundaries.py` 494 passed, 48 skipped.
- Numerics test, rel and dev: B200 / B300 / Rubin 18/18, H100 8/8, H200
6/6. Rubin boundary/replay: 46/46.
- After the short-query tightening (10cdba7be), rel and dev: CPU 866
passed. B200 GPU 364 passed, 10 skipped. B300 GPU 330 passed, 44 skipped
(boundaries + numerics + wrapper regressions). H100 GPU 701 passed, 113
skipped. H200 GPU 215 passed, 599 skipped (numerics + Hopper auto +
wrapper regressions).
- [ ] This PR requires **full-scope** CI, not targeted tests.

Suggested CI test targets:
`tests/attention/test_cudnn_paged_auto_numerics.py
tests/attention/test_cudnn_paged_auto_boundaries.py
tests/attention/test_cudnn_paged_hopper_auto.py
tests/attention/test_cudnn_wrapper_regressions.py
tests/cpu/attention/test_paged_blackwell_auto.py
tests/cpu/attention/test_paged_hopper_auto.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 / SM107 (Blackwell boundaries,
numerics), H100 80GB HBM3 / H200 (Hopper tests, numerics); CPU tests
need no GPU
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cudnn-frontend with the paged-auto runtime
(`_cudnn_supports_paged_auto`)

## Reviewer Notes

- The thresholds come from a measured sweep. The CPU tests pin each
guard's two sides, not the measured ranking.
- AI assistance: written with Claude Code (Claude Opus 5.5). The
measurements were run on ComputeLab B200, B300, Rubin, H100 and H200
nodes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<sub>note to self: claude::53224545-9bd3-4a87-a65e-e2d689c95c1e —
"AUTOSCORE lead brief"</sub>


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Automatic paged-attention backend selection now supports more Hopper
and Blackwell configurations, including Rubin, and considers additional
query lengths, cache layouts, and head counts when selecting cuDNN.
* Short-query cuDNN plans now use query-length-based bounds instead of a
fixed bound.
* **Tests**
* Expanded coverage of backend selection across GPU generations, query
lengths, cache sizes, head dimensions, and layouts.
* Added numerical comparisons with reference attention results for
supported cuDNN routes.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [df0c7a0](https://github.com/flashinfer-ai/flashinfer/commit/df0c7a07f05fbfed48d033e1afaf123ba8b4406c)

- **作者**: Adrian
- **时间**: 2026-12-12T03:58:44Z
- **提交信息**: test(comm): fix standalone shared helper imports (#10774)

<!-- .github/pull_request_template.md -->

## 📌 Description

Running a communication test directly puts its script directory on
Python’s import path. With `PYTHONPATH` unset, the all-gather matmul,
DCP all-to-all, and NVSHMEM all-reduce scripts can fail to import
`tests.comm` helpers before the test starts.

Use the guard already used by neighboring communication tests to add the
checkout root before the first `tests.comm` import when the script runs
outside its package.

## 🔍 Related Issues

The existing standalone import regression failed in the [targeted check
for
#10723](https://github.com/flashinfer-ai/flashinfer/actions/runs/48914495455/job/150438226396).

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed. The existing
standalone-import regression covers all three scripts.
- All seven tests in
`tests/infra/test_sharding/test_distributed_helpers.py` passed with
`python -m pytest -q --confcutdir=tests/infra/test_sharding
tests/infra/test_sharding/test_distributed_helpers.py`.
- Changed-file pre-commit hooks passed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: The existing CPU scope exercises the import failure.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/infra/test_sharding/test_distributed_helpers.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: none for the helper tests
- CUDA Toolkit: <!-- e.g. 12.9+; cu13 only; any -->
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
<!-- e.g. nvidia-cudnn-frontend>=1.32.0, cupti-python, mpi4py; none -->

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

Implementation and verification used AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Communication test modules can now be run directly from the checkout
without requiring package-based execution.
  * Existing package-based test execution remains unchanged.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [88a081c](https://github.com/flashinfer-ai/flashinfer/commit/88a081c2f6e89829513563efb1c898223abf1f31)

- **作者**: feih-nv
- **时间**: 2026-12-12T02:09:04Z
- **提交信息**: fix(moe): allow 1-D FC1 activation scale in pre-quantized NVFP4 CUTLASS MoE (#10749)

<!-- .github/pull_request_template.md -->

## 📌 Description

- Remove the host-side `use_per_expert_act_scale` assertion from
`expandPrequantizedFp4RowsKernelLauncher`
(`csrc/fused_moe/cutlass_backend/cutlass_fused_moe_kernels.cuh`)
introduced in #10373.
- `flashinfer_cutlass_fused_moe_binding.cu` sets
`use_per_expert_act_scale = (fc1_act_global.ndim() == 1)` solely from
tensor rank. Downstream callers such as vLLM
(`prepare_nvfp4_moe_layer_for_fi_or_cutlass` / `FlashInferExperts`)
expand the shared layer activation scale to a 1-D
`[num_experts_on_rank]` tensor and reuse the same `quant_scales` list
across both BF16-input and pre-quantized NVFP4-input paths.
- Pre-quantized NVFP4 row expansion only gathers FP4 rows and `input_sf`
without reading `fc1.act_global_scale` (GEMM1 dequantization reads
`quant_scales[2]`), and verifying element equality on the device would
synchronize the host. Dropping the check restores backward compatibility
with pre-#10373 release builds.
- Update `test_moe_nvfp4_prequantized_per_expert_fc1_act_scale`
(`tests/moe/test_trtllm_cutlass_fused_moe.py`) to verify bitwise parity
between 0-D scalar and broadcast `[num_experts]` `quant_scales[0]` for
`num_experts` in `{1, 4}` across swizzled and linear `input_sf`.

## 🔍 Related Issues

Follow-up to #10373. Fix https://nvbugspro.nvidia.com/bug/7234714.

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

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason:

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_trtllm_cutlass_fused_moe.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM12x
- CUDA Toolkit: 12.8+
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## 🔬 Experimental Track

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

```experimental-tests
```

## Reviewer Notes

Verified locally on SM100:
- `pytest tests/moe/test_trtllm_cutlass_fused_moe.py -k
"test_moe_nvfp4_prequantized or test_moe_nvfp4_unswizzled_input_sf"` —
18 passed.
- vLLM `pytest tests/kernels/moe/test_flashinfer_moe.py -k
test_flashinfer_fp4_moe_no_graph` — failed on `main`
(`cutlass_fused_moe_kernels.cuh:1971`), 144 passed with this fix.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Prequantized NVFP4 inputs now support per-expert FC1 activation scales
with multiple experts.
  * Support includes swizzled and linear input scale-factor layouts.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [5aacd85](https://github.com/flashinfer-ai/flashinfer/commit/5aacd85d3895090d19aa7aee4a0f6022f4c40057)

- **作者**: Yang Xu
- **时间**: 2026-12-12T01:37:22Z
- **提交信息**: feat(cudnn): keep cuDNN-FE's compiled-kernel cache under FlashInfer's cache directory (#10425)

## Summary

cuDNN-FE keeps a persistent cache of compiled FROST kernels. A later
process reloads them in milliseconds instead of compiling each one
again, which takes about 2.4 s. Its default location is
`~/.cache/cudnn_frontend/compiled_plans`, which a serving container
usually loses on restart.

With this PR, before its first cuDNN handle FlashInfer points that cache
at `FLASHINFER_CACHE_DIR/cudnn_frontend/compiled_plans`, next to its own
JIT cache.

- **Precedence.** This happens only when `CUDNN_FRONTEND_COMPILED_CACHE`
is unset. A set value is never overridden; FE's `set_cache_dir()` would
otherwise take precedence over the variable, so FlashInfer checks the
variable itself.
- **Persistence.** A deployment that persists
`FLASHINFER_WORKSPACE_BASE` or `FLASHINFER_CACHE_DIR` now also keeps the
compiled cuDNN kernels.
- **Implementation.**
- `flashinfer.utils.configure_cudnn_compiled_cache()` runs once per
process.
- It is called where FlashInfer creates cuDNN handles: attention, linear
attention, GEMM and grouped GEMM.
  - It does nothing on a cuDNN-FE without `cudnn.frost.compiled_cache`.
- **Unchanged.** `CUDNN_FRONTEND_DISABLE_COMPILED_CACHE=1` and
`CUDNN_FRONTEND_COMPILED_CACHE_MAX_BYTES` behave as before.
- **Documentation.** One row in
`docs/development/environment_variables.md`.

## Measurement: restart to warm

**Setup.** One B200 at 1000 W, cuDNN-FE 1.33.0, cuDNN 9.28.1.4, explicit
`backend="cudnn"` paged prefill. Four shapes, BF16 d128 with 8 KV heads:
- batch 4, 64 queries, 16K cache, 32 query heads;
- batch 4, 96 queries, 16K cache, 32 query heads;
- batch 2, 128 queries, 32K cache, 64 query heads;
- batch 8, 64 queries, 12K cache, 16 query heads.

Each process gets a fresh, empty `XDG_CACHE_HOME` (a container restart),
while `FLASHINFER_WORKSPACE_BASE` persists.
`CUDNN_FRONTEND_COMPILED_CACHE` is unset.

**First `plan()` + `run()` of each shape after a restart:**

| | before (main `6f4b50454`) | after (this PR) |
|---|---|---|
| shape 1 (also pays process-level cuDNN / DSL start-up) | 6721 ms |
3479 ms |
| shapes 2-4 | 2462, 2422, 2405 ms | 22, 16, 16 ms |
| total | 14.0 s | 3.5 s |
| compiled-cache hits / misses | 0 / 4 | 4 / 0 |

The cold first process is the same with or without this PR: every kernel
compiles once.

## Tests

`tests/cpu/jit/test_cudnn_compiled_cache_location.py` checks two things:
- unset: the cache is pointed under `FLASHINFER_CACHE_DIR`, once per
process;
- set: the user's location is left alone, and `set_cache_dir` is never
called.

## Ledger

| | |
|---|---|
| Value | A serving restart no longer recompiles every cuDNN FROST
kernel it had already compiled. That was about 2.4 s per kernel, inside
the first requests that reach a new shape. |
| Complexity | One once-per-process helper (about 20 lines), four call
sites and one doc row. |
| Risk | It writes into FlashInfer's cache directory, up to cuDNN-FE's 4
GiB cap. Set `CUDNN_FRONTEND_COMPILED_CACHE` to keep the old location,
or `CUDNN_FRONTEND_DISABLE_COMPILED_CACHE=1` to turn persistence off. |

<sub>Opened by an AI agent (Claude) on behalf of @YangXu1990uiuc ·
claude::5dc4a02a-5eca-4de5-b4c9-70f443adcf88 — "F6S task from
spectraweaver guide" (F10Ib)</sub>

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* cuDNN compiled-plan caching can use a default location under the
FlashInfer cache directory when no custom location is configured.
Existing cuDNN cache settings are respected, and the cache can be
disabled or size-limited.
* **Documentation**
* Added guidance on the default cache location, custom settings, and
controls for disabling or limiting the cache.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2d40cce](https://github.com/flashinfer-ai/flashinfer/commit/2d40ccef01ae327f39f2bebfc1e9ac4c1c057507)

- **作者**: Yang Xu
- **时间**: 2026-12-12T01:36:48Z
- **提交信息**: feat(prims_ts): precompile sparse MLA decode kernels in GPU-less workers (#10730)

<!-- .github/pull_request_template.md -->

## 📌 Description

Cold start of a serving engine that captures CUDA graphs over many batch
sizes spends minutes compiling prims_ts sparse MLA decode kernels. Batch
is symbolic in these kernels, so the distinct kernels are few: the
compile key changes only with the schedule (split-KV, V-split, family),
which `plan()` picks from rows and the SM count. On a B200 (148 SMs,
top-k 2048, D576 E4M3), 15 typical capture sizes map to 4–8 kernels per
head count. But each kernel takes ~30–80 s to compile, one after
another. When several local ranks plan in the same order, they serialize
on the per-kernel lock.

This PR adds
`flashinfer.attention.prims_ts.precompile_prims_ts_sparse_mla_decode(device,
num_qo_heads, batch_sizes, **plan_kwargs)`:

- It calls `plan(compile=False)` for each batch size (available since
#9395) and dedups the compile specs by kernel name. It then compiles the
missing kernels in parallel, in GPU-less worker processes.
- The workers are the #10158 BF16 CuTe-DSL pool, generalized with a
"builder" payload (`module:function` returning the compile function), so
there is no second pool. The pool keeps its existing guarantees:
`CUDA_VISIBLE_DEVICES=""`, the arch set from the device, per-kernel
timeouts, and in-process fallback when a worker fails.
- Processes sharing one cache directory serialize on an MLA-specific
precompile lock (`prims_ts_mla_decode.precompile.lock`), so a sparse-MLA
fill never stalls a BF16 autotune miss. They still share the cache's
single compile-worker slot. One rank compiles everything; the others
then find the kernels on disk and return 0. A call that has nothing to
parallelize (fully warm cache, one missing kernel, or a worker cap of 1)
returns 0 without taking the lock.
- The return value counts only kernels the workers actually published. A
failed or timed-out worker, or an export that did not persist, is not
counted.
- A later `plan()` loads each kernel from disk instead of compiling it.
- The helper is a no-op when JIT or the CuTe-DSL disk cache is disabled.
- Worker count defaults to the number of missing kernels. It is capped
by usable CPUs and by host memory at 2 GiB per worker; a single MLA
compile peaks at ~1.3 GB RSS (measured with `/usr/bin/time -v`).
`cap_cute_dsl_compile_workers` gained a `worker_gib` argument for this;
the BF16 path keeps 1 GiB.

Specialization names (compile keys) do not change. The disk entries are
also keyed by a digest of every PrimsTS source file, though, and this PR
edits PrimsTS files. So, as with any PrimsTS change, upgrading
invalidates existing PrimsTS disk artifacts (context, decode, dense and
sparse MLA). With `FLASHINFER_DISABLE_JIT=1`, refill the cache with JIT
enabled before startup; the MLA README now says so.

Usage (engine side, once per process before graph capture):

```python
from flashinfer.attention.prims_ts import precompile_prims_ts_sparse_mla_decode
precompile_prims_ts_sparse_mla_decode(device, num_heads, capture_batch_sizes, **same_plan_kwargs)
```

### Measurements

All on a ComputeLab B200 (1000 W, 148 SMs), torch 2.13 + cu130,
cutlass-dsl 4.8.0. Each leg starts from a fresh
`FLASHINFER_WORKSPACE_BASE` (cold cache). The timed region covers
planning and compiling for 15 batch sizes (top-k 2048, D576 E4M3), end
to end:

| Case | Sequential `plan()` | With precompile helper |
|---|---|---|
| 1 process, 128 heads (5 kernels) | 91.5 s | 40.7 s (5 kernels in
workers, 0 in process) |
| 1 process, 16 heads (4 kernels) | 129.7 s | 67.9 s |
| 4 processes on one cache, 128 heads (wall) | 99.0 s | 51.4 s (one
process compiled 5, three compiled 0) |

With the helper, wall time is roughly the slowest single kernel compile.

## 🔍 Related Issues

- #10158 (GPU-less BF16 CuTe-DSL compile workers, reused here)
- #9395 (`plan(compile=False)`, per-kernel locks)
- #8015 (similar precompile idea for routed FP4 MoE)

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Ran on the changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/attention/test_prims_ts_sparse_mla_precompile.py
tests/gemm/test_mm_bf16_cute_dsl_cache.py`

The new file `tests/attention/test_prims_ts_sparse_mla_precompile.py`
has 3 tests, all passing on the B200:

- `test_precompile_then_plan_loads_from_disk`: precompile, then plan.
Zero in-process builds, and the output matches an FP64 reference.
- `test_concurrent_ranks_compile_each_kernel_once`: 3 processes on one
cache. Exactly one compiles each kernel.
- `test_disabled_cache_is_a_no_op`.

`tests/gemm/test_mm_bf16_cute_dsl_cache.py` gives 17 passed and 3
failed, with the **same 3 failures on unmodified main** on the same
node:

- `test_single_worker_falls_back_to_sequential`
- `test_busy_worker_slot_compiles_in_process`
- `test_autotune_compiles_in_process_when_workers_fail`

In all three, in-process tuning built 4 kernels, which fails the `> 4`
assert. So they are unrelated to this change.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 (the tests skip elsewhere)
- CUDA Toolkit: any supported by prims_ts sparse MLA (validated with
cu130)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none beyond the CuTe-DSL requirements

## Reviewer Notes

- `gemm_bf16_cute_dsl_precompile.py` has two changes. The worker now
accepts a `builder` payload. The "workers for this call only" block
moves into `precompile_cute_dsl_payloads()` so both callers share it.
BF16 behavior is unchanged.
- Payloads are scanned once without the lock, to decide whether there is
parallel work. They are scanned again after acquiring it, so a process
that waited reuses what another published.
- AI-assisted: written with Claude Code; I reviewed the diff and ran the
validation above.

<!-- note to self: claude::22320e4b-1e98-47c9-b582-d9984f5a1e3c —
"COLDSTART worker brief and BREAKDOWN" · cwd
/home/scratch.yanxu_libs/flashinfer · workspace
/home/scratch.yanxu_gpu/fi_issues_lead/tasks/COLDSTART -->

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a public option to precompile sparse MLA decode kernels in
parallel, allowing later planning to reuse the compiled kernels.
* **Documentation**
* Added startup guidance for sparse MLA precompilation, including
batch-size and multi-rank considerations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4168af9](https://github.com/flashinfer-ai/flashinfer/commit/4168af918fbf5056976e49010870ee758f541f3a)

- **作者**: Yang Xu
- **时间**: 2026-12-12T01:36:43Z
- **提交信息**: ci: accept a gpu_mode matrix field for H100 rows in pr-test.yml (#10728)

<!-- .github/pull_request_template.md -->

## 📌 Description

Owner/reviewer: @righthandabacus. First half of #10704 (split the
bare-run H100 job into `--gpu-mode single` and `--gpu-mode multi` jobs).

**Why a separate PR.** `pr-test-dispatch.yml` calls `pr-test.yml@main`,
so a PR's own `pr-test.yml` edits never run before merge. When #10704
changed both files, its `run-ci` run (48626078506) fed the new two-row
H100 matrix into main's `pr-test.yml` [M]:
- Neither job received `--gpu-mode`, so both ran the full `all` suite.
- Both logged `CI_COMPILE_CACHE_S3_LANE: H100/all`.
- Both would have uploaded the same `junit-h100-<run>-<attempt>`
artifact name.

Landing this half first lets a `run-ci` on #10704 exercise the real
split.

**Change.** `pr-test.yml` reads an optional `gpu_mode` on H100 matrix
rows:
- **Runner.** If `gpu_mode` is set, it is passed as `--gpu-mode <mode>`
to the native runner.
- **Compile-cache lane.** H100 uses `H100/<gpu_mode>`, or `H100/single`
when `gpu_mode` is unset. Targeted H100 runs read the single-GPU seed.
- **JUnit artifact.** The H100 artifact is named `junit-h100-<gpu_mode
or all>-<run>-<attempt>`.

**Backward compatible with today's dispatch.** Today's H100 row has no
`gpu_mode`:
- The runner keeps its default `--gpu-mode all`.
- The artifact name `junit-h100-all-...` still matches the dispatch's
`junit-h100-*` download pattern.

**One behaviour change.** The H100 compile-cache lane moves from
`H100/all` to `H100/single`. PR-time H100 reads stay cold until the next
scheduled `main` run writes the new seed [E].

`ci/COMPILE_CACHE.md` lists the new lanes.

## 🔍 Related Issues

- Prerequisite for #10704. Follows #10245.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Hooks on the 2 changed files: passed.)

## 🧪 Tests

- [x] Tests have been added or updated as needed. (Workflow-only change;
existing workflow tests cover the touched job.)
- [x] All tests are passing (`unittest`, etc.).

Local checks [M]: `pytest tests/cpu/infra/test_pr_test_workflows.py`
passes.

Not testable before merge: `pr-test.yml` always runs from `main`. After
merge, a `run-ci` on #10704 exercises both new rows. The next scheduled
`main` run exercises the unchanged single-row path.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: H100 (bare-run lane)
- CUDA Toolkit: cu129 (lane default)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## Reviewer Notes

- AI-assisted: drafted with Claude Code and reviewed by the author.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- note to self: claude::5f6ee749-411e-4695-88f8-0290288eaa96 — "CIFIX
task brief and spectraweaver guide worker" · cwd
/home/scratch.yanxu_libs/flashinfer · workspace
/home/scratch.yanxu_gpu/fi_issues_lead/tasks/CIFIX -->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
* H100 test runs now account for GPU mode and label their test reports
accordingly, making results easier to distinguish.
* **Documentation**
  * Clarified how targeted H100 runs use the shared compile-cache seed.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c92ed71](https://github.com/flashinfer-ai/flashinfer/commit/c92ed715d43df91d2b9c9904fc38f5ed24044e81)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-12T00:05:33Z
- **提交信息**: feat(moe_ep): admit routed N64 Rubin GenPhase Decode (#10759)

## 📌 Description

Allow the Rubin GenPhase Decode kernel to use N64 for routed experts on
uniform 4×1 clusters. Shared-expert Decode still uses N128 or N256, and
the multirank N64 phase-interleave guard stays in place.

The new graph test exercises changing routes, including an empty rank.
The N64 Decode configuration passed EP2 and EP4 replay for all five
routed formats.

## 🔍 Related Issues

Follow-up to #10326.

## 🚀 Pull Request Checklist

- [x] Ran pre-commit on the changed files.
- [x] Added admission and multirank graph coverage.

Suggested CI targets: `tests/moe_ep/test_sm107_runtime_options.py
tests/moe_ep/test_sm107_routing_graph_multirank.py`

## 🧾 Test Coverage Requirements

- GPU architecture: SM107 with four GPUs for the multirank test
- CUDA Toolkit: CUDA 13
- Environment variables: none
- Optional packages: CuTe DSL


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Expanded GenPhase N64 decode support for MXFP4 and MXFP8 E5M2 on
multirank `(4, 1)` clusters.
* Multirank N64 continues to support grouped scheduling. Decode is
limited to `(4, 1)` clusters; phase-interleave and shared-expert fusion
are not supported.
* **Documentation**
* Clarified that automatic tuning considers Decode for N128/N256, while
N64 Decode must be selected explicitly.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Akaash Parthasarathy <akaashp@nvidia.com>

### [cdc876d](https://github.com/flashinfer-ai/flashinfer/commit/cdc876d09565f0bf16ae81427af2c4715d85b186)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-12T00:05:12Z
- **提交信息**: perf(moe_ep): overlap Rubin route exchange and activation pulls (#10438)

<!-- .github/pull_request_template.md -->

## 📌 Description

Publish expert counts and route records with ready tags. Dispatch polls
each record and any early routing score before pulling its activation.
This removes the all-records-ready wait for Rubin inference with
single-stage fused dispatch within one NVLink domain.

Rubin EP4 measurements at `da78afa895` use
`bench_moe_ep_sm107_block_scaled_mega.py` with fixed tactics,
prequantized
inputs, Gaussian top-6 routing, clamp 10, early routing weights and BF16
combine. Each value averages two runs of
the slowest-rank CUDA graph median in µs. Both formats flush L2
before each sample.

| Format | Hidden / intermediate / experts | Live rows / capacity |
Before | After |
| --- | --- | --- | ---: | ---: |
| MXFP4 W4A4 | 5120 / 2304 / 100 | 128 / 1200 | 86.50 | 79.59 |
| MXFP4 W4A4 | 5120 / 2304 / 100 | 844 / 1200 | 127.44 | 119.98 |
| NVFP4 | 7168 / 3072 / 48 | 128 / 1024 | 89.72 | 84.96 |
| NVFP4 | 7168 / 3072 / 48 | 1024 / 1024 | 182.54 | 173.93 |

Changing routes and masking a whole rank gave bitwise-matched outputs.

## 🔍 Related Issues

<!-- Link any related issues here -->

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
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
reviewers may adjust): `tests/moe_ep/test_provider_package.py
tests/moe_ep/test_sm107_routing_graph_multirank.py
tests/moe_ep/test_sm107_shared_expert.py
tests/moe_ep/test_sm107_native_communication.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: Rubin, EP4
- CUDA Toolkit: CUDA 13
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
  CuTe DSL and NVSHMEM Python bindings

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

AI-assisted integration and testing.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Eligible single-NVLink inference configurations can use an alternate
route-exchange path, including when top-k scores are enabled.
* Activation data is retrieved after its corresponding route record is
ready. Configurations that do not support this path continue to use the
existing exchange behavior.
* **Documentation**
* Updated Rubin inference guidance with route-exchange details and
package-refresh verification steps.
* **Bug Fixes**
* Tuning records from an earlier backend revision are no longer reused,
helping ensure tuning results match the active backend.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4887
- **最后更新**: 2026-12-13T07:51:03Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35097
- **最后更新**: 2026-12-13T07:34:02Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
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


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13498
- **最后更新**: 2026-12-13T08:02:47Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39782
- **最后更新**: 2026-12-13T09:21:35Z

## 提交统计

- **昨日提交总数**: 67
- **提交者数量**: 45
- **主要提交者**: aditya27, Qiaolin Yu, yzk1989

## AI分析总结

# SGLang 昨日提交分析（共 67 个提交）

## 一、主要更新类型
- **性能优化（约23条）**：占比最高，覆盖 vision attention、投机解码、MoE、LoRA、CUDA graph、启动加载、多模态调度器批量消息聚合等。
- **Bug 修复（约27条）**：集中在扩散模型、KV cache、量化、VLM、disaggregation、sgl-router KV 块哈希学习及测试稳定性。
- **功能新增（约10条）**：新模型支持、Rust 服务器请求体处理钩子、K3.1 DFlash 内核插件入口。
- **重构/测试/文档/CI（约10条）**：benchmark 入口重命名并移除 `offline_throughput`、diffusion 视频轮询日志汇总等基础设施维护。

## 二、关键变更与项目方向
- **多模态与扩散模型持续深化**：帧缓存清理、FA3 视觉注意力、并行 safetensors 加载、设备放置回退，以及 Qwen-VL 系列的批处理 SDPA、dtype 优化、CUDA graph 输出拷贝修复，直接呼应 README 中"LLM 与多模态快速推理"的核心目标。调度器改为先以单一标志协商多模态物化失败状态、再收集消息，减少重复探测开销。
- **新模型与量化支持扩展**：新增 Nemotron Decision/Shortcut、MiniMax-M3.1 NVFP4 MoE、Kimi-K2.5/K3、Qwen4 thinking 参数等，保持对前沿模型的快速跟进。
- **硬件后端多元化**：AMD（gfx942/gfx950、FlyDSL GDN）、NPU（Ascend Mooncake）、Hopper（FA3、TileLang、CUDA graph 优先级）均有布局，体现跨平台战略。
- **服务端架构演进**：Rust 服务器允许包在自身解析阶段检查或修改 `/generate` 请求体，比中间件更贴近协议层、开销更低，配套测试修复确保 Rust 模式不干扰 Python 基线，标志其从可用向可扩展生态过渡。
- **disaggregation 与投机解码**：Mori/NIXL 后端修复、DFlash 草稿图尾钩子、megakernel 暴露 KV 布局、K3.1 corrector 轮次内核绑定，指向长上下文与分布式推理的演进方向。

## 三、影响与潜在意义
- 大量**竞态、生命周期、对齐类修复**（group scale 竞态、pinned buffer 围栏、cu_seqlens 对齐、CUDA graph 覆盖）显著提升生产稳定性，降低长跑任务偶发崩溃风险。
- **性能优化**直接降低 TTFT 与吞吐成本：并行调度进程启动、checkpoint 预读页缓存、token 空间像素 dtype 精简加速冷启动与预处理；多模态调度批量协商改善高并发控制流开销。
- **sgl-router 从事件流学习 KV 块哈希模式**，使分布式路由状态同步更健壮自适应。
- **CI/基准线修复**（FlashInfer 缓存、NIXL 版本、nightly 区分、日志汇总）保障回归测试可信度；benchmark 入口收敛则减轻维护负担，支撑高频率合并。

## 四、值得关注的技术点
- **AI 辅助开发常态化**：大量提交 co-authored by Claude/Cursor，反映 AI Agent 深度参与内核与分布式代码编写。
- **细粒度显存与流管理**：KDA 连续存储、page cache 预读、LRU 逐出到 pinned host ring（可选 `SGLANG_VLM_HOST_CACHE_SIZE_MB`），体现显存层级精细控制。
- **服务端自解析阶段的请求体拦截**：性能更优，但需谨慎处理解析顺序与安全性。
- **投机解码与 megakernel 融合**：DFlash 草稿图、DSV41 Indexer key tile 复用，指向超低延迟解码架构。

## 五、对项目发展的影响
结合 README 的"快速推理"定位，SGLang 正沿三条主线推进：其一，以多模态/扩散模型为增长点，补齐图像视频链路的性能与稳定性；其二，通过多硬件后端与量化（NVFP4、W8A8、MXFP4）扩大部署覆盖面，并推动 Rust 服务端生态化；其三，以 disaggregation、投机解码、megakernel 构建下一代高吞吐低延迟基础设施，同时收敛 benchmark 与 CI 规范。整体上，项目正从"功能追赶"转向"生产级稳定性与极限性能"并重的成熟阶段。

## 详细提交记录

### [f157ba0](https://github.com/sgl-project/sglang/commit/f157ba0e4b71e0dee7111c76929485cccfb77adb)

- **作者**: Wenbo Jiang
- **时间**: 2026-12-12T23:09:56Z
- **提交信息**: [Refactor] pd: Parse Mori legacy control messages into typed structs (#56131)

### [9ef85ae](https://github.com/sgl-project/sglang/commit/9ef85ae5dc95a274783fc9390228b02bc14c3a20)

- **作者**: Mick
- **时间**: 2026-12-12T23:08:22Z
- **提交信息**: [Fix] diffusion: Drop causal VAE frame caches when an encode or decode fails (#57225)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6bc65fe](https://github.com/sgl-project/sglang/commit/6bc65fea5ab36bb752c55e4aabffd8094b9d6e80)

- **作者**: Mick
- **时间**: 2026-12-12T21:59:58Z
- **提交信息**: [Perf] vision: Batch equal short segments in per-segment SDPA (#55671)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: 王金旭 <105263726+wjinxu@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [d1598df](https://github.com/sgl-project/sglang/commit/d1598dfe2419b904df2a40b9937e41c975db1d8d)

- **作者**: Chen
- **时间**: 2026-12-12T20:53:30Z
- **提交信息**: [Fix] sgl-router: honor Mistral thinking on /v1/messages (#56973)

Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [9a309d1](https://github.com/sgl-project/sglang/commit/9a309d1e4d07e804dbed762ff2582f2ccf2c9a0c)

- **作者**: Cheng Wan
- **时间**: 2026-12-12T18:03:27Z
- **提交信息**: [Fix] kvcache: Keep page copy and zero launches under the grid-Y limit (#57180)

### [c1aa177](https://github.com/sgl-project/sglang/commit/c1aa17786d481c0074cfa6300e543640399fad5b)

- **作者**: Mick
- **时间**: 2026-12-12T17:07:42Z
- **提交信息**: [Perf] diffusion: Run whole-image Qwen-VL vision attention on FA3 on Hopper (#55584)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5b2afdb](https://github.com/sgl-project/sglang/commit/5b2afdb638deeff5bb5d3ee06dce2748d1cc4308)

- **作者**: Mick
- **时间**: 2026-12-12T17:05:53Z
- **提交信息**: [Fix] kimi: Retry Kimi-K2.5/K3 image preprocessing on CPU after a GPU OOM (#55650)

Co-authored-by: sieuchuoi <69413051+sieuchuoicb@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d7ed8b9](https://github.com/sgl-project/sglang/commit/d7ed8b9892f9fcdb8dd945e9938f563260958fce)

- **作者**: Mick
- **时间**: 2026-12-12T17:03:48Z
- **提交信息**: [Perf] VLM: Send token-space Qwen-VL pixel values in the model dtype (#57246)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3f43c61](https://github.com/sgl-project/sglang/commit/3f43c61045806d12ac367940709ca2cf8eefd069)

- **作者**: Mick
- **时间**: 2026-12-12T17:00:13Z
- **提交信息**: [Fix] VLM: Copy the ViT CUDA graph output before the next replay can overwrite it (#57363)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3fa0697](https://github.com/sgl-project/sglang/commit/3fa06972cc402d34d49e2a2cd15c97e6e9a48889)

- **作者**: Mick
- **时间**: 2026-12-12T16:59:09Z
- **提交信息**: [Fix] diffusion: Let speed place like auto where its weights cannot fit the card (#57454)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [becf482](https://github.com/sgl-project/sglang/commit/becf4828b38fcccb307a2a71155218c7bf2b05b2)

- **作者**: Mick
- **时间**: 2026-12-12T16:25:23Z
- **提交信息**: [CI] diffusion: Distinguish missing nightly baselines from stable performance (#57133)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [cca962c](https://github.com/sgl-project/sglang/commit/cca962c9e7240b2034ad6020dfa097015156a868)

- **作者**: Kevin Mi
- **时间**: 2026-12-12T16:24:27Z
- **提交信息**: [Feat] diffusion/loader: Add an opt-in parallel_safetensors reader for direct-GPU loads (#55966)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [da75d15](https://github.com/sgl-project/sglang/commit/da75d152e4840d049c359ad873efc4c2c413b76b)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-12T15:27:39Z
- **提交信息**: [Feat] openai: Serve Qwen4 thinking kwargs, control-token text and tool-call errors (#55683)

Co-authored-by: Aaron Li <aaron.linear@gmail.com>
Co-authored-by: BBuf <1182563586@qq.com>
Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: yz-wqf <qingfu.wei@radixark.ai>
Co-authored-by: decajoin <yangyiqi8787@gmail.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [9759145](https://github.com/sgl-project/sglang/commit/9759145300115c5da65c24d0e8b9f43afbf5c413)

- **作者**: zijiexia
- **时间**: 2026-12-12T13:25:39Z
- **提交信息**: [Perf] dsv41-flash: Reuse Indexer key tiles for masked verification scoring on Hopper (#57474)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b9736a9](https://github.com/sgl-project/sglang/commit/b9736a9efcceafeb3be75c9fc574c9015831c902)

- **作者**: Chenxi Ma
- **时间**: 2026-12-12T11:52:02Z
- **提交信息**: [Fix] routed-experts: Read DP-local rows for every A2A backend (#48691)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [c062b3f](https://github.com/sgl-project/sglang/commit/c062b3f132ff57d21990a5b62f0f9f336ebe11a2)

- **作者**: shun8686
- **时间**: 2026-12-12T11:20:14Z
- **提交信息**: [Test] [NPU] deepseek_v4_flash: Keep the W8A8 16P GPQA KV pool above max_tokens (#57464)

### [244c62e](https://github.com/sgl-project/sglang/commit/244c62eea2bece70e735ebcfc61f3c17b0626e63)

- **作者**: CrazyCoder
- **时间**: 2026-12-12T10:53:09Z
- **提交信息**: [Perf] lora: Direct read-modify-write in fused_moe_lora_expand to drop b_intermediate_cache1 (#54709)

### [cf80aab](https://github.com/sgl-project/sglang/commit/cf80aabbd23fc1ddf29c2450a948ab286c8fca11)

- **作者**: Rumit Desai
- **时间**: 2026-12-12T10:48:44Z
- **提交信息**: [Fix] kda: Launch KDA Triton kernels on contiguous storage under torch.compile (#53637)

### [2ef7bff](https://github.com/sgl-project/sglang/commit/2ef7bff656f596d5d78ec8758a0d62467409f853)

- **作者**: BanszNeo
- **时间**: 2026-12-12T10:48:32Z
- **提交信息**: [Fix] [NVIDIA] vision: Keep padded image batches aligned with cu_seqlens in Triton and FA3 (#52291)

### [3224819](https://github.com/sgl-project/sglang/commit/3224819f6dd05347cb3b9497554ba18720705fa2)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-12T10:48:19Z
- **提交信息**: [Fix] [AMD] quark: enable MiniMax-M3.1-Flash-Quark-MXFP4 on gfx942 (#50797)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Chunan Zeng <zcnrex@gmail.com>

### [19746b2](https://github.com/sgl-project/sglang/commit/19746b225a134c4cd94944750f1be699f5e4c7af)

- **作者**: Mick
- **时间**: 2026-12-12T10:23:33Z
- **提交信息**: [Refactor] vision: Share the Qwen-VL patch layout helpers between SRT and diffusion (#55706)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [419849d](https://github.com/sgl-project/sglang/commit/419849d390f2fbef643bb76485335b874f3a95a0)

- **作者**: Nikolai
- **时间**: 2026-12-12T10:23:21Z
- **提交信息**: [Perf] [AMD] linear-attn: Add a fused FlyDSL GDN prefill backend (#44103)

Co-authored-by: chuyeh <chuyeh@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: jacky.cheng <yichiche@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Christian Gilli <272772515+amd-cgilli@users.noreply.github.com>
Co-authored-by: Bingxu Chen <bingxche@amd.com>

### [f39b322](https://github.com/sgl-project/sglang/commit/f39b322928fd589d3c14b2e2964b089dd035f4e1)

- **作者**: Chengze Fan
- **时间**: 2026-12-12T10:23:08Z
- **提交信息**: [Perf] engine: Start scheduler processes in parallel (#55472)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6803bbc](https://github.com/sgl-project/sglang/commit/6803bbc289b59f72cc38ff8d18f8df3ee01ac827)

- **作者**: xavier-qyxia
- **时间**: 2026-12-12T10:22:54Z
- **提交信息**: [Perf] [NVIDIA] fla: Skip padded chunks in chunk_o and recompute_w_u (#52589)

Co-authored-by: Claude Opus 5 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [66b3253](https://github.com/sgl-project/sglang/commit/66b325374820e6c51d29c2c3287b9f0705c5e92e)

- **作者**: xieyiheng00-gif
- **时间**: 2026-12-12T10:22:38Z
- **提交信息**: [Fix] gemm/marlin: Fix race on the shared group scale slot (#55859)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [06130b9](https://github.com/sgl-project/sglang/commit/06130b9f204d4c801a3d5da1f8ea91db5ef68a1f)

- **作者**: SovietPower
- **时间**: 2026-12-12T10:22:22Z
- **提交信息**: [Fix] attention: Wait for HiCache loads before DSA KV prefetch and avoid MegaMoE deadlocks (#53317)

### [d5aeb9b](https://github.com/sgl-project/sglang/commit/d5aeb9b78ca89a7d9c74d247f1791dd17cdc2889)

- **作者**: luoroger37
- **时间**: 2026-12-12T10:22:09Z
- **提交信息**: [Fix] dsv4: Fence CompressorPrefillPlan pinned host buffer lifetime until H2D copy completes (#54373)

### [7718a89](https://github.com/sgl-project/sglang/commit/7718a89888fcf55f6ded66ed342b1beb8296b842)

- **作者**: Jae B.
- **时间**: 2026-12-12T10:21:56Z
- **提交信息**: [Fix] quantization: Reshape NVFP4 block scales in the SM90 dequantize fallback (#54773)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [346966c](https://github.com/sgl-project/sglang/commit/346966c4b4b7e0480db644341842e1a4db35190a)

- **作者**: Litao Chen
- **时间**: 2026-12-12T10:21:43Z
- **提交信息**: [Fix] playground: Honor request count and index zero during dump replay (#51572)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [a5bff8c](https://github.com/sgl-project/sglang/commit/a5bff8c2039cfbd8bfe8a63b7ba00c84e0d6bf90)

- **作者**: Litao Chen
- **时间**: 2026-12-12T10:21:31Z
- **提交信息**: [Fix] debug_utils: Parse decode logs that end with the queue count (#51561)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [c39a3ef](https://github.com/sgl-project/sglang/commit/c39a3efb675cb85c64d7a00770d3826dcb800f15)

- **作者**: aditya27
- **时间**: 2026-12-12T10:21:18Z
- **提交信息**: [Fix] deepseek_vl2: Initialize self.layers for identity projector (#56422)

### [2e7db4e](https://github.com/sgl-project/sglang/commit/2e7db4e19f7babfdd940b45d3a46c445d2381804)

- **作者**: Ritik Yadav
- **时间**: 2026-12-12T09:44:24Z
- **提交信息**: [Fix] kernels: use out_lse strides in dcp_lse_combine_triton (#56044) (#56057)

### [d939f42](https://github.com/sgl-project/sglang/commit/d939f424d8662ec23e12da27a15b895feca07a09)

- **作者**: Jzz1943
- **时间**: 2026-12-12T09:36:34Z
- **提交信息**: [Fix] quantization: Preserve routed scaling for compressed-tensors MXFP4 MoE (#53575)

### [6c6657e](https://github.com/sgl-project/sglang/commit/6c6657e6858de4fb7dc8416f591f87c8d35108e2)

- **作者**: yz-wqf
- **时间**: 2026-12-12T09:29:46Z
- **提交信息**: [Perf] startup: Read the checkpoint into the page cache during startup and slim the Qwen4 weight load (#55888)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [719c00d](https://github.com/sgl-project/sglang/commit/719c00d0ec0e9dac7f4611a3b1f8d7c290e6e273)

- **作者**: Mick
- **时间**: 2026-12-12T09:05:40Z
- **提交信息**: [Fix] diffusion: Keep size-one-dim strides on reload for layerwise-offload(#57399)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7516d35](https://github.com/sgl-project/sglang/commit/7516d355ce8af3fe846b1eaef3b180f503e11349)

- **作者**: yzk1989
- **时间**: 2026-12-12T08:56:14Z
- **提交信息**: [Perf] deepgemm: Fuse SwiGLU activation and FP8 quantization (#46776)

Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [e31adc2](https://github.com/sgl-project/sglang/commit/e31adc2c503792a980b3dc71e73959c1b348f7bd)

- **作者**: Wangyuane
- **时间**: 2026-12-12T08:56:07Z
- **提交信息**: [Perf] dsa: Use four warps for Hopper BF16 TileLang prefill (#57164)

Co-authored-by: Wangyuaneee123 <Wangyuaneee123@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [948588f](https://github.com/sgl-project/sglang/commit/948588f773cf21e600ba965a7bb04f8fe7d1d32a)

- **作者**: Qinghan Chen
- **时间**: 2026-12-12T08:53:52Z
- **提交信息**: [Doc] [TPU] cookbook: Match the Inkling-2-Small TPU7x recipe to sglang-torchtpu main (#57461)

### [83298ce](https://github.com/sgl-project/sglang/commit/83298ce53057ca9fd084bc0f98fad0cc986327cc)

- **作者**: sherdavincl9
- **时间**: 2026-12-12T08:46:29Z
- **提交信息**: [Doc] [NPU] hicache: Align the A5 Mooncake Store example (#57467)

### [9583316](https://github.com/sgl-project/sglang/commit/9583316f64cd8d57698d7bccb1dfb4c4ccbee1ee)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-12T08:36:42Z
- **提交信息**: [Feat] nemotron-decision: Add shared-state packing (#51732)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8335816](https://github.com/sgl-project/sglang/commit/83358163137d80857764279163f7957fbeb80381)

- **作者**: sherdavincl9
- **时间**: 2026-12-12T07:51:30Z
- **提交信息**: [Doc] [NPU] hicache: Document Ascend Mooncake L3 deployment (#56980)

### [81faa21](https://github.com/sgl-project/sglang/commit/81faa210fdf3387cacfd5439229a0610f37a7ab7)

- **作者**: Mick
- **时间**: 2026-12-12T07:04:14Z
- **提交信息**: [Perf] vision: Batch equal-length SDPA segments and skip the per-block readback (#57254)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: 王金旭 <105263726+wjinxu@users.noreply.github.com>

### [4472e27](https://github.com/sgl-project/sglang/commit/4472e27a4b2a0d16ac3ac20de92a216a75078258)

- **作者**: EdwardXuy
- **时间**: 2026-12-12T06:34:39Z
- **提交信息**: [Test] [NPU] kimi_k3: retune 128k decode prefix case to C4 (#57234)

### [9e26401](https://github.com/sgl-project/sglang/commit/9e264018c5ba7f26fd83c2e57e5f8220da24266e)

- **作者**: metamergebot
- **时间**: 2026-12-12T05:23:55Z
- **提交信息**: [Feat] multimodal: copy embeddings the device LRU evicts to a pinned host ring (SGLANG_VLM_HOST_CACHE_SIZE_MB, default off) (#57245)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: kennethgoodman <kennethgoodman@users.noreply.github.com>

### [2cb8104](https://github.com/sgl-project/sglang/commit/2cb81043706a1ca78132e9582094e4f67ad3a6c9)

- **作者**: 颜俊臣
- **时间**: 2026-12-12T05:10:59Z
- **提交信息**: [Fix] ci: Rebuild the stable FlashInfer source cache when it is missing packaged files (#57264)

### [494ac2d](https://github.com/sgl-project/sglang/commit/494ac2d62ddb934f11500c64f131c825eb02d127)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-12T04:57:56Z
- **提交信息**: [Refactor] benchmark: Split server_traffic and pass its options as TrafficArgs (#57422)

### [c06d907](https://github.com/sgl-project/sglang/commit/c06d9077dea635cf6a01253b49b1dfd557a4c643)

- **作者**: Bowen Wang
- **时间**: 2026-12-12T03:26:44Z
- **提交信息**: [Perf] mm: Tokenize the Qwen-VL image prompt while the images are prepared (#56851)

Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [1338c00](https://github.com/sgl-project/sglang/commit/1338c00c09e1e9dc469317c9f407626216a647c5)

- **作者**: em-dreyer
- **时间**: 2026-12-12T03:14:09Z
- **提交信息**: [Fix] ci: Install NIXL 1.5.2, which ships a Torch 2.15 NixlEP build (#57374)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a385d9e](https://github.com/sgl-project/sglang/commit/a385d9eb0aec9056d8d8ee82585c9eb577311f29)

- **作者**: shun8686
- **时间**: 2026-12-12T02:58:13Z
- **提交信息**: [CI] [NPU] nightly: Run the PR test every 12 hours and make NPU spec unit tests reachable (#57425)

Signed-off-by: shun8686 <verve@vip.qq.com>

### [dd93fc6](https://github.com/sgl-project/sglang/commit/dd93fc66f723949afb5fb2c8b06446f200a14568)

- **作者**: garry569
- **时间**: 2026-12-12T02:02:45Z
- **提交信息**: [Feat] minimax-m3: Serve M3.1 NVFP4 MoE with DeepEP low-latency NVFP4 dispatch and CuteDSL masked GEMM (#47633)

Co-authored-by: garry569 <324435785+garry569@users.noreply.github.com>

### [8d95ec7](https://github.com/sgl-project/sglang/commit/8d95ec78e1e4d66bf7a4bb1ded28608034fcc1e5)

- **作者**: nvjullin
- **时间**: 2026-12-12T01:44:08Z
- **提交信息**: [Feat] megakernel: Expose KV write slots and the DSA KV row layout, and let a build relayout weights (#56657)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [b181abb](https://github.com/sgl-project/sglang/commit/b181abb38df095398758a41095245d8677205884)

- **作者**: Lee Nau
- **时间**: 2026-12-12T01:43:11Z
- **提交信息**: [Feat] flashinfer-autotune: Use the per-rank managed v2 stores with pipeline stages (#56438)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [0358090](https://github.com/sgl-project/sglang/commit/035809006d98be6fea6210e69fdc8f8af5c24385)

- **作者**: Rohan Varma
- **时间**: 2026-12-12T01:42:52Z
- **提交信息**: [Perf] [NVIDIA] cuda-graph: Capture CUDA graphs at SGLANG_PLB_STREAM_PRIORITY (#52675)

Signed-off-by: Rohan Varma <rohanv@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [f74f942](https://github.com/sgl-project/sglang/commit/f74f942098d8e2094e2d9bfcf42880cd84cf7d09)

- **作者**: elvischenv
- **时间**: 2026-12-12T01:42:26Z
- **提交信息**: [Feat] nemotron_shortcut: Support Nemotron Shortcut models (#52276)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bde7bda](https://github.com/sgl-project/sglang/commit/bde7bdab06d83672986731ef31e108869fb3657c)

- **作者**: Weiliang Liu
- **时间**: 2026-12-12T01:40:43Z
- **提交信息**: [Perf] flashinfer-autotune: Keep profile captures off the stream pool and allow decode profile replays (#54633)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [10190bf](https://github.com/sgl-project/sglang/commit/10190bf3cd61edafa2d960eb3cb0aacfc9bef777)

- **作者**: Shangming Cai
- **时间**: 2026-12-12T01:29:21Z
- **提交信息**: [Fix] disaggregation: Allow destination-side state elision only for DSA in the NIXL and Mori backends (#51401)

### [5b7e0b1](https://github.com/sgl-project/sglang/commit/5b7e0b17a0b8c499a0b309cb69ac2225273e0a2d)

- **作者**: Kevin Mi
- **时间**: 2026-12-12T01:13:22Z
- **提交信息**: [Perf] [AMD] dsa: Prefill indexer top-k without the logits matrix on gfx950 (#56443)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [cc5b443](https://github.com/sgl-project/sglang/commit/cc5b4430ec68dda92ca446a04c935ba79067bc76)

- **作者**: Yuwei An
- **时间**: 2026-12-12T01:03:07Z
- **提交信息**: [Perf] speculative: DFlash draft graph tail hook for the megakernel runtime (#54253)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [63e039e](https://github.com/sgl-project/sglang/commit/63e039ea8fc685feb88347153091b6f76c3ed63f)

- **作者**: Shangming Cai
- **时间**: 2026-12-12T01:01:47Z
- **提交信息**: [Fix] disaggregation: Ignore a late rebootstrap HTTP error for a room that already succeeded under early allocation (#51394)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [73d2556](https://github.com/sgl-project/sglang/commit/73d2556836bcecd085c2365034567e7c1ef1153d)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-12T00:57:11Z
- **提交信息**: [Refactor] benchmark: Share option groups across the entries and record streams as token curves (#57406)

### [0ac21fb](https://github.com/sgl-project/sglang/commit/0ac21fb46abe47bf995f3bbdbdd7b410d1a050db)

- **作者**: metamergebot
- **时间**: 2026-12-12T00:41:30Z
- **提交信息**: [Perf] scheduler: Agree on multimodal materialization failures with one flag before gathering messages (#57265)

Co-authored-by: metamergebot <>
Co-authored-by: hl475 <hl475@users.noreply.github.com>

### [9a04d6d](https://github.com/sgl-project/sglang/commit/9a04d6d667846f88543cebb60368cab69729ce19)

- **作者**: metamergebot
- **时间**: 2026-12-12T00:41:19Z
- **提交信息**: [Feat] rust-server: Let a package check or edit a /generate body on the server's own parse (#57260)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [efa4963](https://github.com/sgl-project/sglang/commit/efa49638cac01ce664893c770a865be561aa51bf)

- **作者**: metamergebot
- **时间**: 2026-12-12T00:40:59Z
- **提交信息**: [Fix] test: Pin Rust-server mode off in the expert-LoRA launch-defaults test (#57229)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: kennethgoodman <kennethgoodman@users.noreply.github.com>

### [dcdf5f2](https://github.com/sgl-project/sglang/commit/dcdf5f2cdaf84d68bdecf65c300b0761c2f61318)

- **作者**: Yuwei An
- **时间**: 2026-12-12T00:35:21Z
- **提交信息**: [Feat] kernel_plugins: K3.1 DFlash binding entry points for corrector rounds (#53971)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [afa090e](https://github.com/sgl-project/sglang/commit/afa090e64fd7223535af082138a8c7016d3f255f)

- **作者**: Mick
- **时间**: 2026-12-12T00:23:58Z
- **提交信息**: [CI] diffusion: Summarize video status polls in nightly console logs (#57124)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [ef61589](https://github.com/sgl-project/sglang/commit/ef615896cb826162a0e2e4cbe0e06719a5556849)

- **作者**: JiriesKaileh
- **时间**: 2026-12-12T00:10:32Z
- **提交信息**: [Fix] sgl-router: Learn the KV block-hash mode from published events (#51906)

Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [c1e8dcc](https://github.com/sgl-project/sglang/commit/c1e8dcc57aa1ef530a3106bcc12e0d5cf81e26e5)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-12T00:04:37Z
- **提交信息**: [Refactor] benchmark: Rename the three entries and remove `offline_throughput` (#57391)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1317
- **最后更新**: 2026-12-13T08:13:05Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 1
- **主要提交者**: DefTruth

## AI分析总结

# vipshop/cache-dit 昨日提交分析

## 1. 主要更新类型
- **功能新增**：支持多去噪器（multi-denoiser）管线的自动适配
- **CI/测试增强**：新增专用CPU缓存稳定性测试工作流
- **可观测性改进**：零命中缓存上下文的显式报告

## 2. 关键变更点与项目方向的关系

- **AutoBlockAdapter 多去噪器支持（#1510）**：核心适配器此前仅支持单一去噪Transformer，遇到Wan 2.2这类同时拥有高噪声/低噪声两个去噪阶段的管线会直接报错。现在每个去噪器拥有独立的block stacks、forward patterns和缓存上下文，捕获运行会钩住所有去噪器并在任一去噪器首次执行时中止，无需跨越调度边界即可完成适配。这直接扩展了cache-dit对主流DiT模型（尤其是Wan系列）的兼容范围，与README中"为DiT提供推理加速引擎"的定位高度契合。
- **CPU专用CI工作流（#1511）**：为缓存稳定性测试搭建独立的CPU工作流，降低对GPU资源的依赖，加速CI反馈循环，并附带新增的CI工作流技能文档。

## 3. 对项目的影响和潜在意义

- **扩大模型覆盖面**：Wan 2.2等多阶段去噪管线此前只能通过注册专用适配器使用，现在`auto=True`自动模式即可完成适配，降低用户使用门槛。
- **提升调试透明度**：零命中缓存上下文会显式报告数据，此前"缓存未生效"与"缓存被有意关闭"输出相同，用户难以区分。现在两类静默失败原因（warmup窗口过长、params_modifiers只覆盖第一个Transformer）均可被识别。
- **提升多GPU/Offload场景可靠性**：层间offload（layerwise offload）下权重位于meta设备，此前基于参数的设备列表为空导致探针在加速器上采样；现在RNG按实际取数设备fork，修复了这一边界问题。

## 4. 值得关注的技术点

- **块I/O契约驱动的捕获机制**：捕获运行通过hook第一个到达的去噪器即中止，因为探针仅读取block I/O契约，捕获的输入可描述其余去噪器——这是一种高效的"契约推断"设计。
- **Eager probe_fn的统一捕获路径**：eager模式的探针函数以相同方式捕获一次，保持了两条代码路径的行为一致性。
- **失败可定位性**：无法描述的去噪器会指名道姓报错，避免留下"半个模型未缓存"的静默状态。
- **RNG设备感知fork**：在meta设备+真实张量探针混合场景下正确分配随机数流，体现了对复杂offload策略的细致处理。

## 5. 对项目发展的整体影响

cache-dit定位为PyTorch原生的DiT推理加速引擎，核心竞争力在于缓存、并行、量化与CPU offload的协同。本次两笔提交从**兼容性**（多去噪器自动适配）、**可观测性**（零命中报告）、**CI健壮性**（CPU稳定性测试）三个维度推进了项目的成熟度。特别是Wan 2.2支持的打通，使其紧跟当前主流DiT模型的发展趋势，降低了新模型接入成本；而对静默失败的显式暴露和offload边界问题的修复，则体现了项目从"能用"向"可靠"演进的工程方向，有助于提升用户在真实生产场景中的信任度。

## 详细提交记录

### [ed85028](https://github.com/vipshop/cache-dit/commit/ed850285d7c230e7634dab7d0989e881d72944a3)

- **作者**: DefTruth
- **时间**: 2026-12-12T14:57:34Z
- **提交信息**: ci: add a dedicated CPU workflow for cache stability tests (#1511)

* ci: add a CPU-only cache stability workflow

* docs: add the cache-dit-ci-workflows skill

### [5aaa509](https://github.com/vipshop/cache-dit/commit/5aaa5094cb6705a95aa0d48c89d49f621f38f7e3)

- **作者**: DefTruth
- **时间**: 2026-12-12T13:44:04Z
- **提交信息**: feat(auto): probe every denoiser and report zero-hit cache contexts (#1510)

AutoBlockAdapter now adapts a pipeline that owns several denoising
transformers, which is what Wan 2.2 does with its high-noise and low-noise
stages. Previously `auto=True` raised on such a pipeline, so only the
registered adapter could be used.

Every denoiser gets its own block stacks, forward patterns and cache context.
The capture run hooks all of them and aborts on whichever the pipeline reaches
first, so a staged schedule does not have to run past its boundary to be
adapted; the captured inputs describe the others because the probe only reads
the block I/O contract. An eager `probe_fn` captures once the same way. A
denoiser the probe cannot describe raises, naming which one failed, instead of
leaving half the model uncached.

A context that runs without ever hitting the cache is now reported with its
numbers, because the summary prints zero cached steps the same way for a
misconfiguration and for a cache that was turned off on purpose. The two
silent causes are a warmup window longer than the steps a transformer actually
runs -- Wan 2.2's high-noise denoiser runs only the first slice of the
schedule -- and a `params_modifiers` list that covers only the first of several
transformers.

The probe also forks the RNG of the devices it actually draws on: under
layerwise offload every weight sits on the meta device, so a parameter-derived
device list was empty and a real-tensor probe still sampled on the accelerator.

Verified on Wan2.2-T2V-A14B with two denoisers, both probed and wired, one
hitting the cache and the other reported with its warmup window.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98766
- **最后更新**: 2026-12-13T09:29:29Z

## 提交统计

- **昨日提交总数**: 36
- **提交者数量**: 34
- **主要提交者**: Yifei Wang, Maroon Ayoub, Jhao-Ting Chen

## AI分析总结

## 1. 主要更新类型

本次 36 条提交以 **Bug 修复（约 15 条）** 为主，其次是 **性能优化（约 7 条）**、**新功能与模型支持（约 5 条）**、**构建与文档（4 条）**、**内核/重构清理（若干）**。

## 2. 关键变更点及与项目方向的关系

- **内核与算子层**：移除过时的 gptq_gemm/Exllama 内核、ROCm skinny GEMM 迁移到 libtorch 稳定版、Hopper 通用 matmul 回退、Triton 统一注意力中滑动窗口优化，体现"持续精简与跨硬件统一"的方向。
- **投机解码（Spec Decode）**：ZAYA1.5-8B-Diffusion 自投机、DFlash bf16 草稿、Mamba GDN ReplaySSM、PP 阶段草稿模型输入嵌入修正、EAGLE3 辅助隐状态保留——这是项目投入最大的主线之一。
- **批不变性与分布式正确性**：CUDA reduce-scatter 与目标 rank 解耦、单 token 采样避免填充全 1 张量、DP dummy forward 前保留 deferred sampling、DBO 调度 DSA indexer，直接服务于"单副本/多副本结果一致"的生产级承诺。
- **前端与解析器**：Rust 前端新增 TLS 热重载与标准进程指标、Cohere 工具 schema 返回 400、增量扫描 JSON 包装参数、Responses API 支持语法与命名空间工具——增强 OpenAI 兼容 API 的健壮性与可观测性。
- **模型与生态**：GLM-5.3-Flash 分组 CuTeDSL MoE（4.2% 端到端吞吐）、Kanana-2、DeepSeek-V4 JIT 优化、Mi355X/Kimi-GB300 配方，展示对新硬件与新模型的快速适配。

## 3. 对项目的影响和潜在意义

修复集中于数值正确性（NaN 标记、Dynamic NTK、fp8 KV cache + HiSparse、OOV 多模态 logprobs），显著降低生产环境踩坑概率；性能提交直接转化为吞吐与延迟收益；构建侧 cp311-abi3 标签与安装文档改进降低用户上手成本。整体提升 vLLM 作为"人人可用的快速、廉价 LLM 服务"的成熟度。

## 4. 值得关注的技术点

- **AI 智能体深度参与开发**：多数提交由 vllm-agent、Claude、Codex、Cursor 等协同完成，反映项目已进入人机协作常态。
- **batch invariance 作为一等公民**：多条提交专门消除对目标 rank、编译环境的依赖。
- **MoE + LoRA 与 EP 的协同优化**、**DFlash/SSM 状态在投机解码中的复用**是较前沿的工程实践。

## 5. 对项目发展的整体影响

结合 README 中"Easy, fast, and cheap LLM serving"的定位，这批提交在三个维度推进项目：**快**（MoE 内核、注意力与采样 kernel 优化）、**稳**（大量正确性与批不变性修复）、**易**（API 兼容、构建文档、可观测性）。可以认为 vLLM 正从功能扩张期转向**工程质量与硬件覆盖双轮驱动**的成熟阶段，为更大规模的生产部署和更广泛硬件生态奠定基础。

## 详细提交记录

### [5d8fb5b](https://github.com/vllm-project/vllm/commit/5d8fb5b037fee1be5cb579ce992bf22ca201882e)

- **作者**: Wentao Ye
- **时间**: 2026-12-12T23:43:41Z
- **提交信息**: [Kernel] Remove gptq_gemm and ExllamaLinearKernel (#73517)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b0632a4](https://github.com/vllm-project/vllm/commit/b0632a4c08b7dd2018e7256c350c5fc8691fa624)

- **作者**: Ramana Kiran
- **时间**: 2026-12-12T23:26:05Z
- **提交信息**: [Bugfix][RL] Stop sparse weight patches from storing NaN markers (#66944)

Signed-off-by: Sai Ramana Kiran <pinnamak@amazon.com>
Co-authored-by: Sai Ramana Kiran <pinnamak@amazon.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Aaron Hao <aaronhao@inferact.ai>

### [cb6e3b9](https://github.com/vllm-project/vllm/commit/cb6e3b98dbc067c1af944087cfefec4a64cfaf66)

- **作者**: Yifan Qiao
- **时间**: 2026-12-12T22:37:06Z
- **提交信息**: [Refactor][KV Connector][Mooncake] Register Store tensors in local layer order (#73753)

Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [df4f985](https://github.com/vllm-project/vllm/commit/df4f9850749a0f861382aa374176ceae66657cac)

- **作者**: Fangchen Li
- **时间**: 2026-12-12T22:17:46Z
- **提交信息**: [Build] Tag wheels cp311-abi3 and look up release wheel URLs in install docs (#61283)

Signed-off-by: Fangchen Li <fangchen.li@outlook.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [156d117](https://github.com/vllm-project/vllm/commit/156d117039645f534914a297fe75f3706abbcfcc)

- **作者**: Dundy Pasupuleti
- **时间**: 2026-12-12T22:13:30Z
- **提交信息**: [Bugfix][Frontend] Keep the DP rank on Whisper temperature fallback requests (#73394)

Signed-off-by: Dundy Pasupuleti <dundysm@gmail.com>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [f1d2ef2](https://github.com/vllm-project/vllm/commit/f1d2ef2f8ed8defb0dd989dce17fa8dcfe1c3848)

- **作者**: qizixi
- **时间**: 2026-12-12T21:54:40Z
- **提交信息**: [Model][Spec Decode] ZAYA1.5-8B-Diffusion: single- and double-forward self-speculative decoding (#73426)

Signed-off-by: zixi-qi <zixi@inferact.ai>
Co-authored-by: Jin Zhao <jinzhao@zyphra.com>
Co-authored-by: Robert Washbourne <rawashbourne@gmail.com>
Co-authored-by: Jiahan Chang <173873397+jiahanc@users.noreply.github.com>
Co-authored-by: Giancarlo Delfin <gdelfin@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cfdd6fb](https://github.com/vllm-project/vllm/commit/cfdd6fb5a81a74fe654ba637e9851692336c6ee3)

- **作者**: Juyoung Lee
- **时间**: 2026-12-12T21:34:02Z
- **提交信息**: [Model] Add Kanana-2-v-decide to structured decisions (#68878)

Signed-off-by: Juyoung Lee <zealota11@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [cd6fd0b](https://github.com/vllm-project/vllm/commit/cd6fd0b56734ff613cbba68317ad663b8c0e6b64)

- **作者**: denel
- **时间**: 2026-12-12T21:32:11Z
- **提交信息**: [Bugfix][Parser] Return 400 for malformed Cohere tool schemas (#70304)

Signed-off-by: Denel John <denelbjohn18@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [926d5b1](https://github.com/vllm-project/vllm/commit/926d5b192cb02c7aa6d46535c6791408bf7fca71)

- **作者**: Li
- **时间**: 2026-12-12T14:56:12Z
- **提交信息**: [Bugfix][Frontend] Don't start structured outputs at the first token when include_reasoning=false (#71180)

Signed-off-by: Li Zhang <lzhanga@amazon.com>
Co-authored-by: Li Zhang <lzhanga@amazon.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c75d81d](https://github.com/vllm-project/vllm/commit/c75d81d16018dc8bf5e3b73d6d049a377612edae)

- **作者**: Giuseppe Grossi
- **时间**: 2026-12-12T14:47:44Z
- **提交信息**: [ROCm][Kernel] Migrate skinny gemms to libtorch stable (#70002)

Signed-off-by: Giuseppe Grossi <ggrossi@amd.com>
Co-authored-by: Chris Leonard <chleonar@redhat.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [47ef735](https://github.com/vllm-project/vllm/commit/47ef7350bbd28f5b15d2d269cf3ad5e8c94ed00b)

- **作者**: Hangrui Cao
- **时间**: 2026-12-12T13:20:05Z
- **提交信息**: [DeepSeek-V4] Stop runtime JIT of CombineTopkSwaIndicesKernel at offset prefill chunks (#72578)

Signed-off-by: HangruiCao2000 <caohangrui2000@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: hangrui cao <hangrui.cao@zoom.us>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [a38bef8](https://github.com/vllm-project/vllm/commit/a38bef81d6f4f0bc4f48c3567f6db8e6fab2b7bf)

- **作者**: 楼佳悦Joy
- **时间**: 2026-12-12T13:10:16Z
- **提交信息**: [Perf][V1] Avoid filling ones tensor in single-token sampler count kernel (#71490)

Signed-off-by: QRMM <qianrenmumu@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fa63c97](https://github.com/vllm-project/vllm/commit/fa63c976dbd26d189f8bd0c94a77d83255439c8e)

- **作者**: bzsuni
- **时间**: 2026-12-12T12:33:15Z
- **提交信息**: [Bugfix] Handle OOV multimodal prompt logprobs (#66083)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [98796b4](https://github.com/vllm-project/vllm/commit/98796b49bb966b2db345de4ca5797b0cbcc14d43)

- **作者**: Silu Panda
- **时间**: 2026-12-12T12:27:37Z
- **提交信息**: [Bugfix][Model] Avoid rank-local compilation of GLM indexer key norm (#58979)

Signed-off-by: Silu Panda <31051721+SiluPanda@users.noreply.github.com>

### [a91cf05](https://github.com/vllm-project/vllm/commit/a91cf05c7cf1c5d48af33d74570b13dd2590eb9e)

- **作者**: Isaac M. Thompson
- **时间**: 2026-12-12T12:06:48Z
- **提交信息**: [Perf][BatchInvariant] Add generic Hopper matmul fallback (#67376)

Signed-off-by: imthomp <it238@byu.edu>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [80cb704](https://github.com/vllm-project/vllm/commit/80cb7043f6e1c8a7554a677054de3c93a3a408d2)

- **作者**: Jeremiah Hu
- **时间**: 2026-12-12T11:55:39Z
- **提交信息**: [Perf][Model] Inkling 2: add the vision linear bias in the SM12x K-group kernels (#71803)

Signed-off-by: Jeremiah-HL <1963569247@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5f121cf](https://github.com/vllm-project/vllm/commit/5f121cffb49909094ea8bc34ed6523656296afb0)

- **作者**: Jee Jee Li
- **时间**: 2026-12-12T10:20:49Z
- **提交信息**: [Perf][LoRA] Speed up MoE LoRA alignment and skip non-local experts under EP (#73712)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [192e23a](https://github.com/vllm-project/vllm/commit/192e23a6ce8e506a35dc0191a8a5947f18ab3a0e)

- **作者**: Wentao Ye
- **时间**: 2026-12-12T10:16:53Z
- **提交信息**: [Perf][GLM-5.3-Flash] Use grouped CuTeDSL MoE for Hopper specialized decode, 4.2% E2E Throughput Improvement (#73101)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [1b13e12](https://github.com/vllm-project/vllm/commit/1b13e120aeebc21026c222cd832dc688e8282e9b)

- **作者**: Chen Zhenxiong
- **时间**: 2026-12-12T08:34:57Z
- **提交信息**: [Bugfix][Core] Preserve deferred sampling before DP dummy forwards (#71073)

Signed-off-by: Crzax <zxiongchan@gmail.com>
Co-authored-by: Jiangyun Zhu <riverclouds.zhu@qq.com>

### [88e8042](https://github.com/vllm-project/vllm/commit/88e8042d437a726dce07ccf65ccfbbf2ee082335)

- **作者**: brucechen-ux
- **时间**: 2026-12-12T07:45:42Z
- **提交信息**: [Bugfix][Batch Invariance] Make CUDA reduce-scatter independent of destination rank (#70371)

Signed-off-by: Xinyuan Chen <fenchenxinyuan@foxmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6bd44f0](https://github.com/vllm-project/vllm/commit/6bd44f0c26e77c6e9a24e9031aff6bc2c5d6f4b8)

- **作者**: Yifei Wang
- **时间**: 2026-12-12T07:12:00Z
- **提交信息**: [Bugfix][Spec Decode][PP] Keep the target input embedding on the last PP stage for drafters (#71719)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c6a0f55](https://github.com/vllm-project/vllm/commit/c6a0f5563f33f071335ab1956f5b27dbfa4b9102)

- **作者**: Elia Liu
- **时间**: 2026-12-12T05:35:10Z
- **提交信息**: [Bugfix][Model] Preserve Dynamic NTK base below the trained context length (#62372)

Signed-off-by: Eliaaazzz <elialiulzy@gmail.com>

### [693a0e5](https://github.com/vllm-project/vllm/commit/693a0e50c393a2b7598abe267e8526fca39795b0)

- **作者**: Woong Park
- **时间**: 2026-12-12T05:03:57Z
- **提交信息**: [Spec Decode] Run bfloat16 DFlash drafts in bfloat16 next to a float16 target (#68620)

Signed-off-by: Woong Park <woong.park@a2sys.ai>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f8e1e47](https://github.com/vllm-project/vllm/commit/f8e1e47a1d49b8d24d25286f0dca758c8e05c767)

- **作者**: Tahsin Tunan
- **时间**: 2026-12-12T04:56:29Z
- **提交信息**: [Rust Frontend] Add TLS certificate hot-reload (`--enable-ssl-refresh`) (#47362)

Signed-off-by: Tahsin Tunan <tahsintunan@gmail.com>
Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a736970](https://github.com/vllm-project/vllm/commit/a7369709cf3944dd2773589baf70780cd4ef430d)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-12T04:37:03Z
- **提交信息**: [Rust Frontend] Export standard process metrics on /metrics (#72792)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f5f31fa](https://github.com/vllm-project/vllm/commit/f5f31fa185807b8d4d1c323e0dac5e8f6bdc299e)

- **作者**: aoshen02
- **时间**: 2026-12-12T03:34:36Z
- **提交信息**: [Doc] Document peer-to-peer weight loading and RL rollout fault tolerance (#73389)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [cf8d445](https://github.com/vllm-project/vllm/commit/cf8d44537c092f159b4fc0bf1303e28692f6ba49)

- **作者**: ziruil
- **时间**: 2026-12-12T03:14:24Z
- **提交信息**: [Bugfix][Transformers] Preserve EAGLE3 auxiliary hidden states (#73681)

Signed-off-by: ziruil <ziruil@nvidia.com>

### [94c3c76](https://github.com/vllm-project/vllm/commit/94c3c763297f977cdec13efc815b65673f7393b7)

- **作者**: Hexiang Wang
- **时间**: 2026-12-12T03:13:34Z
- **提交信息**: [Recipe][ROCm] DeepSeek-V4.1-Flash MI355X AgentX PD disaggregation over Mooncake (main nightly) (#71891)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8498899](https://github.com/vllm-project/vllm/commit/8498899ac1ddb5e1a2910d3e0fbf0c01d6006b13)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-12T02:45:18Z
- **提交信息**: [Bugfix][Parser] Scan JSON-wrapped tool arguments incrementally (#73751)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [f3a9732](https://github.com/vllm-project/vllm/commit/f3a973288b280d5aedb49e4c64b99362139015ba)

- **作者**: Jhao-Ting Chen
- **时间**: 2026-12-12T02:11:54Z
- **提交信息**: [Spec Decode][Mamba] GDN ReplaySSM for Qwen3.5/3.6 speculative decoding (#69180)

Signed-off-by: Jhao-Ting Chen <jhaotingc@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Vadim Gimpelson <156319763+vadiklyutiy@users.noreply.github.com>

### [714ca9c](https://github.com/vllm-project/vllm/commit/714ca9c79ef3312673297693ccda0884bba05492)

- **作者**: Anirudh Ravichandran
- **时间**: 2026-12-12T01:31:47Z
- **提交信息**: [Bugfix][DBO] Plan DSA indexer schedule for the microbatch's DeepGEMM SM count (#60732)

Signed-off-by: Anirudh Ravichandran <ani@primeintellect.ai>
Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>

### [9514440](https://github.com/vllm-project/vllm/commit/9514440d4bf4d21cc298be91c129a650a9f0bb80)

- **作者**: mispa-ms
- **时间**: 2026-12-12T01:09:18Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: follow InferenceX#5466's six-point GB300 set (#73580)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [096b126](https://github.com/vllm-project/vllm/commit/096b1262a8ace90ccd65b7f135e0ebc56d50b812)

- **作者**: yeshihai
- **时间**: 2026-12-12T01:02:45Z
- **提交信息**: [HiSparse][HY4 Flash] Fix fp8_ds_mla KV cache with HiSparse (#71530)

Signed-off-by: yeshihai <71063616+yeshihai@users.noreply.github.com>
Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [211a614](https://github.com/vllm-project/vllm/commit/211a61485c7db7d7463f498d87e467feb79ad530)

- **作者**: Devanshi Jain
- **时间**: 2026-12-12T00:51:30Z
- **提交信息**: [Perf][Attention] Apply the causal sliding window in the V load at head size 256 in Triton unified attention (#69538)

Signed-off-by: Devanshi Jain <devanshijain@meta.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [68ab797](https://github.com/vllm-project/vllm/commit/68ab797148b3636b65fe487dc6a3f09f09e04a04)

- **作者**: yzong-rh
- **时间**: 2026-12-12T00:50:32Z
- **提交信息**: [Feature][Frontend] Support grammar-based and namespaced custom tools in Python Responses API (#73441)

Signed-off-by: Yifan Zong <yzong@redhat.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [3b7abdb](https://github.com/vllm-project/vllm/commit/3b7abdbcb331af6ee541477faf3595fee807f2f1)

- **作者**: Vineeth Sai Varikuntla
- **时间**: 2026-12-12T00:28:16Z
- **提交信息**: [Bugfix] Stop the Granite reasoning marker leaking into streamed reasoning (#50303)

Signed-off-by: Vineeth Sai <vineethsai4444@gmail.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-13
**监控日期**: 2026-12-12
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8344
- **最后更新**: 2026-12-13T09:23:45Z

## 提交统计

- **昨日提交总数**: 21
- **提交者数量**: 8
- **主要提交者**: wangqiankun13, wangyu, lm10-arg

## AI分析总结

# vllm-omni 昨日提交分析（共 21 条）

## 1. 主要更新类型分布

- **CI/构建（约 13 条，62%）**：以 ROCm/AMD 硬件测试矩阵扩展为主，辅以 CUDA 侧测试分组与性能画像调优。
- **Bug 修复（约 6 条，29%）**：涵盖 ROCm 数值精度、流式工具调用、模型加载与 GC 时机等。
- **功能新增（1 条）**：新增 ACE-Music-V1-Flash 模型支持。
- 无独立的文档更新或大规模重构提交。

## 2. 关键变更点与项目方向的关系

- **ROCm 测试矩阵大规模扩张**：大量提交将 Qwen3-Omni、Qwen2.5-Omni、MiniMax-H3、HunyuanImage3、HunyuanVideo-1.5、多模态音频模型（AudeX、YuE2、Chatterbox、Kimi-Audio 等）的分布式/每周用例迁移到 MI300 硬件，并将关键 FlashAttention/AITER/model-executor 作业提升为 Blocking 级别。这直接服务于 README 所述 "easy, fast, and cheap serving" 的目标——通过 AMD 硬件的持续验证扩大部署的硬件覆盖面与性价比选择。
- **多模态模型覆盖面持续增长**：ACE-Music-V1-Flash 的加入延续了 vllm-omni "omni-modality" 的定位，音频/音乐/图像/视频模型生态进一步丰富。
- **正确性与稳定性修复**：如 Kyutai AURA 管线懒加载、Stable Audio 3 的 Hub ID 解析、LingBot World DMD 采样对齐参考实现、图捕获期间暂停 GC、tool_choice="required" 的流式补全修复，均是面向生产可靠性的补齐。

## 3. 对项目的影响与潜在意义

- CI 覆盖的提升降低了 ROCm 回归风险，使社区对 AMD 平台的信心增强，有利于生态多元化。
- Blocking 级别晋升意味着这些作业成为合入门禁，会提高合入门槛但显著减少"合入即坏"的情况。
- 一批小修复累积起来改善了多模态推理在边界条件下的行为一致性。

## 4. 值得关注的技术点

- **ROCm 数值精度问题**：HunyuanImage3 SigLIP2 在 TP 分片非 16 对齐时保持不量化、MiniMax-H3 DiT 保留 eager BF16 舍入——反映出 AMD 上量化/编译路径仍存在精度陷阱，需要按分片对齐条件动态决策。
- **测试分层策略**：将非优先 nightly 用例下沉到 weekly、为 AMD 缺失的 CUDA 用例补 NonBlocking 运行，体现了一套成熟的 CI 成本/覆盖权衡体系。
- **AI 辅助开发痕迹明显**：多条提交带有 Claude 共同署名，说明该项目已高度采用 LLM 辅助的提交流程。

## 5. 基于项目背景的整体评估

这些提交表明 vllm-omni 正处于**硬件生态扩展与质量加固并行**的阶段：功能面相对平稳（仅一个新模型），重心明显转向 ROCm/AMD 的测试完备性与合入门禁硬化。这与项目"为所有人提供廉价全模态服务"的愿景一致——只有在非 NVIDIA 硬件上也有可靠的性能与正确性保障，"cheap" 才能真正兑现。短期内合入速度可能因 Blocking 门禁变严而放缓，但长期将提升发布质量与跨平台可信度。总体而言，这是一批以工程质量和平台覆盖为核心、缺乏突破性功能的务实迭代。

## 详细提交记录

### [212542d](https://github.com/vllm-project/vllm-omni/commit/212542de8f0ca0ca12931f8bd6327ddde1f67dff)

- **作者**: lm10-arg
- **时间**: 2026-12-12T23:49:57Z
- **提交信息**: [CI/Build] Accept a full first encoder batch in the Chatterbox admission test (#12152)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [aedf01e](https://github.com/vllm-project/vllm-omni/commit/aedf01e10d28d216d6bc0a6673e05190d667176d)

- **作者**: lm10-arg
- **时间**: 2026-12-12T23:31:52Z
- **提交信息**: [Bugfix][ROCm] Keep the HunyuanImage3 SigLIP2 tower unquantized when its TP shards are not 16-aligned (#12151)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [4fcab36](https://github.com/vllm-project/vllm-omni/commit/4fcab36c7a4e7d19628e0ec5b612c72dd57593c4)

- **作者**: Dmitry Tokarev
- **时间**: 2026-12-12T21:40:20Z
- **提交信息**: [Bugfix] Load Kyutai AURA's pipeline lazily for the native resolver (#12083)

Signed-off-by: Dmitry Tokarev <dtokarev@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [104efd1](https://github.com/vllm-project/vllm-omni/commit/104efd19e09bf993055140ef9bf40ae80993a2c2)

- **作者**: Yash Jain
- **时间**: 2026-12-12T18:16:07Z
- **提交信息**: [Bugfix] Fix streaming chat completions with tool_choice="required" (#10670)

Signed-off-by: Yash Jain <yashjainjain1704@gmail.com>
Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [752ded4](https://github.com/vllm-project/vllm-omni/commit/752ded4ae648c94932bf781f805e247f657bf342)

- **作者**: lm10-arg
- **时间**: 2026-12-12T16:32:02Z
- **提交信息**: [CI/Build][ROCm] Start Qwen3-Omni Async-Chunk Perf after the no-async perf job (#12110)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [f9fafba](https://github.com/vllm-project/vllm-omni/commit/f9fafba7458ea51e8bafea04ca82ceed541e79d0)

- **作者**: lm10-arg
- **时间**: 2026-12-12T15:32:15Z
- **提交信息**: [CI/Build][ROCm] Promote the R2-01 model-executor and FlashAttention/AITER READY jobs to Blocking (#12128)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [8dc7818](https://github.com/vllm-project/vllm-omni/commit/8dc7818412a14e3040e50574884f9bdab1e45d3c)

- **作者**: lm10-arg
- **时间**: 2026-12-12T14:47:59Z
- **提交信息**: [CI/Build][ROCm] Add NonBlocking MI300 runs for the CUDA perf cases AMD lacks (#12114)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [486ea32](https://github.com/vllm-project/vllm-omni/commit/486ea32b732b278f2d1e0784021185932c34f2e3)

- **作者**: Sy03
- **时间**: 2026-12-12T10:26:36Z
- **提交信息**: [Model] Support ACE-Music-V1-Flash (#12097)

Signed-off-by: Sy03 <1370724210@qq.com>
Signed-off-by: Yueqian Lin <linyueqian@outlook.com>
Co-authored-by: Yueqian Lin <linyueqian@outlook.com>

### [880d496](https://github.com/vllm-project/vllm-omni/commit/880d496881086db261e7ab8c56d158af574bf372)

- **作者**: SACHokstack
- **时间**: 2026-12-12T09:49:22Z
- **提交信息**: [Bugfix] Resolve Stable Audio 3 from its bare Hub ID (#11038)

Signed-off-by: SACHokstack <sach.ab.cr7@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bd7b9d8](https://github.com/vllm-project/vllm-omni/commit/bd7b9d822abb74bca2c407d983368967762521e7)

- **作者**: lm10-arg
- **时间**: 2026-12-12T08:13:06Z
- **提交信息**: [CI/Build][ROCm] Run the Qwen2.5-Omni AutoRound W4A16 4-GPU weekly cases on MI300 (#12112)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [a9cb6d1](https://github.com/vllm-project/vllm-omni/commit/a9cb6d167b104670bdba1372180b7a9b862ca202)

- **作者**: lm10-arg
- **时间**: 2026-12-12T08:01:48Z
- **提交信息**: [CI/Build][ROCm] Run the MiniMax-H3 DLO DP2, Turbo LoRA and latent-upscale cases on MI300 (#12118)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [1e5f44b](https://github.com/vllm-project/vllm-omni/commit/1e5f44bf451667ddbdb52242f8afc1f80a0c82bc)

- **作者**: lm10-arg
- **时间**: 2026-12-12T07:53:24Z
- **提交信息**: [CI/Build][ROCm] Run the HunyuanImage3 TP4 IT2I accuracy, HunyuanVideo-1.5 CPU-offload and Qwen-Image FP8 cases on MI300 (#12117)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [6c83657](https://github.com/vllm-project/vllm-omni/commit/6c836577d0d3d2b9979de20cc17b71f25a4036ef)

- **作者**: wangqiankun13
- **时间**: 2026-12-12T07:47:07Z
- **提交信息**: [CI/Build] Tune the Qwen-Image-2.1-Turbo single-H100 performance profile (#12036)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>

### [9fa8091](https://github.com/vllm-project/vllm-omni/commit/9fa80919bd2c4a7bf3684fbfa9b3197dc8588d1c)

- **作者**: Zhou Taichang
- **时间**: 2026-12-12T05:58:13Z
- **提交信息**: [Bugfix] Align LingBot World DMD sampling with the reference (#10621)

Signed-off-by: tzhouam <tzhouam@connect.ust.hk>

### [9a9a699](https://github.com/vllm-project/vllm-omni/commit/9a9a699dbd57af67fdf3133f2cca4a9ea37a6455)

- **作者**: lm10-arg
- **时间**: 2026-12-12T05:36:29Z
- **提交信息**: [CI/Build][ROCm] Run the weekly AudeX, YuE2, Chatterbox, Kimi-Audio, JoyAI and Nemotron tests on MI300 (#12093)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [1d8737e](https://github.com/vllm-project/vllm-omni/commit/1d8737eb95adcc590fb405b5ce34c0ed666932ac)

- **作者**: lm10-arg
- **时间**: 2026-12-12T04:26:16Z
- **提交信息**: [Bugfix][CI/Build] Restore omni speaker validation after vLLM 0.35 and rerun the AMD weekly cases #11981 skipped (#12101)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [7cc65e2](https://github.com/vllm-project/vllm-omni/commit/7cc65e2683dd2efbf27f36f80a113f017330981d)

- **作者**: lm10-arg
- **时间**: 2026-12-12T03:20:26Z
- **提交信息**: [CI/Build][ROCm] Run the portable 2/4-GPU diffusion distributed tests on MI300 (#12092)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [5f8db70](https://github.com/vllm-project/vllm-omni/commit/5f8db70382d1cf04195a907311cd5bfc96eeb95e)

- **作者**: lm10-arg
- **时间**: 2026-12-12T02:11:14Z
- **提交信息**: [CI/Build] Mark the remaining CUDA-implementation-only GPU tests nvidia_only (#12095)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [2f15bc2](https://github.com/vllm-project/vllm-omni/commit/2f15bc2d0a7dcb4d2f688d7c0b34df992007c0e4)

- **作者**: SACHokstack
- **时间**: 2026-12-12T01:51:29Z
- **提交信息**: [Bugfix] Pause automatic GC during platform graph capture (#11430)

Signed-off-by: SACHokstack <sach.ab.cr7@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9d15d93](https://github.com/vllm-project/vllm-omni/commit/9d15d939ce18387234c1845a37a1efb46c341b0d)

- **作者**: lm10-arg
- **时间**: 2026-12-12T01:46:21Z
- **提交信息**: [Bugfix][ROCm] Keep eager BF16 rounding in compiled MiniMax-H3 DiT blocks (#12096)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [a5001b0](https://github.com/vllm-project/vllm-omni/commit/a5001b0f6a7d0bafe7430fed52e1ebfc4cdd2761)

- **作者**: wangyu
- **时间**: 2026-12-12T01:02:09Z
- **提交信息**: [CI/Build] Move non-priority nightly cases to weekly and regroup Ready diffusion jobs (#11957)

Signed-off-by: wangyu <410167048@qq.com>

---
