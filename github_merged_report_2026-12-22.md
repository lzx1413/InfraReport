# GitHub Stars 合并报告 - 2026-12-22

**合并日期**: 2026-12-23
**监控日期**: 2026-12-22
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


**报告日期**: 2026-12-23
**监控日期**: 2026-12-22
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2354
- **最后更新**: 2026-12-22T20:57:25Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: JeffDamon

## AI分析总结

## 提交分析总结（ByteDance-Seed/VeOmni）

**1. 主要更新类型**
- 本次提交（3ce6e40）属于**文档更新**类型，标记为 `[docs] fix`，是对文档的一次修复与整理，不涉及核心代码逻辑变更。

**2. 关键变更点及其与项目整体方向的关系**
- 主要工作是**恢复并重新组织 Ascend（昇腾）相关的安装指南、Docker 部署文档与故障排查手册**。
- 与项目方向的关联：VeOmni 的定位是"Any Modality Model Training with Model-Centric Distributed Recipe Zoo"，核心目标是让分布式训练在**多样化硬件环境**中可落地。Ascend 是国内重要的 AI 加速芯片平台，此前文档内容可能因重构或合并而丢失，本次提交将其找回并结构化整理，属于补齐硬件生态支持的关键一环，与 README 中强调的"跨平台分布式训练"愿景直接呼应。

**3. 对项目的影响和潜在意义**
- **短期影响**：降低了 Ascend 用户的上手门槛，安装、Docker 化部署和问题排查路径变得清晰可循，减少重复提问和 issue 开销。
- **长期意义**：体现了项目对国产算力生态的持续投入，有助于吸引更多使用昇腾集群的研究者与工程师参与，扩大社区覆盖面，也是企业开源项目合规与生态建设的重要信号。

**4. 值得关注的技术点**
- **Docker 文档的保留与整理**：说明 VeOmni 已将容器化作为标准部署方式，对大规模集群训练的环境一致性有实际价值。
- **故障排查（troubleshooting）指南的恢复**：这类文档通常承载真实踩坑经验（如通信库兼容、驱动版本等），对排查分布式训练中的隐性问题很有参考性。
- 提交通过 PR（#1574）并带有 Co-authored-by 标注，流程规范，反映社区协作模式健康。

**5. 基于项目背景对项目发展的影响评估**
VeOmni 作为字节跳动 Seed 团队开源的多模态大模型训练框架，其竞争力在于"Recipe Zoo"式的可复现分布式训练配方。此类文档修复虽不改变代码能力，但对开源项目而言**文档完整性直接决定采用率**。补齐 Ascend 相关指引意味着：其一，项目在 CUDA 之外的硬件适配上迈出实质步伐，向"真正 Any Modality、Any Hardware"的目标靠拢；其二，通过整理而非新增，说明项目进入了**文档治理与打磨阶段**，通常对应功能已相对稳定、开始重视用户体验的成熟期信号。总体上，这次提交对项目发展是稳健的、偏基础设施完善性质的正面贡献，后续若能持续完善其他国产/异构硬件文档，将进一步巩固其作为多模态训练基座的生态位。

## 详细提交记录

### [3ce6e40](https://github.com/ByteDance-Seed/VeOmni/commit/3ce6e4066044ee67f57b05744c9ece869e0d33fe)

- **作者**: JeffDamon
- **时间**: 2026-12-22T09:49:49Z
- **提交信息**: [docs] fix: restore and organize Ascend installation, Docker and troubleshooting guides (#1574)

Co-authored-by: JeffDamon <332810888+JeffDamon@users.noreply.github.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-23
**监控日期**: 2026-12-22
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3110
- **最后更新**: 2026-12-22T12:12:12Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 2
- **主要提交者**: qinxinyi, Bilang ZHANG

## AI分析总结

### 主要更新类型  
本次更新以**代码重构**和**功能新增**为主，侧重提升视频生成流程的统一性和灵活性，同时引入了音频适配器动态切换能力。

### 关键变更点及与项目整体方向的关系  
1. **统一视频保存与音频输出流程**：通过重构视频保存和音频混合（muxing）逻辑，简化了输出管道，使代码更模块化、易于维护。这与项目追求轻量级、高效视频生成的目标一致，减少了冗余代码，为后续扩展奠定基础。  
2. **支持 InfiniteTalk 音频适配器动态切换**：新增在单人/多人模式间切换音频权重的能力，无需重启服务即可适应不同场景。这一功能强化了项目对多样化视频生成场景的支持，契合其作为灵活 X2V 服务的定位。

### 对项目的影响和潜在意义  
- **提升代码可维护性与稳定性**：重构减少了视频输出路径的复杂度，降低了未来引入新功能时的兼容风险。  
- **增强服务灵活性**：适配器切换功能使系统能更高效地处理多人/单人生成请求，优化资源利用率（如显存管理），适应实时或批量生成场景。  
- **潜在扩展性**：为未来集成更多音频或视频适配器铺路，支持项目向多模态、交互式视频生成方向演进。

### 值得关注的技术点  
1. **适配器切换机制**：通过 `runner.switch_adapter()` 实现动态权重加载，依赖模型共享底模的设计，减少了切换开销。  
2. **资源管理优化**：在实验中验证了常驻显存与 CPU 分块卸载的协同，确保切换过程不中断服务，体现了对高性能计算场景（如 H200）的考量。  
3. **输出流程标准化**：统一保存和 muxing 逻辑可能采用统一接口或工具库，提高跨平台兼容性。

### 基于README背景的项目发展影响  
README显示 LightX2V 是一个轻量级 X2V 项目，提供 Docker 和文档支持，强调易用性与社区友好。本次更新通过重构和功能新增，进一步巩固了项目的核心价值：  
- **强化轻量级定位**：简化输出流程符合“轻量”理念，减少资源浪费。  
- **增强用户体验**：适配器切换使开发者能更灵活地部署多样化视频生成任务，降低配置复杂度。  
- **推动生态建设**：重构为未来功能迭代（如更多模态支持）提供干净基础，有助于吸引更多贡献者和用户，推动项目在 X2V 领域的发展。  

综上，本次提交在提升代码质量的同时，扩展了项目应用场景，为构建更健壮、灵活的视频生成服务做出了关键贡献。

## 详细提交记录

### [40f0ea7](https://github.com/ModelTC/LightX2V/commit/40f0ea7c6b9300d2e5a94c61679249d774d96e46)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-22T10:15:57Z
- **提交信息**: refactor: unify image saving and simplify video output (#1868)

### [2d0bfc8](https://github.com/ModelTC/LightX2V/commit/2d0bfc8826528f504a4dfe25c629a37e272d7b21)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-22T08:14:38Z
- **提交信息**: refactor: unify video saving and audio muxing (#1865)

### [68adcce](https://github.com/ModelTC/LightX2V/commit/68adcce3f3312e3bf12068c05a162908ddf7258d)

- **作者**: qinxinyi
- **时间**: 2026-12-22T04:25:52Z
- **提交信息**: Support switching InfiniteTalk audio adapters between requests (#1856)

InfiniteTalk 的单人和多人模型共用同一个底模，切换时只需要换音频权重。

启动时配好 `multi_adapter_path`，就能在两次请求之间用 `runner.switch_adapter("multi")`
切到多人，传 `"single"` 切回来。

实验用单张 H200 跑了多人再切回单人，常驻显存和 CPU 分块卸载都能正常出片。

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-23
**监控日期**: 2026-12-22
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35179
- **最后更新**: 2026-12-23T01:53:58Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Sayak Paul

## AI分析总结

## huggingface/diffusers 昨日提交分析（第 1/1 批）

### 1. 主要更新类型
- **功能新增**：在核心（core）层面引入了一个新的注意力后端 `sol_attn`，属于底层计算架构的扩展，而非表面层功能。

### 2. 关键变更点与项目方向的关系
- 提交标题标注 `core:` 前缀，说明改动落在 diffusers 的核心张量/计算层（通常是 `src/diffusers/models/attention_processor.py` 或 `src/diffusers/models/attention_dispatch.py` 一类的注意力调度机制），用于注册并支持 `sol_attn` 这一后端实现。
- diffusers 长期致力于将注意力计算抽象为**可插拔后端**（如 SDPA、flash-attention、xformers 等），本提交延续了这一"后端注册表"的设计路线，使模型可以按硬件/精度条件自动或手动选择最优注意力实现。
- 这与 README 中体现的项目目标一致：作为开源扩散模型库，diffusers 需要兼顾性能、显存效率和跨平台兼容性，注意力后端的多样化是实现这一目标的关键手段。

### 3. 对项目的影响和潜在意义
- **性能与兼容性提升**：新增后端为特定硬件（如某些 GPU 架构）或特定场景（低显存、长序列）提供了新的优化选项，用户可在推理或训练时切换以获得更好吞吐。
- **架构解耦**：进一步强化了"模型定义"与"计算实现"的分离，降低未来接入新算子（如 Triton 自定义 kernel、量化注意力）的边际成本。
- **生态扩展信号**：`sol_attn` 可能是社区或合作方贡献的专用实现，表明 diffusers 的插件机制正在被外部采纳，有利于生态繁荣。

### 4. 值得关注的技术点
- **后端注册与分发机制**：关注 `sol_attn` 如何在 attention dispatch 表中注册、如何与 `torch.backends.cuda` 或环境变量（如 `DIFFUSERS_ATTENTION_BACKEND`）联动选择。
- **精度与数值一致性**：新后端需保证与既有 SDPA/flash 路径的输出在容差内一致，否则可能引发生成结果漂移，值得检查是否有对应的测试用例。
- **回退策略**：当 `sol_attn` 依赖不可用时（缺包、不支持的 dtype），是否有优雅降级到默认后端的逻辑。
- **文档与示例**：通常这类提交会附带 backend 切换说明，便于用户验证效果。

### 5. 基于 README 的项目背景影响
README 展示了 diffusers 采用 Apache 2.0 许可、由 HuggingFace 团队维护的开源定位，目标是提供高质量、可复现的扩散模型工具链。本提交虽为单点改动，却落在"性能基础设施"这一关键路径上：**核心注意力后端的丰富程度直接决定库在不同硬件上的可用性上限**。在社区对推理速度和显存占用日益敏感的背景下，持续扩展注意力后端有助于 diffusers 保持与领先推理框架的竞争力，也为后续支持更新的模型架构（如更长上下文、更高分辨率生成）预留了计算层的灵活性。总体而言，这是一次典型的"底层能力沉淀"型提交，短期收益体现在可选的性能优化，长期价值在于巩固可扩展的计算抽象架构。

## 详细提交记录

### [6edb1d8](https://github.com/huggingface/diffusers/commit/6edb1d812d10133d8f76ffe8c7cd2a823ca63798)

- **作者**: Sayak Paul
- **时间**: 2026-12-22T12:12:42Z
- **提交信息**: core: add `sol_attn` attention backend. (#15618)

core: add sol_attn attention backend.

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-23
**监控日期**: 2026-12-22
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40117
- **最后更新**: 2026-12-23T02:21:42Z

## 提交统计

- **昨日提交总数**: 107
- **提交者数量**: 71
- **主要提交者**: Bingxu Chen, Zhiyi Hong, Butterfingrz

## AI分析总结

# SGLang 昨日提交合并分析（107 条）

## 1. 主要更新类型
- **性能优化占主导**：约 40 条 `[Perf]`，覆盖 GPU/NPU/CPU/Diffusion 全栈，含硬件特化 kernel 融合、传输消除、CUDA graph 优化。
- **Bug 修复**：约 40 条，集中在 function_call、disaggregation 传输、FP8 数值稳定、mem_cache、dllm 及各硬件后端。
- **功能新增**：约 25 条，涉及新模型（Kimi K3.1、Qwen-Image 2.1、Z-Image、FLUX.2、MiniMax-H3）、PD 分离、HiCache 分块恢复、投机解码。
- **重构与 CI/测试**：dllm 块调度与 mem_cache 职责拆分；多硬件夜间构建、竞态测试与容器回收加固。

## 2. 关键变更与项目方向
- **多硬件生态扩张**：NVIDIA（gdn、MoE 量化、SM120 调优）、AMD（gfx950 TLX/MXFP4、aiter）、Ascend NPU（图像扩散、MTP、稀疏注意力）、Intel XPU、MUSA 并行推进，落实全平台推理引擎战略。
- **确定性与批量不变推理**：FlashInfer 确定性 MoE、Triton FP8 确定性调度、FP8 amax 钳制等，支撑可复现推理与回归测试。
- **分层内存与 PD 分离**：自定义 mem pool 后端无关化、hicache 主机池回收修复、mooncake 传输去重、buffer_only 分块流式恢复、页表 CUDA graph 内翻译，强化长上下文与大规模部署。
- **投机解码与 DeepSeek 深度优化**：XPress 投机解码、草稿图 top-1 提案复用、MTP D2H 传输消除、SDSA 键值经 HiCache 卸载。
- **扩散与多模态**：VDN-H3、视频生成、LiDAR 融合，从 LLM 推理向多模态生成推理拓宽边界。

## 3. 对项目的影响
性能优化直接提升吞吐、降低延迟，增强生产级服务竞争力；大量修复（function_call 语义、KV 停滞恢复、检查点并发写保护、分布式 contiguous tensor）改善稳定性与正确性；CI 加固减少噪音失败、加快合并节奏；跨硬件一致性重构降低新后端接入成本。整体巩固其"快速推理"定位，并推动从单一 LLM 服务向全栈多模态推理平台演进。

## 4. 值得关注的技术点
- **MoE 优化主线**：MXFP8/MXFP4 Marlin 量化、MSCCL++ EP、DP 局部共享专家并行。
- **CUDA graph 正确性**：DFlashAuxGraphRunner 共享捕获流、conv checkpoint 分槽追踪。
- **工具链防御**：Triton nightly 版本兼容回退；fastokens 在 rust-server 与 sglang-processor 统一 DeepSeek 提示词快路径。
- **可观测性**：仅追踪前 N 个 decode 步、PD 角色切换后指标刷新。
- **AI 协同开发**：大量提交由 Claude、Copilot、Cursor、Devin 联合署名，AI 辅助已深度融入仓库工作流。

## 5. 整体评价
昨日提交以性能优化与修复为主、功能新增为辅，围绕极致性能、工程成熟度与生态广度三条主线推进。项目在保持高速迭代的同时，通过重构、确定性保障与 CI 稳定性建设兼顾质量把控，处于健康且快速的发展阶段，与其 README 宣称的"LLM 与多模态模型快速推理引擎"目标高度一致。

## 详细提交记录

### [8dfce40](https://github.com/sgl-project/sglang/commit/8dfce4025b5f1f109fa5713cfaaad36c89e4140e)

- **作者**: frank-24
- **时间**: 2026-12-22T23:53:06Z
- **提交信息**: [Test] scheduler: Verify session turns preserve trace context (#56935)

Co-authored-by: fhuang <11732156+frank-24@users.noreply.github.com>

### [333e4e1](https://github.com/sgl-project/sglang/commit/333e4e159a4df64183b1e6dc995c24cb7af5203c)

- **作者**: Tongbao Zhang
- **时间**: 2026-12-22T23:43:07Z
- **提交信息**: [Feat] observability: Support tracing only the first N decode steps per request (#47425)

Signed-off-by: tobytbzhang <tobytbzhang@tencent.com>

### [0aae3d7](https://github.com/sgl-project/sglang/commit/0aae3d710b61f096f685ccd16f13adcfdea65ca7)

- **作者**: Ilia Yastrebov
- **时间**: 2026-12-22T23:21:17Z
- **提交信息**: [Feat] PD: Make option for custom mem pool generic (backend agnostic) (#38024)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: ishandhanani <82981111+ishandhanani@users.noreply.github.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [4a0efec](https://github.com/sgl-project/sglang/commit/4a0efec3aad9b4038fa6c1f9ff0193947f85ab52)

- **作者**: kx
- **时间**: 2026-12-22T22:50:27Z
- **提交信息**: [Feat] xpress: Add XPress speculative decoding (#46539)

Signed-off-by: HF-001 <1670186653@qq.com>
Co-authored-by: Qiaolin-Yu <liin1211@outlook.com>

### [ecae179](https://github.com/sgl-project/sglang/commit/ecae17959ec2b6be3f8ad90c2e4b364a520be684)

- **作者**: Michael
- **时间**: 2026-12-22T22:32:37Z
- **提交信息**: [CI] [AMD] nightly-disagg: Reap containers on the real Spur nodes, and only this job's (#58905)

### [9a63fac](https://github.com/sgl-project/sglang/commit/9a63fac0ff5a90614b9a34ac956ee3f18fe5636e)

- **作者**: metamergebot
- **时间**: 2026-12-22T22:16:38Z
- **提交信息**: [Feat] logprob: Carry named prompt columns from input candidate selectors to meta_info (#60363)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: jianyuh <jianyuh@users.noreply.github.com>

### [4d0ad40](https://github.com/sgl-project/sglang/commit/4d0ad407b968f3793dee60956e82f4d4d848781f)

- **作者**: DarkSharpness
- **时间**: 2026-12-22T20:51:17Z
- **提交信息**: [Refactor] attention: Remove JIT top-k v1 and route CUDA sparse-attention top-k to v2 (#58151)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [cd4da2e](https://github.com/sgl-project/sglang/commit/cd4da2ec527d22bfa59ce3af1b9e98241c6ea602)

- **作者**: em-dreyer
- **时间**: 2026-12-22T18:57:02Z
- **提交信息**: [CI] cuda: Allow cold FlashInfer downloads to finish on H20 (#60397)

Allow 15 minutes per JIT wheel download and 40 minutes for H20 dependency installation. Keep the job and test limits unchanged.

### [785824a](https://github.com/sgl-project/sglang/commit/785824a8a9c5cebeea461bedd4a13216dda27d4c)

- **作者**: metamergebot
- **时间**: 2026-12-22T18:45:51Z
- **提交信息**: [Fix] rust-server: Update health and metrics after PD role switches (#60507)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: 842974287 <842974287@users.noreply.github.com>

### [f5795f0](https://github.com/sgl-project/sglang/commit/f5795f071928a35a1142cdf35cdc9c0aa1c503d0)

- **作者**: Jacob0226
- **时间**: 2026-12-22T18:01:29Z
- **提交信息**: [Fix] [AMD] deepseek-v4.1: Fix server startup crash on ROCm after #45729 (#60546)

Co-authored-by: kk <43161300+kkHuang-amd@users.noreply.github.com>

### [c23de43](https://github.com/sgl-project/sglang/commit/c23de43b17864701e9e4c458de408bfcf845e9b4)

- **作者**: Cheng Xin
- **时间**: 2026-12-22T15:19:28Z
- **提交信息**: [Feat] [NPU] diffusion: Enable and optimize MiniMax-H3-Image on Ascend A3 (#53105)

Co-authored-by: ronnie_zheng <zl19940307@163.com>
Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [edefd00](https://github.com/sgl-project/sglang/commit/edefd0033bdd875ef2fd323084f435936147baee)

- **作者**: Mick
- **时间**: 2026-12-22T15:01:59Z
- **提交信息**: [Refactor] diffusion: Group checkpoint readers and weight discovery by responsibility (#59729)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [e3ed0cc](https://github.com/sgl-project/sglang/commit/e3ed0cc4c3711888f769ca47c1b1e08dfeda634b)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-22T14:57:06Z
- **提交信息**: [Fix] http_server: Warm DeepSeek-V4.1 images with CUDA encoder replay (#55004)

Co-authored-by: David Orman <ormandj@corenode.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [5078219](https://github.com/sgl-project/sglang/commit/50782190f811f51c3fa30fe2cb1f10f609d4b35d)

- **作者**: shyeh25
- **时间**: 2026-12-22T14:55:54Z
- **提交信息**: [Feat] [NVIDIA] muse-spark: Named forward steps for out-of-tree kernels (#58318)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [2621644](https://github.com/sgl-project/sglang/commit/26216445bdd08fbe67fd54133e7e00cc2e82cc3e)

- **作者**: Serge Panev
- **时间**: 2026-12-22T14:55:03Z
- **提交信息**: [Fix] [NVIDIA] qsa: Serve Qwen3.8 SM121 sparse decode at TP4/TP8 and past the KDA contract (#56782)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [bf29d81](https://github.com/sgl-project/sglang/commit/bf29d819e0bd7ed2c2e9c9ee7d257168c4fb5430)

- **作者**: Tarrun Pitta
- **时间**: 2026-12-22T14:51:01Z
- **提交信息**: [Fix] function_call: Keep literal <|tool_call> mentions in Gemma4 prose (#57523)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [0159c4b](https://github.com/sgl-project/sglang/commit/0159c4b6dfce59fbaa479f8391fbc4c627cae7a7)

- **作者**: Wookje Han
- **时间**: 2026-12-22T14:50:00Z
- **提交信息**: [Fix] [NVIDIA] muse-spark: Enable fused QK-norm, RoPE, and KV store in prefill (#59459)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [1c5a253](https://github.com/sgl-project/sglang/commit/1c5a2537620cbb5514d5b405faf8999800e96c2e)

- **作者**: Lee Nau
- **时间**: 2026-12-22T14:39:42Z
- **提交信息**: [Fix] moe: Quantize online MXFP8 experts for FlashInfer MegaMoE (#60244)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [186e8e9](https://github.com/sgl-project/sglang/commit/186e8e9be16de4c6fd688aca8757379681169e46)

- **作者**: Lee Nau
- **时间**: 2026-12-22T13:39:09Z
- **提交信息**: [CI] scheduler: Widen the race window in the PP WAR-barrier control test (#60242)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [5b9e01c](https://github.com/sgl-project/sglang/commit/5b9e01cc447fbb1ed52749d61eb4f8e0fa4e02ab)

- **作者**: MatsueYu
- **时间**: 2026-12-22T13:31:56Z
- **提交信息**: [Feat] [NPU] moe: fast prep path for Ascend MegaMoE ascendc kernel (#58266)

### [3129038](https://github.com/sgl-project/sglang/commit/31290385b618978407e15314042cbe9cf40af727)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-22T12:40:03Z
- **提交信息**: Revert "[Perf] mamba: Use tensor views for SSD state reshaping (#56382)" (#60560)

### [2607296](https://github.com/sgl-project/sglang/commit/26072967db5a694d9217b3f95d170de0374944f8)

- **作者**: Ke Bao
- **时间**: 2026-12-22T12:36:37Z
- **提交信息**: [Fix] hicache: Reclaim only host pool shortfall in HostPoolGroup.alloc (#60529)

### [fe900a6](https://github.com/sgl-project/sglang/commit/fe900a67e34c89a648d1a448db52cdd2bb7caab7)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-22T12:22:18Z
- **提交信息**: [Fix] deepseek: Run DP-local shared experts once, in parallel with routed MoE (#59985)

### [6f46557](https://github.com/sgl-project/sglang/commit/6f4655793fc20125e8fab17c45b41cd6d68651bc)

- **作者**: Chaitanya Deshpande
- **时间**: 2026-12-22T12:22:10Z
- **提交信息**: [Fix] function_call: Drop undefined tools in GLM streaming like detect_and_parse (#56325)

Signed-off-by: Chaitanya Deshpande <dcchaitanyadeshpande@gmail.com>

### [da20af4](https://github.com/sgl-project/sglang/commit/da20af49d21dbbf88ca77e2e45253e5255ad719e)

- **作者**: Yuanchen Peng
- **时间**: 2026-12-22T12:22:02Z
- **提交信息**: [Fix] function_call: Preserve text around non-streaming Ling3 tool calls (#57831)

Co-authored-by: Yuanchen Peng <172122604+huadeng408@users.noreply.github.com>

### [a0f9fb6](https://github.com/sgl-project/sglang/commit/a0f9fb6805011276c3f9d3c868071a519b57d189)

- **作者**: torpedo_leaf
- **时间**: 2026-12-22T12:21:55Z
- **提交信息**: [Fix] custom-all-reduce: hash UUID/MIG P2P cache filenames and scope NVML init (#54353)

Co-authored-by: Gemini 4 Neon (High) <google@noreply.invalid>

### [c6b8baa](https://github.com/sgl-project/sglang/commit/c6b8baa498812aacbfffa14bb201b159a19238fd)

- **作者**: sglang-bot
- **时间**: 2026-12-22T12:21:47Z
- **提交信息**: [Chore] release: Bump docs install version to 1.0.1 (#59517)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [036fbf7](https://github.com/sgl-project/sglang/commit/036fbf7997383a9eceda080a54e8a18de08122c9)

- **作者**: Wenqi Zhang
- **时间**: 2026-12-22T12:20:04Z
- **提交信息**: [Perf] [NVIDIA] gdn: Tune SM120 verify V-tiles and fuse lossless tuple commit (#57301)

### [8a81f38](https://github.com/sgl-project/sglang/commit/8a81f38894a285a8932b22ae884f5a5c82630158)

- **作者**: Johnson
- **时间**: 2026-12-22T12:18:20Z
- **提交信息**: [Fix] [NVIDIA] gdn: Return chunk states from the CuTe DSL prefill for radix-cache tracking (#55827)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>

### [f8992c4](https://github.com/sgl-project/sglang/commit/f8992c40f5c453e98390fa7575f52a414316c5a8)

- **作者**: Peng Xingchen
- **时间**: 2026-12-22T12:11:03Z
- **提交信息**: [Perf] [NPU] MTP: Eliminate two sequence-length D2H transfers during prefill (#56494)

### [5220099](https://github.com/sgl-project/sglang/commit/52200994ca07f99b0341e6526e51aac269d3ccb2)

- **作者**: JimmyMeng
- **时间**: 2026-12-22T12:10:42Z
- **提交信息**: [Fix] [NVIDIA] moe: Restore deterministic small-batch alignment for MXFP4 Marlin (#58404)

Signed-off-by: Mengmj <34678846+Mengmj@users.noreply.github.com>

### [bed7194](https://github.com/sgl-project/sglang/commit/bed7194cd1e4b8c4be9f5e6b9bb005459f645af1)

- **作者**: Aarne Talman
- **时间**: 2026-12-22T10:47:13Z
- **提交信息**: [Feat] [AMD] deterministic: Allow the dsa attention backend for GLM-5.3-Flash on gfx950 (#50078)

### [829fa9e](https://github.com/sgl-project/sglang/commit/829fa9ed1a082424846af4a3e0806437477996dc)

- **作者**: Caio Rocha
- **时间**: 2026-12-22T10:40:12Z
- **提交信息**: [Feat] MoE: Adding Support for MSCCL++ EP (#41565)

Co-authored-by: Binyang Li <binyli@microsoft.com>

### [25411fd](https://github.com/sgl-project/sglang/commit/25411fdb45b368a6e3efec6d17ad9dec47b14a6c)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-22T09:11:05Z
- **提交信息**: [Fix] kernels: Keep only the message of the gfx950 FlyDSL KDA import error (#60487)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [0405bc2](https://github.com/sgl-project/sglang/commit/0405bc2adc05ca1bb9067421885b52be9e3c0adb)

- **作者**: ashwini rathi
- **时间**: 2026-12-22T09:05:56Z
- **提交信息**: [Test] [Intel] diffusion: Gate FLUX.2 bit-exact norm checks on torch < 2.16 (#60251)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c3ecce1](https://github.com/sgl-project/sglang/commit/c3ecce18447b5ffe90a7b166bf7c2f420478b0b3)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-22T08:46:33Z
- **提交信息**: [Perf] multimodal: Share NumPy image M-RoPE with token-space Qwen strategy (#60164)

### [2f6db0f](https://github.com/sgl-project/sglang/commit/2f6db0f44a8797f64c46693b08c192a7d6e9c511)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-22T08:39:45Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches with InferenceX main and 8 open PRs (#60473)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [58324b4](https://github.com/sgl-project/sglang/commit/58324b40e3fe6c4310aedfeb9bec3345bcbeb473)

- **作者**: Xinyi Song
- **时间**: 2026-12-22T08:21:40Z
- **提交信息**: [Perf] [AMD] dsv4: Pass the V4.1 shared expert to aiter MegaMoEv2 fused routes (#56082)

Co-authored-by: wunhuang <wunhuang@amd.com>

### [0e470cf](https://github.com/sgl-project/sglang/commit/0e470cfff0a18b593560368c4d3f23cbffaac816)

- **作者**: Aleksi Vesanto
- **时间**: 2026-12-22T08:15:50Z
- **提交信息**: [Perf] [AMD] Z-Image: Fold RoPE into the fused QK norm call on ROCm (#50793)

Co-authored-by: YC Yen-Ching Tseng <yctseng@amd.com>

### [4384398](https://github.com/sgl-project/sglang/commit/43843984ca164979979bf2ee11693fff9ba582a1)

- **作者**: Xinyi Song
- **时间**: 2026-12-22T08:03:29Z
- **提交信息**: [Perf] [AMD] dsv4: aiter MegaMoEv2 fused routes and ROCm router gate for V4.1 DEP on HIP (#54844)

Co-authored-by: kk <43161300+kkHuang-amd@users.noreply.github.com>
Co-authored-by: wunhuang <wunhuang@amd.com>

### [a7070f4](https://github.com/sgl-project/sglang/commit/a7070f44801b64d13d74b7b65fb3c5cd1415dc28)

- **作者**: EdwardXuy
- **时间**: 2026-12-22T08:02:08Z
- **提交信息**: [CI] [NPU] kimi_k3: Use pod-local triton cache for decode-prefix perf test (#60486)

### [f8d7ad1](https://github.com/sgl-project/sglang/commit/f8d7ad188576190a83fa4e77a4e3a732c342fa63)

- **作者**: ashwini rathi
- **时间**: 2026-12-22T07:59:19Z
- **提交信息**: [Fix] [Intel] mamba: Restore XPU page sizing for no_buffer hybrids [Hotfix] (#60408)

Co-authored-by: BBuf <1182563586@qq.com>

### [50e4f34](https://github.com/sgl-project/sglang/commit/50e4f34eb92c085edc68f9f557527eb58ae5123d)

- **作者**: ashwini rathi
- **时间**: 2026-12-22T07:54:41Z
- **提交信息**: [Test] [Intel] rerank: Compare XPU decoder-rerank scores with an FP32 HF reference (#60252)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2f0050e](https://github.com/sgl-project/sglang/commit/2f0050eaf9d9a4c45d670df3c993f4d0faf44fe8)

- **作者**: gjsheu
- **时间**: 2026-12-22T07:47:38Z
- **提交信息**: [Fix] [NPU] graph: Wait for input updates before first replay (#60014)

### [85bd9e7](https://github.com/sgl-project/sglang/commit/85bd9e78cecb044c60be720c57786c0937538726)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:42:57Z
- **提交信息**: [Fix] dllm: Reject prefill budgets smaller than one denoising block (#60323)

### [ba84ec2](https://github.com/sgl-project/sglang/commit/ba84ec29561152d12b4c9d8993f4288b2de63a44)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:42:24Z
- **提交信息**: [Refactor] dllm: Separate whole block checks from context sizing (#60322)

### [fd73697](https://github.com/sgl-project/sglang/commit/fd736975777ca77d40d0cf375e8b1d4070000c0a)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:41:51Z
- **提交信息**: [Fix] dllm: Retry rejected requests safely and recover from KV stalls (#60321)

### [32133fd](https://github.com/sgl-project/sglang/commit/32133fdee3167d4a0d452bff8c37f116a30ddcaa)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:41:20Z
- **提交信息**: [Refactor] dllm: Separate block scheduling from prefill accounting (#60320)

### [8c1f2b6](https://github.com/sgl-project/sglang/commit/8c1f2b649317931bd5b22f6ac500dd72eabeaf81)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:40:41Z
- **提交信息**: [Fix] mem_cache: Protect the previous checkpoint from overlapping writes (#60173)

### [93eb27a](https://github.com/sgl-project/sglang/commit/93eb27af8263bf74f95f85b88a6ac1e733f9a0ec)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:40:09Z
- **提交信息**: [Fix] mem_cache: Bind decode checkpoints to the launches that write them (#60046)

### [4a10b60](https://github.com/sgl-project/sglang/commit/4a10b601397c00a4d561aa9b6635f617572f8021)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:39:34Z
- **提交信息**: [Refactor] mem_cache: Separate prefill checkpoint selection from attention encoding (#60051)

### [92bee4a](https://github.com/sgl-project/sglang/commit/92bee4a2a94155af96ff21e0a671e67839892963)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:39:01Z
- **提交信息**: [Refactor] mem_cache: Move prefill resource pricing into memory budgets (#60050)

### [bbe2dfa](https://github.com/sgl-project/sglang/commit/bbe2dfa26391a57901fab049b76cf7b845dc48f4)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T07:38:30Z
- **提交信息**: [Refactor] scheduler: Scope provisional prefix matches to prefill admission (#60049)

### [d939836](https://github.com/sgl-project/sglang/commit/d939836d809b701c825b44d108e10775aa2a2d34)

- **作者**: Bingxu Chen
- **时间**: 2026-12-22T07:04:34Z
- **提交信息**: [CI] [AMD] ci: Use the runner's HF token in the 2-GPU diffusion step (#59390)

Co-authored-by: Michael <13900043+michaelzhang-ai@users.noreply.github.com>

### [735c833](https://github.com/sgl-project/sglang/commit/735c833f3c03259f3edc4dd4b4611e286df912dc)

- **作者**: ZY Y
- **时间**: 2026-12-22T06:54:14Z
- **提交信息**: [Test] [NPU] HiCache: Fix zero L2 host hit rate in DeepSeek-V4.1-Flash 1P1D Mooncake case (#60407)

### [e3af697](https://github.com/sgl-project/sglang/commit/e3af697c241e34fcadde2e6bd162f7ce21809b03)

- **作者**: yatholam
- **时间**: 2026-12-22T06:46:10Z
- **提交信息**: [Feat] [AMD] diffusion: Serve VDN-H3 (hybrid_window_attn_h3) on ROCm (#55356)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [9481bce](https://github.com/sgl-project/sglang/commit/9481bceea828b00a848a8ab9c3ef0e59f1af9463)

- **作者**: Siyuan Chen
- **时间**: 2026-12-22T06:32:22Z
- **提交信息**: [Feat] [NVIDIA] Deepseek-V4.1: Enable decode DP with Prefill CP on a colocate worker (#45729)

### [9da80b8](https://github.com/sgl-project/sglang/commit/9da80b824bfca968af04a224aedba97e30bd3cae)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-22T06:18:26Z
- **提交信息**: [Fix] inkling: Fix test_inkling_checkpoint_indices after #56648 (#60457)

Co-authored-by: Claude <noreply@anthropic.com>

### [a806a95](https://github.com/sgl-project/sglang/commit/a806a954b5ad93715a43ee49727b1f90d08241e2)

- **作者**: metamergebot
- **时间**: 2026-12-22T06:17:22Z
- **提交信息**: [Feat] mem_cache: Add sub_allocators property to SWATokenToKVPoolAllocator (#60390)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>

### [bd2c926](https://github.com/sgl-project/sglang/commit/bd2c9261a32f67d6f457706ecec875edaf41aaa8)

- **作者**: chaijiacheng888
- **时间**: 2026-12-22T06:11:49Z
- **提交信息**: [Feat] [NPU] diffusion: Support Qwen-Image 2.1 and Turbo on Ascend (#44056)

### [d1e208d](https://github.com/sgl-project/sglang/commit/d1e208d1d22f716d4291f6229189b32156369c51)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T06:01:23Z
- **提交信息**: [Test] attention: Set the TRTLLM draft fixture page limit from its table (#60451)

### [17781b8](https://github.com/sgl-project/sglang/commit/17781b8c98e98426ba1d2d7d25fffc0d11ac7ee9)

- **作者**: Shangming Cai
- **时间**: 2026-12-22T05:53:34Z
- **提交信息**: [Fix] disaggregation: Reset _transfer_state_bytes on speculative resend (#60450)

### [4d90920](https://github.com/sgl-project/sglang/commit/4d909207895f8ac7d3b39410bd4ea6645efd2eff)

- **作者**: Weiliang Liu
- **时间**: 2026-12-22T05:31:26Z
- **提交信息**: [Perf] disaggregation: Add prefill_start deferred decode allocation policy (#50467)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [52dd2f9](https://github.com/sgl-project/sglang/commit/52dd2f9aa45d9b608096ca51c487da7da101d414)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T04:00:02Z
- **提交信息**: [Fix] CI: Add pytest entry points for FP8 linear and amax tests (#60425)

### [9a1e671](https://github.com/sgl-project/sglang/commit/9a1e671359c7d2bf0065dbac4eac5de38eab7103)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T03:54:42Z
- **提交信息**: [CI] fp8: Format deterministic linear tests with Ruff (#60420)

### [aa1943c](https://github.com/sgl-project/sglang/commit/aa1943c7afe46ff7df0424c91597772112dae0a7)

- **作者**: Liu Zhenlong
- **时间**: 2026-12-22T03:32:56Z
- **提交信息**: [Perf] [AMD] quantization: Use value-only FP8 amax reduction (#57262)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [9d34d63](https://github.com/sgl-project/sglang/commit/9d34d6389e55ed6a6164468659afeac56b8db516)

- **作者**: Liu Zhenlong
- **时间**: 2026-12-22T03:32:49Z
- **提交信息**: [Perf] mamba: Use tensor views for SSD state reshaping (#56382)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [2a2cb9b](https://github.com/sgl-project/sglang/commit/2a2cb9bef819519603360421ad5c921364b2d88e)

- **作者**: Tongyu Yang
- **时间**: 2026-12-22T03:32:43Z
- **提交信息**: [Fix] fp8: Route apply_fp8_linear through deterministic Triton schedule in batch-invariant mode (#55965)

Co-authored-by: Tongyu Yang <7758466+taylorty@users.noreply.github.com>
Co-authored-by: rf-liu <214594839+rf-liu@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [02bc481](https://github.com/sgl-project/sglang/commit/02bc4812116fbb01ab5f4356dcdb5ad7d2bcb478)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T03:27:28Z
- **提交信息**: [Fix] sglang-processor: Build DeepSeek fastokens from checkpoint JSON with tokenizers 1.0 (#60404)

### [c7a0aed](https://github.com/sgl-project/sglang/commit/c7a0aed72d62ad07cefd7bc310d70cbdc9e9d8a8)

- **作者**: Ziyang Zhao
- **时间**: 2026-12-22T03:18:15Z
- **提交信息**: [Feat] diffusion: Add offline action-conditioned video generation for ABot-World Iris (#56532)

Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>

### [151b619](https://github.com/sgl-project/sglang/commit/151b619e5a1326e919f9e25e88f77a85cd567f75)

- **作者**: DeepSleep
- **时间**: 2026-12-22T03:17:54Z
- **提交信息**: [Feat] [NPU] dcp: Support Kimi K3.1 (#51689)

### [2f7e8cd](https://github.com/sgl-project/sglang/commit/2f7e8cd161ec318298b892e52fd11411523aa418)

- **作者**: DeepSleep
- **时间**: 2026-12-22T03:16:21Z
- **提交信息**: [Perf] [NPU] dcp: Replicate Q for dense MLA and DSA decode and verification (#57933)

### [a8ed05b](https://github.com/sgl-project/sglang/commit/a8ed05bc63db889e6da7ee8b8b138fce5115ae29)

- **作者**: McZyWu
- **时间**: 2026-12-22T03:14:05Z
- **提交信息**: [Fix] [NPU] attention: Use compressed sliding-window masks for eager FIA decode (#59307)

### [2a22cba](https://github.com/sgl-project/sglang/commit/2a22cba639371b72c9986710638081b4d9c42685)

- **作者**: Serge Panev
- **时间**: 2026-12-22T02:59:09Z
- **提交信息**: [Feat] hicache: Stream oversized buffer_only storage restores in chunks (#54882)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [9d16b6b](https://github.com/sgl-project/sglang/commit/9d16b6be404674de8e0ceec376ecbcd9d98a9310)

- **作者**: feih-nv
- **时间**: 2026-12-22T02:56:21Z
- **提交信息**: [Feat] [NVIDIA] moe: Run deterministic BF16 MoE on FlashInfer's batch-invariant MoELayer (#58031)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [80736f9](https://github.com/sgl-project/sglang/commit/80736f9c1109475f3c386f1052cd461e3f2d2a91)

- **作者**: shyeh25
- **时间**: 2026-12-22T02:55:22Z
- **提交信息**: [Feat] [NVIDIA] megakernel: Register a spec's SGLang hooks only with --enable-nvidia-megakernel (#58224)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [9532638](https://github.com/sgl-project/sglang/commit/9532638753cf7b3eb09ec105471bf94840a1d62c)

- **作者**: NVShreyas
- **时间**: 2026-12-22T02:54:29Z
- **提交信息**: [Feat] nemotron_shortcut: Offload SDSA index keys through HiCache (#58106)

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [acaa4bb](https://github.com/sgl-project/sglang/commit/acaa4bb8e6c00c0d4bb35dcb3beb68495038ba59)

- **作者**: Kunal Goswami
- **时间**: 2026-12-22T02:53:06Z
- **提交信息**: [Fix] distributed: pass contiguous tensors to torch process-group reduce_scatter and PP P2P sends (#58530)

Co-authored-by: Kunal Goswami <182695189+dataproblems@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [4f6e0af](https://github.com/sgl-project/sglang/commit/4f6e0af328e8549ccc42647175325002813f5bf3)

- **作者**: Ma Mingfei
- **时间**: 2026-12-22T02:51:47Z
- **提交信息**: [Perf] [CPU] cpu-kernels: Unify fast FP8-to-BF16 conversion and optimize exact LUT path (#60220)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [f005a31](https://github.com/sgl-project/sglang/commit/f005a312c0fe5a5a86d493f4fc6283e87bb271e7)

- **作者**: akhilg-nv
- **时间**: 2026-12-22T02:48:23Z
- **提交信息**: [Perf] dsa: Reuse compiled CuTe paged MQA logits across workers (#59383)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [5115e56](https://github.com/sgl-project/sglang/commit/5115e56e6556f176a9c16b05c2b5a4746f7d20d4)

- **作者**: Zhiyi Hong
- **时间**: 2026-12-22T02:47:06Z
- **提交信息**: [Perf] [NVIDIA] dsv41: Shard static verify indexer rows on SM120 (#60078)

### [5769ead](https://github.com/sgl-project/sglang/commit/5769eadf69f36d98c29841afdf8b5f634ca226bf)

- **作者**: shyeh25
- **时间**: 2026-12-22T02:46:51Z
- **提交信息**: [Feat] [NVIDIA] model/ergo: Support ModelOpt NVFP4 routed experts (#58898)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [c6dd3aa](https://github.com/sgl-project/sglang/commit/c6dd3aa3bcc8f7cda80f57e2f336d9b26175d9da)

- **作者**: zhs
- **时间**: 2026-12-22T02:44:51Z
- **提交信息**: [Fix] moe: Handle Triton nightly versions in config fallback (#57983)

### [736d517](https://github.com/sgl-project/sglang/commit/736d51795c088c51713c8cceb8562947111567f6)

- **作者**: Butterfingrz
- **时间**: 2026-12-22T02:32:02Z
- **提交信息**: [Perf] diffusion: Lower Ulysses pipeline wave floor to 1 on PCIe (#55621)

### [2f7f6b8](https://github.com/sgl-project/sglang/commit/2f7f6b8147df23c1cde2cf3df564bb3992d97dad)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T02:30:59Z
- **提交信息**: [Perf] trtllm_mha: Translate unified decode page tables inside CUDA graphs (#60342)

### [6b92276](https://github.com/sgl-project/sglang/commit/6b922761dbbc0d70f3a8693dd78b88af2370226a)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T02:30:21Z
- **提交信息**: [Perf] mem_cache: Reduce host work for unified decode within existing pages (#60340)

Signed-off-by: Ying_Zhou <352412923@qq.com>
Signed-off-by: Shijin Zhang <75300765+Dovis01@users.noreply.github.com>
Co-authored-by: Dan Jiang <60529012+huaiyu-jiang@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Jane (Yuan) Xu <31798555+janeyx99@users.noreply.github.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>
Co-authored-by: 钱瑞源 <ruiyuanqian@foxmail.com>
Co-authored-by: Mick <mickjagger19@icloud.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Ying_Zhou <352412923@qq.com>
Co-authored-by: Youzhen Li <513388380@qq.com>
Co-authored-by: Shijin Zhang <75300765+Dovis01@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>
Co-authored-by: Wookje Han <52435620+wookjeHan@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Phạm Phú Lợi <127595669+phphlio1@users.noreply.github.com>
Co-authored-by: Kaixi <kaiximatteoc@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: howl <howeili@gmail.com>
Co-authored-by: nvjullin <jullin@nvidia.com>
Co-authored-by: Jessica Zhong <40467976+acisseJZhong@users.noreply.github.com>
Co-authored-by: McZyWu <zhuoyun.wu.23@ucl.ac.uk>

### [c9a29e1](https://github.com/sgl-project/sglang/commit/c9a29e11cb00aec947c10c53fe3309e61b92c37c)

- **作者**: McZyWu
- **时间**: 2026-12-22T02:18:30Z
- **提交信息**: [Fix] [NPU] moe: Preserve SwiGLU-OAI for unquantized MiniMax experts without A2A (#58326)

### [148dd2a](https://github.com/sgl-project/sglang/commit/148dd2a3639c2860b6969f4b1a63c789422921c9)

- **作者**: Wookje Han
- **时间**: 2026-12-22T02:09:49Z
- **提交信息**: [Perf] [NVIDIA] dflash: Reuse shared CUDA graph capture stream in DFlashAuxGraphRunner (#57369)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [b194675](https://github.com/sgl-project/sglang/commit/b19467543e8de63bb64c298847757c965e0a8231)

- **作者**: Jessica Zhong
- **时间**: 2026-12-22T02:09:27Z
- **提交信息**: [Fix] linear-attn: Track each full prefill graph replay's conv checkpoints in its own slots (#60230)

### [c95c734](https://github.com/sgl-project/sglang/commit/c95c7346836f267944f7fead752b83e4c3b9197a)

- **作者**: nvjullin
- **时间**: 2026-12-22T02:09:08Z
- **提交信息**: [Perf] spec: The draft-extend graph returns the top-1 proposal and DSA seed rows (#56648)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [d1a4518](https://github.com/sgl-project/sglang/commit/d1a4518906b489eb757e5574fbae31a5864baf70)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-22T02:08:22Z
- **提交信息**: [Fix] deepseek-v4.1: Clamp amax before scaling FP8 KV rows (#55624)

Co-authored-by: howl <howeili@gmail.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [40288d6](https://github.com/sgl-project/sglang/commit/40288d619ea0a8bbbcb79c9e521d60055cb21c6c)

- **作者**: Kaixi
- **时间**: 2026-12-22T02:07:30Z
- **提交信息**: [Fix] disaggregation: Deduplicate replicated DSA and DSA_TAIL mooncake transfers across heterogeneous attn_tp (#54815)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [eedda4b](https://github.com/sgl-project/sglang/commit/eedda4bcb7c1a2784aa92d2b1d96afa3e7bf7d12)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-22T02:06:28Z
- **提交信息**: [Perf] rust-server: Use fastokens for DeepSeek recipe prompts (#54638)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [c3b7ffe](https://github.com/sgl-project/sglang/commit/c3b7ffeaede5135d7908f6b438c70dbe5c59334f)

- **作者**: Wookje Han
- **时间**: 2026-12-22T02:05:40Z
- **提交信息**: [Perf] [NVIDIA] muse-spark: Build the routed-MoE routing metadata on router stream (#47561)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [1433bf9](https://github.com/sgl-project/sglang/commit/1433bf945d2cdfb8829722db1608228cf579463f)

- **作者**: Shijin Zhang
- **时间**: 2026-12-22T02:04:04Z
- **提交信息**: [Fix] openai: Preserve integers beyond 64 bits across JSON request and tool-argument parsing (#58043)

Signed-off-by: Shijin Zhang <75300765+Dovis01@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [e97f27c](https://github.com/sgl-project/sglang/commit/e97f27cfc124fdd01d2c608e97cf98e0dc3adf40)

- **作者**: Youzhen Li
- **时间**: 2026-12-22T01:56:57Z
- **提交信息**: [Fix] multimodal: Fix MiniCPM-V 4.6/4.7 video preprocessing CUDA/CPU device mismatch (#60237)

### [8f718f9](https://github.com/sgl-project/sglang/commit/8f718f9fa76ef9cdbc5c44bc4f62a85eef5eb794)

- **作者**: Ying_Zhou
- **时间**: 2026-12-22T01:53:18Z
- **提交信息**: [Feat] [MUSA] minimax-h3: Enable MiniMax-H3-Image runtime support (#50713)

Signed-off-by: Ying_Zhou <352412923@qq.com>

### [ee1efcc](https://github.com/sgl-project/sglang/commit/ee1efcc6747468cdcf751f581ce00112bca09c0d)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T01:25:31Z
- **提交信息**: [Fix] ci: Separate DMTP mask config lookup from draft model calls (#60353)

### [68d35e1](https://github.com/sgl-project/sglang/commit/68d35e16db26696cb1df3054639eba74184eb1b3)

- **作者**: Mick
- **时间**: 2026-12-22T01:21:02Z
- **提交信息**: [Doc] cookbook: Add v1.0.1 single-node NVIDIA BF16 scaling recipes for Wan2.2 and MiniMax-H3 (#60346)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [228b673](https://github.com/sgl-project/sglang/commit/228b6735b736982f904509c0f4a68b354abca1ee)

- **作者**: Cheng Wan
- **时间**: 2026-12-22T01:18:07Z
- **提交信息**: [Perf] scheduler: Reduce per-request CPU work in decode result processing (#60341)

### [cb7bfd2](https://github.com/sgl-project/sglang/commit/cb7bfd2992eb5e979d0071c29d524e976ce724b7)

- **作者**: 钱瑞源
- **时间**: 2026-12-22T01:07:10Z
- **提交信息**: [Perf] [NPU] qwen3.8-flash-next: Optimize sparse attention and prefill on A3 (#52107)

### [3c23c76](https://github.com/sgl-project/sglang/commit/3c23c76b288397a51b0885ae26ec469046246d5c)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-22T00:48:01Z
- **提交信息**: [Perf] scheduler: Batch linker ingress probes for session labels (#60117)

### [707deb8](https://github.com/sgl-project/sglang/commit/707deb8b9d5b99bfa94b4f37cba10665b67707fd)

- **作者**: Jane (Yuan) Xu
- **时间**: 2026-12-22T00:46:31Z
- **提交信息**: [Perf] [NVIDIA] kernels/gemm: Skip zero-byte CUTLASS workspaces on SM90 (#59485)

### [f044fe7](https://github.com/sgl-project/sglang/commit/f044fe7574f97ed2c89eedfa9eeb384276f30853)

- **作者**: Dan Jiang
- **时间**: 2026-12-22T00:45:08Z
- **提交信息**: [Perf] [NVIDIA] minimax-m3: Serve the SM90 FP8-KV sparse prefill on its dense paths (#55242)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [49a9eef](https://github.com/sgl-project/sglang/commit/49a9eef7d5cbaa880fc3ed5b8dd52792e6544faa)

- **作者**: Jiayao Zhang 张嘉瑶
- **时间**: 2026-12-22T00:28:06Z
- **提交信息**: [Perf] diffusion: Fuse Cosmos3-LiDAR QK L2-norm, AxialRoPE, and circular pad (#56315)

Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: mingfeima <mingfei.ma@intel.com>

### [e972148](https://github.com/sgl-project/sglang/commit/e9721481a2444abb7c2dbb70f74024b7caf34c1a)

- **作者**: Zitong
- **时间**: 2026-12-22T00:16:37Z
- **提交信息**: [Perf] [AMD] muse-spark: Run gfx950 decode layers on TLX collectives and tensor-parallel MXFP4 experts (#57078)

### [7785cee](https://github.com/sgl-project/sglang/commit/7785ceedc933b7239a5c88abe29015d79317209f)

- **作者**: Zitong
- **时间**: 2026-12-22T00:09:00Z
- **提交信息**: [Perf] [AMD] kernels: Update gfx950 TLX ops to upstream and add opt-in Muse Spark paths (#51303)

Co-authored-by: Xinyi Song <xinyisong0111@gmail.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-23
**监控日期**: 2026-12-22
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1322
- **最后更新**: 2026-12-23T00:52:01Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: R0CKSTAR

## AI分析总结

## 提交分析：cache-dit 仓库昨日提交 [66e535c]

### 1. 主要更新类型
**功能新增为主，辅以文档更新与 Bug 修复**。该提交是一次完整的平台适配工作：新增 MUSA（摩尔线程）GPU 平台支持，包含功能实现、测试补充、文档编写以及 profiler 导出问题的修复。

### 2. 关键变更点及其与项目方向的关系
- **新增 MusaPlatform 抽象**：引入 MCCL 通信后端和 `MUSA_VISIBLE_DEVICES` 设备元数据，与项目"Cache、并行、量化、CPU Offload"的核心能力对齐，使并行与设备管理逻辑可扩展到非 NVIDIA 硬件。
- **torchada 集成与降级策略**：MUSA 支持通过 torchada 库实现，采用延迟导入（inline import）并在 ImportError 时回退 CPU，保持了对纯 CUDA/CPU 用户的零侵入。
- **依赖与安装配置**：将 `torchada>=0.1.122` 纳入 `musa` extra，`core` 保持独立，延续了轻量核心 + 可选扩展的依赖设计。
- **配套测试**：新增平台选择逻辑与 torchada 回退路径的测试，保障多平台分支的稳定性。
- **文档与修复**：安装说明迁移到用户指南并重命名为 `MTHREADS_GPU.md`；修复 MUSA 环境下 torch profiler trace 无法导出的问题。

### 3. 对项目的影响和潜在意义
- **扩大硬件生态**：作为 PyTorch 原生推理引擎，支持 MUSA 意味着 cache-dit 可在摩尔线程国产 GPU 上运行，触达国产算力用户群。
- **验证平台抽象的可扩展性**：MUSA 是继 CUDA 之后的又一后端，证明平台层设计具备良好通用性，后续接入其他加速卡（如寒武纪、海光等）成本更低。
- **对国内部署友好**：在国产化替代趋势下，此举增强项目在政企、信创场景的可用性与吸引力。

### 4. 值得关注的技术点
- **导入顺序约定**：要求 MUSA 解析在 CUDA 之后，且 torchada 必须内联导入，这一顺序敏感的初始化逻辑依赖测试守护，是潜在的脆弱点。
- **CPU 回退设计**：ImportError 静默回退 CPU 虽提升健壮性，但可能掩盖环境配置错误，用户需注意日志提示。
- **profiler 兼容性修复**：说明 torch profiling 与新平台后端存在适配缺口，多平台下性能分析工具链仍需持续打磨。
- **MCCL 通信库**：摩尔线程自研通信库的引入，关系到多卡并行训练/推理在该平台上的性能表现，值得关注后续基准数据。

### 5. 基于项目背景对发展的影响
cache-dit 定位为面向 DiT（Diffusion Transformer）模型的高性能推理引擎，其竞争力依赖广泛的硬件覆盖与稳定的多平台抽象。本次提交通过一次 PR 完成从平台层、依赖、测试到文档的全链路适配，体现了项目对多后端架构的成熟度，也呼应 README 强调的"并行、量化、CPU Offload"能力在异构硬件上的落地。这一变化将帮助项目在国产 GPU 生态中建立先发优势，吸引更多异构算力用户，同时为后续更多平台的并行开发提供了可复用的适配范式，推动 cache-dit 从"PyTorch 原生引擎"向"跨硬件统一推理基础设施"演进。

## 详细提交记录

### [66e535c](https://github.com/vipshop/cache-dit/commit/66e535cc01394c7f0349148eab46b1ff403463ca)

- **作者**: R0CKSTAR
- **时间**: 2026-12-22T02:40:03Z
- **提交信息**: feat: add MUSA (MooreThreads) platform support via torchada (#1576)

* feat: add MUSA platform support via torchada

- resolve MUSA after CUDA and import torchada inline, with CPU fallback on ImportError
- add MusaPlatform with MCCL and MUSA_VISIBLE_DEVICES device metadata
- include core in the musa extra, require torchada>=0.1.122, and document import order
- add MUSA platform selection and torchada fallback tests

* style: format MUSA platform files

Refs: https://github.com/vipshop/cache-dit/pull/1576

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

* docs: move MUSA installation instructions to user guide

Refs: https://github.com/vipshop/cache-dit/pull/1576
Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

* docs: rename MUSA guide to MTHREADS_GPU.md

Refs: https://github.com/vipshop/cache-dit/pull/1576
Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

* fix: export MUSA torch profiler traces

Refs: https://github.com/vipshop/cache-dit/pull/1576
Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

---------

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-23
**监控日期**: 2026-12-22
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99366
- **最后更新**: 2026-12-23T02:02:00Z

## 提交统计

- **昨日提交总数**: 96
- **提交者数量**: 69
- **主要提交者**: Misha Goin, Shengqi Chen, Bo Xu

## AI分析总结

# vLLM 昨日提交分析（共 96 条）

## 一、主要更新类型

- **Bug 修复占比最高**，约半数，覆盖 Transformers 后端、KV Offload、投机解码、MoE、多模态、调度与模型加载等模块。
- **性能优化**约 20 条，集中在投机解码验证、KV Offload 重叠执行、MoE GEMM、GPU/ARM 内核与路由融合、CUDA Graph、稀疏解码。
- **CI/构建与 Docker** 约 10 条，含 CUDA 镜像分层瘦身、ROCm/XPU 测试分片与依赖锁定。
- **功能新增**：EKA-1、Ergo-NVFP4 检查点、Nemotron FP8 索引器、RL 权重校验、Expert LoRA（Humming MoE）、XPU 与 Mooncake KV 连接器增强、GLM-5.3 Hygon INT4 W4A8 配方。
- **重构与安全**：Dockerfile 分阶段重构；Rust 前端改用 OpenSSL 做 API key 与共享内存句柄认证。

## 二、关键变更点及与项目方向的关系

- **KV 管理是高频主题**（十余条）：统一 KV 准入与预留记账（#75724）、跨层共享事件构建器、抢占溢出与模型执行重叠、修正背压与游标逻辑；修复异步 KV 加载失败后调度阻塞、KV offload 等待计划重提交、MIG 按 UUID 解析——直接支撑 README 强调的"廉价、快速"LLM 服务目标。
- **投机解码持续打磨**：按输入宽度限制 FlashInfer all-reduce、修正量化草稿模型模块映射、分离验证阶段 KV 读取计价、draft_lm_head_quantization 支持 fp32 目标头（#75378）、Mistral 5 MTP 残差路径修复，兼顾吞吐与正确性。
- **Transformers 后端与多模态修复密集**：图像裁剪分配、M-RoPE 缓冲区按通道数 sizing（#73807）、MLA 检测、2-D 图像拒绝、音频单声道归一化与帧去交织、Step3-VL、Qwen2.5-VL 视频网格修复，增强兼容性与输入鲁棒性。
- **内核现代化**：CuTe DSL 内核迁移（DSv4.1）并清理 Ampere 过时内核，Marlin、CUTLASS、Triton MoE、LUT-B SM107、cuteDSL 路由 GEMM、SM90 稀疏解码、ARM MoE 优化持续投入。
- **硬件多样性**：XPU（Intel）修复与测试扩展、ARM 与国产芯片路径，体现跨平台战略。
- **模型加载安全**：fastsafetensors 下 CPU 卸载分片误写 GPU 修复（#71712）及 fit planner 内存上限，降低大模型加载 OOM 与数据损坏风险。
- **Docker/CI 优化**：单提交减少约 181MB 拉取量，降低开发与分发成本。

## 三、对项目的影响和潜在意义

KV 记账与背压的多轮修正说明该子系统正走向成熟，为分层显存/离线 KV 池铺平道路；调度与 KV 加载修复减少生产环境死锁风险。内核优化巩固推理性能优势。模型增删（移除 Ling 1.x 的 BailingMoe、新增 EKA-1）体现对模型生命周期的主动管理。RL 链路（AuxOutput 排水、部分权重直接重载、Nemotron 辅助隐藏状态）服务 RLHF 工作流。AI 代理（Claude、Codex、vllm-agent 等）深度参与，反映项目已拥抱 AI 辅助开发。

## 四、值得关注的技术点

- KV admission/reservation 统一记账（#75724）
- 量化投机解码的 fp32 目标头支持（#75378）
- fastsafetensors 分片误写 GPU（#71712）
- M-RoPE 按通道数 sizing（#73807）
- OpenSSL 认证替换自实现哈希（#73669/#73738）
- Expert LoRA 与 Mooncake 连接器多组件 KV cache 修复

## 五、基于项目背景对发展的影响

本批提交从三条主线推进"人人可用的简易、快速、廉价 LLM 服务"愿景：一是通过 KV Offload、投机解码与内核融合降低单位 token 成本；二是通过镜像瘦身、CI 分片与依赖锁定降低工程部署门槛；三是通过密集修复与多硬件投入扩大可服务模型、输入形态与平台覆盖面。项目正从功能扩张期转向性能调优、系统可靠性与生产就绪度并重的阶段，为其在推理服务市场的持续领先地位奠定基础。

## 详细提交记录

### [91fbadf](https://github.com/vllm-project/vllm/commit/91fbadfd86164d84b02e5760b3a06191f5b25fcc)

- **作者**: Thang Nguyen
- **时间**: 2026-12-22T23:38:35Z
- **提交信息**: [6/6][CI/Build][Docker] Organize the CUDA Dockerfile into five phases and drop redundant ARGs/ENVs (#69987)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mgoin <mgoin64@gmail.com>

### [2cff168](https://github.com/vllm-project/vllm/commit/2cff16864dabd1e839f7a363e492ac28a5feebb7)

- **作者**: Luca Motz
- **时间**: 2026-12-22T22:24:41Z
- **提交信息**: [Bugfix] Remove `support_torch_compile`'s positional argument check (#76273)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [cacde44](https://github.com/vllm-project/vllm/commit/cacde44f53e584ad6330970f4ff82ec36d31bc27)

- **作者**: Kyle Sayers
- **时间**: 2026-12-22T22:24:20Z
- **提交信息**: [Recipe] Ergo: add the RedHatAI/Ergo-NVFP4 checkpoint (#76939)

### [c2262b3](https://github.com/vllm-project/vllm/commit/c2262b360784702853068f8b7881ccb046b4107a)

- **作者**: Harry Mellor
- **时间**: 2026-12-22T22:19:19Z
- **提交信息**: [Model] Remove BailingMoeForCausalLM (Ling 1.x) (#72793)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1f5165d](https://github.com/vllm-project/vllm/commit/1f5165d38d017673cc4989eb6604a373247cbd4c)

- **作者**: Luca Motz
- **时间**: 2026-12-22T22:17:19Z
- **提交信息**: [Bugfix][Transformers backend] Give each image all of its crops (#76641)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [1d741c0](https://github.com/vllm-project/vllm/commit/1d741c084eee032eabe41eda5812ecbf1342dbac)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-22T22:17:13Z
- **提交信息**: [Bugfix] Fall back to the default branch when the Hub cannot resolve a revision (#74615)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [b263452](https://github.com/vllm-project/vllm/commit/b263452e19099cc9588221e5e6a277d478f36ace)

- **作者**: Michael
- **时间**: 2026-12-22T22:17:06Z
- **提交信息**: [Bugfix][Transformers backend] Size the M-RoPE position buffer by the model's channel count (#73807)

Signed-off-by: ziangit <ziangsza@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [619932f](https://github.com/vllm-project/vllm/commit/619932fa6c7cbbb54e764567d2944dccbcedbb70)

- **作者**: Kar S
- **时间**: 2026-12-22T22:09:58Z
- **提交信息**: [Bugfix][Spec Decode] Fix packed_modules_mapping for quantized draft models (#70040)

Signed-off-by: kar100ai <178613451+kar100ai@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [1e35214](https://github.com/vllm-project/vllm/commit/1e352143e850f7be503ec25ffb5e687400ac5be0)

- **作者**: Francesco Fusco
- **时间**: 2026-12-22T22:09:50Z
- **提交信息**: [Perf][Spec Decode] Price adaptive verification KV reads separately from tokens (#74608)

Signed-off-by: Francesco Fusco <ffu@zurich.ibm.com>
Co-authored-by: Ekagra Ranjan <3116519+ekagra-ranjan@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [7707461](https://github.com/vllm-project/vllm/commit/770746126f230ab2bc72544c8c78072c560281d5)

- **作者**: Harry Mellor
- **时间**: 2026-12-22T21:42:44Z
- **提交信息**: [CI][Bugfix] Fix async KV load failure test after admission change (#76950)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [cf61f36](https://github.com/vllm-project/vllm/commit/cf61f36e420cdf2026ddbf9173e99c9786fc30da)

- **作者**: Misha Goin
- **时间**: 2026-12-22T21:19:48Z
- **提交信息**: [Frontend] Make `vllm download-kernels` work without a GPU and document it (#76550)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2e277a3](https://github.com/vllm-project/vllm/commit/2e277a3295442e415cf367eca101cef499e66db2)

- **作者**: Thang Nguyen
- **时间**: 2026-12-22T21:07:46Z
- **提交信息**: [5/6][-181M/717M per-commit pull][CI/Build][Docker] Split the CUDA test image into four COPY --link layers (#69986)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mgoin <mgoin64@gmail.com>

### [f233ea9](https://github.com/vllm-project/vllm/commit/f233ea9f55f5957f2be6d1bb51e792cf6a5219b1)

- **作者**: milesial
- **时间**: 2026-12-22T20:58:52Z
- **提交信息**: [Bugfix][Distributed] Bound FlashInfer all-reduce rows per input width (#74430)

Signed-off-by: Alexandre Milesi <milesial@users.noreply.github.com>
Signed-off-by: milesial <milesial@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1962218](https://github.com/vllm-project/vllm/commit/1962218ab44de15dace87130f2fe6274eec0ed51)

- **作者**: Bandham Manikanta
- **时间**: 2026-12-22T18:41:41Z
- **提交信息**: [Bugfix] Skip padding rows in dynamic per-tensor FP8 scale (#65734) (#65820)

Signed-off-by: Manikanta Bandham <bandhammanikanta@gmail.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: SRKRZ23 <161573062+SRKRZ23@users.noreply.github.com>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cc0e064](https://github.com/vllm-project/vllm/commit/cc0e064c8c36dcbe618204aa685004d758566c4d)

- **作者**: Moritz Scheele
- **时间**: 2026-12-22T18:40:40Z
- **提交信息**: [Spec Decode] Allow draft_lm_head_quantization with an fp32 target head (#75378)

Signed-off-by: Moritz Scheele <58433965+moritzscheele@users.noreply.github.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2be2f4d](https://github.com/vllm-project/vllm/commit/2be2f4d8b014837ce964b0560319ed61b7fa0692)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-22T18:12:02Z
- **提交信息**: [KV Offload] Share one stored KV event builder across tiers (#76225)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Guan-Ming Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1ef9527](https://github.com/vllm-project/vllm/commit/1ef9527aa76e8234d9d43ada7e0346882f9d7149)

- **作者**: Bo Xu
- **时间**: 2026-12-22T18:10:55Z
- **提交信息**: [Perf][KV Offload] Overlap preemption spills with model execution (#76091)

Signed-off-by: baichui2 <2276967920@qq.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3027638](https://github.com/vllm-project/vllm/commit/3027638284826dbf961e17f22b695688a1ef84d6)

- **作者**: abhik-soket
- **时间**: 2026-12-22T17:59:20Z
- **提交信息**: [Model] Add EKA-1 (EkaV1ForCausalLM) support (#73742)

Signed-off-by: Abhik Sarkar <abhik@soket.ai>
Signed-off-by: abhik-soket <abhik@soket.ai>
Co-authored-by: Antigravity <noreply@google.com>

### [1d22502](https://github.com/vllm-project/vllm/commit/1d22502093e57b0b8edbe2a4ee9d5c5ad42c80c2)

- **作者**: George Vlady
- **时间**: 2026-12-22T16:45:24Z
- **提交信息**: [Bugfix][Model Loader] Don't write CPU offloaded Engram/PLE shards to GPU in fastsafetensors (#71712)

Signed-off-by: George Vlady <gvlady@modal.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [d37e1b9](https://github.com/vllm-project/vllm/commit/d37e1b96d0ca89dbf4619b5badabb04a3ba81455)

- **作者**: stefankoncarevic
- **时间**: 2026-12-22T16:40:49Z
- **提交信息**: [CI][ROCm] Shard the MI355 multimodal PPL group three ways (#75598)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [e1f7583](https://github.com/vllm-project/vllm/commit/e1f75835d62144258d05ea90d75dd466c0a74282)

- **作者**: Nick Hill
- **时间**: 2026-12-22T16:32:54Z
- **提交信息**: [Bugfix][Core] Unify KV admission and reservation accounting (#75724)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Jonguk Cheong <jdal3031@snu.ac.kr>
Co-authored-by: Krish Chaudhary <krishchaudhary1008@gmail.com>
Co-authored-by: Chenxi Ma <114001934+algebra-MCX@users.noreply.github.com>
Co-authored-by: drago1234 <32420036+drago1234@users.noreply.github.com>
Co-authored-by: 君士坦丁 <2260891073@qq.com>
Co-authored-by: rebel-jinhwan <jinhwan.suk@rebellions.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [de6c57b](https://github.com/vllm-project/vllm/commit/de6c57b3a1b586527be2f66134be88f963e6b5dc)

- **作者**: Tyler Michael Smith
- **时间**: 2026-12-22T16:11:57Z
- **提交信息**: [Perf][EPLB] Use `cpu_all_reduce_` for the NIXL post-read barrier (#76566)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c846675](https://github.com/vllm-project/vllm/commit/c846675a62fa5ea0a946650bfbf9dedd47b24882)

- **作者**: stefankoncarevic
- **时间**: 2026-12-22T15:58:52Z
- **提交信息**: [ROCm] Bump DeepEP to pick up the intranode combine deadlock fix (#76844)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [6f53a53](https://github.com/vllm-project/vllm/commit/6f53a53e131c6d61f620c93ebf29446a0cce5827)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-22T15:43:56Z
- **提交信息**: [CI] Adjust the Mooncake seeding time limit and disable model share test autotuning (#76874)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [72a9316](https://github.com/vllm-project/vllm/commit/72a93161235997eabd47417a91e3c50b06b8ca52)

- **作者**: Misha Goin
- **时间**: 2026-12-22T15:29:28Z
- **提交信息**: [Kernel] Share one support check across the linear kernel selectors (#76558)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4afd880](https://github.com/vllm-project/vllm/commit/4afd8804c39162e729babd75b34af1a41748ee8b)

- **作者**: roigarnettNvidia
- **时间**: 2026-12-22T15:29:25Z
- **提交信息**: [Bugfix][Nemotron Shortcut] Use the aligned block size for the SDSA MTP indexer (#76407)

Signed-off-by: Roi Garnett <rgarnett@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [60d4f19](https://github.com/vllm-project/vllm/commit/60d4f1958a7c78886fa434c3434e8f7c9c9ed571)

- **作者**: Katsumi Takeuchi
- **时间**: 2026-12-22T15:28:06Z
- **提交信息**: [Bugfix][KV Offload] Anchor DFlash draft lookup at the request end (#76717)

Signed-off-by: Katsumi Takeuchi <contact@recutita.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0eca8df](https://github.com/vllm-project/vllm/commit/0eca8df081658bd96169ad755c2c8df91ebf3769)

- **作者**: Misha Goin
- **时间**: 2026-12-22T15:27:16Z
- **提交信息**: [Perf][Qwen3.5] Quantize MXFP8 inside FlashInfer's fused all-reduce norm (#76590)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9e08252](https://github.com/vllm-project/vllm/commit/9e08252e96c3c9220df4d68d6c0d03fce66d8493)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-22T14:45:32Z
- **提交信息**: [Bugfix][KV Offload] Keep serve claims out of store back-pressure (#76257)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ebaaa1b](https://github.com/vllm-project/vllm/commit/ebaaa1b5b5001cc5d0fc093d5a1e6cc332a1f59f)

- **作者**: Shengqi Chen
- **时间**: 2026-12-22T14:35:24Z
- **提交信息**: [Build] Trim redundant PTX from Marlin BF16, Hadacore and CUTLASS scaled MM (#76866)

Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [8df300d](https://github.com/vllm-project/vllm/commit/8df300dfe99d6379f466878b7976256bd167c61a)

- **作者**: Luca Motz
- **时间**: 2026-12-22T14:27:11Z
- **提交信息**: [Bugfix][Transformers backend] Load re-saved Sarvam and Param2MoE checkpoints (#76611)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7a2dd97](https://github.com/vllm-project/vllm/commit/7a2dd9753cc4bc0bf6c420d78ea73d9a138ad5bc)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-22T14:24:25Z
- **提交信息**: [KV Offload] Report keys offered while pending to the cache policy (#76468)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [39f20ce](https://github.com/vllm-project/vllm/commit/39f20ce08839d861169c9e3f29bc67353d4edb54)

- **作者**: Luca Motz
- **时间**: 2026-12-22T14:23:12Z
- **提交信息**: [Refactor][Transformers backend] Read `tie_word_embeddings` from the top-level config (#76832)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [f61804f](https://github.com/vllm-project/vllm/commit/f61804f65cff1ed7b14d79c51abfc7977b1c68fd)

- **作者**: Ronald
- **时间**: 2026-12-22T13:59:01Z
- **提交信息**: [Feature][RL] Extend the weight checker to draft models (#68642)

Signed-off-by: Ronald1995 <ronaldautomobile@163.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0c59d81](https://github.com/vllm-project/vllm/commit/0c59d81af845d94a61a42435a171fc788ca1a5a5)

- **作者**: Isotr0py
- **时间**: 2026-12-22T13:54:59Z
- **提交信息**: [3/N][Fast Start] Synchronize compile caches in engine-to-engine model share (#74968)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: liusy58 <mg21330037@smail.nju.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c280ecc](https://github.com/vllm-project/vllm/commit/c280ecc0270e5140afa7880ba919e19ab123e96b)

- **作者**: Trevor Lee
- **时间**: 2026-12-22T13:46:17Z
- **提交信息**: [Bugfix][KV Connector][Mooncake] Propagate KV checksums in MooncakePullConnector (#74530)

Signed-off-by: trevor <834533583@qq.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [8baaada](https://github.com/vllm-project/vllm/commit/8baaada02f8e4187ee5b21fbb0b38290eedbb304)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-22T13:42:08Z
- **提交信息**: [CI] Disable FlashInfer autotuning in the DeepSeek-V4.1 model share test (#76859)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [1fc7506](https://github.com/vllm-project/vllm/commit/1fc7506707649c2136cb4283d58cc497baf1d8f2)

- **作者**: stefankoncarevic
- **时间**: 2026-12-22T13:39:05Z
- **提交信息**: [Bugfix][Test] Let the weight transfer reload stub take keyword arguments (#76814)

Co-authored-by: vllm-agent <claw@inferact.ai>

### [28202a5](https://github.com/vllm-project/vllm/commit/28202a5c8dc844ef65bda3cfdff23170797c4e07)

- **作者**: Netanel Haber
- **时间**: 2026-12-22T13:24:00Z
- **提交信息**: [Perf][Model] Limit MoE workspace, keep fusion during offload and simplify GDP and SDSA setup (#75967)

Signed-off-by: Netanel Haber <58652339+netanel-haber@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [53ee395](https://github.com/vllm-project/vllm/commit/53ee395012dcbc0379bfb5d75e6455996fa77466)

- **作者**: Bryan
- **时间**: 2026-12-22T13:16:19Z
- **提交信息**: [Perf][Kernel] LUT-B SM107: relinquish the TMEM allocation permit right after alloc (#76255)

Signed-off-by: Oseltamivir <58582368+Oseltamivir@users.noreply.github.com>

### [af29fcd](https://github.com/vllm-project/vllm/commit/af29fcd74e3b5c26696e243227f9719f06afd4a1)

- **作者**: Chendi.Xue
- **时间**: 2026-12-22T13:00:19Z
- **提交信息**: [CI][XPU] Run Triton unified attention kernel tests on Intel GPU (#66641)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a9696c0](https://github.com/vllm-project/vllm/commit/a9696c0afa4bc29260fb3a71c6a04b6d6db4a73d)

- **作者**: Shanshan Shen
- **时间**: 2026-12-22T12:59:31Z
- **提交信息**: [ROCm][Perf][DSv4.1] Fuse EPLB routes into the amd-kernels router (#75197)

### [ddb0e20](https://github.com/vllm-project/vllm/commit/ddb0e20caec42a5946b7555d264f674bf84dbe35)

- **作者**: chuan932
- **时间**: 2026-12-22T12:24:44Z
- **提交信息**: [Bugfix][MoE] Warm up the Triton fused MoE GEMMs (#55268)

Signed-off-by: chao.huan <chao.huan@nio.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e945383](https://github.com/vllm-project/vllm/commit/e9453839601e68974c5e3d57482c7d2d4d71649a)

- **作者**: Mook
- **时间**: 2026-12-22T12:08:54Z
- **提交信息**: [Bugfix][Transformers backend] Fix placeholder for string-content chat templates (#75281)

Signed-off-by: godmook <cmoh4135@naver.com>

### [d484b70](https://github.com/vllm-project/vllm/commit/d484b70eb93b5dd5e0bf6c7fd1a1a83992a2be85)

- **作者**: milesial
- **时间**: 2026-12-22T12:06:23Z
- **提交信息**: [Perf][MoE] Group Nemotron Shortcut BF16 routes for both GEMMs (#73932)

Signed-off-by: Alexandre Milesi <milesial@users.noreply.github.com>
Signed-off-by: milesial <milesial@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [2f419eb](https://github.com/vllm-project/vllm/commit/2f419ebfa4beb5bd3c6514590607a3f897a5f44c)

- **作者**: roigarnettNvidia
- **时间**: 2026-12-22T12:02:43Z
- **提交信息**: [Model] Support FP8 indexer in Nemotron Shortcut (#74891)

Signed-off-by: Netanel Haber <nhaber@nvidia.com>
Signed-off-by: Roi Garnett <rgarnett@nvidia.com>
Co-authored-by: Netanel Haber <nhaber@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [74bfc6e](https://github.com/vllm-project/vllm/commit/74bfc6e2af187a57f6c15730220f9da8db45d44a)

- **作者**: Yusheng Wu
- **时间**: 2026-12-22T11:53:33Z
- **提交信息**: [MM] Support mm_device_do_normalize for SigLIP2 NaFlex (#76256)

Signed-off-by: Yusheng Wu <im.yushengwu@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7ac6bdd](https://github.com/vllm-project/vllm/commit/7ac6bdd52a8df98ebb461b154887216195c33882)

- **作者**: Rahul Kumar
- **时间**: 2026-12-22T11:20:58Z
- **提交信息**: [Perf][MoE][SM12x] Enable cuteDSL ll_fp32w router GEMM on SM12x (#75615)

Signed-off-by: pctablet505 <55033230+pctablet505@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [66220da](https://github.com/vllm-project/vllm/commit/66220da43b1678b01f4eea0ef843404d5c9c8a8f)

- **作者**: Rémi Ouazan
- **时间**: 2026-12-22T11:16:22Z
- **提交信息**: [Transformers backend] Fix MLA detection in transformers backend (#75903)

Signed-off-by: remi_or <remi.pierre_o@orange.fr>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3b8085b](https://github.com/vllm-project/vllm/commit/3b8085b64d267b673d58db28aa51913496928bbf)

- **作者**: tk
- **时间**: 2026-12-22T10:48:46Z
- **提交信息**: [Model][Multimodal] Support mm_device_do_normalize for OpenVLA (#75899)

Signed-off-by: tryambak2019 <8782252+tryambak2019@users.noreply.github.com>

### [db7c12f](https://github.com/vllm-project/vllm/commit/db7c12f0675337de3af720093f2a18c5e1759f35)

- **作者**: Dylan
- **时间**: 2026-12-22T10:35:11Z
- **提交信息**: [Rust Frontend][Multimodal] Send Qwen2.5-VL the seconds per video grid (#76792)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3ab0e95](https://github.com/vllm-project/vllm/commit/3ab0e95d0e9ce7f6195576e8b300a97ee6b8754e)

- **作者**: Yutong Du
- **时间**: 2026-12-22T10:29:30Z
- **提交信息**: [Perf][Model] Reuse vision RoPE tables and rotate Q/K in place for PaddleOCR-VL (#74447)

Signed-off-by: Yutong Du <xduyuitown@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a13ac8e](https://github.com/vllm-project/vllm/commit/a13ac8e6c01d9c2f3324a5f0311ad9ac2ddc53dd)

- **作者**: Dylan
- **时间**: 2026-12-22T10:22:46Z
- **提交信息**: [Rust Frontend][Multimodal] Keep Step3-VL's patch metadata on the CPU (#76767)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [474194c](https://github.com/vllm-project/vllm/commit/474194c849f36904d27ffe384087f6d9a269bf87)

- **作者**: Dylan
- **时间**: 2026-12-22T10:21:48Z
- **提交信息**: [Rust Frontend][Multimodal] Fill Step3-VL patch windows past the image with black (#76803)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [be8896d](https://github.com/vllm-project/vllm/commit/be8896db263747928570fa989886fa34581b5d1b)

- **作者**: Ylean
- **时间**: 2026-12-22T10:11:57Z
- **提交信息**: [Bugfix][Multimodal] Recognize CHW uint8 tensors as images (#76768)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [cf4c93b](https://github.com/vllm-project/vllm/commit/cf4c93bca59ab6b3be5a64012e4f24d38874248b)

- **作者**: Pierre-Yves Le Borgne
- **时间**: 2026-12-22T09:55:53Z
- **提交信息**: [CI][XPU] Add a pip-compile hook for the XPU KV connector lock (#71983)

Signed-off-by: Pierre-Yves Le Borgne <pylaterreur@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [2a79bb2](https://github.com/vllm-project/vllm/commit/2a79bb20215ffb6a8b1ccbe45a2c20a6ddb3d209)

- **作者**: espace1
- **时间**: 2026-12-22T09:54:01Z
- **提交信息**: [Bugfix][KV Offload] Start the store cursor after own-confirmed offload hits (#76164)

Signed-off-by: espace1 <1369928798@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [747ad5e](https://github.com/vllm-project/vllm/commit/747ad5ee65bb3f7a8a29ae9e325bc6447297e97f)

- **作者**: Shanshan Shen
- **时间**: 2026-12-22T08:46:21Z
- **提交信息**: [ROCm][Docker] Bump AMD_KERNELS_TAG to v20261222.00+e6a4e44 (#76654)

Signed-off-by: shen-shanshan <467638484@qq.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [1c7be15](https://github.com/vllm-project/vllm/commit/1c7be15f41b89f00af1dba0e09ff5e55c1f8e628)

- **作者**: Tyler Michael Smith
- **时间**: 2026-12-22T08:21:18Z
- **提交信息**: [Rust Frontend] Use OpenSSL for API key hashing (#73669)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b48e8cc](https://github.com/vllm-project/vllm/commit/b48e8cc1f3c1b04a124ffd18f3a0e4b28d9f703e)

- **作者**: Tyler Michael Smith
- **时间**: 2026-12-22T08:20:49Z
- **提交信息**: [Rust Frontend] Use OpenSSL for shared-memory handle authentication (#73738)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5bf5220](https://github.com/vllm-project/vllm/commit/5bf5220d44e1a076639f0cc266202af1f210c0c8)

- **作者**: ningxiang chen
- **时间**: 2026-12-22T08:06:52Z
- **提交信息**: [Bugfix][Model] Drop unused logit_scale scaling in PaliGemma and Gemma3 MM (#73871)

Signed-off-by: Banana889 <3131902990@qq.com>
Co-authored-by: Antigravity <antigravity@google.com>

### [e350a5c](https://github.com/vllm-project/vllm/commit/e350a5cf4a02116a3a9a82e91be3dca4cfb4bf50)

- **作者**: Islam Assanov
- **时间**: 2026-12-22T08:06:22Z
- **提交信息**: [Test] Handle the E8M0 NaN encoding in the specialized decode reference (#73264)

Signed-off-by: Islam Assanov <islamassanov66@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c1db7d8](https://github.com/vllm-project/vllm/commit/c1db7d824325f14014426fc9cc38c2419b9d03cd)

- **作者**: lazymio
- **时间**: 2026-12-22T08:06:02Z
- **提交信息**: [Perf][Kernel][DSv4.1] Run the CuTe DSL mHC boundary on SM90 and clean Ampere obsolete kernels  (#75813)

Signed-off-by: lazymio <mio@lazym.io>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [952ea55](https://github.com/vllm-project/vllm/commit/952ea55b7c6627a41273f01439bc812baf9a14c5)

- **作者**: Tony Lin
- **时间**: 2026-12-22T08:02:11Z
- **提交信息**: [CI][XPU] Fix HiSparse host registration test mocks (#76190)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e1f1522](https://github.com/vllm-project/vllm/commit/e1f1522a6fc149398ae5ac9067b1d54292342537)

- **作者**: oscar Lin
- **时间**: 2026-12-22T07:56:59Z
- **提交信息**: [Bugfix][Rust Frontend] Parse Gemma 4 numbers with an exponent (#76272)

Signed-off-by: oscar Lin <245366439+oscar030406@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [492aa8a](https://github.com/vllm-project/vllm/commit/492aa8a8269804b2ac1b926d9cbbf435186cfc6a)

- **作者**: Teddy
- **时间**: 2026-12-22T07:56:28Z
- **提交信息**: [Bugfix][Parser] Prevent the Ergo tool grammar from masking a second `<ctrl2>` (#75736)

Signed-off-by: TDHSC <teddie.hoosc@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f7b648a](https://github.com/vllm-project/vllm/commit/f7b648a9d3e200bd4d6e6520411802ed6800a271)

- **作者**: CO18326
- **时间**: 2026-12-22T07:53:38Z
- **提交信息**: [Bugfix] Resolve MIG devices by UUID instead of by slot index (#75283)

Signed-off-by: Ishan Gambhir <ishugambhir2001@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4b6b547](https://github.com/vllm-project/vllm/commit/4b6b5479520705045c5ff3e75f6f56de71a6a1fd)

- **作者**: Shiv Kaul
- **时间**: 2026-12-22T07:24:58Z
- **提交信息**: [XPU][KV Connector] Fix MooncakeStoreConnector on Intel XPU (#62546)

Signed-off-by: Shiv Kaul <skaul@habana.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Spurthi Lokeshappa <spurthi.lokeshappa@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [50e3cf2](https://github.com/vllm-project/vllm/commit/50e3cf20d9cd36e9f9bcb51f3210c4395a9b0477)

- **作者**: Sanket Kale
- **时间**: 2026-12-22T07:20:14Z
- **提交信息**: [ARM CPU] Optimize MoE combine and update compilation config (#71769)

Signed-off-by: Sanket Kale <sanketk.kale@fujitsu.com>
Co-authored-by: Sanket Kale <sanketk.kale@fujitsu.com>

### [1491f68](https://github.com/vllm-project/vllm/commit/1491f68cfca1b9133ca863a9d885ca8763be23cc)

- **作者**: Kuatova Kamila
- **时间**: 2026-12-22T07:03:27Z
- **提交信息**: [Bugfix] Stop engines before API servers so --shutdown-timeout drains with --api-server-count > 1 (#61562)

Signed-off-by: Kamila Kuatova <kuatova_kamila@list.ru>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9ad071a](https://github.com/vllm-project/vllm/commit/9ad071aadc8b64a0258b60604e68044f57d3730a)

- **作者**: beanscrack
- **时间**: 2026-12-22T06:52:17Z
- **提交信息**: [Bugfix][Benchmark] Send --chat-template-kwargs to the server on chat backends (#72293)

Signed-off-by: beanscrack <169484512+beanscrack@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [884f025](https://github.com/vllm-project/vllm/commit/884f025346d56e88c85af0ea505befde12df3ae1)

- **作者**: adamkbaranowski
- **时间**: 2026-12-22T06:51:05Z
- **提交信息**: [Model] Support auxiliary hidden states in Nemotron Shortcut (#74756)

Signed-off-by: Adam Baranowski <abaranowski@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [626c7c1](https://github.com/vllm-project/vllm/commit/626c7c14e9bfd2600fd2eae8fa77d81c1c877cbe)

- **作者**: Ylean
- **时间**: 2026-12-22T06:49:03Z
- **提交信息**: [Bugfix][Multimodal] Deinterleave packed audio frames in PyAV decoder (#76635)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [a3688a6](https://github.com/vllm-project/vllm/commit/a3688a6a35225a8f1a0fd7b0876c8b86d76a3230)

- **作者**: Yassin Nouh
- **时间**: 2026-12-22T06:47:21Z
- **提交信息**: [Bugfix][Multimodal] Reject reducing audio to more than one channel (#76522)

Signed-off-by: yassinnouh21 <yassinnouh21@gmail.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b3c874e](https://github.com/vllm-project/vllm/commit/b3c874eb942a816ace367f30e80ab3bd26e44d18)

- **作者**: xiangdong
- **时间**: 2026-12-22T06:43:58Z
- **提交信息**: [XPU][CI] Expand nightly test coverage for Intel GPUs (#73021)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [883b2b4](https://github.com/vllm-project/vllm/commit/883b2b42e1b85723c4315f229fbeee4d090989f2)

- **作者**: LeiYang
- **时间**: 2026-12-22T06:36:16Z
- **提交信息**: [MM][CG] Support vision encoder CUDA graph for Nemotron-Parse (#74975)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1c9ba07](https://github.com/vllm-project/vllm/commit/1c9ba07d4af3e942d3c953aa6a18a75b90fd6b8d)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-22T06:12:13Z
- **提交信息**: [Bugfix][Core] Unblock scheduling after a failed async KV load (#59901)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [fc69555](https://github.com/vllm-project/vllm/commit/fc6955592016cc3ab267446c9613936ef35e7823)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-22T05:58:45Z
- **提交信息**: [CI][XPU] Mock arena host registration directly in shm broadcast tests (#76207)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1a2f2d9](https://github.com/vllm-project/vllm/commit/1a2f2d9246a8aec80f6f0c999e32938caac5ce97)

- **作者**: yiminghub2024
- **时间**: 2026-12-22T05:55:09Z
- **提交信息**: [Recipe] GLM-5.3: add Hygon Channel INT4 W4A8 on BW1100 (DTK 26.10) (#76688)

Signed-off-by: yiminghub2024 <202503791+yiminghub2024@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [bd5a6a7](https://github.com/vllm-project/vllm/commit/bd5a6a751a11c33eb7e3132ede8f0e2d29b9de47)

- **作者**: Haoyang Ping
- **时间**: 2026-12-22T05:36:52Z
- **提交信息**: [Models][LoRA] Support Muse Spark packed attention projections (#70094)

Signed-off-by: Haoyang Ping <pinghaoyang0324@163.com>
Signed-off-by: Jaime Campos Salas <jaislas@amazon.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Jaime Campos Salas <jaislas@amazon.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7412eac](https://github.com/vllm-project/vllm/commit/7412eac81237fc545604d505715307ba5ae39e74)

- **作者**: CO18326
- **时间**: 2026-12-22T04:53:56Z
- **提交信息**: [Model] Honor max_video_tokens in Qwen2-VL memory profiling (#76150)

Signed-off-by: Ishan Gambhir <ishugambhir2001@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5cc90c2](https://github.com/vllm-project/vllm/commit/5cc90c2fcf9057db53a312aed652ae8d48a1b1ba)

- **作者**: Gao Shang
- **时间**: 2026-12-22T04:53:00Z
- **提交信息**: [Bugfix][Multimodal] Match Isaac's contiguous M-RoPE sections (#75974)

Signed-off-by: Sh-Gao <sh_gao@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: cjackal <44624812+cjackal@users.noreply.github.com>

### [ef8e00a](https://github.com/vllm-project/vllm/commit/ef8e00a5e060e7f8168c312425ad936927d8dab6)

- **作者**: ByoungUk Lee
- **时间**: 2026-12-22T04:24:51Z
- **提交信息**: [Bugfix][Model] Load Qwen3.5 pooling checkpoints saved by Transformers (#75182)

Signed-off-by: Byoung Uk Lee <byounguk.leee@navercorp.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [80e6eb5](https://github.com/vllm-project/vllm/commit/80e6eb5c362c9e98c89e2be16c91955d43e68f9e)

- **作者**: Or Ozeri
- **时间**: 2026-12-22T04:17:06Z
- **提交信息**: [KV Offload] Commit a waiting load plan again instead of re-walking it (#74307)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8b6c0dc](https://github.com/vllm-project/vllm/commit/8b6c0dc6a677b918a536531ef506084cbd8b957e)

- **作者**: Ylean
- **时间**: 2026-12-22T04:07:21Z
- **提交信息**: [Bugfix][Multimodal] Reject 2-D image arrays instead of splitting them (#76321)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [2414464](https://github.com/vllm-project/vllm/commit/2414464a76319c25f23c4c68c37aaafaf3fab727)

- **作者**: aoshen02
- **时间**: 2026-12-22T03:26:25Z
- **提交信息**: [RL][AuxOutput] Drain pending object-store writes on pause, sleep, and checkpoint (#76185)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [fe734e6](https://github.com/vllm-project/vllm/commit/fe734e6578b0245c61a08aec7e87f821b9949f3e)

- **作者**: Chauncey
- **时间**: 2026-12-22T02:37:37Z
- **提交信息**: [Perf] Add native sparse decode for 8, 16, and 32 query heads on SM90 (#71811)

Signed-off-by: chaunceyjiang <chaunceyjiang@gmail.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f093833](https://github.com/vllm-project/vllm/commit/f093833fa6255699296df93091120f9ac2b92d65)

- **作者**: aoshen02
- **时间**: 2026-12-22T01:56:15Z
- **提交信息**: [RL][Model Loader] Allow partial direct-reload weight updates (#76128)

Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7a4825a](https://github.com/vllm-project/vllm/commit/7a4825a90ceb57eca503a10434b81b805b19c389)

- **作者**: Ylean
- **时间**: 2026-12-22T01:48:35Z
- **提交信息**: [Bugfix][Multimodal] Normalize Cohere ASR audio input to mono (#76218)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Signed-off-by: Isotr0py <2037008807@qq.com>
Co-authored-by: Isotr0py <2037008807@qq.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [f08b6e1](https://github.com/vllm-project/vllm/commit/f08b6e10242508fdbe7ece34c8176930287c9a95)

- **作者**: gitbisector
- **时间**: 2026-12-22T01:40:24Z
- **提交信息**: [Bugfix][Spec Decode] Mistral 5 MTP: feed the shortcut MoE the pre-attention residual (#75718)

Signed-off-by: Git Bisector <gitbisector@gmail.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mgoin <mgoin64@gmail.com>

### [0b9b9ad](https://github.com/vllm-project/vllm/commit/0b9b9adb342a20acfe26301e1d32f95b9ba19a7d)

- **作者**: Misha Goin
- **时间**: 2026-12-22T01:37:26Z
- **提交信息**: [Bugfix][Test] Fix fake kernel in Kimi K3 MLA input quant test (#76609)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [6dad8cd](https://github.com/vllm-project/vllm/commit/6dad8cd2831adbd0b40648ccae54d0a155e7169f)

- **作者**: Ziyang Ma
- **时间**: 2026-12-22T01:34:48Z
- **提交信息**: [XPU][Bugfix] Fix FlashAttnMLA spec decoding by enabling uniform multi-token paged decode (#73539)

### [cf85670](https://github.com/vllm-project/vllm/commit/cf8567074f8b9384d2944fccfcb7571634c3e91e)

- **作者**: gitbisector
- **时间**: 2026-12-22T01:30:47Z
- **提交信息**: [Model Loader] Bound fastsafetensors peak memory with the fit planner (#55985)

Signed-off-by: git bisector <gitbisector@gmail.com>
Signed-off-by: Git Bisector <gitbisector@gmail.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mgoin <mgoin64@gmail.com>

### [3bb1d6a](https://github.com/vllm-project/vllm/commit/3bb1d6a9fc69607bb7bd78264e35ed2d9c0c5c03)

- **作者**: Abhayrkhot
- **时间**: 2026-12-22T01:25:30Z
- **提交信息**: [Feature][LoRA][MoE] Expert LoRA for Humming MoE experts (#71003)

Signed-off-by: Abhay Khot <130841999+Abhayrkhot@users.noreply.github.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3f2c62f](https://github.com/vllm-project/vllm/commit/3f2c62ffc3e575edb82ac99b6b6460a932f95274)

- **作者**: Chao Lei
- **时间**: 2026-12-22T00:14:04Z
- **提交信息**: [KV Connector][Mooncake] Make Store configuration and initialization extensible (#70562)

Signed-off-by: LCAIZJ <leichao139636@163.com>
Co-authored-by: MarinaMiao <1320651167@qq.com>
Co-authored-by: shy-code-dev <138640434+shy-code-dev@users.noreply.github.com>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>

### [665978a](https://github.com/vllm-project/vllm/commit/665978ad932cb6826d08ce227d0583f5ae640f32)

- **作者**: Chao Lei
- **时间**: 2026-12-22T00:10:07Z
- **提交信息**: [KV Connector][Mooncake] Fix rank-local transfers for multi-component KV caches (#70650)

Signed-off-by: LCAIZJ <leichao139636@163.com>
Co-authored-by: MarinaMiao <1320651167@qq.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-23
**监控日期**: 2026-12-22
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8501
- **最后更新**: 2026-12-23T01:24:37Z

## 提交统计

- **昨日提交总数**: 46
- **提交者数量**: 28
- **主要提交者**: Yi Liu, dengyunyang, Ding Zuhao

## AI分析总结

# vllm-omni 昨日提交分析（46 条）

## 1. 主要更新类型分布
- **Bug 修复**：占比最高（约 18 条），集中在 Diffusion 生成、流式音频输出、并发/取消场景。
- **新模型/新能力接入**：约 12 条，含 ZONOS3-Small、DreamZero、MiniCPM-o、Praxis-1 机器人策略、AURA VAD 等。
- **硬件后端适配**：约 10 条，覆盖 Intel XPU、AMD ROCm、华为 Ascend NPU、NVIDIA CUDA。
- **文档与 CI**：7 条，含服务配方（recipes）、PR 评审规范、ROCm 夜间测试、构建流水线精简。
- **代码精简/移除**：3 条，下线 Kimi-Audio、Chatterbox Turbo 及独立 JoyVL/Mage-VL 服务。

## 2. 关键变更与项目方向的关系
- **多模态广度扩展**：新增 ZONOS3（TTS）、DreamZero（机器人动作块）、Praxis-1 会话 API，直接呼应 README 中"omni-modality 模型服务"的定位，从语音、图像扩展到具身智能策略。
- **Diffusion 稳定性与可复现性**：BAGEL 两阶段 img2img 随机种子、VAE 采样种子、参数边界校验、RPC 取消后保活、启动热身设备同步——针对图像生成服务生产化的核心痛点。
- **硬件生态全面铺开**：AMD 侧 FP8 扩散注意力、Triton 融合 QK RMSNorm+RoPE（RDNA4）、AITER 测试；Ascend 侧 NPU KV 切片、MiniMax-H3 四卡优化、LoRA 展开延迟降低；XPU 共享 block-sparse 注意力。体现"cheap、fast"的跨平台成本目标。
- **MiniMax-H3 高强度迭代**：单日 8 条以上，涵盖 latent 持久化、continue_from 重启恢复、音频 dropout、Ref2VA 参考视频并行编码、FP32 VAE 可选构建，是当前重点打磨的旗舰模型。

## 3. 对项目的影响与潜在意义
- 降低接入门槛：服务配方 + 评审规范文档让社区贡献更标准化。
- 提升生产可靠性：HTTP 400 校验错误、参数边界、会话采样率与 WAV 头等修复减少线上异常。
- 通过移除过时模型与独立服务端，收敛代码面，降低维护成本。
- CI 精简（移除 rebase 流水线、整层快捷方式）将缩短反馈周期。

## 4. 值得关注的技术点
- **continue_from 断点续跑**：MiniMax-H3 通过持久化 clip latents 与 overlap pinning，使长视频/音频续生成在重启后仍一致。
- **ROCm FP8 扩散注意力**：bottom-right causal 与 per-tensor 两种模式 opt-in，配套 FP8 QK 旋转的 partial-tile 校验。
- **自动 VAE tile batching**（HunyuanImage-3 编解码，3/3 系列收尾）提升大图吞吐。
- **流式 PCM 自描述 WAV + prompt manifest**，为评测基准提供可复核产物。

## 5. 对项目发展的总体意义
这批提交显示 vllm-omni 正从"多模态推理框架"向"覆盖语音、图像、视频、机器人策略的全栈服务"演进：一方面以 MiniMax-H3、HunyuanImage、BAGEL 为锚点做深度打磨与可复现性收敛，另一方面借 AMD/Ascend/XPU 适配兑现"cheap、fast"的跨硬件承诺；同时主动裁剪过时组件，聚焦核心管线，为后续稳定版本奠定基础。

## 详细提交记录

### [98edba7](https://github.com/vllm-project/vllm-omni/commit/98edba71fd9e5453bb6e27716a575a0766bce7ef)

- **作者**: Roger Wang
- **时间**: 2026-12-22T22:27:27Z
- **提交信息**: [Doc] Add ZONOS3-Small to recipes.vllm.ai and document the H100 image (#12859)

Signed-off-by: Roger Wang <hey@rogerw.io>

### [34209e4](https://github.com/vllm-project/vllm-omni/commit/34209e46ce43188e1d6081f7a41a09f119857003)

- **作者**: Roger Wang
- **时间**: 2026-12-22T22:16:38Z
- **提交信息**: [Doc] Add a ZONOS3-Small serving recipe for NVIDIA H100 (#12858)

Signed-off-by: Roger Wang <hey@rogerw.io>

### [865b0c4](https://github.com/vllm-project/vllm-omni/commit/865b0c472ec42d102a39dbba8eeb3caed17ab217)

- **作者**: Ding Zuhao
- **时间**: 2026-12-22T19:17:24Z
- **提交信息**: [Model][Frontend][MiniMax-H3] Persist clip latents so continue_from survives restarts (#12557)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f7085dd](https://github.com/vllm-project/vllm-omni/commit/f7085dd3090e5ba1131a99398fbb7e173080e48b)

- **作者**: Lucas Kabela
- **时间**: 2026-12-22T19:00:15Z
- **提交信息**: [Frontend] Add the Positronic robot-policy session API for Praxis-1 (#10200)

Signed-off-by: Lucas Kabela <20960393+Lucaskabela@users.noreply.github.com>
Signed-off-by: lucaskabela <lkabela@runwayml.com>
Co-authored-by: Lucas Kabela <20960393+Lucaskabela@users.noreply.github.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [84ce39f](https://github.com/vllm-project/vllm-omni/commit/84ce39f1ff9bbca4aa478ea6d1f738757ee251b4)

- **作者**: Yi Liu
- **时间**: 2026-12-22T18:36:28Z
- **提交信息**: [Hardware][XPU] Enable shared block-sparse attention on Intel XPU (#11927)

Signed-off-by: yiliu30 <yi4.liu@intel.com>

### [a2d1fc2](https://github.com/vllm-project/vllm-omni/commit/a2d1fc27bd332668faf380a36d25a65a6c0f52bc)

- **作者**: Xingchen Li
- **时间**: 2026-12-22T18:14:07Z
- **提交信息**: [Bugfix][Diffusion] Reject FA4 block-sparse execution on SM 8.x and SM 12.x for flash-attn-4 < 4.0.0b42 (#11883)

Signed-off-by: bupt-lxc <lxc983@bupt.edu.cn>

### [925abfd](https://github.com/vllm-project/vllm-omni/commit/925abfd3437c9ddd07f80ee26f891f091f173a60)

- **作者**: Joshna-Medisetty
- **时间**: 2026-12-22T16:43:36Z
- **提交信息**: [BugFix][XPU] Use shared memory for HunyuanImage-3.0 AR-to-DiT handoff (#10276)

Signed-off-by: Joshna Medisetty <joshna.medisetty@intel.com>

### [f700b52](https://github.com/vllm-project/vllm-omni/commit/f700b5291f4299ef3b7553e52075f726291b82ca)

- **作者**: ZacheryAU
- **时间**: 2026-12-22T16:24:53Z
- **提交信息**: [Model] Add VAD mode for AURA web client (#11645)

Signed-off-by: ZacheryAU <zachery.au@gmail.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [d446ef1](https://github.com/vllm-project/vllm-omni/commit/d446ef106cfe832481ae7a7b6672260849543bda)

- **作者**: ABHIGNYAN SONOWAL
- **时间**: 2026-12-22T15:51:14Z
- **提交信息**: [Bugfix] Make BAGEL two-stage img2img reproducible with a fixed seed (#12195)

Signed-off-by: ABHIGNYAN SONOWAL <abhignyan533@gmail.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [16d0dd6](https://github.com/vllm-project/vllm-omni/commit/16d0dd68e0b1c22daecb20315eacf55222ea4d4e)

- **作者**: Lisa W.
- **时间**: 2026-12-22T15:46:06Z
- **提交信息**: [Model] DreamZero: advertise and check the OpenPI action chunk shape (#12533)

Signed-off-by: Lisa W. <44722468+lisawocado@users.noreply.github.com>

### [b7006d9](https://github.com/vllm-project/vllm-omni/commit/b7006d98969a93710d5eb0a08ccfc40c6a2bb0e2)

- **作者**: YuXuanZhou
- **时间**: 2026-12-22T15:22:43Z
- **提交信息**: [Bugfix][Diffusion] Seed source VAE sampling for single-stage BAGEL img2img (#12108)

Signed-off-by: Qiuzhi Developer <198601147+YZYY95K@users.noreply.github.com>
Co-authored-by: Qiuzhi Developer <198601147+YZYY95K@users.noreply.github.com>

### [c92e65c](https://github.com/vllm-project/vllm-omni/commit/c92e65c6ac0a1e1101c3ee1a278306d4747c01c5)

- **作者**: haic0
- **时间**: 2026-12-22T15:19:10Z
- **提交信息**: [Hardware][AMD] Support bottom-right causal FP8 diffusion attention on ROCm (#12765)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [6dd0f43](https://github.com/vllm-project/vllm-omni/commit/6dd0f4349977f7fbc90199057c36867b93108421)

- **作者**: dengyunyang
- **时间**: 2026-12-22T15:18:05Z
- **提交信息**: [Bugfix][Diffusion] Synchronize worker devices after startup warmup (#12785)

Signed-off-by: dengyunyang <584797741@qq.com>

### [a114e99](https://github.com/vllm-project/vllm-omni/commit/a114e99395403b82607d9a87182c97e6921d1daf)

- **作者**: Dong1017
- **时间**: 2026-12-22T15:17:36Z
- **提交信息**: [Bugfix][Diffusion] Keep RPC delivery alive after future cancellation (#12805)

Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [e0f2e72](https://github.com/vllm-project/vllm-omni/commit/e0f2e72d3c6d3938e4c68b37c501a4ca773888da)

- **作者**: Anjie Hou
- **时间**: 2026-12-22T15:17:15Z
- **提交信息**: [Core][Diffusion] Parse offload policies and translate legacy settings (#12798)

Signed-off-by: specture724 <specture724@gmail.com>

### [757073b](https://github.com/vllm-project/vllm-omni/commit/757073bb9a9f1284b251ed7f858253a7eb4d38c3)

- **作者**: chickeyton
- **时间**: 2026-12-22T14:42:06Z
- **提交信息**: [Model] Add MiniCPM-o combined duplex CPU prefetch and local P/D rotation (#12632)

Signed-off-by: chickeyton <ngton2014@gmail.com>
Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [535bf7a](https://github.com/vllm-project/vllm-omni/commit/535bf7a32e05fdd20bf2d6006009f5dc9589cb09)

- **作者**: chickeyton
- **时间**: 2026-12-22T14:02:30Z
- **提交信息**: [Bugfix] Complete Nemotron duplex replies and preserve delayed tool input (#11844)

Signed-off-by: chickeyton <ngton2014@gmail.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [37526b2](https://github.com/vllm-project/vllm-omni/commit/37526b2f44c26649ed408112efd85526332a8fdb)

- **作者**: Haochong Liao
- **时间**: 2026-12-22T13:48:56Z
- **提交信息**: [Bugfix] Return HTTP 400 for chat validation errors (#11462)

Signed-off-by: barkly1te <219408398+barkly1te@users.noreply.github.com>
Co-authored-by: barkly1te <219408398+barkly1te@users.noreply.github.com>

### [0cd6d75](https://github.com/vllm-project/vllm-omni/commit/0cd6d75946e1e588cad3adef1a26df909dacd908)

- **作者**: WeiQing Chen
- **时间**: 2026-12-22T13:48:21Z
- **提交信息**: [Doc] Check model and framework coupling in PR reviews and scoring (#12686)

Signed-off-by: WeiQing Chen <40507679+david6666666@users.noreply.github.com>

### [6ee81be](https://github.com/vllm-project/vllm-omni/commit/6ee81be2ab14d8d4758f1c524bb09c72b80a6df7)

- **作者**: Nick Cao
- **时间**: 2026-12-22T13:47:43Z
- **提交信息**: [Doc] Speed up docs HTML minification with minify-html (#11635)

Signed-off-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [7bc1e38](https://github.com/vllm-project/vllm-omni/commit/7bc1e38f035dad67ffa33bfc865cf84ff26433c7)

- **作者**: Lingwei1943
- **时间**: 2026-12-22T13:33:58Z
- **提交信息**: [Bench] Save streamed PCM as a self-describing WAV with a prompt manifest (#10290)

Signed-off-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [ea2e87b](https://github.com/vllm-project/vllm-omni/commit/ea2e87b2d747f43d9c42d578a8d229767edb4557)

- **作者**: haic0
- **时间**: 2026-12-22T13:00:19Z
- **提交信息**: [Hardware][AMD] Enable opt-in per-tensor FP8 diffusion attention on ROCm (#12764)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [8675c1d](https://github.com/vllm-project/vllm-omni/commit/8675c1dc50ed1449b551be32f020a8aa4d4659f4)

- **作者**: wangyu
- **时间**: 2026-12-22T12:45:59Z
- **提交信息**: [Model] Remove Kimi-Audio and Chatterbox Turbo support (#12699)

Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [74020ac](https://github.com/vllm-project/vllm-omni/commit/74020ac95d254af3e4977832dadc4e5db9c2a2a7)

- **作者**: amy-why-3459
- **时间**: 2026-12-22T11:29:35Z
- **提交信息**: [Frontend] Remove standalone JoyVL and Mage-VL servers (#12806)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [75dec8d](https://github.com/vllm-project/vllm-omni/commit/75dec8d2a70874342fa6750e412ca28b30aa0e71)

- **作者**: NATURE
- **时间**: 2026-12-22T11:19:31Z
- **提交信息**: [Bugfix] Honor chat seeds and randomize unseeded BAGEL image generation (#12819)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: NingLee <ning.lee@outlook.com>

### [935a5f3](https://github.com/vllm-project/vllm-omni/commit/935a5f31e2b28c4c33fd261bbc631158ffebf58a)

- **作者**: haic0
- **时间**: 2026-12-22T10:22:51Z
- **提交信息**: [CI/Build][ROCm] Check AITER MHA v4 FP8 dense attention on one GPU (#12763)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [c51a5b1](https://github.com/vllm-project/vllm-omni/commit/c51a5b134fb2271b9f53d873012d9384d43e9eb9)

- **作者**: haic0
- **时间**: 2026-12-22T10:21:23Z
- **提交信息**: [CI/Build][ROCm] Test long-context AITER MHA v4 FP8 normalization nightly (#12761)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [88f8622](https://github.com/vllm-project/vllm-omni/commit/88f8622087c9cc58efe732e9cb2e79fa05df0819)

- **作者**: haic0
- **时间**: 2026-12-22T10:14:30Z
- **提交信息**: [CI/Build][ROCm] Check FP8 QK rotation and input ownership on partial tiles (#12762)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [9227dfe](https://github.com/vllm-project/vllm-omni/commit/9227dfe1817a2d5697cce694c63f78c0cffa3dcc)

- **作者**: Luobei
- **时间**: 2026-12-22T09:07:39Z
- **提交信息**: [Bugfix] Bound diffusion parameters on /v1/chat/completions (#12102)

Signed-off-by: Luobei Tang <201684504+ltan0136@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [07c5300](https://github.com/vllm-project/vllm-omni/commit/07c5300f328be5e58e092fd62324ff7b388080eb)

- **作者**: Dong1017
- **时间**: 2026-12-22T09:00:58Z
- **提交信息**: [Bugfix][Ascend] Reduce MiniMax-H3 LoRA expansion latency on 910B2 (#12693)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [61e5fbf](https://github.com/vllm-project/vllm-omni/commit/61e5fbf4fa6f46fda9eb0982146d092261179d5c)

- **作者**: 최재영
- **时间**: 2026-12-22T08:52:20Z
- **提交信息**: [Bugfix][Qwen2.5-Omni] Chunk audio-in-video like HF when video grids skip a chunk (#11755)

Signed-off-by: Jaeyeong Choi <144660874+Jaeyeong-CHOI@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [6fd7deb](https://github.com/vllm-project/vllm-omni/commit/6fd7deb8d38fce000fb3dd38c1ebbacdde60dd21)

- **作者**: Ding Zuhao
- **时间**: 2026-12-22T08:32:01Z
- **提交信息**: [Bugfix][MiniMax-H3] Fix the audio dropout where a continue_from overlap ends (#12628)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a627cfa](https://github.com/vllm-project/vllm-omni/commit/a627cfaf337eb7775ca4a64f2db2ff19a29eaac3)

- **作者**: Sheng GAO
- **时间**: 2026-12-22T08:25:39Z
- **提交信息**: [Hardware][Ascend] Slice padded KV for dense diffusion FlashAttention on NPU (#12780)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>

### [87f39dc](https://github.com/vllm-project/vllm-omni/commit/87f39dc5f7e2681fa1346baead79eebcd07cec32)

- **作者**: dengyunyang
- **时间**: 2026-12-22T07:23:47Z
- **提交信息**: [Bugfix] Let HunyuanImage3 DiT choose a random seed when omitted (#12791)

Signed-off-by: NingLee <ning.lee@outlook.com>
Signed-off-by: dengyunyang <584797741@qq.com>
Co-authored-by: NingLee <ning.lee@outlook.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [3b04793](https://github.com/vllm-project/vllm-omni/commit/3b04793d4dc370caf46ab76b661b7a29b6faa198)

- **作者**: zzh
- **时间**: 2026-12-22T06:25:48Z
- **提交信息**: [Diffusion] Enable automatic VAE tile batching for HunyuanImage-3 encode and decode (3/3) (#12516)

Signed-off-by: Zhiheng Zhang <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: dengyunyang <14822271+Bounty-hunter@users.noreply.github.com>
Co-authored-by: zzh <BLANKETusers@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [7184ca9](https://github.com/vllm-project/vllm-omni/commit/7184ca919c869d8a7cbe886bff38df31be651991)

- **作者**: wangyu
- **时间**: 2026-12-22T05:22:15Z
- **提交信息**: [CI/Build] Remove rebase pipeline and CUDA/NPU whole-tier shortcuts (#12321)

Signed-off-by: wangyu <410167048@qq.com>

### [1f1ae1a](https://github.com/vllm-project/vllm-omni/commit/1f1ae1ae5ff05f1d8b66cf9ca266ab0dc5f0cbf3)

- **作者**: LHXuuu
- **时间**: 2026-12-22T04:52:28Z
- **提交信息**: [Bugfix] Honor the session output sample rate for Realtime duplex PCM16 audio (#11600)

Signed-off-by: LHXuuu <xulianhao.xlh@antgroup.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [1d83d18](https://github.com/vllm-project/vllm-omni/commit/1d83d18bd8f007a2deb35971969f6fb268bb2832)

- **作者**: Joshna-Medisetty
- **时间**: 2026-12-22T03:16:27Z
- **提交信息**: [BugFix] Register ABotWorldCausalPipeline as video output. (#12296)

Signed-off-by: Joshna Medisetty <joshna.medisetty@intel.com>
Co-authored-by: Chendi.Xue <chendi.xue@intel.com>

### [7315d13](https://github.com/vllm-project/vllm-omni/commit/7315d131ad137140f69706223138107f79f94954)

- **作者**: Luobei
- **时间**: 2026-12-22T02:24:05Z
- **提交信息**: [Bugfix] Bound diffusion parameters on /v1/images/edits (#12032)

Signed-off-by: Luobei Tang <201684504+ltan0136@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [484b0e1](https://github.com/vllm-project/vllm-omni/commit/484b0e14afd63fe0896be83bb3f0851f2d5d687b)

- **作者**: Ding Zuhao
- **时间**: 2026-12-22T02:12:00Z
- **提交信息**: [Model][MiniMax-H3] Encode Ref2VA reference-video audio while the reference frames decode (#12558)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [eb17ccd](https://github.com/vllm-project/vllm-omni/commit/eb17ccd77cba8d500df40f906908333e1efff55d)

- **作者**: Ding Zuhao
- **时间**: 2026-12-22T02:09:31Z
- **提交信息**: [Model][MiniMax-H3] Add an opt-in FP32 build for the video and audio VAEs (#12625)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [29ea41a](https://github.com/vllm-project/vllm-omni/commit/29ea41a172db5b3ad91bf92b85c48e1ad8d7db61)

- **作者**: Ding Zuhao
- **时间**: 2026-12-22T02:08:02Z
- **提交信息**: [Model][MiniMax-H3] Pack Ref2VA references in request order (#12623)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ae116c5](https://github.com/vllm-project/vllm-omni/commit/ae116c5bd912e8399b4df372ab941f2d93de8297)

- **作者**: Ding Zuhao
- **时间**: 2026-12-22T01:55:42Z
- **提交信息**: [Model][MiniMax-H3] Add opt-in overlap pinning and return for latent-tail continuation (#12556)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [dde425b](https://github.com/vllm-project/vllm-omni/commit/dde425b71e4756fc5de420ab8709952a0cca270a)

- **作者**: Sheng GAO
- **时间**: 2026-12-22T01:39:20Z
- **提交信息**: [Hardware][Ascend] Optimize MiniMax-H3-Image on four NPUs (#11379)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [c0e9750](https://github.com/vllm-project/vllm-omni/commit/c0e97509cf5f99f6cba51fc7e83fe6d9d5e1dff0)

- **作者**: LHXuuu
- **时间**: 2026-12-22T01:09:28Z
- **提交信息**: [Bugfix] emit WAV header only in first chunk when stream is true in /v1/chat/completions API (#5451)

Signed-off-by: LHXuuu <xulianhao.xlh@antgroup.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [63b31ba](https://github.com/vllm-project/vllm-omni/commit/63b31ba757677575ae0c63cbc51aa00bcf579ef8)

- **作者**: Sylvan Liu
- **时间**: 2026-12-22T00:29:39Z
- **提交信息**: [Hardware][AMD] Enable Triton fused QK RMSNorm + RoPE on ROCm RDNA4 (#11116)

Signed-off-by: Sylvan Liu <Sylvan.Liu@amd.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

---
