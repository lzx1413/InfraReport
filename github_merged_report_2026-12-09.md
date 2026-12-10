# GitHub Stars 合并报告 - 2026-12-09

**合并日期**: 2026-12-10
**监控日期**: 2026-12-09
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


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2340
- **最后更新**: 2026-12-10T02:53:06Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 4
- **主要提交者**: tianhao shen, Coach257, Wentao Xu

## AI分析总结

## 一、主要更新类型

本次批次以**功能新增**为主，辅以**依赖升级、CI 测试加固与版本发布**，整体属于模型训练能力扩展与工程稳定性维护并行的一次迭代。

## 二、关键变更点及与项目方向的关系

- **H3 音频参考训练支持**：扩展了多模态（omni）模型中音频模态的训练路径，直接呼应 VeOmni "Scaling Any Modality Model Training" 的核心目标，补齐音频参考条件训练这一能力缺口。
- **DeepSeek-V4 的 Triton indexer 训练（ROCm）**：为 AMD GPU 生态提供算子级支持，涉及 ops、model、config 多层改动，体现项目在"分布式配方库"中持续拓宽硬件后端覆盖的战略。
- **float8 权重编码对齐 vLLM fp8 方案的测试钉死**：属于文档+CI 层面的回归防护，确保量化训练产物与 vLLM 推理端数值语义一致，是训练—推理闭环的关键质量闸门。
- **transformers 从 5.16.1 升级到 5.24.1**：横跨 model、docker、docs、ci 的依赖大版本跟进，降低与上游生态脱节的风险，但需关注 API 兼容性回归。
- **v0.1.15 发布**：将上述能力固化为里程碑版本，便于用户稳定采用。

## 三、对项目的影响和潜在意义

1. **能力面扩大**：音频参考训练与 ROCm 支持使 VeOmni 覆盖更多模态组合与硬件平台，降低特定场景下的迁移成本。
2. **生态兼容性增强**：与 vLLM fp8 的对齐意味着用户可更放心地"用 VeOmni 训练、用 vLLM 部署"，缩短从实验到生产的链路。
3. **工程质量信号**：依赖升级与 CI 钉版本并行，说明团队在快速迭代的同时重视可复现性与上游同步，有利于项目长期维护。
4. **潜在风险**：transformers 大跨度升级可能引入隐蔽的数值或接口变化，后续版本需重点观察回归测试结果。

## 四、值得关注的技术点

- **Triton 在 ROCm 上的移植与性能调优**：Triton 编译后端在 AMD 设备上的成熟度仍是热点，此处的 indexer 实现值得代码级审阅。
- **fp8 训练与 vLLM 推理的数值对齐策略**：如何在 CI 中"钉住"编码方案，是量化训练领域的可复用工程实践。
- **音频参考训练的条件注入机制**：与现有视觉/文本参考训练是否共享统一的 recipe 抽象，关系到项目"model-centric recipe zoo"的架构一致性。
- **多模块协同的依赖升级模式**：docker、ci、docs 同步更新的做法可作为大型多模态仓库的升级范式参考。

## 五、结合项目背景对发展的影响

VeOmni 的定位是以模型为中心的分布式训练配方库，横向扩展模态、纵向扩展硬件后端是其两大主轴。本批提交恰好在这两条主轴上同时推进——音频模态与 ROCm 后端分别扩展了"any modality"与跨平台能力，而 fp8 对齐与依赖升级则夯实了"训练到部署"的工程地基，配合 v0.1.15 发布，标志着项目正从能力铺陈阶段走向可生产、可复现的稳定交付阶段，为其论文与文档体系所承诺的愿景提供了实质性的代码支撑。

## 详细提交记录

### [f120671](https://github.com/ByteDance-Seed/VeOmni/commit/f1206712611702a3cf9b1a8baaa28e45db806bf6)

- **作者**: murphyy
- **时间**: 2026-12-09T09:52:18Z
- **提交信息**: [model] feat: support H3 prepared audio reference training (#1304)

### [252e6cf](https://github.com/ByteDance-Seed/VeOmni/commit/252e6cf865137734b0f58f1988c5b1c54a0baf04)

- **作者**: Wentao Xu
- **时间**: 2026-12-09T08:13:50Z
- **提交信息**: [docs, ci] test: pin float8 weight codes against vLLM fp8 schemes (#1543)

Co-authored-by: Wentao Xu <243517329+WentaoXu03@users.noreply.github.com>

### [30bfe37](https://github.com/ByteDance-Seed/VeOmni/commit/30bfe37592c723e00eb1a2dbc2c11d7539f1b61c)

- **作者**: tianhao shen
- **时间**: 2026-12-09T07:58:45Z
- **提交信息**: [ops, model, config] feat: add Triton indexer training for DeepSeek-V4 on ROCm (#1442)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [7af4901](https://github.com/ByteDance-Seed/VeOmni/commit/7af4901c6df844977d8a9e171ab8562dfe2fd9df)

- **作者**: Coach257
- **时间**: 2026-12-09T04:41:04Z
- **提交信息**: [model, omni, docker, docs, ci] chore: upgrade transformers pin from 5.16.1 to 5.24.1 (#1544)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [202fcf3](https://github.com/ByteDance-Seed/VeOmni/commit/202fcf33497dbafe58b01e4022d7cd75836d1a90)

- **作者**: Coach257
- **时间**: 2026-12-09T04:06:38Z
- **提交信息**: [release] chore: release v0.1.15 (#1573)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3070
- **最后更新**: 2026-12-10T09:27:05Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 1
- **主要提交者**: Bilang ZHANG

## AI分析总结

## LightX2V 昨日提交分析

### 1. 主要更新类型

本次提交以**功能新增**和**性能优化**为主。其中 `9a07ce3` 属于功能新增——支持加载官方 SenseNova-Realita 模型权重；`c5759be` 属于性能优化——针对 MiniMax-H3 模型的序列并行（SP）DiT 架构与流式 VAE 输出进行改进。

---

### 2. 关键变更点及与项目方向的关系

- **SenseNova-Realita 权重加载**：LightX2V 作为轻量级视频生成框架，持续扩展对第三方/官方模型的兼容性。此次新增对 SenseNova-Realita 官方权重的加载支持，表明项目在积极扩大模型生态覆盖范围，使用户能更便捷地接入最新的视频生成模型，符合项目"轻量、通用、易用"的定位。

- **MiniMax-H3 SP DiT 与流式 VAE 优化**：该提交聚焦于 MiniMax-H3 模型的推理效率。SP（序列并行）DiT 的优化意味着在多卡/分布式场景下能更高效地进行扩散推理；流式 VAE 输出则能降低生成视频时的显存峰值和延迟，提升用户体验。这与项目 README 中强调的 Docker 部署、高效推理等核心目标高度一致。

---

### 3. 对项目的影响和潜在意义

- **扩大模型支持矩阵**：SenseNova-Realita 的接入进一步巩固了 LightX2V 作为多模型视频生成加速框架的地位，降低用户切换不同模型的成本。
- **提升推理性能与稳定性**：MiniMax-H3 的 SP 和流式 VAE 优化将直接改善大规模视频生成任务的吞吐量和资源利用率，对生产环境部署尤为重要。
- **社区活跃度信号**：#1795、#1796 两个 PR 编号显示社区贡献活跃，项目迭代节奏快。

---

### 4. 值得关注的技术点

- **序列并行（SP）DiT 优化**：这是当前视频生成大模型的热门技术方向，如何平衡并行效率与生成质量值得深入跟踪。
- **流式 VAE 输出**：采用流式方式逐步输出 VAE 解码结果，可实现边生成边显示，是面向实时/低延迟场景的关键优化。
- **官方权重直连加载**：表明框架与上游模型团队存在协同，权重格式兼容性值得关注。

---

### 5. 对项目发展的影响

结合 README 所描述的 LightX2V 定位（轻量、高效的视频生成推理框架），这两项提交分别从**生态扩展**和**性能深化**两个维度推动了项目发展：前者降低了新模型接入门槛，后者强化了已有模型的推理效率，共同支撑了项目"让视频生成更快、更轻、更易用"的长期目标。

## 详细提交记录

### [9a07ce3](https://github.com/ModelTC/LightX2V/commit/9a07ce37b37f89db48c834b99622ed7aa9541fd6)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-09T14:16:22Z
- **提交信息**: feat: load official SenseNova-Realita weights (#1796)

### [c5759be](https://github.com/ModelTC/LightX2V/commit/c5759bed641e326fe6c7eea6714e2dd36612aafc)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-09T11:50:28Z
- **提交信息**: minimax-h3：optimize sp DiT and stream VAE output (#1795)

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2360
- **最后更新**: 2026-12-09T11:02:26Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7088
- **最后更新**: 2026-12-10T09:31:35Z

## 提交统计

- **昨日提交总数**: 29
- **提交者数量**: 16
- **主要提交者**: ameynaik-hub, Eureka Zhang, Feanor

## AI分析总结

# FlashInfer 昨日提交分析总结

## 一、主要更新类型

29 个提交以**性能优化**和**Bug 修复**为双主线，辅以功能扩展、测试/CI 加固与版本发布。性能优化涵盖 KDA 主机侧提示、MoE 主机开销与编译数削减、MoE W4A16 CUDA graph 默认、GDP prefill 自动路由、TRTLLM decode 计数器复用、MLA Blackwell FP8 CLC 持久生产者及 MLA BF16 direct-output 内核；Bug 修复涉及 trtllm-gen 张量连续性校验、bmm_fp8 scale 契约、KDA 64 位地址溢出、MoE 越界、量化 warp-shuffle 掩码、split-KV workspace 越界写及 Windows 平台加载问题；此外还有 QSA SM12x 支持、PrimTS 工作区统一、v0.7.8 版本发布与多项测试改进。

## 二、关键变更与项目方向

- **端到端服务开销治理**：`recurrent_kda` 新增 `cu_seqlens_host` 主机端提示，跳过每次调用的 DtoH 同步；GDP prefill 在 SM100/SM103 自动路由 Cake 后端，stall 从 2.4ms 降至 160µs；MoE 批不变后端削减主机时间与编译数且位级一致；W4A16 autotuning 默认走 CUDA graph，快 2.42 倍。这标志着优化视野从设备端内核延伸到主机端墙钟时间与 Python 分发。
- **Blackwell 新硬件深度压榨**：TRTLLM decode 计数器缓存到调用方工作区，B300 上 GPU 活动减约 13%、CPU 开销降 15–20%；MLA FP8 CLC 持久生产者部分形状提速至 1.8 倍；MLA BF16 one-split direct-output 内核省去 partial buffer 与 reducer launch，B200 geomean 加速 1.393x、GB300 上 1.347x；QSA 稀疏分页注意力在 SM120/SM121 默认开启，扩大消费级 Blackwell 覆盖。
- **正确性与内存安全加固**：trtllm-gen 非连续张量经裸指针传入导致 55–97% 静默错误，现默认连续分配并抛 `ValueError`；KDA int32 地址溢出按需编译 64 位路径；bmm_fp8 三层强制标量 scale 契约；MoE pre-quant int64 offset 越界修复；FP4/MXFP8 量化 warp-shuffle 掩码收缩到同 scale 组，消除未定义行为；split-KV workspace 不足时改为启动前抛 `RuntimeError`。
- **架构与生态改进**：PrimTS 统一工作区与标量 `plan()` 解决 CUDA Graph 捕获生命周期冲突；MoELayer tuner 类级默认值修复手工构建崩溃；Windows `ctypes.CDLL` 加载修复；版本 0.7.8 发布并附 API 变更审查清单。

## 三、CI 与测试基建

测试隔离标记收窄使最慢 B200 分片减少 26–32 分钟 GPU 空闲；分布式测试补全声明式 `gpu_resources` 调度；Docker Hub 认证化拉取解决 IP 限流导致的 release 连续失败；另有 FP8 舍入容差、超时保护与 SM120 前置守卫，显著降低 CI 假阳性。

## 四、值得关注的技术点

- **显式契约换零同步**：主机端提示值受信任、不传时行为不变，向后兼容优雅。
- **位级一致的性能优化**：仅改启动参数与缓存策略，输出与 main 完全一致，降低合入风险。
- **防御式校验哲学**：宁抛 `ValueError` 也不让非法布局进入裸指针内核；32 位索引溢出防护、warp-shuffle 掩码收缩均为 CUDA 内核开发的经典范例。
- **严谨基准规范**：交错轮次、中位数、配对比率，工程成熟度高。

## 五、整体影响

这批变更强化了 FlashInfer 三条并行主线：持续压榨 B300/GB300/SM12x 性能上限、以严格校验消除静默正确性风险、为 vLLM 等服务框架提供稳定的工作区与图捕获抽象。从快速迭代走向稳定交付的态势明显，整体巩固了其作为生产级 NVIDIA 推理生态核心库的地位，为在 Blackwell/Rubin 新架构上的持续领先奠定基础。

## 详细提交记录

### [dccd63e](https://github.com/flashinfer-ai/flashinfer/commit/dccd63e1f6e0b2b544584a6fa8dc527bc95e29b3)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-09T23:49:11Z
- **提交信息**: feat(kda): accept a host copy of cu_seqlens to skip the per-call device read (#8842)

<!-- .github/pull_request_template.md -->

## 📌 Description

`recurrent_kda` gains a keyword-only `cu_seqlens_host` (a 1-D CPU tensor
or a sequence of ints with the same values as `cu_seqlens`). The packed
KDA prefill routes that schedule on the host (small-BH, Cake, CuTe DSL
decomposed, persistent, TIRx, PTX) read `cu_seqlens` back from the
device on every call, which synchronizes the stream so the call waits
for all queued GPU work, and the result cannot be cached for inference
tensors. Serving stacks such as vLLM already hold the batch offsets on
the host, so they can pass them and skip the read. The values are
trusted, not compared with the device tensor, and a length mismatch
raises `ValueError`. Without the hint, behaviour is unchanged.

Also fixed: on the explicit `backend="cute-dsl"` route, an int32
`cu_seqlens` was cast to a fresh int64 tensor on every call, which
defeated the contents memo, so even a versioned int32 tensor paid one
DtoH per call. The cast tensor now takes its contents from its source on
demand.

Measured on GB300 (SM103, Grace), host wall per call after draining the
GPU / call wall with about 2 ms of GPU work queued ahead ("stall"),
H=32, one 16384-token sequence, inference `cu_seqlens`:

| route | base host / stall µs | with hint host / stall µs | DtoH per
call |
|---|---|---|---|
| auto (small-BH / Cake) | 187-193 / 2423-2427 | 173-178 / 158-164 | 1 →
0 |
| cute-dsl | 286-309 / 2598-2606 | 238-243 / 220-226 | 1 → 0 |
| cake | 316-336 / 2716-2736 | 310-314 / 292-294 | 1 → 0 |

The stall column is the cost a serve pays when the CPU runs ahead of the
GPU; the sync waits for the whole backlog. Versioned int32 `cu_seqlens`
on cute-dsl now shows 0 DtoH (226-228 µs vs 226-262 µs, stall 201-209 vs
2555-2575 µs). Without the hint, the other routes are within run-to-run
noise of base (about ±15 µs on Grace), and cute-dsl with an inference
tensor is faster than base (246-253 vs 286-309 µs).

## 🔍 Related Issues

Closes #7903 for the per-call host read. Launch overhead (the 140-310 µs
host floor per call on Grace) stays with #2717; the dynamic-capacity
`RecurrentKDAPrefillWrapper` stays with #5069.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [ ] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: n/a

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/kda/test_kda_prefill_inference_metadata.py
tests/kda/test_recurrent_kda_prefill.py`

## Reviewer Notes

Verified on GB300 (SM103): `tests/kda/test_recurrent_kda_prefill.py -k
'not sm120'` 325 passed;
`tests/kda/test_kda_prefill_inference_metadata.py` covers every route
with the hint under `torch.cuda.set_sync_debug_mode("error")` and
bit-equal output against the no-hint call.

Not verified or not covered:
- vLLM end to end: not run. The change only helps once the caller passes
`cu_seqlens_host`; in the vLLM checkout I read, the GDN attention
metadata builder computes a CPU copy of the non-spec offsets but does
not put it in the metadata, so vLLM needs a small plumbing change.
- TIRx: the test skips here (no TIRx in the CI image), so the hint on
that route is untested.
- PTX: the hint removes the offsets read, but that route still syncs
once per call to range-check `initial_state`; its test checks bit-equal
output only. Separate from this change.
- SM120 and cuDNN routes are untouched; the hint is ignored there.
- An int64 offsets tensor refilled in place under `torch.inference_mode`
is still memoized by identity on the cute-dsl decomposed and engine
routes (base behaviour, reproduced on GB300 with silently wrong output).
Passing `cu_seqlens_host` avoids it. Re-reading inference tensors would
add a sync to the engine route, so this PR does not change it;
documented in `docs/api/kda.rst`.
- Hot path without the hint: each call pays a decorator and one
contextvar read per site. On GB300 the no-hint rows are inside
run-to-run noise on every route except cute-dsl (faster than base); the
8x512 engine route read +11-16 µs in one run and -12 to +5 µs in
another, so a small cost there is not excluded.
- Measured on one GB300 node with CUPTI device time; B200/B300 numbers
were collected earlier as sibling data only.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Packed-prefill calls can accept host-side sequence offsets on
supported execution paths, avoiding device-to-host offset reads. Host
offsets must match the device offsets; their values are trusted rather
than checked, and some execution paths ignore the hint.
* **Bug Fixes**
* Improved handling of packed-sequence offsets when inference-mode
buffers are refilled in place. Some memoized execution paths may still
reuse stale offsets if an inference-mode tensor is changed in place.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [e190fe8](https://github.com/flashinfer-ai/flashinfer/commit/e190fe8b9526f59d0a2bba65c6f5231cfb19fbcf)

- **作者**: Mingyang Wang
- **时间**: 2026-12-09T23:30:53Z
- **提交信息**: Add saltyminty as a fallback code owner (#10647)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add `@saltyminty` to the existing `*` fallback rule in
`.github/CODEOWNERS`. Files covered only by that rule can request review
from saltyminty. All existing owners and later specific rules keep their
current order and precedence.

## 🔍 Related Issues

Follow-up to https://github.com/flashinfer-ai/flashinfer/pull/8856.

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

Changed-file check passed: `pre-commit run --files .github/CODEOWNERS`.
The all-files check was not run.

## 🧪 Tests

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: CODEOWNERS metadata only; no runtime code changes.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): none (CODEOWNERS-only change)

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: none
- CUDA Toolkit: none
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

Validation: exact one-line delta, static last-match ownership comparison
for every tracked path, changed-file pre-commit, and `git diff --check`
passed. No GPU or runtime tests are needed for this metadata-only
change. No new repository tests were added. Live reviewer assignment and
GitHub permissions were not exercised.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
  * Updated repository ownership assignments. No user-facing changes.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [32e882c](https://github.com/flashinfer-ai/flashinfer/commit/32e882c85cfe4ea71244ce38a3b2bcdade1aeec4)

- **作者**: Jonathan Dierksen
- **时间**: 2026-12-09T22:36:15Z
- **提交信息**: ci(release): authenticate Docker Hub pulls in JIT cache provider builds (#10346)

<!-- .github/pull_request_template.md -->

## 📌 Description

Log in to Docker Hub before the JIT cache provider build in
`release-build.yml`, so the `pytorch/manylinux*-builder` image pull is
authenticated.

**Incident.** On #10244, [Release run
47003774478](https://github.com/flashinfer-ai/flashinfer/actions/runs/47003774478),
one non-ephemeral arm64 runner
(`flashinfer-cpu-arm64-od-i-0358659618dd8ef1b`) got `403 Forbidden` from
`registry-1.docker.io` for `pytorch/manylinuxaarch64-builder:cuda13.x`.
It failed 5 provider jobs in a row, each within about a minute, while
other arm64 runners pulled the same image fine.
`build_flashinfer_jit_cache_artifact.sh` already retries `docker pull` 4
times, but retries can't get past a block on the runner's IP.

**Why this fixes it.** Each CPU on-demand runner has its own public IP,
and Docker Hub throttles or blocks anonymous pulls per IP. Authenticated
pulls are counted per account, so a single runner's IP reputation no
longer decides whether the pull works.

**Changes**
- `release-build.yml`: declare an optional `DOCKERHUB_TOKEN` under
`on.workflow_call.secrets`. Add a `docker/login-action@v3` step to
`build-flashinfer-jit-cache-provider`, before the build step. The
username is `flashinfer`, the same as in `release-ci-docker.yml`.
- The callers (`release.yml`, `nightly-release-dispatch.yml`) are
**not** changed here. They call `release-build.yml@main`, and GitHub
rejects a call that passes a secret the callee on `main` doesn't declare
yet (`startup_failure`). Once this lands, a follow-up PR will pass
`DOCKERHUB_TOKEN` from both callers, the way they already pass
`SCCACHE_AWS_*`. Until then the login step is skipped, so behavior is
unchanged.

**Secret guard.** The token is copied into a job-level `env`, and the
step runs `if: env.DOCKERHUB_TOKEN != ''`. When no secret is available
(fork PRs, or callers that don't pass it yet), the login is skipped and
the pull stays anonymous, as it is today. The step also sets
`continue-on-error: true`, so a failed login (Docker Hub outage, expired
token) falls back to the anonymous pull instead of failing the job. The
build script passes an explicit `-e` allowlist to `docker run`, so the
token isn't forwarded into the builder container.

**Scope notes**
- `build-flashinfer-jit-cache-shim` and
`validate-flashinfer-jit-cache-providers` also run on these runners, but
they use the runner's own Python and pull no image, so they don't get
the login. No other job in this file pulls a builder image.
- Out of scope for later: an ECR pull-through cache, ephemeral CPU
runners, and a registry health check before the job.

## 🔍 Related Issues

Release failures on #10244 (run 47003774478).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Ran `pre-commit run --files` on the
changed workflow; all passed.)

## 🧪 Tests

- [ ] Tests have been added or updated as needed. (Workflow-only
change.)
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/infra`

Local validation:
- `actionlint` on the changed workflow reports no new findings. Its
output matches `HEAD` exactly: the custom runner labels, existing
shellcheck notes, and `concurrency.queue` are all pre-existing.
- `pytest tests/cpu/infra` (workflow/release tests, no GPU): 128 passed.
2 failures in `test_pr_test_workflows.py::test_summary_*` also fail on
`HEAD` without this change and are unrelated.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: any
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## Reviewer Notes

- Before the follow-up, please confirm the `DOCKERHUB_TOKEN` org secret
is available to `release.yml` and `nightly-release-dispatch.yml` runs.
- This PR was prepared with AI assistance (Claude Code) and reviewed by
the author.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d6664da](https://github.com/flashinfer-ai/flashinfer/commit/d6664da2e3ec7d14c18ba07e94719740c2b6a1f2)

- **作者**: Jonathan Dierksen
- **时间**: 2026-12-09T22:35:00Z
- **提交信息**: test: narrow MoE/GEMM isolation markers so shard tails keep GPUs busy (#10629)

<!-- .github/pull_request_template.md -->

## 📌 Description

At the end of a test shard, most of a node's GPUs often sit idle waiting
for one file. This PR changes the isolation markers on three test files
to fix the two largest causes.

**1. `tests/moe/test_trtllm_gen_fused_moe.py`: drop `host_memory_heavy`,
keep `long_running`.**
The runner lets one `host_memory_heavy` file run at a time per node.
This file runs for 1.5–2.5 h but peaks at only 11.6–17.7 GiB of host
memory on B200, GB200 and GB300. While it held the slot, the other
host-heavy files (`test_unified_moe_fuzz`, `test_unified_moe_cutlass`,
`test_attention_sink`, `test_batch_attention`) queued behind it, or it
queued behind them. Once ordinary work ran out, the other GPUs waited.
On the slowest B200 shards of recent internal nightlies, 7 of 8 GPUs
were idle for 26–32 min.

**2. `tests/gemm/test_groupwise_scaled_gemm_fp8.py` and
`tests/moe/test_trtllm_cutlass_fused_moe.py`: `node_exclusive` →
`host_memory_heavy`** (plus `gpu_exclusive` for the GEMM file, which
peaks at about 145 GiB of GPU memory).
Both are single-GPU files. They were `node_exclusive` because of their
cold-compile host memory (124–210 GiB, 286 GiB on VR200). That runs them
one at a time after the parallel phase with every other GPU idle, 2–9
min per B200 shard. `test_unified_moe_cutlass.py` (up to 187 GiB) and
`test_unified_moe_fuzz.py` (up to 314 GiB on H100) already run in the
parallel phase as `host_memory_heavy`, so these two now follow the same
rule. Their `gpu_resources(count=2)` cases still run after the parallel
phase. The unused fallback list in `scripts/infra/test_utils.sh` drops
the two files to match.

The two changes depend on each other. Without change 1, the two files
from change 2 would join the queue behind
`test_trtllm_gen_fused_moe.py`.

### Expected effect

I replayed the measured unit durations of 18 B200 shard jobs from three
internal nightlies (2026-12-07 to 12-09) under the runner's dispatch
rules: long queue first, one host-heavy unit at a time, node-exclusive
work afterwards. For the two jobs with the worst tails, the replay
reproduces the actual parallel-phase length exactly (167.9 and 149.0
min).

| B200, GPU-hours of allocation per nightly (6 jobs) | 12-07 | 12-08 |
12-09 |
|---|---|---|---|
| Change 1 alone | −4.1 | −1.6 | −3.7 |
| Changes 1 + 2 (this PR) | −8.0 | −5.7 | −6.9 |
| Change 2 without change 1 | −1.7 (4 jobs 6–9 min slower) | −3.4 | −3.0
|

Seven GB200/GB300 jobs I sampled save about 1.75 GPU-hours more in
total. These are estimates from a replay, not a measured run.

Memory: the B200 node has 2,015 GiB and peaked at 234 GiB in the run
with the worst tail. The two moved files still never overlap another
host-heavy file.

## 🔍 Related Issues

Follows #6438, which introduced `host_memory_heavy` and `gpu_exclusive`.
The `host_memory_heavy` marker on `test_trtllm_gen_fused_moe.py` came in
with #6832.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

Changed-file hooks passed, including at commit time. `pre-commit run
--all-files` was not run.

## 🧪 Tests

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_trtllm_gen_fused_moe.py
tests/moe/test_trtllm_cutlass_fused_moe.py
tests/gemm/test_groupwise_scaled_gemm_fp8.py`

Validation so far:
- `scripts/infra/find_marked_tests.py` reports the new markers for the
three files.
- The scheduling, planner, marker-migration and GPU-resource-declaration
suites in `tests/infra/test_sharding` pass (53 tests).
- The full `tests/infra/test_sharding` suite was run only on macOS. Its
failures there are the same Linux-only ones (`/proc`, process
permissions) as on `main`.
- No GPU run yet. The real check is a nightly-sized B200 run of the
native runner:
  - no long `RESOURCE WAIT` lines;
  - the two moved files run with `node_exclusive=false`;
  - a node-exclusive phase under a minute on single-GPU lanes;
- host memory well under the node total, and no OOM-killed batches on
GB200, GB300, H100 or VR200.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: any; the scheduling effect shows up on multi-GPU
nodes (B200 8-GPU, GB200/GB300 4-GPU)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## Reviewer Notes

The only test behavior that changes is scheduling: which files may run
at the same time. Test code is unchanged.

Possible follow-ups, not in this PR:
- Size the host-memory slot in GiB against the node's memory, which
would also protect lanes with little RAM.
- Split very long files into several units.
- Keep the shard split from placing every host-heavy file on the same
shard.

AI assistance: Claude Code did the log analysis, the replay and this
change, and I reviewed them.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
* Updated test scheduling classifications for several GPU tests,
including host- and GPU-resource usage.
* Removed the host-memory-heavy classification from one long-running
test file.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [86f58d8](https://github.com/flashinfer-ai/flashinfer/commit/86f58d8199008097bb828f88389b9dc16ff92c06)

- **作者**: Kaixi
- **时间**: 2026-12-09T21:57:15Z
- **提交信息**: fix(moe): default W4A16 SwapAB CuTe-DSL cold-L2 autotuning to CUDA graph replay (#10607)

<!-- .github/pull_request_template.md -->

## 📌 Description

Follow-up to #10304 addressing the W4A16 gap raised in [comment review
on
#10304](https://github.com/flashinfer-ai/flashinfer/pull/10304#issuecomment-7528018141).

Extend `CuteDslFusedMoEW4A16Runner` with `use_cuda_graph: Optional[bool]
= None` (resolving `None` to `bool(swap_ab)`), wire
`use_cuda_graph=autotune_use_cuda_graph or swap_ab` on the
`quant_mode="w4a16"` branch of `cute_dsl_fused_moe`, and align runner
hashing and cache keys with `CuteDslFusedMoERunner`.

### Motivation & Standalone GB300 Verification

`CuteDslFusedMoEW4A16Runner` executes the same Python + CuTe-DSL launch
sequence (`allocate_moe_sort_buffers`, `moe_sort`, two grouped GEMM
launches with `make_ptr` setup, and finalize/unpermute) under
`use_cold_l2_cache=True`. In pure standalone FlashInfer on a single
GB300 (SM103, `E=288` with `36` local experts, `top_k=8`, `H=4096`,
`inter=2048`, `use_fused_finalize=False`), `10x` eager host-enqueue time
already consumes **`79–81%`** of the `5.0 ms` `delay_kernel(5000)`
budget (spiking to `91%`):

| `m` | `route_tile=16` `10x` Eager Host Enqueue (median / min–max) |
`route_tile=128` `10x` Eager Host Enqueue (median / min–max) |
|---|---|---|
| `32` | `4.035 ms` (`3.995–4.561 ms`) | `3.960 ms` (`3.944–4.470 ms`) |
| `64` | `4.027 ms` (`3.783–4.150 ms`) | `3.938 ms` (`3.860–4.145 ms`) |
| `128` | `4.052 ms` (`3.983–4.425 ms`) | `3.848 ms` (`3.762–3.926 ms`)
|

Under serving-framework overhead this hits the same `5.0 ms` eager
host-enqueue cliff as `CuteDslFusedMoERunner`. Post-JIT cold-L2
autotuning across 7 profiles at `m=64` on GB300:

- Eager (`use_cuda_graph=False`): `2.08 s` (`3.37 profile/s`)
- CUDA-graph replay (`use_cuda_graph=True`): **`0.86 s`** (`8.34
profile/s`, **`2.42x` faster**)

In addition, passing explicit `autotune_use_cuda_graph=True` to
`cute_dsl_fused_moe(..., quant_mode="w4a16")` was previously ignored; it
is now honored for both `swap_ab=False` and `swap_ab=True`.

### Changes

- `flashinfer/fused_moe/cute_dsl/tuner.py`: Add `use_cuda_graph:
Optional[bool] = None` to `CuteDslFusedMoEW4A16Runner.__init__`
(appended after `swap_ab` for positional-arg compatibility), resolve
`None` to `bool(swap_ab)`, pass `use_cuda_graph=self.use_cuda_graph`
into `self.tuning_config`, include `self.use_cuda_graph` in `__hash__`,
and append `"cuda_graph"` in `get_cache_key_extras` when enabled
(leaving `swap_ab=False, use_cuda_graph=False` cache keys unchanged).
- `flashinfer/fused_moe/cute_dsl/fused_moe.py`: Pass
`use_cuda_graph=autotune_use_cuda_graph or swap_ab` when constructing
`CuteDslFusedMoEW4A16Runner` in `cute_dsl_fused_moe`.
(`CuteDslMoEWrapper` and unified `CuteDslRunner` already omit
`use_cuda_graph` and pick up the `bool(swap_ab)` default automatically.)
- `tests/moe/test_cute_dsl_fused_moe.py`:
- Parametrize `test_swap_ab_defaults_to_cuda_graph_cold_l2_autotuning`
over both `CuteDslFusedMoERunner` and `CuteDslFusedMoEW4A16Runner`.
- Add `test_w4a16_cuda_graph_autotune_forwarding` covering
`cute_dsl_fused_moe` forwarding and `CuteDslMoEWrapper` resolution.
- Add `TestCuteDslMoEWrapper.test_wrapper_swap_ab_with_autotune` (`w4a4`
and `w4a16`) giving end-to-end GPU CUDA-graph autotuning coverage on the
wrapper route.

## 🔍 Related Issues

- Follow-up to #10304

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] Verified syntax (`python3 -m py_compile`), linting (`ruff==0.12.8
check`), formatting (`ruff==0.12.8 format --check`), and whitespace
(`git diff --check`) on all modified files.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All targeted tests pass on GB300 (SM103):
  - `tests/moe/test_cute_dsl_moe_cache_key.py`: 2 passed
- `tests/moe/test_cute_dsl_fused_moe.py`
(`test_swap_ab_defaults_to_cuda_graph_cold_l2_autotuning`,
`test_w4a16_cuda_graph_autotune_forwarding`,
`test_selected_tactic_memset_stream_contract`, `test_with_autotune`,
`test_wrapper_swap_ab_with_autotune`): 20 passed
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/moe/test_cute_dsl_fused_moe.py
tests/moe/test_cute_dsl_moe_cache_key.py
tests/cpu/autotuner/test_autotuner_configs.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 and SM103
- CUDA Toolkit: 12.9+
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl` (CuTe DSL)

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

- `launch_w4a16_moe` is already CUDA-graph capture-safe:
dynamic-scheduler counters come from `_CaptureCounterPool` (pre-zeroed
outside capture during warmup, claimed exclusively per capture), and
workspace scratch tensors are allocated per invocation from PyTorch's
private graph pool.
- Persisted cache keys for `swap_ab=False, use_cuda_graph=False` remain
identical; `swap_ab=True` (and explicit `use_cuda_graph=True`) append
`"cuda_graph"` to `get_cache_key_extras`, keeping graph-timed and
eager-timed entries separate just like `CuteDslFusedMoERunner`.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* W4A16 autotuning now uses CUDA Graph replay when explicitly enabled or
when `swap_ab` is active. When neither applies, tuning continues to use
eager profiling.
* CUDA Graph tuning settings are now accounted for in tuning-cache keys,
helping keep cached results aligned with the selected configuration.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [5d59eaf](https://github.com/flashinfer-ai/flashinfer/commit/5d59eaf23af8d19725ae28e0aa7b8326811693cd)

- **作者**: eigen
- **时间**: 2026-12-09T21:10:06Z
- **提交信息**: feat(cake_gdp): route qualified SM100 and SM103 GDP prefill calls to Cake under backend="auto" (#10619)

## Description

Enable automatic Cake selection under `chunk_gated_delta_product(...,
backend="auto")` on SM100 (B200 / GB200) and SM103 (B300 / GB300) when
`cu_seqlens_cpu` is provided and the call matches Cake's qualified
Blackwell contract:

- **Compute capability**: SM100 `(10, 0)` or SM103 `(10, 3)` with an
exported prefill route and state form.
- **Shape & dtype**: `num_householder == 3`, BF16 `q` / `k` / `v` /
`output`, `K = 128`, `V = 64`, equal Q / K / V head counts (`H >= 1`),
not both `g` and `beta` omitted on a non-empty batch, `g` in FP32 / BF16
/ FP16, `beta` in FP32 / BF16.
- **State & normalization**: Dense FP32 / BF16 states or `state_indices`
FP32 / BF16 pools (in-place identical view or disjoint, aligned with
dense inner rows), with or without `use_qk_l2norm_in_kernel`.
- **Fallback boundaries**: Calls omitting `cu_seqlens_cpu` remain on
cuDNN so `backend="auto"` never issues a hidden device-to-host
synchronization and keeps eager warm-up and CUDA graph capture on the
same backend. Dense BF16 `initial_state` with `output_final_state=True`
and `output_state=None` stays on cuDNN to preserve its BF16 return
dtype. `output_state_indices` and `rand_seed` remain `backend="cake"`
only.

### Performance (`backend="auto"` vs `backend="cudnn"`)

Measured via A/B/A/B interleaved CUDA graph replay (cold L2 flush,
median of 30 timed iterations after 10 warmups, PyTorch 2.14.1+cu130,
cuDNN 9.24.0 / cuDNN Frontend 1.34.0) across representative shapes
(`A_H80_L8192_d{0,15}`, `A_H40_L4096_d32`, `A_H20_L16384_d1`,
`A_H20_L1024_d1`, `A_H10_L32768_d0`, `A_H24_L4096_d8`, `C_H80`):

| GPU (arch) | Mode | Min (`cudnn/auto`) | Geomean (`cudnn/auto`) | Max
(`cudnn/auto`) | Losses |
| --- | --- | --- | --- | --- | --- |
| NVIDIA B200 (`sm_100a`) | `state_indices` FP32 pool | 1.217x (1682.1
vs 1382.6 us) | **2.034x** | 3.624x (311.3 vs 85.9 us) | 0/8 |
| NVIDIA B200 (`sm_100a`) | `state_indices` BF16 pool | 1.242x (1695.2
vs 1364.4 us) | **2.041x** | 3.624x (311.3 vs 85.9 us) | 0/8 |
| NVIDIA B200 (`sm_100a`) | Dense FP32 + `use_qk_l2norm_in_kernel=True`
| 1.143x (2479.8 vs 2170.3 us) | **1.596x** | 2.945x (349.6 vs 118.7 us)
| 0/8 |
| NVIDIA B200 (`sm_100a`) | FP32 pool + `use_qk_l2norm_in_kernel=True` |
1.125x (2460.2 vs 2187.4 us) | **1.727x** | 2.926x (344.4 vs 117.7 us) |
0/8 |
| NVIDIA GB300 (`sm_103a`) | `state_indices` FP32 pool | 1.156x (1409.9
vs 1220.1 us) | **2.032x** | 3.770x (295.3 vs 78.3 us) | 0/8 |
| NVIDIA GB300 (`sm_103a`) | `state_indices` BF16 pool | 1.193x (1433.1
vs 1201.7 us) | **2.067x** | 3.847x (293.5 vs 76.3 us) | 0/8 |
| NVIDIA GB300 (`sm_103a`) | Dense FP32 + `use_qk_l2norm_in_kernel=True`
| 1.095x (2148.2 vs 1962.3 us) | **1.592x** | 3.104x (332.3 vs 107.1 us)
| 0/8 |
| NVIDIA GB300 (`sm_103a`) | FP32 pool + `use_qk_l2norm_in_kernel=True`
| 1.085x (2145.8 vs 1977.0 us) | **1.730x** | 3.042x (325.5 vs 107.0 us)
| 0/8 |

On dense FP32 pre-normalized prefill (`union+extras`, 187 workloads
across 5 gate profiles, #10547), Cake achieves 0/187 losses on both B200
(min 1.014x) and GB300 (min 1.009x) against cuDNN 9.24.0 and 9.28.1.

## Tests

- CPU routing matrix & GDP CPU suites: `pytest
tests/cpu/gdp/test_cake_gdp_prefill_auto_route.py
tests/cpu/gdp/test_cake_gdp_package_data.py
tests/cpu/gdp/test_cake_gdp_prefill_bw_plan.py
tests/cpu/gdp/test_cake_gdp_zx_route.py
tests/cpu/trace/test_linear_attention_pool_reference.py` (659 passed).
- SM90 (H100): `pytest tests/cpu/gdp/test_cake_gdp_prefill_auto_route.py
tests/gdp/test_cake_gdp_prefill_api.py` (165 passed).
- SM100 (B200) & SM103 (GB300): `pytest
tests/cpu/gdp/test_cake_gdp_prefill_auto_route.py
tests/gdp/test_cake_gdp_prefill_bw.py
tests/gdp/test_cake_gdp_prefill_state.py
tests/gdp/test_prefill_gdp_cudnn_backend.py
tests/gdn/test_cudnn_family_state_pools.py` (468 passed, 18 skipped on
both B200 and GB300).
- Changed-file `pre-commit` (`mypy`, `ruff check`, `ruff format`,
guardwords): all passed.

Suggested CI test targets:
`tests/cpu/gdp/test_cake_gdp_prefill_auto_route.py
tests/cpu/gdp/test_cake_gdp_package_data.py
tests/cpu/gdp/test_cake_gdp_prefill_bw_plan.py
tests/cpu/gdp/test_cake_gdp_zx_route.py
tests/cpu/trace/test_linear_attention_pool_reference.py
tests/gdp/test_cake_gdp_prefill_api.py
tests/gdp/test_cake_gdp_prefill_bw.py
tests/gdp/test_cake_gdp_prefill_state.py
tests/gdp/test_prefill_gdp_cudnn_backend.py
tests/gdn/test_cudnn_family_state_pools.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* `backend="auto"` can now select the Cake backend for qualifying GDP
prefill calls on SM100 and SM103 when CPU sequence lengths are provided.
Calls that don’t meet the supported conditions continue to use cuDNN.
Explicit `backend="cake"` behavior is unchanged.
* **Documentation**
* Clarified which calls use Cake or cuDNN with automatic selection, and
documented supported Householder step counts by device generation.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [ef875a1](https://github.com/flashinfer-ai/flashinfer/commit/ef875a13d3668f718d28cf9a4170c5c4205675bd)

- **作者**: Mike
- **时间**: 2026-12-09T20:22:53Z
- **提交信息**: fix(moe): default MoELayer.tuner for layers built without __init__ (#10543)

## Description

`MoELayer` can be built with `__new__` and a hand-set subset of its
state; several tests do this, and the class already defaults `device`
for it ("a layer built without it checks capture on the current
device"). It has no default for `tuner`, while `_preferred_winner()`
(added in #9616) calls `_autotuning()`, which reads `self.tuner`
directly:

    return bool(getattr(self.tuner, "is_tuning_mode", False))

A hand-built layer therefore raised `AttributeError: 'MoELayer' object
has no attribute 'tuner'` as soon as `_preferred_winner()` ran with two
eligible runners.

This change gives `tuner` the same class-level default as `device`, so a
layer built without one runs outside `autotune(True)` and selection
proceeds as it did before #9616.

## Related Issues

Related to #10004 (the scheduled main-test tracker): this is the single
failure in the 2026-12-08 H100 JIT unittest run (run 48004856050, job
147268959870),
`tests/moe/test_unified_moe_frost.py::test_candidate_cache_tracks_positions_and_weight_views`.
The test file is unchanged since 2026-11-05 and builds the layer as:

    layer = MoELayer.__new__(MoELayer)
    layer.config = ...
    layer.runners, layer._winners = [...], OrderedDict()

so the second `run(9)`, after a second runner becomes eligible, reaches
`_preferred_winner()`.

## Pull Request Checklist

### Pre-commit Checks

- [x] Ran `pre-commit run --files flashinfer/fused_moe/layer.py`; all
hooks pass (mypy, ruff check, ruff format and the guardword scan
included).

### Tests

- [ ] Tests have been added or updated as needed: the existing test is
the regression test; no test change is needed.
- [ ] All tests are passing: not run in this environment (see Reviewer
Notes).
- [ ] This PR requires full-scope CI: no.

Suggested CI test targets: `tests/moe/test_unified_moe_frost.py`

### Test Coverage Requirements (self-report)

- GPU architecture: any (the test builds meta tensors; the lane that
caught the failure is H100)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## Reviewer Notes

The failing path, from the CI job log:

    flashinfer/fused_moe/layer.py:624 in __call__
        winner = self._preferred_winner(act_pack, weight_pack, runners)
    flashinfer/fused_moe/layer.py:784 in _preferred_winner
if len(runners) < 2 or self._autotuning() or
_stream_capturing(self.device):
    flashinfer/fused_moe/layer.py:764 in _autotuning
        return bool(getattr(self.tuner, "is_tuning_mode", False))
    AttributeError: 'MoELayer' object has no attribute 'tuner'

`_stream_capturing(self.device)` is already safe for a hand-built layer
because `device` has a class default; `tuner` did not. With `tuner =
None`, `getattr(None, "is_tuning_mode", False)` is `False`,
`_preferred_winner()` falls through its `prefer_when_accepted` loop and
returns `None`, and the test's monkeypatched `_select_winner` runs.

I could not execute the test here: this environment has no H100 host and
does not run the FlashInfer Python runtime, so the scheduled or PR H100
JIT lane is the first run with this change. The change is a three-line
class default; pre-commit (mypy and ruff) passes.

Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Refactor**
* The mixture-of-experts layer now explicitly represents its optional
tuning state. Existing tuner setup remains unchanged, and no changes to
user-facing behavior or controls are indicated. This update does not add
new capabilities or alter how the layer is configured or used.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: wynneyin <wynneyin@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [d433eca](https://github.com/flashinfer-ai/flashinfer/commit/d433eca80a89be88540febe284a987f7b75eadd7)

- **作者**: Brian K. Ryu
- **时间**: 2026-12-09T19:35:10Z
- **提交信息**: perf(batch_invariant): cut the host time and the compile count of the batch-invariant MoE backends (bit-identical) (#10410)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

The host-overhead and compile-count follow-up for the batch-invariant
MoE backends of the unified `MoELayer`, the MoE counterpart of #9620 and
#9727 for the GEMMs. A decode-sized call spent more time in Python than
on the device, and a tuned start-up compiled many kernels that differed
in a single constant. This PR cuts both. The output bits are identical
to `main` for every class, routing form, token count and tactic, and no
public API changes.

**Host time per call**

- The dispatcher's pick is memoised per runner and dropped when the
ranking cache is cleared.
- The operands are validated once per call, not once in the runner and
again in the op.
- The weights are read and checked once per weight pack, not at every
call.
- Kernel launch handles are cached, and the hot path resolves its
imports once.

**Compile count**

- The grouped body's raster order, and the combine kernel's warps per
token and weight rounding, are launch arguments: variants that differed
only in those now share one compiled object.
- Compiles for the disk cache skip the DSL's execution engine.
- The autotuner gets shorter candidate lists (GEMM1: the top three
records; GEMM2: the records of its two best-ranked objects). The untuned
pick is unchanged, and any tactic that was valid before still replays
with the same bits.

### Performance

Rubin NVL4 (sm_107) against `main`: six classes, two model shapes
(Qwen3-30B-like and DeepSeek-V3-like), pre-routed and from logits, T in
{1, 4, 16, 256, 4096}.

How it was measured: one process per tree on the same GPU, alternating
in rounds, with a timing script that is not in the repository (it can be
shared). Host time per call is the time to issue one `MoELayer` call at
the dispatcher's untuned pick, without waiting for the device, with
every kernel already compiled and loaded (warm JIT cache). The start-up
numbers are a fresh layer's autotune passes at five token counts in both
routing forms, each (class, model) cell starting from an empty MoE
kernel cache, so the wall time is a cold start and includes the
compiles. Device time is a CUDA-graph replay of one call.

| class | host time per call, this PR / `main` | saved per call (us) |
|---|---|---|
| bf16 | 0.58-0.67 | 26-28 |
| fp8 per-tensor | 0.58-0.64 | 31-35 |
| fp8 block-scale | 0.43-0.53 | 68-75 |
| MXFP8 x MXFP8 | 0.35-0.51 | 65-90 |
| NVFP4 x NVFP4 | 0.45-0.57 | 71-84 |
| MXFP4 x MXFP8 | 0.40-0.47 | 78-92 |

| tuned start-up, summed over the twelve (class, model) cells | `main` |
this PR |
|---|---|---|
| compiled MoE objects | 407 | 265 |
| tactics offered to the autotuner | 930 | 524 |
| autotune wall time (s) | 174.5 | 75.3 |

The device time of a call is unchanged: this PR / `main` is within 1 %
at 116 of the 120 cells.

**Costs**

- The grouped body is 0.2 to 0.6 us slower where it runs at T <= 4 on
the smaller model shape (the raster order as an argument), and a few
combine-kernel cells are up to 1.5 % slower.
- A shorter autotuner list can miss a tactic the longer one would have
found. On Rubin the tuned times stay within 3 % of `main`'s; on a B200
the NVFP4 and MXFP4 x MXFP4 lists cost about 3 % of tuned time at a few
cells from T = 512 up.
- `prepare_weights` of the batch-invariant configs now returns a `dict`
subclass. It is still a `dict` and reads the same; `type(view) is dict`
no longer holds.
- A caller's padded plan (MXFP8 x MXFP8, MXFP4 x MXFP8) must give `src`
rows for the worst routing of its slots. `main` sized the buffers from
the caller's `src`, so a plan hand-sized for one routing is now refused
on the host.
- One cell (MXFP8 x MXFP8, Qwen3-30B shape, T = 1) is 3 % slower on a
cold graph replay and equal warm; the cause was not found.

## 🔍 Related Issues

<!-- Link any related issues here -->

#9009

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
Reason: not needed; the change is confined to the batch-invariant MoE
backends, whose suites are in the targets below.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_unified_moe_batch_invariant.py
tests/moe/test_unified_moe_batch_invariant_fp8.py
tests/moe/test_unified_moe_batch_invariant_fp4.py
tests/moe/test_unified_moe_batch_invariant_mxfp8.py
tests/moe/test_unified_moe_batch_invariant_mxfp4w8a.py
tests/moe/test_unified_moe_batch_invariant_fp8bs.py
tests/moe/test_unified_moe_pack_contract.py
tests/moe/test_unified_moe_cutlass.py tests/batch_invariant/
tests/cpu/moe tests/cpu/gemm/test_batch_invariant_jit_cache.py
tests/cpu/jit/test_cute_dsl_export_only_compile.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM100, SM103 or SM107 (the GPU tests of the suites
skip elsewhere; the device-free tests and the CPU-lane tests need no
GPU)
- CUDA Toolkit: any the CuTe DSL supports on the part (CUDA 13 on SM107)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
`nvidia-cutlass-dsl` >= 4.8.0, the repository's pin (the GPU tests and
the CPU-lane test that imports the body module; run here with 4.8.1);
the Lean toolchain (`lake`) for the Lean tests under
`tests/batch_invariant/`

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
* Repeated MoE operations can reuse validated weights, selected tactics,
and compiled launch configurations, reducing repeated setup.
* Improved kernel scheduling and compilation-option handling across
supported MoE formats.
* Autotuning focuses profiling on a smaller set of distinct GEMM2
configurations while retaining ranked candidates.
* Kernel launches support dynamic raster ordering and share compiled
objects across compatible settings.

* **Reliability**
* Added validation for weight tensors, scale data, tactics, and routing
plans across supported MoE execution paths.
* Changed or invalid weight data is checked before cached values are
reused.
* Added coverage for cache reuse, invalid inputs, and output correctness
across supported formats.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [f4dc646](https://github.com/flashinfer-ai/flashinfer/commit/f4dc6460485cd3bb5aa6d4f06d3f34e3dfc52420)

- **作者**: Mingyang Wang
- **时间**: 2026-12-09T19:23:55Z
- **提交信息**: perf: reuse workspace-owned counters for TRTLLM decode (#9915)

<!-- .github/pull_request_template.md -->

## 📌 Description

Cache the omitted TRTLLM multi-CTA KV counter on the caller's workspace
instead of allocating and zeroing it on every decode call. Reuse removes
the warmed counter fill, including from graphs captured after warmup.
Grow capacity geometrically, retain older allocations for existing
graphs, and keep capture-first allocations private to that capture.

Track consuming streams so releasing a workspace cannot recycle its
counter while another stream still uses it. The common allocation-stream
path uses a guarded raw-stream lookup and skips redundant registration;
other streams and missing metadata retain `record_stream` protection.
Document workspace retention through the final graph replay. Add focused
regressions to the existing decode test file.

Performance on NVIDIA B300 (SM103), batch 1, KV length 8192, 16 query
heads / 1 KV head, head dimension 128, FP8 Q/KV, BF16 output, page size
32, PDL disabled:

- An earlier counter-reuse experiment reduced q=1 captured GPU activity
from 7.807 to 6.784 microseconds (13.1%) by removing the counter fill.
This was the cache-only implementation, measured in separate
baseline/candidate runs; it is not an exact final-PR speedup claim.
- The final lifetime-safe implementation was compared with the same
cache using unconditional stream registration, in 24 balanced
interleaved rounds. Median eager CPU dispatch per call was:

| Query length | Unconditional registration | Allocation-stream fast
path |
|---|---:|---:|
| 1 | 18.053 us | 14.253 us |
| 6 | 29.459 us | 25.121 us |

The paired CPU reductions were 20.2% and 15.1%. Remaining paired cost
versus a cache without lifetime tracking was 0.732/0.678 us. Final
captured GPU medians were 6.887/7.121 us; paired captured GPU ratios
were within 0.23% of that untracked cache; all 12 warmed CUDA profiles
had zero fill/memset events. Eager CUDA-event spans include host
submission gaps. Clocks were not locked.

The matched comparison used identical seeded inputs and separate
workspaces, 50 eager calls per sample, and 32 decodes per captured graph
with 8 replays per sample. These are bounded B300 measurements, not
exact reproduction of the original GB300 or cross-backend parity claim.

## 🔍 Related Issues

Related to https://github.com/flashinfer-ai/flashinfer/issues/6563. This
addresses counter-management overhead; the broader long-context
backend-parity work remains separate.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

The existing installed pre-commit hook also passed during commit.
Changed-file hooks passed with `pre-commit run --files
flashinfer/decode.py flashinfer/utils.py
tests/attention/test_trtllm_gen_attention_decode.py`. The
full-repository hook run above was not run.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: Targeted decode tests cover the changed counter ownership and
dispatch paths.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/attention/test_trtllm_gen_attention_decode.py`

Targeted validation: **7 passed** on B300 SM103, Torch 2.14.1+cu130 /
CUDA 13.0, using:

```sh
python3 -m pytest -q --disable-warnings \
  tests/attention/test_trtllm_gen_attention_decode.py::test_trtllm_batch_decode_gpt_oss_counter_reuse \
  tests/attention/test_trtllm_gen_attention_decode.py::test_trtllm_workspace_counter_release_after_stream_handoff \
  tests/attention/test_trtllm_gen_attention_decode.py::test_trtllm_workspace_counter_graph_ownership_and_growth \
  tests/attention/test_trtllm_gen_attention_decode.py::test_trtllm_workspace_counter_capture_first_isolation
```

Coverage includes native explicit/default counter transitions and
validation, four allocator-lifetime cases (raw lookup from another host
thread, public fallback, missing metadata and growth), and graph
ownership/growth/capture isolation. Earlier strict FP64 q=1/q=6 and
native graph tests passed for identical production code before test
consolidation. The lifetime regression previously failed on premature
allocation reuse before stream tracking was added.

The full test suite has not been run. These results apply to this
reviewed branch based on `3030ed15383720ed8e6445a3e56886499851cd77`;
current-main integration CI remains pending. The three changed files
merge cleanly with main at `abb297ea0f179af74a6aaac1c16225a604ad302a`.
Optional unrelated NIXL-EP build was skipped because meson was
unavailable; required setup and all selected tests passed.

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

Calls sharing a workspace must be serialized, and the workspace tensor
must remain alive until every graph's final replay completes. Explicit
counter validation and Cake routing are preserved. The raw accessor has
a guarded public-API fallback. Please focus on counter ownership across
stream handoff, growth and capture. CI trigger comments have not been
posted.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Improvements**
* Reuses suitable decode counter buffers associated with a workspace,
reducing repeated allocations.
* Improves counter handling across CUDA streams and graph capture;
graph-captured allocations remain separate from eager allocations.
* Clarifies workspace lifetime and capture warmup requirements, and when
callers need to provide counter buffers.
* **Tests**
* Expanded coverage for buffer reuse, invalid buffers, stream handoffs,
workspace copies, and CUDA graph behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [0202efe](https://github.com/flashinfer-ai/flashinfer/commit/0202efee758775a3b422705248a70cda00275ba1)

- **作者**: Eureka Zhang
- **时间**: 2026-12-09T19:01:26Z
- **提交信息**: fix(tests): use an aligned NVFP4 width in the MoE DA cache test (#10443)

<!-- .github/pull_request_template.md -->

## 📌 Description

The fresh-process cache test invokes the NVFP4 routed MoE with a hidden
size of 128. The operator rejects that width before the benchmark can
save a tuning record. Use 256, the smallest supported GEMM1 K, in the
command shared by the tuning and cache-only processes. Both processes
still use an intermediate size of 128 and exercise the same two routing
distributions.

## 🔍 Related Issues

Fixes #10397.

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

On Linux, I parsed both commands built by the fixture and exercised the
public routed MoE wrapper with CPU tensors and the alignment suite’s
recording module. With width 128 both commands raised the error in
#10397. With 256 both reached the recorded dispatch.

```console
$ python -m pytest -q -rs tests/cpu/moe/test_trtllm_fp4_nvfp4_hidden_alignment.py tests/moe/test_bench_trtllm_moe_da.py
35 passed, 1 skipped
$ pre-commit run --files tests/moe/test_bench_trtllm_moe_da.py
```

All applicable hooks passed. The skipped test is the two-process CUDA
benchmark. Please run it on a Blackwell GPU to verify the cache write
and replay.

Suggested CI test targets: `tests/moe/test_bench_trtllm_moe_da.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100-family (compute capability major 10)
- CUDA Toolkit: a supported Blackwell CI configuration, e.g. CUDA 13.0
- Environment variables: none
- Optional packages: none beyond the MoE test environment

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

AI assistance was used to diagnose the fixture failure and check the
proposed width.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Updated benchmark test coverage to use a hidden size of 256,
reflecting the minimum alignment required for NVFP4 activations. The
existing tuning and cache-replay checks remain unchanged. No user-facing
behavior changes are included in this update.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Eureka-Zhang <223465592+Eureka-Zhang@users.noreply.github.com>

### [ccaeab2](https://github.com/flashinfer-ai/flashinfer/commit/ccaeab2b3c030f25b1a241a45cb450666c238f20)

- **作者**: Zixin Huang
- **时间**: 2026-12-09T18:43:56Z
- **提交信息**: fix(attention): trtllm-gen batch decode/context: compact default output, refuse strided raw-pointer tensors and CPU scale tensors instead of misreading them (#10564)

**Correctness fix.** On B200, `trtllm_batch_decode_with_kv_cache` and
`trtllm_batch_context_with_kv_cache` with `backend="trtllm-gen"` return
wrong attention when a caller tensor that the launcher passes to the
kernel as a bare pointer is not contiguous, or when a tensor scale is on
the CPU. With bf16, HND, 4 requests, 32 query / 8 KV heads and head dim
128:
- `out=None` with a query whose strides are a dense permutation: 92-94 %
of the output elements are wrong.
- A caller `out` that is a window of a wider buffer: 97 % are wrong, and
the padding outside the window is overwritten.
- A column-sliced `block_tables`, or a strided `seq_lens`,
`cum_seq_lens_q` or `sinks`: 55-94 % are wrong.
- A CPU `bmm1_scale` tensor: 85-88 % are wrong.

Nothing raises. This PR allocates the default output contiguous. It
raises `ValueError` for a non-contiguous tensor among those the launcher
passes as bare pointers, and for a tensor scale that is not on the
query's device.

## Problem

The launcher (`csrc/trtllm_fmha_kernel_launcher.cu`) passes these caller
tensors to the kernels as plain data pointers, and the kernels read or
write each one as a compact block:
- `out`, and for NVFP4 output its data and scale-factor tensors;
- `workspace_buffer`;
- `block_tables`, whose row pitch the launcher takes from
`block_tables.size(-1)`;
- `seq_lens`, `cum_seq_lens_q` and `sinks`.

Only the query, K/V, LSE and KV-block-scale strides reach the kernel.

The entry points do not check this:
- With `out=None` the output is `torch.empty_like(query,
dtype=out_dtype)`. That call keeps the strides of a dense permuted
query, so the packed write of the kernel scrambles it.
- A caller `out` is checked for shape, dtype and device only, and
`block_tables` for its rank only. The other tensors are not checked at
all.
- The block-sparse path already refuses a non-contiguous `block_tables`
or `seq_lens`, and `multi_ctas_kv_counter_buffer` must be contiguous.

Tensor `bmm1_scale` and `bmm2_scale` are checked for dtype only, but the
kernel reads them through their data pointer. The precomputed
`bmm1_scale_log2` is already refused unless it is on the query's device.

Measured on B200. Each row compares against an fp64 reference on the
logical values of the same tensors. An element is wrong when its error
exceeds 2e-2 + 2e-2 * |ref|; the reference output reaches 3.4.

| input | decode, `main` | context (8 query tokens per request), `main`
| this PR |
|---|---|---|---|
| same values, all compact (control) | 0 % wrong, max error 0.0027 | 0
%, 0.0096 | unchanged |
| `out=None`, dense permuted query | 93.5 % wrong, max error 5.5 | 91.9
%, 3.6 | 0 %, 0.0027 / 0.0096 (output contiguous) |
| `out` = `big[..., :128]` (row pitch 256) | 96.8 %, 9.8; all 8,192
padding elements overwritten | 97.2 %, 9.9; all 65,536 overwritten |
`ValueError: out must be contiguous` |
| `block_tables` = `wide[:, :8]` of a `[4, 64]` table | 71.8 %: request
0 right, requests 1-3 wrong | 72.2 % | `ValueError` |
| `seq_lens`, stride 2 | 71.2 % | 71.6 % | `ValueError` |
| `cum_seq_lens_q`, stride 2 (decode: 2 query tokens per request) | 92.7
% | 94.2 % | `ValueError` |
| `sinks`, stride 2 | 55.5 % | 55.1 % | `ValueError` |
| `bmm1_scale` on the CPU | 88.0 % | 84.8 % | `ValueError: bmm1_scale
must be on the same device as query` |
| `bmm2_scale` on the CPU | 0 % | 0 % | `ValueError` |
| `workspace_buffer` = every other byte of a buffer (B 1, KV 16,384,
which uses the split-KV scratch) | output right; 76,030 bytes between
the view's elements overwritten | | `ValueError` |
| NVFP4 output (FP8 query and KV), scale factors a column window | 1,003
of 1,024 scale bytes differ from the compact call | | `ValueError` |
| NVFP4 output, data a column window | 8,080 of 8,192 data bytes differ;
4,082 padding bytes overwritten | | `ValueError` |

The test system's GPU can address pageable host memory (`nvidia-smi`
addressing mode HMM), so the kernel read the CPU `bmm2_scale` directly
and got the right result there. The kernel still reads a host pointer.

## Fix

- The default output is now `torch.empty(query.shape, dtype=out_dtype,
device=query.device)` in both entry points.
- A new helper, `flashinfer.utils._check_trtllm_gen_fmha_io`, runs for
`backend="trtllm-gen"` in both entry points:
- It raises `ValueError("<name> must be contiguous")` for a
non-contiguous `out`, `out_scale_factor`, `workspace_buffer`,
`block_tables`, `seq_lens`, `cum_seq_lens_q` or `sinks`.
- It raises `ValueError("<name> must be on the same device as query")`
for a tensor `bmm1_scale` or `bmm2_scale` on another device.
- The wording matches the existing `multi_ctas_kv_counter_buffer` and
`bmm1_scale_log2` checks.
- It checks `bmm1_scale` after `bmm1_scale_log2` has taken precedence,
so a `bmm1_scale` that the call ignores is not refused.
- The docstrings state these requirements.

What the checks leave alone:
- `cum_seq_lens_kv` of the context call. In the measured shapes a
stride-2 one gave the same result as a compact one.
- Tensors whose strides the launcher passes to the kernel: query, K/V,
LSE and the KV block scales.
- `backend="cake"` and the XQA backend.

## Tests

New tests next to the existing validation tests:
- `test_trtllm_batch_decode_default_out_is_contiguous` and
`test_trtllm_batch_prefill_default_out_is_contiguous`: a dense permuted
query with `out=None` matches the compact-query call, and the output is
contiguous.
- `test_trtllm_batch_decode_rejects_noncontiguous_io[...]`: 7 tensors;
`test_trtllm_batch_prefill_rejects_noncontiguous_io[...]`: 6 tensors.
-
`test_trtllm_batch_{decode,prefill}_rejects_host_scale_tensor[bmm1_scale|bmm2_scale]`.

| run | board | `main` | this PR |
|---|---|---|---|
| the 19 new tests | B200 | 19 failed (17 `DID NOT RAISE`, 2 wrong
output) | 19 passed |
| `tests/attention/test_trtllm_gen_attention_decode.py` (`-n 4`) | B200
| not run | 1,116 passed, 397 skipped, 0 failed; 33 errors, all in the
`wave_fill` fixtures' subprocess (CUDA out of memory next to the other
workers) |
| the 42 `wave_fill` tests of that file, run alone | B200 | not run | 41
passed, 1 skipped |
| `tests/attention/test_trtllm_gen_attention_prefill.py` | B200 | not
run | 11,947 passed, 3,313 skipped, 0 failed |
| `tests/attention/test_trtllm_gen_block_sparse_decode.py`,
`test_trtllm_gen_token_sparse.py`, `test_attention_sink_blackwell.py` |
B200 | not run | 78 + 73 + 144 passed |
|
`tests/trace/test_trtllm_batch_{decode,context}_reference_correctness.py`
| B200 | not run | 4 + 4 passed |

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* TRT-LLM decode and context operations now reject non-contiguous
tensors where contiguous inputs or outputs are required, and scale
tensors on a different device from the query.
* Default outputs for non-contiguous queries are now contiguous in
TRT-LLM operations.
  * Cake fallback results now preserve the query’s memory layout.
* **Documentation**
* Clarified memory-layout and device requirements for tensors used by
TRT-LLM operations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [0382db5](https://github.com/flashinfer-ai/flashinfer/commit/0382db549f2a6567b32415f4dd49f3736e823015)

- **作者**: eigen
- **时间**: 2026-12-09T18:34:04Z
- **提交信息**: perf(mla): add Blackwell FP8 page-64 CLC persistent producer and warp_split reducer (#10596)

The Cake backend for `trtllm_batch_decode_with_kv_cache_mla` on
Blackwell has eight variants:

- BF16 page-32/64 value-split decode
- the BF16 split-KV route with its reducers
- the BF16 one-split direct-output sink decode route
- BF16 small-batch decode
- BF16 CLC decode for large batches
- FP8 page-32 decode
- the FP8 page-64 producers and split reducers (`mla_fp8_page64_pdl`)
- a generic tail for other shapes

This PR adds two FP8 page-64 (`mla_fp8_page64_pdl`) programs to the
existing FP8 page-64 family on `sm_100a` and `sm_103a`, without changing
the `backend="auto"` offer table:

- **One-split CLC persistent producer**
(`cake_trtllm_mla_blackwell_45e12c35798e9b7a4667` on `sm_100a`,
`cake_trtllm_mla_blackwell_1c0e061f357797219b65` on `sm_103a`): launched
for multi-wave one-split requests (`num_split == 1` and query rows `>
74` on `sm_100a` / `> 76` on `sm_103a`). Resident 2-CTA clusters
dynamically claim rows via cluster launch control (`clc_try_cancel`) and
overlap Q/K loading of the next row with the prior row's PV and
epilogue, writing bitwise identical `O` and `LSE` to the non-persistent
producer.
- **Single-barrier online `warp_split` split-KV reducer**
(`cake_trtllm_mla_blackwell_6e23f45712d6d04944bf` on `sm_100a` and
`sm_103a`, 256 CTAs/row, 8 warps, 7,296 B dynamic SMEM): launched when
`num_queries <= 4` and `num_split >= 4`. Each CTA reduces 4 consecutive
`D=64` output strips of one head across all splits in parallel across 8
warps with a single barrier and no `num_split` upper bound.

Speedups against Cake on `main` (same-GPU alternating `A B B A` cold-L2
CUDA-graph end-to-end dispatch on NVIDIA GB300, `sm_103a`, 152 SMs, CUDA
13.5, driver 580.178.04):

- **Multi-wave one-split (CLC persistent vs non-persistent
`af1a9fc2`):** 12/12 multi-wave shapes faster (1.061x–1.807x), 0
regressions; summed time across 14 shapes (including 2 single-wave
controls) drops from 1135.15 us to 920.16 us (1.234x).
- **Small-batch split-KV (`warp_split` vs `head_ctas`/`slice` end-to-end
producer + reducer):** 11/11 routed shapes (`rows <= 4`, `num_split >=
4`) neutral or faster (1.000x–1.170x), 0 regressions; summed time drops
from 345.87 us to 324.80 us (1.065x). Isolated reducer speedup on GB300
(`b1–b8`): 1.67x vs `head_ctas` and 2.78x vs `slice` (up to 2.51 TB/s).

The other Cake variants of this kernel are BF16 value-split, BF16
split-KV, BF16 one-split direct sink decode, BF16 small-batch, BF16 CLC,
FP8 page-32 and the generic tail. The family ships on `sm_100a` (B200)
and `sm_103a` (GB300).

**GB300 (`sm_103a`, 152 SMs, CUDA 13.5, driver 580.178.04) — Cold-L2
CUDA-Graph End-to-End Dispatch (mean of 30 cold-L2 iterations × 2
alternating rounds)**

**Multi-wave one-split FP8 page-64 (`num_split == 1`)**

| dtype | page | batch | q | KV len | lengths | main (us) | this PR (us)
| delta (us) | speedup vs main |
| --- | --- | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| FP8 | 64 | 64 | 1 | 512 | uniform (control) | 17.02 | 17.00 | -0.02 |
1.001x |
| FP8 | 64 | 76 | 1 | 512 | uniform (control) | 17.37 | 17.16 | -0.21 |
1.012x |
| FP8 | 64 | 128 | 1 | 128 | uniform | 20.72 | 17.07 | -3.66 | 1.214x |
| FP8 | 64 | 128 | 1 | 512 | uniform | 28.43 | 25.31 | -3.12 | 1.123x |
| FP8 | 64 | 128 | 1 | 1024 | uniform | 37.37 | 35.22 | -2.16 | 1.061x |
| FP8 | 64 | 256 | 1 | 128 | uniform | 33.70 | 23.88 | -9.82 | 1.411x |
| FP8 | 64 | 256 | 1 | 512 | uniform | 48.81 | 39.56 | -9.25 | 1.234x |
| FP8 | 64 | 256 | 1 | 2048 | uniform | 92.93 | 83.27 | -9.67 | 1.116x |
| FP8 | 64 | 511 | 1 | 128 | uniform | 56.45 | 35.57 | -20.88 | 1.587x |
| FP8 | 64 | 511 | 1 | 512 | uniform | 79.81 | 60.85 | -18.96 | 1.312x |
| FP8 | 64 | 1023 | 1 | 128 | uniform | 104.58 | 57.88 | -46.69 | 1.807x
|
| FP8 | 64 | 1023 | 1 | 128 | padded | 94.55 | 53.90 | -40.65 | 1.754x |
| FP8 | 64 | 1023 | 1 | 8192 | varied | 440.45 | 399.25 | -41.20 |
1.103x |
| FP8 | 64 | 128 | 2 | 1024 | uniform | 62.95 | 54.25 | -8.70 | 1.160x |

**Small-batch split-KV FP8 page-64 (producer + reducer end-to-end)**

| dtype | page | batch | q | KV len | splits | main (us) | this PR (us)
| delta (us) | speedup vs main |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| FP8 | 64 | 1 | 1 | 1024 | 4 | 14.93 | 13.26 | -1.66 | 1.125x |
| FP8 | 64 | 1 | 1 | 4096 | 16 | 15.06 | 14.94 | -0.12 | 1.008x |
| FP8 | 64 | 1 | 1 | 16384 | 64 | 21.13 | 21.13 | -0.00 | 1.000x |
| FP8 | 64 | 1 | 1 | 131072 | 76 | 38.25 | 37.82 | -0.43 | 1.011x |
| FP8 | 64 | 2 | 1 | 1024 | 4 | 14.96 | 14.68 | -0.28 | 1.019x |
| FP8 | 64 | 2 | 1 | 16384 | 38 | 25.26 | 21.90 | -3.36 | 1.154x |
| FP8 | 64 | 2 | 1 | 65536 | 38 | 37.95 | 35.52 | -2.43 | 1.068x |
| FP8 | 64 | 3 | 1 | 16384 | 25 | 27.17 | 23.22 | -3.95 | 1.170x |
| FP8 | 64 | 3 | 1 | 65536 | 25 | 45.92 | 42.44 | -3.48 | 1.082x |
| FP8 | 64 | 4 | 1 | 16384 | 19 | 27.30 | 24.33 | -2.97 | 1.122x |
| FP8 | 64 | 4 | 1 | 131072 | 19 | 77.94 | 75.11 | -2.84 | 1.038x |
| FP8 | 64 | 16 | 1 | 16384 | 4 (control) | 50.38 | 50.24 | -0.14 |
1.003x |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added optimized MLA attention processing for Blackwell hardware,
including support for combining split results and handling empty key
sequences.
* Improved processing selection for FP8 page-64 workloads based on query
size, split count, and available hardware.
* Added an alternate processing path for larger single-split workloads
and eligible multi-split workloads, while preserving output consistency
with existing paths.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [bd5bbb8](https://github.com/flashinfer-ai/flashinfer/commit/bd5bbb8e2a22604f30bf53d7d51f1bf78e710d1c)

- **作者**: Feanor
- **时间**: 2026-12-09T18:02:20Z
- **提交信息**: [Bugfix][API] Validate tensorwide scalar scale contract for bmm_fp8 (#9643)

<!-- .github/pull_request_template.md -->

## 📌 Description

`bmm_fp8` exposes tensorwide `torch.float32` scalar scale semantics
(`A_scale`, `B_scale`) across its backends (cuBLASLt, cuDNN, SM100/SM120
CUTLASS), but previously accepted non-scalar shapes, wrong dtypes, or
mismatched/CPU devices before kernel launch, risking silent
miscomputation or FFI failures.

This PR enforces the tensorwide scalar scale contract consistently
across Python entry points, `skip_check=True` runners, and C++ TVM-FFI
bindings:
- Validate in `_validate_bmm_fp8_scales` (invoked via
`_check_bmm_fp8_problem_size`) and inside the SM120 CUTLASS runner
(`get_gemm_sm120_module_cutlass_fp8`) that `A_scale` and `B_scale` are
1-element (`numel() == 1`), `torch.float32`, CUDA tensors on the same
device as `A` and `B`.
- Delegate `batch_invariant=True` directly to
`bmm_fp8_batch_invariant_auto` without pre-running
`_validate_bmm_fp8_scales`, preserving `BatchInvariantUnsupportedError`
semantics expected by `tests/gemm/test_batch_invariant_bmm_fp8.py`.
- Enforce the same check at C++ TVM-FFI entry points
(`check_bmm_fp8_scale` in `csrc/bmm_fp8.cu` across `bmm_fp8`,
`bmm_fp8_get_algos`, `bmm_fp8_run_with_descriptor`, and
`check_fp8_gemm_scale` in `csrc/fp8_gemm_cutlass.cu` in `fp8_bmm_impl`).
- Clarify `bmm_fp8` `A_scale` / `B_scale` docstrings (pointing groupwise
callers to `:func:`gemm_fp8_nt_groupwise``).
- Add `tests/gemm/test_bmm_fp8_scale_validation.py` covering `()`,
`(1,)`, and `(1, 1, 1)` scalar shapes with non-unit scales, invalid
shape/dtype/device rejection for both `A_scale` and `B_scale`,
`batch_invariant=True`, CPU validator checks, and FFI `skip_check=True`
across `cublas` and `cutlass`.

## 🔍 Related Issues

Fixes #4052

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (`ruff check`, `ruff format --check`, and
`clang-format-20` verified on all modified files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- Verified on B200 (SM100): `pytest
tests/gemm/test_bmm_fp8_scale_validation.py tests/gemm/test_bmm_fp8.py
tests/gemm/test_batch_invariant_bmm_fp8.py -k "not full_space" -v` ->
107 passed (including all 20 in `test_bmm_fp8_scale_validation.py`), 1
skipped (`cute-dsl` SM107-only), 1 deselected (`full_space`).
- Verified on B200 (SM100): `pytest tests/gemm/test_mm_fp8.py -k
"test_mm_fp8 and (cublas or cutlass or auto) and not auto_prepared and
not (auto_routing and True)" -v` -> 93 passed, 124 deselected
(`prepared`/`trtllm_low_latency` excluded in offline env).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/gemm/test_bmm_fp8_scale_validation.py
tests/gemm/test_bmm_fp8.py tests/gemm/test_batch_invariant_bmm_fp8.py`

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
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`.
  - [ ] **Test scope declared below.**

```experimental-tests
# Not an experimental PR.
```

## Reviewer Notes

- Scoped strictly to `bmm_fp8` and #4052 (groupwise/blockscaled checks
remain in #9642).
- Latest push at `9aa8a8814` removes a duplicate pre-check inside `if
batch_invariant:` so `BatchInvariantUnsupportedError` propagates
untouched, and adds C++ FFI + SM120 CUTLASS runner guards.

---------

Signed-off-by: zhaoye <772971548@qq.com>
Signed-off-by: zhaoye <yzhao04@iquestlab.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: zhaoye <yzhao04@iquestlab.com>

### [e0d8900](https://github.com/flashinfer-ai/flashinfer/commit/e0d8900479636ddfd571ee0381b494b258ba449a)

- **作者**: ameynaik-hub
- **时间**: 2026-12-09T16:30:29Z
- **提交信息**: fix(kda): 64-bit address math in the KDA output-only WY kernel and RecoverSSM drop-in (#9812)

<!-- .github/pull_request_template.md -->

## 📌 Description

**Summary.**
- *What:* the KDA output-only WY kernel computed global offsets in
int32, so caches or batches past 2^31 elements made it write to the
wrong place or crash, and token strides that are not 16-byte aligned
crashed the CUDA context.
- *Why it matters:* the vLLM RecoverSSM drop-in can be called with large
slot-indexed caches (e.g. a 4.3 GB kg cache already crosses 2^31
elements); on main that loses writes or faults with an illegal address.
- *Cost:* none at normal sizes. The 64-bit math is compiled only when
the host-known extents need it (`wide_addr` in `cache_key`); otherwise
the kernel builds main's 32-bit code (byte-identical PTX,
bitwise-identical outputs).

Fixes 32-bit address overflow in the KDA output-only WY kernel
(`flashinfer/kda_kernels/kda_decode_wy_output_only.py`): the dense emit
path and the vLLM RecoverSSM drop-in `kda_recoverssm_verify`. It also
replaces a misaligned-address fault with a clear `ValueError`.

**Bug.** The kernel computed global offsets in int32:
- **kg cache (drop-in):** `slot * s_kg_blk` was an int32 pointer index.
When the kg cache has more than 2^31 elements (for example H=8,
spec_len=16, 65540 blocks, about 4.3 GB), a high slot's write was lost
or the kernel faulted with `CUDA_ERROR_ILLEGAL_ADDRESS`.
- **fp32 correction cache (drop-in):** the offset wrapped once the cache
passed 2^31 elements (8 GB), and the write landed on slot 0.
- **Dense path:** `pid_b * (T*H*D)` overflowed for
q/k/v/g/beta/out/corr/kg once `B*T*HV*2K` passed 2^31 (for example B >=
8200 at T=16, HV=64). On main the kernel faults with an illegal address.
- **Misaligned token strides:** q/k/v/gate/out token strides that are
not multiples of 8 elements passed validation and then faulted with
`misaligned address` (16 B `cp.async` / `st.global.v4`).

**Fix.**
- The per-CTA sequence / slot term is folded into a 64-bit base address
(`Int64(pid_b)`, `Int64(bos)` or `Int64(slot)` times the stride). Head
and per-row offsets stay 32-bit, which keeps the instruction count flat.
- The cache block and head strides are now `Int64` kernel arguments.
- The 64-bit build is selected per call on the host (`wide_addr`, part
of `cache_key`): it is used only when some tensor's reachable offset
(token stride x tokens, block stride x num_blocks; 2-byte units for the
fp32 correction cache) can reach 2^31 address units. Otherwise the
32-bit build is used and the block/head strides are narrowed to Int32.
No device sync.
- The `kda_recoverssm_verify` docstring now states the `state_indices`
contract: real slots in `[null_min, num_blocks)`, or below `null_min`
for null/padding slots. Values >= `num_blocks` are not range-checked
(that would need a device-to-host sync).
- `kda_recoverssm_verify` now raises `ValueError` in three cases:
  - a token stride that is not a multiple of 8 elements;
  - an activation pointer that is not 16 B aligned;
- a token or cache-position stride of 2^26 elements or more, which would
break the 32-bit per-row math.

vLLM passes packed contiguous tensors, so none of these checks affect
it.
- The grouped small-batch kernel (`_kda_oo_grouped_kernel`) already
indexes through 64-bit layout offsets: the new tests pass on main for
`backend="recurrent"`. It is unchanged.

**Bitwise identity.** A dump of 240 cases (528 tensors) showed 0
mismatches. It covered dense `wy` and `recurrent` with and without emit,
and the drop-in with ragged lengths, null slots, padded token strides
and padded cache strides, for T 1..16 and all 3 gate modes.

**Performance.** B200, CUPTI cold L2
(`flashinfer.testing.bench_gpu_time`, as in
`benchmarks/bench_kda_output_only.py`). Base = main ebae13b34, new =
this PR; base and new run interleaved on the same GPU (5 alternating
rounds x 200 iterations, median of rounds 2-5). At these sizes the
kernel builds main's 32-bit code: PTX byte-identical, out/corr/kg
bitwise identical in all 128 cells.

- Drop-in: `kda_recoverssm_verify`, full-length sequences, lower-bound
gate. Dense emit: `kda_wy_output_only(backend="wy",
emit_corrections=True)`.
- Geomean: drop-in -0.1 %, dense emit +0.1 %.
- Small-B cells (5-8 us) carry about +/-2-3 % CUPTI noise; an A/A
base-vs-base run gave -2.4 % to +1.3 %.
- Cells are base us / new us (delta).

Drop-in:
| H | T | B=1 | B=2 | B=4 | B=8 | B=16 | B=32 | B=512 | B=2048 |
|---|---|---|---|---|---|---|---|---|---|
| 12 | 1 | 6.67 / 6.72 (+0.7%) | 6.90 / 6.69 (-3.0%) | 6.98 / 6.78
(-2.8%) | 7.04 / 7.01 (-0.5%) | 7.84 / 7.87 (+0.4%) | 8.74 / 8.70
(-0.4%) | 68.04 / 67.94 (-0.2%) | 257.7 / 257.8 (+0.0%) |
| 12 | 2 | 6.82 / 6.88 (+0.9%) | 6.78 / 6.83 (+0.7%) | 7.98 / 7.90
(-1.0%) | 7.14 / 7.02 (-1.6%) | 7.84 / 7.81 (-0.4%) | 8.77 / 8.74
(-0.4%) | 69.60 / 69.55 (-0.1%) | 259.8 / 259.8 (+0.0%) |
| 12 | 4 | 6.99 / 6.96 (-0.5%) | 6.98 / 7.07 (+1.4%) | 7.81 / 7.81
(+0.0%) | 7.17 / 7.25 (+1.1%) | 8.03 / 8.00 (-0.4%) | 8.90 / 8.90
(+0.0%) | 71.76 / 71.66 (-0.1%) | 272.1 / 272.0 (-0.0%) |
| 12 | 8 | 7.14 / 7.02 (-1.7%) | 7.23 / 7.14 (-1.3%) | 7.95 / 7.82
(-1.6%) | 7.39 / 7.39 (+0.0%) | 8.32 / 8.26 (-0.8%) | 9.28 / 9.28
(+0.0%) | 76.45 / 76.34 (-0.1%) | 293.0 / 293.0 (-0.0%)* |
| 32 | 1 | 6.85 / 6.94 (+1.4%) | 6.96 / 6.94 (-0.2%) | 8.29 / 8.22
(-0.8%) | 8.03 / 8.03 (+0.0%) | 9.34 / 9.31 (-0.3%) | 16.66 / 16.67
(+0.0%) | 174.4 / 174.4 (+0.0%) | 672.6 / 672.7 (+0.0%) |
| 32 | 2 | 6.88 / 6.98 (+1.4%) | 8.06 / 8.00 (-0.8%) | 8.13 / 8.13
(+0.0%) | 8.06 / 8.10 (+0.4%) | 9.44 / 9.47 (+0.3%) | 17.51 / 17.57
(+0.3%) | 176.2 / 176.3 (+0.1%) | 690.3 / 690.2 (-0.0%) |
| 32 | 4 | 7.74 / 7.73 (-0.2%) | 7.87 / 7.97 (+1.2%) | 8.13 / 8.10
(-0.4%) | 8.72 / 8.74 (+0.2%) | 9.63 / 9.70 (+0.7%) | 18.14 / 18.11
(-0.2%) | 181.4 / 181.3 (-0.1%) | 712.2 / 712.2 (-0.0%) |
| 32 | 8 | 7.17 / 7.32 (+2.1%) | 7.88 / 7.90 (+0.3%) | 8.10 / 8.19
(+1.2%) | 8.45 / 8.54 (+1.0%) | 10.64 / 10.69 (+0.5%) | 18.96 / 18.96
(+0.0%) | 197.4 / 197.6 (+0.1%) | 762.7 / 762.7 (+0.0%) |

\* 11-round rerun; the first pass had a base outlier (301.9 / 292.3).

Dense, `emit_corrections=True`:
| H | T | B=1 | B=2 | B=4 | B=8 | B=16 | B=32 | B=512 | B=2048 |
|---|---|---|---|---|---|---|---|---|---|
| 12 | 1 | 5.12 / 5.28 (+3.1%) | 5.25 / 5.15 (-1.8%) | 5.22 / 5.18
(-0.8%) | 5.31 / 5.41 (+1.8%) | 5.89 / 5.92 (+0.5%) | 6.69 / 6.74
(+0.7%) | 54.53 / 55.23 (+1.3%) | 206.4 / 207.1 (+0.3%) |
| 12 | 2 | 5.15 / 5.15 (+0.0%) | 5.33 / 5.26 (-1.2%) | 5.34 / 5.41
(+1.3%) | 5.44 / 5.42 (-0.3%) | 6.02 / 6.05 (+0.5%) | 7.06 / 7.04
(-0.3%) | 55.65 / 55.82 (+0.3%) | 210.1 / 210.0 (-0.1%) |
| 12 | 4 | 5.36 / 5.46 (+1.8%) | 5.38 / 5.34 (-0.6%) | 5.49 / 5.52
(+0.6%) | 5.63 / 5.70 (+1.1%) | 6.27 / 6.27 (+0.0%) | 7.30 / 7.38
(+1.1%) | 59.62 / 59.55 (-0.1%) | 221.2 / 221.4 (+0.1%) |
| 12 | 8 | 5.97 / 5.86 (-1.9%) | 5.89 / 5.92 (+0.5%) | 5.86 / 5.85
(-0.1%) | 6.05 / 6.11 (+1.1%) | 6.95 / 6.91 (-0.6%) | 8.18 / 8.21
(+0.4%) | 63.62 / 63.62 (-0.0%) | 238.4 / 238.5 (+0.0%) |
| 32 | 1 | 5.25 / 5.19 (-1.1%) | 5.31 / 5.31 (+0.0%) | 5.38 / 5.44
(+1.2%) | 6.11 / 6.11 (+0.0%) | 7.58 / 7.66 (+1.1%) | 13.71 / 13.52
(-1.4%) | 137.5 / 137.6 (+0.1%) | 540.7 / 541.1 (+0.1%) |
| 32 | 2 | 5.38 / 5.34 (-0.6%) | 5.38 / 5.34 (-0.6%) | 5.57 / 5.54
(-0.6%) | 6.24 / 6.27 (+0.5%) | 7.74 / 7.73 (-0.1%) | 13.79 / 13.81
(+0.1%) | 142.2 / 142.2 (-0.0%) | 548.9 / 548.6 (-0.1%) |
| 32 | 4 | 5.55 / 5.52 (-0.6%) | 5.48 / 5.57 (+1.6%) | 5.76 / 5.74
(-0.3%) | 6.64 / 6.59 (-0.7%) | 7.94 / 7.97 (+0.4%) | 14.93 / 14.80
(-0.9%) | 150.1 / 149.9 (-0.1%) | 586.9 / 586.7 (-0.0%) |
| 32 | 8 | 5.86 / 5.88 (+0.4%) | 6.02 / 6.05 (+0.5%) | 6.24 / 6.21
(-0.5%) | 7.26 / 7.23 (-0.4%) | 9.18 / 9.12 (-0.7%) | 15.55 / 15.39
(-1.0%) | 158.9 / 159.0 (+0.0%) | 623.5 / 623.7 (+0.0%) |

When `wide_addr` is selected (oversized caches or activations), the
kernel runs the 64-bit build, which costs about what the review measured
(up to ~+0.7 us at small B).

## 🔍 Related Issues

These are findings F5 (int32 kg/corr cache offsets) and F6 (misaligned
g/out token strides) from the KDA output-only contract / memory-safety
audit.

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

  Suggested CI test targets: `tests/kda/test_kda_output_only.py`

New tests in `tests/kda/test_kda_output_only.py`. Each large test skips
when free GPU memory is short, following the `torch.cuda.mem_get_info`
precedent:
- `test_recoverssm_dropin_cache_offsets_past_int32[T=4,16]`: kg and
correction caches built as strided views with a 2^30-element block
stride, so slot 2 starts at element 2^31 (about 12 GB). Results must be
bitwise equal to a run with compact caches.
- `test_output_only_state_pool_past_int32[wy,recurrent]`: a state pool
of about 4 GB, read from its last slot.
- `test_output_only_emit_tokens_past_int32[wy,recurrent]`: dense emit
with `B*T*HV*2K > 2^31` (about 24 GB). The last sequences must be
bitwise equal to a small-batch run.
- `test_recoverssm_dropin_token_stride_validation[q,k,v,g,out]`: pads of
2 and 4 elements raise `ValueError`; a pad of 8 is bitwise equal to the
contiguous run.
- `test_recoverssm_dropin_token_offsets_past_int32[q,k,v,g,beta,out]`:
one as_strided activation (token stride 2^24 for beta, 2^26-8 for the
others) so the last sequence crosses 2^31 / 2^32 elements; bitwise equal
to compact copies. On main, beta faults with an illegal address and
q/k/v/g/out return wrong output.
- A `wide_addr` spy asserts that the oversized tests pick the 64-bit
build and their compact references the 32-bit build.

Results:
- `tests/kda/test_kda_output_only.py`: 67 passed (50 existing + 17 new).
On main, 14 of the 17 new tests fail (the 6 activation-offset tests, the
drop-in cache tests, the WY dense emit test and the stride tests); the 2
`state_pool` tests and the `recurrent` dense emit test pass on main
because the grouped kernel was already 64-bit.
- compute-sanitizer 2027.1 memcheck on the new tests and on all drop-in
tests: 0 memory errors. The only reported item is a torch "selective
recompilation" API warning.

## Reviewer Notes

- The 64-bit math only touches the per-CTA base. The 32-bit per-row
offsets are capped by the new 2^26-element stride check.
- An earlier version folded the head term into the 64-bit base as well.
That hoisted the `pid_hv // (HV // H)` division out of the warp-0-only
load branch and cost +2.5 % at dense T=1, so the head term stays 32-bit.

This PR was prepared with AI assistance (Claude Code): code changes,
tests and measurements.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Output-only KDA decoding now supports 64-bit address calculations when
tensor offsets exceed the 32-bit range.
* **Bug Fixes**
  * Improved handling of large cache and state-pool offsets.
* **Compatibility**
* RecoverSSM validates pointer alignment, token-stride alignment, and
maximum row stride. Invalid configurations raise a `ValueError`; aligned
padded strides remain supported.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [4f2f8ae](https://github.com/flashinfer-ai/flashinfer/commit/4f2f8ae0694f06252bbdc230e7d08d0f4609e723)

- **作者**: Perkz Zheng
- **时间**: 2026-12-09T14:09:12Z
- **提交信息**: feat(prims-ts): unify shared workspaces, scalar/max sizing, and per-run K/V (#10597)

<!-- .github/pull_request_template.md -->

## 📌 Description

Builds on #10583 to unify the PrimTS attention interface around
serving-framework lifecycles: **one persistent shared workspace per
compatible arena**, **scalar per-step `plan()` outside capture**,
**per-layer K/V reuse with uniform `run(..., validate=False)`**, and
**stateless wrappers that can be dropped after CUDA Graph capture**.

### Problem

1. **Per-layer re-preparation & K/V binding (addressed in commit 1,
#10583):** `QTokenKvBlockSparsePagedTSWrapper` previously bound K/V
caches into `prepared_plan`, forcing ~440–560 µs of host re-preparation
on every layer during eager prefill/mixed batches (or complex
per-`(layer, shape)` wrapper caches with capture pinning and manual
workspace suffix slicing).
2. **Non-monotonic split-KV workspace sizing & missing scalar/max
APIs:**
- `get_q_token_kv_block_sparse_workspace_size` only accepted tensors
(forcing callers to build dummy `.expand(...)` tensors and sweep
`(group_size, routes)` externally).
- Decode and dense MLA split-KV scratch drops sharply once `batch_size`
fills the GPU, so sizing at `max_batch_size` can under-allocate smaller
capture buckets.
- `get_prims_ts_batch_decode_workspace_size` required a `qo_indptr`
tensor to size packed Q.
3. **Variable tail-state offset for `split_kv_counter`:**
`DecodeWorkspaceLayout`'s `scratch_reserve` could exceed `2 *
max_active_clusters` on standalone-reducer plans (which never touch
`split_kv_counter`) or small-SM NVFP4 Cluster-2 plans, shifting
tail-anchored zero-at-rest control state across plans sharing one
workspace.
4. **Plan-owned GPU buffers pinned by captured CUDA graphs across other
PrimTS families:** Sparse MLA (`default_cl`, `dummy_indices`,
`dummy_cache`, `default_attention_sinks`), Block-Sparse (route
workspace, offsets, dummy mask, Sage scales, permanent
`captured_plan_states` pinning), and contiguous Context (`empty_i32`, VC
output-scale, variable-window starts, Sage scales) allocated
wrapper-owned GPU tensors that captured graphs dereferenced.

### API Interface Changes

#### 1. Per-run K/V & capture-friendly preparation (QToken &
`PrimsTSBatchDecodePlan`)
- **Breaking (experimental):** `PrimsTSBatchDecodePlan.run(query,
kv_cache, *, out, kv_scale_factors=None, ...)` now requires `kv_cache`
(and `kv_scale_factors` for separate NVFP4 scales) per call;
`PrimsTSBatchDecodePlan` no longer retains K/V cache tensors.
- **`QTokenKvBlockSparsePagedTSWrapper`** keeps its public method
signatures, with improved lifecycle behavior:
- `prepared_plan` no longer binds K/V pointers — one `plan()` per step
serves every layer.
- `run(..., validate=False)` automatically prepares and validates on the
first run after `plan()` and skips validation on subsequent layers.
- First `run()` after `plan()` may run inside CUDA Graph capture
(host-only prep after eager warmup with explicit `out`);
`route_order_counter` moves into the workspace tail.
- **Framework usage before vs. after:**
  ```python
# Before: per-(layer, shape) wrapper cache, manual suffix slicing,
capture pinning
  for layer_idx, (k, v) in enumerate(layer_kv_caches):
      ws = shared_workspace[shared_workspace.numel() - plan_size:]
wrapper = cache[(layer_idx, shape_key)] # never evict captured plans
      wrapper.run(q[layer_idx], (k, v), ..., out=out[layer_idx])

# After: one shared max workspace, one plan() per step, uniform layer
loop
  ws_bytes = get_q_token_kv_block_sparse_max_workspace_size(
      max_num_tokens, max_num_requests, Hq, Hkv, D, page_size,
      block_topk=block_topk, max_seq_len_kv=max_seq_len_kv,
device=device, q_dtype=q_dtype, kv_dtype=kv_dtype, out_dtype=out_dtype,
      kv_block_size=kv_block_size, packed_query=True, split_kv=None,
  )
shared_workspace = torch.zeros(ws_bytes, dtype=torch.uint8,
device=device)

  step_wrapper = QTokenKvBlockSparsePagedTSWrapper()
step_wrapper.plan(..., workspace_buffer=shared_workspace,
packed_query=True)
  for layer_idx, (k, v) in enumerate(layer_kv_caches):
      step_wrapper.run(
q[layer_idx], (k, v), ..., qo_indptr=qo_indptr, out=out[layer_idx],
validate=False
      )
  ```

#### 2. Fixed tail offset & shared-workspace sizing APIs (all additive)

| Family | Interface change |
| --- | --- |
| **QToken-KV-block sparse** | Added scalar overload to
`get_q_token_kv_block_sparse_workspace_size(batch_size, num_qo_heads,
num_kv_heads, head_dim, page_size, *, block_topk, max_seq_len_kv, ...)`
(tensor form preserved); added
`get_q_token_kv_block_sparse_max_workspace_size(...)` (with optional
`max_num_routes` for non-greedy `qo_indptr`). |
| **Paged decode** | Fixed tail `split_kv_counter` reserve (`max(2 *
max_active_clusters, 64)` Int32) with `(1, 1, 1)` counter views for
kernels that never read `split_kv_counter`, single-slice tail zeroing
(`decode_workspace_state_slice`), added `packed_query: bool = False` on
`get_prims_ts_batch_decode_workspace_size`, added
`get_prims_ts_batch_decode_max_workspace_size(...)`, dropped unused
`fixed_q_offsets`, enforced buffer-size checks when `validate=False`,
and added target-device capture guards. |
| **Dense & Sparse MLA** | Added
`get_prims_ts_batch_mla_decode_max_workspace_size(...)` (sweeping past
the split-KV-to-zero drop-off), enforced buffer-size checks when
`validate=False`, added target-device capture guards, and moved sparse
MLA absent-source / default-sink placeholders to synchronized per-device
immutable caches. |
| **Block sparse** | Added
`get_prims_ts_block_sparse_workspace_size(...)`, optional
`workspace_buffer` on `BlockSparseTSWrapper.plan()` /
`BlockSparsePagedTSWrapper.plan()`, cached immutable
`dummy_kv_valid_bits` and `row_route_offsets`, omitted `ready_event` &
permanent `captured_plan_states` pinning when caller owns
`workspace_buffer`, added `release_captured_plans()`, and restored Sage
presence check on `validate=False`. |
| **Contiguous context** | Added
`get_prims_ts_batch_prefill_workspace_size(...)` and optional
`workspace_buffer` on `BatchPrefillTSWrapper.plan()` (for VC
output-scale, monotonic variable-window starts, and Sage prepared
scales), moved `empty_i32` to the per-device immutable constant cache,
and added target-device capture guards on one-shot prefill APIs. |
| **Docs** | Added
[`flashinfer/attention/prims_ts/docs/framework_interface.md`](flashinfer/attention/prims_ts/docs/framework_interface.md)
defining the target framework call structure, shared-workspace layout
compatibility, and per-family alignment matrix. |

### Compatibility Notes
- **Breaking (experimental):** `PrimsTSBatchDecodePlan.run()` now
requires `kv_cache` (from #10583).
- **Additive / backwards-compatible:** All new sizing APIs and
`workspace_buffer` / `packed_query` parameters default to existing
behavior. Existing positional and keyword tensor calls to
`get_q_token_kv_block_sparse_workspace_size(q, k_cache, block_table,
...)` work identically (note: its runtime signature uses `*args` plus
keyword parameters with `@overload` typing).
- **Stricter safety guards:** `validate=False` in
`BatchDecodePagedTSWrapper.plan` and `BatchMLADecodePagedTSWrapper.plan`
now raises `ValueError` on undersized `workspace_buffer`;
`BlockSparseTSWrapper.run(validate=False)` raises `ValueError` on
mismatched `sage` presence; `plan()` / one-shot capture checks inspect
the target device's stream.

## 🔍 Related Issues

- Builds on #10583 (preserves original commit attribution for
@gau-nernst).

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

Suggested CI test targets:
`tests/attention/test_attention_ts_block_sparse.py
tests/attention/test_attention_ts_context.py
tests/attention/test_attention_ts_context_sage.py
tests/attention/test_attention_ts_decode.py
tests/attention/test_attention_ts_features.py
tests/attention/test_attention_ts_mla_decode.py
tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py
tests/attention/test_attention_ts_sage.py
tests/attention/test_attention_ts_sparse_mla.py
tests/attention/test_attention_ts_vc.py
tests/trace/test_fi_trace_template_consistency.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 family (SM100a / SM103a / SM107a)
- CUDA Toolkit: 13.2+ for BF16-Q interleaved NVFP4 cases (others: any)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl` (CuTe DSL)

## 🔬 Experimental Track

<!-- Not an experimental-track PR (existing PrimTS attention APIs in
flashinfer/attention/prims_ts/). -->

## Reviewer Notes

- **Local verification (CPU login host):** `ruff check`, `ruff format
--check`, `python -m py_compile`, `git diff --check`, and host-side
contract/layout verification checks passed on the rebased head
(`pre-commit` and GPU pytest were not available locally and will run via
CI).
- **Commit 1 performance numbers (from #10583, B300, 48-layer eager
prefill):** BF16 `1×512` 20.8 → 2.4 ms (1.5 ms with `validate=False`,
GPU-only 0.8 ms); BF16 `1×2048` 25.0 → 4.2 ms (GPU-only 3.4 ms); FP8
`1×512` @ 32k ctx 21.1 → 7.2 ms (GPU-only 6.3 ms).
- **AI assistance:** Commit 2 and documentation/audit passes were
prepared with Devin and audited with a GPT code-review sub-agent, then
reviewed by the submitter.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added workspace-size and maximum-workspace queries for prefill,
decode, MLA decode, block-sparse, and QToken-KV-block sparse attention.
* Added caller-provided workspace support for selected attention plans.
Decode and sparse plans can use K/V caches and scale factors supplied at
run time.
* Expanded sparse-plan cache rebinding support and CUDA Graph capture
workflows.
* **Documentation**
* Added guidance on workspace sizing, plan lifecycles, CUDA Graph
capture, and sharing workspaces.
* **Bug Fixes**
* Improved validation of workspace capacity, cache compatibility, and
attention configuration.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Perkz Zheng <67892460+PerkzZheng@users.noreply.github.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [f1d6774](https://github.com/flashinfer-ai/flashinfer/commit/f1d6774a7565e5fe4645d80833353ae399ef643a)

- **作者**: Thien Tran
- **时间**: 2026-12-09T07:55:18Z
- **提交信息**: feat(qsa): functional SM12x support for qsa_sparse_paged_attention via the default backend (#10402)

## 📌 Description

This PR enables functional support for `qsa_sparse_paged_attention` on
SM12x (SM120 and SM121) with a stable backend.

Today, a released FlashInfer wheel has no working QSA sparse paged
attention path on SM12x:

- The default implementation refuses any device outside SM80 through
SM90.
- The Cake backend is experimental: it is reached only through
`backend="cake"` or `FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`, and
its kernel sources are not shipped in release wheels yet (#10365).
- Cake serves NVFP4 only, and on SM12x its capability table
(`cake_jit.ARCH_BY_CAPABILITY`, capability-exact) exports 12.0 only, so
SM121 (GB10) is not routed to it.

The default kernel needs nothing beyond what SM12x provides. It only
uses SM80 instructions (`cp.async` with an L2 cache hint, `mma.sync`
m16n8k16 BF16, `prmt` for the software E2M1/E4M3 decode), and its tiles
are sized for the ~100 KB of shared memory per SM that SM86/SM89 have,
which SM12x shares. Three gates kept it off SM12x, and this PR opens
them, plus one compiler workaround:

- `flashinfer/jit/qsa_sparse_paged.py`: JIT arch filter `[8, 9]` → `[8,
9, 12]`.
- `flashinfer/aot.py`: register the module when the AOT targets include
SM120/SM121, so release wheels carry it.
- `flashinfer/sparse.py`: the runtime capability check in the default
backend also accepts major 12.
- `qsa_sparse_paged.cuh`: ptxas before CUDA 13.4 miscompiles `cp.async`
with an L2 cache policy on SM12x (illegal instruction on the NVFP4 path
from 8 rows up, reproduced with CUDA 13.0 on an RTX PRO 6000; the same
bug is worked around in vllm-project/humming#151). On SM12x, builds with
nvcc < 13.4 use plain `cp.async.cg`; all other builds keep the existing
evict-first hint unchanged.

With these, `backend="default"` serves every cache format (NVFP4, FP8,
BF16) on SM120 and SM121. This PR targets correctness and availability,
not SM12x-specific performance. Cake remains the experimental opt-in on
12.0.

Without `FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`,
`backend="auto"` on 12.x now takes the default backend instead of
raising, since automatic selection considers only stable backends
without the opt-in. With the opt-in, 12.0 still selects Cake; 10.x is
unchanged.

NVFP4 needs ~48 KB of shared memory per CTA, so it keeps 2 CTAs/SM as on
SM89; FP8 and BF16 fit one CTA within the 99 KB per-block limit.

Docs, docstrings, the Cake README, test gates and the trace example (now
`backend="default"`) are updated to match.

## 🔍 Related Issues

- Experimental tracking for the QSA sparse paged attention: #6803
- Cake QSA sources in release wheels: #10365 (independent; Cake remains
the 12.0 opt-in route)

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run on the changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting point for `@flashinfer-bot run
<targets>` / `/bot run <targets>`, reviewers may adjust):
`tests/attention/test_qsa_sparse_paged_attention.py
tests/attention/test_qsa_sparse_attention.py
tests/experimental/test_cake_qsa_nvfp4_api.py`

Validation:

- RTX PRO 6000 (SM120), `FLASHINFER_CUDA_ARCH_LIST=12.0f`:
`tests/attention/test_qsa_sparse_paged_attention.py` 46 passed with CUDA
12.9 (no-hint path) and 46 passed with CUDA 13.4 (hint path).
- H100 (SM90), CUDA 12.9, unchanged SM90 code: the NVFP4 cases of the
same file pass (15 passed).
- GB10 (SM121), CUDA 13.0 (no-hint path): the same file, 46 passed with
`FLASHINFER_CUDA_ARCH_LIST=12.1a` and 46 passed with `12.0f`.
- `tests/experimental/test_cake_qsa_nvfp4_api.py` on CPU: 14 passed, 6
skipped (device-only).
- NVFP4 decode, 24 query / 2 KV heads, full 2051-token selection, RTX
PRO 6000, CUDA 12.9, CUDA-event timing, single run per point (µs). Not a
performance claim: it shows the default backend is in the same range as
Cake.

  | rows | 1 | 8 | 32 | 128 | 512 |
  | --- | --- | --- | --- | --- | --- |
  | `default` | 12.1 | 14.2 | 24.5 | 77.7 | 215.0 |
  | `cake` | 10.9 | 14.2 | 32.8 | 76.7 | 217.9 |

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM120 or SM121 to exercise the new path;
SM80/SM89/SM90 for regression
- CUDA Toolkit: any that targets sm_120a / sm_121a (12.8+ / 12.9+)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## Reviewer Notes

- #10119 changes the same kernel's merge-kernel launch bounds; the two
changes compose, but whichever lands second should re-check SM12x
register counts.

This PR was prepared with Claude Code (Claude Opus 5.5) and reviewed by
the submitter.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
  * QSA sparse paged attention now supports SM12x GPUs.
* NVFP4 automatic backend selection uses the default implementation on
supported 12.x devices unless experimental auto-backend selection is
enabled. With opt-in, compatible 10.x and 12.x devices can use the Cake
backend.
* **Documentation**
* Updated guidance clarifies GPU support and automatic backend
selection, including experimental opt-in requirements.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Perkz Zheng <67892460+PerkzZheng@users.noreply.github.com>

### [8b00284](https://github.com/flashinfer-ai/flashinfer/commit/8b002849d1a57056e53f81a93b6967786c45d6fb)

- **作者**: eigen
- **时间**: 2026-12-09T03:42:47Z
- **提交信息**: perf(mla): add one-split direct-output Blackwell BF16 sink decode (mla_bf16_splitkv_direct) (#10581)

The Cake backend for `trtllm_batch_decode_with_kv_cache_mla` on
Blackwell has eight variants:

- BF16 page-32/64 value-split decode
- the BF16 split-KV route with its reducers
- the BF16 one-split direct-output sink decode route
(`mla_bf16_splitkv_direct`)
- BF16 small-batch decode
- BF16 CLC decode for large batches
- FP8 page-32 decode
- the FP8 page-64 producers and split reducers
- a generic tail for other shapes

This PR adds the BF16 one-split direct-output variant
(`mla_bf16_splitkv_direct`, program
`cake_trtllm_mla_blackwell_fc05888047d534767968`) for wide BF16 decode
requests with attention sinks (`>= 38` query rows on SM100a / B200, `>=
39` query rows on SM103a / GB300, page size 32 or 64, across all KV
lengths). At one split per query row, it applies the sink factor and
`bmm2_scale` in the mainloop epilogue and writes `O` directly with no
partial scratch buffer and no reducer launch. It does not change the
`backend="auto"` offer table.

Speedups against Cake on `main` (`mla_bf16_vhalf`, after #10526):

- **B200 (sm_100a):** 92 touched shapes measured across KV 128–16384.
Geomean speedup 1.393x (range 1.254x–1.628x). Summed time drops from
8.871 ms to 6.177 ms (1.44x; fastest non-Cake 6.582 ms, 1.186x geomean
faster than fastest non-Cake). 0 regressions.
- **GB300 (sm_103a):** 92 touched shapes measured across KV 128–16384.
Geomean speedup 1.347x (range 1.196x–1.562x). Summed time drops from
7.620 ms to 5.495 ms (1.39x; fastest non-Cake 5.967 ms, 1.201x geomean
faster than fastest non-Cake). 0 regressions.

The other Cake variants of this kernel are BF16 value-split, BF16
split-KV, BF16 small-batch, BF16 CLC, FP8 page-32, the FP8 page-64
producers/reducers and the generic tail. The family ships on `sm_100a`
(B200) and `sm_103a` (GB300).

**Measurement setup.**

- B200: NVIDIA B200 (sm_100a, 148 SMs), driver 580.82.07, CUDA 13.5 JIT
(nvcc V13.5.37), torch 2.14.1+cu130.
- GB300: NVIDIA GB300 (sm_103a, 152 SMs), driver 580.167.08, CUDA 13.5
JIT (nvcc V13.5.37), torch 2.14.1+cu130.
- Both: same-node alternating A/B against Cake `mla_bf16_vhalf` (`main`
after #10526) with `backend="cake"`. Times are the CUPTI kernel span
over CUDA-graph replay, with L2 flushed before every iteration (cold
L2). Each value is the median over 6 rounds of 3 reps each.

Column meanings:

- `lengths`: `uniform` = full KV length; `varied` = mixed lengths across
batch; `short` = random lengths in KV/8..KV/4; `padded` = includes
zero-length rows; `+ sinks` = attention sinks passed.
- `fastest non-Cake`: the minimum of explicitly tuned `trtllm-gen` and
`cute-dsl` on the same GPU and rounds.
- `speedup vs main`: `main / this PR`. A value > 1x means this PR is
faster.

**B200 (sm_100a)**

| dtype | page | batch | q | KV len | lengths | main (us) | this PR (us)
| fastest non-Cake (us) | speedup vs main |
| --- | --- | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| BF16 | 32 | 38 | 1 | 128 | uniform + sinks | 11.552 | 8.800 | 12.160 |
1.313x |
| BF16 | 32 | 38 | 1 | 1024 | uniform + sinks | 29.424 | 20.608 | 24.736
| 1.428x |
| BF16 | 32 | 38 | 1 | 8192 | uniform + sinks | 164.256 | 105.648 |
112.512 | 1.555x |
| BF16 | 32 | 48 | 1 | 256 | uniform + sinks | 15.439 | 11.008 | 14.928
| 1.403x |
| BF16 | 32 | 48 | 1 | 4096 | uniform + sinks | 88.816 | 59.872 | 65.615
| 1.483x |
| BF16 | 32 | 24 | 2 | 128 | varied + sinks | 12.040 | 8.880 | 12.000 |
1.356x |
| BF16 | 32 | 24 | 2 | 2048 | varied + sinks | 43.008 | 30.400 | 34.239
| 1.415x |
| BF16 | 32 | 64 | 1 | 512 | padded + sinks | 20.144 | 14.160 | 17.184 |
1.423x |
| BF16 | 64 | 64 | 1 | 256 | uniform + sinks | 15.840 | 11.792 | 15.600
| 1.343x |
| BF16 | 64 | 64 | 1 | 2048 | uniform + sinks | 50.448 | 37.072 | 40.239
| 1.361x |
| BF16 | 64 | 64 | 1 | 1024 | short + sinks | 16.128 | 12.144 | 16.000 |
1.328x |
| BF16 | 32 | 128 | 1 | 128 | uniform + sinks | 20.625 | 15.152 | 20.112
| 1.361x |
| BF16 | 32 | 128 | 1 | 512 | uniform + sinks | 37.615 | 27.105 | 30.768
| 1.388x |
| BF16 | 32 | 128 | 1 | 2048 | uniform + sinks | 105.632 | 71.256 |
76.768 | 1.482x |
| BF16 | 32 | 128 | 1 | 16384 | uniform + sinks | 818.385 | 542.600 |
552.288 | 1.508x |
| BF16 | 32 | 256 | 1 | 128 | uniform + sinks | 33.489 | 25.856 | 30.720
| 1.295x |
| BF16 | 32 | 256 | 1 | 1024 | uniform + sinks | 105.640 | 78.768 |
83.888 | 1.341x |
| BF16 | 32 | 256 | 1 | 16384 | uniform + sinks | 1518.792 | 1121.369 |
1114.976 | 1.354x |

**GB300 (sm_103a)**

| dtype | page | batch | q | KV len | lengths | main (us) | this PR (us)
| fastest non-Cake (us) | speedup vs main |
| --- | --- | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| BF16 | 32 | 39 | 1 | 128 | uniform + sinks | 10.784 | 8.160 | 11.392 |
1.322x |
| BF16 | 32 | 39 | 1 | 1024 | uniform + sinks | 26.480 | 19.104 | 23.344
| 1.386x |
| BF16 | 32 | 39 | 1 | 8192 | uniform + sinks | 149.912 | 99.448 |
107.792 | 1.507x |
| BF16 | 32 | 48 | 1 | 256 | uniform + sinks | 14.240 | 10.400 | 14.000
| 1.369x |
| BF16 | 32 | 48 | 1 | 4096 | uniform + sinks | 81.088 | 56.480 | 62.480
| 1.436x |
| BF16 | 32 | 24 | 2 | 128 | varied + sinks | 11.104 | 8.224 | 11.552 |
1.350x |
| BF16 | 32 | 24 | 2 | 2048 | varied + sinks | 38.368 | 28.576 | 32.640
| 1.343x |
| BF16 | 32 | 64 | 1 | 512 | padded + sinks | 18.096 | 13.216 | 16.832 |
1.369x |
| BF16 | 64 | 64 | 1 | 256 | uniform + sinks | 14.272 | 10.848 | 14.320
| 1.316x |
| BF16 | 64 | 64 | 1 | 2048 | uniform + sinks | 44.656 | 34.688 | 38.832
| 1.287x |
| BF16 | 64 | 64 | 1 | 1024 | short + sinks | 14.528 | 11.024 | 14.240 |
1.318x |
| BF16 | 32 | 128 | 1 | 128 | uniform + sinks | 19.264 | 14.144 | 19.488
| 1.362x |
| BF16 | 32 | 128 | 1 | 512 | uniform + sinks | 34.312 | 25.776 | 30.496
| 1.331x |
| BF16 | 32 | 128 | 1 | 2048 | uniform + sinks | 90.680 | 67.968 |
74.768 | 1.334x |
| BF16 | 32 | 128 | 1 | 16384 | uniform + sinks | 671.288 | 456.160 |
475.192 | 1.472x |
| BF16 | 32 | 256 | 1 | 128 | uniform + sinks | 31.616 | 24.272 | 29.168
| 1.303x |
| BF16 | 32 | 256 | 1 | 1024 | uniform + sinks | 91.696 | 76.640 |
80.288 | 1.196x |
| BF16 | 32 | 256 | 1 | 16384 | uniform + sinks | 1284.223 | 935.696 |
960.224 | 1.372x |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a direct one-split attention path for supported Blackwell
devices and BF16 requests with sinks, subject to sequence-length,
query-row, and output-alignment requirements. The path writes results
without an intermediate reduction; requests that don’t meet its criteria
continue through existing dispatch options.
* Expanded coverage for direct-path selection, output correctness, sink
scaling, and handling of empty or padded rows.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [24214cf](https://github.com/flashinfer-ai/flashinfer/commit/24214cf520e1a17bd7667dcd8a596cd35ed0bc01)

- **作者**: Adrian
- **时间**: 2026-12-09T02:56:47Z
- **提交信息**: test: declare missing multi-GPU and multi-node requirements (#10557)

<!-- .github/pull_request_template.md -->

## 📌 Description

After #10245, distributed test routing and GPU reservations depend on
`gpu_resources`. Several existing tests still only had skip conditions
or isolation markers, leaving their distributed paths undiscovered or
their second device hidden by a one-GPU allocation.

Add the missing per-case/module declarations for MPI, torchrun,
self-launching IPC, and two-device tests. Keep ordinary cases unmarked,
including the CPU variant of mixed metadata validation; give Kimi
execution tests separate single-rank and two-rank fixture parameters
while keeping local flag validation single-rank. Declare the existing
SM90/SM120 two-host layouts and retain the SM120 opt-in.

Move MNNVL DCP workspace allocation into a module-scoped fixture so
collection reads metadata before GPU allocation. Extend the declaration
audit to detect subprocess torchrun and unmarked hard
device-guard/external-rank cases, allowing optional two-GPU paths with
CPU fallbacks. Dynamic-FP8 MPI cases use two GPUs/ranks; DCP LSE keeps
four ranks to avoid ambiguous two-head layouts.

The newly scheduled suites also expose stale test setup: update
unified-workspace arguments and negative expectations, let IPC
subprocesses inherit real output descriptors and select their PyTorch
CUDA device explicitly before object collectives. The FP8 reference and
comparison fixes are now supplied by #10577, merged into main; this PR
only adds the dynamic suite's MPI resource declarations. DCP tests check
NCCL >=2.29; the C++ extension now checks device support plus that
version directly because released PyTorch 2.13 does not define
`NCCL_HAS_DEVCOMM`, even with NCCL 2.29.7. A follow-up helper uses
`get_window_offset()` when available and falls back to legacy
`get_offset()`, preserving the different window layouts.

Rebased onto main `7ca006e16` including merged #10577; the original
changes remain one commit; separate follow-up commits fix PyTorch
window-offset API compatibility and detect support for named NCCL
communicator lookup/registration at compile time. Older managers compile
and report the unsupported operation clearly; newer managers retain
named communicator reuse. The audit additionally covers guarded
self-launchers and declares the omitted 4/8-GPU TP-finalize and two-GPU
CFT cases.

## 🔍 Related Issues

Follow-up to #10245.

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

- Rebased-tree declaration audit and marker-selection checks: 19 passed.
The audit first reproduced the two omitted self-launcher declarations,
then passed after marking them.
- Eight real unified-API negative validation cases passed on CPU without
a kernel launch. Version-boundary checks cover NCCL 2.28/2.29/2.30.
- The rebase preserves #10577's shared FP8 comparison and
precision-matched references. The dynamic FP8 test diff now contains
only its two resource markers.
- Preprocessing the released PyTorch 2.13 capability header reproduced
the erroneous unsupported DCP branch with NCCL2.29.7. The corrected C++
guard enables2.29.7/2.30 and rejects2.28.
- The actual IPC subprocess arguments reproduce the captured-stream
failure on the previous commit; inherited output descriptors pass the
same pytest-capture harness.
- Extracted real resource decorators, fixture parameters, and the
existing one-sided case matrix collected without CUDA imports: 1,207
items, 196 declared and 1,011 ordinary.
- Follow-up offset compatibility fix: compile-tested the production
C++20 helper against the released/modern API shapes. It preserves a
nonzero legacy data offset and a distinct modern signal-pad prefix; the
original direct call reproduces the missing-member failure. Full AOT/GPU
execution requires CI.
- Named communicator compatibility: reproduced the old-manager
missing-overload compilation failure; compiled the production helper
against legacy and modern API shapes, checking the unsupported path,
creation, registration, reuse and group isolation.
- Last scoped run: eight AOT builds, CPU and pre-commit passed; H100 had
123 passed, 140 skipped and three dynamic-FP8 rounding failures. That
run predates merged #10577; targeted CI is requested again for the
rebased head.
- After rebasing onto merged #10577: the declaration audit passed all 4
cases and the upstream FP8 helper regressions passed all 13 cases.
Legacy/modern communicator compile checks and all changed-file hooks
passed.
- IPC follow-up: explicitly select the PyTorch CUDA device after the
CUDA Runtime device call, matching Jingfan-Sun's cu134 finding.
Changed-file hooks passed; local multi-GPU execution is unavailable and
the test is included in the new scoped CI request.
- Changed-file hooks (including clang-format), whitespace and guard
checks passed.
- Earlier full host suite: 411 passed, 3 skipped, 136 subtests passed, 5
failures reproduced on the then-current main (system Python dependencies
and an existing standalone-import check). Full distributed validation
remains pending CI.


- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/infra/test_sharding/test_gpu_resource_declarations.py
tests/utils/test_create_ipc_buffer.py
tests/attention/test_fast_decode_plan_device.py
tests/comm/test_allreduce_negative.py
tests/comm/test_mnnvl_dcp_alltoall.py tests/comm/test_dcp_lse_reduce.py
tests/comm/test_trtllm_mnnvl_allreduce_dynamic_fp8_quant.py
tests/moe_ep/test_sm90_push_fp8_backend.py
tests/comm/test_tp_moe_finalize_rmsnorm.py
tests/moe_ep/test_nvlink_one_sided.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM90 for Hopper EP; SM100/SM103 for Kimi; SM120 for
RDMA/multihost; other two-device cases retain their existing
architecture guards.
- CUDA Toolkit: retain each target’s existing toolkit requirements; SM90
EP requires 12.8+.
- Environment variables: FLASHINFER_TEST_MEGAMOE_SM120_MULTIHOST=1 for
the existing SM120 multihost opt-in; MPI/torchrun rank environments
supplied by the launcher.
- Optional packages that must be installed for the tests to run rather
than skip:
mpi4py/MPI for MPI targets; each kernel suite retains its existing
optional dependencies. DCP LSE execution requires NCCL >=2.29 with
device-communicator support; multi-host paths additionally require the
existing NCCL GIN/RDMA setup.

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

The diff spans test modules because device requirements belong to
individual cases. GPU kernels are unchanged; the DCP compile guard and
PyTorch API compatibility are corrected; FP8 numerical checks come from
merged #10577 on main. The existing multi-node executor supports one
rank/GPU per host; the marked two-host, multi-GPU-per-host layouts still
need a suitable external torchrun launch (executor expansion is outside
this PR). Experimental suites excluded from default collection are
outside this follow-up.

Implementation and validation used AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved distributed LSE reduction compatibility with newer NCCL
versions and differing PyTorch window-offset APIs.
* **Tests**
* Declared GPU resource requirements for multi-device and distributed
tests, including tests targeting specific GPU architectures.
* Expanded checks to identify tests that need explicit GPU resource
declarations.
* Updated distributed test configurations for multi-GPU and multi-node
runs, including additional execution sizes and launcher settings.
* Updated test coverage and resource declarations across attention,
communication, GEMM, MoE, and utility areas.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [dbae2a1](https://github.com/flashinfer-ai/flashinfer/commit/dbae2a1efa21d41842bfb4d1abc2405dfb5d7fdc)

- **作者**: feih-nv
- **时间**: 2026-12-09T02:05:24Z
- **提交信息**: fix(moe): bound pre-quant scale rows when kProcessRows > 1 (#10551)

<!-- .github/pull_request_template.md -->

## 📌 Description

Port the row-bound and `int64_t` offset fix from TensorRT-LLM `#23011`
(`c5035e8197a0`) into
`csrc/nv_internal/tensorrt_llm/kernels/preQuantScaleKernel.cu`:

- When `rows * cols >= 2048 * 2048`,
`apply_per_channel_scale_kernel_launcher` selects `kProcessRows` in `{4,
8, 16}`. `apply_per_channel_scale` previously checked `blockIdx.x *
kProcessRows < validRows` only at block entry, so the tail CTA read and
wrote up to `kProcessRows - 1` out-of-bounds rows past `rows` (or past
`*num_valid_tokens_ptr`).
- Check `firstRow + i >= validRows` inside the `kProcessRows` loop and
compute `firstRow * cols` and `i * cols` in `int64_t` to prevent 32-bit
signed overflow at `>= 2^31` elements.
- Add direct row-bound / `num_valid_tokens_ptr` canary regression tests
across `kProcessRows = 4, 8, 16` and `(fp16->fp16, bf16->bf16,
bf16->fp8_e4m3fn)`, plus a `kProcessRows = 4` tail shape in
`W4A8_CORRECTNESS_CONFIGS`.

## 🔍 Related Issues

Ported from https://github.com/NVIDIA/TensorRT-LLM/pull/23011
(`c5035e8197a0`).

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
reviewers may adjust): `tests/moe/test_trtllm_cutlass_fused_moe.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM90 and SM100+
(`test_prequant_scale_kernel_row_bounds` runs on SM90/SM100+;
`test_moe_w4a8_hopper_correctness` runs on SM90)
- CUDA Toolkit: any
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

- FlashInfer's `apply_per_channel_scale` only carries the shared
`per_channel_scale` signature (no `expert_first_token_offset`
parameter), so only the row-bound and `int64_t` offset hunk of
TensorRT-LLM `#23011` applies.
- Verified locally on B200 (SM100):
- Before fix: `compute-sanitizer --tool memcheck` reported out-of-bounds
16-byte global reads and writes on `(rows=1025, cols=4096)`
(`kProcessRows=4`).
- After fix: `compute-sanitizer --tool memcheck` reports `0 errors`, and
`pytest -v tests/moe/test_trtllm_cutlass_fused_moe.py -k
test_prequant_scale_kernel_row_bounds` passes `9/9`.
- Prepared with AI assistance.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved per-channel scaling for partial row groups and dynamic
valid-token counts, helping prevent writes beyond valid output rows.

* **Tests**
* Added coverage for partial-tail token counts and verified that rows
beyond the valid range remain unchanged.
  * Expanded W4A8 correctness testing to include a 4097-token case.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [5262846](https://github.com/flashinfer-ai/flashinfer/commit/5262846cac266137e4e3ef354a8a4678b658dddb)

- **作者**: ranx2026
- **时间**: 2026-12-09T02:01:00Z
- **提交信息**: fix(windows): load nvcuda.dll for ctypes CUDA driver calls (#10379)

<!-- .github/pull_request_template.md -->

## 📌 Description

On native Windows three call sites load the CUDA driver library through
`ctypes.CDLL("libcuda.so.1")`. Windows ships the driver API as
`nvcuda.dll`, so each load raises `FileNotFoundError: Could not find
module 'libcuda.so.1' (or one of its dependencies)`.

- `flashinfer/kda_kernels/ptx/static_runtime.py`, `_image_kind`: the
driver version read that chooses between the driver's PTX JIT and a
ptxas-assembled cubin. Every case of
`tests/kda/test_recurrent_kda_ptx.py` errors in its module fixture.
- `tests/attention/test_cake_fused_qk_rope_append_pdl.py`,
`_graph_edges`: the `cuGraphGetEdges_v2` call behind the two tests that
read a captured CUDA graph.
- `tests/moe/test_cake_warp_decode_pdl_gpu.py`, `_graph_edges`: the same
call behind `test_first_kernel_launch_dependency`.

Each site now loads `nvcuda.dll` on `win32` and `libcuda.so.1`
elsewhere. The driver functions (`cuDriverGetVersion`,
`cuGraphGetEdges_v2`) and their arguments are unchanged.

## 🔍 Related Issues

Part of the native Windows arm64 support work; follows #8431 and #9711.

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
Two test helpers change; no new test, because the three existing files
exercise the three loads.
      Native Windows, SM103 GPU, before and with this change:
- `tests/kda/test_recurrent_kda_ptx.py`: 52 errors at setup; with the
loader change 46 passed, 6 skipped.
The two numbers come from main at 253986e; the 6 skips need the optional
`fla` reference package.
- `tests/attention/test_cake_fused_qk_rope_append_pdl.py`: 50 failed, 75
passed, 1 skipped; with this change: 125 passed, 1 skipped.
- `tests/moe/test_cake_warp_decode_pdl_gpu.py`: 3 failed, 6 passed; with
this change: 9 passed.
Linux and WSL2 results do not change: each call keeps `libcuda.so.1`
there.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: not required; the change is three library-name expressions.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/kda/test_recurrent_kda_ptx.py
tests/attention/test_cake_fused_qk_rope_append_pdl.py
tests/moe/test_cake_warp_decode_pdl_gpu.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM103 for the KDA target; SM100 or SM103 for the two
PDL targets
- CUDA Toolkit: any; the KDA target needs `ptxas` only when the driver
cannot JIT its PTX
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
`tvm_ffi` for the KDA target, `fla` for 6 of its cases, `cuda.bindings`
for the graph-edge cases of the two PDL targets

The `nvcuda.dll` branch is taken on Windows only; on Linux and WSL2 each
call keeps `libcuda.so.1`.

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

- On Linux and WSL2 each call is the previous one,
`ctypes.CDLL("libcuda.so.1")`.
- `nvcuda.dll` is the driver API library of Windows, the counterpart of
`libcuda.so.1`; it is not the CUDA runtime library.
- 64-bit Windows has one calling convention, so `ctypes.CDLL` serves
both platforms.
- `static_runtime.py` already imports `sys`; the two test files gain
`import sys`.
- The two `_graph_edges` helpers stay separate copies, as they are on
main.
- Scope: the three call sites whose tests fail on native Windows.
- Not changed here: the by-name loads of the driver library in
`flashinfer/mla/cake_dsv4.py` and under `flashinfer/experimental/` and
`tests/experimental/`.
- The load in `flashinfer/mla/cake_dsv4.py` is a probe that returns
`None` when the library does not load.
- **Verified, Linux**: an SM103 GPU at upstream main 0c1a3ac, each
target without and with this change; no case fails.
- `tests/kda/test_recurrent_kda_ptx.py`: 46 passed, 6 skipped, the same
in both.
- `tests/moe/test_cake_warp_decode_pdl_gpu.py`: 9 passed, the same in
both.
- `tests/attention/test_cake_fused_qk_rope_append_pdl.py`: 125 passed, 1
skipped, the same in both.
- **AI assistance**: AI-assisted implementation and validation.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved CUDA driver loading on Windows by using the platform’s driver
library. This supports consistent runtime behavior and GPU test setup
across Windows and other platforms.
* Driver-version detection and the selection between driver PTX JIT and
assembled cubins remain unchanged.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [fa4772a](https://github.com/flashinfer-ai/flashinfer/commit/fa4772af04fb744feb65ffe0860312b4e38e21ef)

- **作者**: ranx2026
- **时间**: 2026-12-09T01:59:53Z
- **提交信息**: fix(moe_ep): stop the NCCL-EP mask probe raising on Windows (#10374)

## 📌 Description

On native Windows, `_MaskFfi()` raises a `TypeError` instead of
reporting that the NCCL-EP mask API is absent; Linux is unchanged.

- **What fails**:
`tests/cpu/moe_ep/nccl_ep/test_mask_ffi.py::TestSymbolBinding::test_no_library_degrades_quietly`,
one of the 18 cases of the file.
- The case builds `_MaskFfi()` with no library and expects no exception.
  - Error: `TypeError: LoadLibrary() argument 1 must be str, not None`.
- **Cause**: `_resolve_libnccl_ep` first probes the process-global
namespace with `ctypes.CDLL(None)`.
- On POSIX, `CDLL(None)` opens the running process. On Windows it calls
`LoadLibrary(None)` and raises `TypeError`.
- The probe caught only `OSError` and `AttributeError`, so the error
left a constructor documented as never raising.
- **Change**: the probe also catches `TypeError`, in
`flashinfer/moe_ep/backends/split/comm/nccl_ep/_mask_ffi.py`.
- Windows then continues with the library lookup of step 2, like a POSIX
host whose process namespace lacks the symbols.
- With no NCCL-EP library to load, the lookup returns `None` and the
shim reports `available = False`.
- **Linux is unchanged**: on POSIX `ctypes.CDLL(None)` accepts `None`
and a missing symbol raises `AttributeError`, so the probe never raises
`TypeError` there.
- **A second site of the same pattern**: #9478 fixed the module-level
`ctypes.CDLL(None)` of `flashinfer/cake_ulysses_backend/cake_backend.py`
and listed this call as not touched.

## 🔍 Related Issues

Part of the Windows arm64 (native) support work; follows #8431 and
#9478.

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
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: not required; one except clause in one module.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/moe_ep/nccl_ep/test_mask_ffi.py
tests/cpu/moe_ep/test_fault_tolerance_api.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: any; the two test files use no GPU.
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
  none

The new `except` branch is reached on a native Windows host only; on
Linux both files pass without and with the change.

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

- **Observed on Windows 11 arm64 workstations**:
`tests/cpu/moe_ep/nccl_ep/test_mask_ffi.py` goes from 1 failed and 17
passed to 18 passed.
- The runs: SM103 GPU at main `637f9c5`, SM120 GPU at main `b37daec`,
each without and then with the change.
- `tests/cpu/moe_ep/test_fault_tolerance_api.py` passes its 19 cases in
all four runs.
- **Observed on Linux**, main at `637f9c5`: both files give the same
result per case without and with the change.
- **No test change**: the existing case
`test_no_library_degrades_quietly` covers the path and fails on Windows
without the change.
- **One code path**: no platform branch is added. A guard on `os.name`
around the probe gives the same result with a larger diff.
- **Callers**: `supports_fault_tolerance("nccl_ep")` returns `False`
before the shim when `nccl.ep` is not importable.
- On such a host only a direct `_MaskFfi()` or `mask_ffi()` call reaches
the probe.
- **Step 2 on Windows**: a named load such as
`ctypes.CDLL("libnccl_ep.so")` raises `FileNotFoundError`, a subclass of
the `OSError` that step 2 already handles.
- **Not touched**:
`tests/experimental/b12x/sequence/test_ple_embedding.py` calls
`ctypes.CDLL(None, use_errno=True)` behind a `/dev/shm` skip, so Windows
never reaches the call.
- **AI assistance**: AI-assisted implementation and validation.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved compatibility on platforms where the initial native-library
check raises an error. The library lookup can now continue through its
fallback steps, helping prevent this platform-specific issue from
interrupting mask-related functionality.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [7c9805e](https://github.com/flashinfer-ai/flashinfer/commit/7c9805e98c3ce89db1f2261d5b7ef9ba4cb963da)

- **作者**: Adrian
- **时间**: 2026-12-09T01:38:22Z
- **提交信息**: ci: retain bot gate failure diagnostics in job logs (#10586)

<!-- .github/pull_request_template.md -->

## 📌 Description

An unknown GPU-impact verdict currently leaves only a generic verdict in
the job log; its detailed GitHub check can later be overwritten by
another evaluation. Log bounded, credential-redacted JSON with the PR
number, verdict, analysis reason and retry errors before the existing
terminal verdict. Preserve the current merge-gate policy.

## 🔍 Related Issues

CI test reliability and diagnostics; no separate issue linked.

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
- [x] Affected tests pass (validation below).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: focused CPU validation is sufficient for this change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): None: infrastructure unit tests live under
`scripts/infra/tests/`. Run `python -m pytest -q
scripts/infra/tests/test_check_bot_run_request.py` directly.

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: none; CPU-only
- CUDA Toolkit: no GPU execution required
- Environment variables: none beyond normal CPU test setup
- Optional packages that must be installed for the tests to run rather
than skip:
  pytest; all remote calls are mocked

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

68 bot-gate tests passed, including regressions for retained retry
errors, credential redaction, bounded output and workflow-command
injection. Changed-file pre-commit hooks, including guardword checks,
passed.

Diagnostics improve future failure evidence; they do not change an
unknown verdict into a passing gate or establish why earlier unknown
verdicts occurred.

Prepared with Codex; the changes and validation were reviewed locally.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Improvements**
* When pull request analysis ends with an unknown result or an evidence
error, diagnostic details are now printed to help clarify the outcome.
The output includes the pull request number, verdict, a shortened
summary, and available analysis-attempt details. Credentials are
redacted, and the diagnostic is limited in length. Other result types do
not produce this diagnostic.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [a11383c](https://github.com/flashinfer-ai/flashinfer/commit/a11383cd83b3676d900425cfc1074f53c86739ac)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-09T01:37:54Z
- **提交信息**: bump version to 0.7.8 (#10588)

<!-- .github/pull_request_template.md -->

## 📌 Description

Bump version to 0.7.8 for release. `release-v0.7.8` is cut from main at
8d619acdd; this PR changes only `version.txt`, so main moves to 0.7.8
and nightlies order above 0.7.7.

## 🔍 Related Issues


https://github.com/flashinfer-ai/flashinfer/issues?q=is%3Aopen+label%3Av0.7.8

## Reviewer Notes

**API changes review**

API changes since `v0.7.6.post1`, using `scripts/list_apis.sh` on main
at 8d619acdd. The baseline is `v0.7.6.post1` because `v0.7.7` is not
released yet; this will be refreshed against `v0.7.7` after it ships.

```diff
diff -u \
  <(scripts/list_apis.sh -d -p --ref v0.7.6.post1) \
  <(scripts/list_apis.sh -d -p)
--- /dev/fd/63	2026-12-09 00:35:55.820377717 +0000
+++ /dev/fd/62	2026-12-09 00:35:55.821377712 +0000
@@ -127,29 +127,37 @@
     output_dtypes: Optional[Tuple[torch.dtype, ...]] = None,
     batch_sizes: Optional[Sequence[int]] = None,
 ) -> None:
-class FP8MQATopKWrapper:
-    @flashinfer_api
-    def plan(
-        self,
-        qo_indptr: torch.Tensor,
-        kv_indptr: torch.Tensor,
-        *,
-        num_query_rows: int | None = None,
-        next_n: int | None = None,
-        host_length_hints: tuple[torch.Tensor, torch.Tensor] | None = None,
-    ) -> None:
-
+class SparseMLAPlan:
     @flashinfer_api
     def run(
         self,
-        q: torch.Tensor,
-        weights: torch.Tensor,
-        k: torch.Tensor,
+        query: torch.Tensor,
+        kv_cache: torch.Tensor,
+        indices: torch.Tensor,
+        lengths: torch.Tensor,
         *,
-        k_scale: torch.Tensor,
-        out: torch.Tensor | None = None,
-        q_scale: torch.Tensor | None = None,
-    ) -> torch.Tensor:
+        out: Optional[torch.Tensor] = None,
+        lse: Optional[torch.Tensor] = None,
+        return_lse: bool = False,
+        softmax_scale: Optional[Scale] = None,
+        output_scale: Optional[Scale] = None,
+        validate: bool = True,
+    ):
+
+[Global Functions]
+@flashinfer_api
+def plan(
+    device,
+    num_qo_heads: int,
+    *,
+    q_dtype: torch.dtype,
+    qk_rope_head_dim: int,
+    softmax_scale: Scale,
+    output_scale: Scale = 1.0,
+) -> SparseMLAPlan:
+
+
+
 
 [Global Functions]
 @flashinfer_api
@@ -230,6 +238,7 @@
     output_state_indices: Optional[torch.Tensor] = None,
     rand_seed: Optional[torch.Tensor] = None,
     philox_rounds: int = 10,
+    lower_bound: Optional[float] = None,
 ) -> tuple[torch.Tensor, torch.Tensor]:
 class MiniMaxH3Mxfp8PreAttention:
     @flashinfer_api(trace=minimax_h3_mxfp8_pre_attention_trace)
@@ -876,10 +885,19 @@
     @flashinfer_api
     def checkpoint_restore(self, comm_backend: CommBackend) -> None:
 
+class SpecializedAllReduceFusionWorkspace(AllReduceFusionWorkspace):
+    @flashinfer_api
+    def checkpoint_prepare(self) -> None:
+
+    @flashinfer_api
+    def checkpoint_restore(self, comm_backend: CommBackend) -> None:
+
 [Global Functions]
 @flashinfer_api
 def create_allreduce_fusion_workspace(
-    backend: Literal["trtllm", "mnnvl", "mnnvl-cutedsl", "auto"] = "auto",
+    backend: Literal[
+        "trtllm", "mnnvl", "mnnvl-cutedsl", "specialized", "auto"
+    ] = "auto",
     world_size: int = None,
     rank: int = None,
     max_token_num: int = None,
@@ -905,6 +923,29 @@
 ) -> AllReduceFusionWorkspace:
 
 
+    world_size: int,
+    rank: int,
+    max_token_num: int,
+    hidden_dim: int,
+    dtype: torch.dtype,
+    comm_backend: Optional[CommBackend],
+    group: Optional[ProcessGroup],
+) -> str:
+
+
+    backend: str,
+    world_size: int,
+    rank: int,
+    max_token_num: int,
+    hidden_dim: int,
+    dtype: torch.dtype,
+    gpus_per_node: int,
+    comm_backend: Optional[CommBackend],
+    force_oneshot_support: bool,
+    group: Optional[ProcessGroup],
+) -> AllReduceFusionWorkspace:
+
+
     tp_size: int,
     hidden_dim: int,
     dtype: torch.dtype,
@@ -1120,7 +1161,58 @@
     x_out: torch.Tensor | None = None,
     mode: MixedCommMode | None = None,
 ) -> torch.Tensor:
+class _AllGatherWorkspace(Generic[_Impl]):
+    @flashinfer_api
+    def check_support(self, local_supported: bool) -> bool:
+    @flashinfer_api
+    def destroy(self) -> None:
+
+class MNNVLCuteDSLAllGatherDualNormWorkspace(_AllGatherWorkspace[LLAllGatherDualNorm]):
+    @flashinfer_api
+    def __init__(
+        self,
+        tp_size: int,
+        tp_rank: int,
+        max_token_num: int,
+        hidden_dim: int,
+        *,
+        group: ProcessGroup,
+        tuning: LLAllGatherDualNormTuning | None = None,
+    ) -> None:
+
+    @flashinfer_api
+    def compile(
+        self,
+        *,
+        post_eps: float,
+        next_eps: float,
+        next_gain_center: float = 0.0,
+        has_post_weight: bool = False,
+        post_gain_center: float = 0.0,
+    ) -> None:
+
+
+    post_eps: float,
+    next_eps: float,
+    next_gain_center: float,
+    has_post_weight: bool,
+    post_gain_center: float,
+) -> _NormConstants:
+
+
 [Global Functions]
+@flashinfer_api
+def supports_all_gather_gated_residual_next_rmsnorm(
+    workspace: MNNVLCuteDSLAllGatherDualNormWorkspace,
+    branch_shard: torch.Tensor,
+    residual: torch.Tensor,
+    alpha: torch.Tensor,
+    beta: torch.Tensor,
+    next_weight: torch.Tensor,
+    post_weight: torch.Tensor | None = None,
+) -> bool:
+
+
 @flashinfer_api(trace=all_gather_gated_residual_next_rmsnorm_trace)
 def all_gather_gated_residual_next_rmsnorm(
     branch_shard: torch.Tensor,
@@ -1136,17 +1228,77 @@
     post_weight: torch.Tensor | None = None,
     post_gain_center: float = 0.0,
 ) -> tuple[torch.Tensor, torch.Tensor]:
+@flashinfer_api
+def supports_push_plane(
+    push_plane: PushPlane, max_token_num: int, hidden_dim: int
+) -> bool:
+
+
+@flashinfer_api
+def supports_all_gather_rmsnorm_fp4_quantize(
+    workspace: MNNVLCuteDSLAllGatherNormQuantWorkspace,
+    shard: torch.Tensor | None,
+    weight: torch.Tensor,
+    global_scale: torch.Tensor,
+    *,
+    num_tokens: int = 0,
+) -> bool:
+
+
 @flashinfer_api(trace=all_gather_rmsnorm_fp4_quantize_trace)
 def all_gather_rmsnorm_fp4_quantize(
-    shard: torch.Tensor,
+    shard: torch.Tensor | None,
     weight: torch.Tensor,
     global_scale: torch.Tensor,
     workspace: MNNVLCuteDSLAllGatherNormQuantWorkspace,
     *,
     eps: float,
     gain_center: float = 0.0,
+    num_tokens: int = 0,
 ) -> tuple[torch.Tensor, torch.Tensor]:
+class MNNVLCuteDSLMoEFinalizeAllReduceWorkspace:
+    @flashinfer_api
+    def __init__(
+        self,
+        tp_size: int,
+        tp_rank: int,
+        max_token_num: int,
+        hidden_dim: int,
+        top_k: int,
+        *,
+        group: ProcessGroup,
+        enable_pdl: bool = True,
+    ) -> None:
+
+    @flashinfer_api
+    def check_support(self, local_supported: bool) -> bool:
+    @flashinfer_api
+    def destroy(self) -> None:
+
+    @flashinfer_api
+    def compile(
+        self,
+        *,
+        row_stride: int,
+        weight_dtype: torch.dtype,
+        eps: float,
+        gain_center: float = 0.0,
+        weight_before_norm: bool = True,
+    ) -> None:
+
+
 [Global Functions]
+@flashinfer_api
+def supports_moe_finalize_rmsnorm_allreduce(
+    workspace: MNNVLCuteDSLMoEFinalizeAllReduceWorkspace,
+    routed_rows: torch.Tensor,
+    route_weights: torch.Tensor,
+    permuted_idx: torch.Tensor,
+    norm_weight: torch.Tensor,
+    output: torch.Tensor,
+) -> bool:
+
+
 @flashinfer_api(trace=moe_finalize_rmsnorm_allreduce_trace)
 def moe_finalize_rmsnorm_allreduce(
     routed_rows: torch.Tensor,
@@ -1222,8 +1374,38 @@
     p2p_phase3: bool | None = None,
     output: torch.Tensor | None = None,
 ) -> torch.Tensor:
+class RdmaMoeAlltoAll:
+    @flashinfer_api(trace=rdma_moe_dispatch_trace)
+    def dispatch(
+        self,
+        x,
+        topk_idx,
+        *,
+        x_scales=None,
+        input_dtype="bf16",
+        output_dtype="wire",
+        nvfp4_global_scale=256.0,
+        topk_weights=None,
+        out=None,
+        cumulative_local_expert_recv_stats=None,
+        return_recv_hook=False,
+    ) -> DispatchResult:
+
+    @flashinfer_api(trace=rdma_moe_combine_trace)
+    def combine(
+        self,
+        x,
+        handle,
+        *,
+        topk_idx=None,
+        topk_weights=None,
+        global_scale=None,
+        out=None,
+        return_recv_hook=False,
+    ) -> CombineResult:
+
 [Global Functions]
-@flashinfer_api(trace=tp_moe_finalize_rmsnorm_trace)
+@flashinfer_api(trace=tp_moe_finalize_rmsnorm_trace_dispatch)
 def tp_moe_finalize_rmsnorm(
     gemm2_permuted: torch.Tensor,
     expert_weights: torch.Tensor,
@@ -1234,6 +1416,7 @@
     eps: float,
     gain_center: float,
     weight_before_norm: bool,
+    topk_ids: Optional[torch.Tensor] = None,
     backend: Literal["auto", "cake", "cute"] = "auto",
 ) -> None:
 class MNNVLAllReduceFusionWorkspace(AllReduceFusionWorkspace):
@@ -1854,8 +2037,54 @@
     uniform_block_count: bool = False,
     contiguous_block_indices: bool = False,
     backend: str = "cake",
+    return_lse: bool = False,
+    lse: Optional[torch.Tensor] = None,
+) -> torch.Tensor | Tuple[torch.Tensor, torch.Tensor]:
+
+[Global Functions]
+@flashinfer_api
+def deco_attention_workspace_size(
+    batch: int,
+    seq_len: int,
+    heads: int,
+    device: torch.device | str = "cuda",
+    pv_format: Optional[str] = None,
+    backend: str = "auto",
+    backend_options: Optional[Dict[str, Any]] = None,
+) -> int:
+
+
+@flashinfer_api
+def deco_attention_prepare(
+    q: torch.Tensor,
+    k: torch.Tensor,
+    v: torch.Tensor,
+    workspace: torch.Tensor,
+    pv_format: Optional[str] = None,
+    valid_seq_lens: Optional[torch.Tensor] = None,
+    backend: str = "auto",
+    backend_options: Optional[Dict[str, Any]] = None,
+) -> DecoAttentionOperands:
+
+
+@flashinfer_api
+def deco_attention_run(
+    operands: DecoAttentionOperands, out: torch.Tensor
 ) -> torch.Tensor:
 
+
+@flashinfer_api(trace=deco_attention_trace)
+def deco_attention(
+    q: torch.Tensor,
+    k: torch.Tensor,
+    v: torch.Tensor,
+    out: Optional[torch.Tensor] = None,
+    workspace: Optional[torch.Tensor] = None,
+    pv_format: Optional[str] = None,
+    valid_seq_lens: Optional[torch.Tensor] = None,
+    backend: str = "auto",
+    backend_options: Optional[Dict[str, Any]] = None,
+) -> torch.Tensor:
 [Global Functions]
 @flashinfer_api
 def single_decode_with_kv_cache_with_jit_module(
@@ -1920,6 +2149,10 @@
     rope_theta: Optional[float] = None,
     return_lse: bool = False,
 ) -> Union[torch.Tensor, Tuple[torch.Tensor, torch.Tensor]]:
+
+
+    q_len_per_req: int, is_causal: Optional[bool]
+) -> bool:
 class BatchDecodeWithPagedKVCacheWrapper:
     @flashinfer_api
     def __init__(
@@ -1962,6 +2195,7 @@
         fixed_split_size: Optional[int] = None,
         disable_split_kv: bool = False,
         q_len_per_req: int = 1,
+        is_causal: Optional[bool] = None,
     ) -> Tuple[int, int]:
 
     @flashinfer_api(trace=gqa_paged_decode_plan_trace)
@@ -1988,8 +2222,8 @@
         paged_kv_cache: Union[torch.Tensor, Tuple[torch.Tensor, torch.Tensor]],
         *args,
         q_scale: Optional[float] = None,
-        k_scale: Optional[float] = None,
-        v_scale: Optional[float] = None,
+        k_scale: Optional[Union[float, torch.Tensor]] = None,
+        v_scale: Optional[Union[float, torch.Tensor]] = None,
         out: Optional[torch.Tensor] = None,
         lse: Optional[torch.Tensor] = None,
         return_lse: bool = False,
@@ -2902,7 +3136,7 @@
     use_shuffled_weight: bool = True,
     weight_layout: int = WeightLayout.MajorK,
     do_finalize: bool = True,
-    enable_pdl: bool = True,
+    enable_pdl: Optional[bool] = None,
     tune_max_num_tokens: int = 8192,
     activation_type: int = ActivationType.Swiglu.value,
     norm_topk_prob: bool = True,
@@ -2932,7 +3166,7 @@
     use_shuffled_weight: bool = True,
     weight_layout: int = WeightLayout.MajorK,
     do_finalize: bool = True,
-    enable_pdl: bool = True,
+    enable_pdl: Optional[bool] = None,
     gemm1_lora_delta: Optional[torch.Tensor] = None,
     tune_max_num_tokens: int = 8192,
     activation_type: int = ActivationType.Swiglu.value,
@@ -2983,6 +3217,10 @@
     topk_ids: Optional[torch.Tensor] = None,
     topk_weights: Optional[torch.Tensor] = None,
     num_fused_shared_experts: Optional[int] = None,
+    use_fused_finalize: bool = True,
+    routing_metadata: Optional[
+        Union["TrtllmMoERoutingMetadataSlot", "TrtllmMoERoutingMetadata"]
+    ] = None,
 ) -> List[torch.Tensor]:
 
 
@@ -3024,6 +3262,9 @@
     gemm1_alpha: Optional[torch.Tensor] = None,
     gemm1_beta: Optional[torch.Tensor] = None,
     gemm1_clamp_limit: Optional[torch.Tensor] = None,
+    routing_metadata: Optional[
+        Union["TrtllmMoERoutingMetadataSlot", "TrtllmMoERoutingMetadata"]
+    ] = None,
 ) -> List[torch.Tensor]:
     routing_logits: Optional[torch.Tensor],
     routing_bias: Optional[torch.Tensor],
@@ -3062,6 +3303,11 @@
     routing_input_mode: int = RoutingInputMode.FromLogits,
     topk_ids: Optional[torch.Tensor] = None,
     topk_weights: Optional[torch.Tensor] = None,
+    num_fused_shared_experts: Optional[int] = None,
+    use_fused_finalize: bool = True,
+    routing_metadata: Optional[
+        Union["TrtllmMoERoutingMetadataSlot", "TrtllmMoERoutingMetadata"]
+    ] = None,
 ) -> List[torch.Tensor]:
 
 
@@ -3099,7 +3345,39 @@
     per_token_scale: Optional[torch.Tensor] = None,
     output: Optional[torch.Tensor] = None,
     tune_max_num_tokens: int = 8192,
+    use_fused_finalize: bool = True,
+    routing_metadata: Optional[
+        Union["TrtllmMoERoutingMetadataSlot", "TrtllmMoERoutingMetadata"]
+    ] = None,
 ) -> List[torch.Tensor]:
+
+
+@flashinfer_api
+def prims_ts_fp4_block_scale_moe_routing_tile_n(
+    topk_ids: Union[torch.Tensor, Tuple[torch.Tensor, torch.Tensor]],
+    hidden_states: torch.Tensor,
+    hidden_states_scale: Optional[torch.Tensor],
+    gemm1_weights: Union[torch.Tensor, Sequence[torch.Tensor]],
+    gemm1_weights_scale: Union[torch.Tensor, Sequence[torch.Tensor]],
+    num_experts: int,
+    top_k: int,
+    intermediate_size: int,
+    local_num_experts: int,
+    *,
+    do_finalize: bool = True,
+    activation_type: int = ActivationType.Swiglu.value,
+    per_token_scale: Optional[torch.Tensor] = None,
+    tune_max_num_tokens: int = 8192,
+    output: Optional[torch.Tensor] = None,
+    weight_layout: int = 0,
+    enable_pdl: Optional[bool] = None,
+    gemm1_alpha: Optional[torch.Tensor] = None,
+    gemm1_beta: Optional[torch.Tensor] = None,
+    gemm1_clamp_limit: Optional[torch.Tensor] = None,
+    gemm2_weights: Optional[Sequence[torch.Tensor]] = None,
+    partition_resources: Optional[MoePartitionResources] = None,
+    partition_strategy: Optional[PartitionStrategy] = None,
+) -> Optional[int]:
 [Global Functions]
 @flashinfer_api(trace=trtllm_fp8_per_tensor_scale_moe_trace)
 def prims_ts_fp8_per_tensor_scale_moe(
@@ -4486,6 +4764,20 @@
     interleave_up: bool = True,
 ) -> torch.Tensor:
 [Global Functions]
+@flashinfer_api(trace=multi_head_latent_moe_trace)
+def multi_head_latent_moe(
+    x: torch.Tensor,
+    weights: MultiHeadLatentMoEWeights,
+    expert_bias: torch.Tensor,
+    *,
+    top_k: int,
+    route_scale: float = 1.0,
+    norm_eps: float = 1e-12,
+    swiglu_alpha: float = 1.702,
+    swiglu_limit: float = 7.0,
+    return_routing: bool = False,
+):
+[Global Functions]
 @flashinfer_api(trace=sm90_mixed_gemm_humming_weight_preprocess_trace_dispatch)
 def preprocess_moe_weights_for_sm90_mixed_gemm_humming(
     weight: torch.Tensor,
@@ -4749,6 +5041,20 @@
 ) -> TrtllmGenRoutingResult:
 
 [Global Functions]
+@flashinfer_api(trace=w4a16_mxfp4_latent_routed_moe_trace)
+def w4a16_mxfp4_latent_routed_moe(
+    x: torch.Tensor,
+    w13_packed: torch.Tensor,
+    w13_scale: torch.Tensor,
+    w2_packed: torch.Tensor,
+    w2_scale: torch.Tensor,
+    topk_ids: torch.Tensor,
+    topk_weights: torch.Tensor,
+    *,
+    out: Optional[torch.Tensor] = None,
+    backend: str = "auto",
+) -> torch.Tensor:
+[Global Functions]
 @flashinfer_api(trace=gdn2_prefill_trace)
 def chunk_gated_delta_rule2(
     q: torch.Tensor,
@@ -5162,6 +5468,9 @@
     backend: Literal["auto", "cudnn", "cake"] = "auto",
     state_indices: Optional[torch.Tensor] = None,
     cu_seqlens_cpu: Optional[torch.Tensor] = None,
+    output_state_indices: Optional[torch.Tensor] = None,
+    rand_seed: Optional[torch.Tensor] = None,
+    philox_rounds: int = 10,
 ) -> Union[torch.Tensor, Tuple[torch.Tensor, torch.Tensor]]:
 [Global Functions]
 @flashinfer_api
@@ -5297,6 +5606,18 @@
     enable_pdl: Optional[bool] = None,
 ) -> torch.Tensor:
 [Global Functions]
+@flashinfer_api
+def fp8_blockscale_gemm(
+    input: torch.Tensor,
+    weight: torch.Tensor,
+    input_scale: Optional[torch.Tensor] = None,
+    weight_scale: Optional[torch.Tensor] = None,
+    out: Optional[torch.Tensor] = None,
+    out_dtype: Optional[torch.dtype] = None,
+    *,
+    backend: str = "auto",
+) -> torch.Tensor:
+[Global Functions]
 @flashinfer_api(trace=mm_bf16_trace)
 def mm_bf16(
     a: torch.Tensor,
@@ -5313,10 +5634,55 @@
         "tinygemm",
         "cutile",
         "cute-dsl",
+        "cake",
         "auto",
     ] = "cudnn",
     *,
     batch_invariant: bool = False,
+    tactic: Optional[int] = None,
+) -> torch.Tensor:
+    a: torch.Tensor,
+    b: torch.Tensor,
+    pdl: bool = False,
+    out: Optional[torch.Tensor] = None,
+    backend: Literal["cute-dsl", "cublas", "auto"] = "auto",
+    tactic: Optional[Tuple[int, int, int, int, int]] = None,
+):
+    a: torch.Tensor,
+    b: torch.Tensor,
+    pdl: bool = False,
+    out: Optional[torch.Tensor] = None,
+    backend: Literal["cute-dsl", "cublas", "auto"] = "auto",
+    tactic: Optional[Tuple[int, int, int, int, int]] = None,
+):
+
+
+    a: torch.Tensor,
+    b: torch.Tensor,
+    pdl: bool = False,
+    out: Optional[torch.Tensor] = None,
+    backend: Literal["cute-dsl", "cublas", "auto"] = "auto",
+    tactic: Optional[Tuple[int, int, int, int, int]] = None,
+):
+
+
+    suitable_backends: List[str],
+    a: torch.Tensor,
+    b: torch.Tensor,
+    pdl: bool = False,
+    out: Optional[torch.Tensor] = None,
+    backend: Literal["cute-dsl", "cublas", "auto"] = "auto",
+    tactic: Optional[Tuple[int, int, int, int, int]] = None,
+):
+@flashinfer_api(trace=mm_tf32_trace)
+def mm_tf32(
+    a: torch.Tensor,
+    b: torch.Tensor,
+    pdl: bool = False,
+    out: Optional[torch.Tensor] = None,
+    backend: Literal["cute-dsl", "cublas", "auto"] = "auto",
+    *,
+    tactic: Optional[Tuple[int, int, int, int, int]] = None,
 ) -> torch.Tensor:
     A: torch.Tensor,
     B: torch.Tensor,
@@ -5568,6 +5934,7 @@
         "cublas",
         "cudnn",
         "cutlass",
+        "cake",
         "auto",
     ] = "trtllm_low_latency",
 ):
@@ -5584,25 +5951,19 @@
     out_dtype: torch.dtype = torch.bfloat16,
     use_8x4_sf_layout: bool = False,
     backend: Literal[
-        "cutlass", "cute-dsl", "cutedsl_low_latency", "trtllm", "cudnn", "b12x", "auto"
+        "cutlass",
+        "cute-dsl",
+        "cutedsl_low_latency",
+        "trtllm",
+        "cudnn",
+        "b12x",
+        "specialized",
+        "cake",
+        "auto",
     ] = "auto",
     *,
     batch_invariant: bool = False,
 ) -> torch.Tensor:
-
-
-    a: torch.Tensor,
-    b: torch.Tensor,
-    a_descale: torch.Tensor,
-    b_descale: torch.Tensor,
-    alpha: Optional[torch.Tensor] = None,
-    out_dtype: torch.dtype = torch.bfloat16,
-    out: Optional[torch.Tensor] = None,
-    block_size: int = 16,
-    use_nvfp4: bool = True,
-    workspace_buffer: torch.Tensor = None,
-    tactic=-1,
-):
 @flashinfer_api(trace=mm_fp4_trace)
 def mm_fp4(
     a: torch.Tensor,
@@ -5705,87 +6066,6 @@
     batch_invariant: bool = False,
     bias: Optional[torch.Tensor] = None,
 ) -> torch.Tensor:
-    a: torch.Tensor,
-    b: torch.Tensor,
-    a_scale: torch.Tensor,
-    b_scale: torch.Tensor,
-    scale_major_mode: Optional[Literal["MN", "K"]] = None,
-    mma_sm: int = 1,
-    scale_granularity_mnk: Tuple[int, int, int] = (1, 128, 128),
-    out: Optional[torch.Tensor] = None,
-    out_dtype: Optional[torch.dtype] = None,
-    backend: Literal["cutlass", "trtllm"] = "cutlass",
-    batch_invariant: bool = False,
-):
-    a: torch.Tensor,
-    b: torch.Tensor,
-    a_scale: torch.Tensor,
-    b_scale: torch.Tensor,
-    scale_major_mode: Optional[Literal["MN", "K"]] = None,
-    mma_sm: int = 1,
-    scale_granularity_mnk: Tuple[int, int, int] = (1, 128, 128),
-    out: Optional[torch.Tensor] = None,
-    out_dtype: Optional[torch.dtype] = None,
-    backend: Literal["cutlass", "trtllm"] = "cutlass",
-    batch_invariant: bool = False,
-):
-
-
-    a: torch.Tensor,
-    b: torch.Tensor,
-    a_scale: torch.Tensor,
-    b_scale: torch.Tensor,
-    scale_major_mode: Optional[Literal["MN", "K"]] = None,
-    mma_sm: int = 1,
-    scale_granularity_mnk: Tuple[int, int, int] = (1, 128, 128),
-    out: Optional[torch.Tensor] = None,
-    out_dtype: Optional[torch.dtype] = None,
-    backend: Literal["cutlass", "trtllm"] = "cutlass",
-    batch_invariant: bool = False,
-):
-    a: torch.Tensor,
-    b: torch.Tensor,
-    a_scale: torch.Tensor,
-    b_scale: torch.Tensor,
-    scale_major_mode: Optional[Literal["MN", "K"]] = None,
-    mma_sm: int = 1,
-    scale_granularity_mnk: Tuple[int, int, int] = (1, 128, 128),
-    out: Optional[torch.Tensor] = None,
-    out_dtype: Optional[torch.dtype] = None,
-    backend: Literal["cutlass", "trtllm", "cutile"] = "cutlass",
-    batch_invariant: bool = False,
-):
-    a: torch.Tensor,
-    b: torch.Tensor,
-    a_scale: torch.Tensor,
-    b_scale: torch.Tensor,
-    scale_major_mode: Optional[Literal["MN", "K"]] = None,
-    mma_sm: int = 1,
-    scale_granularity_mnk: Tuple[int, int, int] = (1, 128, 128),
-    out: Optional[torch.Tensor] = None,
-    out_dtype: Optional[torch.dtype] = None,
-    backend: Literal["cutlass", "trtllm"] = "cutlass",
-    batch_invariant: bool = False,
-):
-
-
-    m: int, n: int, k: int, device: torch.device
-) -> bool:
-
-
-    suitable_backends: List[str],
-    a: torch.Tensor,
-    b: torch.Tensor,
-    a_scale: torch.Tensor,
-    b_scale: torch.Tensor,
-    scale_major_mode: Optional[Literal["MN", "K"]] = None,
-    mma_sm: int = 1,
-    scale_granularity_mnk: Tuple[int, int, int] = (1, 128, 128),
-    out: Optional[torch.Tensor] = None,
-    out_dtype: Optional[torch.dtype] = None,
-    backend: str = "auto",
-    batch_invariant: bool = False,
-):
 @flashinfer_api(trace=gemm_fp8_nt_groupwise_trace)
 def gemm_fp8_nt_groupwise(
     a: torch.Tensor,
@@ -5797,7 +6077,9 @@
     scale_granularity_mnk: Tuple[int, int, int] = (1, 128, 128),
     out: Optional[torch.Tensor] = None,
     out_dtype: Optional[torch.dtype] = None,
-    backend: Literal["cutlass", "trtllm", "cutile", "cute-dsl", "auto"] = "cutlass",
+    backend: Literal[
+        "cutlass", "trtllm", "cutile", "cute-dsl", "specialized", "auto"
+    ] = "cutlass",
     *,
     batch_invariant: bool = False,
 ) -> torch.Tensor:
@@ -6001,6 +6283,8 @@
     weight_scale: Optional[torch.Tensor] = None,
     out: Optional[torch.Tensor] = None,
     out_dtype: Optional[torch.dtype] = None,
+    *,
+    backend: Literal["auto", "specialized", "deepgemm"] = "auto",
 ) -> torch.Tensor:
 
 
@@ -6044,6 +6328,19 @@
 
 
 [Global Functions]
+@flashinfer_api(trace=gemv_bf16_fp4_gather_trace)
+def gemv_bf16_fp4_gather(
+    a: torch.Tensor,
+    b: torch.Tensor,
+    b_descale: torch.Tensor,
+    alpha: Optional[torch.Tensor],
+    row_ids: torch.Tensor,
+    out: torch.Tensor,
+    *,
+    out_col_offset: int = 0,
+    enable_pdl: bool = True,
+) -> torch.Tensor:
+[Global Functions]
 @flashinfer_api(trace=mm_bf16_fp8_trace_dispatch)
 def mm_bf16_fp8(
     a: torch.Tensor,
@@ -6285,6 +6582,10 @@
     part_shape: Tuple[int, ...], dtype: torch.dtype, dev: torch.device
 ) -> torch.Tensor:
 
+@flashinfer_api
+def empty_split_by_locality_domain(
+    shape: Tuple[int, ...], dim: int, dtype: torch.dtype, dev: torch.device
+) -> Tuple[torch.Tensor, torch.Tensor]:
 [Global Functions]
 @flashinfer_api
 def grouped_mm_bf16(
@@ -6568,6 +6869,34 @@
     correction_cache,
     kg_cache,
 ):
+    A_log: torch.Tensor,
+    g: torch.Tensor,
+    dt_bias: torch.Tensor,
+    lower_bound: float = -5.0,
+    q: Optional[torch.Tensor] = None,
+    k: Optional[torch.Tensor] = None,
+    v: Optional[torch.Tensor] = None,
+    b: Optional[torch.Tensor] = None,
+    initial_state_source: Optional[torch.Tensor] = None,
+    initial_state_indices: Optional[torch.Tensor] = None,
+    use_qk_l2norm_in_kernel: bool = True,
+    scale: Optional[float] = None,
+    output: Optional[torch.Tensor] = None,
+    k_cache: Optional[torch.Tensor] = None,
+    u_cache: Optional[torch.Tensor] = None,
+    g_cache: Optional[torch.Tensor] = None,
+    hist_len: Optional[torch.Tensor] = None,
+    cache_base: Optional[torch.Tensor] = None,
+    flush_min: Optional[int] = None,
+    restart_hist_on_flush: bool = True,
+    pdl_trigger: bool = False,
+    w_ring: int = 16,
+    tma_late: Optional[bool] = None,
+    backend: str = "auto",
+    stochastic_rounding: Optional[str] = None,
+    rand_seed: Optional[torch.Tensor] = None,
+    philox_rounds: int = 10,
+) -> torch.Tensor:
 [Global Functions]
 @flashinfer_api
 def causal_conv1d_fn(
@@ -6824,6 +7153,8 @@
 
 
 
+
+
 @flashinfer_api(trace=mhc_pre_big_fuse_trace)
 def mhc_pre_big_fuse(
     dot_mix: torch.Tensor,
@@ -6842,6 +7173,21 @@
 ) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
 
 
+@flashinfer_api(trace=mhc_pre_trace)
+def mhc_pre(
+    residual: torch.Tensor,
+    fn: torch.Tensor,
+    hc_scale: torch.Tensor,
+    hc_base: torch.Tensor,
+    rms_eps: float = 1e-6,
+    mhc_pre_eps: float = 1e-6,
+    mhc_sinkhorn_eps: float = 1e-6,
+    mhc_post_mult_value: float = 1.0,
+    sinkhorn_repeat: int = 20,
+    backend: str = "auto",
+) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
+
+
 @flashinfer_api(trace=mhc_pre_big_fuse_with_prenorm_trace)
 def mhc_pre_big_fuse_with_prenorm(
     dot_mix: torch.Tensor,
@@ -7004,6 +7350,7 @@
         kv_indices: Optional[torch.Tensor] = None,
         kv_len_arr: Optional[torch.Tensor] = None,
         backend: str = "auto",
+        fp8q_backend: str = "auto",
     ) -> None:
     @flashinfer_api
     def plan(
@@ -7039,6 +7386,7 @@
         enable_pdl: Optional[bool] = None,
         use_sinks: bool = False,
     ) -> None:
+
     @flashinfer_api(trace=mla_paged_decode_trace)
     def run(
         self,
@@ -7060,6 +7408,7 @@
         ckv_scale: Optional[float] = None,
         ckv_scale_arr: Optional[torch.Tensor] = None,
         kpe_scale: Optional[float] = None,
+        q_scale: Optional[Union[float, torch.Tensor]] = None,
         sinks: Optional[torch.Tensor] = None,
         skip_softmax_threshold_scale_factor: Optional[float] = None,
         bmm1_scale: Optional[MLABmmScale] = None,
@@ -7086,7 +7435,9 @@
     swa_topk_lens: Optional[torch.Tensor] = None,
     extra_sparse_indices: Optional[torch.Tensor] = None,
     extra_sparse_topk_lens: Optional[torch.Tensor] = None,
-    backend: Literal["auto", "trtllm-gen", "cute-dsl", "sparse", "cake"] = "auto",
+    backend: Literal[
+        "auto", "specialized", "trtllm-gen", "cute-dsl", "sparse", "cake"
+    ] = "auto",
     hca_swa_indices: Optional[torch.Tensor] = None,
     hca_compressed_block_tables: Optional[torch.Tensor] = None,
     hca_seq_lens: Optional[torch.Tensor] = None,
@@ -7152,6 +7503,7 @@
     page_size: int,
     q_len: int,
     seq_bucket: int,
+    has_sinks: bool = False,
 ) -> Tuple[Tuple[int, int], ...]:
 
 
@@ -7247,6 +7599,8 @@
 ) -> Optional[str]:
 
 
+
+
     *,
     bmm1_scale: Union[float, torch.Tensor],
     bmm2_scale: Union[float, torch.Tensor],
@@ -7308,6 +7662,7 @@
     causal_seqlens_kv_global: Optional[torch.Tensor] = None,
     use_fp16_softmax: Optional[bool] = None,
     return_lse_base: Optional[Literal["basee", "base2"]] = None,
+    batch_invariant: bool = False,
 ) -> Union[torch.Tensor, Tuple[torch.Tensor, torch.Tensor]]:
     query: torch.Tensor,
     query_scale: torch.Tensor,
@@ -7478,6 +7833,7 @@
     causal_seqlens_kv_global: Optional[torch.Tensor] = None,
     use_fp16_softmax: Optional[bool] = None,
     return_lse_base: Optional[Literal["basee", "base2"]] = None,
+    batch_invariant: bool = False,
 ) -> Union[torch.Tensor, Tuple[torch.Tensor, torch.Tensor]]:
 
 
@@ -7498,6 +7854,66 @@
     sinks: Optional[List[torch.Tensor]] = None,
     enable_pdl: bool | None = None,
 ) -> torch.Tensor:
+    *,
+    batch: int,
+    q_len: int,
+    num_heads: int,
+    page_table_width: int,
+    device: Optional[torch.device] = None,
+    max_splits: int = 16,
+    max_kv: Optional[int] = None,
+    backend: str = "cake",
+):
+[Global Functions]
+@flashinfer_api
+def is_sparse_mla_decode_supported(device: torch.device) -> bool:
+
+
+
+
+
+
+    backend: str, backend_args: Dict[str, Any], allowed: Tuple[str, ...]
+) -> None:
+
+
+    query: torch.Tensor,
+    kv_cache: torch.Tensor,
+    indices: torch.Tensor,
+    seq_lens: Optional[torch.Tensor],
+    workspace_buffer: Optional[torch.Tensor],
+    sm_scale: Optional[float],
+    out: Optional[torch.Tensor],
+    requested: str,
+    backend_args: Dict[str, Any],
+) -> torch.Tensor:
+
+
+    backend: str,
+    query: torch.Tensor,
+    kv_cache: torch.Tensor,
+    indices: torch.Tensor,
+    seq_lens: Optional[torch.Tensor],
+    workspace_buffer: Optional[torch.Tensor],
+    sm_scale: Optional[float],
+    out: Optional[torch.Tensor],
+    backend_args: Dict[str, Any],
+) -> torch.Tensor:
+
+
+@flashinfer_api
+def sparse_mla_decode(
+    query: torch.Tensor,
+    kv_cache: torch.Tensor,
+    indices: torch.Tensor,
+    seq_lens: Optional[torch.Tensor] = None,
+    workspace_buffer: Optional[torch.Tensor] = None,
+    *,
+    sm_scale: Optional[float] = None,
+    out: Optional[torch.Tensor] = None,
+    backend: str = "auto",
+    backend_args: Optional[Dict[str, Any]] = None,
+):
 [Global Functions]
 @flashinfer_api
 def supported_sparse_mla_sm120_configs(
@@ -7761,7 +8177,13 @@
 ) -> torch.Tensor:
 
 
-    wrapper, name: str, numel: int, dtype: torch.dtype, device: torch.device
+    wrapper,
+    name: str,
+    numel: int,
+    dtype: torch.dtype,
+    device: torch.device,
+    *,
+    capturing: bool,
 ) -> torch.Tensor:
 
 
@@ -7863,6 +8285,35 @@
 ) -> tuple[torch.Tensor, torch.Tensor]:
 [Global Functions]
 @flashinfer_api
+def get_sparse_mla_sm90_workspace_size_bytes(
+    batch_size: int, q_len_per_req: int
+) -> int:
+
+
+
+
+
+
+@flashinfer_api
+def is_sparse_mla_sm90_supported(device: torch.device) -> bool:
+
+
+    query, kv_cache, indices, seq_lens, workspace, out, sm_scale, backend, fused=True
+):
+@flashinfer_api
+def sparse_mla_decode_sm90(
+    query: torch.Tensor,
+    kv_cache: torch.Tensor,
+    indices: torch.Tensor,
+    seq_lens: torch.Tensor,
+    workspace_buffer: torch.Tensor,
+    *,
+    sm_scale: float,
+    out: torch.Tensor | None = None,
+    backend: str = "auto",
+) -> torch.Tensor:
+[Global Functions]
+@flashinfer_api
 def get_mla_swa_workspace_size_bytes(
     batch_size: int, q_len_per_req: int, num_q_heads: int = 64
 ) -> int:
@@ -7966,6 +8417,7 @@
     force_fused: Optional[bool] = None,
     workspace: Optional[MSASparseAttentionWorkspace] = None,
     out: Optional[torch.Tensor] = None,
+    backend: str = "auto",
 ):
     q: torch.Tensor,
     k: torch.Tensor,
@@ -8147,18 +8599,22 @@
     eps: float = 1e-6,
     out: Optional[torch.Tensor] = None,
     enable_pdl: Optional[bool] = None,
+    *,
+    backend: str = "auto",
 ) -> torch.Tensor:
     out: torch.Tensor,
     input: torch.Tensor,
     weight: torch.Tensor,
     eps: float,
     enable_pdl: Optional[bool],
+    backend: str = "auto",
 ) -> None:
     out: torch.Tensor,
     input: torch.Tensor,
     weight: torch.Tensor,
     eps: float,
     enable_pdl: Optional[bool],
+    backend: str = "auto",
 ) -> None:
 
 
@@ -8939,97 +9395,53 @@
 ) -> bool:
 
 
-    paged_kv_indptr_host: torch.Tensor,
-    paged_kv_indices: torch.Tensor,
-    batch_size: int,
-    device: torch.device,
-    out: Optional[torch.Tensor] = None,
-) -> torch.Tensor:
 
 
 
 
+    num_qo_heads: int,
+    num_kv_heads: int,
+    head_dim_qk: int,
+    head_dim_vo: int,
+    page_size: int,
+    kv_layout: str,
+    causal: bool,
+) -> Tuple[bool, Optional[str]]:
 
 
-    device,
-    layout,
-    q_dtype,
-    kv_dtype,
-    o_dtype,
-    head_dim_qk,
-    head_dim_vo,
-    batch,
-    hq,
-    hk,
-    max_q,
-    max_kv,
-    page_size,
-    total_q,
-    qo_indptr_host,
-    kv_lens,
-    seq_lens_q=None,
-    causal=True,
-):
+    *,
+    num_qo_heads: int,
+    num_kv_heads: int,
+    head_dim_qk: int,
+    head_dim_vo: int,
+    page_size: int,
+    kv_layout: str,
+    causal: bool,
+    has_custom_mask: bool,
+    pos_encoding_mode: str,
+    use_fp16_qk_reduction: bool,
+    window_left: int,
+    logits_soft_cap: Optional[float],
+    sm_scale: Optional[float],
+    batch_size: int,
+    qo_indptr_host: torch.Tensor,
+    prefix_len_ptr: Optional[torch.Tensor],
+    token_pos_in_items_len: int,
+    has_jit_module: bool,
+    kv_meta_fn: Any,
+    fixed_split_size: Optional[int] = None,
+    disable_split_kv: bool = False,
+) -> Tuple[bool, Optional[str], Optional[tuple]]:
 
 
-    device,
-    layout,
-    q_dtype,
-    kv_dtype,
-    o_dtype,
-    head_dim_qk,
-    head_dim_vo,
-    batch,
-    hq,
-    hk,
-    max_q,
-    max_kv,
-    page_size,
-    total_q,
-    qo_indptr_host,
-    kv_lens,
-    seq_lens_q=None,
-):
 
 
-    device,
-    layout,
-    q_dtype,
-    kv_dtype,
-    o_dtype,
-    head_dim_qk,
-    head_dim_vo,
-    batch,
-    hq,
-    hk,
-    max_q,
-    max_kv,
-    page_size,
-    total_q,
-    qo_indptr_host,
-    kv_lens,
-    seq_lens_q=None,
-):
 
 
-    device,
-    layout,
-    q_dtype,
-    kv_dtype,
-    o_dtype,
-    head_dim_qk,
-    head_dim_vo,
-    batch,
-    hq,
-    hk,
-    max_q,
-    max_kv,
-    page_size,
-    total_q,
-    qo_indptr_host,
-    kv_lens,
-    seq_lens_q=None,
-):
+
+
+    requested: str, auto_routed: bool
+) -> Tuple[str, ...]:
 
 
 
@@ -9038,26 +9450,49 @@
 
 
 
-    device: torch.device,
     kv_layout: str,
-    head_dim_qk: int,
-    head_dim_vo: int,
-    q_data_type: torch.dtype,
-    kv_data_type: torch.dtype,
-    o_data_type: torch.dtype,
-    pos_encoding_mode: int,
-    *,
+    causal: bool,
     has_custom_mask: bool,
+    pos_encoding_mode: str,
+    use_fp16_qk_reduction: bool,
     window_left: int,
     logits_soft_cap: float,
-    has_multi_item_scoring: bool,
-    has_sinks: bool,
-    cudnn_indptr_is_int32: bool,
-    cutlass_work_items: Union[int, Callable[[], int]],
-    cuda_graph_enabled: bool,
-    cutlass_indptr_is_int32: bool = False,
-    single_token_gqa_with_empty_rows: bool = False,
+    sm_scale: Optional[float],
+    num_qo_heads: int,
+    num_kv_heads: int,
+    head_dim_qk: int,
+    head_dim_vo: int,
+    page_size: int,
+    batch_size: int,
+    total_q: int,
 ) -> Optional[str]:
+
+
+    wrapper: Any,
+    causal: bool,
+    num_qo_heads: int,
+    num_kv_heads: int,
+    head_dim_qk: int,
+    head_dim_vo: int,
+    page_size: int,
+    pos_encoding_mode: str,
+    use_fp16_qk_reduction: bool,
+    window_left: int,
+    logits_soft_cap: float,
+    sm_scale: Optional[float],
+    batch_size: int,
+    total_num_rows: int,
+    qo_indptr_host: torch.Tensor,
+    kv_lens_arr_host: torch.Tensor,
+    paged_kv_indptr_host: torch.Tensor,
+    paged_kv_indices: torch.Tensor,
+    has_custom_mask: bool,
+    prefix_len_ptr: Optional[torch.Tensor],
+    token_pos_in_items_len: int,
+    paged_kv_last_page_len_host: Optional[torch.Tensor] = None,
+    non_blocking: bool = True,
+) -> None:
+
 class BatchPrefillWithPagedKVCacheWrapper:
     @flashinfer_api
     def __init__(
@@ -9157,8 +9592,10 @@
         disable_split_kv: bool = False,
         uniform_q_len: Optional[int] = None,
         use_token_head_sf: bool = False,
+        *,
+        v_sf_swizzled: bool = False,
+        has_sinks: Optional[bool] = None,
     ) -> None:
-
     @flashinfer_api
     def prewarm_paged_kv_stride_variant(self, variant: str = "independent") -> None:
 
@@ -9245,6 +9682,8 @@
         kv_indptr_cpu: Optional[torch.Tensor] = None,
         uniform_q_len: Optional[int] = None,
         use_token_head_sf: bool = False,
+        *,
+        has_sinks: Optional[bool] = None,
     ) -> None:
 
     @flashinfer_api(trace=gqa_ragged_prefill_trace)
@@ -9348,6 +9787,8 @@
 ]:
 
 
+
+
     query: torch.Tensor,
     key: torch.Tensor,
     value: torch.Tensor,
@@ -9490,6 +9931,27 @@
     cu_seqlens_host: Optional[Sequence[int]] = None,
     backend: str = "cake",
 ) -> torch.Tensor:
+
+
+@flashinfer_api
+def deco_fp8_attention(
+    q: torch.Tensor,
+    k: torch.Tensor,
+    v: torch.Tensor,
+    *,
+    causal: bool = False,
+    kv_layout: Literal["NHD", "HND"] = "NHD",
+    softmax_scale: Optional[float] = None,
+    rank: Optional[int] = None,
+    v_smooth: Literal["head", "block"] = "head",
+    cu_seqlens_q: Optional[torch.Tensor] = None,
+    cu_seqlens_kv: Optional[torch.Tensor] = None,
+    max_seqlen_q: Optional[int] = None,
+    max_seqlen_kv: Optional[int] = None,
+    workspace_buffer: Optional[torch.Tensor] = None,
+    out: Optional[torch.Tensor] = None,
+    backend: Literal["auto", "cake"] = "auto",
+) -> torch.Tensor:
 [Global Functions]
 @flashinfer_api
 def fp8_linear(
@@ -9504,6 +9966,7 @@
     out_dtype=torch.bfloat16,
     output_quant_scale=None,
     out=None,
+    enable_pdl: Optional[bool] = None,
 ):
 
 
@@ -9519,6 +9982,7 @@
     out_dtype=torch.bfloat16,
     output_quant_scale=None,
     out=None,
+    enable_pdl: Optional[bool] = None,
 ):
 
 
@@ -9542,6 +10006,7 @@
     out_dtype=torch.bfloat16,
     output_quant_scale=None,
     out=None,
+    enable_pdl: Optional[bool] = None,
 ):
 
 
@@ -9558,6 +10023,7 @@
     out_dtype=torch.bfloat16,
     output_quant_scale=None,
     out=None,
+    enable_pdl: Optional[bool] = None,
 ):
 
 
@@ -9574,6 +10040,7 @@
     out_dtype=torch.bfloat16,
     output_quant_scale=None,
     out=None,
+    enable_pdl: Optional[bool] = None,
 ):
 
 
@@ -9598,6 +10065,7 @@
     out_dtype=torch.bfloat16,
     output_quant_scale=None,
     out=None,
+    enable_pdl: Optional[bool] = None,
 ):
 [Global Functions]
 @flashinfer_api(trace=qsa_forward_trace)
@@ -9625,6 +10093,22 @@
     indices: torch.Tensor,
     scale: float = 1 / 16,
 ) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
+
+
+    qi: torch.Tensor,
+    ck_cache: torch.Tensor,
+    cu_seqlens: torch.Tensor,
+    cpage_base: torch.Tensor,
+    out: Optional[torch.Tensor],
+) -> None:
+    qi: torch.Tensor,
+    ck_cache: torch.Tensor,
+    cu_seqlens: torch.Tensor,
+    cpage_base: torch.Tensor,
+    out: Optional[torch.Tensor] = None,
+    *,
+    backend: str = "auto",
+) -> torch.Tensor:
 [Global Functions]
 @flashinfer_api
 def encode_csf_scales(scales: torch.Tensor) -> CsfScales:
@@ -9894,7 +10378,7 @@
     column_major_scales: bool = False,
     scale_tma_aligned: bool = False,
     scale_ue8m0: bool = False,
-    backend: Literal["cutile", "cuda"] = "cutile",
+    backend: Literal["auto", "specialized", "cutile", "cuda"] = "auto",
 ) -> Tuple[torch.Tensor, torch.Tensor]:
 
 
@@ -10377,6 +10861,52 @@
     seed: Optional[Union[int, torch.Tensor]] = None,
     offset: Optional[Union[int, torch.Tensor]] = None,
 ) -> Tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
+    logits: torch.Tensor,
+    temperature: torch.Tensor,
+    seed: Union[int, torch.Tensor],
+    softcap: float,
+    out: Optional[Tuple[torch.Tensor, torch.Tensor, torch.Tensor, torch.Tensor]] = None,
+) -> bool:
+@flashinfer_api(trace=softcap_sampling_from_logits_trace)
+def softcap_sampling_from_logits(
+    logits: torch.Tensor,
+    temperature: torch.Tensor,
+    seed: Union[int, torch.Tensor],
+    softcap: float,
+    *,
+    out: Optional[Tuple[torch.Tensor, torch.Tensor, torch.Tensor, torch.Tensor]] = None,
+) -> Tuple[torch.Tensor, torch.Tensor, torch.Tensor, torch.Tensor]:
+[Global Functions]
+@flashinfer_api
+def core_attention_nvfp4(
+    query: torch.Tensor,
+    kv_cache: torch.Tensor,
+    positions: torch.Tensor,
+    block_table: torch.Tensor,
+    workspace_buffer: torch.Tensor,
+    *,
+    bmm1_scale: float,
+    bmm2_scale: float = 1.0,
+    out: Optional[torch.Tensor] = None,
+) -> torch.Tensor:
+
+
+
+
+    target,
+    kernel,
+    query,
+    kv_cache,
+    positions,
+    block_table,
+    workspace,
+    bmm1_scale,
+    bmm2_scale,
+    out,
+):
+
+
+
 [Global Functions]
 @flashinfer_api(trace=indexer_scores_trace)
 def indexer_scores(
@@ -10701,6 +11231,30 @@
 
 
 
+    q: torch.Tensor,
+    k_cache: torch.Tensor,
+    v_cache: torch.Tensor,
+    logical_indices: torch.Tensor,
+    k_scale: Optional[float],
+    v_scale: Optional[float],
+    k_sf: Optional[torch.Tensor],
+    v_sf: Optional[torch.Tensor],
+) -> Optional[str]:
+
+
+    q: torch.Tensor,
+    k_cache: torch.Tensor,
+    v_cache: torch.Tensor,
+    logical_indices: torch.Tensor,
+    block_table: torch.Tensor,
+    token_to_req: torch.Tensor,
+    out: Optional[torch.Tensor],
+    *,
+    output_gate: torch.Tensor,
+    automatic: bool,
+) -> torch.Tensor:
+
+
 [Global Functions]
 @flashinfer_api(trace=qsa_sparse_paged_attention_trace)
 def qsa_sparse_paged_attention(
```

### [9ee8b8c](https://github.com/flashinfer-ai/flashinfer/commit/9ee8b8c1637dc619a2cb278745e378e98e5c6a01)

- **作者**: Adrian
- **时间**: 2026-12-09T01:22:45Z
- **提交信息**: test: bound Prims-TS schedule construction checks (#10584)

<!-- .github/pull_request_template.md -->

## 📌 Description

Two CPU schedule-construction regressions inherited exhaustive
interleaving analysis, which can exhaust their timeout before the
construction assertions complete. Use a fixture limited to those two
tests to disable the exhaustive search while retaining structural
validation, and pin the CPU validation target without GPU detection.
Other schedule tests keep their existing checking mode.

## 🔍 Related Issues

CI test reliability and diagnostics; no separate issue linked.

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
- [x] Affected tests pass (validation below).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: focused CPU validation is sufficient for this change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/cpu/prims_ts/test_batched_gemm_schedule_validation.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: none; CPU-only
- CUDA Toolkit: no GPU execution required
- Environment variables: none beyond normal CPU test setup
- Optional packages that must be installed for the tests to run rather
than skip:
CUTLASS DSL with experimental Task Scheduling (4.7+); validated with
4.8.0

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

5 focused tests passed, including both affected cases. The original
exhaustive-checker reproduction exceeded a 25-second bound; the affected
corrected calls completed below one second. Changed-file pre-commit
hooks, including guardword checks, passed.

No production kernel or validation policy is changed. The tests retain
their 180-second timeout; the expensive search is removed only from
these two construction checks.

Prepared with Codex; the changes and validation were reviewed locally.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded validation coverage for persistent DeepSeek FP8 and NVFP4
scheduling scenarios, helping ensure these configurations are checked
consistently in CPU-side tests. No changes to application behavior are
included.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [2b98b30](https://github.com/flashinfer-ai/flashinfer/commit/2b98b30623035e12b92709cb4ea56360c368c095)

- **作者**: feih-nv
- **时间**: 2026-12-09T01:19:24Z
- **提交信息**: fix(quantization): scope FP4/MXFP8 warp-shuffle masks to the SF lane group (#10552)

<!-- .github/pull_request_template.md -->

## 📌 Description

Port `cvt_sf_group_shfl_mask<NUM_THREADS_PER_SF>()` from TensorRT-LLM
`#14668` (`c0c12264bec0`) into
`csrc/nv_internal/tensorrt_llm/kernels/quantization_utils.cuh`:

- `cvt_warp_fp16_to_fp4` (both the block-amax butterfly and the NVFP4
`4over6` error butterfly), `cvt_warp_fp8_to_fp4`, and
`cvt_warp_fp16_to_mxfp8` previously passed `uint32_t(-1)` (`0xffffffff`)
to `__shfl_xor_sync`.
- In `quantize_with_block_size`, lanes with `colIdx >= numColThreads`
skip the `cvt_warp_*` call while remaining active in the row/batch loop,
and `invokeFP4Quantization` can launch `blockDim.x` that is not a
multiple of 32 (e.g. `n = 1600` launches `blockDim.x = 200`; `FP8 ->
MXFP4` with `n = 64` launches `blockDim.x = 4`). Naming
non-participating or unlaunched lanes in `__shfl_xor_sync` violates the
CUDA warp-shuffle contract.
- Scope the membermask to the aligned 2- or 4-lane group sharing one
scale factor (`cvt_sf_group_shfl_mask<CVT_NUM_THREADS_PER_SF>()`). Every
valid column width and `blockDim.x` is a multiple of
`CVT_NUM_THREADS_PER_SF`, so all lanes in an SF group always converge
together.

## 🔍 Related Issues

Ported from https://github.com/NVIDIA/TensorRT-LLM/pull/14668
(`c0c12264bec0`, `cvt_sf_group_shfl_mask` hunk; the consumer-side PDL
synchronization fix arrived via the CUTLASS v4.9.0 bump in #10311).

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
reviewers may adjust): `tests/utils/test_fp4_quantize.py
tests/utils/test_fp4_quantize_padding.py
tests/utils/test_mxfp8_dispatch.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100+
- CUDA Toolkit: 12.8+
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cutlass-dsl (optional, enables cross-backend
comparison against `cute-dsl`)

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

- Warm CUPTI GPU kernel-time check on B200 (SM100, CUDA 13.0,
`flashinfer.testing.bench_gpu_time(..., enable_cupti=True,
dry_run_iters=20, repeat_iters=80)`, `dtype=bfloat16`, `n=4096`):
- `nvfp4_quantize(..., backend="cuda")`: `m=32` `6.14 -> 6.14 us`,
`m=256` `8.18 -> 8.19 us`, `m=2048` `12.30 -> 12.29 us`
- `mxfp8_quantize(..., backend="cuda")`: `m=32` `8.19 -> 8.19 us`,
`m=256` `8.19 -> 8.19 us`, `m=2048` `12.29 -> 12.29 us`
- Local correctness check on B200: `pytest -v
tests/utils/test_fp4_quantize.py -k
test_cuda_quantize_partial_warp_and_non_warp_block_dim` — `6/6 passed`.
- Prepared with AI assistance.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved quantization behavior for FP4 and FP8 formats when processing
partial warps and blocks whose dimensions are not aligned to a warp.
* **Tests**
* Added coverage across multiple input sizes, data types, scale-factor
layouts, and quantization configurations, including comparisons with
CuTe-DSL where available. Tests skip CUDA cases when the required FP4
support is unavailable.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [7ca006e](https://github.com/flashinfer-ai/flashinfer/commit/7ca006e162014e98b7e3ccd75185a9f280f4e3fa)

- **作者**: Adrian
- **时间**: 2026-12-09T01:09:52Z
- **提交信息**: test: account for FP8 rounding in MNNVL fusion checks (#10577)

<!-- .github/pull_request_template.md -->

## 📌 Description

Newly scheduled MNNVL dynamic-FP8 tests in #10557 expose false failures
at FP8 rounding midpoints. Equivalent RMSNorm multiplication orders can
differ by one FP32 ULP, yet quantize to adjacent E4M3 values (for
example, 144 versus 160), exceeding the old 5% comparison. The
grouped-FP8 check can also reject correctly rounded midpoint values.

Compare dequantized outputs with the unquantized reference using the
existing TRT-LLM allowance of 0.6 local E4M3 steps: half a step for
quantization plus 0.1 step for intermediate rounding. Share that helper
across the TRT-LLM dynamic and MNNVL dynamic/grouped suites, retaining
exact grouped checks against the kernel's own norm output. Match the
dynamic reference to one-shot BF16 versus two-shot FP32 precision before
quantization. Add CPU regression coverage for midpoint crossings, signs,
subnormals, scales and incorrect outputs.

Both RMSNorm multiplication orders are mathematically valid; kernels are
unchanged.

## 🔍 Related Issues

Related: #10557, where distributed test routing exposed the dynamic-FP8
failures. This fix is based directly on main.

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

- CPU regression suite: 13 passed (`PYENV_VERSION=pt python -m pytest
--confcutdir=tests/cpu tests/cpu/comm/test_fp8_comparison.py -q`). The
old comparison failed all eight midpoint cases; incorrect-code/scale
controls continue to fail as expected.
- Single-GPU numerical replay: original dynamic midpoint reproduction
passes; both precision paths across four seeds and corrupted-code/scale
controls pass. The original grouped comparison also reproduces a false
failure on correctly rounded +/-152, while the replacement passes that
case and grouped references for FP16/BF16/FP32 with group sizes
3/64/128.
- Changed-file pre-commit hooks, guardword scan and whitespace checks
passed. Full distributed eager/graph validation remains pending CI.

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/comm/test_fp8_comparison.py
tests/comm/test_trtllm_allreduce_dynamic_fp8_quant.py
tests/comm/test_trtllm_mnnvl_allreduce_dynamic_fp8_quant.py
tests/comm/test_trtllm_mnnvl_allreduce_group_fp8_quant.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: CPU for the regression helper; Hopper/Blackwell with
supported peer connectivity for distributed fusion tests (four GPUs
covers the regular TRT-LLM/grouped matrices).
- CUDA Toolkit: 12.8+ for grouped FP8 kernels; retain the existing
backend requirements.
- Environment variables: MPI rank environment for MNNVL targets; at
least two ranks for dynamic MNNVL and four for grouped MNNVL.
- Optional packages that must be installed for the tests to run rather
than skip:
PyTorch; MPI/mpi4py for MNNVL tests and NCCL with the existing workspace
requirements for distributed execution.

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

The shared helper preserves the existing TRT-LLM numerical allowance.
The codebase audit found the corresponding grouped MNNVL false rejection
and fixes it here; same-input exact quantizer checks remain exact.

The dynamic MNNVL module currently needs an explicit MPI launch; #10557
adds its scheduler resource declarations. A default single-process
pytest run skips those cases, so passing checks alone do not establish
dynamic MNNVL coverage.

Implementation and validation used AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Standardized FP8 output comparisons across standard, CUDA Graph
replay, one-shot, two-shot, and grouped allreduce scenarios, checking
results against floating-point references.
* Added coverage for FP8 rounding boundaries across multiple scales and
both signs, as well as incorrect scales, excessive differences, sign
mismatches, and NaN outputs.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [727c68e](https://github.com/flashinfer-ai/flashinfer/commit/727c68e965ce7d62493bb34ff44defadb4235457)

- **作者**: Adrian
- **时间**: 2026-12-09T01:08:58Z
- **提交信息**: test: allow cold imports in MXFP8 worker regression (#10585)

<!-- .github/pull_request_template.md -->

## 📌 Description

The unguarded-caller regression starts a caller interpreter and two
clean compile-worker interpreters. Its 40-second outer timeout can
mistake cold imports for a deadlock. Increase that finite guard to 120
seconds and add captured phase markers so timeout failures show whether
imports or worker startup was reached. Caller-reexecution,
worker-execution and process-group cleanup assertions remain intact.

## 🔍 Related Issues

CI test reliability and diagnostics; no separate issue linked.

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
- [x] Affected tests pass (validation below).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: focused CPU validation is sufficient for this change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/gemm/test_mxfp8_precompile.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: none; CPU-only
- CUDA Toolkit: no GPU execution required
- Environment variables: none beyond normal CPU test setup
- Optional packages that must be installed for the tests to run rather
than skip:
  CUTLASS DSL; validated with 4.8.0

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

25 module tests passed. With a controlled 45-second caller-startup
delay, the original 40-second guard failed and the revised test passed
in about 61 seconds. Changed-file pre-commit hooks, including guardword
checks, passed.

The print statements are inside the test child script. Their output is
captured and included on failure. Production precompile code is
unchanged.

Prepared with Codex; the changes and validation were reviewed locally.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Increased the regression test’s timeout to allow more time for startup
and compilation.
* Added progress markers to clarify where the test is during execution.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [52a73fb](https://github.com/flashinfer-ai/flashinfer/commit/52a73fb2e52af7e269c6ac41e10075bedd0275fc)

- **作者**: Zixin Huang
- **时间**: 2026-12-09T01:05:01Z
- **提交信息**: fix(attention): trtllm_batch_decode_with_kv_cache (trtllm-gen) raises instead of writing split-KV partials past an undersized workspace_buffer (#10565)

**Correctness fix.** On B200,
`trtllm_batch_decode_with_kv_cache(backend="trtllm-gen")` with an
undersized `workspace_buffer` writes its split-KV partial results past
the end of the buffer, and nothing raises. With 1 request, 32 query / 8
KV heads, head dim 128, bf16 and 16,384 KV tokens, the decode splits
each KV sequence 18 ways and reduces the splits through global memory.
The bytes right after the workspace change in these numbers:
- 149,806 at a 4 KiB workspace;
- 143,417 at 16 KiB;
- 118,875 at 64 KiB;
- 20,706 at 256 KiB.

In each case the writes end 303,360 bytes after the workspace start. The
output is still bitwise the one from a 256 MiB workspace, so the
overwritten neighbouring memory goes unnoticed. This PR sizes the
partials of the stock split against the space the launcher left for
them. When they do not fit, the call raises `RuntimeError` before the
launch, as the allocator already does for the LSE stats.

## Problem

- `csrc/trtllm_fmha_kernel_launcher.cu` gives the split-KV scratch "the
rest of the workspace buffer". It carves it with size 0, so the
allocator's "Increase the workspace buffer size" check never fires, and
it only records the size in `mMultiCtasKvScratchBytes`.
- The only reader of that size is `fitsMultiCtasKvScratch`
(`include/flashinfer/trtllm/fmha/fmhaKernels.cuh`). It returned `true`
unless the opt-in multi-wave split
(`FLASHINFER_TRTLLM_GEN_MULTI_WAVE_KV_SPLIT`) had changed the split, so
the stock split was never checked.
- The docstring states no size for `workspace_buffer`.

## Fix

- `fitsMultiCtasKvScratch` now also sizes the stock split whenever the
launched kernel reduces through global memory (`GmemReduction` or
`GmemReductionWithSeparateKernel`). The partials take:
- partial stats of SMs x stepQ `float2`, the stock layout
`setKernelParams` builds;
- partial O of CTAs x stepQ x headDimPerCtaV (x2 for 2CtaMma) 2-byte
elements.

This is the formula the multi-wave check already uses, with the stock
size of the stats.
- A stock split that does not fit raises before the launch, in the
allocator's words: `Buffer overflow when allocating memory for
trtllm_gen_scratch_workspace (the split-KV partials of 144 CTAs) with
size 304384, but only 4096 bytes available in AlignedAllocator. Increase
the workspace buffer size.` A split that does not fit while the
multi-wave candidate is being tried still returns `false`, and `run()`
falls back to the stock rule as before.
- The CGA-reduction and single-CTA splits write no partials, so they are
not checked.
- The `workspace_buffer` docstring now says what trtllm-gen keeps there:
  - the LSE stats, when LSE is requested;
- after them, the split-KV partials. With the shipped kernels these take
at most `num_sms * 128 * (8 + 2 * min(head_dim, 256))` bytes, 4.8 MiB
for head dim 128 on 148 SMs.

  It also says that a workspace that is too small raises.

## Tests

Measured on B200 (148 SMs). The workspace is the head of a larger buffer
whose next 16 MiB are filled with `0x5A`.

| workspace | `main`: bytes changed after the workspace | this PR |
|---|---|---|
| 256 MiB, 1 MiB | 0 | runs, 0 changed |
| 256 KiB | 20,706 | `RuntimeError` (needs 304,384) |
| 64 KiB | 118,875 | `RuntimeError` |
| 16 KiB | 143,417 | `RuntimeError` |
| 4 KiB | 149,806 | `RuntimeError` |
| 304,384 bytes, the size the error names | | runs, 0 changed, output
bitwise equal to the 256 MiB call |
| 304,383 bytes | | `RuntimeError` |

Other shapes, measured the same way:
- 98,304 KV tokens, same heads: 149,774 bytes changed at 4 KiB on
`main`, and the same 304,384-byte requirement with this PR.
- With `return_lse=True`, every workspace above is 1,114,112 bytes
larger to make room for the LSE stats. `main` overwrites the same
counts, and this PR raises at the same sizes. The named size plus the
LSE stats (1,418,496 bytes) runs with nothing changed, and one byte less
raises.
- Splits that reduce through CGA shared memory write no partials, and
they still run at a 4 KiB workspace with nothing changed and the same
output: 1 request with 8 / 1 heads and 65,536 KV tokens, and 4 requests
with 32 / 8 heads and 8,192 KV tokens.

New test `test_trtllm_batch_decode_rejects_undersized_workspace`, in
`tests/attention/test_trtllm_gen_attention_decode.py`. It uses 98,304 KV
tokens, which is too long for the 16-split CGA clamp, so the test does
not depend on the board's cluster occupancy. It checks:
- a 4 KiB workspace raises, and nothing past it is written;
- the size the error names runs, writes nothing past the workspace, and
gives the output of a 256 MiB workspace bitwise;
- one byte less raises.

| run | board | `main` | this PR |
|---|---|---|---|
| `test_trtllm_batch_decode_rejects_undersized_workspace` | B200 |
failed (`DID NOT RAISE`) | passed |
| `tests/attention/test_trtllm_gen_attention_decode.py` (`-n 4`) | B200
| not run | 1,114 passed, 397 skipped, 0 failed; 26 errors, all in the
`wave_fill_kv_split` fixture's subprocess (CUDA out of memory next to
the other workers) |
| the `wave_fill`, `multi_wave` and new tests of that file, run alone |
B200 | not run | 69 passed, 1 skipped |
| `test_trtllm_gen_token_sparse.py`,
`test_trtllm_gen_block_sparse_decode.py`,
`test_trtllm_gen_sparse_mla_dsv4.py`, `test_mla_page.py`,
`tests/trace/test_trtllm_batch_decode_reference_correctness.py` | B200 |
not run | 73 + 78 + 119 + 98 + 4 passed |
| `tests/attention/test_trtllm_gen_mla.py` (`-n 4`) | B200 | not run |
8,390 passed, 12,375 skipped, 6 failed: the
`reads_rows_after_the_dependency_wait` tests, whose helper extension
failed to build next to the other workers |
| those 6 tests, run alone | B200 | 6 passed | 6 passed |

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Decode operations now check workspace capacity for applicable KV-cache
split configurations and report an error when the buffer is too small,
helping prevent out-of-bounds writes. When a stock split does not fit
and multi-wave selection is allowed, the operation can retry using the
stock split rule.
* **Documentation**
* Clarified workspace use for decode statistics and partial results,
including sizing guidance, retry behavior for undersized allocations,
and errors when the default split cannot fit.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [203b59e](https://github.com/flashinfer-ai/flashinfer/commit/203b59ece430e1effcc10377b3020c872c24c8c3)

- **作者**: Adrian
- **时间**: 2026-12-09T00:42:17Z
- **提交信息**: test: preflight SM120 MegaMoE integration prerequisites (#10520)

<!-- .github/pull_request_template.md -->

## 📌 Description

Two single-rank SM120 MegaMoE integration tests attempted initialization
in environments that the existing runtime explicitly rejects. Run the
existing NCCL-only process and GPU-topology guards before allocating the
test problem. Only the explicit NVSHMEM-loaded guard and exact
unknown-NUMA-node -1 guard become explanatory skips. Unexpected CUDA,
topology, import, and build errors still propagate. Production guards
are unchanged. Load the lightweight guard modules without initializing
the kernel package first; five CPU cases protect the narrow skip
boundary.

## 🔍 Related Issues

No linked public issue.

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
reviewers may adjust):
`tests/cpu/moe_ep/test_sm120_runtime_prerequisites.py
tests/moe_ep/test_moe_ep_sm120_nvfp4_cutedsl_mega.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: None for CPU tests; one SM120 GPU for the two
affected single-rank tests, with a valid NUMA mapping.
- CUDA Toolkit: Compatible with the SM120 MegaMoE build and its
qualified runtime.
- Environment variables: WORLD_SIZE=1 for affected integration tests;
use the backend-qualified runtime configuration.
- Optional packages that must be installed for the tests to run rather
than skip: PyTorch in a qualified NCCL-only process, cuda-python
bindings, CuTe DSL and the SM120 MegaMoE backend dependencies.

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

After rebasing: five CPU preflight cases passed. Qualified SM120 GPU
validation remains pending. This change identifies unsupported test
environments; it does not repair their dependencies/topology or provide
GPU coverage when skipped.

Changed-file pre-commit hooks, including the guardword scan, passed. The
all-files hook checkbox is intentionally unchecked because validation
was scoped to changed files.

Prepared with AI assistance; GPU validation remains explicitly noted
above where applicable.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Added coverage for runtime prerequisite checks used by single-rank
SM120 integration tests, including NVSHMEM conflicts and unknown NUMA
nodes.
* Unsupported environments are now skipped with a reason, while
unrelated runtime errors continue to be raised.
* Added checks for environments where the guard and GPU topology meet
the prerequisites.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4884
- **最后更新**: 2026-12-10T07:34:00Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: William Lin

## AI分析总结

## 提交分析：[4c41c99] Add FastPAN2 inference (PDD sampler, VSA2 kernel) (#2124)

### 1. 主要更新类型
**功能新增**（兼有性能优化成分）：为项目引入 FastPAN2 模型的推理能力，包含新采样器（PDD sampler）和新注意力/序列核实现（VSA2 kernel）。

### 2. 关键变更点及与项目方向的关系
- 新增 FastPAN2 推理管线：FastVideo 定位为高效的视频生成框架，持续集成各类先进视频/图像扩散模型的高速推理实现，本次提交延续了这一"模型覆盖扩展"的主线。
- 引入 **PDD 采样器**：一种新的扩散/流匹配采样调度策略，直接影响生成质量与推理步数效率，属于框架核心采样能力的增强。
- 引入 **VSA2 kernel**：推测为 Visual Sequence Attention 第二代定制算子（或类似的高效注意力核），与 FastVideo 一贯依赖自定义 Triton/CUDA kernel 提升吞吐的工程路线一致。
- PR 编号 #2124 表明项目迭代非常活跃，社区/团队贡献流程成熟。

### 3. 对项目的影响和潜在意义
- **扩展模型生态**：用户无需自行实现即可使用 FastPAN2，降低使用门槛，增强框架作为"多模型统一高速推理底座"的价值（与 README 中 Uniserve、Dreamverse Harness 等协同生态呼应）。
- **采样与算子双层优化**：PDD 与 VSA2 同时落地，意味着在算法层（更少步数、更稳轨迹）和系统层（更快 kernel）同步提升推理效率，符合 FastVideo"快"的核心卖点。
- 潜在风险：新 kernel 需要跨 GPU 架构验证兼容性，新采样器需要与既有 VAE、调度器充分联调。

### 4. 值得关注的技术点
- PDD 采样器的数学形式（是否为确定性概率扩散/蒸馏式采样）及其与传统 Euler/Heun 的质量-速度权衡。
- VSA2 kernel 相对 VSA1 的改进方向：是内存布局优化、融合算子，还是支持更长序列/更高分辨率。
- 推理入口的 API 设计是否与既有模型接口保持统一，便于 Cookbook 文档化。

### 5. 对项目发展的总体影响
结合 README，FastVideo 以文档 + Cookbook + 生态项目（Dreamverse Harness、Uniserve）构建完整服务体系。本次提交从底层补齐 FastPAN2 的高性能推理能力，属于"核心引擎强化"型更新：既丰富了可支持的模型矩阵，又通过采样器与 kernel 的双重创新巩固了性能领先定位。这类提交会进一步支撑后续文档、示例和上游集成，推动项目向更全面、更高效的视频生成基础设施演进。

## 详细提交记录

### [4c41c99](https://github.com/hao-ai-lab/FastVideo/commit/4c41c999980f4597d768342d5be3dd7dcd5d25b9)

- **作者**: William Lin
- **时间**: 2026-12-09T06:38:56Z
- **提交信息**: [feat] Add FastPAN2 inference (PDD sampler, VSA2 kernel) (#2124)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35083
- **最后更新**: 2026-12-10T10:25:40Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 4
- **主要提交者**: YiYi Xu, apolinário, regisss

## AI分析总结

# huggingface/diffusers 昨日提交分析

## 1. 主要更新类型
- **功能新增**：Ideogram 4.6 dev 管线（占比最大、最核心）
- **文档更新**：简体中文 README、贡献指南改版
- **CI/基础设施修复**：XPU workflow 修复、移除过期 issue 模板

## 2. 关键变更点及与项目方向的关系
- **Ideogram 4.6 管线落地**（#15555）：这是 diffusers 作为"多模型扩散管线库"核心使命的直接体现。该提交经过多次重建（原 PR 因误合并被 revert），最终包含完整实现：magic-prompt 上采样以模块化 block 形式提供、批量 edit block、参考图像 latent 在 denoise group 中打包等。说明项目正积极跟进 Ideogram 系列最新模型，保持对 SOTA 文生图/编辑模型的覆盖。
- **中文本地化**（#14707）：与英文 README 1:1 对齐，降低中文社区贡献门槛，呼应项目国际化方向。
- **贡献流程重构**（#15428）：移除 "Good first issue" 标签，改为强调 bug 报告与真实用例复现，同时新增对 AI agent 报告问题的要求——反映项目在 AI 辅助开发时代重新定义人机协作的贡献边界。

## 3. 对项目的影响和潜在意义
- Ideogram 4.6 扩展了项目在图像编辑（image editing）场景的能力，尤其参考图像条件化（reference-conditioned）编辑流程更完善。
- 中文文档 + 贡献指南优化，可能改善新贡献者（含 agent）的留存率与 issue 质量，减少无效"good first issue"涌入。

## 4. 值得关注的技术点
- **guidance_scale 语义变化**：管线保留 guidance_scale 属性但默认 1.0，无 unconditional transformer、每步单次 transformer pass——这是一种"无 CFG"设计，同时允许 step-end 回调动态修改 guidance，兼顾性能与灵活性。
- **测试容差策略**：save/load 测试用 atol=1e-5，原因是内存对齐差异导致 CPU matmul 最后一位舍入（max 4.8e-7）——精确的浮点可复现性工程实践。
- **离网格编辑的 resize 策略**：参考图不在 32px token 网格时，改为在网格上生成后用 PIL bicubic 对 8-bit 图像 resize（对齐官方推理代码），精度从 ~10/255 提升到 max 2/255——展示了与参考实现逐位对齐的严谨性。
- **modular before_denoise 架构**：管线与其 modular 副本同步维护，docstring 需 `make quality` 通过，说明项目采用"声明式 modular 管线 + 传统管线"双轨制。
- 提交署名中出现 Claude Fable 5.2 等 AI co-author，印证贡献指南中对 agent 协作的正式承认。

## 5. 基于项目背景的综合影响
README 显示 diffusers 遵循 Apache 2.0，是 HuggingFace 生态的核心扩散模型库。昨日提交呈现出"三条腿"的发展模式：**模型覆盖**（Ideogram 4.6 保证库的时效性与竞争力）、**工程质量**（浮点容差、CI 修复、测试严谨性）、**社区治理**（中文化 + 贡献指南重写 + agent 规范）。其中贡献指南的转变尤其值得注意——项目正从"靠大量 good first issue 拉新"转向"以真实 bug 报告和高质量讨论为核心贡献"，这与 AI agent 大量参与开源的现实相适应，可能长期影响项目的 issue 密度与贡献者结构。总体而言，这些提交让 diffusers 在保持模型前沿覆盖的同时，也在为 AI 时代的协作开发模式建立规范。

## 详细提交记录

### [7db8167](https://github.com/huggingface/diffusers/commit/7db8167bea15e9ee2db2dc23d0436ddfa6f719a8)

- **作者**: apolinário
- **时间**: 2026-12-09T18:08:48Z
- **提交信息**: Add Ideogram 4.6 dev (#15555)

* Ideogram 4.6: pure copy of Ideogram 4 files (stacking base)

Recreated from #2: the same changes, on top of the revert of the accidental
merge of #2, #3 and #20 into main.

* Implement Ideogram 4.6

Recreated from #3, including #20 (magic-prompt upsampling as modular
blocks), which was merged into it: the same changes, on top of the
recreated #2.

* Ideogram 4.6: fix docstring wrapping and the failing pipeline tests

- Rewrap the docstrings `make quality` flags (the pipeline and its copy in the
  modular before_denoise).
- Keep guidance_scale on the pipeline (guidance_scale property), read each
  step, so step-end callbacks can change it as in other diffusers pipelines.
  The default guidance_scale=1.0 path is unchanged.
- test_has_no_classifier_free_guidance asserted there is no guidance_scale,
  which is optional now; it checks there is no unconditional transformer and
  one transformer pass per step by default instead.
- test_save_and_load: compare with atol=1e-5. The weights round-trip exactly,
  but loaded weights can sit at another memory alignment, which changes the CPU
  matmul's last-bit rounding (max 4.8e-7).

* Ideogram 4.6: resize off-grid edits like the reference code

An edit whose reference is off the 32-pixel token grid is generated on the
grid and resized back to the reference's size. Resize the decoded 8-bit image
with PIL's bicubic filter, as Ideogram's inference code does, instead of
torch bicubic on the float image (up to 10/255 per pixel apart before; now
62.4 dB, max 2/255 in float32, like the on-grid cases). Same change in the
modular edit decode step.

* Ideogram 4.6: pack reference latents in the denoise group

The reference image encoder returns the normalized latents of each
reference image as a list of (1, C, H, W) tensors, and
Ideogram46ImageConditionedPrepareAdditionalInputsStep packs them into
tokens. The reference_grids output is no longer needed.

* Ideogram 4.6: batched edit blocks, and use them in the LoRA trainer

The edit blocks accept a list of prompts, with reference images either
shared by every prompt or given as one list per prompt. The trainer
builds its text and reference conditioning from these blocks, and uses
the modular pipeline for validation and for saving the LoRA, so it no
longer needs Ideogram46Pipeline.

* Ideogram 4.6: address review (Hub prompt enhancer, configs, offloading, tests)

- Move the magic-prompt upsampler blocks and LM head out of the library into
  ideogram-ai/Ideogram-4.6-dev-prompt-enhancer (loaded with trust_remote_code);
  the LoRA stays in the model repo.
- Pad prompts to the longest one; max_sequence_length is only a limit.
- mu/std/alpha, max_sequence_length and min_image_side are pipeline configs
  (ConfigSpec on the modular blocks).
- Move input validation into check_inputs; raise before generating when
  snapback needs opencv and it is missing.
- Require transformers>=5.18.0 for tie_last_hidden_states; call the text
  encoder's forward in the standard pipeline so model offloading works.
- Forward attention_kwargs in the modular denoiser (LoRA scale was ignored).
- Restore reference_patch_size on the modular pipeline and drop its stale
  Copied from marker.
- Tests: tester-config pattern for the pipeline tests, new modular suite.

* Ideogram 4.6: sync copied code with upstream main (make fix-copies)

* Ideogram 4.6: regenerate modular auto docstrings

---------

Co-authored-by: Jin <jin.li@ideogram.ai>
Co-authored-by: yiyixuxu <yixu310@gmail.com>

### [1b352f6](https://github.com/huggingface/diffusers/commit/1b352f6eae23eff84607fc7d2a023f00fd9cc14b)

- **作者**: YiYi Xu
- **时间**: 2026-12-09T03:26:03Z
- **提交信息**: Remove the Remote VAE pilot feedback issue template (#15545)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [558b74a](https://github.com/huggingface/diffusers/commit/558b74a3257746a1f0fb29ef31c41d24febd2a6d)

- **作者**: YE
- **时间**: 2026-12-09T03:15:51Z
- **提交信息**: docs: add Simplified Chinese translation (README.zh.md) (#14707)

* docs: add Simplified Chinese translation (README.zh.md)

Signed-off-by: YE <yyyyy.yeyuhe@gmail.com>

* docs: align README.zh.md 1:1 with English README per review feedback

Signed-off-by: YE <yyyyy.yeyuhe@gmail.com>

* docs: update Good first issues link per @stevhliu review

Signed-off-by: YE <yyyyy.yeyuhe@gmail.com>

---------

Signed-off-by: YE <yyyyy.yeyuhe@gmail.com>

### [ad2d8cb](https://github.com/huggingface/diffusers/commit/ad2d8cb9521b5357ad14240c55f2f2364efc757c)

- **作者**: regisss
- **时间**: 2026-12-09T02:29:40Z
- **提交信息**: Fix runner name in XPU CI workflow (#15537)

Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [4294bc3](https://github.com/huggingface/diffusers/commit/4294bc3328b6a26bf90a5ec3e9ce1685987494fb)

- **作者**: YiYi Xu
- **时间**: 2026-12-09T00:04:41Z
- **提交信息**: [docs] update contribution guide (#15428)

* [docs] update contribution guide: issues and discussion first

- remove "Good first issue"; fold "Good second issue" and MVP
  into a "contributions-welcome" section
- add a section on "idea-contribution-welcome" issues
- put more weight on bug reports and issue discussion as
  contributions; ask for real-use-case reproductions
- AGENTS.md: ask agents to report potential issues to the user

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Apply batched suggestions from code review

Co-authored-by: Steven Liu <59462357+stevhliu@users.noreply.github.com>

* Address review: encourage reporting, keep issues short, fix broken link

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* Fix typo in contribution guide

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Steven Liu <59462357+stevhliu@users.noreply.github.com>

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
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


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13484
- **最后更新**: 2026-12-10T08:40:08Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39649
- **最后更新**: 2026-12-10T10:22:24Z

## 提交统计

- **昨日提交总数**: 101
- **提交者数量**: 58
- **主要提交者**: Qiaolin Yu, Michael, Shengbo Teng

## AI分析总结

# SGLang 昨日 101 个提交合并分析

## 1. 主要更新类型
- **性能优化约 30 条**：注意力核、投机解码、采样、调度器、AMD/NPU 内核、LoRA、beam search、diffusion 等推理热点。
- **Bug 修复约 35 条**：hicache、DSA、MoE、多模态、线性注意力、logprob、PD 连接重发、CI 稳定性等核心路径。
- **功能新增约 16 条**：KV 分片存储后端、调度钩子、会话流式共享、GGUF/GGML 混合精度权重、rust-server 扩展、统一内存 PD、qwen4 辅助隐藏状态捕获。
- **文档、测试与重构若干**：Intel、昇腾 NPU、AMD 部署 Cookbook 与测试覆盖率补充，另有 CI 标签整理与 scheduler 重构。

## 2. 关键变更与项目方向
SGLang 的目标是为 LLM 与多模态模型提供高速推理，本批提交紧扣这一主线：
- **投机解码生态深化**：EAGLE3/DFlash/DSpark 草稿模型的辅助状态捕获、草稿 KV 图预构建、与插件运行时绑定、top-1 取样复用 argmax，形成完整的优化链。
- **分离式部署走向生产可靠**：PP prefill 结果排序、parked send 等待、bootstrap backlog 提升、busy counter 钩子，加上统一内存 PD + DFlash 草稿与 radix 页回收。
- **分层缓存走向统一**：SWA 回放前缀保留、KVCacheConfigurator 可扩展池类、HiCache page_unified 覆盖 DeepSeek V4/V4.1 与 DSA pool，支撑长上下文与分层架构。
- **多硬件并进**：AMD gfx950/gfx1250 的 Qwen4 Day0 内核（QSA、M-RoPE 融合、GDN 打包）、NVIDIA SM90/SM121 稀疏与 FP8/NVFP4 内核、昇腾 NPU 测试与 Cookbook、Intel BMG/Xeon 配方，异构硬件已是核心战略。
- **架构级重构**：AsyncPP 将 PP 主机消息接收移入线程，pipeline parallelism 正在系统性异步化；Mamba2/LFM2/Lightning 线性注意力 PP 稳定性修复，为长序列与新型架构铺路。

## 3. 项目影响与潜在意义
- **稳定性提升**：修复 TypeError、内存借用冲突、Mamba 状态池、CUDA coredump、多模态会话媒体保留、PD 连接重发等生产缺陷，降低随机故障概率。
- **性能收益**：采样 in-place 过滤与跳过恒等 renorm、调度中输出先于 KV 释放、iHC+RMSNorm 集群核与 fused prefix K、qsa 稀疏 prefill 就地执行、torch intra-op 线程限制、beam decode 图复用，累计吞吐与延迟改善可观。
- **生态与易用性**：Cookbook 大幅扩充降低新硬件、新模型的落地门槛；rust-server 补齐 n、output limits、logit_bias、top_logprobs 并新增 per-request 扩展缓冲，加速追赶 Python 实现的功能对齐。
- **工程质量**：按改动范围只跑 cli 测试、去 flaky、超时与轮询策略调整，降低大仓维护成本。

## 4. 值得关注的技术点
- **AI 辅助开发常态化**：多个提交由 Claude Opus、Cursor、Copilot 等共同署名，已进入内核级调优工作流，这对提交审查质量提出新要求。
- **内存与带宽精细压榨**：logprob 复用前向图区间、跳过冗余 clone、host flag 直读跟踪槽，体现零拷贝理念。
- **投机解码与注意力核深度耦合**：验证核写入 strided scratch、pending index-key 环按多行投机步扩容，属前沿 kernel 设计。
- **低比特量化路径收敛**：modelopt 支持 packed GGML 混合精度权重、SM100 MXFP4 runner 清理不可达分支。
- **simulator 对齐原生 serving 的 KV 布局与时序**，可用于更可信的容量规划；scheduler 移除 load-scaled shortest-prefill-first 是有意精简，需关注其对长上下文负载的影响。

## 5. 整体评价
这批记录表明 SGLang 正从"快速推理引擎"演进为"多硬件、多架构、生产级推理平台"：以大量修复与性能微调夯实正确性和效率，以投机解码、分离式部署、异步 PP、分层缓存与 rust-server 为下一阶段大规模分布式推理铺路。使用者升级后将在多硬件部署、前沿模型支持和生产稳定性上获得直接收益；贡献者则受益于 NVIDIA、AMD、昇腾、Intel 多线并进与 Cookbook 体系的完善。项目整体处于高活跃度的功能深化与平台成熟化阶段，为更大规模的模型支持和商业化部署奠定基础。

## 详细提交记录

### [141f199](https://github.com/sgl-project/sglang/commit/141f199732082a40ec9bad308cc72bae2d2bf2e9)

- **作者**: Serge Panev
- **时间**: 2026-12-09T23:32:44Z
- **提交信息**: [Fix] mem-cache: Retain SWA behind the replay-trimmed prefix frontier (#52940)

Co-authored-by: Cheng Wan <cheng.wan@radixark.ai>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [10aa308](https://github.com/sgl-project/sglang/commit/10aa308dfaf57c74b4596ce0d2788f2a02fb6357)

- **作者**: YAMY
- **时间**: 2026-12-09T23:31:28Z
- **提交信息**: [Fix] disagg: Make PP prefill result and parked sends wait for earlier launched forwards (#56594)

Co-authored-by: Claude <noreply@anthropic.com>

### [a1fa4f1](https://github.com/sgl-project/sglang/commit/a1fa4f141bff2635ab508b1cedc4789dcf55c267)

- **作者**: metamergebot
- **时间**: 2026-12-09T23:25:18Z
- **提交信息**: [Perf] logprob: Build flat prompt top logprobs from the forward's spans without a list per row (#56593)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [0262a7b](https://github.com/sgl-project/sglang/commit/0262a7b30aaa7401cf1de4e9676e5708be541735)

- **作者**: metamergebot
- **时间**: 2026-12-09T23:25:11Z
- **提交信息**: [Feat] kv-shard: Let a storage backend set a new chain's page owners; move non-interleaved pools whole in sharded transfers (#56466)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>
Co-authored-by: bingxche <bingxche@users.noreply.github.com>

### [8a81630](https://github.com/sgl-project/sglang/commit/8a8163001b905f8191827e55266be4b6c2694d5c)

- **作者**: metamergebot
- **时间**: 2026-12-09T23:19:01Z
- **提交信息**: [Fix] logprob: Reserve the LM-head weight copy when logits borrow graph-pool memory (#56465)

Co-authored-by: Lucia Fang <116399278+luccafong@users.noreply.github.com>
Co-authored-by: luccafong <luccafong@users.noreply.github.com>
Co-authored-by: bingxche <bingxche@users.noreply.github.com>

### [23ba53c](https://github.com/sgl-project/sglang/commit/23ba53c0ed5449c254400e7d7000f6d351915450)

- **作者**: metamergebot
- **时间**: 2026-12-09T23:18:31Z
- **提交信息**: [Feat] scheduler: Add a hook for when a prefill step ends in the busy counter (#56460)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: CuiCoco <CuiCoco@users.noreply.github.com>

### [358f668](https://github.com/sgl-project/sglang/commit/358f668d295817c4ada0e35bcc48d161b16c827a)

- **作者**: Inesh Reddy Chappidi
- **时间**: 2026-12-09T23:11:06Z
- **提交信息**: [Fix] ci: Pin the unified-memory SWA PD parity test to the FlashInfer MXFP4 MoE runner (#56101)

### [0f853ba](https://github.com/sgl-project/sglang/commit/0f853ba6428ba9a1788cb0b7afa97e54ce661b4b)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-09T23:08:31Z
- **提交信息**: [Feat] qwen4: Capture aux hidden states for EAGLE3 and DFlash drafts (#55681)

Co-authored-by: Aaron Li <aaron.linear@gmail.com>

### [ed0996e](https://github.com/sgl-project/sglang/commit/ed0996eca6240b2ef5ec369af843c5104e125e72)

- **作者**: Chengze Fan
- **时间**: 2026-12-09T23:04:26Z
- **提交信息**: [Fix] [AMD] jit: Fall back to rocminfo for compile targets (#55475)

Co-authored-by: Claude Code <noreply@anthropic.com>

### [d6d3bba](https://github.com/sgl-project/sglang/commit/d6d3bbaa41259c0b07d3e64eabda16a3163c2695)

- **作者**: Cheng Wan
- **时间**: 2026-12-09T23:03:08Z
- **提交信息**: [Fix] linear-attn: Write verify scratch at PP-stable rows in Mamba2, LFM2 and Lightning (#56623)

### [9bdc40d](https://github.com/sgl-project/sglang/commit/9bdc40d917d63a1d35c2100a4e27fc6ffff6e3e1)

- **作者**: Cheng Wan
- **时间**: 2026-12-09T23:01:41Z
- **提交信息**: [Refactor] linear-attn: Let verify kernels write strided request scratch (#56609)

### [e50029f](https://github.com/sgl-project/sglang/commit/e50029f3177626066d4c9c2f23a887e222fb84b5)

- **作者**: Devashish Lal
- **时间**: 2026-12-09T22:42:02Z
- **提交信息**: [Fix] disaggregation: Raise the Python bootstrap listener backlog (#55239)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [1b038d9](https://github.com/sgl-project/sglang/commit/1b038d9e6295fff5a71423bfbaf1fa1316162617)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-09T22:32:27Z
- **提交信息**: [Fix] prefill_delayer: Stop the coalesce mode raising TypeError once a request waits (#56826)

### [ad199ce](https://github.com/sgl-project/sglang/commit/ad199ceaa543194efcd8baed3a7b223e2dc365ae)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-09T22:20:47Z
- **提交信息**: [Fix] server_args: Drop the unimplemented `priority` choice of --schedule-policy (#56827)

### [f5a48c8](https://github.com/sgl-project/sglang/commit/f5a48c88b90837bb18f68754fd7b4dae18dc83a8)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-09T22:13:08Z
- **提交信息**: [Fix] qsa: Fall back from the SM121 KDA varlen kernel and allow the FP8 indexer on SM120 (#55679)

Co-authored-by: BBuf <1182563586@qq.com>
Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: yz-wqf <qingfu.wei@radixark.ai>

### [88e826e](https://github.com/sgl-project/sglang/commit/88e826ec0fd9a28e66a610024d9d3a065d31a210)

- **作者**: metamergebot
- **时间**: 2026-12-09T22:08:23Z
- **提交信息**: [Feat] mem_cache: Let a KVCacheConfigurator subclass supply the hybrid SWA pool class (#56459)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: jaewonlee-fb <jaewonlee-fb@users.noreply.github.com>

### [a7771e8](https://github.com/sgl-project/sglang/commit/a7771e894d8b301ee8519888ce6ed66a960a53bf)

- **作者**: Yikai Zhang
- **时间**: 2026-12-09T22:02:25Z
- **提交信息**: [Perf] [AMD] deepseek-v4.1: Default decoder SWA bounded replay on for PD prefill on ROCm (#55088)

Co-authored-by: Jin Pan <47354855+jhinpan@users.noreply.github.com>
Co-authored-by: Jinwei Yao <55192557+Monstertail@users.noreply.github.com>

### [9ff53d6](https://github.com/sgl-project/sglang/commit/9ff53d642946075986a492ab225b77ece303582c)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-09T21:41:28Z
- **提交信息**: [Feat] qsa: Size the pending index-key ring for multi-row speculative steps (#55678)

Co-authored-by: Aaron Li <aaron.linear@gmail.com>

### [8d65473](https://github.com/sgl-project/sglang/commit/8d654739c33ad1192222474a5674fa7ea6f30ceb)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-09T21:40:51Z
- **提交信息**: [Fix] lint: Apply ruff format to `sampler.py` (#56824)

### [83076a0](https://github.com/sgl-project/sglang/commit/83076a04f0437aed15130c9141b2d1a8a9e1c00f)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-09T21:32:32Z
- **提交信息**: [Feat] spec: --load-url for PD decode and count attention-DP ranks in dspark_sps_profiler (#56472)

### [a745baf](https://github.com/sgl-project/sglang/commit/a745bafa90d6ac6d8b7f2ee9ff8c944497cff6fa)

- **作者**: Yuwei An
- **时间**: 2026-12-09T20:38:23Z
- **提交信息**: [Perf] DFlash: Capture aux draft-KV append graphs at startup over decode buckets (#55462)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b74e92a](https://github.com/sgl-project/sglang/commit/b74e92a7bdec7577c55afb543c76320c411fa809)

- **作者**: Yinwei Dai
- **时间**: 2026-12-09T20:29:30Z
- **提交信息**: [Feat] session: Fork a streaming session by reference (#55135)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [aa2e08f](https://github.com/sgl-project/sglang/commit/aa2e08fa8713cfe5c6e18be36e1869c0dda88056)

- **作者**: colman08
- **时间**: 2026-12-09T19:38:41Z
- **提交信息**: [Perf] sampling: skip identity top_p/top_k renorm in min_p and filter sorted probs in-place (#55990)

Co-authored-by: colman08 <365821916+colman08@users.noreply.github.com>

### [eb0cca7](https://github.com/sgl-project/sglang/commit/eb0cca77ce147525a6fea053f7eea606c34161a7)

- **作者**: Eric.Chin.AMD
- **时间**: 2026-12-09T18:30:34Z
- **提交信息**: [Doc] [AMD] cookbook: Move the GLM-5.2 MI355X AgentX recipe to the rocm724-mi35x-20261202 and put DCP4 on HiCache (#56770)

### [f0707d2](https://github.com/sgl-project/sglang/commit/f0707d2d2e98678a14206ce34abf7193644cd272)

- **作者**: amote-i
- **时间**: 2026-12-09T13:14:40Z
- **提交信息**: [Doc] [NPU] docs: add cookbook for qwen3-vl (#56640)

### [7c7718f](https://github.com/sgl-project/sglang/commit/7c7718f1deea260826160ff750c26193d90deca7)

- **作者**: amote-i
- **时间**: 2026-12-09T13:10:02Z
- **提交信息**: [Doc] [NPU] cookbook: add cookbook for MiniMax-M3 (#56718)

### [8151f2b](https://github.com/sgl-project/sglang/commit/8151f2be2c8c27384680f204f391886a92396e92)

- **作者**: shun8686
- **时间**: 2026-12-09T13:03:59Z
- **提交信息**: [CI] NPU: Raise extra-a coverage collection timeouts (#56720)

### [2814608](https://github.com/sgl-project/sglang/commit/2814608a6cf96c61472f3c99433c520b945525a2)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-09T10:58:18Z
- **提交信息**: [Fix] qwen4_exp: Read the AITER switch through use_aiter() (#56689)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [351ae68](https://github.com/sgl-project/sglang/commit/351ae68f0d4f424ef748c44fbfbe92bda50f08e8)

- **作者**: Dan Jiang
- **时间**: 2026-12-09T10:57:58Z
- **提交信息**: [Perf] [NVIDIA] minimax-m3: SM90 FP8-KV sparse prefill block selection kernels (#55234)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3796891](https://github.com/sgl-project/sglang/commit/3796891e0b4080dad5d682190ad2d1f6a7c725f8)

- **作者**: Dan Jiang
- **时间**: 2026-12-09T10:57:51Z
- **提交信息**: [Perf] [NVIDIA] hunyuan_v4_flash: Run small-batch iHC post + pre + RMSNorm in a cluster CUDA kernel on SM90 (#53685)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [16f7f87](https://github.com/sgl-project/sglang/commit/16f7f87814fb8857f8f52aa26dbfff913ee138ee)

- **作者**: YAMY
- **时间**: 2026-12-09T10:55:45Z
- **提交信息**: [Perf] spec: take the EAGLE draft top-1 with the sampler's argmax (#51052)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [dd1eb5f](https://github.com/sgl-project/sglang/commit/dd1eb5fc92c12151ad04fe9032a2738af658325a)

- **作者**: YAMY
- **时间**: 2026-12-09T10:55:03Z
- **提交信息**: [Perf] hicache: read a running request's empty tracking slot from its host flag (#51061)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [1f1056c](https://github.com/sgl-project/sglang/commit/1f1056cd08c99883902cdc0e53974b8ac4f43515)

- **作者**: Lee Nau
- **时间**: 2026-12-09T10:54:07Z
- **提交信息**: [CI] wait-for-jobs: Give GitHub server errors a longer run of failed polls (#56085)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [908daa1](https://github.com/sgl-project/sglang/commit/908daa1f92e2b0ce02b683630bf7a5facc2926d2)

- **作者**: YAMY
- **时间**: 2026-12-09T10:49:03Z
- **提交信息**: [Feat] speculative: Bind the DSpark round to a plugin runtime (#54361)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Oasis-Git <ayw.sirius19@gmail.com>

### [3d3b189](https://github.com/sgl-project/sglang/commit/3d3b1897043c9818f1e2717642bdccb0e7d9c8bc)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-09T10:45:48Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches (Qwen3.8 H200 concurrency points, Muse Spark GB300 on main) (#56672)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3794666](https://github.com/sgl-project/sglang/commit/3794666d3c540f723ddc3ad2d38cd360874bfa2c)

- **作者**: SeaAsters
- **时间**: 2026-12-09T10:28:22Z
- **提交信息**: [Test] [NPU] rl: Phase 3 coverage for LoRA tensor loading and weight-version spans (#52537)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [aed0ccf](https://github.com/sgl-project/sglang/commit/aed0ccfdd45040a667dd5797bf0dbebe84e2c193)

- **作者**: SeaAsters
- **时间**: 2026-12-09T10:27:50Z
- **提交信息**: [Test] [NPU] rl: Add phase 2 routed expert and deterministic inference coverage (#50295)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [ab364a0](https://github.com/sgl-project/sglang/commit/ab364a0258ca266f3d7ada9727d0881ffc5f7481)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-09T10:14:20Z
- **提交信息**: [Fix] [AMD] quark: do not declare the MiniMax-M3 TP8 MoE pad to CK-Tile (#49286)

### [5efb435](https://github.com/sgl-project/sglang/commit/5efb435ac575273afc432a414d187276f6a55d54)

- **作者**: Chen Cheng
- **时间**: 2026-12-09T10:14:14Z
- **提交信息**: [Perf] [NVIDIA] inkling2: Run far keys unmasked and prefetch the bias in Hopper DSpark verify on an MXFP8 KV cache (#54660)

### [ac18712](https://github.com/sgl-project/sglang/commit/ac18712fde30b8bbfd3d7cd2c0e1f0a27483ab56)

- **作者**: pllimax
- **时间**: 2026-12-09T10:13:47Z
- **提交信息**: [Test] [NPU] dsv4: Align c128 sidecar unit tests with block-endpoint publishing (#56694)

Co-authored-by: pllimax <pllimax@users.noreply.github.com>

### [eb4c5fc](https://github.com/sgl-project/sglang/commit/eb4c5fc3f73a8784584b62c2ece421b13ff613d6)

- **作者**: Muqi Li
- **时间**: 2026-12-09T10:12:31Z
- **提交信息**: [Perf] models: Skip redundant hidden_states.clone() in Qwen2Moe dual-stream when experts are non-inplace (#52989)

### [c8a0c01](https://github.com/sgl-project/sglang/commit/c8a0c0108df456f439a3d8ef824c097a2328fd1d)

- **作者**: Cheng Wan
- **时间**: 2026-12-09T09:28:02Z
- **提交信息**: [Chore] model-execution: Trim redundant comments and tests (#55785)

### [e2eceb4](https://github.com/sgl-project/sglang/commit/e2eceb4f8c9a7204add2fd11289f1b9f97de5a8c)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-09T09:19:12Z
- **提交信息**: [Fix] hyperconnection: Import is_hip (#56638)

### [03f956e](https://github.com/sgl-project/sglang/commit/03f956eadd1956662cf85080dd2d64cd6a078ad2)

- **作者**: Yichi Zhang
- **时间**: 2026-12-09T08:45:57Z
- **提交信息**: [Feat] cli: Launch the Cookbook default mode without asking (#56276)

### [b6ca1db](https://github.com/sgl-project/sglang/commit/b6ca1dbcd296c32aac1ad7a9a17259c96a6ab646)

- **作者**: Yichi Zhang
- **时间**: 2026-12-09T08:45:45Z
- **提交信息**: [CI] pr-test: Run only the cli tests for Cookbook command JSON changes (#56273)

### [a1e1b3c](https://github.com/sgl-project/sglang/commit/a1e1b3c8214e253312e233af8d046f3f8134106c)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-09T08:24:28Z
- **提交信息**: [Fix] parser: Detect guarded thinking defaults in chat templates (#55910)

### [e12f061](https://github.com/sgl-project/sglang/commit/e12f061f3a76f4b2818939fe22f4b10d960b01ed)

- **作者**: Weiyan Lin
- **时间**: 2026-12-09T08:15:04Z
- **提交信息**: [Perf] diffusion: Build the package-distributions mapping once per worker (#53295)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [8e17290](https://github.com/sgl-project/sglang/commit/8e172904b7794449f5f18976b3a9ffb46743f99d)

- **作者**: jacky.cheng
- **时间**: 2026-12-09T08:14:04Z
- **提交信息**: [Perf] [AMD] qwen4-exp: Qwen4 Day0-4 Pack the BF16 GDN input projections and take tuned row-major small-M GEMMs on gfx950 (#55193)

Co-authored-by: Thomas Wang <thomawan@amd.com>

### [1ad788d](https://github.com/sgl-project/sglang/commit/1ad788da8052610f049ce6fa91a58f49ef2ead42)

- **作者**: jacky.cheng
- **时间**: 2026-12-09T08:13:03Z
- **提交信息**: [Perf] [AMD] mrope: Qwen4 Day0-3 Rotate 1-D text positions with the fused M-RoPE kernel on HIP (#55192)

### [6dbf121](https://github.com/sgl-project/sglang/commit/6dbf1218c6d81a29782a20c355643d2710420587)

- **作者**: jacky.cheng
- **时间**: 2026-12-09T08:11:58Z
- **提交信息**: [Perf] [AMD] hyperconnection: Qwen4 Day0-2 Fuse the HC combine with the next per-branch norm, and a BLAS prefill mix, on HIP (#55191)

### [77efa09](https://github.com/sgl-project/sglang/commit/77efa0911358e12be5fb61da6deb4c101a7e3d7e)

- **作者**: jacky.cheng
- **时间**: 2026-12-09T08:11:06Z
- **提交信息**: [Perf] [AMD] qsa: Qwen4 Day0-1 Split-K sparse decode and verify attention that reads the KV pool in place on HIP (#55190)

Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: thomawan <thomawan@amd.com>

### [19de9bd](https://github.com/sgl-project/sglang/commit/19de9bdd3910fc9d222c5899487a41d2bd761928)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-09T08:09:41Z
- **提交信息**: [Feat] gguf: Support Bolt E4B Q4_K_M checkpoints (#46874)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [170a887](https://github.com/sgl-project/sglang/commit/170a88755a47c8228fdfb4ad4364979c38760ef0)

- **作者**: Aarne Talman
- **时间**: 2026-12-09T07:41:02Z
- **提交信息**: [Fix] [AMD] docker: Bump TileLang to v0.1.14 for its HIP stub device-properties fix (#55412)

### [e27e232](https://github.com/sgl-project/sglang/commit/e27e2328d7e772222afd954509d6fd899f0b7411)

- **作者**: mqhc2020
- **时间**: 2026-12-09T07:23:39Z
- **提交信息**: [Perf] [AMD] attention: fused prefix K and FP8 MLA prefill attention via ASM FMHA on gfx1250 (#48893)

Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: sogalin_codegen <39478626+sogalin@users.noreply.github.com>

### [789c370](https://github.com/sgl-project/sglang/commit/789c37027bd927a36102d2cc9c7d62e94c5a935e)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-09T07:21:29Z
- **提交信息**: [Fix] multimodal: Derive per-token modalities from item offsets instead of storing them (#56344)

Co-authored-by: yinwei <yinweid@thinkingmachines.ai>

### [35aa932](https://github.com/sgl-project/sglang/commit/35aa932fb9c37be158c9122f0ade5d8b6add089e)

- **作者**: xdtbynd
- **时间**: 2026-12-09T06:34:19Z
- **提交信息**: [Test] [Ascend] unit/npu: Add Ascend NPU unit tests (#56487)

### [4b966fd](https://github.com/sgl-project/sglang/commit/4b966fdb0e8d09647cd1141fc77f3fc0bf5a4c72)

- **作者**: team-ai-agent
- **时间**: 2026-12-09T06:32:59Z
- **提交信息**: [Doc] [Intel] Cookbook: add BMG deployment recipes for diffusion models (#55957)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [f8e8eb8](https://github.com/sgl-project/sglang/commit/f8e8eb8e20d8b2b697a058a6eda5ea03b46f8bf2)

- **作者**: Yuwei An
- **时间**: 2026-12-09T06:19:11Z
- **提交信息**: [Perf] scheduler: Send a finished request's final output before its KV release (#51952)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [2118303](https://github.com/sgl-project/sglang/commit/2118303b0a81ef220f3f170813c0e2b5c7734e6b)

- **作者**: Yinwei Dai
- **时间**: 2026-12-09T06:06:56Z
- **提交信息**: [Feat] session: A streaming session can share its history on every turn (#55134)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [f35b8b9](https://github.com/sgl-project/sglang/commit/f35b8b9cd24dd4e86a42fe881801a0edeb6149b1)

- **作者**: team-ai-agent
- **时间**: 2026-12-09T05:58:09Z
- **提交信息**: [Doc] [Intel] cookbook: add validated Xeon recipes for 10 autoregressive and VLA models (#54980)

### [503e9d0](https://github.com/sgl-project/sglang/commit/503e9d07c862e9dbaeb0035303ec0d17e6b29716)

- **作者**: YAMY
- **时间**: 2026-12-09T05:43:44Z
- **提交信息**: [Fix] hicache: Extend a refused Mamba host load-back from the device anchor's state, not a cleared slot (#52660)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b5478c0](https://github.com/sgl-project/sglang/commit/b5478c0807ac373cc1d3cebc6db16c618aff0488)

- **作者**: dqh1900013087-tech
- **时间**: 2026-12-09T05:22:51Z
- **提交信息**: [Fix] [Ascend] hicache: Prewarm DeepSeek-V4 AiCPU kernels before Mooncake L3 setup (#53084)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [8ee29d2](https://github.com/sgl-project/sglang/commit/8ee29d201c1cc7a7f1ac76afc1d82b063eb29dad)

- **作者**: Devashish Lal
- **时间**: 2026-12-09T05:18:53Z
- **提交信息**: [Fix] tokenizer_manager: Skip CUDA coredumps on non-CUDA platforms (#54327)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [aedbce5](https://github.com/sgl-project/sglang/commit/aedbce50b76bacc9410917cc313d41ec0c5b4348)

- **作者**: Lee Nau
- **时间**: 2026-12-09T04:34:36Z
- **提交信息**: [Fix] [NVIDIA] minimax_m3: Run MSA-v1 NVFP4 decode on SM107 (Rubin) (#55095)

Co-authored-by: Chase Roberts <chaser@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6603c1a](https://github.com/sgl-project/sglang/commit/6603c1ae8a56f98a325e4635eee1d722575c1f3d)

- **作者**: Lee Nau
- **时间**: 2026-12-09T04:33:34Z
- **提交信息**: [Fix] moe: Drop the unreachable BF16-routing SiTU branch from the SM100 MXFP4 runner (#56047)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [651bd87](https://github.com/sgl-project/sglang/commit/651bd87cebcf8b8e10efa2e763516662ac5bd635)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-09T04:31:22Z
- **提交信息**: [Feat] modelopt: Support packed GGML mixed-precision weights (#44563)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Signed-off-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [0e06efd](https://github.com/sgl-project/sglang/commit/0e06efd6fbd8907b11bf6e909154bededc44e01d)

- **作者**: Nguyễn Thế Duy
- **时间**: 2026-12-09T04:28:52Z
- **提交信息**: [Fix] rust-server: Port #44047's bounds on n, output limits, logit_bias and top_logprobs (#50758)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [85a254c](https://github.com/sgl-project/sglang/commit/85a254cbd2721100f5181fd78e842816aeaf5f73)

- **作者**: YAMY
- **时间**: 2026-12-09T04:27:06Z
- **提交信息**: [Fix] dsa: Read paged MQA logits schedule after griddepcontrol_wait (#51313)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [adf6ab6](https://github.com/sgl-project/sglang/commit/adf6ab68c080ed2406c5b059471353ca591f0594)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-09T04:09:45Z
- **提交信息**: [Doc] cookbook: Use 32 resident experts and the decode CUDA graph in the Qwen4-35B-A3B 16 GB recipe (#56240)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [93b812f](https://github.com/sgl-project/sglang/commit/93b812f0dff2969ceb2012f286e7ed8791c80890)

- **作者**: chuyeh
- **时间**: 2026-12-09T04:09:11Z
- **提交信息**: [Doc] cookbook: Restore the Qwen3.8-Flash-Next Mintlify preview (#56364)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [c3d2348](https://github.com/sgl-project/sglang/commit/c3d234801bed9b1a9479c786d240d2c6026837c5)

- **作者**: shun8686
- **时间**: 2026-12-09T04:05:01Z
- **提交信息**: [CI] [NPU] test: Include the partition id in single-node test job names (#56523)

### [353bb33](https://github.com/sgl-project/sglang/commit/353bb3364fd3a7b2e0ca87e8c18f99996d911109)

- **作者**: GiantShang
- **时间**: 2026-12-09T04:03:57Z
- **提交信息**: [Perf] qsa: Use in-place paged sparse prefill for cached-prefix extend (#56491)

### [7f62ae7](https://github.com/sgl-project/sglang/commit/7f62ae7725a7b93653f3c7edb08c21c982a9d093)

- **作者**: EdwardXuy
- **时间**: 2026-12-09T03:58:36Z
- **提交信息**: [Test] [NPU] deepseek_v4: temporarily disable prefill graph in A3 16P accuracy case (#56514)

Co-authored-by: EdwardXuy <EdwardXuy@users.noreply.github.com>

### [38bf6ef](https://github.com/sgl-project/sglang/commit/38bf6eff1ce786bfd779a8e4c17edd17b678bf93)

- **作者**: Khoa Pham
- **时间**: 2026-12-09T03:49:38Z
- **提交信息**: [Perf] dsa: Score the prefill lite top-k on this rank's ShardQ rows only (#56450)

### [9cf3bf5](https://github.com/sgl-project/sglang/commit/9cf3bf5923c0301db858850bac86769cb5376cb4)

- **作者**: amote-i
- **时间**: 2026-12-09T03:46:04Z
- **提交信息**: [Doc] [NPU] cookbook: add qwen4 cookbook for npu (#56497)

### [28b19e6](https://github.com/sgl-project/sglang/commit/28b19e6e9c342d12c7086c31ddf707f4cc1d136c)

- **作者**: Catherinecttt
- **时间**: 2026-12-09T03:42:34Z
- **提交信息**: [Doc] [NPU] Cookbook: Add Ascend recipes for Hy3 Preview and Qwen3 BF16 (#56350)

### [1063682](https://github.com/sgl-project/sglang/commit/1063682d7e97e93d31b94e47eb95a72a480ba144)

- **作者**: Haizhu Zhou
- **时间**: 2026-12-09T03:41:32Z
- **提交信息**: [Fix] simulator: Align KV cache layout and forward timing with native serving (#56002)

Co-authored-by: Zhangheng <hzh0425@apache.org>

### [1abdd9d](https://github.com/sgl-project/sglang/commit/1abdd9ddc4939c4a305cf7d2a93dceab455dbfb9)

- **作者**: Mick
- **时间**: 2026-12-09T03:36:16Z
- **提交信息**: [Fix] multimodal: Keep saved session media intact across appends and branches (#55525)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [11b7753](https://github.com/sgl-project/sglang/commit/11b775396103f2afaffb746d33d844f4a9888fa7)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-09T03:18:49Z
- **提交信息**: [Perf] lora: Speed up NVFP4 W4A16 MoE LoRA on Blackwell and cut lora_cutedsl block-scale memory (#55756)

### [d1d8671](https://github.com/sgl-project/sglang/commit/d1d867169ce5a7ccd8598e78306b33a2d8d161bd)

- **作者**: Shangming Cai
- **时间**: 2026-12-09T03:12:37Z
- **提交信息**: [Fix] sgl-router: Do not resend a PD leg as is on a closed connection (#56434)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [8c191bd](https://github.com/sgl-project/sglang/commit/8c191bdd1bd60c30d8aabaeb89595d35b036fb04)

- **作者**: huangtingwei
- **时间**: 2026-12-09T03:01:23Z
- **提交信息**: [Feat] HiCache: Support page_unified for DeepSeek V4/V4.1 and DSA pools (#50111)

### [4235e7b](https://github.com/sgl-project/sglang/commit/4235e7b0e6f2f71e0f7d374b399c3afd86e7884a)

- **作者**: metamergebot
- **时间**: 2026-12-09T02:47:35Z
- **提交信息**: [Feat] rust-server: Carry an HTTP layer's per-request data to the scheduler as an ext buffer (#56471)

Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [6fec9b1](https://github.com/sgl-project/sglang/commit/6fec9b1713e4c9b70208c4dd033cddf2c152fa37)

- **作者**: Devanshu Jain
- **时间**: 2026-12-09T02:41:54Z
- **提交信息**: [Fix] disaggregation: Reclaim evictable radix pages before decode preallocation (#56125)

### [b990353](https://github.com/sgl-project/sglang/commit/b9903537f84872b1c65892920a3f5b49d962b3e9)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-09T02:17:59Z
- **提交信息**: [Fix] qwen4_exp: Drop pending PLE prefetches when a forward aborts (#54948)

### [d3cb626](https://github.com/sgl-project/sglang/commit/d3cb6269fe11b1ebe37fb12585cdd0c28f8b522a)

- **作者**: Shengbo Teng
- **时间**: 2026-12-09T02:17:54Z
- **提交信息**: [Fix] connector: Validate KV download paths (#53041)

### [6d5b2d3](https://github.com/sgl-project/sglang/commit/6d5b2d3d60f372b06f49940077771cf569b8d3a8)

- **作者**: INBreezefall
- **时间**: 2026-12-09T02:17:49Z
- **提交信息**: [Fix] docker: Exclude nested Python bytecode from Docker contexts (#49181)

Co-authored-by: inbreeze <majj8@chinatelecom.cn>
Co-authored-by: Kangyan-Zhou <zky314343421@gmail.com>

### [fcf19e4](https://github.com/sgl-project/sglang/commit/fcf19e481c3c17c5701e18ddb35df1e32c888b41)

- **作者**: Xinyu Liu
- **时间**: 2026-12-09T02:15:18Z
- **提交信息**: [Perf] beam-search: Replay beam decode graphs for any mix of beam widths (#53919)

Co-authored-by: Xinyu Liu <5219270+lauthu@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [aa75465](https://github.com/sgl-project/sglang/commit/aa754655a936ff17a0efe2b256303fa7f1604ae5)

- **作者**: Mick
- **时间**: 2026-12-09T01:50:01Z
- **提交信息**: [Perf] http_server: Cap torch intra-op threads in the tokenizer process (#55774)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3b88d7a](https://github.com/sgl-project/sglang/commit/3b88d7afae28f5b03e723438f72de59f1aa86131)

- **作者**: shyeh25
- **时间**: 2026-12-09T01:37:14Z
- **提交信息**: [Feat] [NVIDIA] disaggregation: Unified-memory PD with a DFLASH draft in the target's window sub-pools (#50742)

### [700e3ee](https://github.com/sgl-project/sglang/commit/700e3eeca346b99cd5581c0e3c1ad92e85a5fdd6)

- **作者**: 黄孝君
- **时间**: 2026-12-09T01:26:51Z
- **提交信息**: [CI] [NPU] docker: Bump sgl-kernel NPU tag to 2026.12.0.post3 (#56311)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [da36edc](https://github.com/sgl-project/sglang/commit/da36edc74a58cfa5f78662e3cd2d7ec9f9f8919a)

- **作者**: Tri Dao
- **时间**: 2026-12-09T01:23:51Z
- **提交信息**: [Perf] kda-dwdp: Shard Kimi-K3 MLA, latent projections, and MoE gate (#54827)

### [9936ae1](https://github.com/sgl-project/sglang/commit/9936ae103f7b5b04915b4d6aaccebc4c71bcaad5)

- **作者**: Michael
- **时间**: 2026-12-09T01:18:49Z
- **提交信息**: [CI] [AMD] nightly: Drop the MI35x Qwen3.5 FP8 perf step covered by the fixed-length bench (#55848)

### [594ec7a](https://github.com/sgl-project/sglang/commit/594ec7a90a85ee4fac42a92e871ca069376f9f57)

- **作者**: cctry
- **时间**: 2026-12-09T01:13:06Z
- **提交信息**: [Refactor] scheduler: Remove load-scaled shortest-prefill-first (#53170)

Co-authored-by: cctry <cctry@fb.com>

### [dd59f14](https://github.com/sgl-project/sglang/commit/dd59f146847668501db9b7dd51cf9efcbc9a9c7e)

- **作者**: YAMY
- **时间**: 2026-12-09T01:07:27Z
- **提交信息**: [Feat] pp: Receive PP host messages ahead on a thread; split recv_tensor_dict's host half (AsyncPP 3/9) (#52198)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [10030d2](https://github.com/sgl-project/sglang/commit/10030d218c49811c1bbaf969598ca135e0408523)

- **作者**: team-ai-agent
- **时间**: 2026-12-09T00:50:16Z
- **提交信息**: [Doc] [CPU] Cookbook: add Intel Xeon CPU recipes for Qwen-Image-2.1, MOSS-Image, LongCat-Image, and HiDream-O1-Image (#56293)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [020a303](https://github.com/sgl-project/sglang/commit/020a303bfee0a9548ca4f0cdbbd73481ddea814c)

- **作者**: Mick
- **时间**: 2026-12-09T00:32:16Z
- **提交信息**: [Perf] diffusion: Pipeline Ulysses head groups down to two waves of attention tiles (#56415)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5e2f86e](https://github.com/sgl-project/sglang/commit/5e2f86e1805f71c133b280061e3d4172e5535611)

- **作者**: Xinyi Song
- **时间**: 2026-12-09T00:26:09Z
- **提交信息**: [Perf] [AMD] muse-spark: Use the BM32 BN64 verify tile for the BF16 MoE layers up to 320 rows (#55133)

### [9eeaa9f](https://github.com/sgl-project/sglang/commit/9eeaa9f7b703cc5cb29732a88e6bf5433e940595)

- **作者**: xavier-qyxia
- **时间**: 2026-12-09T00:18:00Z
- **提交信息**: [Fix] mamba: Size the unified state pool from lazy initial slots (#53350)

Co-authored-by: Claude Opus 5 <noreply@anthropic.com>
Co-authored-by: Cheng Wan <54331508+ch-wan@users.noreply.github.com>

### [3517ced](https://github.com/sgl-project/sglang/commit/3517ced116fac713df959bb0fc9e90fa7fc8b003)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-09T00:09:33Z
- **提交信息**: [Fix] qsa: Keep MTP draft-decode rows valid-first so packed decode attends the drafted tokens (#56455)

### [e6c0ebd](https://github.com/sgl-project/sglang/commit/e6c0ebdd6e18d424fdd0267ed8fae4549280ce53)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-09T00:09:06Z
- **提交信息**: [Fix] parser: Keep special tokens for the Qwen4 reasoning parser so </think> is seen (#56457)

### [d510a7f](https://github.com/sgl-project/sglang/commit/d510a7f9ac8cb0d5b3506687dfbb179763f2b7d8)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-09T00:08:43Z
- **提交信息**: [Fix] test: Deflake the one-batch DP listener split test (#56456)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1317
- **最后更新**: 2026-12-10T03:42:12Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 1
- **主要提交者**: DefTruth

## AI分析总结

## 1. 主要更新类型

本次提交以**功能新增**为主，辅以**工具链建设**和**文档/架构说明更新**，无明显的 Bug 修复或性能优化。

## 2. 关键变更点及与项目整体方向的关系

- **AutoBlockAdapter（#1473）**：引入基于探针（probe）的自适配器，在首次推理时从真实 Transformer 输入中自动发现 block 栈结构和 forward 调用模式。这是对项目核心能力——DiT 推理中 Cache 与块级调度——的自动化升级。
- **延迟式 AutoCacheAdapter 生命周期**：将缓存适配器的初始化推迟到实际运行时，配合栈选择（stack selection）控制，使缓存策略能根据检测到的模型结构动态决定。
- **CLI / Ray 转发支持**：把自动检测能力打通到命令行入口和 Ray 分布式推理路径，保证功能在实际部署形态下可用。
- **SM120 TP-Overlap trace 修复工具与 profiler skill**：针对 Blackwell SM120 上张量并行（TP）与计算重叠的性能 trace 提供修复工具，并沉淀 profiler 技能，属于性能分析基础设施建设。
- **gc_tp 文档与 AutoCache 架构图**：补强文档体系，帮助用户理解自动缓存架构和 TP 通信回收机制。

两者共同指向项目 README 定位：一个**原生 PyTorch、兼具缓存、并行、量化与 offload 的 DiT 推理引擎**——前者让"缓存与块调度"自动化，后者让"并行性能分析"标准化。

## 3. 对项目的影响和潜在意义

- **降低使用门槛**：用户不再需要手工配置 block 结构与 forward 模式，引擎可自省模型，对 DiT 变体（不同层数/调用方式）的兼容性显著提升。
- **增强可维护性与扩展性**：probe + 延迟生命周期的设计使新增模型支持只需适配探测逻辑，而非到处硬编码，为后续 Cache 策略演进打下基础。
- **完善性能工程闭环**：SM120 trace 修复工具和 profiler skill 让团队在新一代硬件上定位 TP 重叠问题更高效，与量化、offload 等优化形成完整链路。
- **文档与架构图同步**：有利于社区采纳（README 中可见 PyPI 下载量徽章，说明已对外发布）。

## 4. 值得关注的技术点

- **Probe 驱动的运行时自省**：仅凭一次真实输入即可推断 block 栈与调用模式，涉及 hook/monkey-patch 等 PyTorch 探针技术，需权衡探测开销与首次推理延迟。
- **延迟（deferred）生命周期设计**：AutoCacheAdapter 不再在构造期初始化，而是推迟到拿到模型结构后，是典型的"依赖倒置"实践。
- **栈选择控制与多入口一致性**：CLI 和 Ray 两条路径都要透传同一套检测配置，考验抽象层设计。
- **SM120 TP-Overlap trace 修复**：针对 NVIDIA 新架构的性能 trace 异常做后处理，可能涉及 torch profiler 导出格式的兼容性。
- **Ray 分布式下的探测**：多 worker 环境中 probe 结果需正确同步或各自探测，值得留意其一致性策略。

## 5. 对项目发展的影响（结合 README 背景）

README 明确该仓库是面向 DiT 的高性能推理引擎，涵盖 Cache、并行、量化、CPU offload 四大支柱。本次两批提交分别强化了其中"Cache"与"并行"两条线：**AutoBlockAdapter 让缓存机制从"手工配置"走向"模型自适应"**，是引擎走向通用化的关键一步；**SM120 TP 工具链则保证并行能力在新硬件上的可观测与可调优**。加上文档与架构图的补全，整体上推动项目从"功能堆叠"向"开箱即用、可诊断、可扩展"的成熟推理引擎演进，有利于扩大 PyPI 用户群和社区贡献。建议后续关注 probe 在异构模型上的准确率、首次推理延迟，以及 Ray 场景下检测结果的一致性表现。

## 详细提交记录

### [9cde5e7](https://github.com/vipshop/cache-dit/commit/9cde5e78f5ca08deca53c3f9ca374057af7da4e5)

- **作者**: DefTruth
- **时间**: 2026-12-09T08:02:37Z
- **提交信息**: feat: add probe-based AutoBlockAdapter for automatic block and pattern detection

Add a probe-based AutoBlockAdapter that discovers block stacks and forward patterns from real transformer inputs on the first inference. Introduce the deferred AutoCacheAdapter lifecycle, stack selection controls, CLI/Ray forwarding, documentation, and the AutoCache architecture diagram.

Closes #1473.

### [03930f6](https://github.com/vipshop/cache-dit/commit/03930f60cfaf6ef05e010f9c07d338548413dbfe)

- **作者**: DefTruth
- **时间**: 2026-12-09T03:26:58Z
- **提交信息**: feat(profile): add SM120 TP-Overlap trace repair tool, profiler skill, and gc_tp docs (#1493)

feat(profile): add SM120 TP-Overlap trace repair tool, profiler skill, and gc_tp docs

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98588
- **最后更新**: 2026-12-10T10:30:45Z

## 提交统计

- **昨日提交总数**: 107
- **提交者数量**: 76
- **主要提交者**: Ahmed Nassar, Michael, Karen Chung

## AI分析总结

# vLLM 昨日提交分析（共 107 条）

## 1. 主要更新类型

- **性能优化**：GPU kernel（SM100/SM12x、Triton W4A16、FlyDSL all-reduce）、注意力机制（AITER、SWA、FlashMLA）、PP 流水线、MoE 内核与 GEMM 路径、CPU 惩罚/坏词过滤等。
- **Bug 修复**：CUDA 错误清理、LoRA、工具解析器、KV Offload、Batch Invariance logprobs、Rust 前端、投机解码、模型加载内存泄漏等。
- **功能新增**：新模型（Cohere Transcribe 2.0、OmniEVIE-4B、NemotronForDecision 等）、KV Offload 对象存储分层、gRPC 控制接口、`--release-weight-page-cache` 等。
- **CI/文档/重构**：依赖升级（Transformers 5.27、huggingface-hub 2.6）、CUDA 架构选择重写、Intel/DGX CI 扩展、测试精简与术语标准化。

## 2. 关键变更与项目方向

- **KV Offload 持续深化**：P2P 失败隔离、Grace CPU 内存固定、失效块跳过、Infinia 对象存储二级层、Qwen3.6-35B-A3B 支持、基准测试——直接服务"cheap serving"，通过分层降低显存成本，正从功能走向生产级可靠。
- **Rust 前端系统性迁移**：约半数相关提交涵盖 logprobs 截断、shutdown 处理、/metrics 服务、Responses API 校验、压缩请求体解码、Kimi K3 等兼容性，API 服务层正从 Python 迁向 Rust，追求更低开销。
- **多硬件生态投入**：AMD 贡献约 15 条（gfx950 量化、AITER、MI355 CI、EPLB 专家放置、DeepSeek-V4.1-Flash），另有 Intel XPU CI、RTX 4090/SM80/SM100 内核，强化"for everyone"的多平台承诺。
- **MoE 与量化收敛**：packed mxfp4 向 oracle 迁移、MegaMoE 自适应 BLOCK_M、W4A16 per-dtype 阈值调优、ROCm FP8 W8A16 内核，推动量化路径统一化。
- **LoRA 与工具解析健壮性**：tower-connector 自动启用、多模态 LoRA、小 vocab 支持；未解析工具调用保留为内容，避免结构化输出丢失。

## 3. 对项目的影响

KV Offload 与量化收敛驱动**低成本**，ROCm/SM100 kernel 与流水线优化（PP sampled-token 消费后才 post）驱动**高性能**，多硬件、多模态 LoRA 与新模型驱动**广覆盖**。Batch Invariance 修复、P2P 故障隔离、内存泄漏治理（weak 引用、NCCL 缓冲释放）提升正确性与可复现性；依赖升级与 CI 扩展降低维护成本，但需关注兼容性风险。整体上，vLLM 正从功能快速扩张转向性能与可靠性双深耕的成熟期。

## 4. 值得关注的技术点

- **MegaMoE**：按 EP rank 平均 token 数动态选择 SM100 BLOCK_M，细粒度负载均衡。
- **W4A16 per-dtype 阈值**：bf16 从 M=65 起走 dense prefill，量化路径自动切换。
- **CUDA 架构选择重写**（#66095）：按目标架构精细选择，影响所有 GPU 构建体积与兼容性。
- **FlashMLA 稀疏 FP8 解码元数据修复**（#68585）：涉及 PCP padding，影响大规模 MLA 正确性。
- **gRPC 前缀缓存重置与 profiling Control RPC**：为运维诊断提供原生接口。
- **`--release-weight-page-cache`**：加载后释放 checkpoint 页缓存，降低主机内存峰值。

## 5. 整体影响

昨日 107 条提交显示 vLLM 沿三条主线推进：以 Rust 前端重构实现"快且省"，以多硬件内核优化压低单位 token 成本，以密集修复与 CI 扩展保障生产稳定性。值得注意的是 Claude、Codex、vllm-agent 等 AI 协作者大量参与签名，反映 AI 辅助开发已深度融入其工作流。这些工作共同巩固了 vLLM 作为开源 LLM 服务标准基础设施的地位，也为后续更高吞吐、更广硬件覆盖的版本发布奠定了基础。

## 详细提交记录

### [6886c6a](https://github.com/vllm-project/vllm/commit/6886c6a90947e96cc31fcfd68ad7c9e03e534612)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-09T23:51:38Z
- **提交信息**: [Bugfix] Clear the pending CUDA/HIP error after a failed host (un)registration (#70550)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Signed-off-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>

### [0ff0726](https://github.com/vllm-project/vllm/commit/0ff07263d1db41adb4bd858fc698a92923230e8d)

- **作者**: roborluo
- **时间**: 2026-12-09T22:59:28Z
- **提交信息**: [Perf][Kernel] MegaMoE: pick the SM100 BLOCK_M from the mean tokens per EP rank (#72539)

Signed-off-by: bofengl <bofengl@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [2d3688e](https://github.com/vllm-project/vllm/commit/2d3688ecc8c8a991ab84f9f021b37bf76e7fdf27)

- **作者**: Michael
- **时间**: 2026-12-09T22:58:24Z
- **提交信息**: [Bugfix][Multimodal] Gemma 4: accept torch.Tensor videos (#71170)

Signed-off-by: ziangit <ziangsza@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4e02c02](https://github.com/vllm-project/vllm/commit/4e02c02907d1752212c8cd75257bc7db881416c1)

- **作者**: Mirza Halilčević
- **时间**: 2026-12-09T22:51:10Z
- **提交信息**: [ROCm][CI] Run the Qwen4Exp monokernel tests on a whole MI355 GPU (#72507)

Signed-off-by: Mirza Halilcevic <mirza.halilcevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [542a4ce](https://github.com/vllm-project/vllm/commit/542a4ceb5d25e61c720cfd99b11b05896e64677b)

- **作者**: amd-preetesh
- **时间**: 2026-12-09T22:44:00Z
- **提交信息**: [Feat] [AMD] dflash2: Fit sliding-window draft pages inside the hybrid page (#70677)

Signed-off-by: Preetesh Shah <preshah@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6f5c73c](https://github.com/vllm-project/vllm/commit/6f5c73c62d18b539a19a950ea7e0ba1b8b241bc2)

- **作者**: Aarushi Jain
- **时间**: 2026-12-09T20:48:09Z
- **提交信息**: [ROCm][CI] Run aiter unified attention tests on RDNA (#69718)

Signed-off-by: aarushjain29 <aarushi.jain2@amd.com>

### [65f7fda](https://github.com/vllm-project/vllm/commit/65f7fda8151db9ce8e603bedb37d06acddf2b610)

- **作者**: linitra24
- **时间**: 2026-12-09T20:39:57Z
- **提交信息**: [LoRA] Automatically enable LoRA with --enable-tower-connector-lora (#73075)

Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>

### [9b2d6eb](https://github.com/vllm-project/vllm/commit/9b2d6eb3461a28fe0309df343b612149db523a05)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-09T20:18:53Z
- **提交信息**: [CI] Require schemathesis 4.27.5 so the schema test keeps streamed line separators in one SSE event (#71593)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [dbd1dc0](https://github.com/vllm-project/vllm/commit/dbd1dc03c8d942c8b60e9d8e19847f35658714a4)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-09T20:17:59Z
- **提交信息**: [CI] Upgrade huggingface-hub to 2.6.0 (#72515)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [2da238d](https://github.com/vllm-project/vllm/commit/2da238d170c2211d4535b3337e764d2da9aad1e5)

- **作者**: Abhayrkhot
- **时间**: 2026-12-09T20:14:19Z
- **提交信息**: [Bugfix][Tool Parser] Keep unparsed DeepSeek V3 tool calls as content (#48367)

Signed-off-by: Abhay Khot <130841999+Abhayrkhot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [a3cd98f](https://github.com/vllm-project/vllm/commit/a3cd98f88080ffc4e2fd1cc16a8399e540097bd3)

- **作者**: amd-dlimpus
- **时间**: 2026-12-09T20:13:26Z
- **提交信息**: [ROCm][Kernel] Add split-K and shape-based tiles to Triton W4A16 on gfx950 (#62736)

Signed-off-by: David Limpus <dlimpus@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [5bc21eb](https://github.com/vllm-project/vllm/commit/5bc21eb098696de85ddff0bcdebe4d886d4178c3)

- **作者**: Zheng Gong
- **时间**: 2026-12-09T20:13:19Z
- **提交信息**: [ROCm][Perf][MiniMax-M3.1] Decode glue: use AITER's fused_shared_w* argument names (#72481)

Signed-off-by: ZhengGong-amd <zgong@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>

### [ee3f568](https://github.com/vllm-project/vllm/commit/ee3f5684acdf7147efd660972d15afb9346aefdc)

- **作者**: Zohaib Moti
- **时间**: 2026-12-09T20:12:08Z
- **提交信息**: [ROCm][Perf] W4A16: per-dtype dense prefill threshold, bf16 from M=65 (#70209)

Signed-off-by: Zohaib Moti <zohaib.moti@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [a1344da](https://github.com/vllm-project/vllm/commit/a1344da594ae4fda1fca4982de1be773f1d365b1)

- **作者**: Or Ozeri
- **时间**: 2026-12-09T19:40:11Z
- **提交信息**: [KV Offload] Commit hits with pending chunks instead of deferring the lookup (#71362)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [5a58023](https://github.com/vllm-project/vllm/commit/5a580232cbfd4db31dd1f785b2134833abe04080)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-09T19:34:26Z
- **提交信息**: [HiSparse] Standardize terminology and add a nomenclature to the design doc (#59465)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7db633e](https://github.com/vllm-project/vllm/commit/7db633e1372423023245ebc09dabb401a1dd5a36)

- **作者**: bnellnm
- **时间**: 2026-12-09T18:55:53Z
- **提交信息**: [MoE] Complete transition of packed mxfp4 quantization methods to the mxfp4 oracle (#56523)

Signed-off-by: Bill Nell <bnell@redhat.com>

### [c16f2af](https://github.com/vllm-project/vllm/commit/c16f2af3665a159385e20a89a6f9a3a9169b87cf)

- **作者**: feifei
- **时间**: 2026-12-09T18:29:30Z
- **提交信息**: [Core] Share snapshot resource operations across sessions and checkpoints (#66567)

Signed-off-by: Nils Matteson <nilsmatteson@icloud.com>
Signed-off-by: Yunong He <ali_yuno@linux.alibaba.com>
Co-authored-by: Nils Matteson <nilsmatteson@icloud.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a0ca569](https://github.com/vllm-project/vllm/commit/a0ca569f6f5215a70f7638eb2e42518bdbd63bd4)

- **作者**: Bo Xu
- **时间**: 2026-12-09T18:28:18Z
- **提交信息**: [Bugfix][KV Offload][P2P] Fail symmetric fetch gracefully and isolate failed requests by req_id (#72638)

Signed-off-by: baichui2 <2276967920@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [409c0af](https://github.com/vllm-project/vllm/commit/409c0af40765e8cd8a8db89dd20860249c3f23a1)

- **作者**: William Veillet-Berger
- **时间**: 2026-12-09T18:27:16Z
- **提交信息**: [Bugfix][vLLM IR] Format tensors without reading data in `tensors_str_no_data` (#68471)

Signed-off-by: William Veillet-Berger <22226070+WIVEB@users.noreply.github.com>
Co-authored-by: William Veillet-Berger <22226070+WIVEB@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c170fbf](https://github.com/vllm-project/vllm/commit/c170fbf5f9ae89d6eb7fb0a4702efbdb97a9d81a)

- **作者**: lidoraz
- **时间**: 2026-12-09T18:27:10Z
- **提交信息**: [Bugfix][Tool Parser] Keep HYV3 parser alive on non-dict tool properties (#71020)

Signed-off-by: lidoraz <24415274+lidoraz@users.noreply.github.com>
Co-authored-by: lidoraz <24415274+lidoraz@users.noreply.github.com>
Co-authored-by: GLM Agent <agent@zai.org>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [2dc980f](https://github.com/vllm-project/vllm/commit/2dc980f2ca23a507f254dd768ddfb378f2a4815c)

- **作者**: alexbi29
- **时间**: 2026-12-09T18:26:20Z
- **提交信息**: [Bugfix][Kernel] Fix two block-FP8 linear crashes on SM12x (#65058)

Signed-off-by: Alex Bilichenko <alexbi29@users.noreply.github.com>
Co-authored-by: Alex Bilichenko <alexbi29@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Codex <codex@openai.com>

### [e49b97a](https://github.com/vllm-project/vllm/commit/e49b97a318955533465b863e7fe4efee42053645)

- **作者**: Michal Malka
- **时间**: 2026-12-09T18:24:19Z
- **提交信息**: Enable KV offloading for Qwen3.6-35B-A3B (#72834)

Signed-off-by: Michal Malka <michal.malka@ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>

### [c0f053b](https://github.com/vllm-project/vllm/commit/c0f053be34230cddac450b9d36401d5212eda3a6)

- **作者**: xaguilar-amd
- **时间**: 2026-12-09T18:22:42Z
- **提交信息**: [ROCm][Attention][Kimi-K3.1] Accept fp8_ds_mla on gfx942 (#66769)

Signed-off-by: Xavier Aguilar <xavier.aguilarfruto@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [8b85e1f](https://github.com/vllm-project/vllm/commit/8b85e1f91e2064f83817a810466a449befc03ee9)

- **作者**: Mai Hoàng Đức
- **时间**: 2026-12-09T18:11:30Z
- **提交信息**: [Bugfix][Batch Invariance] Make processed logprobs independent of the rest of the batch (#68569)

Signed-off-by: Mazukiri <80498645+Mazukiri@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [3f413d2](https://github.com/vllm-project/vllm/commit/3f413d2445a4aa9bb4d985c5b1d9b13480c5a671)

- **作者**: Ekagra Ranjan
- **时间**: 2026-12-09T18:11:21Z
- **提交信息**: [Model] Add Cohere Transcribe 2.0 (#73094)

Signed-off-by: Ekagra Ranjan <3116519+ekagra-ranjan@users.noreply.github.com>

### [36ffefc](https://github.com/vllm-project/vllm/commit/36ffefc5ab6750884933ca0c5c63cb765917e1ef)

- **作者**: Varun Sundar Rabindranath
- **时间**: 2026-12-09T17:54:14Z
- **提交信息**: [TieredOffloading][Benchmarks] Add benchmarks for TieredOffloading  (#67504)

Signed-off-by: Varun Sundar Rabindranath <vsundarr@redhat.com>

### [090fad9](https://github.com/vllm-project/vllm/commit/090fad9329d3b2bf244685728ff1edcb8eb4076e)

- **作者**: Markus Hartikainen
- **时间**: 2026-12-09T17:41:39Z
- **提交信息**: [ROCm][Docs] DeepSeek-V4.1-Flash: MI300X and MI325X AgentX presets from InferenceX #5046 and #5395 (#72941)

### [d246b8c](https://github.com/vllm-project/vllm/commit/d246b8ca7694ba60e5ba3dcccf141e4aab594203)

- **作者**: liranschour
- **时间**: 2026-12-09T17:40:58Z
- **提交信息**: [KV Offload][P2P] Pin the P2P tier's host memory on Grace CPUs (#73113)

Signed-off-by: Liran Schour <lirans@il.ibm.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0948c8d](https://github.com/vllm-project/vllm/commit/0948c8ddc1af2c158996cfef9bd054d92b940408)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-09T17:23:11Z
- **提交信息**: [Core] Add --release-weight-page-cache to drop checkpoint pages after load (#58625)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: Robert Shaw <114415538+robertgshaw2-redhat@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1d5d9ca](https://github.com/vllm-project/vllm/commit/1d5d9cac435e70db38148cdc954ca386f42366df)

- **作者**: Kirill Bilchenko
- **时间**: 2026-12-09T17:22:07Z
- **提交信息**: [Quantization] Apply --quantization-config to unquantized checkpoints (#72763)

Signed-off-by: Kirill Bilchenko <kirillbilchenko@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [492afd7](https://github.com/vllm-project/vllm/commit/492afd7bd254c1102a5b93bb6140c5608cacdcb6)

- **作者**: kunal-prodigal
- **时间**: 2026-12-09T17:19:40Z
- **提交信息**: [Model] Gemma 4: clear error for checkpoints without a vision tower (#65835)

Signed-off-by: kunal-prodigal <kunal.agrawal@prodigaltech.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c974e21](https://github.com/vllm-project/vllm/commit/c974e21a37f2e1cd58d763f9db847c3cdded7e02)

- **作者**: Harry Mellor
- **时间**: 2026-12-09T17:17:52Z
- **提交信息**: [Bugfix][LoRA] Support LoRA on embeddings smaller than the vocab (#73078)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [dc7e387](https://github.com/vllm-project/vllm/commit/dc7e38717f81c2a678d2e3adf26024196bfc71ac)

- **作者**: Taewoong Kim
- **时间**: 2026-12-09T17:12:31Z
- **提交信息**: [Bugfix][Frontend] Preserve DP rank in generative scoring and decisions (#70847)

Signed-off-by: Taewoong Kim <ktw2172@gmail.com>

### [9d86a6a](https://github.com/vllm-project/vllm/commit/9d86a6a39254f81fc16a0d45b6c1c4c6162f9d27)

- **作者**: Tzu-Ling Kan
- **时间**: 2026-12-09T16:57:05Z
- **提交信息**: [MoE][FT] Add --all2all-timeout-seconds to set the all2all GPU kernel timeout (#69792)

Signed-off-by: Tzu-Ling <tzulingk@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d8f358c](https://github.com/vllm-project/vllm/commit/d8f358c6bec9a9f03333c81d2696b3b10faf8f96)

- **作者**: XiaochuanHu
- **时间**: 2026-12-09T16:24:41Z
- **提交信息**: [Bugfix][KV Offload] Skip invalidated chunks when granting retention leases (#73105)

Signed-off-by: Xiaochuan Hu <88982073+Huxc2020@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2b588ca](https://github.com/vllm-project/vllm/commit/2b588cafb2c5bb7c0d485df2c2ad088c941b0408)

- **作者**: Hongbo PENG
- **时间**: 2026-12-09T16:24:24Z
- **提交信息**: [KV Offload] [OBJ] Add Infinia obj-store secondary tier (#71244)

Signed-off-by: Hongbo PENG <hpeng@ddn.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4255fc9](https://github.com/vllm-project/vllm/commit/4255fc93be75321ee8ef8297b210830d58b89562)

- **作者**: Shanshan Shen
- **时间**: 2026-12-09T16:17:31Z
- **提交信息**: [ROCm][Perf][DSv4.1] Support EPLB initial placement for static mode and add expert placement plan for DeepSeek-V4.1-Flash (#72383)

Signed-off-by: shen-shanshan <467638484@qq.com>
Signed-off-by: Fangzhou Ai <fangzhou.ai@amd.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>
Co-authored-by: Fangzhou Ai <fangzhou.ai@amd.com>

### [f540f85](https://github.com/vllm-project/vllm/commit/f540f85790789cf5e1921fbbce71c891c95d8f9e)

- **作者**: Tony Lin
- **时间**: 2026-12-09T16:01:47Z
- **提交信息**: [Bugfix][LoRA] Propagate adapter loading failures (#73095)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [ff3b5ef](https://github.com/vllm-project/vllm/commit/ff3b5efcd51f0c34dbe690c0de904f367e67fc84)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-09T15:57:12Z
- **提交信息**: [CI] Hold reserved test ports on the wildcard address (#73086)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [77d5562](https://github.com/vllm-project/vllm/commit/77d55621fadcce00a32453f0f8f310848157004a)

- **作者**: Taewoong Kim
- **时间**: 2026-12-09T15:57:07Z
- **提交信息**: [Bugfix][Frontend] Fix missing input logging for systemone (#62158)

Signed-off-by: Taewoong Kim <ktw2172@gmail.com>

### [d27e3d8](https://github.com/vllm-project/vllm/commit/d27e3d87f9d1331c42ad5a35cd764d1564b1f0b3)

- **作者**: stefankoncarevic
- **时间**: 2026-12-09T15:47:52Z
- **提交信息**: [Bugfix] Fail in-flight requests when shutdown cancels the AsyncLLM output handler (#73092)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [32f238d](https://github.com/vllm-project/vllm/commit/32f238dfd7a7c9675fc3ab70ea8632c9d4bcb180)

- **作者**: Harry Mellor
- **时间**: 2026-12-09T15:22:19Z
- **提交信息**: [Model] Run Jina Embeddings v3 and GTE on the Transformers modeling backend (#71035)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [34eee53](https://github.com/vllm-project/vllm/commit/34eee532af296712fad7028a83d6f6c69aeb94ff)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-09T14:42:47Z
- **提交信息**: [MM][LoRA] Support tower and connector LoRA for Mistral3 (#72726)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5b09aae](https://github.com/vllm-project/vllm/commit/5b09aaec729d613401b0bf0fee7c40229637c59b)

- **作者**: Or Ozeri
- **时间**: 2026-12-09T14:34:56Z
- **提交信息**: [KV Offload] Build CPU manager arguments once for CPU and tiering specs (#72873)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6926f5e](https://github.com/vllm-project/vllm/commit/6926f5e08d0b5d089c4e230efc32d415a153fc01)

- **作者**: Ahmed Nassar
- **时间**: 2026-12-09T14:27:10Z
- **提交信息**: [Doc] Granite Docling V2: released checkpoint names and MTP example (#72824)

Signed-off-by: Ahmed Nassar <nassarofficial@gmail.com>

### [fb1bf68](https://github.com/vllm-project/vllm/commit/fb1bf6895ab825f78cbf9b182cea696628ffcba0)

- **作者**: Hemant Kumar
- **时间**: 2026-12-09T14:26:03Z
- **提交信息**: [Bugfix][KV Offload] Stop pinning uncommitted promotions in Tiering (#72944)

Signed-off-by: Hemant <heman10x@gmail.com>
Co-authored-by: Gemini <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4278984](https://github.com/vllm-project/vllm/commit/4278984ee958b4c82bfcbc00d4e5bc1ddcb02d9a)

- **作者**: tomeras91
- **时间**: 2026-12-09T14:23:02Z
- **提交信息**: [CI] Auto-apply nemotron-shortcut label to PRs touching the model (#73099)

Signed-off-by: Tomer Asida <57313761+tomeras91@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8fd55d7](https://github.com/vllm-project/vllm/commit/8fd55d77fceec38d4d3367dbfca98f33733f88fc)

- **作者**: Matvei Pashkovskii
- **时间**: 2026-12-09T13:35:34Z
- **提交信息**: [ROCm][Perf] Add quantized FlyDSL all-reduce for large eager TP collectives (#71402)

Signed-off-by: Matvei Pashkovskii <181324193+mpashkovskii@users.noreply.github.com>
Signed-off-by: Matvei Pashkovskii <mpashkovskii@users.noreply.github.com>
Co-authored-by: Matvei Pashkovskii <181324193+mpashkovskii@users.noreply.github.com>
Co-authored-by: Matvei Pashkovskii <mpashkovskii@users.noreply.github.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5906334](https://github.com/vllm-project/vllm/commit/5906334d0cf5e4a5751ba3c9d612d385046552d6)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T13:30:06Z
- **提交信息**: [Rust Frontend] Return aux object listings on /inference/v1/generate (#73040)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b54e0cc](https://github.com/vllm-project/vllm/commit/b54e0cc4423ef1530ea9f7f972c437bc5701c5cb)

- **作者**: roigarnettNvidia
- **时间**: 2026-12-09T12:54:46Z
- **提交信息**: [Perf][Model] Nemotron Shortcut SDSA: block-outer KV cache (#71062)

Signed-off-by: Roi Garnett <rgarnett@nvidia.com>
Signed-off-by: Netanel Haber <nhaber@nvidia.com>
Co-authored-by: Netanel Haber <nhaber@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7eef24f](https://github.com/vllm-project/vllm/commit/7eef24fee42fc7acea82e8b70c151b349cb19587)

- **作者**: Matvei Pashkovskii
- **时间**: 2026-12-09T12:35:32Z
- **提交信息**: [Perf][PP] Post the sampled-token receive when it is consumed (#71295)

Signed-off-by: Matvei Pashkovskii <181324193+mpashkovskii@users.noreply.github.com>
Signed-off-by: Matvei Pashkovskii <mpashkovskii@users.noreply.github.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Matvei Pashkovskii <181324193+mpashkovskii@users.noreply.github.com>
Co-authored-by: Matvei Pashkovskii <mpashkovskii@users.noreply.github.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Chengcheng Pei <5881383+chengchengpei@users.noreply.github.com>

### [700f104](https://github.com/vllm-project/vllm/commit/700f104e3302b695ca874ec234de6ae1fc150bc8)

- **作者**: Harry Mellor
- **时间**: 2026-12-09T12:25:11Z
- **提交信息**: [CI] Trim draft model speculative decoding tests (#72766)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4f3cf68](https://github.com/vllm-project/vllm/commit/4f3cf688681dd37051b036afd79149bac22b5371)

- **作者**: Harry Mellor
- **时间**: 2026-12-09T12:23:45Z
- **提交信息**: [CI] Bump Transformers version to 5.27.0 (#72820)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b088dbb](https://github.com/vllm-project/vllm/commit/b088dbb151bf1c92acf9573b58391b4241c1704c)

- **作者**: stefankoncarevic
- **时间**: 2026-12-09T12:15:44Z
- **提交信息**: [CI] Move the OmniEVIE tests into their own module so the ColQwen3.5 … (#73071)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [e81f074](https://github.com/vllm-project/vllm/commit/e81f0740e4d5defcf7e6c7b3e7c3f856d75b679b)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-09T11:42:35Z
- **提交信息**: [Misc] Use canonical Hugging Face model and dataset IDs (#72904)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: Codex <codex@openai.com>

### [23207b7](https://github.com/vllm-project/vllm/commit/23207b7d67919e51bc62343c4aba6c7edeadf08c)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T11:35:22Z
- **提交信息**: [Rust Frontend] Decode compressed request bodies (#73009)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0af4466](https://github.com/vllm-project/vllm/commit/0af44664629cdae323fd6709302ac62691ae5522)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-09T11:25:18Z
- **提交信息**: [Bugfix][MRV2] Set the current stream before the model runner caches it (#72893)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [86618bc](https://github.com/vllm-project/vllm/commit/86618bc5c02c9b86b2b3609d36372d5a0e338c7d)

- **作者**: Roberto L. Castro
- **时间**: 2026-12-09T11:25:07Z
- **提交信息**: add LopezCastroRoberto to CODEOWNERS (#68788)

Signed-off-by: LopezCastroRoberto <robertol.c510@gmail.com>

### [91eb68a](https://github.com/vllm-project/vllm/commit/91eb68a326eb66da57d730124f184483891a93c6)

- **作者**: Yue Wang
- **时间**: 2026-12-09T11:08:49Z
- **提交信息**: [Docs] Explain how to tune memory settings when the KV cache does not fit (#72072)

### [10d2504](https://github.com/vllm-project/vllm/commit/10d2504273820e31badfabe39af56550371341a6)

- **作者**: Vadim Gimpelson
- **时间**: 2026-12-09T11:03:11Z
- **提交信息**: [Perf][GDN] Run FlashInfer GDN prefill on the state cache in place (#72950)

Signed-off-by: Vadim Gimpelson <vadim.gimpelson@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>

### [61fa7de](https://github.com/vllm-project/vllm/commit/61fa7debf5772c1ce3be4109625eec68771f6a24)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T10:45:51Z
- **提交信息**: [Rust Frontend] Cut sample logprobs rows to each request's width in the engine-core client (#72059)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [292b0be](https://github.com/vllm-project/vllm/commit/292b0be48cbed17856ccdf0ec9d193e1e699e5fe)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T10:45:08Z
- **提交信息**: [Rust Frontend] Write the Inkling soft media placeholders in the native renderer (#73038)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0e8d6e6](https://github.com/vllm-project/vllm/commit/0e8d6e6b390edfcbef09a92273531270993864cc)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T10:44:30Z
- **提交信息**: [Rust Frontend] Kimi K3: return a skipped think channel's reply as content (#73037)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a38bf9f](https://github.com/vllm-project/vllm/commit/a38bf9f32f090eab0c0dc35447fb158efadeb06e)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T10:43:52Z
- **提交信息**: [Bugfix][Rust Frontend] Mark a Responses output item cut by a stream failure incomplete (#72707)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [623d9a4](https://github.com/vllm-project/vllm/commit/623d9a4c062e5e8cb1fe44e34e9a26986b15f8f7)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T10:43:13Z
- **提交信息**: [Rust Frontend] Reject response_format together with structured_outputs (#72708)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f53bbf4](https://github.com/vllm-project/vllm/commit/f53bbf480349412eb7ca4caa991a41f7fdaf9a25)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T10:42:34Z
- **提交信息**: [Rust Frontend] Fix flaky `abort_by_request_id_between_beam_steps_ends_the_search` test (#73047)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [06212c6](https://github.com/vllm-project/vllm/commit/06212c6cd214467663a2b7781b618e1201348ac7)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T10:41:26Z
- **提交信息**: [Rust Frontend] Refuse a positive `--video-pruning-rate` at startup (#73036)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f6313a3](https://github.com/vllm-project/vllm/commit/f6313a38f91b86a0bfb64e1a3899620fe9570ce5)

- **作者**: yeshihai
- **时间**: 2026-12-09T10:32:38Z
- **提交信息**: [Bugfix][MLA] Drop PCP padding-only rows from FlashMLA sparse FP8 decode metadata (#68585)

Signed-off-by: yeshihai <71063616+yeshihai@users.noreply.github.com>
Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: leoxlhan <hxl0809@163.com>
Co-authored-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8860e18](https://github.com/vllm-project/vllm/commit/8860e18ced8b8d5ce7b914333a7d3a6672c96904)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-09T09:46:06Z
- **提交信息**: [Rust][Frontend] Match Muse Spark grid-fit ties to the reference (#72275)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0cffb73](https://github.com/vllm-project/vllm/commit/0cffb73da4e5d62ee9ca0bee68135cb45d3217e3)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-09T09:45:30Z
- **提交信息**: [Rust Frontend] Keep tool calls of a final assistant turn on /v1/messages (#72779)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [862adb7](https://github.com/vllm-project/vllm/commit/862adb7bb29e6f6e75a0f9c87df9661e769c5819)

- **作者**: Yue Wang
- **时间**: 2026-12-09T09:45:08Z
- **提交信息**: [Model][HY4 Flash] Load compressed-tensors W4A16 expert shape metadata (#69861)

Signed-off-by: Yue Wang <1939455790@qq.com>
Signed-off-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [6a9e595](https://github.com/vllm-project/vllm/commit/6a9e595017f098e8399e6ea03c41339bf1095493)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-09T09:44:53Z
- **提交信息**: [Rust Frontend] Serve /metrics and HTTP metrics on the render server (#72795)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [250d3d4](https://github.com/vllm-project/vllm/commit/250d3d485cbf17ef6c6a530dcb12b19eedef20b4)

- **作者**: Hemant Kumar
- **时间**: 2026-12-09T09:44:15Z
- **提交信息**: [Bugfix][Rust Frontend] Reject use_beam_search on /v1/*/render (#72777)

Signed-off-by: Hemant <heman10x@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Gemini <noreply@google.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4145bc3](https://github.com/vllm-project/vllm/commit/4145bc3e2051edd0eaa2aaa067dcf0ac07434808)

- **作者**: Sahithi Chigurupati
- **时间**: 2026-12-09T09:29:19Z
- **提交信息**: [CI] Add nightly DGX Spark smoke, NVFP4 kernel, GSM8K and MTP steps (#68805)

Signed-off-by: Sahithi Chigurupati <chigurupati.sahithi@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [79ad992](https://github.com/vllm-project/vllm/commit/79ad9928c7e2765a35ee1cc3eb845935c1766245)

- **作者**: yiminghub2024
- **时间**: 2026-12-09T09:28:26Z
- **提交信息**: [Recipe] Add Tencent WeVisOne-VL-4B on RTX 4090 (#73012)

Signed-off-by: yiminghub2024 <202503791+yiminghub2024@users.noreply.github.com>
Co-authored-by: yiminghub2024 <202503791+yiminghub2024@users.noreply.github.com>

### [9dd9f1d](https://github.com/vllm-project/vllm/commit/9dd9f1db84cb92bac91bf0aa0723b6a10bbb68e5)

- **作者**: Nils Matteson
- **时间**: 2026-12-09T09:01:55Z
- **提交信息**: [Rust Frontend][Bugfix] Install shutdown signal handlers before spawn and kill the engine's process group on exit (#72530)

Signed-off-by: Nils Matteson <nils@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>

### [5787df7](https://github.com/vllm-project/vllm/commit/5787df724f3266bf70748575b2a407b8ea850054)

- **作者**: Thien Tran
- **时间**: 2026-12-09T08:52:55Z
- **提交信息**: [Perf][Model] Ergo: specialized SWA decode attention (#72751)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [77634d0](https://github.com/vllm-project/vllm/commit/77634d0ba6fc6e5b9b00311f585ccfef5c229f46)

- **作者**: Sahithi Chigurupati
- **时间**: 2026-12-09T08:50:30Z
- **提交信息**: [Bugfix][Model Loader] Hold the direct reload cold-start modules weakly (#72722)

Signed-off-by: Sahithi Chigurupati <chigurupati.sahithi@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>

### [836242c](https://github.com/vllm-project/vllm/commit/836242cfe4c643378318b1b22cc656771de6bdaa)

- **作者**: Shengqi Chen
- **时间**: 2026-12-09T08:37:13Z
- **提交信息**: [Build] Rewrite CUDA arch selection per target and preserve plain arch coverage (#66095)

Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Ziyang Guo <121015044+RerankerGuo@users.noreply.github.com>
Co-authored-by: Andre Lustosa <alustosa@redhat.com>
Co-authored-by: 100-JM <272086397+100-JM@users.noreply.github.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2dab6d9](https://github.com/vllm-project/vllm/commit/2dab6d98c4a8c4ddb035f66bb866644c75d0b6f5)

- **作者**: 楼佳悦Joy
- **时间**: 2026-12-09T08:26:21Z
- **提交信息**: [Perf][CPU] Only extract required history suffix in CPUBadWords (#70753)

Signed-off-by: QRMM <qianrenmumu@qq.com>
Co-authored-by: Antigravity (Claude Opus) <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [88134d4](https://github.com/vllm-project/vllm/commit/88134d444314e4013b4ff4977cb9b03256b5bd14)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-09T08:24:26Z
- **提交信息**: [ROCm][Quantization] Add FP8 W8A16 dequant linear kernel for ROCm and CPU (#72164)

Signed-off-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [798cec8](https://github.com/vllm-project/vllm/commit/798cec8639c638b6e00a1dfc9e658639cfb7a32c)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-09T08:23:11Z
- **提交信息**: [ROCm][Attention] Support PCP and DCP on ROCM_AITER_MLA_SPARSE and mirror LM Eval PCP on MI355 (#66322)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f0fd50a](https://github.com/vllm-project/vllm/commit/f0fd50ae773c239ae15e13e1aac583a41027e235)

- **作者**: Bugen Zhao
- **时间**: 2026-12-09T08:05:39Z
- **提交信息**: [Rust Frontend] Create KV connector and `vllm:kv_block_*` series at startup like Python (#71793)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1785f8e](https://github.com/vllm-project/vllm/commit/1785f8e0df295c59def127fb84c3d0b771a113cd)

- **作者**: Dylan
- **时间**: 2026-12-09T07:54:44Z
- **提交信息**: [Rust Frontend][gRPC] Add prefix cache reset and profiling Control RPCs (#71259)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [867c774](https://github.com/vllm-project/vllm/commit/867c774e6d3db56796145df033ffdce1b7c8905c)

- **作者**: devshah-cohere
- **时间**: 2026-12-09T07:36:18Z
- **提交信息**: [Bugfix][Rust Frontend] Serialize logprobs as their float64 widening, like Python (#72862)

Signed-off-by: Dev Shah 21 <dev.shah@cohere.com>
Co-authored-by: North Code <noreply@cohere.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6ebed46](https://github.com/vllm-project/vllm/commit/6ebed46efdbe2211307f9881afe218a949cdfbfa)

- **作者**: Karen Chung
- **时间**: 2026-12-09T07:35:34Z
- **提交信息**: [Rust Frontend][gRPC] Report the hash lookahead in ServerInfo (#72932)

Signed-off-by: Karen Chung <karenc@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [22a9260](https://github.com/vllm-project/vllm/commit/22a9260702e375f710f50821734934a5a1dcd3c0)

- **作者**: Akine-Ko
- **时间**: 2026-12-09T07:14:45Z
- **提交信息**: [Bugfix][EC] Recompute filesystem entries exceeding CPU tier capacity (#72741)

Signed-off-by: Akine-Ko <2923601304@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f1e5ce7](https://github.com/vllm-project/vllm/commit/f1e5ce7ff197e2b70d1cf319bafad14e4a8e729a)

- **作者**: Ankit Raj
- **时间**: 2026-12-09T07:07:06Z
- **提交信息**: [Bugfix][KV Offload] Release an unscheduled plan's pins when nothing is in flight (#72908)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e375d68](https://github.com/vllm-project/vllm/commit/e375d68183e870ae454554df4683c7ed0faaa8fe)

- **作者**: Sjtale
- **时间**: 2026-12-09T06:56:10Z
- **提交信息**: [Kernel][MoE] Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2) (#73003)

Signed-off-by: Xzx <kimbre64@gmail.com>
Co-authored-by: Xzx <kimbre64@gmail.com>

### [a1f9676](https://github.com/vllm-project/vllm/commit/a1f96766bec3d4c9b35c781ec529b7130afab5f0)

- **作者**: QAQtina
- **时间**: 2026-12-09T06:31:31Z
- **提交信息**: [Perf][Qwen4Exp] Enable fused hc_up_gate_mix_small_m on SM80 (#72822)

Signed-off-by: QAQtina <jetament@gmail.com>
Co-authored-by: QAQtina <jetament@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d1a4c11](https://github.com/vllm-project/vllm/commit/d1a4c11024fe8b8e31ded5d406810cf6436745e8)

- **作者**: Johnson
- **时间**: 2026-12-09T06:11:37Z
- **提交信息**: [Perf] Run small-M block-FP8 GEMMs on FlashInfer's TRT-LLM kernel on SM100 and SM103 (#69949)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [2ef14f9](https://github.com/vllm-project/vllm/commit/2ef14f90f01ff9db39141c957f6935e6480ea898)

- **作者**: edrethardo
- **时间**: 2026-12-09T05:24:06Z
- **提交信息**: [Bugfix][Spec Decode][Qwen4Exp] Avoid temporary MTP vocab allocations (#72846)

Signed-off-by: Ed Rethardo <47067768+edrethardo@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0e2973e](https://github.com/vllm-project/vllm/commit/0e2973ef23ec3c2b679ce0c266c109e9922dbcee)

- **作者**: jonahsamost
- **时间**: 2026-12-09T04:56:28Z
- **提交信息**: [Refactor] Simplify GLM sparse indexer decode grouping with gather (#64735)

Signed-off-by: jonah <jsamost@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9b5ec80](https://github.com/vllm-project/vllm/commit/9b5ec8091e2700c7810b726d10bc15e94fc29c7c)

- **作者**: Thang Nguyen
- **时间**: 2026-12-09T04:06:46Z
- **提交信息**: [CI/Build] Lock cuda-bindings and cuda-python to the CUDA 13 image's versions (#72956)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d906bfd](https://github.com/vllm-project/vllm/commit/d906bfd6e31f243518891a6927aeaa02dfbfe4cf)

- **作者**: Yarikama
- **时间**: 2026-12-09T04:04:22Z
- **提交信息**: [Bugfix][Multimodal] Accept NumPy and tensor images in the remaining vLLM-owned processors (#69353)

Signed-off-by: yarikama <amaki30226@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [12ce625](https://github.com/vllm-project/vllm/commit/12ce625362892a75f3fadb6876f8dfdb5a855d2b)

- **作者**: vcdlk
- **时间**: 2026-12-09T03:19:44Z
- **提交信息**: [Model] Add OmniEVIE-4B support (#71616)

Signed-off-by: vcdlk <476041181@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a74a87a](https://github.com/vllm-project/vllm/commit/a74a87aa08358ff48041ddff92945d3821399fab)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-09T02:36:57Z
- **提交信息**: [Bugfix][LoRA] Accept classification adapters with an unused pre_classifier entry (#72712)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3e8d286](https://github.com/vllm-project/vllm/commit/3e8d2867b46a52e75c5191c151ace1bb01d3ecfd)

- **作者**: vanshil shah
- **时间**: 2026-12-09T02:00:06Z
- **提交信息**: [Model] Add NemotronForDecision: bidirectional decision reads, one per question or packed (#69723)

Signed-off-by: vanshil shah <49670736+vanshilshah97@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [c49ad61](https://github.com/vllm-project/vllm/commit/c49ad619b5989ebdbc8b9ba72d90b6e37b381a74)

- **作者**: Giuseppe Grossi
- **时间**: 2026-12-09T01:55:09Z
- **提交信息**: [ROCm][Kernel] Migrate quick reduce to libtorch stable (#69950)

Signed-off-by: Giuseppe Grossi <ggrossi@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [650396c](https://github.com/vllm-project/vllm/commit/650396c3f6a5680ebe20f9eee1a154050ea76f19)

- **作者**: 楼佳悦Joy
- **时间**: 2026-12-09T01:29:04Z
- **提交信息**: [Perf][CPU] Add fast path for frequency/presence-only penalties in CPUPenalties (#70576)

Signed-off-by: QRMM <qianrenmumu@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5c0925c](https://github.com/vllm-project/vllm/commit/5c0925c5bb8139bee1f5298786a6bf33344f551f)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-09T01:24:49Z
- **提交信息**: [XPU][CI] Enable more misc jobs on Intel CI (tracing, lm_eval, determinism, examples) (#71229)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>

### [bf95372](https://github.com/vllm-project/vllm/commit/bf95372cc25937dc9767d09f104cd04059b47579)

- **作者**: pkousha
- **时间**: 2026-12-09T01:10:48Z
- **提交信息**: [RL] Support partitioned trainer source groups for NCCL M2N (#62853)

Signed-off-by: pkousha <pkousha@nvidia.com>
Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Codex <codex@openai.com>

### [9f07cbd](https://github.com/vllm-project/vllm/commit/9f07cbd0621d6d04ed2c3035e1c896fd32af9a64)

- **作者**: amd-preetesh
- **时间**: 2026-12-09T01:10:08Z
- **提交信息**: [Feat] [AMD] ultraquant: Add MTP verify decode (#67327)

Signed-off-by: amd-preetesh <330108521+amd-preetesh@users.noreply.github.com>
Co-authored-by: amd-preetesh <330108521+amd-preetesh@users.noreply.github.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3016170](https://github.com/vllm-project/vllm/commit/3016170b091625bb900c5afbcbffacff8f6e79ad)

- **作者**: mispa-ms
- **时间**: 2026-12-09T00:53:11Z
- **提交信息**: [Kimi K3][Bugfix] Register the MegaMoE layers with EPLB (#70723)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [b80620d](https://github.com/vllm-project/vllm/commit/b80620d0bd6c58c4bd9abc1bb255fb38b0fa8e16)

- **作者**: Yiran (Andrew) Wu
- **时间**: 2026-12-09T00:41:04Z
- **提交信息**: [Bugfix][Spec Decode] Allow DP dummy runs to skip drafts (#69494)

Signed-off-by: Yiran Wu <yiran@inferact.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [739ecfd](https://github.com/vllm-project/vllm/commit/739ecfdaeee97cd2c0e59aca57ca13c5e37adb93)

- **作者**: Aaron Hao
- **时间**: 2026-12-09T00:39:48Z
- **提交信息**: [Spec Decode] Build LiLiCorr inference buffers in the post-load hook (#71425)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [1ec9825](https://github.com/vllm-project/vllm/commit/1ec982504e48c1c2d85ac49c8dde64b928fd60dc)

- **作者**: Nils Matteson
- **时间**: 2026-12-09T00:33:27Z
- **提交信息**: [Bugfix][Model Loader] Release the NCCL buffers fastsafetensors leaves behind after loading (#72573)

Signed-off-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-10
**监控日期**: 2026-12-09
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8257
- **最后更新**: 2026-12-10T08:00:46Z

## 提交统计

- **昨日提交总数**: 31
- **提交者数量**: 26
- **主要提交者**: Chaoying, Litao Chen, Yueqian Lin

## AI分析总结

# vllm-omni 昨日提交分析（第 1/1 批，共 31 条）

## 1. 主要更新类型
- **Bug 修复**：约 9 条，占比最高（流式 PCM 格式、Step-Audio2 权重流式加载、SeedVR2 黑帧、Nemotron 双工工具调用等）。
- **性能优化**：约 8 条（重采样零拷贝、VAE 激活释放、AdaLN 预计算、ring attention 传输等）。
- **硬件/后端适配（Ascend NPU）**：约 6 条，是单一维度最集中的方向。
- **模型接入与重构**：新增 Cosmos3-Nano、Alpamayo 2 Edge、FastPAN2 等模型；模块搬迁与元数据梳理等内部重构。
- **上游同步与 CI**：rebase 到 vLLM 0.35.0，补充 NPU 性能测试与 TTS 回归用例。
- **文档更新**：仅 1 条（MammothModa2 Preview 文档）。

## 2. 关键变更点与项目方向的关系
- **上游基线升级**（vLLM 0.35.0）是本批最重要的一条，决定了所有后续功能的 API 与运行时基础。
- **语音链路修复与增强**（WAV 保真、Qwen3-TTS 分词器按需加载、流式文本输入与 text lead）直接对应 README 中"omni-modality serving"的核心卖点——多模态语音服务的正确性与低延迟。
- **Ascend NPU 深化**（融合 DiT 调制算子、MiniMax-H3 fp8/mxfp8 量化注意力、Vidu S3 支持、分段注意力与 USP 切分）体现项目向国产硬件与低成本部署扩展的意图。
- **扩散/视频模型优化**（SeaCache、VAE 激活释放、BF16 DiT 备选路径）服务于"fast and cheap"的目标。

## 3. 对项目的影响与潜在意义
- 稳定性提升：修复集中在流式输出与权重加载，减少生产环境的静默错误（如日志中 stream flag 硬编码为 true 的问题）。
- 内存与吞吐改善：激活释放、按需加载分词器、mmap 路径融合绑定，均降低显存占用。
- 生态广度扩大：一周内新增/增强 5+ 个模型，显示模型接入成本在下降。
- 风险点：大规模 rebase 与多 AI 工具共同署名的提交较多，需关注回归测试覆盖是否充分。

## 4. 值得关注的技术点
- 整数比流式重采样的零窗口拷贝（前端音频处理细节优化）。
- ring attention 的 copy-engine K/V 传输与 AR chunk 元数据下沉到输出类型（分布式注意力架构演进）。
- checkpoint-mmap 路径上的 fused many-to-one 绑定（[2/N] 系列，说明有后续）。
- SeedVR2 黑帧的可选 BF16 DiT 路径，属于"尽力而为"的数值稳定性折中。

## 5. 对项目发展的整体影响
这批提交表明 vllm-omni 正处于**多模态广度扩张 + Ascend 硬件深耕 + 上游对齐**三线并行的阶段。围绕 README"人人可用的快速廉价全模态服务"这一目标，语音链路的正确性修复与 NPU 量化支持降低了实际部署门槛，而持续的模型接入和性能微调则在巩固其作为 vLLM 多模态扩展层的定位。后续应重点关注 rebase 引入的兼容性问题，以及 [2/N] 系列重构的收尾情况。

## 详细提交记录

### [c58e081](https://github.com/vllm-project/vllm-omni/commit/c58e08134b2c261f53ea47e84463a30d70ad3744)

- **作者**: Litao Chen
- **时间**: 2026-12-09T20:45:47Z
- **提交信息**: [Bugfix] Preserve streamed PCM format in speech client WAV files (#11566)

Signed-off-by: Chen12413 <18898662113@163.com>

### [24df9bf](https://github.com/vllm-project/vllm-omni/commit/24df9bfceaec10c876237234934a55af9c00085a)

- **作者**: Zhou Taichang
- **时间**: 2026-12-09T19:15:06Z
- **提交信息**: [Rebase] Rebase to vLLM 0.35.0 (#11874)

Signed-off-by: tzhouam <tzhouam@connect.ust.hk>
Signed-off-by: Codex <codex@openai.com>
Signed-off-by: Gemini 4 Neon <noreply@google.com>
Signed-off-by: Zhou Taichang <tzhouam@connect.ust.hk>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: Codex <codex@localhost>
Co-authored-by: Gemini 4 Neon <noreply@google.com>

### [ccb8246](https://github.com/vllm-project/vllm-omni/commit/ccb8246ef0e2d1f435979f1b887f36362c2f5f66)

- **作者**: Chenlitao1e
- **时间**: 2026-12-09T18:59:51Z
- **提交信息**: [Model] Load the Qwen3-TTS Talker text tokenizer only when needed (#11592)

Signed-off-by: Chenlitao1e <chenlitao1231@163.com>

### [7be5cb7](https://github.com/vllm-project/vllm-omni/commit/7be5cb7a8271185e3e292c2e571181108dafcb7e)

- **作者**: Maithili Joshi
- **时间**: 2026-12-09T18:56:54Z
- **提交信息**: [Bugfix] Stream Step-Audio2 checkpoint weights (#11676)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [a49f2b9](https://github.com/vllm-project/vllm-omni/commit/a49f2b9ad02388423fffabd9e42e8941f06bdee6)

- **作者**: Chenlitao1e
- **时间**: 2026-12-09T18:00:06Z
- **提交信息**: [Frontend] Avoid window copies in integer-ratio streaming audio resampling (#11594)

Signed-off-by: Chenlitao1e <chenlitao1231@163.com>

### [6159c50](https://github.com/vllm-project/vllm-omni/commit/6159c5029895cd22b531d0516909a7755d042ba5)

- **作者**: Chaoying
- **时间**: 2026-12-09T17:11:51Z
- **提交信息**: [Hardware][Ascend] Tile the exact NPU kernel of the fused DiT modulation op (#11857)

Signed-off-by: linchaoying6 <linchaoying6@jd.com>
Co-authored-by: linchaoying6 <linchaoying6@jd.com>

### [627e340](https://github.com/vllm-project/vllm-omni/commit/627e3401662d8871130f289862e98bc63a66426a)

- **作者**: fan2956
- **时间**: 2026-12-09T17:11:02Z
- **提交信息**: [Hardware][Ascend] Support MiniMax-H3 quantized attention with fp8/mxfp8 (#10193)

Signed-off-by: fan2956 <zhoufan53@huawei.com>

### [a9a87db](https://github.com/vllm-project/vllm-omni/commit/a9a87db36d164e5fd33f0cd0506e71bdf3b870b7)

- **作者**: Lingwei1943
- **时间**: 2026-12-09T16:31:50Z
- **提交信息**: [Speech] log the real request stream flag in SpeechE2E (was hardcoded true) (#10748)

Signed-off-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: skyearthsong <6636149+skyearthsong@users.noreply.github.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [ea29416](https://github.com/vllm-project/vllm-omni/commit/ea2941630adf462f69211c8e1f440ef07421057f)

- **作者**: Dong1017
- **时间**: 2026-12-09T12:55:22Z
- **提交信息**: [CI][MiniMax-H3] Add a 50-step A3 perf case for the NPU path (#11761)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [a9543c6](https://github.com/vllm-project/vllm-omni/commit/a9543c6cf883ec27ee5738321cf2d1814b31dcea)

- **作者**: Lucas Kabela
- **时间**: 2026-12-09T12:44:07Z
- **提交信息**: [Frontend] Share robot-policy msgpack codec and harden OpenPI sessions (#10199)

Signed-off-by: Lucas Kabela <20960393+Lucaskabela@users.noreply.github.com>
Signed-off-by: lucaskabela <lkabela@runwayml.com>
Co-authored-by: Lucas Kabela <20960393+Lucaskabela@users.noreply.github.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [fcb2225](https://github.com/vllm-project/vllm-omni/commit/fcb22259d119612e44466a8bc27670ccd85a63b1)

- **作者**: Ruoxi000
- **时间**: 2026-12-09T12:37:30Z
- **提交信息**: [Bugfix] Add opt-in BF16 DiT compute for intermittent SeedVR2 black frames (#11017)

Signed-off-by: Ruoxi000 <ruoxi.ji2000@gmail.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [c1c8684](https://github.com/vllm-project/vllm-omni/commit/c1c8684713664ccbd91ac4be73bc5aa53a1cc807)

- **作者**: Sheng GAO
- **时间**: 2026-12-09T12:37:07Z
- **提交信息**: [Core] Move AR chunk metadata to diffusion output types (#11229)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>

### [ff276c7](https://github.com/vllm-project/vllm-omni/commit/ff276c73d507b318617a0bf43906a31711ed7308)

- **作者**: amy-why-3459
- **时间**: 2026-12-09T09:39:03Z
- **提交信息**: [Bugfix] Share offline multimodal generation and stop profiling after all outputs (#11847)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Signed-off-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>
Co-authored-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>

### [97578a9](https://github.com/vllm-project/vllm-omni/commit/97578a9e0d04816c07232c17487e6835b7d17c18)

- **作者**: MuweiZ
- **时间**: 2026-12-09T06:48:58Z
- **提交信息**: [Core] [2/N] Support fused many-to-one checkpoint bindings on the checkpoint-mmap path (#10936)

Signed-off-by: MuweiZ <50815423+MuweiZ@users.noreply.github.com>

### [8e9ac13](https://github.com/vllm-project/vllm-omni/commit/8e9ac1370959aebd2a6511cec4e91f7387affcba)

- **作者**: Sheng GAO
- **时间**: 2026-12-09T06:30:29Z
- **提交信息**: [Hardware][Ascend] Support Vidu S3 Mini and Pro on 910B4 (#11831)

Signed-off-by: sheng <sheng.gao.dev@gmail.com>

### [081d2b5](https://github.com/vllm-project/vllm-omni/commit/081d2b5916f0170749e0ece6fa6e114de9b1e582)

- **作者**: Linze Shi
- **时间**: 2026-12-09T06:12:02Z
- **提交信息**: [CI/Build] Enable ASR escalation for the Qwen3-TTS cached predictor test (#10358)

Signed-off-by: Linze-Shi <linzeshi0@gmail.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [d3b336f](https://github.com/vllm-project/vllm-omni/commit/d3b336f286661b75416c23542239f5c7aa9dd77e)

- **作者**: LaiRuiqi
- **时间**: 2026-12-09T06:04:34Z
- **提交信息**: [Bugfix][Nemotron VoiceChat] Nemotron full duplex mode's agent toolcall response  (#11691)

Signed-off-by: Lai Ruiqi <lrq619@gmail.com>
Co-authored-by: Lai Ruiqi <lrq619@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [01f5a2e](https://github.com/vllm-project/vllm-omni/commit/01f5a2e29a4b5ee3717a152122e33ae645950a97)

- **作者**: Yide Zou
- **时间**: 2026-12-09T04:08:44Z
- **提交信息**: [Core] Add opt-in copy-engine K/V transport for ring attention (#10045)

Signed-off-by: Yide Zou <helloyide@gmail.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0d02622](https://github.com/vllm-project/vllm-omni/commit/0d026222493b154be23a5ce806169faf572e9582)

- **作者**: WenjieYan
- **时间**: 2026-12-09T04:05:16Z
- **提交信息**: [Hardware][Ascend] Guard the MRv2 Ngram hook and document MammothModa2 Preview (#8978)

Signed-off-by: wenj-yan <wenjyan@outlook.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [188511a](https://github.com/vllm-project/vllm-omni/commit/188511a51d21f8f7ebd3ea8567d7e7a9c33cecd4)

- **作者**: MaciejBalaNV
- **时间**: 2026-12-09T04:02:36Z
- **提交信息**: Add Cosmos3-Nano-Sim-Auto model (#10964)

Signed-off-by: Maciej Bala <mbala@nvidia.com>
Signed-off-by: Yuliya Zhautouskaya <yzhautouskay@nvidia.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Yuliya Zhautouskaya <yzhautouskay@nvidia.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>

### [08cd66e](https://github.com/vllm-project/vllm-omni/commit/08cd66ebb8f6ce1223aaa6236425e28fbaa2952e)

- **作者**: Yueqian Lin
- **时间**: 2026-12-09T03:23:45Z
- **提交信息**: [Feat][Qwen3-TTS] Streamed text input and a text lead for running requests (#8621)

Signed-off-by: Yueqian Lin <linyueqian@outlook.com>

### [69483ed](https://github.com/vllm-project/vllm-omni/commit/69483edf1a0ec107f6b560881346dbb9e6dbdef2)

- **作者**: y-null
- **时间**: 2026-12-09T03:22:38Z
- **提交信息**: [MiniCPM-o] Improve Turn TTFT and add Seed-TTS Nightly coverage (#11863)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [7a9d840](https://github.com/vllm-project/vllm-omni/commit/7a9d84017692637825e1e970f86b2484d639f66d)

- **作者**: Krzysztof Tomala
- **时间**: 2026-12-09T03:06:02Z
- **提交信息**: [Model] Cosmos3: accept caller-supplied initial noise (#11237)

Signed-off-by: Krzysztof Tomala <ktomala@nvidia.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>

### [417085e](https://github.com/vllm-project/vllm-omni/commit/417085ec3c87b83906a55989037ccd14ad62f0c9)

- **作者**: wrymer-nvidia
- **时间**: 2026-12-09T03:02:08Z
- **提交信息**: [Perf][Cosmos3] Enable SeaCache for Cosmos3-Nano-Transfer-Auto (#11416)

Signed-off-by: Wojciech Rymer <wrymer@nvidia.com>

### [0835028](https://github.com/vllm-project/vllm-omni/commit/0835028eabd8aff430eb57cf902d7498efd11792)

- **作者**: wangyu
- **时间**: 2026-12-09T02:58:58Z
- **提交信息**: [Bugfix] Use empty temp dir in FP8 quantization conflict test (#10747)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>
Signed-off-by: wangyu <yenuo26@users.noreply.github.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [3c7d83f](https://github.com/vllm-project/vllm-omni/commit/3c7d83fe64b353e65863be48be549f3a1b844e1c)

- **作者**: Krzysztof Tomala
- **时间**: 2026-12-09T02:44:17Z
- **提交信息**: [Model] Add Alpamayo 2 Edge (#11636)

Signed-off-by: Krzysztof Tomala <ktomala@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: 汪志鹏 <wangzhipeng628@gmail.com>

### [74ade6c](https://github.com/vllm-project/vllm-omni/commit/74ade6c6246f70ff741408ce70de1769869bf334)

- **作者**: YeFeng24
- **时间**: 2026-12-09T02:27:54Z
- **提交信息**: [Hardware][Ascend][Diffusion] Qwen-Image-2.1: apply piecewise-spans attention and USP shard on prefill prefix  (#11329)

Signed-off-by: YeFeng24 <yefeng24@huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [401af75](https://github.com/vllm-project/vllm-omni/commit/401af758c0ef0bfdc78ffd2fb82ae7a96aa40c39)

- **作者**: 汪志鹏
- **时间**: 2026-12-09T02:17:19Z
- **提交信息**: [Model] Add FastPAN2, the 8-step PDD student of PAN 2 with VSA2 sparse attention (#11526)

Signed-off-by: 汪志鹏 <wangzhipeng628@gmail.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7f0a8fe](https://github.com/vllm-project/vllm-omni/commit/7f0a8fe433d25d3c87410758bd2107dca9f3b27c)

- **作者**: Sheng GAO
- **时间**: 2026-12-09T01:58:55Z
- **提交信息**: [Core] Move FlowEuler into the CausVid model package (#11231)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

### [651e773](https://github.com/vllm-project/vllm-omni/commit/651e7738612b516d0d1144a5e7ced07189f9d4a8)

- **作者**: Yucheng Hu
- **时间**: 2026-12-09T01:52:22Z
- **提交信息**: [Perf][Flux3] Free VAE encoder activations once consumed (#11310)

Signed-off-by: Yucheng Hu <yc6820@outlook.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

### [7496418](https://github.com/vllm-project/vllm-omni/commit/74964189f5225d108c0c761fe236370b4b7ec3d0)

- **作者**: Sheng GAO
- **时间**: 2026-12-09T01:47:53Z
- **提交信息**: [Model] Precompute MiniMax-H3-Image AdaLN for single-GPU DLO (#11790)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

---
