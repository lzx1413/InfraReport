# GitHub Stars 合并报告 - 2026-12-10

**合并日期**: 2026-12-11
**监控日期**: 2026-12-10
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


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2343
- **最后更新**: 2026-12-11T08:14:04Z

## 提交统计

- **昨日提交总数**: 13
- **提交者数量**: 10
- **主要提交者**: Coach257, NancyFyong, Chaitanya Deshpande

## AI分析总结

## VeOmni 昨日提交分析（13条）

### 1. 主要更新类型分布
- **Bug修复**：占比较大（7条），涵盖模型、优化器、数据、训练器、NPU算子等。
- **功能新增**：5条，集中在新硬件支持（Ascend、ROCm）、新数据集准备与示例文档。
- **性能优化**：2条，均为 NPU/NPU 后向计算与通信的显存和带宽优化。
- **文档更新**：多条提交同时带有 docs 标签，随功能同步补充说明。

### 2. 关键变更点与项目方向的关系
- **多硬件后端扩展**：新增 Ascend 的 BF16 ReduceScatter 通信支持、扩展 Ascend GDN head 比例、NPU MoE grouped matmul 仅保存必要操作数、ROCm 上的 DeepSeek-V4 mHC Triton 实现——直接服务于 README 中"Model-Centric Distributed Recipe Zoo"的跨硬件分布式训练愿景，扩大可运行的硬件矩阵。
- **全模态训练链路补全**：新增 CoTA 与 ESC-50 音频 SFT 数据准备及 SeedOmni 预处理器、短视频补齐到处理器时间网格、多源数据在 dp rank 间保持不相交采样，强化了"Any Modality"的数据与前处理基础设施。
- **训练正确性修复**：DPO log-probs 切分前去除尾部 padding、线性学习率调度真正生效 lr_min/lr_decay_ratio、VLM 参数组应用 no_decay 规则、H3 音频参考 checkpoint 测试钩子修正——这些都是多模态 SFT/RLHF 流程中影响收敛质量的隐蔽问题。
- **模型侧修复**：LTX-2.3 寄存器填充文本注意力保持在配置行上，属特定架构的注意力对齐修正。

### 3. 对项目的影响与潜在意义
- 硬件支持的拓宽使 VeOmni 更接近"一份配方、多处运行"的可移植目标，降低国产与 AMD 平台用户的迁移门槛。
- 优化器与 DPO 修复直接提升训练数值正确性，减少"配置未生效"类静默错误，增强配方库的可信度。
- 音频/视频数据管线与多源采样修复让全模态配方从"能跑"走向"数据语义正确"，对复现论文结果至关重要。

### 4. 值得关注的技术点
- **BF16 ReduceScatter 在 Ascend 上的落地**：集合通信原语的精度与后端适配是分布式训练的底层瓶颈。
- **MoE grouped matmul backward 的操作数裁剪**：针对 NPU 显存受限场景的工程优化，体现对大规模 MoE 训练成本的敏感度。
- **多源 unsharded 采样在 dp 间保持互斥**：数据并行下重复样本会稀释梯度多样性，此修复对多数据集混合训练质量有实质影响。
- **线性调度器 lr_min/lr_decay_ratio 生效**：此前配置可能形同虚设，影响学习率退火策略的复现性。
- 多条提交出现 Cursor 协作者署名，反映 AI 辅助开发已在该仓库常规化。

### 5. 对项目发展的整体意义
这批提交体现 VeOmni 正处于"横向铺开硬件与模态、纵向打磨训练正确性"的双轨演进期：一方面通过 Ascend/ROCm 支持和数据管线扩充兑现 README 中任意模态、分布式配方库的定位，使论文中的 recipe zoo 更具普适性；另一方面集中修复优化器、DPO、采样等训练链路细节，夯实配方可复现性这一核心价值。两者结合有助于吸引更多硬件生态与多模态研究者基于 VeOmni 构建和分享配方，推动其从字节内部工具向社区标准多模态训练底座演进。总体而言，这些提交在不改变项目主线的前提下，显著提升了平台的硬件覆盖广度与训练可信度，为后续更大规模的全模态配方发布奠定了基础。

## 详细提交记录

### [ea19a86](https://github.com/ByteDance-Seed/VeOmni/commit/ea19a86d0421a2f8a6c06234e64f34f27160af52)

- **作者**: NancyFyong
- **时间**: 2026-12-10T11:31:52Z
- **提交信息**: [model, config, docs] fix: keep LTX-2.3 register-filled text attention on the configured row (#1253)

Co-authored-by: chenzeren.1 <chenzeren.1@bytedance.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>

### [6f33e44](https://github.com/ByteDance-Seed/VeOmni/commit/6f33e441259d512bdf1d5c9d6e05711cda7e7d9f)

- **作者**: vanhola
- **时间**: 2026-12-10T04:12:25Z
- **提交信息**: [dist, ci, docs, perf] feat: support BF16 ReduceScatter transport on Ascend (#1419)

Signed-off-by: whzhang <54254545+WanhaoZhang@users.noreply.github.com>
Co-authored-by: Bin Jia <45593998+FoolPlayer@users.noreply.github.com>

### [cc41ab4](https://github.com/ByteDance-Seed/VeOmni/commit/cc41ab48db727f39a0f76d3ca90478f590db95c6)

- **作者**: Coach257
- **时间**: 2026-12-10T03:18:53Z
- **提交信息**: [data, omni] feat: add CoTA and ESC-50 audio SFT data preparation and SeedOmni preprocessors (#1568)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [2970881](https://github.com/ByteDance-Seed/VeOmni/commit/2970881ad5ac9739e5f0bbd238a714c7b7b3821c)

- **作者**: YLlllllllllll
- **时间**: 2026-12-10T03:05:33Z
- **提交信息**: [model, ops] fix: expand unsupported Ascend GDN head ratios (#1484)

### [5857df9](https://github.com/ByteDance-Seed/VeOmni/commit/5857df93c5106a25e6a2dd69e05cdb59c4779ab7)

- **作者**: dongyang1006
- **时间**: 2026-12-10T03:05:18Z
- **提交信息**: [data, docs] fix: pad short videos to the processor temporal grid (#1521)

### [4d23c2f](https://github.com/ByteDance-Seed/VeOmni/commit/4d23c2f1f084701c526e24978061a3a2e3c5fcf4)

- **作者**: LingYi
- **时间**: 2026-12-10T03:05:03Z
- **提交信息**: [docs] feat: add a multi-turn JSONL example for Qwen3 SFT (#1527)

Co-authored-by: LingYi-Liang <270316896+LingYi-Liang@users.noreply.github.com>

### [eae832f](https://github.com/ByteDance-Seed/VeOmni/commit/eae832f1b18d4671b6be5b6e3429877da76cee0b)

- **作者**: AWA
- **时间**: 2026-12-10T03:04:48Z
- **提交信息**: [trainer] fix: trim fixed-length tail padding before splitting DPO log-probs (#1533)

Signed-off-by: bc15575202581 <bc15575202581@gmail.com>

### [ef273e2](https://github.com/ByteDance-Seed/VeOmni/commit/ef273e2d8cb53ac4c280cb1223e5cbeec1b83c9c)

- **作者**: Soumyajit Basu
- **时间**: 2026-12-10T03:04:33Z
- **提交信息**: [optim] fix: honor lr_min and lr_decay_ratio in the linear lr schedule (#1539)

### [973425b](https://github.com/ByteDance-Seed/VeOmni/commit/973425bd877fdb19ded45ff37ea86c734cc3583e)

- **作者**: vanhola
- **时间**: 2026-12-10T03:04:22Z
- **提交信息**: [ops, perf] feat: save only required operands for NPU MoE grouped matmul backward (#1550)

### [4c6e719](https://github.com/ByteDance-Seed/VeOmni/commit/4c6e719daef79f883dd56b3040073b6b8296ddc8)

- **作者**: Soumyajit Basu
- **时间**: 2026-12-10T03:04:08Z
- **提交信息**: [optim] fix: apply no_decay_modules and no_decay_params to VLM param groups (#1558)

### [9ef4e4d](https://github.com/ByteDance-Seed/VeOmni/commit/9ef4e4d3e2feacdb2e486030cb9c216851f6ae28)

- **作者**: Chaitanya Deshpande
- **时间**: 2026-12-10T03:03:27Z
- **提交信息**: [data] fix: keep unsharded multisource draws disjoint across dp ranks (#1571)

### [dc53497](https://github.com/ByteDance-Seed/VeOmni/commit/dc53497843f2f8cd68a71d5582c0f8befb696921)

- **作者**: tianhao shen
- **时间**: 2026-12-10T02:36:37Z
- **提交信息**: [ops, config, docs] feat: add Triton DeepSeek-V4 mHC on ROCm (#1448)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [c95b78d](https://github.com/ByteDance-Seed/VeOmni/commit/c95b78d7d68ddf1fedf787cbb0b916ec1e03011a)

- **作者**: Coach257
- **时间**: 2026-12-10T02:34:33Z
- **提交信息**: [model, ci] fix: hook adaln_proj in H3 audio-reference checkpointing test (#1576)

Co-authored-by: Cursor <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3071
- **最后更新**: 2026-12-11T04:41:34Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 4
- **主要提交者**: Zhuguanyu Wu, Bilang ZHANG, Yang Yong (雍洋)

## AI分析总结

## LightX2V 昨日提交分析（共6条）

### 1. 主要更新类型
- **功能新增（核心）**：图像强化学习（RL）训练体系的规模化扩展，以及 Magi2 预览版支持。
- **性能优化**：自回归 KV 提交与文本编码器块卸载（block offloading）的效率改进。
- **文档更新**：SenseNova-Realita V1.0 支持的公告与更新。

### 2. 关键变更点及与项目方向的关系
- **图像 RL 训练体系（#1806）** 是当日最重磅变更：为 SDXL Base 1.0、Z-Image-Turbo、Qwen-Image-2512 新增独立 LoRA 训练器，覆盖 DiffusionART、Flash、随机策略（含 LongCat-Geo）等多种配方，并支持 Qwen 模型跨多 GPU 拆分副本。这直接服务于 LightX2V "高效轻量推理与训练" 的整体方向，将 RL 能力从视频/生成域延伸到主流图像模型生态。
- **奖励系统建设**：新增 PickScore、HPS 变体、可配置 Responses API 评审器和 DiffusionART 四奖励打分器；支持按奖励组归一化、共享最大组标准差，以及在训练 GPU 上运行本地奖励 worker。这是一套完整的 RLHF 奖励基建。
- **评测闭环**：DiffusionART GenEval prompt 清单准备脚本、周期性评估与预览、独立 GenEval 官方基准入口，使训练具备可观测、可对比的评估链路。
- **Magi2 预览支持（#1799、#1805）**：新增并迭代了对 Magi2 模型的预览能力，扩展模型覆盖矩阵。
- **性能优化（#1797）**：优化自回归 KV 提交和文本编码器块卸载，属于典型的推理/训练内存与速度优化，契合"轻量化"定位。
- **文档公告（#1800、#1801）**：宣布 SenseNova-Realita V1.0 支持，属于生态合作与模型矩阵扩展的市场动作。

### 3. 对项目的影响和潜在意义
- 图像 RL 训练器的加入使 LightX2V 从"推理加速框架"进一步向"训练+推理全链路工具箱"演进，降低了用户在 SDXL/Qwen-Image 等模型上做 RL 微调的门槛。
- 奖励归一化、多 GPU 拆分、本地奖励 worker 等设计表明项目开始关注大规模训练的工程实用性，而不仅是原型验证。
- GenEval 基准入口意味着社区可以直接复现和对比训练效果，有利于建立可信的评测标准。
- Magi2 预览与 SenseNova 公告显示出项目在持续扩大模型支持面，增强生态吸引力。

### 4. 值得关注的技术点
- **Qwen 模型跨 GPU 副本拆分**：对大模型 RL 训练的显存管理是关键工程能力。
- **奖励组归一化 + 共享最大组标准差**：这是缓解多奖励 RL 中奖励尺度失衡的成熟技巧，值得研究其实现细节。
- **奖励 worker 与训练 GPU 共置**：需关注其对训练吞吐的影响与调度策略。
- **块卸载与 KV 提交优化**：直接关系到长序列自回归生成的显存峰值与延迟，是轻量化目标的核心支撑。

### 5. 结合 README 项目背景的综合评估
LightX2V 定位为轻量高效的大模型生成框架（含文档、Docker、Apache 2.0 许可），昨日提交呈现三条清晰主线：**（a）** 以 RL 训练体系补齐"训练侧"短板，向全栈工具演进；**（b）** 以 KV/卸载优化持续兑现"轻量高效"的性能承诺；**（c）** 以 Magi2、SenseNova 等模型公告扩展生态版图。第 1806 号提交自带完整的测试（52 项）、pre-commit 校验与配置验证流程，体现了项目工程规范度的提升。总体而言，这些提交标志着 LightX2V 正从单一推理加速库成长为覆盖训练、评测、奖励与多模型生态的综合性平台，对吸引 RLHF 方向的开发者具有重要意义。

## 详细提交记录

### [ec8e9e5](https://github.com/ModelTC/LightX2V/commit/ec8e9e540df96d62615282c797a99f426ad724c6)

- **作者**: Zhuguanyu Wu
- **时间**: 2026-12-10T21:37:12Z
- **提交信息**: feat(rl): add image RL training for SDXL, Z-Image-Turbo and Qwen-Image-2512 (#1806)

## Summary

- Add standalone LoRA trainers for SDXL Base 1.0, Z-Image-Turbo and
Qwen-Image-2512. The image recipes cover DiffusionART, Flash and
stochastic policy updates, including LongCat-Geo. Qwen supports
splitting a model replica across multiple GPUs.
- Add PickScore, HPS variants, a configurable Responses API judge and
the DiffusionART four-reward scorer. Support per-reward group
normalization, a shared maximum-group standard deviation, and local
reward workers on training GPUs for supported backends.
- Add the DiffusionART GenEval prompt manifests preparation script,
periodic evaluation and previews for supported trainers, and a separate
official GenEval benchmark entry point. Document the launchers, reward
environments and optional SwanLab tracking.

## Verification

- Ran all 52 tests in `lightx2v_rl/tests` on the updated main base.
- Ran `pre-commit run --all-files` and `git diff --cached --check`.
- Validated launcher configurations for SDXL DiffusionART-Flash,
Z-Image-Turbo LongCat-Geo and Qwen-Image-2512 LongCat-Geo. These checks
cover configuration and dispatch. A new multi-node training run was
outside this verification pass.

### [cb359f1](https://github.com/ModelTC/LightX2V/commit/cb359f13a2e664d1fd29f11969335e4085dfc1af)

- **作者**: Yang Yong (雍洋)
- **时间**: 2026-12-10T13:11:53Z
- **提交信息**: update magi2 preview (#1805)

### [5397956](https://github.com/ModelTC/LightX2V/commit/53979568be1b484f5eedca049d3ee1f7704c1c65)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-10T10:36:32Z
- **提交信息**: docs: announce SenseNova-Realita V1.0 support(update) (#1801)

### [7b5f3ad](https://github.com/ModelTC/LightX2V/commit/7b5f3ad180eb885cbaef0cceaee32ef97a2d9df1)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-10T10:25:22Z
- **提交信息**: docs: announce SenseNova-Realita V1.0 support (#1800)

### [8c9c5ed](https://github.com/ModelTC/LightX2V/commit/8c9c5ed9ac7ed78aad190be38be7e706171ab1c1)

- **作者**: Yang Yong (雍洋)
- **时间**: 2026-12-10T08:40:39Z
- **提交信息**: support magi2 preview (#1799)

### [700aa6b](https://github.com/ModelTC/LightX2V/commit/700aa6b185f66dd08969153a0d9a05ae6c294c2e)

- **作者**: Shiqiao Gu (谷石桥)
- **时间**: 2026-12-10T03:34:03Z
- **提交信息**: Optimize autoregressive KV commits and text encoder block offloading (#1797)

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2361
- **最后更新**: 2026-12-11T04:33:14Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7094
- **最后更新**: 2026-12-11T10:05:04Z

## 提交统计

- **昨日提交总数**: 36
- **提交者数量**: 25
- **主要提交者**: git-hub-robot, feih-nv, Akaash Parthasarathy

## AI分析总结

# FlashInfer 昨日提交总结

## 一、主要更新类型

昨日 36 个提交以**性能优化**为首（MLA split-KV、Cake KDA prefill、SM90 MegaMoE、SM120 Stream-K 调度、Rubin 调优等），其次为**功能新增**（SM107 split-K BF16 GEMM、NVFP4 融合 MLP、Mamba 树掩码、混合精度 KV、PRQ 权重格式）、**Bug 修复**（TMA 描述符越界、TMEM 同步竞态、MoE scale 步长校验、XQA SM107 编译等）以及**基础设施与 CI 改进**（磁盘编译缓存、JIT 环境探测加速、CI 采样与路径上限优化）。

## 二、关键变更与项目方向

- **全系列硬件覆盖**：SM90/100/103/107/120 全线推进。Hopper MegaMoE 引入 PDL Push 调度与统一 H100/H200 启发式，覆盖 6 种精度与 EP4/8/16，最高提速 24.3% 且位精确；SM107 补齐 split-K BF16 GEMM 缺口并修复 XQA 编译回归；Rubin GenPhase Decode 新增 shared experts 与 N128/N256 策略，延迟降 15–24%；SM120 以两波 Stream-K 消除 FP8 groupwise GEMM 尾波空转。
- **算子融合与注意力深化**：NVFP4 输出量化 bias+tanh-GELU 融合使 FC1 延迟降低 20%–62%；BF16 MLA split-KV 通过 17 级 K/V ring 等三项位等价优化提速 2.5%–5.3%；融合 QK RMSNorm+RoPE 支持 Gemma/GLM 部分旋转；混合精度 KV（bf16 Q+fp8 KV 等）多数场景快于 trtllm-gen。
- **编译基础设施**：MM/MoE/线性注意力内核普遍接入磁盘持久化缓存，冷启动编译从 0.33s 降至 0.04s，NVML 探测使 show-config 从分钟级降至秒级，显著改善 vLLM 等下游冷启动。
- **正确性修复**：MoE launch builder 拒绝非连续 scale 输出、TMA 稀疏 KV 以真实行数替代 INT_MAX 消除越界读、Rubin blockwise GEMM 修复异步 TMEM 读取竞态、多 GPU 量化按设备缓存 SM 数。
- **重构与测试**：SM120 GLM53_NOPE 迁移至 CuTe C++ 管线并删除 10 个旧内核；调度器去重约 400 行；MLA 计划期消除隐式 host-device 同步；CI 采样用例减半、单文件耗时省约 48.6%。

## 三、项目影响

这些工作使 FlashInfer 从"内核可用"迈向"内核可高效部署与可靠生产"：性能红利覆盖 Hopper 到 Rubin 全代际，静默数值错误与内存安全问题被系统性消除，编译缓存与 CI 提速加速迭代节奏；MegaMoE ReLU²、树状掩码等直接对接 vLLM、Amazon-FMR、投机解码等下游需求，进一步巩固其作为多硬件、多精度推理内核库的首选地位。

## 四、技术关注点

FP16 累加以 2⁻⁹ 重缩放保位等价；split-K 经 TMA reduction store 归约且对 split_k_slices=1 保持原路径位不变；树掩码以独立 JIT 特化隔离，编译量减半；Stream-K 在 workspace 不足时静默回退 data-parallel；PDL 在训练/确定性模式安全降级；PRQ 以 LCG 核内展开实现 1–3 bit 权重。需留意部分提交仅经编译验证、未在 SM107/GB200 实测。

## 五、整体意义

FlashInfer 正形成"全系列内核覆盖 + 融合算子 + 编译基础设施"三位一体的格局，在 Dense、MoE、MLA、线性注意力等多架构上保持统一高性能接口，短期交付位精确的性能与安全修复，中期以 CuTe 迁移收敛架构碎片，长期布局超低比特与异构量化路线，为大规模生产采用奠定坚实基础。

## 详细提交记录

### [8bd71fd](https://github.com/flashinfer-ai/flashinfer/commit/8bd71fd5017666097a078519694d55d2e25040eb)

- **作者**: Shijie
- **时间**: 2026-12-10T23:19:38Z
- **提交信息**: feat(attn_scores): add FP16 QK acc, topk score return, disk compile cache, and paged/queued recovery for selective MQA TopK (#10595)

<!-- .github/pull_request_template.md -->

## 📌 Description

Follow-up to #10017 extending the experimental selective MQA TopK stack
(`FP8MQATopKWrapper` and its CuTe DSL kernels) with three coordinated
improvements:

1. **Opt-in FP16 QK accumulation (`acc_dtype=torch.float16`) for FP8
selective prefill filters** (@Wong4j):
- Adds `acc_dtype` (`torch.float32` default, opt-in `torch.float16`) to
`FP8MQATopKWrapper` for `math_mode="native_fp16"`, FP8 inputs, FP16
logits, and H4 (`top_k=512/1024/2048`), H32 (`top_k=512/2048`), or H64
(`top_k=2048`, `> 32 * top_k` keys).
- Standard `448 / amax` callers rescale Q tiles by `2**-9` in shared
memory before FP16 MMA accumulation and fold the `512` factor into head
weights so partial sums stay within FP16 (`<= 50,176 < 65,504`).
Unit-scale `model_config="Qwen3.8-Flash-Next"` (`k_scale=1`,
`weights=1/sqrt(128)`) skips the `2**-9` Q rescale and requires raw `Q ·
K` dot products within FP16 range (`<= 65,504`).
- On SM103 (B300), compiles the H64 FP16-acc FP8 filter with `--gpu-arch
sm_100f` to work around a `ptxas sm_103a` HMNMX2/HFMA2 scheduling
regression while keeping identical 4-chain FP16 summation order across
SM100 and SM103.
- Default `acc_dtype=torch.float32` paths and generated PTX are
unchanged (6/6 default-mode PTX byte-identical on B200 and B300).
- Extends `benchmarks/bench_fp8_mqa_selective_logits.py` with
`--acc-dtype` and `--q-full-range`.

2. **Optional TopK logit return (`return_topk_scores=True`)**
(@yweng0828):
- Adds `return_topk_scores: bool = False` to `FP8MQATopKWrapper`,
returning `(indices, scores)` in matching order with `scores` in
`logits_dtype` (`-inf` for padding and NaNs).
- Adds `selected_scores.py` and emits stored candidate ranking scores
directly from K3 (both main crossing and `select_stream` fallback
paths), using warp-MMA `SelectedScores` only for short/recovered rows.

3. **Disk compilation caching, pooled K3 selection, and
paged/request-queued K4 recovery** (@rosenrodt):
- Adds `_compile_cache.py` (`disk_cached_compile`) routed through
FlashInfer's shared `build_and_load_cute_dsl_kernel` cache (including
external `gvr2_topk_decode.py` dependency) so warm processes load every
selective stage from disk with zero recompilation.
- Adds pooled candidate selection (`pooled_selection.py`) and
request-queued / paged-KV decode recovery (`decode_queue_recovery.py`,
`fp8_queue_recovery.py`) with runtime grids, work extents, deduplicated
row-slot claims, CUDA Graph replay cleanup, and clamped `num_q_tokens`
bounds.
- Adds unit/integration tests in
`tests/experimental/attn_scores/test_selective_selector_recovery.py` and
multi-process disk cache tests in
`tests/experimental/attn_scores/test_selective_topk.py`.

4. **`backend="auto"` / `backend="specialized"` compatibility**:
- Updates `SpecializedTopKPlan` and `_AutoTopKPlan`
(`flashinfer/attn_scores/mqa_topk_specialized.py`,
`flashinfer/attn_scores/mqa_topk.py`) to validate and gate `acc_dtype`
and `return_topk_scores`, cleanly routing non-default options to
`"cutedsl"` under `backend="auto"`.

---

### 📊 Performance & Accuracy (`acc_dtype=torch.float16`)

#### Summary across models (B200, real indexer inputs, Q = 8,192)

| Model | Kernel config | Speedup vs `relu_fast` (≥ 8K) | Speedup vs
`native_fp16` FP32 acc (≥ 8K) | Representative latency (`relu_fast` →
FP16 acc) | TopK Recall (real snapshots) |
|---|---|---:|---:|---:|---:|
| **DS-V3.2** | H64, `top_k=2048` | **1.095x – 1.145x** | **1.073x –
1.123x** | 128K: `7,798 → 6,813 µs` (**1.145x**) | **0.99870** (117,974)
|
| **GLM-5.3** | H32, `top_k=2048` | **1.110x – 1.194x** | **1.098x –
1.173x** | 256K: `8,566 → 7,176 µs` (**1.194x**) | **0.99773** (40,551)
|
| **Kimi-K3.1-Pro** | H32, `top_k=2048` | **1.092x – 1.180x** | **1.096x
– 1.168x** | 256K: `8,522 → 7,224 µs` (**1.180x**) | **0.99835**
(46,056) |
| **GLM-5.3-Flash** | H32, `top_k=512` | **1.046x – 1.156x** | **1.057x
– 1.172x** | 524K: **1.156x** vs `relu_fast` | **0.99878** (976) |
| **Qwen3.8-Flash-Next** | H4, `top_k=512`, ratio 4 | **1.010x –
1.085x** | **1.038x – 1.168x** | 248K: `642 → 592 µs` (**1.085x**) |
**0.99826** (24,072) |

- **B300 (SM103, Q = 8,192)**:
- Real-input H32 speedup vs `relu_fast`: GLM-5.3 **1.122x – 1.143x**
(32K–512K), Kimi-K3.1-Pro **1.117x – 1.141x**, GLM-5.3-Flash **1.087x –
1.122x**.
- DS-V3.2 H64 steady-state wall time (`--gpu-arch sm_100f`):
`kv=40,960`: `2,199.5 µs` (`relu_fast`) / `2,293.6 µs` (`native_fp16`
FP32) → **`2,004.8 µs`** (**1.097x / 1.144x**); `kv=139,264`: `7,398.3
µs` / `7,669.1 µs` → **`6,598.0 µs`** (**1.121x / 1.162x**). On NCU
(`--clock-control base`, 131K), `--gpu-arch sm_100f` reduces B300 cycles
from `8.827M` (`sm_103a`, `tensor_active=86.9%`) to **`7.846M`**
(`tensor_active=97.03%`, matching B200 `sm_100a`).
- **Recall note**: Against `native_fp16` with FP32 accumulation on exact
FP32 TopK oracles, `acc_dtype=torch.float16` stays within `<= 0.00013`
on all H32/H64 models (`0.99870 / 0.99773 / 0.99835` vs caller-side `14
/ amax` no-rescale `0.99874 / 0.99782 / 0.99838`; GLM-5.3-Flash
`0.99878` vs `0.99889`) and `-0.00004` on Qwen3.8-Flash-Next (`0.99826`
vs `0.99830`, 0 errors, 0 recovery tasks).

<details>
<summary>Detailed per-context B200 latency breakdown (served capacities
&amp; 1M-context sweep)</summary>

**Served-context capacities** (cells: `µs relu_fast → µs FP16 acc
(speedup)`, Q = 8,192):

| Model (K buffer) | first chunk | 8K | 32K | 64K | 128K |
|---|---:|---:|---:|---:|---:|
| DS-V3.2 (163,840) | 466 → 434 (**1.073x**) | 952 → 869 (**1.095x**) |
2370 → 2088 (**1.135x**) | 4184 → 3671 (**1.140x**) | 7798 → 6813
(**1.145x**) |
| GLM-5.3 (202,752) | 350 → 328 (**1.066x**) | 601 → 542 (**1.110x**) |
1416 → 1227 (**1.154x**) | 2483 → 2103 (**1.181x**) | 4526 → 3827
(**1.183x**) |
| Qwen3.8-Flash-Next (262,144) | 194 → 180 (**1.077x**) | 131 → 130
(**1.010x**) | 191 → 185 (**1.035x**) | 273 → 260 (**1.052x**) | 406 →
375 (**1.081x**) |

*Qwen3.8-Flash-Next also measured at 192K (`539 → 499 µs`, **1.080x**)
and 248K (`642 → 592 µs`, **1.085x**).*

**1M-context capacity (`K buffer = 1,048,576`, Q = 8,192)**:

| Model | Measured history buckets (`µs relu_fast → µs FP16 acc`,
speedup) |
|---|---|
| DS-V3.2 | 32K: `2349 → 2077` (**1.131x**) · 128K: `7735 → 6775`
(**1.142x**) · 512K: `30101 → 26858` (**1.121x**) |
| GLM-5.3 | first: `346 → 330` (**1.046x**) · 8K: `603 → 543`
(**1.110x**) · 64K: `2482 → 2116` (**1.173x**) · 256K: `8566 → 7176`
(**1.194x**) · 512K: `16437 → 14145` (**1.162x**) |
| Kimi-K3.1-Pro | first: `335 → 336` (**0.999x**) · 8K: `602 → 552`
(**1.092x**) · 64K: `2479 → 2119` (**1.170x**) · 256K: `8522 → 7224`
(**1.180x**) · 512K: `16497 → 14238` (**1.159x**) |
| GLM-5.3-Flash | first: **0.966x** · 8K: **1.046x** · 32K: **1.087x** ·
131K: **1.130x** · 524K: **1.156x** |

</details>

#### Score & recovery exactness (`return_topk_scores`, pooled/paged
recovery, disk cache)

- **`return_topk_scores=True`**: Exact bitwise score agreement (`atol=0,
rtol=0`) against the typed model oracle across FP8/MXFP4/MXFP8,
FP16/BF16/FP32 logits, ordinary/publisher/consumer, packed batches,
deterministic/sorted outputs, CUDA Graph replay, and combined
`acc_dtype=torch.float16` (including the streaming `select_stream` K3
fallback path).
- **Disk compile cache**: Verified across fresh processes — warm process
loads all selective stages from disk with **0 recompilations**,
including for new Q/K extents in the same selection-policy band.
- **Pooled selection & paged/queued recovery**: Exact match against
dense FP32 TopK across page sizes `32/64/128`, `next_n=1/2/4`, CUDA
Graph replay with deduplicated rows at shifted slots, and
`compute-sanitizer --tool memcheck` (**0 errors**) on incomplete final
requests (`num_q_tokens % next_n != 0`).

### 🧭 Review Guide (Commit/File Map & Key Invariants)

<details>
<summary>Logical commit/file map (4 tracks across 16 commits) &amp; key
invariants for reviewers</summary>

#### Commit & file map

| Track | Commits | Primary files |
|---|---|---|
| **1. FP16 QK acc (`acc_dtype=float16`)** (@Wong4j) | `b8a83a014`,
`781505774`, `101c1b794` | `flashinfer/attn_scores/mqa_topk.py`,
`flashinfer/attn_scores/mqa_topk_specialized.py`,
`flashinfer/experimental/attn_scores/_selective_math_policy.py`,
`selective_prefill.py`,
`prefill/{api,safe_filter_compile,fp8_safe_filter,native_lowp_math,weighted_heads}.py`,
`benchmarks/bench_fp8_mqa_selective_logits.py` |
| **2. TopK score return (`return_topk_scores`)** (@yweng0828) |
`6edd12805` | `flashinfer/attn_scores/mqa_topk.py`,
`flashinfer/attn_scores/mqa_topk_specialized.py`,
`selective_prefill.py`,
`prefill/{selected_scores,bank_local_index,crossing_precounted,crossing_precounted_mxfp4,deterministic,dtype_selection,selection}.py`,
`prefill/sparse/typed.py` |
| **3. Disk cache, pooled K3 & paged/queued K4** (@rosenrodt) |
`da60908ab`..`cd0b711d6` (11 commits) |
`flashinfer/experimental/attn_scores/{_compile_cache,_topk_capacity,_topk_runtime}.py`,
`kernels/{continuous_topk_metadata,topk_metadata}.py`,
`prefill/{pooled_selection,decode_queue_recovery,fp8_queue_recovery,queue_recovery_compile,candidate_streaming,crossing_precounted,crossing_precounted_mxfp4}.py`,
`tests/experimental/attn_scores/test_selective_selector_recovery.py` |
| **4. Cross-track review fixes** (@Wong4j) | `86842afa4` |
`prefill/{candidate_streaming,crossing_precounted,crossing_precounted_mxfp4,fp8_queue_recovery}.py`,
`_compile_cache.py`, `mqa_topk_specialized.py`, `mqa_topk.py`,
`README.md`, tests |

#### Key invariants & intentional contracts

- **Default-path isolation**: When `acc_dtype=torch.float32` and
`return_topk_scores=False`, new FP16-acc and score-emission branches
(`with_scores`, `select_stream(..., scores=None)`) are
`cutlass.const_expr`-gated out; default-mode PTX is unchanged.
- **FP16 QK range contract**: Non-Qwen callers rescale Q by `2**-9` in
SMEM and fold `512` into weights (so partial sums stay `<= 50,176 <
65,504`, requiring full-range E4M3FN Q).
`model_config="Qwen3.8-Flash-Next"` intentionally skips the `2**-9` Q
rescale for its unit-scale inputs (`k_scale=1`, `|Q| <= 7.5`, `|K| <=
6.5`, raw `|Q·K| <= 111 << 65,504`) and documents the `Q·K <= 65,504`
bound instead of adding a runtime full-tensor scan.
- **SM103 H64 `--gpu-arch sm_100f`**: Scoped strictly to `fp16_acc and
heads == 64 and SM103` and included in `compile_filter`'s cache key; the
kernel uses only `sm_100f`-compatible instructions and keeps identical
4-chain FP16 reduction order across SM100 and SM103.
- **Score materialization ordering**: K3 writes candidate ranking scores
directly (`row_scored = 1`) on both the main crossing path and the
`select_stream` fallback. K4 recovery, optional `sort`
(`compile_output_sort`), and `_localize_indices()` run before
`SelectedScores`, which recomputes only rows with `score_ready == 0`.
`self._scores` and `self._score_ready` are included in
`_protected_ranges` against `out=` aliasing.
- **Disk cache source hashing**: `_compile_cache._source_files()` hashes
all files under `flashinfer/experimental/attn_scores/` plus the sole
external CuTe DSL kernel dependency
`flashinfer/topk_varlen/kernels/gvr2_topk_decode.py` under one uniform
`source_sha256` per module directory (avoiding cross-kernel invalidation
thrashing).
- **Paged recovery queue retirement & row bounds**: `ingress_slot` is
captured before `_claim_row_slot()` so deduplicated clusters (`next_n >
1`) still contribute to the cleanup ticket; the final retiring cluster
(`prior + 1 == workers`) clears `decode_metadata[2]` claim marks after
all working clusters finish (preventing stale claims on shifted-slot
CUDA Graph replays). `row_limit` is clamped to `num_q_tokens` and
`first`/`last_row`/`lo`/`hi` are guarded by `row_base < row_limit` while
keeping cluster barriers uniform.
- **Wrapper backend routing (`auto` / `specialized`)**:
`SpecializedTopKPlan` enforces `type(return_topk_scores) is bool`
(raising `TypeError` identically to `cutedsl`) and rejects
`return_topk_scores=True` or `acc_dtype=torch.float16` with
`ValueError`, allowing `_AutoTopKPlan` to demote cleanly to `"cutedsl"`.

</details>

### Co-authors

All original commits and git author metadata are preserved in this PR:

- **@Wong4j** (`jaywan@nvidia.com`) — FP16 QK accumulation
(`acc_dtype=torch.float16`) and benchmark support
- **@yweng0828** (`yweng@nvidia.com`) — `return_topk_scores` support
- **@rosenrodt** (`anchengc@nvidia.com`) — CuTe DSL disk compile cache,
pooled selection, and paged/request-queued recovery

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

Verified with `ruff==0.12.8` (check & format), `mypy==1.17.1`, and
whitespace/EOF hooks on all checked files (0 issues).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: targeted experimental CI plus the wrapper specialized router
tests cover all changed paths.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/experimental/attn_scores/test_mqa_topk_api.py
tests/experimental/attn_scores/test_selective_topk.py
tests/experimental/attn_scores/test_selective_selector_recovery.py
tests/attn_scores/test_fp8_mqa_topk_wrapper_specialized.py`

Validated on B200 (SM100) and B300 (SM103):
- `tests/experimental/attn_scores/test_mqa_topk_api.py`: 65 passed (B200
@ `86842afa4`; 63 passed on B300 @ `cd0b711d6`)
- `tests/experimental/attn_scores/test_selective_selector_recovery.py`:
14 passed + `compute-sanitizer --tool memcheck`: 0 errors (B200 @
`86842afa4`; 13 passed on B300 @ `cd0b711d6`)
- `tests/experimental/attn_scores/test_selective_topk.py`: 64 passed
covering FP16-acc, `return_topk_scores`, `select_stream`, and
multi-process disk cache (B200 @ `86842afa4`); `--full` FP16-acc subset:
116 passed on both B200 and B300 (@ `cd0b711d6`)
- `tests/attn_scores/test_fp8_mqa_topk_wrapper_specialized.py`: 65
passed, 2 skipped on B300 (@ `cd0b711d6`); 15 passed, 52 skipped on B200
(@ `86842afa4`)
- `tests/experimental/attn_scores/example.py`: passed on both B200 and
B300

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 and SM103 (B200 / B300)
- CUDA Toolkit: 12.9+ / cu13
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl`

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #8109
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [x] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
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
tests/experimental/attn_scores/test_mqa_topk_api.py
tests/experimental/attn_scores/test_selective_topk.py
tests/experimental/attn_scores/test_selective_selector_recovery.py
```

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Selective attention top-k can optionally return scores alongside
selected indices.
* FP16 accumulation is available for supported configurations, with
query scaling handled by the selected math mode.
* Added pooled candidate selection and recovery for incomplete results,
including paged key/value inputs.
* Benchmark options now support FP16 accumulation and full-range query
scaling.
* **Bug Fixes**
* Improved capacity validation and recovery behavior when key ranges
change.
* **Documentation**
* Documented score outputs, accumulation options, and query-scaling
behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Yue Weng <25103990+yweng0828@users.noreply.github.com>
Co-authored-by: Anthony Chang <27950904+rosenrodt@users.noreply.github.com>

### [9784cc6](https://github.com/flashinfer-ai/flashinfer/commit/9784cc6ec2e3d76937bdad6dd4cfcaf05efb37e7)

- **作者**: Ziang Li
- **时间**: 2026-12-10T23:14:08Z
- **提交信息**: perf(moe): optimize Blackwell Swap-AB CuTe DSL MoE (#10458)

<!-- .github/pull_request_template.md -->

## 📌 Description

Optimize and clean up Blackwell Swap-AB split CuTe DSL MoE
(`swap_ab=True`, `use_fused_finalize=False`) across all four
block-scaled quantization modes (**NVFP4 W4A4**, **NVFP4 Per-Token
4over6**, **MXFP4x8 / W4A8**, and **MXFP8 / W8A8**) and **Blackwell
Split W4A16** (`NVFP4×BF16`), covering kernels, scheduler/tuner
infrastructure, finalize, per-token quantization, and integration code.

> **Status:** Ready for review — all 5 MoE dtypes (38/38 workloads, 418
cells) + 6 standalone NVFP4 quantizer modes benchmarked on B300,
bit-exact, zero-spill, pytest & Compute Sanitizer 2026.3.0.0 verified
(tested head `cbb7e5b91` vs `upstream/main` `5013c1838`).

### Key Changes

- **Shared Atomic-Counter Scheduler & Tactic Space Cleanup
(`moe_scheduler.py`, `moe_swap_ab*.py`, `moe_w4a16*.py`, `tuner.py`):**
- Replaced `ClcDynamicPersistentTileScheduler` in
`Sm100BlockScaledGroupedGemmKernel` with the native CuTe DSL
self-resetting atomic counter and cluster-scoped 2×8 ping-pong DSMEM
broadcast ring shared with Blackwell W4A16 (#10108).
- Extracted the shared host counter pool (`_CaptureCounterPool`,
`acquire_sched_counter` with per-role FC1/FC2 slots, PTDS
thread-lifetime retirement, O(1) CUDA graph capture, and
per-thread/capture-ID bounded fallback retention) and device broadcast
primitives into
`flashinfer/fused_moe/cute_dsl/blackwell/moe_scheduler.py`, removing
~400 lines of duplicated scheduler code across `moe_w4a16.py` and
`moe_w4a16_kernel.py`.
- Keyed `get_hardware_info` and `get_max_active_clusters` by CUDA device
index in `flashinfer/cute_dsl/utils.py`, launched exact persistent grids
(`min(max_active_clusters, work_clusters) * cta_group_size` via
device-aware `get_max_active_clusters`), restored single-CTA ancestor
publication (`publishes_ancestors`), and gated dynamic scheduling
statically (`work_clusters > max_active_clusters`, `num_tokens > 4`, and
excluding short-K low-latency tiles `route_tile < 64 and k_tiles <= 3`).
- Acquired `info_pipe` slots before claiming from the global atomic
counter (preventing fast clusters from hoarding tail tiles) and derived
`num_tile_info_stages` statically from compile-time `k_tiles` and
`is_low_latency_tile = route_tile < 64` (`4` for `k_tiles <= 3`, `1` for
long-K low-latency decode, `2`/`4` for prefill `route_tile >= 64`).
- Added a wave-bounded zero-atomic static fast path inside
`schedule_warp` for `is_low_latency_tile` (`<= 2` waves on Swap-AB; `<=
num_tile_info_stage + 1` waves on W4A16 so low-wave decode tiles never
suffer startup hoarding), extracted `_commit_tile_info` /
`_commit_linear_unit` to deduplicate `sInfo` publishing in
`schedule_warp`, and enabled the dynamic atomic-counter scheduler
unconditionally for all multi-wave W4A16 FC1 and FC2 GEMMs
(`num_problem_clusters > max_active_clusters`, matching Swap-AB with no
FC2 special-case dispatch), using acquire-before-claim, compile-time
`k_tiles`/`is_low_latency_tile`-derived `num_tile_info_stage`, and
wait-free low-latency FC2 PDL prefetch inside `launch_w4a16_moe`
(`pdl_wait_sched_counter=False`, keeping the wait on prefill and
standalone `_run_grouped_gemm` calls).
- Simplified `ALL_SWAP_AB_MOE_TACTICS` by 2× (`360 → 180` tactics) by
removing the static-vs-CLC search axis (legacy 5-tuples remain accepted
by `canonicalize_swap_ab_tactic`), and pruned impossible `route_tile >
max(16, next_pow2(num_tokens))` tiles in both
`get_valid_swap_ab_tactics` and
`CuteDslFusedMoEW4A16Runner.get_valid_tactics` (since each token selects
distinct experts, no expert can receive more than `num_tokens` tokens).
- **TMEM/SMEM Sizing, Dynamic-N Gather Pruning, & PDL Placement
(`moe_swap_ab_kernel.py`):**
- Expanded TMEM accumulator staging from `min(2, ...)` to `min(8,
(capacity - scale_cols) // acc_cols)` (zero operand-stage drops across
all 180 configs).
- Shrunk SMEM operand `sB` for `route_tile=16` to
`physical_tiler=(mma_m, 16, tile_k)` while preserving
`allocated_n=max(32, route_tile)` for TMEM columns (+1 operand stage on
16 decode configs).
- Switched bulk epilogue SMEM sizing to non-greedy reservation
(`route_tile` single-buffered on `route_tile <= 32`, upgrading to
double-buffered when remaining SMEM fits; `(32, 2)` on `route_tile >=
64`, upgrading to `(64, 2)` when 32 KB fits), unlocking +1 operand stage
on 23 prefill FC2 configs while preserving TMA double-buffering
everywhere.
- Pruned unused FC1 TMA Gather4 row groups beyond dynamic `mma_n //
cta_group_size` with exact `gather_tx_bytes`, scoped `route_tile=16`
gather participation to `active_gather_warps=2`, added kernel-entry TMA
descriptor prefetching, and gated FC2 non-fused PDL signal placement on
`is_low_latency_tile`.
- **Unified Bulk Epilogue for FC2 & BF16 FC1
(`moe_swap_ab_kernel.py`):**
- Generalized `Ld16x256b + stmatrix.trans + 2D TMA` into
`Sm100BlockScaledMoeEpilogue.run_bulk_tile` across all `route_tile >=
16` (`16, 32, 64, 128, 256`) for both non-fused FC2 (all four dtypes)
and per-token BF16/FP16 FC1 (gated 64-ch and non-gated 128-ch).
- Replaced the 6-TMEM-pass `_run_token_group` partial-slab fallback with
coalesced, bank-conflict-free `LDS.128 -> STG.128` directly from the
transposed `SW128` SMEM buffer (writing only exact live rows, zero
padding write amplification).
- Generalized accumulator overlap (`overlap_acc`) to `channel_tiles ==
2` (`M=512, route_tile=128`) and up to 128 protected columns
(`k_steps=8` overlap), released `acc_pipe` immediately after the final
protected TMEM read before `stmatrix`/TMA, replaced per-tile TMA drains
with a unified cross-tile `(bulk_stage, tma_pending)` TMA S2G stage ring
(draining only when all SMEM stages are in flight and once at epilogue
exit), hoisted per-token scale shuffles once per 8-token group (4× fewer
`SHFL.IDX`), and guarded SwiGLU `fmin` clamping when `swiglu_limit ==
inf`.
- **Deterministic Finalize (`moe_finalize.py`, `fused_moe.py`):**
- Passed `expected_active_slots` to `moe_unpermute` on the non-fused
finalize path (shared across all 5 dtypes), added a 32-byte-aligned
256-bit (`LDG.256`/`STG.256`) vector path for prefill, and gated PDL on
`num_tokens < 512` to avoid `griddepcontrol_wait` serialization across
large multi-wave grids.
- **Per-Token NVFP4 4over6 Quantization & Host Fast Paths
(`nvfp4_quantize.py`, `quantization_cute_dsl_utils.py`, `fused_moe.py`,
`moe_swap_ab.py`):**
- Added sub-warp / multi-row-per-CTA row packing (`threads_per_row` down
to `8`, using exact per-sub-warp `membermask` butterfly reductions with
zero SMEM/barriers) and passed `expected_rows` from Swap-AB `quant2`,
achieving 90–100% lane utilization across narrow-`K` TP intermediates
(`K = 256, 384, 576, 640`) and wide-`K` EP intermediates (lifting
`per-token` prefill geomean to `+17.79%`, `tp-nemo3-ultra` prefill to
`+33.38%`, and peak speedup to `+35.54%` on `tp-kimi-k3 T=16384`).
- Optimized 4over6 MSE/MAE inner loop (100% bit-exact): hoisted
row-invariant `output_global_decode_scale` out of per-block `fdiv_rn`,
replaced 8-op `bfloat2_to_float2_scaled(..., 1.0)` with 2-op
`_bfloat2_to_f32x2`, fused E4M3→(FP32, FP16x2) scale decoding
(`_e4m3_to_f32_and_scale_h2`, fast-math error path only) with 8-element
unpacked decoding (`_decode_e2m1x8_with_scale_h2_to_f32x8`),
unconditionally adopted packed `f32x2`
(`mul_packed_f32x2`/`add_packed_f32x2`/`sub_packed_f32x2`, `rnd="rn"`,
PTX 8.6+ `sm_100+` matching `cvt.rn.satfinite.e2m1x2.f32`) with
sequential candidate 4→6 error evaluation (halving live decoded FP32
registers from 32 to 16 across both ordinary and per-token 4over6
kernels), added compile-time exact-block guards in
`_quantize_row_register_resident`, reused Pass-1 `block_max` in Pass 2,
capped strict 4over6 (`err_use_fast_math=False`) per-token block packing
(`1` block for `M <= 4096` or `K <= 2048`, up to `2` blocks for wide
large-`M` rows), and shared `_per_token_target_threads_per_sm` (768
threads/SM for 4over6 `3 <= blocks_per_thread <= 8`, except partial
multi-warp rows with `<= 4` blocks/thread where 1024 threads/SM wins).
- Coalesced `SF_LAYOUT_128x4` zeroing to 32-bit `st_global_u32`, bounded
inactive-row SF zeroing to the 16-row MMA alignment boundary for
routed-MoE workspaces (`sf_rows_per_group` with `rows_per_group % 16 ==
0`), fast-pathed canonical scale tensors, and moved `can_implement()`
inside the cache-miss branch of `_run_blockscaled_gemm()` after upfront
argument validation.
- **Transferable W4A16 Optimizations (`moe_w4a16_kernel.py`,
`moe_w4a16.py`, `fused_moe.py`, `tuner.py`):**
- Shared `moe_scheduler.py`, `moe_finalize.py` (256-bit vector path +
large-grid PDL gate + `expected_active_slots`), exact `route_tile`
pruning, always-on multi-wave dynamic counter scheduling for both FC1
and FC2 (`num_problem_clusters > max_active_clusters`) with
acquire-before-claim, wave-bounded startup static fallback (`total_units
<= (num_tile_info_stage + 1) * num_active_clusters` on `route_tile <
64`), compile-time `k_tiles`/`is_low_latency_tile`-sized
`num_tile_info_stage`, safe low-latency FC2 PDL multi-tile weight
prefetch inside `launch_w4a16_moe`, and Swap-AB's dynamic
`weight_cache_policy` (`0` vs `evict_first`).
- **Deliberate Non-Goals:**
- `use_fused_finalize=True`, non-Swap-AB legacy paths, and persistent
on-disk CuTe-DSL compilation caching are out of scope.
- `(w4a8, tp-v41-flash)` and `(mxfp8, tp-v41-flash)` remain unsupported
(`v41-flash` TP4 `intermediate_size = 576` is not divisible by 128,
matching #7290).

### Speedup Heatmap (Before PR `5013c1838` vs Current `cbb7e5b91`)

Measured end-to-end latency on **NVIDIA B300 (SM103)** using interleaved
**C→A→A→C** cold-L2 CUDA graph replays with **CUPTI** timing
(`nvcr.io/nvidia/pytorch:26.05-py3`, CUDA `13.2`,
`nvidia-cutlass-dsl==4.8.0`), non-fused finalize
(`use_fused_finalize=False`), across all 38 supported `(dtype, model,
topology)` jobs × 11 target token counts (`T = 4, 8, 16, 32, 64, 128,
256, 512, 4096, 8192, 16384`; `T = 1, 2` excluded from targets; `(w4a8,
tp-v41-flash)` and `(mxfp8, tp-v41-flash)` are excluded because
`v41-flash` TP4 `intermediate_size = 576` is not divisible by 128,
matching #7290).

#### Summary Geomean Speedup (418 cells, `T >= 4`)

| Dtype | Decode (T=4..512) | Prefill (T=4k..16k) | All (T>=4) | Cells
(T>=4) |
| :--- | ---: | ---: | ---: | ---: |
| **NVFP4 W4A4** | `+1.38%` | `+6.67%` | `+2.80%` | 88 |
| **NVFP4 Per-Token (4over6)** | `+1.97%` | `+17.79%` | `+6.06%` | 88 |
| **MXFP4x8 (W4A8)** | `+1.58%` | `+5.66%` | `+2.68%` | 77 |
| **MXFP8 (W8A8)** | `+0.73%` | `+4.57%` | `+1.76%` | 77 |
| **Split W4A16 (NVFP4×BF16)** | `+1.25%` | `+2.75%` | `+1.66%` | 88 |
| **Overall Geomean** | **`+1.39%`** | **`+7.48%`** | **`+3.02%`** |
**418** |

#### Expert Parallelism (EP)

![Swap-AB CuTe DSL MoE EP Speedup
Heatmap](https://raw.githubusercontent.com/zianglih/flashinfer/92e07cec76f577ba9fe6a4c1b1c37b89f2c70f7f/swap-ab-c10-ep.png)

#### Tensor Parallelism (TP)

![Swap-AB CuTe DSL MoE TP Speedup
Heatmap](https://raw.githubusercontent.com/zianglih/flashinfer/92e07cec76f577ba9fe6a4c1b1c37b89f2c70f7f/swap-ab-c10-tp.png)

<details>
<summary>Complete Raw C→A→A→C Benchmark Tables (Before → After us,
Speedup %)</summary>

#### NVFP4 W4A4

| Workload | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 4,096 | 8,192 |
16,384 | Decode | Prefill | All>=4 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: | ---: | ---: | ---: | ---: |
| V3 EP8 | 41.4→40.5 (+2.1%) | 52.5→52.2 (+0.7%) | 61.9→61.6 (+0.5%) |
89.9→89.9 (-0.1%) | 116.6→118.2 (-1.3%) | 120.2→120.8 (-0.5%) |
129.3→128.2 (+0.9%) | 132.5→131.6 (+0.7%) | 188.8→186.3 (+1.3%) |
290.3→285.7 (+1.6%) | 510.6→491.2 (+4.0%) | +0.37% | +2.28% | +0.88% |
| V3 TP8 | 30.5→30.5 (+0.0%) | 44.5→43.6 (+2.0%) | 65.3→64.5 (+1.1%) |
97.5→91.9 (+6.1%) | 121.2→117.1 (+3.5%) | 133.9→127.9 (+4.7%) |
137.0→137.0 (+0.0%) | 162.2→157.1 (+3.2%) | 375.3→343.3 (+9.3%) |
606.9→530.0 (+14.5%) | 1085.1→958.5 (+13.2%) | +2.56% | +12.32% | +5.14%
|
| V41F EP4 | 30.7→28.9 (+6.4%) | 41.0→40.2 (+2.2%) | 56.0→55.7 (+0.6%) |
110.3→110.8 (-0.4%) | 181.1→181.2 (-0.1%) | 238.2→238.8 (-0.3%) |
274.7→276.2 (-0.6%) | 280.4→279.9 (+0.2%) | 323.3→318.3 (+1.6%) |
393.9→383.6 (+2.7%) | 604.3→567.2 (+6.5%) | +0.98% | +3.58% | +1.68% |
| V41F TP4 | 30.3→30.8 (-1.6%) | 46.8→45.8 (+2.1%) | 79.3→76.1 (+4.2%) |
123.7→119.5 (+3.5%) | 185.8→180.6 (+2.9%) | 248.4→242.5 (+2.4%) |
284.4→279.9 (+1.6%) | 291.8→285.1 (+2.3%) | 419.8→409.3 (+2.6%) |
592.8→558.5 (+6.1%) | 1024.3→873.7 (+17.2%) | +2.18% | +8.47% | +3.86% |
| K3 EP8 | 45.9→45.4 (+0.9%) | 63.1→61.4 (+2.8%) | 92.4→91.8 (+0.7%) |
153.4→153.1 (+0.2%) | 212.6→210.5 (+1.0%) | 268.4→267.1 (+0.5%) |
301.3→299.4 (+0.7%) | 310.1→307.0 (+1.0%) | 362.6→348.7 (+4.0%) |
454.3→437.4 (+3.8%) | 707.4→711.4 (-0.6%) | +0.96% | +2.41% | +1.36% |
| K3 TP8 | 36.0→35.7 (+0.6%) | 56.9→57.4 (-0.9%) | 92.5→88.9 (+4.1%) |
155.3→143.0 (+8.6%) | 212.5→207.7 (+2.3%) | 279.2→271.5 (+2.8%) |
312.1→306.5 (+1.8%) | 327.8→320.4 (+2.3%) | 538.7→486.1 (+10.8%) |
765.3→701.7 (+9.1%) | 1397.0→1238.8 (+12.8%) | +2.67% | +10.87% | +4.84%
|
| N3U EP8 | 31.8→33.3 (-4.4%) | 43.2→42.3 (+2.1%) | 74.8→75.0 (-0.3%) |
90.8→88.7 (+2.4%) | 114.9→114.2 (+0.6%) | 121.1→119.1 (+1.6%) |
124.1→124.7 (-0.4%) | 127.5→128.2 (-0.5%) | 208.6→205.3 (+1.6%) |
329.8→305.8 (+7.8%) | 546.4→515.2 (+6.1%) | +0.11% | +5.13% | +1.45% |
| N3U TP8 | 34.1→32.9 (+3.7%) | 48.6→49.4 (-1.5%) | 70.9→70.4 (+0.7%) |
96.5→97.4 (-1.0%) | 118.5→115.7 (+2.3%) | 121.7→123.2 (-1.2%) |
131.2→127.7 (+2.8%) | 136.6→131.0 (+4.2%) | 358.7→335.7 (+6.9%) |
626.4→563.9 (+11.1%) | 1126.4→1037.3 (+8.6%) | +1.24% | +8.83% | +3.26%
|

#### NVFP4 Per-Token (4over6)

| Workload | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 4,096 | 8,192 |
16,384 | Decode | Prefill | All>=4 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: | ---: | ---: | ---: | ---: |
| V3 EP8 | 45.7→44.9 (+1.7%) | 56.3→57.7 (-2.4%) | 67.1→67.2 (-0.2%) |
93.8→95.4 (-1.7%) | 122.1→123.1 (-0.8%) | 125.7→126.1 (-0.3%) |
136.2→135.6 (+0.4%) | 143.3→140.2 (+2.2%) | 239.5→226.6 (+5.7%) |
357.0→348.0 (+2.6%) | 621.1→597.4 (+4.0%) | -0.15% | +4.08% | +0.98% |
| V3 TP8 | 36.2→34.9 (+3.7%) | 49.9→48.3 (+3.4%) | 74.4→70.4 (+5.8%) |
109.8→100.5 (+9.2%) | 137.2→130.4 (+5.3%) | 147.0→141.0 (+4.2%) |
154.2→148.1 (+4.1%) | 187.4→170.3 (+10.0%) | 465.2→382.9 (+21.5%) |
776.5→629.4 (+23.4%) | 1387.9→1148.8 (+20.8%) | +5.69% | +21.89% |
+9.88% |
| V41F EP4 | 35.6→34.5 (+3.1%) | 45.3→45.6 (-0.8%) | 62.7→61.2 (+2.5%) |
116.0→115.9 (+0.1%) | 186.3→187.5 (-0.6%) | 244.5→245.0 (-0.2%) |
283.8→282.8 (+0.4%) | 294.5→289.2 (+1.8%) | 386.6→358.5 (+7.9%) |
484.4→465.6 (+4.0%) | 765.2→675.8 (+13.2%) | +0.76% | +8.31% | +2.77% |
| V41F TP4 | 35.0→34.3 (+1.9%) | 52.7→51.3 (+2.9%) | 84.0→81.4 (+3.2%) |
130.4→126.1 (+3.5%) | 189.8→186.6 (+1.7%) | 255.2→250.1 (+2.0%) |
293.0→286.8 (+2.2%) | 302.7→294.3 (+2.8%) | 523.5→453.1 (+15.5%) |
719.2→639.8 (+12.4%) | 1269.0→998.5 (+27.1%) | +2.51% | +18.18% | +6.57%
|
| K3 EP8 | 50.6→49.8 (+1.6%) | 66.0→66.8 (-1.1%) | 97.5→96.9 (+0.6%) |
158.0→158.7 (-0.4%) | 218.5→217.2 (+0.6%) | 275.9→274.0 (+0.7%) |
311.5→307.3 (+1.4%) | 330.2→319.6 (+3.3%) | 442.6→405.5 (+9.2%) |
615.9→548.5 (+12.3%) | 1039.4→855.7 (+21.5%) | +0.81% | +14.19% | +4.30%
|
| K3 TP8 | 41.3→39.8 (+3.8%) | 64.8→62.2 (+4.1%) | 98.5→95.3 (+3.4%) |
161.5→151.5 (+6.6%) | 226.5→218.8 (+3.5%) | 294.3→281.0 (+4.7%) |
329.5→313.1 (+5.2%) | 347.2→333.8 (+4.0%) | 658.0→553.8 (+18.8%) |
1029.2→838.6 (+22.7%) | 1937.7→1429.7 (+35.5%) | +4.42% | +25.50% |
+9.79% |
| N3U EP8 | 38.0→37.4 (+1.7%) | 46.9→48.0 (-2.3%) | 79.9→80.0 (-0.1%) |
95.6→95.4 (+0.3%) | 122.1→119.6 (+2.0%) | 128.3→126.8 (+1.1%) |
136.4→133.8 (+1.9%) | 146.4→146.8 (-0.3%) | 323.2→286.0 (+13.0%) |
537.3→444.1 (+21.0%) | 929.9→748.0 (+24.3%) | +0.54% | +19.35% | +5.35%
|
| N3U TP8 | 38.2→37.1 (+3.0%) | 56.1→56.2 (-0.3%) | 77.7→77.2 (+0.7%) |
106.8→107.1 (-0.2%) | 128.2→126.9 (+1.0%) | 133.6→133.7 (-0.1%) |
145.8→144.3 (+1.0%) | 164.2→155.9 (+5.4%) | 545.3→416.7 (+30.9%) |
954.0→707.6 (+34.8%) | 1783.9→1326.4 (+34.5%) | +1.31% | +33.38% |
+9.20% |

#### MXFP4x8 (W4A8)

| Workload | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 4,096 | 8,192 |
16,384 | Decode | Prefill | All>=4 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: | ---: | ---: | ---: | ---: |
| V3 EP8 | 39.9→40.0 (-0.2%) | 53.4→52.4 (+1.9%) | 61.7→60.4 (+2.1%) |
88.5→88.1 (+0.4%) | 117.0→116.5 (+0.4%) | 119.4→119.2 (+0.2%) |
127.5→125.2 (+1.8%) | 131.4→129.2 (+1.7%) | 215.4→202.7 (+6.3%) |
341.9→335.9 (+1.8%) | 645.8→618.7 (+4.4%) | +1.03% | +4.13% | +1.86% |
| V3 TP8 | 29.8→29.4 (+1.4%) | 44.0→43.1 (+2.1%) | 67.7→63.4 (+6.8%) |
94.7→90.2 (+4.9%) | 123.1→118.8 (+3.6%) | 131.3→128.4 (+2.3%) |
137.6→133.9 (+2.8%) | 145.4→161.6 (-10.0%) | 382.8→347.2 (+10.2%) |
677.1→586.1 (+15.5%) | 1234.7→1125.1 (+9.7%) | +1.63% | +11.81% | +4.31%
|
| V41F EP4 | 30.3→30.1 (+0.5%) | 42.0→41.3 (+1.7%) | 54.9→54.0 (+1.7%) |
107.1→106.6 (+0.4%) | 175.2→175.6 (-0.3%) | 229.9→230.9 (-0.4%) |
266.5→264.9 (+0.6%) | 271.0→269.9 (+0.4%) | 336.2→327.1 (+2.8%) |
479.6→459.1 (+4.5%) | 831.7→816.3 (+1.9%) | +0.57% | +3.04% | +1.24% |
| K3 EP8 | 45.9→44.5 (+3.2%) | 60.6→59.2 (+2.3%) | 90.2→88.9 (+1.5%) |
149.5→147.3 (+1.5%) | 204.3→203.6 (+0.3%) | 258.4→257.5 (+0.3%) |
293.2→289.0 (+1.4%) | 299.9→298.5 (+0.5%) | 376.5→364.7 (+3.2%) |
559.0→530.7 (+5.3%) | 1031.0→982.4 (+4.9%) | +1.38% | +4.50% | +2.22% |
| K3 TP8 | 36.0→35.2 (+2.2%) | 56.8→55.8 (+1.7%) | 91.3→85.0 (+7.4%) |
151.6→136.6 (+11.0%) | 203.5→198.2 (+2.7%) | 265.8→259.2 (+2.6%) |
298.8→291.6 (+2.5%) | 321.3→312.9 (+2.7%) | 537.5→515.6 (+4.3%) |
866.7→799.7 (+8.4%) | 1689.5→1637.6 (+3.2%) | +4.04% | +5.24% | +4.37% |
| N3U EP8 | 32.5→33.9 (-3.9%) | 44.9→40.5 (+10.8%) | 73.1→71.5 (+2.2%) |
88.4→86.6 (+2.1%) | 111.9→111.5 (+0.3%) | 117.5→115.8 (+1.5%) |
121.5→122.1 (-0.5%) | 127.3→125.9 (+1.1%) | 246.2→228.8 (+7.6%) |
393.6→382.6 (+2.9%) | 769.9→697.8 (+10.3%) | +1.63% | +6.90% | +3.04% |
| N3U TP8 | 32.6→32.7 (-0.2%) | 48.7→47.0 (+3.6%) | 70.1→69.2 (+1.4%) |
95.4→93.1 (+2.5%) | 113.7→114.0 (-0.3%) | 119.9→120.3 (-0.3%) |
129.1→130.2 (-0.9%) | 136.5→135.7 (+0.6%) | 368.0→346.8 (+6.1%) |
640.2→615.8 (+4.0%) | 1215.4→1184.1 (+2.6%) | +0.80% | +4.23% | +1.72% |

#### MXFP8 (W8A8)

| Workload | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 4,096 | 8,192 |
16,384 | Decode | Prefill | All>=4 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: | ---: | ---: | ---: | ---: |
| V3 EP8 | 60.9→59.5 (+2.4%) | 83.1→81.5 (+1.9%) | 101.3→98.4 (+2.9%) |
149.0→150.7 (-1.2%) | 201.0→200.9 (+0.1%) | 206.2→205.1 (+0.5%) |
220.6→219.4 (+0.6%) | 223.5→221.5 (+0.9%) | 280.5→275.4 (+1.9%) |
404.3→397.9 (+1.6%) | 709.9→698.1 (+1.7%) | +1.00% | +1.73% | +1.20% |
| V3 TP8 | 39.6→40.1 (-1.3%) | 62.5→62.1 (+0.5%) | 103.6→100.7 (+2.9%) |
147.2→147.7 (-0.4%) | 197.9→197.9 (+0.0%) | 212.3→213.0 (-0.3%) |
221.7→222.8 (-0.5%) | 242.8→240.6 (+0.9%) | 446.5→416.5 (+7.2%) |
723.3→632.4 (+14.4%) | 1324.9→1163.2 (+13.9%) | +0.22% | +11.77% |
+3.25% |
| V41F EP4 | 43.7→43.2 (+1.3%) | 65.2→63.8 (+2.2%) | 89.9→89.5 (+0.5%) |
190.3→189.0 (+0.7%) | 321.0→319.6 (+0.4%) | 426.6→425.3 (+0.3%) |
492.9→491.9 (+0.2%) | 499.7→499.0 (+0.1%) | 551.5→546.0 (+1.0%) |
619.4→610.5 (+1.5%) | 936.1→914.6 (+2.3%) | +0.72% | +1.60% | +0.96% |
| K3 EP8 | 72.0→70.5 (+2.1%) | 98.4→97.8 (+0.7%) | 156.0→154.2 (+1.1%) |
268.5→266.4 (+0.8%) | 374.9→374.0 (+0.2%) | 479.3→477.8 (+0.3%) |
538.0→536.3 (+0.3%) | 546.7→543.2 (+0.7%) | 613.9→603.4 (+1.7%) |
711.0→682.4 (+4.2%) | 1182.3→1164.4 (+1.5%) | +0.78% | +2.48% | +1.24% |
| K3 TP8 | 51.8→51.2 (+1.2%) | 89.2→86.8 (+2.7%) | 146.7→146.0 (+0.5%) |
247.0→244.7 (+1.0%) | 370.4→362.8 (+2.1%) | 483.3→477.6 (+1.2%) |
542.1→538.2 (+0.7%) | 560.2→561.7 (-0.3%) | 760.5→734.0 (+3.6%) |
987.1→938.6 (+5.2%) | 1803.3→1665.1 (+8.3%) | +1.12% | +5.67% | +2.34% |
| N3U EP8 | 44.1→44.7 (-1.4%) | 67.0→63.5 (+5.6%) | 123.6→122.3 (+1.1%)
| 150.8→149.1 (+1.1%) | 194.3→194.0 (+0.1%) | 207.5→204.5 (+1.5%) |
211.8→211.0 (+0.4%) | 216.8→212.7 (+1.9%) | 298.9→288.0 (+3.8%) |
443.8→431.3 (+2.9%) | 787.9→721.0 (+9.3%) | +1.28% | +5.29% | +2.36% |
| N3U TP8 | 45.8→45.7 (+0.1%) | 73.3→74.0 (-0.9%) | 113.2→112.8 (+0.4%)
| 158.9→160.4 (-0.9%) | 195.7→195.5 (+0.1%) | 206.9→207.5 (-0.3%) |
219.7→220.1 (-0.2%) | 225.5→222.4 (+1.4%) | 412.8→394.8 (+4.6%) |
712.4→671.5 (+6.1%) | 1288.7→1279.0 (+0.8%) | -0.04% | +3.78% | +0.99% |

#### Split W4A16 (NVFP4×BF16)

| Workload | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 4,096 | 8,192 |
16,384 | Decode | Prefill | All>=4 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
---: | ---: | ---: | ---: | ---: |
| V3 EP8 | 45.5→44.1 (+3.3%) | 56.4→55.2 (+2.1%) | 64.6→63.6 (+1.5%) |
93.0→93.5 (-0.5%) | 123.9→122.3 (+1.4%) | 126.4→124.6 (+1.4%) |
134.9→131.7 (+2.4%) | 138.8→135.7 (+2.3%) | 267.2→263.5 (+1.4%) |
520.8→498.8 (+4.4%) | 1076.1→996.2 (+8.0%) | +1.73% | +4.57% | +2.50% |
| V3 TP8 | 31.5→32.4 (-2.7%) | 46.1→46.6 (-1.1%) | 64.4→63.9 (+0.8%) |
93.7→92.2 (+1.7%) | 122.2→120.2 (+1.7%) | 128.9→127.9 (+0.7%) |
137.0→135.1 (+1.4%) | 156.4→150.8 (+3.7%) | 451.5→444.3 (+1.6%) |
822.1→801.5 (+2.6%) | 1683.7→1584.5 (+6.3%) | +0.76% | +3.46% | +1.49% |
| V41F EP4 | 32.2→32.7 (-1.5%) | 42.3→44.0 (-3.9%) | 58.9→58.7 (+0.5%) |
114.2→112.7 (+1.3%) | 191.9→185.4 (+3.5%) | 248.2→242.4 (+2.4%) |
288.6→280.6 (+2.9%) | 293.2→285.6 (+2.7%) | 424.5→425.0 (-0.1%) |
669.0→683.6 (-2.1%) | 1468.1→1375.8 (+6.7%) | +0.96% | +1.41% | +1.08% |
| V41F TP4 | 35.0→35.1 (-0.4%) | 52.1→49.4 (+5.4%) | 84.3→82.6 (+2.1%) |
127.1→126.4 (+0.6%) | 192.6→188.9 (+2.0%) | 255.7→254.4 (+0.5%) |
297.3→292.8 (+1.6%) | 306.4→300.2 (+2.1%) | 523.4→528.3 (-0.9%) |
871.8→907.0 (-3.9%) | 1854.0→1793.9 (+3.3%) | +1.72% | -0.53% | +1.10% |
| K3 EP8 | 49.6→47.9 (+3.5%) | 64.4→64.6 (-0.3%) | 96.7→95.7 (+1.0%) |
158.0→157.1 (+0.6%) | 218.5→217.2 (+0.6%) | 277.3→274.1 (+1.2%) |
311.5→306.3 (+1.7%) | 322.3→317.5 (+1.5%) | 514.0→509.4 (+0.9%) |
971.7→948.2 (+2.5%) | 1943.5→1836.0 (+5.9%) | +1.20% | +3.06% | +1.70% |
| K3 TP8 | 39.3→39.3 (+0.0%) | 62.2→60.8 (+2.3%) | 94.3→93.0 (+1.3%) |
151.4→146.7 (+3.2%) | 218.9→212.1 (+3.2%) | 284.0→275.8 (+3.0%) |
322.0→314.8 (+2.3%) | 339.2→337.4 (+0.5%) | 628.2→656.7 (-4.3%) |
1186.9→1207.9 (-1.7%) | 2332.7→2254.2 (+3.5%) | +1.98% | -0.92% | +1.18%
|
| N3U EP8 | 35.1→35.3 (-0.8%) | 43.4→43.7 (-0.7%) | 77.1→77.8 (-0.8%) |
92.6→94.1 (-1.6%) | 120.1→118.0 (+1.8%) | 124.6→123.1 (+1.2%) |
131.0→129.2 (+1.4%) | 141.1→139.7 (+1.0%) | 377.1→372.7 (+1.2%) |
681.9→634.4 (+7.5%) | 1420.4→1293.9 (+9.8%) | +0.17% | +6.09% | +1.75% |
| N3U TP8 | 35.6→35.3 (+1.0%) | 51.4→51.7 (-0.5%) | 74.8→73.3 (+2.1%) |
99.8→98.6 (+1.2%) | 122.1→119.6 (+2.1%) | 130.8→128.7 (+1.7%) |
139.1→137.3 (+1.3%) | 159.4→154.4 (+3.3%) | 492.3→473.3 (+4.0%) |
900.5→840.4 (+7.2%) | 1894.5→1820.8 (+4.0%) | +1.51% | +5.06% | +2.46% |

</details>

### Validation & Methodology

- **Hardware & Environment:** **NVIDIA B300** (SM103, `c2` cluster),
container `nvcr.io/nvidia/pytorch:26.05-py3` (CUDA `13.2.1.009`, PyTorch
`2.12.0a0+5aff3928d8.nv26.05`), `nvidia-cutlass-dsl[cu13]==4.8.0`,
`cupti-python==13.2.0`, `apache-tvm-ffi==0.1.16`, Compute Sanitizer
`2026.3.0.0` (`build 38637409`).
- **MoE Benchmark Methodology:** Unchanged
`benchmarks/bench_moe_deepseek.py` (`--swap-ab --no-fused-finalize
--cuda-graph --cupti --autotune`), cold-L2 CUDA graph replays, same-GPU
interleaved **C→A→A→C** (`5013c1838` vs `6d2e2a3bb`, full 5-dtype sweep
`c10-reviewfix-b300` across all **38 supported `(dtype, job)` pairs** ×
11 target token counts `T = 4..16,384` = **418 cells**; `345/418`
positive, `38/38` workloads net positive, `10/418 < -2%`; overall
geomean `+3.02%`; spot-checked on `46f0f47ad` for `per-token` `ep-v3
+1.43%`, `tp-kimi-k3 +10.14%`, `tp-nemo3-ultra +9.21%`; re-verified
perf-neutral on `2c1cfbe13` vs `46f0f47ad` across all 5 dtypes — 55
cells: `w4a4 -0.05%`, `per-token +0.10%`, `w4a8 +0.01%`, `mxfp8 -0.14%`,
`w4a16 +0.33%`, overall **`+0.05%`**; and on `7ce1d35ae` vs `46f0f47ad`
for `per-token tp-kimi-k3`: **`+0.05%`**).
- **Standalone NVFP4 Quantizer Benchmark (`46f0f47ad` vs `5013c1838`,
spot-checked on `2c1cfbe13`):** Unchanged
`benchmarks/bench_nvfp4_quantize_backend_comparison.py` (`--bandwidth
--cuda-graph --no-heatmap --num-iters 30 --dry-run-iters 5 --seed 42`,
built-in 22×15 `M × K` grid `M = 1..32,768`, `K = 128..16,384`, CUPTI,
cold L2, same-GPU interleaved **C→A→A→C** on B300):
- **Ordinary NVFP4 standard** (`128x4, 8x4, linear`; 990 shapes):
**`-0.07%`** overall (`M>=128`: `-0.02%`; `128x4 +0.07%`, `8x4 -0.03%`,
`linear -0.25%` — neutral, zero regression).
- **Ordinary NVFP4 4over6 fast MSE** (`128x4, 8x4, linear`; 990 shapes):
**`+6.10%`** overall (`M>=128`: **`+8.33%`**, `128x4 +6.70%`, `8x4
+5.97%`, `linear +5.65%`, `854/990` positive, peak `+27.53%`).
- **Ordinary NVFP4 4over6 strict MSE** (`128x4, linear`; 660 shapes):
**`+1.24%`** overall (`M>=128`: **`+1.49%`**, `128x4 +0.98%`, `linear
+1.50%`, `605/660` positive, `0/660 < -5%`).
- **Per-Token NVFP4 standard** (`128x4, 8x4, linear`; 990 shapes):
**`+16.59%`** overall (`M>=128`: **`+25.08%`**, `128x4 +17.10%`, `8x4
+16.21%`, `linear +16.46%`, peak `+217.71%`).
- **Per-Token NVFP4 4over6 fast MSE** (`128x4, 8x4, linear`; 990
shapes): **`+13.92%`** overall (`M>=128`: **`+20.31%`**, `128x4
+14.82%`, `8x4 +13.59%`, `linear +13.35%`, `892/990` positive, peak
`+252.90%`).
- **Per-Token NVFP4 4over6 strict MSE** (`128x4, linear`; 660 shapes):
**`+9.98%`** overall (`M>=128`: **`+13.79%`**, `128x4 +10.52%`, `linear
+9.45%`, `622/660` positive, every `K = 128..16,384` positive, peak
`+287.85%`).
- Default `CUDA vs CuTe-DSL` backend comparison on `46f0f47ad` (`M =
16..16,384`, `K = 256..8,192`, all 3 layouts): CuTe-DSL faster on every
tested cell (`1.02×–3.60×` ordinary standard, `1.14×–2.69×` ordinary
4over6 fast, `1.14×–3.68×` per-token 4over6 fast).
- Re-verified on `2c1cfbe13` (`128x4`, 20 shapes `M = 128..16,384`, `K =
768..8,192`, same-GPU C→A→A→C vs `5013c1838`): `ord_std +0.01%`,
`ord_4o6_fast +9.72%`, `ord_4o6_strict +0.43%`, `pt_std +17.71%`,
`pt_4o6_fast +16.52%`, `pt_4o6_strict +3.48%`.
- **Lint & Typecheck (HEAD `cbb7e5b91`, all 14 modified files — 12
source + 2 test):**
  - `ruff check <14 files>`: **All checks passed**
  - `ruff format --check <14 files>`: **14 files already formatted**
- `uvx --from mypy==1.17.1 mypy --config-file pyproject.toml <12 source
files>`: **Success: no issues found in 12 source files**
- **Bit-Exactness vs `upstream/main` (`5013c1838` vs `cbb7e5b91`):**
- End-to-end 5-mode MoE (`w4a4`, `per-token` 4over6, `w4a8`, `mxfp8`,
`w4a16`; SwiGLU, SiTU, ReLU2; 1-CTA / 2-CTA / M=512; eager + CUDA graph
capture + 3× back-to-back graph replays verifying atomic counter reset):
**12 / 12 BIT-EXACT PASS** (`torch.equal == True`, re-verified on
`cbb7e5b91`).
- Multi-GPU (`cuda:0` + `cuda:1`) `get_hardware_info` /
`get_max_active_clusters` device isolation, cross-device
`launch_w4a16_moe`, and capture-only fallback-pool boundedness +
bit-exact graph replays before and after eager release: **PASS**
(verified on `cbb7e5b91`).
- Ordinary (`nvfp4_quantize_cute_dsl`) and per-token
(`nvfp4_quantize_per_token_cute_dsl`) 4over6 vs `5013c1838`
(`bfloat16`/`float16`, `K = 256, 384, 576, 1536, 2048, 7168`,
`128x4`/`8x4`/`linear`, `MSE`/`MAE`, `err_use_fast_math=True/False`):
**288 / 288 BIT-EXACT PASS** (`torch.equal == True` on packed FP4, block
scales, and per-token scales).
- **Cubin SASS Spill & Cross-Arch PTX Assembly Audit (`cuobjdump` &
`ptxas -v`):**
- `Sm100BlockScaledGroupedGemmKernel` (`moe_swap_ab_kernel.py`): **2,418
/ 2,418 cubins ZERO-SPILL** (`STACK:0, LOCAL:0`, max `REG:168`).
- `Sm100W4A16GroupedGemmKernel` (`moe_w4a16_kernel.py`): **264 / 264
cubins ZERO-SPILL** (`STACK:0, LOCAL:0, LDL:0, STL:0`, max `REG:128`).
- `NVFP4QuantizePerTokenKernel` (`nvfp4_quantize.py`, `46f0f47ad` `K =
2048` 4over6 MSE) cross-arch `ptxas` assembly:
- Fast (`err_use_fast_math=True`): `sm_100a` (`60` regs, `0B` stack),
`sm_103a` (`60` regs, `0B` stack), `sm_110a` (`64` regs, `0B` stack),
`sm_120a` (`63` regs, `0B` stack) — **ZERO SPILLS across all 4
architectures**.
- Strict (`err_use_fast_math=False`): `sm_100a` / `sm_103a` / `sm_110a`
/ `sm_120a` all assemble cleanly (`64` regs, `16B` stack, down from
`24B` on `5013c1838`).
- `_MoeFinalizeKernel` (`moe_finalize.py`): **25 / 26 cubins
ZERO-SPILL** (`1` cubin `REG:56, STACK:8`).
- **Pytest Suites on B300 (3,249 passed, 40 skipped, 0 failed):**
- `pytest -q tests/cpu/jit/test_cute_dsl_cache.py` (**96 passed**,
re-verified on `cbb7e5b91`) + `tests/moe/test_cute_dsl_moe_cache_key.py`
(**3 passed**, verified on `2c1cfbe13`)
- `pytest -q tests/utils/test_fp4_quantize.py
tests/utils/test_nvfp4_per_token_quantize_large_m.py`: **1,677 passed**
(`1,673 + 4`, verified on `2c1cfbe13`; `206` per-token + `4` large-M
re-verified on `cbb7e5b91`)
- `pytest -q tests/quantization/test_batch_invariant_nvfp4_quantize.py
tests/quantization/test_nvfp4_dequantize.py`: **167 passed** (verified
on `46f0f47ad`)
- `pytest -q tests/moe/test_cute_dsl_fused_moe.py`: **843 passed, 38
skipped** (full suite + `230` focused on `2c1cfbe13`; `40`
`TestCuteDslMoeW4A16` + `11` `swap_ab or per_token` re-verified on
`cbb7e5b91`)
- `pytest -q tests/moe/test_cute_dsl_mxfp8_moe.py` (**27 passed**,
re-verified on `2c1cfbe13`) + `tests/moe/test_unified_moe.py` (**436
passed, 2 skipped**, verified on `6d2e2a3bb`)
- **Compute Sanitizer `2026.3.0.0` (0 errors, 0 hazards):**
- Full `scripts/sanitize_cute_dsl_moe_swap_ab.py` sweep (`memcheck`,
`synccheck`, `racecheck-shard0..7` × 5 modes `w4a4, per-token, mxfp8,
w4a8, w4a16` × `t1, t8, t1024`, random + skewed routing, CUDA graph
capture/replay): **150 / 150 PASS** (`0` errors, `0` racecheck hazards),
plus targeted re-verification on `6d2e2a3bb`.
- Direct `compute-sanitizer --tool {memcheck,synccheck,racecheck}` on
`46f0f47ad` covering ordinary `nvfp4_quantize_cute_dsl` +
`nvfp4_quantize_per_token_cute_dsl` across 4over6 `MSE`/`MAE`,
`err_use_fast_math=True/False`, and `128x4`/`8x4`/`linear`: **3 / 3
PASS** (`0` errors, `0` hazards).
- **Limitations & Uncovered Scope:**
- Runtime benchmarks and sanitizer runs were executed on **SM103
(B300)**; `sm_100a`, `sm_110a`, and `sm_120a` were verified via `ptxas
-v` assembly rather than separate hardware execution.
- `use_fused_finalize=True` and non-Swap-AB legacy MoE kernels were not
benchmarked (out of scope).

## 🔍 Related Issues

- Follows up on #7290 (Blackwell Swap-AB split CuTe DSL MoE) and #10108
(Blackwell W4A16 split CuTe DSL MoE optimizations).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run `ruff check`, `ruff format --check`, and `mypy==1.17.1`
across all 13 modified files (11 source + 2 test) with 0 issues.

## 🧪 Tests

- [x] Existing MoE and NVFP4 quantization suites cover all modified
kernels and integration paths.
- [x] All tests are passing (`3,248 passed, 40 skipped, 0 failed` across
MoE + NVFP4 quantization + cache-key pytest suites, `12/12 + 288/288`
bit-exactness checks, and `150/150` + `3/3` Compute Sanitizer
`2026.3.0.0` runs).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/moe/test_cute_dsl_fused_moe.py
tests/moe/test_cute_dsl_mxfp8_moe.py
tests/moe/test_cute_dsl_moe_cache_key.py tests/moe/test_unified_moe.py
tests/utils/test_fp4_quantize.py
tests/utils/test_nvfp4_per_token_quantize_large_m.py
tests/quantization/test_batch_invariant_nvfp4_quantize.py
tests/quantization/test_nvfp4_dequantize.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 (Blackwell B200) / SM103
- CUDA Toolkit: 13.2 (cu13)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl[cu13]>=4.8.0`, `cupti-python` (for
benchmark CUPTI timing)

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
```

## Reviewer Notes

- Scope focuses on `swap_ab=True` with `use_fused_finalize=False`
(deterministic FP32 finalize) across all four block-scaled dtypes, plus
shared scheduler/finalize improvements applied cleanly to W4A16.
- All optimizations preserve zero-tolerance bit-exactness
(`torch.equal`) and clean SM103a SASS (`2,397/2,397` Swap-AB and
`264/264` W4A16 cubins zero-spill; `9/9` production 4over6 `f32x2`
per-token quant cubins `LDL=0, STL=0`).


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* MoE workloads now use dynamic work scheduling, with behavior adapted
to workload size and GPU capacity.
* MoE finalization can use wider BF16 vectors on eligible workloads;
parallelism-dependent launch behavior is adjusted for very large token
batches.
* Per-token NVFP4 quantization adapts its processing layout to input
dimensions and supports row-count hints.
* NVFP4 quantization and MoE output processing include updated paths for
bulk work and routed rows.
* **Compatibility**
* MoE scheduler options now use dynamic-scheduling settings in place of
the previous scheduler settings.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [68ae72f](https://github.com/flashinfer-ai/flashinfer/commit/68ae72ffd945d9f1dc8657657ace30873b36114f)

- **作者**: Aarush Agarwal
- **时间**: 2026-12-10T22:46:13Z
- **提交信息**: perf(gemm): CuTe-DSL disk cache for SM107, SM120 and warp split-K mm_mxfp8 runners (#9517)

## Summary

Closes #9452

SM100 persistent / split-K `mm_mxfp8` is already persisted on main
(#6615). This adds the disk cache to the runners that were still
memory-only:

| Runner | Disk module |
|---|---|
| SM107 `mm_mxfp8` | `mm_mxfp8_sm107` |
| SM120 (b12x) `mm_mxfp8` | `mm_mxfp8_sm120` |
| Warp split-K `mm_mxfp8` | `mm_mxfp8_warp_splitk` (non-TVM-FFI object
export, as in `prims_ts/moe/compile_cache.py`) |

Each runner gets its own cache key, symbol-safe disk name (every codegen
parameter encoded) and source fingerprint. Separate modules mean a
change to one arch's kernel does not wipe the others. If an existing
object fails to load and its replacement fails to export, the shared
cache can still raise the loader error. Tracked in #10646.

Not touched: SM107 `bmm_mxfp8`.

## Validation

Verified on an RTX PRO 6000 Blackwell (SM120):
- [x] CPU tests: `pytest tests/cpu/jit/test_cute_dsl_cache.py -k mxfp8`
→ 42 passed.
- [x] Warp split-K persists and reloads. A cold process compiled and
wrote
`mm_mxfp8_warp_splitk_sm120a_cute_dsl/bfloat16_n2048_k2048_t16x8x512x4x1_pdl0.o`;
a fresh process logged "Loaded cached CuTe-DSL kernel".
`cute_ext.compile` results do support `dump_to_object`. First-call time
0.33 s cold vs 0.04 s warm. Output is bitwise identical, cosine
similarity vs the bf16 reference is 0.99929 (m=8, n=k=2048).

Also verified on an RTX PRO 6000 with CUDA 13.0:
- [x] SM120 b12x: `pytest tests/gemm/test_mm_mxfp8.py
tests/gemm/test_mm_mxfp8_sm120.py -k b12x` → 515 passed cold (39 s) and
515 passed warm (24 s), 20 kernels persisted. This caught a bug now
fixed in the second commit: a kernel reloaded from disk needs the
optional `svdquant_*` args passed explicitly (12 params, no Python
defaults).

Verified on SM107 by @leejnau ([results in
#9452](https://github.com/flashinfer-ai/flashinfer/issues/9452#issuecomment-7051660808)),
one VR NVL72 GPU, CUDA 13.4:
- [x] SM107 runner on GPU, and the issue's fresh-process autotune time
with a warm cache. `mm_mxfp8(backend="auto")` under `autotune(True)` on
the 8 DeepSeek-V4.1 shapes from #9020: warm 274 s on main → **151 s**
with this PR (−45%); the two warm runs agreed within 0.1 s. Cold is 328
s → 351 s (+7%), the cost of exporting kernels to disk on first compile.




<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **Improvements**
- Compiled GEMM kernels are reused more consistently across matching
MXFP8 and warp-split-K configurations.
- Kernel settings are more precisely distinguished in the cache,
reducing the chance that different configurations share an entry.
- These caching improvements cover SM107 and SM120 MXFP8 kernels and
dense MXFP8 warp-split-K kernels, including configurations that vary by
tiling, output type, and other runtime options.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [48adf63](https://github.com/flashinfer-ai/flashinfer/commit/48adf63fa2a9eab0aaeeeeff3050cd15510ac858)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-10T22:39:03Z
- **提交信息**: chore(moe_ep): refresh CuTe DSL inference snapshot (#10335)

### [ea559e3](https://github.com/flashinfer-ai/flashinfer/commit/ea559e3ee1d7cad5cac629a7dbeed659ccd6afd9)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-10T22:37:14Z
- **提交信息**: feat(moe_ep): enable shared experts in Rubin GenPhase Decode (#10326)

<!-- .github/pull_request_template.md -->

## 📌 Description

Enable shared experts in Rubin GenPhase Decode and add N128 and N256
Decode tactics to autotuning. Fix Gather-B padding and order NVLink
payload reads after the ready flag. Expose uniform 2×1 clusters, FC1
lead 0 and the pusher count as explicit tuning options.

At 1,024 rows per rank with NVFP4, H5120/I2304/E384/top-k6 and balanced
routing, raising the number of pushers from 27 to 43 (scale pushers from
8 to 24) cut CUDA graph forward latency from 147.62 to 125.16 µs on
Rubin EP16 and from 180.09 to 136.74 µs on EP32. These runs used routed
experts only.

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
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_sm107_shared_expert.py
tests/moe_ep/test_sm107_clamped_relu2_genphase.py
tests/moe_ep/test_sm107_tuning.py tests/moe_ep/test_provider_package.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM107 (Rubin)
- CUDA Toolkit: CUDA 13.x
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
  nvidia-cutlass-dsl and nvshmem4py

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
  * Added configurable GenPhase pusher counts for advanced tuning.
* Expanded GenPhase Decode scheduling options, including support for
shared experts and additional cluster configurations.
* Autotuning now considers additional Decode schedules and tuning
settings.
* **Bug Fixes**
* Improved token communication reliability during asynchronous
transfers.
  * Improved handling of zero-token inputs in shared-expert workflows.
  * Improved Gather padding behavior for more reliable data transfers.
* **Documentation**
* Updated tuning guidance with supported schedules, configurations, and
defaults.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [6552de6](https://github.com/flashinfer-ai/flashinfer/commit/6552de6cfd95cc134c16ceab9d2e6bc625ee72a3)

- **作者**: Adrian
- **时间**: 2026-12-10T22:32:20Z
- **提交信息**: test: run MegaMoE BI through the native multi-GPU runner (#10699)

<!-- .github/pull_request_template.md -->

## 📌 Description

MegaMoE batch-invariant (BI) tests currently take a separate path inside
the multi-GPU wrapper: a hard-coded filename list selects numerical
families, and a dedicated command launches torchrun and pytest. That
duplicates discovery and launch logic, expands some file scopes to whole
families, and keeps BI execution outside the native runner's normal
scheduling and reporting.

Use the same native multi-GPU runner as other declared GPU tests:

- Remove `MEGAMOE_BI_TEST_FILES`, family expansion, and the special
wrapper launch command. Discover BI cases from their `gpu_resources`
declarations and honor the requested file scope.
- Declare the existing 2/4/8-rank qualification sizes with the shared
`gpu_cases` helper. The runner owns GPU masks, rank launching, timeouts,
and per-rank artifacts; groups larger than the allocation are reported
as unavailable coverage.
- Activate the existing strict BI checks through a `megamoe_bi` pytest
marker. Preserve architecture-specific deselection, homogeneous
physical-GPU and peer-access validation, and failure on unexpected skips
or missing coverage.
- Record forbidden skips and xfails as failed cases in XML and JSON, so
native reports retain qualification failures rather than relying only on
pytest's exit status.

`qualify_batch_invariant.py` remains available as a standalone
host/single/multi-GPU command and supplies the shared qualification
checks. CI no longer invokes it as a separate command. This change does
not add concurrent GPU-group scheduling or multi-node BI support.

## 🔍 Related Issues

No linked issue.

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

Local validation:

```bash
python -m pytest -q --confcutdir=tests/infra/test_sharding \
  tests/infra/test_sharding/test_marker_migration.py \
  tests/infra/test_sharding/test_test_path_scope.py
```

39 tests passed. These exercise the real pytest selection/reporting
hooks with simulated GPU availability, including architecture filtering,
rank sizing, peer-access rejection, and skip/xfail verdicts in XML and
JSON. Redundant scope coverage was removed during review. Changed-file
pre-commit hooks, guardword checks, shell syntax, and `git diff --check`
passed.

GPU execution remains unvalidated locally. Prior broader infrastructure
checks also reproduced a standalone communication-script import failure
on unchanged main; a Gloo loopback test passed outside the network
sandbox.


- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets:
`tests/infra/test_sharding/test_marker_migration.py
tests/infra/test_sharding/test_test_path_scope.py
tests/moe_ep/test_bf16_megamoe_batch_invariant.py
tests/moe_ep/test_nvfp4_megamoe_batch_invariant.py
tests/moe_ep/test_mxfp4_megamoe_batch_invariant.py
tests/moe_ep/test_mxfp8_megamoe_batch_invariant.py
tests/moe_ep/test_a16_megamoe_batch_invariant.py
tests/moe_ep/test_megamoe_quantized_tiles_batch_invariant.py
tests/moe_ep/test_megamoe_numerical_variants.py
tests/moe_ep/test_blackwell_bi_outer_autoconfig.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: No GPU for the infrastructure regressions. BI
execution needs homogeneous SM100/SM103/SM107 GPUs with local peer
access; validate 2/4 ranks, and 8 where available.
- CUDA Toolkit: Use the existing supported MegaMoE/CuTe-DSL environment
for the selected architecture; CPU regressions do not require CUDA.
- Environment variables: `MEGA_NO_DIST` must be unset for BI multi-GPU
qualification. The native runner supplies rank and GPU-mask settings.
- Optional packages that must be installed for the tests to run rather
than skip: The existing MegaMoE test environment, including PyTorch with
NCCL, native CuTe DSL support and the selected BI backend dependencies.
Lean is needed only for the standalone host suite.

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

Please focus on preservation of strict qualification and per-rank
verdicts when using the native runner. Implementation and CPU tests were
prepared with Codex and reviewed locally.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Multi-GPU batch-invariant tests are discovered across the requested
test scope and run through the native runner using their declared GPU
configurations.
* Expert-parallel cases now cover 2-, 4-, and 8-GPU setups.
Qualification checks hardware support and peer access; selected cases
that skip or lack required access are reported as failures.
* **Documentation**
* Updated the testing guide with qualification steps, supported-hardware
checks, and failure conditions. The standalone qualifier remains
available.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [83d6d61](https://github.com/flashinfer-ai/flashinfer/commit/83d6d61c92b17e045199b71e2eb60b864e7a6252)

- **作者**: Zixin Huang
- **时间**: 2026-12-10T21:56:46Z
- **提交信息**: fix(prims-ts): MoE launch builders refuse strided per-expert output scales (each expert read a neighbour's scale) (#10568)

**Correctness fix.** On B200, `prims_ts_fp4_block_scale_moe` (NVFP4 x
NVFP4, T 32, H 512, I 512, E 64, top_k 8, Renormalize) with
`output1_scale_scalar`, `output1_scale_gate_scalar` or
`output2_scale_scalar` passed as column 0 of an `[E, 2]` table (stride
2, the same values) returns a wrong output on all 32 / 32 rows: max abs
diff 13.1, 9.97 and 7.5e5 against an output absmax of 0.31. Nothing
raises. Each expert reads a neighbour's scale, because the Prim-TS
launch builders hand these tensors to the kernel as raw pointers and the
epilogue reads them as a compact `[num_experts]` vector.
`prims_ts_fp8_per_tensor_scale_moe` (same shapes) is wrong the same way:
32 / 32 rows, max abs diff 14.8, 11.6 and 6.0e4 against an output absmax
of 1.12. This PR adds the three tensors to the builders' existing
contiguity check, so such a call raises `ValueError`.

## Problem

`build_nvfp4_launch_io` and `build_fp8_per_tensor_launch_io` pick
`scale_c` / `scale_gate` from the three per-expert scale tensors and
pass `scale_c.data_ptr()` / `scale_gate.data_ptr()` to the kernel; the
epilogue loads element `e` at offset `e`
(`gmem_c_resources._load_scale_c_global` / `_load_scale_gate_global`).
The builders' contiguity loops list every other tensor they pass as a
pointer (activations, weights, block scales, outputs and routing
metadata), and `_select_gemm1_oa_param` refuses a non-contiguous
`gemm1_alpha` / `gemm1_beta` / `gemm1_clamp_limit`, but the three output
scales were not checked. The docstring ("Same arguments ... as
`trtllm_fp4_block_scale_moe`") gives their shape as
`[local_num_experts]` and no layout requirement, so a strided view is a
legal input today.

## Fix

Add `output1_scale_scalar`, `output1_scale_gate_scalar` and
`output2_scale_scalar` to the contiguity loop of `build_nvfp4_launch_io`
and `build_fp8_per_tensor_launch_io`. With this, every tensor those
builders pass as a pointer is covered by a contiguity check. All three
tensors are required by the support checks, so none of them can be
`None` here, and the library's own preparation helpers build them
contiguous.

The MXFP4 x MXFP8 and MXFP4 x BF16 builders pass the same pointers, but
MX configs never apply per-tensor global scales
(`cfg.uses_global_scales` is off for MX MMA), so the kernel does not
read these tensors there: on B200 the same strided windows give a result
bitwise equal to the compact call in MXFP4 x BF16. Those builders are
left unchanged so that no working input is refused. The BF16 and FP8
block-scale builders do not take these tensors.

## Tests

New test in `tests/cpu/prims_ts/test_moe_tensor_adapter_validation.py`:
`test_launch_io_rejects_strided_expert_scales[nvfp4, fp8_per_tensor] x
[output1_scale_scalar, output1_scale_gate_scalar, output2_scale_scalar]`
builds the FC2 launch IO with compact scales (control, must succeed),
then with each scale as column 0 of a `[2, 2]` table, which must raise
`ValueError`.

| Board | What ran | `main` | This PR |
|---|---|---|---|
| B200 | new test (6 cases) | 6 failed (did not raise) | 6 passed |
| B200 | standalone repro, `prims_ts_fp4_block_scale_moe` NVFP4 x NVFP4
| a repeat of the base call and the packed routed call are bitwise equal
to the base call; each strided scale: 32 / 32 rows wrong | controls
unchanged; each strided scale raises `ValueError` |
| B200 | same repro, `prims_ts_fp8_per_tensor_scale_moe` | repeat
bitwise equal; each strided scale: 32 / 32 rows wrong | repeat bitwise
equal; each strided scale raises `ValueError` |
| B200 | same repro, MXFP4 x BF16 | each strided scale bitwise equal to
the compact call | unchanged (accepted, bitwise equal) |
| B200 | `tests/cpu/prims_ts/`,
`tests/prims_ts/test_moe_fused_finalize.py`,
`tests/prims_ts/test_moe_epilogue_tuning.py`,
`tests/moe/test_unified_moe_prims_ts.py` (incl. the new test) | | 915
passed, 32 skipped |
| B200 | `tests/moe/test_trtllm_gen_routed_fused_moe.py`,
`tests/moe/test_trtllm_gen_fused_moe.py` `-k prims_ts` | | 26 passed |

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* NVFP4 and FP8 operations now validate that output scale values are
contiguous, matching the checks applied to other inputs. Invalid
non-contiguous scales are rejected with a consistent error, while
contiguous scales continue to be accepted.
* **Tests**
* Added coverage for contiguous and non-contiguous output scales across
both supported formats.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude <noreply@anthropic.com>

### [5458ee0](https://github.com/flashinfer-ai/flashinfer/commit/5458ee07e10830d8fd78a21d04269c5a1811ccc1)

- **作者**: wasabitnervous
- **时间**: 2026-12-10T21:56:27Z
- **提交信息**: gemm: keep SM120 fp8 auto off the 128-CTA specialized launch on small GPUs (#10546)

<!-- .github/pull_request_template.md -->

## 📌 Description

On SM120, `gemm_fp8_nt_groupwise(..., backend="auto")` sends the
allowlisted decode shapes to the `"specialized"` backend (#9571). For
one of them, (M, N, K) = (32, 2048, 4096), that is slower than the
cutlass swap-AB kernel (#9464) auto would otherwise pick on a small
SM120 GPU: 1.38-1.40x on a 36-SM RTX 5060 Ti.

The cause is a fixed launch. `combo_entry.cu` sends exactly that shape
to a hard-coded launch in `peer_kernel.cu`: grid (64, 2) = 128 CTAs of
512 threads, `gk<16, 2, 2, 16, 4, 1>` with `__launch_bounds__(512, 1)`.
`cuobjdump -res-usage` reports 128 registers per thread for it (19,456 B
shared memory), so one CTA takes the whole 64K-register file of an SM
and the occupancy is one CTA per SM. The grid runs in one wave on the
188-SM RTX PRO 6000 the allowlist was measured on, and in four waves on
36 SMs.

This PR makes auto admission decline that shape when the device has
fewer SMs than the grid has CTAs (`_SINGLE_WAVE_CTAS = {(32, 2048,
4096): 128}`), recording `device:sm_count_below_128` in
`fallback_reasons`. With `scale_major_mode="K"`, auto then resolves to
cutlass, as it does off the allowlist. Calls omitting `scale_major_mode`
keep their previous specialized route, since the cutlass requirement
rejects an omitted layout and auto would otherwise have no backend left
(follow-up commit 43e67f07c, from review).
- An explicit `backend="specialized"` is not affected: it still runs the
kernel (the module's rule that an explicit backend is never swapped).
- Every other allowlisted shape, including M <= 24 of the same (2048,
4096) class, keeps the specialized route on every GPU.
- SM120 GPUs range from 36 SMs (RTX 5060 Ti) to 188 SMs (RTX PRO 6000).
With the 128 threshold, the route stays on parts with at least 128 SMs
and moves to cutlass on smaller ones. I measured only the 36-SM end; the
188-SM end is the allowlist's own measurement.

The threshold is the one-wave condition from the occupancy above, not a
measured crossover. Between 36 and 128 SMs the grid needs two to four
waves. I have no data point in that range, so the exact crossover may
sit lower than 128.

### Measurements

RTX 5060 Ti 16 GB (SM120, 36 SMs), CUDA 13.3 (JIT,
`FLASHINFER_CUDA_ARCH_LIST=12.0f`), torch 2.13.0+cu130, driver 595.84,
base ebae13b34. `benchmarks/flashinfer_benchmark.py`, routine
`gemm_fp8_nt_groupwise`, `--scale_major_mode K --out_dtype bfloat16
--refcheck --num_iters 100`, CUDA graph, cold L2. CUPTI was not
installed, so timing fell back to CUDA events. Median kernel time in µs,
two independent runs each:

| M | before: auto | before: cutlass | before: auto/cutlass | this PR:
auto | this PR: cutlass | this PR: auto/cutlass |
|---|---|---|---|---|---|---|
| 8 | 21.15 / 21.57 | 22.46 / 22.80 | 0.94 / 0.95 | 21.17 / 21.18 |
22.47 / 22.46 | 0.94 / 0.94 |
| 16 | 22.40 / 22.73 | 22.37 / 22.69 | 1.00 / 1.00 | 22.75 / 22.79 |
22.71 / 22.70 | 1.00 / 1.00 |
| 24 | 23.68 / 23.71 | 22.79 / 22.80 | 1.04 / 1.04 | 23.75 / 23.75 |
22.78 / 22.80 | 1.04 / 1.04 |
| **32** | **31.49 / 31.62** | 22.52 / 22.92 | **1.40 / 1.38** | **22.90
/ 22.95** | 22.89 / 23.01 | **1.00 / 1.00** |

(N, K) = (2048, 4096). "this PR: auto" at M = 32 is cutlass. A dispatch
check on the same GPU shows auto at M = 16 and 24 still `specialized`,
and at M = 32 `stock` with reason `device:sm_count_below_128`.

For context, the same before-sweep over the other allowlisted classes on
36 SMs found no other row more than 5 % slower than cutlass in both
runs. The specialized route is 0.30-0.84x of cutlass on (1024, 2048),
0.44-0.81x on (2048, 512) and 0.96-1.01x on (9216, 2048) / (12288,
2048). A blanket SM-count gate would give those up, so this PR gates
only the fixed-grid launch. The (64, 2048) class could not be timed with
this routine (see Reviewer Notes).

## 🔍 Related Issues

Follow-up to #9571 (specialized SM120 backend; allowlist measured on RTX
PRO 6000) and #9464 (cutlass swap-AB small-M tiles for SM120).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

(Run as `pre-commit run --files` on the three changed files, not
`--all-files`: all hooks pass. `ruff-format` reformatted the new test
once.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/cpu/gemm/test_specialized_fp8_blockwise_sm120_gate.py
tests/gemm/test_specialized_fp8_blockwise_sm120.py`

- `tests/cpu/gemm/test_specialized_fp8_blockwise_sm120_gate.py`: added
`test_auto_declines_single_wave_launch_on_small_gpus` (SM counts 36 /
127 / 128 / 188 with `scale_major_mode="K"`: auto is declined below 128
with the recorded reason; explicit `"specialized"` is always admitted);
`test_sm_count_guard_is_exact_shape_only`, verifying M = 16 and 24 of
the class and (1024, 2048) at M = 32 stay admitted at 36 SMs; and
`test_single_wave_guard_keeps_calls_without_layout`, verifying calls
without a layout stay admitted at 36 SMs. 15 passed; the new cases fail
without the change in `specialized_fp8_blockwise_sm120.py`.
- `tests/gemm/test_specialized_fp8_blockwise_sm120.py`: updated
`test_auto_routes_to_specialized_on_allowlist` to expect the stock path
for fixed-grid shapes the GPU cannot run in one wave, avoiding failures
on the (32, 2048, 4096) cases on SM120 parts with fewer than 128 SMs.
Added `test_auto_without_scale_major_mode_is_served`, which calls the
public API without a layout (M = 16, 32) with the SM count pinned to 36,
so it runs the guard on any GPU, and verifies the specialized kernel
serves the call. On the RTX 5060 Ti: 204 passed; the new M = 32 case
fails on the first commit alone.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM120 for the GPU test. The new branch runs on parts
with fewer than 128 SMs; on a larger SM120 part the test takes the
unchanged path. The CPU tests need no GPU.
- CUDA Toolkit: 12.9+ (the specialized module's own floor)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## 🔬 Experimental Track

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #

## Reviewer Notes

- Not run: anything on an SM120 part with more than 36 SMs. In
particular, the RTX PRO 6000 numbers behind the allowlist are not
re-measured here, and that path is unchanged by construction (188 >=
128). Windows and other toolkits were not run either.
- The threshold comes from occupancy (1 CTA/SM x 128 CTAs), not from a
measured crossover. If someone has a 48-110-SM SM120 card, a measurement
there would show whether the cutoff can be lower.
- The occupancy figure is from this build (CUDA 13.3, `sm_120f`). A
different toolkit could allocate fewer registers. The kernel's
`__launch_bounds__(512, 1)` allows up to 128, so 1 CTA/SM is the case
the launch was written for. Querying
`cudaOccupancyMaxActiveBlocksPerMultiprocessor` from the module would
avoid the constant, at the cost of a C++ entry point; I kept the change
in the Python admission path.
- Separate harness issue, not fixed here: the benchmark routine sizes
the B scales as `(n // 128, k // 128)`, so it fails with "integer modulo
by zero" for the allowlisted N = 64 class before any kernel runs. That
is why the N = 64 rows are not in the sweep.

This change and its description were prepared with Claude Code (Claude
Opus 5.5, an AI coding agent), which also ran the benchmarks and tests
above on my machine. I reviewed the diff and results, and a second model
(Gemini 4 Neon, medium) cross-checked the follow-up fix (43e67f07c) in
an independent read-only review.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Automatic backend selection now avoids the specialized kernel for the
fixed large matrix shape when `scale_major_mode="K"` and the GPU has
fewer than 128 SMs, allowing the stock backend to handle it. Explicit
specialized selection remains unchanged, and calls that omit the scale
layout remain eligible.
* **Tests**
* Added coverage for backend selection across GPU sizes, scale-layout
settings, and supported matrix shapes.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: sunboaooo-blip <271910437+sunboaooo-blip@users.noreply.github.com>

### [360e936](https://github.com/flashinfer-ai/flashinfer/commit/360e93663b4bdc863e0f0c4a41807dde87c930cd)

- **作者**: git-hub-robot
- **时间**: 2026-12-10T21:56:08Z
- **提交信息**: Synchronization Fix in blockwise_gemm_blackwell.py (#9860)

## 📌 Description

Fixes 2 bugs:
- Adds fence in the scaling and epilogue loop. Previously, the async
copy did not have a fence to ensure it finished before using the data.
- Removes duplicate copies in the scale-loader warp.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests
The original script failed the memory test on SentryWard because of
missing fences (error with unordered accesses).
The new script passes both the sync test and the memory test. Duplicate
copies of the same value are harmless but they cause the race check to
fail on SentryWard, so I removed the duplicate copies too.

Note: Sentryward can't handle tcgen05 instruction with extra settings
currently, so I modified 4 lines in the PTX to something it can handle
(for all tests that I ran). For example, changed
`tcgen05.mma.cta_group::1.kind::f8f6f4.collector::a::discard [%r43],
%rd17, %rd16, %r48, {%r153, %r154, %r155, %r156}, %p36;` to
`tcgen05.mma.cta_group::1.kind::f8f6f4 [%r43], %rd17, %rd16, %r48,
%p36;`

## Reviewer Notes



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved synchronization when reading accumulator data during GEMM
calculations and output generation, helping ensure computed results are
handled reliably.
* Scale-factor transfers are now issued by a single lane, avoiding
redundant copy requests while preserving existing scale-factor behavior.
These updates improve the reliability of blockwise GEMM calculations
without changing their user-facing behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [ddd25de](https://github.com/flashinfer-ai/flashinfer/commit/ddd25de5efcacda159812f548fc76a440647b2fd)

- **作者**: akhilg-nv
- **时间**: 2026-12-10T21:55:48Z
- **提交信息**: feat(gemm): SM107 persistent split-K BF16 GEMM for mm_bf16(backend="cute-dsl") at M > 32 (#9684)

[by Claude Code]


## 📌 Description

`mm_bf16(backend="cute-dsl")` serves only M ≤ 32; since #8230 there is
no cuBLASLt fallback behind it for larger M. On SM107 (Rubin) this PR
serves M > 32 with the Blackwell persistent dense GEMM
(`PersistentDenseGemmKernel`, which `bmm_fp8` uses on SM100/SM103),
retargeted to sm_107 as in TensorRT-LLM's Rubin BF16 GEMM, plus direct
split-K. `bmm_fp8`'s SM107 kernel (`SM107PersistentDenseGemmKernel`) is
not reused: it accepts only FP8 operands, and its own kernel body has no
split-K path.

Main parts:

1. **Direct split-K in `PersistentDenseGemmKernel`** (ported from
TensorRT-LLM's `blackwell/dense_gemm_persistent.py`). With
`split_k_slices > 1` the scheduler's L dimension is expanded by the
split factor, each work tile runs a balanced K-tile range, and the
epilogue reduce-adds its partial into C with a TMA reduction store; the
caller zeroes C first. `a_scale_tensor`/`b_scale_tensor` may both be
`None` (no epilogue multiply) for BF16. Split-K requires the identity
`epilogue_op` and an F16/BF16/F32 output. With `split_k_slices = 1` and
scales passed the kernel is unchanged for `bmm_fp8`.
2. **SM107 runner for `mm_bf16(backend="cute-dsl")` at M > 32.**
Tactics: normal or swap-AB orientation, six MMA tile / cluster
configurations (1-CTA and 2-CTA), split-K 1/2/4/8.
- It joins **only explicit `"cute-dsl"`** calls, so the `auto` sweep
keeps its current tactic count.
- Untuned calls use a shape-based default (swap-AB; a 128×64 tile up to
64 tokens, 128×128 up to 128, 2-CTA 256×128 above; the largest split-K
up to 2 whose CTAs fit one wave with K ≥ 768 per slice).
- Unsupported inputs raise up front instead of failing at launch: other
architectures, `bias`, `pdl=True` (the kernel has no PDL launch), N or K
not a multiple of 8, `out` overlapping an input.
- Reproducibility: with split-K 1 or 2 a call returns the same bits
every run (the output is zeroed, the first reduce-add onto zero is
exact, and the second is commutative). With 4 or 8 slices, the order in
which the partials arrive changes the rounding. On VR200, 50 runs each
gave 1 distinct result for split-K 1 and 2, and 50 distinct results for
split-K 4 and 8 (up to about half of the output elements differ). So the
untuned default stops at split-K 2, and only autotuning picks 4 or 8.
3. **Review follow-ups** (last two commits): guards on the split-K
epilogue, output type and output overlap; the split-K cap on the untuned
default; a test for each.

### Kernel microbenchmarks (VR200, speedup over cuBLAS `torch.mm`,
higher is better)

`y = x @ W.T`, BF16, x is M×K, W is N×K.

| N | K | M | untuned | autotuned |
|---:|---:|---:|---:|---:|
| 6144 | 16384 | 96 | 0.97x | 1.14x |
| 6144 | 16384 | 128 | 0.96x | 1.15x |
| 6144 | 16384 | 168 | 1.29x | 1.29x |
| 6144 | 16384 | 192 | 1.26x | 1.32x |
| 6144 | 16384 | 256 | 1.34x | 1.36x |
| 6144 | 16384 | 384 | 1.06x | 1.02x |
| 6016 | 7168 | 128 | 0.89x | 1.03x |
| 6016 | 7168 | 256 | 1.15x | 1.15x |
| 6016 | 7168 | 280 | 0.97x | 0.97x |
| 6144 | 4096 | 144 | 0.87x | 0.84x |
| 6144 | 4096 | 256 | 0.91x | 0.92x |
| 2624 | 6144 | 36 | 0.80x | 1.04x |
| 2624 | 6144 | 144 | 0.76x | 0.92x |
| 2048 | 6144 | 36 | 0.78x | 1.05x |
| 2048 | 6144 | 64 | 0.78x | 1.03x |
| 1024 | 6144 | 36 | 0.88x | 1.37x |
| 1024 | 6144 | 64 | 0.87x | 1.34x |

- *untuned*: autotuner cache empty, so the shape-based default tactic
runs (split-K at most 2, reproducible). Where the autotuned column is
clearly higher, the tuned tactic uses split-K 4 or 8, which the untuned
default no longer picks.
- *autotuned*: `autotune(True)` at that M, then timed.
- Timing noise: the same tactic timed in two processes in this run
differed by up to 12% (N=2048, split-K 8: 6.5 µs through `mm_bf16`, 5.8
µs calling the kernel directly). Differences of that size are noise.
- cuBLAS stays faster on some shapes (N=6144 K=4096, N=2624 M=144);
`backend="cute-dsl"` is opt-in, and `auto` is unchanged.
- Relative error vs an FP32 reference: at most 2.5e-3 untuned (split-K
2) and 4.1e-3 autotuned (split-K 8), against 1.7e-3 for cuBLAS; the
bounds are derived in the test module docstring.

## 🔍 Related Issues

- Follows the direction in #3482 (explicit `cute-dsl` only, not part of
`auto`, sensible untuned default) and builds on #8230.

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

Suggested CI test targets: `tests/gemm/test_mm_bf16.py
tests/gemm/test_mm_bf16_sm107_persistent.py tests/gemm/test_bmm_fp8.py`

New `tests/gemm/test_mm_bf16_sm107_persistent.py` (SM107 only), all
against an FP32 reference with tolerances derived in the module
docstring:
- fixed tactics covering both orientations, 1-CTA/2-CTA, split-K
including an uneven K partition, with a NaN-filled output (catches a
missing zero fill);
- CUDA-graph replay of split-K (catches the zero fill not being captured
with the GEMM);
- untuned `mm_bf16(backend="cute-dsl")` over shapes that exercise each
branch of the default tactic;
- autotuning, including reuse of the tuned tactic for another M in the
same bucket;
- each unsupported input (bias, PDL, N or K not a multiple of 8, `out`
overlapping an input) raises with a clear message;
- split-K rejects output types the TMA reduce-add store cannot write;
- split-K rejects a non-identity `epilogue_op` at compile time (`x + x`
stays BF16, so only the guard stops it), while the identity epilogue
with split-K and `x + x` without split-K compile;
- untuned calls return the same bits over 20 runs on two shapes where 4
or more K slices fit in one wave.

`test_mm_bf16_cute_dsl_low_m_only` now checks that `auto` never lists
the SM107 runner, and that explicit `cute-dsl` at M > 32 works on SM107
and raises elsewhere.

Validated on VR200 (SM107), after rebasing on main:
`test_mm_bf16_sm107_persistent.py` 27 passed; `test_mm_bf16.py -k
"cute_dsl or pdl_matrix"` 8 passed. Mutations checked to fail the tests:
adding the runner to `auto`, accepting `bias`, skipping the split-K zero
fill, accepting an overlapping `out`, accepting an FP8 output under
split-K, removing the split-K epilogue guard, and raising the untuned
split-K cap back to 8.

## Reviewer Notes

- The untuned default tactic is a heuristic fitted to the autotuned
winners on the shapes above, so its numbers there are in-sample. It
trades speed for reproducibility: untuned calls are slower than cuBLAS
on 12 of the 17 shapes, and autotuning remains the way to get the best
tactic per shape.
- This PR was written with AI assistance (Claude Code); I reviewed and
validated it on hardware.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added persistent BF16 matrix multiplication for supported SM107 GPUs,
including autotuning and split-K execution.
* Larger-M BF16 inputs are supported through the explicit `cute-dsl`
backend when configuration requirements are met; automatic runner
selection remains limited to low-M cases.
* Added split-K support to persistent FP8 matrix multiplication. Scale
tensors are optional.
* **Bug Fixes**
* Improved validation for unsupported SM107 BF16 configurations,
including bias, PDL, and dimension requirements.
* FP8 split-K requires a supported configuration and identity epilogue.
Zero the output tensor before launching split-K.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [53fc09b](https://github.com/flashinfer-ai/flashinfer/commit/53fc09b9fe6879af0aa97c33f8fd120a13acd0c7)

- **作者**: doubl3surprise
- **时间**: 2026-12-10T21:55:28Z
- **提交信息**: fix(gemm): add TMEM load waits and lane-0 SFB copy guard in blockwise_gemm_rubin (#10270)

## 📌 Description

Applies the same TMEM synchronization and SFB copy fixes from #9860
(`blockwise_gemm_blackwell.py`) to the SM107 Rubin kernel
(`flashinfer/gemm/kernels/blockwise_gemm_rubin.py`):

1. **Wait for async TMEM loads before reading `tTR_rAcc`**: Inserts
`cute.arch.fence_view_async_tmem_load()` (`tcgen05.wait::ld`)
immediately after both `cute.copy(tiled_copy_t2r, tTR_tAcc_mn,
tTR_rAcc)` sites (accumulator scale-update loop and epilogue
C-conversion loop) so register reads cannot race with asynchronous
`tcgen05.ld` transfers from Tensor Memory.
2. **Guard SFB G2S copy with `if lane_idx == 0:`**: Because `tensor_sfb`
broadcasts with stride `0` across `scale_granularity_n`, invoking
`cute.copy(tiled_copy_sfb, tBgSFB_k, tBsSFB_pipe, pred=tBpSFB)`
unconditionally across all 32 warp lanes issued redundant duplicate
copies to the same shared-memory locations. Restricting it to `lane_idx
== 0` eliminates the duplicate copies while matching
`blockwise_gemm_blackwell.py`.

## 🔍 Related Issues

Fixes #10250
Follow-up to #9860

## 🚀 Pull Request Checklist

- [x] Diff reviewed line-by-line against #9860
(`blockwise_gemm_blackwell.py`).
- [x] Python AST / syntax check verified locally.
- [ ] SM107 hardware tests (no local SM107 GPU available; requesting
targeted CI below).

## 🧪 Tests

- Verified Python syntax/AST locally and diffed all three hunks directly
against `flashinfer/gemm/kernels/blockwise_gemm_blackwell.py`.
- Note: SM107 hardware is not available locally; please run targeted CI
on SM107.

  Suggested CI test targets: `tests/gemm/test_fp8_blockscale_gemm.py`

## Reviewer Notes

- AI assistance was used to audit the SM107 Rubin kernel against #9860,
prepare the patch, and draft this PR description; all changes were
reviewed before submission.
- While auditing sibling kernels in `flashinfer/gemm/kernels/`,
`grouped_gemm_masked_rubin.py:1768` also has a
`cute.copy(tiled_copy_t2r, tTR_tAcc_mn, tTR_rAcc)` without a following
`fence_view_async_tmem_load()` — left out of this PR to keep scope
strictly tied to #10250, happy to follow up if desired.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved coordination when loading scale data and synchronizing
accumulator transfers, helping ensure reliable GEMM results.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [f54a200](https://github.com/flashinfer-ai/flashinfer/commit/f54a20079fe8cd59f83a11d1f19838139330a692)

- **作者**: Andreas
- **时间**: 2026-12-10T21:55:08Z
- **提交信息**: Add a two-wave Stream-K schedule to the SM120 FP8 groupwise GEMM's 64-wide swap-AB tile (#10174)

<!-- .github/pull_request_template.md -->

## 📌 Description

On SM120/SM121 with per-token scales (`scale_granularity_mnk = (1, 128,
128)`), `gemm_fp8_nt_groupwise(backend="cutlass")` picks a tile as #9464
left it: swap-AB 128x32 up to `m = 32`, swap-AB 128x64 up to `m = 192`
where it needs no more waves than the 128x128 tile, and 128x128
otherwise. This PR keeps those tiles and cutoffs. It changes how one
case launches. When the 64-wide grid is one full wave plus a partial one
(`sm < tiles <= 2 * sm`), the whole grid goes through
`cutlass::gemm::StreamKScheduler`, so the SMs that the partial wave
would leave idle share the K loop instead of waiting.

| `m` | Tile | Change |
|---|---|---|
| ≤ 32 | swap-AB 128x32x128 | none |
| 33–192, if no more waves than 128x128 | swap-AB 128x64x128 | a
two-wave grid goes through the Stream-K scheduler |
| otherwise | 128x128x128 | the epilogue no longer reads C |

**The schedule.** No split factor and no decomposition mode is forced,
so CUTLASS's own heuristic decides per grid. It splits K only when a
tile has more than 8 K-iterations and the last wave is under half full;
otherwise the same kernel runs the grid data-parallel. The rule is
limited to the 64-wide tile because at 32 it lost to data-parallel in 10
of its 20 firing cells (Qwen `n=34816 k=5120`, `m=1..32`, +1.8% to +4.6%
each).

**Workspace.** The reduction needs `tiles * (128 * 64 * 4 + 256) +
65536` bytes. The launcher checks that before launching. If the launch
still reports a shortfall (`cudaErrorInsufficientDriver`, returned only
to a launch that asked for the scheduler) or CUTLASS declines the shape
(`cudaErrorNotSupported`), the same tile runs without the scheduler.
FlashInfer's 40 MiB workspace covers every grid the rule can reach,
since it caps a firing grid at `2 * SMs` tiles. Every other path returns
`cudaErrorInvalidValue` for a short workspace, as before.

**Where it pays.** On a 36-SM RTX 5060 Ti, the two-wave grid is common
at `m = 33–64`. There, @sunboaooo-blip measured the rule at 1.28–1.31x
on the down projections and 1.07–1.16x on two more shapes, and found the
gain gone with the scheduler switched off
([comment](https://github.com/flashinfer-ai/flashinfer/pull/10174#issuecomment-7313997580)).
On a 188-SM RTX PRO 6000 the rule fires at 12 of the 420 points below,
and the PR is a small gain over main.

**Earlier revisions of this description overstated the gain.** They
reported −4.6% to −7.1% per shape against main. Those arms were timed in
different sessions: main's rows on 11-28 at a median SM clock of 1,335
MHz, the PR's on 11-30 at 1,710 MHz, so most of that gap was the clock.
Every number below comes from one session that times all arms in each
pass. Those revisions also carried a 96-wide swap-AB tile. It read 4
differing calls in 10,000 at `m=512 n=6656 k=19968` (K-major) with no
root cause found, so it was dropped.

### Results on an RTX PRO 6000 (188 SMs)

**Setup**
- **Card and software:** RTX PRO 6000 Blackwell Workstation Edition, 300
W power limit, unlocked clocks, torch 2.14.1+cu130. The FlashInfer arms
are each tree's three kernel files built by FlashInfer 0.7.4's JIT,
whose CUTLASS submodule is main's commit.
- **Arms:** `main` is the PR's base, `25fab9d9`. `CUTLASS` is SGLang's
`fp8_blockwise_scaled_mm`.
- **Shapes:** the FP8 linear layers of Muse-Glimmer-30B-FP8-block and
Qwen3.8-27B-FP8, 10 shapes, each at 42 token counts from 1 to 4096,
MN-major scales.
- **Timing:** each point is timed in a CUDA graph (at least 10 calls per
graph, 60 ms), and the median is kept. There are 8 passes, and every
pass runs every arm in a shuffled order.
- **Gates:** mean SM clock 1,592 MHz for this PR and 1,596 MHz for main.
Minimum cosine against an FP32 reference 0.99964.
- **Data:** all 420 points with every arm's time are in the attached
`points.csv`.

**GEMM time per shape, µs.** Each cell adds up the shape's time over the
42 token counts, with each per-call time multiplied by the shape's calls
per forward; it is the mean of the 8 passes.

| Model | n | k | calls/fwd | main | this PR | Δ vs main | CUTLASS | Δ
vs CUTLASS |
|---|---|---|---|---|---|---|---|---|
| Muse | 256 | 6656 | 104 | 124,564 | 123,201 | −1.1% | 85,510 | +44.1%
|
| Muse | 4096 | 6656 | 104 | 336,015 | 333,866 | −0.6% | 332,179 | +0.5%
|
| Muse | 6656 | 4096 | 52 | 162,041 | 160,918 | −0.7% | 164,747 | −2.3%
|
| Muse | 6656 | 19968 | 52 | 778,487 | 776,113 | −0.3% | 790,253 | −1.8%
|
| Muse | 39936 | 6656 | 52 | 1,521,514 | 1,515,340 | −0.4% | 1,575,526 |
−3.8% |
| Qwen | 5120 | 6144 | 64 | 232,419 | 231,165 | −0.5% | 231,783 | −0.3%
|
| Qwen | 5120 | 17408 | 64 | 642,296 | 639,507 | −0.4% | 639,438 | +0.0%
|
| Qwen | 14336 | 5120 | 16 | 130,501 | 129,428 | −0.8% | 134,888 | −4.0%
|
| Qwen | 16384 | 5120 | 48 | 445,361 | 442,303 | −0.7% | 457,026 | −3.2%
|
| Qwen | 34816 | 5120 | 64 | 1,279,749 | 1,272,682 | −0.6% | 1,325,998 |
−4.0% |

Per forward, summed over all shapes and token counts: −0.40% ± 0.16
(Muse) and −0.55% ± 0.11 (Qwen) against main (95% interval over passes).
Over the decode range, `m` 1–256: −0.27% and −0.39%. Among the 420
points, none is more than 2% slower than main in every pass; the worst
single point is +1.8%. The `n = 256` shape is where CUTLASS leads. This
dispatch never splits K there; the prototype's split-K dispatcher, which
is not part of this PR, is faster than both at 63,716 µs.

**Where the scheduler fires.** The 12 two-wave points, µs per call:

| n | k | m | main | this PR | Δ | what CUTLASS's heuristic does |
|---|---|---|---|---|---|---|
| 14336 | 5120 | 144–192 | 118.4–124.6 | 113.2–117.0 | −4.7% to −5.6% |
data-parallel inside the scheduler |
| 34816 | 5120 | 40–64 | 134.3–139.1 | 135.7–139.1 | −0.1% to +1.1% |
splits K |
| 39936 | 6656 | 40–64 | 188.9–199.5 | 189.2–199.3 | 0.0% to +0.2% |
data-parallel inside the scheduler |

The rest of the gain is in the 128x128 kernel, which no longer reads C
and gets the device's SM count: a median of −0.71% over its 204 points
(−2.4% to +0.9%), with the same tile on both sides.

**Determinism.** The output is compared bit for bit with the first call.
- 380 points over 19 token counts × 10 shapes × both scale layouts,
10,000 calls each.
- 50,000 calls each at the three points where the scheduler splits K,
and at `m=512 n=6656 k=19968`, which now runs the 128x128 tile.
- 0 differing calls over 4,120,000 calls, on every path: the 32- and
64-wide tiles, the 64-wide tile on the scheduler (split and not), and
128x128. Main, run as a control, also read 0.

**Dispatch.** Under nsys, 2,520 of 2,520 launches ran the tile and
scheduler the rules above name (420 points, both layouts, three
dispatches).

**Accuracy.** GSM8K, 1319 questions, 5-shot, temperature 0, SGLang
server, paired against main:

| Model | main | this PR | Δ | gained / lost | McNemar p |
|---|---|---|---|---|---|
| Muse-Glimmer-30B-FP8-block | 92.19 | 92.49 | +0.30 | 15 / 11 | 0.56 |
| Qwen3.8-27B-FP8 | 94.92 | 94.69 | −0.23 | 13 / 16 | 0.71 |

**End to end.** SGLang, against main, as a geometric mean over batch
sizes or concurrencies. There were two rounds, the second in reverse arm
order. "Noise" is how far the same arm moved between rounds.

| Metric | Muse | Qwen | Noise (Muse / Qwen) |
|---|---|---|---|
| `one_batch_server` latency (batch 1–256, 512 in / 256 out) | +0.01% |
−0.09% | 0.46% / 0.19% |
| serving output tokens/s (concurrency 1–256, 1024 in / 256 out) |
+0.12% | +0.27% | 0.69% / 0.16% |
| serving mean ITL | −0.12% | −0.26% | 0.68% / 0.16% |

On this card the change is within noise end to end. The case for it is
the GEMM gain on small parts.

AI assistance: Claude (Anthropic, through Claude Code) was used for this
revision: the split, the benchmark, its analysis and this description.
Earlier revisions used the open-weight models Inkling-2-Mini and
Qwen3.8-Flash-Next-FP4-Local. I have reviewed every line and can walk
through it.

## 🔍 Related Issues

- #8702: the 128x128 tile is 1.4–1.9x slower than a swap-AB kernel at
small `m`.
- #9464 (merged): the 32- and 64-wide swap-AB tiles and the wave gate
this PR keeps.
- `AbdullahMadoun/flashinfer` @ `perf/sm120-swap-ab-groupwise-gemm`
(`20017a8e`): the prototype this PR's swap-AB Stream-K machinery comes
from. Its author is a co-author of the commit. Its split-K dispatcher is
not part of this PR.

Duplicate search, re-run 2026-12-02: no open PR adds a scheduler to the
groupwise CUTLASS path. #9571 (merged) adds the separate `specialized`
backend to the same function and leaves `backend="cutlass"` alone. #9642
(merged) touched the test file; the rebase went through without
conflicts.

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
Reason: not needed, the change is confined to the SM120 groupwise GEMM
and its test file.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/gemm/test_groupwise_scaled_gemm_fp8.py`

`test_fp8_groupwise_gemm_sm120_swap_ab_two_wave` runs these rows in both
scale layouts. Each is checked against the dequantized einsum reference
at the file's `atol = rtol = 1e-2` and repeated 1000 times, every result
bit-for-bit equal to the first:

| `m` | `n` | `k` | tile | waves | what it covers |
|---|---|---|---|---|---|
| 64 | 28672 | 2048 | 64 | 2 | the scheduler splitting K on a 170–188 SM
part: 224 CTAs, 16 K-iterations |
| 64 | 6144 | 5120 | 64 | 2 | the same on a 36-SM part: 48 CTAs, 40
K-iterations; skips on 170–188 SMs |
| 512 | 6656 | 19968 | 128 | 2 | 128x128 at the cell where the dropped
96-wide tile differed |
| 1056 | 8192 | 256 | 128 | 4 | 128x128 above the widest cutoff |

Each row re-derives its own grid from the device's SM count and skips
where that device cannot form the wave count it names. The rows sit at a
`k` above 8 K-iterations, because CUTLASS runs a grid with 8 or fewer
data-parallel even inside the scheduler, and such a row would never
reach the reduction.

RTX PRO 6000 (188 SMs), this head:

```
pytest tests/gemm/test_groupwise_scaled_gemm_fp8.py -k sm120
86 passed, 2 skipped, 4106 deselected in 269 s
```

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

- **Since the last revision:**
  - the 96-wide tile and its long-k exclusion are removed;
- the 64-wide cutoff is back at main's 192 (the 128 only made sense with
the 96-wide tile above it; without it, `m = 129–192` would fall to
128x128 at up to +84%);
- the unused `splits` and `force_stream_k` parameters of the swap-AB
kernel and the unused `UseStreamK` of the 128x128 kernel are removed.
- **Template arguments:** the swap-AB kernel is `<ScaleGranularityM,
ScaleGranularityN, ScaleGranularityK, ScaleMajorK, TileN, UseStreamK,
DTypeIn, DTypeOut>`, and the 128x128 kernel is `<ScaleGranularityM,
ScaleGranularityN, ScaleGranularityK, ScaleMajorK, DTypeIn, DTypeOut>`.
The launcher declares both without including the header, as before, so
an arity mismatch is a link error.
- **Names:** the kernels take the prototype's names.
`CutlassGroupwiseScaledGEMMSM120` is the 128x128 kernel,
`CutlassGroupwiseScaledGEMMSM120LowLatency` is the swap-AB one, and the
tile choice moves from the header to the launcher's
`SelectAndLaunchSM120Groupwise`. Nothing else calls these names.
- **Instantiations:** each of the module's 8 renderings instantiates the
128x128 kernel at both scale granularities, the 32- and 64-wide kernels,
and the 64-wide kernel on the scheduler. Against main, the extra build
cost is one Stream-K kernel per rendering.
- **Not done here:**
  - weighting the wave gate, as sunboaooo-blip suggested;
- a test hook asserting the selected tile, as CodeRabbit suggested (the
dispatch was checked under nsys above).
  
  Both are follow-ups.

Co-authored-by: Abdullah Madoun <159003096+AbdullahMadoun@users.noreply.github.com>

### [292604f](https://github.com/flashinfer-ai/flashinfer/commit/292604fe6787be84eaf4c5e3db40aa3c40f45980)

- **作者**: Juyeong Park
- **时间**: 2026-12-10T21:54:42Z
- **提交信息**: feat(gemm): fuse bias, tanh-GELU, and NVFP4 output quantization on SM12x (#10125)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add `flashinfer.mm_fp4_gelu_quantize` for dense NVFP4 vision MLPs on
SM120 and SM121. The CUTLASS epilogue fuses BF16 column bias, tanh-GELU,
and NVFP4 output quantization. The next `mm_fp4` consumes the packed
result and 128×4 scales directly, avoiding a BF16 FC1 intermediate.

### Performance

RTX PRO 6000 Blackwell Server Edition (SM120, 188 SMs), driver
595.71.05, CUDA 13.2, PyTorch 2.14.1+cu130, and CUPTI 13.2. Both runs
use N=4352, K=1152, and three shuffled passes of 100 cold-L2 CUDA Graph
samples per path. Build, autotuning, and Inductor compilation finish
before timing.

Cells show p50 / p95 in µs. The fixed split matches the fused kernel’s
unswapped 128×128×128 data-parallel tile. The best split is selected by
p50 from `auto`, `cutlass`, `b12x`, `cute-dsl`, and `cudnn`. Split bias
and GELU share one Inductor kernel. The FC1 + FC2 comparisons use the
same FC2.

#### Large-M latency

Measured at `64432f36` (base `4f3c43cf9`). Fused p50 was 20.6–61.7%
lower for FC1 and 13.5–49.5% lower for FC1 + FC2 against the best split.

| M | Fixed split FC1 (µs) | Best split FC1 (µs) | Fused FC1 (µs) | Best
split FC1 + FC2 (µs) | Fused FC1 + FC2 (µs) |
|---:|---:|---:|---:|---:|---:|
| 1984 | 36.73 / 37.06 | 35.58 / 36.16 (b12x) | 28.26 / 28.54 | 55.87 /
56.74 (auto) | 48.32 / 48.64 |
| 11904 | 272.21 / 279.33 | 252.83 / 255.49 (auto) | 133.66 / 134.21 |
352.19 / 354.40 (auto) | 229.09 / 233.48 |
| 31744 | 914.43 / 921.12 | 881.34 / 884.89 (b12x) | 337.28 / 338.21 |
1107.05 / 1110.89 (auto) | 559.01 / 560.32 |

[Large-M CUPTI samples
(12,600)](https://github.com/user-attachments/files/35570999/nvfp4-gelu-cupti.json)

#### Small-M latency

Measured at `56abdc9ba` on an idle GPU. Fused FC1 p50 was 4.5–21.9%
lower than the fixed split. The best autotuned split had lower p50 at
all five shapes. Fused latency was 3.2–51.3% higher for FC1 and
6.6–30.8% higher for FC1 + FC2.

| M | Fixed split FC1 (µs) | Best split FC1 (µs) | Fused FC1 (µs) | Best
split FC1 + FC2 (µs) | Fused FC1 + FC2 (µs) |
|---:|---:|---:|---:|---:|---:|
| 1 | 11.97 / 12.29 | 7.55 / 8.13 (cute-dsl) | 11.42 / 11.78 | 15.87 /
17.06 (cute-dsl) | 20.77 / 21.22 |
| 32 | 11.55 / 11.78 | 7.97 / 8.32 (cute-dsl) | 10.72 / 11.04 | 16.54 /
16.96 (cute-dsl) | 19.84 / 20.10 |
| 64 | 11.52 / 11.81 | 8.53 / 8.83 (auto) | 10.46 / 10.75 | 17.12 /
17.57 (b12x) | 19.50 / 19.87 |
| 127 | 12.03 / 12.26 | 9.25 / 9.60 (auto) | 10.50 / 10.75 | 17.63 /
18.05 (auto) | 19.59 / 19.90 |
| 128 | 12.00 / 12.26 | 9.09 / 9.44 (b12x) | 9.38 / 9.70 | 17.50 / 17.95
(auto) | 18.66 / 19.04 |

Raw CUPTI samples for the small-M table (21,000 measurements).

#### Reproduce

```bash
python benchmarks/bench_mm_fp4_gelu_quantize.py --m 1984 11904 31744 --output-json nvfp4-gelu-cupti.json
python benchmarks/bench_mm_fp4_gelu_quantize.py --m 1 32 64 127 128 --output-json nvfp4-gelu-small-m-cupti.json
```

## 🔍 Related Issues

Related to #2972.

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
reviewers may adjust): `tests/gemm/test_mm_fp4_gelu_quantize.py
tests/trace/test_template_init.py
tests/trace/test_fi_trace_template_consistency.py
tests/cpu/trace_apply/test_setup.py
tests/cpu/gemm/test_sm120_fp4_stream_k_flag.py`

### Validation

- On SM120, all 13 fused-op tests and 3 existing CUTLASS GPU Stream-K
tests passed. The fused-op cases cover FC2, scale tails, CUDA Graph
replay, and four invalid inputs. All 5 related CPU Stream-K tests
passed.
- CPU trace and Trace Apply checks had 2,028 passes and 263 skips.
- CUDA 13.2 cross-compilation produced `sm_121a`. The docstring records
SM121’s compile-only validation.
- Compute Sanitizer reported zero errors in the earlier 7-test GPU run.
At M=31744, the scale-padding cleanup changed FC1 p50 from 338.56 to
338.72 µs across 600 samples per version. Values and scales matched
bitwise.
- All 112 latency rows reproduced from the raw JSON. Changed-file
pre-commit checks passed.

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

- CUTLASS hardware fast tanh and FP32 staging can change codes relative
to a BF16-staged PyTorch path. Correctness tests use FP32 references for
dequantized FC1 and FC2.
- A partial 128-row tile launches a scale-padding clear. The fixed
benchmark resolves its tactic from the compiled CUTLASS configuration
table.
- When feeding FC2, use `alpha=(output_global_scale *
fc2_weight_global_scale).reciprocal()` for per-tensor NVFP4 weights.
- AI-assisted implementation, review, and validation.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

## Summary

* **New Features**
* Added FP4 matrix multiplication with bias and GELU on supported SM120
and SM121 GPUs, returning quantized FP4 output and scale data.
* Made the operation available through the main FlashInfer and GEMM
interfaces.
* **Documentation**
  * Added API documentation and a trace example for the operation.
* **Benchmarks**
* Added configurable comparisons of fused and split FP4 GEMM workflows
across matrix sizes and backends, with median and p95 timings and
optional JSON results.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [c1f3e30](https://github.com/flashinfer-ai/flashinfer/commit/c1f3e300cac5ea9f12eb469456a1c2704713a2c8)

- **作者**: eigen
- **时间**: 2026-12-10T20:21:36Z
- **提交信息**: perf(mla): deepen BF16 split-KV/direct KV ring to 17 stages with 32-col rescale and q-token co-location (#10632)

## Summary

Upgrades the Blackwell (`sm_100a` / `sm_103a`) BF16 MLA split-KV
(`mla_bf16_splitkv[0]`) and one-split direct-output
(`mla_bf16_splitkv_direct[0]`) device units with three
bitwise-equivalent pipeline optimizations (zero ABI, routing, or
shared-memory-footprint changes; `231,424 B` dynamic SMEM and `512` TMEM
columns unchanged):

1. **17-stage unified K/V ring (`single_p_buffer`)**: replaces the
double-buffered 32 KiB softmax `P` staging area with a single 16 KiB `P`
buffer, using the freed 16 KiB to deepen the unified K/V ring from 15 to
**17 stages** (`9 K + 8 V = 17`), eliminating the 2-stage per-tile ring
stall.
2. **32-column TMEM O rescaling (`rescale_32`)**: rescales `O` in
32-column `tcgen05` loads/stores instead of 16-column slices, halving
`tcgen05.wait::ld` stalls during online-softmax correction.
3. **`q_len`-innermost work co-location (`coloc_q`)**: maps linear work
items in `(request, split, q_token)` order so a request's query tokens
for the same KV split execute on adjacent clusters and share KV cache
lines in L2.

## Performance (Cold L2, CUDA-Graph replay, alternating A/B vs `main`)

### `mla_bf16_splitkv` (producer + reducer under PDL, `fbf16857` →
`e4dd1182`)
| Shape | B200 `main` | B200 PR | B200 Speedup | GB300 `main` | GB300 PR
| GB300 Speedup |
|---|---:|---:|---:|---:|---:|---:|
| `b8_q2_kv4096_s4` (p32) | 32.12 µs | 31.31 µs | **1.026×** | 30.88 µs
| 29.63 µs | **1.042×** |
| `b16_q2_kv4096_s2` (p32) | 49.36 µs | 47.77 µs | **1.033×** | 47.15 µs
| 45.12 µs | **1.045×** |
| `b4_q2_kv32768_s9` (p32) | 69.54 µs | 67.37 µs | **1.032×** | 66.05 µs
| 62.85 µs | **1.051×** |
| `b1_q2_kv131072` (s37/s38) | 67.80 µs | 65.91 µs | **1.029×** | 63.58
µs | 62.05 µs | **1.025×** |
| `b9_q2_kv262144_s4` (p32) | 987.30 µs | 948.51 µs | **1.041×** |
818.04 µs | 777.18 µs | **1.053×** |
| `b16_q2_kv262144_s2` (p32) | 1861.49 µs | 1773.42 µs | **1.050×** |
1503.36 µs | 1434.00 µs | **1.048×** |
| `b8_q2_kv262144_s4` (p64) | 908.80 µs | 878.28 µs | **1.035×** |
751.51 µs | 720.06 µs | **1.044×** |
| `b18_q1_kv65536_s4` (p32) | 269.41 µs | 259.18 µs | **1.039×** |
246.85 µs | 236.62 µs | **1.043×** |
| `b37/b38_q1_kv65536_s2` (p32) | 562.67 µs | 541.18 µs | **1.040×** |
478.93 µs | 464.67 µs | **1.031×** |
| **10-shape total** (incl. `b1_q1_kv512_s4`) | **4822.78 µs** |
**4627.35 µs** | **1.042×** | **4020.84 µs** | **3847.18 µs** |
**1.045×** |

### `mla_bf16_splitkv_direct` (one-split sink decode, `fc058880` →
`9f37d07a`)
| Shape | B200 `main` | B200 PR | B200 Speedup | GB300 `main` | GB300 PR
| GB300 Speedup |
|---|---:|---:|---:|---:|---:|---:|
| `b64_q1_kv1024` (p32) | 32.78 µs | 31.71 µs | **1.034×** | 31.32 µs |
30.08 µs | **1.041×** |
| `b64_q2_kv1024` (p32) | 46.70 µs | 45.13 µs | **1.035×** | 43.67 µs |
41.63 µs | **1.049×** |
| `b64_q2_kv4096` (p32) | 122.61 µs | 117.85 µs | **1.040×** | 114.98 µs
| 109.50 µs | **1.050×** |
| `b128_q1_kv2048` (p32) | 82.28 µs | 78.82 µs | **1.044×** | 78.96 µs |
75.98 µs | **1.039×** |
| `b128_q2_kv2048` (p64) | 128.74 µs | 124.17 µs | **1.037×** | 120.89
µs | 116.01 µs | **1.042×** |
| `b128_q2_kv8192` (p32) | 467.47 µs | 451.96 µs | **1.034×** | 415.16
µs | 399.14 µs | **1.040×** |
| `b256_q1_kv4096` (p32) | 263.27 µs | 254.19 µs | **1.036×** | 245.59
µs | 236.14 µs | **1.040×** |
| **7-shape total** | **1143.84 µs** | **1103.82 µs** | **1.036×** |
**1050.57 µs** | **1008.49 µs** | **1.042×** |

## Validation
- **B200 (`sm_100a`) & GB300 (`sm_103a`)**: 8/8 end-to-end bitwise
parity (`torch.equal` on BF16 output bits) against `main` across
split-KV and direct-output cases (`q_len=1/2`, page 32/64,
padded/zero-length rows, `num_split=1..64`, sinks enabled/disabled),
plus 50× CUDA-Graph replay bitwise determinism.
- **`compute-sanitizer`** (`memcheck`, `racecheck`, `synccheck`,
`initcheck`): 0 errors / 0 hazards on both split-KV and direct-output
units.
- **`ruff check` and `ruff format --check`**: clean on all modified
Python files.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Improvements**
* Updated attention processing on Blackwell GPUs, including request and
query-token handling and coordination between processing stages.
* Adjusted memory operations and buffering for updated execution paths.
  * Refreshed the available Blackwell processing variants.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [a650a97](https://github.com/flashinfer-ai/flashinfer/commit/a650a9743bcf92065be7c37fb9d2e6341e78b07c)

- **作者**: eigen
- **时间**: 2026-12-10T20:19:09Z
- **提交信息**: perf(cake_kda): split-K scan body, refitted bounded FP32 cost model, and typed-pointer KDA prefill export (#10573)

This PR speeds up bounded-gate (`lower_bound` in `[-5.0, 0.0)`)
FP32-state Cake KDA prefill (`recurrent_kda` with `backend="cake"`, or
`"auto"` when Cake is selected) on SM100 (B200/GB200) and SM103
(B300/GB300).

- Adds scan-body routing (`_RENDERED_SCAN_BODY_ROUTES`) and ships the
`split_k` scan body (`cake_kda_prefill_4a4d66c1a51c3aee797c`) for the
affine split composite on `sm_100a` and `sm_103a`.
- Prices the `split_k` scan body in `AFFINE_SCAN_MODEL_US` and refits
the bounded FP32-pool composite/sequential cost model on B200 and GB300.
- Passes `state_indices` (`int32`), `state_indices64` (`int64`),
`state_checkpoints`, and `checkpoint_cu_starts` as nullable typed
pointer tensors across the fused M128 records.
- Adds FP64 verification coverage for every scan body (`rpw`, `band12`,
`band16`, `split_k`) of the bounded composite.

The baselines are FlashInfer `main` (`f9485007f1`, after #10496) and
FlashInfer's cuDNN KDA backend (cuDNN `9.24.0.43`, same FP32 state,
bounded gate). Across the 72 bounded-gate FP32-pool shapes below:

- **GB300 (`sm_103a`)**: geomean **1.053x** over `main` (33 of 72 rows
are **1.05x to 1.23x** faster; min 0.99x) and **1.268x** over cuDNN
(faster than cuDNN in all 72/72 rows, **1.08x to 1.66x**).
- **B200 (`sm_100a`)**: geomean **1.051x** over `main` (34 of 72 rows
are **1.05x to 1.24x** faster; min 0.98x) and **1.260x** over cuDNN
(faster than cuDNN in all 72/72 rows, **1.04x to 1.68x**).
- Unbounded-gate shapes remain within 0.995x–1.002x of `main` across all
106 FP32/BF16 rows on both GPUs (GB300 geomean 0.995x FP32 / 0.996x
BF16; B200 geomean 0.995x FP32 / 1.002x BF16).

Measured on NVIDIA GB300 (`sm_103a`) and NVIDIA B200 (`sm_100a`) with
CUDA 13.5, driver `580.178.04`, PyTorch `2.14.1+cu130`, and cuDNN
`9.24.0.43`. Times are microseconds, median of CUPTI-timed CUDA-graph
replays with cold L2; on each GPU, `main` Cake and this PR ran
back-to-back on the same GPU.

### Bounded gate (`lower_bound=-5`), FP32 state pool, explicit
`prefill_workspace`

| Sequences x tokens | Layout | Heads | GB300 main Cake (us) | GB300
this PR (us) | GB300 speedup | GB300 cuDNN (us) | B200 main Cake (us) |
B200 this PR (us) | B200 speedup | B200 cuDNN (us) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 x 8192 | fixed | 1 | 91.1 | 74.1 | 1.23x | 111.5 | 95.6 | 77.7 |
1.23x | 118.2 |
| 1 x 8192 | packed | 1 | 92.0 | 74.8 | 1.23x | 112.3 | 96.0 | 78.7 |
1.22x | 119.0 |
| 1 x 8192 | fixed | 2 | 92.6 | 75.4 | 1.23x | 113.7 | 97.4 | 79.6 |
1.22x | 120.5 |
| 1 x 8192 | packed | 2 | 91.8 | 74.7 | 1.23x | 112.8 | 97.8 | 78.9 |
1.24x | 119.5 |
| 1 x 8192 | fixed | 4 | 94.4 | 77.1 | 1.22x | 114.0 | 99.4 | 82.3 |
1.21x | 121.6 |
| 1 x 8192 | packed | 4 | 93.6 | 76.4 | 1.23x | 112.9 | 99.7 | 82.0 |
1.22x | 121.6 |
| 1 x 8192 | fixed | 8 | 102.6 | 92.4 | 1.11x | 117.4 | 113.2 | 105.5 |
1.07x | 127.5 |
| 1 x 8192 | packed | 8 | 102.4 | 92.1 | 1.11x | 117.3 | 112.8 | 105.1 |
1.07x | 127.3 |
| 1 x 8192 | fixed | 12 | 120.4 | 118.7 | 1.01x | 140.1 | 131.3 | 132.4
| 0.99x | 152.6 |
| 1 x 8192 | packed | 12 | 120.4 | 119.4 | 1.01x | 141.1 | 132.3 | 131.2
| 1.01x | 153.4 |
| 1 x 8192 | fixed | 16 | 145.3 | 144.5 | 1.01x | 164.2 | 156.5 | 157.7
| 0.99x | 181.2 |
| 1 x 8192 | packed | 16 | 145.2 | 145.0 | 1.00x | 165.0 | 156.1 | 158.1
| 0.99x | 182.2 |
| 1 x 8192 | fixed | 24 | 192.9 | 193.3 | 1.00x | 225.9 | 208.7 | 210.9
| 0.99x | 246.0 |
| 1 x 8192 | packed | 24 | 194.4 | 193.0 | 1.01x | 225.5 | 208.7 | 209.7
| 1.00x | 245.5 |
| 1 x 8192 | fixed | 32 | 266.6 | 266.8 | 1.00x | 301.9 | 277.6 | 278.5
| 1.00x | 328.1 |
| 1 x 8192 | packed | 32 | 266.3 | 266.6 | 1.00x | 302.2 | 278.3 | 278.2
| 1.00x | 327.7 |
| 1 x 8192 | fixed | 48 | 284.4 | 287.0 | 0.99x | 388.2 | 313.4 | 317.1
| 0.99x | 422.1 |
| 1 x 8192 | packed | 48 | 284.3 | 286.8 | 0.99x | 388.6 | 313.4 | 316.9
| 0.99x | 422.3 |
| 1 x 8192 | fixed | 64 | 326.9 | 326.9 | 1.00x | 371.7 | 350.5 | 350.4
| 1.00x | 398.3 |
| 1 x 8192 | packed | 64 | 325.1 | 327.2 | 0.99x | 371.6 | 374.6 | 383.0
| 0.98x | 400.1 |
| 1 x 8192 | fixed | 96 | 350.6 | 350.8 | 1.00x | 455.1 | 439.4 | 438.6
| 1.00x | 488.7 |
| 1 x 8192 | packed | 96 | 406.7 | 406.7 | 1.00x | 455.2 | 439.2 | 438.5
| 1.00x | 489.1 |
| 4 x 2048 | packed | 4 | 71.2 | 71.5 | 1.00x | 82.8 | 76.6 | 77.7 |
0.99x | 89.9 |
| 4 x 2048 | packed | 16 | 89.9 | 90.4 | 0.99x | 109.9 | 102.6 | 104.6 |
0.98x | 117.2 |
| 4 x 2048 | packed | 32 | 111.1 | 111.1 | 1.00x | 127.9 | 122.3 | 122.2
| 1.00x | 138.5 |
| 16 x 512 | packed | 4 | 34.1 | 34.0 | 1.00x | 43.4 | 37.6 | 37.5 |
1.00x | 47.4 |
| 16 x 512 | packed | 16 | 72.5 | 72.5 | 1.00x | 78.4 | 79.1 | 78.9 |
1.00x | 84.9 |
| 16 x 512 | packed | 32 | 141.5 | 141.4 | 1.00x | 157.7 | 154.5 | 154.4
| 1.00x | 175.0 |
| 1 x 512 | packed | 8 | 28.8 | 28.9 | 1.00x | 41.4 | 30.4 | 30.7 |
0.99x | 44.5 |
| 1 x 512 | packed | 32 | 29.1 | 29.2 | 1.00x | 42.0 | 31.3 | 31.5 |
1.00x | 44.9 |
| 1 x 2048 | packed | 8 | 63.3 | 59.4 | 1.07x | 69.8 | 67.5 | 63.0 |
1.07x | 74.9 |
| 1 x 2048 | packed | 32 | 73.2 | 73.5 | 1.00x | 111.7 | 77.3 | 77.3 |
1.00x | 121.2 |
| 1 x 1024 | packed | 8 | 40.8 | 41.2 | 0.99x | 68.4 | 42.7 | 42.9 |
0.99x | 72.0 |
| 1 x 1024 | packed | 32 | 42.4 | 42.8 | 0.99x | 69.8 | 44.4 | 44.5 |
1.00x | 73.5 |
| 2 x 1024 | packed | 32 | 51.2 | 51.4 | 1.00x | 64.6 | 55.9 | 56.4 |
0.99x | 69.6 |
| 4 x 1024 | packed | 8 | 42.0 | 42.4 | 0.99x | 69.0 | 44.2 | 44.5 |
0.99x | 73.3 |
| 1 x 3072 | packed | 16 | 76.4 | 76.5 | 1.00x | 92.9 | 83.5 | 83.2 |
1.00x | 101.2 |
| 2 x 3072 | packed | 32 | 129.6 | 130.1 | 1.00x | 151.8 | 148.4 | 151.0
| 0.98x | 164.3 |
| 4 x 3072 | packed | 8 | 104.6 | 105.0 | 1.00x | 145.9 | 109.4 | 109.4
| 1.00x | 159.7 |
| 1 x 512 | packed | 1 | 31.5 | 31.7 | 0.99x | 41.4 | 34.7 | 35.0 |
0.99x | 44.4 |
| 1 x 512 | packed | 4 | 32.2 | 32.3 | 1.00x | 41.9 | 34.4 | 34.6 |
0.99x | 44.0 |
| 1 x 1024 | packed | 1 | 43.8 | 44.2 | 0.99x | 68.7 | 46.0 | 45.8 |
1.00x | 71.9 |
| 1 x 1024 | packed | 2 | 44.1 | 44.5 | 0.99x | 67.3 | 46.5 | 46.7 |
1.00x | 71.5 |
| 1 x 1024 | packed | 4 | 44.6 | 45.0 | 0.99x | 67.7 | 47.1 | 47.4 |
0.99x | 71.9 |
| 1 x 2048 | packed | 1 | 62.9 | 58.3 | 1.08x | 64.9 | 67.0 | 62.3 |
1.07x | 68.0 |
| 1 x 2048 | packed | 2 | 64.1 | 60.4 | 1.06x | 67.1 | 68.4 | 63.2 |
1.08x | 70.3 |
| 1 x 2048 | packed | 4 | 65.0 | 61.3 | 1.06x | 68.1 | 68.9 | 63.7 |
1.08x | 70.9 |
| 1 x 4096 | packed | 2 | 73.5 | 65.1 | 1.13x | 81.7 | 77.5 | 68.4 |
1.13x | 86.5 |
| 1 x 4096 | packed | 4 | 74.1 | 65.3 | 1.14x | 82.2 | 78.8 | 69.6 |
1.13x | 87.8 |
| 2 x 2048 | packed | 2 | 66.3 | 62.7 | 1.06x | 70.4 | 70.5 | 65.3 |
1.08x | 72.8 |
| 2 x 2048 | packed | 4 | 68.1 | 65.3 | 1.04x | 75.2 | 72.5 | 68.6 |
1.06x | 77.8 |
| 4 x 1024 | packed | 1 | 43.9 | 44.2 | 0.99x | 67.8 | 46.0 | 46.5 |
0.99x | 72.0 |
| 4 x 1024 | packed | 2 | 44.3 | 44.7 | 0.99x | 67.5 | 46.5 | 47.0 |
0.99x | 71.6 |
| 1 x 2048 | packed | 3 | 64.5 | 60.0 | 1.07x | 65.9 | 68.1 | 63.5 |
1.07x | 71.0 |
| 1 x 2048 | packed | 5 | 66.5 | 62.5 | 1.06x | 68.3 | 70.5 | 66.7 |
1.06x | 73.3 |
| 1 x 2048 | packed | 6 | 66.8 | 63.2 | 1.06x | 69.1 | 70.8 | 66.2 |
1.07x | 73.2 |
| 1 x 2048 | packed | 7 | 66.2 | 63.8 | 1.04x | 69.6 | 70.9 | 67.8 |
1.05x | 74.2 |
| 1 x 4096 | packed | 3 | 74.1 | 66.4 | 1.12x | 82.7 | 79.1 | 69.9 |
1.13x | 88.0 |
| 1 x 4096 | packed | 5 | 78.2 | 70.1 | 1.12x | 82.6 | 83.4 | 74.9 |
1.11x | 88.2 |
| 1 x 4096 | packed | 6 | 78.5 | 70.4 | 1.12x | 83.2 | 83.7 | 75.5 |
1.11x | 89.4 |
| 1 x 4096 | packed | 7 | 78.9 | 70.8 | 1.11x | 84.1 | 83.9 | 76.2 |
1.10x | 90.4 |
| 1 x 8192 | packed | 3 | 92.5 | 75.4 | 1.23x | 112.6 | 97.7 | 80.0 |
1.22x | 120.1 |
| 1 x 8192 | packed | 5 | 99.6 | 84.0 | 1.19x | 113.5 | 106.8 | 92.1 |
1.16x | 121.5 |
| 1 x 8192 | packed | 6 | 100.5 | 87.8 | 1.14x | 115.3 | 108.8 | 97.5 |
1.12x | 123.2 |
| 1 x 8192 | packed | 7 | 103.3 | 91.9 | 1.12x | 115.9 | 111.2 | 101.7 |
1.09x | 126.0 |
| 2 x 4096 | packed | 3 | 80.3 | 72.1 | 1.11x | 86.0 | 85.6 | 77.5 |
1.11x | 91.4 |
| 3 x 2048 | packed | 1 | 66.5 | 61.8 | 1.08x | 70.8 | 69.7 | 65.4 |
1.06x | 75.0 |
| 3 x 2048 | packed | 2 | 67.7 | 63.8 | 1.06x | 72.3 | 72.0 | 68.1 |
1.06x | 76.4 |
| 3 x 4096 | packed | 1 | 75.2 | 66.7 | 1.13x | 85.4 | 81.1 | 70.7 |
1.15x | 90.1 |
| 5 x 2048 | packed | 1 | 67.4 | 63.8 | 1.06x | 74.3 | 71.1 | 67.6 |
1.05x | 78.4 |
| 6 x 2048 | packed | 1 | 67.5 | 64.0 | 1.06x | 76.8 | 71.6 | 67.9 |
1.05x | 81.3 |
| 7 x 2048 | packed | 1 | 67.8 | 64.4 | 1.05x | 79.2 | 72.1 | 68.5 |
1.05x | 84.7 |

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>
Co-authored-by: Zihao Ye <expye@outlook.com>

### [33b374e](https://github.com/flashinfer-ai/flashinfer/commit/33b374ee0ef5bba3d55a84c756390da68587e21f)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-10T20:08:49Z
- **提交信息**: feat(moe_ep): select MegaMoE workspace plans before allocation (#10528)

### [5c7fbd2](https://github.com/flashinfer-ai/flashinfer/commit/5c7fbd27fd90d4b76649a947c3563ac0046f8de7)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-10T20:08:30Z
- **提交信息**: perf(moe_ep): improve Rubin MXFP8×MXFP4 inference defaults (#10441)

### [b2f4433](https://github.com/flashinfer-ai/flashinfer/commit/b2f44334b335ed1e7e108319bb8e1304a6ea1433)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-10T20:07:12Z
- **提交信息**: fix(jit): skip installed AOT cache for unversioned checkouts (#10667)

### [25963c2](https://github.com/flashinfer-ai/flashinfer/commit/25963c26fabb31190e63d0d29267d90c63e3d9ce)

- **作者**: Jhao-Ting Chen
- **时间**: 2026-12-10T19:48:07Z
- **提交信息**: feat(moe_ep): ReLU² FC1 and unreduced per-route output for SM90 MXFP4 MegaMoE (#10415)

<!-- .github/pull_request_template.md -->

## 📌 Description

Adds ReLU² experts and a per-route (unreduced) output to the SM90 MXFP4
x FP8 pull CuTe DSL MegaMoE. The SM90 MegaMoE supported only gated
SwiGLU and always reduced over top-k inside the launch.
[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) needs both
changes: its routed experts use a non-gated ReLU² FC1 and apply a
per-expert RMSNorm to each route's FC2 output before the top-k sum.

Three new keyword-only fields on
`Sm90_Fp8_Mxfp4_Bf16_PullCutedsl_MegaMoeConfig`. Their defaults keep the
current behavior.

- **`activation="relu2"`** (default `"swiglu"`): non-gated `relu(x)^2`
FC1.
- FC1 holds `intermediate_size` rows in natural order (no gate/up
interleave) and has no gate/up clamp.
- Each FC1 epilogue warpgroup keeps both rows of its M64 fragments and
forms one 128-channel FC2 activation-scale block. ReLU² therefore needs
`fc2_act_scale_k=128`, but it also admits M=128 and ping-pong tiles.
- Token groups are split so that a chunk's values and scales fit in the
dead FC1 accumulator scratch.
- **`finalize_mode=FinalizeMode.NONE`** (default `AUTO`): the launch
skips the top-k reduction (`defer_topk_reduce`).
- `MoEEpMegaLayer.forward_unfinalized` returns each route's FC2 row (`[T
* top_k, hidden]`), its routing weight and the route-to-row map, so the
caller can transform each route before the top-k sum. A masked route
(`topk_ids < 0`) returns a zero row and weight.
- Requires fixed or offline-tuned knobs. Cached, default and heuristic
tactics resolve with `dedup_dispatch=False`, since rank-deduplicated
dispatch cannot keep one FC2 row per route.
- **`apply_routing_weights_before_fc2`** (default `True`): with `False`,
the routing weights stay with the top-k reduction (or with the caller
under `NONE`) and are not folded in before FC2.

The vLLM side uses all three (`activation="relu2"`,
`finalize_mode=NONE`, `apply_routing_weights_before_fc2=False`). With
it, Ergo on 8x H200 (TP8/EP8, DSpark spec decode) reaches 1.4-1.5x the
output tok/s of the default Marlin MoE at concurrency 64-128, and
GPQA-diamond is unchanged. Numbers, commands and raw output are in
vllm-project/vllm#72017.

## 🔍 Related Issues

- vllm-project/vllm#72017: vLLM integration (FlashInfer MoE-EP for
Ergo's ReLU² MXFP4 experts on Hopper). It depends on this PR.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run as `pre-commit run --files` on the
changed files.)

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
`tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py
tests/moe_ep/test_sm90_pull_fp8_tuner.py`

The ReLU² cases are added to the existing MXFP4 tests and checked
against their independent Humming MXFP4 decode oracle.

- `test_sm90_pull_mxfp4_kernel_vs_reference.py` (single GPU) covers:
- the reduced output over three MMA tilers, with routing weights before
FC2 or in the reduction;
  - the unreduced rows over two tilers;
  - a large shape spanning many tiles, over three tilers;
  - ReLU² in the existing SwiGLU parametrizations.
- `test_moe_ep_sm90_pull_mxfp4_mega_multirank.py` (2 ranks) covers the
reduced output and the unfinalized rows (routing weights in the caller
or before FC2), with remote experts included, for the heuristic, M128
and M256 tactics. The unfinalized cases then replay on the same
workspace with one route masked and a NaN score.
- `test_sm90_pull_fp8_tuner.py::TestMxfp4DeferredOutputResolution`
resolves the Qwen EP8 capacity-8192 bucket (whose default uses
rank-deduplicated dispatch) with deferred output, from the default and
from a cached tactic.

Results on H200, CUDA 13.4, torch 2.15 (ReLU² and deferred-output cases
listed; the rest of each file passed too). Full runs on 91372f976; the
ReLU² multirank cases were rerun with the masked-route fix of 1d7117e7a:

```
$ MEGA_NO_DIST=1 CUDA_VISIBLE_DEVICES=0 python3 -m pytest -v \
    tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py tests/moe_ep/test_sm90_pull_fp8_tuner.py
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_kernel_matches_independent_reference[1-relu2] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_kernel_matches_independent_reference[2-relu2] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_kernel_matches_independent_reference[4-relu2] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_kernel_h128_matches_independent_reference[mma_tiler_mnk0-relu2] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_kernel_h128_matches_independent_reference[mma_tiler_mnk1-relu2] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_reduced_matches_independent_reference[mma_tiler_mnk0-True] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_reduced_matches_independent_reference[mma_tiler_mnk0-False] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_reduced_matches_independent_reference[mma_tiler_mnk1-True] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_reduced_matches_independent_reference[mma_tiler_mnk1-False] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_reduced_matches_independent_reference[mma_tiler_mnk2-True] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_reduced_matches_independent_reference[mma_tiler_mnk2-False] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_unreduced_rows_match_independent_reference[mma_tiler_mnk0] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_unreduced_rows_match_independent_reference[mma_tiler_mnk1] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_unreduced_rows_large_shape[mma_tiler_mnk0-cluster_shape_mnk0] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_unreduced_rows_large_shape[mma_tiler_mnk1-cluster_shape_mnk1] PASSED
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py::test_sm90_mxfp4_relu2_unreduced_rows_large_shape[mma_tiler_mnk2-cluster_shape_mnk2] PASSED
tests/moe_ep/test_sm90_pull_fp8_tuner.py::TestMxfp4DeferredOutputResolution::test_default_tactic[swiglu] PASSED
tests/moe_ep/test_sm90_pull_fp8_tuner.py::TestMxfp4DeferredOutputResolution::test_default_tactic[relu2] PASSED
tests/moe_ep/test_sm90_pull_fp8_tuner.py::TestMxfp4DeferredOutputResolution::test_cached_tactic PASSED
test_sm90_pull_mxfp4_kernel_vs_reference.py: 21 passed in 804.79s (0:13:24)
test_sm90_pull_fp8_tuner.py: 94 passed in 1.17s

$ torchrun --standalone --nproc_per_node=2 -m pytest -v -m "gpu_resources and arch_hopper" \
    tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py
========== 33 passed, 32 skipped, 215 warnings in 3865.57s (1:04:25) =========== (91372f976; each of the 2 ranks; the skips are 4-rank cases)

$ torchrun --standalone --nproc_per_node=2 -m pytest -v -m "gpu_resources and arch_hopper" -k relu2 \
    tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[heuristic-reduced] PASSED
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[heuristic-unfinalized] PASSED
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[heuristic-unfinalized-preweighted] PASSED
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[m256-reduced] PASSED
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[m256-unfinalized] PASSED
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[m256-unfinalized-preweighted] PASSED
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[m128-reduced] PASSED
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[m128-unfinalized] PASSED
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py::test_moe_ep_sm90_pull_mxfp4_relu2_independent_oracle[m128-unfinalized-preweighted] PASSED
=========== 9 passed, 59 deselected, 71 warnings in 62.23s (0:01:02) =========== (masked-route fix; each of the 2 ranks)
```

Times include CuTe DSL and FlashInfer JIT compilation; the multirank run
started from an empty JIT cache.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM90 only (the tests skip on other GPUs)
- CUDA Toolkit: any supported by `nvidia-cutlass-dsl>=4.8` (validated
with CUDA 13.4)
- Environment variables: none. The single-GPU test sets `MEGA_NO_DIST=1`
itself. The multirank test must be launched with `torchrun
--nproc_per_node=2|4|8`, otherwise it skips.
- Optional packages that must be installed for the tests to run rather
than skip:
`nvshmem4py-cu12` or `nvshmem4py-cu13` (MoE-EP runtime bootstrap,
multirank test), `nvidia-cutlass-dsl>=4.8`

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

- The SwiGLU path is unchanged by default. The shared epilogue
(`epilogue_fp8_swapab.py`) branches on the activation at trace time, and
the existing SwiGLU kernel-vs-reference test still passes.
- Under `finalize_mode=NONE`, `compute_unfinalized()` returns views into
workspace storage that stay valid until the next launch on that
workspace. The identity route map is built on first use, so warm up
before CUDA graph capture.
- The branch is three commits on main 203b59ece. I can rebase it if
needed.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added ReLU² activation support for Hopper MXFP4 MoE, including
activation-specific weight handling and configuration.
* Added an option to return per-route FC2 outputs before top-k
reduction, with routing weights configurable before FC2 or during
reduction.
* Extended tactic selection to account for activation mode and FC2 scale
settings.
* **Bug Fixes**
* Added validation for unsupported combinations of activation, scaling,
output addends, and deferred reduction settings.
* Masked routes now produce zero-valued outputs in unfinalized results.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Jhao-Ting Chen <jhaotingc@nvidia.com>

### [68f409e](https://github.com/flashinfer-ai/flashinfer/commit/68f409e0e6f30d5406ac8c30e2309bb8b146f470)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-10T19:25:00Z
- **提交信息**: cute-dsl: persist linear-attention kernels in the CuTe-DSL disk cache (#9422)

## 📌 Description

Follow-up to #9357. Several linear-attention CuTe-DSL kernels are
compiled with TVM-FFI but cache the result only in an in-process dict or
`functools.cache`, so every new process (each vLLM start, each worker)
recompiles them. This routes them through
`build_and_load_cute_dsl_kernel`, the same persistent cache the GDN
decode, Blackwell GDN prefill and fused KDA decode kernels already use.

Persisted by this PR:
- GDN replay-MTP UMMA (`gdn_replay_mtp_umma`) and its Rubin variant
(`gdn_replay_mtp_umma_rubin`)
- KDA recurrent decode in `recurrent_kda.py` (register-tile and grouped
kernels), and packed KDA decode (`packed_kda_decode_cute.py`)
- KDA chunked prefill (`kda_chunked_bt16.py`,
`kda_chunked_bt16_small_bh.py`)
- Mamba SSD (`mamba/ssd_combined.py`)

Mechanics:
- The kernel name is the function or specialization name plus every
codegen parameter; the arch and CuTe-DSL fingerprints come from
`JitSpecCuteDsl`, and the kernel source files are the invalidation key.
- `persist_cute_dsl_compile` (in `cute_dsl_cache_naming.py`) is a small
decorator for factories whose arguments are all codegen parameters.
`format_name_part` now also accepts cutlass numeric types.
- The grouped KDA decode kernel compiles against real tensors, so the
name also carries the dtype of every operand.
- `FLASHINFER_CUTE_DSL_DISABLE_CACHE=1` restores the previous behavior.

Not covered, because they are compiled without TVM-FFI and persisting
them means changing their call convention (a hot-path change that needs
its own benchmark): the GDN `wy_output_only`, `wy_ucache`,
`wy_ucache_flush` and `gdn_prefix_materialize` decode kernels,
`kda_decode_wy_output_only`, and the two small helper kernels in
`sm120_prefill/decomp.py`.

## 🔍 Related Issues

#9357

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks on the changed files (`pre-commit run --files
...`) and they pass.

Only `ruff format --check` and `ruff check` were run on the changed
files (clean); the full hook set was not run.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.). The files listed below
pass on a B200; the architectures and paths under "Not run" were not
run.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: not applicable; the change is confined to the kernel families
above.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated): `tests/gdn/test_mtp_umma.py
tests/gdn/test_linear_attention_disk_cache.py
tests/kda/test_recurrent_kda.py tests/kda/test_packed_kda_decode_cute.py
tests/kda/test_recurrent_kda_prefill.py
tests/mamba/test_cake_ssd_combined.py`

New `tests/gdn/test_linear_attention_disk_cache.py`: kernel names for
cutlass dtypes, the decorator naming and call-through, the chunked
`bt16` name covering every `compile` parameter, and a two-process test
where the second process loads the register-tile `recurrent_kda` kernel
with `cute.compile` replaced by a function that raises.

Ran on a B200 (SM100), each file set once with an empty cache and once
with the cache warm, with the same result both times:

| Tests | Cold cache | Warm cache |
|---|---|---|
| `tests/gdn/test_mtp_umma.py` | 99 passed, 105 s | 99 passed, 14 s |
| `tests/kda/test_recurrent_kda.py`, `test_packed_kda_decode_cute.py`,
`test_recurrent_kda_prefill.py`, `test_recurrent_kda_fp32_state.py` |
470 passed, 1 skipped, 941 s | 470 passed, 1 skipped, 77 s |
| new `test_linear_attention_disk_cache.py` | 4 passed | |

An exported object for each of the seven new modules was present after
the cold run. A second process reloaded the Mamba SSD kernel without
compiling (factory call, not the full `ssd_combined_fwd` path).

Not run: the Rubin UMMA variant, SM90 and SM120 for the KDA prefill
kernels, and `ssd_combined_fwd` end to end.

## Reviewer Notes

- `FLASHINFER_DISABLE_JIT` now raises on a cache miss for these kernels
instead of compiling in process.
- The build lock is per module, so cold compiles of different kernels in
the same family serialize.
- The cache directory arch is the current device while the compile arch
is device 0 (or `CUTE_DSL_ARCH`); processes mixing architectures on one
host could mismatch.
- The grouped KDA decode name carries the operand dtypes but not
alignment or leading-dimension assumptions.
- `make_kernel_name` joins parts with `_`, so adjacent string or float
parts can collide; no current call site is affected.
- No hot-path base-versus-head benchmark row: only the first call per
process changes, after which the compiled object is the same TVM-FFI
function as before.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Compiled CuTe DSL kernels for supported attention and state-space
operations can be reused from a disk cache across runs.
* Cache entries account for kernel specialization settings and source
files to help select the appropriate compiled kernel.
* **Documentation**
* Clarified that disabling JIT requires a warmed cache for these
kernels; a cold cache can raise `MissingJITCacheError`.
* **Tests**
* Added coverage for cache naming, specialization-specific entries, and
cross-process kernel reuse on supported hardware.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [1625dfb](https://github.com/flashinfer-ai/flashinfer/commit/1625dfb47a97e03a306f9cb73cb3927c7d493b55)

- **作者**: Sherif Waly
- **时间**: 2026-12-10T19:24:31Z
- **提交信息**: fix(mla): skip plan-time page-range sync for CUDA graph device indices (#10033)

<!-- .github/pull_request_template.md -->

## 📌 Description

The generated FA2/FA3 MLA backends snapshot the planned KV page range
with `torch.aminmax(kv_indices[page_start:page_end])` and two `.item()`
calls. Device indices therefore force a blocking host-device
synchronization on every `plan()`.

Skip that snapshot when `use_cuda_graph=True` and the indices are on a
device. CUDA graph callers can refresh the reserved `kv_indices` buffer
after planning, so a plan-time snapshot cannot bound the page IDs used
during replay. Store an unknown range (`None`) and skip the
corresponding page-pool checks in both wrapper execution and
prepared/autotuned execution.

CPU indices in either mode and device indices outside graph mode retain
their range validation. Empty planned page ranges remain `(0, 0)`. The
caller remains responsible for ensuring refreshed graph-mode page IDs
fit the KV cache.

Add CPU regression tests covering CPU indices in both modes, eager
device indices, and graph-mode device indices. The device cases use
`meta` tensors with the native planner and metadata staging stubbed.

## 🔍 Related Issues

Related: #5559. The snapshot was introduced in #6106; #6743 added the
page-pool checks that consume it.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

All applicable changed-file hooks passed with `pre-commit run --files
flashinfer/mla/_batch_mla/_backends/_fa_common.py
tests/cpu/mla/test_fa_plan_page_range.py`, including mypy, Ruff lint,
and Ruff formatting.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: Targeted MLA tests cover the generated FA2/FA3 planning and
execution paths touched here.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_mla_paged_attention_fuzz.py
tests/attention/test_mla_wrapper.py`

Local validation on upstream base `af5a474da`, macOS arm64, Python 3.12,
PyTorch 2.15.0:

- `python -m pytest -q --confcutdir=tests/cpu
tests/cpu/mla/test_fa_plan_page_range.py`: **4 passed**.
- `python -m pytest -q --confcutdir=tests/cpu tests/cpu/mla`: **1,650
passed**.
- Negative control using the unpatched upstream `_fa_common.py`: **3
passed, 1 expected failure**, specifically the graph-mode device
snapshot regression.

GPU tests, CUDA graph replay validation, and GPU performance
measurements are pending. This PR remains a draft for that validation.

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

AI assistance was used.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved CUDA graph replay reliability for MLA workloads using
device-resident KV indices, preventing outdated page-range information
from constraining later replays.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: mistral-superfans[bot] <348848716+mistral-superfans[bot]@users.noreply.github.com>

### [7715ee4](https://github.com/flashinfer-ai/flashinfer/commit/7715ee4816bcd07098cf98cbf3e07ad07c07f0e8)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-10T19:22:14Z
- **提交信息**: fix(xqa): add SM107 to the XQA architecture ladders (#10640)

## 📌 Description

Fixes the XQA JIT build on SM107 (Rubin) after the CUTLASS v4.9.0 bump.

#10311 moved the CUTLASS submodule to v4.9.0, which declares `Sm107`.
`cutlass_supports_sm107()` now returns true, so call sites that pass
`map_sm107_to_100f=True` compile native `sm_107a` instead of falling
back to `sm_100f`. `csrc/xqa/mha.cu` and `csrc/xqa/utils.cuh` select
their constants with a `__CUDA_ARCH__` ladder that has no `1070` entry,
so every XQA module stops at `#error "perferedKHeadPartBytes not
defined"`.

This adds `__CUDA_ARCH__ == 1070` to the 128-byte K head part / 227 KB
shared-memory branch in both files. These are the values the `sm_100f`
build already selected through `__CUDA_ARCH__ == 1000`, so behavior on
Rubin is unchanged.

## 🔍 Related Issues

Fixes #10605. Regression from #10311.

## 🧪 Tests

Compile only, with CUDA 13.4 nvcc through the JIT path
(`gen_xqa_module`), two specs (fp16 head_dim 128 sliding window page 16,
bf16/e4m3 head_dim 256 page 64):

| Target | main | this PR |
| --- | --- | --- |
| `sm_107a` | fails with `#error "perferedKHeadPartBytes not defined"` |
builds |
| `sm_100a` | builds | builds |
| `sm_103a` | builds | builds |
| `sm_90a` (includes the SM90 GMMA sources) | builds | builds |
| `sm_120a` | builds | builds |

Not run on SM107 (shortage): no XQA kernel was executed on Rubin
hardware, and no XQA test was run on any GPU for this change. The diff
only adds a preprocessor condition, so other targets compile to the same
code.

## Reviewer Notes

`cutlass_supports_sm107()` flipping also changes the target for the
other `map_sm107_to_100f=True` call sites. Only XQA was reported
failing, and I did not audit the others.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Improvements**
* Updated CUDA configuration for architecture 1070, including support
for its shared-memory capacity and processing settings.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [a374e77](https://github.com/flashinfer-ai/flashinfer/commit/a374e775e7b7bcae21c8a835cc6c73ebb81a9c38)

- **作者**: Andrii Skliar
- **时间**: 2026-12-10T18:55:52Z
- **提交信息**: feat(mamba): tree_mask for checkpointing_ssu (draft-tree verification with ReplaySSM) (#10611)

<!-- .github/pull_request_template.md -->

## 📌 Description

Adds an optional `tree_mask` argument to
`flashinfer.mamba.checkpointing_ssu`, so a ReplaySSM step can verify a
speculative-decoding draft **tree** instead of a chain.

In tree verification the T rows of a step are tree nodes: row 0 is the
root and every other row has a parent among the earlier rows.
`checkpointing_ssu` treated the T new rows as a chain (row t sees rows
0..t). With `tree_mask` (int32, `(batch, T)`; T is bounded by the
kernel's own limit, T <= max_window <= 16), bit c of `tree_mask[b, t]`
is set iff row c is row t or one of its ancestors, and row t sees only
those rows. A causal chain is `tree_mask[b, t] = (1 << (t + 1)) - 1`.

Only two places assumed a chain, in every kernel path (monolithic, 8-bit
state, and the precompute kernel of the two-kernel split; the main
kernel only consumes the precompute's output):

- the per-head decay prefix sum over the new rows (`cumAdt`) now sums
along each row's root path (pointer jumping over the parent links; for a
chain mask it performs the same additions in the same order as the
existing scan, so chain results are bit-identical);
- the new-row C·B mask keeps column c of row t iff bit c of row t's mask
is set.

Everything else is unchanged and already right for a tree: the replay of
the cached rows (they precede every node), the ring append of all T
rows, and the flush, which still writes the state after the cached rows
only (the T new rows are unverified). After verification the caller
moves the accepted path's ring rows into chain order before the next
call, so the kernel never needs to know which path won.

The tree path is its own JIT specialization (`TREE_MASK`), so calls
without a mask compile to the same code as before, and tree modules skip
the varlen kernels they can never run (about half the kernels to
compile). The tree work that does not depend on the head (the parent
links of the path scan and the mask rows of the C·B step) is done once
before the precompute's head loop, so per head a tree costs the same
scan shuffles as a chain. Tree calls use the tuned tactic of the chain
call with the same inputs (profiling itself stays chain-only). Masks are
refused with `cu_seqlens` and with a wrong dtype, shape, device or a
non-contiguous layout. The kernel reads only the bits below row t's own
bit and takes bit t as set, so a stray high bit or a missing own bit
cannot change the result; it does not check that a mask is
ancestor-closed (such a mask gives wrong outputs, not an error). As on
the chain path, a NaN or inf in the `x` of any new row, a rejected
branch included, reaches every row of the step.
`bench_checkpointing_ssu.py` gets a `--tree` flag.

## 🔍 Related Issues

The user is vLLM's tree verification for hybrid Mamba models with
ReplaySSM: vllm-project/vllm#73084 (draft), which will call this kernel
instead of its own replay kernel.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run on the changed files.)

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
reviewers may adjust): `tests/mamba/test_checkpointing_ssu.py`

New tests in `tests/mamba/test_checkpointing_ssu.py`:

- `test_checkpointing_ssu_tree_mask` (15 configurations x flush / no
flush = 30 runs: T = 4, 6, 8, 16; bf16, f32 and int8 state; monolithic
and two-kernel; random trees, a T = 16 comb tree (a long path with a
leaf on every node), paged state with a padded row, and
`enable_pdl=True`): a chain mask matches `tree_mask=None` bit for bit
(outputs, state, ring rows, scales); with a tree, every row matches the
Triton reference run on that row's root path; ring rows and the flushed
state match the chain run; stray bits above a row's own bit and a
missing own bit change nothing (bit for bit).
- `test_checkpointing_ssu_tree_mask_multistep` (monolithic and
two-kernel): the caller contract over 12 tree steps with flushes. After
each step the test accepts the root path of a random node, moves its
ring rows into chain order, counts them in `prev_num_accepted_tokens`
and advances `ring_start` on a flush; every accepted row matches the
Triton reference run on the accepted history.
- `test_checkpointing_ssu_tree_mask_rejects` (5 cases): wrong dtype,
wrong shape, wrong device, non-contiguous, `cu_seqlens`.
- `test_autotune_quantized_scratch_forwards_monolith` gains a tree
variant: the tuned tactic and the mask both reach the runner.

Results on one GB200 (SM100):

- `pytest tests/mamba/test_checkpointing_ssu.py -k "tree_mask or
autotune_quantized_scratch_forwards_monolith"` at a68b7b438: `37 passed,
311 deselected, 20 warnings in 851.53s` (includes the first compile of
the tree modules); at e7fdf60d1 (mask clamp and the multi-step test,
after review): `39 passed, 311 deselected, 20 warnings in 924.99s`.
- Full `tests/mamba/test_checkpointing_ssu.py` (the shared headers
changed for every module): on main f1d6774a7 `304 passed, 8 skipped in
1613.12s`; at the first commit of this PR (aefab0dea) `323 passed, 8
skipped in 5163.82s` (every module recompiles); at a68b7b438 `340
passed, 8 skipped, 20 warnings in 5236.08s`; at e7fdf60d1 `342 passed, 8
skipped, 20 warnings in 5403.18s`.
- `benchmarks/bench_checkpointing_ssu.py` with and without `--tree` (128
heads, head dim 64, 8 groups, state 128, batch 1, T = 8, bf16 state,
PNAT 0/4/8): the tree costs the same as the chain, median 9.22 µs for
both on the monolithic kernel and 11.26-11.44 µs vs 11.26-11.34 µs on
the two-kernel split.
- Kernel time of one tree-verification step at the same shapes, CUDA
graph, cold L2 (inputs rotated), median µs, against the alternatives a
caller has today: a CuTe DSL tree state update that stores the state of
every node, and one that replays the ReplaySSM ring itself:

| | 4 committed rows | 12 committed rows (checkpoint step) |
| --- | --- | --- |
| Tree kernel storing every node's state | 7.36 | 7.77 |
| Tree kernel replaying the ring itself | 7.36 | 10.12 |
| `checkpointing_ssu` + `tree_mask`, monolithic | **3.88** | **4.50** |
| `checkpointing_ssu` + `tree_mask`, two-kernel | 5.29 | 5.11 |
| `checkpointing_ssu`, chain (reference) | 3.47 | 4.46 |

- End to end in vLLM (vllm-project/vllm#73084, Nemotron-3.5 Super NVFP4
with an 8-node draft tree, one GB200, batch 1): ReplaySSM with
`tree_mask` makes tree verification 3.1 % faster in tokens per second
per user (271.6 to 280.1), at the same acceptance length.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: same as the existing `checkpointing_ssu` tests;
validated on SM100
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
  none

## 🔬 Experimental Track

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #

## Reviewer Notes

- This change was written with AI assistance; I reviewed the diff and
ran the tests reported above.
- The bit-identical chain test relies on the tree scan doing the same
additions in the same order as the existing Hillis-Steele scan for a
chain mask.
- Tree modules carry one extra register (the row's mask) from the
prologue to the C·B step, plus two shuffles per scan step and one per
C·B element; chain modules are unchanged apart from an 8-byte larger
params struct.
- With `enable_pdl=True`, the mask is read before the PDL wait, like
`dt`, so it must not be produced by the upstream kernel; this is in the
docstring.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added optional tree-mask support to checkpointing SSU for fixed-length
sequences, enabling state updates to follow ancestor paths in draft
trees.
  * Added a benchmark option for exercising tree-mask inputs.

* **Limitations**
* Tree masks must be contiguous, 32-bit integer tensors with dimensions
matching the input batch and sequence lengths.
  * Tree-mask mode cannot be combined with variable-length inputs.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>

### [fe97846](https://github.com/flashinfer-ai/flashinfer/commit/fe9784694a115853db7f77fdddd743c02a300bdc)

- **作者**: Adrian
- **时间**: 2026-12-10T18:53:02Z
- **提交信息**: test: prevent distributed autotuner worker-output deadlocks (#10521)

<!-- .github/pull_request_template.md -->

## 📌 Description

The distributed cache-agreement test drained each child's stdout pipe
serially. A verbose peer could fill its pipe before reaching a
collective while the parent waited for another rank. Send each rank's
stdout/stderr to its own temporary file, retain one shared 120-second
deadline, kill/reap unfinished workers, and include every rank's output
and exit status in failure diagnostics. A small worker regression emits
1 MiB per rank before a peer barrier and exercises the actual launcher.
Production autotuner code is unchanged.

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
`tests/cpu/autotuner/test_autotuner_distributed.py
tests/cpu/autotuner/test_distributed_worker_output.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: None; CPU-only tests.
- CUDA Toolkit: None for these tests.
- Environment variables: None; tests launch their own rank processes.
- Optional packages that must be installed for the tests to run rather
than skip: PyTorch with CPU Gloo distributed support; pytest.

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

After rebasing: the oversized-output regression and selected
two-rank/four-rank cache-agreement cases passed (three tests). The
complete distributed module previously passed all 60 tests before
rebase; upstream did not modify this file. The launcher hazard is
demonstrated, but this does not prove that every historical Gloo timeout
had this cause.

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
* Improved reliability of distributed test runs when workers produce
large amounts of output.
* Added coverage to detect cases where one worker’s output could prevent
other workers from completing.
* Failure reports now include worker-specific exit codes and diagnostic
output, and timed-out workers are cleaned up.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [78ff45c](https://github.com/flashinfer-ai/flashinfer/commit/78ff45ca1364a2646ebeab88695de198c4feaac4)

- **作者**: Vincent
- **时间**: 2026-12-10T18:26:02Z
- **提交信息**: test(moe): finalize CUPTI between profiler sessions on CUDA 12 in the fp4 graph-capture test (#10532)

## 📌 Description

**What failed.** On GB200 with the CUDA 12.9 build of PyTorch (torch
2.13.0+cu129, CUPTI 12.9),
`tests/moe/test_unified_moe_batch_invariant_fp4.py` kills the process
with a segfault in `cuGraphLaunch` inside
`test_layer_forward_captured_in_every_dispatcher_form`, and all 231
cases of the file lose their result on that lane.

**Cause.** Not FlashInfer. The test counts fill launches by wrapping
calls in short `torch.profiler` sessions. With that toolkit, replaying a
CUDA graph under the profiler crashes after about 6 to 8 profiler
sessions in one process. A graph of plain torch operations with no
FlashInfer kernel crashes the same way, in the same frames. The same
launches without the profiler pass; capture and replay inside one
profiler session pass.

**Fix.** Test only. Before each profiler session, on a CUDA 12 build of
torch, the helper sets `TEARDOWN_CUPTI=1` (with `setdefault`, so an
explicit setting wins), which makes the profiler finalize CUPTI when a
session stops. No assertion changes; other CUDA versions are untouched.

**Draft because** the committed patch has not run on a GPU yet. What ran
on GB200 is the same setting exported as an environment variable: the
unmodified file crashed in every run, and with the variable set the
whole file ran without a crash and a 96-session probe passed. PyTorch's
documented workaround (`TEARDOWN_CUPTI=0`,
`DISABLE_CUPTI_LAZY_REINIT=1`) did not help. B200 and GB300 on the same
torch and toolkit do not crash; why only GB200 does is not known.

## 🔍 Related Issues

Fixes #10469.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. Changed-file hooks passed; the
full-repository run was not performed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.). See the draft note
above: needs one GB200 CUDA 12.9 run of the file.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/moe/test_unified_moe_batch_invariant_fp4.py`

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Improved the reliability of FP4 mixture-of-experts batch-invariance
tests when running with CUDA 12. Existing environment settings are
preserved, and other CUDA versions are unaffected. No user-facing
features or behavior changed.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [da323b0](https://github.com/flashinfer-ai/flashinfer/commit/da323b0cb8c10b3f1cc2a70477c917fc3105e177)

- **作者**: Yang Xu
- **时间**: 2026-12-10T18:10:44Z
- **提交信息**: test(moe): sample fixed cuDNN Frost kernel cases in PR CI (#10637)

## 📌 Description

Pull-request GPU lanes set `FLASHINFER_FROST_MOE_CASES_PER_PATH=1` to
take a fixed prefix inside two kinds of Frost MoE geometry sweeps.

- The indexed MXFP8 numerical replay runs the first geometry for each
architecture, operation, operand orientation and store mode. This keeps
44 paths on SM107 (40 FC1, 4 FC2) and 22 on SM120 (20 FC1, 2 FC2). The
full-layer replay cases also run on their supported devices.
- The host-side source checks sample repeated geometry specializations
within each dtype, architecture, operation and source template. The
catalog-wide family checks still see the full catalog.

All 94 functions collect in PR mode, including all 48 single-case
regressions, compiler fallback and winner-cache isolation. The MXFP8
replay grid goes from 563 IDs to 66. Every ID from the other 93
functions remains. A new test receives ordinary pytest collection by
default.

| Mode | Functions | Ordered pytest IDs |
|---|---:|---:|
| Full / scheduled | 94 | 1,132 |
| PR, count 1 | 94 | 635 |
| Count 2 | 94 | 696 |

The count-unset node IDs match the original full suite byte-for-byte.
The PR selections are ordered subsets of those IDs and retain the
original seeds. Pre-commit passed.

The NVIDIA H100 NVL ran the corrected commit twice on one GPU with
separate fresh FlashInfer workspaces. Wall time includes pytest startup
and collection. All 202 passing IDs matched in both runs and in the
hosted full baseline.

| NVIDIA H100 NVL measurement | Full, count unset | PR, count 1 |
|---|---:|---:|
| Whole-file wall time | 1,157.54 s | 595.39 s |
| Summed JUnit testcase time | 1,138.97 s | 560.63 s |
| Passed / skipped / failed | 202 / 930 / 0 | 202 / 433 / 0 |

The local saving was 9.37 minutes per file run (48.6%). The hosted full
baseline was 1,452.91 s. The hosted corrected-head workflow canceled
H100 after CUDA 12.9 provider downloads failed upstream. The H100-only
retry produced no testcase timings. [Hosted
baseline](https://github.com/flashinfer-ai/flashinfer/actions/runs/48187623457)
· [Corrected-head
workflow](https://github.com/flashinfer-ai/flashinfer/actions/runs/48422894158)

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
      Changed-file pre-commit checks passed.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_cudnn_frost_kernels.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: Any for the host checks. SM107 or SM120 for packaged
GPU replay.
- CUDA Toolkit: Use the existing MoE lane toolchain.
- Environment variables: Set `FLASHINFER_FROST_MOE_CASES_PER_PATH=1` to
reproduce PR selection.
- Optional packages that must be installed for the tests to run rather
than skip:
Use the existing FlashInfer test environment with PyTorch and the CuTe
DSL for GPU replay.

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

### [84b0506](https://github.com/flashinfer-ai/flashinfer/commit/84b0506c8a7f2629f5faca23f5ef0b7aaebafcd7)

- **作者**: Adrian
- **时间**: 2026-12-10T16:29:36Z
- **提交信息**: test: release captured MoE graphs between profiling cases (#10522)

<!-- .github/pull_request_template.md -->

## 📌 Description

The batch-invariant FP4 graph/profiling test retained its captured graph
until a later iteration or function teardown. After each capture, wrap
replay, profiling, and validation in try/finally, synchronize CUDA work,
and reset the graph before proceeding to the next case. Existing replay,
numerical, and profiler assertions remain. Production MoE code is
unchanged.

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
`tests/moe/test_unified_moe_batch_invariant_fp4.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM100 (Blackwell) for the reported graph/profiling
path; validate on the intended backend GPU.
- CUDA Toolkit: Compatible with the selected GPU and existing
batch-invariant FP4 backend.
- Environment variables: Use the existing batch-invariant backend
configuration for the selected GPU.
- Optional packages that must be installed for the tests to run rather
than skip: PyTorch CUDA, CuTe DSL and the existing batch-invariant
FP4/profiling dependencies.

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

After rebasing: Python syntax and changed-file hooks passed. GB200 GPU
validation is pending. This makes graph lifetime explicit but has not
yet been shown to resolve the native replay/profiling crash.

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
* Improved cleanup in CUDA-graph replay tests: captured graphs are now
reset after device synchronization, including when an assertion fails.
  * Replay correctness and fill-count checks remain unchanged.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [7bd5109](https://github.com/flashinfer-ai/flashinfer/commit/7bd5109ae4724bcec72dec9a2dc43ee2e7061c5f)

- **作者**: feih-nv
- **时间**: 2026-12-10T14:22:50Z
- **提交信息**: fix(quantization): guard active CUDA device and per-device SM count in quantization thops (#10671)

<!-- .github/pull_request_template.md -->

## 📌 Description

- Bind `ffi::CUDADeviceGuard` to the input tensor's device and check
same-device tensor arguments in CUDA block-scale quantization TVM-FFI
entry points (`fp4_quantize`, `fp4_batched_quantize`,
`silu_and_mul_scaled_nvfp4_experts_quantize`,
`nvfp4_quant_and_per_token_scale`, `mxfp8_quantize`,
`BlockScaleInterleave`, and `BlockScaleInterleaveReverse`), matching
`silu_and_mul_mxfp8_experts_quantize` and
[NVIDIA/TensorRT-LLM#23296](https://github.com/NVIDIA/TensorRT-LLM/pull/23296).
- Cache `cudaDevAttrMultiProcessorCount` per `device_id`
(`getCachedMultiProcessorCount`) in these entry points instead of
caching the first device's SM count across all devices on the host
thread.
- Add multi-GPU non-current-device regression tests in
`tests/utils/test_fp4_quantize.py` and
`tests/utils/test_fp8_quantize.py`.

## 🔍 Related Issues

Ported from
[NVIDIA/TensorRT-LLM#23296](https://github.com/NVIDIA/TensorRT-LLM/pull/23296).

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
tests/utils/test_fp8_quantize.py tests/utils/test_fp4_dispatch.py
tests/utils/test_mxfp8_dispatch.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100+ (two GPUs for the `gpu_resources(count=2)`
non-current-device cases)
- CUDA Toolkit: 12.8+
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

- Prepared with AI assistance.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved FP4 and FP8 quantization and block-scale interleave
operations when the input is on a different GPU from the currently
active device.
* Added checks to reject incompatible tensor devices and ensure outputs
stay on the input device.
* **Tests**
* Added multi-GPU coverage for quantization and interleave operations,
including checks for mismatched-device inputs and results across CUDA
streams.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [dbe4c3c](https://github.com/flashinfer-ai/flashinfer/commit/dbe4c3cd87c283a2136b6d7e7d9e0cd2e2dbbfc8)

- **作者**: Vincent Zhang
- **时间**: 2026-12-10T10:54:31Z
- **提交信息**: perf(moe_ep): SM90 PDL push dispatch, pull/host optimizations, and EP16 GIN improvements for Hopper MegaMoE (#10275)

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR optimizes SM90 (Hopper) CuTe DSL MegaMoE inference across all 6
supported precisions (`FP8 blockwise`, `FP8 per_tensor`, `BF16`,
`MXFP4`, `NVFP4`, `INT4`) for both single-node (EP4/EP8) and internode
(EP16 NCCL GIN) workloads, with bit-exact outputs (`rel_l2 = 0` vs Pull)
and zero performance regressions:

- **SM90 PDL Push Dispatch (`dispatch_mode="auto"`)**: Adds single-node
PDL Push dispatch kernels and unified H100/H200 heuristics
(`workload.py`) for FP8, BF16, MXFP4, NVFP4, and INT4. Overridable via
`FLASHINFER_MOE_EP_DISPATCH_MODE=auto|pull|push`; training,
`deterministic=True`, single-rank, internode GIN, manual `knobs`, and
`split_reduce_tail=True` safely fall back to Pull.
- **SM90 FP8 & BF16 Pull / Host Optimizations**: Ports proven
optimizations from `#10117` and `#10124` to FP8 and BF16 — `launch_exe`
execution-arg caching on BF16, `direct_output=True` support across
FP8/BF16 shims and `MoEEpMegaLayer` backends, vectorized 16B whole-row
FC2 stores (`fc2_row_store`), single-node Pull protocol
(`single_barrier_tail`, `pull_skip_empty_experts`, `push_live_counts`,
`single_group_shortcut`), and `M=256, N=8, K=64` Pull geometry for
low-density narrow BF16 workloads.
- **SM90 Internode EP16 NCCL GIN Optimizations**: Pipelines GIN dispatch
pull with pass-direct indexing and batched retire, tunes early-return
and prefetched `InternodeTopkReduce`, and selects CGA `1x1` for narrow
EP16 shapes.

### Performance Summary (H200 & H100 SXM, 2-round reversed CUDA-event
timing)

| Precision | Hardware & Scope | Speedup vs `origin/main` Pull |
Bit-Exact (`rel_l2 = 0`) |
| --- | --- | :---: | :---: |
| **FP8 blockwise / per_tensor** | H200 & H100, EP8 | up to **`-24.3%`**
/ **`-22.4%`** (0 regressions) | 112 / 112 |
| **BF16** | H200 & H100, EP8 | up to **`-14.3%`** Push vs Pull;
**`-2.8% ~ -44.3%`** eager E2E on H200 (0 regressions) | 32 / 32 |
| **MXFP4 / NVFP4** (`direct_output=True`) | H200 & H100, EP4 & EP8 | up
to **`-19.9%`** / **`-21.8%`** (0 Push regressions) | 320 / 320 |
| **INT4** (`WINT4 x AFP8`) | H200 & H100, EP4 & EP8 | up to
**`-20.2%`** (0 regressions) | 160 / 160 |
| **Internode EP16 (NCCL GIN)** | 2x8 H100 (InfiniBand) |
`test_moe_ep_sm90_pull_fp8_mega_internode.py` | **27 / 27 passed** |

## 🔍 Related Issues

N/A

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

Suggested CI test targets: `tests/cpu/moe_ep
tests/moe_ep/test_provider_package.py
tests/moe_ep/test_sm90_pull_fp8_tuner.py
tests/moe_ep/test_sm90_pull_bf16_tuner.py
tests/moe_ep/test_sm90_fp8_launch_cache.py
tests/moe_ep/test_moe_ep_sm90_pull_fp8_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_bf16_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_nvfp4_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_int4_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_fp8_mega_internode.py`

- CPU suites: `tests/cpu/moe_ep/` (**1,642 passed**),
`test_provider_package.py` + SM90 tuner/cache tests (**all passed**).
- Multi-GPU validation: 624 single-node points across H200/H100
(EP4/EP8, all 6 precisions) + 27/27 internode EP16 GIN tests passed.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM90 (H100 / H200 SXM, 4/8-GPU single-node and
2x8-GPU internode)
- CUDA Toolkit: CUDA 13.x (CuTe DSL 4.8+)
- Environment variables: none (optional
`FLASHINFER_MOE_EP_DISPATCH_MODE=auto|pull|push`)
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl`, `nvshmem4py`, `nccl4py`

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

- `export_manifest.json` is updated for all 70 modules / 190 files under
`flashinfer/moe_ep/kernels/cutedsl_megamoe/`.
- AI coding assistance was used during implementation, A/B evaluation,
and validation.

### [dc32c29](https://github.com/flashinfer-ai/flashinfer/commit/dc32c29a11ed8ce5c65bdef13b90ea2e79906d7c)

- **作者**: Perkz Zheng
- **时间**: 2026-12-10T08:36:11Z
- **提交信息**: fix(trtllm-gen): bound all sparse KV TMA descriptors to physical pool rows (#10669)

<!-- .github/pull_request_template.md -->

## 📌 Description

All four 2D token-sparse TMA descriptors in `trtllm-gen` FMHA previously
encoded `INT_MAX` rows:

1. Sparse MLA K (`tmaK_` for 576/320-wide and DSv4 primary pools)
2. DSv4 sliding-window KV pool (`tmaKSlidingWindowKvPool_`)
3. Native 512-wide single-pool dynamic sparse MLA
(`tmaKSlidingWindowKvPool_` with `qk_rope_head_dim=0` and
`sparse_mla_top_k_lens`)
4. Token-sparse MQA K and V (`tmaK_` and `tmaV_` when `isSparseMqa()`)

Encoding `INT_MAX` rows puts each tensor map into TMA's large allocation
class (PTX ISA section 5.5.3.3), where an out-of-bounds `-1` padding
index may read anywhere within the 128 KiB following the descriptor base
and fault with an illegal memory access when a KV pool smaller than 128
KiB ends right before an unmapped page.

This PR fixes all four descriptors uniformly without changing the device
`KernelParams` ABI or overloading `mNumPagesInMemPool` (which is doubled
for distinct K/V pointers in paged attention):

- **`include/flashinfer/trtllm/fmha/fmhaRunnerParams.h`**: Add host-only
`int64_t` row counts (`mSparseKvNumRowsK`, `mSparseKvNumRowsV`,
`mSlidingWindowKvPoolNumRows`) to `TllmGenFmhaRunnerParams`.
- **`csrc/trtllm_fmha_kernel_launcher.cu`**: Pass exact physical row
counts via a typed `SparseKvPoolRows` struct from
`trtllm_paged_attention_decode` (sparse MLA, native 512 single-pool
dynamic sparse MLA, and token-sparse MQA) and
`trtllm_paged_attention_decode_sparse_mla_dsv4` (both primary and
sliding-window pools). For all sparse MLA pools (DSv4 and single-pool),
derive the descriptor row span from page/token strides in descriptor-row
units (`(num_pages - 1) * page_coord_stride + (page_size - 1) *
token_coord_stride + 1`) so padded pages remain covered through their
last live row. Add defensive C++ checks for sparse K/V page-stride
equality, single-pool H512 shared data pointer, and
positive/overflow-checked row dimensions.
- **`include/flashinfer/trtllm/fmha/kernelParams.h`**: Replace all
remaining `INT_MAX` row counts with the validated explicit pool row
counts (`[1, 2^32]`), and bound `buildNdTmaDescriptor`'s error-path
logging by `dim` (`dim - 1` for byte strides) so 2D/4D descriptors
cannot read past the end of `shapes`/`stridesInBytes`.
- **Tests**: Move `tensor_at_unmapped_boundary` to
`tests/attention/test_helpers/test_helpers.py` (generalized to map
`round_up(nbytes, granularity)` bytes plus one unmapped guard unit) and
add unmapped-boundary regression tests for 576-wide sparse MLA, native
512 single-pool dynamic sparse MLA (spanning tile 0 and tile 1), DSv4
sliding-window pools (contiguous, padded pages, and aliased base
pointer), and token-sparse MQA (split, separate 80 KiB pools, and
interleaved shared pools).

Builds on the analysis and test helper extraction from #9980
(co-authored with @vineelbhat) and #10620 (@leejnau).

## 🔍 Related Issues

Fixes #10620
Supersedes #9980 (rebased directly onto `main` without depending on
#9826)

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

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
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/attention/test_trtllm_gen_mla.py
tests/attention/test_trtllm_gen_sparse_mla_dsv4.py
tests/attention/test_trtllm_gen_token_sparse.py
tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100, SM103, and SM107 (token-sparse MQA cubins are
SM100/SM103; DSv4 and MLA cover SM100/SM103/SM107)
- CUDA Toolkit: 12.8+
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `cuda-python` (`cuda.bindings.driver`) for the VMM
`tensor_at_unmapped_boundary` tests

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

- **Hardware validation (NVIDIA B200, SM100, driver `620.70.10`, PyTorch
`2.10.0+cu128`, CUDA `12.8`, fresh JIT workspace with
`flashinfer-jit-cache` uninstalled):**
- Rebased on `main` (`fef5cf793`): **105 / 105 passed** across
`test_trtllm_gen_sparse_mla_dsv4.py` (new SWA small-pool
contiguous/padded + aliased-pool tests + strided-page eager/CUDA-graph
tests), `test_trtllm_gen_mla.py` (576-wide small-KV, native 512
single-pool small-KV, power-of-two heads), the entire
`test_trtllm_gen_token_sparse.py` suite (including
split/separate/interleaved small-KV tests), and
`test_attention_ts_q_token_kv_block_sparse_metadata.py::test_packed_fp8_query_allocation_boundary_graph`.
- Follow-up padded-page single-pool sparse MLA fix (`04e18db21`): **24 /
24 passed** on B200, including all 4 new
`test_trtllm_batch_decode_sparse_mla_padded_page_stride_last_row` cases
(`qk_rope_head_dim ∈ {64, 0} × {BF16, FP8}`), which failed numerically
(`4 / 4`) on the prior `num_pages * page_size` extent.
- Confirmed on PR #9980 base (`bc8b599d6`) in isolated subprocesses that
DSv4 SWA (contiguous & padded, BF16 & FP8), native 512 single-pool (BF16
& FP8), and token-sparse MQA (separate 80 KiB BF16/FP8 & interleaved
BF16/FP8) all fail with `CUDA error: an illegal memory access was
encountered`, and pass bitwise-identically (`rtol=0, atol=0`) with this
fix.
- Verified direct-FFI defensive checks (mismatched V stride with shared
`data_ptr()`, H512 dynamic sparse with distinct K/V pointers, empty
sparse KV cache) and 19 additional isolated boundary probes (including
split/5D-unbound `N=128` BF16 / `N=256` FP8 and sub-4 KiB pools down to
256 B).
- **Formatting / linting:** Ran standalone `ruff check`, `ruff format
--check`, `python3.12 -m py_compile`, `clang-format --dry-run --Werror`,
and `git diff --check` on all changed files (full `pre-commit run
--all-files` was not run).
- **Behavior note:** Out-of-range positive indices past a pool's actual
row count now zero-fill via TMA instead of reading past the pool. Valid
callers are unaffected.
- **AI assistance:** Investigated, audited, implemented, and validated
with AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved sparse-attention reliability for small and padded KV caches,
including caches with differing page layouts or shared memory.
* Fixed handling of sparse indices that include invalid entries, helping
prevent incorrect results in supported attention configurations.
* Improved compatibility across FP8 and BF16 formats and multiple K/V
cache layouts.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Perkz Zheng <67892460+PerkzZheng@users.noreply.github.com>
Co-authored-by: Vineel Bhat <vineel.bhat@modal.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [b659e79](https://github.com/flashinfer-ai/flashinfer/commit/b659e793fdb7a88cf303031ba97287f79309dced)

- **作者**: 易博 L
- **时间**: 2026-12-10T08:31:18Z
- **提交信息**: feat(mla): migrate SM120 GLM53_NOPE decode and SG/MG prefill to CuTe C++ pipelines (#10115)

Refs #9599

## Summary

Migrates the SM120 **`ModelType::GLM53_NOPE`** sparse-MLA decode and
SG/MG prefill routes to the CuTe C++ pipelines
(`dsv4_fp8_splitkv_decode.cuh` and `cute_prefill/prefill_fp8.cuh`),
removes 10 now-unreachable legacy `GLM53_NOPE` kernel instantiations,
and fixes a `compute-sanitizer --tool synccheck` double-arrive bug in
`cute_prefill/prefill_fp8.cuh`.

### Scope & Design
- **Model / cache format:** `ModelType::GLM53_NOPE` (`d_qk = d_v = 512`,
`d_rope = 0`, `kv_scale_format="arbitrary_fp32"`, single cache): 528B
payload (`[0:512)` FP8 E4M3 NoPE + `[512:528)` 4 × arbitrary FP32 scales
over 128-wide groups). Preserves runtime `row_stride_bytes >= 528`
(compact 528B and vLLM-padded 656B with unread `[528:656)` padding),
runtime `page_size >= 1`, non-contiguous `page_stride_bytes`
(`page_gap_bytes` on decode), strided `indices` (decode), and strided
`out_lse`.
- **Decode (`dsv4_fp8_splitkv_decode.cuh`, `decode_dispatch.cu`,
`attention_binding.cu`, `attention_resolve.cu`):**
- Generalizes `decode` with `ScaleMode::ArbitraryFp32G128` (exact FP32 Q
quantization per 128-wide group stored in the existing 16B-aligned
`sm.qs` buffer, exact arbitrary FP32 K/V scale math, single
P-quantization per 128-feature worker, `AllowPageGap` slot addressing).
Zero SMEM increase (`89,216 B` / `REG:146, STACK:0` for `W=2`; `43,648
B` / `REG:111, STACK:0` for `W=1`).
- Serves all `H = 1..128` across both workspace-owned
(`SparseMLASm120Wrapper` / `execute_attention`) and caller-managed
(`sparse_mla_sm120_decode_dsv3_2`, `mid_out`/`mid_lse`) paths.
- Optimizes `merge_vector` with warp-register caching up to 64 splits
and 4-wide unrolled `__ldcg` loads (preserving the `>64`-split fallback,
verified at `splits=66`).
- **Prefill (`cute_prefill/prefill_fp8.cuh`, `prefill_dispatch.cu`,
`attention_resolve.cu`):**
- Generalizes `prefill` with `ScaleMode::ArbitraryFp32G128`
(`sizeof(Shared) == 94,336 B` unchanged; 4 × FP32 = 16B scales reuse
existing `k_sf`/`v_sf`) covering both `SG` (`variant=1`, `H=8/16`,
`FullHeadTiles=false`) and `MG` (`variant=2`, `H=32/64/128`,
`FullHeadTiles=true`).
- Fixes a `synccheck` double-arrive bug in `prefill_fp8.cuh`:
`k_pipeline` / `v_pipeline` previously passed
`cutlass::arch::cpasync_barrier_arrive` into
`PipelineAsync::producer_commit` (which also executes
`full_barrier.arrive()`), failing `compute-sanitizer --tool synccheck`
(`Barrier error detected. Missing wait.`) on both `DSV4_1` and
`GLM53_NOPE`. Replacing this with direct
`cutlass::arch::cpasync_barrier_arrive_noinc` removes the extra
`mbarrier.arrive` instruction and passes `memcheck`, `racecheck`, and
`synccheck` cleanly.
- **Documented fallback path:** `SwapAB` (`variant=4`, `H=64/128`) is
intentionally retained on legacy `prefill_swapab` because its
64-heads/CTA geometry launches half as many CTAs as the 32-heads/CTA
CuTe prefill at large `T` (e.g., `T=128, H=64, K=2176`: `169.97 µs` 1
wave vs `227.84 µs` 2 waves on CuTe MG), preserving bitwise
`prefill_impl="swapab"` / `auto` parity with zero regressions.
- **Cleanup:** Removed 10 unreachable legacy `GLM53_NOPE` instantiations
(5 decode in `dsv32_decode_dispatch.cu`, 5 SG/MG prefill in
`prefill_dispatch.cu`). Shared legacy headers (`dsv32_fp8/decode.cuh`,
`fp8_prefill/*`) remain intact for `DSV3_2`, `GLM_NSA`, and `GLM53_NOPE`
`swapAB`.

---

## Verification (NVIDIA RTX PRO 6000 Blackwell, SM120, 188 SMs, CUDA
13.0, PyTorch `2.14.1+cu130`)

Base commit: `4f3c43cf9029a5028fb0b8e039e91f75b44d6fee`

### 1. Numerics, Execution & CUDA Graphs (zero loosened tolerances)
- **New regression suite
(`tests/attention/test_sparse_mla_sm120_glm53_nope.py`):** **73 passed**
(`H=1..128`, `splits=66`, 100× non-pow2 arbitrary scale jitter, base-2 &
base-e LSE units, `none`/`finite`/`-inf`/`+inf` sinks, empty & ragged
rows, poisoned slot-0 & 656B padding, non-contiguous page gaps & strided
indices/LSE, workspace-owned & caller-managed execution, and CUDA Graph
capture/replay with mutated `Q`, `indices`, and `topk_length`).
- **Full SM120 sparse-MLA test suite (all 12
`tests/attention/test_sparse_mla_sm120*.py` files):** **1,305 passed, 0
failed**.

### 2. Compute Sanitizer (`compute-sanitizer --error-exitcode=1`)
Covered `GLM53_NOPE` decode (`W=1` `H=8`, `W=2` runtime-H `H=13`/`24`,
`H=64`, `splits=1/8/34/66`, 528B & 0xFF-padded 656B, poisoned slot-0,
32B page gaps, empty/ragged rows, sinks, standalone + CUDA Graph
replay), `GLM53_NOPE` CuTe prefill (`SG H=8/16`, `MG H=32/64/128`), and
`DSV4_1_INLINE` `decode-splitkv`:
- `memcheck`: **0 errors**
- `racecheck`: **0 hazards (0 errors, 0 warnings)**
- `synccheck`: **0 errors**

### 3. End-to-End Performance (Cold L2, CUDA Events)
Methodology: 256 MB L2 flush before every iteration, 10 warmup
iterations, median of 3 rounds (legacy baseline) / 5 rounds (CuTe C++) ×
40 iterations on RTX PRO 6000 Blackwell SM120 (GB10 was not available in
this test environment).

#### Migrated Routes (17/17 faster, 0 regressions)

| Workload (`GLM53_NOPE`, `d_qk=d_v=512`) | Route | Legacy (µs) | CuTe
C++ (µs) | Speedup |
|---|---|---:|---:|---:|
| `decode_T1_H8_K2176` (528B) | Decode (`splits=34`) | 22.53 | **18.46**
| **1.22×** |
| `decode_T1_H32_K2176` (528B) | Decode (`splits=34`) | 22.50 |
**20.48** | **1.10×** |
| `decode_T1_H64_K2176` (528B) | Decode (`splits=34`) | 24.54 |
**22.53** | **1.09×** |
| `decode_T4_H32_K2176` (528B) | Decode (`splits=17`) | 28.67 |
**26.62** | **1.08×** |
| `decode_T4_H64_K2176` (528B) | Decode (`splits=34`) | 49.12 |
**40.96** | **1.20×** |
| `decode_T4_H64_K2176_p656` (656B padded) | Decode (`splits=34`) |
49.65 | **41.97** | **1.18×** |
| `decode_T16_H64_K2176` (528B) | Decode (`splits=5`) | 90.08 |
**73.76** | **1.22×** |
| `decode_T32_H64_K2176` (528B) | Decode (`splits=4`) | 157.70 |
**114.72** | **1.38×** |
| `decode_T1_H64_K512` (528B) | Decode (`splits=8`) | 20.45 | **16.38**
| **1.25×** |
| `decode_T16_H64_K512` (528B) | Decode (`splits=8`) | 47.10 | **38.91**
| **1.21×** |
| `prefill_T65_H8_K2176` (528B) | Prefill SG (`var=1`) | 127.49 |
**116.74** | **1.09×** |
| `prefill_T65_H16_K2176` (528B) | Prefill SG (`var=1`) | 128.99 |
**117.25** | **1.10×** |
| `prefill_T65_H32_K2176` (528B) | Prefill MG (`var=2`) | 192.48 |
**118.78** | **1.62×** |
| `prefill_T128_H32_K2176` (528B) | Prefill MG (`var=2`) | 194.56 |
**123.39** | **1.58×** |
| `prefill_T65_H64_K2176_mg` (528B) | Prefill MG (`var=2`) | 194.53 |
**124.93** | **1.56×** |
| `prefill_T128_H64_K2176_mg` (528B) | Prefill MG (`var=2`) | 376.80 |
**227.84** | **1.65×** |
| `prefill_T128_H128_K2176_mg` (528B) | Prefill MG (`var=2`) | 563.18 |
**339.97** | **1.66×** |

#### Retained Fallback Path (`SwapAB`, `var=4`, unchanged)

| Workload (`GLM53_NOPE`) | Route | Before (µs) | After (µs) | Ratio |
|---|---|---:|---:|---:|
| `prefill_T65_H64_K2176_swapab` | Legacy SwapAB (64H/CTA) | 160.24 |
161.76 | 0.99× |
| `prefill_T128_H64_K2176_swapab` | Legacy SwapAB (64H/CTA) | 168.93 |
169.97 | 0.99× |
| `prefill_T128_H128_K2176_swapab` | Legacy SwapAB (64H/CTA) | 331.78 |
333.82 | 0.99× |
| `prefill_T256_H64_K2176_swapab` | Legacy SwapAB (64H/CTA) | 333.79 |
335.33 | 0.99× |

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added SM120 sparse MLA attention support for GLM53_NOPE decode and
prefill, including FP8 scaling.
* Support covers compact and padded KV caches, multiple execution
routes, and partial head tiles.
* **Bug Fixes**
* Improved handling of KV cache page gaps and attention results for
empty or fully masked rows.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Yibo Liu <yibol9768@gmail.com>

### [fef5cf7](https://github.com/flashinfer-ai/flashinfer/commit/fef5cf7934dbf713d573ee61b95dd4041e860dcd)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-10T05:04:50Z
- **提交信息**: feat(fused_qk_norm_rope): fused QK RMSNorm + partial RoPE with Gemma weight offset and cos/sin cache (continues #3117) (#9013)

## Summary

This continues #3117 by @murphymatt (Port TRT-LLM fused qk norm rope),
which has been stale since April. The original four commits are rebased
onto current main with their authorship preserved; the only conflict was
an import/spec-list overlap in `flashinfer/aot.py`. The original design,
kernel and API are unchanged.

New in this PR is one commit on top, aimed at the partial-rotary +
Gemma-norm decode pattern from #7900 (b):

- `weight_offset`: fp32 value added to the norm weight before scaling,
so `1.0` gives `gemma_rmsnorm` semantics without pre-offsetting a bf16
weight.
- `cos_sin_cache`: optional fp32 `[max_pos, rotary_dim]` table in the
same `[cos | sin]` layout as `apply_rope_with_cos_sin_cache`; when given
it replaces the on-the-fly sincos.
- `pos_ids` may be int32 or int64 (int64 was previously rejected).

All three are optional with defaults that reproduce #3117 behaviour.
Partial rotary (`rotary_dim < head_dim`) was already supported by #3117
and is covered by the new tests.

Related to #7900.

## Tests

`tests/attention/test_fused_qk_norm_rope.py`: the #3117 suite is
unchanged except that the wrong-dtype test now uses fp32 positions
(int64 is valid now). Added tests cover `weight_offset` x cache x
interleave x int32/int64 x fp16/bf16 for several `(head_dim,
rotary_dim)` pairs against a torch reference, a cross-check of the cache
path against `apply_rope_with_cos_sin_cache_inplace`, cache shape and
dtype validation, and CUDA-graph capture and replay with changing
positions.

Results (whole file): GB300 (SM103) 693 passed (#3117 base: 591); B300
(SM103) 693 passed (#3117 base: 591).

## Performance

CUPTI timing, cold L2, bf16, `head_dim=128`, `rotary_dim=64`, 16 query +
2 KV heads, GB300. Same call on the #3117 base and on this branch (no
offset, no cache, int32 positions), so the new arguments do not slow the
original path:

| M | base graph (us) | head graph (us) | base host (us/call) | head
host (us/call) |
|---|---|---|---|---|
| 1 | 2.78 | 2.98 | 15.6 | 13.3 |
| 16 | 2.50 | 2.82 | 15.3 | 13.5 |
| 256 | 3.49 | 3.68 | 15.2 | 13.6 |

Graph differences are within run-to-run noise (about 0.3 us on this
node); the per-call Python path adds two arguments and is not slower.

New path versus the two-call route the issue describes (`gemma_rmsnorm`
then `apply_rope_pos_ids_inplace`), CUDA-graph replay, same shapes:

| M | fused with offset + cache (us) | two-call composition (us) |
|---|---|---|
| 1 | 3.14 | 4.16 |
| 16 | 3.26 | 4.19 |
| 64 | 3.55 | 4.51 |
| 256 | 4.00 | 5.41 |

Eager timing mostly reflects host launch gaps, so graph numbers are the
ones to read.

## Notes

- `cos_sin_cache` row indices are not bounds-checked (same as
`apply_rope_with_cos_sin_cache`); `pos_ids` must be in `[0, max_pos)`.
This is in the docstring.
- With a cache, `yarn_attention_factor` still multiplies the result;
leave it at `1.0` if the cache already includes the scale.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added fused Q/K normalization and rotary position embeddings, with
optional YaRN scaling and cosine/sine cache support.
* Supports FP16 and BF16 inputs, interleaved and NeoX layouts, and
in-place updates to Q and K.
* Added the operation to the public API and ahead-of-time compilation
options.
* **Documentation**
  * Added API documentation for the fused operation.
* **Tests**
* Added coverage for supported configurations, cache use, non-contiguous
inputs, and invalid inputs.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Matt Murphy <murphy@fireworks.ai>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [4c144e8](https://github.com/flashinfer-ai/flashinfer/commit/4c144e86a1649c1b92392e91f068077918c5dfac)

- **作者**: Andrii Skliar
- **时间**: 2026-12-10T03:55:47Z
- **提交信息**: [experimental] b12x: PRQ seed-compressed weights for dense GEMM and fused MoE (SM12x) (#10554)

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR adds PRQ weight formats to the experimental B12X backend
(SM12x). A PRQ weight row stores small random seeds plus one signed E4M3
scale per group of weights. Each seed expands through a fixed LCG into
E2M1 (FP4) values inside the kernel, so the weights stay at 1 to 3 bits
in memory and no BF16 or NVFP4 copy is ever built.

Three seed formats are supported:

| Format | Seed | Weights per seed | Bits per weight (G128) |
|---|---|---:|---:|
| PRQ1 | 16-bit, 16 E2M1 values (three selectable LCG codebooks) | 16 |
1.0625 |
| PRQ2 | 16-bit, 8 E2M1 values | 8 | 2.0625 |
| PRQ3 | 12-bit, 4 E2M1 values | 4 | 3.0625 |

Scale groups of 128, 32 and 16 weights are supported (plus an FC2 group
of 64 for MoE intermediate sizes with `I % 128 == 64`).

**Naming.** The B12X API keeps its existing names for these formats:
`NRV1`/`NRV2`/`NRV3`, for example `recipe="nrv2"`,
`PackedSource(format="nrv2")`, `NRV2Weights`, the `nrv2_r128` scale
formats, `B12X_NRV1_PRNG`, and the `NRV2.md` doc. PRQ1/PRQ2/PRQ3 in this
description are the same formats as NRV1/NRV2/NRV3.

**What changes**

- Dense blockscaled GEMM (shared experts, dense layers):
`pack_weight(..., recipe="nrv1" | "nrv2" | "nrv3")`. `mm` runs BF16
activations (A16) on the packed seeds for decode and NVFP4 activations
(A4) for prefill. A plan can take an A16 token cutoff, so one stored
weight serves both. K must be divisible by 64 and N by 8. A new thin
experimental entry point, `flashinfer.b12x_blockscaled.mm_nvfp4_input`,
takes NVFP4 activations that the caller quantized (optional `out=`).
- Fused MoE (routed experts): `PackedSource(format="nrv2", ...)` with
`NRV2Weights`. ReLU2, SwiGLU and GeGLU experts are supported. A4 runs in
the fused W4A16 loop (1 to 128 tokens), in the micro and dynamic
kernels, or in the staged prefill phases. Calls at or below
`a16_max_tokens` run the W4A16 kernel on the same row-major planes (no
weight copy).
- W2-s A4 prefill scales: optional per-expert FP32 prefill globals
(`w13_prefill_global`, `w2_prefill_global`) and optional static
activation scales (`PackedSource(nrv_static_input=True)`). These follow
the ModelOpt NVFP4 `input_scale` meaning.
- Native ModelOpt NVFP4 MoE gets the same A16 decode / A4 prefill hybrid
and GELU-tanh experts.

All kernel changes are under `flashinfer/experimental/b12x/`. The only
core change is the thin `@flashinfer_experimental_api` wrapper
`flashinfer/b12x_blockscaled.py` (tested in
`tests/experimental/b12x/gemm/test_b12x_blockscaled_entry.py`; opt-in
and import notes in `NRV2.md`). Existing formats (NVFP4, MXFP8, IQ2,
Q8_0, Trellis) keep their programs. The new paths are compile-time
branches, and they are active only when a PRQ format is requested. No
automatic backend selection rule is added.
`flashinfer/experimental/b12x/NRV2.md` lists the supported shapes, scale
groups and activations per path. Outside that scope, plans fail with a
clear error.

These kernels are used by the vLLM PRQ integration:
vllm-project/vllm#72782 (core), vllm-project/vllm#72783,
vllm-project/vllm#72784, vllm-project/vllm#72785 (combined).

**Usage (fused MoE, A4 prefill + A16 decode on one weight set)**

```python
import torch
from b12x.moe import fused_moe as moe

E, H, I = 128, 2816, 768  # experts, hidden size, intermediate size
# PRQ2 (API name nrv2), scale group 128: uint16 seeds [E, N, K/8], signed E4M3 scales [E, N, K/128].
weights = moe.NRV2Weights(w13_seeds, w13_scales, w2_seeds, w2_scales)

plan = moe.plan_weights(
    source=moe.PackedSource(format="nrv2", nrv2_group_size=128),
    activation=moe.ActivationSpec(
        mode="a4",              # NVFP4 activations for prefill
        nonlinearity="silu",    # gated FC1 rows are up-first
        io_dtype=torch.bfloat16,
        a16_max_tokens=128,     # calls with <= 128 tokens decode in A16 on the same planes
    ),
    geometry=moe.MoEGeometry(num_experts=E, hidden_size=H, intermediate_size=I),
)
experts = moe.prepare_weights(plan=plan, weights=weights)
# Then moe.plan_execution(experts=..., capacity=..., routing=...) as for other B12X sources.
```

Dense layers use the same packed seeds: `blockscaled.pack_weight(seeds,
scales, recipe="nrv2")`, then the usual `blockscaled` plan and `mm`
call.

`examples/experimental/b12x_prq.py` is a runnable version of both. It
builds random PRQ2 weights, runs a dense GEMM and a fused MoE in A16 and
A4, and prints the error against references built from the decoded
weights.

Output on DGX Spark (GB10):

```text
dense A16 [64x512x1024]      vs BF16 reference                  max abs err 0.0147  rel L2 0.0017
dense A4 [64x512x1024]       vs quantized-activation reference  max abs err 0.0132  rel L2 0.0017
dense A4 [64x512x1024]       vs BF16 (incl. activation quant.)  max abs err 0.5440  rel L2 0.0956
MoE A16 [8 tok, E16 top4]    vs BF16 reference                  max abs err 0.0025  rel L2 0.0031
MoE A4 [128 tok, E16 top4]   vs quantized-activation reference  max abs err 0.0021  rel L2 0.0024
MoE A4 [128 tok, E16 top4]   vs BF16 (incl. activation quant.)  max abs err 0.0777  rel L2 0.1308
```

The correctness check is the first line of each path: the A16 rows
against a BF16 reference, and the A4 rows against a reference that
quantizes its activations to NVFP4 the same way as the kernels (E2M1
values, one E4M3 scale per 16, global scale 1). Both stay at BF16 output
rounding. The "vs BF16" A4 rows only show the size of the NVFP4
activation quantization itself.

**Test results**

| Check | Result |
|---|---|
| `pre-commit run --files <changed files>` (ruff check, ruff format,
mypy, whitespace) | pass |
| CPU (macOS, no CUDA): changed B12X test files | 1464 passed, 996
skipped. The failures and collection errors all need `cuda-python`/CuTe
DSL/Triton, which the Mac does not have. |
| GPU, DGX Spark (GB10, SM121): stock dense `test_blockscaled.py`, PRQ
dense, MoE (small groups, staged, W2-s, static input, phase kernels,
mixed-format graphs) and codec tests, plus the example | 2103 passed, 25
skipped |
| GPU, GB10: MoE source/hybrid/A4-fused/variant/tile-selection tests,
failed-preparation cleanup, `autotune=True` preparation | All pass |
| GPU, GB10: `test_nrv2_gated.py`, all 55 cases in one process | 55
passed |
| GPU, GB10: race screen of the NRV2 A4 dynamic MoE pipelines (4 shapes,
300 eager runs and 300 graph replays each, bitwise against the
expanded-NVFP4 control) | 0 mismatches, no hang |
| GPU, GB10: `tests/experimental/b12x/preparation/` | Same results as
unmodified upstream main (the failures there also fail on upstream main)
|

## 🔍 Related Issues

Tracking issue: #10553

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually on the changed files and fixed any
reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/experimental/b12x/test_nrv_codec.py
tests/experimental/b12x/gemm/ tests/experimental/b12x/moe/`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM12x (validated on SM121 / DGX Spark GB10)
- CUDA Toolkit: any version supported by the B12X CuTe DSL backend
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: the B12X CuTe DSL dependencies (`nvidia-cutlass-dsl`,
`cuda-python`) and Triton

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #10553
- [x] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [x] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [x] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included
(`examples/experimental/b12x_prq.py`).
- [x] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`.
  - [x] **Test scope declared below.**

```experimental-tests
tests/experimental/b12x/test_nrv_codec.py
tests/experimental/b12x/gemm/
tests/experimental/b12x/moe/
```

## Reviewer Notes

- The W4A16 FC2 route sum of the A16 decode uses FP32 atomics, so eager
output can change by about one BF16 step from run to run. The PRQ1
G32/G16 graph-replay test therefore allows the larger of one BF16 step
and the eager run-to-run difference measured on the same inputs.
- Tuning: the `moe.decode` query schema and candidate contract versions
are bumped (the selection cache is keyed by them, not by the source),
and the NRV2 space includes M8 and M16 route blocks so `autotune=True`
can evaluate the heuristic default.
- Preparation: program reclamation keeps the programs of plans in every
live session; a failed first-use preparation drops exactly what it
compiled.
- Contracts: NRV A4 dense tiles are limited to `tile_k <= 256`; W2-s
dense calls require the 16-byte-aligned `[alpha, G, T_G]` tensor; the
staged-phase NRV setters refuse to run after `set_nrv_w2s`.
`NRV2Weights.*_input_scale` follow the ModelOpt checkpoint convention
(`A_x / 2688`), unlike `PackedWeights.input_scale` (the quantizer
multiplier); both are documented.

- The PR is split into commits by area: shared codecs and kernels, the
dense GEMM API, fused MoE, and docs with the example.
- Staged A4 prefill admits each listed `(experts, intermediate)` shape
only at the top-k it was qualified with, because the fixed-order route
sum unrolls top-k.
- Hardening in this PR: a caller workspace of any contiguous shape (for
example `[1, n]`) is sliced by byte offsets; the gated A16 path checks
the FC1 seed and scale dtypes and shapes before it reorders rows; the
scale NaN check reads in bounded chunks; a compact A4 plane borrows only
an exactly sized allocation; `pack_p3_seeds` rejects non-integer seeds;
the `gemm.blockscaled` registry lists the three recipes.
- `tests/experimental/b12x/moe/test_nrv2_gated.py` clears the fused-MoE
weight-view cache after each case. Before, the cache kept every expanded
control weight set alive and the file needed more than 110 GB of host
memory in one process; now all 55 cases run in one process on GB10.
- Pipeline safety: the NRV paths read compact seeds and scales from
shared memory through the generic proxy (`ld.shared`), while TMA refills
the stages through the async proxy. Before each stage release, every
lane now fences (`fence.proxy.async.shared::cta`) and the warp
synchronizes before lane 0 arrives; the dynamic MoE producer also fences
after it acquires a stage. In the dynamic MoE kernel these are compiled
only into NRV programs. `ld_shared_u16_zx` is marked as having side
effects, so the compiler cannot move it across barriers or slot reuse.
- Kernel cache keys include the GELU-tanh flag of the fused A4 loop
(SiLU and GELU-tanh no longer share a binary). The P1 64-bit LCG inline
PTX uses an early-clobber output.
- The one-token A4 route shortcut builds its constant route tensors on
the launch stream, checks capture on that stream, and writes the masked
expert IDs into the caller's preallocated `block_expert_ids`, so a
captured graph allocates nothing.
- A first-use (lazy) preparation that fails now removes exactly the
cache entries it added (CuTe and Triton program caches), except programs
of live plans and programs that captured graphs retain. Entries that
existed before it started are never removed. Successful first-use
preparations keep their programs, because their plans use them.
- All GPU validation is on GB10 (SM121). SM120 and datacenter GPUs are
not covered here.
- This work was developed with AI assistance. The author reviewed the
changes.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added experimental support for compact NRV1, NRV2, and NRV3 weights in
dense GEMM and fused MoE workflows, including A16 and NVFP4 execution
paths.
* Added weight packing and preparation options, configurable scale
groups, optional scaling modes, and support for select NVFP4 K-tail
shapes.
* Added tanh-approximate GELU support to selected MoE paths and an API
for GEMM with prequantized NVFP4 inputs.
* **Bug Fixes**
* Invalid or out-of-range expert IDs are now checked before conversion,
preventing them from being treated as valid routes.
* Improved cleanup of programs compiled during failed preparation while
preserving those used by active plans.
* **Documentation**
* Added guidance on experimental NRV formats, supported configurations,
and execution options.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>

### [08bc189](https://github.com/flashinfer-ai/flashinfer/commit/08bc189408531290afe47073685625c790cc8963)

- **作者**: Lain
- **时间**: 2026-12-10T02:00:40Z
- **提交信息**: feat(prims-ts): Add mixed precision KV support to prims-ts context kernel (#10589)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

Add mixed precision (bf16 Q fp8 KV / fp8 Q nvfp4 KV) support in context
kernel. Move the dtype conversion ptx isa to
flashinfer/attention/prims_ts/device/packing.py. Both mixed-precision
context kernels stage the converted K and V in shared memory.

BF16 Q / FP8 KV supports Fixed contiguous, packed contiguous, paged HND,
paged NHD KV layout. FP8 Q / NVFP4 KV only supports paged HND, paged NHD
KV layout. Currently only supports head dim 128 and 256.

| Mode | plan() arguments | run() arguments | Supported KV storage |

|------------------|-----------------------------------------------------|-------------------------------|--------------------------------------------|
| BF16 Q / FP8 KV | q_dtype=torch.bfloat16, k_dtype=torch.float8_e4m3fn
| | Fixed, packed contiguous, paged HND or NHD |
| FP8 Q / NVFP4 KV | q_dtype=torch.float8_e4m3fn, k_dtype=torch.uint8 |
kv_scale_factors=(k_sf, v_sf) | Paged HND or NHD |

When using FP8 Q / NVFP4 KV, K scales use ordinary token order. V scales
use TRT-LLM’s four-token interleave.

**Performance comparison with trtllm-gen (> 1 means prims-ts is
faster)**

- Causal

   | Q / KV dtype | Q heads / KV heads / D | 1K | 2K | 4K | 8K |
   |---|---|---|---|---|---|
   | BF16 / FP8 | 4 / 1 / 256 | 0.92× | 0.96× | 0.99× | 1.76× |
   | BF16 / FP8 | 16 / 4 / 256 | 0.96× | 1.36× | 1.21× | 1.14× |
   | BF16 / FP8 | 8 / 1 / 128 | 1.00× | 1.05× | 1.10× | 2.13× |
   | FP8 / NVFP4 | 4 / 1 / 256 | 1.56× | 1.28× | 1.10× | 1.71× |
   | FP8 / NVFP4 | 16 / 4 / 256 | 1.61× | 1.69× | 1.36× | 1.02× |
   | FP8 / NVFP4 | 8 / 1 / 128 | 1.43× | 1.14× | 0.99× | 0.95× |

- Sliding window 512

   | Q / KV dtype | Q heads / KV heads / D | 1K | 2K | 4K | 8K |
   |---|---|---|---|---|---|
   | BF16 / FP8 | 4 / 1 / 256 | 0.96× | 0.97× | 0.96× | 1.02× |
   | BF16 / FP8 | 16 / 4 / 256 | 1.01× | 1.02× | 1.00× | 1.00× |
   | BF16 / FP8 | 8 / 1 / 128 | 1.55× | 1.50× | 0.94× | 1.38× |
   | FP8 / NVFP4 | 4 / 1 / 256 | 1.68× | 1.69× | 1.64× | 1.28× |
   | FP8 / NVFP4 | 16 / 4 / 256 | 1.69× | 1.38× | 1.11× | 0.98× |
   | FP8 / NVFP4 | 8 / 1 / 128 | 1.37× | 1.36× | 1.22× | 1.10× |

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

<!-- Optional: anything you'd like reviewers to focus on, concerns, etc.
-->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Context attention supports mixed-precision query and key/value
formats, including BF16 queries with FP8 key/value data and paged FP8
queries with NVFP4 key/value data.
* Paged NVFP4 attention accepts key/value scale factors. Mixed-precision
context wrappers can be traced across supported layouts.
* Trace replay can allocate omitted outputs when their shape, dtype, and
device can be determined.
* Expanded support for mixed-precision scheduling and packed NVFP4
decode configurations.

* **Bug Fixes**
* Improved handling of causal attention windows and grouped output
scheduling in supported configurations.

* **Documentation**
* Updated guidance on mixed-precision layouts, supported configurations,
and tracing.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: siyuanf <siyuanf@nvidia.com>
Signed-off-by: Siyuan Fu <siyuanf@nvidia.com>

### [9bfc132](https://github.com/flashinfer-ai/flashinfer/commit/9bfc132d1dbe1cd797432c3b267c033891bd97ff)

- **作者**: Jonathan Dierksen
- **时间**: 2026-12-10T00:58:17Z
- **提交信息**: perf(jit): reuse NVML device capabilities; handle mixed-GPU device order without initializing CUDA (#10504)

<!-- .github/pull_request_template.md -->

## 📌 Description

`flashinfer show-config` spends 0.15–0.6 s per registered JIT module on
multi-GPU hosts. In internal CI the step runs on GPU nodes that the test
job already holds. On the 2026-12-07 nightly it took:

| Lane | Modules | `show-config` |
|---|---|---|
| 8× H100 | 2,303 | 23.5 min of a ~60 min job |
| 8× B200 | 1,100 | 6–10 min |
| 4× GB300 | 2,732 | 8.3 min |
| 4× GB200 | 1,101 | 2.7 min |

**Cause.**
- Every `CompilationContext()` probes the visible devices, and
`jit/env.py`'s `_target_cuda_architectures()` builds a new one for each
AOT-artifact lookup.
- The module status check (`is_compiled` → `get_aot_artifacts`) does
that lookup several times per module.
- Until CUDA is initialized, each probe runs `nvmlInit` → enumerate →
`nvmlShutdown`, which is slow on multi-GPU hosts.
- CI doesn't set `FLASHINFER_CUDA_ARCH_LIST`, so nothing short-circuits
the probe.

**Change.** `get_visible_device_capabilities()` keeps the NVML answer
for each `CUDA_VISIBLE_DEVICES` value, since a device's compute
capability doesn't change within a process.
- It doesn't keep an empty answer, so `check_cuda_arch()` and
`refresh_current_compilation_context()` still probe again when detection
found nothing.
- Callers that build a fresh `CompilationContext()` still read
`FLASHINFER_CUDA_ARCH_LIST` every time; only the NVML device query is
reused.
- Once CUDA is initialized, the torch path is used as before.

**Mixed GPUs (fixed here too).** NVML numbers GPUs in PCI bus order.
CUDA does so only under `CUDA_DEVICE_ORDER=PCI_BUS_ID`; under the
default `FASTEST_FIRST` it puts the GPU it guesses is fastest first. So
the NVML path from #10066 can name the wrong GPU on a host with two GPU
models. On a DGX Station with a GB300 and an RTX PRO 6000,
`CUDA_VISIBLE_DEVICES=0` was the GB300 to CUDA and the RTX to NVML, so
FlashInfer would have built sm120 kernels for an sm103 device. 10 of 18
combinations of `CUDA_VISIBLE_DEVICES` (unset, `0`, `1`, `0,1`, `1,0`,
UUIDs) and `CUDA_DEVICE_ORDER` (unset, `FASTEST_FIRST`, `PCI_BUS_ID`)
disagreed with CUDA.

NVML's order is now trusted only when it cannot differ from CUDA's:
- `CUDA_DEVICE_ORDER=PCI_BUS_ID`;
- `CUDA_VISIBLE_DEVICES` names devices by `GPU-`/`MIG-` UUID only;
- every GPU on the host has the same compute capability (all CI nodes).

Otherwise CUDA's order can't be known without initializing CUDA, and
`CompilationContext()` runs at import, so nothing here initializes it:
- `get_visible_device_capabilities()` returns every GPU's capability, a
superset of the visible ones. Target architectures then cover whichever
devices CUDA sees (an extra architecture at worst).
- The new `get_visible_device_capabilities_by_ordinal()` returns `None`.
The order-dependent checks (cuTile availability for a device, the kda
CuTe DSL import gate) then accept only what every GPU supports.
- Once CUDA is initialized, torch answers per device as before.

The cache key includes `CUDA_DEVICE_ORDER`. On that host, all 18
combinations now cover CUDA's devices without initializing CUDA: exact
per ordinal in the 8 where the order is known, a superset in the other
10.

Measured on a DGX Spark (1× GB10) in the CI image (cu130):

| | Before | After |
|---|---|---|
| `CompilationContext()` | 16.4 ms/call | 3.0 ms/call |
| `jit_spec_registry.get_stats()` over 595 modules | 14.28 s | 0.01 s |
| `python -m flashinfer show-config` | 47 s | 13 s |

8-GPU hosts gain more, since each NVML init there costs more.

## 🔍 Related Issues

None filed. Found while tracing idle GPU time in flashinfer-ci
nightlies.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (The hooks ran on the changed files at
commit; mypy, ruff check and ruff format passed.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/infra/test_import_no_cuda_init.py`

New tests in `tests/infra/test_import_no_cuda_init.py`:
- Repeated calls reuse one NVML init, and callers get a copy of the
list.
- A changed `CUDA_VISIBLE_DEVICES` probes again.
- An empty answer is probed again.
- On mixed GPUs in an unknown order, every GPU's capability is reported,
the by-ordinal lookup returns `None`, and torch is never called; with
`PCI_BUS_ID`, UUIDs or same-model GPUs the NVML order is used.
- A cached answer under `PCI_BUS_ID` is not reused once the order
changes.
- cuTile availability on mixed GPUs in an unknown order needs every
GPU's arch to be supported.

An autouse fixture clears the cache per test, so each fake NVML is seen;
the existing mixed-fake tests now run under `PCI_BUS_ID`. The 18-case
comparison above ran natively on Windows on the GB300 + RTX PRO 6000 DGX
Station (torch 2.16 cu135); the unit tests run in this PR's CI.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: any (the mixed-GPU path was checked on GB300 + RTX
PRO 6000)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none (the fork test needs a CUDA device)

## Reviewer Notes

- The cache is keyed on `(CUDA_VISIBLE_DEVICES, CUDA_DEVICE_ORDER)`.
- On hosts with two GPU models and no `PCI_BUS_ID` order, FlashInfer may
build an extra architecture before CUDA is initialized, and cuTile or
the kda CuTe DSL kernels are turned off if any GPU lacks support.
Setting `CUDA_DEVICE_ORDER=PCI_BUS_ID` or UUIDs in
`CUDA_VISIBLE_DEVICES` gives exact per-device answers there. Import
never initializes CUDA.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Repeated GPU capability checks can reuse cached, non-empty results
when the visible-device setting and CUDA device order are unchanged.
Empty results are checked again.
* **Bug Fixes**
* GPU capability detection now accounts for uncertainty in NVML and CUDA
device ordering, checking all potentially selected GPUs when needed.
* CuTe availability checks now verify supported architectures across
candidate GPUs, including cases where device ordering cannot be
determined.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Jonathan Dierksen <jdierksen@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [66dddf8](https://github.com/flashinfer-ai/flashinfer/commit/66dddf8a5904a7d2d2543fefb0e35ce553156eb4)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-10T00:00:28Z
- **提交信息**: fix(ci): raise the test runner's path cap so multi-GPU shards fit (#10641)

## 📌 Description

Raises the unit-test runner's test-path cap so the multi-GPU shards can
start.

`collapse_test_paths` raises `RunnerStateError: too many test paths (N);
maximum is 16` when a scope names more than `MAX_TEST_PATHS = 16` paths.
Since #10245 the multi-GPU lanes select tests by declared
`gpu_resources`, and each shard receives its declared files through
`TEST_PATH`. On current main 166 files declare multi-GPU tests, so a
shard of about 40 files stops before any test runs. Shards 1 to 3 of
every multi-GPU lane failed this way on 0.7.8rc1.

This sets `MAX_TEST_PATHS` to 256, above the number of declaring files,
so any partition fits. The cap stays as a guard against a runaway scope.

The experimental-scope check for PR comments keeps its limit of 16. The
check used to assert that its cap equals the runner's; it now asserts
that it does not exceed the runner's, so a scope it accepts still cannot
die inside sharding.

## 🔍 Related Issues

Follow-up to #10245. The other multi-GPU failure reported on 0.7.8rc1
(`BI multi qualification failed with exit 1` from
`tests/moe_ep/qualify_batch_invariant.py`) is a different problem and is
not addressed here.

## 🧪 Tests

- Reproduced on main with the runner's plan mode: `unit_test_runner.py
plan --gpu-mode multi --test-path <42 declared files>` ends with
`RunnerStateError: too many test paths (42); maximum is 16`. With this
change the same command passes the path check.
- Added tests for the cap boundary (`MAX_TEST_PATHS` paths accepted, one
more rejected) and for a partition-size lower bound.
- `tests/infra/test_sharding/test_runner_cli.py` and
`test_test_path_scope.py`: 96 passed. `experimental_test_scope.py
--selftest` passes.
- Not run: a real multi-GPU lane. The shard file lists are built by the
CI definitions, which I could not read, so the 42-file figure is an even
four-way split of the 166 declared files, not the measured shard size.

## Reviewer Notes

If the shard lists can exceed 256 entries, passing directories or
lifting the cap further would be needed.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* The test runner now accepts up to 256 unique test paths, supporting
larger test partitions.
* Validation now accepts a runner limit higher than the configured
maximum while still rejecting limits that are too low.
* **Tests**
* Added coverage for the test-path limit and multi-GPU partition
requirements.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4884
- **最后更新**: 2026-12-10T07:34:00Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35086
- **最后更新**: 2026-12-11T11:15:27Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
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


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13487
- **最后更新**: 2026-12-11T07:27:14Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 2
- **主要提交者**: Zhongjie Duan, Hong Zhang

## AI分析总结

# DiffSynth-Studio 昨日提交分析（1/1 批，共 4 条提交）

## 1. 主要更新类型

本次提交以**功能新增**和**重构优化**为主，辅以**文档更新**，整体聚焦于两个方向：Vidu-S3 模型的深度优化与新模型（Ideogram-4.6）的支持。

## 2. 关键变更点及其与项目方向的关系

- **Vidu-S3 重构与优化（#1893）**：这是本次最核心的变更。对 Vidu-S3 进行了系统性重构，包括参考输入的精化、无损剪枝（pruned）版本支持、KV-cache 压缩集成、以及 EntroPack 量化模型的接入。默认禁用预取（prefetch）以平衡性能与资源占用。这直接服务于 DiffSynth 作为**统一多模态生成平台**的定位——持续降低主流视频生成模型的推理门槛。

- **剪枝+量化模型发布公告（#1894）**：正式宣布 Vidu-S3 的无损剪枝与 EntroPack 量化 checkpoint，配合 KV-cache 压缩，将 10 秒 Avatar/Editing 示例的推理 VRAM 需求降至最低 **12 GB**，且生成速度快于原始权重。这是 README 中强调的低资源高效推理理念的直接落地。

- **示例脚本对齐已发布配置（#1895）**：将推理和低显存示例与已发布的 EntroPack 包对齐——24G 场景使用 `avatar_mini_int8_6.5bpp`，12G 场景使用 `4bpp + KV compression`，低显存变体仅在磁盘卸载上有差异。这确保了文档/示例与实际发布产物的一致性。

- **Ideogram-4.6 支持（#1892）**：新增对 Ideogram-4.6 文生图模型的支持，扩展了 DiffSynth 的模型覆盖范围，体现了项目**持续跟进前沿模型**的策略。

## 3. 对项目的影响和潜在意义

- **大幅降低使用门槛**：12 GB VRAM 即可运行完整的 10 秒视频生成示例，使消费级显卡（如 RTX 4080/4090）用户也能获得完整的 Avatar/Editing 体验，显著扩大用户群。
- **量化-剪枝-KV压缩三管齐下**：形成了一套完整的推理优化链路，为其他模型的类似优化提供了可复用的工程范式。
- **示例与发布产物严格对齐**：提升了项目的工程严谨性和用户体验，减少用户配置困惑。
- **新模型快速接入**：Ideogram-4.6 的支持表明团队具备快速跟进闭源/新发布模型的工程能力。

## 4. 值得关注的技术点

- **EntroPack 量化格式**（6.5bpp/4bpp 等比特率参数）：一种面向生成模型的高效量化方案，支持不同精度档位的灵活选择。
- **KV-cache 压缩**：在视频生成这种长序列场景中对显存的节省尤为关键，是 12 GB 目标达成的核心技术之一。
- **无损剪枝（losslessly pruned）**：声称在不损失质量的前提下移除冗余参数，值得验证其实际保真度。
- **磁盘卸载（disk offload）作为低显存变体的差异点**：反映了多级显存管理策略（GPU→CPU→磁盘）在大模型推理中的工程实践。

## 5. 对项目发展的整体影响

结合 README 中 DiffSynth-Studio 作为**统一扩散模型与多模态生成研究平台**的定位，这批提交表明项目正在从"模型接入与功能覆盖"阶段向"**深度推理优化与工程化打磨**"阶段演进。Vidu-S3 的三阶段提交（重构→发布公告→示例对齐）展现了成熟的开源发布流程；12 GB VRAM 门槛的突破与 Ideogram-4.6 的快速接入，则进一步巩固了项目在"让前沿生成模型触手可及"这一核心价值主张上的竞争力。整体来看，这些提交将推动 DiffSynth-Studio 向更低门槛、更高质量、更广模型覆盖的方向持续发展，强化其在开源多模态生成生态中的影响力。

## 详细提交记录

### [bdb9d4f](https://github.com/modelscope/DiffSynth-Studio/commit/bdb9d4fd06683357c93a3b1b6ef0f7cac287329e)

- **作者**: Hong Zhang
- **时间**: 2026-12-10T14:00:49Z
- **提交信息**: Update Vidu-S3 Avatar EntroPack examples to published 6.5bpp/12G configs (#1895)

Align the inference and low-VRAM example scripts with the published
EntroPack packages: 24G case uses avatar_mini_int8_6.5bpp, 12G case uses
4bpp + KV compression; low-VRAM variant differs only by disk offload.

### [23ebbb7](https://github.com/modelscope/DiffSynth-Studio/commit/23ebbb7e58f65d97527204faa20c5f37ab2abe22)

- **作者**: Hong Zhang
- **时间**: 2026-12-10T08:41:23Z
- **提交信息**: Add news: Vidu-S3 pruned + EntroPack quantized models with KV-cache c… (#1894)

* Add news: Vidu-S3 pruned + EntroPack quantized models with KV-cache compression

Announce the losslessly pruned and EntroPack-quantized Vidu-S3 checkpoints plus
KV-cache compression support, cutting inference VRAM to as low as 12 GB for the
full 10-second Avatar/Editing examples while generating faster than the
original weights.

* update vidu

### [6adc60d](https://github.com/modelscope/DiffSynth-Studio/commit/6adc60d4684d530c0f8593c6eb2d173e331d7a85)

- **作者**: Hong Zhang
- **时间**: 2026-12-10T07:59:49Z
- **提交信息**: Vidu-S3 refactor (#1893)

* refine vidu_s3

* refine reference inputs

* support refine only

* support vidu_s3_pruned

* support kvcache

* support kvcache

* optimize kvcache vidu

* update avatar example

* disable prefetch by default

* update silent example

* update examples

* update entropack model

### [8eeeb50](https://github.com/modelscope/DiffSynth-Studio/commit/8eeeb5076e98dc043d1201f77e1c3fe714d9a261)

- **作者**: Zhongjie Duan
- **时间**: 2026-12-10T06:55:42Z
- **提交信息**: support ideogram-4.6 (#1892)

* support ideogram-4.6

* refine code

* refine code

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39684
- **最后更新**: 2026-12-11T11:08:45Z

## 提交统计

- **昨日提交总数**: 106
- **提交者数量**: 60
- **主要提交者**: Mick, hmalgewatta, Kevin Mi

## AI分析总结

# SGLang 昨日提交总结（共 106 条）

## 一、主要更新类型
- **Bug 修复（约 40 条）**：占比最高，覆盖调度器、多模态、分布式、解耦推理、采样、KDA、MXFP4、NIXL、API 等核心模块。
- **性能优化（约 27 条）**：集中在 DSA/HALOps 内核、AMD ROCm（gfx942/gfx950/gfx1250）、MoE 与扩散模型路径，以及 NPU/CPU 加速。
- **功能新增（约 24 条）**：新模型支持（Ideogram 4.6、Ling-3.2 VLM、kimi-k3 等）、KVCR 分层缓存、训练-free looped transformer、版本化 PD 控制面、超节点共享。
- **CI/依赖（约 7 条）**：升级 Torch 2.15 + CUDA 13.4，Docker 镜像统一与 CI 稳定化。
- **文档/测试/重构（约 12 条）**：调度器与线性注意力重构、CPU cookbook 大量扩充、内核文档与契约测试加固。

## 二、关键变更点及项目方向
- **多硬件生态双线推进**：NVIDIA 侧有 tcgen05 内核、NVLink 词表并行 LM head、Marlin MoE 优化；AMD 侧大量 gfx950/ROCm 专属优化（DCP top-k、稀疏 MLA、Wan VAE 原生卷积）；另有 NPU（A3 MoE 融合、Engram 卸载）与 Intel CPU 配方批量落地，持续兑现多后端统一推理的承诺。
- **分层与跨节点 KV 缓存深化**：KVCR peer 提示获取 SWA/Mamba 状态、GLM5.3 的 L3 Mooncake 存储、DeepSeek-V4.1 HiCache 文档，把"跨节点共享 + 分层存储"推向成熟，支撑超长上下文与大规模集群经济性。
- **扩散模型扩展**：Ideogram 4.6、LTX-2 流式 DiT、Cache-DiT 修复与 AMD 扩散量化，表明项目正把图像/视频生成纳入统一框架。
- **调度器架构治理**：SchedulePolicy 拆分为独立 ranker 与 SchedulePlanner、RequestRetirer 统一回退、prefill 准入契约测试、拒绝 `ignore_eos` 二次分块请求，正确性与可测试性同步强化。
- **基础栈升级**：Torch 2.15 + CUDA 13.4 迁移配套 CI 固定版本、Dockerfile 合并、nightly 基准调整，属长期可维护性投资。

## 三、对项目的影响与潜在意义
- CUDA 13.4 基线迁移短期有兼容风险，但为 Blackwell/B300 铺路；fail-fast 恢复与 cu134 固定表明团队在积极稳定迁移后流水线。
- MoE LoRA 单 packed stage slab 显存削减，降低多租户 LoRA 服务成本。
- 训练-free looped transformer 零模型改动支持 GPT-OSS/Qwen 系列，展示推理时扩展的低成本落地路径。
- 负载上报（/v1/loads）与调度 admission 统一路径，提升生产环境可观测性与调度正确性。
- 核心调度与 KV 路径"修复 + 重构 + 测试"三管齐下，降低大规模部署的静默错误风险；AMD/NPU/CPU 三线并进扩大非 NVIDIA 生态可用性，利于厂商贡献回流。

## 四、值得关注的技术点
- **MXFP6/A6W4 在线 GEMM 量化**与 A6W4/INT8 MoE 融合内核，代表低比特后训练量化在推理侧落地。
- **RSI 插件热重载**：支持 kernel-agent 前向热更新，是 AI 辅助内核开发工作流的基础设施。
- **环境变量开关式优化**：`SGLANG_ROCM_MHA_V4`、`SGLANG_ROCM_VAE_NATIVE_CONV3D`、`SGLANG_USE_MLA_ABSORB_BF16` 等 opt-in 标志兼顾激进优化与稳定性。
- int64 token 偏移修复（layernorm_gated 等）预防长上下文溢出，属潜在重大隐患修复。
- FlashInfer batch-invariant 架构列表改为动态读取，减少上游依赖漂移；n>1 采样跨请求读图（CUDA IPC）与媒体错误串扰修复，提升并发隔离性。
- 大量提交署名 Claude/Gemini/Copilot，AI 辅助开发已深度嵌入贡献流程。

## 五、对项目发展的整体影响
SGLang 正从"单一 GPU 推理引擎"演进为"多硬件（NVIDIA/AMD/MLX/NPU/CPU）、多模态（LLM + 扩散）、多部署形态（单机 + PD 分离 + 路由）的统一推理平台"。CUDA 13.4 升级与 CI 稳定化夯实基础设施，DSA/HALOps 与 AMD gfx950 深度优化巩固性能领先，HiCache/KVCR 与超节点共享强化大规模集群能力，调度器重构与多模态隔离修复夯实正确性底座。项目由此进入"功能、性能与工程质量并重"的阶段，有助于吸引硬件厂商与企业用户进一步采用，强化其作为开源 LLM 推理框架的竞争地位。

## 详细提交记录

### [285fab5](https://github.com/sgl-project/sglang/commit/285fab5a1c4f3564f2d4d5b0261fa7aa1acbdeb1)

- **作者**: Mick
- **时间**: 2026-12-10T23:51:31Z
- **提交信息**: [Feat] diffusion/model: support ideogram 4.6 (#56757)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>

### [c969aeb](https://github.com/sgl-project/sglang/commit/c969aeb2551dee45455d48cedac386ee5ab75ca0)

- **作者**: em-dreyer
- **时间**: 2026-12-10T23:48:34Z
- **提交信息**: [CI] docker: Make docker/Dockerfile the CUDA 13.4 image and remove Dockerfile.cu134 (#55432)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>

### [3e9682c](https://github.com/sgl-project/sglang/commit/3e9682ce273451cd9c49036991e8d8d60562e204)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-10T23:47:14Z
- **提交信息**: [Perf] lora: Cut MoE LoRA workspace GPU memory with one packed stage slab per stream (#56518)

### [4190bed](https://github.com/sgl-project/sglang/commit/4190bed2f4e289162f0c4e25f9d6d5ce47c41fc9)

- **作者**: em-dreyer
- **时间**: 2026-12-10T23:33:48Z
- **提交信息**: [Fix] ci: Pin cu134 for the nightly kernel bench and drop the Torch 2.15 PR shims (#57116)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1279845](https://github.com/sgl-project/sglang/commit/12798451dad80d070032fcf625327d4f76a6f4fd)

- **作者**: em-dreyer
- **时间**: 2026-12-10T23:27:41Z
- **提交信息**: [Fix] ci: Restore fail-fast in the PR test workflows (#57115)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [67e6fd6](https://github.com/sgl-project/sglang/commit/67e6fd6d6ed2907606eef6df0887697c8160bc4c)

- **作者**: Rita Brugarolas
- **时间**: 2026-12-10T23:25:21Z
- **提交信息**: [Feat] [AMD] deepseek: Add SGLANG_USE_MLA_ABSORB_BF16 to keep MLA-absorb weights in BF16 (#31604)

Signed-off-by: Rita Brugarolas Brufau <rita.brugarolasbrufau@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: kk <43161300+kkHuang-amd@users.noreply.github.com>

### [6d64b2c](https://github.com/sgl-project/sglang/commit/6d64b2ca25df1dc6dc58f816b502a43504226d9c)

- **作者**: Shu Wang
- **时间**: 2026-12-10T23:21:38Z
- **提交信息**: [Feat] layers: training-free looped transformer (#54222)

Adds --training-free-loop, an inference-time implementation of training-free looped transformers (arXiv:2605.23872): a window of a frozen model's decoder layers is iterated K times with the paper's anchored damped-Euler update, through a looped layer list that make_layers returns, so listed models (GPT-OSS, Llama, Qwen2, Qwen3, Qwen3-MoE) loop without model-file changes.

### [882576b](https://github.com/sgl-project/sglang/commit/882576b31bd08a90182c8b7f0923c3a4cd9dd25d)

- **作者**: em-dreyer
- **时间**: 2026-12-10T23:18:03Z
- **提交信息**: [Chore] deps: Upgrade to Torch 2.15 and CUDA 13.4 (#51372)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Bingxu Chen <Bingxu.Chen@amd.com>
Co-authored-by: bingxche <195740905+bingxche@users.noreply.github.com>
Co-authored-by: Khoa Pham <khoa.pham@radixark.ai>
Co-authored-by: Shri Rajamanikandan Vasudevan <shrirajamanikandanv2000@gmail.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Inesh Reddy Chappidi <ineshreddy249@gmail.com>

### [2978140](https://github.com/sgl-project/sglang/commit/29781401fcfbd1d9969837e852219f8bdf19f82a)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T23:16:56Z
- **提交信息**: [Perf] dsa: Build the FlashIndexer gate at construction so HALOps warms up once (#57103)

### [a998c6c](https://github.com/sgl-project/sglang/commit/a998c6c9e1b072fbe4afd6df3df33524641d6010)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T23:09:42Z
- **提交信息**: [Perf] dsa: Retune HALOps prefill top-k thresholds from B300 timings (#57106)

### [a708d23](https://github.com/sgl-project/sglang/commit/a708d2396481429a70d537b4ed35a198c48d792b)

- **作者**: Yikai Zhang
- **时间**: 2026-12-10T23:07:07Z
- **提交信息**: [Fix] sampling: Import Self from typing_extensions for Python 3.10 (#55616)

### [68f8680](https://github.com/sgl-project/sglang/commit/68f86806ee0874aef73d2f6e7f36b37922acc701)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T22:59:51Z
- **提交信息**: [Perf] dsa: Estimate HALOps prefill top-k work over the rank's ShardQ rows (#57104)

### [5bdeb3e](https://github.com/sgl-project/sglang/commit/5bdeb3e512e57fac80a079dc9526f0db6df509f9)

- **作者**: 1eonyg
- **时间**: 2026-12-10T22:47:52Z
- **提交信息**: [Fix] sgl-router: Map render fingerprint mismatches to HTTP 409 (#55931)

### [a2aee14](https://github.com/sgl-project/sglang/commit/a2aee1455e255a5bdb710b00cf2489a051a9a5d5)

- **作者**: Tri Dao
- **时间**: 2026-12-10T22:47:35Z
- **提交信息**: [Fix] [AMD] test: Stub model_config_of in test_replayssm_spec_rejects_aiter_verify (#57096)

### [e93799b](https://github.com/sgl-project/sglang/commit/e93799b164620f647bb2675cfd01fe604959483c)

- **作者**: Kevin Mi
- **时间**: 2026-12-10T22:46:49Z
- **提交信息**: [Perf] [AMD] dsa: fold the DCP top-k localize-compact into the global select on gfx950 (#56537)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [17a9886](https://github.com/sgl-project/sglang/commit/17a988679c483edb4ec05848fa4d140c9a16a808)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T22:46:00Z
- **提交信息**: [Doc] kernels: State where the HALOps indexer top-k differs from the in-repo ops (#57102)

### [7cf4c30](https://github.com/sgl-project/sglang/commit/7cf4c3056b9d6553aaff391fcd0ed3335a28edf8)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T22:45:46Z
- **提交信息**: [Fix] [AMD] dsa: Pass hidden states on the ROCm fused-fp8 prefill graph path (#57101)

### [3eb140d](https://github.com/sgl-project/sglang/commit/3eb140dadaa6b70ccecf346183128f16e9e359e4)

- **作者**: Kevin Mi
- **时间**: 2026-12-10T22:45:33Z
- **提交信息**: [Perf] [AMD] dsa: Address gfx950 sparse MLA KV rows with 64-bit offsets (#56547)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8f56630](https://github.com/sgl-project/sglang/commit/8f566304961b8aa8480d037f94f06ce3ab1de3bd)

- **作者**: Khoa Pham
- **时间**: 2026-12-10T22:40:35Z
- **提交信息**: [Fix] kimi-k3: Bind LayerNorm-SP symmetric buffers at load and fall back to NCCL (#56850)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3092157](https://github.com/sgl-project/sglang/commit/3092157af1f8ffd0ddfa73288a3eaeba6e7bde42)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T22:35:40Z
- **提交信息**: [Refactor] scheduler: One admission path for ignore_eos requests, with a decode projection in place of the total check (#56979)

### [249df17](https://github.com/sgl-project/sglang/commit/249df173eac15813476a679f7c784f8b64ab984d)

- **作者**: jain-ria
- **时间**: 2026-12-10T21:43:14Z
- **提交信息**: [Fix] api.v1: Add option to use remaining context (#44123)

Signed-off-by: jain-ria <riajain@NVIDIA.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [ab7b96e](https://github.com/sgl-project/sglang/commit/ab7b96e111f63bc1d7023296a3fcc9952f5f85b4)

- **作者**: Banruo Liu
- **时间**: 2026-12-10T21:26:42Z
- **提交信息**: [Feat] pd: Speak a versioned control-plane wire format on NIXL (#55730)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: gemini-code-assist[bot] <176961590+gemini-code-assist[bot]@users.noreply.github.com>

### [ad696e4](https://github.com/sgl-project/sglang/commit/ad696e4279abf49308c0c580cc832230f4d7e9d0)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T21:10:05Z
- **提交信息**: [Fix] qsa: Seed q and relax atol in `test_qsa_fa3_paged_decode` (#57088)

### [4d7bf2a](https://github.com/sgl-project/sglang/commit/4d7bf2a5019cf50211ec78bf93a7bd297783898f)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-10T20:54:52Z
- **提交信息**: [Perf] [NVIDIA] gdn: Add SM100 tcgen05 kernel for ReplaySSM verify (#55046)

Co-authored-by: zcnrex <5534931+zcnrex@users.noreply.github.com>

### [616596f](https://github.com/sgl-project/sglang/commit/616596fc52e52f8ed76bd3727e66414e36eb1526)

- **作者**: Bingxu Chen
- **时间**: 2026-12-10T20:20:43Z
- **提交信息**: [CI] [AMD] nightly-benchmark: Run AgentX on even days and the fixed-length bench on odd days (#55894)

Co-authored-by: michaelzhang-ai <13900043+michaelzhang-ai@users.noreply.github.com>

### [25576be](https://github.com/sgl-project/sglang/commit/25576bea983d8d44d7837d14ab9fd6357de52755)

- **作者**: metamergebot
- **时间**: 2026-12-10T19:50:20Z
- **提交信息**: [Feat] load-report: Count a request as unreceived in /v1/loads from its /generate acceptance (#56901)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [a67e24c](https://github.com/sgl-project/sglang/commit/a67e24ca8ef288f853d007608237145ee5ef7984)

- **作者**: Fang Ru
- **时间**: 2026-12-10T19:30:32Z
- **提交信息**: [Feat] ernie55: Add FlashIndexer head selection and a HALOps prefill indexer top-k (#52590)

Co-authored-by: ckl117 <ckl117@163.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [9562cf5](https://github.com/sgl-project/sglang/commit/9562cf59e1fca4f5ae4ebddbc2063cf1a023ffb8)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-10T19:07:53Z
- **提交信息**: [Test] ling-3.2: Trim unit tests introduced in #52593 (#57056)

### [3603a5f](https://github.com/sgl-project/sglang/commit/3603a5f635ce91eb85de73bb6e5bf5857c8a8838)

- **作者**: Weiliang Liu
- **时间**: 2026-12-10T18:29:15Z
- **提交信息**: [Perf] lm_head: Add NVLink subgroup vocab-parallel LM head (#55025)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [eea6bea](https://github.com/sgl-project/sglang/commit/eea6bea82645bc0f4a930a87b3c5e9ecf852689c)

- **作者**: Yuhao Yang
- **时间**: 2026-12-10T18:06:16Z
- **提交信息**: [Fix] test: Set layer_group_size for BailingHybridConfig in KDA admission test (#57069)

### [2473643](https://github.com/sgl-project/sglang/commit/24736433542d690cd2e3a31de2b14b890324bc89)

- **作者**: Mick
- **时间**: 2026-12-10T15:40:50Z
- **提交信息**: [Perf] VLM: Stage large feature copies to host through pinned memory (#55550)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3051a62](https://github.com/sgl-project/sglang/commit/3051a62e879bc6935cae0ecadf0b1f2a70e159d1)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-10T15:34:07Z
- **提交信息**: [Feat] models: Support Ling-3.2 VLM with native MTP and DSpark (#52593)

### [d6e3b72](https://github.com/sgl-project/sglang/commit/d6e3b72242142d04abeb46d2a24835637466a9c5)

- **作者**: Mick
- **时间**: 2026-12-10T15:14:01Z
- **提交信息**: [Doc] mm: Clarify when VLM image preprocessing uses native CUDA kernels (#57038)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d72de41](https://github.com/sgl-project/sglang/commit/d72de41a25175ddcaa2b9dd439e4cc70dd838fb2)

- **作者**: Pawel Kowalski
- **时间**: 2026-12-10T15:03:58Z
- **提交信息**: [Fix] [AMD] mimo-v2.6: Enable MXFP4 on ROCm (#41573)

Co-authored-by: Pawel Kowalski <pawel.kowalski@silo.ai>
Co-authored-by: Pawel Kowalski <pbkowalski@users.noreply.github.com>

### [25f59b5](https://github.com/sgl-project/sglang/commit/25f59b577c202b76e054c1ca46e83c2e35ec5b3d)

- **作者**: ADonkey
- **时间**: 2026-12-10T13:52:19Z
- **提交信息**: [Fix] mxfp4: Honor gate/up layout and SwiGLU config in SM120 CUTLASS preprocessing (#53822)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [be2cd8a](https://github.com/sgl-project/sglang/commit/be2cd8ae4365f8999995b438254a4198195744ac)

- **作者**: Lee Nau
- **时间**: 2026-12-10T11:41:51Z
- **提交信息**: [Feat] flashinfer-autotune: Use the per-rank managed v2 stores across nodes (#56376)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [99b6dbf](https://github.com/sgl-project/sglang/commit/99b6dbf498d455f248d0373614f098ee089a7fa8)

- **作者**: Serge Panev
- **时间**: 2026-12-10T11:41:00Z
- **提交信息**: [Doc] cookbook: Use marlin MoE runner for Qwen3.6-35B-A3B NVFP4 on RTX Spark (#54858)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [30012a2](https://github.com/sgl-project/sglang/commit/30012a2e2423f4601334967802d2e49c5058cd13)

- **作者**: Cheng Wan
- **时间**: 2026-12-10T11:19:57Z
- **提交信息**: [Refactor] mem_cache: Match fused-draft sharing to target lifetimes (#56852)

### [39dd493](https://github.com/sgl-project/sglang/commit/39dd493094cf972c80971e5daf1a59caad4005a3)

- **作者**: Cheng Wan
- **时间**: 2026-12-10T11:19:29Z
- **提交信息**: [Refactor] linear-attn: Select verify writer rows by the commit's scratch source (#56861)

### [2d95a0a](https://github.com/sgl-project/sglang/commit/2d95a0ab3c1177c11f6dc57b08078a7b1ea6f9ec)

- **作者**: Cheng Wan
- **时间**: 2026-12-10T11:14:25Z
- **提交信息**: [Fix] kda: Reject state pools FlashInfer KDA cannot address (#56698)

### [897c8d0](https://github.com/sgl-project/sglang/commit/897c8d054c42a20b476c2052236d98e986c7e19b)

- **作者**: Shangming Cai
- **时间**: 2026-12-10T11:04:44Z
- **提交信息**: [Fix] checkpoint: Hold requests in the scheduler while the KV cache is released (#56332)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [35a67c1](https://github.com/sgl-project/sglang/commit/35a67c1c0ead4f5ef2d0469892db352b44ba48f2)

- **作者**: ZY Y
- **时间**: 2026-12-10T10:57:56Z
- **提交信息**: [Test] [NPU] npu: Only retain accuracy tests for the deepseek-v4-pro model and remove disabled off-CP/off-DSpark variants (#56955)

### [2491bea](https://github.com/sgl-project/sglang/commit/2491bea7e165326f0efd35e306669c5a43c0f99e)

- **作者**: jacky.cheng
- **时间**: 2026-12-10T10:47:53Z
- **提交信息**: [Perf] [AMD] diffusion: Run ROCm Wan VAE Conv3d as native BF16 conv3d behind SGLANG_ROCM_VAE_NATIVE_CONV3D (#53042)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [6b8d7ab](https://github.com/sgl-project/sglang/commit/6b8d7abc8f1e5cc96bb3f3a7c7393ff2fe8f7538)

- **作者**: jacky.cheng
- **时间**: 2026-12-10T10:46:34Z
- **提交信息**: [Perf] [AMD] diffusion: Route Wan BF16 head-dim-128 attention to MHA v4 on ROCm behind SGLANG_ROCM_MHA_V4 (#53047)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [77f9849](https://github.com/sgl-project/sglang/commit/77f984935df96dce290796c5e2419f6eb7ec583a)

- **作者**: jacky.cheng
- **时间**: 2026-12-10T10:45:13Z
- **提交信息**: [Perf] [AMD] diffusion: Add opt-in FP32 Triton LayerNorm scale/shift for Wan on ROCm behind SGLANG_ROCM_TRITON_NORM_SCALE_SHIFT (#53044)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7a7c0c7](https://github.com/sgl-project/sglang/commit/7a7c0c7140b8a95396b61606bd28632dbac94c48)

- **作者**: R0CKSTAR
- **时间**: 2026-12-10T10:19:52Z
- **提交信息**: [Fix] [MLX] tests: Set vocab size in runner fixtures (#56964)

### [9c329d9](https://github.com/sgl-project/sglang/commit/9c329d99891debb373ea4f11417ddd72fbd37b7b)

- **作者**: Ying Chen
- **时间**: 2026-12-10T10:12:13Z
- **提交信息**: [Fix] attention: Use int64 token offsets in layernorm_gated and fused_qk_rmsnorm_rope_gate (#47973)

Co-authored-by: Ying Chen <12763339+es94129@users.noreply.github.com>
Co-authored-by: Isaac <no-reply@databricks.com>

### [a9dfc02](https://github.com/sgl-project/sglang/commit/a9dfc0254f77ac8c8f92fdc9ad5458fbfaf8ccc8)

- **作者**: Bingxu Chen
- **时间**: 2026-12-10T09:56:35Z
- **提交信息**: [CI] [AMD] amd-ci: Print pip freeze in every job log (#55629)

### [57ef52f](https://github.com/sgl-project/sglang/commit/57ef52f8e43549df1e469b6df14a0be3a9d40b96)

- **作者**: Thomas Wang
- **时间**: 2026-12-10T09:44:28Z
- **提交信息**: [Doc] [AMD] cookbook: Align DeepSeek-V4.1-Flash MI355X AgentX with InferenceX #5503 (#56967)

### [762f164](https://github.com/sgl-project/sglang/commit/762f164919dced0afa6c57b29ca9b47cef711cce)

- **作者**: Jayden Yu
- **时间**: 2026-12-10T09:40:09Z
- **提交信息**: [Perf] [NVIDIA] moe: Reduce Marlin alignment launches for medium decode batches (#50718)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [fdcff39](https://github.com/sgl-project/sglang/commit/fdcff396d8f334ff5a7af9a33d2180e47d220f22)

- **作者**: Johnson
- **时间**: 2026-12-10T09:39:02Z
- **提交信息**: [Fix] [NVIDIA] gemm: Call quack gemm(out=) instead of the removed gemm_out (#55826)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>

### [244d4de](https://github.com/sgl-project/sglang/commit/244d4de92c48df68ec15619e368a2e54a799a25b)

- **作者**: zijiexia
- **时间**: 2026-12-10T09:38:54Z
- **提交信息**: [Fix] docker: Set SGLANG_RUST_BUILD_MODE=never in the cu134 runtime stage (#56419)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [0c8bab9](https://github.com/sgl-project/sglang/commit/0c8bab90cbd07aa9004a060681c54c91b2db11ea)

- **作者**: hmalgewatta
- **时间**: 2026-12-10T09:38:45Z
- **提交信息**: [Fix] diffusion/loader: Load safetensors onto out-of-tree devices (#55127)

### [2838562](https://github.com/sgl-project/sglang/commit/2838562eb55b445d8ee778330a2c66b9c2071335)

- **作者**: Jzz1943
- **时间**: 2026-12-10T09:38:35Z
- **提交信息**: [Fix] diffusion/cache: Propagate runtime CFG mode to Cache-DiT (#53536)

### [dae718e](https://github.com/sgl-project/sglang/commit/dae718efa0ed74ff9be82e1b540af5467b1c708a)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-10T09:38:26Z
- **提交信息**: [Fix] diffusion/ltx2: Stream the LTX-2 DiT in auto mode when it does not fit the GPU (#54062)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [223c101](https://github.com/sgl-project/sglang/commit/223c101b9fce9a211101b885d6b61c2e9908b3e2)

- **作者**: aryatsc
- **时间**: 2026-12-10T09:38:17Z
- **提交信息**: [Perf] [AMD] DFlash: draft split-KV sliding-window verify kernel (#46648)

Co-authored-by: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [09ea967](https://github.com/sgl-project/sglang/commit/09ea967c06ba24b96a2131291477125cc1aeb273)

- **作者**: Rumit Desai
- **时间**: 2026-12-10T09:37:25Z
- **提交信息**: [Fix] moe: Write the route-quant padded-rows flag only when it is set (#53607)

### [01d6e8e](https://github.com/sgl-project/sglang/commit/01d6e8e0657b9a4cfdd691d6af35665438dd6cfd)

- **作者**: Josh Hong
- **时间**: 2026-12-10T09:37:15Z
- **提交信息**: [Fix] responses: Reject malformed tool arguments in caller-supplied input (#55410)

### [f06f2e1](https://github.com/sgl-project/sglang/commit/f06f2e1cc81a3a0733c3f1e5bb51682a2cf72a6c)

- **作者**: Banruo Liu
- **时间**: 2026-12-10T09:25:32Z
- **提交信息**: [Refactor] pd: Parse NIXL legacy control messages into typed structs (#55733)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: gemini-code-assist[bot] <176961590+gemini-code-assist[bot]@users.noreply.github.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [b9c7e46](https://github.com/sgl-project/sglang/commit/b9c7e4658985284cf4dbc8106ee10f1ae154325d)

- **作者**: shun8686
- **时间**: 2026-12-10T09:21:52Z
- **提交信息**: [CI] npu: Add artifact relay for multimodal diffusion coverage data (#56984)

### [7b45c74](https://github.com/sgl-project/sglang/commit/7b45c744300d009291840da94a548e95303474b0)

- **作者**: Ziqi Fan
- **时间**: 2026-12-10T07:39:41Z
- **提交信息**: [Feat] hicache: KVCR fetch hinted SWA/Mamba state from KVCR peers (#56835)

Signed-off-by: Ziqi Fan <ziqif@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4014bb8](https://github.com/sgl-project/sglang/commit/4014bb8b69fd6d658b6ac0916703674f9dcbd37f)

- **作者**: Aleksi Vesanto
- **时间**: 2026-12-10T07:34:50Z
- **提交信息**: [Feat] [AMD] diffusion: Add MXFP6 and A6W4 online GEMM quantization (#48173)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [8cdbb83](https://github.com/sgl-project/sglang/commit/8cdbb83329b5fa6fed4e5c48cba7ecd8bd4adb1f)

- **作者**: Aleksi Vesanto
- **时间**: 2026-12-10T07:29:45Z
- **提交信息**: [Perf] [AMD] diffusion: Use the AITER one-sequence batch path on gfx942 (#47477)

### [e125a71](https://github.com/sgl-project/sglang/commit/e125a71a72b8348e14a9bcb8d5304613b18313a8)

- **作者**: Yichi Zhang
- **时间**: 2026-12-10T07:08:38Z
- **提交信息**: [Fix] cli: Call the Guide's renamed default-mode helper in the nightly launch test (#56893)

### [507aad9](https://github.com/sgl-project/sglang/commit/507aad966b3822ef1647077bf8a78281a8daaa70)

- **作者**: Zhangheng
- **时间**: 2026-12-10T06:47:06Z
- **提交信息**: [Feat] super_node_sharing: add UnifiedCacheLinker peer-sharing hooks, prefetch dedup fix, and supernode metadata plumbing (2/N) (#54622)

Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>
Co-authored-by: Zheng Duan <200704041+zhengd-nv@users.noreply.github.com>

### [14ed067](https://github.com/sgl-project/sglang/commit/14ed0673867ba757e52438b3f1c9420f6d490de6)

- **作者**: shun8686
- **时间**: 2026-12-10T06:16:10Z
- **提交信息**: [Test] [NPU] glm5.3: add HiCache L3 Mooncake storage to DCP and PCP accuracy cases (#56929)

### [85044f3](https://github.com/sgl-project/sglang/commit/85044f39ab04ae6a412eef8848c8b53f9e6bd5ab)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T06:15:00Z
- **提交信息**: [Fix] scheduler: Refuse a second chunked request on the `ignore_eos` admission path (#56937)

### [c00c79d](https://github.com/sgl-project/sglang/commit/c00c79d25e19610bc6a60c9b9727451d320226a0)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-10T05:42:56Z
- **提交信息**: [Perf] [AMD] dsa: Enable --enable-dsa-fp4-indexer on DCP1 for gfx950 (#53424)

### [05ee836](https://github.com/sgl-project/sglang/commit/05ee83667feb8776f527856e0a3ce98e95ac3762)

- **作者**: Lee Nau
- **时间**: 2026-12-10T05:33:02Z
- **提交信息**: [Refactor] batch-invariant: Read FlashInfer's batch-invariant arch lists instead of copying them (#56447)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3afaced](https://github.com/sgl-project/sglang/commit/3afacedfd3c7f054304063331d075392fd75507d)

- **作者**: HAI
- **时间**: 2026-12-10T05:00:33Z
- **提交信息**: [Chore] codeowners: Update CODEOWNERS (#56918)

### [3cb2ac5](https://github.com/sgl-project/sglang/commit/3cb2ac5a0e30ea717284830b6387572dd14738a3)

- **作者**: team-ai-agent
- **时间**: 2026-12-10T04:57:09Z
- **提交信息**: [Doc] [CPU] cookbook: add Intel Xeon CPU recipes for LLaDA-2.1, Intern-S2-Mobius, MiniCPM5-2B, and LFM3 (#56374)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [5c0343a](https://github.com/sgl-project/sglang/commit/5c0343a2ce0869701b5719b577655513bd229922)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-10T04:54:32Z
- **提交信息**: [Fix] spec/dflash: Serve the MHA draft KV ring on a CP-TP group-sharing PD prefill and turn it on by default (#56848)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [cec3a49](https://github.com/sgl-project/sglang/commit/cec3a490e1fc33f0ac67f6d06e706e6c3f9cfbc2)

- **作者**: Sidhartha Reddy Potu
- **时间**: 2026-12-10T04:50:34Z
- **提交信息**: [Fix] parser: Muse structured output frames the constrained answer (Muse Glimmer, Muse Spark Open) (#51173)

Signed-off-by: sid-rp <sidrp@meta.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d74498f](https://github.com/sgl-project/sglang/commit/d74498f80f7695be4a2c28c892c1c23718248574)

- **作者**: Bowen Wang
- **时间**: 2026-12-10T04:34:56Z
- **提交信息**: [Fix] mm: Stop n>1 samples from reading another request's image under CUDA IPC (#55252)

### [f6ee754](https://github.com/sgl-project/sglang/commit/f6ee7541a6402487bd578bb36a649586fdebb94b)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T04:34:04Z
- **提交信息**: [Test] scheduler: Make prefill admission contract tests fail when their rule breaks (#56915)

### [00c7f43](https://github.com/sgl-project/sglang/commit/00c7f4363f01d35dec1dd8ba3141713e175a7bdf)

- **作者**: team-ai-agent
- **时间**: 2026-12-10T04:21:08Z
- **提交信息**: [Doc] [CPU] cookbook: add Intel Xeon CPU recipes for Llama-3.1, Gemma-4, EmbeddingGemma2, and Ornith-1.0 (#56377)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [d62a635](https://github.com/sgl-project/sglang/commit/d62a6359cabad2b9041e15aae6e14e07b470b6fe)

- **作者**: kunluninsight
- **时间**: 2026-12-10T03:45:59Z
- **提交信息**: [Feat] simulator: Support DP in blocking mode (#56581)

Co-authored-by: zhouhaizhu.zhz <hz-zhou@qq.com>
Co-authored-by: Zhangheng <hzh0425@apache.org>

### [7321692](https://github.com/sgl-project/sglang/commit/732169252cbbecae0d67c56b7c2e82a732782e8b)

- **作者**: Kevin Mi
- **时间**: 2026-12-10T03:44:44Z
- **提交信息**: [Fix] dflash: Pick the Domino candidate pool with a stable sort (#56278)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [b56ba75](https://github.com/sgl-project/sglang/commit/b56ba7511a10e716ba82b1697bfd878ad0c04865)

- **作者**: shun8686
- **时间**: 2026-12-10T03:42:37Z
- **提交信息**: [CI] NPU: Publish covstub+coverage package to coverage/openlibing for the dashboard (#56880)

### [7124aec](https://github.com/sgl-project/sglang/commit/7124aecc88404f753f745c31487c7c609e70ca15)

- **作者**: Shangming Cai
- **时间**: 2026-12-10T03:19:45Z
- **提交信息**: [Fix] weight_cache: Match loads that read the same files whatever their format (#56853)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [85cd04f](https://github.com/sgl-project/sglang/commit/85cd04fee136fa25e83dd1a071deda3a140df897)

- **作者**: team-ai-agent
- **时间**: 2026-12-10T03:13:52Z
- **提交信息**: [Doc] [CPU] cookbook: Add Intel Xeon CPU recipes for FireRed-Image-Edit and Hunyuan3D-2 (#56375)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [6e79c06](https://github.com/sgl-project/sglang/commit/6e79c062efa22bb26dd39d8ee598960a12f1c247)

- **作者**: selene
- **时间**: 2026-12-10T03:13:48Z
- **提交信息**: [Doc] [Ascend] DeepSeek-V4.1: Update Mooncake PD tutorial and add HiCache setup (#54661)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [a23259c](https://github.com/sgl-project/sglang/commit/a23259ca4d10e5e9e2ac6a7ef801b92c93a15025)

- **作者**: em-dreyer
- **时间**: 2026-12-10T03:01:27Z
- **提交信息**: [Test] basic_perf: Raise the VLM flashinfer TTFT limit to clear its measured range (#56836)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [dbbf7df](https://github.com/sgl-project/sglang/commit/dbbf7dfa43d39fbc10ef3c3701d017c58ff0fa4a)

- **作者**: Thomas Wang
- **时间**: 2026-12-10T02:59:41Z
- **提交信息**: [Doc] cookbook: Guard AgentX snippet exports against file-level helpers (#56498)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [3e96653](https://github.com/sgl-project/sglang/commit/3e966530a8fdbe60585f36e6898be27d94546b28)

- **作者**: Peiqi Zhang
- **时间**: 2026-12-10T02:47:21Z
- **提交信息**: [Perf] [NPU] dsv4.1: Fuse clipped INT8 MoE activation on A3- #20 (#53474)

Co-authored-by: HEX1A0A <1a0ahex@gmail.com>
Co-authored-by: AndyLi429 <68410213+AndyLi429@users.noreply.github.com>
Co-authored-by: AndyLi429 <AndyLi429@noreply.gitcode.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [6be859d](https://github.com/sgl-project/sglang/commit/6be859d32c1420abd7b1e2e2c47a65243cd4ae23)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T02:44:02Z
- **提交信息**: [Refactor] scheduler: Split SchedulePolicy into per-policy rankers and SchedulePlanner (#51667)

### [de7d59f](https://github.com/sgl-project/sglang/commit/de7d59fc93fbb4411de99e0a072646f62f5e9640)

- **作者**: Yuhao Yang
- **时间**: 2026-12-10T02:42:38Z
- **提交信息**: [Feat] Step5: Add Step-5-Preview model support (#51282)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: yp19961009 <yp19961009@gmail.com>
Co-authored-by: Qiaolin Yu <liin1211@outlook.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Shuwen Wang <47200617+alphabetc1@users.noreply.github.com>
Co-authored-by: Thanhhao <31717833+thanhhao98@users.noreply.github.com>
Co-authored-by: Ke Bao <ispobaoke@gmail.com>
Co-authored-by: Hejian Sang <sanghj0923@gmail.com>
Co-authored-by: ybyang <10629930+whybeyoung@users.noreply.github.com>
Co-authored-by: ZhenWZ <zhenw064@gmail.com>
Co-authored-by: HZY-Wade <19858181030@163.com>
Co-authored-by: hzh0425 <hzh0425@apache.org>

### [2128395](https://github.com/sgl-project/sglang/commit/2128395fc9eb6a180253a9eb7645d0946daa7013)

- **作者**: Jinwei
- **时间**: 2026-12-10T02:35:05Z
- **提交信息**: [Feat] plugins: [RSI] Add opt-in forward hot reload for kernel-agent evaluation (#53817)

Co-authored-by: Yikai Zhang <74315354+Arist12@users.noreply.github.com>
Co-authored-by: Jin Pan <47354855+jhinpan@users.noreply.github.com>
Co-authored-by: Jin Pan <jin.pan@amd.com>
Co-authored-by: Xiao Sun <126995791+sunxxuns@users.noreply.github.com>
Co-authored-by: Jin Pan <jinpan12@amd.com>

### [371db3c](https://github.com/sgl-project/sglang/commit/371db3c1e15260ebc39ac9b74c71bf67fc28300d)

- **作者**: Mick
- **时间**: 2026-12-10T02:21:04Z
- **提交信息**: [Fix] VLM: Keep HF's CUDA path for images the exact resize does not cover (#56145)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Khoa Pham <khoa.pham@radixark.ai>

### [b0ae620](https://github.com/sgl-project/sglang/commit/b0ae620624c65f597ab9801d179d690c49023a7e)

- **作者**: YAMY
- **时间**: 2026-12-10T02:20:00Z
- **提交信息**: [Fix] distributed: Preserve the type of an empty object in the pyobj transports (#56603)

Co-authored-by: Claude <noreply@anthropic.com>

### [31607c5](https://github.com/sgl-project/sglang/commit/31607c51910d4ae83a972b5b3feb8e97ac078cbd)

- **作者**: Mick
- **时间**: 2026-12-10T02:18:51Z
- **提交信息**: [Fix] multimodal: Stop a request from failing with another request's media error (#56373)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c869218](https://github.com/sgl-project/sglang/commit/c869218db4cc895104d83fb3717c6916c088a0ff)

- **作者**: YAMY
- **时间**: 2026-12-10T02:18:18Z
- **提交信息**: [Fix] disaggregation: Keep MHA KV on its layers when prefill PP stages are uneven (#56590)

Co-authored-by: Claude <noreply@anthropic.com>

### [326799d](https://github.com/sgl-project/sglang/commit/326799dc73b2a45fec8630330e47f4f240c648b6)

- **作者**: Mick
- **时间**: 2026-12-10T02:15:15Z
- **提交信息**: [Perf] VLM: Keep resize_rgb tables on the device across calls (#56193)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [fc493fa](https://github.com/sgl-project/sglang/commit/fc493fa1950ecfe132094e10e86eff13456c7952)

- **作者**: YAMY
- **时间**: 2026-12-10T02:09:15Z
- **提交信息**: [Fix] [AMD] disaggregation: Reject mismatched QSA pending-ring layouts in MORI (#54413)

Co-authored-by: Claude <noreply@anthropic.com>

### [132f604](https://github.com/sgl-project/sglang/commit/132f604e2574f6abb638b6a2ada64731c9db41b9)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T02:06:55Z
- **提交信息**: [Chore] scheduler: Drop dead and defensive code in prefill admission and the prefill delayer (#56849)

### [d800c3c](https://github.com/sgl-project/sglang/commit/d800c3c2e5015a8956f84781ff63ed99e2de228f)

- **作者**: Yuwei An
- **时间**: 2026-12-10T01:37:14Z
- **提交信息**: [Feat] kernel_plugins: K3.1 sparse-verify binding and topk_v2 PDL entry trigger (#53968)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [ada3996](https://github.com/sgl-project/sglang/commit/ada39966f12c1cafc4c8d2160f4dfe7be7268191)

- **作者**: Jensen
- **时间**: 2026-12-10T01:26:41Z
- **提交信息**: [Fix] [NPU] moe: Require fused GMM1 when enabled for W4A8 and W8A8 experts (#56385)

Signed-off-by: xiedeyantu <czjourney@163.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [b3975ef](https://github.com/sgl-project/sglang/commit/b3975ef8a9209e215e6108dafc26ef720b85d297)

- **作者**: Jensen
- **时间**: 2026-12-10T01:26:36Z
- **提交信息**: [Feat] [NPU] engram: Support host offload for DeepSeek-V4.1 INT8 tables (#55257)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [886c17f](https://github.com/sgl-project/sglang/commit/886c17fe24d32481e0d4fae167041f82d0a974ec)

- **作者**: Khoa Pham
- **时间**: 2026-12-10T01:17:31Z
- **提交信息**: [Perf] trtllm_mla: Refresh decode and verify CUDA graph metadata inside the graph (#56601)

### [c44cb15](https://github.com/sgl-project/sglang/commit/c44cb15e3fb181a88394ce777c8800a4b2303e2c)

- **作者**: Cheng Wan
- **时间**: 2026-12-10T01:05:37Z
- **提交信息**: [Refactor] linear-attn: Resolve request units for verify scratch and select commit sources in one place (#56614)

### [93fb38b](https://github.com/sgl-project/sglang/commit/93fb38bc674f9cfc362973500908468fe867b056)

- **作者**: Mick
- **时间**: 2026-12-10T01:05:28Z
- **提交信息**: [Doc] cookbook: add cookbook for ideogram-4.6 (#56857)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [39c6a47](https://github.com/sgl-project/sglang/commit/39c6a47dc06730550c877a415afc28adb174db14)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-10T01:02:38Z
- **提交信息**: [Refactor] scheduler: Retract through RequestRetirer.retract (#49855)

### [3301c96](https://github.com/sgl-project/sglang/commit/3301c96ed04a498b2187a1f87827075b5ffffc6e)

- **作者**: db-ol
- **时间**: 2026-12-10T00:53:56Z
- **提交信息**: [CI] permissions: Grant db-ol CI permissions (#56574)

### [d97c4b8](https://github.com/sgl-project/sglang/commit/d97c4b8f7fe3eca19e75a01b88366eb753a1d3c2)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-10T00:20:15Z
- **提交信息**: [Feat] paged-experts: Support the Qwen4 NEXTN draft (#55682)

Co-authored-by: BBuf <1182563586@qq.com>

### [3079fec](https://github.com/sgl-project/sglang/commit/3079fec2148f0d1c867066f50ec2b6f61c894a6a)

- **作者**: em-dreyer
- **时间**: 2026-12-10T00:16:07Z
- **提交信息**: [CI] docker: Build the blackwell CI image for amd64 as well as arm64 (#56828)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1238600](https://github.com/sgl-project/sglang/commit/1238600b4dd2971812c9ca131cd535383935f206)

- **作者**: Kevin Mi
- **时间**: 2026-12-10T00:03:39Z
- **提交信息**: [Fix] [AMD] muse-spark: Serve Muse Spark on MI455X (gfx1250) without launch-script environment (#56564)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1316
- **最后更新**: 2026-12-11T06:10:07Z

## 提交统计

- **昨日提交总数**: 9
- **提交者数量**: 3
- **主要提交者**: DefTruth, Butterfingrz, cflin27

## AI分析总结

# cache-dit 昨日提交分析

## 1. 主要更新类型

- **Bug 修复**（5 个）：量化 + 张量并行下 AdaLN 权重放置、no_grad 泄漏、行级 FP8 量化
- **功能新增**（2 个）：Ascend 多 NPU 本地启动、MindIE-SD W8A8 单 NPU Ray 支持
- **重构**（1 个）：block adapters 按模型系列拆分模块
- **文档更新**（穿插于各提交中，含 typo 修复）

## 2. 关键变更点及与项目方向的关系

- **量化与 CPU offload 的交叉修复**是本批核心。cache-dit 的四大卖点（Cache、Parallelism、Quantization、CPU Offload）在此交汇出多个缺陷：TP 下 DTensor adaln_proj 被错误跳过导致显存浪费（45df9b0）；量化张量子类被 `.data` 重写破坏（ee6fff9）；adaln_online 预计算在 no_grad 外保留已驻留权重（5c0998c）。修复均采用原生 `module.to(device)` 和子树移动，保证 TorchAO/bitsandbytes/DTensor 完整性——这直接服务于"PyTorch 原生推理引擎"的定位。
- **硬件生态扩展**：Ascend NPU 多卡启动（bd49a5c）与 MindIE-SD W8A8（a1f791c）表明项目正在向国产加速卡延伸，扩大部署场景。
- **quantize 提交**（ac073c8）扩展了 NVFP4 的 local-shard 路径到 float8_per_row，使 TP 下行级量化不再退化为 per-tensor，是量化+并行组合能力的实质增强。
- **重构**（291f060）将 2427 行单文件的 78 个 adapter 拆为 51 个按模型系列组织的模块，注册顺序语义被严格保持并用注册表快照、e2e 位级一致验证，为后续模型接入降低门槛。

## 3. 对项目的影响和潜在意义

- 量化 + TP + offload 组合场景的正确性和显存占用得到修复，多卡量化推理从此可靠，这对用户以低精度+并行方式运行 DiT 是关键可用性提升。
- Ascend 支持降低了国产硬件使用门槛，有助于扩大用户群。
- adapters 拆分让新模型接入的代码定位从"在巨型文件中搜索"变为"打开对应系列文件"，配合文档/skill 同步更新，改善了项目可维护性和贡献者体验。

## 4. 值得关注的技术点

- **子树移动代替 `.data` 重写**：尊重量化张量子类的自定义布局，是处理混合精度参数的正确姿势。
- **`torch.cuda.empty_cache()` 在停车后调用**：将分配器段归还 CUDA，避免 offload 后显存碎片。
- **`torch.no_grad` 包裹预计算 + detach 断言测试**：防止缓存张量隐式持有权重计算图。
- **注册顺序即分发语义**：拆分时保持 prefix-shadowing 链在单一系列内，用 407 个探针分发验证等价性，重构手法严谨。
- **float8_per_row 的 DTensor 限制**（`_scaled_mm` 要求 `b.stride(0)==1`）：行级 FP8 与 DTensor 不兼容，需本地化分片后量化。

## 5. 对项目发展的影响

结合 README 定位（PyTorch 原生、兼顾缓存/并行/量化/offload 的 DiT 推理引擎），这批提交体现了"能力组合成熟化"的阶段特征：单一特性已可用，但特性叠加时暴露的交互缺陷正在被系统性修复，使量化+并行+offload 的全栈组合真正可用。同时向 Ascend 延伸和 adapter 模块化重构，分别从硬件生态和代码架构两端为项目的规模化发展铺路，整体上增强了项目的生产就绪度和社区贡献友好度。

## 详细提交记录

### [810a369](https://github.com/vipshop/cache-dit/commit/810a369014c7146d6e99a258ccf4242c03a291cd)

- **作者**: Butterfingrz
- **时间**: 2026-12-10T17:58:06Z
- **提交信息**: docs(offload): clarify adaln_online TP host parking and quantized placement

Note in docs/user_guide/OFFLOAD.md that under tp=2, adaln_host keeps
sharded AdaLN tables resident while adaln_online parks them on host
and skips loading adaln_proj up front when quantized.

Signed-off-by: 13524387014@163.com

### [ee6fff9](https://github.com/vipshop/cache-dit/commit/ee6fff944ec48fa9cc74b5815a5c51b7927ce76f)

- **作者**: Butterfingrz
- **时间**: 2026-12-10T17:58:06Z
- **提交信息**: fix(offload): move adaln_online transformers by subtree to skip adaln_proj

Rewrite _move_to_device_without_adaln to move non-adaln_proj subtrees
with native nn.Module.to(device) instead of leaf parameter.data
rewrites, keeping quantized tensor subclasses (e.g. TorchAO
Float8Tensor, bitsandbytes) and DTensors intact. Always use it for
adaln_online transformers in maybe_adaln_host_residency so quantized
runs do not pull adaln_proj onto GPU up front.

Add regressions for quantized/TP adaln_online placement and TorchAO
Float8Tensor CUDA forward after subtree movement.

Signed-off-by: 13524387014@163.com

### [45df9b0](https://github.com/vipshop/cache-dit/commit/45df9b0fadf2066d97ea6a7772ca7e74a3e1b6c8)

- **作者**: Butterfingrz
- **时间**: 2026-12-10T17:58:06Z
- **提交信息**: fix(offload): park TP DTensor adaln_proj weights on host and release CUDA cache

Remove the DTensor skip in install_adaln_plan_cache so tensor-parallel
adaln_proj shards park on host via native module.to(park_device), and
call torch.cuda.empty_cache() once when parking off CUDA so allocator
segments are returned before subsequent allocations.

Add a CUDA regression covering ColwiseParallel DTensor CPU parking,
cache hits, and cache-miss recomputation.

Signed-off-by: 13524387014@163.com

### [5c0998c](https://github.com/vipshop/cache-dit/commit/5c0998c7f33b170cf2d03e1daff9f748ca73eb5f)

- **作者**: Butterfingrz
- **时间**: 2026-12-10T17:57:39Z
- **提交信息**: fix(offload): run adaln_online plan precomputation under torch.no_grad

Wrap adaln_plan_tembeddings, install_adaln_plan_cache precomputation,
and cache-miss recomputation in torch.no_grad() so callers outside a
no_grad context (such as src/cache_dit/cli/optimize.py) do not retain
saved CUDA weights through cached AdaLN plan tensors after parking.

Add detachment assertions for precomputed embeddings, cache hits, and
cache misses in tests/api/test_minimax_h3_adaln_plan.py.

Signed-off-by: 13524387014@163.com

### [bd49a5c](https://github.com/vipshop/cache-dit/commit/bd49a5c86315fc19ff39f275b0d51479b189d0d8)

- **作者**: cflin27
- **时间**: 2026-12-10T09:11:54Z
- **提交信息**: feat(cli): support local multi-NPU launch on Ascend (#1499)

* feat(cli): support local multi-NPU launch on Ascend

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs(cli): clarify Ascend rank and visibility mapping

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs(ascend): describe container-local device selectors

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs(ascend): use working attention in Ulysses examples

Signed-off-by: cflin27 <cflin27@gmail.com>

---------

Signed-off-by: cflin27 <cflin27@gmail.com>

### [ac073c8](https://github.com/vipshop/cache-dit/commit/ac073c88207ef8ec13357fdedc017b4278bb32f3)

- **作者**: DefTruth
- **时间**: 2026-12-10T06:43:37Z
- **提交信息**: fix(quantize): support torchao float8_per_row under tensor parallelism (#1498)

TP leaves DTensor weights behind, and TorchAO's per-row FP8 inference
tensor subclasses cannot be sharded by DTensor (torch._scaled_mm rejects
the rowwise weight layout with "Expected b.stride(0) == 1"), so rowwise
layers used to fall back to per-tensor quantization.

Extend the NVFP4 local-shard path to float8_per_row: replace sharded
linears with contiguous per-rank shards before QuantizeAOContext.from_config
so _prepare_extra_layers_info observes _cache_dit_requantize_shards and
skips the per-tensor fallback / exclude for rowwise layers. The gate now
covers quant_type plus precision_plan values, and only nn.Linear modules
with DTensor weights.

Modules with recorded TP style flags (transformers) are always eligible;
flagless modules (text encoders, native torch TP) keep float8_per_row on
the per-tensor fallback, while NVFP4 -- which has no fallback -- keeps its
legacy unconditional auto-localize. The flag is cleared right after
from_config so a failure partway through quantization cannot leak stale
local-shard state into a later call.

Tests: two-rank quantize_ao checks for per_row (localized + quantized
weights, rowwise all-reduce and colwise shard values vs bf16 references)
and a flagless NVFP4 auto-localize guard.

### [851bb4a](https://github.com/vipshop/cache-dit/commit/851bb4a1bab62a79d98de739f8ae45eb60d87acc)

- **作者**: DefTruth
- **时间**: 2026-12-10T05:28:49Z
- **提交信息**: fix typo

### [a1f791c](https://github.com/vipshop/cache-dit/commit/a1f791ce7b07528b31d9c5a2bc0399a39c5e67fb)

- **作者**: cflin27
- **时间**: 2026-12-10T02:58:41Z
- **提交信息**: feat(serve): enable MindIE-SD W8A8 on single-NPU Ascend Ray (#1494)

* feat(serve): enable MindIE-SD W8A8 on single-NPU Ray workers

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs(serve): spell out initial W8A8 transfer scope

Signed-off-by: cflin27 <cflin27@gmail.com>

* style(cli): format Ray device help for YAPF

Signed-off-by: cflin27 <cflin27@gmail.com>

---------

Signed-off-by: cflin27 <cflin27@gmail.com>

### [291f060](https://github.com/vipshop/cache-dit/commit/291f060b894b2f405295a246bcea7fb1a9311232)

- **作者**: DefTruth
- **时间**: 2026-12-10T02:02:18Z
- **提交信息**: refactor(caching): split block adapters into per-model-series modules (#1496)

* refactor(caching): split block adapters into per-model-series modules

The 2427-line adapters.py held 78 adapter functions (81 registrations) for
all supported models. Split it into caching/block_adapters/model_adapters/,
one module per model series (51 files) plus common.py (_relaxed_assert /
_default_call_float) and an __init__ importing every series module in
registration order.

Registration order is semantics: BlockAdapterRegister dispatches on the
first matching class-name prefix. All 9 prefix-shadowing chains live inside
a single series, so grouping by series preserves dispatch exactly; the new
__init__ keeps each series' internal order and documents the chains.
Function bodies move verbatim; only in-package imports switch to relative
form one level deeper.

Verified: registry snapshot (81 prefixes / 82 functions / 407 probe
dispatches) identical after normalizing import lines; 64 package-level
names all resolve to model_adapters.*; flake8 F821/F401 clean; pytest
385 passed / 1 skipped (unchanged); FLUX.1-dev e2e bit-identical
(PSNR=inf / SSIM=1.0) for both plain and DBCache runs.

* docs(skills): point adapter references at model_adapters/

Follow-up to the adapters.py split: update SUPPORT_NEW_MODEL.md, the
cache-dit-model-integration skill (checklist, core-files table,
references; line-number anchors become symbol references) and the
cache-dit-downstream-compat diff_registry.py script, which now reads
registrations from either layout (legacy single file or the split
model_adapters/*.py modules), suppresses the expected legacy-path stderr
noise and fails loud (exit 2) on an unreadable revision.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98650
- **最后更新**: 2026-12-11T11:12:26Z

## 提交统计

- **昨日提交总数**: 100
- **提交者数量**: 73
- **主要提交者**: Jee Jee Li, Maxim Milakov, liuzhenwei

## AI分析总结

# vLLM 昨日提交分析（共 100 个提交）

## 一、主要更新类型
- **Bug 修复**占比最高（约 30%），覆盖调度、KV 传输与块管理、MoE、多模态、结构化输出、量化校验、分布式通信等模块。
- **性能优化**（约 30%）：MoE 推理、CUDA Graph、批不变性 BMM、投机解码、启动预热、GEMM 调优与内核融合。
- **CI/构建**（约 20%）：Intel XPU、AMD ROCm、DGX Spark 测试流水线加固与多硬件步骤细化。
- **功能新增与重构**：新模型与配方、LoRA 支持、Rust 前端迭代、少量接口抽象重构。

## 二、关键变更与项目方向
- **多硬件生态**：MI355、Strix Halo、R9700 的 CI 细化，FP8 MFMA 稀疏注意力与 UE8M0 scale 打包，Intel Arc Pro B70、NVIDIA Rubin（SM107-only 可编译）支持，直接服务"cheap serving for everyone"的跨平台普惠目标。
- **性能与量化前沿**：Qwen4Exp/Qwen3.5/Gemma 的 GEMM 调优、attention gating 与 block FP8 融合、MXFP4×BlockFP8 走 Humming 路径、TRT-LLM 与 MegaMoE 混合、MoNE 压缩专家执行、MXFP4/MXFP8 校验，兑现"fast and cheap"承诺。
- **P/D 分离与 KV 管理**：Mooncake 后端接口化、TENT 支持、连接器无关的 KV 校验和、KV offload 尾部排空与延迟测量、LMCache 修复、BlockPool Copy-on-Write 竞态修复，为 disaggregated 架构提供可插拔基础设施。
- **新能力落地**：LoRA 支持 Kimi K2.5/K2.6，新增 Gemma4、Qwen4、Inkling 2、Muse、ZAYA1.5 扩散、Kimi-K3.1-Pro GB300 等配方，Mamba/SSM 混合模型支持流水线并行。

## 三、项目影响
核心修复（同步 CoW 块追踪、DP 协调器就绪竞态、AsyncLLM 关闭语义、prompt embeddings 走 UVA 固定内存、无 chunked prefill 时拒绝不可调度 prompt）显著提升大规模生产部署的稳定性与正确性，从源头防止 OOM/挂起；启动预热、音频分块 CPU 开销削减、投机解码预算修正直接改善端到端延迟；orjson 换 meteorjson 体现供应链安全意识。整体围绕"easy, fast, cheap"三大承诺，项目处于功能广度与生产成熟度双线并进的稳定演进期。

## 四、值得关注的技术点
- **CuTe-DSL skinny GEMM** 扩展至 SM80 并规划 Qwen4，体现编译器级优化路线。
- **MRV2 CUDA Graph 分区预热**：以一次性启动成本换取稳定吞吐。
- **DSpark 投机解码在 DP 后同步预算**、排除无效 draft logits，修正分布式与投机解码交叉的接受率估计。
- **Rust 前端**密集迭代（工具调用对齐、指标记录、`auto` 模式、echo-only 采样修复），正从实验走向生产可用。
- **RuntimeDefault 配置**区分运行时与显式配置，改善配置语义。
- 大量提交由 Claude、Codex、Copilot、vllm-agent 等 **AI 代理协同署名**完成，反映开发流程 AI 化的显著趋势。

## 五、总结
这批提交延续了 vLLM 作为"易用、快速、廉价 LLM 服务"的核心定位：通过跨硬件 CI 与修复巩固"for everyone"的广度，在 MoE、量化、批不变性等深水区持续压低成本与延迟，并以大量 Bug 修复与 Rust 前端打磨夯实生产级可靠性，为 disaggregated 部署与新一代 GPU 过渡铺路，同时维持其主流 LLM 推理引擎的生态领先地位。

## 详细提交记录

### [2e0e628](https://github.com/vllm-project/vllm/commit/2e0e62803696a7efa91f23edf4963f08312ee621)

- **作者**: Ahsan Saghir
- **时间**: 2026-12-10T23:08:36Z
- **提交信息**: [ROCm][CI] Run seven MI355 2-GPU steps only on the csrc files they use (#71085)

Signed-off-by: Ahsan Saghir <ahsaghir@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [10ab3ab](https://github.com/vllm-project/vllm/commit/10ab3ab8936087972a7460a368b72554d69ab824)

- **作者**: Aarushi Jain
- **时间**: 2026-12-10T23:07:53Z
- **提交信息**: [CI][ROCm] Add nightly GPQA steps for Strix Halo and R9700 (#73448)

Signed-off-by: aarushjain29 <aarushi.jain2@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [db95b52](https://github.com/vllm-project/vllm/commit/db95b5286215701ecb79dc8fd38dfbe3bdb4e88a)

- **作者**: bzsuni
- **时间**: 2026-12-10T22:03:14Z
- **提交信息**: [Bugfix] Fix FlashInfer DCP with FP8 KV cache (#66770)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>
Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [f5c7d9f](https://github.com/vllm-project/vllm/commit/f5c7d9f1c95ec8d88cebdb446ca75c4013261ac6)

- **作者**: Aurelio
- **时间**: 2026-12-10T22:00:25Z
- **提交信息**: [Bugfix][Benchmark] Preserve structured prompts in custom JSONL datasets (#70276)

Signed-off-by: Aurelio <2531403873@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [88e2103](https://github.com/vllm-project/vllm/commit/88e210375ec5d9ec15e8f73c6b9d51ac8fa4a728)

- **作者**: Francesco Fusco
- **时间**: 2026-12-10T21:37:35Z
- **提交信息**: [Spec Decode] Exclude invalid draft logits from the acceptance estimator (#68199)

Signed-off-by: Francesco Fusco <ffu@zurich.ibm.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [53d0920](https://github.com/vllm-project/vllm/commit/53d09200ea09e82918fae07557484f9a5b70d421)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-10T21:01:02Z
- **提交信息**: [Rust Frontend] Fall back to the Python frontend for Mistral tokenizers under auto (#73338)

Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: Claude <noreply@anthropic.com>

### [7c6755e](https://github.com/vllm-project/vllm/commit/7c6755e473d4ec4e8368381fee50d5d7eae57c3b)

- **作者**: Kirill Bilchenko
- **时间**: 2026-12-10T20:52:02Z
- **提交信息**: [Quantization] Warn when online quantization targets match no layer (#72753)

Signed-off-by: Kirill Bilchenko <kirillbilchenko@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d0cd91a](https://github.com/vllm-project/vllm/commit/d0cd91ac4c8cf14542f49d31e2e62a0de4b8ea64)

- **作者**: Aarushi Jain
- **时间**: 2026-12-10T20:40:00Z
- **提交信息**: [ROCm][CI] Add Attention Kernels steps for Strix Halo and R9700 (#73171)

Signed-off-by: aarushjain29 <aarushi.jain2@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [9681182](https://github.com/vllm-project/vllm/commit/9681182045503daadfba9a0303097e16f40bb8ba)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-10T20:24:40Z
- **提交信息**: [Security] Replace orjson with meteorjson (#73410)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: Codex <codex@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [41b5017](https://github.com/vllm-project/vllm/commit/41b501724f62460ba16059586f86e7f0eabf1c1c)

- **作者**: Yifei Wang
- **时间**: 2026-12-10T20:11:35Z
- **提交信息**: [Bugfix][CI] Pass experts_cls in the Humming MXFP4 QAT activation test (#73452)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d128377](https://github.com/vllm-project/vllm/commit/d1283770fcb127240db5000b544d9165489e9dc7)

- **作者**: Thang Nguyen
- **时间**: 2026-12-10T19:41:22Z
- **提交信息**: [CI] Run test_dummy_maverick in a spawned process (#73416)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>

### [0a48cf7](https://github.com/vllm-project/vllm/commit/0a48cf7b82702a4393a705f8d42a1d9ae7b5eb93)

- **作者**: Misha Goin
- **时间**: 2026-12-10T19:39:39Z
- **提交信息**: [Performance] Ergo: run MXFP4xBlockFP8 experts with Humming on Hopper (#72928)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [31ee956](https://github.com/vllm-project/vllm/commit/31ee9563f47de4586b86bfc47be879b5d165ebd7)

- **作者**: Yifei Wang
- **时间**: 2026-12-10T18:36:44Z
- **提交信息**: [NIXL][PP] Allow Mamba/SSM hybrids under PP in pull mode (#71685)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3ec1978](https://github.com/vllm-project/vllm/commit/3ec1978cc1459ffc4df91d10fabdc77761fa509c)

- **作者**: Mirza Halilčević
- **时间**: 2026-12-10T18:08:46Z
- **提交信息**: [Bugfix][CI] Wait for KV checksum copies in test_kv_checksum_scheduler (#73399)

Signed-off-by: Mirza Halilcevic <mirza.halilcevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [088fc3a](https://github.com/vllm-project/vllm/commit/088fc3a3329e7341bec0eda474bb35fa0f02c16a)

- **作者**: Nick Hill
- **时间**: 2026-12-10T18:04:28Z
- **提交信息**: [Bugfix][Core] Read prompt embeddings from pinned host memory via UVA (#72685)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Luis Robaina <luis@protopia.ai>
Co-authored-by: Jennifer Cwagenberg <candiedcode@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [400090c](https://github.com/vllm-project/vllm/commit/400090cbf663e475825a9b662e325420c4b6e7b3)

- **作者**: mispa-ms
- **时间**: 2026-12-10T17:37:54Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-cbadf19, align with InferenceX#5466 (#73428)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [79dd9a8](https://github.com/vllm-project/vllm/commit/79dd9a88f7fc7bb3f658db1a3b9f1591565db55e)

- **作者**: qizixi
- **时间**: 2026-12-10T17:36:19Z
- **提交信息**: [Recipe] Add Zyphra/ZAYA1.5-8B-Diffusion (#73429)

Signed-off-by: zixi-qi <zixi@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [98477bf](https://github.com/vllm-project/vllm/commit/98477bfe6cca8e27e3f6fcb7da7ffeb39b0b5e10)

- **作者**: Martin Hickey
- **时间**: 2026-12-10T16:28:37Z
- **提交信息**: [Config] Add RuntimeDefault for config fields set at runtime (#72479)

Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>

### [07791e1](https://github.com/vllm-project/vllm/commit/07791e1530c673f3b11047c34060c1f9ee4092f0)

- **作者**: Mirza Halilčević
- **时间**: 2026-12-10T16:28:04Z
- **提交信息**: [Bugfix] Update Ergo MegaMoE to the new MXFP4 weight conversion signature (#73402)

Signed-off-by: Mirza Halilcevic <mirza.halilcevic@amd.com>

### [124981b](https://github.com/vllm-project/vllm/commit/124981bc1ae466dbabdb07939f7f4141ed2c04d8)

- **作者**: linitra24
- **时间**: 2026-12-10T16:01:56Z
- **提交信息**: [LoRA][Model] Enable LoRA for Kimi K2.5 and K2.6 (#73274)

Signed-off-by: linitra24 <renshuang.zhou@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a020393](https://github.com/vllm-project/vllm/commit/a020393152af8f4aa5a4d5c780aac65e60b6e02b)

- **作者**: Dundy Pasupuleti
- **时间**: 2026-12-10T15:58:27Z
- **提交信息**: [Bugfix][Structured Output] Fix outlines regex universal start state check (#69708)

Signed-off-by: Dundy Pasupuleti <dundysm@gmail.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>

### [7ef549b](https://github.com/vllm-project/vllm/commit/7ef549b974cb6ff0563a19db030176200b3df7f8)

- **作者**: that's cool
- **时间**: 2026-12-10T15:57:50Z
- **提交信息**: [Bugfix][Multimodal] Keep Kimi tool images in rendered call order (#71107)

Signed-off-by: liufangqi <34703664+liufangqi@users.noreply.github.com>
Co-authored-by: Codex <codex@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [35db97c](https://github.com/vllm-project/vllm/commit/35db97c58061c3e82766e25824d65f3856dc19f2)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-10T15:55:54Z
- **提交信息**: [CI][Test] Allow fp32 accumulation error in the block Hadamard product test (#73255)

Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b651ad4](https://github.com/vllm-project/vllm/commit/b651ad459283bec65950e7901269b4ebcb6f9563)

- **作者**: Srijan Keshri
- **时间**: 2026-12-10T15:54:24Z
- **提交信息**: [Bugfix][MoE] Allocate permute scratch buffers on the first reserve(0) (#69499)

Signed-off-by: Srijan Keshri <212402043+arcusbuilds@users.noreply.github.com>

### [e4d17f4](https://github.com/vllm-project/vllm/commit/e4d17f4cf3ad754f2e5a488f4f11169a474b67b8)

- **作者**: stefankoncarevic
- **时间**: 2026-12-10T15:34:57Z
- **提交信息**: [Bugfix] Fail in-flight requests from AsyncLLM.shutdown() instead of the cancelled output handler (#73157)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [e22196d](https://github.com/vllm-project/vllm/commit/e22196d83b43846b6b3aad1f1c3f510f5cf39754)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-10T15:17:01Z
- **提交信息**: [ROCm][MoE] Pack UE8M0 scales directly in Triton silu_mul_quant (#52979)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fd38cfa](https://github.com/vllm-project/vllm/commit/fd38cfaf1ca350857e94aa1a230782835e9d2d37)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-10T15:09:12Z
- **提交信息**: [ROCm] Add include/hipccl to the LMCache HIP build (#73270)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [831c631](https://github.com/vllm-project/vllm/commit/831c63196fdd6e9db44140de90d6226c7a8893ab)

- **作者**: sssqqeer
- **时间**: 2026-12-10T14:47:34Z
- **提交信息**: [KV Offload] Make ReqContext a frozen, call-scoped value (#70048)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4d8cfab](https://github.com/vllm-project/vllm/commit/4d8cfab15c5c9ef6d3f0ddb936752199ae1ab43b)

- **作者**: heewonlee-ai
- **时间**: 2026-12-10T14:45:36Z
- **提交信息**: [Perf][Qwen4Exp] Use the Triton HC up+gate-mix kernel on SM120 above 32 tokens (#73348)

Signed-off-by: heewonlee-ai <360129682+heewonlee-ai@users.noreply.github.com>
Co-authored-by: heewonlee-ai <360129682+heewonlee-ai@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [121823d](https://github.com/vllm-project/vllm/commit/121823da756cfbd9c949ed1cb79ca588029c029f)

- **作者**: stefankoncarevic
- **时间**: 2026-12-10T14:42:52Z
- **提交信息**: [ROCm] Use the file:// rendezvous again now that AITER accepts FileStore (#72799)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [35f3f3a](https://github.com/vllm-project/vllm/commit/35f3f3a02bc41d0e73b58a3e2f2550f8b32ec7c4)

- **作者**: stefankoncarevic
- **时间**: 2026-12-10T14:34:26Z
- **提交信息**: [CI] Encode the OmniEVIE prefix test requests separately so they run with the same batch shape (#73364)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [f1e0102](https://github.com/vllm-project/vllm/commit/f1e010219a6e33a5729f7a31ae7f473314f7abd6)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-10T14:32:41Z
- **提交信息**: [MM] Support mm_device_do_normalize for the InternVL family (#72703)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [4cdfa60](https://github.com/vllm-project/vllm/commit/4cdfa607fed7bd4d3b60f2593b18255023290686)

- **作者**: Rehan Khan
- **时间**: 2026-12-10T14:28:19Z
- **提交信息**: [MoE oracle][2/N] Move generic MXFP4 weight conversion onto the experts classes (#71619)

Signed-off-by: Rehan Khan <Rehan.Khan7@ibm.com>
Co-authored-by: IBM Bob <bob@ibm.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [355bd23](https://github.com/vllm-project/vllm/commit/355bd23731f3335a90f65a3fd133d664c94c4469)

- **作者**: schopde-nvidia
- **时间**: 2026-12-10T14:18:46Z
- **提交信息**: [Perf][Qwen] Fuse attention gating with block FP8 quantization (#72853)

Signed-off-by: schopde-nvidia <schopde@nvidia.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5bd642b](https://github.com/vllm-project/vllm/commit/5bd642bd42d7a1286abe5419dfa21695b8101a77)

- **作者**: zhihangwu
- **时间**: 2026-12-10T14:15:31Z
- **提交信息**: [Perf][Qwen3.5] Fuse dynamic per-token INT8 input quant into Gemma add-RMSNorm (#72990)

Signed-off-by: zhihangwu <747026782@qq.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bb6fca2](https://github.com/vllm-project/vllm/commit/bb6fca2c4fbddb830f90687833155e5ea5c2cf5d)

- **作者**: Bugen Zhao
- **时间**: 2026-12-10T14:08:24Z
- **提交信息**: [Rust Frontend] Locate malformed fields behind flattened request members (#73325)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e6ff681](https://github.com/vllm-project/vllm/commit/e6ff681e3857d39b0d317126d808ac198852f871)

- **作者**: Kishore Gunalan
- **时间**: 2026-12-10T13:23:57Z
- **提交信息**: [Bugfix][MoE][LoRA] Defer TritonExperts activation quant under DP without EP (#73244)

Signed-off-by: kishore.gunalan <kishore.sensei@gmail.com>

### [51fcbdc](https://github.com/vllm-project/vllm/commit/51fcbdc8c79eb99ba279144523718ea470b9f6dd)

- **作者**: Ylean
- **时间**: 2026-12-10T13:18:26Z
- **提交信息**: [Bugfix][Multimodal] Apply max_concurrent_reads to the Azure Blob transport (#72077)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [9685843](https://github.com/vllm-project/vllm/commit/96858438d88782acc0c8a671ee3b0d43746c1b34)

- **作者**: Bugen Zhao
- **时间**: 2026-12-10T13:17:47Z
- **提交信息**: [Rust Frontend] Record `vllm:request_render_duration_seconds` on the `/render` routes (#73311)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b3056a4](https://github.com/vllm-project/vllm/commit/b3056a4265ec1b97c67180265100191d9e015b75)

- **作者**: Bugen Zhao
- **时间**: 2026-12-10T13:06:43Z
- **提交信息**: [Rust Frontend] Run decision reads on the requested data parallel rank (#73312)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ff4ddca](https://github.com/vllm-project/vllm/commit/ff4ddcac3df2bfa301556b2daaf931954a0fcb55)

- **作者**: Bugen Zhao
- **时间**: 2026-12-10T13:06:05Z
- **提交信息**: [Rust Frontend] Refuse an answer constraint that needs calls without a tool grammar (#73313)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [799a97c](https://github.com/vllm-project/vllm/commit/799a97cd4c87fa5f56912f1505e89d946ecaef72)

- **作者**: Bugen Zhao
- **时间**: 2026-12-10T13:05:28Z
- **提交信息**: [Rust Frontend] Log each streamed delta under its request on a client disconnect (#73310)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5518b85](https://github.com/vllm-project/vllm/commit/5518b85794cd8c9c862479f9d4bc7045b4e6c5b9)

- **作者**: gitbisector
- **时间**: 2026-12-10T13:04:31Z
- **提交信息**: [Bugfix][Qwen4Exp] Pin the offloaded PLE table at its exact size (#59848)

Signed-off-by: git bisector <gitbisector@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [434cb8c](https://github.com/vllm-project/vllm/commit/434cb8cb91a717e3f45107f0aa0fb33bc212c31b)

- **作者**: Andrii Skliar
- **时间**: 2026-12-10T12:56:52Z
- **提交信息**: [Model Refactoring] Move Nemotron-H to vllm/models/nemotron_h/ (#72757)

Signed-off-by: ataghibakhsh <ataghibakhsh@nvidia.com>
Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: ataghibakhsh <ataghibakhsh@nvidia.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e6cb001](https://github.com/vllm-project/vllm/commit/e6cb0014d5d6295c3cd09dc73208b024e8937d7e)

- **作者**: JulienDarve
- **时间**: 2026-12-10T12:23:57Z
- **提交信息**: [Rust Frontend] Support pre-v11 Mistral tool calling with Python parity (#72919)

Signed-off-by: Julien Darve <jdarve@NVIDIA.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c7de798](https://github.com/vllm-project/vllm/commit/c7de798964f54111d5b4075d39d1c19be4b7d471)

- **作者**: CAICAIIs
- **时间**: 2026-12-10T12:15:40Z
- **提交信息**: [Mooncake] Route KV transfers through a backend interface and support TENT (#64486)

Signed-off-by: CAICAIIs <3360776475@qq.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2819718](https://github.com/vllm-project/vllm/commit/28197184769bbabedfc1502ec9f0c7b792de83c3)

- **作者**: xin jia
- **时间**: 2026-12-10T11:33:43Z
- **提交信息**: [Perf][Qwen4Exp] Add SM89 TP=1 skinny GEMM plans for Qwen4-35B-A3B (#73269)

Signed-off-by: ZincIon <1185911254@qq.com>

### [b49cdb3](https://github.com/vllm-project/vllm/commit/b49cdb3249a0bec68e584eaa93845204c4936676)

- **作者**: Hangrui Cao
- **时间**: 2026-12-10T11:17:03Z
- **提交信息**: [Kernel] Tune batch-invariant matmul configs for Gemma-4 on Hopper (#72989)

Signed-off-by: HangruiCao2000 <caohangrui2000@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [093d08a](https://github.com/vllm-project/vllm/commit/093d08a563e8e9f8ab248ff4e3155c1bbb6e938f)

- **作者**: JulienDarve
- **时间**: 2026-12-10T11:08:15Z
- **提交信息**: [Bugfix][Core] Wait for DP coordinator READY before registering on input sockets (#73196)

Signed-off-by: Julien Darve <jdarve@NVIDIA.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6486357](https://github.com/vllm-project/vllm/commit/648635726941981fa6343ed8e95f6174d240426e)

- **作者**: Ronald
- **时间**: 2026-12-10T11:04:46Z
- **提交信息**: [Bugfix][Distributed] Support generic PyTorch streams in PyNccl (#70504)

Signed-off-by: Ronald1995 <ronaldautomobile@163.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Antigravity <noreply@google.com>

### [39f7b0b](https://github.com/vllm-project/vllm/commit/39f7b0ba2983b422da546a79e728b67e3009d7b6)

- **作者**: bzsuni
- **时间**: 2026-12-10T10:35:55Z
- **提交信息**: [Bugfix][Rust Frontend] Track decision requests in server load (#73067)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [22e5fa6](https://github.com/vllm-project/vllm/commit/22e5fa613420adebfbde19c79d87d19cf94d928f)

- **作者**: Bugen Zhao
- **时间**: 2026-12-10T10:24:56Z
- **提交信息**: [Recipe] Drop `rust_frontend: unsupported` from Flint and ERNIE-5.5-Flash (#73336)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4e7be87](https://github.com/vllm-project/vllm/commit/4e7be8730d40c033318f88898623adc87382ed62)

- **作者**: evan7ang
- **时间**: 2026-12-10T10:16:06Z
- **提交信息**: [KV Offload] Default cpu hint lease ids to the request session id (#72608)

Signed-off-by: evan7ang <the404notrain@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [616e4b5](https://github.com/vllm-project/vllm/commit/616e4b53d314140b8068d5deb00fc2bce3224d5c)

- **作者**: Ankit Raj
- **时间**: 2026-12-10T10:15:37Z
- **提交信息**: [Bugfix][KV Offload] Measure tier store latency to completion, not to the next poll (#73152)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [974bded](https://github.com/vllm-project/vllm/commit/974bded893a932e06b62e25f64b61b079d642c52)

- **作者**: Devanshi Jain
- **时间**: 2026-12-10T09:13:02Z
- **提交信息**: [Bugfix][Inkling2] Defer same-step prefix hits on short-conv state (#70473)

### [fa947c1](https://github.com/vllm-project/vllm/commit/fa947c1c8b03e7d182e608f6bd21179052520fa3)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-10T08:55:25Z
- **提交信息**: [Bugfix][Core] Track unmaterialized blocks in BlockPool to prevent same-step CoW hazards (#69899)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Antigravity <noreply@google.com>

### [7d18398](https://github.com/vllm-project/vllm/commit/7d183981fead779192df8adab38af2e967500be4)

- **作者**: Mikko Tukiainen
- **时间**: 2026-12-10T08:37:53Z
- **提交信息**: [ROCm][Perf] QSA: run FP8 K/V sparse attention as FP8 MFMA on gfx942 and gfx950 (#69266)

Signed-off-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [d4167fa](https://github.com/vllm-project/vllm/commit/d4167fa44dcdf9d5ff0fb202b9aa8833172f1d92)

- **作者**: Aaron Hao
- **时间**: 2026-12-10T07:44:27Z
- **提交信息**: [Bugfix][Muse] Keep MegaMoE expert storage across direct weight reloads (#69037)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [49a5be3](https://github.com/vllm-project/vllm/commit/49a5be3bf036c0d8d67a986c8e092e58db31148b)

- **作者**: Shanshan Shen
- **时间**: 2026-12-10T07:44:02Z
- **提交信息**: [ROCm][Bugfix] Keep the amd-kernels serving transient free without the extensible KV cache (#71249)

Signed-off-by: shen-shanshan <467638484@qq.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [4866a2a](https://github.com/vllm-project/vllm/commit/4866a2afc47c08a8fa0164f7bc46d5a652ef585a)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-10T07:40:03Z
- **提交信息**: [XPU] Make the torch.cuda.Event shim a class so Event annotations evaluate (#72604)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [38e6a73](https://github.com/vllm-project/vllm/commit/38e6a73a76314a021c32560e33f332e95f78938d)

- **作者**: Jee Jee Li
- **时间**: 2026-12-10T07:37:38Z
- **提交信息**: [Perf][Model] Ergo: TRT-LLM MoE below 288 tokens, MegaMoE on the same MXFP4 weights above (#72649)

Signed-off-by: David Cheung <d7cheung@gmail.com>
Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: David Cheung <d7cheung@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a6d9a28](https://github.com/vllm-project/vllm/commit/a6d9a283e4ba779e57e50040fbec8650098ceed1)

- **作者**: xiangdong
- **时间**: 2026-12-10T07:35:17Z
- **提交信息**: [XPU][CI] Add retry for docker pull (#72963)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [07973b4](https://github.com/vllm-project/vllm/commit/07973b48b581b9f2d613bbd68e59f07d68911997)

- **作者**: Andrii Skliar
- **时间**: 2026-12-10T07:14:40Z
- **提交信息**: [Mamba] Add INT8/FP8 Mamba2 SSM cache dtypes for FlashInfer ReplaySSM (#52962)

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Signed-off-by: Rishi Puri <riship@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Harris Nover <249353502+hnover-nv@users.noreply.github.com>
Co-authored-by: Rishi Puri <riship@nvidia.com>

### [e46d291](https://github.com/vllm-project/vllm/commit/e46d2912c131184dae2c07671d2aef3f6d3fafe3)

- **作者**: Tony Lin
- **时间**: 2026-12-10T07:14:06Z
- **提交信息**: [CI] Fix decode inputs in DCP routed-expert comparisons (#73234)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [910d754](https://github.com/vllm-project/vllm/commit/910d7541d864bc0c637d19e4561fb54c2a25393b)

- **作者**: Alex Steiner
- **时间**: 2026-12-10T07:12:43Z
- **提交信息**: [Bugfix] Reject prompts that cannot be scheduled without chunked prefill (#61733)

Signed-off-by: pst2154 <6865592+pst2154@users.noreply.github.com>
Signed-off-by: vanshil shah <49670736+vanshilshah97@users.noreply.github.com>
Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: pst2154 <6865592+pst2154@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vanshil shah <49670736+vanshilshah97@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [76dcc99](https://github.com/vllm-project/vllm/commit/76dcc99ef9d0e01f8034e1bd9c4e8bcce2b77397)

- **作者**: Xiang Wang
- **时间**: 2026-12-10T07:10:02Z
- **提交信息**: [Bugfix][Multimodal] Validate per-item embedding sizes in chat merge (#72237)

Signed-off-by: xiang <xiang@tensoropera.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [f86cb49](https://github.com/vllm-project/vllm/commit/f86cb49c6333b7710268490fa09065af4ca4c224)

- **作者**: Hongyang Li
- **时间**: 2026-12-10T07:08:55Z
- **提交信息**: [KV Transfer] Connector-agnostic KV checksums for P/D disaggregation (#72296)

Signed-off-by: Hongyang Li <hylipeace@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: David Cheung <d7cheung@gmail.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [caa1f51](https://github.com/vllm-project/vllm/commit/caa1f515b05381754146a8a7db68a2012f903431)

- **作者**: brucechen-ux
- **时间**: 2026-12-10T07:07:50Z
- **提交信息**: [Perf][Batch Invariance] Optimize tiling and K-loop for batch-invariant BMM on CUDA (#69655)

Signed-off-by: Xinyuan Chen <fenchenxinyuan@foxmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [61b2048](https://github.com/vllm-project/vllm/commit/61b20482d41de3c4af71cd3dd073304a2a1cdd7e)

- **作者**: Xiang Wang
- **时间**: 2026-12-10T07:05:35Z
- **提交信息**: [EPD] Support Llama 4 image metadata-only inputs (#71322)

Signed-off-by: xiang <xiang@tensoropera.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [d6d5b94](https://github.com/vllm-project/vllm/commit/d6d5b9487fbaab7dece33605047f5c5cd1f9225a)

- **作者**: Louie Tsai
- **时间**: 2026-12-10T07:01:30Z
- **提交信息**: [Recipes Tool][XPU] Enable Intel Arc Pro B70 with extensible hardware detection backends and sweep tuning (#69091)

Signed-off-by: louie-tsai <louie.tsai@intel.com>

### [b6ff852](https://github.com/vllm-project/vllm/commit/b6ff8524606d4be4717880298c7301a5973285b6)

- **作者**: Yifan Qiao
- **时间**: 2026-12-10T06:51:51Z
- **提交信息**: [Recipe] Add MiniMax M3.1 MI355X UMBP SSD preset (#73195)

Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Signed-off-by: esmeetu <jasonailu87@gmail.com>
Co-authored-by: esmeetu <jasonailu87@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [61e0533](https://github.com/vllm-project/vllm/commit/61e0533230d6c911e04fb04d1b6a0f548c6eb221)

- **作者**: Ganesh R
- **时间**: 2026-12-10T06:49:43Z
- **提交信息**: [CPU] Honour a per-group weight in rms_norm (#69938)

Signed-off-by: Ganesh R <Ganesh.R@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2a25c62](https://github.com/vllm-project/vllm/commit/2a25c627d7b4fcc6a51aca2d7685d6d9bd78f5c2)

- **作者**: Tyler Michael Smith
- **时间**: 2026-12-10T06:33:44Z
- **提交信息**: [Build] Make SM107-only builds work on Rubin (#71444)

Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Lucas Wilkinson <LucasWilkinson@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9822878](https://github.com/vllm-project/vllm/commit/98228786898db18e68df0d6a3965e1e3ea333823)

- **作者**: Matvei Pashkovskii
- **时间**: 2026-12-10T06:29:59Z
- **提交信息**: [Recipe] Muse Spark Open: keep prefix caching on for AMD (#73273)

Signed-off-by: Matvei Pashkovskii <mpashkov@amd.com>

### [a7969e7](https://github.com/vllm-project/vllm/commit/a7969e711d0c399ab6e652d833873969d54ad5e4)

- **作者**: QAQtina
- **时间**: 2026-12-10T05:58:27Z
- **提交信息**: [Perf][Qwen4Exp] Enable CuTe-DSL skinny GEMM on SM80 and add Qwen4-35B-A3B plans (#73057)

Signed-off-by: QAQtina <jetament@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [efc5415](https://github.com/vllm-project/vllm/commit/efc54157f63d82573cf7b4c074e7ef7dd6d10fe4)

- **作者**: Hyunjune Kim
- **时间**: 2026-12-10T05:58:17Z
- **提交信息**: [ROCm][Bugfix] Fix mixed-ROCm import crash while preserving GPU profiling (#60911)

Signed-off-by: Hyunjune Kim <junekim1013@gmail.com>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f68b1cf](https://github.com/vllm-project/vllm/commit/f68b1cf74f8535c5bf1fa5a04a6baa81a918b7a7)

- **作者**: Bugen Zhao
- **时间**: 2026-12-10T05:43:42Z
- **提交信息**: [Rust Frontend] Add `VLLM_USE_RUST_FRONTEND=auto` to choose the frontend per configuration (#72401)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a2531b7](https://github.com/vllm-project/vllm/commit/a2531b7ec43b92cdfcde4ede06e450751902b7df)

- **作者**: Srijan Keshri
- **时间**: 2026-12-10T05:34:55Z
- **提交信息**: [Multimodal][CUDA Graph] Add encoder CUDA graph support for Llama-3.1-Nemotron-Nano-VL (#72039)

Signed-off-by: Srijan Keshri <srijankeshri007@gmail.com>

### [62d07cb](https://github.com/vllm-project/vllm/commit/62d07cb8a95d3b16230b15c46b060296a4270950)

- **作者**: Or Ozeri
- **时间**: 2026-12-10T05:13:20Z
- **提交信息**: [KV Offload] Drain a finished request's unstored tail (#71660)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9288f90](https://github.com/vllm-project/vllm/commit/9288f90b534519aa7c7dfc610dc8d5c5a11fc3b5)

- **作者**: Ylean
- **时间**: 2026-12-10T04:36:59Z
- **提交信息**: [Bugfix][Frontend] Stop reporting the internal sample of echo-only completions (#72965)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [9fa3476](https://github.com/vllm-project/vllm/commit/9fa347692974dab9e23cbaf64f5ae724993c72bd)

- **作者**: Maxim Milakov
- **时间**: 2026-12-10T04:29:36Z
- **提交信息**: [MoE] Support llm-compressor MoNE checkpoints with compact expert execution (#68147)

Signed-off-by: Kyle Sayers <kylesayrs@gmail.com>
Signed-off-by: <>
Co-authored-by: Kyle Sayers <kylesayrs@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mgoin <mgoin64@gmail.com>

### [198327e](https://github.com/vllm-project/vllm/commit/198327ec5a24368cfb03f0667bc181820d24c048)

- **作者**: Nils Matteson
- **时间**: 2026-12-10T03:58:36Z
- **提交信息**: [Perf][Startup] Warm up each MRV2 CUDA graph regime once (#71152)

Signed-off-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [302223b](https://github.com/vllm-project/vllm/commit/302223bbe527128fddd9d94552ebeb27e493ab85)

- **作者**: nitsingh2
- **时间**: 2026-12-10T03:52:25Z
- **提交信息**: [Bugfix][EC] Drop the P2P keep-alive once engine shutdown is requested (#72683)

Signed-off-by: Nitin Singh <nitin.singh@amd.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bb0f90d](https://github.com/vllm-project/vllm/commit/bb0f90db102dea4361349fca3dda05001853c4f5)

- **作者**: Yan Ma
- **时间**: 2026-12-10T03:43:51Z
- **提交信息**: [XPU][CI] Initialize checkpoint weights in the LiLiCorr loading test (#73043)

Signed-off-by: Yan Ma <yan.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [68e4ce2](https://github.com/vllm-project/vllm/commit/68e4ce2719f93b82d69eae718f98fc611a6b1167)

- **作者**: Thang Nguyen
- **时间**: 2026-12-10T03:39:09Z
- **提交信息**: [CI] Run DGX Spark smoke and GSM8K steps from repository root (#73193)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>

### [e3fd93c](https://github.com/vllm-project/vllm/commit/e3fd93ca17312c655fc8cdea560f22f44037385b)

- **作者**: Simon Danielsson
- **时间**: 2026-12-10T03:34:08Z
- **提交信息**: [Qwen4][ROCm] Remove torch.compile (#73162)

Signed-off-by: simondanielsson <simon.danielsson99@hotmail.com>

### [7d68d76](https://github.com/vllm-project/vllm/commit/7d68d76fe03be6fb6cf637b5d269471454e259f6)

- **作者**: Yicong Wang
- **时间**: 2026-12-10T03:09:02Z
- **提交信息**: [Perf][Spec Decode] Refill DSpark verification budget after DP sync (#70191)

Signed-off-by: wangyicong <wangyicong@bytedance.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2e18b62](https://github.com/vllm-project/vllm/commit/2e18b621389d71d890ddd939899c54bfa9c83485)

- **作者**: Misha Goin
- **时间**: 2026-12-10T02:48:20Z
- **提交信息**: [MoE][Quantization] MXFP4 oracle follow-ups: reject explicit MXFP8 on Hopper Humming, validate AutoRound act_bits (#73179)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [72f3833](https://github.com/vllm-project/vllm/commit/72f3833ff407419f1aa4f9c682037a74da017b15)

- **作者**: maobaolong
- **时间**: 2026-12-10T02:39:21Z
- **提交信息**: [Bugfix][KV Connector] Update LMCache MP connector imports (#72469)

Signed-off-by: baoloongmao <baoloongmao@tencent.com>

### [1167eee](https://github.com/vllm-project/vllm/commit/1167eee0190dee032b00c34d28e95af2961d2686)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-10T02:35:47Z
- **提交信息**: [Model] Gemma4: choose per-layer multimodal-prefix attention at construction (#71351)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4edfe1e](https://github.com/vllm-project/vllm/commit/4edfe1eb21945ba511264e20939179569245c064)

- **作者**: liuzhenwei
- **时间**: 2026-12-10T02:34:39Z
- **提交信息**: [XPU][CI] Enable NixlConnector integration test scripts on XPU (#72620)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a1c1b8a](https://github.com/vllm-project/vllm/commit/a1c1b8a0166baf6364a48a3df705a2cabd86bb70)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-10T02:23:12Z
- **提交信息**: [CI][XPU] Use platform block size in Mooncake packed MLA test config (#72971)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6a80b74](https://github.com/vllm-project/vllm/commit/6a80b7463115e204c2990a122ab9277beee1c6f2)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-10T01:30:22Z
- **提交信息**: [XPU] Honor explicit ViT attention backend for float32 (#73004)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>

### [58bf048](https://github.com/vllm-project/vllm/commit/58bf048dbfd2b551134a9ad24b605b2833cb54f7)

- **作者**: Yuedong Wu
- **时间**: 2026-12-10T01:16:49Z
- **提交信息**: [ROCm][AITER] Support in-place fused add RMSNorm (#70087)

Signed-off-by: Yuedong Wu <dwcn22@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [a33c7b8](https://github.com/vllm-project/vllm/commit/a33c7b825443b38e0ff6620b17906d65d3575850)

- **作者**: Yuedong Wu
- **时间**: 2026-12-10T01:16:35Z
- **提交信息**: [Bugfix][ROCm] Skip unavailable all-reduce fusion without AITER (#70085)

Signed-off-by: Yuedong Wu <dwcn22@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [25136c5](https://github.com/vllm-project/vllm/commit/25136c519ec1d8e535d5d7dfda0fbc9bdfe72aa1)

- **作者**: Aaron Hao
- **时间**: 2026-12-10T01:14:21Z
- **提交信息**: [Bugfix][Ergo] Update ErgoResidual coefficients in place on reload (#73175)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: NingLee <ning.lee@outlook.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [25d4c1c](https://github.com/vllm-project/vllm/commit/25d4c1ca096633674518c891332b1bc0fa04b82e)

- **作者**: Ekagra Ranjan
- **时间**: 2026-12-10T01:12:03Z
- **提交信息**: [Perf] Cut per-request CPU work in audio chunking and EncoderDecoderModelState (#73096)

Signed-off-by: Ekagra Ranjan <3116519+ekagra-ranjan@users.noreply.github.com>

### [487d786](https://github.com/vllm-project/vllm/commit/487d786fdcf238a9e0e46c8802ee4cb3e1178d26)

- **作者**: Aaron Hao
- **时间**: 2026-12-10T01:11:42Z
- **提交信息**: [Bugfix][DeepSeek] Don't report other EP ranks' experts as loaded (#72955)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [746f1a2](https://github.com/vllm-project/vllm/commit/746f1a256331ebea61f3fb075d589abbb102e245)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-10T01:01:05Z
- **提交信息**: [XPU][CI] Run Intel Examples step on k8s B70 runners (#73023)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a234281](https://github.com/vllm-project/vllm/commit/a234281b5030b1deb2ec46d09ccbf65c7b5fc5df)

- **作者**: Aaron Hao
- **时间**: 2026-12-10T00:40:47Z
- **提交信息**: [Model] Inkling 2: make weight updates reload directly (#73186)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-11
**监控日期**: 2026-12-10
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8286
- **最后更新**: 2026-12-11T10:59:36Z

## 提交统计

- **昨日提交总数**: 37
- **提交者数量**: 29
- **主要提交者**: Yueqian Lin, wtz2333, Sheng GAO

## AI分析总结

## vllm-omni 昨日提交分析（第 1/1 批，37 条）

### 1. 主要更新类型
- **CI/构建**：约 12 条，占最大比重，涵盖 Intel XPU、ROCm、Ascend、Buildkite 基线、Python 3.14 支持等。
- **性能优化**：约 10 条，集中在 Vidu-S3、MiniCPM-o、前端图像编码、CosyVoice3 流式 HiFT 等。
- **Bug 修复**：约 8 条，涉及 ERNIE-Image FP8、GLM-Image 噪声、NPU RoPE、语音解码限流等。
- **模型/功能新增**：约 6 条，包括 ABot-World 0.5 Iris、Kyutai AURA-1.3B、Vidu S3 实时流式交互、MiniCPM-o 语音打断等。
- **重构**：少量，如 streaming VAE 解码迁入 diffusion autoencoders、共享工具函数抽取。

### 2. 关键变更点与项目方向的关系
- **多硬件生态持续扩展**：Intel XPU CI 适配 vLLM v0.35.0、ROCm 验证 Qwen3-Omni AITER 与 Vidu S3 Mini、Ascend 上的 BF16 SwiGLU/RMSNorm+RoPE 融合等，直接服务于 README 所宣称的"让每个人都能轻松廉价地服务全模态模型"的普惠目标。
- **流式全模态体验深化**：MiniCPM-o 的语音打断（allow_speech_interruption）、双阶段 duplex action-capture、Talker/Code2Wav 高并发减负，以及 Vidu S3 的实时流式提示交互，都在完善"边听边说边看"的双工交互链路。
- **扩散与视频生成管线成熟化**：streaming VAE 解码归入核心 autoencoder、AR diffusion runner 部署选型、MixFusion attention 去除逐文档重排、MiniMaxH3 去噪进度发布，标志着扩散服务从"能跑"走向"可运维"。
- **CI 健康度治理**：参数化重复测试、跳过周构建失败用例、刷新 30 天性能基线、性能基线失败重试，体现项目对大规模多厂商 CI 噪声的系统性治理。

### 3. 对项目的影响与潜在意义
- 提升了在 Intel/AMD/Ascend/NPU 等非 NVIDIA 后端上的可用性与可信度，降低部署门槛。
- 性能优化（PNG 编码减负、Mini 骨干 INT8 加速、thinker-only 跳过 D2H 拷贝）直接改善高并发服务的吞吐与延迟，契合"fast and cheap"的定位。
- 流式与打断能力让对话式全模态服务更接近产品级体验，为后续 RFC 落地（如 #10536 系列）铺路。
- 依赖与 Python 3.14 对齐 vLLM 0.35.0，保证与上游 vLLM 生态同步演进，减少版本漂移风险。

### 4. 值得关注的技术点
- **双工语音策略**：两阶段 policy logprobs 与 speech-gated listen yielding，是全模态双工对话的核心机制。
- **NPU/Ascend 算子融合**：Q/K RMSNorm+RoPE 融合、原生 BF16 SiLU，体现对国产硬件内核级优化的投入。
- **AI 辅助开发常态化**：多条提交出现 Claude/Cursor 共同署名，反映 AI 编码代理已深度嵌入该仓库的开发流程。
- **Vidu S3 分层常驻与并行编码**：Mini 阶段模型 rank 常驻 + MP4 边精修边编码，是大视频模型服务化的典型工程方案。

### 5. 结合 README 背景对项目发展的意义
vllm-omni 定位为"Easy, fast, and cheap omni-modality model serving"。这批提交从三个维度支撑该愿景：**Easy** 通过 CI/依赖治理和多后端验证降低使用与贡献门槛；**Fast** 通过内核级融合、流式并行与前端减负持续压榨性能；**Cheap** 通过 INT8、跳冗余拷贝、模型常驻策略降低单位服务成本。同时，模型覆盖面（ABot、AURA、Vidu、MiniCPM-o、ERNIE）的扩张与双工交互能力的完善，说明项目正从"多模态推理引擎"向"全模态实时交互服务平台"演进，生态协作（多厂商、多 AI 代理参与）也日益成熟。总体来看，这批提交是项目在工程稳定性、硬件广度与交互深度三线并进的健康迭代。

## 详细提交记录

### [d4b4986](https://github.com/vllm-project/vllm-omni/commit/d4b49868fb56011b7a7281b8d8d09d314d472900)

- **作者**: Chendi.Xue
- **时间**: 2026-12-10T21:15:58Z
- **提交信息**: [CI/Build][XPU] Fix Intel CI on vLLM v0.35.0 and raise the no-card dispatch stage cap to 15m (#11573)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>

### [0f22f98](https://github.com/vllm-project/vllm-omni/commit/0f22f98c00d661324987533843243aae3f1e3d93)

- **作者**: haic0
- **时间**: 2026-12-10T19:41:53Z
- **提交信息**: [CI/Build][ROCm] Verify Qwen3-Omni AITER selection from the backend inventory (#12009)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [0f9ded3](https://github.com/vllm-project/vllm-omni/commit/0f9ded37da921e8d6d87bfa1e4a19c9d236e3815)

- **作者**: zhengjia
- **时间**: 2026-12-10T18:08:29Z
- **提交信息**: [Model] Support ABot-World 0.5 Iris on the ABot pipeline (#11265)

Signed-off-by: zjli2013 <leezhengjiang@126.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [da604a8](https://github.com/vllm-project/vllm-omni/commit/da604a88d672aaa3694ebf9d9c0a221c5e32bc1a)

- **作者**: chickeyton
- **时间**: 2026-12-10T17:34:11Z
- **提交信息**: [Bugfix] Report Ming3 speech decode limits through existing API errors (#10975)

Signed-off-by: chickeyton <ngton2014@gmail.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [6435c04](https://github.com/vllm-project/vllm-omni/commit/6435c04434bc572723ea336556a4293ad2d63bec)

- **作者**: Abhinav Sood
- **时间**: 2026-12-10T15:13:00Z
- **提交信息**: [CI/Build] Parametrize output_tokens tests in test_patch.py (#11967)

Signed-off-by: Abhinav Sood <abhinavsood401@gmail.com>

### [9dd0441](https://github.com/vllm-project/vllm-omni/commit/9dd0441da5d03721e4c2824484cbc146e0e7e0e4)

- **作者**: Sheng GAO
- **时间**: 2026-12-10T15:11:50Z
- **提交信息**: [Bugfix] Fix ERNIE-Image online FP8 QKV input layout (#11992)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>
Co-authored-by: fishits <1309050917@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [7c96881](https://github.com/vllm-project/vllm-omni/commit/7c96881978b848a309fba6af8d259445032e5639)

- **作者**: Li Ningke
- **时间**: 2026-12-10T15:06:35Z
- **提交信息**: [CI/Build] Parametrize near-duplicate tests in `tests/worker/test_native_duplex_hooks.py` (#11989)

Signed-off-by: Ningke-Li <lnk_01@126.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [67918f2](https://github.com/vllm-project/vllm-omni/commit/67918f2b5db6f15b39481fa667dcc1a260dd4468)

- **作者**: Zeng Chuang
- **时间**: 2026-12-10T14:17:02Z
- **提交信息**: [Hardware][Ascend] Use native BF16 SiLU in Boogu-Image SwiGLU (#9972)

Signed-off-by: zengchuang <zengchuang3@huawei.com>
Co-authored-by: Claude Opus 4.8 <noreply@anthropic.com>

### [98435a2](https://github.com/vllm-project/vllm-omni/commit/98435a2d8a653fd2fbb123cae9d2c5561c05b617)

- **作者**: 汪志鹏
- **时间**: 2026-12-10T13:31:18Z
- **提交信息**: [Perf][Vidu-S3] Encode the MP4 while later windows are refined (#11951)

Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4cd1fdd](https://github.com/vllm-project/vllm-omni/commit/4cd1fdd6258577b898643c6701f3688c6790e498)

- **作者**: wangyu
- **时间**: 2026-12-10T13:01:35Z
- **提交信息**: [CI/Build] Skip tests still failing in weekly Buildkite #21838 (#11981)

Signed-off-by: wangyu <410167048@qq.com>

### [7074646](https://github.com/vllm-project/vllm-omni/commit/7074646faf9771f34bb8a2db473868bedc865ae5)

- **作者**: ZacheryAU
- **时间**: 2026-12-10T12:37:26Z
- **提交信息**: [CI/Build] Clean up MiniCPM-o 4.5 nightly CI (#11076)

Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [26ad334](https://github.com/vllm-project/vllm-omni/commit/26ad3348aedd55ff68ea869cb30318e434f42a0a)

- **作者**: wangqiankun13
- **时间**: 2026-12-10T12:13:43Z
- **提交信息**: [CI/Build] Tune Qwen-Image-2.1-Turbo single-GPU performance configuration (#11887)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>

### [4354459](https://github.com/vllm-project/vllm-omni/commit/4354459f8d92eb1b61be783df10c2a0666d6d396)

- **作者**: Cheung Ka Wai
- **时间**: 2026-12-10T11:14:59Z
- **提交信息**: [Model][MiniCPM-o] Add the allow_speech_interruption session opt-in for speech-gated listen yielding (#11672)

Signed-off-by: Mike Cheung <zhtmike@gmail.com>

### [57b4214](https://github.com/vllm-project/vllm-omni/commit/57b4214fb9aae8d5a247b56018e2dca410450aa5)

- **作者**: dengyunyang
- **时间**: 2026-12-10T11:02:24Z
- **提交信息**: [Bugfix][Diffusion] Avoid per-document repacking for uniform MixFusion attention (#11865)

Signed-off-by: dengyunyang <584797741@qq.com>

### [e62d7dd](https://github.com/vllm-project/vllm-omni/commit/e62d7dd4fd98c3c4f033091a99fd9936e64700f1)

- **作者**: 汪志鹏
- **时间**: 2026-12-10T10:45:14Z
- **提交信息**: [Perf][Vidu-S3] Keep Mini stage models resident when every rank has room (#11950)

Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0f52992](https://github.com/vllm-project/vllm-omni/commit/0f52992c6402d833ffa55ccbd0db7aaf063e9558)

- **作者**: NingLee
- **时间**: 2026-12-10T10:40:30Z
- **提交信息**: [Bugfix] Avoid fixed default noise for GLM-Image generation (#11964)

Signed-off-by: NingLee <ning.lee@outlook.com>

### [3dcadc0](https://github.com/vllm-project/vllm-omni/commit/3dcadc0243af78fea7fd8588a79d22af25ed4630)

- **作者**: Jintao Xu
- **时间**: 2026-12-10T10:35:06Z
- **提交信息**: [Bugfix] Publish denoise progress in MiniMaxH3ImagePipeline._denoise() (#11979)

Signed-off-by: xujintao <2199272090@qq.com>

### [e70f3fd](https://github.com/vllm-project/vllm-omni/commit/e70f3fd63cbed4a074e983bf91f4c231dbbe4748)

- **作者**: wuli666
- **时间**: 2026-12-10T10:08:48Z
- **提交信息**: [Perf] MiniCPM-o 4.5 Thinker-only: skip unused llm2tts latent D2H copies (#10814)

Signed-off-by: wuli666 <421774554@qq.com>

### [5633d0b](https://github.com/vllm-project/vllm-omni/commit/5633d0b2af4738987a40eae579f71d24d1a4a1f9)

- **作者**: y-null
- **时间**: 2026-12-10T09:45:26Z
- **提交信息**: [Bugfix][NPU] Allow 60s for the first MiniCPM-o Talker warmup pair (#11955)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [1048a9b](https://github.com/vllm-project/vllm-omni/commit/1048a9b655dc21cdcf054c58887d10475ce34d77)

- **作者**: amy-why-3459
- **时间**: 2026-12-10T09:23:10Z
- **提交信息**: [Model] Reduce MiniCPM-o streaming Code2Wav and Talker work at high concurrency (#11889)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [6b8a6de](https://github.com/vllm-project/vllm-omni/commit/6b8a6de0dbbf93ec03f8c1ad777e67bbb43e1601)

- **作者**: Sheng GAO
- **时间**: 2026-12-10T09:03:52Z
- **提交信息**: [Core] Move streaming VAE decode into diffusion autoencoders (#11228)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>

### [c5a9d4a](https://github.com/vllm-project/vllm-omni/commit/c5a9d4a8e7bff0d4b0978aeaedf16f324e253db2)

- **作者**: zhengjia
- **时间**: 2026-12-10T08:22:19Z
- **提交信息**: [Hardware][AMD] Validate Vidu S3 Mini on ROCm and run its GPU kernel tests (#11921)

Signed-off-by: zjli2013 <leezhengjiang@126.com>

### [d0434bb](https://github.com/vllm-project/vllm-omni/commit/d0434bb80b9ad86572d2bd370408b9bb8df5a140)

- **作者**: wangyu
- **时间**: 2026-12-10T08:14:14Z
- **提交信息**: [CI/Build] Retry performance baseline failures on Buildkite (#11861)

Signed-off-by: wangyu <410167048@qq.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [d1386b2](https://github.com/vllm-project/vllm-omni/commit/d1386b233849efd04068ba41a412c91f2f5be6bd)

- **作者**: 汪志鹏
- **时间**: 2026-12-10T07:04:35Z
- **提交信息**: [Perf][Vidu-S3] Speed up the Mini backbone and its INT8 and SwiGLU kernels (#11949)

Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9377018](https://github.com/vllm-project/vllm-omni/commit/937701818f20921be2e8cae7039d42709aaaaf28)

- **作者**: Y. Fisher
- **时间**: 2026-12-10T06:27:44Z
- **提交信息**: [Perf][Frontend] Reduce PNG encoding overhead in image and chat serving (#11386)

Signed-off-by: KexiongYu <yukexiong1@huawei.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [e69e1e6](https://github.com/vllm-project/vllm-omni/commit/e69e1e68403db9ea29b2371cb936352b54fbf3f6)

- **作者**: Yueqian Lin
- **时间**: 2026-12-10T06:26:00Z
- **提交信息**: [Model] Add Kyutai AURA-1.3B (speech-driven streaming talking-head video) (#10883)

Signed-off-by: Yueqian Lin <linyueqian@outlook.com>

### [001f563](https://github.com/vllm-project/vllm-omni/commit/001f563e55524930e9c0dfdcc75e7328e8c5ea0d)

- **作者**: wangyu
- **时间**: 2026-12-10T06:25:00Z
- **提交信息**: [CI/Build] Refresh performance baselines from the 30-day window (#11922)

Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [5a6eaed](https://github.com/vllm-project/vllm-omni/commit/5a6eaed57265f2761d64d7317cf06132be4b2c88)

- **作者**: Khairul Kabir
- **时间**: 2026-12-10T06:10:46Z
- **提交信息**: [Refactor] Extract calculate_shift() into shared utils (#8538)

Signed-off-by: khairulkabir1661 <khairulkabir1661@users.noreply.github.com>
Co-authored-by: khairulkabir1661 <khairulkabir1661@users.noreply.github.com>

### [52b317d](https://github.com/vllm-project/vllm-omni/commit/52b317d9e92fb5aa4ff092d5188d88f36ace5c16)

- **作者**: wtz2333
- **时间**: 2026-12-10T06:07:16Z
- **提交信息**: [Feature][Model] Add Vidu S3 realtime streaming and prompt interaction (#11813)

Signed-off-by: wtz2333 <2955110911@qq.com>

### [a207543](https://github.com/vllm-project/vllm-omni/commit/a207543868cf3436f0a865284b77cb8de57e2966)

- **作者**: Sheng GAO
- **时间**: 2026-12-10T05:59:29Z
- **提交信息**: [Core] Select the AR diffusion runner in shipped deploys (#11230)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>

### [d15a302](https://github.com/vllm-project/vllm-omni/commit/d15a3022f4073c3453e2c797216522e2e514631a)

- **作者**: Yasin YILMAZ
- **时间**: 2026-12-10T05:08:45Z
- **提交信息**: [Hardware][Ascend] TaoMate-H3 USP4 BF16 streaming candidate (#11773)

Signed-off-by: ysnylmzz <yilmazyasin@yahoo.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

### [7d90203](https://github.com/vllm-project/vllm-omni/commit/7d9020310e414ea4b18281d3c00293860481320e)

- **作者**: Peipei
- **时间**: 2026-12-10T04:52:38Z
- **提交信息**: [Hardware][Ascend] Fuse Q/K RMSNorm and RoPE in the MiniMax H3 video VAE (#11603)

Signed-off-by: booker123456 <945658361@qq.com>
Signed-off-by: booker123456 <51022443+booker123456@users.noreply.github.com>

### [0e20ad8](https://github.com/vllm-project/vllm-omni/commit/0e20ad83857810cba0b5c529805d7311915bd314)

- **作者**: DarkMatter
- **时间**: 2026-12-10T04:17:34Z
- **提交信息**: [NPU] Bump mindiesd from 3.3.3 to 3.3.4 in NPU requirements (#11926)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>

### [1f5a4c3](https://github.com/vllm-project/vllm-omni/commit/1f5a4c31fbbc1b83397f7463212e0a735ddfb968)

- **作者**: JulienDarve
- **时间**: 2026-12-10T04:17:22Z
- **提交信息**: [CI/Build] Support Python 3.14 and align dependency ranges with vLLM 0.35.0 (#11936)

Signed-off-by: Julien Darve <jdarve@NVIDIA.com>

### [28ce548](https://github.com/vllm-project/vllm-omni/commit/28ce548d1e27eb322913d7f0a43f907cf2873a58)

- **作者**: EddieTzy
- **时间**: 2026-12-10T03:29:08Z
- **提交信息**: [Perf] Batch compatible streaming HiFT windows in CosyVoice3 (#11375)

Signed-off-by: 陶子粤 <1137898187@qq.com>

### [38b17eb](https://github.com/vllm-project/vllm-omni/commit/38b17eb67d91b696254b0bc882d9795311a41724)

- **作者**: Damian
- **时间**: 2026-12-10T02:07:42Z
- **提交信息**: [Bugfix][Ascend] Fix LingBot-Video RoPE indexing on Ascend NPU (#11186)

Signed-off-by: Mark-cyber-cmd <dingyiming17@huawei.com>
Co-authored-by: Mark-cyber-cmd <dingyiming17@huawei.com>
Co-authored-by: wtz2333 <2955110911@qq.com>

### [e1d3986](https://github.com/vllm-project/vllm-omni/commit/e1d3986225697e7761eca14790f59b647bb4f704)

- **作者**: Cheung Ka Wai
- **时间**: 2026-12-10T01:27:12Z
- **提交信息**: [Model][MiniCPM-o] Duplex action-capture emission with two-stage policy logprobs (RFC #10536 2/3) (#11663)

Signed-off-by: Mike Cheung <zhtmike@gmail.com>
Co-authored-by: Samit <285365963@qq.com>

---
