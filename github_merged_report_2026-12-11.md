# GitHub Stars 合并报告 - 2026-12-11

**合并日期**: 2026-12-12
**监控日期**: 2026-12-11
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


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2344
- **最后更新**: 2026-12-11T11:51:10Z

## 提交统计

- **昨日提交总数**: 8
- **提交者数量**: 8
- **主要提交者**: Wentao Xu, AWA, kahlun

## AI分析总结

# VeOmni 仓库昨日提交分析（第 1/1 批，共 8 条）

## 1. 主要更新类型

- **功能新增**：MXFP8 FSDP2 all-gather、Intel XPU FlashAttention 2 适配、Qwen-Image masked joint attention 保留配置、Triton MoE weighted gather 融合、ROCm uv 依赖管理。
- **Bug 修复**：Qwen3.5/Qwen3-VL/Qwen4-Exp 的 MoE aux_loss 计算、单 rank FSDP2 未启用时的配置命名、Triton-Ascend GDN 归一化精度。
- **性能优化**：MoE gather 融合、低精度 all-gather 统一。
- **工程基建**：Docker/ROCm 镜像构建流程改进。

## 2. 关键变更点与项目方向的关系

- **多硬件后端扩展**：Intel XPU 与 ROCm 支持的加入，直接服务于"Any Modality Model Training"的跨平台目标，降低不同加速卡上的部署门槛。
- **分布式训练效率**（核心方向）：`[BREAKING]` 的 MXFP8 FSDP2 all-gather 将低精度 all-gather 统一到 OpEntry 抽象，符合项目"Model-Centric Distributed Recipe Zoo"的定位——通过统一算子入口管理多种分布式策略。
- **MoE 模型正确性与性能**：aux_loss 修复保证训练稳定性，MoE gather kernel 融合提升吞吐，两者共同支撑大规模 MoE 模型的训练场景。
- **配置与文档一致性**：单 rank FSDP2 命名修复、Qwen-Image 文档更新，提升 recipe 的可读性和可用性。

## 3. 对项目的影响和潜在意义

- **BREAKING 变更**要求下游用户适配新的 OpEntry 接口，短期有迁移成本，但长期统一了低精度通信路径，利于扩展更多量化格式（如后续 FP4/FP6）。
- **XPU/ROCm 支持**扩大了硬件生态覆盖面，对国内算力场景（昇腾、XPU）和 AMD GPU 用户是实质性利好。
- **MoE 修复**涉及多个 Qwen 变体，影响训练收敛性，属于高优先级正确性保障。
- **Cursor 作为 Co-author** 出现在多条提交中，显示项目已大量采用 AI 辅助开发流程，开发效率与提交频率可能进一步提升。

## 4. 值得关注的技术点

- **OpEntry 抽象**：将 low_precision_all_gather 收敛为统一入口，是分布式通信库设计的典型模式，值得关注其实现方式。
- **MXFP8 在 FSDP2 all-gather 中的应用**：需在通信与计算间平衡精度与带宽，是当前低精度训练的前沿实践。
- **Triton-Ascend GDN FP32 归一化**：针对 Ascend 后端的数值稳定性修复，体现对国产硬件细节问题的持续打磨。
- **MoE gather 融合（非 EP）**：针对非 Expert-Parallel 路径的优化，说明项目在多种 MoE 并行策略上都有性能投入。

## 5. 基于项目背景的综合评估

这些提交整体强化了 VeOmni 作为"多模态 × 多硬件 × 多分布式策略"训练框架的三大支柱：**硬件后端扩展**（XPU、ROCm）、**分布式通信效率**（MXFP8 all-gather、OpEntry 统一）、**MoE 训练正确性与性能**（aux_loss 修复、kernel 融合）。项目正处于从核心框架打磨向生产级多后端支持演进的阶段，BREAKING 变更暗示接口正逐步稳定化，为更大规模的社区采纳和 recipe 生态扩展奠定基础。

## 详细提交记录

### [1f557cb](https://github.com/ByteDance-Seed/VeOmni/commit/1f557cba23191bba15b28728f3e201e96083b3fa)

- **作者**: kahlun
- **时间**: 2026-12-11T12:50:47Z
- **提交信息**: [ops] feat: run the Hub FlashAttention 2 adapter on Intel XPU (#1461)

### [f6549a6](https://github.com/ByteDance-Seed/VeOmni/commit/f6549a6c650541cef06cd116c32e15ce00f971ae)

- **作者**: Wentao Xu
- **时间**: 2026-12-11T08:38:18Z
- **提交信息**: [config, dist, docs] fix: name the single-rank config when FSDP2 is not applied (#1583)

Co-authored-by: Wentao Xu <243517329+WentaoXu03@users.noreply.github.com>

### [f7221b1](https://github.com/ByteDance-Seed/VeOmni/commit/f7221b1273fb2cd30dc56629872aa6117e22d897)

- **作者**: AWA
- **时间**: 2026-12-11T08:06:53Z
- **提交信息**: [model] fix: compute MoE aux_loss from resolved output_router_logits in Qwen3.5/Qwen3-VL/Qwen4-Exp (#1582)

Signed-off-by: bc15575202581 <bc15575202581@gmail.com>

### [cbd3762](https://github.com/ByteDance-Seed/VeOmni/commit/cbd376253eafa86c407135c2c200309e34e63dbc)

- **作者**: NancyFyong
- **时间**: 2026-12-11T06:14:03Z
- **提交信息**: [model, docs] feat: keep Qwen-Image masked joint attention on the configured flash row (#1236)

Co-authored-by: chenzeren.1 <chenzeren.1@bytedance.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>

### [27cf1d0](https://github.com/ByteDance-Seed/VeOmni/commit/27cf1d0fe40c71987adcd0f5952b809864ef9b42)

- **作者**: Yusen Gao
- **时间**: 2026-12-11T04:23:46Z
- **提交信息**: [BREAKING][dist, ops, config] feat: add MXFP8 FSDP2 all-gather and unify low_precision_all_gather via OpEntry (#1515)

Co-authored-by: Coach257 <Coach257@users.noreply.github.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [0d845d2](https://github.com/ByteDance-Seed/VeOmni/commit/0d845d25a0368f64c3ba0957693a502fa7196701)

- **作者**: tianhao shen
- **时间**: 2026-12-11T02:58:21Z
- **提交信息**: [docker, misc] feat: add a uv rocm extra and build the ROCm image from uv.lock (#1269)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [2dcbfaf](https://github.com/ByteDance-Seed/VeOmni/commit/2dcbfaf7683ad9c1db8520f9d0859fcb3e6190f1)

- **作者**: Fazzie
- **时间**: 2026-12-11T02:42:51Z
- **提交信息**: [ops] fix: compute Triton-Ascend GDN Q/K normalization in FP32 (#1578)

### [47de65d](https://github.com/ByteDance-Seed/VeOmni/commit/47de65de0514c4287057c1d1be0dcc804e990d6d)

- **作者**: Haojun Zhao
- **时间**: 2026-12-11T02:14:35Z
- **提交信息**: [ops, perf] feat: fuse non-EP Triton MoE weighted gather (#1516)

Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3082
- **最后更新**: 2026-12-12T09:33:23Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 1
- **主要提交者**: Bilang ZHANG

## AI分析总结

## LightX2V 昨日提交分析（第 1/1 批）

### 1. 主要更新类型
- **功能新增**：为 SenseNova-Realita 模型添加 GGUF 量化格式支持。
- **文档/示例更新**：新增 SenseNova-Realita-V1.0 在单张 RTX 5090 上的使用说明。

### 2. 关键变更点及与项目方向的关系
- **GGUF 支持**：GGUF 是社区广泛使用的轻量级模型量化格式，将其引入 SenseNova-Realita 说明项目正在扩展其量化生态，让新接入的视频/图像生成模型也能享受更低显存占用和更快推理的收益——这与 LightX2V 一贯的"轻量化推理"核心定位高度一致。
- **单卡 5090 使用指南**：以消费级旗舰显卡（RTX 5090）为基准提供可复现的运行示例，体现了项目"让高质量模型在有限硬件上可跑"的目标，降低了新模型的上手门槛。

### 3. 对项目的影响和潜在意义
- 扩大了 SenseNova-Realita 在本地部署场景中的可用性，用户无需高端数据中心 GPU 即可体验。
- 建立了"新模型接入 → 补充量化格式 → 提供单卡示例"的标准流程，为后续模型接入提供了可复用的模板，有利于社区贡献。
- GGUF 生态的打通可能吸引 Ollama/llama.cpp 等周边工具的用户群进入 LightX2V 社区。

### 4. 值得关注的技术点
- GGUF 量化在视频生成类模型上的精度-速度权衡效果（是否影响生成质量）。
- SenseNova-Realita 在 5090 单卡上的显存与吞吐表现，可作为评估该模型轻量化潜力的参考基线。
- PR 编号（#1811、#1808）显示社区协作活跃，需关注后续是否会有量化精度调优或更多量化位宽（如 Q4/Q8）的跟进提交。

### 5. 对项目整体发展的影响
结合 README 可知，LightX2V 是一个专注轻量级视频生成推理的开源项目，提供多语言文档和 Docker 支持，社区生态较为成熟。这两笔提交表明项目正处于**快速扩充模型矩阵**的阶段：不仅追求接入更多先进模型，还同步完善其量化支持与端侧部署文档，进一步强化"轻量、易用、硬件亲和"的品牌定位。这种"模型接入 + 量化 + 单卡示例"三位一体的推进方式，将持续提升项目在个人开发者和中小团队中的采用率，为后续版本的发布积累功能亮点。

## 详细提交记录

### [3bcb8f9](https://github.com/ModelTC/LightX2V/commit/3bcb8f9603fc196919443dba0ca863885dc14a92)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-11T09:21:19Z
- **提交信息**: feat: add GGUF support for SenseNova-Realita (#1811)

### [c879512](https://github.com/ModelTC/LightX2V/commit/c879512163ffa7052afa826b90be2026819a9c0e)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-11T06:16:24Z
- **提交信息**: SenseNova-Realita-V1.0: 1x5090 usage (#1808)

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2361
- **最后更新**: 2026-12-11T04:33:14Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Bubbliiiing

## AI分析总结

## 提交分析：[2f62475] Update Comments (#539)

### 1. 主要更新类型
本次提交属于**文档/注释更新**，主要修改代码中的注释说明，不涉及功能新增、Bug修复或核心逻辑变更。

### 2. 关键变更点及与项目方向的关系
- 从提交标题和PR编号（#539）可见，这是一次通过 Pull Request 合并的协作式修改，对代码注释进行梳理和更新。
- VideoX-Fun 是阿里 PAI 团队维护的视频生成开源项目，涵盖 CogVideoX-Fun 与 Wan-Fun 等多模型管线。注释更新通常意味着相关代码模块（如推理脚本、模型配置或示例代码）近期经历了调整，需要同步修正说明文字，使其与实际行为一致。
- 这与项目持续迭代模型功能、完善开源可用性的整体方向一致。

### 3. 对项目的影响和潜在意义
- **直接影响较小**：不改变运行时行为，对模型效果和性能无影响。
- **间接价值明显**：准确的注释能降低社区用户的理解成本，减少因注释过时导致的误用，尤其对 VideoX-Fun 这类面向广泛开发者的开源项目尤为重要。
- 体现了维护团队对代码质量和文档一致性的重视，有助于维持良好的开源协作节奏。

### 4. 值得关注的技术点
- 由于未提供具体 diff，建议进一步查看该提交涉及的文件路径，确认注释更新集中在哪些模块（例如 Wan2.1-Fun 的 InP 推理脚本、Gradio 应用或训练配置），以判断是否预示后续功能变更。
- 关注该 PR 前后的关联提交，注释修正往往是代码重构或功能调整的配套动作，可作为观察项目近期开发重点的线索。

### 5. 对项目发展的影响
结合 README，VideoX-Fun 正积极推广 CogVideoX-Fun 和 Wan-Fun 模型并在 Hugging Face Spaces 提供在线体验。此类注释更新虽属轻量维护，但属于开源项目健康度的重要组成部分——它保证了代码示例与文档的可读性和准确性，支撑项目"欢迎社区参与、易于上手"的定位。长期来看，持续的注释与文档维护配合模型功能迭代，将增强项目的社区吸引力和用户留存，推动其在开源视频生成生态中的影响力稳步提升。

## 详细提交记录

### [2f62475](https://github.com/aigc-apps/VideoX-Fun/commit/2f62475b6843ab68d3fdbd66d046b578a2d08c25)

- **作者**: Bubbliiiing
- **时间**: 2026-12-11T07:13:35Z
- **提交信息**: Update Comments (#539)

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7102
- **最后更新**: 2026-12-12T11:46:12Z

## 提交统计

- **昨日提交总数**: 23
- **提交者数量**: 16
- **主要提交者**: Sam, Abdullah Madoun, Aarush Agarwal

## AI分析总结

# FlashInfer 昨日提交分析总结

## 一、主要更新类型
昨日 23 个提交集中在四个方向：**性能优化**（cuDNN 路由扩展、稀疏 MLA、MXFP8 MoE、ReplaySSM、Cake 注意力流水线）、**正确性修复**（autotune 越界读、TMEM 同步、JIT 缓存丢失、FMHA 调度）、**测试与 CI 基建**（分布式测试并行化、PDL 契约测试、成对采样精简）、**API 成熟化**（QToken 转正、autotuner 语义回退）。

## 二、关键变更点
- **性能主线**：SM10x 上 D64/D512 ragged prefill 切换 cuDNN 后提速约 40–55%（#10755）；SM120 BF16×FP4 prefill 因选错 cuDNN 计划慢 4.6–8 倍，改选原生计划后从 6.2ms 降至 1.3ms（#10322）；新增 SM 上限可控的 MXFP8 MoE Cake 后端，小 batch 解码提速 1.06–1.14x（#10691）；DSv4 Pro 稀疏 MLA 通过寄存器 epilogue、FP8 输出折叠与精简 gather loader 优化，跨 SM100/103/107 位级一致（#10282）；SM107a 新增 DeepSeek-V3.2 静态稀疏 MLA decode 内核（#10323）；Cake FP8 DeCo-Attention 五级流水线带来 1.17–1.41x 提速。
- **正确性加固**：修复 MXFP8 bmm 调优中 A_scale 越界读（#10540）、Blackwell 分组 GEMM 缺 `tcgen05.wait::ld` 围栏的数据竞争（#10537）、SM103 ragged FMHA 同步缺陷（#9880）、masked GEMM 按 CTA 粒度计数导致 cluster 越界（#9697）、JIT 导出失败后内核丢失与 mm_fp4 指纹缺失（#10648）。
- **测试工程**：`--pack-gpu-groups` 将测试组映射互斥 GPU 子集，含端口租约与异常清理（#10708）；autotuner 日志文件化防分布式死锁（#10706）；MNNVL 分配器隔离（#10645）；PDL 声明 `pdl_static` 操作数并自动生成 RAW/WAR 竞争测试（#8127）；GEMM 用例改 pairwise 采样，常规 CI 从 3456 例降至 54 例（#10653）。
- **生态与成熟度**：恢复 `tuning_buckets` 语义以兼容 vLLM（#10475）；QToken 稀疏注意力 API 转正并预编译进 JIT 缓存（#10660）；cu134 切稳定 PyTorch、修复 pytest 路径致 T4 车道全红的问题（#10636、#10700）。

## 三、项目影响
性能提交直接提升推理吞吐与尾延迟，巩固 Blackwell/Rubin 全系（SM100/103/107/120）领先；大量修复针对"静默出错"类缺陷（越界读、缺同步），显著提升生产可信度；测试契约化与采样精简大幅降低 CI 成本，支撑高频迭代；API 转正与 JIT 预编译降低集成门槛，推动项目从研究原型走向稳定产品。autotuner 回退也凸显其与 vLLM 等下游的接口耦合约束。

## 四、值得关注的技术点
- autotune 中"profiling 形状 ≠ 调用方形状"引发的隐式越界模式，值得其他调优框架借鉴。
- PDL 的 RAW/WAR 契约测试生成（producer 晚写 NaN、快照验证）是 GPU 异步正确性测试的范例。
- `tcgen05.wait::ld` 围栏在异步 TMEM 拷贝后的必要性，是 Blackwell 编程关键细节。
- 通过 SM 上限调度在小形状下超越全占用基线，体现资源感知调度范式。
- 项目普遍以"位级一致"作为优化回归门槛，FP8 随机舍入等实现逐位比对验证，数值严谨性突出。

总体而言，这批提交沿"硬件性能压榨、质量体系升级、生态接口维护"三条主线推进，使 FlashInfer 在广度（新格式/后端）、深度（多代硬件持续优化）与成熟度（API、CI）上同步强化，继续作为生产级 GPU 推理内核库的首选底层支撑。

## 详细提交记录

### [a27e4bd](https://github.com/flashinfer-ai/flashinfer/commit/a27e4bdf46a97cbcb71cadc738245ab9041f8166)

- **作者**: Adrian
- **时间**: 2026-12-11T21:47:09Z
- **提交信息**: test: pack independent local GPU groups (#10708)

<!-- .github/pull_request_template.md -->

## 📌 Description

Distributed test groups currently execute sequentially inside each local
allocation. Add opt-in packing of independent groups onto disjoint
visible GPU subsets, while preserving explicit node-exclusive barriers
and host-heavy isolation.

The native runner retains declared rank counts, per-group CUDA
visibility and rendezvous port blocks, complete rank reports, unit
deadlines, and checkpoint/resume behavior. Infrastructure errors stop
queued launches before an uncertain device subset is released for reuse,
including exceptional cleanup. Automatic rendezvous port blocks are
leased across packed coordinators on the same host to prevent
collisions. Existing serial execution remains the default; enable
packing with `--pack-gpu-groups` or `UNIT_TEST_PACK_GPU_GROUPS=1`.
Single-GPU selection and multi-node execution keep their existing
behavior.

## 🔍 Related Issues

No linked issue. This introduces an optional native-runner scheduling
policy.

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

Validated after rebasing onto `68ae72ffd` (including the native MegaMoE
BI migration):

- 18 allocator, executor-error, and ordinary/node-exclusive scheduling
regressions passed, including stopping waiters before exceptional
reservation release.
- 6 CPU integration cases passed, including concurrent real four-rank
torchrun groups within one coordinator and across two independent
coordinators, disjoint emulated device masks and rendezvous blocks,
fixed-rendezvous serialization, resume, and descendant cleanup before
device reuse. These are GPU-free orchestration checks.
- 7 port/environment checks passed, including occupied-port exclusion
and releasing the port-block lease on exit.
- 36 merged MegaMoE BI and scope regressions passed with local loopback
access; the two native BI runner cases require sockets and time out in
the network sandbox. Together with the 31 focused checks above, 67
unique CPU checks passed post-rebase.
- Changed-file pre-commit hooks, guardword checks, and `git diff
--check` passed.

GPU operator validation and production throughput/GPU-hour measurements
remain pending. The previous failed merge checks reported a missing bot
CI request and no verified CI pass for the current source; they did not
report a failing test. Fresh CI is still required for the rebased head.
The all-files hook run and full GPU suite have not been claimed below.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: targeted scheduler regressions and local communication suites
cover this opt-in path; full-scope CI is not requested.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/comm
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

- GPU architecture: CPU orchestration checks need none. Operator
validation needs hardware supported by the selected communication tests;
use an eight-GPU allocation to exercise concurrent four-GPU groups.
- CUDA Toolkit: none for CPU orchestration checks; a supported
CUDA/FlashInfer test image for GPU operator validation.
- Environment variables: `UNIT_TEST_PACK_GPU_GROUPS=1` in local
multi-GPU jobs. To exercise concurrent groups, leave `MASTER_PORT` unset
and use the standalone torchrun prefix. Fixed rendezvous settings
intentionally serialize groups.
- Optional packages that must be installed for the tests to run rather
than skip:
PyTorch, pytest, and local loopback sockets for the real CPU torchrun
check; MPI/mpi4py for GPU cases declaring the MPI launcher.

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

Please focus on reservation lifetime through cleanup, explicit barrier
semantics, and opt-in/default behavior. The retained tests cover
distinct scheduler, launch, reporting, and failure contracts; redundant
fixed-rendezvous resume runs were removed.

Implementation and review used AI assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added opt-in concurrent execution for independent local GPU test
groups when enough compatible GPUs are available. Enable it with
`--pack-gpu-groups` or `UNIT_TEST_PACK_GPU_GROUPS=1`.
* GPU allocations remain reserved through cleanup. Exclusive and
host-memory-heavy tests remain serialized.
* Packing is disabled by default. Fixed rendezvous settings serialize
group execution, and multi-node behavior is unchanged.
* Infrastructure failures stop further scheduling; devices are not
reused until cleanup is complete.
* **Documentation**
  * Clarified default scheduling and GPU-group packing behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [b94f87b](https://github.com/flashinfer-ai/flashinfer/commit/b94f87bb066c2fe0a40fea774ee21dc2d6548fa9)

- **作者**: Meghan Cowan
- **时间**: 2026-12-11T21:20:18Z
- **提交信息**: feat(cake_rubin_dsv32_sparse_mla_decode): add SM107a sparse MLA decode for backend="cake" (#10323)

`flashinfer.mla.trtllm_batch_decode_with_kv_cache_mla(...,
sparse_mla_top_k=K, backend="cake")` now serves the DeepSeek-V3.2 static
sparse MLA decode on SM107 (Rubin): 128 query heads, a paged 576-dim
latent cache read through top-k row indices, BF16 output. The kernel has
two data-type variants, E4M3 and BF16 query and cache, and this PR
delivers both, as seven programs: whole-token and split decodes,
cluster-merged split decodes (E4M3 with 8 and 2 splits, BF16 with 8), a
persistent decode per data type, and the split merge. Against
`backend="trtllm-gen"` on the same inputs, the time ratio over the 126
shapes below is 1.033 to 1.667 (geometric mean 1.337) for E4M3 and 0.993
to 1.668 (geometric mean 1.299) for BF16.

The kernel has no other Cake variant in FlashInfer, and this route ships
on `sm_107a` only.

Tests on `sm_107a` (NVIDIA VR NVL72): the new suites
`tests/experimental/test_cake_rubin_dsv32_sparse_mla_decode.py` (the
package against a float32 reference, every program) and `..._api.py`
(the public route, refusals, graph replay): 890 passed.
`tests/attention/test_trtllm_gen_mla.py::test_trtllm_batch_decode_mla_sparse`:
1344 passed. ruff 0.12.8 and mypy 1.17.1 (the pre-commit pins) are clean
on the changed files.

NVIDIA VR NVL72 (`sm_107a`, 212 SMs), driver 620.70.10, CUDA 13.5, torch
2.14.1+cu130. Microseconds per call under CUDA-graph replay with a cold
L2: the median of the steady samples over eight captures per arm. Each
call is the whole public API call, with every kernel it launches. Both
arms take the same query, cache, indices, lengths and scales,
`enable_pdl=False`, and their own workspace and output. Ratio =
trtllm-gen time / cake time over paired samples; above 1 favours cake.
Rows: T =
`tests/attention/test_trtllm_gen_mla.py::test_trtllm_batch_decode_mla_sparse`
at 128 heads (`qk_nope_head_dim` 128, page 32); R = DeepSeek-V3.2 decode
shapes (page 64, each token's indices a random top-k of its visible
rows). Lengths = the KV length of each request.

| Row | Q / KV | batch | q_len | top-k | lengths | tokens | trtllm-gen
(us) | cake (us) | Ratio |
|---|---|---:|---:|---:|---|---:|---:|---:|---:|
| T1 | E4M3 | 1 | 1 | 128 | 4096 | 1 | 6.87 | 6.58 | 1.044 |
| T2 | E4M3 | 1 | 1 | 128 | varlen <= 4096 | 1 | 6.81 | 6.59 | 1.033 |
| T3 | E4M3 | 1 | 1 | 2048 | 4096 | 1 | 11.80 | 8.39 | 1.406 |
| T4 | E4M3 | 1 | 1 | 2048 | varlen <= 4096 | 1 | 12.03 | 8.19 | 1.468 |
| T5 | E4M3 | 1 | 2 | 128 | 4096 | 2 | 8.98 | 6.48 | 1.386 |
| T6 | E4M3 | 1 | 2 | 128 | varlen <= 4096 | 2 | 8.87 | 6.41 | 1.384 |
| T7 | E4M3 | 1 | 2 | 2048 | 4096 | 2 | 13.76 | 8.48 | 1.622 |
| T8 | E4M3 | 1 | 2 | 2048 | varlen <= 4096 | 2 | 13.89 | 8.51 | 1.633 |
| T9 | E4M3 | 2 | 1 | 128 | 4096 | 2 | 6.99 | 6.60 | 1.060 |
| T10 | E4M3 | 2 | 1 | 128 | varlen <= 4096 | 2 | 7.03 | 6.55 | 1.074 |
| T11 | E4M3 | 2 | 1 | 2048 | 4096 | 2 | 12.78 | 8.75 | 1.459 |
| T12 | E4M3 | 2 | 1 | 2048 | varlen <= 4096 | 2 | 12.83 | 8.75 | 1.466
|
| T13 | E4M3 | 2 | 2 | 128 | 4096 | 4 | 9.09 | 6.24 | 1.457 |
| T14 | E4M3 | 2 | 2 | 128 | varlen <= 4096 | 4 | 9.03 | 6.20 | 1.457 |
| T15 | E4M3 | 2 | 2 | 2048 | 4096 | 4 | 13.98 | 8.70 | 1.608 |
| T16 | E4M3 | 2 | 2 | 2048 | varlen <= 4096 | 4 | 14.13 | 8.66 | 1.631
|
| T17 | E4M3 | 4 | 1 | 128 | 4096 | 4 | 6.80 | 6.38 | 1.066 |
| T18 | E4M3 | 4 | 1 | 128 | varlen <= 4096 | 4 | 6.78 | 6.39 | 1.060 |
| T19 | E4M3 | 4 | 1 | 2048 | 4096 | 4 | 13.72 | 8.99 | 1.526 |
| T20 | E4M3 | 4 | 1 | 2048 | varlen <= 4096 | 4 | 13.82 | 8.96 | 1.542
|
| T21 | E4M3 | 4 | 2 | 128 | 4096 | 8 | 8.81 | 6.69 | 1.317 |
| T22 | E4M3 | 4 | 2 | 128 | varlen <= 4096 | 8 | 8.78 | 6.66 | 1.318 |
| T23 | E4M3 | 4 | 2 | 2048 | 4096 | 8 | 14.67 | 9.00 | 1.630 |
| T24 | E4M3 | 4 | 2 | 2048 | varlen <= 4096 | 8 | 14.81 | 8.97 | 1.652
|
| T25 | E4M3 | 16 | 1 | 128 | 4096 | 16 | 9.23 | 6.99 | 1.320 |
| T26 | E4M3 | 16 | 1 | 128 | varlen <= 4096 | 16 | 9.24 | 6.55 | 1.409
|
| T27 | E4M3 | 16 | 1 | 2048 | 4096 | 16 | 18.58 | 12.48 | 1.489 |
| T28 | E4M3 | 16 | 1 | 2048 | varlen <= 4096 | 16 | 18.51 | 12.46 |
1.485 |
| T29 | E4M3 | 16 | 2 | 128 | 4096 | 32 | 9.31 | 7.09 | 1.314 |
| T30 | E4M3 | 16 | 2 | 128 | varlen <= 4096 | 32 | 9.31 | 6.61 | 1.408
|
| T31 | E4M3 | 16 | 2 | 2048 | 4096 | 32 | 21.46 | 13.60 | 1.579 |
| T32 | E4M3 | 16 | 2 | 2048 | varlen <= 4096 | 32 | 21.09 | 13.58 |
1.553 |
| T33 | E4M3 | 32 | 1 | 128 | 4096 | 32 | 9.50 | 7.27 | 1.306 |
| T34 | E4M3 | 32 | 1 | 128 | varlen <= 4096 | 32 | 9.44 | 6.84 | 1.380
|
| T35 | E4M3 | 32 | 1 | 2048 | 4096 | 32 | 21.88 | 14.31 | 1.529 |
| T36 | E4M3 | 32 | 1 | 2048 | varlen <= 4096 | 32 | 21.75 | 14.28 |
1.523 |
| T37 | E4M3 | 32 | 2 | 128 | 4096 | 64 | 9.77 | 7.48 | 1.306 |
| T38 | E4M3 | 32 | 2 | 128 | varlen <= 4096 | 64 | 9.80 | 7.07 | 1.386
|
| T39 | E4M3 | 32 | 2 | 2048 | 4096 | 64 | 20.45 | 17.87 | 1.144 |
| T40 | E4M3 | 32 | 2 | 2048 | varlen <= 4096 | 64 | 20.46 | 17.88 |
1.144 |
| T41 | E4M3 | 64 | 1 | 128 | 4096 | 64 | 10.05 | 7.78 | 1.293 |
| T42 | E4M3 | 64 | 1 | 128 | varlen <= 4096 | 64 | 10.05 | 7.72 | 1.301
|
| T43 | E4M3 | 64 | 1 | 2048 | 4096 | 64 | 21.54 | 19.03 | 1.132 |
| T44 | E4M3 | 64 | 1 | 2048 | varlen <= 4096 | 64 | 21.62 | 19.13 |
1.130 |
| T45 | E4M3 | 64 | 2 | 128 | 4096 | 128 | 13.23 | 9.95 | 1.329 |
| T46 | E4M3 | 64 | 2 | 128 | varlen <= 4096 | 128 | 13.24 | 9.95 |
1.330 |
| T47 | E4M3 | 64 | 2 | 2048 | 4096 | 128 | 35.51 | 26.82 | 1.324 |
| T48 | E4M3 | 64 | 2 | 2048 | varlen <= 4096 | 128 | 35.54 | 26.75 |
1.329 |
| T49 | E4M3 | 128 | 1 | 128 | 4096 | 128 | 13.53 | 10.17 | 1.331 |
| T50 | E4M3 | 128 | 1 | 128 | varlen <= 4096 | 128 | 13.57 | 10.22 |
1.329 |
| T51 | E4M3 | 128 | 1 | 2048 | 4096 | 128 | 37.47 | 29.08 | 1.288 |
| T52 | E4M3 | 128 | 1 | 2048 | varlen <= 4096 | 128 | 37.44 | 29.00 |
1.291 |
| T53 | E4M3 | 128 | 2 | 128 | 4096 | 256 | 16.89 | 13.45 | 1.256 |
| T54 | E4M3 | 128 | 2 | 128 | varlen <= 4096 | 256 | 17.17 | 13.70 |
1.253 |
| T55 | E4M3 | 128 | 2 | 2048 | 4096 | 256 | 49.74 | 44.00 | 1.131 |
| T56 | E4M3 | 128 | 2 | 2048 | varlen <= 4096 | 256 | 49.87 | 44.00 |
1.134 |
| T57 | BF16 | 1 | 1 | 128 | 4096 | 1 | 7.63 | 7.48 | 1.020 |
| T58 | BF16 | 1 | 1 | 128 | varlen <= 4096 | 1 | 7.59 | 7.49 | 1.013 |
| T59 | BF16 | 1 | 1 | 2048 | 4096 | 1 | 13.45 | 10.83 | 1.242 |
| T60 | BF16 | 1 | 1 | 2048 | varlen <= 4096 | 1 | 13.57 | 10.69 | 1.270
|
| T61 | BF16 | 1 | 2 | 128 | 4096 | 2 | 10.13 | 7.39 | 1.372 |
| T62 | BF16 | 1 | 2 | 128 | varlen <= 4096 | 2 | 10.00 | 7.24 | 1.381 |
| T63 | BF16 | 1 | 2 | 2048 | 4096 | 2 | 14.83 | 10.88 | 1.363 |
| T64 | BF16 | 1 | 2 | 2048 | varlen <= 4096 | 2 | 14.93 | 10.88 | 1.372
|
| T65 | BF16 | 2 | 1 | 128 | 4096 | 2 | 7.80 | 7.56 | 1.031 |
| T66 | BF16 | 2 | 1 | 128 | varlen <= 4096 | 2 | 7.81 | 7.47 | 1.045 |
| T67 | BF16 | 2 | 1 | 2048 | 4096 | 2 | 14.61 | 11.14 | 1.311 |
| T68 | BF16 | 2 | 1 | 2048 | varlen <= 4096 | 2 | 14.62 | 11.12 | 1.314
|
| T69 | BF16 | 2 | 2 | 128 | 4096 | 4 | 9.84 | 7.47 | 1.317 |
| T70 | BF16 | 2 | 2 | 128 | varlen <= 4096 | 4 | 9.79 | 7.40 | 1.324 |
| T71 | BF16 | 2 | 2 | 2048 | 4096 | 4 | 15.17 | 11.11 | 1.365 |
| T72 | BF16 | 2 | 2 | 2048 | varlen <= 4096 | 4 | 15.33 | 11.09 | 1.382
|
| T73 | BF16 | 4 | 1 | 128 | 4096 | 4 | 7.57 | 7.63 | 0.993 |
| T74 | BF16 | 4 | 1 | 128 | varlen <= 4096 | 4 | 7.51 | 7.56 | 0.993 |
| T75 | BF16 | 4 | 1 | 2048 | 4096 | 4 | 15.78 | 11.46 | 1.377 |
| T76 | BF16 | 4 | 1 | 2048 | varlen <= 4096 | 4 | 15.88 | 11.49 | 1.382
|
| T77 | BF16 | 4 | 2 | 128 | 4096 | 8 | 9.81 | 7.58 | 1.293 |
| T78 | BF16 | 4 | 2 | 128 | varlen <= 4096 | 8 | 9.73 | 7.46 | 1.303 |
| T79 | BF16 | 4 | 2 | 2048 | 4096 | 8 | 16.67 | 11.71 | 1.423 |
| T80 | BF16 | 4 | 2 | 2048 | varlen <= 4096 | 8 | 16.75 | 11.69 | 1.433
|
| T81 | BF16 | 16 | 1 | 128 | 4096 | 16 | 10.08 | 8.00 | 1.260 |
| T82 | BF16 | 16 | 1 | 128 | varlen <= 4096 | 16 | 10.17 | 7.98 | 1.275
|
| T83 | BF16 | 16 | 1 | 2048 | 4096 | 16 | 21.68 | 15.62 | 1.388 |
| T84 | BF16 | 16 | 1 | 2048 | varlen <= 4096 | 16 | 21.67 | 15.66 |
1.384 |
| T85 | BF16 | 16 | 2 | 128 | 4096 | 32 | 10.03 | 8.04 | 1.247 |
| T86 | BF16 | 16 | 2 | 128 | varlen <= 4096 | 32 | 10.19 | 8.12 | 1.255
|
| T87 | BF16 | 16 | 2 | 2048 | 4096 | 32 | 26.55 | 20.48 | 1.297 |
| T88 | BF16 | 16 | 2 | 2048 | varlen <= 4096 | 32 | 26.42 | 20.44 |
1.292 |
| T89 | BF16 | 32 | 1 | 128 | 4096 | 32 | 10.23 | 8.30 | 1.232 |
| T90 | BF16 | 32 | 1 | 128 | varlen <= 4096 | 32 | 10.30 | 8.31 | 1.240
|
| T91 | BF16 | 32 | 1 | 2048 | 4096 | 32 | 27.97 | 22.08 | 1.267 |
| T92 | BF16 | 32 | 1 | 2048 | varlen <= 4096 | 32 | 28.01 | 21.94 |
1.277 |
| T93 | BF16 | 32 | 2 | 128 | 4096 | 64 | 11.15 | 9.06 | 1.230 |
| T94 | BF16 | 32 | 2 | 128 | varlen <= 4096 | 64 | 11.56 | 9.10 | 1.270
|
| T95 | BF16 | 32 | 2 | 2048 | 4096 | 64 | 35.79 | 28.76 | 1.244 |
| T96 | BF16 | 32 | 2 | 2048 | varlen <= 4096 | 64 | 36.00 | 28.86 |
1.247 |
| T97 | BF16 | 64 | 1 | 128 | 4096 | 64 | 11.40 | 9.34 | 1.220 |
| T98 | BF16 | 64 | 1 | 128 | varlen <= 4096 | 64 | 11.85 | 9.42 | 1.257
|
| T99 | BF16 | 64 | 1 | 2048 | 4096 | 64 | 37.38 | 30.73 | 1.216 |
| T100 | BF16 | 64 | 1 | 2048 | varlen <= 4096 | 64 | 37.50 | 30.76 |
1.219 |
| T101 | BF16 | 64 | 2 | 128 | 4096 | 128 | 17.43 | 13.39 | 1.301 |
| T102 | BF16 | 64 | 2 | 128 | varlen <= 4096 | 128 | 17.37 | 13.60 |
1.277 |
| T103 | BF16 | 64 | 2 | 2048 | 4096 | 128 | 70.64 | 42.34 | 1.668 |
| T104 | BF16 | 64 | 2 | 2048 | varlen <= 4096 | 128 | 70.43 | 42.41 |
1.660 |
| T105 | BF16 | 128 | 1 | 128 | 4096 | 128 | 18.06 | 13.93 | 1.296 |
| T106 | BF16 | 128 | 1 | 128 | varlen <= 4096 | 128 | 17.89 | 13.90 |
1.287 |
| T107 | BF16 | 128 | 1 | 2048 | 4096 | 128 | 70.88 | 46.01 | 1.541 |
| T108 | BF16 | 128 | 1 | 2048 | varlen <= 4096 | 128 | 71.44 | 45.89 |
1.557 |
| T109 | BF16 | 128 | 2 | 128 | 4096 | 256 | 23.87 | 17.63 | 1.354 |
| T110 | BF16 | 128 | 2 | 128 | varlen <= 4096 | 256 | 24.50 | 18.16 |
1.349 |
| T111 | BF16 | 128 | 2 | 2048 | 4096 | 256 | 106.44 | 78.04 | 1.364 |
| T112 | BF16 | 128 | 2 | 2048 | varlen <= 4096 | 256 | 105.97 | 77.99 |
1.359 |
| R1 | E4M3 | 2 | 4 | 2048 | 4096 | 8 | 15.06 | 9.03 | 1.667 |
| R2 | E4M3 | 8 | 4 | 2048 | 4096 | 32 | 23.01 | 14.42 | 1.596 |
| R3 | E4M3 | 32 | 4 | 2048 | 4096 | 128 | 35.74 | 27.22 | 1.313 |
| R4 | E4M3 | 32 | 2 | 2048 | 16384 | 64 | 22.08 | 19.62 | 1.126 |
| R5 | E4M3 | 64 | 1 | 2048 | 8192 | 64 | 22.34 | 19.78 | 1.130 |
| R6 | E4M3 | 128 | 1 | 2048 | 16384 | 128 | 38.67 | 30.33 | 1.275 |
| R7 | E4M3 | 128 | 2 | 2048 | 8192 | 256 | 52.79 | 47.28 | 1.116 |
| R8 | BF16 | 2 | 4 | 2048 | 4096 | 8 | 17.16 | 11.61 | 1.478 |
| R9 | BF16 | 8 | 4 | 2048 | 4096 | 32 | 27.63 | 21.02 | 1.314 |
| R10 | BF16 | 32 | 4 | 2048 | 4096 | 128 | 70.02 | 44.29 | 1.581 |
| R11 | BF16 | 32 | 2 | 2048 | 16384 | 64 | 37.41 | 30.68 | 1.219 |
| R12 | BF16 | 64 | 1 | 2048 | 8192 | 64 | 37.71 | 30.84 | 1.223 |
| R13 | BF16 | 128 | 1 | 2048 | 16384 | 128 | 72.03 | 46.42 | 1.552 |
| R14 | BF16 | 128 | 2 | 2048 | 8192 | 256 | 109.97 | 85.18 | 1.291 |

🤖 Generated with [Claude Code](https://claude.com/claude-code)


## 🔍 Related Issues

None.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] The pre-commit hooks at their pinned versions (ruff 0.12.8, mypy
1.17.1) pass on every changed file.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing on sm_107a:
`tests/experimental/test_cake_rubin_dsv32_sparse_mla_decode.py` 206
passed; `test_cake_rubin_dsv32_sparse_mla_decode_api.py` 684 passed;
`tests/attention/test_trtllm_gen_mla.py::test_trtllm_batch_decode_mla_sparse`
1344 passed.
- [ ] This PR requires **full-scope** CI. Not required: the change adds
an experimental package and its explicit `backend="cake"` route.

Suggested CI test targets:
`tests/experimental/test_cake_rubin_dsv32_sparse_mla_decode.py
tests/experimental/test_cake_rubin_dsv32_sparse_mla_decode_api.py
tests/attention/test_trtllm_gen_mla.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM107 (sm_107a); the tests skip elsewhere.
- CUDA Toolkit: one that targets sm_107a; 13.4 or newer for the BF16
tests (validated on 13.5).
- Environment variables: none.
- Optional packages that must be installed for the tests to run rather
than skip: none.

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds
`flashinfer/experimental/cake_rubin_dsv32_sparse_mla_decode/`. Tracking
issue: none yet.
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan: to be opened with the maintainers.
- [x] Core changes are limited to a thin entry point: the
`backend="cake"` branch of the sparse MLA route in
`flashinfer/mla/_core.py`.
- [x] Tests live in `tests/experimental/` and were validated on sm_107a;
the package README has a runnable example.
- [x] Nothing is registered in `flashinfer/aot.py`, and the route is
reachable only through an explicit `backend="cake"`.
  - [x] **Test scope declared below.**

```experimental-tests
tests/experimental/test_cake_rubin_dsv32_sparse_mla_decode.py
tests/experimental/test_cake_rubin_dsv32_sparse_mla_decode_api.py
```

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an experimental Cake backend for DeepSeek-V3.2 sparse MLA decode
on Rubin (SM107), with E4M3 and BF16 support.
* Added split and persistent execution options, plus optional per-call
programmatic stream serialization.
* Added explicit `backend="cake"` routing for supported sparse MLA
calls. The experimental backend is not selected automatically or
included in autotuning.
* **Documentation**
* Documented supported inputs, output behavior, configuration limits,
and CUDA toolkit requirements.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ababa8f](https://github.com/flashinfer-ai/flashinfer/commit/ababa8f01b18dc349b3c68efa781b4bbd48aec4a)

- **作者**: Artem Perevedentsev
- **时间**: 2026-12-11T20:44:53Z
- **提交信息**: Revert fix(autotuner): keep the op's own bucket mapper under autotune(tuning_buckets=...) (#8545) (#10475)

This reverts PR https://github.com/flashinfer-ai/flashinfer/pull/8545

PR #8545 turned off `tuning_buckets` that was introduced in
https://github.com/flashinfer-ai/flashinfer/pull/2958. `tuning_buckets`
is required feature for vLLM to enable autotuning of gemm BF16 FI
kernels for these two PRs:
* https://github.com/vllm-project/vllm/pull/69907
* https://github.com/vllm-project/vllm/pull/64603

This PR restores the documented behavior of autotune(tuning_buckets=...,
round_up=...): every listed M bucket is profiled and stored under its
own cache key, lookups inside the context map runtime sizes onto the
listed buckets, and round_up selects the rounding direction. For
example, tuning_buckets=(8, 16, 24, 32) again gives four tuned entries,
including M=24.

**Compatibility note:** This revert changes the behavior introduced by
#8545. Callers tuning with custom `tuning_buckets` should use the same
buckets and `round_up` during inference, including after loading a saved
cache. Loading the cache does not restore these settings. Without a
matching context, each op uses its own mapper, so some tuned entries may
not be found and calls can fall back to default tactics. The general
vLLM-side fix is tracked in
[[vllm-project/vllm#73588](https://github.com/vllm-project/vllm/pull/73588)](https://github.com/vllm-project/vllm/pull/73588),
separately from the BF16 changes in
[[vllm-project/vllm#69907](https://github.com/vllm-project/vllm/pull/69907)](https://github.com/vllm-project/vllm/pull/69907).
This revert should be coordinated with the required caller-side fixes.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Custom tuning buckets can be combined with round-up mapping. Runtime
sizes map to the next configured bucket with round-up enabled, or the
previous bucket otherwise.
* **Documentation**
* Clarified that custom buckets replace the default list and specify
which sizes are profiled. Bucket mapping applies only within the context
where the override is set; provide the settings again when loading a
cache. Cache entries are shared by bucket size across different bucket
lists.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [abfa47e](https://github.com/flashinfer-ai/flashinfer/commit/abfa47e5efc4a3cfe93125796251014d348a874a)

- **作者**: Adrian
- **时间**: 2026-12-11T20:36:49Z
- **提交信息**: test(comm): isolate MNNVL allocator offset checks (#10645)

## 📌 Description

The MNNVL memory test assumes allocations begin at offset zero, but
earlier tests can leave the process-wide allocator partially occupied.
This makes its absolute-offset assertions fail even when allocation
behavior is correct.

Reserve a fresh virtual-address arena before checking offsets and
rollover, while preserving earlier live allocations. Exercise both an
empty allocation history and a preceding live 58 MiB allocation, then
explicitly release the test's allocations.

## 🔍 Related Issues

No separate tracking issue.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] Pre-commit is installed and hooks ran successfully on the changed
files.
- [ ] Full-repository pre-commit checks were run (changed files checked
only).

## 🧪 Tests

- [x] Regression tests have been added or updated.
- [ ] GPU validation completed.
- [ ] This PR requires **full-scope** CI.
      Reason: Targeted CI is sufficient.

Local validation: reproduced the original assertion using the actual
test method and allocator with a fake CUDA driver. After the change,
both allocation histories pass the full offset, rollover and cleanup
replay; the earlier allocation remains tracked until it is released.
This replay validates allocator bookkeeping, not GPU communication or
data correctness. Changed-file pre-commit hooks and the guardword scan
passed. Distributed GPU execution has not been run.

Suggested CI test targets: `tests/comm/test_mnnvl_memory.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: four GPUs with MNNVL support, on one node or four
compatible nodes.
- CUDA Toolkit: any toolkit supported by the existing MNNVL test.
- Environment variables: MPI must launch four ranks; retain the existing
distributed-test environment.
- Optional packages that must be installed for the tests to run rather
than skip: mpi4py, pynvml and the existing CUDA Python/driver
requirements; multi-node runs require working fabric handle exchange.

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

This changes test isolation only. It neither resets the allocator's
live-allocation maps nor changes production allocation behavior.

Prepared with assistance from OpenAI Codex.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded validation of memory behavior across scenarios with and
without existing allocations, including checks for offsets, tensors, and
rollover.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [204434a](https://github.com/flashinfer-ai/flashinfer/commit/204434aa879fa98fb4a2d8bce39f3637cfff8fcd)

- **作者**: Adrian
- **时间**: 2026-12-11T19:39:06Z
- **提交信息**: test: share file-backed logging across autotuner ranks (#10706)

<!-- .github/pull_request_template.md -->

## 📌 Description

Distributed autotuner tests read worker pipes sequentially. A verbose
rank can fill its pipe and block before reaching a collective while the
parent waits for another rank, causing a deadlock or timeout.

Use one shared subprocess launcher that redirects each rank's combined
stdout and stderr to a separate file. The launcher enforces a shared
deadline, cleans up workers, and includes every rank's exit status and
output in failure diagnostics. Migrate the remaining distributed
autotuner launchers to it, covering cache agreement, reduce exceptions,
preparation OOM, distributed phase checks, and CUPTI fallback. Exercise
the logging failure mode with CPU workers that each write 1 MiB before
rendezvous.

## 🔍 Related Issues

Follow-up to #10521.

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
- [x] All 71 cases across the four affected test targets passed locally.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: targeted testing covers the shared launcher and every migrated
caller; production code is unchanged.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/cpu/autotuner/test_autotuner_distributed.py
tests/cpu/autotuner/test_distributed_worker_output.py
tests/autotuner/test_autotuner_distributed_phases.py
tests/autotuner/test_cupti_distributed.py`

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: Any visible CUDA device for the CUPTI graph case.
The other modules ran with GPUs masked.
- CUDA Toolkit: A CUDA-enabled PyTorch environment for the CUPTI graph
case. No specific toolkit version is required by the launcher.
- Environment variables: None for an installed checkout. For the local
source checkout, the CUPTI worker scripts used the repository root on
`PYTHONPATH`.
- Optional packages that must be installed for the tests to run rather
than skip: PyTorch with Gloo and pytest. The CUPTI tests simulate CUDA
graph, event, and CUPTI calls; they do not validate real graph capture
or CUPTI integration.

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

Local validation covered 71 cases across the four targets. The 69 phase
and CPU cases passed with GPUs masked. Both CUPTI cases passed with a
CUDA device visible. Changed-file pre-commit hooks and the guardword
scan passed.

A local Gloo probe reproduced the monitored-barrier error when an
undrained pipe blocked a rank before the barrier. The same workers
completed with per-rank files.

Prepared with Codex assistance.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Improved consistency across distributed autotuner test runs, including
clearer diagnostics when worker processes time out or fail.
* Updated distributed profiling and worker-output checks to use the
shared test process runner.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [9bdded8](https://github.com/flashinfer-ai/flashinfer/commit/9bdded8ce53177e9f8cd9e8fdf230ea21b022a5b)

- **作者**: Yang Xu
- **时间**: 2026-12-11T19:17:26Z
- **提交信息**: perf(attention): ragged auto runs D64 and D512 prefill on cuDNN (SM10x; SM120 D512) (#10755)

<!-- .github/pull_request_template.md -->

## 📌 Description

`BatchPrefillWithRaggedKVCacheWrapper(backend="auto")` now runs **D64
and D512** on cuDNN:

- SM100 / SM103 / SM107: D64 and D512 join D128, D192x128 and D256 in
the cuDNN admission.
- SM120: D512 only. D64-D256 measure at parity with FA2 there, so they
stay on FA2.
- Both need cuDNN 9.29 or newer (`_cudnn_ragged_auto_wide_head_dims`);
older cuDNN keeps today's routing.

Before this PR, auto sent both to FA2. CUTLASS serves D64 but not D512.

### Measurements

- Setup: bf16, causal, NHD, CUDA-graph replay (median of 5 x 20
replays), every provider through FlashInfer's own wrapper.
- Shapes: 9 per head dim. Fresh prompts 1k-8k at batch 1-4, mixed
batches, a 64-request 512-token batch, and 512 / 4096-token chunks over
a 64k prefix.
- Heads: D64 is Llama-3.2-1B (32 / 8); D512 is a Gemma-4 global layer
(16 / 2).
- Stacks:
  - **rel**: cuDNN-FE 1.35.0 + cuDNN 9.29.0.40 (PyPI).
  - **dev**: cuDNN-FE develop + cuDNN 9.30 nightly.

| GPU | stack | D | cuDNN / FA2 (gm) | cuDNN / CUTLASS (gm) | cuDNN
fastest | auto / FA2, before -> after |
|---|---|---|---|---|---|---|
| B200 | rel | 64 | 0.60 | 0.77 | 8/9 | 1.00 -> 0.60 |
| B200 | rel | 512 | 0.47 | - | 9/9 | 1.02 -> 0.48 |
| B200 | dev | 64 | 0.60 | 0.77 | 8/9 | 1.00 -> 0.60 |
| B200 | dev | 512 | 0.47 | - | 9/9 | 1.01 -> 0.47 |
| B300 | rel | 64 | 0.50 | 0.72 | 8/9 | 1.00 -> 0.49 |
| B300 | rel | 512 | 0.45 | - | 9/9 | 1.01 -> 0.47 |
| B300 | dev | 64 | 0.50 | 0.73 | 8/9 | 1.00 -> 0.50 |
| B300 | dev | 512 | 0.45 | - | 9/9 | 1.00 -> 0.47 |
| Rubin (SM107) | rel | 64 | 0.50 | 0.63 | 8/9 | 1.00 -> 0.50 |
| Rubin (SM107) | rel | 512 | 0.51 | - | 9/9 | 1.01 -> 0.51 |
| Rubin (SM107) | dev | 64 | 0.50 | 0.63 | 8/9 | 1.00 -> 0.50 |
| Rubin (SM107) | dev | 512 | 0.52 | - | 9/9 | 1.01 -> 0.51 |
| RTX PRO 6000 (SM120) | rel / dev | 512 | 0.48-0.49 | - | 9/9 | 1.00 ->
0.50 |
| RTX PRO 6000 (SM120) | rel / dev | 64 | 1.05 | - | 3/9 | unchanged
(FA2) |

- Example, B200 rel, D512, 4 x 2048 fresh: cuDNN 623 us, FA2 1428 us.
- **Tail.** On SM10x, one D64 cell per part has CUTLASS ahead of cuDNN:
the mixed batch (1500 / 700 / 300 / 64 tokens), 1.17x on B300 and 1.28x
on B200. cuDNN is still 0.60-0.79x FA2 there, so auto improves on that
cell as well. On Rubin, one cell trails FA2 by 1.05x: D64, 64 x 512
fresh.
- **Not measured:** fp16, non-causal, and head groups other than the two
listed.

## 🔍 Related Issues

- Independent of #10247 / #10253 (the trtllm-gen ordering for the SM10x
wrapper auto). Those touch the D192x128 order, not D64 / D512.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Ran on the changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed:
`test_auto_takes_cudnn_for_wide_head_dims` (selection) and
`test_auto_wide_head_dims_match_reference` (run() output + base-2 LSE vs
an fp32 reference; D64/D512 x bf16/fp16 x causal/non-causal/window/sinks
x GQA/MHA). Passing on B200, B300, Rubin and RTX PRO 6000 (D512) with
both FE 1.35 + cuDNN 9.29 and FE develop + cuDNN 9.30.
- [x] All tests are passing:
`tests/attention/test_auto_backend_upgrade.py`.
  - 52 passed, 1 skipped on B200, B300 and Rubin.
  - 9 passed, 44 skipped on RTX PRO 6000.
- Both stacks. B200 dev first died with SIGBUS while another job shared
its JIT workspace on NFS; it passed 52 / 1 skipped when rerun alone.
- [ ] This PR requires **full-scope** CI, not targeted tests.

Suggested CI test targets:
`tests/attention/test_auto_backend_upgrade.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 / SM107 (D64 + D512); SM120 (D512)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cudnn-cu13 >= 9.29 (or cu12 equivalent),
nvidia-cudnn-frontend

## Reviewer Notes

- The version gate exists because the measurements cover only cuDNN 9.29
and 9.30.
- AI assistance: written with Claude Code (Claude Opus 5.5). The
measurements were run on ComputeLab B200, B300, Rubin and RTX PRO 6000
nodes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<sub>note to self: claude::53224545-9bd3-4a87-a65e-e2d689c95c1e —
"AUTOSCORE lead brief"</sub>


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Automatic backend selection can now choose cuDNN for additional wide
attention head dimensions on compatible GPUs. Support includes
64-dimensional and 512-dimensional head pairs on supported devices, with
512-dimensional pairs also available on select newer hardware. Existing
sequence-length and data-type requirements still apply, and unsupported
hardware continues to use other eligible backends.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9f55d19](https://github.com/flashinfer-ai/flashinfer/commit/9f55d19790f35c0083d295fa0b1c5c489b948c85)

- **作者**: Aarush Agarwal
- **时间**: 2026-12-11T19:07:51Z
- **提交信息**: fix(jit): CuTe-DSL disk cache fixes for failed exports and the mm_fp4 fingerprint (#10648)

## 📌 Description

Two fixes to the CuTe-DSL on-disk kernel cache.

**1. Return the in-process kernel after a failed export (#10646).**
When a cached object fails to load, `build_and_load()` recompiles. If
exporting the new kernel then fails (e.g. a read-only cache directory),
the old object and its `meta.json` survive, and `load()` retried that
same object. `_cached_entry` re-raises loader errors for the current
cache generation, so the old object's loader error escaped even though a
usable kernel had just been compiled. `JitSpecCuteDsl` now records
whether its own export failed and, in that case, `load()` returns the
in-process kernel without consulting the disk. After a successful export
`load()` still prefers the reloaded artifact, so unsupported-arch
callables keep failing at build time. Both export paths are covered,
with and without `export_compile_fn`.

**2. Fingerprint `kernels/epilogue_utils.py` for mm_fp4 (#10626).**
The SM103 block-scaled GEMM imports its epilogues from
`epilogue_utils.py`, which `_blockscaled_gemm_cache_key_files()` did not
list, so editing it left a warm cache serving stale mm_fp4 kernels. The
file is added, plus a test that walks the imports of every listed kernel
file (including function-local imports) and requires each
`flashinfer.gemm.kernels` module reached to be listed.

## 🔍 Related Issues

Fixes #10646
Fixes #10626

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [ ] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

(Ran `ruff check` and `ruff format --check` with ruff 0.12.8 on the
changed files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

  Suggested CI test targets: `tests/cpu/jit/test_cute_dsl_cache.py`

`tests/cpu/jit/test_cute_dsl_cache.py`: 91 passed (Ubuntu 22.04 aarch64,
nvidia-cutlass-dsl installed). The three new test cases fail on main.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: any (CPU-only tests)
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: nvidia-cutlass-dsl (the file uses
`pytest.importorskip("cutlass")`)

## Reviewer Notes

- Existing mm_fp4 and mm_mxfp8 disk caches are rebuilt once, since the
mm_mxfp8 list builds on the mm_fp4 list.
- The mm_fp4 runner on main also dispatches the SM107 kernel, whose file
is added to the fingerprint by #10043. That PR conflicts with this one
on one line (keep both entries). The new import-graph test stays green
once SM107 is listed.
- `epilogue_utils` lazily imports
`flashinfer.quantization.quantization_cute_dsl_utils`, which is outside
`gemm.kernels` and not enforced by the test. Only the MXFP8-output
epilogue uses it, and mm_fp4 emits bf16/fp16 only.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved reliability when loading compiled GEMM kernels if saving a
newly compiled kernel to the cache fails. The available in-process
kernel can still be used, while the existing cached object remains
unchanged.
* Updated cache invalidation so changes in additional kernel-related
source files are recognized, reducing the chance of reusing outdated
compiled kernels.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [be26535](https://github.com/flashinfer-ai/flashinfer/commit/be26535634c5a10bb73b1bcb96f440e9c586a0fd)

- **作者**: Abdullah Madoun
- **时间**: 2026-12-11T19:07:32Z
- **提交信息**: Fix cluster counting in CuTe DSL masked grouped GEMM (#9697)

<!-- .github/pull_request_template.md -->

## 📌 Description

The persistent scheduler (`MaskedScheduler` in
`flashinfer/gemm/kernels/grouped_gemm_masked_blackwell.py`) advances in
cluster units (`bidz`, stepped by `num_persistent_clusters`) and maps
`cur_cluster_coord` to CTA tile coordinates via `cur_cluster_coord *
cluster_shape_mn + cta_id_in_cluster`, but previously bounded and
decoded per-expert work using CTA tile counts (`ceil(masked_m /
c_tiler[m_mode]) * problem_shape_ntile_mnl[n_mode]`). For clusters
containing more than one CTA, this assigned extra tiles beyond the
expert’s rounded cluster extent.
Fixes #
Compute the masked M extent (`ceil_div(masked_m[batch_idx],
c_tiler[m_mode] * cluster_shape_mn[m_mode])`) and the N extent
(`problem_layout_ncluster_mnl.shape[n_mode]`) in cluster units, then use
those counts for the batch scan, validity check, and coordinate mapping.
This fixes the shared scheduler used by Blackwell and Rubin.

## 🔍 Related Issues

Closes #9629.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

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
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/gemm/test_masked_scheduler_clusters.py
tests/gemm/test_cute_dsl_blockscaled_gemm.py`

- **CPU regression tests
(`tests/cpu/gemm/test_masked_scheduler_clusters.py`):** Passed 3/3 (0
skipped) with the fix (`cluster_shape_mn` `(2, 1)`, `(1, 2)`, and `(2,
2)` with `is_swap_ab=True`). All three failed on base revision
`855eece4` with excess scheduled work.
- **Pre-commit & formatting:** Changed-file pre-commit checks and `git
diff --check` passed.
- **Blackwell B200 GPU verification (Modal app
`ap-NpSX5eGBYqwjQ9DTva1yMV`, `NVIDIA B200` SM100, `torch 2.15.0+cu132`,
`nvidia-cutlass-dsl 4.8.1`):**
- End-to-end GPU correctness
(`tests/gemm/test_cute_dsl_blockscaled_gemm.py`): **7/7 passed, 0
skipped** — all six cluster-shape cases
(`test_grouped_gemm_nt_masked_cluster_shapes` across `cluster_shape_mn`
in `[(2, 1), (1, 2), (2, 2)]` and `is_swap_ab` in `[False, True]`) and
`test_grouped_gemm_nt_masked_scheduler_empty_experts` passed.
- On-device scheduler work count probe: measured **12 scheduled CTA tile
assignments** on B200 (`sum(tile_sched.num_tiles_executed)`) versus **16
predicted analytically from the old scheduler's tile-counting formula**
for `cluster_shape_mn = (2, 1)`, `M = 512`, `N = 256`, `c_tiler = (128,
128)`, and `masked_m = [384, 128]`. (Note: this is a scheduler work
count measured in a standalone scheduler probe kernel; the persistent
GEMM launch grid is unchanged by this patch.)

## Reviewer Notes

- `grouped_gemm_masked_rubin.py` imports `MaskedScheduler` and
`MaskedSchedulerParams` from `grouped_gemm_masked_blackwell.py`, so the
code path is shared with Rubin (SM107), though hardware validation in
this run was performed on Blackwell (B200 / SM100).
- Developed and verified with AI assistance.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Corrected masked grouped GEMM scheduling across supported cluster
shapes, including configurations with swapped operands. Results now
match the single-CTA cluster reference for tested layouts, preventing
output inconsistencies when changing cluster configurations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [9d3c6d4](https://github.com/flashinfer-ai/flashinfer/commit/9d3c6d4f7df451c5d1133d3bc316d2202956738f)

- **作者**: Theodore-Liu
- **时间**: 2026-12-11T19:07:14Z
- **提交信息**: fix(gemm): size A_scale per M bucket when tuning bmm_mxfp8 on cuDNN (#10540)

<!-- .github/pull_request_template.md -->

## 📌 Description

`bmm_mxfp8(backend="cudnn")` is tuned with
`_FP8_GEMM_SM100_TUNING_CONFIG`. That config sizes `A` and `out` for the
M bucket being profiled. It has no constraint for `A_scale` (input 2),
so the autotuner reuses the caller's `A_scale` in its profiling
launches. The cuDNN graph reads `A_scale` as `[b, pad128(M), pad4(k /
32)]` for the profiled M. So when a bucket is larger than the caller's
M, cuDNN reads past the end of `A_scale`. Buckets larger than the
caller's M come from `autotune(tuning_buckets=...)`. The default buckets
end at the caller's M, so tuning without `tuning_buckets` is not
affected.

Measured on an RTX 5090 with cuDNN 9.24, on main: an M=1 call with
`k=256` has a 1024-byte `A_scale`, the length the graph reads for M=1.
Tuned with `tuning_buckets=(1, 2048)`, it profiles the cuDNN graph with
`A` of shape `(1, 2048, 256)`. Those launches (92 of the 186 cuDNN
launches of the run) are passed the same 1024-byte `A_scale`, and the
graph reads 16384 bytes. To see whether that read changes the output, a
second run made `A_scale` the first 1024 bytes of a larger buffer and
filled the bytes after it. With 255 (NaN in E8M0), each M=2048 profiling
launch wrote NaN to 1920 of its 2048 output rows, rows 128 to 2047. With
127 (1.0), none did. With this PR, none of the 186 launches gets an
`A_scale` shorter than the graph reads.

This PR adds `_BMM_MXFP8_CUDNN_TUNING_CONFIG`. It repeats the M buckets
and the `out` and workspace constraints of
`_FP8_GEMM_SM100_TUNING_CONFIG`, and adds a constraint that sizes
`A_scale` for the profiled M as the graph reads it: `b *
_mxfp8_swizzled_scale_len(M, k, SfLayout.layout_128x4)`, which is `b *
pad128(M) * pad4(k / 32)`. The existing
`_BMM_MXFP8_CUTE_DSL_TUNING_CONFIG` already does the same for the CuTe
DSL backend. The cuDNN MXFP8 runner and `mxfp8_gemm_sm100` (the function
`bmm_mxfp8` calls for its cuDNN backend) use the new config. `bmm_fp8`
is not changed: its scales are per-tensor and so do not grow with M, and
it keeps `_FP8_GEMM_SM100_TUNING_CONFIG`. Besides the cache key (next
paragraph), the PR changes only the size of the `A_scale` the profiling
launches get; how the caller's own `A_scale` is checked is not changed.

The autotuner's cache key records a constrained dimension as -1, so the
`A_scale` length in the key of a cuDNN MXFP8 entry changes from the
caller's length to -1. Entries tuned before this change no longer match
and are tuned again.

The new GPU test skips outside SM10x, and neither the fix nor that test
has run on an SM10x GPU.

## 🔍 Related Issues

None.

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

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting point for `@flashinfer-bot run
<targets>` / `/bot run <targets>`, reviewers may adjust):
`tests/gemm/test_bmm_mxfp8.py`

New tests in `tests/gemm/test_bmm_mxfp8.py`:

- `test_bmm_mxfp8_cudnn_autotune_a_scale_covers_profiled_m` (GPU): tunes
an M=1 call with `tuning_buckets=(1, 1000)`, records the shapes of `A`
and the lengths of `A_scale` passed to the cuDNN MXFP8 runner, and
checks that M=1000 was profiled; the M=2048 measurement above is a
separate reproduction. It compares those lengths with the swizzled scale
`mxfp8_quantize` returns for an `A` of the same shape (`b = 1`). It
skips outside SM10x, as the file's other cuDNN tests do, and when cuDNN
is not available.
- `test_bmm_mxfp8_cudnn_tuning_buckets_cover_graph_reads` (no GPU
needed): records the tuning config `mxfp8_gemm_sm100` passes to the
autotuner and checks that its `A_scale` constraint is at least `b *
pad128(M) * pad4(k / 32)` for the default M buckets and for buckets
above the caller's M, like the CuTe DSL test beside it.

On an RTX 5090 (SM120, torch 2.14.1+cu130, cuDNN 9.24) the GPU test
skips. With its SM10x skip changed to SM12x for this run,
`tests/gemm/test_bmm_mxfp8.py` gives: with `gemm_base.py` from main,
both new tests fail (2 failed, 14 passed, 15 skipped); with this PR, 16
passed and 15 skipped. With the skip as submitted, on the RTX 5090:
`tests/gemm/test_bmm_mxfp8.py` 10 passed, 21 skipped; `tests/cpu` 13083
passed, 50 skipped, 1 xfailed; `pre-commit run --all-files` passes. The
GPU test has not run on an SM10x GPU; a CI run of
`tests/gemm/test_bmm_mxfp8.py` on an SM10x runner would be its first run
there.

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

**AI assistance.** This change was developed with the help of an AI
coding assistant. I reviewed the AI-generated code, tests and text in
this PR, and I take responsibility for the change as submitted.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Improvements**
* Improved cuDNN tuning for MXFP8 batched matrix multiplication across a
wider range of input sizes, including cases where profiling uses larger
matrix dimensions.
* Tuning now accounts for the required scale-buffer capacity and avoids
treating workspace allocation size as a cache distinction.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Jingze Liu <110184138+Theodore-Liu@users.noreply.github.com>

### [f6a55c1](https://github.com/flashinfer-ai/flashinfer/commit/f6a55c1803a6c826f72a28535436f78fa56dfaa1)

- **作者**: 邓伟键
- **时间**: 2026-12-11T19:06:55Z
- **提交信息**: perf(gemm): prefer native SM120 cuDNN plan on untuned bf16 x fp4 prefill (#10322)

## Summary

On SM120, cuDNN can rank legacy `sm80` plans ahead of the native engine
for untuned BF16 × FP4 prefill. Fixes #10248

## Changes

- In `flashinfer/gemm/gemm_bf16_fp4_cudnn.py`, apply the preference on
cuDNN >= 9.24 for SM120 shapes with `m >= 128` and `m * n >= 512 *
1024`.
- Find the native engine from the first knobless backend `FALLBACK`
plan. Deselect only earlier parameterized plans, guarding substring
collisions and retaining the heuristic tile choice and fallback plans.
Tuned calls, decode, and small grids keep their existing selection.

## Verification

- RTX PRO 6000 Blackwell, cuDNN `9.28.0`: `pytest
tests/gemm/test_mm_bf16_fp4.py -k "cudnn or sm120"` gave 123 passed.
`pytest tests/gemm/test_cudnn_knob_tactics.py
tests/gemm/test_mm_bf16_fp4.py -k "knob or finalize or sm120"` gave 8
passed. cuDNN `9.27.0` SM120 tests gave 5 passed, and the final Linux
CPU checks gave 3 passed.
- `2048 x 4096 x 14336` improved from 6170.9 us to 1326.9 us (4.65x) on
cuDNN `9.28.0` and from 8828.3 us to 1103.0 us (8.00x) on `9.27.0`.
Decode and small-grid workloads kept `sm80`.
- [x] Added and ran tests. Installed hooks and passed pre-commit on
changed files.
- [ ] Full-scope CI required. Targeted CI:
`tests/gemm/test_mm_bf16_fp4.py tests/gemm/test_cudnn_knob_tactics.py`.
- [ ] Experimental track.

AI assistance: AI tools helped analyze the issue and draft the change
and tests under my direction, verification, and review.

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance Improvements**
* Improved BF16×FP4 matrix multiplication performance on supported
NVIDIA SM120 GPUs for qualifying larger workloads by refining cuDNN plan
selection.
* Existing behavior is preserved for other devices, smaller workloads,
and explicitly selected tactics.
* **Tests**
* Added coverage for SM120 plan selection and BF16×FP4 matrix
multiplication across prefill and decode shapes.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: viking <emmmvkdeng@gmail.com>

### [b24ab72](https://github.com/flashinfer-ai/flashinfer/commit/b24ab725c1146f051c6b8009ceb9844561d53430)

- **作者**: Sam
- **时间**: 2026-12-11T19:06:36Z
- **提交信息**: test: derive PDL ordering tests from per-API static operand declarations (#8127)

<!-- .github/pull_request_template.md -->

## 📌 Description

Implements #7598 for the GEMM APIs that honor `pdl` and for the
quantize, norm and softmax APIs fixed in #6322.

**Declaration.** `@flashinfer_api` takes `pdl_static`: the tensor
parameters that the preceding kernel never writes, such as weights,
which a PDL launch may read before `griddepcontrol.wait`. Every other
tensor parameter must be read after the wait, and the buffers a call
writes (`out`, in-place operands) must be written after it. This is the
contract #6799 states for the norms, now attached to each API:

```python
@flashinfer_api(trace=mm_bf16_trace, pdl_static=("b",))
def mm_bf16(a, b, bias=None, pdl=False, out=None, ...):
```

| API | `pdl_static` |
|---|---|
| `mm_bf16`, `tgv_gemm_sm100` | `b` (and `b_descale` for TGV) |
| `mm_fp4`, `mm_bf16_fp4` | `b`, `b_descale` |
| `tinygemm_bf16` | `weight` |
| `mm_M1_16_K7168_N256`, `mm_M1_16_K6144_N256` | `mat_b` |
| `rmsnorm_quant`, `fused_add_rmsnorm_quant` | `weight` |
| `fp4_quantize`, `nvfp4_quantize`, `softmax` | none |

**Tests.** `tests/trace/test_pdl_contract.py` reads the tensor
parameters from each API's signature and generates, per backend and
shape, in eager and CUDA-graph mode:

- RAW, for every tensor parameter not in `pdl_static`: the producer
writes it late into storage that holds NaN until then; every output must
match a synchronized run bitwise.
- WAR, for `out` and in-place operands: the producer snapshots them
late; the snapshot must hold the pre-call bytes.

The registry entry for an API only says how to call it (backends,
shapes, builders for inputs the trace template's `init` does not
create). The harness is the one #6799 added, moved unchanged from
`tests/utils/test_norm.py` to `tests/trace/test_helpers/pdl_race.py`.
`FLASHINFER_PDL_ASSUME_PRODUCED=1` tests the `pdl_static` parameters
too, which lists the kernels that read them early.

Known races are non-strict xfails. Whether a run hits a race depends on
the GPU and the launch mode (in a GB10 run, the `mm_fp4` cutlass `alpha`
race showed under CUDA graphs but not eagerly), so a passing run is
reported as XPASS without failing, and an entry is removed by hand once
its fix lands:

| API, backend | Operand | Fixed by |
|---|---|---|
| `mm_fp4` cutlass | `alpha` | NVIDIA/cutlass#3786 |

The `bias` and `alpha` races fixed by #9145, #7591 and #7288 have no
entry.

On the SM107 CI lane the CUDA graph capture of `mm_bf16` tinygemm is
invalidated by an earlier operation (#10527). `_CAPTURE_FAILURES` xfails
only that capture, and only when the error is a capture failure; eager
runs and other GPUs still assert.

Also:

- `_mm_fp4_init` passes `b` and `b_descale` as transposed views, as
`tests/gemm/test_mm_fp4.py` does. With `.T.contiguous()` every backend
rejected the layout. The JSON under `fi_trace_out/` changes accordingly.
- `mm_M1_16_K6144_N256_trace` gets an `init`, and the shared router init
builds `mat_b` column-major and `out` as float32, as both router GEMMs
require.
- `nvfp4_quantize` gets annotations on `a` (`torch.Tensor`) and
`a_global_sf` (`Union[torch.Tensor, float]`); without them the test
could not tell they are tensors. The non-per-token CUDA path, which
needs a tensor, now raises `TypeError` for a float instead of failing
with `AttributeError`.
- The `mm_bf16` and `tinygemm_bf16` `pdl` docstrings name only `b` /
`weight` as read before the wait, matching `pdl_static`; the bias caveat
is gone since #9145.

## 🔍 Related Issues

Implements #7598. Uses the contract and harness from #6799. Related:
#3605.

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
reviewers may adjust): `tests/trace/test_pdl_contract.py
tests/utils/test_norm.py
tests/trace/test_fi_trace_template_consistency.py
tests/trace/test_template_registry.py`

Current head on B200 (SM100), in the CI image
`flashinfer-ci-cu130:20261124-98c130a` after
`scripts/infra/setup_test_env.sh`, on the PR merged with main as CI runs
it:

| | B200 (SM100) |
|---|---|
| `test_pdl_contract.py` | 345 passed, 318 skipped, 4 xfailed (`mm_fp4`
cutlass `alpha`), 0 xpassed |
| all four suggested targets | 3845 passed, 326 skipped, 4 xfailed |

Earlier runs, on older bases and before the fixed entries were removed:

| | B300 (SM103) | RTX 5080 (SM120) |
|---|---|---|
| `test_pdl_contract.py` | 303 passed, 334 skipped, 30 xfailed | 271
passed, 382 skipped, 14 xfailed |
| same, `FLASHINFER_PDL_ASSUME_PRODUCED=1` | 72 failed (below) | 20
failed (tinygemm only) |
| `test_norm.py -k "output_contract or pdl_race or pdl_waits or
pdl_matches or quant"` | 787 passed | 774 passed, 13 skipped |
| `test_fi_trace_template_consistency.py`, `test_template_registry.py` |
1146 passed, 2 skipped | 1160 passed |

Skips are backends or shapes a GPU does not support, and the WAR test
for APIs that only write buffers they allocate. Only
`BackendSupportedError` and `NotImplementedError` skip; calls that fail
otherwise are listed in the registry with a reason: the GPUs
`fp4_quantize`, `nvfp4_quantize` (uninitialized output below SM100) and
`tgv_gemm_sm100` (`ValueError` elsewhere) run on, and
`mm_fp4(backend="cutlass")` without `alpha`.

On a main from before #6322, the new tests fail for the global scale of
`fp4_quantize` and `nvfp4_quantize` and the temperature of `softmax`
(almost every output element wrong), the reads #6322 moved below the
wait.

<details>
<summary>Kernels that read <code>pdl_static</code> parameters before the
wait (B300, <code>FLASHINFER_PDL_ASSUME_PRODUCED=1</code>)</summary>

| API, backend | Parameter |
|---|---|
| `mm_bf16` tgv, tinygemm, cute-dsl | `b` (cute-dsl at M = 1 without
bias selects a kernel that waits) |
| `tgv_gemm_sm100` | `b` |
| `tinygemm_bf16` | `weight` |
| `mm_bf16_fp4` cute-dsl SM100 | `b`, `b_descale` |

These are the reads `pdl_static` allows. On the 5080 only tinygemm
reaches them; the others are SM100-class kernels.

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

- **Where the declaration lives.** #7598 put it on the `TraceTemplate`
inputs. Implementing that showed the templates drift from the
signatures: `mm_bf16` and `mm_fp4` did not list `bias` and `alpha`,
scales passed as tensors are declared `Scalar`, and a misdeclared
operand hid a race. Declaring on the function keeps the operand list
exact; the template is only used to build inputs.
- **Bias.** It is not in `pdl_static`, so a kernel that reads it before
the wait fails the RAW test. The tinygemm (#9145) and warp split-K
(#7591) reads now wait.
- **Follow-up.** Extend the registry to more APIs and fix the races it
turns up.
- **Two helpers.** `tests/utils/test_helpers/pdl.py` (`late_store`, from
#6322 and #7188) and the new `pdl_race.py` (#6799's harness) overlap. I
kept both to leave existing tests unchanged; I can merge them in a
follow-up.
- `FLASHINFER_NORM_PDL_REPEATS` is now `FLASHINFER_PDL_RACE_REPEATS`,
since the harness is no longer norm-only. Nothing in CI sets it.
- Not covered yet: cluster top-k (#7288) and the SM120 grouped GEMMs
(#7188) have no trace template, so they cannot be registered without
one. Kernel chains inside one API (MoE) need their own tests, as #7598
notes.




<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* The API decorator now accepts a `pdl_static` option to identify inputs
that are not produced by a preceding kernel.
* **Bug Fixes**
* Updated PDL input handling across GEMM, router GEMM, and normalization
operations.
* Global-scale FP4 quantization now raises a `TypeError` when given a
non-tensor scale; per-token quantization still accepts host-side floats.
* **Improvements**
* GEMM tracing preserves transposed weight views and uses float32 router
outputs.
  * GLM-MoE-DSA is now supported in GEMM tracing.
* PDL guidance clarifies which inputs may be read early and when PDL
should be disabled.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: almightychang (Sam, Joochul Chang) <almightychang@icloud.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a728862](https://github.com/flashinfer-ai/flashinfer/commit/a728862944598492196a68d31b62464deceb3dc7)

- **作者**: Yang Xu
- **时间**: 2026-12-11T19:06:17Z
- **提交信息**: test(gemm): pairwise regular grid for groupwise FP8 / MXFP4 GEMM tests (#10653)

## 📌 Description

`tests/gemm/test_groupwise_scaled_gemm_fp8.py` and
`tests/gemm/test_groupwise_scaled_gemm_mxfp4.py` collect 4,186 and 3,456
cases, mostly as full Cartesian products of shape axes. Those shapes are
runtime arguments of a small number of compiled kernels. This PR moves
the large grids to `parametrize_product`:

- **Regular (PR) lane:** pairwise or explicit cases chosen per code
path.
- **`--full` (nightly):** the original Cartesian grids, case for case.

No axis value is removed and no test body changes.

Per test (regular lane):

- `test_fp8_groupwise_gemm` (1000 → 116): shapes are paired **per
backend**, over that backend's valid shapes and scale modes:
  - cutlass: MN and K, each mode with its own pairwise shape cover
  - trtllm: MN, K % 256 == 0
  - cute-dsl: MN
  - cuTile: its curated shape set

  Previously 638/1000 cases were backend skips on every architecture.
- `test_fp8_blockscale_gemm` (250 → 28): pairwise.
- `test_fp8_groupwise_group_gemm` (2400 → 47): per-backend pairwise.
cuTile keeps its curated (n, k) pairs.
- `test_fp8_groupwise_group_deepgemm` (96 → 8): explicit list of every
(m, group_size) pair with `m // group_size >= 128`. Every other case
returns before doing any work. Every (n, k) is kept.
- `test_fp8_groupwise_batch_deepgemm_masked` (192 → 25): pairwise for
group_size ≤ 8. Group sizes 64/128/256 run at small (n, k) only, because
their large-(n, k) fp32 references need tens of GB.
- `test_fp8_groupwise_gemm_sm120_tile_selection` (78 → 39): every (m, n)
pair is kept, because tile choice depends on both through the wave
count. The scale layout alternates.
- `test_mxfp8_mxfp4_groupwise_group_gemm` (3456 → 54): pairwise shapes.
Each case already sweeps every tile_n / tile_k / mma_sm / swap_ab
kernel, and the GPT-OSS shape (n=2879, k=2880, both padded) runs for
every fp8_dtype × out_dtype kernel.

| File | Regular cases | `--full` cases |
|---|---|---|
| test_groupwise_scaled_gemm_fp8.py | 4186 → 433 | 4186 → 4186 |
| test_groupwise_scaled_gemm_mxfp4.py | 3456 → 54 | 3456 → 3456 |

What the PR lane no longer sees: shape *triples* within one compiled
kernel. Every value and every pair of values is still covered per
backend and scale mode. Large-group × large-(n, k) masked DeepGEMM cases
and the second scale layout for each SM120 (m, n) pair run nightly only.

## 🔍 Related Issues

Part of the test-grid reduction effort (regular lane cut to expected
usage; full grids under `--full`).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --files
<changed files>` and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/gemm/test_groupwise_scaled_gemm_fp8.py
tests/gemm/test_groupwise_scaled_gemm_mxfp4.py`

Validation (pytest-reported time; same environment and warm JIT cache
before and after):

| GPU | File | Before | After |
|---|---|---|---|
| SM100 (68-SM part, functionality only, not a perf number) | fp8 | 2096
passed, 2090 skipped, 66.5 s | 260 passed, 149 skipped, 31.0 s |
| SM100 (same) | mxfp4 | 3456 passed, 292.9 s | 54 passed, 5.4 s |
| H100 | fp8 | 14 passed, 4172 skipped, 4.1 s | 14 passed, 395 skipped,
0.5 s |

- About 20 s of the remaining fp8 time is the untouched
`test_grouped_cute_dsl_*` compile tests.
- None of these APIs has an SM90 path, so on Hopper the change only
removes collection and skip overhead.
- `--collect-only --full` yields the same case counts as before.
- Not run here: cuTile cases (`cuda-tile` not installed; they skip
before and after), cute-dsl variants for other architectures, and
SM120-only tests. These were verified by collection only.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100/103 for most cases; SM120/121 for the SM12x
tests
- CUDA Toolkit: any
- Environment variables: none (`--full` restores the full grids)
- Optional packages that must be installed for the tests to run rather
than skip: `cuda-tile` (cuTile cases), `nvidia-cutlass-dsl` (grouped
CuTe-DSL tests)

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

- `test_fp8_groupwise_gemm`: CUTLASS now builds the pairwise shape cover
separately for the MN and K scale layouts, so K-major keeps large (n, k)
pairs (+24 regular cases).
- SM100 (68-SM dev part, functionality only), new head:
`test_fp8_groupwise_gemm` 82 passed / 34 skipped.

- A pre-existing gap, not changed here:
`test_fp8_groupwise_group_deepgemm` never exercises group sizes
64/128/256 in either lane, because m ≤ 1024 makes `m // group_size <
128` and the test returns early. Covering DeepSeek-style 256-expert
grouping would need new m values; that is left as a follow-up.
- This PR was prepared with AI assistance (Claude Code). The grids were
chosen by reading the kernel dispatch (`csrc/gemm_groupwise_sm100.cu`,
`include/flashinfer/gemm/gemm_groupwise_sm120.cuh`,
`csrc/group_gemm_*_groupwise_sm100.cu`, `flashinfer/gemm/gemm_base.py`)
and downstream usage (SGLang's `gemm_fp8_nt_groupwise` caller: trtllm on
SM100, cutlass MN-major on SM120).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- note to self: claude::2a1ffc5e-8fc2-45e3-8d42-0a6788a7c0cc —
"Spectraweaver guide worker GRIDCUT brief" -->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Refined GEMM test coverage with paired shape combinations and
backend-specific case selection, including bounded case sets for
DeepGEMM tests.
* Added an MXFP4 shape case across FP8 input and output dtype
combinations.
* Updated regular groupwise GEMM cases to use K values divisible by 256
for TRT-LLM and K-major scales for cuTile.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [cd661fe](https://github.com/flashinfer-ai/flashinfer/commit/cd661fea4f9b81c682723b016b80910dde09f1d1)

- **作者**: Jungjun Hur
- **时间**: 2026-12-11T19:05:58Z
- **提交信息**: fix(gemm): add TMEM load waits in Blackwell CuTe-DSL grouped GEMM kernels (#10537)

## 📌 Description

Add `cute.arch.fence_view_async_tmem_load()` (`tcgen05.wait::ld`) after
each asynchronous TMEM-to-register copy (`tiled_copy_t2r`) before
reading `tTR_rAcc` / `tTR_rAcc_gate`, matching #9860 and #10270:

- `flashinfer/gemm/kernels/grouped_gemm_masked_blackwell.py`: epilogue
subtile load (ungated and gated SwiGLU paths).
- `flashinfer/gemm/kernels/grouped_gemm_contiguous_blackwell.py`: all 4
`tiled_copy_t2r` load sites (`fused_epi`, `scale_kg > 1`, `scale_kg <=
1`, and dedicated epilogue warps).
- `tests/gemm/test_grouped_gemm_blackwell_tmem_sync.py`: PTX sync checks
across all 5 kernel configs plus checker self-tests.

## 🔍 Related Issues

Refs #10511 (Blackwell kernels only; `grouped_gemm_masked_rubin.py` is
left for the #10270 author's follow-up).
Related: #9860, #10270.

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
`tests/gemm/test_grouped_gemm_blackwell_tmem_sync.py
tests/gemm/test_grouped_gemm_masked_fused_epilogue.py
tests/gemm/test_cute_dsl_blockscaled_gemm.py`

Verified on an NVIDIA B200 (SM100, `cu130`, `cutlass 4.9.0`):
- `tests/gemm/test_grouped_gemm_blackwell_tmem_sync.py`: `5 failed, 1
passed` before patch -> `6 passed` after patch.
- Numerical regression (`test_grouped_gemm_masked_arch_gate.py`,
`test_cute_dsl_blockscaled_gemm.py::test_grouped_gemm_nt_masked_scheduler_empty_experts`,
`test_grouped_gemm_masked_fused_epilogue.py`,
`test_groupwise_scaled_gemm_fp8.py`): `32 passed`.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 (Blackwell)
- CUDA Toolkit: any supported by `nvidia-cutlass-dsl` (tested on cu130)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl`

## 🔬 Experimental Track

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved synchronization in Blackwell grouped GEMM operations so
accumulator results are ready before processing. This applies to both
masked and contiguous GEMM workflows, including their different
processing paths.
* **Tests**
* Added validation of synchronization in generated GPU instructions for
masked and contiguous grouped GEMM configurations, including gated and
ungated masked cases. These checks run when the required CUDA
environment and supported hardware are available.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: jjhur <soss3264@gmail.com>

### [adf6eee](https://github.com/flashinfer-ai/flashinfer/commit/adf6eeea0c0a93d14be24bf4cabaf5d72f8deba7)

- **作者**: donguk.lim
- **时间**: 2026-12-11T18:25:11Z
- **提交信息**: fix(trtllm-gen): use static tile scheduler for SM103 ragged context FMHA (#9880)

## 📌 Description

This PR applies the #9702 workaround for #9700 to the **ragged KV**
context path. On **SM103**, `trtllm_ragged_attention_launcher` now uses
`TileScheduler::Static` instead of `TileScheduler::Persistent`. Other
architectures and the generation path are unchanged.

### Why

The SM103 ragged `…SeparateQkv…PersistentContext` kernels have the same
defect as the paged ones (#9700), as reported in #9728.
`compute-sanitizer --tool synccheck` reports `Missing wait` followed by
a launch failure once a CTA processes more than one tile, and also when
its first tile is empty. With Static, the error count is 0.

B300, flashinfer-python 0.7.4 (same cubin set as `main`), fp8 Q/K/V, 12
heads, head_dim 192/128, `return_lse=True`:

| case | q_lens / kv_lens | Persistent | Static |
|---|---|---|---|
| single tile | [200] / [200] | 0 | 0 |
| #9728 control | [256, 256] / [4096, 4096] | 0 | 0 |
| #9728 repro (48 CTAs, empty 2nd q-tile) | [300, 100] / [4096, 2048] |
896 + launch failure | 0 |
| multi-tile (480 CTAs > 148 SMs) | [10240] / [10240] | 2,240 + launch
failure | 0 |

I additionally checked if there exists same issue in other places. but
it seems no place except (persistent kernel in paged KV cache path,
ragged KV cache path)
- The SM103 generation kernels that still use Persistent (decode,
spec-decode, tiny-KV GQA) are synccheck-clean with multi-tile CTAs.

### Why Static is safe

- **Kernels exist:** all 90 SM103 ragged `…PersistentContext` cubins
have a matching `…StaticContext` cubin.
- **Correctness:** outputs are bit-identical to Persistent on all cases
above.
- **Speed:** FMHA kernel latency (CUPTI, median of 100 calls × 5 runs).
Ragged and paged were measured under the same conditions: fp8, 24/4
heads, head_dim 128, causal.

| shape (q_lens / kv_lens) | ragged Persistent → Static | ragged Δ |
paged Persistent → Static | paged Δ |
  |---|---|---|---|---|
| tiny batch: [1, 63, 64, 65] / [1, 127, 64, 129] | 6.9 → 6.7 µs | −0.3
µs (−4 %) | 7.5 → 7.1 µs | −0.4 µs (−6 %) |
| mid-size batch: [1024, 777, 2048, 151] / [40000, 777, 8448, 9999] |
347 → 359 µs | +12 µs (+3.5 %) | 349 → 364 µs | +15 µs (+4.4 %) |
| single 10K request: [10240] / [10240] | 367 → 378 µs | +11 µs (+3.0 %)
| 382 → 418 µs | +37 µs (+9.6 %) |
| long-KV batch: [5184, 4000, 3504, 2000] / [297126, 4000, 20000, 2100]
| 9.82 → 9.70 ms | −0.12 ms (−1.2 %) | 10.16 → 9.98 ms | −0.17 ms (−1.7
%) |
| long-KV batch: [29376, 1000, 640, 250] / [288875, 1000, 7000, 250] |
43.90 → 43.55 ms | −0.35 ms (−0.8 %) | 45.13 → 44.48 ms | −0.65 ms (−1.4
%) |
  | **geomean of 10 shapes** | | **+0.2 %** | | **+0.6 %** |

The largest slowdown is about +12 µs on sub-millisecond calls. The
long-KV batches, which dominate prefill time, are slightly faster with
Static.

## 🔍 Related Issues

- Fixes #9728 (workaround until the persistent context kernel is fixed)
- Follow-up to #9702 / #9700, as suggested in the #9702 review

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [ ] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/attention/test_trtllm_gen_attention_prefill.py
tests/attention/test_trtllm_ragged_dit.py
tests/attention/test_trtllm_ragged_kv_stride.py
tests/attention/test_mla_lse_base.py`

- **Verified locally on this branch (B300):** 12,125 passed, 3,361
skipped, 0 failed.
- **No new tests:** the defect is only visible under compute-sanitizer.
The reproducer is in #9728.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Improvements**
* Ragged context attention uses a different scheduling approach on SM103
GPUs. Other GPU architectures continue to use the existing persistent
scheduling approach. Existing support checks and kernel launch behavior
remain unchanged, so this update affects scheduling selection for SM103
without changing the established behavior on other architectures.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9c0e2d2](https://github.com/flashinfer-ai/flashinfer/commit/9c0e2d2ba195fdd63dcd9b47c21bcd103e2487ed)

- **作者**: Adrian
- **时间**: 2026-12-11T17:54:35Z
- **提交信息**: test: stabilize MiniMax-H3 BF16 pre-attention reference (#10643)

<!-- .github/pull_request_template.md -->

## 📌 Description

Large MiniMax-H3 BF16 pre-attention cases can report a few mismatches
after valid RMSNorm reduction-order differences are rounded to BF16 and
amplified through the projection and RoPE. PyTorch's fused RMSNorm
dispatch also changes the reference rounding between versions.

Validate the normalization/AdaLN workspace independently before using
that checked activation for the projection reference. Express RMSNorm in
FP32 with a final BF16 conversion. Both stage comparisons retain
`atol=0.01, rtol=0.01`; production kernels are unchanged.

Add a regression that rejects a consistently wrong activation and
matching final output, so reusing the workspace cannot hide a stage-one
error. Preserve implicit-workspace and CUDA graph coverage.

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

Changed-file pre-commit hooks, including the guardword scan, passed. The
full-repository hook run was not performed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.) for the affected test
file; the full repository suite was not run.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Reason: targeted CI covers this test-only reference change.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust):
`tests/diffusion_ops/test_minimax_h3_bf16_pre_attention.py`

Validation on B100, including the optional 44-shape matrix:

- Before the fix, reproduced
`test_blackwell_engine_layout_tables[4824-8-12]` failing with one
mismatch out of 103,735,296 elements under PyTorch 2.17/CUDA 13.4.
- After the fix: **95 passed** with PyTorch 2.10/CUDA 13.0 and **95
passed** with PyTorch 2.17/CUDA 13.4.
- Command in each environment: `FLASHINFER_RUN_FULL_MINIMAX_H3_TESTS=1
python -m pytest -q
tests/diffusion_ops/test_minimax_h3_bf16_pre_attention.py`.

### 🧾 Test Coverage Requirements (self-report)

<!-- What a CI lane needs, beyond the test targets, for those tests to
exercise the changed
code path instead of skipping it. Test targets themselves go in the line
above (or, for
experimental PRs, in the `experimental-tests` block below) — do not
repeat them here.
Answer after each colon; write "none" / "any" where nothing special is
needed. -->

- GPU architecture: SM100 or SM103; locally validated on B100 (SM100).
- CUDA Toolkit: 12.9 or newer; locally validated with 13.0 and 13.4.
- Environment variables: `FLASHINFER_RUN_FULL_MINIMAX_H3_TESTS=1`
enables the full 44-shape numerical matrix.
- Optional packages that must be installed for the tests to run rather
than skip:
Standard FlashInfer build/test dependencies and a supported CUDA device;
no additional optional package.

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

Review the independent activation check before workspace reuse and the
explicit BF16 rounding boundaries. Prepared with AI assistance;
validation and limitations are listed above.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Expanded validation of the pre-attention operation, including checks
that catch incorrect intermediate results even when later outputs are
consistent with them.
* Added coverage for scenarios using supplied or automatically allocated
workspaces and CUDA graph warm-up. These changes improve confidence in
the operation’s results without changing user-facing functionality.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [ab617dd](https://github.com/flashinfer-ai/flashinfer/commit/ab617ddcdd3f1a6bcd2ec586ffc6dc75c513b15c)

- **作者**: eigen
- **时间**: 2026-12-11T15:45:43Z
- **提交信息**: perf(cake_deco_fp8_attention): optimize 5-stage pipeline, add SM100+ block V-Smooth and cached b_rot (#10722)

This PR updates the Cake FP8 DeCo-Attention family (`BF16` Q/K/V/O,
internal `FP8 E4M3` attention, `head_dim` 64 and 128, dense `NHD`/`HND`
and ragged varlen, `rank` 0/16/32, `v_smooth` `"head"` and `"block"`,
optional cached `b_rot`), delivering optimized 5-stage kernels across
all variants along with `v_smooth="block"` on
`sm_100a`/`sm_103a`/`sm_107a` and optional `b_rot` reuse—achieving up to
`1.17x` speedup online (`1.21x` with cached `b_rot`) over the previous
shipped Cake version (`#10484`) and up to `1.41x` over PyTorch `BF16`
SDPA on NVIDIA B200.

Other Cake variants in this family cover `head_dim` 64 and 128, `rank`
0, 16 and 32, `v_smooth="head"` and `v_smooth="block"`, and dense
`NHD`/`HND` plus ragged varlen layouts, shipping across `sm_90a`,
`sm_100a`, `sm_103a`, and `sm_107a`.

### Speedup on NVIDIA B200 (`sm_100a`, CUDA 13.5 toolkit / PyTorch CUDA
13.0, BF16 NHD, median of 25 runs)

| Workload | Shape `(B, S, H_q, H_kv, D, causal)` | `rank` | `v_smooth`
| PyTorch BF16 SDPA | Previous Cake (`#10484`) | New Cake (online) | vs
Previous | vs BF16 SDPA | New Cake (cached `b_rot`) | vs Previous | vs
BF16 SDPA |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
---: | ---: |
| Wan2.2-R1 | `(1, 4800, 40, 40, 128, False)` | 0 | `head` | 0.369 ms |
0.419 ms | 0.397 ms | 1.06x | 0.93x | 0.397 ms | 1.06x | 0.93x |
| Wan2.2-R1 | `(1, 4800, 40, 40, 128, False)` | 16 | `head` | 0.369 ms |
0.507 ms | 0.466 ms | 1.09x | 0.79x | 0.429 ms | 1.18x | 0.86x |
| Wan2.2-R1 | `(1, 4800, 40, 40, 128, False)` | 32 | `head` | 0.369 ms |
0.565 ms | 0.538 ms | 1.05x | 0.69x | 0.466 ms | 1.21x | 0.79x |
| Wan2.2-R1 | `(1, 4800, 40, 40, 128, False)` | 16 | `block` | 0.369 ms
| N/A | 0.592 ms | N/A | 0.62x | 0.556 ms | N/A | 0.66x |
| Wan2.2-R1 | `(1, 4800, 40, 40, 128, False)` | 32 | `block` | 0.369 ms
| N/A | 0.659 ms | N/A | 0.56x | 0.589 ms | N/A | 0.63x |
| Wan2.2-R2 | `(1, 32760, 40, 40, 128, False)` | 0 | `head` | 16.721 ms
| 11.936 ms | 11.838 ms | 1.01x | 1.41x | 11.838 ms | 1.01x | 1.41x |
| Wan2.2-R2 | `(1, 32760, 40, 40, 128, False)` | 16 | `head` | 16.721 ms
| 12.966 ms | 12.737 ms | 1.02x | 1.31x | 12.639 ms | 1.03x | 1.32x |
| Wan2.2-R2 | `(1, 32760, 40, 40, 128, False)` | 32 | `head` | 16.721 ms
| 13.648 ms | 13.348 ms | 1.02x | 1.25x | 13.366 ms | 1.02x | 1.25x |
| Wan2.2-R2 | `(1, 32760, 40, 40, 128, False)` | 16 | `block` | 16.721
ms | N/A | 16.639 ms | N/A | 1.00x | 16.721 ms | N/A | 1.00x |
| Wan2.2-R2 | `(1, 32760, 40, 40, 128, False)` | 32 | `block` | 16.721
ms | N/A | 17.510 ms | N/A | 0.95x | 17.485 ms | N/A | 0.96x |
| LLM-GQA-D128 | `(2, 8192, 32, 8, 128, True)` | 0 | `head` | 0.804 ms |
0.953 ms | 0.816 ms | 1.17x | 0.99x | 0.816 ms | 1.17x | 0.99x |
| LLM-GQA-D128 | `(2, 8192, 32, 8, 128, True)` | 16 | `head` | 0.804 ms
| 0.927 ms | 0.862 ms | 1.07x | 0.93x | 0.831 ms | 1.12x | 0.97x |
| LLM-GQA-D128 | `(2, 8192, 32, 8, 128, True)` | 32 | `head` | 0.804 ms
| 1.017 ms | 0.976 ms | 1.04x | 0.82x | 0.906 ms | 1.12x | 0.89x |
| LLM-GQA-D128 | `(2, 8192, 32, 8, 128, True)` | 16 | `block` | 0.804 ms
| N/A | 1.052 ms | N/A | 0.76x | 1.013 ms | N/A | 0.79x |
| LLM-GQA-D128 | `(2, 8192, 32, 8, 128, True)` | 32 | `block` | 0.804 ms
| N/A | 1.142 ms | N/A | 0.70x | 1.079 ms | N/A | 0.74x |
| LLM-GQA-D64 | `(2, 8192, 32, 8, 64, True)` | 0 | `head` | 0.609 ms |
0.612 ms | 0.624 ms | 0.98x | 0.98x | 0.624 ms | 0.98x | 0.98x |
| LLM-GQA-D64 | `(2, 8192, 32, 8, 64, True)` | 16 | `head` | 0.609 ms |
0.692 ms | 0.675 ms | 1.02x | 0.90x | 0.650 ms | 1.06x | 0.94x |
| LLM-GQA-D64 | `(2, 8192, 32, 8, 64, True)` | 32 | `head` | 0.609 ms |
0.751 ms | 0.718 ms | 1.05x | 0.85x | 0.665 ms | 1.13x | 0.92x |
| LLM-GQA-D64 | `(2, 8192, 32, 8, 64, True)` | 16 | `block` | 0.609 ms |
N/A | 0.771 ms | N/A | 0.79x | 0.748 ms | N/A | 0.81x |
| LLM-GQA-D64 | `(2, 8192, 32, 8, 64, True)` | 32 | `block` | 0.609 ms |
N/A | 0.816 ms | N/A | 0.75x | 0.765 ms | N/A | 0.80x |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Block-based value smoothing is available on additional supported GPU
architectures.
* Attention APIs accept an optional rotation basis, allowing callers to
reuse one instead of estimating it.
* **Improvements**
* Expanded FP8 attention support to additional head dimensions and
smoothing ranks.
* Updated attention processing for partial and variable-length
sequences.
  * Added validation for input alignment and supplied rotation bases.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [edcc6d7](https://github.com/flashinfer-ai/flashinfer/commit/edcc6d739629942bbf0bc39580d1750c0b2b1f70)

- **作者**: eigen
- **时间**: 2026-12-11T15:44:10Z
- **提交信息**: feat(cake_fused_moe_mxfp8): add SM-capped MXFP8 routed MoE backend for SM100a and SM103a (#10691)

Addresses #10032.

This PR adds the SM-capped MXFP8 routed MoE decode Cake backend
(`num_sms` in `trtllm_fp8_block_scale_moe`, covering MXFP8×MXFP8
`SwiGLU` / clamped `SwiGLU` FC1 + MXFP8×MXFP8→BF16 FC2 + vectorized BF16
finalize across token tiles `tile_n ∈ {8, 16, 32}`) and compares it
against FlashInfer's uncapped `trtllm_fp8_block_scale_moe`
(`trtllm-gen`) baseline.

Cake also ships BF16×NVFP4 (`W4A16`), NVFP4×NVFP4, and FP8 routed MoE
decode variants; this `cake_fused_moe_mxfp8` family ships on `sm_100a`
and `sm_103a`.

### End-to-End Latency (`trtllm_fp8_block_scale_moe`, cold L2, CUPTI
median, CUDA 13.5)

#### NVIDIA B200 (`sm_100a`, 148 SMs)

| Shape (`T, E, E_local, I, H, top_k`) | `tile_n` | Uncapped
`trtllm-gen` (ms) | Cake `num_sms=148` (ms) | Cake `num_sms=96` (ms) |
Cake `num_sms=64` (ms) | Speedup (`num_sms=148` / `96` vs `trtllm-gen`)
|
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `T=32, E=256, L=32, I=2048, H=4096, k=8` | 8 | 0.11352 | 0.10163 |
0.10331 | 0.11229 | 1.117x / 1.099x |
| `T=64, E=256, L=32, I=2048, H=4096, k=8` | 8 | 0.15915 | 0.14793 |
0.14707 | 0.16099 | 1.076x / 1.082x |
| `T=128, E=256, L=32, I=2048, H=4096, k=8` | 8 | 0.16837 | 0.15568 |
0.15901 | 0.17155 | 1.082x / 1.059x |
| `T=256, E=256, L=32, I=2048, H=4096, k=8` | 8 | 0.17465 | 0.17021 |
0.18088 | 0.21624 | 1.026x / 0.966x |
| `T=512, E=256, L=32, I=2048, H=4096, k=8` | 16 | 0.16917 | 0.17366 |
0.19478 | 0.24587 | 0.974x / 0.868x |
| `T=64, E=256, L=64, I=1536, H=4096, k=8` | 8 | 0.20037 | 0.18648 |
0.19049 | 0.20574 | 1.074x / 1.052x |
| `T=128, E=32, L=32, I=2048, H=4096, k=8` | 32 | 0.20341 | 0.17806 |
0.20438 | 0.25891 | 1.142x / 0.995x |
| `T=64, E=64, L=64, I=1536, H=4096, k=8` | 8 | 0.22987 | 0.22523 |
0.24107 | 0.29792 | 1.021x / 0.954x |
| `T=256, E=32, L=32, I=2048, H=4096, k=8` | 32 | 0.21910 | 0.21787 |
0.28478 | 0.38678 | 1.006x / 0.769x |
| `T=512, E=32, L=32, I=2048, H=4096, k=8` | 32 | 0.22691 | 0.32739 |
0.46757 | 0.66771 | 0.693x / 0.485x |
| Two-stream overlap (`T=128, E=256, L=32` + BF16
`[1024,4096]@[4096,4096]`, standalone 0.02534 ms) | 8 | 0.19395
(2-stream uncapped) / 0.19781 (serial) | 0.17323 | 0.17190 | 0.18027 |
1.128x vs 2-stream / 1.151x vs serial |

#### NVIDIA GB300 (`sm_103a`, 152 SMs)

| Shape (`T, E, E_local, I, H, top_k`) | `tile_n` | Uncapped
`trtllm-gen` (ms) | Cake `num_sms=152` (ms) | Cake `num_sms=96` (ms) |
Cake `num_sms=64` (ms) | Speedup (`num_sms=152` / `96` vs `trtllm-gen`)
|
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `T=32, E=256, L=32, I=2048, H=4096, k=8` | 8 | 0.13779 | 0.14531 |
0.14557 | 0.15411 | 0.948x / 0.947x |
| `T=64, E=256, L=32, I=2048, H=4096, k=8` | 8 | 0.17886 | 0.18835 |
0.18327 | 0.19333 | 0.950x / 0.976x |
| `T=128, E=256, L=32, I=2048, H=4096, k=8` | 8 | 0.19086 | 0.20015 |
0.19887 | 0.21026 | 0.954x / 0.960x |
| `T=256, E=256, L=32, I=2048, H=4096, k=8` | 8 | 0.19581 | 0.20834 |
0.21974 | 0.25368 | 0.940x / 0.891x |
| `T=512, E=256, L=32, I=2048, H=4096, k=8` | 16 | 0.18520 | 0.20938 |
0.22936 | 0.27747 | 0.885x / 0.807x |
| `T=64, E=256, L=64, I=1536, H=4096, k=8` | 8 | 0.21886 | 0.21935 |
0.22315 | 0.24042 | 0.998x / 0.981x |
| `T=128, E=32, L=32, I=2048, H=4096, k=8` | 32 | 0.21890 | 0.20730 |
0.23658 | 0.28533 | 1.056x / 0.925x |
| `T=64, E=64, L=64, I=1536, H=4096, k=8` | 8 | 0.25239 | 0.26563 |
0.27874 | 0.32765 | 0.950x / 0.905x |
| `T=256, E=32, L=32, I=2048, H=4096, k=8` | 32 | 0.22555 | 0.24683 |
0.31085 | 0.40779 | 0.914x / 0.726x |
| `T=512, E=32, L=32, I=2048, H=4096, k=8` | 32 | 0.23195 | 0.35123 |
0.48600 | 0.67784 | 0.660x / 0.477x |
| Two-stream overlap (`T=128, E=256, L=32` + BF16
`[1024,4096]@[4096,4096]`, standalone 0.02005 ms) | 8 | 0.20698
(2-stream uncapped) / 0.21032 (serial) | 0.21007 | 0.21338 | 0.21888 |
0.970x vs 2-stream / 0.986x vs serial |

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [9f83c83](https://github.com/flashinfer-ai/flashinfer/commit/9f83c83b678e3e07f43c18f47894bc340346a870)

- **作者**: Yang Xu
- **时间**: 2026-12-11T12:40:22Z
- **提交信息**: ci: build the cu134 lane against stable PyTorch 2.15.0 (#10636)

<!-- .github/pull_request_template.md -->

## 📌 Description

Moves the `cu134` lane from the `nightly/cu134` PyTorch index to the
stable `cu134` index. PyTorch 2.15.0 is now published there.

- `ci/cuda-versions.json`: `pytorch_index` for `cu134` changes from
`nightly/cu134` to `cu134`, in both the `runtime` (CI image) and
`jit_cache` (wheel build) entries. CI images, AOT import builds,
jit-cache wheels and the Windows arm64 driver all read this file, so
they drop `--pre` / `PIP_PRE` for cu134.
- `.devcontainer/cu134`: same index.
- README / `docs/installation.rst`: only CUDA 13.5 is still built
against PyTorch nightly. Removed the stale "runtime CI currently covers
CUDA 12.9 and 13.0" line.
- Comments and one design doc that used `nightly/cu134` as an example
now use `nightly/cu135`.
- `tests/cpu/infra/test_build_windows_arm64_wheels.py`: two assertions
read the shared matrix and expected the nightly index for cu134.

`cu135` stays on `nightly/cu135`. No torch has been published for it on
the stable index yet.

**Why this is consistent.** `torch-2.15.0+cu134` exact-pins
`nvidia-cudnn-cu13==9.26.0.51` and `cuda-toolkit==13.4.1`. These are
already the lane's `cudnn_version` and image
(`nvidia/cuda:13.4.1-devel`). The stable index has cp311 wheels for
`manylinux_2_28_x86_64` and `manylinux_2_28_aarch64`. Neither index has
`win_arm64` torch wheels, so the Windows arm64 path loses nothing.

After merge, `release-ci-docker` rebuilds the images (this change
touches `ci/cuda-versions.json`). Its follow-up PR updates
`ci/docker-tags.yml`, so this PR does not touch the tag.

## 🔍 Related Issues

None filed. Follow-up to the CUDA-matrix review: PyTorch 2.15.0 became
stable for cu134.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Run on the changed files; all hooks
pass.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/infra`

Local validation (x86_64 host):

- `python3 ci/validate_cuda_versions.py` passes: 4 runtime images, 4
JIT-cache targets.
- `pytest --noconftest tests/cpu/infra/` gives the same failure set
before and after this change: 54 pre-existing failures, all from a local
environment with an older cutlass-dsl.
`test_build_windows_arm64_wheels.py` passes in full.
- Built `docker/Dockerfile.ci --target ci` for cu134 (x86_64) with the
same build args `release-ci-docker.yml` uses
(`CUDA_IMAGE=nvidia/cuda:13.4.1-devel-ubuntu24.04`,
`PYTORCH_INDEX=cu134`, `CUDNN_VERSION=9.26.0.51`, `--pull --no-cache`),
then ran `docker/test_ci_image.py 13.4 amd64` against it. Result: the
build passed, and the torch-stage check printed `CUDA 13.4 check passed:
2.15.0+cu134` and `nvidia-cudnn-cu13 check passed: 9.26.0.51`.
`test_ci_image.py` printed `Candidate CI image passed: CUDA 13.4,
x86_64`. The image contains torch 2.15.0+cu134 (CUDA 13.4), cuDNN
9.26.0.51 and nvidia-cutlass-dsl 4.8.0.
- Not run locally: the aarch64 image build and the jit-cache wheel
build. Both follow from the CI run on this PR.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: any
- CUDA Toolkit: 13.4 (cu134 lane)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## Reviewer Notes

The release-ci-docker rebuild after merge is the real end-to-end check
for both architectures.

AI assistance: prepared with Claude Code (Claude Opus 5.5) and reviewed
by the author.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- note to self: claude::438ada04-74c9-4393-9554-26242949c24e —
"CISTACK task brief" · cwd /home/scratch.yanxu_libs/flashinfer ·
workspace /home/scratch.yanxu_gpu/fi_issues_lead/tasks/CISTACK -->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Documentation**
* Updated installation guidance to clarify that CUDA 12.9, 13.0, and
13.4 use stable PyTorch, while CUDA 13.5 uses PyTorch nightly.
* Updated CUDA 13.4 installation examples and wheelhouse guidance to use
the stable PyTorch index.
* **Bug Fixes**
* Corrected CUDA 13.4 build configuration to use the stable PyTorch
index.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [785218e](https://github.com/flashinfer-ai/flashinfer/commit/785218e74a1e70f9a32014d720b5fbac735ee46f)

- **作者**: Harris Nover
- **时间**: 2026-12-11T07:05:28Z
- **提交信息**: [Perf] Streamline ReplaySSM replay and software rounding (#9300)

## Summary

Optimize ReplaySSM's checkpointing selective state update (SSU) for
**GB10**, focusing on small-batch Nemotron 3.5 Bolt inference,
especially batch 1. The largest gain is in FP8 stochastic rounding,
which GB10 implements in software. The changes use shared kernel helpers
rather than a GB10-only implementation; cross-architecture results are
included below.

The PR also fixes tiny INT8 checkpoints, unsafe reads of unused replay
history and PDL compilation on pre-SM90 GPUs.

## Changes

- **Reduce rounding work:** reduce FP16 state-exchange shuffles and
accelerate software FP8 stochastic conversion. The FP8 fast path is
checked bit-for-bit against the upstream scalar converter.
- **Make replay safer:** ignore unaccepted ring rows so stale or NaN
padding cannot contaminate a flush. This is inexpensive defensive
handling; it does not require clearing the whole ring between requests.
- **Fix tiny INT8 rows:** cap the encode scale at `2**126`, keeping
decode scales valid under flush-to-zero arithmetic.
- **Guard PDL by architecture:** compile its handoff intrinsics only on
SM90 and newer; older GPUs use ordinary stream ordering, including
PRE+MAIN.
- **Expose existing split-kernel controls:** add `main_pipeline_stages`
and `main_ctas_per_sm`. Their zero defaults retain ordinary selection;
callers can explicitly select the existing two-kernel MAIN settings. No
GPU dispatch tables are changed.
- **Add a reproducible Markov benchmark:** fit a scalar acceptance model
from draft length and mean accepted length, then time the steady-state
replay workload. Measured acceptance CSVs remain optional.

Shared-seed stochastic rounding is proposed separately in #10246.

## GB10 performance

**B1, T8** (seven draft tokens), 48-SM GB10, BF16 x/B/C and FP32
dt/A/D/dt_bias, H128/G8/D64/N128, replay window 16 and ring length 24.
The comparison uses upstream `b014a6a95257`, whose SSU implementation
matches this PR's base `423fb450`, and holds **Philox5 and kernel
settings fixed**. PR timings were collected at `ced9839`. FP16 uses
PRE+MAIN; FP8/INT8 use the monolithic kernel.

| State / path | Mean SSU span, upstream → PR | Paired steady-state
saving |
|---|---:|---:|
| FP16, PRE+MAIN | 13.246 → 13.234 µs | 0.021 µs / 0.16% (near-neutral)
|
| FP8 E4M3, monolith | 16.305 → 8.527 µs | 7.781 µs / 47.71% |
| INT8, monolith | 8.972 → 8.584 µs | 0.393 µs / 4.39% |

Each format is a separate matched-source process; compare upstream and
PR within a row.

PRE+MAIN is measured as one enclosing kernel span, including its
internal overlap. These are SSU measurements with synthetic inputs, not
whole-layer or serving throughput.

**Markov workload:** replay cost depends on live history length and
whether the invocation flushes. The benchmark fits a constant
conditional-acceptance probability from a draft length and mean
acceptance length, then samples the resulting stationary replay
workload. At draft length 7 and mean 4.3, the fitted probability is
`p=0.81093485` and the stationary flush share is about 37.04%. The mean
includes the guaranteed token. A measured acceptance histogram can be
supplied instead.

Each source comparison uses 32 paired units with four 64-invocation
courses per unit and identical-source controls. A course averages all
its sampled invocations before paired unit estimates are trimmed for the
interquartile mean; individual history entries are never trimmed
separately. These are shuffled draws from the stationary distribution,
rather than an evolving inference trajectory. Before/after columns are
arithmetic means; savings use paired whole-unit estimates.

### Reproduce

The in-tree benchmark reuses `bench_checkpointing_ssu.py` tensor setup
and its CUPTI kernel-span collector. It records fitted acceptance
probabilities, launch settings, source/library hashes, raw observations
and identical-code controls. Build/import and state resets, seed
generation and a 48 MiB cache-conditioning read are outside the timed
span. There is no per-sample host pause by default; `--rest-ms 1`
restores a 1 ms pause.

Set `BASELINE` to a checkout of
`b014a6a95257a32bd225caa0771f4e3dd48d4278`. Run from this PR's checkout
with CUDA-compatible `cupti-python` installed:

```bash
python benchmarks/bench_checkpointing_ssu_markov.py \
  --baseline-checkout "$BASELINE" \
  --state-dtype fp16 --algorithm two-kernel \
  --draft-length 7 --mean-acceptance 4.3 --output fp16.json

for dtype in fp8 int8; do
  python benchmarks/bench_checkpointing_ssu_markov.py \
    --baseline-checkout "$BASELINE" --state-dtype "$dtype" \
    --draft-length 7 --mean-acceptance 4.3 --output "$dtype.json"
done
```

The commands use Philox5, the default for this benchmark. An optional
`--acceptance-csv` replaces the fitted model; no histogram file is
needed for the commands above.

The conservative paired sampling standard errors are 0.0069 / 0.0243 /
0.0078 µs for FP16 / FP8 / INT8. All identical-source controls pass the
fixed limits of 0.20 µs absolute bias and 0.10 µs standard error. These
are within-process sampling estimates, not fresh-process confidence
intervals. FP16 is near-neutral in this portable fixture.

Independent no-pause FP16 process runs gave paired savings of 0.021 and
0.714 µs. That variability exceeds the within-process sampling error; a
stable FP16 percentage gain is not established. The table retains the
first fixed cohort.

## B300 regression checks

For Super-model geometry H128/G8/D64/N128 at **B32/B128, T8**,
matched-source comparisons give:

| State / path | B32 | B128 |
|---|---:|---:|
| FP16 / Philox5, observed autotuned PRE+MAIN settings | 1.49% faster |
0.51% slower |
| FP32 / RN, default PRE+MAIN settings | 0.53% slower | 0.15% slower |
| BF16 / RN, default PRE+MAIN settings | 0.45% slower | 0.56% slower |
| FP8 / Philox5, monolith | approximately unchanged | 0.65% slower |

The FP16 monolith is 7–10% slower at these batches; normal tuning
selected PRE+MAIN in both cases. BF16 monolith is about 4% slower. At
B1/T8, the defensive history mask costs about 0.2 µs in FP8. These
checks show the cross-architecture tradeoffs; no B300-specific override
is included.

## Validation

Added tests check distinct contracts:

- **FP8 conversion:** compare packed output bits against a frozen copy
of the upstream scalar converter over boundary, special-value and
randomized bit-pattern cases.
- **Replay safety:** compare identical kernel runs with clean versus
NaN-poisoned unused history; outputs and persistent state must be
unchanged.
- **Prefix materialization:** compare its checkpoint bytes/scales with
`checkpointing_ssu` replay using matching per-layer seeds and physical
offsets; also cover zero-prefix copies and inactive requests. This
checks consistency between the two APIs, not an independent recurrence
implementation.
- **Scale and launch controls:** check analytically chosen tiny/zero
rows, argument validation and split-kernel controls.
- **Benchmark math:** check acceptance-model fitting, stationary
probabilities, optional CSV loading and averaging all courses before
trimming paired-unit means.

At `ac88cb3`, [Rishi's GPU
validation](https://github.com/hnover-nv/flashinfer/pull/1) of the
checkpointing SSU and materializer suites passed on **A100: 267 passed,
132 skipped; GB10: 333 passed, 66 skipped**, with no failures. He also
ran the Markov benchmark twice with a shared reference workspace. The 37
CPU benchmark tests pass locally and were independently rerun; the lock
test covers source generation through the private library copy. No new
GPU timings were collected. B300 performance checks are reported above;
full upstream GPU CI and B200/H100 coverage remain pending.

Focused tests can be run with:

```bash
pytest -q --confcutdir=tests/cpu/mamba tests/cpu/mamba/test_ssu_markov_benchmark.py
pytest -q tests/mamba/test_replayssm_materialize.py
pytest -q tests/mamba/test_checkpointing_ssu.py::test_checkpointing_ssu_fp8_software_sr_bitwise \
  tests/mamba/test_checkpointing_ssu.py::test_checkpointing_ssu_ignores_inactive_ring_rows \
  tests/mamba/test_checkpointing_ssu.py::test_checkpointing_ssu_int8_flush_keeps_tiny_scales
```

AI assistance was used; human review is pending.

<details>
<summary>Contribution checklist</summary>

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
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/mamba/test_checkpointing_ssu.py
tests/mamba/test_replayssm_materialize.py`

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

</details>



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added controls for configuring pipeline stages and compute resources
in two-kernel Mamba checkpointing.
* Added synthetic acceptance settings for the mixed SSU benchmark,
alongside CSV-based inputs.
* **Bug Fixes**
* Improved handling of inactive replay-ring entries and quantized state
during checkpointing and replay.
* Added validation to reject random seeds placed on a different device
than the state.
* **Documentation**
  * Documented checkpointing controls, defaults, and constraints.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Harris Nover <249353502+hnover-nv@users.noreply.github.com>
Signed-off-by: Rishi Puri <riship@nvidia.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Rishi Puri <riship@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2cc98cb](https://github.com/flashinfer-ai/flashinfer/commit/2cc98cb7b7922e545b55287be5601da4491cea88)

- **作者**: yunruis
- **时间**: 2026-12-11T06:31:06Z
- **提交信息**: perf(prims_ts): DSv4 Pro sparse MLA on SM10x: register-store epilogue, FP8 output fold, leaner FP8 gather loaders, low-latency decode schedules (#10282)

<!-- .github/pull_request_template.md -->

## 📌 Description

**Default-path impact** (native FP8 sparse MLA, D512, H128, 2CTA unless
noted; SM107 = Rubin with an sm_107 build):
- SM107: unpacked or token-flattened fused-FP8-output plans with >= 1024
rows and capacity <= 256 store the quantized rows from registers (K2V3);
SM103 does so for unpacked plans with `max_q_len > 8` and >= 1024 rows
(GB300 was measured on unpacked 8K prefill, >= 32K rows; 1024-32K rows
follow the VR200 crossover). Outputs bitwise identical to main.
- SM107 only, same plans, 128-value quantization blocks: the row
normalization is folded into the FP8 quantizer. Scales and UE8M0 outputs
are bitwise unchanged; with FP32 scales < 1e-6 of the FP8 bytes move by
one code (single instead of double rounding).
- SM103: unpacked BF16-output plans with capacity >= 1024, `max_q_len <=
8` and < 1024 rows (decode-sized) take K3V2. Outputs bitwise identical
to main. HCA decode planned with a large capacity but short live lists
runs 0.985-1.003x on GB300 (see notes).
- SM100/SM103/SM107 sparse FP8 split schedule (all outputs): leaner K/V
gather loaders (new offset-ring tag format, rolled K loader loop) and a
RoPE epilogue without the dependent load chain. Outputs bitwise
identical to main.
- Decode schedule picks (H128, native FP8, D512, unpacked plans; outputs
match the FP64 reference as before, but are not bitwise equal to main
where the pick changes):
- short lists (capacity < 512: HCA up to 32K tokens), `max_q_len <= 8`,
below one 2CTA wave: one 2CTA cluster per row instead of the 1CTA M64
V-partitioned grid, once the V partitions stop fitting (SM100/SM103:
rows x 8 > SMs, or rows >= 8 with three tiles; SM107 and unknown
devices: rows x 4 >= SMs);
- lists of 9-15 KV tiles (1024 < capacity < 2048: CSA 1152, HCA
64K-128K): one row takes M64 with one KV split per tile (9 at capacity
1152) and V/4 instead of M16 Swap-AB; the one-wave 2CTA schedule starts
at 9 rows instead of 16.
- SM100 only, Q1 decode, outputs bitwise identical: unpacked M64 plans
at capacity 1152 (CSA; HCA near 128K tokens) with <= 8 rows split their
gathers over eight issuer warps (any output); unpacked BF16-output plans
at capacity 256 / 1152 with 4 x rows <= SMs give each D256 output panel
its own 2CTA cluster (grid Z = panel, one O stage, panel 0 writes the
LSE).
- Packed plans, head counts other than 128, D576, packed KV formats
(NVFP4) and BF16 Q keep main's schedule; dense paged FP8 compiles as
before except for one fence placement on the correction skip path
(shared by all 2CTA kernels, outputs unchanged).

**Result vs main, B200** (main = 63b7cff13, this PR = commit 10, commit
11 re-measured below; same GPU, 3 rounds, every row 3/3 faster; FP8 =
fused FP8 output):

| Point | Form | main (us) | this PR (us) | Speedup |
|---|---|---|---|---|
| HCA prefill 8K B1 / B4, FP8 | unpacked `[B, 8192]` | 504.5 / 1993.2 |
431.5 / 1817.2 | **1.169 / 1.097** |
| HCA prefill 8K B1 / B4, FP8 | token-flattened | 503.8 / 2002.4 | 433.4
/ 1825.9 | **1.163 / 1.097** |
| CSA prefill 8K B1 / B4, FP8 | unpacked | 1011.6 / 4197.3 | 965.3 /
4078.5 | 1.048 / 1.029 |
| CSA prefill 8K B4, FP8 | token-flattened | 4186.6 | 4106.0 | 1.020 |
| HCA decode B64 x Sq6, 8K / 64K / 256K, FP8 | token-flattened | 30.08 /
43.90 / 103.81 | 27.20 / 40.74 / 100.93 | **1.106 / 1.078** / 1.029 |
| CSA decode B64 x Sq6, 8K / 64K / 256K, FP8 | token-flattened | 63.01 /
64.77 / 66.24 | 60.42 / 63.30 / 64.83 | 1.043 / 1.023 / 1.022 |
| HCA / CSA prefill 8K B4, BF16 out | unpacked | 1712.5 / 4160.7 |
1651.3 / 4149.8 | 1.037 / 1.003 |
| HCA / CSA decode 8K, BF16 out | token-flattened | 26.85 / 61.66 |
26.18 / 60.90 | 1.026 / 1.012 |

**Low-latency decode, B200** (8K context, Q1, rows = T, main -> this PR
in us; same runs; changed rows 3/3 faster, unchanged rows within
+-0.4%):

| T | CSA, BF16 out | CSA, FP8 out | HCA, BF16 out | HCA, FP8 out |
|---|---|---|---|---|
| 1 | 10.98 -> 9.76 (**1.125**) | 11.65 -> 9.89 (**1.178**) | 7.46 ->
7.49 (0.996) | 9.02 -> 9.02 (1.000) |
| 2 / 4 / 8 | 1.039 / 1.039 / 1.012 | 1.044 / 1.024 / 1.011 | 0.997 /
1.001 / 1.003 | 1.000 / 1.000 / 1.000 |
| 9 / 12 | 15.20 -> 13.47 (**1.128**) / **1.137** | 15.87 -> 14.94
(1.062) / 1.083 | 0.997 / 1.000 | 1.003 / 1.003 |
| 16 | 15.23 -> 13.86 (**1.099**) | 15.49 -> 15.04 (1.030) | 9.41 ->
9.41 (1.000) | 1.000 |
| 19 / 24 | 1.077 / 1.067 | 1.032 / 1.031 | 9.92 -> 8.90 (**1.115**) /
**1.156** | 11.36 -> 9.79 (**1.160**) / **1.178** |
| 32 / 37 | 1.072 / 1.072 | 1.035 / 1.032 | **1.154 / 1.153** | **1.178
/ 1.206** |
| 38 | 16.06 -> 15.81 (1.016) | 1.038 | 11.87 -> 9.76 (**1.216**) |
17.22 -> 10.08 (**1.708**) |
| 48 / 64 | 1.018 / 1.014 | 1.034 / 1.030 | **1.200 / 1.178** | **1.706
/ 1.627** |

Schedule and SM Active of the attention kernel (NCU
`sm__cycles_active.avg`, cold caches), main -> this PR:

| Point | main | this PR |
|---|---|---|
| CSA T=1 | M16 Swap-AB, split 5, V/2 (80 CTAs, 35.7%) + reduction |
M64, split 9, V/4 (72 CTAs, 31.4%) + reduction |
| CSA T=9, BF16 | M64, split 5 (90 CTAs, 42.7%) + reduction | 2CTA, two
D256 panels (36 CTAs, 18.5%) |
| CSA T=16 / 37, BF16 | 2CTA (32 / 74 CTAs, 16.8% / 37.2%) | 2CTA, two
D256 panels (64 / 148 CTAs, 32.4% / 75.5%) |
| CSA T=38, BF16 | 2CTA (76 CTAs, 39.0%) | same (a second wave of panels
was 1.76x slower) |
| HCA T=24 / 38, BF16 | M64, V/2 / V/1 (96 / 76 CTAs) | 2CTA, two panels
/ one (96 / 76 CTAs) |

Lower SM Active can still be faster: at T=9-12 the 2CTA clusters scan
the whole list without the split-KV reduction kernel. Speedups come from
the timing table; SM Active only shows how much of the device a schedule
occupies.

**Result vs main, GB300** (152 SMs; main = 63b7cff13, this PR = kernel
code of the head; same protocol, same GPU, 3 rounds; FP8 = fused FP8
output):

| Point | Form | main (us) | this PR (us) | Speedup |
|---|---|---|---|---|
| HCA prefill 8K B1 / B4, FP8 | unpacked `[B, 8192]` | 461.2 / 1829.9 |
377.9 / 1489.0 | **1.221 / 1.229** |
| HCA prefill 8K B1 / B4, FP8 | token-flattened | 462.0 / 1824.4 | 396.5
/ 1567.9 | **1.165 / 1.164** |
| CSA prefill 8K B1 / B4, FP8 | unpacked | 780.7 / 3261.6 | 744.9 /
3133.8 | 1.048 / 1.041 |
| CSA prefill 8K B4, FP8 | token-flattened | 3231.1 | 3097.9 | 1.043 |
| HCA decode B64 x Sq6, 8K / 64K / 256K, FP8 | token-flattened | 25.92 /
37.47 / 91.39 | 23.46 / 34.88 / 87.81 | **1.105** / 1.074 / 1.041 |
| CSA decode B64 x Sq6, 8K / 64K / 256K, FP8 | token-flattened | 55.26 /
60.19 / 61.79 | 53.89 / 59.52 / 61.12 | 1.025 / 1.011 / 1.011 |
| HCA / CSA prefill 8K B4, BF16 out | unpacked | 1345.1 / 3235.2 |
1298.5 / 3181.9 | 1.036 / 1.017 |
| HCA / CSA decode 8K, BF16 out | token-flattened | 23.49 / 53.92 |
23.23 / 52.45 | 1.011 / 1.028 |
| Low-latency Q1, CSA T=1 / 9 / 12, BF16 / FP8 out | 8K, rows = T | | |
1.092 / 1.092 / 1.133, **1.143 / 1.139 / 1.163** |
| Low-latency Q1, HCA T=24-64, BF16 / FP8 out | 8K, rows = T | | |
1.080-1.217, **1.190-1.701** |

Points with unchanged picks and kernels (HCA Q1 T <= 16, CSA Q1 BF16
T=16-38) are within +-0.5%. Five points are slower in all rounds: CSA Q1
BF16 T=64 / 4 / 48 (0.985 / 0.988 / 0.993; T=64 comes from commits 5-6,
which make the FP8-output T=48 / 64 2-4% faster) and FP8-output T=2
(0.993 CSA, 0.996 HCA). CSA Q1 T=8 with FP8 output reads 0.945 only
after T=1, 2 and 4 in the same process; alone, and with one preallocated
arena, it is 1.00 at every commit (buffer placement, not the kernel:
same pick and output SHA in every version).

**Result vs main, VR200** (measured before the rebase onto 63b7cff13:
main = 93dddea68, PR head = commit 7; same GPU, 3 rounds, all rows 3/3
faster):

| Point | Form | main (us) | commit 7 (us) | Speedup |
|---|---|---|---|---|
| HCA prefill 8K B1 / B4, FP8 | unpacked `[B, 8192]` | 375.5 / 1486.4 |
299.5 / 1133.3 | **1.254 / 1.312** |
| HCA prefill 8K B1 / B4, FP8 | token-flattened | 401.0 / 1592.5 | 312.6
/ 1176.6 | **1.283 / 1.353** |
| CSA prefill 8K B1 / B4, FP8 | unpacked | 519.9 / 2072.5 | 451.3 /
1829.8 | **1.152 / 1.133** |
| CSA prefill 8K B4, FP8 | token-flattened | 2190.2 | 1904.9 | **1.150**
|
| HCA decode B64 x Sq6, 8K / 64K / 256K, FP8 | token-flattened | 21.0 /
30.3 / 58.5 | 19.1 / 26.3 / 55.1 | **1.101 / 1.152 / 1.063** |
| CSA decode B64 x Sq6, 8K / 64K / 256K, FP8 | token-flattened | 38.8 /
40.0 / 41.9 | 35.3 / 38.4 / 40.7 | **1.097 / 1.041 / 1.029** |
| HCA / CSA prefill 8K B4, BF16 out | unpacked | 1130.2 / 1924.4 |
1060.3 / 1870.8 | 1.066 / 1.029 |
| HCA / CSA decode 8K, BF16 out | token-flattened | 17.5 / 35.5 | 17.1 /
34.8 | 1.020 / 1.022 |

Commits 8-9 were measured on B200, GB300 and R100 (SM107), not on VR200;
commit 10 is SM100 only. GB300 (first commit only): HCA prefill 8K
B4/B8/B16 FP8 1.087 / 1.090 / 1.088 (3/3); CSA decode BF16 16K-256K
1.009-1.041 (5/5). R100 (first commit only): HCA prefill B4/B8/B16
1.089-1.092.

**Per commit** (speedup of each commit over the previous one):

| Commit | Optimization | VR200: HCA prefill B1 / B4 | VR200: CSA
prefill B1 / B4 | VR200: HCA decode 8K / 64K / 256K | VR200: CSA decode
8K / 64K / 256K |
|---|---|---|---|---|---|
| 1. stage and output-store policy | short-list fused-FP8 prefill stores
quantized rows from registers and gives the staged tile's SMEM to a
third V stage (K2V3); SM103 BF16 long decode K3V2 | 1.079 / 1.087 |
1.000 / 1.000 | 1.000 / 1.001 / 1.001 | 1.002 / 0.999 / 0.998 |
| 2. packed plans keep the staged tile | correctness of the rule for
packed speculative-decode batches (review) | - | - | - | - |
| 3. fold the row normalization (SM107) | amax on raw O, one multiply by
n x inv_scale (2 of 8 epilogue instructions per 4 values), overflow
guard for huge row scales | 1.052 / 1.050 | 1.000 / 1.000 | 1.000 /
1.000 / 1.001 | 0.999 / 1.000 / 1.001 |
| 4. register stores by plan rows | rule keys on rows >= 1024 (SM103:
and max_q_len > 8), so on SM107 token-flattened prefill (TRT-LLM layout)
takes commits 1 and 3 | unpacked 1.000; flattened 1.141 / 1.150 | 1.000
| 1.000 / 0.997 / 0.999 | 1.001 / 1.001 / 0.999 |
| 5. leaner FP8 sparse gather issue | offset producer pre-clears row
tags, per-tile descriptor select, compile-time V destinations, no
wait/fence on the correction skip path (V loader 216 -> 163, K 169 ->
148.5 instructions per tile) | 0.997 / 1.003 | 1.090 / 1.074 | 1.021 /
1.074 / 1.040 | 1.052 / 1.025 / 1.015 |
| 6. rolled sparse K loader loop | `unroll=1` on the sparse ring loop:
~300 fewer hot loader instructions per SMSP | 1.093 / 1.128 | 1.039 /
1.035 | 1.037 / 1.045 / 1.010 | 1.035 / 1.009 / 1.009 |
| 7. RoPE epilogue without the load chain | RoPE position loaded at
epilogue start, cos/sin issued from it (staged output: L1 prefetch) |
1.013 / 1.016 | 1.017 / 1.019 | 1.039 / 1.029 / 1.011 | 1.005 / 1.006 /
1.006 |

| Commit | Optimization | B200: HCA prefill B1 / B4, FP8 | B200: HCA /
CSA decode B64 x Sq6 8K, FP8 | B200: CSA Q1 BF16 T=1 / 9 / 16 / 37 |
B200: HCA Q1 T=24 / 48, BF16 / FP8 |
|---|---|---|---|---|---|
| 1-4 | SM103/SM107 rules | 1.000 / 0.999 | 1.000 / 1.002 | 1.000 /
1.000 / 1.000 / 0.998 | 1.000 / 0.997, 1.000 / 1.000 |
| 5 | leaner gather issue | 1.032 / 1.021 | 1.025 / 1.016 | 1.000 /
0.998 / 1.019 / 1.024 | 1.000 / 1.003, 1.000 / 0.998 |
| 6 | rolled K loader loop | 1.092 / 1.056 | 1.048 / 1.016 | 1.000 /
1.000 / 0.995 / 0.994 | 1.000 / 1.000, 1.000 / 1.003 |
| 7 | RoPE epilogue | 1.038 / 1.022 | 1.029 / 1.009 | 1.000 / 1.000 /
1.002 / 1.000 | 1.000 / 1.000, 1.000 / 1.000 |
| 8. one-wave 2CTA for short lists | rule above (capacity < 512) | 1.001
/ 0.998 | 1.001 / 0.999 | 1.000 / 1.002 / 1.000 / 1.000 | **1.088 /
1.200, 1.178 / 1.703** |
| 9. picks over 9-15 KV tiles | rule above (CSA 1152) | 1.000 / 0.996 |
1.001 / 1.000 | **1.093 / 1.046** / 1.005 / 1.002 | 1.004 / 1.000, 1.000
/ 1.000 |
| 10. underfilled B200 grids | eight gather issuers (M64, <= 8 rows);
D256 panels on one-wave BF16 grids | 0.999 / 1.002 | 0.998 / 1.000 |
**1.030 / 1.079 / 1.076 / 1.053** | 1.058 / 1.000, 1.000 / 1.000 |
| 11. scope fixes (review) | packed plans and SM103 plans of 1024+ rows
keep main's picks; Dv panel validation; cos/sin row 0 for padded-head
rows | 1.000 / 0.998 | 0.999 / 1.000 | 1.000 / 0.998 / 1.002 / 1.000 |
1.003 / 1.000, 1.000 / 1.000 |
| 12-15. review | one immutable `SparseSchedule`; inactive-row RoPE
test; comments by geometry and scope; selection snapshot tests removed
(no kernel change) | 1.000 / 1.000 | 0.999 / 0.999 | 1.000 / 1.000 /
0.998 / 0.998 | 1.000 / 1.000, 1.000 / 1.000 |

B200 CSA prefill B1 varies by +-2% between rounds (two modes, ~965 /
~985 us); commits 8-10 do not change prefill plans. The B200 result
tables above were measured at commit 10; commit 11 was re-measured
against it on all 81 points (separate 3-round A/B on the same GPUs):
0.988-1.004, outputs bitwise identical.

Conditions: DSv4 Pro H128, D512, FP8 E4M3 Q/KV, no sink; CSA = SWA 128 +
top-k 1024, HCA = SWA 128 + all compressed rows (ratio 128);
`assume_valid_prefix=True`, `softmax_rescale_threshold_log2=8`,
`softmax_scale=1/sqrt(512)`; fused output block 128, FP32 scales, 16
groups. `BatchSparseMLADecodePagedTSWrapper.plan/run` timed with
`flashinfer.testing.bench_gpu_time(enable_cupti=True,
use_cuda_graph=True, cold_l2_cache=True)` (author's standalone script
through the public wrapper, fixed seed, output SHA recorded; available
on request); medians of 3 rounds (forward / reverse / forward over main
and every commit, one process per version, one GPU per group of points);
compressed pool padded to a serving size (see notes). B200 = 148 SMs
(torch 2.9.1+cu130, CuTe DSL 4.8.0), VR200 = 212, GB300 = 152, R100 =
208 (CUDA-event timing there).

No public interface changes. Internal:
`sparse_selection.tune_native_fp8_2cta_schedule` (pure rule function,
H128 only), `select_sparse_mla_profile(packed_query=)` /
`resolve_sparse_mla_profile(packed_query=)` /
`choose_fp8_profile(compute_capability=, packed_query=)`, the frozen
`throughput_2cta.config.SparseSchedule` (gather warps, K/V stages, K
stages, Dv panels, register-stored output, folded normalization, uniform
pages, balanced registers) passed as `MlaDecodeTs(sparse_schedule=)` and
`make_mla_decode_config(sparse_schedule=)` instead of the former
`kernel.sparse_*` attributes and scalar keywords (Dv panels are rejected
outside nonpersistent single-split native FP8 D512 plans with N256 PV
tiles and no fused output quant), profile fields
`SparseMlaProfile.k_pipeline_stages` (default 2) /
`quantized_output_from_registers` / `fold_output_norm` (up to two extra
modules on SM103, one on SM107; Dv panels SM100 only),
`MlaOutputQuant.store(fold_scales=)` / `store_block`,
`TmemCorrResource.load_epilogue_rope_position`,
`GmemOResource.epilogue_store_rope_slice` / `output_rope_position` /
`folds_output_norm` / `output_fold_scales`,
`MlaOutputQuant.load_rotation` / `apply_rotation`, `SmemKResource` /
`SmemVResource.tile_uniform_source`, `gather4_tagged_quad_slices` /
`mask_ring_quad_rows`, and the FP8 sparse offset-ring tag format (NVFP4
keeps its format).

Alternatives measured and rejected (VR200 unless noted):
- Next-work-tile K-length prefetch in softmax/correction: HCA prefill
0.99, CSA prefill 1.01, BF16 decode down to 0.99; dropped.
- Fold on the staged-tile path: CSA prefill 2.1% / 1.3% slower; HCA
decode 3% slower with the overflow guard.
- Overflow fallback that re-normalizes the fragment under a runtime
branch: correction-warp spills, HCA prefill 10% slower.
- Register stores below 1024 rows: B64 x Sq6 decode (384 rows) 0.986
(GB300 0.971).
- Reading gather ring quads ahead: lost the 256K decode gain.
- K3V2 decode on VR200 (0.983-0.998), eight-chain epilogue amax (1-3%
slower), register-stored BF16 prefill output (GB300 2-4% slower).
- B200 D256 panels past one wave (CSA T=38: 76 panel clusters, 74
resident): 1.76x slower (warm L2).

AI assistance: developed with Claude Code and Codex (benchmarks, probes,
code, independent review agents); reviewed by the author.

## 🔍 Related Issues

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

Suggested CI test targets:
`tests/attention/test_attention_ts_sparse_mla.py
tests/attention/test_attention_ts_mla_decode.py
tests/attention/test_attention_ts_mla_cp.py
tests/jit/test_prims_ts_mla_prebuild.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 (B200) for the Dv panels and the eight gather
issuers; SM103 (GB300) for K3V2 and register-stored output; SM107 with
an sm_107 build for the fold; any SM10x for the loader and epilogue
changes
- CUDA Toolkit: 13.x (an sm_107 build for SM107)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip:
  `nvidia-cutlass-dsl>=4.8.0`

Validation (CUDA 13.x, nvidia-cutlass-dsl 4.8.0):
- B200 (SM100), this head: `pytest
tests/attention/test_attention_ts_sparse_mla.py
tests/attention/test_attention_ts_mla_decode.py
tests/attention/test_attention_ts_mla_cp.py
tests/jit/test_prims_ts_mla_prebuild.py`: 470 passed, 3 failed in the
author's environment, all PDL test helpers that do not compile there:
`test_pdl_wait_after_prologue_graph[fp8-nvfp4]` (torch `cpp_extension`,
torch 2.9.1 headers with nvcc 13.3; same on main) and
`test_dense_mla_global_scales_graph_replay[1cta]` / `[2cta]` (NVRTC
helper under parallel compile load; both pass when run alone, as on
main).
- GB300 (SM103), the same kernel code (before the H64 rope-quant case
was added; that case ran on B200): the same four files, 517 passed, 0
failed.
- VR200 (SM107, sm_107 build, Triton 3.8), before the rebase, commits
1-7: `pytest tests/attention/test_attention_ts_sparse_mla.py`: 225
passed; `pytest tests/attention/test_attention_ts_mla_decode.py
tests/attention/test_attention_ts_mla_cp.py`: 206 passed.
- New and updated cases (no new test module):
- `test_rope_quant_graph`: 1025-row fused-output cases reach register
stores on SM103/SM107; capacity-1152 cases at 1 and 8 rows; an H64 FP8
case on the padded 2CTA tile runs the inactive rows (heads 64..127) of
the fused RoPE epilogue; every case keeps an out-of-range position right
after the live positions, so a read past the last token faults.
- `test_rope_quant_fold_matches_unfolded`: forces the fold on/off on any
SM10x; FP32 and UE8M0 with 128-value blocks plus one `output_scale=1e37`
overflow case; identical scales, identical UE8M0 bytes, at most one code
with FP32 scales.
- `test_native_graph`: `two-cta-wave-holes-decode` (K3V2 without a
valid-prefix promise), `short-two-cta-one-wave(-384)`, and capacity-1152
`mid-list-one-row` / `mid-list-eight-rows`.
- `test_dv_panel_graph` (CSA 16 rows x capacity 1152, HCA 24 rows x
256): the first extra KV tile raises every row max during graph replay,
so correction must finish before a panel reuses its TMEM accumulator; O
and LSE against the FP64 reference.
- `test_attention_ts_mla_sparse_schedule_rejects_unsupported`:
`SparseSchedule` combinations the loaders and epilogues cannot run.
- Benchmark output SHA is identical to main on every point except the
SM107 FP32-scale fused FP8 outputs of commit 3 (single rounding) and the
decode plans whose schedule commits 8-9 change (different split and
reduction order; FP64-reference error unchanged); commits 4-7 and 10-15
are bitwise identical to their parent on every measured point.

CI history (targeted runs, not a full matrix):

| Date (UTC) | Head | Command | Targets | Result |
| --- | --- | --- | --- | --- |
| 2026-12-09 05:23 | `ae4650089` | public targeted bot run (GitHub
Actions run 48235707368) |
`tests/attention/test_attention_ts_{sparse_mla,mla_decode,mla_cp}.py`,
`tests/jit/test_prims_ts_mla_prebuild.py`,
`tests/cpu/prims_ts/test_{mla_decode_split_stage_config,sparse_mla_short_list_selection}.py`
| Pass. Targeted Unittest (H100): 52 passed, 410 skipped (SM100+ cases
skip on SM90), 0 failed; CPU Unittest (all of `tests/cpu`, both targeted
CPU files included): 13431 passed, 40 skipped, 0 failed; AOT Build
Import x8 and Provider Spec Lint x4 pass. No reruns. |
| 2026-12-09 05:28 | `ae4650089` | internal targeted bot run (GitLab
pipeline 89296873, MR !3341) | same six targets | Running (as of 08:10).
B200 (cu129/cu130/cu134) and GB200 (cu129/cu130/cu134) unit tests:
462/462 passed each, 0 failed; multi-GPU B200/GB200 and multi-node GB200
pass. Multi-GPU GB300 x8 and VR NVL72 x4 failed before any test ran:
their Slurm allocations were still pending (priority) at the start
deadline and were cancelled (infra). GB300 and VR NVL72 unit tests and
multi-node jobs still queued in Slurm. |
| 2026-12-09 09:46 | `fb0769934` | public targeted bot run (GitHub
Actions run 48274334657) |
`tests/attention/test_attention_ts_{sparse_mla,mla_decode,mla_cp}.py`,
`tests/jit/test_prims_ts_mla_prebuild.py` | Pass. Targeted Unittest
(H100): 64 passed, 409 skipped (SM100+ cases skip on SM90), 0 failed;
CPU Unittest (all of `tests/cpu`): 13338 passed, 40 skipped, 0 failed;
AOT Build Import x8 and Provider Spec Lint x4 pass. No reruns. |
| 2026-12-09 09:46 | `fb0769934` | internal targeted bot run (GitLab
pipeline 89356015, MR !3341) | same four targets | Targets pass on every
lane that ran. B200 and GB200 (cu129/cu130/cu134), GB300 (cu134), VR
NVL72 (cu134): 473/473 passed each; H100, Spark, RTX Pro 6000: 64
passed, 409 skipped, 0 failed. Multi-GPU B200/GB200 and VR NVL72 (3 of
4) and multi-node GB200/VR NVL72 pass. Infra, no test ran (Slurm
allocation still pending at the start deadline, cancelled): GB300 unit
cu129/cu130, multi-GPU GB300 x8, multi-GPU VR NVL72 [cu134, 2].
Unrelated: CPU unit (cu129) 13337 passed, 1 failed,
`tests/cpu/autotuner/test_autotuner_distributed.py` Gloo
monitoredBarrier 30 s timeout (passes in the public CPU run). Reruns:
not permitted (GitLab 403), none ran. Multi-node GB300 x2 still queued
(as of 18:20). |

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

- This PR also carries the FP8 output fold from #10283 (closed in favor
of this one) and the later loader/epilogue commits.
- The schedule rules key on plan-time bounds (rows = `batch_size *
max_q_len`, capacity, output quantization, packing); they do not know
whether a list is CSA or HCA. Packed plans keep the staged tile: their
rows only bound the live tokens. Plans of 576 rows (e.g. unpacked B64 x
Sq9) keep the staged tile; the earlier `max_q_len > 8` rule sent them to
register stores (VR200 1.026). On SM103 the BF16 K3V2 rule keys on
`max_q_len <= 8` and < 1024 unpacked rows (GB300 measured 384-row
decode).
- GB300 results above are for this head's kernel code; the fold is SM107
only (not measured on GB300). Token-flattened plans keep the staged tile
on SM103 (GB300 register stores were measured on unpacked 8K prefill,
and were 0.971 at 384 decode rows).
- Gates in `tune_native_fp8_2cta_schedule` are marked in the code as
structural requirements (enforced when the kernel configuration is
built) or measured scope (outside it a plan keeps the general schedule:
unmeasured, not unsupported).
- Not measured on VR200: commits 8-10 and the rebase onto 63b7cff13.
Commits 8-9 change SM107 picks (measured on R100, see their messages);
commit 10 is SM100 only.
- B200 D256 panels are implemented for BF16 output only;
fused-FP8-output plans keep one cluster per row.
- New compile-identity fields, all batch-independent: 2CTA Dv panels
(`SparseSchedule.dv_panels`; SM100 one-wave BF16 Q1 plans, <= 37 rows on
B200: one module shared by CSA and HCA),
`quantized_output_from_registers` with five KV stages,
`fold_output_norm` (SM107), `k_pipeline_stages=3` (SM103); 1CTA
`gather_issue_warps=8` replaces the four-issuer modules for
capacity-1152 plans of <= 8 rows on SM100. A row bucket that crosses a
threshold selects another module, compiled at plan time (before graph
capture).
- With FP32 scales, bitwise-equality checks against main do not hold for
the folded SM107 plans; compare with the FP64 reference or a tolerance
(the existing GPU tests do).
- Commit 7 shifts register allocation: on SM107, FP8 plans with holes or
a single pool now spill the persistent loop index in the softmax (2 LDL
+ 1 STL per work tile) and correction (3 LDL + 1 STL) warps, outside the
K loop, while the spills of SM107 valid-prefix HCA prefill and
SM100/SM103 holes plans go away. Valid-prefix plans (the DSv4 Pro
serving case) have no local memory.
- Benchmark note: with fewer than 256 rows in the compressed (extra)
pool, this kernel's TMA gather4 loads (main and this PR alike) run about
1.5x slower on VR200: the driver encodes a different descriptor mode for
tensor maps under 128 KiB. Standalone DSv4 Pro HCA prefill B1-B3 at 8K
has a 64-192-row pool; serving pools are far larger, so all VR200 rows
above pad the pool to 65,536 rows on both sides.
- HCA decode planned with a large capacity but short live lists takes
K3V2 on SM103 (capacity >= 1024): GB300 `max_extra_topk` = 2048 with
live 8K/16K/32K/64K: 0.990 / 0.992 / 0.985 / 1.003 vs main.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Improved sparse MLA decoding schedules for supported FP8
configurations, with tuning that accounts for device architecture, query
packing, and output format.
* Added split-dimension output processing and optimized output
quantization for eligible workloads.

* **Bug Fixes**
* Improved handling of sparse KV data and RoPE positions across output
paths.
* Added validation for unsupported schedule combinations and corrected
work assignment for split-dimension processing.

* **Tests**
* Expanded coverage for sparse schedules, quantized outputs, graph
execution, and boundary cases.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: yunruis <205571022+yunruis@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6819905](https://github.com/flashinfer-ai/flashinfer/commit/6819905635c64f05da0d6c0797a6ae2db5a5c0b0)

- **作者**: Perkz Zheng
- **时间**: 2026-12-11T05:49:24Z
- **提交信息**: feat(prims-ts): graduate QToken attention APIs and add metadata kernel to flashinfer-jit-cache (#10660)

<!-- .github/pull_request_template.md -->

## 📌 Description

Graduates the PrimTS QToken-KV-block-sparse attention public APIs from
`@flashinfer_experimental_api` to `@flashinfer_api` (keeping the other
PrimTS attention families experimental) and registers its C++ metadata
kernel (`prims_ts_q_token_kv_block_sparse_metadata_head_aware`) in
`flashinfer/aot.py` so it ships precompiled in the SM100 / SM103 / SM107
`flashinfer-jit-cache` provider wheels instead of requiring cold runtime
`nvcc` compilation (or raising `MissingJITCacheError` under
`FLASHINFER_DISABLE_JIT=1`).

### Summary of Changes

- **Graduate QToken-KV-block-sparse public APIs
(`@flashinfer_experimental_api` → `@flashinfer_api`):**
- `QTokenKvBlockSparsePagedTSWrapper.run`,
`q_token_kv_block_sparse_attention_with_paged_kv_cache`,
`get_q_token_kv_block_sparse_workspace_size`,
`get_q_token_kv_block_sparse_max_workspace_size`
(`flashinfer/attention/prims_ts/variants/q_token_kv_block_sparse_metadata/__init__.py`)
- `suggest_q_token_kv_block_sparse_group_size`,
`validate_q_token_kv_block_sparse_group_size`,
`make_q_token_kv_block_sparse_qo_indptr`
(`flashinfer/attention/prims_ts/variants/decode/__init__.py`)
- Documented all 7 graduated APIs in `docs/api/attention.rst`, updated
parameter docstrings (`check_api_docs.py` and `check_docstrings.py` pass
with zero findings), and updated
`flashinfer/attention/prims_ts/README.md`, `docs/runtime_contract.md`,
and the QToken README.
- **AOT registration (`flashinfer/aot.py`):** Register
`gen_prims_ts_q_token_kv_block_sparse_metadata_module()` alongside the
unconditional arch-gated attention modules under `if has_sm100 or
has_sm103 or has_sm107:` (independent of `add_misc`).
- Release wheel coverage (`ci/cuda-versions.json`): ships in `sm100a`
and `sm103a` on CUDA 12.9/13.0, and in `sm100a`, `sm103a`, and `sm107a`
on CUDA 13.4/13.5 (`sm80`/`sm89`/`sm90a`/`sm120f`/`sm121a` are
excluded).
- Note: this precompiles the C++ metadata module; the CuTe DSL attention
kernels continue using `prims_ts/compile_cache.py`.
- **AOT spec hygiene
(`flashinfer/jit/q_token_kv_block_sparse_metadata.py`):**
- Prefer `jit_env.FLASHINFER_CSRC_DIR` and restrict checkout fallback
strictly to the default runtime package-data path
(`flashinfer/data/csrc`) so explicit AOT roots
(`aot.generate_jit_specs`) never silently pull files from the importing
checkout.
- Remove `@functools.cache` from the spec generator so
`FLASHINFER_CSRC_DIR` root switches stay authoritative
(`get_metadata_module()` in `metadata.py` remains cached).
- Drop forced `extra_cuda_cflags=["-lineinfo"]` so
`FLASHINFER_JIT_LINEINFO=1` controls lineinfo and AOT `.so` size stays
lean.
- **Heterogeneous AOT device resolution
(`flashinfer/attention/prims_ts/variants/q_token_kv_block_sparse_metadata/metadata.py`):**
- Enter `with torch.cuda.device(device_index):` around scalar
`wide_metadata_smem_bytes(...)` FFI calls (`get_max_workspace_size` and
`validate_wide_metadata_fits`).
- Add `resolve_metadata_module_for_device(device)` using
`_resolve_for_current_device()` once at plan time
(`prepare_metadata_plan` / `build_metadata`) so
`MetadataPlan.metadata_run` binds the concrete native `PackedFunc`
directly on mixed-GPU hosts with zero overhead on homogeneous hosts.
- **CPU tests (`tests/cpu/infra/test_aot_sm103_modules.py`):**
- Add `gen_prims_ts_q_token_kv_block_sparse_metadata_module` to
`SM103_SHARED_MODULES` and add CPU tests covering SM10x-only gating,
`FLASHINFER_CSRC_DIR` root switching, incomplete explicit AOT root
handling, `FLASHINFER_DISABLE_JIT=1` AOT loading without ninja, and
target-device scoping for scalar dispatch / heterogeneous proxy
unwrapping.

## 🔍 Related Issues

- Follow-up to #10597.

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

Suggested CI test targets: `tests/cpu/infra/test_aot_sm103_modules.py
tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py
tests/attention/test_attention_ts_decode.py`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 / SM103 / SM107 (plus CPU AOT spec lint & AOT
build import lanes across cu129–cu135)
- CUDA Toolkit: 12.9+ (`sm107a` provider wheel on 13.4+)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl` (for QToken attention tests; none for
CPU AOT tests)

## 🔬 Experimental Track

<!-- QToken-KV-block-sparse attention graduates to @flashinfer_api in
this PR. -->

## Reviewer Notes

- **Local verification (CPU login host):** `check_api_docs.py` (0
missing/stale for `flashinfer.attention.prims_ts`),
`check_docstrings.py` (0 failures across all 7 graduated QToken
symbols), `ruff check`, `ruff format --check`, `python -m py_compile`,
`git diff --check`, and host verification checks passed.
- **AI assistance:** Prepared with Devin and audited with a GPT
code-review sub-agent, then reviewed by the submitter.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added ahead-of-time support for Q-token KV block-sparse metadata on
compatible GPU architectures, including when runtime compilation is
disabled.
* Q-token KV block-sparse attention APIs are now stable and available
through top-level imports, with tracing support for one-shot and planned
runs across supported input formats.
* **Bug Fixes**
* Improved device-specific metadata resolution and shared-memory sizing
for attention operations.
* **Documentation**
* Added details on supported architectures, input layouts, block sizes,
planning and cache reuse, precompiled binaries, and runtime compilation.
Other PrimTS APIs remain experimental.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Perkz Zheng <67892460+PerkzZheng@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [88a828f](https://github.com/flashinfer-ai/flashinfer/commit/88a828fa267388d406d01c57fd4ada6c652a6307)

- **作者**: Yang Xu
- **时间**: 2026-12-11T04:36:55Z
- **提交信息**: ci: put the repo root on sys.path for plain pytest (#10700)

<!-- .github/pull_request_template.md -->

## 📌 Description

The public **JIT Unittest (T4)** lane has failed on every scheduled
`main` run since #10245. It fails at pytest startup, before any test
runs:

```
+ pytest -s tests/utils/test_sampling.py
  File "/workspace/tests/infra/test_helpers/parametrize.py", line 178, in pytest_addoption
    from scripts.infra.test_sharding.pytest_options import register_full_option
ModuleNotFoundError: No module named 'scripts'
```

Evidence: scheduled run 48508538878 (2026-12-10), job 149021014796. The
last green T4 run is scheduled run 48004856050 (2026-12-08 06:45 UTC),
which predates the #10245 merge.

**Cause.** #10245 made `tests/conftest.py` and
`tests/infra/test_helpers/parametrize.py` import
`scripts.infra.test_sharding`. `pytest.ini` selects
`--import-mode=importlib`, which does not add the rootdir to `sys.path`.
- The A10G shard lanes reach pytest through `jit_test_logging.sh`, which
calls `python -m pytest`; that puts the CWD on `sys.path`, so they still
work.
- `task_jit_run_tests_t4.sh` calls plain `pytest` and fails.
- The same happens for the documented local command `pytest
tests/<file>.py` from the repo root.
- `scripts/infra/task_test_single_node_comm_kernels.sh` also calls plain
`pytest`.

**Fix.** Add `pythonpath = .` to `pytest.ini`, so the rootdir is
importable under both entry points. This is one line and covers every
plain-`pytest` caller at once. The alternative was to make the T4 script
source the `jit_test_logging.sh` wrapper, but that only fixes T4.

**Nightly package tests.** `task_test_nightly_build.sh` copies
`pytest.ini` into an isolated `TEST_RUN_DIR` that holds `tests/`,
`benchmarks/` and a `scripts/infra/test_sharding` subset, but no
`flashinfer/` source. There `.` resolves to that directory, so the
installed wheel is still the `flashinfer` under test.

**Existing workarounds.** `tests/comm/conftest.py` and
`tests/moe_ep/test_nvlink_one_sided_sentinel.py` already insert the repo
root by hand for the same reason (spawned workers). They keep working,
and this PR leaves them in place.

## 🔍 Related Issues

- Regression from #10245.
- Similar symptom in the nightly lane: #6457 (closed).

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (`pre-commit run --files pytest.ini`: all
passed.)

## 🧪 Tests

- [x] Tests have been added or updated as needed. (Config-only change.)
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/utils/test_topk.py
tests/utils/test_sampling.py`

Local checks (pytest 9.0.3, plain `pytest --collect-only` with
`PYTHONPATH` unset, run from the repo root):

| Tree | `tests/utils/test_sampling.py` | `tests/utils/test_topk.py` |
|---|---|---|
| `main` | `ModuleNotFoundError: No module named 'scripts'` | same |
| this PR | 3068 collected | 1556 collected |
| this PR, nightly-style isolated dir (no `flashinfer/` source) | — |
1556 collected |

Not checked locally: a GPU run of the T4 lane.
- Targeted runs do not exercise this path: targeted T4 goes through
`task_run_unit_tests.sh`, which uses `python -m pytest`.
- The bare T4 lane runs only on full-suite runs, so the next scheduled
`main` run after merge is the real confirmation.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: any
- CUDA Toolkit: any
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## Reviewer Notes

AI-assisted: drafted with Claude Code and reviewed by the author.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- note to self: claude::5f6ee749-411e-4695-88f8-0290288eaa96 — "CIFIX
task brief and spectraweaver guide worker" -->


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Improved plain `pytest` compatibility when importlib mode is enabled.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [774302e](https://github.com/flashinfer-ai/flashinfer/commit/774302ed6facbd094f875f7484281d2acded5af6)

- **作者**: Andrii Skliar
- **时间**: 2026-12-11T00:18:21Z
- **提交信息**: [experimental] b12x: PRQ follow-ups: review fixes, per-tensor weight_scale_2, uint8 seed bytes, PRQ format names (#10683)

<!-- .github/pull_request_template.md -->

## 📌 Description

Follow-up to #10554 (PRQ seed-compressed weights in the experimental
B12X backend, SM12x), in five parts.

**1. Review follow-ups from #10554.**

- `mm_nvfp4_input` on a hybrid plan always runs an A4 state. Before, a
call at or below `a16_max_tokens` could pick the A16 child.
- The one-token A4 route cache keeps the first published tensors
(`setdefault`).
- Gated P1/P3 and P2 G32/G16 A4 MoE above the fused loop's token limit
default to the staged M128 tile. Before, the default failed validation.
- The test helper `expand_prq2_projection` expands large layers one
expert at a time, and the autotune test uses a fresh selection cache.

**2. Optional per-tensor `weight_scale_2`.** A PRQ weight can carry one
FP32 scale on top of its signed E4M3 block scales, as ModelOpt NVFP4
does with `weight_scale_2`. The scale goes into the epilogue alpha (A16,
SIMT GEMV, A4, `mm_nvfp4_input`) and into the per-expert MoE globals.
With W2-s or static input scales it multiplies only the A4 alpha, never
G. Without it the alpha stays 1.0, so existing weights keep their exact
output bits.

**3. Seeds are uint8 bytes.** This changes the experimental API that
#10554 added. `pack_weight`, `PRQ2Weights` and
`prepare_prq2_moe_weights` take PRQ seeds only as uint8: the
little-endian seed words of each row, `K/8` (PRQ1), `K/4` (PRQ2) or
`3K/8` (PRQ3) bytes. The kernels do not change. A uint16 or int32 seed
tensor fails with an error that names the layout;
`seeds.view(torch.uint8)` converts it without a copy.

**4. PRQ format names.** The formats now use the name of the ModelOpt
checkpoints, PRQ, everywhere in B12X: recipes `prq1`/`prq2`/`prq3`,
`PRQ2Weights`, `PackedSource(format="prq2", prq2_group_size=...,
prq_codec=...)`, `b12x._lib.prq_codec`, `PRQ.md`, `B12X_PRQ1_PRNG`.
There are no aliases for the old names, as the API is experimental and
part 3 already breaks callers. The commit also moves the PRQ code out of
the IQ2_XS files: the dense packer and the PRQ fields of the weight go
to `gemm/blockscaled/_prq.py` (`PRQLinearWeight`, a subclass of
`BlockQuantLinearWeight`), the PRQ branches of the M1 SIMT GEMV go to
`_prq_gemv.py`, and the PRQ seed staging helpers of the staged MoE
kernels go from `nvfp4_phase1.py` to `prq_staging.py`. `_iq2_xs.py` and
`_iq2_xs_gemv.py` are main's code again, minus the PRQ parts. Nothing
else changes; outputs are bit-identical.

**5. Review follow-ups** (bdd194a9e..5f026a547, fixes for the reviews of
4dc62e56b).

- `weight_scale_2` must be a float32 tensor with one value, or one value
per expert for MoE; anything else fails with a `TypeError`. The scale
copies and the dense W2-s alpha are made outside inference mode and
without autograd history.
- Seed bytes that are not contiguous, or whose address, storage offset
or outer stride does not fit the word view, get one aligned copy
(`prq_codec.seed_words`); aligned bytes are used in place.
- Tuning versions are bumped, so cached selections are tuned again:
`moe.decode` query schema 23 and candidate contract 25,
`gemm.blockscaled_precision` query schema 8 and candidate contract 22.
- `PRQLinearWeight` is exported (codec default `"prq2"`). The PRQ GEMV
refuses non-PRQ codecs, no longer takes an unused pointer (compile key
version 2), and its program cache follows `B12X_PRQ1_PRNG` for an
unsuffixed `"prq1"`.
- Smaller fixes: `mm_nvfp4_input` with a 0-D input,
`pack_p3_seeds`/`unpack_p3_seeds` with 0 rows or a bad width, "a PRQ" in
messages, `PRQ.md` and comments.
- New tests: `weight_scale_2` on A16 split-K, hybrid plans,
`mm_nvfp4_input`, a non-unit activation scale, a plan with another
global scale kind, and the MoE micro, unstaged dynamic, dynamic M1 FP32
atomic, W2-s, static-input and A16-cutoff paths; invalid scale inputs;
unaligned, transposed or oddly strided seed bytes; the one-token route
cache; and the peak memory of the chunked `expand_prq2_projection`.

**Usage**

```python
import torch
from b12x.gemm import blockscaled
from b12x.moe import fused_moe as moe

# Dense PRQ2: uint8 seed bytes [N, K/4], signed E4M3 scales [N, K/128], optional FP32 scale_2.
weight = blockscaled.pack_weight(
    seeds_u8, scales, recipe="prq2", weight_scale_2=torch.tensor([s2], device="cuda")
)

# MoE: one scale_2 per expert [E] (or one value for all experts).
weights = moe.PRQ2Weights(
    w13_seeds_u8, w13_scales, w2_seeds_u8, w2_scales,
    w13_weight_scale_2=w13_s2, w2_weight_scale_2=w2_s2,
)

# An older uint16 or int32 seed tensor converts without a copy:
seeds_u8 = old_seeds.view(torch.uint8)
```

**Test results**

| Check | Result |
|---|---|
| `pre-commit run --all-files` | pass |
| CPU (macOS, no CUDA), the touched test files | 1373 passed, 830
skipped; the 65 failures and 12 errors all need CUDA, the CuTe DSL or
the repository's pytest plugin, which this host does not have (same set
before and after the rename) |
| GPU, DGX Spark (GB10, SM121), head with the rename (4dc62e56b): the
touched test files, the six IQ2_XS test files, plus
`examples/experimental/b12x_prq.py` | 3045 passed, 28 skipped, 0 failed
(98 min). The example matches its references: dense A4 relative L2
0.0017 against the quantized-activation reference, MoE A16 0.0033
against BF16, MoE A4 0.0023 against the quantized-activation reference |
| GPU, GB10: rename check: output hashes of dense IQ2_XS/IQ2_XXS/Q8_0
(SIMT GEMV and tensor-core paths) against main, and of dense PRQ1/2/3
(G128/G32/G16, A16/A4, GEMV, `weight_scale_2`) and the example's dense
and MoE results against the commit before the rename | 40 of 40 equal:
12 IQ2 cases equal main (and the IQ2 GEMV compile key equals main's), 28
PRQ cases equal the commit before the rename |
| GPU, GB10, head with the review follow-ups (5f026a547): all 24 PRQ
test files, `gemm/test_iq2_xs.py`, `test_registry.py` | 2771 passed, 28
skipped, 0 failed: MoE files 1655 passed, 28 skipped (5f026a547, 80
min); gemm, codec, IQ2_XS and registry files 1116 passed (99dd38eec; the
head adds only an outer-stride check in `seed_words` and test changes;
13 min) |
| GPU, GB10: `weight_scale_2` tests (dense and MoE, A16 and A4), at the
head: scale_2 against the same weight with scale_2 folded into its block
scales; scale_2 = 1 against none | pass: 9 dense cases (A16 SIMT GEMV,
A16 tensor core, A16 split-K, A4, hybrid plan, `mm_nvfp4_input`,
activation scale 2) give the bits of the folded block scales, scale_2 =
1 gives the bits of none, and a plan of the other global scale kind
refuses the weight; 10 MoE cases (A16, dynamic M1 FP32 atomic, fused A4
loop, staged P3 and P1, micro, unstaged dynamic, static input, A16
cutoff) match the folded scales within 1e-3 relative L2, and with W2-s
an FC2 scale_2 of 2 doubles the output |

## 🔍 Related Issues

Follow-up to #10554. Tracking issue: #10553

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

Suggested CI test targets: `tests/experimental/b12x/test_prq_codec.py
tests/experimental/b12x/gemm/ tests/experimental/b12x/moe/`

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM12x (validated on SM121 / DGX Spark GB10)
- CUDA Toolkit: any version supported by the B12X CuTe DSL backend
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: the B12X CuTe DSL dependencies (`nvidia-cutlass-dsl`,
`cuda-python`) and Triton

## 🔬 Experimental Track

- [x] This PR is **experimental**: it changes code under
`flashinfer/experimental/` only. Tracking issue: #10553
- [x] Core changes: docstring only (`flashinfer/b12x_blockscaled.py`
names PRQ and links `PRQ.md`).
- [x] Tests live in `tests/experimental/` and were validated on the
intended hardware; the runnable example is updated
(`examples/experimental/b12x_prq.py`).
- [x] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"`.
  - [x] **Test scope declared below.**

```experimental-tests
tests/experimental/b12x/test_prq_codec.py
tests/experimental/b12x/gemm/
tests/experimental/b12x/moe/
```

## Reviewer Notes

- API change (part 3): callers that pass uint16 or int32 seeds add
`.view(torch.uint8)`. `b12x._lib.prq_codec.pack_p3_seeds` still returns
int32 words; pass `pack_p3_seeds(s).view(torch.uint8)`.
- The PRQ SIMT GEMV multiplies its FP32 sum by the alpha before the BF16
store (1.0 without scale_2). It has its own compile key
(`gemm.prq.simt`); the IQ2_XS GEMV kernel and key are main's.
- Commit 4 is a rename and move only: `git show -M` lists the renamed
files; `git show --color-moved` shows the moved blocks (`_prq.py`,
`_prq_gemv.py`, `prq_staging.py`). Against main, `_iq2_xs.py` only loses
lines, and `_iq2_xs_gemv.py` changes two lines besides deletions (`elif`
-> `if` at the new head of the branch chain, and a trailing comma).
- `PRQLinearWeight` holds `w2s_alpha` and `weight_scale_2`, which
`BlockQuantLinearWeight` no longer has; `pack_weight(...,
recipe="prq*")` returns it.
- This work was developed with AI assistance. The author reviewed the
changes.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added PRQ1, PRQ2, and PRQ3 support for packing and running dense and
fused mixture-of-experts workloads, including A4 and A16 execution
paths.
* Added byte-based seed inputs and optional `weight_scale_2` support for
PRQ weights.
* Expanded PRQ scale-group and layout support, including small groups
and K-tail handling.

* **Compatibility**
* Replaced NRV naming and public weight types with PRQ equivalents.
Existing NRV-specific integrations are no longer available.

* **Documentation**
  * Updated PRQ format and usage guidance.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4885
- **最后更新**: 2026-12-12T05:20:51Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35092
- **最后更新**: 2026-12-12T11:28:19Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: equilibrium, Sayak Paul

## AI分析总结

# huggingface/diffusers 昨日提交分析

## 1. 主要更新类型
- **文档更新**：两项提交均属于文档/说明性质的维护性变更，未涉及核心功能新增、Bug修复或性能优化。

## 2. 关键变更点及其与项目整体方向的关系

- **GGUF转换说明改进**（c092882）：更新了将Diffusers检查点转换为GGUF格式的链接说明。GGUF是量化格式，便于模型在资源受限环境部署，这与diffusers推动模型"易用、易部署"的方向一致，降低用户在格式转换过程中的信息获取成本。
- **修复失效文档URL**（72e39e4）：清理错误信息、docstring及guider、auto model、modeling与scheduling utils中的过期文档锚点，并用doc-builder重新排版离线模式提示。这属于代码库健康度维护，确保开发者查阅文档时不会遇到404或失效锚点。

## 3. 对项目的影响和潜在意义

- **用户体验层面**：文档链接失效是开源项目长期积累的常见问题，及时修复可避免用户（尤其是新手）在调试或查阅API时受阻，提升项目专业形象。
- **生态兼容层面**：GGUF转换指引的更新反映项目在跟进量化/轻量化部署生态（如llama.cpp等工具链），使diffusers模型更易融入边缘计算和推理优化场景。
- **影响范围有限**：这两项变更均为文档层面，不影响运行时行为，风险极低，但对项目长期可维护性有正面累积效应。

## 4. 值得关注的技术点

- **doc-builder工具链使用**：第二个提交特别提到用doc-builder重新排版离线模式提示行，说明项目已有统一的文档格式化规范，贡献者需遵循该工具而非手工换行，这是协作规范化的体现。
- **多模块文档锚点清理**：涉及guider、auto model、modeling、scheduling等多个核心模块的docstring，说明文档债务分布在代码库多个角落，后续可能仍有类似清理工作需要持续进行。
- **Co-authored-by占位符**：提交中出现`Your Name <your.email@example.com>`占位符，可能是合并流程中遗漏的元数据，值得关注是否为流程疏漏。

## 5. 基于README背景对项目发展的评估

README表明diffusers是HuggingFace维护的扩散模型核心库，定位为标准化、易用的生成模型工具。这两项提交虽小，但体现了项目在**成熟期的精细化运营**：不追求功能激进扩展，而是通过持续的文档修正与生态说明更新，巩固"开箱即用"的用户体验承诺。对一个已被广泛采用的库而言，文档准确性与部署指引的时效性，往往比新功能更能决定用户留存与社区贡献意愿。总体上，这两个提交是项目健康度维护的正常组成部分，有助于维持社区信任并降低支持成本。

## 详细提交记录

### [c092882](https://github.com/huggingface/diffusers/commit/c09288269fc9aa6902686dc29c38ef6af77c8d65)

- **作者**: Sayak Paul
- **时间**: 2026-12-11T01:30:40Z
- **提交信息**: Improve GGUF conversion instructions with link (#15566)

Updated the link for converting Diffusers checkpoint to GGUF format.

### [72e39e4](https://github.com/huggingface/diffusers/commit/72e39e4133b6854e4ffec30a31cef514c32e9aab)

- **作者**: equilibrium
- **时间**: 2026-12-11T00:32:38Z
- **提交信息**: Fix stale documentation URLs in error messages and docstrings (#15517)

* Fix stale documentation URLs in error messages and docstrings

* Fix remaining stale doc anchors in guider, auto model, modeling and scheduling utils

* style: rewrap offline-mode tip lines with doc-builder

---------

Co-authored-by: Your Name <your.email@example.com>

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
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


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13496
- **最后更新**: 2026-12-12T10:23:02Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: Zhongjie Duan, Jinyan Ye

## AI分析总结

## DiffSynth-Studio 昨日提交分析（1批，2次提交）

### 1. 主要更新类型
- **功能新增 + 文档更新**：注册额外的模型配置文件，并新增 ComfyUI 工作流及配套文档。
- 无 Bug 修复、性能优化或大规模重构。

### 2. 关键变更点及与项目方向的关系
- **注册额外模型配置（#1898）**：扩展了模型配置文件的注册机制，使项目能支持更多预训练模型/变体的开箱即用加载。这与 DiffSynth-Studio 作为"多模型统一扩散合成平台"的定位一致——持续接入新模型是其核心发展路径。
- **新增 ComfyUI 工作流（#1897）**：提供即用型工作流和使用文档，降低用户在 ComfyUI 生态中使用 DiffSynth 模型的门槛。这表明项目正积极向流行的节点式工作流生态靠拢，扩大用户覆盖面。

### 3. 对项目的影响和潜在意义
- **提升可用性**：新配置文件让用户无需手动编写配置即可调用更多模型；新工作流让用户"复制即可跑"，显著缩短上手路径。
- **生态整合**：通过 ComfyUI 工作流将 DiffSynth 的模型能力嵌入第三方主流工具链，有助于获取社区用户、提高项目在 AIGC 创作圈的曝光度（README 中 Trendshift 徽章也印证了对社区热度的关注）。
- **维护成本较低**：均为增量式提交，风险小，属于典型的"易用性打磨"型迭代。

### 4. 值得关注的技术点
- **模型配置注册机制的设计**：值得关注其是否采用集中式注册表、是否有自动发现机制，这决定了后续接入新模型的扩展性。
- **ComfyUI 工作流与文档的同步维护**：工作流文件对 ComfyUI 版本和依赖节点较敏感，后续需关注其兼容性更新策略。
- 提交采用 PR 合并、带分步提交信息的规范流程，说明项目协作流程较为成熟。

### 5. 基于项目背景对发展的影响
DiffSynth-Studio 是 ModelScope 阵营下推动扩散模型（尤其是视频/图像生成）落地的工具平台。这两项提交虽小，但体现了项目的两条主线：**持续扩展模型覆盖面**（配置文件注册）和**深化生态分发**（ComfyUI 工作流）。前者夯实技术底座，后者扩大用户入口，二者共同支撑项目从"研究代码库"向"易用的生产级工具"演进。这类持续的小步快跑有助于维持社区活跃度与模型迭代节奏，是项目健康发展的积极信号。

## 详细提交记录

### [7d490db](https://github.com/modelscope/DiffSynth-Studio/commit/7d490db324a7da7a4d166bdb03fa50d3e4abf7a6)

- **作者**: Zhongjie Duan
- **时间**: 2026-12-11T08:45:55Z
- **提交信息**: register extra model config files (#1898)

### [01087d3](https://github.com/modelscope/DiffSynth-Studio/commit/01087d3ef8982c9a22231254b2e02536470278a8)

- **作者**: Jinyan Ye
- **时间**: 2026-12-11T07:28:34Z
- **提交信息**: Add New ComfyUI Workflows (#1897)

* add ComfyUI workflows and docs

* update ComfyUI workflow

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39729
- **最后更新**: 2026-12-12T10:29:27Z

## 提交统计

- **昨日提交总数**: 105
- **提交者数量**: 63
- **主要提交者**: Elia Liu, Noridom1, Arvin Wu

## AI分析总结

# SGLang 昨日提交分析（共 105 条）

## 1. 主要更新类型分布
- **性能优化（约 34 条）**：占比最高，涵盖投机解码、CUDA Graph、MoE/EP 内核、注意力算子、多模态与 AMD/NVIDIA 硬件加速。
- **功能新增（约 30 条）**：新模型 Day-0 支持（DeepSeek V4.1、GLM-5.3-Flash、Kimi-K3、Amazon Ergo、ERNIE 5.5 等）、Rust 服务端、Mooncake 弹性 EP、模拟器流水线并行、MTP 分片加载、可观测性增强。
- **Bug 修复（约 43 条）**：集中在 PD 分离、投机解码、KV 缓存、模型加载、调度器、多模态与量化。
- **重构/测试/CI/文档**：H20 Runner 与 NPU 测试恢复、Intel/AMD nightly 基准、代码清理与 cookbook 更新。

## 2. 关键变更与项目方向
- **投机解码深度优化**：corrector 主机工作与 draft 图并行（Domino 模式）、一次性 rollout 启动、fused KV workspace 归属修复、融合 verify 后端 scratch 元数据治理，持续压低解码延迟。
- **PD 分离成熟化**：FP4 KV scale 传输、TTFT 计量口径、统一内存 page-move 等待、每请求重试预算、SWA 缓存定价、混合模型 PP prefill-decode 层配对修复——推动分布式推理从「能跑」走向「可观测、可运维」。
- **Rust 服务端演进**：Beam chat 模板渲染、请求 schema 严格校验、路由鉴权级别、指标读取计数，承担生产级入口职责。
- **MoE 与多机扩展**：Mooncake Elastic EP scale-up、SM90 MXFP4 Marlin MoE 跳过非活跃路由、FlashInfer one-sided A2A 与 DP attention 共存、MiniMax-H3 Ulysses 通信重叠，强化大规模专家并行。
- **NVIDIA 全栈压榨**：CUDA Graph 初始化预捕获 MetadataGlueGraph 并预上传、KDA FP32 状态分块、SM80 DeepSeek V4 KV 反量化、SM107 融合 all-reduce、prefill 图跳过 self-copy。
- **多后端生态**：AMD gfx950 计数排序、AIter/DSpark on Ascend、NPU MLA 草稿索引保留，多硬件战略推进。
- **量化健壮性**：ModelOpt 混合精度配置、NVFP4 MoE 块释放、Qwen MTP 分片选择，降低部署内存与正确性风险。

## 3. 对项目的影响
性能类提交多为消除隐性开销（跳过 self-copy、避免双份 IPC 池、tokenizer 复用），累积收益在长上下文与多模态高吞吐场景显著；大量分布式边界条件修复降低生产部署风险，是稳定性的关键投入。可观测性与 load-report 增强使 SGLang 更易被 Dynamo 等编排系统集成。NVIDIA、Intel、AMD、阿里、中科大等高频贡献，生态协作深化；CI 基建保障多硬件回归质量。多个提交由 Claude 协作完成，AI 辅助开发已深度进入日常工作流。

## 4. 值得关注的技术点
- **Domino 投机解码**调度设计，或推广到更多解码路径。
- **CUDA Graph 预捕获与预上传**，显著降低首请求延迟。
- **模拟器支持输出长度、投机解码与流水线并行建模**，为容量规划提供工具。
- **Torch 2.15 升级适配**（diffusion 修复、RMSNorm 位精确测试），需警惕上游回归。
- KDA DWDP 更名、防御性 getattr 移除等纯重构，体现代码库清理意识。

## 5. 对项目发展的意义
SGLang 正沿 README 定位的「LLM 与多模态快速推理引擎」，在三条主线同步推进：**其一**，通过投机解码、CUDA 图、融合算子持续压低延迟；**其二**，通过 PD 分离、Rust 服务端、可观测性把性能优势转化为可运营的生产能力；**其三**，通过新模型 Day-0 支持与 AMD/NPU 多后端扩大生态覆盖。项目整体正从「推理性能标杆」向「生产级多硬件推理平台」演进——短期关注投机解码与 PD 分离的正确性收口，中长期看点是 Rust 入口与模拟器等基础设施的成熟度。

## 详细提交记录

### [9198834](https://github.com/sgl-project/sglang/commit/9198834eedbb7f7a7a30897bad59d1c3e1df6b9d)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-11T23:53:51Z
- **提交信息**: [Perf] environ: Disable THP at import so every process inherits SGLANG_DISABLE_THP (#57403)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ba5561f](https://github.com/sgl-project/sglang/commit/ba5561fb8908735c4c89f4eddb38951333d5be40)

- **作者**: Yuwei An
- **时间**: 2026-12-11T23:49:40Z
- **提交信息**: [Perf] speculative: Domino corrector host work beside the draft graph (#54252)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b8e5f29](https://github.com/sgl-project/sglang/commit/b8e5f29066b5037bf75035db9a52e0e2aa53206b)

- **作者**: Jimmy Shong
- **时间**: 2026-12-11T23:30:26Z
- **提交信息**: [Feat] rust: Add Beam chat template renderer and reasoning parser (#55763)

### [5988c19](https://github.com/sgl-project/sglang/commit/5988c1931408c99b7fb24e2c55ffea661029d642)

- **作者**: Yuwei An
- **时间**: 2026-12-11T23:09:09Z
- **提交信息**: [Perf] speculative: Domino corrector rollout in one launch (#54251)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f96227d](https://github.com/sgl-project/sglang/commit/f96227d3581d22be0c200dda1f5838b6054a550f)

- **作者**: Yichi Zhang
- **时间**: 2026-12-11T22:58:59Z
- **提交信息**: [Doc] cli: Add a CLI Guide page (#55940)

### [2c7af48](https://github.com/sgl-project/sglang/commit/2c7af486230f975ce7dc9f201ec1c935bca4b653)

- **作者**: Jae B.
- **时间**: 2026-12-11T22:44:13Z
- **提交信息**: [Fix] pd: Transfer FP4 KV cache scales (#55381)

Co-authored-by: wenhug <huangwenon@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [85d46f4](https://github.com/sgl-project/sglang/commit/85d46f4a7e5399e99c7eab9d363e6ce134d09993)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-11T22:09:40Z
- **提交信息**: [Fix] spec/dflash: Keep captured fused KV materialize off the reallocatable workspace (#57105)

### [35c9c19](https://github.com/sgl-project/sglang/commit/35c9c1902b3258750aaa368db72b0cbbc8d8dc69)

- **作者**: Arvin Wu
- **时间**: 2026-12-11T22:07:19Z
- **提交信息**: [Feat] observability: Set one request's trace level from its tracestate (#53158)

### [01efe0f](https://github.com/sgl-project/sglang/commit/01efe0f4da6e3bfeb8fc8506fb03e974dc8e1271)

- **作者**: metamergebot
- **时间**: 2026-12-11T21:53:29Z
- **提交信息**: [Feat] load-report: Report the GPU KV eviction age in /v1/loads (#57368)

Co-authored-by: metamergebot <>
Co-authored-by: libertyeagle <libertyeagle@users.noreply.github.com>

### [7c53bda](https://github.com/sgl-project/sglang/commit/7c53bda54bd21fdf8d92acacfa5d983d68eaf74b)

- **作者**: Shangming Cai
- **时间**: 2026-12-11T21:44:39Z
- **提交信息**: [CI] disagg: Move test_disaggregation_pp back to the 8-gpu-h20 runner (#57389)

### [cced570](https://github.com/sgl-project/sglang/commit/cced5702696ff287d2907b2baa362f6978afa554)

- **作者**: em-dreyer
- **时间**: 2026-12-11T21:24:42Z
- **提交信息**: [CI] pr-test-extra: Re-enable the 8-gpu-h20 job now that H20 runners are back (#57377)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f8cc23f](https://github.com/sgl-project/sglang/commit/f8cc23f2a62555bd62f2d550477f91f4c022b7d2)

- **作者**: metamergebot
- **时间**: 2026-12-11T21:24:02Z
- **提交信息**: [Fix] one_batch_server: Serialize the /generate payload before the timer starts (#57172)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>

### [ce1f340](https://github.com/sgl-project/sglang/commit/ce1f3401a74d1f5f373fe7bcd60ef2fa515e24af)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-11T21:07:04Z
- **提交信息**: [Perf] lora: Build MoE LoRA routes beside the base gate/up stage for SM90 and SM100 decode (#56169)

### [c77a837](https://github.com/sgl-project/sglang/commit/c77a837242348603d1bab737e51523bbc0027a51)

- **作者**: Khoa Pham
- **时间**: 2026-12-11T20:30:40Z
- **提交信息**: [Feat] kimi_k3: Support EPLB redundant experts (#57195)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4585378](https://github.com/sgl-project/sglang/commit/45853785fe243181b433324069702d170a468ce6)

- **作者**: DarkSharpness
- **时间**: 2026-12-11T20:22:12Z
- **提交信息**: [Fix] fused-all-reduce: Match the unfused mHC post rounding order in the push epilogue (#57329)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [fa54dfb](https://github.com/sgl-project/sglang/commit/fa54dfbb664902fedc547f1fb873b118327f81cd)

- **作者**: metamergebot
- **时间**: 2026-12-11T20:04:07Z
- **提交信息**: [Feat] rust-server: Let a package read the listener's intake counters and its accepted-but-unpushed request count (#57191)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [35e59ce](https://github.com/sgl-project/sglang/commit/35e59ce34fbb23dddf9a6c35e58cf366506e4c13)

- **作者**: metamergebot
- **时间**: 2026-12-11T20:03:51Z
- **提交信息**: [Perf] prefill-cuda-graph: skip the self-copy when input_embeds already fills the static slot (#57087)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: oulgen <oulgen@users.noreply.github.com>

### [6c72621](https://github.com/sgl-project/sglang/commit/6c726219815afaf8f08947915b3f534b86408045)

- **作者**: metamergebot
- **时间**: 2026-12-11T20:03:17Z
- **提交信息**: [Fix] mem_cache: Price a PD decode server's SWA request cap from the rows its window retirement keeps (#57137)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: xiezhq-hermann <xiezhq-hermann@users.noreply.github.com>

### [d8fff3b](https://github.com/sgl-project/sglang/commit/d8fff3be2bd7e8d2b58f71791d0d00aee77fb01d)

- **作者**: mqhc2020
- **时间**: 2026-12-11T19:18:43Z
- **提交信息**: [Perf] [AMD] carv2: Fused all-reduce + add + RMSNorm for custom all-reduce v2 (#49506)

### [0fe350a](https://github.com/sgl-project/sglang/commit/0fe350a19105bb15e51bd9461520c64076353739)

- **作者**: Bowen Wang
- **时间**: 2026-12-11T18:53:23Z
- **提交信息**: [Perf] mm: Keep Qwen-VL image features on GPU for requests with many images (#56128)

### [075e2b3](https://github.com/sgl-project/sglang/commit/075e2b377f14e04c7c31e49e8dcc88f07c25148b)

- **作者**: Mick
- **时间**: 2026-12-11T18:39:47Z
- **提交信息**: [Perf] multimodal: Resume the tokenizer once per request's media loads (#55646)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [24615f4](https://github.com/sgl-project/sglang/commit/24615f48f2b2cfb1afcb36456371172c150ee6f7)

- **作者**: Bowen Wang
- **时间**: 2026-12-11T18:14:38Z
- **提交信息**: [Fix] mm: Stop reserving the CUDA IPC feature pool twice when sizing the KV cache (#56079)

### [5892a3c](https://github.com/sgl-project/sglang/commit/5892a3c24a8b085e7c818cf73e1b72f27ef38ea6)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-11T17:51:57Z
- **提交信息**: [Feat] nemotron-decision: Support LoRA adapters (#51365)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [dc4c38d](https://github.com/sgl-project/sglang/commit/dc4c38dbd2ff0cbefae6ed43494ad83d27cc9dd7)

- **作者**: Elia Liu
- **时间**: 2026-12-11T17:32:51Z
- **提交信息**: [Fix] dsv4: Turn the V4.1 candidate scheme off when candidate_topk_blocks is 0 (#49784)

### [13e05b5](https://github.com/sgl-project/sglang/commit/13e05b54003749cfd2763d612cc52fd68e82f0ff)

- **作者**: Bowen Wang
- **时间**: 2026-12-11T14:56:07Z
- **提交信息**: [Perf] mm: Build Qwen-VL image position ids without torch's intra-op thread pool (#56847)

Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [ddaf816](https://github.com/sgl-project/sglang/commit/ddaf8161086f1630ee9dd2c48c5d1b1d015ddf51)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-11T14:30:59Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches (GLM-5.3-Flash GB300 megakernel, MiniMax-M3.1-Flash GB300 Dynamo, Qwen3.8 B200 Dynamo agg) (#57304)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a9e4548](https://github.com/sgl-project/sglang/commit/a9e45487680f02bc9be8043d9495c2e967b463fe)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-11T12:22:24Z
- **提交信息**: [Test] diffusion: Hold the bit-exact RMSNorm tests to ATen's F.rms_norm under Torch 2.15 (#57276)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [01cd8bc](https://github.com/sgl-project/sglang/commit/01cd8bc72e28ba120d407b2640d16fe553361813)

- **作者**: Cheng Wan
- **时间**: 2026-12-11T11:08:55Z
- **提交信息**: [Refactor] inkling: Write and commit verify conv windows at request-unit scratch rows (#57181)

### [70bc9b1](https://github.com/sgl-project/sglang/commit/70bc9b16ffea1a48179edec01d04255b5b352f2e)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-11T10:47:10Z
- **提交信息**: [Fix] GLM-5.3-Flash: Relay image embeddings across MTP prefill stages (#55224)

Co-authored-by: qdym188 <21372552+qdym188@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [ed5df8d](https://github.com/sgl-project/sglang/commit/ed5df8d80c951b9cb62a27ad305ab7d7bfc93d1e)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-11T10:46:27Z
- **提交信息**: [Fix] deepseek-v4.1: Preserve parameter names after linking mHC layers (#55930)

Co-authored-by: Jiajun Li <guapisolo@gmail.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f707b83](https://github.com/sgl-project/sglang/commit/f707b83d49d69af9a74bfcd7d9f15242d1b79396)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-11T10:46:00Z
- **提交信息**: [Test] deepseek-v4.1: Cover per-request SWA replay in the DP graph vote (#56203)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [fd09960](https://github.com/sgl-project/sglang/commit/fd09960d5c7fe1ccd18a8108cc022999a0458c01)

- **作者**: nvjullin
- **时间**: 2026-12-11T10:45:24Z
- **提交信息**: [Feat] moe: Allow FlashInfer one-sided A2A with attention TP inside DP attention (#56656)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [3682a16](https://github.com/sgl-project/sglang/commit/3682a165c8ddbaed7f74a23dc8c35db35c6e6299)

- **作者**: Lee Nau
- **时间**: 2026-12-11T10:42:28Z
- **提交信息**: [Feat] flashinfer-autotune: Keep MegaMoE tuning in the managed v2 store (#56840)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e30a82e](https://github.com/sgl-project/sglang/commit/e30a82e1b3c11e9a8b0e53e30481078d16fdd1b4)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-11T10:32:52Z
- **提交信息**: [Fix] function_call: Drop Gemma 4 tool calls cut off by max_tokens (#52648)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [349b33f](https://github.com/sgl-project/sglang/commit/349b33f8eb4e7c6f72157fb9fee7124bc6f6b419)

- **作者**: Zhong Zheng
- **时间**: 2026-12-11T09:59:18Z
- **提交信息**: [Feat] [NVIDIA] flashinfer_megamoe: SM120 prefill support with FlashInfer's cake MegaMoE backend (DeepSeek-V4-Flash) (#44359)

Co-authored-by: Zhong Zheng <zhongz@nvidia.com>

### [a96652a](https://github.com/sgl-project/sglang/commit/a96652ab64d2b52c6f403a7add2e5d63c7a70570)

- **作者**: Xinguo Zhu
- **时间**: 2026-12-11T09:43:00Z
- **提交信息**: [CI] permissions: grant ci access for team-ai (#55870)

### [2bff9ed](https://github.com/sgl-project/sglang/commit/2bff9ed8637509a02f473cfd6aa2c591823b0819)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-11T09:41:21Z
- **提交信息**: [Feat] model: Add core Day-0 support for Amazon Ergo (#54692)

Co-authored-by: Jhao-Ting Chen <jhaotingc@nvidia.com>
Co-authored-by: Wenwen Gao <94138584+snowmanwwg@users.noreply.github.com>

### [69a52d5](https://github.com/sgl-project/sglang/commit/69a52d5723f00e960e16aba1a2ab5172d2c97060)

- **作者**: lihaoming45
- **时间**: 2026-12-11T09:36:57Z
- **提交信息**: [Feat] [NPU] DSpark: Enable DeepSeek V4.1 compact verify on Ascend A3 and A5 (#52849)

Co-authored-by: Kailong Lu <kelonlu@163.com>
Co-authored-by: Aki Yang <kindradowers94500@outlook.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [4d61ebf](https://github.com/sgl-project/sglang/commit/4d61ebf5d6f14292a2e0fa3c22df3ef3b205e740)

- **作者**: Bingxu Chen
- **时间**: 2026-12-11T09:26:51Z
- **提交信息**: [Fix] [AMD] linear-attn: Reject aiter verify for ReplaySSM spec before the Mamba2 model check (#56750)

### [30296ac](https://github.com/sgl-project/sglang/commit/30296ac30865933aa676329333721e71ed27bf36)

- **作者**: metamergebot
- **时间**: 2026-12-11T09:24:35Z
- **提交信息**: [Feat] rust-server: Let an embedding package declare a route's auth level (#56844)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: wpc <wpc@users.noreply.github.com>

### [637dc47](https://github.com/sgl-project/sglang/commit/637dc47b90d7c9e42663e000c44a9facb6e9b2b6)

- **作者**: metamergebot
- **时间**: 2026-12-11T09:24:28Z
- **提交信息**: [Fix] disaggregation: End a unified-memory page-move wait with the transfer, not a deadline of its own (#56839)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>

### [26df98e](https://github.com/sgl-project/sglang/commit/26df98e11f011a2cbce554ea7b1809033e071c83)

- **作者**: metamergebot
- **时间**: 2026-12-11T09:24:21Z
- **提交信息**: [Fix] rust-server: Count a dropped call's speculative verify steps with its tokens (#56814)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: 842974287 <842974287@users.noreply.github.com>

### [2903e3a](https://github.com/sgl-project/sglang/commit/2903e3a1f99d964aa2ef5809aad0757be3985ce5)

- **作者**: metamergebot
- **时间**: 2026-12-11T09:24:14Z
- **提交信息**: [Fix] pd: Count a decode server's time to first token from the prefill's receipt (#56608)

Co-authored-by: yeqcharlotte <yeqcharlotte@users.noreply.github.com>
Co-authored-by: bingxche <195740905+bingxche@users.noreply.github.com>

### [c671b87](https://github.com/sgl-project/sglang/commit/c671b87e824746a539846f4332322df2fb141c73)

- **作者**: metamergebot
- **时间**: 2026-12-11T09:24:07Z
- **提交信息**: [Feat] rust-server: Refuse or classify every /generate request field outside the schema (#56493)

Co-authored-by: shodoco <shodoco@users.noreply.github.com>
Co-authored-by: bingxche <bingxche@users.noreply.github.com>

### [bb91c85](https://github.com/sgl-project/sglang/commit/bb91c852ca0c666e4118b1328abe8b5b53cfa010)

- **作者**: metamergebot
- **时间**: 2026-12-11T09:24:01Z
- **提交信息**: [Perf] entrypoints: Serve /metrics from a helper process so scrapes do not stall token streams (#56463)

Co-authored-by: luccafong <luccafong@users.noreply.github.com>
Co-authored-by: CoderHam <CoderHam@users.noreply.github.com>

### [fd746f6](https://github.com/sgl-project/sglang/commit/fd746f6a56723e2887bd03c5d7ad04918bf07f17)

- **作者**: metamergebot
- **时间**: 2026-12-11T09:23:54Z
- **提交信息**: [Fix] disaggregation: Give each decode request its own prefill parallel-info retry budget (#56462)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: yeqcharlotte <yeqcharlotte@users.noreply.github.com>

### [bac0acf](https://github.com/sgl-project/sglang/commit/bac0acfceb3db228724060a223dd98cd5724ed36)

- **作者**: metamergebot
- **时间**: 2026-12-11T09:23:47Z
- **提交信息**: [Fix] observability: Time a PD decode server's non-streaming requests from the first prebuilt stamp (#56461)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Kilenaitor <Kilenaitor@users.noreply.github.com>
Co-authored-by: bingxche <bingxche@users.noreply.github.com>

### [4308390](https://github.com/sgl-project/sglang/commit/4308390ea04a63b00b8204193ddda824918d32aa)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-11T09:22:44Z
- **提交信息**: [Fix] quantization: Skip a fused layer when the ignore list names it directly (#57205)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [dfa21bf](https://github.com/sgl-project/sglang/commit/dfa21bf9347e2145be33aaa8fa416a716cceeb57)

- **作者**: Bingxu Chen
- **时间**: 2026-12-11T09:21:20Z
- **提交信息**: [Test] [AMD] lingbot-vla: Expect the CI step override in the LingBot-VLA-2.0 test (#55822)

Co-authored-by: bingxche <195740905+bingxche@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [dc39203](https://github.com/sgl-project/sglang/commit/dc392032c2813fa5141842e34a98eb73f4836165)

- **作者**: Chengze Fan
- **时间**: 2026-12-11T09:04:19Z
- **提交信息**: [Fix] [AMD] dflash: Skip the SWA draft verify path for MLA drafts (#57247)

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [2cf2073](https://github.com/sgl-project/sglang/commit/2cf20737abd2756e2ba49bf7bd82818b289147f6)

- **作者**: 王金旭
- **时间**: 2026-12-11T08:45:56Z
- **提交信息**: [Fix] ci: Set is_single_token_read=False in test_truncated_cross_encoder_pair_keeps_one_type_id_per_token (#57178)

### [1b5c6ad](https://github.com/sgl-project/sglang/commit/1b5c6ad0321091496d434f84ce5f4272e728ee2d)

- **作者**: Haizhu Zhou
- **时间**: 2026-12-11T08:25:44Z
- **提交信息**: [Feat] simulator: Model output lengths and speculative decoding (#56953)

Co-authored-by: wanghao <iiiswanghao@gmail.com>
Co-authored-by: Zhangheng <hzh0425@apache.org>

### [71bb569](https://github.com/sgl-project/sglang/commit/71bb569289aa11f6d11d3fb8e94a974f2aa8e600)

- **作者**: Bishwo Adhikari
- **时间**: 2026-12-11T07:56:04Z
- **提交信息**: [Perf] MiniMax-M3: Run the vision patch embedding through Conv3dLayer (#54357)

Signed-off-by: Bishwo Adhikari <bishwo.adhikari@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [24102da](https://github.com/sgl-project/sglang/commit/24102da579204872a72e3368795858fab622ee02)

- **作者**: lizhenyun01
- **时间**: 2026-12-11T07:55:51Z
- **提交信息**: [Feat] ernie55: Add NVIDIA megakernel low-latency decode binding (#56208)

Co-authored-by: Oasis-Git <ayw.sirius19@gmail.com>

### [1658bf8](https://github.com/sgl-project/sglang/commit/1658bf8ec618dd073c9abb52fbce662ea198e235)

- **作者**: Kevin Mi
- **时间**: 2026-12-11T07:51:30Z
- **提交信息**: [Perf] [AMD] moe: Sort Kimi-K3 A8W4 routes with an in-tree counting sort on gfx950 (#56551)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e6193c4](https://github.com/sgl-project/sglang/commit/e6193c407623ae083f33a7ddc6269745d77be4f3)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-11T07:48:14Z
- **提交信息**: [Fix] nemotron-decision: Allow the full 128K input budget (#56046)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [11e9806](https://github.com/sgl-project/sglang/commit/11e980600071e8209cf76baa6ba6aa95848de2a9)

- **作者**: Haizhu Zhou
- **时间**: 2026-12-11T07:36:35Z
- **提交信息**: [Refactor] simulator: Replace Rust router bindings with Python placement policies (#57198)

Co-authored-by: Zhangheng <hzh0425@apache.org>

### [07404db](https://github.com/sgl-project/sglang/commit/07404dbaa106b20288fb756374d0d48a723bc73d)

- **作者**: Michael
- **时间**: 2026-12-11T07:35:32Z
- **提交信息**: [CI] [AMD] agentx: Translate options removed in SGLang 1.0 from InferenceX recipes (#56812)

### [2328825](https://github.com/sgl-project/sglang/commit/23288252ab850724d1e71d5379763367a474ece4)

- **作者**: Michael
- **时间**: 2026-12-11T07:34:45Z
- **提交信息**: [CI] [AMD] agentx: Sync nightly recipes with InferenceX main (#57025)

### [17f7565](https://github.com/sgl-project/sglang/commit/17f75650225b8be206dac66ca6f628fb5ba25f7a)

- **作者**: Mick
- **时间**: 2026-12-11T07:05:34Z
- **提交信息**: [Perf] diffusion: fix bugs from upgrading torch to 2.15 (#57128)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [a26963f](https://github.com/sgl-project/sglang/commit/a26963f96ab33a0d33b66566ed1a86f1c3feb2d0)

- **作者**: Parachute
- **时间**: 2026-12-11T07:03:54Z
- **提交信息**: [Feat] moe: Add Mooncake Elastic EP scale-up support (#47859)

Co-authored-by: root <root@JP16ghoopbw.local>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [dd2cf55](https://github.com/sgl-project/sglang/commit/dd2cf551dcca578e679d020e8191eec4312ec0cc)

- **作者**: qiaonan02
- **时间**: 2026-12-11T07:00:23Z
- **提交信息**: [Perf] [NVIDIA] kda: Use 8-row value tiles for the FP32-state packed decode on SM90 and SM10x (#49082)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [250bdd0](https://github.com/sgl-project/sglang/commit/250bdd0fd15118011a8896cf8be9a88353d83c99)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-11T06:58:44Z
- **提交信息**: [Fix] parser: Keep DeepSeek output when a length finish splits UTF-8 (#54981)

Co-authored-by: Qiaolin-Yu <liin1211@outlook.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [aaeeb3b](https://github.com/sgl-project/sglang/commit/aaeeb3bf65a4e69aca6a6b45fa3c0f6c539dc30e)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-11T06:57:47Z
- **提交信息**: [Fix] function_call: Flush Gemma 4 text held for a partial tool marker (#55284)

Co-authored-by: apex-mochen <265981728+apex-mochen@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ad02f07](https://github.com/sgl-project/sglang/commit/ad02f072bf5a71245ba256a2ae78706c3f960bcd)

- **作者**: Weiliang Liu
- **时间**: 2026-12-11T06:57:16Z
- **提交信息**: [Perf] cuda_graph: Pre-capture MetadataGlueGraph and pre-upload full CUDA graphs at init (#56316)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f0ef2f7](https://github.com/sgl-project/sglang/commit/f0ef2f7b0f6f746862f0d2b3e47588756ddd2f5b)

- **作者**: Serge Panev
- **时间**: 2026-12-11T06:55:48Z
- **提交信息**: [Fix] [NVIDIA] modelopt: Release replaced MoE blocks after NVFP4 intermediate padding (#56783)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [877d063](https://github.com/sgl-project/sglang/commit/877d06316efd9f719a9e22fa0a893f17ef087838)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-11T06:54:00Z
- **提交信息**: [Fix] model-loader: Load inline-only ModelOpt mixed-precision configs (#56041)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>

### [36691e6](https://github.com/sgl-project/sglang/commit/36691e6afd391c96a45ee49be8815ffaedc9edf0)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-11T06:53:18Z
- **提交信息**: [Fix] attention: Guard FA3 scheduler metadata for bidirectional decode (#56399)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [466bf12](https://github.com/sgl-project/sglang/commit/466bf12fc47a2beed6a48bb5bd4921beaca62901)

- **作者**: Shri Rajamanikandan Vasudevan
- **时间**: 2026-12-11T06:35:42Z
- **提交信息**: [Fix] scoring: Correct GDN delimiter state and empty MIS readouts (#46754)

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>

### [bb4fa76](https://github.com/sgl-project/sglang/commit/bb4fa764261f5c330047b65512ed17311f886c08)

- **作者**: Franklin
- **时间**: 2026-12-11T06:35:34Z
- **提交信息**: [Fix] bench: Sample setwise score inputs from the tokenizer vocabulary (#56190)

### [f0f54b1](https://github.com/sgl-project/sglang/commit/f0f54b18707daed74cd900503a0fdee1d46bbb53)

- **作者**: syang-genai
- **时间**: 2026-12-11T06:35:24Z
- **提交信息**: [Feat] [SM80] deepseek_v4: Decode e4m3 bytes in the KV dequant and Engram gather (#54581)

Co-authored-by: xwzheng1020 <xwzheng@ustc.edu.cn>

### [d4841bc](https://github.com/sgl-project/sglang/commit/d4841bce5a094380bf84137e04710b02fb16bb1f)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-11T06:16:02Z
- **提交信息**: [Fix] kda: Give the fused verify backend test's forward metadata verify_scratch_rows (#57072)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [880073f](https://github.com/sgl-project/sglang/commit/880073fee81a52b6349af47a525e297aa417f564)

- **作者**: Mick
- **时间**: 2026-12-11T05:21:19Z
- **提交信息**: [Refactor] diffusion: Build Qwen-VL vision attention on SRT VisionAttention (#55564)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0eb2d0e](https://github.com/sgl-project/sglang/commit/0eb2d0ec7959ed5acda3df2bed89e0d53777b7ac)

- **作者**: Zhangheng
- **时间**: 2026-12-11T05:13:13Z
- **提交信息**: [Fix] simulator: Sync policy binding lockfile with router dependencies (#57188)

### [cf9ca4a](https://github.com/sgl-project/sglang/commit/cf9ca4a8ac0a179aa029004cbdf7c46700c8ff2c)

- **作者**: Khoa Pham
- **时间**: 2026-12-11T04:16:00Z
- **提交信息**: [Refactor] DWDP: Rename KDA DWDP to dense DWDP (rename only, no behavior change) (#57134)

### [1deec4c](https://github.com/sgl-project/sglang/commit/1deec4cda8df5641824176c13c767165753bc65d)

- **作者**: EdwardXuy
- **时间**: 2026-12-11T04:10:34Z
- **提交信息**: [Test] [NPU] deepseek_v4_flash: Restore breakable prefill graph for the W8A8 16P accuracy case (#56969)

### [721fa4c](https://github.com/sgl-project/sglang/commit/721fa4c200614b26d49c67fa08d9a77fba83abbb)

- **作者**: Simon Yu
- **时间**: 2026-12-11T03:40:35Z
- **提交信息**: [Perf] [NVIDIA] inkling2: Add SM90 grouped prefill and compact decode MoE kernels (#55606)

Signed-off-by: simonucl <simonucl@users.noreply.github.com>
Co-authored-by: simonucl <simonucl@users.noreply.github.com>
Co-authored-by: Zhuofeng-Li <89558990+Zhuofeng-Li@users.noreply.github.com>

### [12e875b](https://github.com/sgl-project/sglang/commit/12e875b746648ee32e1ef12cd227f2e85faa7403)

- **作者**: Simon Yu
- **时间**: 2026-12-11T03:40:31Z
- **提交信息**: [Perf] [NVIDIA] moe: Skip inactive EP routes in SM90 MXFP4 Marlin MoE (#55607)

Signed-off-by: simonucl <simonucl@users.noreply.github.com>
Co-authored-by: simonucl <simonucl@users.noreply.github.com>
Co-authored-by: Zhuofeng-Li <89558990+Zhuofeng-Li@users.noreply.github.com>

### [cc2d855](https://github.com/sgl-project/sglang/commit/cc2d8559db1fe7c50171ae22c96a3e565c8e4c28)

- **作者**: Ruiyan Ma
- **时间**: 2026-12-11T03:30:35Z
- **提交信息**: [Feat] simulator: Support pipeline parallelism (#56740)

### [9f2ac72](https://github.com/sgl-project/sglang/commit/9f2ac72f7e3372d6c62bfde534f7d1f191c344a9)

- **作者**: Michael
- **时间**: 2026-12-11T03:08:04Z
- **提交信息**: [CI] [AMD] qwen3.5: Expect BF16 GDN in_proj packing for qwen4_exp on ROCm (#56813)

### [1b7f2e2](https://github.com/sgl-project/sglang/commit/1b7f2e250e6d2e5e5fe8f5210349fafcdd393556)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-11T03:07:06Z
- **提交信息**: [Perf] kimi-k3: Enable fused all-reduce by default on SM107 (#55534)

### [b98ec87](https://github.com/sgl-project/sglang/commit/b98ec870b89dd31432df16f414afca6d7dccf255)

- **作者**: QwenApp
- **时间**: 2026-12-11T02:48:25Z
- **提交信息**: [Feat] model-loader: Add model-aware checkpoint shard selection for Qwen MTP (#44702)

Co-authored-by: 浩韵 <zuohaiyu.zhy@alibaba-inc.com>

### [f0a5e10](https://github.com/sgl-project/sglang/commit/f0a5e1096563b4653f9ff6979b577dace11ceb58)

- **作者**: Zhangheng
- **时间**: 2026-12-11T02:42:16Z
- **提交信息**: [Refactor] mem_cache: remove defensive getattr on state-slot admission paths (#56194)

### [e8b3825](https://github.com/sgl-project/sglang/commit/e8b3825a2533e41692aae6b9b78139635553b40d)

- **作者**: Mick
- **时间**: 2026-12-11T02:39:20Z
- **提交信息**: [Doc] diffusion: Clarify multi-quality CUDA graph warmup (#57126)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [c7d1815](https://github.com/sgl-project/sglang/commit/c7d1815611822572dce7c1821caec7fa0be19c85)

- **作者**: Mick
- **时间**: 2026-12-11T02:38:48Z
- **提交信息**: [CI] diffusion: Test the Rust gate against the current CUDA installer (#57130)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [9fa8c2b](https://github.com/sgl-project/sglang/commit/9fa8c2b64d9ff9742bc8b9eb82b070f80a6eff8a)

- **作者**: Yuhao Yang
- **时间**: 2026-12-11T02:16:50Z
- **提交信息**: [Fix] test: import SimpleNamespace in test_embed_overrides.py (#57151)

### [c54f69e](https://github.com/sgl-project/sglang/commit/c54f69e493e8c9bc74597ab9b69e554cb658824f)

- **作者**: ZhengXR-L
- **时间**: 2026-12-11T01:57:10Z
- **提交信息**: [Fix] [NPU] hicache: Preserve MLA draft indexes across L2 offload and reload (#55213)

### [a6e5cbc](https://github.com/sgl-project/sglang/commit/a6e5cbc5c6e25d284765563b8f3554e2d975bee8)

- **作者**: YAMY
- **时间**: 2026-12-11T01:50:38Z
- **提交信息**: [Perf] disagg: Admit Mamba state to the PP prefill early send (#56651)

Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <pohanh@nvidia.com>

### [fb33f03](https://github.com/sgl-project/sglang/commit/fb33f033d9c6d8c68ea223b2723713930d395afa)

- **作者**: ashwini rathi
- **时间**: 2026-12-11T01:49:25Z
- **提交信息**: [Fix] ci: mamba1 TypeError and muse test __main__ entry breaking CI (#56933)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [a9e7316](https://github.com/sgl-project/sglang/commit/a9e7316701f4735183fb564b86730acb33095541)

- **作者**: MingxuZh
- **时间**: 2026-12-11T01:35:58Z
- **提交信息**: [CI] [Intel] xeon: Add quantized serving benchmark, per-machine trend and host telemetry to nightly (#55963)

Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com>

### [cdc46a7](https://github.com/sgl-project/sglang/commit/cdc46a73664bf6c65da22410f6c4164c7fac5a95)

- **作者**: Wuhen Duan
- **时间**: 2026-12-11T01:30:15Z
- **提交信息**: [Feat] [NPU] DSpark: GLM-5.2 support DSpark compact mode (#49547)

### [6dd46bf](https://github.com/sgl-project/sglang/commit/6dd46bfcd799c1821642eabc6fa486484bef92a2)

- **作者**: YAMY
- **时间**: 2026-12-11T01:27:57Z
- **提交信息**: [Fix] disagg: Pair each PP prefill stage of an SWA hybrid with its own layers on decode (#56706)

Co-authored-by: Claude <noreply@anthropic.com>

### [4b2732d](https://github.com/sgl-project/sglang/commit/4b2732d02ee0863670b135e6118eb0aa34089bb1)

- **作者**: MingxuZh
- **时间**: 2026-12-11T01:22:17Z
- **提交信息**: [CI] [Intel] xeon: Run PR Test (Xeon) on pull_request_target with the commit-bound gate and isolate PR jobs from host credentials and caches (#55923)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [4f9c541](https://github.com/sgl-project/sglang/commit/4f9c541de5651b9e20fcf6068c0bb8fbb55206e8)

- **作者**: Richard Gong
- **时间**: 2026-12-11T01:18:20Z
- **提交信息**: [Feat] observability: Count realtime speculative verify calls (#55482)

Co-authored-by: Devin AI <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6c0dea4](https://github.com/sgl-project/sglang/commit/6c0dea45db4d9c5f21bdbab587533c6778ac770b)

- **作者**: Vineel Bhat
- **时间**: 2026-12-11T01:14:13Z
- **提交信息**: [Fix] spec: Keep a DSA target's page size under a trtllm_mha draft (#45115)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2c2b93c](https://github.com/sgl-project/sglang/commit/2c2b93c7595317f9f24741aa958f080c9d3f7b3c)

- **作者**: Thomas
- **时间**: 2026-12-11T01:04:57Z
- **提交信息**: [Perf] MiniMax-H3: overlap SubBlock attention with Ulysses communication (#50120)

### [1af5a28](https://github.com/sgl-project/sglang/commit/1af5a28fe1862b47cb455043784c2c4242543dad)

- **作者**: Bingxu Chen
- **时间**: 2026-12-11T01:04:49Z
- **提交信息**: [Test] [AMD] multimodal-gen: Patch the real DiffGenerator in ComfyUI tests so the CLI prompt tests stay isolated (#56200)

Co-authored-by: bingxche <195740905+bingxche@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [867d892](https://github.com/sgl-project/sglang/commit/867d892a8d64e90ac62c271e00aa8056e7235093)

- **作者**: Noridom1
- **时间**: 2026-12-11T01:04:41Z
- **提交信息**: [Fix] [NVIDIA] mem_cache: Keep the fp8 KV cache for DFLASH fa4 drafts on SM90 (#52082)

Signed-off-by: Noridom1 <phucnlt2@greennode.ai>
Signed-off-by: Noridom1 <Noridom1@users.noreply.github.com>
Co-authored-by: Noridom1 <Noridom1@users.noreply.github.com>

### [6ce45ee](https://github.com/sgl-project/sglang/commit/6ce45ee30a3c7aca77f780e4a21de5150a1aee06)

- **作者**: Cao-Xing-Yu
- **时间**: 2026-12-11T01:04:32Z
- **提交信息**: [Fix] moe: Tune fused MoE up configs against the down config the server pairs them with (#50734)

Co-authored-by: caoxingyu-cmi <caoxingyu@cmi.chinamobile.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5248fed](https://github.com/sgl-project/sglang/commit/5248fedea1f1c1b6172191badf84f6d1cce9d105)

- **作者**: Michael
- **时间**: 2026-12-11T01:04:23Z
- **提交信息**: [Fix] tokenizer: Truncate token_type_ids with input_ids on auto-truncation (#54026)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [d4fd86d](https://github.com/sgl-project/sglang/commit/d4fd86de417ca0f4a6dd2c8fab0bdd9b8d23b358)

- **作者**: Carsten
- **时间**: 2026-12-11T01:04:14Z
- **提交信息**: [Fix] score: Validate label_token_ids against model token_id_vocab_size (#53118)

Co-authored-by: Gemini 4 Neno <noreply@google.com>
Co-authored-by: GPT 6.2 Astra <noreply@openai.com>

### [a7f1d9d](https://github.com/sgl-project/sglang/commit/a7f1d9dd68924b83c3691f4d27ba5e1015e43a5a)

- **作者**: swh
- **时间**: 2026-12-11T01:04:06Z
- **提交信息**: [Refactor] multimodal_gen: Move MOSS-Image, Z-Image, Cosmos3 and FLUX.3 onto the shared request-size alignment (#51352)

### [49ae377](https://github.com/sgl-project/sglang/commit/49ae3778bd80b305ca89f7d590f35b165e2201bd)

- **作者**: Mick
- **时间**: 2026-12-11T00:42:18Z
- **提交信息**: [Doc] cookbook: install Ideogram from upstream main (#57131)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1d29967](https://github.com/sgl-project/sglang/commit/1d29967a4188c5a3f40086cb44c62661b450c917)

- **作者**: Bingxu Chen
- **时间**: 2026-12-11T00:38:24Z
- **提交信息**: [CI] [AMD] nightly-benchmark: Add DeepSeek-V4-Pro to the fixed-length bench on MI35x (#55634)

Co-authored-by: Michael <13900043+michaelzhang-ai@users.noreply.github.com>

### [15896ea](https://github.com/sgl-project/sglang/commit/15896eae761c0d64fa3ea4d262f4bd929ffcd78d)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-11T00:37:43Z
- **提交信息**: [Refactor] scheduler: Hold the overlap loops' launched steps in InflightSteps (#55139)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1316
- **最后更新**: 2026-12-11T06:10:07Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 2
- **主要提交者**: cflin27, DefTruth

## AI分析总结

## 1. 主要更新类型

- 以 **Bug 修复** 为主（缓存生命周期、Offload 权重驻留），辅以 **功能新增**（Ascend 单卡 Ray workers、MindIE-SD W8A8 量化观测）与 **文档更新**（Qwen-Image 2.1 单卡 Ascend 教程）。
- 无大规模重构，属于围绕核心能力的健壮性加固与硬件生态扩展。

## 2. 关键变更点及与项目方向的关系

- **缓存生命周期实例安全化**：此前 `__call__`、`_is_cached`、`_original_call` 等包装逻辑部分挂在 pipeline 类上，导致同类实例互相干扰、释放路径不完整。现改为由安装 wrapper 的实例自行持有，释放时仅解链自身（链、`__wrapped__`、类槽位），类标志在无剩余 wrapper 时才清除；重复 enable 变为 no-op，`enable_cache` 返回 transformer 本身，`disable_cache` 能覆盖嵌套栈和非规范属性名。这直接强化 README 中 **Cache** 这一核心卖点的正确性。
- **数值边界防护**：静态 mask 不再复用从未存储的 Bn 值、超界回退动态判定，校准器配置与 `cache_type` 枚举规范化——保障 **Quantization/校准** 路径的稳定性。
- **Ascend 适配**：ComfyUI 支持单 NPU Ascend Ray workers，并配套 Qwen-Image 2.1 单卡文档，扩展国产硬件部署面；量化侧新增 MindIE-SD W8A8 层观测，补齐 W8A8 量化可观测性。
- **Offload 修复**：TP adaln_online 权重回迁主机并解绑预计算计划，对应 README 的 **CPU Offload** 与 **Parallelism** 组合场景。

## 3. 对项目的影响和潜在意义

- 消除了多实例/多 transformer 共用 pipeline 时的隐性串扰与资源泄漏，使缓存开关、刷新、释放成为可预期的操作，降低生产环境的长时运行风险。
- Ascend + ComfyUI + Qwen-Image 2.1 的组合形成可复现的国产单卡部署路径，扩大用户群；W8A8 观测则为后续量化调优提供数据基础。

## 4. 值得关注的技术点

- wrapper 链的"按实例解链 + 类槽位引用计数"设计，是 Python 动态 monkey-patch 管理的典型范式。
- `refresh_context` 失败回滚保留旧上下文、不残留过期 current context，体现事务式更新思路。
- `steps_computation_mask` 的"存储值标志 + 越界回退动态判定"避免了不可逆的错误缓存。
- 预计算计划与权重的 detach 是 offload 与并行计划生命周期解耦的关键。

## 5. 对项目整体发展的影响

这批提交表明 cache-dit 正从"功能可用"走向"生产可信赖"：核心 Cache/Offload/Quantization 三条主线同时获得健壮性补强，而 Ascend 生态投入则呼应了国产算力适配的长期方向。文档与功能同步推进（单卡 Qwen-Image 示例、可选权重误差指标说明）也降低了新用户上手门槛，有助于在 DiT 推理引擎竞争中巩固其 PyTorch 原生、多硬件覆盖的差异化定位。

## 详细提交记录

### [d4912ca](https://github.com/vipshop/cache-dit/commit/d4912cab309d5ee8ed1cd5cab3fb3caa31ca0f57)

- **作者**: DefTruth
- **时间**: 2026-12-11T11:27:50Z
- **提交信息**: fix(caching): make the cache lifecycle and calibrator configs robust (#1508)

* fix(caching): make the enable/disable/refresh lifecycle instance-safe

The cache wiring lives partly on the pipeline class (`__call__`, `_is_cached`,
`_original_call`) and partly on the instances, which made instances of one
pipeline class interfere with each other and left several release paths
half-done.

- Per-call wrappers are owned by the instance that installed them: a sibling
  or a released pipeline passes straight through, a release only unlinks its
  own wrapper (from the chain, from `__wrapped__` and from the class slot, so
  the released pipeline can be collected), and the class flags go once no
  wrapper of the class is left. The deferred auto wrapper is recognised by
  the same logic.
- Enabling again on a pipeline that is already cached is a no-op; after a
  transformer release only the released transformer is wired again, with the
  configuration that actually runs (context providers included), and the
  parameters reported for a transformer keep matching the manager it runs on.
- `refresh_context` registers the replacement under the context's own name,
  keeps the old context when building the new one fails, and leaves no stale
  current context behind.
- `enable_cache(transformer)` returns the transformer instead of a one-element
  list.
- `disable_cache(pipe)` also reaches transformers the canonical attribute walk
  misses (nested stacks, non-canonical names).
- A `cache_type` read from a config file is normalized to the `CacheType`
  enum, and unsupported values are reported with the raw input.

* fix(caching): guard static-mask, similarity and calibrator numeric edges

- A static `steps_computation_mask` no longer reuses a Bn value that was never
  stored (a mask starting with 0, or the first step after the buffers were
  cleared), and a step past the end of the mask falls back to the dynamic
  judgement instead of being cached forever. The stored-value flag is kept per
  CFG branch.
- `similarity` compares shape and device before the "always similar" bypass,
  treats a zero reference as a three-state case (bit-identical zeros are
  similar and record 0.0; a zero reference with a change is not cacheable and
  records nothing), keeps zero reference tokens visible to the important-token
  selection, and non-finite diffs no longer enter the statistics. `can_cache`
  refuses to call a patched `similarity` on probes of different shape or
  device. SeaCache answers the two threshold sentinels itself.
- SVD-Cache recognises a degenerate basis when it is fitted and at the only
  `1 / sigma` overflow point; a degenerate basis reuses the anchor exactly,
  including when it turns degenerate mid-inference.
- DMD validates its parameters at construction, raises on an OOM inside the
  fit, reports a failed fit or a non-finite forecast once, and `enable_cache`
  rejects a partially reset `DMDCalibratorConfig` instead of silently running
  without a calibrator.
- Pattern 4 / 5 store the encoder hidden states, not their residual, when
  `calibrator_cache_type="hidden_states"`.

* fix(caching): keep re-wired blocks on the contexts the pipeline wrapper enters

Context names are derived from the identity of the block list, and every
adapter built for a pipeline (each `enable_cache(pipe)` call) carries a new
list. After `disable_cache(transformer)`, enabling the cache again through the
pipeline therefore wired the blocks under new names while the wrapper the
pipeline keeps entered the old ones: the blocks found no context and skipped
the cache on every step, with only a warning per step.

The re-wiring adapter now takes the names the wrapper enters. An adapter with
other block groups than the wrapper serves is refused with an explanation,
instead of failing deeper inside with an IndexError.

* fix(caching): wire re-enabled transformers onto the contexts a cached pipeline keeps

A `create_context` override in a downstream framework answers a call for an
already cached pipeline with the pipeline itself, so cache-dit never held the
contexts the wrapper of that pipeline enters. After `disable_cache(transformer)`,
enabling the cache again through such an override wired the blocks under the
names of the new adapter while the wrapper kept entering the contexts of the
installation: the blocks found no context and skipped the cache on every step,
with only a warning per step.

`cachify` now records what an installation entered and re-uses it when an
override answers with the pipeline: the new adapter takes the recorded names,
the context providers the release cleared are bound again, a persistent manager
gets its contexts rebuilt, and the recorded configuration stays the one in
effect, which the warning states. A re-wiring that finds no record keeps wiring
the blocks under their own adapter's names, as before. Releasing the pipeline
drops the record with the installation it belongs to.

An adapter now only takes those names when it wires the same block groups, each
on the same transformer and in the same order. Another set, or the same one in
another order, is refused with an explanation instead of being wired onto a
context that holds what was computed for other blocks.

* docs(skills): add the caching stability baseline and probe script

Keep the robustness review of `src/cache_dit/caching` (baseline 3e0e9abc, 110
Python files, 32 findings) in the `cache-dit-cache-integration` skill, together
with a reproducible probe script, so that the findings, the compatibility
boundary and the staged maintenance plan outlive a temporary directory.

The skill gains a second route next to the paper-integration one: caching
stability maintenance, i.e. how a finding is re-verified, which evidence
counts, and how the status of a finding is written back without touching the
baseline text.

A status record appended to the baseline lists, per finding, whether phase A
fixed it (R01-R04, R06-R11, R13) or it is still open, the behaviour changes the
fixes register, the limits that stay, and the evidence gathered on the final
review HEAD: red tests, mutation checks, regression, probes, the downstream
A/B and the FLUX.1-dev end-to-end run at the default size.

* fix(caching): refuse a partially reset calibrator config for every calibrator

`CalibratorConfig.reset()` leaves the enable switches as None. Handed straight to
`enable_cache`, such a fragment silently built no calibrator and ran as plain DBCache under
the calibrator's tag, or raised a TypeError in the first log line. The check at the
`enable_cache` entry only covered DMD; it now covers every CalibratorConfig and names the
config class and the unset switches.

The deprecated `enable_taylorseer` / `enable_encoder_taylorseer` keyword arguments build
the final config inside `enable_cache`; a switch that is not passed, or passed as None, now
means off instead of being left as None.

A config file that sets a calibrator switch to an explicit null is now refused at
`enable_cache` as well; it used to be treated as off silently.

* docs(skills): record the calibrator-config check and its remaining boundaries

Sync the caching stability record with d13e5c50: the partial-reset check now covers
every calibrator, the PR and issue numbers are filled in, the three boundaries that
remain around calibrator fragments are written down, and the "baseline failures" of
the tests/api sweep are corrected (they came from a missing repo root on sys.path).

### [cd395ed](https://github.com/vipshop/cache-dit/commit/cd395edbd2e89e21f791e12d867322c15d29e5fa)

- **作者**: cflin27
- **时间**: 2026-12-11T06:33:31Z
- **提交信息**: feat(comfyui): support single-NPU Ascend Ray workers (#1502)

* feat(comfyui): support single-NPU Ascend Ray workers

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs(comfyui): clarify Ascend startup and shared prerequisites

Signed-off-by: cflin27 <cflin27@gmail.com>

* fix(comfyui): preserve default device arguments

Signed-off-by: cflin27 <cflin27@gmail.com>

---------

Signed-off-by: cflin27 <cflin27@gmail.com>

### [6cc9178](https://github.com/vipshop/cache-dit/commit/6cc9178ffadaf175922bca2d8b71ba61333e78cb)

- **作者**: cflin27
- **时间**: 2026-12-11T06:33:14Z
- **提交信息**: feat(quantization): observe MindIE-SD W8A8 layers (#1503)

* feat(quantization): observe MindIE-SD W8A8 layers

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs(quantization): clarify optional weight error metric

Signed-off-by: cflin27 <cflin27@gmail.com>

* fix(quantization): observe keyword Linear inputs

Signed-off-by: cflin27 <cflin27@gmail.com>

---------

Signed-off-by: cflin27 <cflin27@gmail.com>

### [b05a276](https://github.com/vipshop/cache-dit/commit/b05a276d30d8b94f3dbc36c1fb72036bfb0d6023)

- **作者**: cflin27
- **时间**: 2026-12-11T04:12:29Z
- **提交信息**: docs: show Qwen-Image 2.1 on one Ascend NPU (#1504)

* docs: show Qwen-Image 2.1 on one Ascend NPU

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs(ascend): make Qwen-Image 2.1 examples self-contained

Signed-off-by: cflin27 <cflin27@gmail.com>

* docs(ascend): distinguish KV-on and KV-off editing

Signed-off-by: cflin27 <cflin27@gmail.com>

---------

Signed-off-by: cflin27 <cflin27@gmail.com>

### [3e0e9ab](https://github.com/vipshop/cache-dit/commit/3e0e9abcc8b5adfed4efc643b005682c96975070)

- **作者**: DefTruth
- **时间**: 2026-12-11T01:46:29Z
- **提交信息**: fix(offload): park TP adaln_online weights on host and detach precomputed plans (#1500)

fix(offload): park TP adaln_online weights on host and detach precomputed plans

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98693
- **最后更新**: 2026-12-12T11:56:28Z

## 提交统计

- **昨日提交总数**: 63
- **提交者数量**: 45
- **主要提交者**: Martin Hickey, liuzhenwei, Rakul-Chauhan

## AI分析总结

# vLLM 昨日提交分析总结（共 63 条）

## 1. 主要更新类型分布
- **Bug 修复**（约 20 条）：占比最高，涵盖前端、多模态、内核、CI 等领域。
- **Rust 前端开发**（约 7 条）：集中式小步迭代，持续对齐 Python 行为。
- **ROCm/AMD 支持**（约 8 条）：模型、性能、CI 三位一体。
- **性能优化**（约 9 条）：投机解码、内核融合、异步预取、Ergo 解码注意力等。
- **功能新增**（约 11 条）：新模型、新量化方案（W8A16_FP8）、KV 传输能力扩展。
- **重构/文档/治理**（约 8 条）：包括 UVA 张量视图平台化等架构演进。

## 2. 关键变更点与项目方向的关系
- **Rust 前端与 Python 逐特性等价攻坚**：echo-only 输出、function role 消息、推理终止时机、日志记录等多处修复，表明 Rust 前端正处于功能对齐的关键阶段，是 vLLM 服务多样化部署战略的核心。
- **KV 传输/卸载走向生产可靠**：Mamba 状态校验和、轮询策略、NIXL 句柄释放、请求级容量准入等修复，说明分布式 KV 生态从"能跑"转向"稳定"。
- **投机解码持续深化**：draft budget 崩溃修复、MRV2 数组复用、QK-norm/RoPE/KV 写入融合，继续挖掘吞吐潜力。
- **多硬件生态扩张**：ROCm 新增 Inkling 2 mini 模型、AWQ 路由统一、TopK 调优；XPU 支持可扩展 KV 缓存与 MTP 修复；CPU 修复 GDN prefill 崩溃，兑现"多硬件一等公民"目标。
- **量化与性能定制化**：ModelOpt W8A16_FP8 混合精度方案（FP8 权重 + 16 位激活）响应"cheap serving"目标；Ergo 专用全局解码注意力与 MXFP8 共享专家融合等模型级细粒度优化持续投入。
- **架构平台化重构**：加速器 UVA 张量视图从硬编码改造为可插拔接口，降低新平台适配成本，为 AMD、TPU 等更多硬件铺路。
- **Ergo/MegaMoE 系列适配**：工具调用流式解析、解码特化等，体现新兴模型族的系统性支持。

## 3. 值得关注的技术点
- **合作 TopK 的 TMA/mbarrier 同步修复**与 **SM100 8-CTA 集群调优**：触及 GPU 底层同步正确性与性能权衡。
- **VLLM_BATCH_INVARIANT 下的 XPU layer_norm 批不变性**：批不变性是可复现推理的硬指标，跨硬件推进意义重大。
- **LLM(chat_template=...) 弃用**：API 治理信号，提示下游尽快迁移至 ChatTemplateConfig。
- **W8A16 非对称位宽设计**：需平衡精度损失与计算效率，值得观察真实负载表现。
- **解码阶段专项优化**：注意力优化通常聚焦 prefill，此批提交深入 decode 瓶颈，标志优化进入深水区。
- **多条提交出现 vllm-agent 共同署名**：反映 AI 辅助开发在该项目中的常态化。

## 4. 对项目发展的整体影响
这批提交体现 vLLM 正处于**多前端收敛、多硬件并行、KV 生态工业化**三线并进的成熟演进阶段。Rust 前端密集对齐为长期架构迁移铺路；ROCm/XPU/CPU 持续投入兑现跨平台承诺；量化方案扩展与注意力内核优化在"fast"与"cheap"两个维度同步压榨性能；架构重构则为未来硬件生态扩展奠定基础。大量 Bug 修复与 CI 治理（ROCm 按路径触发、e2e 双前端测试）表明项目在高速迭代中注重质量基线。总体而言，这些变更巩固了 vLLM 作为主流 LLM 服务引擎的性能、可移植性与生产就绪度，与其"让所有人轻松、快速、低成本地进行 LLM 服务"的核心使命高度一致，有助于保持其在 LLM 推理服务领域的领先地位并吸引更多生态参与者。

## 详细提交记录

### [0b77a0f](https://github.com/vllm-project/vllm/commit/0b77a0f7d29c480a652614d4b7ff7ec60ba7d3b7)

- **作者**: Rishabh Agarwal
- **时间**: 2026-12-11T23:54:42Z
- **提交信息**: [ROCm][Model] Inkling 2 mini (#70848)

Signed-off-by: GodRishUniverse <risagarw@amd.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Signed-off-by: Indira Vats <Indira.Vats@amd.com>
Co-authored-by: Andy Salerno <andysalerno@gmail.com>
Co-authored-by: Andy Salerno <ansalern@microsoft.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Indira Vats <Indira.Vats@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>
Copilot-Session: 3da28a4d-54de-461f-a82c-b641e35a6684

### [4739e0e](https://github.com/vllm-project/vllm/commit/4739e0e6fce1f19d6c5800906f421b5dfd65537a)

- **作者**: Yifei Wang
- **时间**: 2026-12-11T23:45:24Z
- **提交信息**: [Refactor][KV Connector][Mooncake] Unify RankLocalStoreLayout and LayerRangeStoreLayout (#71722)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Signed-off-by: Yifei Wang <yifeiw203@gmail.com>
Signed-off-by: simondanielsson <simon.danielsson99@hotmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: simondanielsson <simon.danielsson99@hotmail.com>

### [e0206c5](https://github.com/vllm-project/vllm/commit/e0206c5e0c9eca4941843dc371748134ee98d250)

- **作者**: Aman Chopra
- **时间**: 2026-12-11T23:35:30Z
- **提交信息**: [Frontend] Route structured-decisions (systemone) API through SageMaker /invocations (#71350)

Signed-off-by: Aman Chopra <amanichopra@gmail.com>
Co-authored-by: Aman Chopra <amanichopra@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fde35c4](https://github.com/vllm-project/vllm/commit/fde35c4632bbf8695f9cd8f784ad97155ff75bae)

- **作者**: dmerc31
- **时间**: 2026-12-11T21:23:36Z
- **提交信息**: [Bugfix][Frontend] Fix echo for text-only prompts on encoder-decoder … (#71408)

Signed-off-by: dmercier <dmercier@nvidia.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cf60410](https://github.com/vllm-project/vllm/commit/cf60410fc0705780658d0d7f04299d1d25cb450c)

- **作者**: Hongyang Li
- **时间**: 2026-12-11T21:22:32Z
- **提交信息**: [KV Transfer] Add Mamba state support to KV checksums (#72933)

Signed-off-by: Hongyang Li <hylipeace@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: David Cheung <d7cheung@gmail.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b386d51](https://github.com/vllm-project/vllm/commit/b386d515296d3466ee6b5ce6d12f5474c26fdaa1)

- **作者**: Stephan Toivonen
- **时间**: 2026-12-11T21:04:32Z
- **提交信息**: [CI][ROCm] Spawn engine processes in the AMD V1 Attention steps (#73737)

Signed-off-by: Stephan Toivonen <Stephan.Toivonen@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9efef1f](https://github.com/vllm-project/vllm/commit/9efef1f49c9416721e9ab85f90746560bc8ed603)

- **作者**: Jhao-Ting Chen
- **时间**: 2026-12-11T21:00:18Z
- **提交信息**: [Build] Bump vllm-flash-attn to cb32b881 (flash-attention#228, flash-attention#219) (#72532)

Signed-off-by: Jhao-Ting Chen <jhaotingc@nvidia.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Yongye Zhu <zyy1102000@gmail.com>

### [46d586a](https://github.com/vllm-project/vllm/commit/46d586a3fd4a1cfbde1e340c85cb19b230c2d7de)

- **作者**: Nick Hill
- **时间**: 2026-12-11T19:37:14Z
- **提交信息**: [Bugfix][Spec Decode] Fix refill_draft_budget crash on array batch budgets (#73722)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d97ac49](https://github.com/vllm-project/vllm/commit/d97ac49964eb6c8bef2a10a208d51ea00cf16893)

- **作者**: Ritankar Mondal
- **时间**: 2026-12-11T19:34:07Z
- **提交信息**: [Bugfix][Frontend] Honor Cohere v2 thinking.token_budget (#72911)

Signed-off-by: Ritankar Mondal <ritankarmondal123@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [57b3937](https://github.com/vllm-project/vllm/commit/57b3937344f18c045d7d1fdefc9eeb91950fc631)

- **作者**: stefankoncarevic
- **时间**: 2026-12-11T18:51:02Z
- **提交信息**: [CI][ROCm] Allow 1.25% PPL tolerance for Qwen2.5-VL-3B with AITER RMSNorm (#73689)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [a86a7c0](https://github.com/vllm-project/vllm/commit/a86a7c0716178aa9478ec6b34af76348a44bbb41)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-11T18:42:51Z
- **提交信息**: [Bugfix][Parser] Stream Ergo tool-call arguments as generated (#72841)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [962c5de](https://github.com/vllm-project/vllm/commit/962c5de1081ab97b019db1f07b8ad1a934f559f6)

- **作者**: Stephan Toivonen
- **时间**: 2026-12-11T18:05:20Z
- **提交信息**: [Bugfix][CI] Pass shared_spec to ErgoMegaMoEExperts in the MegaMoE ReLU² test (#73682)

Signed-off-by: Stephan Toivonen <Stephan.Toivonen@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [566b244](https://github.com/vllm-project/vllm/commit/566b244ac548b61d2f5f26e7867554156fc1873c)

- **作者**: Martin Hickey
- **时间**: 2026-12-11T17:24:06Z
- **提交信息**: [Rust Frontend] Test Chat, Responses, Messages and cancellation over GrpcLlm (#72488)

Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Dylan Chen <dylan@inferact.ai>

### [1bafc73](https://github.com/vllm-project/vllm/commit/1bafc737293f1bc52ae1240cf8eb6cc93c986138)

- **作者**: Matthias Gehre
- **时间**: 2026-12-11T16:42:37Z
- **提交信息**: [ROCm] Route AWQ linear through choose_mp_linear_kernel (#55098)

Signed-off-by: Matthias Gehre <matthias.gehre@amd.com>

### [d37875e](https://github.com/vllm-project/vllm/commit/d37875e23614729a7059089bb6c7f48245ef25fc)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-11T16:29:06Z
- **提交信息**: [Bugfix][MM] Match HF image tiling for Eagle2.5-VL and Llama-Nemotron-Nano-VL (#73407)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [c9f30c6](https://github.com/vllm-project/vllm/commit/c9f30c6ebcc0d7313ac5d364153de3fcac7c5936)

- **作者**: meanwo
- **时间**: 2026-12-11T15:52:21Z
- **提交信息**: [Bugfix][LoRA] Fix lm_head-only LoRA warmup and enable lm_head LoRA on Qwen4Exp (#73121)

Signed-off-by: meanwo <meanwo1017@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c1ce83e](https://github.com/vllm-project/vllm/commit/c1ce83e9243c020d7a1b865d1ca4e1662046ce0b)

- **作者**: zhenwenqi2024
- **时间**: 2026-12-11T15:49:36Z
- **提交信息**: [Spec Decode][MRV2] Reuse batch arrays when sizing adaptive verification (#72602)

Signed-off-by: zhenwenqi2024 <zhenwenqi_2022@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [6f7845a](https://github.com/vllm-project/vllm/commit/6f7845a96382dea2f148166876b7a2de4cc1e91b)

- **作者**: Roberto L. Castro
- **时间**: 2026-12-11T14:55:12Z
- **提交信息**: [Perf] Tune cooperative TopK SM100/SM90: 8-CTA clusters for 9-15 rows (#70394)

Signed-off-by: LopezCastroRoberto <rocastro@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [81444e5](https://github.com/vllm-project/vllm/commit/81444e56e051fa540c533d01841c09a9f826c3c0)

- **作者**: Thien Tran
- **时间**: 2026-12-11T11:51:42Z
- **提交信息**: [Perf][Model] Ergo: specialized decode for several requests (#73069)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9facbe4](https://github.com/vllm-project/vllm/commit/9facbe4a4f29d3a49892845530d764990005abe7)

- **作者**: Andrii Skliar
- **时间**: 2026-12-11T11:24:08Z
- **提交信息**: [Model] Nemotron VL: load quantized vision tower and projector (#71870)

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [1034333](https://github.com/vllm-project/vllm/commit/10343338dab8e1d2a341582aa44121d5a51ed854)

- **作者**: simon-veitner-redhat
- **时间**: 2026-12-11T11:22:22Z
- **提交信息**: [Bugfix] Mark `skip_mm_cache` renders so the engine's multimodal cache skips them too (#73147)

Signed-off-by: Simon Veitner <sveitner@redhat.com>

### [99f51c6](https://github.com/vllm-project/vllm/commit/99f51c6364afcfd4455aacc1cccf0c29018b3133)

- **作者**: Dilber
- **时间**: 2026-12-11T11:17:41Z
- **提交信息**: [Benchmark] Share stream conformance cases between the Python and Rust bench clients (#67043)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [595f323](https://github.com/vllm-project/vllm/commit/595f3236e584f2352741aeaee0f1047c40f06675)

- **作者**: simon-veitner-redhat
- **时间**: 2026-12-11T10:55:41Z
- **提交信息**: [Bugfix][Kernel] Fix TMA and mbarrier synchronization in cooperative_topk (#73607)

Signed-off-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [61fffbc](https://github.com/vllm-project/vllm/commit/61fffbc9c81d802c8c0b61cc647f5291e6f59f5f)

- **作者**: Tomasz Zielinski
- **时间**: 2026-12-11T09:42:05Z
- **提交信息**: [Bugfix][XPU] Make layer_norm batch invariant under VLLM_BATCH_INVARIANT (#65154)

Signed-off-by: tzielinski-habana <tomasz.zielinski@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6a1ff7b](https://github.com/vllm-project/vllm/commit/6a1ff7bdb79a96aeea442168844ba62d921ce79c)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-11T09:15:23Z
- **提交信息**: [Bugfix][MM] Exclude image layout tokens from the remaining PPL tests (#73442)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>

### [2210315](https://github.com/vllm-project/vllm/commit/22103155affdecfb778a0e9c520146e2657756a7)

- **作者**: Bugen Zhao
- **时间**: 2026-12-11T09:11:22Z
- **提交信息**: [Rust Frontend] Accept `--tokenizer-mode hy_v4` as the HF renderer (#73571)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4f4a514](https://github.com/vllm-project/vllm/commit/4f4a5148e52418c1b58e98f9e66556508630a12a)

- **作者**: Bugen Zhao
- **时间**: 2026-12-11T09:10:50Z
- **提交信息**: [Rust Frontend] Export `vllm:kv_offload_dropped_chunks` (#73589)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [28c64c3](https://github.com/vllm-project/vllm/commit/28c64c3363b5a5e9868165a4b96510b5bfc3bcca)

- **作者**: Bugen Zhao
- **时间**: 2026-12-11T09:10:16Z
- **提交信息**: [Rust Frontend] Report no output for echo-only completions like Python (#73591)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5e3e86e](https://github.com/vllm-project/vllm/commit/5e3e86e77e1172227be9625e1a5b33a81b155a95)

- **作者**: Bugen Zhao
- **时间**: 2026-12-11T09:08:57Z
- **提交信息**: [Rust Frontend] Log `/v1/responses` stream output as its frames are sent (#73590)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e7a7d3d](https://github.com/vllm-project/vllm/commit/e7a7d3d03a571f7d6f5e9b082803048896f3514f)

- **作者**: Bugen Zhao
- **时间**: 2026-12-11T09:08:22Z
- **提交信息**: [Rust Frontend] End reasoning at a tool-call opener like Python (#65397)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e0a4fb8](https://github.com/vllm-project/vllm/commit/e0a4fb81bee6a1a225607fe989cfba6f6e5df06c)

- **作者**: Yarikama
- **时间**: 2026-12-11T08:56:25Z
- **提交信息**: [MM] Support mm_device_do_normalize for Cosmos3-Edge (#73561)

Signed-off-by: yarikama <amaki30226@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [51df69b](https://github.com/vllm-project/vllm/commit/51df69b7fac723e24ddfa5a67bd6f6f33bbe5ec7)

- **作者**: schopde-nvidia
- **时间**: 2026-12-11T08:43:29Z
- **提交信息**: [Model] Enable manual activation quantization fusion for LFM3 (#72798)

Signed-off-by: schopde-nvidia <schopde@nvidia.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9338831](https://github.com/vllm-project/vllm/commit/93388318064e391a4a815e9fe376ff4aa389b0e7)

- **作者**: Mai Hoàng Đức
- **时间**: 2026-12-11T08:23:41Z
- **提交信息**: [Bugfix][Batch Invariance] Make the early-return FP32 logits contiguous (#73249)

Signed-off-by: Mazukiri <80498645+Mazukiri@users.noreply.github.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [e297852](https://github.com/vllm-project/vllm/commit/e297852e0a7f1cbd4292ce57e9bcdaf9fae44b29)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-11T08:23:25Z
- **提交信息**: [Rust Frontend] Accept function role chat messages like Python (#72473)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [91a41db](https://github.com/vllm-project/vllm/commit/91a41dbaa41183347bd312500e3fd1d11f0569e5)

- **作者**: Rakul-Chauhan
- **时间**: 2026-12-11T08:04:11Z
- **提交信息**: [Bugfix][CPU] Fix FP16 GDN prefill crash from CUDA-only state gather/scatter (#71064)

Signed-off-by: Rakul Chauhan <rakul.chauhan@amd.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a7d961e](https://github.com/vllm-project/vllm/commit/a7d961e7eba26bb21a67a33eaa3b4acca3989d61)

- **作者**: GuorongYe
- **时间**: 2026-12-11T07:38:27Z
- **提交信息**: [EC] Request-level capacity admission for ECCPUConnector consumers (#71936)

Signed-off-by: grYe99 <guorongye99@gmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [3d99294](https://github.com/vllm-project/vllm/commit/3d9929473f9c54971a71aad77e95aec4375947df)

- **作者**: Pranav Kumar
- **时间**: 2026-12-11T07:35:34Z
- **提交信息**: [Perf][Frontend] Serialize /pooling float responses from ndarrays (#73112)

Signed-off-by: Pranav Kumar <61365721+PRANAV16181@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>

### [4b924ca](https://github.com/vllm-project/vllm/commit/4b924cae38be8bc3c8e88b07a27ebd3e81de8471)

- **作者**: Xiaoshuang Wang
- **时间**: 2026-12-11T07:26:28Z
- **提交信息**: [Perf][HY4 Flash] Support asynchronous prefetch for Engram lookups (#70039)

Signed-off-by: Icey <1790571317@qq.com>
Co-authored-by: Chauncey <chaunceyjiang@gmail.com>

### [080618d](https://github.com/vllm-project/vllm/commit/080618df55d7f7356899cfd7515a6ce7c17eaddb)

- **作者**: Yan Ma
- **时间**: 2026-12-11T07:24:09Z
- **提交信息**: [Bugfix][XPU] Fix draft step routing and local argmax for Qwen3.5 MTP (#72624)

Signed-off-by: Yan Ma <yan.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d6e4c6a](https://github.com/vllm-project/vllm/commit/d6e4c6a5162b266d336a0541ca38e590a4e5d30b)

- **作者**: Yan Ma
- **时间**: 2026-12-11T07:23:58Z
- **提交信息**: [Test] Check FP8 scale count instead of layout in the MXFP8 requantiz… (#72635)

Signed-off-by: Yan Ma <yan.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a405005](https://github.com/vllm-project/vllm/commit/a4050053a9d21a1cc4f53c57da65ed018fb0e600)

- **作者**: wang.yuqi
- **时间**: 2026-12-11T07:09:46Z
- **提交信息**: [Deprecation] Deprecate LLM(chat_template=...) in favor of ChatTemplateConfig (#73329)

Signed-off-by: wang.yuqi <noooop@126.com>
Signed-off-by: wang.yuqi <yuqi.wang@daocloud.io>

### [a4eb68b](https://github.com/vllm-project/vllm/commit/a4eb68bdcf3aa39a805835f06c702869d9579d66)

- **作者**: Thien Tran
- **时间**: 2026-12-11T06:58:17Z
- **提交信息**: [Perf][Spec Decode] Qwen3 DFlash/DSpark draft: fuse QK-norm/RoPE/KV writes (#72349)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [948d85a](https://github.com/vllm-project/vllm/commit/948d85a3e2888c6605c50c5b9f1dab4c17a7a276)

- **作者**: Jee Jee Li
- **时间**: 2026-12-11T06:56:00Z
- **提交信息**: [Model] Ergo: fuse the online MXFP8 shared expert into MegaMoE (#73564)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [c10037c](https://github.com/vllm-project/vllm/commit/c10037c81424d2fd6a86b6bbed3da4a0043efdea)

- **作者**: Thien Tran
- **时间**: 2026-12-11T06:27:33Z
- **提交信息**: [Bugfix][Config] Treat draft runner_type as generate in resolve_unchunked_prefill (#73540)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b940971](https://github.com/vllm-project/vllm/commit/b94097132064dde40977bb3fd8d4dc211c30f623)

- **作者**: liuzhenwei
- **时间**: 2026-12-11T05:54:23Z
- **提交信息**: [XPU] Support Extensible KV cache (#65280)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [01aeb8a](https://github.com/vllm-project/vllm/commit/01aeb8a5058b731264dd396041fca1e42bf48a5c)

- **作者**: Ocean3tar
- **时间**: 2026-12-11T05:38:31Z
- **提交信息**: [Docs] Add Phi-4-mini to batch invariance tested models (#73345)

Signed-off-by: Ocean3tar <magiclee1117@gmail.com>
Signed-off-by: Flora Feng <4florafeng@gmail.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [2090bd3](https://github.com/vllm-project/vllm/commit/2090bd371e16b2364e744fd9ba012f0055deb6a5)

- **作者**: Mason
- **时间**: 2026-12-11T05:27:16Z
- **提交信息**: [Doc] Add tool calling sections for Ergo, DeepSeek-V3.2/V4/V4.1, Kimi-K3 and GLM-5 (#73408)

Signed-off-by: Mason <105682693+xe69iqjU5D@users.noreply.github.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [224442a](https://github.com/vllm-project/vllm/commit/224442a86adf17ac23f8579466ce092d70ff5976)

- **作者**: Nick Hill
- **时间**: 2026-12-11T05:24:07Z
- **提交信息**: [KV Transfer] Keep transfer polling with KV checksums (#73434)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Hongyang Li <hylipeace@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [68c4247](https://github.com/vllm-project/vllm/commit/68c4247a7dacf61b794557d9f59830670e7cf28c)

- **作者**: TongLiu678
- **时间**: 2026-12-11T05:21:48Z
- **提交信息**: [Bugfix][KV Offload] Release NIXL OBJ handles and fail job on submission exception (#73333)

Signed-off-by: Tong Liu <tongliu6556@gmail.com>
Co-authored-by: Tong Liu <tongliu6556@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [407a501](https://github.com/vllm-project/vllm/commit/407a5016b16c735e0d39d5c3ee252f6bfeb98ead)

- **作者**: Hongfu Liu
- **时间**: 2026-12-11T05:19:15Z
- **提交信息**: [Bugfix][Hy4] Fix PP buffer slicing for M-RoPE positions (#71603)

Signed-off-by: Hongfu Liu <233221539+anolbn@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [907669c](https://github.com/vllm-project/vllm/commit/907669cb2276364bb80eb78b733873bf666851a0)

- **作者**: Aarushi Jain
- **时间**: 2026-12-11T04:56:20Z
- **提交信息**: [ROCm][CI] Add an aiter unified attention decode test mirroring FlashInfer XQA (#69719)

Signed-off-by: aarushjain29 <aarushi.jain2@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d753076](https://github.com/vllm-project/vllm/commit/d7530769bbcf1e6c44c9beaf23c9d77143dd703b)

- **作者**: Bugen Zhao
- **时间**: 2026-12-11T04:53:56Z
- **提交信息**: [CI] Run the API server tests on both frontends from `tests/entrypoints/e2e` (#73017)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6442f9d](https://github.com/vllm-project/vllm/commit/6442f9db30c9b0a21608695de541f0dbecfd082b)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-11T04:12:28Z
- **提交信息**: [MM] Support mm_device_do_normalize for the rest of the Qwen-VL family (#71637)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2f83805](https://github.com/vllm-project/vllm/commit/2f83805275460e169ab3ae540e5a17b5d12398e8)

- **作者**: Stephan Toivonen
- **时间**: 2026-12-11T04:08:57Z
- **提交信息**: [Bugfix][CI] Stub vllm_config in test_process_input_sockets_waits_for_dp_coordinator_ready (#73461)

Signed-off-by: Stephan Toivonen <Stephan.Toivonen@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Vadim Gimpelson <156319763+vadiklyutiy@users.noreply.github.com>

### [566215b](https://github.com/vllm-project/vllm/commit/566215bbbba2ff6eac6e59dfd8bb403e0e188b17)

- **作者**: Ahsan Saghir
- **时间**: 2026-12-11T03:52:11Z
- **提交信息**: [ROCm][CI] Run the per-PR MI355 8-GPU steps only on the csrc files they use (#69685)

Signed-off-by: Ahsan Saghir <ahsaghir@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a553ed1](https://github.com/vllm-project/vllm/commit/a553ed1152c2f150afd2698b3d83a987cab17252)

- **作者**: Ylean
- **时间**: 2026-12-11T03:24:22Z
- **提交信息**: [Bugfix][Frontend] Align echoed completion logprobs with the returned text when return_token_ids is set (#73015)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [479741e](https://github.com/vllm-project/vllm/commit/479741e5b4066245cba005ed9ce7a9f23c7396fc)

- **作者**: avesed
- **时间**: 2026-12-11T02:53:16Z
- **提交信息**: [Model][Hardware] Qwen4Exp: enable the NVFP4 KV cache on SM80/SM86 (#73459)

Signed-off-by: Avesed <43178041+avesed@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [092c946](https://github.com/vllm-project/vllm/commit/092c946bd74ee218e98c93b746a6d899eaf4356f)

- **作者**: Canlin Guo
- **时间**: 2026-12-11T02:48:21Z
- **提交信息**: [Governance] Add @gcanlin to reviewers and CODEOWNERS (#73424)

Signed-off-by: Canlin <canlinguosdu@gmail.com>

### [215acf2](https://github.com/vllm-project/vllm/commit/215acf2c54f920480546af882b00555ac209980a)

- **作者**: Matvei Pashkovskii
- **时间**: 2026-12-11T02:37:24Z
- **提交信息**: [ROCm][Perf] Fuse GeluAndMul(tanh) with per-token FP8 quantization of the down_proj input (#70311)

Signed-off-by: Matvei Pashkovskii <mpashkov@amd.com>
Signed-off-by: Matvei Pashkovskii <mpashkovskii@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Matvei Pashkovskii <mpashkovskii@users.noreply.github.com>
Co-authored-by: Kimi <noreply@moonshot.ai>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f24e976](https://github.com/vllm-project/vllm/commit/f24e97640356ba19c74d9f6ffb838268d61c1333)

- **作者**: Shanshan Shen
- **时间**: 2026-12-11T01:32:11Z
- **提交信息**: [ROCm][CI] Trim the amd-kernels route tests for DeepSeek-V4.1-Flash and run them in CI (#72408)

Signed-off-by: shen-shanshan <467638484@qq.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [27070fa](https://github.com/vllm-project/vllm/commit/27070facb46150137c92d0af99642123194632fb)

- **作者**: Xiaoshuang Wang
- **时间**: 2026-12-11T00:51:50Z
- **提交信息**: [Platform] Make accelerator UVA tensor views platform-extensible (#69406)

Signed-off-by: Icey <1790571317@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [58af02e](https://github.com/vllm-project/vllm/commit/58af02e7f7dd57ecf941579302cb7b8765423476)

- **作者**: Andrii Skliar
- **时间**: 2026-12-11T00:13:56Z
- **提交信息**: [Quantization] ModelOpt: W8A16_FP8, FP8 weights with 16-bit activations (#71875)

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Benjamin Chislett <bchislett@nvidia.com>

### [c41cd1b](https://github.com/vllm-project/vllm/commit/c41cd1b6d11b4615d1ff1bd5cbe95aa6c9ee7268)

- **作者**: Thien Tran
- **时间**: 2026-12-11T00:09:01Z
- **提交信息**: [Perf][Model] Ergo: specialized global decode attention (#72980)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-12
**监控日期**: 2026-12-11
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8325
- **最后更新**: 2026-12-12T11:37:24Z

## 提交统计

- **昨日提交总数**: 32
- **提交者数量**: 16
- **主要提交者**: Dong1017, Nightwing-77, y-null

## AI分析总结

# vllm-omni 昨日提交分析（32条）

## 1. 主要更新类型

- **CI/构建基础设施**：占比最高（约16条），集中在ROCm/AMD硬件的测试矩阵扩展
- **性能优化**：约9条，涉及Vidu-S3、MiniMax-H3、MiniCPM-o、HunyuanImage等模型
- **新功能**：OpenAI Live会话接口（`/v1/live/sessions`）、Miso TTS集成
- **Bug修复**：约4条，覆盖Diffusion、图像解码、VAE编码路径等
- **内核优化**：SM90 TMA+WGMMA INT8 GEMM、Triton加速Audio VAE

## 2. 关键变更点与项目方向的关系

- **AMD ROCm生态大幅扩展**：大量提交将既有测试套件（Qwen3-Omni、Chatterbox、Vidu S3、MiniCPM-o、VeRL-Omni等）迁移到MI300运行，体现项目"多硬件平台覆盖"的全模态服务定位。
- **多模态服务面拓宽**：新增OpenAI Live会话API（支持MiniCPM-o 4.5和PersonaPlex实时交互）、Miso TTS新模型接入，与"omni-modality serving"目标一致。
- **推理性能深水区优化**：CUDA图复用、静态KV缓冲、RoPE融合、权重共享等，直接服务"fast and cheap"的项目口号。

## 3. 对项目的影响和潜在意义

- **硬件中立性增强**：MI300测试覆盖率提升使ROCm从"尽力支持"走向与CUDA同等的质量门槛，对AMD用户是强信号。
- **生产就绪度提升**：READY/MERGE服务覆盖、FP8质量门禁、benchnightly校准等提交表明项目正建立跨硬件的发布信心。
- **实时交互能力落地**：Live sessions API是流式全模态服务的关键拼图，为语音/视频实时场景打开入口。

## 4. 值得关注的技术点

- **CUDA MRv2 K25跨部署共享**（#11850）：在多实例场景复用内存记录，是vLLM系框架较前沿的显存优化手法。
- **Triton Activation1d + weight_norm折叠**（#11940）：纯软件层加速Audio VAE，无需改内核即可获得收益。
- **SM90 TMA+WGMMA INT8 GEMM**（#11973）：为Vidu S3定制的高性能低比特内核，体现模型-硬件协同设计趋势。
- **端口隔离与并行测试治理**（#11675）：CI稳定性工程细节，反映项目测试规模已进入多机并行阶段。
- **CUDA-IPC权重共享**（#12087）：跨进程模型权重共享，对MoE/多副本部署有直接价值。

## 5. 对项目发展的整体影响

这批提交呈现清晰的"三线并进"格局：**向AMD硬件横向扩展**（大量MI300 CI）、**向性能纵深挖掘**（CUDA图、算子融合、缓存复用）、**向服务形态演进**（Live API、新模型接入）。结合README"人人可用的、快速廉价的全模态模型服务"这一愿景，昨日的提交在三个维度上同时推进：ROCm覆盖消除硬件门槛，性能优化压低成本，Live会话与新模型扩大可用模态。项目正从"功能可跑"过渡到"跨平台生产可用"阶段，CI基础设施的密集投入预示后续将有更稳定的多硬件发布节奏，值得AMD用户和实时全模态应用开发者重点关注。

## 详细提交记录

### [ff184de](https://github.com/vllm-project/vllm-omni/commit/ff184de7c5c2d0d70948cc64831ec706cb8e0ff5)

- **作者**: lm10-arg
- **时间**: 2026-12-11T23:53:07Z
- **提交信息**: [CI/Build][ROCm] Fix the MiniMax-H3-Image AMD nightly jobs after #11934 (#12094)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [7722430](https://github.com/vllm-project/vllm-omni/commit/7722430dea287f62bd501e980075dfe5cb62af23)

- **作者**: lm10-arg
- **时间**: 2026-12-11T22:47:48Z
- **提交信息**: [CI/Build][ROCm] Run the Qwen3-Omni Thinking, merged-LoRA and duplex tool round-trip tests on MI300 (#12090)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [1d442ea](https://github.com/vllm-project/vllm-omni/commit/1d442ea85945adeb223aefd4b961d3e07f95a9fd)

- **作者**: lm10-arg
- **时间**: 2026-12-11T22:26:41Z
- **提交信息**: [CI/Build][ROCm] Run the Chatterbox, Qwen3-TTS stage-chain and speech entrypoint tests on MI300 (#12084)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [79f92b5](https://github.com/vllm-project/vllm-omni/commit/79f92b5a1ffc9bdac64c5c22938c92dc20f21141)

- **作者**: lm10-arg
- **时间**: 2026-12-11T21:53:32Z
- **提交信息**: [CI/Build][ROCm] Run the CUDA-IPC weight-sharing and Bagel Mooncake connector tests on MI300 (#12087)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [86a1c4e](https://github.com/vllm-project/vllm-omni/commit/86a1c4e3a40c5cf7712efbcf10c7ea4480e5230c)

- **作者**: lm10-arg
- **时间**: 2026-12-11T21:45:47Z
- **提交信息**: [CI/Build][ROCm] Run the VeRL-Omni AR rollout, teacher and sleep/wake E2E tests on MI300 (#12089)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [597ace3](https://github.com/vllm-project/vllm-omni/commit/597ace3f84f3096c42371434f087a5e4526d5e96)

- **作者**: lm10-arg
- **时间**: 2026-12-11T20:41:10Z
- **提交信息**: [CI/Build][ROCm] Run the MiniCPM-o 4.5 duplex, window and reference-audio MERGE tests on MI300 (#12088)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [1a5d650](https://github.com/vllm-project/vllm-omni/commit/1a5d6507c3bbd24e79f1d14eb29f801c20c0860e)

- **作者**: forty-thousand-wasps
- **时间**: 2026-12-11T20:18:14Z
- **提交信息**: [Frontend] OpenAI Live sessions (/v1/live/sessions) for MiniCPM-o 4.5 and PersonaPlex (#9220)

Signed-off-by: vraiti <vraiti@redhat.com>
Signed-off-by: Nick Cao <ncao@redhat.com>
Co-authored-by: vraiti <vraiti@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [b0c01d0](https://github.com/vllm-project/vllm-omni/commit/b0c01d024175ffd7eb738816e13f48cee8f6f79a)

- **作者**: lm10-arg
- **时间**: 2026-12-11T19:56:44Z
- **提交信息**: [CI/Build] Mark the CUDA-implementation-only unit tests nvidia_only (#12086)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [112824b](https://github.com/vllm-project/vllm-omni/commit/112824b37063726abe9067d11369a88744acb546)

- **作者**: lm10-arg
- **时间**: 2026-12-11T19:11:40Z
- **提交信息**: [CI/Build][ROCm] Run the portable diffusion attention and cache unit tests on MI300 (#12078)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [1818b85](https://github.com/vllm-project/vllm-omni/commit/1818b8532ab2fd9f7d5da0e3f51bc24af922e1f6)

- **作者**: lm10-arg
- **时间**: 2026-12-11T18:52:29Z
- **提交信息**: [CI/Build][ROCm] Run the portable diffusion model and layer GPU unit tests on MI300 (#12077)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [daf83c0](https://github.com/vllm-project/vllm-omni/commit/daf83c05bf768cc2ad55f3ee67c66a9cb2405b74)

- **作者**: lm10-arg
- **时间**: 2026-12-11T18:39:27Z
- **提交信息**: [CI/Build][ROCm] Run the portable model-executor and worker GPU unit tests on MI300 (#12079)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [6cbbe63](https://github.com/vllm-project/vllm-omni/commit/6cbbe636573ad711ebb0e45e9b0987308aaadcce)

- **作者**: lm10-arg
- **时间**: 2026-12-11T17:13:17Z
- **提交信息**: [CI/Build][ROCm] Keep Vidu S3 SM90/FP8 kernel tests off MI300 and fix the Model Test count (#12072)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [075a4ba](https://github.com/vllm-project/vllm-omni/commit/075a4ba3e84b5e5e5b265ccb398173065ad4ed81)

- **作者**: Weiming Liao
- **时间**: 2026-12-11T11:33:38Z
- **提交信息**: [NPU] upgrade to v0.35.0 (#12007)

### [c5805fe](https://github.com/vllm-project/vllm-omni/commit/c5805fe05acd7813421cfd3f7a886d1e0421367d)

- **作者**: ziruil
- **时间**: 2026-12-11T10:13:33Z
- **提交信息**: [Test][Qwen2.5-Omni] Fit the expansion tests' KV cache budget on 22 GiB cards (#11217)

Signed-off-by: ziruil <ziruil@nvidia.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [f5c1355](https://github.com/vllm-project/vllm-omni/commit/f5c1355d29c5c04edb589a3cd76b6b68f3ab6d5e)

- **作者**: chickeyton
- **时间**: 2026-12-11T10:05:45Z
- **提交信息**: [CI/Build] Add WAN2.2 perf cases and isolate parallel test ports (#11675)

Signed-off-by: chickeyton <ngton2014@gmail.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [5267ef3](https://github.com/vllm-project/vllm-omni/commit/5267ef3612d9d2c3f19f355c558b70facb5d13a9)

- **作者**: zzh
- **时间**: 2026-12-11T10:02:25Z
- **提交信息**: [Perf] Reuse HunyuanImage-3.0 rotary factors across AR layers (#11295)

Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>

### [ddf9b81](https://github.com/vllm-project/vllm-omni/commit/ddf9b81946cc1f366923a2eb33b119200f88c2a2)

- **作者**: Dong1017
- **时间**: 2026-12-11T09:41:22Z
- **提交信息**: [Perf][MiniMax-H3] Accelerate Audio VAE with Triton Activation1d and weight_norm folding (#11940)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [3c25397](https://github.com/vllm-project/vllm-omni/commit/3c25397fae0dad53c8c6fbadc8b569dfaf830af4)

- **作者**: wtz2333
- **时间**: 2026-12-11T09:34:58Z
- **提交信息**: [Kernel] Add SM90 TMA+WGMMA INT8 GEMM and opt-in W8A8 FP8 linear for Vidu S3 (#11973)

Signed-off-by: wtz2333 <2955110911@qq.com>

### [3fac0d0](https://github.com/vllm-project/vllm-omni/commit/3fac0d0cbff6b12350bbb51a958bef5c993e2d3a)

- **作者**: Sheng GAO
- **时间**: 2026-12-11T08:04:10Z
- **提交信息**: [Model] Improve MiniMax-H3-Image CUDA Nightly performance (#11934)

Signed-off-by: ShengDev <52330281+ShengDev@users.noreply.github.com>

### [65f9557](https://github.com/vllm-project/vllm-omni/commit/65f9557b1207955c4111e5b85d71243446540995)

- **作者**: wtz2333
- **时间**: 2026-12-11T07:58:59Z
- **提交信息**: [Perf][Vidu-S3] Replicate refiner audio tokens and add opt-in CUDA graph (#11975)

Signed-off-by: wtz2333 <2955110911@qq.com>

### [a557b9b](https://github.com/vllm-project/vllm-omni/commit/a557b9b18a3b1690ec0472fedfcc6ae4de60d5c2)

- **作者**: Nightwing-77
- **时间**: 2026-12-11T06:55:36Z
- **提交信息**: [New Model]:  Miso TTS integration  (#5106)

Signed-off-by: Advik <scince5678@gmail.com>

### [da386dd](https://github.com/vllm-project/vllm-omni/commit/da386ddd4ff305a6338dbe070acd82c567bf4268)

- **作者**: y-null
- **时间**: 2026-12-11T04:31:37Z
- **提交信息**: [Perf] Share CUDA MRv2 K25 across MiniCPM-o deployments and reuse vocoder graphs (#11850)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [b2c19c8](https://github.com/vllm-project/vllm-omni/commit/b2c19c8e2260868f64244d19975cbbb4c7d9c624)

- **作者**: Wenbo Ji　嵇文博
- **时间**: 2026-12-11T03:54:51Z
- **提交信息**: [Bugfix][Diffusion] Use the first-frame Conv2d in the fused Wan VAE encoder norm path (#9321)

Signed-off-by: Wenbo Ji <36562829+fusheng-ji@users.noreply.github.com>
Co-authored-by: Chendi.Xue <chendi.xue@intel.com>

### [5167b7d](https://github.com/vllm-project/vllm-omni/commit/5167b7df55ef9065a5e41cd3e62195944efe7f82)

- **作者**: Dong1017
- **时间**: 2026-12-11T03:53:34Z
- **提交信息**: [Perf][MiniMax-H3] Drop per-step host work from the AdaLN projection cache (#11898)

Signed-off-by: GUOGUO <xwdong1998@163.com>

### [4fcbae0](https://github.com/vllm-project/vllm-omni/commit/4fcbae0d9e6fc2e1383c0540ed711b48dcee694b)

- **作者**: 汪志鹏
- **时间**: 2026-12-11T02:55:04Z
- **提交信息**: [Perf][Vidu-S3] Reuse the conditioning of recent prompts and media (#11952)

Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a2498dd](https://github.com/vllm-project/vllm-omni/commit/a2498dd082e7ff8614a39df50e80bc4aea090756)

- **作者**: wtz2333
- **时间**: 2026-12-11T02:50:25Z
- **提交信息**: [Perf][Vidu-S3] Add static KV buffers, fused RoPE bias, and opt-in CUDA graphs for Avatar backbone (#11976)

Signed-off-by: wtz2333 <2955110911@qq.com>

### [549a4c2](https://github.com/vllm-project/vllm-omni/commit/549a4c228b1f3cafd672f5bb5bb325d24b13cb9d)

- **作者**: wangqiankun13
- **时间**: 2026-12-11T02:46:17Z
- **提交信息**: [Bugfix] Complete Qwen-Image PIL transfers before the next decode capture (#11966)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [09aafda](https://github.com/vllm-project/vllm-omni/commit/09aafda3084ca2ad533e494c0bd76e4292d7f523)

- **作者**: amy-why-3459
- **时间**: 2026-12-11T02:14:36Z
- **提交信息**: [Bugfix] Use two Code2Wav replicas in the MiniCPM-o CUDA Turn profile (#11996)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [9667c12](https://github.com/vllm-project/vllm-omni/commit/9667c1261495f534a8cd4a73609d4a9942d13614)

- **作者**: haic0
- **时间**: 2026-12-11T01:53:34Z
- **提交信息**: [CI/Build] Run MiniMax-H3-Image benchmarks on AMD nightly (#12013)

Signed-off-by: haic0 <haichzha@amd.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: haic0 <haichzha@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [cb4544d](https://github.com/vllm-project/vllm-omni/commit/cb4544d43554148a6bda8b1c37b951c6a3d10393)

- **作者**: haic0
- **时间**: 2026-12-11T00:57:51Z
- **提交信息**: [CI/Build][AMD] Run MiniMax-H3-Image Diffusers calibration nightly (#12012)

Signed-off-by: haic0 <haichzha@amd.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: haic0 <haichzha@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [fceb5f1](https://github.com/vllm-project/vllm-omni/commit/fceb5f196204142b7109375f49f4336ec9717349)

- **作者**: haic0
- **时间**: 2026-12-11T00:52:29Z
- **提交信息**: [CI/Build][AMD] Add MiniMax-H3-Image READY and MERGE serving coverage (#12015)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [2e2f1cc](https://github.com/vllm-project/vllm-omni/commit/2e2f1cc830946e0a0e58b3804b5c41e8bfd2c4ff)

- **作者**: haic0
- **时间**: 2026-12-11T00:10:37Z
- **提交信息**: [CI/Build][AMD] Run the MiniMax-H3 FP8 quality gate on two GPUs (#12014)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

---
