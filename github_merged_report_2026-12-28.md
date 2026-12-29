# GitHub Stars 合并报告 - 2026-12-28

**合并日期**: 2026-12-29
**监控日期**: 2026-12-28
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


**报告日期**: 2026-12-29
**监控日期**: 2026-12-28
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2359
- **最后更新**: 2026-12-28T07:23:22Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 4
- **主要提交者**: pengyanai, zhangxin.zzzzz, Yinhong Liu

## AI分析总结

## 仓库 ByteDance-Seed/VeOmni 昨日提交分析（第 1/1 批）

### 1. 主要更新类型
- **Bug 修复**：修复 DCP 权重合并补丁在 torch 2.12 下的兼容性问题；修复 StatefulDataLoader 快照间隔推导逻辑。
- **功能新增**：支持 DeepSeek-V4.1 rollout 权重导出与 R3 router 重放；新增 K==1 外积专用路径。
- **性能优化**：针对 H100 上确定性 RoPE 的高性能计算路径。
- 整体以 **checkpoint/权重管理** 和 **训练基础设施** 的迭代为主。

### 2. 关键变更点与项目方向的关系
VeOmni 的目标是构建"以模型为中心的分布式训练配方库"，支持任意模态的规模化训练。这批提交高度契合该方向：
- **DCP 补丁移植到 torch 2.12**（9d80bd8）：DCP（Distributed Checkpoint）是分布式训练权重保存/加载的核心组件，跟进新版本 PyTorch 生态确保训练配方在最新框架下可用，维护了"recipe zoo"的可复现性。
- **DeepSeek-V4.1 权重导出与 R3 router 重放**（8e18470）：扩展了对前沿 MoE 模型的支持，直接丰富了 VeOmni 的模型支持矩阵，使其能服务更大规模的模型训练场景。
- **DataLoader 快照间隔与 checkpoint 节奏对齐**（b860bb3）：保证数据状态与模型权重的一致性，是长周期训练稳定性的关键修复。
- **H100 确定性 RoPE 优化**（71b9455）：在保证数值确定性的前提下提升硬件利用率，体现了项目对"高性能 + 可复现"的双重追求。

### 3. 对项目的影响和潜在意义
- **健壮性提升**：checkpoint 相关修复降低了大规模训练中权重丢失或不一致的风险，对训练可靠性有直接价值。
- **模型覆盖面扩展**：DeepSeek-V4.1 支持表明项目在持续跟进最前沿模型，增强了对工业级 MoE 训练场景的适配能力。
- **硬件生态适配**：H100 专属优化路径说明项目已进入针对主流训练硬件做精细化调优的阶段，对降低训练成本有实际意义。
- **框架兼容性维护**：torch 2.12 适配避免了用户在新环境下遇到隐蔽的 checkpoint 兼容问题。

### 4. 值得关注的技术点
- **确定性与性能的平衡**：K==1 外积路径在 H100 上同时保证 RoPE 的确定性与吞吐，这类"专用 kernel"设计是大规模训练中精度与效率权衡的典型案例。
- **StatefulDataLoader 快照与 checkpoint 节奏的耦合设计**：从 checkpoint 频率自动推导数据快照间隔，体现了系统化的一致性设计思路，避免了手动配置不一致导致的训练回退问题。
- **R3 router 重放机制**：涉及 MoE 路由状态的保存与恢复，是 MoE 训练中较前沿且复杂的技术点，对断点续训的正确性至关重要。
- 多个提交出现 **Grok Build（cursoragent）** 协作者，说明团队已在引入 AI 辅助编码流程。

### 5. 对项目发展的影响
结合 README，VeOmni 定位于"Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo"。这批提交从三个维度支撑了这一愿景：**模型维度**上扩展了对 DeepSeek-V4.1 等新模型的配方支持；**训练基础设施维度**上通过 checkpoint、DataLoader、硬件 kernel 的协同优化提升了分布式训练的稳定性与效率；**生态维度**上保持了对 PyTorch 新版本的快速跟进。这些变更共同推动项目从"可用的训练配方集合"向"生产级、可持续演进的分布式训练平台"发展，强化了其作为 ByteDance Seed 团队核心开源训练框架的定位，也为后续支持更多模态和更大规模模型奠定了基础。

## 详细提交记录

### [9d80bd8](https://github.com/ByteDance-Seed/VeOmni/commit/9d80bd8f11ee8e335395c9d2ed2d9a88363e8e78)

- **作者**: Yinhong Liu
- **时间**: 2026-12-28T07:15:48Z
- **提交信息**: [ckpt] fix: port DCP consolidation patch to torch 2.12 (#984)

Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [8e18470](https://github.com/ByteDance-Seed/VeOmni/commit/8e18470e5117094654be26808af240531f17fa32)

- **作者**: Joel
- **时间**: 2026-12-28T04:39:50Z
- **提交信息**: [ckpt, model] feat: support DeepSeek-V4.1 rollout weight export and R3 router replay (#1705)

Signed-off-by: wuxibin <wuxibin@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [b860bb3](https://github.com/ByteDance-Seed/VeOmni/commit/b860bb39aa80a1912af511842d30ece8c6624b2c)

- **作者**: pengyanai
- **时间**: 2026-12-28T03:43:22Z
- **提交信息**: [data, trainer] fix: derive StatefulDataLoader snapshot interval from checkpoint cadence (#1690)

### [71b9455](https://github.com/ByteDance-Seed/VeOmni/commit/71b94552351de0196963c6d6780d8fc766fb5f4e)

- **作者**: zhangxin.zzzzz
- **时间**: 2026-12-28T02:07:28Z
- **提交信息**: [ops, perf] feat: dedicated K==1 outer-product path for deterministic RoPE on H100 (#959)

Co-authored-by: zhangxin.zzzzz <zhangxin.zzzzz@bytedance.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-29
**监控日期**: 2026-12-28
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3127
- **最后更新**: 2026-12-29T02:03:30Z

## 提交统计

- **昨日提交总数**: 13
- **提交者数量**: 3
- **主要提交者**: Bilang ZHANG, Musisoul, Yang Yong (雍洋)

## AI分析总结

## LightX2V 昨日提交分析总结

### 1. 主要更新类型
- **功能新增**：MAGI-2 模型推理支持与多平台部署（主力提交）
- **重构**：占绝大多数，涉及配置、工具链、推理工具、并行、视频输出等
- **仓库清理**：删除冗余配置、过时文件，简化文档与 CI

### 2. 关键变更点及与项目方向的关系
- **MAGI-2 集成（#1913）**：新增单阶段 MAGI-2 生成能力，支持文本、首帧、多模态参考输入，通过 CLI 和 HTTP 服务器暴露；Preview/Refiner 管线独立为 `magi2-preview` runner。这延续了项目"轻量、高效视频/多模态推理框架"的定位。
- **多硬件生态扩展**：为 Ascend、MUSA S5000、海光 BW1000、MetaX C500、寒武纪 MLU590 等国产及多样加速卡提供后端实现与预设（`configs/magi2/platforms/`），呼应 LightX2V 作为多平台推理框架的方向。
- **量化与显存优化**：BF16/FP8/NVFP4 预设（H100、RTX 5090）、checkpoint 流式加载、transformer 块 CPU offload、序列与专家并行，直接服务于"轻量低显存推理"的核心目标。
- **系统性重构（#1903–#1912）**：配置按 GPU 分组、合并推理预设与启动脚本、简化类型转换与懒加载权重、精简 Hunyuan3D/Wan Animate/LTX 等工具预处理，目的是降低维护成本、统一 API 用法。
- **依赖升级**：Triton kernel 内置、最低 PyTorch 版本升至 2.11，Dockerfile 同步更新。

### 3. 对项目的影响和潜在意义
- 项目从"NVIDIA 单一平台"显著走向"国产+国际多硬件覆盖"，扩大用户群并提升在国产化替代场景的竞争力。
- 大量重构使配置体系更清晰（按 GPU/模型分组），新模型接入成本降低，为后续持续集成 MAGI 系列等模型铺路。
- 精简冗余配置和 CI 有助于降低贡献门槛、加快构建速度，对开源社区健康度是正向信号。

### 4. 值得关注的技术点
- 流式 checkpoint 加载 + CPU offload + 序列/专家并行的组合，是低显存大模型推理的典型工程实践。
- 量化预设覆盖到 NVFP4（Blackwell 架构），显示对最新硬件的跟进。
- 预提交验证（pytest 57 通过/31 跳过）说明多硬件代码路径尚未在真实加速卡上全量验证——**完整推理与性能基准仍未确认**，是落地前的主要风险点。
- Triton 内置与 PyTorch 2.11 最低版本要求，可能对下游用户环境兼容性造成影响。

### 5. 对项目发展的整体影响
结合 README，LightX2V 是轻量级视频生成推理框架。本批提交呈现"两条主线"：一是通过 MAGI-2 与多平台后端扩展**能力边界**（新模型、新硬件），二是通过大规模重构**夯实基础**（统一配置、简化工具链）。二者共同推动项目从单一模型推理工具向通用、多硬件、易扩展的推理平台演进。短期内需关注多硬件后端的实际性能验证与文档同步，以确保新增能力真正可用。

## 详细提交记录

### [ddc71f1](https://github.com/ModelTC/LightX2V/commit/ddc71f14d3095b1d2399dae9b37d7f0b7978888d)

- **作者**: Yang Yong (雍洋)
- **时间**: 2026-12-28T16:18:39Z
- **提交信息**: remova tests (#1915)

### [9beb7ab](https://github.com/ModelTC/LightX2V/commit/9beb7abe7883cdf196e0f46e916319f7e6cc22b7)

- **作者**: Yang Yong (雍洋)
- **时间**: 2026-12-28T16:08:02Z
- **提交信息**: Support MAGI-2 model inference and multi-platform deployment (#1913)

## Summary

- Add single-stage MAGI-2 generation from text, a first frame or
multimodal references through the CLI and HTTP server. Keep the Preview
and Refiner pipeline under the separate `magi2-preview` runner.
- Stream checkpoints, offload transformer blocks to CPU and support
sequence and expert parallelism. Add BF16, FP8 and NVFP4 presets for
H100 and RTX 5090 where supported.
- Add backend implementations and presets for Ascend, MUSA S5000, Hygon
BW1000, MetaX C500 and Cambricon MLU590. Hardware-specific presets live
under `configs/magi2/platforms/`.

## Integration notes

The integration uses the current configuration, checkpoint and weight
APIs on `main`.

The NVIDIA Triton kernels now ship with LightX2V. This also updates the
Dockerfiles and project dependencies, including the minimum PyTorch
version of 2.11. The previous Preview scripts and configs move to
`scripts/magi2_preview/` and `configs/magi2_preview/`.

## Validation

- Passed `pre-commit run --all-files`, `git diff --check` and shell
syntax checks for both sets of launchers.
- Ran `pytest tests/magi2 lightx2v_platform/test/test_magi2*.py` on CPU.
57 tests passed and 31 were skipped because they require Triton or
specific hardware.
- Checked runner imports, NVIDIA preset loading with mock checkpoints,
and MP4 round trips with and without audio on CPU using a stub for
Triton imports.

Full model inference and accelerator performance benchmarks are still
unverified.

---------

Co-authored-by: gushiqiao <975033167@qq.com>
Co-authored-by: Shiqiao Gu (谷石桥) <77222802+gushiqiao@users.noreply.github.com>
Co-authored-by: ZhengXinwei-F <snzmmnhfcm@privaterelay.appleid.com>
Co-authored-by: hslstan <hshlstan@gmail.com>
Co-authored-by: fuheaven <43608858+fuheaven@users.noreply.github.com>
Co-authored-by: Chengcheng Guo <462997468@qq.com>
Co-authored-by: Chengcheng Guo <27356203+gcc159@users.noreply.github.com>
Co-authored-by: Watebear <wushuo@bupt.cn>
Co-authored-by: ZhengXinwei-F <77471374+ZhengXinwei-F@users.noreply.github.com>

### [c720bff](https://github.com/ModelTC/LightX2V/commit/c720bff077f83fd29a862916d5d997c086ede52e)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-28T13:46:32Z
- **提交信息**: chore: remove obsolete files and simplify docs and CI configuration (#1914)

### [4698576](https://github.com/ModelTC/LightX2V/commit/4698576447580138ec2f1e69cae2b88fe19377ea)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-28T13:12:05Z
- **提交信息**: refactor: simplify inference utilities and calibration (#1912)

### [5342868](https://github.com/ModelTC/LightX2V/commit/5342868c50652a48be9ee44d101cb4e11cceda72)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-28T11:42:30Z
- **提交信息**: refactor(tools): simplify Hunyuan3D mesh texturing (#1911)

### [550a367](https://github.com/ModelTC/LightX2V/commit/550a367ea55318cac157aa1e8024709aba592d49)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-28T10:51:44Z
- **提交信息**: refactor: simplify type conversions and lazy weight loading (#1910)

### [fe78b74](https://github.com/ModelTC/LightX2V/commit/fe78b7422203a6698cd15acddf323e85ccc9df86)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-28T10:44:13Z
- **提交信息**: refactor(tools): simplify Wan Animate and LTX preprocessing (#1909)

### [a4a611f](https://github.com/ModelTC/LightX2V/commit/a4a611f3e85b239b64527a7a5c3213fff3839074)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-28T10:29:07Z
- **提交信息**: refactor: simplify profiling and core utilities (#1908)

### [bdd746d](https://github.com/ModelTC/LightX2V/commit/bdd746dc7a0410abccbe9fcf294a82bd9092046a)

- **作者**: Musisoul
- **时间**: 2026-12-28T08:14:37Z
- **提交信息**: refactor(configs): group inference presets and launchers by GPU (#1906)

### [c13725f](https://github.com/ModelTC/LightX2V/commit/c13725fe1fb55ca52aaf64a035ea39ce0ceab47c)

- **作者**: Musisoul
- **时间**: 2026-12-28T07:49:51Z
- **提交信息**: refactor(configs): consolidate inference configs and launch scripts (#1905)

Keep default, multi-GPU, and online examples for the selected models.
Remove redundant variants and update scripts and documentation to use
the retained configs.

### [2ba0cd1](https://github.com/ModelTC/LightX2V/commit/2ba0cd1a3744f60900f6052254d6579b28004b10)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-28T07:09:52Z
- **提交信息**: refactor: simplify config, parallelism and video output (#1904)

### [aebebda](https://github.com/ModelTC/LightX2V/commit/aebebda6258be4fde7aaf1f81a816485b1b73c61)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-28T06:29:36Z
- **提交信息**: refactor(tools): simplify weight extraction and LoRA reconstruction (#1903)

### [211e4c5](https://github.com/ModelTC/LightX2V/commit/211e4c5e2decef7d1a98ee8c5156ca38f124620b)

- **作者**: Musisoul
- **时间**: 2026-12-28T03:40:28Z
- **提交信息**: Remove h3 redundant configs (#1892)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-29
**监控日期**: 2026-12-28
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35212
- **最后更新**: 2026-12-29T01:43:37Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: Dhruv Nair, YiYi Xu

## AI分析总结

## 一、主要更新类型

- **功能增强 + 文档与代码风格修复**：以 CLI 子命令 `diffusers serve` 的后续完善为主，辅以文档清理、测试补充和 docstring 风格修正。

## 二、关键变更点及其与项目整体方向的关系

- **`diffusers serve` 功能落地与完善（#15712）**：CLI 现在能够根据 GMS（workflow manifest）清单，只服务其中被支持的任务子集，而不是完整清单。这体现了 diffusers 正在从"纯 Python 库"向"提供端到端推理/服务化工具链"的方向演进，与 Hugging Face 生态中 `transformers serve` 等工具的体验对齐。
- **对派生任务（derived workflow tasks）的 `prompt` 参数支持**：新增测试覆盖说明工作流任务可以继承并复用基础任务的提示词配置，增强了 manifest 工作流系统的灵活性和可组合性。
- **文档清理与 docstring 风格修复（#15749）**：属于常规质量维护，保证 CLI 模块的文档与代码风格统一，符合项目对可读性和贡献规范的一贯要求。

## 三、对项目的影响和潜在意义

- 用户可以通过一条命令，从 GMS manifest 中快速拉起受支持的扩散模型服务，降低部署门槛。
- "只服务受支持子集"的设计为未来渐进式扩展新模型/任务类型留出了空间，避免因个别任务不支持而阻塞整体服务。
- 文档与风格修复虽小，但有助于新贡献者理解和使用 CLI，间接提升社区协作效率。

## 四、值得关注的技术点

- **Manifest 驱动的服务编排**：manifest 描述工作流、任务及其依赖，serve 命令按能力过滤后执行，是一种声明式的任务调度思路。
- **任务继承机制**：derived workflow tasks 复用基础任务的 `prompt`，说明系统在建模任务间存在继承/派生关系，后续可能扩展到更多共享参数。
- **服务化的边界设计**：明确"支持的子集"意味着存在能力注册表，值得关注其扩展新模型时的接入方式。

## 五、基于项目背景对发展的影响

README 表明 diffusers 是 Hugging Face 的核心扩散模型库，Apache 2.0 开源。这些提交表明项目正把重点从模型算法实现扩展到**工程化交付**：通过 CLI 提供标准化的 manifest 驱动服务，配合文档和测试的持续打磨，diffusers 正逐步具备可运维、可扩展的推理服务能力，有助于在生产场景中替代手写推理脚本，巩固其作为扩散模型一站式平台的定位。

## 详细提交记录

### [c15a6b0](https://github.com/huggingface/diffusers/commit/c15a6b0ebf732d8e2aa43784943769f1b8b14670)

- **作者**: YiYi Xu
- **时间**: 2026-12-28T18:49:37Z
- **提交信息**: fix style (#15749)

[CLI] fix docstring style in serve/manifest.py

### [487cf63](https://github.com/huggingface/diffusers/commit/487cf6385ccf61d2bd0d957129084f4106fe4b14)

- **作者**: Dhruv Nair
- **时间**: 2026-12-28T09:09:17Z
- **提交信息**: [CLI] `diffusers serve` follow ups (#15712)

* [CLI] Serve the supported subset of a GMS manifest in `diffusers serve`

* [docs] Clean up docs

* [tests] Add a test for `prompt` on derived workflow tasks

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-29
**监控日期**: 2026-12-28
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40284
- **最后更新**: 2026-12-29T04:01:49Z

## 提交统计

- **昨日提交总数**: 117
- **提交者数量**: 71
- **主要提交者**: Avi Fenesh, YAMY, dorado269

## AI分析总结

# sgl-project/sglang 昨日 117 个提交合并分析

## 一、主要更新类型
昨日提交以性能优化与 Bug 修复并重，二者合计约占七成，其余为功能新增、重构、文档与 CI 更新。整体节奏是先稳固正确性、再压榨性能，修复与优化几乎覆盖项目全部核心子系统。

## 二、关键变更
- **投机解码（EAGLE/DSpark/MTP）为贯穿两批的主线**：将 DraftWorker 辅助逻辑扁平化到 ModelRunner、提取纯函数便于测试；纯 DP attention 下只交换 draft top-1 而非全词表 logits；post-verify CUDA Graph 键上限提升至 256 并采用"高水位预留 + 失败回退 64"的动态管理；GC 移出图捕获路径；PP prefill 提前异步搬运 draft 行。
- **分布式与 KV 缓存深化**：恢复 NCCL 为 PP 默认传输后端，为 copy engine 标志位写入补充内存栅栏；hicache 暴露 Mooncake TP 布局、DSA 分层路由门控、unified_cache 预取边界修复；KV 配置器统一、scheduler 两阶段回退简化、PD 分离解码准入控制。
- **sglang-processor 模块成型**：新增严格 Jinja 渲染器、工具 JSON Schema 校验、模板与 BOS 处理对齐，推动请求预处理标准化。
- **多硬件生态扩张**：NPU（昇腾 GLM-5.4 教程、OCR 与块验证）、AMD（GDN、gfx950、ROCm）、Intel（XPU MLA 长上下文并行）、CPU 优化齐头并进。
- **量化与多模态**：MXFP8、W4A16_NVFP4、MXFP4 修复扩大可服务模型范围，diffusion、Step3VL、OCR 等多模态持续投入。

## 三、项目影响
短期看，PP 传输修正、CUDA Graph 捕获与 GC 冲突修复、GPU 挂死时 CI 快速失败，显著降低大规模部署的静默故障与开发风险；GB300 微基准中 post-verify 段耗时降低 5–48%，分布式 argmax 大幅减少 draft 阶段通信。中期看，processor 模块、WeightDaemon 状态校验、配置注册表迁移与遗留代码清理为工程化与可测试性打底。整体上，SGLang 正从"单点加速"转向"系统性优化"，巩固其作为主流 LLM 与多模态推理引擎的生产级竞争力。

## 四、值得关注的技术点
- **CUDA 内存模型**：`cuMemsetD32Async` 缺少跨 GPU 读者栅栏，改用 `cuStreamWriteValue32` 后再拷贝到邻居标志位，是教科书级并发正确性修复。
- **分布式 argmax**：分片 top-1 交换合并、平局取最小 token，是词表分片下的优雅解法。
- **图内状态刷新**：GDN 在 CUDA Graph 内更新解码状态与检查点索引，mem_cache 跳过非活跃检查点。
- **内核级调优**：Triton MoE 投影配置、`softcap_row_argmax(split_rows=True)`、PDL 触发调优、CuTeDSL AOT 缓存、FP8 UE8M0 分组权重量化 in-place 分批重化。
- **AI 辅助开发规模化**：多条提交由 Claude、Devin、Codex、Cursor 等代理协作完成，反映项目已成熟采用 AI 结对编程流程。

结合 README 中"LLM 与多模态模型快速推理"的定位，这批提交在兑现性能承诺的同时，通过密集修复、重构与文档更新兼顾可部署性与开发者体验，推动 SGLang 从单一 NVIDIA 推理引擎向通用推理平台演进。

## 详细提交记录

### [7d214fd](https://github.com/sgl-project/sglang/commit/7d214fd5b64bb2d28a4f80f5f50b6a261020fe2c)

- **作者**: Avi Fenesh
- **时间**: 2026-12-28T23:52:58Z
- **提交信息**: [Fix] quantization: Serve MXFP8 linears below FlashInfer's CUTLASS minimum (#55454)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [c804d35](https://github.com/sgl-project/sglang/commit/c804d356646ac0c9424be2f0027f43802104372b)

- **作者**: Michael
- **时间**: 2026-12-28T23:34:44Z
- **提交信息**: [Fix] [AMD] gdn: Use the fused Q/K/V prepare in captured prefill too (#62249)

### [b519a9c](https://github.com/sgl-project/sglang/commit/b519a9c00d5a0017e851a59343c15e5ab2ea5cb7)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-28T23:28:25Z
- **提交信息**: [Feat] sgl-router: Add GLM-5.4 routing, VLM rendering, and multi-node KV-event support (#61202)

Co-authored-by: Shijin Zhang <75300765+Dovis01@users.noreply.github.com>
Co-authored-by: Wangyuane <352776470+Wangyuaneee123@users.noreply.github.com>
Co-authored-by: yz-wqf <qingfu.wei@radixark.ai>
Co-authored-by: Chunan Zeng <zcnrex@gmail.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>
Co-authored-by: Shuwen Wang <47200617+alphabetc1@users.noreply.github.com>
Co-authored-by: Liangsheng Yin <lsyincs@gmail.com>
Co-authored-by: Cheng Wan <54331508+ch-wan@users.noreply.github.com>
Co-authored-by: Vineel Bhat <vineel.bhat@modal.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [247f473](https://github.com/sgl-project/sglang/commit/247f473d05860d20ad8d588103a5eaba6a3a6827)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-28T23:13:57Z
- **提交信息**: [Feat] hicache: expose hybrid Mooncake TP layouts and reuse DSA index pages (#61874)

### [d13945b](https://github.com/sgl-project/sglang/commit/d13945b5875cd5d253fa3061b76fd200eebf7a76)

- **作者**: David Xu
- **时间**: 2026-12-28T22:32:20Z
- **提交信息**: [Fix] disaggregation: Gate DSA cache-layer-split KV routing on CP-TP group sharing (#61633)

### [82d5b6d](https://github.com/sgl-project/sglang/commit/82d5b6d34d2abfa2c01f14451148cf29e6f3af43)

- **作者**: ihc童鞋@提不起劲
- **时间**: 2026-12-28T22:30:02Z
- **提交信息**: [Fix] kimi-k3: Keep streaming tool calls past malformed XTML (#50282)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [e4b39fd](https://github.com/sgl-project/sglang/commit/e4b39fd65278999ccd531ff0da619e78e0cbb6f1)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T22:24:36Z
- **提交信息**: [Refactor] speculative: Extract EAGLE pure helpers for direct tests and drop weak cases (#62476)

### [8692c7b](https://github.com/sgl-project/sglang/commit/8692c7b5fec308291ab85d963b87f49233bd8d64)

- **作者**: dengyx21
- **时间**: 2026-12-28T22:23:10Z
- **提交信息**: [Feat] sglang-processor: Add strict JinjaTemplate renderer, ModelReasoningHooks, and end-to-end assistant thinking parts (#59028)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [4a6b767](https://github.com/sgl-project/sglang/commit/4a6b76714961a6730a99d2a4de00ed1992658cfe)

- **作者**: 王金旭
- **时间**: 2026-12-28T21:53:04Z
- **提交信息**: [Perf] pd: Enable async EAGLE draft D2H on PP local-result prefill path (#60032)

The last stage of a pipeline-parallel PD prefill that keeps its own result now copies the EAGLE draft rows to the host ahead of time, together with the sampled ids, as the output-ring path already does. Before, processing the result copied them synchronously.

### [57d8c39](https://github.com/sgl-project/sglang/commit/57d8c39130693c3fbe6629e48fea6358254fd186)

- **作者**: dengyx21
- **时间**: 2026-12-28T21:35:50Z
- **提交信息**: [Fix] sglang-processor: Check unrepresentable numbers once post-normalization across model renderers (#62161)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [36ecb38](https://github.com/sgl-project/sglang/commit/36ecb3831211dd948d38fd1091f55cee01457960)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T21:33:52Z
- **提交信息**: [Fix] speculative: Fix EAGLE-family edge cases and clean up post-flatten helpers (#62471)

### [a6ccf3c](https://github.com/sgl-project/sglang/commit/a6ccf3c59f9f95f8c582e2969c3908abd5e21c08)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T21:14:36Z
- **提交信息**: [CI] pr-test: Unify cancel-on-failure jobs into cancel-watchdog (#62266)

### [a4a8b74](https://github.com/sgl-project/sglang/commit/a4a8b747e81bfab6339a72cd7e40dfccb4f3abc9)

- **作者**: Dimitrios Bariamis
- **时间**: 2026-12-28T21:13:36Z
- **提交信息**: [Fix] ministral3: Reduce memory consumption when loading Mistral Medium 3.5 (#25171)

Signed-off-by: Dimitrios Bariamis <12195802+dbari@users.noreply.github.com>
Co-authored-by: Dimitrios Bariamis <12195802+dbari@users.noreply.github.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [76d54c4](https://github.com/sgl-project/sglang/commit/76d54c45b405db9e48ceaea5cb1ab936a957ee68)

- **作者**: QiQiGitH
- **时间**: 2026-12-28T20:54:06Z
- **提交信息**: [Fix] modelopt: support W4A16_NVFP4 dispatch for VocabParallelEmbedding (#62327)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [a1785e5](https://github.com/sgl-project/sglang/commit/a1785e58ecf9d1b4082b06231de4b38ce9a02bb5)

- **作者**: Артем Савкин
- **时间**: 2026-12-28T20:47:16Z
- **提交信息**: [Doc] cookbook: Add measured MAGI-2 recipes for Ascend 950 (#62600)

Signed-off-by: OrangeRedeng <sae.20@bk.ru>

### [7ed7e5a](https://github.com/sgl-project/sglang/commit/7ed7e5a157399f39ddf21ad27c220000065e0332)

- **作者**: Joe
- **时间**: 2026-12-28T20:25:28Z
- **提交信息**: [Fix] sampling: Handle all-empty grammar rows (#54810)

Co-authored-by: Devashish Lal <devashish.lal@radixark.ai>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [6952a81](https://github.com/sgl-project/sglang/commit/6952a812bf9ce59393a876c8448381ecf49fef98)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T20:17:09Z
- **提交信息**: [Refactor] speculative: Flatten EAGLE DraftWorker helpers onto ModelRunners (#62448)

### [fae055c](https://github.com/sgl-project/sglang/commit/fae055c434647c5da2e1172e631e94251e1dbe73)

- **作者**: Richard Wang
- **时间**: 2026-12-28T19:35:00Z
- **提交信息**: [Doc] docs: Redesign mobile preview, Safari layout, and Diffusion builder (#61674)

Co-authored-by: Zijie Xia <zijie.xia@radixark.ai>

### [21648df](https://github.com/sgl-project/sglang/commit/21648df5a9561fe088d68bcde2e5eafcd05fc198)

- **作者**: YAMY
- **时间**: 2026-12-28T17:44:31Z
- **提交信息**: [Fix] kv_canary: Repair the #25015 self-test broken by #42739 (#62577)

test_self_e2e_pr_25015.py undoes #25015 inside its own server, to check that the
KV canary catches the bug, and finds the code to undo by matching source lines.
#42739 added a second branch to draft_forward with the same two lines, and the
patcher rejects a match that occurs twice. Match the new branch first, with the
line that follows it, so the existing edit has one match again. #25015 itself is
unchanged, and so is every serving path.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [dcc4eff](https://github.com/sgl-project/sglang/commit/dcc4eff476e6f0c4955eed7b20a47fb36b1a06ae)

- **作者**: WenhaoZhang
- **时间**: 2026-12-28T17:28:01Z
- **提交信息**: [Doc] cookbook: Add a single-GPU BF16 recipe for MAGI-2 (#62575)

Signed-off-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>

### [c50c3a8](https://github.com/sgl-project/sglang/commit/c50c3a8bc3bdc7b01ddc9f12ca2068ec7a7a30e9)

- **作者**: WenhaoZhang
- **时间**: 2026-12-28T16:56:47Z
- **提交信息**: [Doc] cookbook: Add MAGI-2 deployment recipes (#62569)

### [efa5d5e](https://github.com/sgl-project/sglang/commit/efa5d5e31abca93697975ffa58bfcc477d9b084b)

- **作者**: YAMY
- **时间**: 2026-12-28T16:49:56Z
- **提交信息**: [Fix] pp: Fence the copy engine's flag writes (#62565)

The PP copy-engine transport set the flag that tells the next stage its data is
staged with cuMemsetD32Async. The CUDA documentation gives that call no fence for
a reader on another GPU, so a stage could see the flag before the data and compute
on stale hidden states without an error. No mismatch has been seen.

Each stream now writes the message number to a word on its own GPU with
cuStreamWriteValue32, which fences the stream's earlier writes, and copies that
word to the neighbour's flag, as NCCL's copy-engine collectives do. Both flags
change, on the same node and across nodes. Servers on NCCL, the default, run none
of this code.

Co-authored-by: nvjullin <194325992+nvjullin@users.noreply.github.com>
Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [b76aad3](https://github.com/sgl-project/sglang/commit/b76aad3ec641aa5146c8bdc84e14c311d7cc5b01)

- **作者**: YAMY
- **时间**: 2026-12-28T16:32:42Z
- **提交信息**: [Fix] pp: Make NCCL the default PP transport again (#62281)

`--pp-transport-backend auto` selects NCCL again for the hidden states passed
between pipeline stages. #56649 had made it select copy engines on a PD prefill
server where they can run.

Two reasons. The copy-engine transport signals the next stage with
cuMemsetD32Async, and the driver documentation does not promise that a stage
polling the flag sees the data staged before it. No mismatch has been seen, but a
failure would be silent; a separate change will fence the flag. It is also not
free: Qwen4-35B-A3B loses about 1% on 4K prompts on H200 and H100, and with 4
stages of one GPU the staging buffer takes 0.6% to 2.5% of the KV cache.

`copy_engine` asks for the transport under the same conditions as before. A server
that asks for it and cannot have it logs a warning with the reason and uses NCCL.
With `auto` or `nccl` nothing of the copy engine is set up. What the default gives
up is the copy engine's gain on long prompts: 8% to 12% higher Qwen3-8B prefill
throughput on 32K prompts (4 stages of one GPU, GB300, B300, H200).

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [0fa8dd9](https://github.com/sgl-project/sglang/commit/0fa8dd9d11e0042beefa618d802f383151a270b9)

- **作者**: Simon Yu
- **时间**: 2026-12-28T16:08:12Z
- **提交信息**: [Perf] [SM90] ergo: optimize 1.1T MXFP4 inference (Humming W4A16 MoE + SM90 fused norm) (#57844)

Co-authored-by: uchilok <uchilok@meituan.com>
Co-authored-by: BBuf <1182563586@qq.com>

### [c986253](https://github.com/sgl-project/sglang/commit/c986253d154ce5ef53346d18f13163242b45aa61)

- **作者**: jain-ria
- **时间**: 2026-12-28T15:03:43Z
- **提交信息**: [Feat] rust-server: grpc.health.v1 inference and liveness services covering every DP rank on the node (#45249)

Signed-off-by: jain-ria <riajain@NVIDIA.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [2afc2d5](https://github.com/sgl-project/sglang/commit/2afc2d555731b1acc7a320aac1ed046d6cd23b51)

- **作者**: Anupa Sajikumar
- **时间**: 2026-12-28T14:50:45Z
- **提交信息**: [Feat] [Intel] attention: Long-context decode context parallelism for MLA on Intel XPU (#54971)

Co-authored-by: Siju Samuel <siju.samuel@intel.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [64ce2a0](https://github.com/sgl-project/sglang/commit/64ce2a0bd41a92f3b4459ccde157f6d05c4a314b)

- **作者**: Meng, Hengyu
- **时间**: 2026-12-28T14:29:39Z
- **提交信息**: [Feat] xpu: Consolidate simple XPU enablements (#60285)

Co-authored-by: Siju Samuel <siju.samuel@intel.com>
Co-authored-by: adithyaarvind999 <adithya.arvind@intel.com>
Co-authored-by: Amrutha M <amrutha.m@intel.com>
Co-authored-by: Xiang, Karen <karen.xiang@intel.com>
Co-authored-by: Damon1934 <371642488+Damon1934@users.noreply.github.com>

### [32ebd07](https://github.com/sgl-project/sglang/commit/32ebd0747971d8a807d61e31b80baec11c1c4337)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-28T14:11:01Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches (InferenceX main 3aaeaa10, 8 overlays, GLM-5.4) (#62515)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [984bf77](https://github.com/sgl-project/sglang/commit/984bf77625e21f1aa0598a9905fb24c4f0a6e8f6)

- **作者**: Ziru
- **时间**: 2026-12-28T13:51:57Z
- **提交信息**: [Perf] [CPU] optimize: Performance Optimization of Phi-4-multimodal-instruct on CPU (#51706)

Co-authored-by: Niu Ziru <niuziru@a4bf018d3341.jf.intel.com>

### [c187644](https://github.com/sgl-project/sglang/commit/c187644feb27a4e5eb401a4596ac7ea24cd1973f)

- **作者**: 黄孝君
- **时间**: 2026-12-28T13:44:48Z
- **提交信息**: [CI] [NPU] deepinfer: Install DeepInfer dependencies in Docker and CI (#62375)

Co-authored-by: huangxiaojun15 <huangxiaojun15@users.noreply.github.com>

### [00ee9ce](https://github.com/sgl-project/sglang/commit/00ee9ce2e99a87abea712d3f6aee2a3b69ef7f6d)

- **作者**: Shunkangz
- **时间**: 2026-12-28T13:38:34Z
- **提交信息**: [Feat] WeightDaemon: final state validator (#61823)

### [fa285e3](https://github.com/sgl-project/sglang/commit/fa285e323cafe58a0f199edc4d0e8dd4f1a44a00)

- **作者**: lihaoming45
- **时间**: 2026-12-28T13:30:14Z
- **提交信息**: [Perf] [NPU] dspark: Fold static verify acceptance and KV commit under attention DP (#60763)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [d0cb4ea](https://github.com/sgl-project/sglang/commit/d0cb4ea1a75696636a6eee6dd82de1d9a8d4a4d6)

- **作者**: Wookje Han
- **时间**: 2026-12-28T13:17:22Z
- **提交信息**: [Perf] [NVIDIA] muse-spark: Hoist independent loads and tune PDL triggers across decode kernels (#57362)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [e605cff](https://github.com/sgl-project/sglang/commit/e605cff872aeba4241884b5c10ac0b914c0dc298)

- **作者**: pllimax
- **时间**: 2026-12-28T13:03:46Z
- **提交信息**: [Test] [NPU] glm5.3-flash: align the GPQA baseline and sampling with the vLLM Ascend A3 reference (#62486)

### [243d8c3](https://github.com/sgl-project/sglang/commit/243d8c30b2730d9bdda64cafd635c58a915aeec7)

- **作者**: AndyLi429
- **时间**: 2026-12-28T12:30:36Z
- **提交信息**: [Fix] distributed: Migrate remaining SRT reduce-scatter calls (#54363)

Co-authored-by: AndyLi429 <AndyLi429@noreply.gitcode.com>

### [0302d6a](https://github.com/sgl-project/sglang/commit/0302d6a3b91c551682d2db21ed98b19d098bff95)

- **作者**: Yihao Liang
- **时间**: 2026-12-28T12:15:42Z
- **提交信息**: [Perf] unlimited_ocr_v2: Pack attention projections, trim DASH metadata and graph the vision encoder (#61097)

Co-authored-by: yihao-liang <yihao-liang@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [d853bb7](https://github.com/sgl-project/sglang/commit/d853bb7ecede0c539ec92db8cf2ebc09016ffea6)

- **作者**: Yihao Liang
- **时间**: 2026-12-28T12:15:24Z
- **提交信息**: [Perf] deepseek_ocr: Replay the OCR-2 vision encoder from CUDA graphs and ship pixels as uint8 (#61019)

Co-authored-by: yihao-liang <yihao-liang@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [c4e9d3a](https://github.com/sgl-project/sglang/commit/c4e9d3a9e823400d0f5d0f89bc0a79da698b2efe)

- **作者**: dryu-nv
- **时间**: 2026-12-28T12:04:26Z
- **提交信息**: [Fix] multimodal: Reject unsupported videos in Step3VLImageProcessor (#62021)

### [b412ced](https://github.com/sgl-project/sglang/commit/b412ced8eeed01721fcb5ef793087322a4d6c50f)

- **作者**: akhilg-nv
- **时间**: 2026-12-28T12:04:05Z
- **提交信息**: [Perf] kernels: Raise _verify_combine_stage2 num_warps from 1 to 8 (#62131)

Co-authored-by: Claude <noreply@anthropic.com>

### [4a4adc9](https://github.com/sgl-project/sglang/commit/4a4adc9fcc596702b1388031481916ab63adebde)

- **作者**: ashwini rathi
- **时间**: 2026-12-28T12:02:20Z
- **提交信息**: [Fix] [Intel] deepseek_v4: Disable the FP8 wo_a GEMM on XPU (#62437)

Co-authored-by: Zhang, Jerry <jerry.zhang@intel.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [f75d795](https://github.com/sgl-project/sglang/commit/f75d7955e1716dc37bbe651d8a6be8ab0ce664c6)

- **作者**: em-dreyer
- **时间**: 2026-12-28T12:02:10Z
- **提交信息**: [Test] prefill: Raise URM reward score tolerance to 0.05 (#60618)

### [0469ec2](https://github.com/sgl-project/sglang/commit/0469ec2727daf49a325760b750b8ed1fb2c744b5)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-28T12:01:59Z
- **提交信息**: [Fix] model-loader: Guard remote_instance NCCL loading via /weights_checker per-TP param digests (#60235)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [d59102f](https://github.com/sgl-project/sglang/commit/d59102f4accc97c3e253474c9940c5bc5f517ad7)

- **作者**: Cao-Xing-Yu
- **时间**: 2026-12-28T12:01:47Z
- **提交信息**: [Fix] glm45: mask <|observation|> during strict thinking (#53507)

Co-authored-by: caoxingyu-cmi <caoxingyu@cmi.chinamobile.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4cd736d](https://github.com/sgl-project/sglang/commit/4cd736dd32292dd3a01d4122c722bb455ac1b518)

- **作者**: dini-decagon
- **时间**: 2026-12-28T12:01:36Z
- **提交信息**: [Perf] [NVIDIA] inkling2: Persist CuTeDSL kernels in SGLANG_CUTE_AOT_CACHE_DIR (#57622)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>

### [cf8948d](https://github.com/sgl-project/sglang/commit/cf8948d6016670df39f899e5a9fa3e4604805932)

- **作者**: Mick
- **时间**: 2026-12-28T12:01:25Z
- **提交信息**: [Feat] diffusion: Build worker residency reports and rank post-request hints (#59205)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2918f12](https://github.com/sgl-project/sglang/commit/2918f124b2891a0d1129767f65d53bb09c5b6aef)

- **作者**: hachimitu-6221
- **时间**: 2026-12-28T12:01:13Z
- **提交信息**: [Fix] attention: avoid gridY overflow in dllm_kv_pack (#58611)

Co-authored-by: hachimitu-6221 <245833544+hachimitu-6221@users.noreply.github.com>
Co-authored-by: alioth <2178078908@qq.com>

### [4517045](https://github.com/sgl-project/sglang/commit/4517045cf0ce9101d1e0a7a676f609142bcb3cad)

- **作者**: LeiYang
- **时间**: 2026-12-28T12:01:02Z
- **提交信息**: [Perf] [NVIDIA] moe: Tune BF16 Triton MoE for Qwen3-30B-A3B on RTX PRO 5000 72GB (#61435)

Co-authored-by: Yang LEI2 <yang.lei2@nio.com>

### [69b0a7e](https://github.com/sgl-project/sglang/commit/69b0a7ee7e737fc2672b1a2a64707bd9b9939a8c)

- **作者**: dryu-nv
- **时间**: 2026-12-28T11:52:17Z
- **提交信息**: [Fix] multimodal: Honor add_special_tokens in Step3VLProcessor (#62234)

Co-authored-by: Donghan Ryu <196259677+dryu-nv@users.noreply.github.com>

### [3177c28](https://github.com/sgl-project/sglang/commit/3177c28e150eddf15939f1b149b51aa80c567719)

- **作者**: dryu-nv
- **时间**: 2026-12-28T11:51:47Z
- **提交信息**: [Fix] nemotron-decision: Respect the candidate budget in packed reads (#62255)

Co-authored-by: Donghan Ryu <196259677+dryu-nv@users.noreply.github.com>

### [b69cff5](https://github.com/sgl-project/sglang/commit/b69cff5ba69b53dc99ae18824bbf1236fd95347a)

- **作者**: Evan Kriminger
- **时间**: 2026-12-28T11:49:17Z
- **提交信息**: [Fix] unified_cache: Respect the window replay boundary in external prefetch (#59473)

Signed-off-by: Evan Kriminger <ekriminger@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [a5da78f](https://github.com/sgl-project/sglang/commit/a5da78f91a7e203bc2b2e98232d8f9c131557511)

- **作者**: Cheng Wan
- **时间**: 2026-12-28T11:43:44Z
- **提交信息**: [Perf] gdn: Refresh unified decode state and checkpoint indices inside CUDA graphs (#60389)

### [e83c772](https://github.com/sgl-project/sglang/commit/e83c772cbd56ce11c365cc917fc8a59d67b75935)

- **作者**: Cheng Wan
- **时间**: 2026-12-28T11:43:09Z
- **提交信息**: [Perf] mem_cache: Skip inactive decode checkpoints and streamline state write tracking (#60386)

### [89bc68f](https://github.com/sgl-project/sglang/commit/89bc68f1ddce134674d312a5d317efc56d91774e)

- **作者**: pllimax
- **时间**: 2026-12-28T11:24:08Z
- **提交信息**: [Fix] [NPU] unit-test: Set modelslim_cache_layout on mock runner (#62451)

### [34b66b9](https://github.com/sgl-project/sglang/commit/34b66b97824235f180cb9fc7fb9b436d7f63b747)

- **作者**: JIANGBOFENG
- **时间**: 2026-12-28T11:17:34Z
- **提交信息**: [Perf] [NVIDIA] moe: Tune small-M Triton MoE up-projection configs for H200 (#58336)

### [77f0a90](https://github.com/sgl-project/sglang/commit/77f0a90153afcded1083401b527b97b79da478ff)

- **作者**: chaijiacheng888
- **时间**: 2026-12-28T11:15:12Z
- **提交信息**: [Feat] [NPU] unlimited-ocr: Support Unlimited-OCR reference sliding windows on Ascend (#49522)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [1340ab9](https://github.com/sgl-project/sglang/commit/1340ab9284c2d70e4dcca9612a6f2bfcdcc8c4da)

- **作者**: Johnson
- **时间**: 2026-12-28T10:46:26Z
- **提交信息**: [Perf] [NVIDIA] mamba: Fill the GPU in the LFM3 gated conv prefill kernel (#60623)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>

### [f9e4812](https://github.com/sgl-project/sglang/commit/f9e4812cc32f509cd3fe09362424fb29a6eec8eb)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-28T10:41:59Z
- **提交信息**: [Doc] agents: Add simplify-pr skill for pre-PR code simplification (#62462)

### [eefd336](https://github.com/sgl-project/sglang/commit/eefd3368f5a670e2969a9718e2662d49308f0314)

- **作者**: dengyx21
- **时间**: 2026-12-28T10:25:29Z
- **提交信息**: [Feat] sglang-processor: Align legacy templates, BOS handling, named chat templates, and selection parity (#59020)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [8998452](https://github.com/sgl-project/sglang/commit/8998452f67ffba3496d4330f5c2ab532122fd005)

- **作者**: dengyx21
- **时间**: 2026-12-28T09:33:12Z
- **提交信息**: [Feat] sglang-processor: Add Draft 2020-12 tool JSON Schema and shared tool_choice validation (#59026)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [cc439eb](https://github.com/sgl-project/sglang/commit/cc439ebcc54601a9736f55cacc9d4e1f58faf8ba)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T09:17:23Z
- **提交信息**: [CI] pr-gate: Move pr-test-sgl-processor to pull_request_target (#62441)

### [2b9bb09](https://github.com/sgl-project/sglang/commit/2b9bb09cff94382bc54706a8a9db4c4589f80730)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-28T09:00:27Z
- **提交信息**: [Fix] ci: Fail fast when nvidia-smi hangs on a wedged GPU host (#60122)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [76f7139](https://github.com/sgl-project/sglang/commit/76f71396f8a75515fc74f56755cea3afc165063f)

- **作者**: Qfwfq
- **时间**: 2026-12-28T08:58:36Z
- **提交信息**: [Fix] tracing: Close filtered thread spans at explicit completion (#58512)

Signed-off-by: Wyatt Jia <wellschuan@gmail.com>

### [0fc4bb2](https://github.com/sgl-project/sglang/commit/0fc4bb2ce299970c7e1c01de1a292925d919fd08)

- **作者**: YAMY
- **时间**: 2026-12-28T08:54:46Z
- **提交信息**: [Perf] speculative: Exchange only the greedy draft's top-1 over vocab shards under pure DP attention (#42739)

With pure attention DP and a TP-sharded LM head, every greedy draft step exchanged full-vocabulary logits only to take one argmax. The captured draft forwards now keep the logits on this rank's vocab shard and exchange the per-row (max, index) pair instead.

- `distributed_argmax` in `vocab_exchange.py` takes the shard top-1 and merges the ranks' pairs; ties take the lowest token.
- `LogitsProcessor.draft_vocab_layout` and `EagleDraftWorker._enable_vocab_shard_draft` select it automatically for top-1 drafts under pure DP attention on CUDA. All other drafts keep the stock gather. No new flag.
- `softcap_row_argmax(split_rows=True)` spreads a draft's few rows over CTAs. Target verify on CUDA is unchanged.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [49013e7](https://github.com/sgl-project/sglang/commit/49013e77ad6f6f29c46734a68ed32ee98337390b)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T08:54:03Z
- **提交信息**: [Refactor] configs: Move draft model rewrites to draft_model_config registry (#62376)

### [059aeb3](https://github.com/sgl-project/sglang/commit/059aeb36e9656f7d3083ee73fe9dfb1d2d36f961)

- **作者**: dryu-nv
- **时间**: 2026-12-28T08:53:36Z
- **提交信息**: [Doc] nemotron-decision: Correct option and shared-read limits (#62253)

Co-authored-by: Donghan Ryu <196259677+dryu-nv@users.noreply.github.com>

### [489bf2a](https://github.com/sgl-project/sglang/commit/489bf2a0d4e2a4c6485496d4d52fb2f9da096103)

- **作者**: dengyx21
- **时间**: 2026-12-28T08:44:37Z
- **提交信息**: [Feat] sglang-processor: Align reasoning start-state detection and streaming think detectors (#59022)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [2eba95d](https://github.com/sgl-project/sglang/commit/2eba95dd766ff17baba1242a9027044d929c13aa)

- **作者**: ybyang
- **时间**: 2026-12-28T08:33:15Z
- **提交信息**: [Feat] router: Serve client tool search on /v1/responses (#62359)

Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [f6e4f16](https://github.com/sgl-project/sglang/commit/f6e4f16c06b3f82c3241b278c2f640d66efc0267)

- **作者**: dengyx21
- **时间**: 2026-12-28T08:25:42Z
- **提交信息**: [Feat] sglang-processor: Consolidate chat protocol validation and reasoning effort normalization (#59025)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [28effd0](https://github.com/sgl-project/sglang/commit/28effd0dd8e52b5670fbfeda7883412fe3a3709a)

- **作者**: Ziru
- **时间**: 2026-12-28T08:24:41Z
- **提交信息**: [Doc] [Intel] docs: Update the XPU&CPU Docker version to v1.0.1 (#62399)

Co-authored-by: Niu Ziru <niuziru@a4bf018d3341.jf.intel.com>

### [87c3d91](https://github.com/sgl-project/sglang/commit/87c3d9103ca9e90efd28232bd8c1bda038586404)

- **作者**: PuppyLu
- **时间**: 2026-12-28T08:13:04Z
- **提交信息**: [Fix] diffusion: support Cache-DiT under hybrid TP x SP x CFG parallelism (#55840)

### [0863e98](https://github.com/sgl-project/sglang/commit/0863e98bf0ca2cba51f7e0b3131c062fff4f1241)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T08:12:16Z
- **提交信息**: [Refactor] scheduler: Rename draft_worker to spec_worker and drop model_worker alias (#62378)

### [6cc727d](https://github.com/sgl-project/sglang/commit/6cc727d59eda6e1cd8046c70ef11260424fcd902)

- **作者**: 黄孝君
- **时间**: 2026-12-28T08:10:41Z
- **提交信息**: [CI] [NPU] docker: Bump SGLANG_KERNEL_NPU_TAG to 2026.12.0.post11 (#62273)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [086bb7e](https://github.com/sgl-project/sglang/commit/086bb7e050457d96ea1ebe2a423c9f95b8198290)

- **作者**: wutao
- **时间**: 2026-12-28T08:05:57Z
- **提交信息**: [Perf] [NPU] qwen3.8-27b: Optimize attention and MTP prefill (#55497)

### [92da550](https://github.com/sgl-project/sglang/commit/92da5504ce933cd560bc1cde9444985a6b5ac5bb)

- **作者**: Pedram Ghazi
- **时间**: 2026-12-28T07:53:57Z
- **提交信息**: [Perf] [AMD] deepseek-v4.1: All-gather the owned Engram rows instead of the int32 all-reduce (#42502)

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [5927fbc](https://github.com/sgl-project/sglang/commit/5927fbcc07433145c6d67d4d0495965502ebacb8)

- **作者**: dorado269
- **时间**: 2026-12-28T07:53:06Z
- **提交信息**: [Fix] [AMD] offloader: keep is_shuffled on device copies of offloaded weights (#45484)

Signed-off-by: yihou <yihou@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [c23fc90](https://github.com/sgl-project/sglang/commit/c23fc90f0e5c99e05798b6a0a71669e77b7ecde7)

- **作者**: sglang-bot
- **时间**: 2026-12-28T07:28:12Z
- **提交信息**: [Chore] [AMD] monokernels: Pin sgl-amd-mono at 43151273 (#61816)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>
Co-authored-by: Michael 13900043+michaelzhang-ai@users.noreply.github.com

### [fa668c4](https://github.com/sgl-project/sglang/commit/fa668c4513135c972df9fcce97b9b2e2a81e18fc)

- **作者**: Aki Yang
- **时间**: 2026-12-28T07:05:11Z
- **提交信息**: [Perf] dspark: Reuse the SWA commit kernel across batch sizes (#59599)

Signed-off-by: AkiYangDev <331522356+AkiYangDev@users.noreply.github.com>
Co-authored-by: AkiYangDev <331522356+AkiYangDev@users.noreply.github.com>

### [b665732](https://github.com/sgl-project/sglang/commit/b665732fe2d82b10c305bc7df96b435783a7c96a)

- **作者**: Jensen
- **时间**: 2026-12-28T07:04:57Z
- **提交信息**: [Perf] [NPU] dspark: Share the decode graph memory pool between target and draft (#59147)

### [2b84e61](https://github.com/sgl-project/sglang/commit/2b84e61647ca005592b935b36610acf8ef3a540f)

- **作者**: Chunan Zeng
- **时间**: 2026-12-28T07:03:15Z
- **提交信息**: [Perf] [NVIDIA] dsa: Split GLM prefill indexer rows across CUDA TP ranks (#62104)

### [ed85976](https://github.com/sgl-project/sglang/commit/ed85976e59582a868e84c6c5a2d93fe0840c4f8f)

- **作者**: amote-i
- **时间**: 2026-12-28T06:50:08Z
- **提交信息**: [Doc] [NPU] docs: refresh npu best practices and other docs (#62268)

### [b1b484d](https://github.com/sgl-project/sglang/commit/b1b484db27de2bfe5739a5e7ed642b3e77af6465)

- **作者**: wanerlee
- **时间**: 2026-12-28T06:26:24Z
- **提交信息**: [Doc] [NPU] GLM: Mark the GLM-5.4 Ascend tutorial as NEW (#62280)

Co-authored-by: Codex <codex@localhost>

### [f89fe6e](https://github.com/sgl-project/sglang/commit/f89fe6e9ce0425ba7a7b547abce43ccde9b79fd3)

- **作者**: huangtingwei
- **时间**: 2026-12-28T06:18:34Z
- **提交信息**: [Perf] hisparse: Copy speculative misses in host-address order (#56712)

Signed-off-by: huangtingwei <141888744+huangtingwei9988@users.noreply.github.com>

### [080b673](https://github.com/sgl-project/sglang/commit/080b673cc22dc2c011ae602641749de94bacef68)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T06:10:12Z
- **提交信息**: [Refactor] spec: Hold draft `ModelRunner`s directly in spec workers (#62326)

### [c643306](https://github.com/sgl-project/sglang/commit/c6433069ed5c4fa2f2318b3315dd35d45dec2201)

- **作者**: 黄云龙
- **时间**: 2026-12-28T05:56:47Z
- **提交信息**: [Perf] diffusion/quantization: Enable the fused block-FP8 activation quantizer on SM90+ (#61599)

### [5c19ba9](https://github.com/sgl-project/sglang/commit/5c19ba908f825d7dc93b57195643e42b5488329a)

- **作者**: Lee Nau
- **时间**: 2026-12-28T05:38:55Z
- **提交信息**: [CI] diffusion: Dump thread stacks when a unit-suite test hangs (#59430)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [70a6bf1](https://github.com/sgl-project/sglang/commit/70a6bf1404a2a6f266b9b836bad2d7606325c53c)

- **作者**: CrazyCoder
- **时间**: 2026-12-28T05:34:16Z
- **提交信息**: [Fix] quantization: Disable FP8 shared-expert fusion on routed/shared precision mismatch (#57055)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [ff733af](https://github.com/sgl-project/sglang/commit/ff733af56aaf6f583bfedd5123b839a92a0e26e2)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-28T05:31:58Z
- **提交信息**: [Feat] disaggregation: Cap PD decode admission at k running requests with a max-wait guard (#54634)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [da466af](https://github.com/sgl-project/sglang/commit/da466afde28e6feec41191a0a11d1194bb94664b)

- **作者**: Weiliang Liu
- **时间**: 2026-12-28T05:30:28Z
- **提交信息**: [Perf] [NVIDIA] dsv41: Add SM103a Split-K=2 2-CTA DSMEM MXFP8 wo_a_einsum kernel with weight-prefetch PDL (#58721)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [b1308d0](https://github.com/sgl-project/sglang/commit/b1308d0f9a3041b68f1045667a2fa3e9a2e6216b)

- **作者**: Weiliang Liu
- **时间**: 2026-12-28T05:29:09Z
- **提交信息**: [Perf] dspark: Run 5-step Markov and verify accept on NVLink vocab shards (#55187)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [806f5fb](https://github.com/sgl-project/sglang/commit/806f5fbd3c1ef425fb96125fa80bd7fc9dbc1331)

- **作者**: Tianle Wang
- **时间**: 2026-12-28T05:28:05Z
- **提交信息**: [Perf] parser: Render Muse Spark Open and MiniMax-M3.1 chat prompts with Python chat templates, encoded segment by segment (#59570)

Co-authored-by: YC Yen-Ching Tseng <yctseng@amd.com>

### [33d14cf](https://github.com/sgl-project/sglang/commit/33d14cfd8385f79639a6eec48a516f86b32dbd4a)

- **作者**: Shangming Cai
- **时间**: 2026-12-28T05:25:02Z
- **提交信息**: [Fix] deepseek: Close the grammar-gate follow-ups from the thinking-default fix (#62342)

### [af4c3d2](https://github.com/sgl-project/sglang/commit/af4c3d26f42738390520c44829ce39177b8a35b8)

- **作者**: YAMY
- **时间**: 2026-12-28T05:21:36Z
- **提交信息**: [Perf] spec: raise the post-verify graph key bound over a high-water pool reservation (#51057)

The EAGLE post-verify graphs kept at most 64 keys, so a server with
--max-running-requests 128 ran every later batch size eagerly for good. The
bound existed because the shared graph pool never returns segments.

The bound is now 256. Before a capture, the pool reserves one segment for the
key's vocab-wide buffers at the largest decode graph batch, only when that is
larger than any reserved so far. If a capture still grows the pool, the bound
returns to 64 on every TP rank, and the first refused key logs a warning.

eagle_sample applies the top-p and top-k renorms as two calls, so the softmax is
freed before the second one allocates. Batches past the 64th key replay graphs
instead of running eagerly: 5-48% less time in the post-verify section of a
GB300 microbenchmark. There is no end-to-end serving benchmark.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [61cfc61](https://github.com/sgl-project/sglang/commit/61cfc6109f9e3730b3b3c85dbe8da05ad2b9b810)

- **作者**: amd-zhaoan
- **时间**: 2026-12-28T05:00:46Z
- **提交信息**: [Perf] [AMD] dsv4: gfx950 attention-block fast paths and tuned wqkv_a / o_proj GEMMs (#60069)

Co-authored-by: zhaoan12-prc <202579772+zhaoan12-prc@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [6e27d44](https://github.com/sgl-project/sglang/commit/6e27d44747f94ff6a47561960659f2bc3a224f79)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-28T04:49:15Z
- **提交信息**: [Feat] spec: support DSpark MLA, KDA verify trimming, and draft SWA window (#61873)

### [f05437c](https://github.com/sgl-project/sglang/commit/f05437c96284738529c04b314437605b6703d749)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-28T04:49:10Z
- **提交信息**: [Feat] kernels: add Ling CSA FP8 paged MQA and DSpark verify kernels (#61875)

### [2441187](https://github.com/sgl-project/sglang/commit/244118733a259b9cfbf698c8c51f8a64b6ac6809)

- **作者**: CrazyCoder
- **时间**: 2026-12-28T04:31:07Z
- **提交信息**: [Perf] fp8: Requantize grouped UE8M0 weights in-place in bounded batches (#56763)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [dab29da](https://github.com/sgl-project/sglang/commit/dab29da78e0534d06431dd9674e3b69b50809acb)

- **作者**: Vincent Liu
- **时间**: 2026-12-28T04:22:19Z
- **提交信息**: [Fix] kimi_k25: Create the vision time_weight buffer on the model device (#55105)

Co-authored-by: Vincent Liu <liuvincent@fb.com>
Co-authored-by: Devashish Lal <devashish.lal@radixark.ai>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [659aeee](https://github.com/sgl-project/sglang/commit/659aeee4e6d986d33e600f7ffc76bc428b74b2f9)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-28T04:19:59Z
- **提交信息**: [Fix] deepseek-v4.1: Match the grammar gate to the recipe thinking default (#58819)

### [f11783b](https://github.com/sgl-project/sglang/commit/f11783bc22c595f17f639cdb58e0f678e08f1291)

- **作者**: YAMY
- **时间**: 2026-12-28T04:17:06Z
- **提交信息**: [Fix] spec: Keep Python GC out of the EAGLE post-verify graph captures (#61903)

A post-verify graph set that is dropped with captured graphs is only freed by the
cyclic collector. When automatic GC ran inside a later lazy capture, it destroyed
an older CUDAGraph on a capturing stream, which invalidated the capture and
aborted the process. test_eagle_post_verify_graphs.py failed this way on main.

_PostVerifyGraphs._capture now turns automatic GC off for the main and the commit
graph captures and restores the previous state afterwards. It does not collect or
freeze, since the capture runs inside a live server the first time a key appears.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [34cf0c4](https://github.com/sgl-project/sglang/commit/34cf0c427a40f8a41b11bd799537b4306f02529f)

- **作者**: Jiayao Zhang 张嘉瑶
- **时间**: 2026-12-28T04:00:48Z
- **提交信息**: [Perf] diffusion: Fuse RoPE + RMSNorm in Praxis-1 and fix FA4 attention on B200 (#55937)

Co-authored-by: Richard Wang <wangrichard08@gmail.com>

### [38eaf91](https://github.com/sgl-project/sglang/commit/38eaf91baea2efb4d041c064c6c8e7d8f6602972)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T03:55:40Z
- **提交信息**: [Refactor] scheduler: Simplify KV startup stages and two-phase retraction (#62264)

### [4fdbc9a](https://github.com/sgl-project/sglang/commit/4fdbc9ab7a9b8843f7e82a46b7397bbf6f2bc76d)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T03:54:57Z
- **提交信息**: [Refactor] runtime: Remove UOCR decode graph bypass and overlap release (#62301)

### [8eeac6c](https://github.com/sgl-project/sglang/commit/8eeac6c7acfe27cce7ef0d21a69204d1d052ba6c)

- **作者**: Estrella-xx
- **时间**: 2026-12-28T03:46:54Z
- **提交信息**: [Feat] [NPU] speculative: Enable --speculative-use-block-verification on NPU (#44719)

### [f85f186](https://github.com/sgl-project/sglang/commit/f85f18620aab35c025dd3e30c3b9e7d1cbef50c6)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T03:38:25Z
- **提交信息**: [Refactor] scheduler: Remove UOCR shims and async SHM materializer (#62261)

### [131c841](https://github.com/sgl-project/sglang/commit/131c841a002479b44e18df807712ef0e81bafe19)

- **作者**: shiyuan680
- **时间**: 2026-12-28T03:13:27Z
- **提交信息**: [Fix] mem_cache: Allocate DSA compress-tail buffers under the KV memory-saver region (#52538)

Co-authored-by: shiyuan680 <yangcheng104@huawei.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [07f91cf](https://github.com/sgl-project/sglang/commit/07f91cf08e9f54e70c99c66509194acbeef745a4)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-28T02:49:34Z
- **提交信息**: [CI] megakernel: Install HALOps for the E2E tests (#60443)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [9a3e407](https://github.com/sgl-project/sglang/commit/9a3e407e2148804e11591bd18730619b3adb434b)

- **作者**: wanerlee
- **时间**: 2026-12-28T02:19:00Z
- **提交信息**: [Doc] [NPU] GLM: Add GLM-5.4 cookbook recipes for Ascend 950PR and 950DT (#61387)

Co-authored-by: Codex <codex@localhost>

### [c829ca9](https://github.com/sgl-project/sglang/commit/c829ca951233647ca9e1126f9fef8c4d1bc094c8)

- **作者**: wanerlee
- **时间**: 2026-12-28T02:16:21Z
- **提交信息**: [Doc] [NPU] GLM: Add GLM-5.4 deployment tutorial for Ascend 950PR and 950DT (#61384)

Co-authored-by: Codex <codex@localhost>

### [a262836](https://github.com/sgl-project/sglang/commit/a262836f1cf755dacc643eebda3bd3fa035dcd46)

- **作者**: Anupa Sajikumar
- **时间**: 2026-12-28T02:01:50Z
- **提交信息**: [Feat] [Intel] attention: Default XPU MHA attention to intel_xpu (#53283)

### [c071695](https://github.com/sgl-project/sglang/commit/c071695923e3a027270fa4c5f9a68468b473e215)

- **作者**: McZyWu
- **时间**: 2026-12-28T01:49:18Z
- **提交信息**: [Perf] [NPU] attention: Simplify MiniMax sparse prefill and fuse draft KV prefix writes (#60468)

### [64ec631](https://github.com/sgl-project/sglang/commit/64ec631bae9c2dfa255b9036c1545c2e0f1d58f1)

- **作者**: Devashish Lal
- **时间**: 2026-12-28T01:28:43Z
- **提交信息**: [Feat] distributed: Allow platforms to opt into decode context parallelism (#58018)

Signed-off-by: dlal-sgl <devashish.lal@radixark.ai>

### [aa746f8](https://github.com/sgl-project/sglang/commit/aa746f819bff3d35aa8ae5d8555c56e744343c69)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-28T01:22:03Z
- **提交信息**: [Refactor] mem_cache: Unify `kv_cache_configurator` and `pool_configurator` package (#62147)

### [e7984fa](https://github.com/sgl-project/sglang/commit/e7984fa7cf03c605e8c45593bf6fd5d513390424)

- **作者**: Chengze Fan
- **时间**: 2026-12-28T01:20:38Z
- **提交信息**: [Test] [AMD] allreduce: Probe expandable segments once before starting ranks (#62118)

### [38df80a](https://github.com/sgl-project/sglang/commit/38df80ad460bf00124e1045f60e1b542032cfa6d)

- **作者**: Chengze Fan
- **时间**: 2026-12-28T01:12:13Z
- **提交信息**: [Test] [AMD] fixtures: Keep ROCm 7.2 test setup compatible with Python 3.10 (#62116)

### [728e152](https://github.com/sgl-project/sglang/commit/728e152fb564520cd82f9963644d70d5a958a635)

- **作者**: Chengze Fan
- **时间**: 2026-12-28T00:52:14Z
- **提交信息**: [Test] [AMD] dspark: Set the HIP fixture context length (#62119)

### [ad53c99](https://github.com/sgl-project/sglang/commit/ad53c99c1b28b822d22fa0c1cb979443925b0826)

- **作者**: Chengze Fan
- **时间**: 2026-12-28T00:51:56Z
- **提交信息**: [Fix] [AMD] Gluon: Pass the gfx950 scheduling hint only when Triton supports it (#62120)

### [434a590](https://github.com/sgl-project/sglang/commit/434a5904afc10ab038e2ee244b36d3fef81ccac3)

- **作者**: Chengze Fan
- **时间**: 2026-12-28T00:51:06Z
- **提交信息**: [CI] [AMD] router: Rebuild the PD router inside ROCm containers with older glibc (#62122)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-29
**监控日期**: 2026-12-28
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1330
- **最后更新**: 2026-12-29T03:57:21Z

## 提交统计

- **昨日提交总数**: 15
- **提交者数量**: 6
- **主要提交者**: R0CKSTAR, nvsm, HWL668

## AI分析总结

# `vipshop/cache-dit` 昨日提交分析（15 条，1 批）

## 1. 主要更新类型

- **Bug 修复为主**：约 7 条涉及 cache v2、calibrator（DMD）、并行相似度、inference_mode 等正确性问题。
- **CI/流程建设**：3 条围绕 GPU CI 矩阵扩展与 Check Run 状态发布。
- **功能新增**：Kandinsky S2V 1.0 模型支持、MUSA 平台适配、`/run-gpu-ci` 手动工作流。
- **性能优化**：DMD 校准器改用 tall-skinny QR 拟合。
- **文档更新**：栈选择 docstring 修正、runner 迁移指南、v2 RFC 索引。

## 2. 关键变更点与项目方向的关系

- **cache v2 正式化与加固**：#1603 大规模修复 v2 的刷新边界、事务性回滚、auto 预算过滤（P0/P1 问题），#1605 将 v2 相似度归约限定在 CFG 分支组内避免跨分支集体通信，#1609 保证 inference_mode 下重放守卫生效——直接支撑 README 宣称的"Cache + Parallelism"核心能力从 v1 向 v2 平滑演进。
- **CI 可信度**：#1606 在默认矩阵加入 cache_v2/auto_v2 单卡 eager 测试并设置"静默回退 v1 即失败"的强门禁，同时在 PR Checks 列表发布状态；#1599 引入手动 GPU 端到端工作流。这体现了项目对"缓存正确性不可静默降级"的工程承诺。
- **模型覆盖扩展**：Kandinsky S2V 1.0 同时支持 Cache-DiT、Ulysses CP 和 TP，延续多模型、多并行策略的平台化路线。

## 3. 对项目的影响与潜在意义

- v2 路径的健壮性（回滚、刷新、分支内归约、守卫）显著降低生产环境静默出错风险，为 v2 默认化铺路。
- 校准器（FoCa/DMD）多条修复保证数值稳定性与设备确定性，直接影响缓存质量评估的可信度。
- CI 扩展使每个 PR 都能验证 v2 真实生效（而非回退 v1），是大规模缓存重构的安全网。

## 4. 值得关注的技术点

- **v2 静默回退检测**：通过 Optimization tag、安装日志、`compute_blocks < dispatch_blocks` 物理跳块三重门禁识别假通过。
- **事务性回滚设计**：快照语义字段与残差缓冲但不克隆张量，物理计数器不回滚，快照失败时优雅降级。
- **CFG 分支组归约**：`_flat_mesh.get_group()` 替代 WORLD 归约，纯 CFG（size-1 mesh）零集体通信。
- **tall-skinny QR 拟合 DMD**：在快照空间直接分解，兼顾性能与数值精度。
- **CUDA-alike 抽象**：`is_cuda_alike()` 统一 MUSA/CUDA 设备门控，但 FlexAttention 仍保持 CUDA-only 的诚实边界。

## 5. 结合 README 背景对项目发展的意义

这些提交集中体现了项目从"功能堆叠"向"生产级可靠"转型：cache v2 的正确性门禁、事务回滚、分布式归约隔离与 GPU CI 矩阵扩展共同构成质量基线；模型扩展（Kandinsky S2V）与平台扩展（MUSA）则拓宽生态覆盖。整体上，项目正把 README 所述的 Cache、并行、量化能力打磨为可被 CI 持续验证、可安全回退的工程化产品，为其作为 PyTorch 原生 DiT 推理引擎的成熟度奠定基础。

## 详细提交记录

### [b4ed12f](https://github.com/vipshop/cache-dit/commit/b4ed12f8cde0fe50f9956ac9ccb5192adba5cc5c)

- **作者**: DefTruth
- **时间**: 2026-12-28T17:21:14Z
- **提交信息**: ci(gpu-ci): guard cache v2 and auto v2 in matrix and publish PR check run status (#1606)

- Add cache_v2 and auto_v2 single-GPU eager cells to the default GPU CI matrix
  (7 cells per model, 14 total for FLUX.1-dev and Qwen-Image-2.1), keeping the
  existing 5 cells per model unchanged.
- Strengthen runtime gates so v2/auto cells fail on a silent fallback to v1:
  require the standalone V2 Optimization tag segment, the 'Cache V2 active on ...'
  installation log, and physical block skipping (compute_blocks < dispatch_blocks
  with cached_steps > 0) across every context reporting Cache V2 Stats. Require
  every auto-selected stack to physically skip blocks, pin non-v2 cells against V2
  markers, and reject auto probe markers on cells with auto disabled. Keep
  explicit --cache-config overrides working.
- Publish a "GPU CI / matrix" Check Run on the PR head SHA from gate.sh
  (in_progress) and complete it from post_result.sh (success/failure/cancelled)
  with cell pass counts and an escaped markdown summary so issue_comment-triggered
  GPU CI appears in the PR Checks list alongside the sticky comments. Grant
  checks: write only to gate and report, create checks idempotently via
  external_id after ack posting, fail open on creation, and fall back to a tiny
  output payload on update before failing visibly.

### [f3f6cd3](https://github.com/vipshop/cache-dit/commit/f3f6cd3904f07b63529218916b16aab6e6bd6d59)

- **作者**: DefTruth
- **时间**: 2026-12-28T15:14:52Z
- **提交信息**: fix(cache): scope v2 similarity to CFG branch groups on CFG meshes (R31) (#1605)

Route v2 residual-similarity reductions through each conditioning branch's MP
process group when BlockCoordinator runs on an initialized CFG-parallel mesh,
instead of reducing across conditioning branches on WORLD:

- Add BlockCoordinator._cache_process_group(): when transformer
  _parallelism_config has cfg_size == 2 and an initialized _flat_mesh spanning
  multiple ranks, return `_flat_mesh.get_group()` and pass it as `process_group`
  to `can_cache`, which routes non-SeaCache decisions through
  `cfg_parallel_similarity` (MIN comparability + SUM stats inside the branch
  group, never calling `similarity`).
- Align `_is_parallelized()` for initialized `_flat_mesh` under `cfg_size == 2`
  so pure CFG branches (size-1 `_flat_mesh`, one rank per branch) report False
  and issue zero collectives across branches.
- Preserve pre-existing fallback for foreign metadata without `_flat_mesh` and
  for uninitialized `ParallelismConfig` (`_flat_mesh is None`), so downstream
  frameworks that patch `similarity` or set explicit `comm_group` keep their
  existing behavior. Non-CFG configs never treat `_flat_mesh` (WORLD flatten)
  as a branch group.

Inner CFG parallelism still rejects mode=v2 (`cfg_parallel.py:32`) and is not
relaxed here. Documented boundaries (pinned in tests and skill records):
explicit `comm_group` is ignored once branch-group routing applies (same as v1);
pure CFG `validate_parallel` only relaxes (never newly rejects); v2 SeaCache in
hybrid cfg x MP still falls back to `similarity` with `comm_group` (WORLD when
unset); foreign metadata without `_flat_mesh` that neither patches `similarity`
nor sets `comm_group` remains on the pre-existing path.

### [5581c9e](https://github.com/vipshop/cache-dit/commit/5581c9ecafbd89c465bcbe44375940f4001a4db7)

- **作者**: DefTruth
- **时间**: 2026-12-28T13:37:18Z
- **提交信息**: fix(cache): harden cache v2 refresh boundaries, pass rollback, and auto budgets (#1603)

Address the verified P0 and selected P1 robustness findings from issue #1595:

- Refresh persistent contexts pre-pass at the request boundary once
  executed_steps >= num_inference_steps (> 0), aligned to CFG pair starts
  (tes % 2 == 0) and idempotent across repeated set_context calls. Fix
  maybe_refresh(None) resolution (R25), keep set_context activating the live
  registered context when given an older CachedContext instance, and make
  apply_stats patch target contexts inside enter_context without refreshing.
  Align separate-CFG force_refresh_step_hint in transformer-call units to the
  first pair start (tes even, tes >= hint) without delaying chunk hooks.
- Add pass-level transactional rollback for v1 and v2 (B3/B4): snapshot context
  semantic fields, residual lists/dicts/buffers and calibrator states without
  cloning tensors, restore on pre-hook/forward failure via always_call hooks or
  on begin/release fallback. Keep physical total_* counters unrolled back,
  exclude SoftCache, and degrade without rollback if snapshotting fails.
- Make v2 refresh_context and enable_cache installation validate all merged
  per-stack configs (Fn/Bn, DBCache, SoftCache) and construct all replacement
  CachedContext objects before committing any of them (B5); merge calibrator-only
  ParamsModifier entries (R19).
- Filter auto v2 stack selection by the known Fn/Bn budget without modifying
  user Fn (B6), keeping unknown-budget selection unchanged and validating all
  stacks before v2 installation. Preserve selection options and check cache_mode
  on pre-built AutoBlockAdapter re-probing.
- Watch probed-off per-layer loop inputs (auto_switch_inputs) and force a single
  full-compute pass with residual-history clearing (including the other CFG
  branch) when they switch on (P1-A.1); upgrade missing-loop static analysis to
  warning and add transformer_path to multi-denoiser reports (P1-A.2).
- Respect explicit ws/mc in Wan2.2 CLI presets, add cache_stats to
  DiTTransformerWorker and RayParallelEngine with non-CFG cross-rank warn-once
  diagnostics, and reject manual CUDA Graph capture under cache v2.

Refs #1595.

### [c9448c0](https://github.com/vipshop/cache-dit/commit/c9448c0d0cd01a02b7e94deb222611e260031dae)

- **作者**: DefTruth
- **时间**: 2026-12-28T13:20:02Z
- **提交信息**: ci(gpu-ci): grant pull-requests write for PR ack and result comments (#1604)

Fix gate and report token permissions so the Actions GITHUB_TOKEN can post sticky ack and result comments on pull requests.

### [4329775](https://github.com/vipshop/cache-dit/commit/43297751409c3cc03dadd6d29455d8cf19acc8c8)

- **作者**: nvsm
- **时间**: 2026-12-28T09:31:42Z
- **提交信息**: feat(model): support Kandinsky S2V 1.0 with Cache-DiT, Ulysses CP and TP (#1594)

* feat(model): support Kandinsky S2V 1.0 with Cache-DiT, Ulysses CP and TP

* docs: record Kandinsky S2V 1.0 support in the v2 RFC index

* fix(kandinsky-s2v): show CP/TP in the summary matrix and honor explicit Bn

---------

Co-authored-by: nvsm <16045029+nvsm@users.noreply.github.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [d71bffa](https://github.com/vipshop/cache-dit/commit/d71bffa2ed002a9a00e04a9fd237df2d09a842f7)

- **作者**: HWL668
- **时间**: 2026-12-28T08:42:02Z
- **提交信息**: perf(calibrator): fit DMD in snapshot space with tall-skinny QR (#1588)

* perf(calibrator): fit DMD in snapshot space with tall-skinny QR

* test(calibrator): cover CUDA tall-skinny DMD QR parity

---------

Co-authored-by: hwl668 <219405606+hwl668@users.noreply.github.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [05404fc](https://github.com/vipshop/cache-dit/commit/05404fca6d2de14820f6c551cf25a5cd3b00e7ad)

- **作者**: HWL668
- **时间**: 2026-12-28T08:38:48Z
- **提交信息**: fix(cache): preserve v2 replay guards under torch.inference_mode() (#1590)

* fix(cache): preserve v2 replay guards under torch.inference_mode()

* test(cache): cover encoder replay guards and last-block skips

---------

Co-authored-by: hwl668 <219405606+hwl668@users.noreply.github.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [a27e677](https://github.com/vipshop/cache-dit/commit/a27e6772ed35ae04fa8073aa5612cb46eefb5035)

- **作者**: HWL668
- **时间**: 2026-12-28T08:36:05Z
- **提交信息**: fix(calibrator): use consecutive DMD anchors for the Taylor fallback (#1591)

* fix(calibrator): use consecutive DMD anchors for the Taylor fallback

* test(calibrator): cover DMD shape-change resets

---------

Co-authored-by: hwl668 <219405606+hwl668@users.noreply.github.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [eb32179](https://github.com/vipshop/cache-dit/commit/eb3217985bf7eecff35b1dcb613da5ce93db5dfd)

- **作者**: HWL668
- **时间**: 2026-12-28T08:33:45Z
- **提交信息**: fix(calibrator): scope low-rank DMD seeding to the input device (#1592)

* fix(calibrator): scope low-rank DMD seeding to the input device

* test(calibrator): pin deterministic low-rank DMD seeding

---------

Co-authored-by: hwl668 <219405606+hwl668@users.noreply.github.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [aa82372](https://github.com/vipshop/cache-dit/commit/aa8237250270f9a598aa778e733ffb749d35a7a5)

- **作者**: DefTruth
- **时间**: 2026-12-28T08:15:44Z
- **提交信息**: fix(cli): allow parallel degrees below the visible device count (#1601)

### [ef7d9d9](https://github.com/vipshop/cache-dit/commit/ef7d9d992d883d7047ec15d2568d32e11c4424ce)

- **作者**: DefTruth
- **时间**: 2026-12-28T08:08:05Z
- **提交信息**: ci: add manual /run-gpu-ci GPU end-to-end workflow (#1599)

* ci: add manual /run-gpu-ci GPU end-to-end workflow

Add a manually triggered GPU CI (PR comment /run-gpu-ci and
workflow_dispatch) on the self-hosted GPU runner using GPUs 0 and 1.

- Gate on ubuntu-latest (allowlist + admin role check, fork PRs denied
  by default, dedupe and sticky ack restricted to the bot login).
- Clone conda env cdit into gpu-ci, uninstall cache-dit and verify no
  leftover importable package, then non-editable install with CUDA
  extension (_C_ops) built from the exact tested commit SHA.
- Run 5 cells per model (FLUX.1-dev, Qwen-Image-2.1) directly via
  python -m cache_dit.generate (Ulysses 2 uses default Ray workers):
  1-GPU bf16 baseline, Ulysses 2 bf16 baseline, 1-GPU DBCache,
  1-GPU torchao FP8 + compile, and Ulysses 2 + DBCache + FP8 + compile.
- Gate on Optimization tags, Cache Steps, compile log signal, PNG
  validity/std, and PSNR/SSIM; upload artifacts and post a sanitized
  sticky result comment from an ubuntu-latest report job.

* ci(gpu-ci): allow fork PRs by default under admin-only trigger

### [c34a5aa](https://github.com/vipshop/cache-dit/commit/c34a5aa0b2b6254b7a4f823a847323a3ad6aa0ad)

- **作者**: R0CKSTAR
- **时间**: 2026-12-28T05:52:38Z
- **提交信息**: feat(platforms): route MUSA through CUDA-alike device checks (#1586)

* feat(platforms): route MUSA through CUDA-alike device checks

Add current_platform.is_cuda_alike() and is_cuda_alike_device() and use them for ordinary device-family gates in model pipelines, autocast, FlexAttention, layerwise offload streams, and the profiler. CUDA-only kernels and backends remain explicitly gated. Add helper tests and update profiler mocks and MUSA tests.

* fix(hy_nomas): keep FlexAttention CUDA-only on MUSA

The compiled FlexAttention path aborts in the Triton MUSA LLVM backend on the validated MUSA stack. Keep the flex backend gates CUDA-only and narrow the MUSA documentation accordingly; the SDPA reference path is unchanged.

* refactor(platforms): centralize CUDA-alike device types

* fix(models): use actual device type for remaining autocasts

* fix(platforms): finish MUSA FlexAttention disable for review

* style: apply pre-commit formatting

---------

Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>

### [6456ac7](https://github.com/vipshop/cache-dit/commit/6456ac775d3ed624c46a02cb6bd57692922e2522)

- **作者**: E
- **时间**: 2026-12-28T05:12:14Z
- **提交信息**: fix(calibrator,dist,magi2): normalize FoCa anchor derivative by step span, support comm_group in similarity, and tune MAGI-2 CLI cache preset (#1587)

- Normalize FoCa anchor and local finite-difference slopes by their actual logical step spans (`anchor_span` / `curr_span`) and track `k_step` / `km1_step` across lazy state init and multi-step cache gaps.
- Add optional `comm_group` to `BasicCacheConfig` and `CachedContextManager.similarity()` (preserved by identity across deepcopy and `refresh_context`; excluded from `as_dict()`) so distributed callers can scope residual-diff all_reduce away from WORLD.
- Add a tuned DBCache preset for `magi2_t2va` / `magi2_i2va` (guarded for short schedules, preserving explicit CLI overrides and steps masks), and attach explicit steps masks to supplied model presets.
- Update `foca.py` header formulas and state notes to match the span-normalized derivatives.

Co-authored-by: Elaine4CY <48124136+Elaine4CY@users.noreply.github.com>

### [05b44da](https://github.com/vipshop/cache-dit/commit/05b44daa5ddbdd4d993b00b3fbad39e73fcc66dc)

- **作者**: Mohith-Kumar28
- **时间**: 2026-12-28T04:47:24Z
- **提交信息**: Describe what stack selection does after the v2 one-block filter (#1596)

`enable_cache`'s docstring still said `longest` "retains its legacy
unfiltered behavior" and that a short stack survives the size guard when it
is named through `include_blocks_names` / `exclude_blocks_names`. Neither
matches the code: `_select_stacks` applies the cache v2 one-block filter
under `longest` too before choosing the longest remaining stack, and
`exclude_blocks_names` removes a stack rather than keeping it.

Documentation only; no behaviour change.

Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>

### [7053636](https://github.com/vipshop/cache-dit/commit/7053636f9f6ce9315a8a09dfba061d8aec3d43e7)

- **作者**: DefTruth
- **时间**: 2026-12-28T04:17:41Z
- **提交信息**: docs(skill): add generic runner migration guide to code-review skill (#1597)

* docs(bot): add self-hosted runner and bot migration runbook

* docs(skill): move generic runner migration guide into code-review skill

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-29
**监控日期**: 2026-12-28
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99788
- **最后更新**: 2026-12-29T03:05:55Z

## 提交统计

- **昨日提交总数**: 66
- **提交者数量**: 50
- **主要提交者**: Koying Chen, Robert Shaw, stefankoncarevic

## AI分析总结

# vLLM 昨日提交分析（共 66 个提交）

## 1. 主要更新类型
- **Bug 修复**（约 30 条）：占最大比重，涵盖注意力内核、MoE、KV 缓存、流式输出、多模态、看门狗、CUDA Graph 捕获及基准测试工具。
- **性能优化**（约 20 条）：集中在 ROCm/XPU 内核调优、投机解码、MLA 与 KV 缓存融合、MXFP6/MXFP4 与稀疏 MLA prefill。
- **功能与测试**（约 8 条）：新模型配方、Mooncake SSD 卸载与背压、Prometheus 指标、KV Connector 就绪性等待与精度回归检测、XPU MoE 激活函数、Molmo2 编码器 CUDA 图支持。
- **重构与文档**：MoE 专家抽取、多模态处理器复用、E+PD/E+P+D 分离式编码器指南与 EC 协议文档更新。

## 2. 关键变更点与项目方向的关系
- **硬件平台多元化**：大量 ROCm（MI300X/MI450/gfx950）、XPU（Intel，含 SiTU 激活算子融合）、NVIDIA GB300/H20 提交，直接呼应"为所有人提供快速廉价 LLM 服务"的跨平台普惠目标。
- **前沿模型适配**：Kimi-K3/K3.1-Pro、DeepSeek-V4/V3.2、GLM-5、MiniCPM-o 5.5、Gemma 4 等配方与内核持续跟进，保持最新模型即用支持。
- **大规模部署成熟化**：PD 分离（KVConnector NIXL pull、P/D 就绪性等待、失败补全捕获）、外部缓存 EC/Mooncake（SSD 卸载、监控、清理隔离）、投机解码修复，均指向生产级长上下文与高吞吐场景。

## 3. 对项目的影响和潜在意义
- **稳定性提升**：修复 MLA+RoPE+KV-cache 融合导致 GSM8K 精度从 77% 暴跌至 1.5% 的严重缺陷，以及流式、CUDA Graph 等问题；KV 测试从"能跑通"升级为可检测失败与精度退化，显著降低生产环境静默错误风险。
- **性能收益**：ROCm 首 token 提速、MXFP 内核、稀疏 MLA prefill 优化直接降低推理成本，契合"cheap serving"定位。
- **生态扩展**：LoRA Ergo PEFT 适配、平台插件化、XPU 与多模态 CUDA 图支持拓宽硬件与模型覆盖面。

## 4. 值得关注的技术点
- **AI 代理深度参与开发**：多条提交含 Claude/GPT/Codex/Copilot/vllm-agent 共同作者，AI 辅助编码已成 vLLM 常态工作流。
- **投机解码正确性**：拒绝采样器残差为空时改从 p 分布采样、draft MoE 与 FlashInfer MoE-EP 目标匹配修复，体现对 spec decode 数学正确性的重视。
- **分布式注意力复杂性**：MLA 每层 KV-cache dtype、DCP 小于 TP 的 NIXL pull 展示精度与性能权衡陷阱。
- **测试工程化**：Rust vLLM-bench 修复（padding、tokenizer.json 截断、取消流处理）与 Mooncake 竞态、资源隔离处理，提升评测与分布式测试可信度。

## 5. 对项目发展的影响
结合 README 的定位，本批提交形成三重推力：**广度**上以三大硬件平台、新模型配方与多模态支持扩大覆盖面；**深度**上以大量精度与稳定性修复、质量门禁式测试夯实生产可用性；**运维维度**上通过 EC 指标、背压、配方版本对齐与分离式架构文档向企业级部署靠拢。整体表明 vLLM 正从"跑得通"向"跑得稳、跑得省、跨硬件一致"的成熟推理引擎演进，AI 代理大规模协作的提交模式也预示其开发流程的范式变化，为未来更大规模分布式部署奠定基础。

## 详细提交记录

### [dfca378](https://github.com/vllm-project/vllm/commit/dfca3785344f7bec46d262f912a450dd8b1fd613)

- **作者**: Artem Perevedentsev
- **时间**: 2026-12-28T23:20:25Z
- **提交信息**: [Mamba][ReplaySSM] Persistent grid for prefix materialization (tuned on GB300) (#78135)

Signed-off-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: GPT-6.3 Astra <noreply@openai.com>

### [32a5b8b](https://github.com/vllm-project/vllm/commit/32a5b8bc8b30fc18d3874560309a08ce29b8eaa0)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-28T18:31:59Z
- **提交信息**: [KVConnector][PD] Allow NIXL pull with DCP smaller than TP (#77578)

### [e68ede3](https://github.com/vllm-project/vllm/commit/e68ede30546b90e3d7b8f9f614d5466ba707e07c)

- **作者**: ningxiang chen
- **时间**: 2026-12-28T18:02:51Z
- **提交信息**: [Bugfix][Attention] Cast max_query_len to Python int and window_segme… (#73874)

Signed-off-by: Banana889 <3131902990@qq.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [a330e21](https://github.com/vllm-project/vllm/commit/a330e213f5c153cb09d2ce94f5e4b6bfccee1762)

- **作者**: bysdyc
- **时间**: 2026-12-28T16:56:07Z
- **提交信息**: [Bugfix][Benchmark] Fix padding for mixed-length Hugging Face throughput batches (#75559)

Signed-off-by: bysdyc <3031368735@qq.com>

### [83a56d8](https://github.com/vllm-project/vllm/commit/83a56d8fcd87117c9a856b1be7237c7e9bfa712f)

- **作者**: Misha Goin
- **时间**: 2026-12-28T16:43:58Z
- **提交信息**: [Kimi K3][Specialized decode] Enable the specialized decode by default where supported (#68731)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [95b1763](https://github.com/vllm-project/vllm/commit/95b1763ea0e625a961fb1f0e923195d5cc64c349)

- **作者**: mispa-ms
- **时间**: 2026-12-28T16:36:43Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: move the B300 Dynamo presets to bb060487, align with SemiAnalysisAI/InferenceX#6002 (#76944)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [fb423f7](https://github.com/vllm-project/vllm/commit/fb423f747abe93ef541b67fcb4be3d31f518a631)

- **作者**: mispa-ms
- **时间**: 2026-12-28T16:35:20Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: move the GB300 AgentX presets to the bb060487 image (#78111)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [0b08d3e](https://github.com/vllm-project/vllm/commit/0b08d3e77b7f0518303b3b3223ccc1c673bb2ec4)

- **作者**: Samuel Kim
- **时间**: 2026-12-28T16:23:18Z
- **提交信息**: [Bugfix] Fix MLA accuracy drop under DCP with RoPE + KV-cache fusion (GSM8K 77% to 1.5%) (#64520)

Signed-off-by: samuelkim7 <samuelmwkim@gmail.com>
Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Codex <noreply@openai.com>

### [7016332](https://github.com/vllm-project/vllm/commit/7016332eb6cd56d6b1278a273945aeb7142cf7b4)

- **作者**: Tianle Wang
- **时间**: 2026-12-28T16:15:19Z
- **提交信息**: [ROCm][Perf][DSv4.1] Mono: faster first token on gfx942 (MI300X) (#75800)

Signed-off-by: Tianle Wang <tianlwan@amd.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b6b8529](https://github.com/vllm-project/vllm/commit/b6b8529f137190430aa8103cf86a2a2833102b6a)

- **作者**: Koying Chen
- **时间**: 2026-12-28T15:50:12Z
- **提交信息**: [Kernel][ROCm] MXFP6 W6A16 linear kernel for gfx950 (#73006)

Signed-off-by: Koying Chen <78429780+Koyingtw@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: TJian <tunjian.tan@embeddedllm.com>

### [0b79fc1](https://github.com/vllm-project/vllm/commit/0b79fc1b380cb2e19c0862ab720887f555f79fd7)

- **作者**: jaime campos salas
- **时间**: 2026-12-28T15:49:30Z
- **提交信息**: [LoRA] Support Ergo attention PEFT adapters (#71679)

Signed-off-by: Jaime Campos Salas <jaislas@amazon.com>
Co-authored-by: Jaime Campos Salas <jaislas@amazon.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7e8f855](https://github.com/vllm-project/vllm/commit/7e8f855cd08588859790d3ba0ae602149aad6999)

- **作者**: freyfwt
- **时间**: 2026-12-28T15:25:43Z
- **提交信息**: [Docs][Agents] Prefer Platform capability hooks over hardcoded platform allow-lists in config validation (#78477)

Signed-off-by: freyfwt <freytian1996@gmail.com>

### [a870fdf](https://github.com/vllm-project/vllm/commit/a870fdfe89641d4a27b560c70d9d6d88a19d98d1)

- **作者**: Anurag Singh
- **时间**: 2026-12-28T15:05:08Z
- **提交信息**: [Bugfix][Multimodal] Match `--allowed-media-domains` case-insensitively (#75470)

Signed-off-by: Anurag Singh <iamchauhan9616@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [6c7c55f](https://github.com/vllm-project/vllm/commit/6c7c55fe820ca6b883a6827ad8d679b5dd667f38)

- **作者**: Yusheng Wu
- **时间**: 2026-12-28T14:55:23Z
- **提交信息**: [Bugfix][Model] Build Gemma 4 and EmbeddingGemma 2 audio towers in the engine dtype (#77280)

Signed-off-by: Yusheng Wu <im.yushengwu@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [16772ee](https://github.com/vllm-project/vllm/commit/16772ee79699a0d8e3619cb4779eeb4ccdcd88dc)

- **作者**: Netanel Haber
- **时间**: 2026-12-28T14:52:50Z
- **提交信息**: [Perf][Model] Reuse Nemotron Shortcut prompt states after long replies and tail edits (#78488)

Signed-off-by: Netanel Haber <58652339+netanel-haber@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c857ff8](https://github.com/vllm-project/vllm/commit/c857ff89a6ce1f0ecd489dcf35ca30f41d64fcbb)

- **作者**: yctimlin
- **时间**: 2026-12-28T14:39:15Z
- **提交信息**: [Bugfix][EC] Apply back-pressure when filesystem stores keep failing (#77886)

Signed-off-by: yctimlin <c22647809@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [627fb03](https://github.com/vllm-project/vllm/commit/627fb034d86f5bea46c7b7302e07b820ea9a6e6b)

- **作者**: Mook
- **时间**: 2026-12-28T14:24:22Z
- **提交信息**: [Refactor][Multimodal] Reuse the renderer's multi-modal processor (#77286)

Signed-off-by: godmook <cmoh4135@naver.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [418ae1b](https://github.com/vllm-project/vllm/commit/418ae1bf0373e4c4046789d7d44216c99763cb85)

- **作者**: Davide Riva
- **时间**: 2026-12-28T14:06:15Z
- **提交信息**: [Recipe] Mark Rust frontend unsupported for Mistral 5 Flash (#77178)

### [8f66f59](https://github.com/vllm-project/vllm/commit/8f66f59cca2be36122b3a3f4d62fbbe48802c00e)

- **作者**: stefankoncarevic
- **时间**: 2026-12-28T13:49:38Z
- **提交信息**: [Bugfix][Model] Keep newlines inside the MiniCPM-V 4.7 canvas until the Transformers pin moves (#78475)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [b97ae44](https://github.com/vllm-project/vllm/commit/b97ae44ff245ed71432124d74aa9548bdb280b77)

- **作者**: Vadim Gimpelson
- **时间**: 2026-12-28T13:39:22Z
- **提交信息**: [Bugfix][Spec Decode] Fix a draft moe_backend with a FlashInfer MoE-EP target (#76603)

Signed-off-by: Vadim Gimpelson <vadim.gimpelson@gmail.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2c053d1](https://github.com/vllm-project/vllm/commit/2c053d11e23ea1041d709dd8a412f993226510c3)

- **作者**: Matt
- **时间**: 2026-12-28T13:15:28Z
- **提交信息**: [Spec Decode] Rejection sampler: draw from p when the residual is empty (#74688)

Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: Vadim Gimpelson <vadim.gimpelson@gmail.com>

### [23f192e](https://github.com/vllm-project/vllm/commit/23f192ece27cf65f32652b845c696c8f7f3c2e2f)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-28T13:10:16Z
- **提交信息**: [ROCm] Lower the extensible KV cache margin floor to 1 GiB revert (#73673) (#78458)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [d3c736f](https://github.com/vllm-project/vllm/commit/d3c736f3309256fa387de62304eb6c7d7c7b7436)

- **作者**: stefankoncarevic
- **时间**: 2026-12-28T13:06:19Z
- **提交信息**: [CI][ROCm] Skip test_unused_parallel_group_fails on ROCm, no non-MLA attention backend supports DCP (#78443)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [9114aa5](https://github.com/vllm-project/vllm/commit/9114aa5165413dbe06ef5e763b88bc4ec91bc17a)

- **作者**: Akine-Ko
- **时间**: 2026-12-28T12:54:17Z
- **提交信息**: [Feature][EC] Support Mooncake Store SSD offloading (#68903)

Signed-off-by: Akine-Ko <2923601304@qq.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b2d1dad](https://github.com/vllm-project/vllm/commit/b2d1dad0503fb3b0e370fe826f17023b9ec4cdd9)

- **作者**: Vadim Gimpelson
- **时间**: 2026-12-28T12:36:38Z
- **提交信息**: [MoE][Refactor] Extract SelfDispatchingExperts from the FlashInfer MoE-EP experts (#76605)

Signed-off-by: Vadim Gimpelson <vadim.gimpelson@gmail.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [9790cd4](https://github.com/vllm-project/vllm/commit/9790cd4040239ac1975c56f55f48bd12d34455a7)

- **作者**: Xinyu Chen
- **时间**: 2026-12-28T12:35:51Z
- **提交信息**: [Bugfix][XPU] Update DeepSeek-V4 SP ShardQ for ShardQMetadata API from #71466 (#78397)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Co-authored-by: Xiaochang Wu <xiaochang.wu@intel.com>
Co-authored-by: Wenbin Chen <wenbin.chen@intel.com>
Co-authored-by: Ma Jian <jian1.ma@intel.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: Yuwen Zhou <yuwen.zhou@intel.com>
Co-authored-by: Yongqi Wang <yongqi.wang@intel.com>
Co-authored-by: heyuanliu-intel <90166842+heyuanliu-intel@users.noreply.github.com>
Co-authored-by: Zhenhui Zhao <zhenhui.zhao@intel.com>
Co-authored-by: Zhejiang Ran <zhejiang.ran@intel.com>
Co-authored-by: Zhefeng Qiao <zhefeng.qiao@intel.com>
Co-authored-by: Yan Ma <yan.ma@intel.com>
Co-authored-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5abd8af](https://github.com/vllm-project/vllm/commit/5abd8af1a4c5d8bc5c805bf3d6634cede0735502)

- **作者**: Dilber
- **时间**: 2026-12-28T12:07:37Z
- **提交信息**: [Benchmark] Stop pinning error text in stream case gaps, share one Rust test server (#74538)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5ca80d1](https://github.com/vllm-project/vllm/commit/5ca80d17a83b107cbe2da0ccfecb733c503e70e9)

- **作者**: LIU PING
- **时间**: 2026-12-28T12:04:55Z
- **提交信息**: [Bugfix][Core] Restore termination stack dumps when watchdog timeout detection is disabled (#78353)

Signed-off-by: leonpliu <leonpliu@tencent.com>
Co-authored-by: leonpliu <leonpliu@tencent.com>

### [05e1edf](https://github.com/vllm-project/vllm/commit/05e1edfa5bc83eb166df3db293b2793ec8dbc6d1)

- **作者**: ningxiang chen
- **时间**: 2026-12-28T12:02:10Z
- **提交信息**: [Bugfix][Model] Guard head and return IntermediateTensors on non-last… (#73905)

Signed-off-by: Banana889 <3131902990@qq.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [5ad0cf4](https://github.com/vllm-project/vllm/commit/5ad0cf4638a3f9f37e077d65f63d32738349712c)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-28T12:01:40Z
- **提交信息**: [Attention] Support per-layer MLA KV-cache dtypes (#74060)

Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>

### [4867b8a](https://github.com/vllm-project/vllm/commit/4867b8a7dd7c437aa87de53e6931b8dad248cb8a)

- **作者**: Yutong Du
- **时间**: 2026-12-28T12:01:06Z
- **提交信息**: [Recipe] Fix minimum vLLM version for PaddleOCR-VL recipes (#78203)

Signed-off-by: Yutong Du <xduyuitown@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2e184bc](https://github.com/vllm-project/vllm/commit/2e184bc6c5bca84873a085a4589e3e447a5512a6)

- **作者**: bzsuni
- **时间**: 2026-12-28T11:59:17Z
- **提交信息**: [Bugfix] Exclude dropped streaming inputs from the returned prompt (#68603)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>

### [0137b7e](https://github.com/vllm-project/vllm/commit/0137b7eb38b8b18300c81e2f0056d6d7c274b15f)

- **作者**: Dilber
- **时间**: 2026-12-28T11:55:40Z
- **提交信息**: [Benchmark] vllm-bench: share one stream reader between completions and chat (#74556)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2468143](https://github.com/vllm-project/vllm/commit/246814314515e66f3dd6ee7d720baf7b9b695b37)

- **作者**: Dilber
- **时间**: 2026-12-28T11:55:20Z
- **提交信息**: [Bugfix][Benchmark] Rust bench: fail cancelled Responses streams (#77349)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [49a18ed](https://github.com/vllm-project/vllm/commit/49a18ed938b286d32d44134caf3462e1e22e7e50)

- **作者**: Dilber
- **时间**: 2026-12-28T11:55:07Z
- **提交信息**: [Bugfix][Benchmark] Rust bench: accept underscores in flag names (#77162)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6040efd](https://github.com/vllm-project/vllm/commit/6040efdb0bc962114ff995d196a0a42c45239301)

- **作者**: Dilber
- **时间**: 2026-12-28T11:54:37Z
- **提交信息**: [Bugfix][Benchmark] vllm-bench: ignore truncation and padding stored in tokenizer.json (#77068)

Signed-off-by: Dilber P Shakir <dilbersha@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [03a258a](https://github.com/vllm-project/vllm/commit/03a258abf3289aa129e52ed24b87a71f301dfd92)

- **作者**: freyfwt
- **时间**: 2026-12-28T11:36:21Z
- **提交信息**: [MoE] Allow platform plugins to opt in to non-gated MoE (#78471)

Signed-off-by: freyfwt <freytian1996@gmail.com>

### [d9a012e](https://github.com/vllm-project/vllm/commit/d9a012ef08a272d9cb62c793595ba57f7a164a43)

- **作者**: wang.yuqi
- **时间**: 2026-12-28T10:37:36Z
- **提交信息**: [Renderer] Resolve chat response roles based on renderer-specific continuation behavior (#76797)

Signed-off-by: wang.yuqi <noooop@126.com>

### [0302a10](https://github.com/vllm-project/vllm/commit/0302a10787b2ba43cee3d022dca822845a7f8676)

- **作者**: Robert Shaw
- **时间**: 2026-12-28T10:37:31Z
- **提交信息**: [Bugfix][Frontend] Keep the renderer open while EngineCore drains (#78276)

Signed-off-by: Robert Shaw <robertgshaw2@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [cd4d2f7](https://github.com/vllm-project/vllm/commit/cd4d2f7007a51d0cfddfa36991c46c166edb8b8d)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-28T09:39:18Z
- **提交信息**: [Refactor][Attention] Share ShardQ layer and attention PCP checks (#78402)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [924cfcf](https://github.com/vllm-project/vllm/commit/924cfcf1a0fb11b6441d6daeb2d6b9eae88e2c50)

- **作者**: Zheng Gong
- **时间**: 2026-12-28T09:19:03Z
- **提交信息**: [ROCm][Perf] HY4.1 Flash: select the IndexPool groups in one Triton kernel (#77694)

Signed-off-by: ZhengGong-amd <zgong@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [6d16b6d](https://github.com/vllm-project/vllm/commit/6d16b6d9f2f95b8af6913ca0b83ec5c71d2bb368)

- **作者**: Zheng Gong
- **时间**: 2026-12-28T09:18:52Z
- **提交信息**: [ROCm][Perf] HY4.1 Flash: fuse M-RoPE and the Q/KV RMSNorms in the MLA prep (#77432)

Signed-off-by: ZhengGong-amd <zgong@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [1bb2b81](https://github.com/vllm-project/vllm/commit/1bb2b81397493e7f94f678392d748780b5377398)

- **作者**: Jack Hu
- **时间**: 2026-12-28T08:31:10Z
- **提交信息**: [ROCm][Model][Perf] Use AITER's custom all-reduce for Ergo on gfx1250 (#76965)

Signed-off-by: Jack Hu <Jack.Hu@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [7214308](https://github.com/vllm-project/vllm/commit/7214308389640e8ce77b7a8bbcc85c132337aaff)

- **作者**: Hexiang Wang
- **时间**: 2026-12-28T07:46:14Z
- **提交信息**: [ROCm][Perf] MXFP4 indexer K cache for GLM-5 / DeepSeek-V3.2 DSA (#61985)

Signed-off-by: whx-sjtu <56632993+whx-sjtu@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c1697d1](https://github.com/vllm-project/vllm/commit/c1697d115a4e4406c0862fb0b3ea8aec477b1a02)

- **作者**: GuorongYe
- **时间**: 2026-12-28T07:41:25Z
- **提交信息**: [Metrics][EC] Add native Prometheus and logging metrics for ECMooncakeConnector (#77829)

Signed-off-by: grYe99 <guorongye99@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0cdaf58](https://github.com/vllm-project/vllm/commit/0cdaf5826da070d6bd38743e7b5c8988482d92dd)

- **作者**: Chushi C.
- **时间**: 2026-12-28T07:11:41Z
- **提交信息**: [ROCm][Perf][Kimi-K3] Tune the AttnRes Triton kernel on gfx950 (#70999)

Signed-off-by: Xiaohu Guo <Xiaohu.Guo@amd.com>
Signed-off-by: Chushi Chen <chuschen@amd.com>
Co-authored-by: Xiaohu Guo <Xiaohu.Guo@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [8cd4b9d](https://github.com/vllm-project/vllm/commit/8cd4b9d1f3ca63b9f33278d9d1c36b20ec389d2e)

- **作者**: jiangkuaixue123
- **时间**: 2026-12-28T06:51:42Z
- **提交信息**: [Bugfix][MM][CUDAGraph] Clean up EncoderCudaGraphManager on capture failure and add recapture tests (#77710)

Signed-off-by: jiangkuaixue123 <jiangxiaozhou111@163.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [96a193e](https://github.com/vllm-project/vllm/commit/96a193eec4cdde47354da1f4bbbf29a2b130a957)

- **作者**: Hexiang Wang
- **时间**: 2026-12-28T06:51:06Z
- **提交信息**: [Bugfix][KV Connector][ROCm] MoRIIO hybrid READ: skip locally cached prefix pages (#62190)

### [26e4285](https://github.com/vllm-project/vllm/commit/26e4285ae427e415147d35d091963a8047c25168)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-28T06:15:27Z
- **提交信息**: [Perf][XPU][Kernel] Optimize sparse MLA prefill kernel memory accesses and masked chunks (#77217)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [faf91fa](https://github.com/vllm-project/vllm/commit/faf91facfd969d813604d96c2ceeac1e06f82ac6)

- **作者**: Yan Ma
- **时间**: 2026-12-28T06:04:01Z
- **提交信息**: [XPU] publish triton-xpu/vllm-xpu-kernels whls for torch 2.16 upgrade (#78391)

Signed-off-by: Yan Ma <yan.ma@intel.com>

### [5a75d5f](https://github.com/vllm-project/vllm/commit/5a75d5f1ae90e6fdc92997f247f6a850f01e6d12)

- **作者**: xiangdong
- **时间**: 2026-12-28T05:27:20Z
- **提交信息**: [XPU][CI] Expand Intel CI test coverage across multiple test suites (#77347)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>

### [1c0dd2e](https://github.com/vllm-project/vllm/commit/1c0dd2e0a688ed0ddada8719187cf4d55809a50d)

- **作者**: Hexiang Wang
- **时间**: 2026-12-28T05:26:59Z
- **提交信息**: [ROCm][Perf] Default AITER fused shared experts on for GLM-5.x MXFP4 (#61941)

### [d3e0270](https://github.com/vllm-project/vllm/commit/d3e0270018e5f77054b3de951855007238176cd9)

- **作者**: Alphi
- **时间**: 2026-12-28T05:13:14Z
- **提交信息**: [Model] Add MiniCPM-o 5.5 support for multimodal understanding (#76852)

Signed-off-by: HwwwwwwwH <52458637+HwwwwwwwH@users.noreply.github.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [ffed54e](https://github.com/vllm-project/vllm/commit/ffed54ee4c51505610515c4bc6573db8e99bb8ad)

- **作者**: Xinyu Chen
- **时间**: 2026-12-28T04:54:08Z
- **提交信息**: [XPU] Enable DeepSeek-V4 modeling with DeepKLOX and SP ShardQ (#75210)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [657bf27](https://github.com/vllm-project/vllm/commit/657bf276ab6db37b5aeff171677ef90d2df0acf7)

- **作者**: Rudbeckia.hirta.L
- **时间**: 2026-12-28T04:49:34Z
- **提交信息**: [Bugfix][EC] Fix outbound Mooncake pushes on ec_both instances (#77913)

Signed-off-by: NageNalock <33447197+NageNalock@users.noreply.github.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [cebb00c](https://github.com/vllm-project/vllm/commit/cebb00c942b30e0681fcafee39489cae6ea12f92)

- **作者**: CAICAIIs
- **时间**: 2026-12-28T04:49:23Z
- **提交信息**: [Bugfix][EC] Add bounded pool-full retry and fail-fast events for Mooncake EC (#76727)

Signed-off-by: CAICAIIs <3360776475@qq.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6e6b558](https://github.com/vllm-project/vllm/commit/6e6b558227bf03232aefb40ba9cda11018e35507)

- **作者**: cui
- **时间**: 2026-12-28T04:45:10Z
- **提交信息**: [Perf][MoE] Add tuned FP8 [32,32] fused_moe config for NVIDIA H20 (Qwen3.8-Flash-Next TP4) (#77766)

Signed-off-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f07d249](https://github.com/vllm-project/vllm/commit/f07d2493da770a787c8caae8b927cd43bc2d03b6)

- **作者**: Yu-Cheng Chang (Andrew)
- **时间**: 2026-12-28T04:40:03Z
- **提交信息**: [MM][Perf] Capture exact encoder token budgets for Qwen-VL and GLM-4.1V (#78024)

Signed-off-by: Andrew Chang <69671930+Andrushika@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [de413a3](https://github.com/vllm-project/vllm/commit/de413a37b209f39582bb776e0c27b370974d30f9)

- **作者**: Robert Shaw
- **时间**: 2026-12-28T04:25:38Z
- **提交信息**: [Frontend] Add default_max_new_tokens to --override-generation-config: a default output length that does not cap requests (#74442)

Signed-off-by: Robert Shaw <robertgshaw2@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [54247c0](https://github.com/vllm-project/vllm/commit/54247c01c88f4df7c5f4dde15d0350dbcee3fae0)

- **作者**: AMD-yanfeiwang
- **时间**: 2026-12-28T04:04:13Z
- **提交信息**: [Bugfix][ROCm] Free indexer prefill logits between chunks (#75548)

Signed-off-by: Yanfei Wang <yanfei.wang@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7e3a2fe](https://github.com/vllm-project/vllm/commit/7e3a2fe06ceafa780c8811fb5e16ae2e8638f09d)

- **作者**: Mike-AI-Agent
- **时间**: 2026-12-28T03:54:24Z
- **提交信息**: [Docs][EC] Fix stale protocol version, ack timeout, and block sizing (#71551)

Signed-off-by: Alex_CHEN_AI <asyj4sFCaC6ZNv0B.Alex_CHEN_AI@noreply.gitcode.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Alex_CHEN_AI <asyj4sFCaC6ZNv0B.Alex_CHEN_AI@noreply.gitcode.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [7445cdf](https://github.com/vllm-project/vllm/commit/7445cdf5df07fbd4c77f0d6d4c45df8a6ce94d3a)

- **作者**: ZhouXiaoya25
- **时间**: 2026-12-28T03:39:47Z
- **提交信息**: [XPU][MoE] Enable SiTU activation in XPU fused MoE (#77433)

Signed-off-by: ZhouXiaoya25 <xiaoya.zhou@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [86445c4](https://github.com/vllm-project/vllm/commit/86445c403da5e67e3d18a0c71b606cf6ff20df62)

- **作者**: Tianyu Guo
- **时间**: 2026-12-28T03:28:09Z
- **提交信息**: [Docs] Update the disaggregated encoder guide for E+PD and E+P+D (#77751)

Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

### [b6b6ec8](https://github.com/vllm-project/vllm/commit/b6b6ec83fdecbcd66a59b9df169302a9503403f1)

- **作者**: Yizhou
- **时间**: 2026-12-28T03:25:59Z
- **提交信息**: [Test][KV Connector] Catch failed completions and accuracy regressions in Mooncake GSM8K (#78043)

Signed-off-by: Yizhou Liu <liu_yizhou@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1e538f0](https://github.com/vllm-project/vllm/commit/1e538f09ab4873800ac7104ab3fc2c4d420ec496)

- **作者**: Yizhou
- **时间**: 2026-12-28T03:25:56Z
- **提交信息**: [Test][KV Connector] Wait for Mooncake P/D readiness and isolate server cleanup (#78042)

Signed-off-by: Yizhou Liu <liu_yizhou@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1a7544e](https://github.com/vllm-project/vllm/commit/1a7544eed7662d27768c0626c5a985cc38680ed2)

- **作者**: Jee
- **时间**: 2026-12-28T02:33:56Z
- **提交信息**: [MM] Add encoder CUDA graph support for Molmo2 (#72510)

Signed-off-by: VivaMelos <148561331+VivaMelos@users.noreply.github.com>
Co-authored-by: Kimi Code <noreply@moonshot.cn>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-29
**监控日期**: 2026-12-28
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8672
- **最后更新**: 2026-12-29T03:53:17Z

## 提交统计

- **昨日提交总数**: 18
- **提交者数量**: 16
- **主要提交者**: Zhengyuan Su (苏政渊), Isotr0py, y-null

## AI分析总结

## 一、主要更新类型

本次提交以**功能新增与性能优化为主，辅以 Bug 修复、文档建设和 CI 稳定性改进**。18 条提交中，模型功能/性能相关约占 6 条，Bug 修复 4 条，文档与技能类 5 条，CI/构建 3 条，硬件适配贯穿其中，整体呈现"多模态模型能力扩展 + 服务性能打磨 + 生态文档完善"的均衡推进态势。

## 二、关键变更点与项目方向的关系

- **实时全双工语音服务落地**：MiniCPM-o 5.5 新增实时双工语音与函数调用能力，直接呼应 README 中"omni-modality model serving"的核心定位，使框架从"能跑"向"能用于交互式实时场景"演进。
- **CUDA Graph 深度复用**：Higgs Audio v2 音频解码采用 MRv2 CUDA graphs、MiniCPM-o 编码器图适配器共享、MiniCPM-o 4.5 预填充图预捕获，多条提交共同指向**降低推理首延迟与抖动**，契合"fast"的项目目标。
- **MAGI-2 生态与文档体系化**：连续 4 条提交围绕 MAGI-2 的服务配方、NPU 配方、Prompt 编写与字幕校验技能展开，表明该项目正在为新模型建立标准化的部署与调优路径。
- **Ascend NPU 适配深化**：DLO 缓存（仅 BF16）、H3 媒体编码避免解码暂存，显示项目持续扩展国产硬件后端，呼应"cheap"与普及化目标。

## 三、对项目的影响和潜在意义

性能类提交将显著改善实时音视频服务的延迟表现和吞吐稳定性；多模型（Higgs、CosyVoice3、Vidu、Ming-Flash-Omni、MiniMax-H3-Image 等）的修复与优化提升了框架的覆盖面和生产可用性；文档与 Prompt 技能的投入降低了新用户和新模型的接入门槛，有利于扩大贡献者与使用者社区。

## 四、值得关注的技术点

- **MRv2 CUDA Graph** 与图适配器共享机制，是多模态变长输入下图捕获复用的典型方案。
- **块级 FP8 kernel 自动分发**（PixelUMM）涉及量化内核调度策略，影响精度与性能权衡。
- **CosyVoice3 RAS 重绘下溢修复**，暴露了流式语音重采样中的数值边界问题。
- **语言塔按 offload 策略放置**，体现大模型多组件显存管理的精细化。
- **CI 中实时视频基准的参考图缓存与稳定性证据保留**，是评测可复现性的良好实践。

## 五、对项目发展的整体影响

结合 README"为所有人提供简单、快速、廉价的全模态模型服务"的愿景，本批提交在三个维度上推动项目：一是通过图捕获复用和编码优化夯实"快速"的性能底座；二是通过 Ascend 适配和量化内核分发拓展"廉价"的硬件与成本空间；三是通过实时双工语音和标准化配方降低使用门槛。文档、技能与 CI 的同步完善，说明项目正从功能开发期进入**工程化与生态建设并重**的成熟阶段，为全模态服务走向生产环境奠定了基础。

## 详细提交记录

### [13e5d6a](https://github.com/vllm-project/vllm-omni/commit/13e5d6a9b59f33d6d924bc5d097d5c7c5b515e59)

- **作者**: Oliver7th
- **时间**: 2026-12-28T18:17:36Z
- **提交信息**: [Doc] Add the MAGI-2 Base NPU recipe with BF16-only DLO cache (#13238)

Signed-off-by: Oliver7th <1105319308@qq.com>

### [6f274b4](https://github.com/vllm-project/vllm-omni/commit/6f274b45afe6d872c5640de2368a2248da76bb3c)

- **作者**: SYLAR
- **时间**: 2026-12-28T18:01:02Z
- **提交信息**: [Skill] Add MAGI-2 prompt writing and caption validation (#13234)

### [aef1b7a](https://github.com/vllm-project/vllm-omni/commit/aef1b7a0d7c5662ccffe9409bde919276c0fa21b)

- **作者**: Isotr0py
- **时间**: 2026-12-28T17:21:58Z
- **提交信息**: [Doc] Group Ascend entries at end of MAGI-2 supported_hardware (#13236)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>

### [060778d](https://github.com/vllm-project/vllm-omni/commit/060778d5fa26edc1cdc725f30436e4c9970ce4d7)

- **作者**: SYLAR
- **时间**: 2026-12-28T16:38:23Z
- **提交信息**: [Doc] Add MAGI-2 serving recipes and separate Preview guides (#13233)

### [0dc6a03](https://github.com/vllm-project/vllm-omni/commit/0dc6a036345380399b084dc8426204c5010ec591)

- **作者**: y-null
- **时间**: 2026-12-28T11:09:12Z
- **提交信息**: [Hardware][Ascend] Pre-capture exact MiniCPM-o 4.5 Turn Thinker prefill graphs (#12653)

Signed-off-by: y_null <y_null@qq.com>
Signed-off-by: null y <213026468+y-null@users.noreply.github.com>
Co-authored-by: null y <213026468+y-null@users.noreply.github.com>

### [5e688bb](https://github.com/vllm-project/vllm-omni/commit/5e688bbaa9bb3d3e0498f5f50ea193f84f3c110f)

- **作者**: EddieTzy
- **时间**: 2026-12-28T10:50:40Z
- **提交信息**: [Model] Replay Higgs Audio v2 audio decode with MRv2 CUDA graphs (#12423)

Signed-off-by: 陶子粤 <1137898187@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [7828013](https://github.com/vllm-project/vllm-omni/commit/78280136c4b481bb20139ece75e6fa14b380d7bd)

- **作者**: Maithili Joshi
- **时间**: 2026-12-28T10:18:16Z
- **提交信息**: [Model] Share MiniCPM-o encoder graph adapters (#11674)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [af23883](https://github.com/vllm-project/vllm-omni/commit/af2388363c27cb93e58a3ee642f809e3cf7a34b5)

- **作者**: Alphi
- **时间**: 2026-12-28T09:42:28Z
- **提交信息**: [Model] Add MiniCPM-o 5.5 realtime duplex speech and function calling (#12930)

Signed-off-by: HwwwwwwwH <52458637+HwwwwwwwH@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [4a2e7c1](https://github.com/vllm-project/vllm-omni/commit/4a2e7c1442a729e1d3212d07c2ecad210f934eeb)

- **作者**: amy-why-3459
- **时间**: 2026-12-28T08:55:12Z
- **提交信息**: [CI/Build] Fix the LingBot SM90 stability check for the cached reference image (#13205)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [babe79d](https://github.com/vllm-project/vllm-omni/commit/babe79def370b67fa8a332994523fb0a4aa37f5e)

- **作者**: Zhengyuan Su (苏政渊)
- **时间**: 2026-12-28T08:28:02Z
- **提交信息**: [Doc] Simplify PR descriptions and align precheck guidance (#12364)

Signed-off-by: Zhengyuan Su <su.zhengyuan@u.nus.edu>

### [7f77f3f](https://github.com/vllm-project/vllm-omni/commit/7f77f3fb76759b99857347a4c5e560dd09d51313)

- **作者**: cherry77-cloud
- **时间**: 2026-12-28T08:17:45Z
- **提交信息**: [Bugfix] Fix CosyVoice3 DSpark RAS redraw underflow (#11482)

Signed-off-by: taking-lying-flat <1615405@qq.com>

### [1398086](https://github.com/vllm-project/vllm-omni/commit/13980864f3f4757ab381a0fe87e0ce39beba79ca)

- **作者**: Tianzhu
- **时间**: 2026-12-28T03:52:16Z
- **提交信息**: [CI/Build] Cache the LingBot World reference image before timing realtime video (#13093)

Signed-off-by: wtz2333 <2955110911@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [a529696](https://github.com/vllm-project/vllm-omni/commit/a5296966a62a54addee45042eaa2905988da8a01)

- **作者**: Maithili Joshi
- **时间**: 2026-12-28T03:45:28Z
- **提交信息**: [CI/Build] Check LingBot stability recovery and retain batch evidence (#10782)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [77cbf45](https://github.com/vllm-project/vllm-omni/commit/77cbf457daca3d83a7b999906da684f8626996a6)

- **作者**: cflin27
- **时间**: 2026-12-28T03:43:16Z
- **提交信息**: [Hardware][Ascend] Avoid decoder staging during H3 media encoding (#9494)

Signed-off-by: cflin27 <340483201+cflin27@users.noreply.github.com>
Signed-off-by: cflin27 <cflin27@gmail.com>
Signed-off-by: cflin <cflin@zju.edu.cn>
Co-authored-by: TRAE CLI <traecli@bytedance.com>
Co-authored-by: cflin <cflin@zju.edu.cn>
Co-authored-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>

### [5864738](https://github.com/vllm-project/vllm-omni/commit/5864738c6d45c6c29be52092985144a87f5d8b9c)

- **作者**: Xingchen Li
- **时间**: 2026-12-28T03:06:25Z
- **提交信息**: [Bugfix][Hy-Nomas] Select block-FP8 kernel under auto dispatch for PixelUMM (#12868)

Signed-off-by: bupt-lxc <lxc983@bupt.edu.cn>

### [201fa68](https://github.com/vllm-project/vllm-omni/commit/201fa68f4e9ece43b9e5bdd78031704c07f19527)

- **作者**: Wenjia Li
- **时间**: 2026-12-28T02:24:17Z
- **提交信息**: [Model] Optimize Vidu S3 Avatar Mini feedback encoding and Refiner modulation (#12644)

Signed-off-by: Wenjia Li <wjialish@gmail.com>

### [8b78956](https://github.com/vllm-project/vllm-omni/commit/8b78956d270ce6e28ac5fc929b41abe85b265fe4)

- **作者**: NingLee
- **时间**: 2026-12-28T02:02:45Z
- **提交信息**: [Bugfix] Avoid fixed default noise for Ming-Flash-Omni image edits (#11877)

Signed-off-by: NingLee <ning.lee@outlook.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [5e139dc](https://github.com/vllm-project/vllm-omni/commit/5e139dc11828c32c244ed75b618587f0a292dae2)

- **作者**: Tianyao Wu
- **时间**: 2026-12-28T01:59:53Z
- **提交信息**: [Bugfix] Place the MiniMax-H3-Image language tower by offload policy (#11872)

Signed-off-by: Tianyao Wu <rayroy31@gmail.com>
Co-authored-by: tly <166924864+tlysanhuo@users.noreply.github.com>
Co-authored-by: Sheng GAO <52330281+ShengDev@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

---
