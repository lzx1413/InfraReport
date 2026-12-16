# GitHub Stars 合并报告 - 2026-12-15

**合并日期**: 2026-12-16
**监控日期**: 2026-12-15
**仓库数量**: 7

## 目录

1. [ByteDance-Seed/VeOmni](#ByteDance-Seed-VeOmni)
2. [ModelTC/LightX2V](#ModelTC-LightX2V)
3. [huggingface/diffusers](#huggingface-diffusers)
4. [sgl-project/sglang](#sgl-project-sglang)
5. [vipshop/cache-dit](#vipshop-cache-dit)
6. [vllm-project/vllm](#vllm-project-vllm)
7. [vllm-project/vllm-omni](#vllm-project-vllm-omni)

---

<a id="ByteDance-Seed-VeOmni"></a>


**报告日期**: 2026-12-16
**监控日期**: 2026-12-15
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2348
- **最后更新**: 2026-12-15T14:09:41Z

## 提交统计

- **昨日提交总数**: 10
- **提交者数量**: 8
- **主要提交者**: Yusen Gao, Sylan1024, AWA

## AI分析总结

# VeOmni 昨日提交分析（第 1/1 批，共 10 条）

## 1. 主要更新类型
- **Bug 修复为主（约 7 条）**，集中在损失计算、标签掩码、注意力掩码等数值正确性问题
- **功能新增 2 条**：FP8 参数 AllGather、Intel XPU 融合 AdamW 内核
- **文档更新 2 条**：示例说明修正、数据集状态恢复相关说明
- 无大规模重构，属于高频迭代的稳定性与性能打磨阶段

## 2. 关键变更点与项目方向的关系
- **分布式效率**：为 torchao 投影层引入张量级 FP8 参数 AllGather，直接呼应 README 中"Model-Centric Distributed Recipe Zoo"的分布式训练核心定位
- **多硬件覆盖**：Intel XPU 融合 AdamW + 拷贝流状态卸载、Ascend NPU 上保留 FP32 门控 RMSNorm 中间量、NPU eager kv_round 免 FP8 转换，强化了跨硬件（XPU/NPU）后端能力
- **训练数值正确性**：修复 padded micro batch 计入损失 token、忽略标签未在 gather/scatter 前掩码等问题，保障多模态训练的 loss 统计准确
- **数据管线健壮性**：末尾不完整 batch 拆分、DiT micro batch 按样本数加权、ShardedIterableDataset 断点续训状态恢复，支撑长周期大规模训练

## 3. 对项目的影响和潜在意义
- FP8 AllGather 与融合 AdamW 有望降低通信与优化器开销，提升大模型训练吞吐
- 一批数值 bug 修复直接改善训练曲线可信度，避免静默的指标偏差
- 数据集状态恢复补齐了容错短板，增强集群故障恢复能力，对多模态长时训练尤为关键

## 4. 值得关注的技术点
- **FP8 参数通信**与**梯度/激活 FP8**不同，对参数精度与通信格式的协同设计要求更高
- XPU 上用**独立 copy stream 做优化器状态卸载**，是隐藏主机-设备传输延迟的典型手法
- Ascend 上刻意**保留 FP32 RMSNorm 中间结果**，体现对 NPU 低精度数值稳定性的工程取舍
- GLM-MoE-DSA eager 核与 SDPA 同步支持布尔注意力掩码，显示 MoE 长上下文模型的适配深度

## 5. 对项目发展的整体影响
这些提交表明 VeOmni 正从"功能搭建"转向"生产级打磨"：一方面持续扩展 FP8、多硬件后端等性能前沿能力，另一方面系统性修补损失统计、数据断点续训等训练基础设施细节。二者结合将提升项目在真实多模态大规模训练场景中的可用性与可信度，巩固其作为模型中心分布式训练方案库的定位，也为论文中提出的 scaling recipe 提供更坚实的工程支撑。总体而言，这批提交虽多为中小型改动，却在正确性、性能与可扩展性三个维度同步推进，符合项目走向成熟稳定期的节奏。

## 详细提交记录

### [2006cce](https://github.com/ByteDance-Seed/VeOmni/commit/2006cce6d7a01efc41627879245072069d214501)

- **作者**: Yusen Gao
- **时间**: 2026-12-15T09:49:35Z
- **提交信息**: [dist, ops, docs] feat: add tensorwise FP8 parameter AllGather for torchao projections (#1590)

### [c42aee7](https://github.com/ByteDance-Seed/VeOmni/commit/c42aee7d57afc64f658d7bdf8ce2202addfef889)

- **作者**: Wentao Xu
- **时间**: 2026-12-15T08:40:17Z
- **提交信息**: [docs] fix: name the single-rank settings in the HunyuanVideo 1.5 example (#1610)

Co-authored-by: Wentao Xu <243517329+WentaoXu03@users.noreply.github.com>

### [cda0446](https://github.com/ByteDance-Seed/VeOmni/commit/cda04467356713e92e9abc8627c9bc85fb0453c2)

- **作者**: kahlun
- **时间**: 2026-12-15T08:40:10Z
- **提交信息**: [optim, perf] feat: use the fused AdamW kernel and copy streams for state offload on Intel XPU (#1605)

### [964507a](https://github.com/ByteDance-Seed/VeOmni/commit/964507abadd22ee3eafb59e8c1b313c435699bc1)

- **作者**: Bo Xu
- **时间**: 2026-12-15T08:40:02Z
- **提交信息**: [data, trainer] fix: split partial final batches and weight DiT micro batches by sample count (#1595)

### [bcf3a2d](https://github.com/ByteDance-Seed/VeOmni/commit/bcf3a2de1ee4324452cc09eaa66e8519624a97e5)

- **作者**: Bo Xu
- **时间**: 2026-12-15T08:39:55Z
- **提交信息**: [trainer] fix: skip padded micro batches when counting loss tokens (#1594)

### [d292a45](https://github.com/ByteDance-Seed/VeOmni/commit/d292a45851f697c9e77d6c3ca5c27cb812b0578a)

- **作者**: Sylan1024
- **时间**: 2026-12-15T08:39:47Z
- **提交信息**: [ops] fix: mask ignored labels before gathering and scattering token log probabilities (#1593)

Co-authored-by: ningsiyuan1024 <255516746+ningsiyuan1024@users.noreply.github.com>

### [cba6516](https://github.com/ByteDance-Seed/VeOmni/commit/cba6516ae4f96777318246d4e3ec005213d8092e)

- **作者**: Fazzie
- **时间**: 2026-12-15T08:39:40Z
- **提交信息**: [ops] fix: retain FP32 gated RMSNorm intermediates on Ascend (#1586)

### [38d4117](https://github.com/ByteDance-Seed/VeOmni/commit/38d4117f084c9e2c3aa0c0b073cc8965116793ff)

- **作者**: luoxiaoming01
- **时间**: 2026-12-15T07:19:58Z
- **提交信息**: [ops] fix: support NPU eager kv_round without fp8 cast (#1600)

### [dc44c62](https://github.com/ByteDance-Seed/VeOmni/commit/dc44c628d53a039099b3704ba623333a5be743a7)

- **作者**: luoxiaoming01
- **时间**: 2026-12-15T04:11:48Z
- **提交信息**: [data, docs] fix: checkpoint and restore ShardedIterableDataset state (#1537)

### [33e0036](https://github.com/ByteDance-Seed/VeOmni/commit/33e0036b6ea9be868ce29c84ee498ae1e4640106)

- **作者**: AWA
- **时间**: 2026-12-15T02:44:52Z
- **提交信息**: [model, ops] fix: handle boolean attention masks in GLM-MoE-DSA eager kernels and SDPA (#1589)

Signed-off-by: bc15575202581 <bc15575202581@gmail.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-16
**监控日期**: 2026-12-15
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3100
- **最后更新**: 2026-12-16T07:51:55Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: GaoYuYang, 乌萨奇大帝

## AI分析总结

## ModelTC/LightX2V 昨日提交分析（批次 1/1）

### 1. 主要更新类型
- **性能优化**（1条）：LoRA 投影与基础 GEMM 的融合式累加计算。
- **硬件适配优化**（1条）：Enflame GCU 平台上注意力元数据的缓存与复用，减少主机到设备的数据传输。

### 2. 关键变更点及与项目方向的关系
- **LoRA 提速**：在 `lora_mode=separate` 模式下，将 LoRA 的缩放乘法下沉到 [tokens, rank] 的小张量上，并用 `addmm_` 的 beta=1 尾声把上投影直接累加进基础 GEMM 输出，消除了对 [tokens, out] 大张量的 2-6 GB 多次读写。基础 GEMM（含量化版本）保持不变，缩放仍为设备端张量，无主机同步。这与 LightX2V 追求视频生成推理极致轻量、高效的方向高度一致。
- **GCU 平台优化**：缓存 Qwen Image 的 conditioning 索引与最近两次联合序列偏移，Wan 模型在全部注意力路径使用 Enflame Flash Attention 时将偏移初始化在输入 GCU 设备上，并统一转为 int32 以复用，减少重复的 H2D 拷贝与 CPU 端计算。混合后端场景保持原有放置策略，兼容性得到保障。

### 3. 对项目的影响和潜在意义
- LoRA 优化在 AMD R9700（gfx1201）上实测各线性层提速 1.09x–1.31x，LoRA 的整体开销显著下降，使 LoRA 微调/适配模型的实时推理成本更接近基础模型。
- GCU 优化在 Enflame 硬件上降低注意力开销与传输延迟（端到端速度提升尚待验证），扩大了 LightX2V 对国产加速卡生态的覆盖，契合其多硬件后端支持的定位。
- 两条提交均为纯优化路径，不改变数值语义（算术等价、单次舍入），回归风险较低。

### 4. 值得关注的技术点
- **尾声融合（epilogue fusion）**：利用 `addmm_` 的 beta=1 原地累加替代独立的 add 张量，前提是输出为 2-D、单位步长且 LoRA dtype 匹配——这种"条件式优化、否则回退原式"的写法值得借鉴。
- **设备端张量缩放**避免了 host sync，是 GPU/加速卡编程中的关键细节。
- GCU 侧用"长度+设备"为键的双条目缓存处理偏移复用，兼顾了命中率与内存占用；提交坦承 GCU 验证待完成，体现了工程严谨性。

### 5. 对项目发展的影响
LightX2V 是面向高效视频生成的推理框架，README 显示其强调轻量化、多文档、Docker 部署与广泛硬件支持。这两条提交分别强化了其核心竞争力：一是让 LoRA 适配模型的推理开销大幅压缩，支撑"低成本个性化视频生成"；二是在 Enflame GCU 上补齐优化短板，呼应其多后端（ROCm、GCU 等）适配路线。整体来看，项目正从"功能可用"向"各硬件后端的极致性能打磨"阶段推进，此类细粒度内核级优化将持续巩固其在高效视频推理领域的技术壁垒。

## 详细提交记录

### [cc6577e](https://github.com/ModelTC/LightX2V/commit/cc6577ef04fd6b978aa861bb415c7e0b00b1632e)

- **作者**: GaoYuYang
- **时间**: 2026-12-15T13:04:30Z
- **提交信息**: perf(lora): accumulate the LoRA up projection into the base GEMM output and scale the rank-sized intermediate (#1772)

## Summary

With `lora_mode` `separate` (and for the projections that `consumer`
does not fuse), every LoRA linear runs `add_lora(output, x) = (output +
apply_lora(x)).to(output.dtype)` with `apply_lora(x) = lora_strength *
lora_scale * ((x @ A^T) @ B^T)`. Besides the two small GEMMs this makes
three extra passes over the [tokens, out] tensor: the up projection
writes a new tensor, the scale multiply reads and writes it, and the add
reads it together with the base output and writes the sum. For the fused
FFN input projection of MiniMax-H3 (out = 28672) at 37.9k tokens each
pass moves 2-6 GB.

- `apply_lora` multiplies `lora_strength * lora_scale` into the [tokens,
rank] intermediate instead of the [tokens, out] product (same
arithmetic, one rounding; `consumer` mode benefits through
`project_parts`).
- `add_lora` accumulates the up projection into the base output with
`addmm_` (the GEMM's beta = 1 epilogue) when the output is a 2-D tensor
with unit stride in the LoRA dtype; otherwise it keeps the previous
expression. All call sites pass a fresh GEMM result, so accumulating in
place is safe. Base GEMMs (including quantized ones) are not touched,
and the scale stays a device tensor (no host sync).

## Results

AMD Radeon AI PRO R9700 (gfx1201), ROCm 7.2.4, torch 2.10.0. LightX2V
main 83a424ac. MiniMax-H3 DiT shapes, M = 37869 tokens (768x1344x124),
rank 128; mean of 10 calls after 3 warmup calls.

| Linear (out x in) | BF16 base + LoRA, before -> after | FP8
(fp8-triton) base + LoRA, before -> after |
| --- | --- | --- |
| q/k/v 7168 x 5376 | 31.5 -> 25.4 ms (1.24x) | 25.9 -> 20.7 ms (1.25x)
|
| attention out 5376 x 7168 | 29.5 -> 25.1 ms (1.18x) | 25.4 -> 21.4 ms
(1.18x) |
| FFN in 28672 x 5376 | 124.9 -> 102.7 ms (1.22x) | 89.5 -> 68.3 ms
(1.31x) |
| FFN out 5376 x 14336 | 57.4 -> 49.4 ms (1.16x) | 45.6 -> 41.8 ms
(1.09x) |
| LoRA cost per DiT block (6 linears) | 80.7 -> 25.7 ms | 72.9 -> 27.3
ms |

End to end (MiniMax-H3 t2av, 768x1344x124, 4-step LoRA, block offload,
same GPU, sequential runs):

| Configuration | denoising step | end to end |
| --- | --- | --- |
| main, `fp8-triton` DiT, `lora_mode: separate` | 39.60 -> 38.35 s |
199.6 -> 193.6 s (-3.0%) |
| e8ddf40, `fp8-triton` DiT, dynamic LoRA | 39.72 -> 38.37 s | 201.4 ->
195.6 s (-2.9%) |
| e8ddf40, BF16 DiT, dynamic LoRA | 43.02 -> 41.67 s | 213.7 -> 208.3 s
(-2.5%) |
| main, `fp8-triton` DiT, `lora_mode: consumer` | 39.29 -> 38.16 s |
(requests run out of memory on this 32 GB GPU with and without the
patch) |

Numerics: against an FP32 reference the LoRA linear error goes from
2.40e-3 to 2.34e-3 (one rounding less); the outputs differ from the
previous ones by 1.5e-3. As with any rounding change, 4-step sampling
then diverges in fine detail (video PSNR 20.5 dB against the previous
output; a same-config rerun gives 47 dB and FP8 vs BF16 gives 20.4 dB),
with no visible degradation.

## NVIDIA

GeForce RTX 5090 (sm_120), torch 2.11.0+cu130, Triton 3.6.0; same shapes
and method.

| Linear (out x in) | BF16 base + LoRA, before -> after | FP8
(fp8-triton) base + LoRA, before -> after |
| --- | --- | --- |
| q/k/v 7168 x 5376 | 17.4 -> 15.9 ms (1.10x) | 10.8 -> 9.3 ms (1.17x) |
| attention out 5376 x 7168 | 17.3 -> 15.9 ms (1.08x) | 10.9 -> 9.7 ms
(1.12x) |
| FFN in 28672 x 5376 | 71.2 -> 64.9 ms (1.10x) | 39.7 -> 33.4 ms
(1.19x) |
| FFN out 5376 x 14336 | 33.2 -> 32.0 ms (1.04x) | 20.4 -> 19.1 ms
(1.07x) |
| LoRA cost per DiT block (6 linears) | 20.2 -> 6.6 ms | 21.8 -> 7.7 ms
|

The same linears without LoRA stay within 1% of their previous times,
and the outputs differ from the previous ones by 1.5e-3, as on gfx1201.

---------

Co-authored-by: zhangbilang <2045966653@qq.com>

### [90566f5](https://github.com/ModelTC/LightX2V/commit/90566f5531c025f4e60b1df7fc71fda8dac9e3db)

- **作者**: 乌萨奇大帝
- **时间**: 2026-12-15T11:05:45Z
- **提交信息**: [Enflame] Reuse Qwen Image and Wan attention metadata on GCU (#1822)

## Motivation
Qwen Image builds joint sequence offsets on the CPU for each
non-parallel attention call. Wan also passes host offsets into the GCU
backend, where identical query and key offsets can be transferred twice.

## Changes
- Cache the Qwen Image conditioning index on GCU and reuse two recent
joint sequence offsets keyed by length and device for Enflame Flash
Attention.
- Initialize Wan offsets on the input GCU when all relevant attention
paths use Enflame Flash Attention. Keep the existing placement for mixed
backends.
- Convert supplied offsets to int32 on the query device in one operation
and reuse the result when Q and KV share the same tensor.

## Validation
- Python compilation of all four modules and git diff --check passed.
- Isolated CPU/meta checks covered cache hits and device changes, Wan
image/text lengths, and shared, distinct and missing offsets with a
stubbed Flash Attention 2 kernel.
- Pending GCU validation against main for output parity, host-to-device
copy counts and latency. No end-to-end speedup is claimed.

---------

Co-authored-by: zhangbilang <2045966653@qq.com>

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-16
**监控日期**: 2026-12-15
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35117
- **最后更新**: 2026-12-16T09:53:07Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 5
- **主要提交者**: Linoy Tsaban, Sylvan Liu, equilibrium

## AI分析总结

## huggingface/diffusers 近期提交分析

### 1. 主要更新类型
- **功能新增**：LoRA 训练增强（de-distillation adapter 支持）、Neuron/vLLM-Omni 部署方案、VAE 分块批量解码
- **API 弃用**：移除远程 VAE 编解码接口（`remote_decode`/`remote_encode`）
- **文档更新**：Neuron 部署指南、AnyFlow 文档链接修复、功能参数文档化
- 整体呈现"训练生态扩展 + 推理部署优化 + API 清理"的组合节奏。

### 2. 关键变更点与项目方向的关系
- **LoRA 训练扩展**：为 Ideogram 4.6 加入 `--training_adapter_path`，支持 de-distillation adapter，并对齐 ai-toolkit 默认配置与 README 示例。这延续了 Diffusers 不仅做推理、也持续完善轻量化训练（LoRA）工具链的方向，降低社区微调门槛。
- **部署链路深化**：Neuron + vLLO-Omni 文档贡献了 FLUX.2 Klein 在 AWS Neuron 上的 serving 路径，包括统一的 timestep helper（通过 `# Copied from` 在 Klein/inpaint/KV 管线间共享）。这反映出项目正积极对接硬件厂商（AWS、AMD）与推理框架生态。
- **性能优化**：MiniMax-H3-Image VAE 引入 `tile_decode_batch_size`，允许等尺寸 tile 批量过解码器，默认值 1 保证与原发布结果逐比特一致——典型的"可选加速、不破坏可复现性"设计。
- **API 收敛**：弃用 remote VAE 表明项目在清理实验性接口，聚焦核心管线，符合成熟库的演进逻辑。

### 3. 对项目的影响与潜在意义
- 训练侧：更多模型获得开箱即用的 LoRA 配方，增强社区活跃度与模型生态粘性。
- 推理侧：分块批量解码带来实际吞吐提升（尤其大图/高分辨率场景）；Neuron 文档为云部署用户提供官方参考路径，扩大企业采用面。
- 弃用 remote VAE 属破坏性变更（虽有过渡期），可能影响依赖该功能的下游代码，需关注迁移指南。
- 文档修复与示例对齐降低了新手上手成本，长期有利于贡献者生态。

### 4. 值得关注的技术点
- **逐比特一致性约束下的性能优化**：tile 批量解码默认行为不变，仅在用户显式开启时加速，是库级 API 设计的优秀范例。
- **`# Copied from` 机制的运用**：Klein 系列管线共享 timestep helper，体现 Diffusers 用代码复制同步来避免跨模型抽象过度的工程取舍。
- **AI 协作开发常态化**：多个提交标注 Claude 系列模型作为 Co-Authored-By，且经人类维护者（Sayak Paul、Steven Liu）审查合入，预示开源维护流程的新形态。
- **De-distillation adapter**：涉及 Ideogram 4.6 的去蒸馏训练技巧，对理解该模型的训练配方有参考价值。

### 5. 结合 README 背景的项目发展影响
README 表明 Diffusers 是 Apache 2.0 许可的 HuggingFace 官方扩散模型库。本批提交整体服务于三大主线：**拓宽模型覆盖**（Ideogram、MiniMax、FLUX.2 Klein 的持续接入）、**打通软硬协同**（AMD 批量解码、AWS Neuron serving）、**精简核心 API**（弃用远程 VAE）。这使 Diffusers 从单纯的"扩散模型推理/训练工具箱"向"覆盖训练—优化—多硬件部署全链路的基础设施"演进。短期内最显著的收益是文档与训练配方的完善，中长期则依赖部署生态（vLLM-Omni、Neuron）的实际采用率来兑现价值；同时 API 弃用提醒下游用户及时跟进迁移，以保持兼容性。

## 详细提交记录

### [0477ce9](https://github.com/huggingface/diffusers/commit/0477ce95f333da6b8e27c7f4df0a37ec615d310d)

- **作者**: Linoy Tsaban
- **时间**: 2026-12-15T20:54:33Z
- **提交信息**: [LoRA] Ideogram 4.6 training (#15560)

* [LoRA] Ideogram 4.6: add --training_adapter_path for de-distillation adapters

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* [LoRA] Ideogram 4.6: use ai-toolkit defaults with the training adapter in the README example

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [3c09378](https://github.com/huggingface/diffusers/commit/3c093786ccc9ec4edcd57e59abbb112b3ca8cd2f)

- **作者**: YiYi Xu
- **时间**: 2026-12-15T19:24:29Z
- **提交信息**: Deprecate remote VAE (`remote_decode` and `remote_encode`) (#15615)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [3e686b7](https://github.com/huggingface/diffusers/commit/3e686b7e02e974575b85e5b0511a98df2432e8ad)

- **作者**: equilibrium
- **时间**: 2026-12-15T18:33:39Z
- **提交信息**: [docs] Fix broken URLs in AnyFlow docs, examples and scripts (#15610)

### [a83cd62](https://github.com/huggingface/diffusers/commit/a83cd629b88fae29b533e7eb52909a3a669ae506)

- **作者**: Jingya HUANG
- **时间**: 2026-12-15T05:21:28Z
- **提交信息**: [docs] Serve Diffusers pipelines on Neuron with vLLM-Omni (#15249)

* poc: prepare FLUX.2 Klein for Neuron serving through Diffusers, vllm-omni

* doc: modify doc

* fix: flashinfer fix+doc update

* doc: describe serving Diffusers pipelines with vllm-omni-neuron

* flux2 klein: add _prepare_timestep to all Klein pipelines

Revert the prompt-embeds and VAE-latents workarounds (now handled in
vllm-omni-neuron) and keep only a tensor-only timestep helper, shared by
Klein, Klein inpaint and Klein KV via # Copied from.

* Update docs/source/en/optimization/neuron.md

Co-authored-by: Steven Liu <59462357+stevhliu@users.noreply.github.com>

* docs: apply review suggestions to the vLLM-Omni serving section

Co-authored-by: Steven Liu <59462357+stevhliu@users.noreply.github.com>

* flux2 klein: inline the timestep broadcast again

---------

Co-authored-by: Steven Liu <59462357+stevhliu@users.noreply.github.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [94af227](https://github.com/huggingface/diffusers/commit/94af227f2421bd8547ad8a3c52f33e1b170a078a)

- **作者**: Sylvan Liu
- **时间**: 2026-12-15T02:02:12Z
- **提交信息**: [MiniMax-H3-Image] VAE: optional batched tile decoding (#15392)

* MiniMax-H3-Image VAE: optional batched tile decoding

Add tile_decode_batch_size to enable_tiling so several equally sized tiles go through the
decoder in one forward. Default 1 keeps the released one-tile-at-a-time output bitwise.

Signed-off-by: Sylvan Liu <Sylvan.Liu@amd.com>

* Document tile_decode_batch_size on the MiniMax-H3-Image page

---------

Signed-off-by: Sylvan Liu <Sylvan.Liu@amd.com>
Co-authored-by: Sylvan Liu <syliu@cse-ai-12.amd.com>
Co-authored-by: YiYi Xu <yixu310@gmail.com>

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-16
**监控日期**: 2026-12-15
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39901
- **最后更新**: 2026-12-16T08:49:36Z

## 提交统计

- **昨日提交总数**: 81
- **提交者数量**: 42
- **主要提交者**: Neil Gollapudi, Lianmin Zheng, shun8686

## AI分析总结

# SGLang 昨日提交分析（共 81 条）

## 1. 主要更新类型分布
- **性能优化（约 15 条）**：投机采样（dspark/dflash/DSV4）内核融合、MoE 优化、NPU 算子加速、Mamba2 内核预编译等，占比最高。
- **Bug 修复（约 25 条）**：覆盖引擎、调度器、分词器、分布式 PD 部署、NPU 兼容、VLM、diffusion、Torch 版本兼容等核心模块。
- **功能新增（约 16 条）**：分布式 KV 共享、FP4 KV 缓存、视频生成、权重重载工厂、Router 自适应调度、采样水印等。
- **文档/Cookbook（约 13 条）**：DeepSeek-V4.1、CPU/Intel/AMD 配置、社区部署笔记。
- **CI 与测试（约 22 条）**：权限管理、Docker 发布、缓存治理、构造器规范、覆盖率补充。

## 2. 关键变更点及与项目方向的关系
- **投机采样持续深化**：dspark draft block 校验修复、早验证注意力元数据融合、采样水印支持、Simulator 支持 DFLASH 与两阶段 draft，直接服务于低延迟推理核心目标。
- **多硬件生态扩展**：AMD（gfx950 MXFP4、W4A16 融合）、Intel XPU、NPU/Ascend（MLA/DSA token sharding、CANN 加速、DeepSeek-V4.1 radix cache）、NVIDIA GB300/H200，体现跨平台战略。
- **分布式部署健壮性**：分散式 PD 对端元数据校验、KV 校验和覆盖 DSA 尾部描述符，提升数据一致性；SupernodeLinker 的 L1/L3 KV 共享后端使超节点共享进度达 5/9。
- **扩散与多模态**：HunyuanVideo-1.5 文生视频/图生视频支持、FP4 KV 缓存、无 CPU sgl-kernel 回退修复，从 LLM 推理向多模态生成扩张。
- **安全与健壮性**：health-check 前缀 rid 双入口拒绝、`--trust-request-chat-template` 全路由生效、进程组隔离修复。

## 3. 对项目的影响与潜在意义
投机采样、MoE 与 NPU 优化持续压低端到端延迟；权重 offloader 公共工厂与 post-load hook 为大模型外存加载提供可扩展接口；PD 一致性修复与超节点 KV 共享推进大规模分布式成熟度；CI 权限细化、Docker 分仓发布与测试规范化提升协作与发布可靠性；多处安全修复降低多租户风险。

## 4. 值得关注的技术点
- **采样水印 + 投机验证结合**（#56417），兼顾可追溯性与加速。
- **FP4 KV 缓存**（#55684）配合 prefill-only 拒绝测试（#58228），以更低显存提升吞吐。
- **Mamba2 prefill 内核预编译**（#51984）消除首请求延迟抖动。
- **Torch 2.15 兼容修复**（#57849）与 CUDA 13.4 双重告警（#57121），主动跟进上游迭代。
- **EmbeddingPool 槽位并发重用**（#56684）、mamba COW 状态清理（#50631）涉及底层并发正确性。
- **测试工程化**：禁止 `__new__` 绕过构造器、DFlash/DSpark 通过构造器构建草稿，提升回归价值。
- 内核注册/运行时分发/测试矩阵统一（#58085），长期降低维护成本。

## 5. 对项目发展的整体影响
SGLang 正处于性能深水区与生态扩张并行的阶段：一方面通过投机采样内核融合、FP4 KV、自适应调度等压榨延迟，巩固性能标签；另一方面以 cookbook、跨硬件支持、扩散模型和 CI 治理扩大用户与贡献者基础。测试与重构的持续投入表明项目在快速迭代中注重工程质量，正从单一 LLM 推理引擎演进为覆盖多模态、多硬件、多部署形态的综合推理平台，为更大规模生产部署奠定基础。

## 详细提交记录

### [c9888b3](https://github.com/sgl-project/sglang/commit/c9888b33bb2b029325101106e22be981c0013cf9)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-15T23:58:57Z
- **提交信息**: [CI] permissions: Grant CI permissions to Jzz1943 (#58562)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [26be98e](https://github.com/sgl-project/sglang/commit/26be98e59faf7e300a5109d09b242732a3e79209)

- **作者**: em-dreyer
- **时间**: 2026-12-15T23:45:46Z
- **提交信息**: [Test] mem_cache: Stub checkpoint_manager in the PP stage-capacity test (#58557)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [48c36f1](https://github.com/sgl-project/sglang/commit/48c36f1078f898925a0d9c8bfa09f89bea8bee97)

- **作者**: Satoshi Kawasaki
- **时间**: 2026-12-15T23:22:43Z
- **提交信息**: [Feat] offloader: Add a public weight offloader factory and post-load hook (#43603)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [40fa100](https://github.com/sgl-project/sglang/commit/40fa10022ceab0c782dd59ce956b70551fbb5c1c)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-15T22:29:11Z
- **提交信息**: [CI] release: Grant statuses: read to the XPU PR tests in release-branch-cut (#58556)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f3b5548](https://github.com/sgl-project/sglang/commit/f3b5548998c1636618d459e4acf943dd5b4eb299)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-15T22:26:07Z
- **提交信息**: [CI] release: Remove the bot-bump-kernel-version-to-sglang workflow (#58554)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [43fbbef](https://github.com/sgl-project/sglang/commit/43fbbef18a4132e22c70b510ed432d9996271238)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-15T22:13:34Z
- **提交信息**: [CI] docker: Publish each image family to its own lmsysorg Docker Hub repo (#58302)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7b9d2d4](https://github.com/sgl-project/sglang/commit/7b9d2d4ee0090101088f9b5232ec83d8bdc5499a)

- **作者**: Mick
- **时间**: 2026-12-15T22:07:43Z
- **提交信息**: [Doc] cookbook: Add computer-use guidance and per-checkpoint sampling to DeepSeek-V4.1 (#58544)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c25473c](https://github.com/sgl-project/sglang/commit/c25473cf1a07de76ada533615809dfd252556b00)

- **作者**: MANOJ KUMAR YADAV
- **时间**: 2026-12-15T20:36:26Z
- **提交信息**: [CI] [NVIDIA] runners: Add native non-root GB300 execution (#55503)

Co-authored-by: Emmett Dreyer <emmett.dreyer@radixark.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b882a9c](https://github.com/sgl-project/sglang/commit/b882a9c8445cfa6c371bfe5f76b0d54447237e64)

- **作者**: Thomas Wang
- **时间**: 2026-12-15T19:36:37Z
- **提交信息**: [Fix] [AMD] dspark: Run the dspark draft block on the draft SWA verify kernel (#58364)

### [8685707](https://github.com/sgl-project/sglang/commit/86857079f1f764e1cd456bc8ecf1c869d387fec7)

- **作者**: Thomas Wang
- **时间**: 2026-12-15T19:33:51Z
- **提交信息**: [Feat] [AMD] ergo: Enable ergo mxfp4 checkpoint with tep on gfx950 (#58301)

### [a4bed58](https://github.com/sgl-project/sglang/commit/a4bed58e1d5525fb159738a132f2e059593c2d36)

- **作者**: Lianmin Zheng
- **时间**: 2026-12-15T19:24:08Z
- **提交信息**: [CI] permissions: Grant CI permissions to the Meta TLX kernel team (#58531)

### [7aa3c2d](https://github.com/sgl-project/sglang/commit/7aa3c2d6172447a818a4b1d23b9db3888baaa335)

- **作者**: Neil Gollapudi
- **时间**: 2026-12-15T17:39:16Z
- **提交信息**: [Feat] sampling: Support watermarks in sampled speculative verification (#56417)

Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>

### [58f2b2f](https://github.com/sgl-project/sglang/commit/58f2b2f7404036802a98d1760d7cf44fdc981d5b)

- **作者**: Mick
- **时间**: 2026-12-15T16:54:11Z
- **提交信息**: [Test] diffusion: Add residency planner tests and unpack the four-field layerwise tuning (#58166)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b414f8b](https://github.com/sgl-project/sglang/commit/b414f8b8adacbc6bd7d899291f859f79ce4c0e0f)

- **作者**: Mick
- **时间**: 2026-12-15T16:46:39Z
- **提交信息**: [Fix] diffusion: Count split checkpoint views once in layerwise mapped bytes (#58179)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c768541](https://github.com/sgl-project/sglang/commit/c768541c5ee6416d2b78910661538c9c92ba4693)

- **作者**: Shuwen Wang
- **时间**: 2026-12-15T15:39:24Z
- **提交信息**: [Fix] engine: Respect CUDA_DEVICE_MAX_CONNECTIONS at launch (#58257)

### [5cd87a1](https://github.com/sgl-project/sglang/commit/5cd87a12cb71d413754905c440c560dcaa811499)

- **作者**: shun8686
- **时间**: 2026-12-15T13:42:59Z
- **提交信息**: [Test] [NPU] HiCache: add GLM-5.3 1P1D 16P DCP dummy case (#58444)

### [4951dbb](https://github.com/sgl-project/sglang/commit/4951dbb8501185ec559688835269e2249bc82265)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-15T12:58:55Z
- **提交信息**: [Refactor] kernels: Consolidate registration, runtime dispatch and test matrices (#58085)

### [2d67cfa](https://github.com/sgl-project/sglang/commit/2d67cfaf9cd615e2101ae2266d73290d9b549c07)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-15T12:57:14Z
- **提交信息**: [Refactor] env: Share lazy readers and device diagnostics (#58086)

### [79da21d](https://github.com/sgl-project/sglang/commit/79da21d7a67308e4b59b0821f6dee61ca393f0e2)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-15T12:34:39Z
- **提交信息**: [Doc] cookbook: Add the Amazon Ergo agentic long-context section and refresh SemiAnalysis AgentX launches (#58439)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [43221f0](https://github.com/sgl-project/sglang/commit/43221f0f253da4db955b31c03291d08dbd4074d5)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-15T12:02:27Z
- **提交信息**: [Test] scheduler: Build the components Scheduler stub tests exercise and drop the DFlash use_hc default (#58258)

### [20c2570](https://github.com/sgl-project/sglang/commit/20c2570b260920fdace0240f6b3ff737635c6537)

- **作者**: caihuali95
- **时间**: 2026-12-15T11:15:48Z
- **提交信息**: [Fix] openai: Apply --trust-request-chat-template on every route that renders a chat template (#58285)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Anay Dongre <56868253+MrAnayDongre@users.noreply.github.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [a6f7a0e](https://github.com/sgl-project/sglang/commit/a6f7a0e01bcab31fd53e06b9255ee7ec0b74661e)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-15T11:12:30Z
- **提交信息**: [Refactor] lora: Name the LoRA capacity flags after host and device memory (#58025)

### [525bcaa](https://github.com/sgl-project/sglang/commit/525bcaafb357623c3885b936906e231c780bf086)

- **作者**: Junlin Wu
- **时间**: 2026-12-15T11:09:59Z
- **提交信息**: [Fix] [NPU] qwen3.5: :bug: Support ModelSlim mixed gate/up precision (#44364)

### [a9c1efc](https://github.com/sgl-project/sglang/commit/a9c1efc2fded6c7f9173850792f22b3613173630)

- **作者**: shun8686
- **时间**: 2026-12-15T10:29:52Z
- **提交信息**: [Test] [NPU] qwen3.6-27b: update GPQA sampling config and accuracy baseline (#58277)

### [bad1dc8](https://github.com/sgl-project/sglang/commit/bad1dc8b9e8558860f7eb3f1d9385c66593cc593)

- **作者**: Shuwen Wang
- **时间**: 2026-12-15T10:05:07Z
- **提交信息**: [Fix] mamba: Clear a state slot kept across a rematch that loses its COW source (#50631)

### [d483a8b](https://github.com/sgl-project/sglang/commit/d483a8bf55370f01bd06c6563766e4e27996252c)

- **作者**: Richard Wang
- **时间**: 2026-12-15T09:54:09Z
- **提交信息**: [Doc] cookbook: Fix DiffusionGemma JSX tables and frontmatter (#58254)

### [07d226e](https://github.com/sgl-project/sglang/commit/07d226ef45ff779b1c5e18037586d25bfb21c148)

- **作者**: Richard Wang
- **时间**: 2026-12-15T09:46:06Z
- **提交信息**: [Doc] cookbook: Update Clef install and Docker image to released builds (#58252)

### [cb2d3a4](https://github.com/sgl-project/sglang/commit/cb2d3a4be5aa58d599495be943359acd1d437ee8)

- **作者**: Richard Wang
- **时间**: 2026-12-15T09:41:33Z
- **提交信息**: [Doc] cookbook: Clean up Zaya1.5 Docker image and placeholder config (#58251)

### [dc33bec](https://github.com/sgl-project/sglang/commit/dc33bec1689e79e1091f6cdef55531714840389b)

- **作者**: Shangming Cai
- **时间**: 2026-12-15T09:19:57Z
- **提交信息**: [Fix] tokenizer_manager: Refuse client rids that carry the health-check prefix (#58159)

### [afeee9c](https://github.com/sgl-project/sglang/commit/afeee9ccff47862cb225b7388affe8c798d470ba)

- **作者**: Kevin Mi
- **时间**: 2026-12-15T09:00:52Z
- **提交信息**: [Perf] [AMD] dflash: Fuse the Domino corrector rollout launches (#56218)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [c70f3ca](https://github.com/sgl-project/sglang/commit/c70f3ca4ecb0ee8d21a689930158137ddc938deb)

- **作者**: Vignesh Sethuraman
- **时间**: 2026-12-15T08:49:08Z
- **提交信息**: [Fix] [AMD] inkling2: Allow --dp-size replicas and reject attention data parallelism (#54503)

Co-authored-by: Kevin Mi <mikevin920@yahoo.com>

### [5c6040a](https://github.com/sgl-project/sglang/commit/5c6040a11a2f2c8698cf5fc1bf0eacb57fc7b3a7)

- **作者**: em-dreyer
- **时间**: 2026-12-15T08:39:29Z
- **提交信息**: [Fix] ci: Keep uv cache prune from deleting other runners' install caches (#58119)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [ea20e49](https://github.com/sgl-project/sglang/commit/ea20e49577b9e4b9e2990553bb8dcd9e7ef54c89)

- **作者**: Weiliang Liu
- **时间**: 2026-12-15T07:56:06Z
- **提交信息**: [Perf] dsv4: Fuse early-verify and draft-block attention metadata refresh (#56495)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [15e7c1d](https://github.com/sgl-project/sglang/commit/15e7c1d91c6db3777dcc0efb747b2a0c056a020a)

- **作者**: Vignesh Sethuraman
- **时间**: 2026-12-15T07:55:23Z
- **提交信息**: [Fix] [AMD] jit: Define the launch config shim for ROCm < 7 (#54491)

### [f78d9ce](https://github.com/sgl-project/sglang/commit/f78d9ce1234db4a5f7bc89f7f51125443408697a)

- **作者**: Weiwei
- **时间**: 2026-12-15T06:36:06Z
- **提交信息**: [Feat] [Intel] quantization: Support AutoRound MXFP exports and loader for XPU (#35441)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [76c5d7f](https://github.com/sgl-project/sglang/commit/76c5d7f84dae886e348296b60cdd4c2830cb6e91)

- **作者**: team-ai-agent
- **时间**: 2026-12-15T06:26:26Z
- **提交信息**: [Doc] [Intel] cookbook: Add Intel Arc B-Series (BMG) configs for DaisyRose-27B and Ming-Image (#56781)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [27a61d2](https://github.com/sgl-project/sglang/commit/27a61d2d7bde573599ec8ab0ea597a271320019d)

- **作者**: Zhangheng
- **时间**: 2026-12-15T06:26:08Z
- **提交信息**: [Fix] simulator: Serialize kernel L2 load-back, add 2-phase draft steps, and support DFLASH (#58260)

### [c5cc19c](https://github.com/sgl-project/sglang/commit/c5cc19c6105bb1e734fede5147dda7786a40c878)

- **作者**: zijiexia
- **时间**: 2026-12-15T06:25:26Z
- **提交信息**: [Feat] cookbook: Add community notes under the deployment command (#57393)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9e76e80](https://github.com/sgl-project/sglang/commit/9e76e8051dfa9a7f32ba09ceecbc47546a11af54)

- **作者**: Shangming Cai
- **时间**: 2026-12-15T06:24:25Z
- **提交信息**: [Fix] sglang-server: Refuse client rids that carry the health-check prefix (#58184)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [b88b3e7](https://github.com/sgl-project/sglang/commit/b88b3e77c8521647c7a766d3b611cee1e34a4751)

- **作者**: DeepSleep
- **时间**: 2026-12-15T06:10:11Z
- **提交信息**: [Feat] [NPU] dcp: Switch MLA and DSA to token sharding (#49271)

### [5c83724](https://github.com/sgl-project/sglang/commit/5c83724d04c7a92c57792d90ddf32f3ba912cd9d)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-15T05:54:21Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches (Qwen3.8 GB300 Dynamo, DSV4.1 B200/GB200 Dynamo, Muse Spark GB300 retune) (#58241)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [586b8d5](https://github.com/sgl-project/sglang/commit/586b8d5af5ba454b04e74412be552729b67dfe2d)

- **作者**: Shangming Cai
- **时间**: 2026-12-15T05:52:50Z
- **提交信息**: [Chore] CODEOWNERS: Add Shunkangz to mem_cache (#58307)

### [eceace8](https://github.com/sgl-project/sglang/commit/eceace84caef3e4617f4fe0413d2341c2574aa47)

- **作者**: Weiliang Liu
- **时间**: 2026-12-15T05:31:52Z
- **提交信息**: [Fix] QSA: Use a routed KV pool in the SM90 FA3 paged decode tests (#58303)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [9372339](https://github.com/sgl-project/sglang/commit/937233929aff0759384ed0788a3368e9c8102860)

- **作者**: Jensen
- **时间**: 2026-12-15T05:22:33Z
- **提交信息**: [Feat] [NPU] disaggregation: Enable decode radix cache for DeepSeek-V4.1 (#57049)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [f24a838](https://github.com/sgl-project/sglang/commit/f24a838b2bf2e19881f661ebd59ba5c2a6fe9cf2)

- **作者**: Simon Yu
- **时间**: 2026-12-15T05:22:29Z
- **提交信息**: [Perf] [NVIDIA] moe: Add H200 BF16 Triton MoE configs for Beam-1.0-501B (E=256, N=320) (#56934)

Co-authored-by: simonucl <simonucl@users.noreply.github.com>
Co-authored-by: Zhuofeng-Li <89558990+Zhuofeng-Li@users.noreply.github.com>
Co-authored-by: uchilok <uchilok@meituan.com>

### [0e39d0b](https://github.com/sgl-project/sglang/commit/0e39d0b1d4b63a61743ee25450fbfb005c91c761)

- **作者**: team-ai-agent
- **时间**: 2026-12-15T05:17:44Z
- **提交信息**: [Doc] [Intel] cookbook: Add Intel Arc B-Series (BMG) configs for FLUX, HiDream-O1, Krea2, and LongCat-Image (#56780)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [bb9de49](https://github.com/sgl-project/sglang/commit/bb9de4995947646428e6bab7df5471e5b567b54f)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-15T05:01:14Z
- **提交信息**: [Perf] [AMD] quark: Reduce the W4A16 MoE top-k combine in one triton_kernels kernel (#56025)

Co-authored-by: YC Yen-Ching Tseng <yctseng@amd.com>
Co-authored-by: kk <43161300+kkHuang-amd@users.noreply.github.com>

### [9342329](https://github.com/sgl-project/sglang/commit/934232988badaa38f814397c2a6d0cdda700b149)

- **作者**: em-dreyer
- **时间**: 2026-12-15T04:57:16Z
- **提交信息**: [CI] diffusion: Skip test_layout's runtime cases when diffusers is missing (#57850)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d9f0c00](https://github.com/sgl-project/sglang/commit/d9f0c00121c05a8c5cf04fa354e5ab0fc02db6a9)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-15T04:54:11Z
- **提交信息**: [Fix] distributed: Keep custom process groups from splitting off a device-bound default group (#58265)

### [e29f3e6](https://github.com/sgl-project/sglang/commit/e29f3e61d09731f1aa07ea1b6416642e21f23afa)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-15T04:51:39Z
- **提交信息**: [Perf] [AMD] minimax: Keep custom all-reduce on for the M3.1 Quark export on gfx942 (#56400)

Co-authored-by: kk <43161300+kkHuang-amd@users.noreply.github.com>

### [6dd48fb](https://github.com/sgl-project/sglang/commit/6dd48fb054f02cd06f7e50ba8a4773e449f134e9)

- **作者**: Mick
- **时间**: 2026-12-15T04:35:01Z
- **提交信息**: [Fix] diffusion: Create runtime LoRA adapter parameters without requires_grad (#58167)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b5f5672](https://github.com/sgl-project/sglang/commit/b5f56722604e540af5b185711627eefa6f0c4c36)

- **作者**: Franklin
- **时间**: 2026-12-15T04:28:55Z
- **提交信息**: [Fix] model-loader: Exclude SID trie metadata from model weights (#57352)

### [4cd4e03](https://github.com/sgl-project/sglang/commit/4cd4e036cc77b01f64604edb4ce6317eb380ed72)

- **作者**: swh
- **时间**: 2026-12-15T04:28:47Z
- **提交信息**: [Refactor] multimodal_gen: Move Wan T2V and Wan2.2 TI2V onto the shared request-size alignment (#51354)

### [4c7f0dc](https://github.com/sgl-project/sglang/commit/4c7f0dc775390d7ca6c8f2cb78f7856154426235)

- **作者**: Zhangheng
- **时间**: 2026-12-15T04:14:47Z
- **提交信息**: [Feat] router: Add adaptive TTFT-aware load_based scheduling with L3 telemetry (#56952)

### [8f7faaf](https://github.com/sgl-project/sglang/commit/8f7faaf1471732900c7be3941ffcc8dedcb5610e)

- **作者**: torpedo_leaf
- **时间**: 2026-12-15T03:58:32Z
- **提交信息**: [Fix] encoder: Fix premature EmbeddingPool slot reuse under concurrent requests (#56684)

Co-authored-by: Gemini 4 Neon (High) <google@noreply.invalid>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [0080846](https://github.com/sgl-project/sglang/commit/008084669641806110a8f5312a7118b2dbb0b630)

- **作者**: Lee Nau
- **时间**: 2026-12-15T03:49:12Z
- **提交信息**: [Fix] ci: Give each FlashInfer version its own stable source directory (#57726)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f5c9a3e](https://github.com/sgl-project/sglang/commit/f5c9a3ed52daf27236e9732e4d0f59e12e2eacf7)

- **作者**: Richard Wang
- **时间**: 2026-12-15T03:32:44Z
- **提交信息**: [Doc] cookbook: Clean up Nemotron 3.5 Decision cookbook (#58250)

### [933ebc8](https://github.com/sgl-project/sglang/commit/933ebc8e5a1a81b756bde50531dfae2e02af692d)

- **作者**: shun8686
- **时间**: 2026-12-15T03:27:38Z
- **提交信息**: [Test] [NPU] HiCache: add Mooncake L2/L3 hit-rate cases (#58246)

### [8e9a3b5](https://github.com/sgl-project/sglang/commit/8e9a3b5a0b1928d2745c0687ce384c3b0834e6a6)

- **作者**: Weiliang Liu
- **时间**: 2026-12-15T03:12:22Z
- **提交信息**: [Perf] dspark: Resolve draft sampling parameters by slot in one Triton launch (#56517)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d0a6574](https://github.com/sgl-project/sglang/commit/d0a6574550a9c85ae6e0a0f25a9b74072292c6a0)

- **作者**: aplus
- **时间**: 2026-12-15T03:06:51Z
- **提交信息**: [Fix] VLM: Retry Qwen-VL video decode and resize on CPU after GPU OOM (#54445)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f300978](https://github.com/sgl-project/sglang/commit/f300978e81ddb9b0830f235b705d5520378e8c11)

- **作者**: Mick
- **时间**: 2026-12-15T03:05:29Z
- **提交信息**: [Fix] diffusion: Log DMD timesteps before copying them to the device (#58164)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [da593fd](https://github.com/sgl-project/sglang/commit/da593fd70a89e9b2fa85f282cfbce690800f1280)

- **作者**: AndyLi429
- **时间**: 2026-12-15T03:03:22Z
- **提交信息**: [Perf] [NPU] deepseek-v4.1: Use CANN MhcPost on non-arch35 NPUs (#53273)

Co-authored-by: AndyLi429 <AndyLi429@noreply.gitcode.com>

### [b47f830](https://github.com/sgl-project/sglang/commit/b47f830814eda942b701cd88ae6d5cc4596459f1)

- **作者**: Jiajun Li
- **时间**: 2026-12-15T03:01:46Z
- **提交信息**: [Fix] disaggregation: Refuse a PD peer with another metadata buffer layout (#51742)

Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [8225506](https://github.com/sgl-project/sglang/commit/8225506aae557d0f1394b203e0061339607b8eed)

- **作者**: Zhangheng
- **时间**: 2026-12-15T02:48:46Z
- **提交信息**: [Feat] super_node_sharing: add SupernodeLinker peer L1/L3 KV sharing backend (5/N) (#56963)

Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>
Co-authored-by: Zheng Duan <200704041+zhengd-nv@users.noreply.github.com>

### [65f0306](https://github.com/sgl-project/sglang/commit/65f0306ea0aee4382b8ece7f0a3359f093bd0008)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-15T02:47:41Z
- **提交信息**: [Test] spec: Build DFlash and DSpark test drafts through their constructors and drop the Muse MoE tile pin (#58165)

### [7fb74a8](https://github.com/sgl-project/sglang/commit/7fb74a8d47a4dfcfbc685970d11a7f4efd029944)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-15T02:43:06Z
- **提交信息**: [Test] scheduler: Drop Scheduler.__new__ stub tests that guard nothing uncovered (#58218)

### [1a2e9b5](https://github.com/sgl-project/sglang/commit/1a2e9b562a296acb40043b8d719995057cc27f50)

- **作者**: team-ai-agent
- **时间**: 2026-12-15T02:34:43Z
- **提交信息**: [Doc] [CPU] cookbook: add Intel Xeon CPU recipes for GLM-4.5V/4.6V, DeepSeek-V3.1, Kimi-K2, and MiMo-V2-Flash (#56370)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [ec002fe](https://github.com/sgl-project/sglang/commit/ec002fe8efa38d482961da910f321dbca4e19d7e)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-15T02:28:59Z
- **提交信息**: [Test] server_args: Match the per-dtype FP4 prefill-only rejection after #55684 (#58228)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c03fd0a](https://github.com/sgl-project/sglang/commit/c03fd0a80eefda216c68e29de02314363ea58c99)

- **作者**: wutao
- **时间**: 2026-12-15T02:21:36Z
- **提交信息**: [Feat] [NPU] dsv4: Support prefill graph context limits (#51203)

### [3ba8316](https://github.com/sgl-project/sglang/commit/3ba83160c52bdb5d577663a45dca077111692340)

- **作者**: Cheng Wan
- **时间**: 2026-12-15T02:18:50Z
- **提交信息**: [Fix] disaggregation: Digest the state rows the PD transfer ships (#58162)

The PD KV checksum now digests the state rows the transfer ships: prefill
digests in `_send_kv`'s last send, decode builds its payloads through
`DecodePreallocQueue.state_transfer_payloads` for publish, refresh and
verify, and `KvChecksumComputer` reads each state entry at its own payload
(DSA tail descriptors at their live ring slots). Decode verifies
`[cache_protected_len, pre_alloc_fill_len(req))`.

Co-authored-by: feng397 <zhu77feng777@gmail.com>

### [654c320](https://github.com/sgl-project/sglang/commit/654c320071fe2f25eca2f865f442165f6a2fd928)

- **作者**: em-dreyer
- **时间**: 2026-12-15T02:15:43Z
- **提交信息**: [Fix] debug_utils: Keep the grafter group from splitting off the default group under Torch 2.15 (#57849)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4852556](https://github.com/sgl-project/sglang/commit/4852556f65cdb6575aa189a7310d4601d8fdb243)

- **作者**: XL
- **时间**: 2026-12-15T01:39:38Z
- **提交信息**: [Perf] nemotron_h: Precompile Mamba2 prefill kernels before serving (#51984)

Co-authored-by: adiggo <adiggo@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Lee Nau <lnau@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [ef958e8](https://github.com/sgl-project/sglang/commit/ef958e8576262bd4e337d54a816df0b9e8958f36)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-15T01:28:26Z
- **提交信息**: [Test] gemma4: Cover V head dimensions in text-only configs (#56412)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [27b19af](https://github.com/sgl-project/sglang/commit/27b19af58a6be06f44927b5b1fdecfee0a7afc84)

- **作者**: McZyWu
- **时间**: 2026-12-15T01:23:07Z
- **提交信息**: [Fix] [NPU] logits: Skip the fused attention TP logits cast on Ascend (#58038)

### [aed05b7](https://github.com/sgl-project/sglang/commit/aed05b7c5ab5879bd4d70f06b2b6f0273af50093)

- **作者**: Mick
- **时间**: 2026-12-15T01:17:38Z
- **提交信息**: [Feat] diffusion: support HunyuanVideo-1.5 text-to-video and image-to-video (#55177)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [01f789f](https://github.com/sgl-project/sglang/commit/01f789fa27977d06e160ffd78298027c0b3e66dd)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-15T01:17:09Z
- **提交信息**: [Fix] spec: Default DFlash use_hc so __init__-free test models load and forward (#58214)

### [5e2e1d2](https://github.com/sgl-project/sglang/commit/5e2e1d231799f431cea3f9d6b5f9083be2fb955b)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-15T01:16:57Z
- **提交信息**: [CI] lint: Stop tests from adding constructor bypasses through `__new__` (#58205)

### [5e7414f](https://github.com/sgl-project/sglang/commit/5e7414fd6b378afc31bcfd10c57ee51749020945)

- **作者**: Eddie A. Tsai
- **时间**: 2026-12-15T01:09:37Z
- **提交信息**: [Fix] diffusion: Fall back to native norm without CPU sgl-kernel ops (#54293)

### [e5f5cda](https://github.com/sgl-project/sglang/commit/e5f5cda9dac7d79fefd94aa52235e5cf2a61287e)

- **作者**: em-dreyer
- **时间**: 2026-12-15T00:29:37Z
- **提交信息**: [Doc] install: Warn, in the install docs and at startup, when torch is not the CUDA 13.4 build (#57121)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a793c21](https://github.com/sgl-project/sglang/commit/a793c21eefe7319cbdcd3d06583987be02964274)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-15T00:29:17Z
- **提交信息**: [Feat] kv-cache: Add the fp4_e4m3_block16 KV cache for Qwen4 QSA (#55684)

### [ee97de2](https://github.com/sgl-project/sglang/commit/ee97de25a66b25092f973896398c4b884bdfd796)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-15T00:27:50Z
- **提交信息**: [Test] [AMD] muse-spark: Fix test_muse_moe_tile_bounds after #58147 reverted #52816 (#58153)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-16
**监控日期**: 2026-12-15
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1318
- **最后更新**: 2026-12-16T07:32:48Z

## 提交统计

- **昨日提交总数**: 17
- **提交者数量**: 2
- **主要提交者**: cflin27, DefTruth

## AI分析总结

# 昨日提交分析总结（vipshop/cache-dit）

## 1. 主要更新类型

- **功能新增**：Ascend 单 NPU 支持 FLUX.2-klein-4B 图像编辑、cache v2 逐块契约、review bot 优先级评分
- **Bug 修复**：torch.compile 下 v2 块计算可追溯性、Qwen-Image ControlNet 兼容、结构化 verdict 解析、GH_TOKEN 日志泄露
- **重构**：patch functors 迁移到模型规范化通道（normalization passes）
- **测试**：自动探测并发测试确定性化、新增 cache v2 CPU 测试工作流
- **文档**：v2 设计指南与架构图、开发者技能表、review bot 指南

## 2. 关键变更点与项目方向的关系

- **Ascend 硬件扩展**：将图像编辑能力从 GPU 推广到国产 NPU（Ray 单卡），契合项目"PyTorch 原生推理引擎"的多后端定位。
- **Cache v2 体系收敛**：通过规范化通道重构、逐块契约、torch.compile 兼容修复和设计文档，把 v2 缓存从分散的 patch 机制升级为统一、可编译、可测试的架构，直接强化 README 中的核心卖点——Cache 加速。
- **Review bot 成熟化**：约半数提交（8/17）打磨自动化代码评审机器人——安全加固（token 脱敏、路径泄露扫描）、结构化输出解析、优先级评分、技能预加载——这是项目工程质量基建的大幅投入。

## 3. 对项目的影响和潜在意义

- **性能与生态**：cache v2 稳定后可为 DiT 推理提供更可靠的加速；Qwen-Image ControlNet 修复保住了主流模型兼容性，避免 Diffusers 升级导致的功能回归。
- **硬件覆盖**：Ascend 支持降低国产算力使用门槛，对国内部署场景意义明显。
- **协作效率**：review bot 的安全与输出规范化减少了人工评审负担，同时防止敏感信息外泄，适合开源社区规模化贡献。

## 4. 值得关注的技术点

- **torch.compile 与缓存交互**：v2 块需在图编译下保持可追溯，这是动态缓存机制与静态图编译的经典难题。
- **GH_TOKEN 隐藏策略**：GitHub Actions 会打印 step 环境变量，改用 `persist-credentials` + 从 git config 解码 extraheader 的方案是较巧妙的实践。
- **结构化输出兼容**：`structured_output.data` 嵌套解析问题说明 bot 对不同模型返回格式的鲁棒性仍在打磨。
- **规范化通道设计**：用 normalization passes 替代分散的 patch functors，是面向可维护性的架构演进。

## 5. 对项目发展的整体影响

基于 README，cache-dit 的目标是提供集缓存、并行、量化、CPU offload 于一体的 DiT 推理引擎。昨日提交呈现**双轨并进**的态势：一条线通过 cache v2 的重构与修复夯实核心加速能力，使其在 torch.compile 等现代 PyTorch 特性下可靠工作；另一条线通过 Ascend 支持拓宽硬件版图。而大量 review bot 投入则表明项目正从功能驱动转向**工程基建与社区协作并重**的成熟阶段，为后续高频贡献和跨硬件扩展奠定基础。

## 详细提交记录

### [0050f87](https://github.com/vipshop/cache-dit/commit/0050f873df8a668c19b248af3162189fbfcf3417)

- **作者**: cflin27
- **时间**: 2026-12-15T16:43:01Z
- **提交信息**: feat(ascend): support FLUX.2-klein-4B image editing on single-NPU Ray (#1542)

* feat(serve): enable FLUX.2-klein-4B edits on single-NPU Ascend Ray

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs: clarify offline image inputs and checkpoint selection for Ascend edits

Signed-off-by: cflin27 <cflin27@gmail.com>

---------

Signed-off-by: cflin27 <cflin27@gmail.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>

### [afd4d29](https://github.com/vipshop/cache-dit/commit/afd4d2934be025b40501df9d77efd0ce6bd859a5)

- **作者**: DefTruth
- **时间**: 2026-12-15T12:22:21Z
- **提交信息**: fix(cache): keep v2 block compute traceable under torch.compile (#1548)

* fix(cache): keep v2 block compute traceable under torch.compile

* docs(skill): add cache v2 coverage and test matrix

* docs(skill): record Ulysses2 cache v2 compile validation

### [fcf1f4f](https://github.com/vipshop/cache-dit/commit/fcf1f4f39267412e304b9f6ecb6a2dd46b4caa52)

- **作者**: DefTruth
- **时间**: 2026-12-15T09:29:49Z
- **提交信息**: test(cache): make auto probe concurrency test deterministic (#1546)

### [1cb0412](https://github.com/vipshop/cache-dit/commit/1cb0412474d3dd331b744b313fafa0e14fc7e407)

- **作者**: DefTruth
- **时间**: 2026-12-15T08:55:54Z
- **提交信息**: refactor(cache): migrate patch functors to model normalization passes (#1544)

* refactor(cache): add model normalization passes and normalized v2 surface

* refactor(cache): finalize normalization pass migration

* ci: add cache v2 CPU test workflow

### [e00e291](https://github.com/vipshop/cache-dit/commit/e00e2913174665177f863c7320ecff189dcf756e)

- **作者**: cflin27
- **时间**: 2026-12-15T02:53:39Z
- **提交信息**: fix(cache): preserve Qwen-Image ControlNet on current Diffusers (#1530)

* fix(cache): preserve Qwen-Image ControlNet on current Diffusers

Signed-off-by: cflin27 <cflin27@gmail.com>

* fix(cache): preserve preinstalled ControlNet offload hooks

Signed-off-by: cflin27 <cflin27@gmail.com>

* test(cache): check ControlNet cache misses and offload hits

Signed-off-by: cflin27 <cflin27@gmail.com>

---------

Signed-off-by: cflin27 <cflin27@gmail.com>

### [edc170a](https://github.com/vipshop/cache-dit/commit/edc170a6e26af79858473bdf04710c972fce0710)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:48:19Z
- **提交信息**: docs(developer-guide): list the remaining cache-dit skills (#1539)

* docs(developer-guide): list the remaining cache-dit skills

Add the code-review, downstream-compat, profiler and build-release skills
to the Available Skills table so the developer guide matches the skills
shipped under .agents/skills.

* docs(developer-guide): add a cache-dit-code-review prompt example

### [8257ef8](https://github.com/vipshop/cache-dit/commit/8257ef8fb5c619734409de349581702f4da3821f)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:45:08Z
- **提交信息**: feat(review-bot): add the contribution thanks line to the review header (#1541)

The first line of every published review now reads
🤖[cache-dit-bot]: Thanks for your contribution! Here are the review comments for this PR.
The duplicate thanks sentence is removed from the body template, and the
header line is the anchor for the optional verdict line. Update prompt,
schema description, bot guide, skill references and the workspace mirror.

### [b230b00](https://github.com/vipshop/cache-dit/commit/b230b00922e5869bbe80186f3fe9b234629eb54c)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:34:26Z
- **提交信息**: fix(review-bot): stop exposing GH_TOKEN in workflow step env logs (#1540)

GitHub prints each run step's env map into the job log, so any step
level GH_TOKEN showed up as 'GH_TOKEN: ***'. Persist the token through
actions/checkout (persist-credentials: true with the PR_REVIEW_TOKEN
fallback) and have gate.sh/run-review.sh decode the extraheader from the
local git config and export GH_TOKEN inside the process when it is unset.
Step env blocks now carry only non-secret inputs; the token is still
never passed on argv or written to a remote.

### [298de94](https://github.com/vipshop/cache-dit/commit/298de94d429eda302eac51c3e5dbcdd44e01d69c)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:25:29Z
- **提交信息**: feat(review-bot): prefix review bodies with the cache-dit-bot header (#1538)

Every published review now starts with the literal first line
🦾[cache-dit-bot] followed by a blank line: 🤖[cache-dit-bot]:. The
verdict line for mergeable conclusions moves to the first content line
after that header. Update the prompt, schema description, bot guide and
the cache-dit-code-review skill references (plus the workspace mirror).

### [f041f44](https://github.com/vipshop/cache-dit/commit/f041f44190844ab6251da4e414fd8e2f6aae5db5)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:20:22Z
- **提交信息**: docs(review-bot): fall back to .agents/skills when a skill cannot load (#1537)

Point the prompt at the cache-dit checkout's .agents/skills/<name>/SKILL.md
(current checkout and CACHE_DIT_BASE_REPO) when the skill loader does
not expose a needed skill, and scope preloading to the skills relevant to
the current PR topic.

### [7845a57](https://github.com/vipshop/cache-dit/commit/7845a579aefd80c64f0d0fec64f9f8f9b465d8df)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:18:58Z
- **提交信息**: docs(review-bot): require preloading the related cache-dit skills (#1536)

Spell out all cache-dit-* skills and the paths that match them in the
unattended prompt, and require loading cache-dit-code-review plus every
matching skill before inspecting the diff or running validation.

### [a8456e7](https://github.com/vipshop/cache-dit/commit/a8456e78552ff90cd3234d12d72987376d9285cf)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:16:56Z
- **提交信息**: fix(review-bot): pass BOT_LOGIN to review steps and tighten checks (#1535)

Apply the third review round findings:

- Forward BOT_LOGIN (vars.PR_REVIEW_BOT_LOGIN) to the Run review and
  Finalize steps so a custom publishing identity is recognized when
  verifying published reviews and checking existing ones.
- Reap temporary review envs older than 3 days (-mtime +3) instead of
  recent ones; the sign was inverted.
- When the agent reports a different head SHA than the queued head,
  verify the live PR head: skip only if it actually moved, otherwise fail.
- Broaden the published review leak scan to ~/, /root, more mount roots,
  path-like env values and word-bounded SOURCE_ENV; record a leak hit in
  job-status instead of only warning.
- Report only the free disk space in preflight instead of df's path and
  mount columns.

### [7b7b59e](https://github.com/vipshop/cache-dit/commit/7b7b59eca352c903c1be1f23361b1b7ea73fd2e9)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:14:38Z
- **提交信息**: docs(cache): add per-block v2 design guide and architecture diagrams (#1534)

### [820a34f](https://github.com/vipshop/cache-dit/commit/820a34f0cfcaf3e00a53a900965cde29de935ce4)

- **作者**: DefTruth
- **时间**: 2026-12-15T02:08:50Z
- **提交信息**: feat(cache): add per-block v2 contracts for all patch functors (#1529)

* Add per-block cache v2 contracts for all patch functors

* Fix cache v2 mode inheritance and compatibility guards

### [4c20ff9](https://github.com/vipshop/cache-dit/commit/4c20ff9fa9e7a27c362c1543e1a9a4c9669e2dff)

- **作者**: DefTruth
- **时间**: 2026-12-15T01:58:01Z
- **提交信息**: fix(review-bot): harden runner scripts and redact public outputs (#1533)

Apply the two review passes on robustness and redaction:

- Clear previous job-status, agent-summary and tail files before a run and in
  preflight; finalize ignores artifacts whose head SHA differs from HEAD_SHA.
- Extend redact() to replace HOME, workspace, WORK, REVIEW_ROOT, REVIEW_WS,
  BASE_REPO, MIRROR_REPO, HF_MODELS paths and SOURCE_ENV names, and pipe
  job-status through it; keep job artifacts out of public output for stale
  heads.
- Wrap the untrusted instruction in a dynamically sized code fence, declare
  PR content untrusted, and forbid paths/env values in the public review body
  and agent summary.
- Separate GitHub API failures from empty results in the review lookup, PR
  head check and finalize, add retry to gate's PR query and base fetch, and
  handle null review bodies in jq dedupe queries; align the dedupe criterion
  on COMMENTED reviews with '## Validation'.
- Prune stale skill symlinks and never nest a link inside a real directory;
  sanitize model-provided verdict/SHA fields to one line; scan published
  review bodies for runner-local details and warn.
- Update docs: generic runner .env path, current variable mapping, permission
  guide, log retention wording, structured_output.data and head-moved skip
  contract.

### [59831ff](https://github.com/vipshop/cache-dit/commit/59831ff2b47ebb9015dcc53f2b2ee3a7fcf50de6)

- **作者**: DefTruth
- **时间**: 2026-12-15T01:46:09Z
- **提交信息**: feat(review-bot): rate every finding with a priority and a line location (#1532)

The published review listed findings as free-form bullets without a
priority. Adopt the Code-Review agent severity scale everywhere the bot
reports findings: 🔴 Severe / 🟡 Medium / 🟢 Suggestion, sorted in that
order. The Findings section now opens with a table carrying Priority and an
explicit path:line (or path:start-end) link to the reviewed head, and each
🔴/🟡 item is expanded below. The inline Code-Review agent and the
unattended prompt are updated to match.

### [a2db5c5](https://github.com/vipshop/cache-dit/commit/a2db5c50a178f56df33ea297c4422cdc4df419a7)

- **作者**: DefTruth
- **时间**: 2026-12-15T01:34:49Z
- **提交信息**: fix(review-bot): read the structured verdict wrapped under data (#1531)

codebuddy returns the schema object as structured_output.data, so the
parser read an empty verdict on every run: the review was published and
verified, yet the job failed and posted an incomplete notice for head
'unknown'. Unwrap data when the flat shape is absent, pass HEAD_SHA to the
finalize step, and skip the incomplete notice when a review for the queued
head already exists. Checked against the stored codebuddy.json logs of
PR #1512, #1523 and #1530.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-16
**监控日期**: 2026-12-15
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98936
- **最后更新**: 2026-12-16T09:46:21Z

## 提交统计

- **昨日提交总数**: 108
- **提交者数量**: 92
- **主要提交者**: Matthew Bonanni, Clinton Thomas, cui

## AI分析总结

# vLLM 昨日提交分析（共 108 条）

## 1. 主要更新类型分布

- **Bug 修复**：约 35%，集中在 ROCm 后端、Rust 前端、KV Offload、量化、调度器、PCP 分片等模块。
- **性能优化**：约 20%，涉及 AITER/MoE 内核、CUDA Graph、序列并行、KV 缓存等。
- **功能新增**：约 25%，涵盖新模型（Clipstral、Gemma 4、Qwen4Exp、MiMo-V2 等）、新后端与新特性（PCP、HiSparse、投机解码）。
- **重构**：约 7%，包括死代码清理、组件封装、辅助函数去重。
- **CI/构建/文档**：约 13%，涵盖 Torch ABI 迁移、CUTLASS 固定、pytest 配置与文档修正。

## 2. 关键变更点与项目方向

- **ROCm 生态深化**（约 18 条）：AITIER 内核迁移 torch stable ABI、RDNA4 支持、EPLB 集成与容错改进、Qwen3.8/DSv4.1 性能调优，直接扩大 AMD 硬件覆盖。
- **硬件与后端多元化**：CPU 注意力（MiMo-V2）、XPU 序列并行与 int4、Hygon DCU、CUTLASS 4.8.1 支持 SM107，延续跨平台目标。
- **量化技术深入**：MXFP4→FP8 MoE 重量化、NVFP4 KV Cache、MXFP6 MoE、UE8M0 激活缩放，低比特推理持续成为核心竞争力。
- **KV 缓存与分布式推理**：LMCacheMPConnector、HF3FS 指标、PCP/DCP 校验和、Mamba/GDN 状态卸载、NIXL 启用 PCP 预填充、Mooncake 请求模式 PCP，强化长上下文与大规模集群能力。
- **稀疏注意力与 HiSparse**：NVFP4 QSA KV 缓存、稀疏注意力 recipe、ShardQ 崩溃修复，显示稀疏推理路径持续投入。
- **投机解码**：Cohere DSpark 独立草稿、DeepSeek DSpark 继承目标量化配置。
- **Rust 前端成熟化**：默认改为 auto、tool_addition、agent_message、并发限制、流式错误处理、ZeroMQ 升级，正走向生产可用。
- **前端 API 健壮性**：Unicode logprob 偏移修复、null chat_template_kwargs 处理，提升 OpenAI 兼容稳定性。

## 3. 对项目的影响与潜在意义

- AMD 平台可用性与性能显著提升，增强异构硬件生态竞争力。
- 多后端修复降低用户迁移门槛，KV 传输与调度器健壮性修复（如 KV 加载失败时排空过期输出）为超长上下文与生产部署铺路。
- API 补齐使 vLLM 更贴近 OpenAI/Anthropic 兼容生态；死代码清理与 KVCacheManager 封装降低维护成本。
- 项目正从"功能扩张期"转向"生态深化与工程成熟期"。

## 4. 值得关注的技术点

- **批不变性**：FlashInfer GDN prefill 保持批不变性，重视训练-推理一致性。
- **MoE 性能**：H20 上 BF16 Triton 调优、专家 ID 查找去除 GPU 同步。
- **PP 重构**：广播组交由 GroupCoordinator 统一管理，架构更清晰。
- **稳定 ABI 迁移**：Octave ops 等向 libtorch stable ABI 迁移，预示扩展机制现代化。
- **安全加固**：OpenCV 视频解码进程隔离。
- **工程优化**：WekaFS 自动 checkpoint 预取、LRU 缓存命中优先、EPLB 异步故障上报。
- 大量提交出现 AI 代理共同署名，AI 辅助开发已深度融入仓库工作流。

## 5. 整体发展影响

vLLM 从**广度**（AMD/RDNA 硬件与新模型覆盖）、**深度**（稀疏注意力、MoE 调优、量化前沿）与**稳定性**（大量 bug 修复、CI 治理、安全加固）三条主线支撑"易、快、廉"愿景；Rust 前端与投机解码的投入表明项目在探索下一代推理架构，CI 规范化则保障高速迭代下的质量，为多模态与大规模集群推理打下基础。

## 详细提交记录

### [5ff9845](https://github.com/vllm-project/vllm/commit/5ff9845c4eaff1d8f68a63a4e0b58c0306099439)

- **作者**: Bugen Zhao
- **时间**: 2026-12-15T23:39:01Z
- **提交信息**: [Frontend] Default `VLLM_USE_RUST_FRONTEND` to `auto` (#72769)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1cc16e7](https://github.com/vllm-project/vllm/commit/1cc16e72b9496fdefc73995a57a11a1588d46e1f)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-15T23:22:00Z
- **提交信息**: [MRV2] Take main_stream from vLLM's current stream cache (#73039)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Nick Hill <nickhill123@gmail.com>

### [ffba606](https://github.com/vllm-project/vllm/commit/ffba606339d1afb03cc9e8c213ec88da8ba220eb)

- **作者**: karverma-amd
- **时间**: 2026-12-15T23:16:47Z
- **提交信息**: [ROCm][DSv4] MegaMoE: pick small/large/staged route from the DP-group max rows (#67584)

Signed-off-by: karverma_amdeng <Karan.Verma+amdeng@amd.com>
Co-authored-by: karverma_amdeng <Karan.Verma+amdeng@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1bcea51](https://github.com/vllm-project/vllm/commit/1bcea51762dc7a3198e8ade3dfe1ea001ef098d7)

- **作者**: Thang Nguyen
- **时间**: 2026-12-15T22:54:57Z
- **提交信息**: [CI] Route the Torch stable ABI audit to Kubernetes (#74435)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [115be4c](https://github.com/vllm-project/vllm/commit/115be4c479af91f193471ef8b68aeb2546f804ee)

- **作者**: Thang Nguyen
- **时间**: 2026-12-15T22:53:48Z
- **提交信息**: [1/6][-1G/11G CI test image][CI/Build][Docker] Drop unused CUDA static archives and .git from CUDA images (#69759)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [2af4a99](https://github.com/vllm-project/vllm/commit/2af4a99950f5a9b6b0ed35ef002da711a35364be)

- **作者**: afriedri-amd
- **时间**: 2026-12-15T22:51:20Z
- **提交信息**: [Bugfix][MM] Re-pin the Skywork-R1V PPL without the generation prompt (#74737)

Signed-off-by: Andy Friedrich <afriedri@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [243ad34](https://github.com/vllm-project/vllm/commit/243ad344ad2d58bfdf5e87178e60bdea4c669fb2)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-15T21:47:37Z
- **提交信息**: [HiSparse][Qwen4Exp] Support HiSparse with the NVFP4 QSA KV cache (#74707)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [345aeb1](https://github.com/vllm-project/vllm/commit/345aeb14afbd8dc969a8edfd22ad88a1243cc492)

- **作者**: Nick Hill
- **时间**: 2026-12-15T21:37:24Z
- **提交信息**: [CI][ROCm] Expect DSpark draft EPLB registration on ROCm (#74725)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4151f47](https://github.com/vllm-project/vllm/commit/4151f474b7badc864cccb1f3578f72610c1d98ed)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-15T20:39:39Z
- **提交信息**: [Core][KVConnector] Encapsulate KVCacheManager and KVCacheBlocks internals (#74533)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>

### [8df9f23](https://github.com/vllm-project/vllm/commit/8df9f239fd6905e84495d9609e17d1bd62df671c)

- **作者**: Chao-Ju Chen
- **时间**: 2026-12-15T20:22:10Z
- **提交信息**: [MM] Support mm_device_do_normalize for Llama 4 (#73302)

Signed-off-by: RickyChen / 陳昭儒 <ricky.chen@infinirc.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b1b6923](https://github.com/vllm-project/vllm/commit/b1b692399e3c7398fde8fe809651f54a03c67fef)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-15T19:59:54Z
- **提交信息**: [Recipe] Offer HiSparse on sparse-attention recipes, sized per GPU for the full context (#74702)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Misha Goin <mgoin64@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c533cbd](https://github.com/vllm-project/vllm/commit/c533cbd4284fbc019305dfd16d75b2e9541ddf1c)

- **作者**: Markus Hartikainen
- **时间**: 2026-12-15T19:55:41Z
- **提交信息**: [Recipe][ROCm] Qwen3.8-Flash-Next: prefill CUDA graphs to 16384 tokens on MI355X (#72942)

Signed-off-by: Markus Hartikainen <markus.hartikainen@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a19e556](https://github.com/vllm-project/vllm/commit/a19e5568d7664d12db7c393a47b2659092a61184)

- **作者**: Raya Elena Solano
- **时间**: 2026-12-15T19:52:00Z
- **提交信息**: [Bugfix] Accept port 0 in split_zmq_path with urllib3 < 2 (#72368)

Signed-off-by: Raya Elena Solano <raya.solano@mbinf.de>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [129b87a](https://github.com/vllm-project/vllm/commit/129b87aefe3afe61429de86021743fdd5b96ef5a)

- **作者**: Hyunjune Kim
- **时间**: 2026-12-15T19:50:55Z
- **提交信息**: [ROCm][Bugfix] Fix non-power-of-two sparse MLA split-K reduction (#61774)

Signed-off-by: Hyunjune Kim <junekim1013@gmail.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>
Co-authored-by: JartX <sagformas@epdcenter.es>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [081d02e](https://github.com/vllm-project/vllm/commit/081d02e604cb31bb13695e6d9ad274606b8445de)

- **作者**: Robert Esclapez
- **时间**: 2026-12-15T19:35:29Z
- **提交信息**: [ROCm] ROCM_RDNA_ATTN: full builds for a window covering max_model_len (#68395)

Signed-off-by: Robert Esclapez Garcia <robert.garcia@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>

### [ce21d7a](https://github.com/vllm-project/vllm/commit/ce21d7a1b7a13b650558eb072275adce1b81ae4f)

- **作者**: Raphaël Rialland
- **时间**: 2026-12-15T19:06:35Z
- **提交信息**: [Spec Decode][Watermarking] Allow watermarking with greedy drafts (#65961)

Signed-off-by: Raphael Rialland <raphael.rialland@mistral.ai>
Co-authored-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [52dc1da](https://github.com/vllm-project/vllm/commit/52dc1da31b29f798bdfc133099994f5a527cde38)

- **作者**: djramic
- **时间**: 2026-12-15T18:31:24Z
- **提交信息**: [CI][ROCm][DSv4.1] Fix flaky mono decode layers test on MI355 by widening the tie band (#74662)

Signed-off-by: Djordje Ramic <djoramic@amd.com>

### [585040b](https://github.com/vllm-project/vllm/commit/585040b5c97ea1484e398d033f86d4592a485452)

- **作者**: frida-andersson
- **时间**: 2026-12-15T18:29:45Z
- **提交信息**: [Bugfix][ROCm][DeepSeek-V4.1] Fix the QX8B scratch test on gfx942 (#74682)

Signed-off-by: Frida Andersson <fanderss@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [46f4f56](https://github.com/vllm-project/vllm/commit/46f4f564d6d886ddcffe68aba00a61536db998ba)

- **作者**: waizuichougou
- **时间**: 2026-12-15T18:17:21Z
- **提交信息**: [Bugfix][Frontend] Fix Unicode logprob offsets for echoed prompts (#70050)

Signed-off-by: waizuichougou <2082431897@qq.com>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [b9c425d](https://github.com/vllm-project/vllm/commit/b9c425d4a97616359b778d69c2427bb82d23b31f)

- **作者**: cjackal
- **时间**: 2026-12-15T17:56:50Z
- **提交信息**: [Bugfix][DSv3.2] Fix DCP ShardQ crash and keep models with shared indexer layers on the DCP path (#69465)

Signed-off-by: cjackal <44624812+cjackal@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [67dd4bc](https://github.com/vllm-project/vllm/commit/67dd4bca3d915d2362b1b74bac2d8b6f0cd7def1)

- **作者**: Ankit Raj
- **时间**: 2026-12-15T17:48:55Z
- **提交信息**: [Bugfix][HiSparse] Keep decode top-k rows across ShardQ's token-sharded call (#73601)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [909fab8](https://github.com/vllm-project/vllm/commit/909fab855d0ee8ff3c5068f1b0b90eb1d15edbb3)

- **作者**: lucas-santos-amd
- **时间**: 2026-12-15T17:37:42Z
- **提交信息**: [ROCm][Perf][MLA] Fold the decode RoPE + KV-cache write into the AITER fused decode query (#65717)

Signed-off-by: Lucas Santos <Lucas.Santos@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4aad601](https://github.com/vllm-project/vllm/commit/4aad601ea9879ae1b67fdcdb9e62f7a1d4db54d2)

- **作者**: Bugen Zhao
- **时间**: 2026-12-15T17:34:05Z
- **提交信息**: [Bugfix][Frontend] Treat null `chat_template_kwargs` as unset on every route (#74281)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [27304f4](https://github.com/vllm-project/vllm/commit/27304f45b5d424571210cbbc116c4a2a569d0430)

- **作者**: Hung Hoang (黄兴）
- **时间**: 2026-12-15T17:30:02Z
- **提交信息**: [Bugfix][Pooling] Apply --default-chat-template-kwargs to the Jina reranker instruction (#74008)

Signed-off-by: hungh <hungh@nvidia.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>

### [0f76e58](https://github.com/vllm-project/vllm/commit/0f76e58415bd1f1d6286033e398f9e0e75e3575a)

- **作者**: danielafrimi
- **时间**: 2026-12-15T17:26:41Z
- **提交信息**: [Bugfix][Nemotron Shortcut] Drop the prebuilt launchers' runtime bit checks (#74566)

Signed-off-by: Daniel Afrimi <dafrimi@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c66b3f8](https://github.com/vllm-project/vllm/commit/c66b3f8fa3d0cc9491e787913d408a0ec6806e50)

- **作者**: deavgprime
- **时间**: 2026-12-15T17:21:18Z
- **提交信息**: [Doc] Note that --api-key does not cover the SageMaker LoRA /adapters routes (#67557)

Signed-off-by: deavgprime <131144462+deavgprime@users.noreply.github.com>

### [b6d55ee](https://github.com/vllm-project/vllm/commit/b6d55ee1f4109d894c8546ce50803ec4a669a2a6)

- **作者**: eky-amd
- **时间**: 2026-12-15T17:08:05Z
- **提交信息**: [ROCm][Perf][Attention] AITER gluon attention backend for Qwen3.8-27B (#65248)

Signed-off-by: Ethan Ky <ethan.ky@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [c5e0ae8](https://github.com/vllm-project/vllm/commit/c5e0ae883657bf60ef160c7bbd2f49a244a0fb51)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-15T16:49:11Z
- **提交信息**: [Model] Add Clipstral (#74062)

Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [99ba8f3](https://github.com/vllm-project/vllm/commit/99ba8f3a028da4730e76cb61a23c4f2214e959b6)

- **作者**: fangyuchu
- **时间**: 2026-12-15T16:28:09Z
- **提交信息**: [Refactor][EEP] Make weight transfer and standby group setup overridable (#72455)

Signed-off-by: TianZhuo <2770730562@qq.com>
Signed-off-by: fangyuchu <fangyuchu@qq.com>
Co-authored-by: tianzhuo <2770730562@qq.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8aab05c](https://github.com/vllm-project/vllm/commit/8aab05cd501bf0d8af76a4bea18b296ff40ac1cd)

- **作者**: Taneem Ibrahim
- **时间**: 2026-12-15T16:27:29Z
- **提交信息**: [Frontend] Support up to 100 choices on Liquid d1 (#72180)

Signed-off-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>
Co-authored-by: simon-veitner-redhat <sveitner@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2efa473](https://github.com/vllm-project/vllm/commit/2efa4738f9b5321d0e24163f42a13729288af854)

- **作者**: liranschour
- **时间**: 2026-12-15T16:08:12Z
- **提交信息**: [KV Offload] Expose ucx_backend_params on the P2P secondary tier (#72425)

Signed-off-by: Liran Schour <lirans@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ba1a4f2](https://github.com/vllm-project/vllm/commit/ba1a4f28d5e46f10b253fa0ab5e3c7db346d90e5)

- **作者**: Chao Xu
- **时间**: 2026-12-15T15:36:27Z
- **提交信息**: [ROCm][Perf][DSv4.1] Mono: TP4/TP8 decode seam mailbox, fused LM-head tail and step glue (#71505)

### [924b128](https://github.com/vllm-project/vllm/commit/924b1288dc9a403da8797946a830fb8fd48a61af)

- **作者**: Wentao Ye
- **时间**: 2026-12-15T15:34:55Z
- **提交信息**: [Refactor] Remove multiple dead code in models (#74297)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fbf5958](https://github.com/vllm-project/vllm/commit/fbf5958403c9360c55bd0d4b6f656e310d990cb6)

- **作者**: Tianyu Guo
- **时间**: 2026-12-15T15:26:04Z
- **提交信息**: [Bugfix][Scheduler] Release new encoder cache refs on zero-token running steps (#72409)

Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [c6e7010](https://github.com/vllm-project/vllm/commit/c6e7010faa66dea9f74b923363300745d0617fea)

- **作者**: keneoneth
- **时间**: 2026-12-15T15:20:50Z
- **提交信息**: [ROCm] Enable safe AITER MoE dispatch for Qwen3.6 on gfx12 (#52869)

Signed-off-by: keneoneth <keneoneth18@gmail.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [ec25119](https://github.com/vllm-project/vllm/commit/ec251199b54aedc11ba0b01a962efca33b673966)

- **作者**: Mike-AI-Agent
- **时间**: 2026-12-15T15:11:31Z
- **提交信息**: [Bugfix][EC] Validate ec_cpu_bytes before creating the EC region (#71549)

Signed-off-by: Alex_CHEN_AI <asyj4sFCaC6ZNv0B.Alex_CHEN_AI@noreply.gitcode.com>
Co-authored-by: Alex_CHEN_AI <asyj4sFCaC6ZNv0B.Alex_CHEN_AI@noreply.gitcode.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5ca6a50](https://github.com/vllm-project/vllm/commit/5ca6a505a5ffad222f6da26bd91c1f9b7ce022d8)

- **作者**: Tony Lin
- **时间**: 2026-12-15T15:06:23Z
- **提交信息**: [Test][LoRA] Fix OLMoE base-output expectations with EP disabled  (#74598)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [6dc4948](https://github.com/vllm-project/vllm/commit/6dc4948ac4424b4e31dc00eb5983c5a6ca09d263)

- **作者**: S.J. Lee
- **时间**: 2026-12-15T15:06:07Z
- **提交信息**: [Qwen4] Allow the NVFP4 KV cache for any Qwen4Exp architecture name (#74467)

Signed-off-by: lesj0610 <lesj0610@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [777b1d6](https://github.com/vllm-project/vllm/commit/777b1d65fea89aef5eb2f552cc2428f1737375a9)

- **作者**: alberto
- **时间**: 2026-12-15T14:55:04Z
- **提交信息**: [Core] Extract SparseSlidingWindowManager from DFlashSlidingWindowManager (#74292)

Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Signed-off-by: Alberto Perdomo <aperdomo@redhat.com>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Antigravity <noreply@google.com>

### [cd30695](https://github.com/vllm-project/vllm/commit/cd30695add40f14a5c31179aa5e45ad929fc8fd7)

- **作者**: Shanshan Shen
- **时间**: 2026-12-15T14:54:48Z
- **提交信息**: [ROCm][Perf][DSv4.1] Let the DSpark draft MoE layers join EPLB on ROCm (#74531)

Signed-off-by: shen-shanshan <467638484@qq.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0558379](https://github.com/vllm-project/vllm/commit/0558379cef559515f591e0fd4b74087c09b58ad2)

- **作者**: Christopher Swenor
- **时间**: 2026-12-15T14:13:59Z
- **提交信息**: [Bugfix][Qwen4Exp] Fit the QSA indexer prefill tile to shared memory (#74492)

Signed-off-by: Christopher Swenor <647451+cswenor@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Christopher Swenor <647451+cswenor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [5d3fba2](https://github.com/vllm-project/vllm/commit/5d3fba220851a9cf631242443b93de543bfe36a2)

- **作者**: Jee Jee Li
- **时间**: 2026-12-15T14:01:33Z
- **提交信息**: [Refactor] Deduplicate fused_eh_norm and sparse indexer helpers (#74574)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c0baa60](https://github.com/vllm-project/vllm/commit/c0baa60a1d83834f78f48697d86de013640f66d3)

- **作者**: Giuseppe Grossi
- **时间**: 2026-12-15T13:11:07Z
- **提交信息**: [ROCm][Kernel] Migrate Octave ops to libtorch stable and remove _C on ROCm (#70436)

Signed-off-by: Giuseppe Grossi <ggrossi@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Woosuk Kwon <woosuk@inferact.ai>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [8316ec4](https://github.com/vllm-project/vllm/commit/8316ec435c8c4e0e9647390abe484641f805fcb1)

- **作者**: andyluo7
- **时间**: 2026-12-15T13:10:57Z
- **提交信息**: [ROCm][Docker] Bump AMD_KERNELS_TAG to v20261214.02+a275fea (#74481)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Gemini <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1bdaf4a](https://github.com/vllm-project/vllm/commit/1bdaf4aa86f732386a68a4e2823ce9c70499cfd2)

- **作者**: Shuojie
- **时间**: 2026-12-15T12:35:37Z
- **提交信息**: [Bugfix][EPLB] Report async EPLB worker failures to fault tolerance instead of stalling (#66146)

Signed-off-by: Shuojie Wang <latioswang@gmail.com>
Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [ae46e74](https://github.com/vllm-project/vllm/commit/ae46e7451915c360ddbff5be1ebf97729d7af167)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-15T11:57:34Z
- **提交信息**: [Bugfix][MM] Drop the trailing generation prompt from the PPL tests (#73891)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [6997069](https://github.com/vllm-project/vllm/commit/6997069cefe459157c08d19c876fd0d8b14cfd4d)

- **作者**: Luciano Martins
- **时间**: 2026-12-15T11:55:10Z
- **提交信息**: [Perf][MoE] Add tuned Triton FusedMoE configs for Gemma 4 26B-A4B (E=128) (#60504)

Signed-off-by: Luciano Martins <lucianommartins@users.noreply.github.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Luciano Martins <lucianommartins@users.noreply.github.com>
Co-authored-by: Douglas Reid <21148125+douglas-reid@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [57a7473](https://github.com/vllm-project/vllm/commit/57a7473b8533ed95229309037ab4d1a80db45c84)

- **作者**: Sahithi Chigurupati
- **时间**: 2026-12-15T11:45:43Z
- **提交信息**: [Bugfix][Model] Stage SigLIP2 NaFlex cu_seqlens in pinned memory (#74548)

Signed-off-by: Sahithi Chigurupati <chigurupati.sahithi@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4e91ab8](https://github.com/vllm-project/vllm/commit/4e91ab8e1fcf1f4ce688e56bdb4534c0fa6f862d)

- **作者**: Calvin Chen
- **时间**: 2026-12-15T11:37:56Z
- **提交信息**: [Qwen4Exp] cleanup qwen_sparse_attention layer type (#72647)

Signed-off-by: calvin chen <calvinchen0327@gmail.com>

### [4e5493d](https://github.com/vllm-project/vllm/commit/4e5493d6657c467e0e0c9ee279137baef36da741)

- **作者**: Yicong Wang
- **时间**: 2026-12-15T11:33:11Z
- **提交信息**: [Feature][DSv4.1][NIXL] Enable PCP Prefill with NIXL P/D (#61746)

Signed-off-by: wangyicong <wangyicong@bytedance.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c4efd57](https://github.com/vllm-project/vllm/commit/c4efd5796fe1a53aaeb68ae966c2f1ed913cebb4)

- **作者**: zxr2333
- **时间**: 2026-12-15T11:32:05Z
- **提交信息**: [KV Connector][Mooncake] Support request-mode PCP on both P and D (#73066)

Signed-off-by: nwpu-zxr <978074293@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Qiu Chunshuo <chunshuoq@gmail.com>

### [689f9f7](https://github.com/vllm-project/vllm/commit/689f9f7b010dc6fa7d8c1a508c85cbba592c505a)

- **作者**: Jade Zheng
- **时间**: 2026-12-15T11:31:32Z
- **提交信息**: [Bugfix][PCP] Partition MRV2 memory profile by moe_gathers_tokens (#73357)

Signed-off-by: Zheng Shoujian <zheng.shoujian@outlook.com>
Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3f41f84](https://github.com/vllm-project/vllm/commit/3f41f84df0a52cf4ad0f07cfd868328f36158118)

- **作者**: Eric (Fengwei) Zhang
- **时间**: 2026-12-15T10:56:00Z
- **提交信息**: [Feature][Model Loader] Enable automatic checkpoint prefetch on WekaFS (#68105)

Signed-off-by: Super262 <fengweiz929@yahoo.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [897e8f2](https://github.com/vllm-project/vllm/commit/897e8f279110cce342c9d792ebb5824ed8fcf178)

- **作者**: Robert Esclapez
- **时间**: 2026-12-15T10:21:49Z
- **提交信息**: [ROCm][RDNA] ROCM_RDNA_ATTN: gfx1150..gfx1153 and RDNA4 tables, default on gfx115x (#67445)

Signed-off-by: Robert Esclapez Garcia <robert.garcia@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>

### [acb42e0](https://github.com/vllm-project/vllm/commit/acb42e0451af68897f44ec426867318fcaaa29f7)

- **作者**: Thien Tran
- **时间**: 2026-12-15T10:12:36Z
- **提交信息**: [Build] Bump vllm-flash-attn to b995998 (flash-attention#234, #230, #223) and fix the SM90 hd512 combine warmup (#74433)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c2ef45c](https://github.com/vllm-project/vllm/commit/c2ef45c8af2f025ca9f0f287eebc9f1445b72434)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-15T09:47:25Z
- **提交信息**: [Security] Isolate OpenCV video decode in a child process (#60612)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>

### [88fadd4](https://github.com/vllm-project/vllm/commit/88fadd431ee83eab06ac8854915b221bbcb10562)

- **作者**: S.J. Lee
- **时间**: 2026-12-15T09:44:22Z
- **提交信息**: [Kernel] Pick FlashInfer for GDN prefill on SM8.x (#63284)

Signed-off-by: lesj0610 <lesj0610@gmail.com>

### [5f0a1dd](https://github.com/vllm-project/vllm/commit/5f0a1dd04d9fcfaaf92803aed72a5d69939610c2)

- **作者**: Ylean
- **时间**: 2026-12-15T09:24:43Z
- **提交信息**: [Bugfix][Multimodal] Serve LRU cache hits before inserting misses (#73780)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [6dac147](https://github.com/vllm-project/vllm/commit/6dac147cd4b050acc60fba5fada96dc714e29caa)

- **作者**: Aaron Hao
- **时间**: 2026-12-15T09:17:37Z
- **提交信息**: [Bugfix][RL] Apply weight loader transforms to the incoming weight (#73934)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [5f7b3c4](https://github.com/vllm-project/vllm/commit/5f7b3c4f6110c5c0153b35e9f37316767eb62861)

- **作者**: Gyula Chinoradszki
- **时间**: 2026-12-15T09:12:21Z
- **提交信息**: [Fast Start][ROCm] Share AITER's compiled kernels through one store bundle (#70176)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Signed-off-by: Gyula Chinoradszki <gchinora@amd.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [858bd62](https://github.com/vllm-project/vllm/commit/858bd62adbedf1ce935fd0f4907163f210b67773)

- **作者**: Li, Jiang
- **时间**: 2026-12-15T08:52:16Z
- **提交信息**: [CPU][Attention] Support head_size_v != head_size in CPU_ATTN for MiMo-V2 (#73570)

Signed-off-by: jiang1.li <jiang1.li@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5a2636c](https://github.com/vllm-project/vllm/commit/5a2636cb759d274172859e6ac0aea96aac751843)

- **作者**: Li, Jiang
- **时间**: 2026-12-15T08:47:58Z
- **提交信息**: [CPU] Support Nemotron 3 Nano Omni (#74172)

Signed-off-by: jiang1.li <jiang1.li@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ac23a4f](https://github.com/vllm-project/vllm/commit/ac23a4f7570151c18881f5bad743615771ce6ead)

- **作者**: aoshen02
- **时间**: 2026-12-15T08:26:19Z
- **提交信息**: [Docs] Point batch invariance users to zero-mismatch-rl recipes (#66550)

Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [90d05d9](https://github.com/vllm-project/vllm/commit/90d05d961d478186935b9d8730362662a7fdb344)

- **作者**: Yizhou
- **时间**: 2026-12-15T08:17:58Z
- **提交信息**: [Bugfix][Quantization] Respect explicit quantization methods on Inkling2 checkpoints (#70799)

Signed-off-by: Yizhou Liu <liu_yizhou@outlook.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Kimi <noreply@moonshot.ai>

### [87ff4fa](https://github.com/vllm-project/vllm/commit/87ff4faf909039a734a191ce366f76d90754ae9d)

- **作者**: Clinton Thomas
- **时间**: 2026-12-15T08:16:43Z
- **提交信息**: Confine connector cache files to shared storage (#51448)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Lucas Bourtoule <35483370+dhalf@users.noreply.github.com>
Co-authored-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [9303640](https://github.com/vllm-project/vllm/commit/93036401f68afd7d95dbd012fc8b40773fbbb144)

- **作者**: Serge Panev
- **时间**: 2026-12-15T08:16:20Z
- **提交信息**: [Model][GLM-5.3] Load ModelOpt mixed-precision checkpoints into BF16 attention and vision (#66882)

Signed-off-by: Serge Panev <spanev@nvidia.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [126c8ed](https://github.com/vllm-project/vllm/commit/126c8ed7962cfab1f6fedbcfc5d5bc3103ca186b)

- **作者**: LostFox11
- **时间**: 2026-12-15T08:04:21Z
- **提交信息**: [PP][MRV2] Manage the PP broadcast group through GroupCoordinator (#72636)

Signed-off-by: LostFox11 <LostFox11@163.com>
Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [47d4570](https://github.com/vllm-project/vllm/commit/47d4570354e18c0fa9bd70234eed4ee2eca67a4c)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-15T07:58:39Z
- **提交信息**: [CI] Default isolated pytest cases to spawn (#74246)

Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: Codex <noreply@openai.com>

### [5ad6aec](https://github.com/vllm-project/vllm/commit/5ad6aec7fc14c6af16302c1d8d749b30af0561f8)

- **作者**: Ren Yuzhou
- **时间**: 2026-12-15T07:28:29Z
- **提交信息**: [Quantization] Power-of-two block scales for MXFP4 to block-FP8 MoE requantization; DeepSeek DSpark draft inherits the target's quantization config (#69240)

Signed-off-by: Ren Yuzhou <54501155+yuzhouo7@users.noreply.github.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ca853b0](https://github.com/vllm-project/vllm/commit/ca853b0995a1d809135b370866cd911300b1fa06)

- **作者**: LeiYang
- **时间**: 2026-12-15T07:26:28Z
- **提交信息**: [MM] Support mm_device_do_normalize for Skywork-R1V (#73852)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [22b24f0](https://github.com/vllm-project/vllm/commit/22b24f07ef68dbb7f0fb717b79744e2ea3cfbc3a)

- **作者**: Tyler Michael Smith
- **时间**: 2026-12-15T07:25:37Z
- **提交信息**: [Build] Pin CUTLASS 4.8.1 and enable native SM107 kernels (#71453)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [8605781](https://github.com/vllm-project/vllm/commit/86057816a993ee69884bd171e6dc5def9497b5ac)

- **作者**: Pushkal Gupta
- **时间**: 2026-12-15T07:03:10Z
- **提交信息**: [Bugfix][Rust Frontend] Keep a token-ID prompt that ends mid-character out of the output (#68699)

Signed-off-by: Pushkal-Gupta <pushkalgupta2005@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4ed9373](https://github.com/vllm-project/vllm/commit/4ed9373be69fe4533dda3f7dd503c3083c1198b0)

- **作者**: Artur Fierka
- **时间**: 2026-12-15T07:02:05Z
- **提交信息**: [XPU][Quantization] Use the Triton W4A16 kernel for 8-bit and other WNA16 layers XPUwNa16 cannot run (#72563)

Signed-off-by: Artur Fierka <artur.fierka@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Tianyao Wu <54675599+twu3202@users.noreply.github.com>

### [c491a36](https://github.com/vllm-project/vllm/commit/c491a367fd1e7d87a7e39a389e010c90301d6ada)

- **作者**: Zihao Yang
- **时间**: 2026-12-15T07:01:39Z
- **提交信息**: [Bugfix][Kernel] Report only compiled CUTLASS FP8 scaled_mm archs (#69393)

Signed-off-by: Zihao Yang <euladdggccyy@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c217de6](https://github.com/vllm-project/vllm/commit/c217de6971a4034705d610a2af9c1210a20d7ef1)

- **作者**: cui
- **时间**: 2026-12-15T06:55:42Z
- **提交信息**: [Perf][MoE] Tune BF16 Triton fused MoE for H20 at E=256, N=128 (#74509)

Signed-off-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [71a229d](https://github.com/vllm-project/vllm/commit/71a229d71fd2871cb398e1fdadd6b521521a1cc0)

- **作者**: Shimi Bandiel
- **时间**: 2026-12-15T06:35:49Z
- **提交信息**: [Frontend] Compute and serve render_fingerprint (rf1) (#69460)

Signed-off-by: Shimi Bandiel <shimib@google.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c15240a](https://github.com/vllm-project/vllm/commit/c15240ab0b79a75b026b879b9d6daccbe08436ab)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-15T06:04:14Z
- **提交信息**: [Perf][Qwen 3.5][XPU] Support Sequence Parallel with Fused AG+GEMM/GEMM-RS for block FP8(w8a8,w8a16) (#70557)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Chendi Xue <chendi.xue@intel.com>

### [5443de9](https://github.com/vllm-project/vllm/commit/5443de9e975463966b139b7d0432f074b3f0cfc2)

- **作者**: Brandon Pelfrey
- **时间**: 2026-12-15T06:01:38Z
- **提交信息**: [Multimodal]PyNvVideoCodec Update to 3.0.0 and decode videos from memory (#74096)

Signed-off-by: Brandon Pelfrey <bpelfrey@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1653caf](https://github.com/vllm-project/vllm/commit/1653cafb52c99beba204fc2ff377e2b251bc9957)

- **作者**: OussamaZekri-cohere
- **时间**: 2026-12-15T05:49:04Z
- **提交信息**: [Spec Decode] Support standalone Cohere DSpark drafts (#73757)

Signed-off-by: Oussama Zekri <oussama.zekri@cohere.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: North Code <noreply@cohere.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6880eb4](https://github.com/vllm-project/vllm/commit/6880eb477c3bb4259848640af174ce288521056f)

- **作者**: Dylan
- **时间**: 2026-12-15T05:34:08Z
- **提交信息**: [Bugfix][Rust Frontend] Bound concurrent multimodal preparation with `--renderer-num-workers` (#74458)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4ecd951](https://github.com/vllm-project/vllm/commit/4ecd951064e6ff217c30c7984721aba7493b9299)

- **作者**: Giuseppe Grossi
- **时间**: 2026-12-15T05:32:49Z
- **提交信息**: [ROCm][Kernel] Migrate rocm paged attention to torch stable abi (#70391)

Signed-off-by: Giuseppe Grossi <ggrossi@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [2f071f6](https://github.com/vllm-project/vllm/commit/2f071f62a5a5afe5295a08b3ed48edcfc5535777)

- **作者**: AlexHuang
- **时间**: 2026-12-15T05:04:46Z
- **提交信息**: [KV Offload] Offload the last retained Mamba/GDN decode state to CPU (#69873)

Signed-off-by: AlexHuang <alex.tech.lab@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f44aa3f](https://github.com/vllm-project/vllm/commit/f44aa3f3bc34fa2a67d46e48c1764f2bb2f7ae67)

- **作者**: Ankit Raj
- **时间**: 2026-12-15T04:12:33Z
- **提交信息**: [Bugfix][KV Offload] Count a drain's declines only after a completed transfer (#74283)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [eab04b9](https://github.com/vllm-project/vllm/commit/eab04b9062770ddf333ece8f31bbc6e21a6fa467)

- **作者**: Wesley Hong
- **时间**: 2026-12-15T04:12:15Z
- **提交信息**: [Bugfix][KV Offload] Direct FS: remove a short block file so it is stored again (#74075)

Signed-off-by: WesleyHong <hdingkun602@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6711d47](https://github.com/vllm-project/vllm/commit/6711d47dcc8e52047c13481b48917033b56fb673)

- **作者**: Reid
- **时间**: 2026-12-15T03:50:19Z
- **提交信息**: [Rust Frontend][gRPC] Correct max_new_tokens default documentation (#55980)

Signed-off-by: reidliu41 <reid201711@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d41056c](https://github.com/vllm-project/vllm/commit/d41056c7308272bc9f0e874333b028529d35ca01)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-15T03:49:39Z
- **提交信息**: [Rust Frontend] Export HF3FSKVConnector metrics (#74399)

Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b1b7ed4](https://github.com/vllm-project/vllm/commit/b1b7ed4b4174f55aed77447d4873865d4284be71)

- **作者**: Tianyu Guo
- **时间**: 2026-12-15T03:41:49Z
- **提交信息**: [Frontend][EPD] Return prompt features from Python Generate (#68853)

Signed-off-by: Tianyu Guo <guoty@inferact.ai>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5b2921a](https://github.com/vllm-project/vllm/commit/5b2921a35a515a8b8e8bbec6528b31d0c0995279)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-15T03:36:50Z
- **提交信息**: [Bugfix][MM] Exclude chat turn tokens from the Gemma PPL tests (#73713)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [0e2881a](https://github.com/vllm-project/vllm/commit/0e2881a99857231c51c150c49f876e7afdde80cd)

- **作者**: Dilber
- **时间**: 2026-12-15T03:31:54Z
- **提交信息**: [Bugfix][Rust Frontend] Fail incomplete and errored streams in vllm-bench (#65301)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4560b0c](https://github.com/vllm-project/vllm/commit/4560b0c9eaf03f2ea713203ae1d6c4bfa82753f5)

- **作者**: Dilber
- **时间**: 2026-12-15T03:31:43Z
- **提交信息**: [Benchmark] vllm-bench: accept SSE data lines without a space after the colon (#67538)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b4f5182](https://github.com/vllm-project/vllm/commit/b4f5182c6494cf529ae052860e51f56b70ff07a9)

- **作者**: Jessica Wass
- **时间**: 2026-12-15T03:24:06Z
- **提交信息**: [Rust Frontend] Bump zeromq to published 0.7.0 (#74432)

Signed-off-by: Jess Wass <jwass@meta.com>
Co-authored-by: Jess Wass <jwass@meta.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [41b6eb6](https://github.com/vllm-project/vllm/commit/41b6eb6911cd5a82834a00213a1edb864419c35e)

- **作者**: Hongyang Li
- **时间**: 2026-12-15T03:23:13Z
- **提交信息**: [KV Transfer] Add PCP and DCP context parallelism support to KV checksums (#72934)

Signed-off-by: Hongyang Li <hylipeace@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: v <v@inferact.ai>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f8ab9a9](https://github.com/vllm-project/vllm/commit/f8ab9a96f652e14378ea455d7ea00287886a0a72)

- **作者**: bzsuni
- **时间**: 2026-12-15T03:13:19Z
- **提交信息**: [Rust Frontend] Support `tool_addition` in Anthropic Messages (#73833)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ae51dc2](https://github.com/vllm-project/vllm/commit/ae51dc2470b8389928d4c7cd458977f49323de56)

- **作者**: Zhengfei He
- **时间**: 2026-12-15T03:11:32Z
- **提交信息**: [KV Connector] Support LMCacheMPConnector for Step5 Preview (#72808)

Signed-off-by: zhengfeihe <hezhengfei1999@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [ea63980](https://github.com/vllm-project/vllm/commit/ea639809ba7a9ee522e5efc575baa3e062640689)

- **作者**: Tony Lin
- **时间**: 2026-12-15T02:54:21Z
- **提交信息**: [LoRA][DP] Support LoRA for MoE models with data parallelism (#73030)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a26e9c7](https://github.com/vllm-project/vllm/commit/a26e9c772adeca2c69d16b242b15f740b23dbbc5)

- **作者**: yiminghub2024
- **时间**: 2026-12-15T02:25:32Z
- **提交信息**: [Recipe] Add Hygon BW1100 DCU support for GLM-5.3 (#74011)

Signed-off-by: yiminghub2024 <482890@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [07f8c67](https://github.com/vllm-project/vllm/commit/07f8c676b25449c1bc2cb95fe4f72ad643074335)

- **作者**: Adithya Arvind
- **时间**: 2026-12-15T02:06:40Z
- **提交信息**: [XPU][Bugfix] Repack ARK int4 weights into presized qweight storage (#70446)

Signed-off-by: adithyaarvind999 <adithya.arvind@intel.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0a35d3d](https://github.com/vllm-project/vllm/commit/0a35d3d8c45edae3d88d5faadf996487e100ec31)

- **作者**: alberto
- **时间**: 2026-12-15T01:53:43Z
- **提交信息**: [Bugfix][Frontend] Accept `agent_message` input items in the Responses API (#74338)

Signed-off-by: Alberto Perdomo <aperdomo@redhat.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [2d1ba6f](https://github.com/vllm-project/vllm/commit/2d1ba6fb207f234a507a29a2186eeb758f516e07)

- **作者**: Aravind.S
- **时间**: 2026-12-15T01:19:24Z
- **提交信息**: [Bugfix][Scheduler] Drain in-flight stale output on sync KV load-failure recovery (#65131) (#65159)

Signed-off-by: aravindsundaresan <aravindsharma20@gmail.com>
Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: Cui Hangbin <111357255+cuihangbin@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f600c81](https://github.com/vllm-project/vllm/commit/f600c8135d1bf875731f084ee3716df75d5c2e5a)

- **作者**: Devanshi Jain
- **时间**: 2026-12-15T01:18:49Z
- **提交信息**: [Perf][Batch Invariance] Keep FlashInfer GDN prefill under batch invariance (#74065)

Signed-off-by: Devanshi Jain <devanshijain@meta.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [7c10051](https://github.com/vllm-project/vllm/commit/7c10051c1c9bdb860f283f99a454fe91ed2bc010)

- **作者**: liuzhenwei
- **时间**: 2026-12-15T01:17:42Z
- **提交信息**: [XPU][CI] Use platform sleep-mode allocator in runtime-state test (#74103)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [471de16](https://github.com/vllm-project/vllm/commit/471de1666dcff24bd6a6b8ae03b5668300efa919)

- **作者**: Aaravos
- **时间**: 2026-12-15T01:13:02Z
- **提交信息**: [Bugfix][Model] Fix pipeline-parallel loading and generation for LongCat-Flash-Lite (#66763)

Signed-off-by: tgghzyh <430211065@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e72bba7](https://github.com/vllm-project/vllm/commit/e72bba74b8bfcab1b86cf323f8fefe1e41c0d9f5)

- **作者**: EdalatiAli
- **时间**: 2026-12-15T01:09:37Z
- **提交信息**: [Quantization][KV Cache] support NVFP4 KV cache for full attention + FP8 for sliding-window layers (#69031)

Signed-off-by: Ali Edalati <aliedalati@cohere.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Aaron Pham <contact@aarnphm.xyz>

### [2ad2330](https://github.com/vllm-project/vllm/commit/2ad233060010b2223834719d44f8420214159746)

- **作者**: rasmith
- **时间**: 2026-12-15T00:55:34Z
- **提交信息**: [ROCm][Mamba] Fix read-after write hazard in convert_rs_fp16x2 causing test_replayssm_standard_decode_stochastic_rounding to fail in Triton 3.9 for ROCm 10.2 (#72609)

Signed-off-by: Randall Smith <Randall.Smith@amd.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [fe86b0c](https://github.com/vllm-project/vllm/commit/fe86b0c8da28c8de52a2aac0d0de36bab226ed9e)

- **作者**: Thien Tran
- **时间**: 2026-12-15T00:30:26Z
- **提交信息**: [Quantization] Support compressed-tensors MXFP6 MoE experts via Humming (#73950)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [43dc43a](https://github.com/vllm-project/vllm/commit/43dc43aa3912cb3db345264c99f4cb01d90ca176)

- **作者**: Artur Fierka
- **时间**: 2026-12-15T00:11:22Z
- **提交信息**: [Bugfix][XPU][Quantization] Honour UE8M0 activation scales in XPU block-FP8 linears (#71145)

Signed-off-by: Artur Fierka <artur.fierka@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d07ace7](https://github.com/vllm-project/vllm/commit/d07ace7e27753d8c8f27ab7795c65b21966f3b4f)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-15T00:06:07Z
- **提交信息**: [CI] Restore B200 GPU sampling and report HAMi memory per job (#74270)

Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [c344f80](https://github.com/vllm-project/vllm/commit/c344f8008da818a885ee4f96dffec74acb42eb95)

- **作者**: penguin_wwy
- **时间**: 2026-12-15T00:04:10Z
- **提交信息**: [Perf][MoE] Avoid GPU synchronization in expert ID lookups (#60779)

Signed-off-by: penguin_wwy <940375606@qq.com>
Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Aaron Hao <aaronhao@inferact.ai>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-16
**监控日期**: 2026-12-15
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8405
- **最后更新**: 2026-12-16T09:11:12Z

## 提交统计

- **昨日提交总数**: 29
- **提交者数量**: 24
- **主要提交者**: MaciejBalaNV, Anjie Hou, pf67

## AI分析总结

# vllm-omni 昨日提交分析（29 条）

## 1. 主要更新类型
- **功能新增**（约 12 条）：新模型接入、硬件支持、流式优化等
- **性能优化**（约 6 条）：内核加速、图优化、量化支持
- **Bug 修复**（约 6 条）：GC、checkpoint 加载、flag 注册等问题
- **CI/构建**（约 4 条）：测试调度、流水线等待逻辑
- **文档更新**（1 条）：二维码更新
- **重构/清理**（约 2 条）：废弃组件移除、WebSocket 处理共享

## 2. 关键变更点与项目方向的关系
- **多模态模型矩阵持续扩张**：新增 Open-H3 视频 4K 重生成 IC、Fish Audio Realtime1-Mini 全双工（TTS 系列）、Cosmos3-Nano-Sim-Transfer、LFM3-Omni 迁移到 Model Runner V2、MiniMax H3 注意力策略与 LoRA 融合等，直接呼应 README 中"omni-modality model serving"的定位。
- **硬件覆盖广度**：AMD（MI300、VAE 图）、Ascend（310P W8A8 动态量化、950DT 流式、MiniCPM-o 单卡双工图）、NVIDIA SM89（Vidu S3 INT8 内核）多后端并进，体现"cheap"与普惠目标。
- **全双工/流式体验深化**：Qwen3-Omni 流式语音优化默认开启、WebSocket 断连处理统一、Nemotron 离线示例修复，聚焦实时语音交互链路。
- **Diffusion 权重管理架构演进**：RFC 01-2/01-4 引入权重栈选择器、进程所有权与副本级协调，是系统性重构而非零散修补。

## 3. 对项目的影响和潜在意义
- 项目进入**多模型、多硬件并行成熟期**，覆盖面从训练侧扩展到推理服务全链路。
- **RL 就绪性**（capture 关闭、权重同步栅栏、准入控制）为后续强化学习对齐奠定基础。
- 废弃 LingBot World tick 控制面等清理动作降低维护负担，代码库健康度提升。

## 4. 值得关注的技术点
- **MiniMax-H3 生态贯穿**：从注意力策略、LoRA 融合、VAE 图到 CI 用例与 stage-cache 测试，成为重点打磨对象。
- **CUDA Graph 精细化**：MiniCPM-o 4.5 在 code2wav 捕获期间暂停 GC，解决长捕获窗口下的内存抖动。
- **量化路径多元化**：Ascend W8A8 动态量化与 Vidu S3 groupwise INT8 内核并行推进。
- **AI 辅助开发痕迹**：多条提交出现 Claude 系列模型的 Co-authored-by，反映协作模式变化。

## 5. 对项目发展的整体影响
结合 README"Easy, fast, and cheap"的愿景，本批提交在**广度**（更多模型与硬件）、**速度**（内核与图优化）、**易用性**（流式默认开启、bug 修复）三个维度同步推进。Diffusion 权重管理 RFC 系列与 RL readiness 提交表明项目正从"能跑"走向"可扩展的生产级服务"，为多模态实时应用（视频、语音、双工对话）提供更稳固的底座，整体朝着全栈 omni 服务平台的方向稳步演进。

## 详细提交记录

### [b84d382](https://github.com/vllm-project/vllm-omni/commit/b84d382bced6b1b837f0955e0c1e58f53f5ca34e)

- **作者**: SYLAR
- **时间**: 2026-12-15T18:13:21Z
- **提交信息**: [Model] Add Open-H3 Regenerate IC for video refinement up to 4K (#9777)

Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Signed-off-by: david6666666 <530634352@qq.com>
Co-authored-by: david6666666 <530634352@qq.com>

### [7031b9c](https://github.com/vllm-project/vllm-omni/commit/7031b9cec7d223763fabc92d4cd7885263612533)

- **作者**: psv666
- **时间**: 2026-12-15T15:49:50Z
- **提交信息**: [CI/Build] Wait for the Stage CLI master before launching headless stages (#12333)

Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [a0b36db](https://github.com/vllm-project/vllm-omni/commit/a0b36dbddcbb6da92af94257b4cb05befc8044ec)

- **作者**: wtz2333
- **时间**: 2026-12-15T15:45:42Z
- **提交信息**: [Model] Remove deprecated LingBot World realtime tick control plane (#11742)

Signed-off-by: wtz2333 <2955110911@qq.com>
Co-authored-by: BruceLoveDecimal <39156883+BruceLoveDecimal@users.noreply.github.com>

### [65a5974](https://github.com/vllm-project/vllm-omni/commit/65a59748e48e649afdc93a7c12552c4d8492dad1)

- **作者**: Maithili Joshi
- **时间**: 2026-12-15T15:45:38Z
- **提交信息**: [Frontend] Share WebSocket disconnect handling for video and duplex (#11377)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [1425a3a](https://github.com/vllm-project/vllm-omni/commit/1425a3a549a155641f677910ae10558abc5357a6)

- **作者**: Cheung Ka Wai
- **时间**: 2026-12-15T15:26:33Z
- **提交信息**: [Core][Duplex] RL readiness: graceful capture close, weight-sync fence and admission (RFC #10536 3/3) (#12061)

Signed-off-by: Mike Cheung <zhtmike@gmail.com>
Co-authored-by: Samit <285365963@qq.com>

### [8575b01](https://github.com/vllm-project/vllm-omni/commit/8575b0158a789d5f4274d8b087633fef764eb475)

- **作者**: haic0
- **时间**: 2026-12-15T14:37:12Z
- **提交信息**: [Hardware][AMD] Enable MiniMax-H3-Image VAE graphs in recipes (#10342)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>

### [2e5f761](https://github.com/vllm-project/vllm-omni/commit/2e5f76165c4239f02e345430e63ccf2dfa2e52a1)

- **作者**: wangyu
- **时间**: 2026-12-15T13:20:00Z
- **提交信息**: [CI/Build] Move Qwen3-Omni Captioner thinker-only to nightly (#11871)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>
Signed-off-by: wangyu <410167048@qq.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [c073e6f](https://github.com/vllm-project/vllm-omni/commit/c073e6fde3cf714e90648ac4231aeecad9b57aef)

- **作者**: pf67
- **时间**: 2026-12-15T13:19:54Z
- **提交信息**: [Hardware][Ascend] Enable W8A8 dynamic quantization on Ascend 310P (#11063)

Signed-off-by: pf67 <44761612+pf67@users.noreply.github.com>

### [2511ab8](https://github.com/vllm-project/vllm-omni/commit/2511ab872c7cfe0c5f31ebee8d5d5c88738a5c82)

- **作者**: Peipei
- **时间**: 2026-12-15T13:12:18Z
- **提交信息**: [Model] Add fixed startup LoRA fusion for MiniMax H3 (#11494)

Signed-off-by: booker123456 <945658361@qq.com>
Signed-off-by: booker123456 <51022443+booker123456@users.noreply.github.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [f0946f3](https://github.com/vllm-project/vllm-omni/commit/f0946f38c807869a1b8ff904b2e0044c8b8d8e76)

- **作者**: Dong1017
- **时间**: 2026-12-15T12:49:31Z
- **提交信息**: [CI/Build] Run the MiniMax-H3 50-step GPU case without HSDP and size the adaLN projection cache (#11977)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [bc9b635](https://github.com/vllm-project/vllm-omni/commit/bc9b635c6ea2b838a25d97603bac504d54c3bc4b)

- **作者**: wuli666
- **时间**: 2026-12-15T12:33:48Z
- **提交信息**: [Kernel] Accelerate Vidu S3 groupwise INT8 linear on NVIDIA SM89 GPUs (#12203)

Signed-off-by: wuli666 <421774554@qq.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [427d1c3](https://github.com/vllm-project/vllm-omni/commit/427d1c317bc46b14dc610b2f28f1ec1a2d5484c3)

- **作者**: Anjie Hou
- **时间**: 2026-12-15T11:34:32Z
- **提交信息**: [Core][Diffusion] Add replica-wide coordination for weight management (RFC 01-4) (#11331)

Signed-off-by: specture724 <specture724@gmail.com>

### [8533be9](https://github.com/vllm-project/vllm-omni/commit/8533be94225060c05de1c8b8e9cc209c05c9d89d)

- **作者**: y-null
- **时间**: 2026-12-15T11:33:57Z
- **提交信息**: [Hardware][Ascend] Optimize MiniCPM-o single-card Duplex graphs (#11846)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [5166471](https://github.com/vllm-project/vllm-omni/commit/5166471c00401390b29a8711a4a0d30c56cec168)

- **作者**: Anjie Hou
- **时间**: 2026-12-15T11:33:44Z
- **提交信息**: [Core][Diffusion] Add weight stack selector and process ownership (RFC 01-2) (#10911)

Signed-off-by: specture724 <specture724@gmail.com>

### [4e85983](https://github.com/vllm-project/vllm-omni/commit/4e85983a57ab498481201566881de168e60af386)

- **作者**: Peipei
- **时间**: 2026-12-15T09:57:37Z
- **提交信息**: [Hardware][Ascend] Enable Vidu S3 Mini and Pro streaming on Ascend 950DT (#11862)

Signed-off-by: booker123456 <51022443+booker123456@users.noreply.github.com>
Signed-off-by: Peipei <51022443+booker123456@users.noreply.github.com>

### [dc45749](https://github.com/vllm-project/vllm-omni/commit/dc45749b6a6f179b8120c9cdf31313fbaad1d5eb)

- **作者**: Shaun Walsh
- **时间**: 2026-12-15T09:47:05Z
- **提交信息**: [Bugfix][Nemotron] Fix the offline example: resolve the talker prompt length from its output meta (#11108)

Signed-off-by: Shaun Walsh <shaunwalsh24@gmail.com>

### [cfda89b](https://github.com/vllm-project/vllm-omni/commit/cfda89ba035c41836d022224aff6d11e5eb5c157)

- **作者**: lm10-arg
- **时间**: 2026-12-15T08:37:29Z
- **提交信息**: [CI/Build][ROCm] Run the MiniMax-H3 FastH3 LoRA case on MI300 (#12286)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [7a153a7](https://github.com/vllm-project/vllm-omni/commit/7a153a7e72648c2db59fdcaaa9fa139a0cf957a4)

- **作者**: Hang Zhengyang
- **时间**: 2026-12-15T08:29:54Z
- **提交信息**: [Bugfix] Make --parallel-stage-init usable: register the flag and size co-located KV over the locked window (#10594)

Signed-off-by: Hang Zhengyang <hang.zhengyang1010@gmail.com>
Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [0766623](https://github.com/vllm-project/vllm-omni/commit/076662352d69ec20f4949d99821724210ef5f924)

- **作者**: KeBbboy
- **时间**: 2026-12-15T08:22:33Z
- **提交信息**: [Bugfix][MiniCPM-o 4.5] Pause GC during code2wav CUDA graph capture (#12278)

Signed-off-by: KeBbboy <1328142689@qq.com>
Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [f6e0087](https://github.com/vllm-project/vllm-omni/commit/f6e0087788a977e906200deb77e2605f5a9ca5d1)

- **作者**: psv666
- **时间**: 2026-12-15T06:38:25Z
- **提交信息**: [Model] Enable Qwen3-Omni streaming speech optimizations by default on two CUDA GPUs (#12221)

Signed-off-by: psv666 <2693925048@qq.com>

### [fdec5d0](https://github.com/vllm-project/vllm-omni/commit/fdec5d0b392dd3a68d8c740fd105171bca0348a7)

- **作者**: lm10-arg
- **时间**: 2026-12-15T06:30:49Z
- **提交信息**: [Tests] Stop the MiniMax-H3 stage-cache tests from leaving empty_cache=None on the platform (#12289)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [7b5defd](https://github.com/vllm-project/vllm-omni/commit/7b5defd936895c099bbc4d43aa0a157d39721fd3)

- **作者**: MaciejBalaNV
- **时间**: 2026-12-15T06:23:09Z
- **提交信息**: Add Cosmos3-Nano-Sim-Transfer model (#10766)

Signed-off-by: Maciej Bala <mbala@nvidia.com>
Signed-off-by: Yuliya Zhautouskaya <yzhautouskay@nvidia.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Yuliya Zhautouskaya <yzhautouskay@nvidia.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [b03005d](https://github.com/vllm-project/vllm-omni/commit/b03005df43ffcd1f23181b54e26e75f28b680473)

- **作者**: Yuanbing Zhu
- **时间**: 2026-12-15T06:17:47Z
- **提交信息**: [Model] Run LFM3-Omni on Model Runner V2 (#10675)

Signed-off-by: zyuanbing <zhuyuanbing1021@icloud.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>

### [d4d7f6e](https://github.com/vllm-project/vllm-omni/commit/d4d7f6efcf002b149e649ea8aa980b70e1c904e0)

- **作者**: Rahul Steiger
- **时间**: 2026-12-15T06:10:45Z
- **提交信息**: [Model] Add MiniMax H3 attention strategy (#8644)

Signed-off-by: Rahul Heinrich Steiger <rsteiger@nvidia.com>

### [fdd6a6a](https://github.com/vllm-project/vllm-omni/commit/fdd6a6a2bfe7ffed289be02fb4101e0fb52f71b5)

- **作者**: Rahul Steiger
- **时间**: 2026-12-15T06:09:41Z
- **提交信息**: [Bugfix] Load serialized ModelOpt diffusion checkpoints on CPU with offload (#11239)

Signed-off-by: Rahul Heinrich Steiger <rsteiger@nvidia.com>
Co-authored-by: Nils Hoffmann <nhoffmann@nvidia.com>

### [97a427d](https://github.com/vllm-project/vllm-omni/commit/97a427d1628fb37383a9be7b704b49a3e3abb4c9)

- **作者**: Hniii98
- **时间**: 2026-12-15T05:42:07Z
- **提交信息**: [Perf][Step-Audio2] Accelerate Token2Wav with DiT TRT, FP16, device CAM++, and batched CFM (#11870)

Signed-off-by: Hniii98 <752608928@qq.com>

### [9a6e95f](https://github.com/vllm-project/vllm-omni/commit/9a6e95f1633b39bacfd3268ec3b145e6b40b3212)

- **作者**: WeiQing Chen
- **时间**: 2026-12-15T02:44:01Z
- **提交信息**: [Doc] Update vLLM-Omni WeChat QR code (#12222)

Signed-off-by: David Chen <530634352@qq.com>

### [989ac71](https://github.com/vllm-project/vllm-omni/commit/989ac7107925db61fd11181aea94746491793d51)

- **作者**: Iryna Boiko
- **时间**: 2026-12-15T02:41:04Z
- **提交信息**: [Bugfix][Diffusion] Mount MixFusion hooks only when admission can use them (#11804)

Signed-off-by: Iryna Boiko <iboiko@habana.ai>

### [8f5d019](https://github.com/vllm-project/vllm-omni/commit/8f5d0191c4204a01c4399c1d442937b2c67a054a)

- **作者**: Sy03
- **时间**: 2026-12-15T01:41:23Z
- **提交信息**: [Model] Add Fish Audio Realtime1-Mini full-duplex support (Thinker, ATD, and S2-Pro/Drama3/Qwen3-TTS) (#12270)

Signed-off-by: Sy03 <1370724210@qq.com>
Signed-off-by: Yueqian Lin <linyueqian@outlook.com>
Co-authored-by: Yueqian Lin <linyueqian@outlook.com>

---
