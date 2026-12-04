# GitHub Stars 合并报告 - 2026-12-03

**合并日期**: 2026-12-04
**监控日期**: 2026-12-03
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


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2322
- **最后更新**: 2026-12-04T03:38:19Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 2
- **主要提交者**: Coach257, whzhang

## AI分析总结

# VeOmni 昨日提交分析（第 1/1 批）

## 1. 主要更新类型
- **性能优化**：跳过 NPU MoE grouped matmul 中未使用的梯度计算
- **功能新增**：SeedOmni 支持 DeepSeek-V4.1-Flash 训练
- **Bug 修复 / 稳定性增强**：确保全量确定性可覆盖 FlashAttention，并引入严格模式

## 2. 关键变更点及与项目方向的关系
- **NPU MoE 梯度跳过**：直接服务于项目核心目标——以"模型为中心的分布式配方"高效扩展多模态训练。MoE 是 VeOmni 支持的关键架构之一，而 NPU 是其多后端算力生态的重要组成。跳过无用梯度能显著降低显存与计算开销，属于典型的"分布式训练配方"层面的性能调优。
- **DeepSeek-V4.1-Flash 支持**：将 SeedOmni 的模型覆盖范围扩展到 DeepSeek 最新的轻量/加速版本，契合 README 中"Scaling Any Modality Model Training"的愿景，也体现了项目作为模型配方库（Recipe Zoo）持续吸纳前沿模型的定位。
- **确定性与严格模式**：通过让全量确定性真正触达 FlashAttention 并提供 strict 开关，解决了长序列/多模态训练中常见的非确定性来源，属于工程可靠性与可复现性的基础设施补强。

## 3. 对项目的影响和潜在意义
- 性能与显存收益直接转化为训练吞吐提升，降低大规模 MoE 训练的资源门槛。
- 新模型接入使社区与企业用户能开箱即用地在 VeOmni 上微调/预训练 DeepSeek 系列，扩大了项目的实用生态。
- 确定性修复提升了实验可复现性，对研究型用户和分布式调试场景意义重大，长期看有助于建立"可靠配方库"的声誉。

## 4. 值得关注的技术点
- **FlashAttention 的确定性语义**：注意力算子内部的原子加法与非确定归约是典型非确定来源，修复说明项目深入到了算子级别而非仅框架层。
- **严格模式（strict mode）设计**：以开关形式暴露，兼顾"默认高性能"与"需要复现时严格确定性"的权衡，是成熟工程实践。
- **MoE grouped matmul 的梯度稀疏性利用**：仅计算实际参与路由的专家梯度，是稀疏激活模型训练的通用优化手法，在 NPU 后端上实现更具挑战性。

## 5. 结合 README 背景的项目发展影响
VeOmni 定位为"任意模态模型训练的分布式配方库"，这三条提交分别从**性能（NPU MoE 优化）、广度（新模型接入）、可靠性（确定性修复）**三个维度强化了这一目标，形成"跑得快、跑得广、跑得稳"的协同推进。同时，多个提交带有 Cursor 协作痕迹，反映了项目正积极采用 AI 辅助开发流程，这与 README 展示的文档化、模块化架构相呼应，预示着后续配方与后端支持可能以更快节奏迭代。整体而言，这些变更标志着 VeOmni 从"架构搭建期"向"生产级可用与生态扩展期"稳步过渡，巩固了其在多模态分布式训练开源生态中的竞争地位。

## 详细提交记录

### [60129c2](https://github.com/ByteDance-Seed/VeOmni/commit/60129c2b8f19b341c95257fca13c41bc3f5758bb)

- **作者**: whzhang
- **时间**: 2026-12-03T14:46:33Z
- **提交信息**: [ops, perf] feat: skip unused NPU MoE grouped matmul gradients (#1518)

### [cc0cb2e](https://github.com/ByteDance-Seed/VeOmni/commit/cc0cb2eebf1fb63c222e7367b727f6a31aae31e8)

- **作者**: Coach257
- **时间**: 2026-12-03T06:29:34Z
- **提交信息**: [omni, model, config, docs] feat: support DeepSeek-V4.1-Flash training in SeedOmni (#1502)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [05a3455](https://github.com/ByteDance-Seed/VeOmni/commit/05a345579b2949aa663ec9511641f38fa81fd879)

- **作者**: Coach257
- **时间**: 2026-12-03T06:17:26Z
- **提交信息**: [ops, misc] fix: make full determinism reach FlashAttention and add a strict mode (#1530)

Co-authored-by: Cursor <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3055
- **最后更新**: 2026-12-03T17:23:48Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2353
- **最后更新**: 2026-12-04T08:42:56Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Bubbliiiing

## AI分析总结

## 提交分析：aigc-apps/VideoX-Fun 昨日提交（第1/1批）

**提交**：`5ee6575` — Update Minimax-H3 Image (#536)

---

### 1. 主要更新类型
- **资源/素材更新**（非代码逻辑变更）：更新与 Minimax-H3 相关的图像资源文件，属于仓库资源维护类提交。

### 2. 关键变更点及与项目整体方向的关系
- 变更聚焦于 "Minimax-H3" 相关图片素材的替换或补充（很可能用于 README、文档示例或模型展示图）。
- VideoX-Fun 是阿里 PAI 团队的 AIGC 视频生成应用集合（含 CogVideoX-Fun、Wan-Fun 等），项目持续集成新的视频/图像生成模型生态。此次更新表明项目正在**跟进或集成 Minimax 系列模型相关内容**，与项目"多模型 AIGC 应用汇聚"的方向一致。
- 提交以 PR (#536) 形式合入，说明项目仍保持活跃的社区/内部协作流程。

### 3. 对项目的影响和潜在意义
- **直接影响有限**：仅涉及图片资源，不改变功能、性能或依赖，风险极低。
- **间接意义明确**：项目文档/展示层正在为 Minimax 相关内容做准备或修正，可能预示后续会有对应的模型集成、Demo 更新或 README 说明跟进，是模型生态扩展的"前哨"信号。
- 保持展示素材准确，有助于用户正确理解各模型能力，提升项目专业度。

### 4. 值得关注的技术点
- 需关注 Minimax-H3 图片的**用途位置**（README 徽章/示例图、HuggingFace Space 截图，或新模型卡片），这决定它是纯文档更新还是新功能的铺垫。
- 关注同一时期是否有配套的配置文件、权重引用或推理代码提交，以判断 Minimax 集成是否在推进中。
- 图片资源更新也提示项目可能存在多语言 README（中/英/日）同步维护的需求，需注意资源引用的一致性。

### 5. 基于 README 背景对项目发展的影响
- 从 README 可见，VideoX-Fun 的核心目标是提供 CogVideoX-Fun、Wan-Fun 等**开箱即用的视频生成 Fun 系列模型**，并通过 HuggingFace Spaces 提供在线体验。项目按模型系列组织，扩展性强。
- 此次 Minimax-H3 图片更新说明项目维护者在**持续刷新对外展示内容**，既可能是在修正现有文档错误，也可能是为引入新的模型/应用条目做素材准备。
- 总体而言，这是一个低风险、低复杂度的维护性提交，但作为"信号"，它提示关注者留意 Minimax 相关功能是否会在后续提交中落地——若落地，将扩展 VideoX-Fun 的模型覆盖面，进一步巩固其作为多模型 AIGC 视频应用聚合平台的定位。

## 详细提交记录

### [5ee6575](https://github.com/aigc-apps/VideoX-Fun/commit/5ee65758c09e5d7a4eea5b4d924dd4d35db6bd23)

- **作者**: Bubbliiiing
- **时间**: 2026-12-03T10:57:23Z
- **提交信息**: Update Minimax-H3 Image (#536)

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7059
- **最后更新**: 2026-12-04T06:56:42Z

## 提交统计

- **昨日提交总数**: 37
- **提交者数量**: 24
- **主要提交者**: ShawRong, eigen, xueweilnvidia

## AI分析总结

# FlashInfer 昨日提交合并分析

## 一、主要更新类型

昨日更新以 **Bug 修复与正确性** 为主线，同时推进 **性能优化**（MoE 内核、尾声调优、编译缓存）与 **功能扩展**（跨主机大 EP、新架构后端、低比特配方），并辅以 CI/版本维护（升至 0.7.7）。

## 二、关键变更

- **批不变性主线**：为 batch-invariant 注意力补全 fp8/NVFP4 KV cache、NVFP4 4over6 六类配方、KDA 多 token 投机解码验证；修复 MoE finalize 小批量求和顺序、key ranges 下 NaN 泄漏至输出等问题，使量化、注意力、MoE 在不同批划分下逐比特一致。
- **竞态与可靠性**：修复 Autotuner 缓存一致性（默认 tactic 变化、多 rank winner 残留）、JIT 产物下载锁超时由 30s 提至 900s、prefill 异步 H2D 用双缓冲加惰性 `event.query()` 消除元数据覆盖损坏、SM100/103 权重对齐由 16 字节提至 32 字节、CUDA Graph 掩码字段设备端填充。
- **MoE 性能优化**：SM120 MegaMoE 内核从单机 EP≤8 扩展到跨主机 32 ranks——主机内走 P2P、跨机走 NCCL GIN，每 rank token 上限从 128 提至 224，EP8 较 main 提速 1.2–1.75×，EP16 比 cake 快 1.3–2.3×；CuTe-DSL NVFP4 MoE 的 FC2 尾声新增 swizzled raster、专职 store warp、L2 hint 三类可选策略，自动调优器扩充 8 个候选，40k–80k 大 batch 提速 1.16–1.29×；MoE 五内核降为三内核并打通 PDL，选择性 MQA TopK 分级策略。
- **架构覆盖**：新增 SM107 FP8 QSA Triton 后端、SM90 稀疏 MLA decode、SM103 MSA 块稀疏后端；firefly NVFP4 MoE 落地 Rubin，引入按 die 划分的 locality-domain 权重；CUTLASS DSL 4.9 双 API 兼容。
- **编译与工程化**：GEMM 磁盘缓存与无 CUDA 上下文的并行预编译（解决 vLLM 调优约 95% 耗时在编译的问题）、Cake hybrid prefill 在 GB300/B200 部分负载提速至 1.9×；`backend="auto"/"specialized"` 统一路由、MoE knobs 语义统一（`knobs=None` 为破坏性变更）、CUDA 13.5 测试矩阵与架构守卫；修复 Bot 消毒器测试，将 AI 范围测试模式扩大到 `test_ai*.py`，使此前仅导入未执行的选择器测试真正运行。

## 三、项目影响

这批工作表明 FlashInfer 正从"追求极致性能"转向**性能与生产可靠性并重**：调优缓存、并发下载、异步拷贝、对齐校验等真实部署才会暴露的问题集中修复，显著降低多进程、多 rank、多 GPU 部署的踩坑率。批不变性覆盖量化、递归核、注意力、投机解码与 MoE 全链路，形成可验证的确定性推理规范；编译缓存与 CI 完善大幅改善冷启动体验。大 EP 支持使 MoE 内核覆盖 DeepSeek-V4.1-Flash、GLM-5.3-Flash 等多机大模型部署场景，从实验室级扩展到生产级分布式推理；FC2 尾声优化与 autotuner 候选扩充降低手动调参成本。Cake 后端对 cuDNN 的持平或超越、Rubin/Blackwell 支持与低比特路径补全，巩固了其作为可替代 cuDNN、支撑 RL rollout 与主流 serving 栈（vLLM、SGLang）的生产级推理后端地位。所有性能优化均附带严谨对照基准（RTX 6000D、B300 实测、逐 CTA 时间戳对比），体现可复现基准驱动内核演进的工程风格。

## 四、值得关注的技术点

- **"类即配方"设计**：将内核每条浮点运算、求和顺序、平局规则固化为类常量，使 Python 参考实现可比特级复现内核行为。
- **对齐约束应按访问路径设定**：TMA 数据类型要求 32 字节对齐，且大缓冲区的偏移视图会绕过朴素检查。
- **fast-math 与量化的冲突**：MXFP8 块缩放中刷零导致量化错误，改用位操作取字节解决。
- **CUDA Graph 计划器系统性风险**：主机端推导设备字段而不回读，易产生默认零值或 NaN 泄漏。
- **nosync 触发条件**：`max_tokens_per_expert`（默认 128）与 `max_tokens_per_rank`（默认 224）构成双门槛调度；L2 hint 需与 fused finalize + bf16 输出绑定，内存层级优化依赖数据流形态；尾声 tactic 以可选第 4 元素编码，保持调优接口向后兼容。
- **Agent 生成内核成为常态交付方式**，经严格 allowlist 纳入默认候选并参与自动调优，配合分层 experimental 目录保障主干稳定。

## 详细提交记录

### [18b6210](https://github.com/flashinfer-ai/flashinfer/commit/18b621082f9b3d9cf0911160dd2031883dc977f0)

- **作者**: losewayy
- **时间**: 2026-12-03T23:17:32Z
- **提交信息**: fix(autotuner): retune when the v2 default runner changes (#9318)

<!-- .github/pull_request_template.md -->

## 📌 Description

In multi-runner `autotune_v2()` tuning, the first runner's default
tactic participates in the comparison. Reordering `[A, B]` to `[B, A]`
leaves the runner set unchanged but changes the default, so a cached
winner can skip measuring B's default.

Record the compared default alongside the runner coverage. If the
current default was missing from the cached comparison, tune again; an
unchanged default still hits the cache. Lookup-only replay and v1 tuning
keep their existing behavior.

## 🔍 Related Issues

Follow-up to the [v2 default runner
finding](https://github.com/flashinfer-ai/flashinfer/pull/9144#discussion_r4505221292).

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
reviewers may adjust): `tests/autotuner/test_autotune_cache_v2.py
tests/cpu/autotuner/test_autotuner_configs.py`

Verified locally with CPU tensors and controlled timings across
`test_autotune_cache_v2.py` and `test_autotuner_configs.py`, covering
warm in-memory reuse, managed-cache reload, and subsequent re-tuning
cache hits. Native GPU profiling was not run locally.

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

After upgrading, existing v2 multi-runner cache entries re-profile once
to measure the current default, and cache entries written since #9289
for runners with a tactic pool also re-profile once under `autotune()`.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Improvements**
* In supported v2 workflows, autotuning can compare a runner’s default
tactic with other candidates, including when runner order changes.
* Candidate coverage accounts for runner-order changes, allowing the
current first runner’s default tactic to be profiled when needed.
* Valid cached selections are reused without repeat profiling, and
persisted selections remain available after cache reloads. Legacy
storage behavior remains unchanged.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [f5eb6df](https://github.com/flashinfer-ai/flashinfer/commit/f5eb6dffea70bcf9a080e5c456cf2ef8f32e4d05)

- **作者**: Vincent
- **时间**: 2026-12-03T23:15:20Z
- **提交信息**: feat(batch_invariant): fp8 and NVFP4 KV caches for the batch-invariant attention class (#9290)

## 📌 Description

This PR adds fp8 and NVFP4 KV caches to the batch-invariant attention
class of #8590. `BatchDecodeWithPagedKVCacheWrapper`,
`BatchPrefillWithPagedKVCacheWrapper` and
`BatchPrefillWithRaggedKVCacheWrapper` with `batch_invariant=True`
accept `kv_data_type` `torch.float8_e4m3fn` / `torch.float8_e5m2`
(per-tensor `k_scale` / `v_scale`, or per-(token, head) scales with
`use_token_head_sf=True`) and the packed NVFP4 cache (`torch.uint8` with
e4m3 block scales in `kv_cache_sf`), in the forms the non-invariant
wrappers take. A reviewer's guide is in the first comment.

**Why.** RL rollouts: an fp8 cache holds twice the tokens of a bf16 one
(NVFP4 about 3.5 times), and until now a low-bit rollout had no
batch-invariant kernel, so its log-probs could not be recomputed bit for
bit.

**The classes.** One class per (head dim, KV format, mask mode); the
three wrappers compute one class. The dataflow is the bf16 class's; only
leaves and scales change.

| class | K / V leaves | where the scales enter |
|---|---|---|
| `attention.e4m3kv`, `attention.e5m2kv` | the fp8 value widened to bf16
exactly (a bit movement) | `k_scale` inside the one host constant `c =
fp32(sm_scale * k_scale * log2 e)`; one `mul.rn` by `v_scale` before the
single output rounding |
| `attention.nvfp4kv` | e2m1 value times its e4m3 block scale, an exact
bf16 value | as above |
| `attention.e4m3kv_th`, `attention.e5m2kv_th` | the fp8 value widened
exactly | once per key: the score times `k_sf_j` before the softmax
step; the softmax weight times `v_sf_j` before the bf16 rounding of the
PV operand; the normaliser adds the unscaled weights |

The products stay the bf16 class's bf16 MMAs with fp32 accumulation. The
kernels are a `kv_fmt` variant of the row body with a conversion stage
(TMA stages the raw bytes, six warps convert them into the bf16 ring);
the value scale is applied in one place, `fixup.finish`.
`fingerprint(<wrapper>, head_dim=, causal=, kv_dtype=[,
use_token_head_sf=True])` names a class. A paged NVFP4 cache's V block
scales have two layouts the bytes cannot tell apart, so the caller
states one with the keyword-only `plan(v_sf_swizzled=)`.

**Unchanged for bf16.** The bf16 class, its terms and every fingerprint
`main` pins are unchanged, and `main`'s suites pass unmodified. The bf16
outputs and LSEs are bit-identical to `main`'s on B300 and GB300: 618
eager digests (both mask modes, custom masks, key ranges, sliding
windows, small pages and the gather body; LSE, sinks) and 186 graph-mode
replays. The bf16 kernels take a value scale and two placeholder scale
operands they ignore, so their SASS is not byte-identical to `main`'s.
Their timing is unchanged: against `main` on B300, 60 bf16 shapes
(prefill, masked prefill, decode, page sizes 1 to 16, GQA groups 2 to
16, three head dims) run within noise, median time ratios 0.996 to
1.012.

**Composition with what `main` gained while this PR was open.** Each was
merged as the union of the two changes, with no kernel design.

- *Non-causal mode (#9285), LSE output and sinks (#9683).* All five
low-bit classes have both modes and both members. No value scale enters
`(m, l)`; with sinks `v_scale` multiplies the output once, after the
sink's normaliser.
- *CUDA graphs and serving call shapes (#9747, #10178).* All five
classes run under `use_cuda_graph=True` with the bits of an eager call.
The KV dtype and scale layout are frozen at the first plan. The
per-tensor `k_scale` / `v_scale` are launch constants, as `sm_scale` is
on `main`: a later `run()` with another value raises instead of
replaying the old one.
- *Small-page load path and the gather decode body (#9796).* Both are
bf16-only. A low-bit kernel keeps its own load path at every page size
(raw bytes staged, then converted into the ring) and a low-bit plan is
always the row body. Page sizes 1 and 4 give the bits of page 16.
- *Custom masks and key ranges (#9750).* bf16-KV classes only. With a
low-bit cache, `custom_mask` / `packed_custom_mask` and the ranges
wrapper raise `BatchInvariantUnsupportedError` at plan time, eagerly and
under graphs, before anything is written; a refused replan keeps the
last plan.
- *Sliding-window value rows (#10228, #10257).* The V rows before a
unit's first visible key are zeroed in the bf16 ring after the
conversion stage, so a NaN code or scale in a page before the window
reaches no output, for all low-bit formats.

Receipts: 33 class and 150 member fingerprints, pinned and unchanged by
the merges and by the review fixes. The low-bit eager outputs are
bit-identical to the previously pushed head `5d461e030` (405 digests per
platform, plus 150 under sliding windows).

**Review fixes.** Each warpgroup of a low-bit kernel asks for one
register count (no output bit changes); NVFP4 storage dtypes are checked
before the byte views; an output or workspace sharing bytes with a scale
tensor raises; `workspace_size(kv_data_type=)` sizes the low-bit plan.
The bf16 class's `sm_scale` rule is `main`'s (a nonzero constant); the
low-bit classes require a normal constant.

**Performance** (B300, speed relative to the bf16 batch-invariant class
on the same shapes; eager plans, measured before the last merges of
`main`, outputs bit-identical since; graph-mode low-bit wrappers not
measured):

| KV format, head dim | prefill | decode |
|---|---|---|
| e4m3, 64 | 0.74x-0.93x | 0.77x-1.00x |
| e4m3, 128 | 0.71x-0.92x | 0.85x-1.13x |
| e4m3, 256 | 0.47x-0.63x | 0.47x-0.72x |
| NVFP4, 64 / 128 | 0.47x-0.71x | 0.40x-0.82x |
| NVFP4, 256 | 0.32x-0.45x | 0.33x-0.56x |

e5m2 equals e4m3 within noise. Against the non-invariant `fa2` fp8-KV
path, e4m3 at head dim 128 runs prefill at 2.35x-2.94x and decode at
0.93x-1.20x.

**Known limits.** Low-bit caches run the row body only (no Swaps or
gather decode body, no paired placement, no split placement at small
pages) and have no custom masks or key ranges. Per-tensor scales cannot
change under one graph-mode wrapper. An fp8 query is refused. A trainer
reproduces a rollout by calling the same class on the same bytes and
scales.

## 🔍 Related Issues

Follows #8590 (the attention class) and #8361 (the mode); composes with
#9285, #9683, #9747, #10178, #9796, #9750 and #10228.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --files
<changed files>` and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed. Bitwise oracles: each
low-bit class with unit value scales equals the bf16 class over its
exact leaves (output, LSE, sinks, both modes, short windows); every
finite fp8 and NVFP4 code; the CPU specification for the token-head
classes; graph replays equal to an eager wrapper. Then the bf16 suite's
invariances and every refusal.
- [x] All tests are passing, CuTe DSL 4.8.1, passed / total. Head
`c415949de` (merged with `main` at #10257). The table is the run on
`4688d3fa4`; the one commit after it changes one test file, and
`..._lowbit_kv.py` was re-run on `c415949de`:

  | suite | SM103, B300 | SM103, GB300 |
  |---|---|---|
| `test_batch_invariant_attention.py` (`main`'s: eager, LSE, sinks,
masks, windows, CUDA graphs) | 604 / 607, 3 skipped | 604 / 607, 3
skipped |
| `..._call_shape.py`, `..._gather.py`, `..._ranges.py`,
`..._spec_verify.py` (`main`'s) | 610 / 611, 1 skipped | 610 / 611, 1
skipped |
  | `..._lowbit_kv.py` | 149 / 149 | 149 / 149 |
  | `..._token_head_sf.py` | 91 / 91 | 91 / 91 |
  | `..._lowbit_noncausal.py` | 107 / 107 | 107 / 107 |
  | `..._lowbit_members.py` | 54 / 54 | 54 / 54 |
  | `..._lowbit_graph.py` | 86 / 86 | 86 / 86 |
| `..._lowbit_keysets.py` (new: low-bit x masks / ranges refusals) | 18
/ 18 | 18 / 18 |
| `tests/batch_invariant/` without the Lean steps | 111 passed, 21
skipped | 111 passed, 21 skipped |
| Lean: regenerated cases, `lake build`, conformance, axioms | 11 / 11
with `lake` | not run (no toolchain) |
| `tests/cpu/gemm/test_batch_invariant_jit_cache.py` | 11 / 11 | 11 / 11
|

On both platforms the low-bit outputs are bit-identical to `5d461e030`
and all 288 attention fingerprints are unchanged. The tree before the
last merge (`22af2bb14`, `main` at #9750) passed the same suites and bit
gates on both.

SM100, GB200: not run on this head yet (the cluster did not complete a
session after its maintenance window); the head `c97e07d77` (before the
merges with #9796, #9750 and #10228) passed there.

SM107 (Vera Rubin NVL72): not run on this head outside CI. The head
`0782be064`, before the merge with #9747, passed there.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [13d8688](https://github.com/flashinfer-ai/flashinfer/commit/13d86882860f431c147ed4904725496cb72e41dd)

- **作者**: Jimmy Zhou
- **时间**: 2026-12-03T23:15:11Z
- **提交信息**: fix(jit): wait for a concurrent artifact download instead of timing out (#9851)

## 📌 Description

When several processes need the same cubin artifact that is not cached
yet, all but one of them can fail with an empty result. For the
trtllm-gen fused-MoE module this surfaces as `AssertionError:
flashinferMetaInfo.h not found`.

**Problem.** `download_file()` lets one process download a file under a
file lock. The others wait on that lock, but only for 30 s
(`lock_timeout=30`). After that they log `Failed to acquire lock` and
return. `get_artifact()` then reads a file that does not exist yet and
returns `b""`. In the two CI failures we traced, the header download
took 104 s and 170 s. Every waiting process gave up at 30 s and failed,
while the first process finished the download a minute or two later.
Multi-GPU serving that JIT-builds the module on first use with a cold
cache can hit the same thing.

The publish itself is already atomic (temp file + `os.replace` under the
lock), so the fix is only about how long waiters wait.

**Fix.** Wait long enough for a concurrent download, but not forever.
`lock_timeout` now defaults to `None`, resolved at call time to
`DOWNLOAD_LOCK_TIMEOUT_SECONDS = 900`: about 5x the slowest download we
traced. A waiter blocks until the downloading process publishes the file
or releases the lock. Once it gets the lock it already verifies the
checksum and reuses the file instead of downloading again. A dead holder
releases the lock through the OS. A holder that is alive but stuck, for
example on a stalled network filesystem or in another job sharing the
cache directory, now ends in the existing `Failed to acquire lock` error
after 900 s instead of hanging the waiter. Callers can still pass a
negative value to wait indefinitely.

**Test.** In `tests/infra/test_artifacts.py`:
- `test_get_artifact_waits_for_slow_concurrent_download` holds one
download mid-flight and checks that a concurrent cache miss gets the
file instead of empty bytes. It fails before the fix.
- `test_get_artifact_lock_wait_is_bounded` keeps the holder stuck past a
shrunk lock timeout and checks that the waiter returns empty bytes
within the bound instead of hanging.
- `test_download_lock_timeout_default_is_bounded` checks the default is
finite.

All 27 tests in the file pass on CPU.

## 🔍 Related Issues

Fixes the intermittent
`tests/utils/test_gen_module_symlink_race_condition.py::test_gen_fused_moe_symlink_race_condition`
failure. The same code path exists in v0.7.5.

## 🚀 Pull Request Checklist

- [x] Pre-commit hooks pass.
- [x] `tests/infra/test_artifacts.py` passes (25 tests, CPU).
- [ ] Scoped CI including the GPU race test.

## Reviewer Notes

Behavior change: waiters now wait up to 900 s for a concurrent download
(was 30 s), then fail as before. The three other callers that rely on
the default (`artifacts.py` x2, `attention/cute_dsl/fmha.py`) get the
same change. Cherry-pick candidate for v0.7.6.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Artifact downloads now wait up to 15 minutes by default for another
request to finish downloading the same artifact, instead of timing out
after 30 seconds. Concurrent requests can reuse the completed download,
reducing failures when downloads take longer than expected.
* A negative lock timeout now allows waiting indefinitely for another
download to finish.
* **Tests**
* Added coverage for concurrent artifact requests, download-lock
timeouts, cache reuse, and the default wait duration.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Vincent <34876120+Vinnie6167@users.noreply.github.com>

### [b7ab4fb](https://github.com/flashinfer-ai/flashinfer/commit/b7ab4fb2da772ac88c8283c65bfd354dc494afe7)

- **作者**: losewayy
- **时间**: 2026-12-03T23:15:02Z
- **提交信息**: fix(autotuner): retire group-rejected winners before serving (#9317)

<!-- .github/pull_request_template.md -->

## 📌 Description

When ranks disagree on the final autotuned selection, `choose_one()`
falls back to the default on every rank, yet any winner published
earlier for that bucket stays in the cache. A later serving lookup can
then use the rejected winner on one rank and the default on another.

When the ranks fall back, retire the affected cache entries. For a
rejected bucket, serving skips rejected entries even if their files
survive a reload. This does not affect unrelated single-process tuning.
If the ranks agree on a later tune, clear the rejection for the
requested bucket. Publishing a new winner in another bucket clears only
that winner’s own marker. Serving still performs no collectives.

## 🔍 Related Issues

Follow-up to the [post-tuning cache handoff
finding](https://github.com/flashinfer-ai/flashinfer/pull/9144#discussion_r4505526568).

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
reviewers may adjust):
`tests/cpu/autotuner/test_autotuner_distributed.py
tests/autotuner/test_autotuner_core.py`

Verified locally with CPU tensors and 2- and 4-process Gloo groups
across `test_autotuner_distributed.py` and the rejection checks in
`test_autotuner_core.py`, including managed-cache reload, runner-hash
alias retirement, and re-tuning a rejected bucket. Native multi-GPU
serving was not run locally.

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

A later tune can profile a rejected bucket again, and agreed winners
remain reusable.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Distributed tuning now handles disagreements about cached selections
more reliably, allowing affected profiles to be retuned while keeping
unaffected bucket profiles available.
* Lookups no longer use a cached selection from another bucket when the
requested bucket’s selection has been rejected.
* Profiles that are successfully tuned or confirmed by the group can be
used in subsequent lookups, and clearing the cache resets related
selection state.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [4e04d0d](https://github.com/flashinfer-ai/flashinfer/commit/4e04d0d1985f49f3409f1705fb3905cb97c9c8c6)

- **作者**: Yuxian Qiu
- **时间**: 2026-12-03T23:12:13Z
- **提交信息**: fix(prims-ts): support the CUTLASS DSL 4.9 tree-walking Task API in attention kernels (#9647)

<!-- .github/pull_request_template.md -->

## 📌 Description

CUTLASS DSL 4.9 (public pre-release `nvidia-cutlass-dsl==4.9.0.dev1`)
replaces the captured HEAD/LOOP/TAIL task body with a tree-walking
`Task`: `Task._run_task_body_impl` and `_run_task_body_persistent` are
gone, the body is walked from `Task._run_selected_body`, persistence and
tile skipping become schedule nodes, `StageInfo` no longer carries
`task_cache`, resources no longer record `consumer_work_stage`, and
`MemoryResource.initialize_runtime_state_internal` drops its
`captured_schedule` argument. The 4.9 frontend also rejects calls to
memoized user functions inside staged control flow, and reads of
attributes first assigned inside a traced branch. PrimTS context/decode
FMHA and MLA decode therefore fail to trace on 4.9.

This PR detects the Task API once at import (`TS_TREE_WALKING_TASK` in
`prims_ts/device/task.py`) and keeps the 4.8 path unchanged. On the
tree-walking API:

- `TaskCacheStageInfoMixin` restores `StageInfo.task_cache`, the
HEAD/TAIL loop state that older tasks reported outside the K loop, and
per-work-tile `begin_work_tile` / `end_work_tile` hooks. It reads the
first domain loop's bounds from the schedule when building stage info
and keeps no runtime value on the task, which the tree walker would
thread through its staged loops.
- `consumer_work_stage()` reads the claimed stage from the consumer wait
cursor.
- `runtime_domain_end()` routes static decode and 1-CTA MLA loop ends
through each task's `resolve_domain`, including the flattened per-stage
conversion/transform loops (`domain_scale`).
- Resource runtime initialization omits `captured_schedule`.
- 2-CTA MLA runs every launch shape, static or CLC, through the
queue-driven work-tile loop (`work_tile_region`), including the NVFP4
combined K/V load, and drains output TMA stores in `_drain` for both the
output TMA task and staged BF16 output.
- Decode keeps the 4.8 per-tile behaviour of the removed overrides:
packed-Q bounds refresh, the attention-sink barrier, which tasks without
`skip_if` reach only on tiles the work queue does not skip (the
predicate from #9693), and the compact runtime split-KV coordinate
mapping for the initial work tile.

On both APIs:

- VC-Attention mean-step caches get typed initial values in
`TmemOResource.__init__`.
- The memoized `is_rubin_cute_dsl_available()` probe is evaluated once,
when `device/packing.py` is imported. The NVFP4 converter helpers
(`has_packed_e4m3_e2m1_mul`, MLA's `is_sm107_target`) and
`common/hardware.is_sm107_compile_target` read that value, because they
are evaluated while tracing task bodies. `common/hardware.py` imports it
inside the function, so host modules still load without the CuTe DSL.

Commits: (1) context/decode compatibility (David Clark); (2) MLA task
scheduling; (3) newer task sites; (4) sites present only on `main`; (5)
VC-Attention cache initial values; (6) Rubin probe in the NVFP4 helpers;
(7) a ruff B905 fix in `device/task.py`; (8) the Rubin probe for
`common/hardware.py` (only on `main`); (9) MLA tests that read task
schedules from either Task API; (10) the DeepSeek-V4.1 host fixture,
which must define the compatibility mixin that (2) adds to the 1-CTA MLA
task; (11) reading the domain-loop bounds from the schedule instead of
caching them on the task; (12) restoring `@pytest.mark.arch_blackwell`
on two Sage reference tests; (13) applying #9693's attention-sink
barrier predicate in the 4.9 `_end_work_tile` hook; (14) reading the
claimed raw stage through `consumer_work_stage()` in the D512 fast SMEM
NVFP4 transform that #9771 added; (15) keeping the optional visible-K
end that #9846 added to the 2-CTA MLA work tile on the non-persistent
next tile, which the 4.9 work-tile loop carries; (16) dropping the
leading underscore from the names this PR adds that are not CuTe DSL
hooks, per `docs/code_structure.md`. Before (11), with a runtime loop
end, the cached value failed DSL 4.9 IR verification ("operand does not
dominate this use") for VC-Attention FP8 Q/K context kernels with a
partial K/V tile on SM100. TensorRT-LLM vendors this code; its consumer
PR is NVIDIA/TensorRT-LLM#21151.

Scope: this covers the attention kernels under
`flashinfer/attention/prims_ts`. The batched GEMM/MoE kernels under
`flashinfer/prims_ts/batched_gemm` also fail on 4.9, in their own
source:

- Proxy resources use generic `ProducerWork`, which the tree-walking
runtime rejects.
- `mixed_cga_ts.py` calls the removed `_run_task_body_*`.
- `smem_misc_resources.py` calls the removed
`_get_consumer_var_from_ts`.

They are not changed here. Neither is the QK-MXFP8 context schedule
(#7509). It acquires the peer S slot before writing scale factors to
that slot's TMEM tail and then acquires it again, which 4.9's schedule
verifier rejects as an acquire/commit imbalance.

This PR was prepared with AI assistance (Claude Code) and reviewed by
the author.

## 🔍 Related Issues

- NVIDIA/TensorRT-LLM#21151
- #9806 (merged) fixed
`tests/experimental/test_deepseek_v41_defaults_cpu.py` (#9803); this
head includes it.
- #9982 (merged) moved the PrimTS attention code into `variants/`; this
head is ported onto it.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

The hooks ran on every file this PR changes (`pre-commit run --from-ref
<base> --to-ref HEAD`) and pass.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_attention_ts_decode.py
tests/attention/test_attention_ts_decode_mixed_precision.py
tests/attention/test_attention_ts_context.py
tests/attention/test_attention_ts_context_sage.py
tests/attention/test_attention_ts_sage.py
tests/attention/test_attention_ts_mla_decode.py
tests/attention/test_attention_ts_mla_cp.py
tests/attention/test_attention_ts_sparse_mla.py
tests/attention/test_attention_ts_block_sparse.py
tests/attention/test_attention_ts_features.py
tests/attention/test_attention_ts_vc.py
tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py
tests/attention/test_attention_ts_context_dense_kv_domain.py
tests/experimental/test_deepseek_v41_defaults_cpu.py
tests/experimental/test_deepseek_v41_decode.py
tests/jit/test_prims_ts_mla_prebuild.py`

No tests were added: existing PrimTS tests cover these paths once they
run under DSL 4.9. Two MLA tests are updated to read either Task API,
and one host fixture is updated for the new mixin. Unless CI overrides
the DSL version, `nvidia-cutlass-dsl>=4.8.0` resolves to a 4.8 release
(pip skips the 4.9 pre-release), so CI exercises the 4.8 path.

### Validation

B300 (SM103), NGC PyTorch 26.09 dev container (PyTorch
2.14.0a0+b2c75dd062.nv26.09, Python 3.12), this branch on `PYTHONPATH`,
with the public `nvidia-cutlass-dsl` 4.9.0.dev1 and 4.8.0. Targeted `-k`
selections from the PrimTS suites:

| File | `-k` selection | DSL 4.9.0.dev1 | DSL 4.8.0 |
|---|---|---|---|
| `test_attention_ts_decode.py` | `runtime_split or sink or
window_grouped or persistent_d256 or packed_q or standalone_graph or
(nvfp4 and not mixed_precision) or (mixed_precision and nvfp4kv and
kv2048 and b4)` | 140 passed, 6 skipped | 140 passed, 6 skipped |
| `test_attention_ts_context.py` | `packed_dense or
variable_window_graph or paged_graph_replay or
d256_paged_dense_persistent` | 10 passed | 10 passed |
| `test_attention_ts_context_sage.py` | `matches or prepared or
cold_compile` | 9 passed, 3 skipped | 9 passed, 3 skipped |
| `test_attention_ts_sage.py` | `matches or prepared` | 16 passed, 7
skipped | 16 passed, 7 skipped |
| `test_attention_ts_mla_decode.py` | `nvfp4 or 2cta or packed_q or
graph_reloads` | 42 passed | 42 passed |
| `test_attention_ts_sparse_mla.py` | `d576 or nvfp4 or native_graph` |
131 passed | 131 passed |
| `test_attention_ts_block_sparse.py` | `graph` | 8 passed | 8 passed |

The suite first ran at commit (5). On 4.9 that run failed 48 NVFP4
sparse-MLA cases with `BOUNDARY_MEMOIZED_IN_STAGED_CF`, which commits
(6) and (8) fix; the table counts them as passed from the rerun below.
After (6) and (8):

- The 48 cases pass on 4.9, and one case per affected test function (8)
passes on 4.8.0.
- The decode `nvfp4 and not mixed_precision` selection passes on both
DSLs (38 each).

Commit (7) only adds `strict=True` to a `zip` whose lengths are already
checked equal.

Host-side sweep: I ran the 73 PrimTS-related test files (attention,
batched GEMM/MoE, DeepSeek-V4.1 host fixtures, PrimTS JIT) on an A40,
where kernel tests skip, against both this branch and `main`. `main`
cannot collect the attention tests on 4.9, so `main` on 4.8.0 is the
baseline:

- On 4.8.0, this branch fails exactly the 9 tests `main` fails:
`test_moe_runner_ffi_tensors`, and three decode tests that fail on this
non-Blackwell GPU.
- On 4.9 it fails 10 more, all in the batched GEMM/MoE family described
above. The two MLA tests fixed by (9) failed here before that commit;
with (9) and (10), `test_attention_ts_mla_decode.py` and
`test_deepseek_v41_defaults_cpu.py` pass in full on both DSLs.

At commit (11), DSL 4.9.0.dev1, the same selections: 356 passed, 16
skipped on B300 and 366 passed, 6 skipped on B200 (SM100, where some
Sage cases that skip on SM103 run). Commit (11) changes only
tree-walking code, so the 4.8.0 counts above still apply. TensorRT-LLM's
VSA, sparse-MLA, and attention-backend tests (NVIDIA/TensorRT-LLM#21151)
also pass on B200: on 4.9.0.dev1 at (11), and on 4.8.0 before (11). On
4.9, two VC-Attention backend cases failed before (11).

**At the head (9e569923).** `main` merged #9806 and #9982, which moved
PrimTS attention into one folder per feature. The branch is the same 15
commits ported onto `main` 363fb9f7, plus (16). Each commit adds and
removes the same lines as before, apart from imports and #9982's
renames. Exceptions: (6) and (8) read one import-time probe in
`device/packing.py`, and (16) is the naming change. On B300, same
container:

| File | DSL 4.9.0.dev1 (whole file) | DSL 4.8.0 |
|---|---|---|
| `test_attention_ts_decode.py` | 648 passed | 110 passed (decode
selection above, plus `d512`) |
| `test_attention_ts_decode_mixed_precision.py -k "nvfp4kv and kv2048
and b4"` | 57 passed, 6 skipped | 57 passed, 6 skipped |
| `test_attention_ts_context.py` | 397 passed, 6 failed (QK-MXFP8,
below) | 10 passed (selection) |
| `test_attention_ts_context_sage.py`, `test_attention_ts_sage.py` | 58
passed, 14 skipped | 25 passed, 10 skipped (selections) |
| `test_attention_ts_mla_decode.py` | 199 passed | 42 passed (selection)
|
| `test_attention_ts_sparse_mla.py` | 213 passed | 132 passed
(selection) |
| `test_attention_ts_block_sparse.py` | 241 passed, 1 skipped | 8 passed
(selection) |
| `test_attention_ts_mla_cp.py` | 7 passed | 7 passed |
| `test_attention_ts_features.py` | 21 passed | 21 passed |
| `test_attention_ts_q_token_kv_block_sparse_metadata.py` | 321 passed |
|
| `test_attention_ts_vc.py` | 33 passed, 4 skipped | |
| `test_attention_ts_context_dense_kv_domain.py` | 1 passed | |
| `tests/experimental/test_deepseek_v41_{decode,cache,defaults_cpu}.py`
| 260 passed, 47 skipped | 127 passed, 47 skipped (`decode`, `cache`) |
| `tests/jit/test_prims_ts_mla_prebuild.py` | 7 passed | |

The six context failures are the QK-MXFP8 cases from #7509. On 4.9,
`test_attention_ts_context_mxfp8_qk_plan_contract` fails to compile: the
DSL rejects the MMA task with "per-iteration imbalance — acquire vs
commit (2 vs 1)" on `tmem_sp0`/`tmem_sp1`. The MXFP8 QK step also
acquires the peer S slot, whose TMEM tail holds its scale factors, and
the slot's own acquire then repeats that acquire. The previous head
ab265d56 fails the same way; see Scope. On 4.8, the plan contract passes
on this branch and on `main`. The five accuracy cases build their
`mxfp8_quantize` reference from the installed `flashinfer/data` JIT
sources, so they error the same way on `main` when run from a source
tree.

On an A40, `tests/cpu/prims_ts` fails the same MoE and batched GEMM
tests as `main` on both DSLs (6 on 4.8.0, 89 on 4.9.0.dev1). The rest
pass, including `test_prims_ts_import_isolation.py` on 4.8.0. On
4.9.0.dev1, one isolation test fails on this branch and on `main` alike:
`test_prims_ts_bootstrap_scopes_work_tile_info_customization`.

**At ab265d56 (on `main` 4d5a6ce3, before #9982).** The branch was
rebased onto `main` at 4d5a6ce3. Commits (14) and (15) port code that
`main` added since the previous base:

- (14): #9771's D512 fast SMEM NVFP4 transform read
`consumer_work_stage` directly. DSL 4.9 never writes that field, so the
transform always used stage 0. On 4.9 before (14),
`test_attention_ts_decode_nvfp4_d512_even_odd_order_opt_in[True-64-8-overrides1]`
produced wrong output.
- (15): #9846 added an optional `k_visible_end` field to the 2-CTA MLA
work tile, and the non-persistent next tile from (2) left it out. The
4.9 work-tile loop rejects a carried tile whose fields change
(`PHASE_ASSIGN_PYTHON_TO_TRACKED`). On 4.9 before (15), 27 2-CTA MLA
decode cases, 5 MLA CP cases and the warm-up process in
`test_public_attention_disk_cache_in_fresh_processes` failed to trace.

On B300:

| Run | DSL 4.9.0.dev1 | DSL 4.8.0 |
|---|---|---|
| The seven selections above | 306 passed, 10 skipped | 306 passed, 10
skipped |
| `test_attention_ts_decode_mixed_precision.py -k "nvfp4kv and kv2048
and b4"` | 57 passed, 6 skipped | 57 passed, 6 skipped |
| `test_attention_ts_decode.py -k d512` (#9771) | 14 passed | 14 passed
|
| Decode tests added on `main`: `-k "whole_tile_nvfp4 or
fp8_q128_streamed_swaps_causal or large_grouped_nvfp4_grid or
final_statistics or kv_tile_needs_right_mask"` | 15 passed | 15 passed |
| `test_attention_ts_features.py` | 21 passed | 21 passed |
| `test_attention_ts_q_token_kv_block_sparse_metadata.py` | 321 passed |
321 passed |
| `test_attention_ts_mla_cp.py` | 7 passed | 7 passed |
| `test_deepseek_v41_defaults_cpu.py`, `test_deepseek_v41_cache.py` |
166 passed, 1 skipped, 8 failed | 166 passed, 1 skipped, 8 failed |

`main` moved the decode selection's mixed-precision cases into
`test_attention_ts_decode_mixed_precision.py`, so the decode selection
now counts 90. The 8 DeepSeek-V4.1 failures are
`test_native_task_cache_refreshes_for_each_work_tile`, which also fails
on `main` (#9803, #9806).

At the previous head (4c2e24eb, on `main` b966a5b2 with #9693 and
#9641), commit (13) carried #9693's predicate to 4.9. Before (13), the
uniform-Q case of #9693's
`test_attention_ts_decode_persistent_sinks_skip_inactive_requests` hung
on 4.9 and was killed after 480 s. `test_attention_ts_vc.py -k int8`
(VC-Attention INT8 Q/K context) passed on B200 with both DSLs before
that rebase, 4 passed each; later commits do not change VC-Attention
code. Across five shapes, 1-CTA MLA decode on 4.9 ranges from 0.2 %
slower to 2.9 % faster than on 4.8.0
([details](https://github.com/flashinfer-ai/flashinfer/pull/9647#discussion_r4642497385)).
With the persistent CLC 1-CTA scheduler on 4.9, refreshing the per-tile
KV cache once instead of three times compiles to byte-identical kernels
([details](https://github.com/flashinfer-ai/flashinfer/pull/9647#discussion_r4678401761)).

Not run: SM107, and on 4.8.0 the full versions of the files run above as
`-k` selections.

## Reviewer Notes

The 4.9 branches are gated on `TS_TREE_WALKING_TASK`; the import-time
probe changes apply to every DSL version but only move when the probe
runs.

The commits are the reviewed series ported onto #9982's layout one by
one (each keeps its message and author); for each, the lines it adds and
removes match the original's apart from import lines and the renames
#9982 made. Deviations: (6) and (8) share one probe in
`device/packing.py` instead of three module-level copies, because
`common/` must not import the CuTe DSL at module level; (16) applies
#9982's naming rule.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved compatibility for attention and decode operations across
supported task-scheduling interfaces.
* Corrected work-tile handling for static and persistent launches,
including dynamic bounds, skipped tiles, and per-tile processing.
* Improved consumer-stage tracking and resource initialization across
scheduling modes.
  * Improved scheduling consistency for multi-tile decode workloads.

* **Tests**
* Updated scheduling checks to support legacy and tree-based task
representations.
  * Improved prerequisite detection for scheduling-related tests.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Yuxian Qiu <142763828+yuxianq@users.noreply.github.com>
Co-authored-by: David Clark <daclark@nvidia.com>
Co-authored-by: Vincent <34876120+Vinnie6167@users.noreply.github.com>

### [c764a4e](https://github.com/flashinfer-ai/flashinfer/commit/c764a4e33013106524b55b49cf3e7dab9f3792ba)

- **作者**: Bandham Manikanta
- **时间**: 2026-12-03T23:09:34Z
- **提交信息**: fix(prefill): double-buffer pinned workspace buffer to eliminate async H2D race (#6533) (#7157)

## Description
Fixes #6533.

In `BatchPrefillWithPagedKVCacheWrapper` and
`BatchPrefillWithRaggedKVCacheWrapper`, `plan()` serializes metadata
into a single pinned host memory buffer and launches an asynchronous H2D
copy (`cudaMemcpyAsync`) on the current device stream.

Because host execution returns immediately without waiting, calling
`plan()` again while the previous copy is still in flight on the GPU
stream overwrites the pinned host buffer in place. The GPU then reads
the overwritten metadata, causing silent numerical corruption or
`cudaErrorIllegalAddress`.

Stream synchronization (`torch.cuda.synchronize()`) is avoided because
it introduces a ~15–20 µs host stall per `plan()` call and breaks
CPU-GPU pipelining. Instead, double-buffering with lazy `event.query()`
keeps execution fully asynchronous with zero host stalls, requiring only
8MB of additional host pinned memory.

## Changes
- **Double-buffered pinned host workspace:** Pre-allocate 2 pinned host
buffers (`_pin_memory_int_workspace_buffers`) and 2 timing-disabled CUDA
events per wrapper.
- **Lazy event synchronization:** Ping-pong between slots using
`event.query()` as a zero-wait fast path. Only synchronizes if the GPU
is still actively copying that specific slot from two steps ago.
- **Multi-GPU & reset safety:** Bind events to `self.device` and record
on `torch.cuda.current_stream(self.device)`. Drain in-flight copies
before reallocating in `reset_workspace_buffer()`.
- **Deallocation safety:** Synchronize pending copy events in `__del__`
to ensure in-flight copies complete before pinned memory is released if
a wrapper is garbage-collected.
- **Regression test:** Added
`tests/attention/test_batch_prefill_plan_race.py` covering overlapping
plan execution and wrapper deallocation.

## Verification
Tested on an NVIDIA A100-PCIE-40GB across rapid alternating `plan()`
calls and wrapper deallocation:
- **Before fix (single buffer):** 5/5 runs failed. The GPU read
overwritten page metadata, triggering `cudaErrorIllegalAddress` or
corrupting attention output (`max absolute difference: 2.046`).
- **After fix (double buffered + __del__):** Both `replan` and `reuse`
scenarios passed bit-for-bit (`max absolute difference: 0.000`) with
zero host latency penalty.
- `ruff check` and `ruff format` pass cleanly.

<details>
<summary>Minimal Reproduction Script</summary>

```python
import torch

try:
    import cutlass.cute as cute
    if not hasattr(cute, "FastDivmodDivisorV2") and hasattr(cute, "FastDivmodDivisor"):
        cute.FastDivmodDivisorV2 = cute.FastDivmodDivisor
except ImportError:
    pass

from flashinfer import BatchPrefillWithPagedKVCacheWrapper

dev = torch.device("cuda:0")
num_qo_heads, num_kv_heads, head_dim, page_size = 16, 8, 128, 16
num_pages = 2048
kv_cache = torch.randn(num_pages, 2, page_size, num_kv_heads, head_dim, dtype=torch.float16, device=dev)

def make_batch(batch, q_len, kv_len, page_offset=0):
    pages_per_req = (kv_len + page_size - 1) // page_size
    qo_indptr = torch.arange(batch + 1, dtype=torch.int32) * q_len
    kv_indptr = torch.arange(batch + 1, dtype=torch.int32) * pages_per_req
    kv_indices = (torch.arange(batch * pages_per_req, dtype=torch.int32) + page_offset) % num_pages
    last_page_len = torch.full((batch,), (kv_len - 1) % page_size + 1, dtype=torch.int32)
    q = torch.randn(batch * q_len, num_qo_heads, head_dim, dtype=torch.float16, device=dev)
    return q, (qo_indptr, kv_indptr, kv_indices.to(dev), last_page_len)

q_a, meta_a = make_batch(batch=8, q_len=64, kv_len=1024, page_offset=0)
_, meta_b = make_batch(batch=1, q_len=1, kv_len=16, page_offset=7)

workspace = torch.empty(64 * 1024 * 1024, dtype=torch.uint8, device=dev)
wrapper = BatchPrefillWithPagedKVCacheWrapper(workspace, "NHD", backend="fa2")

# Reference (synchronized)
wrapper.plan(*meta_a, num_qo_heads, num_kv_heads, head_dim, page_size, causal=True, q_data_type=torch.float16)
ref = wrapper.run(q_a, kv_cache)
torch.cuda.synchronize()

# Overlapping plan race
torch.cuda._sleep(200_000_000)
wrapper.plan(*meta_a, num_qo_heads, num_kv_heads, head_dim, page_size, causal=True, q_data_type=torch.float16)
out = wrapper.run(q_a, kv_cache)
wrapper.plan(*meta_b, num_qo_heads, num_kv_heads, head_dim, page_size, causal=True, q_data_type=torch.float16)
torch.cuda.synchronize()

# On single buffer: max diff is 2.046 or triggers cudaErrorIllegalAddress
# On double buffer: max diff is 0.000
diff = (out - ref).abs().max().item()
print(f"Max absolute diff: {diff}")
```
</details>


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved reliability when creating paged or ragged prefill plans
repeatedly while asynchronous work is in progress. Earlier results
remain intact, and queued work can complete correctly after a wrapper is
cleaned up.
* Workspace resets and cleanup now wait for outstanding operations,
reducing planning races and helping keep prefill results consistent
during workspace reuse.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: jimmzhou <jimmzhou@nvidia.com>

### [d903c3e](https://github.com/flashinfer-ai/flashinfer/commit/d903c3e7098214a77a9e42b1dfd53536748c34f7)

- **作者**: eigen
- **时间**: 2026-12-03T23:07:18Z
- **提交信息**: perf(cake_gdp): hybrid Blackwell prefill runs one-token sequences on a prefill-rows program (#10316)

The Cake `chunk_gated_delta_product` prefill (`backend="cake"`) has four
state forms. One uses a dense FP32 state. The other three use state
pools (`state_indices`, with `output_state_indices` write slots) holding
FP32, BF16 or FP16 state. 16-bit pool state is rounded to nearest even
or stochastically. This PR changes the sm_100a and sm_103a prefill for
all four state forms. A batch can mix many one-token sequences with long
sequences. Such a batch can now run its one-token sequences on a
separate "prefill-rows" program in the same launch (a hybrid launch).
The host chooses the hybrid launch only when it predicts a gain. The
tables below measure only the dense FP32 state, with `num_householder =
3`, pre-normalized q/k, bf16 q/k/v and output, K = 128 and V = 64. They
cover 187 workloads: the 147 target workloads and 40 additional
workloads. The baseline is the previous Cake release (#10101,
`backend="cake"`). Against it, the gain appears on workloads with 32 or
64 one-token sequences. The speedup is 1.17–1.88× on six GB300 workloads
and 1.16–1.94× on eight B200 workloads, all with H = 40 or 80. Workloads
with fewer one-token sequences run the same GPU programs as before. Over
all 187 workloads, the geomean speedup is 1.014× on GB300 and 1.017× on
B200. Over the 147 target workloads, it is 1.000× on both GPUs. Over the
40 additional workloads, it is 1.065× on GB300 and 1.082× on B200. The
minimum is 0.988× on GB300 and 0.993× on B200. The second baseline is
FlashInfer's `backend="cudnn"`, with the faster of cuDNN 9.24.0 and
9.28.1 for each workload. Against it, the geomean speedup is 1.775× on
GB300 and 1.815× on B200. The minimum is 1.075× on GB300 and 1.089× on
B200, so no workload is slower than cuDNN on either GPU.

Cake also ships this prefill on sm_90a, and the gated delta product
decode on sm_90a, sm_100a, sm_103a and sm_107a.

## Performance

### GB300 (sm_103a)

NVIDIA GB300 (sm_103a, 152 SMs), driver 580.159.03, CUDA 13.4 toolkit,
PyTorch 2.14.1+cu130 (CUDA runtime 13.0), cuDNN 9.24.0 (frontend 1.32.3)
and 9.28.1 (frontend 1.33.0). Settings: dense FP32 state,
`num_householder = 3`, pre-normalized q/k, bf16 q/k/v and output, K =
128, V = 64. Each latency is the 10% trimmed mean of 400 CUDA-graph
replays, then the median over 8 runs on 4 physical GPUs (cuDNN: over the
4 runs of each version). The cuDNN column is the faster of cuDNN 9.24
and 9.28 for each workload. Speedup = baseline latency / new latency,
computed from the latencies in the same row (>1 means new is faster).

| Workload | H | Sequence lengths | Previous Cake (µs) | New Cake (µs) |
Speedup vs previous Cake | cuDNN (µs) | cuDNN version | Speedup vs cuDNN
|
|---|---|---|---|---|---|---|---|---|
| **147 target workloads** | | | | | | | | |
| A_H10_L8192_d0 | 10 | 8192 | 64.0 | 63.9 | 1.001 | 137.9 | 9.28 |
2.157 |
| A_H10_L8192_d1 | 10 | 1 + 8192 | 63.7 | 64.1 | 0.995 | 142.2 | 9.28 |
2.219 |
| A_H10_L8192_d4 | 10 | 1x4 + 8192 | 63.9 | 64.4 | 0.992 | 132.4 | 9.28
| 2.056 |
| A_H10_L8192_d8 | 10 | 1x8 + 8192 | 64.3 | 64.5 | 0.997 | 135.6 | 9.28
| 2.101 |
| A_H10_L8192_d15 | 10 | 1x15 + 8192 | 64.6 | 64.4 | 1.003 | 133.4 |
9.28 | 2.070 |
| A_H10_L16384_d0 | 10 | 16384 | 98.8 | 98.5 | 1.004 | 217.4 | 9.28 |
2.208 |
| A_H10_L16384_d1 | 10 | 1 + 16384 | 99.2 | 99.3 | 0.998 | 228.1 | 9.28
| 2.296 |
| A_H10_L16384_d4 | 10 | 1x4 + 16384 | 99.0 | 98.7 | 1.003 | 254.0 |
9.28 | 2.572 |
| A_H10_L16384_d8 | 10 | 1x8 + 16384 | 99.1 | 99.0 | 1.001 | 186.1 |
9.24 | 1.880 |
| A_H10_L16384_d15 | 10 | 1x15 + 16384 | 103.8 | 103.8 | 0.999 | 174.4 |
9.24 | 1.680 |
| A_H10_L32768_d0 | 10 | 32768 | 175.7 | 175.4 | 1.001 | 367.8 | 9.28 |
2.097 |
| A_H10_L32768_d1 | 10 | 1 + 32768 | 175.4 | 175.2 | 1.001 | 398.7 |
9.28 | 2.275 |
| A_H10_L32768_d4 | 10 | 1x4 + 32768 | 175.7 | 175.6 | 1.000 | 444.4 |
9.28 | 2.531 |
| A_H10_L32768_d8 | 10 | 1x8 + 32768 | 175.6 | 175.5 | 1.000 | 308.2 |
9.24 | 1.756 |
| A_H10_L32768_d15 | 10 | 1x15 + 32768 | 175.7 | 175.6 | 1.000 | 269.1 |
9.24 | 1.532 |
| A_H10_L65536_d0 | 10 | 65536 | 320.4 | 320.5 | 0.999 | 668.0 | 9.28 |
2.084 |
| A_H10_L65536_d1 | 10 | 1 + 65535 | 320.6 | 320.3 | 1.001 | 732.2 |
9.28 | 2.286 |
| A_H10_L65536_d4 | 10 | 1x4 + 65532 | 321.0 | 320.9 | 1.001 | 830.0 |
9.28 | 2.587 |
| A_H10_L65536_d8 | 10 | 1x8 + 65528 | 320.7 | 320.7 | 1.000 | 544.1 |
9.24 | 1.696 |
| A_H10_L65536_d15 | 10 | 1x15 + 65521 | 320.7 | 320.8 | 1.000 | 630.7 |
9.24 | 1.966 |
| B_H10 | 10 | 65536 | 320.4 | 319.8 | 1.002 | 668.1 | 9.28 | 2.089 |
| C_H10 | 10 | 36864 + 28672 | 329.3 | 329.3 | 1.000 | 698.5 | 9.28 |
2.121 |
| A_H20_L8192_d0 | 20 | 8192 | 107.7 | 107.5 | 1.002 | 218.0 | 9.28 |
2.028 |
| A_H20_L8192_d1 | 20 | 1 + 8192 | 107.4 | 107.1 | 1.003 | 258.8 | 9.28
| 2.415 |
| A_H20_L8192_d4 | 20 | 1x4 + 8192 | 107.2 | 106.8 | 1.003 | 247.1 |
9.28 | 2.313 |
| A_H20_L8192_d8 | 20 | 1x8 + 8192 | 107.4 | 107.5 | 0.999 | 165.4 |
9.28 | 1.538 |
| A_H20_L8192_d15 | 20 | 1x15 + 8192 | 107.0 | 106.9 | 1.001 | 187.8 |
9.28 | 1.756 |
| A_H20_L16384_d0 | 20 | 16384 | 184.5 | 184.8 | 0.999 | 373.4 | 9.28 |
2.021 |
| A_H20_L16384_d1 | 20 | 1 + 16384 | 185.0 | 184.8 | 1.001 | 467.3 |
9.28 | 2.529 |
| A_H20_L16384_d4 | 20 | 1x4 + 16384 | 185.4 | 185.2 | 1.001 | 436.8 |
9.24 | 2.359 |
| A_H20_L16384_d8 | 20 | 1x8 + 16384 | 184.7 | 184.9 | 0.999 | 283.0 |
9.24 | 1.530 |
| A_H20_L16384_d15 | 20 | 1x15 + 16384 | 190.7 | 190.2 | 1.003 | 326.6 |
9.24 | 1.717 |
| A_H20_L32768_d0 | 20 | 32768 | 338.1 | 338.1 | 1.000 | 689.4 | 9.28 |
2.039 |
| A_H20_L32768_d1 | 20 | 1 + 32768 | 338.6 | 338.4 | 1.001 | 877.5 |
9.28 | 2.593 |
| A_H20_L32768_d4 | 20 | 1x4 + 32768 | 338.8 | 338.7 | 1.000 | 812.7 |
9.24 | 2.400 |
| A_H20_L32768_d8 | 20 | 1x8 + 32768 | 338.6 | 338.1 | 1.001 | 509.2 |
9.24 | 1.506 |
| A_H20_L32768_d15 | 20 | 1x15 + 32768 | 339.1 | 339.1 | 1.000 | 597.5 |
9.24 | 1.762 |
| A_H20_L65536_d0 | 20 | 65536 | 628.0 | 628.9 | 0.999 | 1315.2 | 9.28 |
2.091 |
| A_H20_L65536_d1 | 20 | 1 + 65535 | 629.1 | 628.7 | 1.001 | 1692.9 |
9.24 | 2.692 |
| A_H20_L65536_d4 | 20 | 1x4 + 65532 | 629.3 | 628.5 | 1.001 | 1367.9 |
9.28 | 2.176 |
| A_H20_L65536_d8 | 20 | 1x8 + 65528 | 628.6 | 628.0 | 1.001 | 968.8 |
9.24 | 1.543 |
| A_H20_L65536_d15 | 20 | 1x15 + 65521 | 629.3 | 629.5 | 1.000 | 1142.5
| 9.24 | 1.815 |
| B_H20 | 20 | 65536 | 628.5 | 628.4 | 1.000 | 1315.0 | 9.28 | 2.093 |
| C_H20 | 20 | 36864 + 28672 | 640.2 | 642.0 | 0.997 | 1602.9 | 9.24 |
2.497 |
| A_H40_L8192_d0 | 40 | 8192 | 201.9 | 201.7 | 1.001 | 405.0 | 9.28 |
2.008 |
| A_H40_L8192_d1 | 40 | 1 + 8192 | 202.0 | 202.0 | 1.000 | 228.7 | 9.28
| 1.132 |
| A_H40_L8192_d4 | 40 | 1x4 + 8192 | 201.4 | 201.6 | 0.999 | 239.9 |
9.28 | 1.190 |
| A_H40_L8192_d8 | 40 | 1x8 + 8192 | 202.3 | 202.1 | 1.001 | 318.0 |
9.28 | 1.574 |
| A_H40_L8192_d15 | 40 | 1x15 + 8192 | 202.6 | 202.3 | 1.001 | 335.9 |
9.28 | 1.660 |
| A_H40_L16384_d0 | 40 | 16384 | 315.9 | 315.7 | 1.000 | 761.2 | 9.28 |
2.411 |
| A_H40_L16384_d1 | 40 | 1 + 16384 | 316.1 | 316.0 | 1.000 | 393.4 |
9.24 | 1.245 |
| A_H40_L16384_d4 | 40 | 1x4 + 16384 | 321.7 | 321.5 | 1.001 | 433.3 |
9.24 | 1.348 |
| A_H40_L16384_d8 | 40 | 1x8 + 16384 | 329.6 | 329.3 | 1.001 | 590.8 |
9.24 | 1.794 |
| A_H40_L16384_d15 | 40 | 1x15 + 16384 | 344.0 | 343.5 | 1.001 | 614.8 |
9.24 | 1.790 |
| A_H40_L32768_d0 | 40 | 32768 | 610.6 | 611.2 | 0.999 | 1466.1 | 9.24 |
2.399 |
| A_H40_L32768_d1 | 40 | 1 + 32768 | 611.4 | 611.3 | 1.000 | 700.8 |
9.24 | 1.146 |
| A_H40_L32768_d4 | 40 | 1x4 + 32768 | 615.9 | 616.2 | 0.999 | 818.0 |
9.24 | 1.327 |
| A_H40_L32768_d8 | 40 | 1x8 + 32768 | 623.7 | 623.4 | 1.000 | 1132.6 |
9.24 | 1.817 |
| A_H40_L32768_d15 | 40 | 1x15 + 32768 | 637.7 | 636.8 | 1.001 | 1157.3
| 9.24 | 1.817 |
| A_H40_L65536_d0 | 40 | 65536 | 1197.4 | 1197.4 | 1.000 | 2869.5 | 9.24
| 2.396 |
| A_H40_L65536_d1 | 40 | 1 + 65535 | 1197.5 | 1198.1 | 0.999 | 1321.2 |
9.24 | 1.103 |
| A_H40_L65536_d4 | 40 | 1x4 + 65532 | 1203.4 | 1203.4 | 1.000 | 1581.6
| 9.24 | 1.314 |
| A_H40_L65536_d8 | 40 | 1x8 + 65528 | 1211.9 | 1211.7 | 1.000 | 2221.7
| 9.24 | 1.834 |
| A_H40_L65536_d15 | 40 | 1x15 + 65521 | 1226.0 | 1225.8 | 1.000 |
2241.1 | 9.24 | 1.828 |
| B_H40 | 40 | 65536 | 1197.9 | 1197.2 | 1.001 | 2869.3 | 9.24 | 2.397 |
| C_H40 | 40 | 36864 + 28672 | 1202.1 | 1202.2 | 1.000 | 1355.4 | 9.24 |
1.127 |
| A_H80_L8192_d0 | 80 | 8192 | 316.8 | 316.8 | 1.000 | 402.3 | 9.28 |
1.270 |
| A_H80_L8192_d1 | 80 | 1 + 8192 | 320.7 | 320.7 | 1.000 | 433.4 | 9.24
| 1.351 |
| A_H80_L8192_d4 | 80 | 1x4 + 8192 | 329.4 | 329.2 | 1.001 | 586.3 |
9.28 | 1.781 |
| A_H80_L8192_d8 | 80 | 1x8 + 8192 | 343.1 | 343.0 | 1.000 | 597.9 |
9.28 | 1.743 |
| A_H80_L8192_d15 | 80 | 1x15 + 8192 | 372.1 | 371.9 | 1.001 | 617.6 |
9.28 | 1.661 |
| A_H80_L16384_d0 | 80 | 16384 | 608.4 | 608.8 | 0.999 | 720.0 | 9.28 |
1.183 |
| A_H80_L16384_d1 | 80 | 1 + 16384 | 608.9 | 609.1 | 1.000 | 758.4 |
9.24 | 1.245 |
| A_H80_L16384_d4 | 80 | 1x4 + 16384 | 620.7 | 620.6 | 1.000 | 1127.8 |
9.28 | 1.817 |
| A_H80_L16384_d8 | 80 | 1x8 + 16384 | 636.5 | 636.6 | 1.000 | 1138.0 |
9.28 | 1.788 |
| A_H80_L16384_d15 | 80 | 1x15 + 16384 | 663.0 | 663.1 | 1.000 | 1166.7
| 9.28 | 1.760 |
| A_H80_L32768_d0 | 80 | 32768 | 1186.9 | 1186.3 | 1.001 | 1321.9 | 9.28
| 1.114 |
| A_H80_L32768_d1 | 80 | 1 + 32768 | 1190.0 | 1190.8 | 0.999 | 1417.3 |
9.24 | 1.190 |
| A_H80_L32768_d4 | 80 | 1x4 + 32768 | 1200.9 | 1200.4 | 1.000 | 2201.4
| 9.28 | 1.834 |
| A_H80_L32768_d8 | 80 | 1x8 + 32768 | 1217.0 | 1216.6 | 1.000 | 2215.5
| 9.28 | 1.821 |
| A_H80_L32768_d15 | 80 | 1x15 + 32768 | 1249.2 | 1249.2 | 1.000 |
2235.2 | 9.28 | 1.789 |
| A_H80_L65536_d0 | 80 | 65536 | 2346.9 | 2346.6 | 1.000 | 2523.4 | 9.28
| 1.075 |
| A_H80_L65536_d1 | 80 | 1 + 65535 | 2348.7 | 2348.5 | 1.000 | 2648.1 |
9.28 | 1.128 |
| A_H80_L65536_d4 | 80 | 1x4 + 65532 | 2359.7 | 2359.7 | 1.000 | 4343.5
| 9.28 | 1.841 |
| A_H80_L65536_d8 | 80 | 1x8 + 65528 | 2376.7 | 2376.4 | 1.000 | 4360.9
| 9.28 | 1.835 |
| A_H80_L65536_d15 | 80 | 1x15 + 65521 | 2412.3 | 2412.3 | 1.000 |
4384.3 | 9.28 | 1.817 |
| B_H80 | 80 | 65536 | 2346.8 | 2346.3 | 1.000 | 2523.1 | 9.28 | 1.075 |
| C_H80 | 80 | 36864 + 28672 | 2350.9 | 2350.9 | 1.000 | 2632.9 | 9.28 |
1.120 |
| A_H24_L8192_d0 | 24 | 8192 | 115.1 | 115.6 | 0.996 | 242.6 | 9.28 |
2.098 |
| A_H24_L16384_d0 | 24 | 16384 | 209.0 | 208.4 | 1.003 | 423.4 | 9.28 |
2.032 |
| A_H24_L32768_d0 | 24 | 32768 | 387.2 | 386.6 | 1.001 | 792.5 | 9.28 |
2.050 |
| A_H80_L1024_d1 | 80 | 1 + 1024 | 79.9 | 80.6 | 0.992 | 100.6 | 9.28 |
1.249 |
| A_H80_L1024_d2 | 80 | 1x2 + 1024 | 84.2 | 84.1 | 1.001 | 101.6 | 9.28
| 1.208 |
| A_H80_L1024_d4 | 80 | 1x4 + 1024 | 83.6 | 83.6 | 0.999 | 116.9 | 9.28
| 1.398 |
| A_H80_L1024_d8 | 80 | 1x8 + 1024 | 83.5 | 83.5 | 1.000 | 128.7 | 9.28
| 1.541 |
| A_H80_L1024_d16 | 80 | 1x16 + 1024 | 109.5 | 109.5 | 1.000 | 160.6 |
9.24 | 1.467 |
| A_H80_L2048_d1 | 80 | 1 + 2048 | 150.1 | 150.3 | 0.999 | 176.7 | 9.28
| 1.176 |
| A_H80_L2048_d2 | 80 | 1x2 + 2048 | 151.4 | 151.2 | 1.001 | 169.0 |
9.28 | 1.118 |
| A_H80_L2048_d4 | 80 | 1x4 + 2048 | 151.7 | 152.0 | 0.998 | 182.4 |
9.28 | 1.201 |
| A_H80_L2048_d8 | 80 | 1x8 + 2048 | 151.8 | 152.1 | 0.998 | 193.5 |
9.28 | 1.272 |
| A_H80_L2048_d16 | 80 | 1x16 + 2048 | 152.4 | 152.4 | 1.000 | 219.8 |
9.28 | 1.442 |
| A_H80_L4096_d0 | 80 | 4096 | 211.7 | 211.6 | 1.001 | 232.6 | 9.28 |
1.099 |
| A_H80_L4096_d1 | 80 | 1 + 4096 | 211.5 | 211.2 | 1.001 | 266.4 | 9.24
| 1.261 |
| A_H80_L4096_d2 | 80 | 1x2 + 4096 | 210.3 | 211.5 | 0.994 | 304.1 |
9.28 | 1.438 |
| A_H80_L4096_d4 | 80 | 1x4 + 4096 | 212.0 | 211.5 | 1.003 | 315.6 |
9.28 | 1.493 |
| A_H80_L4096_d8 | 80 | 1x8 + 4096 | 211.0 | 210.8 | 1.001 | 327.8 |
9.28 | 1.555 |
| A_H80_L4096_d16 | 80 | 1x16 + 4096 | 229.9 | 229.7 | 1.001 | 352.6 |
9.28 | 1.535 |
| A_H40_L1024_d1 | 40 | 1 + 1024 | 44.6 | 44.7 | 0.998 | 86.5 | 9.28 |
1.935 |
| A_H40_L1024_d2 | 40 | 1x2 + 1024 | 44.6 | 44.8 | 0.997 | 98.4 | 9.28 |
2.197 |
| A_H40_L1024_d4 | 40 | 1x4 + 1024 | 53.1 | 53.0 | 1.002 | 97.4 | 9.28 |
1.838 |
| A_H40_L1024_d8 | 40 | 1x8 + 1024 | 53.5 | 54.1 | 0.989 | 80.2 | 9.28 |
1.483 |
| A_H40_L1024_d16 | 40 | 1x16 + 1024 | 63.1 | 62.8 | 1.006 | 100.8 |
9.28 | 1.605 |
| A_H40_L2048_d1 | 40 | 1 + 2048 | 72.1 | 72.4 | 0.997 | 175.0 | 9.28 |
2.419 |
| A_H40_L2048_d2 | 40 | 1x2 + 2048 | 72.3 | 72.4 | 0.999 | 127.2 | 9.28
| 1.756 |
| A_H40_L2048_d4 | 40 | 1x4 + 2048 | 72.7 | 72.9 | 0.997 | 174.7 | 9.28
| 2.396 |
| A_H40_L2048_d8 | 40 | 1x8 + 2048 | 88.7 | 88.4 | 1.004 | 116.5 | 9.28
| 1.318 |
| A_H40_L2048_d16 | 40 | 1x16 + 2048 | 89.3 | 89.5 | 0.999 | 123.9 |
9.24 | 1.385 |
| A_H40_L4096_d1 | 40 | 1 + 4096 | 114.8 | 115.1 | 0.997 | 165.9 | 9.28
| 1.442 |
| A_H40_L4096_d2 | 40 | 1x2 + 4096 | 114.3 | 115.2 | 0.992 | 180.6 |
9.28 | 1.567 |
| A_H40_L4096_d4 | 40 | 1x4 + 4096 | 115.6 | 114.3 | 1.012 | 147.8 |
9.28 | 1.294 |
| A_H40_L4096_d8 | 40 | 1x8 + 4096 | 115.3 | 115.3 | 1.000 | 183.9 |
9.28 | 1.595 |
| A_H40_L4096_d16 | 40 | 1x16 + 4096 | 121.5 | 121.5 | 1.000 | 195.7 |
9.28 | 1.611 |
| A_H24_L1024_d1 | 24 | 1 + 1024 | 36.1 | 36.1 | 0.999 | 74.7 | 9.24 |
2.069 |
| A_H24_L1024_d2 | 24 | 1x2 + 1024 | 36.2 | 36.2 | 1.000 | 85.6 | 9.28 |
2.362 |
| A_H24_L1024_d4 | 24 | 1x4 + 1024 | 36.4 | 36.3 | 1.002 | 89.9 | 9.24 |
2.478 |
| A_H24_L1024_d8 | 24 | 1x8 + 1024 | 44.3 | 44.3 | 1.000 | 97.5 | 9.28 |
2.201 |
| A_H24_L1024_d16 | 24 | 1x16 + 1024 | 44.3 | 44.3 | 1.001 | 76.3 | 9.24
| 1.722 |
| A_H24_L1024_d32 | 24 | 1x32 + 1024 | 59.1 | 59.4 | 0.995 | 97.2 | 9.24
| 1.635 |
| A_H24_L1024_d64 | 24 | 1x64 + 1024 | 93.1 | 93.0 | 1.001 | 146.2 |
9.24 | 1.571 |
| A_H24_L2048_d1 | 24 | 1 + 2048 | 45.4 | 45.4 | 0.999 | 97.8 | 9.28 |
2.154 |
| A_H24_L2048_d2 | 24 | 1x2 + 2048 | 45.0 | 45.4 | 0.990 | 120.6 | 9.24
| 2.655 |
| A_H24_L2048_d4 | 24 | 1x4 + 2048 | 54.0 | 54.1 | 1.000 | 107.5 | 9.28
| 1.990 |
| A_H24_L2048_d8 | 24 | 1x8 + 2048 | 54.5 | 54.4 | 1.002 | 165.8 | 9.28
| 3.049 |
| A_H24_L2048_d16 | 24 | 1x16 + 2048 | 56.9 | 56.7 | 1.003 | 91.5 | 9.24
| 1.613 |
| A_H24_L2048_d32 | 24 | 1x32 + 2048 | 87.4 | 88.0 | 0.993 | 110.6 |
9.28 | 1.257 |
| A_H24_L4096_d1 | 24 | 1 + 4096 | 73.0 | 73.0 | 0.999 | 159.0 | 9.28 |
2.177 |
| A_H24_L4096_d2 | 24 | 1x2 + 4096 | 73.1 | 73.1 | 0.999 | 191.5 | 9.28
| 2.618 |
| A_H24_L4096_d4 | 24 | 1x4 + 4096 | 73.1 | 73.1 | 1.000 | 142.7 | 9.24
| 1.951 |
| A_H24_L4096_d8 | 24 | 1x8 + 4096 | 73.3 | 73.2 | 1.001 | 301.3 | 9.28
| 4.117 |
| A_H24_L4096_d16 | 24 | 1x16 + 4096 | 89.6 | 89.4 | 1.003 | 117.2 |
9.24 | 1.311 |
| A_H20_L1024_d1 | 20 | 1 + 1024 | 35.7 | 35.8 | 0.998 | 73.2 | 9.28 |
2.045 |
| A_H20_L1024_d4 | 20 | 1x4 + 1024 | 36.0 | 36.0 | 1.002 | 81.9 | 9.24 |
2.277 |
| A_H20_L1024_d16 | 20 | 1x16 + 1024 | 44.2 | 44.1 | 1.000 | 68.8 | 9.28
| 1.557 |
| A_H20_L1024_d32 | 20 | 1x32 + 1024 | 50.2 | 50.3 | 0.998 | 85.0 | 9.24
| 1.689 |
| A_H20_L1024_d64 | 20 | 1x64 + 1024 | 81.9 | 81.4 | 1.006 | 129.3 |
9.24 | 1.588 |
| A_H20_L2048_d16 | 20 | 1x16 + 2048 | 53.7 | 53.3 | 1.008 | 81.2 | 9.24
| 1.524 |
| A_H20_L2048_d32 | 20 | 1x32 + 2048 | 70.8 | 70.9 | 0.999 | 103.6 |
9.24 | 1.462 |
| **40 additional workloads** | | | | | | | | |
| A_H80_L1024_d0 | 80 | 1024 | 79.1 | 79.1 | 1.000 | 93.4 | 9.28 | 1.180
|
| A_H80_L1024_d32 | 80 | 1x32 + 1024 | 152.7 | 152.5 | 1.001 | 240.5 |
9.24 | 1.576 |
| A_H80_L1024_d64 | 80 | 1x64 + 1024 | 223.0 | 130.1 | 1.714 | 359.0 |
9.24 | 2.760 |
| A_H80_L2048_d0 | 80 | 2048 | 145.5 | 146.1 | 0.996 | 168.4 | 9.28 |
1.153 |
| A_H80_L2048_d32 | 80 | 1x32 + 2048 | 199.4 | 199.0 | 1.002 | 276.7 |
9.24 | 1.390 |
| A_H80_L2048_d64 | 80 | 1x64 + 2048 | 288.9 | 200.7 | 1.440 | 425.9 |
9.24 | 2.122 |
| A_H80_L4096_d32 | 80 | 1x32 + 4096 | 285.8 | 284.4 | 1.005 | 393.1 |
9.28 | 1.382 |
| A_H80_L4096_d64 | 80 | 1x64 + 4096 | 388.6 | 333.3 | 1.166 | 562.0 |
9.28 | 1.686 |
| A_H40_L1024_d0 | 40 | 1024 | 44.4 | 44.3 | 1.001 | 67.1 | 9.28 | 1.515
|
| A_H40_L1024_d32 | 40 | 1x32 + 1024 | 89.9 | 90.3 | 0.996 | 141.6 |
9.24 | 1.568 |
| A_H40_L1024_d64 | 40 | 1x64 + 1024 | 146.4 | 78.0 | 1.877 | 223.9 |
9.24 | 2.872 |
| A_H40_L2048_d0 | 40 | 2048 | 71.4 | 71.3 | 1.001 | 137.9 | 9.28 |
1.933 |
| A_H40_L2048_d32 | 40 | 1x32 + 2048 | 110.1 | 110.1 | 1.000 | 159.6 |
9.24 | 1.450 |
| A_H40_L2048_d64 | 40 | 1x64 + 2048 | 169.0 | 103.9 | 1.628 | 242.2 |
9.24 | 2.332 |
| A_H40_L4096_d0 | 40 | 4096 | 114.1 | 113.0 | 1.010 | 229.9 | 9.28 |
2.035 |
| A_H40_L4096_d32 | 40 | 1x32 + 4096 | 150.0 | 150.2 | 0.999 | 212.6 |
9.28 | 1.415 |
| A_H40_L4096_d64 | 40 | 1x64 + 4096 | 208.4 | 146.4 | 1.424 | 279.5 |
9.28 | 1.910 |
| A_H24_L1024_d0 | 24 | 1024 | 35.9 | 35.9 | 1.001 | 59.0 | 9.28 | 1.643
|
| A_H24_L2048_d0 | 24 | 2048 | 45.0 | 44.7 | 1.007 | 101.2 | 9.28 |
2.267 |
| A_H24_L2048_d64 | 24 | 1x64 + 2048 | 108.1 | 107.3 | 1.007 | 157.0 |
9.24 | 1.464 |
| A_H24_L4096_d0 | 24 | 4096 | 72.9 | 72.5 | 1.005 | 148.1 | 9.28 |
2.043 |
| A_H24_L4096_d32 | 24 | 1x32 + 4096 | 95.9 | 95.8 | 1.001 | 136.2 |
9.28 | 1.421 |
| A_H24_L4096_d64 | 24 | 1x64 + 4096 | 130.5 | 130.6 | 0.999 | 182.8 |
9.24 | 1.400 |
| A_H20_L1024_d0 | 20 | 1024 | 35.2 | 35.7 | 0.988 | 56.2 | 9.28 | 1.576
|
| A_H20_L1024_d2 | 20 | 1x2 + 1024 | 35.9 | 36.0 | 0.999 | 84.6 | 9.28 |
2.352 |
| A_H20_L1024_d8 | 20 | 1x8 + 1024 | 36.0 | 36.0 | 0.999 | 95.9 | 9.28 |
2.662 |
| A_H20_L2048_d0 | 20 | 2048 | 44.3 | 44.3 | 1.001 | 94.3 | 9.28 | 2.130
|
| A_H20_L2048_d1 | 20 | 1 + 2048 | 44.4 | 44.4 | 1.002 | 94.7 | 9.28 |
2.136 |
| A_H20_L2048_d2 | 20 | 1x2 + 2048 | 44.9 | 44.7 | 1.005 | 118.9 | 9.28
| 2.659 |
| A_H20_L2048_d4 | 20 | 1x4 + 2048 | 44.7 | 44.7 | 1.002 | 183.8 | 9.28
| 4.117 |
| A_H20_L2048_d8 | 20 | 1x8 + 2048 | 52.6 | 52.6 | 1.000 | 169.4 | 9.28
| 3.219 |
| A_H20_L2048_d64 | 20 | 1x64 + 2048 | 94.4 | 94.5 | 0.999 | 142.1 |
9.24 | 1.504 |
| A_H20_L4096_d0 | 20 | 4096 | 63.6 | 64.0 | 0.993 | 139.3 | 9.28 |
2.175 |
| A_H20_L4096_d1 | 20 | 1 + 4096 | 64.2 | 64.5 | 0.995 | 153.1 | 9.28 |
2.373 |
| A_H20_L4096_d2 | 20 | 1x2 + 4096 | 64.3 | 64.5 | 0.997 | 115.5 | 9.28
| 1.792 |
| A_H20_L4096_d4 | 20 | 1x4 + 4096 | 64.4 | 64.5 | 0.998 | 155.9 | 9.28
| 2.417 |
| A_H20_L4096_d8 | 20 | 1x8 + 4096 | 64.8 | 64.7 | 1.001 | 118.1 | 9.28
| 1.826 |
| A_H20_L4096_d16 | 20 | 1x16 + 4096 | 72.8 | 73.0 | 0.998 | 119.4 |
9.28 | 1.636 |
| A_H20_L4096_d32 | 20 | 1x32 + 4096 | 88.9 | 89.1 | 0.998 | 130.6 |
9.28 | 1.466 |
| A_H20_L4096_d64 | 20 | 1x64 + 4096 | 114.2 | 114.1 | 1.001 | 164.1 |
9.24 | 1.438 |
| **Geomean, 147 target workloads** | | | | | 1.000 | | | 1.750 |
| **Geomean, 40 additional workloads** | | | | | 1.065 | | | 1.870 |
| **Geomean, all 187 workloads** | | | | | 1.014 | | | 1.775 |
| **Minimum, all 187 workloads** | | | | | 0.988 (A_H20_L1024_d0) | | |
1.075 (B_H80) |

### B200 (sm_100a)

NVIDIA B200 (sm_100a, 148 SMs), driver 615.71.10, CUDA 13.4 toolkit,
PyTorch 2.14.1+cu130 (CUDA runtime 13.0), cuDNN 9.24.0 (frontend 1.32.3)
and 9.28.1 (frontend 1.33.0). Settings: dense FP32 state,
`num_householder = 3`, pre-normalized q/k, bf16 q/k/v and output, K =
128, V = 64. Each latency is the 10% trimmed mean of 400 CUDA-graph
replays, then the median over 8 runs on 4 physical GPUs (cuDNN: over the
4 runs of each version). The cuDNN column is the faster of cuDNN 9.24
and 9.28 for each workload. Speedup = baseline latency / new latency,
computed from the latencies in the same row (>1 means new is faster).

| Workload | H | Sequence lengths | Previous Cake (µs) | New Cake (µs) |
Speedup vs previous Cake | cuDNN (µs) | cuDNN version | Speedup vs cuDNN
|
|---|---|---|---|---|---|---|---|---|
| **147 target workloads** | | | | | | | | |
| A_H10_L8192_d0 | 10 | 8192 | 65.5 | 65.7 | 0.998 | 147.8 | 9.28 |
2.250 |
| A_H10_L8192_d1 | 10 | 1 + 8192 | 66.5 | 66.1 | 1.006 | 149.8 | 9.28 |
2.268 |
| A_H10_L8192_d4 | 10 | 1x4 + 8192 | 66.9 | 66.4 | 1.007 | 143.5 | 9.28
| 2.162 |
| A_H10_L8192_d8 | 10 | 1x8 + 8192 | 66.9 | 66.8 | 1.003 | 142.3 | 9.28
| 2.131 |
| A_H10_L8192_d15 | 10 | 1x15 + 8192 | 67.5 | 67.5 | 0.999 | 141.3 |
9.28 | 2.092 |
| A_H10_L16384_d0 | 10 | 16384 | 110.6 | 110.6 | 1.000 | 233.6 | 9.28 |
2.112 |
| A_H10_L16384_d1 | 10 | 1 + 16384 | 110.6 | 110.6 | 1.000 | 241.7 |
9.28 | 2.185 |
| A_H10_L16384_d4 | 10 | 1x4 + 16384 | 111.2 | 111.5 | 0.997 | 212.7 |
9.24 | 1.908 |
| A_H10_L16384_d8 | 10 | 1x8 + 16384 | 110.7 | 110.7 | 1.000 | 221.8 |
9.24 | 2.003 |
| A_H10_L16384_d15 | 10 | 1x15 + 16384 | 110.6 | 110.7 | 0.999 | 184.7 |
9.24 | 1.669 |
| A_H10_L32768_d0 | 10 | 32768 | 192.2 | 192.3 | 1.000 | 400.4 | 9.28 |
2.083 |
| A_H10_L32768_d1 | 10 | 1 + 32768 | 192.6 | 192.5 | 1.001 | 423.9 |
9.28 | 2.202 |
| A_H10_L32768_d4 | 10 | 1x4 + 32768 | 192.3 | 192.3 | 1.000 | 266.1 |
9.24 | 1.384 |
| A_H10_L32768_d8 | 10 | 1x8 + 32768 | 192.0 | 192.0 | 1.000 | 376.3 |
9.24 | 1.960 |
| A_H10_L32768_d15 | 10 | 1x15 + 32768 | 195.1 | 194.9 | 1.001 | 284.6 |
9.24 | 1.460 |
| A_H10_L65536_d0 | 10 | 65536 | 354.3 | 354.5 | 1.000 | 742.3 | 9.28 |
2.094 |
| A_H10_L65536_d1 | 10 | 1 + 65535 | 354.3 | 354.4 | 1.000 | 781.3 |
9.28 | 2.204 |
| A_H10_L65536_d4 | 10 | 1x4 + 65532 | 354.2 | 355.1 | 0.998 | 658.3 |
9.24 | 1.854 |
| A_H10_L65536_d8 | 10 | 1x8 + 65528 | 354.6 | 354.6 | 1.000 | 695.6 |
9.24 | 1.961 |
| A_H10_L65536_d15 | 10 | 1x15 + 65521 | 354.4 | 354.4 | 1.000 | 497.6 |
9.24 | 1.404 |
| B_H10 | 10 | 65536 | 371.6 | 371.9 | 0.999 | 779.1 | 9.28 | 2.095 |
| C_H10 | 10 | 36864 + 28672 | 379.5 | 379.1 | 1.001 | 775.0 | 9.28 |
2.044 |
| A_H20_L8192_d0 | 20 | 8192 | 110.6 | 110.6 | 1.000 | 230.9 | 9.28 |
2.087 |
| A_H20_L8192_d1 | 20 | 1 + 8192 | 111.3 | 111.3 | 1.000 | 275.7 | 9.28
| 2.477 |
| A_H20_L8192_d4 | 20 | 1x4 + 8192 | 110.8 | 111.1 | 0.997 | 207.0 |
9.28 | 1.863 |
| A_H20_L8192_d8 | 20 | 1x8 + 8192 | 111.1 | 110.9 | 1.001 | 201.1 |
9.28 | 1.813 |
| A_H20_L8192_d15 | 20 | 1x15 + 8192 | 116.8 | 116.7 | 1.001 | 203.3 |
9.24 | 1.742 |
| A_H20_L16384_d0 | 20 | 16384 | 191.0 | 191.2 | 0.999 | 395.7 | 9.28 |
2.069 |
| A_H20_L16384_d1 | 20 | 1 + 16384 | 191.3 | 191.2 | 1.001 | 499.2 |
9.28 | 2.610 |
| A_H20_L16384_d4 | 20 | 1x4 + 16384 | 190.7 | 191.1 | 0.998 | 1203.6 |
9.24 | 6.298 |
| A_H20_L16384_d8 | 20 | 1x8 + 16384 | 191.2 | 191.5 | 0.999 | 352.4 |
9.24 | 1.840 |
| A_H20_L16384_d15 | 20 | 1x15 + 16384 | 191.8 | 191.5 | 1.001 | 351.7 |
9.24 | 1.837 |
| A_H20_L32768_d0 | 20 | 32768 | 351.6 | 352.1 | 0.998 | 733.0 | 9.28 |
2.082 |
| A_H20_L32768_d1 | 20 | 1 + 32768 | 351.6 | 351.9 | 0.999 | 941.2 |
9.28 | 2.674 |
| A_H20_L32768_d4 | 20 | 1x4 + 32768 | 351.7 | 351.9 | 1.000 | 559.6 |
9.24 | 1.590 |
| A_H20_L32768_d8 | 20 | 1x8 + 32768 | 351.8 | 352.3 | 0.999 | 658.5 |
9.24 | 1.869 |
| A_H20_L32768_d15 | 20 | 1x15 + 32768 | 352.3 | 352.3 | 1.000 | 650.7 |
9.24 | 1.847 |
| A_H20_L65536_d0 | 20 | 65536 | 705.0 | 704.8 | 1.000 | 1464.2 | 9.24 |
2.077 |
| A_H20_L65536_d1 | 20 | 1 + 65535 | 704.9 | 704.3 | 1.001 | 1897.4 |
9.24 | 2.694 |
| A_H20_L65536_d4 | 20 | 1x4 + 65532 | 706.1 | 706.4 | 0.999 | 1037.8 |
9.24 | 1.469 |
| A_H20_L65536_d8 | 20 | 1x8 + 65528 | 706.8 | 707.0 | 1.000 | 1188.2 |
9.24 | 1.681 |
| A_H20_L65536_d15 | 20 | 1x15 + 65521 | 715.2 | 715.2 | 1.000 | 1313.8
| 9.24 | 1.837 |
| B_H20 | 20 | 65536 | 721.4 | 721.2 | 1.000 | 1529.9 | 9.24 | 2.121 |
| C_H20 | 20 | 36864 + 28672 | 715.4 | 716.3 | 0.999 | 1759.4 | 9.28 |
2.456 |
| A_H40_L8192_d0 | 40 | 8192 | 209.8 | 210.1 | 0.999 | 430.8 | 9.28 |
2.051 |
| A_H40_L8192_d1 | 40 | 1 + 8192 | 210.3 | 210.4 | 1.000 | 243.8 | 9.24
| 1.159 |
| A_H40_L8192_d4 | 40 | 1x4 + 8192 | 210.6 | 210.1 | 1.002 | 625.0 |
9.28 | 2.975 |
| A_H40_L8192_d8 | 40 | 1x8 + 8192 | 210.6 | 210.7 | 1.000 | 345.0 |
9.24 | 1.638 |
| A_H40_L8192_d15 | 40 | 1x15 + 8192 | 216.6 | 216.4 | 1.001 | 361.3 |
9.28 | 1.669 |
| A_H40_L16384_d0 | 40 | 16384 | 342.9 | 342.8 | 1.000 | 821.1 | 9.28 |
2.395 |
| A_H40_L16384_d1 | 40 | 1 + 16384 | 343.0 | 343.4 | 0.999 | 427.3 |
9.24 | 1.244 |
| A_H40_L16384_d4 | 40 | 1x4 + 16384 | 348.6 | 348.6 | 1.000 | 544.0 |
9.24 | 1.560 |
| A_H40_L16384_d8 | 40 | 1x8 + 16384 | 356.3 | 356.6 | 0.999 | 653.9 |
9.24 | 1.833 |
| A_H40_L16384_d15 | 40 | 1x15 + 16384 | 372.5 | 372.7 | 0.999 | 673.2 |
9.24 | 1.806 |
| A_H40_L32768_d0 | 40 | 32768 | 691.5 | 691.9 | 0.999 | 1634.1 | 9.24 |
2.362 |
| A_H40_L32768_d1 | 40 | 1 + 32768 | 690.2 | 689.6 | 1.001 | 787.1 |
9.24 | 1.141 |
| A_H40_L32768_d4 | 40 | 1x4 + 32768 | 692.7 | 692.6 | 1.000 | 1014.3 |
9.24 | 1.464 |
| A_H40_L32768_d8 | 40 | 1x8 + 32768 | 702.1 | 702.3 | 1.000 | 1299.0 |
9.24 | 1.850 |
| A_H40_L32768_d15 | 40 | 1x15 + 32768 | 717.4 | 717.3 | 1.000 | 1320.6
| 9.24 | 1.841 |
| A_H40_L65536_d0 | 40 | 65536 | 1379.5 | 1379.3 | 1.000 | 3272.5 | 9.24
| 2.373 |
| A_H40_L65536_d1 | 40 | 1 + 65535 | 1379.3 | 1376.8 | 1.002 | 1525.0 |
9.24 | 1.108 |
| A_H40_L65536_d4 | 40 | 1x4 + 65532 | 1382.2 | 1382.9 | 1.000 | 1999.8
| 9.24 | 1.446 |
| A_H40_L65536_d8 | 40 | 1x8 + 65528 | 1399.1 | 1397.9 | 1.001 | 2621.9
| 9.24 | 1.876 |
| A_H40_L65536_d15 | 40 | 1x15 + 65521 | 1412.3 | 1410.7 | 1.001 |
2646.5 | 9.24 | 1.876 |
| B_H40 | 40 | 65536 | 1418.1 | 1418.0 | 1.000 | 3374.2 | 9.28 | 2.380 |
| C_H40 | 40 | 36864 + 28672 | 1433.7 | 1433.2 | 1.000 | 1631.8 | 9.24 |
1.139 |
| A_H80_L8192_d0 | 80 | 8192 | 341.7 | 341.8 | 1.000 | 435.2 | 9.28 |
1.273 |
| A_H80_L8192_d1 | 80 | 1 + 8192 | 343.0 | 343.2 | 0.999 | 472.4 | 9.24
| 1.377 |
| A_H80_L8192_d4 | 80 | 1x4 + 8192 | 354.4 | 354.7 | 0.999 | 640.8 |
9.28 | 1.807 |
| A_H80_L8192_d8 | 80 | 1x8 + 8192 | 370.3 | 369.8 | 1.001 | 651.5 |
9.28 | 1.762 |
| A_H80_L8192_d15 | 80 | 1x15 + 8192 | 401.2 | 401.8 | 0.999 | 676.5 |
9.28 | 1.684 |
| A_H80_L16384_d0 | 80 | 16384 | 676.0 | 676.1 | 1.000 | 804.5 | 9.24 |
1.190 |
| A_H80_L16384_d1 | 80 | 1 + 16384 | 675.5 | 675.1 | 1.001 | 842.2 |
9.24 | 1.248 |
| A_H80_L16384_d4 | 80 | 1x4 + 16384 | 688.6 | 687.2 | 1.002 | 1267.3 |
9.24 | 1.844 |
| A_H80_L16384_d8 | 80 | 1x8 + 16384 | 709.0 | 708.2 | 1.001 | 1287.0 |
9.24 | 1.817 |
| A_H80_L16384_d15 | 80 | 1x15 + 16384 | 737.0 | 737.2 | 1.000 | 1317.9
| 9.24 | 1.788 |
| A_H80_L32768_d0 | 80 | 32768 | 1334.8 | 1335.5 | 0.999 | 1489.7 | 9.28
| 1.115 |
| A_H80_L32768_d1 | 80 | 1 + 32768 | 1333.7 | 1334.4 | 0.999 | 1605.1 |
9.28 | 1.203 |
| A_H80_L32768_d4 | 80 | 1x4 + 32768 | 1357.8 | 1358.4 | 1.000 | 2531.2
| 9.28 | 1.863 |
| A_H80_L32768_d8 | 80 | 1x8 + 32768 | 1383.8 | 1384.3 | 1.000 | 2561.4
| 9.28 | 1.850 |
| A_H80_L32768_d15 | 80 | 1x15 + 32768 | 1411.1 | 1409.9 | 1.001 |
2579.2 | 9.28 | 1.829 |
| A_H80_L65536_d0 | 80 | 65536 | 2676.0 | 2672.2 | 1.001 | 2911.3 | 9.28
| 1.089 |
| A_H80_L65536_d1 | 80 | 1 + 65535 | 2685.3 | 2689.8 | 0.998 | 3107.2 |
9.28 | 1.155 |
| A_H80_L65536_d4 | 80 | 1x4 + 65532 | 2715.8 | 2721.8 | 0.998 | 5128.6
| 9.28 | 1.884 |
| A_H80_L65536_d8 | 80 | 1x8 + 65528 | 2726.0 | 2722.5 | 1.001 | 5100.9
| 9.28 | 1.874 |
| A_H80_L65536_d15 | 80 | 1x15 + 65521 | 2754.5 | 2751.2 | 1.001 |
5137.2 | 9.28 | 1.867 |
| B_H80 | 80 | 65536 | 2848.3 | 2841.1 | 1.003 | 3138.2 | 9.28 | 1.105 |
| C_H80 | 80 | 36864 + 28672 | 2860.5 | 2849.3 | 1.004 | 3217.6 | 9.24 |
1.129 |
| A_H24_L8192_d0 | 24 | 8192 | 120.8 | 120.8 | 1.000 | 257.1 | 9.28 |
2.128 |
| A_H24_L16384_d0 | 24 | 16384 | 225.0 | 225.1 | 1.000 | 461.8 | 9.28 |
2.052 |
| A_H24_L32768_d0 | 24 | 32768 | 437.6 | 437.9 | 1.000 | 907.4 | 9.28 |
2.072 |
| A_H80_L1024_d1 | 80 | 1 + 1024 | 84.0 | 84.1 | 0.998 | 106.5 | 9.28 |
1.266 |
| A_H80_L1024_d2 | 80 | 1x2 + 1024 | 87.4 | 87.1 | 1.003 | 106.8 | 9.28
| 1.226 |
| A_H80_L1024_d4 | 80 | 1x4 + 1024 | 87.2 | 87.5 | 0.996 | 125.6 | 9.28
| 1.434 |
| A_H80_L1024_d8 | 80 | 1x8 + 1024 | 87.4 | 87.6 | 0.998 | 136.9 | 9.24
| 1.564 |
| A_H80_L1024_d16 | 80 | 1x16 + 1024 | 114.8 | 114.9 | 0.999 | 172.5 |
9.24 | 1.501 |
| A_H80_L2048_d1 | 80 | 1 + 2048 | 156.3 | 156.9 | 0.996 | 188.5 | 9.28
| 1.201 |
| A_H80_L2048_d2 | 80 | 1x2 + 2048 | 158.9 | 158.7 | 1.001 | 180.2 |
9.28 | 1.135 |
| A_H80_L2048_d4 | 80 | 1x4 + 2048 | 158.7 | 158.6 | 1.001 | 197.6 |
9.24 | 1.246 |
| A_H80_L2048_d8 | 80 | 1x8 + 2048 | 158.7 | 158.3 | 1.003 | 209.1 |
9.24 | 1.321 |
| A_H80_L2048_d16 | 80 | 1x16 + 2048 | 159.5 | 159.5 | 1.000 | 239.5 |
9.24 | 1.501 |
| A_H80_L4096_d0 | 80 | 4096 | 219.3 | 219.4 | 1.000 | 247.4 | 9.28 |
1.128 |
| A_H80_L4096_d1 | 80 | 1 + 4096 | 219.7 | 220.0 | 0.999 | 286.1 | 9.24
| 1.301 |
| A_H80_L4096_d2 | 80 | 1x2 + 4096 | 219.6 | 219.6 | 1.000 | 325.0 |
9.28 | 1.480 |
| A_H80_L4096_d4 | 80 | 1x4 + 4096 | 219.9 | 219.9 | 1.000 | 344.7 |
9.28 | 1.568 |
| A_H80_L4096_d8 | 80 | 1x8 + 4096 | 220.2 | 220.3 | 1.000 | 355.6 |
9.28 | 1.614 |
| A_H80_L4096_d16 | 80 | 1x16 + 4096 | 246.0 | 247.7 | 0.993 | 385.7 |
9.28 | 1.557 |
| A_H40_L1024_d1 | 40 | 1 + 1024 | 47.1 | 47.1 | 1.000 | 90.7 | 9.28 |
1.925 |
| A_H40_L1024_d2 | 40 | 1x2 + 1024 | 47.1 | 47.1 | 1.000 | 102.5 | 9.28
| 2.176 |
| A_H40_L1024_d4 | 40 | 1x4 + 1024 | 55.3 | 55.3 | 1.000 | 103.2 | 9.28
| 1.865 |
| A_H40_L1024_d8 | 40 | 1x8 + 1024 | 55.4 | 55.7 | 0.994 | 86.3 | 9.24 |
1.550 |
| A_H40_L1024_d16 | 40 | 1x16 + 1024 | 67.6 | 67.5 | 1.002 | 108.5 |
9.24 | 1.609 |
| A_H40_L2048_d1 | 40 | 1 + 2048 | 75.8 | 75.7 | 1.001 | 186.4 | 9.28 |
2.462 |
| A_H40_L2048_d2 | 40 | 1x2 + 2048 | 75.5 | 75.5 | 1.000 | 134.0 | 9.28
| 1.775 |
| A_H40_L2048_d4 | 40 | 1x4 + 2048 | 75.8 | 75.7 | 1.000 | 178.1 | 9.28
| 2.352 |
| A_H40_L2048_d8 | 40 | 1x8 + 2048 | 93.0 | 92.6 | 1.005 | 122.0 | 9.24
| 1.318 |
| A_H40_L2048_d16 | 40 | 1x16 + 2048 | 92.7 | 93.4 | 0.993 | 137.5 |
9.24 | 1.472 |
| A_H40_L4096_d1 | 40 | 1 + 4096 | 119.8 | 120.3 | 0.995 | 178.2 | 9.28
| 1.481 |
| A_H40_L4096_d2 | 40 | 1x2 + 4096 | 119.6 | 120.0 | 0.997 | 202.9 |
9.28 | 1.691 |
| A_H40_L4096_d4 | 40 | 1x4 + 4096 | 119.9 | 120.4 | 0.996 | 322.2 |
9.28 | 2.675 |
| A_H40_L4096_d8 | 40 | 1x8 + 4096 | 120.5 | 120.3 | 1.002 | 198.1 |
9.28 | 1.647 |
| A_H40_L4096_d16 | 40 | 1x16 + 4096 | 127.4 | 127.6 | 0.998 | 210.5 |
9.24 | 1.650 |
| A_H24_L1024_d1 | 24 | 1 + 1024 | 36.9 | 36.9 | 1.000 | 77.6 | 9.24 |
2.106 |
| A_H24_L1024_d2 | 24 | 1x2 + 1024 | 37.1 | 37.0 | 1.002 | 90.1 | 9.24 |
2.436 |
| A_H24_L1024_d4 | 24 | 1x4 + 1024 | 37.6 | 37.4 | 1.004 | 94.2 | 9.24 |
2.518 |
| A_H24_L1024_d8 | 24 | 1x8 + 1024 | 37.9 | 38.1 | 0.995 | 102.4 | 9.28
| 2.687 |
| A_H24_L1024_d16 | 24 | 1x16 + 1024 | 46.1 | 46.4 | 0.995 | 81.9 | 9.24
| 1.767 |
| A_H24_L1024_d32 | 24 | 1x32 + 1024 | 63.5 | 63.2 | 1.005 | 103.1 |
9.24 | 1.632 |
| A_H24_L1024_d64 | 24 | 1x64 + 1024 | 99.6 | 99.1 | 1.004 | 156.2 |
9.28 | 1.575 |
| A_H24_L2048_d1 | 24 | 1 + 2048 | 47.1 | 47.1 | 1.000 | 102.4 | 9.28 |
2.174 |
| A_H24_L2048_d2 | 24 | 1x2 + 2048 | 55.3 | 55.3 | 1.001 | 127.7 | 9.28
| 2.310 |
| A_H24_L2048_d4 | 24 | 1x4 + 2048 | 55.4 | 55.6 | 0.996 | 114.2 | 9.24
| 2.055 |
| A_H24_L2048_d8 | 24 | 1x8 + 2048 | 56.9 | 56.4 | 1.008 | 176.1 | 9.28
| 3.122 |
| A_H24_L2048_d16 | 24 | 1x16 + 2048 | 60.0 | 60.2 | 0.997 | 98.4 | 9.28
| 1.634 |
| A_H24_L2048_d32 | 24 | 1x32 + 2048 | 92.4 | 92.4 | 1.000 | 118.7 |
9.28 | 1.285 |
| A_H24_L4096_d1 | 24 | 1 + 4096 | 76.0 | 75.8 | 1.002 | 168.9 | 9.28 |
2.227 |
| A_H24_L4096_d2 | 24 | 1x2 + 4096 | 76.0 | 75.8 | 1.002 | 204.2 | 9.28
| 2.693 |
| A_H24_L4096_d4 | 24 | 1x4 + 4096 | 75.8 | 75.8 | 1.000 | 152.9 | 9.28
| 2.017 |
| A_H24_L4096_d8 | 24 | 1x8 + 4096 | 81.7 | 81.5 | 1.003 | 321.5 | 9.28
| 3.945 |
| A_H24_L4096_d16 | 24 | 1x16 + 4096 | 93.5 | 93.4 | 1.001 | 124.9 |
9.24 | 1.337 |
| A_H20_L1024_d1 | 20 | 1 + 1024 | 36.9 | 36.9 | 1.000 | 76.1 | 9.28 |
2.063 |
| A_H20_L1024_d4 | 20 | 1x4 + 1024 | 36.9 | 36.9 | 1.000 | 86.8 | 9.28 |
2.354 |
| A_H20_L1024_d16 | 20 | 1x16 + 1024 | 44.7 | 44.8 | 0.998 | 72.8 | 9.28
| 1.625 |
| A_H20_L1024_d32 | 20 | 1x32 + 1024 | 55.3 | 55.3 | 1.000 | 92.2 | 9.28
| 1.667 |
| A_H20_L1024_d64 | 20 | 1x64 + 1024 | 86.2 | 86.1 | 1.001 | 138.2 |
9.24 | 1.605 |
| A_H20_L2048_d16 | 20 | 1x16 + 2048 | 55.3 | 55.3 | 1.000 | 86.0 | 9.28
| 1.554 |
| A_H20_L2048_d32 | 20 | 1x32 + 2048 | 73.7 | 73.7 | 1.000 | 108.2 |
9.24 | 1.467 |
| **40 additional workloads** | | | | | | | | |
| A_H80_L1024_d0 | 80 | 1024 | 83.1 | 83.1 | 1.000 | 98.3 | 9.28 | 1.183
|
| A_H80_L1024_d32 | 80 | 1x32 + 1024 | 160.0 | 114.7 | 1.395 | 257.3 |
9.24 | 2.243 |
| A_H80_L1024_d64 | 80 | 1x64 + 1024 | 236.3 | 135.2 | 1.748 | 384.9 |
9.24 | 2.848 |
| A_H80_L2048_d0 | 80 | 2048 | 153.6 | 153.6 | 1.000 | 180.0 | 9.28 |
1.172 |
| A_H80_L2048_d32 | 80 | 1x32 + 2048 | 215.0 | 184.7 | 1.164 | 297.5 |
9.24 | 1.610 |
| A_H80_L2048_d64 | 80 | 1x64 + 2048 | 305.7 | 210.6 | 1.452 | 457.2 |
9.24 | 2.171 |
| A_H80_L4096_d32 | 80 | 1x32 + 4096 | 304.2 | 304.8 | 0.998 | 426.1 |
9.24 | 1.398 |
| A_H80_L4096_d64 | 80 | 1x64 + 4096 | 414.4 | 351.4 | 1.179 | 604.9 |
9.24 | 1.722 |
| A_H40_L1024_d0 | 40 | 1024 | 46.7 | 46.8 | 0.998 | 70.3 | 9.28 | 1.502
|
| A_H40_L1024_d32 | 40 | 1x32 + 1024 | 96.5 | 96.3 | 1.002 | 151.6 |
9.24 | 1.573 |
| A_H40_L1024_d64 | 40 | 1x64 + 1024 | 157.2 | 81.0 | 1.940 | 239.0 |
9.24 | 2.949 |
| A_H40_L2048_d0 | 40 | 2048 | 75.0 | 74.9 | 1.003 | 146.0 | 9.28 |
1.950 |
| A_H40_L2048_d32 | 40 | 1x32 + 2048 | 117.6 | 117.5 | 1.001 | 171.7 |
9.24 | 1.461 |
| A_H40_L2048_d64 | 40 | 1x64 + 2048 | 178.3 | 108.0 | 1.651 | 259.7 |
9.24 | 2.405 |
| A_H40_L4096_d0 | 40 | 4096 | 119.4 | 119.4 | 1.001 | 244.0 | 9.28 |
2.044 |
| A_H40_L4096_d32 | 40 | 1x32 + 4096 | 159.1 | 158.8 | 1.002 | 227.2 |
9.24 | 1.430 |
| A_H40_L4096_d64 | 40 | 1x64 + 4096 | 223.9 | 151.9 | 1.474 | 301.3 |
9.24 | 1.983 |
| A_H24_L1024_d0 | 24 | 1024 | 36.9 | 36.9 | 1.000 | 61.5 | 9.28 | 1.667
|
| A_H24_L2048_d0 | 24 | 2048 | 47.1 | 47.1 | 1.000 | 108.3 | 9.28 |
2.300 |
| A_H24_L2048_d64 | 24 | 1x64 + 2048 | 112.8 | 113.0 | 0.998 | 169.6 |
9.24 | 1.501 |
| A_H24_L4096_d0 | 24 | 4096 | 75.8 | 75.8 | 1.000 | 156.3 | 9.28 |
2.062 |
| A_H24_L4096_d32 | 24 | 1x32 + 4096 | 103.2 | 101.8 | 1.014 | 143.0 |
9.28 | 1.405 |
| A_H24_L4096_d64 | 24 | 1x64 + 4096 | 138.8 | 138.7 | 1.000 | 194.2 |
9.28 | 1.400 |
| A_H20_L1024_d0 | 20 | 1024 | 36.9 | 36.9 | 1.000 | 57.5 | 9.28 | 1.561
|
| A_H20_L1024_d2 | 20 | 1x2 + 1024 | 36.9 | 36.9 | 1.000 | 89.9 | 9.28 |
2.438 |
| A_H20_L1024_d8 | 20 | 1x8 + 1024 | 37.0 | 37.0 | 1.000 | 102.4 | 9.24
| 2.771 |
| A_H20_L2048_d0 | 20 | 2048 | 46.5 | 46.4 | 1.003 | 100.3 | 9.28 |
2.163 |
| A_H20_L2048_d1 | 20 | 1 + 2048 | 47.1 | 47.1 | 1.000 | 100.1 | 9.28 |
2.125 |
| A_H20_L2048_d2 | 20 | 1x2 + 2048 | 47.1 | 47.1 | 1.000 | 126.8 | 9.28
| 2.691 |
| A_H20_L2048_d4 | 20 | 1x4 + 2048 | 47.1 | 47.1 | 1.000 | 114.1 | 9.28
| 2.422 |
| A_H20_L2048_d8 | 20 | 1x8 + 2048 | 55.3 | 55.3 | 1.000 | 181.8 | 9.28
| 3.288 |
| A_H20_L2048_d64 | 20 | 1x64 + 2048 | 96.5 | 97.0 | 0.995 | 151.6 |
9.24 | 1.563 |
| A_H20_L4096_d0 | 20 | 4096 | 66.8 | 66.8 | 1.001 | 147.5 | 9.28 |
2.209 |
| A_H20_L4096_d1 | 20 | 1 + 4096 | 66.8 | 66.8 | 1.001 | 163.8 | 9.28 |
2.454 |
| A_H20_L4096_d2 | 20 | 1x2 + 4096 | 66.9 | 66.9 | 1.000 | 195.8 | 9.28
| 2.929 |
| A_H20_L4096_d4 | 20 | 1x4 + 4096 | 66.8 | 66.7 | 1.001 | 146.7 | 9.24
| 2.200 |
| A_H20_L4096_d8 | 20 | 1x8 + 4096 | 67.5 | 67.5 | 1.000 | 125.7 | 9.28
| 1.864 |
| A_H20_L4096_d16 | 20 | 1x16 + 4096 | 75.8 | 75.8 | 1.000 | 133.6 |
9.24 | 1.763 |
| A_H20_L4096_d32 | 20 | 1x32 + 4096 | 92.8 | 92.5 | 1.004 | 142.9 |
9.24 | 1.546 |
| A_H20_L4096_d64 | 20 | 1x64 + 4096 | 118.2 | 117.6 | 1.005 | 176.5 |
9.24 | 1.501 |
| **Geomean, 147 target workloads** | | | | | 1.000 | | | 1.788 |
| **Geomean, 40 additional workloads** | | | | | 1.082 | | | 1.918 |
| **Geomean, all 187 workloads** | | | | | 1.017 | | | 1.815 |
| **Minimum, all 187 workloads** | | | | | 0.993 (A_H40_L2048_d16) | | |
1.089 (A_H80_L65536_d0) |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added hybrid prefill on supported Blackwell GPUs, allowing eligible
one-token sequences to run through a specialized route while other
sequences use the standard prefill path.
* Hybrid planning considers workload characteristics and falls back to
the standard plan when hybrid execution is unsuitable.
* Added one-token prefill support for FP32, BF16, and FP16, including
state-pool handling.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [20f6c8b](https://github.com/flashinfer-ai/flashinfer/commit/20f6c8be73bfad01636445688333aa60bb52d869)

- **作者**: eigen
- **时间**: 2026-12-03T21:01:05Z
- **提交信息**: fix(cake_moe_alltoall): MXFP8 block scales just above 2^-127 take byte 1 (#10350)

The Cake MNNVL MoE all-to-all backend ships 33 kernels for SM100 and
SM103. They cover dispatch with its prepare and sanitize steps, combine
staging and publication, and the combine itself in generic, vectorized
BF16 and fused block-quantized (MXFP8, MXFP4, NVFP4) variants. This PR
regenerates the 12 kernels that block-quantize: the standalone quantizer
`quantize_combine` and the 11 fused `combine_quantized_top_k_*` kernels.
These kernels computed the MXFP8 scale byte from `block_max * (1/448)`.
When the scale lies in (2^-127, 2^-126), the module's fast-math flags
flush it to 0. That block got byte 0 instead of 1, and its larger
elements saturated to ±448. The kernels now take the byte from the bits
of `block_max` and scale with a packed multiply that does not flush.
MXFP4 and NVFP4 codes and scales are unchanged. The baseline is the
previous Cake kernels on main, which came in #10310. Against it,
`quantize_combine` runs at 0.99x-1.03x on GB300 and 0.98x-1.05x on
GB200. Of the measured fused kernels, `combine_quantized_top_k_10` is at
parity (1.00x) and `combine_quantized_top_k_22` (MXFP8) runs at 1.04x on
both GPUs.

| kernel | tokens | hidden | top_k | output | GB300 main (us) | GB300
this PR (us) | GB300 speedup | GB200 main (us) | GB200 this PR (us) |
GB200 speedup |
|---|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|
| quantize_combine | 16 | 4096 | 2 | NVFP4 128x4 | 1.95 | 1.93 | 1.01x |
2.00 | 1.99 | 1.00x |
| quantize_combine | 128 | 4096 | 2 | NVFP4 128x4 | 2.05 | 2.07 | 0.99x
| 2.06 | 2.10 | 0.98x |
| quantize_combine | 1024 | 4096 | 2 | NVFP4 128x4 | 3.54 | 3.53 | 1.00x
| 3.79 | 3.71 | 1.02x |
| quantize_combine | 16 | 7168 | 8 | MXFP4 128x4 | 1.97 | 1.96 | 1.00x |
2.05 | 2.04 | 1.00x |
| quantize_combine | 128 | 7168 | 8 | MXFP4 128x4 | 2.20 | 2.21 | 0.99x
| 2.15 | 2.12 | 1.01x |
| quantize_combine | 1024 | 7168 | 8 | MXFP4 128x4 | 5.27 | 5.21 | 1.01x
| 5.41 | 5.26 | 1.03x |
| quantize_combine | 16 | 7168 | 8 | MXFP8 linear | 1.92 | 1.90 | 1.01x
| 1.99 | 1.96 | 1.01x |
| quantize_combine | 128 | 7168 | 8 | MXFP8 linear | 2.10 | 2.10 | 1.00x
| 2.07 | 2.01 | 1.03x |
| quantize_combine | 1024 | 7168 | 8 | MXFP8 linear | 4.75 | 4.61 |
1.03x | 4.83 | 4.61 | 1.05x |
| quantize_combine | 16 | 7168 | 8 | NVFP4 128x4 | 1.95 | 1.93 | 1.01x |
2.01 | 1.99 | 1.01x |
| quantize_combine | 128 | 7168 | 8 | NVFP4 128x4 | 2.16 | 2.18 | 0.99x
| 2.15 | 2.14 | 1.01x |
| quantize_combine | 1024 | 7168 | 8 | NVFP4 128x4 | 4.98 | 4.96 | 1.00x
| 5.28 | 5.20 | 1.02x |
| combine_quantized_top_k_10 | 16 | 4096 | 10 | NVFP4 128x4 | 10.00 |
10.05 | 1.00x | 10.45 | 10.47 | 1.00x |
| combine_quantized_top_k_10 | 128 | 4096 | 10 | NVFP4 128x4 | 10.19 |
10.16 | 1.00x | 10.59 | 10.57 | 1.00x |
| combine_quantized_top_k_10 | 1024 | 4096 | 10 | NVFP4 128x4 | 27.90 |
27.85 | 1.00x | 28.88 | 28.82 | 1.00x |
| combine_quantized_top_k_22 | 16 | 4096 | 22 | MXFP8 linear | 13.35 |
12.86 | 1.04x | 13.73 | 13.26 | 1.04x |
| combine_quantized_top_k_22 | 128 | 4096 | 22 | MXFP8 linear | 13.43 |
12.97 | 1.04x | 13.79 | 13.29 | 1.04x |
| combine_quantized_top_k_22 | 1024 | 4096 | 22 | MXFP8 linear | 49.63 |
47.74 | 1.04x | 51.04 | 49.02 | 1.04x |

Kernel time on NVIDIA GB300 (sm_103a) and NVIDIA GB200 (sm_100a), CUDA
13.5.

The other 21 kernels keep their bytes, and the module ships on sm_100a
and sm_103a.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded coverage for MXFP8 MoE combine operations with very small
scale values across three scale-factor layouts, including existing
zero-block test cases. This helps verify output behavior across a wider
range of input patterns.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [7865a35](https://github.com/flashinfer-ai/flashinfer/commit/7865a354fd869d2220a442484ddf304c3bff67e1)

- **作者**: Devanshi Jain
- **时间**: 2026-12-03T20:56:15Z
- **提交信息**: fix(gemm): refuse an mm_mxfp8_mxfp4 weight that is not 32-byte aligned on SM100 / SM103 (#10280)

<!-- .github/pull_request_template.md -->

## 📌 Description

### Motivation

`flashinfer.mm_mxfp8_mxfp4` checks that the e2m1 weight `b` starts at a
16-byte-aligned address.
On SM100 / SM103 that is not enough: on a B200, a weight at 16 or 48
bytes past an allocation passes the check, and the kernel faults with
`CUDA error: misaligned address`.
The fault is asynchronous and sticky: the next unrelated CUDA call in
the process (`torch.ones(4, device="cuda") * 2`) fails with the same
error.

- Cause: this class's TMA reads the weight through
`CU_TENSOR_MAP_DATA_TYPE_16U4_ALIGN16B`, which needs a 32-byte-aligned
global address
([`cuTensorMapEncodeTiled`](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__TENSOR__MEMORY.html)).
- A view at an offset into a larger buffer can start at 16 mod 32.

### Modifications

- `mm_mxfp8_mxfp4_batch_invariant`: the SM100 / SM103 class refuses a
`b` that is not 32-byte aligned before the launch
(`BatchInvariantUnsupportedError`), for both values of
`batch_invariant`.
- The SM107 class reads the packed weight and keeps the 16-byte check.
- `_check_base` takes the alignment as an argument; both docstrings
state the rule; a new test covers offsets 16 to 96.

### Results (1x B200, main 7e4fb7f35, nvidia-cutlass-dsl 4.8.0)

| weight `b` offset (bytes), M = 8 and M = 300 | main | this PR |
|---|---|---|
| 8 | refused (16-byte check) | refused (16-byte check) |
| 16, 48 | kernel fault: `misaligned address` | refused before the
launch |
| 0, 32, 64, 96, 128 | bits equal to the aligned call | bits equal to
the aligned call |

A, both scale buffers and `out` at 16 and 48 bytes give the aligned
call's bits on main: only `b` faults.
`tests/gemm/test_batch_invariant_mm_mxfp8_mxfp4.py`: 54 passed, 7
skipped (main: 52 passed, 7 skipped); without the fix the new test fails
2 of 2 (`DID NOT RAISE`).

<details><summary>Probe, design, not run</summary>

- Probe: one process per case (a fault stays in the process), N = K =
4096, `flashinfer.mm_mxfp8_mxfp4`. One operand is copied into a fresh
buffer at the given byte offset, and the output bits are compared with
the call on the aligned operands.
- Refused rather than copied: the class already refuses a `b` that is
not 16-byte aligned instead of copying it, and a copy would allocate a
weight-sized buffer on every call.
- #10266 (open) applies the same 32-byte rule to the MXFP4 x MXFP8 MoE
weights that `prepare_quantized_weights` uses in place.
- Not run: SM103 and SM107. On SM107 the new test checks both classes
there: the 32-byte refusal of the SM100 class, and a 16-byte offset
through the packed `mxfp4w8a_k64` class.

</details>

## 🔍 Related Issues

#10266 (open: the same 32-byte rule for in-place MXFP4 x MXFP8 MoE
weights).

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
reviewers may adjust):
`tests/gemm/test_batch_invariant_mm_mxfp8_mxfp4.py`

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

- Not a duplicate: no open or closed issue or PR covers the
`mm_mxfp8_mxfp4` weight alignment (searched 2026-12-02).
- AI-assisted.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Weight matrices with addresses that do not meet the required alignment
are now rejected with a clear error, helping prevent unsupported
operations.

* **Documentation**
* Clarified that weight addresses must be 32-byte aligned on
SM100/SM103, or 16-byte aligned on SM107. Views with offsets that break
the applicable alignment are also documented as unsupported.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [cddf262](https://github.com/flashinfer-ai/flashinfer/commit/cddf262da08dfa1af8bbbc3c09e1cbf332c5f0a6)

- **作者**: Brian K. Ryu
- **时间**: 2026-12-03T20:52:52Z
- **提交信息**: feat(batch_invariant): the NVFP4 4over6 recipe as batch-invariant classes (per-tensor and per-token, MAE / MSE) (#9913)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

Stacked on #9912. `nvfp4_quantize(...,
nvfp4_4over6=NVFP44Over6Config(...), batch_invariant=True)` and
`fp4_quantize(..., nvfp4_4over6_config=..., batch_invariant=True)`
(NVFP4 only) raised `BatchInvariantUnsupportedError` since #9430 ("a
candidate search is another specification"). This PR adds the recipe as
six batch-invariant classes of the same engine and kernel:
`nvfp4.quant.4over6.{mae,mse}` (per-tensor; `e4m3_max` only sets the
caller's global scale, so 448 and 256 are one class each) and
`nvfp4.quant.4over6.{mae,mse}.pertoken.e4m3max{448,256}` (per-token; the
row scale's base `1 / (6 e4m3_max)` and the error denominator `6
e4m3_max` are class constants).

**The class is the recipe on its exact path** -- what
`FLASHINFER_DISABLE_FP4_QUANT_FAST_MATH=1` with
`err_use_fast_math=False` computes in the CUDA kernel
(`cvt_warp_fp16_to_fp4`, `nvfp4Recipe.h`) and what
`ref_fp4_quant_te(..., disable_fp4_quant_fast_math=True)` reproduces:
per 16-element block the two candidate scales `sf6 = mul(div(amax, 6),
gs)`, `sf4 = mul(sf6, 1.5)` (each `cvt.rn.satfinite.e4m3`), the two
encode scales `fmin(div(1, mul(sfd, div(1, gs))), FLT_MAX)`, the two
code sets, each candidate's reconstruction (`mul(mul(q, sfd), div(1,
gs))` per tensor; `div(mul(mul(q, sfd), ramax), 6 e4m3_max)` per token),
the error terms `fabs(d - x)` (MAE) or `(d - x)^2` (MSE) summed as ONE
16-step chain in element order (Blackwell's 16-elements-per-thread
order; the 8 + 8 + shuffle order of older toolchains is not a class),
the selection `E4 < E6` (a tie keeps 6) and the zero rule (a block with
`amax = 0` stores the scale byte 0 and `+0` codes; a per-token row with
`ramax = 0` stores the per-token scale 0). Every floating-point op is a
`.rn` intrinsic or a declared exact primitive (`fabs`, `fmin`, `nzor`,
the sign-flip `neg`, the select `zsel`, the conversions);
`err_use_fast_math=True` (fp16 candidate decoding) is not a class and
raises.

**Guarantees, as for the plain classes**: run-to-run determinism (incl.
CUDA-graph replay and PDL), batch invariance (a row's codes, scale bytes
and per-token scale depend on the row alone: permutation, sub-batch and
padding-bucket tests), configuration agreement over the whole enumerated
space (`valid_configs_4over6`: the plain space's members with 16
elements per thread -- the block's error sum is a register-level fold,
so one thread holds a block; the plain dispatcher's picks were all such
members), the same bits for a bf16 / f16 tensor and its fp32 widening,
and bitwise identity with FlashInfer's own CUDA 4over6 kernel on its
exact path (codes, scale bytes, per-token scales) on sm_100 and sm_107.

**Performance** (the sandbox bench, cold L2, CUDA-graph replay, an
exclusive GPU after the health gate; baselines: FlashInfer's own 4over6
kernels, `backend="cuda"` and `"cute-dsl"` with the explicit
`NVFP44Over6Config(err_use_fast_math=False)`; ratio = the better
baseline / ours; rows 1..16384 x K 512..16384, bf16, 90 points per
class):

| class | Rubin NVL8 (SM107) geomean | share >= 0.95 | M <= 64 | M >=
1024 | B200 (SM100) geomean |
|---|---|---|---|---|---|
| per-tensor MAE | 1.134 | 0.94 | 1.05 | 1.27 | 1.177 |
| per-tensor MSE | 1.120 | 0.94 | 1.05 | 1.25 | 1.181 |
| per-token MAE | 1.101 | 0.68 | 0.90 | 1.45 | 1.251 |
| per-token MSE | 1.107 | 0.64 | 0.90 | 1.46 | 1.262 |

The per-token kernel at M <= 64 (9-14 us against FlashInfer's CuTe-DSL
kernel's 7-11 us) is the open item; FlashInfer's CUDA per-token 4over6
kernel does not run inside a CUDA-graph capture here ("operation failed
due to a previous error during capture"), so the per-token baseline is
the CuTe-DSL kernel alone. Host overhead on the PR 12 API: on an
exclusive Rubin GPU with #9620's protocol (1000 calls, wall before the
synchronize, median of 5, one process per cell; bf16, K in {4096, 16384}
x M in {1, 4096}): per-tensor 17.0 us per call (the operator's own path
17.1), per-token 18.0 (the operator 72.8: three kernels and a
device-to-host copy per call); the plain classes 15.2 / 16.5 in the same
session. Device time at K = 16384 x M = 4096: per-tensor 36 us against
the CUDA 4over6 kernel's 127, per-token 75 against 187.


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

* **New Features**
* Added NVFP4 4-over-6 quantization options for per-tensor and per-token
workflows, with MAE or MSE error selection and supported e4m3 limits.
* Added recipe-based dispatch and reference behavior, including
candidate selection by reconstruction error and defined handling for
ties and zero-valued blocks.
* **Documentation**
* Updated quantization guidance to describe supported options, dispatch
restrictions, and scale handling.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [3f13483](https://github.com/flashinfer-ai/flashinfer/commit/3f1348311af227f60b3e235ebecfd6b7bd17e7f5)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-03T20:27:03Z
- **提交信息**: feat(batch_invariant): multi-token verify (MTP) for the KDA class (#9782)

## Summary

Adds speculative decode (multi-token verify, MTP) to the batch-invariant
KDA class `kda.bf16.c16`: `recurrent_kda(..., num_spec_tokens=S,
num_accepted_tokens=, batch_invariant=True)`, plus
`recurrent_kda_batch_invariant_verify` and
`recurrent_kda_batch_invariant_accept` in
`flashinfer.batch_invariant.kda.api`. The class refused
`num_spec_tokens` until now, and every published GLM-5.3-Flash recipe
turns MTP on. The state stays fp32.

A verify of `1 + S` tokens per request (at most 16) returns, for a
request at position `p`, the rows `p .. p + S` of its prefill, which are
also the rows `1 + S` single decode steps return. Settling the verify
with `a` rows kept leaves the slot bit for bit in the state `a` single
decode steps leave: pool state, open-row count, decay prefix, cached
rows, bf16 copy. So verify, decode, chunked prefill and prefill remain
one class. A verify of one token is
`recurrent_kda_batch_invariant_verify`; `num_spec_tokens=0` or `False`
on the operator is an ordinary call.

## How it works

The class has no state between 16-token boundaries (a slot is the fp32
boundary state plus the open chunk's cached rows), so it cannot fill the
`[N, 1 + S]` checkpoint slots today's speculative decode uses. It takes
one slot per request, refuses the checkpoint form, and settles the
verify itself.

- The rows come from the existing step kernel in its span form (one
launch for all `1 + S` rows). No new row arithmetic.
- The span form gains one optional store: the decay prefix after each
row. That prefix is a running vector the kernel overwrites per row, and
it is the only thing a rollback inside a chunk cannot recover.
- One new kernel (`include/flashinfer/kda/batch_invariant_verify.cuh`)
moves bytes and counts only. Before the span it records what the span
will overwrite: the count and prefix, and, only when the rows cross a
boundary, the boundary state and the cached rows the next chunk
replaces. In the same launch it settles the slot's previous verify:
count and prefix of the kept position, and the recorded state and rows
back when the kept rows stop before a boundary the launch crossed. No
row is run again.
- A verify is two launches and reads nothing back to the host, so it is
capturable in a CUDA graph after one eager verify on the pool.

`num_accepted_tokens=None` keeps all rows (the backends read `None` as
checkpoint slot 0). A settlement refers to the slot's latest verify and
has to come before any other call on the slot. It is dropped when
anything wrote the slot since: the slot's count word now carries the
open-row count in its low four bits and a write number above them, which
every decode step, multi-token step and begin advances, so a later write
is seen whatever the gates are; a replaced state shows in the stamp, and
a prefill or reset drops the record explicitly.

## Refused inputs

Each of these raises `BatchInvariantUnsupportedError` before the slot
changes:

- a verify `output` that shares memory with the pool or with a tensor
the kernel reads (an input, a parameter, the slot or count tensors);
- a `scale` that is not finite as the float32 the kernels take, on the
operator, the verify and `recurrent_kda_batch_invariant_extend`;
- a pool with no slot;
- another extent of the same buffer while a verify is unsettled or rows
are open (a refused switch leaves every registered extent as it was);
- state checkpoints together with `num_spec_tokens`, the `[N, 1 + S]`
slot form, and `num_accepted_tokens` without `num_spec_tokens` (other
than `None`, `False` or `0`).

Strided `A_log` / `dt_bias` and a misaligned `output` are accepted and
give the same rows. A caller's `output` gets its autograd version bumped
after the verify writes it.

## Fingerprint

The optional store and the count word's write number are in
`include/flashinfer/kda/batch_invariant_decode.cuh`, a fingerprint
source of the class, and its launcher gains the argument, so
`fingerprint("recurrent_kda")` changes (to
`kda-bf16-c16-engine-7713076d6c5926e6`). The rows and states do not:
every existing class test passes, the rows and states are bit for bit
those of main on the same inputs, and on each device the output hashes
recorded with the kernel before the edit (105 files, existing class
tests and the verify) are asserted unchanged after it. Readers of the
count word mask the low four bits.

An alternative without the edit exists on a second branch (snapshot,
restore, then run the kept rows again through the unchanged kernel). It
keeps the fingerprint and costs more kernel time than the same tokens as
single decode steps whenever a draft is rejected (0.62x to 0.85x), so it
is not proposed here.

## Performance

One layer, 16 heads (GLM-5.3-Flash at TP 4), 6 tokens per request (5
drafts), requests at mixed chunk phases, 3.6 to 5 rows kept on average.
CUPTI kernel time of one round in microseconds with a cold L2, then the
ratio (other path / verify, above 1 means the verify is faster) against
the same tokens as six batch-invariant decode steps, and against today's
speculative decode on an fp32 and on a bf16 pool.

| Part | batch 1 | batch 8 | batch 64 | batch 256 |
|---|---|---|---|---|
| Vera Rubin NVL72 | 17 / 1.71 / 0.74 / 0.65 | 26 / 1.15 / 0.75 / 0.48 |
63 / 1.28 / 1.61 / 0.83 | 175 / 1.17 / 2.18 / 1.15 |
| Vera Rubin NVL4 | 17 / 1.73 / 0.77 / 0.67 | 26 / 1.16 / 0.76 / 0.49 |
66 / 1.27 / 1.64 / 0.81 | 182 / 1.19 / 2.24 / 1.14 |
| GB300 | 20 / 1.83 / 0.69 / 0.59 | 31 / 1.23 / 0.81 / 0.52 | 92 / 1.21
/ 1.48 / 0.89 | 285 / 1.18 / 1.78 / 1.09 |
| GB200 | 19 / 1.78 / 0.69 / 0.59 | 31 / 1.20 / 0.83 / 0.52 | 93 / 1.21
/ 1.49 / 0.88 | 288 / 1.16 / 1.78 / 1.10 |
| B300 | 20 / 1.79 / 0.68 / 0.59 | 31 / 1.19 / 0.82 / 0.51 | 95 / 1.19 /
1.49 / 0.88 | 296 / 1.17 / 1.79 / 1.10 |
| B200 | 21 / 1.83 / 0.69 / 0.58 | 32 / 1.23 / 0.82 / 0.50 | 100 / 1.21
/ 1.46 / 0.85 | 313 / 1.15 / 1.73 / 1.06 |

Cell: verify [us] / six decode steps ratio / default fp32 ratio /
default bf16 ratio.

- Against six decode steps the verify is 1.15x to 1.83x faster in kernel
time and 1.14x to 3.6x in host wall time of an eager call.
- Against today's speculative decode on the same fp32 state it is at
0.68 to 0.83 at batch 1 and 8 and 1.46x to 2.24x faster at batch 64 and
256. Against a bf16 state (not in the class) it is at 0.48 to 0.67 at
batch 1 and 8, 0.81 to 0.89 at batch 64 and 1.06 to 1.15 at batch 256.
- The cost does not depend on how many drafts are kept. About a quarter
of a round at large batch is the record of the boundary state on the
rounds that cross a boundary (64 KB read and written per head).
- The table was measured on the first version of this branch. With the
count word and the refusals added, the kernel time of a decode step is
0.99 to 1.02 of main's on the six parts (median 1.00), of a 6-token step
0.99 to 1.01 and of a 16-token step 0.99 to 1.04. On the host, the
overlap refusal adds about 2 us to a verify with `output=` (about 33 us
per eager call), the version bump and scale check about 0.5 us more, and
a decode step about 0.4 us (under 2 %). Not re-measured since the last
merge of main.
- With 3 tokens per request the verify is level with three decode steps
at batch 64 and 256 (0.94 to 1.03) and 1.4x to 1.6x faster at batch 1
and 8. At 64 heads the ratios are the 16-head ones at four times the
batch.

## Tests

`tests/kda/test_batch_invariant_kda_verify.py`, every comparison
bitwise: verifies of 1, 2, 6, 9 and 16 tokens at 64, 32, 16 and 8 heads
(and 3 and 12), requests starting on both sides of the first three chunk
boundaries, five rounds with every kind of settlement (all rows kept,
one, none, a count of its own, rejected drafts replaced by other
tokens). Each verify is compared with the prefill of the kept tokens
plus the drafts and with single decode steps on a twin pool; after
settlement the whole class state is compared with the twin. Also: batch
1 / 3 / 8, the operator spelling in both layouts, rerun, two fresh
processes, CUDA-graph replay across boundaries with changing kept
counts, a graph mixed with eager verifies of other sizes, a stale verify
after 16 further tokens with random and with constant gates, replaced
state, reset, a prefill right after a live verify, slot outside the
pool, strided parameters, a record first made in inference mode, extent
switches, and the refusals.

Passed on B200 (SM100), GB200 (SM100), B300 and GB300 (SM103), Vera
Rubin NVL72 and NVL4 (SM107): 84 verify tests and 225 class, Lean and
stateless tests on each, with main's own tests alongside. Same output
hashes on B200 and B300, on GB200 and GB300, and on the two Vera Rubin
systems. The last two commits (the scale check, the neutral values, the
extent switch and seven more tests, 91 in the file) ran on an SM100 part
only; each new test fails without the change it covers.

Lean: `BIKernels/Kda.lean` gains the count and record arithmetic of the
verify with generated cases; the settlement kernel itself is covered by
the device tests, not modelled.

## Not covered

- Duplicated slots in one verify, and `cu_seqlens` in the packed form
(taken as the stride without being read), as documented.
- A count word that wraps: a verify left unsettled across exactly a
multiple of 2^27 later writes to its slot, ending at the same position
with the same decay prefix, would still be settled.
- Two overlapping extents of one buffer in use at the same time, two
threads on a pool's first call, and a captured graph replayed after its
pool was freed: unchanged from main.
- The decode step's `output=` is not checked for overlap with its inputs
and gets no version bump: unchanged from main, a per-call cost question
for a separate change.
- A verify longer than 16 tokens (longer appends remain
`recurrent_kda_batch_invariant_extend`, which keeps no record).
- A bf16 state, tree verify (top-k above 1), and the short conv state
around the kernel, which the engine widens by the draft length itself.
- Engine wiring: SGLang and vLLM pass per-token checkpoint slots today
and need a small change to pass one slot per request and the kept count.
- Bit equality of the verify between x86 and aarch64 hosts was not
compared on identical inputs (the tests' random inputs differ between
the two host architectures).

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added speculative multi-token verification and acceptance settlement
for batch-invariant KDA, with per-sequence accepted-token counts.
* Verification supports up to 16 speculative tokens per sequence and
restores state to reflect the accepted prefix.
* Added separate verification and acceptance helpers, plus support for
JIT and ahead-of-time compilation on supported hardware.
* Verification requires an initial state pool and the expected number of
tokens per sequence.
* **Documentation**
* Documented verification, acceptance, state handling, and usage
requirements.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [82127c9](https://github.com/flashinfer-ai/flashinfer/commit/82127c94ea565f55716a1ae217e557042c8af7b8)

- **作者**: Devanshi Jain
- **时间**: 2026-12-03T20:10:33Z
- **提交信息**: fix(batch_invariant): fill F_KEY_LO on the device for custom masks under use_cuda_graph=True (#10334)

<!-- .github/pull_request_template.md -->

## 📌 Description

follow-up to #10273 (merged): the device-side fill promised in [#10273
(comment)](https://github.com/flashinfer-ai/flashinfer/pull/10273#issuecomment-7355815833).

bug: with `use_cuda_graph=True` and a custom mask, a nan in a kv page
below a q tile's first visible key still reaches the output.

cause: the cuda-graph planner reads nothing of the mask back, so field
15 (`F_KEY_LO`) stays 0 and the row body zeroes no v row below that key.

fix: `plan()` already writes each mask to the gpu as one byte per key.
from those bytes it now takes each q tile's first visible key and writes
it into field 15 of every unit row after `fill()` (no kernel change).

a q tile whose rows see no key gets `kv_len`, the eager planner's value
since #10273. the paired kernel bounds two q tiles by the smaller value,
so 0 there would let the nan into the partner's rows.

| b200, head dim 64 / 128 / 256, nan k / v below each mask's first
visible key | main | this pr |
|---|---|---|
| graph, a new mask before every replay: query tokens with a non-finite
output | 2,727 of 2,757 | 0 |
| the same: query tokens whose bits differ from an eager call on the
clean cache | 2,727 of 2,757 | 0 |
| graph, paired placement, head dim 64, a q tile with keys next to one
without: non-finite rows of the tile with keys | 32 of 32 | 0 |

- `F_KEY_LO` equals the eager planner's on all 88,125 rows of the unit,
lone-pair and pair tables of 300 random batches, checked on the cpu
(main's cuda-graph planner writes 0; 74,497 of those rows have a
non-zero eager value).
- clean caches: 50 of 50 graph outputs bitwise equal to main's.
- tests: the 2 new tests (4 cases) fail on main and pass here; the 6
batch-invariant attention test files pass.
- cost: no readback, no host sync. `plan()` host time +0.3 ms (8
requests x 8 tokens over 2,048 keys: 0.64 → 0.96 ms); gpu work queued by
`plan()` +0.05 to +0.10 ms (mean of two runs); replay time unchanged.

<details><summary>details, tests and raw output</summary>

- setup: 1x b200 (driver 615.71.09), torch 2.12.0+cu132, cuda 13.2, all
five nvidia-cutlass-dsl packages pinned to 4.8.1. trees: main b3ebfaa02
(#10273 is 0abd4cc34), this pr 9b37d5faf (one commit on b3ebfaa02); one
clone with the trees checked out in place, a fresh jit workspace per
tree.
- by file:
- `engine.py`: `prepare_key_words` takes `unit_tiles` (each unit row's q
tile) and returns `key_lo`. `_unit_first_keys` computes it on the
byte-per-key block before the in-place pack: every 128 bytes are one
128-key tile of one row, so one `max` gives each row tile its first set
byte; `searchsorted` maps each row tile to its q tile (a q tile's rows
are one run of row tiles), and `scatter_reduce(amin)` from the request's
`kv_len` takes the min per q tile. the runs depend on the lengths alone
and go to the gpu with `unit_tiles` in one page-locked copy.
`plan_attention` computes `unit_tiles` from the unit table `fill()` will
write and, after `fill()`, copies `key_lo` into field 15 of those rows.
`FixedLaunch.launch_units()` is `fill()`'s unit-table step (the pair
table under the paired placement), split out so `plan_attention` knows
the rows first.
- `plan.py`, `blocks/mma.py`, `wrappers.py`: comments and docstrings
only (the kernel code is unchanged).
- a q tile without a visible key: the device min starts from the
request's `kv_len` (the `scatter_reduce` initial value), so such a tile
gets `kv_len`, the eager planner's value. the row body then zeroes all
of its v rows (its rows store +0 either way, so clean-cache bits are
unchanged), and in a pair the kernel's min keeps the partner's bound.
- the replan stays one transaction: the values are computed off to the
side before `fill()`, and the copy into field 15 sits next to the key
words' copy, after it.
- same-shape replans (`build_array_plan`'s shortcut reuses the last
plan's tables) recompute the bound from the new mask; the first test
covers it (the shortcut is asserted taken).
- what stays as before (as in #10273): only keys below a q tile's first
visible key are zeroed; a nan in a key above it that no row sees still
reaches p·v.
- cost: about 16 small torch ops plus one page-locked copy per plan. the
number of ops does not grow with the batch; their gpu work grows with
the mask bytes. `plan()` host time is measured with the gpu busy on a
~10 ms spin, so any host wait on the device would show as ~10 ms (none
does). main's first run of the b8 row (0.827 ms) is 0.18 ms above its
second (0.644 ms); the other rows repeat within 0.07 ms.
- tests (`test_batch_invariant_attention_ranges.py`):
- `test_cuda_graph_key_sets_ignore_nan_keys_below_the_first_visible_key`
(head dim 64 / 128 / 256): wrapper, one capture, five plans (the second
has the first one's lengths and a new mask; one batch has a single q
tile; three have a q tile whose rows see no key), nan k / v at every key
below each request's first visible key and v = 48 at it; bits equal an
eager call on the clean cache, and every unit row's `F_KEY_LO` equals
the eager plan's.
-
`test_cuda_graph_key_set_bound_under_every_unit_kind_and_the_paired_placement`
(head dim 64): engine fixed launch, fused / split + in-kernel fold /
split + fixup / a window, keyless q tiles, and the paired placement at
sm count 1 (real pairs and pairs of a keyless tile with a keyed one
asserted); same checks.
- not a duplicate: all 1,177 open prs checked on 12/03 (titles, files,
and the diffs of those touching these files): none computes `F_KEY_LO`
or touches `prepare_key_words`, `fill` or `launch_units`. open prs
touching the same files: #9290, #9737, #9741, #9742, #9792, #9793
(`engine.py`), #2830, #10236 (`wrappers.py`).

```text
cpu (keylo_cpu_check.py: 300 random key-set batches, with and without windows; unit, lone-pair and pair tables)
  unit rows checked 88125 (F_KEY_LO > 0: 74497), mismatches vs the eager planner 0
the 2 new tests (4 cases, -k cuda_graph_key_set)
  main (b3ebfaa02, this pr's test file)   4 failed, 79 deselected, 156 warnings in 43.77s
  this pr (9b37d5faf)                     4 passed, 79 deselected, 177 warnings in 59.99s   (cold jit cache)
                                          4 passed, 79 deselected, 25 warnings in 12.39s    (warm)
mutants (one edit each; the 4 cases)
  bound + 1                                         4 failed
  bound - 1                                         4 failed
  no copy into field 15                             4 failed
  keyless q tile -> 0 in both planners (before #10273's 49ce11783)   4 failed
non-finite query tokens under graph replay (gap_count_graph.py, the first test's steps)
  main     D=64 904 / 919, D=128 904 / 919, D=256 919 / 919   TOTAL 2727 / 2757 (bits != eager clean 2727 / 2757)
  this pr  D=64 0 / 919,   D=128 0 / 919,   D=256 0 / 919     TOTAL 0 / 2757    (bits != eager clean 0 / 2757)
q tiles without a visible key (keyless_probe.py, head dim 64; nan below the first visible key)    main -> this pr
  graph, rows of the keyless tile                                         32 / 32 -> 0 / 32
  graph, other rows                                                      139 / 145 -> 0 / 145
  eager, rows of the keyless tile                                          0 / 32 -> 0 / 32
  graph paired, rows of the tile with keys (partner keyless, 8 pairs)     32 / 32 -> 0 / 32   (F_KEY_LO pair (0, 0) -> (300, 1000))
clean caches, main vs this pr (bits_graph.py: 5 captures, 11 plans each, 10 with query rows)
  graph outputs bitwise equal: 50 / 50 tensors (44417024 bf16 elements)
plan() / replay, ms, median of 40 (time_graph.py; runs in order main, this pr, main, this pr)
  batch                         plan host                 plan queued gpu         replay
  verify b8 q8 kv2048 d128      0.827 0.644 | 0.958 0.968   0.065 0.065 | 0.113 0.113   0.054 0.054 | 0.054 0.054
  verify b64 q8 kv2048 d128     1.332 1.268 | 1.601 1.587   0.325 0.325 | 0.381 0.382   0.100 0.100 | 0.100 0.100
  verify b64 q16 kv8192 d128    1.315 1.261 | 1.615 1.594   0.348 0.334 | 0.453 0.437   0.400 0.400 | 0.400 0.400
  late b4 q128 kv4096 d128      0.583 0.574 | 0.886 0.897   0.053 0.053 | 0.119 0.112   0.065 0.065 | 0.065 0.065
  late b16 q64 kv4096 d64       0.764 0.747 | 1.079 1.074   0.117 0.114 | 0.216 0.202   0.112 0.112 | 0.112 0.112
whole files on this pr (9b37d5faf; two files at a time on the one gpu)
  test_batch_invariant_attention_ranges.py        83 passed, 744 warnings in 233.28s (0:03:53)
  test_batch_invariant_attention_call_shape.py    89 passed, 107 warnings in 23.78s
  test_batch_invariant_attention_spec_verify.py   114 passed, 795 warnings in 223.02s (0:03:43)
  test_batch_invariant_fa2.py                     2026 passed, 8 xfailed, 4 xpassed, 20 warnings in 131.19s (0:02:11)
  test_batch_invariant_attention.py               603 passed, 7 skipped, 4148 warnings in 1590.61s (0:26:30)   (skips: 3 paired d 128 cases need a 328 KB part, 4 need a hardware row maximum)
  test_batch_invariant_attention_gather.py        355 passed, 1 skipped, 1792 warnings in 853.21s (0:14:13)   (skip: opt-in stress case)
```

</details>

## 🔍 Related Issues

#10273 (the eager bound; this pr fills it under cuda graphs). #10228
fixed #10195 (nan in freed kv pages). #9750 added custom masks under
`use_cuda_graph=True`.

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
`tests/attention/test_batch_invariant_attention_ranges.py
tests/attention/test_batch_invariant_attention.py
tests/attention/test_batch_invariant_attention_spec_verify.py
tests/attention/test_batch_invariant_attention_gather.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM100 / SM103 / SM107 (the batch-invariant attention
tests skip elsewhere)
- CUDA Toolkit: any (ran on 13.2)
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

AI-assisted.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Fixed masked attention results when values below the first visible key
contain invalid data, including NaNs.
* Improved CUDA graph replay accuracy for custom key masks, including
when masks change between replays.
* Corrected handling of key ranges with no visible keys and attention
plans using different windows or query-tile layouts.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [bc7bec0](https://github.com/flashinfer-ai/flashinfer/commit/bc7bec0376e0b3914a232832e0999c2609de73ca)

- **作者**: Artem Perevedentsev
- **时间**: 2026-12-03T20:09:27Z
- **提交信息**: perf(gemm): disk-cache and precompile the BF16 CuTe-DSL GEMM kernels (#10158)

## Motivation

BF16 CuTe-DSL GEMM kernels are currently cached only in memory, causing
every new process to recompile the required kernels (#6455).

When autotuning BF16 GEMMs in vLLM (vllm-project/vllm#69907), CuTe-DSL
compilation accounts for approximately 95% of the autotuning time.

This PR introduces persistent disk caching and parallel compilation
without reducing the autotuning search space.

## Changes

- Enable persistent disk caching for direct, warp split-K, and cluster
split-K BF16 GEMM kernels using the existing `JitSpecCuteDsl`
infrastructure.
- Queue compilation requests across all tuning buckets and runners for a
given GEMM shape.
- Deduplicate compilation requests and overlap compilation with GPU
profiling.
- Add an optional compile-ahead scheduling hook to autotuner v1.
Autotuner v2 remains unchanged.
- Launch independent GPU-less Python subprocesses using fake tensors and
streams, without CUDA contexts or GPU memory allocations.
- Limit compilation workers to one pool per shared FlashInfer cache
directory. Processes that find the worker slot occupied reuse published
kernels, compile remaining misses in process, and retry slot acquisition
on subsequent requests.
- Preserve the existing in-process cache and sequential compilation
fallback.
- Handle worker failures, enforce IPC deadlines, and clean up workers
after autotuning.
- Set the correct CuTe-DSL target architecture for GPU-less compilation
and invalidate previously incompatible cached artifacts.

The number of compilation workers is configurable via
`FLASHINFER_BF16_CUTE_DSL_COMPILE_WORKERS` (default: 4), capped by
available CPUs and host memory.

GEMM algorithms, tuning buckets, and the profiled tactic set remain
unchanged.

## Performance

All measurements use Qwen/Qwen3.8-27B BF16, TP1, on GB200 with vLLM PR
vllm-project/vllm#69907.

### Startup time

Median of three independent runs on the same GPU and host.

Original FlashInfer baseline (`c15d50bcb3`) versus the initial
implementation (`ce47146779`):

| Metric | Baseline | Initial implementation (4 workers) |
|---|---:|---:|
| Cold start: time to ready | 225.7 s | 174.2 s |
| BF16 autotune pass | 101.02 s | 46.91 s |
| Warm restart: time to ready | 102.5 s | 94.9 s |

Initial implementation (`ce47146779`) versus the updated implementation
(`4385886b7`):

| Metric | Previous (4 workers) | Updated (4 workers) | Previous (8
workers) | Updated (8 workers) |
|---|---:|---:|---:|---:|
| Cold start: time to ready | 180.95 s | **163.24 s** | 170.35 s |
**152.62 s** |
| BF16 autotune pass | 46.72 s | **37.44 s** | 38.31 s | **26.11 s** |
| Compilation wall time | 31.75 s | 29.50 s | 21.85 s | 17.87 s |
| Warm restart: time to ready | 94.5 s | 94.0 s | 95.0 s | 98.6 s |

Improved scheduling further reduces BF16 autotuning time by 19.9% with 4
workers and 31.8% with 8 workers.

The two comparisons were performed in separate benchmark jobs.

All cold starts compile the same 310 kernels and profile the same 687
runner/tactic/shape combinations.

Warm restarts require no BF16 CuTe-DSL compilation and start no
compilation workers.

### Host and GPU memory

| Metric | 4 workers | 8 workers |
|---|---:|---:|
| Host PSS before BF16 autotuning | 9.79 GiB | 9.79 GiB |
| Peak host PSS during autotuning | 12.80 GiB | 14.75 GiB |
| Host PSS after autotuning | 9.97 GiB | 9.96 GiB |
| Host PSS at server ready | 11.27 GiB | 11.26 GiB |
| GPU memory at server ready | 178.2 GiB | 178.2 GiB |
| KV cache capacity | 1,961,560 tokens | 1,961,560 tokens |

All compilation workers terminate after autotuning and their host memory
is released.

Compilation workers do not create CUDA contexts or allocate GPU memory.
HBM usage and KV cache capacity remain unchanged compared with the
initial parallel compilation implementation.

### End-to-end throughput

Earlier validation comparing FlashInfer baseline `c15d50bcb3` against
`eb8c169721`.

| Concurrency | Baseline (tok/s) | PR (tok/s) | Delta |
|---:|---:|---:|---:|
| 1 | 111.47 | 111.44 | -0.02% |
| 2 | 204.76 | 204.73 | -0.02% |
| 4 | 370.31 | 369.91 | -0.11% |
| 8 | 644.45 | 644.39 | -0.01% |
| 16 | 1019.50 | 1019.57 | +0.01% |

No meaningful throughput regression was observed in that revision.
Median TPOT increased by 2.37% at concurrency 16.

## Testing

Validated at `4385886b7`:

| Test suite | GB200 (SM100) | GB300 (SM103) |
|---|---:|---:|
| `test_mm_bf16_cute_dsl_cache.py` | 20 passed | 20 passed |
| `test_mm_bf16.py -k cute` | 21 passed | 21 passed |

Coverage includes:

- Numerical correctness.
- Persistent disk cache reuse.
- Parallel compilation and scheduling equivalence.
- Concurrent processes sharing one cache.
- CUDA Graph compatibility.
- GPU-less compilation.
- Sequential compilation fallback.
- Worker failure handling and cleanup.
- Worker slot retry.
- Correct compilation target architecture.

The previously reported SM103 compatibility issue was reproduced and
fixed on GB300. Previously incompatible cached artifacts are invalidated
and rebuilt automatically.

Closes #6455.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* BF16 GEMM kernels can now be precompiled in parallel and reused from a
disk cache, helping reduce compilation delays during tuning and
subsequent runs.
* Precompilation adapts to available system resources and can be
disabled. If it is unavailable or encounters an error, kernels continue
to compile on demand.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d2bbf81](https://github.com/flashinfer-ai/flashinfer/commit/d2bbf81ddc6081b39bb52bfa3db5d3b2dbf4136b)

- **作者**: Vincent
- **时间**: 2026-12-03T19:53:11Z
- **提交信息**: fix(batch_invariant): device scale tensors under inference mode; key counts of a fast replan at one-key pages (#10236)

## 📌 Description

### 1. A device scale tensor created under `torch.inference_mode()`

**What broke.** A one-element CUDA scale tensor created under inference
mode raised `RuntimeError: Inference tensors do not track version
counter.` on every call: the scale resolver read `_version`, which an
inference tensor does not have.

**Why tests missed it.** The scale tests ran outside inference mode and
called the resolver directly.

**Fix.** An inference tensor is remembered by its identity alone, a
versioned tensor by identity and version as before.

**Tested now.** The version lookup (device-free), the resolver on
inference tensors, and the decode and paged prefill wrappers run under
inference mode with such scales, eager and under graphs.

### 2. Key counts of `fast_decode_plan` at page size 1

**What broke.** On a `use_cuda_graph=True` decode wrapper, a replan
through `fast_decode_plan` at page size 1 took every last-page length as
1. One page with last-page length 0 got one key and a non-null row,
where `plan()` gives a null row; `n` pages with last-page length 0 got
`n` keys, not `n - 1`.

**Why tests missed it.** The null-request tests replanned through
`plan()`, and the fast-replan tests never passed a last-page length of
zero.

**Fix.** Last-page lengths given on the host are read (no readback), so
the fast replan and `plan()` agree on every key count. Lengths given on
the device are still not read at page size 1: a request's key count is
then its page count, so a request without keys has no page. The replan's
host time is unchanged (0.97x to 1.00x at batch 64 and 256).

**Tested now.** Against an eager wrapper, bit for bit (output and LSE),
at page sizes 1, 2 and 4, lengths on host and device, through
`fast_decode_plan` and its `functools.partial` form: no pages, one page
without a key, `n` pages whose last holds no key, and the device rule at
page size 1. The host cases at page size 1 fail without the fix.

### Merged with main at b7beaf2fa

Audited against the gather decode body and the custom-mask changes; the
fixes needed no change. Added tests:

- Key counts under the default body selection and each decode body
forced; every replay equals a wrapper replanned through `plan()`, with
the same body.
- A fast replan refused for its page-table metadata raises before
anything is written: plan, page-table buffers and replay bits are
unchanged.
- The paged prefill graph wrappers, masked or not, have no fast replan:
at page size 1 every `plan()` reads the last-page lengths.
- The fast-replan key counts under a sliding window, at page sizes 1 and
16, also under inference mode.

**README.** The "capture `run()` after `plan()`" sentence of the
attention row now says it describes a wrapper built without
`use_cuda_graph=True`.

The class fingerprints are unchanged.

## 🔍 Related Issues

Follows #9747 and #10178. Tracked in #9009.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --files
<changed files>` and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed (above).
- [x] All tests are passing. SM103 (B300 and GB300), same counts on
both: attention 652 passed / 3 skipped, gather 347 / 1, spec-verify 114,
ranges 60, call-shape 95 (48 passed / 47 skipped without a device),
cache-key 11, Lean device-free 3 / 2. SM100 (GB200): attention 648
passed / 7 skipped, the other suites as above.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved batch-invariant attention handling of scale tensors created
in inference mode, including caching their values by tensor.
* Corrected page-size-one replanning behavior for CPU-provided page
lengths, which are now read and validated.
* **Documentation**
* Clarified CUDA graph replanning behavior for host- and device-provided
page lengths, including requests with no live keys.
* Documented supported batch-invariant attention operators, accepted
inputs, and limitations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [1fa59ac](https://github.com/flashinfer-ai/flashinfer/commit/1fa59ac609a09302934a4b7c8091fffd13eb61b4)

- **作者**: Adrian
- **时间**: 2026-12-03T19:49:02Z
- **提交信息**: test: guard Cake MoE finalize by supported GPU architecture (#10345)

<!-- .github/pull_request_template.md -->

## 📌 Description

The Cake MoE finalize integration test checks GPU count but not
architecture. On H100 it launches workers and fails because the backend
supports SM100/SM103, not SM90. The test should run only where it can
exercise the supported implementation.

Check the capabilities of both participating devices before allocating
inputs or spawning workers. Skip when either device is outside the
backend's exact SM100/SM103 support set, including mixed-device
allocations and SM107.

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

- Exercised the actual test guard with simulated SM90, supported
SM100/SM103, mixed SM100/SM90, SM107, and insufficient-device
configurations.
- Supported devices reach the test body; unsupported allocations skip
before setup/spawn.
- Changed-file pre-commit and whitespace checks passed.

GPU kernels were not executed locally. No new test cases were added.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/comm/test_allreduce_fusion_moe_unified_api.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: Two GPUs, each SM100 or SM103, to execute the Cake
case.
- CUDA Toolkit: CUDA 12.9 test environment for GPU validation; none for
the isolated guard checks.
- Environment variables: None.
- Optional packages that must be installed for the tests to run rather
than skip:
  None beyond the FlashInfer CUDA test environment.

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

The guard is limited to the Cake-specific case; other unified allreduce
tests retain their existing behavior. Prepared and validated with AI
assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* The unified API test now runs only when all participating GPUs have
compute capability 10.0 or 10.3; it continues to skip when too few GPUs
are available.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [2637f66](https://github.com/flashinfer-ai/flashinfer/commit/2637f66482674d93fe09a1f0728929522975ef2f)

- **作者**: Vincent
- **时间**: 2026-12-03T19:43:03Z
- **提交信息**: bump version to 0.7.7 (#10307)

### [cb61268](https://github.com/flashinfer-ai/flashinfer/commit/cb612682c9838bc5bd923460a7b29eb56b7caa4e)

- **作者**: feih-nv
- **时间**: 2026-12-03T19:41:13Z
- **提交信息**: fix(moe): keep the installed generic SM90 AOT module on H100 SXM (#10333)

### [1998c3c](https://github.com/flashinfer-ai/flashinfer/commit/1998c3ce42247521499ca55e03123691f14011ed)

- **作者**: Adrian
- **时间**: 2026-12-03T19:35:54Z
- **提交信息**: ci: provide FlashAttention-3 in the H100 image (#10344)

<!-- .github/pull_request_template.md -->

## 📌 Description

H100 parallel-attention tests fail with `ImportError: FlashAttn3 is not
installed` because the x86-64/CUDA 12.9 CI image lacks the external
`flash_attn_interface` package. The image needs that dependency to
exercise its existing FA3 coverage.

Build the upstream Hopper package into that image against its installed
PyTorch ABI, with bounded build parallelism, `--no-build-isolation`, and
`--no-deps`. Pin [upstream commit
203b9b3](https://github.com/Dao-AILab/flash-attention/commit/203b9b3dba39d5d08dffb49c09aa622984dff07d),
which adds the public `return_attn_probs`/LSE API expected by the
existing adapter. The v2.8.3 release tags lack that API; `pip install
flash-attn` supplies FA2 rather than this FA3 Hopper package.

Candidate-image validation checks the import and the required argument
on both public FA3 entrypoints. Document the dependency and image
rollout. The diff is limited to three files; the parallel-attention
adapter, test skip behavior, and `pr-test.yml` remain unchanged.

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

- Existing CI-image policy tests: 29 passed after rebasing.
- The unchanged adapter passed 32 CPU numerical checks against the
pinned upstream public Python wrappers, replacing only their GPU forward
implementation with a CPU reference. Covered dense/packed inputs,
HND/NHD layouts, output/LSE returns, causal/noncausal attention, and
FP16/FP32 inputs.
- Isolated candidate-image checks accepted the pinned API, rejected
v2.8.3's incompatible API, and verified that FA3 checks apply only to
x86-64/CUDA 12.9.
- Changed-file pre-commit and whitespace checks passed.

The full CUDA image build and four-H100 GPU execution were not performed
locally. GPU validation requires a rebuilt candidate image; testing an
older image does not validate dependency provisioning.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/infra/test_cuda_tile_ci.py
tests/attention/test_parallel_attention.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: None for image build/import checks; four Hopper SM90
GPUs for parallel-attention execution.
- CUDA Toolkit: CUDA 12.9 for the affected x86-64 CI image.
- Environment variables: None; MAX_JOBS=2 and the source-build flag are
set in the Dockerfile.
- Optional packages that must be installed for the tests to run rather
than skip:
The pinned upstream FA3 Hopper package, installed by the updated image.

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

Rollout requires building/publishing the updated image and updating the
tested image tag through the normal image-release process. This PR does
not publish an image or change ci/docker-tags.yml. No new test cases
were added. Prepared and validated with AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
* Updated the x86-64 CUDA 12.9 CI image to include FlashAttention
support and verify its attention-probability API is available.
* Added checks for both supported API entrypoints on matching hardware
and CUDA configurations.
* **Documentation**
* Clarified FlashAttention requirements for H100 testing, including
output and log-sum-exp checks and behavior with older CI images.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [584763d](https://github.com/flashinfer-ai/flashinfer/commit/584763d9e0e22a2f9b560351f1a33ee79ba1943e)

- **作者**: Brandon Zhang
- **时间**: 2026-12-03T19:19:20Z
- **提交信息**: feat(qsa): SM107 FP8 "specialized" backend for `qsa_sparse_paged_attention` (#9591)

## What

Adds the missing SM107 (Rubin) + FP8 serving arm to the stable
`qsa_sparse_paged_attention` API (#9474) as a third backend,
`"specialized"`: a pure-Triton, agent-generated kernel for the Qwen QSA
TP4
geometry — 6 query heads over 1 kv head, head dim 256, FP8 (e4m3) paged
K/V
cache with page size 64, unit `k_scale` / `v_scale`, selection width
2052,
softmax scale `256 ** -0.5`, and the sigmoid output gate fused into the
epilogue. No new public symbol, no csrc / JIT module:

```python
out = flashinfer.qsa_sparse_paged_attention(
    q, k_cache, v_cache, logical_indices, block_table, token_to_req,
    use_prefill_config, out, k_scale, v_scale,
    output_gate=gate,  # backend="auto" now serves this form on SM107
)
```

## The gap

`qsa_sparse_paged_attention` exists as a stable API since #9474, but it
refuses the captured FP8-on-SM107 serving form. Executed at that
contract
(BF16 `q` `[96, 6, 256]`, FP8-e4m3 caches `[3, 64, 1, 256]`, selections
`[96, 2052]`, `backend="auto"`) on an SM107 device at current main, it
raises verbatim:

```
RuntimeError('QSA sparse paged attention supports SM80 through SM90, got SM10x')
```

- The `"default"` backend implements every cache format, but only on
SM80
  through SM90 (the error above).
- The experimental `"cake"` backend covers compute capability 10.7 — but
for
  NVFP4 (uint8-packed) caches only; it does not take an FP8-e4m3 cache.
- The other QSA-shaped surfaces don't serve the form either (established
by
  running them at the contract, not by reading docs): `qsa_forward` /
`BlockSparseAttentionWrapper` reproduce only the BF16 attention core
after
host-side FP8 dequantization, page gather, bitmap/BSR construction and
an
external sigmoid-gate multiply, and `qsa_indexed_forward` is SM100/SM103
  only and rejects the 6/1 head geometry.

So FP8-cache QSA serving on SM107 currently runs a vendored kernel on
the
serving-stack side. This PR closes that hole inside the API that already
owns the contract.

## Backend selection

`backend` gains `"specialized"` next to `"default"` and `"cake"`:

- **An explicitly selected backend is never silently swapped.** Explicit
  `backend="default"` on SM107 keeps raising the error above — it never
  silently receives this kernel. Explicit `backend="specialized"` that
cannot serve a call raises `NotImplementedError` naming the reason; the
  reason is also appended to
  `flashinfer.sparse.qsa_sparse_paged_attention_fallback_reasons`.
- `"auto"` selects `"specialized"` exactly when it can serve the call —
an
FP8-e4m3 cache on SM107 at the geometry above, the one form every other
  backend refuses — and otherwise routes as before. The backend is
stable-classed: it lives outside `flashinfer.experimental` and carries
no
  `@experimental_backend` marker, so `"auto"` reaches it by default. The
  `FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS` opt-in gates automatic
  selection of experimental-classed backends only (this API's NVFP4→cake
  route keeps that gate unchanged).
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` guarantees the
specialized kernel is never dispatched. `"auto"` then reaches
`"default"`
  (which reports the unsupported device on SM107, exactly the pre-PR
  behavior), since no composable path implements this form; explicit
  `"specialized"` raises `NotImplementedError` naming the switch.
- Successful dispatches are counted in
`flashinfer.sparse.qsa_sparse_paged_attention_dispatch_stats`; declined
  SM107+FP8 calls record their reason.
- `"cake"` keeps its `ExperimentalWarning`; `"specialized"` is
  stable-classed and emits none.

## Scope and argument mapping

The specialized backend serves exactly: SM107 (compute capability 10.7),
FP8-e4m3 `[blocks, 64, 1, 256]` contiguous caches, BF16 `[rows, 6, 256]`
contiguous `q` / `output_gate`, int32 `[rows, 2052]` selections, unit
`k_scale` / `v_scale`, no `k_sf` / `v_sf`. Shape axes (rows, requests,
blocks) are free; anything else is a `NotImplementedError` under
explicit
selection and routes to `"default"` under `"auto"`.

It also narrows the API's device-value contract (documented in the
docstring; unchecked, like the default implementation's own device-value
rules), matching what vLLM's Qwen QSA serving path produces:

- selection entries must be request-local logical token ids, ascending,
with
`-1` padding after the count (the count sits in the last column), and in
  range — out-of-range positive entries are **not** skipped the way the
  default implementation skips them;
- rows must be grouped by request (`token_to_req` nondecreasing,
matching
  `block_table`'s row order);
- each request's pages must be the contiguous block range starting at
  `block_table[request, 0]` — only that first column is read. Request
boundaries are derived from `token_to_req` with device ops only (no host
  synchronization), so calls stay CUDA-graph capturable.

## Gating and dispatch internals

- **No shape allowlist**: the host dispatch picks between internal
routes
  (an exact per-token path for tiny selections, short-row and split-K
  mid-range paths, descriptor-based cache sweeps for long rows),
with shape-specialized variants for common sizes and a fully general
path
covering every in-contract shape; all routes are tested against the same
  reference.
- Query precision is preserved on the long-row and ordinary split paths
instead
of narrowing queries to a single FP8 value. Query/probability residuals
  and the sigmoid gate are checked with adversarial precision cases.
- Long cache sweeps use host tensor descriptors when supported and
masked
pointer loads otherwise. They never install or replace Triton's
allocator.

## Semantics notes

- Deterministic: bitwise-identical outputs across runs, including the
split-K paths (scratch combine has a fixed reduction order; no atomics).
- **CUDA graphs: warm up before capture.** The kernel keeps persistent
  per-process scratch (split-K workspace) sized as a
pure function of the input shape and allocated lazily on the first eager
  call; run one same-shape eager call before capturing so no allocation
happens during capture. A test captures after warmup and asserts replay
  matches eager execution bitwise.
- Importing or executing this backend never changes Triton's launch
allocator.
  Tests preserve a caller-installed allocator and exercise an unrelated
  descriptor-using Triton kernel before and after QSA execution.
- Like the default implementation, attention is rounded to BF16 before
the
FP32 sigmoid-gate multiply and the final BF16 rounding; rows with an
empty
  selection return zeros.

## Files

- `flashinfer/triton/kernels/qsa_sparse_attention.py` — the kernel
family
and its internal route dispatch (pure Triton; excluded from ruff like
the
  repo's other vendored/verbatim kernel drops, with the rationale in
  `pyproject.toml`).
- `flashinfer/sparse.py` — the `"specialized"` backend wrapper, scope
gate,
  argument adapter and `backend` dispatch/docstring of
  `qsa_sparse_paged_attention`.
- `tests/attention/test_qsa_sparse_attention.py` — tolerance-gated
  correctness against a chunked pure-PyTorch reference (signal-scaled
  matched-ratio >= 0.99 plus an absolute error cap of 0.01) over
  tiny/short/mid/long shapes including batch > 1 and the shape whose
dedicated route was excluded; the x4 query-magnitude case (with the gate
  scaled by the magnitude ratio, per the dispatch note above); bitwise
  determinism reruns; a warmup-then-CUDA-graph-capture test; and
  backend-semantics tests (explicit `"specialized"` matches `"auto"`,
explicit `"default"` still reports the device on SM107, invalid backend
raises, the kill switch refuses with reasons recorded, dispatch stats
are
counted, out-of-scope calls raise `NotImplementedError` while malformed
  calls raise `ValueError`). Skipped off SM107.

## Testing / validation

- Correctness: within the stated gate against the reference on all
tested
shapes; outputs are bitwise deterministic across runs and under CUDA
graph
  replay after a same-shape warmup.
- The original 20.93x weighted performance headline is withdrawn for the
corrected implementation. See the current nine-case validation below; it
covers the full tested range, including T=16382. No current
weighted-geomean or end-to-end serving claim is made.
- The comparison arm is the serving stack's vendored (non-FlashInfer)
  kernel, because — per the executed refusal quoted above — no stock
  FlashInfer backend serves this form.

## Validation data provenance

The validation workload's *structure* is captured from real serving
traffic:
the request-length and batch distributions, their weights, and the
contract
constants (head counts, head dim, page geometry, selection width) come
from
production serve traces. The tensor *values* are randomized/synthetic:
queries, gates and caches are drawn from seeded random generators
defined
with the problem, and the per-token selections are synthetic
causally-valid
top-k draws (the test file's `make_inputs` mirrors them). No captured
activations were used.

## AI assistance disclosure

The kernel is agent-generated: it was produced by an automated agent,
then
human-reviewed, statically vetted and validated for correctness,
determinism
and performance on silicon before integration. AI assistance was also
used
in preparing this PR.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## CI

- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- not needed: targeted change behind an allowlist/new surface
-->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_qsa_sparse_attention.py
tests/attention/test_qsa_sparse_paged_attention.py
tests/experimental/test_cake_qsa_nvfp4.py
tests/experimental/test_cake_qsa_nvfp4_api.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an optimized attention backend for compatible FP8 workloads on
supported hardware. Automatic selection uses it when input requirements
are met; other inputs continue using existing backends.
* Added an option to disable specialized backend selection. Explicit
requests with unsupported inputs now report why the backend cannot be
used.
* **Documentation**
* Clarified the backend’s input requirements, dispatch behavior, and
concurrency and CUDA-graph constraints.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Addressed the nonblocking W6/W7 small-attention negative-gate precision
report. The BF16 gate now uses the existing stable FP32 sigmoid path for
negative gates, avoiding cancellation in 1+tanh(g/2), while retaining
the packed path for qualifying nonnegative tiles. The regressions sweep
BF16-representable negative gates and the zero boundary in separate tile
bands, with named-route assertions. The full affected module passed on
native Rubin SM107/CUDA 13.4: 49 passed, zero skips; changed-file
pre-commit checks passed.

Same-GPU, same-image CUDA-event graph timing on seeded ordinary inputs
(20 calls per graph, 20 replays per sample, median of seven samples;
compilation excluded) measured previous to candidate: T=4057, 188.216 to
188.207 us; W6 T=8181, 382.670 to 388.953 us (+1.64%); W7 T=12000,
880.066 to 899.903 us (+2.25%). Arms ran sequentially, not interleaved.
These are incremental repair costs, not a fresh incumbent or end-to-end
speedup claim.

Validated commit: 787e92d500931ef01273fe79f176298695c853e1. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

---------

Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [3bf09e0](https://github.com/flashinfer-ai/flashinfer/commit/3bf09e0a7a79c7586632eb63e3bf5f17e452ddd9)

- **作者**: amitz-nv
- **时间**: 2026-12-03T19:01:29Z
- **提交信息**: perf(moe): zero the pre-FC2 MoE output inside GEMM1 (two fewer launches) (#9850)

## 📌 Description

A routed NVFP4 MoE call with routing weights before FC2
(`routing_weights_before_fc2=True`) and the fused finalize ran five
kernels: the routing sort, an output memset (GEMM2 adds every route into
the output with atomics), a fill of ones for GEMM2's token scales (the
routing weights are already applied in GEMM1), GEMM1 and GEMM2. The two
fills sit outside the programmatic-dependent-launch (PDL) chain, so
GEMM1 cannot start behind the routing kernel through PDL, and each fill
adds a launch. At small M this fixed cost is a large part of the call:
on GB300 at M = 8 (8-way tensor-parallel shard), about 15 µs of a ≈34 µs
call sits above the weight-streaming time.

This PR removes both fills:

- The gather GEMM1's idle warp (warp 11 of the 1-CTA kernel) zeroes the
MoE output after its grid-dependency wait (new `zero_output=` argument
of `blockscaled_contiguous_gather_grouped_gemm_act_fusion`).
- The finalize GEMM2 uses the constant router scale 1.0, as its unfused
path already does, instead of reading a tensor of ones (new
`unit_token_scales=` argument of
`blockscaled_contiguous_grouped_gemm_finalize_fusion`).

A call now runs three kernels, and GEMM1 follows the routing kernel
directly through PDL. There is no new setting: the pre-FC2 path uses
this whenever it applies (fused finalize, contiguous FP32 routing
weights, 16-byte-aligned output of at most 16 GiB) and keeps the memset
otherwise.

**Behavior:** the same arithmetic; the MoE output is bitwise identical
to the memset path. Both new kernel arguments default to off, so other
callers get unchanged kernels.

**Performance** (GB300, one fused MoE call in a CUDA graph, cold
weights, µs, memset path → this PR; layer: 512 experts, top-10, hidden
1536, intermediate 7168, NVFP4; per GPU, 8-way TP = 512 experts × 896,
4-way TP = 512 experts × 1792, 4-way EP = 128 experts × 7168; uniform
routing):

| M (tokens) | 8-way TP | 4-way TP | 4-way EP |
|---|---|---|---|
| 1 | 14.7 → 13.0 (-12.0%) | 17.1 → 15.0 (-12.2%) | 18.8 → 17.0 (-10.0%)
|
| 2 | 18.6 → 15.6 (-16.5%) | 22.8 → 19.7 (-13.6%) | 23.8 → 20.5 (-13.9%)
|
| 4 | 22.1 → 19.2 (-13.5%) | 31.5 → 28.0 (-11.2%) | 27.1 → 24.0 (-11.6%)
|
| 8 | 33.5 → 30.3 (-9.5%) | 52.9 → 49.7 (-6.1%) | 57.3 → 54.0 (-5.7%) |
| 16 | 48.1 → 45.7 (-5.1%) | 79.1 → 76.3 (-3.5%) | 92.7 → 90.2 (-2.7%) |
| 64 | 99.5 → 96.7 (-2.8%) | 182.6 → 179.6 (-1.7%) | 187.0 → 184.4
(-1.4%) |
| 256 | 138.6 → 136.1 (-1.8%) | 259.3 → 256.1 (-1.2%) | 260.9 → 257.7
(-1.2%) |
| 1024 | 145.0 → 142.2 (-1.9%) | 268.3 → 265.3 (-1.1%) | 267.7 → 264.6
(-1.2%) |
| 4096 | 199.2 → 193.4 (-2.9%) | 339.5 → 335.1 (-1.3%) | 334.7 → 329.9
(-1.4%) |
| 16384 | 548.4 → 534.2 (-2.6%) | 826.2 → 814.2 (-1.4%) | 763.4 → 753.2
(-1.3%) |
| 32768 | 990.7 → 966.9 (-2.4%) | 1501.7 → 1481.4 (-1.3%) | 1343.8 →
1325.4 (-1.4%) |

The zeroing stores (M × hidden × 2 bytes) are hidden under GEMM1 at
every size measured. A batch-1 decode step with speculative decoding
runs about 43 such calls (36 target + 7 draft), so this saves ≈0.15 ms
per step (≈1.7%).

**Tests** (`tests/moe/test_routed_nvfp4.py`): at 1, 17 and 300 tokens,
the default path against the memset path bit for bit (at most one local
route per token, so the atomic finalize is deterministic), with
NaN-prefilled outputs, tokens without a local route checked to be
exactly zero, the unfused path, a check that the in-GEMM1 zeroing
actually ran, and a CUDA-graph replay; and the memset fallback above the
output size limit.

## 🔍 Related Issues

Follows #9848 (faster pre-FC2 GEMM1 epilogue, merged).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

The changed files pass the pinned `ruff format`, `ruff check` and
`mypy`; the full hook set was not run.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

On GB300 (SM103), on main `b3ebfaa02`: `tests/moe/test_routed_nvfp4.py`
170 passed; `tests/moe/test_cute_dsl_fused_moe.py` and
`tests/moe/test_cute_dsl_moe_cache_key.py` 841 passed, 38 skipped;
`tests/moe/test_cute_dsl_mxfp8_moe.py` and
`tests/trace/test_cute_dsl_pre_fc2_reference.py` 61 passed. Built
without the new arguments, the GEMM1 kernels (pre-FC2, ClampedReLU2 and
SwiGLU) and the GEMM2 kernel are identical (PTX and cubin, sm_103a) to
main's.

## Reviewer Notes

- Ordering: GEMM1 writes the zeros only after its grid-dependency wait
(the preceding kernel in the stream has completed), and GEMM2's atomic
adds start only after its own grid-dependency wait on GEMM1, so they
always see the zeroed output. The CUDA-graph replay test runs this path
with NaN-prefilled outputs.
- `zero_output` needs the 1-CTA Blackwell tactic (the pre-FC2 path's
only tactic); the wrapper validates its shape, dtype, alignment, device
and size (at most 16 GiB: the zeroing loop indexes 16-byte chunks with
32-bit integers; the pre-FC2 path memsets larger outputs).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added support for initializing output buffers during eligible fused
MoE operations. This is available only when the output meets layout,
alignment, size, and execution-path requirements; other cases retain the
existing initialization behavior.
* Added an option to use unit token scales during supported grouped GEMM
finalization. This option is unavailable with Rubin tactics and cannot
be combined with per-token scaling.
* **Bug Fixes**
* Eligible fused-finalize operations now initialize output buffers
during GEMM1, including when tokens have no local route.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [651fef8](https://github.com/flashinfer-ai/flashinfer/commit/651fef83d2580a1da3fe81c78d4ffc703fe46329)

- **作者**: Brandon Zhang
- **时间**: 2026-12-03T18:51:35Z
- **提交信息**: feat(msa): fused variable-length block-score top-k indexer for SM107 (Rubin) (#9590)

## What this adds

A new fused kernel for the MSA (MiniMax-style sparse attention)
**stage-1
indexing pass** on SM107:
`flashinfer.msa_ops.msa_blockscore_topk_indexer`.

FlashInfer currently has no fast path for this contract.
`msa_topk_select`
covers the selection half only, and requires the caller to materialize a
dense
per-(token, block) score plane first; serving stacks therefore run this
stage
on an unfused Triton pipeline that, in addition to being slow, is **not
CUDA-graph capturable**. This op fuses scoring and selection over a
ragged
batch in one call, and the call path performs no device synchronization
and no
allocations after warm-up, so it **is CUDA-graph capturable**.

## Semantics

For every query token, one BF16 index head (`D=128`) scores each of its
request's causally-visible 128-token key blocks with the block **MAX**
of
`q . k`, then selects:

- the token's **own** block (always included), plus
- the **top-15 strictly-prior** blocks by score, with a **deterministic
  tie-break: the lower block id wins**.

Output is `[TQ, 16]` int32: selected request-local block ids in
ascending
order, `-1` tail padding when fewer than 16 blocks exist.

The batch is variable-length with prefix offsets: keys are stored per
request
in contiguous whole 128-token blocks (`ki` is `[TKPAD, 1, 128]` with
`TKPAD = sum_r ceil(seq_lens[r] / 128) * 128`), request `r` starting at
block
`kv_base[r]` and holding `seq_lens[r]` kv tokens (`prefix_lens[r]`
context
tokens followed by the new chunk); query token `t` of request `r` sits
at
position `prefix_lens[r] + (t - cu_seqlens[r])`.

## API

```python
from flashinfer.msa_ops import msa_blockscore_topk_indexer

sel = msa_blockscore_topk_indexer(
    qi,            # [TQ, 1, 128] bf16
    ki,            # [TKPAD, 1, 128] bf16, whole 128-token blocks per request
    cu_seqlens,    # [B+1] int32
    kv_base,       # [B] int32, first key block of each request
    seq_lens,      # [B] int32, total kv tokens per request
    prefix_lens,   # [B] int32, context tokens per request
    output=None,   # optional [TQ, 16] int32
    backend="auto",
)                  # -> [TQ, 16] int32, ascending ids, -1 tail
```

Backend selection follows the specialized-backend pattern (#5667):
keyword-only
`backend="auto"` with `BACKENDS = ("auto", "specialized")`.
`"specialized"` is
the only fused backend for this new-coverage op; `"auto"` routes to it
when the
contract gate passes, and an explicitly selected backend is never
swapped for
another one. Because no composable fallback implementation of this
contract
exists, a call the specialized backend cannot serve — including under
the
`FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` kill switch — raises
`NotImplementedError` with a clear message rather than silently running
a
slower path; the reason is recorded in `msa_blockscore_indexer_stats()`
(`fallback_reasons` plus per-backend dispatch counters).

Homed in `flashinfer.msa_ops` next to the existing MSA kernels
(`msa_topk_select`, `msa_proxy_score`, ...), exported as an experimental
API
(`flashinfer_experimental_api`), with
`is_msa_blockscore_indexer_supported(device)` as the capability probe.

## Implementation and gating

The kernel is agent-generated.

- `csrc/msa_blockscore_indexer/`: a tcgen05 BF16 persistent scoring
kernel
family (TMA-fed, scores kept in registers or a fixed device-side
workspace),
  with a staged score/select path serving every shape and a fully fused
  single-pass path for the large multi-request long-context shape; tiny
problems take direct fill/fallback kernels. Host-side dispatch only - no
  shape compilation, so one JIT module covers all shapes.
- `flashinfer/jit/msa_blockscore_indexer.py`: one `gen_jit_spec` module
built
  with `sm_107a` flags, exporting `run` through tvm_ffi; launches on the
  tvm_ffi environment stream.
- Guard order: GPU-free checks first (backend selection, kill switch,
device
gate, dtype/geometry/contiguity), then the kernel launch. Compute
capability
(10, 7) only - any other device raises `NotImplementedError`. Contract
gate:
BF16, `D=128`, `block_size=128`, `topk=16`; dtype/shape/layout
violations
  raise `ValueError`. Device-resident
metadata is intentionally not read on the host (that would sync and
break
  graph capture); the layout contract is documented on the API.

## Value provenance

- **Captured structure**: the problem structure is taken from real
serving
traces of MiniMax-family traffic on SM107-class GPUs — the query/batch/
prefix length distributions, the contract constants (one BF16 index
head,
`D=128`, 128-token blocks, top-16 with forced own block) and the
key-layout
  convention (`TKPAD = sum_r ceil(seq_lens[r] / 128) * 128`, per-request
  contiguous whole blocks) all come from that captured structure.
- **Synthetic values**: the tensor *values* used in development,
validation
  and the tests are randomized — seeded `torch.randn` generators
  (deterministic per shape), not captured activations. No trace data is
  included in this PR.

## Testing

`tests/msa_ops/test_msa_blockscore_indexer_sm107.py` (skipped unless
running
on SM107) checks against a CPU float32 ground-truth reference
implementing the
contract above:

- exact equality on small shapes, including `B > 1`, `prefix > 0`, a
prefix
that is not a multiple of 128, uneven per-request query counts, and the
  fewer-blocks-than-topk padding case;
- a constructed all-ties case (all keys identical) asserting the
deterministic
  tie-break bitwise: blocks `0..min(14, own-1)` plus the own block;
- backend kwarg semantics: `auto`/`specialized` parity, unknown backend
rejection, kill-switch `NotImplementedError`, and dispatch-stats
recording;
- large random shapes with a matched-row ratio `>= 0.999` plus
structural
invariants (ascending ids, contiguous `-1` tail) on every row. The ratio
bound, rather than bitwise equality, is deliberate: at large sizes the
GPU
  torch reference itself can flip one near-boundary pick against the CPU
  ground truth due to matmul fp fusion/contraction order.

The original serving experiment reported 29.2x weighted-geomean eager
speedup and roughly 12x kernel-time speedup over its serving-stack
incumbent. Those historical measurements predate the subsequent
numerical, synchronization and launch-handling repairs and are not
qualification of the current head. Current correctness and limited
native old/new timing are reported below; no updated serving-stack
speedup is claimed.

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
reviewers may adjust):
`tests/msa_ops/test_msa_blockscore_indexer_sm107.py
tests/msa_ops/test_msa_ops.py tests/msa_ops/test_msa_topk_per_token.py
tests/cpu/msa_ops/test_blackwell_msa_topk_dispatch.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a variable-length MSA block-score top-k indexer for supported
SM107 devices. For each query token, it selects its own block and up to
15 highest-scoring prior blocks, returning block IDs in ascending order
and padding unused slots with `-1`.
* Equal-scoring prior blocks are ordered by lower block ID. Support
detection and dispatch statistics are available to check availability
and inspect indexer usage. Calls can provide a preallocated output
tensor; unsupported devices and invalid inputs are reported with clear
errors.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Made direct-fill and scoring writers disjoint for partially trivial W6
tiles, including non-aligned prefixes. All CUDA setup and kernel
submissions are checked, and an accepted overflow-workspace acquire is
released on the same stream if a later consumer is synchronously
rejected. Attribute initialization is cached only after every setup call
succeeds; asynchronous device errors are not treated as proof of a
rejected submission.

The Rubin/CUDA 13.4 suite passed all 29 tests with zero skips. The
concurrent regression now contends on each implementation's shared
overflow slot with two independent non-primary streams, different
inputs, and every retained result checked. Tests also cover mixed-tile
primary-stream output, capture-stream replay after poisoning, real
invalid setup/acquire/scorer/selector submissions, successful retry and
lock recovery. Changed-file pre-commit checks passed.

A same-allocation seven-shape native old/new/old comparison used
analytic outputs, reversed run order, cold-L2 CUPTI, five warmups and 30
samples per case. For query/prefix pairs [48]/[0], [4096]/[0],
[16384]/[0], [16384]/[65536], [8192,8192]/[128,128], and
[8192,8192]/[65536,65536], the candidate medians were 1.264-1.280,
20.416-20.480, 18.400-18.480, 92.401-92.449, 20.288-20.368 and
91.826-92.113 us; prior public native ranges were 1.248-1.280,
20.433-20.481, 18.384-18.592, 92.352-92.353, 20.336-20.352 and
92.017-92.225 us. The deliberately off-fast-path four-request case
(Q=4096 and prefix=131072 each) remains about 153.38 ms in both
versions. These limited device measurements show no material change in
the sampled cases and do not refresh the historical serving-stack
speedup.

Validated commit: 706c7c79c6b8a22de3af3f7bd1badb94616c6f90. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

### [5a68e29](https://github.com/flashinfer-ai/flashinfer/commit/5a68e2970ced2b2840d6a1c9f249ae3fe402e7c1)

- **作者**: Brandon Zhang
- **时间**: 2026-12-03T18:11:10Z
- **提交信息**: feat: DSA sparse-MLA decode with top-k indices on SM90, behind the "specialized" backend (fp8_ds_mla Page64 cache) (#9575)

## What

Adds `flashinfer.mla.sparse_mla_decode_sm90`, a net-new SM90 (H100/H200)
surface for DSA (DeepSeek Sparse Attention) sparse-MLA **decode given
precomputed top-k indices**: per-query index lists over the `fp8_ds_mla`
656-byte/token Page64 paged KV cache (512 fp8_e4m3 NoPE + 4 fp32
per-128-tile scales + 64 bf16 RoPE per token). This is the attention
stage
of the DeepSeek-V3.2 / GLM-class sparse decode path; the indexer / top-k
side-pipeline runs upstream and its output is an input here.

It also adds `flashinfer.mla.sparse_mla_decode`, a generalized front for
the selection-only sparse-MLA decode op family, so the new SM90 kernel
does
not introduce a free-floating per-arch API (details below).

FlashInfer ships sparse-MLA only for the SM10x/SM12x families (verified
against the 0.7.4 release: its `flashinfer.mla` exposes the SM10x/SM12x
families only (trtllm dsv4 serves SM100/103/107), no SM90
sparse-MLA decode surface); on SM90, serving engines dispatch an
external
FlashMLA-derived kernel every decode step. This PR closes that API gap
with
an agent-generated kernel for that serving contract.

New files / changes:

- `csrc/sparse_mla_sm90.cu` — the kernel + TVM-FFI binding (single file,
  mirrors the `mla_swa_sm90` layout).
- `flashinfer/jit/mla.py` — `gen_sparse_mla_sm90_module()` (sm_90a,
`-O3`).
- `flashinfer/mla/_sparse_mla_sm90.py` — public API:
  `sparse_mla_decode_sm90`, `get_sparse_mla_sm90_workspace_size_bytes`,
`is_sparse_mla_sm90_supported`, the `"specialized"`/`"reference"`
backend
  machinery below, and dispatch stats.
- `flashinfer/mla/_sparse_decode.py` — the generalized
  `sparse_mla_decode` front (routing only, no kernels).
- `flashinfer/sparse_mla_sm90_dispatch.json` — the auto-routing
allowlist
  (package data).
- `flashinfer/mla/__init__.py` — lazy exports; `docs/api/attention.rst`
—
  API docs entries; `tests/attention/test_sparse_mla_sm90.py` +
  `tests/attention/test_sparse_mla_decode_front.py` — tests.

## Backend selection (the #5667 semantics)

`BACKENDS = ("auto", "specialized", "reference")` on the SM90 entry
(keyword-only `backend="auto"`):

- `"specialized"` selects the fused SM90 kernel explicitly; a call it
  cannot serve (unsupported device, token-row envelope, kill switch, JIT
  failure) raises `NotImplementedError` with the refusal reason (also
  recorded in the dispatch stats) — an explicitly selected backend never
  falls back; only `"auto"` routes around a refusal. Malformed arguments
  still raise.
- `"reference"` selects the composable torch path explicitly (gather +
fp8_ds_mla dequant + fp32 attend; exact math, not a performance path)
and
  never runs the fused kernel. The path is capture-safe: it has no
data-dependent host control flow, so the kill-switch / fallback route
can
itself be CUDA-graph captured. Unknown backend names raise: an
explicitly
  selected backend is never silently swapped.
- `"auto"` routes to `"specialized"` only on the dispatch allowlist on a
supported device, and to `"reference"` otherwise. JIT-build failures are
  logged once and auto-routed calls served composably (the
  eager-warmup-before-capture discipline stays loud under CUDA-graph
  capture).
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (read per call;
  shared by FlashInfer's specialized kernels) disables the fused kernel:
  `"auto"` routes to the `"reference"` path, explicit `"specialized"`
raises; `FLASHINFER_DISABLE_SPARSE_MLA_SM90=1` is a deprecated alias
kept
  for one release.
- Validation is split between a one-time structural pass per argument
  signature and a per-call pass for everything a signature cannot pin
  (device placement, contiguity, alignment, writable-buffer overlap,
  `sm_scale`); the C++ binding independently re-checks every structural
requirement on every call, so the cache only affects which layer raises,
  never what is enforced.
- Introspection: per-backend dispatch counts (`specialized`/`reference`)
and a `fallback_reasons` census. These semantics are asserted in the
unit
  tests AND in the validation job.

## Generalized entry: `flashinfer.mla.sparse_mla_decode`

`sparse_mla_decode(query, kv_cache, indices, seq_lens=None,
workspace_buffer=None, *, sm_scale=None, out=None, backend="auto",
backend_args=None)` is one routing surface for the **selection-only**
sparse-MLA decode op: attend exactly the KV tokens named by the caller's
precomputed index metadata, with no positional masking in the kernel —
no
causal structure, no kernel-derived sliding-window validity. The front
owns
no kernels; each backend is an existing public entry called through its
own
API:

- `backend="specialized"` → `sparse_mla_decode_sm90` (this PR's SM90
kernel) pinned explicitly: a call that entry cannot serve raises with
the
  refusal reason;
- `backend="cuda"` → `SparseMLASm120Wrapper` (SM120/SM121) pinned to its
  hand-written CUDA kernels, run as a single call on a front-cached
runner; `backend="cake"` → the same wrapper pinned to its Cake kernels.
  Backend names reflect the implementation's nature, never the
  architecture, and the front owns the wrapper's own backend knob
(`backend_args['backend']` is refused), so one named front backend never
routes to a different implementation. Every storage family that wrapper
  serves is selection-only math — it takes no `seq_lens` and applies no
positional masking anywhere in its `run()` contract — so it is the same
  op in a different storage format; its optional second indexed pool,
  `attn_sink` and base-2 LSE output are supersets of the same contract,
  reachable through `backend_args` under the wrapper's own names;
- `backend="auto"` routes by compute capability (SM90 → specialized via
  that entry's own dispatch allowlist; SM120/SM121 → cuda, the wrapper's
  own default implementation). Auto is purely a router over the named
  backends and carries no behavior of its own. An explicitly selected
backend is never silently swapped, and backend refusals propagate — the
  front never catches and reroutes.

**What the front deliberately does NOT wire — verified at source.** A
generalized front may only umbrella backends that implement the same
math
contract, and two sparse-MLA surfaces were examined and excluded:

- `trtllm_batch_decode_sparse_mla_dsv4` implements the **DeepSeek-V4**
contract, which is a different op, not a different ABI for this one: the
  kernel itself derives a per-token sliding-window validity mask from
  `seq_lens` (only the first `clamp(seq_lens[b] - (q_len_b - 1 - q_off),
  0, 128)` SWA columns of a row are attended), the index table is
  semantically partitioned into a fixed 128-entry SWA prefix addressing
  `swa_kv_cache` plus compressed entries addressing a mandatory second
  pool, and the head geometry is the DSV4 512-wide QK with fused
`bmm1_scale`/`bmm2_scale` quantization semantics. Selection there is not
purely caller-provided — the kernel imposes positional structure this op
does not have — so routing it under a selection-only front would
umbrella
two different math contracts under one name. It stays directly reachable
under its own entry, and `backend="auto"` on SM100/SM103/SM107 therefore
raises with a message naming it rather than silently serving a different
  op.
- The experimental `flashinfer.attention.prims_ts` sparse-MLA decode
entry
  is same-op but not wired (experimental namespace, plan/run lifecycle);
  it remains directly reachable.

The two wired backends share the math but not the ABI, and the front
does
not pretend otherwise: tensor formats stay per-backend and are
documented
per backend; index ENCODING differs (`-1`-padded fixed-width rows for
`specialized` vs per-token `topk_length` for the wrapper backends) and
is
not translated; unmappable arguments are refused loudly (`cuda`/`cake`
refuse `seq_lens` and `workspace_buffer`). GPU-free dispatch/structure
tests cover
routing, refusals, pass-through fidelity, runner caching, and the
dsv4-is-not-a-backend / SM100-class-refusal properties.

## Kernel design

Token-major m16n8k16 throughout: both GEMMs put the 8 local q-heads on
the
tensor-core N=8 so **no head padding is needed at all** (the incumbent
pads
8 heads to 64 in-kernel):

- GEMM1 `S[16 tok][8 head] = K[16 tok][16 d] * Q^T[16 d][8 head]`
- GEMM2 `O[16 d][8 head]   = V^T[16 d][16 tok] * P^T[16 tok][8 head]`

fp8→fp16 dequant in-kernel (per-128-tile fp32 scales from the cache
row),
split-K over the 2048-entry index list with a batch-size-dependent split
plan, FP32 running softmax state, FP16 split partials + FP32 partial LSE
in
a caller-owned workspace (sized exactly by
`get_sparse_mla_sm90_workspace_size_bytes`, a pure function of
`B * q_len`), and templated combine kernels for the split counts the
planner produces. `-1` (invalid) indices are accepted at any position;
an
all-invalid row produces zero output. The kernel is non-causal:
causality
lives in the index lists, exactly as the serving engines use the
incumbent.
Device eligibility requires >= 94624 bytes of opt-in dynamic shared
memory,
requested per device.

All launches are plain per-stream launches — no cooperative launch, no
allocation, no host sync at call time.

## Performance qualification

The historical H200 comparisons predate the subsequent numerical
repairs.
The previously reported roughly 1.8x incumbent speedup and per-row table
are withdrawn as claims about the current implementation. A fresh
matched
H200 comparison against the dispatched incumbent is needed to establish
the final revision's margin; incremental repair timings cannot update
the old ratios.

The latest published repair was measured separately on H100 PCIe at B=1,
KV=256, QL=1/13/64: 11.968?12.304, 22.448?23.408, and
95.632?104.944 microseconds, respectively. These CUDA-event measurements
compare the preceding revision with 75abcc54, and do not establish
incumbent or end-to-end serving speedup.

## Benchmark input provenance (what is captured vs synthetic)

Benchmark tensor **values are randomized/synthetic** (seeded N(0, 0.5)
masters; fp8 tile quantisation at the amax/448 e4m3 convention); the
per-sequence KV-length spread and top-k index selections are
deterministic
closed forms seeded per row (disclosed deviation), with sequential page
allocation. **Captured from serving**: the shape classes (batch, q_len
6,
kv-length classes), the `fp8_ds_mla` 656-byte row format and page-64
geometry, the top-k 2048 index-list contract with `-1` padding, the
8/576
absorbed head geometry, `sm_scale = 256**-0.5`, and their dispatch
weights. Both historical arms received identical tensors;
the current implementation includes value-dependent exceptional-row
repair, so
those old timings cannot characterize every admitted input;
value-sensitive accuracy is
covered by the battery below, including a randomized scale-grid row (the
per-128-tile fp32 scales inside the cache rows drawn over a [0.25, 4.0]
log-uniform factor range — real caches carry calibration-dependent
scales).

## Historical accuracy record (before subsequent repairs, through
`backend="specialized"`)

Vs an independently implemented fp32 dequant-then-attend reference:

- matched_ratio **1.000000 on all 10 timed rows + 2 short-kv rows**
(both
  arms gated);
- **bit-determinism**: identical-input reruns bitwise-equal on every
row;
- **randomized scale-grid row** (every timed row): per-token log-uniform
[0.25, 4.0] factors on the per-tile fp32 scales, descale-aware reference
—
  matched **1.000000 on all 10 rows** (dispatch-asserted);
- **q-magnitude perturbations** (x4 / x0.25 / heavy-tail, three rows):
  matched 1.000000 on every cell;
- graphed == eager: replay output **bitwise-equal** on 3 rows and
  independently passing the reference gate.
- Signal-scaled tolerance audit (shipped build): the top-k sparse window
keeps reference output magnitude flat across kv lengths (std ~0.0142 per
  row); every row re-gated with atol capped at 0.1x that std: matched
  1.000000 everywhere, max abs error at the bf16 quantum.

## Scope: shape allowlist (dispatch guard)

The fused kernel is compiled against the measured serve contract; the
`"specialized"`/auto dispatch admits (and the JSON mirrors):

- `query` bf16 contiguous `[B, q_len, 8, 576]` — 8 local q-heads
  (e.g. 64 heads at TP8), absorbed 512 + 64 head dim;
- `kv_cache` uint8 contiguous `[num_pages, 64, 656]` (`fp8_ds_mla` rows,
  page size 64);
- `indices` int32 contiguous `[B, q_len, 2048]` physical token slots
  (top-k fixed at 2048; `-1` padding accepted anywhere);
- `1 <= B * q_len <= 64` (qualified envelope; the measured grid covered
  token-row counts 6-60 at kv lengths ~3K-247K);
- SM90 (compute capability 9.0) with >= 94624 B opt-in shared memory.

Off the envelope (or off-device), `"auto"` is served by the composable
`"reference"` path and explicit `"specialized"` raises with the reason;
contract-class violations (head count, dtypes, layouts) raise on every
backend. In-range index validity
(`0 <= idx < num_pages * 64` for non-negative entries) is the caller's
contract, as it is for the existing engines' kernels; it is documented
and
not checked on device.

## CUDA graphs

- The launch stream is re-queried from the caller's current (torch)
stream
  on **every** call; nothing stream-related is cached.
- No allocation, host sync, or autotuning happens at call time: the
workspace is caller-owned (`get_sparse_mla_sm90_workspace_size_bytes`, a
pure function of `B * q_len`), and the op has a single tactic; the
module
  build raises if attempted while a stream is capturing.
- The composable reference path is itself capture-safe (no
data-dependent
host control flow), so the kill-switch route under `"auto"` can also be
  captured.
- Required discipline: call once eagerly before capture; capture per
shape
  (the split plan is a pure function of `B * q_len`); keep tensors at
  stable addresses across replays.
- Occupancy/co-residency: this kernel uses **plain** launches only. A
  successor candidate from the same study line uses cooperative launch
  (grid-wide sync) and is NOT part of this PR precisely because of that
  deployment constraint (see the follow-up note).

## Evidence provenance

The original H200 benchmark and accuracy records describe earlier kernel
revisions. Current correctness evidence is listed in Follow-up
validation
below; no final-revision H200 incumbent speedup is established yet.

## Note on a possible follow-up

A successor candidate from the same study line (grid-sync via
cooperative
launch, native-bf16 RoPE path, non-coop fallback and fp16-overflow
recovery) times ~equal at the same contract but carries the co-residency
deployment constraint above. This PR intentionally ships the
plain-launch
kernel; the cooperative variant can follow as a separate PR with its own
occupancy-validation plumbing if maintainers want it.

---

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
reviewers may adjust): `tests/attention/test_sparse_mla_sm90.py
tests/attention/test_sparse_mla_decode_front.py
tests/attention/test_deepseek_mla.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added sparse MLA decode with automatic backend selection and options
for specialized, CUDA, Cake, or reference execution.
* Added SM90 sparse decode support, including workspace sizing and
device support checks. Automatic routing can use the reference backend
when specialized execution is unavailable.
* **Documentation**
* Added guidance on backend selection, supported architectures, argument
requirements, and specialized-kernel controls.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Addressed the nonblocking finite-range follow-up: BF16 subnormal
operands are detected from their stored bits, and split maxima whose
FP32 absolute LSE cannot retain normalization mass use the existing
whole-row wide repair. No shape or backend admission was removed. Added
signed subnormal query/key tests, positive and negative tied-logit
split-mass cases, and same-address graph replay transitions. On H100 NVL
with the pinned CI CUDA 13.0 image, the full affected module passed: 84
passed, zero skips. Seven of the new cases fail on preceding head
75abcc54. Changed-file pre-commit checks pass.

Same-node eager spot timings at B=1, KV=256, QL=1/13/64 were previous to
candidate 138.144?125.072, 139.712?125.440 and 146.080?136.336 us. CUPTI
was unavailable; these are host-sensitive CUDA-event fallback
measurements (cold L2, five warmups, thirty samples). They do not
establish a device-only speedup. The historical H200 incumbent speedup
claims have been retired from this PR body pending a final-revision
matched comparison.

Validated commit: 8a8379a917faa630a52614a36c0acb4db6cad258. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

---------

Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [f37f15d](https://github.com/flashinfer-ai/flashinfer/commit/f37f15d85955099e8076226862c755dc45047621)

- **作者**: Brandon Zhang
- **时间**: 2026-12-03T18:09:19Z
- **提交信息**: feat: 'specialized' backend (SM103 CUDA) for block-sparse MSA decode (bf16 Q, fp8 E4M3 paged KV) (#9586)

## What

Adds an agent-generated CUDA kernel for the block-sparse MSA decode
contract — bf16 Q, paged fp8 E4M3 KV, 16 query heads sharing 1 KV head,
head_dim 128, sparse block == page == 128 tokens, 16 selected blocks per
query token, single-token decode — and routes
`msa_sparse_decode_attention` to it through a new `backend` parameter
whose names reflect the real implementations behind this entry:

- `MSA_SPARSE_DECODE_BACKENDS = ("auto", "specialized", "cake",
  "cutedsl")`. `"cake"` is the Cake-generated CUDA programs (every
  Blackwell class; the Cake-served SM90 classes are selected through
  `auto`), `"cutedsl"` is the CuTe-DSL kernels (SM120/SM121; the
  CuTe-served SM90 classes through `auto`), and `"specialized"` is this
  PR's agent-generated SM103 kernel.
- `backend="auto"` (the default) only SELECTS among the named backends —
  `"specialized"` for calls matching its strict allowlist, otherwise the
  stock per-architecture (and, on SM90, per-class) selection between
  `"cake"` and `"cutedsl"` — and carries no behavior of its own.
- **API note:** there is deliberately no `"native"` backend name — that
  would label the arch dispatch, not an implementation. Explicit
  `"cake"`/`"cutedsl"` raise on devices where that implementation does
  not serve this entry.
- The specialized backend is in the DEFAULT candidate set: reachable
  through `backend="auto"` with no opt-in, and thereby visible to
  autotune.
- Numeric bounds: the adversarial constructions disclosed during review
are
FIXED at this revision and re-validated on SM103 silicon against the
fp32
reference — partial numerators now cross the cluster merge in fp32 (the
cancelling-pages construction returns the exact -0.015625 residual that
  previously rounded to 0.0), QK runs on bf16 with the caller's query
  verbatim (the 2^40-next-to-16 construction returns 0.8867, previously
  0.0), staged probabilities carry an exact power-of-two shift (the
  deep-underflow construction returns 0.0089, previously 0.0), and NaN
bytes in the unwritten tail of a partial last KV page are zero-filled at
staging instead of reaching the PV mma. Each construction is a
regression
  test across every kernel implementation. The later first-valid-tile
  maximum initialization and empty-split merge repair also covers the
  finite Q=-2^100, K=V=1 construction across all seven tested routes.
  On the measured serve classes the suite's caps hold
  (max_abs <= 0.001, the stock path's own band).
- Explicitly selected backends are never silently swapped:
`backend="specialized"` raises with the exact `fallback_reasons` when it
  cannot serve a call.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (auto keeps the
  stock selection; explicit specialized raises).
- Introspection: `DISPATCH_STATS` and `LAST_FALLBACK_REASONS` in
  `flashinfer.msa_sparse_decode_fp8kv_cuda`.
- The specialized route honours `out=` (writes in place, returns it).

## Why

On GB300, per-row device-time measurement (CUPTI, 50 iters, rotating
input
pools) against this op's existing FlashInfer forms shows the specialized
kernel ahead on every measured row:

- vs the faster existing FlashInfer form on each row (fp8-Q fused):
  workload-weighted geomean **3.92x**, worst row 2.34x.
- vs a vendored Triton implementation of the same contract: geomean
  **3.23x**, worst row 2.11x.

| row (B, seq) | FI bf16-Q µs | FI fp8-Q µs | specialized µs |
|---|---|---|---|
| 1, 384 | 30.99 | 14.64 | 2.93 |
| 1, 8192 | 30.16 | 14.97 | 2.92 |
| 16, 8192 | 32.26 | 19.31 | 5.29 |
| 64, 8192 | 36.58 | 23.05 | 9.84 |

(Full 15-row table in the test evidence; batch 1-64, seq 384-8192. The
specialized column was re-measured on SM103 silicon at the revision
carrying
the four review-driven numerics fixes, as paired before/after
device-time
runs on two nodes; the stock columns are unchanged by those fixes. The
fp32-through-merge and bf16-Q-preserving QK staging account for the
+6.3%
geomean delta vs the pre-fix kernel; a conditional-QK staging
optimization
that keeps the fast f16 staging for in-range queries is the tracked
follow-up.)

## Correctness

- fp32-reference comparison at atol 0.004 (+5% rel): pass fraction 1.0
on
  all 15 rows; max_abs <= 0.0005, tighter than the existing fp8-Q form's
  own 0.0045.
- Bitwise deterministic across repeated runs (x3, interleaved inputs).
- CUDA graphs: single fatbin (sm_103a), no per-shape JIT, no workspace;
  capture is served once the module has been built eagerly; graphed
  replay == eager bitwise (integration test).
- Guard order is GPU-free checks -> layout -> device; no device syncs on
  the dispatch path.

## Scope and safety

- SM103 only (single-arch fatbin); every other device/dtype/geometry is
  untouched (`auto` keeps the stock selection off-allowlist).
- The kernel's internal shape dispatch is runtime-guarded with a general
split-K fallback family, so batch size and page count are unconstrained
  within the allowlisted geometry.
- One semantic addition: the specialized route accepts `out=`, which the
  stock compute-capability-10.x non-NVFP4 decode routes refuse. Behavior
  off the allowlist is unchanged, including that refusal.

## Provenance / AI assistance

The kernel was produced by an automated kernel-search campaign and
human-reviewed before packaging: source vet (contract honesty, dispatch
coverage, no benchmark-only tricks), per-row re-timing on SM103 silicon,
and an integration test suite covering routing, fallback, kill
switch, `out=`, determinism, and graph capture. Benchmark values are
synthetic draws from the serve distribution class; no captured user
data.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **New Features**
- Added an optimized sparse MSA decode path for supported SM103 GPUs and
workloads, with automatic fallback to existing dispatch when the
specialized path is unavailable.
- Added backend selection for automatic, specialized, Cake, and CuteDSL
execution. Explicit backend choices now report errors when unsupported.
- Added support for caller-provided output buffers; empty selections
produce zero output.

- **Tests**
- Added coverage for backend routing, numerical accuracy, fallback
behavior, output buffers, graph replay, and empty selections on
supported hardware.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Closed the disclosed extreme-negative-logit initialization gap across
all five kernel headers by initializing maxima from valid tiles and
excluding empty splits from the merge maximum. Added checked
per-device/per-kernel setup and immediate error propagation for every
F16 launch chunk.

All 41 affected tests passed on GB300/CUDA 13.0 with zero skips. The
seven finite Q=-2^100, K=V=1 controls fail on the preceding public code
and now return the required result. Private fault-injection builds cover
failed setup and first/later rejected launches, with propagation and
recovery assertions. Changed-file pre-commit checks pass.

A seven-shape cold-L2 CUPTI old/new check used 5 warmups and 30 samples
per shape, with both arms passing the FP32 reference. Previous ->
corrected microseconds for
(B,S)=(2,384),(8,384),(64,384),(2,2048),(4,2048),(8,512),(304,512):
3.136->3.024, 3.232->3.248, 5.120->5.152, 3.424->3.616, 4.016->4.224,
4.176->4.176, 10.849->10.976. This exposes up to about 5.6% cost on the
two longer small-batch cases; it is not a refreshed serving or
baseline-speedup claim.

Validated commit: 1ae9bc3d1ff187d313c984caa61ac1a044a448e2. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

---------

Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [bd0f5c1](https://github.com/flashinfer-ai/flashinfer/commit/bd0f5c14c94a8188eb0cca35b7732adacd4cbe17)

- **作者**: Lee Nau
- **时间**: 2026-12-03T18:06:21Z
- **提交信息**: fix(moe): sum top-k in slot order in the small-batch finalize for topK <= 8 (#10182)

## 📌 Description

Part of #8831: fixes 4 < topK ≤ 8; 8 < topK ≤ 64 still takes the split
kernel. At decode batch sizes the trtllm-gen MoE finalize used
`finalizeKernelSmallBatch`, which splits a token's top-k sum across
thread groups and adds the partial sums at the end. Every other finalize
kernel (`finalizeKernel`, `finalizeKernelVecLoad`, the warp-per-token
kernels) sums the top-k outputs in slot order. So for 4 < topK ≤ 64, a
token's output depended on the batch size it was finalized in. That
breaks batch invariance for every caller of the fused runner, and SGLang
carries a deterministic-mode workaround for it (`finalize_in_order`,
which skips FlashInfer's finalize and sums the unreduced outputs
itself).

This PR adds `finalizeKernelSmallBatchOrdered` and selects it inside the
existing small-batch range for **4 < topK ≤ 8**:
- Same (token, hidden slice) grid as the small-batch kernel. 128
threads, each thread owns one 128-bit output vector, issues all its
top-k loads (up to 8) before using any, and accumulates in fp32 in slot
order, the same arithmetic as `finalizeKernelVecLoad`.
- PDL: it triggers launch completion first and waits on the grid before
reading the routing outputs, like the current small-batch kernel.
- `zeroRowsWithoutLocalExpert` follows the existing kernels: a token
without a local expert writes nothing unless the flag is set, and then
writes zeros.
- topK > 8 still uses the split kernel; with more than 8 loads per
thread the split's gain is real. topK ≤ 4 never took the small-batch
kernel and is unchanged, as is every grid above the 1184-CTA bound.

## 🔍 Related Issues

- #8831
- #8721 (cc @dhiraj113): its `finalizeKernelV2` replaces
`finalizeKernelVecLoad` above the 1184-CTA grid bound, and this PR
changes only the small-batch range below it, so they select disjoint
shapes and don't conflict. Both accumulate in fp32 in slot order, so
once both land every finalize path sums in one order. The ordered kernel
uses the same geometry as `finalizeKernelV2` (128 threads, one 16-byte
vector per thread, loads in rounds of 8), so if #8721 lands first I'm
happy to route the small-batch range to `finalizeKernelV2` instead of
adding a kernel.

## 🧪 Tests

New `test_finalize_is_batch_size_invariant` in
`tests/prims_ts/test_moe_finalize_two_input.py` runs the staged
`trtllm_moe_run_finalize` op on the same tokens at batch sizes 1, 3, 8,
16 and 32 (small-batch kernel) and inside a batch of 2048, and requires
each token's row to be bit-identical in both:
- top-k 2, 4, 5, 6, 8; hidden 2048, 4096, 7168 and **2688 padded to
2816**;
- bf16, fp32 and no expert weights; about 20% `-1` slots and some tokens
with no local expert (token 0 keeps every slot, so the 1-token batch
sums all top-k terms);
- one input (compared with `finalizeKernelWarpPerToken`) and two inputs
(compared with `finalizeKernelVecLoad`);
- PDL on and off.

On GB200 (CUDA 13), the whole file passes with this PR (280 tests). On
main the new test fails 48 of its 240 cases, all at top-k 5, 6 and 8,
including the 1-token batch.

**Full MoE layer A/B, PDL on.** `benchmarks/flashinfer_benchmark.py
--routine trtllm_fp4_block_scale_moe --routing_input precomputed
--routing_method renormalize --enable_pdl`, NVFP4, 500 iterations with
CUDA graphs. Median of 3 alternating runs per side, 1× GB200, main
`def059972` vs this PR. Times are µs per MoE call:

| shape | tokens | main | this PR | Δ |
|---|---|---|---|---|
| hidden 4096, 256 experts, top-6, I 2048 | 1 | 16.99 | 16.99 | +0.00 |
| | 2 | 33.79 | 33.39 | −0.40 |
| | 4 | 56.31 | 55.90 | −0.41 |
| | 8 | 99.63 | 98.91 | −0.72 |
| | 16 | 170.28 | 169.77 | −0.51 |
| | 32 | 266.33 | 266.34 | +0.01 |
| | 64 | 387.88 | 388.29 | +0.40 |
| hidden 7168, 384 experts, top-8, I 2048 | 1 | 37.88 | 37.16 | −0.73 |
| | 2 | 64.51 | 64.09 | −0.42 |
| | 4 | 117.95 | 116.93 | −1.02 |
| | 8 | 210.41 | 209.20 | −1.21 |
| | 16 | 378.26 | 378.05 | −0.21 |
| | 32 | 622.38 | 622.69 | +0.31 |
| | 64 † | 907.26 | 907.35 | +0.09 |
| hidden 2688 padded to 2816, 128 experts, top-6, ReLU², I 1920 | 1 |
12.07 | 12.07 | +0.00 |
| | 2 | 15.56 | 15.96 | +0.40 |
| | 4 | 28.26 | 27.84 | −0.42 |
| | 8 | 46.06 | 45.65 | −0.41 |
| | 16 | 72.69 | 72.08 | −0.61 |
| | 32 | 94.61 | 94.17 | −0.44 |
| | 64 | 107.81 | 107.92 | +0.11 |

† At hidden 7168, 64 tokens is above the 1184-CTA bound (28 × 64
blocks), so that row doesn't take the changed kernel; every other row
does. Within each side, the three runs agree to 0.1 µs. The changed rows
move by −1.2 to +0.4 µs per MoE call, most of them slightly faster. That
is no regression at the layer level, consistent with the stand-alone
finalize measurements in #8831, where the ordered kernel cost +0.04 /
+0.08 µs at top-k 6 / 8.

`ruff` and `clang-format` (pre-commit versions) pass on the changed
files.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **Bug Fixes**
- Improved consistency of mixture-of-experts outputs across batch sizes,
including small batches. Results now preserve token outputs when batch
size changes, including cases with weighted experts, multiple inputs,
padded hidden sizes, or tokens without a local expert.
- **Tests**
- Added coverage comparing outputs across batch sizes and routing
configurations, including optional PDL and different top-k values.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Vincent <34876120+Vinnie6167@users.noreply.github.com>

### [6d2dc7d](https://github.com/flashinfer-ai/flashinfer/commit/6d2dc7d2092c65bf65f18d427ff969aac5b67a56)

- **作者**: Jonathan Dierksen
- **时间**: 2026-12-03T17:32:28Z
- **提交信息**: ci: add CUDA 13.5 alongside 13.4 (PyTorch nightly cu135) (#10244)

## 📌 Description

PyTorch now publishes `nightly/cu135` wheels (torch, torchvision,
torchaudio, triton; cp311–cp315, x86_64 and aarch64), and
`nvidia/cuda:13.5.0-devel-ubuntu24.04`, `cuda-python 13.5.0` and
`nvidia-cuda-tileiras 13.5.37` are available. This adds `cu135` as an
**additional** CUDA label and keeps `cu134`.

- `ci/cuda-versions.json`: new `cu135` runtime entry (CUDA 13.5.0 image,
`nightly/cu135`, cuDNN `9.28.1.4`, the newest non-dev
`nvidia-cudnn-cu13` release) and a `jit_cache` entry with the same
architecture lists as `cu134`. The release, nightly, PR-test and
CI-image workflows read these matrices, so they pick up cu135 without
workflow edits.
- `.devcontainer/cu135/devcontainer.json`: matching development
container (required by `ci/validate_cuda_versions.py`).
- `flashinfer install-jit-cache-wheel`: accepts CUDA 13.5. Docs/README
list 13.5, and the "newer minor resolves to the latest wheel" example
now uses CUDA 13.6 → `cu135`.
- Tests: provider matrix 42 → 58 entries, shim matrix 6 → 8, and the
`sm121a` aarch64 set includes `cu135`.

Notes:
- No installer change is needed: `cuda-python==13.5` resolves to 13.5.0,
and the CUDA 13.4+ toolkit `tileiras` path already covers 13.5.
- `ci/docker-tags.yml` is intentionally not edited: `release-ci-docker`
regenerates it after merge, and `aot-cache-seed` skips labels without a
published image.
- The Windows-on-Arm driver stays `cu134`-only; extending it is separate
work.
- cu135 is brand new on the PyTorch side (nightly only, no stable
index). cu134 stays as a fallback.

## 🔍 Related Issues

None.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run with `--files` on the changed files;
all passed.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
`ci/validate_cuda_versions.py` passes and
`tests/cpu/infra/test_jit_cache_release.py` passes (18 passed). A
broader `tests/cpu/infra` + `tests/cli` run on macOS had 6 other
failures (`test_jit_cpp_ext`, `test_pr_test_workflows`, lazy exports)
that also fail on a clean `origin/main` in this environment.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason:

  Suggested CI test targets: `tests/cpu/infra tests/cli`

Not yet done: GPU sanity test with `torch+cu135`, and building the CI
image / jit-cache wheels for cu135. Both will run after merge or in a
follow-up.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added CUDA 13.5 support for compatible runtime and JIT-cache
workflows, including additional GPU architectures.
* **Documentation**
* Updated installation and supported-version information to include CUDA
13.5.
* Clarified that CUDA 13.4 and 13.5 wheels use the preview toolkit and
PyTorch nightly.
* Corrected the example showing which JIT-cache wheel label is selected
for CUDA 13.6.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [ed492a3](https://github.com/flashinfer-ai/flashinfer/commit/ed492a311dccf8e85d3a9dcce574d0e7f92fa485)

- **作者**: eigen
- **时间**: 2026-12-03T17:31:58Z
- **提交信息**: perf(cake_moe_alltoall): vectorized combine quantize up to 82x faster, fused quantized combine 1.7x; MXFP8 zero blocks quantize to 0 (#10310)

The Cake MNNVL MoE all-to-all backend ships 33 kernels for SM100 and
SM103. They cover dispatch with its prepare and sanitize steps, the
combine staging and publication, and the combine itself in generic,
vectorized BF16 and fused block-quantized (MXFP8, MXFP4, NVFP4)
variants. This PR regenerates the 17 combine kernels that quantize or
take the low-precision E4M3 path. These are the standalone combine
quantizer `quantize_combine`, the 11 fused `combine_quantized_top_k_*`
kernels, and the BF16 combines with the E4M3 round trip:
`combine_bf16_topk6`, `combine_bf16_topk8` and
`combine_bf16_vector_top_k_{1,2,4}`. Compared with the Cake kernels on
main, the standalone quantizer is 2.5x to 79.6x faster on GB300 (2.6x to
81.7x on GB200). The measured fused quantized combines,
`combine_quantized_top_k_10` and `combine_quantized_top_k_22`, are 1.71x
to 1.74x faster on GB300 (1.71x to 1.75x on GB200), and the BF16
combines are at parity (0.99x to 1.04x). In both the standalone and the
fused quantizer, an MXFP8 block of zeros now quantizes to 0 instead of
NaN.

The family's other 16 Cake kernels keep their bytes, and the module
ships on sm_100a and sm_103a.

| kernel | tokens | hidden | top_k | output | GB300 main (us) | GB300
this PR (us) | GB300 speedup | GB200 main (us) | GB200 this PR (us) |
GB200 speedup |
|---|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|
| quantize_combine | 16 | 4096 | 2 | NVFP4 128x4 | 5.78 | 2.08 | 2.78x |
6.12 | 2.00 | 3.06x |
| quantize_combine | 128 | 4096 | 2 | NVFP4 128x4 | 34.61 | 2.15 |
16.09x | 36.29 | 2.14 | 16.96x |
| quantize_combine | 1024 | 4096 | 2 | NVFP4 128x4 | 264.81 | 4.12 |
64.23x | 277.29 | 4.32 | 64.16x |
| quantize_combine | 16 | 7168 | 8 | MXFP4 128x4 | 5.30 | 2.12 | 2.50x |
5.68 | 2.23 | 2.55x |
| quantize_combine | 128 | 7168 | 8 | MXFP4 128x4 | 30.60 | 2.32 |
13.21x | 32.02 | 2.32 | 13.77x |
| quantize_combine | 1024 | 7168 | 8 | MXFP4 128x4 | 231.98 | 5.83 |
39.79x | 242.95 | 6.03 | 40.27x |
| quantize_combine | 16 | 7168 | 8 | MXFP8 linear | 5.16 | 2.07 | 2.49x
| 5.51 | 2.07 | 2.67x |
| quantize_combine | 128 | 7168 | 8 | MXFP8 linear | 30.43 | 2.22 |
13.73x | 31.86 | 2.23 | 14.31x |
| quantize_combine | 1024 | 7168 | 8 | MXFP8 linear | 231.86 | 5.71 |
40.57x | 242.77 | 5.91 | 41.05x |
| quantize_combine | 16 | 7168 | 8 | NVFP4 128x4 | 8.89 | 2.09 | 4.26x |
9.38 | 2.11 | 4.44x |
| quantize_combine | 128 | 7168 | 8 | NVFP4 128x4 | 59.28 | 2.25 |
26.39x | 62.08 | 2.31 | 26.90x |
| quantize_combine | 1024 | 7168 | 8 | NVFP4 128x4 | 462.09 | 5.81 |
79.57x | 483.64 | 5.92 | 81.65x |
| combine_quantized_top_k_10 | 16 | 4096 | 10 | NVFP4 128x4 | 17.46 |
10.19 | 1.71x | 18.21 | 10.42 | 1.75x |
| combine_quantized_top_k_10 | 128 | 4096 | 10 | NVFP4 128x4 | 17.55 |
10.27 | 1.71x | 18.01 | 10.56 | 1.71x |
| combine_quantized_top_k_10 | 1024 | 4096 | 10 | NVFP4 128x4 | 47.87 |
27.80 | 1.72x | 49.36 | 28.58 | 1.73x |
| combine_quantized_top_k_22 | 16 | 4096 | 22 | MXFP8 linear | 23.02 |
13.23 | 1.74x | 23.73 | 13.67 | 1.74x |
| combine_quantized_top_k_22 | 128 | 4096 | 22 | MXFP8 linear | 23.31 |
13.48 | 1.73x | 23.76 | 13.76 | 1.73x |
| combine_quantized_top_k_22 | 1024 | 4096 | 22 | MXFP8 linear | 86.31 |
49.64 | 1.74x | 88.63 | 50.89 | 1.74x |
| combine_bf16_topk6 | 16 | 4096 | 6 | none (FP8 transfer) | 2.90 | 2.80
| 1.04x | 2.91 | 2.84 | 1.03x |
| combine_bf16_topk6 | 128 | 4096 | 6 | none (FP8 transfer) | 4.38 |
4.26 | 1.03x | 4.53 | 4.43 | 1.02x |
| combine_bf16_topk6 | 1024 | 4096 | 6 | none (FP8 transfer) | 18.92 |
18.82 | 1.01x | 19.71 | 19.59 | 1.01x |
| combine_bf16_topk8 | 16 | 7168 | 8 | MXFP4 128x4 | 5.22 | 5.23 | 1.00x
| 5.50 | 5.55 | 0.99x |
| combine_bf16_topk8 | 128 | 7168 | 8 | MXFP4 128x4 | 5.82 | 5.79 |
1.01x | 6.03 | 5.99 | 1.01x |
| combine_bf16_topk8 | 1024 | 7168 | 8 | MXFP4 128x4 | 19.82 | 19.82 |
1.00x | 20.70 | 20.61 | 1.00x |
| combine_bf16_topk8 | 16 | 7168 | 8 | MXFP8 linear | 5.26 | 5.29 |
0.99x | 5.35 | 5.39 | 0.99x |
| combine_bf16_topk8 | 128 | 7168 | 8 | MXFP8 linear | 5.78 | 5.77 |
1.00x | 5.98 | 5.93 | 1.01x |
| combine_bf16_topk8 | 1024 | 7168 | 8 | MXFP8 linear | 20.01 | 19.97 |
1.00x | 20.61 | 20.57 | 1.00x |
| combine_bf16_topk8 | 16 | 7168 | 8 | NVFP4 128x4 | 5.24 | 5.25 | 1.00x
| 5.61 | 5.61 | 1.00x |
| combine_bf16_topk8 | 128 | 7168 | 8 | NVFP4 128x4 | 5.78 | 5.79 |
1.00x | 5.96 | 5.96 | 1.00x |
| combine_bf16_topk8 | 1024 | 7168 | 8 | NVFP4 128x4 | 19.85 | 19.76 |
1.00x | 20.70 | 20.60 | 1.00x |
| combine_bf16_topk8 | 16 | 7168 | 8 | none (FP8 transfer) | 5.05 | 5.03
| 1.00x | 5.25 | 5.21 | 1.01x |
| combine_bf16_topk8 | 128 | 7168 | 8 | none (FP8 transfer) | 5.58 |
5.50 | 1.01x | 5.78 | 5.68 | 1.02x |
| combine_bf16_topk8 | 1024 | 7168 | 8 | none (FP8 transfer) | 18.42 |
18.11 | 1.02x | 19.13 | 18.87 | 1.01x |
| combine_bf16_vector_top_k_2 | 16 | 4096 | 2 | NVFP4 128x4 | 3.09 |
3.01 | 1.03x | 3.15 | 3.12 | 1.01x |
| combine_bf16_vector_top_k_2 | 128 | 4096 | 2 | NVFP4 128x4 | 3.51 |
3.45 | 1.02x | 3.69 | 3.66 | 1.01x |
| combine_bf16_vector_top_k_2 | 1024 | 4096 | 2 | NVFP4 128x4 | 6.61 |
6.57 | 1.01x | 6.86 | 6.88 | 1.00x |
| combine_bf16_vector_top_k_2 | 16 | 4096 | 2 | none (FP8 transfer) |
3.18 | 3.09 | 1.03x | 3.30 | 3.32 | 0.99x |
| combine_bf16_vector_top_k_2 | 128 | 4096 | 2 | none (FP8 transfer) |
3.73 | 3.66 | 1.02x | 3.80 | 3.80 | 1.00x |
| combine_bf16_vector_top_k_2 | 1024 | 4096 | 2 | none (FP8 transfer) |
6.87 | 6.84 | 1.01x | 7.04 | 7.01 | 1.00x |

Kernel time on NVIDIA GB300 (sm_103a) and NVIDIA GB200 (sm_100a), CUDA
13.5.

Co-authored-by: Zihao Ye <expye@outlook.com>

### [0c1a3ac](https://github.com/flashinfer-ai/flashinfer/commit/0c1a3acbab71f8831bef3dcd64352a095a9db3c7)

- **作者**: Hua Huang
- **时间**: 2026-12-03T15:26:49Z
- **提交信息**: feat(moe): firefly NVFP4 MoE backend support SM107 (Rubin) (#10276)

## 📌 Description

Follow-up to #9995 (the experimental **firefly** NVFP4 × NVFP4 routed
MoE backend for SM100 / SM103). This PR adds SM107 (Rubin) to firefly's
supported architectures, splits firefly's schedule rules by architecture
(`schedule.Rules`, tuned on SM100 and used by SM100 / SM103;
`schedule_sm107.Rules`, SM107's overrides), and adds optional
**locality-domain weights**: on a GPU with two locality domains,
`FireflyNvfp4Config.prepare_weights(..., localize=True)` stores each
large expert's two halves of output rows in the memory of the two dies
(one copy, no extra memory), and the grouped GEMMs run each half's tiles
on the SMs of the die that holds it. The backend stays opt-in. SM100 /
SM103 keep their schedules and GEMM kernels; three changes to the long
batches' routing kernels apply to every architecture (**Impact on SM100
/ SM103**).

Implementation and measurements were assisted by Claude Opus 5.5; the
author reviewed the code and takes responsibility for it.

**Performance on Rubin (SM107)**: nine routed-MoE shapes × M = 1 … 16384
tokens (135 cells per table); speedup = time of the fastest FlashInfer
backend in the cell / firefly's time (> 1: firefly faster). With
localization: firefly with `localize=True` and FlashInfer's localized
paths where they exist; without: the ordinary weights on both sides.
Tables and method under **Performance**.

| Activations | Finalize | Localization | firefly slower by > 1% |
within 1% | firefly faster by > 1% | geometric mean | lowest | highest |
|---|---|---|---:|---:|---:|---:|---|---|
| per-token | unfused | with | 0 | 1 | 134 | 1.235 | 0.998 (Nemo3-Ultra
M=1) | 2.147 (Nemo3-Super M=8192) |
| per-token | fused | with | 0 | 0 | 135 | 1.266 | 1.023 (Nemo3-Ultra
M=1) | 2.272 (Nemo3-Super M=8192) |
| per-tensor | unfused | with | 6 | 7 | 122 | 1.079 | 0.929
(Qwen3.8-2.4T M=16384) | 1.265 (Nemo3-Ultra M=128) |
| per-tensor | fused | with | 3 | 7 | 125 | 1.072 | 0.951 (Qwen3.8-2.4T
M=16384) | 1.382 (Qwen3.6-35B M=4) |
| per-token | unfused | without | 4 | 13 | 118 | 1.126 | 0.973
(Nemo3-Ultra M=4) | 2.148 (Nemo3-Super M=8192) |
| per-token | fused | without | 1 | 5 | 129 | 1.155 | 0.989 (Nemo3-Ultra
M=4) | 2.272 (Nemo3-Super M=8192) |
| per-tensor | unfused | without | 16 | 32 | 87 | 1.042 | 0.912
(Qwen3.8-2.4T M=16384) | 1.259 (Qwen3.6-35B M=4) |
| per-tensor | fused | without | 6 | 21 | 108 | 1.049 | 0.921
(Qwen3.8-2.4T M=16384) | 1.389 (Qwen3.6-35B M=4) |

- Per-token activations: firefly is faster by more than 1% in all but
one cell with localization, and in 118 (unfused) and 129 (fused) of 135
cells without. FlashInfer's localized paths take per-tensor activations
only, so these tables compare against its whole-GPU paths, most often
`prims_ts`.
- Per-tensor activations: with localization firefly is faster by more
than 1% in 122 (unfused) and 125 (fused) of 135 cells. It is behind
mainly at M = 16384 of GLM-5.3F and Qwen3.8-2.4T, where `prims_ts` runs
its GEMM1 on 512-token tiles, and at M ≤ 4 of Nemotron 3 Super, whose
experts (under 4 MiB) keep the ordinary layout. Without localization it
is behind `cute_dsl` and its swap_ab in some cells at M = 1024 … 8192 of
the large shapes, and `prims_ts` at M = 16384.
- Localization: with `localize=True` firefly takes 0.86–0.88× the time
of its ordinary weights on the six shapes with experts of 4 MiB or more
(FlashInfer's localized `trtllm` 0.88–0.90× of its whole-GPU path,
`cute_dsl` 0.91–0.93×). The gain depends on each GPU's per-domain memory
bandwidth.

### What is in this PR

| Area | Files | Lines (+ / −) |
|---|---|---:|
| SM107 support | `firefly/moe.py` (`SUPPORTED_ARCHS`),
`fused_moe/api.py` (`FireflyNvfp4Config.supported`), the test's skip
condition, `README.md`, `__init__.py`, the example | small |
| Schedule rules by architecture | `firefly/schedule.py` (`Rules`: the
rules tuned on SM100, moved out of `moe.py`; used by SM100 / SM103),
`firefly/schedule_sm107.py` (`Rules`, its subclass: SM107's overrides),
`firefly/moe.py` (plans, workspace, launch sequence; each GEMM's
decisions in one place) | 442 + 451 new; `moe.py` +496 / −509 |
| Kernels | `firefly/gemm.py` (weight pairs, K-128 MMAs, wide
token-major down pairs, per-domain tile lists: claimed on short batches,
static on long batches and CTA pairs; the split weight layout; MMA
descriptor addresses past 256 KB; the worker warps' registers by rule),
`direct.py` (the split layout), `router.py`, `scatter.py`,
`placement.py` | +1118 / −436 |
| Locality-domain weights | `firefly/locality.py` (domain count, split
allocation, placement check, SM → domain table), `firefly/probe.py` (the
SM → domain probe kernel), `firefly/weights.py` (`localize_weights`,
`prepare_view(localize=)`), `fused_moe/api.py`
(`prepare_weights(localize=)`), `fused_moe/runners.py` (passes the
layout) | 399 + 92 new; +140 / −12 |
| `cute_dsl` swap_ab on SM107 | `fused_moe/prepare.py`,
`fused_moe/cute_dsl/blackwell/moe_swap_ab.py`: the two architecture
checks also list SM107 (its SM100 block-scaled grouped GEMMs compile and
run on sm_107a; used as a reference in the tables below) | +4 / −4 |
| Tests | `tests/experimental/test_firefly_moe.py`: the SM107 rules;
localized weights in both layouts (bit-identical outputs on the direct
path, short and long batches, the CTA pairs by domain), fallback without
two domains, the split tile mapping, the deferred release of domain
memory | +455 / −4 |

20 files, +3657 / −977.

### Changes

**SM107 support.** CuTe DSL compiles firefly's kernels unchanged for
sm_107a; the SM count and shared memory are read from the device.

**Schedule rules by architecture.** `schedule.Rules` holds the rules
tuned on SM100 (used by SM100 / SM103) and `schedule_sm107.Rules`
subclasses it with SM107's rules; `CuteMoE.rules` picks one. In
`moe.py`, `_gate_up_spec` / `_down_spec` make each GEMM's decisions and
`_queue_gate_up` / `_queue_down` build the kernels from them. The
restructuring changes no SM100 / SM103 launch: every launch's kernel
configuration and arguments are the same before and after it (nine
shapes × 39 batch sizes, both input scales and finalize settings, the
device properties of B200 and GB300).

**Schedule rules on SM107** (ordinary weights):

- Short batches: *weight pairs* (`GroupedGemm(wpair)`: two adjacent
128-row weight blocks per tile share each activation load and run two
MMAs) in the gate/up and the down GEMM, with stages sized for the 327 KB
of shared memory a CTA can use on SM107. With one block per tile the
short batches' GEMMs reached only 67–71% of the DRAM bandwidth.
- The gate/up at token tile 16 without pairs takes 8 stages of K 256
instead of 4 of K 512; at M ≤ 4 and H ≥ 4096 the gate/up claims its
tiles (`gate_up_claim`).
- The per-route direct path (M ≤ 4) only where its CTAs fit about one
wave (`direct_unit`), else the grouped short-batch path.
- Long batches: K-128 MMAs (`GroupedGemm(k128)`) in the token-major
GEMMs and the CTA pairs; SM107's own CTA-pair thresholds; *wide down
pairs* (`GroupedGemm(wide)`: a token-major down pair tile covers two N
tiles, the activations through the MMA's A collector, two accumulators
in SM107's 576 TMEM columns) where H % 1024 == 0; the 128 B L2 promotion
for the 1-CTA gate/up's weights at H ≥ 2048.
- Long batches of non-gated shapes (ReLU2): the token-major gate/up
gives its worker warps 48 registers instead of 32
(`gate_up_worker_regs`), so the gather warps no longer spill. Not for
the gated shapes: there the faster gathers let the CTAs drift apart over
the static tile order and share the experts' weights less in L2, and the
DRAM-bound cells got slower.

**All architectures** (long batches only; same outputs):
`atomic_offsets` (up to M = 4096 each chunk's offsets come from
`SelectExperts`' atomics, so `ScanCounts` is not launched); `ScanCounts`
with 8 warps per CTA; `ScatterChunks` loads the fused finalize's routing
weights with its first loads and ranks at least 32 routes per CTA.

**Locality-domain weights** (SM107, opt-in, `localize=True`; default
`False`):

- `weights.localize_weights` stores each expert's first half of output
rows in domain 0's memory and the second half in domain 1's, as `[2, E,
N/2, ...]` tensors with their block scales. `"split"` (or `True`) keeps
only that layout (no extra memory); `"copy"` adds the split copies next
to the ordinary weights. Under `"split"` experts under 4 MiB keep the
ordinary layout (split they were slower), as does a GEMM whose N is not
a multiple of 512.
- `locality.split_empty` maps one VA range to domain-0 pages, then
domain-1 pages (`CU_MEM_LOCATION_TYPE_DEVICE_LOCALITY_DOMAIN`), and
reads the placement back; without two domains, or where the driver
cannot place the memory, the weights are returned unchanged. The SM →
domain table is probed once per device (`probe.py`).
- Short batches by domain (`schedule_sm107.die_schedule`): with the
split layout always, with `"copy"` above an expected weight-byte
threshold. Every CTA ranks itself within its SM's domain and claims its
domain's tiles first. By domain the GEMMs take one weight block per
tile, size their stages for 327 KB at H ≥ 4096, and for gated shapes the
gate/up at token tile 16 keeps K 512 (7 stages rather than 14 of K 256).
- Long batches by domain: the token-major GEMMs and the CTA pairs run in
static per-domain lists where H ≥ 4096, or up to 256 routes per expert,
or with the fused finalize for experts of 4 MiB or more; a CTA pair
takes its leader's rank. At H ≥ 4096 after a 1-CTA gate/up the down
gives up the token-major pairs (`die_long_down`).
- The raw MMA descriptors keep address bits 14–15 for stages past 256
KB; below 256 KB they are the same as on SM100 / SM103.
- With the unfused finalize the outputs are bit-identical with the
ordinary weights and either layout.

### Impact on SM100 / SM103

On SM100 this PR changes only the long batches' launches, by the three
**All architectures** items:
- Up to M = 4096, `ScanCounts` is not launched (`atomic_offsets`); above
M = 4096 it runs 8 warps per CTA.
- `ScatterChunks` ranks at least 32 routes per CTA by warp match. Among
these shapes, only Qwen3-30B's launches above M = 4096 change by it.
- With the fused finalize, `ScatterChunks` loads the routing weights
with its first loads.

The direct path and the short batches launch the same kernel
configurations with the same arguments as main. This was checked by a
census of every launch's kernel configuration (the compile cache's key)
and arguments, without compiling. It covers the nine shapes × 39 batch
sizes from 1 to 16384, both input scales and both finalize settings,
with B200's device properties. Unfused outputs are bit-identical to
main's. GB300 (SM103) runs SM100's code and rules and was not measured
again.

Before / after on **NVIDIA B200** (SM100: 148 SMs, 1000 W power limit,
1965 MHz maximum SM clock), driver 580.178.04, CUDA 13.4, PyTorch 2.15,
CuTe DSL 4.8.0. All GPUs were on one node; each (setting, shape) ran as
one process on one GPU.
- **main**: firefly at `25fab9d95`, unchanged since #9995.
- **this PR**: firefly at `9d994ecc4`.

How it was measured:
- Both versions were imported into one process and given the same
weights and inputs.
- Each instance's workspace and output buffers are shared by the two
versions, so memory placement does not enter the ratio.
  - Three instances, rotated by round.
- Each version was captured in a CUDA graph and timed in alternating
blocks of replays:
  - each block runs one version, and the order is reversed every round;
- L2 is flushed before each replay by reading a buffer of twice its
size;
- the time is the CUPTI span from the first kernel's start to the last
kernel's end, and each block's median is taken.
- Burst: after an idle pause, three warm-up replays, then a 30 ms
window.
- Steady state: measured only where the GPU reaches its power limit
within a 1.5 s probe; after 2 s of continuous running, a 1 s window.
- Ratio = geometric mean over the rounds of main's block median / this
PR's (> 1: this PR faster), 6–16 rounds per cell.
- The median half-width of its 95% interval is 0.13% for bursts and
0.25% in the steady state.
- Each version's time is its geometric mean over the same rounds, so the
quotient of the two times shown is the ratio.
- M = 1, 16 and 256 (the direct path and short batches) are included as
a reference. M = 1024 … 16384 covers the long batches, with 3072 and
6144 on both sides of the 4096 threshold of `atomic_offsets`.

Long-batch cells (changed launches):

| Activations | Finalize | this PR slower by > 1% | within 1% | this PR
faster by > 1% | geometric mean | lowest | highest |
|---|---|---:|---:|---:|---:|---|---|
| per-token | unfused | 0 | 50 | 3 | 1.002 | 0.994 (DSV4.1F M=6144) |
1.025 (Qwen3-30B M=1024) |
| per-token | fused | 1 | 42 | 10 | 1.004 | 0.989 (Nemo3-Ultra M=3072) |
1.035 (Qwen3-30B M=1024) |
| per-tensor | unfused | 0 | 50 | 3 | 1.001 | 0.992 (Qwen3.8-2.4T
M=16384) | 1.027 (Qwen3-30B M=1024) |
| per-tensor | fused | 0 | 47 | 6 | 1.004 | 0.991 (DSV3 M=16384†) |
1.037 (Qwen3-30B M=1024) |

### Usage

```python
weights.prepare_for("firefly_nvfp4", FireflyNvfp4Config.prepare_weights(
    w1_bf16, w2_bf16, num_local_experts=E, hidden_size=H, intermediate_size=I, activation=SwiGLU(),
    localize=True))  # SM107: the split layout (one copy); "copy": next to the ordinary weights; elsewhere ignored
```

Everything else is as in #9995.

### Numerics

As in #9995. With the unfused finalize the outputs are bit-identical to
those of the SM100 rules, with the ordinary weights or either localized
layout; with the fused finalize they are within its tolerance of the
FP32 reference (relative RMSE up to 0.0066 at top_k 22).

## 🔍 Related Issues

- Tracking issue: #9994 (firefly). Follows #9995 (SM100 / SM103,
merged).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.
(Run as `pre-commit run --files <the files this PR changes>`: every hook
passes.)

### Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/experimental/test_firefly_moe.py`
(needs SM100 / SM103 / SM107; the
locality-domain tests need SM107), `tests/cpu/moe/`, and the CuTe DSL
swap_ab MoE tests under `tests/moe/` (the
  SM107 enablement in `moe_swap_ab.py`, `prepare.py`, `runners.py`).

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #9994
- [x] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [x] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
(`FireflyNvfp4Config`: SM107 in `supported`, the `localize` argument.
Outside firefly, the CuTe DSL swap_ab
MoE is enabled on SM107 for NVFP4×NVFP4 (`moe_swap_ab.py`, `prepare.py`,
`runners.py`): the comparison
        tables run it as a FlashInfer baseline. See Reviewer Notes.)
- [x] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [x] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [x] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

```experimental-tests
tests/experimental/test_firefly_moe.py
```

## Reviewer Notes

- **Outside firefly.** `moe_swap_ab.py` accepts SM107; `prepare.py` /
`runners.py` use the 16-row gate/up interleave
on SM107 as on SM100 / SM103, for NVFP4×NVFP4 only: other quantization
pairs with `swap_ab=True` on SM107 are
  rejected before any weight is quantized.
- **Locality domains.** Localization is best effort: without a usable
SM-to-die table, or where a projection's
allocation or placement fails, the weights keep their ordinary layout,
silently (the firefly README says how to
  see what was placed). The
memory of dropped localized weights is released at the next localization
or by
`flashinfer.experimental.firefly.locality.release_deferred()`, never
from a garbage-collector finalizer (a
finalizer can run while another stream captures a CUDA graph, which a
device synchronize would break).
- **Hardware.** Validated on Rubin (VR NVL72) and B200. The dies' SM
counts differ between GPUs (106 / 106 on one
system; 104 / 108, 100 / 112, 102 / 110 and 108 / 104 on the four GPUs
of another); the die schedule takes them
  from a probe per GPU.
- **Changes since the 2026-12-02 review** (commit `9d994ecc4` on top of
`314b2b18f`):
- by-die tile claims: the done count covers exactly the CTAs that claim
(those with a static second tile), so the
counters are back to zero at the end with unequal dies; test with a
12-SM die;
- weight-major `smem_bytes()` counts `sDie` (no tile or stage count
changes: a census of every launch is identical
    on SM100, SM103 and SM107);
- a launch that raises mid-call zeroes the workspace counters (atomic
totals, expert ranks, tile claims) before the
    exception propagates; test;
- the capture checks use the device in question (`sm_table`, the
`CuteMoE` constructor); the finalizer of localized
memory only queues it (see above); a warning filter that raises cannot
drop queued mappings;
- SM107 CuTe DSL swap_ab: NVFP4×NVFP4 only, other pairs rejected before
quantization; host-side test;
- README: the per-token direct path (512 ≤ I ≤ 768, M ≤ 4) is exempt
from the split-weights wave limit; the
    localization fallbacks;
- tests: the fallback test uses a split-eligible fixture and asserts the
probe is not called; the localized test
asserts the localized layout was used; one batch above
`ATOMIC_OFFSETS_M` (ScanCounts) alternating with atomic
    batches on one workspace.
- Added a detailed "Impact on SM100 / SM103" section.


## 🧪 Tests

On SM107 (Rubin), this branch on main `25fab9d95`:

- `pytest tests/experimental/test_firefly_moe.py`: 67 passed (seven
tests need a GPU with two locality domains and skip elsewhere);
`tests/cpu/moe`: 357 passed.
- End-to-end correctness against an FP32 reference, nine shapes × M = 1
… 16384, CUDA graph replays with new inputs: unfused (per-token with the
ordinary weights, `"split"` and `"copy"`; per-tensor) bit-identical to
earlier versions of this branch, fused within the tolerance; expert
parallelism with invalid ids passes.
- On B200: the same test file (the SM107-only tests skipped) and
`tests/cpu/moe` pass; the outputs are bit-identical to B200's reference
outputs.
- pre-commit (ruff, mypy) passes.

## 📈 Performance

Rubin (SM107, VR NVL72: 212 SMs per GPU, two locality domains), nine
routed-MoE shapes × M = 1 … 16384 tokens, measured as in #9995 (CUDA
graphs, alternating blocks, the L2 flushed before each replay, CUPTI
spans, bursts and the steady state at the power limit, FlashInfer's
tactics from an autotune cache, pre-routed ids and BF16 routing
weights); every cell's ratio comes from one process. The per-token
tables come from one sweep on the four GPUs of one tray, the per-tensor
tables from one sweep on another tray of the same cluster.

- FlashInfer (main `25fab9d95` with this PR): the whole-GPU `trtllm`,
`cute_dsl` (default and swap_ab), `prims_ts` and cuDNN frost
(per-tensor), and the localized `trtllm` and `cute_dsl` paths
(`localized_weights`: per-tensor and gated only; `cute_dsl`'s with the
fused finalize only). The unfused tables compare against FlashInfer with
`use_fused_finalize=False` (`prims_ts` fuses its finalize only with
per-tensor activations and its 512- / 1024-token tiles), the fused
tables against its default.
- Firefly with localization: `localize=True` (Qwen3-30B, Qwen3.6-35B and
Nemotron 3 Super keep the ordinary layout).
- Left out of single cells: `cute_dsl` swap_ab with per-token
activations on Nemotron 3 Ultra at M ≤ 1024 (it hung there in an earlier
sweep and was never the fastest), and with per-tensor activations at
Qwen3.8-2.4T M = 16384 (out of memory).
- The localized paths' gains vary between GPUs with the dies' own-memory
bandwidth (7.2 vs 8.1 TB/s on two GPUs measured).

Each cell: the speedup (**bold**: firefly faster by more than 1%, plain:
within 1%, *italic*: slower by more than 1%), firefly's time in µs, and
the fastest FlashInfer variant.

| Column | Model (routed experts) | H | I | top_k | E | Activation |
|---|---|---:|---:|---:|---:|---|
| Qwen3-30B | Qwen3-30B-A3B | 2048 | 768 | 8 | 128 | SwiGLU |
| Qwen3.6-35B | Qwen3.6-35B-A3B | 2048 | 512 | 8 | 256 | SwiGLU |
| DSV3 | DeepSeek-V3 | 7168 | 2048 | 8 | 256 | SwiGLU |
| DSV4.1F | DeepSeek-V4.1-Flash-1017 | 5120 | 2304 | 6 | 384 | SwiGLU |
| GLM-5.3F | GLM-5.3-Flash | 4096 | 2048 | 8 | 288 | SwiGLU |
| Qwen3.8-2.4T | Qwen3.8-2.4T-A95B | 8192 | 2048 | 10 | 512 | SwiGLU |
| Muse-Spark | Muse-Spark-Open-816B-A42B (latent MoE) | 4096 | 4096 | 8
| 256 | SwiGLU |
| Nemo3-Super | Nemotron 3 Super 120B-A12B (latent MoE) | 1024 | 2688 |
22 | 512 | ReLU2 |
| Nemo3-Ultra | Nemotron 3 Ultra 550B-A55B (latent MoE) | 2048 | 5120 |
22 | 512 | ReLU2 |

#### Per-token activations, unfused finalize, with localization

134 of 135 cells faster by more than 1% (**bold**), 1 within 1%, 0
slower by more than 1% (*italic*); geometric mean 1.235; lowest 0.998
(Nemo3-Ultra M=1), highest 2.147 (Nemo3-Super M=8192).

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Super | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.243**<br>10.1<br>`prims_ts` | **1.232**<br>9.4<br>`prims_ts` |
**1.040**<br>25.1<br>`prims_ts` | **1.148**<br>18.7<br>`prims_ts` |
**1.118**<br>18.0<br>`prims_ts` | **1.091**<br>30.6<br>`prims_ts` |
**1.118**<br>25.2<br>`prims_ts` | **1.034**<br>16.7<br>`prims_ts` |
0.998<br>30.2<br>`prims_ts` |
| 2 | **1.251**<br>11.9<br>`prims_ts` | **1.295**<br>10.5<br>`prims_ts`
| **1.118**<br>35.3<br>`prims_ts` | **1.047**<br>27.6<br>`prims_ts` |
**1.161**<br>24.6<br>`prims_ts` | **1.059**<br>48.4<br>`prims_ts` |
**1.091**<br>39.5<br>`prims_ts` | **1.058**<br>21.4<br>`prims_ts` |
**1.047**<br>45.0<br>`prims_ts` |
| 4 | **1.223**<br>13.9<br>`prims_ts` | **1.329**<br>12.1<br>`prims_ts`
| **1.149**<br>55.2<br>`prims_ts` | **1.078**<br>39.2<br>`prims_ts` |
**1.103**<br>38.7<br>`prims_ts` | **1.118**<br>83.1<br>`prims_ts` |
**1.146**<br>62.0<br>`prims_ts` | **1.023**<br>30.9<br>`prims_ts` |
**1.118**<br>71.9<br>`prims_ts` |
| 8 | **1.226**<br>18.8<br>`prims_ts` | **1.211**<br>16.4<br>`prims_ts`
| **1.203**<br>97.4<br>`prims_ts` | **1.130**<br>64.7<br>`prims_ts` |
**1.155**<br>58.1<br>`prims_ts` | **1.152**<br>139.4<br>`prims_ts` |
**1.207**<br>109.6<br>`prims_ts` | **1.019**<br>46.0<br>`prims_ts` |
**1.170**<br>117.7<br>`prims_ts` |
| 16 | **1.192**<br>23.3<br>`prims_ts` | **1.176**<br>22.7<br>`prims_ts`
| **1.221**<br>164.5<br>`prims_ts` | **1.191**<br>109.7<br>`prims_ts` |
**1.213**<br>94.3<br>`prims_ts` | **1.186**<br>247.0<br>`prims_ts` |
**1.234**<br>184.7<br>`prims_ts` | **1.038**<br>70.7<br>`prims_ts` |
**1.215**<br>189.5<br>`prims_ts` |
| 32 | **1.138**<br>30.0<br>`prims_ts` | **1.170**<br>30.1<br>`prims_ts`
| **1.235**<br>252.7<br>`prims_ts` | **1.212**<br>189.4<br>`prims_ts` |
**1.242**<br>153.9<br>`prims_ts` | **1.201**<br>420.7<br>`prims_ts` |
**1.250**<br>285.0<br>`prims_ts` | **1.027**<br>102.7<br>`prims_ts` |
**1.237**<br>280.0<br>`prims_ts` |
| 64 | **1.111**<br>32.8<br>`prims_ts` | **1.141**<br>36.5<br>`prims_ts`
| **1.252**<br>317.3<br>`prims_ts` | **1.238**<br>274.2<br>`prims_ts` |
**1.254**<br>198.8<br>`prims_ts` | **1.209**<br>621.8<br>`prims_ts` |
**1.263**<br>358.8<br>`prims_ts` | **1.022**<br>124.2<br>`prims_ts` |
**1.246**<br>339.8<br>`prims_ts` |
| 128 | **1.137**<br>33.6<br>`prims_ts` |
**1.138**<br>40.9<br>`prims_ts` | **1.261**<br>360.5<br>`prims_ts` |
**1.253**<br>394.6<br>`prims_ts` | **1.286**<br>231.5<br>`prims_ts` |
**1.210**<br>819.7<br>`trtllm` | **1.276**<br>412.3<br>`prims_ts` |
**1.039**<br>129.9<br>`prims_ts` | **1.261**<br>356.4<br>`prims_ts` |
| 256 | **1.172**<br>36.6<br>`prims_ts` |
**1.189**<br>42.9<br>`prims_ts` | **1.264**<br>372.4<br>`prims_ts` |
**1.258**<br>443.3<br>`prims_ts` | **1.286**<br>241.6<br>`prims_ts` |
**1.219**<br>856.3<br>`prims_ts` | **1.278**<br>421.4<br>`prims_ts` |
**1.093**<br>135.5<br>`prims_ts` | **1.237**<br>376.3<br>`prims_ts` |
| 512 | **1.158**<br>41.2<br>`cute_dsl` swap_ab |
**1.123**<br>46.1<br>`prims_ts` | **1.247**<br>387.9<br>`prims_ts` |
**1.259**<br>450.6<br>`prims_ts` | **1.266**<br>248.8<br>`prims_ts` |
**1.223**<br>879.7<br>`prims_ts` | **1.260**<br>431.8<br>`prims_ts` |
**1.159**<br>142.8<br>`cute_dsl` swap_ab |
**1.246**<br>388.2<br>`prims_ts` |
| 1024 | **1.245**<br>46.2<br>`cute_dsl` swap_ab |
**1.198**<br>52.7<br>`prims_ts` | **1.262**<br>414.2<br>`prims_ts` |
**1.236**<br>471.0<br>`prims_ts` | **1.280**<br>263.7<br>`prims_ts` |
**1.226**<br>907.9<br>`prims_ts` | **1.273**<br>446.7<br>`prims_ts` |
**1.249**<br>162.2<br>`trtllm` | **1.242**<br>434.5<br>`trtllm` |
| 2048 | **1.526**<br>57.4<br>`prims_ts` |
**1.281**<br>61.6<br>`cute_dsl` swap_ab |
**1.173**<br>474.4<br>`prims_ts` | **1.231**<br>500.3<br>`prims_ts` |
**1.205**<br>298.0<br>`prims_ts` | **1.202**<br>977.4<br>`cute_dsl`
swap_ab | **1.200**<br>501.1<br>`prims_ts` |
**1.675**<br>172.6<br>`cute_dsl` swap_ab |
**1.485**<br>436.7<br>`prims_ts` |
| 4096 | **1.576**<br>82.6<br>`prims_ts` |
**1.392**<br>83.8<br>`prims_ts` | **1.254**<br>572.0<br>`prims_ts` |
**1.171**<br>553.0<br>`prims_ts` | **1.238**<br>329.3<br>`prims_ts` |
**1.155**<br>1095<br>`prims_ts` | **1.399**<br>598.0<br>`prims_ts` |
**1.710**<br>256.9<br>`prims_ts` | **1.623**<br>593.1<br>`prims_ts` |
| 8192 | **1.583**<br>132.6<br>`prims_ts` |
**1.467**<br>126.5<br>`prims_ts` | **1.311**<br>875.6<br>`prims_ts` |
**1.314**<br>689.4<br>`prims_ts` | **1.438**<br>446.5<br>`prims_ts` |
**1.339**<br>1425<br>`cute_dsl` swap_ab |
**1.450**<br>894.0<br>`cute_dsl` swap_ab |
**2.147**<br>359.4<br>`prims_ts` | **1.574**<br>1065<br>`prims_ts` |
| 16384 | **1.535**<br>229.3<br>`prims_ts` |
**1.441**<br>211.1<br>`prims_ts` | **1.253**<br>1535<br>`prims_ts` |
**1.327**<br>1071<br>`prims_ts` | **1.383**<br>800.4<br>`prims_ts` |
**1.189**<br>2541<br>`prims_ts` | **1.481**<br>1543<br>`cute_dsl`
swap_ab | **1.797**<br>655.5<br>`prims_ts` |
**1.464**<br>1694<br>`prims_ts` |

#### Per-token activations, fused finalize, with localization

135 of 135 cells faster by more than 1% (**bold**), 0 within 1%, 0
slower by more than 1% (*italic*); geometric mean 1.266; lowest 1.023
(Nemo3-Ultra M=1), highest 2.272 (Nemo3-Super M=8192).

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Super | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.387**<br>9.2<br>`prims_ts` | **1.341**<br>8.6<br>`prims_ts` |
**1.067**<br>24.2<br>`prims_ts` | **1.191**<br>17.9<br>`prims_ts` |
**1.190**<br>16.9<br>`prims_ts` | **1.075**<br>31.0<br>`prims_ts` |
**1.072**<br>25.4<br>`prims_ts` | **1.080**<br>16.2<br>`prims_ts` |
**1.023**<br>29.4<br>`prims_ts` |
| 2 | **1.361**<br>10.6<br>`cute_dsl` swap_ab |
**1.433**<br>9.4<br>`prims_ts` | **1.119**<br>35.2<br>`prims_ts` |
**1.072**<br>27.1<br>`prims_ts` | **1.130**<br>24.6<br>`prims_ts` |
**1.050**<br>49.0<br>`prims_ts` | **1.095**<br>39.1<br>`prims_ts` |
**1.105**<br>20.5<br>`prims_ts` | **1.073**<br>44.0<br>`prims_ts` |
| 4 | **1.349**<br>12.5<br>`prims_ts` | **1.440**<br>11.0<br>`cute_dsl`
swap_ab | **1.153**<br>55.1<br>`prims_ts` |
**1.096**<br>38.7<br>`prims_ts` | **1.116**<br>38.4<br>`prims_ts` |
**1.124**<br>81.9<br>`prims_ts` | **1.150**<br>61.9<br>`prims_ts` |
**1.067**<br>29.8<br>`prims_ts` | **1.138**<br>71.1<br>`prims_ts` |
| 8 | **1.224**<br>18.9<br>`prims_ts` | **1.222**<br>16.3<br>`prims_ts`
| **1.198**<br>98.2<br>`prims_ts` | **1.146**<br>64.0<br>`prims_ts` |
**1.176**<br>57.3<br>`prims_ts` | **1.149**<br>140.1<br>`prims_ts` |
**1.207**<br>109.7<br>`prims_ts` | **1.053**<br>45.4<br>`prims_ts` |
**1.181**<br>116.6<br>`prims_ts` |
| 16 | **1.201**<br>23.1<br>`prims_ts` | **1.152**<br>23.0<br>`prims_ts`
| **1.215**<br>165.1<br>`prims_ts` | **1.186**<br>109.8<br>`prims_ts` |
**1.223**<br>94.1<br>`prims_ts` | **1.184**<br>247.5<br>`prims_ts` |
**1.233**<br>185.3<br>`prims_ts` | **1.050**<br>69.9<br>`prims_ts` |
**1.238**<br>189.0<br>`prims_ts` |
| 32 | **1.143**<br>29.9<br>`prims_ts` | **1.146**<br>30.7<br>`prims_ts`
| **1.234**<br>252.7<br>`prims_ts` | **1.213**<br>189.8<br>`prims_ts` |
**1.242**<br>153.9<br>`prims_ts` | **1.200**<br>421.1<br>`prims_ts` |
**1.257**<br>284.9<br>`prims_ts` | **1.035**<br>101.9<br>`prims_ts` |
**1.258**<br>279.3<br>`prims_ts` |
| 64 | **1.124**<br>32.6<br>`prims_ts` | **1.105**<br>37.3<br>`prims_ts`
| **1.251**<br>317.4<br>`prims_ts` | **1.239**<br>274.1<br>`prims_ts` |
**1.252**<br>199.1<br>`prims_ts` | **1.210**<br>621.2<br>`prims_ts` |
**1.264**<br>358.8<br>`prims_ts` | **1.030**<br>123.2<br>`prims_ts` |
**1.269**<br>338.6<br>`prims_ts` |
| 128 | **1.139**<br>33.6<br>`prims_ts` |
**1.126**<br>41.5<br>`prims_ts` | **1.261**<br>360.6<br>`prims_ts` |
**1.254**<br>394.2<br>`prims_ts` | **1.279**<br>231.3<br>`prims_ts` |
**1.214**<br>817.0<br>`trtllm` | **1.277**<br>412.5<br>`prims_ts` |
**1.044**<br>129.2<br>`prims_ts` | **1.284**<br>354.4<br>`prims_ts` |
| 256 | **1.183**<br>36.1<br>`prims_ts` |
**1.182**<br>43.2<br>`prims_ts` | **1.267**<br>371.3<br>`prims_ts` |
**1.262**<br>441.7<br>`prims_ts` | **1.289**<br>241.1<br>`prims_ts` |
**1.228**<br>850.3<br>`prims_ts` | **1.281**<br>420.8<br>`prims_ts` |
**1.115**<br>133.2<br>`prims_ts` | **1.249**<br>372.8<br>`prims_ts` |
| 512 | **1.178**<br>41.8<br>`prims_ts` |
**1.119**<br>46.4<br>`prims_ts` | **1.268**<br>382.4<br>`prims_ts` |
**1.269**<br>446.9<br>`prims_ts` | **1.262**<br>249.5<br>`prims_ts` |
**1.234**<br>871.8<br>`prims_ts` | **1.247**<br>436.3<br>`prims_ts` |
**1.210**<br>138.5<br>`prims_ts` | **1.268**<br>381.6<br>`prims_ts` |
| 1024 | **1.323**<br>45.6<br>`prims_ts` |
**1.156**<br>54.7<br>`prims_ts` | **1.302**<br>401.5<br>`prims_ts` |
**1.269**<br>458.6<br>`prims_ts` | **1.281**<br>263.7<br>`prims_ts` |
**1.256**<br>886.1<br>`prims_ts` | **1.259**<br>452.0<br>`prims_ts` |
**1.302**<br>155.7<br>`trtllm` | **1.276**<br>423.2<br>`trtllm` |
| 2048 | **1.550**<br>56.6<br>`prims_ts` |
**1.415**<br>59.1<br>`prims_ts` | **1.272**<br>437.7<br>`prims_ts` |
**1.240**<br>497.1<br>`prims_ts` | **1.291**<br>279.8<br>`prims_ts` |
**1.304**<br>948.2<br>`prims_ts` | **1.222**<br>491.8<br>`prims_ts` |
**1.772**<br>164.1<br>`trtllm` | **1.551**<br>420.2<br>`prims_ts` |
| 4096 | **1.603**<br>81.2<br>`prims_ts` |
**1.499**<br>77.8<br>`prims_ts` | **1.275**<br>561.9<br>`prims_ts` |
**1.191**<br>544.5<br>`prims_ts` | **1.331**<br>306.1<br>`prims_ts` |
**1.213**<br>1045<br>`prims_ts` | **1.428**<br>586.9<br>`prims_ts` |
**1.825**<br>240.6<br>`prims_ts` | **1.701**<br>565.8<br>`prims_ts` |
| 8192 | **1.661**<br>126.5<br>`prims_ts` |
**1.590**<br>116.8<br>`prims_ts` | **1.369**<br>838.9<br>`prims_ts` |
**1.311**<br>678.4<br>`prims_ts` | **1.563**<br>410.4<br>`prims_ts` |
**1.438**<br>1359<br>`trtllm` | **1.560**<br>873.1<br>`prims_ts` |
**2.272**<br>340.5<br>`prims_ts` | **1.696**<br>990.0<br>`prims_ts` |
| 16384 | **1.751**<br>201.1<br>`prims_ts` |
**1.625**<br>187.0<br>`prims_ts` | **1.330**<br>1459<br>`prims_ts` |
**1.368**<br>1038<br>`prims_ts` | **1.488**<br>744.1<br>`prims_ts` |
**1.271**<br>2379<br>`prims_ts` | **1.578**<br>1492<br>`prims_ts` |
**1.966**<br>598.9<br>`prims_ts` | **1.570**<br>1579<br>`prims_ts` |

#### Per-tensor activations, unfused finalize, with localization

122 of 135 cells faster by more than 1% (**bold**), 7 within 1%, 6
slower by more than 1% (*italic*); geometric mean 1.079; lowest 0.929
(Qwen3.8-2.4T M=16384), highest 1.265 (Nemo3-Ultra M=128).

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Super | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.123**<br>10.1<br>`trtllm` | **1.097**<br>9.6<br>`trtllm` |
**1.020**<br>25.3<br>`prims_ts` | **1.101**<br>18.7<br>`trtllm` |
**1.077**<br>18.0<br>`trtllm` | **1.021**<br>30.8<br>`prims_ts` |
**1.062**<br>25.9<br>`trtllm` | *0.962*<br>16.9<br>`trtllm` |
*0.972*<br>29.8<br>`trtllm` |
| 2 | **1.153**<br>11.7<br>`trtllm` | **1.217**<br>10.3<br>`trtllm` |
**1.083**<br>35.5<br>`trtllm` localized |
**1.067**<br>26.9<br>`prims_ts` | **1.080**<br>24.7<br>`trtllm` |
**1.034**<br>49.4<br>`trtllm` localized | **1.036**<br>39.3<br>`trtllm`
localized | *0.956*<br>21.7<br>`trtllm` |
**1.053**<br>44.7<br>`prims_ts` |
| 4 | **1.176**<br>13.8<br>`trtllm` | **1.252**<br>12.2<br>`trtllm` |
**1.062**<br>55.5<br>`trtllm` localized | **1.040**<br>39.2<br>`trtllm`
localized | **1.053**<br>38.6<br>`trtllm` localized |
**1.038**<br>82.5<br>`trtllm` localized | **1.041**<br>62.4<br>`trtllm`
localized | *0.978*<br>30.7<br>`trtllm` |
**1.137**<br>70.9<br>`prims_ts` |
| 8 | **1.165**<br>19.0<br>`trtllm` | **1.150**<br>16.6<br>`trtllm` |
**1.059**<br>97.6<br>`trtllm` localized | **1.044**<br>64.5<br>`trtllm`
localized | **1.051**<br>58.1<br>`trtllm` localized |
**1.033**<br>138.1<br>`trtllm` localized |
**1.031**<br>109.8<br>`trtllm` localized | 1.000<br>45.6<br>`trtllm` |
**1.183**<br>116.4<br>`prims_ts` |
| 16 | **1.140**<br>23.3<br>`trtllm` | **1.142**<br>22.9<br>`trtllm` |
**1.039**<br>164.8<br>`trtllm` localized |
**1.032**<br>109.7<br>`trtllm` localized | **1.046**<br>94.4<br>`trtllm`
localized | **1.031**<br>246.7<br>`trtllm` localized |
**1.030**<br>184.5<br>`trtllm` localized | 1.005<br>70.6<br>`trtllm` |
**1.218**<br>189.4<br>`prims_ts` |
| 32 | **1.102**<br>30.2<br>`trtllm` localized |
**1.124**<br>30.4<br>`trtllm` localized | **1.038**<br>251.8<br>`trtllm`
localized | **1.018**<br>188.9<br>`trtllm` localized |
**1.031**<br>153.9<br>`trtllm` localized |
**1.025**<br>420.0<br>`trtllm` localized |
**1.022**<br>284.2<br>`trtllm` localized | 1.000<br>102.4<br>`trtllm` |
**1.240**<br>280.1<br>`prims_ts` |
| 64 | **1.083**<br>33.0<br>`trtllm` localized |
**1.088**<br>36.7<br>`trtllm` localized | **1.048**<br>317.5<br>`trtllm`
localized | **1.024**<br>274.9<br>`trtllm` localized |
**1.030**<br>198.3<br>`trtllm` localized |
**1.031**<br>619.5<br>`trtllm` localized |
**1.019**<br>358.9<br>`trtllm` localized | 0.996<br>124.0<br>`trtllm` |
**1.251**<br>338.8<br>`trtllm` |
| 128 | **1.096**<br>33.7<br>`trtllm` localized |
**1.082**<br>41.0<br>`trtllm` localized | **1.043**<br>360.6<br>`trtllm`
localized | **1.022**<br>394.8<br>`trtllm` localized |
**1.062**<br>231.4<br>`trtllm` localized |
**1.026**<br>820.4<br>`trtllm` localized |
**1.031**<br>412.2<br>`trtllm` localized | 1.009<br>129.8<br>`trtllm` |
**1.265**<br>356.5<br>`trtllm` |
| 256 | **1.138**<br>36.1<br>`trtllm` localized |
**1.123**<br>43.0<br>`cute_dsl` swap_ab | **1.043**<br>372.4<br>`trtllm`
localized | **1.022**<br>443.3<br>`trtllm` localized |
**1.066**<br>241.8<br>`trtllm` localized |
**1.026**<br>856.6<br>`trtllm` localized |
**1.038**<br>420.8<br>`trtllm` localized |
**1.022**<br>135.3<br>`trtllm` | **1.235**<br>376.9<br>`prims_ts` |
| 512 | **1.081**<br>40.9<br>`trtllm` localized |
**1.081**<br>46.1<br>`trtllm` localized | **1.075**<br>386.2<br>`trtllm`
localized | **1.026**<br>450.5<br>`trtllm` localized |
**1.057**<br>249.5<br>`trtllm` localized |
**1.030**<br>880.4<br>`trtllm` localized |
**1.042**<br>431.0<br>`trtllm` localized |
**1.034**<br>143.2<br>`cute_dsl` swap_ab |
**1.217**<br>389.3<br>`cute_dsl` swap_ab |
| 1024 | **1.101**<br>46.3<br>`cute_dsl` | **1.099**<br>53.2<br>`trtllm`
localized | **1.129**<br>414.1<br>`trtllm` localized |
**1.037**<br>467.9<br>`trtllm` localized |
**1.058**<br>263.2<br>`trtllm` localized |
**1.030**<br>908.2<br>`trtllm` localized |
**1.146**<br>446.7<br>`trtllm` localized | 1.009<br>161.4<br>`cute_dsl`
swap_ab | **1.128**<br>438.0<br>`trtllm` |
| 2048 | **1.121**<br>56.7<br>`cute_dsl` |
**1.048**<br>62.2<br>`cute_dsl` swap_ab |
**1.113**<br>472.7<br>`cute_dsl` swap_ab |
**1.111**<br>499.0<br>`trtllm` localized |
**1.073**<br>297.0<br>`trtllm` localized |
**1.185**<br>976.7<br>`cute_dsl` swap_ab |
**1.153**<br>505.3<br>`cute_dsl` swap_ab |
**1.094**<br>173.0<br>`cute_dsl` | **1.235**<br>441.6<br>`cute_dsl`
swap_ab |
| 4096 | **1.248**<br>80.3<br>`cute_dsl` |
**1.148**<br>81.4<br>`cute_dsl` | **1.091**<br>572.5<br>`cute_dsl` |
**1.157**<br>551.6<br>`trtllm` localized |
**1.151**<br>334.0<br>`cute_dsl` | **1.070**<br>1119<br>`trtllm`
localized | **1.097**<br>619.3<br>`cute_dsl` |
**1.042**<br>246.1<br>`cute_dsl` | **1.129**<br>616.3<br>`cute_dsl` |
| 8192 | **1.174**<br>127.6<br>`cute_dsl` |
**1.224**<br>122.1<br>`cute_dsl` | **1.137**<br>878.0<br>cuDNN frost |
**1.186**<br>685.1<br>`cute_dsl` | **1.125**<br>446.5<br>`cute_dsl` |
**1.080**<br>1450<br>`cute_dsl` | **1.128**<br>926.5<br>cuDNN frost |
**1.030**<br>356.7<br>`cute_dsl` | **1.054**<br>1076<br>`cute_dsl` |
| 16384 | **1.133**<br>225.1<br>`cute_dsl` |
**1.162**<br>205.3<br>`cute_dsl` | **1.024**<br>1564<br>`cute_dsl` |
**1.147**<br>1047<br>cuDNN frost | *0.966*<br>808.4<br>`prims_ts` |
*0.929*<br>2786<br>`prims_ts` | **1.024**<br>1595<br>`cute_dsl` |
0.994<br>646.7<br>`cute_dsl` | **1.038**<br>1704<br>`cute_dsl` |

#### Per-tensor activations, fused finalize, with localization

125 of 135 cells faster by more than 1% (**bold**), 7 within 1%, 3
slower by more than 1% (*italic*); geometric mean 1.072; lowest 0.951
(Qwen3.8-2.4T M=16384), highest 1.382 (Qwen3.6-35B M=4).

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Super | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.236**<br>9.2<br>`trtllm` | **1.228**<br>8.5<br>`trtllm` |
**1.041**<br>24.0<br>`cute_dsl` swap_ab |
**1.092**<br>18.2<br>`cute_dsl` swap_ab |
**1.125**<br>17.1<br>`cute_dsl` swap_ab | *0.971*<br>31.6<br>`cute_dsl`
swap_ab | 1.009<br>25.5<br>`cute_dsl` swap_ab |
**1.037**<br>15.7<br>`trtllm` | 0.994<br>29.2<br>`trtllm` |
| 2 | **1.227**<br>10.6<br>`cute_dsl` swap_ab |
**1.213**<br>9.5<br>`cute_dsl` swap_ab | **1.094**<br>34.9<br>`cute_dsl`
swap_ab | **1.048**<br>26.9<br>`cute_dsl` swap_ab |
**1.047**<br>24.9<br>`cute_dsl` swap_ab |
**1.042**<br>49.0<br>`prims_ts` | **1.040**<br>39.2<br>`trtllm`
localized | **1.014**<br>20.5<br>`trtllm` |
**1.077**<br>43.6<br>`prims_ts` |
| 4 | **1.221**<br>12.8<br>`cute_dsl` swap_ab |
**1.382**<br>11.0<br>`cute_dsl` swap_ab | **1.067**<br>55.2<br>`trtllm`
localized | **1.047**<br>38.9<br>`trtllm` localized |
**1.059**<br>38.4<br>`trtllm` localized | **1.040**<br>82.3<br>`trtllm`
localized | **1.034**<br>62.8<br>`trtllm` localized |
**1.012**<br>29.6<br>`trtllm` | **1.130**<br>71.2<br>`prims_ts` |
| 8 | **1.146**<br>18.8<br>`cute_dsl` swap_ab |
**1.175**<br>16.3<br>`trtllm` | **1.045**<br>98.8<br>`trtllm` localized
| **1.057**<br>63.7<br>`trtllm` localized |
**1.068**<br>57.2<br>`trtllm` localized | **1.026**<br>139.0<br>`trtllm`
localized | **1.024**<br>110.5<br>`trtllm` localized |
**1.018**<br>44.8<br>`trtllm` | **1.182**<br>116.6<br>`prims_ts` |
| 16 | **1.147**<br>23.2<br>`trtllm` | **1.140**<br>23.0<br>`trtllm` |
**1.037**<br>165.1<br>`trtllm` localized |
**1.026**<br>110.4<br>`trtllm` localized | **1.048**<br>94.3<br>`trtllm`
localized | **1.027**<br>247.7<br>`trtllm` localized |
**1.027**<br>185.0<br>`trtllm` localized | **1.015**<br>69.9<br>`trtllm`
| **1.227**<br>189.6<br>`trtllm` |
| 32 | **1.108**<br>30.0<br>`trtllm` localized |
**1.104**<br>30.9<br>`trtllm` localized | **1.036**<br>252.3<br>`trtllm`
localized | **1.015**<br>189.6<br>`trtllm` localized |
**1.029**<br>154.2<br>`trtllm` localized |
**1.022**<br>421.0<br>`trtllm` localized |
**1.019**<br>285.1<br>`trtllm` localized | 1.009<br>101.6<br>`trtllm` |
**1.249**<br>279.6<br>`trtllm` |
| 64 | **1.087**<br>32.9<br>`trtllm` localized |
**1.067**<br>37.4<br>`trtllm` localized | **1.048**<br>317.7<br>`trtllm`
localized | **1.024**<br>274.7<br>`trtllm` localized |
**1.030**<br>198.4<br>`trtllm` localized |
**1.031**<br>619.6<br>`trtllm` localized |
**1.017**<br>359.6<br>`trtllm` localized | 1.002<br>123.3<br>`trtllm` |
**1.256**<br>337.5<br>`trtllm` |
| 128 | **1.099**<br>33.6<br>`trtllm` localized |
**1.069**<br>41.5<br>`trtllm` localized | **1.043**<br>360.6<br>`trtllm`
localized | **1.023**<br>394.5<br>`trtllm` localized |
**1.062**<br>231.6<br>`trtllm` localized |
**1.029**<br>818.2<br>`trtllm` localized |
**1.030**<br>412.6<br>`trtllm` localized |
**1.020**<br>128.5<br>`trtllm` | **1.272**<br>354.5<br>`trtllm` |
| 256 | **1.122**<br>36.6<br>`trtllm` localized |
**1.123**<br>43.7<br>`trtllm` localized | **1.044**<br>372.2<br>`trtllm`
localized | **1.026**<br>441.9<br>`trtllm` localized |
**1.070**<br>240.9<br>`trtllm` localized |
**1.034**<br>850.1<br>`trtllm` localized |
**1.038**<br>420.9<br>`trtllm` localized |
**1.040**<br>133.0<br>`trtllm` | **1.239**<br>375.5<br>`prims_ts` |
| 512 | **1.068**<br>41.4<br>`trtllm` localized |
**1.072**<br>46.5<br>`trtllm` localized | **1.087**<br>381.9<br>`trtllm`
localized | **1.035**<br>446.7<br>`trtllm` localized |
**1.055**<br>249.9<br>`trtllm` localized |
**1.039**<br>873.3<br>`trtllm` localized |
**1.021**<br>439.9<br>`trtllm` localized |
**1.073**<br>140.1<br>`trtllm` | **1.248**<br>382.9<br>`trtllm` |
| 1024 | **1.044**<br>45.7<br>`cute_dsl` localized |
**1.069**<br>54.7<br>`trtllm` localized |
**1.142**<br>402.0<br>`cute_dsl` localized |
**1.061**<br>457.3<br>`trtllm` localized |
**1.059**<br>263.1<br>`trtllm` localized |
**1.056**<br>885.7<br>`trtllm` localized |
**1.126**<br>453.5<br>`cute_dsl` localized |
**1.083**<br>155.3<br>`cute_dsl` | **1.157**<br>426.8<br>`trtllm` |
| 2048 | **1.025**<br>56.6<br>`cute_dsl` |
**1.079**<br>59.4<br>`cute_dsl` localized |
**1.050**<br>438.2<br>`cute_dsl` localized |
**1.116**<br>496.3<br>`cute_dsl` localized |
**1.054**<br>279.1<br>`cute_dsl` localized |
**1.090**<br>948.5<br>`cute_dsl` localized |
**1.053**<br>496.2<br>`cute_dsl` localized |
**1.064**<br>166.9<br>`cute_dsl` | **1.262**<br>425.7<br>`cute_dsl` |
| 4096 | **1.109**<br>79.3<br>`cute_dsl` localized |
**1.081**<br>76.4<br>`cute_dsl` | **1.013**<br>564.9<br>`cute_dsl`
localized | **1.020**<br>543.3<br>`cute_dsl` localized |
**1.046**<br>311.2<br>`cute_dsl` localized |
**1.067**<br>1068<br>`cute_dsl` localized |
**1.033**<br>609.4<br>`cute_dsl` localized |
**1.092**<br>230.9<br>`cute_dsl` | **1.175**<br>592.4<br>`cute_dsl` |
| 8192 | **1.064**<br>122.6<br>`cute_dsl` |
**1.175**<br>111.3<br>`cute_dsl` | **1.027**<br>842.8<br>`cute_dsl`
localized | 0.992<br>668.3<br>`cute_dsl` localized |
**1.032**<br>412.2<br>`cute_dsl` localized |
**1.049**<br>1387<br>`cute_dsl` localized | 1.005<br>903.7<br>`cute_dsl`
localized | 0.995<br>341.7<br>`cute_dsl` |
**1.018**<br>1018<br>`cute_dsl` |
| 16384 | **1.107**<br>197.1<br>`prims_ts` |
**1.136**<br>182.1<br>`cute_dsl` | **1.012**<br>1479<br>`cute_dsl`
localized | **1.018**<br>1017<br>`cute_dsl` localized |
*0.953*<br>775.4<br>`prims_ts` | *0.951*<br>2550<br>`prims_ts` |
**1.011**<br>1554<br>`cute_dsl` localized |
**1.037**<br>592.4<br>`cute_dsl` | **1.044**<br>1636<br>`cute_dsl` |

<details>
<summary>Without localization (ordinary weights on both sides)</summary>

#### Per-token activations, unfused finalize, without localization

118 of 135 cells faster by more than 1% (**bold**), 13 within 1%, 4
slower by more than 1% (*italic*); geometric mean 1.126; lowest 0.973
(Nemo3-Ultra M=4), highest 2.148 (Nemo3-Super M=8192).

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Super | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.241**<br>10.1<br>`prims_ts` | **1.230**<br>9.5<br>`prims_ts` |
**1.046**<br>24.9<br>`prims_ts` | **1.120**<br>19.1<br>`prims_ts` |
**1.129**<br>17.8<br>`prims_ts` | **1.065**<br>31.4<br>`prims_ts` |
**1.093**<br>25.8<br>`prims_ts` | 1.009<br>17.1<br>`prims_ts` |
1.007<br>29.9<br>`prims_ts` |
| 2 | **1.252**<br>11.9<br>`prims_ts` | **1.318**<br>10.3<br>`prims_ts`
| **1.030**<br>38.3<br>`prims_ts` | 1.003<br>28.8<br>`prims_ts` |
**1.143**<br>25.0<br>`prims_ts` | *0.982*<br>52.2<br>`prims_ts` |
**1.044**<br>41.2<br>`prims_ts` | **1.036**<br>21.9<br>`prims_ts` |
*0.979*<br>48.2<br>`prims_ts` |
| 4 | **1.233**<br>13.8<br>`prims_ts` | **1.335**<br>12.1<br>`prims_ts`
| **1.018**<br>62.3<br>`prims_ts` | **1.043**<br>40.5<br>`prims_ts` |
**1.044**<br>40.9<br>`prims_ts` | 1.007<br>92.2<br>`prims_ts` |
**1.019**<br>69.8<br>`prims_ts` | **1.025**<br>30.9<br>`prims_ts` |
*0.973*<br>82.6<br>`prims_ts` |
| 8 | **1.216**<br>19.0<br>`prims_ts` | **1.210**<br>16.4<br>`prims_ts`
| **1.027**<br>114.1<br>`prims_ts` | **1.027**<br>71.1<br>`prims_ts` |
**1.034**<br>64.9<br>`prims_ts` | 1.001<br>160.4<br>`prims_ts` |
**1.013**<br>130.6<br>`prims_ts` | **1.019**<br>46.0<br>`prims_ts` |
*0.988*<br>139.5<br>`prims_ts` |
| 16 | **1.185**<br>23.4<br>`prims_ts` | **1.175**<br>22.7<br>`prims_ts`
| **1.016**<br>197.6<br>`prims_ts` | **1.018**<br>128.4<br>`prims_ts` |
**1.017**<br>112.4<br>`prims_ts` | **1.018**<br>287.8<br>`prims_ts` |
**1.017**<br>224.1<br>`prims_ts` | **1.036**<br>70.8<br>`prims_ts` |
0.997<br>231.1<br>`prims_ts` |
| 32 | **1.141**<br>29.9<br>`prims_ts` | **1.169**<br>30.1<br>`prims_ts`
| **1.011**<br>308.8<br>`prims_ts` | **1.012**<br>226.8<br>`prims_ts` |
**1.022**<br>187.0<br>`prims_ts` | 1.009<br>500.7<br>`prims_ts` |
**1.016**<br>350.8<br>`prims_ts` | **1.028**<br>102.5<br>`prims_ts` |
0.997<br>347.4<br>`prims_ts` |
| 64 | **1.119**<br>32.6<br>`prims_ts` | **1.135**<br>36.7<br>`prims_ts`
| **1.013**<br>392.2<br>`prims_ts` | **1.016**<br>334.1<br>`prims_ts` |
**1.016**<br>245.4<br>`prims_ts` | **1.012**<br>742.6<br>`prims_ts` |
**1.014**<br>446.7<br>`prims_ts` | **1.023**<br>124.1<br>`prims_ts` |
1.007<br>420.5<br>`prims_ts` |
| 128 | **1.140**<br>33.5<br>`prims_ts` |
**1.138**<br>40.9<br>`prims_ts` | **1.020**<br>445.8<br>`prims_ts` |
**1.015**<br>487.2<br>`prims_ts` | **1.031**<br>288.8<br>`prims_ts` |
1.008<br>983.2<br>`trtllm` | **1.023**<br>514.4<br>`prims_ts` |
**1.038**<br>130.0<br>`prims_ts` | 1.005<br>447.0<br>`prims_ts` |
| 256 | **1.189**<br>36.1<br>`prims_ts` |
**1.194**<br>42.7<br>`prims_ts` | **1.015**<br>463.8<br>`prims_ts` |
**1.015**<br>549.8<br>`prims_ts` | **1.027**<br>302.4<br>`prims_ts` |
**1.015**<br>1028<br>`prims_ts` | **1.021**<br>527.6<br>`prims_ts` |
**1.094**<br>135.3<br>`prims_ts` | **1.018**<br>457.5<br>`prims_ts` |
| 512 | **1.157**<br>41.2<br>`cute_dsl` swap_ab |
**1.119**<br>46.3<br>`prims_ts` | **1.016**<br>476.3<br>`prims_ts` |
**1.014**<br>559.0<br>`prims_ts` | **1.014**<br>310.7<br>`prims_ts` |
1.005<br>1071<br>`prims_ts` | **1.015**<br>536.2<br>`prims_ts` |
**1.158**<br>142.9<br>`cute_dsl` swap_ab |
**1.026**<br>471.4<br>`prims_ts` |
| 1024 | **1.242**<br>46.3<br>`cute_dsl` swap_ab |
**1.181**<br>53.5<br>`prims_ts` | **1.014**<br>515.7<br>`prims_ts` |
**1.017**<br>572.7<br>`prims_ts` | **1.016**<br>332.3<br>`prims_ts` |
**1.027**<br>1084<br>`prims_ts` | **1.017**<br>559.2<br>`prims_ts` |
**1.251**<br>162.0<br>`trtllm` | **1.089**<br>495.7<br>`trtllm` |
| 2048 | **1.524**<br>57.5<br>`prims_ts` |
**1.297**<br>60.9<br>`cute_dsl` swap_ab |
**1.038**<br>536.3<br>`prims_ts` | 0.998<br>617.0<br>`prims_ts` |
**1.044**<br>343.9<br>`prims_ts` | **1.015**<br>1157<br>`cute_dsl`
swap_ab | **1.043**<br>576.3<br>`prims_ts` |
**1.675**<br>172.6<br>`cute_dsl` swap_ab |
**1.245**<br>521.1<br>`prims_ts` |
| 4096 | **1.558**<br>83.6<br>`prims_ts` |
**1.404**<br>83.1<br>`prims_ts` | **1.102**<br>650.6<br>`prims_ts` |
**1.036**<br>625.1<br>`prims_ts` | **1.053**<br>387.0<br>`prims_ts` |
**1.041**<br>1215<br>`prims_ts` | **1.230**<br>680.0<br>`prims_ts` |
**1.711**<br>256.6<br>`prims_ts` | **1.461**<br>658.7<br>`prims_ts` |
| 8192 | **1.587**<br>132.4<br>`prims_ts` |
**1.451**<br>127.9<br>`prims_ts` | **1.220**<br>941.0<br>`prims_ts` |
**1.168**<br>775.9<br>`prims_ts` | **1.356**<br>473.3<br>`prims_ts` |
**1.246**<br>1531<br>`cute_dsl` swap_ab |
**1.370**<br>945.9<br>`cute_dsl` swap_ab |
**2.148**<br>359.3<br>`prims_ts` | **1.590**<br>1054<br>`prims_ts` |
| 16384 | **1.533**<br>229.6<br>`prims_ts` |
**1.443**<br>210.8<br>`prims_ts` | **1.200**<br>1603<br>`prims_ts` |
**1.258**<br>1130<br>`prims_ts` | **1.352**<br>818.7<br>`prims_ts` |
**1.151**<br>2624<br>`prims_ts` | **1.409**<br>1622<br>`cute_dsl`
swap_ab | **1.795**<br>656.2<br>`prims_ts` |
**1.457**<br>1701<br>`prims_ts` |

#### Per-token activations, fused finalize, without localization

129 of 135 cells faster by more than 1% (**bold**), 5 within 1%, 1
slower by more than 1% (*italic*); geometric mean 1.155; lowest 0.989
(Nemo3-Ultra M=4), highest 2.272 (Nemo3-Super M=8192).

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Super | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.414**<br>9.0<br>`prims_ts` | **1.356**<br>8.5<br>`prims_ts` |
**1.074**<br>24.1<br>`prims_ts` | **1.183**<br>18.0<br>`prims_ts` |
**1.175**<br>17.1<br>`prims_ts` | **1.079**<br>30.9<br>`prims_ts` |
**1.070**<br>25.5<br>`prims_ts` | **1.093**<br>16.0<br>`prims_ts` |
**1.036**<br>29.0<br>`prims_ts` |
| 2 | **1.345**<br>10.8<br>`cute_dsl` swap_ab |
**1.438**<br>9.4<br>`prims_ts` | **1.038**<br>37.9<br>`prims_ts` |
**1.055**<br>27.5<br>`prims_ts` | **1.142**<br>24.3<br>`prims_ts` |
1.004<br>51.3<br>`prims_ts` | **1.048**<br>40.9<br>`prims_ts` |
**1.093**<br>20.7<br>`prims_ts` | 0.997<br>47.3<br>`prims_ts` |
| 4 | **1.337**<br>12.7<br>`prims_ts` | **1.447**<br>11.0<br>`cute_dsl`
swap_ab | **1.020**<br>62.3<br>`prims_ts` |
**1.062**<br>39.9<br>`prims_ts` | **1.068**<br>40.2<br>`prims_ts` |
1.000<br>92.1<br>`prims_ts` | **1.024**<br>69.5<br>`prims_ts` |
**1.069**<br>29.7<br>`prims_ts` | *0.989*<br>81.8<br>`prims_ts` |
| 8 | **1.219**<br>19.0<br>`prims_ts` | **1.231**<br>16.2<br>`prims_ts`
| **1.030**<br>114.2<br>`prims_ts` | **1.028**<br>71.3<br>`prims_ts` |
**1.031**<br>65.4<br>`prims_ts` | 1.006<br>160.1<br>`prims_ts` |
**1.016**<br>130.3<br>`prims_ts` | **1.057**<br>45.3<br>`prims_ts` |
0.993<br>138.7<br>`prims_ts` |
| 16 | **1.199**<br>23.1<br>`prims_ts` | **1.143**<br>23.2<br>`prims_ts`
| **1.012**<br>198.3<br>`prims_ts` | **1.014**<br>128.4<br>`prims_ts` |
**1.023**<br>112.5<br>`prims_ts` | **1.014**<br>289.1<br>`prims_ts` |
**1.021**<br>223.7<br>`prims_ts` | **1.048**<br>70.0<br>`prims_ts` |
**1.016**<br>230.3<br>`prims_ts` |
| 32 | **1.143**<br>29.8<br>`prims_ts` | **1.139**<br>30.9<br>`prims_ts`
| **1.013**<br>308.0<br>`prims_ts` | **1.017**<br>226.3<br>`prims_ts` |
**1.024**<br>186.7<br>`prims_ts` | **1.011**<br>499.7<br>`prims_ts` |
**1.021**<br>350.8<br>`prims_ts` | **1.035**<br>101.9<br>`prims_ts` |
**1.014**<br>346.4<br>`prims_ts` |
| 64 | **1.119**<br>32.8<br>`prims_ts` | **1.102**<br>37.4<br>`prims_ts`
| **1.014**<br>391.6<br>`prims_ts` | **1.018**<br>333.7<br>`prims_ts` |
**1.019**<br>244.7<br>`prims_ts` | **1.017**<br>738.6<br>`prims_ts` |
**1.020**<br>444.6<br>`prims_ts` | **1.026**<br>123.7<br>`prims_ts` |
**1.018**<br>421.9<br>`prims_ts` |
| 128 | **1.138**<br>33.6<br>`prims_ts` |
**1.120**<br>41.7<br>`prims_ts` | **1.022**<br>445.2<br>`prims_ts` |
**1.016**<br>486.7<br>`prims_ts` | **1.022**<br>289.3<br>`prims_ts` |
**1.011**<br>980.8<br>`trtllm` | **1.024**<br>514.2<br>`prims_ts` |
**1.044**<br>129.1<br>`prims_ts` | **1.020**<br>446.2<br>`prims_ts` |
| 256 | **1.186**<br>36.0<br>`prims_ts` |
**1.176**<br>43.5<br>`prims_ts` | **1.018**<br>462.1<br>`prims_ts` |
**1.017**<br>548.5<br>`prims_ts` | **1.028**<br>302.5<br>`prims_ts` |
**1.017**<br>1026<br>`prims_ts` | **1.028**<br>524.4<br>`prims_ts` |
**1.113**<br>133.4<br>`prims_ts` | **1.021**<br>456.0<br>`prims_ts` |
| 512 | **1.189**<br>41.5<br>`prims_ts` |
**1.106**<br>46.9<br>`prims_ts` | **1.036**<br>468.4<br>`prims_ts` |
**1.020**<br>555.8<br>`prims_ts` | **1.029**<br>306.0<br>`prims_ts` |
**1.012**<br>1063<br>`prims_ts` | **1.020**<br>533.3<br>`prims_ts` |
**1.211**<br>138.4<br>`prims_ts` | **1.037**<br>466.6<br>`prims_ts` |
| 1024 | **1.320**<br>45.7<br>`prims_ts` |
**1.156**<br>54.7<br>`prims_ts` | **1.047**<br>499.2<br>`prims_ts` |
**1.033**<br>563.4<br>`prims_ts` | **1.047**<br>322.8<br>`prims_ts` |
**1.045**<br>1065<br>`prims_ts` | **1.037**<br>548.7<br>`prims_ts` |
**1.301**<br>155.8<br>`trtllm` | **1.104**<br>488.8<br>`trtllm` |
| 2048 | **1.545**<br>56.8<br>`prims_ts` |
**1.418**<br>59.0<br>`prims_ts` | **1.092**<br>510.0<br>`prims_ts` |
**1.033**<br>596.5<br>`prims_ts` | **1.077**<br>335.7<br>`prims_ts` |
**1.103**<br>1120<br>`prims_ts` | **1.045**<br>575.0<br>`prims_ts` |
**1.770**<br>164.2<br>`trtllm` | **1.269**<br>513.9<br>`prims_ts` |
| 4096 | **1.607**<br>81.0<br>`prims_ts` |
**1.499**<br>77.8<br>`prims_ts` | **1.142**<br>627.6<br>`prims_ts` |
**1.050**<br>617.6<br>`prims_ts` | **1.086**<br>375.0<br>`prims_ts` |
**1.080**<br>1173<br>`prims_ts` | **1.261**<br>664.4<br>`prims_ts` |
**1.829**<br>240.2<br>`prims_ts` | **1.517**<br>634.3<br>`prims_ts` |
| 8192 | **1.665**<br>126.2<br>`prims_ts` |
**1.597**<br>116.2<br>`prims_ts` | **1.285**<br>893.7<br>`prims_ts` |
**1.187**<br>749.3<br>`prims_ts` | **1.464**<br>438.2<br>`prims_ts` |
**1.327**<br>1473<br>`trtllm` | **1.484**<br>917.8<br>`prims_ts` |
**2.272**<br>340.5<br>`prims_ts` | **1.621**<br>1036<br>`prims_ts` |
| 16384 | **1.760**<br>200.0<br>`prims_ts` |
**1.630**<br>186.5<br>`prims_ts` | **1.299**<br>1494<br>`prims_ts` |
**1.311**<br>1083<br>`prims_ts` | **1.461**<br>757.7<br>`prims_ts` |
**1.221**<br>2476<br>`prims_ts` | **1.496**<br>1573<br>`prims_ts` |
**1.973**<br>597.0<br>`prims_ts` | **1.532**<br>1618<br>`prims_ts` |

#### Per-tensor activations, unfused finalize, without localization

87 of 135 cells faster by more than 1% (**bold**), 32 within 1%, 16
slower by more than 1% (*italic*); geometric mean 1.042; lowest 0.912
(Qwen3.8-2.4T M=16384), highest 1.259 (Qwen3.6-35B M=4).

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Super | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.134**<br>10.0<br>`trtllm` | **1.123**<br>9.3<br>`trtllm` |
**1.025**<br>25.2<br>`prims_ts` | **1.088**<br>18.9<br>`trtllm` |
**1.061**<br>18.2<br>`trtllm` | 1.002<br>31.4<br>`prims_ts` |
**1.074**<br>25.6<br>`trtllm` | *0.985*<br>16.5<br>`trtllm` |
*0.962*<br>30.1<br>`trtllm` |
| 2 | **1.140**<br>11.8<br>`trtllm` | **1.202**<br>10.4<br>`trtllm` |
**1.035**<br>38.0<br>`trtllm` | 1.004<br>28.6<br>`prims_ts` |
**1.082**<br>24.7<br>`trtllm` | *0.980*<br>52.3<br>`prims_ts` |
**1.038**<br>40.7<br>`trtllm` | *0.958*<br>21.7<br>`trtllm` |
*0.978*<br>48.1<br>`prims_ts` |
| 4 | **1.176**<br>13.8<br>`trtllm` | **1.259**<br>12.1<br>`trtllm` |
**1.032**<br>62.1<br>`prims_ts` | **1.036**<br>40.6<br>`trtllm` |
**1.040**<br>40.7<br>`prims_ts` | 1.003<br>92.5<br>`prims_ts` |
**1.012**<br>70.4<br>`prims_ts` | *0.972*<br>30.9<br>`trtllm` |
*0.977*<br>82.5<br>`prims_ts` |
| 8 | **1.166**<br>18.9<br>`trtllm` | **1.154**<br>16.6<br>`trtllm` |
**1.014**<br>115.3<br>`prims_ts` | **1.016**<br>71.6<br>`prims_ts` |
**1.024**<br>65.1<br>`prims_ts` | 0.992<br>161.6<br>`trtllm` |
**1.013**<br>130.3<br>`prims_ts` | 0.993<br>45.9<br>`trtllm` |
0.997<br>138.1<br>`prims_ts` |
| 16 | **1.132**<br>23.5<br>`trtllm` | **1.137**<br>23.0<br>`trtllm` |
1.003<br>199.4<br>`trtllm` | **1.011**<br>129.3<br>`prims_ts` |
**1.016**<br>112.2<br>`prims_ts` | 1.006<br>288.9<br>`trtllm` |
**1.021**<br>223.5<br>`trtllm` | 1.003<br>70.7<br>`trtllm` |
1.002<br>230.2<br>`prims_ts` |
| 32 | **1.123**<br>30.0<br>`trtllm` | **1.148**<br>30.1<br>`trtllm` |
1.005<br>308.8<br>`trtllm` | **1.013**<br>226.7<br>`trtllm` |
**1.013**<br>187.4<br>`trtllm` | **1.010**<br>499.8<br>`prims_ts` |
1.010<br>352.1<br>`trtllm` | 0.999<br>102.5<br>`trtllm` |
1.003<br>346.5<br>`prims_ts` |
| 64 | **1.116**<br>32.9<br>`prims_ts` | **1.126**<br>36.5<br>`prims_ts`
| **1.011**<br>391.5<br>`cute_dsl` swap_ab |
**1.016**<br>334.2<br>`trtllm` | **1.015**<br>245.4<br>`trtllm` |
**1.015**<br>740.6<br>`prims_ts` | **1.012**<br>444.8<br>`trtllm` |
0.996<br>124.1<br>`trtllm` | 1.003<br>422.8<br>`trtllm` |
| 128 | **1.131**<br>33.8<br>`cute_dsl` swap_ab |
**1.125**<br>41.0<br>`cute_dsl` swap_ab | 1.005<br>448.3<br>`cute_dsl`
swap_ab | **1.014**<br>487.2<br>`trtllm` |
**1.019**<br>288.6<br>`trtllm` | **1.014**<br>982.3<br>`prims_ts` |
**1.017**<br>513.7<br>`trtllm` | 1.010<br>129.8<br>`trtllm` |
1.008<br>447.3<br>`trtllm` |
| 256 | **1.178**<br>36.1<br>`cute_dsl` swap_ab |
**1.126**<br>42.9<br>`cute_dsl` swap_ab | 1.009<br>465.8<br>`prims_ts` |
**1.011**<br>549.7<br>`trtllm` | **1.023**<br>303.6<br>`prims_ts` |
**1.012**<br>1031<br>`prims_ts` | **1.019**<br>526.9<br>`trtllm` |
**1.025**<br>135.0<br>`trtllm` | **1.016**<br>457.9<br>`prims_ts` |
| 512 | **1.153**<br>40.9<br>`prims_ts` |
**1.125**<br>46.1<br>`prims_ts` | **1.018**<br>476.2<br>`trtllm` |
**1.015**<br>559.2<br>`prims_ts` | **1.017**<br>309.1<br>`prims_ts` |
0.993<br>1069<br>`trtllm` | **1.016**<br>535.9<br>`trtllm` |
**1.037**<br>142.9<br>`cute_dsl` swap_ab | 1.006<br>471.0<br>`cute_dsl`
swap_ab |
| 1024 | **1.093**<br>46.7<br>`cute_dsl` |
**1.135**<br>52.3<br>`cute_dsl` swap_ab | *0.978*<br>517.6<br>`cute_dsl`
swap_ab | **1.017**<br>572.2<br>`trtllm` |
*0.984*<br>331.7<br>`cute_dsl` swap_ab | **1.024**<br>1086<br>`trtllm` |
1.006<br>564.7<br>`prims_ts` | 1.009<br>161.5<br>`cute_dsl` swap_ab |
*0.986*<br>501.2<br>`trtllm` |
| 2048 | **1.117**<br>56.9<br>`cute_dsl` |
**1.059**<br>61.6<br>`cute_dsl` swap_ab | *0.982*<br>535.8<br>`cute_dsl`
swap_ab | 0.994<br>621.8<br>`cute_dsl` | 0.998<br>344.4<br>`cute_dsl`
swap_ab | 1.000<br>1157<br>`cute_dsl` swap_ab |
1.005<br>579.6<br>`cute_dsl` swap_ab | **1.092**<br>173.3<br>`cute_dsl`
| **1.046**<br>521.3<br>`cute_dsl` swap_ab |
| 4096 | **1.250**<br>80.1<br>`cute_dsl` |
**1.144**<br>81.6<br>`cute_dsl` | *0.954*<br>654.8<br>`cute_dsl` |
**1.030**<br>623.3<br>`prims_ts` | 0.991<br>387.7<br>`cute_dsl` |
**1.031**<br>1222<br>`cute_dsl` swap_ab | *0.982*<br>691.7<br>`cute_dsl`
| **1.042**<br>246.0<br>`cute_dsl` | **1.046**<br>665.5<br>`cute_dsl` |
| 8192 | **1.170**<br>128.1<br>`cute_dsl` |
**1.200**<br>124.6<br>`cute_dsl` | **1.088**<br>917.9<br>cuDNN frost |
**1.057**<br>768.8<br>`cute_dsl` | **1.057**<br>475.4<br>`cute_dsl` |
*0.986*<br>1588<br>`cute_dsl` | **1.095**<br>954.2<br>cuDNN frost |
**1.030**<br>356.6<br>`cute_dsl` | **1.065**<br>1065<br>`cute_dsl` |
| 16384 | **1.134**<br>225.0<br>`cute_dsl` |
**1.163**<br>205.1<br>`cute_dsl` | 1.004<br>1595<br>`cute_dsl` |
**1.092**<br>1100<br>cuDNN frost | *0.956*<br>816.7<br>`prims_ts` |
*0.912*<br>2840<br>`prims_ts` | 1.008<br>1620<br>`cute_dsl` |
0.992<br>647.6<br>`cute_dsl` | **1.038**<br>1704<br>`cute_dsl` |

#### Per-tensor activations, fused finalize, without localization

108 of 135 cells faster by more than 1% (**bold**), 21 within 1%, 6
slower by more than 1% (*italic*); geometric mean 1.049; lowest 0.921
(Qwen3.8-2.4T M=16384), highest 1.389 (Qwen3.6-35B M=4).

| M | Qwen3-30B | Qwen3.6-35B | DSV3 | DSV4.1F | GLM-5.3F | Qwen3.8-2.4T
| Muse-Spark | Nemo3-Super | Nemo3-Ultra |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **1.262**<br>9.0<br>`trtllm` | **1.247**<br>8.4<br>`trtllm` |
**1.055**<br>23.6<br>`cute_dsl` swap_ab |
**1.129**<br>17.6<br>`cute_dsl` swap_ab |
**1.119**<br>17.2<br>`cute_dsl` swap_ab | 0.994<br>30.8<br>`cute_dsl`
swap_ab | 1.003<br>25.7<br>`cute_dsl` swap_ab |
**1.015**<br>16.0<br>`trtllm` | 0.993<br>29.2<br>`trtllm` |
| 2 | **1.234**<br>10.5<br>`cute_dsl` swap_ab |
**1.221**<br>9.4<br>`cute_dsl` swap_ab | **1.011**<br>37.7<br>`cute_dsl`
swap_ab | **1.035**<br>27.3<br>`cute_dsl` swap_ab |
**1.072**<br>24.3<br>`cute_dsl` swap_ab | *0.983*<br>51.9<br>`prims_ts`
| **1.019**<br>40.4<br>`cute_dsl` swap_ab | 1.005<br>20.7<br>`trtllm` |
0.995<br>47.2<br>`prims_ts` |
| 4 | **1.241**<br>12.6<br>`cute_dsl` swap_ab |
**1.389**<br>11.0<br>`cute_dsl` swap_ab |
**1.031**<br>62.0<br>`cute_dsl` swap_ab |
**1.031**<br>39.8<br>`cute_dsl` swap_ab |
**1.032**<br>40.3<br>`cute_dsl` swap_ab | 0.997<br>91.9<br>`cute_dsl`
swap_ab | **1.025**<br>69.4<br>`prims_ts` |
**1.015**<br>29.6<br>`trtllm` | 0.991<br>81.2<br>`prims_ts` |
| 8 | **1.127**<br>19.1<br>`cute_dsl` swap_ab |
**1.168**<br>16.4<br>`trtllm` | **1.014**<br>115.4<br>`prims_ts` |
**1.015**<br>71.7<br>`cute_dsl` swap_ab |
**1.029**<br>64.8<br>`prims_ts` | 0.995<br>161.1<br>`trtllm` |
**1.012**<br>130.8<br>`trtllm` | **1.015**<br>44.9<br>`trtllm` |
1.000<br>137.8<br>`prims_ts` |
| 16 | **1.151**<br>23.1<br>`trtllm` | **1.145**<br>22.9<br>`trtllm` |
**1.011**<br>197.9<br>`trtllm` | **1.014**<br>128.8<br>`prims_ts` |
**1.017**<br>112.5<br>`prims_ts` | 1.007<br>288.7<br>`trtllm` |
**1.020**<br>223.6<br>`trtllm` | **1.016**<br>69.9<br>`trtllm` |
**1.015**<br>229.2<br>`trtllm` |
| 32 | **1.124**<br>30.0<br>`trtllm` | **1.111**<br>31.1<br>`trtllm` |
1.008<br>307.7<br>`trtllm` | **1.014**<br>226.5<br>`trtllm` |
**1.016**<br>186.8<br>`trtllm` | 1.010<br>500.0<br>`prims_ts` |
1.010<br>352.1<br>`trtllm` | 1.009<br>101.6<br>`trtllm` |
**1.011**<br>345.4<br>`trtllm` |
| 64 | **1.115**<br>32.9<br>`prims_ts` | **1.100**<br>37.5<br>`prims_ts`
| **1.017**<br>390.5<br>`trtllm` | **1.017**<br>333.7<br>`trtllm` |
**1.014**<br>245.5<br>`trtllm` | **1.016**<br>739.5<br>`prims_ts` |
**1.012**<br>444.8<br>`trtllm` | 1.002<br>123.3<br>`trtllm` |
1.006<br>421.6<br>`trtllm` |
| 128 | **1.147**<br>33.7<br>`prims_ts` |
**1.125**<br>41.4<br>`prims_ts` | **1.015**<br>446.4<br>`trtllm` |
**1.017**<br>485.9<br>`trtllm` | **1.017**<br>289.2<br>`trtllm` |
**1.011**<br>982.7<br>`prims_ts` | **1.021**<br>511.5<br>`trtllm` |
**1.017**<br>128.9<br>`trtllm` | **1.012**<br>445.5<br>`trtllm` |
| 256 | **1.185**<br>36.0<br>`prims_ts` |
**1.178**<br>43.7<br>`prims_ts` | **1.019**<br>461.4<br>`prims_ts` |
**1.013**<br>548.6<br>`trtllm` | **1.029**<br>302.0<br>`prims_ts` |
**1.020**<br>1023<br>`prims_ts` | **1.019**<br>526.8<br>`trtllm` |
**1.042**<br>132.7<br>`trtllm` | **1.021**<br>456.0<br>`prims_ts` |
| 512 | **1.101**<br>41.4<br>`cute_dsl` |
**1.110**<br>46.6<br>`prims_ts` | **1.034**<br>468.5<br>`trtllm` |
**1.021**<br>555.7<br>`prims_ts` | **1.025**<br>307.4<br>`prims_ts` |
0.997<br>1064<br>`trtllm` | **1.022**<br>532.7<br>`trtllm` |
**1.081**<br>139.1<br>`trtllm` | **1.024**<br>466.3<br>`trtllm` |
| 1024 | **1.053**<br>45.6<br>`cute_dsl` |
**1.086**<br>54.8<br>`prims_ts` | **1.018**<br>496.3<br>`cute_dsl` |
**1.032**<br>564.3<br>`trtllm` | **1.044**<br>321.4<br>`cute_dsl` |
**1.032**<br>1065<br>`cute_dsl` | **1.020**<br>557.3<br>`cute_dsl` |
**1.084**<br>155.3<br>`cute_dsl` | **1.017**<br>485.7<br>`trtllm` |
| 2048 | **1.037**<br>55.9<br>`cute_dsl` |
**1.089**<br>59.5<br>`cute_dsl` | **1.027**<br>511.2<br>`cute_dsl` |
1.009<br>601.0<br>`cute_dsl` | **1.025**<br>336.1<br>`cute_dsl` |
1.008<br>1119<br>`cute_dsl` | 1.002<br>579.8<br>`cute_dsl` |
**1.067**<br>166.4<br>`cute_dsl` | **1.037**<br>517.8<br>`cute_dsl` |
| 4096 | **1.127**<br>79.2<br>`cute_dsl` |
**1.074**<br>76.8<br>`cute_dsl` | *0.982*<br>633.4<br>`cute_dsl` |
**1.015**<br>615.5<br>`cute_dsl` | *0.983*<br>377.8<br>`cute_dsl` |
**1.033**<br>1187<br>`cute_dsl` | **1.089**<br>673.6<br>`cute_dsl` |
**1.094**<br>230.5<br>`cute_dsl` | **1.065**<br>653.5<br>`cute_dsl` |
| 8192 | **1.061**<br>122.9<br>`cute_dsl` |
**1.173**<br>111.4<br>`cute_dsl` | **1.048**<br>874.1<br>`cute_dsl` |
**1.094**<br>740.7<br>`cute_dsl` | **1.065**<br>440.3<br>`cute_dsl` |
**1.075**<br>1519<br>cuDNN frost | **1.064**<br>928.7<br>`cute_dsl` |
0.994<br>341.9<br>`cute_dsl` | *0.988*<br>1048<br>`cute_dsl` |
| 16384 | **1.106**<br>197.2<br>`prims_ts` |
**1.137**<br>182.0<br>`cute_dsl` | **1.015**<br>1517<br>`prims_ts` |
**1.066**<br>1053<br>`cute_dsl` | *0.971*<br>760.8<br>`prims_ts` |
*0.921*<br>2634<br>`prims_ts` | **1.034**<br>1584<br>`cute_dsl` |
**1.035**<br>593.4<br>`cute_dsl` | **1.053**<br>1622<br>`cute_dsl` |

</details>


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

## Summary by CodeRabbit

* **New Features**
* Added experimental Firefly MoE support for SM107 (Rubin), including
optional split or copied weight layouts and locality-aware scheduling.
* Added SM107 execution options for direct and grouped GEMMs, with
scheduling tuned for batch size, routing, and weight layout.
* Added an optional weight-localization setting when preparing Firefly
weights; localization remains disabled by default.
* **Bug Fixes**
* Improved routing and workspace handling across supported execution
paths.
* **Documentation**
* Updated architecture support and weight-localization guidance, and
corrected cache-policy instructions.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@ant…

### [b3ebfaa](https://github.com/flashinfer-ai/flashinfer/commit/b3ebfaa02b87d09064aadbd7327ad9ce665dcf94)

- **作者**: Brian K. Ryu
- **时间**: 2026-12-03T05:14:47Z
- **提交信息**: feat(batch_invariant): the batch-invariant fp8-block MoE backend of the unified MoELayer extends to DeepSeek fp8 (BatchInvariantFp8BlockConfig) (#10256)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

The fp8 block-scale MoE PR of the batch-invariant series. It adds the
quantization pair **DeepSeekFp8 x DeepSeekFp8** to the fp8-block backend
of the unified `MoELayer`, `BatchInvariantFp8BlockConfig` (`backend_key
= "batch_invariant_fp8_block"`, the MXFP8 PR's config, which serves
MXFP8 x MXFP8): as TRTLLM-Gen's `TrtllmFp8BlockConfig` /
`trtllm_fp8_block`, one config and one key serve the fp8 formats with
block scales and the pair of `QuantConfig` selects the class family and
its runner (`BatchInvariantFp8BlockRunner.implementation(pair)`:
`BatchInvariantDeepSeekFp8Runner` for this pair,
`BatchInvariantMxfp8Runner` for MXFP8). `prepare_weights` /
`prepare_activations` take `quant` and dispatch on the pair,
`from_trtllm_view` takes the DeepSeek pair; a pair the backend does not
serve is not admitted by the layer and is refused by the three with
`BatchInvariantUnsupportedError` naming the pairs served and no other.
The backend is named explicitly through `BackendOptions` and is never a
default candidate.

```python
from flashinfer.fused_moe import (BackendOptions, BatchInvariantFp8BlockConfig, ExpertConfig, MoEActivationPack, MoEConfig,
                                  MoELayer, MoEWeightPack, QuantConfig, QuantFormat, RoutingConfig, SwiGLU)
from flashinfer.fused_moe.api import RoutingInputMode, RoutingMethodType

quant = QuantConfig(weight=QuantFormat.DeepSeekFp8, activation=QuantFormat.DeepSeekFp8)
cfg = MoEConfig(routing=RoutingConfig(num_experts=E, top_k=k, method=RoutingMethodType.Renormalize), quant=quant,
                experts=ExpertConfig(intermediate_size=I), activation=SwiGLU(), backend=BackendOptions((BatchInvariantFp8BlockConfig(),)))
layer = MoELayer(cfg)
weights = MoEWeightPack()
weights.prepare_for("batch_invariant_fp8_block", BatchInvariantFp8BlockConfig.prepare_weights(
    w1, w2, quant=quant, num_local_experts=E, hidden_size=H, intermediate_size=I, activation=SwiGLU()))  # experts quantized here, one at a time
xq, sx = BatchInvariantFp8BlockConfig.prepare_activations(x, quant=quant)   # e4m3 [T, H], fp32 [H / 128, T]: the DeepSeek pack
out = layer(MoEActivationPack(xq, sx, routing_input_mode=RoutingInputMode.FromLogits, routing_logits=logits), weights)
```

**What is promised.** (R1) two runs give the same bits; (R2) a token's
bits do not change with the batch (alone, in another batch, permuted, in
any sub-batch, with any load on its experts); (R3) every record of the
grouped block-scale space and of the swapped decode space, both
requantization spellings, every persistent-grid size and every SM count
give the same bits, so the autotuner may pick any of them; (R4) the
three routing input modes and the two pack forms agree on their inputs.
The dataflow is stated in Lean (`BIKernels/FP8BlockQuant.lean` for the
quantizer class at both radices, `BIKernels/MoEFp8Bs.lean` for both MoE
classes, the generated `MoEFp8BsCases.lean`; `lake exe fp8bsconformance`
prints the terms the generator test compares; the axiom policy holds)
and the CPU model is bit-exact; the classes are checked against that
model only (the plausibility test against FlashInfer's torch block-fp8
reference is an observation). Nothing is promised relative to
FlashInfer's other block-fp8 MoE backends.

**Numerics.** The classes are exact: both quantizations are the
`fp8bs.quant` chain (the block amax, `s = fmax(amax / 448, 1e-12)`, one
correctly rounded reciprocal, one saturating RNE conversion per element;
a NaN element gives the NaN code in its block and nothing else moves),
the block scales are multiplied into the promotion of the instruction's
fold, GEMM1's chain is the bf16 backend's declared sequence with every
step correctly rounded and one bf16 rounding, the intermediate's
requantization is the same chain (fused into GEMM1's epilogue on the
whole-block tiles, or the standalone pass over the bf16 rows: one term,
two placements, the same bytes), GEMM2 converts once and the combine is
the slot-order fp32 fold. No SFU table enters the bits and the fp8
instruction folds the same 32 elements on every part (four steps per
128-wide block, one per 32-wide block), so these classes have no
architecture dimension: the same bits on SM100, SM103 and SM107.

**Contract.** Weights: `prepare_weights` takes the canonical `w1 [E, 2I,
H]` (rows `[up, gate]`) or `[E, I, H]` for the ungated activations and
`w2 [E, H, I]`, bf16 or a wider floating dtype, CPU-resident or on the
device, and quantizes the experts one at a time into the pack on
`device` (the weights' by default; a CUDA device, refused by name
otherwise), each expert's slice moved and cast right before its
quantization and its gated rows interleaved per expert, so the peak
memory beyond the inputs is the pack plus one expert's temporaries
(pinned for contiguous, strided, CPU bf16, fp32 and CPU fp32 inputs); a
supplied `num_local_experts` / `hidden_size` / `intermediate_size` that
disagrees with the weights is refused naming the dimension before any
view is built (the check is shared with the MXFP8 pair); a weight whose
block scale is not finite (an infinite element) is refused naming the
expert. `from_trtllm_view(view, quant=, device=)` takes FlashInfer's
DeepSeek view (`TrtllmFp8BlockConfig.prepare_weights`) as given, its
codes interleaved into the pack per expert and its block scales copied
and refused unless finite, positive and normal, the block read off their
shape. The view names its pair (`quant = "deepseek_fp8"`) and its block;
a view without either key or of another pair is declined by the layer's
candidate filter and refused by the runner driven directly, naming the
key. Activation pack (`MoEActivationPack`; anything else raises, nothing
falls back):

| `hidden_states_q` | `hidden_states_scale` | `per_token_scale` |
|---|---|---|
| e4m3 `[T, H]` (`float8_e4m3fn`), rows 16-byte aligned | fp32 `[H /
block, T]` (the DeepSeek layout
`TrtllmFp8BlockConfig.prepare_activations` and this config's produce),
16-byte aligned, taken as given: a `[T, H / block]` tensor, rows of
another count, a 3-D or flat tensor and another dtype are refused with
the mode's error naming the layout, never transposed; a strided tensor
of the layout is copied once (a placement) | none: the flag and a pack
scale are refused |
| bf16 `[T, H]`, rows 16-byte aligned (the raw rows: the pack contract's
encoding of a DeepSeek fp8 backend that quantizes internally) | none (a
scale with bf16 rows is refused): the class quantizes the rows by its
own chain in one launch with its permutation plan (`PlanQuantKernel`),
or by the standalone quantizer when the plan is the route + plan
launch's | none |

`H` and `I` positive multiples of 128, `1 <= top_k <= min(E, 16)`, `E <=
1024`; the output bf16 `[T, H]`; `T = 0` gives the empty output for
either pack form and any empty scale tensor, with no record consulted.
Refused with the mode's error, at construction or at the call:
`do_finalize=False` (the slot-order combine is part of the class),
expert-parallel shards (`local_expert_offset` / `local_num_experts`, by
name), fused shared experts, `QuantConfig(swizzled_scale_factors=True)`
(the fp32 scales have one layout) and `per_token_scale`, a routing term
the from-logits mode has no class for (deferred to the from-logits call,
raised afresh each time: pre-routed layers build under any
`RoutingConfig`), expert groups with a method other than DeepSeekV3 from
logits, a group shape outside the rule, weights prepared for another
activation, a CPU tensor, another architecture, and every buffer the
kernels write or the plan's map they read sized on the host before any
kernel is fetched (an output of another shape, scale tensors of another
shape or layout, weight scales that do not tile the weight, the gather
form's slot map shorter than the live rows).


**Attribution.** The kernels of this pair took optimisation ideas from
the package's other MoE backends, each adopted as a placement of the
class's dataflow (the same bits, placed as those kernels place theirs):
the swapped-AB decode records as ranked members of the dispatcher's
space, with the 64-row weight tile, follow Prims-TS (the open
counterpart of TRTLLM-Gen's MoE GEMMs: its DeepSeek body runs 64 weight
rows; its swap-AB low-latency templates and tile-N ladder) and
TRTLLM-Gen's block-fp8 decode tactics; the fused activation and block
requantization in GEMM1's epilogue follows Prims-TS's fused activation
and TRTLLM-Gen's block-fp8 contract, whose surface this backend mirrors;
the routed gather of the rows with their scale columns in one launch
follows TRTLLM-Gen's routed-token layouts; the PDL wait / trigger
placement and the launch's tile bound on the persistent grid follow
Prims-TS and TRTLLM-Gen. From the bf16 and fp8 backends it reuses the
shared placements as they are: the routing term and the route + plan
launch, the ranking contract, the slot-order combine, the capture-time
rule for the routing constants and the swapped body's gather form (the
bf16 backend's TMA gather4 of the token rows through the plan's map,
here with the producer's scale ring on the unpermuted scale columns).
The design-notes comment above the config in
`flashinfer/fused_moe/api.py` records the same.

### Performance

The batch-invariant class against every existing backend of the DeepSeek
fp8 block pair in the unified `MoELayer` on the part (TRTLLM-Gen
block-fp8, `trtllm_fp8_block_routed`; prims-TS on SM100). **untuned**
(each backend's first pick in a process that never autotunes) and
**autotuned** (a fresh layer per cell after one `autotune(True)` at the
batch size); five models (Qwen3-30B, Qwen3-235B, Mixtral 8x7B,
DeepSeek-V3, Nemotron-3 30B) at T = 1, 4, 16, 64, 256, 1024, 4096,
16384; cold L2, exclusive GPU; CUDA-event brackets over sixteen batched
replays at T <= 16, CUDA-graph replay above; the batch-invariant class's
bits asserted at every cell. Ratio = the fastest existing backend of the
cell / the batch-invariant class (> 1: the batch-invariant class is
faster), geomean over the regime's cells, the backend named with the
cell count.

GPU: Rubin NVL4 (sm_107, 212 SMs), measured at the campaign head
3663b5863 of this branch; the heads since changed no kernel body of this
class (its bits are pinned by the suite at every record, form and plan),
so the tables were not re-timed. The class is slower than TRTLLM-Gen's
block-fp8 runner at decode from logits on Rubin (0.93-0.94) and at T = 1
pre-routed (0.93-0.96; Frost low-latency is faster still at T = 1 on
Qwen3-30B and Nemotron-3, 0.65-0.72); it is faster from the mid regime
on. TRTLLM-Gen's block-fp8 backend takes `SwiGLU` only, so Nemotron-3
(ReLU2) enters no ratio. The B200 (sm_100) column was measured at the
pre-lever head 237de3289 only (untuned pre-routed over the five models,
the other three passes over Qwen3-30B / DeepSeek-V3 / Mixtral): decode
0.96 / 0.88 / 0.93 / 0.85, mid 1.21 / 1.20 / 1.01 / 1.00, prefill 1.84 /
1.73 / 1.48 / 1.58 (untuned A / untuned B / autotuned A / autotuned B);
the shipped head's B200 pass was not taken. The per-shape tables with
the absolute times, the refusals, the bit checks, the 32-wide class
against the 128-wide one and the campaign's kernel-level A/Bs are in
`pr-drafts/bi-moe-06-fp8-blockscale.pr-body.appendix.md` of the author's
notes.

| regime | Rubin (sm_107), untuned, pre-routed | Rubin (sm_107),
untuned, from logits | Rubin (sm_107), autotuned, pre-routed | Rubin
(sm_107), autotuned, from logits |
|---|---|---|---|---|
| decode (T <= 16) | 0.99 (trtllm_fp8_block_routed, 14 cells) | 0.94
(trtllm_fp8_block_routed, 12 cells) | 0.98 (trtllm_fp8_block_routed, 14
cells) | 0.93 (trtllm_fp8_block_routed, 12 cells) |
| mid (64..1024) | 1.29 (trtllm_fp8_block_routed, 12 cells) | 1.25
(trtllm_fp8_block_routed, 12 cells) | 1.08 (trtllm_fp8_block_routed, 12
cells) | 1.04 (trtllm_fp8_block_routed, 12 cells) |
| prefill (>= 4096) | 1.81 (trtllm_fp8_block_routed, 8 cells) | 1.78
(trtllm_fp8_block_routed, 8 cells) | 1.64 (trtllm_fp8_block_routed, 8
cells) | 1.62 (trtllm_fp8_block_routed, 8 cells) |
| all | 1.26 (trtllm_fp8_block_routed, 34 cells) | 1.23
(trtllm_fp8_block_routed, 32 cells) | 1.14 (trtllm_fp8_block_routed, 34
cells) | 1.11 (trtllm_fp8_block_routed, 32 cells) |

The 32-wide class (`deepseek_fp8_block_size=32`) is format support and
slower than the 128-wide class through the layer: 1.1-1.3x its time at
decode and 2-7x at prefill on Rubin (four promotions per smem stage); no
existing backend on this tree serves 32x32 DeepSeek blocks, so it enters
no ratio.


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

* **New Features**
* Added batch-invariant MoE support for DeepSeek FP8 weights and
activations, with 128- and 32-element block-scale options.
* Added block-scaled weight preparation and import, including canonical
TRT-LLM views, activation quantization, and fused MoE execution.
* Added support for routing modes, CUDA graph capture and replay, and
automatic tactic selection.
* Extended the batch-invariant FP8 backend to support both MXFP8 and
DeepSeek FP8 quantization pairs.
* **Documentation**
* Documented supported layouts, shape and routing limits, numerical
behavior, and configuration constraints for block-scale options.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [ad03a35](https://github.com/flashinfer-ai/flashinfer/commit/ad03a35d8dddf9b949d67e964f043597705b8c06)

- **作者**: Yue Weng
- **时间**: 2026-12-03T03:44:02Z
- **提交信息**: perf(attn_scores): optimize selective MQA TopK for prefill and support more models (indexer-throwaway topk) (#10017)

Co-work with @Wong4j and @rosenrodt. Prefixes work:
https://github.com/flashinfer-ai/flashinfer/pull/7325

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR extends the experimental `FP8MQATopKWrapper` for prefill with
contiguous K storage.

- **Models.** Kimi-K3.1-Pro shares the H32, TopK-2048 policy with
GLM-5.3. DS-V4.1-Flash ordinary layers select 512 tokens from compressed
K. The publisher also selects up to 2,048 blocks per query. The consumer
scores keys in those blocks and returns request-local token indices.
- **Selection.** For long sequences, K1 samples scores, K2 filters
candidates during GEMM, K3 selects from those candidates and K4 recovers
rows requiring exact rescoring. Short sequences can use exhaustive
selection. Consumer K1 validates candidate blocks on every replay.
- **Ties and ordering.** `deterministic=True` favors smaller indices at
the cutoff and treats NaNs as negative infinity. `sort=True` orders
valid indices ascending with trailing −1 padding. Both flags are
independent construction options and default to false.
- **Batched requests.** Pass packed Q and K with per-request prefixes.
K1–K4 run on the caller’s stream. CTAs share the query grid, and each
request has its own candidate and output rows. Requests may have
different lengths or no queries.
- **Match the DeepGEMM input format.** `run_scaled(q, kv, weights)`
accepts the same FP8, MXFP8 and MXFP4 payloads and scales.
`prepare_pool(kv)` binds the same storage. Use `plan_ranges` for causal
bounds expressed in packed physical K rows, or `plan` for original-token
prefixes. Output indices are request-local.

### API and CUDA Graph lifecycle

The example uses DS-V3.2 with FP8 inputs. Other models follow the same
sequence with their own head count, TopK, KV compression ratio and
precision.

```python
import torch
from flashinfer.attn_scores import FP8MQATopKWrapper

# Create the wrapper before capture. This DS-V3.2 configuration fits two requests and 4,096 total Q rows.
topk = FP8MQATopKWrapper(
    device="cuda", num_heads=64, top_k=2048, compression_ratio=1,
    max_batch_size=2, max_chunk_size=4096, max_context_length=65536,
    qkv_dtype="fp8", weights_dtype=torch.float32, logits_dtype=torch.float32,
    math_mode="relu_strict",
)

# The framework supplies a list of (q, kv, weights) per layer, where kv = (k, k_scale).
# Q is FP8[4096, 64, 128]. The FP32[4096, 64] weights include the Q scale.
# Each layer has a contiguous FP8[131072, 128] K pool with one FP32 scale per key row.
outputs = []
for q, kv, weights in layers:
    topk.prepare_pool(kv)  # Bind each K/scale address pair once.
    outputs.append(torch.empty((4096, 2048), dtype=torch.int32, device="cuda"))

# Both requests have 2,048 Q rows. Their KV lengths are 32,768 and 65,536 original tokens.
qo_indptr = torch.tensor([0, 2048, 4096], dtype=torch.int32, device="cuda")
kv_indptr = torch.tensor([0, 32768, 98304], dtype=torch.int32, device="cuda")

def prefill_step():
    topk.plan(qo_indptr, kv_indptr, num_query_rows=4096)  # Compute causal bounds once for all layers in this step.
    for (q, kv, weights), out in zip(layers, outputs):
        topk.run_scaled(q, kv, weights, out=out)  # Reuse the bounds and keep this layer’s output.

prefill_step()  # Warm up every layer before capture.
graph = torch.cuda.CUDAGraph()
with torch.cuda.graph(graph):
    prefill_step()

# Write the next prefixes in place. Update Q, K, scales and weights at their captured addresses as needed.
qo_indptr.copy_(next_qo_indptr)
kv_indptr.copy_(next_kv_indptr)
graph.replay()
```

Each output holds request-local int32 token indices with `-1` padding. A
separate `out` retains each layer’s results. Omit it to reuse the
wrapper’s output buffer when the next operation consumes the indices
before the next layer. For MXFP8 and MXFP4, pass `q_input=(q, q_scale)`.
MXFP4 Q and K accept int8 or uint8 storage. Both execution methods and
pool preparation accept packed int32 MX key scales without copying.

Keep the wrapper, graph and bound tensors alive through replay. Prefix
values can change within the captured capacity and tensor shapes. Read
`topk.error` and `topk.repair_error` outside the graph.

Layers can share a wrapper when their configuration and request layout
match. DS-V4.1-Flash ordinary, publisher and consumer paths use separate
wrappers. Plan each active wrapper once per step and pass
`candidate_blocks` to consumer calls. If the framework already provides
causal intervals in packed physical K rows, call `plan_ranges` once
outside the layer loop. After the first eager call with external ranges,
fetch `input_buffers()` again to write directly to `starts[:Q]` and
`ends[:Q]`.



### Supported configurations

| Model / path | Heads | Token<br>TopK | KV ratio | Captured<br>Q/K |
Supported<br>Q/K | Weights | Logits | Head<br>reduction |
| --------------------------------------- | ----: | ------------: |
-------: | --------------- | -------------------- | ---------- |
------------------- | --------------------------------- |
| Kimi-K3.1-Pro | 32 | 2048 | 1 | FP8 | FP8, MXFP8,<br>MXFP4 | FP32,
BF16 | FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |
| DS-V4.1-Flash | 32 | 512 | 2 | MXFP4 | FP8, MXFP8,<br>MXFP4 | FP32,
BF16 | FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |
| DS-V4.1-Flash<br>(publisher / consumer) | 32 | 512 | 1 | MXFP4 | MXFP4
| FP32, BF16 | FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |
| DS-V3.2 | 64 | 2048 | 1 | FP8 | FP8, MXFP8,<br>MXFP4 | FP32, BF16 |
FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |
| Qwen3.8-Flash-Next | 4 | 512 | 4 | FP8 | FP8, MXFP8,<br>MXFP4 | FP32,
BF16 | FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |
| GLM-5.3-Flash | 32 | 512 | 4 | FP8 | FP8, MXFP8,<br>MXFP4 | FP32, BF16
| FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |
| DS-V4-Flash | 64 | 512 | 4 | FP8, MXFP4 | FP8, MXFP8,<br>MXFP4 | FP32,
BF16 | FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |
| DS-V4-Pro | 64 | 1024 | 4 | FP8, MXFP4 | FP8, MXFP8,<br>MXFP4 | FP32,
BF16 | FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |
| GLM-5.3 | 32 | 2048 | 1 | FP8 | FP8, MXFP8,<br>MXFP4 | FP32, BF16 |
FP32, FP16,<br>BF16 | FP32, native BF16,<br>native FP16 |

- **Reduction modes.** Ordinary FP8/MXFP4 defaults to `relu_fast`. MXFP8
and the two MXFP4 candidate-block paths default to `relu_strict` and
reject `relu_fast`. In `relu_fast`, weights must be finite and nonzero
magnitudes must be at least `2**-125`. For MXFP4, this mode also limits
each Q and K scale byte to 159.
- **Ranking precision.** `logits_dtype` sets the ranking precision.
H32/K2048 strict FP8 can use FP32 intermediate storage. Full-domain
DS-V4.1-Flash MXFP4 with native BF16 reduction can use BF16 internally.
Deterministic selection preserves ties introduced by conversion to the
requested precision.
- **Query rows.** Single-request token-only plans can shorten K1–K3 to
the supplied Q extent. Batched plans use device prefixes to locate each
query row’s KV interval during graph replay.
- **Qwen inputs.** Explicit Qwen selection requires head weights equal
to `1/sqrt(128)` rounded to the selected weight dtype, and unit FP8 K
scales. Shape-only H4 selection uses the general input contract.

### Performance

- **Benchmark config** — Single-request prefill on NVIDIA B200, with
4,096 or 8,192 query rows and KV buckets from 8K to 1M. The full matrix
covers 9,024 configurations, 935,172 configuration–request pairs and
1,766,118 timed replays.
- **Real inputs** — We sample distinct requests in rotation from
InfiniteBench, LongBench v2 and SWE-bench Oracle. Each configuration
targets **120 requests**. Reported latencies are arithmetic means over
those requests. All 6,768 configurations from 8K through 256K reached
120.
- **Long-context sample size** — The remaining 2,256 configurations used
every eligible request and averaged **54.53 requests per
configuration**. The 512K average was 70.47 (range 69–73), and the 1M
average was 38.59 (range 38–41).
- **KV length** — Full-domain and publisher buckets include Q. Consumer
buckets use the request’s history length and keep block IDs in the
original key space. The detailed results give physical K rows and
distinguish native from requantized inputs.
- **Baselines.** FlashInfer dense/sparse MQA and DeepGEMM score the
configurations each supports. TensorRT-LLM GVR V2 (`2c9473ea8b`) selects
TopK at the requested logits precision. Single-request timing passes the
full Q extent to each producer. The memory experiment below splits Q
into chunks to bound live logits.
- **Timing** — Each method runs three warmups and one CUPTI-timed CUDA
Graph replay per request. Before each replay, a read of twice the L2
capacity evicts cached data. Graphs are reused across requests with the
same layout.
- **Timing scope** — Paired methods run on the same physical GPU. The
measured span includes scoring, required conversions, selection and
candidate-block work. Input staging, graph capture and warmup run
outside that span.
- **Summary speedup** — For native encodings, each PR #7325, FlashInfer
MQA and DeepGEMM column reports the geometric mean of baseline latency /
Throwaway TopK latency over matched requests at supported
configurations. Above 1.00× favors Throwaway TopK. “Worse speedup” is
the lowest single-request ratio and can reflect single-replay
variability.

- **vLLM fused** — This comparison covers ordinary layers with FP8 Q/K,
FP32 weights and FP32 logits. Each speedup divides vLLM latency by the
paired Throwaway latency from the same run. The DS-V4.1-Flash FP8 rows
use requantized inputs with power-of-two key scales and query scales
folded into the weights. A dagger (†) marks a forced launch, shown only
for individual configurations. [vLLM PR
#60618](https://github.com/vllm-project/vllm/pull/60618)

#### Validation and planning costs

- **Rounding checks** — Separate correctness tests check the FP32
producer around FP16/BF16 rounding boundaries and verify exact TopK on
the rounded scores.
- **Native reduction checks** — Separate native-reduction checks compare
the TopK score multiset on selected rows against an independent FP8
Tensor Core GEMM with FP32 accumulation.
- **Planning cost** — For a single-request token-only plan with capacity
`C` and `0 < R < C` supplied rows, `plan()` fills unused output rows
with −1. It writes `4 × (C − R) × top_k` bytes plus `4 × (C − R)` bytes
per distinct candidate-count buffer, outside per-layer replay timing.
- **Planning example** — With `C=8192` and `top_k=2048`, the output fill
writes 32 MiB for 4,096 supplied rows and nearly 64 MiB for one row.

#### Speedup summary

The two fused columns group by Q and weight dispatch-eligible KV
configurations equally after taking the geometric mean within each
configuration. Parentheses give the lowest single-request speedup.

| Model / path | Q | Speedup<br>(PR #7325<br>/ Throwaway TopK) |
Speedup<br>(FI dense/sparse<br>+ TRT GVR V2<br>/ Throwaway TopK) |
Speedup<br>(DeepGEMM<br>+ TRT GVR V2<br>/ Throwaway TopK) | fused /
Throwaway<br>relu_fast | fused / Throwaway<br>relu_strict |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Kimi-K3.1-Pro / ordinary | 4096 | — | 1.51×<br>(worse speedup: 0.99×)
| 1.37×<br>(worse speedup: 0.99×) | 1.45×<br>(worse speedup: 1.10×) |
1.46×<br>(worse speedup: 1.09×) |
| Kimi-K3.1-Pro / ordinary | 8192 | — | 1.57×<br>(worse speedup: 1.01×)
| 1.40×<br>(worse speedup: 1.02×) | 1.33×<br>(worse speedup: 1.03×) |
1.32×<br>(worse speedup: 1.04×) |
| DS-V4.1-Flash / consumer | 4096 | — | 1.35×<br>(worse speedup: 0.74×)
| 1.34×<br>(worse speedup: 0.74×) | — | — |
| DS-V4.1-Flash / consumer | 8192 | — | 1.38×<br>(worse speedup: 0.76×)
| 1.37×<br>(worse speedup: 0.76×) | — | — |
| DS-V4.1-Flash / ordinary | 4096 | — | 1.65×<br>(worse speedup: 1.00×)
| 1.55×<br>(worse speedup: 0.84×) | — | — |
| DS-V4.1-Flash / ordinary · MXFP4→FP8 | 4096 | — | — | — |
1.37×<br>(worse speedup: 0.91×) | 1.23×<br>(worse speedup: 0.78×) |
| DS-V4.1-Flash / ordinary | 8192 | — | 1.75×<br>(worse speedup: 1.04×)
| 1.64×<br>(worse speedup: 0.93×) | — | — |
| DS-V4.1-Flash / ordinary · MXFP4→FP8 | 8192 | — | — | — |
1.30×<br>(worse speedup: 0.84×) | 1.19×<br>(worse speedup: 0.73×) |
| DS-V4.1-Flash / publisher | 4096 | — | 1.48×<br>(worse speedup: 1.01×)
| 1.56×<br>(worse speedup: 0.99×) | — | — |
| DS-V4.1-Flash / publisher | 8192 | — | 1.57×<br>(worse speedup: 1.10×)
| 1.64×<br>(worse speedup: 0.96×) | — | — |
| DS-V3.2 / ordinary | 4096 | 1.07×<br>(worse speedup: 0.83×) |
1.50×<br>(worse speedup: 1.05×) | 1.34×<br>(worse speedup: 1.00×) | — |
— |
| DS-V3.2 / ordinary | 8192 | 1.07×<br>(worse speedup: 0.62×) |
1.53×<br>(worse speedup: 1.14×) | 1.37×<br>(worse speedup: 1.07×) | — |
— |
| Qwen3.8-Flash-Next / ordinary | 4096 | 1.09×<br>(worse speedup: 0.92×)
| — | 1.81×<br>(worse speedup: 0.95×) | — | — |
| Qwen3.8-Flash-Next / ordinary | 8192 | 1.12×<br>(worse speedup: 0.92×)
| — | 1.97×<br>(worse speedup: 1.02×) | — | — |
| GLM-5.3-Flash / ordinary | 4096 | 1.05×<br>(worse speedup: 0.88×) |
1.56×<br>(worse speedup: 0.89×) | 1.43×<br>(worse speedup: 0.90×) |
1.45×<br>(worse speedup: 1.31×) | 1.33×<br>(worse speedup: 1.09×) |
| GLM-5.3-Flash / ordinary | 8192 | 1.06×<br>(worse speedup: 0.82×) |
1.66×<br>(worse speedup: 0.96×) | 1.51×<br>(worse speedup: 0.95×) |
1.34×<br>(worse speedup: 1.10×) | 1.23×<br>(worse speedup: 0.95×) |
| DS-V4-Flash / ordinary | 4096 | 1.04×<br>(worse speedup: 0.82×) |
1.53×<br>(worse speedup: 1.14×) | 1.35×<br>(worse speedup: 0.77×) | — |
— |
| DS-V4-Flash / ordinary | 8192 | 1.03×<br>(worse speedup: 0.80×) |
1.59×<br>(worse speedup: 1.10×) | 1.40×<br>(worse speedup: 0.80×) | — |
— |
| DS-V4-Pro / ordinary | 4096 | 1.09×<br>(worse speedup: 0.61×) |
1.51×<br>(worse speedup: 0.98×) | 1.33×<br>(worse speedup: 0.71×) | — |
— |
| DS-V4-Pro / ordinary | 8192 | 1.03×<br>(worse speedup: 0.79×) |
1.58×<br>(worse speedup: 1.14×) | 1.38×<br>(worse speedup: 0.75×) | — |
— |
| GLM-5.3 / ordinary | 4096 | 1.05×<br>(worse speedup: 0.75×) |
1.51×<br>(worse speedup: 0.97×) | 1.36×<br>(worse speedup: 0.97×) |
1.39×<br>(worse speedup: 1.04×) | 1.40×<br>(worse speedup: 1.06×) |
| GLM-5.3 / ordinary | 8192 | 1.06×<br>(worse speedup: 0.83×) |
1.58×<br>(worse speedup: 1.02×) | 1.41×<br>(worse speedup: 1.02×) |
1.28×<br>(worse speedup: 1.01×) | 1.27×<br>(worse speedup: 1.05×) |

- **PR #7325 comparison** — Across 212,288 native-encoding
configuration–request pairs for the six shared models, Throwaway TopK
achieved a 1.06× geometric mean speedup (5.6% lower latency). [PR
#7325](https://github.com/flashinfer-ai/flashinfer/pull/7325)

#### Results for every configuration

`prefill_benchmark_by_model_full.xlsx` lists mean latencies and paired
speedups for all 9,024 configurations, with one worksheet per model. The
tables below show one representative precision per path.

| Model | Configurations | Worksheet |
| --- | ---: | --- |
| Kimi-K3.1-Pro | 1,056 | `Kimi-K3.1-Pro` |
| DS-V4.1-Flash | 1,632 | `DS-V4.1-Flash` |
| DS-V3.2 | 1,056 | `DS-V3.2` |
| Qwen3.8-Flash-Next | 1,056 | `Qwen3.8-Flash-Next` |
| GLM-5.3-Flash | 1,056 | `GLM-5.3-Flash` |
| DS-V4-Flash | 1,056 | `DS-V4-Flash` |
| DS-V4-Pro | 1,056 | `DS-V4-Pro` |
| GLM-5.3 | 1,056 | `GLM-5.3` |

- **Per-length tables** — Each table covers one model path and labels
any change in input encoding or precision. Latencies are arithmetic
means in µs. Speedups are geometric means of the baseline / Throwaway
TopK latency ratios computed for individual requests.

<details>
<summary>Kimi-K3.1-Pro</summary>

ordinary · fp8 · relu_strict · float32 logits · float32 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | FI
dense/sparse<br>+ TRT GVR V2 (µs) | Speedup<br>(FI dense/sparse<br>+ TRT
GVR V2<br>/ Throwaway TopK) | DeepGEMM<br>+ TRT GVR V2 (µs) |
Speedup<br>(DeepGEMM<br>+ TRT GVR V2<br>/ Throwaway TopK) | fused (µs) |
Paired Throwaway (µs) | fused / Throwaway |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: |
| 4096 | 8192 | 8192 | 184.7 | 188.3 | 1.02× | 188.5 | 1.02× | 519.7† |
184.1 | 2.80×† |
| 4096 | 16384 | 16384 | 317.8 | 335.3 | 1.05× | 334.7 | 1.05× | 822.0†
| 316.7 | 2.53×† |
| 4096 | 32768 | 32768 | 572.5 | 608.1 | 1.06× | 610.0 | 1.07× | 1076.0†
| 573.8 | 1.87×† |
| 4096 | 65536 | 65536 | 1002.5 | 1180.4 | 1.18× | 1198.0 | 1.20× |
1861.7 | 1003.9 | 1.83× |
| 4096 | 131072 | 131072 | 1892.7 | 2323.3 | 1.23× | 2374.8 | 1.26× |
2928.6 | 1913.7 | 1.52× |
| 4096 | 262144 | 262144 | 3873.3 | 4858.8 | 1.26× | 5049.3 | 1.30× |
5689.4 | 3819.2 | 1.48× |
| 4096 | 524288 | 524288 | 7610.4 | 10449.9 | 1.37× | 10410.8 | 1.37× |
9915.6 | 7466.6 | 1.33× |
| 4096 | 1048576 | 1048576 | 15342.9 | 23367.6 | 1.52× | 20608.5 | 1.34×
| 18760.0 | 15456.4 | 1.21× |
| 8192 | 8192 | 8192 | 274.5 | 305.6 | 1.11× | 301.4 | 1.10× | 640.6† |
273.0 | 2.33×† |
| 8192 | 16384 | 16384 | 511.3 | 579.9 | 1.13× | 577.7 | 1.13× | 1312.4†
| 509.6 | 2.52×† |
| 8192 | 32768 | 32768 | 978.3 | 1148.4 | 1.17× | 1152.8 | 1.18× |
1821.2† | 973.5 | 1.86×† |
| 8192 | 65536 | 65536 | 1951.0 | 2284.9 | 1.17× | 2330.9 | 1.20× |
3197.2 | 1923.2 | 1.64× |
| 8192 | 131072 | 131072 | 3876.4 | 4669.4 | 1.21× | 4833.4 | 1.25× |
5296.2 | 3771.8 | 1.40× |
| 8192 | 262144 | 262144 | 7778.8 | 9820.0 | 1.26× | 10132.9 | 1.30× |
10272.6 | 7872.7 | 1.30× |
| 8192 | 524288 | 524288 | 15472.1 | 21801.5 | 1.41× | 20570.1 | 1.33× |
18319.7 | 15570.9 | 1.18× |
| 8192 | 1048576 | 1048576 | 31489.2 | 52284.0 | 1.66× | 43256.1 | 1.37×
| 35479.2 | 31490.4 | 1.12× |

</details>

<details>
<summary>DS-V4.1-Flash</summary>

Ordinary layer · native MXFP4 uses native_bf16 with BF16 logits and
weights. Requantized FP8 uses relu_strict with FP32 logits and weights.

| Q | KV bucket | Q/K | Physical K rows | Throwaway TopK (µs) |
DeepGEMM<br>+ TRT GVR V2 (µs) | Speedup<br>(DeepGEMM<br>+ TRT GVR
V2<br>/ Throwaway TopK) | fused (µs) | Paired Throwaway (µs) | fused /
Throwaway |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4096 | 8192 | MXFP4 | 4096 | 94.4 | 136.1 | 1.44× | — | — | — |
| 4096 | 8192 | MXFP4→FP8 | 4096 | 98.9 | — | — | 262.4† | 98.9 | 2.62×†
|
| 4096 | 16384 | MXFP4 | 8192 | 138.2 | 122.9 | 0.89× | — | — | — |
| 4096 | 16384 | MXFP4→FP8 | 8192 | 163.1 | — | — | 361.6† | 163.1 |
2.13×† |
| 4096 | 32768 | MXFP4 | 16384 | 223.4 | 207.8 | 0.93× | — | — | — |
| 4096 | 32768 | MXFP4→FP8 | 16384 | 270.8 | — | — | 561.0† | 270.8 |
1.94×† |
| 4096 | 65536 | MXFP4 | 32768 | 367.4 | 367.8 | 1.00× | — | — | — |
| 4096 | 65536 | MXFP4→FP8 | 32768 | 528.5 | — | — | 942.1† | 528.5 |
1.64×† |
| 4096 | 131072 | MXFP4 | 65536 | 647.6 | 683.9 | 1.06× | — | — | — |
| 4096 | 131072 | MXFP4→FP8 | 65536 | 905.8 | — | — | 1360.7 | 905.8 |
1.50× |
| 4096 | 262144 | MXFP4 | 131072 | 1253.8 | 1337.2 | 1.07× | — | — | — |
| 4096 | 262144 | MXFP4→FP8 | 131072 | 1794.0 | — | — | 2418.2 | 1794.0
| 1.34× |
| 4096 | 524288 | MXFP4 | 262144 | 2719.0 | 2660.8 | 0.98× | — | — | — |
| 4096 | 524288 | MXFP4→FP8 | 262144 | 3615.4 | — | — | 4607.2 | 3615.4
| 1.28× |
| 4096 | 1048576 | MXFP4 | 524288 | 5172.8 | 5320.5 | 1.03× | — | — | —
|
| 4096 | 1048576 | MXFP4→FP8 | 524288 | 9452.1 | — | — | 8512.6 | 9452.1
| 0.90× |
| 8192 | 8192 | MXFP4 | 4096 | 137.2 | 199.8 | 1.46× | — | — | — |
| 8192 | 8192 | MXFP4→FP8 | 4096 | 155.2 | — | — | 338.3† | 155.2 |
2.16×† |
| 8192 | 16384 | MXFP4 | 8192 | 228.0 | 219.7 | 0.96× | — | — | — |
| 8192 | 16384 | MXFP4→FP8 | 8192 | 278.3 | — | — | 595.2† | 278.3 |
2.07×† |
| 8192 | 32768 | MXFP4 | 16384 | 372.0 | 374.1 | 1.01× | — | — | — |
| 8192 | 32768 | MXFP4→FP8 | 16384 | 485.1 | — | — | 935.1† | 485.1 |
1.81×† |
| 8192 | 65536 | MXFP4 | 32768 | 666.1 | 697.7 | 1.05× | — | — | — |
| 8192 | 65536 | MXFP4→FP8 | 32768 | 914.3 | — | — | 1621.2 | 914.3 |
1.63× |
| 8192 | 131072 | MXFP4 | 65536 | 1179.3 | 1343.9 | 1.14× | — | — | — |
| 8192 | 131072 | MXFP4→FP8 | 65536 | 1764.3 | — | — | 2341.6 | 1764.3 |
1.33× |
| 8192 | 262144 | MXFP4 | 131072 | 2270.7 | 2629.9 | 1.16× | — | — | — |
| 8192 | 262144 | MXFP4→FP8 | 131072 | 3699.0 | — | — | 4219.5 | 3699.0
| 1.14× |
| 8192 | 524288 | MXFP4 | 262144 | 4571.7 | 5381.1 | 1.18× | — | — | — |
| 8192 | 524288 | MXFP4→FP8 | 262144 | 7545.1 | — | — | 8539.3 | 7545.1
| 1.13× |
| 8192 | 1048576 | MXFP4 | 524288 | 8974.8 | 11096.9 | 1.24× | — | — | —
|
| 8192 | 1048576 | MXFP4→FP8 | 524288 | 19113.5 | — | — | 16074.3 |
19113.5 | 0.84× |

publisher · mxfp4 · native_bf16 · bfloat16 logits · bfloat16 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | DeepGEMM<br>+
TRT GVR V2 (µs) | Speedup<br>(DeepGEMM<br>+ TRT GVR V2<br>/ Throwaway
TopK) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 4096 | 8192 | 8192 | 145.2 | 192.4 | 1.33× |
| 4096 | 16384 | 16384 | 243.9 | 329.4 | 1.35× |
| 4096 | 32768 | 32768 | 563.7 | 623.0 | 1.10× |
| 4096 | 65536 | 65536 | 859.0 | 995.8 | 1.14× |
| 4096 | 131072 | 131072 | 1569.5 | 1749.1 | 1.11× |
| 4096 | 262144 | 262144 | 2962.9 | 3368.9 | 1.14× |
| 4096 | 524288 | 524288 | 5610.7 | 6619.7 | 1.18× |
| 4096 | 1048576 | 1048576 | 11386.8 | 14217.0 | 1.25× |
| 8192 | 8192 | 8192 | 212.1 | 343.2 | 1.62× |
| 8192 | 16384 | 16384 | 387.1 | 567.2 | 1.47× |
| 8192 | 32768 | 32768 | 1016.2 | 1142.3 | 1.12× |
| 8192 | 65536 | 65536 | 1668.6 | 1900.2 | 1.12× |
| 8192 | 131072 | 131072 | 3005.0 | 3437.4 | 1.14× |
| 8192 | 262144 | 262144 | 5746.9 | 6815.7 | 1.19× |
| 8192 | 524288 | 524288 | 11407.7 | 13880.1 | 1.22× |
| 8192 | 1048576 | 1048576 | 22258.9 | 28426.8 | 1.28× |

consumer · mxfp4 · native_bf16 · bfloat16 logits · bfloat16 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | FI
dense/sparse<br>+ TRT GVR V2 (µs) | Speedup<br>(FI dense/sparse<br>+ TRT
GVR V2<br>/ Throwaway TopK) | DeepGEMM<br>+ TRT GVR V2 (µs) |
Speedup<br>(DeepGEMM<br>+ TRT GVR V2<br>/ Throwaway TopK) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4096 | 8192 | 16384 | 364.2 | 283.4 | 0.78× | 283.2 | 0.78× |
| 4096 | 16384 | 24576 | 370.5 | 359.2 | 0.97× | 355.6 | 0.96× |
| 4096 | 32768 | 40960 | 370.9 | 390.6 | 1.05× | 387.0 | 1.04× |
| 4096 | 65536 | 73728 | 371.9 | 411.8 | 1.11× | 408.7 | 1.10× |
| 4096 | 131072 | 139264 | 372.5 | 426.8 | 1.15× | 419.7 | 1.13× |
| 4096 | 262144 | 270336 | 372.9 | 437.9 | 1.17× | 431.8 | 1.16× |
| 4096 | 524288 | 532480 | 377.3 | 447.9 | 1.19× | 445.7 | 1.18× |
| 4096 | 1048576 | 1056768 | 496.5 | 453.8 | 0.91× | 448.1 | 0.90× |
| 8192 | 8192 | 16384 | 643.7 | 506.0 | 0.79× | 505.2 | 0.78× |
| 8192 | 16384 | 24576 | 723.8 | 681.9 | 0.94× | 678.5 | 0.94× |
| 8192 | 32768 | 40960 | 721.7 | 754.7 | 1.05× | 748.9 | 1.04× |
| 8192 | 65536 | 73728 | 729.5 | 806.4 | 1.11× | 799.3 | 1.10× |
| 8192 | 131072 | 139264 | 720.6 | 825.2 | 1.14× | 816.9 | 1.13× |
| 8192 | 262144 | 270336 | 722.4 | 853.9 | 1.18× | 846.2 | 1.17× |
| 8192 | 524288 | 532480 | 722.8 | 872.2 | 1.21× | 863.1 | 1.19× |
| 8192 | 1048576 | 1056768 | 730.0 | 885.0 | 1.21× | 875.8 | 1.20× |

</details>

<details>
<summary>DS-V3.2</summary>

ordinary · fp8 · relu_strict · float32 logits · float32 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | PR #7325 (µs)
| Speedup<br>(PR #7325<br>/ Throwaway TopK) | FI dense/sparse<br>+ TRT
GVR V2 (µs) | Speedup<br>(FI dense/sparse<br>+ TRT GVR V2<br>/ Throwaway
TopK) | DeepGEMM<br>+ TRT GVR V2 (µs) | Speedup<br>(DeepGEMM<br>+ TRT
GVR V2<br>/ Throwaway TopK) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4096 | 8192 | 8192 | 264.0 | 279.8 | 1.06× | 284.3 | 1.08× | 272.8 |
1.03× |
| 4096 | 16384 | 16384 | 457.1 | 494.6 | 1.08× | 547.1 | 1.20× | 531.1 |
1.16× |
| 4096 | 32768 | 32768 | 858.6 | 934.2 | 1.09× | 1076.7 | 1.25× | 1052.0
| 1.23× |
| 4096 | 65536 | 65536 | 1685.8 | 1832.7 | 1.09× | 2197.0 | 1.30× |
2156.1 | 1.28× |
| 4096 | 131072 | 131072 | 3205.1 | 3488.1 | 1.09× | 4479.4 | 1.40× |
4305.9 | 1.34× |
| 4096 | 262144 | 262144 | 6585.6 | 7314.1 | 1.11× | 9385.3 | 1.42× |
8973.7 | 1.36× |
| 4096 | 524288 | 524288 | 14467.3 | 15105.9 | 1.05× | 19208.0 | 1.33× |
18888.0 | 1.31× |
| 4096 | 1048576 | 1048576 | 28990.0 | 30840.7 | 1.06× | 39793.2 | 1.37×
| 39087.1 | 1.35× |
| 8192 | 8192 | 8192 | 361.7 | 388.8 | 1.07× | 432.3 | 1.20× | 419.5 |
1.16× |
| 8192 | 16384 | 16384 | 813.5 | 872.9 | 1.07× | 954.8 | 1.17× | 932.4 |
1.15× |
| 8192 | 32768 | 32768 | 1630.6 | 1762.5 | 1.08× | 2013.2 | 1.23× |
1971.8 | 1.21× |
| 8192 | 65536 | 65536 | 3240.7 | 3487.8 | 1.08× | 4258.9 | 1.31× |
4110.2 | 1.27× |
| 8192 | 131072 | 131072 | 6566.7 | 7240.8 | 1.10× | 9153.9 | 1.39× |
8783.1 | 1.34× |
| 8192 | 262144 | 262144 | 13658.9 | 14969.4 | 1.10× | 18894.0 | 1.38× |
18489.9 | 1.35× |
| 8192 | 524288 | 524288 | 28666.4 | 30577.6 | 1.07× | 38671.0 | 1.35× |
37628.8 | 1.31× |
| 8192 | 1048576 | 1048576 | 58634.2 | 62718.6 | 1.07× | 80427.4 | 1.37×
| 85685.6 | 1.46× |

</details>

<details>
<summary>Qwen3.8-Flash-Next</summary>

ordinary · fp8 · relu_strict · float32 logits · float32 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | PR #7325 (µs)
| Speedup<br>(PR #7325<br>/ Throwaway TopK) | DeepGEMM<br>+ TRT GVR V2
(µs) | Speedup<br>(DeepGEMM<br>+ TRT GVR V2<br>/ Throwaway TopK) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4096 | 8192 | 2048 | 52.6 | 54.6 | 1.04× | 87.6 | 1.66× |
| 4096 | 16384 | 4096 | 63.4 | 67.7 | 1.07× | 152.9 | 2.41× |
| 4096 | 32768 | 8192 | 90.1 | 96.2 | 1.07× | 92.2 | 1.02× |
| 4096 | 65536 | 16384 | 124.1 | 134.7 | 1.09× | 142.9 | 1.15× |
| 4096 | 131072 | 32768 | 191.5 | 209.4 | 1.09× | 238.9 | 1.25× |
| 4096 | 262144 | 65536 | 332.2 | 417.3 | 1.26× | 444.5 | 1.34× |
| 4096 | 524288 | 131072 | 580.7 | 737.6 | 1.27× | 857.1 | 1.48× |
| 4096 | 1048576 | 262144 | 1056.8 | 1359.0 | 1.29× | 1664.8 | 1.58× |
| 8192 | 8192 | 2048 | 67.8 | 71.1 | 1.05× | 134.8 | 1.99× |
| 8192 | 16384 | 4096 | 103.1 | 107.9 | 1.05× | 259.4 | 2.52× |
| 8192 | 32768 | 8192 | 150.7 | 160.2 | 1.06× | 168.9 | 1.12× |
| 8192 | 65536 | 16384 | 222.2 | 239.9 | 1.08× | 264.7 | 1.19× |
| 8192 | 131072 | 32768 | 354.2 | 386.0 | 1.09× | 448.1 | 1.27× |
| 8192 | 262144 | 65536 | 635.7 | 799.7 | 1.26× | 871.1 | 1.37× |
| 8192 | 524288 | 131072 | 1132.7 | 1439.1 | 1.27× | 1728.9 | 1.53× |
| 8192 | 1048576 | 262144 | 2138.6 | 2686.1 | 1.26× | 3397.9 | 1.59× |

</details>

<details>
<summary>GLM-5.3-Flash</summary>

ordinary · fp8 · relu_strict · float32 logits · float32 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | PR #7325 (µs)
| Speedup<br>(PR #7325<br>/ Throwaway TopK) | FI dense/sparse<br>+ TRT
GVR V2 (µs) | Speedup<br>(FI dense/sparse<br>+ TRT GVR V2<br>/ Throwaway
TopK) | DeepGEMM<br>+ TRT GVR V2 (µs) | Speedup<br>(DeepGEMM<br>+ TRT
GVR V2<br>/ Throwaway TopK) | fused (µs) | Paired Throwaway (µs) | fused
/ Throwaway |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: | ---: | ---: |
| 4096 | 8192 | 2048 | 69.0 | 72.5 | 1.05× | 110.6 | 1.60× | 106.2 |
1.54× | 185.8† | 69.4 | 2.68×† |
| 4096 | 16384 | 4096 | 107.1 | 107.4 | 1.00× | 195.8 | 1.83× | 192.3 |
1.80× | 276.8† | 106.7 | 2.59×† |
| 4096 | 32768 | 8192 | 172.2 | 172.7 | 1.00× | 178.7 | 1.04× | 178.4 |
1.04× | 354.7† | 172.7 | 2.04×† |
| 4096 | 65536 | 16384 | 282.0 | 295.6 | 1.05× | 314.8 | 1.12× | 314.3 |
1.11× | 525.2† | 283.8 | 1.83×† |
| 4096 | 131072 | 32768 | 555.1 | 586.5 | 1.06× | 587.8 | 1.06× | 592.2
| 1.07× | 819.4† | 553.6 | 1.48×† |
| 4096 | 262144 | 65536 | 961.8 | 1003.2 | 1.04× | 1167.6 | 1.21× |
1183.0 | 1.23× | 1408.1 | 966.5 | 1.45× |
| 4096 | 524288 | 131072 | 1946.7 | 1933.5 | 0.99× | 2324.8 | 1.20× |
2377.9 | 1.22× | 2458.8 | 1911.8 | 1.28× |
| 4096 | 1048576 | 262144 | 3922.0 | 3845.0 | 0.98× | 4719.9 | 1.20× |
4821.7 | 1.23× | 4969.3 | 3919.6 | 1.27× |
| 8192 | 8192 | 2048 | 94.3 | 95.2 | 1.01× | 171.7 | 1.82× | 163.3 |
1.73× | 222.2† | 93.6 | 2.37×† |
| 8192 | 16384 | 4096 | 181.8 | 182.4 | 1.00× | 334.0 | 1.84× | 327.9 |
1.80× | 440.4† | 179.4 | 2.45×† |
| 8192 | 32768 | 8192 | 316.3 | 317.2 | 1.00× | 332.3 | 1.05× | 330.2 |
1.04× | 587.8† | 312.9 | 1.87×† |
| 8192 | 65536 | 16384 | 527.4 | 553.9 | 1.05× | 604.4 | 1.15× | 601.4 |
1.14× | 884.9† | 527.6 | 1.66×† |
| 8192 | 131072 | 32768 | 982.6 | 1045.1 | 1.06× | 1154.6 | 1.18× |
1162.8 | 1.18× | 1413.2 | 985.2 | 1.43× |
| 8192 | 262144 | 65536 | 1926.8 | 2011.4 | 1.04× | 2321.9 | 1.21× |
2364.3 | 1.23× | 2476.9 | 1913.4 | 1.29× |
| 8192 | 524288 | 131072 | 4105.8 | 3935.6 | 0.96× | 4709.1 | 1.15× |
4882.4 | 1.19× | 4545.0 | 4033.1 | 1.13× |
| 8192 | 1048576 | 262144 | 7978.7 | 8101.7 | 1.02× | 9535.9 | 1.20× |
9820.0 | 1.23× | 9055.3 | 8296.5 | 1.09× |

</details>

<details>
<summary>DS-V4-Flash</summary>

ordinary · mxfp4 · relu_strict · float32 logits · float32 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | PR #7325 (µs)
| Speedup<br>(PR #7325<br>/ Throwaway TopK) | DeepGEMM<br>+ TRT GVR V2
(µs) | Speedup<br>(DeepGEMM<br>+ TRT GVR V2<br>/ Throwaway TopK) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4096 | 8192 | 2048 | 101.6 | 131.2 | 1.29× | 132.4 | 1.30× |
| 4096 | 16384 | 4096 | 162.8 | 214.9 | 1.32× | 248.1 | 1.52× |
| 4096 | 32768 | 8192 | 251.7 | 366.3 | 1.46× | 300.6 | 1.19× |
| 4096 | 65536 | 16384 | 422.3 | 680.4 | 1.61× | 549.9 | 1.30× |
| 4096 | 131072 | 32768 | 775.8 | 1366.0 | 1.76× | 1052.1 | 1.36× |
| 4096 | 262144 | 65536 | 1422.9 | 2596.9 | 1.83× | 2086.5 | 1.47× |
| 4096 | 524288 | 131072 | 2644.3 | 5076.7 | 1.92× | 4142.4 | 1.57× |
| 4096 | 1048576 | 262144 | 5147.4 | 10011.8 | 1.95× | 8299.3 | 1.61× |
| 8192 | 8192 | 2048 | 144.2 | 183.1 | 1.27× | 202.0 | 1.40× |
| 8192 | 16384 | 4096 | 279.7 | 372.3 | 1.33× | 422.4 | 1.51× |
| 8192 | 32768 | 8192 | 454.2 | 670.5 | 1.48× | 546.3 | 1.20× |
| 8192 | 65536 | 16384 | 793.2 | 1311.2 | 1.65× | 1045.0 | 1.32× |
| 8192 | 131072 | 32768 | 1464.0 | 2636.6 | 1.80× | 2044.2 | 1.40× |
| 8192 | 262144 | 65536 | 2762.0 | 5186.0 | 1.88× | 4108.3 | 1.49× |
| 8192 | 524288 | 131072 | 5284.6 | 10508.4 | 1.99× | 8242.7 | 1.56× |
| 8192 | 1048576 | 262144 | 10679.1 | 20222.6 | 1.90× | 16397.1 | 1.54×
|

</details>

<details>
<summary>DS-V4-Pro</summary>

ordinary · mxfp4 · relu_strict · float32 logits · float32 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | PR #7325 (µs)
| Speedup<br>(PR #7325<br>/ Throwaway TopK) | DeepGEMM<br>+ TRT GVR V2
(µs) | Speedup<br>(DeepGEMM<br>+ TRT GVR V2<br>/ Throwaway TopK) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4096 | 8192 | 2048 | 101.9 | 164.3 | 1.61× | 134.8 | 1.32× |
| 4096 | 16384 | 4096 | 171.9 | 225.0 | 1.31× | 253.1 | 1.47× |
| 4096 | 32768 | 8192 | 266.4 | 387.1 | 1.45× | 308.6 | 1.16× |
| 4096 | 65536 | 16384 | 440.6 | 703.8 | 1.60× | 557.9 | 1.27× |
| 4096 | 131072 | 32768 | 798.9 | 1374.2 | 1.72× | 1063.1 | 1.33× |
| 4096 | 262144 | 65536 | 1435.1 | 2684.9 | 1.87× | 2096.8 | 1.46× |
| 4096 | 524288 | 131072 | 2728.5 | 4996.3 | 1.83× | 4187.7 | 1.53× |
| 4096 | 1048576 | 262144 | 5215.0 | 10465.9 | 2.01× | 8420.8 | 1.61× |
| 8192 | 8192 | 2048 | 129.3 | 163.0 | 1.26× | 189.5 | 1.47× |
| 8192 | 16384 | 4096 | 297.6 | 392.2 | 1.32× | 430.7 | 1.45× |
| 8192 | 32768 | 8192 | 478.8 | 701.8 | 1.47× | 557.6 | 1.16× |
| 8192 | 65536 | 16384 | 823.6 | 1402.3 | 1.70× | 1059.9 | 1.29× |
| 8192 | 131072 | 32768 | 1528.3 | 2678.3 | 1.75× | 2064.3 | 1.35× |
| 8192 | 262144 | 65536 | 2833.2 | 5224.2 | 1.85× | 4130.2 | 1.46× |
| 8192 | 524288 | 131072 | 5491.3 | 10521.6 | 1.92× | 8294.1 | 1.51× |
| 8192 | 1048576 | 262144 | 10749.7 | 21874.2 | 2.04× | 16603.9 | 1.55×
|

</details>

<details>
<summary>GLM-5.3</summary>

ordinary · fp8 · relu_strict · float32 logits · float32 weights

| Q | KV bucket | Physical K rows | Throwaway TopK (µs) | PR #7325 (µs)
| Speedup<br>(PR #7325<br>/ Throwaway TopK) | FI dense/sparse<br>+ TRT
GVR V2 (µs) | Speedup<br>(FI dense/sparse<br>+ TRT GVR V2<br>/ Throwaway
TopK) | DeepGEMM<br>+ TRT GVR V2 (µs) | Speedup<br>(DeepGEMM<br>+ TRT
GVR V2<br>/ Throwaway TopK) | fused (µs) | Paired Throwaway (µs) | fused
/ Throwaway |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: | ---: | ---: |
| 4096 | 8192 | 8192 | 184.9 | 186.7 | 1.01× | 184.9 | 1.00× | 185.4 |
1.00× | 495.8† | 184.9 | 2.67×† |
| 4096 | 16384 | 16384 | 318.3 | 321.5 | 1.01× | 330.0 | 1.04× | 332.2 |
1.04× | 766.3† | 316.9 | 2.37×† |
| 4096 | 32768 | 32768 | 567.9 | 575.1 | 1.01× | 600.7 | 1.06× | 604.2 |
1.06× | 1016.3† | 572.8 | 1.77×† |
| 4096 | 65536 | 65536 | 1000.3 | 1044.4 | 1.04× | 1179.9 | 1.18× |
1196.6 | 1.20× | 1672.7 | 996.2 | 1.67× |
| 4096 | 131072 | 131072 | 1910.8 | 2005.4 | 1.05× | 2365.0 | 1.24× |
2413.2 | 1.26× | 2777.6 | 1884.9 | 1.47× |
| 4096 | 262144 | 262144 | 3792.8 | 3888.0 | 1.03× | 4734.6 | 1.25× |
4957.0 | 1.31× | 5400.9 | 3787.4 | 1.42× |
| 4096 | 524288 | 524288 | 7563.9 | 8346.0 | 1.10× | 10139.4 | 1.34× |
9970.5 | 1.32× | 9560.9 | 7432.4 | 1.29× |
| 4096 | 1048576 | 1048576 | 15141.9 | 16834.0 | 1.11× | 24511.3 | 1.61×
| 20621.2 | 1.36× | 18248.2 | 15347.4 | 1.19× |
| 8192 | 8192 | 8192 | 273.9 | 291.3 | 1.06× | 302.9 | 1.11× | 299.0 |
1.09× | 622.7† | 274.4 | 2.27×† |
| 8192 | 16384 | 16384 | 511.7 | 535.7 | 1.05× | 574.2 | 1.12× | 568.4 |
1.11× | 1248.8† | 511.7 | 2.40×† |
| 8192 | 32768 | 32768 | 966.9 | 1116.4 | 1.15× | 1127.5 | 1.17× |
1132.8 | 1.17× | 1723.2† | 979.0 | 1.76×† |
| 8192 | 65536 | 65536 | 1924.6 | 2002.1 | 1.04× | 2260.2 | 1.17× |
2296.1 | 1.19× | 2942.9 | 1932.8 | 1.52× |
| 8192 | 131072 | 131072 | 3842.9 | 3913.1 | 1.02× | 4630.7 | 1.21× |
4867.2 | 1.27× | 5006.2 | 3763.8 | 1.33× |
| 8192 | 262144 | 262144 | 7538.8 | 7908.5 | 1.05× | 9617.0 | 1.28× |
10018.9 | 1.33× | 9654.1 | 7569.4 | 1.27× |
| 8192 | 524288 | 524288 | 15120.4 | 16910.5 | 1.12× | 21443.4 | 1.42× |
20431.4 | 1.35× | 17893.2 | 15489.3 | 1.16× |
| 8192 | 1048576 | 1048576 | 31498.5 | 35055.6 | 1.11× | 54135.6 | 1.71×
| 43308.6 | 1.37× | 34521.9 | 31490.5 | 1.10× |

</details>

### Batched prefill

- **Shapes.** Each batch contains 8,192 total queries. Batch sizes 2, 4,
8 and 16 give 4,096, 2,048, 1,024 and 512 queries per request. KV
lengths are 64K, 128K, 256K, 512K and 1M original tokens. Ordinary and
publisher lengths include Q. Consumer lengths refer to history before
the captured chunk.
- **Scoring.** Ordinary and publisher layers use strict FP32 head
reduction, FP32 weights and FP32 logits. The publisher returns both
token TopK and candidate blocks. The consumer uses native BF16
reduction, weights and logits and is compared with sparse producers.
- **Timing.** FlashInfer MQA and DeepGEMM include GVR V2. We measured
both a grouped producer and sequential per-request calls in a CUDA
Graph. Each pair uses the same captures and physical B200, cold L2,
three warmups and one CUPTI-timed replay. Each configuration uses up to
120 distinct requests in complete batches.
- **Reading the table.** Each cell reports the lowest
configuration-level speedup over both launch strategies. Speedup is the
geometric mean of paired baseline time / throwaway time. Parentheses
give KV length and BS. The fused columns give the minimum over
dispatch-eligible shapes for each reduction. A dash marks an unavailable
comparison.

| Model | Layer | QK | Throwaway vs. FlashInfer MQA + GVR V2 | Throwaway
vs. DeepGEMM + GVR V2 | fused / Throwaway<br>relu_fast | fused /
Throwaway<br>relu_strict |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Kimi-K3.1-Pro | ordinary | FP8 | 1.175× (64K, BS=2) | 1.193× (64K,
BS=2) | 1.234× (512K, BS=2) | 1.224× (512K, BS=2) |
| DS-V4.1-Flash | ordinary | MXFP4 | 1.173× (64K, BS=2) | 1.342× (64K,
BS=4) | — | — |
| DS-V4.1-Flash | ordinary | MXFP4→FP8 | — | — | 1.032× (1024K, BS=2) |
0.903× (1024K, BS=2) |
| DS-V4.1-Flash | publisher | MXFP4 | 1.258× (128K, BS=4) | 1.299×
(128K, BS=16) | — | — |
| DS-V4.1-Flash | consumer | MXFP4 | 1.074× (64K, BS=16) | 1.064× (64K,
BS=16) | — | — |
| DS-V3.2 | ordinary | FP8 | 1.285× (64K, BS=8) | 1.255× (1024K, BS=16)
| — | — |
| Qwen3.8-Flash-Next | ordinary | FP8 | — | 1.170× (64K, BS=2) | — | — |
| GLM-5.3-Flash | ordinary | FP8 | 1.131× (64K, BS=2) | 1.124× (64K,
BS=2) | 1.252× (1024K, BS=2) | 1.091× (1024K, BS=2) |
| DS-V4-Flash | ordinary | FP8 | 1.227× (64K, BS=2) | 1.194× (64K, BS=2)
| — | — |
| DS-V4-Flash | ordinary | MXFP4 | — | 1.277× (64K, BS=16) | — | — |
| DS-V4-Pro | ordinary | FP8 | 1.195× (64K, BS=2) | 1.152× (64K, BS=2) |
— | — |
| DS-V4-Pro | ordinary | MXFP4 | — | 1.223× (64K, BS=8) | — | — |
| GLM-5.3 | ordinary | FP8 | 1.175× (64K, BS=2) | 1.194× (64K, BS=2) |
1.226× (512K, BS=2) | 1.226× (512K, BS=2) |

#### Ordinary layers with API defaults

At BS=4 and 64K KV, each model uses 120 distinct requests. The wrapper
selects its default math mode. Each column uses the faster baseline
launch strategy by paired speedup.

| Model | Throwaway vs. FlashInfer dense MQA + GVR V2 | Throwaway vs.
DeepGEMM + GVR V2 | fused / Throwaway<br>relu_fast |
| --- | ---: | ---: | ---: |
| Kimi-K3.1-Pro | 1.212× | 1.341× | 2.506× |
| DS-V4.1-Flash | 1.375× | 1.513× | — |
| DS-V4.1-Flash · MXFP4→FP8 | — | — | 1.890× |
| DS-V3.2 | 1.316× | 1.294× | — |
| Qwen3.8-Flash-Next | — | 1.474× | — |
| GLM-5.3-Flash | 1.254× | 1.299× | 1.991×† |
| DS-V4-Flash | 1.233× | 1.206× | — |
| DS-V4-Pro | 1.213× | 1.167× | — |
| GLM-5.3 | 1.206× | 1.324× | 2.170× |

Across 18,236 paired FlashInfer MQA and DeepGEMM batch measurements, the
lowest individual speedup was 1.036× (DS-V4.1-Flash consumer, 64K KV,
BS=2, native DeepGEMM + GVR V2).

### Cutoff tie-breaking and index sorting

- **Setup** — All four settings use the same real request on the same
B200. Kimi-K3.1-Pro uses FP8 and DS-V4.1-Flash uses MXFP4, both with
FP32 logits. The comparison covers 448 configurations and 46,352 matched
request–configuration pairs.
- **Timing** — Each setting gets three warmups and one CUPTI-timed CUDA
Graph replay per request, with L2 evicted before every replay. Latencies
are arithmetic means. Overheads are geometric means of per-request
latency ratios minus one. Positive values mean slower execution.
- **Columns** — Settings are ordered as `(deterministic, sort)` and
compared with `(False, False)`. The last column compares `(True, True)`
with `(True, False)` to isolate the incremental cost of sorted output
with deterministic selection. Published candidate blocks retain their
required order. The `sort` flag controls returned token indices.
- **Implementation** — Sorting alone adds an in-place kernel after
selection. It ranks the selected token indices with a bitmap for
physical K capacities up to 64K and uses a bitonic sort for larger
capacities. With both flags enabled, the selection and recovery kernels
can emit indices in order directly. The timings include the entire call.

| Model / path | Configs | Pairs | (False, False) µs | (True, False) µs
/ Δ | (False, True) µs / Δ | (True, True) µs / Δ | Add sorting with
deterministic on, Δ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 448 | 46,352 | 2380.6 | 2394.9 / -0.39% | 2416.3 / +3.24% |
2419.1 / +1.36% | +1.75% |
| Kimi-K3.1-Pro / ordinary | 128 | 13,232 | 3612.3 | 3619.1 / +0.43% |
3689.2 / +5.18% | 3664.9 / +2.82% | +2.38% |
| DS-V4.1-Flash / ordinary | 128 | 13,248 | 1320.0 | 1325.3 / +0.94% |
1337.3 / +3.23% | 1339.1 / +2.74% | +1.79% |
| DS-V4.1-Flash / publisher | 96 | 9,936 | 3503.5 | 3569.9 / -2.40% |
3522.7 / +1.66% | 3588.3 / -1.39% | +1.04% |
| DS-V4.1-Flash / consumer | 96 | 9,936 | 1031.8 | 1015.5 / -1.18% |
1053.6 / +2.27% | 1031.1 / +0.37% | +1.56% |

Deterministic tie-breaking alone was within 5% of the default for
448/448 configurations. The largest per-configuration overheads over the
default were +4.10% for tie-breaking alone, +16.24% for sorting alone,
and +7.57% with both enabled.

<details>
<summary>Results by Q and KV length</summary>

| Model / path | Q | KV | Configs | Pairs | (False, False) µs | (True,
False) µs / Δ | (False, True) µs / Δ | (True, True) µs / Δ | Add sorting
with deterministic on, Δ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Kimi-K3.1-Pro / ordinary | 4096 | 8K | 8 | 960 | 173.7 | 174.9 /
+0.70% | 193.6 / +11.44% | 181.0 / +4.19% | +3.47% |
| Kimi-K3.1-Pro / ordinary | 4096 | 16K | 8 | 960 | 291.6 | 293.7 /
+0.73% | 312.4 / +7.16% | 305.3 / +4.72% | +3.96% |
| Kimi-K3.1-Pro / ordinary | 4096 | 32K | 8 | 960 | 528.2 | 532.6 /
+0.84% | 550.3 / +4.20% | 549.3 / +4.01% | +3.14% |
| Kimi-K3.1-Pro / ordinary | 4096 | 64K | 8 | 960 | 981.5 | 986.1 /
+0.49% | 1006.3 / +2.55% | 1004.9 / +2.41% | +1.91% |
| Kimi-K3.1-Pro / ordinary | 4096 | 128K | 8 | 960 | 1826.5 | 1834.6 /
+0.45% | 1916.2 / +4.93% | 1858.4 / +1.75% | +1.30% |
| Kimi-K3.1-Pro / ordinary | 4096 | 256K | 8 | 960 | 3530.1 | 3534.4 /
+0.11% | 3620.6 / +2.57% | 3579.3 / +1.40% | +1.29% |
| Kimi-K3.1-Pro / ordinary | 4096 | 512K | 8 | 552 | 7426.6 | 7443.0 /
+0.24% | 7533.3 / +1.44% | 7553.8 / +1.73% | +1.49% |
| Kimi-K3.1-Pro / ordinary | 4096 | 1024K | 8 | 304 | 15372.2 | 15392.8
/ +0.14% | 15478.3 / +0.71% | 15482.7 / +0.73% | +0.60% |
| Kimi-K3.1-Pro / ordinary | 8192 | 8K | 8 | 960 | 262.6 | 262.8 /
+0.05% | 303.0 / +15.40% | 271.6 / +3.43% | +3.38% |
| Kimi-K3.1-Pro / ordinary | 8192 | 16K | 8 | 960 | 504.0 | 507.9 /
+0.78% | 543.2 / +7.81% | 531.7 / +5.52% | +4.71% |
| Kimi-K3.1-Pro / ordinary | 8192 | 32K | 8 | 960 | 957.6 | 962.9 /
+0.56% | 998.8 / +4.32% | 995.0 / +3.93% | +3.35% |
| Kimi-K3.1-Pro / ordinary | 8192 | 64K | 8 | 960 | 1860.3 | 1865.6 /
+0.28% | 1907.9 / +2.56% | 1902.4 / +2.26% | +1.97% |
| Kimi-K3.1-Pro / ordinary | 8192 | 128K | 8 | 960 | 3679.6 | 3694.4 /
+0.41% | 3861.3 / +4.95% | 3744.1 / +1.75% | +1.34% |
| Kimi-K3.1-Pro / ordinary | 8192 | 256K | 8 | 960 | 7360.2 | 7377.9 /
+0.26% | 7549.6 / +2.60% | 7462.1 / +1.41% | +1.15% |
| Kimi-K3.1-Pro / ordinary | 8192 | 512K | 8 | 552 | 15358.1 | 15376.7 /
+0.12% | 15527.6 / +1.12% | 15552.4 / +1.28% | +1.16% |
| Kimi-K3.1-Pro / ordinary | 8192 | 1024K | 8 | 304 | 31149.7 | 31138.1
/ -0.03% | 31342.0 / +0.61% | 31391.5 / +0.78% | +0.81% |
| DS-V4.1-Flash / ordinary | 4096 | 8K | 8 | 960 | 103.8 | 106.3 /
+2.49% | 111.0 / +6.99% | 109.8 / +5.81% | +3.24% |
| DS-V4.1-Flash / ordinary | 4096 | 16K | 8 | 960 | 151.6 | 154.2 /
+1.76% | 158.9 / +4.83% | 157.7 / +4.05% | +2.25% |
| DS-V4.1-Flash / ordinary | 4096 | 32K | 8 | 960 | 244.2 | 246.9 /
+1.11% | 252.0 / +3.21% | 251.1 / +2.83% | +1.71% |
| DS-V4.1-Flash / ordinary | 4096 | 64K | 8 | 960 | 409.3 | 412.1 /
+0.68% | 417.9 / +2.12% | 417.2 / +1.95% | +1.27% |
| DS-V4.1-Flash / ordinary | 4096 | 128K | 8 | 960 | 726.0 | 729.7 /
+0.52% | 738.3 / +1.70% | 741.2 / +2.10% | +1.57% |
| DS-V4.1-Flash / ordinary | 4096 | 256K | 8 | 960 | 1405.7 | 1411.9 /
+0.45% | 1426.3 / +1.48% | 1425.9 / +1.45% | +0.99% |
| DS-V4.1-Flash / ordinary | 4096 | 512K | 8 | 560 | 2720.8 | 2729.1 /
+0.31% | 2741.1 / +0.75% | 2759.6 / +1.43% | +1.12% |
| DS-V4.1-Flash / ordinary | 4096 | 1024K | 8 | 304 | 5310.4 | 5312.7 /
+0.05% | 5331.0 / +0.39% | 5338.0 / +0.52% | +0.47% |
| DS-V4.1-Flash / ordinary | 8192 | 8K | 8 | 960 | 143.6 | 146.8 /
+2.25% | 157.4 / +9.61% | 151.7 / +5.67% | +3.34% |
| DS-V4.1-Flash / ordinary | 8192 | 16K | 8 | 960 | 256.4 | 259.6 /
+1.29% | 269.6 / +5.19% | 266.4 / +3.93% | +2.61% |
| DS-V4.1-Flash / ordinary | 8192 | 32K | 8 | 960 | 422.5 | 425.8 /
+0.77% | 437.0 / +3.44% | 434.1 / +2.77% | +1.98% |
| DS-V4.1-Flash / ordinary | 8192 | 64K | 8 | 960 | 751.8 | 755.4 /
+0.49% | 768.1 / +2.18% | 765.8 / +1.87% | +1.37% |
| DS-V4.1-Flash / ordinary | 8192 | 128K | 8 | 960 | 1377.1 | 1380.8 /
+0.26% | 1399.9 / +1.66% | 1405.9 / +2.13% | +1.86% |
| DS-V4.1-Flash / ordinary | 8192 | 256K | 8 | 960 | 2687.7 | 2698.5 /
+0.42% | 2729.4 / +1.53% | 2727.1 / +1.51% | +1.08% |
| DS-V4.1-Flash / ordinary | 8192 | 512K | 8 | 560 | 5144.8 | 5166.9 /
+0.39% | 5180.9 / +0.71% | 5218.3 / +1.40% | +1.01% |
| DS-V4.1-Flash / ordinary | 8192 | 1024K | 8 | 304 | 10313.7 | 10334.1
/ +0.19% | 10355.4 / +0.41% | 10360.8 / +0.47% | +0.27% |
| DS-V4.1-Flash / publisher | 4096 | 8K | 6 | 720 | 198.6 | 174.0 /
-11.12% | 206.1 / +3.93% | 177.5 / -9.33% | +2.02% |
| DS-V4.1-Flash / publisher | 4096 | 16K | 6 | 720 | 349.6 | 300.5 /
-12.54% | 357.6 / +2.42% | 304.8 / -11.26% | +1.46% |
| DS-V4.1-Flash / publisher | 4096 | 32K | 6 | 720 | 648.2 | 645.3 /
-1.04% | 657.5 / +1.44% | 650.6 / -0.22% | +0.82% |
| DS-V4.1-Flash / publisher | 4096 | 64K | 6 | 720 | 1054.5 | 1085.1 /
+2.79% | 1067.2 / +1.23% | 1096.4 / +3.88% | +1.06% |
| DS-V4.1-Flash / publisher | 4096 | 128K | 6 | 720 | 1965.8 | 2014.2 /
+2.34% | 1986.5 / +1.08% | 2027.6 / +3.04% | +0.69% |
| DS-V4.1-Flash / publisher | 4096 | 256K | 6 | 720 | 3654.2 | 3747.9 /
+2.42% | 3675.4 / +0.59% | 3777.9 / +3.26% | +0.82% |
| DS-V4.1-Flash / publisher | 4096 | 512K | 6 | 420 | 7043.0 | 7233.2 /
+2.51% | 7059.2 / +0.22% | 7259.7 / +2.89% | +0.37% |
| DS-V4.1-Flash / publisher | 4096 | 1024K | 6 | 228 | 14063.1 | 14384.4
/ +2.04% | 14072.8 / +0.08% | 14414.5 / +2.23% | +0.19% |
| DS-V4.1-Flash / publisher | 8192 | 8K | 6 | 720 | 300.1 | 261.8 /
-11.36% | 314.4 / +4.99% | 267.7 / -9.34% | +2.27% |
| DS-V4.1-Flash / publisher | 8192 | 16K | 6 | 720 | 551.1 | 474.2 /
-12.62% | 565.9 / +2.80% | 482.5 / -11.06% | +1.78% |
| DS-V4.1-Flash / publisher | 8192 | 32K | 6 | 720 | 1168.4 | 1165.5 /
-0.91% | 1185.6 / +1.48% | 1175.4 / -0.05% | +0.86% |
| DS-V4.1-Flash / publisher | 8192 | 64K | 6 | 720 | 2014.1 | 2076.6 /
+3.03% | 2037.6 / +1.18% | 2095.1 / +3.93% | +0.87% |
| DS-V4.1-Flash / publisher | 8192 | 128K | 6 | 720 | 3764.5 | 3859.1 /
+2.42% | 3802.4 / +1.03% | 3880.5 / +2.98% | +0.54% |
| DS-V4.1-Flash / publisher | 8192 | 256K | 6 | 720 | 7094.6 | 7276.0 /
+2.43% | 7128.9 / +0.49% | 7316.9 / +2.98% | +0.53% |
| DS-V4.1-Flash / publisher | 8192 | 512K | 6 | 420 | 14022.1 | 14372.5
/ +2.29% | 14047.3 / +0.18% | 14427.3 / +2.69% | +0.40% |
| DS-V4.1-Flash / publisher | 8192 | 1024K | 6 | 228 | 27927.2 | 28503.7
/ +1.84% | 27979.5 / +0.17% | 28579.4 / +2.10% | +0.25% |
| DS-V4.1-Flash / consumer | 4096 | 8K | 6 | 720 | 655.7 | 648.8 /
-0.68% | 664.5 / +1.39% | 661.5 / +1.42% | +2.12% |
| DS-V4.1-Flash / consumer | 4096 | 16K | 6 | 720 | 698.9 | 688.4 /
-1.05% | 706.2 / +1.15% | 700.2 / +0.60% | +1.67% |
| DS-V4.1-Flash / consumer | 4096 | 32K | 6 | 720 | 705.5 | 696.6 /
-0.84% | 714.2 / +1.34% | 707.3 / +0.65% | +1.51% |
| DS-V4.1-Flash / consumer | 4096 | 64K | 6 | 720 | 705.5 | 694.4 /
-1.18% | 724.7 / +2.96% | 707.9 / +0.70% | +1.90% |
| DS-V4.1-Flash / consumer | 4096 | 128K | 6 | 720 | 710.7 | 701.3 /
-1.00% | 731.1 / +3.08% | 711.6 / +0.49% | +1.50% |
| DS-V4.1-Flash / consumer | 4096 | 256K | 6 | 720 | 717.5 | 706.1 /
-1.19% | 739.8 / +3.18% | 717.4 / +0.34% | +1.55% |
| DS-V4.1-Flash / consumer | 4096 | 512K | 6 | 420 | 723.2 | 711.8 /
-1.23% | 740.9 / +2.68% | 721.8 / +0.14% | +1.39% |
| DS-V4.1-Flash / consumer | 4096 | 1024K | 6 | 228 | 897.4 | 883.6 /
-1.31% | 934.6 / +4.40% | 895.5 / +0.03% | +1.36% |
| DS-V4.1-Flash / consumer | 8192 | 8K | 6 | 720 | 1162.9 | 1146.0 /
-1.09% | 1180.0 / +1.60% | 1166.8 / +0.63% | +1.74% |
| DS-V4.1-Flash / consumer | 8192 | 16K | 6 | 720 | 1370.2 | 1348.8 /
-1.21% | 1387.1 / +1.34% | 1369.5 / +0.29% | +1.52% |
| DS-V4.1-Flash / consumer | 8192 | 32K | 6 | 720 | 1377.0 | 1354.5 /
-1.29% | 1392.9 / +1.27% | 1374.4 / +0.12% | +1.43% |
| DS-V4.1-Flash / consumer | 8192 | 64K | 6 | 720 | 1381.4 | 1359.1 /
-1.27% | 1418.5 / +2.91% | 1378.7 / +0.14% | +1.43% |
| DS-V4.1-Flash / consumer | 8192 | 128K | 6 | 720 | 1386.5 | 1364.7 /
-1.28% | 1422.1 / +2.81% | 1380.9 / -0.06% | +1.23% |
| DS-V4.1-Flash / consumer | 8192 | 256K | 6 | 720 | 1394.2 | 1367.0 /
-1.63% | 1431.2 / +2.89% | 1387.8 / -0.15% | +1.51% |
| DS-V4.1-Flash / consumer | 8192 | 512K | 6 | 420 | 1406.3 | 1378.4 /
-1.70% | 1441.4 / +2.74% | 1398.4 / -0.26% | +1.47% |
| DS-V4.1-Flash / consumer | 8192 | 1024K | 6 | 228 | 1410.5 | 1386.7 /
-1.41% | 1448.5 / +2.95% | 1403.0 / -0.24% | +1.19% |

</details>

### GPU memory with a query-chunked baseline

- **Measurement** — One real prefill request per model, path and KV
bucket on NVIDIA B200, with Q=8192. The tables report the warmed eager
operator peak in MiB above the PyTorch allocation with caller inputs
resident. This includes outputs, retained operator buffers and execution
temporaries. Model weights, shared inputs and KV storage, allocator
reserves, CUDA Graph pools, compilation and setup peaks are outside the
measurement.
- **Baseline chunking** — DeepGEMM scores one query chunk at a time.
TensorRT-LLM GVR V2 selects from that chunk, writes to its slice of the
final output, and the logits are released before the next chunk.
SGLang’s row-budget policy charges four bytes per score even for BF16. A
static memory fraction of 0.86 and a 20% share of the remaining headroom
gave a 4.99 GiB logits budget. The chunk width is the physical key count
after compression, or 16,384 candidate tokens per row for the consumer.
- **Reading the tables** — Saved MiB = chunked baseline peak − Throwaway
TopK peak. A negative value means Throwaway TopK used more memory. Each
path uses the encoding and precision in its per-length performance table
above. Ordinary and publisher KV buckets include Q. Consumer buckets
report the request’s history length.
- **DS-V4.1-Flash consumer** — Both methods score only the candidate
blocks. The baseline score matrix stays 16,384 columns wide. Throwaway
TopK also retains candidate staging and exact-recovery buffers, and uses
more memory at every tested history length.

<details>
<summary>Kimi-K3.1-Pro</summary>

FP8 Q/K · FP32 logits · FP32 weights

| KV bucket | Q chunks | Baseline (MiB) | Throwaway TopK (MiB) | Saved
(MiB) |
| ---: | ---: | ---: | ---: | ---: |
| 8K | 1 | 348.0 | 619.7 | -271.7 |
| 16K | 1 | 604.0 | 619.7 | -15.7 |
| 32K | 1 | 1,116.0 | 1,131.7 | -15.7 |
| 64K | 1 | 2,140.0 | 1,131.7 | 1,008.3 |
| 128K | 1 | 4,188.0 | 1,643.7 | 2,544.3 |
| 256K | 2 | 5,205.0 | 1,387.7 | 3,817.3 |
| 512K | 4 | 5,198.5 | 1,387.7 | 3,810.8 |
| 1024K | 7 | 5,206.0 | 1,387.7 | 3,818.3 |

</details>

<details>
<summary>DS-V4.1-Flash</summary>

MXFP4 Q/K · BF16 logits · BF16 weights

| KV bucket | Path | Q chunks | Baseline (MiB) | Throwaway TopK (MiB) |
Saved (MiB) |
| ---: | --- | ---: | ---: | ---: | ---: |
| 8K | ordinary | 1 | 108.0 | 167.5 | -59.5 |
| 16K | ordinary | 1 | 172.0 | 167.5 | 4.5 |
| 32K | ordinary | 1 | 300.0 | 199.6 | 100.4 |
| 64K | ordinary | 1 | 556.0 | 296.5 | 259.5 |
| 128K | ordinary | 1 | 1,068.0 | 327.7 | 740.3 |
| 256K | ordinary | 1 | 2,092.0 | 616.2 | 1,475.8 |
| 512K | ordinary | 2 | 2,599.0 | 616.7 | 1,982.3 |
| 1024K | ordinary | 4 | 2,594.5 | 618.7 | 1,975.8 |
| 8K | publisher | 1 | 252.1 | 248.0 | 4.1 |
| 16K | publisher | 1 | 396.1 | 295.6 | 100.5 |
| 32K | publisher | 1 | 684.1 | 424.5 | 259.6 |
| 64K | publisher | 1 | 1,260.1 | 520.0 | 740.1 |
| 128K | publisher | 1 | 2,412.1 | 936.3 | 1,475.8 |
| 256K | publisher | 2 | 2,982.6 | 1,192.8 | 1,789.8 |
| 512K | publisher | 4 | 2,978.0 | 1,706.7 | 1,271.3 |
| 1024K | publisher | 7 | 2,980.8 | 2,732.7 | 248.0 |
| 8K | consumer | 1 | 446.2 | 616.4 | -170.2 |
| 16K | consumer | 1 | 446.2 | 616.4 | -170.2 |
| 32K | consumer | 1 | 446.2 | 616.4 | -170.2 |
| 64K | consumer | 1 | 446.2 | 615.4 | -169.2 |
| 128K | consumer | 1 | 446.2 | 615.4 | -169.2 |
| 256K | consumer | 1 | 447.0 | 615.4 | -168.4 |
| 512K | consumer | 1 | 446.2 | 615.4 | -169.2 |
| 1024K | consumer | 1 | 446.2 | 615.4 | -169.2 |

</details>

<details>
<summary>DS-V3.2</summary>

FP8 Q/K · FP32 logits · FP32 weights

| KV bucket | Q chunks | Baseline (MiB) | Throwaway TopK (MiB) | Saved
(MiB) |
| ---: | ---: | ---: | ---: | ---: |
| 8K | 1 | 348.0 | 653.8 | -305.8 |
| 16K | 1 | 604.0 | 653.8 | -49.8 |
| 32K | 1 | 1,116.0 | 654.7 | 461.3 |
| 64K | 1 | 2,140.0 | 909.8 | 1,230.2 |
| 128K | 1 | 4,188.0 | 1,677.8 | 2,510.2 |
| 256K | 2 | 5,203.0 | 1,421.8 | 3,781.2 |
| 512K | 4 | 5,198.5 | 1,421.8 | 3,776.7 |
| 1024K | 7 | 5,198.0 | 1,422.7 | 3,775.3 |

</details>

<details>
<summary>Qwen3.8-Flash-Next</summary>

FP8 Q/K · FP32 logits · FP32 weights

| KV bucket | Q chunks | Baseline (MiB) | Throwaway TopK (MiB) | Saved
(MiB) |
| ---: | ---: | ---: | ---: | ---: |
| 8K | 1 | 108.0 | 158.0 | -50.0 |
| 16K | 1 | 172.0 | 158.0 | 14.0 |
| 32K | 1 | 300.0 | 286.0 | 14.0 |
| 64K | 1 | 556.0 | 286.0 | 270.0 |
| 128K | 1 | 1,068.0 | 414.0 | 654.0 |
| 256K | 1 | 2,092.0 | 606.0 | 1,486.0 |
| 512K | 1 | 4,140.0 | 606.0 | 3,534.0 |
| 1024K | 2 | 5,162.0 | 606.0 | 4,556.0 |

</details>

<details>
<summary>GLM-5.3-Flash</summary>

FP8 Q/K · FP32 logits · FP32 weights

| KV bucket | Q chunks | Baseline (MiB) | Throwaway TopK (MiB) | Saved
(MiB) |
| ---: | ---: | ---: | ---: | ---: |
| 8K | 1 | 108.0 | 187.7 | -79.7 |
| 16K | 1 | 172.0 | 187.7 | -15.7 |
| 32K | 1 | 300.0 | 315.7 | -15.7 |
| 64K | 1 | 556.0 | 380.7 | 175.3 |
| 128K | 1 | 1,068.0 | 443.7 | 624.3 |
| 256K | 1 | 2,092.0 | 635.7 | 1,456.3 |
| 512K | 1 | 4,140.0 | 635.7 | 3,504.3 |
| 1024K | 2 | 5,157.0 | 635.7 | 4,521.3 |

</details>

<details>
<summary>DS-V4-Flash</summary>

MXFP4 Q/K · FP32 logits · FP32 weights

| KV bucket | Q chunks | Baseline (MiB) | Throwaway TopK (MiB) | Saved
(MiB) |
| ---: | ---: | ---: | ---: | ---: |
| 8K | 1 | 100.0 | 191.8 | -91.8 |
| 16K | 1 | 164.0 | 191.8 | -27.8 |
| 32K | 1 | 292.0 | 255.8 | 36.2 |
| 64K | 1 | 548.0 | 383.8 | 164.2 |
| 128K | 1 | 1,060.0 | 575.8 | 484.2 |
| 256K | 1 | 2,084.0 | 575.8 | 1,508.2 |
| 512K | 1 | 4,132.0 | 575.8 | 3,556.2 |
| 1024K | 2 | 5,150.0 | 575.8 | 4,574.2 |

</details>

<details>
<summary>DS-V4-Pro</summary>

MXFP4 Q/K · FP32 logits · FP32 weights

| KV bucket | Q chunks | Baseline (MiB) | Throwaway TopK (MiB) | Saved
(MiB) |
| ---: | ---: | ---: | ---: | ---: |
| 8K | 1 | 116.0 | 207.8 | -91.8 |
| 16K | 1 | 180.0 | 336.7 | -156.7 |
| 32K | 1 | 308.0 | 336.7 | -28.7 |
| 64K | 1 | 564.0 | 368.7 | 195.3 |
| 128K | 1 | 1,076.0 | 591.8 | 484.2 |
| 256K | 1 | 2,100.0 | 848.8 | 1,251.2 |
| 512K | 1 | 4,148.0 | 1,103.8 | 3,044.2 |
| 1024K | 2 | 5,166.0 | 1,103.8 | 4,062.2 |

</details>

<details>
<summary>GLM-5.3</summary>

FP8 Q/K · FP32 logits · FP32 weights

| KV bucket | Q chunks | Baseline (MiB) | Throwaway TopK (MiB) | Saved
(MiB) |
| ---: | ---: | ---: | ---: | ---: |
| 8K | 1 | 348.0 | 619.7 | -271.7 |
| 16K | 1 | 604.0 | 619.7 | -15.7 |
| 32K | 1 | 1,116.0 | 1,131.7 | -15.7 |
| 64K | 1 | 2,140.0 | 1,131.7 | 1,008.3 |
| 128K | 1 | 4,188.0 | 1,643.7 | 2,544.3 |
| 256K | 2 | 5,205.0 | 1,387.7 | 3,817.3 |
| 512K | 4 | 5,198.5 | 1,387.7 | 3,810.8 |
| 1024K | 7 | 5,205.3 | 1,387.7 | 3,817.5 |

</details>

### Limitations

- **Hardware and shape** — Single- and multi-request prefill require
SM100 or SM103, contiguous K and head dimension 128. Performance
measurements cover B200 (SM100).
- **Capacity and alignment**
- Full-domain selection accepts up to 1,048,576 compressed K rows per
request. A candidate consumer can also address the current query chunk,
so each request can address up to `1,048,576 + max_chunk_size` rows.
- The reserved Q capacity (`max_chunk_size`) must be a multiple of 64
rows for 4 heads, 8 rows for 32 heads, or 4 rows for 64 heads. MXFP8 and
MXFP4 also require K storage in multiples of 256 rows. For example,
1,000 live K rows fit in a 1,024-row buffer; pass the live length to
`plan()`.

- For packed requests, `max_chunk_size` bounds total Q and
`max_context_length` bounds KV per request. Floor the compressed length
separately for each request before concatenating K and scales.
- Exhaustive selection uses the capacity of the entire K pool. When
multiple short requests share a large pool, rows with more than K
visible keys can use threshold sampling.

- A publisher workspace supports up to 65,528 aligned Q rows per
request. Performance tests cover batch sizes through 16 and correctness
tests also exercise 17.

- **Candidate blocks**
- DS-V4.1-Flash publishers and consumers use separate wrappers. Both
require MXFP4, a compression ratio of 1 and request-local causal key and
block indices starting at zero.
- The publisher supplies a contiguous CUDA `int32[Q, 2048]` table. Each
entry identifies eight consecutive keys in the source K pool. For each
query, the first `min(ceil(visible_keys / 8), 2048)` entries must be
distinct block IDs in ascending order and include the latest visible
block. Fill the remaining entries with `INT32_MAX`. The consumer returns
token indices in the original request.

- **CUDA Graph replay**
- Prepare the wrapper and each layer’s K and scale buffers before
capture. A graph binds those buffer addresses and the supplied Q row
count (`num_query_rows`). Update input values in place and use `plan()`
to change the live Q or KV length within the prepared capacity.
- For example, a graph captured with an 8,192-row Q buffer can process
4,096 live rows in that buffer. Passing a 4,096-row Q tensor or
switching to a different K or scale buffer requires a graph captured for
that binding.
- Keep captured buffers alive while the graph is in use. Calls sharing
one wrapper use the same workspace and must run serially. Copy any token
indices or candidate blocks you need to retain before the next call
overwrites them.

## 🔍 Related Issues

[Tracking issue
#8109](https://github.com/flashinfer-ai/flashinfer/issues/8109)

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

The applicable hooks passed on all changed files, including mypy, Ruff
and formatting.

## 🧪 Tests

- [x] **API regression** — Added coverage for a non-Tensor output
argument on the consumer path.
- [x] **GPU correctness** — Tests cover cutoff ties, NaNs, candidate
publication and consumption, and CUDA Graph replay with ragged H4/H64
requests. Packed deterministic results are checked against
single-request indices.
- [x] **Real inputs** — The benchmark verifies that paired methods use
the same physical GPU, request order, input digests and physical K
lengths. It also checks replay counts, timing validity and operator
error flags.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: targeted CI covers the changed experimental API and kernel
tests.

  Suggested CI targets are listed in the experimental test block below.

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #8109
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [x] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [x] The experimental tests passed on B200. Run the continuous-key
example with `python tests/experimental/attn_scores/example.py`.
- [x] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [x] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

```experimental-tests
tests/experimental/attn_scores/test_mqa_topk_api.py
tests/experimental/attn_scores/test_selective_topk.py
```

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Selective TopK now supports packed multi-request prefill,
candidate-block publication and reuse, and per-query valid lengths.
* Added deterministic tie-breaking, optional sorted results, compression
ratio 2, and support for additional model configurations, including
Kimi-K3.1-Pro and DS-V4.1-Flash.
* Benchmarks now cover multiple requests and report
deterministic-selection and sorting settings.
* **Bug Fixes**
* Improved handling of partial query rows and invalid candidate inputs.
NaN scores no longer qualify as threshold matches in affected selection
paths.
* **Documentation**
* Expanded guidance on candidate workflows, capacity limits, and
benchmark options.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Shijie Wang <jaywan@nvidia.com>

### [0bb6eeb](https://github.com/flashinfer-ai/flashinfer/commit/0bb6eeb0c81a4d69b5bdbbcf901622e2e8b4e905)

- **作者**: kangbintNV
- **时间**: 2026-12-03T03:05:18Z
- **提交信息**: ci: route Bot Run Request Check Luna to OpenAI cloud (#10313)

<!-- .github/pull_request_template.md -->

## 📌 Description

Switch the Bot Run Request Check model from `azure/openai/gpt-6-luna` to
`openai/openai/gpt-6-luna` after the Azure route was reported
unavailable. This selects the OpenAI cloud route through the existing
Inference Hub integration.

The model is part of the existing analysis cache key, so prior
Azure-route analysis will be invalidated automatically.

## 🔍 Related Issues

Follow-up to #10020.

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

- [x] Tests have been added or updated as needed (configuration-only
change; existing suites used).
- [x] Focused local tests pass:
- `python3 -m unittest discover -s scripts/infra/tests -p
test_check_bot_run_request.py`
- `python3 -m unittest discover -s tests/infra/test_sharding -p
test_ai_scope_transport.py`
  - Model selection and analysis-cache invalidation assertions.
- `pre-commit run --files .github/workflows/bot-run-request-check.yml`
and `git diff --check`.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: Not required; this changes one workflow model identifier.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/infra/test_sharding/test_ai_scope_transport.py`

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

Live inference availability has not been verified. The
`pull_request_target` workflow executes trusted default-branch source,
so this PR cannot demonstrate the new route before merge.

AI assistance: prepared and validated with OpenAI Codex.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
  * Updated the AI model used for automated run requests.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [874ed32](https://github.com/flashinfer-ai/flashinfer/commit/874ed32379b199b6d1b86c49c4d84ae1301e9d43)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-03T02:23:45Z
- **提交信息**: feat(moe_ep): add Blackwell variant selection and v2 tuning (#10009)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add `kernel_variant="auto"` to select between Blackwell Standard
inference and GenPhase. With `knobs="auto"`, warmup tunes within each
eligible variant and compares their winners. These candidates use
complete-forward timing, including staging, compute and output handling;
fixed-variant tuning uses the same boundary. Compilation, weight
preparation and workspace allocation stay outside measurement. Save both
per-variant winners and the overall choice in the managed v2 cache.

Move the retained NVFP4, BF16, BF16/MXFP8 and BF16/NVFP4 tuners to v2
controls as well. Keep their native grids and timing methods. Trials
follow the caller's copy or view output path, include CAKE reduction
when the layer uses it, and bind graph launches to the capture stream.
Repeated retained warmups inside a tuning context reconsider selection
when the live workload changes; ordinary prepared forwards keep their
installed plan.

Blackwell knob modes now match Rubin:

| `knobs` | Behavior |
| --- | --- |
| `None` | Use configured fields and built-in defaults without cache
lookup or tuning. |
| `"cache"` | Load compatible MegaMoE file results, then fall back to
heuristics without tuning. |
| `"auto"` | Use v2 lookup and replay; search cache misses when
`autotune_v2()` enables tuning. |
| Dictionary | Use explicit knobs. |

Existing Blackwell callers relying on implicit file lookup with `None`
must switch to `"cache"`. Partial GenPhase dictionaries use defaults for
unspecified fields. `create_workspace(..., knobs=None)` still inherits
the layer configuration.

Fixed-variant replay supports compatible live-token buckets and
full-capacity records from other capacities. Enabled tuning requires
exact workload coverage. The offline CLI searches afresh and saves
managed results alongside the MegaMoE compatibility file. Selection
belongs to each workspace. Tune before capture normally; later selection
can replace a captured default while retaining storage used by existing
graphs.

## 🔍 Related Issues

- [#6534](https://github.com/flashinfer-ai/flashinfer/pull/6534): shared
delegated tuning protocol and managed v2 storage.
- [#7523](https://github.com/flashinfer-ai/flashinfer/pull/7523):
initial Blackwell Standard and GenPhase v2 integration.
- [#7911](https://github.com/flashinfer-ai/flashinfer/pull/7911): Rubin
variant selection and complete-forward tuning.
- [#8576](https://github.com/flashinfer-ai/flashinfer/pull/8576): outer
selection across explicit Mega and split EP plans.
- [#9817](https://github.com/flashinfer-ai/flashinfer/pull/9817): SM100
Standard offline profiles and explicit legacy CLI selection.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks on the changed files and fixed any reported
issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] Targeted checks passed.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

828 host checks and pre-commit passed. All five retained formats passed
SM100 EP1/EP2 checks, including cache reuse and CUDA graphs. CAKE and
raw NVFP4 graph timing also passed with empty captures rejected. Earlier
checks covered Standard/GenPhase on SM100 EP4 and SM107 EP2.

Suggested CI test targets: `tests/moe_ep/test_sm100_tuning_protocol.py`,
`tests/moe_ep/test_sm100_variant_selection.py`,
`tests/moe_ep/test_sm100_auto_multirank.py`,
`tests/moe_ep/test_sm107_variant_selection_multirank.py`,
`tests/moe_ep/test_sm100_retained_auto_multirank.py`,
`tests/cpu/moe_ep/test_retained_tuning_protocol.py`.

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

The saved Standard/GenPhase choice is keyed by the exact per-rank live
counts. Bucket and capacity fallback apply to knobs for a fixed variant.
Retained NVFP4 keeps its `_legacy` kernel selector and can be listed
separately in `AutoConfig`.

Assisted by Codex.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added automatic selection between standard inference and GenPhase
variants for supported Blackwell workloads, including during
`autotune_v2()` warmup.
* Added explicit cached-profile selection; unspecified knob settings use
built-in defaults without cache lookup.
* Expanded retained-kernel tuning and compatible profile replay across
supported workloads, live-token counts, and capacities.
* Added automatic variant selection for supported SM100 configurations.
* **Bug Fixes**
* Graph-capture-rejected candidates no longer stop a search; fatal
preparation errors still surface.
* Improved tuning behavior for prepared workspaces and single-rank
execution.
* **Documentation**
* Clarified tuning options, variant selection, replay behavior, and
configuration eligibility.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [0abd4cc](https://github.com/flashinfer-ai/flashinfer/commit/0abd4cc3475dded188497683e816a1a43e8b2e8f)

- **作者**: Devanshi Jain
- **时间**: 2026-12-03T02:03:27Z
- **提交信息**: fix(batch_invariant): zero the V rows below a unit's first visible key under key ranges and key sets (#10273)

<!-- .github/pull_request_template.md -->

## 📌 Description

with `batch_invariant=True`, a nan in a kv page before the first key any
row sees still makes the output nan under key ranges and custom masks:
#10195's input through the ranges wrapper gives 105 of 309 non-finite
tokens on a b200 (causal: 0).

cause: since #10257, `first_key` is 0 under key ranges and custom masks
(#9750), so #10228 zeroes no v rows below it there.

fix: the planner writes each unit's lowest visible key to descriptor
field 15 (`F_KEY_LO`), and the row body zeroes the v rows below it.

limit: with `use_cuda_graph=True`, custom masks keep the bound 0, as on
main (no v rows below the first visible key are zeroed): its planner
(`build_array_plan`) copies nothing of the masks to the host. follow-up:
fill field 15 on the device, without a readback.

| non-finite query tokens of 309, b200, head dim 64 / 128 / 256 | main |
this pr |
|---|---|---|
| causal wrapper, nan pages before the window | 0 | 0 |
| ranges wrapper without a range, same pages | 105 | 0 |
| every row's range below its window, nan pages below the ranges | 309 |
0 |
| custom mask = each row's window (eager plan), nan pages before the
window | 105 | 0 |

- clean caches: 237 of 237 outputs bitwise equal to main.
- kernel time: all 132 cells within -1.2% to +1.8% of main (main vs
main: -1.5% to +2.4%).
- custom-mask `plan()`: +0.16 to +0.47 ms on the host; causal `plan()`
within 1%.

<details><summary>full description</summary>

with `batch_invariant=True`, a nan in a kv page that lies before the
first key any query row sees still makes the output nan under key ranges
and custom masks: #10195's input through the ranges wrapper gives 105 of
309 non-finite query tokens on a b200 (the causal wrapper: 0).
cause: #10228 zeroes the v rows a unit (one 128-row query tile of one kv
head) holds below `first_key`, because a masked key has weight +0 and +0
× nan = nan. since #10257, `first_key` is 0 under key ranges and custom
masks (#9750): a row there may see keys before its window, so nothing is
zeroed.
fix: the planner writes the unit's lowest visible key to descriptor
field 15 (`F_KEY_LO`; as `F_NPAGES` only the swaps body reads that
field, and it never runs these modes), and the row body zeroes the v
rows below it:
- key ranges: the smaller of the first row's window start and the lowest
range start of the unit's rows (`build_plan`'s `lo_min`).
- custom masks: the smallest first visible key of the unit's rows
(`KeySets.key_first`), a new entry of the per-token summary
`pack_key_sets` already copies to the host.
- paired placement: the smaller of its two q tiles' bounds.

keys above that bound that no row sees (e.g. between a row's range and
its window) stay unzeroed, as before.

| non-finite query tokens of 309, b200, head dim 64 / 128 / 256 | main |
this pr |
|---|---|---|
| causal wrapper, nan pages before the window | 0 | 0 |
| ranges wrapper without a range, same pages | 105 | 0 |
| every row's range below its window, nan pages below the ranges | 309 |
0 |
| custom mask = each row's window (eager plan), nan pages before the
window | 105 | 0 |

- clean caches: 237 of 237 output tensors are bitwise equal to main
(causal, non-causal, key ranges, custom masks; windows none / 127 /
1024; prefill and decode).
- kernel time (b200, cupti, cold l2): all 132 timed cells are within
-1.2% to +1.8% of main (main vs main: -1.5% to +2.4%); one cell, d 256
window-127 custom-mask decode (21.6 us), read +2.5% and +2.7% in two
earlier pairs of runs on the same kernel code.
- `plan()` host time with a custom mask: +0.16 to +0.47 ms (prefill 2 x
4096: 4.97 → 5.44 ms); causal `plan()` is unchanged (within 1%).

</details>

## 🔍 Related Issues

follow-up to #10228 for key ranges and custom masks (#10195's input);
#9750, #10257. #10264 adds causal-mode tests and does not overlap.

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
`tests/attention/test_batch_invariant_attention_ranges.py
tests/attention/test_batch_invariant_attention.py
tests/attention/test_batch_invariant_attention_spec_verify.py
tests/attention/test_batch_invariant_attention_call_shape.py`

<details><summary>details, mutants and raw output</summary>

- setup: 1x b200 (driver 615.71.09), torch 2.12.0+cu132, cuda 13.2,
nvidia-cutlass-dsl 4.8.1; main 283e69ad4 vs this branch at 11e6c5034, a
fresh jit workspace per tree. the rerun on 5501ff505 (the last block of
the raw output) ran on another b200 with the same driver, torch, cuda
and nvidia-cutlass-dsl 4.8.1. ranges wrapper =
`BatchPrefillWithCausalBidirectionalRangesWrapper`; custom masks go
through `BatchPrefillWithPagedKVCacheWrapper(custom_mask=...)`.
- by file:
- `plan.py`: `F_KEY_LO = F_NPAGES`. `build_plan` writes the unit's bound
there under key ranges (its `lo_min`) and custom masks (the smallest
`key_first` over the unit's tokens, so `kv_len` when no token of the
unit has a visible key; 0 without `key_first`). the array planner of the
fixed launches, and its same-shape shortcut, write 0 under custom masks.
- `engine.py`: `KeySets.key_first`, per token its first visible key
(`kv_len` without one), computed in `pack_key_sets` and copied to the
host with the tile summary in the same copy; `plan_attention` passes it
to `build_plan` as `key_first`, a keyword-only argument read together
with `key_tiles`.
- `blocks/mma.py`, `blocks/kernel.py`: `unit_first_key` reads `F_KEY_LO`
under these two modes and calls `first_key` under the others; the paired
loop takes the smaller of tile a's and tile b's.
- why field 15 and not a 17th field: `DESC_FIELDS = 16` is also the row
width of the key-range and key-set tables appended to the descriptor
(`RANGE_ROW_TOKENS = DESC_FIELDS // 2`) and of the paired table, so a
new field moves those layouts. field 14 is already reused the same way
(`F_VIS = F_KVPTR0`).
- what stays as before: only keys below the unit's first visible key are
zeroed. a nan in a key that no row sees above it still reaches p·v:
between a row's range and its window, an unset key inside a custom
mask's span, or the pages between a sink range `[0, 4)` and a window
(the bound is 0 there).
- tests (all in `test_batch_invariant_attention_ranges.py`):
- `test_nan_pages_before_the_window_without_a_range`,
`test_nan_pages_below_the_lowest_range`,
`test_key_sets_ignore_nan_pages_before_the_first_visible_key` (head dim
64 / 128 / 256): nan pages vs the clean cache, bitwise.
- `test_the_zeroed_rows_end_at_the_first_visible_key` (key ranges and
custom masks x 3 head dims): the key just below the first visible key
holds nan and v at that key is 48; the bits equal the cache without the
nan (catches a bound one key too low) and the output matches the fp32
reference (catches a bound one key too high).
- `test_paired_tiles_take_the_smaller_first_key` (head dim 64, both
modes): tile b's range starts 20 keys below tile a's window in the same
128-key tile; three paired configs at sm count 1 (tiles a and b in one
cta, asserted) give the unpaired config's bits.
- `test_planner_gives_each_unit_the_first_key_its_rows_see` (no gpu):
field 15 per mode, split units, the custom-mask summary (packed and
unpacked masks), the array planner and its shortcut.
- updated: `test_planner_takes_the_hull_of_the_visible_keys` compares
the key-ranges plan without a range to the causal plan on fields 0-14
and checks that field 15 is 0 there (no window).
- not a duplicate: open prs and issues searched on 12/02 (key ranges,
custom mask, nan, `first_key`, `zero_v_outside`, `F_NPAGES`,
`DESC_FIELDS`): only #10264 (test-only, causal mode) is related. #9741
(draft) widens the descriptor to 17 fields and leaves field 15 alone.

```text
every run below is on 11e6c5034 (main 283e69ad4 for the main side), except the last block
the 19 new or updated cases (-k "first_key_its_rows_see or hull_of_the_visible_keys or nan_pages or zeroed_rows_end or paired_tiles")
  main     19 failed, 59 deselected, 25 warnings in 4.68s   (17 nan or non-matching outputs; the 2 planner tests: no plan.F_KEY_LO)
  head     19 passed, 59 deselected, 233 warnings in 53.42s   (cold jit cache)
           19 passed, 59 deselected, 25 warnings in 3.64s   (warm)
non-finite query tokens of 309 (gap_count.py; the same at head dim 64, 128 and 256)
  main     causal 0, ranges without a range 105, ranges below the window 309, custom mask 105
  head     causal 0, ranges without a range 0, ranges below the window 0, custom mask 0
clean caches, main vs head (bits_dump.py): 237 tensors, 237 bitwise equal, 0 differ
  causal 45/45, non-causal 12/12, key ranges 96/96 (none / random / below the window), custom masks 84/84
nan caches (4 requests; key ranges none / below the window, custom mask window / below; 3 head dims)
  each request alone vs in the batch: 48/48 bitwise; batched nan vs batched clean: 12/12
planner tables (equiv_dump.py, cpu, 300 random batches over the 4 modes, unit kinds, merges and budgets, 17 refused as inputs; 81 key-set packs)
  causal / non-causal plans identical to main: 140 of 140; key-range / key-set plans: 139 of 143 differ from main in field 15 only, the other 4 have no units
  key-set packs: tile_first / tile_last / words identical to main in 81 of 81
mutants (one edit each on head; tests run)
  key-range bound + 1 in build_plan (ranges file)            41 failed, 37 passed   (#9750's reference and cross-mode tests included)
  custom-mask bound + 1 in build_plan (-k new or key_set)     8 failed, 13 passed
  key_first not passed by plan_attention (-k new)             7 failed, 11 passed
  kernel reads F_KEY_LO + 1 (-k new)                         11 failed, 7 passed
  kernel reads F_KEY_LO - 1 (-k new)                          8 failed, 10 passed
  paired loop drops tile b's bound (-k new or config)         2 failed, 19 passed   (the 2 paired tests)
whole files on head
  test_batch_invariant_attention_ranges.py        78 passed, 677 warnings in 206.52s (0:03:26)
  test_batch_invariant_attention_call_shape.py    89 passed, 235 warnings in 56.52s
  test_batch_invariant_attention_spec_verify.py   114 passed, 863 warnings in 233.54s (0:03:53)
  tests/batch_invariant/test_lean.py              3 passed, 2 skipped, 22 warnings in 100.99s (0:01:40)   (skips: no lean toolchain)
  test_batch_invariant_attention_gather.py        347 passed, 1 skipped, 2358 warnings in 997.01s (0:16:37)   (skip: opt-in stress case)
  test_batch_invariant_attention.py               600 passed, 7 skipped, 3379 warnings in 1361.40s (0:22:41)   (skips: 3 paired d 128 cases need a 328 KB part, 4 need a hardware row maximum)
kernel time, head / main (cupti via bench_gpu_time, cold l2; median of each run's iterations, then of two runs per tree;
d 64 / 128 / 256; prefill 2 x 4096, a 309-token mix, 4 x 512 chunks on 8192 keys, decode 64 x 4096; windows 127 / 1024 / none)
  causal          36 cells  0.991 .. 1.007
  ranges none     36 cells  0.996 .. 1.018
  ranges below    24 cells  0.989 .. 1.018
  custom mask     36 cells  0.988 .. 1.013
  main vs main    132 cells 0.985 .. 1.024   (head vs head: 0.981 .. 1.040)
  two earlier pairs on 8eefce85e / 75b2effea (same kernel code, same field 15 values) read d 256 window-127 custom-mask decode
  at +2.5% / +2.7% (21.6 -> 22.2 / 22.3 us); this pair: 21.60 / 21.66 -> 21.76 / 21.82 us (+0.7%)
plan() host time, perf_counter around wrapper.plan() with cuda synchronize, median of 30 after 5 warm-ups, two runs per tree,
d 128, 32 / 8 heads, page 16; custom mask = each row's 1024-key window; control: causal with window_left=1024 (plan_time.py)
                        custom mask main -> head            causal main -> head
  prefill 2 x 4096      4.945 / 4.995 -> 5.452 / 5.421 ms     3.841 / 3.837 -> 3.885 / 3.851 ms
  4 x 512 on 8192 keys  2.138 / 2.230 -> 2.335 / 2.351 ms     1.191 / 1.228 -> 1.197 / 1.202 ms
  decode 64 x 4096      9.556 / 10.321 -> 9.995 / 10.382 ms   1.590 / 1.618 -> 1.598 / 1.595 ms
rerun on 5501ff505 (key_first as build_plan's own argument, the test docstring; no kernel change since 11e6c5034)
  planner tables (equiv_dump.py, the same 300 batches; key-set plans with and without key_first): identical to 11e6c5034, packs 81 of 81
  the 19 new or updated cases   19 passed, 59 deselected, 233 warnings in 68.37s (0:01:08)   (cold jit cache)
  mutant: plan_attention passes key_first=None   7 failed, 12 passed   (the key-set cases)
  non-finite query tokens of 309: causal 0, ranges without a range 0, ranges below the window 0, custom mask 0 (head dim 64 / 128 / 256)
  clean caches: 237 tensors, bitwise equal to main 237 / 237 and to 11e6c5034 237 / 237
  nan caches: alone vs batched 48/48, batched nan vs clean 12/12
  whole files
    test_batch_invariant_attention_ranges.py        78 passed, 557 warnings in 166.11s (0:02:46)
    test_batch_invariant_attention.py               600 passed, 7 skipped, 4102 warnings in 1552.15s (0:25:52)   (the same 7 skips as above)
    test_batch_invariant_attention_call_shape.py    89 passed, 88 warnings in 19.68s
    test_batch_invariant_attention_spec_verify.py   114 passed, 607 warnings in 162.33s (0:02:42)
    test_batch_invariant_attention_gather.py        347 passed, 1 skipped, 1792 warnings in 860.18s (0:14:20)   (the opt-in stress case)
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

* **Bug Fixes**
* Fixed attention results becoming corrupted when stale or invalid cache
values occur before the first key visible to a query.
* Improved handling of keys outside the visible range in ranged and
key-set attention modes, including paired query tiles. Masked cache
values no longer affect output calculations, keeping results consistent
with clean-cache computations.
* Corrected the boundary used to exclude cache values, so attention
calculations respect the earliest key visible to each query block.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Vincent Tombari <34876120+Vinnie6167@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [669d997](https://github.com/flashinfer-ai/flashinfer/commit/669d997b73bb13c4b31b59bb310f6e4eb6815dc5)

- **作者**: Wookje Han
- **时间**: 2026-12-03T01:45:18Z
- **提交信息**: feat(moe): accept routing_metadata in the prims_ts NVFP4 MoE (#10080)

<!-- Title: feat(moe): accept routing_metadata in the prims_ts NVFP4 MoE
-->

## 📌 Description

1. `prims_ts_fp4_block_scale_routed_moe`,
`prims_ts_fp4_block_scale_moe_partitioned` and
`prims_ts_fp4_block_scale_moe` take `routing_metadata=`, built by the
existing `trtllm_moe_allocate_routing_metadata_multi_tile` /
`populate_trtllm_moe_routing_metadata_`, and then skip the routing
kernel.
2. prims_ts reuses the TRT-LLM routing, so the metadata is the same one
`trtllm_fp4_block_scale_routed_moe` takes; the partitioned op feeds it
to both partitions.
3. `prims_ts_fp4_block_scale_moe_routing_tile_n` returns the tile the
call will run, as `trtllm_fp4_block_scale_moe_routing_tile_n` does for
trtllm-gen. The caller then populates a single slot. With
`partition_strategy=` it answers for the partitioned op.

Changes:
- `trtllm_moe_run_routing_fp4_nvfp4` (staged routing for prims_ts) takes
the metadata tensors. When given, it validates them against the tile
(`validateRoutingMetadata`), binds them and skips the routing kernel;
the GEMM buffers are sized as before.
- The prims_ts FP4 ops pick the tactic and the slot: the tuned or
default tactic when its tile has a slot, else the first valid tactic of
the first slot's tile.
- `prims_ts_fp4_block_scale_moe_routing_tile_n`: shares the ops'
runner/input setup (`_prims_ts_fp4_moe_setup`) and tactic lookup (no
launch, no tuning), as `trtllm_fp4_block_scale_moe_routing_tile_n`
shares `_fp4_moe_runner_and_tuning_config`. It returns None wherever the
call would refuse the config.
- NVFP4 activations and precomputed routing only. `routing_replay_out`
and fused shared experts raise `ValueError`. Autotuning still profiles
the call with routing included.

```python
tile_n = prims_ts_fp4_block_scale_moe_routing_tile_n(topk_ids, hs_meta, hs_scale_meta, ...)  # cache lookup only
meta = trtllm_moe_allocate_routing_metadata_multi_tile(
    topk_ids, num_experts=..., top_k=..., local_expert_offset=..., num_local_experts=...,
    tile_ns=(tile_n,), routing_input_mode=RoutingInputMode.PackedPrecomputed)
populate_trtllm_moe_routing_metadata_(meta, topk_ids)  # e.g. on a side stream
prims_ts_fp4_block_scale_routed_moe(..., topk_ids=topk_ids, routing_metadata=meta.slots[0])
```

## 🔍 Related Issues

- Same metadata API as #9745 (routing tile query) for
`trtllm_fp4_block_scale_routed_moe`.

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

Suggested CI test targets:
`tests/moe/test_prims_ts_fp4_routing_metadata.py
tests/prims_ts/test_moe_partition_execution.py tests/cpu/prims_ts
tests/moe/test_trtllm_fp4_routed_moe_routing_metadata.py`

- New `tests/moe/test_prims_ts_fp4_routing_metadata.py` (metadata
populated on a side stream):
- routed op, bitwise equal to the call without metadata, M = 8 / 64 /
512 / 2048, finalized and unfinalized;
- partitioned op (SM107), bitwise equal, M = 8 / 64 / 512 / 1024,
finalized and unfinalized;
- a single slot runs its own tile; CUDA-graph replay follows new
routing; logits routing is rejected.
- On SM107 also passing:
`tests/prims_ts/test_moe_partition_execution.py`, `tests/cpu/prims_ts`,
`tests/moe/test_trtllm_fp4_routed_moe_routing_metadata.py`.

## Reviewer Notes

- The C++ entry gains one `Array<Tensor>` argument before
`routing_replay_out`; its only caller is the prims_ts NVFP4 runner.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* NVFP4 MoE calls can use precomputed routing metadata across standard,
partitioned, and routed execution, subject to compatibility
requirements. Matching metadata can run its specified routing tile
without recalculating routing.
* Added a helper to query the routing tile for supported configurations
without launching execution; unsupported configurations return no tile.
* **Bug Fixes**
* Added validation for metadata compatibility, including tile selection
and expert intervals, to catch mismatches before execution. Metadata is
also checked against supported activation and execution options.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [bfdc52e](https://github.com/flashinfer-ai/flashinfer/commit/bfdc52e56a0fd3cd6443afcae639776e3be4c7cc)

- **作者**: ShawRong
- **时间**: 2026-12-03T01:42:18Z
- **提交信息**: feat(resserve): add experimental KEXT and MEXT kernels (#6889)

## 📌 Description

[1/2] Add ResServe NVFP4 KExt/MExt as explicit experimental tensor APIs
on SM100:

- **KExt:** append selected-channel activation residue along K, then use
upstream FP4 GEMM.
- **MExt:** quantize adjacent base/residue rows and fold their GEMM
accumulators in FP32 before FP16/BF16 conversion, using one shared
global multiplier.

Public entry points are in `flashinfer.resserve`; JIT backends stay
under `flashinfer/experimental/`. Checkpoint parsing, scale preparation
and projection fusion remain caller responsibilities. No automatic
backend selection or AOT registration is added.

Only the adjacent row-pair TMA path is retained. Unused tile8
M-fold/direct-store modes and their weight-permutation support have been
removed. Alpha is read after `griddepcontrol_wait`, matching upstream
#7288, and must stay unchanged until completion. Base-K strided weight
views require separately packed scales. MExt uses persistent CuTe
compilation caching and a static tile policy; the benchmark interleaves
the comparison paths.

The old page128 attention code is excluded. Page32 attention is in [2/2]
#9608.

Ported from [ResServe
51b9068](https://github.com/ShawRong/resserve/commit/51b906836a69fa43915040314df57bc9f23030ad).
Original copyright and license notices are retained.

## 🔍 Related Issues

Tracking issue: #6886. Owner: @ShawRong.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] Pre-commit is installed and hooks are installed.
- [x] Changed-file hooks passed for all 19 PR files.

## 🧪 Tests

- [x] Tests added or updated.
- [x] Declared GPU suites: **64 KExt + 39 MExt = 103 passed**, no
failures or skips.
- [ ] Full-package tests / upstream GPU CI. Upstream GPU CI is pending
authorization.
- [ ] This PR requires full-scope CI. Targeted experimental tests are
sufficient.

Coverage includes decoded numerical references, nonuniform scales,
strided base-K weights across output tiles, changed-input CUDA Graph
replay, quantizer padding and static tile transitions. Five
representative shapes produced bitwise-identical outputs before and
after removal of the legacy modes. The KExt example and a real 8B model
MExt/stock-attention Graph smoke passed with the source overlay; these
are functional checks, not clean-wheel packaging, model-quality or
serving-performance claims.

Suggested CI targets: `tests/experimental/test_resserve_kext.py
tests/experimental/test_resserve_mext.py`

```sh
pytest -q tests/experimental/test_resserve_kext.py tests/experimental/test_resserve_mext.py
python examples/resserve/kext.py
python examples/resserve/bench_mext.py
```

## 🔬 Experimental Track

- [x] Experimental API/backend; tracking issue: #6886.
- [x] Core changes are limited to thin entry points and validation.
- [x] Correctness tests and runnable examples are included.
- [x] No AOT registration or automatic backend selection.
- [x] Test scope is declared below.

```experimental-tests
tests/experimental/test_resserve_kext.py
tests/experimental/test_resserve_mext.py
```

## Reviewer Notes

The public GEMM uses adjacent row pairs from `nvfp4_quantize_residue`,
not tile8 ordering. Weight extension for KExt is prepared before
quantization; it must match the selected-channel order. AI-assisted
integration and review.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added experimental ResServe NVFP4 quantization with selected-channel
or row-pair residue support, plus residue-aware matrix multiplication on
supported GPUs.
* Added runnable examples and a benchmark comparing fused and upstream
matrix multiplication paths.
* **Documentation**
* Added API guides covering supported inputs, usage, and execution
requirements.
* **Tests**
* Added GPU-gated coverage for quantization, residue reconstruction,
matrix multiplication, and CUDA graph replay.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [2b2df4d](https://github.com/flashinfer-ai/flashinfer/commit/2b2df4d9f69b7d3ffee390ec1e60218711383076)

- **作者**: Mr Knight
- **时间**: 2026-12-03T01:18:02Z
- **提交信息**: perf(moe_ep): SM120 nosync MegaMoE: further optimization, large-EP support (up to 32 ranks across hosts), up to 224 tokens per rank (#9657)

<!-- .github/pull_request_template.md -->

## 📌 Description

Follow-up to #8806 (the SM120 MXFP4 × MXFP8 nosync MegaMoE kernel, now
on `main`). This PR does two things: it further optimizes the kernel,
and it adds large-EP support (across hosts, up to 32 ranks). With both,
the kernel now beats cake up to 224 tokens per rank, so the per-rank cap
of the switch moves from 128 to 224, and large EP brings a per-expert
bound next to it.

| | `main` (#8806) | this PR |
| --- | --- | --- |
| EP8, 1 → 128 tokens per rank | DeepSeek-V4.1-Flash 242.9 → 1262.8 µs,
GLM-5.3-Flash 201.7 → 980.8 µs | 181.6 → 723.1 µs, 171.0 → 597.9 µs:
1.2–1.75× faster |
| Ranks | one host, EP ≤ 8 (EP16 calls run the configured backend) |
across hosts, up to 32 ranks (P2P within a host's P2P domain, NCCL GIN
elsewhere) |
| EP16, 1 → 128 tokens per rank | cake: 425.1 → 611.5 µs, 427.1 → 611.5
µs | 197.0 → 470.1 µs, 184.3 → 458.9 µs: 1.3–2.3× faster |
| Runs the nosync kernel when | every rank has ≤ `max_tokens_per_rank`
tokens (≤ 128), EP ≤ 8 | every rank has ≤ `max_tokens_per_rank` tokens
(**≤ 224, default 224**) **and** the call averages ≤
`max_tokens_per_expert` (default 128) tokens per expert, EP ≤ 32 |
| 129–224 tokens per rank | cake | the nosync kernel, 6–22% faster than
cake (EP8 GLM-5.3-Flash at 224: even) |

All numbers: RTX 6000D, ConnectX-8 hosts, method in section 4.

### 1. Further optimization of the kernel

The kernel was aligned, phase by phase, with the standalone SM120
MegaMoE kernel it was ported from (`w4a8_rm` and its successor in
[megamoe_basedondeepgemm](https://github.com/YijiaZhao/megamoe_basedondeepgemm)).
Per-CTA timestamps of both kernels located each difference.

| Change | Where it helps | What it removes |
| --- | --- | --- |
| Two CTAs per SM (`__launch_bounds__(256, 2)`, grid from the occupancy)
| all batch sizes | with one CTA per SM an expert's 8-token items did
not fill one wave of load slots; EP8 at 1 token per rank 207 → 195 µs |
| Routes read once: every CTA copies the rank's top-k ids into shared
memory at start (int16, a thread per route) | small batches | reading
the int64 ids where each phase needed them put up to top-k dependent
memory latencies on the routing CTA's path; GLM-5.3-Flash EP8, 1 token
per rank: routes sent at 3 µs instead of 8 |
| One polling CTA, warp 0, a lane per rank; republished on a local word
with one release | small batches | with every CTA polling, the loads
delayed the flags' and signals' arrival |
| Dispatch: P2P ranks are flagged before the GIN puts; a GIN rank's slot
table and rows go in one put | small batches, across sockets / hosts |
P2P ranks waiting behind NIC puts; a second put per GIN rank |
| FC2 epilogue: a tile's token sources looked up once into shared memory
| all | a lookup per pushed row |
| Wide items (16 / 32 tokens) stage activations in shared memory with
`cp.async`; the work queue interleaves FC1 and FC2 (`lag`) | 32–224
tokens per rank | reloading activations per weight step; partials
leaving only after the last FC1 |
| Static first item's weights prefetched into L2 after the expert map at
any tile count (before: only above 8 tiles) | 1 token per rank | the
first item waiting for its weights from DRAM; −4 to −5% at EP8 |
| E4M3 activation rows (dispatched tokens and FC1 output) stored in the
GEMM lane's read order | wide items | four 4 B loads per K64 chunk
become one 16 B load |
| Width rule: 16-token items below 16 routed rows per local expert, else
32 (was 8 / 16 / 32 from 3 / 8 rows, 64 forced only) | GLM-5.3-Flash
192–224 tokens per rank | forced 8 / 16 / 32 / 64 sweeps (EP8 and EP16,
1–1024 tokens per rank): 8 never beat 16, 64 never beat 32 |

64-token items (one CTA per SM, dynamic shared memory) can be forced
with `tokens_per_item=64`; the default never picks them. The width rule
is an empirical default, not the optimum: re-sweep `tokens_per_item` for
the deployed model, EP size, network and routing.

Design notes:
[`docs/design_docs/moe_ep_sm120_nosync.md`](https://github.com/YijiaZhao/flashinfer/blob/fix/megamoe-sm120-nosync-gate/docs/design_docs/moe_ep_sm120_nosync.md).

### 2. Large EP: across hosts, up to 32 ranks

On `main` the kernel is limited to one host (EP ≤ 8). Here a group spans
hosts:

- ranks in this rank's P2P domain are written directly and signalled
with flags, as on `main`;
- every other rank is reached with NCCL GIN: one put per peer for the
dispatched tokens and their slot table, one put per run of finished FC2
rows for the partials, and counted GIN signals instead of flags;
- a 32-rank build (`FLASHINFER_MEGAMOE_SM120_MAX_WORLD=32`, up to 64
local experts per rank) is selected automatically above 8 ranks; the
8-rank build is unchanged.

On RoCE, `NCCL_IB_TC` must name the lossless traffic class (96 on the
ConnectX-8 hosts): the GIN queue pairs do not take the port's default
class, and on the lossy class 0 the FC2 partials are dropped under load
(EP16 stalls). Every number here is with it.

EP32 uses the same 32-rank build, but there were no four hosts: it has
not been run on 32 GPUs (see Tests).

### 3. When a call runs the kernel

A call runs the nosync kernel when its rank-uniform token bound is
within `max_tokens_per_rank` **and** `bound * ep_size * top_k /
num_experts ≤ max_tokens_per_expert`; both fold into one per-rank limit
at construction, `nosync_token_limit(...) = min(max_tokens_per_rank,
max_tokens_per_expert * num_experts // (ep_size * top_k))`, so the
per-call check stays one comparison. Every other call runs the
configured backend, as on `main`.

**Per-rank cap: 128 → 224.** The kernel's capacity is now 224 tokens per
rank: the expert pools are packed per source rank and route slot (`TCAP
* min(top_k, local experts)` rows instead of one block per local
expert), the first 1024 routes stay in shared memory and later ones are
read from global memory, and the tile counters are sized from the
capacity. 224 is where the kernel stops beating cake. Nosync (32-token
items) vs cake, µs per layer:

| Tokens per rank | V4.1 EP8 | GLM EP8 | V4.1 EP16 | GLM EP16 |
| --- | --- | --- | --- | --- |
| 128 | 720 / 937 | 597 / 761 | 469 / 612 | 462 / 614 |
| 192 | 797 / 948 | 744 / 781 | 609 / 709 | 645 / 756 |
| **224** | **904 / 963** | **791 / 790** | **707 / 791** | **725 /
826** |
| 256 | 972 / 965 | 840 / 801 | 822 / 827 | 821 / 859 |
| 288 | 986 / 975 | 854 / 812 | 864 / 865 | 896 / 865 |
| 384 | 1213 / 999 | 1230 / 984 | 1201 / 958 | — |

(V4.1: DeepSeek-V4.1-Flash, 384 experts, top-6; GLM: GLM-5.3-Flash, 288
experts, top-8. A build with a 1024-token capacity, not part of this PR,
measured the points above 224.) Up to 224 the kernel is 6–25% faster,
except GLM EP8 at 224 (even); from 256 cake is up to 5% faster, from 384
21–25%.

**Per-expert bound (new, default 128; comes with large EP).** On one
host the per-rank cap alone bounds the load per expert; across hosts the
load per expert at a given per-rank count grows with the EP size:

| Tokens per expert at 224 tokens per rank | EP8 | EP16 | EP32 |
| --- | --- | --- | --- |
| DeepSeek-V4.1-Flash (384 experts, top-6) | 28 | 56 | 112 |
| GLM-5.3-Flash (288 experts, top-8) | 50 | 100 | 199 → limit 144 tokens
per rank |

The crossing above sits at 224–256 tokens per rank at both EP8 and EP16,
although the tokens per expert there differ by 2× (28–57 vs 56–114): the
per-rank count decides, and the per-expert bound only caps the average
load (GLM-5.3-Flash at EP32: 144 tokens per rank). Where the kernel
stops winning depends on the model, the routing and the interconnect:
measure it on the deployment (`benchmarks/bench_megamoe_mxfp4_sm120.py`)
and set both.

### 4. Performance

**Method.** RTX 6000D (8 per host, driver 580.95.05, 2× AMD EPYC 9575F),
GPUs behind ConnectX-8 integrated switches: P2P within a socket, NCCL
GIN across sockets and hosts, 8 NICs per host, `NCCL_IB_TC=96`. MoE
layer only (routing exchange, dispatch, FC1 + SwiGLU, FC2, combine), µs
per layer, cold L2 (512 MB written before each replay), CUDA graph,
slowest rank, median of 20 rounds, mean of two passes in opposite order,
every GPU idle before each run. Balanced routing (each expert gets the
same number of tokens). `main` = the kernel as merged in #8806; this PR
= `--backend nosync --nosync-transport auto`; cake = `--backend cake`,
`all_gin`. Shapes: DeepSeek-V4.1-Flash (hidden 5120, intermediate 2304,
384 experts, top-6), GLM-5.3-Flash (4096, 2048, 288, top-8).

**DeepSeek-V4.1-Flash, EP8, one host**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `main` (#8806) | 242.9 | 845.5 | 872.3 | 915.8 | 993.9 | 1089.3 |
1262.8 | cake | cake | cake |
| **this PR** | **181.6** | **617.4** | **621.5** | **632.4** |
**658.4** | **686.7** | **723.1** | **756.0** | **794.6** | **903.7** |
| cake | 359.4 | 834.0 | 840.6 | 859.9 | 867.8 | 903.7 | 937.6 | 932.7 |
947.0 | 963.9 |
| this PR / `main` | 0.75× | 0.73× | 0.71× | 0.69× | 0.66× | 0.63× |
0.57× | 0.81× | 0.84× | 0.94× |
| this PR / cake | 0.51× | 0.74× | 0.74× | 0.74× | 0.76× | 0.76× | 0.77×
| 0.81× | 0.84× | 0.94× |

**GLM-5.3-Flash, EP8, one host**

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `main` (#8806) | 201.7 | 504.4 | 541.7 | 597.3 | 676.7 | 803.6 | 980.8
| cake | cake | cake |
| **this PR** | **171.0** | **469.7** | **479.3** | **488.1** |
**516.5** | **546.9** | **597.9** | **688.7** | **741.2** | **792.2** |
| cake | 352.4 | 672.5 | 674.2 | 696.8 | 729.3 | 752.9 | 761.1 | 770.8 |
781.1 | 787.1 |
| this PR / `main` | 0.85× | 0.93× | 0.88× | 0.82× | 0.76× | 0.68× |
0.61× | 0.89× | 0.95× | 1.01× |
| this PR / cake | 0.49× | 0.70× | 0.71× | 0.70× | 0.71× | 0.73× | 0.79×
| 0.89× | 0.95× | 1.01× |

**DeepSeek-V4.1-Flash, EP16, two hosts** (`main` runs cake at EP16)

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **this PR** | **197.0** | **252.7** | **267.1** | **284.8** |
**344.2** | **394.4** | **470.1** | **560.2** | **610.0** | **704.7** |
| cake (= `main`) | 425.1 | 453.6 | 455.5 | 475.4 | 529.4 | 585.0 |
611.5 | 665.0 | 708.3 | 789.7 |
| this PR / `main` | 0.46× | 0.56× | 0.59× | 0.60× | 0.65× | 0.67× |
0.77× | 0.84× | 0.86× | 0.89× |

**GLM-5.3-Flash, EP16, two hosts** (`main` runs cake at EP16)

| Tokens per rank | 1 | 8 | 16 | 32 | 64 | 96 | 128 | 160 | 192 | 224 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **this PR** | **184.3** | **220.5** | **245.4** | **252.4** |
**322.4** | **387.1** | **458.9** | **548.4** | **645.0** | **724.6** |
| cake (= `main`) | 427.1 | 427.6 | 432.5 | 452.6 | 512.3 | 537.5 |
611.5 | 702.1 | 752.5 | 821.3 |
| this PR / `main` | 0.43× | 0.52× | 0.57× | 0.56× | 0.63× | 0.72× |
0.75× | 0.78× | 0.86× | 0.88× |

Summary:

- **EP8 vs `main`:** 1.2–1.75× faster up to 128 tokens per rank; from
129 to 224 `main` runs cake and this PR the kernel (up to 1.24× faster,
GLM-5.3-Flash at 224 even).
- **EP16 vs `main` (cake):** 1.1–2.3× faster at every point up to 224
tokens per rank.
- **vs cake:** faster at every point up to 224 tokens per rank, except
GLM-5.3-Flash EP8 at 224 (1%).

## 🔍 Related Issues

Follow-up to #8806.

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

Suggested CI test targets:
`tests/moe_ep/test_moe_ep_sm120_w4a8_nosync_mega.py`

Changes to `tests/moe_ep/test_moe_ep_sm120_w4a8_nosync_mega.py`:

- Default capacity and per-rank cap 224; the model-shape tests run 1 /
16 / 64 / 128 / 224 tokens per rank; the switch test checks 224 on the
kernel and 225 on the configured backend.
- `test_nosync_token_limit` (no GPU) and
`test_sm120_nosync_tokens_per_expert`: the per-rank limit from
`max_tokens_per_rank` and `max_tokens_per_expert`, the defaults and an
explicit 32.
- `test_sm120_nosync_tokens_per_item`: every width, 64 included.
- `test_sm120_nosync_multihost`
(`FLASHINFER_TEST_MEGAMOE_SM120_MULTIHOST=1`, under `torchrun` on every
host): the 32-rank build across hosts, cake's `all_gin` and
`lsa_where_reachable` tables, random / hot / empty / invalid routing, up
to 128 tokens per rank (across its switch point).
- `test_sm120_nosync_multihost_model_shapes` (same launch):
DeepSeek-V4.1-Flash and GLM-5.3-Flash routed experts across hosts, 1 /
16 / 64 / 128 / 224 tokens per rank.

Every call is checked against a dense reference with the kernel's
numerics (relative L2 < 5e-3), for bit-identical output across workspace
reuse, pre-quantized activations, CUDA graph replay, a call alone vs. in
a batch and the epoch's wrap, and for a clean protocol word (no
timed-out wait).

Coverage on the final commit, RTX 6000D, ConnectX-8 hosts,
`NCCL_IB_TC=96`:

| What | Ranks | Hosts | Result |
| --- | --- | --- | --- |
| Full file (`pytest`, `FLASHINFER_TEST_MEGAMOE_SM120_NIC=1`): EP2 / EP4
/ EP8, P2P / NIC / auto transport, model shapes, every item width, 8-
and 32-rank builds, fallback and switch paths | 2–8 | one host | 47
passed, 12 skipped |
| `test_sm120_nosync_multihost` +
`test_sm120_nosync_multihost_model_shapes` | 16 | two hosts | 10 passed
on every rank |

Skipped: the cutedsl fallback (needs NVSHMEM) and the multi-host items
outside `torchrun`. A 1024-token-capacity build of this kernel also
passed the reference check at 129–1024 tokens per rank
(DeepSeek-V4.1-Flash, GLM-5.3-Flash, EP8).

Not covered on the final commit:

- **EP32:** no four hosts; the 32-rank build is the one tested at EP8
and EP16 above, but 32 ranks have not run.
- **All-P2P host** (Broadcom switches, every pair P2P): earlier
revisions of this PR were measured there; the final commit only on
ConnectX-8 hosts.

## Reviewer Notes

- The per-rank cap (224) and the width rule are measured defaults on RTX
6000D with balanced routing; both are options
(`NosyncOptions.max_tokens_per_rank` / `max_tokens_per_expert`,
`tokens_per_item`).
- Raising the cap above 224 would need a larger capacity build; at 256+
tokens per rank cake is faster on these hosts anyway.
- EP32 has not been run on 32 GPUs; the 32-rank build is tested at EP8
and EP16.

AI assistance: written with Claude Code.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c9c42d2](https://github.com/flashinfer-ai/flashinfer/commit/c9c42d256c14d4484792acbe2afd46037f069b99)

- **作者**: xueweilnvidia
- **时间**: 2026-12-03T00:41:03Z
- **提交信息**: perf(cute_dsl_moe): store-warp, swizzle and L2-hint FC2 epilogues on sm103 (#9766)

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR adds optional GEMM2 (FC2) epilogues for the CuTe-DSL NVFP4 MoE.
An epilogue is selected by an optional 4th element of the GEMM2 tactic,
`(num_c_stage, num_store_warps, swizzle_size[, use_l2_hints])`:

- **Swizzled raster:** visits `swizzle_size` N tiles per M tile.
- **Store warps:** dedicated warps issue the output bulk writes from two
smem C stages.
- **L2 hints:** A is loaded `evict_first` and the bf16 output reduce
uses `evict_last`. This needs fused finalize and bf16 output.

The autotuner gets 8 new candidates, all on the `(256, 256)` 2-CTA tile.
The existing 3-element tactics are unchanged. The new epilogues are
rejected on the Rubin, localized and `swap_ab` paths.

**Performance.** FC2 kernel time in us on a B300, for the Qwen3.8
Flash-Next MoE shape:

- **Shape:** E=512, H=2560, I=640, top-k=10, NVFP4 W4A4, bf16 output,
balanced routing.
- **Timing:** torch profiler, median of 3 rounds.
- **Columns:**
  - "autotuned" is the tactic the MoE autotuner picks.
  - Speedups are relative to main (autotuned).

| tokens | main (autotuned) | this PR (autotuned) | 
|---:|---:|---:|
| 10000 | 198  | 189 (1.05x)  |
| 20000 | 385  | 373 (1.03x)  | 
| 30000 | 566  | 566 (1.00x)  |
| 40000 | 766  | 659 (1.16x)  |
| 50000 | 937  | 729 (1.29x)  |
| 60000 | 1154 | 943 (1.22x)  |
| 70000 | 1388 | 1161 (1.20x) |
| 80000 | 1554 | 1337 (1.16x) |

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
* Added configurable GEMM2 output processing options on supported
Blackwell hardware, including staged output, store warps, tile
swizzling, and optional L2 cache hints.
* Added optional GEMM2 raster settings and automatic selection among
additional supported tactics.
* L2 cache hints are available only with fused finalization and bfloat16
output; unsupported settings are rejected on other hardware and
execution paths.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [2941779](https://github.com/flashinfer-ai/flashinfer/commit/2941779516c6a207e4871fdd87e03d24963151fc)

- **作者**: Adrian
- **时间**: 2026-12-03T00:22:54Z
- **提交信息**: test: fix bot sanitizer casing expectation (#10306)

<!-- .github/pull_request_template.md -->

## 📌 Description

Infrastructure validation for #10245 fails because an AI-scope test
expects lowercase `flashinfer-bot` after sanitizing `@FlashInfer-bot`.

#9650 (`a416ab46e`) changed mention stripping to remove all leading `@`
characters, preventing repeated prefixes from leaving an active mention.
The new expression preserves handle capitalization, while the older test
still expects the former lowercase replacement.

- Update that existing expectation to `FlashInfer-bot`.
- Run both existing AI-scope test files in the bot CPU-test workflow by
broadening its discovery pattern to `test_ai*.py`. Previously it ran
only the transport tests, which imported fixtures from the selector test
module without executing that module's tests.

The change is two lines across two files. Production sanitizer behavior
is unchanged; no new tests are added.

## 🔍 Related Issues

Regression source: #9650. Found while validating #10245 after rebasing
onto main.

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
- [x] All targeted tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: Offline test and workflow coverage correction; no GPU behavior
changes.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/infra/test_sharding/test_ai_test_scope.py
tests/infra/test_sharding/test_ai_scope_transport.py`

Validation:

- Reproduced the capitalization failure on upstream main before changing
the expectation.
- `python3 -m unittest discover -s scripts/infra/tests -p
test_check_bot_run_request.py -v`: **66 passed**.
- `python3 -m unittest discover -s tests/infra/test_sharding -p
'test_ai*.py' -v`: **44 passed** (the updated workflow command).
- `/usr/bin/python3 -m pytest --confcutdir=tests/infra -q
tests/infra/test_sharding/test_ai_test_scope.py
tests/infra/test_sharding/test_ai_scope_transport.py`: **44 passed, 35
subtests passed**, with the configured importlib mode. `--confcutdir`
avoids the GPU conftest for these offline tests.
- Changed-file formatting and pre-commit checks passed. The pre-push
guardword scan passed.

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: none for the offline commands above.
- CUDA Toolkit: none for the offline commands above.
- Environment variables: none.
- Optional packages that must be installed for the tests to run rather
than skip:
  none beyond pytest for the offline pytest command.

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

The CPU workflow will execute the existing selector tests on future
changes matching its path filters. AI assistance was used to investigate
and prepare this change.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Automated validation now runs all AI-related sharding tests instead of
checking only one selected test.
* Notification sanitization checks now expect escaped mentions to
preserve the original casing, while continuing to verify secret
redaction.
* These updates affect automated checks only; they do not change product
behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Alex Yang <aleozlx@gmail.com>

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4872
- **最后更新**: 2026-12-04T09:44:36Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35018
- **最后更新**: 2026-12-04T09:19:54Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 3
- **主要提交者**: regisss, Sylvan Liu, Sayak Paul

## AI分析总结

## 提交分析总结（huggingface/diffusers，2025-10-16）

### 1. 主要更新类型

本次 3 个提交涵盖 **Bug 修复、CI 基础设施新增、显存优化修复**，均无大型功能新增，属于维护性与工程质量迭代。

### 2. 关键变更点及与项目方向的关系

- **[cache] TaylorSeer 缓存无上下文场景支持 (#15328)**：修复 TaylorSeer 缓存在未提供 context 时无法工作的问题。TaylorSeer 是 diffusers 中的推理加速缓存机制，此前依赖上下文参数才能生效，属于对已有加速路径的健壮性补齐。
- **Intel XPU nightly CI (#15434)**：新增 XPU（Intel GPU）夜间测试工作流，使用 `diffusers-cli env` 并复用常规夜间测试任务结构。这延续了 diffusers 多硬件后端（CUDA/ROCm/XPU/MPS）战略布局。
- **MiniMax-H3 文本编码器 offload 修复 (#15395)**：`get_qwen3vl_prompt_embeds` 此前直接调用 `text_encoder.model(...)` 手动触发 accelerate 的 `_hf_hook`，导致仅在顶层 forward 中执行的钩子（如 diffusers group offloading 的未匹配模块）被跳过，嵌入结果滞留 CPU。现改为调用 `text_encoder(...)` 顶层 forward 并传 `logits_to_keep=1`，确保 offload 钩子正常触发，同时通过只保留一个 token 的 logits 使语言模型头开销极小（`hidden_states[50]` 位级一致）。

### 3. 对项目的影响与潜在意义

- 三个提交分别从**推理加速可靠性、多硬件覆盖、大模型显存管理**三个维度提升工程质量。
- MiniMax-H3 修复对使用 group offloading + Qwen3-VL 系列编码器的用户尤为关键，避免嵌入意外驻留 CPU 带来的性能损失与潜在 OOM。
- XPU nightly CI 扩展了 Intel 硬件的自动化验证能力，降低后续 PR 回归风险。

### 4. 值得关注的技术点

- **钩子层级问题**：accelerate 的 `_hf_hook` 存在"仅顶层 forward 生效"的设计约束，绕过 `__call__` 直接调用 `.model()` 会静默破坏 offload 语义——这是集成 accelerate 的库常见陷阱。
- **`logits_to_keep=1` 技巧**：在保证 hidden_states 不变的前提下只计算一个 token 的 logits，是减少语言模型头计算开销的高效手段。
- **缓存健壮性**：TaylorSeer 作为可选加速路径，其"无 context 也能工作"的容错设计提升了开箱即用体验。

### 5. 对项目发展的贡献

基于 README 中的项目定位（HuggingFace 官方扩散模型库，Apache 2.0），这批提交体现了 diffusers 进入**成熟期后的维护策略**：优先保障已有加速与 offload 特性在边缘场景下正确工作，而非堆叠新功能。XPU CI 的加入呼应了社区对跨平台推理的需求，而 MiniMax-H3 修复则表明社区已能快速响应新模型（如 Qwen3-VL 系列编码器）集成后的细节缺陷，整体有助于项目在生产环境中的稳定性与多硬件可用性持续提升。

## 详细提交记录

### [12d5c7a](https://github.com/huggingface/diffusers/commit/12d5c7a53a7c7673c07f834d7f4149973fe94455)

- **作者**: Sayak Paul
- **时间**: 2026-12-03T05:35:37Z
- **提交信息**: [cache]: make taylorseer cache work when no context is provided. (#15328)

make taylorseer cache f work when no context is providerd.

### [ffddb60](https://github.com/huggingface/diffusers/commit/ffddb6076506c6ac8f115515af304aa3c351ce88)

- **作者**: regisss
- **时间**: 2026-12-03T04:50:13Z
- **提交信息**: Intel XPU nightly CI (#15434)

* Add a new workflow file for XPU nightly CI

* Use diffusers-cli env

* Similar jobs to regular nightly tests

### [7978fbb](https://github.com/huggingface/diffusers/commit/7978fbb86c09cae548e8aa9423bd7921f6ca407b)

- **作者**: Sylvan Liu
- **时间**: 2026-12-03T04:01:35Z
- **提交信息**: [MiniMax-H3] Call the Qwen3-VL text encoder top-level forward so offload hooks fire (#15395)

MiniMax-H3(-Image): call the text encoder's top-level forward so offload hooks fire

get_qwen3vl_prompt_embeds called text_encoder.model(...) and fired accelerate's
_hf_hook by hand, so hooks that only run on the top-level forward (diffusers group
offloading of the unmatched modules, for example) never ran and left the embedding
on the CPU. Call text_encoder(...) with logits_to_keep=1 instead: hidden_states[50]
is bitwise identical, the language-model head only sees one token.

Signed-off-by: Sylvan Liu <Sylvan.Liu@amd.com>

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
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


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13465
- **最后更新**: 2026-12-04T09:12:19Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39384
- **最后更新**: 2026-12-04T09:52:52Z

## 提交统计

- **昨日提交总数**: 142
- **提交者数量**: 80
- **主要提交者**: qiuhongchen, amote-i, Wei-Cheng (Wayne) Chiu

## AI分析总结

# sgl-project/sglang 昨日提交综合分析

## 1. 主要更新类型
昨日共 142 个提交，其中**性能优化约 50 条**（占比最高，覆盖扩散模型、注意力内核、MoE、KV 缓存等核心路径），**Bug 修复约 45 条**（采样、调度器、PD 分离、各硬件平台兼容性），**功能新增约 15 条**（新模型、新量化格式、新后端集成），**重构约 15 条**（调度器采样路径、MoE/内核解析、TBO 传输层、DP attention），其余为 CI、文档与测试改进。

## 2. 关键变更与项目方向
- **扩散模型性能冲刺**：SANA-WM、HiDream-O1、Qwen-Image、Wan、Flux2、Cosmos3、Intel CPU 扩散 QKV kernel 等获得密集优化，包括 CUDA Graph 回放、breakable prefill、SDPA 分组注意力与算子融合，表明 SGLang 正将图像生成推理作为核心增长点。
- **调度与采样路径重构**：移除延迟采样、非投机步骤在采样屏障后重叠执行，是对推理主链路延迟的持续压榨，契合"Fast inference"定位。
- **每模型值一次性解析系列重构**：将 MoE 后端、线性注意力内核、共享专家布局改为模型作用域单次解析，为投机解码与主模型共存铺路。
- **TBO 传输层解耦**：DeepSeek-V4 通过 TBO 元数据保留、DP shard 布局共享、DP return 选择器导出，将传输逻辑从模型解耦到 `dp_attention` 和 `layer_boundary` 通用模块，降低后续模型接入成本。
- **多硬件生态全面扩展**：AMD（HIP 规避、gfx942/950/1250）、NPU（昇腾 nightly 快速通道、在线 W4A4 MoE 量化）、Intel（AutoRound）、NVIDIA（Hopper H200 专用路径、SM90/SM120），项目正构建全硬件覆盖的推理生态。
- **生产级部署能力成熟化**：hicache 分片写回合并、KVShard 文件后端、PD 协商传输、DRAM 驻留发布给 Dynamo、rust-server 外部路由，强化分层缓存与外部编排器集成。

## 3. 对项目的影响
调度与采样重构涉及核心路径，需关注回归风险，但配套测试修复表明团队在同步加固。扩散模型与新模型（DeepSeek-V4.1、Gemma-4、kimi-k3、minimax_m3、Qwen3.8 等）的密集适配使 SGLang 从 LLM 推理扩展为统一多模态推理引擎。PD 分离、KV 缓存后端与 CI 质量保障的完善，使项目更适合大规模部署。文档与 1.0 兼容性修复说明项目正为 1.0 稳定版收尾，API 稳定性提升。

## 4. 值得关注的技术点
- **采样屏障后重叠执行**：非投机步骤与采样重叠，隐藏执行气泡。
- **-inf 掩码 logits 通过异步 Inf 探测**：修复数值边界条件，避免合法 logits 被误判。
- **预量化 MXFP8 专家权更新**与 **MXFP4 预处理降峰值内存**：低精度大规模部署的关键路径。
- **breakable CUDA Graph**：动态形状扩散推理中回放与中断的折中。
- **DCP relayout 分包窗口传输**：PD 分离场景下 KV 传输的细粒度流水化。
- **HiSparse 稀疏注意力内存优化**：减少 DSA index-K 冗余内存以提升 decode 容量，对长上下文推理意义重大。
- **Hopper H200 专用路径**：W4A16 MoE + 融合注意力 + prefill SP 组合，针对特定硬件的深度定制。
- **符号形状与动态 shape 安全化**：biased top-k、FA4 自动切分，反映编译路径工程成熟度。
- **AI 辅助开发显性化**：多条提交含 Claude/Gemini 共同署名，AI 缺陷修复已深度嵌入项目工作流。

## 5. 整体发展意义
结合 README 中"Fast inference for LLMs and multimodal models"的定位，SGLang 正沿三条主线推进：以调度、内核、缓存级优化持续兑现"快速推理"承诺；以扩散模型和 VLM 支持深化多模态覆盖；以 HiCache、Dynamo、rust-server 构建生产级分层部署生态。同时通过 TBO 等重构建立清晰模块边界，为多模型、多硬件的长期可维护性奠定基础。项目整体正从功能扩张期转向性能打磨与架构成熟期，向多平台、多模型、可运维的生产级推理基础设施稳步演进，跨硬件支持使其在多样化推理环境中更具竞争力。

## 详细提交记录

### [f71f159](https://github.com/sgl-project/sglang/commit/f71f159f834d7982ef85604674f941b6826b3a78)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-03T23:56:28Z
- **提交信息**: [Refactor] scheduler: Remove delayed sampling (#54849)

### [74a0c90](https://github.com/sgl-project/sglang/commit/74a0c90a71980923f81ee87f3c46bb9b6812d127)

- **作者**: Chengze Fan
- **时间**: 2026-12-03T23:54:51Z
- **提交信息**: [Fix] [AMD] platform: Avoid initializing HIP during SAIL detection (#54954)

### [b4fbfd3](https://github.com/sgl-project/sglang/commit/b4fbfd3ee61d377b4990a2522f16d3dd6d336a63)

- **作者**: Chengze Fan
- **时间**: 2026-12-03T23:54:26Z
- **提交信息**: [Perf] [AMD] model-runner: Skip the default Kimi K3.1 cuBLASLt sweep on ROCm (#54955)

### [e9fe51c](https://github.com/sgl-project/sglang/commit/e9fe51cf4be873912befae007807b3a1f6bb3cdf)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-03T23:53:51Z
- **提交信息**: [Refactor] scheduler: Sample non-speculative overlap steps behind the sampling barrier (#54834)

### [1c7783e](https://github.com/sgl-project/sglang/commit/1c7783e797f55f21c60d76f7a01e0e75807f64e5)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-03T23:50:34Z
- **提交信息**: [Fix] sampling: Let -inf-masked logits pass the async Inf probe (#55163)

### [267f0c2](https://github.com/sgl-project/sglang/commit/267f0c257a332309f7b813d56a5d238c5359da8a)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-03T23:41:56Z
- **提交信息**: [Doc] docs: Fix four more statements that do not match the code (#55162)

### [3670c32](https://github.com/sgl-project/sglang/commit/3670c321823b20dc110ed772e187fff5f4829333)

- **作者**: DarkSharpness
- **时间**: 2026-12-03T23:37:28Z
- **提交信息**: [Fix] tests: Stop patching the removed shard-size check in test_storage_inventory (#55117)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a054153](https://github.com/sgl-project/sglang/commit/a054153832a4c5525bd48f3ae573cf619a9ce856)

- **作者**: Yichi Zhang
- **时间**: 2026-12-03T23:36:43Z
- **提交信息**: [Doc] docs: Fix defaults, choices and descriptions that do not match the code (#54652)

### [79f7ce4](https://github.com/sgl-project/sglang/commit/79f7ce419a01e93be2c9423e81d13af0d9c5dc15)

- **作者**: Yichi Zhang
- **时间**: 2026-12-03T23:36:17Z
- **提交信息**: [Doc] docs: Fix commands and examples that fail on 1.0 (#54651)

### [486ba57](https://github.com/sgl-project/sglang/commit/486ba57cee9415abfa6ee7c8e595741195050d6b)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-03T23:12:58Z
- **提交信息**: [Feat] nemotron_labs_diffusion: Add AR and block-diffusion support (#48943)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [130865d](https://github.com/sgl-project/sglang/commit/130865ddbeaf5b0f44b0f0a6076a3df8f5a81926)

- **作者**: Mick
- **时间**: 2026-12-03T23:06:23Z
- **提交信息**: [Fix] VLM: Preserve Qwen and Kimi image geometry across EPD (#55100)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [51fcd12](https://github.com/sgl-project/sglang/commit/51fcd1273536db46d81d732ed9782cf43f4256eb)

- **作者**: WenhaoZhang
- **时间**: 2026-12-03T22:58:26Z
- **提交信息**: [Feat] diffusion/ming: Support Ming-Image-0.2-Design-Layer (#54998)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [8513053](https://github.com/sgl-project/sglang/commit/85130539044a488bb66fdc515bd49cc86f5613b3)

- **作者**: Vladimir (Vova) Vagaytsev
- **时间**: 2026-12-03T22:54:09Z
- **提交信息**: [Fix] [AMD] custom-all-reduce: Support expandable segments (#49339)

### [e02e8ce](https://github.com/sgl-project/sglang/commit/e02e8ce8727b5a62d4c0955d714cd676f71a535c)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-03T22:46:10Z
- **提交信息**: [Refactor] pd: Hold a parked request's KV send in the common KV manager (#54814)

### [1498c8e](https://github.com/sgl-project/sglang/commit/1498c8e4f507236591d3572cdf3acdcf461e6710)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-03T22:35:55Z
- **提交信息**: [Perf] pd: Split DCP relayout sends into pack windows in the transfer workers (#54812)

### [ea5d801](https://github.com/sgl-project/sglang/commit/ea5d801e7baed3828c067109f4ff8bd3511a40d3)

- **作者**: Kedi Wu
- **时间**: 2026-12-03T22:35:31Z
- **提交信息**: [Perf] diffusion: Cosmos3 simulation model perf optimization (#50961)

Co-authored-by: Kedi Wu <kediw@nvidia.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>

### [93382da](https://github.com/sgl-project/sglang/commit/93382da504a9fc0ff12e0ff0c98e174ae9bc8788)

- **作者**: Mick
- **时间**: 2026-12-03T22:28:24Z
- **提交信息**: [Doc] diffusion: Separate request batching from HunyuanImage edit controls (#55125)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [5a7d5a5](https://github.com/sgl-project/sglang/commit/5a7d5a53e46b6b1b95489c72f1dfaad316b53764)

- **作者**: em-dreyer
- **时间**: 2026-12-03T21:51:27Z
- **提交信息**: [CI] test-kits: Report their metrics through dump_metric (#51710)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [eaaa052](https://github.com/sgl-project/sglang/commit/eaaa052363a0d4ea0a01778dd5fe68420c73c9be)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T20:05:38Z
- **提交信息**: [Doc] speculative: Document per-model MoE and linear-attention choices (#55093)

### [652b1cd](https://github.com/sgl-project/sglang/commit/652b1cd65a490a1cfb02e8f016f967651930bcc8)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T20:05:04Z
- **提交信息**: [Refactor] moe: Retire the draft MoE swap contexts and read per-model values in a model scope (#55054)

### [7e0efb0](https://github.com/sgl-project/sglang/commit/7e0efb0c1cf325e4d5ff82a12a9705c2b779f189)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T20:04:19Z
- **提交信息**: [Fix] speculative: Build and run STANDALONE and multi-layer EAGLE drafts with their own MoE runner (#55053)

### [bc223cc](https://github.com/sgl-project/sglang/commit/bc223cc431575a0714e5ebffc716a2494feadc50)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T20:03:46Z
- **提交信息**: [Refactor] moe: Resolve MoE backends and the shared-expert layout once per model (#55052)

### [49a73ae](https://github.com/sgl-project/sglang/commit/49a73ae3b9a0e6e6bd68f91f742428447132418c)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T20:03:09Z
- **提交信息**: [Refactor] attention: Resolve linear-attention kernels once per model (#55051)

### [70e1148](https://github.com/sgl-project/sglang/commit/70e11482364ba09f763c8139e5fb6f9baea9ebd4)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T20:02:28Z
- **提交信息**: [Refactor] model-runner: Bind a runner's per-model values in one scope (#55050)

### [6c00c55](https://github.com/sgl-project/sglang/commit/6c00c55741846bad2e151d78f23828890519c2c9)

- **作者**: metamergebot
- **时间**: 2026-12-03T19:40:44Z
- **提交信息**: [Feat] mem_cache: Tell the KV pool which request rows static storage handed out, at the next forward (#54561)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: xiezhq-hermann <xiezhq-hermann@users.noreply.github.com>

### [79bc8ce](https://github.com/sgl-project/sglang/commit/79bc8ce8d4df09234c9c0d7cb63bb9f459205c2b)

- **作者**: Ziqi Fan
- **时间**: 2026-12-03T18:57:47Z
- **提交信息**: [Feat] hicache: Publish KVCR DRAM residency for Dynamo (#52402)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7f06fbb](https://github.com/sgl-project/sglang/commit/7f06fbbb1e95f97d8e2afb7ffb263b63e217726b)

- **作者**: Dong Xu
- **时间**: 2026-12-03T18:39:44Z
- **提交信息**: [Feat] rust-server: Accept the encoder an external router selected (#51754)

Signed-off-by: doxu <doxu@nvidia.com>

### [f4e7ab7](https://github.com/sgl-project/sglang/commit/f4e7ab7dcbc9c7163e3eaa894c29414a127829c7)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-03T16:44:07Z
- **提交信息**: [Fix] VLM: Keep KV prefix sharing across requests with different media (#54426)

Co-authored-by: David <xuxianghong@x2robot.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [6f21b20](https://github.com/sgl-project/sglang/commit/6f21b20d0b9ca1bb2d30764f55954d5852b3014a)

- **作者**: Shuwen Wang
- **时间**: 2026-12-03T16:36:25Z
- **提交信息**: [Fix] weight_cache: Include MoE runner in cache compatibility checks (#54060)

### [c758e07](https://github.com/sgl-project/sglang/commit/c758e075906835bfaf4e422bb9a3365ce508280a)

- **作者**: Mick
- **时间**: 2026-12-03T16:19:13Z
- **提交信息**: [Doc] install: Add native build prerequisites before first launch (#54925)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [e06da2e](https://github.com/sgl-project/sglang/commit/e06da2ed96fccb3752b31065e0db46bca4248d6b)

- **作者**: Thanh Huynh
- **时间**: 2026-12-03T16:00:11Z
- **提交信息**: [Doc] hicache: Document buffer_only anchor-lock cap and DP-attention scaling of schedule conservativeness (#49773)

### [ac972ab](https://github.com/sgl-project/sglang/commit/ac972ab7b6f85c367d7f7d4a385846d1100d6ccc)

- **作者**: Shuwen Wang
- **时间**: 2026-12-03T15:47:26Z
- **提交信息**: [Refactor] mem_cache: Split path components through one shared node-split policy (#53509)

### [05a02ef](https://github.com/sgl-project/sglang/commit/05a02ef3703c7460afa681dc27940adbc757ab65)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T15:19:50Z
- **提交信息**: [Perf] Diffusion: Fuse SANA-WM bidirectional temporal K filtering (#55076)

### [5a35490](https://github.com/sgl-project/sglang/commit/5a354909e653b44b49f00a98bb4201cae5b994a2)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T15:17:00Z
- **提交信息**: [Perf] Diffusion: Use grouped attention on late HiDream-O1 high-quality steps on SM100 (#54887)

### [918b20c](https://github.com/sgl-project/sglang/commit/918b20cc1a62d619d021a2a4787a7d86a3977dc4)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T15:16:12Z
- **提交信息**: [Refactor] cleanup: Remove dead code left by recent refactors, with no behavior change (#54331)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7dacee6](https://github.com/sgl-project/sglang/commit/7dacee6c9c4e50e88ddf74d7a1a20d7c63eaeb49)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T15:09:25Z
- **提交信息**: [Perf] Diffusion: Replay camera-conditioned SANA-WM Stage 1 denoising with breakable CUDA graphs (#54995)

### [01bf625](https://github.com/sgl-project/sglang/commit/01bf6252265dd37b0e15ab2efef555b0d3461000)

- **作者**: Shuwen Wang
- **时间**: 2026-12-03T14:47:34Z
- **提交信息**: [Fix] tests: Set the Mooncake metrics port in the speculative HiCache storage test (#55075)

### [7e89e1d](https://github.com/sgl-project/sglang/commit/7e89e1d0ca342c4742e45cf317e4eeaeac7850da)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T14:35:16Z
- **提交信息**: [Perf] Diffusion: speed up the high-quality Qwen decoder upsample on SM103 (#54973)

### [bf85b82](https://github.com/sgl-project/sglang/commit/bf85b82f8f550765fc398d2bc52d51633df96cd6)

- **作者**: Eddie A. Tsai
- **时间**: 2026-12-03T14:22:34Z
- **提交信息**: [Fix] [AMD] diffusion: Set not default to aiter attention on gfx1151 (#54392)

### [354884d](https://github.com/sgl-project/sglang/commit/354884d4d5a2164e9943c6b990b592538c5f4a0f)

- **作者**: forrestl
- **时间**: 2026-12-03T14:13:05Z
- **提交信息**: [Perf] [NVIDIA] diffusion/minimax-h3: add prepared QKV exchange for dense and SubBlock Sage (#49827)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4ae7d64](https://github.com/sgl-project/sglang/commit/4ae7d64d1e8aa13a647d20fd1f0091bc5a8c63c3)

- **作者**: Paul Emmerich
- **时间**: 2026-12-03T14:08:51Z
- **提交信息**: [Fix] fp8: Accept pre-quantized MXFP8 experts in a weight update (#51578)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [9fdae42](https://github.com/sgl-project/sglang/commit/9fdae428a42787c7d9b364dd946be44740e8f07a)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-03T14:06:37Z
- **提交信息**: [Fix] rust-server: Resume streamed Gemma 4 reasoning after a tool response (#52125)

Co-authored-by: user1111 <user1111@localhost>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [b9005b5](https://github.com/sgl-project/sglang/commit/b9005b51faacb2c7d59d02c92d73b99ad3e9508f)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-03T14:06:04Z
- **提交信息**: [Fix] multimodal: Match the uncached RGB conversion on artifact cache misses (#51821)

Co-authored-by: user1111 <user1111@localhost>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [21b83e2](https://github.com/sgl-project/sglang/commit/21b83e264aa2064ad4110b571a31c4bb376dc569)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-03T13:43:26Z
- **提交信息**: [Doc] cookbook: Add GLM-5.3-Flash AgentX launches and refresh SemiAnalysis AgentX lanes (#55065)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [67d8089](https://github.com/sgl-project/sglang/commit/67d808988b41726a2d17cdab546c19ae06e6fa75)

- **作者**: YC Yen-Ching Tseng
- **时间**: 2026-12-03T13:30:40Z
- **提交信息**: [Chore] [AMD] Triton3.9: triton3.9 for rocm10 gfx950 (#48400)

### [6d3f112](https://github.com/sgl-project/sglang/commit/6d3f112a815178933a66345149a98f301129ae75)

- **作者**: chunxiaozheng
- **时间**: 2026-12-03T13:23:04Z
- **提交信息**: [Fix] tests: Initialize device capability in the FA4 tree attention fixture (#55059)

Signed-off-by: chunxiaozheng <1179548172@qq.com>

### [5b18d7f](https://github.com/sgl-project/sglang/commit/5b18d7f246368718633e509307fe626ce872d5d5)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T13:06:28Z
- **提交信息**: [Perf] Diffusion: Use native grouped SDPA for masked HiDream attention (#54947)

### [a6e3884](https://github.com/sgl-project/sglang/commit/a6e3884eaf758e3a20105a21ed5b79c46245ad9f)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T13:05:51Z
- **提交信息**: [Perf] Diffusion: Replay HiDream-O1 denoising at warmed text lengths and patch grids (#54909)

### [273c723](https://github.com/sgl-project/sglang/commit/273c723be31433283383d631dd61b4fe7ce0c7bc)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T12:57:57Z
- **提交信息**: [Perf] Diffusion: Align HiDream-O1 attention mask rows for CUDA SDPA (#54876)

### [383bd05](https://github.com/sgl-project/sglang/commit/383bd05ad3adb79e652935c71761af8ce09c8659)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T12:57:46Z
- **提交信息**: [Perf] Diffusion: Avoid repeated quality-fusion scans on unmarked transformers (#54945)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [172a3ff](https://github.com/sgl-project/sglang/commit/172a3ffb5f1085fc029c02b451fb78730f1a79c5)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T12:57:34Z
- **提交信息**: [Perf] Diffusion: Read packed Q and K heads directly in RMSNorm (#54919)

### [39f2afb](https://github.com/sgl-project/sglang/commit/39f2afbd035bd1939dc6d8f9e7da4b12df259004)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T12:57:22Z
- **提交信息**: [Perf] Diffusion: Keep LongCat text and image tokens joined across single-stream blocks (#54895)

### [af3cfff](https://github.com/sgl-project/sglang/commit/af3cfff3630f0f3bb16ad32a29e179b0a4337c8c)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T12:56:18Z
- **提交信息**: [Perf] Diffusion: Reuse frame-constant Wan TI2V modulation slices (#54924)

### [b078352](https://github.com/sgl-project/sglang/commit/b0783524e2248719fc5e86a17561ec4570920028)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T12:56:01Z
- **提交信息**: [Perf] diffusion: Coordinate Qwen-Image 2.1 reference VAE cache hits across ranks (#54803)

### [aec1075](https://github.com/sgl-project/sglang/commit/aec107530b76ec7d21782d9b400129617a58405d)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-03T12:55:08Z
- **提交信息**: [Perf] diffusion/flux2: Fuse decoder convolution bias and residual on SM103 (#54776)

### [907f74e](https://github.com/sgl-project/sglang/commit/907f74ee26f147694e2045f78b04af6d0ad8ff4f)

- **作者**: EdwardXuy
- **时间**: 2026-12-03T12:24:41Z
- **提交信息**: [Test] [NPU] kimi-k3: raise the gpqa server warmup timeout to 1200s (#55048)

Co-authored-by: EdwardXuy <edwardxuy@users.noreply.github.com>

### [a74e805](https://github.com/sgl-project/sglang/commit/a74e8052f6baac578ab98c2bf834191592757205)

- **作者**: Olga Miroshnichenko
- **时间**: 2026-12-03T12:18:59Z
- **提交信息**: [Fix] spec: Keep an explicit draft revision for a bundled draft (#52105)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [40357f9](https://github.com/sgl-project/sglang/commit/40357f9cf34511cd9a8e2f5cf4def4c0e650c960)

- **作者**: Wei-Cheng (Wayne) Chiu
- **时间**: 2026-12-03T12:08:48Z
- **提交信息**: [Fix] marlin: Apply the router weight on the input in GEMM1 and pass float32 top-k weights (#52799)

Signed-off-by: WEI CHENG CHIU <waynehacking8@gmail.com>

### [2e0983e](https://github.com/sgl-project/sglang/commit/2e0983e10d4658517789bb6f2245005c21c923b7)

- **作者**: Krishnan Prashanth
- **时间**: 2026-12-03T11:57:54Z
- **提交信息**: [Fix] nano_nemotron_vl: Expand each image at its own text placeholder (#53183)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [d51c5aa](https://github.com/sgl-project/sglang/commit/d51c5aa9c14c24e586fedf1b18866b510729f631)

- **作者**: Krishnan Prashanth
- **时间**: 2026-12-03T11:55:19Z
- **提交信息**: [Fix] nano_nemotron_vl: Size video frames like the checkpoint processor (#53182)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [21b713b](https://github.com/sgl-project/sglang/commit/21b713ba6ed771c7f5d6fec5c29f6d1b4457c7ea)

- **作者**: Krishnan Prashanth
- **时间**: 2026-12-03T11:49:02Z
- **提交信息**: [Fix] nano_nemotron_vl: Decode video on the CPU so frames reach PIL (#53181)

### [7a37923](https://github.com/sgl-project/sglang/commit/7a37923fcab328e80dcbb51cbd3087d25267888b)

- **作者**: qiuhongchen
- **时间**: 2026-12-03T11:00:58Z
- **提交信息**: [Fix] [NPU] moe: Enable fused clipped SwiGLU outside DeepSeek V4.1 (#54942)

### [b375ad3](https://github.com/sgl-project/sglang/commit/b375ad39a45193d23fc0fb1ec6b4d8f1ce08fa98)

- **作者**: Bach Nguyen
- **时间**: 2026-12-03T10:57:58Z
- **提交信息**: [Fix] sampling: Reject a custom_params that is not an object of scalars (#53598)

### [90b32c9](https://github.com/sgl-project/sglang/commit/90b32c99049ef22fe3c565ff313bb18ee8778d27)

- **作者**: Noridom1
- **时间**: 2026-12-03T10:57:48Z
- **提交信息**: [Fix] gemma4: Make DFlash drafts work on a Gemma-4 target (#52081)

Signed-off-by: Noridom1 <phucnlt2@greennode.ai>
Signed-off-by: Noridom1 <Noridom1@users.noreply.github.com>
Co-authored-by: Noridom1 <Noridom1@users.noreply.github.com>

### [9c0d1a1](https://github.com/sgl-project/sglang/commit/9c0d1a1fc7cdcd846d35acf2c5be5c764db0b577)

- **作者**: Ruilin Gao
- **时间**: 2026-12-03T10:57:38Z
- **提交信息**: [Perf] gemma4: Enable the breakable prefill CUDA graph for multimodal Gemma 4 (#52404)

Co-authored-by: 唐祯治 <zzt1161@gmail.com>

### [1fdc3ae](https://github.com/sgl-project/sglang/commit/1fdc3aec0da4772427ee9891f4edc6bd885ddc56)

- **作者**: WenhaoZhang
- **时间**: 2026-12-03T10:57:28Z
- **提交信息**: [Perf] diffusion/nomas: Keep components resident on large GPUs and make the DiT input contiguous (#52713)

Co-authored-by: Mick <mickjagger19@icloud.com>

### [9ccc256](https://github.com/sgl-project/sglang/commit/9ccc2564e1b5cb5e599b6eaf7105832e38c72412)

- **作者**: XiaZhan
- **时间**: 2026-12-03T10:57:18Z
- **提交信息**: [Fix] Hy4-Flash: Disable reasoning when enable_thinking=false and no effort is specified (#52839)

### [e7c7d66](https://github.com/sgl-project/sglang/commit/e7c7d66fd242b7c63718571d0ba5b90930c491dd)

- **作者**: Ziang Li
- **时间**: 2026-12-03T10:46:53Z
- **提交信息**: [Feat] [NVIDIA] deepseek-v4.1: Honor --dsa-topk-backend flashinfer in the index-layer top-k (#50651)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [303484f](https://github.com/sgl-project/sglang/commit/303484f3da5789f0a405bc8cfc158dff6d3791b8)

- **作者**: shun8686
- **时间**: 2026-12-03T09:10:52Z
- **提交信息**: [CI] [NPU] test: Report extra-a recommendations as run in full, not 'not run' (#54987)

### [22b626b](https://github.com/sgl-project/sglang/commit/22b626be1620a2a1e19195b9573e9acac73f78b6)

- **作者**: Shaojun Liu
- **时间**: 2026-12-03T09:02:38Z
- **提交信息**: [Fix] gguf: Shard the GGUF MoE down projection on its input axis (#52756)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [0e2e678](https://github.com/sgl-project/sglang/commit/0e2e6789b49a83004a387c22e28713e0753b43f0)

- **作者**: lishuoshuo-amd
- **时间**: 2026-12-03T08:44:49Z
- **提交信息**: [Perf] [AMD] deepseek-v4.1: Serve group32 FP8 dense linears from a BF16 weight expansion on gfx942 (#51001)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [ddcbd1e](https://github.com/sgl-project/sglang/commit/ddcbd1e641888d6dc8b2be55fe7788e0b766f84f)

- **作者**: amote-i
- **时间**: 2026-12-03T08:43:19Z
- **提交信息**: [Doc] [NPU] docs: refresh best practices on npu (#54615)

### [ab8a045](https://github.com/sgl-project/sglang/commit/ab8a0456293370df15f28b1c916d36c84e315117)

- **作者**: StrangerTHU
- **时间**: 2026-12-03T08:30:38Z
- **提交信息**: [Perf] hicache: Coalesce contiguous pages in the staged write-back (#52465)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [939df85](https://github.com/sgl-project/sglang/commit/939df85062d5d235fb7cfbaa410ecea462f394a9)

- **作者**: jacky.cheng
- **时间**: 2026-12-03T08:22:24Z
- **提交信息**: [Fix] [AMD] diffusion: Reduce TP groups with carv2 on gfx1250, where the legacy custom all-reduce returns wrong sums (#54732)

### [4d197bc](https://github.com/sgl-project/sglang/commit/4d197bcf860acde565ca6213abcbbd0b156363ee)

- **作者**: Shuwen Wang
- **时间**: 2026-12-03T08:20:25Z
- **提交信息**: [Perf] minimax_m3: Default MXFP8 dense GEMMs to prebuilt CUTLASS outside decode servers (#50338)

### [968cc2d](https://github.com/sgl-project/sglang/commit/968cc2d3def76a3e7dbffb64c89ba4b49b00c703)

- **作者**: pllimax
- **时间**: 2026-12-03T08:20:06Z
- **提交信息**: [Test] [NPU] moonlight: lower the GSM8K accuracy baseline to 0.80 (#54967)

### [37a0376](https://github.com/sgl-project/sglang/commit/37a0376d06e989aa03982e0317fd44c82b8819d1)

- **作者**: Shangming Cai
- **时间**: 2026-12-03T08:19:53Z
- **提交信息**: [Fix] disaggregation: reject n>1 under PD and don't crash the scheduler on an unexpected or missing bootstrap poll state (#53437)

### [5ef3df7](https://github.com/sgl-project/sglang/commit/5ef3df7d0008ed358e3f50cf5e97691addd9ed58)

- **作者**: Shuwen Wang
- **时间**: 2026-12-03T08:19:34Z
- **提交信息**: [Perf] scheduler: Drop the prompt text of tokenized text-only requests before the rank broadcast (#54555)

Co-authored-by: Ke Bao <26454835+ispobock@users.noreply.github.com>

### [09d6736](https://github.com/sgl-project/sglang/commit/09d6736ca8670bc7a54732f78fe0f6bb172f99fc)

- **作者**: ericligit05
- **时间**: 2026-12-03T08:04:20Z
- **提交信息**: [Fix] [NVIDIA] attention: Stop passing max_seqlen_k to FA3 extend, which crashes non-MLA models on Hopper (#54940)

### [c36527a](https://github.com/sgl-project/sglang/commit/c36527af515fb0b6639968b285963ba78b67f8ba)

- **作者**: Rumit Desai
- **时间**: 2026-12-03T07:20:16Z
- **提交信息**: [Fix] kimi-k3: Register CuTe DSL TGV tactics only on CUDA (#52116)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [31b5c53](https://github.com/sgl-project/sglang/commit/31b5c53c10ab1b4664d01fa31905c66ce18ebd42)

- **作者**: Rumit Desai
- **时间**: 2026-12-03T07:19:17Z
- **提交信息**: [Fix] moe: Make biased top-k symbolic-shape safe (#50987)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [ddc097a](https://github.com/sgl-project/sglang/commit/ddc097ae7517d800169a6c8bef78d413720ae80a)

- **作者**: Chunan Zeng
- **时间**: 2026-12-03T07:16:00Z
- **提交信息**: [Perf] causal_conv1d: prefetch prefill input rows 8 tokens ahead (#54463)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Khoa Pham <khoa.pham@radixark.ai>

### [3143acd](https://github.com/sgl-project/sglang/commit/3143acd225cd57d1d48257fa0c27f7f1cd067923)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-03T07:15:55Z
- **提交信息**: [Fix] docker: Cap cryptography below 51 so the azure extras resolve (#54908)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1aef836](https://github.com/sgl-project/sglang/commit/1aef836149b2604c9127abc020a897c46748c14f)

- **作者**: AMD-yanfeiwang
- **时间**: 2026-12-03T07:08:30Z
- **提交信息**: [Fix] sgl-router: Fix Argmax panic when a worker's load changes mid-pick (#53671)

### [17a58cd](https://github.com/sgl-project/sglang/commit/17a58cd1086bd4e2fbbf4835d888560556333133)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-03T06:42:59Z
- **提交信息**: [Feat] dflash: Support Nemotron Bolt E4B BF16 GGUF drafters (#47279)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [329246d](https://github.com/sgl-project/sglang/commit/329246d38fe7cac74571e89570c0eb41f74e6d31)

- **作者**: Sandeep Agrawal
- **时间**: 2026-12-03T06:40:27Z
- **提交信息**: [Fix] modelopt: reject incompatible mixed-precision shared-expert fusion (#50319)

Signed-off-by: Sandeep Agrawal <sandeepa@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [5571d4e](https://github.com/sgl-project/sglang/commit/5571d4e3565fd4b7a901eb047d233f06bdee4e94)

- **作者**: Peng Xingchen
- **时间**: 2026-12-03T06:31:11Z
- **提交信息**: [Fix] [NPU] moe: Use the loaded batch for prefill CP AllGather (#54650)

### [5deb298](https://github.com/sgl-project/sglang/commit/5deb29805fa2a60d22a9d631ade3c2e338ca041e)

- **作者**: Aarne Talman
- **时间**: 2026-12-03T06:22:26Z
- **提交信息**: [Fix] [AMD] deterministic: Run block-FP8 MoE experts through the Triton runner on gfx950 (#47414)

### [9457a7f](https://github.com/sgl-project/sglang/commit/9457a7f0f6d5feafd72880fc32f60bda71fd194a)

- **作者**: Hubert Lu
- **时间**: 2026-12-03T06:20:01Z
- **提交信息**: [Perf] [AMD] carv2: Default to carv2 on gfx1250 SPX, with an inbox all-reduce and an all-gather (#54285)

### [2cbc399](https://github.com/sgl-project/sglang/commit/2cbc39935c9a0274c4860c4241ce168648a386d9)

- **作者**: akhilg-nv
- **时间**: 2026-12-03T06:08:07Z
- **提交信息**: [Fix] kimi-k3: order the AttnRes score-partial reads before the next chunk's writes (#54521)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [312362e](https://github.com/sgl-project/sglang/commit/312362eca609ac711cb22f3c064fcd84980be8a9)

- **作者**: Sandeep Agrawal
- **时间**: 2026-12-03T06:07:18Z
- **提交信息**: [Fix] moe: Use Marlin for DeepSeek MXFP4 draft experts on SM90 and SM120 (#54518)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [e3a4c97](https://github.com/sgl-project/sglang/commit/e3a4c97342cdd4c28415f897cea99bf9d5d042c7)

- **作者**: Zhangheng
- **时间**: 2026-12-03T06:04:06Z
- **提交信息**: [Fix] tests: Accept versioned CUDA runtime link flags (#54914)

### [b106809](https://github.com/sgl-project/sglang/commit/b106809b4746000db90855591fab64f812deea27)

- **作者**: Banruo Liu
- **时间**: 2026-12-03T05:30:42Z
- **提交信息**: [Feat] pd: Negotiate the transfer backend and control-plane wire version on /route (#53825)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Gemini 4 Neon <176961590+gemini-code-assist[bot]@users.noreply.github.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [b9e06f7](https://github.com/sgl-project/sglang/commit/b9e06f7015a1966429c5d9c55d1ed8999f14cf80)

- **作者**: Weiwei
- **时间**: 2026-12-03T05:16:08Z
- **提交信息**: [Feat] [Intel] quantization: Support AutoRound W8A16 and mixed W4/W8/W16 (#53351)

### [30fd0df](https://github.com/sgl-project/sglang/commit/30fd0df4b5e3df59a70a41fa7fdb47adbb6f4e68)

- **作者**: cyxu0401
- **时间**: 2026-12-03T04:43:55Z
- **提交信息**: [Fix] minicpm5: Recover XML calls and preserve Responses tools (#52072)

Co-authored-by: xuchengyang <xuchengyang@modelbest.cn>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [7054326](https://github.com/sgl-project/sglang/commit/7054326df73b1a2daf48e0068ed9c59ecde26681)

- **作者**: Gabriel Wu
- **时间**: 2026-12-03T04:31:06Z
- **提交信息**: [Fix] [NVIDIA] attention: Auto-split SM120 FA4 target verification (#37952)

Signed-off-by: Zihua Wu <13583761+lucifer1004@users.noreply.github.com>

### [7df0542](https://github.com/sgl-project/sglang/commit/7df0542f727e393690cd3cc5c69728cc77c8ee9c)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-03T04:08:01Z
- **提交信息**: [Feat] bailing: add TP-only FP8 and native Ling3 serving support (#48390)

Co-authored-by: 得泽 <zhangkaihong.zkh@antgroup.com>
Co-authored-by: 文贤 <luoyuan.luo@antgroup.com>

### [0c0bbf2](https://github.com/sgl-project/sglang/commit/0c0bbf2e6d2c9bc9845e781b28692d456f33f773)

- **作者**: shun8686
- **时间**: 2026-12-03T03:57:04Z
- **提交信息**: [CI] [NPU] test: Show the suite name in NPU partition job titles (#54903)

### [abffdc4](https://github.com/sgl-project/sglang/commit/abffdc41f40e99553a3ff2177bb2305ca5471771)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-03T03:53:05Z
- **提交信息**: [Refactor] scheduler: Replace the enable_overlap switch with the facts its readers need (#54508)

### [f1fbd92](https://github.com/sgl-project/sglang/commit/f1fbd92e76da8a1d5d49fc4d9fb807147a54766c)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-03T03:51:51Z
- **提交信息**: [Fix] speculative: Run the sampling barrier before a mixed step samples grammar rows (#54822)

### [a4be605](https://github.com/sgl-project/sglang/commit/a4be605e41262911da7d7daa27cef2b563eed7a6)

- **作者**: Shuwen Wang
- **时间**: 2026-12-03T03:48:09Z
- **提交信息**: [Fix] hicache: Isolate Mooncake test service ports (#54893)

### [60088ca](https://github.com/sgl-project/sglang/commit/60088ca81e5d703f2b21eb89e2c0ecfb43e1e855)

- **作者**: Aleksi Vesanto
- **时间**: 2026-12-03T03:42:39Z
- **提交信息**: [Chore] chore: Add avjves to multimodal_gen CODEOWNERS and CI_PERMISSIONS (#54828)

### [fe50999](https://github.com/sgl-project/sglang/commit/fe509998a02731928433959f851947a79fb5997f)

- **作者**: shun8686
- **时间**: 2026-12-03T03:28:59Z
- **提交信息**: [CI] [NPU] test: Add a nightly fast lane for the full PR suite (#54892)

### [ca66677](https://github.com/sgl-project/sglang/commit/ca66677ccbbf751188bd8161ed3accb0db9ee78d)

- **作者**: Shuwen Wang
- **时间**: 2026-12-03T03:20:03Z
- **提交信息**: [Fix] disaggregation: Notify decode when prefill aborts a request (#54554)

### [adaf834](https://github.com/sgl-project/sglang/commit/adaf834566fe2c3dfdb0840593e72ff48b0bf498)

- **作者**: Bing Xie
- **时间**: 2026-12-03T03:18:19Z
- **提交信息**: [Perf] multimodal: Keep text-prefix cache sharing when media spans carry identity (#52703)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b99e806](https://github.com/sgl-project/sglang/commit/b99e806b8db1612de79d68b2fb89f1db6e33bed7)

- **作者**: Shunkangz
- **时间**: 2026-12-03T03:17:11Z
- **提交信息**: [Feat] KVShard: Support HiCache File storage backend (#52462)

### [ab7b670](https://github.com/sgl-project/sglang/commit/ab7b6700c4e9eadde6daf1a4b8ef45f44303a5da)

- **作者**: chuyeh
- **时间**: 2026-12-03T03:06:31Z
- **提交信息**: [Perf] [AMD] quantization/fp8: Use the CK bpreshuffle GEMM for dense block-FP8 on gfx942 (#51746)

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [806ce2c](https://github.com/sgl-project/sglang/commit/806ce2cfa9df57a47d6ac5f82efcbc449606e7df)

- **作者**: Vinsmoke86
- **时间**: 2026-12-03T03:05:53Z
- **提交信息**: [Feat] sail: support DeepGEMM GEMM/MoE backends [4/N] (#47588)

Co-authored-by: yuhe-drinks-soda <panhehe.phh@alibaba-inc.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: hzh0425 <hzh0425@apache.org>

### [37c6b4c](https://github.com/sgl-project/sglang/commit/37c6b4cf167b7762a4898efc521e174d38d273b2)

- **作者**: chuyeh
- **时间**: 2026-12-03T02:51:35Z
- **提交信息**: [Perf] [AMD] Qwen3.8-Flash-Next: Pack the FP8 GDN input projections on ROCm (#50024)

Co-authored-by: jacky.cheng <yichiche@amd.com>

### [4ed7701](https://github.com/sgl-project/sglang/commit/4ed7701df423fd2ede9efc348bd2d7e7c9d945e8)

- **作者**: Jiang Wu
- **时间**: 2026-12-03T02:43:08Z
- **提交信息**: [Feat] weight_cache: Add protocol version checks (#46470)

Signed-off-by: Jiang Wu <245355730+JiangLLM@users.noreply.github.com>
Co-authored-by: Jiang Wu <jiangwu1225@gmail.com>
Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>

### [17d4b0a](https://github.com/sgl-project/sglang/commit/17d4b0a1251b1bdfcaa2253ff8556659b6a0d9fe)

- **作者**: almaslof
- **时间**: 2026-12-03T02:34:40Z
- **提交信息**: [Chore] http_server: Dead code clean up (#49856)

### [29caf11](https://github.com/sgl-project/sglang/commit/29caf11d1cbb2468f37e77afa0b05e246ce7857a)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-03T02:34:32Z
- **提交信息**: [Fix] rerank: Render Qwen3-Reranker checkpoint chat templates with the roles they select (#54014)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [5a7e69a](https://github.com/sgl-project/sglang/commit/5a7e69a0b8b6d07467f276376b0f1e0454225c02)

- **作者**: Vladimir (Vova) Vagaytsev
- **时间**: 2026-12-03T02:34:25Z
- **提交信息**: [Fix] datasets: Keep dataset-specific benchmark result args accurate (#27693)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [a1adfe2](https://github.com/sgl-project/sglang/commit/a1adfe21c3c81918de15f6044e4983d61daaec24)

- **作者**: shiyang.814
- **时间**: 2026-12-03T02:34:18Z
- **提交信息**: [Fix] MXFP4: Reduce peak memory during Humming weight preprocessing (#51526)

### [49cb862](https://github.com/sgl-project/sglang/commit/49cb862ad071faf6901e36c913a7a64875a9f07f)

- **作者**: jacky.cheng
- **时间**: 2026-12-03T02:28:04Z
- **提交信息**: [Perf] [AMD] diffusion: Overlap the Ulysses all-to-all with attention over head groups on ROCm (#53117)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [9c9fbba](https://github.com/sgl-project/sglang/commit/9c9fbbaa9f60b672f2b97181fcf340cb5bf3f1f0)

- **作者**: Richard Wang
- **时间**: 2026-12-03T02:27:35Z
- **提交信息**: [Perf] diffusion: Fold the Cosmos3 audio tokenizer weight norm at load (#45237)

### [8bd324f](https://github.com/sgl-project/sglang/commit/8bd324fe66536ed022390a692160ae85597eb09c)

- **作者**: Brayden Zhong
- **时间**: 2026-12-03T02:10:57Z
- **提交信息**: [Feat] nvfp4_online: Support online NVFP4 for dense linear layers (#34302)

Co-authored-by: Brayden Zhong <brayden@radixark.ai>

### [6732a32](https://github.com/sgl-project/sglang/commit/6732a32662f195b71004355df19a0312f48dc7dc)

- **作者**: wl55721
- **时间**: 2026-12-03T01:58:26Z
- **提交信息**: [Feat] [NPU] mm-global-cache: Enable multimodal embedding global cache on Ascend NPU (#41567)

### [7d64d1f](https://github.com/sgl-project/sglang/commit/7d64d1fd898cb3d91cea6155311423ae25d736aa)

- **作者**: em-dreyer
- **时间**: 2026-12-03T01:54:49Z
- **提交信息**: [CI] sgl-fa3: Build the release wheel with CPython 3.12 (#54873)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [29771f2](https://github.com/sgl-project/sglang/commit/29771f2441ae0d7e5f82dd880f0d15ac4b810234)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-03T01:51:35Z
- **提交信息**: [CI] sgl-kernel: Build the x86 release wheel with BUILD_JOBS=8 (#54868)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c355ff9](https://github.com/sgl-project/sglang/commit/c355ff9b1641937b4493ae8a217a9395878eda77)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T01:50:20Z
- **提交信息**: [Fix] deepseek-v4: Preserve live prefill rows through TBO metadata (#54540)

Use the TBO child's `tbo_padded_len` as its model-input extent when resolving
real rows for non-CP prefill metadata. The existing attention path then trims
to the valid queries and pads its output back for the surrounding TBO transport.

Explicitly forward `TboAttnBackend.forward_metadata` reads and writes to the
primary backend. Metadata restoration and eager cleanup update that same owner;
children keep their independent metadata.

Add regressions to the existing DSV4 metadata and wrapper-ownership tests. They
cover a three-row child padded to four model rows, an aligned child, live reads
through the wrapper, and metadata restoration without changing the child.

### [58ff1be](https://github.com/sgl-project/sglang/commit/58ff1bebdbaacb44601067d05bc7985ab71e75d1)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T01:49:15Z
- **提交信息**: [Refactor] dp_attention: Share the TBO shard layout and asynchronous gather (#54532)

Add `dp_shard_sizes`, `dp_attn_tp_shard` and `dp_gather_async` to `dp_attention`.
V4 uses them for hidden states and input IDs. Preserve the existing asynchronous
return and its attention-TP device-group all-gather, the TP-one FP8 gather path,
and the event/input lifetime. Keep model buffers and TBO gating in V4.
Move the layout tests and add a threaded gather/return round trip.

### [28a2c89](https://github.com/sgl-project/sglang/commit/28a2c89678933254a082afff938ba35a356ec08e)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T01:48:20Z
- **提交信息**: [Refactor] deepseek-v4: Reuse boundary DP transport and complete MoE sums explicitly (#54531)

`MoeRowTransport` uses the shared gather on non-HIP platforms and retains HIP's
routed-MXFP8, fused zero-pad and masked BF16 gather paths. Both paths use the
shared DP-return selector and return helper, passing V4's existing reduction policy. `MoeFinalize` directly completes the
owed MoE sum and uses the existing replicated-output contribution predicate.
The model retains CP/a2a handling, pad masking, local shared experts and TBO.
The shared return helper also uses the boundary's attention-TP group for local
buffer symmetric-memory registration when attention TP is above one.

### [c32799b](https://github.com/sgl-project/sglang/commit/c32799bea75a9b0e585925d5c00e9cc64791b7bb)

- **作者**: Cheng Wan
- **时间**: 2026-12-03T01:47:10Z
- **提交信息**: [Refactor] layer_boundary: Share DP return selection across model transports (#54530)

Export `select_dp_return` and `return_to_dp_local`, and share the gather's variable-layout predicate. The selector accepts whether its caller reduces a variable gather on return. The generic boundary retains its configured return policy; the V4 transport can explicitly retain its existing variable-gather inverse. Fixed-size reduce-scatter and complete-then-scatter behavior are preserved.

### [96f1e71](https://github.com/sgl-project/sglang/commit/96f1e714b9961cf41d0c3b2f7bd7d0045f71e9e4)

- **作者**: Junlin Wu
- **时间**: 2026-12-03T01:39:50Z
- **提交信息**: [Feat] [NPU] quantization: :sparkles: Support online W4A4 MoE (#32602)

### [0cc979c](https://github.com/sgl-project/sglang/commit/0cc979cbd92ef074e6b3c99d8951ac3698817b5e)

- **作者**: Song Bian
- **时间**: 2026-12-03T01:38:41Z
- **提交信息**: [Fix] multimodal: Preserve token IDs in MiMo-ASR audio prompts (#54224)

Co-authored-by: Master <Master@node0.cpu.lpad-pg0.wisc.cloudlab.us>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [f028528](https://github.com/sgl-project/sglang/commit/f0285287b57c0454e8bdcf600acb38dd775e4e75)

- **作者**: Shaojun Liu
- **时间**: 2026-12-03T01:38:11Z
- **提交信息**: [Fix] gdn/mamba: Cast tracked activations to the conv-state dtype (#52974)

### [f705088](https://github.com/sgl-project/sglang/commit/f705088cb1d3687a22a7a2aaf9793d580b87d0e7)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-03T01:35:32Z
- **提交信息**: [CI] whl-release: Run the wheel tests in a Python 3.12 venv (#54835)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ec44cc6](https://github.com/sgl-project/sglang/commit/ec44cc64076faec1b1eebc0adacb524234d89a42)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-03T01:35:05Z
- **提交信息**: [CI] sgl-fa3: Build the release wheel with BUILD_JOBS=8 (#54839)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [eb9f7b1](https://github.com/sgl-project/sglang/commit/eb9f7b13610038d11ebc993fdbf75f1ec3d368be)

- **作者**: Song Bian
- **时间**: 2026-12-03T01:34:09Z
- **提交信息**: [Fix] [CPU] normalization: Respect residual strides in fused add-norm kernels (#54242)

### [d71dbbd](https://github.com/sgl-project/sglang/commit/d71dbbd05fcaf1e86e2339614554132fee55d65b)

- **作者**: Song Bian
- **时间**: 2026-12-03T01:33:52Z
- **提交信息**: [Fix] gemma3n: Pad audio embeddings before batching (#54241)

### [f2c9e77](https://github.com/sgl-project/sglang/commit/f2c9e772c888eaa5dcebd54949c6209076c006d9)

- **作者**: Ma Mingfei
- **时间**: 2026-12-03T01:28:25Z
- **提交信息**: [Perf] [CPU] gemma4: Fuse attention, FFN, and MoE routing operators (#53022)

### [5cadfff](https://github.com/sgl-project/sglang/commit/5cadfffa47cd4ce72fe6cfbe0bfd49f4752a112a)

- **作者**: Yuxingwang-intel
- **时间**: 2026-12-03T01:20:45Z
- **提交信息**: [Feat] [Intel] diffusion: Add packed QKV kernel and enable Ulysses SP on CPU (#36153)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [dc98ab8](https://github.com/sgl-project/sglang/commit/dc98ab85c1d5c6033edc83339df3a77625697ef0)

- **作者**: Alex Nails
- **时间**: 2026-12-03T01:19:20Z
- **提交信息**: [Feat] gemma4: Support encoder-free text serving (#44851)

Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [e5423b7](https://github.com/sgl-project/sglang/commit/e5423b79a9afd8a7f3ba45483f0fa6e1e25bcc2a)

- **作者**: Jiajun Li
- **时间**: 2026-12-03T01:19:01Z
- **提交信息**: [Fix] pd: Require equal aux row sizes except for hidden states (#54804)

### [152a19a](https://github.com/sgl-project/sglang/commit/152a19ad9e755962caf4676709d7ba9690f7ecd5)

- **作者**: shun8686
- **时间**: 2026-12-03T01:16:32Z
- **提交信息**: [CI] [NPU] test: Split NPU PR tests into key-path and extra blocks (#54667)

### [c8d6367](https://github.com/sgl-project/sglang/commit/c8d6367f4413ff6900db8336c3543f2a07e5e166)

- **作者**: YanbingJiang
- **时间**: 2026-12-03T01:11:38Z
- **提交信息**: [Fix] [CPU] runtime_context: Make moe_input_attn_tp_sliced graph-visible to avoid per-layer graph breaks under torch.compile (#54286)

### [e621421](https://github.com/sgl-project/sglang/commit/e621421eb4ffeafbd8c2400f201ad0da8dc39a3e)

- **作者**: DarkSharpness
- **时间**: 2026-12-03T01:06:02Z
- **提交信息**: [Fix] jit: Build with the pip CUDA toolkit when there is no system one (#53599)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0037bf7](https://github.com/sgl-project/sglang/commit/0037bf7a3f8291d3b45c448fde1bcb23ac8e04e9)

- **作者**: Jimmy Shong
- **时间**: 2026-12-03T01:03:05Z
- **提交信息**: [Perf] [NVIDIA] inkling2: Source-group qkvr weights to avoid 3x-FLOP prefill (#53372)

### [439bbbe](https://github.com/sgl-project/sglang/commit/439bbbee083cd48a810a8733bfe0c29114085a92)

- **作者**: Lee Nau
- **时间**: 2026-12-03T00:57:15Z
- **提交信息**: [Fix] megakernel: Restore Kimi K3 DSpark verification views (#51977)

Co-authored-by: Oasis-Git <ayw.sirius19@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [90d13ce](https://github.com/sgl-project/sglang/commit/90d13ce5d801b2625b979219d08453aa86a93eea)

- **作者**: StrangerTHU
- **时间**: 2026-12-03T00:55:27Z
- **提交信息**: [Perf] [NVIDIA] muse-spark: Add a Hopper (H200) serving path with W4A16 MoE, fused attention and prefill SP (#52182)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: BBuf <1182563586@qq.com>

### [019002c](https://github.com/sgl-project/sglang/commit/019002c47bfcf1422c42f8c029be8595e2f9e535)

- **作者**: Yuening Li
- **时间**: 2026-12-03T00:34:47Z
- **提交信息**: [Perf] HiSparse: Reduce redundant DSA index-K memory to increase decode capacity (#47455)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1316
- **最后更新**: 2026-12-03T17:46:31Z

## 提交统计

- **昨日提交总数**: 7
- **提交者数量**: 1
- **主要提交者**: DefTruth

## AI分析总结

## 提交总结分析

### 1. 主要更新类型
- **性能优化**（核心）：多项提交围绕 head-chunk Ulysses 通信与 torch.compile/量化协同的性能调优。
- **功能新增**：head chunk 与 UAA、量化通信的组合能力，以及 FlashInfer FA2 后端。
- **Bug 修复**：rendezvous 端口竞争、head-chunk 与 hybrid TP 兼容性。
- **重构**：统一 head-chunk 模块命名与通信状态管理。
- **文档更新**：分布式 RFC、Z-Cache 技能记录、overlap 图说明。

### 2. 关键变更点及与项目方向的关系
- **#1460 是里程碑**：从单一 FFPA A2A 内核泛化为通用的 head-chunk Ulysses 流水线，覆盖 native SDPA/Flash/FFPA/FlashInfer 多后端，并确立"head chunk 只切 head 轴、组间数学独立、无需 softmax 合并"的关键设计文档——这直接服务 README 宣称的"并行（Parallelism）"能力。
- **#5d35a6b 使 head chunk 与量化通信正交组合**：改用连续全局 head 块分配，消除量化器前置 relayout，复用 fN 量化 QKV/O 原语；这是"并行 × 量化"两大卖点的首次真正协同。
- **#96cea8c 修复 chunked 路径在 torch.compile 下反而落后的问题**：根因是 tracing 期间 collective 被强制同步、整个区域被 `compiler.disable` 破坏 CUDA graph、以及自动分组选出不足填满 attention kernel 的头数。修复后 auto-grouping 只在实测有收益的配置下走 chunk，其余回落到与标准 Ulysses 完全一致。
- **#55dd779 修正自动分组对 FP8 通信的判断**：量化后 payload 变小，chunk 仍有收益，需按 quantized 分支决定。

### 3. 对项目的影响与潜在意义
- 将 head-chunk 从实验性 FFPA 专属特性提升为**生产可用的组合式并行原语**，为大 DiT（如 FLUX）在多卡推理提供 1.09x–1.13x 的端到端加速，同时保证与标准路径**逐位一致**（bitwise equal），这是推理引擎可信度的关键。
- 修复 compile 下"分块反而变慢"的问题，避免用户默认配置下踩坑，对 PyTorch-native 的定位至关重要。
- 修复端口竞争的 rendezvous 重试（实测中让 sweep 任务从崩溃转为成功），提升了多进程启动鲁棒性。

### 4. 值得关注的技术点
- **tracing 模式下 `_c10d_functional` 原语 + 显式延迟 `wait_tensor`**：保留异步句柄而非隐式同步，是 torch.compile 下分布式集合通信的通用经验。
- 用 module-level flag 让 Dynamo 剪掉一次性跨 rank 调度检查、memo 改用 group name 作 key，减少 graph break（28 次 → 0）。
- SM-wave 启发式与"按平均本地长度统一 auto G"保证多 rank 决策一致。
- 分块尺寸支持 flat element-count 路径以处理不均匀 S_LOCAL，避免每 chunk 的 host 同步 all-gather。

### 5. 对项目整体发展的推动
README 定位是"带缓存、并行、量化和 CPU offload 的 DiT 推理引擎"。这批提交把**并行（Ulysses head chunk）与量化（FP4/6/8）两条主线真正打通**，并在 torch.compile 这一 PyTorch-native 核心场景下把性能从劣化（0.84x）拉回正收益（1.09x–1.13x），同时以逐位等价验证守住正确性底线。加上 RFC-001 对未来组合方向的规划，项目正在从"功能堆叠"走向"可正交组合、可自动调度的分布式原语体系"，这为其作为生产级 DiT 推理引擎的成熟度奠定了基础。

## 详细提交记录

### [96cea8c](https://github.com/vipshop/cache-dit/commit/96cea8c500ed7b313441d5af4a505d55a5e92275)

- **作者**: DefTruth
- **时间**: 2026-12-03T15:38:59Z
- **提交信息**: perf(head-chunk): keep the chunked path compiling and stop it losing to standard

Chunked Ulysses loses to standard Ulysses for native/flash backends + torch.compile
(CP4 0.84x on FLUX 1024^2). Three separate causes, each measured:

1. `fc.all_to_all_single` waits immediately while tracing
   (`_functional_collectives._maybe_wrap_tensor` returns `wait_tensor(...)` as soon
   as `is_torchdynamo_compiling()` holds), so every posted collective becomes
   synchronous and the per-chunk pipeline collapses.
2. The whole region was `compiler.disable`d, and inside it the CUDA-graph guard
   (`is_current_stream_capturing`) plus the schedule check (device queries, and a
   mutable set keyed by the opaque ProcessGroup) broke the graph on every block:
   28 breaks versus 0 for standard Ulysses, with repeated recompiles.
3. Auto-grouping picked head counts that underfill the attention kernel: at CP4 a
   chunk with 2 heads costs SDPA 1.72x a single 6-head call (1.02x with 3 heads),
   so G3 there loses before communication is even considered.

Fixes:

- `_a2a_async`/`_wait_a2a` keep the handle in both modes: eager uses the functional
  wrapper, tracing uses the raw `_c10d_functional` op plus an explicit deferred
  `wait_tensor`. Same for the fused quantized QKV/O primitives.
- Drop the eager-only region. The capture guard now only runs when not compiling,
  and the one-shot cross-rank schedule check lives behind a module-level flag so
  Dynamo prunes it after the first forward; the memo is keyed by group name.
- `G1` delegates to `UlyssesAttention`: one group is exactly the standard exchange,
  so the pack/unpack round is pure overhead.
- Auto-grouping now only chunks the one combination that pays back in measurements
  (PRO 5000 + B1 + CP4 + >4096 global tokens + FFPA); everything else resolves to
  G1 and therefore matches standard Ulysses exactly.

FLUX 1024^2, 28 steps, bf16, transformer compile, warmup 2 + 3 repeats: CP4
ffpa 5.44s -> 4.99s (1.09x), native 5.16s -> 5.17s, flash 5.17s -> 5.13s, CP4
native + FP8 communication 4.79s -> 4.77s. Before the fix the native/flash rows
were 0.84x/0.87x.

### [55dd779](https://github.com/vipshop/cache-dit/commit/55dd779d9ee84e82426f5a9102417268a69dbbeb)

- **作者**: DefTruth
- **时间**: 2026-12-03T12:58:20Z
- **提交信息**: perf(head-chunk): keep auto grouping under quantized communication

Sweeping native/flash through the same matrix as FFPA showed that the PRO 5000
CP4 G1 rule only holds for bf16: with FP8 communication the packed payload is
small enough that chunking keeps paying back, and auto made native/flash fall
back to the 0.84x/0.87x bf16 result instead of the 1.07x/1.08x the chunked
quantized path reaches. Thread `quantized` into `_resolve_head_chunk_groups` so
the conservative branch is skipped for quantized payloads and the SM-wave
heuristic decides. CP4 auto at 4608 tokens now lands on G3 (4.83s native /
4.81s flash) exactly like a manual G3.

### [6ea9292](https://github.com/vipshop/cache-dit/commit/6ea929285c7ad5fed53ac4345b794e4daf1b77a3)

- **作者**: DefTruth
- **时间**: 2026-12-03T12:18:49Z
- **提交信息**: docs(skill): triage Z-Cache and correct its recorded facts (#1468)

Record the Z-Cache verdict in the cache-integration skill: not worth
integrating. Its 6.22x headline is FLOPs, wall-clock is 2.93x, and at
matched wall-clock it is dominated by plain TaylorSeer N=6.

Also fix two stale facts in the existing entry: the N=4 numbers do not
exist in the paper, and the default fusion is linear, not Hermite.

Refs #1467

### [19e1ec3](https://github.com/vipshop/cache-dit/commit/19e1ec3bc45f6fa2f55bb050df7bd058fab7e894)

- **作者**: DefTruth
- **时间**: 2026-12-03T11:46:02Z
- **提交信息**: fix(cli): retry a lost rendezvous port and allow head chunks with hybrid TP

Two follow-ups on the head-chunk composition work:

- `_free_port()` released its probe socket before the workers bound it, so a
  burst of back-to-back launches could hand the same port to two runs and
  `TCPStore` failed with EADDRINUSE. Skip recently handed out ports, treat the
  rendezvous failure as retryable, and relaunch with a fresh port up to three
  times. Observed in the sweep that produced this PR's numbers, where the retry
  made the run succeed instead of aborting.
- `ulysses_head_chunk` rejected `tp_size > 1` outright, but head chunks only
  need a Ulysses group: under hybrid CP+TP the CP hooks run first and TP then
  shards the heads, so the chunk split simply operates on `H_GLOBAL / tp_size`.
  Pure TP still fails the existing `ulysses_size > 1` gate, which is the real
  requirement. Verified on FLUX with `ulysses=2,tp=2`: head chunks (bf16 and
  FP8 communication) reproduce the hybrid baseline byte for byte.

### [5d35a6b](https://github.com/vipshop/cache-dit/commit/5d35a6b54393e5b3991549e7a0bce2750f3d4bcd)

- **作者**: DefTruth
- **时间**: 2026-12-03T11:04:56Z
- **提交信息**: feat(distributed): compose head chunks with UAA and quantized communication

Head chunking split the local head axis into G interleaved blocks, so a chunk
had to be reordered before the fused FP4/FP6/FP8 quantizer could read it.
Assign contiguous global head blocks instead: chunk g covers
[g*W*HC, (g+1)*W*HC) and rank r owns sub-block r, so a chunk is one head-axis
slice and the quantizer reads it through its strides without any relayout.

- allow ulysses_head_chunk together with ulysses_anything and
  quant_communicate_kwargs; ring, ulysses_async, TP and CP degrees other than
  2/4 stay rejected
- add a flat, element-count split-size path for uneven per-rank S_LOCAL and
  reuse the fused fN QKV/O primitives for the quantized payload
- gather split sizes once per forward, resolve auto G from the average local
  length so every rank agrees, and forward the sizes so the primitives skip
  per-chunk host-synchronizing all-gathers
- require bf16 Q/K/V on the quantized path and reject fp16 loudly
- add bits/quant_type/quantize_k to the cross-rank schedule check

Verified against standard UAA with the same quantization: bitwise equal for
world 2/4 x G{auto,1,2,4} x bits{none,8,6,4} x quantize_k x even/uneven, and
with the real FFPA backend. FLUX E2E is byte-identical (bf16, FP8, FP4+UAA and
CP4 ragged), and 1024^2/28-step compile reaches 1.101x on CP2 and 1.131x on
CP4.

### [f234da0](https://github.com/vipshop/cache-dit/commit/f234da093fc24c0521fd7f3dfe1f7aa2d18a9ab0)

- **作者**: DefTruth
- **时间**: 2026-12-03T08:19:38Z
- **提交信息**: docs(skill): require releases to start from main (#1462) (#1463)

### [20ca35c](https://github.com/vipshop/cache-dit/commit/20ca35ce7fe0645ad043635fb008038929c38114)

- **作者**: DefTruth
- **时间**: 2026-12-03T07:32:06Z
- **提交信息**: Generalize Async Ulysses with Head Chunk (#1460)

* feat(distributed): add pipelined Ulysses A2A attention

Pipeline QKVO all-to-all per head group with the FFPA A2A kernel, including CP/CLI configuration, auto scheduling, documentation, and bitwise multi-rank coverage. Refs #1459.

* feat(distributed): generalize Ulysses head-chunk pipelines

Compose per-head-group QKVO all-to-all with regular native SDPA, FlashAttention, and FFPA forward ops. Manage communication state and layouts in a dedicated communicator and remove the dedicated FFPA A2A kernel dependency. Refs #1459.

* feat(attention): add opt-in FlashInfer FA2 backend

Add a lazy-loaded B1 dense FlashInfer FA2 adapter with standard and head-chunk Ulysses support, registry and CLI integration, independent SDPA reference tests, and generic head-chunk documentation. Refs #1459.

* fix(distributed): refine A2A scheduling and docs

* docs(distributed): clarify async head chunk guidance

* docs(distributed): clarify head chunks in overlap diagram

* docs(distributed): record head-chunk math independence

Head chunking splits only the head axis while QKVO keeps the full sequence, so groups are independent and need no cross-group softmax/LSE merge, unlike Ring attention.

* refactor(distributed): rename head-chunk config keys and merge module

Rename ulysses_a2a/ulysses_a2a_head_groups to ulysses_head_chunk/ulysses_head_chunk_groups, merge ulysses_a2a.py into ulysses.py, rename the class to UlyssesAttentionHeadChunk, and rename the head-chunk test files. Update docs, skills, and the strify tag (UA2A -> UHC).

* chore(docs): stop tracking the head-chunk overlap PDF

The PDF is a local render artifact; docs embed the PNG and the TeX source stays tracked.

* docs(skill): add distributed RFC for head-chunk combinations

Add references/RFC.md to track future distributed directions; RFC-001 records UAA x quantized communication x head chunk as logically orthogonal and reusable via the existing UAA fN primitives.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98187
- **最后更新**: 2026-12-04T10:51:24Z

## 提交统计

- **昨日提交总数**: 93
- **提交者数量**: 72
- **主要提交者**: liuzhenwei, Sunil Upare, stefankoncarevic

## AI分析总结

# vLLM 昨日提交总结（共 93 条）

## 一、主要更新类型分布

- **性能优化**占比最高，覆盖采样器 Triton top-k/top-p 内核（约 3 倍提速）、MoE Triton 回退阈值、FlashInfer CuTeDSL megakernel 引导、KV 缓存写入与 ROCm 注意力分块优化等。
- **Bug 修复**约占三分之一，涉及投机解码（SWA padding 跳过、MTP idle 批次 query 长度）、注意力（FlexAttention 块掩码持久化）、多模态、KV 卸载、Rust 前端（视频标记解析、工具调用匹配、reasoning 保留）及 NUMA 绑定、warmup 块 ID 跨池污染等。
- **功能新增**：CAKE 注意力后端、LoRA 支持 Nomic BERT、EmbeddingGemma2 多模态归一化、KV Offload 监控指标暴露、Nemotron 与 Alpamayo 2 新模型及量化 recipe。
- **平台适配**：ROCm 占比显著（gfx950 KV 单 wave 写入、MI300~355 FP8/MXFP4 配方、EPLB、gfx115x、DeepSeek V4.1 大步长 MoE），XPU/Intel（Xe3p FP8 内核、通用稀疏 MLA 复用）与 Gaudi 均有推进。
- **CI/工程治理与重构**：死代码检查 pre-commit、Ruff 禁用 torch.cuda API、依赖升级、Docker 构建，以及稀疏 MLA 类复用、投机解码草稿层结构重构。

## 二、关键变更与项目方向

围绕 README "Easy, fast, and cheap LLM serving for everyone" 的愿景，提交沿三条主线展开：

- **Fast**：分层 LM head 草稿器（#67300）与草稿层 KV 别名深化投机解码；采样与 MoE 内核级优化直接压榨硬件潜力，改善高并发吞吐与延迟尾部。
- **Cheap**：KV 卸载体系持续完善——Mooncake spec-decode 长度修复、Mamba 检查点、P/D 负载切断、命中范围合并、CPU 缓存 gauges、连接器 ACK 压缩（NIXL descriptors），配合多路量化 recipe 降低显存与算力成本。
- **Everyone**：AMD/Intel/NVIDIA 三线并进，Rust 前端集中打磨（指标导出、线程生命周期治理）走向生产可用；新增 AMD/ROCm committer，社区治理同步强化。
- **分布式与长上下文**：PP 微批容量计入等待请求、NIXL 推送下 Mamba 混合、Elastic EP CuteDSL 精度修复、Nemotron Shortcut SDSA decode 上下文并行（#71276）与 batch-sharded sampling（#71333），支撑大规模部署。
- **RL/训练侧**：routed experts 共享对象、NCCL M2N 共享加载计划，表明训练支撑能力同步加强。

## 三、对项目的影响

- 短期提升多平台正确性与稳定性，CI 噪声下降，质量护栏随快速迭代同步加固。
- 中期巩固投机解码、MoE 量化、KV 分层/卸载三大性能主线，直接降低服务单位成本；CAKE 后端与更多量化配方扩大硬件与精度选择矩阵，降低用户调优门槛。
- KV Offload 可观测性（pending work、events、stats）提升，利好生产容量规划与故障排查，为大规模 disaggregated serving 铺路。

## 四、值得关注的技术点

- **分层 LM head 草稿器**与 gfx950 单 wave KV 写入、UMBP 单范围拷贝，体现架构级与访存级双层优化。
- **MXFP4 oracle 路由**统一 compressed-tensors W4A16 MoE 量化路径，利好新量化标准落地。
- Triton 内核精确重写与 CuTeDSL megakernel 并存，显示 kernel 层同时押注多种 DSL 生态；`cache_salt` 作用域对象共享等细节反映分布式 KV 协议走向精细化。
- **AI 代理深度参与开发**：vllm-agent、Claude、OpenAI Codex 高频作为共同作者，AI 辅助已成常态工作流。

## 五、整体评价

昨日提交显示 vLLM 正从"能跑"走向"跑得精"：以跨平台性能调优与工程质量加固为重心，借 AI 辅助与 CI 治理维持高吞吐协作。项目在推理性能、硬件覆盖和生产可靠性三个维度的竞争壁垒持续强化，与其"人人可用的低成本 LLM 服务"愿景高度一致，为下一阶段多硬件普惠与生产级部署奠定了坚实基础。

## 详细提交记录

### [3c944dc](https://github.com/vllm-project/vllm/commit/3c944dca58f9c27f69f93841e48d1113b394b660)

- **作者**: jiaji-huang
- **时间**: 2026-12-03T23:42:01Z
- **提交信息**: [Spec Decode] Hierarchical LM head for drafters (#67300)

Signed-off-by: Jiaji Huang <jiajih@nvidia.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d2e7151](https://github.com/vllm-project/vllm/commit/d2e7151d46c7d249d28137155d3eb7d1decae9f9)

- **作者**: Stu Cao
- **时间**: 2026-12-03T22:57:36Z
- **提交信息**: [KV Connector][Bugfix] Mooncake store: do not count scheduled spec-decode drafts in a new request's save length (#68262)

Signed-off-by: Stu Cao <stu@primeintellect.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3c5c1dc](https://github.com/vllm-project/vllm/commit/3c5c1dcc9ee9f09e5ca1cda07c715c8d315244f7)

- **作者**: Fangzhou Ai
- **时间**: 2026-12-03T22:44:18Z
- **提交信息**: [Governance] Add Fangzhou-Ai as committer for AMD GPU / ROCm (#71683)

Signed-off-by: Fangzhou Ai <fangzhou.ai@amd.com>

### [8d23ff1](https://github.com/vllm-project/vllm/commit/8d23ff10df2347e1bee7aa75fb00a8a018cefae4)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-03T21:43:32Z
- **提交信息**: [ROCm][Misc] Keep the indexer gather despecialization to the per-chunk sizes (#71149)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1bb0da2](https://github.com/vllm-project/vllm/commit/1bb0da2fcfb298d2050fc6f1a103a6b8da0182cd)

- **作者**: Lucas Wilkinson
- **时间**: 2026-12-03T21:36:21Z
- **提交信息**: [Build] Declare CUDA kernel sources with per-compiler arch lists (#71625)

Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2314587](https://github.com/vllm-project/vllm/commit/2314587f49e4142ad057caf2ecb371b5ed959437)

- **作者**: Nick Hill
- **时间**: 2026-12-03T21:03:39Z
- **提交信息**: [Core] PP microbatch cap: count waiting requests' computed tokens (#70906)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c178823](https://github.com/vllm-project/vllm/commit/c178823d8b390fcce01b67ae5080bace05c5450c)

- **作者**: Rohan Potdar
- **时间**: 2026-12-03T21:01:08Z
- **提交信息**: [ROCm][MoE] Support routed-experts capture on monolithic MXFP4 experts (#70889)

Signed-off-by: Rohan Potdar <rohan.potdar@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [d7964f9](https://github.com/vllm-project/vllm/commit/d7964f956acf9e871cd763fcac22d269647f820f)

- **作者**: Harry Mellor
- **时间**: 2026-12-03T20:03:43Z
- **提交信息**: [CI] Bump Transformers version to 5.25.1 (#71120)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [41b28ac](https://github.com/vllm-project/vllm/commit/41b28ac1aa7f51e17d2fe4c994c9f4bfaf7d783f)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-03T20:01:49Z
- **提交信息**: [ROCm][CI] Build ci-selector's ROCm kernel recorder in the AMD Docker Build Metadata step (#71664)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [519fc26](https://github.com/vllm-project/vllm/commit/519fc262862902424034211333e52566555b26c8)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-03T19:50:43Z
- **提交信息**: [ROCm][Perf] Launch the per-token-head KV cache write with one wave on gfx950 (#70540)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5fc700a](https://github.com/vllm-project/vllm/commit/5fc700aa394d45e3a480bb4f055a5b4ff8f3f67b)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-03T19:40:07Z
- **提交信息**: [Spec Decode] Give HY-V4 DFly draft layers a construction-time writable KV alias (#71212)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Lucas Wilkinson <LucasWilkinson@users.noreply.github.com>

### [1450e53](https://github.com/vllm-project/vllm/commit/1450e53a90797bda32707e012add36c260844d6c)

- **作者**: Fanli Lin
- **时间**: 2026-12-03T19:39:37Z
- **提交信息**: [XPU] Refactor XPU_MLA_SPARSE onto the common sparse MLA classes (#70801)

Signed-off-by: Lin, Fanli <fanli.lin@intel.com>
Signed-off-by: root <root@gnr17409.jf.intel.com>
Signed-off-by: Fanli Lin <fanli.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: root <root@gnr17409.jf.intel.com>

### [800c574](https://github.com/vllm-project/vllm/commit/800c5749fe495f90e4d96245ecdf399137b83a49)

- **作者**: danielafrimi
- **时间**: 2026-12-03T19:20:52Z
- **提交信息**: [Feature][Nemotron Shortcut] Long-context BF16 serving: bounded SDSA workspaces and SDSA decode context parallelism (#71276)

Signed-off-by: Daniel Afrimi <dafrimi@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [24ec35f](https://github.com/vllm-project/vllm/commit/24ec35f5dd626ed75609a89867606f362153d39b)

- **作者**: fxmarty-amd
- **时间**: 2026-12-03T19:12:01Z
- **提交信息**: [CI] Skip failing inkling2 test on ROCm requiring humming until #67685 lands (#71640)

Signed-off-by: Felix Marty <Felix.Marty@amd.com>

### [5bfbdca](https://github.com/vllm-project/vllm/commit/5bfbdca9f85b313bf988c70dad13eb70e0438771)

- **作者**: 최재영
- **时间**: 2026-12-03T18:52:15Z
- **提交信息**: [Bugfix][Multimodal] Pass FlashInfer metadata in the Qwen3-Omni audio encoder (#68083)

Signed-off-by: 최재영 <144660874+Jaeyeong-CHOI@users.noreply.github.com>
Co-authored-by: OpenAI Codex (GPT-6 Astra) <noreply@openai.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [0cb2bcd](https://github.com/vllm-project/vllm/commit/0cb2bcda294e005a3468ffe5cff650272cf39b88)

- **作者**: djramic
- **时间**: 2026-12-03T18:25:52Z
- **提交信息**: [CI] Fix a cross-stream race in the SimpleCPUOffload round-trip test (#71628)

Signed-off-by: Djordje Ramic <djoramic@amd.com>

### [25a9c56](https://github.com/vllm-project/vllm/commit/25a9c567e1ba65cc3375db184b7c527556bfd4d2)

- **作者**: Itay Alroy
- **时间**: 2026-12-03T18:13:17Z
- **提交信息**: [Elastic EP] Fix CuteDSL accuracy after scaling (#71423)

Signed-off-by: Itay Alroy <ialroy@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7174558](https://github.com/vllm-project/vllm/commit/71745587faa1be24e3741471c654d526b840efac)

- **作者**: Ylean
- **时间**: 2026-12-03T18:09:04Z
- **提交信息**: [Bugfix][Multimodal] Charge the stacked output of video/jpeg frame sequences (#71608)

Signed-off-by: Ylean <Woolgathererer@users.noreply.github.com>
Co-authored-by: Ylean <Woolgathererer@users.noreply.github.com>

### [e45eb6d](https://github.com/vllm-project/vllm/commit/e45eb6d34183f2624085988d0d49ff0bd4861bdf)

- **作者**: recky-c
- **时间**: 2026-12-03T17:54:25Z
- **提交信息**: [Bugfix][Attention] Avoid invalid or draft-inherited skip_page_size_padded on SWA (#70961)

Signed-off-by: gcw_DTa4OOyR <akIbL05P0REysxO0.gcw_DTa4OOyR@noreply.gitcode.com>
Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: gcw_DTa4OOyR <akIbL05P0REysxO0.gcw_DTa4OOyR@noreply.gitcode.com>
Co-authored-by: zjy0516 <riverclouds.zhu@qq.com>

### [2bc4c05](https://github.com/vllm-project/vllm/commit/2bc4c057656fc18b6ca5c6269982bf4639d799ce)

- **作者**: Maithili Joshi
- **时间**: 2026-12-03T17:47:58Z
- **提交信息**: [Bugfix] Reserve peer microbatch workspaces after profiling (#61584)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>

### [9ec9eff](https://github.com/vllm-project/vllm/commit/9ec9eff2113e0abaf37fa2a5f8df1223d4e3114f)

- **作者**: Haohong Lin
- **时间**: 2026-12-03T17:39:19Z
- **提交信息**: [Bugfix][HiSparse] Keep residency scatter inputs contiguous (#71267)

Signed-off-by: Lin Haohong <1605058857@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>

### [bb806e2](https://github.com/vllm-project/vllm/commit/bb806e22070d6426c71792c28e331e4941ab6965)

- **作者**: stefankoncarevic
- **时间**: 2026-12-03T17:32:45Z
- **提交信息**: [CI][ROCm] Keep vLLM out of the spawned HIP memory probe in tests (#71538)

Signed-off-by: Stefan Koncarevic <stefan.koncarevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1213b79](https://github.com/vllm-project/vllm/commit/1213b7920ade876d8c3786680c4c52f51556afb8)

- **作者**: gwokhou
- **时间**: 2026-12-03T17:22:21Z
- **提交信息**: [Bugfix][ROCm][Quantization] Use kFp8StaticChannelSym for FBGEMM & ModelOpt per-channel FP8 (#69390)

Signed-off-by: Guohao Zhang <akidezhang@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [3c38d2b](https://github.com/vllm-project/vllm/commit/3c38d2b8a6456055f97fecbcf9e3adac098345a1)

- **作者**: viktorkou
- **时间**: 2026-12-03T17:02:01Z
- **提交信息**: [Perf][Model Loader] Stream runai_streamer weights to the GPU on one rank (#71321)

Signed-off-by: Viktor Koukouliev <vkoukouliev@nvidia.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bb3c77d](https://github.com/vllm-project/vllm/commit/bb3c77db33af7fe5117a125bbf138a38099f59bc)

- **作者**: Harry Mellor
- **时间**: 2026-12-03T16:57:32Z
- **提交信息**: [Bugfix] Fix ModernBertDecoder on middle pipeline parallel stages (#71442)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [fc87929](https://github.com/vllm-project/vllm/commit/fc879295949bbdec075b28e329039a24306c95b6)

- **作者**: zibuyu
- **时间**: 2026-12-03T16:54:35Z
- **提交信息**: [CI] Enforce banned torch.cuda APIs with Ruff (#71496)

Signed-off-by: zibuyu <zibuyu423@gmail.com>

### [4224a63](https://github.com/vllm-project/vllm/commit/4224a633d08685e5bb1b58b68551917a3702d2a0)

- **作者**: Markus Hartikainen
- **时间**: 2026-12-03T16:38:48Z
- **提交信息**: [ROCm][DSv4.1] gfx942 large-step MoE for decode steps above the mono limit (#68033)

Signed-off-by: Markus Hartikainen <markus.hartikainen@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [302831b](https://github.com/vllm-project/vllm/commit/302831b2da7af6f19be971557988c84b92e9f65b)

- **作者**: Itay Alroy
- **时间**: 2026-12-03T15:52:24Z
- **提交信息**: [CI] Allow time for cold MoE kernel compilation (#71601)

Signed-off-by: Itay Alroy <ialroy@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [859e5e8](https://github.com/vllm-project/vllm/commit/859e5e8e294dfabb4cb81843da01bb9e5c6fbbd2)

- **作者**: Ziqi Yin
- **时间**: 2026-12-03T15:40:11Z
- **提交信息**: [Bugfix][EPLB] Avoid duplicate profile buffer allocation and skip NCCL profile reservation for `torch_gloo` (#71076)

Signed-off-by: Ziqi Yin <62246771+Heisenberg-Yin@users.noreply.github.com>

### [f78f6b8](https://github.com/vllm-project/vllm/commit/f78f6b8ce773430e1be5a82b33471e3aadbc1f4f)

- **作者**: Bowen Wang
- **时间**: 2026-12-03T15:19:28Z
- **提交信息**: [NIXL] Allow Mamba/SSM hybrids under PP and DCP in push mode (#69369)

Signed-off-by: Bowen Wang <bowen@inferact.ai>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6232613](https://github.com/vllm-project/vllm/commit/62326139b4420c6ad54a57fca7a21bdf680d328e)

- **作者**: Ruben Marias
- **时间**: 2026-12-03T15:18:53Z
- **提交信息**: [Perf][Gemma4] Run attention and FFN only for logit rows in the last KV-producing layer (#69422)

Signed-off-by: rubenmarias <rmarias@nvidia.com>
Co-authored-by: rubenmarias <rmarias@nvidia.com>
Co-authored-by: Vadim Gimpelson <156319763+vadiklyutiy@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [80d0554](https://github.com/vllm-project/vllm/commit/80d0554515f1c7a006e6753d63d6b3a36bf99e7c)

- **作者**: Jee Jee Li
- **时间**: 2026-12-03T15:17:10Z
- **提交信息**: [MoE] Route compressed-tensors MXFP4 W4A16 MoE through the MXFP4 oracle (#71570)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Bill Nell <bnell@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [685c2ea](https://github.com/vllm-project/vllm/commit/685c2ead05dce674fad42566d426d811366a4c46)

- **作者**: Bugen Zhao
- **时间**: 2026-12-03T15:08:15Z
- **提交信息**: [CI/Build] Install `libturbojpeg` and `libwebp` for `vllm-rs` in Docker images (#70957)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6ad34a8](https://github.com/vllm-project/vllm/commit/6ad34a8a56e749f69a6a74926d6b3a63d006a3d5)

- **作者**: Bugen Zhao
- **时间**: 2026-12-03T14:14:00Z
- **提交信息**: [Bugfix][Rust Frontend] Keep the continued DeepSeek V3.2 assistant turn's reasoning (#71597)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8e2bd07](https://github.com/vllm-project/vllm/commit/8e2bd07610f6ef733a40c2ecc1ee3eb5f9f56888)

- **作者**: Bugen Zhao
- **时间**: 2026-12-03T14:13:26Z
- **提交信息**: [Rust Frontend] Export KVCR secondary-tier metrics (#71596)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4b1b112](https://github.com/vllm-project/vllm/commit/4b1b112cdd6509b13d099d028cf907535f775140)

- **作者**: Bugen Zhao
- **时间**: 2026-12-03T14:12:22Z
- **提交信息**: [Rust Frontend] Match Qwen3 Coder tool-call wrappers by token identity (#71578)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ea8ecfd](https://github.com/vllm-project/vllm/commit/ea8ecfd5fdb40726a0a9c5e49d8b328cbee0b88d)

- **作者**: Bugen Zhao
- **时间**: 2026-12-03T14:05:48Z
- **提交信息**: [Rust Frontend] Accept top_k -1 on /v1/messages (#71595)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1a3ea0d](https://github.com/vllm-project/vllm/commit/1a3ea0d94d46fbe65158760d703d0ca12f0af2d6)

- **作者**: scott white
- **时间**: 2026-12-03T14:03:46Z
- **提交信息**: [Model] Add Alpamayo 2 Edge (reasoning model) (#67585)

Signed-off-by: Scott White <whitesscott@comcast.net>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5f89825](https://github.com/vllm-project/vllm/commit/5f89825479abe0ff6d2794efe03f8450263c0604)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-03T13:56:06Z
- **提交信息**: [MM] Support mm_device_do_normalize for DiffusionGemma (#71535)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [74750e4](https://github.com/vllm-project/vllm/commit/74750e473b8761f6e46b5b3201f9e7d3f19bdce8)

- **作者**: aoshen02
- **时间**: 2026-12-03T13:49:56Z
- **提交信息**: [LoRA][MoE] Match plain checkpoint names on LoRA-wrapped experts (#68978)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: linitra24 <renshuang.zhou@daocloud.io>

### [c45b659](https://github.com/vllm-project/vllm/commit/c45b659681b0b470d92b3496183b4ef83f805597)

- **作者**: Advay Monga
- **时间**: 2026-12-03T13:11:42Z
- **提交信息**: [KV Offload] Add tiering lookup sync time counters, deprecate the sync delay histogram (#67535)

Signed-off-by: Advay Monga <advaymonga@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1165353](https://github.com/vllm-project/vllm/commit/1165353d2a70ca044fd2fdbd1d731a7f91c33cfc)

- **作者**: GuorongYe
- **时间**: 2026-12-03T13:00:27Z
- **提交信息**: [Perf][EC Connector] Build NIXL transfer descriptors as an Nx3 array (#71498)

Signed-off-by: grYe99 <guorongye99@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1d25624](https://github.com/vllm-project/vllm/commit/1d25624707da0ebe4d244d4325b31c890cd26f7c)

- **作者**: Yuhao Zhang
- **时间**: 2026-12-03T13:00:15Z
- **提交信息**: [Inkling2] Warn when sharing KV across loop passes (#71190)

Signed-off-by: zhangyh596 <2165911438@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ab4686b](https://github.com/vllm-project/vllm/commit/ab4686b628ba24fff2f287e043fd26023628e72c)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-03T12:55:25Z
- **提交信息**: [CI] Fix check-dead-code failures on main (#71579)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Antigravity <noreply@google.com>

### [f8269cf](https://github.com/vllm-project/vllm/commit/f8269cf4d07166645b5459355a57c35d53543fac)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-03T11:50:26Z
- **提交信息**: [CI][Test] Make Inductor deterministic in the PP equivalence test (Cohere norms) (#68396)

Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8e305f5](https://github.com/vllm-project/vllm/commit/8e305f5ea8e546e521f7a5b4d62b0899c98478d2)

- **作者**: Bugen Zhao
- **时间**: 2026-12-03T11:41:31Z
- **提交信息**: [Rust Frontend] Join runtime workers on a reaper thread instead of detaching them (#71481)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c58cf1f](https://github.com/vllm-project/vllm/commit/c58cf1f310fcf1da9bf49e7b287f157f61d15d93)

- **作者**: Bugen Zhao
- **时间**: 2026-12-03T11:40:41Z
- **提交信息**: [Rust Frontend] Rename parser `SpecialToken` to `MarkerToken` (#71533)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [739290e](https://github.com/vllm-project/vllm/commit/739290e9bef2f5e816bba20da4f89ad718352576)

- **作者**: roikoren755
- **时间**: 2026-12-03T11:25:29Z
- **提交信息**: [Model] Nemotron Shortcut: support batch-sharded sampling (#71333)

Signed-off-by: Roi Koren <roik@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [594fbc7](https://github.com/vllm-project/vllm/commit/594fbc7e1dc7232644d4cd0428f7fee9f10d1c63)

- **作者**: Tristan Timblin
- **时间**: 2026-12-03T11:24:30Z
- **提交信息**: [Bugfix][Rust Frontend] Send a vLLM User-Agent on media URL fetches (#71337)

Signed-off-by: Tristan Timblin <tatimblin@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e820dec](https://github.com/vllm-project/vllm/commit/e820dec6c263fa7671c461d9eec72e632fc1238a)

- **作者**: Canlin Guo
- **时间**: 2026-12-03T11:23:56Z
- **提交信息**: [Rust Frontend] Forward transfer params on /v1/messages for disaggregated serving (#71279)

Signed-off-by: Canlin <canlinguosdu@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b6f879e](https://github.com/vllm-project/vllm/commit/b6f879ea9feb28d53127e139c12356a43f0b5b79)

- **作者**: bzsuni
- **时间**: 2026-12-03T11:20:58Z
- **提交信息**: [Bugfix] Honor child engine IDs in MultiConnector (#63353)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0e7d899](https://github.com/vllm-project/vllm/commit/0e7d89931640d72726f7b8eb9d249f95e463ebe3)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-03T11:18:01Z
- **提交信息**: [CI] Add pre-commit dead code check using unref (#70858)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Antigravity <noreply@google.com>

### [0e8c5f6](https://github.com/vllm-project/vllm/commit/0e8c5f622f138bdce14a917572e3f48e2311c927)

- **作者**: Mikko Tukiainen
- **时间**: 2026-12-03T10:53:32Z
- **提交信息**: [ROCm][Recipe] Add Qwen3-30B-A3B-Thinking-2507 with an AMD PTPC FP8 variant (MI300X/MI325X/MI350X/MI355X, TP1) (#68682)

Signed-off-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [558eff0](https://github.com/vllm-project/vllm/commit/558eff0c17d9d4c72ba74526b16fc010ef0fd412)

- **作者**: Aaron Hao
- **时间**: 2026-12-03T10:52:36Z
- **提交信息**: [RL] Sharded RDT on the load plan (#68038)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [75c6a54](https://github.com/vllm-project/vllm/commit/75c6a54ead218f0a41eeff70ad7a21a6ee790af4)

- **作者**: Ankit Raj
- **时间**: 2026-12-03T10:42:44Z
- **提交信息**: [Bugfix][KV Offload] Reject canonical_layout for specs that don't support it (#70637)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Signed-off-by: Ankit Raj <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f0f2eff](https://github.com/vllm-project/vllm/commit/f0f2effc1143f3f24653534018e27dd9ed0f7377)

- **作者**: Zheng Gong
- **时间**: 2026-12-03T10:10:31Z
- **提交信息**: [ROCm][MoE] Support MiniMax MXFP4 checkpoints in the AITER Triton W4A16 backend (#69179)

Signed-off-by: Zheng Gong <zgong@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [195ab85](https://github.com/vllm-project/vllm/commit/195ab85f2e49f9a458b65d1204e9a6f2f9622de8)

- **作者**: ZhouXiaoya25
- **时间**: 2026-12-03T09:57:56Z
- **提交信息**: [XPU][UT] Skip CUDA-only Inkling2 MNNVL allreduce tests on non-CUDA platforms (#71266)

Signed-off-by: ZhouXiaoya25 <xiaoya.zhou@intel.com>

### [b3b07b1](https://github.com/vllm-project/vllm/commit/b3b07b1466edbcf1886c3f79dae04cbf21907293)

- **作者**: waizuichougou
- **时间**: 2026-12-03T09:19:16Z
- **提交信息**: [Perf][KV Offload][P2P] Release unused prefiller stores on local decoder hits (#70052)

Signed-off-by: waizuichougou <2082431897@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6fd5354](https://github.com/vllm-project/vllm/commit/6fd5354d2ec7a258e84354bf98b892673476a641)

- **作者**: ChengYM
- **时间**: 2026-12-03T09:11:19Z
- **提交信息**: [Perf][UMBP] Copy a block-outer page as one range per block (#70775)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4c0aa43](https://github.com/vllm-project/vllm/commit/4c0aa43564ef793d872550840cb6ae8990151594)

- **作者**: liuzhenwei
- **时间**: 2026-12-03T09:05:44Z
- **提交信息**: [XPU][CI] Enable ViT CUDA graph tests on XPU (#70828)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Signed-off-by: liuzhenwei <zhenweiliu@habana.ai>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9792639](https://github.com/vllm-project/vllm/commit/9792639fe1c5dd5f98f58e113913d82a7dc631a1)

- **作者**: Tomas Ruiz
- **时间**: 2026-12-03T09:04:10Z
- **提交信息**: [Perf][Sampler] Exact Triton top-k/top-p kernel, ~3x faster (#66792)

Signed-off-by: Tomas Ruiz <tomas.ruiz.te@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: Michael Goin <mgoin64@gmail.com>
Co-authored-by: BESzbing <335393901+BESzbing@users.noreply.github.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e87f2af](https://github.com/vllm-project/vllm/commit/e87f2af7a56295e0ada7df45ca9ef681f033bc83)

- **作者**: roigarnettNvidia
- **时间**: 2026-12-03T08:28:06Z
- **提交信息**: [Attention] Add --attention-backend CAKE (FlashInfer Cake FMHA) (#71023)

Signed-off-by: Roi Garnett <rgarnett@nvidia.com>
Co-authored-by: tomeras91 <57313761+tomeras91@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b829e09](https://github.com/vllm-project/vllm/commit/b829e09e33c1a04beec5cb6495e05cb410bbbec8)

- **作者**: Demis  TaeKyu Eom
- **时间**: 2026-12-03T08:26:20Z
- **提交信息**: [Perf][MoE] Raise the SM100 Triton fallback bound in TritonOrCutlassExperts to 32 tokens (#66562)

Signed-off-by: Demis TaeKyu Eom <shelling203@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: bnellnm <49004751+bnellnm@users.noreply.github.com>

### [07224f2](https://github.com/vllm-project/vllm/commit/07224f2fcd46d5fcb8e732fd5a19561191cdc6d4)

- **作者**: Anjie Hou
- **时间**: 2026-12-03T08:19:03Z
- **提交信息**: [KV Connector][Mooncake] Make the Mamba checkpoint backoff opt-in (#71513)

Signed-off-by: specture724 <specture724@gmail.com>

### [73c6d05](https://github.com/vllm-project/vllm/commit/73c6d05b1e768c907e222ae3368b9e78b0e6f09c)

- **作者**: Sunil Upare
- **时间**: 2026-12-03T08:11:10Z
- **提交信息**: [Bugfix][Rust Frontend] Match rendered video markers in tokenized prompts (#71039)

Signed-off-by: Alexandre Milesi <milesial@users.noreply.github.com>
Signed-off-by: Sunil Upare <sunilupare45@gmail.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Alexandre Milesi <milesial@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [ad735d5](https://github.com/vllm-project/vllm/commit/ad735d5aa499fde8ee77f3e04e9cfcff66fe727a)

- **作者**: Ylean
- **时间**: 2026-12-03T08:10:54Z
- **提交信息**: [Bugfix][UMA] Read the corrected free memory at capacity-dependent call sites (#71005)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Signed-off-by: Ylean <Woolgathererer@users.noreply.github.com>
Co-authored-by: Ylean <Woolgathererer@users.noreply.github.com>

### [566de59](https://github.com/vllm-project/vllm/commit/566de592ed118596def36ceddf7b747b7f95b154)

- **作者**: Ruoqian Guo
- **时间**: 2026-12-03T07:49:06Z
- **提交信息**: [Perf][MoE] Bootstrap FlashInfer's CuTeDSL megakernels over the EP group's CPU process group (#70564)

Signed-off-by: Ruoqian Guo <22525902+ruoqianguo@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d5e91d7](https://github.com/vllm-project/vllm/commit/d5e91d72bc1bf03ea3b51c59f1af38a819986afa)

- **作者**: aoshen02
- **时间**: 2026-12-03T07:17:39Z
- **提交信息**: [RL] Deliver routed experts through shared objects scoped by cache_salt (#57968)

Signed-off-by: aoshen524 <aoshen524@gmail.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: aoshen524 <aoshen524@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1953af8](https://github.com/vllm-project/vllm/commit/1953af870496f9f6f7d203eecd48a08a7e6c7f20)

- **作者**: zw
- **时间**: 2026-12-03T07:16:53Z
- **提交信息**: [KV Offload] Expose CPU cache resident and retained gauges (#71179)

Signed-off-by: liteboy-bit <liteboy-bit@users.noreply.github.com>
Co-authored-by: liteboy-bit <liteboy-bit@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [54f825d](https://github.com/vllm-project/vllm/commit/54f825d35a1528f1cd93708d39d27ef14977d4f5)

- **作者**: Di Nguyen
- **时间**: 2026-12-03T07:12:13Z
- **提交信息**: [ROCm] Fix `hipccl` include path for `ROCm 10.3`  (#71357)

Signed-off-by: NguyenNhuDi <dinguyennhu@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [5213267](https://github.com/vllm-project/vllm/commit/5213267474d49113179cb915f01100b1d5316497)

- **作者**: Chauncey
- **时间**: 2026-12-03T07:11:32Z
- **提交信息**: [Perf][HY V4] Make iHC sequence parallelism threshold configurable (#70108)

Signed-off-by: chaunceyjiang <chaunceyjiang@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [92677eb](https://github.com/vllm-project/vllm/commit/92677eb299479286e38429bfae274430a1a48fd6)

- **作者**: Anjie Hou
- **时间**: 2026-12-03T07:01:44Z
- **提交信息**: [KV Connector][Mooncake] Cut P/D loads at the Mamba prefix-cache checkpoint (#70941)

Signed-off-by: specture724 <specture724@gmail.com>
Co-authored-by: Antigravity <antigravity@google.com>

### [653a5d1](https://github.com/vllm-project/vllm/commit/653a5d1dbb870618117a5476da413d5b8308c7e1)

- **作者**: Hao Shan
- **时间**: 2026-12-03T06:55:30Z
- **提交信息**: [ROCm][Qwen4Exp] Declare and test UMBP KV offloading support for Qwen3.8-Flash-Next (#70114)

Signed-off-by: haoshan98 <haoshanw@gmail.com>
Co-authored-by: TJian <tunjian.tan@embeddedllm.com>

### [fee6e17](https://github.com/vllm-project/vllm/commit/fee6e17c7a8e6fb3bdbd71fb81b1d30a7dab21ed)

- **作者**: Mikko Tukiainen
- **时间**: 2026-12-03T06:49:28Z
- **提交信息**: [ROCm][Recipe] Llama-3.3-70B-Instruct: add AMD FP8 variant (MI300X/MI325X/MI350X/MI355X, TP1) (#68680)

### [3b42f88](https://github.com/vllm-project/vllm/commit/3b42f8823499aff7020e804ef7b58f19d239fbbc)

- **作者**: Mikko Tukiainen
- **时间**: 2026-12-03T06:49:09Z
- **提交信息**: [ROCm][Recipe] Qwen3-235B-A22B-Instruct-2507: add AMD MXFP4 variant (MI350X/MI355X, TP1) (#68681)

### [62c5e88](https://github.com/vllm-project/vllm/commit/62c5e884da9041fbc35c95d8e5dc15fa4de43607)

- **作者**: Mikko Tukiainen
- **时间**: 2026-12-03T06:46:29Z
- **提交信息**: [ROCm][Muse Spark] Support EPLB with FP8 and BF16 experts (#63729)

Signed-off-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [acedede](https://github.com/vllm-project/vllm/commit/acededee20fca2e48d8b1451824576ac11b4917d)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-03T06:40:08Z
- **提交信息**: [MM] Support mm_device_do_normalize for EmbeddingGemma2 (#71389)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [3d7020d](https://github.com/vllm-project/vllm/commit/3d7020db2ea8e435eee38150c48bb758d9e34749)

- **作者**: Bugen Zhao
- **时间**: 2026-12-03T05:37:02Z
- **提交信息**: [CI/Build] Fix `set_dummy_context` call in `test_gpu_input_batch_v2` after #67084 and #64878 (#71473)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2bb7eba](https://github.com/vllm-project/vllm/commit/2bb7eba33984ce19999b3118142b1a32b2f2cb37)

- **作者**: sssqqeer
- **时间**: 2026-12-03T05:09:47Z
- **提交信息**: [KV Offload] Report pending work, events and stats from on_step_end (#70192)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b3a1796](https://github.com/vllm-project/vllm/commit/b3a1796a1eba6bb816ef21de2c12cbf56e260125)

- **作者**: AlexHuang
- **时间**: 2026-12-03T04:43:42Z
- **提交信息**: [Perf][KV Offload] Coalesce adjacent hit source ranges (#68845)

Signed-off-by: Alex <alex.tech.lab@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7496ed9](https://github.com/vllm-project/vllm/commit/7496ed9a4a9e680b82db099186b0e0941e9356e0)

- **作者**: Maithili Joshi
- **时间**: 2026-12-03T04:09:08Z
- **提交信息**: [Bugfix] Preserve FlexAttention block masks across compiled builds (#63985)

Signed-off-by: maithilijoshi20 <maithilij2003@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [9d7e636](https://github.com/vllm-project/vllm/commit/9d7e63660efad88dae60115a594d53fabbc69b6f)

- **作者**: Ziyang Ma
- **时间**: 2026-12-03T03:24:47Z
- **提交信息**: [XPU][UT] Skip test_basic_cumem on XPU (#70978)

Signed-off-by: RyanMa29 <ziyang.ma@intel.com>
Signed-off-by: Ziyang Ma <ziyang.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1920eae](https://github.com/vllm-project/vllm/commit/1920eae5de651c12fe6cf048077689d66c72cecb)

- **作者**: xiangdong
- **时间**: 2026-12-03T03:24:02Z
- **提交信息**: [XPU][CI]Fix (BMG) Qwen3-30B + V1 KV Connector path issue (#71451)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [03344b1](https://github.com/vllm-project/vllm/commit/03344b1b7cb1a8b6071cceab2ff195a4bbb2698b)

- **作者**: amd-weisun
- **时间**: 2026-12-03T02:54:30Z
- **提交信息**: [Bugfix][ROCm][MoRIIO] READ: fail only the requests of a failed handshake, not the decode engine (#65690)

Signed-off-by: amd-weisun <Wei.Sun@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9bb6428](https://github.com/vllm-project/vllm/commit/9bb6428ab1f42b336a0ee0f2aaf6e34b66468e8b)

- **作者**: Avshalom Manevich
- **时间**: 2026-12-03T01:53:54Z
- **提交信息**: [Perf][EC Connector] Send compact NIXL memory descriptors in transfer ACKs (#71317)

Signed-off-by: h-avsha <avshalom.manevich@hcompany.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1827e71](https://github.com/vllm-project/vllm/commit/1827e71f76f0651119184f337a1d3760a568dec2)

- **作者**: Lantao Jin
- **时间**: 2026-12-03T01:52:01Z
- **提交信息**: [Model][LoRA] Enable LoRA for Nomic BERT embedding models (#68577)

Signed-off-by: Lantao Jin <ltjin@amazon.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [618e6f0](https://github.com/vllm-project/vllm/commit/618e6f0c6d30a4cde4a253907521e5d45ab0e194)

- **作者**: lijipeng
- **时间**: 2026-12-03T01:32:40Z
- **提交信息**: [Perf][ROCm][Attention] gfx115x: 16-token tiles for wide heads in kernel_paged_attention_2d (#69521)

Signed-off-by: Jipeng Li <jipengli@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [89baea1](https://github.com/vllm-project/vllm/commit/89baea19a4eb371a65044fe3d4623d1647aff99d)

- **作者**: Tony Xie
- **时间**: 2026-12-03T01:17:02Z
- **提交信息**: [Bugfix][MRV2] Preserve MTP query lengths in idle DP batches (#64878)

Signed-off-by: xie-tj <1875169310@qq.com>
Signed-off-by: Tony Xie <1875169310@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [88ecd16](https://github.com/vllm-project/vllm/commit/88ecd16e1d1a4b543318e309cce2e2e339dfe809)

- **作者**: pkousha
- **时间**: 2026-12-03T01:13:40Z
- **提交信息**: [RL] Use shared load plans for NCCL M2N (#71384)

Signed-off-by: pkousha <pkousha@nvidia.com>
Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [93434eb](https://github.com/vllm-project/vllm/commit/93434eb7a1df334d49706c63524f63e1dd3ccfd0)

- **作者**: zofia
- **时间**: 2026-12-03T01:03:21Z
- **提交信息**: [XPU] Prefer W8A8 FP8 linear kernel on Xe3p, W8A16 elsewhere (non-block and block FP8) (#67891)

Signed-off-by: Zhu, Zufang <zufang.zhu@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [d08e273](https://github.com/vllm-project/vllm/commit/d08e2738934b1b16b101309a153b8aa896af1d0a)

- **作者**: amasin2111
- **时间**: 2026-12-03T00:58:55Z
- **提交信息**: [Bugfix] Resolve automatic NUMA binding before starting workers concurrently (#69978)

Signed-off-by: amasin2111 <amandeep.singh153045@gmail.com>

### [f5c1380](https://github.com/vllm-project/vllm/commit/f5c13803755e2baa8e27dec624aad14bf4d7c751)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-03T00:53:13Z
- **提交信息**: [CI][XPU][Test] Cap max_num_seqs for the watermarked function-calling server (#71227)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7985d31](https://github.com/vllm-project/vllm/commit/7985d3153b7f815ca7557761274d4e74c1dd70ac)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-03T00:30:07Z
- **提交信息**: [Bugfix] Keep warmup block IDs within each KV block pool (#67084)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-04
**监控日期**: 2026-12-03
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8109
- **最后更新**: 2026-12-04T10:38:27Z

## 提交统计

- **昨日提交总数**: 21
- **提交者数量**: 12
- **主要提交者**: mooncake2026, Weiming Liao, 汪志鹏

## AI分析总结

# vllm-omni 昨日提交分析（第1/1批，共21条）

## 1. 主要更新类型分布

- **功能新增**：约10条，占比最大（新模型/采样策略/前端工作流等）
- **Bug修复**：约5条（提示词崩溃、配置丢失、缓存泄漏、空间先验等）
- **CI/构建**：约4条（依赖升级、测试重排、兼容性跳过）
- **重构/回滚**：2条（移除vendored调度器、回滚NPU依赖升级）

## 2. 关键变更点与项目方向的关系

README 定位是"面向所有人的多模态模型服务：简单、快速、低成本"。本次提交围绕三条主线展开：

- **Hy-Nomas（实时视频）生态集中演进**：新增one-segment undo、归档历史采样策略、FP8 PixelUMM解码、流式demo的键鼠/触控相机控制——这是实时视频模态从模型层到前端体验的全栈推进，直接服务于"实时/低成本"目标。
- **多模态模型矩阵扩展**：新增 SAM 3D Body（3D人体估计）和 Depth Anything 3（深度/相机估计），以及 HunyuanImage 3.0 在 Ascend NPU 上的在线MoE量化——覆盖了视觉理解与生成的更多子领域，并强化NPU硬件生态。
- **工程健壮性与可维护性**：Diffusers升级至0.42.1、移除vendored FlowMatch Euler调度器（改用上游实现）、INC升级时保留派生配置字段、共享服务器测试重排。

## 3. 对项目的影响和潜在意义

- **降低维护成本**：移除vendored代码、依赖统一升级，减少与上游的漂移风险，契合"低成本"承诺。
- **生产就绪度提升**：Ming-Image畸形提示词不再crash orchestrator而是返回客户端错误；Minimax-H3释放MP4预编码阶段缓存——这类修复直接减少线上事故面。
- **基准能力**：新增 Startup Benchmarking 支持，为性能回归和容量规划提供量化抓手。
- **NPU策略反复**：mindiesd 3.3.1→3.3.3 的升级（#11612）随后被 revert（#11630），说明Ascend依赖升级仍不稳定，需关注后续替代方案。

## 4. 值得关注的技术点

- **FP8 PixelUMM 解码**：在Hy-Nomas实时视频路径上引入FP8量化推理，是"fast and cheap"目标在解码侧的关键落地。
- **在线MoE量化（Ascend）**：针对HunyuanImage 3.0的在线量化方案，体现对国产硬件大模型部署的深度适配。
- **LLM辅助开发痕迹明显**：多条提交出现 Codex/Claude 等 AI co-author，且Hy-Nomas系列由同一多人协作小组（mooncake2026、SYLAR等）持续推进，反映该项目已形成成熟的多作者+AI辅助工作流。
- **测试fixture重排与pidfd_getfd跳过**：针对CI环境差异的精细化处理，说明测试套件规模已到需要优化执行顺序的阶段。

## 5. 基于项目背景的发展影响

这批提交显示 vllm-omni 正从"能跑多模态模型"向"多模态生产服务平台"演进：一方面通过Hy-Nomas等实时视频模型和启动基准测试夯实性能与实时性底座；另一方面通过3D/深度估计等新模型拓宽"omni-modality"的边界；同时用一系列Bug修复和依赖治理提升长期可维护性。短期内最值得关注的是Hy-Nomas的持续快速迭代（单日即有4条相关提交）和NPU生态的稳定性问题，二者分别代表项目的技术纵深与硬件横向扩展两大战略方向。

## 详细提交记录

### [bb35947](https://github.com/vllm-project/vllm-omni/commit/bb35947c6c629b495ed214e26d21544eaeec2761)

- **作者**: Weiming Liao
- **时间**: 2026-12-03T23:33:27Z
- **提交信息**: Revert "[NPU] Bump mindiesd from 3.3.1 to 3.3.3 in NPU Dockerfiles" (#11630)

Signed-off-by: Weiming Liao <liaowm5@gmail.com>

### [6a1c41b](https://github.com/vllm-project/vllm-omni/commit/6a1c41bf18e8edd564116cbd0224845058dbd367)

- **作者**: Alex Brooks
- **时间**: 2026-12-03T21:40:26Z
- **提交信息**: [Feature] Support Startup Benchmarking (#11059)

Signed-off-by: Alex Brooks <albrooks@redhat.com>

### [4e007c8](https://github.com/vllm-project/vllm-omni/commit/4e007c8ad56c89291ad759754c5a011f60379c5b)

- **作者**: mooncake2026
- **时间**: 2026-12-03T18:46:11Z
- **提交信息**: [Model] Add Hy-Nomas one-segment undo for realtime video (#11468)

Signed-off-by: mooncake2026 <yue5964@gmail.com>
Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Signed-off-by: Nick Cao <ncao@redhat.com>
Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: ZongYangBigPolo <51826053+zongyangbigpolo@users.noreply.github.com>
Co-authored-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Co-authored-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [45677d9](https://github.com/vllm-project/vllm-omni/commit/45677d968df5753c95244efcbaada3c7d7acf126)

- **作者**: Nick Cao
- **时间**: 2026-12-03T18:01:21Z
- **提交信息**: [Model][Core] Remove vendored FlowMatch Euler scheduler (#8991)

Signed-off-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [70acc94](https://github.com/vllm-project/vllm-omni/commit/70acc947d68f9c043f99352c58dbdd5f6e7dbfa7)

- **作者**: Nick Cao
- **时间**: 2026-12-03T17:50:07Z
- **提交信息**: [CI/Build] Reorder shared-server tests to avoid fixture restarts (#9984)

Signed-off-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [8a9ebca](https://github.com/vllm-project/vllm-omni/commit/8a9ebcaf53554550b30774dbf90496f21fddc6e0)

- **作者**: mooncake2026
- **时间**: 2026-12-03T17:36:48Z
- **提交信息**: [Model] Add Hy-Nomas archived history sampling policies (#10317)

Signed-off-by: mooncake2026 <yue5964@gmail.com>
Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Signed-off-by: Nick Cao <ncao@redhat.com>
Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: ZongYangBigPolo <51826053+zongyangbigpolo@users.noreply.github.com>
Co-authored-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Co-authored-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [d3d8a98](https://github.com/vllm-project/vllm-omni/commit/d3d8a98ce0cf0414f2e07b09586806548ab66b5e)

- **作者**: Y. Fisher
- **时间**: 2026-12-03T16:59:14Z
- **提交信息**: [Hardware][Ascend] Add online MoE quantization for HunyuanImage 3.0 (#11496)

Signed-off-by: KexiongYu <yukexiong1@huawei.com>
Signed-off-by: fishermanykx <yukexiong1@huawei.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [e7e971c](https://github.com/vllm-project/vllm-omni/commit/e7e971cb983be20dff7f04f232c9036a3eb56384)

- **作者**: Clodagh Walsh
- **时间**: 2026-12-03T16:04:08Z
- **提交信息**: [CI] Update DiffusionWorker mock in test_diffusion_step_pipeline (#11088)

Signed-off-by: Clodagh Walsh <clodaghwalsh17@gmail.com>

### [3b0c980](https://github.com/vllm-project/vllm-omni/commit/3b0c9802ea077ef2cc47bf8d100ea856a4d4f6d5)

- **作者**: Honghan Zhu
- **时间**: 2026-12-03T15:52:27Z
- **提交信息**: [Bugfix] Preserve spatial priors for 256px GLM-Image text-to-image (#11628)

Signed-off-by: zhuhh97 <zhuhonghan@huawei.com>

### [7e33b86](https://github.com/vllm-project/vllm-omni/commit/7e33b86057c3de494c76fabc38f249844efe939b)

- **作者**: Nick Cao
- **时间**: 2026-12-03T15:19:29Z
- **提交信息**: [CI/Build] Bump Diffusers to 0.42.1 (#9938)

Signed-off-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [b9303ed](https://github.com/vllm-project/vllm-omni/commit/b9303ed9b97615dc9304bf0470a1bcff97d12db6)

- **作者**: mooncake2026
- **时间**: 2026-12-03T15:02:16Z
- **提交信息**: [Model] Add FP8 PixelUMM decoding for Hy-Nomas (#11432)

Signed-off-by: mooncake2026 <yue5964@gmail.com>
Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Co-authored-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>

### [af912e8](https://github.com/vllm-project/vllm-omni/commit/af912e83fc6f66ceb493ee1889975d3079835bd2)

- **作者**: Dong1017
- **时间**: 2026-12-03T14:42:41Z
- **提交信息**: [Bugfix][Minimax-H3] Serve Ref2VA with the LightX2V 8-step v1.2 Turbo LoRA (#11136)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [69dc175](https://github.com/vllm-project/vllm-omni/commit/69dc1756fe5a43c1d64493659517985b0ae9698f)

- **作者**: Ricardo Noriega
- **时间**: 2026-12-03T13:48:41Z
- **提交信息**: [Bugfix] Reject malformed Ming-Image prompts as a client error instead of crashing the orchestrator (#11213)

Signed-off-by: Ricardo Noriega De Soto <rnoriega@redhat.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [e9aada5](https://github.com/vllm-project/vllm-omni/commit/e9aada5432e3651eae498bb2b29978b3218827f2)

- **作者**: mooncake2026
- **时间**: 2026-12-03T12:58:35Z
- **提交信息**: [Frontend] Add Hy-Nomas keyboard and touch camera controls to the streaming demo (#11425)

Signed-off-by: mooncake2026 <yue5964@gmail.com>
Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Signed-off-by: Nick Cao <ncao@redhat.com>
Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: ZongYangBigPolo <51826053+zongyangbigpolo@users.noreply.github.com>
Co-authored-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Co-authored-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [67cf3b9](https://github.com/vllm-project/vllm-omni/commit/67cf3b9a494d7d40ab424b36f79b09d168dcc235)

- **作者**: Dong1017
- **时间**: 2026-12-03T12:05:25Z
- **提交信息**: [Bugfix][Minimax-H3] Release the stage cache at the end of the MP4 pre-encode path (#11330)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [3ec0a6f](https://github.com/vllm-project/vllm-omni/commit/3ec0a6ff812bf600c752bb3c45149e373a2da1ea)

- **作者**: 汪志鹏
- **时间**: 2026-12-03T12:00:55Z
- **提交信息**: [Model] Add SAM 3D Body 3D human body estimation (#11521)

Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [5e0062b](https://github.com/vllm-project/vllm-omni/commit/5e0062b4940959a968c3be67bb6b141579263224)

- **作者**: DarkMatter
- **时间**: 2026-12-03T10:50:53Z
- **提交信息**: [NPU] Bump mindiesd from 3.3.1 to 3.3.3 in NPU Dockerfiles (#11612)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>

### [b034a3e](https://github.com/vllm-project/vllm-omni/commit/b034a3e7573d0614420abbee8ee0e3b5baf23dcb)

- **作者**: Alicia
- **时间**: 2026-12-03T10:37:52Z
- **提交信息**: [Frontend] Add MiniMax-H3 Fun ControlNet Union workflow (WF-06) (#7507)

Signed-off-by: Alicia <115451386+congw729@users.noreply.github.com>

### [eefb7c5](https://github.com/vllm-project/vllm-omni/commit/eefb7c582be888232da1923e8312a7e4ea8caa7e)

- **作者**: Honghan Zhu
- **时间**: 2026-12-03T08:50:58Z
- **提交信息**: [Bugfix] Preserve derived vLLM config fields during INC upgrade (#10999)

Signed-off-by: zhuhh97 <zhuhonghan@huawei.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [228db6f](https://github.com/vllm-project/vllm-omni/commit/228db6fd624194ecde467f67d5958235e37db7d1)

- **作者**: 汪志鹏
- **时间**: 2026-12-03T06:40:31Z
- **提交信息**: [Model] Add Depth Anything 3 depth and camera estimation (#11519)

Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [033cb6a](https://github.com/vllm-project/vllm-omni/commit/033cb6ab931dab6642fe129f3f7757c99512fd63)

- **作者**: Nick Cao
- **时间**: 2026-12-03T05:22:34Z
- **提交信息**: [CI/Build] Skip expandable CUDA IPC without pidfd_getfd (#11565)

Signed-off-by: Nick Cao <ncao@redhat.com>
Signed-off-by: ZongYangBigPolo <51826053+zongyangbigpolo@users.noreply.github.com>
Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: ZongYangBigPolo <51826053+zongyangbigpolo@users.noreply.github.com>
Co-authored-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

---
