# GitHub Stars 合并报告 - 2026-12-04

**合并日期**: 2026-12-05
**监控日期**: 2026-12-04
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


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2326
- **最后更新**: 2026-12-04T22:18:27Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 4
- **主要提交者**: NancyFyong, tianhao shen, Chaitanya Deshpande

## AI分析总结

<tool_call><function=github-mcp__get_commit_history><parameter=owner>ByteDance-Seed</parameter><parameter=repo>VeOmni</parameter><parameter=per_page>10</parameter></function></tool_call>

## 详细提交记录

### [accf805](https://github.com/ByteDance-Seed/VeOmni/commit/accf8058f540fa50425a2a3c26413b91bbdeff8b)

- **作者**: tianhao shen
- **时间**: 2026-12-04T10:02:51Z
- **提交信息**: [ops, model, docs] feat: add Triton FP8 blockwise QAT on ROCm (#1447)

### [964a761](https://github.com/ByteDance-Seed/VeOmni/commit/964a761d372c0e4214c906feab5be59f0684b7e3)

- **作者**: Coach257
- **时间**: 2026-12-04T08:39:46Z
- **提交信息**: [BREAKING][omni, model, docs] refactor: fold SeedOmni accelerated modules into single classes (#1540)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [a3f4a5b](https://github.com/ByteDance-Seed/VeOmni/commit/a3f4a5bbb017ea2782fa746d0d0f765de7a51603)

- **作者**: NancyFyong
- **时间**: 2026-12-04T08:10:46Z
- **提交信息**: [model, data, perf] feat: pack MiniMax H3-Image training (#1490)

### [77da9cf](https://github.com/ByteDance-Seed/VeOmni/commit/77da9cf8ae98170b2a93d28300b2262aa1e512d9)

- **作者**: Chaitanya Deshpande
- **时间**: 2026-12-04T04:43:46Z
- **提交信息**: [data] fix: honor frame_factor_remainder for pre-decoded video inputs (#1542)

### [1920847](https://github.com/ByteDance-Seed/VeOmni/commit/192084701425c5b4082e384cf3861d28bc224080)

- **作者**: Chaitanya Deshpande
- **时间**: 2026-12-04T04:41:53Z
- **提交信息**: [data, model] fix: use sampled video timing for Qwen2.5-VL temporal RoPE (#1541)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3056
- **最后更新**: 2026-12-04T19:23:08Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2354
- **最后更新**: 2026-12-04T11:31:37Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7063
- **最后更新**: 2026-12-04T21:38:32Z

## 提交统计

- **昨日提交总数**: 28
- **提交者数量**: 20
- **主要提交者**: Jimmy Zhou, eigen, Dundy Pasupuleti

## AI分析总结

## FlashInfer 昨日提交分析总结

### 一、主要更新类型
- **性能优化**：MoE 激活打包暂存融合、NVFP4 行扩展内核、SM103 双 rank allreduce 融合、SM107 FP8 MLA 提速、Gated Delta Product MTP 增加 lower_bound。
- **功能新增**：softcap 采样 fused 内核、specialized allreduce 后端、MXFP8 MoE 支持 `do_finalize=false`、fused FP8 paged-MQA top-k 稀疏 prefill indexer、SM103 融合 mHC PRE、SM90 全 fp8 分页 MLA decode、DeepSeek 几何 ragged MLA prefill LSE 后端、Rubin MTP MLA 新增 DCP 掩码与 BF16 输出。
- **Bug 修复**：import 时不再初始化 CUDA、对称内存测试隔离、MoE token bucket 越界、KDA 状态投影竞态、MPS 下越界写、TRTLLM MoE 竞态、MoE scale-factor 步长错误、CUDA 捕获设备检查、NCCL 绑定、fp16 softmax NaN、过时测试门控。
- **CI/工程**：v0.7.7 发布文档修复、Docker CUDA 13.5 镜像、EP 测试按 CUDA 版本守卫、ARM64 修复、FA3 编译提速约 52%。

### 二、关键变更与项目方向
新功能普遍采用统一的 `backend=("auto","specialized",...)` 路由设计：`auto` 仅做严格白名单选择、不携带行为，显式指定后端不会被静默替换，旧接口完全保持原样。这延续了"通用前端 + 严格准入的专用内核"架构路线，把专用加速与通用兼容收敛到同一 API 下。硬件覆盖上，GB300/SM103、Rubin/SM107 与 H100/SM90 的专用内核持续铺开，服务 mHC、GLM、DeepSeek/Kimi 类模型的 MLA、MTP、稀疏注意力等关键算子。同时系统性修复多流、MPS、CUDA graph capture 等生产并发场景下的正确性问题。

### 三、对项目的影响
量化与 MoE 路径优化使 staging 时间降低 50% 以上（如 6.00→2.63 µs）；全 fp8 MLA decode 相对 0.7.4 实测 5.81x 加速；softcap 采样与 mHC 融合内核显著优于多内核方案，且免去调用方手工组合 GEMM 与归约。import 时 CUDA 初始化修复解决 #4889，大幅改善与 vLLM 等框架的集成体验。多个竞态与越界修复消除了静默错误结果的风险，测试隔离与架构门控测试提升了多架构 CI 的稳定性。

### 四、值得关注的技术点
- **惰性初始化范式**：以 NVML 替代 torch 查询设备架构，避开 `cuInit`。
- **CuTe DSL 并发深度**：KDA 修复中对 mbarrier 相位编号与死锁不可能性的论证；`%nsmid` 探针解决 MPS 下 SM id 越界。
- **微架构级优化**：SMEM 化 P 矩阵与标量 LDTM.STAT 打破 softmax→PV→QK 串行，指令数 489→399；NVFP4 行扩展用 `uint4` 协同拷贝与 shared memory 共享专家查找。
- **DCP 掩码设计**：复用 `block_split_kvs` 槽位传递全局 KV 长度，按因果上界生成掩码并保证为原生情形超集；附 FP8 与 BF16 合并的量化误差对比。
- **确定性契约**：稀疏 indexer 承诺 bitwise 确定性，tie-break 规则明确。
- **严谨基准文化**：CUPTI 设备视角、跨进程中位数测量支撑所有性能声明。

### 五、整体影响
这些提交体现三条主线：向 Rubin/Blackwell/GB300 快速适配、在量化 MoE 与通信融合路径上持续压榨性能、改善主流推理框架的集成与工程质量。FlashInfer 正从单卡内核库演进为支持分布式解码的生产级推理加速基础设施，巩固其在高性能 GPU 推理内核领域对标 Triton/TensorRT-LLM 生态的竞争力，并支撑 v0.7.7 发布节奏。

## 详细提交记录

### [1f83a4d](https://github.com/flashinfer-ai/flashinfer/commit/1f83a4dd804c501152d41cda23b69e37322ccc36)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-04T23:56:04Z
- **提交信息**: perf(moe_ep): fuse packed MegaMoE input staging (#10154)

<!-- .github/pull_request_template.md -->

## 📌 Description

Stage packed activations, scales, and routes in one launch on Rubin and
Blackwell. The kernel writes scale padding, masks unused routing rows,
and handles EPLB mapping and load recording when enabled. Unsupported
layouts use the existing copy path. Physical routes can also use it when
capture reaches an unwarmed stager.

Earlier Rubin comparison with prequantized MXFP8 activations and MXFP4
weights (H5120, I2304, top-k 6, capacity 456). Both paths use the same
EPLB map with load recording on. Staging was timed on one GPU with the
last two rows masked. The routed forward includes communication and
combine on EP4. Times are CUDA graph medians in µs.

| Rows/rank | Staging before → after | Routed forward before → after |
| ---: | ---: | ---: |
| 6 | 6.00 → 2.63 | 114.64 → 110.98 |
| 192 | 6.84 → 2.95 | 256.77 → 252.12 |

## 🔍 Related Issues

Follows #10024.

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

- [x] Tests have been added or updated as needed.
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
tests/moe_ep/test_provider_package.py`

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
  `nvidia-cutlass-dsl[cu13]`; `nvshmem4py-cu13` for multirank tests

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
* Added packed-input staging for supported MoE workloads, with fallback
behavior when fused staging is unavailable.
* Expanded logical EPLB routing support, including route mapping and
masked-route handling.
* **Documentation**
* Clarified that logical EPLB requires finalized output, fixed
configuration settings, fused staging, and batch invariance disabled.
* Added warmup guidance for each staging path, including using a
nonempty batch and disabling recording during warmup.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [daec24a](https://github.com/flashinfer-ai/flashinfer/commit/daec24ace4c6709a4dc08bc166e17570e8ca4d7c)

- **作者**: Alberto Massidda
- **时间**: 2026-12-04T22:27:33Z
- **提交信息**: fix: avoid initializing CUDA at import time (continues #4901) (#10066)

Continuation of #4901 by @aeichler-ac, which has had no activity for
about two months and conflicts with `main`. Fixes #4889.

## What this does

`import flashinfer` must not initialize the CUDA driver: a process that
has called `cuInit` cannot use CUDA in a `fork()`ed child, so frameworks
that fork workers after importing FlashInfer (vLLM falls back to spawn,
paying a full re-import per worker) break or slow down.

1. **#4901's two commits, rebased onto current `main`** (authorship
kept): NVML instead of `torch.cuda.get_device_capability` in
`CompilationContext`, the KDA arch gate and `is_cuda_tile_available`
before CUDA init; CUDA-visible devices resolved by NVML identity; lazy
`make_bmm_bf16_tune_cache` export from `flashinfer.gemm`. The GDN change
from the first commit is no longer needed on `main` and is dropped.
2. **Sites #4901 did not cover:** the sm12x MoE modules build their
`TACTICS` tables at import. On sm12x each entry instantiates a kernel
config to check `is_constructible`, and the config asks CuTe DSL for the
shared-memory capacity, which resolves the target arch through `cuInit`.
The nine tables that do this are now built on first use
(`functools.cache`); a module-level `__getattr__` keeps `module.TACTICS`
working for tests and benchmarks. The three pure tables (`*_gemm.py`)
are unchanged.
3. **The open review points on #4901:**
- UUID prefixes in `CUDA_VISIBLE_DEVICES` (accepted by CUDA and torch,
rejected by `nvmlDeviceGetHandleByUUID`) are matched against the
enumerated NVML UUIDs, exactly one match, like torch's
`_transform_uuid_to_ordinals`. `MIG-` entries still use
`nvmlDeviceGetHandleByUUID`.
- A missing `pynvml` or a failing NVML falls back to the torch query
instead of escaping `import flashinfer`.
   - The stray `functools` import in `gdn_decode_bf16_state.py` is gone.
- `is_cuda_tile_available` returns `False` for a device index outside
the visible set instead of raising.

## Tests

New `tests/infra/test_import_no_cuda_init.py`:
- imports `flashinfer`, `flashinfer.comm`, `flashinfer.fused_moe` and
`flashinfer.gemm` in a subprocess, asserts `torch.cuda.is_initialized()`
is still `False`, forks, and runs a CUDA op in the child. It fails on
current `main` and passes with this PR (RTX 4090, torch from the vLLM
env).
- unit tests for the `CUDA_VISIBLE_DEVICES` mapping with a fake `pynvml`
(reorder, unique UUID prefix, ambiguous prefix, invalid entry, MIG) and
for the NVML fallback.

The subprocess test sets `PYTORCH_NVML_BASED_CUDA_CHECK=1`: `tvm_ffi`
calls `torch.cuda.is_available()` at import, which initializes the
driver unless torch uses its NVML-based check. vLLM already sets that
variable (`vllm/env_override.py`).

Also checked on DGX Spark (GB10, sm_121a) inside
`vllm/vllm-openai:v0.34.0`: with `main` the forked child fails, with
this branch it runs CUDA and `torch.cuda.is_initialized()` stays `False`
after the imports; every `TACTICS` table has the same number of entries
as on `main`.

Also checked by hand on an RTX 4090: `CUDA_VISIBLE_DEVICES=<12-char UUID
prefix>` resolves to the right capability before CUDA init, and
`dsl_targets_sm12x()`, `get_visible_device_capabilities()` and
`is_cuda_tile_available()` return the same values before and after CUDA
init. `pre-commit` passes on all changed files.

Downstream motivation: vLLM weight-snapshot restarts
(vllm-project/vllm#68495) are bounded by process start; on DGX Spark,
letting vLLM fork instead of spawn saved about 12 s per restart on an
older vLLM image and about 1 s on current vLLM main at TP=1, where the
spawned worker re-imports less.

🤖 Generated with [Claude Code](https://claude.com/claude-code)



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **Performance & Compatibility**
- CUDA capability checks can avoid initializing CUDA during imports,
supporting applications that import FlashInfer before using CUDA.
- Kernel tuning options are now prepared only when first needed,
reducing import-time work.
- GPU detection follows visible device selections, including UUID-based
selections, and falls back to alternate capability checks when needed.
- CUDA tile availability checks handle device selections that are out of
range without raising an error.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Alberto Massidda <amassidda@nvidia.com>
Co-authored-by: Aaron Eichler <319454444+aeichler-ac@users.noreply.github.com>
Co-authored-by: Alberto Massidda <amassidda@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [46e155d](https://github.com/flashinfer-ai/flashinfer/commit/46e155d1730f4d3ee3f03a49d9385e499fb63b90)

- **作者**: kangbintNV
- **时间**: 2026-12-04T21:10:35Z
- **提交信息**: docs: fix release-v0.7.7 doc check regressions (#10389)

Fixes the 3 new doc-check findings reported for `v0.7.7rc1`.

Changes:
- add the missing `prims_ts_fp4_block_scale_moe_routing_tile_n` API
entry to `docs/api/fused_moe.rst`
- add explicit `Parameters` sections to `RdmaMoeAlltoAll.dispatch`
- add explicit `Parameters` sections to `RdmaMoeAlltoAll.combine`

Validation:
- branch is based on current upstream `release-v0.7.7`
- diff contains only the two intended files


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Documentation**
  * Expanded the API reference with an additional utility function.
* Clarified input requirements and behavior for distributed dispatch and
combine operations, expert routing, and gated delta rule decoding.
* Updated guidance on decode backends, CUDA graph plan constraints,
sampling outputs, cache operations, and backend-specific hardware and
version requirements.
* Refined the autotuning behavior matrix to label the `tune_mode=False`,
`cache=None` case as “No-op.”

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [297f2c3](https://github.com/flashinfer-ai/flashinfer/commit/297f2c3a198208e923f8095a9df68ea9617f0f91)

- **作者**: Adrian
- **时间**: 2026-12-04T20:17:57Z
- **提交信息**: fix: isolate symmetric memory namespaces in communication tests (#10341)

<!-- .github/pull_request_template.md -->

## 📌 Description

Communication tests recreate WORLD on the same `tcp://` port.
Symmetric-memory registrations can retain the multi-tenant store after
teardown, so reusing a process-group name can expose a later workspace
to stale rendezvous records.

Preserve the process-group counter in `cleanup_torch_distributed`, where
all test ranks participate. This keeps test group names unique across
re-initialization without changing library import behavior or extending
the existing legacy PyTorch compatibility patch.

CPU regressions verify stale-store isolation and consistent counters
after subgroup-only allocations. They use `mp.spawn` to isolate legacy
registrations. The GPU test exercises workspace recreation at 64 → 256 →
64 tokens, but has not been run locally or demonstrated to fail before
this fix.

## 🔍 Related Issues

No linked issue.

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

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/comm/test_torch_symmetric_memory.py
tests/comm/test_allreduce_unified_api.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: CPU tests need no GPU; GPU regression requires at
least two NVLink-connected CUDA GPUs, one MPI rank per GPU.
- CUDA Toolkit: A CUDA-enabled PyTorch installation supported by the
existing allreduce test; CPU tests need no CUDA.
- Environment variables: None; the GPU test sets and restores its
Confidential Computing override itself.
- Optional packages that must be installed for the tests to run rather
than skip:
`mpi4py` and an MPI launcher for the GPU test; Gloo-enabled PyTorch for
the CPU tests. Include PyTorch 2.11+ coverage for the changed
compatibility path.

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

Validation:

- CPU regressions: 2 passed on each of PyTorch 2.10.0 and 2.14.1+cpu.
The stale-store regression fails without the test-helper fix.
- Changed-file pre-commit checks, including mypy, Ruff and the guardword
scan, passed. Full-tree pre-commit was not run.
- GPU regression has not been run locally; no GPU is available. No claim
that it fails on main on GPU CI lanes.

Implementation and tests developed with Codex.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded coverage for distributed communication across process-group
teardown and recreation, including subgroup allocation behavior and safe
cleanup.
* Added validation of TRT-LLM multicast-free AllReduce with Confidential
Compute across multiple sequence lengths, including cache cleanup after
execution.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [067d584](https://github.com/flashinfer-ai/flashinfer/commit/067d584e908c408b154aad0c473e43ecde73c205)

- **作者**: Jhao-Ting Chen
- **时间**: 2026-12-04T19:37:34Z
- **提交信息**: feat(sampling): softcap_sampling_from_logits, fused CuTe-DSL kernels for SM90/SM100/SM103 (#9997)

## 📌 Description

Adds `flashinfer.softcap_sampling_from_logits`, fused CuTe-DSL kernels
for the sampler tail of a diffusion-LM decode step (DiffusionGemma,
vocabulary 262144).

For each row of BF16 `[R, V]` logits, with `x = tanh(logits / softcap) *
softcap` and a per-group temperature `t`, it returns `argmax`, a
Gumbel-max `sample`, and the `entropy` and BF16 `probs` of `softmax(x /
t)`. The noise is Philox4x32-10, equal to `tl.philox(seed, (r*V + c) >>
2, 0, 0, 0)`, so a Triton kernel draws the same samples. `seed` may be a
1-D int64 device tensor, for CUDA-graph replay. All three outputs use `1
/ max(t, 1e-10)`, so `t == 0` (greedy) gives the argmax as the sample
and the limit distribution over the maxima as `probs` and `entropy`.

There is no fallback and no top-k / top-p. `@backend_requirement` raises
outside SM90 / SM100 / SM103, vocabulary 262144, ≤ 65535 rows, softcap
in `[2^-16, 64]`, or without nvidia-cutlass-dsl. Tested on H200, B200
and B300. SM12x is excluded (99 KB shared memory per CTA).

**Performance vs vLLM.** Baseline: vLLM upstream's DiffusionGemma Triton
kernels (`_softcap_kernel` + `_row_stats_kernel` in
`vllm/model_executor/models/diffusion_gemma_sampler.py`, main
`991a027aeb`), launched as vLLM launches them. Rows are requests × 256
canvas positions, softcap 30, outputs preallocated. Each time is the
median of 3 separate runs of `bench_gpu_time` (CUDA events, cold L2) on
one GPU; CUDA 13.4, PyTorch 2.15, nvidia-cutlass-dsl 4.9.0. The
temperature is drawn per request from U(0.4, 0.8), or is the same for
every request (t = 0.1, and t = 0 for greedy decoding). Below 0.25 a
third kernel recomputes the entropy in one more pass over the logits. At
every temperature the two agree on every argmax, entropy to within 3e-4,
and probabilities to within 1 BF16 ulp (subnormal probabilities, which
these kernels flush to zero, count as zero).

H200 (SM90)

| rows | vLLM Triton (ms) | CuTe-DSL (ms) | speedup | CuTe-DSL, t = 0.1
(ms) | CuTe-DSL, t = 0 (ms) |
|---:|---:|---:|---:|---:|---:|
| 256 | 0.635 | 0.122 | 5.19x | 0.188 | 0.188 |
| 512 | 1.221 | 0.242 | 5.05x | 0.361 | 0.361 |
| 1024 | 2.389 | 0.477 | 5.00x | 0.710 | 0.705 |
| 1536 | 3.554 | 0.722 | 4.93x | 1.074 | 1.046 |
| 4096 | 9.322 | 1.924 | 4.85x | 2.844 | 2.792 |

B200 (SM100)

| rows | vLLM Triton (ms) | CuTe-DSL (ms) | speedup | CuTe-DSL, t = 0.1
(ms) | CuTe-DSL, t = 0 (ms) |
|---:|---:|---:|---:|---:|---:|
| 256 | 0.654 | 0.118 | 5.56x | 0.175 | 0.175 |
| 512 | 1.263 | 0.216 | 5.84x | 0.333 | 0.333 |
| 1024 | 2.223 | 0.415 | 5.36x | 0.618 | 0.617 |
| 1536 | 3.391 | 0.613 | 5.53x | 0.932 | 0.931 |
| 4096 | 8.573 | 1.596 | 5.37x | 2.403 | 2.402 |

B300 (SM103)

| rows | vLLM Triton (ms) | CuTe-DSL (ms) | speedup | CuTe-DSL, t = 0.1
(ms) | CuTe-DSL, t = 0 (ms) |
|---:|---:|---:|---:|---:|---:|
| 256 | 0.629 | 0.111 | 5.64x | 0.155 | 0.155 |
| 512 | 1.212 | 0.206 | 5.89x | 0.292 | 0.292 |
| 1024 | 2.131 | 0.396 | 5.38x | 0.543 | 0.542 |
| 1536 | 3.254 | 0.587 | 5.55x | 0.814 | 0.813 |
| 4096 | 8.229 | 1.529 | 5.38x | 2.100 | 2.100 |

**End to end in vLLM.** Setup:

- vLLM nightly `1b7ddf0ef` (2026-12-02; PyTorch 2.14, CUDA 13.0,
nvidia-cutlass-dsl 4.8.0) with this branch installed, serving
DiffusionGemma-26B-A4B-it on one GPU.
- Serving config: TP1, ≤ 8 requests, 16448-token budget, 256-position
canvas, ≤ 24 denoising steps, thinking on, Triton attention, CUDA
graphs.
- H200 serves the BF16 checkpoint. B200 serves the NVFP4 checkpoint
(NVFP4 experts, BF16 KV cache).

Three sampler tails, served in turn on the same GPU with locked clocks:

- **vLLM**: the nightly as shipped (its Triton kernels).
- **Triton + Philox**: the vLLM integration with
`VLLM_USE_FLASHINFER_SAMPLER=0`, i.e. vLLM's Triton kernels drawing this
PR's Philox noise.
- **FlashInfer**: the vLLM integration calling
`softcap_sampling_from_logits`.

Load: aiperf over SPEED-Bench 2k low-entropy prompts, 512 requests per
concurrency, output capped at 2000 tokens with EOS honored. Output
tokens/s:

H200, BF16

| concurrency | vLLM | Triton + Philox | FlashInfer | vs vLLM | vs
Triton + Philox |
|---:|---:|---:|---:|---:|---:|
| 1 | 989.7 | 997.1 | 1007.5 | 1.02x | 1.01x |
| 2 | 1222.1 | 1256.8 | 1269.7 | 1.04x | 1.01x |
| 4 | 1519.8 | 1541.2 | 1597.1 | 1.05x | 1.04x |
| 8 | 1753.4 | 1766.4 | 1833.2 | 1.05x | 1.04x |

B200, NVFP4

| concurrency | vLLM | Triton + Philox | FlashInfer | vs vLLM | vs
Triton + Philox |
|---:|---:|---:|---:|---:|---:|
| 1 | 1836.9 | 1850.1 | 1856.0 | 1.01x | 1.00x |
| 2 | 2254.7 | 2388.7 | 2506.0 | 1.11x | 1.05x |
| 4 | 2734.0 | 2860.1 | 2968.3 | 1.09x | 1.04x |
| 8 | 2908.6 | 3023.5 | 3202.5 | 1.10x | 1.06x |

At each concurrency, committed tokens per denoising step agree across
the three within 0.3 (17.3–18.1). The gain therefore comes from shorter
steps.

Accuracy uses the same build. Requests carry no top-k / top-p, so every
step runs the fused tail.

| GPU, checkpoint | sampler tail | GSM8K 5-shot (flexible / strict) |
GPQA-diamond |
|---|---|---:|---:|
| H200, BF16 | vLLM | 95.98 / 96.06 | 69.41 |
| H200, BF16 | FlashInfer | 96.06 / 96.13 | 68.78 |
| B200, NVFP4 | vLLM | 96.13 / 96.21 | 69.57 |
| B200, NVFP4 | FlashInfer | 96.06 / 96.13 | 68.50 |

- GSM8K: lm-eval chat completions, 5-shot multiturn, up to 8192 tokens,
on the throughput servers.
- GPQA-diamond: NeMo Evaluator `ns_gpqa` with the Artificial Analysis
prompt (`mcq-4choices`), 16 samples per question, top_p 1.0, and output
uncapped up to the 262144-token context. The model card reports 69.4
(BF16) and 68.6 (NVFP4).
- The GPQA servers use the model's generation config (48 denoising
steps), with Triton attention on B200 and FlashAttention on H200.
- FlashInfer − vLLM, paired by question: −0.63 ± 0.76 points on H200 and
−1.07 ± 0.75 points on B200 (standard error over the 198 questions).
- A few questions draw very long generations in both arms (on B200, 36
of 3168 samples per arm pass 20k tokens). Samples still generating when
an allocation's time ran out count as no answer: 3 FlashInfer and 0 vLLM
samples on B200, none on H200. Requests in flight when a run was
restarted were sent again.

B300 is covered by the unit tests and the kernel table; it was not
served end to end.

The kernels live in `flashinfer/cute_dsl/softcap_sampling/`; the design
and numerics are in its README.

## 🔍 Related Issues

The vLLM DiffusionGemma integration follows separately.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] `pre-commit run --files <changed files>` passes.

## 🧪 Tests

- [x] `tests/utils/test_sampling_softcap.py`: 20 passed on H200, B200
and B300, against an FP32 PyTorch reference. Covers row counts,
temperature groups, ties, `t = 0`, the softcap range, tensor seeds,
repeated launches, CUDA-graph replay (including two graphs captured on
one stream and replayed in either order between eager calls) and
unsupported inputs.
- [x] `tests/trace/`: the `softcap_sampling_from_logits` TraceTemplate,
with both seed forms.

Suggested CI test targets: `tests/utils/test_sampling_softcap.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM90, SM100 or SM103
- CUDA Toolkit: any
- Environment variables: none
- Optional packages: nvidia-cutlass-dsl>=4.8.0

## Reviewer Notes

- Workspace release, at the end of `_rowstats_kernel`: the last CTA,
found through an `acq_rel` counter, zeroes the records, so every launch
leaves its workspace ready for the next with no host epoch.
- Workspace ownership: eager calls on one stream share that stream's
zero-initialized workspace (`_get_stream_cache_buf`). Each call captured
in a CUDA graph gets its own workspace from the graph's pool, re-zeroed
by a captured memset on every replay (as `flashinfer.topk` does), so
graphs may replay in any order or on different streams.
- A first call made during CUDA-graph capture raises instead of
compiling.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added `softcap_sampling_from_logits`, which returns the most likely
token, a sampled token, entropy, and probabilities. It supports
configurable temperature, softcap, and seed inputs on supported GPUs.

* **Documentation**
* Documented the API, supported inputs and outputs, and usage examples.

* **Tests**
* Added coverage for sampling results, repeatability, CUDA graph replay,
and invalid inputs.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Jhao-Ting Chen <jhaotingc@nvidia.com>

### [139beff](https://github.com/flashinfer-ai/flashinfer/commit/139beffed7dca2631f4710abad488073937bee06)

- **作者**: feih-nv
- **时间**: 2026-12-04T19:30:40Z
- **提交信息**: perf(moe): widen pre-quantized NVFP4 CUTLASS MoE row expansion (#10373)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add a dedicated `expandPrequantizedFp4RowsKernel` and
`expandPrequantizedFp4RowsKernelLauncher` in
`csrc/fused_moe/cutlass_backend/cutlass_fused_moe_kernels.cuh` for
pre-quantized NVFP4 CUTLASS MoE inputs (`InputType == Fp4Type`),
replacing the generic `expandInputRowsKernel` path for pre-quantized
NVFP4.

Previously, pre-quantized NVFP4 row expansion ran through
`expandInputRowsKernel`, which moved only 4 bytes (`uint32_t`, 8 FP4
values) per thread, copied scale factors 1 byte at a time via `writeSF`,
and repeated the expert binary search across all 256 threads for every
row.

Changes:
- Add `expandPrequantizedFp4RowsKernel`
(`csrc/fused_moe/cutlass_backend/cutlass_fused_moe_kernels.cuh`):
- Each CTA processes a contiguous run of permuted rows in steps of up to
256 rows (`EXPAND_THREADS_PER_BLOCK`), looking up each row's
`source_row`, `expert`, and scale-factor offsets once (one thread per
row) and sharing them via shared memory.
- Copies FP4 data in 16-byte `uint4` (32-element) vectors coalesced
across consecutive threads.
- Copies scale factors in 4-byte `uint32_t` K-groups (`kSfsPerGroup =
4`, contiguous inside each 128×4 swizzled atom), with byte-level
fallback for unaligned `LINEAR` input SF rows or partial tail groups
(`hidden_size % 64 != 0`), and zero-fills K-padding scale factors.
- Preserves FlashInfer's intentional omission of N-dim SF padding (see
`test_moe_nvfp4_ndim_padding_safety`).
- Add `expandPrequantizedFp4RowsKernelLauncher` with host-side
validation (`hidden_size % 32 == 0`, 16-byte alignment for input/output
rows, 4-byte alignment for scale-factor buffers, and rejecting
per-expert FC1 activation scales when `num_experts_per_node > 1`),
occupancy-matched grid sizing via
`cudaOccupancyMaxActiveBlocksPerMultiprocessor`, and PDL support via
`enable_pdl`.
- Route `InputType == Fp4Type` in `CutlassMoeFCRunner::runMoe` to
`expandPrequantizedFp4RowsKernelLauncher` and guard
`expandInputRowsKernel` / `expandInputRowsKernelLauncher` with
`static_assert(!std::is_same_v<InputActivationsType, Fp4Type>, ...)`.
- Add unit tests in `tests/moe/test_trtllm_cutlass_fused_moe.py`
covering skewed routing and multi-step CTAs (`swizzled` & `linear` SF),
partial SF groups with empty experts (`hidden_size=96`), per-expert FC1
activation scale handling (`1` vs `2` experts), and misaligned row /
scale-factor error checks.

### Performance (NVIDIA B200, SM100, BF16 output, pre-quantized NVFP4
input)

Measured with `torch.profiler` CUDA kernel activity (20 timed iterations
after 10 warmup iterations, with 256 MiB L2 cache flush between
iterations); outputs verified bitwise equal between baseline
(`c4aa489180`) and this PR on every case:

| Shape (`T, H, I, E, top_k, sf`) | Expand kernel before (us) | Expand
kernel after (us) | Expand speedup | Whole MoE GPU before (us) | Whole
MoE GPU after (us) | Whole MoE speedup |
|---|---:|---:|---:|---:|---:|---:|
| `T=128, H=2816, I=704, E=128, K=8, swizzled` | 7.79 | 6.18 | 1.26x
(+26.1%) | 204.87 | 193.47 | 1.06x (+5.9%) |
| `T=1024, H=2816, I=704, E=128, K=8, swizzled` | 40.12 | 9.88 | 4.06x
(+306.1%) | 266.93 | 234.90 | 1.14x (+13.6%) |
| `T=4096, H=2816, I=704, E=128, K=8, swizzled` | 145.28 | 21.22 | 6.85x
(+584.6%) | 708.79 | 583.47 | 1.21x (+21.5%) |
| `T=4096, H=2816, I=704, E=128, K=8, linear` | 143.80 | 19.44 | 7.40x
(+639.7%) | 706.24 | 583.42 | 1.21x (+21.1%) |
| `T=8192, H=2816, I=704, E=128, K=8, swizzled` | 288.97 | 36.86 | 7.84x
(+684.0%) | 1272.98 | 1008.06 | 1.26x (+26.3%) |
| `T=32, H=7168, I=2048, E=256, K=8, swizzled` | 7.78 | 6.48 | 1.20x
(+20.1%) | 1368.73 | 1257.21 | 1.09x (+8.9%) |
| `T=1024, H=7168, I=2048, E=256, K=8, swizzled` | 76.89 | 29.64 | 2.59x
(+159.4%) | 2084.86\* | 2007.02\* | 1.04x (+3.9%)\* |
| `T=4096, H=7168, I=2048, E=256, K=8, swizzled` | 311.74 | 76.93 |
4.05x (+305.2%) | 3591.94 | 3549.19 | 1.01x (+1.2%) |
| `T=4096, H=7168, I=2048, E=256, K=8, linear` | 300.31 | 70.36 | 4.27x
(+326.8%) | 3766.78\* | 3613.20\* | 1.04x (+4.3%)\* |

(\*Median CUDA event timing over 30 iterations with L2 flush.)

## 🔍 Related Issues

Ports `expandPrequantizedFp4RowsKernel` from upstream TensorRT-LLM
NVIDIA/TensorRT-LLM#22602 (commit
[`9677892073e9`](https://github.com/NVIDIA/TensorRT-LLM/commit/9677892073e9499c1c349f10306f657df2458ded)),
adapted to FlashInfer's `Fp4Type`,
`QuantizationSFLayout::SWIZZLED_128x4`, `enable_pdl`, and omitted N-dim
SF padding.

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

Verified locally on B200 (SM100):
- `pytest -v tests/moe/test_trtllm_cutlass_fused_moe.py -k "nvfp4"` —
**87 passed** (existing suite).
- `pytest -v tests/moe/test_trtllm_cutlass_fused_moe.py -k
"test_moe_nvfp4_prequantized or test_moe_nvfp4_unswizzled_input_sf or
test_moe_mxfp8_mxfp8_unswizzled_input_sf"` — **19 passed** (including
all 13 new pre-quantized NVFP4 tests).


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added support for pre-quantized NVFP4 inputs in fused MoE operations,
including swizzled and linear scale-factor layouts.
* Improved handling of uneven routing, empty experts, partial
scale-factor groups, and multi-step processing.
* Added validation for scaling configurations, dimensions, and pointer
alignment, with clear errors for invalid inputs.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [9c0b105](https://github.com/flashinfer-ai/flashinfer/commit/9c0b105003992cd7d323fde61c10971fd6f86b53)

- **作者**: nv-yunzheq
- **时间**: 2026-12-04T17:48:31Z
- **提交信息**: Add specialized two-rank SM103 allreduce fusion (#9736)

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR adds a `"specialized"` backend to the unified `allreduce_fusion`
surface and puts one kernel in it: a two-rank all-reduce + residual add
+ RMSNorm (`kARResidualRMSNorm`) for compute capability 10.3 (GB300).
`backend="auto"` builds it first when the workspace fits the kernel. The
served case is MiniMax-M3-NVFP4 prefill on vLLM at tensor parallel 2 on
one GB300 tray. There, this call runs 120 times per prefill forward
(hidden 6144, bf16, 513..5461 tokens), and the stock kernels move the
data at about half the NVLink rate.

The kernel is one persistent launch, one 768-thread CTA per co-resident
slot, with the grid agreed across the ranks:
- Each rank pushes its partial rows into the peer's receive slot. The
link format is lossless packed when a 256-element segment's exponents
fit a narrow window, and raw bf16 otherwise.
- Consumers poll their own slot for a Lamport sentinel, then add the two
partials, add the residual, and apply RMSNorm with the TRT-LLM
`fp32_acc` rounding.
- Rows are staged in shared memory before any output is written, so
`residual_out` / `norm_out` may alias the inputs.
- `griddepcontrol.wait` runs first and dependents are never triggered
early, so PDL is safe.
- There is no per-call host state, so the kernel is CUDA-graph safe.

**Scope:**

- **API:**
- `create_allreduce_fusion_workspace(backend="specialized")` returns a
`SpecializedAllReduceFusionWorkspace`.
- `backend="auto"` returns that workspace first when the creation-time
envelope holds, and otherwise returns exactly the stock workspace it
built before.
    - `allreduce_fusion` itself is unchanged.
- **Creation-time envelope:**
- A static part, read only from arguments every rank passes identically,
so no collective runs outside it: world size 2, hidden 6144, bf16,
symmetric device memory (no Confidential Computing), and `max_token_num`
>= 513.
- Then one collective vote of the ranks: compute capability 10.3 on
every rank, one node, the JIT module built, enough free memory, and the
kill switch unset.
- On a veto, `auto` keeps its stock workspace. An explicit
`"specialized"` raises `ValueError`.
- **Per-call guard** (rank-symmetric):
- `pattern=kARResidualRMSNorm` with `fp32_acc=True` and `weight_bias` in
the allowlist (1.0);
    - 513 <= tokens <= min(5461, workspace capacity), checked first;
- contiguous bf16 `[tokens, 6144]` tensors on the workspace's device.
- **Fallback:**
- Every other call on the workspace runs its fallback with the same
arguments. The fallback is a workspace of the stock backend `auto` would
otherwise pick: `mnnvl` when every rank has NVLink multicast, else
`trtllm`.
- So a call outside the envelope runs exactly what `auto` ran before.
- `workspace.fallback_backend` names it. Per-call options that depend on
the backend (`use_oneshot`, `layout_code`) should follow it.
- Memory cost: the kernel's peer-mapped region adds 136.3 MB per rank on
top of the fallback. On GB300 with `max_token_num` 5461, `auto` goes
from 536.9 MB (mnnvl) to 673.2 MB.
- **Kill switch:** `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1`, read at
workspace creation and on every call. Set it identically on every rank.
- At creation, `auto` then builds its stock workspace, and an explicit
`"specialized"` builds a workspace whose calls all run the fallback.
    - Per call, every call runs the fallback.
- **Unchanged:** the legacy `trtllm_allreduce_fusion` and
`backend="trtllm"` / `"mnnvl"` workspaces never run the kernel.
Checkpoint prepare/restore and destroy cover both the kernel's region
and the fallback workspace.
- **Migration for callers that force `trtllm`** (e.g. vLLM with
`VLLM_FLASHINFER_ALLREDUCE_BACKEND=trtllm`):
- Such a workspace no longer runs the kernel. Use
`backend="specialized"` or `"auto"`.
- Calls outside the envelope then run `auto`'s stock pick (MNNVL on
NVLink-multicast nodes) instead of TRT-LLM. Measured per call on GB300
for this configuration:
- MNNVL is slower than TRT-LLM at most sizes in 24..152 and 248..512
tokens, by up to 2.3 us (15%).
        - MNNVL is faster at 4..16 and 160..240 tokens, by up to 0.8 us.
- vLLM 0.27 accepts only `auto` / `trtllm` / `mnnvl` for that variable
and resolves its own `auto` to `mnnvl`. Selecting this backend from vLLM
therefore needs a vLLM change, which is not part of this PR.
- **Not covered:**
- Only compute capability 10.3. On other architectures `auto` builds its
stock workspace and an explicit `"specialized"` raises.
- Only world size 2 on one node, hidden 6144, bf16, pattern 1
(`kARResidualRMSNorm`) with `fp32_acc=True` and `weight_bias=1.0`.
- Every other pattern, dtype, shape and token count runs the fallback.
Autotune is not applicable, because `allreduce_fusion` has no autotuner
and `auto` is rule-based.

**Kernel-level performance:** GB300 (SM103), one tray, world size 2,
hidden 6144, bf16, `kARResidualRMSNorm` with `fp32_acc=True` and
`weight_bias=1.0`.

Method:
- Per call per rank, in us: a CUDA graph of 20 back-to-back calls
divided by 20, timed with CUPTI kernel spans, max over ranks, median
over repetitions, then the median of two runs on two builds that run the
same kernels.
- trtllm uses vLLM 0.27's `use_oneshot` rule, as served today.
- `auto` before is `auto` with the specialized backend disabled at
creation, which is MNNVL on this node.
- "Best stock" is the faster of trtllm and mnnvl.
- Worst-case data means every 256-element segment spans many exponents,
so the packed link format is never used.

| tokens | trtllm (served today) | auto before (mnnvl) | auto after
(this kernel) | vs auto before | vs best stock | worst-case data: auto
before / after (vs best stock) |
|---|---|---|---|---|---|---|
| 513 | 18.5 | 19.9 | 12.9 | 1.54x | 1.43x | 19.9 / 14.7 (1.25x) |
| 1024 | 35.4 | 36.6 | 19.1 | 1.92x | 1.85x | 36.6 / 23.9 (1.49x) |
| 1420 | 52.0 | 50.6 | 25.0 | 2.02x | 2.02x | 50.5 / 31.8 (1.59x) |
| 2048 | 74.1 | 72.1 | 34.1 | 2.11x | 2.11x | 72.1 / 43.5 (1.66x) |
| 2727 | 96.8 | 96.1 | 43.4 | 2.21x | 2.21x | 96.0 / 55.8 (1.72x) |
| 2731 | 110.7 | 96.3 | 43.4 | 2.22x | 2.22x | 96.2 / 55.8 (1.72x) |
| 3706 | 148.0 | 132.0 | 55.8 | 2.37x | 2.37x | 131.9 / 73.2 (1.80x) |
| 4096 | 161.3 | 146.7 | 61.2 | 2.40x | 2.40x | 146.5 / 80.1 (1.83x) |
| 5373 | 205.3 | 194.1 | 77.8 | 2.49x | 2.48x | 193.6 / 102.5 (1.88x) |
| 5445 | 207.3 | 196.4 | 78.7 | 2.50x | 2.49x | 196.4 / 103.9 (1.88x) |
| 5461 | 207.2 | 197.1 | 79.2 | 2.49x | 2.48x | 197.1 / 104.1 (1.89x) |

The kernel beats both stock backends at every guarded size on both data
sets. Outside the envelope nothing changes:
- At the 49 CUDA-graph sizes from 4 to 512 tokens that the served
prefill worker sends to the same workspace, `auto` after runs the same
MNNVL kernels as before.
- After minus before per size has a median of +0.02 us and a range of
-0.74..+0.42 us, inside the run-to-run spread of one arm (up to +-0.8
us).
- An eager call outside the envelope costs about 1-2 us more host time
on the GB300 host for the guard's token-count check. CUDA-graph replays
are unaffected.

**Model-level performance:** Pending.

## 🔍 Related Issues

<!-- Link any related issues here -->

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [ ] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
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
reviewers may adjust): `tests/...`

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

<!-- Optional: anything you'd like reviewers to focus on, concerns, etc.
-->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a specialized backend for two-rank all-reduce with residual
addition and RMSNorm on supported hardware and configurations, including
compute capability 10.3, bfloat16, and hidden size 6144.
* The `auto` backend can select the specialized implementation for
eligible workloads with 513–5461 tokens; other calls use the workspace
fallback.
* Added checkpoint preparation and restoration across both the
specialized implementation and its fallback.
* Made the specialized workspace available through the communication
package.
* The disable setting routes calls to the fallback when enabled and must
be consistent across ranks.
* **Bug Fixes**
* Improved handling of memory-property preparation failures so affected
ranks can retry or report errors consistently.
* **Documentation**
* Documented supported configurations, backend selection, fallback
behavior, and disable-setting behavior for eager calls and captured
graphs.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [aa18694](https://github.com/flashinfer-ai/flashinfer/commit/aa18694c8ca5cd07eae60da57ccdeedf637dab11)

- **作者**: BrianXDong
- **时间**: 2026-12-04T17:12:05Z
- **提交信息**: Handle guardword setup where the scanner link can't be verified (#10308)

## 📌 Description

Follow-up to #9342. The guardword checks find the internal scanner
through <https://nv/flashinfer-scanner>, and only trust the link's
answer when its TLS certificate verifies, because that answer decides
which code is cloned and run on every commit and push. Some NVIDIA
environments can't verify it: the devcontainers, whose images don't
include NVIDIA's certificates, and internal hosts without SSL
certificates set up. There, the checks said the link "only answers on
NVIDIA's network or VPN", which is wrong in those cases, and pointed to
setup instructions that don't exist. Separately, contributors who turned
off git's certificate checks to work around missing certificates also
clone and update the scanner without verification, and nothing told
them.

Changes, in `scripts/infra/guardword_hooks.py` unless noted:

- **Say why the link failed:** a certificate this machine doesn't trust
(curl exit 60 or 77), a failed TLS handshake (35), or no `curl`. The
first install, `status`, `setup` and blocked pushes now name the reason
instead of blaming the network. When the scanner is missing and no
location is known, `status` now looks the link up to find the reason.
- **Use a browser instead of internal docs:** setup's prompt and
messages say to open the short link in a browser on NVIDIA's network or
VPN and paste the address of the page it opens. The browser lands on the
scanner's project page, and git clones from that address as it is, with
or without `.git`. Pasted addresses and `FLASHINFER_SCAN_REPO_URL` are
trimmed, and the address of a page inside the project (after `/-/`) is
cut back to the project's.
- **Explain refused clones:** when git refuses the scanner repository's
certificate, setup says so, instead of the generic "needs the right
location, VPN access, and access to the scanner repository".
- **A hint, at most once a day:** when the daily recognition check gets
an answer from the link that it can't verify, it prints a one-line
pointer to `setup`. An unverified answer still recognizes no one.
- **Note turned-off certificate checks:** `status`, and so `setup`, note
when `GIT_SSL_NO_VERIFY` is set or `http.sslVerify` is false for the
scanner's HTTPS address. A setting for that specific address wins, and
SSH addresses are exempt. Contributors' settings are still honored:
clones and updates work as before.
- **Devcontainers** (`.devcontainer/*/devcontainer.json`): pass
`FLASHINFER_SCAN_REPO_URL` through from the host, so contributors who
set it there get a fully automatic setup. When the host doesn't set it,
the container gets an empty value, which counts as unset. A pasted
location stays in the scanner volume across rebuilds.
- **Docs:** `CONTRIBUTING.md` and `AGENTS.md` are updated to match.

The answer is not accepted unverified (for example with `curl -k`):
whoever answers `nv` on the network would then choose the code that
every commit and push runs.

## 🔍 Related Issues

Follow-up to #9342.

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
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: <!-- e.g. SM100 only; SM90 and SM100; any -->
- CUDA Toolkit: <!-- e.g. 12.9+; cu13 only; any -->
- Environment variables: <!-- e.g.
FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1; none -->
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

- **Validation:** five tests are new in
`scripts/infra/tests/test_guardword_hooks.py`, and all 46 pass; they run
in the pre-commit workflow's "Test guardword hooks (CPU only)" step, so
no `tests/` targets are needed. A local end-to-end harness, which is not
in this repo, passes 115 scenarios against the real scanner, apart from
6 known gaps unrelated to this change. 14 of them are new: they serve
the scanner over HTTPS with a test CA, so git checks real certificates.
In the cu130 devcontainer image, the first install names the certificate
problem, and with `FLASHINFER_SCAN_REPO_URL` passed through it sets up
without a prompt.
- **The setup prompt's wording changed.** Anything that types answers by
matching the old wording needs updating; `setup --non-interactive` is
unaffected.
- **git's messages appear after the clone finishes** in an interactive
setup, because its error output is now captured to detect a refused
certificate. ssh and git still prompt on the terminal itself.
- **`status` can take up to 5 seconds** when the scanner is missing and
no location is known, because it now looks the link up to give the
reason. That's the existing curl time limit.
- Written with AI assistance (a Cursor coding agent), and reviewed and
tested by the author.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **New Features**
- Devcontainer setup can now receive the scanner address from the host
environment.
- **Bug Fixes**
- Guardword setup provides clearer guidance when scanner links fail
because of certificate or TLS issues.
- Status checks report when Git certificate verification is disabled for
scanner transfers.
- **Documentation**
- Setup instructions explain how to provide the scanner address in
devcontainers or copy it from a browser on NVIDIA’s network or VPN.
- Clarified that scanner clones and updates use HTTPS without
credentials, and that disabling certificate checks leaves transfers
unverified.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [4240c66](https://github.com/flashinfer-ai/flashinfer/commit/4240c662f91c7cbcb2ac24a8e6b62f6c3479cb4c)

- **作者**: FlashInfer Bot
- **时间**: 2026-12-04T15:32:31Z
- **提交信息**: Update Docker CI tags to 20261204-4d3159b0 (#10303)

This PR updates the Docker CI image tags to the latest version:
`20261204-4d3159b0`

The image list is generated from `ci/cuda-versions.json`.

Auto-generated by [release-ci-docker
workflow](https://github.com/flashinfer-ai/flashinfer/actions/runs/47240264761)

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Updates**
* Updated the CUDA 12.9, 13.0, and 13.4 image tags to the latest build.
* **New Features**
  * Added an image tag for CUDA 13.5 using the same build.

These changes provide access to refreshed images for the listed CUDA
versions.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: righthandabacus <12358258+righthandabacus@users.noreply.github.com>

### [6ce9094](https://github.com/flashinfer-ai/flashinfer/commit/6ce909413b5b2d793c9db09487b45703e88bac10)

- **作者**: eigen
- **时间**: 2026-12-04T14:58:50Z
- **提交信息**: feat(cake_gdp): optional lower_bound on the log decay of cake_gated_delta_product_mtp (#10354)

`flashinfer.cake_gated_delta_product_mtp` (Gated DeltaProduct decode and
MTP verification) has 75 decode programs. They cover float32 and float16
state pools and two kernel bodies, lane-row and split-V, specialized by
token count and head count. This PR adds the optional `lower_bound` on
the log decay requested in #9878 to every decode program. It runs at
parity with the previous Cake version of the kernel: geomean speedup is
0.999-1.004 across the two pools and both GPUs. Passing a bound costs
nothing measurable: `lower_bound=-10` compared with no bound gives a
geomean of 1.000 on both GPUs.

The other Cake variants of this family are the prefill kernels, which
have no gate and are unchanged here; the family covers sm_90a, sm_100a,
sm_103a and sm_107a.

Latency on B200 (sm_100a, 148 SMs) and GB300 (sm_103a, 152 SMs). The
baseline is the previous Cake version of the kernel on FlashInfer main
6d2dc7d2. Times are CUPTI kernel time, with kernels JIT-compiled with
CUDA 13.4 and PyTorch 2.14.1+cu130. Each cell is the median of 3 rounds,
run in alternating order. Shape constants: K=128, V=64,
num_householder=3. The tables show H in {24, 80}. The geomeans above
cover 208 cells per GPU: H in {80,24,20,10}, B in {1,16,64,256}, T in
{1..8,16} for the fp32 pool and T in {1,4,8,16} for the fp16 pool.

**float32 state pool** (latency in us; speedup = previous / this PR,
`lower_bound=None`)

| H | B | T | B200 previous | B200 this PR | B200 this PR,
`lower_bound=-10` | B200 speedup | GB300 previous | GB300 this PR |
GB300 this PR, `lower_bound=-10` | GB300 speedup |
|---|---|---|---|---|---|---|---|---|---|---|
| 24 | 1 | 1 | 3.36 | 3.36 | 3.36 | 1.00x | 3.26 | 3.30 | 3.26 | 0.99x |
| 24 | 1 | 4 | 5.50 | 5.54 | 5.54 | 0.99x | 5.34 | 5.41 | 5.38 | 0.99x |
| 24 | 1 | 8 | 7.71 | 7.74 | 7.74 | 1.00x | 7.52 | 7.52 | 7.52 | 1.00x |
| 24 | 16 | 1 | 6.88 | 6.88 | 6.88 | 1.00x | 6.69 | 6.69 | 6.69 | 1.00x
|
| 24 | 16 | 4 | 10.98 | 10.98 | 10.98 | 1.00x | 10.46 | 10.46 | 10.50 |
1.00x |
| 24 | 16 | 8 | 17.38 | 17.38 | 17.38 | 1.00x | 16.32 | 16.29 | 16.29 |
1.00x |
| 24 | 64 | 1 | 15.55 | 15.65 | 15.65 | 0.99x | 14.82 | 14.82 | 14.78 |
1.00x |
| 24 | 64 | 4 | 28.70 | 28.77 | 28.77 | 1.00x | 26.40 | 26.46 | 26.45 |
1.00x |
| 24 | 64 | 8 | 50.21 | 50.24 | 50.24 | 1.00x | 45.86 | 45.92 | 45.89 |
1.00x |
| 24 | 256 | 1 | 59.10 | 59.14 | 59.14 | 1.00x | 57.02 | 57.06 | 57.06 |
1.00x |
| 24 | 256 | 4 | 97.15 | 97.25 | 97.25 | 1.00x | 87.84 | 87.87 | 87.87 |
1.00x |
| 24 | 256 | 8 | 171.46 | 171.65 | 171.65 | 1.00x | 155.20 | 155.33 |
155.33 | 1.00x |
| 80 | 1 | 1 | 3.87 | 3.87 | 3.87 | 1.00x | 3.81 | 3.87 | 3.84 | 0.98x |
| 80 | 1 | 4 | 5.76 | 5.79 | 5.79 | 0.99x | 5.54 | 5.54 | 5.54 | 1.00x |
| 80 | 1 | 8 | 8.00 | 8.00 | 8.00 | 1.00x | 7.81 | 7.81 | 7.81 | 1.00x |
| 80 | 16 | 1 | 13.73 | 13.73 | 13.73 | 1.00x | 13.18 | 13.18 | 13.18 |
1.00x |
| 80 | 16 | 4 | 24.67 | 24.70 | 24.70 | 1.00x | 22.78 | 22.85 | 22.82 |
1.00x |
| 80 | 16 | 8 | 42.50 | 42.53 | 42.53 | 1.00x | 38.91 | 38.94 | 38.94 |
1.00x |
| 80 | 64 | 1 | 49.09 | 49.09 | 49.12 | 1.00x | 47.39 | 47.39 | 47.36 |
1.00x |
| 80 | 64 | 4 | 82.14 | 82.18 | 82.18 | 1.00x | 74.43 | 74.43 | 74.46 |
1.00x |
| 80 | 64 | 8 | 144.70 | 144.83 | 144.83 | 1.00x | 130.27 | 130.30 |
130.34 | 1.00x |
| 80 | 256 | 1 | 199.71 | 199.68 | 199.68 | 1.00x | 193.82 | 193.82 |
193.86 | 1.00x |
| 80 | 256 | 4 | 304.90 | 305.06 | 305.09 | 1.00x | 279.33 | 279.52 |
279.49 | 1.00x |
| 80 | 256 | 8 | 543.71 | 544.00 | 544.03 | 1.00x | 498.34 | 498.72 |
498.72 | 1.00x |

**float16 state pool** (latency in us; speedup = previous / this PR,
`lower_bound=None`)

| H | B | T | B200 previous | B200 this PR | B200 this PR,
`lower_bound=-10` | B200 speedup | GB300 previous | GB300 this PR |
GB300 this PR, `lower_bound=-10` | GB300 speedup |
|---|---|---|---|---|---|---|---|---|---|---|
| 24 | 1 | 1 | 3.55 | 3.46 | 3.46 | 1.03x | 3.26 | 3.36 | 3.36 | 0.97x |
| 24 | 1 | 4 | 6.11 | 6.11 | 6.11 | 1.00x | 5.79 | 5.73 | 5.73 | 1.01x |
| 24 | 1 | 8 | 8.19 | 8.10 | 8.10 | 1.01x | 8.00 | 8.00 | 8.00 | 1.00x |
| 24 | 1 | 16 | 13.02 | 13.02 | 13.02 | 1.00x | 12.86 | 12.83 | 12.83 |
1.00x |
| 24 | 16 | 1 | 6.75 | 6.66 | 6.66 | 1.01x | 6.43 | 6.40 | 6.43 | 1.00x
|
| 24 | 16 | 4 | 11.49 | 11.39 | 11.39 | 1.01x | 10.56 | 10.56 | 10.56 |
1.00x |
| 24 | 16 | 8 | 17.31 | 17.25 | 17.25 | 1.00x | 16.29 | 16.22 | 16.22 |
1.00x |
| 24 | 16 | 16 | 30.05 | 30.05 | 30.05 | 1.00x | 27.87 | 27.84 | 27.84 |
1.00x |
| 24 | 64 | 1 | 16.54 | 16.54 | 16.61 | 1.00x | 15.42 | 15.30 | 15.33 |
1.01x |
| 24 | 64 | 4 | 30.98 | 31.01 | 31.01 | 1.00x | 28.32 | 28.38 | 28.38 |
1.00x |
| 24 | 64 | 8 | 51.87 | 52.00 | 51.97 | 1.00x | 47.68 | 47.68 | 47.68 |
1.00x |
| 24 | 64 | 16 | 93.47 | 93.66 | 93.70 | 1.00x | 85.86 | 85.92 | 85.95 |
1.00x |
| 24 | 256 | 1 | 54.50 | 54.08 | 54.14 | 1.01x | 49.95 | 49.44 | 49.47 |
1.01x |
| 24 | 256 | 4 | 105.98 | 106.11 | 106.11 | 1.00x | 95.58 | 95.58 |
95.52 | 1.00x |
| 24 | 256 | 8 | 181.54 | 181.66 | 181.70 | 1.00x | 164.96 | 165.06 |
165.02 | 1.00x |
| 24 | 256 | 16 | 332.51 | 332.67 | 332.64 | 1.00x | 301.89 | 302.02 |
302.02 | 1.00x |
| 80 | 1 | 1 | 4.19 | 4.18 | 4.13 | 1.00x | 3.90 | 3.90 | 3.90 | 1.00x |
| 80 | 1 | 4 | 6.24 | 6.21 | 6.21 | 1.01x | 5.89 | 5.89 | 5.89 | 1.00x |
| 80 | 1 | 8 | 8.38 | 8.35 | 8.35 | 1.00x | 8.13 | 8.10 | 8.10 | 1.00x |
| 80 | 1 | 16 | 13.34 | 13.34 | 13.31 | 1.00x | 12.99 | 12.96 | 12.96 |
1.00x |
| 80 | 16 | 1 | 14.46 | 14.30 | 14.30 | 1.01x | 13.60 | 13.44 | 13.47 |
1.01x |
| 80 | 16 | 4 | 26.43 | 26.46 | 26.46 | 1.00x | 24.10 | 24.13 | 24.13 |
1.00x |
| 80 | 16 | 8 | 43.55 | 43.58 | 43.58 | 1.00x | 40.00 | 40.13 | 40.13 |
1.00x |
| 80 | 16 | 16 | 78.37 | 78.43 | 78.46 | 1.00x | 71.84 | 71.84 | 71.84 |
1.00x |
| 80 | 64 | 1 | 46.05 | 45.57 | 45.60 | 1.01x | 41.95 | 41.50 | 41.50 |
1.01x |
| 80 | 64 | 4 | 89.47 | 89.50 | 89.54 | 1.00x | 80.64 | 80.67 | 80.67 |
1.00x |
| 80 | 64 | 8 | 152.48 | 152.67 | 152.67 | 1.00x | 138.69 | 138.75 |
137.95 | 1.00x |
| 80 | 64 | 16 | 279.26 | 279.33 | 279.36 | 1.00x | 251.94 | 252.06 |
252.03 | 1.00x |
| 80 | 256 | 1 | 171.87 | 171.94 | 172.00 | 1.00x | 156.77 | 156.83 |
156.83 | 1.00x |
| 80 | 256 | 4 | 333.79 | 333.95 | 333.98 | 1.00x | 305.50 | 305.63 |
305.63 | 1.00x |
| 80 | 256 | 8 | 579.81 | 579.58 | 579.78 | 1.00x | 532.22 | 532.45 |
532.51 | 1.00x |
| 80 | 256 | 16 | 1072.64 | 1072.83 | 1072.80 | 1.00x | 978.53 | 978.91
| 978.88 | 1.00x |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an optional `lower_bound` setting to GDP decode and MTP
verification, limiting how low token log-decay values can fall.
* Added support for longer GDP prefill sequences on SM90 and expanded
routing for supported newer GPU architectures.
* Improved prefill handling for varied gate patterns, including
automatic layout selection and reusable workspace across streams and
CUDA graphs.
* **Documentation**
* Documented the `lower_bound` setting and its effect on decay
calculations.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [66180d5](https://github.com/flashinfer-ai/flashinfer/commit/66180d5d4d9ecd6dce29584f90f1272eeb52dbe6)

- **作者**: Dundy Pasupuleti
- **时间**: 2026-12-04T10:21:40Z
- **提交信息**: fix(moe): clamp small hybrid token buckets to tune_max_num_tokens (#9414)

## 📌 Description

`map_to_hybrid_bucket(x, max_num_tokens)` documents that its result is
clamped to `[1, max_num_tokens]`, but the phase-1 branch (`x <= 256`)
returned `next_positive_power_of_2(x)` without the `min(...,
max_num_tokens)` the other three branches apply. With a ceiling that is
not a power of two and is at most 256 (for example
`tune_max_num_tokens=100`), token counts 65..99 mapped to 128: a bucket
above the ceiling that `get_hybrid_num_tokens_buckets(100) == (1, 2, 4,
8, 16, 32, 64, 100)` never generates.

The unified MoE runners size their workspaces and pick the cuTile
compile bucket with this mapper, so valid requests (`num_tokens <=
tune_max_num_tokens`) were rejected:

* CUTLASS runner: `_ensure_workspace(128, ...)` raises `workspace
num_tokens=128 exceeds tune_max_num_tokens=100.`
* cuTile runners: `_cutile_bucket_compile_token_counts(128,
tune_max_num_tokens=100, ...)` raises `bucket must be positive and
within tune_max_num_tokens.`

The fix clamps the phase-1 branch like the others. Ceilings that are
powers of two, or above 256, are unaffected.

## 🔍 Related Issues

Fixes #9413

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] `ruff check` and `ruff format --check` pass on the changed files.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).

New CPU-only `tests/cpu/moe/test_hybrid_bucket_mapper.py`:

* for 19 ceilings (powers of two, values inside each spacing phase,
phase boundaries), every `x` in `[1, max_num_tokens]` maps to a bucket
that is in `get_hybrid_num_tokens_buckets(max_num_tokens)`, is `>= x`
and `<= max_num_tokens`, and matches `make_hybrid_bucket_mapper`;
* `map_to_hybrid_bucket(65..100, 100) == 100`;
* `_cutile_bucket_compile_token_counts` accepts the bucket for
`num_tokens=70, tune_max_num_tokens=100`.

`pytest tests/cpu/moe/test_hybrid_bucket_mapper.py`: 21 passed (4 fail
without the fix). `tests/autotuner/test_autotuner_core.py` and
`tests/cpu/moe/test_moe_autotune_flat_act_scale.py` give the same
results with and without the change on a CPU-only machine.

Suggested CI test targets: `tests/cpu/moe/test_hybrid_bucket_mapper.py
tests/autotuner/test_autotuner_core.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Corrected token bucket sizing so values in the first bucket range no
longer exceed the configured maximum. Generated buckets now stay between
the input token count and the configured ceiling, including when the
ceiling is not a power of two. This keeps bucket sizes within the
requested limit and supports downstream processing that relies on valid
bucket boundaries.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Dundy Pasupuleti <dundysm@gmail.com>

### [691630d](https://github.com/flashinfer-ai/flashinfer/commit/691630d05d31505bdfaecfc832bddc7a56d79f29)

- **作者**: akhilg-nv
- **时间**: 2026-12-04T08:48:58Z
- **提交信息**: fix(kda): wait for the left half of state_as_input before the DV2 state projection (#9906)

[by Claude Code]

<!-- .github/pull_request_template.md -->

## 📌 Description

Fixes a missing wait in the CuTe DSL KDA chunked prefill DV2 chain
kernel (`kernel_chain_dv2` in
`flashinfer/kda_kernels/kda_chunked_bt16.py`).

Warp 12 (`super_mma`) issues the state projection MMA over every K-block
of `state_as_input`, but before it waits only
`state_input_ready`, which covers the right half. The left half is
signalled on `state_input_ready_l`. Warp 13 waits that
barrier before its own state x k MMA, but warp 12 never does. When other
CTAs share the SM (a concurrent kernel on another
stream, or green contexts over shared SMs), a CG0 warp can fall behind.
The projection then reads stale TMEM columns, and the
output rows of a chunk >= 1 come out wrong. The final state and
checkpoints are not affected.

The change adds the same wait in warp 12:
`state_input_ready_wait(state_input_ready_l_mbar, chunk % 2)`. It
completes one
phase per chunk, like warp 13's `si_l_phase`. It adds one mbarrier wait
per chunk, and the output is bitwise identical when
the race does not fire. The linked issue has the full analysis
(ordering, why it cannot deadlock or alias phases), a
reproducer using only the public API, and a deterministic delay-mutant
control.

Measured on one B200 (FlashInfer main 253986e2; the file is unchanged on
current main). Count of trials whose output differs
from a solo reference:

| form | main | main + this PR |
|---|---|---|
| solo | 0 / 3 | 0 / 3 |
| `cudnn` co-runner (2 streams) | 3 / 10 | 0 / 10 |
| `green_cudnn` (64 shared SMs) | 8 / 10 | 0 / 10 |
| `split` (3 concurrent decomp calls) | 16 / 360 | 0 / 360 |
| `kda2` (2 decomp calls) | 0 / 10 | 0 / 10 |

Delay-mutant control (one CG0 warp delayed before staging its left-half
quadrant):
- Without this PR, solo runs differ in that warp's value-dim slices in
every chunk >= 1.
- With this PR plus the same delay, the output is bitwise identical to
the unmodified kernel.

## 🔍 Related Issues

Fixes #9905

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [ ] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

Not run. The change is four comment lines and one call, all under 88
columns.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [ ] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/kda/`

No new test is added. The race fires only when another kernel shares the
SMs, so a unit test would be intermittent; the
issue's reproducer and the delay-mutant control are the evidence. These
tests pass with the patch on one B200 (1 skip: a
test that runs only on CC 10.3):
`tests/kda/test_kda_prefill_padding.py`,
`test_recurrent_kda_prefill.py`,
`test_batch_invariant_recurrent_kda.py`,
`test_recurrent_kda_prefill_layout.py`,
`test_recurrent_kda_cudnn_backend.py`,
`test_cudnn_auto_dispatch.py`.

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved synchronization during chunked state processing so
computations wait for their required inputs to be ready. This helps
prevent processing incomplete state data and supports more reliable
results.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [da70f99](https://github.com/flashinfer-ai/flashinfer/commit/da70f99c3ca3c3152042f38028b78237281ef415)

- **作者**: Aarush Agarwal
- **时间**: 2026-12-04T08:46:46Z
- **提交信息**: fix(gdn): size prefill tensor-map workspace by %nsmid under MPS (#9484) (#9499)

## 📌 Description

Fixes out-of-bounds writes to the GDN prefill tensor-map workspace under
CUDA MPS with a thread share below 100%.

**Cause.** The delta-rule DSL wrappers allocated the tensor-map
workspace as `get_device_sm_count(device) * 128` bytes and the kernel
indexes it with `smid() * 128` (a non-final sequence whose length is not
a multiple of the 64-token tile writes its tail descriptor there). Under
MPS on driver 615.71.09, `multi_processor_count` is scaled down (54 and
26 at 50% and 25% on an RTX PRO 5000), but blocks still run on `%smid`
values above it (up to 61 and 29), so descriptors were written past the
end of the buffer.

**Change.** The workspace is now sized by `%nsmid`, which bounds
`%smid`, instead of `multi_processor_count`. The kernel, the cached
per-device buffer and all APIs are unchanged.
- `helpers.get_device_nsmid(device)` reads `%nsmid` on the device with a
one-thread kernel (NVRTC-compiled to a CUBIN for `sm_XY`), cached per
device, because it cannot be read from the host.
- The probe is safe when the first prefill call runs under CUDA graph
capture: it launches and copies on a private non-blocking stream in
relaxed capture mode and explicitly synchronizes only that stream; there
is no device/context-wide synchronization (cleanup's `cuMemFree` may
still synchronize implicitly).
- If the probe fails, `get_device_nsmid` raises before prefill launches.
No host-side value is a safe substitute (`%nsmid` may exceed the SM
count and SM ids may be sparse). Deterministic compilation failures
(compile error, unsupported arch, missing `cuda.bindings`) are cached so
a broken toolchain is not recompiled per call; transient ones
(`NVRTC_ERROR_OUT_OF_MEMORY`, launch-time errors such as
`CUDA_ERROR_OUT_OF_MEMORY`) are retried on the next call. Results are
cached per resolved device index.
- The SM90 and SM120 wrappers, both CP and non-CP, use
`get_device_nsmid(device) * 128`.
- Merged with `main`, which since #9373 also has an SM12x load-tail
tensor-map workspace indexed by `smid() * 256` and sized `2 *
workspace_size`; it is now `%nsmid`-sized too. That is the only change
to #9373's code.

**Reviewer notes.**
- The cached buffer is shared by every stream and captured graph on a
device. Slots are per SM and every kernel using them needs more than
half an SM's shared memory, so only one CTA fits per SM; this PR does
not change that.

## 🔍 Related Issues

Fixes #9484. The MPS reproduction recipe is on the issue.

## 🧪 Tests

New: `tests/gdn/test_prefill_tensormap_workspace.py` (GPU, SM90 / SM12x)
- First prefill call made under `torch.cuda.graph(...)` with packed
unaligned sequences ([93, 130, 512]), CP and non-CP, fp16 and bf16.
Asserts a tail tensor map is written to the active wrapper's workspace,
replays 3× with new inputs bit-exact vs eager, checks output and final
state against the reference, and asserts `get_device_nsmid >=
multi_processor_count`.
- On SM12x non-CP, asserts #9373's load-tail workspace holds two
128-byte descriptors per `%smid`.
- The probe is exact under capture; a forced compilation failure raises
on every call with one compile attempt; transient compile and launch
failures are retried and the success is cached; an index-less device is
keyed by its index.

On 0852604a (exit codes checked; each CP / non-CP case also run in its
own process):

| | H100 NVL (SM90) | RTX 5060 Ti (SM120, driver 615.71.09) |
|---|---|---|
| new test file (9) | pass | pass |
| `test_prefill_delta_rule.py` basic, bf16, 16-16-32 | 60 passed, 20
skipped | 60 passed, 20 skipped |
| #9373's `test_sm12x_next_sequence_nan_stays_out_of_partial_tail` |
SM12x only | 40 passed |
| first call under capture on 21867830 | fails: `operation not permitted
when stream is capturing` | same |

**MPS on 0852604a** (RTX 5060 Ti, driver 615.71.09, non-final 200-token
sequences, CP and non-CP, at 100 / 50 / 25%): visible SMs dropped to 36
/ 18 / 8 while `%smid` reached 35 / 23 / 11. Output and final state
matched the reference (0.0000% mismatch) and were bit-exact vs the 100%
run, and a canary after each workspace (store-tail 4608 B and load-tail
9216 B, i.e. 36 × 128 and 36 × 256) saw 0 bytes written past the end.
Current `main` (b856feee, with #9373) on the same non-CP workload hits
`CUDA error: an illegal memory access was encountered` at 50% and hangs
at 25%.

**Earlier canary on d4a01abf** (same card and workload, before the merge
with #9373):

| | MPS 100% | MPS 50% | MPS 25% |
|---|---|---|---|
| SM-count sizing (pre-#9373 `main`) | 0 B past end | **384 B** written
past end (slots up to 23) | **256 B** (slots up to 11) |
| this PR | 0 | 0 | 0 |

Before #9373 the overflow showed up in the canary rather than in output
corruption on that card. On an RTX PRO 5000 (SM120, driver 615.71.09,
torch 2.9.1+cu130, q 16 / v 48 heads; run on 21867830, which has the
same sizing), `main` (9c5099679) gave wrong outputs and this PR passed,
for `use_cp` False and True:

| | MPS 50% | MPS 25% |
|---|---|---|
| `main` (9c5099679) | **fail** (1.2% of outputs wrong) | **fail**
(0.4%) |
| this PR | pass | pass |

Earlier full-suite runs on 21867830 (no MPS unless noted):
`test_prefill_delta_rule.py`, `test_prefill_cp_delta_rule.py`,
`test_delta_rule_dsl_disk_cache.py`, `test_prefill_qk_normalization.py`,
`test_prefill_state_indices.py`, `test_prefill_auto_backend.py`: **3326
passed, 0 failed, 969 skipped** on SM120 (driver 615.71.09); **3315
passed, 0 failed, 980 skipped** on H100 (driver 615.71.09), where
`get_device_nsmid` returned 132, 66 and 32 at MPS 100%, 50% and 25% and
`%smid` stays in range.

**Not covered:** SM100; the full GDN matrix on 0852604a; the bug itself
on SM90 (it does not occur there); compute-sanitizer (does not run under
MPS); the kernel-log Xid for the illegal access (not checked); and
performance. I have not benchmarked this change; the buffer is the same
cached allocation and the probe runs once per device.

## 🚀 Pull Request Checklist

- [x] `pre-commit` hooks run on the changed files and pass.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved GDN prefill workspace sizing on supported GPUs by using the
device’s reported execution resources.
* Improved reliability when the first prefill run occurs during CUDA
graph capture, with results matching eager execution across supported
settings and data types.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [c4aa489](https://github.com/flashinfer-ai/flashinfer/commit/c4aa489180e1af7ddb9c588e0eaa99266d10f009)

- **作者**: Jiahan Chang (Cyrus)
- **时间**: 2026-12-04T04:55:27Z
- **提交信息**: feat(moe): allow do_finalize=false on MXFP8 DA MoE bodies (#10338)

## Summary

Allow `do_finalize=false` on SM100 MXFP8 distribution-aware (DA) MoE
bodies in `csrc/trtllm_fused_moe_kernel_launcher.cu`, matching the
existing NVFP4 DA `do_finalize=false` behavior:

- Remove `TVM_FFI_ICHECK(args->do_finalize)` in
`Fp8BlockScaleLauncher::prepare_mxfp8_da_body` and
`Fp8BlockScaleLauncher::run_mxfp8_da_body` (`prepare_moe()` already
allocates `gemm2_output` and skips `output` allocation when
`!do_finalize`, and `moe_runner->run()` skips the finalize kernel
cleanly).
- Bind `args->gemm2_bias` in `Fp8BlockScaleLauncher::run_mxfp8_da_body`
(matching `prepare_moe()`) so non-null FC2 bias is preserved on the DA
execution path.
- In `trtllm_fp8_block_scale_moe`'s `!da_routing_metadata.empty()` MXFP8
branch, return `{body.gemm2_output, routing.expert_weights,
routing.expanded_idx_to_permuted_idx}` when `!do_finalize`.
- `DeepSeekFp8` DA bodies and the automatic `da_eligible` switch in
`flashinfer/fused_moe/core.py` are unchanged.

## Motivation

Models with small expert counts and top-1 routing can build TRT-LLM-gen
routing metadata in a single lightweight CTA and pass it via
`da_routing_metadata` + `da_body_workspace` to bypass
`routingIndicesClusterKernel`. Previously, MXFP8 DA bodies required
`do_finalize=true`, forcing callers to lose fused downstream
finalize/RMSNorm (`do_finalize=false`).

---------

Signed-off-by: jiahanc <173873397+jiahanc@users.noreply.github.com>

### [4176738](https://github.com/flashinfer-ai/flashinfer/commit/4176738362b1a4d763e1d4a3e0f100175b383f4e)

- **作者**: linquanh
- **时间**: 2026-12-04T03:25:57Z
- **提交信息**: perf(prims_ts): SM107 FP8 MLA context: P in SMEM, scalar LDTM.STAT scores (#10281)

<!-- .github/pull_request_template.md -->

## 📌 Description

Speeds up the paired 192/128 E4M3 MLA context kernel (the Kimi K3 /
DeepSeek MLA prefill shape) on SM107 (Rubin).

- Everything is an SM107 default for QK head dim 192 with E4M3 Q/K/V.
- Other head dims, dtypes and architectures keep their plans.
- New config fields default to off.

**Commits**

1. `perf(prims_ts): SM107 FP8 MLA context: P in SMEM, scalar LDTM.STAT
scores`
- **K=64 UMMA, scheduling, ring depth.** K=64 E4M3 UMMA for QK (new
`umma_fp8_k64_qk`) and for PV. Static persistent scheduling. An 8-stage
K/V ring for causal.
   - **P in SMEM for the 192/128 schedule (`d192_p_in_smem`).**
- Before: P went to TMEM over its S tile, so the next QK waited until PV
had read P, which serialized softmax → PV → QK for each query group.
- Now: softmax releases each S tile once it is loaded, so QK(i+1)
overlaps exp2(i).
- The kernel keeps its 128-wide K/V slices and a 128-wide O tile beside
the two 16 KB P tiles (264.5 KB dense / 296.5 KB causal), which fits the
SM107 shared memory.
- The head-dim-staged PV path now reads P through an SMEM descriptor.
- The SMEM-P path takes the early S0/S1 token, scalar FP32 exp2 and the
LDTM.STAT row max for causal as well as dense. The packed f16x2 exp2 was
slower here and less accurate.
- **LDTM.STAT scores stay scalars until their packed FMA
(`ldtm_stat_scalar_chunks`).**
- Packing each loaded 32-column chunk into register pairs at the load
made ptxas give the last load the first load's registers and copy the
scores out: 92–94 MOVs per softmax loop.
- The loop shrinks from 489 to 399 instructions per softmax warpgroup,
and instruction-fetch stalls drop from 15% to 5% of the dense kernel's
samples.
- When a tile needs a mask, each branch issues its own loads. Otherwise
the rare masked branch is if-converted into selects that every tile then
executes.
- **The SMEM-P softmax retires through the existing interleaved D256
cadence (`p_smem_fp8_cadence`).** FMA, exp2, FP8 conversion and row sums
are kept eight values apart.
2. `test(prims_ts): cover the SM107 FP8 MLA context defaults and SMEM-P
schedule`
   - The new SM107 policies, for QK 192 against QK 128 and other GPUs.
- The paired 192/128 E4M3 SMEM-P task graph, dense and causal, built
under the exhaustive deadlock and race check without JIT.
3. `perf(prims_ts): let packed causal context plans declare Sq == Sk`
- Packed queries take their lengths at run time, so a contiguous causal
plan assumed a bottom-right Q offset. That form checks the causal right
edge in every loop iteration and runs the second query tile of each pair
through one fully masked K/V tile.
- `BatchPrefillTSWrapper.plan` gains `has_q_offset` (default `True`), as
`BatchPrefillPagedTSWrapper.plan` already has. `has_q_offset=False`
promises Sq == Sk for every causal request and selects the zero-offset
causal schedule.
- Validated runs reject a request that breaks the promise. A fixed
causal plan with `has_q_offset=False` must have equal Q and KV
capacities.
- Fresh and current-chunk MLA context calls in TensorRT-LLM have Sq ==
Sk, and its caller now passes `has_q_offset` from the host lengths
(NVIDIA/TensorRT-LLM#23202).
4. `fix(prims_ts): scope the SM107 MLA context defaults to E4M3 192/128`
(review follow-ups)
- `is_sm107_fp8_mla_context` also requires a 128-wide 8-bit V, and the
scheduler and every policy pass it. Symmetric 192/192 E4M3 plans keep
CLC persistence, the 6-stage ring and K=32 UMMA.
- Only plans that stage D192 P in SMEM drop the packed f16x2 exp2. BF16
Q/K with E4M3 V at 192/128 keeps it.
   - `validate_mxfp8_qk` rejects a QK head dimension other than 128.
- Tests cover these cases. An SM107-only test runs the E4M3 192/128
default route through the public planner with 2048 K/V rows, which wrap
the default rings.
5. `fix(prims_ts): admit only SMEM-P plans to the SM107 MLA route`
(second review round)
- The route admits only E4M3 Q/K/V at 192/128 with a 16-bit output, a
dense or causal mask and more than one causal K/V tile, so every plan on
it stages P in SMEM. It is evaluated once, and its flags reach
`FmhaTs.__init__` together. The four forwarding wrappers are gone.
- The packed f16x2 exp2 exception requires both `d192_p_in_smem` and
`p_in_smem`.
- `FmhaConfig.uses_p_smem_fp8_cadence` holds the static cadence
conditions, including the early tile sum.
   - `batch_prefill` forwards the derived `has_q_offset`.
- SM107 tests cover bottom-right causal with Sq < Sk at unaligned
offsets, with and without large masked scores. The zero-offset test also
covers a single-tile request.

**Results**

FMHA kernel medians on one R100 (SM107), E4M3 Q/K/V, BF16 output, one
packed request:

| Shape (Q = KV, heads, mask) | `main` | This PR | Change |
|---|---:|---:|---:|
| 4096, 12, causal | 43.2 µs | 35.7 µs | −17% |
| 2048, 96, dense | 83.1 µs | 76.5 µs | −8% |
| 2048, 96, causal | 63.8 µs | 53.7 µs | −16% |

- **Commit 3**, TensorRT-LLM Kimi K3 context traces on VR200 (VR NVL72,
SM107, 212 SMs):
  - packed 2048 x 96 causal FMHA: 54.6 -> 52.1 us;
  - 4096 x 12 causal FMHA: 33.9 -> 32.8 us;
  - with this repository's exact E4M3-V correction, as on `main`.
- **TensorRT-LLM** vendors the same change on its PrimTS dev line
(`kris1025/flashinfer` branch
`trtllm-prims-ts-sm107-mla-context-20261202`, commit `2132571f1`). Its
Kimi K3 context backend on R100 goes from 1.29× / 1.11× of the
TRTLLM-Gen latency to 0.98× / 0.98×.
- **Numerics:** the D192 accuracy tests in
`test_attention_ts_context.py` are marked for SM100/SM103, so I ran the
same helpers directly on SM107:
  - E4M3 Q/K/V with 192/128 dims and BF16 output;
- fixed and packed queries, dense and causal masks, up to 1024×1024 per
request;
- compared with `_context_reference` under the FP8 budget of
`_assert_context_correct`.
  
All 12 cases pass, with max abs error ≤ 4.5e-3 and relative L2 ≤ 0.027.

## 🔍 Related Issues

TensorRT-LLM TRTLLM-18101 (Kimi K3 FP8 MLA context on Rubin).
TensorRT-LLM picks up this change in NVIDIA/TensorRT-LLM#23202.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [ ] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

I ran the configured hook tools directly on the changed files instead:
`ruff check` and `ruff format` (v0.12.8) are clean. `mypy` (v1.17.1)
reports the same 109 errors with and without this PR.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- B200: `test_attention_ts_context.py -k "without_q_offset or
compile_oriented_contract or sm107 or d192_fp8_smem_p or
uses_ldtm_stat_schedule_builds or strided_v_reuse"`, 21 passed.
- The new `has_q_offset` tests compare the zero-offset and offset
schedules (D128 BF16 and D192 E4M3) against each other and the
reference, check the run-time rejection, and check the fixed-plan
capacity check.
- B200, after commit 4: `-k "without_q_offset or
compile_oriented_contract or sm107 or mxfp8 or d192 or
uses_ldtm_stat_schedule_builds or strided_v_reuse"`, 60 passed and 3
skipped (the SM107-only route). The five MXFP8 accuracy cases ran in a
second pass with the JIT sources linked under `flashinfer/data`.
- B200, after commit 5: the same selection plus `batch_prefill`, 66
passed and 5 skipped (the SM107-only cases).
- VR200 (SM107), after commit 5: `-k "sm107 or mxfp8_qk_requires_d128 or
without_q_offset or compile_oriented_contract or d192_fp8_smem_p"`, 26
passed.
- VR200 (SM107), after commit 4: `-k "sm107 or mxfp8_qk_requires_d128 or
without_q_offset or compile_oriented_contract or d192_fp8_smem_p"`, 18
passed, including the three SM107 default-route cases.
- R100: the same selection plus `d192`, 7 passed and 28 skipped by the
SM100/SM103 marker. The SM107 run of the D192 accuracy cases is
described above.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason:

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_attention_ts_context.py`

## Reviewer Notes

- The SM107 shared-memory footprint of the D192 SMEM-P plan exceeds the
SM100 capacity that the task-manager validator assumes. In production
this produces a warning, as the existing SM107 causal ring did. The
schedule test uses a 3-stage ring to stay under that capacity.
- `main` uses exact correction for E4M3 V (P scaled by 448). The
vendored TensorRT-LLM line still uses lazy correction. The changes here
apply to both.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Signed-off-by: linquanh <linquanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [2464c35](https://github.com/flashinfer-ai/flashinfer/commit/2464c35d8c61b499b2e96d4259d9387379415539)

- **作者**: Anthony Chang
- **时间**: 2026-12-04T03:00:10Z
- **提交信息**: fix(moe): TRTLLM MoE fix persistent DS FP8 races and enable SiTU LoRA (#9752)

<!-- .github/pull_request_template.md -->

## Description

Update the TRTLLM-Gen BMM cubins to include the persistent DS FP8 amax
fixes, then remove the routing PDL barrier/fence WAR from #8610. Faster
epilogue warps could reset shared amax before the previous tile finished
reading it; the generated GEMM now protects that lifetime. The routing
barrier/fence only masked the timing window.

Remove `triggerDependentLaunchAfterWrites()` and restore direct PDL
triggers at its three routing call sites. Keep trigger positions, the
PDL default and finalize dependency waits unchanged. The artifact update
and WAR removal must ship together: old cubins still fail with the WAR
removed.

Also enable SiTU LoRA for TRTLLM-Gen routed MoE with MXFP4 weights,
MXFP8 activations and BF16 MN bias. Exclude tile 192 for this bias
layout because the BMM package has no matching export. Include default
and Kimi SiTU LoRA reference coverage and large-token SiTU and SwiGLU
tactic regressions.

This draft supersedes #9526. Its FlashInfer changes from `c216da3990`
are included as `451bc8367`. The public `389ee97` BMM package supersedes
#9526's `966f068` pin and retains its SiTU MN-bias exports and one-stage
routed pipeline fix.

## Related Issues

Related: #8610 and [the author correction identifying the routing
barrier as a timing
mitigation](https://github.com/flashinfer-ai/flashinfer/pull/8610#issuecomment-6905529732).

## Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

Changed-file hooks passed for the DS FP8 change and for the three SiTU
LoRA files. The full-repository hook run remains unchecked.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## Tests

- [x] Tests have been added or updated as needed. Existing PDL and
routing regressions are reused.
- [ ] All tests are passing (`unittest`, etc.). Targeted B300 validation
passes; the full FlashInfer suite has not been run.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: targeted MoE coverage is requested for this change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated - a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_trtllm_gen_moe_pdl_ordering.py
tests/moe/test_trtllm_gen_moe_autotune_tactics.py
tests/moe/test_trtllm_gen_routing.py
tests/moe/test_trtllm_gen_moe_activation_persistent.py
tests/moe/test_trtllm_gen_fused_moe.py`

With the routing WAR removed in both runs on the same B300, bitwise
PDL-on versus PDL-off comparison gives:

| BMM cubins | Incorrect calls / total |
| --- | --- |
| Current package (`e28a3f0`) | 42 / 96,000 |
| Updated package (`389ee97`) | 0 / 96,000 |

The comparison uses seeds 0, 7 and 21, four layers, token counts
8192/4096/2560/1024, and 2,000 waves per seed. Workspace is poisoned
before each PDL-on call. Actual loaded cubin paths and payload hashes
match their respective packages.

Targeted follow-up passes 763 cases covering FP8 tactics, direct
routing, persistent activation, independent references, graph replay and
three FP4 quantization modes. There are 24 expected BF16 routing skips
because tie-free test logits require float32 beyond 256 experts.
Validation uses B300 with CUDA 13.4 and PyTorch 2.15 development build.
Other architectures, a new sanitizer sweep and performance A/B remain
unqualified by this follow-up.

The maintained PDL reproduction can be run from the repository root:

```bash
pytest -q tests/moe/test_trtllm_gen_moe_pdl_ordering.py
```

## Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md "Experimental APIs and Backends").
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
Do not delete the fence or change its `experimental-tests` tag the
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

The branch pins the public BMM package for `389ee97`. All 9,116 public
payloads matched the manifest. On B300 with the public package, the
targeted MoE suite passed 849 cases with 24 expected BF16
input-construction skips. It covered 95 tactic cases, routing,
persistent activation, references and graph replay. All three PDL stress
seeds passed, with zero mismatches in 96,000 calls. The runtime verified
the public paths and hashes for all cubins it loaded. The old-versus-new
comparison above used the earlier CI build.

Both public manifests list the same 9,116 paths. The B300 DS FP8 results
above were collected before the SiTU LoRA cherry-pick. The SiTU and
SwiGLU LoRA runtime results in #9526 used the earlier BMM build. Focused
LoRA runtime validation of the combined branch remains pending.

AI-assisted implementation and validation.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Corrected FP4 tile selection for MXFP4×MXFP8 with GEMM1 bias type Mn,
avoiding an unsupported tile configuration.
* **Tests**
* Expanded LoRA-delta coverage for SwiGLU and SiTU, including cases with
optional activation parameters.
* Added large-token LoRA-delta coverage with 4,096 tokens for both
activations.
* Expanded tactic correctness checks across activation types and
LoRA-delta configurations, including verification of autotuner cache
hits.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [13d807a](https://github.com/flashinfer-ai/flashinfer/commit/13d807ad435db996f791ae16f547296961ac4d2c)

- **作者**: Brandon Zhang
- **时间**: 2026-12-04T02:21:50Z
- **提交信息**: feat: fused fp8 paged-MQA top-k sparse-prefill indexer (SM103 CUDA) (#9587)

## What

Adds `flashinfer.attn_scores.fp8_paged_mqa_topk_indexer`: one fused call
that, for every varlen-packed prefill query row, scores all causally
visible compressed KV blocks (fp32 `sum_h relu(q_h · k_block)` over 4
MQA
heads, head_dim 128, fp8 E4M3 inputs, paged 64-block cache), selects the
top-512 blocks with deterministic lower-index tie-breaking, expands each
selected block to its 4 token indices plus the causal tail of the open
block, and emits packed int32 rows (ascending indices, -1 padding, valid
count in the last column). The output is deterministic: repeated runs of
any given build are bitwise identical.

This is the sparse-attention prefill indexer contract used by
DeepSeek-style sparse attention serving. FlashInfer currently has no
kernel
for the fused paged form: `fp8_paged_mqa_logits` covers decode-side
logits over a different cache layout and does not select, and the
experimental `FP8MQATopKWrapper` selects over continuous key storage
rather than this paged cache layout.

- `backend="specialized"` is the only backend for the functional entry;
a
  call the allowlist cannot serve raises `ValueError` listing the exact
  `fallback_reasons` — there is no stock path to silently swap to.
- The kernel is also integrated under the experimental
  `FP8MQATopKWrapper` as `backend="specialized"` next to the existing
  `"cutedsl"` (both names are the implementations' true natures). The
  specialized wrapper backend serves the selective continuous-K TopK
  contract — int32 `[Q, 512]` ascending request-local compressed-key
  indices, `-1` padded — for packed multi-request batches
  (`qo_indptr`/`kv_indptr` of shape `[B + 1]`), which `"cutedsl"` now
  serves too. Its validated contract is checked loudly, never relaxed:
  full-prefill chunks only (`q_len == kv_len` per request — chunked
  prefill is outside the kernel's validated contract and is rejected at
  `plan`), fp8 with unit `k_scale`, positive per-row-constant head
  weights (selection is then weight-invariant), packed prefixes with
  non-final KV prefixes multiples of 256 tokens, key storage in 64-row
  multiples (zero-copy paged view). `plan` performs a host sync (not
  capturable); `run` is capturable after an eager warmup. Construction
  refuses unvalidated CUDA toolkits with the same semantics as the
  functional entry.
- The wrapper also gains `backend="auto"`: purely a router over the
named
  backends. It resolves to `"specialized"` when the static configuration
  and toolkit allow and the plan lies inside the region where the
  specialized backend was measured faster than `"cutedsl"` (bounds and
  numbers in the follow-up section), and to `"cutedsl"` otherwise or on
  the first rejected `prepare_pool`/`plan` (replaying prepared bindings;
  sticky once a plan succeeds, for capture safety). A `resolved_backend`
  property reports the selection.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (every call
  raises).
- Introspection: `DISPATCH_STATS` and `LAST_FALLBACK_REASONS`.
- `out=` writes in place and is returned.
- `workspace=` (optional) supplies the score buffer that a batch needs
  when one of its requests exceeds 2048 blocks; without it the call
  takes that buffer from torch's allocator, which serves the next eager
  call from its cache.

## Performance

Original campaign measurements for the functional fused indexer: per-row
device time on GB300 (CUPTI, 50 iterations, rotating input pools)
against
the Triton indexer pipeline used by vLLM for this contract. The campaign
reported a workload-weighted geomean of **4.57x**, worst row 3.87x,
across
11 measured rows (prefill lengths 122-16384, batch 1-6), after removing
two
compiler-version-sensitive fast paths and adding the cross-proxy fence
for tcgen05 operands. These historical device-only measurements do not
measure the complete Python wrapper or establish serving throughput.
See the follow-up section for separate completed-wrapper measurements.
Re-measured at the latest push on GB300 with CUDA 13.3, device time is
unchanged: 4.61x weighted against the recorded Triton times, worst row
3.85x. The 16384-token single-request row scores into a buffer separate
from the output. The default call used to allocate and free that buffer
on the stream every time, about 0.97 ms per completed eager call; it now
takes the buffer from torch's allocator and completes in about 0.16 ms,
against 0.15 ms with a caller-owned `workspace=`. Device time is the
same in all three.

| row (T, B) | Triton pipeline µs | this kernel µs | speedup |
|---|---|---|---|
| 16384, 1 | 429.6 | 97.6 | 4.4x |
| 16161, 6 | 211.8 | 33.0 | 6.4x |
| 7561, 1 | 163.6 | 31.8 | 5.1x |
| 949, 2 | 14.7 | 3.1 | 4.8x |
| 122, 1 | 6.9 | 1.7 | 4.0x |

## Correctness

Output rows are integer indices with deterministic lower-index
tie-breaking, and the kernel is **deterministic per build**: repeated
runs
return bitwise-identical output (5x repeat-equality; graphed replay ==
eager). Correctness is **validated per CUDA toolkit, and dispatch
refuses
toolkits outside `VALIDATED_CUDA_VERSIONS`** (nvcc 13.0-13.4 today, each
qualified by the full per-toolkit validation) with fallback reason
`unvalidated_toolkit` — this op is new coverage with no stock path, so
raising is the honest semantics. On the validated toolkits the output
matches an fp32 reference **bit-for-bit on every verified row**. CUDA
13.0 is served through a compiled-in workaround: its ptxas optimizer
miscompiles the kernel's warp-specialized tcgen05 UMMA loops (faults at
the default -O3, silently wrong at -O1, correct at -O0; fixed in 13.1+),
so the kernel source forces `unroll 1` on exactly those ten loops when —
and only when — the compiling nvcc is 13.0. The 13.0 build was
re-validated bit-exact on the full trigger battery at a measured ~3.5%
geomean cost on that toolkit only; 13.1+ builds compile to
byte-identical
machine code with and without the gate (SASS-diff verified), so the
table
above is unaffected. Measured under nvcc 12.9 (not validated) the
top-512
set can differ from the reference by a score-TIED boundary block at the
selection threshold (one block per row worst case, format/tail/
order/count exact) — hence refusal there; the validated list is extended
only after re-running the per-toolkit validation. The in-tree test
asserts strict reference exactness on
validated toolkits and asserts the refusal elsewhere. Scoring is fp32
accumulation with the relu applied per head before the head sum;
producer->selector ordering uses CUDA Programmatic Dependent Launch;
every
specialized internal route is backed by an exact general fallback.

## Scope and safety

- SM103 only, single-arch fatbin, no per-shape JIT.
- New API only — no existing code path changes.
- CUDA graphs: capture is served once the module has been built eagerly;
the integration test checks graphed replay == eager bitwise and records
  the capture support status per shape.

## Provenance / AI assistance

The kernel was produced by an automated kernel-search campaign and
human-reviewed before packaging: source vet (contract honesty, dispatch
coverage, scheduling-table verification, no benchmark-only tricks),
per-row verification (reference-exact on the validated toolkit) and
re-timing on SM103 silicon, and
an integration test suite covering exactness, repeatability, rejection
semantics, kill switch, `out=`, and graph capture. Benchmark values are
synthetic draws from the serve distribution class; no captured user
data.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a specialized FP8 MQA top-k option for supported SM103 devices
and CUDA toolkits, producing packed token indices.
* Added automatic backend selection, which prefers the specialized
option and falls back to the existing backend when needed.
* Exposed the FP8 paged-MQA indexer through the package API and added a
property to report the selected backend.
* **Compatibility**
* Unsupported devices, configurations, or toolkits are rejected with an
explanatory error.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Reduced wrapper submission overhead by fusing live-value validation and
packed-index conversion into private CUDA helpers. The fast path
preserves the existing positive per-row-constant weight/unit-scale
checks, graph failure behavior, output mutation/version tracking,
inactive-row padding, and view/dtype compatibility paths. Absolute
compiler selections now cache executable resolution; bare/relative
overrides retain fresh PATH lookup. Loaded-artifact provenance and
input-device capture checks remain in place.

After merging main, the stock CuTe backend also serves multi-request
batches, so every plan auto sends to the specialized kernel has an
incumbent, and auto is bounded by measurement: it resolves to
specialized for full prefill on CUDA 13.0 or 13.3 (torch build and JIT
compiler on the same release; the two mixed combinations were not
measured and are not admitted) with `max_batch_size` up to 8, a supplied
query extent (`num_query_rows`, else `max_chunk_size`) up to 16384 rows,
and prepared key pools up to 2^20 keys. The extent bounds the packed
total of query rows whether it is supplied or defaulted, so no admitted
plan has more than 16384 live rows; a plan whose total exceeds it is
refused by specialized and goes to CuTe under auto, which reports it as
on main. The region is decided from host metadata before any specialized
plan storage is allocated: a plan outside it goes to CuTe without the
specialized scratch or score workspace being requested, and specialized
state is allocated only when the specialized backend serves the plan.
Outside that region, including on the other validated toolkits, it uses
CuTe when CuTe can serve the configuration, with the caller's arguments
unchanged; explicit specialized and specialized-only configurations
remain supported. The earlier single-request bound of 4096 tokens is
gone because the two host-side costs behind it were removed: the score
buffer of a request above 2048 blocks was allocated and freed on every
call and is now owned by the plan, and the live-value check ran on one
CTA and now runs on 16. A replacement receives every prepared binding
and the incoming plan before publication, so a failed fallback leaves
the prior plan usable. CuTe remains terminal on subsequent replans.
Captures must still be discarded before replanning; eager
value-triggered fallback retains the original specialized plan for
existing, unreplanned captures.

Current-head GB300 (SM103) validation of the five CI test files, on
CUDA/nvcc 13.3 with PyTorch 2.13 and on CUDA/nvcc 13.0 with PyTorch 2.9:
**439 passed, 9 skipped** on each. Two skips cover refusal on an
unvalidated toolkit, which is inapplicable to this admitted toolkit;
five require another GPU, unavailable in this allocation; two are the
opt-in memory checker. Tests include real native launch
rejection/recovery, compiler selection and artifact provenance, live
graph predicates, positive subnormals/NaNs, saved-index mutation,
nondefault streams, binding replay, inactive capacity,
explicit/multi-request preservation, failed replacement recovery,
admitted and declined cells on each bound of the auto region (toolkit,
batch capacity, query extent, key pool), a declined plan reaching CuTe
with the caller's arguments, the plan-owned score workspace, graph
capture of a 16k-token two-request batch, a host-metadata probe that a
plan bound for CuTe requests no specialized storage, peak device memory
of an out-of-region plan equal to the CuTe plan's, the query extent
enforced on the packed total with the argument supplied and omitted, the
matched toolkit pairs, and the functional entry's default score buffer
taken from torch eagerly and under graph capture. Changed-file hooks
pass. The wrapper path was qualified on this GPU with CUDA 13.0 and
13.3; this is not new qualification of every compiler in the functional
indexer's historical allowlist.

Completed-wrapper measurements use generated signed quarter-integer FP8
inputs, H=4/D=128, top-k=512, compression ratio 4, unit K scales,
constant FP32 weights, and preallocated caller output, on GB300 with
CUDA 13.3 and PyTorch 2.13: this branch's auto against the CuTe backend
of current main, each in its own process, arms interleaved in one job on
an otherwise idle GPU. 126 cells: the sixteen single-request lengths in
an 8192-row wrapper (1, 3, 4, 63, 64, 65, 121, 122, 1024, 2047, 2048,
2304, 3072, 4096, 4097, 8192), the 11 original campaign rows, batch
capacities 1, 2, 3, 4, 6 and 8 at 256 to 16384 live tokens in even and
skewed splits, small batches in a 16384-row wrapper, key pools of 2^16
and 2^20 keys, fewer live requests than `max_batch_size`, and a
131072-token `max_context_length`. Seven alternating rounds of 32
isolated calls per arm report medians of round medians; a second run of
main's backend in the same job gives the noise floor. Eager completed
wall time includes return plus device synchronization; graph time
measures a completed replay, alone and 16 back to back; device time is
CUPTI. The table is CUDA 13.3. The comparison was repeated on CUDA 13.0
with PyTorch 2.9, where auto is also faster in every lens in every cell
(eager 1.09x to 2.12x, device 1.17x to 2.78x, graph replay 1.08x to
2.02x, each cell's latest of up to three measurements). These are not
serving throughput.

| Tokens, requests | Eager completed auto / CuTe (us) | Completed graph
replay auto / CuTe (us) |
|---|---:|---:|
| 1, 1 | 118.26 / 160.02 | 23.71 / 46.18 |
| 122, 1 | 118.42 / 162.45 | 23.95 / 47.30 |
| 2048, 1 | 121.62 / 164.42 | 26.82 / 46.40 |
| 2304, 1 | 127.01 / 161.58 | 34.13 / 49.95 |
| 4096, 1 | 137.41 / 168.34 | 39.07 / 58.42 |
| 8192, 1 | 156.64 / 197.70 | 59.10 / 92.34 |
| 16384, 1 | 274.42 / 362.69 | 154.66 / 232.91 |
| 949, 2 | 145.20 / 249.15 | 19.66 / 35.36 |
| 16371, 2 | 258.18 / 324.99 | 120.48 / 165.98 |
| 16350, 3 | 195.31 / 262.87 | 95.22 / 132.38 |
| 16302, 4 | 188.18 / 262.67 | 92.00 / 146.82 |
| 16300, 5 | 181.30 / 250.96 | 83.30 / 134.90 |
| 16161, 6 | 160.13 / 229.71 | 78.40 / 127.20 |

auto is faster than CuTe in every lens in all 126 cells: eager completed
1.17x to 1.88x, device time 1.30x to 2.85x, graph replay 1.22x to 2.11x,
graph replay back to back 1.20x to 2.67x. One single-request cell of
this run (3072 tokens in the 8192-row wrapper) has its eager gain of
1.17x inside that row's noise; it measured 1.22x, outside noise, in the
preceding run. Weighted over the 11 original campaign rows auto is 1.33x
faster in eager completed time, 1.63x in device time, 1.51x under graph
replay and 1.53x back to back. The policy is bounded to what was
measured; it does not claim a latency win for other capacities, pool
sizes, toolkits, or execution modes, and auto does not choose the
specialized kernel there. Re-checked at the latest push in three runs on
GB300 with CUDA 13.3: 75 of these cells once (the sixteen single-request
lengths, the 11 original rows, the cells on the region's bounds and
fifteen interior ones), then those 27 rows twice more with the previous
head as an extra arm. auto is faster than CuTe in every lens in every
cell of every run (in the 75-cell run: eager completed 1.09x to 2.05x,
device time 1.29x to 2.68x, graph replay 1.20x to 2.00x, back to back
1.21x to 2.30x). Weighted over the 11 original rows the device and
graph-replay gains are within 2% of the table's run (1.62x device, 1.49x
to 1.51x graph replay, 1.53x back to back), and within 1% between the
previous head and the latest push measured side by side. Eager completed
time is host-bound and varied more on a busier host: 1.26x to 1.31x
weighted over the 11 original rows, with five eager cells inside their
noise in one or two of the runs and outside it in another.

Validated commit: 2c8c0717015ba8a24ed968f6c79a037f1d47e69f. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [2fb37ae](https://github.com/flashinfer-ai/flashinfer/commit/2fb37ae52073b83f43ef7ca536e92c736bf190bf)

- **作者**: Adrian
- **时间**: 2026-12-04T02:02:35Z
- **提交信息**: ci: guard EP tests by CUDA version and fix ARM64 setup imports (#10343)

<!-- .github/pull_request_template.md -->

## 📌 Description

Split EP tests can reach the CUDA-13-only NCCL-EP and NIXL-EP runtimes
when PyTorch was built with CUDA 12, producing configuration errors
instead of useful coverage. These unsupported cases should be excluded
before the test runner plans GPU work.

Declare the requirement through the shared `require_ep_cuda13` fixture
and its dependencies. An early root collection hook deselects dependent
cases on CUDA versions below 13 before the sharding plugin exports
nodes. The affected direct, graph, release, and fault-tolerance tests
share the requirement; independent mock/unit cases and other MoE
backends remain eligible. Production backend validation is unchanged.

The ARM64/CUDA 13.4 GPU planning jobs also fail during Quack setup with
`libgomp.so.1: cannot allocate memory in static TLS block`. Import
PyTorch before Quack in the same setup-verification Python process so
its OpenMP runtime loads first. This applies the import ordering already
used by the candidate-image smoke test (#10268) to the separate
test-setup entrypoint. The shared setup script also preloads PyTorch’s
bundled OpenMP library on ARM64 so separate pytest collection and worker
processes reserve its static TLS before plugins load. Existing preload
entries are preserved; other architectures and installations without
that library are unchanged.

## 🔍 Related Issues

Follow-up to https://github.com/flashinfer-ai/flashinfer/pull/10245.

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

- [x] Tests have been added or updated as needed.

- Existing architecture/build suite: 22 passed.
- Existing sharding-plugin suite: 3 passed.
- Simulated CUDA 12.9 collection of the affected files: 65 deselected, 9
independent cases retained.
- Collection/export checks cover direct, `usefixtures`, and transitive
dependencies, plus CUDA 13/14 and an unspecified CUDA version.
- Follow-up validation: 51 focused shell-entrypoint, test-scope and
sharding-plugin tests passed; four shell harness cases verified ARM64
child-process preload inheritance, preservation of existing entries, x86
behavior and an absent bundled library. Shell syntax, changed-file
pre-commit and guardword checks passed. Actual ARM64/CUDA 13.4
collection and worker validation is pending.
- TLS setup validation: the original command reproduces an import-order
failure with stub modules; the updated shell block passes on simulated
SM100/SM103 and leaves SM90/SM107 paths unchanged. No packages were
installed by this isolated check.
- Shell syntax validation passed. Actual ARM64/CUDA 13.4 setup execution
remains to be confirmed in CI.
- Changed-file pre-commit and whitespace checks passed.

GPU transport execution was not performed locally.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_arch_and_build.py
tests/moe_ep/test_split_kernels.py`

Current-head rerun scope: run those paths through normal plan collection
and at least one worker batch on ARM64 GB200/GB300 with CUDA 13.4.
Earlier CI results cover the CUDA guards and unaffected architectures;
this ARM64-only follow-up does not request full-scope CI.

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: None for collection and host validation; SM90+ for
positive split-runtime GPU coverage; ARM64 SM100/SM103 for the Quack
setup fix.
- CUDA Toolkit: CUDA 12.x for the exclusion path; CUDA 13+ PyTorch and
toolkit for positive runtime coverage; CUDA 13.4 for the observed ARM64
TLS failure.
- Environment variables: A multi-rank launcher is required for GPU
cases; none for host checks.
- Optional packages that must be installed for the tests to run rather
than skip:
NCCL-EP/NIXL-EP runtime dependencies for GPU execution; none beyond
pytest for the isolated collection checks.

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

The fixture declares eligibility; collection performs the exclusion. No
new custom marker or test cases were added. Prepared and validated with
AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* EP tests requiring CUDA 13 are automatically excluded when the
detected CUDA version is earlier than 13. If the CUDA version is
unavailable or is 13 or later, this version-based exclusion does not
apply.
* CUDA 13 eligibility checks now cover relevant EP test suites,
including distributed, multirank, and split-kernel tests. Existing
checks for GPU count, CUDA availability, and backend requirements remain
in place.
* **Chores**
* Test environment setup on ARM64 now preloads PyTorch’s OpenMP library
when available. The kernel installation check also imports PyTorch
before checking the kernel package.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [34bcaac](https://github.com/flashinfer-ai/flashinfer/commit/34bcaacb70dd4b00f5ce018d302f351cb1287bbb)

- **作者**: Brandon Zhang
- **时间**: 2026-12-04T01:34:35Z
- **提交信息**: feat(mhc): fused full-op GLM mHC PRE kernel for SM103 behind a generic mhc_pre front (#9668)

# feat(mhc): fused full-op GLM mHC PRE kernel for SM103 behind a generic
`mhc_pre` front

## What

Adds `flashinfer.mhc.mhc_pre`, a full-op mHC (hyper-connections) pre-map
entry — projection GEMM included — and a strictly-allowlisted fused CUDA
kernel for the GLM-5.3 geometry on GB300 (SM103).

Today's `mhc_pre_big_fuse` takes the projection logits and square sums
EXTERNALLY, so a caller that wants the whole op from FlashInfer runs a
torch
GEMM + reduction and then the fused epilogue. `mhc_pre` closes that gap:

- `flashinfer/mhc.py`: the generic front
  `mhc_pre(residual, fn, hc_scale, hc_base, ..., backend=...)` with
  backends `("auto", "specialized", "big-fuse")`. Every name is a real
  implementation: `"big-fuse"` is the composable stock path (fp32
  projection GEMM computed in the front, then the existing
  `mhc_pre_big_fuse_with_prenorm` kernel, the big-fuse variant that also
  fuses the RMS square-sum — the fastest existing FlashInfer composition
  for the full op, measured per row below; it serves every shape the
  entry accepts); `"specialized"` calls
  this PR's fused kernel directly; `"auto"` (the default) only SELECTS —
  `"specialized"` when its strict allowlist serves the call, otherwise
`"big-fuse"` — and carries no behavior of its own. An explicitly
selected
backend is never silently swapped: explicit `"specialized"` outside its
  allowlist raises with the fallback reasons. Per-backend dispatch stats
  and the last fallback reasons are recorded
(`flashinfer.mhc_pre_glm_cuda.DISPATCH_STATS` /
`LAST_FALLBACK_REASONS`).
  The specialized backend is in the front's DEFAULT candidate set:
  reachable through `backend="auto"` with no opt-in, and thereby visible
  to autotune.
- `csrc/mhc_pre_glm/`: the kernel (tvm_ffi binding) — a three-arm row
  dispatcher (persistent cluster kernels for small T, a tcgen05/TMA
pipeline with programmatic dependent launch for mid/large T) selected by
  host-side token count, no syncs, no allocation (inter-phase scratch
  reuses the `layer_input` destination storage).
- `flashinfer/jit/mhc_pre_glm.py` + `flashinfer/mhc_pre_glm_cuda.py`:
JitSpec (sm_103a) and the `supported_with_reasons()` allowlist +
adapter.
- `mhc_pre_big_fuse` and every other existing entry are fully STOCK —
  unchanged signatures, unchanged behavior. The specialized kernel is
  reachable ONLY through the new generic front.

## Why

GLM-5.3's mHC residual PRE op runs once per layer per step on both GLM
serving legs (~11-15% of those legs' GPU time as a family). The kernels
frameworks actually dispatch are their in-tree TileLang mHC kernels,
which
sit on a flat ~8 µs launch/occupancy floor at small T; FlashInfer's best
existing form for the full op (projection GEMM +
`mhc_pre_big_fuse_with_prenorm`) loses the call-weighted race to them.
This kernel beats both, per row, on captured-serve-census row weights.

Measured on GB300 (CUPTI device time, 50 iters, 4 rotating
input pools; the three baseline columns come from the original grid with
ALL arms measured in the same job on the same GPU; "best FI"
is the per-row best across {v0.7.4, current main} x {`mhc_pre_big_fuse`,
`mhc_pre_big_fuse_with_prenorm`} compositions — the with_prenorm variant
won every row, on both versions, which measured within noise of each
other. The "this path" column and the derived ratios were re-measured on
SM103 silicon at the revision carrying the three review-driven
memory-ordering fixes, in a paired before/after run on one GPU and
confirmed independently on a second node to within 0.5% per row; the
cluster-scope release arrivals account for the T <= 128 deltas versus
the
previously posted numbers, and the baseline kernels are untouched by
this
PR):

| T | best FI composition (with_prenorm) | big_fuse composition | best
TileLang (vLLM/SGLang) | this path | vs best FI | vs TileLang |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 18.60 µs | 23.94 µs | 7.99 µs | 4.09 µs | 4.55x | 1.95x |
| 2 | 19.61 µs | 24.64 µs | 8.02 µs | 4.14 µs | 4.74x | 1.94x |
| 4 | 19.96 µs | 25.46 µs | 8.07 µs | 4.53 µs | 4.41x | 1.78x |
| 8 | 19.83 µs | 25.53 µs | 8.11 µs | 4.53 µs | 4.38x | 1.79x |
| 16 | 20.22 µs | 26.05 µs | 8.45 µs | 4.63 µs | 4.37x | 1.83x |
| 32 | 20.35 µs | 25.92 µs | 8.47 µs | 4.82 µs | 4.22x | 1.76x |
| 64 | 21.47 µs | 27.60 µs | 8.83 µs | 5.52 µs | 3.89x | 1.60x |
| 128 | 22.55 µs | 29.63 µs | 8.83 µs | 6.94 µs | 3.25x | 1.27x |
| 256 | 24.72 µs | 33.63 µs | 10.18 µs | 8.59 µs | 2.88x | 1.19x |
| 512 | 30.99 µs | 46.14 µs | 15.59 µs | 11.22 µs | 2.76x | 1.39x |
| 1024 | 50.32 µs | 77.01 µs | 18.20 µs | 15.73 µs | 3.20x | 1.16x |
| 2048 | 88.26 µs | 153.37 µs | 36.77 µs | 26.29 µs | 3.36x | 1.40x |
| 4096 | 163.11 µs | 288.44 µs | 65.70 µs | 47.63 µs | 3.42x | 1.38x |
| 8192 | 309.67 µs | 546.00 µs | 123.93 µs | 91.70 µs | 3.38x | 1.35x |
| 16384 | 602.77 µs | 1053.25 µs | 223.25 µs | 186.62 µs | 3.23x | 1.20x
|

Call-count-weighted geomeans over the census: **3.79x vs the best
existing FlashInfer composition (min 2.76x, winning every row)** and
**1.56x vs the per-row better TileLang incumbent (min 1.16x)**. Against
the weaker external-sqrsum `mhc_pre_big_fuse` composition the weighted
geomean is 5.41x — reported for context only; the headline is vs the
best
FI arm. The baseline columns were measured pre-fix (baseline code is
unchanged by this PR and was not re-run); only "this path" and the ratio
columns are restated. Recovering the small-T publication cost with a
transaction-count (st.async/mbarrier) protocol is the tracked follow-up
alongside the other deferred review items. Zero tolerance failures and
bitwise back-to-back determinism on
every row, every arm. (An odd-size correctness row at T=37 also passes;
it carries no census weight and is not timed into the geomeans.)

## Scope / allowlist (deliberately narrow)

The specialized backend serves exactly the GLM-5.3 geometry it was
validated on; everything else stays on big-fuse:

- `residual` of shape `(T, 4, 4096)` bfloat16, contiguous, `1 <= T <=
16384`
  (the validated token range);
- `fn` `(24, 16384)` fp32, `hc_scale` `(3,)` fp32, `hc_base` `(24,)`
fp32,
  all contiguous, same CUDA device, 16-byte-aligned bases;
- default scalar parameters only (`rms_eps = mhc_pre_eps =
  mhc_sinkhorn_eps = 1e-6`, `mhc_post_mult_value = 1.0`,
  `sinkhorn_repeat = 20` — the kernel bakes these in);
- SM103 only; under CUDA-graph capture only after the module was built
  eagerly.

Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` removes the
specialized backend from `"auto"` and makes explicit `"specialized"`
raise.

## Numerics

Validated against an fp32 reference implementing the serve math verbatim
(vLLM `mhc_pre_torch`) at the study's audited tolerance (atol 4e-3,
rtol 1e-2, matched ratio >= 0.995, max-error cap 0.05) over all 15
census
rows plus a correctness-only odd-T row: max abs error observed 0.0156
across every row (bf16-output ulp scale), all rows pass, cold and hot.
The full 20-iteration sinkhorn structure (softmax, +eps,
column normalize, then 19 x (row, column) normalizations with +1e-6
denominators) is preserved — no iteration truncation. The big-fuse
path's
numerics are unchanged stock.

## Provenance and hardening

Generated-kernel provenance: agent-generated kernel (search-campaign
winner), source-vetted (no syscalls, no host-side state beyond one-time
launch configuration, no output caching), and re-timed per workload row
on
GB300 against both baselines as above.

Hardening applied over the campaign artifact (disclosed in the source
header): every one-time `cudaFuncSetAttribute`/occupancy cache is
per-device and published only after the CUDA calls succeed, with the
lock
held through the calls and released before launch (a concurrent first
launch on another device can no longer observe a half-configured
function);
device guard at entry; launch status checked and raised through tvm_ffi.

## Evaluated alternative (not included)

A Triton implementation from a twin search campaign reached a comparable
score in its campaign environment (Triton 3.9) and passed the same
correctness and determinism battery, but regressed catastrophically at
T in {1, 256, 512} when compiled with the Triton versions current
deployable PyTorch containers ship (3.7/3.8) — its sinkhorn epilogue
kernels compile to millisecond-scale launches there (~6.7-7.8 ms and
~1.8 ms for kernels that are microseconds under 3.9). It therefore fails
the per-row bars in any environment this PR can target today and is not
included. The CUDA path also required a released-toolchain compatibility
fix:
the cache-hinted residual cp.async trapped at T=1024 on CUDA 12.9/13.0.
The current revision removes that hint and passes the focused suite on
both.

## Tests

`tests/mhc/test_mhc_pre_specialized.py` (specialized paths skip
off-SM103):

- reference parity at the audited tolerance across T in
{1, 3, 37, 64, 128, 256, 333, 512, 1024, 2048, 4096} (odd/non-row sizes
  included);
- specialized/big-fuse agreement against the same reference;
- bitwise back-to-back determinism x3 pairs at T in {1, 256, 512} (the
  programmatic-dependent-launch overlap regime);
- dispatch semantics: auto routes specialized on the allowlist and
falls back with recorded reasons off it; explicit `"specialized"` raises
  off-allowlist; explicit `"big-fuse"` never touches the specialized
module; kill switch; backend-name validation; allowlist reason coverage
  (dtype, layout, alignment).

🤖 Generated with [Claude Code](https://claude.com/claude-code)




### Released-CUDA follow-up (161366e40e0e)

The pipelined projection now uses an unhinted residual cp.async; its
weight-load cache policy and synchronization are unchanged. This removes
the released-CUDA illegal instruction reported at T=1024. Regression
coverage now includes T=1024/2048 reference checks, repeated eager
calls, and CUDA graph replay.

On NVIDIA GB300, the complete tests/mhc/test_mhc_pre_specialized.py
suite passed **38/38, zero skips**, separately with CUDA **12.9.86**
(PyTorch 25.06 container) and **13.0.88** (25.10 container).
Changed-file pre-commit checks passed. These results qualify this source
revision; the campaign performance table above is historical and has not
been remeasured in full for this change. Six public-call timing smoke
cases per toolkit also completed, but those CUDA-event measurements are
not a replacement for the historical CUPTI kernel timings. Follow-up
implemented and validated with Codex assistance.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added the `mhc_pre` API, which returns post-mix, combination-mix, and
layer-input tensors.
* Added an optimized mHC PRE path for eligible inputs on supported SM103
GPUs. Automatic dispatch uses the general backend when inputs are
unsupported or the specialized module cannot be loaded.
* Added a trace template for the full mHC pre-map, including projection.
* **Compatibility**
  * mHC PRE now requires a positive hidden size divisible by 8.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [82900af](https://github.com/flashinfer-ai/flashinfer/commit/82900af343c0ead4899ea35e42496671fe815413)

- **作者**: Brandon Zhang
- **时间**: 2026-12-04T01:16:00Z
- **提交信息**: feat(mla): SM90 all-fp8 paged MLA decode fast-path on the batch-MLA route (#9582)

## Summary

`BatchMLAPagedAttentionWrapper` has no fp8-query path on SM90: an fp8
(e4m3) packed query over the fp8 packed paged compressed-KV cache that
DeepSeek-class serves hold must be dequantised to bf16 before every
decode
call, and the wrapper then re-reads the KV cache through its in-kernel
dequant route. This PR adds a specialized SM90 all-fp8 decode kernel for
exactly that contract — 8 query heads, head_dim_ckv 512 + head_dim_kpe
64
(576-byte packed rows), page size 64, causal, uniform per-request
q_len <= 6 (the spec/MTP decode widths), bf16 output, per-tensor float
Q/KV descales — behind the batch-MLA plan/run route, with the stock path
untouched for every other call.

**Measured result (H200, 10 captured decode serve rows, weighted by
captured dispatch counts; COLD-STATE instrument, CUPTI device lens,
median of 6 independent timing repetitions per arm; see "Measurement
instrument"):**

- **vs the FlashInfer 0.7.4 RELEASE (the wrapper route from the 0.7.4
  wheel, run in a child process of the same job; the release basis):
  5.81x weighted cold, faster on 10 of 10 rows (4.33x-6.21x).**
Construction: the 0.7.4 arm is a median-of-6-repetitions measurement and
the margins are CROSS-PROCESS SAME-JOB against this kernel's in-tree arm
(whose denominator is the same job's warm single-window device reading;
that arm's warm-vs-cold and window-form deltas are bounded at <= 1.5% by
  the standalone repetition measurement, so the construction does not
  flatter the margin).
- vs the serve image's installed FlashInfer (0.6.16.post3) route — the
  serve-dispatched disclosure basis: 4.93x weighted cold, 10/10 rows
  (4.31x-5.24x). The route framing rides every FI quote on both bases:
  the incumbent is the wrapper's bf16-q-over-dequantised-KV arithmetic,
  not an all-fp8 kernel — FlashInfer has no all-fp8 route for this
contract, which is what this PR adds. (The 0.7.4 release route measured
  SLOWER than the installed 0.6.16.post3 route on every row; both bases
  are reported, labeled, never mixed.)
- **vs FlashMLA dense-fp8 (the strongest same-precision-class competitor
  kernel, driven at its own boundary with metadata untimed): 1.48x
weighted, faster on 10 of 10 rows (1.27x-1.57x cold; the warm set
reaches 1.62x on one row and is not quoted).**
- Warm-state readings are within 1.5% of cold on every row and arm — the
  margins carry no cache-residency dependence.

## The numeric-core repair (why this kernel and not its predecessor)

An earlier terminal candidate for this contract integrated on this
branch
failed magnitude screening: at 4x input stress its mismatched-element
fraction reached ~2x the dispatched incumbent's at equal output stress,
and the package was reverted under the study's pre-stated materiality
bound. Alternates from the same lineage reproduced the defect to six
decimal places — a shared numeric core, not a seed artifact. A
precision-repair campaign produced the kernel in this PR
(dual-TMA-producer warp-group launcher with P.V overlapped against the
TMA-full dependency), and it is measured clean where the predecessor
failed:

- x4-magnitude battery (run FIRST, against the death class): matched
  0.9979-0.9998 on all 10 rows with the rival kernel at 1.0 on the same
  perturbed tensors — clean, not merely passing against a dirty rival.
- Per-operand battery, 13 cells per row including the q/kv DESCALE
  SCALARS stressed one at a time: matched 1.0 on every descale cell, no
  cell exceeds the materiality bound on any operand.
- Fresh seeds, signal-scaled tolerance audit, bitwise-deterministic
  reruns: all pass. (Full records accompany the change.)

## Measurement instrument

Timing follows the study's cold-state median-of-repetitions protocol:
operand pools sized per row so the working set is several multiples of
H200's 50 MiB L2 (sub-L2 rows pooled to >= 4.4x L2; larger rows exceed
L2
by construction and are labeled as such), cache reset between timing
windows, 6 independent repetitions per arm per state with the arm order
rotated, medians of repetitions quoted. Single-window timings of kernels
in this class were found to sample persistent bimodal device states; the
repetition protocol is the mitigation, and per-arm level decompositions
ride the evidence record — in this measurement no margin-relevant cell
exhibited a second level, so the level matrix is trivial (typical =
best = median on every row) and is stated rather than omitted.

| row (B, max_kv) | this PR, cold (us) | FI 0.7.4 release, cold (us) |
vs 0.7.4 | installed FI (0.6.16.post3), cold (us) | vs installed |
FlashMLA fp8, cold (us) | vs FlashMLA |
|---|---|---|---|---|---|---|---|
| 1, 2983 | 10.18 | 48.49 | **4.33x** | 44.23 | 4.35x | 14.31 | 1.40x |
| 1, 4097 | 10.43 | 50.52 | **4.46x** | 46.72 | 4.48x | 16.33 | 1.57x |
| 1, 39753 | 17.75 | 104.33 | **5.48x** | 87.71 | 4.95x | 26.25 | 1.48x
|
| 1, 77206 | 22.78 | 150.09 | **6.21x** | 119.39 | 5.24x | 34.93 | 1.53x
|
| 1, 131092 | 29.56 | 183.53 | **5.90x** | 150.34 | 5.08x | 45.56 |
1.54x |
| 2, 77270 | 32.04 | 194.22 | **5.83x** | 151.00 | 4.72x | 43.78 | 1.36x
|
| 2, 132298 | 43.50 | 253.87 | **5.67x** | 194.64 | 4.47x | 60.90 |
1.40x |
| 5, 151937 | 100.89 | 615.63 | **5.95x** | 472.94 | 4.69x | 127.88 |
1.27x |
| 6, 246936 | 173.60 | 1101.64 | **6.20x** | 855.11 | 4.92x | 230.80 |
1.33x |
| 10, 153409 | 179.68 | 1027.85 | **5.60x** | 774.90 | 4.31x | 233.45 |
1.30x |

Weighted geomeans: **vs the FI 0.7.4 release 5.81x; vs the installed FI
route 4.93x; vs FlashMLA dense-fp8 1.48x — 10/10 rows on every basis.**
(Per-row 0.7.4 margins use the same-job cross-process construction
stated
above; the "this PR" and installed-route columns are the standalone
median-of-repetitions measurement; the small per-column denominators
differ by <= 1.5% as disclosed.)

PRECISION (part of the API contract): this is an all-fp8-compute kernel
(fp8 q x fp8 KV end-to-end, the FlashMLA dense-fp8 class) — NOT the
stock
wrapper's bf16-q-over-dequantised-KV arithmetic. The incumbent arm
therefore computes at a different precision than the candidate and the
rival; that asymmetry is inherent to comparing an added fp8 route
against
the existing non-fp8 one and is disclosed wherever the FI margin is
quoted. Accuracy is gated against an fp32 reference under the
all-fp8-class tolerance with a pre-registered allowance row whose
per-element error profile ships in the evidence record.

## Backend selection (the #5667 semantics)

`plan(..., q_data_type=float8_e4m3fn, kv_data_type=float8_e4m3fn)` on an
SM90 `BatchMLAPagedAttentionWrapper` plans the stock backend for the
exact
bf16-dequantised query and prepares this kernel when the plan matches
the
contract; `run()` dispatches it on packed (or zero-copy adjacent split)
fp8 inputs with scalar q_scale/ckv_scale descales.

**Explicit selection** is a construction-time selector on the fast
path's
own axis: `BatchMLAPagedAttentionWrapper(..., fp8q_backend=("auto",
"specialized", "dequant"))`. `"auto"` (default) is the guarded behavior
above; `"specialized"` is never silently swapped — an ineligible plan,
an
unservable call, or a kill-switched path RAISES instead of falling
through
to dequant; `"dequant"` never prepares the fast path. This is
deliberately
NOT a value in the wrapper's existing `backend=` kwarg: that enum names
PLANNER backends (fa2/fa3/cutlass/...), and the fp8-q fast path coexists
with — and falls back into — every planner, so overloading the planner
namespace would conflate two orthogonal axes. The shared
`FLASHINFER_SPECIALIZED_KERNEL_DISABLE` kill switch is honored as an
alias of the route-scoped variable below (the census records which
fired). Selector semantics are asserted in-job in the verification
record
(stock never prepares; specialized raises when unservable and prepares
on-contract; the alias disables under auto).

**Capability gap, two-sided:** at the captured contract,
`plan(q_data_type=float8_e4m3fn)` is REFUSED by both the FlashInfer
0.7.4
release and current main ("No supported planned MLA backend: ...
q_data_type torch.float8_e4m3fn is not supported", from both fa2 and
fa3) — no native fp8-q route exists on either side; this PR adds it. The
branch cherry-picks onto current main cleanly (all commits, zero
conflicts). Every other fp8-Q call
— and every call under `FLASHINFER_DISABLE_MLA_DECODE_FP8_PAGED_SM90=1`
—
is served by exact dequantisation into the stock plan. The guard is an
unscoped configuration guard (contract family + measured envelope only,
no per-shape carve-outs), fails closed, and exposes dispatch census
counters. The specialized module is `init`-ed once per device;
`run` performs no allocation and no synchronisation, with per-split
partials in a plan-owned workspace (`plan_workspace_bytes`); each launch
class requires one eager warm-up call before CUDA-graph capture (the
capture contract the dispatcher documents and tests).

## Value provenance (what is captured vs synthetic)

**Captured and carried into every measurement:** the 10 (batch,
kv-length)
decode classes of the production serve captures and their per-row
dispatch
counts (the weights). **Synthetic:** query/KV values (seeded
distributions
at serve-faithful fp8 packing and scale conventions); both arms always
receive identical tensors; value-sensitive accuracy is covered by the
batteries above.

## Design

- `csrc/mla_decode_fp8_paged_sm90.cu`: the measured kernels verbatim —
  fp8 mma (m16n8k32 e4m3, fp32 accumulate) with fp32 online-softmax and
  unit-max probability quantisation on long splits; three launcher
  families over the verbatim split plan (cp.async mma.sync for shallow
  multi-query tiles; a 2-compute-warp-group + TMA-producer kernel with
  dual 128B/64B-swizzled TMA maps over the ckv/kpe halves of the packed
  rows; a compact five-warp dual kernel at two CTAs/SM for deep
  multi-batch classes); per-split fp8 partials with fp32 M/L merged by
  the measured combine-variant selection, KV descale folded into the
  final bf16 write. tvm-ffi module surface: `init` /
  `plan_workspace_bytes` / allocation-free `run` on the caller's stream.
- `flashinfer/mla/_batch_mla/_decode_fp8_sm90.py`: dispatcher (allowlist
  guard, plan-owned buffers, descale buffers rewritten only on scalar
change, stats census, kill switch, fallback-to-stock with reasons). One
  plan-time capacity bound was updated for the repaired launcher: its
  B>=5 path uses one-page splits, so the split-workspace bound is
  min(256, pages_per_seq) (the earlier two-page bound undersized ragged
  short-kv B>=5 plans by exactly 2x and `run()` refused fail-closed —
  caught by the package's own test leg, fixed with a named regression
  test at the triggering shape).
- `flashinfer/jit/mla_decode_fp8_paged_sm90.py`: JIT spec (sm90a).
- `flashinfer/mla/_batch_mla/_wrapper.py`: the plan/run hook.
- `tests/attention/test_mla_decode_fp8_paged_sm90.py`: GPU-free
structural tests + SM90-gated reference/kill-switch/fallback/CUDA-graph
  tests.

AI assistance was used in developing this change (the kernel is
agent-generated; the integration, tests and validation were built and
run
with AI assistance and human review).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## CI

- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- not needed: targeted change behind an allowlist/new surface
-->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/attention/test_mla_decode_fp8_paged_sm90.py
tests/attention/test_deepseek_mla.py
tests/attention/test_mla_auto_backend.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an FP8-query and FP8-KV decode option for supported paged MLA
workloads on SM90 GPUs, with BF16 output.
* Added automatic backend selection, with options to use the specialized
or stock backend.
* Unsupported configurations continue through the stock backend when
possible; explicitly selecting the specialized backend reports when it
is unavailable.
* Added workspace planning and support for CUDA graph capture and replay
after warm-up.
* **Bug Fixes**
* Improved validation of input shapes, types, and scaling values across
specialized and fallback execution.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Fixed the single-request combine path so a shorter KV sequence does not
read stale split partials. Captured plan geometry (batch size, query
length and split count) is now checked before metadata writes: explicit
incompatible replans refuse, while auto preserves the old graph buffers
and warns that the previous capture must be discarded. Buffer allocation
also precedes metadata mutation. Stock handoff now checks KV/output
alignment, fallback counters increment once, and q_scale/selector
documentation matches the API.

On our H100 allocation with CUDA 13.2, all five new
stale-split/capture-geometry regression cases fail against the previous
public implementation. The repaired suite initially produced 51 passes,
one two-device skip, and two failures in the new warning-capture
assertion: the warning was emitted by FlashInfer's standalone logger but
was not attached to pytest's log handler. The final commit fixes that
test fixture only; all four 6-to-2/2-to-6 auto/explicit replay cases
then pass, including stock fallback and unchanged-buffer/output checks.
Across those runs, all 53 applicable cases pass; the two-device smoke
test remains explicitly unexecuted locally. Changed-file pre-commit
checks pass.

This preserves the documented snapshot/invalidation contract and does
not claim a new performance result. The prior approval remains recorded;
final-head external and internal CI still need to complete.

Validated commit: 2b83c65a70574732368a442145bf4fb1239a0481. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

### [29adf82](https://github.com/flashinfer-ai/flashinfer/commit/29adf82a585579b94cd978ba17decdcec023db57)

- **作者**: feih-nv
- **时间**: 2026-12-04T01:04:33Z
- **提交信息**: test(comm): bind the allreduce fusion process group to the worker's device (#10156)

## 📌 Description

Test-only. `test_trtllm_allreduce_fusion_gpu_offset` fails on the cu134
CI image (torch 2.16 nightly) with

```
RuntimeError: Expected tensor on cuda:0 but found tensor on cuda:2
```

- `_run_correctness_worker` runs on `cuda:{rank + gpu_offset}` but
initialized the NCCL process group without `device_id`, so the reference
`dist.all_reduce` rejects the tensor.
- The fix passes `device_id=device`. The other two workers in this file
already do.
- The cu130 image (torch 2.14.1) passes with and without the change
(GB200, 4 GPUs).

GB200, 4 GPUs, cu134 image,
`tests/comm/test_trtllm_allreduce_fusion.py`:

| | `gpu_offset[True-dtype0-2]` | `gpu_offset[False-dtype0-2]` |
|---|---|---|
| Before | fail | fail |
| After | pass | pass |

The two `-4` cases skip on a 4-GPU node (no room for an offset).

## 🔍 Related Issues

None.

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
      The change is in the test itself.
- [x] All tests are passing (`unittest`, etc.).
GB200, 4 GPUs, cu134: this file and nine other all-reduce test files,
182 cases, pass or skip as expected.
GB200, 4 GPUs, cu130, with the change: both `gpu_offset` cases pass. One
other case in that run,
`test_trtllm_allreduce_checkpoint.py::test_graph_replay_after_symmetric_memory_remap[1-True]`,
failed with `EADDRINUSE` when binding its rendezvous port; it does not
involve this change.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/comm/test_trtllm_allreduce_fusion.py`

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

- CI does not show this failure today. The unit shards give each worker
one GPU, so the file's multi-GPU cases skip, and the multi-GPU job's
file list does not include this file.
- The same applies to callers: a process group for a non-zero base GPU
needs `device_id` on the newer torch.

### [323def7](https://github.com/flashinfer-ai/flashinfer/commit/323def78d6de041a31ab793e93eb826cb5e9fdb3)

- **作者**: feih-nv
- **时间**: 2026-12-04T01:03:45Z
- **提交信息**: test(quantization): restore the default device after fp4 quantize tests (#10151)

## 📌 Description

Test-only. `tests/utils/test_fp4_quantize.py` and
`tests/utils/test_fp4_quantize_padding.py` call
`torch.set_default_device` and never restore it, so test files that run
later in the same pytest process create their tensors on that device and
fail.

- Each file gets an autouse fixture that restores the previous default
device after every test.
- CI is unaffected either way: it runs each file as its own batch. The
defect shows when several files share one process, e.g. `pytest
tests/utils`.

Seven quantization test files in one process, B200 (`test_fp4_dispatch`,
`test_fp4_quantize`, `test_fp4_quantize_padding`, `test_fp8_quantize`,
`test_mxfp8_dispatch`, `test_nvfp4_per_token_quantize_large_m`,
`test_quantization`):

| | Result |
|---|---|
| Before | Segmentation fault in
`test_fp8_quantize.py::test_mxfp8_grouped_quantize_matches_gemm_sfa_layout`;
the pytest process dies |
| After | 10 failed, 3069 passed |
| After, without `test_fp4_quantize_padding.py` | 0 failed, 3063 passed
|

The segfault: with a CUDA default device, `create_scale_factor_tensor`
builds its host-side tensors on the GPU and the host-compiled CuTe-DSL
conversion then dereferences device pointers.

## 🔍 Related Issues

None.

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
      The change is the test fixture itself.
- [x] All tests are passing (`unittest`, etc.).
Each of the two files passes on its own. The 10 failures left in the
combined run are the separate problem under Reviewer Notes.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/utils/test_fp4_quantize.py
tests/utils/test_fp4_quantize_padding.py`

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

Not fixed here: a second cross-file leak from
`test_fp4_quantize_padding.py`.

- The file sets `PYTORCH_NO_CUDA_MEMORY_CACHING=1` at import, so it
applies to the whole pytest process from collection on.
- CUDA graph tests that run afterwards in the same process then allocate
during capture and fail with "API call conflicts with a stream capture
sequence". These are the 10 remaining failures (CUDA graph cases in
`test_fp8_quantize.py` and `test_fp4_quantize.py`); they disappear when
the padding file is left out of the run.
- A fixture cannot undo it. A fix would run the padding tests in a
subprocess or drop the variable, which is a design choice for the test
owners.

### [a99c60b](https://github.com/flashinfer-ai/flashinfer/commit/a99c60b89c7d19149ed3e47f60aef8c674630b20)

- **作者**: feih-nv
- **时间**: 2026-12-04T01:00:36Z
- **提交信息**: fix(moe): read a linear input scale-factor row with its own stride in the CUTLASS MoE (#10149)

## 📌 Description

`cutlass_fused_moe` returns wrong results for pre-quantized input with
`swizzled_input_sf=False` when the kernel pads the scale-factor columns:

| Input | Scale-factor block | Affected `hidden_size` |
|---|---|---|
| NVFP4 | 16 elements, padded to 64 columns | not a multiple of 64 |
| MXFP8 with MXFP8 weights | 32 elements, padded to 128 columns | a
multiple of 64 but not of 128 |

MXFP8 input with MXFP4 weights is not affected: it requires `hidden_size
% 128 == 0`.

- `writeSF` indexed the linear input scale factors with the padded
column count (`padded_hidden_size / VecSize`). A linear row holds
`hidden_size / VecSize` scale factors, so every row after the first was
read from the wrong offset.
- The last rows were read past the end of the input scale-factor tensor.
- No error is raised. The NVFP4 output is finite and wrong. The MXFP8
output can also contain NaN.
- The fix passes `hidden_size` to `writeSF` for the linear read. The
swizzled read and the output block are unchanged.
- Port of the scale-factor stride fix in TensorRT-LLM
[`967789207`](https://github.com/NVIDIA/TensorRT-LLM/commit/9677892073e9)
(NVIDIA/TensorRT-LLM#22602), which fixes it inside a new row-expansion
kernel. That kernel is a perf change and is not part of this PR.

Swizzled against linear input, same data, B200, before the fix. NVFP4:

| `hidden_size` | Rows that differ (of 32) | Largest difference |
|---|---|---|
| 64, 128, 192 | 0 | 0 |
| 32, 96, 160, 224 | 31 | about 2000 |

MXFP8 with MXFP8 weights:

| `hidden_size` | Rows that differ (of 32) | Largest difference |
|---|---|---|
| 128, 256 | 0 | 0 |
| 64 | 11 | NaN |
| 192 | 24 | 3.8 |
| 320 | 29 | 9.0 |

After the fix every size in both tables matches.

## 🔍 Related Issues

NVIDIA/TensorRT-LLM#22602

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
`test_moe_nvfp4_unswizzled_input_sf` now runs with `hidden_size` 128, 96
and 160. It used 128 only, which hides the defect.
New `test_moe_mxfp8_mxfp8_unswizzled_input_sf` runs the same check for
MXFP8 input with `hidden_size` 128, 64 and 192.
Without the kernel change, 96, 160, 64 and 192 fail and both 128 cases
pass.
- [x] All tests are passing (`unittest`, etc.).
B200: `tests/moe/test_trtllm_cutlass_fused_moe.py`, 185 passed, 46
skipped.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_trtllm_cutlass_fused_moe.py`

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

- Reachable only with `swizzled_input_sf=False` and a `hidden_size` from
the table above.
- `writeSF` has two other callers. Both pass no input scale factors, so
the new argument does not affect them.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Corrected handling of linear input scale-factor layouts in fused
mixture-of-experts operations, including cases where the hidden size is
not divisible by 64.
* **Tests**
* Expanded validation across additional hidden sizes and MXFP8 input
formats, checking that linear and swizzled scale-factor layouts produce
consistent results.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [4d3159b](https://github.com/flashinfer-ai/flashinfer/commit/4d3159b03f99dcc2b5d3dcaa3c38c9dcf384d54d)

- **作者**: Adrian
- **时间**: 2026-12-04T00:52:04Z
- **提交信息**: ci: speed up FA3 compilation in the H100 image (#10352)

<!-- .github/pull_request_template.md -->

## 📌 Description

The x86-64/CUDA 12.9 CI image builds external FA3 from source with only
two compilation jobs and the full upstream kernel matrix. This makes
image releases wait for kernels that parallel-attention coverage does
not use.

Set `MAX_JOBS=32` and disable backward, SM80, and FP8 variants. Keep
Hopper FP16/BF16 forward kernels, all head dimensions, variable-length
attention, and LSE returns required by ring attention. The change is
limited to `docker/Dockerfile.ci`.

## 🔍 Related Issues

Follow-up to #10344.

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

- [x] Tests have been added or updated as needed. Existing build/import
checks were used; no new test cases were added.

Built the pinned FA3 commit `203b9b3` in
`flashinfer/flashinfer-ci-cu129:20261202-ae302c64`, with Python 3.11,
PyTorch 2.13.0+cu129, and CUDA 12.9. The local host has 32 logical CPUs
and approximately 503 GiB RAM; both containers had a 32-CPU quota and
400 GiB memory limit.

| Local build profile | Jobs | Compilation units | Wheel build time |
Sampled peak container memory |
| --- | ---: | ---: | ---: | ---: |
| Full upstream FA3 defaults | 16 | 293 | 52.5 min | 85.9 GiB |
| Hopper FP16/BF16 forward | 32 | 163 | 24.3 min | 128.6 GiB |

Both builds completed successfully with zero cgroup OOM events or
memory-limit hits. Memory was sampled from `memory.current` once per
second, so the figures are sampled peaks. Each build used a separate
clean source/build directory; filesystem caches were left intact. These
local measurements combine the variant reduction and job-count change.

Reproduction: check out FA3 commit
`203b9b3dba39d5d08dffb49c09aa622984dff07d` and its CUTLASS submodule,
then run `FLASH_ATTENTION_FORCE_BUILD=TRUE python3 -m pip wheel
--no-cache-dir --no-build-isolation --no-deps ./hopper -w wheels` with
the job count and, for the reduced profile, the three disable flags
shown in this Dockerfile diff. Timing includes wheel creation, excluding
image/dependency downloads.

- Both compiled wheels imported successfully and exposed
`return_attn_probs` on dense and variable-length public entrypoints.
- The edited Docker RUN command passed shell-syntax, environment,
architecture/CUDA-selection, and fatal-install-failure checks using
temporary stubs.
- Changed-file pre-commit and whitespace checks passed.
- A complete new Docker image and GPU numerical execution remain to be
validated. The four-H100 runtime check must use a rebuilt candidate
image.

- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_parallel_attention.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: None for wheel build/import; four H100/SM90 GPUs for
parallel-attention runtime coverage.
- CUDA Toolkit: CUDA 12.9 for the affected x86-64 image.
- Environment variables: The Dockerfile sets the measured build flags;
launch runtime coverage with four torchrun ranks.
- Optional packages that must be installed for the tests to run rather
than skip:
  The external FA3 package produced by the rebuilt candidate image.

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

Prepared and validated with AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
* Updated the H100 FA3 build configuration to allow more parallel build
jobs. The build now includes a narrower set of kernel variants, while
retaining Hopper FP16/BF16 forward kernel support. These changes apply
only to the specified CUDA 12.9 build on x86_64.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [83a6b78](https://github.com/flashinfer-ai/flashinfer/commit/83a6b78bb7a39afe898ed6c67cfa3e5a55d84af5)

- **作者**: Brandon Zhang
- **时间**: 2026-12-04T00:39:29Z
- **提交信息**: feat: LSE-emitting 'specialized' backend (SM103 CUDA) for DeepSeek-R1-geometry ragged MLA prefill (#9612)

# feat: LSE-emitting 'specialized' backend (SM103 CUDA) for
DeepSeek-R1-geometry ragged MLA prefill

## What

Adds an agent-generated CUDA kernel for the ragged MLA prefill contract
at
the DeepSeek-R1 head geometry — fp8 e4m3 q/k/v (12 heads, qk head_dim
192 =
128 nope + 64 rope, v head_dim 128), bf16 out — that ALSO emits the
log-sum-exp output (fp32 `[num_tokens, 12]`, base-2 with the bmm1 scale
in
the exponent: exactly the `return_lse=True` convention of
`trtllm_ragged_attention_deepseek`). Two surfaces route to it:

- A generalized, vendor-neutral front `ragged_attention_deepseek(...,
  backend=...)` in `flashinfer/prefill.py`, with
  `RAGGED_DEEPSEEK_BACKENDS = ("auto", "specialized", "trtllm",
  "cute-dsl")` — every name a real implementation. `"specialized"` calls
this PR's kernel directly at the front; `"trtllm"`/`"cute-dsl"` are the
  corresponding paths of the existing trtllm-named entry; `"auto"` (the
  default) only SELECTS among the named backends — `"specialized"` when
  its strict allowlist serves the call, otherwise `"trtllm"` — and
carries no behavior of its own. Signature and semantics otherwise match
  the existing entry, including the `return_lse` convention.
- The existing `trtllm_ragged_attention_deepseek` entry is fully STOCK —
  unchanged signature, unchanged backend set (`"trtllm-gen"`,
  `"cute-dsl"`), so existing integrations are untouched. The specialized
  kernel is reachable ONLY through the generic front (vendor-named
  entries never expose specialized backends).

Routing is strict and per measured row, never on average:

- `return_lse=True` non-causal calls matching a strict allowlist of
  measured serving classes route to the specialized kernel and return
  `(out, lse)`.
- Causal calls always keep the stock path (`causal_not_supported`); the
  specialized kernel has no causal route.
- `return_lse=False` calls always keep the stock path.
- Former uniform-attention bound ELIMINATED: the non-causal output is
  now normalized by the dequantized sum of the SAME e4m3 weights the PV
  numerator uses (the quantized-weight-normalization fix previously
  named here as a follow-up), making the output a ratio of identical
  quantized weights — exact on uniform rows. On the adversarial
  constant-input construction the worst output bias drops from the
  disclosed ~4.7% (re-measured 5.1%) to exactly 0 at bf16 output
  precision across a 25-point constant scan on four measured classes;
  the construction ships as a test. The LSE and the split statistics
  keep the exact pre-quantization sums — the LSE is bit-identical to
  the previous revision. On the measured serve classes the per-element
  caps (0.0016-0.0048) hold as before. The headline below is measured
  at this head on SM103 silicon.
- The specialized backend is in the front's DEFAULT candidate set:
  reachable through `backend="auto"` with no opt-in, and thereby visible
  to autotune.
- Explicitly selected backends are never silently swapped:
  `backend="specialized"` raises with the exact `fallback_reasons`.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1`. Introspection:
`DISPATCH_STATS` / `LAST_FALLBACK_REASONS`. The specialized route bails
  uniformly to the stock path under CUDA-graph capture.
- Split-KV scratch comes from the caller's `workspace_buffer` (size
query
  exported); no allocation on the dispatch path.

## Why (and the family story, told in order)

The serving frameworks call this entry with `return_lse=True`. An
earlier
agent-generated kernel for this contract won the perf race but was
LSE-free, so `auto` could never route the verbatim serve call; a
follow-up
kernel-search campaign was commissioned, seeded with that vetted winner,
to add the LSE output. The resulting kernel computes the LSE from the
same
running softmax statistics that normalize the output (no second pass)
and,
measured per-row on SM103 silicon at the ACTUAL serve call form (stock
path
of this branch, interleaved in the same job, CUPTI device time):

- vs the stock path with `return_lse=True`, measured at this head: ahead
  on all 13 allowlisted classes per-row, 1.10-13.9x in device time and
  1.15-5.2x in per-call wall time. Workload-weighted geomean over the
  full measured mix, with the causal new-tokens class counted at the
  stock path's own time: **3.2x** device time (3.20 and 3.24 in two jobs
  on different nodes) and 2.1x per-call wall time. The smallest margin
  is the largest-q class (q16128/kv66304: 1.10x and 1.15x in the two
  jobs).
- The causal new-tokens class is not served: its route assumed equal
  query and KV lengths and measured slower than the stock path, so it
  was removed and causal calls keep the stock path.
- Correctness: output passes its per-class audited tolerances on every
row;
  the LSE matches an fp32 reference to <=1.5e-3 base-2 units everywhere
  (tolerance 1.6e-3..4.7e-3 per class); bitwise deterministic across
  repeated runs on both outputs.

## Scope / allowlist

`(batch, total_q, total_kv, max_q_len, max_kv_len)` must match one of 13
measured non-causal serving classes (context chunks); fp8 e4m3
contiguous
q/k/v at the exact head geometry; finite host-scalar scales equal to the
defaults (NaN, infinities and non-numbers are declined); full window; no
sinks/sage/fp16-softmax/spcompress variants; out, lse and the workspace
must not overlap any other operand; SM103 only. Causal, off-allowlist
and
`return_lse=False` calls are untouched stock.

The specialized kernel only receives calls whose tensor operands (query,
key, value, out, lse, workspace, seq_lens and both cumulative-length
tensors) are all on the query tensor's CUDA device. A mixed-device call
keeps the stock path under `auto`, unchanged, and raises a `ValueError`
naming the operands under explicit `specialized`.

## Disclosures (read before relying on edge regimes)

1. **fp8-P concentration limitation (non-causal)**: the LSE-exactness
   design sums pre-quantization fp16 exponentials, so on adversarially
   concentrated attention (single dominant key / sink-like inputs) the
   OUTPUT error grows. Re-measured with the quantized-weight normalizer:
   the crafted single-hot-key probe measures 0.0156 abs vs 0.0078 stock
   (was 0.109 before the normalizer fix), and the clamped heavy-tail
   probe now matches or beats the stock path on the same inputs. The
   regime stays disclosed: concentrated adversarial constructions can
   still roughly double the stock path's output error (LSE stays
   accurate). A full numerator-residual fix that removes the regime
   entirely was prototyped and measured at ~30% net latency at the
   serve mix; it is not shipped.
2. **LSE accuracy discontinuity at kv=256**: rows with runtime
   `max_kv_len <= 256` take an exact-LSE epilogue kernel; above it the
   fast-path LSE applies. The band 256 < kv <~ 2k is not covered by the
measured classes; a kv=1024 probe measured LSE error 8.0e-4 (within the
   1.6e-3 class tolerance) and output parity with stock.
3. **Racecheck note**: the shipped kernel synchronizes the cluster
before
the paired 2-CTA tcgen05 allocation, which silences the
compute-sanitizer
   racecheck hazard reported against the earlier revision of this kernel
family (this supersedes any prior "no code change applicable" wording).
4. **Withdrawn earlier candidate**: an earlier-round candidate of the
   campaign was withdrawn for correctness defects (seed-dependent
causal-tolerance violation, a finite-input fp16 saturation hazard, and
   a missing cross-CTA sync) and contributes to no claim here. The
   campaign's own evaluation figures predate the review changes and are
   not quoted.

## Tests

`tests/attention/test_mla_ragged_prefill_lse_specialized.py`: out + LSE
correctness vs an fp32 reference at measured classes, an adversarial
uniform-attention constant-input scan (bias must stay at exact-ratio
level), per-measured-row dispatch semantics (`return_lse=False` stays
stock;
causal calls stay stock, including capacity-sized buffers whose live
query
length is shorter than the KV length;
off-allowlist raises on explicit backend), kill switch, determinism, and
the capture-bail guard; SM103-skip guards keep other runners collecting
cleanly. Host-guard regressions run without a GPU from tensor metadata:
each operand on the host and on a second CUDA ordinal, NaN, infinite and
non-numeric scales, aliasing, and non-integer size arguments, under
`auto`
and `specialized`, plus a check that `auto` hands each such call to the
stock entry with its arguments untouched.

## Provenance / AI assistance

The kernel was produced by an automated kernel-search campaign seeded
with
the previously vetted LSE-free winner, then source-vetted twice
(independently), re-timed per workload row on SM103 silicon with
the incumbent measured live in the same job, and battery-tested (fresh
seeds, value-magnitude scaling, graph capture, out-of-distribution
probes)
before packaging. Benchmark values are synthetic draws from the serve
distribution class; no captured user data.

🤖 Generated with [Claude Code](https://claude.com/claude-code)



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a specialized ragged DeepSeek attention backend for supported
SM103 workloads, with automatic fallback to existing implementations
when inputs are unsupported.
* Added a unified backend option to select automatic, specialized,
TRT-LLM, or CuTe DSL execution. Explicitly selecting the specialized
backend reports an error when a call cannot use it.
* Supported calls can return attention outputs and log-sum-exp values. A
workspace-size query helps determine the required caller-provided
workspace. The specialized path supports eligible FP8 inputs and returns
BF16 outputs with FP32 log-sum-exp values.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Fixed runtime KV extent handling on the fixed routes: producer tiles are
bounded by live KV length, empty splits write neutral partials, and
inactive V rows are cleared after TMA completion before PV
multiplication. All 18 tests passed on GB300/CUDA 13.0 with zero skips.
All nine new inactive-tail regressions pass on this commit and fail on
the prior public code, including poisoned inactive capacity with finite
active data. A first validation attempt lacked CCCL headers for the
stock fallback; the repaired environment passes the complete suite.

Validated commit: ec4d7fff4ef1a95c9ee3950270f60604c9a1aeb5. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

Later commits removed the causal class and restored two-CTA speed with a
restricted release fence on the cluster arrives: 21 tests passed with
zero skips on SM103 silicon/CUDA 13.3 at
6d1041b56b6869d6a3b216e6bccca7bcdd7c9993.

A further commit made the host guard require same-device operands and
finite matching scales: 105 tests passed with zero skips on SM103
silicon/CUDA 13.3 at the latest push, outputs on the 13 allowlisted
classes are bit-identical to the previous head, and the per-class
speedups above were re-measured unchanged.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [f7ed40b](https://github.com/flashinfer-ai/flashinfer/commit/f7ed40bf77396f5078a8f4c43695a5afb4698c74)

- **作者**: Mingyang Wang
- **时间**: 2026-12-04T00:37:18Z
- **提交信息**: fix(mla): check CUDA capture on the plan device (#10260)

<!-- .github/pull_request_template.md -->

## 📌 Description

Batch-invariant sparse MLA plans can run on a device other than the
caller’s current CUDA device. The list validation guard used the
caller’s device, so it could attempt a host read during capture on the
plan’s stream or reject eager validation when only the other device was
capturing.

Use the existing `capturing(device)` helper for the validation guard.
Add a two-GPU regression that exercises both capture states through
`SparseMLAPlan.run()`.

## 🔍 Related Issues

Follow-up to #9666 and its [capture validation
thread](https://github.com/flashinfer-ai/flashinfer/pull/9666#discussion_r4637645368).

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/batch_invariant/test_mla_sparse.py`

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

On two B200 GPUs, both regression cases failed on the original #9666
head and passed with this identical two-file patch. The existing
same-device capture and unsupported-flag test passed on the patched PR
head. Changed-file pre-commit hooks pass on the follow-up base.

The public runner’s GPU configuration does not cover the two-B200
regression. AI assistance was used for the change and verification.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Sparse MLA plans now reject host-side list validation when CUDA graph
capture is active on either the caller’s current stream or the plan
device’s current stream. This applies even when capture is active on a
different device from the caller. An error is raised before list
validation begins.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [d1eb103](https://github.com/flashinfer-ai/flashinfer/commit/d1eb103aab340b06562f893017524576480a3182)

- **作者**: Jimmy Zhou
- **时间**: 2026-12-04T00:36:54Z
- **提交信息**: test: fix stale and arch-ungated unit tests found by v0.7.5rc1 CI (rebase of #9425) (#9842)

## Description

Replaces #9425 by @kahyunnam, rebased onto current main. GitHub refused
our push to the original branch because the update carries
`.github/workflows` changes from main. The commit keeps Ka-Hyun as its
author.

Most of #9425 is already on main in another form:
- The `cake_rmsnorm_nondet_train` docstring fix is no longer needed:
main removed that module with the CAKE training kernels (#9326).
- `test_cudnn_native_log2.py`, `test_cudnn_prefill_paged_cu_seqlens.py`
and `test_cudnn_ragged_shape_override.py` are already fixed on main.

Two fixes are left. Both tests still fail on main:

- `tests/gdn/test_cake_gdn_prefill_gpu.py`:
`test_public_cake_gdn_prefill_short_tiles_initial_state_off_16_bytes_matches_aligned`
passes an `initial_state` that is not 16-byte aligned. Only the sm_107a
kernel supports that (#8982). On SM100 and SM103 the launch raises a
sticky `misaligned address` error, so every later GPU test in the file
also fails. The test now skips unless the GPU is sm_107a.
- `tests/cpu/attention/test_paged_query_lengths_contract.py`: `import
flashinfer` starts CUDA whenever a GPU is visible, so
`test_no_cuda_initialization` fails on GPU machines. The test now
records whether CUDA was already started after the import, and only
fails if the test itself starts it.

## Related

Closes the work in #9425. Found by the v0.7.5rc1 release validation.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Updated GPU test coverage to account for differences between supported
hardware architectures, while retaining checks for output and
final-state consistency on the applicable architecture.
* Adjusted CUDA initialization checks to accept environments where CUDA
was already initialized before the relevant imports completed, as well
as environments where it remains uninitialized.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Ka-Hyun Nam <kahyunnam@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [43261c4](https://github.com/flashinfer-ai/flashinfer/commit/43261c4d1412eb5a1a2644a3f1c774c3b9315041)

- **作者**: Chunan Zeng
- **时间**: 2026-12-04T00:30:47Z
- **提交信息**: feat(rubin_mtp): DCP masking and BF16 output for the native-row MLA decode (#10321)

## Summary

This PR lets the native-row Rubin MTP MLA decode from #6527 run one rank
of decode context parallelism (DCP) on SM107.

- **DCP masking.** `prepare_native_mla_decode(..., cp_world=, cp_rank=)`
compiles the kernel for one rank of a cyclic KV shard, where rank-local
key `k` is global key `k * cp_world + cp_rank`.
- The launcher takes a new trailing `causal_seqs` argument: the global
per-request KV lengths, contiguous int32 `[B]`.
- The per-element causal bound becomes `min(K, ceil(max(global_len -
cp_rank - q_len + 1 + q_tok, 0) / cp_world))`.
- Tile classification still uses the rank-local `K`. The DCP bound is
never below `K - q_len + 1`, so the set of masked tiles stays a
superset.
- `global_len` travels in the `block_split_kvs` slot, which the native
kernel does not otherwise use.
- **BF16 output.** `out_dtype="bf16"` is added. DCP merges the per-rank
partials by LSE, and FP8 partials roughly double the merged error (rel
L2 0.0063 vs 0.0038 for BF16).
- `_store_empty_output` now writes the output dtype instead of always
writing FP8.
- **Row-strided page tables** (unit column stride, `stride(0) >=
max_pages` when B > 1) are now accepted. sglang's CUDA-graph page table
is a column slice of a wider buffer.
- **fp16 softmax fix.** The `fp16=True` path now guards `row_max ==
-inf` as the FP32 path already did. Without the guard, a row with no
visible key comes out NaN. Such rows already occur when K < q_len, and
DCP makes them common on ranks that hold few keys.
- **Guards.** A kernel built with both variable split budgets and DCP is
rejected at trace time, since DCP uses that slot. The warp reducer no
longer receives the slot unless split budgets vary.

With `cp_world=1` and `out_dtype="fp8"` (the defaults), the kernel is
unchanged.

## Motivation

Kimi-K3 verify on SM107 runs H96 with DSpark q_len 8 under DCP8. Today
that goes to the monolithic CuTe DSL kernel. Inside the native-row
kernel's M256 tiles, the softmax-correction skip (`correction=8`) is
close to free, and it makes the kernel faster than monolithic DCP from
24 requests per rank upward. sglang will dispatch to it through an
opt-in env var; that PR is linked below.

Kernel time on SM107, as native (BF16 out, correction 8) / monolithic
DCP time. H96, q_len 8, FP8 KV, page 64, CUDA-graph replay:

| batch | 16K local KV | 4K local KV |
|---|---|---|
| 16 | 0.97 | 1.09 |
| 24 | 0.85 | 0.92 |
| 32 | 0.84 | 0.93 |
| 48 | 0.83 | 0.85 |
| 64 | 0.83 | 0.83 |

BF16 output costs the same as FP8.

**Accuracy.** In an 8-rank cyclic shard plus LSE merge against an FP32
full-KV reference, merged rel L2 is 0.00379 and LSE difference is 0.
Fully masked rows match. These numbers are identical to monolithic DCP
through the same merge. Shifting the DCP bound by +64 or −3 breaks the
result (rel L2 0.76 and 1.09).

## Tests

- **New `test_native_dcp_merge`**:
- Each case runs a 4-rank cyclic shard with an LSE merge, compared with
an FP32 full-KV reference.
- Global lengths include fully masked query rows and a rank that holds
zero keys. Every rank's rows with no visible key must return LSE `-inf`
and output 0.
- The page table is row-strided, and the workspace is filled with
garbage before the run.
- Cases: the auto, preferred and fallback branches; `splits=4` with the
shared and the warp reducer; fp16 softmax on preferred and auto; FP8
output; and `q_len=4`, which leaves a partial row tile.
- **New `test_native_dcp_metadata` and
`test_native_prepare_rejects_options`** (host only). They check
`causal_seqs` presence, shape, dtype, contiguity and alignment; an
output dtype that doesn't match the preparation; table column stride and
row overlap; and invalid `cp_world`, `cp_rank` and `out_dtype`.
- **Updated:** `test_native_prepared_rebinds_buffers` expects the new
trailing launcher argument.

On SM107, `tests/attention/test_rubin_mtp_native.py`: 43 passed in the
non-live set. The live-graph set passed 48 before the review fixes, none
of which touch its non-DCP path. The new fp16, warp-reducer, alignment
and `out_dtype` cases each fail on the code before their fix.

sglang dispatch: https://github.com/sgl-project/sglang/pull/54911

🤖 Generated with [Claude Code](https://claude.com/claude-code)



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **New Features**
- Added context-parallel support for Rubin MTP attention, with
configurable rank settings and causal-sequence metadata.
  - Added FP8 and BF16 output options for the native adapter.
- Added validation for context-parallel metadata, output types, and
page-table layouts.
- **Bug Fixes**
- Corrected causal key bounds and empty-output initialization in
context-parallel execution.
- Variable split-KV is now rejected when context parallelism is enabled.
- **Tests**
- Added coverage for context-parallel decoding, output merging, and
invalid configurations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4871
- **最后更新**: 2026-12-05T03:11:45Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35027
- **最后更新**: 2026-12-05T01:00:25Z

## 提交统计

- **昨日提交总数**: 8
- **提交者数量**: 7
- **主要提交者**: Daniel Luan, Zibin, Ishtiaq Ahmed

## AI分析总结

## huggingface/diffusers 昨日提交分析（第1/1批，共8条）

**1. 主要更新类型**
- Bug修复：4条（Cosmos3混合精度策略解析、group offloading缓冲区数据丢失、LoRA加载默认格式、CI问题）
- 功能新增：1条（Comfy Kitchen INT8注意力后端）
- 文档更新：2条（docstring参数修正、代码示例解析修复）
- 持续集成：2条（OIDC令牌与社区流水线镜像迁移）

**2. 关键变更点与项目方向的关系**
- **新增 Comfy Kitchen INT8 后端**直接扩展了 diffusers 的注意力后端生态，与项目支持多后端、多量化方案的方向一致，并配套文档与测试。
- **group offloading 修复**是重要正确性修复：磁盘卸载曾用未初始化的 `torch.empty_like` 替换张量，导致不经过 forward 的缓冲区（如 VAE 的 batch norm 统计量，被 FLUX.2 流水线读取）变成垃圾值；现改为保留缓冲区数值，并在 `__init__` 中预先构建 `cpu_buffer_dict`。
- **Cosmos3 修复**改为在模块实例上查找 `load_config` 而非类，使 `torch.compile` 的 `OptimizedModule` 等属性转发包装器能正确解析检查点混合精度策略。
- **LoRA 修复**使 `load_lora_adapter` 默认使用 safetensors 加载，符合安全与性能最佳实践。
- 文档与 CI 变更属于低风险维护，提升可维护性与自动化可靠性。

**3. 对项目的影响和潜在意义**
这些提交整体上强化了项目的稳定性与性能边界：磁盘卸载修复避免了静默的数值错误，直接影响大模型推理质量；INT8 后端降低显存与延迟；LoRA 默认格式提升安全性；CI 与文档修复减少维护摩擦。项目正朝着"更可靠的内存优化 + 更多量化后端 + 更严谨的测试覆盖"的方向演进。

**4. 值得关注的技术点**
- 通过**模块实例而非类**解析配置，是一种兼容 `torch.compile`、DeepSpeed 等包装器的通用技巧。
- **卸载策略中参数与缓冲区的区分处理**：参数可重新加载，缓冲区若无 forward 调用则永不恢复，必须保留在卸载设备上。
- 回归测试的演进方式：先覆盖 `use_stream` 参数化，再改为"有/无卸载输出对比"，验证思路更严谨。
- INT8 后端对不支持输入显式抛错，体现了防御式设计。

**5. 结合 README 的项目背景影响**
README 表明本仓库是 HuggingFace 的扩散模型库，采用 Apache 2.0 协议，强调开放与可复现。上述提交在不改变核心 API 的前提下，提升了底层内存管理与量化推理的正确性，使研究者与生产用户能更放心地在资源受限环境下运行 FLUX.2、Cosmos3 等大型流水线，同时通过后端扩展与文档修复降低了社区贡献门槛，有助于项目生态的持续健康增长。

## 详细提交记录

### [f982295](https://github.com/huggingface/diffusers/commit/f982295e2833b737f19b48de06cf1311aafb7462)

- **作者**: Ishtiaq Ahmed
- **时间**: 2026-12-04T18:27:27Z
- **提交信息**: [docs] Fix docstring parameters that functions don't take (#15466)

Fix docstring parameters that functions don't take

### [0a52e87](https://github.com/huggingface/diffusers/commit/0a52e871af8bb5cce79deb4b8ee4c5349a35ec1d)

- **作者**: Yiming Zhao
- **时间**: 2026-12-04T18:14:30Z
- **提交信息**: [Cosmos3] Read checkpoint mixed-precision policy through wrapped transformers (#15480)

* [Cosmos3] Read checkpoint mixed-precision policy through wrapped transformers

Look up load_config on the module instance instead of its class.
torch.compile's OptimizedModule and other attribute-forwarding wrappers
expose the original module's load_config, so the checkpoint policy
resolves through them.

* [Cosmos3] Test checkpoint policy resolution through torch.compile

Move the regression test into test_cosmos3.py as a single pipeline test
that uses the real Cosmos3OmniTransformer.

### [dde4fd8](https://github.com/huggingface/diffusers/commit/dde4fd827d673d4f89630df69e9b6badd5966bdd)

- **作者**: Daniel Luan
- **时间**: 2026-12-04T17:52:57Z
- **提交信息**: [docs] Fix three English code examples that fail to parse (#15441)

Co-authored-by: Claude Code <noreply@anthropic.com>

### [2232c16](https://github.com/huggingface/diffusers/commit/2232c162e3523792bd0d0b9f6b014583076faad8)

- **作者**: klin
- **时间**: 2026-12-04T13:29:12Z
- **提交信息**: [group offloading] Keep buffer values when offloading to disk (#15333)

* [group offloading] keep buffer values when offloading to disk

Disk offloading replaced every offloaded tensor with an uninitialized
torch.empty_like tensor. Buffers read without calling the module's
forward (e.g. a VAE's batch norm running statistics read by the FLUX.2
pipelines) are never onloaded, so they held garbage. Keep buffer values
on the offload device, as memory offloading does, and add a regression
test.

Signed-off-by: Lin, KuanTing <Kuanting.Lin@amd.com>

* [group offloading] build the buffer copies at init, cover streams in the test

Build cpu_buffer_dict in __init__ next to cpu_param_dict instead of
lazily, fix the comments (buffers are not always small), and parametrize
the regression test over use_stream.

Signed-off-by: Lin, KuanTing <Kuanting.Lin@amd.com>

* [group offloading] compare outputs with and without offloading in the buffer test

Signed-off-by: Lin, KuanTing <Kuanting.Lin@amd.com>

---------

Signed-off-by: Lin, KuanTing <Kuanting.Lin@amd.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [ebda33e](https://github.com/huggingface/diffusers/commit/ebda33e685f9f42605be3dc4efa963b5c1c9f716)

- **作者**: Zibin
- **时间**: 2026-12-04T12:26:33Z
- **提交信息**: Add Comfy Kitchen INT8 attention backend (#15448)

* Add Comfy Kitchen INT8 attention backend

* Update attention_backends.md

* Raise on unsupported Comfy Kitchen attention inputs and add tests

* Keep Comfy Kitchen attention tests in testing_utils/attention.py only

### [eeac7c8](https://github.com/huggingface/diffusers/commit/eeac7c817dc16f5b65ab3bcbedd05f3c98a3055b)

- **作者**: Sayak Paul
- **时间**: 2026-12-04T08:36:36Z
- **提交信息**: ci: fix how module names are rendered and oidc token skip (#15421)

### [14e2f24](https://github.com/huggingface/diffusers/commit/14e2f24ba255f2f1c1bc5938962add886b99656f)

- **作者**: Sayak Paul
- **时间**: 2026-12-04T08:21:46Z
- **提交信息**: ci: shift community pipeline mirror to use oidc. (#15357)

shift community pipeline mirror to use oidc.

### [938d2b9](https://github.com/huggingface/diffusers/commit/938d2b934b85c03ce64d4936a8dbc9d154544403)

- **作者**: Mert Kaya
- **时间**: 2026-12-04T05:03:24Z
- **提交信息**: [LoRA] load safetensors by default in load_lora_adapter (#15468)

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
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


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13466
- **最后更新**: 2026-12-05T02:06:06Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39416
- **最后更新**: 2026-12-05T03:37:43Z

## 提交统计

- **昨日提交总数**: 98
- **提交者数量**: 57
- **主要提交者**: Zhuofeng-Li, pachi33, Shangming Cai

## AI分析总结

# sgl-project/sglang 昨日提交合并总结（共 98 个提交）

## 1. 主要更新类型分布
性能优化占比最高（约 30 余条），涵盖内核融合、内存管理、调度与并行通信，其中 LoRA MoE 九连发系列为核心；功能新增约 20 条，涉及新模型支持、路由器、KV 缓存、LoRA MoE 基础设施与分布式能力；Bug 修复约 15 条，集中在扩散模型、路由、注意力并行、PD 分离与测试稳定性；其余为重构、CI/测试、文档与依赖固化。

## 2. 关键变更点
- **多模态/扩散模型大幅扩展**：pi0.5、FLUX.2、SANA-WM、ming、muse-spark 等获得 checkpoint 校验、LoRA 修复、NVFP4 量化、内核融合与去噪优化；去噪按 ragged 前缀分组、VAE 全上下文分块 attention（2048px）解决长序列视觉瓶颈，扩散推理已与 LLM 并重。
- **LoRA MoE 全栈链路成型**：从行缩放 FP8 CuTeDSL GEMM、路由量化器、SM100 块缩放内核，到 FP8 scale 变体、量化专家接入、Marlin 执行调优与 GEMM 排队，补齐了量化 LoRA + MoE 这一高价值场景。
- **新模型与多硬件并进**：新增 Nemotron 3.5 Parse；DeepSeek V4/V4.1、GLM-5.3、Kimi-K3、minimax-m3.1、Qwen4（含 35B-A3B cookbook）获得专属调优；硬件覆盖 NVIDIA SM80–103、AMD gfx942/950 FlyDSL、Intel XPU/Conv1D、MLU、NPU 与 Apple MPS。
- **分布式与 PD 分离加固**：KVShard 支持 Mooncake、linker 顶层并行与异步预取、attention-DP 跨 rank GC 合并、CP 传输策略层边界契约、NIXL 上 prefill_complete 解码分配、TP/CP rank 释放一致性、sgl-router 在流式/缓冲 PD 响应中保留路由专家。
- **生产化基础设施**：路由网关 strict 模式、前向指标加入 iteration_id、调度器每请求仅查询一次外部存储、diffusion 延迟对比 CI，以及 aiter、monokernels 依赖 pin 固化。

## 3. 对项目的影响
扩散生态成熟使 SGLang 有望成为"LLM+生成式视觉"统一推理入口；LoRA MoE 落地让用户以量化专家加适配器实现低成本定制推理，扩大市场竞争力；PD 分离与 router 修复提升长上下文、高吞吐生产部署的稳定性，减少专家路由信息丢失导致的输出质量退化；跨硬件测试与依赖治理降低回归风险，利于企业级采纳。

## 4. 值得关注的技术点
`device::math::rcp_nr_ftz` 快速倒数内核在 routed_quant 中的应用，是典型的低精度推理数值优化；Marlin MoE JIT 按调用方权重量类型编译以缩减内核体积；**E8M0 尺度在 EPLB 专家迁移中的保留**是 FP8 MoE 正确性的关键易错点；CuTeDSL 与 Marlin 两套 FP8 GEMM 路径并存，配合 LoRA 执行顺序调优，体现精细的 kernel 流水线设计；AI agent（Claude、Cursor 等）已深度嵌入提交流程。

## 5. 总体意义
结合"快速推理"定位，可见三条清晰轨迹：推理品类扩张（扩散与 LLM 并驾齐驱）、性能逼近硬件极限（跨厂商内核级调优）、生产就绪度提升（网关、可观测、CI 与依赖治理）。SGLang 正从高性能推理引擎成长为覆盖多模态、多硬件、可运维的大规模推理基础设施，向"量化 + 适配 + 分离式部署"一体化平台演进，巩固其在开源推理框架竞争中的技术领先身位。

## 详细提交记录

### [bba8211](https://github.com/sgl-project/sglang/commit/bba821131e513e5707b2d72159a27e0bef80bb33)

- **作者**: Richard Wang
- **时间**: 2026-12-04T23:03:31Z
- **提交信息**: [Fix] diffusion/pi05: Validate and use bundled checkpoint tokenizers (#52944)

Co-authored-by: Mick <mickjagger19@icloud.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [dba7e1d](https://github.com/sgl-project/sglang/commit/dba7e1dd5d0e8651618abeb31b8da2d822606df5)

- **作者**: Chunan Zeng
- **时间**: 2026-12-04T23:01:46Z
- **提交信息**: [Perf] kernels: add device::math::rcp_nr_ftz and use in inkling2 routed_quant (#52630)

### [b500bea](https://github.com/sgl-project/sglang/commit/b500bea1b0e86eb1a3fd177ea70884bcd81bdb58)

- **作者**: Trevor Morris
- **时间**: 2026-12-04T22:44:54Z
- **提交信息**: [Perf] gc: Run full collections together across attention-DP ranks (#51350)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [783c420](https://github.com/sgl-project/sglang/commit/783c420329433f8515953c8915ad6911f3466b5c)

- **作者**: Bojiang Li
- **时间**: 2026-12-04T22:42:57Z
- **提交信息**: [Feat] router: Add strict local OpenAI lowering for gateway deployments (#55063)

Signed-off-by: Bojiang Li <327132355+bojiang-li@users.noreply.github.com>

### [977cd48](https://github.com/sgl-project/sglang/commit/977cd488510785ac829dde1e46c2d38f1198125f)

- **作者**: metamergebot
- **时间**: 2026-12-04T22:40:05Z
- **提交信息**: [Feat] mem_cache: Tell the KV pool which requests a retraction backup is about to copy (#54644)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: xiezhq-hermann <xiezhq-hermann@users.noreply.github.com>
Co-authored-by: Zhiqiang Xie <zqx@meta.com>

### [f3fb950](https://github.com/sgl-project/sglang/commit/f3fb95010319ff95be939779887f280a3c95f0f0)

- **作者**: Shuwen Wang
- **时间**: 2026-12-04T22:30:31Z
- **提交信息**: [Fix] test: Update three unit-test fakes to what main now reads (#55427)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [95fd438](https://github.com/sgl-project/sglang/commit/95fd43809d1a9247f6eb9a7b78aaf62a8ce4ca19)

- **作者**: zijie
- **时间**: 2026-12-04T21:41:29Z
- **提交信息**: [Chore] [AMD] monokernels: Pin sgl-amd-mono at f7dbb64e (#55438)

Co-authored-by: Zijie Chen <300606707+zijiecode@users.noreply.github.com>

### [af1ba23](https://github.com/sgl-project/sglang/commit/af1ba2390b9c9d3dd5dd3803e83cdf51ba3e0264)

- **作者**: Cheng Wan
- **时间**: 2026-12-04T21:31:50Z
- **提交信息**: [Refactor] layer-boundary: Carry CP transport policy in edge contracts (#55151)

### [a77c738](https://github.com/sgl-project/sglang/commit/a77c7388cad8308c0a1fda67e8ce9fe0c5cd000d)

- **作者**: Cheng Wan
- **时间**: 2026-12-04T21:30:42Z
- **提交信息**: [Refactor] deepseek-v4: Resolve MoE reduction policy per model (#55123)

### [da7c540](https://github.com/sgl-project/sglang/commit/da7c54001d73095cbdc9411fe95207eb220127d8)

- **作者**: Cheng Wan
- **时间**: 2026-12-04T21:29:10Z
- **提交信息**: [Fix] layer-boundary: Reject sliced residuals at attention-ended stack exits (#55122)

### [6cde0e9](https://github.com/sgl-project/sglang/commit/6cde0e9017734940c94d91eeb8ed4f3df511a454)

- **作者**: Cheng Wan
- **时间**: 2026-12-04T21:28:02Z
- **提交信息**: [Refactor] layer-boundary: Resolve prepared branch connections before binding (#55121)

### [da5337f](https://github.com/sgl-project/sglang/commit/da5337f062e10f425080433b66e2d6faeeecfca0)

- **作者**: Cheng Wan
- **时间**: 2026-12-04T21:26:55Z
- **提交信息**: [Refactor] layer-boundary: Resolve linear stack connections before binding (#55120)

### [ebb2a41](https://github.com/sgl-project/sglang/commit/ebb2a41ae0f294bd78262e7a16dde8f5c1af5273)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-04T21:23:45Z
- **提交信息**: [Fix] muse-spark: Set use_fused_w4a16 in the Marlin inactive-routes test (#55430)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e4e59d1](https://github.com/sgl-project/sglang/commit/e4e59d190fe7745b72523f37ba663bf84544e438)

- **作者**: Weiliang Liu
- **时间**: 2026-12-04T21:16:59Z
- **提交信息**: [Perf] [NVIDIA] deepseek_v4: Add mHC/RMSNorm PDL triggers and skip redundant MegaMoE fork (#54951)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [938b3e0](https://github.com/sgl-project/sglang/commit/938b3e00dc6ff28c3fffe33d0f9f86eedc0ee4b5)

- **作者**: Weiliang Liu
- **时间**: 2026-12-04T21:16:40Z
- **提交信息**: [Perf] dspark: Remove dead draft_cache_loc strided copy (#54952)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [3f85a4d](https://github.com/sgl-project/sglang/commit/3f85a4d36a7c8ba06847b25a3ed042e4479e9699)

- **作者**: ybyang
- **时间**: 2026-12-04T20:25:04Z
- **提交信息**: [Fix] engram: Mark the DP exchange lookup in prefill graphs so a sparse-DP step falls back to eager (#55022)

### [485bbd3](https://github.com/sgl-project/sglang/commit/485bbd3f9093d691f7b35443a31eec39885c605e)

- **作者**: chunxiaozheng
- **时间**: 2026-12-04T19:56:40Z
- **提交信息**: [Feat] linker: Support async lookup in prefetch mode (#48820)

Signed-off-by: chunxiaozheng <1179548172@qq.com>

### [7369a4b](https://github.com/sgl-project/sglang/commit/7369a4be9fc1780f75925fccd540453cbe6b65fb)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-04T19:44:04Z
- **提交信息**: [Feat] model: Support Nemotron 3.5 Parse (#47500)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1761039](https://github.com/sgl-project/sglang/commit/1761039a47bf67d7575d5d96a43a3d63914df781)

- **作者**: Kangyan-Zhou
- **时间**: 2026-12-04T19:42:51Z
- **提交信息**: [Fix] sgl-router: Honor remembered image placement in reorg cache routing (#52015)

### [ab5f754](https://github.com/sgl-project/sglang/commit/ab5f75445782d7ab5f867f5618bc50171163218b)

- **作者**: Avaya
- **时间**: 2026-12-04T19:15:26Z
- **提交信息**: [Fix] diffusion: LoRA rank-0 download hang, QKV LoRA slicing, IPC sync state (#46129)

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1f4259a](https://github.com/sgl-project/sglang/commit/1f4259aa51da3c9cbf703460767271af20b6b979)

- **作者**: Mick
- **时间**: 2026-12-04T18:49:06Z
- **提交信息**: [Feat] diffusion: Load community GGUF transformers by their checkpoint names (#55205)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [246c336](https://github.com/sgl-project/sglang/commit/246c3360bc1ccc391cb03f17805444ba2e96de3d)

- **作者**: Chunan Zeng
- **时间**: 2026-12-04T18:47:31Z
- **提交信息**: [Perf] dsa: Split prims_ts prefill attention by rows across head-sharded ranks (ShardQ) (#53167)

Co-authored-by: BBuf <1182563586@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [882eeba](https://github.com/sgl-project/sglang/commit/882eeba3414de3db369d3eb287c5dddd1eb0667a)

- **作者**: Hongkuan Zhou
- **时间**: 2026-12-04T18:23:27Z
- **提交信息**: [Feat] observability: Add iteration_id to forward pass metrics (#50413)

Signed-off-by: hongkuanz <hongkuanz@nvidia.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Ishan Dhanani <ishandhanani@gmail.com>
Co-authored-by: ishandhanani <82981111+ishandhanani@users.noreply.github.com>

### [4a8d6c4](https://github.com/sgl-project/sglang/commit/4a8d6c47014f9c9342835dc5b540fb79b886dd40)

- **作者**: Chunan Zeng
- **时间**: 2026-12-04T17:39:22Z
- **提交信息**: [Perf] kda: Optimize SM107 MTP decode verify and ReplaySSM fold (#54866)

### [c863553](https://github.com/sgl-project/sglang/commit/c86355332083bc56f547a90c1e5f4ac58ea6d845)

- **作者**: Chunan Zeng
- **时间**: 2026-12-04T17:37:53Z
- **提交信息**: [Perf] kimi_k3: Fused cluster-per-token Lamport AR + residual + attn_res + RMSNorm (#54542)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a75edb3](https://github.com/sgl-project/sglang/commit/a75edb3f140162849602fef387507b17949d0264)

- **作者**: Shuwen Wang
- **时间**: 2026-12-04T16:37:55Z
- **提交信息**: [Perf] scheduler: Look up the external store once per request when ranking the waiting queue (#51502)

### [4b4d143](https://github.com/sgl-project/sglang/commit/4b4d14336d27373cf53d85a9abf39d0b99b55481)

- **作者**: Shuwen Wang
- **时间**: 2026-12-04T16:34:22Z
- **提交信息**: [Fix] anthropic: Pass thinking history as reasoning_content to templates that read it (#52560)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [66c52a1](https://github.com/sgl-project/sglang/commit/66c52a1900e0455bc3c83227a35618eed65dcf05)

- **作者**: Shuwen Wang
- **时间**: 2026-12-04T16:11:40Z
- **提交信息**: [Feat] mem_cache: Support pipeline parallelism in linker layer-wise mode (#53143)

Co-authored-by: 晟海 <huangtingwei.htw@antgroup.com>
Co-authored-by: zhongyu <51020465+Denji-kk@users.noreply.github.com>
Co-authored-by: huangtingwei <141888744+huangtingwei9988@users.noreply.github.com>

### [5e64d2e](https://github.com/sgl-project/sglang/commit/5e64d2e18f2d5db8162d90c38eeb32ad6726f0a7)

- **作者**: yz-wqf
- **时间**: 2026-12-04T15:58:56Z
- **提交信息**: [Perf] attention: Load V in K's orientation for single-request Triton decode (#54696)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [f72f263](https://github.com/sgl-project/sglang/commit/f72f263f775cbef953853f7aa722913785c928f0)

- **作者**: Shunkangz
- **时间**: 2026-12-04T15:04:28Z
- **提交信息**: [Feat] KVShard: Support KV Sharding with Mooncake storage (#46943)

### [bbc0fbd](https://github.com/sgl-project/sglang/commit/bbc0fbd6fb17409e8fb8b1d7518d19b185758c48)

- **作者**: Mick
- **时间**: 2026-12-04T14:15:52Z
- **提交信息**: [Perf] diffusion/pi05: Denoise grouped actions over ragged prefixes (#53801)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [89096db](https://github.com/sgl-project/sglang/commit/89096dbe47c44918bf57b0b4cdb907d148c8d2c7)

- **作者**: Mick
- **时间**: 2026-12-04T14:12:30Z
- **提交信息**: [Refactor] diffusion/postprocess: Keep PNG output encoding in one module (#54254)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [00c9ee3](https://github.com/sgl-project/sglang/commit/00c9ee39bba2ae59cfc9f46572c482ddf8f803b2)

- **作者**: Mick
- **时间**: 2026-12-04T14:11:54Z
- **提交信息**: [CI] diffusion: Compare nightly latency within the same source ref (#55126)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [de816f4](https://github.com/sgl-project/sglang/commit/de816f4adb402d874472fe222c08ee9f06953b2c)

- **作者**: Mick
- **时间**: 2026-12-04T14:11:05Z
- **提交信息**: [Feat] diffusion: Quantize BF16 DiT linears to NVFP4 at load time (#55229)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [537c99d](https://github.com/sgl-project/sglang/commit/537c99dbfba8d24a9b341a74d64a27ca797f858b)

- **作者**: xuxianghong12
- **时间**: 2026-12-04T14:02:26Z
- **提交信息**: [Fix] VLM: Reuse KV prefix when a session appends images (#54385)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick <mickjagger19@icloud.com>
Co-authored-by: DarkSharpness <2040703891@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e452d7d](https://github.com/sgl-project/sglang/commit/e452d7d5da3fc539e0fad26592d32fe9663004a8)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-04T13:03:26Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches (GLM-5.3 H200, DSV4.1 B300, Kimi-K3.1-Pro GB300) (#55336)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4268e89](https://github.com/sgl-project/sglang/commit/4268e89ea24c944303bdef721d8f215e8c1575c1)

- **作者**: ashwini rathi
- **时间**: 2026-12-04T12:37:00Z
- **提交信息**: [Test] [Intel] moe: Stub every runner-backend predicate in test_xpu_fp8_online_moe (#55310)

### [29e5314](https://github.com/sgl-project/sglang/commit/29e531403c3b8d1178eedc7f0367b09cb91f8453)

- **作者**: Zhuofeng-Li
- **时间**: 2026-12-04T11:17:22Z
- **提交信息**: [Perf] dsv41-flash: overlap decode-path projections and cut CUDA-graph memory (#51636)

Co-authored-by: Simon Yu <simon011130@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6619604](https://github.com/sgl-project/sglang/commit/6619604cfbbf6550b8bc63fc7081c8da8122f47a)

- **作者**: DarkSharpness
- **时间**: 2026-12-04T11:14:17Z
- **提交信息**: [Fix] comm: Relax numerical tolerance in test_fused_all_reduce_push (#54332)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [55b5b6e](https://github.com/sgl-project/sglang/commit/55b5b6ed2671b60f28134aba09f121e8e02d66a9)

- **作者**: Jacob0226
- **时间**: 2026-12-04T11:01:23Z
- **提交信息**: [Perf] [AMD] GLM-5.3-Flash: One FlyDSL kernel for KDA MTP verify on gfx950 (#51126)

### [91247fa](https://github.com/sgl-project/sglang/commit/91247fa6f798798e84e59cdb0c3ecbdd9295e91f)

- **作者**: Raiden Makoto
- **时间**: 2026-12-04T10:55:45Z
- **提交信息**: [Perf] [AMD] GLM5.3: Run KDA decode and HIP prefill on a BF16 state pool on gfx950 (#49036)

Co-authored-by: Raiden-Makoto <Raiden-Makoto@users.noreply.github.com>

### [0a5c2c2](https://github.com/sgl-project/sglang/commit/0a5c2c25a50e821e37a163a50e835006c84fdd08)

- **作者**: Jacob0226
- **时间**: 2026-12-04T10:43:00Z
- **提交信息**: [Perf] [AMD] GLM-5.3-Flash: Fewer DSA k-pool indexer launches in MTP verify (#44417)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Thomas Wang <thomawan@amd.com>

### [12b7d36](https://github.com/sgl-project/sglang/commit/12b7d3658b105e74b66001658b623e52f28c43ef)

- **作者**: Zhuofeng-Li
- **时间**: 2026-12-04T10:35:53Z
- **提交信息**: [Perf] deepep: tune intranode dispatch and combine SMs on single-node SM100 (#52236)

Co-authored-by: simonucl <simonucl@users.noreply.github.com>
Co-authored-by: Claude Opus 5 <noreply@anthropic.com>
Co-authored-by: Simon Yu <simon011130@gmail.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Simon Yu <55485491+simonucl@users.noreply.github.com>

### [9e29fd2](https://github.com/sgl-project/sglang/commit/9e29fd260f8b5ef8c5fca4d19b9599a46f1f4826)

- **作者**: Yichi Zhang
- **时间**: 2026-12-04T09:04:40Z
- **提交信息**: [Doc] cookbook: Add the day-0 exempt list step to the add-model skill (#55302)

### [d42a169](https://github.com/sgl-project/sglang/commit/d42a169214b83c7d55711585b7f95a36495e0919)

- **作者**: Yichi Zhang
- **时间**: 2026-12-04T08:43:14Z
- **提交信息**: [CI] pr-test: Run only the CPU stage for Cookbook command JSON changes (#55283)

### [5949843](https://github.com/sgl-project/sglang/commit/59498438b5dbc890ae91e04d3ad8a6ac32dd4771)

- **作者**: kangwangamd
- **时间**: 2026-12-04T08:41:53Z
- **提交信息**: [Chore] [AMD] aiter: Bump the gfx942/gfx950 pin to 09497204 (#55085)

### [0397c12](https://github.com/sgl-project/sglang/commit/0397c1281bd41a4cc1e74801638207a35d32a4b8)

- **作者**: Shangming Cai
- **时间**: 2026-12-04T08:38:18Z
- **提交信息**: [Fix] sgl-router: Merge prefill routed experts into the chat choice meta_info under PD (#55245)

### [54c7614](https://github.com/sgl-project/sglang/commit/54c7614486688578cfa2cf8c5eac4bc72866f271)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-04T07:49:45Z
- **提交信息**: [Refactor] scheduler: Give the PD queues and preemption the retirer explicitly, and read the PD role from config (#49863)

### [3bf0295](https://github.com/sgl-project/sglang/commit/3bf0295dc495862fadf1954e1dae5b6d81735c3c)

- **作者**: Serim Jang
- **时间**: 2026-12-04T07:28:35Z
- **提交信息**: [Feat] mem_cache: Let out-of-tree platforms opt in to --prefill-only-disable-kv-cache (#53198)

Co-authored-by: Serim Jang <serimjang@fb.com>
Co-authored-by: Serim Jang <serimjang@meta.com>

### [f0f92d0](https://github.com/sgl-project/sglang/commit/f0f92d0092b5d69f25875eac352db8725c98818f)

- **作者**: chenxb002
- **时间**: 2026-12-04T07:28:27Z
- **提交信息**: [Feat] [MLU] runtime: Add graph execution and profiling (#54029)

### [348d046](https://github.com/sgl-project/sglang/commit/348d0467229581712419671653eaa56669432ebb)

- **作者**: WenhaoZhang
- **时间**: 2026-12-04T07:28:13Z
- **提交信息**: [Fix] diffusion/ming: Match the official sampling schedule and HTTP noise (#54994)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [0ccb85a](https://github.com/sgl-project/sglang/commit/0ccb85aa1e6ebd23903aacc1a7ad30b2458cd2d3)

- **作者**: Chen Cheng
- **时间**: 2026-12-04T07:27:58Z
- **提交信息**: [Perf] [NVIDIA] marlin: Compile only the caller's weight type in the Marlin MoE JIT module (#53521)

### [b6f5fcc](https://github.com/sgl-project/sglang/commit/b6f5fcc12ec6944eecef8287632f04ac146a95c5)

- **作者**: WenhaoZhang
- **时间**: 2026-12-04T07:27:44Z
- **提交信息**: [Fix] diffusion: Gate TP peer partials on a delivered peer write, not the peer-access bit (#52346)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1360cc1](https://github.com/sgl-project/sglang/commit/1360cc1a044c52110db214f70a319d55ab8bbef0)

- **作者**: Qasim Khan
- **时间**: 2026-12-04T07:27:15Z
- **提交信息**: [Fix] attn-tp: Run prefill-graph replays unscattered (#51843)

Co-authored-by: QasimKhan5x <29240497+QasimKhan5x@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [358a058](https://github.com/sgl-project/sglang/commit/358a0581cefbd962ded4235146f2d5a36611ebfe)

- **作者**: Kevin Mi
- **时间**: 2026-12-04T07:27:05Z
- **提交信息**: [Fix] [AMD] compat: Repair fixture and Torch fallback compatibility (#49963)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick <mickjagger19@icloud.com>

### [88c5c23](https://github.com/sgl-project/sglang/commit/88c5c23f47461630dfb69326bde0ddc1e438a9c0)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-04T07:18:31Z
- **提交信息**: [Perf] Diffusion: Tile full-context FLUX.2 VAE attention at 2048px on SM103 (#55106)

### [6daf23e](https://github.com/sgl-project/sglang/commit/6daf23e634ff1e78aa32e6aeb872602e7ea4c671)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-04T07:18:09Z
- **提交信息**: [Perf] Diffusion: Fuse resident Anima gated residual normalization on SM103 (#55097)

### [32598c9](https://github.com/sgl-project/sglang/commit/32598c9e4895c57b1633f1906297c607c24f20af)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-04T07:17:53Z
- **提交信息**: [Perf] Diffusion: Fuse the SANA-WM spatial depthwise convolution and rounded GLU on SM100 (#55112)

### [998d205](https://github.com/sgl-project/sglang/commit/998d205e66e774e5523e99588475d9e517dd6241)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-04T07:17:32Z
- **提交信息**: [Perf] Diffusion: Fuse the SANA-WM RMSNorm weight epilogue (#55096)

### [f5fc5e2](https://github.com/sgl-project/sglang/commit/f5fc5e26a30bec7473a1aaed5e81a83fbe226b6a)

- **作者**: Chunan Zeng
- **时间**: 2026-12-04T07:01:23Z
- **提交信息**: [Perf] [NVIDIA] minimax-m3.1: Overlap the routed-input NVFP4 quant with the router GEMM (#51596)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [034117d](https://github.com/sgl-project/sglang/commit/034117dcf5bef2cd394e888a5c80fa2e838a803d)

- **作者**: Shangming Cai
- **时间**: 2026-12-04T06:50:21Z
- **提交信息**: [Fix] sgl-router: Merge prefill routed experts into buffered PD OpenAI responses (#55172)

### [0179a48](https://github.com/sgl-project/sglang/commit/0179a48e23e934b0d3f9cee39162f39e7a252dba)

- **作者**: Runguo Li
- **时间**: 2026-12-04T06:19:18Z
- **提交信息**: [Doc] cookbook: Fix Qwen4 source installation (#55206)

Signed-off-by: RunguoLi <li19107254665@gmail.com>
Co-authored-by: zijiexia <37504505+zijiexia@users.noreply.github.com>

### [ec15860](https://github.com/sgl-project/sglang/commit/ec15860af47206284f37a55abc4803f6502814e5)

- **作者**: DarkSharpness
- **时间**: 2026-12-04T06:17:23Z
- **提交信息**: [Fix] tests: Give the DSV4 attention mock runner a model scope (#55119)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0f2576c](https://github.com/sgl-project/sglang/commit/0f2576c7873a47e5e1d0dd510f67d1ffbee6ad26)

- **作者**: Jiayi Yan
- **时间**: 2026-12-04T06:15:32Z
- **提交信息**: [Doc] cookbook: Verify Qwen4 FP8 on M890 and disable it on 810E (#55188)

Signed-off-by: Jiayi Yan <1195343015@qq.com>
Signed-off-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>

### [256ab54](https://github.com/sgl-project/sglang/commit/256ab541e985f57fe82c5f4eccb5e9014609a741)

- **作者**: Shuwen Wang
- **时间**: 2026-12-04T06:12:25Z
- **提交信息**: [CI] permissions: Grant CI access to chunxiaozheng (#55247)

### [6fa3c25](https://github.com/sgl-project/sglang/commit/6fa3c250ee2327ca18968ee6e7f326eba7daee2f)

- **作者**: Lee Nau
- **时间**: 2026-12-04T06:02:48Z
- **提交信息**: [Fix] ci: Leave part of the shared API quota to CI in the runner utilization scan (#54440)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [8026581](https://github.com/sgl-project/sglang/commit/8026581a2bae38f8dbc0fde8212a82b8f7944060)

- **作者**: ashwini rathi
- **时间**: 2026-12-04T05:29:43Z
- **提交信息**: [Test] [Intel] moe: Build Fp8MoEMethod under the Triton backend patch in test_moe_wna16 (#55221)

### [5b777f8](https://github.com/sgl-project/sglang/commit/5b777f84df0f2a1953379d0986afb15d0b93dd50)

- **作者**: Shuwen Wang
- **时间**: 2026-12-04T05:21:39Z
- **提交信息**: [Fix] mooncake: Fall back to batch_is_exist when the master lacks batch_probe_key (#55216)

### [818dd69](https://github.com/sgl-project/sglang/commit/818dd69b04abb3de7b8f26849cf230290638d032)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T05:07:18Z
- **提交信息**: [Perf] lora: Enqueue the Marlin down GEMM before overlapped LoRA work (9/9) (#51994)

### [e722d99](https://github.com/sgl-project/sglang/commit/e722d99d152afa2bb6ac5e55272d06742b60b9a4)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T05:06:37Z
- **提交信息**: [Perf] lora: Tune LoRA MoE plans and Marlin execution (8/9) (#51924)

### [227e065](https://github.com/sgl-project/sglang/commit/227e065e10e0f5baba7bc9f068df5515a1537123)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T05:05:00Z
- **提交信息**: [Feat] lora: Resolve the default MoE runner for expert LoRA adapters (7/9) (#51923)

### [cb1e102](https://github.com/sgl-project/sglang/commit/cb1e1023d769b67071a9ba077dd905d06e9c4b50)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T05:04:30Z
- **提交信息**: [Feat] lora: Wire quantized experts to explicit LoRA MoE runners (6/9) (#51922)

### [3771961](https://github.com/sgl-project/sglang/commit/3771961b91fa29227ba527e29195512ab6b181df)

- **作者**: Jeongmoo Yoo
- **时间**: 2026-12-04T04:47:46Z
- **提交信息**: [Perf] [NVIDIA] diffusion/pi05: Add online W8A8 INT8 projections for Ampere (sm80/sm86) (#53481)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [a820f00](https://github.com/sgl-project/sglang/commit/a820f00801cd5c613ac3cdcab4ee22f49a58045f)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T04:38:38Z
- **提交信息**: [Feat] lora: Add FP8 scale variants and block-scaled LoRA MoE providers (5/9) (#51921)

### [fb8df9d](https://github.com/sgl-project/sglang/commit/fb8df9db02583f926edabdf6445391a69185755d)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T04:33:04Z
- **提交信息**: [Refactor] lora: Share LoRA MoE row-domain providers (4/9) (#51920)

### [b278b02](https://github.com/sgl-project/sglang/commit/b278b025c747e0dfe1cd08701160f949469c02bb)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T04:31:07Z
- **提交信息**: [Feat] lora: Add the SM100 block-scaled CuTeDSL GEMM for LoRA MoE (3/9) (#51919)

### [02cffc4](https://github.com/sgl-project/sglang/commit/02cffc43c4450afb72517849d6753e6714e31478)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T04:30:35Z
- **提交信息**: [Feat] lora: Add routed quantizers and fused activation for LoRA MoE (2/9) (#51918)

### [6b808f6](https://github.com/sgl-project/sglang/commit/6b808f60510a8de75fb895b45535a95a3ddb410a)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-04T04:24:01Z
- **提交信息**: [Feat] lora: Add row-scaled FP8 CuTeDSL GEMMs for LoRA MoE (1/9) (#51917)

### [1c8db10](https://github.com/sgl-project/sglang/commit/1c8db10c3fe29490bb3d5e80ef67727d4f895e4b)

- **作者**: Sanskriti
- **时间**: 2026-12-04T04:02:20Z
- **提交信息**: [CI] docker: Bump nltk and keep the Cargo cache out of the image (#53026)

Co-authored-by: sanskritityagi <12659548+sanskritityagi@users.noreply.github.com>

### [3e0c3c3](https://github.com/sgl-project/sglang/commit/3e0c3c36b25ebf21b78732738908614002767967)

- **作者**: BingjiaWang
- **时间**: 2026-12-04T03:43:09Z
- **提交信息**: [Fix] eplb: Preserve E8M0 scales during expert migration (#50710)

Co-authored-by: csy512356 <csy512356@antgroup.com>

### [874127e](https://github.com/sgl-project/sglang/commit/874127ea149a007be8c6e391ee7b79937793964e)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-04T03:42:41Z
- **提交信息**: [Fix] cookbook: Fix the Qwen4-35B-A3B cookbook checks on main after #55185 (#55211)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [120c300](https://github.com/sgl-project/sglang/commit/120c300bec0373cfe5ff0ab278b6e91818616c75)

- **作者**: ZY Y
- **时间**: 2026-12-04T03:37:14Z
- **提交信息**: [Test] [NPU] deepseek_v4_pro: fix prefill OOM and L2 host hit-rate bench in W4A8 1P1D GPQA (#52980)

### [7432aea](https://github.com/sgl-project/sglang/commit/7432aea11574423f7cb6f25b907174753a981fa7)

- **作者**: Qun Lou
- **时间**: 2026-12-04T03:18:29Z
- **提交信息**: [Feat] model: Support ModernBERT embeddings (#11256)

Co-authored-by: Eric(Qun) <186020953+0xtoward@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d406338](https://github.com/sgl-project/sglang/commit/d406338830b739f9458af16f43d246d787671dc1)

- **作者**: pachi33
- **时间**: 2026-12-04T02:54:37Z
- **提交信息**: [Fix] [NPU] test: Align FP8 MLA FIA reference and tolerance in test_npu_mla_fia_low_heads (#55073)

Co-authored-by: yaobao <yaobao@yaobaodeMacBook-Pro.local>

### [b584b00](https://github.com/sgl-project/sglang/commit/b584b00bcc5084de6b5f603e150b47547bdba9aa)

- **作者**: Haojie Song
- **时间**: 2026-12-04T02:37:15Z
- **提交信息**: [Fix] mem_cache: Refresh the hybrid prompt checkpoint when a request finishes (#53315)

### [e46ac09](https://github.com/sgl-project/sglang/commit/e46ac094f675cf35183a3447fdcf8555820a47c2)

- **作者**: Pinjie Xu
- **时间**: 2026-12-04T02:28:37Z
- **提交信息**: [Perf] diffusion: Optimize Pi0.5 action attention on SM120 (#55092)

Signed-off-by: pinjie <pinjiex@nvidia.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [41b48d9](https://github.com/sgl-project/sglang/commit/41b48d9d3fe649504e75db5e59033cb7cecb669b)

- **作者**: zijiexia
- **时间**: 2026-12-04T02:09:48Z
- **提交信息**: [Doc] cookbook: Add Qwen4-35B-A3B cookbook (#55185)

Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <35585791+BBuf@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: yz-wqf <31438320+yz-wqf@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5bbf7c1](https://github.com/sgl-project/sglang/commit/5bbf7c14b9763880a8ea0d6ae39c9fe69b60f807)

- **作者**: Shuwen Wang
- **时间**: 2026-12-04T02:02:09Z
- **提交信息**: [Fix] tests: Initialize device capability in the inkling2 anchored attention fixture (#55109)

### [f5ae9ec](https://github.com/sgl-project/sglang/commit/f5ae9ecbab62b3d390efc7486c17e660f3cc3d1a)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-04T01:39:15Z
- **提交信息**: [Chore] ci: Restore the runtime Docker image release workflow (#55152)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4be0ebb](https://github.com/sgl-project/sglang/commit/4be0ebb9185128a53564396de70eb989a5b7e6e4)

- **作者**: Yuxingwang-intel
- **时间**: 2026-12-04T01:24:24Z
- **提交信息**: [Feat] [Intel] kernel: Add Conv1D kernel for CPU (#47017)

### [78a0708](https://github.com/sgl-project/sglang/commit/78a07084a9276da0ad0baae5b79afa2dee8bf79c)

- **作者**: XiangKaren
- **时间**: 2026-12-04T01:23:33Z
- **提交信息**: [Feat] [XPU] fp8: Quantize online FP8 MoE experts while loading (#52960)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [880ebc3](https://github.com/sgl-project/sglang/commit/880ebc3672434d4d36157758cd0abbca9af7c975)

- **作者**: Junlin Wu
- **时间**: 2026-12-04T01:11:16Z
- **提交信息**: [Fix] [Apple] diffusion/mps: :bug: Report real MPS current memory usage (#53984)

Co-authored-by: ronnie_zheng <zl19940307@163.com>

### [01e05f3](https://github.com/sgl-project/sglang/commit/01e05f37a80e08705a2877635fefd0d4c2108ebd)

- **作者**: Meng, Hengyu
- **时间**: 2026-12-04T00:59:12Z
- **提交信息**: [Chore] [XPU] kernel: Bump sglang-kernel-xpu to 0.7.0 and stabilize Mamba radix cache test (#54927)

### [0dcc48f](https://github.com/sgl-project/sglang/commit/0dcc48f9fbba47e316cc5e78fe8847a039b87761)

- **作者**: zijie
- **时间**: 2026-12-04T00:42:15Z
- **提交信息**: [Chore] [AMD] monokernels: Pin sgl-amd-mono at b444319c (#55141)

Co-authored-by: Zijie Chen <300606707+zijiecode@users.noreply.github.com>

### [2e73dbc](https://github.com/sgl-project/sglang/commit/2e73dbc56947c04b68de6c6389b871e7e89541b9)

- **作者**: maocheng23
- **时间**: 2026-12-04T00:37:43Z
- **提交信息**: [Feat] dflash: Support Domino transformer corrector heads (#52165)

Co-authored-by: Qiaolin Yu <liin1211@outlook.com>

### [a5105b6](https://github.com/sgl-project/sglang/commit/a5105b626750d276c25cf649fd9b70ab5e2e5a01)

- **作者**: Khoa Pham
- **时间**: 2026-12-04T00:21:43Z
- **提交信息**: [Fix] disaggregation: Agree on prefill_complete room release across attention TP and CP ranks (#54576)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [394cd5e](https://github.com/sgl-project/sglang/commit/394cd5eb147a410c25515c177547e16d18f4ad25)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-04T00:20:38Z
- **提交信息**: [Feat] pd: Support prefill_complete decode allocation on NIXL (#54845)

### [9c511c6](https://github.com/sgl-project/sglang/commit/9c511c6361b6eb4911c365d02b62257442ad084d)

- **作者**: jiatong zhao
- **时间**: 2026-12-04T00:03:10Z
- **提交信息**: [Fix] sgl-router: Preserve routed experts in non-streaming PD /generate (#53355)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1316
- **最后更新**: 2026-12-03T17:46:31Z

## 提交统计

- **昨日提交总数**: 12
- **提交者数量**: 2
- **主要提交者**: DefTruth, Butterfingrz

## AI分析总结

# `vipshop/cache-dit` 昨日提交分析总结

## 1. 主要更新类型

本次批次以 **Bug 修复**为主（约 60%），辅以**性能优化**（约 30%）和**文档更新**（约 10%）。核心主题围绕分布式（head-chunk / Ulysses / context parallel）的正确性与内存安全，以及 SVDQ 量化内核的确定性与热路径优化。

## 2. 关键变更点及与项目方向的关系

- **Head-chunk 组边界与配置校验**：将 `_MAX_HEAD_GROUPS = 4` 收敛为单一真源，共享给 `parallel/config.py` 与 `communicate/head_chunk.py`，并对非法值（bool、非整型、超范围）和非零 dropout 早期拒绝。这与项目"Cache + Parallelism + Quantization"的核心能力直接相关——head-chunk 是并行子系统的关键参数。
- **不兼容路径快速失败**：在 head-chunk 模式下显式拒绝 diffusers proxy 后端和 6 种 direct-all2all planner，避免静默回退到标准 Ulysses 造成难排查的行为差异。
- **显存泄漏修复**：打破 `comm → _qkv_handles → _wait_fn → comm` 的引用环（源自 #1466），在 `wait()` 消费后立即释放 `_wait_fn`、`_send_buffer`、`_recv_buffer`，并移除死代码 `_attention_outputs`。这直接对应项目"CPU Offload 与显存高效"的承诺。
- **UAA split cache 性能优化**（#1470）：统一 `sizes`/`seq_split_sizes` 命名冲突后，在 4x RTX PRO 5000 上将每次请求的 UAA size gather 从 5016 次降至 12 次，且输出 bit-exact。
- **SVDQ split-K 确定性**（#1472）：用 `[splits, M, rank]` 无序原子累加改为固定顺序浮点归约，消除非确定性；同时对 SM120 热路径做 SMEM swizzle、STS.128 直写、gemm 后立即释放 SMEM 等优化。
- **AdaLN offload 编译与常驻修复**（#1469）：`adaln_online` 计划查找加 `@torch.compiler.disable` 避免反复重编译；并行化文本编码器跳过 layerwise offload、常驻 GPU。
- **W8A8/W4A8 TMA 缓存去重**（#1471）：缓存键从 8 字缩到 5 字、上限提至 4096，消除稳态 TMA 描述符重编码。
- **文档同步**：CLI.md、CONTEXT_PARALLEL.md、OFFLOAD.md 与代码行为对齐（0..4 组边界、`6 * gamma (2 * beta)` plain-bf16 峰值显存预算、buffer 所有权与绕过守卫）。

## 3. 对项目的影响和潜在意义

- **稳定性提升**：head-chunk 显存泄漏与引用环修复直接改善长时间推理的内存可靠性；早期参数校验和快速失败减少生产环境的隐蔽故障。
- **性能收益明确**：UAA gather 减少约 400 倍、TMA 编码消除、SVDQ 热路径 STS.128 直写，均指向高吞吐推理这一项目核心卖点。
- **可复现性**：SVDQ split-K 确定性 + 20 次运行的 bitwise 回归测试，对量化结果可复现性至关重要，利好 A/B 评测与线上一致性。
- **工程规范化**：单一常量真源、命名统一、文档与代码同步，降低了后续贡献者的认知负担。

## 4. 值得关注的技术点

- **引用环内存泄漏模式**：闭包捕获 `self` 导致通信对象无法回收——在异步通信 + wait 回调设计中是经典陷阱。
- **split-K 非确定性归约**：`atomicAdd` 的非顺序累加导致 bitwise 不稳定，用固定升序 float4 归约 + 单次 uint2 BF16 舍入解决。
- **`@torch.compiler.disable` 的 idempotent 性**：重复装饰是无操作（#36fabd3），可安全清理。
- **TMA 描述符缓存键设计**：剔除非 TMA LoRA 字段和冗余 tag，避免 thread_local map 碎片化与重复编码。
- **`seq_split_sizes` 命名冲突解决**：两个 PR 向同一 all-to-all 原语添加可选参数的集成经验，保留 `is not None` 以尊重显式空列表。

## 5. 对项目发展的影响

结合 README 定位——PyTorch 原生、支持 Cache/并行/量化/CPU Offload 的 DiT 推理引擎——本批次提交系统性地强化了其三项核心能力：**并行**（head-chunk 组边界、不兼容路径守卫、UAA split cache 提速）、**量化**（SVDQ 确定性与热路径、TMA 缓存去重）、**显存与 Offload**（引用环泄漏修复、AdaLN 重编译与文本编码器常驻）。同时通过回归测试与文档同步提升了工程可维护性。这些改动表明项目正从"功能可跑通"向"生产级稳定与高吞吐"演进，为后续更复杂的工作负载（长序列、多模态 DiT、大规模并行）奠定基础，也体现了社区 PR（如 #1470）与核心维护者修复的高效协作节奏。

## 详细提交记录

### [9345524](https://github.com/vipshop/cache-dit/commit/9345524fddf66286e3be9f51c3e5c72782aaf1c2)

- **作者**: Butterfingrz
- **时间**: 2026-12-04T18:50:08Z
- **提交信息**: docs(distributed): sync head-chunk group bound, memory formula, and guards

Update CLI.md and CONTEXT_PARALLEL.md to reflect the 0..4 head-chunk group
bound and the 6 * gamma (2 * beta) plain-bf16 peak memory budget, and sync
the distributed skill reference with the new buffer ownership and bypass
guards.

Signed-off-by: 13524387014@163.com

### [fa8b29a](https://github.com/vipshop/cache-dit/commit/fa8b29abc47119a275ee7215a1641fa13009981e)

- **作者**: Butterfingrz
- **时间**: 2026-12-04T18:50:08Z
- **提交信息**: fix(distributed): enforce head-chunk group bounds and dropout validation

Define _MAX_HEAD_GROUPS = 4 in distributed/config.py as the single source
of truth, share it with parallel/config.py and communicate/head_chunk.py,
reject bool, non-int, and out-of-range (> 4) ulysses_head_chunk_groups
values early, and reject any non-zero (including negative) dropout_p in
_validate_head_chunk_attention_options().

Signed-off-by: 13524387014@163.com

### [54bdbf6](https://github.com/vipshop/cache-dit/commit/54bdbf67610a761304d12c875dbde31ef24da6e8)

- **作者**: Butterfingrz
- **时间**: 2026-12-04T18:50:08Z
- **提交信息**: fix(distributed): reject diffusers proxy and direct-all2all planners under head-chunk

Raise ValueError when ulysses_head_chunk=True is used with a diffusers-
proxied attention backend at both setup (diffusers_bridge) and dispatch
(_maybe_register_diffusers_backend_proxy). Raise NotImplementedError in
the 6 direct-all2all context parallelism planners (causvid, hy_nomas,
longlive2, magi2, qwen_image21, wan_animate_2) so incompatible paths fail
early instead of silently falling back to standard Ulysses.

Signed-off-by: 13524387014@163.com

### [b7fceb8](https://github.com/vipshop/cache-dit/commit/b7fceb80c70806e52e18292b86e4cc18f5975a93)

- **作者**: Butterfingrz
- **时间**: 2026-12-04T18:50:08Z
- **提交信息**: fix(distributed): fix head-chunk VRAM leak and eager buffer release

Capture local uneven, sizes, and world_size in _make_bf16_wait instead of
self to break the comm -> _qkv_handles -> _wait_fn -> comm reference cycle
introduced in #1466. Clear _wait_fn, _send_buffer, and _recv_buffer in
_HeadChunkQKVHandle.wait() immediately on consumption, remove the dead
_attention_outputs list and quantized output retention in send_o(), write
wait_o() results directly into merged.view(...) slots, and flatten the
dtype check in _validate_qkv().

Signed-off-by: 13524387014@163.com

### [36b7e37](https://github.com/vipshop/cache-dit/commit/36b7e374903dcf767a51f3244b0c6d07c88e24cd)

- **作者**: DefTruth
- **时间**: 2026-12-04T12:45:24Z
- **提交信息**: Merge pull request #1470 from Butterfingrz/perf/uaa-lockstep-split-cache

perf(distributed): add lockstep UAA split cache and preserve compile guard

### [3f109a2](https://github.com/vipshop/cache-dit/commit/3f109a2bd94b40e2cbc39f6b3517f0c16203c659)

- **作者**: DefTruth
- **时间**: 2026-12-04T12:41:50Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into perf/uaa-lockstep-split-cache

Resolve the keyword collision between main's head-chunk split sizes (#1466)
and this PR's UAA split passthrough: both added an optional pre-gathered
per-rank sequence length to the same all-to-all primitives, main as `sizes`
and this PR as `seq_split_sizes`.

Unify on `seq_split_sizes` in `_launch_fused_qkv_fN`,
`_all_to_all_fused_qkv_fN_async`, `_all_to_all_fused_qkv_any_fN_async` and
`_all_to_all_single_any_o_fN_async`, and update the two `_All2AllHeadChunkComm`
call sites in `head_chunk.py` to match. Keep main's `is not None` check so an
explicitly empty list is honored instead of silently re-gathering.

Verified on 4x RTX PRO 5000: 5016 -> 12 UAA size gathers per request, eager
output bit-exact against main (max_diff=0).

### [a4cd83a](https://github.com/vipshop/cache-dit/commit/a4cd83a3de8a7f04f69d7a3649ebe4382b7d1f94)

- **作者**: Butterfingrz
- **时间**: 2026-12-04T11:54:43Z
- **提交信息**: fix(svdq): make W8A8/W4A8/W6A6 split-K producers deterministic and optimize hot path (#1472)

* fix(svdq): make W8A8/W4A8/W6A6 split-K producers deterministic

Allocate uninitialized [splits, M, rank] FP32 scratch in svdq.cpp using
each operator's own split-K count (quantize_w8a8_k_splits for W8A8/W4A8
and quantize_w6a6_k_splits for W6A6), replacing the shared zero-filled
[M, rank] buffer and unordered atomicAdd accumulation.

Each split-K CTA writes its disjoint slice with vectorized float2 stores
(and __nv_bfloat162 stores for single-split), clamp k_splits to active
splits so every slice is initialized, and reduce s = 0..splits-1 in
fixed ascending float4 order inside finalize_kernel with a single uint2
BF16 round.

Signed-off-by: 13524387014@163.com

* perf(svdq): optimize SM120 W8A8/W6A6 quantize producer hot path

Hoist loop-invariant column offsets, per-thread row inverse scales
(W8A8), smooth vector loads, and 32-bit swizzled SMEM addresses to issue
direct st.shared.v4.u32 (STS.128) stores without generic-pointer
overhead. Release SMEM immediately after cute::gemm so quantization
stores never stall other warps at a trailing barrier, drop dynamic SMEM
allocation and staging when kRank == 0, and size split-K to one full SM
wave (min(nKt, max(1, sm_count / row_blocks), 32)).

Signed-off-by: 13524387014@163.com

* test(svdq): add split-K bitwise determinism regressions for W8A8/W4A8/W6A6

Add 20-run split-K bitwise determinism and FP64 reference parity
regressions for svdq_quantize_w8a8, svdq_quantize_w4a8, and
svdq_quantize_w6a6, and tighten test_w4a8_producer_matches_w8a8 to
torch.equal.

Signed-off-by: 13524387014@163.com

---------

Signed-off-by: 13524387014@163.com

### [e12b3b4](https://github.com/vipshop/cache-dit/commit/e12b3b4a2f235b1bf5b29274313ddf4ed3d50721)

- **作者**: Butterfingrz
- **时间**: 2026-12-04T11:48:46Z
- **提交信息**: fix(offload): avoid adaln_online compile recompiles and keep parallel text encoders resident (#1469)

* fix(offload): disable Dynamo tracing for adaln_online plan lookup

Decorate the patched adaln_proj.forward closure in install_adaln_plan_cache
with @torch.compiler.disable so temb byte keying and shared stats["hits"]
updates stay outside TorchDynamo and compiled repeated blocks share one graph
instead of recompiling on every hit.

Add a CPU regression covering compiled repeated blocks with HookRegistry.

Signed-off-by: 13524387014@163.com

* fix(offload): keep parallelized text encoders resident in AdaLN offload

Check check_parallelized(module) for text encoder targets in
maybe_adaln_host_residency so tensor-parallel text encoders skip
layerwise_cpu_offload and move replicated leaves via module.to(device)
while unparallelized text encoders keep layerwise CPU offload. Checking module
state covers local CLI, Ray workers (_ray_adaln_kwargs), and Python API
callers uniformly.

Add CPU regression coverage for adaln_online and adaln_host_residency across
local and Ray argument namespaces.

Signed-off-by: 13524387014@163.com

* docs(offload): document adaln_online compile and parallel text encoder residency

Clarify in docs/user_guide/OFFLOAD.md that --offload-config adaln_online
composes with --compile-config transformer via torch.compiler.disable and that
parallelized text encoders (--parallel-config text=true) stay resident on
device under adaln_host and adaln_online.

Signed-off-by: 13524387014@163.com

---------

Signed-off-by: 13524387014@163.com

### [d25cb7e](https://github.com/vipshop/cache-dit/commit/d25cb7eefa3f47fc6335d409b2d169bbcecc57e3)

- **作者**: Butterfingrz
- **时间**: 2026-12-04T11:47:00Z
- **提交信息**: fix(svdq): use consumer NamedBarrier and deduplicate W8A8/W4A8 TMA descriptor cache (#1471)

* fix(svdq): use consumer NamedBarrier(256, 1) in W8A8/W4A8 epilogue

Replace the three remaining consumer-only __syncthreads() calls in
gemm_w8a8_kernel (shared by SVDQ W8A8 and W4A8) with
cutlass::arch::NamedBarrier::sync(kNumThreads, 1): after LoRA prefetch
cp_async_wait<0>() and at both barriers in stage_output_tile. Preserve
the CTA-wide 384-thread __syncthreads() after mbarrier initialization.

Signed-off-by: 13524387014@163.com

* fix(svdq): deduplicate W8A8/W4A8 TMA cache key and raise limit to 4096

Shrink W8A8CuteCacheKey from 8 to 5 uint64_t words (act, wgt, out,
M << 32 | N, K), dropping non-TMA LoRA fields (lora_act, lora_up, rank)
and the unused 0/1 tag across separate thread_local maps. Define a
shared kW8A8TmaCacheLimit = 4096 and apply both updates to
launch_gemm_w8a8 and launch_gemm_w4a8 to eliminate steady-state TMA
descriptor re-encoding across >32-key working sets and LoRA churn.

Signed-off-by: 13524387014@163.com

---------

Signed-off-by: 13524387014@163.com

### [7cad8aa](https://github.com/vipshop/cache-dit/commit/7cad8aae5de2d179aab7ba8a643aa8c983b25039)

- **作者**: DefTruth
- **时间**: 2026-12-04T10:50:50Z
- **提交信息**: Merge pull request #1466 from vipshop/feat/uaa-quant-head-chunk

feat(distributed): compose head chunks with UAA and quantized communication

### [1b3c5a8](https://github.com/vipshop/cache-dit/commit/1b3c5a8e1981b48a02d78d503eac3ff1e7e2785c)

- **作者**: DefTruth
- **时间**: 2026-12-04T10:32:29Z
- **提交信息**: fix(head-chunk): restore native CP2 collective overlap

### [36fabd3](https://github.com/vipshop/cache-dit/commit/36fabd397b785997ba76829457e0c55c6833c265)

- **作者**: DefTruth
- **时间**: 2026-12-04T02:38:59Z
- **提交信息**: style(head-chunk): drop a duplicated torch.compiler.disable decorator

Commit 96cea8c5 added the decorator twice above
_validate_head_chunk_schedule. Applying torch.compiler.disable twice is
idempotent (DisableContext.__call__ unwraps through innermost_fn first),
so this is a no-op cleanup with no behaviour change.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98228
- **最后更新**: 2026-12-05T03:44:34Z

## 提交统计

- **昨日提交总数**: 92
- **提交者数量**: 73
- **主要提交者**: Mehdi Ghanimifard, Shanshan Shen, alexanderlzhu

## AI分析总结

# vLLM 昨日提交分析（共 92 个提交）

## 一、主要更新类型

- **性能优化**占比最高，集中在 ROCm/AMD 后端、NVIDIA 内核与注意力路径，以及流水线并行（PP）。
- **Bug 修复**数量相当，涉及量化、KV 缓存、EPLB、编码器缓存、前端接口等。
- **功能新增**包括 Qwen4 MoE、Ergo、Gemma4 slot 决策模型、Inkling 2 Small、Qwen4-35B-A3B、Kimi-K3.1-Pro 预设，以及 Rust gRPC 前端能力。
- **CI/构建与文档**：ROCm、CPU、XPU 平台测试与镜像缓存改进，KV offload 重构与开发约定文档更新。

## 二、关键变更点与项目方向的关系

- **Qwen4 MoE 模型支持**配合 Qwen4Exp 内核优化（SM120 小-M 内核、FP8 QSA 索引器兼容性）与 DGX Spark 配方，形成完整落地链路，直接服务"人人可用的快速 LLM 服务"目标。
- **ROCm/AMD 深度投入**：AITER 升级、gfx942/950/1151/1201/1250 硬件适配、64 段 split-KV、MHCPostOp、HiSparse、免 host 同步注意力元数据构建、MXFP4/INT4/FP8 多量化路径与 MoE 激活量化，显著缩小 AMD 与 NVIDIA 的性能差距。
- **Rust 前端演进**：语法 reasoning 分隔符、Qwen Coder 工具调用标记、logprobs、repetition 检测、prompt cache 指标、gRPC 无损 JSON 表示与 KV 缓存事件流式传输，标志服务层向 Rust 化、事件驱动架构迈进，向生产级 API 完整性靠拢。
- **分布式与 KV 缓存**：Mooncake 连接器支持跨 PP 尺寸/层分区复用、FlexKVConnectorV1 对齐新 API、PP 中采样广播卸载至 copy engine 减少 SM 争用、NIXL 连接器 checkpoint 钩子、KV offload 平台化重构，强化长上下文与 P/D 分离架构。
- **投机解码**：Gemma4 MTP KV 共享目标选择；多模态与量化方面 InternVL 设备端归一化、Azure Blob 支持、XPU FP8/W4A16 MoE LoRA 扩展企业集成能力。

## 三、对项目的影响和潜在意义

- 修复了多个影响正确性的缺陷：NVFP4 机密计算加载、INT4 KV 零值越界、extensible KV 尺寸计算、kimi_k3 reasoning 返回、EPLB 启动挂起等，提升生产可靠性。
- 量化格式（NVFP4、MXFP4、FP8、INT4）修复与优化密集出现，说明量化路径进入打磨期，有利于降低部署成本。
- KV 缓存跨拓扑复用与连接器 API 统一降低异构部署复杂度，为弹性扩缩容与混合推理打基础。
- CI 与镜像缓存改进（arm64 构建省时约 1.2 分钟）加速社区贡献流转。

## 四、值得关注的技术点

- **FA4 原生 FP8 注意力**在 SM90 上运行 FP8-KV，代表注意力内核量化新基线。
- **fused top-k 内核扩展至 512 专家**，放宽 MoE 规模限制。
- **byog 系列首篇**（execution contracts 与插件/启动器接口）预示可扩展执行框架的开端。
- **避免 host-device 同步的元数据构建**与**采样广播迁至 copy engine** 是延迟优化与 GPU 资源细粒度治理的典型手法。
- gRPC Struct 字段无损 JSON 形式解决 protobuf 类型信息丢失，对 API 兼容性重要。
- Mamba block-slot 语义归一化与 RoBERTa padding 修正涉及底层状态正确性；几乎所有提交带 Claude/Cursor/Codex 等 AI 共同署名，反映大规模人机协同开发。

## 五、对项目发展的意义

结合 README"Easy, fast, and cheap LLM serving for everyone"的定位，昨日提交体现三条主线：**广度**（Qwen4/Gemma4/Ergo 等新模型，AMD/Intel/NVIDIA/Strix Halo 多硬件）、**速度**（内核、PP 与传输层优化）、**成本**（量化打磨与 KV 缓存复用）。vLLM 在保持多后端中立的同时，正向量化精度更高、部署形态更灵活（Rust 前端、P/D 分离、机密计算）的方向稳步演进，巩固其作为开源推理服务标准底座的地位。

## 详细提交记录

### [77b6d4e](https://github.com/vllm-project/vllm/commit/77b6d4ea221378f0c5e7e10ea70360bb25aaa6fc)

- **作者**: Tony Lin
- **时间**: 2026-12-04T23:03:14Z
- **提交信息**: [CI] Spawn LoRA test processes to avoid inherited CUDA caches (#71890)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7c3d2cd](https://github.com/vllm-project/vllm/commit/7c3d2cdbb90b08a8541ca62e2d66bb0f4c40d542)

- **作者**: beanscrack
- **时间**: 2026-12-04T22:55:48Z
- **提交信息**: [Perf][Qwen4Exp] Use the small-M HC up/gate/mix kernel on SM120 (#71783)

Signed-off-by: beanscrack <169484512+beanscrack@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a435587](https://github.com/vllm-project/vllm/commit/a4355878766db3707ffde3fe45b918ff3950309f)

- **作者**: Josh Schell
- **时间**: 2026-12-04T22:15:07Z
- **提交信息**: [ROCm] Bump AITER to v0.1.30.post2 (#69442)

Signed-off-by: josh schell <josh.schell@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [2a075c1](https://github.com/vllm-project/vllm/commit/2a075c1323d046e5867eacef26dedac678458fcb)

- **作者**: jasen
- **时间**: 2026-12-04T21:31:49Z
- **提交信息**: [Bugfix][Reasoning] kimi_k3: return the reply as content when the think channel is skipped (#65169)

Signed-off-by: Jasen2201 <yajizhan@amd.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d54f62d](https://github.com/vllm-project/vllm/commit/d54f62d7956bad0d95c19f81f0f25fc03f46eaf0)

- **作者**: djramic
- **时间**: 2026-12-04T21:28:46Z
- **提交信息**: [Bugfix] Measure a step of many short prompts when sizing the extensible KV cache (#69927)

Signed-off-by: Djordje Ramic <djoramic@amd.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e83a7cd](https://github.com/vllm-project/vllm/commit/e83a7cd0880af59aeac496be5c75aa9d4c1d53f4)

- **作者**: Micah Williamson
- **时间**: 2026-12-04T20:47:58Z
- **提交信息**: [ROCm][Perf][MiniMax-M3.1] Mono decode over the NVFP4 K/V and index caches (#69734)

Signed-off-by: Micah Williamson <micah.williamson@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>

### [606251b](https://github.com/vllm-project/vllm/commit/606251bbd194aefb786d13ce1d12964777f220f6)

- **作者**: Aarushi Jain
- **时间**: 2026-12-04T20:44:10Z
- **提交信息**: [ROCm][CI] Add GPQA eval entries for gfx1151 (Strix Halo) and gfx1201 (R9700/Navi48) (#71689)

Signed-off-by: aarushjain29 <aarushi.jain2@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [020d3b0](https://github.com/vllm-project/vllm/commit/020d3b0e423668e10d3e5db82eb05bb7bf86412e)

- **作者**: Jhao-Ting Chen
- **时间**: 2026-12-04T20:21:00Z
- **提交信息**: [Attention] Run SM90 FP8-KV attention on FA4 native FP8 (#63139)

Signed-off-by: Jhao-Ting Chen <jhaotingc@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [98c7ff9](https://github.com/vllm-project/vllm/commit/98c7ff97397406a21b59494d9ce7aa4f63fff264)

- **作者**: Sahithi Chigurupati
- **时间**: 2026-12-04T19:16:41Z
- **提交信息**: [Bugfix] Ship vllm/utils/numa_wrapper.sh in the wheel (#65756)

Signed-off-by: Sahithi Chigurupati <chigurupati.sahithi@gmail.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [d865a26](https://github.com/vllm-project/vllm/commit/d865a269aa219b5cdebd9a6388711e90cc603e07)

- **作者**: Pete Tanski
- **时间**: 2026-12-04T18:26:49Z
- **提交信息**: [Bugfix][Frontend] Refuse new /v1/realtime sessions during shutdown. (#67139)

Signed-off-by: Pete Tanski <216797+pdtgct@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c605d54](https://github.com/vllm-project/vllm/commit/c605d5447f77d9d28d904b2abf86889fa59e80e5)

- **作者**: Rishi Puri
- **时间**: 2026-12-04T18:13:11Z
- **提交信息**: [Bugfix][Kernel] Plan b12x NVFP4 W4A16 linear token counts at load time (#64766)

Signed-off-by: Rishi Puri <riship@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [523175e](https://github.com/vllm-project/vllm/commit/523175e047c6e205061dbe91d676f7efacc5a4a3)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-04T17:59:54Z
- **提交信息**: [Bugfix][Kimi-K3] Return 400 instead of 500 when the checkpoint encoder rejects a thinking effort (#69623)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5f21430](https://github.com/vllm-project/vllm/commit/5f21430105ee6d95e56c91b10cc7ca0bd66ec8a7)

- **作者**: Aaron Hao
- **时间**: 2026-12-04T17:23:55Z
- **提交信息**: [MoE][RL] MegaMoE NVFP4: load each scale on its own, combine after loading (#65254)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [937ab38](https://github.com/vllm-project/vllm/commit/937ab3837e9b19af5e79681c800e3c2edd3920e5)

- **作者**: Thien Tran
- **时间**: 2026-12-04T17:23:14Z
- **提交信息**: [Model] Add Qwen4 MoE (#71659)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: minedec <37043133+minedec@users.noreply.github.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: wufann <36477220+wufann@users.noreply.github.com>
Co-authored-by: billishyahao <bill.he@amd.com>
Co-authored-by: Hongxia Yang <hongxia.yang@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3b3bb72](https://github.com/vllm-project/vllm/commit/3b3bb72912d7c3e4e3e4951e3087b0ae10109f78)

- **作者**: Rohan Potdar
- **时间**: 2026-12-04T17:17:59Z
- **提交信息**: [ROCm] Route AITER Triton MXFP4 MoE over local experts under EP (#63800)

Signed-off-by: Rohan Potdar <rohan.potdar@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d5a93a5](https://github.com/vllm-project/vllm/commit/d5a93a5759550e58e03b03155c5ec04ab1dc393b)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-04T17:05:42Z
- **提交信息**: [Spec Decode] Pick Gemma4 MTP KV-sharing targets at model construction (#71205)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Lucas Wilkinson <LucasWilkinson@users.noreply.github.com>

### [52c7dea](https://github.com/vllm-project/vllm/commit/52c7dea8ab3294f21d378d0a47d3234c5acb4396)

- **作者**: Dmitry Ryabkov
- **时间**: 2026-12-04T17:04:11Z
- **提交信息**: [Bugfix] Fix NVFP4 weight loading under NVIDIA Confidential Computing (#69945)

Signed-off-by: Dmitry Ryabkov <dmitry@frontierone.ai>

### [2ade010](https://github.com/vllm-project/vllm/commit/2ade0107f146dd19cb03af5b736e9992dedc1808)

- **作者**: Yue Wang
- **时间**: 2026-12-04T17:00:33Z
- **提交信息**: [Bugfix][Anthropic] Isolate multimodal cache for token counting (#71234)

Signed-off-by: Yue Wang <1939455790@qq.com>

### [4d9af80](https://github.com/vllm-project/vllm/commit/4d9af80ae5f0e26ecca1ab5117dad5c82ab25144)

- **作者**: stefankoncarevic
- **时间**: 2026-12-04T16:56:18Z
- **提交信息**: [ROCm][CI] Run the MXFP4 null-activation online test on the AITER Triton backend (#71892)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [dccb35f](https://github.com/vllm-project/vllm/commit/dccb35f750e395008692ae4c4dda37717b9a9cad)

- **作者**: alexanderlzhu
- **时间**: 2026-12-04T16:54:54Z
- **提交信息**: [Bugfix][CPU] Extract per-ISA _C variants for precompiled CPU wheels (#54478)

Signed-off-by: Alexander Zhu <alexander.l.zhu@gmail.com>

### [c1c0489](https://github.com/vllm-project/vllm/commit/c1c04896c1aa7db80c5c6d6872fdcedfa1b3a7f2)

- **作者**: LDD19
- **时间**: 2026-12-04T16:19:49Z
- **提交信息**: [Bugfix][Qwen4Exp] Reject the FP8 QSA indexer cache below SM89 (#71748)

Signed-off-by: LDD19 <contact@liquidateme.me>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2d97547](https://github.com/vllm-project/vllm/commit/2d97547718d5fd98d2cde463ae3ae59f71824333)

- **作者**: Kihan Lee
- **时间**: 2026-12-04T16:10:50Z
- **提交信息**: [Recipe] Qwen4-35B-A3B: add DGX Spark (GB10) (#71760)

Signed-off-by: kihan.lee <woonkirov@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [325fb96](https://github.com/vllm-project/vllm/commit/325fb9677a720b8e9ed100e5f6a33329ee19c1cf)

- **作者**: Misha Goin
- **时间**: 2026-12-04T16:03:35Z
- **提交信息**: [Kernel][MoE] Run the fused top-k kernel for any expert count up to 512 (#68801)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3e9232d](https://github.com/vllm-project/vllm/commit/3e9232d4c4178cbc50e8a5b3fca0a09915fb1547)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-04T16:02:12Z
- **提交信息**: [1/9][byog] Add execution contracts and plugin/launcher interfaces (#69645)

Signed-off-by: khluu <khluu000@gmail.com>

### [c49bd75](https://github.com/vllm-project/vllm/commit/c49bd75c4816c6294f77b5eaac2094fd7a126bc6)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-04T15:59:19Z
- **提交信息**: [Bugfix][Quantization] Keep zero inside the INT4 per-token-head KV cache quantization range (#70427)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [da235c9](https://github.com/vllm-project/vllm/commit/da235c991364a9e5f1a68199125e8e7748670523)

- **作者**: Shanshan Shen
- **时间**: 2026-12-04T15:56:20Z
- **提交信息**: [ROCm][Perf][DSv4.1] DSpark context KV: one stacked WKV GEMM and a KV-only insert (#71581)

### [46fe967](https://github.com/vllm-project/vllm/commit/46fe9678f0a82334c167aae9eba6fad133ae6257)

- **作者**: simon-veitner-redhat
- **时间**: 2026-12-04T15:34:48Z
- **提交信息**: [Model] Gemma 4 slot decision models (bison-1, groundhog-1) (#69478)

Signed-off-by: Simon Veitner <sveitner@redhat.com>
Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>

### [1a3421c](https://github.com/vllm-project/vllm/commit/1a3421c7ee22c6fe9b7ae527d6c5ea8bce3dbdd5)

- **作者**: Juan Villamizar
- **时间**: 2026-12-04T15:27:55Z
- **提交信息**: [ROCm] More gfx1250 models, di, and perf fixes  (#65716)

Signed-off-by: Juan Villamizar <jpvillam@amd.com>
Signed-off-by: Jaden Mathias <jaden.mathias@amd.com>
Signed-off-by: Daniel <danichan@amd.com>
Signed-off-by: Daniel Chan <Daniel.Chan@amd.com>
Signed-off-by: Juan Villamizar <100237675+jpvillam-amd@users.noreply.github.com>
Co-authored-by: Juan Villamizar <jpvillam@amd.com>
Co-authored-by: Jaden Mathias <jaden.mathias@amd.com>
Co-authored-by: Daniel <danichan@amd.com>
Co-authored-by: Claude Sonnet 5 <noreply@anthropic.com>
Co-authored-by: Daniel Chan <Daniel.Chan@amd.com>

### [c52e8fb](https://github.com/vllm-project/vllm/commit/c52e8fb840ed4d8c7f0f8aa3a59f9b4243c3c281)

- **作者**: Harry Mellor
- **时间**: 2026-12-04T15:23:23Z
- **提交信息**: [Bugfix][CI] Fix CPU Voxtral abort and MI300 RoPE lowering test (#71854)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [436f5d6](https://github.com/vllm-project/vllm/commit/436f5d674a70b9194e7188c3d0d65a26d9a09f61)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-04T15:10:19Z
- **提交信息**: [Core][Mamba] Normalize Mamba block-slot semantics with detached prefill checkpoints (#70994)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Antigravity <antigravity@google.com>

### [f8ddcff](https://github.com/vllm-project/vllm/commit/f8ddcff61070eddf3e57bf9fe7036fc383d29f01)

- **作者**: liuzhenwei
- **时间**: 2026-12-04T14:58:42Z
- **提交信息**: [XPU][CI] Only import ROCm platform on ROCm in DSpark SWA metadata test (#71764)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ddf4a04](https://github.com/vllm-project/vllm/commit/ddf4a047a06c103206e9e3f9f515c0803abe5fb3)

- **作者**: Aaron Hao
- **时间**: 2026-12-04T14:40:26Z
- **提交信息**: [LoRA][MoE] Drop the unused lora_base_layer_prefix from RoutedExperts (#71439)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e086d46](https://github.com/vllm-project/vllm/commit/e086d460a592ed63f7c9e7aab362a167ada95229)

- **作者**: Or Ozeri
- **时间**: 2026-12-04T14:35:46Z
- **提交信息**: [KV Offload] Refactor the CPU offload worker behind a per-platform API (#70073)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [276401a](https://github.com/vllm-project/vllm/commit/276401aa81037b7630dca04a20fe7e4606363b58)

- **作者**: Schwinn Saereesitthipitak
- **时间**: 2026-12-04T14:32:54Z
- **提交信息**: [KV Connector][NIXL] Add connector checkpoint hooks and restore NIXL P/D workers independently (#64371)

Signed-off-by: Schwinn Saereesitthipitak <schwinns@nvidia.com>
Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [0c1634b](https://github.com/vllm-project/vllm/commit/0c1634b03aa5c6976f098485b0da6050db7c4514)

- **作者**: Ganesh R
- **时间**: 2026-12-04T13:59:09Z
- **提交信息**: [CPU][Zen] Give the int8 MoE experts slack for the in-place reorder (#62886)

Signed-off-by: Ganesh R <ganesh.r@amd.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>

### [8240171](https://github.com/vllm-project/vllm/commit/82401714cf0c48aac29df604a30c8aca40c50c70)

- **作者**: Bugen Zhao
- **时间**: 2026-12-04T13:50:15Z
- **提交信息**: [Rust Frontend] Match delimited reasoning delimiters as tokens in the output grammar (#71799)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [34ea0d5](https://github.com/vllm-project/vllm/commit/34ea0d53bdf6716af1fb051dc3cb5220cb6e28af)

- **作者**: Qiming Bao
- **时间**: 2026-12-04T13:34:13Z
- **提交信息**: [Bugfix][Frontend] Fix Responses input imports on older Python 3.11 (#70015)

Signed-off-by: Qiming Bao <qbao775@aucklanduni.ac.nz>
Signed-off-by: chaunceyjiang <chaunceyjiang@gmail.com>
Co-authored-by: chaunceyjiang <chaunceyjiang@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b3ac3d2](https://github.com/vllm-project/vllm/commit/b3ac3d20906b0b582254895649c90bdf414a591a)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-04T13:22:46Z
- **提交信息**: [Dependency] Bump flashinfer-python to 0.7.6.post1 to restore SM90 AOT MoE on H100 (#71868)

Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>

### [c7ba234](https://github.com/vllm-project/vllm/commit/c7ba23444762997be2fd4566a8aac1d764f6815e)

- **作者**: Chenlitao1e
- **时间**: 2026-12-04T13:19:50Z
- **提交信息**: [Perf][Frontend] Encode Cohere base64 embeddings directly from tensors (#71734)

Signed-off-by: Chenlitao1e <chenlitao1231@163.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [3a3294f](https://github.com/vllm-project/vllm/commit/3a3294feba150b371e4b5740206106c8a72099b9)

- **作者**: Shuojie
- **时间**: 2026-12-04T12:58:54Z
- **提交信息**: [−1.2 min][CI] Build the arm64 CUDA image with a registry layer cache (#71132)

Signed-off-by: Shuojie Wang <latioswang@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9ee2a58](https://github.com/vllm-project/vllm/commit/9ee2a58385840d2860afd6d3875aec51f306cd8d)

- **作者**: Martin Hickey
- **时间**: 2026-12-04T12:54:05Z
- **提交信息**: [Rust Frontend] Support logprobs and prompt logprobs in GrpcLlm (#71631)

Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9dbd03e](https://github.com/vllm-project/vllm/commit/9dbd03e29adf9c30f01ab7d1493ae7136165a2e0)

- **作者**: Bugen Zhao
- **时间**: 2026-12-04T12:51:20Z
- **提交信息**: [Rust Frontend] Resolve Hub model files per file over partial HF caches (#71519)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2c21c02](https://github.com/vllm-project/vllm/commit/2c21c021a1d5c303ca6fb3f4a94a89cb5f0f0614)

- **作者**: Bugen Zhao
- **时间**: 2026-12-04T12:49:43Z
- **提交信息**: [Rust Frontend] Force Qwen Coder family tool-call markers as tokens in the output grammar (#71798)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ced30cf](https://github.com/vllm-project/vllm/commit/ced30cf1d3a4d60a51f687a62614e0d345b44972)

- **作者**: Bugen Zhao
- **时间**: 2026-12-04T12:35:02Z
- **提交信息**: [Rust Frontend] Refresh `rust/AGENTS.md` with renderer, parser, and model-support conventions (#71777)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a2c4b2d](https://github.com/vllm-project/vllm/commit/a2c4b2d01b49066cce21b1230392107a1b93a938)

- **作者**: Mehdi Ghanimifard
- **时间**: 2026-12-04T11:30:06Z
- **提交信息**: [ROCm][Perf] AITER FA: build the chunk token-to-row table with a search (#69380)

Signed-off-by: Mehdi Ghanimifard <mghanimi@amd.com>
Signed-off-by: Mehdi Ghanimifard <mehdi.ghanimifard@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [455bd49](https://github.com/vllm-project/vllm/commit/455bd4915b212faffc208e0702c4d8bb989e18af)

- **作者**: crown
- **时间**: 2026-12-04T11:21:22Z
- **提交信息**: [Bugfix][Transformers backend] Offset positions of RoBERTa-style encoders by their padding_idx (#70577)

Signed-off-by: GCSimba <44427703+GCSimba@users.noreply.github.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [764b7a4](https://github.com/vllm-project/vllm/commit/764b7a4a24bf632ec98e950010d74dc60498c11f)

- **作者**: Yichao Zhu
- **时间**: 2026-12-04T11:18:10Z
- **提交信息**: [Doc][AMD] Add Kimi-K3.1-Pro MoRI P/D recipe (#71832)

Signed-off-by: Yichao Zhu <Yichao.Zhu@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [2dab113](https://github.com/vllm-project/vllm/commit/2dab11399a5f302f93101fc696284640974564d0)

- **作者**: Pablo Fernandez
- **时间**: 2026-12-04T10:26:43Z
- **提交信息**: [Rust Frontend] Support repetition detection over gRPC (#71663)

Signed-off-by: Pablo Fernandez <pablo@pablofernandez.tech>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>

### [645df2d](https://github.com/vllm-project/vllm/commit/645df2d7c2ee8d860a1a2b3c47549bc56663a34c)

- **作者**: Advay Monga
- **时间**: 2026-12-04T10:17:08Z
- **提交信息**: [Rust Frontend] Export HiSparseConnector metrics (#71156)

Signed-off-by: Advay Monga <advaymonga@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>

### [85be8bb](https://github.com/vllm-project/vllm/commit/85be8bbf5234a80618fd22ff7ff0cb3a751456c0)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-04T09:55:17Z
- **提交信息**: [MM] Support mm_device_do_normalize for LLaVA (#70649)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [32befcb](https://github.com/vllm-project/vllm/commit/32befcbd8285fec17073d04e4f7a4c7441975317)

- **作者**: ZhouXiaoya25
- **时间**: 2026-12-04T09:15:39Z
- **提交信息**: [XPU][UT] Use current_platform.device_type in single_pp_stage_test_worker (#71491)

Signed-off-by: ZhouXiaoya25 <xiaoya.zhou@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f31448d](https://github.com/vllm-project/vllm/commit/f31448d7991968a4bbe3065077cccf1a5f0ee7f9)

- **作者**: Shimi Bandiel
- **时间**: 2026-12-04T08:57:10Z
- **提交信息**: [Bugfix][Rust Frontend] Keep explicit zero penalties over gRPC (#71653)

Signed-off-by: Shimi Bandiel <shimib@google.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [199f4e5](https://github.com/vllm-project/vllm/commit/199f4e5a95d22542db27d1390bb807d07cebf80e)

- **作者**: Matt
- **时间**: 2026-12-04T08:43:47Z
- **提交信息**: [ROCm][Attention] AITER FA: FP8-query prefill attention (use_prefill_query_quantization) (#67145)

Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Signed-off-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [43cb1e9](https://github.com/vllm-project/vllm/commit/43cb1e9c614a6a2e68f30c17845e943115f12b17)

- **作者**: linitra24
- **时间**: 2026-12-04T08:38:05Z
- **提交信息**: [LoRA][Perf] Route absorbed MLA kv_b_proj through Punica (#69435)

Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [5bfeb27](https://github.com/vllm-project/vllm/commit/5bfeb27fe71595b74e740766f58fd1500bbbcd12)

- **作者**: Jee Jee Li
- **时间**: 2026-12-04T08:35:32Z
- **提交信息**: [CI][ROCm] Run Inkling 2 tests from the repository root (#71792)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Codex <codex@openai.com>

### [c7bd65a](https://github.com/vllm-project/vllm/commit/c7bd65a6f849dbd1219fab35e652d71af70f4fb9)

- **作者**: stefankoncarevic
- **时间**: 2026-12-04T08:27:25Z
- **提交信息**: [CI][ROCm] Fill the model info cache in the background at AMD job start (#71613)

Signed-off-by: Stefan Koncarevic <stefan.koncarevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [63db90b](https://github.com/vllm-project/vllm/commit/63db90bbda2157442334fa7b5e0be555ce60256a)

- **作者**: linitra24
- **时间**: 2026-12-04T08:08:19Z
- **提交信息**: [LoRA] Support language-backbone LoRA for LFM3-VL (#71736)

Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>

### [9ed0408](https://github.com/vllm-project/vllm/commit/9ed0408395c9e5aa9bdfd6e92cabe952850c60ed)

- **作者**: Hemanth Acharya
- **时间**: 2026-12-04T08:05:10Z
- **提交信息**: [AMD][DSV4.1Flash] Quantize MoE activations to MXFP8 before the MoRI dispatch (#61962)

Signed-off-by: Hemanth Acharya <heachary@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Rohan Potdar <rohan.potdar@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [1dcf4c1](https://github.com/vllm-project/vllm/commit/1dcf4c1ec450e10dae67e879d27296a8e80db979)

- **作者**: snivertynv
- **时间**: 2026-12-04T08:02:39Z
- **提交信息**: [Perf] Batch per-output sample logprobs in EngineCoreOutputs for transport (#67506)

Signed-off-by: Sriharsha Niverty <sniverty@nvidia.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>

### [14fa594](https://github.com/vllm-project/vllm/commit/14fa594e52661624bc959e96e19394495e9c0ec8)

- **作者**: Dylan
- **时间**: 2026-12-04T08:02:09Z
- **提交信息**: [Rust Frontend][gRPC] Report prompt cache counts on the prompt frame (#71527)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [64cfeca](https://github.com/vllm-project/vllm/commit/64cfecada7301207783e75c9217eda2ad4a08d4f)

- **作者**: Bowen Wang
- **时间**: 2026-12-04T07:54:07Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: B200 AgentX preset, align with InferenceX#5279 (#71796)

Signed-off-by: Bowen Wang <bowen@inferact.ai>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [e9316b5](https://github.com/vllm-project/vllm/commit/e9316b5bd79b270d6fda660a633f4882523effe7)

- **作者**: Sravan Jangam
- **时间**: 2026-12-04T07:46:02Z
- **提交信息**: docs(security): fix endpoint inventory — dev-only RLHF routes, fault_tolerance, metrics (#57153)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Sravanjangam <sravanjangam@gmail.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [691e207](https://github.com/vllm-project/vllm/commit/691e207d44926b58afddf0cb69b231aa31b7cbfc)

- **作者**: Bugen Zhao
- **时间**: 2026-12-04T07:38:22Z
- **提交信息**: [Rust Frontend] Add lossless JSON forms for gRPC `Struct` fields (#71018)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Kaushik Mitra <kaushikmitra@google.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [40455be](https://github.com/vllm-project/vllm/commit/40455be3d49f99b2440864a1cbbd34f77e3c0c90)

- **作者**: aoshen02
- **时间**: 2026-12-04T07:06:51Z
- **提交信息**: [Misc][AuxOutput] Warn when missing routed experts refuse KV connector hits (#71566)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [498ff92](https://github.com/vllm-project/vllm/commit/498ff929b13e85a31ab220b878e1ace340e3913a)

- **作者**: aoshen02
- **时间**: 2026-12-04T07:06:45Z
- **提交信息**: [RL] Aux outputs: release the samples that share a cache salt one by one (#69771)

Signed-off-by: aoshen524 <aoshen524@gmail.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: aoshen524 <aoshen524@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c6d15eb](https://github.com/vllm-project/vllm/commit/c6d15eb1b851d0bfbaa4002180eb9ff060d5260d)

- **作者**: liuzhenwei
- **时间**: 2026-12-04T07:05:45Z
- **提交信息**: [CI][XPU] Re-enable test_speculators_correctness.py in Intel CI (#71508)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [98fce9f](https://github.com/vllm-project/vllm/commit/98fce9fc5218adae5ae8fdc0586d4c0d7fdcf8fd)

- **作者**: Oliver Yu
- **时间**: 2026-12-04T07:05:33Z
- **提交信息**: [ROCm][Perf] Use 64 split-KV segments for small decode batches on gfx942 (#66485)

Signed-off-by: Oliver Yu <tc3oliver@gmail.com>
Signed-off-by: Oliver Yu <57586652+tc3oliver@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d6ee23f](https://github.com/vllm-project/vllm/commit/d6ee23fd2e8e9994ce05127c154f23822e8c1b50)

- **作者**: David Cheung
- **时间**: 2026-12-04T07:02:35Z
- **提交信息**: [Model] Add Ergo support (#71117)

Signed-off-by: David Cheung <d7cheung@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [e6c9c45](https://github.com/vllm-project/vllm/commit/e6c9c45872087604333cc69493c98ed4be764e68)

- **作者**: Qi Wang
- **时间**: 2026-12-04T06:50:46Z
- **提交信息**: [Bugfix][EC] Invalidate CPU embeddings on encoder cache reset (#70949)

Signed-off-by: furionw <qiwa@nvidia.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty@inferact.ai>

### [3113c6a](https://github.com/vllm-project/vllm/commit/3113c6a78908234c93d078ad033df5af499191f8)

- **作者**: Oliver Yu
- **时间**: 2026-12-04T06:34:50Z
- **提交信息**: [ROCm][Perf] Tune MXFP4 MoE tiles on gfx942 (#66484)

Signed-off-by: Oliver Yu <tc3oliver@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5fb3ca2](https://github.com/vllm-project/vllm/commit/5fb3ca2bb2333d2f32fbe3b7d257f5d10399e452)

- **作者**: frida-andersson
- **时间**: 2026-12-04T06:27:36Z
- **提交信息**: [Bugfix][ROCm][DSv4.1] Fix online fp8_per_channel on gfx942 with and without --monokernel (#68189)

Signed-off-by: Frida Andersson <fanderss@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b9f240b](https://github.com/vllm-project/vllm/commit/b9f240bc9a30b42b8c012e1942dd70d6a72e3d20)

- **作者**: Johnson Shi
- **时间**: 2026-12-04T06:12:40Z
- **提交信息**: [Frontend][Multimodal] Support Azure Blob Storage in features.kwargs_refs (#70913)

Signed-off-by: Johnson Shi <13926417+johnsonshi@users.noreply.github.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Tianyu Guo <guoty@inferact.ai>

### [9bf3920](https://github.com/vllm-project/vllm/commit/9bf3920799299413edbed2e23ad1f216dc5e0e91)

- **作者**: Ruinan Ma
- **时间**: 2026-12-04T05:53:12Z
- **提交信息**: [Bugfix][EPLB] Fix startup hangs with a pipeline stage that has no MoE layers (#66013)

Signed-off-by: mrn3088 <ruinan.ma@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5d297d1](https://github.com/vllm-project/vllm/commit/5d297d15e3090e845987d857ea54f71ffd123e35)

- **作者**: Yifei Wang
- **时间**: 2026-12-04T05:48:57Z
- **提交信息**: [KV Connector][Mooncake] Support KV cache reuse across different PP sizes or layer partitions (#67532)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Signed-off-by: Yifei Wang <yifeiw203@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a3c4948](https://github.com/vllm-project/vllm/commit/a3c49484e71c8ade419e2a202c09ee28c04a00a1)

- **作者**: Matvei Pashkovskii
- **时间**: 2026-12-04T04:58:12Z
- **提交信息**: [ROCm][Perf] Enable AITER fuse_qk_norm_rope_kvcache for Gemma4 (head_dim 512 + V-norm) (#53918)

Signed-off-by: Matvei Pashkovskii <mpashkov@amd.com>
Signed-off-by: Matvei Pashkovskii <mpashkovskii@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Matvei Pashkovskii <mpashkovskii@users.noreply.github.com>
Co-authored-by: Kimi <noreply@moonshot.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d7ed8e8](https://github.com/vllm-project/vllm/commit/d7ed8e8884f548a0844bdaf8f97d97baba876fe7)

- **作者**: TJian
- **时间**: 2026-12-04T04:49:18Z
- **提交信息**: [ROCm] [Feat] Enable HiSparse on ROCm (#60358)

Signed-off-by: tjtanaa <tunjian.tan@embeddedllm.com>
Co-authored-by: Andy Friedrich <afriedri@amd.com>

### [11f8353](https://github.com/vllm-project/vllm/commit/11f8353ae74f0138ba1af4d01e36e0fff3f116cb)

- **作者**: roikoren755
- **时间**: 2026-12-04T04:43:04Z
- **提交信息**: [Bugfix][Model] Nemotron Shortcut: remove GPU syncs from ragged MTP verify in GDP (#71316)

Signed-off-by: Roi Koren <roik@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [29bb169](https://github.com/vllm-project/vllm/commit/29bb169526faeaeccd8a250d132819c2b6c8c15f)

- **作者**: Mehdi Ghanimifard
- **时间**: 2026-12-04T04:26:16Z
- **提交信息**: [ROCm][Perf] AITER FA: build the extend metadata without a host sync (#69378)

Signed-off-by: David Cheung <d7cheung@gmail.com>
Signed-off-by: Mehdi Ghanimifard <mghanimi@amd.com>
Signed-off-by: Mehdi Ghanimifard <mehdi.ghanimifard@amd.com>
Co-authored-by: David Cheung <d7cheung@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4e6372f](https://github.com/vllm-project/vllm/commit/4e6372f45e16c09a908ebdd089106597b6fa3b5b)

- **作者**: Jiayi Yan
- **时间**: 2026-12-04T03:04:58Z
- **提交信息**: [Recipe] Enable Qwen4-35B-A3B FP8 on M890 (#71741)

Signed-off-by: Jiayi Yan <1195343015@qq.com>

### [9b772c3](https://github.com/vllm-project/vllm/commit/9b772c33503bedbe458bb9a3dc2a45ce93a0e21c)

- **作者**: Hao Xu
- **时间**: 2026-12-04T02:58:31Z
- **提交信息**: [KV Connector] Update FlexKVConnectorV1 to the current connector API (#70788)

Signed-off-by: Hao Xu <xuhao269634@163.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [708fea5](https://github.com/vllm-project/vllm/commit/708fea576178631cc5093e93682367926c84e999)

- **作者**: JulienDarve
- **时间**: 2026-12-04T02:39:08Z
- **提交信息**: [Rust Frontend][gRPC] Stream KV cache events (#69539)

Signed-off-by: Julien Darve <jdarve@NVIDIA.com>
Co-authored-by: Alec Flowers <aflowers@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [eca2dfe](https://github.com/vllm-project/vllm/commit/eca2dfecd0621212c0fe37ea9954e42143ef2758)

- **作者**: Rohan Potdar
- **时间**: 2026-12-04T02:17:43Z
- **提交信息**: [ROCm][CI] Bump the ROCm 10.1 image to torch 2.14 (#62530)

Signed-off-by: Rohan Potdar <rohan.potdar@amd.com>
Signed-off-by: Rohan138 <rohanpotdar138@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [67664d0](https://github.com/vllm-project/vllm/commit/67664d0bfc43b25ecfbd446447b65b00a7998f42)

- **作者**: Thien Tran
- **时间**: 2026-12-04T02:14:26Z
- **提交信息**: [Recipe] Add Qwen4-35B-A3B (#71737)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: billishyahao <bill.he@amd.com>
Co-authored-by: Jiayi Yan <1195343015@qq.com>
Co-authored-by: Hongxia Yang <62075498+hongxiayang@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e477da4](https://github.com/vllm-project/vllm/commit/e477da42f8be151e625b7276764b5e9907d01dbf)

- **作者**: Guancheng Fu
- **时间**: 2026-12-04T02:11:00Z
- **提交信息**: [XPU][LoRA] Support FP8 and W4A16 MoE LoRA via XpuFusedMoe hooks (#61310)

Signed-off-by: Guancheng Fu <guancheng.fu@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [45c4f24](https://github.com/vllm-project/vllm/commit/45c4f24f97755c8c1f256497d7ee7021f167d45e)

- **作者**: Shanshan Shen
- **时间**: 2026-12-04T01:56:44Z
- **提交信息**: [ROCm][Perf][DSv4.1] Build the SWA decode metadata in one or two launches at any batch size on gfx950 (#71560)

Signed-off-by: shen-shanshan <467638484@qq.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [1605530](https://github.com/vllm-project/vllm/commit/1605530a5dbc9f75127ff9a0c23daa5c8f2cd51f)

- **作者**: Shanshan Shen
- **时间**: 2026-12-04T01:54:18Z
- **提交信息**: [ROCm][Perf][DSv4.1] Use MHCPostOp for the DSpark draft's last post-mix (#71525)

Signed-off-by: shen-shanshan <467638484@qq.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [3aeab94](https://github.com/vllm-project/vllm/commit/3aeab94e316bb6135aac99bb36d356f53aaa6b8c)

- **作者**: Yifei Wang
- **时间**: 2026-12-04T01:40:11Z
- **提交信息**: [Perf][PP] Move sampled-token broadcast to copy engines to avoid SM contention on non-last stages (#70919)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Chengcheng Pei <5881383+chengchengpei@users.noreply.github.com>

### [90db80e](https://github.com/vllm-project/vllm/commit/90db80ed04f7c5a78cbcb0294be9233404b1689a)

- **作者**: Matt
- **时间**: 2026-12-04T01:34:07Z
- **提交信息**: [ROCm][Perf] wvSplitK: packed bf16 dot on gfx950 (#69142)

Signed-off-by: Matt <156021403+mawong-amd@users.noreply.github.com>
Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Claude Code (GLM 5.3) <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a5969db](https://github.com/vllm-project/vllm/commit/a5969db85cff9df8542d3b898415e547757259e7)

- **作者**: Zheng Gong
- **时间**: 2026-12-04T01:19:36Z
- **提交信息**: [ROCm][Perf][DSv4] gfx942 sparse MLA decode: one workgroup per 32 heads (#69090)

Signed-off-by: Zheng Gong <zgong@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b20c893](https://github.com/vllm-project/vllm/commit/b20c89322616032869c20a93323747a59bf1ab33)

- **作者**: mikume
- **时间**: 2026-12-04T01:12:08Z
- **提交信息**: [MM] Support mm_device_do_normalize for InternVL (#71335)

Signed-off-by: gordan12 <gordan941222@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [663027d](https://github.com/vllm-project/vllm/commit/663027d9d9715854f20a68d87f4ce0faee104091)

- **作者**: indivats
- **时间**: 2026-12-04T01:02:52Z
- **提交信息**: [ROCm][Model] Add Inkling 2 Small support on ROCm (#67685)

Signed-off-by: Indira Vats <Indira.Vats@amd.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [c74eab1](https://github.com/vllm-project/vllm/commit/c74eab17f1fdf681ee4e02c640779a677470b200)

- **作者**: Oxana Korzh
- **时间**: 2026-12-04T00:49:38Z
- **提交信息**: [ROCm] DSv4.1 mono: merge K2(l) + K1(l+1) at TP4 (#71677)

Signed-off-by: Oxana Korzh <okorzh@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-05
**监控日期**: 2026-12-04
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8123
- **最后更新**: 2026-12-05T02:40:47Z

## 提交统计

- **昨日提交总数**: 13
- **提交者数量**: 12
- **主要提交者**: wangyu, Yan Cao, Aiminer

## AI分析总结

## vllm-omni 昨日提交分析（13 条）

### 1. 主要更新类型
- **Bug修复**（5 条，占比最高）：涵盖扩散语音时间戳、torch.compile 兼容性、NPU 硬件算子回退等
- **CI/构建优化**（3 条）：NPU E2E 按源变更过滤、GPU 测试复用 DAC codec、LTX-2.5 周期任务跳过
- **性能优化**（1 条）：helios 模型分段向量调制矩阵化
- **功能新增/基础设施**（1 条）：Duplex 动作捕获引擎契约（RFC 1/3 首个分片）
- **API 改进**（1 条）：图像生成接口流式响应
- **硬件支持**（1 条）：ROCm gfx1250 上 Wan2.2-T2V 启用
- **文档更新**（2 条）：环境变量表格重排、微信二维码更新

### 2. 关键变更点与项目方向的关系
项目定位是"为所有人提供简单、快速、廉价的全模态模型服务"。本次提交体现了三条主线：
- **多模态模型覆盖面扩展**：ROCm 上启用 Wan2.2 文生视频（Diffusers 路径），图像生成 API 支持流式输出，符合"omni-modality serving"的核心使命
- **全栈硬件生态**：同时出现 ROCm（AMD）、Ascend NPU（华为）、MThreads（MT-GPU）相关修复与支持，表明项目在积极构建异构硬件矩阵
- **全双工（Duplex）核心能力**：动作捕获引擎契约提交（RFC 10536 1/3）开启了全双工交互的系统性建设，这是从单向问答走向实时对话的关键架构演进

### 3. 对项目的影响和潜在意义
- **稳定性提升**：FA3 varlen 回退对 torch.compile 透明化、omni_client_multimodal_output_keys 在 MRv2 AR runner 中生效等修复，降低了多模态推理链路的隐蔽故障风险
- **CI 成本与效率**：NPU E2E 按源变更过滤是典型的"增量测试"实践，可显著缩短反馈周期，对多硬件矩阵的仓库尤为重要
- **性能瓶颈优化**：helios 将调制从 `[B, S, 6, D]` 展开态改为在段向量上物化，直接针对显存带宽热点，对长序列视频/语音生成场景收益明显
- **API 体验**：图像生成流式响应减少首字节延迟，对交互式应用是实质改善

### 4. 值得关注的技术点
- **Duplex 动作捕获引擎**（12 号提交）：包含 capability、schema、ledger、carrier、post-close retrieval 五要素，是一套完整的契约式设计，作为 RFC 1/3 预示后续两批提交将涉及执行与集成，建议持续跟踪
- **NPU LayerNorm/Wan RMSNormVAE CPU 回退修复**：暴露了 Ascend 算子覆盖缺口，ABot-World float64 警告也提示 dtype 管理在扩散模型中的复杂性
- **AI 辅助开发痕迹**：多条提交出现 Claude / Cursor Agent 联署，反映该项目已规模化采用 AI 结对编程
- **DAC codec 复用**：channels-last 测试中复用编解码器，是 GPU 测试基础设施的细节优化

### 5. 对项目发展的整体影响
README 强调"Easy, fast, and cheap"三项目标。昨日提交在三个维度均有推进：**Easy** 体现在文档表格重组与 API 流式化；**Fast** 体现在 helios 性能优化与 CI 增量过滤；**cheap** 通过减少冗余测试与硬件算子回退降低使用门槛。多硬件（ROCm/NPU/MThreads）并行推进巩固了其作为全模态服务层的跨平台定位，而 Duplex RFC 的启动则标志着项目开始为实时全双工交互这一下一代能力奠定基础。整体看，仓库处于"夯实多模态基础 + 布局全双工未来"的双轨发展阶段。

## 详细提交记录

### [80a7d92](https://github.com/vllm-project/vllm-omni/commit/80a7d9286cf34b0973fe1fd525a0d1c0c63db23b)

- **作者**: Lingwei1943
- **时间**: 2026-12-04T22:40:34Z
- **提交信息**: [Docs] re-seat the #9697 env-var rows into the Serving and runtime table (#10903)

Signed-off-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: Hongsheng Liu <liuhongsheng4@huawei.com>

### [b78f2a1](https://github.com/vllm-project/vllm-omni/commit/b78f2a1ae915c373ac44c0417bb32cf6e32f300f)

- **作者**: Daniel Chan
- **时间**: 2026-12-04T14:52:53Z
- **提交信息**: [ROCm][gfx1250] Wan2.2-T2V-A14B-Diffusers enablement (#10761)

Signed-off-by: Daniel Chan <Daniel.Chan@amd.com>
Co-authored-by: haic0 <149741444+haic0@users.noreply.github.com>

### [ca116d1](https://github.com/vllm-project/vllm-omni/commit/ca116d15f1947422129c84ff7398dcbe7e13d933)

- **作者**: Liuchenbing-2026
- **时间**: 2026-12-04T14:52:24Z
- **提交信息**: [Bugfix] Reject unsupported word timestamps in diffusion speech (#8884)

Signed-off-by: liuchenbing <chenliumail@163.com>
Co-authored-by: liuchenbing <chenliumail@163.com>

### [0c755f3](https://github.com/vllm-project/vllm-omni/commit/0c755f3289b92efe7618a0f5f327252471b71219)

- **作者**: wangyu
- **时间**: 2026-12-04T14:50:06Z
- **提交信息**: [CI/Build] Reuse DAC codecs in channels-last GPU tests (#11601)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [10554d6](https://github.com/vllm-project/vllm-omni/commit/10554d6285e270ada19e17712db25cb0d8ac6fd8)

- **作者**: Yan Cao
- **时间**: 2026-12-04T14:07:17Z
- **提交信息**: [perf][helios] Materialize block modulation on segment vectors instead of expanded [B, S, 6, D] (#11394)

Signed-off-by: Yan Cao <31481315+yancaocn@users.noreply.github.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

### [4a7af15](https://github.com/vllm-project/vllm-omni/commit/4a7af154cab096586db8428a5e87a105ceab3441)

- **作者**: R0CKSTAR
- **时间**: 2026-12-04T11:59:45Z
- **提交信息**: [API] Stream image file responses directly from /v1/images/generations (#11252)

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

### [5dd5117](https://github.com/vllm-project/vllm-omni/commit/5dd51173a66893a415bfe8c22c389967420f8fd8)

- **作者**: changwoo sohn
- **时间**: 2026-12-04T08:23:36Z
- **提交信息**: [Bugfix] Keep the vLLM FA3 varlen dense fallback opaque to torch.compile (#11451)

Signed-off-by: ufoscw <3770446+ufoscw@users.noreply.github.com>
Signed-off-by: dengyunyang <584797741@qq.com>
Co-authored-by: ufoscw <3770446+ufoscw@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [f94dce6](https://github.com/vllm-project/vllm-omni/commit/f94dce606566fa91c6ad237e2c48b515212a2813)

- **作者**: Pang Wei Siong
- **时间**: 2026-12-04T07:27:47Z
- **提交信息**: [Bugfix] Honour omni_client_multimodal_output_keys in MRv2 AR runner (#11148)

Signed-off-by: Pang Wei Siong <weisiongp@gmail.com>

### [1aba81a](https://github.com/vllm-project/vllm-omni/commit/1aba81a88615c50122209095910b39dc24412ed1)

- **作者**: 汪志鹏
- **时间**: 2026-12-04T05:06:55Z
- **提交信息**: [Doc] Update vLLM-Omni WeChat QR code (#11658)

### [5c3a91d](https://github.com/vllm-project/vllm-omni/commit/5c3a91d8d78adbd5c4f2b365a31b6a975c031e8b)

- **作者**: wangyu
- **时间**: 2026-12-04T05:06:02Z
- **提交信息**: [CI/Build] Filter NPU Ready E2E jobs by source changes (#11615)

Signed-off-by: wangyu <410167048@qq.com>
Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [5496855](https://github.com/vllm-project/vllm-omni/commit/5496855c9cbe1391c28195701ab7641358308a84)

- **作者**: Wang  fuyin
- **时间**: 2026-12-04T04:09:43Z
- **提交信息**: [CI/Build] Skip affected LTX-2.5 weekly cases and document CUDA workaround (#10844)

Signed-off-by: Acerak01-fy <187926210+Acerak01-fy@users.noreply.github.com>
Co-authored-by: Acerak01-fy <187926210+Acerak01-fy@users.noreply.github.com>

### [9a765c2](https://github.com/vllm-project/vllm-omni/commit/9a765c28066fdca3f96f6e7bc2a9a3f756dfbc21)

- **作者**: Cheung Ka Wai
- **时间**: 2026-12-04T01:43:33Z
- **提交信息**: [Core][Duplex] Action capture engine contract: capability, schema, ledger, carrier and post-close retrieval (RFC #10536 1/3) (#11493)

Signed-off-by: Mike Cheung <zhtmike@gmail.com>

### [515e6dc](https://github.com/vllm-project/vllm-omni/commit/515e6dc0a81774af635de35bdbcf1a9171b1a6b9)

- **作者**: Aiminer
- **时间**: 2026-12-04T01:34:50Z
- **提交信息**: [Bugfix][Hardware][Ascend] Fix NPU LayerNorm/Wan RMSNormVAE CPU fallback and ABot-World float64 warning (#11334)

Signed-off-by: pop-aiminer <134584385+pop-aiminer@users.noreply.github.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

---
