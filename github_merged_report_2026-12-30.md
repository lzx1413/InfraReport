# GitHub Stars 合并报告 - 2026-12-30

**合并日期**: 2026-12-31
**监控日期**: 2026-12-30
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


**报告日期**: 2026-12-31
**监控日期**: 2026-12-30
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2363
- **最后更新**: 2026-12-30T08:17:45Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 3
- **主要提交者**: Gao Ziyuan, Coach257, Joel

## AI分析总结

## 1. 主要更新类型
全部 4 条提交均为**功能新增**，无 Bug 修复或文档补充类改动。涉及范围标注（`[model]`、`[config]`、`[ops, dist]`、`[ckpt]`）显示改动集中在模型核心、分布式训练、配置解析与权重导出模块，属于架构层面的能力建设而非细节打磨。

## 2. 关键变更点与项目方向的关系
- **per-model `modeling_backend` 覆盖与 `parse_args(argv)`**：允许为不同模型/模态独立配置建模后端，并把参数解析改为可传入 argv 的函数形式。这直接服务于"**Model-Centric**"的核心理念——把训练配方从全局配置解耦到单模型粒度，便于在同一代码库内并行支撑异构模态模型。
- **`veomni.plugins` entry-point 注册表**：引入标准的 Python entry point 插件机制，使第三方或内部新模态、新模型能以**非侵入方式**注册进 VeOmni。这是从"内置配方集合"走向"可扩展配方生态"的关键一步。
- **`ExportNameMapper` 协议（纯分片 HF 名称映射）**：将分片 checkpoint 的 HF 权重名映射抽象为协议，支持不加载权重的"纯映射"场景。针对大模型**多切片导出**这一刚需做了接口级抽象。
- **默认 FP32-direct 量化（移除 BF16 中间步）**：针对 QAT、DeepGEMM、TorchAO 三类量化路径统一改为 FP32 直达，消除精度损失来源。这是一次带 `[BREAKING]` 标记的**数值行为变更**，表明项目已把训练/推理的数值正确性放到与吞吐同等优先的位置。

## 3. 对项目的影响与潜在意义
四条提交共同指向"**可扩展性 + 可组合性**"：插件注册表与 per-model backend 让新模态接入成本趋近于零；导出协议与量化默认值调整则把"训完之后怎么交付"这条链路标准化。对下游用户而言，这意味着 VeOmni 正在从一个论文配套的 recipe 集合，演变为一个**接口契约清晰、可被外部依赖的分布式训练底座**。

## 4. 值得关注的技术点
- `parse_args(argv)` 的函数化改造是典型可测试性重构，暗示后续会有大量配置相关的单元测试。
- `ExportNameMapper` 用 Protocol 而非继承实现，符合 Python 结构化子类型习惯，利于鸭子类型的第三方接入。
- FP32-direct 量化同时覆盖 QAT（训练期）、DeepGEMM（CUDA 核）、TorchAO（Torch 生态）三条差异很大的路径，说明项目已在**量化后端做统一抽象**，这是后续做统一精度调度的前提。
- 多条提交标注了 `Co-authored-by: Grok Build`，说明部分功能由 AI 辅助生成，代码评审与测试覆盖值得额外留意。

## 5. 结合 README 背景对项目发展的意义
README 强调"Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo"。本次提交恰好补全了该愿景的三块拼图：**配方注册（plugins entry-point）** 让"Any Modality"可扩展、**配方粒度（per-model backend）** 让"Model-Centric"落到单模型、**配方产出（ExportNameMapper + FP32-direct 量化）** 让训练成果可可靠交付。可以预期后续版本会围绕插件生态、模态接入示例与量化精度基准继续推进，项目正从"论文代码开源"向"可长期维护的训练框架"过渡，接口稳定性（尤其量化默认值这类 BREAKING 变更）将成为社区接入时需要重点跟踪的信号。

## 详细提交记录

### [4aea3e0](https://github.com/ByteDance-Seed/VeOmni/commit/4aea3e00d0dfae436414ea6959e897d89d1c9943)

- **作者**: Gao Ziyuan
- **时间**: 2026-12-30T11:38:56Z
- **提交信息**: [config, model] feat: add per-model modeling_backend override and parse_args(argv) (#1722)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [d9cfdb5](https://github.com/ByteDance-Seed/VeOmni/commit/d9cfdb5fa41e6bf4e4459e503e5d511f05e057ef)

- **作者**: Joel
- **时间**: 2026-12-30T08:05:29Z
- **提交信息**: [ckpt, model] feat: add ExportNameMapper protocol for pure sharded HF name mapping (#1736)

### [c421b17](https://github.com/ByteDance-Seed/VeOmni/commit/c421b175084bc529d3b7013af8ab80d844260109)

- **作者**: Coach257
- **时间**: 2026-12-30T06:55:56Z
- **提交信息**: [BREAKING][ops, dist, model, omni, docs] feat: default FP32-direct quantization without BF16 intermediate for QAT, DeepGEMM, and TorchAO (#1708)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [81d78b2](https://github.com/ByteDance-Seed/VeOmni/commit/81d78b2ae30a4f6497c2e98d2087034b1dd66b14)

- **作者**: Gao Ziyuan
- **时间**: 2026-12-30T06:09:16Z
- **提交信息**: [model] feat: add veomni.plugins entry-point registry (#1721)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-31
**监控日期**: 2026-12-30
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3136
- **最后更新**: 2026-12-30T17:59:53Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 4
- **主要提交者**: qinxinyi, Murasame-done, PengGao

## AI分析总结

## ModelTC/LightX2V 昨日提交分析

### 1. 主要更新类型

- **功能新增**：MAGI-2 参考图像支持 HTTP URL/Base64；D-OPSD 训练（Z-Image-Turbo）；TBDub 自适应粘贴输出
- **性能优化**：单 GPU TBDub 推理峰值显存降低（分块解码 + 显存锁轮转）
- **Bug修复**：MAGI-2 嵌套图像被当作本地文件路径打开的问题；忙锁重试机制
- **重构**：NAG 与 LongCat 解耦

### 2. 关键变更点与项目方向的关系

- **MAGI-2 参考组图像支持**（#1935）：复用服务端已有图像解析器处理嵌套图像，统一支持 URL、Base64、data URL 和本地路径，在下载前校验分组结构和数量限制。这使 HTTP API 的输入能力对齐本地文件能力，完善了多模态参考输入链路。
- **D-OPSD 训练**（#1920）：新增 Z-Image-Turbo 的单卡 LoRA 训练能力——学生模型仅接收文本，EMA 教师额外通过 Qwen3-VL 接收配对参考图像。这是项目从**推理/压缩**向**训练生态**扩展的关键一步，覆盖了"轻量生成模型 + 配对监督"的研究方向。
- **TBDub 优化**（#1887、#1931）：通过 `DUB_VRAM_LOCK` 锁机制让语音分离与唇形渲染分时共享 GPU，并分块解码保留 VAE 时间缓存，将并发 8 任务的峰值压到 18.3 GiB。后续的自适应粘贴输出为 LightDubber 保留嘴部周边细节提供了参考帧和混合权重。

### 3. 对项目的影响和潜在意义

- **工程可用性提升**：图像输入格式解耦、显存优化和锁重试机制都直接改善生产部署体验，降低硬件门槛。
- **训练闭环补全**：D-OPSD 训练模块使 LightX2V 形成"训练—导出—推理"完整链路，且导出的 LoRA 可直接被现有推理框架加载。
- **音视频编辑能力增强**：TBDub 的显存优化与自适应粘贴共同推动单卡多任务视频配音/编辑场景落地。
- **代码健康度**：NAG 与 LongCat 解耦减少了模块间耦合，利于后续独立迭代。

### 4. 值得关注的技术点

- **EMA 教师与学生双路径预测**：两者在相同四个速度预测状态下计算损失，教师通过视觉语言模型额外感知参考图像，属于蒸馏/配对训练的变体设计。
- **自适应适配器切换**：Z-Image-Turbo 训练中以开关替换完整分支（含输入输出投影），失败时从 live tensors 恢复旧适配器，保证训练稳定性。
- **恢复训练的状态校验**：保存并校验优化器、EMA、采样器、RNG 状态，且比对适配器参数名及顺序，防止错配恢复。
- **VAE 时间缓存跨块保留**：分块解码不破坏时序一致性，配合显存锁实现低峰值推理。
- **严谨的验证流程**：字节级 MP4 对比、19 个解析器用例与 main 分支比对、mock transport 测试，体现了高质量工程标准。

### 5. 对项目发展的总体影响

结合 README，LightX2V 定位为轻量级视频生成/编辑框架。这批提交从三个维度推进项目：一是**输入健壮性**（图像格式解耦），二是**能力扩展**（新增 D-OPSD 训练将项目从推理工具升级为训练平台），三是**资源效率**（TBDub 显存优化拓展单卡部署场景）。重构提交则为模块化演进铺路。整体来看，项目正在朝着"轻量、全链路、可部署"的方向稳步发展，训练与推理的统一框架是其差异化竞争力所在。

## 详细提交记录

### [21036b2](https://github.com/ModelTC/LightX2V/commit/21036b24fa0995309d31024c4909d7efa2374cbb)

- **作者**: Murasame-done
- **时间**: 2026-12-30T14:51:38Z
- **提交信息**: refactor: decouple NAG from LongCat

### [c52c81f](https://github.com/ModelTC/LightX2V/commit/c52c81f9a8e7f94deac252503d97e6863bd815bc)

- **作者**: PengGao
- **时间**: 2026-12-30T12:25:12Z
- **提交信息**: Support HTTP URLs and Base64 images in MAGI-2 reference groups (#1935)

## Summary

The HTTP API already resolves top-level image inputs, but it passed
`reference_groups[].image_path` straight to the MAGI-2 worker. The
worker then tried to open a URL or a Base64 string as a local file.

This change uses the existing server image resolver for nested images.
It accepts HTTP(S) URLs, raw Base64, image data URLs, and local paths.
The request schema documents these formats for both `t2av` and `i2av`.

Group structure and count limits are checked before downloads. The
worker still handles audio track detection and duration checks. Video
and audio paths are passed through unchanged.

## Verification

- Ran two end-to-end `t2av` jobs on eight RTX 5090 GPUs with the same
reference PNG, prompt, and seed. One job fetched the PNG over loopback
HTTP and the other received raw Base64. Both produced byte-identical
two-second MP4 files with fully decodable video and audio.
- Ran six local request tests covering list, JSON, file and form inputs,
HTTP(S) with a mock transport, Base64 and data URLs, mixed media, `i2av`
first-frame handling, and rejection of excess images before download.
- Compared 19 parser cases against `main`, including silent video,
paired audio, duration and count limits, and invalid groups.
- `pre-commit run --all-files` and `git diff --check` passed.

### [d511638](https://github.com/ModelTC/LightX2V/commit/d511638a3c4f36a36bac2e3dcfffcd3037d178d4)

- **作者**: Chernobyllight
- **时间**: 2026-12-30T06:25:44Z
- **提交信息**: feat: add D-OPSD training for Z-Image-Turbo to LightX2V (#1920)

## Summary

Adds single-GPU D-OPSD LoRA training for Z-Image-Turbo in
`lightx2v_train`. The student takes text alone. The EMA teacher also
sees the paired reference image through Qwen3-VL. Both predict velocity
at the same four states visited by the student.

- Introduces the OPSD model capability, the Z-Image-Turbo adapter and a
paired-caption loader.
- Saves optimizer, EMA, sampler and RNG state for resume. Resume checks
the adapter parameter names and their order against the current model.
- Uses the shared training LoRA writer to export only the student.
Z-Image normalizes exported LoRA keys and resolves alpha in its own
model directory. Both inference modes reuse the existing framework
loader.
- Uses the same Z-Image path for startup and runtime Separate adapters.
A switch replaces the full set of branches, including input and output
projections. If registration fails, the model restores the previous
adapter from its live tensors.
- Reuses the image inference loop for optional, same-noise base, student
and teacher comparisons. Validation is off by default.

## Usage

Set the model and dataset paths in
`lightx2v_train/configs/train/d_opsd/z_image_turbo.yaml`. The training
JSONL format and optional validation inputs are documented in
`lightx2v_train/docs/d_opsd.md`.

For the Millennium example, set `data.train.data_root` to the
`dataset_d_opsd/` directory in
[LightX2V_train_data_examples](https://github.com/ModelTC/LightX2V_train_data_examples).
The preset resolves both JSONL paths automatically.

```bash
cd lightx2v_train
CUDA_VISIBLE_DEVICES=0 bash scripts/run_z_image_turbo_d_opsd.sh
```

The BF16 preset uses one image per microbatch, four accumulation steps
and 1,000 optimizer updates on one GPU.

### Inference

Set `lora_configs[0].path` in `configs/z_image/z_image_turbo_t2i.json`
to the exported
`checkpoint-XXXXXXXXX/student_lora/pytorch_lora_weights.safetensors`.
Use `lora_mode: "merge"` to fold the adapter into dense weights or
`lora_mode: "separate"` to switch a single adapter at runtime. The
Z-Image runner reads alpha from the file. With the BF16 preset, leave
lazy loading and block offload disabled. Between requests, call
`pipe.runner.switch_lora(path, strength=1.0)` to replace a single
adapter or `pipe.runner.switch_lora("")` to unload it. Check the return
value before generating. Direct weight deltas (`.diff`) require Merge.
See `scripts/z_image/README.md` for the JSON example.

## Verification

- Ran `pre-commit run --all-files` and `git diff --check`.
Qwen-Image-2.1 and the shared inference modules match upstream.
- Checked the D-OPSD restore function on real Millennium checkpoints
with a CPU test harness. The current step-3 checkpoint restored all 476
tensors in each of the student, teacher, FP32 master and EMA sets
exactly. The older step-2 checkpoint with the PEFT wrapper prefix was
rejected before sampler restore.
- Compared all 276 BF16 linear layers on CPU with fixed inputs and the
original Z-Image-Turbo weights. The step-1000 and step-3 student
adapters both target 238 layers. Additional test adapters exercise ranks
16 and 1, attention-only targets, and input and output projections. Each
dynamic switch matched direct registration and an independent per-layer
calculation exactly.
- Verified that unloading and zero strength restore base outputs.
Invalid inputs and an injected failure after transformer registration
preserved the previous adapter and its strength. All 25 loader checks
passed.
- Checked the shared sampling loop against upstream with CFG on and off
and with default and custom sigmas.

### [a27a758](https://github.com/ModelTC/LightX2V/commit/a27a75835a4b92eebe9cbf0726159e6087703f5e)

- **作者**: qinxinyi
- **时间**: 2026-12-30T05:50:02Z
- **提交信息**: Add adaptive paste output and retry busy GPU locks in TBDub (#1931)

Follow-up to #1887.

TBDub can now export decoded reference frames and blending weights so
LightDubber can preserve detail around the edited mouth. The encoder
keeps its history across windows.

To write `<stem>.paste.npz` alongside the video, set
`tbdub_adaptive_paste=true`, `color_correction=false` and
`replace_border_latents=false`. Adaptive paste is off by default.

When `DUB_VRAM_LOCK` is busy, TBDub retries every 100 ms for up to 30
minutes.

Tested on an H200 with a 6-second FP8 Student clip using `fp8-triton`.
With adaptive paste off, all 150 decoded frames matched main. With it
on, LightDubber read the reference frames and 38 weight maps and
composited all 150 crops. Lock contention and simulated timeout tests
passed.

### [13b6c30](https://github.com/ModelTC/LightX2V/commit/13b6c30bb0b7c61ba101416807a4db6ef73c89f0)

- **作者**: qinxinyi
- **时间**: 2026-12-30T05:29:08Z
- **提交信息**: Reduce peak VRAM usage for single-GPU TBDub inference (#1887)

When LightDubber and TBDub share a GPU, set `DUB_VRAM_LOCK` to the same
file path in both processes so that vocal separation and lip-sync
rendering take turns. TBDub also decodes video in chunks during warmup
and inference, preserving the VAE’s temporal cache across chunks.
Leaving the variable unset keeps the default behavior.

Tested on an H200 with the same 6-second clip and seed. With warmup
enabled in both modes, all 150 frames were identical.

In a separate run with warmup disabled, LightDubber and TBDub handled 8
concurrent jobs with a combined peak of 18.3 GiB of VRAM, excluding the
external speech synthesis service.

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-31
**监控日期**: 2026-12-30
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35214
- **最后更新**: 2026-12-30T22:27:26Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-31
**监控日期**: 2026-12-30
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40342
- **最后更新**: 2026-12-31T02:44:46Z

## 提交统计

- **昨日提交总数**: 139
- **提交者数量**: 81
- **主要提交者**: Po-Han Huang (NVIDIA), Richard Wang, 周奇安

## AI分析总结

# sgl-project/sglang 昨日提交综合分析

## 一、主要更新类型

昨日共 139 个提交，分布为：性能优化约 35%，集中在采样调度、MoE、Attention 内核、FlashInfer、FP8/MXFP4 量化等热点路径；Bug 修复约 30%，覆盖 KV 缓存正确性、多模态与扩散模型、工具调用解析、流水线并行（PP）、CUDA Graph 等；功能新增约 15%，包括 GLM/LoopLM 稀疏 MLA 内核、kv-canary 校验能力、新模型（Ling-3.3-flash、FLUX.2-klein）与新量化格式（Ascend A5 MXFP4 KV cache、W4A4C8）；其余为测试、文档与重构，含一次较大规模的 ROCm 清理及权重加载器 V2 旧路径移除。

## 二、关键变更与项目方向

- **kv-canary 主线**：十余个提交为静态 KV 池引入标签、指纹与前缀校验，在调度提交、注意力读取、KV 传输各环节验证缓存内容，是投机解码与分块预填充可靠性的基石。
- **Disaggregated 推理深化**：新增 JIT decode 分配策略、非阻塞 metadata 回读与 ZMQ 发送卸载，降低分布式调度与通信开销。
- **投机解码与采样链路打磨**：EAGLE min_p 支持、SamplingBatchInfo 冻结缓存、bounded top-k 排序、draft slots 保留修复，持续压低每 token 延迟。
- **PP 生产级稳定化**：启动时预编译内核将首请求延迟从最多 3 秒降至零，配合动态 chunk 重试、线程本地 CUDA Graph 捕获修复，显著提升服务稳定性。
- **多硬件生态扩张**：NVIDIA（Blackwell/B200、SM90–SM12x）、AMD（MI350X/355X、gfx942、AITER）、Intel（XPU、AMX CPU 内核）、Ascend NPU（950 W4A4C8、MegaMoE 快速路径）四大平台同步优化，一天内覆盖十余个硬件组合。
- **多模态与扩散模型**：MAGI-2、视频预处理移出事件循环、IPC A2A 缓冲修复，项目正从纯 LLM 推理扩展到多模态生成场景。

## 三、对项目的影响

内核与调度级优化的累积可显著改善端到端延迟与吞吐，强化推理框架竞争力；kv-canary 等机制提升分布式 KV 缓存的可观测性与故障可诊断性，降低长上下文生产部署风险；多量化格式（NVFP4/MXFP4、W4A4C8）支持使 SGLang 在 Blackwell、Ascend 950 等新硬件上保持竞争力；工具调用解析补齐（Inkling 2、DeepSeek-V4.1 unknown tool 转发）与 Dynamo parsers v2 迁移改善了 agent 场景及路由层生态对接质量。工程质量方面，测试确定性修复、codeowners 更新与 CI 覆盖增强（Qwen3.5 LM-head、CPU CI）减少长期维护负担。

## 四、值得关注的技术点

- **标签随 KV 页迁移**：用轻量标签追踪页生命周期，共享表在最后读取者后释放，是精细内存管理范例。
- **FlashInfer batch-invariant MoE 量化扩展**：保持 batch 不变性（利于 CUDA Graph）前提下支持四种量化格式，工程价值高。
- **非阻塞 metadata 回读与 ZMQ 异步化**：将 GPU 元数据读取与网络发送解耦，是 disagg pipeline 的关键优化。
- **thread_local capture_error_mode**：解决 ViT/DFlash 辅助图捕获的并发污染问题。
- **DP gather/scatter 融合零填充**：减少 kernel 启动与带宽消耗的典型融合优化。
- **Mamba-2 SSD 前缀和逐层 log 衰减界**：修复混合架构数值稳定性问题。
- **skipped-think 答案恢复**：处理自然 EOS 时隐式推理块的答案回收，涉及流式多模式语义。
- **AI 辅助开发规模化**：多个提交由 Claude、Devin、Copilot 等协作完成，反映项目已采用 AI 结对编程。

## 五、整体发展影响

结合 README"面向 LLM 与多模态模型的快速推理"定位，昨日提交呈现三条脉络：一是通过内核与调度优化夯实性能护城河；二是以 kv-canary、PP、CUDA Graph 等建设生产级正确性与稳定性基础设施；三是横向扩展到扩散模型、四大硬件平台与新模型适配。SGLang 正从单一 LLM 推理引擎演进为覆盖多模态、多硬件、具备工业级可靠性的综合推理平台，为与 TensorRT-LLM、vLLM 的差异化竞争提供支撑。

## 详细提交记录

### [53c6433](https://github.com/sgl-project/sglang/commit/53c6433b0412b5fca7e63bb97c88b408ba8b4bb3)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-30T23:47:55Z
- **提交信息**: [Perf] sampling: Trim host CPU overhead in sampling launch and dispatch (#63211)

### [3cf0e08](https://github.com/sgl-project/sglang/commit/3cf0e08438082799b195972a8743a365eec55980)

- **作者**: Shangming Cai
- **时间**: 2026-12-30T23:43:22Z
- **提交信息**: [Fix] rust: Keep the reasoning split when a forced tool choice has no tool parser (#63332)

### [67f19a3](https://github.com/sgl-project/sglang/commit/67f19a30b0c1d0c17b55734ad3fee5fe66bef886)

- **作者**: Shangming Cai
- **时间**: 2026-12-30T23:09:09Z
- **提交信息**: [Fix] sgl-router: Backfill late prompt and cache usage in Anthropic message_delta (#63340)

### [dbd8260](https://github.com/sgl-project/sglang/commit/dbd82600620fd6f21a6ec73fa8f43a741822a985)

- **作者**: Yihao Wang
- **时间**: 2026-12-30T23:08:43Z
- **提交信息**: [Perf] moe: Reserve SMs in Blackwell MegaMoE for concurrent HiCache/HiSparse kernel IO (#57435)

### [67deb20](https://github.com/sgl-project/sglang/commit/67deb20b9613325082fb71c357544b0ad763ab9f)

- **作者**: Johnson
- **时间**: 2026-12-30T23:06:23Z
- **提交信息**: [Perf] [NVIDIA] dsv4: deterministic top-k v2 pool order, B200 pool admission and cluster floor (#60827)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>

### [f5b4a9c](https://github.com/sgl-project/sglang/commit/f5b4a9cabaf9b9bb2d69f40018c92bd236692f3d)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-30T22:45:50Z
- **提交信息**: [Refactor] cleanup: Fix ROCm arch-gate leaks, remove dead code and hot-path double checks, and deduplicate tests (#62409)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [4bd8a57](https://github.com/sgl-project/sglang/commit/4bd8a57b32185e5dc08372d71381be4eefe800eb)

- **作者**: Aarne Talman
- **时间**: 2026-12-30T22:40:36Z
- **提交信息**: [Doc] [AMD] cookbook: Add a Long Context recipe for GLM-5.4 on MI350X and MI355X (#63311)

### [e5ee323](https://github.com/sgl-project/sglang/commit/e5ee3233926e1e42df1a622c33905b1293494420)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:38:24Z
- **提交信息**: [Doc] kv-canary: Explain static cache checks, serving limits and diagnostics (#58936)

### [39082fe](https://github.com/sgl-project/sglang/commit/39082fe100939cf565b410292a133ae826fd02ee)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:37:56Z
- **提交信息**: [Fix] kv-canary: Enforce supported serving modes and temporarily reject Elastic EP (#57766)

### [a53ed8d](https://github.com/sgl-project/sglang/commit/a53ed8d72c0c248a15ea0716ac9ae597e8aff0bd)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:37:29Z
- **提交信息**: [Fix] kv-canary: Account for active bands, padded batches and pending results (#57772)

### [79147f7](https://github.com/sgl-project/sglang/commit/79147f743593535a6d9611f69ccaf2666a813291)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:37:01Z
- **提交信息**: [Fix] kv-canary: Release shared tables after the last forward reader (#57776)

### [9de99e6](https://github.com/sgl-project/sglang/commit/9de99e61f74b71dd6539f8ab3aa18cce869443e9)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:36:26Z
- **提交信息**: [Feat] kv-canary: Check retained target prefixes and known draft tokens (#57779)

### [10d4340](https://github.com/sgl-project/sglang/commit/10d4340c7ccc298c5d0395fa6b3eefba1380e771)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:35:58Z
- **提交信息**: [Fix] kv-canary: Check target token prefixes at scheduler commit (#57773)

### [9a15d22](https://github.com/sgl-project/sglang/commit/9a15d224ba820259f4afc68bb3ef99614d97eb9c)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:35:18Z
- **提交信息**: [Fix] kv-canary: Verify cached contents at the slots attention reads (#57774)

### [cf4b57a](https://github.com/sgl-project/sglang/commit/cf4b57a0634ae3e26e6288e1df2f5445276251f8)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:33:17Z
- **提交信息**: [Feat] Attention: Share prepared physical rows through IterationIds (#57780)

### [1006191](https://github.com/sgl-project/sglang/commit/10061912349e8b6d2be241e81cb65e6826ff0bd2)

- **作者**: Chunan Zeng
- **时间**: 2026-12-30T22:33:14Z
- **提交信息**: [Perf] [NVIDIA] flashinfer: Skip the split-KV merge for single-chunk decode graphs (#62619)

### [79ffda8](https://github.com/sgl-project/sglang/commit/79ffda8bb2842fdb66dc0ba5aa2fe799d4b5dc35)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:32:48Z
- **提交信息**: [Fix] kv-canary: Preserve labels through CPU retraction and restore (#57765)

### [5262d32](https://github.com/sgl-project/sglang/commit/5262d32c997e1bb4b1e9f9d5a7057e41d41ee3a0)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:32:19Z
- **提交信息**: [Refactor] kv-canary: Share a single label across forward checks and KV transfers (#57769)

### [f95a044](https://github.com/sgl-project/sglang/commit/f95a044db279482dfd2fb523e75a33ac1b6e5c28)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:31:17Z
- **提交信息**: [Feat] kv-canary: Transfer labels with KV pages between prefill and decode (#57768)

### [a8e407e](https://github.com/sgl-project/sglang/commit/a8e407e49461ca9c18611abd74c3c03d3fad1608)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:30:49Z
- **提交信息**: [Refactor] kv-canary: Select label rows and fingerprint sources for static KV pools (#57770)

### [3308fd3](https://github.com/sgl-project/sglang/commit/3308fd39a4a6bb28fd759b10ce07d040bcc88125)

- **作者**: caihuali95
- **时间**: 2026-12-30T22:30:17Z
- **提交信息**: [Refactor] kv-canary: Support paged labels and segmented KV fingerprints (#57767)

### [6d1222c](https://github.com/sgl-project/sglang/commit/6d1222c9457ee3bd0f8b8bcb7fa3515f3337bb68)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-30T20:29:19Z
- **提交信息**: [Refactor] rust: Migrate streaming and unary tool call parsing to Dynamo parsers v2 (#60268)

Signed-off-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [e3bba95](https://github.com/sgl-project/sglang/commit/e3bba95b973c0e8e0daac5ce0ba0f8b8d6828799)

- **作者**: Aarne Talman
- **时间**: 2026-12-30T19:35:20Z
- **提交信息**: [Doc] [AMD] cookbook: Run GLM-5.4's dense MXFP8 weights as block FP8 in the MI350X / MI355X low-latency recipe (#63002)

### [b700fc2](https://github.com/sgl-project/sglang/commit/b700fc2417562eeb821be0adaaf065900ba30f6a)

- **作者**: Bingxu Chen
- **时间**: 2026-12-30T19:11:06Z
- **提交信息**: [Test] [AMD] diffusion: Spy on the FP8 quantizer in the GQA fallback test (#63312)

Co-authored-by: bingxche <195740905+bingxche@users.noreply.github.com>

### [95d5f4a](https://github.com/sgl-project/sglang/commit/95d5f4ad8a60cae7cc33f1787dd3193b3d6b6016)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-30T16:55:43Z
- **提交信息**: [Fix] quantization: Let GPT-OSS MXFP4 start with --load-format dummy at tp 4/8 (#55767)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [9f3fe65](https://github.com/sgl-project/sglang/commit/9f3fe659507e3c42bb24b87d2277809d55f56288)

- **作者**: Benjamin Truong
- **时间**: 2026-12-30T16:54:47Z
- **提交信息**: [Perf] attention: Skip unused FlashInfer decode host indptr and reuse its buffer (#60360)

### [34b9b94](https://github.com/sgl-project/sglang/commit/34b9b94ef1ebd29d44ba0782a754db7bde6fe450)

- **作者**: WenhaoZhang
- **时间**: 2026-12-30T15:52:00Z
- **提交信息**: [Doc] [NVIDIA] diffusion: Clarify single-GPU host memory for MAGI-2 INT4 (#63290)

Signed-off-by: niehen6174 <1639206518@qq.com>

### [576445c](https://github.com/sgl-project/sglang/commit/576445ce042534992051691e10e42d5f41e78838)

- **作者**: Ratish P
- **时间**: 2026-12-30T14:36:59Z
- **提交信息**: [Perf] [NVIDIA] dsv41-flash: Score only candidate blocks in Hopper decode (#63150)

### [03164bb](https://github.com/sgl-project/sglang/commit/03164bb2075ea7381016cbcb2fb741ce080781e9)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-30T14:15:30Z
- **提交信息**: [Fix] tests: Remove obsolete Responses tokenizer argument

Follow-up to #57043. Its Responses regression test still passes a tokenizer positionally after the helper dropped that parameter, binding the mock to `output_logprobs` and causing a Pydantic list validation error.

Remove that obsolete argument and use the existing `None` logprobs default. This deletes one test line; production code and both constrained/unconstrained streaming assertions are unchanged.

Validation: the exact failure reproduces on the original squash merge, the subsequent fixture hotfix, current main and the reported failing checkout. The merge parent lacks the new case and passes its existing Responses suite. With this correction, the full Responses suite passes 62 tests and 81 subtests.

### [f238cac](https://github.com/sgl-project/sglang/commit/f238cac88974bfa8219120aaf2e3514112c81987)

- **作者**: Mick
- **时间**: 2026-12-30T14:03:34Z
- **提交信息**: [Doc] diffusion: Fix Local AI cookbook recipes for MiniMax-H3, Wan2.2, and Qwen-Image 2.1 (#63263)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [bab3ddd](https://github.com/sgl-project/sglang/commit/bab3ddd0d0a280e9370d0101e43f0f0c8c3f459e)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-30T13:55:29Z
- **提交信息**: [Feat] kernels: Add GLM LoopLM dual-bank sparse MLA, DSA indexer, MXFP8 GEMM, and MoE kernels (#61882)

Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>
Co-authored-by: Cheng Wan <54331508+ch-wan@users.noreply.github.com>
Co-authored-by: Chunan Zeng <zcnrex@gmail.com>
Co-authored-by: Liangsheng Yin <lsyincs@gmail.com>
Co-authored-by: Shijin Zhang <75300765+Dovis01@users.noreply.github.com>
Co-authored-by: Shuwen Wang <47200617+alphabetc1@users.noreply.github.com>
Co-authored-by: Vineel Bhat <vineel.bhat@modal.com>
Co-authored-by: Wangyuane <352776470+Wangyuaneee123@users.noreply.github.com>
Co-authored-by: at0rp1d0i-cell <at0rp1d0i@gmail.com>
Co-authored-by: yz-wqf <qingfu.wei@radixark.ai>

### [a28a24c](https://github.com/sgl-project/sglang/commit/a28a24ca82983dd69ca66e98bccab400053eb26e)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-30T13:47:38Z
- **提交信息**: [Fix] tests: Complete Qwen4 tokenizer EOS fixture

Follow-up to #57043. The Qwen4 reasoning-gate test constructs the real chat serving/parser path with a tokenizer fixture that lacks `eos_token_id`, causing an AttributeError after parser setup began reading that standard tokenizer field.

Declare the fixture EOS from its existing `<|im_end|>` token map. This changes one test fixture line; production code and all five prompt-state assertions are unchanged.

Validation: the exact test passes on the #57043 merge parent and fails on its squash commit and current main; the fixture correction restores the test and all five subcases. The full Chat serving suite passes 176 tests and 313 subtests; the exact regression test passes all five subcases. Python compilation and diff checks pass.

### [6a769e7](https://github.com/sgl-project/sglang/commit/6a769e70431b103248d5524e13a8c78b04f1ecf8)

- **作者**: Mark Zhu
- **时间**: 2026-12-30T13:31:19Z
- **提交信息**: [Perf] [NVIDIA] mrope: Use the fused kernel for 1-D text positions (#61383)

### [888fe3a](https://github.com/sgl-project/sglang/commit/888fe3a7c5315b1c29958e5d2207e1f3d5b13909)

- **作者**: amazing
- **时间**: 2026-12-30T13:31:08Z
- **提交信息**: [Fix] attention: Bound per-step log decay in the Mamba-2 SSD prefix sum (#62386)

Signed-off-by: amazingljd <167693391+amazingljd@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [191868c](https://github.com/sgl-project/sglang/commit/191868cebf2e529ed03d0d44833cac1d8e4f0c9b)

- **作者**: Ryn Wang
- **时间**: 2026-12-30T13:30:58Z
- **提交信息**: [Perf] [NVIDIA] fp8: Align SM12x block-fp8-as-MXFP8 gate with b12x K%128 requirement (#58710)

Signed-off-by: rynnwang <rynnwang@tencent.com>

### [ca9dc55](https://github.com/sgl-project/sglang/commit/ca9dc5533239d7c1e76116362b2bd3038e191755)

- **作者**: iLeGend
- **时间**: 2026-12-30T12:50:37Z
- **提交信息**: [Fix] dcp: fix prefix selection for mixed-batch rows (#52139)

Co-authored-by: youzhi <jinyouzhi@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [91a8556](https://github.com/sgl-project/sglang/commit/91a85562f06fc52233256057d85c353c521849a6)

- **作者**: WellyXY
- **时间**: 2026-12-30T12:47:39Z
- **提交信息**: [Feat] diffusion: Spill fused and reordered weights to files on discrete hosts that cannot hold the checkpoint (#60633)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [4979d47](https://github.com/sgl-project/sglang/commit/4979d47fd345737f8c2d7016d784d3c3fa41646b)

- **作者**: Ruilin Gao
- **时间**: 2026-12-30T12:40:05Z
- **提交信息**: [Fix] diffusion/lora: Avoid extra host copies when restoring resident weights (#52585)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Tan Xinhao <97723528+XinhaoTheo@users.noreply.github.com>

### [4910787](https://github.com/sgl-project/sglang/commit/49107878f41c08641790cc96729a0c7d496cc0e0)

- **作者**: Quanfeng Li
- **时间**: 2026-12-30T12:39:50Z
- **提交信息**: [Fix] diffusion/ming-image: Honor the encoder parallel policy (#59479)

### [a3411f5](https://github.com/sgl-project/sglang/commit/a3411f507d91cd96f1d20358a6cc665c803bcf8f)

- **作者**: liangkw16
- **时间**: 2026-12-30T12:39:40Z
- **提交信息**: [Perf] diffusion/ltx2-vae: Fix use_slicing zip bug, defer Upsampler3d residual, and fuse AdaLN norm+SiLU (#63070)

### [51a9598](https://github.com/sgl-project/sglang/commit/51a9598d4d12ffa36bf304eeaa9e93fb83caaf6d)

- **作者**: 周奇安
- **时间**: 2026-12-30T12:39:30Z
- **提交信息**: [Fix] diffusion: honor selected GPU IDs during early peer initialization (#56345)

Co-authored-by: forrestl <forrestl@nvidia.com>

### [fa65955](https://github.com/sgl-project/sglang/commit/fa659559df88c843e98f868d662ef7d6a3e037fe)

- **作者**: Fengwei Zhang
- **时间**: 2026-12-30T12:39:12Z
- **提交信息**: [Perf] attention: Reduce SM80 register spills in Triton extend attention with score_mod (#61868)

### [4adb525](https://github.com/sgl-project/sglang/commit/4adb52550231b648c8a55efd834087464f001cd1)

- **作者**: ashwini rathi
- **时间**: 2026-12-30T12:27:51Z
- **提交信息**: [Fix] llama4: Bound the RoPE table by the served context length (#63191)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [7ba1729](https://github.com/sgl-project/sglang/commit/7ba172945eb2a295d099e2ee76a36af75f13b517)

- **作者**: guangli_Liu
- **时间**: 2026-12-30T12:27:42Z
- **提交信息**: [Perf] [NVIDIA] moe_front: Add Kimi-K3 B300 SXM6 AC epilogue and strategy tuning tables (#63050)

### [b8e9ad1](https://github.com/sgl-project/sglang/commit/b8e9ad17e684d2841b1c430c668d8780c2dc1193)

- **作者**: Xiaoyuan Wang
- **时间**: 2026-12-30T12:27:32Z
- **提交信息**: [Fix] [Intel] cpu-kernels: Fix NaN in GDN prefill with strong decay (#63172)

Co-authored-by: Xiaoyuan Wang <174581044+XiaoyuanWang111@users.noreply.github.com>

### [99314d7](https://github.com/sgl-project/sglang/commit/99314d7d8feb13f68d7ad370c71ba007de357e03)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-30T12:23:59Z
- **提交信息**: Fix skipped-think answer recovery on natural EOS (#57043)

Recover answers in implicitly template-opened reasoning blocks when generation ends on natural EOS, for Chat Completions and Responses in streaming and non-streaming modes.

Exclude explicit reasoning markers, continuations, user stops, truncation, aborts, and effective installed answer grammars. Preserve specialized parser behavior and existing force_nonempty_content semantics. Streaming recovery replays content because emitted reasoning cannot be retracted.

Fixes #37645.

### [0813cb2](https://github.com/sgl-project/sglang/commit/0813cb28980bf6a3023e0d3a322bf34317bdbeea)

- **作者**: Arthur Cheng
- **时间**: 2026-12-30T12:09:33Z
- **提交信息**: [Fix] multimodal: Accept tensor video frames in Gemma 4 and InternVL (#59523)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [538df49](https://github.com/sgl-project/sglang/commit/538df494b6d64788a669f3321a9d7bf958223a64)

- **作者**: dryu-nv
- **时间**: 2026-12-30T12:09:01Z
- **提交信息**: [Fix] function_call: emit repeated GLM and GLM47 arguments only once (#62875)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [1a9b8fb](https://github.com/sgl-project/sglang/commit/1a9b8fb0652df7935e1163e42cc6b29ccdc120b0)

- **作者**: dryu-nv
- **时间**: 2026-12-30T11:55:42Z
- **提交信息**: [Doc] nemotron-decision: Explain how SGLang splits packed reads (#62907)

Co-authored-by: Donghan Ryu <196259677+dryu-nv@users.noreply.github.com>

### [b18bac0](https://github.com/sgl-project/sglang/commit/b18bac0075b7efdfa15a639a6d5e09c3b9fde42c)

- **作者**: Lee Nau
- **时间**: 2026-12-30T11:54:30Z
- **提交信息**: [CI] workflows: Fetch the partition model once and hand it to the stage shards (#62574)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [b50ae4b](https://github.com/sgl-project/sglang/commit/b50ae4b008abc62521953343b02100400817c091)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-30T11:53:26Z
- **提交信息**: [Fix] qwen4: Apply grammars when the prompt already closed thinking (#60192)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [12e1d4e](https://github.com/sgl-project/sglang/commit/12e1d4e56dbc1331abb52d538b1a791e099f6be7)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-30T11:52:39Z
- **提交信息**: [Test] rust-server: Cover text prompts over gRPC (#49193)

Signed-off-by: Phạm Phú Lợi <127595669+phphlio1@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [79ba16f](https://github.com/sgl-project/sglang/commit/79ba16f91035d90a9fe62ed624388a10521729f6)

- **作者**: Rahul Kumar
- **时间**: 2026-12-30T11:52:07Z
- **提交信息**: [Fix] modelopt: Load MIXED_PRECISION checkpoints without NVFP4 layers (#55392)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [79f5e58](https://github.com/sgl-project/sglang/commit/79f5e5866185e12ea2d95641eba68e17acdb80ff)

- **作者**: hachimitu-6221
- **时间**: 2026-12-30T11:50:07Z
- **提交信息**: [Perf] diffusion: Add bit-exact fused Snake/SnakeBeta Triton kernel (#59441)

Signed-off-by: hachimitu-6221 <1344025998@qq.com>

### [eb9dcbe](https://github.com/sgl-project/sglang/commit/eb9dcbe8863cf283d64664c7170d765c3cb7b533)

- **作者**: Leo Liu
- **时间**: 2026-12-30T11:48:33Z
- **提交信息**: [Perf] [NVIDIA] moe: Reuse FP8 scales across masked DeepGEMM routes (#62723)

Co-authored-by: leoliujunlin <25323443+leoliujunlin@users.noreply.github.com>

### [93967c1](https://github.com/sgl-project/sglang/commit/93967c1763deabf7cdf7979dcc296292431b7fff)

- **作者**: Tianle Wang
- **时间**: 2026-12-30T11:34:59Z
- **提交信息**: [Perf] [AMD] GLM-5.3-Flash: Score the k-pool prefill indexer with FlyDSL fp8_mqa_logits and cut decode launches on gfx942 (#59785)

### [60a5626](https://github.com/sgl-project/sglang/commit/60a56264e8906a347e8d1b7356b9b60d691d2afa)

- **作者**: Elizaveta Martirosian
- **时间**: 2026-12-30T11:12:35Z
- **提交信息**: [Feat] [NPU] Diffusion: Add HiDream-O1-Image support (DEV, DEV-2604, and FULL TI2I) (#45137)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>
Co-authored-by: OrangeRedeng <sae.20@bk.ru>

### [06d9ac6](https://github.com/sgl-project/sglang/commit/06d9ac6a7da376b85e30d7f8e46031d92bbbd0a1)

- **作者**: WenhaoZhang
- **时间**: 2026-12-30T10:50:50Z
- **提交信息**: [Perf] diffusion: optimize MAGI-2 INT4 and NVFP4 expert streaming on RTX (#62942)

Signed-off-by: niehen6174 <1639206518@qq.com>

### [1da0f49](https://github.com/sgl-project/sglang/commit/1da0f49432dad62cb05c814c56dcd78bd9b4d481)

- **作者**: Shri Rajamanikandan Vasudevan
- **时间**: 2026-12-30T10:14:20Z
- **提交信息**: [Fix] spec: Fold pending GDN ReplaySSM history before mixed chunked prefill steps (#57810)

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>

### [6959031](https://github.com/sgl-project/sglang/commit/695903161e9d89a3117805ab9fc4756ff45adf4a)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-30T09:45:35Z
- **提交信息**: [Test] sampling: Simplify unit tests against frozen `SamplingBatchInfo` (#63200)

### [1fb798a](https://github.com/sgl-project/sglang/commit/1fb798a7116e6d2941bd506aac3106e2945525fe)

- **作者**: shangwen
- **时间**: 2026-12-30T09:18:24Z
- **提交信息**: [Fix] pp: Clear the local draft when skipping a middle chunk’s output (#59535)

Co-authored-by: shangwen <4383034+shangwen@users.noreply.github.com>

### [876f377](https://github.com/sgl-project/sglang/commit/876f3778ded650684fbd8c0996495492f04a5e91)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-30T09:15:01Z
- **提交信息**: [Fix] [AMD] quark: Support no-alpha clamped SiLU in the W4A16 MXFP4 MoE (GLM-5.3-Flash) (#62229)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [fd58213](https://github.com/sgl-project/sglang/commit/fd58213b41dd044f11691e69596fca3334ba4cd6)

- **作者**: Mick
- **时间**: 2026-12-30T09:13:58Z
- **提交信息**: [Doc] cookbook: Add Blackwell Online FP8 and SM100 auto-attention updates for Wan2.2 and MiniMax-H3 (#63160)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [5e72a44](https://github.com/sgl-project/sglang/commit/5e72a440b01bf84a91fbcfd1f14a9a4de6e70d0d)

- **作者**: Shangming Cai
- **时间**: 2026-12-30T09:10:21Z
- **提交信息**: [CI] codeowners: Update code owner for embedding cache paths (#63193)

### [2d4561a](https://github.com/sgl-project/sglang/commit/2d4561a699e3845fb3538e82daa56d6d08eed282)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-30T09:08:53Z
- **提交信息**: [Fix] deepseek-v4.1: Honor unknown tool forwarding in Chat Completions (#58709)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [df381a0](https://github.com/sgl-project/sglang/commit/df381a05b84ff7214adb2f90e724927fca3dc37b)

- **作者**: Serge Panev
- **时间**: 2026-12-30T09:07:38Z
- **提交信息**: [Fix] [NVIDIA] deepseek_v4: Use flashinfer_cutlass for hybrid NVFP4 MoE on SM110/SM120 (#56604)

Signed-off-by: Serge Panev <spanev@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [8d5f21a](https://github.com/sgl-project/sglang/commit/8d5f21a150430185be217d22b8c35aaaeadf8f22)

- **作者**: Guodong Zeng
- **时间**: 2026-12-30T09:06:37Z
- **提交信息**: [Feat] [NVIDIA] diffusion: Load FLUX.2-klein NVFP4 checkpoints natively (#56006)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Artur Kasymov <akasymov@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [45c7377](https://github.com/sgl-project/sglang/commit/45c7377395d6df1b2a5f53868b037524be3e2dd7)

- **作者**: Serge Panev
- **时间**: 2026-12-30T09:05:33Z
- **提交信息**: [Fix] [NVIDIA] spec: Allow min_p for CUDA EAGLE and EAGLE3 chains (#60413)

Signed-off-by: Serge Panev <spanev@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [1931c00](https://github.com/sgl-project/sglang/commit/1931c00fe1fef0122d270747956e5ea78ff6cdae)

- **作者**: dryu-nv
- **时间**: 2026-12-30T09:04:52Z
- **提交信息**: [Fix] sglang-processor: Preserve literal think tags in GLM and Qwen3 tool arguments (#62456)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [b51281d](https://github.com/sgl-project/sglang/commit/b51281d33ca04a52813fcc32fc78a89d76073531)

- **作者**: Xia Weiwen
- **时间**: 2026-12-30T08:32:39Z
- **提交信息**: [Feat] mamba: Support strided destination conv-state pools in the conv-window scatter (#47876)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [b51bb22](https://github.com/sgl-project/sglang/commit/b51bb2278b79557e471a640fdffbcd2090a46602)

- **作者**: wangwenmingaa
- **时间**: 2026-12-30T08:31:27Z
- **提交信息**: [Fix] pp: Retry invalid dynamic chunk fits after startup stalls (#58457)

### [66c73ae](https://github.com/sgl-project/sglang/commit/66c73aedf5a377331a89a5c903868017a74d2094)

- **作者**: Yuhao Yang
- **时间**: 2026-12-30T08:05:51Z
- **提交信息**: [CI] kimi_k3: Retire legacy Kimi-K3 B300 nightly E2E tests (#63136)

### [5ec993c](https://github.com/sgl-project/sglang/commit/5ec993c08352c92ee0d4f5b5758f91b92300aec7)

- **作者**: EdwardXuy
- **时间**: 2026-12-30T08:05:37Z
- **提交信息**: [CI] [NPU] nightly: Re-enable the Kimi-K3 32P multi-node mix suites (#63085)

### [a051439](https://github.com/sgl-project/sglang/commit/a0514398a3c5d35c02da02590364d29c5ef3ecba)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-30T07:59:28Z
- **提交信息**: [Perf] [AMD] minimax: Add the TP8 shapes of MiniMax-M3.1-Flash to the gfx942 small-batch FP8 GEMM (#62764)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [335d02c](https://github.com/sgl-project/sglang/commit/335d02cd96fc13f2d12cc996dc5256cb9421225c)

- **作者**: YAMY
- **时间**: 2026-12-30T07:56:27Z
- **提交信息**: [Perf] pp: Run small prefill batches once at start so their kernels are compiled (#63027)

With pipeline parallelism, the first very small prefill batches on a server compiled their kernels while the requests waited, for up to 3 s.

Start-up now runs these small batches once, so the kernels are compiled before the server takes requests. The code that serves requests does not change. The step takes 6 to 17 s with an empty kernel cache on the two models measured.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [e19fb0f](https://github.com/sgl-project/sglang/commit/e19fb0f1ff3da9553346485c6c81dddc386a5d10)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-30T07:55:33Z
- **提交信息**: [Perf] sampling: Freeze `SamplingBatchInfo` and cache it in `DecodeRows` (#63121)

### [25e6957](https://github.com/sgl-project/sglang/commit/25e6957dc9bd1891268dd726d432f72a2e9eaa35)

- **作者**: Yuhao Yang
- **时间**: 2026-12-30T07:50:36Z
- **提交信息**: [Fix] kimi_k3: Use linear projection for non-AITER MoonViT patch embedding (#62920)

### [323d84f](https://github.com/sgl-project/sglang/commit/323d84f6e05cbf283cb880151f8d0ba3c953fd19)

- **作者**: garry569
- **时间**: 2026-12-30T07:49:14Z
- **提交信息**: [Fix] trtllm_mha: Limit the folded GQA group size for ENCODER_ONLY verify (#62799)

Co-authored-by: garry569 <324435785+garry569@users.noreply.github.com>

### [5da14ce](https://github.com/sgl-project/sglang/commit/5da14ce723b7c3ac6b996e5ebdb27ebdaaa38546)

- **作者**: wanerlee
- **时间**: 2026-12-30T07:28:29Z
- **提交信息**: [Feat] [NPU] dsa: Support MXFP4 KV cache on Ascend A5 (#62780)

### [f46066d](https://github.com/sgl-project/sglang/commit/f46066de66c5f2e5d18d0e873824a02837bae23a)

- **作者**: Mick
- **时间**: 2026-12-30T07:17:08Z
- **提交信息**: [Refactor] VLM: Share vision patch layouts and interpolation grids (#58851)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4a986c9](https://github.com/sgl-project/sglang/commit/4a986c9dfd8b66ad014cee38b19dbb0142d53651)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-30T07:13:38Z
- **提交信息**: [Fix] dsa: Pin cross-stream indexer tensor lifetimes during CUDA graph capture (#62262)

### [e8dc92a](https://github.com/sgl-project/sglang/commit/e8dc92a8102bc5477882bc2ff63824e2e4b0d489)

- **作者**: yuchengliu1
- **时间**: 2026-12-30T07:11:50Z
- **提交信息**: [Feat] [Intel] xpu_kernel: update sglang-kernel-xpu to 0.9.0 (#62355)

### [60a088a](https://github.com/sgl-project/sglang/commit/60a088a3603a48600f3e48961ab4182fe9b5d9c7)

- **作者**: ashwini rathi
- **时间**: 2026-12-30T06:51:30Z
- **提交信息**: [CI] [Intel] ci/xpu: Drop the unused checkpoint-engine install step (#63103)

### [74cee8b](https://github.com/sgl-project/sglang/commit/74cee8b0f9cb3726c09fb78b1aa17b34cfbfa85f)

- **作者**: Rio
- **时间**: 2026-12-30T06:40:21Z
- **提交信息**: [Feat] [Ascend] skills: Add a workflow for bringing up text models on NPU (#62279)

Co-authored-by: kyrotiko <yy417168602@gmail.com>
Co-authored-by: pengpengR <851560551@qq.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [ce6cfbe](https://github.com/sgl-project/sglang/commit/ce6cfbec00c56368a07dd94e46500efb0930d4a9)

- **作者**: jarvaini
- **时间**: 2026-12-30T06:29:16Z
- **提交信息**: [Perf] [AMD] dflash: Run the MLA fp8 draft through the split-KV window kernel (#58747)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [50959bb](https://github.com/sgl-project/sglang/commit/50959bb21dd84668beefca1a3f48fba579039e40)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-30T06:23:17Z
- **提交信息**: [Test] ci: Raise `--mem-fraction-static` in GLM-5.2 sharded HiCache test (#63124)

### [6044c08](https://github.com/sgl-project/sglang/commit/6044c080135859e557282dbfb945d7e8968ff466)

- **作者**: andyluo7
- **时间**: 2026-12-30T06:16:34Z
- **提交信息**: [Perf] [AMD] diffusion: Skip FP8 quantization before AITER attention fallback (#62790)

### [b65b443](https://github.com/sgl-project/sglang/commit/b65b443e7923fe08fdf82350c207defeb9368413)

- **作者**: qiuhongchen
- **时间**: 2026-12-30T06:15:49Z
- **提交信息**: [Fix] [NPU] moe: Mask capacity-padded rows in MegaMoE fast prep when token count is absent (#62711)

### [e9510ab](https://github.com/sgl-project/sglang/commit/e9510ab0e0f38b9ba700119fa93972b1706d35ed)

- **作者**: Kevin Mi
- **时间**: 2026-12-30T06:08:11Z
- **提交信息**: [Feat] [AMD] kernel_plugins: Select a model forward backend on ROCm (#62626)

Signed-off-by: Kevin Mi <45493463+kevin-mii@users.noreply.github.com>

### [d3ab8e3](https://github.com/sgl-project/sglang/commit/d3ab8e3ffb85788a6d5c7360d9c38723c1fdddf4)

- **作者**: Jessica Zhong
- **时间**: 2026-12-30T06:07:42Z
- **提交信息**: [Perf] sampler: Keep the bounded top-k sort when capturing the sampling mask (#63042)

### [da47eeb](https://github.com/sgl-project/sglang/commit/da47eebfe44884321e742c29ea2654d8bebbc768)

- **作者**: dryu-nv
- **时间**: 2026-12-30T05:51:28Z
- **提交信息**: [Fix] tool-call: Resolve the Inkling 2 parser in the native server (#63018)

Co-authored-by: Donghan Ryu <196259677+dryu-nv@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [411ef9f](https://github.com/sgl-project/sglang/commit/411ef9feba0ada6b96a87be59f604bf940ad08ee)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-30T05:51:11Z
- **提交信息**: [Feat] models: Support Ling-3.3-flash hybrid attention and vision-language models (#62981)

Co-authored-by: JustinTong0323 <JustinTong0323@users.noreply.github.com>

### [a68557a](https://github.com/sgl-project/sglang/commit/a68557ada93067ab6294763e63fea33f659fb4c7)

- **作者**: BESzbing
- **时间**: 2026-12-30T05:44:41Z
- **提交信息**: [Test] kernels: Cover the Hy4 iHC fused post+pre+RMSNorm paths (#51997)

Co-authored-by: BESzbing <62474292+mlleo@users.noreply.github.com>
Co-authored-by: BESzbing <BESzbing@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [ec69122](https://github.com/sgl-project/sglang/commit/ec69122b9fedf5bfeaa8a964590b1226a9c3e4c5)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-30T05:37:58Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches (InferenceX main 80b988cd, 9 overlays, native sgl-router) (#63105)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [efb13ec](https://github.com/sgl-project/sglang/commit/efb13ec7f0c2924fad16d4f16720665fafa0ddf1)

- **作者**: EddieTzy
- **时间**: 2026-12-30T05:31:13Z
- **提交信息**: [Perf] attention: Skip redundant tile reductions in unified causal SWA (#62731)

### [138122f](https://github.com/sgl-project/sglang/commit/138122feda2ed47a1c586864973f1c95de716f9d)

- **作者**: Ma Mingfei
- **时间**: 2026-12-30T05:28:59Z
- **提交信息**: [Perf] [Intel] cpu-kernels: Optimize GDN/KDA prefill, decode & MTP verify and add intel_amx linear attention backend (#62804)

### [bad2669](https://github.com/sgl-project/sglang/commit/bad26690448bf610db8bd0dd609c6a5099a1abcb)

- **作者**: JIANGBOFENG
- **时间**: 2026-12-30T05:19:37Z
- **提交信息**: [Perf] [NVIDIA] kernels: Parallelize small-batch HC combine across branches on SM90 (#58393)

### [5fb9bf1](https://github.com/sgl-project/sglang/commit/5fb9bf1a4cd15fb28d13d14efdde1b7037cc700d)

- **作者**: Mick
- **时间**: 2026-12-30T05:19:29Z
- **提交信息**: [Perf] diffusion: Add lossless 30s activation chunking and SM90/SM10x direct-out BF16 linear for MAGI-2 Base (#62990)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [89fb904](https://github.com/sgl-project/sglang/commit/89fb904d7e19eaa413f1aea6651bc4dca91f2177)

- **作者**: em-dreyer
- **时间**: 2026-12-30T05:16:17Z
- **提交信息**: [Fix] simulator: Drop obsolete spec_aux_config from DCP pool sizing test (#62997)

### [6d17120](https://github.com/sgl-project/sglang/commit/6d17120ebfdf4954257cfa85e3bce82dab36045f)

- **作者**: metamergebot
- **时间**: 2026-12-30T04:41:22Z
- **提交信息**: [Feat] mem_cache: Decouple SWA L3 checkpoint spacing from the L1 resume grid (#62627)

Co-authored-by: cctry <cctry@users.noreply.github.com>

### [5dce72f](https://github.com/sgl-project/sglang/commit/5dce72faae8ccc236e8cbea3a1d1f7075f953e1b)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-30T04:22:11Z
- **提交信息**: [Refactor] model_loader: Remove SGLANG_ENABLE_WEIGHT_LOADER_V2 and v2 demo paths (#63093)

### [6470c45](https://github.com/sgl-project/sglang/commit/6470c455cbbc06f55608f75ef676d2ee3e04eb65)

- **作者**: Yuhao Yang
- **时间**: 2026-12-30T04:02:15Z
- **提交信息**: [Fix] cuda-graph: Use thread_local capture_error_mode for ViT and DFlash aux graphs (#62914)

### [1ca3ef1](https://github.com/sgl-project/sglang/commit/1ca3ef10e85190e1c4c8d71c3e61efaa2b6c3940)

- **作者**: Yuwei Sun
- **时间**: 2026-12-30T03:53:27Z
- **提交信息**: [Perf] engram: Extend all-to-all lookup to prefill CP (#50322)

### [91d0e37](https://github.com/sgl-project/sglang/commit/91d0e37fc7338bbacf39f26d03340a7f9cbd5382)

- **作者**: ashwini rathi
- **时间**: 2026-12-30T03:42:38Z
- **提交信息**: [Fix] mimo-audio: Load the audio tokenizer on the model's device (#62820)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [928b127](https://github.com/sgl-project/sglang/commit/928b1273fa12fba2071d6947860f336c10beee2a)

- **作者**: Jermaine Hua
- **时间**: 2026-12-30T03:38:14Z
- **提交信息**: [Fix] multimodal: Move blocking video preprocessing off the asyncio event loop (#54718)

### [235fa4e](https://github.com/sgl-project/sglang/commit/235fa4ea2b9c22f06292704ef0cd85c42dc19853)

- **作者**: hanwlax
- **时间**: 2026-12-30T03:29:53Z
- **提交信息**: [Fix] [NPU] attention: Fix DSpark acceptance length regression during graph replay (#62653)

### [633b390](https://github.com/sgl-project/sglang/commit/633b39010f9bacb3e22524db591fc570a01fb9a8)

- **作者**: Jin Xu
- **时间**: 2026-12-30T03:29:35Z
- **提交信息**: [Fix] nano_nemotron_vl: Keep audio spans separate across chat turns (#61108)

Signed-off-by: Jin Xu <jinx@nvidia.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [f6d4c0d](https://github.com/sgl-project/sglang/commit/f6d4c0d10529b17767b2bc0dc6aab980e4a21ca2)

- **作者**: Mick
- **时间**: 2026-12-30T03:18:50Z
- **提交信息**: [Perf] VLM/cache: Eliminate redundant tensor double-hashing across VLM processors (#61922)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [17c3707](https://github.com/sgl-project/sglang/commit/17c3707a455c50e231d069b88476135dd8da542d)

- **作者**: Kevin Mi
- **时间**: 2026-12-30T03:14:11Z
- **提交信息**: [Fix] [AMD] monokernel: Preserve exact decode CUDA graph sizes when padding is disabled (#63026)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [505aae9](https://github.com/sgl-project/sglang/commit/505aae9d37368f50c7ae191268aa781b40c1ca4e)

- **作者**: Jinn
- **时间**: 2026-12-30T03:10:36Z
- **提交信息**: [Fix] [AMD] dspark: Keep a plugin's draft sampler on TP vocab shards (#62785)

### [7ae24dc](https://github.com/sgl-project/sglang/commit/7ae24dc20fd0030884d3c206b7c1278c589063ae)

- **作者**: Mick
- **时间**: 2026-12-30T02:49:25Z
- **提交信息**: [Fix] speculative: Scale default max_running_requests on >=80GB GPUs (#61054)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4bcb716](https://github.com/sgl-project/sglang/commit/4bcb716126b01c3d3bee1002a8cc75d2ede3b2c3)

- **作者**: em-dreyer
- **时间**: 2026-12-30T02:47:30Z
- **提交信息**: [CI] tests: Fix device selection in precopy and DSpark unit tests (#63049)

### [7ef5382](https://github.com/sgl-project/sglang/commit/7ef5382c41b73348863087891bc6e9b0c8393997)

- **作者**: Mick
- **时间**: 2026-12-30T02:44:22Z
- **提交信息**: [Fix] diffusion: tighten HTTP request admission (#62962)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b1ec0e3](https://github.com/sgl-project/sglang/commit/b1ec0e3dbe2271ae401961b49c4de458d9cc7dda)

- **作者**: shyeh25
- **时间**: 2026-12-30T02:43:52Z
- **提交信息**: [Perf] [NVIDIA] muse_spark/comm: Widen SM103 all-gather norm rows and share fused finalize builds across M (#58261)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [33e7c4b](https://github.com/sgl-project/sglang/commit/33e7c4bc869cf9c52d3f68e764d0ec598ddaa86e)

- **作者**: Lee Nau
- **时间**: 2026-12-30T02:43:10Z
- **提交信息**: [CI] diffusion: Seed the inputs of the layernorm CPU-fallback test (#62911)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b071aeb](https://github.com/sgl-project/sglang/commit/b071aeb29daa5d128e7f48dd0d328721123087ff)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-30T02:40:49Z
- **提交信息**: [Fix] dspark: Preserve expert balancedness metrics during target verification (#57223)

### [6a5e882](https://github.com/sgl-project/sglang/commit/6a5e882dd22b2ad52a0e0bca1dd7713bdbd4a2f4)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-30T02:39:55Z
- **提交信息**: [Fix] dspark: Preserve verify cost in small SPS profiler sweeps (#57662)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [b7cd044](https://github.com/sgl-project/sglang/commit/b7cd044c48f46acd5c841e9af38cfad70f4c9c42)

- **作者**: NVShreyas
- **时间**: 2026-12-30T02:37:14Z
- **提交信息**: [Feat] nemotron_shortcut: Fused Top-K select for SDSA decode and verify rows (#58180)

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: audit <a@b>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [306afa4](https://github.com/sgl-project/sglang/commit/306afa4f349b3b84e329ebe7be39572be4a84145)

- **作者**: nvjullin
- **时间**: 2026-12-30T02:36:14Z
- **提交信息**: [Perf] dsa: Bound the decode / draft-extend page-table metadata grid (#56622)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [31109ce](https://github.com/sgl-project/sglang/commit/31109cea80afc51b8e67848dee8cd29bf21873ca)

- **作者**: YAMY
- **时间**: 2026-12-30T02:34:46Z
- **提交信息**: [Perf] hicache: Raise the Mamba state copy's CTA quota on NVLink-C2C hosts and load in 64 KiB units (#51068)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [9cd23e7](https://github.com/sgl-project/sglang/commit/9cd23e7ae0dc3ce9e464914d6bfe2dc07f2d7d68)

- **作者**: Mick
- **时间**: 2026-12-30T02:34:12Z
- **提交信息**: [Fix] cookbook: Preserve timestamp & sync frames when switching diffusion quality compare clips (#62932)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [3d982e1](https://github.com/sgl-project/sglang/commit/3d982e1907ccbb5867d532ae19e6af19508d7788)

- **作者**: nvjullin
- **时间**: 2026-12-30T02:30:49Z
- **提交信息**: [Perf] disaggregation: Add the just_in_time decode allocation policy (#48205)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Akhil Goel <akhilg@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [809050f](https://github.com/sgl-project/sglang/commit/809050f1a5da89d0df52db2c33965faa1086baec)

- **作者**: Weiliang Liu
- **时间**: 2026-12-30T02:28:41Z
- **提交信息**: [Perf] disagg: generalize non-blocking decode metadata readback and offload ZMQ send_metadata (#58968)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [8104758](https://github.com/sgl-project/sglang/commit/81047580c3711cb10f40cb2b3a3e43daa7ff1618)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-30T02:25:37Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches (InferenceX main b5084a57, 8 overlays) (#62777)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [4f6787d](https://github.com/sgl-project/sglang/commit/4f6787d7133b688c2f97eab91d7d739665dda548)

- **作者**: Mick
- **时间**: 2026-12-30T02:24:56Z
- **提交信息**: [Fix] diffusion: Allocate IPC A2A output buffer before publishing group ready events (#62955)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4038f71](https://github.com/sgl-project/sglang/commit/4038f71fe551b13044a603a3201badf8550b5674)

- **作者**: sanqiannianyiqian
- **时间**: 2026-12-30T02:01:15Z
- **提交信息**: [Fix] encoder-decoder: Fix paged decode KV allocation and NPU extend self-attention KV range (#61428)

Co-authored-by: guomangmang <guomangmang1@h-partners.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [7143397](https://github.com/sgl-project/sglang/commit/71433976da2076af1a74c16cb0c7b4f31ec92fb3)

- **作者**: Shangming Cai
- **时间**: 2026-12-30T01:59:36Z
- **提交信息**: [Fix] multimodal: Detect thinker-nested vision_config as image understanding (#63024)

### [1911822](https://github.com/sgl-project/sglang/commit/19118229e827abdf35f1c250efa0342e2d336224)

- **作者**: Serge Panev
- **时间**: 2026-12-30T01:57:39Z
- **提交信息**: [Fix] scheduler: Reserve draft slots when capping completion length (#60414)

Signed-off-by: Serge Panev <spanev@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [e555d07](https://github.com/sgl-project/sglang/commit/e555d077435b082993c638b3f24147183f638527)

- **作者**: feih-nv
- **时间**: 2026-12-30T01:57:04Z
- **提交信息**: [Feat] [NVIDIA] moe: Extend FlashInfer batch-invariant MoE to quantized FP8/MXFP8/NVFP4/MXFP4 and SiTU (#60094)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [a1bd58b](https://github.com/sgl-project/sglang/commit/a1bd58b96619715d885b74464589d0ba935b3cc2)

- **作者**: Ankit Dhall
- **时间**: 2026-12-30T01:53:54Z
- **提交信息**: [Doc] diffusion: validate convrot_int8 on Wan2.2 A14B (T2V & I2V), Wan-Animate-2 (base & distilled) (#46048)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Artur Kasymov <akasymov@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [11c2e3e](https://github.com/sgl-project/sglang/commit/11c2e3e859555ea23ab916bede43dd795eac533d)

- **作者**: eatingDream
- **时间**: 2026-12-30T01:47:16Z
- **提交信息**: [Fix] paged-experts: stub is_cuda_alike in test_precopy_install for CPU CI (#62913)

### [0fc6263](https://github.com/sgl-project/sglang/commit/0fc6263cfb04f28accae0a8ee15b06f94f73bf23)

- **作者**: Richard Wang
- **时间**: 2026-12-30T01:34:06Z
- **提交信息**: [Refactor] magi2: Wire Qwen3.5 TP into --encoder-parallel (#62592)

### [c699e2c](https://github.com/sgl-project/sglang/commit/c699e2ca4e8bf393d459b13235d724df952756ac)

- **作者**: jiaryang
- **时间**: 2026-12-30T01:30:47Z
- **提交信息**: [Perf] dp-attention: Fuse zero fill into the DP gather and scatter copies (#58033)

### [d54fe5e](https://github.com/sgl-project/sglang/commit/d54fe5eddfe14b59083c6bfc75108db2054dd3be)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-30T01:30:40Z
- **提交信息**: [Fix] hicache: Honor the file storage path on every backend attach (#55297)

Co-authored-by: Zhiqiang Xie <zqx@meta.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [9ced316](https://github.com/sgl-project/sglang/commit/9ced316e9fcae035615e415e70a574549f7d855b)

- **作者**: Shri Rajamanikandan Vasudevan
- **时间**: 2026-12-30T01:30:35Z
- **提交信息**: [Test] scoring: Add Qwen3.5 LM-head scoring CI coverage (#51438)

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>

### [3e3c446](https://github.com/sgl-project/sglang/commit/3e3c44603db8fb725630c68b614a258e2c73e0d5)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-30T01:25:24Z
- **提交信息**: [Fix] dspark: Keep the seeded blockwise accept test off the CUDA seeded path (#62939)

Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [edf2a92](https://github.com/sgl-project/sglang/commit/edf2a921e6f919df71449434574de3769914ee29)

- **作者**: Ma Mingfei
- **时间**: 2026-12-30T01:23:51Z
- **提交信息**: [Perf] [Intel] cpu-kernels: Optimize gelu_tanh_and_mul, extend_attention, and decode_attention (#62759)

### [c69fcd1](https://github.com/sgl-project/sglang/commit/c69fcd1b97a00a864eec3c91886431285bfa312b)

- **作者**: Peng Xingchen
- **时间**: 2026-12-30T00:45:44Z
- **提交信息**: [Feat] [NPU] GLM-5.3-Flash: Support W4A4C8 quantization with HiF8 DSA on Ascend 950 (#62666)

Signed-off-by: stellaxcpeng <xp009228@gmail.com>

### [63eb074](https://github.com/sgl-project/sglang/commit/63eb0740b41b054688f041f55a8a52087fe99155)

- **作者**: MatsueYu
- **时间**: 2026-12-30T00:40:53Z
- **提交信息**: [Fix] [NPU] moe: Enable CompactIndex fast path for bundled MegaMoE (#60597)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-31
**监控日期**: 2026-12-30
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1332
- **最后更新**: 2026-12-30T17:59:54Z

## 提交统计

- **昨日提交总数**: 10
- **提交者数量**: 1
- **主要提交者**: DefTruth

## AI分析总结

## 分析总结（cache-dit 昨日提交，共10条）

### 1. 主要更新类型
- **功能新增**：量化功能大幅扩展（Wave 1 扩展、在线 NVFP4、TP8 AllReduce overlap）为核心。
- **Bug修复**：分布式测试 SIGABRT、量化保存/加载守卫、observer 解耦等。
- **文档/CI**：README/技能路线图更新、GPU CI 粘性评论渲染修复。

### 2. 关键变更点与项目方向的关系
- **Wave 1 量化扩展（W1-B~F）**：涵盖 NVFP4 离线 scale 搜索、跨家族 precision_plan 路由、量化 buffer 在 CPU offload 中的不可变处理、SVDQ-FP8 TP 检查点存取、few_shot 守卫等，直接对应 README 中"Quantization + Cache + CPU Offload"的定位。
- **Wave 0 守卫收尾（B-1~B-6）**：修复 cache v2 dispatcher 被覆盖、原生 load_state_dict 破坏量化缓冲、TP 分片误保存、rank 不一致的 overlap/few_shot 探测等问题，为量化功能在分布式场景下的正确性打基础。
- **在线 NVFP4 on DTensor TP** 与 **TP8 分层 Copy Engine AllReduce overlap**：推进量化与张量并行、通信重叠的深度整合，属性能优化方向。
- **CI 修复**：Gloo 关闭竞态导致的 SIGABRT flake 根因分析深入到 PyTorch 上游问题，提升了分布式测试可靠性。

### 3. 影响与潜在意义
- 量化能力从"探针验证"进入"可配置、可保存、可分布式"的工程化阶段，Wave 0 完成、Wave 1 落地，量化路线图清晰推进。
- 多处守卫（fail-fast、rank-uniform、原子 dump）显著降低误用和静默错误风险，适合生产环境。
- TP8 重叠通信与 NVFP4/FP8 组合瞄准大模型推理吞吐，强化项目"推理引擎"竞争力。

### 4. 值得关注的技术点
- Wave 0 探针数据驱动决策：如 P-ConvRot 低于红线被放弃、per_block FP8 优于 per_row 等量化前例记录在 SKILL.md。
- PyTorch Gloo shutdown 竞态的根因定位与 `os._exit(0)` 规避方案，以及 `dist.barrier()` 作为 teardown fence 的技巧。
- 精确的精度路由（auto_precision v1）、量化 buffer 的 D2H 跳过与离线 scale 搜索（4-over-6、SVDQ refine）等实现细节。

### 5. 对项目发展的整体影响
结合 README，cache-dit 主打 PyTorch 原生的 DiT 推理引擎（Cache/并行/量化/CPU offload）。这批提交系统性地补齐了**量化在分布式、并行、offload 交叉场景下的工程短板**，并以探针实验和路线图管理保证技术选型有据可依，同时通过 CI 稳定性与文档维护保障协作质量，推动项目向更成熟、可生产的量化推理能力迈进。

## 详细提交记录

### [fed85d5](https://github.com/vipshop/cache-dit/commit/fed85d53f805611c4c2ad74dc34e0e9bc0f74f19)

- **作者**: DefTruth
- **时间**: 2026-12-30T15:08:56Z
- **提交信息**: feat(quantization): add Wave 1 quantization extensions (W1-B/C/D/E/F) (#1638)

* docs(skill): record Wave 0 quantization probe results and decisions

Record completed P-* probe measurements in SKILL.md section 13.3 and annotate Wave 1 preconditions: P-FP8-Block (per_block -13.63% velocity L2 vs per_row, +2.4-5.3% steady e2e), P-NVFP4-Scale (4-over-6 -6.00% velocity, MSE search -3.04% with 159s packing, SVDQ svd_refine_iters 1/2/3 -2.61/-2.89/-5.31% at 15.6/22.1/29.0s), P-Mixed20 (rule_last_blocks -16.97% vs observer -17.25% at 20% budget, random -9.92%), and P-ConvRot negated (-2.38/-3.77/-6.08% velocity, below 15-20% red line; W1-A abandoned). Probe scripts and outputs stay in .tmp/quant_probes/.

* feat(quantization): add Wave 1 quantization extensions (W1-B/C/D/E/F)

- W1-B: offline native NVFP4 weight scale search (4o6) with config/CLI/manifest propagation and svd_refine guidance
- W1-C: unified cross-family native precision_plan router and auto_precision v1 (observer/fixed_role)
- W1-D: immutable quantized buffer handling in layerwise offload (skip D2H) and eval propagation
- W1-E: SVDQ-FP8 TP checkpoint save/load and baked TP converter support for native FP8/NVFP4/SVDQ-FP8
- W1-F: few_shot persistence guard, weight-only tp_overlap, and text-encoder nvfp4_weight_only
- Docs, skill roadmap status, and tests updated

Refs #1632

* style(quantization): format Wave 1 new modules

Refs #1632

### [20886cd](https://github.com/vipshop/cache-dit/commit/20886cd05c7b2531f8954d8ff40bb62569a87b3f)

- **作者**: DefTruth
- **时间**: 2026-12-30T11:52:55Z
- **提交信息**: fix(tests): exit Gloo CPU workers cleanly to stop distributed CI SIGABRT flake (#1637)

`Run Distributed CPU Tests` intermittently aborted with
`terminate called without an active exception` and
`process N terminated with signal SIGABRT` on
`test_flux1_default_parallel_paths_cpu[tp_ulysses]`.

Root cause is PyTorch's Gloo shutdown race (pytorch/pytorch#179238,
pytorch/pytorch#190489): `ProcessGroupGloo` does not implement `shutdown()`
(upstream fix PR #205282 is still open), so `destroy_process_group()` does
not join `pt_gloo_runloop` / `gloo_tcp_loop` threads. In the hybrid TP2+CP2
case the forward creates 5 Gloo process groups and residual DeviceMesh /
AsyncCollectiveTensor objects keep them alive after destroy; their runLoop
threads can then release Python objects during `Py_FinalizeEx`, hit
`PyThread_exit_thread`, and unwind through noexcept destructors into
`std::terminate()`.

Fix all six Gloo `mp.spawn` workers in `test_tiny_cpu_parallel.py`:
- add `dist.barrier()` on the success path (after assertions) as a teardown
  fence, and
- after `finally: dist.destroy_process_group()`, flush stdio and call
  `os._exit(0)` so successful workers skip interpreter teardown entirely.

Exceptions still propagate before `_exit_rank_cleanly()` and are reported by
`mp.spawn` as before. Verified on the CI-matching `torch 2.16.0+cpu` venv
(full file 8 passed; pinned 2-core stress 12/12), on `torch 2.15.0+cu132` CPU
(8 passed), with the upstream #179238 deterministic reproducer (3/3 SIGABRT
before, sleep control exits 0), with thread inspection showing 5 tcp + 10
runloop threads surviving `destroy_process_group()` on `tp_ulysses`, and with
a finalization probe showing all workers skip interpreter teardown after the
fix while failures still surface.

### [b3c5528](https://github.com/vipshop/cache-dit/commit/b3c55281154116bf86d9483a5c1772158337416d)

- **作者**: DefTruth
- **时间**: 2026-12-30T10:43:30Z
- **提交信息**: fix(quantization): precision_plan/CLI observer decoupling and probe/Ray/dump hardening (Wave 0 B-5, B-6) (#1636)

- B-5: apply TorchAO precision_plan independently of regional_quantize,
  record native FP8/FP4 fused MLP skip reasons including mixed_quant_format
  with warnings on partial skips and detailed zero-target ValueError, and
  clean up skip metadata with quantization stats.
- B-6: add precision_plan and observer to --quantize-config and launch YAML
  (preserving mappings in launch_config), force real auto probes on
  quantized modules with quantized-aware activation dtype selection,
  preflight Ray quantize_config cloudpickle serialization with calibrate_fn
  symmetric-execution warnings, write SVDQ checkpoints from global rank 0
  only, and make observer dump multi-rank safe and atomic. Update docs and
  skills accordingly and mark Wave 0 guardrails complete.

Refs #1632

### [af4a11e](https://github.com/vipshop/cache-dit/commit/af4a11ee176b66d872a25edd9858e4054e72e31b)

- **作者**: DefTruth
- **时间**: 2026-12-30T10:38:47Z
- **提交信息**: fix(quantization): rank-uniform TP overlap/few_shot guards and TP save guard (Wave 0 B-3, B-4) (#1635)

- B-3: make tp_overlap_spec and BF16 discovery independent of rank-local
  is_cuda, sort overlap entries by name, and propagate rank-local discovery
  errors through the existing overlap negotiation rendezvous without extra
  collectives. Evaluate TorchAO TP shape skips across all TP ranks' local
  shard shapes, and reject SVDQ few_shot on legacy DTensor TP for all
  precisions while keeping native zero-DTensor TP W8A8 few_shot and online
  non-few_shot DTensor quantization working.
- B-4: reject saving TP-sharded local slices in save_quantized_component and
  save_quantized_pipeline before writing files unless an explicit tp_plan or
  allow_tp_shards=True is given.

Refs #1632

### [9c1f440](https://github.com/vipshop/cache-dit/commit/9c1f440ea894534575ff7058d4511150b48b3a1e)

- **作者**: DefTruth
- **时间**: 2026-12-30T10:32:49Z
- **提交信息**: fix(quantization): preserve cache v2 dispatchers and guard native load_state_dict (Wave 0 B-1, B-2) (#1634)

- B-1: add installer-owned replace_block_forward and route sanctioned SVDQ
  fused-MLP and few_shot top-level rewrites through it, keeping block
  dispatchers outermost and normalization baseline digests resolvable. Fail
  fast on non-sanctioned block.forward overwrites via verify_dispatch_wrappers
  and make clear_fused_mlp_patches integrate with an active v2 installer.
- B-2: guard persistent=False native packed buffers against plain
  load_state_dict (including strict=False and assign=True) via
  NativeQuantizedLinearMixin and exempt load_quantized_component through
  native_component_load().

Refs #1632

### [2b5644e](https://github.com/vipshop/cache-dit/commit/2b5644e4748794bf062ad53bf457384f755d18f1)

- **作者**: DefTruth
- **时间**: 2026-12-30T06:27:17Z
- **提交信息**: docs(skill): record quantization Wave 0/1 roadmap and ConvRot-NVFP4 prototype (#1633)

* docs(skill): add quantization roadmap and ConvRot-NVFP4 prototype

* docs(skill): link quantization roadmap tracking issue

### [b6b8435](https://github.com/vipshop/cache-dit/commit/b6b8435870afb2fa7d5ed547ec354f62771edc9a)

- **作者**: DefTruth
- **时间**: 2026-12-30T04:20:00Z
- **提交信息**: Update README.md (#1631)

* Update README.md

* Update xLLM link in README.md

* Update COMMUNITY.md

### [f25a2d6](https://github.com/vipshop/cache-dit/commit/f25a2d6c8c123c06e3aa9f52049957d6ea7b5b23)

- **作者**: DefTruth
- **时间**: 2026-12-30T03:11:03Z
- **提交信息**: feat(quantization): support online native NVFP4 on DTensor TP (#1630)

Quantize local Shard(0)/Shard(1)/Replicate DTensor weights into
NVFP4ShardLinear and NVFP4WeightOnlyShardLinear via quantize_fp4_linear,
with explicit collectives and pre-replacement fused-MLP/observer guards.

### [eab3b8a](https://github.com/vipshop/cache-dit/commit/eab3b8a96ce36d1a8c50eb53c697607f1b1cf73b)

- **作者**: DefTruth
- **时间**: 2026-12-30T02:11:47Z
- **提交信息**: ci(gpu-ci): render matrix tables in sticky PR comment and split details out (#1628)

The sticky result comment wrapped summary.md in a backtick fence, so GitHub
rendered the matrix as plain text. Emit summary.md directly as GFM Markdown,
move Details out of the 10-column metrics table into a separate Cell details
table keyed by cell_id, and confine log-derived fields (Context, Details) to
inline code spans in run_matrix.py so HTML, links and mentions stay literal.

run_matrix.py and post_result.sh are both checked out from default_branch and
must land in the same commit on main.

### [3bc9340](https://github.com/vipshop/cache-dit/commit/3bc934024276f8f095e807dc23f479ae9993019a)

- **作者**: DefTruth
- **时间**: 2026-12-30T01:37:34Z
- **提交信息**: feat(gc_tp): support TP8 AllReduce overlap with BF16, native FP8, and NVFP4 (#1626)

- Add 4+4 two-island hierarchical Copy Engine AllReduce (ce_tp8_*) with Stream MemOp handshakes, fixed-tree ordered BF16 reduction, and 27-slot ring staging shared by BF16, scaled FP8, and NVFP4 row-chunked GEMM.
- Add launch_fp4_gemm_rows with stream and max_sm_count control for TP8 NVFP4 overlap and wire the NVFP4 linear tp_overlap protocol (AllReduce on TP2/TP8).
- Use tune=false heuristic cuBLASLt selection on TP8 to avoid lazy Plan-construction cudaEventSynchronize deadlocks during forward passes.
- Enable tp_overlap and CLI parallelism on TP8 with fail-fast capability and spec gates, plus CPU and 8-GPU SM120 tests and documentation.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-31
**监控日期**: 2026-12-30
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99921
- **最后更新**: 2026-12-31T02:28:24Z

## 提交统计

- **昨日提交总数**: 102
- **提交者数量**: 77
- **主要提交者**: nauta, N-956074, Vito Lin

## AI分析总结

# vLLM 昨日提交分析（共 102 条）

## 一、主要更新类型

- **Bug 修复占比最高**：约 40 条，覆盖 KV Offload、流水线并行（PP）、专家并行（EC）、多模态、投机解码（Spec Decode）、前端等多个子系统。
- **性能优化**约 20 条：包括 Qwen3.5 的 TP 集合通信与 GEMM 融合、调度器 miss 路径开销削减、MOSS-Audio 去除 GPU-CPU 同步、DeepStack 临时分配规避等。
- **功能新增**：LLaVA-OneVision-2.5 与 GLM-5.4 模型支持、Ergo 流水线并行、Mooncake EP V2 弹性缓冲后端、CLI 配置迁移、Kubernetes 排空停机文档等。
- **重构与测试**：Mooncake 传输规划模块抽取、CI 对齐与稳定性修复、若干测试加固。

## 二、关键变更与项目方向

- **KV Offload / Mooncake 是绝对核心主题**（约 35 条）：围绕 GPU/CPU/文件系统/P2P 多级缓存的正确性、并发安全与性能，涵盖 `reset_prefix_cache` 块释放条件、抢占恢复窗口溢写、跨层并发保护常驻前缀、P2P 错误隔离、前缀缓存哈希纳入握手校验（#78062）、关机等待在途传输等。这直接服务于 README 中 "cheap serving" 的目标——通过多级存储降低显存成本。
- **模型与多模态生态扩展**：新增 LLaVA-OneVision-2.5、GLM-5.4，修复 Qwen3.5 MTP、DeepSeek-V4.1、Ling 3.0、Molmo2/3 视觉塔、Qwen3-Omni 音频特征、Kimi 编码器预算等精度问题，体现对前沿模型的快速跟进。
- **硬件平台多样化**：ROCm（AITER 升级、gfx942 HY4 Flash）、Intel XPU（Inkling 2 完整支持、DeepKLOX、SpecDecode 内核）、CPU（INT8 量化、AMX MLA）、ModelOpt 量化均有持续投入，巩固 "for everyone" 的普惠定位。
- **MoE 与分布式推理**：Mooncake EP V2 ElasticBuffer、DSA MoE TP 计数修复、PP 阶段元数据发送与 Mamba 状态保存修复，提升大规模 MoE 部署稳定性。

## 三、项目影响与潜在意义

KV Offload 密集修复表明该子系统正从快速迭代走向生产级成熟稳定，为大上下文、低成本弹性推理铺路。通信-计算重叠优化与各类去同步修复持续压低延迟与吞吐成本，强化性能竞争力。多后端投入降低对单一硬件的依赖。构建/CI 修复降低多平台贡献门槛，利于社区协作。大量提交由 AI 代理协同完成，反映项目已深度采纳 AI 辅助开发流程。

## 四、值得关注的技术点

- **P2P 与文件系统卸载边界情况**：部分获取、部分中止排空、传输计时修正，展示分布式缓存一致性的复杂度。
- **TP 集合通信与 GEMM 融合**（#70716）：经典通信-计算重叠，对密集 BF16 模型收益显著。
- **投机解码精细化**：MTP+数据并行、NaN 计数粒度、NVFP4 draft 全 CUDA Graph，说明 Spec Decode 正走向成熟。
- **隐性陷阱修复**：KV 大小调整步长限制（#72566）、Mamba/ReplaySSM 与 KV Offload 连接器结合（#74300）。
- **可观测性增强**：Prometheus registry 注入、CPU 块逐出指标批处理，便于生产监控。

## 五、对项目发展的意义

结合 README "Easy, fast, and cheap LLM serving for everyone" 的定位，本批提交在**快**（融合优化、去同步）、**廉**（KV 卸载成熟化、EP 弹性缓冲）、**简易**（模型硬件覆盖扩展、文档完善）三个维度均有直接贡献。项目当前两条主线清晰：一是把 KV Offload 多级缓存打磨成可靠的降本核心能力，二是持续扩展模型与硬件覆盖以兑现兼容性承诺。整体推动 vLLM 从单一 GPU 推理引擎向多硬件、可弹性伸缩、生产就绪的 LLM 服务平台演进，与其长期愿景高度一致。

## 详细提交记录

### [26546a7](https://github.com/vllm-project/vllm/commit/26546a74cb5b85f8fc1a685f957d7b15ffe044d5)

- **作者**: kongxin
- **时间**: 2026-12-30T21:00:04Z
- **提交信息**: [Bugfix][Core] Allow reset_prefix_cache when only deferred_frees hold blocks (#76220)

Signed-off-by: kongxin <kongxin326@gmail.com>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [3c89af6](https://github.com/vllm-project/vllm/commit/3c89af6a329b69e9a9491dd6b304c1f1e062cdcf)

- **作者**: nauta
- **时间**: 2026-12-30T19:01:04Z
- **提交信息**: [Bugfix][KV Offload] Report actual bytes written by direct FS offloading (#79065)

Signed-off-by: nautaa <870284156@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [97e034d](https://github.com/vllm-project/vllm/commit/97e034dd13ec4ac2483b9b0ae56cdd975a7d6445)

- **作者**: sssqqeer
- **时间**: 2026-12-30T18:59:52Z
- **提交信息**: [KV Offload] Spill the window a preempted request resumes from (#77906)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: OpenAI GPT-6.3 Astra <noreply@openai.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [82a15d0](https://github.com/vllm-project/vllm/commit/82a15d0f98d682f635f9a94025da7020231ef453)

- **作者**: Conrad Fernandez
- **时间**: 2026-12-30T18:57:58Z
- **提交信息**: [Bugfix][Build] Honor explicit non-ROCm wheel variants on ROCm-detected hosts (#78165)

Signed-off-by: conboy <24994803+conboy@users.noreply.github.com>
Co-authored-by: conboy <24994803+conboy@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6a6af9b](https://github.com/vllm-project/vllm/commit/6a6af9b7b0e2be2c967fc1fb05f992e2d239b28f)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-30T18:24:15Z
- **提交信息**: [Bugfix][KV Offload] Promote once more after a claim loses its CPU room (#77147)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b0d86a9](https://github.com/vllm-project/vllm/commit/b0d86a92d46f9fa0f19404b4902388eec825a7c4)

- **作者**: Xin Yang
- **时间**: 2026-12-30T17:50:28Z
- **提交信息**: [Bugfix] Fix GLM-5.4 decode topk kernel JIT build (#79115)

Signed-off-by: Xin Yang <xyangx@amazon.com>

### [06035c5](https://github.com/vllm-project/vllm/commit/06035c5850b19853ecb1a39cf33e5a427cc9a425)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-30T17:35:37Z
- **提交信息**: [KV Offload] Add a tier-sized default to the store tracker (#77625)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6d8c458](https://github.com/vllm-project/vllm/commit/6d8c45818f9573c8a6c9f79a70e98c7f2d2ab254)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-30T17:33:11Z
- **提交信息**: [KV Offload] Protect resident prefixes across concurrent promotions (#78809)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [93130e8](https://github.com/vllm-project/vllm/commit/93130e87bd9222be2b12bf2eb02a369da1071a00)

- **作者**: Kaitzu
- **时间**: 2026-12-30T17:28:35Z
- **提交信息**: [Perf][KV Offload] Reduce scheduler and manager CPU overhead on miss paths (#77225)

Signed-off-by: Kaitzu <kaitzu868@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [49130c5](https://github.com/vllm-project/vllm/commit/49130c548905a096cc70e91a16de356e1ac4b834)

- **作者**: Yu-Chi (Maggie) Pai
- **时间**: 2026-12-30T16:30:45Z
- **提交信息**: [Bugfix] Match the logprob string of the token that starts the output text (#71411)

Signed-off-by: Baiiiiiiiiii <2002paipai@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [cad5c0c](https://github.com/vllm-project/vllm/commit/cad5c0c76305108b0bb33932a8ad381e0c63e2bf)

- **作者**: Yutong Du
- **时间**: 2026-12-30T16:27:18Z
- **提交信息**: [Perf][Multimodal] Skip dummy text tokenization for PaddleOCR-VL (#78897)

Signed-off-by: Yutong Du <xduyuitown@gmail.com>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [01ae574](https://github.com/vllm-project/vllm/commit/01ae574fabce105cc1d6d568eece5f2c0d4c0b92)

- **作者**: _zheng_
- **时间**: 2026-12-30T16:23:39Z
- **提交信息**: [Bugfix][Model] Preserve the Qwen3.5 text decoder config for MTP (#77951)

Signed-off-by: _zheng_ <2484305897@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [d3785b2](https://github.com/vllm-project/vllm/commit/d3785b283557d28605524f695ff339fde1d95f92)

- **作者**: bysdyc
- **时间**: 2026-12-30T16:00:40Z
- **提交信息**: [Bugfix][Benchmark] Honor per-request output lengths in HF throughput (#78602)

Signed-off-by: bysdyc <3031368735@qq.com>

### [76c3860](https://github.com/vllm-project/vllm/commit/76c386031f0301c2d2987a41ac2e3c5164ff8a46)

- **作者**: Sylvan Liu
- **时间**: 2026-12-30T15:31:23Z
- **提交信息**: [ROCm][Build] Declare every file hipify writes as a byproduct of hipify_all (#69825)

Signed-off-by: Sylvan Liu <Sylvan.Liu@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [a13e763](https://github.com/vllm-project/vllm/commit/a13e7636ad135c710393eef355e91d8e9a0b45b2)

- **作者**: Jared Wen
- **时间**: 2026-12-30T15:17:56Z
- **提交信息**: [Bugfix] Bound prefill top-k canonicalization to each row (#79084)

Signed-off-by: JaredforReal <w1343183023@gmail.com>
Co-authored-by: JaredforReal <w1343183023@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [80335de](https://github.com/vllm-project/vllm/commit/80335dec8dc4b0dcf2d83f4956e34ef93424c916)

- **作者**: Amit Etelis
- **时间**: 2026-12-30T15:15:55Z
- **提交信息**: [Perf][KV Offload] Batch CPU chunk eviction metrics (#77480)

Signed-off-by: Amit Etelis <78765897+AmitEtelis@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f5851a5](https://github.com/vllm-project/vllm/commit/f5851a5f9aee8df4f99a27e4707b5876c979ac26)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-30T15:12:32Z
- **提交信息**: [Bugfix][KV Offload] Load the stored part of a chunked-local prefix (#77945)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: dophuongbich921-design <313664932+dophuongbich921-design@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2452d5f](https://github.com/vllm-project/vllm/commit/2452d5ffde178e128e67804dd39376cf83d2dbc2)

- **作者**: bysdyc
- **时间**: 2026-12-30T15:06:55Z
- **提交信息**: [Bugfix][Benchmark] Avoid deadlocking on large engine startup errors (#76224)

Signed-off-by: bysdyc <3031368735@qq.com>

### [e55a648](https://github.com/vllm-project/vllm/commit/e55a6485501c9e8a7c552c29ac5fe789b11b0abf)

- **作者**: Kaitzu
- **时间**: 2026-12-30T15:04:53Z
- **提交信息**: [Bugfix][KV Offload] Reject invalidated primary chunks in batched tier lookups (#78980)

Signed-off-by: Kaitzu <kaitzu868@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [52d2113](https://github.com/vllm-project/vllm/commit/52d2113ba464b1ad973aeac92d141e17e65ba8cb)

- **作者**: CAICAIIs
- **时间**: 2026-12-30T15:00:21Z
- **提交信息**: [Perf][KV Offload] Add layer-major CPU layout and contiguous-run copy coalescing (#72723)

Signed-off-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Signed-off-by: CAICAIIs <3360776475@qq.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0c14ac2](https://github.com/vllm-project/vllm/commit/0c14ac285a6ebccf5139987998ccb0569802d49c)

- **作者**: One_SONY
- **时间**: 2026-12-30T14:52:22Z
- **提交信息**: [Bugfix][KV Offload] Preserve block extra keys across async request cleanup (#65786)

Signed-off-by: One_SONY <49816564+dada2623@users.noreply.github.com>
Signed-off-by: One_SONY <dada2623@outlook.com>
Co-authored-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [de0e4e1](https://github.com/vllm-project/vllm/commit/de0e4e1aa77312163e7ec5c3e463eb6cca1e7486)

- **作者**: Bo Xu
- **时间**: 2026-12-30T14:45:47Z
- **提交信息**: [Bugfix][KV Offload] Prevent premature CPU chunk reuse after cache reset (#78047)

Signed-off-by: baichui2 <2276967920@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [344f9a3](https://github.com/vllm-project/vllm/commit/344f9a369ad7df2216563bd07d03f490d95f3234)

- **作者**: Bo Xu
- **时间**: 2026-12-30T14:39:06Z
- **提交信息**: [KV Offload][P2P] Stream ready fetch chunks while pending chunks land (#78529)

Signed-off-by: baichui2 <2276967920@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [25cb4c6](https://github.com/vllm-project/vllm/commit/25cb4c6246c1bc6836b53dca8c83844a7bf3e526)

- **作者**: Shuolei Wang
- **时间**: 2026-12-30T14:36:47Z
- **提交信息**: [Metrics] Allow passing a Prometheus registry to `get_metrics_snapshot` (#78956)

Signed-off-by: Shuolei Wang <shuoleiwang123@gmail.com>
Co-authored-by: Codex <noreply@openai.com>

### [4d0abd8](https://github.com/vllm-project/vllm/commit/4d0abd8808c5996d65fcbf9a57de77a47af1b82c)

- **作者**: ZijunLi402
- **时间**: 2026-12-30T14:26:58Z
- **提交信息**: [Model] Add LLaVA-OneVision-2.5 support (#73708)

Signed-off-by: ZijunLi <lzj020524@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [103feeb](https://github.com/vllm-project/vllm/commit/103feeb56c7644e7f415df85163a7ff2c336d2f6)

- **作者**: N-956074
- **时间**: 2026-12-30T14:24:39Z
- **提交信息**: [Bugfix][Multimodal] Sort modality sets in MultiModalBudget for deterministic TP order (#77194)

Signed-off-by: pbhfcycssjlmm <813145380@qq.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [26193dd](https://github.com/vllm-project/vllm/commit/26193dd0bc8efe36a36e52d9aeda0314bbb30fbf)

- **作者**: baisiqi6
- **时间**: 2026-12-30T14:23:51Z
- **提交信息**: [Config][CLI] Migrate VLLM_ALLOW_LONG_MAX_MODEL_LEN to --allow-long-max-model-len (#78755)

Signed-off-by: baisiqi6 <170524062+baisiqi6@users.noreply.github.com>
Co-authored-by: baisiqi6 <170524062+baisiqi6@users.noreply.github.com>
Co-authored-by: Antigravity <noreply@google.com>

### [5b435fc](https://github.com/vllm-project/vllm/commit/5b435fc4b0d7556a23fe173e9631482a2af13152)

- **作者**: Seokmo Yoo
- **时间**: 2026-12-30T14:05:11Z
- **提交信息**: [Model] Ergo: Add pipeline parallelism support (#75413)

Signed-off-by: Seokmo Yoo <seokmo.yoo@navercorp.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [f0274fb](https://github.com/vllm-project/vllm/commit/f0274fba7e589037a2639410b6ddf84358c7ec33)

- **作者**: danielafrimi
- **时间**: 2026-12-30T14:01:35Z
- **提交信息**: [Attention][FlashInfer] Allow full CUDA graphs for non-causal NVFP4 drafts on SM10x (#79062)

Signed-off-by: danielafrimi <45691845+danielafrimi@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1cb2db6](https://github.com/vllm-project/vllm/commit/1cb2db6d66b7c141cccc32cbc37cc0a04b14a1c3)

- **作者**: Xinyu Chen
- **时间**: 2026-12-30T13:56:41Z
- **提交信息**: [XPU] Install DeepKLOX v0.1.0 wheel in Dockerfile.xpu (#79022)

Signed-off-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1debe67](https://github.com/vllm-project/vllm/commit/1debe67d729129f6a77185b66d1d796042434bfd)

- **作者**: Yicong Wang
- **时间**: 2026-12-30T13:54:28Z
- **提交信息**: [Perf][Gemma4][CUDA] Fuse TP collectives with GEMMs for dense BF16 (#70062)

Signed-off-by: wangyicong <wangyicong@bytedance.com>

### [7aea232](https://github.com/vllm-project/vllm/commit/7aea2321b3e5f81fc96d27185570311316840fc5)

- **作者**: Jinhao Liu
- **时间**: 2026-12-30T13:33:38Z
- **提交信息**: [Bugfix][GLM] Preserve kpool history at unaligned prefill boundaries (#63471)

Signed-off-by: Loken-Lau <loken315@outlook.com>
Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: zjy0516 <riverclouds.zhu@qq.com>

### [e4468dc](https://github.com/vllm-project/vllm/commit/e4468dc376b95953de49dd3522ff4f5fceabb9e0)

- **作者**: Chang Yong Lik
- **时间**: 2026-12-30T13:25:36Z
- **提交信息**: [Bugfix] Use the checkpoint's KDA head_dim with the native Ling 3.0 config (#75276)

Signed-off-by: ahlag <theeahlag@gmail.com>

### [77d4caa](https://github.com/vllm-project/vllm/commit/77d4caa00b6b6c3e9b0a319e3ca435318a4fb68e)

- **作者**: forest-david
- **时间**: 2026-12-30T13:23:37Z
- **提交信息**: [Bugfix][DeepSeek-V4.1] Fix accuracy degradation on prefix-cache hits with pipeline parallelism (#77604)

Signed-off-by: forest-david <839894616@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [63c2242](https://github.com/vllm-project/vllm/commit/63c22420a150d31a67c911e596831be9344ed54e)

- **作者**: Artem Perevedentsev
- **时间**: 2026-12-30T13:08:42Z
- **提交信息**: [Mamba][KV Offload] Allow ReplaySSM with SimpleCPUOffloadConnector (#74300)

Signed-off-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [0128341](https://github.com/vllm-project/vllm/commit/0128341d99d103f3ae45f75d5b166b97a0221615)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-30T12:54:14Z
- **提交信息**: [KV Offload][P2P] Handle partial fetch results on the consumer (#75968)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4cbb096](https://github.com/vllm-project/vllm/commit/4cbb0960a31210a5d4f3f3d7f28d4cbcb595d65f)

- **作者**: jiuyueQ
- **时间**: 2026-12-30T12:50:03Z
- **提交信息**: [Bugfix][KV Offload][P2P] Settle stopped transfers during partial abort drain (#78408)

Signed-off-by: jiuyueQ <631905507@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [110693d](https://github.com/vllm-project/vllm/commit/110693d4fbe1d0c854e834913cb7990fa249368f)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-30T12:47:48Z
- **提交信息**: [KV Offload] Skip CPU pins when the full prompt cannot fit (#77287)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Guan-Ming Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b3b65f4](https://github.com/vllm-project/vllm/commit/b3b65f4cfafc571526d66439aa7df5aebf46fe9e)

- **作者**: Sergeev Vladislav
- **时间**: 2026-12-30T12:08:47Z
- **提交信息**: [Test][KV Offload] Verify LHBNC reloads from the filesystem tier after restart (#78843)

Signed-off-by: vsergeev <sergeev.vladislav2000@yandex.ru>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2e6662f](https://github.com/vllm-project/vllm/commit/2e6662fbd96d3f2eb46e5f67974b030936534855)

- **作者**: mizu
- **时间**: 2026-12-30T12:03:36Z
- **提交信息**: [Perf][KV Offload] Reduce CPU overhead on scheduler store and completion paths (#77818)

Signed-off-by: mizu <3203235490@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [62fa3d3](https://github.com/vllm-project/vllm/commit/62fa3d3dea555ba4269024536833221784372f0b)

- **作者**: Mike Garuccio
- **时间**: 2026-12-30T11:36:53Z
- **提交信息**: [XPU][SpecDecode] Enable DFlash2 Triton grouped_conv and score_edges kernels on XPU (#72147)

### [bbf66cf](https://github.com/vllm-project/vllm/commit/bbf66cffbbe4eb24a4bcd1a30b22a45d0bd1cd5f)

- **作者**: Jicheng Li
- **时间**: 2026-12-30T10:51:19Z
- **提交信息**: [Bugfix][CPU] Handle constant and nearly constant rows in dynamic INT8 quantization (#75633)

Signed-off-by: Li-Jicheng <17228089+Li-Jicheng@users.noreply.github.com>
Co-authored-by: Li-Jicheng <17228089+Li-Jicheng@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [997b502](https://github.com/vllm-project/vllm/commit/997b5020f7d29aa1ab9046aaf1c0a5b5823cf6d5)

- **作者**: ai-jz
- **时间**: 2026-12-30T10:41:27Z
- **提交信息**: [Perf][DSv4.1] Run the latency_specialized decode on B200 (SM100) (#76573)

Signed-off-by: Jingqiao Zhang <156989844+ai-jz@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [b773ea2](https://github.com/vllm-project/vllm/commit/b773ea223c679893dc2d3df842c0953f88a6d888)

- **作者**: Jade Zheng
- **时间**: 2026-12-30T10:28:12Z
- **提交信息**: [Bugfix][KV Connector][Mooncake] Fix release-only pull timeouts and failed_recvs (#77859)

Signed-off-by: 沧濯 <zhengshoujian.zsj@antgroup.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [f2d39f0](https://github.com/vllm-project/vllm/commit/f2d39f0a994bf1ea6c72fabd386669e59d0c519b)

- **作者**: Tony Lin
- **时间**: 2026-12-30T10:10:52Z
- **提交信息**: [Quant][MoE] Enable EPLB for packed MXFP4 and NVFP4 backends (#77417)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [2019f27](https://github.com/vllm-project/vllm/commit/2019f279fe82ce652848c4813beaf65cbf769c1c)

- **作者**: Zeyu Yang
- **时间**: 2026-12-30T09:46:54Z
- **提交信息**: [Platform] Drop hard-coded device check in Mamba aligned state indices (#77452)

Signed-off-by: yangzeyu <yangzeyu7@huawei.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5103eda](https://github.com/vllm-project/vllm/commit/5103eda821e32f803d1f8cbcea7bbe384d38da85)

- **作者**: Demis  TaeKyu Eom
- **时间**: 2026-12-30T09:13:32Z
- **提交信息**: [Bugfix][MRV2][Spec Decode] Count NaNs in logits per request, not per logits row (#65147)

Signed-off-by: Demis TaeKyu Eom <shelling203@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>

### [e334856](https://github.com/vllm-project/vllm/commit/e334856d9ed85bbc7444851529baee8034d3a088)

- **作者**: Xiaoyuan Wang
- **时间**: 2026-12-30T08:59:30Z
- **提交信息**: [Bugfix][CPU] Use 64-bit cache row offsets in AMX MLA decode (#71083)

Signed-off-by: Xiaoyuan Wang <174581044+XiaoyuanWang111@users.noreply.github.com>
Co-authored-by: Xiaoyuan Wang <174581044+XiaoyuanWang111@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4fe3424](https://github.com/vllm-project/vllm/commit/4fe34243e1a58d74dfa06100300859996dff04f1)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-30T07:59:48Z
- **提交信息**: [ROCm] Bump AITER to v0.1.33, installed from AMD's release wheel (#77515)

Signed-off-by: Andy Friedrich <afriedri@amd.com>
Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Andy Friedrich <afriedri@amd.com>
Co-authored-by: josh schell <josh.schell@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [99fde6e](https://github.com/vllm-project/vllm/commit/99fde6e349349f6ee023f3c9d2ee8ce22fa9ffed)

- **作者**: sssqqeer
- **时间**: 2026-12-30T07:45:02Z
- **提交信息**: [EC][Mooncake] Honor terminal cancellation of expired reservations (#78945)

Signed-off-by: shibin <306219114@qq.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cf7709f](https://github.com/vllm-project/vllm/commit/cf7709fcc01a39eb5b86f65361e297f150f8557b)

- **作者**: Chao Xu
- **时间**: 2026-12-30T07:28:33Z
- **提交信息**: [Bugfix][PCP][Spec Decode] Fix MTP with prefill context and data parallelism (#78245)

Signed-off-by: chao-xu-spec <chaox@amd.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4fd2e10](https://github.com/vllm-project/vllm/commit/4fd2e107feedcf4c3a86cc3a63e6b6420d5f71ae)

- **作者**: CAICAIIs
- **时间**: 2026-12-30T07:10:59Z
- **提交信息**: [Refactor][KV Connector][Mooncake] Extract pure transfer planning module (#75558)

Signed-off-by: CAICAIIs <3360776475@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [de9f98b](https://github.com/vllm-project/vllm/commit/de9f98b6d8c09d87daee4501975aff4a2a277976)

- **作者**: Xinyu Chen
- **时间**: 2026-12-30T06:52:04Z
- **提交信息**: [XPU] Enable DeepSeek-V4.1 Flash modeling with DeepKLOX and SP ShardQ (#75211)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: ranzhejiang <zhejiang.ran@intel.com>
Co-authored-by: Zhefeng, Qiao <zhefeng.qiao@intel.com>
Co-authored-by: Wenbin Chen <wenbin.chen@intel.com>
Co-authored-by: Yintong Lu <yintong.lu@intel.com>
Co-authored-by: Xiaochang Wu <xiaochang.wu@intel.com>
Co-authored-by: Cherry Zhang <cherry.zhang@intel.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [31518f3](https://github.com/vllm-project/vllm/commit/31518f36f909fbac489bece8f9260387681a0140)

- **作者**: ygr9237
- **时间**: 2026-12-30T06:47:11Z
- **提交信息**: [Perf][Pooling] Stream embedding bytes asynchronously and bound render submissions (#74511)

Signed-off-by: ygr9237 <152075046+ygr9237@users.noreply.github.com>

### [39f0f82](https://github.com/vllm-project/vllm/commit/39f0f820f5d906b34ab230b058d370d1b2cbc817)

- **作者**: Itay Etelis
- **时间**: 2026-12-30T06:46:16Z
- **提交信息**: [Bugfix][KV Offload] Offer cache hits to the CPU tier with ON_HIT (#74880)

Signed-off-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4bee8e9](https://github.com/vllm-project/vllm/commit/4bee8e912d4338898b0b036d0893fd0d9f028bdd)

- **作者**: xiangdong
- **时间**: 2026-12-30T06:43:38Z
- **提交信息**: [XPU][CI] Align Intel CI test grouping and job names with CUDA (#78895)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1830a66](https://github.com/vllm-project/vllm/commit/1830a66ac3d2a656f6c5ffba8986c0a8e7f38977)

- **作者**: Yu-Cheng Chang (Andrew)
- **时间**: 2026-12-30T06:39:35Z
- **提交信息**: [Bugfix][KV Offload][OBJ] Wait for in-flight transfers at shutdown (#78109)

Signed-off-by: Andrew Chang <69671930+Andrushika@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1b84803](https://github.com/vllm-project/vllm/commit/1b8480366e8bb5aa43866334a16a465bb0db309f)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-30T06:36:15Z
- **提交信息**: [KV Offload] Retain committed load plans only while pending (#78817)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b91d7de](https://github.com/vllm-project/vllm/commit/b91d7de1985eb2dc070b2eeb2dc6e72a5212e799)

- **作者**: Josh NE
- **时间**: 2026-12-30T06:34:07Z
- **提交信息**: [Perf][KV Offload] Reduce CPU overhead when building offload store events (#78902)

Signed-off-by: Josh NE <renjunyao@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4f1b63c](https://github.com/vllm-project/vllm/commit/4f1b63c9f12d37bdbcde4b6b792aed5048568083)

- **作者**: Tony Lin
- **时间**: 2026-12-30T06:21:09Z
- **提交信息**: [Bugfix][Test] Remove block_size hardcode in test and scale prompt in aux hidden export test (#78334)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3e45cbc](https://github.com/vllm-project/vllm/commit/3e45cbccd47524cfaa7c7e746bcef5965ed5113c)

- **作者**: Vito Lin
- **时间**: 2026-12-30T06:04:17Z
- **提交信息**: [Docs] Add drain shutdown section to Kubernetes deployment guide (#64995)

Signed-off-by: vito-lin-dev <ac1246897@gmail.com>
Co-authored-by: Mark McLoughlin <markmc@redhat.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: cjackal <44624812+cjackal@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [17d1fbe](https://github.com/vllm-project/vllm/commit/17d1fbeb2cf4119e04ab42efcc29406341dee1e8)

- **作者**: Xun Sun
- **时间**: 2026-12-30T05:52:02Z
- **提交信息**: [MoE][CUDA] Add Mooncake EP V2 ElasticBuffer backend (#77853)

Signed-off-by: Xun Sun <UNIDY2002@outlook.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [0fe7e7f](https://github.com/vllm-project/vllm/commit/0fe7e7fc1a6e3419cc7d18ff84cd05dcb183ca8a)

- **作者**: Chendi.Xue
- **时间**: 2026-12-30T05:46:46Z
- **提交信息**: [XPU][Quantization] Expose MXFP8 input quant key in online and INC linear methods (#78645)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4f53360](https://github.com/vllm-project/vllm/commit/4f53360230f938394de2a9c263bfaa677e23d419)

- **作者**: liuzhenwei
- **时间**: 2026-12-30T05:41:35Z
- **提交信息**: [XPU] Support mm_prefix bidirectional mask in FlashAttention (#72369)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [f3e325e](https://github.com/vllm-project/vllm/commit/f3e325e323ea4cf13d262ef840f95db88454ebdf)

- **作者**: f1052063
- **时间**: 2026-12-30T05:40:20Z
- **提交信息**: [Bugfix][Benchmark] Validate metric percentiles before sending requests (#70640)

Signed-off-by: fts <fangsh1111@126.com>
Signed-off-by: f1052063 <36038423+f1052063@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [8a14764](https://github.com/vllm-project/vllm/commit/8a147644defbeef6b305de7fc14a07c61bac3b58)

- **作者**: Yicong Wang
- **时间**: 2026-12-30T05:38:49Z
- **提交信息**: [Perf][Qwen3.5][CUDA] Fuse TP collectives with GEMMs for dense BF16 (#70716)

Signed-off-by: wangyicong <wangyicong@bytedance.com>
Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [85447dc](https://github.com/vllm-project/vllm/commit/85447dc80b5d3442aace9e984144faebbd4915e5)

- **作者**: ray05
- **时间**: 2026-12-30T05:37:56Z
- **提交信息**: [Bugfix][PP] Wait for metadata-only sends instead of dropping them (#75201)

Signed-off-by: rayo5o <ray941005@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [ef0edb0](https://github.com/vllm-project/vllm/commit/ef0edb0bc5baa8dc5a52d9c78961d99864f63b91)

- **作者**: sssqqeer
- **时间**: 2026-12-30T05:12:26Z
- **提交信息**: [EC] Let Mooncake producers pause while a push waits for its image (#78808)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Tianyu Guo <guoty@inferact.ai>

### [799dad8](https://github.com/vllm-project/vllm/commit/799dad8118e5da082da712addbb308cbbc9b8045)

- **作者**: jiuyueQ
- **时间**: 2026-12-30T05:09:21Z
- **提交信息**: [Bugfix][KV Offload][P2P] Isolate inbound connection errors in ZmqTransport.poll() (#78407)

Signed-off-by: jiuyueQ <631905507@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d683dec](https://github.com/vllm-project/vllm/commit/d683dec3c73a5ba75a1ade4d50763f0e6a2ab8cb)

- **作者**: Yu-Cheng Chang (Andrew)
- **时间**: 2026-12-30T05:08:28Z
- **提交信息**: [Model] Remove GPU<->CPU syncs from the MOSS-Audio encoder (#77888)

Signed-off-by: Andrew Chang <69671930+Andrushika@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [acceecb](https://github.com/vllm-project/vllm/commit/acceecb8d79080ea4f43bc5a0aa917ae0ce0b9f6)

- **作者**: Ylean
- **时间**: 2026-12-30T05:02:51Z
- **提交信息**: [Model][Multimodal] Retain only the selected layers' outputs in the Molmo2/Molmo3 vision tower (#78774)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [6534264](https://github.com/vllm-project/vllm/commit/653426476ef6aab287cad3b59ec045085d409025)

- **作者**: Vadim Nicolai
- **时间**: 2026-12-30T04:55:52Z
- **提交信息**: [KV Offload][P2P] Pass the prefix caching hash algorithm to offloading specs and verify it in the handshake (#78062)

Signed-off-by: Vadim Nicolai <nicolai.vadim@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [098ba81](https://github.com/vllm-project/vllm/commit/098ba814a0eb7b9fe2437d648b2a685e088e05a1)

- **作者**: fangyuchu
- **时间**: 2026-12-30T04:53:52Z
- **提交信息**: [FT] Improve recovery logging and preserve failure context (#68727)

Signed-off-by: fangyuchu <fangyuchu@qq.com>

### [80d2434](https://github.com/vllm-project/vllm/commit/80d2434ca5b0ef8ad76efdeae15bc0d23eabba95)

- **作者**: aoshen02
- **时间**: 2026-12-30T04:51:49Z
- **提交信息**: [Test][AuxOutput] Pin 4 KiB offload page alignment in retained-object unit tests (#78891)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [207918a](https://github.com/vllm-project/vllm/commit/207918ab61a6b5c7d9b290fe243c845fab56d9ab)

- **作者**: aoshen02
- **时间**: 2026-12-30T04:51:34Z
- **提交信息**: [Perf][AuxOutput] Increase Mooncake Read MR target slab from 96 MiB to 256 MiB (#78890)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [adeab64](https://github.com/vllm-project/vllm/commit/adeab6493885b4b0360f04c39d1dd7e3b335317d)

- **作者**: LIU PING
- **时间**: 2026-12-30T04:51:20Z
- **提交信息**: [Bugfix][Core] Reject --convert without --runner pooling (#78487)

Signed-off-by: leonpliu <leonpliu@tencent.com>
Co-authored-by: leonpliu <leonpliu@tencent.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [02ced8d](https://github.com/vllm-project/vllm/commit/02ced8dd9a5c5951b85fab02359454d8d707fca2)

- **作者**: zofia
- **时间**: 2026-12-30T04:48:13Z
- **提交信息**: [Bugfix][XPU][Quantization] Resolve group_size=-1 to partition input size in XPU int4 linear kernels (#78416)

Signed-off-by: Zhu, Zufang <zufang.zhu@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a160217](https://github.com/vllm-project/vllm/commit/a160217ba290a8faccdb446aab7ea93caf53d1e5)

- **作者**: Bojiang Li
- **时间**: 2026-12-30T04:47:20Z
- **提交信息**: [Test][KV Offload] Check same-prefix hybrid groups across TP restarts (#74754)

Signed-off-by: bojiang-li <327132355+bojiang-li@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [22ccc26](https://github.com/vllm-project/vllm/commit/22ccc26935f45b9a45e5f1dfe252f8babc2a0cbe)

- **作者**: waizuichougou
- **时间**: 2026-12-30T04:42:04Z
- **提交信息**: [Bugfix][KV Offload] Measure direct FS transfer time at I/O completion (#78678)

Signed-off-by: waizuichougou <2082431897@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [94b3c59](https://github.com/vllm-project/vllm/commit/94b3c5939d1a5bd56ad76fb782b59a0e9db5a34f)

- **作者**: sungsoo ha
- **时间**: 2026-12-30T04:38:02Z
- **提交信息**: [KV Offload] Store TP-replicated KV groups once and size CPU slots per copy (#73217)

Signed-off-by: Sungsoo Ha <sungsooh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9a4ec6b](https://github.com/vllm-project/vllm/commit/9a4ec6be3bd7124c8691651d00332fd1ef253456)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-30T04:36:02Z
- **提交信息**: [Multimodal][Clipstral] Re-enable mm_device_do_normalize with int16 fixed-point resized pixels (#78729)

Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: Mistral Vibe <vibe@mistral.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6a6e30f](https://github.com/vllm-project/vllm/commit/6a6e30f58d59fcf85c2142c210af88e24db84b65)

- **作者**: sssqqeer
- **时间**: 2026-12-30T04:28:35Z
- **提交信息**: [EC] Do not wait for Mooncake control timeouts on shutdown (#78826)

Signed-off-by: shibin <306219114@qq.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [92fbe4e](https://github.com/vllm-project/vllm/commit/92fbe4e6922097eee14a7e9c91886b7add5f4c75)

- **作者**: sssqqeer
- **时间**: 2026-12-30T04:28:13Z
- **提交信息**: [EC] Drop the P2P keep-alive on consumer-only instances (#78790)

Signed-off-by: shibin <306219114@qq.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [54084da](https://github.com/vllm-project/vllm/commit/54084da6dad96c4fc657ea13b4327ca511cd5d7a)

- **作者**: Taewoong Kim
- **时间**: 2026-12-30T04:19:44Z
- **提交信息**: [Bugfix][Frontend] Skip traceback for generative scoring client errors (#73153)

Signed-off-by: Taewoong Kim <ktw2172@gmail.com>

### [e1d14ca](https://github.com/vllm-project/vllm/commit/e1d14caab688b57a256b7304ec5c90598900e05f)

- **作者**: Jared Wen
- **时间**: 2026-12-30T04:05:59Z
- **提交信息**: [Model Support] GLM-5.4 (#77220)

Signed-off-by: Jared Wen <jaredwen@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Signed-off-by: JaredforReal <w1343183023@gmail.com>
Co-authored-by: Yuxuan Zhang <Yuxuan.Zhang2@liverpool.ac.uk>
Co-authored-by: Ao Shen <aoshen@inferact.ai>
Co-authored-by: Zhewen Li <zhewenli@inferact.ai>
Co-authored-by: Juntian Liu <Juntianl777@gmail.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: JaredforReal <w1343183023@gmail.com>
Co-authored-by: Hanting Ma <19025408700@163.com>
Co-authored-by: AlexMa616 <hantingma616@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c205d94](https://github.com/vllm-project/vllm/commit/c205d94132a335c295b1c49033a4524ffa2fe48a)

- **作者**: Tianyu Guo
- **时间**: 2026-12-30T04:05:55Z
- **提交信息**: [CI][EC] Fix flaky Mooncake late-abandon test (#78900)

Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b787cf4](https://github.com/vllm-project/vllm/commit/b787cf4821e5ed3b2b0a6effe96caf4547d3dacc)

- **作者**: Yu-Cheng Chang (Andrew)
- **时间**: 2026-12-30T03:58:16Z
- **提交信息**: [MM][Perf] Capture exact encoder token budgets for Kimi-VL, Kimi-K2.5 and Kimi-K3 (#78451)

Signed-off-by: Andrew Chang <69671930+Andrushika@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [ff033fe](https://github.com/vllm-project/vllm/commit/ff033fee4d9ac376ad7c1e8ea33361a907220d0d)

- **作者**: 최재영
- **时间**: 2026-12-30T03:53:39Z
- **提交信息**: [Bugfix][Multimodal] Keep the processed audio feature lengths in Qwen3-Omni (#68937)

Signed-off-by: 최재영 <144660874+Jaeyeong-CHOI@users.noreply.github.com>
Co-authored-by: OpenAI Codex (GPT-6 Astra) <noreply@openai.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b8d9f69](https://github.com/vllm-project/vllm/commit/b8d9f691cc4de6a621637f2441a0d5293ddf7fb6)

- **作者**: Artur Fierka
- **时间**: 2026-12-30T03:48:59Z
- **提交信息**: [XPU][Model][Quantization][Spec Decode] Inkling 2 on Intel XPU: text models, DSpark and vision (#71263)

Signed-off-by: Artur Fierka <artur.fierka@intel.com>
Signed-off-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Dario Albers <79027318+riceharvest@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: xiangdong <40376367+zxd1997066@users.noreply.github.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: GitHub Copilot <198982749+Copilot@users.noreply.github.com>

### [12b51ad](https://github.com/vllm-project/vllm/commit/12b51adaf9855c7f719792555e9d211e9b42ecf5)

- **作者**: Tyler Ailes
- **时间**: 2026-12-30T03:42:17Z
- **提交信息**: [Frontend] Honor request priority on the transcription and translation APIs (#67255)

Signed-off-by: tailes14 <tyler.ailes2323@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [7fbe984](https://github.com/vllm-project/vllm/commit/7fbe984ada775f5c3e2d6bb7ad7c8298fb55439d)

- **作者**: Kevin Wang
- **时间**: 2026-12-30T03:40:06Z
- **提交信息**: [ROCm] Enable HY4 Flash on gfx942 (MI300X / MI325X) (#73233)

Signed-off-by: Kevin Wang <238553930+kevinwang-gfx9@users.noreply.github.com>
Co-authored-by: Kevin Wang <238553930+kevinwang-gfx9@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d4061b4](https://github.com/vllm-project/vllm/commit/d4061b40fc752bef721c268f880244e74b454324)

- **作者**: Chenlitao1e
- **时间**: 2026-12-30T03:20:21Z
- **提交信息**: [Perf][Frontend] Build rerank response objects only for top_n results (#72003)

Signed-off-by: Chenlitao1e <chenlitao1231@163.com>

### [9b304c1](https://github.com/vllm-project/vllm/commit/9b304c1f7c41b7ce21cdb9567279b7c9a3b1b5e3)

- **作者**: Chao Xu
- **时间**: 2026-12-30T02:44:32Z
- **提交信息**: [Bugfix][ROCm] Count the DSA MoE output once under TP with DP + EP (#77709)

Signed-off-by: chao-xu-spec <chaox@amd.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [42e9de7](https://github.com/vllm-project/vllm/commit/42e9de72f36f8aa10ea45eb6bdb53a3bf00fdbe2)

- **作者**: Ylean
- **时间**: 2026-12-30T02:21:15Z
- **提交信息**: [Perf][Model] Avoid full-sequence DeepStack temporary allocation (#78500)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [2db85e2](https://github.com/vllm-project/vllm/commit/2db85e2172048a5dcba05531a445a87329cad59a)

- **作者**: indivats
- **时间**: 2026-12-30T01:56:58Z
- **提交信息**: [Bugfix] Limit the KV-sizing spread step to max_num_active_seqs (#72566)

Signed-off-by: Indira Vats <Indira.Vats@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Hongxia Yang <62075498+hongxiayang@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [227d4cf](https://github.com/vllm-project/vllm/commit/227d4cf20497b3cf2da43feb8154b4935367464d)

- **作者**: Vadim Gimpelson
- **时间**: 2026-12-30T01:55:13Z
- **提交信息**: [Quantization] Support ModelOpt NVFP4 and mixed precision in get_checkpoint_quant_keys (#76604)

Signed-off-by: Vadim Gimpelson <vadim.gimpelson@gmail.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>

### [918e001](https://github.com/vllm-project/vllm/commit/918e0011d48538215993f0f8c987a64667abef0c)

- **作者**: Tianyu Guo
- **时间**: 2026-12-30T01:35:27Z
- **提交信息**: [Bugfix][EC] Allow local embeddings in mixed Mooncake requests (#77702)

Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3499735](https://github.com/vllm-project/vllm/commit/3499735301f09c8d2269be506cec4758511a2046)

- **作者**: freyfwt
- **时间**: 2026-12-30T01:35:07Z
- **提交信息**: [Bugfix][Multimodal] Resolve image processor config under ModelScope (#78607)

Signed-off-by: freyfwt <freytian1996@gmail.com>
Co-authored-by: ArtemVorozhtsov <51412601+ArtemVorozhtsov@users.noreply.github.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9945a04](https://github.com/vllm-project/vllm/commit/9945a0422530e2d39281fe10577bedd662341d39)

- **作者**: Cheng Rui
- **时间**: 2026-12-30T01:10:17Z
- **提交信息**: [Bugfix][Spec Decode] Preserve adaptive draft budgets with invalid confidences (#69440)

Signed-off-by: Cheng Rui <286040359@qq.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: Stu Cao <stu@primeintellect.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [d8f81f0](https://github.com/vllm-project/vllm/commit/d8f81f05f4af7f950b5a2c79693bb3adb6027f89)

- **作者**: Akshan Krithick
- **时间**: 2026-12-30T01:09:08Z
- **提交信息**: [Bugfix][Benchmark] Harden SSE handling: split separators and CRLF framing (#61534)

### [f5f5233](https://github.com/vllm-project/vllm/commit/f5f52334c0e462ffd8cc405114c495e38be793d9)

- **作者**: Xiaoyuan Wang
- **时间**: 2026-12-30T01:08:44Z
- **提交信息**: [Bugfix][Core] Keep PP stages stepping until they save the last Mamba state (#77104)

Signed-off-by: Xiaoyuan Wang <174581044+XiaoyuanWang111@users.noreply.github.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Xiaoyuan Wang <174581044+XiaoyuanWang111@users.noreply.github.com>

### [bf5fd3c](https://github.com/vllm-project/vllm/commit/bf5fd3cec420d3d5165e4a08ae8e08df4902fa1a)

- **作者**: lazymio
- **时间**: 2026-12-30T00:23:38Z
- **提交信息**: [Model][DSv4.1] Remove dead Hopper and Ampere kernels introduced by #66497 (#77746)

Signed-off-by: lazymio <mio@lazym.io>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-31
**监控日期**: 2026-12-30
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8736
- **最后更新**: 2026-12-31T02:32:19Z

## 提交统计

- **昨日提交总数**: 48
- **提交者数量**: 30
- **主要提交者**: amy-why-3459, Vidit Shrimali, Ricardo Noriega

## AI分析总结

# vllm-omni 昨日提交分析（第 1/1 批，48 条）

## 1. 主要更新类型
- **Bug 修复占绝对主导**（约 30 条），集中在 Realtime/Duplex 双工对话、Tool Calling、Diffusion 扩散模型与流式输出场景
- **硬件适配**（Ascend NPU 相关约 8 条），涉及 Ascend910C、A2/A3 平台的镜像、KV 分配与算子融合
- **CI/Build 优化**（约 10 条），提升测试覆盖率与流水线效率
- **新特性与性能优化**（约 6 条），如 MoE 专家并行、CUDA Graph 配置、流式 KV 模块化

## 2. 关键变更点与项目方向的关系
- **全双工（Duplex）与 Realtime 是核心战场**：大量修复围绕工具调用（tool calls）在双工流中的配对、保序、去重与状态管理（如 #13441、#13144、#12864、#12760），直接支撑 README 所述 "omni-modality model serving" 的实时交互能力
- **多模态工具调用一致性**：多条提交确保音频/纯音频请求中工具调用不被丢弃（#13439、#13330），体现对 OpenAI 兼容 API 语义完整性的重视
- **Ascend 生态持续深化**：从 MiniCPM-o 双工批量默认启用、Vidu S3 Pro MoE 融合、到 v0.36.0 NPU 基础镜像，表明华为 Ascend 是重点支持硬件
- **MiniCPM-o 5.5 全面落地**：CI 覆盖、CUDA Graph profile、兼容补丁、部署配置多管齐下，是近期主力模型
- **Diffusion 管线扩展**：Wan、FLUX.2、MiniMax-H3、Cache-DiT 等修复与 CPU 执行支持，拓展了图像/视频模态的服务范围

## 3. 对项目的影响与潜在意义
- 双工与工具调用修复显著提升**生产环境可靠性**，减少实时对话中工具链断裂、状态错乱等严重问题
- Ascend 适配成熟度提升，有利于**国产硬件部署**和用户扩展
- CI 优化（按路径路由、真实权重测试、减少冗余启动）降低维护成本，加快迭代速度
- 扩散模型 CPU 支持与 MPS 内存修复，扩大了**硬件覆盖面**（Intel、Apple Silicon）

## 4. 值得关注的技术点
- **Head Expert Parallelism + 权重预取**（#12046）：多头 MoE 的专家并行是性能关键创新
- **流式 KV 续接模块化与零拷贝双工 prefill 切片**（#13000）：架构级重构，提升双工推理效率
- **AllGather-KV 联合 padding mask 保留**（#10973）：分布式注意力正确性修复，影响大
- **懒加载 vLLM 0.36.0 兼容补丁**（#13375）：优雅处理上游依赖演进
- **延迟替换副本在读者失败后的存活保证**（#12883）：涉及服务高可用机制
- 部分提交出现 Claude/AI 协作者署名，反映 AI 辅助开发已常态化

## 5. 结合 README 背景对项目发展的影响
vllm-omni 定位为"人人可用的易、快、廉价全模态模型服务"。本批提交表明项目正处于**从功能构建转向生产加固**的阶段：以双工实时交互和工具调用的正确性为基石，夯实 Realtime API 的可靠性；同时通过 Ascend/NPU 深度适配和多硬件 CI 覆盖，兑现"cheap"与广泛可用的承诺；扩散模型与流式 KV 优化则持续扩展"omni-modality"的边界。整体上，这些改动共同推动项目向**稳定、多硬件、全模态**的生产级服务平台演进。

## 详细提交记录

### [43cab3e](https://github.com/vllm-project/vllm-omni/commit/43cab3efac7aedf6c463474b5429a8141d60f13f)

- **作者**: cherry77-cloud
- **时间**: 2026-12-30T18:04:28Z
- **提交信息**: [Bugfix] Preserve joint padding masks in AllGather-KV attention (#10973)

Signed-off-by: taking-lying-flat <1615405@qq.com>

### [58e826b](https://github.com/vllm-project/vllm-omni/commit/58e826b59749e3abc4a28fea95b4d8093e492355)

- **作者**: yezhi0312
- **时间**: 2026-12-30T17:44:25Z
- **提交信息**: [Hardware][Ascend] Enable MiniCPM-o duplex audio batching by default on Ascend910_9382(910C) (#13258)

Signed-off-by: yezhi0312 <liuyue199903@icloud.com>
Signed-off-by: yezhi0312 <jsffn464ny@privaterelay.appleid.com>
Co-authored-by: yezhi0312 <liuyue199903@icloud.com>

### [cdb3ff8](https://github.com/vllm-project/vllm-omni/commit/cdb3ff887536df55e27b6c03f99becd4a828bd85)

- **作者**: NATURE
- **时间**: 2026-12-30T17:41:29Z
- **提交信息**: [Bugfix][Realtime] Pair tool results with calls in the rendered history (#13441)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [a3cc0c8](https://github.com/vllm-project/vllm-omni/commit/a3cc0c895ab63d17086d5a9ac98c3ff2dc573166)

- **作者**: XingLong
- **时间**: 2026-12-30T17:26:18Z
- **提交信息**: [Hardware][Ascend] Fuse Vidu S3 Pro MoE routing/unpermute and use one G16 grouped matmul (#13089)

Signed-off-by: XingLong <2741162283@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [683a56f](https://github.com/vllm-project/vllm-omni/commit/683a56f9c8809318a6e90453ea559507f8092214)

- **作者**: Jay
- **时间**: 2026-12-30T16:39:05Z
- **提交信息**: Keep partial-audio byte accounting when word-timestamp streaming fails mid-stream (#12179)

### [24da0b7](https://github.com/vllm-project/vllm-omni/commit/24da0b72a4a07f5a6a775497fa0166c8d7c7f694)

- **作者**: Jicheng Li
- **时间**: 2026-12-30T16:21:42Z
- **提交信息**: [Bugfix] Include root inserts when Realtime context starts at the first item (#12474)

### [a1f3697](https://github.com/vllm-project/vllm-omni/commit/a1f36971183d3ddbb157e5caeea63ed7e3ba209f)

- **作者**: YuXuanZhou
- **时间**: 2026-12-30T16:20:22Z
- **提交信息**: [Bugfix][Realtime] Prevent next-turn media cache misses after cancellation (#13144)

Signed-off-by: Qiuzhi Developer <198601147+YZYY95K@users.noreply.github.com>
Co-authored-by: Qiuzhi Developer <198601147+YZYY95K@users.noreply.github.com>

### [ae994b0](https://github.com/vllm-project/vllm-omni/commit/ae994b057fa2e8199420014b9926c7949e1bc0f7)

- **作者**: Sheng GAO
- **时间**: 2026-12-30T15:52:01Z
- **提交信息**: [Bugfix] Count streaming video frames with the encoder layout (#12215)

### [16923c3](https://github.com/vllm-project/vllm-omni/commit/16923c393b52518673dc79be6b5c82d58cf93d38)

- **作者**: NATURE
- **时间**: 2026-12-30T15:49:56Z
- **提交信息**: [Bugfix] Keep Chat Completions tool calls when an audio choice has no waveform (#13439)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [ac17c85](https://github.com/vllm-project/vllm-omni/commit/ac17c85a0aa0f6f4890e484933ffdb429fdfcb9e)

- **作者**: wangyu
- **时间**: 2026-12-30T15:32:23Z
- **提交信息**: [CI/Build] Route CUDA Ready jobs by changed source paths (#13423)

Signed-off-by: wangyu (FD) <w00613184@china.huawei.com>
Co-authored-by: wangyu (FD) <w00613184@china.huawei.com>

### [0ab1b4d](https://github.com/vllm-project/vllm-omni/commit/0ab1b4de76079fc7fb5a33de7e8312774beb5c60)

- **作者**: EddieTzy
- **时间**: 2026-12-30T15:16:03Z
- **提交信息**: [Model] Add an opt-in single-GPU CUDA Graph profile for MiniCPM-o 5.5 Thinker (#13390)

Signed-off-by: EddieTzy <106955248+EddieTzy@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [2d90e01](https://github.com/vllm-project/vllm-omni/commit/2d90e01ff5a489cb1c8afab2495eb6de2385c959)

- **作者**: amy-why-3459
- **时间**: 2026-12-30T15:02:24Z
- **提交信息**: [CI/Build] Add MiniCPM-o 5.5 CUDA and NPU coverage alongside 4.5 (#13309)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Signed-off-by: wuhaiyan <wuhaiyan@wuhaiyandeMacBook-Air.local>
Co-authored-by: wuhaiyan <wuhaiyan@wuhaiyandeMacBook-Air.local>

### [1b2ae8b](https://github.com/vllm-project/vllm-omni/commit/1b2ae8bd97db2c4506b90ad4a465d20103907dc5)

- **作者**: chickeyton
- **时间**: 2026-12-30T14:01:07Z
- **提交信息**: [Bugfix] Retire AR-Diffusion session ownership before replica slot reuse (#13393)

### [0b963ed](https://github.com/vllm-project/vllm-omni/commit/0b963ed6bb48545125215f4c25d1b85fbfb9074a)

- **作者**: chickeyton
- **时间**: 2026-12-30T13:41:01Z
- **提交信息**: [Bugfix] Keep replacement replicas alive after queued reader failures (#12883)

### [8892436](https://github.com/vllm-project/vllm-omni/commit/88924367651787bb77c0544716eaa570473ec06b)

- **作者**: Yiming Huang
- **时间**: 2026-12-30T13:30:47Z
- **提交信息**: [Bugfix] Preserve usage and finish reason for audio-only chat (#13028)

Signed-off-by: Tim002 <HolaTim@hotmail.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Signed-off-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>
Co-authored-by: Tim002 <HolaTim@hotmail.com>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>

### [23ed124](https://github.com/vllm-project/vllm-omni/commit/23ed1245162fa9e085bb3568ab12d749afa136fa)

- **作者**: NATURE
- **时间**: 2026-12-30T13:19:28Z
- **提交信息**: [Bugfix][Duplex] Identify overlapping tool results in Nemotron and Realtime-Venus (#13405)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [7bd415a](https://github.com/vllm-project/vllm-omni/commit/7bd415a7ee6474f5791e794ffd60be2ea03bbdfe)

- **作者**: Zeng Chuang
- **时间**: 2026-12-30T13:06:50Z
- **提交信息**: [CI/Build][NPU] Run VoxCPM2 Ready tests with real weights on A3 (#13187)

### [7fc2bf3](https://github.com/vllm-project/vllm-omni/commit/7fc2bf3f9be70f022d108f16473dd4a89b77c745)

- **作者**: amy-why-3459
- **时间**: 2026-12-30T13:01:10Z
- **提交信息**: [Model] Update MiniCPM-o 5.5 duplex and Ascend deployment profiles (#13416)

### [f0e3db7](https://github.com/vllm-project/vllm-omni/commit/f0e3db775e196dd14652f5e8ac45dd446a0c1a6d)

- **作者**: Mingqin Hou
- **时间**: 2026-12-30T12:58:52Z
- **提交信息**: [Bugfix] Isolate MiniMax H3 TeaCache CPU tests from AdaLN offload defaults (#13074)

### [515e397](https://github.com/vllm-project/vllm-omni/commit/515e397bebe417ffd9de5c625e4fe81280dfe486)

- **作者**: Jinhao Liu
- **时间**: 2026-12-30T11:27:39Z
- **提交信息**: [CI/Build] Reuse the CPU forkserver for the grouped chunk Gloo test (#13377)

Signed-off-by: Loken-Lau <loken315@outlook.com>

### [d4e8f89](https://github.com/vllm-project/vllm-omni/commit/d4e8f891414682da3d0c53c2f8a961052e663933)

- **作者**: amy-why-3459
- **时间**: 2026-12-30T11:26:39Z
- **提交信息**: [Core] Add lazy runtime vLLM 0.36.0 compat patch for MiniCPM-o 5.5 (#13375)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [fa18885](https://github.com/vllm-project/vllm-omni/commit/fa188850f522bb34e16bab95c98dc3518fd29c0b)

- **作者**: lvjunmao
- **时间**: 2026-12-30T11:23:06Z
- **提交信息**: [Feature][MHMoE] Head Expert Parallelism with Weight Prefetch for Multi-Head MoE (#12046)

Signed-off-by: lvjunmao <lvjunmao@huawei.com>
Co-authored-by: lvjunmao <lvjunmao@huawei.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [57fd020](https://github.com/vllm-project/vllm-omni/commit/57fd0202abc8b93d844061839ddecb6ea3f0383d)

- **作者**: Ricardo Noriega
- **时间**: 2026-12-30T11:17:54Z
- **提交信息**: [Bugfix][Fish Realtime] Wire end-to-end tool calling in full-duplex runtime (#12501)

Signed-off-by: Ricardo Noriega De Soto <rnoriega@redhat.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [7759307](https://github.com/vllm-project/vllm-omni/commit/77593070dc82c3836be7f7a96e829049b20bdc56)

- **作者**: chickeyton
- **时间**: 2026-12-30T11:16:42Z
- **提交信息**: [Bugfix] Preserve the first DuplexOmni audio chunk without PyAV (#12873)

Signed-off-by: chickeyton <ngton2014@gmail.com>
Co-authored-by: NingLee <ning.lee@outlook.com>

### [7130305](https://github.com/vllm-project/vllm-omni/commit/71303058b41656da5f28ccc6f29567d3d1612b69)

- **作者**: zzh
- **时间**: 2026-12-30T11:16:32Z
- **提交信息**: [Bugfix][Diffusion] Validate Wan LoRA scaling before fusing active adapters (#13387)

Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: chickeyton <ngton2014@gmail.com>
Co-authored-by: lianxiaozhi <316426572+lianxiaozhi@users.noreply.github.com>

### [b8c0d84](https://github.com/vllm-project/vllm-omni/commit/b8c0d8460164108b5bf12066bc3c6efce3a8b1d6)

- **作者**: DarkMatter
- **时间**: 2026-12-30T11:14:52Z
- **提交信息**: [NPU] Bump mindiesd from 3.4.0 to 3.4.1 in NPU requirements (#13283)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [62e1ba4](https://github.com/vllm-project/vllm-omni/commit/62e1ba4ce9e3b127da4cd83b95648eb0d188960b)

- **作者**: Xinghao Huang
- **时间**: 2026-12-30T10:33:49Z
- **提交信息**: [Bugfix] Chat: keep tool calls in audio-only requests (#13330)

Signed-off-by: jacobhuang <33238333+JacobHuang91@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.6 <noreply@anthropic.com>
Co-authored-by: NATURE <wzliu@connect.hku.hk>

### [fc98b42](https://github.com/vllm-project/vllm-omni/commit/fc98b42a6d5afd0882199a9b5635d850b3f97a7b)

- **作者**: Lisa W.
- **时间**: 2026-12-30T10:10:27Z
- **提交信息**: [Bugfix][Duplex] Qwen3-Omni: keep tool calls with their question (#12772)

Signed-off-by: Lisa W. <44722468+lisawocado@users.noreply.github.com>
Co-authored-by: NATURE <wzliu@connect.hku.hk>

### [5815cb3](https://github.com/vllm-project/vllm-omni/commit/5815cb3162376b890521cc575a0db4572fb4ee65)

- **作者**: Zeng Chuang
- **时间**: 2026-12-30T08:09:14Z
- **提交信息**: [CI/Build] Skip stage 0 FlashInfer autotuning in the Qwen3-Omni NVFP4 test (#13186)

Signed-off-by: zengchuang <zengchuang3@huawei.com>

### [18d4cd8](https://github.com/vllm-project/vllm-omni/commit/18d4cd8fd13686b0126ae218a3f859b2e9c2b9e8)

- **作者**: Maithili Joshi
- **时间**: 2026-12-30T08:06:11Z
- **提交信息**: [Frontend] Route duplex sessions by frontend capacity (#12893)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [a32a496](https://github.com/vllm-project/vllm-omni/commit/a32a4967021253f85baef260ae0c76f1ba8be149)

- **作者**: Lisa W.
- **时间**: 2026-12-30T07:37:12Z
- **提交信息**: [Bugfix][Duplex] Qwen3-Omni: keep the calls of one response together (#12864)

Signed-off-by: Lisa W. <44722468+lisawocado@users.noreply.github.com>

### [2e8ea59](https://github.com/vllm-project/vllm-omni/commit/2e8ea59e4e7fd2ead2f7b842355d17416c4717fa)

- **作者**: Vidit Shrimali
- **时间**: 2026-12-30T07:24:37Z
- **提交信息**: [Bugfix][Diffusion] Fix eager VAE tile memory profiling on MPS (#12672)

Signed-off-by: Vidit-lab <179365776+Vidit-lab@users.noreply.github.com>

### [baa1f33](https://github.com/vllm-project/vllm-omni/commit/baa1f336ca7fe49818c663c103fc2a99cf40dc16)

- **作者**: Maithili Joshi
- **时间**: 2026-12-30T06:27:07Z
- **提交信息**: [Core] Track coupled diffusion DP waves (#11680)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [62d7e9d](https://github.com/vllm-project/vllm-omni/commit/62d7e9d38367883fc0269a9a3ed931ee0b4c81ae)

- **作者**: Lisa W.
- **时间**: 2026-12-30T03:57:15Z
- **提交信息**: [Bugfix][Duplex] Report the final output_index for tool calls (#12760)

Signed-off-by: Lisa W. <44722468+lisawocado@users.noreply.github.com>

### [93256e9](https://github.com/vllm-project/vllm-omni/commit/93256e9dcf82d572bff96bae776c28deef732ba2)

- **作者**: Lisa W.
- **时间**: 2026-12-30T03:39:41Z
- **提交信息**: [Bugfix] Sage-Interaction: keep JSON tool results intact (#12759)

Signed-off-by: Lisa W. <44722468+lisawocado@users.noreply.github.com>

### [d657c40](https://github.com/vllm-project/vllm-omni/commit/d657c406b81c61ea661868984871847a7f7ed4f3)

- **作者**: DiQu1997
- **时间**: 2026-12-30T03:26:48Z
- **提交信息**: [Bugfix][Duplex] JoyAI: keep unseen delegated answers pending (#13081)

Signed-off-by: Di Qu <diqu97@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [20958cd](https://github.com/vllm-project/vllm-omni/commit/20958cd117d6feebff59caca5d2627e11779ebb6)

- **作者**: Haoyang Zhu
- **时间**: 2026-12-30T03:21:44Z
- **提交信息**: [Hardware][Ascend] Use v0.36.0 NPU base images and validate Ascend KV allocation (#13314)

Signed-off-by: HowYoung0202 <zhy2212764914@163.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>
Co-authored-by: Zhou Taichang <78459970+tzhouam@users.noreply.github.com>

### [d98d582](https://github.com/vllm-project/vllm-omni/commit/d98d58285c936959ae9645b55ee9e2491c374139)

- **作者**: Jicheng Li
- **时间**: 2026-12-30T02:21:38Z
- **提交信息**: [CI/Build] Avoid a heartbeat timeout race in the OmniCoordinator test (#12472)

Signed-off-by: Jicheng Li <17228089+Li-Jicheng@users.noreply.github.com>
Co-authored-by: Jicheng Li <17228089+Li-Jicheng@users.noreply.github.com>

### [69afc4e](https://github.com/vllm-project/vllm-omni/commit/69afc4e22b6e01dfb1686f1bc4f62a35100f2fa8)

- **作者**: amy-why-3459
- **时间**: 2026-12-30T01:59:06Z
- **提交信息**: [Core] Stream MiniCPM-o 4.5 duplex outputs as deltas and disable duplex WebSocket deflate (#12303)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [daac77f](https://github.com/vllm-project/vllm-omni/commit/daac77fbe76439a9fa492ab3cf427e0ef9a73937)

- **作者**: LinQi
- **时间**: 2026-12-30T01:50:57Z
- **提交信息**: [Bugfix] Reset stale Cache-DiT SCM policy and unify Wan2.2 S2V refresh (#13078)

### [555ae08](https://github.com/vllm-project/vllm-omni/commit/555ae08158427cf0c9233e5337a028e0d3aa8d7d)

- **作者**: biuxs
- **时间**: 2026-12-30T01:49:19Z
- **提交信息**: [Bugfix] Convert FLUX.1-Kontext edit inputs to RGB before VAE encoding (#13335)

Signed-off-by: biuxs <595711149@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [b861df0](https://github.com/vllm-project/vllm-omni/commit/b861df0797526b4a0ac85fe9aa85c5b4e4de467a)

- **作者**: wangyu
- **时间**: 2026-12-30T01:41:00Z
- **提交信息**: [CI/Build] Reduce Qwen3-Omni server starts in H100 entrypoint tests (#13303)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [55ed8a2](https://github.com/vllm-project/vllm-omni/commit/55ed8a21866449eb1d78afa13964df47e8eb4491)

- **作者**: wangyu
- **时间**: 2026-12-30T01:40:45Z
- **提交信息**: [CI/Build] Enforce MiniMax-H3-Image Diffusers accuracy thresholds (#13290)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [32f6da2](https://github.com/vllm-project/vllm-omni/commit/32f6da227063b78bf914893aafb50bd9dab3e07b)

- **作者**: biuxs
- **时间**: 2026-12-30T01:29:14Z
- **提交信息**: [Bugfix] Reuse initial noise outside the FLUX.2 Klein inpainting mask (#13273)

Signed-off-by: biuxs <595711149@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [f42bbd7](https://github.com/vllm-project/vllm-omni/commit/f42bbd7ad385d17397af53065f7f5d15f147f8a0)

- **作者**: amy-why-3459
- **时间**: 2026-12-30T01:24:22Z
- **提交信息**: [Core][Model] Modularize streaming KV continuation and zero-copy duplex prefill slicing (#13000)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [f185a90](https://github.com/vllm-project/vllm-omni/commit/f185a90cb5f3661e0b2a7970978d07cb7bfbc687)

- **作者**: Oliver7th
- **时间**: 2026-12-30T01:24:18Z
- **提交信息**: [Bugfix] Use native MAGI-2 TurboVAE RMSNorm on Ascend A2 and A3 (#13254)

Signed-off-by: Oliver7th <1105319308@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [a2f5b8d](https://github.com/vllm-project/vllm-omni/commit/a2f5b8d1b19b8ca452a2608b5a783fe327d57b41)

- **作者**: biuxs
- **时间**: 2026-12-30T01:15:36Z
- **提交信息**: [Bugfix] Keep source conditioning when FLUX.2 Klein edits use a reference image (#13337)

Signed-off-by: biuxs <595711149@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [d3c93c3](https://github.com/vllm-project/vllm-omni/commit/d3c93c391b4c2ff9a8df61498f6c43e160276653)

- **作者**: Sihan Chen
- **时间**: 2026-12-30T00:32:22Z
- **提交信息**: [Feature][Diffusion] Support CPU execution for diffusion encode stages (#11764)

Signed-off-by: sihancx <sihan.chen@intel.com>
Signed-off-by: Chendi Xue <chendi.xue@intel.com>
Co-authored-by: Chendi Xue <chendi.xue@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---
