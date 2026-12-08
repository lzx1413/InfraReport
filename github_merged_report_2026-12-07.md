# GitHub Stars 合并报告 - 2026-12-07

**合并日期**: 2026-12-08
**监控日期**: 2026-12-07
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


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2332
- **最后更新**: 2026-12-08T03:06:09Z

## 提交统计

- **昨日提交总数**: 8
- **提交者数量**: 5
- **主要提交者**: Zeren Chen, Wangshiyu, Bin Jia

## AI分析总结

## 一、主要更新类型

本次共 8 个提交，整体以**功能新增**为主（5 个），辅以**Bug 修复**（2 个）和 **CI/自动化维护**（1 个），无大规模重构。

## 二、关键变更点及与项目方向的关系

- **优化器扩展**：新增 `DistributedAdafactor` 优化器支持 FSDP2，并实现 Muon 动量在 `state_offload` 下按预算分批流式传输。这直接服务于 VeOmni "Model-Centric Distributed Recipe Zoo" 的定位——持续扩充分布式训练配方库，覆盖更多优化器与大模型显存受限场景。
- **模型能力扩展**：新增 DeepSeek-V4.1 MTP 的 `detach_backbone` 配置与 Cosmos3-Nano T2V 推理支持，覆盖"Any Modality"（多模态文本/视频生成）目标，同时引入更灵活的多任务（MTP）训练配置。
- **数据管道增强**：将 LeRobot 机器人学习数据导出为 Parquet 格式，并拆分 SeedOmni 预处理器、支持视频窗口读取。这强化了跨模态数据管线，符合项目打通多种数据源与模态的愿景。
- **分布式正确性修复**：使 EP（Expert Parallel）MoE 的 token permute/unpermute 确定性化，修复分布式并行中的潜在非确定性 bug，对大规模训练的可复现性和稳定性至关重要。
- **CI 治理**：移除 Auto Label 的 review comment 触发器，属于工程效率维护。

## 三、对项目的影响与潜在意义

- **训练能力**：分布式 Adafactor 与 Muon offload 流式优化，显著降低超大模型训练的显存门槛，提升优化器多样性。
- **生态广度**：引入 Cosmos T2V（文生视频）推理与 LeRobot 数据支持，使 VeOmni 从通用多模态训练进一步延伸到视频生成和机器人学习领域，扩大"Any Modality"覆盖。
- **可靠性**：MoE permute 确定性修复有助于大规模 MoE 训练的收敛稳定与调试复现，是生产级框架的重要补强。

## 四、值得关注的技术点

1. **Muon 动量 + `state_offload` 的预算分批流式**：这是显存优化与优化器状态管理结合的精细设计，值得深入理解其分批策略。
2. **EP MoE token permute/unpermute 确定性**：分布式并行中的非确定性往往是隐蔽 bug 来源，此修复技术含量高。
3. **`detach_backbone` for DeepSeek MTP**：反映了对前沿大模型（DeepSeek-V4.1）多任务训练模式的快速跟进。
4. **多处 Cursor AI 协作**（5/8 提交有 Cursor co-author），体现 AI 辅助开发已深度融入该仓库工作流。

## 五、对项目发展的影响（结合 README 背景）

VeOmni 的核心目标是"以模型为中心的分布式配方库，扩展任意模态模型训练"。本次提交从三条主线推进该目标：**配方库扩容**（分布式 Adafactor、Muon offload、DeepSeek MTP 配置）、**模态广度扩展**（Cosmos T2V 推理、LeRobot 机器人数据）、**分布式底座加固**（MoE 确定性修复）。三者共同巩固了 VeOmni 作为多模态大模型分布式训练基础设施的定位，使其在优化器、数据源、模型类型上的覆盖更全面，同时提升了大规模训练的稳定性和可复现性，为后续吸引更多模态与模型配方贡献奠定了基础。整体而言，这批提交属于稳步推进型，兼顾了能力边界扩张与工程质量维护。

## 详细提交记录

### [1ac7bc0](https://github.com/ByteDance-Seed/VeOmni/commit/1ac7bc038fe36dd909bcf80689d2de6564b22279)

- **作者**: Wangshiyu
- **时间**: 2026-12-07T12:08:42Z
- **提交信息**: [optim] feat: stream Muon momentum in budgeted batches under state_offload (#1532)

Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [0576537](https://github.com/ByteDance-Seed/VeOmni/commit/0576537a3b1eaf41e1e4982b718b8d21fa0720d7)

- **作者**: Coach257
- **时间**: 2026-12-07T11:32:38Z
- **提交信息**: [omni, model, docs] feat: add detach_backbone config for DeepSeek-V4.1 MTP (#1554)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [af96981](https://github.com/ByteDance-Seed/VeOmni/commit/af969811c4a70c9ac1b0066284e01d06ab70092e)

- **作者**: 杜一帆
- **时间**: 2026-12-07T11:21:33Z
- **提交信息**: [data, docs, ci] feat: export LeRobot episodes to Parquet (#1536)

Co-authored-by: EvanDuuu <195528137+EvanDuuu@users.noreply.github.com>

### [e69db2c](https://github.com/ByteDance-Seed/VeOmni/commit/e69db2ccf3be1476679d410fd039d1ff715e512c)

- **作者**: Bin Jia
- **时间**: 2026-12-07T07:43:48Z
- **提交信息**: [ci] fix: remove review comment trigger from Auto Label (#1562)

### [5072fd9](https://github.com/ByteDance-Seed/VeOmni/commit/5072fd9bea140584a32f9df032841861ae93c657)

- **作者**: Zeren Chen
- **时间**: 2026-12-07T03:14:16Z
- **提交信息**: [omni, model, config, docs] feat: add Cosmos3-Nano T2V inference (#1526)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [5ae3d27](https://github.com/ByteDance-Seed/VeOmni/commit/5ae3d27426d8423cb1f7b0cfaf666307b98fab90)

- **作者**: Coach257
- **时间**: 2026-12-07T02:43:22Z
- **提交信息**: [ops, dist] fix: make EP MoE token permute and unpermute deterministic (#1548)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [38092cb](https://github.com/ByteDance-Seed/VeOmni/commit/38092cb56d523ba4c9e94bc6db66b4fd08212027)

- **作者**: Coach257
- **时间**: 2026-12-07T02:43:13Z
- **提交信息**: [optim, ckpt, config, docs, ci] feat: add DistributedAdafactor optimizer for FSDP2 (#1549)

### [7be26b6](https://github.com/ByteDance-Seed/VeOmni/commit/7be26b68214416a290184509afff022a34a0bef2)

- **作者**: Zeren Chen
- **时间**: 2026-12-07T02:41:11Z
- **提交信息**: [data] feat: read a video window and split SeedOmni preprocessors (#1551)

Co-authored-by: Cursor <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3064
- **最后更新**: 2026-12-07T16:25:10Z

## 提交统计

- **昨日提交总数**: 9
- **提交者数量**: 6
- **主要提交者**: Yang Yong (雍洋), Musisoul, Shiqiao Gu (谷石桥)

## AI分析总结

## 1. 主要更新类型

- **性能优化**占比最高：TBDub FP8 推理与序列并行渲染、Solar 推理性能、CPU 权重跨 rank 共享预加载。
- **功能新增**：Solar 渲染模块、Animate2 参考/生成网格解耦。
- **Bug 修复**：Sekotalk 并行 VAE 网格尺寸对齐、Wan Animate 音频混流驱动视频路径。
- **文档更新**：开发者名单、Toonflow 本地 H3 推理博客。

## 2. 关键变更点与项目方向的关系

- 核心提交 **5144224** 让同一主机上的序列并行与 CFG 并行 rank 共享一个持久化 CPU 权重存储（SysV 共享内存 + socket 状态查询），解决多 rank 各自加载导致的主机内存耗尽问题，直接服务于 LightX2V “高效推理” 的定位。
- FP8 量化推理优化与 Solar 推理性能优化延续了项目轻量化、低显存占用的主线。
- 多个修复针对并行场景（并行 VAE 网格、序列并行渲染），说明项目正从“能并行”走向“并行下各类模型形态均正确”。

## 3. 对项目的影响和潜在意义

- 权重共享机制将多卡初始化内存开销从 O(rank) 降为 O(1)，使 8×H100 上运行更大模型（如 MiniMax-H3）成为可能，显著扩展可部署模型规模。
- 数值验证采用**逐位一致**（bitwise identical）标准，为推理复现性与生产可靠性提供强背书。
- Solar/TBDub 等新模型接入表明生态在快速扩展，博客内容降低用户落地门槛。

## 4. 值得关注的技术点

- SysV 共享内存段的并发客户端处理、就绪发布与退出回收的生命周期管理，以及段 ID 与内核 attachment 计数的验证方法。
- 预加载保留各 checkpoint 的 dtype/layout（量化 DiT、蒸馏 Wan、单 rank 连续块），实现细节严谨。
- 采用 NCCL 8 卡实测 + 解码张量比对的验证流程，是高质量性能 PR 的范例。

## 5. 对项目发展的整体影响

结合 README，LightX2V 是面向高效视频生成的推理框架，本次提交在三个层面推动发展：**基础设施层**（跨 rank 权重共享）为更大规模并行铺路；**性能层**（FP8、Solar 优化）强化“轻快”核心卖点；**生态层**（新模型、博客）扩大用户覆盖。同时密集的并行正确性修复表明项目正为更稳定的多卡生产部署做准备，整体朝“高性能、可扩展、易落地”的方向稳步推进。

## 详细提交记录

### [dae480c](https://github.com/ModelTC/LightX2V/commit/dae480c3ce73a2c104d8a5cc3c06fdb033126f0b)

- **作者**: Shiqiao Gu (谷石桥)
- **时间**: 2026-12-07T11:10:52Z
- **提交信息**: Optimize TBDub FP8 inference and sequence-parallel rendering (#1790)

### [4cd9762](https://github.com/ModelTC/LightX2V/commit/4cd97620292d5d01314836af3eba9a16eda92af3)

- **作者**: yihuiwen
- **时间**: 2026-12-07T11:04:11Z
- **提交信息**: fix(animate2): support different reference and generation grids (#1789)

Co-authored-by: yihuiwen <yihuiwen@sensetime.com>

### [5073355](https://github.com/ModelTC/LightX2V/commit/5073355d23bc3e16064d2071f33b90980b76d6e4)

- **作者**: Shiqiao Gu (谷石桥)
- **时间**: 2026-12-07T10:53:14Z
- **提交信息**: Perf/solar inference (#1788)

Co-authored-by: Codex <codex@localhost>

### [f1ea7a2](https://github.com/ModelTC/LightX2V/commit/f1ea7a2cdaf763a26c5318fe727ebe70ccfaaaf9)

- **作者**: Yang Yong (雍洋)
- **时间**: 2026-12-07T10:46:11Z
- **提交信息**: update developers (#1787)

### [5144224](https://github.com/ModelTC/LightX2V/commit/51442248dfea54867739bd764c22d946cb441f0e)

- **作者**: Zicheng Weng
- **时间**: 2026-12-07T10:35:36Z
- **提交信息**: Share preloaded CPU weights across sequence and CFG parallel ranks (#1783)

## Changes

- Allow sequence and classifier-free guidance parallel ranks on the same
host to attach to one persistent CPU weight store. The multi-rank
examples use standard block offload.
- Publish loading progress and readiness on the store socket, handle
concurrent clients, and release owned SysV segments on shutdown. The
preload CLI exposes a status query.
- Preserve checkpoint-specific dtypes and layouts when preloading Wan
and MiniMax-H3 weights, including supported quantized DiT, Wan T5,
distilled Wan checkpoints and single-rank contiguous blocks.

## Verification

Ran one eight-rank NCCL inference job per configuration on 8 × H100 80
GB. Each job used BF16, two denoising steps, seed 42, 128 × 128 output
and Ulysses sequence parallelism. Compared the decoded tensors before
media encoding.

| Model | Mesh | Output | Comparison with preload disabled |
| --- | --- | --- | --- |
| Wan2.1 T2V 1.3B | SP4 × CFG2 | 5 video frames | Bitwise identical to
independent checkpoint loading on each rank |
| MiniMax-H3 fl2av (T2AV) | SP8 | 22 video frames and stereo audio |
Video and audio both bitwise identical to job-local shared-weight
loading |

The H3 control used the existing job-local shared-weight loader. Loading
eight private H3 replicas exhausted available host memory during
initialization, so that run was stopped. All generation parameters,
model variant, AdaLN cache and parallel settings were identical across
the H3 comparison.

Checked the store owner's segment IDs against every worker's memory map
and the kernel attachment counts after pipeline initialization. All
eight ranks mapped the same three Wan segments (DiT, T5 and VAE) and the
same 30 of 33 preloaded H3 segments. Each mapped segment had nine
attachments including the owner. H3 workers also started while the store
was loading, waited for readiness and completed generation. After
workers exited, stopping each store reclaimed its segments.

The existing contiguous block layout guard rejects distributed jobs.
Tensor parallelism and PipeFusion are also outside the supported store
configurations.

Ran the local CPU weight store test suite (26 passed) and `pre-commit
run --all-files`. The PR contains no unit test files.


### Wan quantized checkpoint parity

Wan preload now applies the ordinary checkpoint reader's rounding before
placing scales and biases in their final operator storage dtype. Restart
a Wan quantized preload process when upgrading to this revision so
workers attach to the new layout. For NVFP4, the snapshot includes the
optional `calib.pt` from the checkpoint directory. Its `input_absmax`
values take precedence over inline values as in direct loading. Adding,
changing or removing the calibration file invalidates the snapshot.

Verified single-file and sharded inputs, FP8-VLLM scale rounding,
INT8-Triton FP32 scales, mixed precision, and NVFP4 with supplied,
overriding, empty and absent calibration. The worker tests disallowed
checkpoint payload reads. The two loaders produced identical NVFP4
operator input scales and alpha values. NVFP4 verification covered
loading and operator parameters on H100.

On a real Wan FP8 transformer block, all 44 weight tensors matched
direct loading after conversion to the operator storage dtype. The
FP8-Triton Q projection produced identical BF16 output on H100 (16 ×
5120, maximum absolute difference 0).

### [5c8c1a1](https://github.com/ModelTC/LightX2V/commit/5c8c1a11141a93ed9d37a9147e3f7fac2e228315)

- **作者**: Musisoul
- **时间**: 2026-12-07T09:55:12Z
- **提交信息**: blog: how to use local LightX2V H3 inference in Toonflow (#1786)

### [e418334](https://github.com/ModelTC/LightX2V/commit/e4183346085e28f1510af961634a84aedb7cb501)

- **作者**: Chengtao Lv
- **时间**: 2026-12-07T09:38:10Z
- **提交信息**: add solar render (#1782)

### [df103fb](https://github.com/ModelTC/LightX2V/commit/df103fb67a21dbffb7f58e3cec56404a8aa5883b)

- **作者**: yihuiwen
- **时间**: 2026-12-07T06:27:06Z
- **提交信息**: fix(sekotalk): align generation size to the parallel VAE grid (#1785)

Co-authored-by: yihuiwen <yihuiwen@sensetime.com>

### [1017787](https://github.com/ModelTC/LightX2V/commit/1017787dd0f80091872d393df948cdca0e71c30b)

- **作者**: yihuiwen
- **时间**: 2026-12-07T02:49:23Z
- **提交信息**: fix(wan): accept driving video path for Animate audio muxing (#1784)

Co-authored-by: yihuiwen <yihuiwen@sensetime.com>

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2360
- **最后更新**: 2026-12-08T06:17:07Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Bubbliiiing

## AI分析总结

# VideoX-Fun 昨日提交分析

## 1. 主要更新类型
- **功能新增为主**，同时涉及性能/资源优化（GPU 显存模式更新）。

## 2. 关键变更点及与项目方向的关系
- **GRPO LoRA Training（Wan2.1/Wan2.2）**：GRPO（Group Relative Policy Optimization）是一种强化学习对齐算法，配合 LoRA 低秩适配用于轻量微调。这扩展了项目从"推理/生成"向"训练/微调"能力的延伸，符合 VideoX-Fun 作为 AIGC 视频生成工具集的定位。
- **OPSD for Self-Forcing**：OPS（One-step Policy Search？）机制用于 Self-Forcing 自回归生成策略的优化，可能改善长视频或自回归推理的稳定性与质量。
- **GPU 显存模式更新**：针对不同显存环境提供灵活的运行模式，降低用户使用门槛。

## 3. 对项目的影响和潜在意义
- 增强了 Wan2.1/Wan2.2 系列模型的**可定制微调能力**，用户可用少量数据训练专属视频风格/动作。
- Self-Forcing 相关改进可能提升视频生成的**时序一致性**，这是 AIGC 视频的核心痛点。
- 显存模式优化扩大了**硬件兼容性**，吸引更多非企业级用户。

## 4. 值得关注的技术点
- **GRPO + LoRA** 的组合在视频扩散模型中的应用相对前沿，值得对比其与传统 RLHF/DPO 方法在视频域的效果。
- OPSD 与 Self-Forcing 的关系：是否通过搜索/调度策略改善自回归误差累积。
- 显存模式的具体实现（如 offloading、量化、分块注意力）值得深入代码查看。

## 5. 对项目发展的影响
README 表明 VideoX-Fun 是面向 CogVideoX 与 Wan 系列的 AIGC 视频生成应用集合，并提供 Hugging Face Spaces 在线体验。本次提交通过**强化训练微调链路**和**推理稳定性**，使项目从单纯的推理 demo 走向更完整的"训练-推理"闭环，与 Alibaba PAI 生态的开源 AIGC 战略一致，有助于巩固其在开源视频生成领域的竞争力。

## 详细提交记录

### [7db4bea](https://github.com/aigc-apps/VideoX-Fun/commit/7db4beaa19cd70ea4a5eca7d3740c711599bd10a)

- **作者**: Bubbliiiing
- **时间**: 2026-12-07T11:35:10Z
- **提交信息**: Add GRPO LoRA Training for Wan2.1/Wan2.2 and OPSD for Self-Forcing, Update GPU Memory Mode (#538)

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7075
- **最后更新**: 2026-12-08T03:44:11Z

## 提交统计

- **昨日提交总数**: 21
- **提交者数量**: 17
- **主要提交者**: roigarnettNvidia, Ruoqian Guo, Ka-Hyun Nam

## AI分析总结

# FlashInfer 昨日提交总结（21 个提交）

## 一、主要更新类型
以**性能优化**为主（约 10 项），涵盖 MoE 内核、状态递推、稀疏 MLA、量化路径；**功能新增**约 7 项，包括 PDL 统一开关、MoE 通信原语扩展、权重热重载、NVFP4 稀疏注意力后端；**Bug 修复** 3 项，集中于 PDL 同步、Rubin 索引越界与测试基线；另有文档更新。

## 二、关键变更与项目方向
- **PDL 同步修复**是最关键的正确性变更。所有 PrimTS 内核（attention、dense GEMM、MoE GEMM）改用统一 `enable_pdl` 标志，并消除多个真实竞态：NVFP4 QKV/RoPE 可能读到过期 positions 与 RMSNorm 权重、MoE FC2 空 CTA 网格先于前驱完成、批量 GEMM 读取元数据过早。并行流水线提速的前提是同步正确，此类静默错误对生产部署影响重大。
- **硬件代际扩展**：新增 Colonels MoE Megakernel（SM90 与 SM103，将 up projection、激活、量化、down projection、专家累加融合为单内核）；SM103 上 GLM-5.2 MTP 草稿 BF16 decode 提速 1.2–1.9×，Qwen3.5-397B FP8 prefill 提速 1.1–1.78×、TTFT 降 27.9%；另有 Cake 门控状态递推（geomean 1.07×、峰值 2.6×）与 Cake KDA prefill 路由（CUDA graph 下最高 3.42×）。
- **量化全栈贯通**：SM90 MXFP4/NVFP4 解码新增尺寸策略、8-rank 默认策略与 direct output；SDSA 核直接读取 vLLM NVFP4 KV cache 布局；MXFP8 输出量化与注意力核融合；prims-ts NVFP4 原语量化融合提速 1.05–1.31×。低精度从权重、KV cache 一路下沉进注意力算子内部。
- **DSL 统一与工程一致性**：GDN batch-invariant decode 步从手写 nvcc 迁移至 CuTe-DSL，显式标量浮点指令（`sub.rn`、`lg2.approx.ftz`）保证位级确定性，提速 3–17% 并消除 `-fmad=false` 手工镜像漂移；`tp_moe_finalize_rmsnorm` 泛化支持 hidden_size=8192 与 per-expert FP32 权重；新增 NVFP4 QToken-KvBlock-Sparse 直接原语后端。
- **自动后端路由数据驱动**：H100/H200 causal D256 paged prefill 的 cuDNN 准入经预注册实验扩展，规则与通过标准（geomean ≤1.00、最差 ≤1.25×）在读取 holdout 集前冻结，是内核路由决策的罕见严谨实践。
- **其他**：CUDA Graph 权重热重载（不重捕获图即可重打包 MXFP8，实验性 API）、稀疏 MLA 零拷贝视图缓存与别名转移、BF16 编译环境变量文档化。

## 三、Bug 修复与稳健性
修复 Rubin BF16 下采样索引越界（BF16 索引计算溢出）、cuDNN 自动选择的测试基线失效，并新增 CPU 侧 warp-group 寄存器一致性与总预算校验器，替代昂贵的 GPU 调度模拟，为 Rubin 世代适配堵住回归风险。

## 四、技术关注点
PDL `griddepcontrol.wait/launch_dependents` 的精细同步是并发正确性的高阶话题；Megakernel 多算子融合体现对内存带宽与启动开销的极致压缩；运行时 split-KV 动态 cluster 使 split cubbin 从 40 降至 10 并配合 1-pass L2 reduce；稀疏 MLA 服务 TensorRT-LLM eager decode，NVFP4 布局兼容 vLLM/TRT-LLM。

## 五、整体影响
项目延续双轮驱动战略：在 SM100/SM103 上压榨 MoE、状态递推与量化算子性能上限，同时以 PDL 修复、寄存器校验、DSL 统一夯实正确性与可维护性。统一 PrimTS 接口、统一 MoE 后端机制与数据驱动路由，表明 FlashInfer 正从零散高性能内核集合演进为架构统一、可扩展到新硬件与新模型的推理内核平台，服务 GLM-5.2、Qwen3.5、Nemotron、DeepSeek 等主流模型，进一步巩固其在 LLM 推理内核生态中的核心地位。

## 详细提交记录

### [ebae13b](https://github.com/flashinfer-ai/flashinfer/commit/ebae13b348aebf694728828665f3a5f4029114b5)

- **作者**: kangbintNV
- **时间**: 2026-12-07T23:37:09Z
- **提交信息**: docs: document BF16 CuTe-DSL compile env vars (#10479)

## Summary
- Document `FLASHINFER_BF16_CUTE_DSL_COMPILE_WORKERS` and
`FLASHINFER_BF16_CUTE_DSL_COMPILE_TIMEOUT` in the dedicated
environment-variable reference.
- Record their actual defaults and clarify the per-kernel worker timeout
and fallback behavior.

## Testing
- `git diff --check`
- Commit-time pre-commit hooks: guardwords passed; other hooks had no
applicable files.
- Tests not run (documentation-only change).


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Documentation**
* Documented controls for BF16 CuTe-DSL GEMM precompilation: a
worker-process limit, which defaults to 4 and is capped by available CPU
and host memory, and a per-kernel timeout, which defaults to 300
seconds.
* Setting the worker limit to 0 or 1 disables parallel precompilation.
Timed-out workers are stopped, and kernels that are not precompiled are
compiled by the calling process.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: cindyz <cindyz@nvidia.com>

### [24e9311](https://github.com/flashinfer-ai/flashinfer/commit/24e93115c8215421621571467719d5c077e07b81)

- **作者**: Zixin Huang
- **时间**: 2026-12-07T23:28:21Z
- **提交信息**: feat(prims_ts): one enable_pdl flag for every PrimTS kernel, with PDL ordering fixes in the dense and MoE GEMMs (#6605)

Per review, every PrimTS kernel now takes one `enable_pdl` flag (default
`None`: on where the device supports PDL) instead of following split-KV
or other launch details: the attention kernels, the dense GEMMs and the
MoE GEMMs. The flag decides each kernel's PDL launch attribute, its
`griddepcontrol.wait` and its `griddepcontrol.launch_dependents`. The
two fixes this PR started with, the 2-CTA MLA producer wait and the
QToken default `sm_scale`, landed on `main` with #8093, so this revision
no longer carries them.

## Impact
1. **NVFP4 `fp4_qkv_qknorm_rope` can read stale `positions` and RMSNorm
weights.** The GEMM's store task waited for the preceding grid only with
FP8 operands. With NVFP4 operands the epilogue read `positions` for each
CTA's first tile, and staged the Q/K norm weights, before any wait. Run
right after a grid that releases its dependents first and writes those
inputs late, `main` gives wrong output at M = 8, 128 and 1024 on B200,
and this PR gives the correct output. Nothing raises.
2. **A MoE FC2 grid with no active CTA can complete before its
predecessor.** FC2 skips its kernel-entry wait (`skip_early_exit_pdl`),
so only the CTAs that run an activation loader wait. When an EP rank has
no locally routed tokens, every FC2 CTA is inactive and exited without
waiting. FC2 could then complete before the kernel ahead of it (on the
DeepSeek FP8 path, the activation kernel, which releases its dependents
before its own wait), and finalize's wait no longer covered that kernel.
Inactive CTAs now wait before they exit.
3. **Batched GEMM with `use_pdl=1` and `use_early_exit=0`** read
`tile_idx` / `mn_limit` in the weight loaders and routing metadata in
the epilogue before any wait. Both now wait.
4. **The MLA split-KV reducers never released their dependent**, so the
grid after a split MLA decode could launch only once every reducer CTA
had exited. They now release at their tail.

## `enable_pdl`
`None` resolves to `device_support_pdl(device)` through one helper,
`flashinfer.utils.resolve_enable_pdl`; `True` / `False` are honored, and
other values raise `TypeError`. The CuTe DSL kernels compile the flag
in, as part of their compile keys, and the C++ launchers (QToken
metadata, MoE routing, activation and finalize) take it as a launch
argument. The dense GEMM and MoE runners keep separate tuned tactics per
mode. The flag does not change attention kernel selection or any
workspace size. The attention runtime contract,
`flashinfer/attention/prims_ts/docs/runtime_contract.md`, documents it.

| Family | Entry points | Kernels under the flag |
|---|---|---|
| MLA decode | `BatchMLADecodePagedTSWrapper.plan`,
`batch_mla_decode_with_paged_kv_cache`,
`BatchSparseMLADecodePagedTSWrapper.plan`,
`batch_sparse_mla_decode_with_paged_kv_cache` | 2-CTA and 1-CTA
producers, GMEM reducers |
| FMHA decode | `BatchDecodePagedTSWrapper.plan`,
`batch_decode_with_paged_kv_cache`,
`prepare_prims_ts_batch_decode_with_kv_cache` | attention, standalone
reducers |
| Block-sparse | `BlockSparseTSWrapper.plan`,
`BlockSparsePagedTSWrapper.plan`, `block_sparse_attention`,
`block_sparse_attention_with_paged_kv_cache` | Sage scale prepare, route
prepare, attention |
| QToken-KvBlock-Sparse | `QTokenKvBlockSparsePagedTSWrapper.plan`,
`q_token_kv_block_sparse_attention_with_paged_kv_cache` | metadata
kernels (now launched with `cudaLaunchKernelEx`), attention, reducer |
| Context | `BatchPrefillTSWrapper.plan`,
`BatchPrefillPagedTSWrapper.plan`, `batch_prefill`,
`batch_prefill_with_paged_kv_cache` | attention (no PDL before), Sage
scale prepare |
| VC-Attention preparation | `vc_quantize`, `vc_quantize_fp8`,
`vc_quantize_int8`, `vc_quantize_repair`, `vc_quantize_repair_int8`,
`VCAttentionPreprocessor.prepare` | the five preparation passes |
| Dense GEMM | `fp8_linear`, `fp8_linear_swiglu`, `fp8_qkv_qknorm_rope`,
`fp4_linear`, `fp4_linear_swiglu`, `fp4_qkv_qknorm_rope`,
`prepare_fp4_linear`, `prepare_fp4_linear_swiglu`,
`prepare_fp4_qkv_qknorm_rope`, `PreparedFp4Linear` | the GEMM (always
PDL before) |
| MoE | the eleven `prims_ts_*_moe*` exports in `flashinfer.fused_moe` |
FC1 and FC2 batched GEMMs, routing, activation and finalize |
| DS4.1 decode (experimental) | `deepseek_v41_decode(...,
backend="prims-ts")`, `deepseek_v41_window_decode(...,
backend="prims-ts")` | the MLA attention kernel, the split reducer |

- Attention and dense GEMM entry points take `enable_pdl` as their last
keyword-only argument; wrappers take it in `plan()`, and a prepared
projection resolves it once.
- A dense GEMM call with an explicit `config` keeps the config's PDL:
`None` follows it, and a bool must equal it.
- The DS4.1 Prims-TS decode always launched with PDL; it now takes
`enable_pdl` as a keyword-only argument and keys its compiled kernels on
it. The default `cute-dsl` backend rejects it, as it does the other
Prims-TS-only keywords. The MLA kernel's small-grid early release, which
this backend uses, applies only under the flag and follows the grid's
wait, including the post-prologue wait #9701 added for direct callers.
- The MoE exports already took `enable_pdl`, in the same position as the
TRT-LLM-Gen MoE ops, and that order is unchanged. `prims_ts_bf16_moe`
and `prims_ts_bf16_routed_moe` now default to `None` like the other nine
(they defaulted to `True`). They run on SM100 and newer, where `None`
resolves to `True`, so the default launch is unchanged and
`True`/`False` work as before; a non-bool value now raises `TypeError`
instead of being read as truthy. The PrimTS MoE runner keys its tuned
tactics on the resolved flag, as the CuTe DSL runner does.

Under PDL every kernel:
- waits for the preceding grid before its first global access that grid
may touch, reads and writes alike. Weights are the exception: the dense
GEMM prefetches its weights before the wait, and MoE FC2 its expert's
weights (see below);
- releases its dependent at its end, once its output work has retired; a
CTA that exits counts as released. The QToken metadata kernels wait at
entry and release after their per-route output stores, as on `main`;
with a longest-first route order, the last CTA writes that order after
the release, and attention's wait still covers every metadata CTA,
including that write. The standalone metadata builders keep `main`'s
plain launch by default (`enable_pdl=False`);
- waits on every exit path that can complete the grid, including pruned,
padded, empty and inactive CTAs, so a later grid's wait also covers the
grid before.

FMHA decode:
- Launch selection runs with PDL off, so PDL never changes the selected
launch.
- Split launches keep PDL only with nonpersistent attention and a
standalone GMEM reducer. Split launches with fused or cluster reduction
launch with plain stream ordering, which is the existing rule `split PDL
requires nonpersistent attention with a standalone GMEM reducer`. So
`enable_pdl=True` is honoured where the selected launch supports PDL; a
debug log records a dropped request. The NVFP4 QToken kernel #10362
added follows the same rule: it keeps PDL without a split, and its split
launch, which reduces through the fused GMEM path, runs with plain
stream ordering, where `main` launched it with PDL.
- Attention waits at entry when it reads packed query offsets or runtime
K/V lengths, then prunes split CTAs outside the useful runtime prefix
before resource setup. On the QToken route, where
`kv_len_prunes_q_tiles` lets attention skip that read at entry, it keeps
`main`'s order: the wait follows resource setup and split pruning stays
deferred past it.
- Active CTAs release the following grid from the deallocating warp
right after TMEM teardown, with no CTA-wide barrier.

The synchronous inspection kernels of the block-sparse one-shot APIs
stay plain launches; a host synchronization follows them. So does the
MLA neutral-row writer that context parallelism (`cp_world > 1` with
`zero_empty_rows`) runs before attention: stream order covers its reads,
and the attention grid's entry wait covers its stores. The prims-ts
benchmark routines and the dense GEMM benchmark pass `enable_pdl=True`
when `--enable_pdl` is given and otherwise keep the library default
(`None`, on where supported), so rows without the flag stay comparable
to `main`.

## MoE FC2 keeps skipping its entry wait
With PDL, FC2 becomes resident while FC1 (or, for DeepSeek FP8, the
activation kernel) is still running, and prefetches the expert's weights
and weight scales. It reads `num_non_exiting_ctas`, `tile_idx` and
`mn_limit` before any wait. That is sound because routing writes them,
and FC1 waits on routing at kernel entry before it releases its
dependents, so routing has completed before FC2 can launch. Only FC2's
activation loaders wait. The epilogue's reads before its first
accumulator wait are the same routing outputs (with fused finalize, also
the expanded-to-permuted index map and the expert weights) plus the
expert's scales and bias, so it waits only when it also loads a
per-token activation scale (no shipped tactic does).

Making FC2 wait at kernel entry instead costs, at one token (B200, CUDA
graph of 20 MoE calls, median µs per call, `main` 3360104b7):

| Model shape | `main` | FC2 waits at entry | PDL off |
|---|---|---|---|
| DeepSeek-V3, FP8 block scale | 74.52 | 78.22 (-5.0 %) | 81.82 (-9.8 %)
|
| DeepSeek-V4-Flash, MXFP4 x MXFP8 | 27.28 | 28.39 (-4.1 %) | 30.70
(-12.5 %) |
| DeepSeek-V4-Pro, NVFP4 | 47.20 | 49.63 (-5.2 %) | 52.11 (-10.4 %) |
| Nemotron-Ultra-V3, NVFP4 | 23.08 | 24.52 (-6.2 %) | 26.74 (-15.9 %) |
| Qwen3-235B-A22B, BF16 | 55.05 | 56.79 (-3.2 %) | 58.98 (-7.1 %) |
| Qwen3-235B-A22B, FP8 per tensor | 36.24 | 36.92 (-1.9 %) | 38.97 (-7.6
%) |

That is 25–51 % of what PDL saves at one token. At 16 tokens the entry
wait costs 0–1.3 %, and from 128 tokens it is within noise. Waiting in
every FC2 epilogue, rather than only for per-token activation scales,
cost 1.4 µs (1.8 %) per one-token DeepSeek-V3 call.

## Experimental: DS4.1 decode
This PR touches the experimental DS4.1 Prims-TS decode (tracking issue
#9314): `deepseek_v41_decode(..., backend="prims-ts")` and
`deepseek_v41_window_decode(..., backend="prims-ts")` take `enable_pdl`.

```experimental-tests
tests/experimental/test_deepseek_v41_decode.py
tests/experimental/test_deepseek_v41_defaults_cpu.py
tests/experimental/test_deepseek_v41_workspace_cpu.py
```

## Cost
B200, CUDA graph of 20 back-to-back calls (32 for DS4.1), median µs per
call, each mode in its own process, alternating rounds. "+" means less
time than `main`. Every row below is measured on 6d301d2d7 against its
base, `main` 25878c037. Since then the branch was rebased onto `main`
371cd5c48; this PR's own changes are the same, except that the FP4 MoE
host wrapper now resolves `enable_pdl` in the setup #10080 factored out,
and the context and decode `plan()` and one-shot signatures take it
after the arguments #10281 and #9618 added there (`has_q_offset`, the
output-scale arguments). Each row has two rounds, eight for one-token
MoE, three for the bucket sweep and four for the rows marked (§). Dense
GEMM comes from an earlier revision; this PR's GEMM changes are the same
since.

MoE, PDL on (default):

| Model shape | Tokens | `main` | this PR |
|---|---|---|---|
| DeepSeek-V3, FP8 block scale | 1 | 76.71 | 76.72 (0.0 %) |
| | 16 | 165.61 | 165.77 (-0.1 %) |
| | 128 | 831.73 | 832.47 (-0.1 %) |
| DeepSeek-V4-Pro, NVFP4 | 1 | 48.14 | 48.18 (-0.1 %) |
| | 16 | 513.46 | 515.26 (-0.4 %) |
| | 128 | 2041.10 | 2032.33 (+0.4 %) |
| Nemotron-Ultra-V3, NVFP4 | 1 | 25.65 | 25.69 (-0.2 %) |
| | 16 | 182.56 | 182.81 (-0.1 %) |
| | 128 | 386.79 | 387.45 (-0.2 %) |

Every case is within 0.4 % of `main`.

Dense GEMM, PDL on (default) vs `main`, which always launched with PDL:
within 0.6 % for `linear` and `qkv_qknorm_rope`, FP8 and NVFP4, M = 1,
16, 128 and 1024. NVFP4 `swiglu` (24576 x 4096) varies by -2.9 % to +1.2
% between runs with no consistent sign.

Attention:

| Variant | `main` | PDL on (default) | PDL off |
|---|---|---|---|
| MLA decode, B=1, H=128, kv=32k, bf16 | 20.28 | 20.27 (0.0 %) | 20.94 |
| MLA decode, B=2, H=64, kv=64k, fp8 (§) | 23.86 | 23.86 (0.0 %) | 24.22
|
| MLA decode, B=32, H=16, kv=4k, bf16 | 32.36 | 31.54 (+2.5 %) | 32.46 |
| MLA decode, B=64, H=128, kv=2k, bf16 | 38.50 | 38.14 (+0.9 %) | 38.55
|
| MLA decode, context parallel (8 ranks), B=3, H=96, q=6, causal | 14.68
| 14.48 (+1.4 %) | 15.37 |
| MLA decode, context parallel (8 ranks) with `zero_empty_rows`, B=4,
H=96, fp8 | 27.32 | 27.32 (0.0 %) | 28.02 |
| Sparse MLA d576, 1 row, H=64, top-k 2048 (§) | 9.01 | 9.01 (0.0 %) |
9.73 |
| Sparse MLA d576, 300 rows, H=64, top-k 2048 | 88.11 | 87.30 (+0.9 %) |
88.16 |
| FMHA decode, B=4, kv=4k, H=8, bf16, cluster reduction | 7.07 | 7.07
(0.0 %) | 7.07 |
| FMHA decode, B=38, kv=2k, H=128/4, D=64, bf16, no split | 26.01 |
24.06 (+7.5 %) | 26.01 |
| FMHA decode, B=4, kv=8k, H=128/4, fp8, q=4, split + standalone reducer
| 16.49 | 15.67 (+5.0 %) | 16.89 |
| FMHA decode, D=512, B=16, kv=3k, H=32/4, fp8, q=8 (§) | 38.12 | 37.78
(+0.9 %) | 38.30 |
| Block-sparse, contiguous, B=1, 8k, H=16 | 6914.3 | 6843.7 (+1.0 %) |
6919.6 |
| Block-sparse, paged, B=4, q=128, kv=16k, H=32/8 (§) | 922.37 | 924.47
(-0.2 %) | 922.27 |
| QToken, G=1, B=64, top-k 512 (§) | 19.87 | 19.66 (+1.0 %) | 20.68 |
| QToken, G=4, B=256, fp8, top-k 512 (§) | 48.03 | 47.41 (+1.3 %) |
48.44 |
| Context, B=1, 8k, H=32/8, causal (§) | 505.98 | 503.81 (+0.4 %) |
501.30 |
| Context, paged, B=4, q=1k, kv=4k, H=32/8, causal (§) | 246.71 | 246.40
(+0.1 %) | 242.82 |
| VC preparation, QK16, 16k, H=24 | 116.38 | 115.43 (+0.8 %) | 116.58 |
| VC preparation, QK8 E4M3, 16k, H=24 | 243.61 | 241.61 (+0.8 %) |
243.56 |
| VC preparation, QK8 INT8, 16k, H=24 (§) | 243.74 | 240.74 (+1.2 %) |
243.66 |
| VC preparation, QK8 E4M3 with repair, 16k, H=24 (§) | 258.05 | 240.90
(+6.6 %) | 258.02 |
| VC preparation, QK8 INT8 with repair, 16k, H=24 (§) | 258.20 | 240.92
(+6.7 %) | 258.15 |

FMHA decode planned for a 32k `max_kv_len` bucket with short live
lengths (B=32, L=256, persistent): 7.29 µs with PDL on vs 7.89 µs on
`main` (+7.6 %). At B = 8, 32, 128 and L up to 16384, PDL on is within
0.1 % of `main` or up to 1.7 % faster elsewhere, and PDL off is within
0.2 % of `main`.

DS4.1 Prims-TS decode (`benchmarks/bench_deepseek_v41_decode.py`, CUDA
graph of 32 calls), PDL on: every shape of B = 1, 4, 16, 64 and K = 0,
512 within 0.25 % (B=1, K=512: 7.69 vs 7.70 µs; B=64, K=512: 12.64 vs
12.64 µs).

- With PDL on, paged block-sparse at B=4, q=128, kv=16k, H=32/8 is 0.2 %
slower than `main`, which launches it without PDL: its attention kernel
compiled with PDL takes 3.4 µs longer, also when profiled on its own.
`enable_pdl=False` matches `main`. No other shape is slower than `main`
beyond its spread; the context rows vary by up to 3 % between rounds in
every mode.
- `main` already launched the split and sparse MLA reducers and the
QToken attention with PDL. `enable_pdl=False` turns that off too, so
those shapes are slower than `main` with the flag off. Elsewhere PDL off
matches `main`.

## Tests
- The two PDL ordering regression tests from the earlier revision are
gone, as requested in review.
- Public-surface contract tests admit exactly `enable_pdl`
(keyword-only, default `None`) on the attention and dense GEMM entry
points, and pin the MoE exports' default; other `pdl` names stay
forbidden.
- CPU tests check that the flag reaches each compiled kernel and its
compile, disk and autotune identities; that `None` resolves from device
support and a non-bool raises; that FMHA decode launch selection is
identical with and without PDL; and, for the dense and batched GEMMs,
where the waits and releases sit in the schedules (including with the
per-expert weight L2 policy the MoE runner selects) and in the compiled
PTX.

B200 (CC 10.0, torch 2.14.0a0, CUDA 13.4, nvidia-cutlass-dsl 4.8.1;
4.9.0 for the cells marked (4.9), 4.8.0 for the cost and ordering runs),
`enable_pdl` default (on) and forced off. The Build column says where
each row ran. Builds other than this revision ran on older `main` bases;
this PR's own changes to the files they test are the same as in this
revision.

| Files | Build | PDL on | PDL off |
|---|---|---|---|
| `tests/cpu/prims_ts/`, `tests/cpu/utils/test_resolve_enable_pdl.py` |
this revision | 816 passed, 4 skipped | |
| `tests/attention/test_attention_ts_decode.py`,
`tests/attention/test_prims_ts_decode_backend.py` | this revision | 697
passed | 697 passed (4.9) |
| `tests/attention/test_attention_ts_decode_mixed_precision.py` |
c34f8e1ee | 600 passed, 96 skipped | 600 passed, 96 skipped |
|
`tests/attention/test_attention_ts_{block_sparse,sage,context_sage,q_token_kv_block_sparse_metadata,vc,features}.py`
| 6d301d2d7 | 715 passed, 1 skipped | 713 passed, 1 skipped (*) |
|
`tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py`
| this revision | 332 passed | 330 passed (4.9) (*) |
| context:
`tests/attention/test_attention_ts_{context,context_dense_kv_domain,context_sage}.py`
| this revision | 458 passed, 6 skipped | 458 passed, 6 skipped (4.9) |
| MLA:
`tests/attention/test_attention_ts_{mla_decode,mla_cp,sparse_mla}.py`,
`tests/jit/test_prims_ts_mla_prebuild.py`,
`tests/trace/test_{prims_ts_global_scales,fi_trace_template_consistency}.py`
| c34f8e1ee | 1935 passed, 2 skipped | (‡) |
| `tests/attention/test_attention_ts_mla_decode.py`,
`tests/experimental/test_deepseek_v41_defaults_cpu.py` | this revision |
343 passed | |
| `tests/attention/test_attention_ts_sparse_mla.py` | this revision |
213 passed | 213 passed |
| DS4.1:
`tests/experimental/test_deepseek_v41_{decode,cache,workspace_cpu,sparse_views_cpu,defaults_cpu}.py`
| c34f8e1ee (†) | 517 passed | 517 passed |
| MoE: `tests/prims_ts/test_moe_*.py`,
`tests/moe/test_prims_ts_fp8_block_scale_moe.py`,
`tests/moe/test_unified_moe_prims_ts.py`,
`tests/moe/test_prims_ts_fp4_routing_metadata.py` | f78cc56b6 (on),
790b1b67b (off) | 607 passed, 93 skipped | 367 passed, 93 skipped (§§) |
| dense GEMM: `tests/prims_ts/test_gemm_*.py` | c34f8e1ee | 39 passed,
65 skipped | 39 passed, 65 skipped |

(*) Two QToken cases assert that the default resolves to on (B200); they
fail only because the off run forces the default off.
(†) One case, whose test (not the library) changed after c34f8e1ee, is
counted from a run on 6d301d2d7.
(‡) With PDL off, these files have not finished inside a two-hour job on
any revision; `test_attention_ts_sparse_mla.py` alone passes on this
revision (row above).
(§§) On 790b1b67b, before `main` added the cases that make up the larger
PDL-on count.

With nvidia-cutlass-dsl 4.9.0 (the tree-walking task runtime #9647
supports), the cells marked (4.9) above pass, and on f78cc56b6 decode
(667) and `test_attention_ts_mla_decode.py` (209) passed with PDL on and
off. The PrimTS batched-GEMM schedules do not yet build on that runtime
(`'Task' object has no attribute 'head_schedule_list'`; 85 cases of
`tests/cpu/prims_ts/` fail on `main` 4176738362 too), so the four tests
this PR adds that build those schedules fail there too.

From earlier revisions; this PR's changes to these files are the same
since:

| Files | `main` | PDL on | PDL off |
|---|---|---|---|
| batched GEMM: `tests/prims_ts/test_batched_gemm_*.py` | 1ec9ad311 |
668 passed, 93 skipped | 668 passed, 93 skipped |
| context:
`tests/attention/test_attention_ts_{context,context_dense_kv_domain,context_sage}.py`
| 879d2d841 | | 423 passed |

On c34f8e1ee, batched GEMM passed the 1139 cases (242 skipped) that ran
in each mode before the time limit, with no failure.

Ordering checks outside the test suite, on 6d301d2d7, each kernel run
right after a grid that executes `launch_dependents` first, spins, and
only then writes one of the kernel's inputs, or snapshots its output:
- MLA decode (6 variants: 1-CTA and 2-CTA, split 1 to 64), MLA decode
with context parallelism (6: four with attention as the first grid, two
behind the plain neutral-row writer), sparse MLA (25), FMHA decode (33,
including D512 GQA, with the release from the deallocating warp), QToken
(21), block-sparse (40: BSR, bitmask and proxy routes, contiguous and
paged, static and persistent, Sage, and the one-shot APIs), context (44)
and VC preparation (21, including INT8 codes and
`VCAttentionPreprocessor`): no stale read and no early write. The QToken
variants include G16 and G32 packed groups through both the word-rank
map and the word-summary walk metadata kernels, a longest-first route
order that is poisoned before each launch, and the split launches, which
skip the entry wait and defer split pruning. Fused and cluster split
decode, which keep plain stream ordering, the one-shot decode path,
whose host-side planning synchronizes, and the functional sparse MLA
API, which synchronizes on the host before its launch, show no overlap,
as expected.
- Dense GEMM, on an earlier revision: `fp4_qkv_qknorm_rope` at M = 8,
128, 1024, `fp4_linear`, `fp4_linear_swiglu`, `fp8_qkv_qknorm_rope` and
`fp8_linear`: no stale read and no early write on any activation-side
input or the output, and the same result with `enable_pdl=False`. On
`main`, the NVFP4 QKV GEMM reads stale `positions`, `q_norm` and
`k_norm`. The weights and NVFP4 weight scales are read early by design
on both.

cc @PerkzZheng @qsang-nv @saltyminty

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c231c54](https://github.com/flashinfer-ai/flashinfer/commit/c231c547eb23c58f8e0aa9c0738776c12b66dfbe)

- **作者**: Adrian
- **时间**: 2026-12-07T21:54:37Z
- **提交信息**: test: keep paged query baseline eligible for cuDNN (#10491)

<!-- .github/pull_request_template.md -->

## 📌 Description

The query-mask rejection test first needs an accepted `auto` cuDNN plan.
Its one-query baseline represents only 131,072 attended head/query/key
pairs, below the current 4,194,304 auto-selection floor, so setup falls
back to FA2 and rejects the independent query lengths before reaching
the intended assertion.

Use 64 valid baseline queries within the 128-row physical allocation.
This exceeds the work floor while preserving independent query lengths.
Update the first-row reference for bottom-right causal masking. The
subsequent invalid replan, state-preservation assertions, and graph
replay checks remain in place.

## 🔍 Related Issues

Related to the paged query-length contract in #9371 and paged-prefill
auto routing in #10235.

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

Changed-file hooks passed; the full-repository hook run was not
performed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.). Full-suite validation
was not performed.

- `python -m pytest -q
tests/cpu/attention/test_paged_query_lengths_contract.py
tests/cpu/attention/test_paged_blackwell_auto.py`: **128 passed**.
- A host harness using the real auto-admission rule rejected the old
baseline and admitted the updated baseline.
- Checked the revised first-row formula against a direct CPU reference
for both baseline lengths.
- Changed-file pre-commit hooks, including guardword checks, passed.
- GPU execution and CUDA-graph replay remain pending; the local host has
no usable GPU.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: targeted validation is sufficient for this test-only change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/attention/test_paged_query_lengths_contract.py
tests/cpu/attention/test_paged_query_lengths_contract.py
tests/cpu/attention/test_paged_blackwell_auto.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM100 for the affected `auto` cases. Explicit FA2
cases require BF16-capable SM80+.
- CUDA Toolkit: A supported toolkit/runtime for the selected SM100 cuDNN
paged-auto path.
- Environment variables: None for the GPU test. Host CPU validation used
`FLASHINFER_CUDA_ARCH_LIST=10.0a` and a writable
`FLASHINFER_WORKSPACE_BASE`.
- Optional packages that must be installed for the tests to run rather
than skip:
A qualified cuDNN paged-auto runtime for the `auto` cases; the existing
availability check skips them otherwise.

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

Prepared with AI assistance. Validation limitations are listed above.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded test coverage for the `auto` backend to include 64 valid
queries and updated the expected output calculation.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [deeae69](https://github.com/flashinfer-ai/flashinfer/commit/deeae69e41de79f4e630d1a7efb73b8ceeaddf61)

- **作者**: Adrian
- **时间**: 2026-12-07T21:54:24Z
- **提交信息**: test: fit Prims-TS relay workloads within register limits (#10494)

<!-- .github/pull_request_template.md -->

## 📌 Description

Rubin adds a scale-factor relay task to these FP4/MX high-throughput GPU
test workloads. The relay uses 48 registers per thread, while
neighboring tasks in its four-warp group request 80 or 88, so schedule
validation fails before GPU execution. Increasing only the relay budget
would also exceed the total register budget.

Remove the control-task overrides so the workloads inherit their
existing 48-register defaults, retaining operand-specific loader and
epilogue budgets. The workloads and numerical assertions remain intact.

Add `tests/cpu/prims_ts/test_batched_gemm_high_throughput_registers.py`.
It captures the actual GPU test launch configurations and checks six
workloads across SM100, SM103 and SM107 using the production warp-group
register-consistency and total-register-budget validators. It avoids GPU
execution and the expensive schedule/deadlock simulator.

## 🔍 Related Issues

Fixes invalid register requests in the FP4/MX Prims-TS GPU regression
workloads.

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

Changed-file pre-commit hooks, including guardword checks, passed; the
full-repository hook run was not performed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.). GPU execution remains
pending.

- New CPU regression suite before the fix: **6 failed, 12 passed**,
reproducing the register mismatch on SM107.
- After the fix: **18 passed**, using CUTLASS DSL 4.8 sources/runtime.
- Command: `FLASHINFER_CUDA_ARCH_LIST=10.0a
FLASHINFER_WORKSPACE_BASE=/tmp/flashinfer-register-test python -m pytest
-q tests/cpu/prims_ts/test_batched_gemm_high_throughput_registers.py`.
- Changed-file formatting, lint and commit hooks passed.
- The local host has no usable GPU; numerical GPU correctness, spilling
and runtime impact still need validation.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: targeted coverage exercises the changed test configurations and
their register checks.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/cpu/prims_ts/test_batched_gemm_high_throughput_registers.py
tests/prims_ts/test_batched_gemm_fp4_fc1.py
tests/prims_ts/test_batched_gemm_mx.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: No GPU for the CPU regression suite, which models
SM100/SM103/SM107. GPU validation should cover SM107 (the failing relay
path) and SM100/SM103.
- CUDA Toolkit: A toolkit/runtime supported by the selected architecture
and CUTLASS DSL installation; local checks did not compile or execute
GPU kernels.
- Environment variables: For host validation without a visible GPU, set
`FLASHINFER_CUDA_ARCH_LIST=10.0a` and a writable
`FLASHINFER_WORKSPACE_BASE`; target architectures are explicit test
parameters.
- Optional packages that must be installed for the tests to run rather
than skip:
CUTLASS DSL with `cutlass.experimental.task_scheduling`; validated with
matching 4.8 sources/runtime. The existing CPU directory guard excludes
these tests when the experimental runtime is unavailable.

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

The change is confined to test tuning configurations and the new CPU
regression test. Lower register budgets may increase spilling or
execution time, so GPU validation remains necessary. Prepared with AI
assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Added CPU-only coverage for batched GEMM launch configurations across
multiple GPU architectures, including checks for register-budget
constraints.
* Updated FP4 FC1 and MX batched GEMM regression tests to use default
control register budgets while retaining selected explicit budget
settings.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [dca8a52](https://github.com/flashinfer-ai/flashinfer/commit/dca8a52f36503ec6450f46d8ad2124bd1d9f2c7c)

- **作者**: eigen
- **时间**: 2026-12-07T21:08:07Z
- **提交信息**: perf(cake_gdp): faster sm_100a/sm_103a prefill when heads mix gate decay rates (#10449)

The Cake `chunk_gated_delta_product` prefill (`backend="cake"`) has four
state forms. One uses a dense FP32 state. The other three use state
pools (`state_indices`, with `output_state_indices` write slots) holding
FP32, BF16 or FP16 state. This PR changes the sm_100a and sm_103a
prefill. A call can have slow-decaying gates on some heads and
fast-decaying gates on others. The check that runs on the GPU at the
start of a call used to read only a few heads, so these calls ran the
program that is slow when any head decays slowly. It now reads every
head at no extra cost and picks the slow-gate program when any head
stays slow-decaying throughout. Calls where every head has a fast part
run the same program as before. The PR also sets the decision threshold
for each workload class. On calls of at most 2048 tokens, it launches
the next program when the check starts instead of after it finishes. The
slow-gate programs now prefetch the next chunk's K, Q and V tiles into
L2. When a batch has several long sequences that are all split across
CTAs, each CTA runs one fixed-size slot of one sequence.

The first baseline is the previous Cake release (`backend="cake"` on
FlashInfer main e50e8b05f). Against it, the gain is on mixed gates. Over
the 147 target workloads, the geomean speedup with `mixh` is 1.073× on
B200 and 1.068× on GB300, with a maximum of 2.393× and 2.560×. With
`mixa` it is 1.070× on B200 and 1.066× on GB300, with a maximum of
2.438× and 2.600×. Over the 40 additional workloads, the mixed-gate
geomean is 1.162× (`mixh`) and 1.167× (`mixa`) on B200, and 1.163× and
1.166× on GB300. The maximum is about 2.5× on both GPUs. With `gfi`,
`gmid` and `gslow`, the geomean over the target workloads is
1.000–1.008× on both GPUs. The minimum over the 147 target workloads is
0.991× on B200 and 0.982× on GB300. Over all gates and all 187
workloads, the minimum is 0.982× on B200 (`gfi`, A_H24_L4096_d32,
additional) and 0.969× on GB300 (`gslow`, A_H20_L1024_d0, additional).

The second baseline is FlashInfer's `backend="cudnn"`, using the faster
of cuDNN 9.24.0 and 9.28.1 for each workload. Over the 147 target
workloads, the geomean speedup against it on B200 and GB300 is:

- `gfi`: 1.955× and 1.890×
- `gmid`: 1.845× and 1.798×
- `gslow`: 1.451× and 1.411×
- `mixh`: 1.391× and 1.340×
- `mixa`: 1.432× and 1.392×

With `gfi` and `gmid`, no target workload is slower than cuDNN. The
minimum is 1.091× on B200 and 1.077× on GB300 with `gfi`, and 1.124× and
1.106× with `gmid`. Some target workloads are slower than cuDNN:

- `gslow`: 1 on B200 (minimum 0.989×) and 2 on GB300 (minimum 0.976×)
- `mixh`: 11 on each GPU (minimum 0.811× on B200 and 0.803× on GB300)
- `mixa`: 1 on B200 (minimum 0.995×) and 2 on GB300 (minimum 0.970×)

Over the 40 additional workloads, the geomean against cuDNN is
1.29–1.92×, depending on the gate. One row per GPU is slower than cuDNN:
`mixh` A_H80_L4096_d32, at 0.704× on B200 and 0.726× on GB300. Across
all five gates and 187 workloads, 14 rows on B200 and 16 on GB300 are
slower than cuDNN with this PR. With the previous Cake, the counts were
56 and 60. Every row that is slower than cuDNN with this PR was also
slower with the previous Cake.

Cake also ships the gated delta product prefill on sm_90a and the gated
delta product decode on sm_90a, sm_100a, sm_103a and sm_107a; this PR's
changes are on sm_100a and sm_103a.

## Performance

NVIDIA B200 (sm_100a, 148 SMs) and NVIDIA GB300 (sm_103a, 152 SMs),
PyTorch 2.14.1+cu130 (CUDA runtime 13.0), kernels JIT-compiled with the
CUDA 13.4 toolkit, cuDNN 9.24.0 and 9.28.1 with cudnn-frontend 1.34.0,
and nvidia-cutlass-dsl 4.8.1. The settings are dense FP32 state,
`num_householder = 3`, pre-normalized q/k, bf16 q/k/v and output, K =
128 and V = 64. Each run times 320 CUDA-graph replays with warm L2, in
blocks of 8 replays per event pair. Each Cake latency is the median over
6 runs on 4 GPUs. Each cuDNN latency is the median over 3 runs per
version, and the cuDNN column shows the faster version for each
workload. Previous Cake is `backend="cake"` on FlashInfer main
e50e8b05f. Speedup = baseline latency / new latency, computed from the
latencies in the same row (> 1 means this PR is faster).

A_H{H}\_L{L}\_d{n} has H heads, n one-token sequences and one long
sequence of L tokens. For L = 65536, the long sequence has 65536 − n
tokens, so the total is 65536. B_H{H} is one 65536-token sequence.
C_H{H} is two sequences of 36864 and 28672 tokens.

Gates are g = exp(−softplus(0.5·x − b)) with x ~ N(0, 1). `gfi` uses b =
2 and `gmid` uses b = 4. `gslow` uses b = 6, which gives gates close to
1 and slow decay. With `mixh`, heads [0, H/2) use `gfi` and heads [H/2,
H) use `gslow`, both from the same x. With `mixa`, even heads use `gfi`
and odd heads use `gslow`. There is one table each for `gfi`, `gslow`,
`mixh` and `mixa`, covering the 147 target workloads. `gmid` and the 40
additional workloads appear only in the summary numbers above.

### Gate `gfi`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|226.8|112.9|113.2|2.004|0.998|209.8|100.0|100.8|2.082|0.992|

|A_H10_L16384_d1|233.0|112.9|113.2|2.059|0.998|219.9|100.7|100.7|2.183|1.000|

|A_H10_L16384_d15|198.9|107.5|107.3|1.854|1.002|186.9|98.7|98.3|1.902|1.005|

|A_H10_L16384_d4|221.4|113.4|113.4|1.953|1.000|244.4|100.3|100.5|2.431|0.998|

|A_H10_L16384_d8|231.7|108.1|107.5|2.155|1.005|196.9|94.0|94.1|2.093|0.999|

|A_H10_L32768_d0|385.1|193.6|194.1|1.985|0.998|353.7|176.1|175.9|2.010|1.001|

|A_H10_L32768_d1|404.9|194.6|194.7|2.080|1.000|381.6|175.3|176.2|2.166|0.995|

|A_H10_L32768_d15|1097.9|193.8|193.1|5.686|1.004|1032.0|169.3|169.0|6.105|1.001|

|A_H10_L32768_d4|1058.8|191.4|189.4|5.589|1.010|425.6|168.8|168.8|2.520|0.999|

|A_H10_L32768_d8|1058.3|191.9|189.3|5.590|1.014|992.9|169.0|169.2|5.867|0.999|

|A_H10_L65536_d0|734.7|362.1|362.0|2.030|1.000|641.9|311.2|311.4|2.061|1.000|

|A_H10_L65536_d1|779.5|366.7|365.2|2.134|1.004|699.5|311.8|311.5|2.246|1.001|

|A_H10_L65536_d15|1253.2|365.0|363.5|3.448|1.004|1118.2|311.8|311.9|3.585|1.000|

|A_H10_L65536_d4|1215.9|370.2|366.1|3.321|1.011|794.1|311.8|312.1|2.544|0.999|

|A_H10_L65536_d8|1219.3|366.9|365.2|3.339|1.005|1086.3|312.1|312.0|3.482|1.000|
|A_H10_L8192_d0|143.9|68.1|68.5|2.101|0.994|132.9|65.3|65.5|2.030|0.997|
|A_H10_L8192_d1|145.7|68.7|68.9|2.115|0.997|136.8|65.3|65.6|2.085|0.995|

|A_H10_L8192_d15|136.2|63.7|63.2|2.154|1.008|129.4|59.7|59.7|2.166|1.000|
|A_H10_L8192_d4|140.4|69.4|69.4|2.024|1.000|130.3|66.1|65.9|1.978|1.003|
|A_H10_L8192_d8|139.0|63.1|63.2|2.198|0.998|132.4|59.7|59.7|2.217|1.000|
|A_H20_L1024_d1|74.0|33.3|33.3|2.223|1.000|70.0|32.1|32.6|2.146|0.984|
|A_H20_L1024_d16|70.4|41.5|41.5|1.698|1.000|66.6|41.0|41.0|1.623|1.000|
|A_H20_L1024_d32|89.1|51.6|51.7|1.723|0.998|82.3|47.2|47.2|1.744|1.000|
|A_H20_L1024_d4|85.0|35.0|35.0|2.428|1.001|80.2|32.9|32.9|2.442|1.000|

|A_H20_L1024_d64|135.9|82.7|82.4|1.649|1.003|127.5|78.1|78.0|1.635|1.001|

|A_H20_L16384_d0|381.3|192.9|193.2|1.974|0.999|360.4|185.4|185.6|1.942|0.999|

|A_H20_L16384_d1|477.6|188.2|187.3|2.550|1.004|449.3|180.6|180.6|2.488|1.000|

|A_H20_L16384_d15|372.4|188.3|188.0|1.981|1.002|338.6|186.1|186.6|1.815|0.997|

|A_H20_L16384_d4|1198.9|190.4|188.4|6.363|1.011|438.5|180.8|180.8|2.425|1.000|

|A_H20_L16384_d8|362.1|189.1|187.5|1.931|1.009|290.8|180.8|180.6|1.610|1.001|
|A_H20_L2048_d16|84.0|52.8|53.2|1.577|0.992|78.4|49.5|49.5|1.585|1.000|

|A_H20_L2048_d32|106.5|71.1|70.9|1.502|1.003|101.7|66.1|65.9|1.542|1.002|

|A_H20_L32768_d0|721.2|356.9|356.0|2.026|1.003|664.4|332.3|332.4|1.999|1.000|

|A_H20_L32768_d1|934.9|361.2|361.0|2.590|1.001|842.7|333.1|332.8|2.532|1.001|

|A_H20_L32768_d15|1203.4|359.3|357.9|3.363|1.004|1084.8|333.2|332.7|3.261|1.002|

|A_H20_L32768_d4|1163.7|364.0|361.9|3.216|1.006|1046.3|333.1|332.9|3.143|1.001|

|A_H20_L32768_d8|1175.2|359.3|358.6|3.277|1.002|1063.2|332.5|333.0|3.193|0.998|

|A_H20_L65536_d0|1532.6|741.5|747.3|2.051|0.992|1266.6|618.8|619.6|2.044|0.999|

|A_H20_L65536_d1|2032.3|757.4|752.3|2.701|1.007|1629.1|620.1|619.9|2.628|1.000|

|A_H20_L65536_d15|1670.8|766.4|762.1|2.192|1.006|1351.1|619.8|620.1|2.179|1.000|

|A_H20_L65536_d4|1577.6|744.5|747.3|2.111|0.996|1312.0|619.5|619.9|2.117|0.999|

|A_H20_L65536_d8|1639.2|756.2|754.3|2.173|1.002|1330.5|620.3|619.9|2.146|1.001|

|A_H20_L8192_d0|223.5|112.9|113.2|1.975|0.998|211.0|109.2|109.0|1.936|1.002|

|A_H20_L8192_d1|264.6|113.5|114.0|2.320|0.995|249.5|108.4|108.5|2.301|0.999|

|A_H20_L8192_d15|201.5|113.3|112.6|1.789|1.006|184.3|101.0|101.4|1.817|0.996|

|A_H20_L8192_d4|203.5|107.7|107.4|1.895|1.002|242.6|101.2|101.5|2.391|0.997|

|A_H20_L8192_d8|196.6|108.0|108.0|1.820|0.999|161.2|101.8|101.6|1.587|1.003|
|A_H24_L1024_d1|74.0|34.6|34.3|2.157|1.009|71.8|32.9|32.9|2.184|1.000|
|A_H24_L1024_d16|80.1|43.3|43.3|1.852|1.000|74.1|41.1|41.1|1.803|1.001|
|A_H24_L1024_d2|87.2|35.1|35.1|2.486|1.000|82.3|33.0|32.9|2.502|1.002|
|A_H24_L1024_d32|100.6|59.6|59.4|1.694|1.004|94.3|54.5|55.5|1.699|0.982|
|A_H24_L1024_d4|91.1|35.1|35.1|2.599|1.000|86.3|33.1|33.0|2.613|1.001|

|A_H24_L1024_d64|153.8|96.9|96.2|1.598|1.007|143.9|89.2|89.0|1.617|1.002|
|A_H24_L1024_d8|99.2|35.1|35.1|2.829|1.000|94.3|41.0|41.0|2.298|1.000|

|A_H24_L16384_d0|466.8|236.3|236.4|1.974|0.999|409.8|209.5|209.8|1.953|0.998|
|A_H24_L2048_d1|98.6|49.4|49.4|1.995|1.000|92.6|47.1|46.2|2.004|1.020|
|A_H24_L2048_d16|96.5|57.5|57.3|1.683|1.002|89.9|53.4|53.7|1.675|0.994|
|A_H24_L2048_d2|123.9|52.5|52.5|2.361|1.001|116.8|41.3|41.3|2.829|1.000|

|A_H24_L2048_d32|117.0|88.8|88.5|1.323|1.004|108.8|84.0|83.3|1.306|1.008|
|A_H24_L2048_d4|110.1|53.5|53.2|2.067|1.005|104.8|49.5|49.5|2.118|1.000|
|A_H24_L2048_d8|171.9|53.5|53.5|3.213|1.000|160.9|49.5|49.5|3.250|1.000|

|A_H24_L32768_d0|907.8|450.4|449.8|2.018|1.001|767.6|377.6|377.7|2.032|1.000|
|A_H24_L4096_d1|163.6|79.0|79.6|2.055|0.992|153.6|74.8|75.4|2.037|0.992|

|A_H24_L4096_d16|122.5|90.1|89.9|1.362|1.002|114.4|85.3|85.4|1.340|0.999|
|A_H24_L4096_d2|198.9|72.7|72.3|2.750|1.005|184.7|68.7|68.2|2.706|1.007|
|A_H24_L4096_d4|151.4|72.7|72.4|2.092|1.004|140.2|68.7|68.7|2.041|1.000|
|A_H24_L4096_d8|315.8|80.2|80.3|3.934|0.999|295.0|70.3|70.2|4.201|1.001|

|A_H24_L8192_d0|251.0|124.6|125.0|2.008|0.997|234.3|117.2|117.2|1.999|1.000|
|A_H40_L1024_d1|88.7|43.3|43.3|2.050|1.000|84.0|41.3|41.2|2.042|1.003|
|A_H40_L1024_d16|106.6|64.2|64.2|1.661|1.000|97.8|60.0|60.0|1.630|1.000|
|A_H40_L1024_d2|102.3|43.3|43.3|2.364|1.000|94.5|41.2|41.3|2.290|0.998|
|A_H40_L1024_d4|100.1|51.8|52.1|1.922|0.994|94.3|49.5|49.5|1.905|1.000|
|A_H40_L1024_d8|83.7|52.5|52.5|1.593|0.999|78.6|49.5|50.0|1.573|0.990|

|A_H40_L16384_d0|816.1|354.1|353.9|2.306|1.000|730.0|308.4|308.3|2.368|1.000|

|A_H40_L16384_d1|456.9|358.0|358.2|1.276|0.999|399.3|308.4|308.4|1.295|1.000|

|A_H40_L16384_d15|731.7|388.4|386.8|1.892|1.004|627.5|337.7|337.6|1.859|1.000|

|A_H40_L16384_d4|594.0|370.2|368.4|1.613|1.005|451.8|314.5|314.3|1.438|1.001|

|A_H40_L16384_d8|716.7|376.6|376.2|1.905|1.001|600.1|323.3|323.5|1.855|0.999|
|A_H40_L2048_d1|181.8|72.1|71.9|2.527|1.002|172.4|68.0|68.1|2.530|0.999|

|A_H40_L2048_d16|134.4|89.7|89.7|1.499|1.001|119.8|85.0|85.1|1.407|0.998|
|A_H40_L2048_d2|133.8|71.9|71.9|1.859|1.000|125.0|68.3|68.2|1.833|1.002|
|A_H40_L2048_d4|172.8|72.5|72.1|2.398|1.005|172.4|68.4|68.1|2.531|1.005|
|A_H40_L2048_d8|119.9|89.5|89.3|1.342|1.001|114.1|84.5|84.6|1.349|1.000|

|A_H40_L32768_d0|1698.8|733.4|731.8|2.321|1.002|1405.4|598.6|598.7|2.347|1.000|

|A_H40_L32768_d1|1747.5|736.5|731.9|2.388|1.006|1439.8|599.2|599.3|2.402|1.000|

|A_H40_L32768_d15|1848.7|763.4|759.5|2.434|1.005|1514.8|626.7|628.0|2.412|0.998|

|A_H40_L32768_d4|1752.7|734.1|733.0|2.391|1.001|1463.6|604.4|604.4|2.422|1.000|

|A_H40_L32768_d8|1761.0|748.6|745.1|2.363|1.005|1468.0|612.0|611.9|2.399|1.000|

|A_H40_L4096_d1|175.9|116.9|116.6|1.508|1.002|162.4|110.2|110.4|1.471|0.998|

|A_H40_L4096_d16|209.0|124.2|123.5|1.692|1.006|192.1|116.7|116.5|1.648|1.001|

|A_H40_L4096_d2|202.0|116.9|116.5|1.734|1.003|178.0|110.5|109.9|1.620|1.006|

|A_H40_L4096_d4|314.9|117.2|116.7|2.698|1.004|142.3|110.9|110.9|1.283|1.000|

|A_H40_L4096_d8|196.6|117.1|116.6|1.686|1.004|180.6|110.3|110.5|1.635|0.999|

|A_H40_L65536_d0|3448.8|1474.7|1449.5|2.379|1.017|2764.7|1178.6|1178.9|2.345|1.000|

|A_H40_L65536_d1|3470.8|1471.8|1453.4|2.388|1.013|2803.0|1179.6|1179.5|2.376|1.000|

|A_H40_L65536_d15|3559.4|1491.4|1468.9|2.423|1.015|2877.5|1211.9|1211.4|2.375|1.000|

|A_H40_L65536_d4|3481.6|1470.4|1448.0|2.404|1.015|2826.3|1185.5|1186.2|2.383|0.999|

|A_H40_L65536_d8|3538.3|1482.8|1465.8|2.414|1.012|2830.0|1195.1|1195.2|2.368|1.000|

|A_H40_L8192_d0|412.5|209.7|209.0|1.974|1.003|388.4|198.7|199.2|1.950|0.998|

|A_H40_L8192_d1|242.3|209.3|209.5|1.156|0.999|224.0|200.1|199.5|1.123|1.003|

|A_H40_L8192_d15|360.6|215.9|215.6|1.673|1.002|330.6|200.0|200.1|1.653|1.000|

|A_H40_L8192_d4|613.7|210.8|209.7|2.927|1.006|236.1|199.3|199.9|1.181|0.997|

|A_H40_L8192_d8|345.3|210.8|209.3|1.649|1.007|313.0|199.4|199.8|1.567|0.998|
|A_H80_L1024_d1|104.2|82.4|82.4|1.264|1.000|98.0|78.2|78.3|1.251|0.999|

|A_H80_L1024_d16|170.1|112.2|111.1|1.531|1.010|157.8|104.8|104.9|1.504|0.999|
|A_H80_L1024_d2|105.0|83.7|83.5|1.258|1.002|98.5|81.9|81.9|1.203|1.000|
|A_H80_L1024_d4|122.9|84.0|83.8|1.466|1.002|113.7|79.1|79.1|1.438|1.000|
|A_H80_L1024_d8|133.6|83.8|83.7|1.596|1.002|125.4|79.8|79.8|1.571|1.000|

|A_H80_L16384_d0|841.1|711.2|709.6|1.185|1.002|709.1|600.0|600.3|1.181|1.000|

|A_H80_L16384_d1|908.9|721.5|713.1|1.274|1.012|758.8|600.5|601.2|1.262|0.999|

|A_H80_L16384_d15|1386.4|770.4|762.7|1.818|1.010|1152.4|656.7|655.9|1.757|1.001|

|A_H80_L16384_d4|1349.6|726.8|721.0|1.872|1.008|1112.5|613.4|613.4|1.814|1.000|

|A_H80_L16384_d8|1336.8|734.6|729.0|1.834|1.008|1125.6|629.1|629.2|1.789|1.000|

|A_H80_L2048_d1|185.6|154.9|155.8|1.191|0.994|173.7|146.2|147.0|1.181|0.994|

|A_H80_L2048_d16|234.4|155.7|154.7|1.515|1.006|217.0|146.8|147.2|1.475|0.998|

|A_H80_L2048_d2|177.4|157.2|157.4|1.127|0.998|166.0|148.5|148.7|1.116|0.998|

|A_H80_L2048_d4|196.0|155.1|155.1|1.264|1.000|177.7|145.8|145.7|1.220|1.000|

|A_H80_L2048_d8|208.1|155.7|155.1|1.342|1.003|189.3|146.0|146.1|1.296|1.000|

|A_H80_L32768_d0|1618.2|1450.2|1446.0|1.119|1.003|1305.7|1171.7|1171.3|1.115|1.000|

|A_H80_L32768_d1|1745.2|1460.4|1443.8|1.209|1.011|1407.6|1176.0|1176.9|1.196|0.999|

|A_H80_L32768_d15|2786.2|1509.1|1451.9|1.919|1.039|2215.8|1232.4|1232.3|1.798|1.000|

|A_H80_L32768_d4|2749.3|1431.1|1395.9|1.970|1.025|2173.8|1185.3|1185.3|1.834|1.000|

|A_H80_L32768_d8|2714.2|1437.5|1409.6|1.925|1.020|2195.6|1201.4|1200.8|1.828|1.000|

|A_H80_L4096_d0|245.2|219.4|218.6|1.122|1.004|228.1|207.6|206.2|1.106|1.007|

|A_H80_L4096_d1|297.5|219.3|219.3|1.356|1.000|274.0|207.8|206.4|1.328|1.007|

|A_H80_L4096_d16|383.4|244.7|244.2|1.570|1.002|349.6|225.8|226.8|1.542|0.995|

|A_H80_L4096_d2|318.7|219.4|218.8|1.457|1.003|301.3|207.7|206.6|1.459|1.006|

|A_H80_L4096_d4|343.2|219.9|219.1|1.566|1.004|310.2|207.7|207.1|1.498|1.003|

|A_H80_L4096_d8|353.7|219.5|218.0|1.623|1.007|321.8|207.3|207.8|1.548|0.997|

|A_H80_L65536_d0|3262.5|2978.1|2947.7|1.107|1.010|2501.1|2320.1|2320.0|1.078|1.000|

|A_H80_L65536_d1|3462.4|2959.0|2932.7|1.181|1.009|2616.0|2319.3|2321.4|1.127|0.999|

|A_H80_L65536_d15|5504.0|2998.7|2893.2|1.902|1.036|4349.1|2378.3|2377.9|1.829|1.000|

|A_H80_L65536_d4|5525.6|2897.6|2829.3|1.953|1.024|4298.3|2332.9|2333.4|1.842|1.000|

|A_H80_L65536_d8|5589.8|2926.5|2803.8|1.994|1.044|4319.2|2350.0|2348.2|1.839|1.001|

|A_H80_L8192_d0|450.5|355.2|352.9|1.277|1.007|396.0|310.4|310.3|1.276|1.000|

|A_H80_L8192_d1|499.7|358.5|357.6|1.397|1.002|438.7|313.5|314.4|1.395|0.997|

|A_H80_L8192_d15|711.5|423.6|422.5|1.684|1.002|613.1|370.1|370.2|1.656|1.000|

|A_H80_L8192_d4|676.1|374.4|370.9|1.823|1.009|579.1|322.8|323.3|1.791|0.998|

|A_H80_L8192_d8|688.4|391.9|389.5|1.767|1.006|590.6|339.1|339.1|1.741|1.000|
|B_H10|784.5|389.7|389.0|2.016|1.002|641.6|311.0|311.1|2.063|1.000|
|B_H20|1571.5|762.2|763.4|2.058|0.998|1266.6|619.4|619.6|2.044|1.000|

|B_H40|3446.8|1481.3|1475.0|2.337|1.004|2764.5|1178.7|1178.5|2.346|1.000|

|B_H80|3268.6|2992.4|2997.1|1.091|0.998|2500.9|2319.2|2321.1|1.077|0.999|
|C_H10|770.3|386.0|366.9|2.099|1.052|671.6|323.5|316.2|2.124|1.023|
|C_H20|1832.5|750.4|707.9|2.589|1.060|1545.1|632.9|608.7|2.539|1.040|

|C_H40|1702.9|1492.2|1485.2|1.147|1.005|1348.0|1184.8|1164.8|1.157|1.017|

|C_H80|3328.3|2974.8|2948.5|1.129|1.009|2613.7|2328.6|2292.2|1.140|1.016|

### Gate `gslow`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|227.6|223.7|218.2|1.043|1.025|209.8|204.4|199.8|1.051|1.023|

|A_H10_L16384_d1|233.5|223.4|217.8|1.072|1.025|220.0|207.1|202.3|1.087|1.024|

|A_H10_L16384_d15|1199.4|379.8|379.0|3.165|1.002|1123.3|355.1|354.6|3.168|1.001|

|A_H10_L16384_d4|1197.2|234.3|224.7|5.328|1.043|244.4|222.9|217.8|1.122|1.024|

|A_H10_L16384_d8|1207.2|378.9|377.4|3.199|1.004|1132.1|352.7|352.6|3.211|1.000|

|A_H10_L32768_d0|388.4|401.1|379.7|1.023|1.056|354.3|363.0|348.9|1.015|1.041|

|A_H10_L32768_d1|407.8|402.7|390.9|1.043|1.030|381.7|366.9|352.7|1.082|1.040|

|A_H10_L32768_d15|1109.4|470.0|470.1|2.360|1.000|1032.0|436.2|435.9|2.368|1.001|

|A_H10_L32768_d4|1068.9|466.2|462.5|2.311|1.008|425.8|436.0|436.4|0.976|0.999|

|A_H10_L32768_d8|1070.1|465.9|463.6|2.308|1.005|992.9|435.6|435.6|2.279|1.000|

|A_H10_L65536_d0|734.6|652.6|650.0|1.130|1.004|642.9|585.8|586.0|1.097|1.000|

|A_H10_L65536_d1|775.8|662.3|657.0|1.181|1.008|699.7|587.1|586.8|1.193|1.001|

|A_H10_L65536_d15|1234.4|653.2|651.6|1.894|1.002|1118.3|587.3|587.1|1.905|1.000|

|A_H10_L65536_d4|1217.4|661.1|657.0|1.853|1.006|794.3|585.7|586.3|1.355|0.999|

|A_H10_L65536_d8|1195.5|651.7|651.2|1.836|1.001|1086.3|585.5|585.1|1.857|1.001|

|A_H10_L8192_d0|143.9|139.8|138.2|1.041|1.012|132.8|125.5|123.2|1.078|1.019|

|A_H10_L8192_d1|145.7|139.7|138.1|1.055|1.011|137.0|125.2|123.7|1.108|1.012|

|A_H10_L8192_d15|610.0|326.0|325.2|1.876|1.002|571.4|314.6|315.0|1.814|0.999|

|A_H10_L8192_d4|622.1|144.0|141.4|4.399|1.018|582.7|131.8|131.0|4.449|1.006|

|A_H10_L8192_d8|621.1|331.9|330.2|1.881|1.005|583.2|314.3|314.2|1.856|1.000|
|A_H20_L1024_d1|106.8|80.1|80.1|1.332|1.000|100.5|76.0|76.0|1.322|0.999|
|A_H20_L1024_d16|106.2|87.2|87.1|1.220|1.001|98.3|76.1|76.1|1.292|1.000|

|A_H20_L1024_d32|119.0|80.5|80.9|1.472|0.995|106.8|88.4|88.4|1.209|1.000|
|A_H20_L1024_d4|117.2|80.1|80.3|1.461|0.998|110.9|76.0|76.1|1.457|0.999|

|A_H20_L1024_d64|149.5|82.7|82.4|1.814|1.003|129.2|78.1|78.0|1.657|1.001|

|A_H20_L16384_d0|382.8|372.9|361.9|1.058|1.031|360.5|359.9|350.6|1.028|1.026|

|A_H20_L16384_d1|477.9|469.4|468.6|1.020|1.002|449.2|424.8|424.9|1.057|1.000|

|A_H20_L16384_d15|626.7|472.0|471.8|1.328|1.000|579.9|433.4|433.3|1.338|1.000|

|A_H20_L16384_d4|1199.4|474.5|473.9|2.531|1.001|1120.8|425.5|425.0|2.637|1.001|

|A_H20_L16384_d8|1197.8|470.6|469.5|2.551|1.002|1108.8|432.2|432.1|2.566|1.000|

|A_H20_L2048_d16|178.4|152.3|152.7|1.169|0.998|162.8|142.6|142.8|1.140|0.999|

|A_H20_L2048_d32|194.6|154.6|154.6|1.259|1.000|174.7|145.0|145.3|1.203|0.998|

|A_H20_L32768_d0|718.1|648.8|649.9|1.105|0.998|664.9|590.4|590.8|1.125|0.999|

|A_H20_L32768_d1|921.1|653.6|650.0|1.417|1.005|842.8|590.7|591.0|1.426|0.999|

|A_H20_L32768_d15|1187.0|649.7|649.0|1.829|1.001|1084.8|590.2|591.1|1.835|0.999|

|A_H20_L32768_d4|1139.4|652.1|651.7|1.748|1.001|1046.3|591.9|592.2|1.767|0.999|

|A_H20_L32768_d8|1156.3|649.5|648.3|1.784|1.002|1063.1|590.8|590.3|1.801|1.001|

|A_H20_L65536_d0|1508.2|1038.4|1042.9|1.446|0.996|1266.9|905.2|905.7|1.399|0.999|

|A_H20_L65536_d1|1995.7|1048.1|1045.5|1.909|1.003|1629.0|904.4|904.7|1.801|1.000|

|A_H20_L65536_d15|1645.8|1066.9|1069.6|1.539|0.998|1351.6|904.7|904.2|1.495|1.001|

|A_H20_L65536_d4|1567.8|1043.3|1048.9|1.495|0.995|1312.6|906.3|906.0|1.449|1.000|

|A_H20_L65536_d8|1613.6|1057.9|1056.3|1.527|1.001|1330.9|904.0|903.7|1.473|1.000|

|A_H20_L8192_d0|223.7|209.7|204.8|1.092|1.024|211.0|202.3|197.4|1.069|1.025|

|A_H20_L8192_d1|264.7|211.8|206.8|1.280|1.024|249.4|202.4|198.2|1.259|1.021|

|A_H20_L8192_d15|583.2|379.0|378.3|1.542|1.002|534.8|358.1|357.7|1.495|1.001|

|A_H20_L8192_d4|571.4|377.3|376.2|1.519|1.003|577.9|355.8|355.7|1.625|1.000|

|A_H20_L8192_d8|609.5|380.0|378.5|1.610|1.004|564.4|360.3|360.3|1.566|1.000|
|A_H24_L1024_d1|106.8|80.1|80.1|1.332|1.000|100.7|76.1|76.1|1.323|1.000|

|A_H24_L1024_d16|106.8|81.4|81.3|1.313|1.002|100.7|76.1|76.1|1.323|1.000|
|A_H24_L1024_d2|111.9|80.1|80.2|1.394|0.999|105.8|76.1|76.1|1.390|1.000|

|A_H24_L1024_d32|121.3|94.6|94.7|1.281|0.999|115.3|87.6|88.4|1.305|0.992|
|A_H24_L1024_d4|119.0|80.3|80.4|1.481|0.999|112.7|76.1|76.1|1.481|1.000|

|A_H24_L1024_d64|151.0|96.8|96.2|1.570|1.006|146.0|89.2|89.1|1.639|1.002|
|A_H24_L1024_d8|99.8|80.4|80.4|1.242|1.000|94.3|76.1|76.1|1.239|1.000|

|A_H24_L16384_d0|488.0|470.9|462.9|1.054|1.017|409.8|404.5|394.4|1.039|1.026|
|A_H24_L2048_d1|179.2|88.4|87.4|2.050|1.011|167.8|84.8|84.3|1.990|1.006|

|A_H24_L2048_d16|181.8|159.4|159.8|1.137|0.998|169.6|150.7|149.8|1.132|1.006|

|A_H24_L2048_d2|184.6|151.8|151.6|1.218|1.002|172.4|145.0|145.5|1.185|0.997|

|A_H24_L2048_d32|196.6|155.5|155.1|1.267|1.002|185.2|146.8|146.7|1.262|1.001|

|A_H24_L2048_d4|191.0|151.9|151.8|1.258|1.001|178.7|142.8|143.4|1.246|0.996|

|A_H24_L2048_d8|172.0|152.7|152.2|1.130|1.003|160.6|143.5|143.6|1.118|0.999|

|A_H24_L32768_d0|870.1|745.4|747.9|1.163|0.997|767.4|653.1|652.8|1.176|1.000|

|A_H24_L4096_d1|163.6|138.0|134.7|1.215|1.025|153.6|132.6|130.8|1.173|1.013|

|A_H24_L4096_d16|329.2|301.5|301.4|1.092|1.000|306.6|286.1|286.5|1.070|0.998|

|A_H24_L4096_d2|333.9|306.3|305.7|1.092|1.002|309.7|287.0|288.6|1.073|0.995|

|A_H24_L4096_d4|340.2|306.4|305.9|1.112|1.001|316.4|289.3|289.0|1.095|1.001|

|A_H24_L4096_d8|316.7|293.2|293.2|1.080|1.000|294.9|277.4|276.4|1.067|1.004|

|A_H24_L8192_d0|254.4|245.2|242.2|1.050|1.012|234.5|224.4|218.8|1.072|1.026|
|A_H40_L1024_d1|109.3|81.5|81.3|1.345|1.002|104.0|78.1|78.0|1.333|1.001|

|A_H40_L1024_d16|121.3|96.9|96.8|1.254|1.001|114.2|91.1|92.2|1.239|0.988|
|A_H40_L1024_d2|113.2|82.0|81.9|1.382|1.002|107.0|78.0|78.0|1.371|1.000|
|A_H40_L1024_d4|100.6|80.7|81.3|1.238|0.993|94.4|77.4|77.1|1.224|1.003|
|A_H40_L1024_d8|106.8|81.5|81.7|1.307|0.998|100.8|76.9|77.7|1.298|0.990|

|A_H40_L16384_d0|797.6|623.2|626.1|1.274|0.995|729.9|562.8|563.1|1.296|0.999|

|A_H40_L16384_d1|1242.0|625.7|625.5|1.986|1.000|1138.3|563.5|563.3|2.021|1.000|

|A_H40_L16384_d15|961.7|655.0|654.5|1.469|1.001|856.4|587.5|587.4|1.458|1.000|

|A_H40_L16384_d4|1242.2|631.5|629.2|1.974|1.004|1154.7|571.5|571.8|2.019|0.999|

|A_H40_L16384_d8|936.0|632.0|633.2|1.478|0.998|829.6|577.7|577.7|1.436|1.000|

|A_H40_L2048_d1|179.6|158.1|157.6|1.140|1.003|170.3|146.9|147.8|1.152|0.994|

|A_H40_L2048_d16|193.3|158.1|157.9|1.224|1.001|180.6|148.5|147.9|1.221|1.004|

|A_H40_L2048_d2|188.9|157.6|157.7|1.198|0.999|178.5|147.9|147.8|1.208|1.001|

|A_H40_L2048_d4|173.8|158.2|158.7|1.095|0.997|170.3|149.6|150.1|1.135|0.996|

|A_H40_L2048_d8|181.5|157.9|157.6|1.152|1.002|171.1|147.5|148.2|1.154|0.995|

|A_H40_L32768_d0|1694.7|1038.3|1038.7|1.632|1.000|1405.5|853.6|854.1|1.646|0.999|

|A_H40_L32768_d1|1740.9|1037.9|1035.4|1.681|1.002|1440.0|855.0|855.3|1.684|1.000|

|A_H40_L32768_d15|1823.6|1066.2|1059.0|1.722|1.007|1514.9|876.2|876.2|1.729|1.000|

|A_H40_L32768_d4|1747.3|1041.0|1038.2|1.683|1.003|1463.6|858.2|858.2|1.705|1.000|

|A_H40_L32768_d8|1769.3|1050.1|1045.2|1.693|1.005|1468.0|864.7|864.9|1.697|1.000|

|A_H40_L4096_d1|326.9|307.8|307.4|1.064|1.001|309.2|288.0|289.9|1.067|0.993|

|A_H40_L4096_d16|340.9|321.4|321.2|1.061|1.001|318.7|295.8|297.0|1.073|0.996|

|A_H40_L4096_d2|336.3|307.2|308.3|1.091|0.996|317.8|291.0|288.6|1.101|1.008|

|A_H40_L4096_d4|315.8|308.4|307.3|1.028|1.004|309.2|289.8|290.3|1.065|0.998|

|A_H40_L4096_d8|329.4|308.1|307.9|1.070|1.001|310.0|290.3|287.8|1.077|1.009|

|A_H40_L65536_d0|3445.6|1766.9|1761.4|1.956|1.003|2764.5|1436.0|1435.7|1.926|1.000|

|A_H40_L65536_d1|3475.6|1779.3|1758.2|1.977|1.012|2803.0|1436.0|1436.5|1.951|1.000|

|A_H40_L65536_d15|3586.8|1797.3|1787.9|2.006|1.005|2877.8|1465.6|1466.0|1.963|1.000|

|A_H40_L65536_d4|3480.9|1777.7|1769.8|1.967|1.004|2826.5|1444.2|1443.9|1.958|1.000|

|A_H40_L65536_d8|3535.2|1796.0|1775.1|1.992|1.012|2830.0|1449.1|1448.8|1.953|1.000|

|A_H40_L8192_d0|412.9|417.2|417.6|0.989|0.999|388.4|394.9|394.7|0.984|1.001|

|A_H40_L8192_d1|613.5|419.0|417.1|1.471|1.005|580.4|394.8|394.9|1.470|1.000|

|A_H40_L8192_d15|597.6|439.1|438.9|1.362|1.001|556.4|404.1|404.1|1.377|1.000|

|A_H40_L8192_d4|613.8|426.1|425.3|1.443|1.002|580.8|404.9|404.7|1.435|1.000|

|A_H40_L8192_d8|588.2|429.5|429.3|1.370|1.001|549.1|406.0|406.5|1.351|0.999|
|A_H80_L1024_d1|104.5|82.5|82.4|1.267|1.001|97.8|78.2|78.3|1.249|0.998|

|A_H80_L1024_d16|157.9|112.5|111.1|1.422|1.013|146.0|104.8|104.9|1.392|0.999|
|A_H80_L1024_d2|105.0|83.8|83.6|1.256|1.003|98.5|81.8|81.9|1.203|0.999|
|A_H80_L1024_d4|114.7|84.0|83.9|1.367|1.001|106.5|79.1|79.1|1.346|1.000|
|A_H80_L1024_d8|129.2|83.8|83.8|1.541|0.999|120.3|79.8|80.0|1.505|0.998|

|A_H80_L16384_d0|1283.4|969.5|962.6|1.333|1.007|1126.3|853.8|853.6|1.320|1.000|

|A_H80_L16384_d1|1319.2|971.5|963.6|1.369|1.008|1148.5|849.8|849.6|1.352|1.000|

|A_H80_L16384_d15|1616.7|1048.9|1030.5|1.569|1.018|1369.2|898.3|897.1|1.526|1.001|

|A_H80_L16384_d4|1561.2|978.9|977.2|1.598|1.002|1330.6|861.6|862.4|1.543|0.999|

|A_H80_L16384_d8|1591.2|1006.0|996.8|1.596|1.009|1345.7|874.0|874.4|1.539|1.000|

|A_H80_L2048_d1|183.3|154.8|155.8|1.176|0.993|171.0|146.1|146.9|1.164|0.994|

|A_H80_L2048_d16|230.2|155.6|154.6|1.488|1.006|211.7|146.8|147.1|1.439|0.998|

|A_H80_L2048_d2|177.4|157.2|157.4|1.127|0.998|165.9|148.4|148.6|1.117|0.999|

|A_H80_L2048_d4|186.4|155.1|154.9|1.203|1.002|172.2|145.8|145.8|1.181|1.000|

|A_H80_L2048_d8|201.7|155.7|155.1|1.300|1.003|186.2|146.2|146.1|1.275|1.001|

|A_H80_L32768_d0|2688.5|1704.0|1655.7|1.624|1.029|2223.3|1416.5|1416.5|1.570|1.000|

|A_H80_L32768_d1|2721.5|1694.0|1660.1|1.639|1.020|2245.1|1422.6|1422.6|1.578|1.000|

|A_H80_L32768_d15|3000.2|1750.8|1698.7|1.766|1.031|2430.8|1472.8|1473.4|1.650|1.000|

|A_H80_L32768_d4|2977.3|1701.6|1666.6|1.786|1.021|2398.4|1428.4|1428.8|1.679|1.000|

|A_H80_L32768_d8|2999.8|1728.2|1671.9|1.794|1.034|2409.9|1444.6|1444.2|1.669|1.000|

|A_H80_L4096_d0|322.9|298.2|299.0|1.080|0.997|303.2|280.8|281.2|1.078|0.999|

|A_H80_L4096_d1|345.2|299.4|298.4|1.157|1.004|324.2|281.0|281.1|1.154|1.000|

|A_H80_L4096_d16|380.6|328.5|326.0|1.168|1.008|346.9|302.8|302.0|1.149|1.002|

|A_H80_L4096_d2|320.3|298.7|299.6|1.069|0.997|301.3|281.0|281.2|1.071|0.999|

|A_H80_L4096_d4|335.2|298.7|300.0|1.117|0.996|313.5|281.6|281.7|1.113|1.000|

|A_H80_L4096_d8|348.3|298.7|300.1|1.161|0.995|322.0|281.9|281.9|1.142|1.000|

|A_H80_L65536_d0|5467.1|3217.7|3121.3|1.752|1.031|4422.3|2562.8|2562.8|1.726|1.000|

|A_H80_L65536_d1|5494.0|3201.6|3109.4|1.767|1.030|4443.4|2566.4|2566.6|1.731|1.000|

|A_H80_L65536_d15|5735.7|3177.8|3151.2|1.820|1.008|4563.7|2618.9|2619.1|1.742|1.000|

|A_H80_L65536_d4|5739.2|3168.8|3123.2|1.838|1.015|4517.1|2576.6|2577.2|1.753|1.000|

|A_H80_L65536_d8|5767.8|3181.9|3122.7|1.847|1.019|4543.1|2591.9|2591.4|1.753|1.000|

|A_H80_L8192_d0|613.1|594.7|594.5|1.031|1.000|578.1|553.6|553.7|1.044|1.000|

|A_H80_L8192_d1|635.5|594.6|594.1|1.070|1.001|599.4|553.7|553.9|1.082|1.000|

|A_H80_L8192_d15|908.4|646.4|646.5|1.405|1.000|827.2|601.2|601.6|1.375|0.999|

|A_H80_L8192_d4|881.4|604.8|604.7|1.457|1.000|798.7|566.2|565.8|1.412|1.001|

|A_H80_L8192_d8|890.3|621.5|621.3|1.433|1.000|812.2|577.0|577.0|1.408|1.000|
|B_H10|759.2|682.0|680.8|1.115|1.002|642.6|585.5|585.7|1.097|1.000|
|B_H20|1527.5|1063.4|1063.6|1.436|1.000|1267.3|905.1|905.0|1.400|1.000|

|B_H40|3437.2|1791.9|1772.6|1.939|1.011|2764.5|1435.2|1435.4|1.926|1.000|

|B_H80|5381.2|3273.9|3176.4|1.694|1.031|4420.6|2564.0|2562.4|1.725|1.001|
|C_H10|769.5|689.6|656.4|1.172|1.051|671.9|587.0|573.1|1.172|1.024|
|C_H20|1784.9|1030.6|985.9|1.810|1.045|1545.3|907.5|865.8|1.785|1.048|

|C_H40|3018.1|1973.9|1664.3|1.813|1.186|2499.7|1655.5|1410.2|1.773|1.174|

|C_H80|4777.2|3522.9|3156.9|1.513|1.116|3766.2|2804.0|2542.2|1.482|1.103|

### Gate `mixh`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|228.1|386.4|218.2|1.046|1.771|210.8|357.4|200.3|1.052|1.784|

|A_H10_L16384_d1|234.1|384.1|218.1|1.073|1.761|220.5|358.1|202.4|1.089|1.769|

|A_H10_L16384_d15|1208.3|381.8|381.7|3.166|1.000|1128.8|359.1|359.9|3.136|0.998|

|A_H10_L16384_d4|1203.8|383.8|225.2|5.345|1.704|244.8|357.8|217.7|1.124|1.643|

|A_H10_L16384_d8|1211.8|379.4|379.0|3.198|1.001|1138.7|352.8|352.5|3.231|1.001|

|A_H10_L32768_d0|387.6|696.0|378.6|1.024|1.838|354.7|443.8|348.7|1.017|1.273|

|A_H10_L32768_d1|406.9|696.5|389.6|1.044|1.787|382.5|440.8|352.8|1.084|1.249|

|A_H10_L32768_d15|1098.0|624.1|623.9|1.760|1.000|1032.8|436.4|436.1|2.368|1.001|

|A_H10_L32768_d4|1057.2|540.4|540.3|1.957|1.000|426.4|436.4|436.3|0.977|1.000|

|A_H10_L32768_d8|1057.9|537.3|537.3|1.969|1.000|993.7|434.4|434.2|2.288|1.000|

|A_H10_L65536_d0|716.8|791.9|791.8|0.905|1.000|642.8|589.5|589.4|1.091|1.000|

|A_H10_L65536_d1|745.1|792.2|792.5|0.940|1.000|700.4|587.8|587.5|1.192|1.001|

|A_H10_L65536_d15|1194.4|793.4|793.2|1.506|1.000|1119.5|590.8|590.9|1.894|1.000|

|A_H10_L65536_d4|1148.2|792.7|792.4|1.449|1.000|795.0|588.0|588.4|1.351|0.999|

|A_H10_L65536_d8|1158.7|794.3|793.7|1.460|1.001|1087.3|587.9|588.1|1.849|1.000|

|A_H10_L8192_d0|144.4|332.0|139.4|1.036|2.382|133.6|317.6|124.1|1.077|2.560|

|A_H10_L8192_d1|146.2|332.0|138.8|1.053|2.393|137.6|316.7|124.0|1.110|2.554|

|A_H10_L8192_d15|613.0|321.8|321.7|1.905|1.000|574.2|308.6|308.8|1.859|0.999|

|A_H10_L8192_d4|628.6|332.7|141.6|4.440|2.350|589.1|319.8|131.5|4.478|2.431|

|A_H10_L8192_d8|625.6|324.7|323.8|1.932|1.003|586.5|313.1|313.0|1.874|1.000|
|A_H20_L1024_d1|112.9|80.1|80.1|1.409|1.000|106.7|76.0|76.0|1.405|1.000|

|A_H20_L1024_d16|110.9|86.3|86.3|1.285|1.000|104.6|76.0|76.0|1.377|1.000|

|A_H20_L1024_d32|121.6|80.1|80.1|1.518|1.000|114.9|88.2|88.2|1.302|1.000|
|A_H20_L1024_d4|129.0|80.1|80.1|1.610|1.000|121.9|76.0|76.0|1.605|1.000|

|A_H20_L1024_d64|151.6|82.9|82.4|1.839|1.005|142.6|78.3|78.0|1.828|1.004|

|A_H20_L16384_d0|382.9|469.1|361.9|1.058|1.297|361.4|656.8|350.0|1.033|1.876|

|A_H20_L16384_d1|478.1|465.2|464.4|1.029|1.002|450.4|497.7|497.8|0.905|1.000|

|A_H20_L16384_d15|618.6|466.3|466.6|1.326|0.999|576.9|582.0|581.8|0.991|1.000|

|A_H20_L16384_d4|1201.0|466.1|465.4|2.581|1.001|1131.1|496.6|495.9|2.281|1.001|

|A_H20_L16384_d8|1205.9|468.2|466.6|2.584|1.003|1122.4|505.4|505.7|2.219|0.999|

|A_H20_L2048_d16|183.8|150.3|149.8|1.227|1.003|172.1|141.8|141.7|1.214|1.000|

|A_H20_L2048_d32|196.8|153.0|153.2|1.285|0.998|183.9|144.8|143.8|1.279|1.007|

|A_H20_L32768_d0|708.7|640.1|639.4|1.108|1.001|665.5|737.4|738.7|0.901|0.998|

|A_H20_L32768_d1|899.7|637.2|637.2|1.412|1.000|844.1|738.5|740.4|1.140|0.997|

|A_H20_L32768_d15|1158.9|637.9|637.1|1.819|1.001|1086.2|739.6|741.5|1.465|0.997|

|A_H20_L32768_d4|1117.2|638.9|638.8|1.749|1.000|1047.4|737.5|737.7|1.420|1.000|

|A_H20_L32768_d8|1135.1|639.0|639.3|1.775|0.999|1064.3|739.7|738.5|1.441|1.002|

|A_H20_L65536_d0|1443.3|1012.0|1018.5|1.417|0.994|1267.7|1188.0|1188.1|1.067|1.000|

|A_H20_L65536_d1|1929.1|1026.7|1027.3|1.878|0.999|1630.5|1187.7|1188.6|1.372|0.999|

|A_H20_L65536_d15|1566.1|1030.4|1036.3|1.511|0.994|1352.0|1189.5|1189.3|1.137|1.000|

|A_H20_L65536_d4|1492.1|1012.1|1015.3|1.470|0.997|1313.0|1189.3|1189.4|1.104|1.000|

|A_H20_L65536_d8|1542.5|1018.0|1022.6|1.508|0.995|1331.8|1193.9|1194.2|1.115|1.000|

|A_H20_L8192_d0|224.3|380.1|205.1|1.094|1.854|211.5|364.4|197.4|1.072|1.846|

|A_H20_L8192_d1|265.5|380.8|207.4|1.280|1.836|250.0|363.4|198.4|1.260|1.831|

|A_H20_L8192_d15|584.1|378.8|378.1|1.545|1.002|536.1|356.1|356.2|1.505|0.999|

|A_H20_L8192_d4|575.2|375.5|374.8|1.534|1.002|585.2|355.8|356.0|1.644|0.999|

|A_H20_L8192_d8|614.9|375.8|375.5|1.638|1.001|574.3|361.2|361.4|1.589|0.999|
|A_H24_L1024_d1|114.7|80.1|80.1|1.431|1.000|108.5|76.0|76.0|1.428|1.000|

|A_H24_L1024_d16|112.6|80.6|80.4|1.401|1.002|105.4|76.2|76.2|1.383|1.000|
|A_H24_L1024_d2|117.0|80.1|80.1|1.460|1.000|110.8|76.0|76.0|1.458|1.001|

|A_H24_L1024_d32|127.2|94.3|93.8|1.356|1.006|119.5|87.7|88.2|1.354|0.994|
|A_H24_L1024_d4|129.3|80.1|80.1|1.613|1.000|121.5|76.1|76.0|1.600|1.002|

|A_H24_L1024_d64|158.7|96.5|96.3|1.649|1.003|149.4|89.5|89.1|1.676|1.004|
|A_H24_L1024_d8|98.6|80.1|80.1|1.230|1.000|94.3|76.0|76.1|1.239|0.998|

|A_H24_L16384_d0|440.0|507.0|419.0|1.050|1.210|410.6|480.1|393.8|1.043|1.219|

|A_H24_L2048_d1|186.1|157.9|87.3|2.132|1.809|174.6|149.7|84.2|2.073|1.777|

|A_H24_L2048_d16|186.9|160.0|160.0|1.168|1.000|172.2|150.0|149.7|1.151|1.002|

|A_H24_L2048_d2|189.4|150.8|150.6|1.258|1.001|177.1|143.8|143.7|1.232|1.000|

|A_H24_L2048_d32|200.5|154.4|153.9|1.303|1.003|186.3|145.0|145.0|1.285|1.000|

|A_H24_L2048_d4|201.3|151.0|151.0|1.333|1.000|188.3|142.2|142.8|1.319|0.996|

|A_H24_L2048_d8|170.5|151.8|151.7|1.124|1.000|160.2|143.3|142.6|1.123|1.005|

|A_H24_L32768_d0|837.4|714.6|714.5|1.172|1.000|767.4|654.4|654.0|1.173|1.001|

|A_H24_L4096_d1|165.5|308.5|135.7|1.220|2.274|154.0|292.6|131.2|1.174|2.230|

|A_H24_L4096_d16|331.9|301.9|301.1|1.102|1.003|307.8|283.7|283.1|1.087|1.002|

|A_H24_L4096_d2|335.2|306.1|305.3|1.098|1.003|311.2|287.4|288.2|1.080|0.997|

|A_H24_L4096_d4|348.7|304.8|304.6|1.145|1.000|323.2|286.7|288.1|1.122|0.995|

|A_H24_L4096_d8|314.6|292.6|292.5|1.076|1.001|293.2|275.9|277.9|1.055|0.993|

|A_H24_L8192_d0|250.1|395.4|235.5|1.062|1.679|235.7|380.0|220.1|1.071|1.726|
|A_H40_L1024_d1|121.1|81.7|81.2|1.492|1.006|112.8|77.8|77.5|1.456|1.003|

|A_H40_L1024_d16|126.0|96.6|96.1|1.310|1.005|114.6|90.5|91.2|1.256|0.992|
|A_H40_L1024_d2|127.7|81.3|81.2|1.574|1.002|119.0|77.2|77.4|1.538|0.998|
|A_H40_L1024_d4|100.1|81.1|81.4|1.230|0.996|92.7|77.0|77.5|1.197|0.994|
|A_H40_L1024_d8|111.9|81.5|81.3|1.375|1.002|104.9|78.0|78.2|1.342|0.998|

|A_H40_L16384_d0|775.9|611.7|614.6|1.263|0.995|730.8|559.8|559.5|1.306|1.000|

|A_H40_L16384_d1|1231.3|610.7|608.7|2.023|1.003|1130.3|560.5|560.3|2.017|1.000|

|A_H40_L16384_d15|697.2|635.2|634.9|1.098|1.000|635.3|586.0|585.6|1.085|1.001|

|A_H40_L16384_d4|1221.8|616.5|615.6|1.985|1.001|1133.5|568.5|568.3|1.994|1.000|

|A_H40_L16384_d8|670.5|621.3|621.1|1.080|1.000|610.5|575.9|576.6|1.059|0.999|

|A_H40_L2048_d1|182.4|157.9|156.3|1.167|1.011|170.2|147.5|147.9|1.151|0.997|

|A_H40_L2048_d16|196.9|157.6|156.4|1.259|1.008|182.2|147.5|147.6|1.234|0.999|

|A_H40_L2048_d2|204.2|156.6|156.2|1.307|1.003|188.6|147.1|146.5|1.287|1.004|

|A_H40_L2048_d4|173.6|156.8|157.8|1.100|0.994|169.4|147.9|148.3|1.142|0.997|

|A_H40_L2048_d8|187.4|156.2|156.4|1.198|0.999|173.2|147.6|148.1|1.169|0.997|

|A_H40_L32768_d0|1590.0|995.2|996.0|1.596|0.999|1405.8|850.2|850.7|1.652|0.999|

|A_H40_L32768_d1|1630.0|995.6|997.3|1.634|0.998|1439.7|853.0|852.7|1.688|1.000|

|A_H40_L32768_d15|1715.3|1022.7|1023.9|1.675|0.999|1515.7|869.1|868.6|1.745|1.001|

|A_H40_L32768_d4|1641.4|1007.0|1007.1|1.630|1.000|1464.4|851.0|851.2|1.720|1.000|

|A_H40_L32768_d8|1656.9|997.5|1002.0|1.654|0.995|1468.2|857.4|857.2|1.713|1.000|

|A_H40_L4096_d1|336.0|309.9|307.4|1.093|1.008|310.5|288.9|289.6|1.072|0.998|

|A_H40_L4096_d16|343.2|320.4|323.2|1.062|0.991|315.6|296.1|294.8|1.070|1.004|

|A_H40_L4096_d2|358.1|307.6|309.7|1.156|0.993|327.2|289.3|288.3|1.135|1.004|

|A_H40_L4096_d4|315.1|308.5|308.2|1.022|1.001|305.6|289.8|288.0|1.061|1.006|

|A_H40_L4096_d8|332.7|308.7|307.4|1.082|1.004|306.7|289.5|288.6|1.063|1.003|

|A_H40_L65536_d0|3318.8|1751.4|1744.9|1.902|1.004|2764.2|1440.0|1441.1|1.918|0.999|

|A_H40_L65536_d1|3362.6|1754.2|1740.3|1.932|1.008|2802.6|1442.5|1440.7|1.945|1.001|

|A_H40_L65536_d15|3454.7|1761.7|1751.7|1.972|1.006|2878.0|1465.1|1465.2|1.964|1.000|

|A_H40_L65536_d4|3384.7|1757.3|1737.9|1.948|1.011|2826.9|1444.4|1445.2|1.956|0.999|

|A_H40_L65536_d8|3400.1|1759.8|1752.3|1.940|1.004|2829.6|1449.6|1450.5|1.951|0.999|

|A_H40_L8192_d0|413.2|503.2|502.2|0.823|1.002|389.4|474.9|476.0|0.818|0.998|

|A_H40_L8192_d1|629.4|499.6|497.9|1.264|1.003|577.6|476.9|476.2|1.213|1.002|

|A_H40_L8192_d15|600.1|608.4|609.2|0.985|0.999|551.6|482.2|481.4|1.146|1.002|

|A_H40_L8192_d4|612.7|513.1|512.4|1.196|1.001|572.0|486.5|486.7|1.175|1.000|

|A_H40_L8192_d8|591.6|515.0|515.2|1.148|1.000|543.3|483.2|483.6|1.124|0.999|
|A_H80_L1024_d1|104.1|82.4|82.7|1.259|0.997|97.3|78.3|78.3|1.243|1.000|

|A_H80_L1024_d16|164.6|111.9|111.1|1.482|1.007|153.5|104.7|105.4|1.457|0.994|
|A_H80_L1024_d2|105.0|83.7|83.3|1.260|1.005|98.5|82.1|82.1|1.200|1.000|
|A_H80_L1024_d4|115.7|83.8|83.7|1.382|1.001|108.5|79.5|79.5|1.364|1.000|
|A_H80_L1024_d8|126.5|83.8|83.7|1.512|1.002|119.0|80.0|80.0|1.486|1.000|

|A_H80_L16384_d0|1275.3|952.3|948.2|1.345|1.004|1128.4|848.9|848.9|1.329|1.000|

|A_H80_L16384_d1|1297.9|945.1|943.3|1.376|1.002|1145.7|845.5|845.5|1.355|1.000|

|A_H80_L16384_d15|1314.6|997.4|990.9|1.327|1.007|1144.0|891.5|891.9|1.283|0.999|

|A_H80_L16384_d4|1264.1|959.9|951.5|1.328|1.009|1113.7|854.3|854.7|1.303|1.000|

|A_H80_L16384_d8|1292.4|983.6|976.8|1.323|1.007|1128.5|871.0|871.6|1.295|0.999|

|A_H80_L2048_d1|185.1|154.9|155.8|1.188|0.994|172.5|146.0|147.2|1.171|0.992|

|A_H80_L2048_d16|220.4|155.6|154.6|1.426|1.006|212.1|147.2|147.5|1.438|0.998|

|A_H80_L2048_d2|176.7|157.4|157.4|1.122|1.000|165.3|149.2|149.2|1.108|1.000|

|A_H80_L2048_d4|189.2|155.1|154.9|1.222|1.002|174.8|145.9|145.8|1.198|1.000|

|A_H80_L2048_d8|199.2|155.5|154.8|1.287|1.005|185.1|146.5|146.3|1.265|1.001|

|A_H80_L32768_d0|2639.3|1676.6|1632.5|1.617|1.027|2200.9|1418.6|1418.3|1.552|1.000|

|A_H80_L32768_d1|2670.8|1679.6|1639.6|1.629|1.024|2229.9|1416.8|1418.4|1.572|0.999|

|A_H80_L32768_d15|2686.5|1713.8|1693.0|1.587|1.012|2210.2|1472.5|1473.0|1.500|1.000|

|A_H80_L32768_d4|2631.2|1668.9|1640.1|1.604|1.018|2183.1|1430.2|1430.6|1.526|1.000|

|A_H80_L32768_d8|2674.0|1707.0|1676.3|1.595|1.018|2193.3|1442.8|1442.4|1.521|1.000|

|A_H80_L4096_d0|339.2|396.1|391.8|0.866|1.011|311.5|371.8|371.6|0.838|1.000|

|A_H80_L4096_d1|354.9|392.7|395.9|0.896|0.992|326.2|369.0|369.1|0.884|1.000|

|A_H80_L4096_d16|366.6|424.6|421.9|0.869|1.007|342.1|391.8|389.8|0.877|1.005|

|A_H80_L4096_d2|319.9|395.7|394.2|0.811|1.004|298.6|369.0|371.8|0.803|0.992|

|A_H80_L4096_d4|335.8|396.1|394.4|0.851|1.004|309.7|372.4|370.9|0.835|1.004|

|A_H80_L4096_d8|347.0|396.5|394.6|0.879|1.005|320.2|371.2|371.2|0.863|1.000|

|A_H80_L65536_d0|5416.4|3186.6|3059.4|1.770|1.042|4355.6|2583.6|2583.5|1.686|1.000|

|A_H80_L65536_d1|5393.5|3153.2|3063.6|1.761|1.029|4371.4|2598.8|2598.8|1.682|1.000|

|A_H80_L65536_d15|5494.5|3186.2|3141.8|1.749|1.014|4324.6|2636.9|2636.5|1.640|1.000|

|A_H80_L65536_d4|5469.9|3126.1|3068.6|1.783|1.019|4293.6|2605.9|2606.8|1.647|1.000|

|A_H80_L65536_d8|5434.4|3164.3|3071.6|1.769|1.030|4317.6|2613.9|2616.7|1.650|0.999|

|A_H80_L8192_d0|636.2|596.5|595.9|1.068|1.001|585.3|552.3|552.1|1.060|1.000|

|A_H80_L8192_d1|649.9|599.6|599.5|1.084|1.000|596.8|552.4|552.4|1.080|1.000|

|A_H80_L8192_d15|680.0|644.6|644.5|1.055|1.000|613.0|602.7|603.0|1.017|1.000|

|A_H80_L8192_d4|638.4|605.3|604.4|1.056|1.001|584.2|564.0|564.0|1.036|1.000|

|A_H80_L8192_d8|653.9|626.4|625.8|1.045|1.001|592.0|574.9|574.8|1.030|1.000|
|B_H10|718.0|792.7|793.8|0.904|0.999|642.6|589.4|589.9|1.089|0.999|

|B_H20|1452.9|1031.3|1026.2|1.416|1.005|1268.0|1188.2|1187.7|1.068|1.000|

|B_H40|3319.8|1748.1|1754.8|1.892|0.996|2764.5|1441.3|1440.5|1.919|1.001|

|B_H80|5386.1|3178.0|3137.3|1.717|1.013|4356.1|2583.8|2584.4|1.686|1.000|
|C_H10|717.6|879.5|611.0|1.175|1.440|672.7|712.6|573.1|1.174|1.244|
|C_H20|1659.2|1258.7|927.2|1.789|1.358|1546.5|1197.4|866.2|1.785|1.382|

|C_H40|2934.3|1890.8|1618.8|1.813|1.168|2498.3|1655.2|1418.6|1.761|1.167|

|C_H80|3200.3|3473.9|3167.8|1.010|1.097|2599.6|2806.6|2553.9|1.018|1.099|

### Gate `mixa`

| Workload | B200 cuDNN (µs) | B200 previous Cake (µs) | B200 new Cake
(µs) | B200 vs cuDNN | B200 vs previous | GB300 cuDNN (µs) | GB300
previous Cake (µs) | GB300 new Cake (µs) | GB300 vs cuDNN | GB300 vs
previous |
|---|---|---|---|---|---|---|---|---|---|---|

|A_H10_L16384_d0|228.6|388.1|218.1|1.048|1.779|209.9|365.3|200.7|1.046|1.820|

|A_H10_L16384_d1|234.4|385.1|217.7|1.077|1.769|219.9|365.3|201.6|1.091|1.812|

|A_H10_L16384_d15|1209.3|382.7|382.3|3.163|1.001|1130.6|358.6|358.9|3.150|0.999|

|A_H10_L16384_d4|1204.9|386.5|225.2|5.351|1.717|244.4|365.7|217.7|1.123|1.680|

|A_H10_L16384_d8|1213.0|382.3|381.9|3.176|1.001|1140.8|359.8|360.0|3.169|1.000|

|A_H10_L32768_d0|387.2|699.5|377.7|1.025|1.852|353.8|446.1|349.1|1.013|1.278|

|A_H10_L32768_d1|406.4|700.1|389.4|1.044|1.798|381.6|450.4|353.3|1.080|1.275|

|A_H10_L32768_d15|1098.9|464.3|464.1|2.368|1.000|1032.7|440.5|440.5|2.344|1.000|

|A_H10_L32768_d4|1058.0|460.6|460.2|2.299|1.001|425.6|439.1|438.9|0.970|1.001|

|A_H10_L32768_d8|1058.8|461.3|461.1|2.296|1.000|992.8|437.4|437.4|2.270|1.000|

|A_H10_L65536_d0|713.2|637.0|637.2|1.119|1.000|642.1|591.2|591.2|1.086|1.000|

|A_H10_L65536_d1|743.4|635.6|635.6|1.170|1.000|699.7|590.6|590.2|1.186|1.001|

|A_H10_L65536_d15|1194.4|637.0|637.3|1.874|1.000|1118.8|591.1|590.6|1.894|1.001|

|A_H10_L65536_d4|1148.3|636.9|636.4|1.805|1.001|793.8|589.6|589.6|1.346|1.000|

|A_H10_L65536_d8|1160.1|634.5|634.6|1.828|1.000|1085.8|590.7|590.7|1.838|1.000|

|A_H10_L8192_d0|144.8|335.1|139.3|1.039|2.406|133.4|319.7|123.9|1.077|2.581|

|A_H10_L8192_d1|146.2|338.2|138.7|1.054|2.438|137.4|322.8|124.1|1.107|2.600|

|A_H10_L8192_d15|613.3|330.7|330.2|1.857|1.001|574.8|315.5|315.6|1.821|1.000|

|A_H10_L8192_d4|629.4|338.4|141.4|4.450|2.393|588.9|325.1|131.1|4.492|2.480|

|A_H10_L8192_d8|626.4|332.6|332.4|1.885|1.001|586.2|315.9|316.6|1.851|0.998|
|A_H20_L1024_d1|112.9|80.1|80.2|1.408|0.999|106.5|76.1|76.1|1.399|1.000|

|A_H20_L1024_d16|110.6|87.4|87.5|1.264|0.999|103.9|76.2|76.1|1.365|1.001|

|A_H20_L1024_d32|124.0|80.4|80.3|1.545|1.001|115.2|89.4|88.9|1.296|1.006|
|A_H20_L1024_d4|128.4|80.3|80.1|1.602|1.002|121.2|76.1|76.1|1.592|1.000|

|A_H20_L1024_d64|150.7|82.7|82.2|1.833|1.006|141.9|78.0|78.0|1.820|1.000|

|A_H20_L16384_d0|382.9|473.9|361.5|1.059|1.311|360.4|664.7|350.2|1.029|1.898|

|A_H20_L16384_d1|478.0|475.9|475.5|1.005|1.001|449.2|421.7|422.5|1.063|0.998|

|A_H20_L16384_d15|619.3|473.9|473.9|1.307|1.000|574.4|437.3|437.5|1.313|0.999|

|A_H20_L16384_d4|1198.8|475.4|474.8|2.525|1.001|1131.7|421.8|421.9|2.682|1.000|

|A_H20_L16384_d8|1206.1|471.5|470.5|2.563|1.002|1124.1|428.1|429.2|2.619|0.997|

|A_H20_L2048_d16|184.8|152.4|152.3|1.213|1.001|170.8|142.8|142.3|1.200|1.003|

|A_H20_L2048_d32|196.3|155.1|155.0|1.267|1.000|184.8|144.1|144.4|1.280|0.998|

|A_H20_L32768_d0|705.2|646.6|646.2|1.091|1.001|664.7|594.2|594.3|1.118|1.000|

|A_H20_L32768_d1|897.5|649.5|649.9|1.381|0.999|842.9|596.1|596.2|1.414|1.000|

|A_H20_L32768_d15|1159.2|647.0|646.4|1.793|1.001|1084.9|598.6|598.5|1.813|1.000|

|A_H20_L32768_d4|1117.6|645.6|646.0|1.730|0.999|1047.6|597.8|597.9|1.752|1.000|

|A_H20_L32768_d8|1136.4|647.8|648.6|1.752|0.999|1063.7|595.9|596.1|1.784|1.000|

|A_H20_L65536_d0|1438.6|1001.5|1005.6|1.431|0.996|1266.6|913.2|913.7|1.386|0.999|

|A_H20_L65536_d1|1906.3|1014.3|1008.8|1.890|1.005|1629.0|911.4|910.6|1.789|1.001|

|A_H20_L65536_d15|1560.2|1019.6|1026.5|1.520|0.993|1351.3|913.5|913.6|1.479|1.000|

|A_H20_L65536_d4|1489.8|1005.8|1009.3|1.476|0.997|1312.9|912.1|911.4|1.440|1.001|

|A_H20_L65536_d8|1533.4|1013.1|1015.8|1.510|0.997|1329.8|912.9|912.1|1.458|1.001|

|A_H20_L8192_d0|224.8|383.4|205.3|1.095|1.868|211.4|365.3|198.0|1.068|1.845|

|A_H20_L8192_d1|265.7|385.4|208.1|1.277|1.853|249.8|366.8|197.6|1.264|1.856|

|A_H20_L8192_d15|582.9|381.7|381.1|1.529|1.001|537.3|361.3|361.6|1.486|0.999|

|A_H20_L8192_d4|580.5|380.4|379.9|1.528|1.001|585.5|361.7|361.9|1.618|0.999|

|A_H20_L8192_d8|615.2|380.4|379.7|1.620|1.002|573.9|360.5|360.5|1.592|1.000|
|A_H24_L1024_d1|114.9|80.3|80.1|1.434|1.002|107.1|76.1|76.1|1.408|1.000|

|A_H24_L1024_d16|111.9|81.9|81.9|1.366|1.000|105.0|76.2|76.1|1.380|1.001|
|A_H24_L1024_d2|117.0|80.4|80.2|1.459|1.002|110.8|76.1|76.1|1.455|1.000|

|A_H24_L1024_d32|127.7|95.4|95.4|1.339|1.001|119.1|88.7|88.5|1.346|1.002|
|A_H24_L1024_d4|129.3|80.5|80.6|1.603|0.998|121.4|76.1|76.1|1.595|1.000|

|A_H24_L1024_d64|159.2|96.5|96.3|1.654|1.003|149.1|89.4|89.2|1.672|1.003|
|A_H24_L1024_d8|99.8|81.0|80.9|1.234|1.001|94.2|76.2|76.2|1.237|1.001|

|A_H24_L16384_d0|439.6|515.3|418.3|1.051|1.232|409.8|486.5|393.6|1.041|1.236|

|A_H24_L2048_d1|186.6|158.6|87.4|2.135|1.814|174.4|149.8|84.0|2.076|1.783|

|A_H24_L2048_d16|185.8|160.8|160.9|1.155|1.000|172.6|151.6|151.2|1.142|1.003|

|A_H24_L2048_d2|188.9|151.8|151.8|1.245|1.000|176.6|145.0|145.3|1.215|0.998|

|A_H24_L2048_d32|200.4|155.9|155.4|1.290|1.003|186.2|145.6|145.6|1.279|1.000|

|A_H24_L2048_d4|202.6|151.9|151.9|1.334|1.000|188.6|142.9|143.3|1.316|0.997|

|A_H24_L2048_d8|172.5|152.5|152.3|1.133|1.001|161.0|143.7|143.7|1.120|1.000|

|A_H24_L32768_d0|827.0|712.7|708.8|1.167|1.006|766.6|662.7|662.6|1.157|1.000|

|A_H24_L4096_d1|165.6|310.3|135.8|1.220|2.286|153.9|294.5|130.9|1.176|2.250|

|A_H24_L4096_d16|331.4|302.5|302.4|1.096|1.000|306.4|283.3|284.6|1.077|0.995|

|A_H24_L4096_d2|336.0|307.1|306.8|1.095|1.001|312.8|288.4|287.9|1.086|1.002|

|A_H24_L4096_d4|348.9|307.0|306.7|1.138|1.001|323.8|288.1|288.1|1.124|1.000|

|A_H24_L4096_d8|316.9|293.5|293.6|1.079|1.000|294.6|277.0|277.5|1.062|0.998|

|A_H24_L8192_d0|249.8|397.0|234.5|1.065|1.693|234.9|383.9|220.5|1.066|1.741|
|A_H40_L1024_d1|121.1|82.2|82.2|1.474|1.000|113.0|77.5|77.7|1.454|0.998|

|A_H40_L1024_d16|126.1|98.6|98.6|1.279|1.000|115.2|92.6|92.6|1.244|1.000|
|A_H40_L1024_d2|127.0|82.2|82.2|1.545|1.000|119.0|77.0|77.5|1.535|0.994|
|A_H40_L1024_d4|100.6|81.5|81.9|1.228|0.995|94.4|76.2|76.1|1.240|1.001|
|A_H40_L1024_d8|112.9|82.2|81.8|1.379|1.004|104.8|77.5|77.9|1.345|0.995|

|A_H40_L16384_d0|775.2|609.2|609.6|1.272|0.999|729.8|564.5|564.2|1.294|1.001|

|A_H40_L16384_d1|1232.8|609.8|609.3|2.023|1.001|1133.1|564.9|565.3|2.005|0.999|

|A_H40_L16384_d15|695.3|637.9|638.2|1.090|1.000|636.2|590.5|590.7|1.077|1.000|

|A_H40_L16384_d4|1223.4|615.0|614.4|1.991|1.001|1135.7|575.5|575.1|1.975|1.001|

|A_H40_L16384_d8|672.1|622.0|621.7|1.081|1.000|607.0|576.0|576.0|1.054|1.000|

|A_H40_L2048_d1|182.5|156.7|156.2|1.168|1.003|172.4|147.1|147.0|1.172|1.001|

|A_H40_L2048_d16|196.9|157.9|157.8|1.247|1.001|182.0|147.6|147.8|1.232|0.999|

|A_H40_L2048_d2|204.3|156.7|156.5|1.305|1.001|188.8|147.6|147.7|1.278|1.000|

|A_H40_L2048_d4|174.1|156.5|156.3|1.114|1.001|172.4|147.7|147.8|1.166|0.999|

|A_H40_L2048_d8|187.7|157.2|156.8|1.197|1.002|172.6|147.7|147.9|1.167|0.999|

|A_H40_L32768_d0|1611.4|1000.8|997.9|1.615|1.003|1405.3|857.5|857.1|1.640|1.000|

|A_H40_L32768_d1|1656.3|1001.1|1001.1|1.654|1.000|1439.6|856.7|856.6|1.681|1.000|

|A_H40_L32768_d15|1741.5|1022.1|1022.2|1.704|1.000|1515.5|889.6|887.4|1.708|1.002|

|A_H40_L32768_d4|1659.7|998.6|997.9|1.663|1.001|1464.5|858.5|859.2|1.704|0.999|

|A_H40_L32768_d8|1686.1|1010.8|1010.0|1.669|1.001|1466.5|868.3|868.7|1.688|1.000|

|A_H40_L4096_d1|336.0|308.2|308.0|1.091|1.001|310.0|288.7|288.5|1.075|1.001|

|A_H40_L4096_d16|343.6|322.8|322.2|1.066|1.002|314.6|295.4|295.5|1.065|1.000|

|A_H40_L4096_d2|359.4|308.1|307.8|1.168|1.001|326.1|288.1|288.5|1.130|0.999|

|A_H40_L4096_d4|315.5|308.1|307.7|1.025|1.001|306.1|288.4|288.5|1.061|1.000|

|A_H40_L4096_d8|333.2|308.2|308.0|1.082|1.000|305.9|288.3|288.6|1.060|0.999|

|A_H40_L65536_d0|3330.4|1747.3|1743.8|1.910|1.002|2764.2|1452.1|1452.5|1.903|1.000|

|A_H40_L65536_d1|3380.9|1749.2|1735.4|1.948|1.008|2802.4|1453.9|1452.2|1.930|1.001|

|A_H40_L65536_d15|3472.1|1759.2|1762.7|1.970|0.998|2878.5|1479.4|1479.1|1.946|1.000|

|A_H40_L65536_d4|3400.4|1737.9|1738.1|1.956|1.000|2826.8|1461.5|1461.7|1.934|1.000|

|A_H40_L65536_d8|3418.6|1755.5|1746.1|1.958|1.005|2830.1|1464.5|1464.3|1.933|1.000|

|A_H40_L8192_d0|413.0|414.9|415.1|0.995|1.000|389.1|397.7|397.8|0.978|1.000|

|A_H40_L8192_d1|630.3|415.4|414.7|1.520|1.002|578.1|399.4|399.0|1.449|1.001|

|A_H40_L8192_d15|598.9|442.3|442.1|1.355|1.000|552.7|412.4|413.0|1.338|0.999|

|A_H40_L8192_d4|613.9|425.0|424.6|1.446|1.001|572.2|409.6|409.6|1.397|1.000|

|A_H40_L8192_d8|589.8|427.5|427.6|1.380|1.000|545.8|407.7|407.2|1.340|1.001|
|A_H80_L1024_d1|104.5|82.6|82.2|1.271|1.005|98.1|78.3|78.5|1.251|0.998|

|A_H80_L1024_d16|164.6|112.1|111.2|1.481|1.009|153.8|104.6|105.3|1.460|0.994|
|A_H80_L1024_d2|105.0|83.6|83.6|1.256|1.000|98.5|82.0|82.1|1.199|0.999|
|A_H80_L1024_d4|115.7|84.0|84.0|1.378|1.000|108.6|79.5|79.2|1.371|1.003|
|A_H80_L1024_d8|125.4|83.8|83.6|1.501|1.002|118.4|79.7|79.8|1.483|0.998|

|A_H80_L16384_d0|1281.1|954.1|951.8|1.346|1.002|1145.0|852.6|852.5|1.343|1.000|

|A_H80_L16384_d1|1305.3|958.2|952.7|1.370|1.006|1161.5|856.3|856.7|1.356|1.000|

|A_H80_L16384_d15|1319.3|1025.6|1016.1|1.298|1.009|1152.8|907.6|907.4|1.270|1.000|

|A_H80_L16384_d4|1265.9|968.6|966.1|1.310|1.003|1118.0|870.5|870.5|1.284|1.000|

|A_H80_L16384_d8|1290.9|986.8|980.8|1.316|1.006|1129.8|878.4|878.4|1.286|1.000|

|A_H80_L2048_d1|185.6|154.8|155.3|1.195|0.997|173.4|146.1|146.8|1.181|0.995|

|A_H80_L2048_d16|220.4|155.4|154.8|1.424|1.004|210.5|147.2|147.1|1.432|1.001|

|A_H80_L2048_d2|177.4|157.2|157.8|1.125|0.997|166.1|148.5|148.8|1.116|0.998|

|A_H80_L2048_d4|189.4|155.0|155.0|1.222|1.000|174.5|145.8|145.7|1.198|1.000|

|A_H80_L2048_d8|200.4|155.4|155.3|1.290|1.000|185.2|146.4|146.1|1.268|1.002|

|A_H80_L32768_d0|2658.8|1667.7|1634.6|1.627|1.020|2232.3|1432.1|1432.1|1.559|1.000|

|A_H80_L32768_d1|2688.9|1675.1|1635.5|1.644|1.024|2260.7|1435.1|1435.3|1.575|1.000|

|A_H80_L32768_d15|2705.0|1736.2|1693.9|1.597|1.025|2214.6|1484.5|1484.4|1.492|1.000|

|A_H80_L32768_d4|2647.9|1694.5|1658.5|1.597|1.022|2181.9|1443.2|1443.6|1.511|1.000|

|A_H80_L32768_d8|2665.3|1698.9|1663.2|1.603|1.022|2199.4|1457.2|1457.6|1.509|1.000|

|A_H80_L4096_d0|339.5|301.4|301.2|1.127|1.001|314.7|282.5|282.3|1.115|1.000|

|A_H80_L4096_d1|354.7|301.7|301.2|1.178|1.002|329.7|282.9|283.1|1.165|0.999|

|A_H80_L4096_d16|367.0|332.8|331.9|1.106|1.003|342.3|306.4|306.8|1.116|0.999|

|A_H80_L4096_d2|320.3|301.6|301.2|1.063|1.001|301.3|283.1|283.0|1.065|1.000|

|A_H80_L4096_d4|335.7|302.1|301.4|1.114|1.002|311.8|283.3|283.4|1.100|1.000|

|A_H80_L4096_d8|347.1|301.9|301.7|1.150|1.001|320.1|283.5|283.4|1.129|1.000|

|A_H80_L65536_d0|5447.9|3175.7|3129.4|1.741|1.015|4419.9|2588.8|2587.6|1.708|1.000|

|A_H80_L65536_d1|5541.1|3163.6|3083.5|1.797|1.026|4438.6|2595.2|2597.3|1.709|0.999|

|A_H80_L65536_d15|5446.5|3235.8|3114.9|1.749|1.039|4345.3|2642.5|2640.2|1.646|1.001|

|A_H80_L65536_d4|5413.0|3144.4|3080.8|1.757|1.021|4299.1|2609.2|2607.9|1.648|1.001|

|A_H80_L65536_d8|5394.8|3169.7|3123.2|1.727|1.015|4327.9|2611.8|2612.5|1.657|1.000|

|A_H80_L8192_d0|637.3|602.0|602.6|1.058|0.999|591.4|561.2|561.4|1.054|1.000|

|A_H80_L8192_d1|651.3|604.3|604.6|1.077|1.000|605.0|558.7|559.0|1.082|0.999|

|A_H80_L8192_d15|678.0|656.6|656.2|1.033|1.001|616.7|612.9|612.9|1.006|1.000|

|A_H80_L8192_d4|640.3|613.7|613.6|1.043|1.000|581.4|572.5|572.4|1.016|1.000|

|A_H80_L8192_d8|659.2|630.9|631.2|1.044|0.999|599.4|587.4|588.3|1.019|0.998|
|B_H10|719.7|647.7|645.5|1.115|1.004|642.1|591.2|591.0|1.086|1.000|
|B_H20|1454.2|1017.0|1012.7|1.436|1.004|1266.9|913.6|913.3|1.387|1.000|

|B_H40|3325.1|1751.8|1745.8|1.905|1.003|2764.5|1448.8|1449.8|1.907|0.999|

|B_H80|5385.6|3202.2|3160.1|1.704|1.013|4418.5|2587.8|2589.4|1.706|0.999|
|C_H10|725.8|656.2|618.9|1.173|1.060|671.6|594.1|575.9|1.166|1.032|
|C_H20|1742.5|1016.4|968.2|1.800|1.050|1545.1|917.8|868.5|1.779|1.057|

|C_H40|2932.1|1896.4|1628.9|1.800|1.164|2506.8|1664.5|1426.0|1.758|1.167|

|C_H80|3201.1|3480.4|3186.8|1.005|1.092|2612.2|2822.6|2557.1|1.022|1.104|


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **New Features**
  - Added sequence-slot planning for eligible multi-sequence batches.
  - Added multi-item ZX scheduling and routing for supported calls.
- Expanded ZX probing to cover multiple windows and heads, with launch
behavior adjusted to the selected plan.
- **Bug Fixes**
- Improved handling of mixed fast and slow probe results across heads
and windows.
- **Tests**
- Added coverage for sequence-slot plans, multi-item routing, probe
bounds, and package contents.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [dcd476e](https://github.com/flashinfer-ai/flashinfer/commit/dcd476e13c7938c0d2ab6176b2791a8ba6a07383)

- **作者**: Jiahan Chang (Cyrus)
- **时间**: 2026-12-07T20:46:56Z
- **提交信息**: feat(comm): support hidden_size=8192 and per-expert FP32 norm scale in tp_moe_finalize_rmsnorm (#10474)

<!-- .github/pull_request_template.md -->

## 📌 Description

Generalizes `flashinfer.comm.tp_moe_finalize_rmsnorm` to support
configurable workspace hidden sizes (including `hidden_size=8192`) and
per-expert FP32 RMSNorm scales (`norm_weight[num_local_experts, H]`
indexed by `topk_ids[T, 8]`), addressing the two required items in
#10468 (leaving the optional shared-expert reduction for a follow-up).

### Summary of Changes

1. **Configurable `hidden_size` workspace & specialization**
(`flashinfer/comm/tp_moe_finalize_rmsnorm.py`):
- Adds keyword-only `hidden_size: int = 4096` to
`init_tp_moe_finalize_rmsnorm` (multiples of 256 in `[2048, 8192]`),
validated collectively across all TP ranks (including invalid-width
detection in the same `all_reduce(MAX)`) so no rank is stranded in the
collective on mismatch or invalid width.
- Parameterizes Lamport buffers, local scratch, addressing (`a_off`,
`b_off`, output stores), `inv_h = 1 / h_dim`, `nthr`, contract checks,
and `_program_key` by `_WS.h_dim`.
- Tightens `token1` residency group checks in `_build` to the reachable
cluster ceiling `min(tiles * ws, (nsm // split) // ws * ws)` with a
`split // 2` retry before falling back to staged `token`, and scales
`_token_crossover` / `_single_xpar` for `hidden_size > 4096` while
keeping the `hidden_size=4096` schedule identical to `main`.

2. **Per-expert FP32 RMSNorm scale**
(`flashinfer/comm/tp_moe_finalize_rmsnorm.py`,
`flashinfer/trace/templates/comm.py`, `docs/api/comm.rst`):
- Adds optional `topk_ids: Optional[torch.Tensor] = None` (`int32[T,
8]`) to `supports_tp_moe_finalize_rmsnorm`, `tp_moe_finalize_rmsnorm`,
and the registered custom/fake ops.
- Preserves the existing 1-D BF16 `norm_weight[H]` (`topk_ids=None`)
contract and adds the 2-D FP32 `norm_weight[num_local_experts, H]`
(`topk_ids` required) contract.
- Loads per-expert FP32 scales per slot via `load_expert_scale` in
`finalize_tile` and `single_kernel` (epilogue-only when
`weight_before_norm=False` to avoid holding 8 FP32 scale vectors in
registers). Out-of-range `topk_ids` skip the table lookup and are masked
out from weighted accumulation (and write literal zero to scratch on `XP
> 1`), preventing NaN values in their physical rows from contaminating
the token output under either `weight_before_norm` mode; invalid
physical rows (`expanded_idx_to_permuted_idx`) contribute zero only on
the affected rank.
- Routes new contracts (`hidden_size != 4096` or 2-D FP32 `norm_weight`)
to the CuTe DSL backend under `backend="auto"`, while explicit
`backend="cake"` remains restricted to its existing `H=4096` shared BF16
contract.
- Adds `tp_moe_finalize_rmsnorm_per_expert_trace` and
`tp_moe_finalize_rmsnorm_trace_dispatch`, extending
`_tp_moe_finalize_rmsnorm_reference` with explicit masking for invalid
`topk_ids`.

3. **Tests** (`tests/comm/test_tp_moe_finalize_rmsnorm.py`):
- Adds end-to-end multi-GPU accuracy test
`test_tp_moe_finalize_rmsnorm_hidden8192_per_expert_fp32` covering
TP4/TP8 × `{auto, expert, token, token1}` × `weight_before_norm={False,
True}`, verifying `built == selected` (no silent fallback), decoupled
physical/logical indices, duplicate expert IDs, masked `topk_ids`
pointing at NaN-populated physical rows, single-rank invalid physical
rows, NaN-padded GEMM2 inputs, FP32 scale precision, single-BF16
rounding semantics, and CUDA Graph replay with mutated `topk_ids`.

### Validation & B200 Performance Results

Tested on 8x NVIDIA B200 (SM100, 148 SMs, PyTorch 2.14.0+cu130,
`nvidia-cutlass-dsl 4.8.0`):

- **Correctness**:
- `tests/comm/test_tp_moe_finalize_rmsnorm.py`: all 16
`test_tp_moe_finalize_rmsnorm_hidden8192_per_expert_fp32` cases pass,
plus `H=4096` regressions (`paths[auto]` TP4/TP8,
`eager_and_cudagraph[2,4,8]`, `allocation_failure`, `cake_backend`
TP4/TP8).
- `tests/comm/test_cake_tp_moe_finalize_rmsnorm_api.py` &
`tests/trace/test_template_registry.py` pass.
- **Latency (`H=8192`, per-expert FP32, `weight_before_norm=False`, CUDA
Graph steady-state GPU time, warm cache, zero fallbacks)**:
- **TP4**: `T=1` 9.3 us (`expert`), `T=8` 10.7 us (`token1`), `T=16`
12.3 us, `T=32` 17.1 us, `T=33` 18.2 us, `T=64` 23.5 us, `T=65` 23.5 us,
`T=128` 36.4 us, `T=144` 39.4 us, `T=256` 80.4 us (`token`), `T=1024`
322.1 us.
- **TP8**: `T=1` 9.8 us (`expert`), `T=4` 11.5 us (`token1`), `T=8` 11.9
us, `T=32` 17.1 us, `T=64` 24.2 us, `T=65` 24.3 us, `T=128` 37.7 us,
`T=144` 40.5 us, `T=256` 92.5 us (`token`), `T=1024` 371.9 us.
- **`H=4096` A/B regression check (`main` vs this branch, shared BF16,
`backend="cute"`, TP4 & TP8, `T=1..1024`)**: identical dispatch configs
across all token counts and within ±1.5% measurement noise.

*Disclosure: Implemented and validated with AI assistance.*

## 🔍 Related Issues

Addresses #10468 (core items 1 & 2; optional shared-expert reduction
deferred to a follow-up).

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
reviewers may adjust): `tests/comm/test_tp_moe_finalize_rmsnorm.py
tests/comm/test_cake_tp_moe_finalize_rmsnorm_api.py
tests/trace/test_fi_trace.py tests/trace/test_template_registry.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 / SM107 (multi-GPU TP2/TP4/TP8 with
NVLink multicast)
- CUDA Toolkit: 12.9+ / cu13
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl`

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

- `hidden_size` defaults to `4096` and leaves all existing `H=4096`
shared-BF16 behavior and schedules unchanged.
- Please let us know if you would also like B300 (SM103) latency numbers
added before moving out of draft.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* TP MoE Finalize + RMSNorm now supports configurable hidden sizes,
including 4096 and 8192.
* Normalization can use a shared BF16 scale or per-expert FP32 scales
selected by expert IDs.
* Invalid expert IDs are safely excluded from per-expert scale
application and output contributions.
* **Documentation**
* Updated the API documentation to describe configurable hidden sizes
and both normalization scale options.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [8b48bee](https://github.com/flashinfer-ai/flashinfer/commit/8b48bee9f288ecd307006015a5ebbdead38f84e9)

- **作者**: nv-yunzheq
- **时间**: 2026-12-07T19:06:47Z
- **提交信息**: perf(fused_moe): Add SM103 BF16 MoE decode backend (#9615)

<!-- .github/pull_request_template.md -->

## 📌 Description

Fused CUDA kernels for BF16 MoE decode on SM103 (GB300) for one served
geometry: the MTP (NextN) draft layer of GLM-5.2 under SGLang EAGLE,
TP8. The geometry is:

* 256 local experts;
* DeepSeekV3 top-8 routing with one expert group, from fp32 logits and
an fp32 bias;
* hidden 6144, intermediate 256, SwiGLU;
* bf16 weights in the shuffled BlockMajorK layout, `do_finalize=True`.

The kernels serve the decode token counts 1, 2, 6 and 10, taken from the
package-data allowlist
`flashinfer/fused_moe/backends/bf16_decode_sm103/workloads.json`.

1.2x - 1.9x kernel level performance improve kernel level. ~1% E2E
improvement on GLM-5.2-NVFP4 on 2 GB300 trays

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
* Added a specialized BF16 MoE decode backend for supported workloads on
SM103 GPUs, with optimized paths for token counts of 1, 2, 6, and 10.
* Integrated specialized kernels into MoE backend selection, with
fallback to other available backends when a workload is unsupported or
the specialized path is unavailable.
* Added `SpecializedMoEConfig` as a public configuration option and
included specialized kernels in AOT generation.
* Added an option for eligible backends to be preferred outside
autotuning.
* **Documentation**
* Documented backend selection, fallback behavior, CUDA Graph
requirements, diagnostics, and how to disable the specialized backend.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [178ed65](https://github.com/flashinfer-ai/flashinfer/commit/178ed65e2e2f64cddb302ad71191d045cd46156b)

- **作者**: nv-yunzheq
- **时间**: 2026-12-07T18:54:13Z
- **提交信息**:  perf(fused_moe): Add SM103 FP8 block-scale MoE prefill (#9616)

<!-- .github/pull_request_template.md -->

## 📌 Description

A CuTe DSL FP8 block-scale MoE prefill pipeline for SM103 (B300 / GB300)
for one served configuration: the prefill of Qwen3.5-397B-A17B-FP8
without expert parallelism. It is the kernel
fp8_block_prefill_sm103_qwen35 of a new unified-MoE-API backend,
specialized (SpecializedMoEConfig).

The kernel is 1.1x - 1.78x faster on targeted problem size
E2E impact on TTFT −27.9%, output throughput +2.6% on
Qwen3.5-397B-A17B-FP8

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
* Added a specialized MoE backend that selects compatible kernels and
falls back to other candidates when a call is not supported.
* Added an optimized FP8 MoE prefill path for supported Qwen3.5
workloads on SM103 GPUs, with eager preparation and CUDA Graph support
for previously admitted workloads.
* Added backend configuration, runtime diagnostics, and an environment
variable to disable the specialized backend.
* Added specialized backend support to ahead-of-time module generation.
* **Documentation**
* Documented backend selection, configuration, preparation, CUDA Graph
behavior, diagnostics, and the disable option.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [b35a78f](https://github.com/flashinfer-ai/flashinfer/commit/b35a78f2b8c2200651c86c20a51f921a7b5bc919)

- **作者**: helen ngo
- **时间**: 2026-12-07T18:37:47Z
- **提交信息**: Refit Nemotron MXFP8 weights without recapturing CUDA graphs (#10411)

Captured Nemotron MoE graphs hold pointers to packed MXFP8 weights and
scales. Add `refit_nemotron_mxfp8_weights` to repack a layer into those
same buffers so its existing graphs can replay with the new weights.

Callers must finish all reads before refit and order subsequent replays
after the update. Refit temporarily allocates one replacement packed
layer.

- [x] This PR is **experimental**. Tracking issue: #9004. Extends #9005.
- [x] Both Nano and Super regression tests passed on GB300 using the
changed Python modules over FlashInfer 0.7.7rc1. Each test packs in
inference mode, then refits both expert matrices and their scales from
outside inference mode. Replaying the original graph matches the
independently computed output within 1.5% relative L2 error.

```experimental-tests
tests/experimental/nemotron_mxfp8/test_gpu.py
```



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an experimental way to update packed Nemotron MXFP8 weights
while keeping existing packed buffers. Updates apply to all plans
sharing those weights.
* Pause readers during an update, and ensure subsequent launches and
graph replays run after it on the current stream. Replacement weights
must match the originals’ device and shape.
* **Documentation**
* Added usage guidance for updating weights and coordinating updates
with active inference.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Helen Ngo <helenn@nvidia.com>

### [1bcab87](https://github.com/flashinfer-ai/flashinfer/commit/1bcab8726b093242379bec5a8edb0cd03d9c4042)

- **作者**: eigen
- **时间**: 2026-12-07T15:24:48Z
- **提交信息**: feat(cake_kda): route unbounded-gate and FP32-pool KDA prefill to the prepared launch (#10457)

The Cake KDA prefill (`recurrent_kda` with `backend="cake"`, or `"auto"`
when it picks Cake) takes BF16 Q/K/V/G and beta with head dimension 128.
Its 8 variants combine bounded (`lower_bound`) or unbounded softplus
(`lower_bound=None`) gates, BF16 or FP32 state pools, and fixed or
packed variable-length (`cu_seqlens`) layouts. This PR sends 6 of them
to the prepared Cake launch (`prepare_bf16_kda_prefill`) where it is
faster. Unbounded-gate calls with an FP32 state pool, which FlashInfer
main refuses, now run in both layouts on CC 10.0 and 10.3.
Unbounded-gate calls with a BF16 state use the prepared launch in both
layouts on CC 10.3, unless the affine split route already takes them.
With an explicit `prefill_workspace`, this applies from 1024 tokens with
at most 32 tasks (sequences x heads), or 2048 tokens with at most 64.
Eager calls without one qualify from 3072 tokens with at most 32 tasks.
Bounded-gate calls (`lower_bound` from -5 to 0) with an FP32 state pool
use the prepared launch on CC 10.3 with an explicit `prefill_workspace`.
They qualify from 512 tokens, with at most 64 tasks in the packed layout
and fewer than 64 in the fixed layout. The baseline is FlashInfer main's
Cake routes ("main Cake" in the tables). Under CUDA-graph replay with an
explicit `prefill_workspace`, the 57 timed rows that change route are
1.06x to 3.42x faster. The 21 rows that keep main's route read 0.996x to
1.001x. For the bounded gate with an FP32 state pool, one packed
8192-token sequence is 2.03x to 2.56x faster at 1 to 8 heads. In the
fixed layout, the same sequence is 1.06x to 1.65x faster at 1 to 48
heads. For the unbounded gate with a BF16 state, one packed 8192-token
sequence is 2.10x to 2.13x faster at 1 to 48 heads other than 12. It
takes 316.5 to 322.1 us instead of 672.2 to 677.2 us; at 12 heads, 197.6
vs 674.9 us (3.42x). For the unbounded gate with an FP32 state pool,
this PR serves one 8192-token sequence in 184.0 to 604.4 us. Against
FlashInfer's cuDNN KDA backend on the same FP32 state (bounded gate
only), this PR is faster from 32 heads at 8192 tokens. It takes 266.5 vs
300.4 us at 32 heads and 284.2 vs 388.5 us at 48 heads. cuDNN stays
faster at 1 to 24 heads: 111.0 to 227.1 us vs 125.0 to 293.8 us for this
PR. It also wins on one 2048-token sequence at 8 heads (69.9 vs 71.6 us)
and one 3072-token sequence at 16 heads (91.8 vs 115.7 us). Eager
20-layer forward steps use the stream's default workspace, and sequence
lengths change every step. With the unbounded gate and a BF16 state, one
4096-token sequence at 16 heads takes 4.60 ms per step instead of 6.90
ms (1.50x). One 8192-token sequence at 32 heads takes 7.44 ms instead of
13.64 ms (1.83x).

Bounded-gate BF16-state calls and calls with state checkpoints keep
their existing Cake routes; the Cake KDA prefill family ships on sm_100a
(B200/GB200) and sm_103a (B300/GB300).

Measured on NVIDIA GB300 (sm_103a) with CUDA 13.5; times are medians,
and graph replays of both sides alternate on the same GPU with cold L2.

### Bounded gate (lower_bound=-5), FP32 state pool, explicit
prefill_workspace

| Sequences x tokens | Layout | Heads | main Cake (us) | this PR (us) |
Speedup | cuDNN (us) |
|---|---|---:|---:|---:|---:|---:|
| 1 x 8192 | fixed | 1 | 206.2 | 126.9 | 1.62x | 111.0 |
| 1 x 8192 | fixed | 2 | 205.8 | 125.0 | 1.65x | 112.7 |
| 1 x 8192 | fixed | 4 | 208.3 | 131.4 | 1.59x | 113.2 |
| 1 x 8192 | fixed | 8 | 208.5 | 151.6 | 1.38x | 116.6 |
| 1 x 8192 | fixed | 12 | 270.6 | 175.4 | 1.54x | 140.1 |
| 1 x 8192 | fixed | 16 | 285.7 | 207.7 | 1.38x | 164.6 |
| 1 x 8192 | fixed | 24 | 310.2 | 293.8 | 1.06x | 227.1 |
| 1 x 8192 | fixed | 32 | 329.5 | 266.5 | 1.24x | 300.4 |
| 1 x 8192 | fixed | 48 | 406.3 | 284.2 | 1.43x | 388.5 |
| 1 x 8192 | fixed | 64 | 326.9 | 326.8 | 1.00x | 371.6 |
| 1 x 8192 | fixed | 96 | 350.7 | 350.6 | 1.00x | 455.2 |
| 1 x 8192 | packed | 1 | 321.3 | 125.8 | 2.55x | 111.8 |
| 1 x 8192 | packed | 2 | 320.3 | 125.0 | 2.56x | 112.7 |
| 1 x 8192 | packed | 4 | 320.7 | 131.3 | 2.44x | 113.2 |
| 1 x 8192 | packed | 8 | 308.3 | 151.9 | 2.03x | 116.5 |
| 1 x 8192 | packed | 12 | 270.3 | 175.7 | 1.54x | 140.2 |
| 1 x 8192 | packed | 16 | 284.7 | 207.6 | 1.37x | 164.4 |
| 1 x 8192 | packed | 24 | 310.6 | 293.5 | 1.06x | 226.9 |
| 1 x 8192 | packed | 32 | 330.0 | 266.6 | 1.24x | 300.9 |
| 1 x 8192 | packed | 48 | 406.3 | 284.1 | 1.43x | 388.0 |
| 1 x 8192 | packed | 64 | 406.3 | 328.0 | 1.24x | 371.5 |
| 1 x 8192 | packed | 96 | 407.0 | 407.0 | 1.00x | 454.4 |
| 4 x 2048 | packed | 4 | 113.8 | 77.2 | 1.48x | 84.3 |
| 4 x 2048 | packed | 16 | 110.3 | 89.6 | 1.23x | 109.4 |
| 4 x 2048 | packed | 32 | 110.9 | 110.9 | 1.00x | 127.3 |
| 16 x 512 | packed | 4 | 39.8 | 33.7 | 1.18x | 43.1 |
| 16 x 512 | packed | 16 | 72.2 | 72.2 | 1.00x | 78.4 |
| 16 x 512 | packed | 32 | 141.5 | 141.8 | 1.00x | 156.9 |
| 1 x 512 | packed | 8 | 35.4 | 28.7 | 1.23x | 41.6 |
| 1 x 512 | packed | 32 | 35.2 | 29.1 | 1.21x | 41.8 |
| 1 x 2048 | packed | 8 | 92.4 | 71.6 | 1.29x | 69.9 |
| 1 x 2048 | packed | 32 | 109.3 | 72.4 | 1.51x | 112.6 |
| 1 x 1024 | packed | 8 | 60.2 | 41.2 | 1.46x | 68.7 |
| 1 x 1024 | packed | 32 | 59.9 | 42.2 | 1.42x | 69.8 |
| 2 x 1024 | packed | 32 | 60.4 | 51.2 | 1.18x | 64.3 |
| 4 x 1024 | packed | 8 | 60.4 | 41.8 | 1.45x | 68.8 |
| 1 x 3072 | packed | 16 | 159.1 | 115.7 | 1.37x | 91.8 |
| 2 x 3072 | packed | 32 | 159.1 | 128.9 | 1.23x | 152.1 |
| 4 x 3072 | packed | 8 | 159.4 | 104.6 | 1.52x | 145.3 |

### Unbounded gate (lower_bound=None), BF16 state, explicit
prefill_workspace

| Sequences x tokens | Layout | Heads | main Cake (us) | this PR (us) |
Speedup |
|---|---|---:|---:|---:|---:|
| 1 x 8192 | fixed | 1 | 297.7 | 298.8 | 1.00x |
| 1 x 8192 | fixed | 2 | 299.3 | 299.3 | 1.00x |
| 1 x 8192 | fixed | 4 | 302.2 | 302.4 | 1.00x |
| 1 x 8192 | fixed | 8 | 307.4 | 307.4 | 1.00x |
| 1 x 8192 | fixed | 12 | 324.5 | 324.0 | 1.00x |
| 1 x 8192 | fixed | 16 | 330.6 | 330.5 | 1.00x |
| 1 x 8192 | fixed | 24 | 676.4 | 321.9 | 2.10x |
| 1 x 8192 | fixed | 32 | 677.0 | 320.9 | 2.11x |
| 1 x 8192 | fixed | 48 | 677.1 | 322.2 | 2.10x |
| 1 x 8192 | fixed | 64 | 678.1 | 568.1 | 1.19x |
| 1 x 8192 | fixed | 96 | 679.4 | 679.4 | 1.00x |
| 1 x 8192 | packed | 1 | 674.4 | 316.7 | 2.13x |
| 1 x 8192 | packed | 2 | 672.9 | 317.7 | 2.12x |
| 1 x 8192 | packed | 4 | 673.5 | 321.1 | 2.10x |
| 1 x 8192 | packed | 8 | 672.2 | 316.5 | 2.12x |
| 1 x 8192 | packed | 12 | 674.9 | 197.6 | 3.42x |
| 1 x 8192 | packed | 16 | 672.9 | 318.5 | 2.11x |
| 1 x 8192 | packed | 24 | 676.5 | 319.9 | 2.11x |
| 1 x 8192 | packed | 32 | 677.0 | 320.3 | 2.11x |
| 1 x 8192 | packed | 48 | 677.2 | 322.1 | 2.10x |
| 1 x 8192 | packed | 64 | 678.2 | 567.2 | 1.20x |
| 1 x 8192 | packed | 96 | 679.6 | 679.6 | 1.00x |
| 4 x 2048 | packed | 4 | 178.9 | 111.5 | 1.60x |
| 4 x 2048 | packed | 16 | 178.0 | 150.5 | 1.18x |
| 4 x 2048 | packed | 32 | 179.8 | 179.8 | 1.00x |
| 16 x 512 | packed | 4 | 56.0 | 56.1 | 1.00x |
| 16 x 512 | packed | 16 | 108.4 | 108.3 | 1.00x |
| 16 x 512 | packed | 32 | 214.4 | 214.4 | 1.00x |
| 1 x 512 | packed | 8 | 53.6 | 53.6 | 1.00x |
| 1 x 512 | packed | 32 | 53.9 | 54.0 | 1.00x |
| 1 x 2048 | packed | 8 | 176.7 | 104.4 | 1.69x |
| 1 x 2048 | packed | 32 | 177.5 | 107.1 | 1.66x |
| 1 x 1024 | packed | 8 | 94.8 | 70.2 | 1.35x |
| 1 x 1024 | packed | 32 | 95.0 | 71.9 | 1.32x |
| 2 x 1024 | packed | 32 | 95.3 | 95.2 | 1.00x |
| 4 x 1024 | packed | 8 | 95.0 | 72.6 | 1.31x |
| 1 x 3072 | packed | 16 | 259.8 | 140.2 | 1.85x |
| 2 x 3072 | packed | 32 | 261.7 | 235.4 | 1.11x |
| 4 x 3072 | packed | 8 | 260.9 | 143.5 | 1.82x |

### Unbounded gate (lower_bound=None), FP32 state pool (main Cake
refuses the call)

| Sequences x tokens | Layout | Heads | this PR (us) |
|---|---|---:|---:|
| 1 x 8192 | fixed | 1 | 305.8 |
| 1 x 8192 | fixed | 2 | 306.5 |
| 1 x 8192 | fixed | 4 | 309.4 |
| 1 x 8192 | fixed | 8 | 304.9 |
| 1 x 8192 | fixed | 12 | 184.0 |
| 1 x 8192 | fixed | 16 | 305.1 |
| 1 x 8192 | fixed | 24 | 305.5 |
| 1 x 8192 | fixed | 32 | 305.8 |
| 1 x 8192 | fixed | 48 | 305.6 |
| 1 x 8192 | fixed | 64 | 549.3 |
| 1 x 8192 | fixed | 96 | 604.4 |
| 1 x 8192 | packed | 1 | 304.6 |
| 1 x 8192 | packed | 2 | 304.9 |
| 1 x 8192 | packed | 4 | 307.5 |
| 1 x 8192 | packed | 8 | 306.2 |
| 1 x 8192 | packed | 12 | 184.4 |
| 1 x 8192 | packed | 16 | 306.4 |
| 1 x 8192 | packed | 24 | 304.4 |
| 1 x 8192 | packed | 32 | 306.4 |
| 1 x 8192 | packed | 48 | 306.2 |
| 1 x 8192 | packed | 64 | 549.4 |
| 1 x 8192 | packed | 96 | 604.3 |
| 4 x 2048 | packed | 4 | 96.8 |
| 4 x 2048 | packed | 16 | 133.5 |
| 4 x 2048 | packed | 32 | 162.4 |
| 16 x 512 | packed | 4 | 52.7 |
| 16 x 512 | packed | 16 | 97.4 |
| 16 x 512 | packed | 32 | 186.4 |
| 1 x 512 | packed | 8 | 48.3 |
| 1 x 512 | packed | 32 | 48.3 |
| 1 x 2048 | packed | 8 | 92.7 |
| 1 x 2048 | packed | 32 | 92.5 |
| 1 x 1024 | packed | 8 | 57.2 |
| 1 x 1024 | packed | 32 | 57.6 |
| 2 x 1024 | packed | 32 | 83.9 |
| 4 x 1024 | packed | 8 | 57.3 |
| 1 x 3072 | packed | 16 | 127.1 |
| 2 x 3072 | packed | 32 | 216.9 |
| 4 x 3072 | packed | 8 | 127.6 |

| Sequences x tokens | Gate, state | Heads | main Cake (ms) | this PR
(ms) | Speedup | main Cake + GEMM (ms) | this PR + GEMM (ms) | Speedup |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 x 2048 | unbounded, BF16 state | 16 | 3.56 | 3.57 | 1.00x | 8.43 |
8.41 | 1.00x |
| 1 x 3072 | unbounded, BF16 state | 16 | 5.21 | 5.19 | 1.00x | 10.05 |
10.03 | 1.00x |
| 1 x 4096 | unbounded, BF16 state | 16 | 6.90 | 4.60 | 1.50x | 11.72 |
9.39 | 1.25x |
| 1 x 8192 | unbounded, BF16 state | 32 | 13.64 | 7.44 | 1.83x | 18.43 |
12.28 | 1.50x |
| 2 x 4096 | unbounded, BF16 state | 8 | 7.18 | 4.70 | 1.53x | 11.98 |
9.49 | 1.26x |
| 4 x 3072 | unbounded, BF16 state | 8 | 5.65 | 4.41 | 1.28x | 10.45 |
8.86 | 1.18x |
| 4 x 4096 | unbounded, BF16 state | 16 | 7.33 | 7.32 | 1.00x | 12.12 |
12.15 | 1.00x |
| 1 x 4096 | unbounded, FP32 pool | 16 | refused | 4.19 | n/a | refused
| 8.95 | n/a |
| 4 x 2048 | unbounded, FP32 pool | 8 | refused | 3.60 | n/a | refused |
7.82 | n/a |
| 8 x 1024 | unbounded, FP32 pool | 4 | refused | 4.03 | n/a | refused |
7.33 | n/a |
| 1 x 8192 | bounded, FP32 pool | 16 | 5.95 | 5.96 | 1.00x | 10.73 |
10.77 | 1.00x |
| 2 x 4096 | bounded, FP32 pool | 4 | 4.03 | 4.02 | 1.00x | 8.52 | 8.52
| 1.00x |
| 4 x 2048 | bounded, FP32 pool | 8 | 3.17 | 3.19 | 1.00x | 7.57 | 7.58
| 1.00x |

GEMM: a 250.3 us BF16 GEMM before each layer.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Eligible stateful KDA prefill calls can use prepared launches,
including supported FP32 and BF16 state scenarios.
* Prepared launches can skip affine-split dispatch and use sequential
routing.

* **Bug Fixes**
* Improved handling of beta alignment and prepared-launch input
references.
* Corrected cache matching for reordered views and released tensors
retained by cached launches.

* **Documentation**
* Expanded guidance on prefill eligibility, workspace caching, graph
behavior, state handling, and supported conditions.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [6414571](https://github.com/flashinfer-ai/flashinfer/commit/6414571fbea7c75c2b02b8c8a6edc3357b426bd6)

- **作者**: roigarnettNvidia
- **时间**: 2026-12-07T15:23:54Z
- **提交信息**: feat(sdsa): core_attention_nvfp4 with Cake kernels for nemotron-shortcut (#10448)

## 📌 Description

Add `flashinfer.sdsa.core_attention_nvfp4`, the core attention of SDSA
(Simplified DSA) over an NVFP4 KV cache: each query row attends to its
own Top-K keys, read straight from the NVFP4 pages and computed in FP8.
One call takes decode rows (1 + MTP drafts per request) and prefill
chunks. It runs new Cake kernels tuned for nemotron-shortcut on SM100
and SM103, and the existing FlashInfer path (trtllm-gen) for every call
they do not serve.

**Today's path** (what the function composes for calls the Cake kernels
do not serve): `compact_nvfp4_kv_cache` converts each request's selected
keys to FP8 once, then `trtllm_batch_decode_with_kv_cache(...,
sparse_top_k=2048)` runs each row over its keys. Callers build the
conversion buffers and K/V lists themselves; the new function does it
from one workspace.

**Geometry of the Cake kernels.**
- FP8 E4M3 query of 32 heads, head dimension 256, BF16 output. Calls
with other head counts (tensor parallelism) run on trtllm-gen.
- One NVFP4 KV head in 64-token pages, `[pages, 2, 64, 144]` uint8: per
page the K side then the V side, each 64 tokens of E2M1 values (two per
byte) then their E4M3 block scales (one per 16 values; V scales in
TRT-LLM's four-token swizzle). This is vLLM's NVFP4 cache layout.
- Top-K 2048: `positions[rows, 2048]` int32 key positions within the
request, -1 padded; `block_table[batch, max_pages]`; the same rows per
request.
- Compute capability 10.0 (`sm_100a`) and 10.3 (`sm_103a`), CUDA 13.4 or
newer. Every other device, toolkit or shape runs on trtllm-gen.

**Arithmetic.** The cake kernels compute what the trtllm-gen path
computes, so the two paths differ only by summation order:
- K and V: `RN_satfinite_E4M3(e × sf / 6)` per value (`e` the E2M1
value, `sf` its block scale), the same bytes as
`compact_nvfp4_kv_cache`. Per block of 16 values the kernels build the
E4M3 bytes of the 8 magnitudes once, then select each value's byte with
`prmt` and XOR in its sign. The 6 goes back into the scales: scores ×
`bmm1_scale · 6`, output × `bmm2_scale · 6`.
- Softmax online in FP32; P for the PV MMA is `RN_E4M3(448 p)` with `p ≤
1` against the exact running max; the row sum is over the unrounded `p`.

**Kernels.** Generated with Kernel Factory, one campaign per GPU and
regime, then integrated and cleaned up by hand. They ship as CUDA source
in `csrc/cake_sdsa_nvfp4/`, one JIT module per target, registered for
AOT; no cubins.

| Kernel | `sm_100a` (GB200) | `sm_103a` (GB300) | Design |
|---|---|---|---|
| `mtp0` | yes | yes | each row on its own; its keys split over a
cluster or CTAs, then merged |
| `small` | yes | — | each row on its own CTA, FP8 tensor-core tiles,
split-K |
| `large` | yes | yes | 4 rows of a request per CTA over the union of
their keys |
| `prefill` | — | yes | the keys of each request converted to FP8 once
per call into the workspace, then per group of 4 rows attention over
their key union |

Some kernels use `mul.e4m3x4.e2m1x4.e4m3x4` (for the sign and the byte
layout), which needs the CUDA 13.4 assembler. Older toolkits do not
build the module (a compile-time error in `common.cuh`); the function
then logs once and runs those calls on trtllm-gen.

**Routing** (`flashinfer.cake_sdsa_nvfp4.select_kernel`, tables in
`ROUTING[target]`), for 32-head calls. Decode calls (up to 8 rows per
request) are routed by the call's query rows R = rows per request ×
requests: each kernel sizes its grid from R, so the fastest kernel
changes where its grid stops filling the GPU in whole waves. Prefill
chunks (more than 8 rows per request) take one choice per target, set
for long chunks, where prefill time goes.

| Call | `sm_100a` | `sm_103a` |
|---|---|---|
| Decode, 1-2 rows per request | `mtp0`; `small` at R = 16, 32-37,
65-159; `large` from R = 160 | `mtp0` |
| Decode, 3-8 rows per request | as above | `mtp0`; `large` from R = 80
|
| Prefill chunk | trtllm-gen | `prefill` |

- **How the tiers were set.** Every kernel and trtllm-gen were timed on
every shape: decode at 1-256 requests with 1, 2, 4 or 8 rows each, after
8K or 128K tokens; prefill chunks of 16-16K rows after 0, 32K or 128K
cached tokens; then finer steps around each change of decode choice. The
key overlap between a request's rows (0 to 1) and the cached length are
unknown at dispatch: they come from the indexer's selections, on the
device. So each tier takes the choice with the smallest worst-case
slowdown against the fastest, over overlap and cached length. Over the
grid the routed decode choice is within 1.004-1.03× of the fastest per
shape on geomean.
- **Prefill choice.** The cake kernels gain from overlap (a request's
rows sharing keys) and trtllm-gen does not: with independent selections
trtllm-gen is faster on long chunks, with nested ones slower. On chunks
of 512 rows or more, GB300's `prefill` kernel has the better worst case
(1.43-1.73x off the fastest against trtllm-gen's 1.92-2.24x); on GB200
trtllm-gen is the fastest there. Short chunks (up to a few hundred rows)
would be faster on the decode kernels but cost little in total; they
take the same choice.

**Workspace.** One caller-owned uint8 `workspace_buffer`
(`DEFAULT_WORKSPACE_BYTES` = 1 GiB recommended, `MIN_WORKSPACE_BYTES` =
192 MiB), zero-filled before first use. Its first 16 MiB hold
trtllm-gen's multi-CTA counters and the compaction bitmap, which must
stay zero; both paths leave them zero. The rest is the kernels' scratch:
split-K partials and the GB300 `prefill` kernel's FP8 keys (at least one
request of 256K tokens per pass, 134 MB; with a larger workspace it
converts several requests per pass). On the Cake kernels a call
allocates nothing and launches only kernels, so it can be captured in a
CUDA graph. Calls larger than the workspace run in several launches.

**Files.**
- New: `csrc/cake_sdsa_nvfp4/` (`common.cuh`, `binding.cuh`; `sm100/`
and `sm103/`, each a `binding.cu` and one folder per kernel with its
entry point and kernel sources; Kernel Factory's generated sources are
under `cake_generated/`, excluded from formatting like other generated
Cake kernels); `flashinfer/cake_sdsa_nvfp4.py` (routing, module
loading); `flashinfer/jit/cake_sdsa_nvfp4.py` (JIT specs);
`flashinfer/sdsa/core_attention.py` (the API and the trtllm-gen
composition).
- Changed: `flashinfer/sdsa/__init__.py` (export), `flashinfer/aot.py`
(registration, CUDA 13.4+), `docs/api/sparse.rst`,
`.pre-commit-config.yaml` (exclude the generated sources).
- Tests: `tests/sdsa/test_core_attention_nvfp4.py` (GPU),
`tests/cpu/attention/test_cake_sdsa_nvfp4_routing.py` (CPU).

**Compatibility.** Only additions: no existing API, backend or behavior
changes.

### Performance

The routed call against its own trtllm-gen path (the compaction plus
token-sparse attention above) on the same call, CUDA-graph replay,
median of 50 replays of 10 calls, µs. Random NVFP4 cache; 128K context
for decode, 32K cached tokens for prefill. The key overlap ω between a
request's rows is unknown at dispatch (it comes from the indexer's
selections), so each call is timed at three: ω = 0, independent
selections; ω = 1, all rows select the same keys (prefill: nested
selections). One-row decode has no overlap (—).

**GB300**: routed / trtllm-gen path, µs = speedup, at key overlap ω.

| Call | Routed to | ω = 0 | ω = 0.5 | ω = 1 |
|---|---|---:|---:|---:|
| decode, MTP 3, 1 request | `mtp0` | 7.9 / 21.9 = 2.78x | 7.8 / 21.9 =
2.81x | 7.8 / 21.7 = 2.79x |
| decode, MTP 3, 8 requests | `mtp0` | 14.9 / 33 = 2.21x | 14.9 / 29.5 =
1.98x | 15 / 28.2 = 1.88x |
| decode, MTP 3, 32 requests | `large` | 55.3 / 85.7 = 1.55x | 39.7 /
66.5 = 1.67x | 23.5 / 48.9 = 2.08x |
| decode, MTP 3, 64 requests | `large` | 95.3 / 161 = 1.69x | 66.7 /
119.7 = 1.79x | 35.2 / 85.7 = 2.44x |
| decode, MTP 3, 128 requests | `large` | 173.1 / 304.9 = 1.76x | 116.8
/ 223.6 = 1.91x | 57.1 / 154.6 = 2.71x |
| decode, MTP 3, 256 requests | `large` | 342.1 / 604.2 = 1.77x | 229.8
/ 438.9 = 1.91x | 110.9 / 306 = 2.76x |
| decode, 1 row, 32 requests | `mtp0` | — | 16.8 / 34.2 = 2.03x | — |
| decode, 1 row, 256 requests | `mtp0` | — | 67.9 / 171.3 = 2.52x | — |
| decode, MTP 3, 64 requests, 8 heads (TP4) | `trtllm-gen` | 159.4 /
159.3 = 1.00x | 117.1 / 117.2 = 1.00x | 80 / 80 = 1.00x |
| prefill, 1024-row chunk | `prefill` | 235 / 134.2 = 0.57x | 165.8 /
133.7 = 0.81x | 83.9 / 132.9 = 1.58x |
| prefill, 4096-row chunk | `prefill` | 815.1 / 476.7 = 0.58x | 539.8 /
477.3 = 0.88x | 272.7 / 476.6 = 1.75x |
| prefill, 16384-row chunk | `prefill` | 3092.4 / 1850.7 = 0.60x |
2007.3 / 1851 = 0.92x | 977 / 1848 = 1.89x |

**GB200**: routed / trtllm-gen path, µs = speedup, at key overlap ω.

| Call | Routed to | ω = 0 | ω = 0.5 | ω = 1 |
|---|---|---:|---:|---:|
| decode, MTP 3, 1 request | `mtp0` | 8.6 / 22.9 = 2.65x | 8.7 / 22.8 =
2.63x | 8.6 / 22.7 = 2.63x |
| decode, MTP 3, 8 requests | `small` | 15.7 / 34 = 2.16x | 15.7 / 30.5
= 1.94x | 15.7 / 28.8 = 1.83x |
| decode, MTP 3, 32 requests | `small` | 41.9 / 87.9 = 2.10x | 41.2 /
68.4 = 1.66x | 40.4 / 49.8 = 1.23x |
| decode, MTP 3, 64 requests | `large` | 76.6 / 164.3 = 2.14x | 75.6 /
122.4 = 1.62x | 75 / 88.2 = 1.18x |
| decode, MTP 3, 128 requests | `large` | 132.6 / 313 = 2.36x | 131.2 /
230.6 = 1.76x | 130.7 / 158.6 = 1.21x |
| decode, MTP 3, 256 requests | `large` | 273.8 / 616 = 2.25x | 265.9 /
454.4 = 1.71x | 263.1 / 314.8 = 1.20x |
| decode, 1 row, 32 requests | `small` | — | 16.8 / 35 = 2.08x | — |
| decode, 1 row, 256 requests | `large` | — | 77.1 / 175.6 = 2.28x | — |
| decode, MTP 3, 64 requests, 8 heads (TP4) | `trtllm-gen` | 162.8 /
162.8 = 1.00x | 120.2 / 120.1 = 1.00x | 82.1 / 82.1 = 1.00x |
| prefill, 1024-row chunk | `trtllm-gen` | 134.8 / 134.9 = 1.00x | 134.6
/ 134.3 = 1.00x | 133.8 / 133.7 = 1.00x |
| prefill, 4096-row chunk | `trtllm-gen` | 479.6 / 479.7 = 1.00x | 479.5
/ 479.6 = 1.00x | 479 / 479 = 1.00x |
| prefill, 16384-row chunk | `trtllm-gen` | 1858.8 / 1858.9 = 1.00x |
1858.7 / 1858.7 = 1.00x | 1855.9 / 1856.3 = 1.00x |

- **Decode, 32 heads:** 1.2-2.8x faster on both GPUs at every overlap.
On GB200 the gain shrinks as overlap grows (the trtllm-gen path converts
shared keys once; the `small` and `large` kernels there do not exploit
overlap); on GB300 `large` exploits it and the gain grows.
- **8 heads (TP4):** runs on the trtllm-gen path.
- **Prefill on GB300:** the trtllm-gen path converts the whole context
for a chunk this long, so its time does not depend on overlap. The
`prefill` kernel converts each group's key union, so it is 0.57-0.60x of
trtllm-gen with independent selections and 1.58-1.89x with nested ones;
it breaks even around ω 0.65-0.75. The routing keeps it for its better
worst case over overlap and cached length. On GB200, prefill chunks run
on trtllm-gen.

Against an NVFP4 Triton kernel with the same arithmetic (vLLM PR 71618),
routed decode is 1.43-1.48x faster on GB200 and 1.57-1.83x on GB300
(geomean per rows per request over 108 shapes each: 1-256 requests,
1/4/8 rows, 32 heads, 8K and 128K context, overlap 0/0.5/1), and faster
at every shape (1.30-1.70x on GB200, 1.11-4.09x on GB300).

### Accuracy

Both paths compute the same K/V bytes and the same P rounding, so they
differ by summation order only: 0.0001-0.03 relative RMS between them in
the benchmark above. Against an FP32 reference, on the test inputs
(query ~ N(0, 1), score scale 1/16), every kernel passes on every shape
tested with relative RMS error at most 0.05, worst (row, head) relative
error at most 0.15 and cosine at least 0.998, the same tolerances as
trtllm-gen's path. On 36 sampled decode shapes per GPU, with the query
as is and scaled up 8x (sharply peaked attention), the routed call's
error against FP32 is within 1.006x of trtllm-gen's.

## 🔍 Related Issues

None.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run on every changed file; they pass.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/sdsa/test_core_attention_nvfp4.py
tests/cpu/attention/test_cake_sdsa_nvfp4_routing.py`

Run on GB200 and GB300 with CUDA 13.5: every test passes. The GPU file
runs each kernel of the device's target against an FP32 reference on the
shapes it serves (decode rows with MTP, -1 padding and empty rows, long
contexts; prefill chunks for the GB300 `prefill` kernel), chosen to
reach every grid variant of each kernel; the routed call; the trtllm-gen
path at the minimum workspace (several groups and launches, a request's
last group shorter) and with a cache that is a view into a larger
allocation; 8- and 16-head calls (bit-identical to the trtllm-gen path);
the GB300 `prefill` kernel's passes, wide-table fallback and
dequantization (bit-exact against the trtllm-gen path's conversion over
all code and scale bytes); CUDA-graph capture and replay; and the
workspace contract. The CPU file checks the routing tables' structure
and lookup.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 and SM103 (the cake tests skip elsewhere; the
trtllm-gen tests need SM100/SM103 too).
- CUDA Toolkit: 13.4+ for the cake kernels (they skip on older
toolkits).
- Environment variables: none.
- Optional packages that must be installed for the tests to run rather
than skip: none.

## Reviewer Notes

- The kernel sources under `cake_generated/` are machine-generated and
kept as generated (formatting excluded). The hand-written parts are the
entry points (`*/main.cu`), the GB300 `prefill` kernel
(`sm103/prefill/union_tc05.cuh`, integrated from Kernel Factory
sources), `common.cuh`, `binding.cuh` and the Python.
- Kernels that no routing tier reaches are not shipped (`small` on
GB300, `prefill` on GB200).
- The GB300 `prefill` kernel falls back to the previous union kernel
(`sm103/prefill/cake_generated/`, no workspace) when a request's block
table is wider than the workspace holds.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added NVFP4 core attention for supported SM100 and SM103 GPUs,
producing BF16 output from NVFP4 key/value caches.
* Added automatic routing across optimized decode and prefill kernels,
with a fallback for other supported configurations.
* Added input and workspace validation, optional output allocation, and
support for calls with zero rows.
* **Documentation**
* Added guidance on NVFP4 core attention, supported hardware, CUDA
version requirements, and fallback behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Roi Garnett <rgarnett@nvidia.com>
Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [bfa5e05](https://github.com/flashinfer-ai/flashinfer/commit/bfa5e056a7f43a85f2757bb4e4c6659070fa0a49)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-07T10:17:16Z
- **提交信息**: refactor(batch_invariant): GDN class gdn.bf16.c64 decode step as a CuTe-DSL kernel (#10357)

<!-- .github/pull_request_template.md -->

## 📌 Description

The decode step of the batch-invariant GDN class `gdn.bf16.c64`
(`chunk_gated_delta_rule(..., batch_invariant=True)`) moves from a
hand-written nvcc kernel to CuTe DSL kernels. Decode row `p` is prefill
row `p` bit for bit, and the class's existing tests are untouched.
Output bits are those of the C++ kernel, with one intended exception:
where a chunk's decay is subnormal the C++ kernel differed from the
class's own prefill, and the new kernels give the prefill's rows. The
new kernels are also faster than the C++ kernel they replace: 3 to 9 %
less kernel time for a one-token decode step and up to 17 % less for a
multi-token span on GB300, GB200 and Vera Rubin NVL72 (level in one
batch-1 span on Vera Rubin NVL72).

Why: the class's other kernel (the prefill) and every other
batch-invariant class are CuTe DSL kernels restricted to explicit `.rn`
primitives. The GDN step was the exception: C++ built with
`-fmad=false`, mirroring by hand whichever multiply-adds the DSL backend
happens to contract in the prefill. In the DSL kernel every scalar
floating-point operation is an explicit primitive, so no multiply-add in
the step is left to a compiler to fuse or reorder.

What changes:

- **Added** `flashinfer/batch_invariant/gdn/step.py` (the step, span and
stash kernels and their launch module), `gdn/ptx.py` (memory,
`cp.async`, `ldmatrix`, `mma.sync` as inline PTX on raw addresses;
nothing in it rounds) and `gdn/cute_ext.py` (`GdnF32`: `CuteF32` plus
`sub.rn.f32`, `neg.f32`, the `lg2.approx.ftz` and `rsqrt.approx.ftz`
instructions and `cvt.rn.bf16x2.f32`; `ex2` is `CuteF32.ex2`).
- **Removed** `include/flashinfer/gdn/batch_invariant_decode.cuh`,
`csrc/gdn_batch_invariant.cu`, `flashinfer/jit/gdn_batch_invariant.py`
and the AOT registration.
- **Edited** `gdn/pool.py`, `gdn/spec.py` (the fingerprint digests the
new sources), `gdn/__init__.py` (registers the kernels' cache module
with its compile options as key files) and a paragraph of
`batch_invariant/README.md`. The prefill kernels and
`fp_interface/cute.py` are not touched.
- **Tests** `tests/gdn/test_batch_invariant_gdn_step_module.py` (32
cases) for the launch module, and one entry in
`tests/cpu/gemm/test_batch_invariant_jit_cache.py` for the module's
cache key; the class's existing test files are unchanged.

The kernels are a section-by-section port: same shared-memory tiles,
same load order, four CTAs per SM for the one-token form and two for the
span form. Two things differ from a literal port because the DSL build
needed them, and one because the C++ kernel was wrong:

- The launch passes `preferred_smem_carveout=100`; without it the launch
does not get four CTAs per SM (about twice the kernel time once CTAs
outnumber SMs).
- `ex2`, `lg2` and `rsqrt` are the flush-to-zero instructions
(`ex2.approx.ftz.f32` and so on), which is what the prefill's `fastmath`
calls are emitted as. The C++ header used the non-flushing ones, so a
decay below 2^-126 was a subnormal in decode and zero in the prefill.
`lg2` and `rsqrt` never see a subnormal here, so only `ex2` changes a
bit.
- The span form does not read the next row's inputs into registers a row
ahead as the C++ did. In the DSL build such a register is read where its
conditional region ends, which made every row wait for a global load (4
to 12 % at batch 1). The next row's inputs go by `cp.async` to three
staging rows in shared memory, as a group of their own that the row's
waits leave in flight (`cp.async.wait_group 1`). Each staged cell is
copied by the one lane that reads it, so the staging area needs no
barrier.

The one scalar operation that is a library routine rather than an
instruction is the gate's `exp` (`cute.math.exp`, libdevice `expf`); the
prefill side uses `torch.exp`. The two agree on all 2^32 binary32 inputs
on B200; on the other parts this is covered by the class tests.

Behaviour around the launch that is new or kept:

- **Checks.** The module keeps the three entries under the nvcc module's
names, and they refuse what that module's binding refused before
launching (head dim, head ratio, row counts, output and pool geometry,
side-buffer sizes, contiguity, device). `GdnPool` launches through
unchecked entries with side buffers it sized for the pool's storage and
tensors the public entry has checked, so a decode step pays for no check
twice. A refusal by the DSL launch itself (a misaligned or strided
buffer) is a `RuntimeError`, as before.
- **Rows the kernels cannot index.** A slot that does not exist gives
NaN rows, as before, now also when the pool and side buffers are empty.
A row range that is not inside the inputs (negative start, end below
start, end past the tokens, including an end so far below the start that
the length wraps in int32) is skipped by the span and stash kernels
before any load or store. The C++ kernels read outside the inputs or
faulted on such a range; a device-only `cu_seqlens` below one chunk
reaches the span form without a host check, so this was reachable from
the public call.
- **A count buffer, output or `q` of the wrong rank** is refused with
the typed error; a 0-dim one raised `IndexError`.
- **State follows its storage.** The class's per-pool state is keyed by
the pool's address. `get_pool` now drops state whose storage is gone or
no longer at that address (a pool that was resized used to leave its old
address registered, and a new pool allocated there got the stale state),
and refuses with the typed error a pool with more slots than the state
kept for its memory, which the nvcc binding refused at launch. One case
is refused that used to run: after a short DLPack import of a buffer
made the first calls, a whole-chunk prefill through the longer buffer
itself.
- **First use.** The three kernels build in about 4 s cold against about
10 s for the nvcc module. They are loaded, and each launched once on a
slot that does not exist, when the first pool's state is created on a
device (never inside a graph capture), because a kernel's first launch
waits for the work queued on its stream. A process that only prefills
whole chunks therefore pays this once where it paid nothing before
(about 37 ms with a warm cache); in return no later call waits (a first
span after a capture returns in 0.2 ms instead of seconds). If a
device's first load happens inside a graph capture the launches are
skipped there and run at the next call outside one.

**The fingerprint string changes**
(`fingerprint("chunk_gated_delta_rule")`), because the list of sources
it digests changes.

Results, CUDA 13.4 image, nvidia-cutlass-dsl 4.8.0:

- **Bits.** On GB200 (SM100), GB300 (SM103) and Vera Rubin NVL72 (SM107)
the three class test files were run on the base commit with
`FLASHINFER_GDN_BI_HASH_DIR` set, recording 58 output hashes from the
C++ kernel, then twice on this head in fresh processes with empty JIT
caches, asserting those hashes: 203 passed, 4 skipped in every run,
hashes equal. The skips are the two `--full` 4096-token cases, the
test's own fresh-process pair (it steps aside when a hash directory is
given; without one the count is 204 passed, 3 skipped) and the Lean
check. On GB200, five span shapes (1 to 256 sequences, 8 to 63 tokens
per sequence, across a chunk boundary) repeated 150 to 300 times give
one digest each, equal to the one-token-per-call result and to the C++
kernel's. Subnormal decays: on the three parts, 54 inputs (log gate per
row x which rows have beta zero x state scale, 24 of them with states
small enough that products go subnormal while the decay is normal) give
decode rows and states equal to the prefill's on this head; on the base
commit 12 of the 54 differ (rows 60 to 63 are zeros from the prefill and
subnormals from the steps). On B200, an earlier commit of this branch
and the removed module were compared byte for byte on the output, the
pool and every side buffer: several thousand calls including garbage and
non-finite states at every row, bad slots, bad runs, runs of every
length from every open row count, ragged batches of up to 4800 CTAs and
the stash kernel. All equal; the two `--full` cases pass there, and a
first set of 1281 calls was also equal under CUDA 13.0.
- **Speed.** CUPTI kernel time, cold L2, 16 q heads x 48 v heads, the
removed C++ kernel against the new one in the same process. Each cell is
C++ kernel → new kernel in microseconds, then the change in kernel time;
a negative change means the new kernel is faster. "step" is the mean
over a 64-token chunk of one-token calls; "span n @ r" is one launch of
n tokens per sequence from open row r.

| Part | Launch | B = 1 | 8 | 16 | 64 | 256 |
|---|---|---|---|---|---|---|
| GB300 | step | 8.7 → 8.0 (−9 %) | 12.7 → 11.9 (−6 %) | 20.2 → 19.2 (−5
%) | 54.3 → 52.6 (−3 %) | 172.1 → 166.6 (−3 %) |
| GB300 | span 8 @ 0 | 27.0 → 25.9 (−4 %) | 62.8 → 58.0 (−8 %) | 94.6 →
86.8 (−8 %) | 313.1 → 284.9 (−9 %) | 1193.3 → 1049.4 (−12 %) |
| GB300 | span 32 @ 0 | 87.4 → 81.4 (−7 %) | 210.5 → 181.9 (−14 %) |
317.7 → 271.4 (−15 %) | 1111.1 → 954.8 (−14 %) | 4283.0 → 3574.0 (−17 %)
|
| GB300 | span 32 @ 48 | 101.2 → 95.4 (−6 %) | 245.2 → 218.9 (−11 %) |
369.8 → 327.3 (−11 %) | 1299.6 → 1146.8 (−12 %) | 4996.8 → 4298.2 (−14
%) |
| GB200 | step | 8.7 → 8.1 (−7 %) | 12.3 → 11.7 (−5 %) | 19.6 → 18.5 (−5
%) | 52.6 → 50.7 (−4 %) | 166.6 → 160.5 (−4 %) |
| GB200 | span 8 @ 0 | 27.3 → 26.1 (−4 %) | 62.9 → 57.9 (−8 %) | 94.4 →
86.4 (−8 %) | 315.0 → 284.9 (−10 %) | 1210.1 → 1054.6 (−13 %) |
| GB200 | span 32 @ 0 | 87.8 → 81.9 (−7 %) | 211.1 → 181.7 (−14 %) |
319.7 → 272.1 (−15 %) | 1124.7 → 958.1 (−15 %) | 4337.2 → 3600.9 (−17 %)
|
| GB200 | span 32 @ 48 | 101.8 → 96.0 (−6 %) | 246.4 → 219.4 (−11 %) |
371.9 → 327.7 (−12 %) | 1310.7 → 1150.6 (−12 %) | 5059.5 → 4330.7 (−14
%) |
| Vera Rubin NVL72 | step | 6.1 → 5.7 (−7 %) | 7.6 → 7.3 (−4 %) | 10.3 →
9.4 (−8 %) | 29.9 → 27.8 (−7 %) | 97.7 → 91.1 (−7 %) |
| Vera Rubin NVL72 | span 8 @ 0 | 21.6 → 21.4 (−1 %) | 27.5 → 26.6 (−3
%) | 51.8 → 50.4 (−3 %) | 191.8 → 184.2 (−4 %) | 690.8 → 659.7 (−5 %) |
| Vera Rubin NVL72 | span 32 @ 0 | 71.3 → 69.9 (−2 %) | 89.0 → 81.2 (−9
%) | 173.7 → 159.2 (−8 %) | 670.9 → 605.3 (−10 %) | 2466.2 → 2233.8 (−9
%) |
| Vera Rubin NVL72 | span 32 @ 48 | 81.9 → 82.2 (0 %) | 104.0 → 98.1 (−6
%) | 202.0 → 192.2 (−5 %) | 781.4 → 726.8 (−7 %) | 2873.3 → 2684.3 (−7
%) |

Over every point measured on this head (also the single row 32 and batch
128) the new kernel's time is between 17 % less and 1 % more than the
C++ kernel's, and the elapsed time of an eager call between 17 % less
and level. The host time of a decode call shows no trend (between 11 %
less and 4 % more).

Not measured or not done: the stash kernel is not timed; AOT wheels and
more than one GPU were not exercised; timing is one node per part; open
rows 0 and 63 and 16 x 32 heads were timed on an earlier commit of this
branch only (same range there, up to 2 % more).

Known and unchanged from main (seen while testing, not addressed here):
duplicate slots on the step and span paths, an `output` that overlaps
`g` / `beta` or the pool's own slot, device-only offsets that are out of
order, a graph replayed after its pool is freed, and a pool that is
resized or reached only through short-lived DLPack imports in the middle
of a sequence give wrong rows or stale writes without an error.

## 🔍 Related Issues

Follow-up to #9405.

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

The `pre-commit` check passes on this PR. Locally only `mypy`, `ruff
format` and `ruff check` were run, at the versions the hooks pin.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason:

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/gdn/test_batch_invariant_gdn.py
tests/gdn/test_batch_invariant_gdn_stateless.py
tests/gdn/test_batch_invariant_gdn_step_module.py
tests/batch_invariant/test_gdn_lean.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100, SM103 or SM107 (the tests skip elsewhere)
- CUDA Toolkit: cu13 only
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

Worth a close look: `gdn/step.py` against the removed header (it is
meant to be the same dataflow apart from the span's staged inputs), the
choice to keep raw-address inline PTX for memory and tensor-core
instructions rather than CuTe tensors and atoms, and whether loading the
step kernels at a pool's creation is the right side of the first-use
trade described above.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Batch-invariant GDN decoding supports step decoding, span prefill, and
history stashing through an updated implementation.
* **Bug Fixes**
* Improved handling of invalid slots, stale state, and pool
registrations; invalid decode requests can produce NaN output rows.
* Added checks for malformed inputs and undersized buffers to help
prevent unintended memory changes.
* **Tests**
* Added CUDA-gated coverage for input validation, state handling, pool
registration, out-of-range slots, and agreement with prefill for
subnormal decay inputs.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [371cd5c](https://github.com/flashinfer-ai/flashinfer/commit/371cd5c4838611ab0fac7bc5e5623819163318b0)

- **作者**: Yuxian Qiu
- **时间**: 2026-12-07T07:54:09Z
- **提交信息**: perf: reduce sparse MLA run overhead by reusing tensor views (#9767)

<!-- .github/pull_request_template.md -->

## 📌 Description

Reduce eager host time in
`BatchSparseMLADecodePagedTSWrapper.run(validate=False)`. On native D512
launches, the plan can reuse zero-copy query, KV pool, index, output,
and LSE views independently. Replacing one input refreshes its binding.
Scales, lengths, sinks, and tensor contents remain live across launches
and CUDA graph replay.

Cached aliases check their live pointer. A cache hit from a different
tensor sharing the same storage transfers the release callback to that
tensor, so dropping it releases the cached views even if the original
tensor has been rebound. Switching to plan-owned scratch or the dummy
pool clears the corresponding caller binding. Enabled sources require
both indices and lengths even on empty trusted calls.

The trusted path skips redundant structural validation and avoids
constructing unused views. Checked calls keep structural validation, and
the trusted path still enforces required mode and argument contracts.
The existing `plan()` API is sufficient.

## 🔍 Related Issues

Split from #9395 for independent review against `main`. TensorRT-LLM
uses the wrapper on its eager decode path. [Downstream
integration](https://github.com/NVIDIA/TensorRT-LLM/pull/22274)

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

On `df9dd9d96`, rebased onto `363fb9f7d` with the MLA module split from
#9982, seven tests passed on one NVIDIA B200 with zero skips. These
covered the caller-workspace and alias-lifetime regression, packed BF16
and FP8 graph replay, D576 capture, RoPE output quantization,
context-parallel MLA graph replay, and the `bf16-static` PDL graph test
from #9701. The PDL case observed overlapping launches and verified the
output and LSE for eager execution and graph replay. Changed-file
pre-commit checks passed.

On one B200, the caller-workspace test reproduced the detached KV alias
lifetime issue at `950f1a996`. With `b2e6bca5f`, that test and both
packed partial-head CUDA graph replay cases passed (3 passed, 0
skipped).

After rebasing onto `d0cbb476c`, which includes #9395, all six targeted
tests passed on one NVIDIA B200 at `950f1a996` with zero skips. The
caller-workspace test checks that `run(validate=False)` rejects a
deferred plan before reading launch state and that an executable plan
refreshes replaced tensor views. The other five cases cover packed
partial-head graph replay in BF16 and FP8, D576 capture before an eager
run, and context-parallel MLA graph replay and page-boundary numerics.
Changed-file pre-commit checks passed.

On review-fix head `5880ee354`, three B200 caller-workspace and packed
graph cases passed, including storage growth, caller release, switching
to plan scratch, and mandatory metadata on empty rows. On B200 with 2
rows, BF16, 64 heads and extra top-k 32, eager host time on main versus
this revision was 36.51 → 15.07 µs for persistent inputs, 36.78 → 19.11
µs for replaced inputs kept alive, and 37.37 → 17.07 µs for one-use
inputs. The main/PR/PR/main run matched output and LSE hashes and passed
graph and FP64 reference checks.

On B200, the caller-workspace test passed input replacement,
same-address resize, replan and lifetime checks. Packed sparse graph
replay passed for BF16 and FP8, and dense CP graph replay passed with
the shared launcher (4 tests total). Changed-file pre-commit checks
passed.

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Targeted CI paths: `tests/attention/test_attention_ts_sparse_mla.py`
`tests/attention/test_attention_ts_mla_cp.py`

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

## Eager wrapper host time

Host time fell 58–61% for persistent inputs, 48–51% when replacements
kept their predecessors alive, and 54–58% when the previous tensor
objects were released. These ranges include the trusted-validation and
launch-preparation changes in this PR as well as view reuse.

Unmodified FlashInfer `b966a5b24` → this PR `c01618b1e`, in µs per
public `run(validate=False)` call on one NVIDIA B200. Both arms used
ordinary executable plans, warmed kernels, BF16, 64 heads, D512, primary
top-k 128, and 768 physical rows per KV pool.

| Query rows | Extra top-k | Persistent inputs | Replaced, previous
inputs alive | One-use, previous inputs released |
|---:|---:|---:|---:|---:|
| 2 | 0 | 34.85 → 13.69 | 35.02 → 17.54 | 35.38 → 15.25 |
| 2 | 32 | 37.80 → 14.60 | 37.89 → 18.55 | 38.60 → 16.51 |
| 2 | 512 | 39.96 → 16.53 | 40.51 → 20.68 | 40.61 → 18.70 |
| 32 | 0 | 35.21 → 13.62 | 35.49 → 17.66 | 36.32 → 15.43 |
| 32 | 32 | 37.08 → 14.56 | 37.69 → 18.79 | 38.69 → 16.71 |
| 32 | 512 | 39.34 → 16.48 | 39.72 → 20.78 | 40.90 → 18.69 |

Four fresh processes ran in main/PR/PR/main order on the same GPU and
CPU placement. Each cell is the mean of the two process medians, with
four blocks of 256 calls per input pattern per process. Inputs were
prepared before timing. Host timing stopped before CUDA synchronization.
No timed block compiled a kernel. Output and LSE hashes matched across
revisions for all six shapes, and the numerical samples passed the FP64
reference checks. These measurements cover eager host submission only.

<details>
<summary>Historical TensorRT-LLM wrapper comparison with the combined
feature branch</summary>

The earlier public `run()` comparison used TRT-LLM main-base `c9c07e04`
and feature revision `9d8394d2` with FlashInfer `81f96025f`. It included
the warmed prepared dispatch on main. The benchmark used BF16, 64 heads,
fixed KV pools, and one process per source.

| Local rows | Extra | Persistent inputs | Replaced inputs, prior
tensors alive | One-use inputs, prior tensors released |
|---:|---:|---:|---:|---:|
| 2 | 0 | 16.120 → 13.152 | 16.314 → 17.212 | 16.513 → 15.278 |
| 2 | 32 | 15.960 → 14.125 | 16.451 → 18.342 | 16.853 → 16.659 |
| 2 | 512 | 18.112 → 16.101 | 18.532 → 20.605 | 18.939 → 18.621 |
| 32 | 0 | 16.314 → 13.243 | 16.772 → 17.667 | 16.913 → 15.559 |
| 32 | 32 | 16.152 → 14.117 | 17.408 → 19.555 | 17.265 → 17.029 |
| 32 | 512 | 18.071 → 15.999 | 18.888 → 20.628 | 19.280 → 18.711 |

Values are host microseconds per call. Persistent inputs improved
11.1–18.8% and one-use inputs improved 1.1–8.0%. **Replacing inputs
while keeping the prior tensors alive cost 0.90–2.15 µs more per call
(5.3–12.3%).** Output/LSE hashes and native arguments matched in all 18
cases. The fixture used 768 physical cache rows and fixed per-profile
pools.

</details>

## Reviewer Notes

The first observation of a tensor is weak. Check how a repeated
observation validates the storage, shape, strides, and offset before a
view can be reused, and how replanning releases the old bindings.

Prepared with AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an option to skip tensor structure and metadata validation in
supported sparse MLA operations. Required inputs and key execution
checks remain enforced.
* Eligible native decode runs can reuse tensor views, with cached views
refreshed when execution context or input tensors change.
* **Documentation**
* Clarified validation behavior and when cached tensor views are
refreshed.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Yuxian Qiu <142763828+yuxianq@users.noreply.github.com>
Co-authored-by: qsang-nv <200703406+qsang-nv@users.noreply.github.com>

### [3a382d1](https://github.com/flashinfer-ai/flashinfer/commit/3a382d1c6c5ca76ef3a422fd801734d6ac38c214)

- **作者**: Lain
- **时间**: 2026-12-07T07:53:48Z
- **提交信息**: feat(prims-ts): add mxfp8 output quant fusion to context and decode (#9618)

<!-- .github/pull_request_template.md -->

## 📌 Description

Adds MXFP8 output to the prims-ts context and decode kernels. 

**API Changes**

- **Wrappers:** `BatchPrefillTSWrapper.plan`,
`BatchPrefillPagedTSWrapper.plan` and `BatchDecodePagedTSWrapper.plan`
take `out_dtype=torch.float8_e4m3fn` together with
`out_scale_dtype=torch.float8_e8m0fnu` (`torch.uint8` is accepted as an
alias). `run(out_scale=...)` returns `(out, out_scale[, lse])`.
- **One-shot calls:** `batch_prefill`,
`batch_prefill_with_paged_kv_cache` and
`batch_decode_with_paged_kv_cache` take `out_scale=`, and the scale
buffer's dtype selects the format.
`get_prims_ts_batch_decode_workspace_size(out_scale_dtype=...)` sizes
the quantized plan.
- **Scale layout:** a flat buffer of `round_up(tokens, 128) *
round_up(Hq * Dv / 32, 4)` bytes in the **128x4 swizzled** layout of the
block-scaled GEMMs, the same layout as `mxfp8_quantize(...,
is_sf_swizzled_layout=True)`. Padding entries are never written.
- **Format table:** formats are keyed by `(out_dtype, out_scale_dtype)`
in `prims_ts/_quant_output.py`, currently only having mxfp8.

**Performance**

Tested on B300

32 Q Heads, 4 Kv heads, non-sliding window

|  KV | Batch | Fused (µs) | Unfused (µs) | Speedup |
|:---:|:-----:|:----------:|:------------:|:-------:|
| 1K  | 1     | 6.21       | 7.90         | 1.27×   |
| 1K  | 8     | 6.50       | 8.51         | 1.31×   |
| 1K  | 32    | 9.44       | 11.30        | 1.20×   |
| 1K  | 128   | 24.90      | 27.20        | 1.09×   |
| 1K  | 512   | 81.38      | 85.09        | 1.05×   |
| 1K  | 2048  | 309.4      | 319.3        | 1.03×   |
| 1K  | 8192  | 1221       | 1254         | 1.03×   |
| 8K  | 1     | 7.39       | 8.96         | 1.21×   |
| 8K  | 8     | 15.04      | 17.02        | 1.13×   |
| 8K  | 32    | 42.30      | 44.64        | 1.06×   |
| 8K  | 128   | 158.0      | 161.0        | 1.02×   |
| 8K  | 512   | 606.9      | 611.6        | 1.01×   |
| 8K  | 2048  | 2381       | 2394         | 1.01×   |
| 8K  | 8192  | 9495       | 9534         | 1.00×   |
| 32K | 1     | 12.13      | 13.76        | 1.13×   |
| 32K | 8     | 44.53      | 46.72        | 1.05×   |
| 32K | 32    | 155.2      | 157.3        | 1.01×   |
| 32K | 128   | 608.6      | 610.9        | 1.00×   |
| 32K | 512   | 2401       | 2406         | 1.00×   |
| 32K | 2048  | 9480       | 9486         | 1.00×   |

32 Q Heads, 4 Kv heads, sliding window 128


| KV | Batch | Fused (µs) | Unfused (µs) | Speedup |
|:--:|:-----:|:----------:|:------------:|:-------:|
| 8K | 1     | 5.04       | 6.69         | 1.33×   |
| 8K | 8     | 5.41       | 7.49         | 1.38×   |
| 8K | 32    | 5.86       | 7.90         | 1.35×   |
| 8K | 128   | 10.69      | 11.68        | 1.09×   |
| 8K | 512   | 27.30      | 24.42        | 0.89×   |
| 8K | 2048  | 93.70      | 78.08        | 0.83×   |
| 8K | 8192  | 359.4      | 290.0        | 0.81×   |


## 🔍 Related Issues

<!-- Link any related issues here -->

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

* **New Features**
* Context and decode attention support block-scaled MXFP8 outputs with
optional scale buffers.
* Select a supported scale format, provide a compatible buffer, or let
the API allocate one. Quantized calls return the output and scales, with
log-sum-exp included when requested.
* Support is limited to compatible attention configurations; quantized
output is unavailable for some input and attention modes.
* **Documentation**
* Added guidance on scale layout, buffer sizing, graph capture, and
supported configurations.
* **Known Limitations**
  * Attention tracing does not support quantized outputs.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: siyuanf <siyuanf@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [21ad399](https://github.com/flashinfer-ai/flashinfer/commit/21ad399798aad61c0848bcebc5d5cd38c99ed23a)

- **作者**: Yang Xu
- **时间**: 2026-12-07T06:14:38Z
- **提交信息**: perf(prefill): admit causal H100 D256 paged auto up to 131072 keys and on H200 (#10353)

_Posted by Claude Code, an AI agent acting for @YangXu1990uiuc._

## 📌 Description

Today, `backend="auto"` sends causal D256 paged prefill to cuDNN on H100
80GB HBM3 only when:
- the native planner has picked FA3;
- the call has at most 32768 keys.

FI's own paged bench, run on H100 and H200, shows cuDNN still faster
than the native pick in two places that box excludes:
- H100 above 32768 keys;
- everything on H200.

This PR widens the box there and nowhere else:
- **Key bound, causal only:** `max_kv` may now go up to **131072**, the
largest cache measured.
- **H200, causal only:** **"NVIDIA H200"** (cc 9.0, 132 SMs) is
admitted.
- **Non-causal:** keeps its H100-only, 32768-key domain. Only causal
masks were measured.
- **Unchanged:** every other condition of `_hopper_paged_auto_cudnn`
(FA3-picked only, D256, 16-bit, heads, pages 16-128, 65 ≤ max_q ≤ 16384,
the 2^24 work floor, the cuDNN capability gate). H20, H100 PCIe and H200
NVL stay out because they were not measured.
- **No change** to any explicit backend, to `trtllm_*`, or to any
default outside `auto`.

### Method

**Bench:** FI's paged prefill wrapper, with four legs in one process per
case:
- `fa2`;
- `fa3`;
- `cudnn` (forced);
- `auto`.

Timing covers host and device, eager and CUDA-graph. Max |cuDNN - FA2|
is 0.0156 (bf16) in every set.

**Cases:** vLLM chunked-prefill shapes, D256 plus D64/D128 for context.
1511 cases, split 1129 train / 382 holdout.

**Stacks:**
- released: FE 1.33.0 + cuDNN 9.28.1.4;
- development: FE develop + a development cuDNN build.

**Pre-registration:** the rule and its pass criteria were frozen before
the holdout was read:
- geomean new / today ≤ 1.00;
- worst admitted case ≤ 1.25x the native pick;
- ≤ 2% of admitted cases above 1.10x;
- maxdiff ≤ 0.02.

### Results

**Train split (develop, eager)**, for context:
- H100: admitted cases go from 134 to 254, at 0.964x the time of today's
auto.
- H200: admitted cases go from 0 to 254, at 0.936x.
- D256 with max_q > 128: cuDNN beats the better of FA2/FA3 in every
max_q × max_kv class (0.74-0.96x).
- D64/D128: cuDNN loses to FA3 (1.07-1.21x), so those stay out.

**Holdout (pre-registered): FAILED 1 of 8 cells.** Reported here as it
came out; it was not re-scored.

| part / stack | eager: new / today, worst admitted | graph: new /
today, worst admitted |
|---|---|---|
| H100 dev | 0.968, 1.04 PASS | 0.979, **1.26 FAIL** (2 / 90 > 1.10x) |
| H100 rel | 0.973, 0.93 PASS | 0.978, 0.91 PASS |
| H200 dev | 0.932, 0.91 PASS | 0.938, 0.91 PASS |
| H200 rel | 0.934, 0.91 PASS | 0.938, 0.90 PASS |

**The two failing cases:**
- **Where they sit:** inside the existing ≤32K H100 box, so main already
routes them to cuDNN and this PR does not change them.
- **Where they ran:** on one node where two timings of the same cuDNN
kernel disagreed by 11% (about 3% on other nodes), and 88-95 legs ran
slower under graph replay than eager.
- **Clean-node re-time:** on a clean node, over 3 repeats each, cuDNN
took 0.58-1.01x FA3's time eager and 0.81-1.14x graph. The 1.26x did not
reproduce.
- **Their bearing on this PR:** the change is judged only on the cases
it moves, so these two are not evidence either way.

**Confirmation:** 240 new D256 shapes, generated after the rule was
frozen. They add an unseen 16/4 head configuration and page 128.
- **Scope:** scored only on the cases this PR moves: H100 above 32768
keys, and every H200 case.
- **Node gate:** a shard counts only if two timings of the same kernel
agree to a mean |log ratio| ≤ 0.05.
- **Gated-out shards:** three were rerun on other nodes and are listed
below rather than dropped.

| part / stack | moved cases | eager: new / today, worst vs native |
graph: new / today, worst vs native | > 1.10x |
|---|---:|---|---|---:|
| H100 dev | 115 | 0.701, 0.81 | 0.705, 0.78 | 0 |
| H100 rel | 115 | 0.702, 0.83 | 0.704, 0.80 | 0 |
| H200 dev | 229 | 0.716, 0.98 | 0.728, 1.00 | 0 |
| H200 rel | 229 | 0.718, 0.94 | 0.726, 0.95 | 0 |

- **Native pick:** every moved case had FA3 as auto's native pick, so
the scored route is the route FI runs.
- **Shards that failed the gate (not scored):**
- Two showed one-signed 10-13% drift between repeat timings, consistent
with throttling.
  - One node lost its GPU before any case ran.

### vLLM chunked-prefill TTFT (H100 80GB HBM3, Qwen3.5-9B)

**Setup:**
- Model: Qwen3.5-9B, whose full-attention layers are D256 with 16 query
and 4 KV heads.
- Software: vLLM 0.34.1rc1.dev475, FE 1.33.0 + cuDNN 9.28.1.4, bf16.
- Serving: `--max-num-batched-tokens 8192`, no prefix caching.
- Load: random prompts with 4 output tokens, one request at a time; one
run with two concurrent requests.

**Arms:** run A B C C B A, reporting the geomean of the two repeats'
median TTFT.
- **FA3:** vLLM's default Hopper backend.
- **FI main:** `FLASHINFER` with main's auto.
- **This PR:** `FLASHINFER` with this PR.

**Route check:** a logging wrapper on `_hopper_paged_auto_cudnn` counted
the routes. On main, 157 chunks went to cuDNN (≤32K keys) and 168 stayed
native (>32K keys). With this PR all 325 go to cuDNN.

| prompt | FA3 (vLLM default) | FI main | this PR | this PR vs FI main |
|---|---:|---:|---:|---|
| 16K | 454 ms | 462 ms | 464 ms | unchanged (all chunks already in the
box) |
| 64K | 2129 ms | 2322 ms | 2198 ms | 5.3% faster |
| 120K | 4537 ms | 5378 ms | 4713 ms | 12.4% faster |
| 64K, 2 concurrent | 3103 ms | 3558 ms | 3259 ms | 8.4% faster |

Even with this PR, the FlashInfer backend stays 2-5% behind vLLM's FA3
backend in this setup. The gap is already there at 16K, where both FI
arms route every chunk to cuDNN, so it is not about the routing changed
here. It has not been profiled.

## 🔍 Related Issues

Follows the existing H100 D256 paged-auto admission.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks on the changed files and fixed any reported
issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/cpu/attention/test_paged_hopper_auto.py
tests/attention/test_cudnn_paged_hopper_auto.py`

**Changes:**
- `tests/cpu/attention/test_paged_hopper_auto.py`:
  - the old 32769-key decline now sits at 131073;
  - H200 is admitted for causal masks only;
  - non-causal keeps the 32768-key bound;
  - H200 NVL and H100 PCIe stay declined.
- `tests/attention/test_cudnn_paged_hopper_auto.py`, both tests running
on H100 or H200:
  - a case where 32769 and 131072 keys route to cuDNN and match FA3;
- a retained CUDA graph captured at 65536 keys, replanned to 20000 and
back with new page indices, whose replays match FA3 in output and LSE.

**Results:**
- CPU file: 544 passed.
- GPU file on H100: 494 / 494 passed.
- GPU file on H200: 10 passed. The rest of the file is H100-only and
skips there.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM90, either H100 80GB HBM3 or H200 (132 SMs); the
GPU file skips elsewhere.
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cudnn-frontend and a cuDNN that passes
`_cudnn_supports_paged_auto()` (tested with FE 1.33.0 + cuDNN 9.28.1.4)

## Reviewer Notes

- **Main thing to review:** the device and mask gating in
`_hopper_paged_auto_cudnn`.
- **Holdout:** the failed cell is reported above as it came out. The
decision rests on the confirmation of the moved cells.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<sub>note to self: claude::f5af4874-e3c4-4e1e-9114-d889f1d49703 — "Task
K2 worker report" · task F1I</sub>


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Paged cuDNN prefill now supports causal attention with KV lengths up
to 131,072 on eligible H100 and H200 GPUs. H200 support is limited to
causal attention; noncausal attention remains capped at 32,768 and is
not enabled for H200. H100 continues to support noncausal attention
within that limit.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1c4f529](https://github.com/flashinfer-ai/flashinfer/commit/1c4f529440d838e1baccdb4479f6d865ee5627ae)

- **作者**: Daniel Stokes
- **时间**: 2026-12-07T06:09:37Z
- **提交信息**: perf(megamoe): Optimisations for MegaMOE BF16xMXFP8 (#10075)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

This adds some optimisations to MegaMOE BF16xMXFP8 kernels.

B200 EP16, 512 tokens/rank, uniform routing, epi_warps, main-kernel µs

| Step | DSV4 Pro | Qwen3.5-397B
| -- | -- | -- |
| Baseline | 608.72 | 241.23
| + scheduling | 566.36 | 224.40
| + explicit conversion | 489.00 | 196.40
| + MMA changes | 474.84 | 191.94
|+ deeper pipeline | 461.44 | 186.14
| Final vs baseline | 0.758 | 0.772

From 9734
Latest benchmarks
DeepSeek V4 Pro (H=7168, I=3072, 384 experts, top-6):

Case | Baseline (µs) | +sched | +cvt | +mma (runtime_mma_split) | Best
(stage pair) | Best vs baseline
-- | -- | -- | -- | -- | -- | --
512 tokens/rank, uniform | 626 | 569 | 486 | 473 | 468 (w5a5) | 0.75×
512 tokens/rank, skewed | 1433 | 1395 | 1175 | 1151 | 1146 (w5a5) |
0.80×
512 global tokens, uniform | 474 | 437 | 385 | 358 | 334 (w5a5) | 0.70×

Qwen3.5 (H=4096, I=1024, 512 experts, top-10):

Case | Baseline (µs) | +sched | +cvt | +mma (runtime_mma_split) | Best
(stage pair) | Best vs baseline
-- | -- | -- | -- | -- | -- | --
512 tokens/rank, uniform | 236 | 217 | 191 | 187 | 179 (w6a5) | 0.76×
512 tokens/rank, skewed | 482 | 473 | 410 | 407 | 401 (w5a5 / w6a5) |
0.83×
512 global tokens, uniform | 141 | 121 | 114 | 113 | 109 (w6a5) | 0.77×

From 9198


Workload | B2 baseline | B4 | Latency reduction | Speedup
-- | -- | -- | -- | --
Decode — 4 tokens/expert | 418.96 µs | 278.07 µs | 33.6% | 1.51×
Decode — 16 tokens/expert | 426.31 µs | 288.00 µs | 32.4% | 1.48×
Prefill — 128 tokens/expert | 435.32 µs | 302.41 µs | 30.5% | 1.44×
4 GPUs — 16 local experts/GPU | 499.46 µs | 375.44 µs | 24.8% | 1.33×



## 🔍 Related Issues

<!-- Link any related issues here -->
Replaces https://github.com/flashinfer-ai/flashinfer/pull/9734 &
https://github.com/flashinfer-ai/flashinfer/pull/9198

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
* BF16×MXFP8 workloads can use smaller computation tiles when 64 or
fewer tokens are valid, with direct BF16 conversion available.
* Pipeline stages and implementation choices adapt to model dimensions
and expert counts.
* **Configuration**
* Added controls for pipeline stages, runtime splitting, and weight
staging, with validation for supported settings and shared-memory
limits.
* Updated default tuning settings and load-balancing choices based on
expert counts.
* **Documentation**
* Updated tuning guidance and candidate totals to 24, or 48 when
in-kernel reduction is enabled.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [c6fea0b](https://github.com/flashinfer-ai/flashinfer/commit/c6fea0b780244e69e12e96095eeba0bd298773bd)

- **作者**: Perkz Zheng
- **时间**: 2026-12-07T03:35:05Z
- **提交信息**: perf(prims-ts): add direct prims NVFP4 QToken-KvBlock-Sparse kernels (#10362)

<!-- .github/pull_request_template.md -->

## 📌 Description

Adds a modular, direct `cutlass.cute` +
`cutlass.experimental.primitives` NVFP4 attention backend under
`flashinfer/attention/prims_ts/variants/q_token_kv_block_sparse_metadata/prims/`
for Blackwell (`SM100a`/`SM103a`/`SM107a`) BF16-Q / NVFP4-KV (`D = 256`,
`kv_block_size = 4`) QToken-KvBlock-Sparse attention, together with C++
metadata and launch-selection improvements and updated `prims_ts`
documentation.

### What changed
- **Modular direct primitives package
(`variants/q_token_kv_block_sparse_metadata/prims/`):**
- `config.py`: `Nvfp4PrimsConfig`, TMEM/SMEM/mbarrier layout constants,
`supports_nvfp4_prims`, and `make_nvfp4_prims_config`.
- `ptx_intrinsics.py`: SM100/SM103 inline-PTX intrinsics (TMA `gather4`
/ 3-D `tile`, async `cp.async.cg` + `cp.async.mbarrier.arrive.noinc`,
TMEM load/store, NVFP4 dequant, 32-byte `st.global.v8.b32`, DSMEM).
- `kv_loader.py`, `kv_transform.py`, `split_kv_reduce.py`: route/work
decoding, fragment locator resolution, shared
`compute_cta_kv_tile_range`, 0-way bank-conflict 16-byte `ld.shared`
(`rows`) and hoisted (`sep`) NVFP4 -> BF16 SW128 transforms, and 16-warp
Cooperative Cluster-DSMEM with runtime `splits_kv` (dynamic
`cluster=(runtime_splits, 1, 1)` for `S = 2..8, 16`, cutting split
cubins `4.0x` from `40` to `10`) + 1-pass L2 split-KV reducers
(eliminating separate `reduction.py` launches).
- `nvfp4_tcgen05_kernel.py`: 16-warp `tcgen05` kernel
(`q_token_kv_block_nvfp4_tcgen05_kernel`) packing 100% of SM registers
(`240/96/96/80`, 0 local spills), double-buffered `S0/S1` TMEM with
in-place BF16 `P0/P1`, unified 32-KiB D128 K/V half-stages with a
3-stage raw ring, inline lazy `scale_o`, wave-aware `Tail-64` 2-Split
for multi-wave persistent `Q64`/`Q128`, and 1-wave minimax water-filling
(`WF-152`) for `rows` `W = 64` launches.
- `launch.py`: TMA descriptor setup and runtime dispatch from
`variants/decode/launch.py`.
- **Layout, paging, and batch generality:**
- Supports both compact **`HND`** (2-D TMA `gather4`) and compact
**`NHD`** (3-D TMA payload + async `cp.async.cg` /
`mbarrier.arrive.noinc` scale staging on a dedicated mbarrier).
- Supports any **`storage_page_size % 4 == 0`** (power-of-two bitshift
for `16/32/64/128`, compile-time reciprocal for non-power-of-two hybrid
page sizes such as `1088` and `3744`).
- Supports packed-Q `B >= 1` (decode/MTP + batched prefill) and
fixed-shape `G = 1` (`fixed_query_len = 1`).
- **C++ metadata & selection (`q_token_kv_block_sparse_metadata.cuh`,
`metadata.py`, `selection.py`, `decode/plan.py`):**
- Fixes `WriteLongestFirstRouteOrder` when `route_order_tail == 0`
(previously emitted unmodified index order instead of longest-first).
- Adds 0-spill `G = 8` and compact `G = 16` SMEM metadata kernels,
inline query-major ballot emission, dense causal `P = 0` fast path,
early PDL release, vectorized `int4` index prefetch, split-KV LPT route
ordering, and SM-aware 1-wave cluster caps for `B >= 1` BF16-Q NVFP4.
- **Docs:** Added
`variants/q_token_kv_block_sparse_metadata/prims/README.md` and updated
`prims_ts/README.md`, `docs/code_structure.md`,
`variants/q_token_kv_block_sparse_metadata/README.md`, and
`variants/decode/README.md`.

### Benchmark summary (`P > 0` long-context suites on NVIDIA GB300 /
SM103a, cold-4xL2 CUDA Graph, exact FP32 oracle `max rel L2 <= 0.0033`)

Workloads: `16Q/1KV` and `16Q/2KV`, `D = 256`, `kv_block_size = 4`,
`block_topk = 512`, `P ∈ {32K, 64K}`, real sparse-indexer top-k traces
(LongBench-v2), BF16 Q / NVFP4 K,V (`rows` and `sep`).

| Benchmark Suite (`P > 0`) | Points | Geomean vs `main` | `rows` /
`sep` vs `main` | Notes |
| --- | ---: | ---: | --- | --- |
| `B = 1`, `page = 128`, `HND` (`16Q/1KV` & `16Q/2KV`) | 312 |
**`1.191x`** | **`1.226x` / `1.157x`** | Small-M `1.162x`, Mid-M
`1.125x`, Large-M `1.290x`, peak Q128 `68.2%` nsys eSOL (`70.9%` ncu) |
| `page_size ∈ {16, 32, 64, 128}` (`B = 1`, `HND`) | 192 | **`1.169x`**
| **`1.209x` / `1.130x`** | `min = 1.040x` (`0` reg `> 1%`) |
| Packed `B = 4..256` decode/MTP (`SQ ∈ {1, 4, 8}`) | 360 | **`1.148x`**
| **`1.183x` / `1.113x`** | `max = 1.567x` |
| Batched prefill (`B = 4, 16, 64`, `M = 64..1024`) | 192 | **`1.239x`**
| **`1.301x` / `1.180x`** | `min = 1.062x` (`0` reg `> 1%`) |
| `HND` `16Q/2KV` (`page ∈ {16, 128, 1088, 3744}`, fixed-Q `G = 1` +
packed) | 74 | **`1.151x`** | **`1.198x` / `1.106x`** | `rows min =
1.056x`, `sep min = 0.986x` |
| `NHD` `16Q/2KV` (`page ∈ {16, 128, 1088, 3744}`, fixed-Q `G = 1` +
packed) | 74 | **`1.115x`** | **`1.200x` / `1.037x`** | `rows min =
1.033x` (`0` reg `> 1%`) |

*Runtime `splits_kv` trade-off (Same-GPU A/B across 48 split-KV shapes,
`S ∈ {2, 3, 4, 5, 6, 8, 9, 16}`): `4.0x` fewer compiled split cubins
(`40 -> 10` `.o` files), `rows` `0.997x` (`-0.31%`), `sep` `0.980x`
(`-1.99%`).*

## 🔍 Related Issues

N/A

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
`tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py
tests/attention/test_attention_ts_decode.py
tests/trace/test_fi_trace_template_consistency.py`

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

- **Linting & hooks:** Full `pre-commit` suite (`mypy`, `ruff check`,
`ruff format`, trailing whitespace/line endings, and guardword scan)
passed on the latest head.
- **Hardware validation:** Verified on GB300 (SM103a) with PyTorch 26.08
/ CUDA 13.4 / CuTe-DSL 4.8.1:
- `pytest -q
tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py -k
"nvfp4 or group_suggestion or longest_first"` — 51/51 passed.
- `pytest -q tests/trace/test_fi_trace_template_consistency.py` —
passed.
- Exact FP32 oracle checks across 90 `HND` + 90 `NHD` cases (`page_size`
in `{16, 128, 1088, 3744}`, fixed-Q `G = 1` + packed `B = 1..64`, `P =
0` and `P > 0`) — 180/180 passed.
- **Known follow-ups for draft review:**
- `NHD sep` (separate scale tensors in transposed NHD layout) improved
via async `cp.async.cg` + dedicated mbarrier scale staging, though `B =
64, SQ = 4` `NHD sep` still runs ~`0.89–0.92x` vs 4-load-warp
`prims-ts`; interleaved `NHD rows` runs at `1.200x` (`P > 0`, `min =
1.033x`) with zero regressions.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **New Features**
- Added a direct attention path for eligible BF16 queries with NVFP4
key/value caches, supporting HND and NHD layouts. Unsupported
configurations continue to use fallback paths.
- Improved route ordering and work balancing for selected split-KV
workloads, including additional NVFP4 configurations.
- Expanded sparse metadata handling for packed queries and membership
patterns.
- **Bug Fixes**
- Non-contiguous packed queries are now rejected during attention
preparation.
- **Documentation**
- Updated feature and support guides with NVFP4 eligibility, fallback
behavior, and supported cache layouts.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Perkz Zheng <67892460+PerkzZheng@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [c90ce88](https://github.com/flashinfer-ai/flashinfer/commit/c90ce8881c2e7a3719bdaf81722d6fb6d354c79f)

- **作者**: Szymon Ożóg
- **时间**: 2026-12-07T02:51:33Z
- **提交信息**: feat(moe) Add Colonels MoE backend for SM90 and SM103 (#9662)

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR adds ColonelsMoE backend for Hopper and Blackwell. It fuses
expert up projection, activation, optional quantization, down
projection, and expert accumulation into one kernel.


## 🚀 Pull Request Checklist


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

## Reviewer Notes

### Kernel description, motivation and design

In typical flow MoE layer consists of a chain of operations:

- Routing
- Input preparation
- MoE up projection
- Swiglu activation function
- Quantization of input (if using w8a8)
- MoE down projection
- Expert accumulation
- Allreduce

<img width="4446" height="1914" alt="kernel_flow"
src="https://github.com/user-attachments/assets/edbc4154-8771-461f-a9d1-715aef7af73e"
/>

*Figure 1. Typical kernel boundaries between operations in MoE layer*

Our kernel fuses 5 of those operations into a single megakernel starting
from the up projection and ending at expert accumulation

## Problems under high sharding

Current solutions struggled a lot with meeting the roofline on the down
projection under Tensor Parallel scenarios. Because the K axis was
highly sharded it would create a pipeline bubble while performing the
down projection as seen in figure 2

<img width="1792" height="1295" alt="pipeline_bubble"
src="https://github.com/user-attachments/assets/d4d46aff-5c0c-49cb-a067-d01041c6e334"
/>

*Figure 2. The more sharded our matrix, the less overlap between memory
loads and MMA*

Our Kernel design started by leveraging the fact that intermediate
activations can be kept in shared memory after the up projection until a
certain `moe_intermediate_size`. The maximum that we're using is keeping
`moe_intermediate_size = 256` in shared memory. This allows us to keep a
much better spot on the roofline chart for highly sharded MoE models and
provide a high performance for Tensor Parallel settings.


<img width="4577" height="2299" alt="kernel_vis"
src="https://github.com/user-attachments/assets/ec0ff787-0f6f-417f-bc3e-4ebac48677ca"
/>

*Figure 3. Fused kernel design*

However if this threshold is exceeded we can still perform the operation
with additional accumulations treating this like a split-k problem on
Hopper(as seen in fig 4), and with offloading to global memory on
Blackwell (Described in “GMEM kernel” part of Blackwell section).

<img width="4081" height="2208" alt="kernel_splitk"
src="https://github.com/user-attachments/assets/4f27c27b-d608-4d61-975a-29a465b3bbfe"
/>

*Figure 4. When exceeding shared memory we can perform the operation in
a split-k fashion*


## Hopper design

On hopper we have a simple producer consumer pattern with one warpgroup
being the producer warpgroup and one or two (tunable parameter)
warpgroups being consumer warpgroups. The producer is responsible for
loading the data while the consumers perform MMA and epilogues. For
better pipelining consumers split on the token axis, so with M=64
consumer 0 would do MMA for tokens 0-31 and consumer 1 would be
responsible for 32-63


<img width="4677" height="3597" alt="HopperFlow"
src="https://github.com/user-attachments/assets/fd3f2ec6-ee5f-4f52-81de-d53c03e522f8"
/>

*Figure 5. Hopper kernel flow*

Wgmma instructions can do a matrix multiplication of a wide M (64)
variable N (8-256 step size 8) and fixed K. We perform a transpose
version of the tensor core operation:

```text
C = (B^T @ A^T)^T
```

This makes our token dimension which is highly variable become the
tensor core N dimension and to range anywhere from 8-256 in steps of 8
instead of being limited to 64 allowing for more dynamic tuning for
maximizing shared memory and register usage

### Weight Layout

Weights on hopper are organized in a K major layout. When using a gated
activation like SwiGLU we're interleaving gate and up_projection blocks
in chunks of 8. This way they always end up on registers of the same
thread allowing for fast fusion of the activation function


## Blackwell design

Blackwell brings a couple of interesting features that we can use,
outside of more asynchronous tensor core operations it brings into play
Tensor Memory, it's a separate memory region that's used for either for
inputs to the MMA (LHS operator only) and for storing all accumulators.
This allows us to add more overlap through a new warp specialization for
the Epilogues. On Hopper doing this would have required a
`register->SMEM->register` move which had too much latency to provide
speedups for extracting this to a new warpgroup

Also blackwell introduces gather and scatter loads with TMA which allows
us to multicast our X matrix across clusters

The kernels made for blackwell will be divided by memory hierarchy
leveraging each for storage as we progressively increase
`moe_intermediate_dimension`

### TMEM kernel

Tensor memory kernel leverages the Tensor/Shared variant of tensor cores
for the down projection. Since the output of the up projection is small
enough to live in tensor memory alongside the accumulator for the down
projection we can store it there for the full lifetime of the down
projection.

<img width="4781" height="3184" alt="blackwell_tmem"
src="https://github.com/user-attachments/assets/99593377-57b0-40b8-959d-7f61cee4b491"
/>

*Figure 7. TMEM Blackwell kernel flow*

### SMEM kernel

For the shared memory kernel the design is the closest to the one on
Hopper, after finishing the down projection the `moe_intermediate_size`
allows us to store the full intermediate activations in shared memory
and keep them while we go through the entire N dimension of the down
projection.

The key differences are:

- Epilogue is extracted away, it now handles swiglu, activation and
storing in shared memory for the up projection. Stores for the down
projection
- Up projection is split into N=256 parts. On Hopper since we couldn't
overlap swiglu and up projection through an epilogue warp easily we
would do as wide N as registers allowed, here we can do it in two parts
and hide some latency of the activation function

<img width="5147" height="3181" alt="blackwell_smem"
src="https://github.com/user-attachments/assets/b51a6825-4e60-4feb-b572-1797e40c7331"
/>

*Figure 7. SMEM Blackwell kernel flow*

### GMEM kernel

When we exceed the space required to fit the latent activations in
memory, instead of doing it in a split-k fashion(although that variants
can still be searched but rarely are faster) we start offloading our
activations into global memory. Doing this naively and allocating a
buffer for our full allocation would work but has a drawback of
allocating a full buffer, effectively reducing our KV cache size. What
we can do knowing that our occupancy = 1 (this is always the case when
using TMEM) is know what size of the scratchpad we will be using, and
allocate only `NUM_SM*BM*K_2*sizeof(bf16)` which for `K= 4096, E=256,
top-k=8 moe_intermediate_size=4096` model at batch size 64K would be at
worst 152 × 128 × 2048 × 2 = 79 MiB + the size of the output buffer(more
on this in KV cache benefits section).


<img width="5237" height="3205" alt="blackwell_gmem"
src="https://github.com/user-attachments/assets/00977bbf-8d04-4979-a021-69aa3d3dc76a"
/>

*Figure 8. GMEM Blackwell kernel flow*



### Benchmarks

#### KV cache benefits

During the MoE layer we allocate a lot of intermediate buffers for
outputs of each kernel, they are typically the biggest buffers in our
forward pass since they are scaled by `top-k`

<img width="5481" height="2260" alt="kernel_kv"
src="https://github.com/user-attachments/assets/89f4e02d-2a29-4b78-ac1b-2e3d478c81d5"
/>

Since this is a fused kernel we can skip an allocation on this buffer
reserving more memory for KV cache. Peak live allocation by backend
(excluding weights and inputs):

| Backend | 8,192 tokens | 65,536 tokens |
|---|---:|---:|
| Colonels | 141.96 MiB | 600.56 MiB |
| CUTLASS | 1,106.37 MiB | 8,842.00 MiB |
| TRT-LLM | 1,215.26 MiB | 7,047.16 MiB |
| Prims-TS | 1,407.45 MiB | 7,432.27 MiB |

#### GB300

<img width="3040" height="1280" alt="colonels_speedup"
src="https://github.com/user-attachments/assets/7c01f7dc-5eb5-40bb-9ac6-4ace662dd788"
/>

<img width="2682" height="2800" alt="throughput"
src="https://github.com/user-attachments/assets/d55734df-d588-4ede-bc28-3991d58b6f3d"
/>

#### H200 

##### BF16

<img width="3040" height="1280" alt="colonels_speedup"
src="https://github.com/user-attachments/assets/3456ad3c-8fc4-4f13-9850-4f0dcdbd150b"
/>

<img width="2682" height="2800" alt="throughput"
src="https://github.com/user-attachments/assets/cceb5cd9-53c8-4f33-9fa1-5e5085b77d1b"
/>

##### BlockScaledFP8

<img width="3040" height="1280" alt="colonels_speedup"
src="https://github.com/user-attachments/assets/4d7f3592-db22-442a-9db1-180351d8ce16"
/>

<img width="2682" height="2800" alt="throughput"
src="https://github.com/user-attachments/assets/0e65e8a7-c295-454b-91e7-e802839d22a0"
/>

#### Commands to reproduce

For `prims_ts` to work you need to check out
https://github.com/flashinfer-ai/flashinfer/pull/9450

#### Blackwell

```
#!/usr/bin/env bash
set -euo pipefail
cd -- "$(dirname -- "${BASH_SOURCE[0]}")"

batches=(1 2 4 8 16 32 64 128 256 512 1024 2048 4096 8192 16384 32768 65536)
common=(
    --routine unified_moe
    --backends colonels cutlass trtllm prims_ts
    --quant-variant bf16
    --input_dtype bfloat16
    --autotune
)

run_shape() {
    local name=$1
    shift
    local batch
    for batch in "${batches[@]}"; do
        printf '\n%s: num_tokens=%s\n' "$name" "$batch"
        python -u flashinfer/benchmarks/flashinfer_benchmark.py \
            "${common[@]}" --num_tokens "$batch" "$@"
    done 2>&1 | tee "${name}_flashinfer_unified.log"
}

# SwiGLU's intermediate size is half the old script's combined gate/up N.
run_shape h4096_i2048_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 2048 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h4096_i1024_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 1024 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h4096_i512_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 512 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h4096_i256_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 256 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h4096_i128_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 128 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h768_i2048_e512_k10_relu2 \
    --hidden_size 768 --intermediate_size 2048 \
    --num_experts 512 --top_k 10 --activation-type Relu2

run_shape h768_i1024_e512_k10_relu2 \
    --hidden_size 768 --intermediate_size 1024 \
    --num_experts 512 --top_k 10 --activation-type Relu2
```

#### Hopper

```
#!/usr/bin/env bash
set -euo pipefail
cd -- "$(dirname -- "${BASH_SOURCE[0]}")"

batches=(1 2 4 8 16 32 64 128 256 512 1024 2048 4096 8192 16384 32768 65536)
common=(
    --routine unified_moe
    --backends colonels cutlass trtllm prims_ts
    --quant-variant bf16
    --input_dtype bfloat16
    --autotune
)

run_shape() {
    local name=$1
    shift
    local batch
    for batch in "${batches[@]}"; do
        printf '\n%s: num_tokens=%s\n' "$name" "$batch"
        python -u flashinfer/benchmarks/flashinfer_benchmark.py \
            "${common[@]}" --num_tokens "$batch" "$@"
    done 2>&1 | tee "${name}_flashinfer_unified.log"
}

# SwiGLU's intermediate size is half the old script's combined gate/up N.
run_shape h4096_i2048_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 2048 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h4096_i1024_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 1024 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h4096_i512_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 512 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h4096_i256_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 256 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h4096_i128_e256_k8_swiglu \
    --hidden_size 4096 --intermediate_size 128 \
    --num_experts 256 --top_k 8 --activation-type Swiglu

run_shape h768_i2048_e512_k10_relu2 \
    --hidden_size 768 --intermediate_size 2048 \
    --num_experts 512 --top_k 10 --activation-type Relu2

run_shape h768_i1024_e512_k10_relu2 \
    --hidden_size 768 --intermediate_size 1024 \
    --num_experts 512 --top_k 10 --activation-type Relu2

```
<!-- Optional: anything you'd like reviewers to focus on, concerns, etc.
-->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added the Colonels fused MoE backend for BF16 and FP8, with SwiGLU
support and BF16 support for ReLU2 and ClampedReLU2.
* Added weight and activation preparation, tactic selection, autotuning,
and fused shared-expert support for eligible BF16 configurations.
  * Added optional padding for unused MoE routing entries.
* **Documentation**
  * Added Colonels backend usage and support guidance.
* **Tests**
* Added coverage for Colonels execution, routing, tuning, and weight
preparation.
* **Chores**
  * Added a CUDA benchmark for Colonels BF16 MoE.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: coderabbitai[bot] <136622811+coderabbitai[bot]@users.noreply.github.com>
Co-authored-by: Haobin Guo <haobing@nvidia.com>

### [600551a](https://github.com/flashinfer-ai/flashinfer/commit/600551a0948d2a9bff3733a0b7e37396d96d80bc)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-07T02:47:05Z
- **提交信息**: fix(moe_ep): keep Rubin tuning sample indices in range (#10325)

<!-- .github/pull_request_template.md -->

## 📌 Description

Rubin MegaMoE samples rows to check tuning candidates against a
reference. With Torch's default dtype set to BF16, a 1,536-row input can
produce sample index 1,536 and fail during tuning. Build the row indices
in FP32.

## 🔍 Related Issues

<!-- Link any related issues here -->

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
reviewers may adjust): `tests/moe_ep/test_sm107_tuning_protocol.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: any (CPU regression)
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

Assisted by Codex.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Fixed sampled reference generation when the default floating-point
dtype is bfloat16, keeping sampled positions consistent.

* **Tests**
* Added regression coverage for sampled positions and expected-value
dtype under a bfloat16 default.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Signed-off-by: Akaash Parthasarathy <akaashp@nvidia.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [079492d](https://github.com/flashinfer-ai/flashinfer/commit/079492d1afcddf89b11f327aea2cbc5c82672995)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-07T02:28:34Z
- **提交信息**: docs: correct source paths in the contributing guide (#9999)

<!-- .github/pull_request_template.md -->

## 📌 Description

Use the current `flashinfer/` and `benchmarks/` paths in the
contributing guide.

Codex helped verify the paths and edit the guide.

## 🔍 Related Issues

<!-- Link any related issues here -->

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

* **Documentation**
* Updated contributor guidance to reflect the current locations of the
Python interface and benchmark directories.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [7856f4f](https://github.com/flashinfer-ai/flashinfer/commit/7856f4f884f51599003512d4e7719ffa75a3badf)

- **作者**: Ruoqian Guo
- **时间**: 2026-12-07T01:56:38Z
- **提交信息**: perf(moe_ep): SM90 MXFP4/NVFP4 decode forms, 8-rank defaults, direct output and N8 tile (#10124)

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR optimizes the SM90 pull-style MegaMoE for MXFP4 and NVFP4. It
adds decode-size tactic fields, 8-rank default tactics, direct output
and cached eager launch arguments. It also adds explicit N8 token tiles.
This revision has 14 commits on `main` at `203038c30`.

- **Decode and dispatch.** Layouts that support the new tactics can
select a solo dispatch preamble, early exit, a warpgroup register
budget, a shorter epilogue or alternate count loops. The single-node FP4
protocol uses a tail barrier and parallel count handling. With
rank-deduplicated dispatch, MXFP4 and NVFP4 interleave expert rows
across source ranks, build the route table across dispatch warps, and
can store scale words in parallel. Qwen3.8 uses this path by default at
capacity 8192. INT4 retains the existing route-scatter form for this
change.
- **8-rank defaults.** Qwen3.8, DeepSeek-V4-Pro and DeepSeek-V4-Flash
use defaults keyed by workspace capacity. The NVFP4 table derives from
the MXFP4 table at `nvfp4_kperm=64`, with per-capacity LUT replication
and pull-buffer adjustments. DeepSeek-V4-Pro uses compact N80 at
capacity 512 and takes the shared upstream tactic when a workspace
matches the upstream capacity-128 entry.
- **Host path.** `MoEEpMegaLayer.forward(direct_output=True)` lets the
reduction write into the output buffer and reuses packed launch
arguments. A repeated uncaptured call on the same workspace can reuse
its validated launch plan. Calls with `eplb_routing` take the regular
validation path.
- **Optional MXFP4 addend.** `output_addend` rounds the top-k sum to
BF16, adds the caller tensor and rounds the result again. The
same-stream split tail preserves the sum order and lets `before_reduce`
run between launches. Upstream `TopkReduce(shared_extra=)` adds its term
before the final rounding.
- **N8 token tile.** MXFP4, NVFP4 and INT4 can request an N8 tile
explicitly. The defaults keep their existing tile selections.

Upstream #5374 introduced `fc2_act_scale_k` and the four-chain sum
order. This branch uses the upstream scale configuration and follows the
upstream sum order. The former optional tactic field is withdrawn.
DeepSeek-V4-Pro uses the upstream default scale block of 128. The branch
has also been rebased over the subsequent MegaMoE host API changes in
#10009.

<details><summary>Commits in this revision</summary>

| # | Commit | Subject |
|---:|---|---|
| 1 | `c3cc348f6` | perf(moe_ep): SM90 hybrid FP4 decode forms and split
reduce tail in the pull megakernel |
| 2 | `8aef70cd6` | perf(moe_ep): tactic fields and kept launch
arguments for the SM90 MXFP4/NVFP4 shims |
| 3 | `dc08293b6` | feat(moe_ep): direct output, output addend and a
flat forward path for the SM90 pull backends |
| 4 | `71c15949b` | perf(moe_ep): admit tile 256x32x256 to the SM90 FC2
row store |
| 5 | `76d060130` | perf(moe_ep): 8-rank default tactics and workspace
capacities for SM90 MXFP4/NVFP4 |
| 6 | `c376c7679` | perf(moe_ep): one dispatch protocol for the SM90
MXFP4/NVFP4 megakernels |
| 7 | `eb5675206` | docs(moe_ep): describe the SM90 decode tactic fields
and 8-rank defaults |
| 8 | `3cd694a0d` | perf(moe_ep): back-to-back send-count exchange as an
SM90 tactic field |
| 9 | `88a821698` | fix(moe_ep): address review on the SM90
direct-output host path |
| 10 | `aaf5c5996` | docs(moe_ep): NVFP4 takes the 8-rank default
entries at nvfp4_kperm=64 only |
| 11 | `97fd56359` | docs(moe_ep): name the added SM90 reduce-tail file
in VENDOR.md, state the table clamp |
| 12 | `6fcbeb93b` | fix(moe_ep): keep the SM90 INT4 backend out of the
direct-output path |
| 13 | `e6f14e524` | perf(moe_ep): admit token tile N8 to the SM90
MXFP4/NVFP4/INT4 tactics |
| 14 | `fc2579f21` | perf(moe_ep): stripe and parallelize the SM90
MXFP4/NVFP4 rank-dedup dispatch |

</details>

### Performance against `main` (`b3ebfaa02`)

The tested head is `d39998447`. Across the 78 layer-call points, it is
faster than `main` at 75 points and within the repeat bound at three.

Each layer, captured-routing, and host performance comparison runs all
sides on the same 8×H200 node with SM clocks locked to 1830 MHz. Two
fresh processes per side run in forward and reverse order. The per-point
limits were set before measurement and include run-to-run variation. A
time ratio below 1× means this PR is faster.

**Layer call at 8 ranks.** Each side uses its own default tactic. CUDA
events time the megakernel, top-k reduction and output copy on staged
inputs. Capacity equals tokens per rank. Each process runs two rounds of
50 timed calls per tier, after 10 warm-up calls for each round. A
slowdown must exceed the largest of 0.5 µs, 0.9% of the reference time
and the repeat spread.

| Model and format | Tokens per rank | `main` (µs) | This PR (µs) | This
PR / `main` |
|---|---:|---:|---:|---:|
| DeepSeek-V4-Pro MXFP4 | 8 | 332.08 | 320.92 | 0.966× |
| DeepSeek-V4-Pro MXFP4 | 16 | 436.51 | 429.48 | 0.984× |
| DeepSeek-V4-Pro MXFP4 | 32 | 487.91 | 463.13 | 0.949× |
| DeepSeek-V4-Pro MXFP4 | 64 | 503.28 | 476.20 | 0.946× |
| DeepSeek-V4-Pro MXFP4 | 128 | 558.04 | 551.10 | 0.988× |
| DeepSeek-V4-Pro MXFP4 | 256 | 828.08 | 715.48 | 0.864× |
| DeepSeek-V4-Pro MXFP4 | 512 | 957.39 | 745.95 | 0.779× |
| DeepSeek-V4-Pro MXFP4 | 1024 | 1540.46 | 1338.84 | 0.869× |
| DeepSeek-V4-Pro MXFP4 | 2048 | 2674.68 | 2540.11 | 0.950× |
| DeepSeek-V4-Pro MXFP4 | 4096 | 4992.82 | 4469.38 | 0.895× |
| DeepSeek-V4-Pro MXFP4 | 8192 | 9509.81 | 8388.38 | 0.882× |
| DeepSeek-V4-Pro MXFP4 | 16384 | 18763.62 | 16853.49 | 0.898× |
| DeepSeek-V4-Pro MXFP4 | 32768 | 37555.59 | 33740.84 | 0.898× |
| DeepSeek-V4-Pro NVFP4 | 8 | 354.62 | 335.59 | 0.946× |
| DeepSeek-V4-Pro NVFP4 | 16 | 466.31 | 448.15 | 0.961× |
| DeepSeek-V4-Pro NVFP4 | 32 | 517.56 | 483.03 | 0.933× |
| DeepSeek-V4-Pro NVFP4 | 64 | 527.86 | 495.81 | 0.939× |
| DeepSeek-V4-Pro NVFP4 | 128 | 571.88 | 568.91 | 0.995× |
| DeepSeek-V4-Pro NVFP4 | 256 | 848.54 | 713.94 | 0.841× |
| DeepSeek-V4-Pro NVFP4 | 512 | 973.17 | 749.08 | 0.770× |
| DeepSeek-V4-Pro NVFP4 | 1024 | 1575.42 | 1328.14 | 0.843× |
| DeepSeek-V4-Pro NVFP4 | 2048 | 2716.40 | 2494.47 | 0.918× |
| DeepSeek-V4-Pro NVFP4 | 4096 | 5074.11 | 4458.38 | 0.879× |
| DeepSeek-V4-Pro NVFP4 | 8192 | 9680.14 | 8342.32 | 0.862× |
| DeepSeek-V4-Pro NVFP4 | 16384 | 19281.18 | 16725.92 | 0.867× |
| DeepSeek-V4-Pro NVFP4 | 32768 | 38631.66 | 33468.87 | 0.866× |
| Qwen3.8 MXFP4 | 8 | 91.86 | 77.03 | 0.839× |
| Qwen3.8 MXFP4 | 16 | 101.40 | 86.86 | 0.857× |
| Qwen3.8 MXFP4 | 32 | 106.48 | 92.08 | 0.865× |
| Qwen3.8 MXFP4 | 48 | 109.18 | 95.48 | 0.875× |
| Qwen3.8 MXFP4 | 64 | 110.78 | 97.44 | 0.880× |
| Qwen3.8 MXFP4 | 128 | 116.65 | 106.03 | 0.909× |
| Qwen3.8 MXFP4 | 160 | 138.80 | 110.55 | 0.796× |
| Qwen3.8 MXFP4 | 256 | 175.36 | 150.04 | 0.856× |
| Qwen3.8 MXFP4 | 512 | 246.25 | 236.18 | 0.959× |
| Qwen3.8 MXFP4 | 1024 | 391.07 | 346.80 | 0.887× |
| Qwen3.8 MXFP4 | 2048 | 736.44 | 595.11 | 0.808× |
| Qwen3.8 MXFP4 | 4096 | 1405.73 | 1099.22 | 0.782× |
| Qwen3.8 MXFP4 | 8192 | 2755.70 | 2111.56 | 0.766× |
| Qwen3.8 NVFP4 | 8 | 92.83 | 77.72 | 0.837× |
| Qwen3.8 NVFP4 | 16 | 104.02 | 87.69 | 0.843× |
| Qwen3.8 NVFP4 | 32 | 110.01 | 93.19 | 0.847× |
| Qwen3.8 NVFP4 | 48 | 111.37 | 97.11 | 0.872× |
| Qwen3.8 NVFP4 | 64 | 112.40 | 100.91 | 0.898× |
| Qwen3.8 NVFP4 | 128 | 119.24 | 103.74 | 0.870× |
| Qwen3.8 NVFP4 | 160 | 140.10 | 108.48 | 0.774× |
| Qwen3.8 NVFP4 | 256 | 178.64 | 151.80 | 0.850× |
| Qwen3.8 NVFP4 | 512 | 250.85 | 238.48 | 0.951× |
| Qwen3.8 NVFP4 | 1024 | 400.36 | 362.31 | 0.905× |
| Qwen3.8 NVFP4 | 2048 | 755.16 | 592.75 | 0.785× |
| Qwen3.8 NVFP4 | 4096 | 1439.18 | 1096.09 | 0.762× |
| Qwen3.8 NVFP4 | 8192 | 2819.58 | 2105.20 | 0.747× |
| DeepSeek-V4-Flash MXFP4 | 8 | 163.76 | 156.64 | 0.957× |
| DeepSeek-V4-Flash MXFP4 | 16 | 168.26 | 159.92 | 0.950× |
| DeepSeek-V4-Flash MXFP4 | 32 | 170.66 | 161.10 | 0.944× |
| DeepSeek-V4-Flash MXFP4 | 48 | 178.65 | 174.52 | 0.977× |
| DeepSeek-V4-Flash MXFP4 | 64 | 200.82 | 175.02 | 0.872× |
| DeepSeek-V4-Flash MXFP4 | 128 | 275.26 | 180.23 | 0.655× |
| DeepSeek-V4-Flash MXFP4 | 160 | 260.84 | 220.70 | 0.846× |
| DeepSeek-V4-Flash MXFP4 | 256 | 323.97 | 227.58 | 0.702× |
| DeepSeek-V4-Flash MXFP4 | 512 | 394.88 | 394.20 | 0.998× |
| DeepSeek-V4-Flash MXFP4 | 1024 | 586.50 | 582.46 | 0.993× |
| DeepSeek-V4-Flash MXFP4 | 2048 | 1080.00 | 993.90 | 0.920× |
| DeepSeek-V4-Flash MXFP4 | 4096 | 2072.70 | 1908.64 | 0.921× |
| DeepSeek-V4-Flash MXFP4 | 8192 | 4074.30 | 3720.82 | 0.913× |
| DeepSeek-V4-Flash NVFP4 | 8 | 165.40 | 154.20 | 0.932× |
| DeepSeek-V4-Flash NVFP4 | 16 | 170.26 | 159.31 | 0.936× |
| DeepSeek-V4-Flash NVFP4 | 32 | 176.94 | 160.45 | 0.907× |
| DeepSeek-V4-Flash NVFP4 | 48 | 181.64 | 174.23 | 0.959× |
| DeepSeek-V4-Flash NVFP4 | 64 | 205.49 | 172.90 | 0.841× |
| DeepSeek-V4-Flash NVFP4 | 128 | 277.80 | 178.54 | 0.643× |
| DeepSeek-V4-Flash NVFP4 | 160 | 268.69 | 219.30 | 0.816× |
| DeepSeek-V4-Flash NVFP4 | 256 | 333.92 | 228.67 | 0.685× |
| DeepSeek-V4-Flash NVFP4 | 512 | 394.67 | 385.80 | 0.978× |
| DeepSeek-V4-Flash NVFP4 | 1024 | 584.93 | 568.47 | 0.972× |
| DeepSeek-V4-Flash NVFP4 | 2048 | 1072.86 | 951.13 | 0.887× |
| DeepSeek-V4-Flash NVFP4 | 4096 | 2068.27 | 1822.27 | 0.881× |
| DeepSeek-V4-Flash NVFP4 | 8192 | 4062.35 | 3554.73 | 0.875× |

**Captured routing at 8 ranks.** Qwen3.8 uses captured routing from
layers 0, 19 and 46 at workspace capacity 8192. DeepSeek-V4-Pro uses six
layer-60 captures from 96 to 384 rows per rank. Capacity selections
follow each branch's routing policy. Each process times four rounds of
200 CUDA graph replays and checks the default tactic against its
reference on every rank. A slowdown must exceed the largest of 0.5 µs,
0.7% of the reference time, the repeat spread and in-process reference
variation.

| Model and format | Capture and rows per rank | Capacity (`main` / this
PR) | `main` (µs) | This PR (µs) | This PR / `main` |
|---|---|---|---:|---:|---:|
| Qwen3.8 MXFP4 | L0 sample 0, 8192 rows | 8192 / 8192 | 3426.032 |
2577.888 | 0.752× |
| Qwen3.8 MXFP4 | L19 sample 0, 8192 rows | 8192 / 8192 | 4681.080 |
3400.024 | 0.726× |
| Qwen3.8 MXFP4 | L46 sample 0, 8192 rows | 8192 / 8192 | 7223.160 |
5254.792 | 0.727× |
| Qwen3.8 NVFP4 | L0 sample 0, 8192 rows | 8192 / 8192 | 3558.136 |
2593.272 | 0.729× |
| Qwen3.8 NVFP4 | L19 sample 0, 8192 rows | 8192 / 8192 | 4878.656 |
3405.424 | 0.698× |
| Qwen3.8 NVFP4 | L46 sample 0, 8192 rows | 8192 / 8192 | 7616.800 |
5273.512 | 0.692× |
| DeepSeek-V4-Pro MXFP4 | L60 sample 0, 96 rows | 256 / 512 | 838.856 |
681.456 | 0.812× |
| DeepSeek-V4-Pro MXFP4 | L60 sample 1, 128 rows | 256 / 512 | 1042.264
| 748.592 | 0.718× |
| DeepSeek-V4-Pro MXFP4 | L60 sample 2, 192 rows | 256 / 512 | 1374.352
| 944.592 | 0.687× |
| DeepSeek-V4-Pro MXFP4 | L60 sample 3, 256 rows | 256 / 512 | 1690.872
| 1110.424 | 0.657× |
| DeepSeek-V4-Pro MXFP4 | L60 sample 4, 320 rows | 512 / 512 | 1424.640
| 1337.832 | 0.939× |
| DeepSeek-V4-Pro MXFP4 | L60 sample 5, 384 rows | 512 / 512 | 1636.080
| 1511.304 | 0.924× |
| DeepSeek-V4-Pro NVFP4 | L60 sample 0, 96 rows | 256 / 512 | 877.160 |
678.928 | 0.774× |
| DeepSeek-V4-Pro NVFP4 | L60 sample 1, 128 rows | 256 / 512 | 1091.312
| 746.336 | 0.684× |
| DeepSeek-V4-Pro NVFP4 | L60 sample 2, 192 rows | 256 / 512 | 1441.528
| 942.904 | 0.654× |
| DeepSeek-V4-Pro NVFP4 | L60 sample 3, 256 rows | 256 / 512 | 1771.960
| 1107.016 | 0.625× |
| DeepSeek-V4-Pro NVFP4 | L60 sample 4, 320 rows | 512 / 512 | 1476.744
| 1332.320 | 0.902× |
| DeepSeek-V4-Pro NVFP4 | L60 sample 5, 384 rows | 512 / 512 | 1694.872
| 1507.224 | 0.889× |

The candidate is faster than `main` at all 18 captured points. Against
the previous head, it is faster at 14 points and within the repeat bound
at four. At capacity 8192, enabling Qwen3.8 rank deduplication within
this revision produces a 1.106–1.121× speedup in MXFP4 and a
1.097–1.110× speedup in NVFP4.

**Host path.** CPU wall-clock time per eager forward, measured on the
plain path and on repeated `direct_output=True` calls with one
workspace. The binding comparisons are plain against plain on `main` and
direct output against direct output on the previous head. A slowdown
must exceed the largest of 0.5 µs, 2% of the reference time and the
repeat spread.

| Model and format | Capacity / rows per rank | `main`, plain (µs) |
This PR, plain (µs) | This PR, direct (µs) |
|---|---|---:|---:|---:|
| DeepSeek-V4-Pro MXFP4 | 1 / 1 | 59.12 | 59.70 | 47.95 |
| DeepSeek-V4-Pro MXFP4 | 64 / 32 | 59.48 | 60.35 | 48.55 |
| Qwen3.8 MXFP4 | 32 / 32 | 69.33 | 69.85 | 47.98 |
| DeepSeek-V4-Pro NVFP4 | 64 / 32 | 79.46 | 80.24 | 48.58 |

<details><summary>Absolute timing against the previous head
(`e72d0f84d`)</summary>

DeepSeek-V4-Pro uses a scale block of 64 on the previous head and 128
here. For the MXFP4 comparison the previous head additionally runs its
optional 128 setting where the report supplies that arm. The NVFP4
comparison uses the previous head's 64 setting. For prefill output
throughput, a throughput ratio above 1× means this PR is faster.

Three synthetic Qwen3.8 points exceeded the previous-head slowdown
bound. MXFP4 took 595.11 µs versus 582.17 µs at 2048 tokens per rank
(+2.22%) and 1099.22 µs versus 1087.88 µs at 4096 (+1.04%). NVFP4 took
592.75 µs versus 587.07 µs at 2048 (+0.97%). The same points took
19.19%, 21.80%, and 21.51% less time than `main`, respectively. These
measurements allocated dedicated workspaces with capacity equal to the
token count. The vLLM serving configuration uses its default 8192-row
workspace when the largest batch across ranks exceeds 1024 rows. At 8192
live rows, all six captured Qwen3.8 measurements were within the repeat
bound or faster than the previous head.

| Measurement | Model and format | Capacity / rows or serving tier |
Previous head | This PR | This PR / previous head |
|---|---|---|---:|---:|---:|
| Layer call | DeepSeek-V4-Pro MXFP4 | 8 | 326.15 µs | 320.92 µs |
0.984× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 8 (scale 128 on both) | 324.70 µs
| 320.92 µs | 0.988× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 16 | 434.49 µs | 429.48 µs |
0.988× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 16 (scale 128 on both) | 433.13
µs | 429.48 µs | 0.992× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 32 | 469.82 µs | 463.13 µs |
0.986× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 32 (scale 128 on both) | 468.02
µs | 463.13 µs | 0.990× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 64 | 485.08 µs | 476.20 µs |
0.982× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 64 (scale 128 on both) | 479.69
µs | 476.20 µs | 0.993× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 128 | 712.65 µs | 551.10 µs |
0.773× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 128 (scale 128 on both) | 705.45
µs | 551.10 µs | 0.781× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 256 | 731.12 µs | 715.48 µs |
0.979× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 256 (scale 128 on both) | 721.25
µs | 715.48 µs | 0.992× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 512 | 765.66 µs | 745.95 µs |
0.974× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 512 (scale 128 on both) | 747.26
µs | 745.95 µs | 0.998× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 1024 | 1395.76 µs | 1338.84 µs |
0.959× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 1024 (scale 128 on both) |
1351.19 µs | 1338.84 µs | 0.991× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 2048 | 2677.20 µs | 2540.11 µs |
0.949× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 2048 (scale 128 on both) |
2563.32 µs | 2540.11 µs | 0.991× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 4096 | 4668.55 µs | 4469.38 µs |
0.957× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 4096 (scale 128 on both) |
4538.65 µs | 4469.38 µs | 0.985× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 8192 | 8746.13 µs | 8388.38 µs |
0.959× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 8192 (scale 128 on both) |
8508.44 µs | 8388.38 µs | 0.986× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 16384 | 17490.93 µs | 16853.49 µs
| 0.964× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 16384 (scale 128 on both) |
17035.07 µs | 16853.49 µs | 0.989× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 32768 | 35080.71 µs | 33740.84 µs
| 0.962× |
| Layer call | DeepSeek-V4-Pro MXFP4 | 32768 (scale 128 on both) |
34133.62 µs | 33740.84 µs | 0.988× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 8 | 345.24 µs | 335.59 µs |
0.972× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 16 | 456.54 µs | 448.15 µs |
0.982× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 32 | 494.78 µs | 483.03 µs |
0.976× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 64 | 506.78 µs | 495.81 µs |
0.978× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 128 | 718.12 µs | 568.91 µs |
0.792× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 256 | 740.98 µs | 713.94 µs |
0.964× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 512 | 771.15 µs | 749.08 µs |
0.971× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 1024 | 1397.58 µs | 1328.14 µs |
0.950× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 2048 | 2658.21 µs | 2494.47 µs |
0.938× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 4096 | 4690.96 µs | 4458.38 µs |
0.950× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 8192 | 8833.58 µs | 8342.32 µs |
0.944× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 16384 | 17712.78 µs | 16725.92 µs
| 0.944× |
| Layer call | DeepSeek-V4-Pro NVFP4 | 32768 | 35486.28 µs | 33468.87 µs
| 0.943× |
| Layer call | Qwen3.8 MXFP4 | 8 | 78.24 µs | 77.03 µs | 0.985× |
| Layer call | Qwen3.8 MXFP4 | 16 | 87.88 µs | 86.86 µs | 0.988× |
| Layer call | Qwen3.8 MXFP4 | 32 | 93.88 µs | 92.08 µs | 0.981× |
| Layer call | Qwen3.8 MXFP4 | 48 | 95.16 µs | 95.48 µs | 1.003× |
| Layer call | Qwen3.8 MXFP4 | 64 | 97.52 µs | 97.44 µs | 0.999× |
| Layer call | Qwen3.8 MXFP4 | 128 | 105.75 µs | 106.03 µs | 1.003× |
| Layer call | Qwen3.8 MXFP4 | 160 | 110.12 µs | 110.55 µs | 1.004× |
| Layer call | Qwen3.8 MXFP4 | 256 | 149.50 µs | 150.04 µs | 1.004× |
| Layer call | Qwen3.8 MXFP4 | 512 | 235.05 µs | 236.18 µs | 1.005× |
| Layer call | Qwen3.8 MXFP4 | 1024 | 346.16 µs | 346.80 µs | 1.002× |
| Layer call | Qwen3.8 MXFP4 | 2048 | 582.17 µs | 595.11 µs | 1.022× |
| Layer call | Qwen3.8 MXFP4 | 4096 | 1087.88 µs | 1099.22 µs | 1.010× |
| Layer call | Qwen3.8 MXFP4 | 8192 | 2109.06 µs | 2111.56 µs | 1.001× |
| Layer call | Qwen3.8 NVFP4 | 8 | 81.62 µs | 77.72 µs | 0.952× |
| Layer call | Qwen3.8 NVFP4 | 16 | 93.01 µs | 87.69 µs | 0.943× |
| Layer call | Qwen3.8 NVFP4 | 32 | 97.89 µs | 93.19 µs | 0.952× |
| Layer call | Qwen3.8 NVFP4 | 48 | 99.40 µs | 97.11 µs | 0.977× |
| Layer call | Qwen3.8 NVFP4 | 64 | 102.65 µs | 100.91 µs | 0.983× |
| Layer call | Qwen3.8 NVFP4 | 128 | 106.05 µs | 103.74 µs | 0.978× |
| Layer call | Qwen3.8 NVFP4 | 160 | 110.45 µs | 108.48 µs | 0.982× |
| Layer call | Qwen3.8 NVFP4 | 256 | 153.25 µs | 151.80 µs | 0.991× |
| Layer call | Qwen3.8 NVFP4 | 512 | 240.57 µs | 238.48 µs | 0.991× |
| Layer call | Qwen3.8 NVFP4 | 1024 | 361.82 µs | 362.31 µs | 1.001× |
| Layer call | Qwen3.8 NVFP4 | 2048 | 587.07 µs | 592.75 µs | 1.010× |
| Layer call | Qwen3.8 NVFP4 | 4096 | 1100.28 µs | 1096.09 µs | 0.996× |
| Layer call | Qwen3.8 NVFP4 | 8192 | 2129.94 µs | 2105.20 µs | 0.988× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 8 | 159.33 µs | 156.64 µs |
0.983× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 16 | 162.69 µs | 159.92 µs |
0.983× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 32 | 163.25 µs | 161.10 µs |
0.987× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 48 | 176.96 µs | 174.52 µs |
0.986× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 64 | 174.40 µs | 175.02 µs |
1.004× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 128 | 181.04 µs | 180.23 µs |
0.996× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 160 | 219.98 µs | 220.70 µs |
1.003× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 256 | 228.15 µs | 227.58 µs |
0.998× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 512 | 394.04 µs | 394.20 µs |
1.000× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 1024 | 581.19 µs | 582.46 µs |
1.002× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 2048 | 993.02 µs | 993.90 µs |
1.001× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 4096 | 1910.22 µs | 1908.64 µs
| 0.999× |
| Layer call | DeepSeek-V4-Flash MXFP4 | 8192 | 3723.34 µs | 3720.82 µs
| 0.999× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 8 | 159.06 µs | 154.20 µs |
0.969× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 16 | 161.88 µs | 159.31 µs |
0.984× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 32 | 164.06 µs | 160.45 µs |
0.978× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 48 | 174.10 µs | 174.23 µs |
1.001× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 64 | 175.48 µs | 172.90 µs |
0.985× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 128 | 180.42 µs | 178.54 µs |
0.990× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 160 | 219.42 µs | 219.30 µs |
0.999× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 256 | 229.70 µs | 228.67 µs |
0.995× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 512 | 394.84 µs | 385.80 µs |
0.977× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 1024 | 580.70 µs | 568.47 µs |
0.979× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 2048 | 983.61 µs | 951.13 µs |
0.967× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 4096 | 1881.14 µs | 1822.27 µs
| 0.969× |
| Layer call | DeepSeek-V4-Flash NVFP4 | 8192 | 3670.86 µs | 3554.73 µs
| 0.968× |
| Captured routing | Qwen3.8 MXFP4 | L0 sample 0, 8192 rows (8192 /
8192) | 2595.384 µs | 2577.888 µs | 0.993× |
| Captured routing | Qwen3.8 MXFP4 | L19 sample 0, 8192 rows (8192 /
8192) | 3398.400 µs | 3400.024 µs | 1.000× |
| Captured routing | Qwen3.8 MXFP4 | L46 sample 0, 8192 rows (8192 /
8192) | 5339.088 µs | 5254.792 µs | 0.984× |
| Captured routing | Qwen3.8 NVFP4 | L0 sample 0, 8192 rows (8192 /
8192) | 2610.232 µs | 2593.272 µs | 0.994× |
| Captured routing | Qwen3.8 NVFP4 | L19 sample 0, 8192 rows (8192 /
8192) | 3423.120 µs | 3405.424 µs | 0.995× |
| Captured routing | Qwen3.8 NVFP4 | L46 sample 0, 8192 rows (8192 /
8192) | 5376.088 µs | 5273.512 µs | 0.981× |
| Captured routing | DeepSeek-V4-Pro MXFP4 | L60 sample 0, 96 rows (512
/ 512) | 702.656 µs | 681.456 µs | 0.970× |
| Captured routing | DeepSeek-V4-Pro MXFP4 | L60 sample 1, 128 rows (512
/ 512) | 772.032 µs | 748.592 µs | 0.970× |
| Captured routing | DeepSeek-V4-Pro MXFP4 | L60 sample 2, 192 rows (512
/ 512) | 978.720 µs | 944.592 µs | 0.965× |
| Captured routing | DeepSeek-V4-Pro MXFP4 | L60 sample 3, 256 rows (512
/ 512) | 1159.968 µs | 1110.424 µs | 0.957× |
| Captured routing | DeepSeek-V4-Pro MXFP4 | L60 sample 4, 320 rows (512
/ 512) | 1399.808 µs | 1337.832 µs | 0.956× |
| Captured routing | DeepSeek-V4-Pro MXFP4 | L60 sample 5, 384 rows (512
/ 512) | 1585.848 µs | 1511.304 µs | 0.953× |
| Captured routing | DeepSeek-V4-Pro NVFP4 | L60 sample 0, 96 rows (512
/ 512) | 717.240 µs | 678.928 µs | 0.947× |
| Captured routing | DeepSeek-V4-Pro NVFP4 | L60 sample 1, 128 rows (512
/ 512) | 786.208 µs | 746.336 µs | 0.949× |
| Captured routing | DeepSeek-V4-Pro NVFP4 | L60 sample 2, 192 rows (512
/ 512) | 997.272 µs | 942.904 µs | 0.945× |
| Captured routing | DeepSeek-V4-Pro NVFP4 | L60 sample 3, 256 rows (512
/ 512) | 1178.488 µs | 1107.016 µs | 0.939× |
| Captured routing | DeepSeek-V4-Pro NVFP4 | L60 sample 4, 320 rows (512
/ 512) | 1421.840 µs | 1332.320 µs | 0.937× |
| Captured routing | DeepSeek-V4-Pro NVFP4 | L60 sample 5, 384 rows (512
/ 512) | 1612.360 µs | 1507.224 µs | 0.935× |
| Host forward, plain | DeepSeek-V4-Pro MXFP4 | 1 / 1 | 113.56 µs |
59.70 µs | 0.526× |
| Host forward, direct | DeepSeek-V4-Pro MXFP4 | 1 / 1 | 47.73 µs |
47.95 µs | 1.005× |
| Host forward, plain | DeepSeek-V4-Pro MXFP4 | 64 / 32 | 114.62 µs |
60.35 µs | 0.527× |
| Host forward, direct | DeepSeek-V4-Pro MXFP4 | 64 / 32 | 48.27 µs |
48.55 µs | 1.006× |
| Host forward, plain | Qwen3.8 MXFP4 | 32 / 32 | 126.38 µs | 69.85 µs |
0.553× |
| Host forward, direct | Qwen3.8 MXFP4 | 32 / 32 | 48.33 µs | 47.98 µs |
0.993× |
| Host forward, plain | DeepSeek-V4-Pro NVFP4 | 64 / 32 | 140.88 µs |
80.24 µs | 0.570× |
| Host forward, direct | DeepSeek-V4-Pro NVFP4 | 64 / 32 | 49.06 µs |
48.58 µs | 0.990× |
| Median ITL | DeepSeek-V4-Pro MXFP4 | concurrency 8 | 14.9750 ms |
14.8150 ms | 0.989× |
| Median ITL | DeepSeek-V4-Pro MXFP4 | concurrency 128 | 32.1500 ms |
31.7050 ms | 0.986× |
| Server prefill | DeepSeek-V4-Pro MXFP4 | input length 1024 | 78.6600
ms | 77.5900 ms | 0.986× |
| Median TTFT | DeepSeek-V4-Pro MXFP4 | input length 1024 | 87.1800 ms |
85.9500 ms | 0.986× |
| Server prefill | DeepSeek-V4-Pro MXFP4 | input length 2048 | 126.2600
ms | 124.3900 ms | 0.985× |
| Median TTFT | DeepSeek-V4-Pro MXFP4 | input length 2048 | 138.1100 ms
| 136.2200 ms | 0.986× |
| Server prefill | DeepSeek-V4-Pro MXFP4 | input length 4088 | 205.8900
ms | 202.5000 ms | 0.984× |
| Median TTFT | DeepSeek-V4-Pro MXFP4 | input length 4088 | 224.9400 ms
| 219.7200 ms | 0.977× |
| Median ITL | DeepSeek-V4-Pro NVFP4 | concurrency 8 | 15.1750 ms |
14.9850 ms | 0.987× |
| Median ITL | DeepSeek-V4-Pro NVFP4 | concurrency 128 | 32.0450 ms |
31.9350 ms | 0.997× |
| Server prefill | DeepSeek-V4-Pro NVFP4 | input length 1024 | 79.1000
ms | 77.6900 ms | 0.982× |
| Median TTFT | DeepSeek-V4-Pro NVFP4 | input length 1024 | 87.8400 ms |
86.0200 ms | 0.979× |
| Server prefill | DeepSeek-V4-Pro NVFP4 | input length 2048 | 127.6800
ms | 125.4100 ms | 0.982× |
| Median TTFT | DeepSeek-V4-Pro NVFP4 | input length 2048 | 139.7100 ms
| 137.0900 ms | 0.981× |
| Server prefill | DeepSeek-V4-Pro NVFP4 | input length 4088 | 207.9900
ms | 204.2000 ms | 0.982× |
| Median TTFT | DeepSeek-V4-Pro NVFP4 | input length 4088 | 226.7600 ms
| 222.8100 ms | 0.983× |
| Median ITL | Qwen3.8 MXFP4 | concurrency 200 | 11.4150 ms | 11.3250 ms
| 0.992× |
| Median ITL | Qwen3.8 MXFP4 | concurrency 1120 | 22.8550 ms | 22.8950
ms | 1.002× |
| Output throughput | Qwen3.8 MXFP4 | concurrency 16, input length 8100
| 120.6100 tok/s | 126.2700 tok/s | 1.047× (higher is better) |
| Median ITL | Qwen3.8 NVFP4 | concurrency 200 | 11.6200 ms | 11.4200 ms
| 0.983× |
| Median ITL | Qwen3.8 NVFP4 | concurrency 1120 | 23.0850 ms | 23.1000
ms | 1.001× |
| Output throughput | Qwen3.8 NVFP4 | concurrency 16, input length 8100
| 124.0800 tok/s | 124.0000 tok/s | 0.999× (higher is better) |

</details>

**End-to-end vLLM serving.** The four same-node groups cover
DeepSeek-V4-Pro and Qwen3.8 in MXFP4 and NVFP4. We start all three
FlashInfer revisions on the same node for each model and format and
reset the GPU clock settings before each start. The fixed slowdown
limits are 0.10 ms for inter-token latency, 0.30 ms for first-token and
server prefill latency, and 2% for prefill-heavy output throughput.
Near-bound cases use a second round in reverse start order on the same
node.

All seven prompts use the same input token counts across revisions.
DeepSeek-V4-Pro requires identical full responses between this PR and
`main`, and all three revisions must begin each answer with 42. For
Qwen3.8, all three revisions must return the same answer of 42 on three
short prompts and produce at least eight characters of reasoning after
the `<think>` marker on all four long prompts. The test also records
full-response match counts.

- **DeepSeek-V4-Pro MXFP4.** This PR / `main` — Median ITL at
concurrency 8 14.8150 vs 16.5450 ms, Median ITL at concurrency 128
31.7050 vs 33.9800 ms, Server prefill at input length 1024 77.5900 vs
80.7500 ms, Median TTFT at input length 1024 85.9500 vs 89.5800 ms,
Server prefill at input length 2048 124.3900 vs 126.2000 ms, Median TTFT
at input length 2048 136.2200 vs 138.4200 ms, Server prefill at input
length 4088 202.5000 vs 208.9600 ms, Median TTFT at input length 4088
219.7200 vs 227.3300 ms. All three revisions passed the response and
input token checks. The candidate's full text matched `main` for 7/7
prompts and the previous head for 1/7 prompts.
- **DeepSeek-V4-Pro NVFP4.** This PR / `main` — Median ITL at
concurrency 8 14.9850 vs 16.7850 ms, Median ITL at concurrency 128
31.9350 vs 34.2400 ms, Server prefill at input length 1024 77.6900 vs
82.5900 ms, Median TTFT at input length 1024 86.0200 vs 91.1800 ms,
Server prefill at input length 2048 125.4100 vs 127.9000 ms, Median TTFT
at input length 2048 137.0900 vs 139.9000 ms, Server prefill at input
length 4088 204.2000 vs 211.6300 ms, Median TTFT at input length 4088
222.8100 vs 230.2400 ms. All three revisions passed the response and
input token checks. The candidate's full text matched `main` for 7/7
prompts and the previous head for 2/7 prompts.
- **Qwen3.8 MXFP4.** This PR / `main` — Median ITL at concurrency 200
11.3250 vs 12.4550 ms, Median ITL at concurrency 1120 22.8950 vs 23.8950
ms, Output throughput at concurrency 16, input length 8100 126.2700 vs
116.8800 tok/s. All three revisions passed the response and input token
checks. The candidate's full text matched `main` for 7/7 prompts and the
previous head for 6/7 prompts.
- **Qwen3.8 NVFP4.** This PR / `main` — Median ITL at concurrency 200
11.4200 vs 12.5700 ms, Median ITL at concurrency 1120 23.1000 vs 24.0200
ms, Output throughput at concurrency 16, input length 8100 124.0000 vs
117.5300 tok/s. All three revisions passed the response and input token
checks. The candidate's full text matched `main` for 6/7 prompts and the
previous head for 5/7 prompts.

### Validation

The rebase only resolves the `mega_layer.py` conflict with #10154, and
all SM90 GPU and end-to-end results were measured with equivalent SM90
code at `d39998447` against `main` at `b3ebfaa02`.

- Official hooks on each commit, including Ruff and package-wide mypy.
The export manifest matches throughout the series.
- `tests/cpu/moe_ep` reported 208 passes and two built-wheel skips. The
CPU-runnable `tests/moe_ep` checks reported 111 passes and 48
Hopper-only skips. Exact-head FP8 CPU compilation produced 24
byte-identical PTX, compilation-key and configuration comparisons
against `main`.
- Targeted GPU validations passed on H200. The host gate covered 14
cells. The SM90 MXFP4/NVFP4 test groups passed 76 checks and the
FP8/BF16 groups passed 126, with no failures or skips. The INT4
conversion, reference and four-rank tests passed, along with five
explicit INT4 N8 cases and their control.
- Byte checks found zero differences across 300,000 launches in the
stress gate, 108,000 in the DeepSeek-V4-Pro gate and 66,000 across seven
four-rank and four two-rank cells. The Qwen3.8 default-workspace probes
covered six capacities per format and 72,000 launches each. Captured
Qwen3.8 and DeepSeek-V4-Flash routes covered both FP4 formats at
capacity 8192, with zero differences over 30,000 launches.
- With rank deduplication on and off, the Qwen3.8 MXFP4 and NVFP4 tests
compared 744,326,400 output rows across 12 unequal-rank vectors and two
controls, with zero differences or rejected launches. Every rank used a
launch extent of 8192 while its live row count varied.

## 🔍 Related Issues

- Builds on #10117, #9769, #5374, #9320, #10009 and #10024.
- Related serving integration: vllm-project/vllm#70629.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit`.
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I ran the repository hooks on each commit's changes and ran the
package-wide mypy hook.

## 🧪 Tests

- [ ] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/moe_ep
tests/moe_ep/test_provider_package.py
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_nvfp4_mega_multirank.py
tests/moe_ep/test_sm90_int4_conversion.py
tests/moe_ep/test_sm90_pull_int4_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_sm90_pull_int4_mega_multirank.py
tests/moe_ep/test_sm90_pull_fp8_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_sm90_pull_fp8_mega_multirank.py
tests/moe_ep/test_sm90_pull_bf16_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_sm90_pull_bf16_mega_multirank.py`


### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: Hopper SM90a. Use four NVLink-connected GPUs for the
multi-rank CI targets.
- CUDA Toolkit: Use CUDA 13 with SM90a code generation and a CUDA 13
PyTorch build. The SM90 test JIT used `nvcc` 13.2.86 and the test
container used PyTorch 2.14.0+cu130.
- Environment variables: None for enabling the backend under test.
Single-node multi-rank tests use NVSHMEM's local transport.
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl[cu13]>=4.8.0` and the CUDA 13 NVSHMEM
Python bindings and runtime. The validated versions were CUTLASS DSL
4.8.0, `nvshmem4py-cu13==0.4.1` and `nvidia-nvshmem-cu13==3.4.5`. The
CPU compilation comparison used CUTLASS DSL 4.8.0.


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

The MXFP4 and NVFP4 split reduce tails replay packed execution arguments
under the same launch-cache contract as the Hopper FP8 path.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4877
- **最后更新**: 2026-12-07T07:49:44Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: William Lin

## AI分析总结

# FastVideo 仓库分析：`[585fd84]` 提交

## 1. 主要更新类型

**重构（Refactor）** — 本次提交是一次代码仓库架构层面的重大重组，将 `apps/` 目录从 FastVideo 主仓库中剥离，迁移到独立的 `fastvideo-apps` 仓库中。

---

## 2. 关键变更点及与项目整体方向的关系

- **模块解耦**：将应用层代码从核心框架中分离，遵循"核心库 + 应用"的分层架构理念，与 FastVideo 作为高性能视频生成框架的定位一致。
- **独立仓库化**：`fastvideo-apps` 作为独立仓库承载各类 demo、应用示例和实验性代码，使主仓库专注于推理引擎、模型优化和核心性能。
- **与 README 生态呼应**：README 中已列出多个关联项目（Dreamverse Harness、Uniserve 等），本次拆分进一步强化了 FastVideo 围绕核心能力构建多仓库协作生态的战略方向。

---

## 3. 对项目的影响和潜在意义

- **主仓库瘦身**：FastVideo 主仓库将更聚焦于核心代码路径，降低维护复杂度，加快 CI/CD 速度，也便于贡献者快速理解项目核心。
- **独立演进**：`fastvideo-apps` 可以独立迭代版本、响应社区反馈，不影响主仓库稳定性。
- **对下游用户的影响**：依赖 `apps/` 目录的开发者需要迁移引用路径或更新依赖，属于一次需要社区配合的 breaking change。
- **生态扩展**：这种模块化拆分模式为未来更多子项目（如社区贡献的特定模型集成、特定场景的优化版本）提供了灵活的组织方式。

---

## 4. 值得关注的技术点

- **拆分策略**：如何在拆分过程中保留 git 历史、处理文件迁移中的权限和归属问题，体现了团队对开源项目治理的成熟度。
- **主仓库的清理范围**：`apps/` 中是否包含被其他模块引用的共享工具或配置，拆除后是否需要在主仓库中保留必要的桥接代码。
- **PR 编号 #2141** 说明该项目社区活跃度较高，重构类 PR 能够在较早阶段就被提出并合并，团队执行力强。

---

## 5. 基于项目背景对项目发展的影响

FastVideo 作为 hao-ai-lab 推出的高性能视频生成框架，正处于快速扩张期，README 中已有多条外部链接指向配套项目（Documentation、Cookbook、Dreamverse Harness、Uniserve 等）。本次 `apps/` 拆分进一步印证了项目的战略：**以轻量核心库为锚点，围绕其构建多仓库协作生态**。

这种架构演进使得 FastVideo 主仓库能够专注于推理加速、模型兼容性、分布式调度等核心能力的持续优化，而应用层的丰富度和实验性则由 `fastvideo-apps` 独立承载。整体而言，这次重构是项目从"单体仓库"向"生态化、模块化"迈进的标志性一步，有助于吸引更多开发者在各自关注的领域（模型、应用、服务）进行贡献。

## 详细提交记录

### [585fd84](https://github.com/hao-ai-lab/FastVideo/commit/585fd84bf20f7b02272a9f82e414660df013dcd2)

- **作者**: William Lin
- **时间**: 2026-12-07T06:11:25Z
- **提交信息**: [refactor] Extract apps/ into standalone fastvideo-apps repository (#2141)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35065
- **最后更新**: 2026-12-08T07:28:41Z

## 提交统计

- **昨日提交总数**: 9
- **提交者数量**: 8
- **主要提交者**: Alexander Ivanov, equilibrium, Hsu, Chan Fu

## AI分析总结

# HuggingFace Diffusers 昨日提交分析

## 一、主要更新类型分布

- **功能新增**（1项）：新增 `diffusers serve` CLI 命令，支持远程推理和上下文并行服务
- **Bug修复**（3项）：LTX-2 分设备流水线修复、Kandinsky 6 CPU offload 修复、Wan 测试标记调整
- **性能优化**（1项）：群组卸载复用固定暂存缓冲区，优化流式低内存卸载
- **重构**（2项）：LoRA 元数据共享辅助函数、MochiPipeline 废弃
- **文档更新**（2项）：KVAE-Audio-Stereo 支持说明、文档链接修复

## 二、关键变更与项目方向的关系

- **`diffusers serve` CLI** 是本轮最大亮点，将库从"推理SDK"拓展为"可部署服务"，与 Hugging Face 的模型托管生态（HF Jobs）打通，体现了项目向工程化、服务化演进的趋势
- **LTX-2 分设备修复** 延续了项目对混合设备（CPU+GPU）推理的持续支持，与 #14739 建立的通用分设备测试框架保持一致
- **MochiPipeline 废弃** 表明项目在持续清理过时管线，维护API面整洁，符合成熟开源库的治理策略
- **群组卸载优化** 回应了大模型用户对显存/内存效率的核心诉求，是 diffusers 区别于其他推理库的关键竞争力

## 三、对项目的影响和潜在意义

- serve CLI 的引入标志着 diffusers 开始具备"推理即服务"的能力，可显著降低用户部署门槛
- 分设备修复提升了 LTX-2 在受限硬件上的可用性，扩大了模型的部署场景
- 废弃 MochiPipeline 有助于减少维护负担，但可能对存量用户造成影响
- LoRA 共享辅助函数的提取为后续多后端/多格式的 LoRA 支持奠定了基础

## 四、值得关注的技术点

- `SplitDeviceTesterMixin` 使分设备测试可配置化，每个测试类显式声明哪些组件放在加速器上，测试意图更清晰
- 群组卸载中固定（pinned）缓冲区的复用策略，涉及混合数据类型的暂存，需要精确管理内存生命周期
- serve 模块经历了多轮审查迭代（移除 SGLang/vLLM 后端、合并模块、简化manifest推导），体现了对精简API的重视

## 五、对项目发展的整体影响

基于README所述的项目目标（提供最先进扩散模型的加载、组合和推理能力），这些提交整体上强化了三个方向：**部署便利性**（serve CLI）、**硬件兼容性**（分设备修复与内存优化）、**代码质量**（重构与废弃清理）。特别是 serve CLI 的加入，使 diffusers 从一个研究友好的推理库向生产就绪的推理平台迈出关键一步，与其"最先进"的定位形成互补——不仅模型最先进，推理链路也趋向工程完善。这有助于吸引更多非研究场景的用户，扩大社区生态。

## 详细提交记录

### [e502c0c](https://github.com/huggingface/diffusers/commit/e502c0c5da3d25121e17942b795197dcfdb10bad)

- **作者**: David Corvoysier
- **时间**: 2026-12-07T16:09:51Z
- **提交信息**: [LTX-2] Fix component device placement for split-device pipelines (#15420)

* fix: pass each LTX-2 component its inputs on its own device

With only the transformer on the accelerator, the LTX-2 pipelines run
on the accelerator (#14383), but they gave the text encoder, the
connectors, the duration head, the VAE, the audio VAE and the vocoder
their inputs on that device. They failed as soon as one of these
components stayed on the CPU.

Move the inputs of each component to its own device, as #14739 does
for other pipelines, and add an opt-in test that runs a pipeline with
only its denoiser on the accelerator.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* review: make the split-device test components configurable

`SplitDeviceTesterMixin` places the components named in
`accelerator_components` on the accelerator, instead of looking up the
transformer or the unet. It defaults to the transformer, so the LTX-2
tests keep the same placement.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* review: set accelerator_components in each split-device test

`SplitDeviceTesterMixin` no longer defaults `accelerator_components` to
the transformer. Each LTX-2 test class sets it, so the test shows which
components it places on the accelerator. The class docstrings name the
transformer instead of the denoiser.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* review: explain why the text encoder outputs move to the pipeline device

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* review: skip the split-device test when accelerator_components is unset

A test class that composes `SplitDeviceTesterMixin` without setting
`accelerator_components` now skips instead of failing with an
`AttributeError`.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* review: pass the temporal upsampler its inputs on its own device

`upsample_latents` cast the latents to the upsampler's dtype but left
them on the pipeline's device. With only the transformer on the
accelerator, the temporal upsampler stays on the CPU, so the
split-device test failed on CUDA in the upsampler's `initial_conv`.

Move the latents to the upsampler's execution device, and bring the
upsampled latents back to the pipeline's device.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [9e047a0](https://github.com/huggingface/diffusers/commit/9e047a0477b6d93aa4318700cc670fdddb0c6248)

- **作者**: Alexander Ivanov
- **时间**: 2026-12-07T13:27:00Z
- **提交信息**: [docs] add KVAE-Audio-Stereo support notice (#15437)

### [adfa56f](https://github.com/huggingface/diffusers/commit/adfa56f2b406852dc58c1f361587f0d947b7abba)

- **作者**: Sayak Paul
- **时间**: 2026-12-07T11:31:34Z
- **提交信息**: [lora] introduce a shared helper for state dict and metadata fetching. (#15486)

* introduce a shared helper for state dict and metadata fetching.

* make the metadata call less weird.

### [9e12003](https://github.com/huggingface/diffusers/commit/9e12003a74939252f8e1b60f834b8f6f3b912593)

- **作者**: Sylvan Liu
- **时间**: 2026-12-07T10:58:46Z
- **提交信息**: [group offloading] Reuse a pinned staging buffer for streamed low_cpu_mem_usage offloading (#15396)

* Optimize streamed low_cpu_mem_usage group offloading with a reused pinned staging buffer

* Move the mixed-dtype staging test into TestGroupOffload

---------

Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>
Co-authored-by: Sylvan Liu <syliu@cse-ai-12.amd.com>

### [6cc7314](https://github.com/huggingface/diffusers/commit/6cc731431fd731086a29a8763b6eef2b19e186a0)

- **作者**: Dhruv Nair
- **时间**: 2026-12-07T08:23:16Z
- **提交信息**: [Deprecate] `MochiPipeline` and remove tests (#15522)

[Mochi] Deprecate `MochiPipeline` and remove tests

### [7d1d154](https://github.com/huggingface/diffusers/commit/7d1d1548dbe43929c5b7e3eba7a8a735b581bece)

- **作者**: Dhruv Nair
- **时间**: 2026-12-07T07:56:34Z
- **提交信息**: Add diffusers serve to CLI (#15017)

* add diffusers serve and generate commands

* add remote serve

* update

* update

* Address serve review feedback and run serve --remote on HF Jobs

* Add context-parallel serving and allow --compile with --context-parallel

* Restore --compile with --context-parallel guard

* clean up

* Remove the SGLang and vLLM-Omni serve backends and clean up the serve tests

* Reorganize serve modules and validate manifests at startup

* Flatten serve response formatting into _format_job_response and _format_output

* Derive serve fps and sample rate from the model and merge parallel.py into backends.py

* Seed request seeds from the global RNG and build job responses inside create_app

* Resolve outputs, fps and adapter weights in the manifest so the backend no longer reads it per request

* Address review: validate adapter repo ids, add --generation-timeout

* Wait on the event loop, time out by deadline, and drop low-value serve tests

* Simplify serve: inline single-use helpers, drop 501 stubs, shorten docs

* Remove ParallelBackend

* Harden serve media inputs, support modular step callbacks, and simplify manifest derivation

* Drop fraction from progress events

* Clean up

* Add Generative Media Spec docs (#15323)

* Add Generative Media Spec docs page and link it from serve/CLI docs

* Say GMS is in alpha

* Address review comments

* Accept model positionally in run and serve

* Address review comments

* Use `insert_step_callback` for modular step progress

* Use constants for `serve` argparse defaults

* fix links

---------

Co-authored-by: apolinário <joaopaulo.passos@gmail.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [8e7430c](https://github.com/huggingface/diffusers/commit/8e7430c4a8a48f62352199b4cdc0f5438adbb604)

- **作者**: Hsu, Chan Fu
- **时间**: 2026-12-07T06:36:11Z
- **提交信息**: [Kandinsky 6] Fix expand_prompts with an image under enable_model_cpu_offload() (#15504)

[Kandinsky 6] Onload the text encoder before generate in expand_prompts under model CPU offload

Co-authored-by: ChanFu, Hsu <228416682+IvenHsu01@users.noreply.github.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [fbd3fed](https://github.com/huggingface/diffusers/commit/fbd3fed874ad0e0917047cb8efab69bde379fc7f)

- **作者**: kaixuanliu
- **时间**: 2026-12-07T04:55:48Z
- **提交信息**: mark 2 tests for wan: Need big accelerator (#15521)

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>

### [b717774](https://github.com/huggingface/diffusers/commit/b7177741f47a4b200105b9ef67507aa8338f21d0)

- **作者**: equilibrium
- **时间**: 2026-12-07T00:47:15Z
- **提交信息**: [docs] Fix broken links and anchors in docs and README (#15516)

Co-authored-by: Your Name <your.email@example.com>

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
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


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13475
- **最后更新**: 2026-12-08T06:08:33Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 2
- **主要提交者**: Zhongjie Duan, Hong Zhang

## AI分析总结

### 1. 主要更新类型
* **功能新增**：支持 Vidu-S3 和 MAGI-2-Preview 两种新模型，并为其提供 Mini 版本推理示例与文档。
* **性能优化**：引入 FSDP（Fully Sharded Data Parallel）分布式推理、CFG 并行、模型预取、激活显存优化、磁盘卸载优化。
* **重构与优化**：替换模型加载器（safetensors loader），优化量化线性层，清理代码，调整目录结构。
* **文档更新**：全面更新 en/zh 文档，注册新模型至 README/index，提供用户友好的使用指南。

### 2. 关键变更点及与项目方向的关系
* **并行推理能力提升**：通过 FSDP 分片 DiT/文本编码器等组件（VAE 保留复制），将非量化并行脚本从 VRAM 卸载转换为 FSDPConfig，这直接强化了项目“高效利用计算资源”的核心目标，使大规模模型能在更少 GPU 上运行。
* **多模型生态扩展**：新增对 Vidu-S3（Mini）和 MAGI-2-Preview 的支持，并注册至框架列表，扩展了 DiffSynth-Studio 作为视频生成工具箱的覆盖面。
* **加载与存储优化**：替换 safetensors 加载器、优化磁盘卸载和模型预取，减少 I/O 瓶颈，提升模型加载与推理的整体效率。

### 3. 对项目的影响和潜在意义
* **提升可用性与性能**：FSDP 和 CFG 并行使用户能在有限硬件上运行更大模型，降低使用门槛，吸引更多研究者与开发者。
* **巩固框架地位**：通过持续集成前沿模型（Vidu、MAGI）并优化底层基础设施，巩固了项目作为“一站式”扩散模型工作台的地位。
* **代码质量提升**：重构与量化优化有助于减少技术债，使未来扩展更轻松。

### 4. 值得关注的技术点
* **FSDP 分块声明**：在 DiT、文本编码器、控制网等组件中声明 `_repeated_blocks` 以实现分片，而 VAE 保持复制，这种混合策略平衡了内存与通信开销。
* **CFG 并行与种子广播**：支持分类器自由引导并行推理，并确保随机种子跨进程广播，保证分布式推理结果的一致性。
* **显存优化组合拳**：模型预取（prefetch）避免 I/O 阻塞，结合激活显存优化与磁盘卸载，形成一套完整的显存管理方案。
* **量化线性层修复**：针对量化场景修复问题，支持更高效的量化推理。

### 5. 基于README背景对项目发展的影响
README 显示 DiffSynth-Studio 旨在提供高效、易用的扩散模型生成工具（如视频、图像）。本次提交通过**新增模型支持**扩展功能边界，通过**FSDP/CFG 并行等性能优化**降低大规模模型的使用成本，通过**重构与文档更新**提升用户体验与代码可维护性。这些变更共同推动项目向**更高效、更全面、更用户友好**的方向发展，强化其在扩散模型生态中的实用价值与社区吸引力，为后续集成更多模型和优化奠定坚实基础。

---

## 详细提交记录

### [cf45c2e](https://github.com/modelscope/DiffSynth-Studio/commit/cf45c2e902f187af637d72036151b1b671e89f6f)

- **作者**: Hong Zhang
- **时间**: 2026-12-07T13:34:36Z
- **提交信息**: Support Vidu-S3 (#1887)

* cfg parallel

* update docs with cfg parallel

* support fsdp parallel inference

* add fsdp block declarations and convert parallel scripts to fsdp

Declare _repeated_blocks across DiT/text-encoder/controlnet/image-encoder
components for FSDP sharding (VAE left replicated). Convert non-quantized
parallel inference scripts from VRAM offload to FSDPConfig.

* support magi-2-preview init

* effect verified codes

* verified commit

* verified refactor

* verified refactor for sp

* verified refactor for distributed

* magi-2-preview cfg parallel

* verified refactor pipeline

* fix sp bug and mult_ref

* verified commit

* verified seed broadcast

* verified pin memory

* support model prefetch

* fix prefetch vram leak & support cfg merge

* optimize activation vram

* optimize disk offload

* optimize refiner vram & refactor example

* update docs

* revert

* init vidu

* verified refactor

* verified refactor

* verified commit

* verified style convert

* Remove MoE examples, rewrite Vidu-S3 docs (Mini only), register in README/index

- Delete Pro (MoE) inference scripts; keep Mini dense examples
- Rewrite en/zh Vidu-S3 docs: Mini only, user-facing, current PIL/VideoData inputs
- Register Vidu-S3 in docs index.rst, docs README, root README (history/table/framework)
- Add dataset_snapshot_download to Mini example scripts

* fix quant linear & clean code

* refine dir

* add entropack quant

### [2ff6195](https://github.com/modelscope/DiffSynth-Studio/commit/2ff6195974920992a073004a1e76854b5386331d)

- **作者**: Zhongjie Duan
- **时间**: 2026-12-07T11:57:31Z
- **提交信息**: update model loader (#1886)

### [598ee03](https://github.com/modelscope/DiffSynth-Studio/commit/598ee0395e7ac3b15ba5bf5b5fc465218d1cf019)

- **作者**: Zhongjie Duan
- **时间**: 2026-12-07T11:05:11Z
- **提交信息**: replace safetensors loader (#1885)

* replace safetensors loader

* refine code

### [bb3e31d](https://github.com/modelscope/DiffSynth-Studio/commit/bb3e31dacd0175bd4fe00d2e76b8d28b3e52d593)

- **作者**: Zhongjie Duan
- **时间**: 2026-12-07T07:19:58Z
- **提交信息**: Support MAGI-2-Preview (#1883)

* cfg parallel

* update docs with cfg parallel

* support fsdp parallel inference

* add fsdp block declarations and convert parallel scripts to fsdp

Declare _repeated_blocks across DiT/text-encoder/controlnet/image-encoder
components for FSDP sharding (VAE left replicated). Convert non-quantized
parallel inference scripts from VRAM offload to FSDPConfig.

* support magi-2-preview init

* effect verified codes

* verified commit

* verified refactor

* verified refactor for sp

* verified refactor for distributed

* magi-2-preview cfg parallel

* verified refactor pipeline

* fix sp bug and mult_ref

* verified commit

* verified seed broadcast

* verified pin memory

* support model prefetch

* fix prefetch vram leak & support cfg merge

* optimize activation vram

* optimize disk offload

* optimize refiner vram & refactor example

* update docs

* revert

* add dataset_snapshot_download

* refine code

* sync magi2 docs with examples

---------

Co-authored-by: mi804 <1576993271@qq.com>

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39559
- **最后更新**: 2026-12-08T07:29:01Z

## 提交统计

- **昨日提交总数**: 128
- **提交者数量**: 76
- **主要提交者**: Xiaoyu Zhang, shyeh25, metamergebot

## AI分析总结

# SGLang 昨日提交综合分析

## 一、主要更新类型

昨日 128 个提交涵盖五大类：**Bug 修复**占比最高（约 40+ 条），集中在多模态预处理、投机解码、PD 分离调度、内核正确性；**性能优化**约 35 条，涉及扩散模型 kernel 融合、投机解码、MoE、CUDA graph 与调度器；**功能新增**约 20 条，包括 Qwen4、Mistral-Large-4、Nemotron Decision 8B、prefix-LM 双向注意力、Rust 音频处理等；**重构**约 10 条，重点消除模块循环依赖、收敛 attention 与加载层代码；其余为文档、CI 与依赖升级（FlashInfer 0.7.6、华为 NPU cookbook 批量落地）。

## 二、关键变更与项目方向

- **新模型快速接入**：Qwen4 三连提交（reasoning parser、tool-call、checkpoint 加载）建立标准化接入流程，Mistral-Large-4、Nemotron Decision 8B 等跟进，保持推理覆盖面领先。
- **PD 分离生产化**：Mooncake 版本化控制面协议（#53950）建立可演进的 KV 传输 wire format；路由器需等 KV 流验证才放行 prefill；DeepSeek-V4 decode 状态清理，推动大规模部署成熟。
- **投机解码深水区打磨**：修复滑动窗口注意力在 FlashInfer/FlashMLA/TRT-LLM 后端的窗口起点计算错误、Triton 捕获图宽度错位（接受率曾从 2.77 跌至 1.50），并统一 host 端元数据缓存、采样下沉图内、消除隐式 host 同步，使各后端语义趋于一致。
- **多模态扩散推理成体系**：FP8 W8A8 投影、Kandinsky/SANA/flux2 等 kernel 融合与预热，将扩散推理作为重要增长方向。
- **多硬件生态扩张**：NPU Ascend A3 cookbook 覆盖 5+ 模型、Intel XPU 整合、AMD gfx942 FP4 修复，从 NVIDIA 单点走向全栈覆盖。

## 三、对项目的影响

- **性能与稳定性双赢**：MegaMoE 对称内存通信、GLM MoE FP8 打包、草稿元数据缓存直接提升吞吐、降低调度延迟；大量 bit-exact 图像预处理修复（GLM-V、Kimi-K2.5/K3、EXIF 方向、OOM 回退）消除生产环境静默错误。
- **架构可维护性**：停止 layers/runner/loader 从 model 模块导入、WeightsMapper 迁移、RadixAttention 职责收敛，为大规模模型支持做模块化铺垫。
- **调度更精细**：LPM+优先级共存、对称内存统一 GEMM、Mooncake 统一 KV arena 提升大规模吞吐可预测性。

## 四、值得关注的技术点

- **CUDA graph 重放与 host 侧计划的耦合**：多处 bug 源于图重放丢失 prefix length，提示投机解码图捕获路径需更显式的元数据契约。
- **隐式同步性能陷阱**：`index_put_` 加 pageable value 触发的隐式拷贝加 StreamSync 是隐蔽 bug 模式，值得 code review 警惕。
- **Symmetric-memory push 优化 attention TP2 通信**（#51605），是较前沿的 GPU 对称内存手段。
- **block-bidirectional 前缀 LM 注意力**（#109）为决策类模型提供差异化架构能力。
- **Mamba 窗口池校验 bug**（#120）典型的状态槽索引错位，深度影响混合架构 KV 传输正确性。

## 五、整体发展评估

结合 README 中"LLM 与多模态模型快速推理"的定位，本日提交呈现三条主线：通过持续新模型接入保持覆盖面领先；通过 PD 分离、Mooncake、hicache 基础设施从单机推理向大规模生产部署演进；通过扩散推理系统优化与多硬件适配巩固通用多模态引擎地位。大量 AI 辅助开发（Claude/Devin）痕迹显示工程流程已深度融入智能化。需留意 NPU 测试基线波动（如 GSM8K 阈值下调）所提示的新兴后端成熟度问题。总体而言，项目在快速扩张的同时重视工程质量，正稳步向高吞吐、高稳定的生产级推理服务演进。

## 详细提交记录

### [3b46a0c](https://github.com/sgl-project/sglang/commit/3b46a0cd305c8be236f2ba04abe935b184670266)

- **作者**: YAMY
- **时间**: 2026-12-07T23:33:13Z
- **提交信息**: [Perf] disagg: Send each PP prefill stage's last KV chunk when its forward ends (#50958)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [535c342](https://github.com/sgl-project/sglang/commit/535c342037665d69e9b16fe9212d6ca742c841d8)

- **作者**: Michael
- **时间**: 2026-12-07T23:00:35Z
- **提交信息**: [CI] [AMD] diffusion/pi05: Skip compacted-prefix test on ROCm (#55843)

### [31d6c07](https://github.com/sgl-project/sglang/commit/31d6c074666f9eb6ed665332d989d53424b46c8d)

- **作者**: zyxing
- **时间**: 2026-12-07T22:59:35Z
- **提交信息**: [Feat] api.v1: Add native Rust audio handoff (#51205)

Signed-off-by: zyxing <xingzheyuan16@gmail.com>
Co-authored-by: Ishan Dhanani <82981111+ishandhanani@users.noreply.github.com>

### [ff9b508](https://github.com/sgl-project/sglang/commit/ff9b508f36b3d6ab5a26ec63e902e2a2389325a5)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-07T22:50:29Z
- **提交信息**: [Refactor] model_loader: Move WeightsMapper and AutoWeightsLoader out of models/utils.py (#56084)

### [3529043](https://github.com/sgl-project/sglang/commit/3529043266d40a137ab6b031a0f20283f031e430)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-07T22:49:01Z
- **提交信息**: [Feat] parser: Add the Qwen4 reasoning parser and template detection (#55675)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [234d732](https://github.com/sgl-project/sglang/commit/234d7324dd2136e4ec061e98d3a912608063fcd6)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-07T22:48:12Z
- **提交信息**: [Feat] function_call: Add the Qwen4 tool-call detector (#55676)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [16f6c24](https://github.com/sgl-project/sglang/commit/16f6c2486550c81cb373efd13c5e02c74035cb1f)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-07T22:34:15Z
- **提交信息**: [Feat] config: Load qwen4 and qwen4_moe checkpoints as Qwen4-Exp (#55674)

### [9299306](https://github.com/sgl-project/sglang/commit/9299306696134481d8c127d57fe9be4b01cdab2a)

- **作者**: YAMY
- **时间**: 2026-12-07T22:24:57Z
- **提交信息**: [Fix] dp-attention: Check MegaMoE and CUDA before reading the attention TP group (#56083)

Co-authored-by: Claude <noreply@anthropic.com>

### [e45658d](https://github.com/sgl-project/sglang/commit/e45658d4900567ffe3923630adc608661b35a4a8)

- **作者**: Banruo Liu
- **时间**: 2026-12-07T22:03:54Z
- **提交信息**: [Feat] pd: Speak a versioned control-plane wire format on Mooncake (#53950)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Gemini 4 Neon <176961590+gemini-code-assist[bot]@users.noreply.github.com>

### [56ef866](https://github.com/sgl-project/sglang/commit/56ef8661eaa594f604cb2a968098a6095edb73aa)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-07T21:39:34Z
- **提交信息**: [Refactor] models: Stop importing model modules from layers, runner, loader, and speculative code (#55936)

### [c40d843](https://github.com/sgl-project/sglang/commit/c40d843413a1a3caf6763829c630b2d598b7c48b)

- **作者**: Cheng Wan
- **时间**: 2026-12-07T21:27:24Z
- **提交信息**: [Refactor] mem_cache: Remove the unused derived page parts from the unified storage plan (#56020)

### [7623e37](https://github.com/sgl-project/sglang/commit/7623e374c41fda7de826adc57b8f5ae558e262c4)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-07T20:22:47Z
- **提交信息**: [Refactor] layers: Move code that layers import out of model modules (#55873)

### [2ce9d18](https://github.com/sgl-project/sglang/commit/2ce9d18bfc610cfb40b290e04f8a54a16c9b3a1d)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-07T20:19:58Z
- **提交信息**: [Fix] [AMD] dsa: Read _IndexerTpSplit fields by name in ROCm TP-split helpers (#55465)

Co-authored-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [b7c51d4](https://github.com/sgl-project/sglang/commit/b7c51d4cfe829c4ea4303f53c4b9e1eaba819035)

- **作者**: Abhinav Mehta
- **时间**: 2026-12-07T19:59:31Z
- **提交信息**: [Fix] kernels: Validate merge_state_v2 outputs and handle empty input (#55524)

Co-authored-by: Abhinav Mehta <6272206+Abhinav275@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [5966359](https://github.com/sgl-project/sglang/commit/5966359b2deb7ed894268e7ca440a5d2c8bd4421)

- **作者**: Chunan Zeng
- **时间**: 2026-12-07T19:42:26Z
- **提交信息**: [Perf] [NVIDIA] megamoe: Bump sgl-deep-gemm to 0.3.0 and fuse MegaMoE RMSNorm for K3.1 & M3.1 (#55423)

### [5d59910](https://github.com/sgl-project/sglang/commit/5d59910751782a8fae08f106c17a601c261bb02d)

- **作者**: Chunan Zeng
- **时间**: 2026-12-07T19:17:35Z
- **提交信息**: [Perf] dp-attention: Symmetric-memory push for attention-TP2 all-gather / reduce-scatter with MegaMoE (#51605)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5c6afed](https://github.com/sgl-project/sglang/commit/5c6afed2eb0a9e20b6a9de3709b31a8e3074bb6f)

- **作者**: Mick
- **时间**: 2026-12-07T19:05:49Z
- **提交信息**: [Fix] diffusion: Run the diffusers fallback for pipelines with a guider or a second text encoder (#55168)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [afaddbe](https://github.com/sgl-project/sglang/commit/afaddbe95fdbe1b1c86e4baf07c44dff35f3cca3)

- **作者**: Mick
- **时间**: 2026-12-07T18:56:20Z
- **提交信息**: [Perf] [NVIDIA] diffusion/pi05: Add online FP8 W8A8 projections for sm89+ (#53802)

Co-authored-by: jungyoo311 <yjm0311a@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [91c1c89](https://github.com/sgl-project/sglang/commit/91c1c89e03141d602cc0e50a66d7857b4ed410d3)

- **作者**: Mick
- **时间**: 2026-12-07T18:50:08Z
- **提交信息**: [Fix] VLM: Make GLM-4.1V/4.5V/4.6V and GLM-5.3-Flash GPU image preprocessing bit-exact (#55648)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1e86ec6](https://github.com/sgl-project/sglang/commit/1e86ec664b4b6d18d59ef1eea802e054ddd45f7e)

- **作者**: Ziqi Fan
- **时间**: 2026-12-07T18:33:50Z
- **提交信息**: [Feat] hicache: Add opt-in KVCR transfer telemetry (#55824)

Signed-off-by: Ziqi Fan <ziqif@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3444d7b](https://github.com/sgl-project/sglang/commit/3444d7b4731f53a419a0beff57283da4ebfb9819)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-07T17:44:40Z
- **提交信息**: [Fix] lint: Sort the imports of the grammar CP sync test (#56037)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8c64c43](https://github.com/sgl-project/sglang/commit/8c64c435cdcc5aba98bf384ae1a36c8ddb31eb67)

- **作者**: Shuwen Wang
- **时间**: 2026-12-07T16:33:49Z
- **提交信息**: [Perf] hicache: Give the page-row transfer eight CTAs on NVLink-C2C hosts (#55753)

### [a4d93b2](https://github.com/sgl-project/sglang/commit/a4d93b2ee0dbb79705671c45e234af869832b46a)

- **作者**: potato9898
- **时间**: 2026-12-07T16:15:00Z
- **提交信息**: [Fix] constrained: Synchronize grammar admission across attention CP ranks (#53515)

### [cb34208](https://github.com/sgl-project/sglang/commit/cb342085b159fc20efd112958d7a9728c3c84db2)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-07T16:12:50Z
- **提交信息**: [Perf] diffusion/anima: Reuse timestep modulation across eager requests (#55623)

### [b7f94e1](https://github.com/sgl-project/sglang/commit/b7f94e1ea4021e01607fcf9442bee4f88521a762)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-07T16:12:26Z
- **提交信息**: [Perf] diffusion: Tile BF16 spatial modulation in the Kandinsky 6 SR decoder (#55591)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [952a33f](https://github.com/sgl-project/sglang/commit/952a33f6717ab7c79953d3ae7bdde46b60415951)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-07T16:12:04Z
- **提交信息**: [Perf] diffusion: Fuse positive Q and K RoPE outputs in SANA video (#55573)

### [290f136](https://github.com/sgl-project/sglang/commit/290f1364ad4eb3a3566e1f0e815413577c86c9c8)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-07T16:11:42Z
- **提交信息**: [Perf] sana-video: Write normalized linear attention output directly to BF16 (#55470)

### [0fd4442](https://github.com/sgl-project/sglang/commit/0fd4442fc4a491a61f9a434ccc0b0aff3aa33c01)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-07T16:11:22Z
- **提交信息**: [Feat] diffusion: Prewarm multiple batch and quality profiles for BCG replay (#55428)

### [280503d](https://github.com/sgl-project/sglang/commit/280503d5826942b01a971dcc47bc7c7b980c67b6)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-07T16:11:05Z
- **提交信息**: [Perf] diffusion: Fuse channel normalization after reduction in the Kandinsky 6 SR VAE (#55403)

### [a45533e](https://github.com/sgl-project/sglang/commit/a45533e49071c667090fa94a523c1d6f846c15a9)

- **作者**: Aleksi Vesanto
- **时间**: 2026-12-07T15:26:17Z
- **提交信息**: [Fix] [AMD] kernels: Repair fused diffusion QK-norm JIT kernels (#40585)

Co-authored-by: YC Yen-Ching Tseng <yctseng@amd.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [e8acff9](https://github.com/sgl-project/sglang/commit/e8acff9e2e533bc855a7ce6f285dbf08ca43fb81)

- **作者**: Mick
- **时间**: 2026-12-07T14:57:50Z
- **提交信息**: [Fix] VLM: Make Kimi-K2.5/K3 image preprocessing bit-exact with the checkpoint processors (#55535)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1a44597](https://github.com/sgl-project/sglang/commit/1a4459760000d4858b097537cd64127289f4f25b)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-07T14:36:48Z
- **提交信息**: [Feat] Mistral-Large-4: add model support (#47271)

Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: DomBrown <3886319+DomBrown@users.noreply.github.com>
Co-authored-by: Linda-Stadter <57756729+Linda-Stadter@users.noreply.github.com>
Co-authored-by: yz-wqf <qingfu.wei@radixark.ai>
Co-authored-by: Bruno Volpato <brunocvcunha@gmail.com>
Co-authored-by: almaslof <187766901+almaslof@users.noreply.github.com>
Co-authored-by: ispobock <ispobaoke@gmail.com>
Co-authored-by: Shuwen Wang <47200617+alphabetc1@users.noreply.github.com>
Co-authored-by: chuyeh <chuyeh@amd.com>
Co-authored-by: vincentzed <207368749+vincentzed@users.noreply.github.com>

### [b5df806](https://github.com/sgl-project/sglang/commit/b5df806cddeadbecdb2634775742efcc6445e485)

- **作者**: Shri Rajamanikandan Vasudevan
- **时间**: 2026-12-07T14:31:18Z
- **提交信息**: [Fix] attention: Synchronize Qwen3.5 text MIS MRoPE positions (#46755)

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Sundara Raman Ramachandran <sundar24295@gmail.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [4c7038e](https://github.com/sgl-project/sglang/commit/4c7038eaf5dc931d3ba41a70e287e2ddd0caf459)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-07T14:22:57Z
- **提交信息**: [Doc] cookbook: Add Ling-3.2-flash (#56003)

### [9b73353](https://github.com/sgl-project/sglang/commit/9b73353868d303ff2fa7882c7f7fe844254bb860)

- **作者**: shyeh25
- **时间**: 2026-12-07T14:12:07Z
- **提交信息**: [Perf] disaggregation: Build Mooncake KV transfer ranges from NumPy runs (#53255)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [bdb329b](https://github.com/sgl-project/sglang/commit/bdb329b616c55f12c455258b1f37ec7363e6c1dc)

- **作者**: FacelessVoid
- **时间**: 2026-12-07T13:09:05Z
- **提交信息**: [Doc] [NPU] cookbook: Add Ascend A3 deployment scenarios for DeepSeek-R1 (W4A8) (#46271)

### [4d86999](https://github.com/sgl-project/sglang/commit/4d869999f0f8c3d6704d4158b5f322e2ef401ab8)

- **作者**: amote-i
- **时间**: 2026-12-07T12:22:57Z
- **提交信息**: [Doc] [NPU] docs: pdate npu cookbook about qwen3.5 and mimo v2.5 pro (#55977)

### [4ff96cb](https://github.com/sgl-project/sglang/commit/4ff96cbf372c0fcb12aa08acde5f11eee5926dff)

- **作者**: Cheng Wan
- **时间**: 2026-12-07T12:11:12Z
- **提交信息**: [Fix] disaggregation: Clear a DeepSeek-V4 decode row's request state after its previous forward (#52417)

### [52dd391](https://github.com/sgl-project/sglang/commit/52dd39189390e7ec1ea0cef229a1eac27e11fe31)

- **作者**: pllimax
- **时间**: 2026-12-07T10:49:37Z
- **提交信息**: [Test] [NPU] tests: Migrate single-node MoE A2A cases to the ascend_ops backend (#54084)

### [3e473e3](https://github.com/sgl-project/sglang/commit/3e473e3402d85fe3f77ba634faa7f2aaa96626a9)

- **作者**: Junyi Yao
- **时间**: 2026-12-07T10:46:37Z
- **提交信息**: [Fix] jet-nemotron: Update the linear-attention state in place under unified memory (#53630)

Signed-off-by: Kylinny <yjydoudou514@gmail.com>
Co-authored-by: Kylinny <yjydoudou514@gmail.com>
Co-authored-by: Cheng Wan <cheng.wan@radixark.ai>

### [71f4cf9](https://github.com/sgl-project/sglang/commit/71f4cf9dd5ab17dc7ea796b7740bf803cfe2efd4)

- **作者**: Ho-Ren (Jack) Chuang
- **时间**: 2026-12-07T10:06:33Z
- **提交信息**: [Fix] test: Give the KDA FP8 projection test's weight updater a weight_scope (#55952)

### [aa16f90](https://github.com/sgl-project/sglang/commit/aa16f90b0962db5a88c2da8d5cd5144698d5695b)

- **作者**: linkewy
- **时间**: 2026-12-07T10:05:13Z
- **提交信息**: [Fix] mem_cache: charge PD decode pre-allocated slots in the mamba memory budget (#48838)

Co-authored-by: Zhangheng <hzh0425@apache.org>

### [995f435](https://github.com/sgl-project/sglang/commit/995f4357f461b4cdb4f8c2b7668cd09849ed1174)

- **作者**: AndyLi429
- **时间**: 2026-12-07T09:32:58Z
- **提交信息**: [Perf] [NPU] moe: Fuse W8A8 and W4A8 GMM1, SwiGLU and quantization (#53727)

Co-authored-by: AndyLi429 <AndyLi429@noreply.gitcode.com>
Co-authored-by: james88liu <liujianxing1@huawei.com>

### [10f6d1b](https://github.com/sgl-project/sglang/commit/10f6d1b2a3cb06dbf12681a3772a15978eba3737)

- **作者**: Deepanker Kumeria
- **时间**: 2026-12-07T09:29:12Z
- **提交信息**: [Perf] hicache: Skip the JIT kernel probe when the IO backend is direct (#55223)

Signed-off-by: deepankerk <deepanker.kumeria@decagon.ai>
Co-authored-by: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [ed38c9b](https://github.com/sgl-project/sglang/commit/ed38c9bb8bee73240f86fadb3f87cc0fd90c024c)

- **作者**: Arseniy Mironov
- **时间**: 2026-12-07T09:05:10Z
- **提交信息**: [Fix] diffusion: Prevent silent server warmup failures (#51233)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Mythos 5.2 <noreply@anthropic.com>
Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [2a5c7a9](https://github.com/sgl-project/sglang/commit/2a5c7a9c741a8b34d5dcdd0a4e4131dbed6f0e8b)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-07T09:04:46Z
- **提交信息**: [Feat] nemotron-decision: Add Nemotron Decision 8B support (#51364)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [90602ec](https://github.com/sgl-project/sglang/commit/90602ec6bde22c343dc1a15eeee7f846815d04da)

- **作者**: Tamir Baydasov
- **时间**: 2026-12-07T09:02:54Z
- **提交信息**: [Fix] [NPU] DCP: Validate DCP group sizes and supported KV cache dtypes (#43141)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [5c7590f](https://github.com/sgl-project/sglang/commit/5c7590f200046f330e2aaed881988de7ef82fd0d)

- **作者**: konst42r
- **时间**: 2026-12-07T09:01:30Z
- **提交信息**: [Fix] [NPU] mtp: Fix MTP decode crash for GLM5.2 (#53399)

Co-authored-by: ronnie_zheng <zl19940307@163.com>
Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [d98460b](https://github.com/sgl-project/sglang/commit/d98460b2469de9ab8adf33c749ae567a521c4f5a)

- **作者**: Marina Ma
- **时间**: 2026-12-07T08:39:04Z
- **提交信息**: [Perf] diffusion/flux2: Drop the text encoder layers after the last hidden state read (#52898)

Co-authored-by: OnePunchMonk <119044997+OnePunchMonk@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8650eef](https://github.com/sgl-project/sglang/commit/8650eefb5ce66bdff178a1b72fc17cfbf4d99fc8)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-07T08:38:10Z
- **提交信息**: [Fix] marlin: Generalize and harden FP8/MXFP8 MoE Marlin weight repacking (#55578)

### [32e022c](https://github.com/sgl-project/sglang/commit/32e022c79f5d6bb8e0267781dd52f13e18b65dd4)

- **作者**: Shiyang Lyu
- **时间**: 2026-12-07T08:20:04Z
- **提交信息**: [Doc] [NPU] cookbook: add Qwen3 Ascend recipes and measured A3/A2 results (#40677)

### [38d48c9](https://github.com/sgl-project/sglang/commit/38d48c9402592953791993a2d77228acd7083f1f)

- **作者**: 王金旭
- **时间**: 2026-12-07T08:19:30Z
- **提交信息**: [Perf] dsa: Enable K-only short prefill with PCP (#49161)

### [53ee7c2](https://github.com/sgl-project/sglang/commit/53ee7c2f407dd0e48a4022807e5837e12e75520c)

- **作者**: Heewon Cho
- **时间**: 2026-12-07T08:19:18Z
- **提交信息**: [Perf] moe: Align ModelOpt FP8 intermediate weights for Triton (#51819)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Lee Nau <lnau@nvidia.com>

### [70a4db8](https://github.com/sgl-project/sglang/commit/70a4db899aa7dd9293146cb6898aaddfee0b6db4)

- **作者**: Ho-Ren (Jack) Chuang
- **时间**: 2026-12-07T08:19:09Z
- **提交信息**: [Perf] [NVIDIA] GLM-5.3-Flash: Add opt-in FP8 for the BF16 KDA projections (#46426)

Co-authored-by: qiaonan02 <167996578+QNan0513@users.noreply.github.com>
Co-authored-by: QNan0513 <qn20081220@gmail.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [ff93f20](https://github.com/sgl-project/sglang/commit/ff93f20a1c3c8bdae99f56c8e92de98bf1eeb636)

- **作者**: Yiqi Yang
- **时间**: 2026-12-07T08:19:00Z
- **提交信息**: [Fix] quant: Accept a pre-quantized input in FlashInfer's block-FP8 GEMM (#40838)

### [eb74d5d](https://github.com/sgl-project/sglang/commit/eb74d5db17bb468e921085b5d741c2bd3e301e7a)

- **作者**: Rumit Desai
- **时间**: 2026-12-07T08:18:52Z
- **提交信息**: [Fix] kda: Keep varlen KDA prefill free of host syncs under torch.compile (#53610)

Co-authored-by: Devashish Lal <devashish.lal@radixark.ai>

### [6450a61](https://github.com/sgl-project/sglang/commit/6450a6169c121dd3667d5ad9fe545ba64b55e981)

- **作者**: Sun lnke
- **时间**: 2026-12-07T08:18:43Z
- **提交信息**: [Fix] kernels: Fix CuTe DSL GDN dtypes, strides, and input validation (#51814)

### [bdc4c85](https://github.com/sgl-project/sglang/commit/bdc4c858c63e92fa7aaf6b5c793847e97085f234)

- **作者**: Kanata369
- **时间**: 2026-12-07T08:18:35Z
- **提交信息**: [Fix] lfm2_moe: Write back ShortConv state in the first prefill tile (#54336)

### [d07ed0c](https://github.com/sgl-project/sglang/commit/d07ed0c96f420c89013ec346c21cce0999c0f730)

- **作者**: ashwini rathi
- **时间**: 2026-12-07T08:13:58Z
- **提交信息**: [CI] [Intel] ci/xpu: Let push runs on main finish instead of cancelling them (#55782)

### [9c0721f](https://github.com/sgl-project/sglang/commit/9c0721f5391b96f5ae4849c8d71902eeac58f257)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-07T07:39:40Z
- **提交信息**: [Refactor] attention: Let RadixAttention apply RoPE and decide the fused KV store (#55863)

### [fe78076](https://github.com/sgl-project/sglang/commit/fe7807659cef5e5e0aa3c4a7891d4fe593a71e60)

- **作者**: shyeh25
- **时间**: 2026-12-07T07:31:31Z
- **提交信息**: [Fix] [NVIDIA] attention: trtllm_mha ENCODER_ONLY verify reads the window page table of a fused window draft (#53257)

### [ea9480e](https://github.com/sgl-project/sglang/commit/ea9480eae519053b52b1182932544ef16e4d2a56)

- **作者**: Sladyn
- **时间**: 2026-12-07T06:44:33Z
- **提交信息**: [Feat] VLM: Make Nano-Nemotron VL video sampling configurable (#27115)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1307a39](https://github.com/sgl-project/sglang/commit/1307a393e723eecbed896b832338b9c46515235a)

- **作者**: SkylaSun
- **时间**: 2026-12-07T06:32:21Z
- **提交信息**: [Feat] simulator: Simulate prefill-decode disaggregation with modelled KV transfer (#48858)

Signed-off-by: 守青 <sunxiaoqing.sxq@alibaba-inc.com>
Co-authored-by: Zhangheng <hzh0425@apache.org>

### [23d57a4](https://github.com/sgl-project/sglang/commit/23d57a4ecb34e586b9f70382ddd908c04d34a99c)

- **作者**: pllimax
- **时间**: 2026-12-07T06:24:30Z
- **提交信息**: [Test] [NPU] glm5.3-flash: add the W8A8 1P1D 16P perf and accuracy cases (#55321)

### [e01dffb](https://github.com/sgl-project/sglang/commit/e01dffb63324de9cc5a8588df41921abddc3761f)

- **作者**: jczhaang
- **时间**: 2026-12-07T06:20:03Z
- **提交信息**: [Doc] [NPU] cookbook: add A3 deployment scenario to Qwen3.8 (#45594)

### [fe253b8](https://github.com/sgl-project/sglang/commit/fe253b8cebe13b9225d27436ff9f34b7ab43d233)

- **作者**: Devashish Lal
- **时间**: 2026-12-07T06:20:00Z
- **提交信息**: [Fix] model_executor: Check pinned-memory support for MLP sync (#54328)

### [d48456e](https://github.com/sgl-project/sglang/commit/d48456e66dfd26713fcc0edf71f0e479e031e2f1)

- **作者**: Youzhen Li
- **时间**: 2026-12-07T06:19:00Z
- **提交信息**: [Fix] minicpmv: Fix MiniCPM-V 4.5 Resampler4_5 2D pos_embed swap and chat template enable_thinking handling (#55849)

Co-authored-by: BBuf <1182563586@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [85484db](https://github.com/sgl-project/sglang/commit/85484dbc277ed10d83891711510734bf08313696)

- **作者**: Devashish Lal
- **时间**: 2026-12-07T06:18:46Z
- **提交信息**: [Perf] scheduler: Poll the tokenizer socket while the DP controller is idle (#55238)

### [f61c8c9](https://github.com/sgl-project/sglang/commit/f61c8c97cdde1954d2de99fb277be2ddc82733b2)

- **作者**: bz f
- **时间**: 2026-12-07T06:18:30Z
- **提交信息**: [Doc] [Ascend] cookbook: Add Atlas A3 deployment for Qwen3.5 (#54135)

### [c6d4575](https://github.com/sgl-project/sglang/commit/c6d4575c1fb060756e3b4222fd7acb330bad192a)

- **作者**: LL
- **时间**: 2026-12-07T06:18:08Z
- **提交信息**: [Doc] [NPU] cookbook: add A3 deployment scenarios to MiMo-V2-Flash (#45612)

### [a8e1bf2](https://github.com/sgl-project/sglang/commit/a8e1bf26655c9b8bacb4a77ff3252825881505b9)

- **作者**: LL
- **时间**: 2026-12-07T06:17:30Z
- **提交信息**: [Doc] [NPU] cookbook: add A3 deployment scenarios to Kimi-K2.6 (#40450)

### [673b454](https://github.com/sgl-project/sglang/commit/673b454fc1d21107afa31558bc242bbfd90db3b6)

- **作者**: YUAN Dong
- **时间**: 2026-12-07T06:16:56Z
- **提交信息**: [Doc] [NPU] hy3: Add Ascend A3 deployment to the cookbook (#38691)

### [bac9d64](https://github.com/sgl-project/sglang/commit/bac9d64d822b7fe8264631c7a1c624d69954b9c4)

- **作者**: YAMY
- **时间**: 2026-12-07T06:00:49Z
- **提交信息**: [Fix] hicache: Back up hybrid-Mamba prefixes whose last node ends exactly on a chunk boundary (#39745)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [aa962a2](https://github.com/sgl-project/sglang/commit/aa962a2c1551c8f07e4b86f79d4e62c0631d0b00)

- **作者**: EdwardXuy
- **时间**: 2026-12-07T04:59:46Z
- **提交信息**: [Test] [NPU] deepseek_v4/glm5_3: enable breakable prefill graph in accuracy cases (#53533)

Co-authored-by: EdwardXuy <edwardxuy@users.noreply.github.com>
Co-authored-by: EdwardXuy <solo-agent@trae.ai>

### [4f2c93e](https://github.com/sgl-project/sglang/commit/4f2c93ef3667fbad9de70f5aee6ba40f2b2ad3c1)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-07T04:44:48Z
- **提交信息**: [Fix] function_call: Localize root $ref in model structural tags for DeepSeek V4.1 (#54072)

### [fc22d8c](https://github.com/sgl-project/sglang/commit/fc22d8c1eb8d26f04722a45b9655ec0571e561cb)

- **作者**: Paul Emmerich
- **时间**: 2026-12-07T04:03:58Z
- **提交信息**: [Fix] qwen3_5: Map fused expert scale tensors in the VL MoE loader (#51579)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [0114886](https://github.com/sgl-project/sglang/commit/011488691a2de9b7fa8b6421aa5e303ee28175f9)

- **作者**: Nicolas Hug
- **时间**: 2026-12-07T04:02:17Z
- **提交信息**: [Fix] multimodal: Decode JPEGs on GPU with torchcodec and apply EXIF orientation (#46123)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4863011](https://github.com/sgl-project/sglang/commit/4863011f1eb7314868f17f3e5af509bb7dfcc1b6)

- **作者**: pllimax
- **时间**: 2026-12-07T03:35:58Z
- **提交信息**: [Test] [NPU] dp_attn: lower the Moonlight GSM8K baseline to 0.80 (#55183)

### [0f65752](https://github.com/sgl-project/sglang/commit/0f657524ff33958b853b36d74ddaebf6e22299d3)

- **作者**: Mick
- **时间**: 2026-12-07T03:35:38Z
- **提交信息**: [Fix] VLM: Retry GPU image preprocessing on CPU after OOM for every processor (#55647)

Co-authored-by: sieuchuoi <69413051+sieuchuoicb@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bc52b59](https://github.com/sgl-project/sglang/commit/bc52b5923f44a8d7ac1f10c1d6dcc9184b4c7825)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-07T03:23:31Z
- **提交信息**: [Chore] deepseek: Bump sgl-deepseek-recipe to 0.2.3 (#54424)

### [d40775e](https://github.com/sgl-project/sglang/commit/d40775ee966db10ba6c176cb5776456797ec71f3)

- **作者**: Tarrun Pitta
- **时间**: 2026-12-07T03:22:15Z
- **提交信息**: [Fix] security/diffusion: Reject diffusers_kwargs overrides of validated fields (#52617)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [640918b](https://github.com/sgl-project/sglang/commit/640918b71bead6507132498b96428d88f2bbd459)

- **作者**: DarkSharpness
- **时间**: 2026-12-07T03:03:25Z
- **提交信息**: [Perf] spec: DFlash2 fused candidate selection on SM100 (#50621)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3142549](https://github.com/sgl-project/sglang/commit/314254967cf09f8b1d2ac794d8229a4a27a7c4a9)

- **作者**: Ziru
- **时间**: 2026-12-07T03:02:11Z
- **提交信息**: [Doc] [Intel] Cookbook: Update the XPU&CPU Docker version to v1.0.0 (#55853)

Co-authored-by: Niu Ziru <niuziru@a4bf018d3341.jf.intel.com>

### [170dcb2](https://github.com/sgl-project/sglang/commit/170dcb2ddea617d431dcc61f646856e2fa144e5c)

- **作者**: Michael
- **时间**: 2026-12-07T03:00:52Z
- **提交信息**: [Fix] scheduler: Send the timeout reason for a request aborted in chu… (#53541)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [b474050](https://github.com/sgl-project/sglang/commit/b4740500b467e5069b44cf773ed9aa5dffe24302)

- **作者**: Franklin
- **时间**: 2026-12-07T03:00:43Z
- **提交信息**: [Fix] score: Reject empty items in multi-item scoring (--enable-mis) (#53728)

Co-authored-by: Franklin Lin <lrgthu@gmail.com>

### [f1a0653](https://github.com/sgl-project/sglang/commit/f1a06536bf04392d5f019044c3ca3cb161d7483c)

- **作者**: Dan Jiang
- **时间**: 2026-12-07T02:52:39Z
- **提交信息**: [Perf] fused_moe: Add H200 Triton 3.8.0 configs for Hy4-Flash FP8 at TP4 (#53699)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7c09df2](https://github.com/sgl-project/sglang/commit/7c09df24c6812079ad37f46afbd9d533ea1c4cfe)

- **作者**: Mick
- **时间**: 2026-12-07T02:48:10Z
- **提交信息**: [Fix] multimodal: Charge and free each cached image by its own bytes (#55604)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [378d6d9](https://github.com/sgl-project/sglang/commit/378d6d9cb8fa8386d3abcb3bebb5d8d2c6a293fc)

- **作者**: Marina Ma
- **时间**: 2026-12-07T02:48:00Z
- **提交信息**: [Perf] diffusion/kernels: Keep request sizes out of the LTX-2, Anima and Nomas RoPE constexprs (#52915)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a4b868e](https://github.com/sgl-project/sglang/commit/a4b868efa59c29753bf7ea8c66c9d1389fb6abc0)

- **作者**: Brian Woods
- **时间**: 2026-12-07T02:47:51Z
- **提交信息**: [Perf] cuda-graph: Raise the decode graph ceiling default to 128 for 20 to 35 GiB GPUs (#53433)

Signed-off-by: Brian Woods <me@brian.biz>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [554a41b](https://github.com/sgl-project/sglang/commit/554a41b1642bb6d4d9a8ecb0f345738a1b0edec3)

- **作者**: mustafa-khalid
- **时间**: 2026-12-07T02:47:41Z
- **提交信息**: [Fix] [AMD] dsv4: Use the gfx942 FP4 indexer kernels (#49500)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: mkhalidm <mustafa.khalid@silo.ao>

### [63e25a8](https://github.com/sgl-project/sglang/commit/63e25a8c85f952c4eac74cd5a5f5c061b553a54e)

- **作者**: Zhenning Guo
- **时间**: 2026-12-07T02:47:32Z
- **提交信息**: [Fix] speculative: Pass int64 candidates to verify at adaptive steps=0 (#53285)

### [71019e1](https://github.com/sgl-project/sglang/commit/71019e186f17a764adb560f7fdfcadb02bacfd60)

- **作者**: Asaki Tei
- **时间**: 2026-12-07T02:47:23Z
- **提交信息**: [Doc] cookbook: Enable mixed chunking in the Qwen3-32B H200 command (#55347)

Co-authored-by: Claude Opus 5 <noreply@anthropic.com>

### [b63cb83](https://github.com/sgl-project/sglang/commit/b63cb83afa6856f33ccae05eeaa1560dd736d5ea)

- **作者**: Meng, Hengyu
- **时间**: 2026-12-07T02:42:56Z
- **提交信息**: [Feat] xpu: Consolidate simple XPU enablements (#54196)

Co-authored-by: Ranjan Debnath <ranjan.debnath@intel.com>
Co-authored-by: MeowMiaoJ <miaomiao.jiang@intel.com>
Co-authored-by: dayanandav <dayananda.vasantha.kumar@intel.com>
Co-authored-by: mingfeima <mingfei.ma@intel.com>
Co-authored-by: Samuel Doyle <321576+SamD@users.noreply.github.com>

### [19dbd3a](https://github.com/sgl-project/sglang/commit/19dbd3ac08b4e9c3a8aaab0ae5734818251019d1)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-07T02:35:04Z
- **提交信息**: [Fix] [NPU] gemm: Read the device SM in fused_a_gemm only on CUDA (#55860)

### [fcf2818](https://github.com/sgl-project/sglang/commit/fcf2818002fab6ecf7c883f17f53b2f1222d487f)

- **作者**: elvischenv
- **时间**: 2026-12-07T02:30:48Z
- **提交信息**: [Chore] deps: Bump FlashInfer to 0.7.6.post1 (#54389)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [f9cea20](https://github.com/sgl-project/sglang/commit/f9cea204fa2b29d91382ac1c89b2cdf932a0d15b)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-07T02:29:42Z
- **提交信息**: [Test] dsv41: Pin a quoted image placeholder rendering as text (#54096)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [f59ded8](https://github.com/sgl-project/sglang/commit/f59ded83a258cbb3c8c8264880028c1b0c78515a)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-07T02:18:50Z
- **提交信息**: [Refactor] aiter: Decide whether AITER is on in one use_aiter() helper (#55847)

### [2d0875f](https://github.com/sgl-project/sglang/commit/2d0875fb4a472b8334ef7c6c240e33dd827ebca4)

- **作者**: amote-i
- **时间**: 2026-12-07T02:11:28Z
- **提交信息**: [Doc] [NPU] docs: update npu tutorials (#55335)

### [855a77c](https://github.com/sgl-project/sglang/commit/855a77cb3e41181f4a2c348c25ebe9a86e2d4bc2)

- **作者**: Dan Jiang
- **时间**: 2026-12-07T02:03:43Z
- **提交信息**: [Fix] multi-tokenizer: Replay an abort that reaches the router before its generate (#47693)

### [1348f0c](https://github.com/sgl-project/sglang/commit/1348f0c239ea7c03af9e96e4184f3dbbfbf044d5)

- **作者**: metamergebot
- **时间**: 2026-12-07T01:54:06Z
- **提交信息**: [Fix] [AMD] test_kv_checksum: Build fake CUDA tensors without touching a real device (#55663)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [40bee9c](https://github.com/sgl-project/sglang/commit/40bee9c4cd05c14e082d2e47ca7d3f2904c22170)

- **作者**: Shangming Cai
- **时间**: 2026-12-07T01:47:16Z
- **提交信息**: [Fix] sgl-router: Hold PD prefill until decode's stream proves KV transfer (#55844)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [fb0c462](https://github.com/sgl-project/sglang/commit/fb0c462316b918babc90688b143ed8536b6246f5)

- **作者**: Chen
- **时间**: 2026-12-07T01:42:06Z
- **提交信息**: [Fix] openai: match tokenize and Responses reasoning effort to chat (#46595)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [64267f1](https://github.com/sgl-project/sglang/commit/64267f1444f581bb10a96e416c18c6cf888d59c8)

- **作者**: Rohith Rachala
- **时间**: 2026-12-07T01:41:15Z
- **提交信息**: [Perf] [NVIDIA] gemm: Add W8A16 small-M GEMM for GLM-5.2 block-FP8 decode projections (#45862)

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Yangmin Li <yangminl@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [40b9c41](https://github.com/sgl-project/sglang/commit/40b9c41be420e2230a94fc668ea01db247dfdd49)

- **作者**: Siyuan Chen
- **时间**: 2026-12-07T01:40:34Z
- **提交信息**: [CI] CI: Add CI permission for SYChen123 (#54344)

### [974d3c0](https://github.com/sgl-project/sglang/commit/974d3c026bf7a281e4c23718b319ab6d1c5f3834)

- **作者**: Paul Emmerich
- **时间**: 2026-12-07T01:39:57Z
- **提交信息**: [Perf] moe: Align MXFP8 TRT-LLM expert weights as one stack (#51580)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [d071667](https://github.com/sgl-project/sglang/commit/d071667f69c097dcec4b86e86ca00158841a6c4c)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-07T01:39:01Z
- **提交信息**: [Feat] scheduler: Allow lpm with priority scheduling (#51229)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [62d836e](https://github.com/sgl-project/sglang/commit/62d836e131d9ddea920c1e07ac5dd8d872f02834)

- **作者**: shyeh25
- **时间**: 2026-12-07T01:37:56Z
- **提交信息**: [Feat] [NVIDIA] mem_cache: Allocate the unified KV arena from the Mooncake custom memory pool (#53256)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [9867706](https://github.com/sgl-project/sglang/commit/98677066978bf286b15f7495fa5ede6ed4e7400f)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-07T01:36:14Z
- **提交信息**: [Fix] tokenizer: Stop GLM-5.3 at a generated assistant turn marker (#53518)

Co-authored-by: Yibo Liu <yibol9768@gmail.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b093394](https://github.com/sgl-project/sglang/commit/b0933946ef8fcdfce9527d519381a54923b5d40c)

- **作者**: Nicholas Liu
- **时间**: 2026-12-07T01:35:39Z
- **提交信息**: [Feat] attention: Block-bidirectional (prefix-LM) attention for decision models via bidir_prefix_len (#45776)

Co-authored-by: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>

### [a642801](https://github.com/sgl-project/sglang/commit/a64280166190faae5a2f56eeba4fb21e49ea5c56)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-07T01:34:32Z
- **提交信息**: [Refactor] layers: Move shared helpers out of model modules to their owners (#55842)

### [9c91539](https://github.com/sgl-project/sglang/commit/9c91539b2d89017fcd5001ee0b9f5f399250b992)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-07T01:33:58Z
- **提交信息**: [Perf] rust-server: Avoid cloning streamed chat responses before serialization (#53482)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4c9c10c](https://github.com/sgl-project/sglang/commit/4c9c10cad9f1bd413ce9516d80dd00da9fd24995)

- **作者**: Jan Bernlöhr
- **时间**: 2026-12-07T01:33:21Z
- **提交信息**: [Fix] linear: Run the same GEMM on every rank inside symmetric memory (#54074)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [55a80d9](https://github.com/sgl-project/sglang/commit/55a80d98c419362b5abefa4a0875cf1f86464df2)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-07T01:32:30Z
- **提交信息**: [Fix] multimodal: Preserve narrow images in DeepSeek-V4.1 preprocessing (#54082)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [ce7eb3e](https://github.com/sgl-project/sglang/commit/ce7eb3ed230a7f21ca1880a42ee7c432ccd8cabf)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-07T01:31:41Z
- **提交信息**: [Fix] multimodal: Reject unmatched DeepSeek-V4.1 images before loading (#54083)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [05614e2](https://github.com/sgl-project/sglang/commit/05614e227c077642b9de4add85775f66051509c3)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-07T01:30:50Z
- **提交信息**: [Fix] dsv4: Bound the torch indexer fallback's cached arange tensors (#54095)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [7ef77b5](https://github.com/sgl-project/sglang/commit/7ef77b581681c8be3c2575d77abae71eca03d4e5)

- **作者**: Lee Nau
- **时间**: 2026-12-07T01:28:39Z
- **提交信息**: [CI] pr-gate: Check every run in the rate-limit window instead of assuming the sixth passed (#54842)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [f93aae6](https://github.com/sgl-project/sglang/commit/f93aae690880e1d07b245bf49c02a2c7934f8d95)

- **作者**: Lee Nau
- **时间**: 2026-12-07T01:27:54Z
- **提交信息**: [Feat] flashinfer-autotune: Use the per-rank managed v2 stores under DP attention (#54840)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [6c1f608](https://github.com/sgl-project/sglang/commit/6c1f608323c5aa8492343014b35991d3738f0bcb)

- **作者**: Wookje Han
- **时间**: 2026-12-07T01:26:53Z
- **提交信息**: [Perf] dflash: Optimize the DFlash draft step by fusing small kernels (#54533)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [cbf69f1](https://github.com/sgl-project/sglang/commit/cbf69f1b018d7f824db7fd2ddc3560e3f453df4a)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-07T00:43:01Z
- **提交信息**: [Refactor] deepseek: Compute borrowed device flags locally outside DeepSeek models (#55841)

### [d5fae71](https://github.com/sgl-project/sglang/commit/d5fae71a7f6d3362a972c7a87a18bf32e2c6c0e9)

- **作者**: caihuali95
- **时间**: 2026-12-07T00:30:07Z
- **提交信息**: [Fix] disaggregation: Digest a window pool's Mamba entry at the request's state slots (#49924)

A static pool with a sliding-window KV pool beside a recurrent state pool
registers two entries for the PD KV checksum, the window's and the Mamba
state's. The checksum digested every entry through the window's one index
vector, so the Mamba buffers were read at window page ids, not at the
request's state slots. Each role then digested bytes the transfer never
moved: an intact transfer could fail verification, a corrupted state could
pass, and window page ids past the end of the much smaller Mamba buffers
could fault the digest.

### [4f4580f](https://github.com/sgl-project/sglang/commit/4f4580fede1a7b3ec1380a9004b6986a230a522f)

- **作者**: caihuali95
- **时间**: 2026-12-07T00:29:42Z
- **提交信息**: [Fix] flashinfer: Read a replayed draft extend's whole sliding window (#46472)

An EAGLE draft extend writes num_tokens_per_req rows per request, the
accepted ones first, and each row attends over its own sliding window.
Planned eagerly, FlashInfer's window wrapper starts its read a window
before the first of those rows. Replayed from a CUDA graph, the draft
extend plans without prefix lengths, and update_sliding_window derived
them as seq_lens - num_accept_tokens, as if only the accepted rows were
queries. The read then started up to num_tokens_per_req - num_accept_tokens
tokens too late: once a sequence is longer than the window plus the
accepted tokens, accepted row j lost up to
num_tokens_per_req - num_accept_tokens - j of the earliest keys in its
window.

### [52d9166](https://github.com/sgl-project/sglang/commit/52d916685196c968e1825a44a7296a115dc09af2)

- **作者**: caihuali95
- **时间**: 2026-12-07T00:29:10Z
- **提交信息**: [Perf] unified-memory: Stage a fused draft's draft-extend metadata once per draft cycle (#46386)

A multi-layer EAGLE draft replays one CUDA graph per draft step. When the
draft is fused into the unified pool, its FlashAttention backend translates
KV ids and so could neither record its draft-extend metadata in the graph nor
stage it: every step's replay rebuilt the metadata eagerly first. The steps
of a chain extend the same window, so all of those rebuilds produced the same
tables: lengths, prefix sums, the translated full and sliding-window page
tables, and the sliding-window write ids. In a traced Inkling-Small MTP run
on fa4 (TP 8, SM90), the unified pool's draft-extend host time per cycle was
twice the default pool's.

### [7b0f3da](https://github.com/sgl-project/sglang/commit/7b0f3dab9522a68fa838d7e365d7e274717f73f6)

- **作者**: caihuali95
- **时间**: 2026-12-07T00:28:45Z
- **提交信息**: [Perf] speculative: Sample the multi-layer EAGLE draft proposal inside per-step draft-extend graphs (#46385)

Under rejection sampling with topk 1, the per-step draft-extend graphs
computed a softmax and top-1 that the worker then discarded, re-sampling
each step's proposal eagerly with a generic softmax over the full draft
vocabulary. Only the single-graph runner drew the proposal in its graph.

### [6656ee5](https://github.com/sgl-project/sglang/commit/6656ee5166061d7760db86a244bfbafa699487d5)

- **作者**: caihuali95
- **时间**: 2026-12-07T00:28:21Z
- **提交信息**: [Perf] unified-memory: Clear a fused draft's state block without a host sync (#46384)

When a draft with recurrent-state layers fuses its state into the target's
state entries, each draft runner zeroes its own block of a new request's
slot after every prefill's draft extend (DraftStateView.clear_slots). It
did so as `view[:, idx] = 0`. With device indices that is index_put_ with a
0-dim host value, which index_put_ copies to the device from pageable
memory: a cudaMemcpyAsync plus a cudaStreamSynchronize per view. Each
admission therefore stalled the scheduler once for every conv and temporal
stream of every draft runner.

### [1eb5163](https://github.com/sgl-project/sglang/commit/1eb5163f4dda60c7602bbc6973f96a2d9052fee2)

- **作者**: caihuali95
- **时间**: 2026-12-07T00:27:56Z
- **提交信息**: [Fix] mla: Attend each draft step's own tokens on flashmla and trtllm_mla (#46375)

An EAGLE chain draft writes step i's token at the committed length plus
i, and draft_forward passes every step the same committed seq_lens. So
each step of a multi-step draft backend must read the committed prefix
plus its own i + 1 draft tokens, as fa3 (speculative_step_id) and triton
do, and as FlashInfer MLA's multi-step backend has since #48005. FlashMLA
and TRT-LLM MLA (and cutedsl_mla, which inherits from it) still give the
kernel the committed length, and FlashMLA's block table can also stop a
page short. So every draft step leaves out its own token and the earlier
steps' drafts. The target still verifies every draft token; this corrects
the draft's attention window.

### [5803ace](https://github.com/sgl-project/sglang/commit/5803ace441dfd1985551b34af6916e88efdbb794)

- **作者**: caihuali95
- **时间**: 2026-12-07T00:27:14Z
- **提交信息**: [Fix] triton: Size a captured draft extend by the runner's width (#45668)

The multi-layer EAGLE draft-extend graph lays out each request's draft
tokens plus its boundary-KV front rows (speculative_num_steps - 1 plus the
conv warmup rows; 4 + 5 = 9 per request for Inkling-Small at 3 steps) and
stamps that width on `spec_info.num_tokens_per_req`. The Triton backend's
captured draft extend ignored it: `_update_draft_extend_buffers` strided
`qo_indptr` by num_draft_tokens and the captured metadata took the same
number as `max_extend_len`, so every request after the first was read at
the wrong rows. With CUDA graphs on, an Inkling MTP head on Triton accepted 1.50
tokens per step instead of ~2.77, on both pools; graphs off, and FA, read
the width from the batch and were right. The per-step window rail (#43326)
is what lets that graph capture, so this is now reached.

### [937b7aa](https://github.com/sgl-project/sglang/commit/937b7aa4c0be306f8da969012b10bce4f021ce55)

- **作者**: yzk1989
- **时间**: 2026-12-07T00:23:45Z
- **提交信息**: [Perf] glm: Gather CP MoE inputs as one packed FP8 payload (#46813)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [11249fb](https://github.com/sgl-project/sglang/commit/11249fb587ad0d909e34990020a59767751e98da)

- **作者**: Kurmetov Nurlan
- **时间**: 2026-12-07T00:12:41Z
- **提交信息**: [Fix] sgl-router: Abort prefill on decode failure or expiry in PD mode (#54417)

Co-authored-by: kurmetov <314552507+kurmetov@users.noreply.github.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1316
- **最后更新**: 2026-12-03T17:46:31Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 3
- **主要提交者**: Abide, DefTruth, cflin27

## AI分析总结

## 1. 主要更新类型
- **功能新增**：Qwen-Image 2.1 的 head-chunk 上下文并行（CP）、Ascend NPU 单卡推理服务、MindIE-SD 动态 INT8 量化。
- **Bug 修复**：LTX-2 缓存标记跨调用残留、Wan S2V FramePack 运动 RoPE 批处理尺寸错误。
- **文档更新**：README 增加 FLUX.1-dev / Ascend 服务配方、量化性能权衡说明。

## 2. 关键变更点与项目方向的关系
- cache-dit 的核心定位是"带缓存、并行、量化、CPU 卸载的 DiT 推理引擎"。本次提交覆盖了其中三大支柱：
  - **并行**：为 Qwen-Image 2.1 定制 head-chunk CP 调度（其处理器直驱 QKVO、prefill 需要块因果分段，无法复用通用模板）；显式指定 G、拒绝 CP+TP 与 CUDA Graph，保持前缀 KV 分区主序头部布局。
  - **量化**：新增 MindIE-SD 动态 INT8（w8a8_npu 自动分发），配套能力探测加固、区域量化边界测试与性能权衡文档。
  - **缓存**：修复 LTX-2 缓存前向标记未随新缓存上下文重置导致的静态缓存调度错位（#1482）。
- **Ascend 生态**：服务化（#1474）、单 NPU Ray 执行、README 快速启动配方，形成"推理+服务"闭环。

## 3. 对项目的影响和潜在意义
- 拓宽了硬件与模型覆盖面：NVIDIA 之外的 Ascend NPU 获得量化与服务能力，对国产硬件落地意义显著。
- 修复的两个批处理/缓存缺陷直接影响正确性，避免多批次调用与 batch>1 场景下的静默错误。
- head-chunk CP 明确保持 opt-in：CP2 上性能（0.589s）仍逊于 async Ulysses（0.443s），体现"提供选项而非强制"的工程取向。

## 4. 值得关注的技术点
- 缓存布局与并行通信的耦合：分区主序头部布局 + 缓存标记 + 有序集合通信为编译注册的组合设计。
- MindIE-SD 转换失败后的重试拒绝策略，防止半完成转换污染状态。
- head-chunk 与通用模板的分歧根源：CP 处理器直驱 QKVO、prefill 块因果分段，说明 DiT 并行层的模型特异性仍较强。

## 5. 对项目发展的整体影响
这些提交表明项目正沿"模型覆盖扩展 + 国产硬件适配 + 缓存正确性加固"三条线并行推进，在保持 PyTorch 原生与缓存加速核心优势的同时，通过 Ascend 服务与量化增强部署可用性，并以显式约束（拒绝 auto、CP+TP、CUDA Graph）保障调度确定性，为其作为多模型、多硬件 DiT 推理引擎的成熟度奠定基础。

## 详细提交记录

### [50e73b4](https://github.com/vipshop/cache-dit/commit/50e73b4d73a121d031730228c34a3a0a164958aa)

- **作者**: DefTruth
- **时间**: 2026-12-07T09:23:02Z
- **提交信息**: feat(qwen21): support head-chunk context parallelism (#1486)

Qwen-Image 2.1 cannot use the generic head-chunk template because its CP processor drives QKVO directly and its prefill needs block-causal segments; this adds a manual schedule on top of _All2AllHeadChunkComm. G must be explicit (auto is rejected because prefill and cached steps can resolve different groups while the prefix KV layout is fixed), G1 delegates to the standard path, and CP+TP is rejected. Prefix KV keeps the partition-major head layout with a cache marker, ordered collective effects are registered for compile, and CUDA Graph capture is rejected. A two-rank tiny test covers G2/G1 x mask/cache and checks that the head-chunk path actually runs and that the cache head order matches. On CP2 this path did not beat async Ulysses (0.589s vs 0.443s denoise), so it stays opt-in.

### [a07c99d](https://github.com/vipshop/cache-dit/commit/a07c99def6a19ca97cb819c9197bfec68c6a818b)

- **作者**: DefTruth
- **时间**: 2026-12-07T07:53:05Z
- **提交信息**: chore(docs): add ascend npu simple server cli to quick start (#1485)

* Enhance README with serving recipe for FLUX.1-dev

Updated the README to include serving instructions for FLUX.1-dev with Huawei Ascend NPUs.

* Enhance README with FLUX serving recipe

Updated the README to include serving instructions for FLUX.1-dev with Huawei Ascend NPUs.

### [5defb52](https://github.com/vipshop/cache-dit/commit/5defb52e21cae8a59e300d8869a268940d7b4601)

- **作者**: cflin27
- **时间**: 2026-12-07T04:40:16Z
- **提交信息**: feat(serve): add single-NPU Ascend serving (#1474)

* feat(serve): add single-NPU Ascend serving

* fix(ray): make owned runtime shutdown idempotent

* test(serving): cover Ascend object store placement

* docs(serve): add Ascend NPU recipe to CLI skill

Signed-off-by: cflin27 <340483201+cflin27@users.noreply.github.com>

* feat(generate): support single-NPU Ray execution

Signed-off-by: cflin27 <340483201+cflin27@users.noreply.github.com>

---------

Signed-off-by: cflin27 <340483201+cflin27@users.noreply.github.com>

### [88db7a8](https://github.com/vipshop/cache-dit/commit/88db7a8ff0406d3f5a35acc9c8883685cfa2f86c)

- **作者**: cflin27
- **时间**: 2026-12-07T04:04:11Z
- **提交信息**: feat(quantization): add MindIE-SD dynamic INT8 (#1475)

* feat(quantization): add MindIE-SD dynamic INT8

* fix(quantization): harden MindIE-SD capability probing

* fix(quantization): reject retries after incomplete MindIE-SD conversion

* docs: describe Ascend dynamic INT8 performance trade-offs

* test: cover MindIE-SD regional quantization boundaries

* docs: document measured selective MindIE-SD INT8 configuration

* Use w8a8_npu with automatic MindIE-SD dispatch

Signed-off-by: cflin27 <340483201+cflin27@users.noreply.github.com>

---------

Signed-off-by: cflin27 <340483201+cflin27@users.noreply.github.com>

### [0a31d37](https://github.com/vipshop/cache-dit/commit/0a31d370ba29f44e5bde8356741129b46cdd056f)

- **作者**: Abide
- **时间**: 2026-12-07T03:25:17Z
- **提交信息**: fix(caching): reset LTX-2 _cache_forward_marker with the cache context on each pipeline call (#1483)

The marker kept the geometry of the previous call, so a call after one with a
different batch size ran its first forward off-cache without advancing the new
context's step counter, shifting the static cache schedule. Fixes #1482.

Co-authored-by: Nyxbyb <nyxbyb@users.noreply.github.com>

### [3f26665](https://github.com/vipshop/cache-dit/commit/3f2666576e4a4244cbb2d2c847fd233cab08677b)

- **作者**: Abide
- **时间**: 2026-12-07T03:23:27Z
- **提交信息**: fix(wan_s2v): expand FramePack motion grid sizes to the batch size (#1484)

The motion RoPE grid sizes had one row, so only the first sample got motion
RoPE when batch size > 1. Fixes #1461.

Co-authored-by: Nyxbyb <nyxbyb@users.noreply.github.com>

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98454
- **最后更新**: 2026-12-08T07:43:55Z

## 提交统计

- **昨日提交总数**: 100
- **提交者数量**: 69
- **主要提交者**: Luciano Martins, Dylan, Guan-Ming Chiu

## AI分析总结

# vLLM 昨日提交分析（共 100 条）

## 1. 主要更新类型

- **性能优化**占比最高，集中在 ROCm/AMD 与 XPU 后端内核、MoE 路由融合、Spec Decode 及 CUDA Graph 方向。
- **Bug 修复**数量次之，覆盖调度器、KV 缓存、KV Offload、多模态加载、前端参数语义等关键链路。
- **功能新增**约 12 条，包括新模型支持、分布式通信优化与新 API 端点。
- **基础设施与 CI** 活跃：Buildkite 修复、AMD/XPU 测试迁移、类型检查工具由 mypy 迁移到 ty。
- **重构**主要体现在 Rust 前端注册表化改造与 endpoint 插件机制；纯文档更新很少。

## 2. 关键变更及与项目方向的关系

- **ROCm/AMD 与多硬件生态持续深化**（约 20 条）：Qwen4 GDN 预填充融合、DeepEP FP8/FP4 直接消费、AITER FlyDSL top-k、amk-kernels 初始集成（DeepSeek-V4.1-Flash DEP8）、expandable segments 内存修复等。XPU 侧新增 ZesXPU 平台抽象、NUMA 自动绑定、Qwen3.5 序列并行，Intel 编译缓存亦有修复。这直接服务 README 中"cheap serving"的愿景——通过硬件多元化降低推理成本，扩大"everyone"的覆盖面。
- **Spec Decode 技术栈完善**：DFlash 与 PCP/PP 支持、draft 温度缩放、SDSA 索引复用、Nemotron Shortcut 稀疏重拟合、有序专家求和修复等，围绕 NVIDIA Nemotron 系列构建完整投机解码方案，推动其从实验特性走向生产可用，呼应"fast"目标。
- **KV Offload / KV Connector 成熟化**：canonical_kv 选项、滑动窗口块 ID 刷新、并发前缀跟踪、Mooncake 容错、按需构建卸载密钥（减少常驻内存）、混合 MLA 页大小定制，分层 KV 管理正成为长上下文 serving 的核心竞争力。
- **分布式优化**：DCP 分组可跨不同 KV 头数，为 MLA 类模型弹性部署铺路；相关修复提升大规模部署稳定性。
- **MoE 性能路径**：muse_spark_routing 的 256 专家 top-8 偏差 sigmoid 融合路由、DeepGEMM FP8 直接消费、DiffusionGemma 融合内核，持续压低 MoE serving 开销。
- **多模态扩展**：DeepSeek-OCR、ColQwen3、Idefics3 等统一接入 `mm_device_do_normalize`，新增 Phi-4-reasoning-vision 编码器 CUDA Graph、GLM-ASR 打包变长音频编码优化，语音与视觉模态投入加大。
- **Rust 前端演进**：MultimodalRegistry、RendererRegistry、ModelRegistry 三项注册表化改造替换硬编码表，降低新模型接入门槛；新增 `/v1/messages/render` 端点并快速迭代移除；修复显式零 `repetition_penalty`、EPD 代理错误透传、`/tokenize` 空工具数组等 API 语义问题。
- **API 语义一致性收紧**：prompt_logprobs 与 beam search 冲突拒绝、stop strings 与 skip_tokenizer_init 冲突拒绝。

## 3. 项目影响与潜在意义

- AMD、XPU 等平台的持续投入表明 vLLM 正摆脱单一硬件依赖，对企业级多云部署意义显著。
- 调度器、EC 缓存、KV Connector 关键路径的竞态与内存泄漏修复，直接提升生产稳定性。
- CI 修复集中在 pod 隔离下的大模型下载、MoE 评测与 B200 夜间任务，降低维护成本、加快合并速度。
- endpoint plugin 启动/清理钩子（#65546）为外部插件生态提供正式扩展点。
- 大量 Co-authored-by 指向 Claude、Codex、vllm-agent，显示项目已深度采纳 AI 辅助协作模式。

## 4. 值得关注的技术点

- **mypy → ty 迁移**（#30960 及多条 CI 跟随修复）：全仓库类型检查工具链重大切换，影响开发流程。
- **muse_spark_routing**：MoE 路由定制化融合实现的新方向。
- **DCP 跨 KV 头分组**与**KV 密钥按需构建**：弹性部署与内存优化的关键设计。
- **pyzes/NUMA 感知平台**：为 Intel 加速卡生产部署打基础。

## 5. 整体发展影响

结合 README"Easy, fast, and cheap LLM serving for everyone"的定位，昨日提交呈现三条主线：以 ROCm、XPU 等多后端适配降低"cheap"门槛，以 Spec Decode 与内核融合兑现"fast"承诺，以 Rust 前端注册表化、插件钩子和 API 语义修复提升"easy"与可扩展性。KV Connector 家族与分布式优化的密集迭代在为长上下文、大规模生产部署夯实基础。总体而言，vLLM 已进入"核心功能成熟、转向稳定性打磨与生态扩张并重"的阶段，对希望在 AMD/Intel 硬件或长上下文场景落地的团队具有直接参考价值。

## 详细提交记录

### [b6b1bf9](https://github.com/vllm-project/vllm/commit/b6b1bf902026d7dbcfef016bc417e3f6ce166a68)

- **作者**: Hongxia Yang
- **时间**: 2026-12-07T23:59:46Z
- **提交信息**: [Perf][ROCm][Qwen4Exp][4/N] Fused GDN prefill under prefix caching (#72099)

Signed-off-by: Hongxia Yang <hongxia.yang@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [3348df7](https://github.com/vllm-project/vllm/commit/3348df71ee3a895a5c5cf85fb3cfb6f1ccee9003)

- **作者**: Luciano Martins
- **时间**: 2026-12-07T23:44:57Z
- **提交信息**: [Perf][Model] Fused Triton kernels and zero-sync multi-request batching in DiffusionGemma (#60663)

Signed-off-by: Luciano Martins <lucianommartins@users.noreply.github.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Luciano Martins <lucianommartins@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [24571a0](https://github.com/vllm-project/vllm/commit/24571a06873150cf15750fc1f50d6c919691c82c)

- **作者**: Andrii Skliar
- **时间**: 2026-12-07T23:42:33Z
- **提交信息**: [Bugfix] Nemotron VL: build the vision final LayerNorm when the config enables it (#72008)

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>

### [898402f](https://github.com/vllm-project/vllm/commit/898402fec02c8ba5a3489e15f29d4fa0c8bc7a7d)

- **作者**: jatseng-ai
- **时间**: 2026-12-07T22:59:18Z
- **提交信息**: [Model] Plumb swiglu_limit through Cohere2Moe (#61508)

Signed-off-by: jatseng-ai <jatseng@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [1b6156d](https://github.com/vllm-project/vllm/commit/1b6156d39574cb872a201e3b18cd82a8f4586c3b)

- **作者**: Zhaowei Gu
- **时间**: 2026-12-07T22:57:55Z
- **提交信息**: [Bugfix][Benchmark] Default --hf-split to train for the conversation HF datasets (#70423)

Signed-off-by: Zhaowei Gu <83746079+zw-g@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [6a7636c](https://github.com/vllm-project/vllm/commit/6a7636cd4600fc6807288a63a57a744bee35a7da)

- **作者**: bnellnm
- **时间**: 2026-12-07T21:58:35Z
- **提交信息**: [MoE] Consume expanded DeepEP FP8/FP4 rows directly in DeepGEMM (#68224)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Signed-off-by: Bill Nell <bnell@redhat.com>
Signed-off-by: bnellnm <49004751+bnellnm@users.noreply.github.com>
Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Misha Goin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5f0284c](https://github.com/vllm-project/vllm/commit/5f0284c6458cecccbf39b64c4d64962c11a5945e)

- **作者**: Simon Danielsson
- **时间**: 2026-12-07T21:53:14Z
- **提交信息**: [CI] Fix ty error in test_endpoint_plugins (#72556)

Signed-off-by: simondanielsson <simon.danielsson99@hotmail.com>

### [b0cc85e](https://github.com/vllm-project/vllm/commit/b0cc85e6a8ac3b587820db833822003a97ee9613)

- **作者**: olka-amd
- **时间**: 2026-12-07T21:42:51Z
- **提交信息**: [Spec Decode][PP] Let models declare the dtype of their aux hidden states (#71024)

Signed-off-by: Oleksandr Kachur <oleksandr.kachur@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [898b076](https://github.com/vllm-project/vllm/commit/898b0768b410d374bb135b6a0142e8d6aad4a652)

- **作者**: Orkhan Huseynli
- **时间**: 2026-12-07T21:24:45Z
- **提交信息**: [Bugfix][Frontend] Reject `prompt_logprobs` with beam search (#72107)

Signed-off-by: Orkhan Huseynli <orkhan.huseyn@outlook.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [33b6976](https://github.com/vllm-project/vllm/commit/33b69769d0bdad2d5204432302725057734842c6)

- **作者**: afriedri-amd
- **时间**: 2026-12-07T21:23:15Z
- **提交信息**: [Bugfix][ROCm][MiniMax-M3] Turn the glue paths off for packed MXFP4 shared experts (#72521)

Signed-off-by: Andy Friedrich <afriedri@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>

### [ad1d7b4](https://github.com/vllm-project/vllm/commit/ad1d7b40531aad1947864300a96edcfa13918985)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-07T20:47:58Z
- **提交信息**: [CI] Fix silently skipped Buildkite jobs and right-size mithril-h100-pool steps (#71856)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Signed-off-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [54d590d](https://github.com/vllm-project/vllm/commit/54d590dfea08569e5b366ac52fa78aea37015697)

- **作者**: tamerrkanak
- **时间**: 2026-12-07T20:08:17Z
- **提交信息**: [Bugfix] Apply session.update language and prompt to Qwen3-ASR realtime (#61031)

Signed-off-by: Tamer Kanak <tamer.kanak@mankyazilim.com.tr>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [06ff18d](https://github.com/vllm-project/vllm/commit/06ff18d69e2b295b140984d8410810d168cf3a13)

- **作者**: Luciano Martins
- **时间**: 2026-12-07T20:07:31Z
- **提交信息**: [Perf][Model][Multimodal] Batch Gemma 4 vision pooler and fuse vision/audio RMSNorm and 2D RoPE (#60478)

Signed-off-by: Luciano Martins <lucianommartins@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [33d6db7](https://github.com/vllm-project/vllm/commit/33d6db79bc94dced37ded140e20b445a2949ee1b)

- **作者**: Pete Tanski
- **时间**: 2026-12-07T20:05:02Z
- **提交信息**: [Frontend] Add endpoint plugin startup and cleanup hooks (#65546)

Signed-off-by: Pete Tanski <216797+pdtgct@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2dcc6d1](https://github.com/vllm-project/vllm/commit/2dcc6d11d2d0de81e48590d39b2e34bcd65aa6d0)

- **作者**: fxmarty-amd
- **时间**: 2026-12-07T19:50:09Z
- **提交信息**: [ROCm] Allocate the sharded-RDT receive arena outside expandable segments (#72525)

Signed-off-by: Felix Marty <Felix.Marty@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c1977b1](https://github.com/vllm-project/vllm/commit/c1977b1832a096561a721576ddd2567d49107b52)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-07T19:49:12Z
- **提交信息**: [CI][ROCm] Run the watermarking e2e and compatibility tests on AMD (#71971)

Signed-off-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4fb7750](https://github.com/vllm-project/vllm/commit/4fb7750de9ad1a8b355fa80b3350e562fdc40aea)

- **作者**: Hongkuan Zhou
- **时间**: 2026-12-07T19:22:37Z
- **提交信息**: [Feature] Report engine idle state with iteration metrics (#69821)

Signed-off-by: hongkuanz <hongkuanz@nvidia.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Benjamin Chislett <bchislett@nvidia.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [9141342](https://github.com/vllm-project/vllm/commit/9141342719b712493102f2455b2a2c683a6666c7)

- **作者**: Andrii Skliar
- **时间**: 2026-12-07T19:19:02Z
- **提交信息**: [Spec Decode] DFlash: no KV slot for a query position past the context limit (#71874)

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>

### [066f907](https://github.com/vllm-project/vllm/commit/066f907cfc8427682f34bbc970616e02df6bb75d)

- **作者**: David Cheung
- **时间**: 2026-12-07T19:11:20Z
- **提交信息**: [Perf][MoE] Route 256-expert top-8 biased sigmoid with muse_spark_routing (#71718)

Signed-off-by: David Cheung <d7cheung@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [39cac0d](https://github.com/vllm-project/vllm/commit/39cac0da3368f29bbda9e2bff41469a66156e713)

- **作者**: Yufeng He
- **时间**: 2026-12-07T19:08:18Z
- **提交信息**: [Bugfix][Frontend] Allow opt-in prompt id reuse without a KV connector (#62333)

Signed-off-by: Yufeng He <40085740+he-yufeng@users.noreply.github.com>
Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Martin Hickey <martin.hickey@ie.ibm.com>

### [8c6e63b](https://github.com/vllm-project/vllm/commit/8c6e63b067f247263b97460e6f39be51e8b44d78)

- **作者**: Markus Hartikainen
- **时间**: 2026-12-07T19:06:45Z
- **提交信息**: [ROCm][DSv4.1] Cache compiled launchers in gfx942 large-step MoE (#72065)

Signed-off-by: Markus Hartikainen <markus.hartikainen@amd.com>

### [3b3ffc9](https://github.com/vllm-project/vllm/commit/3b3ffc977c2acdaebfd3b02ac61ad88584266408)

- **作者**: Lei-010
- **时间**: 2026-12-07T17:28:12Z
- **提交信息**: [Bugfix][SM120] Admit SM120 to the flattened device-query-lens path (#65527)

Signed-off-by: Lei-010 <jackyzhao010@hotmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [025fef0](https://github.com/vllm-project/vllm/commit/025fef082a7791d391c0943b8f0bce1fbe327cf4)

- **作者**: Or Ozeri
- **时间**: 2026-12-07T16:56:23Z
- **提交信息**: [KV Offload] Reserve a committed load with pins until it is read (#71363)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [72e544e](https://github.com/vllm-project/vllm/commit/72e544e17c2521c74cf77c5cbe19ef5f27b1f6d2)

- **作者**: Wei-Cheng (Wayne) Chiu
- **时间**: 2026-12-07T16:40:20Z
- **提交信息**: [Test] Run the TRTLLM-Gen MoE tests only on SM10x (#69187)

Signed-off-by: WEI CHENG CHIU <waynehacking8@gmail.com>

### [5cc33cd](https://github.com/vllm-project/vllm/commit/5cc33cdaa757c1911cc0b53569f723b9586cb452)

- **作者**: fxmarty-amd
- **时间**: 2026-12-07T16:27:10Z
- **提交信息**: [Quantization][ROCm] Remove `AITER_BF16_FP8_MOE_BOUND` patching in vLLM following AITER 0.1.29 bump (#68160)

Signed-off-by: Felix Marty <Felix.Marty@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ea1e6f6](https://github.com/vllm-project/vllm/commit/ea1e6f65f2fec8acafa150f4bea697fbee75bb61)

- **作者**: Shaun Kotek
- **时间**: 2026-12-07T16:02:10Z
- **提交信息**: [Spec Decode] Add draft temperature scaling (#72219)

Signed-off-by: Roi Koren <roik@nvidia.com>
Signed-off-by: Shaun Kotek - Nvidia <skotek@nvidia.com>
Co-authored-by: Roi Koren <roik@nvidia.com>
Co-authored-by: Codex <noreply@openai.com>

### [ed96227](https://github.com/vllm-project/vllm/commit/ed962278a18bc75db255201350eecedf09047158)

- **作者**: Shaun Kotek
- **时间**: 2026-12-07T16:02:05Z
- **提交信息**: [Spec Decode][Nemotron Shortcut] Reuse SDSA indices across MTP drafts (#72213)

Signed-off-by: Roi Koren <roik@nvidia.com>
Signed-off-by: Shaun Kotek - Nvidia <skotek@nvidia.com>
Co-authored-by: Roi Koren <roik@nvidia.com>
Co-authored-by: Codex <noreply@openai.com>

### [360b548](https://github.com/vllm-project/vllm/commit/360b54871d3afeb0416a84df2b06a73e530f0e2f)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-07T15:43:48Z
- **提交信息**: [ROCm][Test] Allow one e4m3 step in the MLA RoPE fused fp8 cache check (#71986)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3db01e5](https://github.com/vllm-project/vllm/commit/3db01e548699eb6c81d808ad7f9fed6809bdb0a3)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-07T15:33:43Z
- **提交信息**: [CI][ROCm] Use amd-smi instead of rocm-smi in CI scripts and collect_env (#71470)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ed1cd10](https://github.com/vllm-project/vllm/commit/ed1cd1018722a0bfc2d9a0db5b94e161b7dfb4f7)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-07T15:31:57Z
- **提交信息**: [ROCm][Bugfix] Use expandable segments under the extensible KV cache's torch memory cap (#69994)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Signed-off-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <AndreasKaratzas@users.noreply.github.com>

### [089e055](https://github.com/vllm-project/vllm/commit/089e0552cee6d7dea8a0cbd5a84b702da1b76459)

- **作者**: Andrii Skliar
- **时间**: 2026-12-07T15:09:46Z
- **提交信息**: [CI] Import quantization.fp8 in test_moe_layer to fix the ty pre-commit hook (#72491)

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>

### [6c22c50](https://github.com/vllm-project/vllm/commit/6c22c50e23c20b2fe80ee912246b2e1a377a91ec)

- **作者**: Harry Mellor
- **时间**: 2026-12-07T14:01:05Z
- **提交信息**: [Transformers backend] Migrate Param2MoE (#72421)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ba7c197](https://github.com/vllm-project/vllm/commit/ba7c197131835d9505901b34c72bcf41e5e47b9f)

- **作者**: Maxwill Lin
- **时间**: 2026-12-07T14:00:52Z
- **提交信息**: [Bugfix][Frontend] Reject stop strings when skip_tokenizer_init is set (#46310)

Signed-off-by: EazyReal <8047065+EazyReal@users.noreply.github.com>
Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: EazyReal <8047065+EazyReal@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Martin Hickey <martin.hickey@ie.ibm.com>

### [cf73bda](https://github.com/vllm-project/vllm/commit/cf73bdab69e0ca003ac5966c08773c7df373535f)

- **作者**: Harshal Adhav
- **时间**: 2026-12-07T13:48:34Z
- **提交信息**: [Bugfix][Whisper] Add HF temperature fallback for greedy transcription serving (#58274)

Signed-off-by: Harshal Adhav <harshal.adhav@amd.com>
Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [45efe47](https://github.com/vllm-project/vllm/commit/45efe472b59f4a474c84309c32c5d33ed7db78d4)

- **作者**: YannikHinteregger
- **时间**: 2026-12-07T13:30:26Z
- **提交信息**: [KVConnector][NIXL] Pair push-mode requests by router transfer_id (#59758)

Signed-off-by: Yannik Hinteregger <37209495+YannikHinteregger@users.noreply.github.com>
Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [55f69b9](https://github.com/vllm-project/vllm/commit/55f69b96d1a0f620bcecfb6c2416bab119efbbf8)

- **作者**: Tony Lin
- **时间**: 2026-12-07T13:29:44Z
- **提交信息**: [Lora][EPLB] fast fail when EPLB and LoRA are enabled together (#72374)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [26fef55](https://github.com/vllm-project/vllm/commit/26fef55e2ad5c8a8e68af1221535e7ea14d1c54d)

- **作者**: PulkYEEEET
- **时间**: 2026-12-07T13:27:53Z
- **提交信息**: [Cleanup][Attention] Remove unused slot_mapping from 4 backend metadata classes (#62951)

Signed-off-by: Pulkit <63522547+PulkitRaju@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ff259e1](https://github.com/vllm-project/vllm/commit/ff259e1a4abdf602ebfd05dbfc469e94a8fd94c4)

- **作者**: lkhun9311
- **时间**: 2026-12-07T13:14:40Z
- **提交信息**: [Bugfix][KV Offload] Refresh sliding-window block ids from the scheduler on cache reset (#72220)

Signed-off-by: lkhun9311 <96328441+lkhun9311@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [477c8cb](https://github.com/vllm-project/vllm/commit/477c8cb898a3ba4782b9663878bec5df12e827f3)

- **作者**: TongLiu678
- **时间**: 2026-12-07T13:13:44Z
- **提交信息**: [Bugfix][KV Offload] Track shared running T1 prefixes across concurrent requests in ARC (#72328)

Signed-off-by: Tong Liu <tongliu6556@gmail.com>
Co-authored-by: Tong Liu <tongliu6556@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [dca8619](https://github.com/vllm-project/vllm/commit/dca8619564d63edb6de41a180f8a9a2fcfc83733)

- **作者**: Fuwei Yang
- **时间**: 2026-12-07T13:03:22Z
- **提交信息**: [Bugfix][ROCm] Keep MoE weight padding across a direct weight reload (#71171)

Signed-off-by: amd-fuweiy <fuweiy@amd.com>

### [cbe3a90](https://github.com/vllm-project/vllm/commit/cbe3a905e9e3ad7ad86a8e91447435aee4d4f2db)

- **作者**: Yicong Wang
- **时间**: 2026-12-07T12:49:36Z
- **提交信息**: [Spec Decode][PCP] Support DFlash and DFlash2 with PCP (#71571)

Signed-off-by: wangyicong <wangyicong@bytedance.com>
Co-authored-by: Codex <noreply@openai.com>

### [ce248ab](https://github.com/vllm-project/vllm/commit/ce248ab7797df100d6208b0f72c4b8649c63b63b)

- **作者**: Bugen Zhao
- **时间**: 2026-12-07T12:49:29Z
- **提交信息**: [Rust Frontend] Drop the smg parser comparison from the `vllm-parser` benches (#72172)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b310e7a](https://github.com/vllm-project/vllm/commit/b310e7ae8b217de4844567d6ffac828b0b19e748)

- **作者**: ANKIT KUMAR JHA
- **时间**: 2026-12-07T12:40:32Z
- **提交信息**: [ROCm][Bugfix] Fix breakable cudagraph defaults for GLM DSA (#68946)

Signed-off-by: Ankit Kumar Jha <ankit.k.jha2005@gmail.com>
Signed-off-by: Ankit847234 <ankit.k.jha2005@gmail.com>
Co-authored-by: Ankit Kumar Jha <ankit.k.jha2005@gmail.com>

### [bbcedd6](https://github.com/vllm-project/vllm/commit/bbcedd664a8d158f06dab28dffe542323a24c7ec)

- **作者**: Jee Jee Li
- **时间**: 2026-12-07T12:39:47Z
- **提交信息**: [Bugfix][Mamba] Handle unaligned Kimi K3 state rows in Triton gather (#72413)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [631b376](https://github.com/vllm-project/vllm/commit/631b376022d507a5399d9548478b98be7543c65c)

- **作者**: stefankoncarevic
- **时间**: 2026-12-07T12:34:52Z
- **提交信息**: [ROCm][CI] Restore the fnuz normalize mock after test_moe_layer_no_parallel (#72432)

### [e07cf4b](https://github.com/vllm-project/vllm/commit/e07cf4be9f4f1954597f6ec854f293f73e172d3a)

- **作者**: Harry Mellor
- **时间**: 2026-12-07T12:32:17Z
- **提交信息**: Migrate from `mypy` to `ty` (#30960)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3226ee4](https://github.com/vllm-project/vllm/commit/3226ee460f7f7bf298f8349b6e4cc1b919de350f)

- **作者**: stefankoncarevic
- **时间**: 2026-12-07T12:32:09Z
- **提交信息**: [ROCm][DSv4.1] Import amd_kernels in akr_experts.post_load only when a layer needs it (#72441)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [b70fe31](https://github.com/vllm-project/vllm/commit/b70fe318652a007e5acc9ae11840f705ec409448)

- **作者**: stefankoncarevic
- **时间**: 2026-12-07T12:31:16Z
- **提交信息**: [CI][Pooling] Fix the PoolingRunner unsupported task test after #56805 (#72430)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [a9e1beb](https://github.com/vllm-project/vllm/commit/a9e1beb424bdec11a37919e108797d0cc01799fb)

- **作者**: Harry Mellor
- **时间**: 2026-12-07T12:02:29Z
- **提交信息**: [CI] Process stale items oldest first and stop exempting drafts (#72440)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c1cfda7](https://github.com/vllm-project/vllm/commit/c1cfda79fab0edf9994f48a5124dc504430925d8)

- **作者**: TomerBN-Nvidia
- **时间**: 2026-12-07T11:23:27Z
- **提交信息**: [Bugfix][Model] Preserve Nemotron Shortcut MXFP8 scale addresses (#71541)

Signed-off-by: tbarnatan <tbarnatan@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9bc64da](https://github.com/vllm-project/vllm/commit/9bc64da0e383ab5017a8cca47e4264ec0dc8317f)

- **作者**: TomerBN-Nvidia
- **时间**: 2026-12-07T11:23:16Z
- **提交信息**: [Bugfix][Model] Track Nemotron Shortcut expert refits (#71540)

Signed-off-by: tbarnatan <tbarnatan@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [46996af](https://github.com/vllm-project/vllm/commit/46996afaef52b75cc74132d197b55ecf4899395b)

- **作者**: Bugen Zhao
- **时间**: 2026-12-07T11:10:18Z
- **提交信息**: [Rust Frontend] Replace the multimodal model tables with a `MultimodalRegistry` (#72174)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3352c54](https://github.com/vllm-project/vllm/commit/3352c544f41c64bf52df70b273ae8918dbdf06bc)

- **作者**: Bugen Zhao
- **时间**: 2026-12-07T11:10:18Z
- **提交信息**: [Rust Frontend] Select renderers through a RendererRegistry (#72202)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [515a23c](https://github.com/vllm-project/vllm/commit/515a23cd7596df71dd6549451fc83a01e0dd39f3)

- **作者**: Bugen Zhao
- **时间**: 2026-12-07T11:10:18Z
- **提交信息**: [Rust Frontend] Select parsers through a `ModelRegistry` (#72173)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4355860](https://github.com/vllm-project/vllm/commit/43558607b25d8188380a3a1d11627d7a41e3511e)

- **作者**: Bugen Zhao
- **时间**: 2026-12-07T11:08:45Z
- **提交信息**: [Rust Frontend] Take tiktoken options from the effective model config (#72366)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [04493a5](https://github.com/vllm-project/vllm/commit/04493a58325153c58b373ef0546ddc87a6ef036a)

- **作者**: bzsuni
- **时间**: 2026-12-07T10:36:48Z
- **提交信息**: [Bugfix] Preserve attention sinks in FlashAttention DCP (#67206)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>
Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4064369](https://github.com/vllm-project/vllm/commit/4064369ebcca527d8a38bffc38090d50cd81561b)

- **作者**: Dylan
- **时间**: 2026-12-07T10:22:07Z
- **提交信息**: [Rust Frontend][gRPC] Let the worker match stop strings for GrpcLlm (#71599)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [eadede4](https://github.com/vllm-project/vllm/commit/eadede43a8c60aba933b6b8d9753f6276adcab3a)

- **作者**: Hexiang Wang
- **时间**: 2026-12-07T10:20:02Z
- **提交信息**: [KV Connector][Mooncake] Add opt-in canonical_kv for only_restores_canonical_kv (#71196)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [0370af5](https://github.com/vllm-project/vllm/commit/0370af5d05760ef920155f5d7f782f1629a3f1e9)

- **作者**: Hexiang Wang
- **时间**: 2026-12-07T10:19:27Z
- **提交信息**: [KV Connector] Add opt-in canonical_kv to SimpleCPUOffloadConnector (#71862)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [0ae5be2](https://github.com/vllm-project/vllm/commit/0ae5be2083fd34bca563d11e0ea8501f745c1b57)

- **作者**: Hexiang Wang
- **时间**: 2026-12-07T10:19:24Z
- **提交信息**: [Bugfix][KV Connector][ROCm] Mooncake: tolerate padded KV storage when picking packed rows (#71195)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [956f8ff](https://github.com/vllm-project/vllm/commit/956f8ff941cc3027e7efd71a6314a28b9a3926ea)

- **作者**: TomerBN-Nvidia
- **时间**: 2026-12-07T10:18:44Z
- **提交信息**: [Bugfix][Model] Allow bucketed Nemotron Shortcut sparse refits (#71546)

Signed-off-by: tbarnatan <tbarnatan@nvidia.com>

### [7d43f96](https://github.com/vllm-project/vllm/commit/7d43f96cb072a820569f881084f005ca097e6807)

- **作者**: xaguilar-amd
- **时间**: 2026-12-07T10:07:17Z
- **提交信息**: [ROCm][Perf][gfx942] Use AITER's FlyDSL top-k for DSA indexer decode on gfx942 (#69700)

Signed-off-by: Xavier Aguilar <xavier.aguilarfruto@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>

### [b942cd2](https://github.com/vllm-project/vllm/commit/b942cd2306bcaa0116495e8337051f604c8ce4d7)

- **作者**: TomerBN-Nvidia
- **时间**: 2026-12-07T10:01:38Z
- **提交信息**: [Bugfix][Model Loader] Allow draft-only reloads with shared weights (#71542)

Signed-off-by: tbarnatan <tbarnatan@nvidia.com>

### [4ac1cfd](https://github.com/vllm-project/vllm/commit/4ac1cfd5f78a3001f3e2edb614398617417ac2e8)

- **作者**: zibuyu
- **时间**: 2026-12-07T09:48:31Z
- **提交信息**: [Feature] Let models opt into DCP groups spanning KV heads (#72222)

Signed-off-by: zibuyu <zibuyu423@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [590ba96](https://github.com/vllm-project/vllm/commit/590ba965f9552ed70e3e3c7af075d48c0ce89798)

- **作者**: Jee Jee Li
- **时间**: 2026-12-07T09:18:47Z
- **提交信息**: [Bugfix][LoRA] Reject tower/connecter LoRA with --mm-encoder-tp-mode data (#72348)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [f1e1753](https://github.com/vllm-project/vllm/commit/f1e17534d73bc7a46ae1add596d8376faae92e1d)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-07T09:12:41Z
- **提交信息**: [MM] Support mm_device_do_normalize for DeepSeek-OCR (#71612)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [3d1e387](https://github.com/vllm-project/vllm/commit/3d1e3872ddfab8eb73205499c3a8d95c4323581e)

- **作者**: TomerBN-Nvidia
- **时间**: 2026-12-07T09:09:12Z
- **提交信息**: [Feature][Model] Add ordered Nemotron Shortcut expert sums (#71555)

Signed-off-by: tbarnatan <tbarnatan@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4a5af92](https://github.com/vllm-project/vllm/commit/4a5af92730c77064ca90174b69af91d4fd3b9a05)

- **作者**: GuorongYe
- **时间**: 2026-12-07T09:00:56Z
- **提交信息**: [EC] Reuse ready producer CPU encodings after GPU cache misses (#71228)

Signed-off-by: grYe99 <guorongye99@gmail.com>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: Tianyu Guo <guoty@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [643dfc8](https://github.com/vllm-project/vllm/commit/643dfc8a61e2060e9ea1d5d1fb9a7cd5af959fbd)

- **作者**: Hemant Kumar
- **时间**: 2026-12-07T08:59:13Z
- **提交信息**: [Bugfix][Scheduler] Free encoder cache hits on zero-token waiting skip (#70242)

Signed-off-by: Hemant <heman10x@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2d66914](https://github.com/vllm-project/vllm/commit/2d6691427b32f99c8308463f2593ff19e3591bc1)

- **作者**: Itay Etelis
- **时间**: 2026-12-07T08:55:24Z
- **提交信息**: [Perf][KV Offload] Build offload keys on demand (#71493)

Signed-off-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ca20f86](https://github.com/vllm-project/vllm/commit/ca20f8686a2cc4af5f4362af18e4240cc59e1318)

- **作者**: liuzhenwei
- **时间**: 2026-12-07T08:48:45Z
- **提交信息**: [Bugfix][Compile] Patch backend empty_cache in CUDAGraphWrapper when gc_disable=True (#71735)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d83ffa9](https://github.com/vllm-project/vllm/commit/d83ffa9bd374e69ce77d5767480d5c2f77085ecb)

- **作者**: ZhouXiaoya25
- **时间**: 2026-12-07T08:30:54Z
- **提交信息**: [XPU][UT] Tolerate top-k near-ties in test_fp32_cache_state (#71475)

Signed-off-by: ZhouXiaoya25 <xiaoya.zhou@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [aa151b4](https://github.com/vllm-project/vllm/commit/aa151b40925e42a20c79475660c3d84555687af9)

- **作者**: Eric
- **时间**: 2026-12-07T07:39:55Z
- **提交信息**: [Bugfix][KVConnector] Drain preemptions before V2 request updates (#59410)

Signed-off-by: feichai0017 <songguocheng348@gmail.com>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [41b506e](https://github.com/vllm-project/vllm/commit/41b506ea7a163f15621f5fa62463bb07580064ef)

- **作者**: Banghao Xu
- **时间**: 2026-12-07T07:36:37Z
- **提交信息**: [MM][CG] Add encoder CUDA graph support for Phi-4-reasoning-vision (#69223)

Signed-off-by: shuoyue21 <xbh2002@outlook.com>
Signed-off-by: forward <xbh2002@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [cf1f282](https://github.com/vllm-project/vllm/commit/cf1f2823a1e34d5087c0926b27d7028d6166acdd)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-07T07:28:56Z
- **提交信息**: [CI] Fix DeepSeek-V2-Lite EPLB and >50GB DeepSeek-V4.1 Xet downloads under pod isolation (#72261)

Signed-off-by: Kevin Luu <51931015+khluu@users.noreply.github.com>

### [486a9b1](https://github.com/vllm-project/vllm/commit/486a9b171d0e956e25d4883b3dcd9e4a6f92fa1e)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-07T07:15:34Z
- **提交信息**: [CI] Fix B200 nightly Mooncake PD and Qwen3 EPLB under pod isolation (#72052)

Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7a967d4](https://github.com/vllm-project/vllm/commit/7a967d47bdc930d87d274d823095d929332478dd)

- **作者**: yeyueer
- **时间**: 2026-12-07T07:13:05Z
- **提交信息**: [Perf] Packed varlen audio encoder for fixed-window transformer encoder (GLM-ASR) (#71298)

Signed-off-by: yeyueer <18829345871@163.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <antigravity@google.com>

### [a3e7c0e](https://github.com/vllm-project/vllm/commit/a3e7c0ea8db0c365f0c971466d0e15040be426c4)

- **作者**: Ylean
- **时间**: 2026-12-07T07:04:19Z
- **提交信息**: [Bugfix][Multimodal] Count the multichannel audio decode in the request budget (#72071)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [43c7ceb](https://github.com/vllm-project/vllm/commit/43c7ceb404984958e8627399093e0f9878d38727)

- **作者**: recky-c
- **时间**: 2026-12-07T07:02:58Z
- **提交信息**: [Bugfix][Core] Apply backend customize_spec to hybrid MLA page sizing (#70960)

Signed-off-by: gcw_DTa4OOyR <akIbL05P0REysxO0.gcw_DTa4OOyR@noreply.gitcode.com>
Co-authored-by: gcw_DTa4OOyR <akIbL05P0REysxO0.gcw_DTa4OOyR@noreply.gitcode.com>

### [8e2ee50](https://github.com/vllm-project/vllm/commit/8e2ee5000d11cb402294627802043d3607c8249f)

- **作者**: Ziyang Ma
- **时间**: 2026-12-07T06:51:06Z
- **提交信息**: [XPU][CI/UT] Enable callback serialization in test_tp_sp_generation (#72344)

Signed-off-by: RyanMa29 <ziyang.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6e6d799](https://github.com/vllm-project/vllm/commit/6e6d799e0a9345a298d10ce4d6cddb8fd3e9aff2)

- **作者**: Dylan
- **时间**: 2026-12-07T06:32:03Z
- **提交信息**: [Rust Frontend][gRPC] Remove the Render service (#71801)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6d0fdcd](https://github.com/vllm-project/vllm/commit/6d0fdcdf939c08ff8611796ced2c9a02edb38d8a)

- **作者**: Ylean
- **时间**: 2026-12-07T06:11:29Z
- **提交信息**: [Bugfix][Rust Frontend] Stop treating an explicit zero repetition_penalty as unset (#72051)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e3a63fb](https://github.com/vllm-project/vllm/commit/e3a63fb0ece6ac543ea48d14170cdf33e4bb45d9)

- **作者**: Ziyang Ma
- **时间**: 2026-12-07T06:02:15Z
- **提交信息**: [XPU][CI/Release] Publish vllm-xpu-kernels wheel and unify xpu index (#71211)

Signed-off-by: RyanMa29 <ziyang.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8999434](https://github.com/vllm-project/vllm/commit/899943466f2da961fc8b31da38a951547966b749)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-07T05:25:14Z
- **提交信息**: [MM] Support mm_device_do_normalize for ColQwen3 (#71390)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [185893d](https://github.com/vllm-project/vllm/commit/185893da3e8e113f1be3f920d163a976802fb951)

- **作者**: xiangdong
- **时间**: 2026-12-07T04:54:01Z
- **提交信息**: [XPU][CI] Add retry for flaky jobs and remove VLLM_DISABLE_COMPILE_CACHE=1 (#71457)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2da30e3](https://github.com/vllm-project/vllm/commit/2da30e3d966dfb3d02dc8f56dca8fe7a7fed0659)

- **作者**: Zhenzhong Xu
- **时间**: 2026-12-07T04:46:29Z
- **提交信息**: [XPU] bump up auto-round-lib to 0.17.0 (#71046)

Signed-off-by: Zhenzhong1 <zhenzhong.xu@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [74cb1db](https://github.com/vllm-project/vllm/commit/74cb1dba2f1c6684105fa55e88de2df4bd0244c8)

- **作者**: Avinash Paul
- **时间**: 2026-12-07T04:25:55Z
- **提交信息**: [ROCm][Disagg][CI] Add DeepSeek-V4.1-Flash to MoRIIO model catalog (#71246)

Signed-off-by: avininjamay8 <avpaul@amd.com>
Signed-off-by: lcskrishna <lollachaitanya@gmail.com>
Co-authored-by: avininjamay8 <avpaul@amd.com>
Co-authored-by: Chaitanya Sri Krishna Lolla <lollachaitanya@gmail.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [c30775e](https://github.com/vllm-project/vllm/commit/c30775e3913cf1f9bbe9a453f42a6de4752393e9)

- **作者**: Sahithi Chigurupati
- **时间**: 2026-12-07T04:03:32Z
- **提交信息**: [CI] Fix B200 nightly MoE evals: NVSHMEM env for DeepEP-LL and DeepSeek-V4-Flash startup wait (#71504)

Signed-off-by: Sahithi Chigurupati <chigurupati.sahithi@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [df69cd9](https://github.com/vllm-project/vllm/commit/df69cd9332b897b7e0f0e915cda80333cdf1a975)

- **作者**: Xinyu Chen
- **时间**: 2026-12-07T03:40:38Z
- **提交信息**: [XPU] Implement pyzes-based ZesXPUPlatform and enable auto NUMA binding (#69845)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1314849](https://github.com/vllm-project/vllm/commit/13148496dec601c2ccecb732ce9cc3c073c3e440)

- **作者**: Bugen Zhao
- **时间**: 2026-12-07T03:14:01Z
- **提交信息**: [Rust Frontend][Test] Fix intermittent handshake-timeout and pause-wait test failures, speed up grammar replay in CI (#71349)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a023f09](https://github.com/vllm-project/vllm/commit/a023f097cbb4e2e14370910525f7e3b9ced8d146)

- **作者**: Canlin Guo
- **时间**: 2026-12-07T03:09:33Z
- **提交信息**: [Rust Frontend] Add /v1/messages/render (#71286)

Signed-off-by: Canlin <canlinguosdu@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [926b9ba](https://github.com/vllm-project/vllm/commit/926b9ba5d15215e54fb0f928b00008a3b7f8159d)

- **作者**: 00CC
- **时间**: 2026-12-07T02:59:00Z
- **提交信息**: [Quantization][ROCm] Fix symmetric GPTQ loading and optimize RDNA INT4 repacking (#52637)

Signed-off-by: tangzzycc <3081129260@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [15fc3d2](https://github.com/vllm-project/vllm/commit/15fc3d2ddfbd7233862de95c86cd0a22904931dd)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-07T02:49:34Z
- **提交信息**: [MM] Support mm_device_do_normalize for Idefics3 (#71746)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [7540aa4](https://github.com/vllm-project/vllm/commit/7540aa478e14705b81c84cc32719dfc655e483d6)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-07T02:45:49Z
- **提交信息**: [Qwen3.5][XPU] Support sequence parallelism with fused all-gather/reduce-scatter GEMMs (#61644)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [feda5b1](https://github.com/vllm-project/vllm/commit/feda5b14ef7801c6909438c53a02175d3e4728c9)

- **作者**: enzodechine
- **时间**: 2026-12-07T02:42:28Z
- **提交信息**: [Bugfix][EPD] Preserve upstream status and error details in proxy responses (#54140)

Signed-off-by: runzhech <enzo9533@hotmail.com>
Signed-off-by: enzodechine <enzo9533@hotmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2e60994](https://github.com/vllm-project/vllm/commit/2e609948d8067cefeacab6217863c9a608d8719c)

- **作者**: Ahsan Saghir
- **时间**: 2026-12-07T02:03:42Z
- **提交信息**: [CI] Size torch CPU threads in spawned test children to the CPU quota (#72295)

Signed-off-by: Ahsan Saghir <ahsaghir@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [308e411](https://github.com/vllm-project/vllm/commit/308e41193fbce73b8ea67beb3c6175fc0511da71)

- **作者**: Christian Pinto
- **时间**: 2026-12-07T01:59:24Z
- **提交信息**: Enable support for Terratorch models in v2 engine (#56805)

Signed-off-by: Christian Pinto <christian.pinto@ibm.com>

### [890899c](https://github.com/vllm-project/vllm/commit/890899c762a48256ce48e1775f1ed8ac9cb7d435)

- **作者**: Shanshan Shen
- **时间**: 2026-12-07T01:53:16Z
- **提交信息**: [ROCm][Feat] Initial support for amd-kernels integration and add routes for DeepSeek-V4.1-Flash DEP8 path (#69415)

### [978ffa4](https://github.com/vllm-project/vllm/commit/978ffa43bafcb845155318edb792259d56d09106)

- **作者**: Syed Rayyan Ali
- **时间**: 2026-12-07T01:24:44Z
- **提交信息**: [Bugfix][Frontend] Treat empty tools array as no tools in /tokenize (#66535)

Signed-off-by: Ranoobaba <alisyedrayyan89@gmail.com>

### [c8bf9ba](https://github.com/vllm-project/vllm/commit/c8bf9ba4c468624eb8b9aafa6eac2dd48fdb49a0)

- **作者**: Sahithi Chigurupati
- **时间**: 2026-12-07T01:20:28Z
- **提交信息**: [Bugfix][EC] Stop the idle ECMooncake control client from busy-polling (#71497)

Signed-off-by: Sahithi Chigurupati <chigurupati.sahithi@gmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-08
**监控日期**: 2026-12-07
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8201
- **最后更新**: 2026-12-08T07:13:54Z

## 提交统计

- **昨日提交总数**: 27
- **提交者数量**: 23
- **主要提交者**: Chendi.Xue, Liuchenbing-2026, Dong1017

## AI分析总结

## 一、主要更新类型

- **性能优化**：占比最高，涵盖 MiniCPM-o、Qwen3-Omni、Wan VAE、CUDA graph、softmax kernel 等多处推理加速。
- **Bug 修复**：涉及实时会话语义水位、编码器错误传播、RoPE 缓冲初始化、torch_npu 导入顺序等。
- **硬件/后端适配**：Intel XPU、AMD ROCm、Ascend、MUSA、CUDA 多平台均有涉及。
- **CI/构建**：稳定夜间任务、预热模型权重、性能基准覆盖调整。
- **文档更新**：部署配方、贡献者名单、微信二维码。

## 二、关键变更点与项目方向的关系

- 项目定位是"人人可用的全模态模型服务"，本次提交集中强化**多硬件生态**（XPU/ROCm/Ascend/MUSA）与**全模态链路**（语音流式、图像 VAE、扩散 runner）。
- CI 加固（DNS 故障规避、权重预热）直接服务于每日构建的**服务稳定性**目标。
- 实时输入音频转写与水位修复推进了 **Realtime 会话能力**的完整落地。

## 三、对项目的影响与潜在意义

- 提升跨平台推理一致性与吞吐，降低用户部署门槛。
- 减少 CI 抖动，加快合并节奏；性能基准扩充为回归提供护栏。
- 实时语音转写补齐全模态交互闭环，增强产品可用性。

## 四、值得关注的技术点

- **VDN-H3 混合注意力 + rank-local DLO**（XPU）：分布式注意力新路径。
- **Cosmos3 注意力策略**（NVIDIA）：扩展注意力后端矩阵。
- **CFG-Zero* 走 cfg-parallel 合并路径**、**chunk-step 分组下沉至主扩散 runner**：核心执行架构重构。
- **CUDA graph 与 arena 增长解耦**、**vision softmax kernel 复用**：典型显存/图管理优化。

## 五、对项目发展的影响

结合 README 的全模态服务愿景，这批提交显示出项目正从"能跑"转向"**跑得稳、跑得快、跑得广**"：多硬件矩阵扩大可服务用户面，实时与流式优化强化全模态体验，CI 与基准体系为持续迭代提供基础设施保障。整体上，项目在保持高速提交节奏的同时，正朝着生产可用的全模态推理平台稳步演进。

## 详细提交记录

### [7a79193](https://github.com/vllm-project/vllm-omni/commit/7a7919313a5f0ea397e51152ff646fa9863a0ffb)

- **作者**: lm10-arg
- **时间**: 2026-12-07T21:35:30Z
- **提交信息**: [CI/Build] Avoid the network calls that failed AMD nightly jobs in a DNS outage (#11822)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [b019179](https://github.com/vllm-project/vllm-omni/commit/b01917984b48b40298006720efa464237666a858)

- **作者**: lm10-arg
- **时间**: 2026-12-07T19:07:58Z
- **提交信息**: [CI/Build][ROCm] Prewarm cached model weights before slow-loading AMD jobs (#11801)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [a42c7e9](https://github.com/vllm-project/vllm-omni/commit/a42c7e90845afb1e2fed1da876ce2a33315e5eca)

- **作者**: Yi Liu
- **时间**: 2026-12-07T17:43:22Z
- **提交信息**: [Feature][XPU] Enable VDN-H3 hybrid attention with rank-local DLO (#10606)

Signed-off-by: yiliu30 <yi4.liu@intel.com>
Co-authored-by: Chendi.Xue <chendi.xue@intel.com>

### [b92d183](https://github.com/vllm-project/vllm-omni/commit/b92d183d419b0b353b36ad265017d1345447460e)

- **作者**: Nick Cao
- **时间**: 2026-12-07T15:33:44Z
- **提交信息**: [Bugfix][Frontend] Honor realtime session watermarking updates (#11510)

Signed-off-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [215022a](https://github.com/vllm-project/vllm-omni/commit/215022a35925d9a4abce619911b1c27aad13d2d4)

- **作者**: y-null
- **时间**: 2026-12-07T15:06:03Z
- **提交信息**: [Model][perf] Optimize MiniCPM-o 4.5 single-GPU CUDA serving (#11710)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [8c71546](https://github.com/vllm-project/vllm-omni/commit/8c71546ff08aee9e63f6a6c1d75743fcfb0729a6)

- **作者**: Chendi.Xue
- **时间**: 2026-12-07T14:58:43Z
- **提交信息**: [Hardware][Intel] Wan VAE channels_last: faster XPU decode for Qwen-Image-2.1 (#11513)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>
Co-authored-by: R0CKSTAR <xiaodong.ye@mthreads.com>

### [f670906](https://github.com/vllm-project/vllm-omni/commit/f670906ac6a0776382e85697c5fcad8cdfa48ce5)

- **作者**: Nick Cao
- **时间**: 2026-12-07T14:12:00Z
- **提交信息**: [Frontend] Add Realtime input audio transcription (#11509)

Signed-off-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [89dfcff](https://github.com/vllm-project/vllm-omni/commit/89dfcffb2dbaf96315a5b10835347d03c7e9e62f)

- **作者**: R0CKSTAR
- **时间**: 2026-12-07T13:59:24Z
- **提交信息**: [Hardware][MUSA] Support Wan-family VAE fast paths on MUSA (#11708)

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

### [7642269](https://github.com/vllm-project/vllm-omni/commit/7642269dd4e3b716253f03412a1118daac1ce11f)

- **作者**: psv666
- **时间**: 2026-12-07T13:44:03Z
- **提交信息**: [Model][Qwen3-Omni] Optimize streaming speech throughput (#11347)

Signed-off-by: psv666 <2693925048@qq.com>

### [44b9ded](https://github.com/vllm-project/vllm-omni/commit/44b9dedad7378bcdb2d8807211002ab616178008)

- **作者**: y-null
- **时间**: 2026-12-07T12:49:22Z
- **提交信息**: [Bugfix] Reduce MiniCPM-o Code2Wav CUDA graph churn on arena growth (#11747)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [43fafa6](https://github.com/vllm-project/vllm-omni/commit/43fafa6c5f6b16666df7e1c3459f4bd0bd99ac6c)

- **作者**: pf67
- **时间**: 2026-12-07T10:22:24Z
- **提交信息**: [Bugfix][Hardware][Ascend] Default 310P diffusion attention to TORCH_SDPA when mindiesd is installed (#11066)

Signed-off-by: pf67 <44761612+pf67@users.noreply.github.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [e8705bb](https://github.com/vllm-project/vllm-omni/commit/e8705bbdd876f32f9dd91001425b3cadb7077cf9)

- **作者**: Sheng GAO
- **时间**: 2026-12-07T10:17:25Z
- **提交信息**: [CI/Build] Update H3-Image Nightly performance coverage (#11765)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [5d98274](https://github.com/vllm-project/vllm-omni/commit/5d98274eec3b46f88468e5a7a0fba641966f71dc)

- **作者**: amy-why-3459
- **时间**: 2026-12-07T09:53:10Z
- **提交信息**: [Kernel] Reuse MiniCPM-o vision softmax kernels and correct duplex evaluation (#9969)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Signed-off-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: amy-why-3459 <221522807+amy-why-3459@users.noreply.github.com>

### [62a25c3](https://github.com/vllm-project/vllm-omni/commit/62a25c33dfd07fed7740fbd381d85ae2233ce52f)

- **作者**: Liuchenbing-2026
- **时间**: 2026-12-07T09:20:51Z
- **提交信息**: fix(platforms): import torch_npu before checking torch.npu availability (#11197)

Signed-off-by: liuchenbing <chenliumail@163.com>
Co-authored-by: liuchenbing <chenliumail@163.com>

### [03d98ee](https://github.com/vllm-project/vllm-omni/commit/03d98ee00f4b59e9ffef2fa537de47b4ae241f3c)

- **作者**: Dong1017
- **时间**: 2026-12-07T09:11:55Z
- **提交信息**: [Core] Move chunk-step grouping into the main diffusion runner (#11546)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

### [da3d1a4](https://github.com/vllm-project/vllm-omni/commit/da3d1a4d3ce88e00a975b9e968220c17e847baf8)

- **作者**: Yan Cao
- **时间**: 2026-12-07T08:43:31Z
- **提交信息**: [Bugfix][Helios] Apply record_stream on non-CUDA accelerators in the conditioning cache (#11257)

Signed-off-by: Yan Cao <31481315+yancaocn@users.noreply.github.com>

### [017113a](https://github.com/vllm-project/vllm-omni/commit/017113a9d6e99a2a4577303ac7b6c586a2f40db8)

- **作者**: Yasin YILMAZ
- **时间**: 2026-12-07T08:43:12Z
- **提交信息**: [Bugfix] Pass the MiniMax-H3 layer index only for reference KV (#11479)

Signed-off-by: ysnylmzz <yilmazyasin@yahoo.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

### [bbd14ec](https://github.com/vllm-project/vllm-omni/commit/bbd14ec5534b5ca1cbf636c5fee084c9d2f4dfae)

- **作者**: Yan Cao
- **时间**: 2026-12-07T08:42:21Z
- **提交信息**: [Core][Helios] Route CFG-Zero* through the cfg-parallel combine path (#11258)

Signed-off-by: yancaocn <yancaocn@users.noreply.github.com>
Signed-off-by: Yan Cao <31481315+yancaocn@users.noreply.github.com>
Co-authored-by: yancaocn <yancaocn@users.noreply.github.com>

### [b216cce](https://github.com/vllm-project/vllm-omni/commit/b216cce1869dd762c804fa24ba01c75bc41b739f)

- **作者**: Rahul Steiger
- **时间**: 2026-12-07T08:36:52Z
- **提交信息**: [Core] Add Cosmos3 attention strategy (#8583)

Signed-off-by: Rahul Heinrich Steiger <rsteiger@nvidia.com>
Signed-off-by: Rahul Steiger <rsteiger@nvidia.com>
Co-authored-by: Nils Hoffmann <nhoffmann@nvidia.com>

### [b72213f](https://github.com/vllm-project/vllm-omni/commit/b72213fa2ce591870f5dd2f427932fa58cf0f2b0)

- **作者**: WenjieYan
- **时间**: 2026-12-07T08:36:30Z
- **提交信息**: [Bugfix] Restore MammothModa2 T2I grid constraints on Model Runner V2 (#10753)

Signed-off-by: wenj-yan <wenjyan@outlook.com>

### [2cb5a39](https://github.com/vllm-project/vllm-omni/commit/2cb5a3901e3aea977239d5c16b6d7c88c5ec57db)

- **作者**: alex7092
- **时间**: 2026-12-07T06:50:33Z
- **提交信息**: [Bugfix] Publish MiniMax-H3 encoder failures to every DiT rank (#10934)

Signed-off-by: alex7092 <12461313+hd51515@users.noreply.github.com>
Signed-off-by: alex7092 <15105576+alex7092@users.noreply.github.com>
Signed-off-by: 刘星 <15105576+alex7092@users.noreply.github.com>
Signed-off-by: alex7092 <alex7092@users.noreply.github.com>
Co-authored-by: alex7092 <12461313+hd51515@users.noreply.github.com>
Co-authored-by: alex7092 <alex7092@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [e5383af](https://github.com/vllm-project/vllm-omni/commit/e5383afbf37454bf3122c3096ea46c27c2dfcdfe)

- **作者**: wujingjing-hw
- **时间**: 2026-12-07T04:06:10Z
- **提交信息**: [Doc][Hardware][Ascend] Add MiniMax-H3 8-card 950PR recipe (#11221)

Signed-off-by: wujingjing-hw <wujingjing35@huawei.com>
Signed-off-by: JingjingWu6 <JingjingWu6@users.noreply.github.com>
Co-authored-by: JingjingWu6 <JingjingWu6@users.noreply.github.com>

### [b9debd2](https://github.com/vllm-project/vllm-omni/commit/b9debd2f4c0cc1237bd30f12f5ed289bfc9cad74)

- **作者**: wangqiankun13
- **时间**: 2026-12-07T03:44:30Z
- **提交信息**: [CI/Build] Add Qwen-Image-2.1-Turbo H100 and A3 serving benchmarks (#11621)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>
Co-authored-by: TRAE CLI <traecli@bytedance.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [bdc713f](https://github.com/vllm-project/vllm-omni/commit/bdc713f65375fac22cdeb20bb65a02962bb914f3)

- **作者**: wtz2333
- **时间**: 2026-12-07T03:33:53Z
- **提交信息**: [Bugfix] Initialize MiniMax-H3 sparse test RoPE buffer (#11673)

Signed-off-by: wtz2333 <2955110911@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [5310ff8](https://github.com/vllm-project/vllm-omni/commit/5310ff8d193d772c86139fedcd18abaf9ba692cf)

- **作者**: wangyu
- **时间**: 2026-12-07T03:20:59Z
- **提交信息**: [CI/Build] Delete selected non-priority performance cases and move two functional jobs to weekly E2E (#11727)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [a65140b](https://github.com/vllm-project/vllm-omni/commit/a65140bdba79c860db2a6040f62dbe36f3a4b398)

- **作者**: dengyunyang
- **时间**: 2026-12-07T03:08:47Z
- **提交信息**: [Doc] Add Bounty-hunter and natureofnature to active committers (#11662)

Signed-off-by: dengyunyang <584797741@qq.com>

### [5652e9b](https://github.com/vllm-project/vllm-omni/commit/5652e9b0fc94d62315d604cf812d77dfa4c8a7a4)

- **作者**: WeiQing Chen
- **时间**: 2026-12-07T00:55:28Z
- **提交信息**: [Doc] Update vLLM-Omni WeChat QR code (#11760)

Signed-off-by: David Chen <530634352@qq.com>

---
