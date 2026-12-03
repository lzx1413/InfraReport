# GitHub Stars 合并报告 - 2026-12-02

**合并日期**: 2026-12-03
**监控日期**: 2026-12-02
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


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2319
- **最后更新**: 2026-12-02T08:21:21Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: dongyang1006, Yusen Gao

## AI分析总结

# VeOmni 昨日提交分析（第 1/1 批）

## 1. 主要更新类型

- **功能新增**：新增了 MXFP8（Microscaling FP8）格式的线性层和门控 MLP 算子实现
- **Bug修复/健壮性增强**：数据文件收集函数中对不支持的文件类型增加警告并跳过处理

## 2. 关键变更点及其与项目方向的关系

- **MXFP8 功能算子**：VeOmni 的核心定位是"以模型为中心的分布式训练配方库"，MXFP8 是当前大模型训练中主流的低精度训练格式（支持微缩放的 FP8 方案）。新增功能化的 MXFP8 linear 和 gated MLP，说明项目正在持续扩展其**混合精度训练算子库**，使用户能在不同硬件后端（如 NVIDIA Blackwell 架构原生支持 MXFP8）上直接使用高性能低精度算子，而无需依赖外部库的特定绑定。
- **数据管道健壮性**：`get_data_files` 是数据加载的入口函数，增加对不支持文件的警告与跳过，直接对应项目"扩展任意模态训练"的目标——多模态数据集往往混杂各种文件格式，此修复降低了用户在配置异构数据集时的报错概率，提升了开箱即用体验。

## 3. 对项目的影响和潜在意义

- **降低混合精度训练门槛**：功能化（functional）的 MXFP8 实现意味着不依赖模块化参数对象，更灵活地嵌入自定义训练流程，配合 VeOmni 的分布式配方可直接组合使用。
- **提升数据加载容错性**：在多模态场景下，数据目录中常包含 README、元数据 JSON、缩略图等非训练文件，自动跳过避免了用户手动清理数据目录的负担。
- 两项提交分别从**计算层**和**数据层**加固了训练基础设施，符合项目"降低大规模多模态训练复杂度"的总体方向。

## 4. 值得关注的技术点

- **MXFP8 格式细节**：MXFP8 是 OCP 定义的微缩放 FP8 标准，每个 32 元素块共享一个指数缩放因子，相比传统 FP8 更易保证数值精度。功能化实现需要处理块对齐、缩放因子计算等底层细节，值得深入阅读代码实现方式。
- **gated MLP 覆盖**：同时提供 gated MLP（如 SwiGLU 结构）的 MXFP8 版本，说明实现已覆盖主流 LLM 常用激活结构，而非仅支持朴素线性层。
- **协作模式**：通过 PR 编号（#1407、#1522）合入，且有 Co-authored-by 标记，反映项目采用规范的开源协作流程。

## 5. 对项目发展的整体影响

结合 README 背景，VeOmni 致力于为"任意模态模型"提供可扩展的分布式训练配方。这两项提交分别推进了两条关键能力线：**一是低精度计算算子的持续扩充**（对齐前沿硬件加速趋势，如 Blackwell 原生 MXFP8 支持），**二是数据管道对多模态异构数据的适配能力**。二者共同强化了项目"开箱即用、覆盖全栈"的定位，使 VeOmni 在大模型低精度训练和多模态数据管理两个维度上更具竞争力。未来可关注 MXFP8 算子是否进一步扩展到注意力机制等组件，以及是否有对应的性能基准测试数据发布。

## 详细提交记录

### [c066f02](https://github.com/ByteDance-Seed/VeOmni/commit/c066f0225fcfd7667d0c334c5a431ee47488b548)

- **作者**: Yusen Gao
- **时间**: 2026-12-02T08:14:29Z
- **提交信息**: [ops] feat: add functional MXFP8 linear and gated MLP (#1407)

### [08ea9e0](https://github.com/ByteDance-Seed/VeOmni/commit/08ea9e0d8c8cbefe4caea2ecc31b2406b71acf43)

- **作者**: dongyang1006
- **时间**: 2026-12-02T02:29:52Z
- **提交信息**: [data, docs] fix: warn and skip unsupported files in get_data_files (#1522)

Co-authored-by: Coach257 <45021066+Coach257@users.noreply.github.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3048
- **最后更新**: 2026-12-03T01:07:26Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: Yang Yong (雍洋), Zicheng Weng

## AI分析总结

## LightX2V 昨日提交分析

### 1. 主要更新类型
- **功能新增**：CPU权重预加载缓存机制
- **文档更新**：贡献指南改进

### 2. 关键变更点
- **权重缓存功能**：新增独立预加载进程，在CPU内存中保存模型权重，支持Wan和H3 worker共享复用
- **触发方式**：通过配置文件添加 `cpu_weight_store` 参数启用
- **贡献指南**：优化代码贡献流程说明

### 3. 项目影响
- **启动加速**：框架重启时无需重新加载权重，显著减少启动时间
- **内存优化**：多worker共享CPU权重，避免重复加载
- **开发效率**：清晰的贡献指南降低社区参与门槛

### 4. 技术亮点
- **进程隔离设计**：预加载进程独立于主框架，确保稳定性
- **跨worker复用**：Wan和H3 worker共享权重机制，提高资源利用率
- **配置驱动**：通过简单配置即可启用，用户体验友好

### 5. 对项目发展的意义
这些提交强化了LightX2V"轻量化、快速"的核心定位。CPU权重缓存直接解决了视频生成模型权重大的痛点，通过预加载和内存复用技术显著提升框架性能。同时，完善的贡献指南为社区协作铺平道路，有助于吸引更多开发者参与。整体来看，这些改进使框架在实际部署场景中更加高效实用，为其在视频生成领域的竞争力提供了有力支撑。

## 详细提交记录

### [0e5e721](https://github.com/ModelTC/LightX2V/commit/0e5e721e1242f3bfb4a29a5ee842353fd3ebfa62)

- **作者**: Yang Yong (雍洋)
- **时间**: 2026-12-02T03:06:57Z
- **提交信息**: update contribute-code skills (#1781)

### [996fc61](https://github.com/ModelTC/LightX2V/commit/996fc61a738382e7b868b93f1c4261a645dc120a)

- **作者**: Zicheng Weng
- **时间**: 2026-12-02T02:47:43Z
- **提交信息**: feat(offload): reuse shared CPU weights across Wan and H3 worker with a preload process (#1780)

This feature is designed for accelerating bootstrap stage of this
framework. It uses a seperated preload process to hold weights in cpu
memory, so that when we restart the framework it does not need to reload
the weights.

This feature can be triggered by adding `"cpu_weight_store": "xxx"` in
config file.

<img width="941" height="1672" alt="LightX2V_CPU_Weight_Store"
src="https://github.com/user-attachments/assets/d03e2bdf-d15c-4a21-95a9-f5bae7c84910"
/>

---------

Co-authored-by: Yang Yong (雍洋) <yongyang1030@163.com>

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2350
- **最后更新**: 2026-12-02T19:51:33Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7053
- **最后更新**: 2026-12-02T22:23:56Z

## 提交统计

- **昨日提交总数**: 29
- **提交者数量**: 13
- **主要提交者**: Euynaheh, BrianXDong, Artem Perevedentsev

## AI分析总结

# FlashInfer 昨日 29 个提交合并分析

## 一、主要更新类型
昨日提交以**性能优化与专用内核新增**为主，辅以**Bug 修复、测试增强与工程流程治理**，覆盖 SM90/SM103/SM107/SM120 多代 GPU 架构。

## 二、关键变更点
**性能与功能新增**
- batch-invariant 路线继续推进：量化 API 消除每次调用的宿主开销（缓存全局 scale 常量、无宿主同步的跨流事件排序）；softmax/log_softmax/log_probs 通过重读型 cluster 成员在 B200 训练形状上追平 vLLM Triton，且严格保持逐位数值不变。
- 专用 MoE 后端爆发式增长：SM90 fp8-block-scale 快速路径、SM90 W4A16 MXFP4 latent-MoE（FP32 累加消除精度损失）、SM120 NVFP4 MegaMoE（覆盖 RTX PRO 5000 系列 EP4/8/16）、SM120 FP8 block-scale MoE 与 fp8 decode GEMM，以及 MegaMoE 多机专家并行（NCCL GIN、FP8 per-tensor/blockwise）。全部以 allowlist 契约接入统一 `MoELayer` API，经 `backend=auto` 自动路由。
- 注意力特化快速路径：SM103 DeepSeek-V4.1 稀疏 MLA 解码（MTP 验证 2.30x 加速）、SM103 fp8-QKV GQA 上下文注意力、SM90 FP8 分页 verify-decode（MTP）注意力内核（8 Q/1 KV 头、head dim 128、批 ≤128 等严格契约）、SM107 QSA top-k indexer CUDA 快路径、SDSA 索引器 FP8 支持（对接 vLLM Nemotron 需求）。
- `per_token_group_quant_8bit` 新增 CuTe-DSL sm90 后端，服务 SGLang 式 FP8 serving 热点。

**修复与工程治理**
- 修复 CuTe DSL 4.9 兼容性（`range` 值语义变化）、CUTLASS DSL acquire/commit 不平衡、测试导入作用域、Cake FMHA 测试预期、CI 镜像 PyTorch 导入顺序等问题；新增 NaN 页滑窗边界回归测试。
- 三层变更门禁成型：GPU 行为变更需内部 bot 响应、API 破坏性变更自动检测并需显式批准、工作流身份拆分修复 CI 排队阻塞；PR 模板新增测试覆盖自报要求，NVIDIA guardword 自动合规检查落地。

## 三、项目影响与意义
- **架构层面**：形成"专用 kernel + 统一 API + 自动路由 + 严格白名单"的可扩展矩阵，新增后端零配置生效、显式选择不静默回退，兼顾易用性与可审计性。
- **生态层面**：补齐 SM107/SM120 新硬件与 DeepSeek/Nemotron 前沿模型覆盖，缩短与 vLLM/SGLang 的集成距离；多机 EP 支撑超大规模 serving 部署。
- **治理层面**：项目正从快速迭代转向受控演进，API 与 GPU 行为稳定性获得与性能同等的重视，为生产级推理基础设施的长期地位奠定基础。

## 四、值得关注的技术点
- 常量张量缓存的 CUDA 图捕获旁路设计与 L2 重读归约树重摆放（零数值变化）。
- NCCL device bitcode 内联重写：不内联则 ptxas 忽略 `setmaxnreg` 并串行化 `wgmma`。
- AI 生成内核的生产化范式：tvm-ffi 入口、JIT 构建、contract guard、warmup、telemetry、kill switch 完整框架。
- FP8 MTP 内核 PV 阶段用 BF16 暂存的精度权衡（文档明确承认概率位丢失不可恢复）。
- 保守性能工程观：token 分段带宽只服务实测获胜域、确定性 tie-break 保证选择可复现。
- API 门禁通过扫描 git 对象而非执行 PR 代码，兼顾安全与准确。

这些提交共同推动 FlashInfer 在性能精耕、跨代硬件覆盖与工程可靠性三条主线上协同演进，整体呈现健康而克制的发展态势。

## 详细提交记录

### [76f90ef](https://github.com/flashinfer-ai/flashinfer/commit/76f90ef9495ddf8260f208409889a40cd5cb27e6)

- **作者**: Brian K. Ryu
- **时间**: 2026-12-02T22:03:22Z
- **提交信息**: perf(batch_invariant): quantizer host overhead -- a cached global-scale constant, pass-through operands and no per-call imports or views (#9912)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

Follow-up to #9695 (the sampling entries) for the batch-invariant
quantizers: `nvfp4_quantize(..., batch_invariant=True)` (per-tensor and
per-token), `mxfp8_quantize(..., batch_invariant=True)` and
`mxfp4_quantize(..., batch_invariant=True)`. No kernel output changes:
every entry returns the same bits, the kernels, their compile keys and
the dataflow are untouched; the changes are in the Python APIs.

The levers, all in the API:

* **The global scale** (`nvfp4_api._scale_tensor`): a 1-element fp32
tensor on the input's device passes through as it stands; a Python float
is a cached device constant -- one fill per (device, value) -- through
the new `flashinfer/batch_invariant/const_tensor.py`, which carries
#9695's semantics for such constants: the fill's event orders a reader
on another stream (device side, no host synchronisation), a CUDA-graph
capture bypasses the cache and fills its own tensor into the graph, the
cache is bounded. The sampling API's scalar-filter cache (`_const_rows`,
#9695) now delegates to the same helper; its cross-stream regression
test is unchanged.
* **Operands in the kernel's form pass through**: `_rows` returns a 2-D
unit-stride input without a view; a 2-D input's outputs are not
re-viewed to their own shape (the MXFP8 entry keeps its one dtype view);
the per-call `from .nvfp4_kernel import ...` / `from ...utils import
device_support_pdl` statements became module-level lookups resolved
once.

Host us per call (bf16, medians over the 9 cells per entry; the kernel
time is unchanged):

| entry | before | after | the operator's own path |
|---|---|---|---|
| `mxfp8_quantize` | 17.1 | 12.9 | 9.5 |
| `mxfp4_quantize` | 17.3 | 13.8 | 13.6 |
| `nvfp4_quantize`, global scale a device tensor | 20.6 | 15.0 | 15.2 |
| `nvfp4_quantize`, global scale a Python float | 23.4 (two kernels) |
16.0 (one kernel) | no float form |
| `nvfp4_quantize(per_token_activation=True)` | 22.3 | 16.3 | 34.2
(three kernels) |

The `fp4_quantize(..., batch_invariant=True)` entry and the `out=` paths
are unchanged in behaviour.

## 🔍 Related Issues

<!-- Link any related issues here -->

#9009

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

* **Improvements**
  * Quantization avoids unnecessary output reshaping for 2D inputs.
* Supported scale inputs produce consistent quantization results across
CUDA streams and during CUDA graph replay.
* Repeated constant values can be reused, while calls during CUDA graph
capture continue to create fresh values.
* Quantization and sampling reuse repeated constant values more
consistently across supported operations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [193fc3c](https://github.com/flashinfer-ai/flashinfer/commit/193fc3ccbacd95c29a057e34ca644d50c90a7389)

- **作者**: Brian K. Ryu
- **时间**: 2026-12-02T22:02:43Z
- **提交信息**: perf(batch_invariant): `softmax` / `log_softmax` / `log_probs` at trainer shapes -- Perf tuning  (#10261)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

**Current PR does not result in bitwise numerics change**

Under `batch_invariant=True` the three row reductions of the sampling
family (`softmax`, `log_softmax`, `log_probs`: the class `lse.row`)
trailed vLLM's Triton kernels on the B200 at trainer shapes -- 1024 rows
and more of fp32 logits -- at 0.7-0.9x for V = 151936 and 0.3-0.6x for
odd vocabularies (151643, the width vLLM hands the sampler for Qwen;
Granite's 49155), while leading 3-20x at decode (the measurement of
vllm-project/vllm#70929). This PR closes that inside FlashInfer. It
changes no numerics: every dispatcher pick is a member of the class's
enumerated configuration space, and the kernel changes are placements of
the same reduction trees -- the suite checks every member of the space,
the new ones included, bit for bit against the exact CPU model.

**Why the old picks lost.** These kernels read a row two or three times
(maximum, sum of exponentials, outputs). vLLM's Triton kernel does the
same from memory and sits at ~95 % of the memory rate of three reads and
a write, so a kernel that also takes its re-reads from memory can at
best tie it. On top of that the re-reading members paid a per-vector
bounds predicate and a `-inf` fill on every block, a padded tree's dead
CTAs held SMs, and an odd vocabulary (rows that start at any element)
loaded one element at a time.

**What changes.**

1. **Re-reading cluster members**: one row per cluster of 2-16 CTAs,
every CTA re-reading its own share. A cluster of C CTAs keeps 1 / C of a
single-CTA member's rows in flight, so the second and third reads come
from L2. They extend the configuration space of these three entries only
(`schedule.lse_valid_configs` = the shared `all_valid_configs` + these);
the draw and support kernels keep the shared space.
2. **The group form of the re-reading members**: a thread's share runs
as a runtime loop over groups of G blocks. A group is warp-uniformly
full (no predicate, no fill), boundary (the predicated form) or dead
(the combine's identity). It is the member's own placement with the
per-thread block factor split (G, share / G) -- the same tree. 3-9x less
code per kernel.
3. **Aligned pieces; the mixed-width form for odd vocabularies**: full
groups load and store through explicit aligned pieces from the thread's
run address. For rows that are only element-aligned the pieces follow
the row's alignment class (address mod 4 elements): 2-4 loads per
8-element run instead of 8, all inside the thread's own run. No staging
copy is made (one would cost about as much as the kernel).
4. **Live-CTA launch**: a re-reading cluster launches only the CTAs that
own a block inside the vocabulary (5 of 8 at 151936); the absent ranks
contribute the combine's identity at the cluster exchange.
5. **The dispatcher**: in the throughput regime (rows >= the SM count)
rows over 32768 elements take a re-reading cluster of 128-thread CTAs at
~64 KB of the row per CTA, constant in the row count -- a deployment,
and vLLM's warm-up, compile one kernel per (vocabulary, dtype, entry).
Part-keyed constants from sweeps on the B200 and on Rubin: the cluster
cap (8 CTAs on the B200 class, 16 from 2048 blocks of fp32; 16 on the
Rubin class), the narrow-vector member for the B200 class's two-pass
entry on fp32 rows from 1024 blocks (its wave of rows in flight fits the
126 MB L2: `log_probs` at 151936 x 4096, 733 -> 524 us), and where the
rule starts (aligned rows from 512 blocks on the Rubin class). The
two-pass entry on aligned rows keeps main's pick below 1024 blocks: main
reads those rows once with a register cluster, which is faster up to
~1000-4000 rows. The latency regime (fewer rows than SMs) is untouched.
6. **Host**: the dispatcher enumerates its spaces once per (vocabulary,
element size), so a batch size it has not seen costs ~4 us instead of
~120 us; a repeated call is unchanged (0.16 us).

The kernels of every member that is not a re-reading member are
untouched: their instruction streams are identical to main's (six
register-kept members compared).

**Measured.** CUPTI kernel time, L2 flushed before every call, mean of
30 calls, exclusive GPU. The FlashInfer entries as vLLM calls them
(`batch_invariant=True`; a 16-bit input with an fp32 row output),
upstream main (90aeb74a9) against this branch, each from its own tree
and workspace; vLLM's Triton kernels timed in the same session. B200
(SM100, 148 SMs), the ratio vLLM / FlashInfer (> 1 = FlashInfer faster),
main -> branch:

| vocabulary | entry | fp32, 1024 rows | fp32, 4096 rows | bf16, 1024
rows | bf16, 4096 rows |
|---|---|---|---|---|---|
| 151936 (padded) | `log_softmax` | 0.85 -> 1.31 | 0.72 -> 1.15 | 2.29
-> 3.10 | 2.16 -> 2.92 |
| 151936 (padded) | `softmax` | 0.87 -> 1.35 | 0.75 -> 1.24 | 2.27 ->
3.07 | 2.14 -> 2.89 |
| 151936 (padded) | `log_probs` | 1.06 -> 1.68 | 0.86 -> 1.46 | 1.59 ->
2.51 | 1.01 -> 1.95 |
| 151643 (odd) | `log_softmax` | 0.56 -> 1.42 | 0.49 -> 1.26 | 1.12 ->
3.01 | 1.03 -> 2.63 |
| 151643 (odd) | `softmax` | 0.64 -> 1.53 | 0.53 -> 1.30 | 1.13 -> 2.95
| 1.10 -> 2.83 |
| 151643 (odd) | `log_probs` | 0.84 -> 1.73 | 0.49 -> 1.26 | 0.79 ->
2.92 | 0.48 -> 1.99 |
| 128256 | `log_softmax` | 1.02 -> 1.38 | 0.87 -> 1.16 | 2.81 -> 3.23 |
2.68 -> 3.08 |
| 128256 | `softmax` | 1.03 -> 1.38 | 0.87 -> 1.12 | 2.78 -> 3.21 | 2.65
-> 3.06 |
| 128256 | `log_probs` | 1.60 -> 1.60 | 1.20 -> 1.20 | 2.55 -> 2.55 |
1.70 -> 1.70 |
| 32000 | `log_softmax` | 1.45 -> 1.46 | 1.35 -> 1.30 | 3.94 -> 3.94 |
4.40 -> 4.39 |
| 32000 | `softmax` | 1.45 -> 1.45 | 1.29 -> 1.30 | 3.80 -> 3.81 | 4.17
-> 4.16 |
| 32000 | `log_probs` | 1.87 -> 1.87 | 1.59 -> 1.59 | 2.49 -> 2.46 |
2.35 -> 2.17 |
| 49155 (odd) | `log_softmax` | 0.47 -> 1.30 | 0.27 -> 1.16 | 1.10 ->
2.81 | 1.00 -> 2.78 |
| 49155 (odd) | `softmax` | 0.47 -> 1.36 | 0.33 -> 1.17 | 1.20 -> 2.88 |
1.10 -> 2.81 |
| 49155 (odd) | `log_probs` | 0.54 -> 1.65 | 0.41 -> 1.30 | 0.85 -> 2.67
| 0.53 -> 2.09 |
| 65536 | `log_softmax` | 1.13 -> 1.41 | 1.00 -> 1.29 | 3.11 -> 3.69 |
3.14 -> 3.91 |
| 65536 | `softmax` | 1.17 -> 1.44 | 1.01 -> 1.27 | 3.14 -> 3.49 | 3.11
-> 3.82 |
| 65536 | `log_probs` | 1.74 -> 1.74 | 1.40 -> 1.40 | 2.51 -> 2.49 |
1.92 -> 1.92 |
| 100000 | `log_softmax` | 0.85 -> 1.29 | 0.73 -> 1.09 | 2.34 -> 2.67 |
2.21 -> 2.53 |
| 100000 | `softmax` | 0.86 -> 1.29 | 0.72 -> 1.10 | 2.30 -> 2.63 | 2.17
-> 2.49 |
| 100000 | `log_probs` | 1.32 -> 1.32 | 0.97 -> 0.97 | 2.09 -> 2.10 |
1.37 -> 1.36 |
| 262144 | `log_softmax` | 0.90 -> 1.30 | 0.79 -> 1.16 | 2.51 -> 2.91 |
2.65 -> 2.88 |
| 262144 | `softmax` | 0.91 -> 1.33 | 0.84 -> 1.27 | 2.50 -> 2.90 | 2.38
-> 2.74 |
| 262144 | `log_probs` | 0.91 -> 1.74 | 0.66 -> 1.51 | 2.28 -> 2.72 |
1.58 -> 1.89 |
| 262208 (2048 blocks) | `log_softmax` | 0.80 -> 1.36 | 0.68 -> 1.10 |
2.17 -> 3.11 | 1.90 -> 2.97 |
| 262208 (2048 blocks) | `softmax` | 0.81 -> 1.35 | 0.74 -> 1.17 | 2.16
-> 3.20 | 1.98 -> 3.04 |
| 262208 (2048 blocks) | `log_probs` | 0.67 -> 1.64 | 0.52 -> 1.35 |
1.36 -> 2.03 | 0.84 -> 1.44 |

Over 162 cells (these nine vocabularies x three entries x 256 / 1024 /
4096 rows x fp32 / bf16):

- fp32: geomean 1.13 -> 1.78; at 1024 rows 0.93 -> 1.46 (min 1.29), at
4096 rows 0.75 -> 1.24 (min 0.97). Cells behind vLLM's kernel: 38 of 81
-> 1 (100000 x 4096 `log_probs` at 0.97, a cell where main's pick is
kept).
- bf16: geomean 2.30 -> 3.26; cells behind: 6 of 81 -> 0.
- Against main: fp32 geomean 1.58 (no cell slower, max 4.29); bf16
geomean 1.43 (max 4.12; one cell slower beyond noise: 262144 `log_probs`
at 256 rows, 49 -> 52 us, the same pick 1.20x faster at 1024 rows and
1.40x at 4096).

Rubin (SM107, 204 SMs), kernel time of the dispatched configurations
before / after over the same 162 cells: geomean 1.35 (fp32, min 0.99)
and 1.47 (bf16; one cell under 0.99: 262144 `log_probs` at 256 rows, 32
-> 34 us). Padded fp32 151936 at 4096 rows: `log_softmax` 1144 -> 796
us, `softmax` 1117 -> 887, `log_probs` 547 -> 426; odd 151643: 2029 ->
1002 us (fp32 `log_softmax`), 1320 -> 222 (bf16 `log_probs`).

Compile time of the dispatched kernels (device-free, sm_100a, 27
kernels: nine (vocabulary, dtype) cells x three entries, fresh
workspace): 38.2 s on main, 35.3 s on this branch; the slowest kernel
4.4 s -> 3.0 s.

## 🔍 Related Issues

<!-- Link any related issues here -->

vllm-project/vllm#70929 (the B200 timing that found the gap). Follows
#9695 (the host-overhead PR of these kernels).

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

* **Performance**
* Improved sampling performance for long rows and selected hardware
configurations.
  * Optimized processing across varied row alignments and sizes.
* Improved handling of workloads where only some processing units have
useful work.
* **Bug Fixes**
* Strengthened correctness across sampling configurations, including
large and irregular vocabulary sizes.
* Improved reliability for mixed-width inputs, small workloads, and
varied data views.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [c3b288b](https://github.com/flashinfer-ai/flashinfer/commit/c3b288bbb6eae9bab749de53553d4a1a9a306701)

- **作者**: BrianXDong
- **时间**: 2026-12-02T22:01:07Z
- **提交信息**: Add MVP guardword checks for NVIDIA contributors (#9342)

## 📌 Description

NVIDIA contributors sometimes work with names and details that must not
be published, and the existing guard for this was an opt-in hook that
few people installed. This PR makes the check automatic for NVIDIA
contributors and leaves everyone else unaffected.


- **`scripts/guardword_hooks.py`** recognizes NVIDIA contributors and
sets up two checks that use NVIDIA's guardword scanner. The scanner is
cloned separately, and its location is not stored in this repository.
- **Push check:** a git pre-push hook that scans what a push to GitHub
publishes (new commits and their messages, branch and tag names, tag
messages). It runs on every branch, and keeps running any pre-push hook
it replaced. Pushes to other remotes are not scanned.
- **Commit check:** a new `guardwords` hook in `.pre-commit-config.yaml`
that scans staged changes next to the formatters.
- **Recognition:** the `flashinfer.internal` git setting, an
`@nvidia.com` commit email, an existing scanner checkout or
`FLASHINFER_SCAN_REPO_URL`, or (at most once a day) `gh` membership in
the NVIDIA GitHub org. Opt out with `git config --global
flashinfer.internal false`.
- **Triggers:** `pip install -e .` (`build_backend.py`), `pytest`
(`tests/conftest.py`) and the commit check install the push check. They
do nothing for other contributors, in CI, or outside a git checkout.
- **Docs:** a "Guardword Hooks (NVIDIA Contributors)" section in
`CONTRIBUTING.md`; instructions for coding agents in `CLAUDE.md` and the
self-review skill.
- **Environment:** the devcontainers keep the scanner checkout in a
volume (`docker/Dockerfile.ci` creates the mount point), and
`flashinfer/collect_env.py` redacts `FLASHINFER_SCAN_*` variables.
- **CI:** the pre-commit workflow runs the new unit tests.

## 🔍 Related Issues

None.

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

- **Other contributors see nothing.** Nothing is installed or printed.
The only effect is a local `gh api` membership check, at most once a day
per clone, for people logged in to `gh`.
- **The scanner and its rules are not in this repository.**
`scripts/tests/test_guardword_hooks.py` uses a stand-in, and runs in the
pre-commit workflow rather than through `@flashinfer-bot`.
- **The push check is a standalone pre-push hook, not a pre-commit
framework stage,** because framework pre-push hooks see only one branch
of a push. `CONTRIBUTING.md` explains this, and how the checks coexist
with existing hooks and `pre-commit install`.
- **Worth a close look:** how existing hooks are chained, and the
recognition signals (false positives would install hooks for someone who
is not an NVIDIA contributor).


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **New Features**
- Added automatic scanner setup and commit/push checks for eligible
NVIDIA contributors, with status and opt-out controls.
- Added scanner setup guidance for development environments and
contributor workflows.
  - Added scanner checks to contributor workflows and CI validation.
- **Bug Fixes**
  - Environment reports now redact scanner-related settings.
- **Tests**
- Added automated coverage for scanner setup, contributor detection,
hook behavior, and checks.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [7c37584](https://github.com/flashinfer-ai/flashinfer/commit/7c37584c6bcb833f2457d22e1859a88c362626ad)

- **作者**: Adrian
- **时间**: 2026-12-02T21:52:16Z
- **提交信息**: test: fix scope transport fixture import (#10301)

<!-- .github/pull_request_template.md -->

## 📌 Description

Pytest uses `--import-mode=importlib`, so `test_ai_scope_transport.py`
cannot import its sibling fixture module by the top-level name
`test_ai_test_scope`. Collection fails with `ModuleNotFoundError` before
any tests run.

The bare fixture import was introduced by #10020 (`e38b0b9ab`, merged
December 2, 2026 at 01:49 UTC). The repository already used pytest's
`--import-mode=importlib`; adding the sibling module as a top-level
import caused this collection regression.

Use the fixture module's package-qualified import. This is a one-line
change; existing tests cover it.

## 🔍 Related Issues

Unblocks collection in #10245: [failed H100
job](https://github.com/flashinfer-ai/flashinfer/actions/runs/46957502551/job/143736501330).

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

- [x] Tests have been added or updated as needed. Existing tests
exercise the import; no new tests are necessary.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: This is a test import fix; targeted validation is sufficient.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/infra/test_sharding/test_ai_scope_transport.py`

Local validation:

- Before the change, the affected file fails collection with
`ModuleNotFoundError: No module named 'test_ai_test_scope'`.
- After the change, `/usr/bin/python3 -m pytest --confcutdir=tests/infra
-q tests/infra/test_sharding/test_ai_scope_transport.py` passes: **10
tests and 15 subtests**. `--confcutdir` avoids the GPU conftest for
these offline tests; the repository's `--import-mode=importlib` remains
active.
- Changed-file pre-commit checks passed.
- Running this file together with `test_ai_test_scope.py` gives **43
passed, 35 subtests passed, 1 failed**. The unrelated failure expects
lowercase `flashinfer-bot` but receives `FlashInfer-bot` in
`test_target_explanations_are_sanitized_but_commands_remain_copyable`.
It also reproduces when run alone, and both its test and implementation
are unchanged from upstream main.

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: none; offline CPU tests.
- CUDA Toolkit: none for the offline command above.
- Environment variables: none.
- Optional packages that must be installed for the tests to run rather
than skip:
  none beyond pytest for the offline command above.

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

AI assistance was used to investigate and prepare this change.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
  * Updated an internal test import to use the package-qualified path.
  * No user-facing changes.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [77a7a05](https://github.com/flashinfer-ai/flashinfer/commit/77a7a05f7290e89ccc21d7603dd700c6bdb80947)

- **作者**: Euynaheh
- **时间**: 2026-12-02T20:15:13Z
- **提交信息**: [SM120] Add NVFP4 CuteDSL MegaMoE backend (#4874)

## Summary

This PR adds an SM120 native NVFP4 × NVFP4 MegaMoE backend with BF16
output.

> Depends on #4632.

The integration follows the MegaMoE backend structure introduced in
#4632 and adds:

- Native packed E2M1 weights and activations.
- E4M3 per-block-16 scaling.
- BF16 output with top-k reduction.
- NVFP4 weight preprocessing and BF16 input quantization.
- Symmetric workspace management.
- Green Context CUDA Graph execution.
- Input-dependent compile/graph buckets.
- Single-rank and multi-rank EP execution.
- Outer CUDA Graph replay support.
- Dynamic and imbalanced routing support.
- FlashInfer backend registration and public configuration API.

The default heuristic is target for DSV4-flash and GLM5.3-flash. If used
for other model architecture, recommend to do an additional heuristic
tuning for better performance.

## Correctness

The following configurations have been validated on SM120:

- Host API and configuration tests.
- Single-rank JIT compilation and execution.
- Single-rank eager execution and outer CUDA Graph replay.
- Four-rank EP execution.
- Imbalanced routing with `17/16/7/1` tokens per rank.
- Repeated second-epoch execution using the same symmetric workspace.
- Deterministic output across eager and graph replay.
- No timeout, illegal memory access, or unfinished token-back operation.

## Performance on RTX PRO 5000

Latency includes top-k reduction and is reported using the maximum rank
time.
The shape of intermediate is gate+up. 

### DSV4.1-flash

Configuration:

- `num_topk = 6`
- `hidden = 5120`
- `intermediate = 4608`
- `num_total_experts = 384`
- RTX Pro 5000 × 4, RTX Pro 5000 × 8, 2 x RTX Pro 5000 × 8


tokens/rank | EP4（p50 µs） | EP8（p50 µs） | EP16（p50 µs）
-- | -- | -- | --
16 | 1231 | 978.3 | 664.7
32 | 1517.1 | 1187.8 | 733.7
64 | 1712.1 | 1248.8 | 771.7
128 | 1737.4 | 1273.9 | 901.3
256 | – | – | 1183.7
512 | 1988.1 | 1926.1 | –
1024 | 2538.5 | 3231.7 | –
2048 | 4140.5 | 5708.9 | –
4096 | 7657.7 | 11025.7 | –
8192 | 15188.2 | 17504.8 | –
12288 | 22488.5 | 25368.2 | –
16384 | 30053.7 | 33110.3 | –
20480 | 37507.9 | 41282.6 | –
24576 | 44905.6 | 49361.8 | –


## Test Plan

- [x] Host-side configuration and layout tests
- [x] Single-rank JIT and execution
- [x] Single-rank CUDA Graph replay
- [x] Four-rank EP execution
- [x] Imbalanced token distribution
- [x] Repeated second-epoch execution
- [x] Eight-rank execution
- [x] Cross-NUMA IBGDA/hybrid transport validation
- [x] Cross-node execution

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
## Summary by CodeRabbit

- **New Features**
- Added SM120 (Blackwell) MoE support for MXFP8, MXFP4×MXFP8, and
NVFP4×NVFP4 workloads.
- Added input staging, quantization, weight preprocessing, top-k
reduction, workspace management, and CUDA Graph replay support.
- Added single-rank and multi-rank execution with topology-aware
distributed setup.
- Added optional caller-provided output buffers and staged-input
execution.
- **Documentation**
  - Added runbooks and usage documentation for the new SM120 backends.
- **Tests**
- Added extensive host, CUDA Graph, single-rank, and distributed
integration coverage.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Md Anik <mhoqueanik@s4124-0010.ipp1a1.colossus.nvidia.com>
Co-authored-by: Claude Fable 5 <noreply@anthropic.com>
Co-authored-by: Md Saidul Hoque Anik <mhoqueanik@nvidia.com>
Co-authored-by: hanyueh <hanyueh@R6KD-CX8aaS-GPU-09.cm.cluster>
Co-authored-by: Hanyue Hu <hanyueh@nvidia.com>

### [7a08dc5](https://github.com/flashinfer-ai/flashinfer/commit/7a08dc527b0e2e21bc17e30a3a0c71d1efd8520d)

- **作者**: Devanshi Jain
- **时间**: 2026-12-02T20:00:49Z
- **提交信息**: fix(batch_invariant): unroll the inner_steps() loop at trace time under CuTe DSL 4.9 (#10279)

<!-- .github/pull_request_template.md -->

## 📌 Description

### Motivation

`nvidia-cutlass-dsl` 4.9.0 reached PyPI on 2026-12-02, and a fresh
install of main or 0.7.6 (`>=4.8.0`) picks it up.
Under 4.9.0 the batch-invariant GEMM and MoE kernels fail to compile on
their first call: `PHASE_DYNAMIC_TO_STATIC_BOOL` at `canon.py:576`
(#10278).
CI pins `==4.8.0`, so it does not see the failure.

- Cause: the mainloops run `for j in lowering.inner_steps()`, which
returned `range(self.inner)`.
- 4.8.0 chose the loop kind from the source text (only a literal
`range(...)` call becomes a GPU-side loop); 4.9.0 chooses it from the
value (any `range` object), so `j` turns into a runtime value and `if j
> 0` (`BlockedFold.accumulate`) fails.

### Modifications

- `BlockedFold.inner_steps()` returns `tuple(range(self.inner))`: the
same steps, unrolled while tracing under both versions.
- A device-free test checks that the mainloop lowerings' steps are not a
`range`.

### Results (1x B200, main 7e4fb7f35)

| test files | DSL 4.8.0, main | DSL 4.9.0, main | DSL 4.9.0, main + the
`canon.py` change |
|---|---|---|---|
| 6 batch-invariant GEMM | 324 passed, 8 skipped | 218 failed, 106
passed, 8 skipped | 324 passed, 8 skipped |
| 5 batch-invariant MoE | 662 passed | 414 failed, 248 passed | 662
passed |
| seeded `mm_bf16_batch_invariant`, 64x256 @ 256x128, output | sha256
`0a95e1178d3db3e4…` | compile error | `0a95e1178d3db3e4…` |

Every failure on 4.9.0 main is the same error at `canon.py:576`. The new
test fails on main and passes with this PR under 4.8.0 and 4.9.0.

<details><summary>Mechanism, alternatives, commands</summary>

- 4.8.0 `base_dsl/ast_preprocessor.py` `_get_range_kind`: a `for` whose
iterable is not a `range` / `range_dynamic` / `range_constexpr` call
stays a Python loop. 4.9.0 `_transform_runtime_dispatched_for` decides
at trace time: `ast_helpers.is_dynamic_range(value)` (`isinstance(value,
range)`) picks the staged loop, and a tuple picks the Python loop.
- Why a tuple and not `cutlass.range_constexpr(lowering.inner)` at the
three call sites (`gemm/batch_invariant/blocks/mainloop.py`,
`blocks/blockscaled.py`, `fused_moe/batch_invariant/blocks/swap.py`),
the form the attention kernels use
(`attention/batch_invariant/blocks/mma.py:58`): both unroll under 4.8.0
and 4.9.0. The tuple changes one line and keeps `inner_steps()` the
single definition of the issue order that `BlockedFold.trace` replays.
- Why not pin `<4.9`: #7134 chose `>=4.8.0` to allow later releases,
#6417 (merged) fixed a 4.9 break in code, and #9647 / #10096 port
prims-ts kernels to 4.9 while keeping 4.8; neither of the last two
touches the batch-invariant code.
- Setup: two venvs over the system torch 2.12.0+cu132; `pip install -r
requirements.txt` resolved 4.9.0, the second venv added
`nvidia-cutlass-dsl==4.8.0`. One pytest process per file, `pytest -q -p
no:cacheprovider <file>`.
- At this PR's head: `tests/gemm/test_batch_invariant_mm_bf16.py` 69
passed under 4.8.0 and under 4.9.0 (main's 68 plus the new test).
- Not run: SM103 / SM107, attention, GDN, KDA, sampling batch-invariant
suites.

</details>

## 🔍 Related Issues

Fixes #10278. Related: #9647, #10096 (CuTe DSL 4.9 compatibility for
prims-ts kernels).

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/gemm/test_batch_invariant_mm_bf16.py
tests/gemm/test_batch_invariant_mm_mxfp8.py
tests/moe/test_unified_moe_batch_invariant_fp8.py`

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

- CI runs 4.8.0, where main already passes, so CI shows that nothing
regresses on 4.8.0 but cannot show the 4.9.0 fix; the 4.9.0 numbers
above come from the B200 run.
- AI-assisted.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved consistency in matrix multiplication block-step handling
across bf16, e4m3, mxfp8, nvfp4, and mxfp4w8a formats, supporting more
reliable processing across these data types.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [58d5856](https://github.com/flashinfer-ai/flashinfer/commit/58d5856446e9aa38f8550fe592ad13af3a8bc14c)

- **作者**: FlashInfer Bot
- **时间**: 2026-12-02T19:47:39Z
- **提交信息**: Update Docker CI tags to 20261202-ae302c64 (#10012)

This PR updates the Docker CI image tags to the latest version:
`20261202-ae302c64`

The image list is generated from `ci/cuda-versions.json`.

Auto-generated by [release-ci-docker
workflow](https://github.com/flashinfer-ai/flashinfer/actions/runs/46796443266)

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
* Updated the build configuration for CUDA 12.9, 13.0, and 13.4 to use
newer image versions. This refresh applies to automated build and
validation workflows; it does not change app features or user-facing
behavior. No other user-visible changes are included in this update.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: righthandabacus <12358258+righthandabacus@users.noreply.github.com>

### [c89cf13](https://github.com/flashinfer-ai/flashinfer/commit/c89cf13dd067b2022abef5144942b355ee98c0de)

- **作者**: Artem Perevedentsev
- **时间**: 2026-12-02T18:37:44Z
- **提交信息**: fix(aot): prebuild the tinygemm, cutlass, cublaslt kernels into flashinfer-jit-cache (#9258)

During inference time I noticed that tinygemm, cutlass, cublaslt kernels
was compiled using nvcc even though I had already installed
flashinfer-jit-cache package. This PR adds these kernels to be compiled
and included in flashinfer-jit-cache.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
  * Added prebuilt BF16 GEMM support for SM100, SM103, and SM107 GPUs.
* Expanded TinyGEMM2 prebuilt support across SM90 through SM121,
including SM100-family variants for supported architectures and CUDA
versions.
  * Selected modules remain available when MoE generation is disabled.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bd4e066](https://github.com/flashinfer-ai/flashinfer/commit/bd4e0669e2177b7c4a90c5d6e642f9dc91a9cb1c)

- **作者**: Netanel Haber
- **时间**: 2026-12-02T18:34:37Z
- **提交信息**: feat(sdsa): FP8 keys and queries in the SDSA indexer (#10234)

<!-- .github/pull_request_template.md -->

## 📌 Description

The SDSA indexer's scorer, threshold select and key sample
(`indexer_scores`, `indexer_threshold_select`, `gather_key_sample`) take
FP8 (`float8_e4m3fn`) keys and queries on SM10x, as well as BF16 and
NVFP4.

- FP8 keys and queries have no scales. A score is the dot product of the
stored values, accumulated in FP32. A caller that quantized them with
per-tensor or per-row scales multiplies the scores by those scales;
SDSA's selection does not need to, because it only ranks the keys of
each query row.
- The scorer uses the FP8 tensor-core MMA (K = 32): four per 128-value
key, against two for NVFP4 and eight for BF16.
- `SELECT_TILES_PER_CTA` is lowered from 128 to 96 so two FP8 `select`
CTAs per SM fit two key stages instead of one, reducing FP8
`indexer_threshold_select` time by 4.8–6.4% at 64K–512K context on GB200
(NVFP4 within ±0.4%, BF16 within −0.3% to +0.9%).
- Off SM10x, the Triton scorer still takes only BF16 and rejects
non-None query or key scales.
- The design doc lists the FP8 formats and their tests. The SDSA trace
templates, and the trace files regenerated from them, say "BF16, FP8 or
NVFP4".
- `test_indexer_threshold_select_matches_reference_and_replay` trims its
Cartesian product (54 → 8 covering cases across BF16, FP8, and NVFP4) to
keep `tests/sdsa/test_indexer.py` fast (~73 s vs ~166 s) while keeping
every shape, repair mode, and `top_k` covered.

## 🔍 Related Issues

vllm-project/vllm#71065 uses this for the FP8 indexer of vLLM's Nemotron
Shortcut model.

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

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/sdsa/test_indexer.py
tests/trace/test_fi_trace_template_consistency.py
tests/trace/test_template_registry.py tests/trace/test_template_init.py`

Tested on GB200 (SM100), on this PR's tree:

```
pytest tests/sdsa/test_indexer.py
73 passed, 83 warnings in 72.99s (0:01:12)
```

The new FP8 cases cover decode scores for 1, 3 and 8 rows; threshold
select for `top_k` 64, 512 and 2048, with and without repair, with zero
and NaN query rows; and key sampling. Their values are exact in E4M3 and
in FP32, so the scores match an FP64 reference bit for bit. Redundant
Cartesian cases in
`test_indexer_threshold_select_matches_reference_and_replay` were
trimmed to a covering set across BF16, FP8, and NVFP4.

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

## Reviewer Notes

- `PagedScorer` now takes the key format ("bf16", "fp8" or "nvfp4") in
place of an NVFP4 flag.
- The error for mismatched queries and keys now names FP8. A test
matched the old text.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Signed-off-by: Netanel Haber <nhaber@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7e861ff](https://github.com/flashinfer-ai/flashinfer/commit/7e861fffada0d6feb2c59331daaddd957176fdfc)

- **作者**: Alex Yang
- **时间**: 2026-12-02T18:15:09Z
- **提交信息**: Add testing coverage requirement section to PR template (#10269)

<!-- .github/pull_request_template.md -->

## 📌 Description

Adds a **Test Coverage Requirements (self-report)** subsection to the PR
template, under
`🧪 Tests`. Authors state what a CI lane needs for the PR's tests to
exercise the changed
code path instead of skipping it: GPU architecture, CUDA Toolkit,
environment variables,
and optional packages.

Why: tests skip when the lane lacks a requirement (wrong SM, older
toolkit, missing optional
package, unset opt-in variable), so a green run does not by itself show
the change was
covered. Today that information is only discoverable by reading the
tests. Declaring it in
the PR lets reviewers and CI tooling pick a lane that covers the change.

Test targets stay where they already are (the "Suggested CI test
targets" line, or the
`experimental-tests` block for experimental PRs); the new subsection
does not repeat them.

Also mentions the subsection in `CONTRIBUTING.md` (PR guidelines) and
`docs/code_review_guidance_human.md` (Triggering CI).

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

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): none — docs/template-only change

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: any
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
  none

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

- Nothing in this repository parses the PR body by heading. The only
body parser is
`scripts/infra/pr_checks/experimental_test_scope.py`, which matches the
`experimental-tests` fence; it gives the same result on the template
before and after
  this change.
- The GPU architecture line was added in response to bot review; the
other three lines are
  the original questions, reworded as fill-in prompts.

AI-assisted.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Documentation**
* Added guidance for specifying the GPU architecture, CUDA Toolkit
version, environment variables, and optional packages needed to run
tests.
* Clarified that reviewers should verify test runs meet those
requirements before counting them as coverage.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [815a29e](https://github.com/flashinfer-ai/flashinfer/commit/815a29ec503548343ce7c3223e5fa129a9efe2fd)

- **作者**: Adrian
- **时间**: 2026-12-02T17:24:29Z
- **提交信息**: test: fix Cake FMHA selector expectations (#10287)

<!-- .github/pull_request_template.md -->

## 📌 Description

Two Cake FMHA tests fail in the H100 job validating the new CI image
tags in #10012. Both failures reproduce on upstream main at `7d7a81466`.

- Add `TensorAbi.dim()` using its existing `ndim` property so capability
replay supports the tensor interface inspected by the NVFP4 geometry
guard.
- Expect `reads_device_scales=True` for the FP8 pointer-scale context
program, matching the selector's existing behavior.

Production code and the pinned capability counts/digest remain
unchanged. Existing tests cover both fixes; no new tests are added.

## 🔍 Related Issues

Found while validating #10012: [failed H100
job](https://github.com/flashinfer-ai/flashinfer/actions/runs/46802606964/job/143192869083).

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

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: Targeted Cake FMHA tests cover this test-only fix.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_cake_fmha.py`

Local validation:

```bash
FLASHINFER_WORKSPACE_BASE=/tmp/flashinfer-cake-fmha-test-contracts PYENV_VERSION=pt \
  python -m pytest -q tests/attention/test_cake_fmha.py \
  -k 'not test_cake_fmha_aot_registers_each_exact_blackwell_target'
```

Result: **150 passed, 63 skipped, 1 deselected**. Both original failures
pass, including the full pinned capability replay. The initial full-file
run failed only in the AOT-registration test because no GPU architecture
was detected locally; GPU tests were skipped. Changed-file pre-commit
checks passed.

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

Independent standards and correctness reviews found no issues. Run the
targeted test file in GPU CI to validate the AOT-registration case and
GPU cases unavailable locally. After this fix merges, start fresh CI for
#10012 to validate its new image tags with the corrected tests.

AI assistance was used to investigate, implement, and review this
change.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Updated attention coverage to verify that FP8 context routing reads
device scales when enabled.
  * Improved test support for checking tensor dimensions.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [62b65bb](https://github.com/flashinfer-ai/flashinfer/commit/62b65bbe05427e0bd9775b23b53bc17d62560cb0)

- **作者**: Devanshi Jain
- **时间**: 2026-12-02T17:22:36Z
- **提交信息**: test(batch_invariant): NaN pages before the window on the gather decode body and at pages of 1 to 4 keys (#10264)

<!-- .github/pull_request_template.md -->

## 📌 Description

#10228 zeroes the v rows a unit's first tile holds before its sliding
window, so a nan page there no longer makes the output nan (#10195), in
every attention body including the gather decode body that #9796 added.
the 11 nan-page tests on main all use 16-key pages, so none runs the
gather body (pages of at most 4 keys): with its bound removed, the 10
that run on a b200 still pass.
tests only, no source change:
- `test_small_pages_sliding_window_ignores_nan_pages_before_the_window`:
nan pages before the window at pages of 1, 2 and 4 keys; paged prefill
and decode, row body and swaps path.
- `test_gather_sliding_window_ignores_nan_pages_before_the_window`: the
same on the gather body and the box path, each forced.

one b200: the 11 new cases pass in 4.65 s (93.30 s with a cold jit
cache), and all 11 fail when the gather body drops the bound.

## 🔍 Related Issues

#10228, #10195, #9796, #10257, #9750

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
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/attention/test_batch_invariant_attention.py
tests/attention/test_batch_invariant_attention_gather.py`

<details><summary>details, mutants and raw output</summary>

- setup: 1x b200, torch 2.12.0+cu132, cuda 13.2, nvidia-cutlass-dsl
4.8.1; head affec0926 on main 283e69ad4. the mutants ran on main
dcdd23529 with the same test text (#10072, the one later main commit,
touches neither file nor `batch_invariant/`).
- gather mutant: the gather branch of `mma_loop` (`swaps/mma.py:183`)
passes `Int32(0)` to `pv_tile` instead of `key_lo`. of the 90 tests in
the two files whose ids contain `window`, only the 11 new ones fail (77
pass, 2 skip).
- no-bound mutant (`first_key` returns 0 in every mode, the zeroing
before #10228): all 21 nan-before-window tests that run fail, the 10
existing ones included.
- not added: a key-range case for #10257. applying the window bound in
every mode but non-causal (`st.mask_mode != "non_causal"` in
`first_key`, so under key ranges and key sets too) already fails 14 of
the 60 tests that #9750 added in
`test_batch_invariant_attention_ranges.py`.

```text
-k "small_pages_sliding_window_ignores_nan or gather_sliding_window_ignores_nan"  (the 11 new cases)
  head                 11 passed, 955 deselected, 25 warnings in 4.65s   (cold jit cache: 93.30s)
-k nan_pages_before_the_window  (the 11 existing, 1 skipped on b200, + the 11 new)
  head                 21 passed, 1 skipped   (skip: paired d128 needs a 328 KB part)
  gather mutant        11 failed, 10 passed, 1 skipped
  no-bound mutant      21 failed, 1 skipped
-k window  (both files)
  gather mutant        11 failed, 77 passed, 2 skipped
whole files at head
  test_batch_invariant_attention.py          603 passed, 7 skipped, 4257 warnings in 1613.30s (0:26:53)
  test_batch_invariant_attention_gather.py   355 passed, 1 skipped, 1792 warnings in 843.42s (0:14:03)
  (skips: 3 paired d128 cases need a 328 KB part, 4 need a hardware row maximum; gather: the opt-in stress case)
```

</details>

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

AI-assisted.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded validation for sliding-window attention to confirm results
remain consistent when cached pages outside the active window contain
invalid values. Coverage includes prefill and decode, multiple window
sizes and page sizes, and gather-based scenarios.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [7d7a814](https://github.com/flashinfer-ai/flashinfer/commit/7d7a8146674b7f3cd507b3d8cf0f3a8bdd3d25b5)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T10:26:35Z
- **提交信息**: feat: SM90 banded fast-path (T<=16 and 256<=T<=4096) for fp8-block-scale cutlass_fused_moe, behind a "specialized" backend (#9579)

# feat: specialized SM90 small/banded-batch fp8-block-scale MoE backend
for MoELayer (default `backend=auto` candidate)

## Summary

Adds a specialized, agent-generated SM90 decode-step fused-MoE kernel
for
the DeepSeek-style fp8 [128,128]-block-scale contract — bf16
activations,
fp8 (e4m3) gated fc1/fc2 with [128,128] f32 block-scale grids in the
existing dsfp8 stacking (rows [0:I] = up, [I:2I] = gate), per-token
expert
selections and combine weights consumed as-is, bf16 output — integrated
**directly under the unified MoE API** as its own backend:

- `SpecializedFp8BlockSmallTConfig` (`flashinfer/fused_moe/api.py`) is a
member of the **default backend candidate list**: a matching `MoELayer`
reaches the kernel through `backend=auto` with no opt-in. `supported()`
  gates the arch (SM90); the runner gates the contract and the per-call
  token bands.
- `SpecializedFp8BlockSmallTRunner` (`flashinfer/fused_moe/runners.py`)
  calls the kernel's own module (`flashinfer/fused_moe/smallt_sm90.py`)
  directly. The kernel is **not a CUTLASS kernel**, so there is no
`cutlass_fused_moe` hop and no hook inside the flat CUTLASS entry: that
  vendor entry keeps its upstream surface (`backend` in
  `("cutlass", "cake")`, default `"cutlass"`) untouched.
- The runner serves **exactly the kernel's measured domain**. Its
  eligibility check admits only the won token bands — **T <= 16 and
  256 <= T <= 4096** — with each band's geometry; `MoELayer`'s
  per-token-bucket shootout times the kernel as a first-class named
candidate on in-band buckets and never routes an out-of-band call to it.
  The 17..255 gap (where the measured T=64 class shows the stock kernel
  holding, 0.86x) is declined by design and served by whichever other
  configured backend wins it. A backend carries only its own behavior: a
call declined after acceptance raises instead of being silently served
by
  a different kernel.
- Weight sharing: the runner accepts the stock `"cutlass_fp8_block"`
  prepared-weight view as an alias — one prepared pack serves both the
  stock and the specialized candidates, no second weight copy.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (shared by
  FlashInfer's specialized kernels) rejects the candidate at layer
construction and, read per call, makes the runner decline every call, so
  `auto` selects among the remaining backends. A layer constructed while
  the switch was set must be rebuilt to use the kernel again.
  `FLASHINFER_DISABLE_MOE_FP8_GROUPED_SMALLT_SM90` is a deprecated alias
  kept for one release.
- Build failures surface: a failed build of any backend fails layer
  construction, as on main. The specialized candidate is rejected with a
  reason only by its support check (wrong arch or contract, kill switch,
  or JIT disabled with no prebuilt module), where nothing is compiled.
- Every candidate in the shootout, this one included, is timed under a
  CUDA graph, as on main.

Why direct integration rather than a backend inside `cutlass_fused_moe`:
the kernel is its own CUDA module with its own dispatch surface, and
`MoELayer` is the API whose `backend=auto` contract already expresses
"route to the best backend for this call". Registering the kernel as a
`MoELayer` backend makes it auto-selectable and autotunable exactly like
every other backend, named honestly (`specialized_fp8_block_smallt`)
next
to the nature-named incumbents (`cutlass_fp8_block`, `trtllm_fp8_block`,
...) — `auto` stays a pure router and carries no behavior of its own,
and
no vendor-named entry point acquires a kernel that is not that vendor's.

The branch is based on current `main`; the performance baseline is the
**FlashInfer 0.7.4 release wheel** (its stock dsfp8 route accepts and
runs
this exact contract — asserted in the validation job).

## Current follow-up performance

H100 PCIe, CUDA 13.2, cold-L2 CUPTI device timing; previous published
head 71e937417f98 versus this repair. Eight synthetic cases use E=16,
top_k=9, I=256, identical inputs and an FP32-dequant reference. These
are sequential old/new component measurements, not an interleaved
experiment or serving-engine comparison.

| T | H | Previous (us) | Repaired (us) |
|---|---|---|---|
| 1 | 512 | 7.904 | 8.032 |
| 4 | 512 | 19.201 | 19.360 |
| 16 | 512 | 31.680 | 33.328 |
| 256 | 512 | 46.945 | 46.129 |
| 2048 | 512 | 115.121 | 123.377 |
| 1 | 7168 | 32.241 | 33.216 |
| 4 | 7168 | 67.713 | 72.289 |
| 256 | 7168 | 275.155 | 275.811 |

The largest observed cost is +7.2%. All eight cases pass the declared
accuracy bounds; repaired maximum per-token L2 error is 0.02941 and
maximum token-sum relative error is 0.01967.

The earlier H200/release-wheel and engine-incumbent speedup tables
predate the completed numerical repairs. They are not current-head
qualification, and their weighted speedup headlines are withdrawn from
this description. No current serving-model speedup is claimed. The
original selection experiment found the specialized kernel losing to the
engine Triton alternative at T>=64 and to the FlashInfer stock path at
T=64; the 17..255 dispatch gap remains unchanged.

## Value provenance (what is captured vs synthetic)

**Captured and replayed as-is in every measurement:** the real per-token
expert selections and combine weights of a production GLM-class serve
(the routing asset drives every row), the per-class dispatch weights,
and
the full contract geometry. **Synthetic:** weight values and block-scale
grids (seeded random fp8 / f32), and activation values (seeded random
bf16). Both arms always receive identical tensors; value-sensitive
accuracy is covered by the battery below, including randomized
non-degenerate [128,128] block-scale GRIDS (pow2 factors) per the
measurement protocol.

## Historical accuracy record (original validation job)

W8A8 fused-MoE kernels quantise activations internally, so the class
gate
is token-sum relative error (<= 0.15) and max per-token L2 relative
error
(<= 0.10) vs an fp32-dequant reference — bounds the stock path itself
measures ~0.04-0.06 against.

- Integrated kernel: token_sum_rel 0.002-0.025, max_token_l2_rel <=
0.030
  on every allowlisted row (decode rows an order tighter than the stock
  path), every arm gated per row before timing.
- Fresh activation seeds (3 unseen seeds on every one of the 7 rows,
  captured routing replayed): all pass. **Deterministic**: bitwise-equal
  rerun on every row.
- Perturbation forms x4 / x0.25 / heavy-tail and RANDOMIZED block-scale
grids (pow2 factors) at T=4, 1024, 4096: all pass with the same margins.
- Dispatch semantics asserted in-job: the kernel launches only through
its
own backend (counters), both kill switches make the runner decline on
all
  7 rows, out-of-band token counts are declined (T=64 verified), and the
  flat CUTLASS entry never reaches the kernel (negative control).
- CUDA graph: specialized dispatch captured (counter-asserted), replay
  bitwise-equal to eager.
- The 0.7.4 stock arm ran the op (not a signature check): version and
  per-row gate results recorded in the job log; its route accepts this
contract natively (`use_deepseek_fp8_block_scale` present and honored).

## Design

- `csrc/moe_fp8_grouped_smallt_sm90.cu` (+ `_base.h`): the measured
  kernel's device code verbatim — per-(token, expert) fc1 CTAs with the
activation row staged in shared memory and fp8 weight tiles dequantised
  in registers, fp16 intermediates, per-token fc2 reduction with combine
weights folded in (PDL-serialized split pair at T=1). Host boundary in
FI
  conventions: caller-owned workspace (`plan_workspace_bytes`), no
allocation / sync in `run` — CUDA-graph capturable. The kernel consumes
the dsfp8 fc1 stacking natively; integration note for anyone porting
this
class of kernel between engines: sglang/vLLM's triton fused-MoE uses the
  OPPOSITE (gate|up) stacking, and feeding one convention to the other
  produces a characteristic max-token-L2 ~1.0 failure, not noise.
- `flashinfer/fused_moe/smallt_sm90.py`: the kernel's own dispatch
surface
  — eligibility guard (bands + geometry + contiguity + device), census
  counters, kill switches, capture-safe module/workspace lifecycle. The
  runner is its only caller.
- `flashinfer/fused_moe/api.py` / `runners.py` / `layer.py`:
  `SpecializedFp8BlockSmallTConfig` (default candidate list) and
  `SpecializedFp8BlockSmallTRunner` (direct module dispatch, band-gated
  eligibility, single sentinel tactic for the cross-backend shootout).
- `tests/moe/test_moe_fp8_grouped_smallt_sm90.py`: GPU-free allowlist,
registration, default-visibility and flat-entry negative-control tests;
SM90-gated reference/determinism/kill-switch/out-of-band/CUDA-graph and
  unified-layer dispatch + cross-backend autotune tests.

## Scope / eligibility (declined outside it)

SM90, dsfp8 quant pair (fp8e4m3 fc1/fc2 with the [128,128] f32
block-scale
grids, 128-aligned H and I), canonical SwiGLU, pre-routed inputs, bf16
2-D
activations with **1 <= T <= 16 or 256 <= T <= 4096** (T=1 additionally
requires 512-aligned hidden, intermediate 256, top_k 9; the grouped band
requires 256-aligned hidden, intermediate 256, top_k 9, at most 288
experts; the large-T band uses the measured solution's grouped path,
sized
at the band cap for graph-stable pointers). No biases / input_sf /
swiglu
parameter overrides / expert or tensor parallelism / min-latency mode.
Everything else is declined at eligibility time and served by the other
configured backends (the stock dsfp8 backend by default).

AI assistance was used in developing this change (the kernel is
agent-generated; the integration, tests and validation were built and
run
with AI assistance and human review).

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a specialized FP8 fused MoE backend for supported NVIDIA SM90
workloads, with automatic selection when inputs meet its requirements.
* Added support for configuring and using the backend through the fused
MoE API. Unsupported inputs can continue through other available
backends when automatic selection is used.
* **Bug Fixes**
* Backend selection now continues to other candidates when a backend
cannot be built.
* **Documentation**
* Updated guidance for disabling specialized kernels, including
information about the deprecated alias.
* **Tests**
* Added coverage for backend selection, numerical accuracy, determinism,
graph replay, and workspace handling.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Addresses the graph-scratch lifetime P1 and disabled-constructor P2 from
the latest review. Scratch now uses temporary PyTorch storage on the
native launch stream; CUDA graph pools protect replay addresses and
release them with graph lifetime. Removed process-lifetime
eager/graph/retired scratch tables. The old sharing environment switch
is documented as a deprecated no-op; explicit graph-pool sharing follows
PyTorch's serialization contract. Disabled construction rejects the
candidate in its support check without compiling; a layer built
afterwards with the switch clear compiles the module at construction. A
cold capture through the flat dispatch still declines without compiling.

Validation on candidate 27f91da08c2298f4b1ee4251711439a4e9338b3e: 69 GPU
tests and 2 CPU tests passed, zero skips/failures; changed-file
pre-commit hooks passed. Coverage includes independent concurrent
graphs, fork/join branches, eager stream/resize ordering, sequential
scratch reuse, transient graph cleanup and disabled construction.

A separate completed H100 NVL / PyTorch 2.14.1+cu130 / CUDA 13.0
lifecycle experiment (CUPTI 13.0.1) compared base 55907debeffd with this
candidate. At (T,H,E)=(4,512,16),(256,512,16),(256,7168,256), I=256 and
top-k=9, all 36 candidate public-graph, candidate-timing and
reset_winner cleanup cycles returned allocated bytes to their pre-cycle
baseline. The old timed-transient path retained 73,728 / 94,524,416 /
585,264,128 bytes per cycle, including after empty_cache(). For the
large case, eight ordered calls in one graph used essentially the same
peak scratch as before (~589 MB), rather than eight workspaces. These
are allocated-memory measurements, not a claim that live-graph or
allocator-reserved memory is zero. A 128 MiB application buffer stayed
live throughout.

Warm public CUDA-graph medians (base -> candidate) were 15.264 ->
15.2645 us, 41.7125 -> 41.697 us and 840.6465 -> 841.158 us. For the
large case, host enqueue was 89.850 -> 84.085 us, but completed
eager-call median was 922.204 -> 955.693 us (+3.6%). Base and candidate
ran sequentially, so this does not separate a revision effect from
run-order/device-state variation; no eager-latency parity or
serving-speedup claim is made. Replay matched finite same-revision eager
output at all three geometries; the two H=512 geometries also passed an
FP32 reference gate.

Native kernel code and operand layouts are unchanged by this follow-up.
Source archives, helpers and raw result hashes were independently
rechecked. Review used NVIDIA-hosted GPT-6.2 Astra; its no-blocker
assessment is a self-review and does not substitute for the PR
reviewer's disposition.

Validated commit: 27f91da08c2298f4b1ee4251711439a4e9338b3e. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [e219c8a](https://github.com/flashinfer-ai/flashinfer/commit/e219c8a47697cf6bc8a112336e9bf5e54eafd06f)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T09:45:33Z
- **提交信息**: moe: SM90 W4A16 latent-MoE routed-expert block (mxfp4-g32 weights, bf16 activations) (#9581)

Adds an SM90 W4A16 latent-MoE routed-expert backend for
checkpoint-native MXFP4 group-32 weights, BF16 activations and SiTU. It
is a default candidate in MoELayer for its supported dense contract. The
flat w4a16_mxfp4_latent_routed_moe entry also supports EP rank-partial
routing; this backend's MoELayer form rejects expert parallelism.

## Contract and implementation

- 56 local experts, top_k=16, latent width 3584, intermediate width
3072.
- Gate/up stacked FC1 weights: uint8 packed e2m1 [56,6144,1792], uint8
UE8M0 group-32 scales [56,6144,112].
- FC2 weights: uint8 packed e2m1 [56,3584,1536], uint8 UE8M0 group-32
scales [56,3584,96].
- Routing is supplied by the caller. The flat EP form consumes global
expert IDs and produces this rank's partial weighted combine.
- SiTU uses 4*tanh(g/4)*sigmoid(g) * 25*tanh(u/25), with one BF16
rounding of the activated intermediate.
- T<=64 uses cooperative decode; T>64 uses the routing/tensor-core
prefill path.
- Expert contributions accumulate in FP32 before final BF16 rounding.
The earlier BF16-atomic combine and its associated precision loss have
been removed.

The flat API takes backend='auto', 'specialized', or 'reference'.
Inconsistent inputs raise ValueError. Explicit specialized selection
runs or raises NotImplementedError when unsupported; it never silently
falls back. Auto consults the packaged allowlist and can use the
composable PyTorch reference. Explicit reference always selects that
implementation.

## Unified backend and disable behavior

W4A16MxFp4LatentConfig / W4A16MxFp4LatentRunner integrate the
fixed-tactic kernel with MoELayer's configured candidates and
autotuning. It supports pre-routed
PackedPrecomputed/UnpackedPrecomputed, canonical SiTU and do_finalize;
matching the geometry does not itself establish a performance win.

FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1, or the deprecated
FLASHINFER_W4A16_MXFP4_LATENT_MOE=0 alias, excludes this runner before
MoELayer winner lookup. Another eligible runner may serve; without one,
the layer raises its normal no-eligible-backend error. The eager flat
auto entry instead uses its reference implementation; explicit flat
specialized selection raises. The layer does not benchmark the
host-synchronizing reference as this runner's specialized tactic.

Packed weight views are bound to each call. Autotuner profiling lists
receive the original call's view through launch_kwargs_for, including
when another call has packed different weights in between.

## CUDA graphs and workspace

Scratch memory is a per-call uint8 buffer taken from PyTorch's CUDA
allocator on the caller's stream (736 + 112832*T bytes), so it appears
in torch.cuda memory statistics and the native launcher holds no state
between calls. Capture through torch.cuda.graph needs no eager call on
the capture stream and no fixed token count: the buffer comes from the
graph's private memory pool and lives as long as the graph. The JIT
module itself is still never built under capture; one eager call on any
stream builds it.

Graphs captured with their own memory pools hold distinct scratch and
may replay concurrently. Calls inside one graph, and graphs explicitly
given a shared pool, follow PyTorch's usual rule and must not replay
concurrently.

## Historical performance evidence

All numbers in this section predate the FP32 expert-combine repair. They
are retained as study provenance, not as timings or speedup claims for
the current head. Current-head marlin/cuTile comparisons have not been
rerun.

The original serve-container comparison against sglang fused_marlin_moe
measured a weighted geomean of 4.08x-4.52x across nine synthetic-value
workloads with captured EP16 geometry, token-count distribution and
dispatch weights. CUDA-event medians used 50 warmups and 200 iterations.
Values and routing were synthesized; real serving expert-load skew was
not reproduced. The single timed input pool can favor warm-cache
behavior. Historical H100 NVL dense-MoELayer comparisons against
native-packed SiTU cuTile measured 2.80x/4.62x/4.27x/4.29x at
T=8/512/3072/8192, also before the FP32 repair.

| row | T | marlin path (ms, range) | historical candidate (ms) |
speedup (range) |
|---|---|---|---|---|
| decode t8 | 8 | 0.1657 – 0.1865 | 0.0366 | **4.53x – 5.04x** |
| decode t16 | 16 | 0.2104 – 0.2364 | 0.0781 | **2.70x – 3.02x** |
| decode t24 | 24 | 0.2662 – 0.2702 | 0.1105 | **2.41x – 2.45x** |
| prefill t512 | 512 | 1.0210 – 1.0274 | 0.9733 | **1.05x – 1.06x** |
| prefill t1536 | 1536 | 1.3110 – 1.3150 | 1.1121 | **1.18x – 1.19x** |
| prefill t3072 | 3072 | 1.8815 – 1.8890 | 1.4837 | **1.27x – 1.28x** |
| prefill t4608 | 4608 | 2.9607 – 2.9690 | 2.3093 | **1.29x** |
| prefill t7168 | 7168 | 4.0742 – 4.1002 | 3.0866 | **1.32x – 1.33x** |
| prefill t8192 | 8192 | 4.8047 – 4.8268 | 3.6208 | **1.33x** |


The historical incumbent varies across runs and nodes, especially at
decode shapes. These records do not qualify the current backend's
default admission or end-to-end serving performance.

## Validation and assistance

Current validation is recorded below with its commit. The numerical
regression checks the exact 6.25 expert combine through both decode and
prefill, including the T=64/65 boundary. The suite also checks graph
replay, refusal behavior, unified-layer selection, and weight binding.

AI assistance was used for kernel development, integration, review and
validation, including Claude Code, Codex and NVIDIA-hosted GPT-6.2
Astra.

## CI

Suggested targeted suite: tests/moe/test_w4a16_mxfp4_latent_moe_sm90.py.

<!-- codex-consolidated-validation -->
## Follow-up validation

At that commit the native workspace capacity was pinned before capture
and capture required a warmed native slot; that native cache has since
been removed (see "Workspace ownership follow-up" below). Removed the
redundant Python capacity cache. Profiling now receives the packed
call's own weight view instead of mutable last-call state. Clarified
flat-op versus MoELayer disable behavior and corrected FC2 scale
dimensions. Historical marlin/cuTile tables are explicitly marked as
preceding the FP32 combine repair.

On H100 PCIe/CUDA 13.2, all 39 tests passed with zero skips, including
exact expert-combine regressions, rejected workspace growth followed by
valid graph replay, the 64-slot/overflow boundary in an isolated
process, interleaved profiling weight views, and cached/uncached
MoELayer disable behavior with and without an eligible alternate.
Changed-file pre-commit checks pass. Device arithmetic is unchanged from
the preceding FP32-combine repair; no new performance claim is made.

The workspace policy validated at that commit (process-lifetime pinning,
caller ordering of calls sharing a slot) no longer applies: the native
slot cache was removed and the workspace is now allocated through
PyTorch. See "Workspace ownership follow-up" below.

Validated commit: 8fef3d2f2cb74872c9493212550e5d3b403c4ba4. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

<!-- green-context-stream-capacity-9581 -->
### Reduced-SM stream follow-up

Fixed the partitioned-stream P1 from [review
6003700168](https://github.com/flashinfer-ai/flashinfer/pull/9581#pullrequestreview-6003700168)
in 6fb356791a2e1892e52ae373897f0c648a087f8b.

Decode now sizes its cooperative grid from the launch stream's
green-context SM resource before enqueueing work. Only per-SM kernel
occupancy is cached by device; a full-device stream cannot seed an
oversized grid for a reduced-SM stream. The old-header compatibility
path uses a stream-aware occupancy query. Synchronous runtime errors are
cleared after saving their status so they do not leak into the next
call's launch check.

Validation on one NVIDIA H200, PyTorch 2.14.1 / CUDA 13.0:
- The original published host code reproduced the exact too-many-blocks
failure on an eight-SM green stream with the unchanged _combine_case(8)
fixture.
- The repaired module passed all 40 tests, zero skips or failures. The
new regression alternates full/reduced/full streams at T=8, 64, 65 for
both auto and specialized dispatch, and checks graph replay after
changing routing weights against exact expected outputs.
- A separately compiled diagnostic forcing the old-header compatibility
branch passed the same green-stream regression. This checks that
branch's runtime behavior; it is not a build under old headers.
- Native modules were built with CUDA 13.3; the formatted final source
also compiled successfully with the actual CUDA 12.9 toolkit in the
official cu129 container. Changed-file pre-commit hooks passed. The
device-kernel header is unchanged.

The full native suite used the freshly built module, including
subprocess tests; it did not rely on a pre-existing AOT cache.
Test/source/library hashes and all JUnit outcomes were verified. This is
correctness evidence, not a new performance claim. AI-assisted
implementation and review: Codex with NVIDIA-hosted GPT-6.2 Astra. Both
external and internal targeted CI will be requested once for this head.

<!-- torch-owned-workspace-9581 -->
### Workspace ownership follow-up

Addresses the review threads on the default-candidate shootout and the
native workspace cache in 48f5c4a6d9b9a587938d7736b7ca57770ab23ed6 and
1f588a061e1ce4734378aaad2e0cafbe2113f0b5.

The launcher no longer keeps a process-global table of cudaMalloc
buffers keyed by (device, stream). The wrapper allocates a per-call
torch.uint8 buffer and passes it in; the launcher validates its device,
size and alignment and launches. The slot table, pinning rules, 64-slot
cap and enqueue mutex are removed. The device-kernel header is
unchanged.

Validation on one NVIDIA H100 NVL, PyTorch 2.10 / CUDA 13.3 toolkit:
- With the default candidate list and both MXFP4 x BF16 weight views
prepared, CutlassW4A16Runner and this runner are both eligible. The
previous head raised in the launcher on the first forward (capture on a
stream with no prior eager call); the new regression test runs the
shootout under CUDA-graph timing and checks the winner and this runner
against the exact analytic output.
- New tests: capture on a fresh stream with no eager call, then a larger
eager call and another replay; two graphs captured on distinct Stream
objects backed by one pooled handle hold non-overlapping buffers and
replay concurrently with exact outputs (the previous head produced wrong
outputs in 200 of 200 concurrent rounds); workspace bytes appear in
torch.cuda peak and reserved statistics and are released with the call
or the graph; the Python size formula matches the native layout.
- 45 of 46 tests passed with zero skips. The remaining test,
test_green_stream_decode_capacity_and_replay, needs the
GreenContext.Stream() factory that this PyTorch build does not have; it
fails identically before this change and was last run on PyTorch 2.14.1.
- Old and new launchers are bitwise identical on the analytic cases at
T=3..130. On random-weight cases they differ in 1-7 of T*3584 elements,
the same level as two runs of the old launcher (the FP32 atomic combine
order).
- Interleaved timing, old vs new launcher, 300 rounds after 50 warm-ups,
EP16 routing: CUDA-graph replay is unchanged (new/old within 0.2%,
inside the old-vs-old spread). Eager calls pay 2-10 us of host time for
the allocation: +4.2-4.6% at T=8, +2.6-2.9% at T=16/24, at most 0.7% at
T>=512. This is not a new performance claim for the kernel.

AI-assisted implementation and validation: Claude Code.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [4e75b66](https://github.com/flashinfer-ai/flashinfer/commit/4e75b66ee95a7dcf0d4e7ca87a183f0ca5f46e8b)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T07:50:45Z
- **提交信息**: Add a specialized NVFP4 W4A16 fused-MoE backend for SM120 (allowlisted token counts) (#9572)

# Add a specialized NVFP4 W4A16 fused-MoE backend for SM120 — a default
MoELayer candidate

## What

An agent-generated, shape-specialized set of SM120 kernels for the
BF16-activation x NVFP4-weight routed MoE at the contract `E=128,
top_k=6,
hidden=2688, intermediate=1856, non-gated ReLU^2` (the
Nemotron-3.5-Lightning serving geometry), integrated **directly under
the
unified MoE API** as its own backend:

- `csrc/specialized_moe_nvfp4_w4a16_sm120/` — five CUDA TUs (tvm-ffi
binding; internally per-token-count specialized: persistent cooperative
  decode for T=1, PDL-chained decode tiles for T=4/16, split fc1/fc2 for
  other small T, a fixed M-tile kernel for T=1024 and a T-generic
  wide-prefill path);
- `flashinfer/jit/specialized_moe_nvfp4_w4a16_sm120.py` — exact-arch
  (sm_120a) JIT spec;
- `flashinfer/fused_moe/specialized_moe_nvfp4_w4a16_sm120.py` + its
  allowlist JSON — the kernels' own dispatch surface: guard, `warmup()`,
  dispatch stats;
- `SpecializedW4A16Config` / `SpecializedW4A16Runner`
  (`flashinfer/fused_moe/api.py`, `runners.py`) — the unified `MoELayer`
  backend, a member of the **default candidate list**.

These kernels are **not b12x kernels**, so they do not live under
`b12x_fused_moe` or `B12xMoEWrapper`: those vendor entry points keep
their
upstream surface untouched (no `backend` kwarg) and never consult the
specialized module. The kernels' only public home is `MoELayer`, where
`backend=auto` — a pure router over the named candidates — times the
specialized backend in the cross-backend shootout next to the stock
`b12x_w4a16` candidate and routes to it where it wins.

## Dispatch semantics

- **Default-visible**: `SpecializedW4A16Config` is in the default
backend
candidate list. `supported()` gates the arch (SM120 exactly); the runner
  gates the kernels' fixed contract (E=128, top_k=6, hidden=2688,
intermediate=1856, ReLU^2, `do_finalize`, no expert parallelism, CUDA >=
  13.2 toolkit — `cvt.rn.bf16x2.e2m1x2` needs its ptxas) at layer
  construction, with a precise reason on rejection; per-call eligibility
  admits only the allowlisted token counts
  (`specialized_moe_nvfp4_w4a16_sm120_allowlist.json`). A matching layer
  reaches the kernels through `backend=auto` with no opt-in.
- **A backend carries only its own behavior**: out-of-allowlist calls
are
  declined at eligibility time. The default candidate list also carries
  the stock `B12xW4A16Config`, which serves an off-allowlist token count
  (for example T=8, 128, 512, 2048) only when the weight pack also holds
  the separately prepared `b12x_w4a16` view (swizzled scales; needs the
  CuTe DSL package). A pack that holds only the `specialized_w4a16` view
  has no eligible backend for such a call, and the call raises
`NotImplementedError`. A call-time refusal after acceptance raises —
including the
  CUDA-graph case, which raises with warmup guidance instead of silently
  capturing something else. The runner never serves a call with a
  different kernel, and no other backend's calls (explicit `b12x_w4a16`
  included) are ever served by these kernels.
- **First-class autotune candidacy**: the runner dispatches the kernels'
  own module directly, including under autotune tuning mode, so
  `MoELayer`'s shootout times exactly what dispatch will later serve.
  Every candidate in the shootout, this one included, is timed under a
CUDA graph, as on main; no candidate changes how the others are
measured.
- **Build failures surface**: a failed build of any backend fails layer
  construction, as on main. The specialized candidate is rejected with a
reason only by its support check (wrong arch, contract or toolkit, kill
  switch, or JIT disabled with no prebuilt module).
- Guard order: GPU-free checks (kill switch, geometry, dtypes,
allowlist)
  -> layout checks -> device checks; refusals are recorded in
  `fallback_reasons` and dispatch counts in `dispatch_stats`.
- Weight preparation: specialized uses its own unpadded row-major
group-16
  scale view. Stock B12x uses padded, swizzled scales. The views are not
  interchangeable; a MoEWeightPack may carry both prepared views, and
  eligibility rejects candidates whose compatible views are absent.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` rejects the
candidate at layer construction and makes the runner decline every call
(`auto` selects among the remaining backends). Documented in the module
  and config docstrings.

Engine-adoption note, stated plainly: an engine that calls the flat
`b12x_fused_moe` facade directly does **not** reach these kernels — that
entry is and remains the stock b12x path. The kernels are reachable
through
`MoELayer` (automatically, via `backend=auto`) or by configuring
`SpecializedW4A16Config` explicitly. The performance claims below are
kernel-level measurements and do not depend on any facade routing.

## Scope (explicit allowlist)

`T in {1, 4, 16, 64, 1024}` exact and `T >= 4096` (the wide-prefill
kernel
is shape-generic; 4096, 8192 and 16384 are sampled bins), only at the
contract above, only on compute capability 12.0 with the validated
SM-count
device profile, and only for row-major ModelOpt-layout weights.

## Current-head public API performance

Public-API performance follow-up at
`87606a922b29e8b3705a22e6296c923546d5322b`: the specialized candidate
beats the stock B12x candidate at all eight sampled token counts in both
measurements below.

Each arm uses public weight preparation and a public `MoELayer`
configured with that candidate. Two interleaved laps reverse arm order;
entries average the two lap means. Graph timing uses CUDA events around
replay; completed eager timing measures a warmed batch of public calls
and its final synchronization, amortized per call. Compilation and
preparation are excluded. RTX PRO 6000 Blackwell Server Edition, CUDA
13.2, PyTorch 2.10.0a0+b4e4ee81d3.nv25.12. Weight seed 20260101; routing
seed 310+T.

| T | stock graph (us) | specialized graph (us) | stock completed eager
(us) | specialized completed eager (us) |
|---:|---:|---:|---:|---:|
| 1 | 20.53 | 16.45 | 526.83 | 58.89 |
| 4 | 66.18 | 41.36 | 536.73 | 60.50 |
| 16 | 293.66 | 269.34 | 1136.85 | 270.48 |
| 64 | 503.01 | 416.18 | 1318.22 | 416.70 |
| 1024 | 892.47 | 731.22 | 1365.37 | 732.21 |
| 4096 | 2967.70 | 1737.34 | 2870.22 | 1754.94 |
| 8192 | 5628.49 | 3059.56 | 5186.01 | 3102.22 |
| 16384 | 10812.20 | 5804.18 | 9670.28 | 5901.61 |

Eager and graph outputs passed the independent FP32-dequant reference
checks: all rows at T<=64 and three sampled rows at larger T. These
measurements cover the eight listed T values, not every integer admitted
by the large-T range, and compare against B12x on this tree; they do not
revalidate the earlier serving-engine comparison.

At the current head the three PR test files pass 89 tests with no skips
on SM120 silicon (RTX PRO 6000, nvcc 13.3); without a GPU the same files
pass 54 tests. This includes independent concurrent graph replay at
T=1/16/64/1024/4096. Runtime measurements and GPU tests used 410fb984;
the published head adds only Apache license comments to the five native
files. Bitwise repeatability remains unsupported. Current-head CI is
requested below.

## Benchmark provenance and accuracy

These current-head measurements use seeded synthetic activations,
routing,
packed weights, and scales at the stated geometry. They replace the
older
kernel-level comparison in this description. The previous serving-engine
comparison has not been rerun on this head.

The 57-test GPU suite includes independent-reference comparisons, tiny
contributions and half-range boundary cases through public preparation
and dispatch. Bitwise repeatability is not established.

## Weight layout

Consumed in place, no repack: `w1 uint8 [E, I, H/2]` (two E2M1 codes per
byte, low nibble first), `w1_scale float8_e4m3fn [E, I, H/16]` row-major
group-16 (UNswizzled), `w1_alpha float32 [E]`, same pattern for `w2`.
This
is additive coverage: the stock w4a16 route requires the expert-leading
swizzled scale storage (row-major ModelOpt scales raise ValueError,
0.7.4
and main alike), so engines holding canonical ModelOpt tensors get this
backend with zero load-time transform on the allowlisted shapes, and
keep
`prepare_w4a16_modelopt_nvfp4_weights` for the stock path elsewhere.

## CUDA graphs

Warmup is required before capture for each selected kernel family on the
input device. Native scratch is passed per call, and captured
scratch/output storage belongs to the active PyTorch graph pool.
Independent graphs with private pools can replay concurrently; callers
explicitly sharing a graph pool must order its uses. The concurrency
regression captures two graphs from the same capture stream, replays
them on separate streams with changed inputs, and checks independent
references. All five cases pass on this head; all five fail the
output-address independence assertion on 471a9592. Eager scratch
allocations use geometric size classes for allocator reuse.

## Determinism caveat

The kernels combine expert partials with bf16 atomic adds, so outputs
vary
run-to-run by 1-2 bf16 ulps (the serving incumbent and the stock path
show
the same class on several shapes). Deployments requiring
bitwise-deterministic or batch-invariant execution should disable the
backend via the kill switch.

## Tests

CPU-runnable (mocked device/toolkit probes and kernel launches): the
guard's allowlist/kill-switch/layout refusals, default-list visibility
and
arch gating, unified-runner dispatch through the kernels' own module
(including under autotune tuning mode), out-of-allowlist eligibility
declination with the stock candidate serving, default-list behavior for
off-allowlist token counts with and without the stock view,
build-failure
propagation, graph timing of every shootout candidate, no-fallback
honesty
(a declined accepted call raises), capture-guard behavior, and the
facade
negative controls (`b12x_fused_moe` / `B12xMoEWrapper` carry no backend
kwarg and never reach the specialized kernels). SM120 silicon tests
(internal CI): unified-layer dispatch + numerics vs the FP32-dequant
reference, default-candidate construction, default-list serving and
refusal of off-allowlist token counts, kill-switch rejection, and the
CUDA-graph capture/replay checks.

## Provenance and AI assistance

The kernels were produced by an automated, agent-driven
kernel-generation
search seeded with measured serving-traffic shapes, then re-verified
independently on silicon (accuracy gates, determinism quantification and
the timing above). AI assistance was used in developing these kernels
and
this change. Happy to split or reshape the integration as maintainers
prefer.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a specialized NVFP4 W4A16 MoE backend for compatible SM120
hardware and configurations, integrated with the unified MoE interface.
* Added support checks for hardware, toolkit, model configuration, and
eligible token counts. CUDA graph execution requires warmup for the
relevant token counts and stream.
* Added backend controls and visibility into dispatch decisions and
reasons the specialized path is unavailable.
* **Tests**
* Added coverage for supported configurations, dispatch behavior,
reference output comparisons, and CUDA graph replay.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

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
reviewers may adjust): `tests/moe/test_specialized_nvfp4_w4a16_sm120.py
tests/moe/test_specialized_nvfp4_w4a16_sm120_dispatch.py
tests/cpu/test_cutile_availability.py`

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

Changed-file pre-commit checks passed. Whole-repository hooks and all CI
jobs are not claimed complete. Concurrency, repeatability, and CI remain
under review.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [58c61b4](https://github.com/flashinfer-ai/flashinfer/commit/58c61b46060333e96c546c789e336003990bf709)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T07:41:33Z
- **提交信息**: feat: 'specialized' backend (SM103 CUDA) for DeepSeek-V4.1 sparse MLA decode (bf16 dense KV) (#9585)

## TL;DR

DeepSeek-V4.1 masked/SWA sparse MLA decode on SM103 (GB300),
bf16-dense-KV ABI: an agent-generated CUDA kernel added as a new
`"specialized"` value of `trtllm_batch_decode_sparse_mla_dsv4`'s
existing
`backend` enum — equally reachable through the backend-neutral public
alias `batch_decode_sparse_mla_dsv4`, which stays a true alias of the
entry (object identity preserved; the upstream compatibility test passes
unchanged). On the 13 captured MTP/spec-decode verify classes it wins
every row — call-weighted geomean **2.30x** vs stock FlashInfer 0.7.4 at
matched API boundaries, re-measured at the revision carrying the
review-driven precision/visibility fixes (the device-time lens below
predates those fixes) — and fixes
the batch 3-12 latency ramp reported in #6562. Nothing outside its
strict
allowlist changes.

## What

1. Adds the kernel (`csrc/`, single sm_103a fatbin, tvm_ffi binding) and
   its adapter/allowlist (`flashinfer/sparse_mla_decode_dsv4_cuda.py`).
2. Extends the entry's existing enum (`auto`, `trtllm-gen`, `cute-dsl`,
   `sparse`, `cake`, spanning SM100/103/107 and SM120/121) with
   `"specialized"`. `backend="auto"` (the default) keeps the stock
   architecture-based resolution everywhere EXCEPT calls matching the
   strict allowlist — the captured verify classes: `max_q_len == 6`,
   `T == 6 * batch_size`, batch 1-13, storage-offset indices, the
   contract's baked scales, SM103 (shipped as package-data JSON) — which
route to the specialized kernel. The specialized backend is thereby in
   the DEFAULT candidate set (auto-selectable, autotune-visible, no
   opt-in).
3. Surface note: this op's backend-neutral public name
   (`batch_decode_sparse_mla_dsv4`) is a pre-existing true alias of the
   vendor entry, pinned by an upstream compatibility test — so the
   specialized value lives on the entry's enum (reachable through both
   names identically) as a codified special-case exception to the
   generic-front placement used by the sibling PRs.
4. Never swaps an explicitly selected backend: `backend="trtllm-gen"`
   (etc.) never receives this kernel; `backend="specialized"` raises a
   `ValueError` with the exact `fallback_reasons` when it cannot serve.
5. Kill switch `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (auto keeps the
   stock dispatch; explicit specialized raises). Introspection:
   `DISPATCH_STATS` / `LAST_FALLBACK_REASONS`.

## The gap (#6562)

The contract is the DeepSeek-V4.1 sparse MLA decode serve ABI: bf16
varlen queries `[T, 16, 512]`; bf16 SWA `[*, 256, 512]` and compressed
`[*, 64, 512]` pools gathered through ONE combined `[T, 640]` int32
storage-offset table (columns 0-127 SWA, 128-639 compressed; `-1` holes
and `sparse_topk_lens` masking honored); fp32 sinks; fused scale
`512**-0.5`. On this contract `auto` dispatches the trtllm-gen cubins,
whose latency ramps steeply across batch 3-12 at q_len 6.

## Performance (two lenses, stated separately on purpose)

**Release lens (headline): stock FlashInfer 0.7.4 from PyPI vs this
branch**, same job, same GB300 GPU, API-level wall time at matched call
boundaries (median over repetitions). This lens includes host/dispatch
overhead. Call-weighted geomean **2.30x**, winning all 13 captured
classes (per-row 2.19-2.60x):

| row (B, q_len=6, seq bucket) | FI 0.7.4 µs | specialized µs | vs 0.7.4
| call weight |
|---|---|---|---|---|
| 1, 32768 | 58.94 | 23.90 | 2.47x | 162 |
| 2, 65536 | 59.51 | 22.91 | 2.60x | 306 |
| 3, 65536 | 54.86 | 23.64 | 2.32x | 346 |
| 4, 131072 | 58.93 | 25.02 | 2.36x | 9 |
| 5, 131072 | 56.00 | 24.37 | 2.30x | 16 |
| 6, 131072 | 53.30 | 23.65 | 2.25x | 34 |
| 7, 65536 | 53.61 | 23.55 | 2.28x | 110 |
| 8, 65536 | 53.09 | 23.61 | 2.25x | 280 |
| 9, 65536 | 52.79 | 24.06 | 2.19x | 216 |
| 10, 65536 | 52.45 | 23.53 | 2.23x | 271 |
| 11, 65536 | 52.78 | 23.95 | 2.20x | 500 |
| 12, 65536 | 51.99 | 23.45 | 2.22x | 413 |
| 13, 65536 | 57.00 | 23.28 | 2.45x | 189 |

(Specialized column re-measured on SM103 silicon at the revision
carrying
the review-driven precision/visibility fixes, same harness, lens and GPU
model — the delta vs the originally posted numbers is the
residual-precision split merge, with an 8-bit packed-residual merge
(est. roughly half the delta) tracked as a follow-up. The FI 0.7.4
column
is the original same-lens arm; cross-run comparability is backed by the
branch's stock arm holding within 1% across all re-time runs.)

(0.7.4 arm installation note: `flashinfer==0.7.4` with no
`flashinfer-cubin` pin — cubin packaging is version-decoupled; 0.7.4
resolves its own hash-pinned cubin artifacts. Numerics in this run:
max_abs 0.00049 on BOTH arms vs the fp32 reference, pass fraction 1.0.)

**Device-time lens: this branch's own trtllm-gen path (what `auto`
dispatches here) vs the kernel**, CUPTI device time, 50 iters, rotating
input pools — measured before the review-driven precision/visibility
fixes (the re-measured wall-lens table above is the current one).
Call-weighted
geomean **3.25x**, per-row 1.72-4.07x, all 13
rows; the B>=3 ramp — the #6562 cell — carries the largest absolute wins
(e.g. B3: 24.86 -> 6.10 µs; B12: 33.80 -> 10.30 µs; full table in the
test evidence). The two lenses are not comparable row-for-row: the
specialized route's ~21 µs wall in the release lens corresponds to ~5-12
µs device time here.

Context arm: measured against FlashMLA timings recorded earlier at the
same contract on the same GPU model (its own cache format; a
recorded-timings lens, not a same-process rerun), the kernel is ahead on
every captured class, geomean 2.73x, narrowest margin 1.90x at batch 13.

## Correctness and robustness

- fp32-reference comparison at atol 0.004 (+5% rel): pass fraction 1.0
on
all 13 timed rows and both guard rows (q_len=1 short-sequence with `-1`
  holes and partial lens; reduced-sequence); max_abs <= 0.001 — the same
  1-2 bf16-ulp band as the stock path's own 0.0005 on identical inputs.
- Bitwise deterministic across repeated runs (x10 full-suite repeats
with
  interleaved other-pool calls).
- Robustness battery, BOTH arms at equal stress: fresh seeds, x4 / x0.25
  input-magnitude scaling, clamped heavy-tail draws, large-sink stress
  (+8/+16). All pass at scaled tolerances. Disclosed: at x4 scale the
  kernel's max_abs is 0.0625 vs the incumbent's 0.0313 (both within the
  gate; 2x the incumbent's error at that stress point).
- compute-sanitizer memcheck + racecheck on the cluster-merge dispatch
  families (batch 4, 9, 13), both arms: 0 errors.
- CUDA graphs: single fused launch, no workspace; the dispatch guard
  enforces one eager warm-up call before capture (one-time function
  attributes and occupancy probes); graphed replay == eager bitwise.
- Guard order GPU-free -> layout -> device; no device syncs on the
  dispatch path.

## Scope and safety

- SM103 only. Everything off-allowlist is untouched and verified
  untouched: explicit-backend calls, q_len=1 rows, batch 14, the SM120
  formats, RopeQuant and HCA argument surfaces, tensor scales, and
  logical (non-storage-offset) index encodings — none route.
- The kernel's internal token-count dispatch is runtime-guarded over a
  generic cluster kernel with an in-source single-rank fallback; the
  allowlist still pins the captured classes (the shapes it was measured
  on).
The route consumes the sparse table, `sparse_topk_lens`, `seq_lens` and
  `cum_seq_lens_q` exactly as the public entry defines them: the 128 SWA
  columns of every token's row are additionally bounded by the
  seq_lens-derived visibility window
`clamp(seq_lens[b] - (q_len_b - 1 - q_off), 0, 128)`, enforced in-kernel
at
index staging, matching the stock kernel (an earlier revision claimed
the
table alone already encodes this window; that was wrong and the claim is
  withdrawn). `max_q_len` keys the allowlist only; `workspace_buffer` is
  unused by this route. `bmm1_scale`/`bmm2_scale` must be the contract's
  float values (baked); anything else keeps the stock path.

## Provenance / AI assistance

The kernel was produced by an automated kernel-search campaign and
human-reviewed before packaging: source vet (in-softmax `-1`/length
masking, overflow-safe online-max softmax with fp32 cluster merges,
terminal cluster barriers after all remote reads, no benchmark-only
tricks, no device-state mutation beyond one-time function attributes on
its own kernels), per-row re-timing on SM103 silicon, the
robustness battery above, and an integration test suite covering
routing,
fallback, kill switch, explicit-backend semantics, `out=`, determinism,
and graph capture.

Benchmark values: the workload SHAPES, per-request KV lengths, page
geometry, storage-offset table structure, softmax scale, call form, and
per-class call weights were captured from a real serving trace; all
tensor VALUES (queries, KV pools, sinks) are synthetic random draws — no
captured user data. Sparse selections are synthetic draws reproducing
the
captured selection structure (per-request top-k shared across the 6
verify tokens, last-128 window, allocator scatter), not replayed
captures.

🤖 Generated with [Claude Code](https://claude.com/claude-code)





### Consolidated validation follow-up (2b8451ec563e)

Consolidated shared stock/specialized validation, operand-device capture
handling, cached loader failures, and native alignment/device checks.
The exact candidate passed 34 tests on GB300, zero skips, including
fallback and replay cases.

Changed-file pre-commit checks passed. Implemented and validated with
Codex assistance; GPT-6.2 Astra on NVIDIA Inference Hub supplied
additional source review. CI must still pass on this commit.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a specialized sparse MLA decode option for supported BF16
workloads on SM103 GPUs. Automatic backend selection can use this route
when the input is eligible.
* Added explicit selection of the specialized backend. Unsupported
inputs report an error; automatic selection falls back to the standard
backend when the specialized route is unavailable.
* Specialized decoding masks invalid sparse indices and entries beyond
sequence lengths, and supports CUDA graph replay after warmup.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Validated common CUDA device ownership and nonempty request metadata at
the native entry. Specialized success is now counted only after
submission returns. The public front forwards
multi_ctas_kv_counter_buffer presence, so auto preserves stock TRTLLM
validation and explicit specialized refuses unsupported use.

On our multi-GPU GB300 allocation with CUDA 13.0, all 41 affected tests
passed with zero skips, including direct FFI CPU/cross-device refusals,
changed-sequence graph replay, loaded-module failure propagation without
stock retry or warm marking, and counter-buffer handoff. Against the
previous public code, both loaded-module error counter tests and the
stock counter-buffer validation test fail. Changed-file pre-commit
checks pass. Device arithmetic is unchanged by this follow-up; no new
performance claim is made.

Validated commit: 130e98384eef62be9720afb66a3a6256f0fc6f07. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [7e4fb7f](https://github.com/flashinfer-ai/flashinfer/commit/7e4fb7f359347283670380fcd6b6d01a6d33f3cf)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T06:38:30Z
- **提交信息**: perf: SM103 CUDA fast path for fp8-QKV GQA context over token-interleaved paged KV (#9584)

## What

Adds a strictly-allowlisted CUDA fast path for the chunked-prefill
(context-phase) GQA attention contract that serving frameworks dispatch
for
MiniMax-M3-class models on GB300 (SM103): fp8 e4m3 Q and paged fp8 KV in
the
token-interleaved layout (K and V of one token adjacent; page = 128
tokens),
16 query heads sharing 1 KV head, head_dim 128, bf16 out, softmax scale
128^-0.5.

- `csrc/gqa_ctx_fp8_ikv_sm103.cu`: the kernel (tvm_ffi binding) with a
  runtime-guarded dispatch tree and a page-indirect general fallback.
- `flashinfer/jit/gqa_ctx_fp8_ikv.py` +
`flashinfer/gqa_ctx_fp8_ikv_cuda.py`:
  JitSpec (sm_103a) and the `supported()` allowlist + adapter.
- `flashinfer/prefill.py`: a generalized, vendor-neutral front
  `batch_context_with_kv_cache(..., backend=...)` with
  `BATCH_CONTEXT_BACKENDS = ("auto", "specialized", "trtllm", "cake")`.
  Every name is a real implementation: `"specialized"` calls this PR's
  kernel directly at the front; `"trtllm"` and `"cake"` are the
  corresponding paths of the existing trtllm-named entry; `"auto"` (the
  default) only SELECTS among the named backends — `"specialized"` when
  its strict allowlist serves the call, otherwise `"trtllm"` — and
carries no behavior of its own. An explicitly selected backend is never
silently swapped: explicit `"specialized"` outside its allowlist raises
  with `fallback_reasons`. Per-backend dispatch stats and the last
  fallback reasons are recorded. The specialized backend is in the
  front's DEFAULT candidate set: reachable through `backend="auto"` with
  no opt-in, and thereby visible to autotune.
- `trtllm_batch_context_with_kv_cache` itself is fully STOCK — unchanged
  signature, unchanged backend set (`"trtllm-gen"`, `"cake"`), so
  existing integrations are untouched. The specialized kernel is
  reachable ONLY through the generic front (vendor-named entries never
  expose specialized backends). Outside the allowlist the stock path is
  untouched.

## Why

This is the remainder of the gap reported in #7965 after #8736/#9018:
the
grouped tiny-KV kernel's dispatch gate requires packed KV strides, so
the
token-interleaved cache that vLLM actually serves never takes it, and
the
dispatched path scales linearly with batch at small KV. Measured on
GB300
(CUPTI device time, 50 iters; FlashInfer 0.7.4 incumbent
measured in the same run at the exact serve call form):

| shape (B, q/req, kv/req) | trtllm-gen (current) | this path | speedup
|
|---|---|---|---|
| B8, q2, kv2 | 7.34 µs | 2.14 µs | 3.43x |
| B16, q2, kv2 | 9.55 µs | 2.16 µs | 4.42x |
| B32, q2, kv2 | 13.55 µs | 2.18 µs | 6.23x |
| B64, q2, kv2 | 21.34 µs | 2.25 µs | 9.47x |
| B64, q3, kv3 | 21.47 µs | 2.18 µs | 9.87x |
| B64, q4, kv4 | 21.31 µs | 2.22 µs | 9.59x |
| B64, q6, kv6 | 21.37 µs | 2.40 µs | 8.91x |
| B64, q8, kv8 | 21.58 µs | 2.39 µs | 9.05x |
| B1, q128, kv128 | 7.49 µs | 2.59 µs | 2.90x |
| B7, q128, kv128 | 8.01 µs | 4.78 µs | 1.68x |

*(Form note, re-measured on SM103 silicon: the 1.68x B7 row is the
narrow block-table form; with a wide serving-form block table this shape
routes to a different kernel and measures 1.43x vs the same incumbent.
All other rows are form-insensitive within noise; serving-form parity is
covered by the new wide-block-table tests.)*
| B15, q128, kv128 | 10.93 µs | 6.43 µs | 1.70x |

(Numbers re-measured after review hardening added on-device verification
of the uniform-packing speculation — the tiny-row cost is the extra
metadata round trip; correctness over the last ~0.2 µs.)

Call-count-weighted geomean over this serving census: **4.55x**. The
path
also runs ahead of the fastest non-FlashInfer kernel we measured at this
contract (FlashAttention fp8-QKV, flat ~4.5 µs on the tiny-KV rows).
On captured MiniMax-M3 vLLM serve traffic these short-sequence context
classes carry 44.3% of the context-phase call weight, so the
batch-linear
scaling above is a steady-state cost of chunked-prefill serving, not a
corner case.

## Scope / allowlist (deliberately narrow)

`supported()` requires: fp8 e4m3 q/k/v with the interleaved
single-KV-head
layout (checked via strides and the K/V 128-byte offset relation), 16 Q
heads, head_dim 128, page 128, bf16 `out` provided, causal, no
LSE/sinks/
sliding-window/scale-factors, float scales (bmm1 == 128^-0.5, bmm2 ==
1.0),
and **max_kv_len <= 128 and max_q_len <= 128** (single-page requests).
The
multi-page regime is excluded on purpose: the stock path wins there in
our
measurements (kv512 row: 10.5 µs stock vs 11.3 µs here), so this PR
routes
only where this path wins — per row, not on average.

## Correctness / safety

- fp32-reference parity on all rows above plus a multi-page row, max
elementwise error 0.0078 (tighter than the incumbent's 0.031–0.043 on
the
  same reference), checked at atol 0.005.
- Bitwise-deterministic across repeated and interleaved runs on every
row.
- Speculative packing guards verify metadata on-device and fall back to
exact in-kernel paths on mismatch; all speculative loads and stores are
masked by the actual per-request row validity, including the
uniform-q128
  tail warps and the >65535-request uniform-q2 regime (native-review
findings; both covered by regression tests: padded-capacity q128 batches
  and a 65536-request uniform-q2 batch).
- CUDA graphs: host-int dispatch, no syncs, launches on the current
stream;
under capture the route engages only for shape buckets already compiled
eagerly (no JIT inside capture). Graph replay output is bitwise-equal to
  eager (verified).
- Kill-switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` restores the
stock
  path everywhere.
- The dispatch tree is runtime-guarded with a page-indirect general
  fallback family; capacity-capped fast paths engage only under their
  guard relations.

## Value provenance (what is captured vs synthetic)

- **Captured** from production-style serving and used as-is: the
workload
  shape census (the 11 (B, q/req, kv/req) classes and their call-count
  weights, which weight the reported geomean), the KV-cache layout
(token-interleaved K/V, verified from the serving engine's cache tensor
  strides), the head geometry (16 query heads : 1 KV head, head_dim 128,
page 128, from the model checkpoint plus the engine's TP sharding), the
  softmax scale (the captured call's bmm1_scale), and the stock entry
  point's exact call form.
- **Synthetic**: all tensor VALUES (seeded Gaussian scaled into the fp8
e4m3
range) — no captured activations or weights are included; the
per-request
length composition inside a shape class is reconstructed by a stated
rule
  (one request at the class maximum, the rest even-split fresh chunks),
since the census records aggregate call shapes; evaluation page tables
use
contiguous page ranges, while the kernel honors arbitrary `block_table`
  indirection (covered by a multi-page correctness case).
- Correctness is judged against an fp32 reference computed from the same
  inputs.

## Evaluated alternative

A Triton implementation of the same contract was generated and evaluated
head-to-head (same per-row harness, same stock arm). It wins the
smallest
tiny-kv rows by 5-17% while this kernel wins the mid/large rows (incl.
the
heaviest census row by 20%). On aggregates, this kernel's re-measured
census-weighted geomean is 4.55x vs the Triton candidate's 4.5x (Triton
measured in the original campaign run; not re-measured after this PR's
review hardening, which touched only this kernel). Shipping both was
rejected as not material — a best-of-both dispatch would add only a few
percent aggregate over this kernel, which also wins every mid/large row.
Its numbers are in the evidence bundle.

## Provenance

AI assistance was used in developing this change. The kernel was
generated by an automated agent-driven kernel-search campaign against
this exact
contract with the current trtllm-gen path as the measured baseline, then
source-audited (dispatch guards, masked speculation, no framework calls,
no
benchmark-only tricks) and re-benchmarked end-to-end through this PR's
public entry point on GB300.

🤖 Generated with [Claude Code](https://claude.com/claude-code)





### Consolidated validation follow-up (87c0655163bf)

Consolidated device/input validation, immutable cached-failure handling
and launch checks, with live KV-length/window/scale and graph replay
coverage. The exact candidate passed 57 tests on GB300, zero skips.
Cached failures produce fresh exceptions rather than retaining traceback
objects.

Changed-file pre-commit checks passed. Implemented and validated with
Codex assistance; GPT-6.2 Astra on NVIDIA Inference Hub supplied
additional source review. CI must still pass on this commit.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a batch-context attention interface with automatic backend
selection and options to choose supported backends.
* Added a specialized FP8 attention path for compatible hardware and
inputs, including token-interleaved paged KV caches. Automatic selection
falls back to the standard path when a request is unsupported.
* Explicitly selecting the specialized backend reports an error when the
request is unsupported.
* Added support for selecting the existing TRT-LLM and Cake backends
through the batch-context interface.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Completed direct native-entry checks for ranks, CUDA device ownership,
dtypes, contiguity, extents and page layout before indexing or dispatch.
Added immediate launch-status checks on every chunk and zero-work
bounds. Regression coverage includes the U2 65535/65536 batch boundary,
changed-packing U128 graph replay, and a private invalid-grid build that
must report an error while leaving poisoned output untouched.

Local GB300/CUDA 13.0 validation covered all 77 applicable test cases
across two runs: 76 initially passed; the remaining launch-error test
was corrected to accept the observed CUDA error-message variants while
retaining its full error prefix and untouched-output assertions, and
then passed. The previous public native entry fails the new
malformed-view control. Changed-file pre-commit checks pass. This
follow-up changes validation and error handling, not device arithmetic;
no fresh performance claim is made.

Validated commit: ed025a6ab100323a183c97144d26d50de7de25bc. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [d4b35aa](https://github.com/flashinfer-ai/flashinfer/commit/d4b35aa7db475943d7b0354f7795e634aacb38fe)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T06:38:17Z
- **提交信息**: feat(qsa): SM107 fused token top-k block indexer (`qsa_topk_indexer`) (#9589)

## What

Adds a dedicated SM107 (Rubin) CUDA fast path for the QSA (query sparse
attention) stage-1 indexer — the op that decides, per packed query
token,
which compressed key blocks its sparse attention will read. FlashInfer
has
`qsa_forward` / `qsa_indexed_forward` to *consume* a selection, but no
kernel
that *produces* one at this contract; serving stacks currently run a
multi-kernel Triton + CUDA sequence vendored on their side. This PR adds
that
missing producer as one public API:

```python
packed = flashinfer.qsa_topk_indexer(qi, ck_cache, cu_seqlens, cpage_base)
```

- `qi`: FP8 (e4m3) indexer queries `[T, 4, 128]` (packed tokens, 4 index
heads)
- `ck_cache`: FP8 (e4m3) paged compressed-key cache `[num_pages, 64, 1,
128]`
  (64 compressed blocks of 4 tokens per page)
- `cu_seqlens`: int32 `[batch + 1]` packed request boundaries
(device-read)
- `cpage_base`: int32 `[batch]` first page of each request's page range
- returns int32 `[T, 2052]`: the selected token ids sorted ascending,
`-1`
padding, valid count in the last column. These are request-local IDs in
  the SM107 packed serving layout; they are not directly consumable by
qsa_indexed_forward, which has a different index layout and device
contract.

## Semantics

For each query token at request-local position `pos`:

- every complete visible compressed block `b < (pos + 1) // 4` is scored
as
  `sum_h relu(qi[t, h] . ck[b])` over the 4 index heads;
- the top **512** blocks are selected with a **deterministic tie-break:
the
lower block index wins** (exact equality, including blocks whose
relu-sum
  is exactly 0); the query's own block is included via the causal tail;
- selections expand to 4 token ids per block, the partial causal tail
(up to
3 tokens) is appended, and the row is emitted ascending with `-1`
padding
  and the count in the last column.

Rows whose visible prefix fits entirely inside the selection budget
(`pos < 2051`) are provably the identity selection, so they are emitted
without reading `qi` or `ck_cache` at all — in chunked-prefill traffic
most
rows take this path, and the dispatch exploits it aggressively.

The kernel is bitwise deterministic run-to-run, performs no runtime
allocations, and is CUDA-graph safe (warm up once before capture to
build the
JIT module; replay re-reads all device inputs).

## Backend selection

The API takes a keyword-only `backend: str = "auto"` with
`QSA_TOPK_INDEXER_BACKENDS = ("auto", "specialized")`:

- `"specialized"` is this fused kernel — the only implementation of the
op in
  FlashInfer; `"auto"` routes to it whenever it can serve the call. An
  explicitly selected backend is never silently swapped for another one.
- When the specialized kernel cannot serve a call (the device is not
SM107,
  or the kill switch is set), there is **no composable fallback
implementation of this contract**, so both `"auto"` and `"specialized"`
  raise `NotImplementedError` naming the reason (documented in the
  docstring); the reason is also appended to
  `flashinfer.qsa.qsa_topk_indexer_fallback_reasons`.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` guarantees the
specialized kernel is never dispatched, including under
`backend="auto"`.
- Successful dispatches are counted per backend in
  `flashinfer.qsa.qsa_topk_indexer_dispatch_stats`.
- Guard order: GPU-free checks first (kill switch, dtype, geometry,
  contiguity as `ValueError`s), then the device-capability guard.

## Gating

- Architecture: the Python entry raises `NotImplementedError` unless the
  device is exactly SM107; the JIT spec compiles through the standard
  `current_compilation_context` flags (major version 10).
- Contract: dtypes, head count/width, page geometry, `k = 512` blocks of
4
  tokens and the `[T, 2052]` output are validated host-side; shape axes
(`T`, `batch`, `num_pages`) are free. No shape allowlist: the dispatch
has
exact-size specializations for common chunk sizes but every branch falls
through to general kernels (including a scope-safe recomputing fallback
for
arbitrarily long requests), all tested against the same exact reference.

## Files

- `flashinfer/experimental/qsa_topk_indexer/csrc/` — the kernel family
and dispatch (tvm_ffi binding
  in `qsa_topk_indexer.cu`).
- `flashinfer/experimental/qsa_topk_indexer/` — JIT spec (`jit.py`),
loader cache, custom-op registration and backend support check
(`backend.py`), package README.
- `flashinfer/qsa.py` — public experimental API `qsa_topk_indexer` next
to
  the existing QSA consumers; exported from `flashinfer/__init__.py`.
- `tests/experimental/test_qsa_topk_indexer.py` — exact-equality tests
against a
pure-PyTorch reference: mixed batches (batch 1–3), short/trivial rows,
rows
  crossing the 2051 trivial-prefix bound, a preallocated-output +
  bitwise-repeatability test, a constructed all-ties case (all keys
identical) asserting the pinned lower-block-index tie-break end to end,
an
  all-zero-score determinism case, and backend-semantics tests (explicit
`"specialized"` matches `"auto"`, invalid backend raises, the kill
switch
  blocks dispatch and records its reason, dispatch stats are counted).
  Skipped off SM107.

## Testing / validation

- Correctness: exact equality (`torch.equal`) against the reference on
all
tested shapes, including the tie and zero-score cases; outputs are
bitwise
  deterministic across runs and under CUDA graph replay.
- Historical study performance (not remeasured by this packaging
follow-up): validated on NVIDIA Rubin (SM107) silicon against the
  vendored serving-stack indexer sequence across the production shape
distribution and off-distribution neighbor shapes; the CUDA kernel
measures a
**7.21× weighted geomean** (minimum row 3.33×) under identical
CUDA-graph
  timing; a Triton twin developed alongside measured 7.90× weighted but
regresses on off-distribution neighbor shapes, so the CUDA kernel is the
  one shipped. The kernels
  compile only for SM10x so no other target's performance is affected.
- This is new coverage: the comparison arm is the serving stack's own
(non-FlashInfer) vendored pipeline, because no stock FlashInfer path
exists
  for this op to compare against.

## Validation data provenance

The validation workload's *structure* is captured from real serving
traffic:
the request-length and batch distributions, their weights, and the
paged-KV
geometry (page size, per-request page ranges) come from production serve
traces. The tensor *values* are randomized/synthetic: `qi` and
`ck_cache`
contents are drawn from seeded random generators defined with the
problem
(the test file's `make_inputs` mirrors them), not from captured
activations.
Correctness is exact-match against the pure-PyTorch reference on those
inputs plus adversarial constructions (all-equal keys, all-zero scores)
that
random values would not produce.

## AI assistance disclosure

The kernel is agent-generated: it was produced by an automated agent,
then
human-reviewed, statically vetted and validated for exact correctness,
determinism and performance on silicon before integration. AI assistance
was
also used in preparing this PR.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## CI

- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- not needed: targeted change behind an allowlist/new surface
-->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/experimental/test_qsa_topk_indexer.py
tests/attention/test_qsa.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an experimental QSA top-k indexer that selects and packs token
indices using FP8 scores, with a specialized backend for supported
hardware.
* Added automatic or explicit backend selection, dispatch diagnostics,
and support for caller-provided output buffers.
* **Bug Fixes**
* Added checks for input and output tensor requirements, including
device, shape, dtype, alignment, and storage overlap.
* **Documentation**
* Added guidance on output layout, supported hardware, backend behavior,
and limitations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->



## Experimental track

- [x] Experimental API/backend. Owner: @brandonfzhang.
- Existing use-case tracker:
https://github.com/flashinfer-ai/flashinfer/issues/8086.
- Existing study/implementation tracker:
https://github.com/flashinfer-ai/flashinfer/issues/9593.
- Graduation review follows the experimental policy's four-week target
after introduction: settle the packed index/count contract with the
serving consumer, validate the SM107 integration and complete the stable
API/build checklist. No stable-release or automatic-backend admission is
implied.

<!-- codex-consolidated-validation -->
## Follow-up validation

Registered the experimental indexer's full CUDA source/header closure as
package data for source-enabled wheels. Experimental kernels remain
JIT-only; release wheels built with
FLASHINFER_WHEEL_EXCLUDE_EXPERIMENTAL_SOURCES=1 still intentionally omit
these sources. Added a runnable example, linked the existing
owner/use-case/study tracking, and corrected the PR description's claim
that this packed request-local layout could be passed directly to
qsa_indexed_forward.

Built real wheels through the repository's build backend with
experimental sources enabled: the previous wheel contains zero
QSA-indexer native files; the candidate contains all 12 required native
files. Installed the candidate wheel into an isolated site directory on
Rubin/CUDA 13.4, verified that imports resolve to that installed wheel,
and forced JIT from its packaged sources. All 14 indexer tests passed
with zero skips; the new README example also passed. The tested wheel
uses the unchanged d163146b114f runtime code plus the identical
package-data registration in this branch; subsequent edits are README/PR
documentation only. Changed-file pre-commit checks pass. No kernel
arithmetic changed and no new performance claim is made.

Validated commit: 78ac532804ae13cd0be8dfc31f278b427752b141. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

Review cleanup after that commit removed dispatch variants that could
not run (CUDA sources 5,584 to 3,302 lines, 12 native files to 11, 59
compiled kernels to 24). Compiled for sm_107a, 23 of the 24 remaining
kernels have byte-identical machine code; the short-request kernel lost
only an unreachable branch. On SM107 silicon the indexer test file (now
15 cases) and `tests/attention/test_qsa.py` pass before and after, and
outputs are bitwise identical before and after on 45 shapes covering
every dispatch route. Under the same CUDA-graph timing the eight
benchmark rows are unchanged within process-to-process variation. No
performance claim changes.

### [f6f6e3d](https://github.com/flashinfer-ai/flashinfer/commit/f6f6e3da43329536284d308051376f27597cddda)

- **作者**: Vincent Zhang
- **时间**: 2026-12-02T06:19:49Z
- **提交信息**: perf(mega_moe): SM90 pull fp8 megamoe performance optimmization and internode support(ncclGin) (#5374)

<!-- .github/pull_request_template.md -->

## 📌 Description

SM90 (Hopper) pull-style CuTe DSL MegaMoE: multi-node expert parallelism
over NCCL GIN, a sync with the kernel repo's Hopper forward path, and
retuned launch tables.

**Internode EP (NCCL GIN), FP8 per-tensor / blockwise**
- `enable_nccl_gin` path for ranks spread over several NVLink domains:
origins RDMA-put tokens to their rail peer, which pulls them like a
single-node rank; FC2 results are reduced per node and returned with one
put (rail-proxy design, no relay warpgroup).
- Early return and two return phases from 2048 tokens/rank,
epilogue-warp node reduce, local-first segment schedule, cross-node
token dedup (auto from 256 tokens/rank).
- NCCL device bitcode is rewritten once so every NCCL call inlines
(`nccl_bitcode.py`; opt out with
`FLASHINFER_MOE_EP_NCCL_INLINE_BITCODE=0`). Without it the leftover
calls make ptxas serialize every `wgmma` and ignore `setmaxnreg`.
- Requires nccl4py 0.6.0 with NCCL 2.32.3 (`NCCL_HOME`) and llvmlite for
the rewrite; the single-node path has no new dependency.

**Kernel-repo sync (single node)**
- Hopper FP8/BF16 forward changes, swap-AB token tiles N8–N256 for FP8,
one dispatch-dedup implementation (provider rank dedup), BF16 policy
aligned with the kernel repo.
- MXFP4/NVFP4: optional 1x128 FC2-activation scales, default on for 384
experts / top-6.
- Launch tables: EP8 / EP16 rows from 8–32768-token sweeps; benches
default to the production `load_balance_mode=static`.

**Benchmarks**
- `bench_moe_ep_sm90_mega_internode.py`: internode vs intranode, plus
split baselines (NCCL-EP LL/HT, DeepEP) with FC12 or CUTLASS expert
compute.

**Fixes**
- Internode hang from the main merge's tail-split tile count; internode
counters kept across an in-session recompile; BF16 multirank test hang
at eight ranks.

## 🔍 Related Issues

<!-- none -->

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

  Suggested CI test targets: `tests/moe_ep`

Validation (DeepSeek-V4 Pro and Qwen3.8 Flash Next shapes, max-rank
median latency):
- Internode correctness: `test_moe_ep_sm90_pull_fp8_mega_internode.py`,
2 x 4 and 2 x 8 H100, bitwise against the reference tree and a torch
oracle.
- EP16 (2 x 8 H100, NDR IB): this branch vs the commit before the
kernel-repo sync, 20 points (8–8192 tokens/rank, per-tensor and
blockwise), all within ±3%.
- Single node (H100 EP4/EP8, both FP8 modes, 8–32768 tokens/rank): 52/52
points equal or faster than the pre-GIN baseline.

## Reviewer Notes

- Every internode feature is gated on `enable_nccl_gin`; the single-node
kernel is unchanged by the GIN code.
- The bitcode rewrite is process-wide and turns NCCL device asserts into
traps; it is needed until nccl4py stops leaving out-of-line calls (still
the case with nccl4py 0.6.0; NCCL 2.32.6 does not link with nccl4py
0.6.0).
- Written with AI assistance (Claude Code); changes reviewed and
validated by the author.

### [0e40635](https://github.com/flashinfer-ai/flashinfer/commit/0e40635304629ddce8459b51998e76a9e2435784)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T05:46:22Z
- **提交信息**: fused_moe: specialized FP8 block-scale MoE backend for SM120 (RTX PRO 6000) (#9573)

# fused_moe: specialized FP8 block-scale MoE backend for SM120 (RTX PRO
6000) — a default MoELayer candidate

### What

Adds a specialized FlashInfer path for DeepSeek-style FP8 e4m3 weights
with [128, 128] fp32 block scales in fused MoE on SM120 (RTX PRO 6000):
silu-gated, BF16 activations in/out, at the Qwen3.6-35B-A3B-FP8 serving
contract (`num_experts=256, top_k=8, hidden_size=2048,
intermediate_size=512`). The kernels are agent-generated (CUDA, tvm-ffi
destination-passing entry, JIT-built for `sm_120a`) and are integrated
**directly under the unified MoE API** as their own backend:

- `flashinfer/fused_moe/specialized/fp8_blockscale_moe_sm120.py` (+ four
CUDA TUs and the shipped workload allowlist) — the kernels' own dispatch
  surface: guard, `warmup()`, dispatch stats;
- `SpecializedFp8BlockConfig` / `SpecializedFp8BlockRunner`
(`flashinfer/fused_moe/api.py`, `runners.py`) — the `MoELayer` backend,
a member of the **default candidate list**: a matching layer reaches the
  kernels through `backend=auto` with no opt-in. `supported()` gates the
arch (SM120); the runner gates the generated contract and the validated
device profile at construction, and per-call eligibility admits only the
  shipped `num_tokens` allowlist.

The kernels are **not CUTLASS kernels**, so they do not ride
`cutlass_fused_moe`: that vendor entry keeps its upstream surface
(`backend` in `("cutlass", "cake")`, default `"cutlass"`, and its
existing
SM120 dsfp8 refusal) untouched, and never consults the specialized
module.
On the unified surface `backend=auto` is purely a router over named
backends: the specialized candidate is timed by the cross-backend
autotune
shootout next to any other configured candidate — including FlashInfer's
own `SM12xFp8Config` CuTe-DSL route for the same quant class (see
Performance) — and an explicitly selected other backend is never served
by
these kernels.

Dispatch semantics:

- a backend carries only its own behavior: out-of-allowlist calls are
  declined at eligibility time (served by whichever other configured
candidate wins them, or refused by the layer when none exists — there is
  no composable in-tree path for this op), and a call-time refusal after
  acceptance raises with the recorded reason;
- kill switch `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (read at call
  time, and at `MoELayer` construction, where it removes the candidate);
  `fallback_reasons` + dispatch stats exposed via
  `specialized_moe_fp8_blockscale_stats()`;
- CUDA-graph rules: `warmup()` pre-builds the module and token-count
  variants; an unwarmed variant never dispatches under stream capture;
  graph replay was verified bitwise-equal to eager.

### Why

The flat entries refuse this contract on SM120 at v0.7.2.post1, v0.7.4
(latest release) and current main, verified at runtime on RTX PRO 6000,
verbatim:

- `cutlass_fused_moe(use_deepseek_fp8_block_scale=True)` →
  `NotImplementedError: FP8 block scaling not yet implemented for
  Blackwell.`
- `trtllm_fp8_block_scale_moe` / `trtllm_fp8_block_scale_routed_moe`
  (fp8 hidden + 1x128 scales) → `The trtllm-gen batched GEMM cubin
  manifest contains no kernels runnable on sm120; this backend currently
  ships cubins for sm100, sm103 and sm107.`
- same surfaces with bf16 hidden → `hidden_states must be fp8.`

The unified `MoELayer` API does ship an SM120-capable route for this
quant
class: `SM12xFp8Config` (opt-in via `BackendOptions`, not in the default
backend order), a CuTe-DSL DeepSeek-FP8 pipeline with BF16 hidden
states,
pre-routed top-k inputs and fused finalize. Measured facts for that
route
at this contract (v0.7.4 release and current main, RTX PRO 6000):

- it requires CUDA 13+, the CuTe-DSL package, and a torch whose DLPack
  exports fp8: under torch 2.9.x (e.g. the NGC PyTorch 25.09 container)
  the first call fails inside the route's own weight hand-off with
  `BufferError: float8 types are not supported by dlpack`; under torch
  2.14.1+cu130 it runs;
- running, it passes a fp32 block-dequant reference check at the
contract
  (matched-ratio 0.9955–0.9968 with its in-kernel 1x128 fp8 activation
  quantization — in-class for this w8a8 serving contract);
- serving engines do not reach it today for FP8-block-quantized MoE
  models on this GPU (it is opt-in and not wired into their FlashInfer
  integrations); they fall back to their own Triton MoE kernels (e.g.
  SGLang `fused_experts`), where this fused-MoE family measures at ~27%
  of serving-step GPU time.

So this PR is **not** bare new coverage: the comparison bars are (1) the
engine's dispatched Triton kernel and (2) FlashInfer's own SM12x
CuTe-DSL
route, both measured below. It is, however, the only default-visible
FlashInfer path for this contract on SM120: with this PR a dsfp8
`MoELayer` on RTX PRO 6000 works out of the box under `backend=auto`.

### Performance

**Vs the dispatched engine kernel** — benchmarked on RTX PRO 6000
(SM120,
2325 MHz), CUPTI kernel timing, K=20 interleaved rounds x 100
iterations,
4 rotating input pools, against the kernel the serving engine actually
dispatches at this contract (SGLang v0.5.19 `fused_experts`, fp8 w8a8
block [128,128]) on its own container image. Two independent runs on
different nodes reproduce every ratio to within ~1%:

| num_tokens | dispatched Triton MoE (us) | this backend (us) | speedup
|
|---|---|---|---|
| 1 (decode) | 28.8 | 9.8 | **2.90x** |
| 4 | 40.5 | 20.3 | **1.98x** |
| 16 | 121.1 | 74.7 | **1.63x** |
| 64 | 462.7 | 408.2 | **1.13x** |
| 256 | 425.3 | 380.8 | **1.12x** |
| 1024 (prefill) | 576.6 | 532.2 | **1.08x** |
| 4096 | 926.3 | 867.4 | **1.07x** |
| 16384 | 2901.2 | 2639.2 | **1.10x** |

Weighted by the serving traffic distribution captured from the Qwen3.6
serve (decode num_tokens=1 carries 0.65 of calls), the geomean speedup
is
**2.42x**.

**Vs FlashInfer's own SM12x CuTe-DSL route** (`SM12xFp8Config` via
`MoELayer`) — measured on one RTX PRO 6000 node, both backends in the
same process, interleaved, through the same `MoELayer.__call__` API
boundary (CUDA-event wall time, median of 6 independent reps of
10 warmup + 50 timed iterations over 4 rotating input pools; torch
2.14.1+cu130, CUDA 13.3 toolchain). This is an API-boundary lens, not
CUPTI kernel time — at small token counts the SM12x route's cost is
host-dominated. FI version per arm as stated; ratios computed within one
process only:

| num_tokens | FI SM12x route via MoELayer (us) | this backend via
MoELayer (us) | this backend speedup |
|---|---|---|---|
| 1 (decode) | 468.4 | 36.0 | **13.0x** |
| 4 | 473.2 | 35.7 | **13.3x** |
| 16 | 468.6 | 73.7 | **6.4x** |
| 64 | 514.5 | 407.6 | **1.26x** |
| 256 | 517.0 | 383.2 | **1.35x** |
| 1024 (prefill) | 554.5 | 534.6 | **1.04x** |
| 4096 | 792.9 | 862.1 | **0.92x** |
| 16384 | 2161.9 | 2639.6 | **0.82x** |

(The SM12x-route numbers above are from the current-main-based branch
build; an independent run of the same protocol on the v0.7.4 release
reproduces them within ~3% on every row: 471.3 / 473.3 / 470.3 / 518.7 /
532.5 / 554.8 / 806.1 / 2149.3 us.)

Weighted by the same captured traffic distribution, this backend is
**10.5x** the SM12x route at this lens — but the comparison is honest in
both directions: the **SM12x route is faster at large prefill**
(0.92x at 4096 tokens, 0.82x at 16384, where host overhead is negligible
and the gap is real device time). Both are `MoELayer` candidates, so a
layer configured with both (this backend is default; `SM12xFp8Config`
remains opt-in per its own registration) lets the autotune shootout pick
the winner per token-count bucket — the specialized kernels for decode,
the SM12x route for large prefill.

### Value provenance (bench inputs)

- **Captured from the real serve**: shapes/geometry (contract verbatim),
  expert routing (`topk_ids`/`topk_weights` replayed from engine-level
  captures; the 16384-token case replays a tiled x2 copy of an 8192-row
  record), and per-token-count dispatch weights (scheduler-log step
  distributions).
- **Checkpoint-derived**: weight block-scale magnitudes
  (`weight_scale_inv` x per-128x128-block std of the checkpoint's fp8
  weight values, MoE layer 20), so random weights dequantize to the
  checkpoint's true per-block magnitudes.
- **Synthetic/randomized**: the fp8 weight values themselves and the
BF16
  hidden states (standard normal). No captured activation/weight values
  were used.

### Accuracy

Against an fp32-dequant reference at a signal-scaled gate (per-row
`atol = ref_std/10 ~= 1e-3`, rtol 0.05, matched >= 0.99, cap 5x atol):
the backend passes every row and is **more accurate than the dispatched
Triton kernel on every row** (max-abs-error ratio 0.6–0.9x the
incumbent's). A perturbation battery (3 fresh seeds, x4 / x0.25 input
magnitude, clamped heavy-tail inputs) passes on all rows with error
tracking the signal. At the same gate the FI SM12x route measures
matched-ratio 0.9955–0.9968 (its in-kernel fp8 activation quantization;
in-class for this w8a8 contract — stated for completeness, not as a
defect).

Determinism note: like the incumbent's own class, the kernels use
atomic/accumulation orders that are not bitwise-rerun-stable on four of
the eight measured token counts (differences are 1–4 bf16 ULP at signal
scale, <= 2.4e-4 max-abs on <= 4e-5 of elements). Deterministic-serving
deployments should disable the route via the kill switch. CUDA-graph
replay is bitwise-equal to eager on the graph-verified variants.

### Scope and limitations

- Guarded to the exact generated contract (E=256, top_k=8, H=2048,
I=512,
  silu/Swiglu, bf16 in/out, fp32 [128,128] block scales, CC 12.0 at the
  validated device profile) and the measured `num_tokens` allowlist
  {1, 4, 16, 64, 256, 1024, 4096, 16384}; everything else is rejected at
  layer construction or declined at eligibility time with the precise
  reason (fail-closed; verified: off-allowlist, off-contract and
  kill-switch calls never reach the kernels, and the flat
  `cutlass_fused_moe` entry keeps its stock refusal untouched — asserted
  as a negative control).
- At 4096- and 16384-token prefill the FI SM12x CuTe-DSL route is faster
  than these kernels (0.92x / 0.82x, same-process measurement above);
  configuring it alongside lets autotune route those buckets to SM12x.
- fc1 stacking is the engines' `[gate; up]` convention for the
  specialized weight view (the canonical `MoEWeightPack` convention is
  `[up, gate]`; the prepare helper documents the swap).
- The output buffer is zeroed by the wrapper (kernels accumulate expert
  partials into it).
- JIT toolchain floor: the kernels need a CUDA >= 13.3 compiler pipeline
  (a 13.0 ptxas rejects a `cvt` form they use); the module builds with a
  single-token `-gencode=arch=compute_120a,code=sm_120a` override.

AI assistance was used in developing this change.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## CI

- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- not needed: targeted change behind an allowlist/new surface
-->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_trtllm_cutlass_fused_moe.py
tests/moe/test_unified_moe_cutlass.py
tests/moe/test_cutlass_moe_cache_key.py
tests/moe/test_specialized_fp8_blockscale_sm120.py
tests/moe/test_specialized_fp8_blockscale_sm120_layer.py
tests/moe/test_unified_moe_sm12x_fp8.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a specialized FP8 block-scale MoE backend for supported NVIDIA
SM120 devices and validated workload configurations, integrated with
backend selection.
* Added backend warmup and dispatch diagnostics, along with an option to
disable the specialized backend.
* Calls that do not meet supported hardware, workload, or runtime
requirements continue to use existing fallback paths.
* **Documentation**
* Updated the MoE API support matrix to include the specialized FP8
block-scale configuration.
* **Tests**
* Added coverage for backend selection, numerical agreement, unsupported
workloads, disable-switch behavior, and CUDA graph replay on validated
hardware.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

The new invalid-route numerical tests now apply the same
compiled-artifact/JIT-toolchain admission rule as the existing SM120
suites. A precompiled module remains eligible without probing nvcc; a
cold build requires the selected compiler to be at least 13.2.
Module-lookup context checks continue to execute without compiling a
kernel. Production kernel admission and numerical tolerances are
unchanged.

Native validation on RTX PRO 6000 Blackwell Server Edition: with cold
selected nvcc 13.0, the changed file passed five checks and skipped its
eight unsupported numerical cases; with nvcc 13.3, all thirteen tests
passed with zero skips. The isolated tested archive has the same
complete Git tree as this commit. Changed-file pre-commit checks passed.
Unsupported-toolchain skips are not counted as numerical qualification.

The earlier operand-device scope, invalid NaN/Inf route exclusion, and
source-license repairs remain intact. Their preceding native validation
passed 74 distinct applicable tests. Its ordinary-input repair-cost
timing used CUDA events (CUPTI was unavailable), not an end-to-end or
new incumbent comparison; this test-only follow-up adds no performance
claim. The device-scope controls are not a two-GPU cold-load
qualification.

Validated commit: bceae66d3d2fbff34008dc7aad0cf46537ed8303. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

### [4b27343](https://github.com/flashinfer-ai/flashinfer/commit/4b273439b93a551ce5850f90833bac042c440a2f)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T05:34:13Z
- **提交信息**: perf(quantization): specialized CuTe-DSL sm90 backend for `per_token_group_quant_8bit` (#9580)

## Current validation: e9b2c8c5f9fa

[External CI
passed](https://github.com/flashinfer-ai/flashinfer/actions/runs/46505540048)
on this commit, including the targeted H100 quantization tests, CPU
tests and AOT build/import checks.

The [official internal
pipeline](https://nv/flashinfer-ci/-/pipelines/84078946) remains failed
because its GB200 allocations did not start. [Independent GB200
validation](https://github.com/flashinfer-ai/flashinfer/pull/9580#issuecomment-7053546472)
covers those missing scopes on cu129, cu130 and cu134: each image had 33
passed, 25 architecture/eligibility skips and zero failures. The skips
do not qualify the SM90 kernel on GB200. That evidence used revision
0e9a11e45f25 integrated with pinned main d91cc6c70d2d; it is not an
official pipeline pass or a claim of identical historical GitLab
artifacts.

The latest commits remove a leftover rebase note (`PR_COMMIT.txt`) and
resolve merge conflicts with main without merging it: the package-data
entry in pyproject.toml is repositioned, and the kill-switch
documentation moves from the shared
`FLASHINFER_SPECIALIZED_KERNEL_DISABLE` row to a separate row for the
deprecated alias in `docs/development/environment_variables.md`. Kernel,
dispatch and test code are unchanged from 0e9a11e45f25; the PR's test
file passes on SM90 silicon (25 passed, 1 skipped for needing a second
GPU).

The H200 performance table below is **earlier-revision evidence, not
current-head performance qualification**. The follow-up section records
separate H100 component measurements at its explicitly named revision;
those measurements do not establish current-head H200 or end-to-end
serving performance.

## What this PR does

`per_token_group_quant_8bit` in its default form (row-major fp32 scales)
is
the per-token-group FP8 quant that SGLang-style FP8 serving dispatches
on
every step. On H200 (sm90), the stock cuTile kernel is far from the
bandwidth bound of this purely memory-bound op: at the measured serve
contracts the **FlashInfer 0.7.4 release** runs 4.9-6.6x slower than the
fastest ecosystem kernel for the same contract
(`sgl_kernel.sgl_per_token_group_quant_fp8`), moving ~0.4 TB/s vs ~2.7
TB/s
at the dominant shape (T=8192, H=6144; H200 HBM peak ~4.8 TB/s).

This PR adds an agent-generated CuTe-DSL kernel for exactly that default
form behind an explicit `"specialized"` backend. Honest framing of the
result: **the earlier measured revision closed FlashInfer's at-contract
gap to parity with
the best ecosystem kernel (weighted 1.004x vs sgl_kernel in the
re-validation; parity, not superiority — no displacement claim).**
Against
the FlashInfer 0.7.4 release's own stock route that revision was
1.3-6.6x faster per
shape, **6.58x weighted** over the measured serve distribution.

## Backend selection (the #5667 semantics)

`backend` becomes `("auto", "specialized", "cutile", "cuda")`, default
**"auto"**:

- `"auto"` behaves exactly like the stock `"cutile"` route, except that
on
  the packaged allowlist (`flashinfer/ptgq_fp8_g128_sm90_dispatch.json`:
  the default form — 2D contiguous bf16 CUDA input, `group_size=128`,
`float8_e4m3fn` output, row-major fp32 scales — on sm90 with the
optional
`nvidia-cutlass-dsl` runtime importable) it dispatches to the
specialized
  kernel.
- `"specialized"` selects the kernel explicitly; an off-contract call
(or
  a JIT/launch failure) raises `NotImplementedError` with the refusal
  reason (also recorded in the dispatch stats) — an explicitly selected
  backend never falls back; only `"auto"` routes around a refusal.
- `"cutile"` and `"cuda"` are **never rerouted** (the previous revision
of
this PR dispatched the fast path inside `backend="cutile"`; it no longer
  does — an explicitly selected backend is never silently swapped).
  Unknown names raise `ValueError`.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (read per call;
  shared by FlashInfer's specialized kernels) disables the specialized
kernel: `"auto"` keeps the stock paths, explicit `"specialized"` raises;
  `FLASHINFER_DISABLE_PER_TOKEN_GROUP_QUANT_CUTE_DSL` is a
  deprecated alias kept for one release.
- Introspection: per-backend dispatch counters (`specialized` / `stock`)
  and a `fallback_reasons` census in
  `flashinfer.quantization.fp8_quantization._ptgq_stats`; guard order is
GPU-free checks → layout → device, with a JIT/launch failure logged once
  and the call served by the stock cutile path. These semantics are
  asserted in unit tests AND in the validation job (explicit
  `"cutile"`/`"cuda"` calls are dispatch-counter-verified to take the
  stock paths).

Everything off the default form stays on the stock paths, unchanged: the
option-bearing forms (`column_major_scales`, `scale_tma_aligned`,
`scale_ue8m0`), fp16 inputs, `int8`/`e5m2` outputs, other group sizes,
non-2D inputs, non-sm90 architectures.

## Dependency story (why this also simplifies deployment)

The stock cuTile path needs the **TileIR assembler (`tileiras`) at
runtime** (first kernel call): a system CUDA >= 13.4 toolchain or the
pip
compile-chain overlay. The serving images we measured do not ship it;
FlashInfer's default form simply fails there until the chain is
installed
(the validation job reproduces this and records the bench-time
`cuda-tile[tileiras]` accommodation for the stock arms).

The specialized kernel removes that for the default form: it needs only
`nvidia-cutlass-dsl` (`import cutlass`) and `apache-tvm-ffi` at runtime
—
tvm-ffi is already a hard FlashInfer dependency, and
`nvidia-cutlass-dsl`
is already present in the SGLang serving images we measured. No
`tileiras`, no `nvcc`. The dispatch is gated on
`is_cute_dsl_available()`,
so installs without the DSL keep today's behavior exactly.

An alternate pure-CUDA implementation with the same layout and numerics
(within one fp8 ulp) is attached in the PR discussion as an appendix; it
needs no Python-side compiler at runtime but does need `nvcc` at
JIT/build
time. The CuTe-DSL version is primary because it profiled slightly
better
against sgl_kernel and avoids adding a native-source build unit.

## Kernel design

The default form with contiguous input and H % 128 == 0 is a flat 1-D
stream of 128-element groups (2 B read + 1 B write per element + 4 B per
group). Each group is owned by 8 or 16 lanes of a warp (8 when there are
>= 16384 groups, maximizing ILP at large T; 16 otherwise, maximizing
occupancy at decode sizes). Lanes read the group as 16 B
`ld.global.nc.v4`
vectors, reduce the bf16 absmax in packed `max.bf16x2` registers with a
butterfly shuffle, compute `scale = max(absmax, eps) / 448`, and write
the
quantized group back as 8 B stores via `cvt.rn.satfinite.e4m3x2.f32`. No
shared memory, no grid-wide synchronization, no persistence/L2 tricks;
the
launch is stream-ordered on the caller's current stream.

Scale computation uses IEEE round-to-nearest division by 448
(`div.rn.f32`), followed by a correctly rounded reciprocal
(`rcp.rn.f32`)
for quantization. Tests require exact FP32 scales against an independent
reference and exact specialized FP8 payload bytes against that
reference.
The absmax=255 fixture detects the old reciprocal-multiply scale error;
the kill-switch comparison now requires exact stock/specialized scales.

JIT and CUDA graphs: the kernel compiles on first use (two variants
total,
cached in-process; shapes/layouts are dynamic, nothing is specialized to
a
shape list). Under CUDA graph capture a not-yet-compiled variant raises
with a "warm up before capture" error instead of JIT-compiling — same
convention as the other CuTe-DSL paths; after one eager warm-up call,
capture works and graphed results are bitwise equal to eager (covered by
a
test and the validation job). A cold first call at the smallest class
(T=1, H=128, whose scale tensor is a single element) is exercised
explicitly in the validation evidence — it hit a leading-dimension
deduction corner in the wrapper that this revision fixes (see tests).

## Earlier-head measurements (H200, CUPTI device time; baseline =
FlashInfer 0.7.4 release)

Methodology: median CUPTI device time over 300 rounds x 4 rotating input
pools, recorded clocks, on the serve image the gap was measured in
(torch 2.13 / CUDA 13.0). The candidate is dispatched through this
branch's public API with `backend="specialized"` (dispatch
counter-asserted); the stock arm is the **FlashInfer 0.7.4 release
wheel's own default route**, timed by a child process with the same
harness and inputs; `sgl_kernel.sgl_per_token_group_quant_fp8` raw call
in
the same run. The 12 rows are the shapes a production SGLang FP8 serve
actually dispatched; "weighted" uses the measured per-shape dispatch
counts (T=8192/H=6144 dominates).

| T | H | this PR (us) | FI 0.7.4 stock (us) | sgl_kernel (us) | vs
0.7.4 | vs sgl |
|---|---|---|---|---|---|---|
| 8192 | 6144 | 37.048 | 244.304 | 37.179 | 6.59x | 1.004x |
| 4096 | 6144 | 18.925 | 122.993 | 19.013 | 6.50x | 1.005x |
| 2048 | 6144 | 9.645 | 61.578 | 9.760 | 6.38x | 1.012x |
| 1024 | 6144 | 5.581 | 31.427 | 5.757 | 5.63x | 1.032x |
| 128 | 6144 | 1.482 | 5.266 | 1.600 | 3.55x | 1.080x |
| 16 | 6144 | 1.094 | 1.874 | 1.126 | 1.71x | 1.029x |
| 4 | 6144 | 1.035 | 1.480 | 1.088 | 1.43x | 1.051x |
| 1 | 6144 | 0.995 | 1.294 | 1.062 | 1.30x | 1.067x |
| 8192 | 2560 | 15.521 | 102.706 | 15.665 | 6.62x | 1.009x |
| 2048 | 2560 | 4.517 | 26.405 | 4.642 | 5.85x | 1.028x |
| 256 | 2560 | 1.419 | 4.650 | 1.498 | 3.28x | 1.056x |
| 16 | 2560 | 1.054 | 1.499 | 1.101 | 1.42x | 1.045x |

Weighted geomean: **6.58x vs the FlashInfer 0.7.4 release; 1.004x vs
sgl_kernel**. The claim stays **parity** vs sgl_kernel: this run
happened
to land ahead on all 12 rows, but earlier runs of the same comparison
put
the mid-size rows a few percent behind — row profiles move at the
percent
level run to run, and no superiority over sgl_kernel is claimed. This
tree's freshly built stock cutile path timed within 0.2% of the 0.7.4
wheel on every row (both are shown in the evidence record).

## Value provenance (what is captured vs synthetic)

Benchmark tensor **values are synthetic** (seeded `uniform_(-2, 2)`
bf16).
Captured from the real serve and carried into every measurement: the 12
(T, H) shape classes and their per-shape dispatch counts (the weights
above). The op is value-independent in time (fixed geometry, no
value-dependent control flow) and all arms receive identical tensors;
value-sensitive ACCURACY is covered by the validation battery:
fresh-seed
perturbation forms x4 / x0.25 / heavy-tail on 4 representative rows,
both
the specialized and stock arms gated against the fp32 reference (dequant
round-trip and 0.04-rtol match), plus bitwise determinism per cell. The
op
consumes no scales (it produces them), so there is no descale surface to
randomize.

## Earlier-head verification

- Backend semantics asserted in-job, all passing: auto routes to
  specialized on-contract; explicit `"specialized"` dispatches; explicit
  `"cutile"` and `"cuda"` never touch the specialized kernel (dispatch
counters); unknown backend raises; off-contract explicit `"specialized"`
  raises with the reason recorded (auto serves the same call on cutile);
BOTH kill switches keep auto on the stock route (reproducing the cutile
outputs) and make explicit `"specialized"` raise; the packaged allowlist
  loads and is well-formed.
- The 0.7.4 stock arm ran the op on all 12 rows (version and signature
recorded in-job — the 0.7.4 wheel has no `"specialized"` backend, which
  is the gap this PR fills; its stock route serves the contract, so this
  is a performance PR, not a capability PR).
- Battery: every cell passed (dequant round-trip <= 0.2 rel err vs its
own
  input; scales/dequant vs the fp32 reference at 0.04 rtol, match ratio
>= 0.99; bitwise-deterministic reruns), on x4 / x0.25 / heavy-tail forms
  across 4 rows for both the specialized and stock arms.
- CUDA graph: capture-replay outputs bitwise equal to eager on 3 shapes
  covering both kernel variants; a cold variant under capture raises the
  documented warm-up error.
- Cold-start cell: a fresh process whose FIRST public-entry call is
(1, 128) with `backend="specialized"` dispatches the kernel and matches
  the reference exactly (the class that exercises the fixed
  leading-dimension corner).
- Unit tests: reference comparison across shapes and both kernel
variants
  under both `auto` and `specialized`, never-swapped stock backends,
  both kill switches, unknown-backend raise, off-contract fallback
  recording, allowlist well-formedness, graph==eager.

## Files changed

-
`flashinfer/quantization/kernels/cute_dsl/per_token_group_quant_8bit_cute_dsl.py`
(kernel; + cold-start leading-dim fix)
- `flashinfer/quantization/kernels/cute_dsl/__init__.py` (new package)
- `flashinfer/quantization/fp8_quantization.py` (backend surface,
allowlist gate, stats, kill switches, docstring)
- `flashinfer/ptgq_fp8_g128_sm90_dispatch.json` (packaged allowlist)
- `pyproject.toml` (package data),
`docs/development/environment_variables.md`
- `tests/quantization/test_per_token_group_quant_8bit_cute_dsl.py`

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
`tests/quantization/test_per_token_group_quant_8bit_cute_dsl.py
tests/quantization/test_per_token_group_quant_8bit_cuda.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added automatic and specialized backend options for 8-bit
per-token-group quantization. Automatic selection uses the optimized
path for supported SM90 inputs and otherwise falls back to a standard
backend.
* Automatic backend selection is now the default. Added an environment
variable to disable specialized dispatch, with support for a deprecated
alias.
* **Bug Fixes**
* Explicit requests for the specialized backend report an error when
inputs or the environment are unsupported, or when the optimized path
fails. During CUDA graph capture, automatic selection falls back to a
standard backend if the specialized path is unavailable.
* **Documentation**
* Clarified backend selection, supported conditions, fallback behavior,
and how to disable specialized dispatch.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Matched native cuTile's exceptional-product clamp in both the 16-lane
and 8-lane specializations. All-zero groups with eps=0 now retain
cuTile's zero-scale payload and signed-zero dequantization behavior;
mixed-NaN groups match cuTile's saturated payload. Tests exercise both
auto and explicit specialized routing and compare scale bits, payload
bytes and dequantized bits. All four exceptional cases fail on the
previous public code.

Validation of 0a613310b74b on two H100 NVL GPUs with CUDA 13.2: both
targeted quantization files pass, 58 passed and zero skipped. This
includes native cuTile/CUDA comparisons and the different-current-device
cold-capture case. Changed-file pre-commit checks pass.

Fresh cold-L2 CUPTI measurements, 5 warmups/30 samples and reversed
backend order, exclude compilation and setup. At shapes (3,2560),
(333,6144), and (1024,6144), corrected specialized times are
respectively 1.440, 4.064, and 8.160-8.288 microseconds; native cuTile
is 1.760, 12.961-12.992, and 35.520-35.552 microseconds. Previous-head
specialized measurements in the same job are 1.440-1.472, 4.064-4.080,
and 8.160-8.336 microseconds. No regression is apparent in these three
H100 component cases; these are not H200 results or end-to-end serving
measurements.

The earlier human approval remains recorded. Current external CI and the
separate official/independent internal validation status are summarized
at the top of this description.

Validated commit: 0a613310b74b715c2eeacc2db5c8e418434ef8d8. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

### [f18a63c](https://github.com/flashinfer-ai/flashinfer/commit/f18a63c3d3fb93ef4c859f44acd3def3c5eb4778)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T05:15:27Z
- **提交信息**: perf(gemm): "specialized" SM120 backend for fp8 1x128/128x128 blockwise-scale decode GEMMs (allowlisted shapes), with correct handling of 128-unaligned N (#9571)

### What

Adds a `"specialized"` backend to `gemm_fp8_nt_groupwise` for SM120
(RTX PRO 6000 class) — an agent-generated, shape-specialized kernel set
covering the dense decode GEMM shapes of an fp8-blockwise-quantized
serving
workload (Qwen3.6-35B-A3B-class checkpoints: per-token 1x128 fp32
activation scales, 128x128 fp32 weight block scales, NT layout, bf16
out).
Dispatch follows the specialized-backend pattern of #5667:

- `csrc/specialized_gemm_fp8_blockwise_sm120/` — 15 CUDA sources, one
  shape-dispatching entry (`combo_entry.cu::run`, tvm-ffi, DPS)
- `flashinfer/gemm/specialized_fp8_blockwise_sm120.py` + an allowlist
JSON
— JIT spec, contract guard (GPU-free checks first, then device guards),
  warmup, `fallback_reasons`/`dispatch_stats` telemetry
- registered through `backend_requirement`; `backend="auto"` routes to
  `"specialized"` only on the allowlisted shapes; an explicitly selected
backend is NEVER silently swapped; explicit `backend="specialized"` that
  cannot serve a call falls back to a composable torch path (dequant +
  matmul), never to another fused backend
- kill switch `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` disables the
  native specialized kernel

Dispatch allowlist (every admitted row measured, see Numbers):
`(N, K) in {(64,2048), (1024,2048), (2048,512), (2048,4096)}` at
`1 <= M <= 32`, plus `(9216,2048)` and `(12288,2048)` at `1 <= M <= 16`.
At M=32 the two large-N classes lose to the stock-adjacent incumbent and
are deliberately NOT admitted (0.78-0.86x) — this is a scoped, partial
win
and the guard encodes exactly the winning set.

### Why

Two reasons, performance and correctness:

1. On every admitted shape the route is faster than both the incumbent
engine kernel (vLLM v0.28.0 `cutlass_scaled_mm` blockwise / DeepGEMM on
   the 128-unaligned class) and FlashInfer's own
   `gemm_fp8_nt_groupwise` at the same scale grid (FlashInfer 0.7.4, the
latest stable release): workload-weighted geomean 3.2x vs the dispatched
incumbent; against FlashInfer itself (0.7.4), 6.8x vs
`backend="cutlass"`
(the API default, and what `backend="auto"` resolves to on sm_120) and
   3.0x vs `backend="cutile"`, the fastest existing FI backend on these
shapes (weights = serving call frequencies; both FI arms re-measured at
0.7.4 in one job, CUPTI device-time, on the 28 admitted 128-aligned
rows).
2. N=64 (the model's GDN `in_proj_ba` projection, 2048->64) is
   128-unaligned: the current SM120 groupwise kernel ACCEPTS this shape
   and returns silently wrong output — re-verified at BOTH the 0.7.4
   release (matched_ratio 0.001-0.016 at atol 0.02 / rtol 0.02 vs the
operands' own fp32 dequant reference; Pearson correlation -0.04 to 0.11,
   i.e. uncorrelated) and current main HEAD (matched_ratio 0.0039); see
the companion issue
https://github.com/flashinfer-ai/flashinfer/issues/9555. This backend
computes it
   correctly — bitwise-equal to the fp32-reference bf16 cast on all six
   measured M values — so for that class the contribution is correct
   coverage, not a speed comparison; no FI timing is cited there.

### Benchmark value provenance

Captured from the real serve: the (N, K) shape classes (meta-device
module
probe of the serving checkpoint — config-exact layer dimensions), the
decode M distribution and the per-shape dispatch weights (pooled decode
step distribution), the call form (NT layout, row-major contiguous
operands, K-major scale layout, bf16 out — the engine's exact
`cutlass_scaled_mm` blockwise contract). All tensor VALUES are
randomized/synthetic: A and B are seeded standard-normal fp32 data
quantized with the serve recipe (per-token 1x128 amax/448 activation
group scales; 128x128 amax/448 weight block scales; fp32 scales,
ue8m0 off); the scale tensors are derived from that synthetic data by
the
same recipe, not captured from checkpoints. No varlen/paging geometry is
involved (dense GEMM). Strides: contiguous row-major throughout, as
dispatched by the serve.

### Numbers (kernel-level; no e2e claim — could yield impact, must be
e2e-verified)

RTX PRO 6000 (sm_120), CUPTI device-time medians, 100 rounds of 20
iterations with candidate/incumbent/FI arms interleaved per round, 4
rotating input pools, serve-recipe quantized inputs; reproduced on a
second
node (ratios agree to 2 decimals). Incumbent = vLLM v0.28.0
`cutlass_scaled_mm` blockwise (serve-exact call form) on 128-aligned N,
vLLM DeepGEMM on N=64 (the engine's own routing; cutlass rejects
unaligned
N). FI = `gemm_fp8_nt_groupwise` at FlashInfer 0.7.4 (vs-FI column
re-measured on the 0.7.4 release; the blockwise path is unchanged
between
0.7.2.post1 and 0.7.4 — ratios agree within 5% across both runs).

| shape class | M range | vs incumbent | vs FI cutlass (=auto) | vs FI
cutile |
|---|---|---|---|---|
| N=64, K=2048 | 1-32 | 8.1-11.7x (vs DeepGEMM) | output never written
at 0.7.4 and main (companion issue
https://github.com/flashinfer-ai/flashinfer/issues/9555) | correct
(bitwise-equal to this backend), 13.5-17.4x slower (CUDA-events) |
| N=1024, K=2048 | 1-32 | 2.6-4.3x | 7.0-10.9x | 3.1-4.8x |
| N=2048, K=512 | 1-32 | 2.3-3.1x | 4.5-6.0x | 2.9-3.5x |
| N=2048, K=4096 | 1-32 | 2.1-4.0x | 6.1-11.5x | 3.2-4.8x |
| N=9216, K=2048 | 1-16 | 1.4-2.2x | 3.7-5.6x | 1.5-2.0x |
| N=12288, K=2048 | 1-16 | 1.5-2.0x | 4.2-5.5x | 1.4-2.2x |
| N=9216/12288 | 32 | 0.78-0.86x — NOT admitted | 2.5x, moot | 1.0-1.2x,
moot |

Weighted geomeans over the admitted 128-aligned rows (28): 6.84x vs
cutlass, 6.84x vs auto, 3.01x vs cutile.

Correctness: against the operands' fp32 dequant reference, max relative
error <= 0.0078 (1-4 bf16 ulps at the output magnitudes) across all 36
shapes; many shapes bitwise-equal to the reference's bf16 cast. Bitwise
run-to-run deterministic on every shape (3x rerun + independent re-run
after timing). Perturbation battery (3 seeds, 4x/0.25x scale scaling):
error tracks input precision class, never frozen.

### Claim classification

Every admitted shape wins BOTH comparisons: faster than FlashInfer's own
`gemm_fp8_nt_groupwise` at the identical scale grid (or, on the
128-unaligned N=64 class, correct where that kernel silently is not),
AND
faster than the dispatched engine kernel (vLLM cutlass blockwise /
DeepGEMM). The two excluded rows (M=32 at N=9216/12288) beat the FI
kernel
(2.5x) but lose to the vLLM kernel (0.78-0.86x); a dedicated follow-up
search targeting exactly those two shapes (with the vLLM kernel's
absolute
per-shape times as explicit targets) could not close the gap — best
attempts stayed ~1.8x behind — so they are deliberately left to the
stock
path, with the gap disclosed rather than claimed.

### CUDA graphs / autotune

- the host entry takes the ambient stream per call (tvm-ffi);
- `warmup()` pre-launches every allowlisted class; under stream capture
the
  guard only admits warmed classes (no lazy module/kernel load under
  capture); graph replay is bitwise-equal to eager on all shapes;
- the guard declines native specialization during tuning; N=64 uses the
composable fallback when no fused backend is eligible.

### Riskiest parts

- allowlist freshness: the admitted set is exactly the measured winning
  set on sm_120; sm_121 and other arches fall through to stock (guard
  checks compute capability 12.0 exactly);
- the kill switch disables the native specialized kernel; declined N=64
auto calls retain the composable fallback because stock CUTLASS cannot
serve that class.

🤖 Generated with [Claude Code](https://claude.com/claude-code)




### Consolidated validation follow-up (1224c998d765)

Reduced repeated host-side dispatch work while retaining device/capture
guards; hardened finite scale-product overflow. On RTX PRO 6000
Blackwell/CUDA 12.9, 198 tests passed with zero skips. At
M=4/N=1024/K=2048 in the alternating warm public-call comparison: host
enqueue 41.58 us specialized versus 40.19 us stock; CUPTI GPU time 1.89
versus 18.99 us. A residual host cost remains; this does not claim an
eager-call win at every small shape. Earlier human requests remain
addressed; these are the separate host-overhead repair and measurements.

Changed-file pre-commit checks passed. Implemented and validated with
Codex assistance; GPT-6.2 Astra on NVIDIA Inference Hub supplied
additional source review. CI must still pass on this commit.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an SM120-specific backend for blockwise FP8 groupwise GEMM,
producing BF16 results for supported shapes and configurations.
* Automatic backend selection can use the specialized backend when
hardware, shape, and tensor requirements are met; unsupported cases
continue through existing backends.
* Explicit requests for the specialized backend use a composable Torch
fallback when its requirements are not met.
  * Added warmup support for supported shapes before CUDA graph capture.
* **Documentation**
* Documented the environment variable that disables the specialized
backend and describes the resulting fallback behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

## CI

- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- not needed: targeted change behind an allowlist/new surface
-->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/gemm/test_specialized_fp8_blockwise_sm120.py
tests/gemm/test_batch_invariant_gemm_fp8_blockscale.py`

<!-- codex-consolidated-validation -->
## Follow-up validation

Addressed both outstanding auto-path requests from Jimmy: a failed JIT
build is cached as bounded diagnostic strings (without retaining an
exception/traceback), and declined SM120 N=64/K=2048 auto calls use the
FP32 dequantization/matmul fallback when no fused backend is eligible.
Added regressions for build failure, tuning, and unwarmed graph capture.
Completed launch-status checks across the eleven native launch files and
removed generic helper macros after each public header.

Native validation on RTX PRO 6000 Blackwell Server Edition, selected
nvcc 13.3: 209 tests passed, zero failures or skips, across the
specialized GPU suite and CPU admission suite. The job used an isolated
source archive; every archived file and the complete Git tree match this
commit. The archive's earlier commit ID differs only in commit metadata.
Changed-file pre-commit checks passed. The new launch-status header is
included by the package's actual setuptools file selection; this was not
a separate installed-wheel test.

The earlier small-K eager submission tradeoff remains: this repair makes
no new performance claim. The prior internal CPU timeouts and B200
explicit CUTLASS numerical failure remain unresolved by official CI.
Independent reconstructed-merge CPU validation passed 11,017 tests;
independent B200 cold/warm expanded runs each passed 653 tests with 652
skips, including the originally failing case. Those reproductions did
not use the exact CI merge/cache and do not establish a baseline issue.
Both official CI systems will rerun the consolidated head.

Validated commit: e700d9a7a249282f1d63061fa11b55945a40326f. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

### [d7b56e9](https://github.com/flashinfer-ai/flashinfer/commit/d7b56e9e9cc4179bdd3af9b424b3b800c91633f3)

- **作者**: Alex Yang
- **时间**: 2026-12-02T04:35:48Z
- **提交信息**: fix(ci): publish Bot Run Request Check as a commit status (#10271)

<!-- .github/pull_request_template.md -->

## 📌 Description

`Bot Run Request Check` is now a required check on `main`, but
contributors can't find it on their PRs. The gate creates it as a check
run through the Checks API. Its workflow runs on `pull_request_target`
and `issue_comment`, whose check suites belong to the default-branch
SHA. GitHub therefore files the check run on the PR head under an
unrelated workflow. On #10269 it shows as `Request NVSkills CI / Bot Run
Request Check`, and the "Bot Run Request" workflow shows only the
`Evaluate bot run request` job.

This PR publishes the required gate as a **commit status** instead, the
same way `API compatibility` works. A status is listed by its context
alone.

- The status context stays **`Bot Run Request Check`**, so branch
protection needs no change. It goes `pending` when evaluation starts and
`success` or `failure` when it completes. Its Details link opens the
check run.
- The check run is renamed **`Bot run request details`**. It keeps the
full output and the cached analysis, as before.
- PRs evaluated before this change have a check run under the old name.
When such a PR is re-evaluated, that check run is updated to the same
conclusion as the new status, so a stale red can't contradict it. PRs
that are not re-evaluated keep their existing result.
- The workflow gains `statuses: write`, and the design doc now describes
the status.

## 🔍 Related Issues

Follow-up to #10020.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: none. This changes CI scripts only; `Bot Run
Request Tests` runs the gate's unit tests on this PR (66 tests, 3 new).

## Reviewer Notes

- A status posted by `github-actions[bot]` satisfies a required check
pinned to the GitHub Actions app: `API compatibility` is a status and is
listed as required on #10269.
- Like all `pull_request_target` / `issue_comment` code, this takes
effect only after merge. To verify, comment on an open PR and check that
`Bot Run Request Check` appears as a status with a Details link to `Bot
run request details`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0dcec8b](https://github.com/flashinfer-ai/flashinfer/commit/0dcec8b6d783c9c5ff394e7eb97928743363c687)

- **作者**: Harrison Zhang
- **时间**: 2026-12-02T02:46:46Z
- **提交信息**: fix(prims-ts): wait on the peer S slot without acquiring it in the QK-MXFP8 context schedule (#10258)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

CUTLASS DSL 4.9 rejects the QK-MXFP8 context FMHA schedule from #7509
with `per-iteration imbalance — acquire vs commit (2 vs 1)` on
`tmem_sp0` and `tmem_sp1` (reported in #9647).

Each MXFP8 QK step copies its scales into the tail of the peer S slot,
so the MMA task acquired the peer slot as well as its own. Every slot
was then acquired twice per commit.

The peer slot is now waited on through an auxiliary work entry,
`TmemSPResource.wait_scale_tail`. It issues the same free-slot wait as
an acquire and is not an acquire. Each slot keeps one acquire per
commit, and every QK write stays inside its acquire, so the schedule
also passes the 4.8 bracketing check. The waits the MMA warp performs
are unchanged.

Schedules without MXFP8 Q/K are unchanged. This PR does not depend on
#9647 and can merge before or after it.

## 🔍 Related Issues

<!-- Link any related issues here -->
#9647, #7509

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
- [x] This PR requires **full-scope** CI, not targeted tests (expensive;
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

* **Bug Fixes**
* Improved synchronization in MXFP8 attention processing so query tiles
wait for peer scale data to be ready during initial processing and when
probability data is staged in shared memory. This keeps attention
calculations consistent across these stages and helps prevent processing
from advancing before the required scale data is available. Other
attention processing paths remain unchanged.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [ae302c6](https://github.com/flashinfer-ai/flashinfer/commit/ae302c64661a42cb7d66b8db8199a8d94778b607)

- **作者**: Adrian
- **时间**: 2026-12-02T02:37:16Z
- **提交信息**: ci: import PyTorch first in the image smoke test (#10268)

<!-- .github/pull_request_template.md -->

## 📌 Description

The CUDA 13.4 ARM64 candidate-image smoke test fails when importing
PyTorch after cuDNN and CUTLASS:

```text
libgomp.so.1: cannot allocate memory in static TLS block
```

Import PyTorch first so its OpenMP runtime loads before other libraries
consume static thread-local storage. Add a comment explaining why the
order matters. The same image successfully imported PyTorch alone during
construction, which points to import order as the likely cause.

## 🔍 Related Issues

Follow-up to #10263. Failed job:
https://github.com/flashinfer-ai/flashinfer/actions/runs/46789825357/job/143149367668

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

- [x] Tests have been added or updated as needed. No new tests for this
import reorder; the candidate-image smoke test exercises the actual
imports.
- [x] Existing focused CPU tests pass: `/usr/bin/python3 -m pytest
--confcutdir=tests/cpu -q tests/cpu/infra/test_cuda_tile_ci.py` — 29
passed.
- Changed-file pre-commit checks passed: `PYENV_VERSION=pt pre-commit
run --files docker/test_ci_image.py`.
- The complete CUDA 13.4 ARM64 container smoke test has not been run
locally. It must be confirmed in the Docker build workflow.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: Full GPU test scope is unnecessary for this image smoke-test
change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/infra/test_cuda_tile_ci.py`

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

After merge, the Release CI Docker workflow will exercise the updated
smoke test across its image matrix. Confirm that the CUDA 13.4 ARM64
entry passes and downstream manifest/tag publication completes.

AI assistance was used to investigate the failure and prepare this
change.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Updated the order in which machine-learning and GPU libraries are
imported in the continuous integration test environment. This change
affects test setup only; it does not alter any user-facing features or
application behavior.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [aa12b9a](https://github.com/flashinfer-ai/flashinfer/commit/aa12b9ae0d452e58a5c87ef06468984fccb6c250)

- **作者**: Brandon Zhang
- **时间**: 2026-12-02T02:25:16Z
- **提交信息**: feat: SM90 fp8-Q paged verify-decode (MTP) attention behind the "specialized" backend (#9577)

## Summary

Adds an SM90 specialized FP8 paged verify-decode kernel through
BatchPrefillWithPagedKVCacheWrapper. The contract is 8 query heads / 1
KV head, head dimension 128, page size 16, NHD causal layout, uniform
query length 6 per request, e4m3 Q/K/V, BF16 output, default attention
scale, batch <= 128 and KV length <= 262144.

## Dispatch and lifetime contract

Explicit specialized selection raises for unsupported plans or calls.
Auto selects this kernel only on its decode allowlist; off-domain plans
keep stock resolution. An admitted auto plan normally falls back through
BF16 dequantization and FA2, with an exception for positional FP8
scales, which retain native FA3 per-head semantics. Keyword Q/K/V
descales on the specialized path are per sequence. Explicit stock
backend choices are preserved.

Q/K/V descales must be finite and positive, and scaled base-2 logits
must remain above the documented -1e20 running-max floor. These are
caller preconditions, not dispatch-time device scans. PV stages
probabilities and values in BF16, accumulates in FP32, and merges
normalized BF16 split partials in FP32. BF16 has 7 fraction bits versus
the previous FP16 operands' 10. The wider exponent range repairs tested
shifted-FP16 underflow cases, but reduces significand precision: nearly
equal probabilities can round together and cancellation-sensitive finite
inputs can miss the default accuracy tolerance. FP32 accumulation cannot
recover discarded probability bits. Native FA3 is not a guaranteed
remedy, and no selectable higher-precision specialized mode is currently
offered.

FLASHINFER_SPECIALIZED_KERNEL_DISABLE disables specialized dispatch at
plan/run time; explicit requests raise. It does not rewrite an already
captured launch. Compatible replans refresh retained metadata;
incompatible transitions reject before replacing accepted state. FA3's
independent integer schedule is retained, while its float scratch uses
the caller's buffer under the stock ordering/lifetime contract.

## Performance evidence

The original H200 experiment reported 3.1392x versus FlashInfer 0.7.4's
dequant form and 1.6114x versus vLLM FA3 over 12 captured shape classes
with synthetic tensor values. Those results predate the complete
precision correction and are historical, not measurements of the current
head. Current limited H100 measurements and their regressions are
reported below. No updated H200 serving-speedup claim is made.

## Validation and CI

The targeted suite covers numerics, refusal paths, metadata replans,
positional scales, workspace ownership and graph replay. Both GitHub
external CI and GitLab internal CI are requested for the consolidated
head. Broader shared CPU CI failures remain under separate
investigation; local GPU success does not mark those checks resolved.

AI-assisted implementation and review used Claude Code, Codex and
NVIDIA-hosted GPT-6.2 Astra.

Automatic selection leaves whole batches on stock FA3 when maximum KV
length is at most 128 for one request, or at most 256 for multiple
requests. Explicit specialized selection retains its existing supported
domain. Short auto therefore retains stock FA3 numerical behavior; the
large-descale gap-24/25 repair is qualified for the specialized route,
not for stock FA3.

<!-- fp8-pv-range-validation -->
## Prior range and dispatch validation (78ffdd08897c)

Addressed both nonblocking follow-ups together. PV now stages P and V as
BF16 while retaining FP32 accumulation, PSHIFT=11 and the existing
normalized split merge. Analytic gap-22/24/25 and changed-scale graph
replay cases cover the wider exponent range; negative controls
reproduced the gap-24/25 failures with the previous FP16 operand module.
This improves exponent range, not significand precision.

Automatic selection now prefers native FA3 for maximum KV <=128 at batch
1 and <=256 for multi-request batches. The explicit specialized domain
is unchanged. Short-auto tests verify actual FA3 routing and ABI parity;
they do not claim to repair FA3's large-descale numerical boundary.
Retained-graph tests exercise both successful replans and rejection
without corrupting old page metadata, including changed page tails.

Validation: 95 native tests passed with zero skips on H100 NVL/CUDA 13.2
at ec9a3e42. The final commit changes only the rejected-replan test
fixture; all six affected native rollback cases then passed with zero
skips. Production source hashes are identical between that
95-test/performance run and 78ffdd08897c. Changed-file hooks passed.

Six alternating/rotated paired warm CUDA-graph rounds, generated inputs,
Q=6, same current wrapper and preallocated output; correctness and
backend counters checked before and after replay:

| KV lengths | Auto GPU replay (us) | Stock FA3 GPU replay (us) | Auto
route |
| --- | ---: | ---: | --- |
| [256,256] | 7.921 | 7.918 | FA3 |
| [256,256,256,256] | 8.342 | 8.389 | FA3 |
| [256,257] | 8.549 | 9.709 | specialized |
| [257,257,257,257] | 8.916 | 9.880 | specialized |
| [384,384] | 8.508 | 9.763 | specialized |
| [512,512] | 8.534 | 11.310 | specialized |

These timings are pinned to ec9a3e42, whose production code is identical
to 78ffdd08897c. Host submission is separate: the four specialized-auto
rows measured 19.24-19.84 us versus 13.26-18.23 us for stock. Those host
measurements lose; no eager completed-call or serving speedup is
claimed. Historical H200 measurements remain historical.

Validated commit: 78ffdd08897cb1ea02890e9323c678d6e32a6f22. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

<!-- codex-consolidated-validation -->
## Follow-up validation

Addressed the nonblocking cancellation-control request with a retained
analytic B=1, Q=6, KV=2048, H=8/1, D=128, page16 case. Alternating keys
and signed V=+448/-448 yield analytic BF16 rows 0.4375/0.21875 at
q_scale=sqrt(128)/1024. The test cross-checks a float64 reference,
verifies actual specialized-auto dispatch, and replays a retained graph
immediately after changing V descale, before any eager call can refresh
wrapper state.

The known probability-rounding limitation is explicitly an expected
numerical failure, not passing accuracy coverage: matched_ratio=0 at V
descales 1 and 2; maximum absolute errors 0.21875 and 0.4375. Oracle,
routing, finite-output, replay bit-pattern, changed-descale, and
fixture-specific error-ceiling assertions execute before the narrowly
scoped expected failure. Future operand strategies can pass the original
suite tolerance without preserving today's error pattern. No general
accuracy tolerance was relaxed.

Validation: H100 PCIe/CUDA 13.2. At 87a6210a7b6b, the adjacent
range/replay and signed-lane controls passed and the cancellation
control reported its expected failure. The final test-only ordering
correction was rerun at 40d5093e14a6: expected numerical failure with
all preceding hard checks satisfied, no unexpected failures or
architecture skips. Changed-file hooks passed. Kernel and dispatch
behavior are unchanged; the Python runtime AST matches the previous
public head after removing documentation strings. No new performance
claim is made. AI-assisted implementation and review used Codex and
NVIDIA-hosted GPT-6.2 Astra.

Validated commit: 40d5093e14a652e50353985486fd0e92028b6a04. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

### [e38b0b9](https://github.com/flashinfer-ai/flashinfer/commit/e38b0b9abd52267bead15bceb7879bc17168b2eb)

- **作者**: kangbintNV
- **时间**: 2026-12-02T01:49:27Z
- **提交信息**: ci: add Bot Run Request Check for GPU-related PR changes (#10020)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add **Bot Run Request Check**, a stable PR-head check for internal `/bot
run` responses. Documentation-only, CPU-only, and experimental-only
changes pass without a bot response. Changes that affect stable GPU
behavior require a response. Any recognized response from the trusted
internal bot qualifies, including no-pipeline advice and failures, and
historical replies remain valid after pushes. The check never posts PR
comments or starts GPU tests.

The gate checks existing replies before inspecting source or calling
inference. GPU impact is assessed independently from selected test
cases, including PR-added tests and changes with no corresponding
selected GPU test. The opt-in assessment requests compact JSON with
default reasoning; invalid or uncertain analysis is retried once with
`reasoning_effort=minimal`. Validated file requests are reused only for
an identical context. If analysis still fails, the Check requires `/bot
run` and an internal bot response.

Missing patch text is informational and does not automatically overturn
a CPU/docs classification. Budget-omitted content may be assessed from
filenames, explicitly recorded as filename-only evidence. The model can
still report `unknown`; missing changed-file records and invalid
paths/targets remain blocking. This is a general policy, with no special
exemption for `AGENTS.md` or a particular PR.

File requests are validated against the complete pinned regular-file
tree rather than the context-trimmed inventory, so omitted-but-existing
source paths can be read. Symlinks, submodules and absent paths remain
rejected. This inventory fix also applies to the existing scope
selector; compact output and the analysis retry are confined to the
GPU-impact gate.

Review follow-up pins source decisions to an immutable base/head
comparison and validates the complete changed-file count. Read failures
complete the started Check; a changed snapshot is retried once, with
stale results recorded as failures. The completion step has its own
bounded API budget. Experimental-only changes are exempt. An
experimental opt-in in core must provide diff evidence that stable GPU
behavior is unchanged. Check Details shows the optional command `/bot
run tests/experimental/<test-file>.py` and explains that `/bot run all`
skips this directory. Supplied patches or full file bodies take
precedence over filename-only evidence.

**Activation:** after merge and the first emitted check, a repository
administrator must add the exact **Bot Run Request Check** context to
`main` required checks. This PR does not change branch protection or
waive Test Results Summary. Merge-queue evaluation is not implemented.

Implemented with AI assistance (OpenAI Codex); validation and
limitations follow.

## 🔍 Related Issues

No linked issue.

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

- Review follow-up `c60a7f36c`: **72 infra tests (53 gate tests)**, **10
scope transport tests**, and changed-file pre-commit passed. Tests cover
the bot-reply shortcut during base API failure, late base changes, and
publication-time evidence errors.

- Current experimental-only policy: commit `f6eb6c6f7` passed **68 infra
tests (49 gate tests)**, **10 scope transport tests**, and changed-file
pre-commit. The [Bot Run Request Tests Actions
run](https://github.com/flashinfer-ai/flashinfer/actions/runs/45851125059)
passed at this head.
- Historical pre-exemption baseline:
[`b53d126ac`](https://github.com/flashinfer-ai/flashinfer/commit/b53d126acf2ca62abff733af5525ebd522035750).
Removed the experimental-directory/prompt/cache exemptions. CPU checks
at this head passed: **66 infra tests including 47 gate tests**, **10
transport tests**, and changed-file pre-commit. The [Bot Run Request
Tests Actions
run](https://github.com/flashinfer-ai/flashinfer/actions/runs/45801287825)
and [pre-commit
run](https://github.com/flashinfer-ai/flashinfer/actions/runs/45801287817)
also passed.
- **150/150 historical PR experiments completed with real GitHub
Actions**, including the previous 100 and 50 new non-overlapping merged
PRs. Verified **224 native Check Runs** (150 formal gates + 74
separately labeled no-reply diagnostics), pinned to the pre-exemption
checker commit `b53d126ac` and each experiment's head. The historical
counts describe that policy. Formal results: **108 success, 42
failure**; new 50: **33 success, 17 failure**. [Complete results,
snapshot hashes, evidence and
limitations](https://github.com/kangbintNV/flashinfer/blob/codex/bot-run-no-experimental-20261126/results/README.md)
·
[CSV](https://github.com/kangbintNV/flashinfer/blob/codex/bot-run-no-experimental-20261126/results/results.csv).
- Assistant static adjudication: **106 correct allows, 37 correct
blocks, 0 confirmed false allows, 1 false block, 6 pending**. This is
not independent maintainer ground truth. Classification diagnostics have
**13 unknown** (10 reply-shortcut diagnostics, 3 formal no-reply
failures), **one CPU/GPU disagreement**, and **9 static-review pending
cases**. Unknowns are not counted as CPU. Default analysis retried once
with minimal in 21 cases; 8 recovered. Original review labels and the
two explained review corrections are retained.
- Reproduction evidence is preserved for **#8932's false block**: both
attempts requested absent historical `scripts/infra/` paths, so a CPU
lazy-export/packaging refactor failed closed before classification. Nine
unknowns failed requested-file validation and four failed GPU-evidence
validation. These historical replay inputs combine fixed current CI
context with old source trees; their observed failure rate must not be
presented as a current-main failure rate. This experiment did not modify
the checker after pinning it to address these remaining issues.
- **#5658** now has a GPU-required diagnostic instead of CPU-only; its
formal success is still required by the genuine historical-reply policy.
**#7077**, without a qualifying reply, is now GPU-required/failure
rather than directory-exempt. **#8036, #9679 and #8932** demonstrate
unknown + no reply -> failure. **#9693 and #8815** remain GPU-required
with no selected test target; **#6458** does not accept the public bot
reply as an internal response.
- Original actual source before/after trees, net patch edits, comments
and all **750 pinned checker-file copies** were audited. Eight legacy
cases retain documented differences between original branch-head and
landed blobs (21 files, identical net edits). Models and historical
source were never executed as GPU tests. No `/bot run` commands,
fabricated bot comments, repository-setting changes or merges were made.
Branch-protection enforcement and post-merge event delivery remain
unverified; the administrator activation step above is still required.
- CPU-only infra unittest discovery: **66 passed**, including **47 Bot
Run Request gate tests**.
- HTTP/path transport: **10 passed**; evidence-budget tests: **5
passed**.
- Changed-file pre-commit hooks passed, including Ruff checks and
formatting.
- Regression coverage includes one minimal retry, stopping after two
uncertain answers, reusing validated evidence only for an unchanged
context, missing patches as informational, budget-omitted filename
evidence, full-tree file requests, and rejection of symlink/submodule
targets.
- Review regressions cover immutable head/base reads (including A → B →
A), stale-snapshot retry, failed/expired evidence reads, internal versus
public reply namespaces, experimental GPU/CPU/unknown handling without a
directory exemption, and supplied-body evidence. A mutation restoring
mutable PR file reads was rejected by the regression. A live read-only
immutable comparison for original #9332 matched all 10 frozen filenames.
Comparisons exceeding GitHub's 300-file limit fail closed on the count
mismatch.
- Existing `test_ai_test_scope.py`: **30 passed, 1 pre-existing
failure**, reproduced before and after this follow-up.
`test_target_explanations_are_sanitized_but_commands_remain_copyable`
expects lowercase `flashinfer-bot`, while the sanitizer preserves
`FlashInfer-bot`. Its assertion and implementation were not changed.
- Unit-test HTTP calls are mocked. Live default/minimal model trials
were performed separately in the fork experiment; post-merge event
handling on the trusted default branch is not yet deployed. No GPU CI
requested: this PR changes CPU CI tooling and policy.

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): Not applicable: CPU-only infra tests are run by
`Bot Run Request Tests`.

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

Review dispositions:

- A [qualifying bot
reply](https://github.com/flashinfer-ai/flashinfer/pull/10020#discussion_r4705785188)
skips base SHA lookup. For source-dependent results, the [final base
check](https://github.com/flashinfer-ai/flashinfer/pull/10020#discussion_r4705785212)
runs immediately before the Check write. A mismatch completes a stale
result and retries once. A base read error completes a failure. The ref
read and Check write are separate API calls.

- Fixed [stale
snapshots](https://github.com/flashinfer-ai/flashinfer/pull/10020#discussion_r4690530975),
[post-start read
failures](https://github.com/flashinfer-ai/flashinfer/pull/10020#discussion_r4690530992),
[mutable file-list
reads](https://github.com/flashinfer-ai/flashinfer/pull/10020#discussion_r4705359774),
and [supplied-content evidence
labels](https://github.com/flashinfer-ai/flashinfer/pull/10020#discussion_r4705359782).
- Experimental containment: the gate exempts experimental-only changes.
Changes outside the experimental trees need diff evidence of isolation
to qualify, and mixed stable GPU changes require a bot response.
- [Internal/public reply
finding](https://github.com/flashinfer-ai/flashinfer/pull/10020#discussion_r4690530984):
the producer assumption does not match the current internal service. Its
`src/pytest_targets.py` advice uses `/bot run`, while the public
selector uses `@flashinfer-bot run` and the public workflow adds its own
marker. Verified the internal producer and a [real internal advice reply
on
#9307](https://github.com/flashinfer-ai/flashinfer/pull/9307#issuecomment-6785395947);
added regressions for both namespaces. Retained the public-response
discriminator.
- [Blanket filename-evidence
veto](https://github.com/flashinfer-ai/flashinfer/pull/10020#discussion_r4705359770):
not adopted because it conflicts with the explicitly approved generic
filename fallback and informational missing-patch policy. This is a
policy tradeoff, with no `AGENTS.md` special case. The model must still
return `unknown` when evidence is insufficient; `.py` or `tests/cpu/`
alone does not establish CPU-only behavior.



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a pull request check for `/bot run` requests. It evaluates GPU
impact and reports whether a bot response is needed, while allowing
eligible documentation-only or experimental changes to bypass the
request.
* Added targeted automated checks for changes to selected testing and
infrastructure areas.

* **Documentation**
* Added guidance on the new pull request check, its exemptions, and how
to configure it for branch protection.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [0554664](https://github.com/flashinfer-ai/flashinfer/commit/055466438c4608646fb6ef6c6bc7e710923f50ff)

- **作者**: kangbintNV
- **时间**: 2026-12-02T01:46:19Z
- **提交信息**: feat(ci): gate breaking API changes with maintainer exceptions (#10011)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add a trusted per-PR `API compatibility` merge gate: **BREAKING**
changes block merging, **LIKELY_BREAKING** changes warn, and clean PRs
stay silent. Python scans git objects without executing PR code.
Comparison targets come from the validated PR test merge, preventing
unrelated changes synchronized from main from being attributed to the
PR.

Publish a compact summary of changes with explanations inline.
Authorized non-author maintainers can accept intentional breaks for the
current revision with `@flashinfer-bot API BREAK expected, reason: ...`
(the reason-free command remains supported), or revoke acceptance.
Approval is revision-bound and cannot waive an incomplete scan.

**Validation summary**

| Tool behavior | Verified result | Examples |
| --- | --- | --- |
| Detect and block breaking API changes | Correctly identified **7
breaking-change PRs** in the 30-PR demo and **blocked merging** through
the required `API compatibility` gate. | [7 API
breaks](https://github.com/kangbintNV/flashinfer/pull/95#issuecomment-7167482640),
[4 API
breaks](https://github.com/kangbintNV/flashinfer/pull/100#issuecomment-7167499543)
|
| Warn without blocking | Correctly classified **9 PRs as
warning-only**; reported likely breaks while allowing the API gate to
pass. | [Warning example
1](https://github.com/kangbintNV/flashinfer/pull/96#issuecomment-7167491355),
[Warning example
2](https://github.com/kangbintNV/flashinfer/pull/99#issuecomment-7167500614)
|
| Keep compatible changes quiet | Correctly allowed **14 clean PRs** to
pass **without API summary or inline comments**. | [Clean example
1](https://github.com/kangbintNV/flashinfer/pull/103), [Clean example
2](https://github.com/kangbintNV/flashinfer/pull/104) |
| Deliver actionable reports | Published **16 summaries and 64 inline
comments**, including deleted-line and file-level anchors, with **zero
failed or unplaced comments**. | [Summary and line
comments](https://github.com/kangbintNV/flashinfer/pull/95), [File-level
comment](https://github.com/kangbintNV/flashinfer/pull/117#discussion_r4697670276)
|
| Keep explanations concise | A formatting preview reduced one inline
comment from **5,249 to 516 characters**; all **64 refreshed inline
comments** were below 1,000 characters. | [Compact
explanation](https://github.com/kangbintNV/flashinfer/pull/106#discussion_r4697796424),
[Compact signature
diff](https://github.com/kangbintNV/flashinfer/pull/109#discussion_r4697801510)
|
| Guard against regressions | **38 local tests passed**, covering API
classification, stale-base synchronization, report formatting, command
parsing, and maintainer permissions. | — |

## 🔍 Related Issues

Implements the per-PR API compatibility gate and incorporates the
baseline fix from #9338 for the misattribution in
[#9244](https://github.com/flashinfer-ai/flashinfer/pull/9244#issuecomment-6761627316).
All documentation reporter fixes are included here; #10023 is closed.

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
- [x] All 38 retained local regression tests pass.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: Python and workflow tooling only; no GPU suite is needed.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): none; local validation uses the retained
infrastructure test file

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

- Local validation: `python3 -m unittest discover -s scripts/infra/tests
-p 'test_check_pr_api_diff.py' -v` — **38 passed**. Coverage includes
stale-base synchronization, retained PR findings, compact reports,
command parsing, and maintainer permission filtering. Changed-file
pre-commit and YAML checks passed.
- Real-commit replay of the misattribution in #9244: stale event base
`47cef9f60` to head `926bd33d` produced one unrelated API warning;
aligned target `ccf0baaf` produced **zero**.
- Owner hints are read from target-side CODEOWNERS and filtered using
live permissions; only non-author human maintain/admin owners are
suggested. Hints never grant exception authorization.
- API and documentation scans, artifacts, and comments are separate. The
actual documentation-only artifact was replayed successfully, including
removal of the false missing-API warning.
- Privileged workflows take effect after merge to the default branch.
Requiring `API compatibility` is a separate repository setting.
Shared-head checks reduce but cannot eliminate GitHub's non-atomic
publication window; use a distinct head commit for each open PR.

AI assistance: implemented, reviewed, and validated with Codex.

### [1155ce1](https://github.com/flashinfer-ai/flashinfer/commit/1155ce17d274f1fce7b6000b9105476ac570af9b)

- **作者**: Adrian
- **时间**: 2026-12-02T01:45:58Z
- **提交信息**: ci: preserve Docker and nightly runner workflow identities (#10263)

<!-- .github/pull_request_template.md -->

## 📌 Description

After #10255, Docker builds and nightly GPU tests are defined in new
reusable workflow files. Runner groups that retain the original
`release-ci-docker.yml@refs/heads/main` and
`nightly-release.yml@refs/heads/main` entries cannot pick up those jobs.
They can remain queued even after GitHub-hosted authorization succeeds.

- Keep trusted authorization and Docker build jobs in
`release-ci-docker.yml`; move triggers, tag generation, and publication
into `release-ci-docker-dispatch.yml`.
- Keep trusted authorization and nightly GPU jobs in
`nightly-release.yml`; move scheduling, publishing, and wheel-build
calls into `nightly-release-dispatch.yml`.
- Pin both dispatchers' reusable calls to the job-owning workflows at
`@main`.
- Keep `release-build.yml` as the shared wheel builder. Update caller
references, trigger filters, identity checks, artifact-workflow tests,
and documentation.

The Docker and nightly test jobs retain their existing runner-group
allowlist entries and execution behavior.

## 🔍 Related Issues

Follow-up to #10255. Addresses queued [Release CI Docker run
46771275923](https://github.com/flashinfer-ai/flashinfer/actions/runs/46771275923).
The resulting refreshed CI image is also needed to unblock the
dependency-related collection failures in #10245.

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

Suggested CI test targets:
`tests/cpu/infra/test_release_runner_admission.py
tests/cpu/infra/test_jit_cache_release.py`.

Local validation:

- `python -m pytest --confcutdir=tests/cpu -q
tests/cpu/infra/test_release_runner_admission.py
tests/cpu/infra/test_jit_cache_release.py`: **51 passed**.
- Changed-file pre-commit checks and diff whitespace checks passed.
- Parsed YAML comparisons confirm that the relocated Docker/nightly
workers preserve their inputs, authorization, runner labels, build/test
matrices, steps, and artifacts; dispatcher changes are limited to
workflow paths. The wheel-builder and release-dispatcher behavior is
unchanged.

The Docker builds and GPU jobs themselves have not been run locally.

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

### One-time migration and execution after merge

The new dispatchers pin `release-ci-docker.yml@main` and
`nightly-release.yml@main`. Before this PR merges, those paths on `main`
are the old dispatchers and do not support `workflow_call`; a pre-merge
run may therefore report a workflow validation error. Local admission
tests validate the new layout without using self-hosted runners.

Merging this PR installs both reusable workflows. The main push triggers
the new Docker dispatcher through its workflow-file path filters. Its
self-hosted jobs use the existing
`release-ci-docker.yml@refs/heads/main` identity, then build/test the
images, publish the architecture tags/manifests, and create the usual
`ci/docker-tags.yml` update PR. After that tag update merges, rerun the
affected CI checks.

Nightly Release uses the new dispatcher on its next scheduled or manual
run. Its wheel build still calls `release-build.yml@main`, and its GPU
tests call the existing allowlisted
`nightly-release.yml@refs/heads/main` identity. Scheduling, concurrency,
artifacts, and publishing behavior are preserved. Existing runs retain
their original workflow definitions; blocked legacy nightly runs may
need cancellation if they occupy the shared nightly concurrency group.

The AOT seed and manual qualification workflows retain their separate
allowlist requirements.

AI assistance used for implementation and validation.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Nightly releases are now built and tested automatically. Successful
builds publish release packages and update the package index; releases
with failed or skipped tests are marked as untested.
* **Chores**
* Reorganized Docker image release automation. Images are built and
tested across configured CUDA versions and supported processor
architectures, with eligible images published and tags updated through a
pull request.
* **Documentation**
* Updated CI guidance to reflect the revised release workflow structure.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4868
- **最后更新**: 2026-12-03T00:58:37Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: William Lin

## AI分析总结

## 提交分析总结

### 1. 主要更新类型
**重构（Refactor）**——将 `fastvideo.eval` 模块抽取为独立的 `fastvideo-eval` 仓库，属于模块解耦与仓库拆分。

### 2. 关键变更点及与项目方向的关系
- **模块拆分**：将评估（evaluation）相关代码从 FastVideo 主仓库中剥离，形成独立的 `fastvideo-eval` 仓库。这与 README 中提到的生态布局（Dreamverse Harness、Uniserve 等独立项目）保持一致。
- **职责聚焦**：主仓库更专注于视频生成核心能力（推理、训练、蒸馏等），评估功能作为独立组件维护，降低了主仓库的复杂度。
- **与生态链接方式的呼应**：README 中已展示多个并行子项目（Uniserve、Dreamverse Harness），此次拆分延续了"核心引擎 + 专用工具"的微服务化/模块化策略。

### 3. 对项目的影响和潜在意义
- **主仓库更轻量**：用户只需安装 FastVideo 核心功能，无需携带评估代码，减小依赖和维护负担。
- **独立演进能力**：`fastvideo-eval` 可以独立发版、独立迭代，评估指标和 benchmark 更新不必等待主仓库发布周期。
- **降低协作门槛**：贡献评估相关代码的开发者可以在独立仓库中工作，减少与核心开发的冲突。
- **潜在兼容性风险**：主仓库中原本依赖 `fastvideo.eval` 的示例、文档或 CI 流程可能需要迁移调整。

### 4. 值得关注的技术点
- **Python 包拆分策略**：如何在 `pyproject.toml`/`setup.py` 中处理模块删除后的依赖声明，是否需要在主包中提供可选依赖或兼容 shim。
- **命名规范**：新仓库采用连字符命名 `fastvideo-eval`，需关注其 Python 导入名（可能是 `fastvideo_eval`）与主包 `fastvideo` 的命名空间冲突问题。
- **CI/CD 与文档链接**：README、文档站（haoailab.com/FastVideo）中的评估相关链接是否同步更新。

### 5. 对项目发展的整体影响
结合 README 所示的项目定位——FastVideo 作为 hao-ai-lab 的高速视频生成开源框架——此次拆分体现了项目从"单体大仓库"向"模块化开源生态"演进的战略方向。通过将评估能力独立出去，主仓库可以更敏捷地聚焦于核心性能优化和新模型支持，同时为社区提供更清晰的贡献路径。这种拆分也与已有的 Uniserve（服务化）和 Dreamverse Harness（工具链）形成了互补，逐步构建起完整的视频生成工具链矩阵。建议关注后续是否会有更多模块（如训练、蒸馏）被拆分，以验证这一架构演进方向的一致性。

## 详细提交记录

### [da7e573](https://github.com/hao-ai-lab/FastVideo/commit/da7e57344e8f2edc9f112c7c74ea7c89a3f674ec)

- **作者**: William Lin
- **时间**: 2026-12-02T19:08:27Z
- **提交信息**: [refactor] Extract fastvideo.eval into standalone fastvideo-eval repository (#2133)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 34998
- **最后更新**: 2026-12-03T00:07:44Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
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


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13461
- **最后更新**: 2026-12-02T20:21:13Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39311
- **最后更新**: 2026-12-03T01:18:11Z

## 提交统计

- **昨日提交总数**: 125
- **提交者数量**: 74
- **主要提交者**: Xiaoyu Zhang, Zaili Wang, Yu-Yun Chang

## AI分析总结

# SGLang 昨日提交合并分析

昨日仓库共 125 个提交，覆盖性能优化、Bug 修复、功能新增与 CI/文档四类更新，整体呈现高频迭代态势。

## 主要更新与关键变更

- **PD 分离与分布式 KV 传输**：多条提交优化 KV 传输调度与分片，Mooncake 外部链接器支持 KV 分片与 prefill context parallel，强化高吞吐分布式能力。
- **投机解码与调度**：重构采样屏障绑定、支持自定义 logit 处理器的 overlap 调度、DFLASH/MTP verify 多次优化，持续压低延迟。
- **多硬件生态扩张**：AMD/ROCm 约 15 条（Triton 3.9 兼容、gfx950/gfx1250 内核调优、DSA 行切分、SWA 回放、FP4 indexer）；Intel XPU（FP8 MoE、DiffusionGemma）；Ascend NPU（INT8/FP8 KPool、专家融合跨 A2A 后端、HiCache L2 host offload、教程文档）；NVIDIA SM120 MXFP8；摩尔线程 MUSA。
- **外存与缓存层级**：prefix cache 跳过重写、hicache cgroup 回退、AMD HiCache MLA 传输、HND KV 布局进入 MHA 写入器与 HiCache、weight_cache 守护进程修复。
- **量化推理**：Marlin W8A16 服务 FP8 MoE experts、FP8 量化原生 PyTorch 默认值、JIT 分组量化移植 ROCm。
- **新模型与 API**：Kimi-K3、Gemma4、Step5、Cohere 兼容 /v2/embed、logprobs 原生支持。
- **多模态与扩散模型**：Pixtral 注意力修复、FLUX.3 LoRA、pi05、MAGI checkpoint 校验；NVENC 硬编码扩展至 Wan2.1、LTX-2、SANA-WM、MiniMax-H3。
- **结构化输出与热路径**：避免 constrained decoding 回滚拷贝、CPU grammar mask 加速、logits scale=1.0 短路、megakernel 绑定验证 lm_head。
- **构建与稳定性**：cu134/torch 2.15.0 轮子构建、scheduler crash 修复、rust-server 多项修复（特殊 token、custom_params、flat prompt logprobs）。

## 技术关注点

- **custom-ar-v2 在 CUDA graph capture 期间构建通信器**：CUDA Graph 与 NCCL 初始化时序的经典问题。
- **GDN verify snapshots 在 AMD monokernel 下的保留**：图解码与硬件内核耦合的典型难点。
- **跨 A2A 后端的专家融合**：需保证不同 All-to-All 实现下语义一致。
- **HND KV 布局适配**：与 NHD 访存局部性差异显著，写入器与缓存层需分别适配，收益依赖 kernel 配合。
- **deterministic 下禁用 mixed chunked prefill**：性能与确定性的权衡。
- **Dynamo KV 事件保留调用方命名空间**：torch.compile 缓存隔离的重要修复。

## 项目影响

这批提交体现了四条主线：**性能压榨**（投机解码、调度与内核微优化）直接降低 TTFT、提升吞吐，巩固性能领先地位；**硬件多元化**（AMD/Intel/NPU/NVIDIA/MUSA 五线并进）使项目走向通用推理框架；**缓存层级精细化**（Mooncake/HiCache/HND 布局）支撑更长上下文与更大规模部署；**生态兼容扩展**（新模型、embedding API、扩散视频加速）推动其向全栈推理服务平台演进。同时，确定性修复与采样 verify 重构提升了结果可复现性，稳定性修复增强了生产可靠性；NPU 功能与文档同步落地降低了新硬件用户门槛。整体上，SGLang 正稳步迈向跨硬件、跨模态的统一快速推理底座，但维护复杂度也随之上升，值得社区持续关注。

## 详细提交记录

### [daba845](https://github.com/sgl-project/sglang/commit/daba845f5eafc87cba42ed19957e35476af5a5d8)

- **作者**: Yuwei An
- **时间**: 2026-12-02T23:54:22Z
- **提交信息**: [Feat] kernel_plugins: K3.1 verify lm_head through the megakernel binding (#53970)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [3e4108b](https://github.com/sgl-project/sglang/commit/3e4108b5061f0643fbba27d43497a61982b44e42)

- **作者**: Brendan Duke
- **时间**: 2026-12-02T23:42:46Z
- **提交信息**: [Perf] constrained: Avoid rollback copies and traversal GC cycles (#53920)

### [61c683e](https://github.com/sgl-project/sglang/commit/61c683ec38bb4ccc0d8ebf13feb988cb6cfe6346)

- **作者**: mmdbhs
- **时间**: 2026-12-02T23:30:53Z
- **提交信息**: [Fix] encoder: Prevent scheduler crash on Encoder failure (#47243)

Co-authored-by: Zheng Wengang <zwg0606@gmail.com>

### [f1a88c2](https://github.com/sgl-project/sglang/commit/f1a88c20f66676258ff728c0163136cce6e183da)

- **作者**: Moersity
- **时间**: 2026-12-02T23:28:22Z
- **提交信息**: [Fix] encoder: Drain blocking transfers during event-loop shutdown (#51776)

Signed-off-by: Moersity <17212638+Moersity@users.noreply.github.com>
Co-authored-by: Zheng Wengang <zwg0606@gmail.com>

### [114e74f](https://github.com/sgl-project/sglang/commit/114e74f74cd8df3c4e6547f74fca93b356a7bec9)

- **作者**: BanszNeo
- **时间**: 2026-12-02T23:23:02Z
- **提交信息**: [Fix] pixtral: Keep images in one vision batch from attending to each other (#53127)

### [17c88d2](https://github.com/sgl-project/sglang/commit/17c88d2f868c0e2304b52610815c36401191dce5)

- **作者**: em-dreyer
- **时间**: 2026-12-02T22:41:24Z
- **提交信息**: [CI] sgl-deep-gemm: Build and publish only cu134 wheels against torch 2.15.0 (#50381)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>

### [e47df14](https://github.com/sgl-project/sglang/commit/e47df1444c352a747f2d263fbe52dbbbd639228c)

- **作者**: Archer
- **时间**: 2026-12-02T21:51:50Z
- **提交信息**: [Fix] multimodal: Restrict local media reads with a path allowlist (#45558)

Signed-off-by: Archer <42709353+hsthanb4@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [ccb96bc](https://github.com/sgl-project/sglang/commit/ccb96bced09a65ef1668f9b6daaf78997322c23f)

- **作者**: metamergebot
- **时间**: 2026-12-02T21:48:04Z
- **提交信息**: [Perf] [PD] decode: keep tiny per-step H2D copies off the copy engine during host-receive load back (#54415)

Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>

### [229769d](https://github.com/sgl-project/sglang/commit/229769d248656d854635ea44c7199a7fafa72817)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-02T21:10:25Z
- **提交信息**: [Refactor] speculative: Bind the sampling barrier on the target worker once (#54800)

### [fc8b871](https://github.com/sgl-project/sglang/commit/fc8b871f9dcc4afab08b7aa9eabd03c2a636530a)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-02T20:38:36Z
- **提交信息**: [Fix] [AMD] distributed: Reuse TP communicators for full-width DCP (#51894)

Co-authored-by: Kevin Mi <mikevin920@yahoo.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [36bc829](https://github.com/sgl-project/sglang/commit/36bc82974d9e0352b4165930c887fc266dbccdf4)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-02T20:33:11Z
- **提交信息**: [Perf] pd: Queue a parked request's last KV send when decode's transfer info arrives (#54294)

### [7d8943d](https://github.com/sgl-project/sglang/commit/7d8943def822f1e714cb74f37baa22449ce0ed01)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-02T20:19:13Z
- **提交信息**: [Perf] speculative: Keep overlap scheduling for custom logit processors at verify (#52497)

### [1cc128b](https://github.com/sgl-project/sglang/commit/1cc128b59b810b087646adb61402af748927200e)

- **作者**: metamergebot
- **时间**: 2026-12-02T18:46:12Z
- **提交信息**: [Perf] mem_cache: Skip the prefix rewrite for requests that already hold their req_to_token row (#54515)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>

### [83fd94e](https://github.com/sgl-project/sglang/commit/83fd94e404e9ef982cb365eabf39746da8608fcf)

- **作者**: Weiliang Liu
- **时间**: 2026-12-02T17:57:09Z
- **提交信息**: [Perf] scheduler: Send the last decode output before the prefix-cache insert (#50051)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3a43cd6](https://github.com/sgl-project/sglang/commit/3a43cd6de18a72a6a46bd8672e817c2983fef52c)

- **作者**: Ruilin Gao
- **时间**: 2026-12-02T16:47:29Z
- **提交信息**: [Fix] diffusion/flux3: Load diffusers-format FLUX.3 LoRAs (#52162)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [968a820](https://github.com/sgl-project/sglang/commit/968a82035c5838962187834d7199a91229026c4d)

- **作者**: Richard Wang
- **时间**: 2026-12-02T16:46:52Z
- **提交信息**: [Fix] diffusion/pi05: Validate dtype early and align core precision (#52942)

Co-authored-by: Mick <mickjagger19@icloud.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [373dbd5](https://github.com/sgl-project/sglang/commit/373dbd50c1e1c5ff4f6d6ec314fff952a24b189e)

- **作者**: Mick
- **时间**: 2026-12-02T16:46:00Z
- **提交信息**: [Feat] srt: Run a model's layer stack over one cache-free prefill (#53168)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f676474](https://github.com/sgl-project/sglang/commit/f6764745fe30ae537423ced6ec21e0ebbbfbd0de)

- **作者**: Mick
- **时间**: 2026-12-02T16:43:47Z
- **提交信息**: [Fix] diffusion/MAGI: Serve requests on a pipeline without guidance (#54461)

Co-authored-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [783cfca](https://github.com/sgl-project/sglang/commit/783cfca99e62c53e69288344f05d304252c8e7c9)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-02T16:01:51Z
- **提交信息**: [Fix] hf_transformers: Restore the tokenizer normalizer a v5 class rebuilds away (#53496)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [063b1e1](https://github.com/sgl-project/sglang/commit/063b1e1688358d467db17f20170ba4f0dd9c299b)

- **作者**: DarkSharpness
- **时间**: 2026-12-02T14:09:00Z
- **提交信息**: [Refactor] JIT: Share quant helpers, drop dead code, specialize JIT modules and move host checks to TensorMatcher (#50828)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [aa74258](https://github.com/sgl-project/sglang/commit/aa74258673b1c971b9dce4ab02a731d19ec12069)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-02T13:50:20Z
- **提交信息**: [Fix] dflash: Fix sparse verify after the SamplingPipeline bind_verify rename (#54714)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [49c9d75](https://github.com/sgl-project/sglang/commit/49c9d75462ff8b7192c20f117bbd861d4dffd3ad)

- **作者**: Shuwen Wang
- **时间**: 2026-12-02T13:04:34Z
- **提交信息**: [Fix] rust_extensions: Bound the Rust toolchain query so a stuck rustup cannot hang startup (#53996)

### [6a7eb7f](https://github.com/sgl-project/sglang/commit/6a7eb7f2b66b1c2f2b0082826de2f3020176acbd)

- **作者**: shyeh25
- **时间**: 2026-12-02T12:01:21Z
- **提交信息**: [Perf] DFLASH: Verify top-k sampled batches on the all-gathered top-k support (opt-in) (#50244)

Co-authored-by: Nitin Sai Bommi <nbommi@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>

### [b34102c](https://github.com/sgl-project/sglang/commit/b34102c60136646aeac08d95d5dd6c8e80aae613)

- **作者**: Cheng Wan
- **时间**: 2026-12-02T12:00:18Z
- **提交信息**: [Fix] cuda-graph: Preserve request IDs in prefill replay (#54636)

### [916766b](https://github.com/sgl-project/sglang/commit/916766ba069dc6b3a75277bd06b0c7094551ff8b)

- **作者**: Lee Nau
- **时间**: 2026-12-02T11:59:43Z
- **提交信息**: [Fix] flashinfer-autotune: Stop discarding the autotune cache when per-rank caches differ (#54439)

Co-authored-by: summer <128961079+zhang-keliang@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e1cc5e6](https://github.com/sgl-project/sglang/commit/e1cc5e60e89d5752ab53bea8d11d61e654099943)

- **作者**: Lee Nau
- **时间**: 2026-12-02T11:58:18Z
- **提交信息**: [Fix] tests: Read the Qwen parity dataset rows from a downloaded shard (#54453)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c876f69](https://github.com/sgl-project/sglang/commit/c876f6937ab2af7a523b92ee800843ed47c3e617)

- **作者**: Xinyi Song
- **时间**: 2026-12-02T11:34:50Z
- **提交信息**: [Fix] [AMD] kda: Use a plain step loop in the fused verify kernel on ROCm (#52749)

Co-authored-by: YC Yen-Ching Tseng <yctseng@amd.com>

### [ddaa541](https://github.com/sgl-project/sglang/commit/ddaa5411a45fa2a4d7a8b35fbd10ba8c027a5fc5)

- **作者**: YC Yen-Ching Tseng
- **时间**: 2026-12-02T11:33:17Z
- **提交信息**: [Fix] [AMD] mxfp4_quant_rows: Make the scale column offset rank-1 for Triton 3.9 (#50949)

### [25d3a62](https://github.com/sgl-project/sglang/commit/25d3a62f418f6abc8f273a74ec864cd7e4f4e319)

- **作者**: YC Yen-Ching Tseng
- **时间**: 2026-12-02T11:32:20Z
- **提交信息**: [Fix] [AMD] gluon: Use shared_memory_descriptor.reinterpret for Triton 3.9 (#50950)

### [ac20f5c](https://github.com/sgl-project/sglang/commit/ac20f5cb2ccf5c9f1c3601a7cd11161692505402)

- **作者**: Jacob0226
- **时间**: 2026-12-02T11:31:01Z
- **提交信息**: [Perf] [AMD] GLM-5.3-Flash: Faster DSA k-pool indexer in MTP verify on gfx950 (#51127)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [4a8b95f](https://github.com/sgl-project/sglang/commit/4a8b95f7708106d12bdd40220a6d1f9d16d8c218)

- **作者**: Jacob0226
- **时间**: 2026-12-02T11:29:31Z
- **提交信息**: [Fix] [AMD] GLM-5.3-Flash: Let breakable prefill graphs replay cached-prefix extends (#48875)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [eb90355](https://github.com/sgl-project/sglang/commit/eb903550708df8dcf675fbe7da56213521c88040)

- **作者**: Jacob0226
- **时间**: 2026-12-02T11:28:16Z
- **提交信息**: [Perf] [AMD] dsa: Merge indexer wk and weights_proj (#34394)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Thomas Wang <thomawan@amd.com>
Co-authored-by: CHANG <jacchang@crsuse2-slog-005.us-east2-a.compute.internal>

### [e19bb03](https://github.com/sgl-project/sglang/commit/e19bb0346f3c37282846e10df6ab5ca883b45102)

- **作者**: garry569
- **时间**: 2026-12-02T11:17:58Z
- **提交信息**: [Fix] pd: Agree on requested abort vs error across PP and attention CP ranks (#51720)

Co-authored-by: garry569 <324435785+garry569@users.noreply.github.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [fb3c2f2](https://github.com/sgl-project/sglang/commit/fb3c2f277b389a9b077080fbf0d73316a2d5f398)

- **作者**: hanwlax
- **时间**: 2026-12-02T10:48:11Z
- **提交信息**: [Fix] hf_transformers: Atomically publish cached dynamic module files (#52758)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [842ce27](https://github.com/sgl-project/sglang/commit/842ce27fccb5a296462ea225cf1ce8ce82e6c4d3)

- **作者**: Aditya Suresh
- **时间**: 2026-12-02T10:47:15Z
- **提交信息**: [Perf] [NVIDIA] fp8: Add Triton block-fp8 GEMM configs for RTX PRO 6000 Server Edition (#50352)

### [675a5d9](https://github.com/sgl-project/sglang/commit/675a5d927b87d191aeaaf339b77a3dc351ddbcf6)

- **作者**: Shuwen Wang
- **时间**: 2026-12-02T10:35:04Z
- **提交信息**: [Fix] mem_cache: Lease the trailing windows of the cross-rank agreed restore prefix (#53995)

### [9faead3](https://github.com/sgl-project/sglang/commit/9faead370bf336a170a6b6c1e87d61b2c795aa5d)

- **作者**: Kevin Mi
- **时间**: 2026-12-02T09:57:14Z
- **提交信息**: [Fix] [AMD] hicache: Bound hipHostMalloc host pools by the free GTT (#54612)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [80cd98f](https://github.com/sgl-project/sglang/commit/80cd98f56c750cad53a4235bf4bb30bf326db36c)

- **作者**: Shengbo Teng
- **时间**: 2026-12-02T09:22:13Z
- **提交信息**: [Fix] connector: Handle paginated S3 object listings (#53035)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [31c7474](https://github.com/sgl-project/sglang/commit/31c7474f0af9ab60d5dade864df286315187c229)

- **作者**: Zhang, Jiejing
- **时间**: 2026-12-02T09:10:59Z
- **提交信息**: [Doc] [AMD] GLM-5.2: Restore the MI355X MXFP4 Gluon recipe (#54619)

### [00112d6](https://github.com/sgl-project/sglang/commit/00112d6981e1494a7256324de789ad630c23eb04)

- **作者**: jacky.cheng
- **时间**: 2026-12-02T08:59:24Z
- **提交信息**: [Perf] [AMD] flux2.dev: Exchange K/V over device IPC instead of two NCCL all-gathers in 2-rank K/V-gather SP (#50910)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [0315cb6](https://github.com/sgl-project/sglang/commit/0315cb687687e64778124cbb79d2efd2af822d8f)

- **作者**: pllimax
- **时间**: 2026-12-02T08:59:20Z
- **提交信息**: [Test] [NPU] glm5_3: Fail fast on a stuck PD warmup in the DCP case (#54356)

### [c8463d6](https://github.com/sgl-project/sglang/commit/c8463d645e9239a669d216ab30ea3f0640a8f36b)

- **作者**: jacky.cheng
- **时间**: 2026-12-02T08:47:56Z
- **提交信息**: [Perf] [AMD] diffusion: Tune the gfx1250 TDM GEMM tile and write FLUX.2 attention straight into the output projection's input (#51469)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [39013d2](https://github.com/sgl-project/sglang/commit/39013d21c8f8df70105bd09e952e322758fe9eef)

- **作者**: lixiufei-leo
- **时间**: 2026-12-02T08:43:44Z
- **提交信息**: [Perf] [AMD] kimi-k3: Walk the attention-residual bank in 2-row tiles on gfx950 (#53267)

Co-authored-by: lixiufei-leo <294029388+lixiufei-leo@users.noreply.github.com>
Co-authored-by: Saros <saros@noreply.invalid>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [1473692](https://github.com/sgl-project/sglang/commit/1473692910e5b013361afcc13342f16652284fc7)

- **作者**: kk
- **时间**: 2026-12-02T08:42:52Z
- **提交信息**: [Perf] [AMD] dsv41: OPUS MXFP4 MQA logits for the low-ratio prefill indexer (#52769)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [578985b](https://github.com/sgl-project/sglang/commit/578985b49023ec5e252f87f72138df816ab6d8d1)

- **作者**: kk
- **时间**: 2026-12-02T08:38:40Z
- **提交信息**: [Perf] [AMD] dsv41: Gather routed MXFP8 rows for the DP MoE (5/5) (#51269)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [d0dc5dd](https://github.com/sgl-project/sglang/commit/d0dc5dd17e24f42ea0b0b0136be3e4deaf3b6700)

- **作者**: kk
- **时间**: 2026-12-02T08:35:57Z
- **提交信息**: [Perf] [AMD] scheduler: DP prefill coalescer mode for the prefill delayer (1/5) (#51265)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [f040735](https://github.com/sgl-project/sglang/commit/f0407357e7f5160febf57f905d7361bf9f7a953d)

- **作者**: ori
- **时间**: 2026-12-02T08:27:53Z
- **提交信息**: [Feat] [MUSA] docker: Upgrade to Python 3.12 and torch 2.13 (#50275)

Co-authored-by: zhiguo.qin <zhiguo.qin@mthreads.com>
Co-authored-by: Haozon <Haozon@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Kimi <noreply@moonshot.cn>

### [8bc0dad](https://github.com/sgl-project/sglang/commit/8bc0dad000ef860caaf7c8b47786c28cbccd9357)

- **作者**: Shunkangz
- **时间**: 2026-12-02T08:15:32Z
- **提交信息**: [Feat] CI: Add weight cache daemon rerun group (#54614)

### [8f51a55](https://github.com/sgl-project/sglang/commit/8f51a5584d3424c36953045c62aa34b048d1b76a)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-02T08:04:49Z
- **提交信息**: [Perf] constrained: Speed up CPU grammar mask construction (#53389)

### [835d417](https://github.com/sgl-project/sglang/commit/835d4173a123fba065c872c1eddcc86a86d2cd7e)

- **作者**: em-dreyer
- **时间**: 2026-12-02T08:03:20Z
- **提交信息**: [CI] whl-release: Build sgl-flash-mla only as cu134 wheels against torch 2.15.0 (#50383)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>

### [7d8bf54](https://github.com/sgl-project/sglang/commit/7d8bf54963d8381c1e3ecbe67db42f7635760eb6)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-02T08:02:37Z
- **提交信息**: [Fix] hicache: Fall back to host memory when the cgroup is above the namespace root (#54386)

### [75b5144](https://github.com/sgl-project/sglang/commit/75b5144d5786caea38da4dd38780c9bb11126ce1)

- **作者**: Shuwen Wang
- **时间**: 2026-12-02T07:52:36Z
- **提交信息**: [Fix] cookbook: Synchronize the generated model index (#54629)

### [fde3f44](https://github.com/sgl-project/sglang/commit/fde3f44e61242d5aeb03ffe574e25efe496dd57e)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-02T07:52:20Z
- **提交信息**: [CI] sgl-fa3: Build and publish cu134 wheels against torch 2.15.0 (#54598)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f3b82a0](https://github.com/sgl-project/sglang/commit/f3b82a0490d8a10a625e9cf6b01c99ebad8c9006)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-02T07:42:26Z
- **提交信息**: [Fix] disaggregation: Under PP, wait for the chunk's forward before sending an intermediate prefill chunk (#54238)

### [fe3a678](https://github.com/sgl-project/sglang/commit/fe3a6783033dc51eda59a6e62dd64e353b0b0a06)

- **作者**: qyb233
- **时间**: 2026-12-02T07:35:59Z
- **提交信息**: [Perf] [NPU] qsa: Shard prefill Indexer and Sparse Attention across TP (#52834)

### [d4addf3](https://github.com/sgl-project/sglang/commit/d4addf3bd58ad3b05cdfe3d095e1b7340a7bf561)

- **作者**: em-dreyer
- **时间**: 2026-12-02T07:31:18Z
- **提交信息**: [CI] sgl-deep-ep: Build and publish only cu134 wheels against torch 2.15.0 (#50382)

### [e8c6fe2](https://github.com/sgl-project/sglang/commit/e8c6fe2738b3fc5e6f5c6944d34f64394c1cc743)

- **作者**: selene
- **时间**: 2026-12-02T07:24:13Z
- **提交信息**: [Doc] [Ascend] deepseek-v4_1: Add Ascend NPU deployment instructions (#50985)

### [4f3517e](https://github.com/sgl-project/sglang/commit/4f3517e87a80ed72a63333a584f1e98ffaa50766)

- **作者**: Shuwen Wang
- **时间**: 2026-12-02T07:18:03Z
- **提交信息**: [Fix] hicache: Fix Mooncake startup in pipeline parallel test (#54603)

### [6985110](https://github.com/sgl-project/sglang/commit/6985110496c23b7c2b4309596ec272ae40443e8a)

- **作者**: Kevin Mi
- **时间**: 2026-12-02T07:10:18Z
- **提交信息**: [CI] permissions: Remove CI cooldown for zx3xyy (#54616)

### [9eb77a1](https://github.com/sgl-project/sglang/commit/9eb77a18aa6116de1ecef522a5209317581d892f)

- **作者**: Kaixi
- **时间**: 2026-12-02T07:06:39Z
- **提交信息**: [Fix] gc: Don't walk the heap in the long-GC warning callback (#51272)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [1351a7d](https://github.com/sgl-project/sglang/commit/1351a7dd2ad974026e7670c80bedc1d2d40356f4)

- **作者**: Shuwen Wang
- **时间**: 2026-12-02T07:05:04Z
- **提交信息**: [Feat] mem_cache: Support KV cache sharding and prefill CP with the Mooncake external linker (#53588)

Co-authored-by: zhongyu <51020465+Denji-kk@users.noreply.github.com>
Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>

### [dd78cb2](https://github.com/sgl-project/sglang/commit/dd78cb222d12ab5e62bc5bf19769662777967dff)

- **作者**: zanes-ops
- **时间**: 2026-12-02T06:53:47Z
- **提交信息**: [Fix] weight_cache: Destroy the daemon's NCCL communicators before serving (#52076)

### [f7b4454](https://github.com/sgl-project/sglang/commit/f7b44543ffe83f28f8a6b21ea1fd4c9c8f1a6730)

- **作者**: Bowen Wang
- **时间**: 2026-12-02T06:53:16Z
- **提交信息**: [Fix] mistral_eagle: Use mm_input_embeds in the draft's prefill for multimodal requests (#49680)

### [20e833d](https://github.com/sgl-project/sglang/commit/20e833dba509e1eaea5399070759beb4fe07c492)

- **作者**: qiuhongchen
- **时间**: 2026-12-02T06:52:25Z
- **提交信息**: [Feat] [NPU] C8-quant: Support INT8 and FP8 KPool index cache + hicache (#53662)

Signed-off-by: IceShip <chenqiuhong45@gmail.com>
Co-authored-by: huangzhenyu <q_m_p@qq.com>

### [4d3246f](https://github.com/sgl-project/sglang/commit/4d3246fe58053c399801e6555e071ab7f7b39b2e)

- **作者**: shun8686
- **时间**: 2026-12-02T06:50:08Z
- **提交信息**: [CI] NPU: Drop unused base-a CPU coverage job (#54590)

### [bfe0d58](https://github.com/sgl-project/sglang/commit/bfe0d585fde0f54a874ae3fd19e13810777e52d2)

- **作者**: xdtbynd
- **时间**: 2026-12-02T06:43:00Z
- **提交信息**: [Test] [Ascend] unit/npu: Align NPU unit tests with test conventions (#54365)

### [5c165be](https://github.com/sgl-project/sglang/commit/5c165be56fb75343179962ea340c565e724cd58f)

- **作者**: metamergebot
- **时间**: 2026-12-02T06:36:13Z
- **提交信息**: [Feat] marlin: Serve block-quantized FP8 MoE experts as W8A16 on Marlin (#54510)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: chriswxho <chriswxho@users.noreply.github.com>

### [584332d](https://github.com/sgl-project/sglang/commit/584332d9cd00917d4527c82144501dd083e893bb)

- **作者**: sglang-bot
- **时间**: 2026-12-02T06:33:13Z
- **提交信息**: [Chore] release: Bump sgl-kernel version to 0.4.12 (#54611)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [950dcb1](https://github.com/sgl-project/sglang/commit/950dcb173b9faa318783bcc3aa7484a72675ee09)

- **作者**: em-dreyer
- **时间**: 2026-12-02T06:31:50Z
- **提交信息**: [CI] sglang-kernel: Build and publish only cu134 wheels against torch 2.15.0 (#50380)

Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>

### [845bd25](https://github.com/sgl-project/sglang/commit/845bd25d3b827c5544ccd3ae716f3e812a4d18af)

- **作者**: metamergebot
- **时间**: 2026-12-02T06:31:02Z
- **提交信息**: [Fix] rust-server: Drop a custom_params the request log emptied (#54390)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [d25a241](https://github.com/sgl-project/sglang/commit/d25a2418524ea70430189b564331e0468329f07a)

- **作者**: metamergebot
- **时间**: 2026-12-02T06:30:33Z
- **提交信息**: [Feat] rust-server: Serve flat prompt and output top logprobs, and input candidate weights, on native /generate (#54278)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [74da66f](https://github.com/sgl-project/sglang/commit/74da66f54f0b70db07cd1e05e12bc71efa31d6cc)

- **作者**: metamergebot
- **时间**: 2026-12-02T06:30:16Z
- **提交信息**: [Perf] mem_cache: Compile the SWA page-free kernel at allocator init instead of on the first serving-time free (#54270)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: hl475 <hl475@users.noreply.github.com>

### [3e0df54](https://github.com/sgl-project/sglang/commit/3e0df54d9b1a6be2b78243ebde149bfefb872efd)

- **作者**: metamergebot
- **时间**: 2026-12-02T06:29:53Z
- **提交信息**: [Feat] v1/loads: Report the engine process start time (#54235)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: CuiCoco <CuiCoco@users.noreply.github.com>

### [5fb6246](https://github.com/sgl-project/sglang/commit/5fb6246a2088fcffe5fde353efc7dd6f4e6caba5)

- **作者**: llying-001
- **时间**: 2026-12-02T06:26:33Z
- **提交信息**: [Perf] [AMD] hicache: Default the all-layer MLA transfer ops to the MLA block quota (#48042)

Signed-off-by: liyingli <liyingli@amd.com>
Signed-off-by: llying-001 <llying-001@users.noreply.github.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: llying-001 <llying-001@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Bingxu Chen <bingxche@amd.com>
Co-authored-by: Zhiqiang Xie <zqx@meta.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [ebd73a9](https://github.com/sgl-project/sglang/commit/ebd73a965be0744817be8df2f904aeeaeb3bf483)

- **作者**: Junlin Wu
- **时间**: 2026-12-02T06:23:13Z
- **提交信息**: [Chore] ci: :wrench: Grant TallMessiWu CI permissions (#54558)

### [653d720](https://github.com/sgl-project/sglang/commit/653d7200061e06fc89c435fd9a90bb658e973be0)

- **作者**: Eric.Chin.AMD
- **时间**: 2026-12-02T06:15:51Z
- **提交信息**: [Perf] [AMD] dsa: Row-split the DCP indexer and run owned sparse MLA on the aiter asm kernel (#47309)

Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: jacky.cheng <yichiche@amd.com>
Co-authored-by: Bingxu Chen <bingxche@amd.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [efa348f](https://github.com/sgl-project/sglang/commit/efa348f2c06aeda9eab94c1bf55facf0d0a76915)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-02T06:11:38Z
- **提交信息**: [CI] sgl-deep-ep-v25: Build against torch 2.15.0 from the cu134 index (#54599)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [97c8b93](https://github.com/sgl-project/sglang/commit/97c8b930b7fd9ac3475449522027f0824dd61dd8)

- **作者**: Bowen Wang
- **时间**: 2026-12-02T06:03:17Z
- **提交信息**: [Fix] tokenizer_manager: Reject input_embeds requests when speculative decoding is enabled (#49683)

### [b08d645](https://github.com/sgl-project/sglang/commit/b08d6459b9c40834bb8ae3a17ea9417429405c01)

- **作者**: Han Chen
- **时间**: 2026-12-02T06:02:05Z
- **提交信息**: [Feat] embedding: Add Cohere-compatible /v2/embed API (#48033)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [f4bc735](https://github.com/sgl-project/sglang/commit/f4bc73510f03130775b14122f7377037a6152139)

- **作者**: Lee Nau
- **时间**: 2026-12-02T06:00:52Z
- **提交信息**: [CI] megakernel: Select per-model GB300 and B300 runners (#51429)

### [97d8968](https://github.com/sgl-project/sglang/commit/97d896858a187c0bcf137fa3ae0cf70a2f2a4a34)

- **作者**: Lee Nau
- **时间**: 2026-12-02T05:58:01Z
- **提交信息**: [Fix] custom-ar-v2: Build the communicator during CUDA graph capture (#51588)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [0abab6c](https://github.com/sgl-project/sglang/commit/0abab6c679992653dbd4b56103a1c490d324935d)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-02T05:55:01Z
- **提交信息**: [Fix] test: Use the non-speculative algorithm in the multimodal routed-expert test (#54597)

### [297e110](https://github.com/sgl-project/sglang/commit/297e11039c2fd19f27ccec332c243b9fc258d02b)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-02T05:23:06Z
- **提交信息**: [Feat] kimi_k3: Support --language-model-only for Kimi-K3 and Kimi-K3.1 (#52502)

Co-authored-by: Bingxu Chen <bingxche@amd.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>
Co-authored-by: Kevin Mi <mikevin920@yahoo.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bcd4f4d](https://github.com/sgl-project/sglang/commit/bcd4f4d1f92a203f0f943acb6b705c3c1f5325f4)

- **作者**: Eric.Chin.AMD
- **时间**: 2026-12-02T05:19:30Z
- **提交信息**: [Perf] [AMD] dsa: Route the DCP prefill by its wire bytes (#48505)

Co-authored-by: Bingxu Chen <bingxche@amd.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [5d970ed](https://github.com/sgl-project/sglang/commit/5d970ed0ade7effbf0c22357e3a1581f2c4cb39a)

- **作者**: Ma Mingfei
- **时间**: 2026-12-02T05:17:39Z
- **提交信息**: [Fix] simulator: Auto-detect CPU simulation mode for sglang-cpu installations (#54564)

### [fcf4398](https://github.com/sgl-project/sglang/commit/fcf43983d947ed7fbc1fd6d518c7a5c5c12b5f1d)

- **作者**: Aarne Talman
- **时间**: 2026-12-02T05:08:17Z
- **提交信息**: [Fix] deterministic: Disable mixed chunked prefill (#44701)

Co-authored-by: Xinyi Song <xinyisong0111@gmail.com>

### [d51b470](https://github.com/sgl-project/sglang/commit/d51b4700931f5107299b6cfe2fb53d43281d0e6f)

- **作者**: Aarne Talman
- **时间**: 2026-12-02T05:02:18Z
- **提交信息**: [Fix] batch_invariant_ops: Cap the mean kernel's grid so large outputs launch on ROCm (#48428)

Co-authored-by: Xinyi Song <xinyisong0111@gmail.com>

### [1312fbf](https://github.com/sgl-project/sglang/commit/1312fbf05a1fcb1db2af09a43c59733bb147072b)

- **作者**: Mick
- **时间**: 2026-12-02T04:55:19Z
- **提交信息**: [Fix] diffusion/MAGI: Check the arch and stage configs against the checkpoint at startup (#54462)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0c7e4ab](https://github.com/sgl-project/sglang/commit/0c7e4ab3f772783bde8015937cb2de54da9b51a5)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-02T04:53:35Z
- **提交信息**: [Fix] kimi_k3: Default Kimi-K3.1 to flashmla_kv DSA under unified memory (#54527)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9bc088b](https://github.com/sgl-project/sglang/commit/9bc088b7dcd9426c678eb2c79f5345b53acef1e7)

- **作者**: kk
- **时间**: 2026-12-02T04:44:33Z
- **提交信息**: [Perf] [AMD] deepseek-v4.1: speed up encoder SWA replay on HIP (draft SWA ring, folded replay, in-place decode window) (#45465)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [390ed0b](https://github.com/sgl-project/sglang/commit/390ed0bf8f4cf10ba1fdddeb7bb9b6264acf414f)

- **作者**: Bingxu Chen
- **时间**: 2026-12-02T04:42:06Z
- **提交信息**: [Fix] [AMD] mem_cache: Keep GDN verify snapshots under the AMD monokernel (#54360)

Co-authored-by: Claude <noreply@anthropic.com>

### [18e91d6](https://github.com/sgl-project/sglang/commit/18e91d62d52eed0f721d9897622e682849c73aae)

- **作者**: Jimmy Shong
- **时间**: 2026-12-02T04:35:58Z
- **提交信息**: [Perf] [NVIDIA] inkling2: SM120 CUDA MXFP8 verify attention (#53301)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [c2b300e](https://github.com/sgl-project/sglang/commit/c2b300e40b1843cd7ccfc8ac0ed053af8fb0903d)

- **作者**: AMD-yanfeiwang
- **时间**: 2026-12-02T04:22:51Z
- **提交信息**: [Perf] [AMD] kimi-k3.1: Drop the FP4 DSA prefill indexer's ks.cpu() readback (#51250)

Co-authored-by: Kevin Mi <mikevin920@yahoo.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [d9c0e50](https://github.com/sgl-project/sglang/commit/d9c0e5087583e18b3c041c98f0b98579c73c544c)

- **作者**: em-dreyer
- **时间**: 2026-12-02T04:16:55Z
- **提交信息**: [Test] attention: Set norm_type in the projection parallel-groups test config (#53648)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ae39f65](https://github.com/sgl-project/sglang/commit/ae39f65932c26e5befab78be2cdc8b28239c18d9)

- **作者**: Mick
- **时间**: 2026-12-02T03:43:06Z
- **提交信息**: [Doc] cookbook: Browse models by modality and use case from page tags (#54271)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>

### [b7994c6](https://github.com/sgl-project/sglang/commit/b7994c6cf5f703cf9498224f80153888a5b718d3)

- **作者**: zanes-ops
- **时间**: 2026-12-02T03:36:23Z
- **提交信息**: [Fix] weight_cache: Route ModelOpt checkpoints to the cache loader and resolve daemon args (#52024)

### [b68dbe2](https://github.com/sgl-project/sglang/commit/b68dbe20f1f55324d0c51e0d2560d941601a26fb)

- **作者**: YAMY
- **时间**: 2026-12-02T03:27:43Z
- **提交信息**: [Fix] [NVIDIA] gemm: order the split-K epilogue kernel's cluster hand-offs as FlashInfer #7443 does, and let callers raise its M bound (#50194)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [cf6c421](https://github.com/sgl-project/sglang/commit/cf6c42125c3cd978ac0b88715bff831f29062385)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-02T03:26:48Z
- **提交信息**: [Fix] gemma4: Keep source timestamps for sampled video frames (#51717)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [b7e9734](https://github.com/sgl-project/sglang/commit/b7e9734e5b77707b2717369317bb4eb3e16e0789)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-02T03:25:59Z
- **提交信息**: [Fix] gemma4: Reject malformed vision features before scheduling (#51829)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b8d1204](https://github.com/sgl-project/sglang/commit/b8d12047112ea159fdb11fd90968f9d0a585b6fb)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-02T03:24:56Z
- **提交信息**: [Fix] rust-server: Keep Gemma 4 special tokens in chat responses (#52124)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [e00bdab](https://github.com/sgl-project/sglang/commit/e00bdab0868428c9570199e208b9dfec3439be8a)

- **作者**: esarafian
- **时间**: 2026-12-02T03:22:50Z
- **提交信息**: [Feat] routed-experts: routed_experts_start_len=-1 returns one row per generated token (#48255)

Signed-off-by: Elad Sarafian <esarafian@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [fda548e](https://github.com/sgl-project/sglang/commit/fda548ee32fabfd746745561e705b1d0e89104f5)

- **作者**: Lee Nau
- **时间**: 2026-12-02T03:22:04Z
- **提交信息**: [Perf] [NVIDIA] batch-invariant: Run deterministic BF16 GEMMs on FlashInfer's batch-invariant mm_bf16 (#51618)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [af723d2](https://github.com/sgl-project/sglang/commit/af723d2df06143c4b86c716b8e92896d037a2b82)

- **作者**: Cheng Wan
- **时间**: 2026-12-02T02:34:51Z
- **提交信息**: [CI] pr-test: Run PR Test Base and Extra for stacked PRs again (#54557)

### [bdf9d37](https://github.com/sgl-project/sglang/commit/bdf9d37462bea432cf64069bd130ff66223efe78)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-02T02:29:57Z
- **提交信息**: [Refactor] sampling: Bind each verify to its VerifyRows (#54529)

### [1a7821b](https://github.com/sgl-project/sglang/commit/1a7821baf78130cac7f338204013cf93a671cefd)

- **作者**: Edwin Mascarenhas
- **时间**: 2026-12-02T02:29:43Z
- **提交信息**: [Perf] trtllm_mha: Skip the decode seq-len split on sliding-window layers (#53943)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [1e51b29](https://github.com/sgl-project/sglang/commit/1e51b29818dbb8a528dcbbb7b4b0d0ebbe59c2bc)

- **作者**: labAxiaoming
- **时间**: 2026-12-02T02:25:53Z
- **提交信息**: [Fix] quantization: Add native PyTorch defaults for FP8 quantization (#53555)

### [3b33ce7](https://github.com/sgl-project/sglang/commit/3b33ce78b9dbb5dcf8d8e773e1432194cf1a2e23)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-02T02:25:47Z
- **提交信息**: [Fix] diffusion/qwen-image-2.1: Stream the DiT in auto mode when it does not fit the GPU (#53545)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [7dda67a](https://github.com/sgl-project/sglang/commit/7dda67aeda4a9fec8a7996751ab3932f3e364319)

- **作者**: Chen Cheng
- **时间**: 2026-12-02T02:25:41Z
- **提交信息**: [Feat] [NVIDIA] inkling2: Serve the MXFP8 KV cache on Hopper (#53306)

### [35982cb](https://github.com/sgl-project/sglang/commit/35982cb43733445959c968842e52af383f73e7c4)

- **作者**: Yuhao Yang
- **时间**: 2026-12-02T02:25:33Z
- **提交信息**: [Feat] Step5: Add reasoning and tool-call parsers (#54036)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [723d9b3](https://github.com/sgl-project/sglang/commit/723d9b3e5000a6e4bca7919e0c3ff6bec9e30e13)

- **作者**: mustafa-khalid
- **时间**: 2026-12-02T02:25:26Z
- **提交信息**: [Fix] [AMD] JIT: Port per-token group FP8 quantization v2 to ROCm (#48620)

Co-authored-by: mkhalidm <mustafa.khalid@silo.ao>

### [e0cfdf6](https://github.com/sgl-project/sglang/commit/e0cfdf6d91db014ad0f0c81488b1b2b887b39c45)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-02T02:23:15Z
- **提交信息**: [Refactor] sampling: Unify verify facts and the after-watermark stages (#54528)

### [d41c86f](https://github.com/sgl-project/sglang/commit/d41c86fbcab200c3a52db222d177a42f52d44e26)

- **作者**: Kris Hung
- **时间**: 2026-12-02T02:05:32Z
- **提交信息**: [Fix] cache: Preserve caller namespaces in Dynamo KV events (#52712)

Signed-off-by: krishung5 <krish@nvidia.com>
Co-authored-by: ishandhanani <82981111+ishandhanani@users.noreply.github.com>
Co-authored-by: Ishan Dhanani <ishandhanani@gmail.com>

### [c92a64a](https://github.com/sgl-project/sglang/commit/c92a64a1e0ae0b5ccdff58ca5a16f182794d3047)

- **作者**: Ma Mingfei
- **时间**: 2026-12-02T01:52:07Z
- **提交信息**: [Fix] cpu: Auto-detect the CPU platform for sglang-cpu installations (#53029)

### [8f61d13](https://github.com/sgl-project/sglang/commit/8f61d13b5aa61d991401e934a6e31947f0550512)

- **作者**: Rohit Kumar Singh
- **时间**: 2026-12-02T01:49:32Z
- **提交信息**: [Fix] [Intel] gemma4-diffusion: Serve DiffusionGemma on Intel XPU (#49782)

Co-authored-by: ashwini rathi <ashwini.rathi@intel.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [818c248](https://github.com/sgl-project/sglang/commit/818c248111dd63d19d361aa58ac19dbab6839dd3)

- **作者**: Cao E
- **时间**: 2026-12-02T01:46:34Z
- **提交信息**: [Feat] [XPU] moe: Add FP8 MoE support (#43994)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [75d24d4](https://github.com/sgl-project/sglang/commit/75d24d4133a1093740907b3aac4ee023719c63d1)

- **作者**: Aagam Sachin Bothara
- **时间**: 2026-12-02T01:33:34Z
- **提交信息**: [Fix] gdn: Stop torch.compile from cloning the state and KV pools (#51709)

### [e58a90d](https://github.com/sgl-project/sglang/commit/e58a90d16a91c66572779571f583a075993cc459)

- **作者**: Zaili Wang
- **时间**: 2026-12-02T01:30:17Z
- **提交信息**: [Feat] [Intel] Mistral: Enable Mistral series models on CPU (#40822)

### [17526df](https://github.com/sgl-project/sglang/commit/17526dffee3cada25538518039b4bdbd219f09dc)

- **作者**: Cao E
- **时间**: 2026-12-02T01:25:56Z
- **提交信息**: [Feat] [XPU] graph: add context-aware support for XPU graph (#47891)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [657f1e0](https://github.com/sgl-project/sglang/commit/657f1e062f8b8f27a18ced85c70987430508919f)

- **作者**: Rio
- **时间**: 2026-12-02T01:24:05Z
- **提交信息**: [Feat] [NPU] HiCache: support DeepSeek-V4.1 L2 host offload (#53204)

Co-authored-by: kyrotiko <yy417168602@gmail.com>

### [ea3c3b8](https://github.com/sgl-project/sglang/commit/ea3c3b83646fb2ed0a59270af42137994387bfef)

- **作者**: sglang-bot
- **时间**: 2026-12-02T01:18:23Z
- **提交信息**: [Doc] blogs: Sync LMSYS SGLang blog cards (#54541)

### [36710de](https://github.com/sgl-project/sglang/commit/36710dea579bbde9dc9c3698abe76b7f35982bb8)

- **作者**: xdtbynd
- **时间**: 2026-12-02T01:16:04Z
- **提交信息**: [Feat] NPU: support shared-expert fusion across MoE A2A backends (#49341)

### [99970b3](https://github.com/sgl-project/sglang/commit/99970b3ade57fc7ab3bb8b14887067429e8449f5)

- **作者**: amote-i
- **时间**: 2026-12-02T01:13:04Z
- **提交信息**: [Doc] [NPU] docs: update NPU model tutorials (#54349)

### [b0fa357](https://github.com/sgl-project/sglang/commit/b0fa357286592801e69ba9618d23250e7c6a62f7)

- **作者**: Yuwei An
- **时间**: 2026-12-02T00:52:34Z
- **提交信息**: [Perf] logits: Skip the logit scale when it is 1.0 (#53969)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [e2eb414](https://github.com/sgl-project/sglang/commit/e2eb414ab83a2dc5ced3fd41ba26a24c6e5161b7)

- **作者**: Wookje Han
- **时间**: 2026-12-02T00:34:28Z
- **提交信息**: [Perf] [NVIDIA] mem_cache: Support the HND KV layout in the MHA KV writers and HiCache (#53186)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [0361759](https://github.com/sgl-project/sglang/commit/0361759ad8d4be4e89f133b15d1e4ebb2260c364)

- **作者**: Pinjie Xu
- **时间**: 2026-12-02T00:01:30Z
- **提交信息**: [Perf] diffusion: Extend NVENC video encoding to Wan2.1, LTX-2, SANA-WM, and MiniMax-H3 (#49080)

Signed-off-by: pinjie <pinjiex@nvidia.com>
Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick <mickjagger19@icloud.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1314
- **最后更新**: 2026-12-02T02:06:16Z

## 提交统计

- **昨日提交总数**: 17
- **提交者数量**: 1
- **主要提交者**: DefTruth

## AI分析总结

## 昨日提交分析总结（vipshop/cache-dit）

### 1. 主要更新类型

- **功能新增（核心）**：量化检查点的序列化转换与自包含工作流、TP（张量并行）布局在转换期固化、量化配置便捷别名
- **性能优化**：CPU权重分片（TP放置前）、量化检查点预分片加载
- **文档更新**：大量文档调整（CLI统一用 `--xxx-config`、量化对比图、工作流示例等）
- **Bug修复/加固**：量化别名解析加固、SVDQ后端校验、sm120内核floor匹配

### 2. 关键变更点与项目方向的关系

- **量化检查点工作流**（#1455、#1458、3549b88）：将模型树完整复制、磁盘预检、字节校验打包进自包含的 `cache_dit_quant` 工件，直接服务于 README 中"量化"这一核心卖点，使量化从实验特性走向可生产交付。
- **转换期固化 TP 布局**（30f314e）：Qwen-Image 2.1 Turbo NVFP4 TP2 启动时间从 ~229s 降至 ~9s（约25倍），这是最具冲击力的性能成果，对大规模并行推理意义重大。
- **CPU 权重分片**（#1432）：在 TP 放置前对 CPU 权重分片，与 README 中"CPU Offload"和"Parallelism"两大特性直接对应，优化内存布局。
- **CLI 统一与别名加固**（9ecf697、76cceb6、68c6a3c）：`--xxx-config` 成为主推、`--xxx-params` 为隐藏兼容别名；量化配置别名（float8/fp8/SVDQ,rank=N）降低了用户门槛。

### 3. 对项目的影响和潜在意义

- **量化闭环打通**：convert → serve → curl 全链路可验证，量化不再是"转换后需重新处理"的半成品，而是即转即用的完整流程，显著提升用户体验和生产就绪度。
- **启动性能突破**：9s vs 229s 的量化检查点加载意味着量化推理的冷启动成本大幅降低，对云服务和弹性扩缩容场景极为关键。
- **工程规范化**：CLI 命名统一、隐藏兼容层、测试覆盖（API/CLI/guard测试）表明项目从功能堆砌走向接口治理。

### 4. 值得关注的技术点

- **TP 布局固化到检查点**：避免加载时"致密化 + 重新量化"的开销，这是分布式量化检查点的经典难题，此处采用转换期烘焙方案
- **自包含工件 + 字节校验**：确保量化检查点的完整性和可移植性，配合 `in-place cache_dit_quant` 不动源文件
- **多后端/多架构验证**：`ulysses=2,tp=2` 在 Qwen-Image 和 FLUX.1-dev 上均验证通过，说明通用性
- **sm120 内核适配**：INT4/NVFP4 按 GPU 架构自动选择，体现硬件感知设计

### 5. 对项目发展的整体影响

这些提交标志着 cache-dit 从"拥有量化能力"向"量化体验成熟化"的关键跃迁。结合 README 中"Cache、Parallelism、Quantization、CPU Offload"四大核心特性，本次变更重点强化了 **Quantization × Parallelism 的交叉点**——量化与张量并行的深度协同。启动时间数量级的改善、自包含检查点、CLI 人性化三项叠加，将直接推动项目在 PyTorch 生态中的生产采用率。大量文档更新也说明项目正面向外部用户完善上手路径，为后续稳定发布（PyPI 下载量已在 README 中展示）做准备。

## 详细提交记录

### [38da2b7](https://github.com/vipshop/cache-dit/commit/38da2b78d72a1d4a78ece806bdb179b69a347c3c)

- **作者**: DefTruth
- **时间**: 2026-12-02T11:32:02Z
- **提交信息**: Merge pull request #1432 from Butterfingrz/perf/local-tp-weight-sharding

[Experimental] perf(distributed): shard CPU weights before TP placement

### [eb692f3](https://github.com/vipshop/cache-dit/commit/eb692f37243b59a0894ec0aacdca54f2c7122bb7)

- **作者**: DefTruth
- **时间**: 2026-12-02T11:29:32Z
- **提交信息**: Merge main into perf/local-tp-weight-sharding

Resolve the CLI and config conflicts after the generate/serve refactor,
route local_weight_shards through the launch config, the Ray serve
executor, and pre-sharded TP checkpoints, and add preflight logging plus
API, CLI and guard tests.

### [30f314e](https://github.com/vipshop/cache-dit/commit/30f314e0021fece9cb71a43eeb7b42e6449cf269)

- **作者**: DefTruth
- **时间**: 2026-12-02T10:17:33Z
- **提交信息**: feat(quantization): bake tensor parallelism into converted checkpoints (#1458)

Bake the TP layout into quantized checkpoints at convert time so loading only restores per-rank slices instead of densifying and re-quantizing. Qwen-Image 2.1 Turbo NVFP4 TP2 startup drops from ~229s to ~9s while inference stays at 1.98s; `ulysses=2,tp=2` is verified on Qwen-Image and FLUX.1-dev.

### [221bb5e](https://github.com/vipshop/cache-dit/commit/221bb5e301a101af6228418f873899550ef7b85b)

- **作者**: DefTruth
- **时间**: 2026-12-02T04:34:58Z
- **提交信息**: Merge pull request #1455 from vipshop/feat/quantized-checkpoint-workflow

Add serialized quantized pipeline conversion and reload workflow

### [1c44968](https://github.com/vipshop/cache-dit/commit/1c44968d85c95d57e5f999f3f9ea3ad445308c46)

- **作者**: DefTruth
- **时间**: 2026-12-02T04:30:38Z
- **提交信息**: docs: drop the C/P/Q/OF column from the model tables

### [a009ec1](https://github.com/vipshop/cache-dit/commit/a009ec1af08a4b18d8002353e45108e2ad48f59b)

- **作者**: DefTruth
- **时间**: 2026-12-02T04:30:00Z
- **提交信息**: update docs

### [4dabdad](https://github.com/vipshop/cache-dit/commit/4dabdad5447f7a48db14ae2b047223dfdd7c969e)

- **作者**: DefTruth
- **时间**: 2026-12-02T04:26:36Z
- **提交信息**: update docs

### [3fe1352](https://github.com/vipshop/cache-dit/commit/3fe1352000a93111294668d8b85d9fe4788b3b5e)

- **作者**: DefTruth
- **时间**: 2026-12-02T04:24:27Z
- **提交信息**: update docs

### [1df93d3](https://github.com/vipshop/cache-dit/commit/1df93d35ea5646b418f0470dcb9789dde109b768)

- **作者**: DefTruth
- **时间**: 2026-12-02T04:23:10Z
- **提交信息**: update docs

### [abdf628](https://github.com/vipshop/cache-dit/commit/abdf62810cf22413d41edcf094e68413bf3b7d9c)

- **作者**: DefTruth
- **时间**: 2026-12-02T04:13:48Z
- **提交信息**: docs: put the quantization comparison caption above the image

### [76cceb6](https://github.com/vipshop/cache-dit/commit/76cceb663bb663a60bf23f5600ca0b421144d49c)

- **作者**: DefTruth
- **时间**: 2026-12-02T04:13:41Z
- **提交信息**: fix: harden quantization aliases and show config as the primary CLI name

- Keep backend=...,text:... parsing and reject SVDQ on non-cache-dit backends early.
- Normalize backend tokens and SVDQ ranks; match the sm120 (12,0) kernel floor.
- List --xxx-config first in argparse while preserving the *_params attributes.
- Align the documented rank set and remove the duplicated comm alias.

### [d244ec8](https://github.com/vipshop/cache-dit/commit/d244ec8cb4b43ad079501b52a2b27f9c8f594ea1)

- **作者**: DefTruth
- **时间**: 2026-12-02T03:51:01Z
- **提交信息**: docs: note BF16 and quantized latency in the workflow example

### [68c6a3c](https://github.com/vipshop/cache-dit/commit/68c6a3c8ced488611f88ff283eb57ad941d18be2)

- **作者**: DefTruth
- **时间**: 2026-12-02T03:49:25Z
- **提交信息**: feat: add quantization config convenience aliases

- float8/fp8 expand to float8_per_row; bare torchao/cache_dit tokens select the backend.
- SVDQ,rank=N expands to an SVDQ DQ type: NVFP4 on sm120+, INT4 otherwise.
- text:float8_wo keeps aliasing float8_weight_only.
- Cover the aliases and their error paths in the CLI tests.

### [c3e788f](https://github.com/vipshop/cache-dit/commit/c3e788fcb16427c7bf6f66136a7065a124b6662c)

- **作者**: DefTruth
- **时间**: 2026-12-02T03:42:35Z
- **提交信息**: docs: add quantized checkpoint workflow example

- Show convert -> serve -> curl for Qwen-Image-2.1-Turbo with NVFP4 + FFPA bits=8.
- Add a 1x6 BF16 vs quantized comparison image to both READMEs.
- Point the MiniMax-H3 latency arrow at the 53.26 s unit glyph.

### [07bc886](https://github.com/vipshop/cache-dit/commit/07bc886e2c6c69de9e13070c4bf1be4c0b37ade0)

- **作者**: DefTruth
- **时间**: 2026-12-02T03:42:29Z
- **提交信息**: docs: use --xxx-config in example commands

### [9ecf697](https://github.com/vipshop/cache-dit/commit/9ecf6978bdd7b31946d1133ddb60a40ed9e014f9)

- **作者**: DefTruth
- **时间**: 2026-12-02T03:41:43Z
- **提交信息**: docs: standardize on --xxx-config CLI flags

- Prefer --xxx-config in docs, code comments, help and error messages, and skills.
- Keep --xxx-params as a hidden compatibility alias; alias tests still cover both.
- Update test assertions that match CLI validation messages.

### [3549b88](https://github.com/vipshop/cache-dit/commit/3549b882ca165fc22a41d34aaae7411018a472fb)

- **作者**: DefTruth
- **时间**: 2026-12-02T03:07:05Z
- **提交信息**: feat: make quantized pipeline checkpoints self-contained

- copy complete model trees with disk preflight and byte verification\n- support in-place cache_dit_quant artifacts without touching source files\n- restrict manifests to cache_dit_quant and bind modular components locally

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98060
- **最后更新**: 2026-12-03T00:40:38Z

## 提交统计

- **昨日提交总数**: 92
- **提交者数量**: 72
- **主要提交者**: Qiu Chunshuo, Pham Binh, Jessica Zhong

## AI分析总结

# vLLM 昨日提交分析（共 92 条）

## 一、主要更新类型

- **Bug 修复占比最高**（约 35%）：涵盖 MoE、KV Offload、投机解码、多模态、Transformers 后端、Rust 前端、分布式 all-reduce、LoRA 缓存泄漏等子系统。
- **功能新增**（约 30%）：Rust 前端 API 补全、LoRA 适配扩展、结构化输出校验、Kimi K3 低延迟解码路径、离线池化多模态选项等。
- **性能优化**（约 25%）：Humming 量化解码、MoE FP8 融合内核、FlashInfer 短批次路由、ROCm/AITER 加速、GLM-5.3-Flash 专用解码等。
- **CI/测试与重构**（约 10%）：仓库根目录运行测试、ROCm/XPU CI 恢复、OpenAI 输入校验抽取、git blame 忽略规则等。

## 二、关键变更与项目方向

vLLM 定位"为所有人提供简单、快速、廉价的 LLM 服务"，本日提交沿三条主线展开：

- **多硬件生态持续扩张**：ROCm MI350P/MI325X/MI300X–MI355X 的 Fused-MoE 配置与 amd-kernels 镜像升级、Intel XPU UCX ze_ipc KV 传输与 CI 授权、NVIDIA SM120/Spark 适配，全面降低异构算力部署门槛。
- **MoE 与投机解码走向成熟**：Nemotron Shortcut BF16、Muse Spark 在线量化专家、DeepSeek-V2-Lite/Kimi-VL/Moonlight 等 FP8 融合配置；Laguna DFlash SWA 层、AMD MTP drafter、窄词表草稿保留等系统性打磨低延迟解码路径。
- **KV Offload 高频迭代**：指标注册、滑动窗口共享块、惰性 CPU 命中、共享前缀 pin、异步加载去 store fence、分块大小与临时文件保护，长上下文显存/内存分层管理成为重点投入方向。
- **Rust 前端生产化**：新增 `/v1/messages` 端点、gpt-ss/Harmony 解析与原生 token writer、xgrammar 结构化输出校验、错误分类与 metadata-only 支持、macOS 共享内存兼容修复，新一代 API 基础设施正走向就绪。
- **多模态与新模型跟进**：Gemma4、MiMo-V2.6、Molmo2、MiniCPM-V 4.7、Qwen4Exp、GLM-5.2 等及时支持；SigLIP/LLaVA-NeXT 归一化开关、Qwen2-Audio 变长打包编码、PaddleOCR-VL/Reflection Beam 的 LoRA 支持。

## 三、影响与意义

- **性能收益明确**：WNA16 层 Humming 解码带来 1.1–3.4x 端到端吞吐提升；GLM-5.3-Flash 在 Hopper 上专用解码提升约 11.8%–12% 吞吐，直接兑现"fast and cheap"承诺。
- **稳定性与可观测性增强**：Prometheus 指标警告与注册、基准吞吐按 token 计数、EPLB 缓存哈希修正、CPU 缓存 pin 泄漏修复、媒体不可达返回 422，生产监控与长服务场景可靠性显著提升。
- **AI 协作研发成为常态**：多数提交含 Claude、Codex、Cursor、Copilot、vllm-agent 等共同署名，人机协同流程成熟；而 KV Offload 等提交合作者众多，暗示复杂子系统维护成本上升。

## 四、值得关注的技术点

- **投机解码与 KV Cache 协同设计**：DFlash SWA 滑动窗口缓存、Mamba ReplaySSM 环形追踪器、解码态在缓存块边界保留，体现对 Attention + SSM 混合架构状态的精细控制。
- **算子融合范例**：Gemma4 将 post-attention 残差加法融合进 pre-FFN RMSNorm。
- **分布式扩展的隐性陷阱修复**：弹性 EP 下 scale-up 保留统计日志、MTP 下修正 (B,1) 序列长度行边界、BF16 参考舍入容忍的调度精度检查。
- **可诊断性改进**：CUDA peer access 缺失时明确报错，FlashInfer PCIe IPC 降级路径由静默失败转为可诊断错误；越界 top_k/stream_interval 返回 400、图片文件大小校验等提升了防御性。

## 五、整体结论

昨日 92 条提交显示 vLLM 在广度（ROCm/XPU/Spark 后端与前沿模型）、深度（Spec Decode、KV Offload、MoE 融合内核）、质量（Bug 修复、CI 规范化、可观测性）三条主线上同步推进，辅以 Rust 前端重塑 API 基础设施。项目正从"能跑"走向"跑得稳、跑得省、跑得广"，在激烈的 LLM 服务引擎赛道中持续巩固其开源生态的领先地位。

## 详细提交记录

### [169477f](https://github.com/vllm-project/vllm/commit/169477f500933c70e47d77ef1bfd4dc98016afce)

- **作者**: Shaun Kotek
- **时间**: 2026-12-02T23:40:20Z
- **提交信息**: [Bugfix][MoE] Support Nemotron Shortcut BF16 without an explicit backend flag (#71285)

Signed-off-by: Shaun Kotek - Nvidia <skotek@nvidia.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [ec62dcb](https://github.com/vllm-project/vllm/commit/ec62dcbd4a9ee7952794da053b3d64ada4412233)

- **作者**: Moein Khazraee
- **时间**: 2026-12-02T23:39:34Z
- **提交信息**: [Bugfix][KV Offload] Warn and skip unregistered Prometheus metrics (#70930)

Signed-off-by: Moein Khazraee <moein@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e6a4155](https://github.com/vllm-project/vllm/commit/e6a4155a69529448406022322445a182a9f6c69e)

- **作者**: Orkhan Huseynli
- **时间**: 2026-12-02T23:25:28Z
- **提交信息**: [Bugfix][Metrics] Keep stat logger settings on elastic EP scale-up (#70347)

Signed-off-by: Orkhan Huseynli <orkhan.huseyn@outlook.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b5a8088](https://github.com/vllm-project/vllm/commit/b5a808823d2ec9b18a2f42cd212d344880001aba)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-02T23:22:53Z
- **提交信息**: [Spec Decode] Keep Laguna DFlash SWA layers on a sliding-window KV cache (#71155)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [223e2b0](https://github.com/vllm-project/vllm/commit/223e2b0b239a717ac8caecfacbe49d106875a36f)

- **作者**: mispa-ms
- **时间**: 2026-12-02T23:07:05Z
- **提交信息**: [Kimi K3][Specialized decode] Low-latency TP8 x DCP8 and DCP16 decode paths, wide steps to 480 rows, hybrid EpMoe schedule (#69998)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c38b543](https://github.com/vllm-project/vllm/commit/c38b543e5e89048601d14c09c22236b0d794f099)

- **作者**: Harry Mellor
- **时间**: 2026-12-02T22:47:37Z
- **提交信息**: [Bugfix][Transformers backend] Trace through modules outside the traced module (#71358)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [edea880](https://github.com/vllm-project/vllm/commit/edea880d3d0b4b05172e4cb05cd817936258547d)

- **作者**: Aaron Pham
- **时间**: 2026-12-02T22:38:30Z
- **提交信息**: [KV Connector][NIXL] Make the Mamba checkpoint backoff opt-in (#71368)

Signed-off-by: Aaron Pham <contact@aarnphm.xyz>

### [6e3823f](https://github.com/vllm-project/vllm/commit/6e3823fd1aff3ef79e925c5665e3628911a240ac)

- **作者**: Harry Mellor
- **时间**: 2026-12-02T22:20:28Z
- **提交信息**: [CI] Run tests from the repository root (#71130)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [691e91c](https://github.com/vllm-project/vllm/commit/691e91c8b1ba96ff5a9c477025040c515157ff58)

- **作者**: djangoz-nv
- **时间**: 2026-12-02T22:19:52Z
- **提交信息**: [KV Offload] Register KVCR's kvcr_unserved_blocks metric (#69317)

Signed-off-by: Django Zhang <djangoz@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Robert Shaw <114415538+robertgshaw2-redhat@users.noreply.github.com>

### [631cab7](https://github.com/vllm-project/vllm/commit/631cab71e6b0dea9db5ca3eff66b78c8c87881b3)

- **作者**: Matvei Pashkovskii
- **时间**: 2026-12-02T21:11:36Z
- **提交信息**: [Model][Gemma4] Fuse post-attention residual add into pre-FFN RMSNorm (#53273)

Signed-off-by: Matvei Pashkovskii <mpashkov@amd.com>
Signed-off-by: Matvei Pashkovskii <matvei.pashkovskii@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>

### [cd1ee5c](https://github.com/vllm-project/vllm/commit/cd1ee5c4b060ac709782beb2a1522f8499cc03fa)

- **作者**: Flora Feng
- **时间**: 2026-12-02T21:11:00Z
- **提交信息**: [Perf] Use Humming instead of per-forward dequantization for WNA16 linear layers, 1.1~3.4x E2E throughput improvement (#69020)

Signed-off-by: Flora Feng <4florafeng@gmail.com>

### [40e16a2](https://github.com/vllm-project/vllm/commit/40e16a2418b2af2aae493629f2d8e52fb46243e1)

- **作者**: lingxling
- **时间**: 2026-12-02T20:27:56Z
- **提交信息**: [Bugfix][SM120][MLA] Enable dense prefill for FlashInfer sparse MLA (#68818)

Signed-off-by: lingxling <lingxling3@163.com>
Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9b17e4f](https://github.com/vllm-project/vllm/commit/9b17e4f68854d3df9ef85ad4675c832db6b75fa3)

- **作者**: Mikko Tukiainen
- **时间**: 2026-12-02T19:48:25Z
- **提交信息**: [ROCm][Perf][Muse Spark] Run the PTPC FP8 routed experts through AITER with `--moe-backend aiter` (#67392)

Signed-off-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [05a3fd7](https://github.com/vllm-project/vllm/commit/05a3fd73f9665bbe66f6ae109f06460866591c5a)

- **作者**: stefankoncarevic
- **时间**: 2026-12-02T19:05:13Z
- **提交信息**: [Bugfix] Fix top_k_per_row_decode row ends for (B, 1) seq_lens under MTP (#71343)

Signed-off-by: Stefan Koncarevic <stefan.koncarevic@amd.com>

### [13b5165](https://github.com/vllm-project/vllm/commit/13b5165c1ae9dd9e285c318d6d6ded062fed7050)

- **作者**: Maithili Joshi
- **时间**: 2026-12-02T18:28:12Z
- **提交信息**: [Bugfix][Spec Decode] Preserve target-only tokens with narrower draft vocabularies (#61152)

Signed-off-by: maithilijoshi20 <maithilij2003@gmail.com>
Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Giancarlo Delfin <32987265+TheEpicDolphin@users.noreply.github.com>

### [71c75db](https://github.com/vllm-project/vllm/commit/71c75dbd8f1034f5dc99b105195f828dc820ec3f)

- **作者**: Sriram Kumar
- **时间**: 2026-12-02T18:05:26Z
- **提交信息**: [ROCm] Use aiter.paged_mqa_logits for the sparse indexer decode logits (#60042)

Signed-off-by: Sriram Kumar <sriramkumar.kishorekumar@amd.com>
Signed-off-by: Sriram Kumar <skishore@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>

### [991a027](https://github.com/vllm-project/vllm/commit/991a027aeb5d0c29daf6dffc5b33425599d1460c)

- **作者**: Harry Mellor
- **时间**: 2026-12-02T17:29:29Z
- **提交信息**: [Transformers backend] Infer the attention layer of modules without `layer_idx` (#71323)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [05cf66d](https://github.com/vllm-project/vllm/commit/05cf66df290f8d6f895638e825f4b32cde44f69a)

- **作者**: Pham Binh
- **时间**: 2026-12-02T17:02:41Z
- **提交信息**: [ROCm][Spec Decode] Add get_top_tokens to the GLM-5.2 / DeepSeek-V3.2 AMD MTP drafter (#67704)

Signed-off-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [aee6d42](https://github.com/vllm-project/vllm/commit/aee6d42d61e7af43ab5b2fdb463fc214d38c57ba)

- **作者**: djramic
- **时间**: 2026-12-02T16:33:17Z
- **提交信息**: [CI] Send test_load's DP requests as one burst (#71330)

Signed-off-by: Djordje Ramic <djoramic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e1b8881](https://github.com/vllm-project/vllm/commit/e1b888134425984e21990c43772a81bd36ed0e6a)

- **作者**: Sriram Kumar
- **时间**: 2026-12-02T16:08:08Z
- **提交信息**: [ROCm] gfx950: use aiter.mqa_logits for the sparse indexer prefill (#60294)

Signed-off-by: Sriram Kumar <sriramkumar.kishorekumar@amd.com>
Signed-off-by: Sriram Kumar <skishore@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>

### [743bfe5](https://github.com/vllm-project/vllm/commit/743bfe51c5b1eeed3e8b064e6d168346f62c538b)

- **作者**: laszkiewiczp
- **时间**: 2026-12-02T16:07:54Z
- **提交信息**: [Bugfix][Model] MiMo-V2.6: apply ViT attention sink as a softmax-only logit (#69436)

Signed-off-by: plaszkiewicz <plaszkiewicz@nvidia.com>
Signed-off-by: laszkiewiczp <85294967+laszkiewiczp@users.noreply.github.com>
Co-authored-by: CyberMeow <cyberhsieh212@gmail.com>
Co-authored-by: cjackal <44624812+cjackal@users.noreply.github.com>

### [c4a5319](https://github.com/vllm-project/vllm/commit/c4a5319a5854fc3cff14705f2f5cfa7782c6bbc4)

- **作者**: Jee Jee Li
- **时间**: 2026-12-02T16:07:01Z
- **提交信息**:  [Model][Muse Spark] Run online-quantized experts on TRT-LLM MoE under MegaMoE (#71226)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [53b5d48](https://github.com/vllm-project/vllm/commit/53b5d483ddbb743be9af4d5eb4cdee4f84d63b5e)

- **作者**: stefankoncarevic
- **时间**: 2026-12-02T15:49:41Z
- **提交信息**: [Bugfix][Elastic EP] Pass defer_finalize when rebuilding Triton experts on scale (#71302)

Signed-off-by: Stefan Koncarevic <stefan.koncarevic@amd.com>

### [a598e52](https://github.com/vllm-project/vllm/commit/a598e526e751b846d1eae29c3ed2cf785a8b4cb7)

- **作者**: Luca Motz
- **时间**: 2026-12-02T15:45:23Z
- **提交信息**: [Bugfix][Transformers backend] Load quantized checkpoints of modules the converters split (#70345)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8f01832](https://github.com/vllm-project/vllm/commit/8f01832a3f38c69a6466e414c355348ae66f0d8f)

- **作者**: tomeras91
- **时间**: 2026-12-02T15:28:01Z
- **提交信息**: [Mamba] Store ReplaySSM ring trackers in the Mamba page for Mamba2 and GDN; put the dt ring last (#65510)

Signed-off-by: Tomer Asida <57313761+tomeras91@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [814f768](https://github.com/vllm-project/vllm/commit/814f7686466b0f311832e741d426259645a6a5ec)

- **作者**: Ylean
- **时间**: 2026-12-02T15:24:02Z
- **提交信息**: [Bugfix][Multimodal] Validate image file sizes before loading (#69078)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>

### [1f5c76b](https://github.com/vllm-project/vllm/commit/1f5c76b476ef12291ff9b0f71adcf411c4a5bf77)

- **作者**: Paul Emmerich
- **时间**: 2026-12-02T15:23:33Z
- **提交信息**: [Perf][GDN] Use FlashInfer's regular prefill route for short batches (#64621)

Signed-off-by: Paul Emmerich <pemmerich@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [49f0609](https://github.com/vllm-project/vllm/commit/49f060998ac98ffba9a51fe9e5e39458466ae5f4)

- **作者**: Tuukka Sarvi
- **时间**: 2026-12-02T15:12:24Z
- **提交信息**: [Doc][ROCm] DeepSeek-V4.1-Flash: enable adaptive DSpark verification on MI300X, MI325X, MI350X and MI355X (#67930)

Signed-off-by: Tuukka Sarvi <tuukka.sarvi@amd.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [65fc3e6](https://github.com/vllm-project/vllm/commit/65fc3e679e5817ad2e7ae60769320efb2aa19ada)

- **作者**: bzsuni
- **时间**: 2026-12-02T14:49:38Z
- **提交信息**: [Bugfix] Fix FlashAttention DiffKV DCP output shape (#66993)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>

### [e112742](https://github.com/vllm-project/vllm/commit/e112742cce15fd6f147342413050d3954957e624)

- **作者**: Bugen Zhao
- **时间**: 2026-12-02T14:29:25Z
- **提交信息**: [Rust Frontend] Accept metadata-only generate features with remote prefill KV (#71029)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1c063d6](https://github.com/vllm-project/vllm/commit/1c063d6e256ff7fbc3f3508316d6eb577c429fb8)

- **作者**: Ziqi Yin
- **时间**: 2026-12-02T14:19:11Z
- **提交信息**: [Bugfix][Perf] Ignore non-shape EPLB config fields in FlashInfer autotune cache hash (#71072)

Signed-off-by: Ziqi Yin <62246771+Heisenberg-Yin@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [78b9195](https://github.com/vllm-project/vllm/commit/78b9195c8e253012fe5940279aaf81e28a338654)

- **作者**: Yiqi Yang
- **时间**: 2026-12-02T13:56:21Z
- **提交信息**: [Bugfix][Benchmarks] Count tokens, not chunks, in peak output throughput (#50677)

Signed-off-by: Yiqi Yang <yangyiqi8787@gmail.com>

### [3cf2346](https://github.com/vllm-project/vllm/commit/3cf23467c11313c61b462ec8bb64797cbf683fbe)

- **作者**: Harry Mellor
- **时间**: 2026-12-02T13:54:51Z
- **提交信息**: [Transformers backend] Run the output head of causal models (#61276)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [df7c5d9](https://github.com/vllm-project/vllm/commit/df7c5d91e8dc1d2c28991ee4cb08d13908b36cb3)

- **作者**: Harry Mellor
- **时间**: 2026-12-02T13:43:16Z
- **提交信息**: [Misc] Ignore docstring backtick reformatting in `git blame` (#71319)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [8db5168](https://github.com/vllm-project/vllm/commit/8db516876e0a403ef4015368d5183e465b57c097)

- **作者**: Kush Zingade
- **时间**: 2026-12-02T13:26:13Z
- **提交信息**: [Bugfix] Fix common_broadcastable_dtype returning a lossy dtype (#51626)

Signed-off-by: Kush Zingade <kush.zingade@gmail.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [8e7295e](https://github.com/vllm-project/vllm/commit/8e7295ed44dff65818bec6402bf88ace78dafedb)

- **作者**: Sherif Waly
- **时间**: 2026-12-02T13:16:11Z
- **提交信息**: [Core][Mamba] Retain decode states at common cache-block boundaries (#70838)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>
Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [9991f6d](https://github.com/vllm-project/vllm/commit/9991f6d7a9b0428ed5cb12333b34d72ce546b07f)

- **作者**: Lei Ke
- **时间**: 2026-12-02T12:55:03Z
- **提交信息**: [Bugfix][Multimodal] Add image/video patch features to token embeddings in Molmo2 (#71250)

Signed-off-by: Lei Ke <1141466880@qq.com>

### [c6b6568](https://github.com/vllm-project/vllm/commit/c6b6568856d4eea14956af0e70746651c775402f)

- **作者**: 楼佳悦Joy
- **时间**: 2026-12-02T12:51:55Z
- **提交信息**: [Refactor][OpenAI] Extract shared integer input validation helper (#71022)

Signed-off-by: QRMM <qianrenmumu@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [b5d252b](https://github.com/vllm-project/vllm/commit/b5d252bc33969df294202fdcf9857d317c0f6e01)

- **作者**: AlexHuang
- **时间**: 2026-12-02T12:29:01Z
- **提交信息**: [Bugfix][KV Offload] Keep shared sliding-window blocks offloadable (#66959)

Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d84e762](https://github.com/vllm-project/vllm/commit/d84e76216a66b5715a76d021bfdde26b2b356b94)

- **作者**: Luca Motz
- **时间**: 2026-12-02T12:25:08Z
- **提交信息**: [Bugfix][Transformers backend] Count image rows with the request's processor kwargs (#70140)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [7cc0ac0](https://github.com/vllm-project/vllm/commit/7cc0ac0135df0ec20c72bbc1819e8c8e8bcb9480)

- **作者**: Jilay Shah
- **时间**: 2026-12-02T11:53:19Z
- **提交信息**: [Bugfix][Tracing] Make is_tracing_available() call the backend checks (#71137)

Signed-off-by: Jilay Shah <4857952+jilay@users.noreply.github.com>
Co-authored-by: Jilay Shah <4857952+jilay@users.noreply.github.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>

### [0584a93](https://github.com/vllm-project/vllm/commit/0584a933cc4cfd6b47319b70d7a2a4d327048d42)

- **作者**: wang.yuqi
- **时间**: 2026-12-02T11:50:02Z
- **提交信息**: [Frontend] Add multimodal options to offline pooling APIs. (#69357)

Signed-off-by: wang.yuqi <yuqi.wang@daocloud.io>
Signed-off-by: wang.yuqi <noooop@126.com>
Co-authored-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [36b5c5f](https://github.com/vllm-project/vllm/commit/36b5c5f41ee61d6a6ed54384b00a92934f2de8c4)

- **作者**: Paweł Mańczak
- **时间**: 2026-12-02T11:49:43Z
- **提交信息**: [XPU][Tests] Enable 4 new tests on XPU (#68753)

Signed-off-by: pmanczak <pawel.manczak@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e842a19](https://github.com/vllm-project/vllm/commit/e842a19029e3c3930fe6cc22665f78f1363ba28e)

- **作者**: Artur Fierka
- **时间**: 2026-12-02T11:47:10Z
- **提交信息**: [Bugfix][Mistral] Skip KV-cache quantization params in the Mistral Large 4 loader check (#71088)

Signed-off-by: Artur Fierka <artur.fierka@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [79e9566](https://github.com/vllm-project/vllm/commit/79e956612532bec2941deeee2fe637dbba1bda69)

- **作者**: Tony Lin
- **时间**: 2026-12-02T11:43:09Z
- **提交信息**: [XPU][BI] Enable block-wise FP8 W8A8 batch invariance (#70488)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cc5f57a](https://github.com/vllm-project/vllm/commit/cc5f57ab4030cb5832fc59a87933251b86743e8c)

- **作者**: Or Ozeri
- **时间**: 2026-12-02T11:37:45Z
- **提交信息**: [KV Offload] Replace get_load_source with commit_hits (#70759)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [1ed3bfe](https://github.com/vllm-project/vllm/commit/1ed3bfe1f4950c00be2e149c4c0a9aabfb28445a)

- **作者**: lazymio
- **时间**: 2026-12-02T11:24:05Z
- **提交信息**: [Kernel][Perf] Add fused MoE FP8 config for Kimi-VL-A3B-Thinking-2506/Moonlight-16B-A3B/DeepSeek-V2-Lite/DeepSeek-OCR on Spark (#69936)

Signed-off-by: lazymio <mio@lazym.io>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [bfc72d2](https://github.com/vllm-project/vllm/commit/bfc72d209d02e894022f38360c724b8858e2d7af)

- **作者**: Rajaselvam Jayakumar
- **时间**: 2026-12-02T11:21:52Z
- **提交信息**: [Kernel][Perf] Add fused MoE FP8 config for DeepSeek-V2-Lite on RTX 5090 (#66621)

Signed-off-by: rajJayakumar <157939956+rajJayakumar@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [3b2d0f1](https://github.com/vllm-project/vllm/commit/3b2d0f1fae81bac083e1082fe10db46a072f7983)

- **作者**: Bojiang Li
- **时间**: 2026-12-02T11:05:24Z
- **提交信息**: [Bugfix][KV Offload] Preserve other writers temporary files on open failure (#59573)

Signed-off-by: bojiang-li <327132355+bojiang-li@users.noreply.github.com>
Signed-off-by: Bojiang Li <327132355+bojiang-li@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b6fc215](https://github.com/vllm-project/vllm/commit/b6fc2150066a340baea8220fb5bee4fa0bb63318)

- **作者**: Yifei Wang
- **时间**: 2026-12-02T11:05:02Z
- **提交信息**: [Bugfix][KV Offloading] Size CPU offload chunks by the largest pipeline stage (#69348)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: StellaH-ter <311092521+StellaH-ter@users.noreply.github.com>
Co-authored-by: yqszxx <9675629+yqszxx@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [429733c](https://github.com/vllm-project/vllm/commit/429733c78e3027dc482267727c0ae509ec9030b6)

- **作者**: Yu-Chi (Maggie) Pai
- **时间**: 2026-12-02T10:54:05Z
- **提交信息**: [Bugfix] Keep the leading space in logprob tokens for normalizer-marked SentencePiece tokenizers (#70583)

Signed-off-by: Baiiiiiiiiii <2002paipai@gmail.com>

### [07531b3](https://github.com/vllm-project/vllm/commit/07531b31fe8022ecea097ddecf7f061896902ff4)

- **作者**: dorado269
- **时间**: 2026-12-02T10:52:38Z
- **提交信息**: [ROCm][Perf] Skip chunked-context metadata in ROCM_AITER_FA builders whose layers are all sliding-window (#69541)

Signed-off-by: yihou <yihou@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [7733bb0](https://github.com/vllm-project/vllm/commit/7733bb033ed53880116aff3bed5a741f5b0aa7ca)

- **作者**: Avinash Paul
- **时间**: 2026-12-02T10:50:42Z
- **提交信息**: [ROCm][Bugfix][MoRIIO] Allow circular-buffer groups without mamba in WRITE mode (#71056)

Signed-off-by: avininjamay8 <avpaul@amd.com>
Co-authored-by: avininjamay8 <avpaul@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [44693d5](https://github.com/vllm-project/vllm/commit/44693d5111dff8a720b76311e4d81f28cb56be1d)

- **作者**: Harry Huang
- **时间**: 2026-12-02T10:35:08Z
- **提交信息**: [Bugfix][Qwen4Exp] Align QSA raw-key ring capacity to a power of two (#71242)

Signed-off-by: huanghaoyan.hhy <huanghaoyan.hhy@alibaba-inc.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [b119c1e](https://github.com/vllm-project/vllm/commit/b119c1ecc7e261bd1deb7f4b877dde6bda73d3e4)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-02T10:34:20Z
- **提交信息**: [MM] Support mm_device_do_normalize for CLIP (#70974)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [5825389](https://github.com/vllm-project/vllm/commit/5825389b3f6322125438f126974bd2264b9067cb)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-02T10:17:08Z
- **提交信息**: [Bugfix][Frontend] Reject out-of-range top_k and stream_interval with 400, bound n in the OpenAPI schema test (#71061)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [c215ee6](https://github.com/vllm-project/vllm/commit/c215ee663618b106e6b6c0dfeb1c63f2fa4c8a43)

- **作者**: Yiliu Dong
- **时间**: 2026-12-02T10:01:04Z
- **提交信息**: [Bench] Add PrefillBenchConnector for long-prefix prefill (#70109)

Signed-off-by: Yiliu Dong <91178480+qianlihuang@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [309e839](https://github.com/vllm-project/vllm/commit/309e8396e519b0562c8129831af72422f5ee9ed8)

- **作者**: Bugen Zhao
- **时间**: 2026-12-02T09:58:20Z
- **提交信息**: [Rust Frontend] Classify unfetchable media as `ErrorKind::Unprocessable` (#71243)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8752b28](https://github.com/vllm-project/vllm/commit/8752b2891163c8ff5cb369c14f66ecc2b0835f38)

- **作者**: Bugen Zhao
- **时间**: 2026-12-02T09:46:41Z
- **提交信息**: [Rust Frontend] Generalize `Tokenizer` encoding over an added-token policy (#71270)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [638c6e6](https://github.com/vllm-project/vllm/commit/638c6e600176ae6473575aa3a868dea24f8acca5)

- **作者**: Johnson Shi
- **时间**: 2026-12-02T09:46:00Z
- **提交信息**: [Bugfix][Multimodal] Fix MiniCPM-V 4.7 startup crash (cuda/cpu mismatch) in varlen vit_merger (#71257)

Signed-off-by: Johnson Shi <13926417+johnsonshi@users.noreply.github.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e2ec183](https://github.com/vllm-project/vllm/commit/e2ec1839b31450823e6e734422ae8443bd2aa425)

- **作者**: Bugen Zhao
- **时间**: 2026-12-02T09:41:37Z
- **提交信息**: [Rust Frontend][DeepSeek V4] Encode special-token spellings in client text as plain text (#71019)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ca38ac3](https://github.com/vllm-project/vllm/commit/ca38ac33d7796bf3acd24255314239c9111e32be)

- **作者**: Andrea Gallo
- **时间**: 2026-12-02T09:39:42Z
- **提交信息**: [Bugfix][Distributed] Raise a clear error when FlashInfer PCIe IPC all-reduce lacks CUDA peer access (#65192)

Signed-off-by: aagallo <aagallo@amazon.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bf6bad0](https://github.com/vllm-project/vllm/commit/bf6bad07bc8295ce7a5b13a4b499da3274b35949)

- **作者**: Matvei Pashkovskii
- **时间**: 2026-12-02T09:38:12Z
- **提交信息**: [ROCm][Perf][Muse Spark] Add MI350P fused-MoE config for E=64,N=4096 (#67580)

Signed-off-by: Matvei Pashkovskii <mpashkov@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [db3dae1](https://github.com/vllm-project/vllm/commit/db3dae1d79fce222be98641d680ae67ce85011d2)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-02T09:21:05Z
- **提交信息**: [MM] Support mm_device_do_normalize for SigLIP (#70985)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [7f11994](https://github.com/vllm-project/vllm/commit/7f11994f965e2f7a9e17abb1e241eb47a3f44566)

- **作者**: SyaOtiLan
- **时间**: 2026-12-02T09:03:42Z
- **提交信息**: [CI][Multimodal] Re-enable the Ultravox audio comparison on Transformers v5 (#71207)

Signed-off-by: SyaOtiLan <954239196@qq.com>

### [92b74f8](https://github.com/vllm-project/vllm/commit/92b74f8e8763fe6726e267a7ef25c53f14c7c4b5)

- **作者**: Bugen Zhao
- **时间**: 2026-12-02T08:54:57Z
- **提交信息**: [Rust Frontend] Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony` (#71095)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [90f6bdb](https://github.com/vllm-project/vllm/commit/90f6bdb44d1a30ef67161ebbffafa97745d06d44)

- **作者**: Bugen Zhao
- **时间**: 2026-12-02T08:54:56Z
- **提交信息**: [Rust Frontend] Render gpt-oss Harmony prompts with a native token writer (#71094)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [86f7e16](https://github.com/vllm-project/vllm/commit/86f7e16f1258e98327fda47a308688a4dd15a71f)

- **作者**: Bugen Zhao
- **时间**: 2026-12-02T08:50:59Z
- **提交信息**: [Rust Frontend] Check composed structured-output constraints against xgrammar (#71194)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a7154d2](https://github.com/vllm-project/vllm/commit/a7154d2b9fc5fc1a180de14754b1f60dda2eac21)

- **作者**: Dylan
- **时间**: 2026-12-02T08:43:52Z
- **提交信息**: [Rust Frontend] Fit the shm mm cache name within macOS's limit (#71252)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [22573dc](https://github.com/vllm-project/vllm/commit/22573dc98ab455dfcaa774c5c6e39582e62b79c6)

- **作者**: Jessica Zhong
- **时间**: 2026-12-02T08:34:44Z
- **提交信息**: [KV Offload] Allow fine-grained CPU hits with lazy SimpleCPUOffload (#71032)

Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>

### [2f485f1](https://github.com/vllm-project/vllm/commit/2f485f169329e24ad38f5a737e0c3dd1310e6437)

- **作者**: Xun Sun
- **时间**: 2026-12-02T08:29:06Z
- **提交信息**: [Quantization] Support pre-processed AutoRound MXFP8 weights (#71237)

Signed-off-by: Xun Sun <UNIDY2002@outlook.com>

### [28d6517](https://github.com/vllm-project/vllm/commit/28d65174989061b6e7fc1c6fab0d158aff569a37)

- **作者**: Jiayi Yan
- **时间**: 2026-12-02T08:26:23Z
- **提交信息**: [Recipe] Update Zhenwu Kimi-K3.1-Pro settings (#65865)

Signed-off-by: Jiayi Yan <1195343015@qq.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8aaf746](https://github.com/vllm-project/vllm/commit/8aaf746bfca184c6e6e4276e1a4d06dfa24e6841)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-02T08:11:49Z
- **提交信息**: [MM] Support mm_device_do_normalize for LLaVA-NeXT (#70615)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2060ca9](https://github.com/vllm-project/vllm/commit/2060ca9715b906c3e9ac3257007137c1ad7179ca)

- **作者**: yeyueer
- **时间**: 2026-12-02T08:10:30Z
- **提交信息**: [Perf] Packed varlen audio encoder for fixed-window audio encoder (Qwen2-Audio) (#66820)

Signed-off-by: yeyueer <18829345871@163.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [be92092](https://github.com/vllm-project/vllm/commit/be920925dbc4f1c7583f5bf653c6c7a4e601d67b)

- **作者**: Shunyu Yu
- **时间**: 2026-12-02T08:03:36Z
- **提交信息**: [Bugfix][LoRA] Avoid leaking CPU cache pin when GPU pin_adapter fails (#71201)

Signed-off-by: Shunyu Yu <s362yu@uwaterloo.ca>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f1e1419](https://github.com/vllm-project/vllm/commit/f1e14197016785b1a43c769c3b3987aa84da61c1)

- **作者**: Yuta Kanzawa
- **时间**: 2026-12-02T07:54:35Z
- **提交信息**: [Feature][LoRA] Add SupportsLoRA and tower/connector LoRA for PaddleOCR-VL (#70955)

Signed-off-by: ytknzw <7210163+ytknzw@users.noreply.github.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9a4e5c1](https://github.com/vllm-project/vllm/commit/9a4e5c1b05c2e9047ab456a2daf13a4624ba4679)

- **作者**: Sage
- **时间**: 2026-12-02T07:48:29Z
- **提交信息**: [Rust Frontend] Add `/v1/messages` support (#64998)

Signed-off-by: Sage Ahrac <sagiahrak@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Robert Shaw <114415538+robertgshaw2-redhat@users.noreply.github.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [643e045](https://github.com/vllm-project/vllm/commit/643e0456e5fc8defdad0625dc68852a6d58009fb)

- **作者**: wangxiaoteng888
- **时间**: 2026-12-02T07:34:02Z
- **提交信息**: [Frontend] Support min_tokens in Responses API (#71191)

Signed-off-by: wangxiaoteng <wangxiaoteng@huawei.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [16463f0](https://github.com/vllm-project/vllm/commit/16463f0f386fe6260fb6c0c037f28f687c8a122b)

- **作者**: xiangdong
- **时间**: 2026-12-02T06:22:14Z
- **提交信息**: [XPU][CI] Add authorized Intel CI commands for pull requests (#70991)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1b7ddf0](https://github.com/vllm-project/vllm/commit/1b7ddf0ef7cf16fe6fd4e6adc7c2a7f596518e84)

- **作者**: Sherif Waly
- **时间**: 2026-12-02T05:56:29Z
- **提交信息**: [Bugfix][KV Offload] Pin shared-prefix junction from SimpleCPUOffload hits (#70936)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>

### [bad5bcf](https://github.com/vllm-project/vllm/commit/bad5bcfc7e7c201e6f4614e5d36a8b019858af66)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-02T05:44:46Z
- **提交信息**: [Misc] Add @pisceskkk to context parallel CODEOWNERS and Active Reviewers (#70972)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1e4fead](https://github.com/vllm-project/vllm/commit/1e4feadd1e15a288fbee92933b884d97de48f83c)

- **作者**: Jee Jee Li
- **时间**: 2026-12-02T05:23:20Z
- **提交信息**: [Bugfix][LoRA] Let platforms defer row-parallel bias until after all-reduce (#70996)

Signed-off-by: bantianyue <bantianyue@gmail.com>
Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [109f1c4](https://github.com/vllm-project/vllm/commit/109f1c4a51376e52010be115bb3744d4037f448d)

- **作者**: Sumanth R Hegde
- **时间**: 2026-12-02T05:22:53Z
- **提交信息**: [Model] Add LoRA support for Reflection Beam (#65764)

Signed-off-by: SumanthRH <sumanthrh@anyscale.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>
Co-authored-by: linitra24 <renshuang.zhou@daocloud.io>

### [5605981](https://github.com/vllm-project/vllm/commit/5605981e23792058144dea0f8ec4e141f57de26b)

- **作者**: stefankoncarevic
- **时间**: 2026-12-02T04:48:40Z
- **提交信息**: [CI][ROCm] Clean up once per file instead of after every test in compile/passes (#71138)

Signed-off-by: Stefan Koncarevic <stefan.koncarevic@amd.com>

### [bf60474](https://github.com/vllm-project/vllm/commit/bf6047487bd35730f1d22c0f74c9609bd3b39505)

- **作者**: AlexHuang
- **时间**: 2026-12-02T04:16:18Z
- **提交信息**: [Perf][KV Offload] Avoid unnecessary store fences during async loads (#68860)

Signed-off-by: Alex <alex.tech.lab@outlook.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Grok 4.7 <noreply@cursor.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5fafe9c](https://github.com/vllm-project/vllm/commit/5fafe9cda8b46b8a157786eb3fe67d0f1a8e2597)

- **作者**: Oliver Yu
- **时间**: 2026-12-02T03:41:20Z
- **提交信息**: [ROCm][Perf] Add MI325X TP4 FP8 fused MoE config for Qwen3.8-Flash-Next (#64662)

Signed-off-by: Oliver Yu <tc3oliver@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1da077f](https://github.com/vllm-project/vllm/commit/1da077fd14d47ca4e82d2329d22891b9c8a24ffc)

- **作者**: Qi Wang
- **时间**: 2026-12-02T02:42:13Z
- **提交信息**: [Feature][EC] Publish CPU-tier encoder cache events from ECCPUConnector (#70932)

Signed-off-by: furionw <qiwa@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9db909c](https://github.com/vllm-project/vllm/commit/9db909cc8352ab62315914ec29d86b69bb016847)

- **作者**: Shanshan Shen
- **时间**: 2026-12-02T01:58:51Z
- **提交信息**: [ROCm][Docker] Install amd-kernels v20261201.00+f59db57 in the vllm-openai image (#70981)

Signed-off-by: shen-shanshan <467638484@qq.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [ad1b88f](https://github.com/vllm-project/vllm/commit/ad1b88ff18cbc13eb86d7468cb77b5a48d3112ec)

- **作者**: Wentao Ye
- **时间**: 2026-12-02T01:30:16Z
- **提交信息**: [Perf][GLM-5.3-Flash] Enable full specialized decode on Hopper, 11.8%~12.0% E2E Throughput Improvement (#70003)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [24e6c76](https://github.com/vllm-project/vllm/commit/24e6c762001615ae2f48512cdaf56869c166aab7)

- **作者**: Junpu Yu
- **时间**: 2026-12-02T00:37:50Z
- **提交信息**: [Bugfix][Multimodal] Return 422 when a media URL is unreachable after retries (#63916)

Signed-off-by: David Yu <davidyu@nvidia.com>
Signed-off-by: Junpu Yu <davidyu@nvidia.com>
Signed-off-by: Aaron Pham <contact@aarnphm.xyz>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [27e7332](https://github.com/vllm-project/vllm/commit/27e73326be8aa7790bafbf3cd03098abc9d527fb)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-02T00:21:42Z
- **提交信息**: [ROCm][CI] Allow for BF16 reference rounding in scheduling accuracy checks (#70456)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4a85bfb](https://github.com/vllm-project/vllm/commit/4a85bfb13860c52a3c94c4221a6794d22eef0681)

- **作者**: liuzhenwei
- **时间**: 2026-12-02T00:18:24Z
- **提交信息**: [XPU] Enable UCX ze_ipc for NIXL KV transfer (#60025)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-03
**监控日期**: 2026-12-02
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8078
- **最后更新**: 2026-12-02T23:50:45Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 3
- **主要提交者**: wangyu, Kevin H. Luu, Hongsheng Liu

## AI分析总结

# vllm-omni 昨日提交分析（3 条记录）

## 1. 主要更新类型
本次提交以**基础设施维护**为主，无新功能或性能优化：
- **CI/Build 修复**：2 条，涉及 CI 作业认证与 ARM64 发布镜像的 wheel 元数据修复。
- **文档更新**：1 条，为 v0.34.0 版本更新发布与升级文档。

## 2. 关键变更点及与项目方向的关系
- **恢复隔离 H100/L4 作业的 HF 认证**（#11551）：修复了 GPU 隔离环境下 HuggingFace 模型/数据集下载鉴权失败的问题。omni 多模态模型（如音频、图像、视频模型）通常需从 HF 拉取权重与 tokenizer，认证缺失会直接阻塞多卡并行的 CI 验证流程。
- **修复 ARM64 镜像 cuSPARSELt wheel 元数据**（#11420）：cuSPARSELt 是稀疏矩阵运算加速库，元数据损坏会导致依赖解析失败，影响 ARM64（如 Ampere/Graviton 类服务器）上推理部署的可安装性，与项目"cheap serving"的低成本、多平台目标直接相关。
- **v0.34.0 发布/升级文档**（#11248）：完善版本迭代的用户迁移指引，降低社区升级成本。

## 3. 对项目的影响与潜在意义
- **提升 CI 稳定性与发布质量**：认证与镜像修复减少了"绿变红"的假失败，使多模态模型在异构 GPU（H100 训练级、L4 推理级）上的回归测试更可信。
- **扩大硬件覆盖**：ARM64 镜像修复意味着项目能在更多边缘/低成本服务器上开箱即用，契合 README 中 "for everyone" 的普惠定位。
- **规范版本管理**：发布文档跟进表明项目进入稳定节奏的版本迭代，利于企业用户规划升级路径。

## 4. 值得关注的技术点
- **GPU 隔离作业中的密钥注入模式**：CI 在容器级隔离下仍需安全传递 HF token，涉及 secrets 的作用域管理。
- **cuSPARSELt 与 wheel 元数据（METADATA/WHEEL）一致性**：自定义构建流程中依赖声明的可复现性问题，是 ARM64 交叉构建的常见坑。
- **多 GPU 型号矩阵测试**（H100 vs L4）：说明项目针对不同算力档位的推理场景分别做验证。

## 5. 对项目发展的整体影响
这些提交属于**工程健康度建设**，虽不直接扩展 omni-modality 能力，但为后续功能开发铺路：稳定的 CI 是多模态模型持续集成的前提，跨平台镜像修复保障了"easy, fast, cheap"的分发承诺，而发布文档的及时更新则强化了社区信任。整体上，它们反映出项目从功能扩张期转向**生产就绪与生态打磨期**，为吸引更多推理场景用户和贡献者打下基础。

## 详细提交记录

### [c82879c](https://github.com/vllm-project/vllm-omni/commit/c82879c8d712ff97d26faee80fc2b1001ae18eb9)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-02T10:57:04Z
- **提交信息**: [CI/Build] Restore HF authentication for isolated H100 and L4 jobs (#11551)

Signed-off-by: khluu <khluu000@gmail.com>

### [f0e6d4e](https://github.com/vllm-project/vllm-omni/commit/f0e6d4ec7ba43449a6686a968c82c1603fd5eb3c)

- **作者**: wangyu
- **时间**: 2026-12-02T06:18:23Z
- **提交信息**: [CI/Build] Repair cuSPARSELt wheel metadata in ARM64 release images (#11420)

Signed-off-by: yenuo26 <410167048@qq.com>

### [6021062](https://github.com/vllm-project/vllm-omni/commit/60210628e2e9d76467db68e53381d69bddff37a1)

- **作者**: Hongsheng Liu
- **时间**: 2026-12-02T04:29:31Z
- **提交信息**: [Doc] Update release and upgrade docs for v0.34.0 (#11248)

Signed-off-by: Hongsheng Liu <liuhongsheng4@huawei.com>

---
