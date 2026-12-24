# GitHub Stars 合并报告 - 2026-12-23

**合并日期**: 2026-12-24
**监控日期**: 2026-12-23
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


**报告日期**: 2026-12-24
**监控日期**: 2026-12-23
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2355
- **最后更新**: 2026-12-23T02:56:07Z

## 提交统计

- **昨日提交总数**: 7
- **提交者数量**: 5
- **主要提交者**: zhangxin.zzzzz, Zhu Zhenhua, Coach257

## AI分析总结

# VeOmni 昨日提交分析（7 条）

## 1. 主要更新类型

- **功能新增占绝对主导**（6/7 条），涵盖新模型接入、新硬件算子支持、新微调能力
- **性能优化**：算子级融合（fused residual-add + RMSNorm、Ascend fused rows）
- **Bug 修复**：1 条，针对 FSDP2 分布式训练下的状态保持问题
- 文档与配置随新模型支持同步更新（docs/config/data 标签频繁出现）

## 2. 关键变更点及与项目方向的关系

- **Ascend CANN 算子生态扩张**（3 条）：为 DeepSeek-V4/V4.1 和 GLM-5.3-Flash 增加 RoPE、DSA indexer 等原生 CANN 实现。这直接呼应项目"Model-Centric Distributed Recipe Zoo"的定位——为不同模型×不同硬件组合沉淀可复用的训练配方。
- **多模态模型矩阵扩容**（2 条）：Gemma 4 (26B-A4B) 支持文本+多模态 eager 模式，Qwen-Image 2.1 支持全参微调，强化"Any Modality"愿景。
- **训练性能与稳定性**：fused RMSNorm 变体面向 pre-norm 架构减少 kernel 开销；SharedAttentionState 跨 FSDP2 的修复保障大规模并行训练正确性。

## 3. 对项目的影响和潜在意义

- 昇腾相关提交占比最高，表明项目正积极拓展**国产 AI 芯片后端**，降低对单一硬件栈的依赖，提升在国内产业落地的可行性。
- 覆盖 DeepSeek、GLM、Gemma、Qwen 等主流系列，使 VeOmni 从"框架"演进为**多模型训练配方的中立枢纽**，扩大用户基盘。
- FSDP2 修复虽小，但对生产级大规模训练的可靠性至关重要，体现项目已进入**稳定性打磨期**。

## 4. 值得关注的技术点

- **DSA（稀疏注意力索引）在 Ascend 上的融合实现**：将 DeepSeek 系列的核心稀疏注意力机制移植到 CANN，技术难度较高，是昇腾生态补齐短板的标志。
- **fused residual-add + RMSNorm 的多变体设计**：针对不同 pre-norm 模型的细微差异提供变体，体现"以模型为中心"的算子定制思路。
- **FSDP2 下 SharedAttentionState 的状态保持**：涉及并行策略切换时的隐式状态管理，是分布式训练中易踩坑的深层问题。
- Gemma 4 采用 **eager 模式**接入，暗示对新架构 Transformer 实现的渐进式适配策略。

## 5. 结合 README 背景对项目发展的影响

VeOmni 的目标是"以模型为中心的分布式配方库"支撑任意模态模型训练。昨日提交显示项目正沿三条主线推进：**硬件后端多元化**（昇腾 CANN 算子密集落地）、**模型覆盖广度**（新旗舰模型快速跟进）、**大规模训练成熟度**（融合优化与并行修复并举）。这些变更共同强化了项目作为中立、可扩展训练基础设施的竞争力，使其在多模态大模型训练开源生态中占据更核心的枢纽地位。总体而言，本批提交标志着 VeOmni 从框架搭建阶段迈向生态扩张与工程深化并重的成熟阶段。

## 详细提交记录

### [e06bbc9](https://github.com/ByteDance-Seed/VeOmni/commit/e06bbc938a6a05bd7778c1186ab37880fe6b4b2b)

- **作者**: zhangxin.zzzzz
- **时间**: 2026-12-23T11:40:56Z
- **提交信息**: [ops, model] feat: add fused residual-add + RMSNorm variants for pre-norm models (#880)

Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [1f40c44](https://github.com/ByteDance-Seed/VeOmni/commit/1f40c442474918929a753d3f94d62a3a74bf3dfb)

- **作者**: Doooollll08
- **时间**: 2026-12-23T09:31:25Z
- **提交信息**: [ops] feat: add Ascend CANN RoPE for DeepSeek-V4 / V4.1 (#1641)

Co-authored-by: Doooollll08 <369712295+Doooollll08@users.noreply.github.com>

### [c2adfcc](https://github.com/ByteDance-Seed/VeOmni/commit/c2adfccfc4ef391e6606fc1e7fdba3838a3e903f)

- **作者**: Doooollll08
- **时间**: 2026-12-23T08:32:02Z
- **提交信息**: [ops] feat: add Ascend CANN DSA indexer for DeepSeek-V4.1 (#1633)

Co-authored-by: Doooollll08 <369712295+Doooollll08@users.noreply.github.com>

### [72fbe5f](https://github.com/ByteDance-Seed/VeOmni/commit/72fbe5fa0890616d229f0652e1cd8f05c3351178)

- **作者**: Zhu Zhenhua
- **时间**: 2026-12-23T07:08:12Z
- **提交信息**: [model, config, ops, data, docs] feat: add Gemma 4 (26B-A4B) eager text and multimodal support (#1601)

### [a3dad0b](https://github.com/ByteDance-Seed/VeOmni/commit/a3dad0b5e2fb3bc195e86a67cd4a8e16c283c90c)

- **作者**: Coach257
- **时间**: 2026-12-23T06:14:00Z
- **提交信息**: [omni, model] fix: preserve SharedAttentionState across FSDP2, disable offload on extra_parallel_only, and support older transformers outputs (#1681)

### [d0e3828](https://github.com/ByteDance-Seed/VeOmni/commit/d0e382890c8da8e2f0cb2abd65378675f9c08536)

- **作者**: Zhu Zhenhua
- **时间**: 2026-12-23T05:16:03Z
- **提交信息**: [ops, model] feat: run GLM-5.3-Flash DSA on the Ascend fused rows (#1647)

### [af95c84](https://github.com/ByteDance-Seed/VeOmni/commit/af95c84b7ba345a6bf7009924525cdeb91495263)

- **作者**: zpl1n
- **时间**: 2026-12-23T04:27:06Z
- **提交信息**: [model, data, config] feat: add Qwen-Image 2.1 full fine-tuning (#1529)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-24
**监控日期**: 2026-12-23
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3112
- **最后更新**: 2026-12-23T07:20:56Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: qinxinyi, Chernobyllight

## AI分析总结

## LightX2V 昨日提交分析（986a70b、200d04e）

### 1. 主要更新类型
- **986a70b**：功能增强与重构（Wan 2.2 I2V/FLF2V 权重共用、推理路径调整）。
- **200d04e**：功能新增（YingMusic-SVC 支持 LightMusic LoRA 适配器加载）。
- 均伴随验证与文档配套，属于功能演进而非缺陷修复。

### 2. 关键变更点及与项目方向的关系
- **Wan 2.2 权重统一**：MoE DMD2 的图生视频（I2V）与首尾帧生成（FLF2V）共用一套权重，关闭图像编码器、分离式推理和缓存复用，Runner 按任务动态选择编码器；`sample_shift` 支持请求级覆盖并有缺省回退，缺少尾帧的请求会被明确拒绝。这直接呼应 LightX2V「轻量、快速、低成本视频生成」的核心定位——减少权重占用与部署复杂度，一个服务承载多任务。
- **YingMusic-SVC LoRA**：直接从单个 `adapter.pt` 加载 LightMusic 的 `yingmusic-lora-v1`，通过顶层 `lora_configs` 配置路径与强度，启动时校验基座 SHA-256 与适配器张量合法性，在 CPU 上合并注意力投影后再切分 QKV 做张量并行；训练步数、rank、alpha 等写入推理指标。这扩展了项目在语音/音乐生成方向的可定制性，保持「一个基座 + 多个小适配器」的轻量部署思路。

### 3. 对项目的影响与潜在意义
- 降低 Wan 2.2 的存储与运维成本，提升多任务复用效率，有利于推理服务规模化部署。
- LoRA 使用户可低成本定制音色而不必分发完整权重，配合 HTTP/CLI 双入口与指标记录，增强了生产的可观测性与可审计性。
- 明确的请求校验（缺尾帧拒绝、HTTP 422）提升了接口健壮性，减少静默错误。

### 4. 值得关注的技术点
- 请求级 `sample_shift` 覆盖与启动配置回退的分层配置设计。
- I2V → FLF2V → I2V 连续运行、采样参数 5→16→5 的稳定性验证方式。
- LoRA 合并时机：CPU 合并 → QKV 切分 → TP 分片，规避了并行环境下的合并一致性问题。
- 严格的输入校验链（基座摘要、目标层/形状/dtype/有限值）与逐样本 PCM 对齐的等价性验证。
- 作用域约束清晰：单适配器、重启生效、不含训练代码，控制了变更风险。

### 5. 对项目整体发展的影响
README 显示 LightX2V 是面向轻量视频生成的 Apache-2.0 开源框架，配套 Docker、双语文档与 readthedocs。这两笔提交分别从**模型复用效率**（Wan 2.2 权重统一）和**生态扩展**（接入外部 LightMusic 的 LoRA 生态）两个维度推进项目：既强化了「轻量推理」的主线，又通过标准化适配器格式与 LightMusic 生态联动，扩大了多模态能力边界。严格验证与接口校验的风格也表明项目正从功能探索走向生产可用，为后续更多模型与任务的统一 Runner 架构奠定基础。

## 详细提交记录

### [986a70b](https://github.com/ModelTC/LightX2V/commit/986a70b09a0a425c3d49dfcdcfec0e6ecc569c87)

- **作者**: qinxinyi
- **时间**: 2026-12-23T09:54:02Z
- **提交信息**: Wan 2.2 图生视频和首尾帧生成共用一套权重 (#1870)

Wan 2.2 MoE 的 DMD2 I2V 和 FLF2V 可以共用一套权重。关闭图像编码器、分离式推理和缓存复用后，Runner
按任务选择编码器。`sample_shift` 只对当前请求生效，省略时沿用启动配置。

连续跑了 I2V → FLF2V → I2V，采样参数为 5 → 16 → 5。缺少尾帧的请求会被拒绝。

### [200d04e](https://github.com/ModelTC/LightX2V/commit/200d04e016c3d2c9e19e1da9e0fb170edd52523f)

- **作者**: Chernobyllight
- **时间**: 2026-12-23T06:48:38Z
- **提交信息**: feat: support LightMusic LoRA adapters for YingMusic-SVC inference (#1871)

## Summary

YingMusic-SVC can now load a single
[LightMusic](https://github.com/ModelTC/LightMusic) `yingmusic-lora-v1`
export directly from `adapter.pt`. This lets users keep one base
checkpoint and deploy a small adapter for each voice.

- Configure the adapter path and strength in the top-level
`lora_configs` field. The CUDA preset and English and Chinese guides
cover both CLI and HTTP use.
- Verify the base checkpoint SHA-256 and the adapter's target layers,
shapes, dtypes and finite values. Merge the attention projections on CPU
before splitting QKV and sharding for tensor parallelism.
- Record the training step, rank, alpha, strength and base digest in
inference metrics. The existing zero-shot preset remains unchanged.

## Scope

The model loads one adapter at startup. HTTP requests share the same
weights and strength. Changing either requires restarting the service. A
reference recording is still required. No training code or model weights
are included.

## Validation

- Compared two LightMusic exports (steps 3 and 12,000) against their
merged checkpoints. At strength 1, all tensors matched exactly and 34
attention projections changed. At strength 0, all base tensors were
unchanged.
- On H100 GPUs, compared the 12,000-step adapter against its merged
checkpoint using a fixed 15-second vocal clip, reference, seed and 100
diffusion steps. Decoded PCM matched sample for sample within each mode
across single GPU, TP2, CPU offload and compile with warmup.
- Verified unchanged zero-shot output, distinct outputs at strengths 0,
0.5, 1 and 1.2, and two consecutive HTTP responses matching CLI output.
Request-level adapter overrides returned HTTP 422.
- Ran focused CPU tests for scaling and malformed exports, checked both
guides' configuration and shell examples, and passed all repository
pre-commit hooks with Python 3.11.

---------

Co-authored-by: Codex <codex@localhost>

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-24
**监控日期**: 2026-12-23
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35183
- **最后更新**: 2026-12-24T02:04:50Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Dhruv Nair

## AI分析总结

## huggingface/diffusers 昨日提交分析（批次 1/1）

### 1. 主要更新类型
- **重构/命令行接口改进**：将 CLI 命令 `diffusers-cli` 重命名为更简洁的 `diffusers`，属于开发者体验（DX）优化。

### 2. 关键变更点及与项目整体方向的关系
- **命令重命名**：`diffusers-cli` → `diffusers`，使命令更短、更符合 HuggingFace 生态习惯（如 `hf` 命令），与项目"成为最主流扩散模型库"的方向一致。
- **兼容性过渡策略**：旧命令 `diffusers-cli` 保留为**弃用别名**，使用项目内置的 `deprecate` 工具发出警告并转发到新命令，避免破坏现有用户脚本和 CI 流程。
- **版本规划**：明确旧别名将在 **1.0.0** 版本中移除，体现了项目正向 1.0 稳定版演进，提前梳理接口为大版本发布做准备。

### 3. 对项目的影响和潜在意义
- **用户体验提升**：新命令更简洁，降低新用户上手门槛；过渡期警告引导老用户平滑迁移。
- **向 1.0 迈进的信号**：项目开始主动清理历史 API 和命令，说明维护者在为语义化版本大版本做接口收敛，是成熟项目的典型标志。
- **零风险变更**：通过 deprecate 机制保证向后兼容，不影响任何现有自动化流程。

### 4. 值得关注的技术点
- **项目内置 `deprecate` 工具的复用**：diffusers 已有统一的弃用机制（在库代码和 CLI 中均可用），本次提交展示了该机制的灵活性——不仅限于 Python API，也覆盖命令行入口。
- **弃用周期管理**：明确"弃用 → 警告 → 1.0.0 移除"的完整生命周期，是良好的开源治理实践。
- **entry_points 配置变更**：涉及 `setup.py`/`pyproject.toml` 中 console_scripts 的双入口注册（新名+弃用别名），值得其他项目借鉴。

### 5. 结合 README 项目背景对发展的影响
README 显示 diffusers 是 HuggingFace 团队维护的 Apache 2.0 许可扩散模型库，目标是成为社区标准。本次提交虽小，但反映两个趋势：其一，项目持续打磨**开发者体验**，从 API 易用性延伸到命令行工具；其二，维护者开始**为 1.0 版本做接口清理**，预示后续可能有一批类似的弃用/重构提交。这类"低风险、高一致性"的改进有助于巩固 diffusers 在与 ComfyUI、InvokeAI 等工具竞争中的专业形象，对项目长期稳定性和社区信任度有积极意义。

## 详细提交记录

### [e4de371](https://github.com/huggingface/diffusers/commit/e4de37173a69081565cd9f93feb7861351122423)

- **作者**: Dhruv Nair
- **时间**: 2026-12-23T05:44:27Z
- **提交信息**: [CLI] Rename `diffusers-cli` to `diffusers` (#15570)

* [CLI] Rename `diffusers-cli` to `diffusers`

`diffusers-cli` stays as a deprecated alias that warns and forwards to `diffusers`.

* Use `deprecate` for `diffusers-cli` and remove it in 1.0.0

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-24
**监控日期**: 2026-12-23
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40146
- **最后更新**: 2026-12-24T02:24:13Z

## 提交统计

- **昨日提交总数**: 103
- **提交者数量**: 63
- **主要提交者**: metamergebot, mvbakulin, Zheng Duan

## AI分析总结

# SGLang 昨日提交分析（103 个提交）

## 1. 主要更新类型分布

- **Bug 修复约 25 条**：覆盖 CUDA graph、流水线并行、会话流式恢复、NPU、扩散模型、调度器与 KV 缓存等。
- **性能优化约 24 条**：集中在 GLM、Nemotron、MoE/GEMM 融合、扩散模型、AMD attention 等推理路径。
- **新功能约 23 条**：新硬件支持、新模型适配（GLM-5.3-Flash、DeepSeek 系列）、投机解码、NVLink KV 读取、WeightCache VMM 等。
- **重构约 14 条**：以 disaggregation 模块的连续解耦为主，另有 session、prefill、WeightCache 等。
- **CI/测试/文档约 10 条**：NPU 流水线加固、AMD MI325 CI、GLM cookbook 配方、agent 测试标准文档。

## 2. 关键变更点与项目方向

- **分离部署（disaggregation）持续深化**：连续多条提交将 decode 准入、内存回收、队列扫描、预分配容量、设备分配、KV 所有权逐层解耦，直接对齐大规模分布式推理服务战略。
- **多硬件生态扩张是主线**：NPU 获投机解码、MXFP4/MXFP8、MoE W4A4、A3 部署；AMD 获 Aiter MLA 解码、gfx1250 调优与 MI325 CI；Intel CPU 获 W8A8 FP8 GEMM；XPU 获完整图支持；MLU 获原生采样与投机验证——六类加速器同步推进。
- **模型适配速度**：GLM-5.3-Flash 系列分批落地于 Intel CPU 与 NPU 双线，含 KDA/GDN 优化与任意 num_experts；DeepSeek 系列获多后端 SWA replay 支持。
- **会话与流式状态健壮性**：修复流式前缀丢失、parked 行保留、SWA 重放限制、checkpoint 失效等问题，多轮流式会话与前缀缓存正走向生产可用。
- **扩散模型性能冲刺**：针对 UMT5、Qwen-Image、Wan2.2、Minimax-H3、VAE 的算子融合与显存优化，扩散生成正成为与 LLM 并重的第二条产品线。
- **MoE 性能深水区**：DeepGEMM 连续 runner 融合 SiLU+mul 与 FP8 量化、SM120 W8A8/W4A8 经 HPC-Ops 融合、expert_rotation 均匀分布、Mooncake 弹性 EP 缩容。

## 3. 对项目的影响与潜在意义

性能层面，KDA 输入收集与投影重叠、跳过无填充张量拷贝、NVLink 对等 KV 读取、投机解码接受长度聚合等直接提升吞吐与延迟。正确性层面，CUDA graph 尾部置零、DSA 静默错误、dflash 语法终止驱逐、BF16 SSM 状态、混合 chunked prefill 下 return_logprob、MLA 视图等修复降低了长上下文与投机解码场景的静默错误风险。可维护性层面，disaggregation 与 session 模块边界清晰化为后续调度策略降低接入成本。大量修复集中在空批次、16 字节对齐、全 -inf softmax、CUDA 12/13 ABI 等边界条件，说明代码正走向高负载稳定期。

## 4. 值得关注的技术点

- **FlashRebalance**：融合专家权重拷贝与按 peer-group 分组的流水线传输，是 EPLB 的重要性能突破。
- **会话 parked 前缀机制**：非活跃流式前缀与活跃行分离跟踪，配合 prefill 单次定价，是前缀缓存资源计量的设计升级。
- **WeightCache 可插拔化 + VMM 传输**：为异构内存与权重热加载提供统一抽象。
- **XPU 完整图支持**：prefill full/breakable 加 context-aware decode graph，对国产加速卡意义重大。
- **Triton 分段均值池化**：替代 O(N·H) cumsum，池化层复杂度显著下降。
- **ZmqEventPublisher 快照端点**：为外部监控与弹性调度提供事件快照能力。

## 5. 总体影响

结合 README 中"Fast inference for LLMs and multimodal models"的定位，本批提交体现三条主线：通过 disaggregation/session 系统性重构夯实大规模服务化底座；以密集算子融合与显存优化冲击 LLM 和扩散模型性能上限；借 NPU/AMD/MLU/Intel/XPU 功能补齐扩大硬件覆盖。项目正从"快速推理引擎"演进为"多模态、多硬件、可分离部署的生产级推理平台"，并进入稳定性与性能精细化并重的成熟阶段，在国产芯片生态与大规模 MoE 部署两个方向上持续构筑竞争壁垒。

## 详细提交记录

### [c7bde1f](https://github.com/sgl-project/sglang/commit/c7bde1f2294428890fe4497dc9bfeca314f0bf8e)

- **作者**: yzk1989
- **时间**: 2026-12-23T23:59:19Z
- **提交信息**: [Perf] glm: Overlap KDA CP input gathering with projection (#46842)

### [6bd2b66](https://github.com/sgl-project/sglang/commit/6bd2b66f6d74ff72b0800166e18b2b036f0ea316)

- **作者**: Jicheng Li
- **时间**: 2026-12-23T23:59:01Z
- **提交信息**: [Doc] agents: Rewrite unit test admission criteria (#59537)

Co-authored-by: Li-Jicheng <17228089+Li-Jicheng@users.noreply.github.com>

### [e78cbbd](https://github.com/sgl-project/sglang/commit/e78cbbd7dca75f37d448b9c1d1d10f596c06ef74)

- **作者**: Ge Zhang
- **时间**: 2026-12-23T23:51:28Z
- **提交信息**: [Perf] nemotron_decision: Share full state KV pages across FA4 reads (#60574)

Co-authored-by: Yangmin Li <yangminl@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [650a008](https://github.com/sgl-project/sglang/commit/650a00825e15a5c1d976bf92b696a69946122c73)

- **作者**: Serim Jang
- **时间**: 2026-12-23T23:35:15Z
- **提交信息**: [Refactor] schedule_batch: Take the execution device from the caller (#54825)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [d784795](https://github.com/sgl-project/sglang/commit/d784795da8563605edc35fe720a6e970e5622593)

- **作者**: YAMY
- **时间**: 2026-12-23T21:46:07Z
- **提交信息**: [Perf] hicache: park a finished request's tracking slot instead of waiting on its host-only checkpoint copy (#51060)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [37242a9](https://github.com/sgl-project/sglang/commit/37242a9f77fd2fa783d185134faf202fab77a701)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T21:05:51Z
- **提交信息**: [Refactor] disaggregation: Share KV ownership checks and prebuilt checkpoint handling (#60932)

### [bc27784](https://github.com/sgl-project/sglang/commit/bc27784113125e61bc1d83fa377a7f4ce6999464)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T21:05:17Z
- **提交信息**: [Refactor] disaggregation: Allocate host KV receive buffers together with their window tails (#60931)

### [6b3a5fa](https://github.com/sgl-project/sglang/commit/6b3a5fa55aaf2e3c723e118b19a97b5ca223340f)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T21:04:43Z
- **提交信息**: [Refactor] disaggregation: Move device allocation for decode receives into the memory layer (#60930)

### [a27ec13](https://github.com/sgl-project/sglang/commit/a27ec13cf299fa1a2ae7016fe1ed490b35207219)

- **作者**: metamergebot
- **时间**: 2026-12-23T21:02:44Z
- **提交信息**: [Fix] rust-server: Keep disconnect aborts behind queued generations (#60972)

Co-authored-by: cctry <cctry@users.noreply.github.com>

### [27e70e5](https://github.com/sgl-project/sglang/commit/27e70e508ad28dee811341ab924669955e436fb5)

- **作者**: metamergebot
- **时间**: 2026-12-23T21:01:08Z
- **提交信息**: [Fix] graph: Zero the padded input_ids tail on decode CUDA graph replay (#60853)

Co-authored-by: 842974287 <842974287@users.noreply.github.com>

### [c699b6f](https://github.com/sgl-project/sglang/commit/c699b6ffadd63544edd7f9e987465ab27c08f948)

- **作者**: metamergebot
- **时间**: 2026-12-23T21:01:03Z
- **提交信息**: [Fix] pp: Keep the comm stream and stage-capacity exchange across init_pp_loop_state re-entry (#60655)

Co-authored-by: 842974287 <842974287@users.noreply.github.com>

### [6e84257](https://github.com/sgl-project/sglang/commit/6e842578fa109b96b98b37294b024b0d47fb38a0)

- **作者**: Rabinovich
- **时间**: 2026-12-23T20:38:51Z
- **提交信息**: [Fix] qwen: Pass M-RoPE positions in multimodal Qwen 3.5 and Qwen 4 MTP (#60336)

### [a542dd7](https://github.com/sgl-project/sglang/commit/a542dd7617b0cc2216031eaf1b5c7ff38984d432)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T20:32:26Z
- **提交信息**: [Refactor] disaggregation: Separate decode admission decisions from memory reclaim (#60929)

### [89239a8](https://github.com/sgl-project/sglang/commit/89239a8997915c354ae31fe15a1a7e09d83e5717)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T20:31:52Z
- **提交信息**: [Refactor] disaggregation: Separate decode queue scans from memory budgets (#60928)

### [aaf470e](https://github.com/sgl-project/sglang/commit/aaf470ea2b6dc0b5a3d4c8b019fb364711c35f67)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T20:31:07Z
- **提交信息**: [Refactor] disaggregation: Centralize decode preallocation demand and capacity checks (#60927)

### [491a812](https://github.com/sgl-project/sglang/commit/491a8120f8d7ec8a2647f391233e789780484ff6)

- **作者**: mvbakulin
- **时间**: 2026-12-23T18:43:36Z
- **提交信息**: [Feat] [NPU] Indexer: Add support for MXFP4/MXFP8 quantization (#60545)

### [34a2721](https://github.com/sgl-project/sglang/commit/34a2721af9f3104a1acdb57d714d85207988ec0d)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-23T16:28:03Z
- **提交信息**: [Perf] diffusion/t5: Fuse UMT5 encoder ops and batch CFG text encoding (#60906)

### [5f22641](https://github.com/sgl-project/sglang/commit/5f22641d72509fa1dad3dbaeef1b89c842c56261)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-23T16:19:07Z
- **提交信息**: [Perf] diffusion/qwen-image: Pause GC during BCG capture and fuse Qwen-Image-2.1 gated residual LayerNorm (#60900)

### [8fbe512](https://github.com/sgl-project/sglang/commit/8fbe512ff2a2a995d7c9b01970ae3e7604d32ae5)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-23T15:49:50Z
- **提交信息**: [Perf] diffusion/wan22: Fit dual-expert Wan2.2 14B in 80 GiB GPUs in speed mode without quality loss (#60901)

### [7406fe3](https://github.com/sgl-project/sglang/commit/7406fe3ca58e3439d20be85478efcad6eec89b37)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-23T15:16:39Z
- **提交信息**: [Perf] diffusion/minimax-h3: Optimize SM100 QK-Norm+RoPE and CuTe-DSL zero-copy attention (#60899)

### [b839362](https://github.com/sgl-project/sglang/commit/b83936215a8bf46504b586a924d72570af51ed1e)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-23T15:07:30Z
- **提交信息**: [Perf] [SM100] diffusion/vae: Enable in-place vectorized conv-bias epilogue on SM100+ KL VAEs (#60914)

### [f1377cc](https://github.com/sgl-project/sglang/commit/f1377cc04840c494313025f803a6895faa865c0b)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-23T14:28:06Z
- **提交信息**: [Perf] diffusion/ulysses: Parallelize multi-peer IPC copy streams, unify Triton gather, and serialize SM103 attention (#60903)

### [7a3c46d](https://github.com/sgl-project/sglang/commit/7a3c46d4566cd54c8239396414777eed194df1db)

- **作者**: Mick
- **时间**: 2026-12-23T13:42:49Z
- **提交信息**: [Fix] diffusion/nomas: Match PixelUMM MRoPE rounding and share lazy compilation (#58857)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [87de671](https://github.com/sgl-project/sglang/commit/87de671f09f08d4d74ceb08a63773df95606a902)

- **作者**: chenxb002
- **时间**: 2026-12-23T13:42:35Z
- **提交信息**: [Feat] [MLU] speculative: Support speculative decoding (#56749)

### [a75b22c](https://github.com/sgl-project/sglang/commit/a75b22ce225defa675fdb1bbc44a8ab665cff96b)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-23T13:32:54Z
- **提交信息**: [Doc] cookbook: Add GLM-5.4 recipes for NVIDIA, AMD, TPU7x, and T-HEAD Zhenwu PPU (#60943)

### [4f72fe1](https://github.com/sgl-project/sglang/commit/4f72fe1cb4bb90901efab60d61f0c83cf0f775b4)

- **作者**: QIUYU_SERA
- **时间**: 2026-12-23T13:20:06Z
- **提交信息**: [Fix] benchmark: Aggregate adaptive speculative acceptance length by verify steps (#58374)

Co-authored-by: cherry2823 <xqy18062407445@163.com>
Co-authored-by: yingtongni-svg <267240829+yingtongni-svg@users.noreply.github.com>

### [2a264bb](https://github.com/sgl-project/sglang/commit/2a264bbd3738f2bbe932f9f131d4f3802a5a85b7)

- **作者**: XinyuanXie
- **时间**: 2026-12-23T13:15:16Z
- **提交信息**: [Fix] diffusion: route FP32 rotary inputs away from FlashInfer (#58263)

Signed-off-by: satsuki2486441738 <71916484+satsuki2486441738@users.noreply.github.com>

### [eea50ce](https://github.com/sgl-project/sglang/commit/eea50cec2139bf20f130fd810a0c0f136127a422)

- **作者**: Devashish Lal
- **时间**: 2026-12-23T13:14:58Z
- **提交信息**: [Feat] megakernel: Select providers for out-of-tree platforms (#53202)

### [9514cc4](https://github.com/sgl-project/sglang/commit/9514cc4fbcb77e11d05737715c506698810eb912)

- **作者**: Serim Jang
- **时间**: 2026-12-23T13:07:27Z
- **提交信息**: [Fix] embedding_gemma2: Remap multimodal placeholders without a data-dependent branch (#55551)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [9c258ec](https://github.com/sgl-project/sglang/commit/9c258ec67ed5fc63e74ab584beb5eb5a411f6391)

- **作者**: Martin Karp
- **时间**: 2026-12-23T13:06:18Z
- **提交信息**: [Perf] model-executor: Skip tensor copies when no padding is needed (#54110)

Co-authored-by: Martin Karp <karp@fb.com>
Co-authored-by: Devashish Lal <devashish.lal@radixark.ai>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [6f2890c](https://github.com/sgl-project/sglang/commit/6f2890c1ef5c61f95b1e9c65ab6d5abe77eec45f)

- **作者**: shun8686
- **时间**: 2026-12-23T12:54:12Z
- **提交信息**: [CI] [NPU] test: Preserve sys.modules when stubbing FP8 KV test kernels (#60924)

### [a5a652e](https://github.com/sgl-project/sglang/commit/a5a652eefff36150465eccbeebd490d4aea1fdfe)

- **作者**: pllimax
- **时间**: 2026-12-23T12:21:59Z
- **提交信息**: [Test] [NPU] glm5.3-flash: drop TORCH_TRANSFER_TO_NPU (#60829)

### [382095e](https://github.com/sgl-project/sglang/commit/382095efa6aafa5607e92d7794b65e8da02e27e0)

- **作者**: shun8686
- **时间**: 2026-12-23T12:08:12Z
- **提交信息**: [CI] [NPU] workflow: Harden full-test/nightly pipeline gates, concurrency and dataset prep (#60918)

### [9dd51fd](https://github.com/sgl-project/sglang/commit/9dd51fd9767171e241c66fad03adb186560babaf)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T11:05:08Z
- **提交信息**: [Fix] ci: Restore test collection for the weekly streaming force-miss cases (#60893)

### [f2671a7](https://github.com/sgl-project/sglang/commit/f2671a77bd8084ec6452902969b4958ee6948004)

- **作者**: shun8686
- **时间**: 2026-12-23T10:16:37Z
- **提交信息**: [CI] [NPU] full-test: support testing image sglang or a specified ref (#60862)

### [cd14193](https://github.com/sgl-project/sglang/commit/cd14193b2ebbadf945fb01d6cc89a93b1a089585)

- **作者**: Bingxu Chen
- **时间**: 2026-12-23T10:14:30Z
- **提交信息**: [CI] [AMD] ci: Run the disaggregation PR job on MI325 runners too (#60436)

Co-authored-by: Michael <13900043+michaelzhang-ai@users.noreply.github.com>

### [c3050b9](https://github.com/sgl-project/sglang/commit/c3050b9fd26f4f1b248f194aee74b419c0e69e4b)

- **作者**: Mark Saroufim
- **时间**: 2026-12-23T10:06:14Z
- **提交信息**: [Fix] dsa: Deterministic DSA silent incorrectness fix (#59563)

### [94ebbbf](https://github.com/sgl-project/sglang/commit/94ebbbf73056ee80b17fceef5374c44913e2b84e)

- **作者**: mqhc2020
- **时间**: 2026-12-23T10:05:54Z
- **提交信息**: [Perf] [AMD] attention: Switch MLA decode to Aiter on gfx1250 (#47193)

Co-authored-by: sogalin_codegen <39478626+sogalin@users.noreply.github.com>

### [ee2f7f1](https://github.com/sgl-project/sglang/commit/ee2f7f12a7580a1aa145a1635f2cb1058424b9d2)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:20:10Z
- **提交信息**: [Fix] session: Resume streaming turns only from readable state and KV (#60702)

### [dc0d60c](https://github.com/sgl-project/sglang/commit/dc0d60c9e9c839ee8b8e7db946542bbc2d812257)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:19:33Z
- **提交信息**: [Fix] dflash: Stop attention eviction at grammar termination (#60701)

### [c014d31](https://github.com/sgl-project/sglang/commit/c014d3167e319ce6342b9901ff85447d85cc1251)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:18:57Z
- **提交信息**: [Fix] mem_cache: Invalidate overwritten checkpoints and reset reused replay cursors (#60700)

### [f68e63e](https://github.com/sgl-project/sglang/commit/f68e63eec9659d04833f20455d7ef669dd80b057)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:18:19Z
- **提交信息**: [Fix] mem_cache: Reapply the SWA replay limit after a streaming prefix miss (#60699)

### [b9cae35](https://github.com/sgl-project/sglang/commit/b9cae354443a32c694e1188a83afa681899f4eaa)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:17:42Z
- **提交信息**: [Fix] session: Preserve parked rows until prefill admission accepts a private hit (#60698)

### [655d7cd](https://github.com/sgl-project/sglang/commit/655d7cd18adb4b1fac3541cfb7e260075a359921)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:17:05Z
- **提交信息**: [Refactor] session: Separate streaming prefix selection from row mutation (#60697)

### [eeb5a9e](https://github.com/sgl-project/sglang/commit/eeb5a9e2a913caff8cacac814f5cedc10f316f29)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:16:27Z
- **提交信息**: [Refactor] session: Track parked streaming prefixes separately from live rows (#60696)

### [e68d0f5](https://github.com/sgl-project/sglang/commit/e68d0f5e06a0e1011a2044b0a57517279856d07d)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:15:51Z
- **提交信息**: [Refactor] prefill: Price each selected write once for admission and reservation (#60695)

### [e72470c](https://github.com/sgl-project/sglang/commit/e72470c3b42ba43e9725e40e28bd6974936d2902)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T09:10:18Z
- **提交信息**: [Fix] session: Keep streaming turns private through retraction (#60694)

### [0d07f7b](https://github.com/sgl-project/sglang/commit/0d07f7bc315a9a45e8d27b736c1d5f4d0c7c18dd)

- **作者**: SeaAsters
- **时间**: 2026-12-23T08:56:39Z
- **提交信息**: [Fix] [NPU] moe: Fix NZ w13 weight corruption during flattened bucket updates (#51232)

Signed-off-by: SeaAsters <keine214@qq.com>
Co-authored-by: SeaAsters <SeaAsters@users.noreply.github.com>

### [4a7c0a2](https://github.com/sgl-project/sglang/commit/4a7c0a2eb626b3f25013c917b48580d9f4ea6963)

- **作者**: Khoa Pham
- **时间**: 2026-12-23T08:52:03Z
- **提交信息**: [Fix] pp: Relay multimodal embeddings to the speculative draft during prefill (#60800)

### [234fe5c](https://github.com/sgl-project/sglang/commit/234fe5c44d28906e7d4f6c1a8610c98d4b840c22)

- **作者**: Thomas Wang
- **时间**: 2026-12-23T08:51:53Z
- **提交信息**: [Perf] [AMD] muse-spark: Use balanced full-attention verify from 3 requests (#60823)

### [e3bd429](https://github.com/sgl-project/sglang/commit/e3bd42958efb9f5c845379cb425b1100eca2a48e)

- **作者**: Thomas Wang
- **时间**: 2026-12-23T08:50:54Z
- **提交信息**: [Doc] eplb: Document --disable-flash-rebalance (#60836)

### [a10d41c](https://github.com/sgl-project/sglang/commit/a10d41caf25fe5c320e7422e5df7d4e3f28e9c29)

- **作者**: Shunkangz
- **时间**: 2026-12-23T08:31:21Z
- **提交信息**: [Refactor] WeightCache: Compose SnapshotLoader with pluggable sources and publishers and implement VMM transport (#60004)

Signed-off-by: shunkangz <182541032+Shunkangz@users.noreply.github.com>

### [685d644](https://github.com/sgl-project/sglang/commit/685d644f08029e430733bcb690c6a76f43ccc927)

- **作者**: Артем Савкин
- **时间**: 2026-12-23T08:23:06Z
- **提交信息**: [Feat] [NPU] moe: Support A5 W4A4 in native MegaMoE with 1M context (#48923)

Signed-off-by: OrangeRedeng <sae.20@bk.ru>

### [cf92190](https://github.com/sgl-project/sglang/commit/cf9219042967479c0d186a7b03b4f90371b000be)

- **作者**: Junlin Wu
- **时间**: 2026-12-23T08:13:37Z
- **提交信息**: [Fix] [NPU] gdn: :bug: Resolve BF16 SSM state dtype for speculative verify (#40419)

### [d9b007a](https://github.com/sgl-project/sglang/commit/d9b007aaf02cb6a7c9fa25077d869ab62bd9aeb1)

- **作者**: shun8686
- **时间**: 2026-12-23T08:05:54Z
- **提交信息**: [CI] [NPU] test: Enable HiSparse for GLM-5.3 PCP accuracy case (#60751)

### [66a6ba2](https://github.com/sgl-project/sglang/commit/66a6ba244a6a75d05874ad592d6c3d7d85e57041)

- **作者**: Zheng Duan
- **时间**: 2026-12-23T08:03:28Z
- **提交信息**: [Feat] mem_cache: Read KV pages from a peer engine over NVLink (#49474)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>
Co-authored-by: hzh0425 <hzh0425@apache.org>

### [f66ee99](https://github.com/sgl-project/sglang/commit/f66ee99e062c4b6fc58ff88c603e5a326987b393)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T07:56:19Z
- **提交信息**: [Fix] mxfp4: Default HPC-Ops to disabled when tests bypass initialization (#60825)

### [e78cb00](https://github.com/sgl-project/sglang/commit/e78cb0089ef68a8bcee78c804af302beec69adfe)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T07:55:33Z
- **提交信息**: [Test] mem_cache: Update Mooncake registration fixture for post-capture sizing (#60826)

### [215710f](https://github.com/sgl-project/sglang/commit/215710f142d1b4e64bd996da585a7fbb824469e9)

- **作者**: Ruiyan Ma
- **时间**: 2026-12-23T07:24:49Z
- **提交信息**: [Fix] simulator: Preserve CP, DCP, attention DP and EP layouts and correct PP timing (#58780)

### [6af471f](https://github.com/sgl-project/sglang/commit/6af471fbb8a6767fa7a95635409f91aa2b5c9c6f)

- **作者**: Wenqi Zhang
- **时间**: 2026-12-23T07:08:19Z
- **提交信息**: [Fix] quantization: Default ModelOpt packed_modules_mapping to an empty dict (#56868)

Co-authored-by: Wenqi Zhang <330205812@users.noreply.github.com>

### [b3c5eba](https://github.com/sgl-project/sglang/commit/b3c5eba122795312cb3d3f2f1ca4807d316f9e16)

- **作者**: yz-wqf
- **时间**: 2026-12-23T07:07:42Z
- **提交信息**: [Perf] eplb: FlashRebalance — fuse expert weight copies and pipeline peer-grouped transfers (#59322)

Signed-off-by: yz-wqf <qingfu.wei@radixark.ai>

### [1873f19](https://github.com/sgl-project/sglang/commit/1873f194aa60c1045a1e8a6fd0fcb9b9e5a65174)

- **作者**: blzheng
- **时间**: 2026-12-23T06:55:08Z
- **提交信息**: [Feat] [Intel] cpu: Add W8A8 FP8 GEMM and linear path (#55170)

Co-authored-by: Jiang, Yanbing <yanbing.jiang@intel.com>
Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [58672d6](https://github.com/sgl-project/sglang/commit/58672d6cf09a78a59067529e6deb1b761ba61d72)

- **作者**: Butterfingrz
- **时间**: 2026-12-23T06:53:41Z
- **提交信息**: [Fix] [SM120] diffusion: Fix Vidu S3 INT8 weight_scale layout and enable TP fused SwiGLU (#56439)

Signed-off-by: 13524387014@163.com

### [a20ac2a](https://github.com/sgl-project/sglang/commit/a20ac2abbc53b382940ce57129fb4b914be65c96)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T06:50:39Z
- **提交信息**: [Fix] docs: Preserve responsive homepage blog cards during LMSYS sync (#60816)

### [78ab168](https://github.com/sgl-project/sglang/commit/78ab16867e5204cacb54a55471b6625443b57e15)

- **作者**: Cao E
- **时间**: 2026-12-23T06:48:13Z
- **提交信息**: [Fix] [XPU] graph: Complete prefill full/breakable graph and context-aware decode graph support on XPU (#60234)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [ce6bdd8](https://github.com/sgl-project/sglang/commit/ce6bdd8f81102b94b99f4023da4e6db184477971)

- **作者**: acoier
- **时间**: 2026-12-23T06:46:50Z
- **提交信息**: [Doc] [NPU] cookbook: Add Ascend A3 deployment scenarios for DeepSeek-v3.2 (#49167)

### [de66ce8](https://github.com/sgl-project/sglang/commit/de66ce896fb04706b9d6a598df07df790adf26da)

- **作者**: Puyan Lotfi
- **时间**: 2026-12-23T06:43:06Z
- **提交信息**: [Perf] [AMD] muse-spark: Fuse the split-K QKV and router/pooler GEMMs, add a TLX all-reduce, and TLX attention for full layers (#55498)

### [2a77a21](https://github.com/sgl-project/sglang/commit/2a77a21ef126e18d558970704f5f5c15cfad35f7)

- **作者**: Haizhu Zhou
- **时间**: 2026-12-23T06:38:15Z
- **提交信息**: [Fix] simulator: Improve attention-DP latency prediction for uneven r… (#58772)

### [240374c](https://github.com/sgl-project/sglang/commit/240374c95ca13c012c749ce25e66779474a2f12e)

- **作者**: chenxb002
- **时间**: 2026-12-23T06:35:59Z
- **提交信息**: [Feat] [MLU] sampling: Support native sampling and speculative verification (#57984)

### [d072a2c](https://github.com/sgl-project/sglang/commit/d072a2c3ac95cc2f2ff96f371bc6d3cb2eef5447)

- **作者**: Cheng Wan
- **时间**: 2026-12-23T06:10:03Z
- **提交信息**: [Fix] hicache: Import is_cuda for the page-first write-back stream test (#60805)

### [bd8dc0c](https://github.com/sgl-project/sglang/commit/bd8dc0cf59f8767449105fadecfee4bfdddd8879)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-23T06:08:41Z
- **提交信息**: [Fix] disaggregation: Allow replicated draft KV rings across attention TP sizes (#60118)

### [0fafbac](https://github.com/sgl-project/sglang/commit/0fafbacb2e4e02e2c1f8e7437bb6a73087e195f2)

- **作者**: Jessica Zhong
- **时间**: 2026-12-23T05:43:49Z
- **提交信息**: [Feat] models: Public attention-layer lookup, FA kernel hooks and page-major backend registration for external models (#49681)

Co-authored-by: bz f <bzf0654@gmail.com>
Co-authored-by: Zhichenzzz <zczeng@uw.edu>

### [80539a3](https://github.com/sgl-project/sglang/commit/80539a3c97d655874fbdc577f74ae32d938f3e42)

- **作者**: tianyu-l
- **时间**: 2026-12-23T05:34:53Z
- **提交信息**: [Fix] scheduler: Support return_logprob with mixed chunked prefill (#48627)

Co-authored-by: Zhichenzzz <zczeng@uw.edu>

### [9a418b1](https://github.com/sgl-project/sglang/commit/9a418b13ca7d09b3c3f2c52f97f77265eee1665c)

- **作者**: Jessica Zhong
- **时间**: 2026-12-23T05:34:47Z
- **提交信息**: [Feat] scheduler: in-process output sink (#49667)

Co-authored-by: Zhichenzzz <zczeng@uw.edu>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [dc5c3d6](https://github.com/sgl-project/sglang/commit/dc5c3d6cfcb072338d2e2ad63adf7d961f89ab84)

- **作者**: prassu017
- **时间**: 2026-12-23T05:34:42Z
- **提交信息**: [Fix] mem_cache: Pass v_head_dim to the hybrid linear full-attention pool (#48471)

Co-authored-by: Zhichenzzz <zczeng@uw.edu>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [0103c5e](https://github.com/sgl-project/sglang/commit/0103c5ed1ac25c24fd8507c853c458c278a78306)

- **作者**: Parachute
- **时间**: 2026-12-23T04:22:05Z
- **提交信息**: [Feat] moe: Add Mooncake Elastic EP scale-down and fault polling support (#58644)

### [c74f8ed](https://github.com/sgl-project/sglang/commit/c74f8ed0f5ae1b63d6207a1ad274ff438373370a)

- **作者**: vstone-w
- **时间**: 2026-12-23T04:13:12Z
- **提交信息**: [Feat] [NPU] deepseek-v4.1: Support encoder and decoder SWA bounded replay for A5 (#53720)

### [735a02c](https://github.com/sgl-project/sglang/commit/735a02ceebb366b1d94d819656b77b6bb487e4b5)

- **作者**: Yunwei Li
- **时间**: 2026-12-23T03:32:06Z
- **提交信息**: [Fix] spec: Keep wide_row_softmax_triton finite when a 4096-column block is all -inf (#55692)

Co-authored-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [a3d08f2](https://github.com/sgl-project/sglang/commit/a3d08f2b34a0126ef3af3a2653f47f84d746b6af)

- **作者**: CrazyCoder
- **时间**: 2026-12-23T03:31:23Z
- **提交信息**: [Perf] moe: Fuse SiLU+mul and FP8 group quantization in DeepGEMM contiguous runner (#56503)

### [2e49002](https://github.com/sgl-project/sglang/commit/2e490027ad4c0dedd209d171c286bc967eeba3f8)

- **作者**: goldenfox2025
- **时间**: 2026-12-23T03:31:14Z
- **提交信息**: [Fix] moe: Spread round-robin expert_rotation evenly across local experts (#55972)

### [acde56d](https://github.com/sgl-project/sglang/commit/acde56d246fd49950a662342e0bab1d63b3fa8ec)

- **作者**: Sun lnke
- **时间**: 2026-12-23T03:31:07Z
- **提交信息**: [Fix] [NVIDIA] hicache: Fix CUDA 12/13 ABI dispatch and legacy stream guard in staged write-back (#57604)

### [89ad7f3](https://github.com/sgl-project/sglang/commit/89ad7f3b96e67874564d07e4589fc450ecd3b668)

- **作者**: Peng Lu
- **时间**: 2026-12-23T03:30:59Z
- **提交信息**: [Fix] diffusion: Preserve profiling options for multipart video requests (#57312)

Co-authored-by: lupeng <lu.penga@h3c.com>

### [e22426a](https://github.com/sgl-project/sglang/commit/e22426adb31328d410a9ced312579bd7812318a3)

- **作者**: Wes
- **时间**: 2026-12-23T03:30:00Z
- **提交信息**: [Fix] multimodal_gen: Fix false dynamic batch split errors on non-output ranks (#57477)

Co-authored-by: wes-lyu <294033513+wes-lyu@users.noreply.github.com>

### [dca2c40](https://github.com/sgl-project/sglang/commit/dca2c40d00c25c281e54eb8ae02d361a9a89d6fb)

- **作者**: sglang-bot
- **时间**: 2026-12-23T03:28:29Z
- **提交信息**: [Doc] blogs: Sync LMSYS SGLang blog cards (#58885)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [4264fa1](https://github.com/sgl-project/sglang/commit/4264fa115ce413a8b5096e8d1afad5f9c8206878)

- **作者**: Mick
- **时间**: 2026-12-23T03:26:12Z
- **提交信息**: [Refactor] diffusion: Share exact-shape BCG prompt handling (#58841)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d802fc4](https://github.com/sgl-project/sglang/commit/d802fc4256fbc47b8856c310ae112fb45e1df2cb)

- **作者**: Mick
- **时间**: 2026-12-23T03:25:46Z
- **提交信息**: [Fix] diffusion/vae: Refresh folded weights on checkpoint reload and move them with the decoder (#58843)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [02b2460](https://github.com/sgl-project/sglang/commit/02b2460741a6ab4bcb1a2655ca1ea9df3d9d705a)

- **作者**: dini-decagon
- **时间**: 2026-12-23T03:24:09Z
- **提交信息**: [Fix] model_loader: Filter format-specific extra_config keys on draft load_format override (#57623)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>

### [64c0522](https://github.com/sgl-project/sglang/commit/64c0522936ab1dbf41415ebe8e91c97716dda2db)

- **作者**: LeiYang
- **时间**: 2026-12-23T03:05:46Z
- **提交信息**: [Fix] sgl_kernel: Guard empty batches and 16-byte pointer alignment (#57040)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>

### [abf7e82](https://github.com/sgl-project/sglang/commit/abf7e829eef0a728f10620cfcb03aa9c1f7107bd)

- **作者**: Miles (TsungWei) Chin
- **时间**: 2026-12-23T02:56:30Z
- **提交信息**: [Feat] kv-events: Add an optional snapshot endpoint to ZmqEventPublisher (#54706)

### [67121d9](https://github.com/sgl-project/sglang/commit/67121d9b887809830da3cd314fcf04f635f80d2b)

- **作者**: AMRUTHA M
- **时间**: 2026-12-23T02:45:51Z
- **提交信息**: [CI] [Intel] xpu: Install the tracing extra and fix test_standard_dispatcher on XPU hosts (#58392)

### [999e80d](https://github.com/sgl-project/sglang/commit/999e80d4530dcba71d4591ecff4f3f8da9146d83)

- **作者**: lizhongliang1031
- **时间**: 2026-12-23T02:45:08Z
- **提交信息**: [Perf] [NVIDIA] gemm: Add tuned NVIDIA B300 SXM6 AC block-FP8 GEMM configs (#60632)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [b0903a0](https://github.com/sgl-project/sglang/commit/b0903a07e48608edda22af98b8d9535fffed9462)

- **作者**: Ryn Wang
- **时间**: 2026-12-23T02:45:00Z
- **提交信息**: [Feat] [NVIDIA] moe/hpc_ops: Support SM120 W8A8 and W4A8 MoE via HPC-Ops fuse_moe_mxfp8 (#57991)

Signed-off-by: rynnwang <rynnwang@tencent.com>

### [408bbed](https://github.com/sgl-project/sglang/commit/408bbed89a87d26ee48bd6b9cc71c033b4c1ade4)

- **作者**: lizhongliang1031
- **时间**: 2026-12-23T02:44:20Z
- **提交信息**: [Perf] pooler: Use Triton segmented mean pooling on CUDA to avoid O(N*H) cumsum (#60608)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [6f913dd](https://github.com/sgl-project/sglang/commit/6f913ddea1490e95895016bf68feb0933ec6c01c)

- **作者**: lizhongliang1031
- **时间**: 2026-12-23T02:44:14Z
- **提交信息**: [Perf] [NVIDIA] moe: Add tuned NVIDIA B300 SXM6 AC block-FP8 Triton 3.9.0 MoE configs (#60640)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [416e858](https://github.com/sgl-project/sglang/commit/416e858a7be055fe75be746c928981e2deec2df5)

- **作者**: Ma Mingfei
- **时间**: 2026-12-23T02:21:17Z
- **提交信息**: [Feat] [Intel] GLM-5.3-Flash: [6/N] Support arbitrary num_experts and optimize CPU MoE top-k kernels (#60438)

### [1bbb82a](https://github.com/sgl-project/sglang/commit/1bbb82aa63c874e8399e474797fab7fd532b28e8)

- **作者**: Ma Mingfei
- **时间**: 2026-12-23T02:14:43Z
- **提交信息**: [Feat] [Intel] GLM-5.3-Flash: [5/N] Support KDA prefill and optimize GDN/KDA on CPU (#60096)

### [511e5c9](https://github.com/sgl-project/sglang/commit/511e5c9f809ae66c0ee70c7860cf203526b2f9f8)

- **作者**: chx96642264
- **时间**: 2026-12-23T01:24:31Z
- **提交信息**: [Feat] [NPU] GLM-5.3-Flash: Add model support and route DSA attention path on Ascend (#57060)

### [e44ddda](https://github.com/sgl-project/sglang/commit/e44ddda9297f2a9389aac27dfe3c84ecf1fc2133)

- **作者**: Ma Mingfei
- **时间**: 2026-12-23T01:13:04Z
- **提交信息**: [Feat] [Intel] GLM-5.3-Flash: [3/N] Add silu_and_mul_clamp (#54950)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [97630f1](https://github.com/sgl-project/sglang/commit/97630f179649573a7147d288467abb881b3635a5)

- **作者**: metamergebot
- **时间**: 2026-12-23T01:07:34Z
- **提交信息**: [Feat] scheduler: Carry a per-rank extension word through the MLP-sync gather (#60646)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: hanming-lu <hanming-lu@users.noreply.github.com>

### [0e0237a](https://github.com/sgl-project/sglang/commit/0e0237a7f940aedc01f01eae7166cd8c041a0798)

- **作者**: Yuwei An
- **时间**: 2026-12-23T01:06:38Z
- **提交信息**: [Fix] mem_cache: Fix post-capture MLA backed views and enable auto KV sizing in DeepSeek-V3 FP4 MTP test (#60659)

### [1d810a1](https://github.com/sgl-project/sglang/commit/1d810a1edfb55b0ab48c3764cf7c1e562ac6bc5c)

- **作者**: Shangming Cai
- **时间**: 2026-12-23T00:45:14Z
- **提交信息**: [Test] tracing: Register Perfetto converter regressions in the CPU unit suite (#60666)

### [92c7a72](https://github.com/sgl-project/sglang/commit/92c7a7286906f38fe3cf8c935313dc3a6d76912b)

- **作者**: Wenkai Du
- **时间**: 2026-12-23T00:14:20Z
- **提交信息**: [Perf] [AMD] carv2: Tune for gfx1250 partition pairs and make it the default there (#56838)

Co-authored-by: hubertlu-tw <hubertlu-tw@users.noreply.github.com>
Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: Hubert Lu <Hubert.Lu@amd.com>

### [5aff33c](https://github.com/sgl-project/sglang/commit/5aff33ce75b12134055466ba607cb056ad8ed855)

- **作者**: YuanXiang Zhou
- **时间**: 2026-12-23T00:02:23Z
- **提交信息**: [Fix] tracing: Handle partial OTEL requests and missing event attributes in Perfetto conversion (#55365)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-24
**监控日期**: 2026-12-23
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1324
- **最后更新**: 2026-12-24T01:41:38Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-24
**监控日期**: 2026-12-23
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99439
- **最后更新**: 2026-12-24T02:42:47Z

## 提交统计

- **昨日提交总数**: 95
- **提交者数量**: 59
- **主要提交者**: Sage, Xin Yang, Guan-Ming Chiu

## AI分析总结

# vLLM 昨日提交综合分析（共 95 条提交）

## 1. 主要更新类型

昨日提交大致分为六类：Rust Frontend 迭代（约 19 条，占比最高）、KV Offload/KV Connector 加固（约 16 条）、Bug 修复（约 35 条）、性能优化（约 15 条）、平台与模型适配（ROCm/AMD、Intel XPU、Blackwell 合计约 10 条），以及构建、CI 与文档治理。

## 2. 关键变更点与项目方向

- **Rust Frontend 成为主战场**：涵盖 Responses API 消息阶段标注、`tool_choice` 约束、消息工具声明重构、reasoning_effort 回退、多模态占位符处理、ORCA 负载指标头等，并新增多模态输入对比 CI。项目正把 Rust 前端打磨为与 Python 前端对齐的生产就绪 API 层。
- **KV Offload 持续深化**：从启动时非法配置拒绝、msgpack 类型往返测试，到 P2P ZMQ 连接隔离、部分加载失败后缀重算、滑动窗口 CPU 块事件、直接文件系统 miss 后跳过后续 rank，以及请求上下文精简、CPU 管理器 pin 预留、R-SWA 块 ID 清零与内存屏障、缓存重置时丢弃排队查询，子系统正从"能用"走向"健壮可运维"。
- **Blackwell 稳定性攻坚**：修复 CuTeDSL/tcgen05 内核中的 mbarrier 竞态、TMEM 越界陷阱及 wait 指令缺失，并通过"propagate TMEM base"抽象新硬件指令生命周期，是保障新硬件可用性的核心工作。
- **性能优化**：FlashInfer 低延迟 MXFP8 GEMM（M ≤ 8）、Mistral5 SM103 Triton 调优与融合 routed-expert AR+RMSNorm、Humming 输入量化融合激活、B200/B300 上 FlashInfer MoE 策略调整、Muse Glimmer 1.5 NVFP4 于 MI355X、序列并行（XPU）、LoRA MoE 内核对齐加载、瘦 GEMM 计划、DAG spec decode 小 batch CUDA Graph、MoRI-IO 流水线并行后端与可选 prefill 准入。
- **多模态扩展**：`mm_device_do_normalize` 适配 HyperCLOVA X V2、ColVBERT 系列，像素类型校验与 PaddleOCR-VL 编码器 CUDA Graph 加速。
- **工程治理**：算子整合（CUDA/ROCm MoE 统一到 `vllm._C`、XPU 算子归位公共路径）、Torch 链接精简、FlashMLA 扩展合并、CUDA 架构选择统一到 `cmake/cuda.cmake`、CODEOWNERS 职责明确，以及大量 flaky 测试修复。

## 3. 对项目的影响与潜在意义

可靠性方面，Blackwell 内核竞态与 KV Offload 边界修复显著降低生产环境挂起与数据错误风险；性能方面，内核级调优与 CUDA Graph 覆盖扩展共同支撑更低延迟与更高吞吐；成本方面，KV Offload 成熟化支撑分层存储省钱路径；门槛方面，多平台与新模型覆盖、构建整合降低使用与贡献难度。批不变性在 CUDA 上补齐 all_reduce 回退并固定 Inductor 内核配置，强化确定性推理。投机解码与 KV 缓存的耦合（draft attention 本地命中对齐、Mooncake 规范驱动 TP 切片）成为需要持续关注的架构边界。

## 4. 值得关注的技术点

AI 深度参与开发是显著特征：绝大多数提交带有 `vllm-agent` 或 Claude/Cursor/Codex 共同署名，协作式 AI 工程已成常态工作流，其质量与审阅模式值得业界观察。此外，MoRI-IO 的 prefill 准入调度、tcgen05 生命周期抽象、Inductor 编译确定性，以及投机解码测试共享化（EAGLE/MTP/speculator 共用参考比较），都是技术深度较高的细节。

## 5. 结合项目背景的整体判断

对照 README"简单、快速、廉价的 LLM 服务"愿景，昨日提交在三个维度同步推进：**fast** 体现为 Blackwell/MoE/量化内核优化，**cheap** 体现为 KV Offload 子系统成熟化，**easy** 体现为构建整合、CI 完善与多模态广覆盖。总体而言，vLLM 已从功能驱动的快速迭代期，进入功能、性能、可运维性与多平台并重的成熟化阶段，正为大规模生产部署奠定基础，其 AI 协作开发模式本身也构成了对开源工程实践的示范。

## 详细提交记录

### [ae8da82](https://github.com/vllm-project/vllm/commit/ae8da82e94a485c85f0cf3fa6baefc18d2d2a649)

- **作者**: Johnson
- **时间**: 2026-12-23T23:43:20Z
- **提交信息**: [Perf] Use FlashInfer's low-latency MXFP8 GEMM for M <= 8 in the CuTe-DSL linear (#73431)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [06c84a7](https://github.com/vllm-project/vllm/commit/06c84a7be2b47a9f0602379de6d1d714d00be755)

- **作者**: Raj Joshi
- **时间**: 2026-12-23T22:47:56Z
- **提交信息**: [Feat][ROCm] Implement get_all_gpu_pci_bus_ids for ROCm platform (#76539)

Signed-off-by: Raj Joshi <rajjoshi@redhat.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [5e2296e](https://github.com/vllm-project/vllm/commit/5e2296e447b9d076b231f87bc788b67ca693d271)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-23T19:07:39Z
- **提交信息**: [Perf][Mistral5] SM103 Triton tuning, fused routed-expert AR+RMSNorm, and GDP MTP verify glue (#76066)

Signed-off-by: Nicolò Lucchesi <nicolo.lucchesi@mistral.ai>
Co-authored-by: mistral-mars-agent[bot] <348723618+mistral-mars-agent[bot]@users.noreply.github.com>
Co-authored-by: Mickaël Seznec <mickael@mistral.ai>
Co-authored-by: Patryk Saffer <patryk.saffer@mistral.ai>
Co-authored-by: Xuanyu Zhang <xuanyu.zhang@mistral.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8f9beed](https://github.com/vllm-project/vllm/commit/8f9beed7d29f0e30a990f9e78c5851222f46c043)

- **作者**: Mirza Halilčević
- **时间**: 2026-12-23T18:59:39Z
- **提交信息**: [Bugfix][ROCm] Keep batch lengths when building ROCM_ATTN capture metadata (#77259)

Signed-off-by: Mirza Halilcevic <mirza.halilcevic@amd.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fd6c8d4](https://github.com/vllm-project/vllm/commit/fd6c8d4df41c21177d7a7124579479d423dc3be7)

- **作者**: sssqqeer
- **时间**: 2026-12-23T18:54:10Z
- **提交信息**: [KV Offload] Test that manager boundary types round-trip through msgpack (#77236)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [72507c4](https://github.com/vllm-project/vllm/commit/72507c4eb60cebb534b718914e7575a8dfd66d7d)

- **作者**: sssqqeer
- **时间**: 2026-12-23T18:53:53Z
- **提交信息**: [Bugfix][KV Offload] Check capacity for plans that wait on queued promotions (#76928)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6b9538c](https://github.com/vllm-project/vllm/commit/6b9538c3205faa5b200469acd6e1ac3bb3eea4f3)

- **作者**: brucechen-ux
- **时间**: 2026-12-23T18:49:57Z
- **提交信息**: [Feature][Batch Invariance] Support all_reduce_batch_invariant fallback on CUDA (#73525)

Signed-off-by: Xinyuan Chen <fenchenxinyuan@foxmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [b6c8854](https://github.com/vllm-project/vllm/commit/b6c88549a01a59dba80089bbcbb517b86fe9bfee)

- **作者**: djramic
- **时间**: 2026-12-23T18:39:35Z
- **提交信息**: [ROCm][Bugfix] Fix Triton MoE warmup for NVFP4 emulation (#77215)

Signed-off-by: Djordje Ramic <djoramic@amd.com>

### [be5e05c](https://github.com/vllm-project/vllm/commit/be5e05cd507759cfc64800affc1a45e2f3bab296)

- **作者**: Or Ozeri
- **时间**: 2026-12-23T18:26:07Z
- **提交信息**: [Bugfix][KV Offload][P2P] Give each control connection its own ZMQ routing id (#74946)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [c966421](https://github.com/vllm-project/vllm/commit/c966421b26cc6fbb0bbaffdd97eaf24235f0a099)

- **作者**: alberto
- **时间**: 2026-12-23T16:58:38Z
- **提交信息**: [Perf][KV Offload] Skip the offload commit while GPU blocks cannot hold a readable hit (#75909)

Signed-off-by: Alberto Perdomo <aperdomo@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [febe10d](https://github.com/vllm-project/vllm/commit/febe10dddae52489491591ccf0ae961c5a2ca4d7)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-23T16:44:02Z
- **提交信息**: [Core][KVConnector] Migrate SimpleCPUOffload and UMBP off BlockPool (#75614)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>

### [1d8d99e](https://github.com/vllm-project/vllm/commit/1d8d99ef06418fd2d8dc3d1834187758173bb51b)

- **作者**: Zhaoyi Zhang
- **时间**: 2026-12-23T16:23:53Z
- **提交信息**: [MM][CG] Support ViT encoder CUDA Graph for Granite 4 Vision (#74973)

Signed-off-by: ZhaoyiZhang <penjon302@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [95509c1](https://github.com/vllm-project/vllm/commit/95509c1dbfde9cfde10dc9164f010bed08d654d7)

- **作者**: Aditya
- **时间**: 2026-12-23T16:23:38Z
- **提交信息**: [Test][Spec Decode] Share reference comparison across EAGLE, MTP and speculators tests (#60239)

Signed-off-by: adixg <adityaghosh2772@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [487a5a4](https://github.com/vllm-project/vllm/commit/487a5a429c46ccd8ae7411c728c87184f655111e)

- **作者**: aoshen02
- **时间**: 2026-12-23T16:01:38Z
- **提交信息**: [Doc][RL] Clarify rank-local CUDA IPC updates and cross-reference GPUWorker (#71627)

Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>

### [fbc2ff2](https://github.com/vllm-project/vllm/commit/fbc2ff24c1cc8c23c23a1482a511051053dfd4a1)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T15:55:30Z
- **提交信息**: [Rust Frontend] Build the Muse output grammar and label Muse commentary (#76246)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2bf3418](https://github.com/vllm-project/vllm/commit/2bf34183c93b11410093724ba3fc2b935a54f07c)

- **作者**: ankitgala007
- **时间**: 2026-12-23T15:24:12Z
- **提交信息**: [Bugfix] Accept a dict logging_config in EngineArgs (#72016)

Signed-off-by: Ankit Gala <204639277+ankitgala007@users.noreply.github.com>
Co-authored-by: Ankit Gala <204639277+ankitgala007@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b6b2bb7](https://github.com/vllm-project/vllm/commit/b6b2bb7732940a4adf13fcb27dc46d175ede2aff)

- **作者**: ChengYM
- **时间**: 2026-12-23T14:57:00Z
- **提交信息**: [KV Connector] MoRIIO WRITE and UMBP: range loads for hybrid KV cache models (#74817)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [194e72e](https://github.com/vllm-project/vllm/commit/194e72e244af820cea3873c792aa136ecddeb422)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T14:44:15Z
- **提交信息**: [Rust Frontend] Choose chat content format per message in `auto` mode (#77105)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [30dee1c](https://github.com/vllm-project/vllm/commit/30dee1ca13c395573f3e6e813cf60943be1565f3)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T14:43:31Z
- **提交信息**: [Rust Frontend] Declare mid-conversation `additional_tools` at their position (#75246)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [dcb5771](https://github.com/vllm-project/vllm/commit/dcb577143245154a634031c9b951d5cb567edba2)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T14:42:04Z
- **提交信息**: [Rust Frontend] Label Responses messages with `phase` and round-trip it (#76245)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c1d9eef](https://github.com/vllm-project/vllm/commit/c1d9eef4de71734046c61eb6b331b91a423532c1)

- **作者**: Valerio Giannini
- **时间**: 2026-12-23T14:09:30Z
- **提交信息**: [Model] Add Lara Mini support (#67978)

Signed-off-by: Valerio Giannini <valerio.giannini@translated.net>
Signed-off-by: ValeGian <46gianninivalerio@gmail.com>
Co-authored-by: Valerio Giannini <valerio.giannini@translated.net>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [adec3a0](https://github.com/vllm-project/vllm/commit/adec3a0fb80c9886f65727fc8e62f621ebad51c3)

- **作者**: bzsuni
- **时间**: 2026-12-23T13:58:31Z
- **提交信息**: [Feature][Rust Frontend] Support configurable retries for media URL fetches (#76243)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>

### [91fc485](https://github.com/vllm-project/vllm/commit/91fc485f41a375a231d43403461ea7991fefc954)

- **作者**: YiSheng5
- **时间**: 2026-12-23T13:53:49Z
- **提交信息**: [CI][Bugfix] Pin block_size in voxtral realtime test for XPU (#77126)

Signed-off-by: yisheng <yi.sheng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2bae952](https://github.com/vllm-project/vllm/commit/2bae952892c551d522d1cffc7f07474bfd5ae851)

- **作者**: Tianyu Guo
- **时间**: 2026-12-23T13:46:34Z
- **提交信息**: [Bugfix][EC] Release GPU storage per ECCPU encoder cache entry on eviction (#75950)

Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [65e3fb3](https://github.com/vllm-project/vllm/commit/65e3fb3084bb90f48282fb451ad2c28285c79b9d)

- **作者**: Jared Wen
- **时间**: 2026-12-23T13:43:55Z
- **提交信息**: [Recipes] Add GLM-5.4 (MXFP8) for Blackwell and AMD Instinct MI350X / MI355X (#77221)

### [5762d1d](https://github.com/vllm-project/vllm/commit/5762d1d426e21ee211a53e32a6cc165e772ee91e)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T13:39:58Z
- **提交信息**: [Rust Frontend] Keep the answer constraint on Harmony visible text for every `tool_choice` (#76244)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [57b4b14](https://github.com/vllm-project/vllm/commit/57b4b14e55fd6a51b61c74beba6d1e97af7d019f)

- **作者**: cecilwang
- **时间**: 2026-12-23T13:20:45Z
- **提交信息**: [Bugfix] Create sparse-MLA, HiSparse and aux streams outside torch's stream pool (#74126)

Signed-off-by: Sixue Wang <cecilwang95@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Vadim Gimpelson <156319763+vadiklyutiy@users.noreply.github.com>

### [d5e9504](https://github.com/vllm-project/vllm/commit/d5e95045187b980d31ad89ba23154f648daa561a)

- **作者**: Nikhil Kulkarni
- **时间**: 2026-12-23T13:11:38Z
- **提交信息**: [Transformers] Use `MMEncoderAttention` for encoders which batch images by `cu_seqlens` (#68530)

Signed-off-by: Nikhil Kulkarni <nikhilkulkarni1755@gmail.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [2a092f0](https://github.com/vllm-project/vllm/commit/2a092f0c4a7eaac187de9df62660c5cbabd1d4ab)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T11:55:11Z
- **提交信息**: [Rust Frontend] Accept `tools` on chat `system` messages (#75245)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [4a4124a](https://github.com/vllm-project/vllm/commit/4a4124adb48282e4f59d7a03835645d72fa1a96e)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-23T11:47:30Z
- **提交信息**: [KV Offload][KV Events] List the blocks of a sliding-window CPU chunk (#76556)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7dd7c37](https://github.com/vllm-project/vllm/commit/7dd7c378b2d8a6c8f66c725453758a303bc61c81)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-23T11:46:50Z
- **提交信息**: [KV Offload] Reject invalid offload options at startup (#76968)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Guan-Ming Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7ad8381](https://github.com/vllm-project/vllm/commit/7ad83818b674e94788d6d2b931c4daf009e9754d)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T11:46:13Z
- **提交信息**: [Rust Frontend] Move message tools from `ChatMessage::Developer` to a `ToolDeclaration` variant (#75591)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5461d6e](https://github.com/vllm-project/vllm/commit/5461d6e5e6c6cf708b4425988fa3954c6e01201d)

- **作者**: Dylan
- **时间**: 2026-12-23T11:45:34Z
- **提交信息**: [CI][Rust Frontend] Check multimodal inputs against the Python frontend (#76788)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8878213](https://github.com/vllm-project/vllm/commit/88782134c2b93751ef2ba9834bd5f5a82210c564)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T11:44:52Z
- **提交信息**: [Rust Frontend] Drop the duplicate message assembly in `collect_message` (#76638)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4975996](https://github.com/vllm-project/vllm/commit/497599617f12e77c7d844ab420ed99aa8e8ba7b3)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T11:44:15Z
- **提交信息**: [CI][Rust Frontend] Fix flaky handshake, port, pid file and decisions benchmark tests (#76873)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ff37fba](https://github.com/vllm-project/vllm/commit/ff37fba7032eb3feacfde85390b46f90b368c4f0)

- **作者**: Dylan
- **时间**: 2026-12-23T11:43:42Z
- **提交信息**: [Rust Frontend][gRPC] Accept raw media at already-expanded placeholders on Generate (#73097)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [62c3bfe](https://github.com/vllm-project/vllm/commit/62c3bfea93fbdd20f88506ea1be9ddcc7f6f4c3c)

- **作者**: Lantao Jin
- **时间**: 2026-12-23T11:22:39Z
- **提交信息**: [Bugfix][Spec Decode] Fail when a Qwen3.5 MTP checkpoint has no mtp.* weights (#68286)

Signed-off-by: Lantao Jin <ltjin@amazon.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2f7c9cc](https://github.com/vllm-project/vllm/commit/2f7c9ccbffc11d91c9ad83c3412c657f3e2b340b)

- **作者**: stefankoncarevic
- **时间**: 2026-12-23T11:15:04Z
- **提交信息**: [Bugfix][Test] Match EKA-1's hybrid pattern to the layer count in PP equivalence tests (#77149)

Signed-off-by: Stefan Koncarevic <stefan.koncarevic@amd.com>

### [cbf4ad9](https://github.com/vllm-project/vllm/commit/cbf4ad9817a80865de8816768009316e54c03d10)

- **作者**: liuzhenwei
- **时间**: 2026-12-23T11:04:30Z
- **提交信息**: [CI][EC] Add ECCPUConnector NIXL P2P integration test to CI (#76175)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b235aa2](https://github.com/vllm-project/vllm/commit/b235aa23daacf91ddf3a964571c94809fd4c44d9)

- **作者**: Yiming Huang
- **时间**: 2026-12-23T10:59:24Z
- **提交信息**: [Bugfix][Frontend] Offload non-streaming chat parsing from the event loop (#72817)

Signed-off-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>
Co-authored-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [de936d7](https://github.com/vllm-project/vllm/commit/de936d7bdc8eff88847997c26bfc0218d6edf62f)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-23T10:41:36Z
- **提交信息**: [KV Offload] Skip later rank paths after a direct FS miss (#77085)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Guan-Ming Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9b9cdc3](https://github.com/vllm-project/vllm/commit/9b9cdc396ba1b4d06b931bff1d4abe9a24a2c4b9)

- **作者**: Shengqi Chen
- **时间**: 2026-12-23T10:41:01Z
- **提交信息**: [Build] Consolidate CUDA and ROCm MoE operators into vllm._C (#77128)

Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [63e7119](https://github.com/vllm-project/vllm/commit/63e71198aabc0bede331cbc32fc7bbba9283d881)

- **作者**: Valerio Giannini
- **时间**: 2026-12-23T10:29:08Z
- **提交信息**: [Bugfix][GDN] Stop FlashInfer GDN prefill from leaving NaN in the shared null block (#75056)

Signed-off-by: ValeGian <46gianninivalerio@gmail.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [cb6027f](https://github.com/vllm-project/vllm/commit/cb6027f0970db3b08e360c3851285f2907ec6c24)

- **作者**: Pete Tanski
- **时间**: 2026-12-23T10:12:50Z
- **提交信息**: [CI][Test] Give test_process_exit_from_start's child process time to import vLLM (#76949)

Signed-off-by: Pete Tanski <216797+pdtgct@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [036f8bc](https://github.com/vllm-project/vllm/commit/036f8bc9583b87968a265f6dcc5576f65177ff6c)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-23T09:47:00Z
- **提交信息**: [XPU][SP] Move AgGemm/GemmRs to vllm/models/common/ops/xpu (#77075)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c05a537](https://github.com/vllm-project/vllm/commit/c05a5372de7765046b4ae10516bc052e48478d81)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T09:35:38Z
- **提交信息**: [Rust Frontend] Write grammar replay snapshots as JSON Lines (#76400)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [78fe92f](https://github.com/vllm-project/vllm/commit/78fe92fa5d2df061082004c51c59aa6c728408ae)

- **作者**: Dylan
- **时间**: 2026-12-23T09:28:11Z
- **提交信息**: [Rust Frontend][Multimodal] Send Pixtral images at their own size (#76862)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>

### [ac1fe14](https://github.com/vllm-project/vllm/commit/ac1fe1498142dc2fd0e268b4fc8687f24f314414)

- **作者**: ChengYM
- **时间**: 2026-12-23T09:12:48Z
- **提交信息**: [ROCm][PP] MoRI-IO pipeline-parallel transport backend (#68582)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [86340f4](https://github.com/vllm-project/vllm/commit/86340f4405841097e88a07aa29fa7743404fef73)

- **作者**: ChengYM
- **时间**: 2026-12-23T09:06:45Z
- **提交信息**: [KV Connector][MoRIIO] Optional prefill admission: prefill only after decode allocates (#74184)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [db502d0](https://github.com/vllm-project/vllm/commit/db502d011135cc6bfd0a54055e96cd65a9e7d516)

- **作者**: Luca Motz
- **时间**: 2026-12-23T09:03:09Z
- **提交信息**: [Bugfix][Transformers backend] Refuse layer types that would run as full attention (#76613)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b91a3b4](https://github.com/vllm-project/vllm/commit/b91a3b47c4032e737024806f68ff340c99631b39)

- **作者**: Amit Singh Bhatti
- **时间**: 2026-12-23T09:00:54Z
- **提交信息**: [Bugfix][Compile] Pin Inductor kernel configs under VLLM_BATCH_INVARIANT (#60074)

Signed-off-by: Amit Singh Bhatti <amit02093@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [04cefb6](https://github.com/vllm-project/vllm/commit/04cefb6837fa65e4f21c78484ecf61e8264b0adc)

- **作者**: AlexHuang
- **时间**: 2026-12-23T08:52:34Z
- **提交信息**: [Bugfix][KV Offload] Store a recomputed suffix after a partial load failure (#77006)

Signed-off-by: AlexHuang <alex.tech.lab@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [455d576](https://github.com/vllm-project/vllm/commit/455d576cddcae7ecec886c5a4698cc7dc50ccdd8)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T08:27:54Z
- **提交信息**: [Rust Frontend] Report ORCA `endpoint-load-metrics` headers (#75160)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [22d983a](https://github.com/vllm-project/vllm/commit/22d983a6e0e79d2b6fd092452b76ebd5352d6c8c)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T08:27:16Z
- **提交信息**: [Rust Frontend] Add a `continue_final_message` roundtrip fixture (#76787)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: ErinYin <liang.yin@daocloud.io>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a19257c](https://github.com/vllm-project/vllm/commit/a19257c10ac619767af6c1d3cbb5196abd8a5a35)

- **作者**: Bugen Zhao
- **时间**: 2026-12-23T08:25:51Z
- **提交信息**: [Rust Frontend] Fall back from `reasoning_effort="none"` on models that cannot turn reasoning off (#75518)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [74d0d71](https://github.com/vllm-project/vllm/commit/74d0d71caa453e2b60356c05babe14874c43f533)

- **作者**: Dylan
- **时间**: 2026-12-23T08:17:02Z
- **提交信息**: [Rust Frontend][Multimodal] Replace Qwen3-VL's outer video markers (#76863)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f3398ba](https://github.com/vllm-project/vllm/commit/f3398ba933a38206e8503d022fe57dc9b91de871)

- **作者**: Jee Jee Li
- **时间**: 2026-12-23T08:06:09Z
- **提交信息**: [Bugfix][Kernel] Raise shared memory limit for large top_k_per_row topK (#77076)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [aeb679f](https://github.com/vllm-project/vllm/commit/aeb679f1cb3374eb2aa283286a895e42593df73c)

- **作者**: Kai
- **时间**: 2026-12-23T07:29:17Z
- **提交信息**: [Bugfix][CustomOp] Preserve canonical op name in register_oot (#76263)

Signed-off-by: 图灵 <tuling.wk@alibaba-inc.com>
Co-authored-by: Antigravity <noreply@google.com>

### [2207526](https://github.com/vllm-project/vllm/commit/2207526e84c9ea0366242843e66a570090c3c8a5)

- **作者**: Sage
- **时间**: 2026-12-23T07:27:55Z
- **提交信息**: [Rust Frontend] Decouple prompt block hashing from engine core request (#75219)

Signed-off-by: Sage Ahrac <sagiahrak@gmail.com>
Signed-off-by: Sage <80211083+sagearc@users.noreply.github.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [b72f66b](https://github.com/vllm-project/vllm/commit/b72f66bb4b7d4f29794406070b59c34c57dcf24a)

- **作者**: Tony Lin
- **时间**: 2026-12-23T07:26:13Z
- **提交信息**: [Bugfix][Test] Fix race condition in test_multi_abort by waiting for aborted requests to generate tokens (#75737)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [9d15398](https://github.com/vllm-project/vllm/commit/9d15398b3ed9f6225da3f84166ff633b977b8f70)

- **作者**: Yichao Zhu
- **时间**: 2026-12-23T07:25:14Z
- **提交信息**: [MoRIIO] Transfer hybrid draft sliding-window KV in READ and WRITE modes (#68621)

Signed-off-by: Yichao Zhu <Yichao.Zhu@amd.com>

### [e5a133a](https://github.com/vllm-project/vllm/commit/e5a133a683aaac7ab637a530f05fd7b8da7105ec)

- **作者**: Shengqi Chen
- **时间**: 2026-12-23T07:20:27Z
- **提交信息**: [Build] Remove unnecessary Torch linkage and consolidate FlashMLA extensions (#77099)

Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0d20698](https://github.com/vllm-project/vllm/commit/0d2069896bdb0b1b648a0db36cc2692c518c67ab)

- **作者**: Thien Tran
- **时间**: 2026-12-23T07:12:15Z
- **提交信息**: [3/3][Bugfix][Perf][Blackwell] Fix Zaya SM10x attention mbarrier races and warp-wide mbar_wait (#77118)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0319509](https://github.com/vllm-project/vllm/commit/0319509b0c8cb713a14a38586a3fdf05cecfdceb)

- **作者**: Thien Tran
- **时间**: 2026-12-23T07:11:42Z
- **提交信息**: [2/3][Bugfix][Blackwell] Fix 256-col TMEM zero-base trap and missing tcgen05 wait_ld in CuTeDSL kernels (#77095)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d644876](https://github.com/vllm-project/vllm/commit/d6448767469f3e08c0e26aec2657c31faf408d19)

- **作者**: lly0571
- **时间**: 2026-12-23T06:55:02Z
- **提交信息**: [Bugfix][EPD] Declare embedding fields for Muse Glimmer (#76016)

Signed-off-by: lly0571 <lilingyu0571@163.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [05d151f](https://github.com/vllm-project/vllm/commit/05d151f055c07bb6f820f4316b6d8adf73712cba)

- **作者**: Tony Lin
- **时间**: 2026-12-23T06:45:05Z
- **提交信息**: [CI][Bugfix] Share the caller stream in SDSA DCP tests (#76994)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [2a1d0f6](https://github.com/vllm-project/vllm/commit/2a1d0f6d190bb2c3d9fd1436abf556d659407ca3)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-23T06:28:29Z
- **提交信息**: [Perf] [Qwen 3.5] [XPU] Support sequence parallelism with Fused AG-GEMM/GEMM-RS for MoE (#73110)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3449246](https://github.com/vllm-project/vllm/commit/34492465b2e980616d5b151fbab8e1e3a4737f4d)

- **作者**: Shengqi Chen
- **时间**: 2026-12-23T06:24:58Z
- **提交信息**: [Build] Focus Harry Chen’s CODEOWNERS reviews on build and packaging (#77103)

Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [ed02169](https://github.com/vllm-project/vllm/commit/ed0216956b7fae1276134ae748672428e1244cda)

- **作者**: AlexYin
- **时间**: 2026-12-23T06:23:38Z
- **提交信息**: [MM] Support mm_device_do_normalize for HyperCLOVA X V2 (#75973)

Signed-off-by: GalaxyLu <57135818+GalaxyLu@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4ad9c01](https://github.com/vllm-project/vllm/commit/4ad9c01bba20d155f9849b852c2b1cb87f54fd6b)

- **作者**: sssqqeer
- **时间**: 2026-12-23T06:22:49Z
- **提交信息**: [KV Offload] Remove key positions from ReqContext (#76877)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c389fd6](https://github.com/vllm-project/vllm/commit/c389fd6fa035d0f650b1ceb9e653d3a9dcbd1247)

- **作者**: Chao-Ju Chen
- **时间**: 2026-12-23T05:30:01Z
- **提交信息**: [Bugfix][Multimodal] Reject non-uint8 pixels with mm_device_do_normalize (#75564)

Signed-off-by: RickyChen / 陳昭儒 <ricky.chen@infinirc.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [469aa24](https://github.com/vllm-project/vllm/commit/469aa2428236838d37624559a4dc1c7677e0a9d9)

- **作者**: ygr9237
- **时间**: 2026-12-23T05:28:43Z
- **提交信息**: [Bugfix][KV Connector] Reconcile local hits when draft attention lags (#66132)

Signed-off-by: Yiyue <152075046+ygr9237@users.noreply.github.com>
Signed-off-by: ygr9237 <152075046+ygr9237@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [624e79d](https://github.com/vllm-project/vllm/commit/624e79dd81b1644b85abe4af391f50ce19c4addd)

- **作者**: Shengqi Chen
- **时间**: 2026-12-23T05:18:21Z
- **提交信息**: [Build] Consolidate CUDA architecture selection and compilation helpers in cmake/cuda.cmake (#76895)

Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c70d245](https://github.com/vllm-project/vllm/commit/c70d245230a76d27e69473250c40726563477e32)

- **作者**: Elton Chen-Yu Ho
- **时间**: 2026-12-23T05:17:48Z
- **提交信息**: [Perf][LoRA] Specialize aligned A loads in fused MoE LoRA (#70898)

Signed-off-by: Elton Chen-Yu Ho <11296213+ChenYuHo@users.noreply.github.com>
Co-authored-by: Elton Chen-Yu Ho <11296213+ChenYuHo@users.noreply.github.com>
Co-authored-by: Metamate <metamate@meta.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [13578d6](https://github.com/vllm-project/vllm/commit/13578d6abb46e50b2a43790f2136ba0be078b8fe)

- **作者**: Thien Tran
- **时间**: 2026-12-23T05:06:15Z
- **提交信息**: [1/3][Bugfix][Blackwell] Propagate TMEM base and harden tcgen05 lifecycle across _tcgen05 callers (#77071)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [641c85e](https://github.com/vllm-project/vllm/commit/641c85ecab2332a8dafcb8bdd91d6456c5d0cdd6)

- **作者**: Yan Ma
- **时间**: 2026-12-23T04:57:12Z
- **提交信息**: [XPU] quick fix for mrope (#73011)

Signed-off-by: Yan Ma <yan.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d36f9fc](https://github.com/vllm-project/vllm/commit/d36f9fc62ef7fc47eefaa2c99295327005f4326d)

- **作者**: Emilien Macchi
- **时间**: 2026-12-23T04:33:58Z
- **提交信息**: [Bugfix][Rust Frontend] Probe typed content in developer messages (#76923)

Signed-off-by: Emilien Macchi <emacchi@redhat.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9924a78](https://github.com/vllm-project/vllm/commit/9924a7854c3746c52b6fa25fb6a02b8535665775)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-23T04:14:50Z
- **提交信息**: [KV Offload] Reserve a committed load with pins in the CPU manager (#74198)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a7dd838](https://github.com/vllm-project/vllm/commit/a7dd83856721feaf824a4535b5c1898f857f6118)

- **作者**: lkhun9311
- **时间**: 2026-12-23T04:13:38Z
- **提交信息**: [Bugfix][KV Offload] Zero stale R-SWA block ids and fence their pending stores (#75932)

Signed-off-by: lkhun9311 <96328441+lkhun9311@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d64eee6](https://github.com/vllm-project/vllm/commit/d64eee6fc5a267f5fb23bb2bb0bb60a00797ae5e)

- **作者**: Xin Yang
- **时间**: 2026-12-23T04:11:17Z
- **提交信息**: [Perf] Add SM100 skinny GEMM plans for Muse Spark (#76560)

Signed-off-by: Xin Yang <xyangx@amazon.com>

### [fe7a93e](https://github.com/vllm-project/vllm/commit/fe7a93e78be7faec3bb0884a1f1e1bf61f558af5)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-23T03:57:55Z
- **提交信息**: [KV Offload] Discard queued KV lookups on cache reset (#76898)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Guan-Ming Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [884c254](https://github.com/vllm-project/vllm/commit/884c254254de7269785e27ab28c253aae19d1b18)

- **作者**: Nick Hill
- **时间**: 2026-12-23T03:55:41Z
- **提交信息**: [Core] Simplify prefill progress reporting (#76695)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [9f88b9c](https://github.com/vllm-project/vllm/commit/9f88b9cb4d1178e04d0f8c7bb97b2a44371666c2)

- **作者**: Rehan Khan
- **时间**: 2026-12-23T03:55:28Z
- **提交信息**: [Spec Decode] Make DSpark Markov head class overridable (#72467)

Signed-off-by: Rehan Khan <Rehan.Khan7@ibm.com>

### [95d1a33](https://github.com/vllm-project/vllm/commit/95d1a339dc48333f43ed03dce639916d7eb96e20)

- **作者**: Yusheng Wu
- **时间**: 2026-12-23T03:43:45Z
- **提交信息**: [MM] Support mm_device_do_normalize for ColModernVBERT and ColUltraVBERT (#75875)

Signed-off-by: Yusheng Wu <im.yushengwu@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2a6af61](https://github.com/vllm-project/vllm/commit/2a6af61e911dd6f15bbfaa3e400c0cf00b03cf71)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-23T03:38:11Z
- **提交信息**: [KV Connector][Mooncake] Use spec-driven TP slicing for KV transfers (#76118)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [18abe90](https://github.com/vllm-project/vllm/commit/18abe905f660f5048ea4ef16b8345fd4c532ca64)

- **作者**: Misha Goin
- **时间**: 2026-12-23T03:34:55Z
- **提交信息**: [Perf][Quantization] Fuse activations into Humming's input quantization (#76577)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [740d457](https://github.com/vllm-project/vllm/commit/740d457bf6312d7ab30f3a089d7b048a957cba8f)

- **作者**: Misha Goin
- **时间**: 2026-12-23T03:33:31Z
- **提交信息**: [Bugfix][Kimi K3] Use FlashInfer's warp split-K GEMM instead of a copy (#76602)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3b4cf1b](https://github.com/vllm-project/vllm/commit/3b4cf1b9943c8f9d993012ad2136cc765a81d8c0)

- **作者**: Misha Goin
- **时间**: 2026-12-23T03:32:57Z
- **提交信息**: [Bugfix][Distributed] Use one FlashInfer all-reduce workspace per row size (#76901)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1d6fc7f](https://github.com/vllm-project/vllm/commit/1d6fc7f9a8b53b846348326ddf8ed9b91340a260)

- **作者**: Tyler Michael Smith
- **时间**: 2026-12-23T03:11:30Z
- **提交信息**: [Bugfix][Kernel] Fix width-one Hadacore transforms returning uninitialized values (#76893)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2b62252](https://github.com/vllm-project/vllm/commit/2b62252d5a986fda1f90082bcc34bde331adf714)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-23T02:57:17Z
- **提交信息**: [CI][CP] Add PR-tier GPU and CPU context parallel tests (#75248)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [874babd](https://github.com/vllm-project/vllm/commit/874babd4c85e6e365f36e5627d08b3396c13fa50)

- **作者**: Tony Lin
- **时间**: 2026-12-23T02:36:03Z
- **提交信息**: [Spec Decode] Densify small adaptive verification CUDA graphs (#76856)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [e39b6b5](https://github.com/vllm-project/vllm/commit/e39b6b5187807e8296595eb4488ef87c2e9bb3e4)

- **作者**: htydecode
- **时间**: 2026-12-23T02:01:44Z
- **提交信息**: [MM][Perf] Enable encoder CUDA Graphs for PaddleOCR-VL (#74223)

Signed-off-by: htydecode <409919778@qq.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f84f11a](https://github.com/vllm-project/vllm/commit/f84f11ae3dedb74b612164d9e80f2d8f25e67b83)

- **作者**: qizixi
- **时间**: 2026-12-23T01:08:43Z
- **提交信息**: [Perf][Model] Optimize the Muse Glimmer 1.5 decoder and enable NVFP4 on MI355X (#76086)

Signed-off-by: zixi-qi <zixi@inferact.ai>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [06d5e66](https://github.com/vllm-project/vllm/commit/06d5e66d4671a8bfe95ee7728cfe5bfd85f90a12)

- **作者**: Misha Goin
- **时间**: 2026-12-23T00:10:34Z
- **提交信息**: [Bugfix][Mistral5] Replace B300 MoE tactics that can hang in FlashInfer (#76945)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [29b2c5d](https://github.com/vllm-project/vllm/commit/29b2c5d3c330da04f1cc315b6fac4770cbee2089)

- **作者**: Misha Goin
- **时间**: 2026-12-23T00:09:39Z
- **提交信息**: [Perf][Mistral5] FlashInfer MoE tactics for Flash on B200 (#76631)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-24
**监控日期**: 2026-12-23
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8535
- **最后更新**: 2026-12-24T02:33:36Z

## 提交统计

- **昨日提交总数**: 38
- **提交者数量**: 23
- **主要提交者**: HAAZZZEEEE, haic0, zhengjia

## AI分析总结

## vllm-omni 昨日提交分析（38 条）

### 1. 主要更新类型
- **硬件适配与验证（约 40%）**：AMD/ROCm、Ascend（NPU）、Intel XPU、CUDA 多平台并行推进
- **Bug 修复（约 25%）**：涉及多模型（MiniMax-H3、IndexTTS、Qwen3-Omni、Stable Audio 等）的解码、编码、调度逻辑
- **功能新增/模型支持（约 20%）**：新模型配方、新量化方案、缓存加速
- **重构、CI/测试、文档（约 15%）**：统一分发逻辑、性能测试矩阵扩展、类型检查修复

### 2. 关键变更点与项目方向的关系
- 项目定位是"**易用、快速、低成本的全模态模型服务**"，这批提交高度集中在**多硬件后端验证**（AMD FP8/FP16 attention 各维度 D96–D256 系列覆盖、Ascend block_sparse VSA、Intel Xe3P SageAttention）与**多模态模型性能配方**（Qwen-Image 系列 NPU A3 配方、MiniMax-H3 量化、MAGI-2 CPU offload），直接服务于"fast and cheap"目标。
- 大量 **Vidu S3 相关提交**（B200 验证、Ascend 分发统一、DAC 设备解耦）体现对该模型的跨平台支持整合。

### 3. 对项目的影响和潜在意义
- **硬件生态扩展**：ROCm attention 旋转（rotation）验证矩阵大幅扩展，显著提升 AMD 平台的可用性置信度；Intel/Ascend/CUDA 各有实质进展，强化"omni"跨硬件服务能力。
- **可靠性提升**：IndexTTS off-by-one、Audex stage 调度、Qwen3-Omni 工具轮次跳过等修复，减少真实推理场景的边缘故障；CI 稳定性修复（golden test 固定 seed、超时上调）降低误报。
- **值得关注的回滚**：`afcf6ab` 引入 Stage CLI 共享 GPU 初始化后被 `c4a03d6` 回滚，提示该并发初始化方案存在未解决问题，后续需关注替代方案。

### 4. 值得关注的技术点
- **FP8/量化 attention 精细验证**：D96/D128/D192/D256、per-tensor、constant-V、partial tiles 等组合逐一验证，体现量化推理正确性的严格标准。
- **VSA block_sparse** 在 Ascend 上为 FastH3 配置，以及 MiniMax-H3 的 MXFP4/MXFP8 DiT 离线量化，反映对高效稀疏/低比特推理的投入。
- **流式与实时能力**：Hy-SimulMT 流式会话与 Realtime serving 集成、Stable Audio 3 旋转表复用（性能优化）、MiniCPM-o 4.5 双工 E/PD 单卡配置，均指向低延迟全模态服务。
- **MagiCompiler + CPU offload** 为 MAGI-2 Preview 提供低成本部署路径，契合 "cheap" 定位。

### 5. 对项目发展的整体影响
结合 README 的"全模态模型服务"愿景，这批提交呈现清晰的三线并进：**横向铺开硬件后端覆盖面**（四大平台同步验证与修复）、**纵向深化模型支持广度**（十余个模型的量化、配方与 Bug 修复）、**持续打磨工程质量**（CI、类型、回滚机制）。这表明项目正处于快速扩张期，重点从"能跑"转向"在各类硬件上跑得快、跑得稳、跑得省"，为多模态推理的生产化部署奠定基础。未来需重点关注被回滚的 Stage 初始化方案后续演进，以及 AMD FP8 验证矩阵向更多 head 维度的延伸。

## 详细提交记录

### [b0bed2c](https://github.com/vllm-project/vllm-omni/commit/b0bed2c8a452da6fbe748028f770977522913628)

- **作者**: Chendi.Xue
- **时间**: 2026-12-23T21:10:19Z
- **提交信息**: [Hardware][Intel][MiniMax-H3] Let the VAE XeFMHA path take batched tiles (#11703)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>

### [0476430](https://github.com/vllm-project/vllm-omni/commit/047643059384a8598a089a41f37678c550fc6851)

- **作者**: Yi Liu
- **时间**: 2026-12-23T19:53:57Z
- **提交信息**: [Hardware][Intel] Integrate DeepKLOX and DeepSymm SageAttention support on Intel XPU (Xe3P) (#12801)

Signed-off-by: yiliu30 <yi4.liu@intel.com>
Signed-off-by: Chendi Xue <chendi.xue@intel.com>
Co-authored-by: bmengke <mengkejiergeli.ba@intel.com>
Co-authored-by: Chendi.Xue <chendi.xue@intel.com>
Co-authored-by: Iryna Boiko <iboiko@habana.ai>
Co-authored-by: jijiaz <jijia.zhou@intel.com>

### [26762a0](https://github.com/vllm-project/vllm-omni/commit/26762a02c3a0a562b1c5e277399f740e973481cc)

- **作者**: march7th-26
- **时间**: 2026-12-23T18:58:07Z
- **提交信息**: [Hardware][Ascend] Configure FastH3 VSA with block_sparse on Ascend (#12561)

Signed-off-by: ccbethebest <948906969@qq.com>
Signed-off-by: Tzychen <1218650955@qq.com>
Co-authored-by: ccbethebest <948906969@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [0181510](https://github.com/vllm-project/vllm-omni/commit/0181510884eeb1b7edeff1659b63a18b98e257d5)

- **作者**: haic0
- **时间**: 2026-12-23T18:57:02Z
- **提交信息**: [CI/Build][ROCm] Validate blockwise FP8 rotation for D96, D192 and D256 (#12771)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [7f421ed](https://github.com/vllm-project/vllm-omni/commit/7f421ed7abe7eabde58d61cb9bb4e0ad42b1f14a)

- **作者**: HAAZZZEEEE
- **时间**: 2026-12-23T18:41:28Z
- **提交信息**: [Bugfix] Fix mypy errors in OmniKVTransferManager (#12866)

Signed-off-by: HAAZZZEEEE <wang-taicheng@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [5d19f78](https://github.com/vllm-project/vllm-omni/commit/5d19f783736949e530de904626b32340bcf0b4f6)

- **作者**: haic0
- **时间**: 2026-12-23T18:19:30Z
- **提交信息**: [CI/Build][ROCm] Verify D128 FP16 QK rotation on partial tiles (#12770)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [69094ab](https://github.com/vllm-project/vllm-omni/commit/69094ab9adced14262f9e4804fa66760f0a58a38)

- **作者**: haic0
- **时间**: 2026-12-23T17:34:39Z
- **提交信息**: [Hardware][AMD] Qualify D192 FP8 attention with equal QK and V head sizes (#12769)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [5c02f28](https://github.com/vllm-project/vllm-omni/commit/5c02f281d3f6a2cdbb7a1087111417477b630473)

- **作者**: gxianyd
- **时间**: 2026-12-23T17:26:45Z
- **提交信息**: [Hardware][CUDA] Validate Vidu S3 Mini and Pro on B200 (#12271)

Signed-off-by: gxianyd <gxian1103@gmail.com>
Co-authored-by: Tianzhu <2955110911@qq.com>

### [6e98ce7](https://github.com/vllm-project/vllm-omni/commit/6e98ce71c4844bac880b6789ebd48ab036829d5b)

- **作者**: Tianzhu
- **时间**: 2026-12-23T16:55:49Z
- **提交信息**: [Refactor][Hardware][Ascend] Remove ascend_avatar_fast and unify Vidu S3 NPU dispatch (#12722)

Signed-off-by: wtz2333 <67353378+wtz2333@users.noreply.github.com>

### [124d922](https://github.com/vllm-project/vllm-omni/commit/124d92206eab47247b33bcfcb82c77f4e5556f86)

- **作者**: zhengjia
- **时间**: 2026-12-23T16:33:46Z
- **提交信息**: [Hardware][AMD] Validate Hy-Nomas on ROCm and run its GPU tests (#11998)

Signed-off-by: zjli2013 <leezhengjiang@126.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [9ce35a7](https://github.com/vllm-project/vllm-omni/commit/9ce35a7b727a66964324e4c505dd296efb1d79d3)

- **作者**: haic0
- **时间**: 2026-12-23T15:47:00Z
- **提交信息**: [Hardware][AMD] Validate D96 FP8 attention with the original softmax scale (#12768)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [2a4bec2](https://github.com/vllm-project/vllm-omni/commit/2a4bec246c325b6a5eccfa5959108abc10bfa853)

- **作者**: Maithili Joshi
- **时间**: 2026-12-23T15:23:23Z
- **提交信息**: [Frontend] Integrate Hy-SimulMT streaming sessions with Realtime serving (#12485)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [c4a03d6](https://github.com/vllm-project/vllm-omni/commit/c4a03d64c33ac8755d62dedd528bfb76dd015a94)

- **作者**: NATURE
- **时间**: 2026-12-23T14:32:01Z
- **提交信息**: Revert "[Bugfix] Coordinate shared GPU initialization on the Stage CLI head" (#12911)

Signed-off-by: NATURE <wzliu@connect.hku.hk>

### [945e8d0](https://github.com/vllm-project/vllm-omni/commit/945e8d0bdfdbc684dfcef5aa1364a8a10410fa8a)

- **作者**: ZacheryAU
- **时间**: 2026-12-23T13:28:34Z
- **提交信息**: [Bugfix] Skip native stage-1 send when Audex text already finished at stage 0 (#12717)

Signed-off-by: ZacheryAU <zachery.au@gmail.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [cd1617b](https://github.com/vllm-project/vllm-omni/commit/cd1617b20d5b39963c1045bcbf65641097de7302)

- **作者**: haic0
- **时间**: 2026-12-23T12:54:45Z
- **提交信息**: [CI/Build][ROCm] Extend D256 constant-V coverage to long FP8 sequences (#12767)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [4885f38](https://github.com/vllm-project/vllm-omni/commit/4885f384e05ee3ec40fd527aa817f12e65dffbcc)

- **作者**: wenjun liu
- **时间**: 2026-12-23T12:16:12Z
- **提交信息**: Fix XPU release image Dockerfile parsing (#12779)

### [cc2769c](https://github.com/vllm-project/vllm-omni/commit/cc2769c19237d99c8d9a7e595206036107b6bd75)

- **作者**: Sirius
- **时间**: 2026-12-23T10:40:43Z
- **提交信息**: [Hardware][Ascend] Support MiniMax-H3 ModelSlim offline MXFP4/MXFP8 DiT quantization (#11024)

Signed-off-by: sirius2alpha <sirius1y@outlook.com>
Co-authored-by: number1roy <liangbowen.roy@gmail.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [afcf6ab](https://github.com/vllm-project/vllm-omni/commit/afcf6ab1a3b12031b7fefc33fa6f58f2eb3b6f37)

- **作者**: psv666
- **时间**: 2026-12-23T10:19:05Z
- **提交信息**: [Bugfix] Coordinate shared GPU initialization on the Stage CLI head (#12608)

Signed-off-by: psv666 <2693925048@qq.com>

### [bbc2092](https://github.com/vllm-project/vllm-omni/commit/bbc20926507641c96a69dda291f81786ce0c3867)

- **作者**: Tianzhu
- **时间**: 2026-12-23T10:12:25Z
- **提交信息**: [Doc] Add world model integration skill (#10612)

Signed-off-by: wtz2333 <2955110911@qq.com>
Signed-off-by: wtz2333 <67353378+wtz2333@users.noreply.github.com>

### [0255d05](https://github.com/vllm-project/vllm-omni/commit/0255d057d0c0a5c06598734092f9e21b2e4de4b1)

- **作者**: haic0
- **时间**: 2026-12-23T10:06:45Z
- **提交信息**: [Hardware][AMD] Qualify D256 per-tensor FP8 attention for MHA, GQA and MQA (#12766)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [a8c368c](https://github.com/vllm-project/vllm-omni/commit/a8c368c6d23c96393696b5ff41fb615636ac16be)

- **作者**: wangyu
- **时间**: 2026-12-23T09:49:38Z
- **提交信息**: test(reliability): raise MiniMax-Music3 invalid-parameter init timeout to 1800s (#12860)

Signed-off-by: wangyu <410167048@qq.com>

### [be61863](https://github.com/vllm-project/vllm-omni/commit/be618638c3dfd2b04df41cf7278c512eed1bdce5)

- **作者**: Tianzhu
- **时间**: 2026-12-23T09:26:14Z
- **提交信息**: [Refactor][Model] Decouple Vidu S3 Avatar DAC device placement and unify CPU fallback (#12721)

Signed-off-by: wtz2333 <67353378+wtz2333@users.noreply.github.com>

### [ad07c49](https://github.com/vllm-project/vllm-omni/commit/ad07c495a547c12e1177032debd4f2e1a4d6312c)

- **作者**: EddieTzy
- **时间**: 2026-12-23T09:24:38Z
- **提交信息**: [Model] Reuse rotary tables across Stable Audio 3 self-attention layers (#11679)

Signed-off-by: 陶子粤 <1137898187@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [9a00517](https://github.com/vllm-project/vllm-omni/commit/9a005170b4b44a49eeb5efa03c0e672eea92de13)

- **作者**: psv666
- **时间**: 2026-12-23T09:05:12Z
- **提交信息**: [Bugfix] Skip Qwen3-Omni speech generation for tool-only turns (#12733)

Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [2c2935c](https://github.com/vllm-project/vllm-omni/commit/2c2935c0e84be1317c41f19da5b8dc585c054baa)

- **作者**: NingLee
- **时间**: 2026-12-23T09:02:02Z
- **提交信息**: [Bugfix][MiniMax-H3] Encode regenerate silence at the canvas audio length (#12064) (#12065)

Signed-off-by: NingLee <ning.lee@outlook.com>

### [1f84087](https://github.com/vllm-project/vllm-omni/commit/1f840877d9358c975dadfb17a541aa6fca071207)

- **作者**: kinnara
- **时间**: 2026-12-23T08:59:38Z
- **提交信息**: [Model][MiniMax-H3] Support 26-layer Diffusers LightVAE decoder (#10106)

Signed-off-by: kinnara <kinnara1989@gmail.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [95037ee](https://github.com/vllm-project/vllm-omni/commit/95037ee6339d65ee957201ca3c98c47cb05ca78a)

- **作者**: R0CKSTAR
- **时间**: 2026-12-23T08:52:52Z
- **提交信息**: [Model] Add optional MagiCompiler integration and CPU offload for MAGI-2 Preview (#12476)

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>
Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Co-authored-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>

### [93126c1](https://github.com/vllm-project/vllm-omni/commit/93126c1ed27099b9ac6fb8c66b3694d8e8338c31)

- **作者**: R0CKSTAR
- **时间**: 2026-12-23T08:36:02Z
- **提交信息**: [Feature] Add Cache-DiT support for Qwen-Image-2.1 (#12730)

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

### [d695f4b](https://github.com/vllm-project/vllm-omni/commit/d695f4b1c8e0ad1f4dfbb331114b7fbe63df523b)

- **作者**: amy-why-3459
- **时间**: 2026-12-23T08:18:12Z
- **提交信息**: [Model] Support configurable MiniCPM-o 4.5 duplex E and PD engines on one GPU (#11995)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [ef319fd](https://github.com/vllm-project/vllm-omni/commit/ef319fdeb84c8342cc77d489cd4f0c6de3b9d51d)

- **作者**: dengyunyang
- **时间**: 2026-12-23T07:12:25Z
- **提交信息**: [Bugfix][Ascend] Fix diffusion MoE expert counts and padding on A2 (#12836)

Signed-off-by: dengyunyang <584797741@qq.com>

### [69b4a08](https://github.com/vllm-project/vllm-omni/commit/69b4a086232a5a56f1098e75b22c63ef5610578c)

- **作者**: Wallbreazzz
- **时间**: 2026-12-23T06:59:19Z
- **提交信息**: [Hardware][Ascend] Update MOSS-TTS codec ring positions as contiguous vectors (#11532)

Signed-off-by: zechen <houzechen1997@outlook.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [726536f](https://github.com/vllm-project/vllm-omni/commit/726536fbed886318a741b606eb83274a899c9aa5)

- **作者**: Haoyang Zhu
- **时间**: 2026-12-23T06:17:15Z
- **提交信息**: [Model] Add Qwen-Image-Edit-2511 NPU A3 performance recipe (#12497)

Signed-off-by: HowYoung0202 <zhy2212764914@163.com>

### [ad36fc2](https://github.com/vllm-project/vllm-omni/commit/ad36fc2a6212d2d09bf3a9bd694b8827efc279a2)

- **作者**: Haoyang Zhu
- **时间**: 2026-12-23T06:17:08Z
- **提交信息**: [Model] Add Qwen-Image-2512 NPU A3 performance recipe (#12540)

Signed-off-by: HowYoung0202 <zhy2212764914@163.com>

### [cde0300](https://github.com/vllm-project/vllm-omni/commit/cde03008ff740b40914317ff83d216109c726e03)

- **作者**: Haoyang Zhu
- **时间**: 2026-12-23T06:15:45Z
- **提交信息**: [Model] Add Qwen-Image-2.1 A3 performance recipe (#11845)

Signed-off-by: HowYoung0202 <zhy2212764914@163.com>
Signed-off-by: Weiming Liao <fayespica@outlook.com>
Co-authored-by: Weiming Liao <fayespica@outlook.com>

### [60edf75](https://github.com/vllm-project/vllm-omni/commit/60edf751db05d5bdc3dbf7fc136d7f1b0459720b)

- **作者**: wangyu
- **时间**: 2026-12-23T06:14:44Z
- **提交信息**: [Bugfix][Diffusion] Expect FA4 to reject CPU devices in the version guard test (#12879)

Signed-off-by: wangyu <410167048@qq.com>

### [0a9e600](https://github.com/vllm-project/vllm-omni/commit/0a9e60028fc918f6df04c1ec110ae464f328b88b)

- **作者**: haic0
- **时间**: 2026-12-23T03:00:35Z
- **提交信息**: [CI/Build] Pin the diffusion seed for BAGEL connector golden tests (#12845)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [9729d9f](https://github.com/vllm-project/vllm-omni/commit/9729d9fae43c8e4f894f32b08c5ffefe1cc20319)

- **作者**: NATURE
- **时间**: 2026-12-23T01:57:40Z
- **提交信息**: [Bugfix][IndexTTS] Fix off-by-one mel positions in IndexTTS 2 and 2.5 decode (#12839)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: NingLee <ning.lee@outlook.com>

### [7dce07a](https://github.com/vllm-project/vllm-omni/commit/7dce07a1017217c4ff36acc6bb25e3e243d175ef)

- **作者**: wangyu
- **时间**: 2026-12-23T01:06:14Z
- **提交信息**: test(chatterbox): hold encoder batches on the event loop (#12726)

Signed-off-by: yenuo26 <yenuo26@users.noreply.github.com>
Signed-off-by: wangyu <410167048@qq.com>
Co-authored-by: yenuo26 <yenuo26@users.noreply.github.com>

---
