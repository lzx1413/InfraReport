# GitHub Stars 合并报告 - 2026-12-01

**合并日期**: 2026-12-02
**监控日期**: 2026-12-01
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


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2318
- **最后更新**: 2026-12-01T23:31:11Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 3
- **主要提交者**: Coach257, dongyang1006, zpl1n

## AI分析总结

## ByteDance-Seed/VeOmni 昨日提交分析

### 1. 主要更新类型
- **功能新增（feat）**：Agent 技能增强、token_mean 损失归约、PIL/字典图片输入支持
- **Bug 修复（fix）**：多 rank FSDP2 reduce-scatter 通信错误、interleave schema 不匹配错误提示
- **文档/运维（chore/docs）**：Ascend 设备命名标准化
- 整体属于一次**均衡的迭代批次**，同时覆盖了训练核心、数据管线、Agent 工程与文档运维四条线。

### 2. 关键变更点及与项目方向的关系
- **分布式训练正确性修复**：第 3 条将 ExtraParallel FSDP2 的 reduce-scatter 改为 SUM 归约，直接关系到"Model-Centric Distributed Recipe Zoo"这一核心目标——分布式训练配方的正确性是 VeOmni 存在的基础，这类修复对大规模多卡训练的数值一致性至关重要。
- **训练可观测性**：第 4 条引入 token_mean 损失归约并配套可观测性改进。在 MoE/多模态混合训练中，token 数差异极大，按 token 平均比按样本平均更能真实反映训练状态，这与项目"Scaling Any Modality"的多模态训练定位高度契合。
- **数据入口友好化**：第 2、6 条分别改进了 interleave schema 报错和图片输入兼容性（PIL/字典），降低了用户接入多模态数据的门槛。
- **Agent 能力强化**：第 5 条为 SeedOmni 补充端到端 playbook 和不变量约束，属于将训练配方沉淀为可复用、可审计的工程实践。
- **平台兼容**：第 1 条统一 Ascend 设备命名，体现对国产算力生态（昇腾）的持续适配。

### 3. 对项目的影响和潜在意义
- 修复类提交提升了大规模训练的**数值可靠性**，降低了用户踩坑成本。
- 可观测性与错误提示改进，使 VeOmni 从"能跑"向"好用、可诊断"演进，有助于生态采用。
- Ascend 适配延续了项目多硬件后端（CUDA/NPU）的战略，扩大部署覆盖面。
- Agent playbook 的沉淀意味着项目开始重视**训练流程的标准化与知识复用**，对长期维护有积极意义。

### 4. 值得关注的技术点
- **SUM vs 其他归约在 FSDP2 reduce-scatter 中的选择**：这涉及 PyTorch 分布式原语的语义细节，值得深入 review 以确认是否影响梯度累积逻辑。
- **token_mean 损失的实现方式**：需关注其在梯度反传中的权重计算是否与梯度累积、损失缩放（loss scaling）正确配合。
- **PIL/字典图片输入**：接口层的灵活性提升，但要注意是否引入了隐式的格式转换开销。

### 5. 对项目发展的整体影响
结合 README，VeOmni 的目标是提供可扩展的多模态模型训练分布式配方库。这批提交呈现清晰的"**内功修炼**"特征：核心分布式正确性修复保障了配方库的可信度，token_mean 与可观测性提升了多模态混合训练的可调控性，数据入口与 Agent 工程则降低了使用与复用成本，Ascend 适配扩展了硬件生态。这些变更虽单个体量不大，但共同推动项目从"论文原型"向"生产级训练框架"迈进，为后续更复杂的多模态配方发布奠定基础。

## 详细提交记录

### [aa71fbd](https://github.com/ByteDance-Seed/VeOmni/commit/aa71fbd07a8a498a417b6f5260a23b412e15e5e4)

- **作者**: zpl1n
- **时间**: 2026-12-01T11:33:14Z
- **提交信息**: [docs, ops, docker] chore: standardize Ascend device names (#1524)

### [cf27d90](https://github.com/ByteDance-Seed/VeOmni/commit/cf27d90563fa922779b9ce2e4a751cc3e3db2954)

- **作者**: dongyang1006
- **时间**: 2026-12-01T10:40:33Z
- **提交信息**: [data, docs] fix: surface actionable error for interleave schema mismatches (#1523)

Co-authored-by: shizhelun <shizhelun@bytedance.com>

### [54c0f79](https://github.com/ByteDance-Seed/VeOmni/commit/54c0f79a5fc15c21533620e5a36ce0fb9fd26372)

- **作者**: Coach257
- **时间**: 2026-12-01T08:30:43Z
- **提交信息**: [dist] fix: use SUM reduction for multi-rank ExtraParallel FSDP2 reduce-scatter (#1506)

### [237d589](https://github.com/ByteDance-Seed/VeOmni/commit/237d58990a01e234123a37e78752f238c8175c8e)

- **作者**: Coach257
- **时间**: 2026-12-01T08:30:31Z
- **提交信息**: [omni, trainer, logging] feat: add token_mean loss reduction and observability improvements (#1505)

### [c42a40c](https://github.com/ByteDance-Seed/VeOmni/commit/c42a40c76a72c18119bb97ac7daab468c3cd5a8c)

- **作者**: Coach257
- **时间**: 2026-12-01T07:41:34Z
- **提交信息**: [agent] feat: strengthen SeedOmni skill with end-to-end playbook and invariants (#1525)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [21307e0](https://github.com/ByteDance-Seed/VeOmni/commit/21307e0c69110373c63a3c42b050f25e9bd1e822)

- **作者**: dongyang1006
- **时间**: 2026-12-01T05:10:56Z
- **提交信息**: [data, docs] feat: accept PIL and dict image inputs in load_image (#1520)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3044
- **最后更新**: 2026-12-02T04:14:06Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 1
- **主要提交者**: Bilang ZHANG

## AI分析总结

# LightX2V 仓库昨日提交分析

## 1. 主要更新类型

- **性能优化为主**，辅以功能新增与 Bug 修复的综合迭代
- 性能优化：8×L40S 多卡推理加速、MiniMax-H3 序列并行调优
- 功能新增：H3-Image 支持 JPEG/WebP 输出质量控制，并同步响应结构
- Bug 修复：Wan I2V 模型的图像尺寸处理问题

## 2. 关键变更点及其与项目整体方向的关系

- 项目定位为轻量、高效的视频/图像生成推理框架，核心诉求是"跑得快、跑得省、易部署"
- 针对 8 卡 L40S 生产环境优化 MiniMax-H3-Image 推理，直接服务于多卡部署场景的性能需求
- 序列并行（sequence parallelism）优化提升高分辨率、长序列生成任务的可扩展性
- JPEG/WebP 质量参数与响应同步属于 API 层完善，便于下游应用统一集成与画质控制
- Wan I2V 尺寸修复表明项目在持续维护主流开源视频模型（Wan），保障核心任务链路稳定

## 3. 对项目的影响和潜在意义

- 提升多卡推理吞吐与资源利用率，显著降低用户在生产环境中的部署与算力成本
- API 能力更完整，增强对画质控制、统一响应格式等生产级工作流的支持
- 尺寸类 Bug 修复直接改善 I2V 任务的可用性与最终生成质量
- 提交带 PR 编号与 Co-authored-by 署名，显示项目处于活跃的社区协作与快速迭代期

## 4. 值得关注的技术点

- 8×L40S 配置下的多卡推理优化策略，涉及算子、通信与调度层面的调优
- 序列并行技术在图像生成模型上的落地与性能平衡
- 图像编码质量参数（JPEG/WebP quality）与生成管线的集成方式
- 跨模型、跨任务的响应格式一致性设计，体现接口规范化思路

## 5. 基于项目背景对发展影响的评估

- README 显示项目配备中英文文档、Docker 支持与 Apache 2.0 许可，走的是"生产可用的开源框架"路线
- 本轮提交从性能、API、稳定性三个维度同步推进，契合 README 所展示的成熟工程化形象
- 持续的多卡性能优化将巩固其在高效视频/图像生成推理领域的差异化优势，吸引追求部署效率的开发者与企业用户
- 综合来看，这些提交强化了 LightX2V 作为高性能、易集成、持续维护的生成式 AI 推理基础设施的定位，为其在开源社区的长期发展与生态扩展奠定了坚实基础。

## 详细提交记录

### [0f7b2c2](https://github.com/ModelTC/LightX2V/commit/0f7b2c2e5467a477f0f67e13bbd20a2da8150a38)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-01T11:33:21Z
- **提交信息**: perf: optimize MiniMax-H3-Image inference on 8 L40S GPUs (#1779)

### [196db6b](https://github.com/ModelTC/LightX2V/commit/196db6b7c9e6aad6c8f4a415a60dc3d7231b1ced)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-01T08:36:35Z
- **提交信息**: feat(image): support JPEG/WebP quality in H3-Image and sync responses (#1777)

Co-authored-by: NorthCedar

### [51079cf](https://github.com/ModelTC/LightX2V/commit/51079cf63220643d9d06518bf10d52f347ec5d1c)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-01T06:03:37Z
- **提交信息**: erf: optimize MiniMax-H3 sequence parallelism and fix Wan I2V sizing (#1773)

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2349
- **最后更新**: 2026-12-01T07:40:20Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7050
- **最后更新**: 2026-12-02T06:38:54Z

## 提交统计

- **昨日提交总数**: 42
- **提交者数量**: 27
- **主要提交者**: Bastian Hagedorn, ShawRong, Runguo Li

## AI分析总结

# FlashInfer 昨日提交综合分析

## 一、主要更新

**功能新增**：SM120 DSA 索引器支持 DeepSeek-V4.1 候选块与混合长度调度；Nemotron MXFP8 megakernel 实验性 shortcut-overlap 推理；cuDNN 稀疏 MLA 后端（≥128 行自动选择）；page32 残差注意力（NVFP4 KV cache）；批次不变性注意力的自定义掩码与因果/双向键范围；MXFP8 激活 MoE 后端；SM120 纯 RDMA AlltoAll 专家分发；架构中立的 `fp8_blockscale_gemm` 通用前端；Localized trtllm-gen MoE 补全（#9909），支持全量/分域权重共享一份分配与路由元数据外置构建。

**性能优化**：SM90 FP8 block-scale decode GEMM（M≤24 冷态提速 1.52x）；GDN 解码 blocks_per_state 自适应（B200 约 6% 加速）；H100 分页注意力 auto 布局扩展；SM90 MegaMoE FC2 尾声整行存储（尾声指令 459→194 条）；Kimi MegaMoE 几何限制放宽与 256 专家 top-8 单内核路由；长 KV 的 Cake 宽 split-KV 解码与 factored decay prefill（对 cuDNN 达 1.75x+ geomean）；Cake decode GEMM（#10142）为 VR200 新增三个程序，`mm_mxfp8` 提速 1.87–6.20 倍；单发射 SM90 暂存内核（#10145）将 MXFP4/NVFP4 输入暂存从约十次 Torch 启动压缩为单次 CuTe DSL 发射，零临时内存且字节级结果一致；Rubin NVFP4 GEMM/MoE 优化（#9777）统一权重布局，MoE decode 与 prefill 共享预处理权重。

**Bug/CI 修复**：内存序正确性修复（#9769），在五处 stage release 前补 `fence.proxy.async` 消除 TMA 内存序隐患；batch-invariant 构建破坏、滑动窗口 pre-window NaN 传播、split-K 邮箱 cluster 级 acquire、tinygemm bias 读取顺序、NVFP4 辅助内核 stream 竞态、Triton 静态展开编译冻结、TGV 战术路径防护（#9805）等；CI 方面完成 PR 栈 trusted 授权、release runner 加固与双 GPU 测试隔离。

**重构**：PrimTS 注意力按特性分目录（#9982，公共 API 不变）；vendor CuTe DSL 推理快照（#10014）；autotuning 中 FC1/FC2 epilogue 调度可配置。

## 二、项目方向与影响

工作围绕三条主线：一是**批次不变性系列**从注意力掩码统一延伸到 MoE 量化与 CUDA Graph，服务 SGLang/vLLM 投机解码树验证与 Radix 缓存；二是**多后端、多架构、多精度**全覆盖，TRTLLM-GEN、cuDNN、batch-invariant 三类 MLA 路径并行，auto 调度依据实测规则决策；三是**从注意力库向全栈推理加速扩张**，量化格式贯通到 RDMA 通信链路。本次更新直接削减 MoE 解码路径的启动次数、临时内存与内存序竞态，提升推理吞吐与延迟稳定性；自动后端选择与 arch-neutral 前端降低集成门槛；MegaMoE 几何放宽表明项目正从"固定模型特化"走向"通用可配置"，覆盖 DeepSeek、Kimi、MiniMax 等更多模型，为 Blackwell 架构全面铺量做好准备。

## 三、技术关注点

- **字节级等价验证**：单发射内核用 FMA 校正商保证每个 E4M3 字节与真实除法一致；MoE 单内核化承诺 bit-identical 输出，体现极高的数值严谨性。
- **内存序陷阱**：cluster-scope acquire 暴露 CTA 级同步无法覆盖 cluster 写入的隐患；代理栅栏缺失通过检查 30 个编译内核中 28 个的指令序定位，参考 DeepGEMM 做法；PDL 下 epilogue 提前读取过期 bias 属同类错误第三次复现。
- **尾声优化范式**：`stmatrix` 转置加整行 store 精简指令；WINT4→FP8 借 PRMT/XOR 查表复用 MXFP4 流水线实现零硬件成本扩展；`cp.async` 16 字节拷贝绕开 TMA 小盒瓶颈。
- **局部性域双胞胎程序**：利用 die-homed 权重布局在多 die GPU 上做本地 GEMM，同时如实披露对其它调用的性能回退。
- **测量文化**：严格区分冷/热态、CUPTI 设备时间与 trimmed mean，如实披露负面结果；另需警惕两个 PR 文本无冲突但语义互斥（#10228+#9750）引发的协作风险。

## 四、整体评价

FlashInfer 在保持严格性能验证文化的同时，从性能广度（多架构算子与 megakernel 探索）、正确性深度（多处数值与内存序修复）、工程成熟度（CI 加固、测试隔离、通用 API）三个维度推动项目演进，巩固其作为主流 LLM 推理引擎底层算子库的地位。

## 详细提交记录

### [283e69a](https://github.com/flashinfer-ai/flashinfer/commit/283e69ad4c527ee39b9071a87ebacab0bf5d653f)

- **作者**: Gabriel Wu
- **时间**: 2026-12-01T23:52:28Z
- **提交信息**: feat(sm120_dsa_indexer): DeepSeek-V4.1 candidate blocks and mixed-length scheduling for ragged prefill (#10072)

## 📌 Description

This PR extends the experimental SM120 DSA indexer
(`dsa_indexer_det_topk(..., backend="sm120")`, ragged form) in three
ways:
- it supports DeepSeek-V4.1's candidate layers;
- it schedules mixed-length and small prefill calls over every SM;
- it speeds up the prefill scan.

Every decision that depends on row lengths is made on the device, so the
launch sequence depends only on the shapes and the call is CUDA-graph
safe. Results don't depend on the route or the schedule: they are
bitwise identical across schedules, and the tests check this.

### Candidate blocks (DeepSeek-V4.1)

- **Source rows** pass `candidate_out` and `candidate_block_size` (8 or
16). The RESIDENT and SCAN epilogues write each row's block maxima. A
per-row selection then writes the row's candidate blocks into
`candidate_out`, in no particular order.
- **Consumer rows** pass `candidate_blocks`. Each row is masked to its
listed blocks: a key in an unlisted block scores −inf, and the sample
threshold counts only listed keys.
- A split consumer row too long for one selection CTA's registers, but
with top-k to that many listed keys, is selected over its listed keys
only. `split_select_kernel` moves them to the front of the row, guided
by the row's block bitmap, and maps the selected positions back to keys.

Both run in separate kernel instantiations (`kSeg`, `kMask`), so calls
without candidates run the same code as before.

### Scheduling of the resident route

Rows short enough for the resident route run as query blocks, one block
per CTA, in length classes. Before this PR, a call whose blocks didn't
fill whole waves left most SMs idle in its last partial wave. A class
with few long blocks took one SM's latency per block, whatever the other
SMs were doing.

- **One class, leftover blocks.** The blocks past the whole waves may
leave them. `rows_kernel` decides this on the device from a cost rule:
the leftover's longest row, its block count, top-k and the SM count
(`split_min_keys`, `rest_min_keys`). Leaving blocks are split over every
SM (stream-K over their tiles), and their rows are selected by
`split_select_kernel`, one CTA per row.
- **Several classes.** `split_plan_kernel` runs after `rows_kernel` and
splits any class with fewer blocks than SMs, by the same rule. All
classes' remaining whole blocks run in one launch whose CTAs claim
blocks from the plan's list, longest first. That list is in block order
within 1024-key length buckets.
- The queue and the split classes run on per-thread side streams beside
the scan. They do so only when the launch stream has the whole device,
so never on a green context or partition.
- **Join through a counter.** The waves count their CTAs' ends, and the
split selection, the call's last launch, waits for that count. So a
split launch with no block exits immediately instead of waiting at its
exit.
- With whole waves, the waves let the split launch start early only when
the leftover blocks leave. An early release otherwise slowed the waves'
own last blocks.
- With no whole wave, the split launch starts at once and waits for the
waves' end.
- **Calibration.** The cost rule's constants come from calls of equal
blocks timed both ways (keep vs split) over block count, row length,
format, head count and top-k. On that calibration grid the rule's mean
regret is about 0.3 µs, against about 2.5 µs for always splitting.

### Scan operands in registers

The prefill SCAN kernel keeps operands that are fixed for a query block
in registers for the whole block, instead of reloading them for every
128-key tile:
- FP8: the B fragments.
- FP4: the head weights, in addition to the fragments it already kept.

Scores are bit-identical. Only the four SCAN instantiations change.

### What stays the same

- The base SAMPLE, EXACT and RESIDENT instantiations compile to the same
SASS as `main` (compared per kernel, with parameter offsets normalized).
Each new choice is a template parameter or lives in a separate
instantiation.
- The decode path is unchanged: its kernels' SASS matches `main`. Split
rows use their own selection kernel (`SplitSelParams`), so the decode
`select_kernel` and its parameters are as on `main`.

### Fix: decode-scan stage refills

The decode logits scan reads its Q and K stages with `ldmatrix` /
`ld.shared`, then arrives on the empty barrier. The arrive doesn't order
the generic-proxy reads against the TMA refill. The producer now issues
a proxy fence after its empty-barrier wait, before each refill: one
fence per refill rather than one per consumer warp.

### Performance

**Setup:** RTX PRO 6000 Blackwell Server Edition (188 SMs). CUPTI kernel
spans, cold L2, CUDA-graph replay, median µs.
- Every comparison is a speedup: the other pipeline's time divided by
this PR's. Above 1× this PR is faster.
- *vs main* compares with this PR's base. *vs best other* compares with
the fastest valid pipeline among DeepGEMM logits plus the vLLM, GVR,
SGLang or FlashInfer top-k, and b12x.
- Index sets are checked against DeepGEMM + vLLM; a pipeline whose sets
differ beyond k-th ties is left out.
- Each grid ran in one pass on one GPU. The regressions below were
reproduced in alternating runs on one idle GPU.

**Prefill grid, indices only.** T query rows over C cached keys, causal;
76 cells per format (32 and 64 heads, top-k 512 and 2048):

| format | vs main, geomean | vs main, range | vs best other, geomean |
vs best other, lowest |
|---|---|---|---|---|
| FP8 | 1.04× | 0.99–1.14× | 1.15× | 0.98× |
| MXFP4 | 1.05× | 0.97–1.14× | 1.26× | 1.02× |

FP8, 32 heads, top-k 2048:

| cell | PR (µs) | vs main | vs best other |
|---|---|---|---|
| fresh T=2K | 44.5 | 1.01× | 1.25× (vLLM) |
| fresh T=16K | 1993.4 | 1.00× | 1.16× (SGLang) |
| append T=2K, C=32K | 1177.8 | 0.99× | 1.01× (GVR) |
| append T=2K, C=254K | 6485.3 | 1.12× | 1.38× (GVR) |
| append T=8K, C=128K | 14531.1 | 1.12× | 1.23× (GVR) |
| append T=16K, C=240K | 51991.1 | 1.11× | 1.30× (GVR) |
| mixed 4×2K, C=0/16K/64K/200K | 8283.7 | 1.12× | 1.21× (GVR) |
| mixed 8×1K, C=0..248K | 9550.7 | 1.14× | 1.27× (GVR) |

MXFP4, 64 heads, top-k 512:

| cell | PR (µs) | vs main | vs best other |
|---|---|---|---|
| fresh T=2K | 57.8 | 1.00× | 1.14× (vLLM) |
| fresh T=16K | 2058.6 | 1.00× | 1.22× (SGLang) |
| append T=2K, C=32K | 1230.2 | 0.98× | 1.10× (GVR) |
| append T=2K, C=254K | 6880.2 | 1.09× | 1.47× (GVR) |
| append T=8K, C=32K | 4696.1 | 0.98× | 1.16× (GVR) |
| append T=16K, C=240K | 55037.6 | 1.08× | 1.38× (GVR) |
| mixed 4×2K, C=0/16K/64K/200K | 8503.2 | 1.08× | 1.31× (GVR) |
| mixed 8×1K, C=0..248K | 10092.7 | 1.08× | 1.29× (GVR) |

Where the gains come from:
- **Long contexts:** the scan's operands kept in registers.
- **Mixed contexts:** classes scheduled together beside the scan, and
short-handed classes split.

**Known regression against `main`:** MXFP4 64-head appends with C ≈ 32K
run at 0.97–0.98×, from the queue launch's code generation. Every other
cell is at 0.99× or above.

**Loss bar:** one cell trails the best other pipeline: FP8 32-head top-k
512 append T=2K C=32K, at 0.98× against GVR (0.93× on `main`). Every
MXFP4 cell is ahead.

**DeepSeek-V4.1 layers** (32 heads, FP8, top-k 512, 2048 candidate
blocks of 8). Dense layers take an 8K-token chunk; candidate layers
replay the chunk's last 128 rows per request. The baseline is DeepGEMM
logits plus vLLM's candidate helpers and top-k (`main` has no candidate
support). Cells are the speedup over the baseline, with this PR's time
in µs:

| step | dense | source (replay) | consumer (replay) |
|---|---|---|---|
| one chunk at 0K | 1.15× (302.3) | 1.87× (35.6) | 1.03× (36.4) |
| one chunk at 32K | 1.14× (2336.0) | 1.40× (133.9) | 1.09× (118.4) |
| one chunk at 128K | 1.44× (7834.4) | 1.23× (347.4) | 1.20× (325.0) |
| one chunk at 512K | 2.07× (25295.9) | 1.66× (1075.7) | 1.57× (1056.2)
|
| 8 requests, mixed contexts | 1.68× (2353.6) | 5.06× (677.7) | 5.71×
(632.6) |
| 16 requests, mixed contexts | 2.03× (6016.7) | 3.27× (2961.6) | 3.50×
(2801.3) |

**Decode:** unchanged; the kernels' SASS is `main`'s.

## 🔍 Related Issues

- Tracking issue: #7084
- #9761 also fences the decode scan's stage releases (see the fix
section above).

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

`tests/experimental/test_sm120_dsa_indexer.py`: 328 passed on two RTX
PRO 6000 machines. One of them runs an RTX PRO 5500 vBIOS with 170 SMs.
New and extended cases:
- candidate source and consumer rows;
- queue, split and partition schedules, bitwise against the serial
launches, also on a 64-SM green context;
- the leftover-block split with whole waves and with a partial wave, for
plain and candidate rows, under CUDA graphs;
- leftover blocks straddling two requests, and a longer class's leftover
with no whole wave;
- scratch bounds for the candidate roles.

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #7084
- [x] The tracking issue names an owner, the reason for the experimental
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
tests/experimental/test_sm120_dsa_indexer.py
```

---

This PR was developed with AI assistance (Claude Code). Every change was
reviewed, tested on SM120 hardware and benchmarked by the author.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Ragged inputs now support candidate-block selection, including
selecting source candidates and restricting results to listed
candidates. Unlisted visible keys are ranked at negative infinity.
* Candidate outputs are supported for ragged inputs, including calls
with no keys, which return `-1` entries.
* **Improvements**
* Selection scheduling better handles varied workloads, including long
rows and mixed segments, by distributing work across available
processing resources.
* **Documentation**
* Clarified candidate-block behavior and limitations for paged and
ragged inputs.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: Zihua Wu <13583761+lucifer1004@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [dcdd235](https://github.com/flashinfer-ai/flashinfer/commit/dcdd235294133a2551629e1bc81443f629f08499)

- **作者**: Adrian
- **时间**: 2026-12-01T23:35:44Z
- **提交信息**: fix(ci): pin and authorize release runner workflows (#10255)

<!-- .github/pull_request_template.md -->

## 📌 Description

PR release builds can remain queued when their self-hosted jobs resolve
from a PR merge ref while the runner group admits only workflows on
`main`. Pin the Release and Nightly Release build calls to
`release-build.yml@main`, and extract the Docker build job into
`release-ci-docker-build.yml@main`.

Both reusable build workflows first call a shared hosted authorization
workflow. It requires an approved `run-ci`/`run-ci-focused` PR label
event or an allowed event on `main`, verifies the requested source
against the triggering event, and resolves release tags to immutable
commits. PR callers now listen for approval labels; unrelated labels
cannot cancel an approved build.

## 🔍 Related Issues

Related: #10244 (queued release and CI-image builds).

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

> Changed-file pre-commit hooks passed, including during commit
creation. The all-files hook run was not performed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: N/A; focused workflow and admission coverage is sufficient.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/infra/test_release_runner_admission.py
tests/cpu/infra/test_jit_cache_release.py
tests/cpu/infra/test_pr_test_workflows.py
tests/cpu/infra/test_cuda_tile_ci.py
tests/cpu/infra/test_aot_cache_seed_workflow.py`

Validation: 146 focused CPU tests passed, including 20 admission and
dependency cases. The admission tests execute the actual workflow
script. Tests cover approved fork PRs, rejected events/source
substitutions, allowed main events, immutable tag resolution, and
dependency wiring. `actionlint` passed with repository runner labels
configured and the existing unsupported `concurrency.queue` key ignored.

```bash
python -m pytest --confcutdir=tests/cpu/infra \
  tests/cpu/infra/test_release_runner_admission.py \
  tests/cpu/infra/test_jit_cache_release.py \
  tests/cpu/infra/test_pr_test_workflows.py \
  tests/cpu/infra/test_cuda_tile_ci.py \
  tests/cpu/infra/test_aot_cache_seed_workflow.py -q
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

Deployment requires the authorization and Docker reusable workflows,
plus the admission changes in `release-build.yml`, on `main` before
enabling the pinned callers and runner entries. This PR cannot resolve
the new `@main` interfaces before that bootstrap. Do not allowlist an
older, ungated build interface.

Required runner-group entries:

```text
flashinfer-ai/flashinfer/.github/workflows/release-build.yml@refs/heads/main
flashinfer-ai/flashinfer/.github/workflows/release-ci-docker-build.yml@refs/heads/main
```

The audit of all 23 existing workflows found four other direct runner
workflows: nightly GPU tests, AOT cache seed, MegaMoE batch-invariant
qualification, and SM107 qualification. Those still require their own
`@main` entries and dispatches from `main`; details are in
`docs/design_docs/ci_bot_and_targeted_testing.md`.

Developed with AI assistance; authorization changes received separate
standards and behavior reviews.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Chores**
* Release builds verify approved source revisions before checkout. Pull
requests with the appropriate approval label can build and test
candidate container images, but cannot publish them.
* Scheduled and manually triggered release builds are restricted to
`main`. Manually selected release tags are validated before use, and
publication remains limited to eligible non-pull-request runs.
* Nightly tests, cache seeding, and qualification runs now use shared
workflows.
* **Documentation**
* Added guidance on release workflow admission rules, workflow identity,
and runner configuration.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [b385cc9](https://github.com/flashinfer-ai/flashinfer/commit/b385cc9722e0f6ebac1cdaf682011d8bc2f43dd5)

- **作者**: helen ngo
- **时间**: 2026-12-01T23:32:04Z
- **提交信息**: feat: add experimental Nemotron MXFP8 local-expert megakernel (#9005)

## 📌 Description

Add an experimental SM103 Nemotron MXFP8 local-expert megakernel for
shortcut-overlapped inference. Explicit weight packing and a
fixed-capacity plan write FP32 route contributions into caller-owned
storage; callers retain communication and stream/workspace ownership.

The implementation preserves fused staging, FC1 + hardware-tanh clamped
squared-ReLU + MXFP8 quantization + FC2, the lookup scheduler, and
detached cleanup. The only core addition is a thin, explicitly opted-in
API; kernels and planning live under
`flashinfer/experimental/nemotron_mxfp8/`. No runtime hacks, automatic
routing, or AOT registration. Shared staging is reused unchanged from
the reorganized MegaMoE tree; main already contains the tail-branch
compilation fix.

Supported (hidden, intermediate) shapes: (768, 4096) and (1536, 7168),
with 128 local / 512 global experts and top-k 10. Both reuse the same
implementation. Performance configuration: 152 workers, group hint 1024.

**Measured end-to-end performance:** on GB300/B300, EP4, 768 requests ×
512 generated tokens, 2,048-token budget, 32 GB state, whole-model
decode graphs and shortcut overlap, a native / tuned clamped TRT-LLM /
native bracket measured **17,536.97 / 17,075.65 / 17,368.09 tok/s**:
**+2.70% / +1.71%** versus TRT-LLM. Each arm used two measured rounds,
fixed GDP tuning choices, controlled GC, and disjoint GPU-local CPU
bindings applied before imports and each round. These are integration
measurements, not a standalone kernel benchmark.

### Hardware-tanh quality diagnostics

Paired full-model diagnostics used BF16 execution of fixed dequantized
checkpoint weights and a separate Triton activation implementation,
comparing `libdevice.tanh` with `tanh.approx.f32`. Both used software /
hardware / software passes, with exact software repeats in the recorded
scores and predictions.

| Diagnostic | Software tanh | Hardware tanh |
| --- | --- | --- |
| PG-19 test perplexity, 131,072 scored tokens from 64 books | 12.14870
| 12.15157 |
| MMLU 5-shot, 100 questions across 57 subjects | 80/100 | 81/100 |

The PG-19 relative perplexity change was **+0.0236%**, with a 95%
book-bootstrap interval of **[-0.0409%, +0.0912%]**. Next-token argmax
changed at 3.59% of positions; this is not an error rate. MMLU changed
two answers: one wrong-to-correct and one wrong-to-another-wrong, with
no correct-to-wrong changes in this small sample. These diagnostics
found no statistically established aggregate perplexity regression in
the tested BF16 setting; they do not establish equivalence, production
MXFP8 quality, or downstream agent-task accuracy.

**Shipping behavior:** this PR already defaults to `hardware_tanh=True`
within its explicit experimental API. Preparing a separate plan with
`hardware_tanh=False` selects the software numerical attribution
control. Other FlashInfer backends' activation defaults are unaffected.

## 🔍 Related Issues

Tracking issue: #9004
Companion deployment guard:
https://github.com/NVIDIA/Megatron-LM/pull/9082

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

Applicable hooks were run on the changed files; full-repository checks
were not run.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).

Validation of the rebased tree (identical to squashed head `8f16acf`)
using `flashinfer/moe_ep/kernels/cutedsl_megamoe/pre_unification/` on
GB300: six CPU contract tests, both Nano and Super GPU
reference/poison/changed-route/graph tests, and the runnable example
passed. Scales vary across experts, rows and columns. Tests also cover
optional output allocation, supplied-buffer allocation avoidance, and
the largest admitted group hint with an empty first expert. Scoped
pre-commit checks and `git diff --check` passed. The full repository
test suite was not run.

Fixed synchronization between dispatch, FC1, and FC2, and corrected
input-view caching when tensor storage changes. Documented
stream-ordering requirements.

Nano and Super correctness tests, CUDA graph tests, the example, and
scoped pre-commit checks pass on GB300. Local-kernel latency changed by
less than 0.3% for Nano and increased by 0.5–0.6% for Super. Full-model
E2E was not rerun.

A separately packaged MCore E2E confirmation at 32 requests per EP rank
(128 global), 128 generated tokens, OpenMath prompts, TP1/EP4, MXFP8,
NVLS shortcut overlap and early CPU/NUMA binding measured:

| Model | Tuned clamped TRT-LLM output tokens/s/GPU | Local-expert
kernel | Throughput gain |
| --- | ---: | ---: | ---: |
| Nano | 3,586.62 | 3,956.30 | 10.31% |
| Super | 1,595.21 | 1,893.03 | 18.67% |

Each backend used five measured rounds after warmup; times include
prefill and decode but exclude loading and tracing. Each backend
reproduced its original sweep's output tokens on all four ranks. These
are integration measurements preceding the review fixes, not
measurements of this exact updated vendor tree or a downstream quality
comparison.

**Numerical qualification scope:** independent full-checkpoint
qualification of this CuTe MXFP8 operator remains outstanding. The BF16
diagnostics above do not close that gap, and own-eager/graph output
agreement does not establish cross-backend accuracy. The full repository
test suite has not been run. This PR is submitted for review as an
explicitly opted-in experimental API.

## 🔬 Experimental Track

- [x] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #9004
- [x] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [x] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [x] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [x] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`.
  - [x] **Test scope declared below.**

```experimental-tests
tests/experimental/nemotron_mxfp8/
```

## Reviewer Notes

The backend reuses the existing MegaMoE launcher machinery and inherits
unchanged geometry/copy helpers from the retained NVFP4 FC12 base.
MXFP8-specific kernel and epilogue behavior stays in the experimental
override. Private kernels are colocated with the plan; routing/assembly
helpers live in the launcher module.

Please review the caller-owned contribution-buffer contract and
experimental API admission first. The 11-file patch is mostly private
CuTe DSL kernels; it contains no deployment harness or research branch
ancestry.



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added experimental Nemotron MXFP8 local-expert execution for supported
GB300 GPUs, with APIs to prepare expert weights and run inference.
* Plans support configurable token capacity, expert offsets, worker
counts, routing, and optional output buffers.
* Added a standalone CUDA example demonstrating eager execution and CUDA
graph replay, with an exact comparison of replay and eager outputs.
* **Documentation**
* Added guidance on supported shapes, setup, routing, graph-capture
constraints, validation, and hardware-tanh options.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [b7beaf2](https://github.com/flashinfer-ai/flashinfer/commit/b7beaf2fa7a59ca6c0c4ec6807ed0e67c048d8b3)

- **作者**: Brian K. Ryu
- **时间**: 2026-12-01T23:26:51Z
- **提交信息**: fix(batch_invariant): key the first visible key of an attention unit on the mask mode (main is broken after #9750 + #10228) (#10257)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

Every batch-invariant attention kernel fails to build on main at
66ffc3686 with `AttributeError: 'StaticPlan' object has no attribute
'causal'`. #10228 zeroes the V rows before a unit's first visible key
and reads the plan's `causal` attribute to decide whether the unit has a
window. #9750, merged four minutes earlier, replaced that attribute with
`mask_mode`. The two merged without a textual conflict and were never
tested together.

`first_key` (`flashinfer/attention/batch_invariant/blocks/mma.py`) now
reads `st.mask_mode` and applies the window's start under the causal
mode alone:

* **Causal mode:** unchanged from #10228, `max(0, kv_len - q_len +
q_tok0 - window_left)` under a window, else `0`.
* **Non-causal mode:** `0`, as before (no window).
* **Key ranges and key sets (#9750):** `0`. A row of these modes may see
keys before its position's window (a key range is united with the causal
keys, and its hull can start before the window), so no V row inside the
unit's tiles is known to be unseen. Zeroing there would drop visible
values silently. The stale-value guarantee of #10228 therefore covers
the causal class, which is the case #10195 reported.

One file, +5 / -2. No spec, fingerprint or Lean change.

## 🔍 Related Issues

<!-- Link any related issues here -->
#10228, #9750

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

* **Bug Fixes**
* Corrected how sliding-window attention selects its lower key bound in
causal mode.
* Non-causal and data-defined key modes continue to use a zero lower
bound, preserving their existing behavior. This keeps key-range
selection consistent with the configured attention mask and avoids
applying the causal-mode boundary to other mask modes.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [2885fd6](https://github.com/flashinfer-ai/flashinfer/commit/2885fd6a69858425fb8c38751695fa111e8e832f)

- **作者**: Anerudhan Gopal
- **时间**: 2026-12-01T23:26:12Z
- **提交信息**: feat(mla): add cuDNN sparse backend with 128-row auto selection (#5464)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add `backend="cudnn"` to the shared implementation behind
`trtllm_batch_decode_with_kv_cache_mla` and
`trtllm_prefill_with_kv_cache_mla`. Eligible sparse calls with **at
least 128 total query rows** now select cuDNN under `backend="auto"`;
smaller calls retain the previous selection. For example, BF16 Q `[128,
1, 64, 576]`, latent V512 and top-k 2048 now uses cuDNN DSA; `[127, 1,
64, 576]` retains TRTLLM-GEN.

The initial support envelope is SM100/SM103, BF16 Q/KV, 64 local heads,
latent rank 512, QK dimension 512 or 576, contiguous aligned packed
storage, scalar softmax scale, and output scale 1. Explicit cuDNN
selection also permits fewer than 128 rows. Missing cuDNN/CuTe support,
unsupported shapes/features, and incompatible storage retain the
previous candidates under auto; explicit selection reports the
unsupported contract.

- View packed Q/KV and physical sparse token IDs without a KV gather.
Support fixed and compact queries, per-row valid lengths, arbitrary
selected widths, invalid/duplicate indices, empty selections, and
preallocated outputs/LSE.
- Cache warmed DSA operations and use caller-owned workspace for
statistics, including independent workspaces for concurrent streams.
Warm eagerly before CUDA Graph capture; replay consumes live
indices/lengths.
- Preserve existing auto LSE defaults: base 2 for fixed queries and
natural log for compact queries. Explicit base selection works on both
layouts.
- Correct the sparse trace's page-ID interpretation to physical token
IDs, add a BF16 trace example, document the backend, and add a
reproducible benchmark.

<!-- functional-verification-followup -->
### Functional verification and refreshed kernel performance (`25498c7`)

**Functional verification found and fixed a sequence-length bug. Model
numerical qualification remains open.** The cuDNN adapter now preserves
QK576 TRTLLM's causal selected-list bounds from `seq_lens`, including
fixed multi-query and compact layouts. Previously, valid indices past
the active prefix were attended: a reproducer returned 2.0 instead of
TRTLLM's expected 1.0. New tests compare analytical prefix averages and
TRTLLM, then change lengths during CUDA Graph replay. QK512 retains its
explicit per-query lengths.

- Production B200 regression selection: **185 passed, 1 skipped**. The
skip is an unavailable dense TRTLLM-GEN kernel in the trace test. Tests
also poison outputs with NaNs and replay graphs after Q, KV, indices and
lengths change. Changed-file pre-commit passed, including mypy and Ruff.
- An independent four-label stress comparison (TRTLLM, cuDNN, auto,
FlashMLA) reports **40/68 passes, 28 failures** against the original
fixed output tolerance (`atol=0.003, rtol=0.03`). cuDNN and FlashMLA
each pass 13/17; peaked amplitude-2 inputs exceed this tolerance. TRTLLM
also leaves zero-length output rows unwritten. All 36 nonempty-row
checks in a separate pre-fix BF16 rounding-budget diagnostic pass
(maximum budget fraction 0.619); this does not replace the failed
original gates.
- A pre-fix eager diagnostic sampled 16 rows × all 64 heads × all 512
output channels in each of **160 real GLM-5.3 attention calls**. cuDNN
and TRTLLM both passed the FP32 tolerance on every sampled call. No
sampled valid index lay past its active prefix, so those model calls did
not exercise the discovered generic API bug.

The length-fixed implementation completed 60 fixed-token-ID GLM-5.3
requests per framework, pinned to DP0: serial/mixed scoring and short
greedy retrieval, repeated twice, on six synthetic documents at
127/128/129/512/4096/8192 tokens. All returned prompt token IDs match
and scored log-probabilities are finite. These repeated small-corpus
checks are not a broad accuracy evaluation.

| Framework | Correct candidate rankings | Correct retrieval answers |
Declared log-probability gates passed | Worst mean / maximum difference
(nats) |
|---|---:|---:|---:|---:|
| vLLM | 24/24 | 12/12 | 8/24 | 0.09420 / 3.29027 |
| SGLang | 24/24 | 12/12 | 4/48 | 0.10818 / 5.84043 |

The gates were fixed in advance at mean absolute difference ≤0.02
nats/token and maximum ≤0.2 nats per scored request. vLLM uses its
24-request pinned serial baseline; SGLang has 48 scored pairs including
mixed batches. Baseline repeats themselves vary on long contexts. At
128/129 tokens, pinned eager runs are individually exactly repeatable,
but cuDNN-versus-TRTLLM drift persists (worst mean 0.09420, maximum
2.20717 nats). CUDA Graphs and worker routing therefore do not explain
all drift. Broader model-quality evaluation and accepted numerical
criteria are still required before an unconditional rollout.

Additional pinned eager 128/129-token control, TRTLLM versus FlashMLA:
0/8 numerical gates pass; worst mean/max difference 0.11182/1.83287
nats. This is not a FlashMLA serving performance comparison.

Additional pinned eager 128/129-token control, FlashMLA versus the
pre-fix cuDNN eager control: 0/8 numerical gates pass; worst mean/max
difference 0.10550/2.16984 nats. This is not a FlashMLA serving
performance comparison.

**Refreshed kernel timing at `25498c7`:** production B200/R580, PyTorch
2.13.0+cu132, Frontend 1.29 plus the same implicit-stream backport, CuTe
DSL 4.7.1. BF16 H64/QK576/V512, top-k 2048, 131072-row KV pool, cold L2,
autotuned TRTLLM, 30 CUDA Graph timing repeats, unlocked clocks. The
model server was stopped before timing. Sampled FP32-reference checks
passed. The compact layout includes per-query causal-length derivation.

| Layout | Query rows | TRTLLM-GEN µs | Auto µs | Latency change |
Speedup |
|---|---:|---:|---:|---:|---:|
| fixed | 1 | 12.85 | 12.85 | -0.0% | 1.00× |
| fixed | 127 | 69.16 | 69.07 | -0.1% | 1.00× |
| fixed | 128 | 69.99 | 50.54 | -27.8% | 1.38× |
| fixed | 1024 | 516.63 | 412.37 | -20.2% | 1.25× |
| fixed | 4096 | 2043.90 | 1669.33 | -18.3% | 1.22× |
| compact | 128 | 71.02 | 63.64 | -10.4% | 1.12× |
| compact | 4096 | 2047.51 | 1648.91 | -19.5% | 1.24× |

The historical performance tables below, including full-model serving
throughput/TPOT, measure the original implementation `c112213` before
the length fix. They are not fresh serving measurements of the current
head. B300 validation remains unavailable. The frontend release/capture
compatibility blocker described below also remains.
<!-- end-functional-verification-followup -->

### Historical performance at `c112213`

Measured on a **single SM100 development GPU**, reported as `NVIDIA
Graphics Device`, 148 SMs, 183359 MiB, driver 610.11. This is **not a
verified production B200 result, and no B300 result is claimed**. Clocks
were not locked (sampled SM 1830 MHz / memory 4000 MHz); the host is
shared. GPU correctness tests were paused during timing.

PyTorch `2.15.0.dev20260820+cu134`, CUDA 13.4, cuDNN Frontend 1.29.0,
CuTe DSL 4.8.0.dev0. Before is the unmodified parent
`8afea067e10238ea87c8784e4398f792d91e4665`; after is implementation
commit `c112213`. Both run the same public prefill API with
`backend="auto"`, BF16, H64, latent V512, page size 32, **top-k 2048**,
scale 1/16, PDL disabled, and preallocated output/workspace. TRTLLM-GEN
is autotuned using the existing tuner before timing.

Values are median GPU latency from 30 repeats after 5 warmups, using
`flashinfer.testing.bench_gpu_time` with CUDA events, CUDA Graphs, and
cold L2 via input rotation. All GPU work in the adapter is included;
Python dispatch, JIT compilation, indexer/projections, and end-to-end
serving are excluded. Inputs use synthetic physical token selections
over the stated KV pool; these are not independent full contexts per
batch element. Every case checks sampled query rows against FP32
attention.

**Fixed Q `[query_rows, 1, 64, D]` (batched decode layout):**

| QK dim | KV pool rows | Query rows | Before auto (µs) | After auto
(µs) | Latency change | Speedup |
|---:|---:|---:|---:|---:|---:|---:|
| 576 | 131,072 | 128 | 76.58 | 54.46 | -28.9% | 1.41× |
| 576 | 131,072 | 4,096 | 2791.71 | 2279.15 | -18.4% | 1.22× |
| 576 | 1,048,576 | 128 | 107.37 | 62.55 | -41.7% | 1.72× |
| 576 | 1,048,576 | 4,096 | 3344.47 | 2747.58 | -17.8% | 1.22× |
| 512 | 131,072 | 128 | 65.62 | 49.85 | -24.0% | 1.32× |
| 512 | 131,072 | 4,096 | 2485.02 | 2019.77 | -18.7% | 1.23× |
| 512 | 1,048,576 | 128 | 87.05 | 56.41 | -35.2% | 1.54× |
| 512 | 1,048,576 | 4,096 | 3006.80 | 2516.56 | -16.3% | 1.19× |

**Compact Q `[query_rows, 64, D]` (one prefill chunk):**

| QK dim | KV pool rows | Query rows | Before auto (µs) | After auto
(µs) | Latency change | Speedup |
|---:|---:|---:|---:|---:|---:|---:|
| 576 | 131,072 | 128 | 70.54 | 54.56 | -22.6% | 1.29× |
| 576 | 131,072 | 4,096 | 2817.26 | 2293.95 | -18.6% | 1.23× |
| 512 | 131,072 | 128 | 75.19 | 49.95 | -33.6% | 1.51× |
| 512 | 131,072 | 4,096 | 2510.83 | 2046.65 | -18.5% | 1.23× |

Below the threshold, the existing TRTLLM path is retained. For D576 with
a 131072-row pool, 1 row measured 12.99 → 12.99 µs and 127 rows measured
71.46 → 71.10 µs. Other subthreshold variations are timing/autotuning
variability, not a changed kernel. Separate top-k 128/640/2051 sweeps at
128 rows also favored cuDNN for both QK dimensions; top-k 2051 is padded
to 2052 for TRTLLM and cuDNN's additional padding is timed.

Reproduce on each checkout with this PR's benchmark script (copy the
script into the parent checkout for the before run):

```bash
python benchmarks/bench_cudnn_sparse_mla.py --backends auto \
  --rows 1 127 128 4096 --context 131072 1048576 --csv fixed.csv
python benchmarks/bench_cudnn_sparse_mla.py --backends auto \
  --rows 128 4096 --layout compact --csv compact.csv
python benchmarks/bench_cudnn_sparse_mla.py \
  --rows 128 --topk 128 640 2048 2051 --csv topk.csv
```


### Production B200 follow-up and serving integration

Additional measurements used exclusive Prenyx nodes reporting **NVIDIA
B200**, SM100, 183359 MiB per GPU, driver **580.167.08**. Both isolated
kernel timings and complete GLM-5.3 serving comparisons are reported
below. No B300 result is available.

**Merge blocker:** stock cuDNN Frontend 1.29 calls `cuStreamGetDevice`
during DSA execution. On this R580 driver that call fails with
`CUDA_ERROR_STREAM_CAPTURE_UNSUPPORTED` and invalidates CUDA Graph
capture, even after stream prewarming. The results below use a local
frontend patch that skips the redundant device query for an implicit
PyTorch stream resolved under Q's device guard. Explicit-stream
validation is retained. This dependency fix is not included in this
FlashInfer PR or a released frontend package. Default selection must not
ship without resolving this compatibility issue.

PyTorch 2.14.0+cu130, cuDNN Frontend 1.29.0 plus the above patch, CuTe
DSL 4.7.1; BF16, H64, QK576, latent V512, top-k 2048, page size 32,
synthetic selected tokens over a 131072-row KV pool. Same patched
FlashInfer checkout for forced TRTLLM-GEN and `auto`; this table is a
backend comparison rather than a parent-versus-PR comparison. Median of
30 CUDA Graph timing repeats with cold L2, autotuned TRTLLM, unlocked
clocks. Sampled FP32-reference checks passed (maximum absolute error
below 0.00027).

Upstream development already includes the equivalent implicit-stream fix
in
[NVIDIA/cudnn-frontend#1073](https://github.com/NVIDIA/cudnn-frontend/pull/1073),
commit `cea00492ade0a24229a81b2e1ec6ec764f907cac`. PyPI still served
1.29.0 when checked on September 22, 2026. This experiment uses the
minimal 1.29.0 backport and does not measure the additional CPU-overhead
optimizations in that upstream change.

| Query rows | TRTLLM-GEN (µs) | Auto (µs) | Latency change | Speedup |
|---:|---:|---:|---:|---:|
| 1 | 12.63 | 12.63 | 0.0% | 1.00× |
| 127 | 71.52 | 71.08 | -0.6% | 1.01× (timing variation; same backend) |
| 128 | 74.68 | 53.57 | -28.3% | 1.39× |
| 1024 | 523.12 | 420.55 | -19.6% | 1.24× |
| 4096 | 2083.03 | 1677.13 | -19.5% | 1.24× |

Source inspection and full-checkpoint setup exposed these framework
adoption requirements:

- **vLLM** (`bc162b3f9280c2dc05dfd5aa282d29551f8f6d33`): the FlashInfer
sparse adapter uses `auto`, but BF16/H64 framework selection prefers
FlashMLA. Select `--attention-backend FLASHINFER_MLA_SPARSE` explicitly.
- **SGLang** (`720617bb5bc73676473a3dd650dae8a8c8e9d48b`): its TRTLLM
adapter hardcodes `backend="trtllm-gen"` and supplies a backend-specific
counter. A framework change is needed to permit `auto` and omit that
counter for eligible cuDNN calls. The experiment uses a local opt-in
patch.
- GLM-5.3 TP8 has eight local attention heads, and the usual FP8 KV
cache also falls outside this adapter's contract. The experiment
therefore uses attention TP1/DP8, EP8 and BF16 KV on eight B200 GPUs.
Both baseline and patched variants must use these same settings. FP8
model weights remain unchanged.
- Query rows are per GPU and per invocation. Global concurrency 128
under DP8 is not a 128-row decode batch on every GPU.

#### Full-model GLM-5.3 serving A/B

The complete public `zai-org/GLM-5.3` checkpoint
(`aca966e4e02791568aa6a4ced368624b3d897f42`, 141 shards, 755.6 GB of
weights) was served on **eight B200 GPUs**. Before uses parent
`8afea067e10238ea87c8784e4398f792d91e4665`; after uses
`c11221317cdd74f7225f9215ece097827039061e`. Both use `auto`, identical
framework sources/settings, FP8 model weights, BF16 KV, the frontend
backport and, for SGLang, the same opt-in routing patch. Serving
dependencies are PyTorch 2.13.0+cu132, CuTe DSL 4.7.1 and Frontend
1.29.0 plus the minimal backport. Clocks were not locked.

Both frameworks completed model loading and CUDA Graph capture, and
diagnostics confirmed successful cuDNN execution on all eight GPUs. The
diagnostic runs once per cached operation configuration during
initialization; it does not measure the fraction of serving time spent
in attention.

Each framework uses the same physical node for its before/after
comparison, with two complete passes per variant. vLLM ran after-1,
before-1, before-2, after-2; SGLang ran before-1, after-1, after-2,
before-2. **All 2,752 timed requests completed with zero failures**
(1,376 per framework). Earlier SGLang measurements on another node are
excluded. The results primarily exercise eligible prefill: global
request concurrency under DP8 is not the per-GPU decode query-row count.

| Framework | Input / output | Concurrency | Runs B/A | TTFT p50 before
→ after (ms) | TTFT change | Output tokens/s before → after | Throughput
change | TPOT p50 change |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| vLLM | 8,192 / 128 | 1 | 2/2 | 938.2 → 929.9 | -0.9% | 40.9 → 40.9 |
0.0% | +0.4% |
| vLLM | 8,192 / 128 | 32 | 2/2 | 4574.6 → 4380.6 | -4.2% | 377.0 →
400.3 | +6.2% | -5.6% |
| vLLM | 32,768 / 128 | 8 | 2/2 | 7454.7 → 7281.4 | -2.3% | 101.7 →
103.7 | +2.0% | -0.5% |
| vLLM | 2,048 / 256 | 128 | 2/2 | 2940.3 → 2946.1 | +0.2% | 2427.0 →
2387.2 | -1.6% | +0.8% |
| SGLang | 8,192 / 128 | 1 | 2/2 | 2315.4 → 2283.6 | -1.4% | 29.2 → 29.4
| +0.6% | +0.1% |
| SGLang | 8,192 / 128 | 32 | 2/2 | 5607.6 → 5507.5 | -1.8% | 351.4 →
357.2 | +1.6% | -1.3% |
| SGLang | 32,768 / 128 | 8 | 2/2 | 9313.1 → 9119.5 | -2.1% | 88.9 →
90.4 | +1.6% | +0.4% |
| SGLang | 2,048 / 256 | 128 | 2/2 | 4551.8 → 4686.3 | +3.0% | 2060.5 →
2045.6 | -0.7% | +0.5% |

Negative latency changes and positive throughput changes are
improvements. Values are medians of **run-level** metrics, not pooled
request percentiles. The workloads use synthetic fixed-length prompts,
real full-model weights, greedy decoding, seed 53, ignore-EOS, unlimited
offered request rate, four warmups per workload, and the same vLLM
OpenAI-completions client for both frameworks. Input/output lengths,
successful request counts and zero failures are validated from
per-request result files.

The clearest measured gain is vLLM at 8192/128/C32: throughput increased
**6.2%**, with both patched runs (403.3 and 397.2 output tokens/s) above
both baseline runs (378.0 and 376.0). SGLang improved **1.6%** on each
of the longer batched workloads. Single-request throughput was flat in
vLLM and +0.6% in SGLang. The 2048/256/C128 workload regressed **1.6% in
vLLM and 0.7% in SGLang**. The 128-row rule is therefore a useful
initial heuristic, not a guarantee of higher model throughput. Small
changes and TTFT differences must be read alongside the individual-run
variation below.

Two runs per variant do not provide a confidence interval. vLLM reports
MoE autotuner fallbacks for some DP-aggregated shapes in both variants;
these are matched experimental deployments, not fully tuned production
configurations. The frameworks have different resolved prefill chunk
sizes, so their absolute numbers should not be treated as a ranking.
Kernel FP32-reference checks passed, but these serving timings are not
an accuracy evaluation; full-model outputs also vary between repeated
baseline runs.

<details>
<summary>Serving settings and reproduction</summary>

Common settings: eight exclusive B200 GPUs; BF16 activations/KV; FP8
model weights; 64 local attention heads; EP8; prefix caching and
speculation disabled; context limit 34816; memory fraction 0.85; OMP/MKL
threads 1. Select the before/after FlashInfer source with `PYTHONPATH`
and verify `flashinfer.__file__` before each launch.

vLLM flags:

```bash
--dtype bfloat16 --kv-cache-dtype bfloat16 \
--tensor-parallel-size 1 --data-parallel-size 8 \
--enable-expert-parallel --all2all-backend allgather_reducescatter \
--attention-backend FLASHINFER_MLA_SPARSE \
--max-model-len 34816 --max-num-batched-tokens 4096 \
--max-num-seqs 128 --gpu-memory-utilization 0.85 --api-server-count 1 \
--compilation-config '{"cudagraph_capture_sizes":[1,2,4,8,16,32,64,128],"max_cudagraph_capture_size":128}' \
--no-enable-prefix-caching
```

SGLang flags (plus the local routing patch):

```bash
--dtype bfloat16 --kv-cache-dtype bfloat16 \
--tp-size 8 --dp-size 8 --ep-size 8 --enable-dp-attention \
--dsa-prefill-backend trtllm --dsa-decode-backend trtllm \
--context-length 34816 --chunked-prefill-size 4096 \
--max-running-requests 1024 --mem-fraction-static 0.85 \
--disable-custom-all-reduce --disable-radix-cache
```

SGLang resolves the requested prefill chunk to **512 per rank**. Both
SGLang variants use `SGLANG_MOE_COPY_WEIGHT_VIEWS_BEFORE_H2D=1` and
`SGLANG_JIT_DEEPGEMM_FAST_WARMUP=1`. The opt-in patch changes
`_forward_trtllm` to use `backend="auto"`; for Q rows ≥128, H64 and BF16
Q/KV it passes `multi_ctas_kv_counter_buffer=None`. FlashInfer still
checks all other eligibility conditions and falls back when necessary.

For each input/output/concurrency combination in the table, run:

```bash
vllm bench serve --backend vllm --base-url http://127.0.0.1:8000 \
  --model glm53 --tokenizer "$checkpoint" --dataset-name random \
  --random-input-len "$input_len" --random-output-len "$output_len" \
  --random-range-ratio 0 --num-prompts "$requests" \
  --max-concurrency "$concurrency" --request-rate inf --ignore-eos \
  --seed 53 --temperature 0 --num-warmups 4 \
  --save-result --save-detailed --metric-percentiles 50,95,99
```

Request counts per pass are 8 (8192/128/C1), 64 (8192/128/C32), 16
(32768/128/C8) and 256 (2048/256/C128).

</details>


<details>
<summary>Individual serving runs</summary>

| Framework | Run | TTFT p50 ms | Output tokens/s | TPOT p50 ms |
Successful requests |
|---|---|---:|---:|---:|---:|
| vLLM | before-r1-i8192-o128-c1.json | 949.61 | 40.72 | 17.18 | 8 |
| vLLM | before-r2-i8192-o128-c1.json | 926.70 | 41.09 | 17.19 | 8 |
| vLLM | after-r1-i8192-o128-c1.json | 930.24 | 40.92 | 17.23 | 8 |
| vLLM | after-r2-i8192-o128-c1.json | 929.56 | 40.85 | 17.29 | 8 |
| vLLM | before-r1-i8192-o128-c32.json | 4284.33 | 377.97 | 48.69 | 64 |
| vLLM | before-r2-i8192-o128-c32.json | 4864.93 | 375.96 | 48.60 | 64 |
| vLLM | after-r1-i8192-o128-c32.json | 4661.92 | 403.30 | 44.09 | 64 |
| vLLM | after-r2-i8192-o128-c32.json | 4099.22 | 397.21 | 47.80 | 64 |
| vLLM | before-r1-i32768-o128-c8.json | 7423.85 | 100.85 | 21.55 | 16 |
| vLLM | before-r2-i32768-o128-c8.json | 7485.53 | 102.54 | 18.52 | 16 |
| vLLM | after-r1-i32768-o128-c8.json | 7331.00 | 104.56 | 18.54 | 16 |
| vLLM | after-r2-i32768-o128-c8.json | 7231.85 | 102.86 | 21.34 | 16 |
| vLLM | before-r1-i2048-o256-c128.json | 2945.05 | 2415.33 | 40.93 |
256 |
| vLLM | before-r2-i2048-o256-c128.json | 2935.60 | 2438.70 | 40.77 |
256 |
| vLLM | after-r1-i2048-o256-c128.json | 2956.07 | 2353.93 | 41.06 | 256
|
| vLLM | after-r2-i2048-o256-c128.json | 2936.21 | 2420.46 | 41.31 | 256
|
| SGLang | before-r1-i8192-o128-c1.json | 2315.00 | 29.27 | 16.24 | 8 |
| SGLang | before-r2-i8192-o128-c1.json | 2315.72 | 29.20 | 16.23 | 8 |
| SGLang | after-r1-i8192-o128-c1.json | 2286.23 | 29.33 | 16.36 | 8 |
| SGLang | after-r2-i8192-o128-c1.json | 2281.06 | 29.50 | 16.15 | 8 |
| SGLang | before-r1-i8192-o128-c32.json | 5646.38 | 349.80 | 48.41 | 64
|
| SGLang | before-r2-i8192-o128-c32.json | 5568.75 | 353.10 | 47.21 | 64
|
| SGLang | after-r1-i8192-o128-c32.json | 5522.20 | 355.20 | 47.97 | 64
|
| SGLang | after-r2-i8192-o128-c32.json | 5492.87 | 359.22 | 46.40 | 64
|
| SGLang | before-r1-i32768-o128-c8.json | 9310.12 | 88.83 | 17.21 | 16
|
| SGLang | before-r2-i32768-o128-c8.json | 9316.08 | 89.01 | 17.06 | 16
|
| SGLang | after-r1-i32768-o128-c8.json | 9117.78 | 90.33 | 17.33 | 16 |
| SGLang | after-r2-i32768-o128-c8.json | 9121.27 | 90.39 | 17.09 | 16 |
| SGLang | before-r1-i2048-o256-c128.json | 4600.85 | 2057.82 | 44.62 |
256 |
| SGLang | before-r2-i2048-o256-c128.json | 4502.73 | 2063.17 | 44.37 |
256 |
| SGLang | after-r1-i2048-o256-c128.json | 4691.47 | 2045.32 | 44.61 |
256 |
| SGLang | after-r2-i2048-o256-c128.json | 4681.20 | 2045.89 | 44.80 |
256 |

</details>

## 🔍 Related Issues

No linked issue.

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


Initial validation at `c112213` in an editable source build on the SM100
device above (current B200 validation is reported earlier):

- MLA/regression selection below: **179 passed, 1 skipped**. The new
tests cover both public entry points, both QK dimensions, 127/128-row
dispatch, compact/fixed layouts, non-multiple-of-64 top-k,
invalid/duplicate/empty selections, all LSE bases, FP8 and H8/H16/H32
fallback, output reuse, graph replay with changed metadata, and
concurrent streams.
- Trace schema/template consistency: **843 passed, 1 skipped**. The new
example was executed and its JSON regenerated separately.
- `pre-commit run --all-files`: passed (including mypy and Ruff).
- A full `tests/trace/` run was started, then stopped during unrelated
JIT compilation after the focused checks completed; no full-suite pass
is claimed. Full repository GPU/architecture coverage and B300
validation remain pending; the B200 follow-up above has an unresolved
frontend dependency.

```bash
pytest -q --maxfail=3 \
  tests/attention/test_cudnn_sparse_mla.py \
  tests/attention/test_trtllm_mla_prefill_api.py \
  tests/attention/test_mla_lse_base.py \
  tests/trace/test_trtllm_batch_decode_mla_reference_correctness.py \
  tests/attention/test_trtllm_gen_mla.py::test_trtllm_batch_decode_mla_sparse_cum_seq_lens_q \
  tests/attention/test_trtllm_gen_mla.py::test_trtllm_mla_prefill_matches_decode_multi_token_bf16
pytest -q tests/trace/test_fi_trace.py tests/trace/test_fi_trace_template_consistency.py
pre-commit run --all-files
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

The 128-row default is a deterministic dispatch heuristic, rather than a
new cross-backend autotuner candidate; callers can override it with
`backend="trtllm-gen"`. It counts total query rows, so both large decode
batches and prefill chunks qualify. SM103 support follows the upstream
DSA kernel's capability contract. Automatic selection on R580 needs a
Frontend build containing the implicit-stream fix in
NVIDIA/cudnn-frontend#1073; B300 performance qualification remains
pending.

This change exposes the sparse attention core. FP8/quantized KV,
tensor-parallel local head counts below 64, sinks, DCP, explicit PDL,
output scaling, and alternate KV layouts need additional backend work.
The CSR-oriented `BatchMLAPagedAttentionWrapper` and framework serving
integrations are outside this initial adapter. Selected token lists must
already encode causal/request boundaries. The GLM-5.3 serving figures
above are measured separately from the kernel timings and require the
stated framework configuration, SGLang routing patch and frontend
dependency fix.



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added cuDNN support for token-sparse MLA attention on compatible GPUs.
Automatic selection uses cuDNN for eligible workloads and falls back to
existing options when unsupported.
* Sparse selection uses physical token indices and supports optional
per-query limits on selected tokens.
* Added a sparse MLA trace example for compatible hardware, including
traces with explicit token limits.
* **Documentation**
* Added guidance on cuDNN compatibility, backend selection, usage
constraints, and CUDA Graph requirements.
* **Benchmarks**
* Added a benchmark comparing cuDNN, TRTLLM-GEN, and automatic backend
selection.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [09978c6](https://github.com/flashinfer-ai/flashinfer/commit/09978c6bc83230265d14d7ae1655a0d3d05774df)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-01T23:09:08Z
- **提交信息**: feat(mla): batch-invariant sparse MLA on SM100 / SM103 / SM107 (batch_invariant=True) (#9666)

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR adds sparse MLA to the batch-invariant mode (#8361): a last
parameter `batch_invariant: bool = False` on
`trtllm_batch_decode_with_kv_cache_mla` and
`trtllm_prefill_with_kv_cache_mla`, backed by the classes
`mla.sparse.e4m3.d576`, `mla.sparse.e4m3.d512`, `mla.sparse.bf16.d576`
and `mla.sparse.bf16.d512` in `flashinfer/batch_invariant/mla/`, on
SM100 / SM103 / SM107. The 576-wide classes are the GLM-5.3 row (512
latent + 64 RoPE), the 512-wide ones the GLM-5.3-Flash row. The classes
run their own frozen copy of the `prims_ts` two-CTA sparse MLA decode
kernel on one fixed schedule; `flashinfer/attention/prims_ts/` is not
touched.

**Training forward.** No follow-up like #9676 / #9677 is needed for a
trainer's forward pass. Sparse MLA keeps no state between calls, so the
trainer-shaped call is the prefill-sized call this PR already covers
(one row per token with that token's own key list), and it returns the
two tensors a backward reuses: `out` and the natural-log `lse`. The
attention weights are not exported; a backward recomputes them from `q`,
the selected keys and `lse`. cuDNN's sparse attention makes the same
choice (cudnn-frontend v1.33.0, DeepSeek Sparse Attention): its backward
takes only `out` and `lse` from the forward, and a separate
score-recompute kernel rebuilds the attention distribution when a loss
needs it. This PR adds no backward.

### Performance
**Ratio to what runs today (today's time / the class's, geomean of the
column's cells; above 1 the class is faster)**

| part | FP8 kernel, batch 1 and 8 | FP8 kernel, batch 64 and 256 | FP8
wall (function), batch 1 and 8 | FP8 wall (function), batch 64 and 256 |
BF16 kernel, batch 1 and 8 | BF16 kernel, batch 64 and 256 | BF16 wall
(function), batch 1 and 8 | BF16 wall (function), batch 64 and 256 |
prefill-sized, FP8 | prefill-sized, BF16 | cells >= 1.00 (FP8 kernel /
FP8 wall / BF16 kernel / BF16 wall) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Vera Rubin NVL72 (SM107) | 1.45 | 1.57 | 1.07 | 1.23 | 0.79 | 1.36 |
0.88 | 1.18 | 0.96 | 0.79 | 16/16 / 16/16 / 8/16 / 7/16 |
| Vera Rubin NVL4 (SM107) | 1.46 | 1.54 | 1.06 | 1.22 | 0.82 | 1.38 |
0.88 | 1.19 | 0.93 | 0.79 | 16/16 / 16/16 / 8/16 / 7/16 |
| GB300 (SM103) | 2.82 | 2.19 | 1.56 | 1.44 | 1.58 | 1.67 | 1.30 | 1.30
| 0.97 | 0.84 | 16/16 / 16/16 / 16/16 / 16/16 |
| GB200 (SM100) | 1.82 | 1.83 | 1.35 | 1.36 | 1.24 | 1.59 | 1.12 | 1.30
| 0.96 | 0.86 | 16/16 / 16/16 / 16/16 / 16/16 |
| B300 (SM103) | 1.93 | 1.75 | 1.24 | 1.25 | 1.12 | 1.44 | 1.02 | 1.17 |
1.01 | 0.87 | 16/16 / 16/16 / 15/16 / 8/16 |
| B200 (SM100) | 1.34 | 1.47 | 1.08 | 1.18 | 0.83 | 1.34 | 0.88 | 1.13 |
0.95 | 0.86 | 16/16 / 15/16 / 6/16 / 4/16 |

Decode columns are against default trtllm-gen, the backend `auto`
selects today; "wall (function)" is one eager call of the stable
function with the flag. The prefill-sized columns are against the
default `prims_ts` schedule at 256, 1,024 and 4,096 token rows. Cells
are 64 heads with 576 RoPE, 8 heads with 576 RoPE and 16 heads with 512
NoPE (the last also with 2,051 live keys), context 32,768 tokens, 2,048
selected keys. CUPTI GPU time with a cold L2; the protocol and every
cell are under "Performance details" below.

Regimes, Vera Rubin NVL72: (1) With an FP8 cache the kernel is faster
than default trtllm-gen in every cell: 1.29 to 1.54 at batch 1 and 8,
1.40 to 1.76 at batch 64 and 256. Against trtllm-gen padded to 128 rows,
the only batch-independent setting trtllm-gen has (and one that cannot
state a short RoPE row), it is 1.99 to 2.57. (2) In eager wall time with
an FP8 cache the stable function is 1.00 to 1.14 at batch 1 and 8 and
1.13 to 1.26 from batch 64; the plan object is 1.14 to 1.34 and 1.21 to
1.45. FP8 meets "no slower than today" in every wall-time cell of the
stable function on this part; across the six parts 95 of 96 cells do,
the exception being 0.97 on the B200 at 64 heads and batch 1. At batch 1
and 8 the call returns after 11 to 14 us (plan) or 18 to 21 us
(function), against 25 to 29 us for default trtllm-gen and 35 to 53 us
for the default `prims_ts` wrapper. (3) With a BF16 cache the kernel is
slower than default trtllm-gen at batch 1 and 8 (0.68 to 0.90) and
faster from batch 64 (1.14 to 1.98): a row's 16 key tiles run in
sequence on one pair of CTAs, where trtllm-gen spreads the list over
several; no loader setting changes that, and keeping the bits rules out
splitting the list. In wall time the function is 0.81 to 0.92 at batch 1
and 8 and the plan 0.92 to 1.06. BF16 does not meet "no slower than
today" at batch 1 and 8. (4) A GLM-5.3-Flash tail row (2,051 live keys)
costs +0.2 to +0.6 us at batch 1 to 64 and +4.4 us at batch 256 over the
2,048-key row (FP8). (5) Prefill-sized calls (one row per token, the
first 2,048 positions as short rows) against the default `prims_ts`
schedule: 0.88 to 1.09 with FP8 and 0.69 to 1.03 with BF16.

**Why.** RL rollouts need the sampler's decode output of a token to
match the trainer's prefill output of the same token bit for bit. Sparse
MLA on SM100 / SM103 / SM107 is deterministic today but not batch
invariant: both backends pick a schedule from the row count of the call,
and schedules that cut a row's selected-key list into a different number
of KV splits round differently. A token's output bits therefore change
with the batch size and differ between a prefill call and a decode step.

**What the flag guarantees.** With `batch_invariant=True` a query row's
output and LSE bits depend only on that row's query, its selected-key
list, the cache rows at those indices and the scales:

| | Property | Meaning |
|---|---|---|
| R1 | Run-to-run determinism | same inputs: same bits, across
processes, a rebuilt plan and CUDA-graph replay |
| R2 | Batch invariance | a row's bits do not depend on the batch size,
its neighbours, its position or zero-length padding rows |
| R4 | Cross-path agreement | **prefill == chunked prefill == decode ==
multi-token (MTP verify) rows** for the same token and the same list |

R3 is not claimed: the class has one configuration. `fingerprint`
digests the kernel copy, the loader settings, the static state of the
kernel object, the compiler options and the installed
`nvidia-cutlass-dsl` version (not the CUDA toolkit under it; a digest
failure prints the toolchains the table was recorded with next to the
running ones). The output bits are also the same on SM100, SM103 and
SM107, so one digest table serves the three.

**How.** The `prims_ts` sparse MLA decode kernel is exact under any one
fixed schedule; what varies today is the schedule. The classes fix it:
two CTAs per query row, the selected-key list never split, 128-key tiles
in list order. Prefill is the same kernel with one row per token and
that token's own list, the first positions of a prompt as short rows,
which is what makes prefill, chunked prefill, decode and multi-token
rows the same bits.

The classes own their kernel. `flashinfer/batch_invariant/mla/kernel/`
is a frozen copy of the part of the `prims_ts` two-CTA sparse MLA decode
kernel that the pinned build runs or names (34 files, about 15,000
lines, taken at `25bc267eb`), and `mla/engine.py` builds, compiles and
launches it. Nothing on the flagged path imports
`flashinfer.attention.prims_ts`, so later changes to that kernel or to
its schedule policy cannot change or break the batch-invariant mode. The
copy is mechanical: line traces of plans for every head count from 1 to
128, both dtypes and both layouts, mark the functions the pinned build
executes; a function, class, method or constant is kept whole when it is
executed or named by kept code, and left out otherwise. Function bodies
are the origin's, so branches and whole modules the classes never enter
(the quantized cache loaders, output quantization, the split reducers)
remain as source: about 40 % of the copied functions are named by kept
code and never run. An independent check compared the copy with the base
commit at the syntax-tree level: 348 function and method definitions
identical, 0 code differences. One deliberate difference was added after
that check: the kernel entry wraps the per-row live counts in
`LiveCounts` (`mla_decode/helpers/live_counts.py`, a new module, and one
line in `throughput_2cta/kernel.py`), which reads `min(count, list
width)` wherever the kernel loads a row's count. Without it, a live
count above the width on an unvalidated list made a row continue into
the next row's list. It changes no output bit for valid inputs (the 78
digests reproduce on six part types) and no kernel time outside
run-to-run noise (B200). `spec.KERNEL_DIGEST` pins a hash of the copy; a
device-free test fails on any edit until the digest is updated, and the
78 recorded output digests have to reproduce.

The package: constants, the pinned digest of the kernel copy and the
fingerprint (`spec.py`), plan and launch (`engine.py`), the delegate of
the stable function and its refusals (`api.py`), recorded cases with 78
output digests, 18 of them on full-significand inputs whose score fold
rounds in fp32 (`cases.py`), Lean cases (`lean_cases.py`), and a README
row and "Sparse MLA" section that writes the row term out in order.

### API

```python
out = flashinfer.decode.trtllm_batch_decode_with_kv_cache_mla(
    query=q, kv_cache=kv, workspace_buffer=ws, qk_nope_head_dim=192, kv_lora_rank=512, qk_rope_head_dim=64,
    block_tables=selected, seq_lens=seq_lens, max_seq_len=max_seq_len,
    sparse_mla_top_k=2048, sparse_mla_top_k_lens=live, bmm1_scale=1 / 16, bmm2_scale=1.0,
    backend="auto", batch_invariant=True)

plan = flashinfer.batch_invariant.mla.plan(device, 64, q_dtype=q.dtype, qk_rope_head_dim=64, softmax_scale=1 / 16)
plan.run(query, kv_cache, indices, lengths, out=out)
```

* `batch_invariant=True` requires `sparse_mla_top_k > 0` and
`backend="auto"` (the class replaces the backends);
`trtllm_prefill_with_kv_cache_mla` shares the implementation and keeps
the same signature. Without the flag nothing changes for anyone: the
parameter is last and the default path is untouched.
* Every query token is one row. `block_tables` holds each token's
selected storage rows, live entries before any `-1`;
`sparse_mla_top_k_lens` gives the live count per row in both layouts and
defaults to the full width. The list is an ordered input: prefill and
decode must hand over the same list. A `-1` tail declared live gives the
bits of the shorter live count; a live entry after a `-1` (a hole) is
refused under validation (`plan.run(validate=True)`, or
`FLASHINFER_VALIDATE_INPUTS=1` on the function). Without validation the
list is the caller's contract (`0 <= live count <= width`, live indices
inside the cache), because checking it needs a host read; a call that
breaks it reads nothing outside its arguments and changes no other row:
a count above the width reads as the width, a negative count as an empty
list, an index at or past the cache's rows as an all-zero key, a
negative index as an empty slot. `batch_invariant` must be a `bool`.
`fi_trace` does not trace a flagged call.
* `flashinfer.batch_invariant.mla.plan(...)` returns the same class as a
plan object for callers that plan once: `plan.run(...)` checks the
layout of every argument, `plan.launch(...)` checks nothing. One
compiled plan serves every row count and every list width.
`softmax_scale` is required on the plan (1/16 for both GLM models); on
the function `bmm1_scale` and `bmm2_scale` keep their defaults of 1.0
and only `None` is refused. `plan` and `plan.run` carry
`@flashinfer_api`; `docs/api/attention.rst` describes both entries.
* Supported: contiguous, 16-byte-aligned FP8 e4m3 or BF16 query and KV
cache rows, 576-wide (512 latent + 64 RoPE) or 512-wide,
`kv_lora_rank=512`, one KV head; 1 to 128 query heads; any list width
(2,048 to 2,052 are tested); a live count per row, zero allowed; fixed
`[batch, q_len, heads, dim]` and packed `[total_q, heads, dim]` queries;
natural-log LSE; SM100 / SM103 / SM107.
* Never falls back: attention sinks, skip-softmax, `use_fp16_softmax`,
DCP arguments (`enable_dcp`, `cp_world`, `cp_rank`,
`causal_seqlens_kv_global`), base-2 LSE, a trtllm-gen counter buffer,
`uses_shared_paged_kv_idx=False`, a `cute_dsl_impl` or `kv_scale_format`
other than `"auto"`, dense MLA (`sparse_mla_top_k=0`), other backends
and other architectures raise
`flashinfer.batch_invariant.BatchInvariantUnsupportedError`. NVFP4 and
separately scaled FP8 cache rows are not in the classes.
* Also refused before launch: `out` or `lse` sharing memory with the
query, the cache, the list, the lengths, a tensor scale or each other
(on the device such a call returned wrong rows or faulted); more than
65,535 rows in one call of a BF16 class (it launches one grid slot per
row; split the call, the rows do not depend on the split; the FP8
classes ran 2,200,000 rows); list validation during CUDA graph capture
(`RuntimeError`, it reads the list on the host).
* `seq_lens`, `max_seq_len`, `workspace_buffer`, `qk_nope_head_dim`,
`is_var_seq`, `enable_pdl` and `max_q_len` are not read (documented): a
row sees its list and nothing else.
* Plans are kept for the life of the process because a captured CUDA
graph launches them and reads their buffers;
`flashinfer.batch_invariant.mla.clear_plans()` forgets them so that the
next call builds them again, and keeps the forgotten ones loaded, so a
graph captured earlier keeps replaying. The per-row-count buffers are
views of a few allocations that grow geometrically, and each is complete
before it is cached, so a second stream or thread can use a row count as
soon as another has created it. A row count first used inside a CUDA
graph capture is refused (one eager call at that row count first).

### Lean

`MlaSparse.lean` models the kernel as an opaque row term and states that
a call is its rows' terms, a chunked call is the uncut call, decode
returns the prefill-sized call's row and multi-token rows are the flat
call's rows; `MlaSparseCases.lean` is generated and pinned by a
byte-compare test. With Lean 4.15.0, `lake build` of both modules, the
conformance executable (17 lines equal to the Python cases) and `lake
exe axioms` (0 `sorry`, 0 violations over the whole library) pass. That
the kernel on its fixed schedule is the row term is the hardware-side
hypothesis, discharged bit for bit by the tests below.

### Performance details

Single GPU, context 32,768 tokens, 2,048 selected keys, softmax scale
1/16. Kernel time is CUPTI with a cold L2 (median of 30); wall time is
one eager Python call plus `synchronize` (median of 300),
`validate=False`, output preallocated. Cells are batch 1 / 8 / 64 / 256,
in microseconds. "Plan" is
`flashinfer.batch_invariant.mla.plan(...).run(...)`; "function" is
`trtllm_batch_decode_with_kv_cache_mla(..., batch_invariant=True)`; both
run the same kernel. `ratio` = today's time / the class's; above 1 means
the class is faster. In the first table of each part today is default
trtllm-gen; in the second (prefill-sized calls) it is the default
`prims_ts` schedule.

**Vera Rubin NVL72 (SM107)**

| Shape | Cache | Class, kernel | Default trtllm-gen, kernel |
trtllm-gen padded to 128 rows, kernel | ratio, kernel | Plan, wall |
Function, wall | Default trtllm-gen, wall | ratio, plan wall | ratio,
function wall |
|---|---|---|---|---|---|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 17.3 / 17.4 / 19.4 / 49.4 | 22.3 / 24.8 /
33.9 / 70.9 | 39.1 / 40.4 / 40.2 / same | **1.29 / 1.43 / 1.75 / 1.44**
| 36.6 / 36.2 / 40.5 / 70.4 | 41.6 / 42.8 / 45.2 / 76.7 | 41.8 / 44.7 /
55.8 / 94.4 | **1.14 / 1.23 / 1.38 / 1.34** | **1.00 / 1.04 / 1.23 /
1.23** |
| 64 heads, 576 RoPE | BF16 | 35.6 / 34.1 / 37.8 / 103.1 | 24.5 / 25.4 /
46.5 / 125.4 | 57.2 / 59.4 / 64.1 / same | **0.69 / 0.74 / 1.23 / 1.22**
| 46.5 / 46.7 / 58.5 / 123.9 | 52.3 / 53.1 / 65.1 / 130.9 | 42.6 / 46.7
/ 68.8 / 147.7 | **0.92 / 1.00 / 1.18 / 1.19** | **0.81 / 0.88 / 1.06 /
1.13** |
| 8 heads, 576 RoPE | FP8 | 16.3 / 16.6 / 18.5 / 47.1 | 22.1 / 24.4 /
28.0 / 70.6 | 32.4 / 33.9 / 44.2 / same | **1.36 / 1.47 / 1.51 / 1.50**
| 35.5 / 35.9 / 41.3 / 67.7 | 41.4 / 42.1 / 44.1 / 74.4 | 42.6 / 44.5 /
49.8 / 93.5 | **1.20 / 1.24 / 1.21 / 1.38** | **1.03 / 1.06 / 1.13 /
1.26** |
| 8 heads, 576 RoPE | BF16 | 33.9 / 33.4 / 36.8 / 100.6 | 23.1 / 27.9 /
41.8 / 118.5 | 52.9 / 55.6 / 62.0 / same | **0.68 / 0.84 / 1.14 / 1.18**
| 44.7 / 45.9 / 57.2 / 121.3 | 50.9 / 52.6 / 63.8 / 125.5 | 43.0 / 46.2
/ 61.7 / 138.5 | **0.96 / 1.01 / 1.08 / 1.14** | **0.84 / 0.88 / 0.97 /
1.10** |
| 16 heads, 512 NoPE | FP8 | 15.7 / 16.0 / 17.6 / 42.8 | 24.1 / 24.1 /
31.0 / 65.1 | 40.1 / 41.1 / 37.5 / same | **1.54 / 1.51 / 1.76 / 1.52**
| 33.9 / 34.1 / 40.8 / 63.1 | 39.7 / 40.5 / 42.5 / 69.3 | 45.4 / 45.0 /
53.1 / 85.8 | **1.34 / 1.32 / 1.30 / 1.36** | **1.14 / 1.11 / 1.25 /
1.24** |
| 16 heads, 512 NoPE, 2051 live keys | FP8 | 15.9 / 16.6 / 18.1 / 47.2 |
24.2 / 24.7 / 30.8 / 66.3 | 40.8 / 42.0 / 39.0 / same | **1.52 / 1.49 /
1.70 / 1.40** | 33.6 / 34.8 / 36.5 / 66.6 | 40.4 / 41.4 / 42.4 / 72.5 |
45.0 / 45.5 / 53.0 / 89.1 | **1.34 / 1.31 / 1.45 / 1.34** | **1.11 /
1.10 / 1.25 / 1.23** |
| 16 heads, 512 NoPE | BF16 | 32.7 / 31.6 / 33.5 / 92.5 | 27.6 / 26.8 /
66.2 / 115.3 | 55.6 / 59.2 / 59.3 / same | **0.84 / 0.85 / 1.98 / 1.25**
| 43.0 / 44.0 / 52.9 / 111.8 | 49.2 / 50.6 / 59.7 / 119.9 | 45.5 / 46.1
/ 87.7 / 138.4 | **1.06 / 1.05 / 1.66 / 1.24** | **0.92 / 0.91 / 1.47 /
1.15** |
| 16 heads, 512 NoPE, 2051 live keys | BF16 | 33.7 / 33.0 / 35.5 / 96.8
| 28.1 / 29.6 / 66.7 / 120.8 | 57.6 / 62.0 / 59.4 / same | **0.83 / 0.90
/ 1.88 / 1.25** | 43.9 / 45.4 / 55.3 / 116.6 | 49.8 / 51.9 / 60.8 /
121.8 | 45.7 / 46.4 / 88.6 / 143.9 | **1.04 / 1.02 / 1.60 / 1.23** |
**0.92 / 0.89 / 1.46 / 1.18** |

| Shape | Cache | Class, kernel, 256 / 1,024 / 4,096 token rows |
Default `prims_ts` schedule | ratio |
|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 18.3 / 60.0 / 374.1 | 17.8 / 52.8 / 330.7 |
**0.97 / 0.88 / 0.88** |
| 64 heads, 576 RoPE | BF16 | 30.7 / 128.3 / 787.0 | 23.8 / 92.2 / 728.3
| **0.78 / 0.72 / 0.93** |
| 8 heads, 576 RoPE | FP8 | 16.9 / 56.5 / 345.9 | 15.7 / 53.7 / 362.5 |
**0.93 / 0.95 / 1.05** |
| 8 heads, 576 RoPE | BF16 | 28.5 / 127.2 / 765.7 | 23.2 / 87.6 / 567.2
| **0.81 / 0.69 / 0.74** |
| 16 heads, 512 NoPE | FP8 | 13.0 / 51.1 / 330.9 | 14.2 / 51.1 / 300.4 |
**1.09 / 1.00 / 0.91** |
| 16 heads, 512 NoPE | BF16 | 19.9 / 100.0 / 695.1 | 20.5 / 76.1 / 502.7
| **1.03 / 0.76 / 0.72** |

<details><summary>The same tables on Vera Rubin NVL4</summary>

| Shape | Cache | Class, kernel | Default trtllm-gen, kernel |
trtllm-gen padded to 128 rows, kernel | ratio, kernel | Plan, wall |
Function, wall | Default trtllm-gen, wall | ratio, plan wall | ratio,
function wall |
|---|---|---|---|---|---|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 17.1 / 17.6 / 20.5 / 51.8 | 22.6 / 25.2 /
34.2 / 74.3 | 42.1 / 40.8 / 40.7 / same | **1.32 / 1.43 / 1.67 / 1.43**
| 36.8 / 36.6 / 41.0 / 72.6 | 42.1 / 43.0 / 46.4 / 79.8 | 42.2 / 44.8 /
56.3 / 96.8 | **1.15 / 1.22 / 1.37 / 1.33** | **1.00 / 1.04 / 1.21 /
1.21** |
| 64 heads, 576 RoPE | BF16 | 36.7 / 35.3 / 39.3 / 106.4 | 25.2 / 26.9 /
48.7 / 135.5 | 58.7 / 61.6 / 65.7 / same | **0.69 / 0.76 / 1.24 / 1.27**
| 46.5 / 46.9 / 60.2 / 128.0 | 53.1 / 53.2 / 67.7 / 134.1 | 43.1 / 45.4
/ 70.3 / 155.1 | **0.93 / 0.97 / 1.17 / 1.21** | **0.81 / 0.85 / 1.04 /
1.16** |
| 8 heads, 576 RoPE | FP8 | 16.2 / 16.8 / 19.6 / 49.3 | 22.4 / 24.5 /
28.1 / 76.9 | 33.0 / 34.8 / 44.4 / same | **1.38 / 1.46 / 1.43 / 1.56**
| 35.5 / 36.2 / 39.4 / 70.4 | 41.7 / 42.3 / 44.9 / 76.7 | 42.1 / 44.7 /
50.5 / 104.5 | **1.19 / 1.23 / 1.28 / 1.48** | **1.01 / 1.06 / 1.12 /
1.36** |
| 8 heads, 576 RoPE | BF16 | 35.9 / 34.6 / 38.1 / 103.5 | 26.6 / 29.7 /
42.6 / 124.3 | 56.8 / 56.8 / 62.7 / same | **0.74 / 0.86 / 1.12 / 1.20**
| 46.2 / 46.9 / 59.4 / 124.2 | 50.6 / 53.0 / 65.0 / 131.0 | 43.6 / 47.1
/ 62.4 / 146.6 | **0.94 / 1.00 / 1.05 / 1.18** | **0.86 / 0.89 / 0.96 /
1.12** |
| 16 heads, 512 NoPE | FP8 | 15.7 / 16.2 / 18.4 / 45.1 | 24.2 / 24.7 /
32.6 / 66.5 | 39.0 / 41.0 / 40.1 / same | **1.54 / 1.52 / 1.77 / 1.47**
| 34.7 / 34.5 / 37.0 / 65.0 | 39.9 / 41.4 / 43.4 / 72.0 | 44.1 / 45.4 /
53.0 / 88.7 | **1.27 / 1.32 / 1.43 / 1.36** | **1.11 / 1.10 / 1.22 /
1.23** |
| 16 heads, 512 NoPE, 2051 live keys | FP8 | 16.3 / 16.5 / 19.0 / 48.6 |
24.4 / 25.2 / 31.8 / 67.1 | 40.3 / 42.5 / 41.7 / same | **1.50 / 1.53 /
1.67 / 1.38** | 34.8 / 35.4 / 38.2 / 68.6 | 40.8 / 41.6 / 43.6 / 74.5 |
45.1 / 45.6 / 52.8 / 89.8 | **1.30 / 1.29 / 1.38 / 1.31** | **1.11 /
1.10 / 1.21 / 1.21** |
| 16 heads, 512 NoPE | BF16 | 33.2 / 32.9 / 34.5 / 95.5 | 27.8 / 30.7 /
70.4 / 119.3 | 56.8 / 60.3 / 60.5 / same | **0.84 / 0.93 / 2.04 / 1.25**
| 44.3 / 43.7 / 55.1 / 115.6 | 49.8 / 50.7 / 61.1 / 122.0 | 44.7 / 46.8
/ 93.8 / 139.7 | **1.01 / 1.07 / 1.70 / 1.21** | **0.90 / 0.92 / 1.54 /
1.15** |
| 16 heads, 512 NoPE, 2051 live keys | BF16 | 34.9 / 34.7 / 36.6 / 100.2
| 28.7 / 31.8 / 70.2 / 124.5 | 58.9 / 62.4 / 62.7 / same | **0.82 / 0.92
/ 1.92 / 1.24** | 44.3 / 45.3 / 56.3 / 120.2 | 50.1 / 51.7 / 61.9 /
126.2 | 45.6 / 47.4 / 92.4 / 145.3 | **1.03 / 1.05 / 1.64 / 1.21** |
**0.91 / 0.92 / 1.49 / 1.15** |

| Shape | Cache | Class, kernel, 256 / 1,024 / 4,096 token rows |
Default `prims_ts` schedule | ratio |
|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 18.9 / 67.0 / 386.2 | 17.6 / 53.4 / 332.4 |
**0.93 / 0.80 / 0.86** |
| 64 heads, 576 RoPE | BF16 | 30.3 / 127.2 / 793.5 | 23.4 / 92.2 / 728.4
| **0.77 / 0.72 / 0.92** |
| 8 heads, 576 RoPE | FP8 | 19.1 / 64.1 / 358.0 | 16.6 / 56.4 / 363.8 |
**0.87 / 0.88 / 1.02** |
| 8 heads, 576 RoPE | BF16 | 28.8 / 123.2 / 772.5 | 21.6 / 85.9 / 568.1
| **0.75 / 0.70 / 0.74** |
| 16 heads, 512 NoPE | FP8 | 12.9 / 50.7 / 333.8 | 14.5 / 51.6 / 300.8 |
**1.12 / 1.02 / 0.90** |
| 16 heads, 512 NoPE | BF16 | 20.1 / 100.4 / 702.4 | 21.9 / 77.3 / 501.5
| **1.09 / 0.77 / 0.71** |

</details>

<details><summary>The same tables on GB300</summary>

| Shape | Cache | Class, kernel | Default trtllm-gen, kernel |
trtllm-gen padded to 128 rows, kernel | ratio, kernel | Plan, wall |
Function, wall | Default trtllm-gen, wall | ratio, plan wall | ratio,
function wall |
|---|---|---|---|---|---|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 21.1 / 21.1 / 24.6 / 78.1 | 48.9 / 60.1 /
72.1 / 122.3 | 73.7 / 78.3 / 77.8 / same | **2.32 / 2.85 / 2.93 / 1.57**
| 55.2 / 54.5 / 57.2 / 116.4 | 66.4 / 63.8 / 68.7 / 125.7 | 89.1 / 106.7
/ 108.9 / 164.3 | **1.61 / 1.96 / 1.90 / 1.41** | **1.34 / 1.67 / 1.59 /
1.31** |
| 64 heads, 576 RoPE | BF16 | 40.0 / 39.9 / 43.9 / 159.0 | 57.3 / 65.8 /
91.1 / 185.8 | 95.1 / 98.1 / 99.7 / same | **1.43 / 1.65 / 2.08 / 1.17**
| 70.7 / 68.7 / 82.0 / 198.6 | 79.8 / 78.5 / 93.9 / 211.1 | 104.5 /
107.5 / 130.0 / 222.0 | **1.48 / 1.56 / 1.59 / 1.12** | **1.31 / 1.37 /
1.38 / 1.05** |
| 8 heads, 576 RoPE | FP8 | 19.6 / 20.0 / 23.7 / 74.3 | 56.9 / 57.6 /
65.2 / 116.1 | 69.7 / 70.0 / 70.4 / same | **2.90 / 2.88 / 2.75 / 1.56**
| 56.9 / 56.5 / 58.8 / 112.3 | 67.9 / 67.4 / 70.6 / 126.9 | 108.5 /
102.2 / 99.6 / 154.5 | **1.91 / 1.81 / 1.69 / 1.38** | **1.60 / 1.52 /
1.41 / 1.22** |
| 8 heads, 576 RoPE | BF16 | 40.9 / 39.3 / 43.0 / 153.4 | 63.4 / 62.8 /
83.6 / 174.3 | 93.4 / 92.9 / 92.8 / same | **1.55 / 1.60 / 1.94 / 1.14**
| 71.4 / 68.9 / 80.0 / 192.1 | 82.8 / 81.6 / 91.4 / 205.0 | 105.2 /
108.4 / 121.6 / 215.5 | **1.47 / 1.57 / 1.52 / 1.12** | **1.27 / 1.33 /
1.33 / 1.05** |
| 16 heads, 512 NoPE | FP8 | 18.0 / 18.6 / 21.1 / 66.0 | 53.3 / 55.2 /
69.8 / 106.7 | 73.4 / 71.4 / 72.5 / same | **2.96 / 2.97 / 3.31 / 1.62**
| 49.7 / 52.6 / 53.2 / 100.8 | 63.8 / 62.3 / 66.5 / 114.2 | 107.1 / 98.5
/ 112.1 / 151.0 | **2.15 / 1.87 / 2.11 / 1.50** | **1.68 / 1.58 / 1.69 /
1.32** |
| 16 heads, 512 NoPE, 2051 live keys | FP8 | 18.8 / 19.1 / 21.8 / 68.8 |
53.9 / 55.6 / 69.7 / 107.3 | 72.3 / 74.5 / 74.5 / same | **2.87 / 2.91 /
3.20 / 1.56** | 51.7 / 51.2 / 54.6 / 104.6 | 61.9 / 63.5 / 64.5 / 114.4
| 94.3 / 99.4 / 111.6 / 152.2 | **1.82 / 1.94 / 2.04 / 1.46** | **1.52 /
1.57 / 1.73 / 1.33** |
| 16 heads, 512 NoPE | BF16 | 37.0 / 36.4 / 40.2 / 141.9 | 58.9 / 60.7 /
116.8 / 167.6 | 89.7 / 89.0 / 96.0 / same | **1.59 / 1.67 / 2.91 /
1.18** | 64.8 / 64.7 / 74.9 / 178.6 | 74.8 / 75.4 / 87.2 / 195.1 | 97.4
/ 96.4 / 159.6 / 213.5 | **1.50 / 1.49 / 2.13 / 1.20** | **1.30 / 1.28 /
1.83 / 1.09** |
| 16 heads, 512 NoPE, 2051 live keys | BF16 | 38.2 / 38.5 / 42.5 / 147.9
| 60.7 / 61.4 / 121.1 / 168.5 | 95.3 / 93.1 / 96.0 / same | **1.59 /
1.59 / 2.85 / 1.14** | 70.5 / 66.0 / 76.7 / 183.2 | 77.2 / 77.2 / 87.2 /
194.2 | 98.8 / 97.9 / 162.3 / 207.2 | **1.40 / 1.48 / 2.12 / 1.13** |
**1.28 / 1.27 / 1.86 / 1.07** |

| Shape | Cache | Class, kernel, 256 / 1,024 / 4,096 token rows |
Default `prims_ts` schedule | ratio |
|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 22.4 / 91.0 / 631.1 | 19.1 / 80.0 / 555.9 |
**0.85 / 0.88 / 0.88** |
| 64 heads, 576 RoPE | BF16 | 30.4 / 167.7 / 1279.2 | 27.0 / 150.2 /
1313.9 | **0.89 / 0.90 / 1.03** |
| 8 heads, 576 RoPE | FP8 | 17.8 / 72.9 / 561.0 | 17.4 / 74.4 / 581.2 |
**0.98 / 1.02 / 1.04** |
| 8 heads, 576 RoPE | BF16 | 28.9 / 159.8 / 1218.1 | 22.8 / 114.7 /
943.4 | **0.79 / 0.72 / 0.77** |
| 16 heads, 512 NoPE | FP8 | 15.0 / 67.3 / 544.5 | 17.2 / 75.0 / 490.5 |
**1.15 / 1.11 / 0.90** |
| 16 heads, 512 NoPE | BF16 | 23.7 / 136.8 / 1133.3 | 23.0 / 117.4 /
827.9 | **0.97 / 0.86 / 0.73** |

</details>

<details><summary>The same tables on GB200</summary>

| Shape | Cache | Class, kernel | Default trtllm-gen, kernel |
trtllm-gen padded to 128 rows, kernel | ratio, kernel | Plan, wall |
Function, wall | Default trtllm-gen, wall | ratio, plan wall | ratio,
function wall |
|---|---|---|---|---|---|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 33.0 / 32.8 / 34.0 / 107.3 | 52.0 / 60.2 /
78.8 / 145.6 | 92.4 / 93.8 / 94.4 / same | **1.58 / 1.84 / 2.32 / 1.36**
| 74.6 / 73.5 / 74.0 / 150.1 | 81.8 / 84.0 / 86.8 / 161.9 | 107.2 /
114.5 / 125.5 / 193.2 | **1.44 / 1.56 / 1.70 / 1.29** | **1.31 / 1.36 /
1.45 / 1.19** |
| 64 heads, 576 RoPE | BF16 | 56.3 / 55.5 / 59.1 / 209.9 | 62.2 / 68.7 /
101.6 / 245.4 | 125.5 / 121.9 / 123.6 / same | **1.10 / 1.24 / 1.72 /
1.17** | 96.2 / 94.4 / 101.3 / 255.1 | 106.7 / 107.0 / 112.9 / 267.4 |
117.0 / 118.4 / 148.7 / 288.0 | **1.22 / 1.25 / 1.47 / 1.13** | **1.10 /
1.11 / 1.32 / 1.08** |
| 8 heads, 576 RoPE | FP8 | 31.0 / 31.0 / 32.1 / 99.6 | 53.5 / 59.2 /
76.2 / 152.8 | 82.3 / 84.0 / 83.0 / same | **1.73 / 1.91 / 2.37 / 1.53**
| 71.6 / 70.3 / 71.0 / 141.1 | 80.6 / 80.4 / 83.2 / 152.1 | 105.6 /
108.2 / 122.7 / 202.8 | **1.47 / 1.54 / 1.73 / 1.44** | **1.31 / 1.35 /
1.47 / 1.33** |
| 8 heads, 576 RoPE | BF16 | 55.5 / 54.6 / 57.7 / 202.7 | 62.0 / 67.3 /
93.8 / 231.4 | 112.7 / 109.8 / 112.7 / same | **1.12 / 1.23 / 1.63 /
1.14** | 89.7 / 92.3 / 99.0 / 245.9 | 102.4 / 102.0 / 109.8 / 258.6 |
108.6 / 112.1 / 138.9 / 262.4 | **1.21 / 1.21 / 1.40 / 1.07** | **1.06 /
1.10 / 1.27 / 1.01** |
| 16 heads, 512 NoPE | FP8 | 31.4 / 30.9 / 32.2 / 100.5 | 62.5 / 58.4 /
77.8 / 138.5 | 89.9 / 89.5 / 91.1 / same | **1.99 / 1.89 / 2.42 / 1.38**
| 70.5 / 69.4 / 70.4 / 140.5 | 80.7 / 80.2 / 83.1 / 152.6 | 118.3 /
108.2 / 125.2 / 189.4 | **1.68 / 1.56 / 1.78 / 1.35** | **1.47 / 1.35 /
1.51 / 1.24** |
| 16 heads, 512 NoPE, 2051 live keys | FP8 | 32.4 / 32.2 / 33.6 / 105.8
| 58.9 / 59.8 / 81.0 / 143.7 | 92.1 / 93.2 / 93.8 / same | **1.82 / 1.86
/ 2.41 / 1.36** | 70.1 / 70.1 / 72.7 / 145.4 | 80.6 / 79.6 / 83.8 /
156.0 | 107.2 / 105.8 / 127.5 / 193.4 | **1.53 / 1.51 / 1.75 / 1.33** |
**1.33 / 1.33 / 1.52 / 1.24** |
| 16 heads, 512 NoPE | BF16 | 53.4 / 51.2 / 53.4 / 186.5 | 66.7 / 70.4 /
152.1 / 214.9 | 117.7 / 112.3 / 117.2 / same | **1.25 / 1.38 / 2.85 /
1.15** | 87.2 / 88.7 / 92.6 / 225.6 | 96.4 / 99.6 / 101.8 / 238.7 |
114.4 / 115.0 / 201.1 / 258.2 | **1.31 / 1.30 / 2.17 / 1.14** | **1.19 /
1.15 / 1.98 / 1.08** |
| 16 heads, 512 NoPE, 2051 live keys | BF16 | 55.8 / 53.6 / 56.3 / 196.5
| 66.3 / 76.3 / 163.8 / 223.4 | 120.1 / 119.5 / 122.7 / same | **1.19 /
1.42 / 2.91 / 1.14** | 90.1 / 89.5 / 96.5 / 239.2 | 101.5 / 109.2 /
107.5 / 253.1 | 108.6 / 128.0 / 214.9 / 270.0 | **1.21 / 1.43 / 2.23 /
1.13** | **1.07 / 1.17 / 2.00 / 1.07** |

| Shape | Cache | Class, kernel, 256 / 1,024 / 4,096 token rows |
Default `prims_ts` schedule | ratio |
|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 28.1 / 132.2 / 1050.1 | 27.8 / 125.2 /
905.0 | **0.99 / 0.95 / 0.86** |
| 64 heads, 576 RoPE | BF16 | 42.2 / 242.4 / 2004.5 | 40.5 / 245.1 /
2204.7 | **0.96 / 1.01 / 1.10** |
| 8 heads, 576 RoPE | FP8 | 23.1 / 112.2 / 945.4 | 23.7 / 111.7 / 948.4
| **1.03 / 1.00 / 1.00** |
| 8 heads, 576 RoPE | BF16 | 39.3 / 226.8 / 1904.6 | 30.1 / 174.8 /
1520.1 | **0.77 / 0.77 / 0.80** |
| 16 heads, 512 NoPE | FP8 | 22.7 / 113.4 / 968.5 | 23.7 / 113.1 / 804.6
| **1.04 / 1.00 / 0.83** |
| 16 heads, 512 NoPE | BF16 | 37.6 / 215.4 / 1784.3 | 32.3 / 179.5 /
1322.6 | **0.86 / 0.83 / 0.74** |

</details>

<details><summary>The same tables on B300</summary>

| Shape | Cache | Class, kernel | Default trtllm-gen, kernel |
trtllm-gen padded to 128 rows, kernel | ratio, kernel | Plan, wall |
Function, wall | Default trtllm-gen, wall | ratio, plan wall | ratio,
function wall |
|---|---|---|---|---|---|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 21.4 / 21.3 / 25.2 / 80.7 | 35.7 / 38.6 /
58.0 / 107.2 | 60.6 / 61.7 / 63.5 / same | **1.67 / 1.81 / 2.30 / 1.33**
| 49.1 / 48.1 / 51.7 / 112.5 | 61.8 / 62.7 / 66.8 / 125.9 | 74.2 / 75.6
/ 92.0 / 144.6 | **1.51 / 1.57 / 1.78 / 1.29** | **1.20 / 1.21 / 1.38 /
1.15** |
| 64 heads, 576 RoPE | BF16 | 40.6 / 40.9 / 45.4 / 163.7 | 39.0 / 45.6 /
77.6 / 169.8 | 81.3 / 82.6 / 88.8 / same | **0.96 / 1.11 / 1.71 / 1.04**
| 62.4 / 62.6 / 75.8 / 194.6 | 77.3 / 77.3 / 90.4 / 209.3 | 75.0 / 76.6
/ 111.4 / 201.9 | **1.20 / 1.22 / 1.47 / 1.04** | **0.97 / 0.99 / 1.23 /
0.96** |
| 8 heads, 576 RoPE | FP8 | 19.8 / 20.3 / 24.3 / 76.5 | 36.2 / 38.9 /
50.1 / 98.8 | 52.8 / 53.8 / 60.5 / same | **1.83 / 1.92 / 2.06 / 1.29**
| 47.9 / 48.7 / 50.7 / 106.7 | 64.9 / 64.8 / 68.7 / 124.0 | 74.8 / 77.7
/ 86.9 / 137.9 | **1.56 / 1.60 / 1.71 / 1.29** | **1.15 / 1.20 / 1.26 /
1.11** |
| 8 heads, 576 RoPE | BF16 | 40.4 / 40.1 / 44.3 / 157.1 | 40.8 / 45.4 /
69.8 / 158.9 | 74.8 / 75.3 / 80.4 / same | **1.01 / 1.13 / 1.58 / 1.01**
| 62.2 / 62.9 / 75.7 / 187.8 | 78.2 / 80.7 / 91.9 / 204.7 | 75.8 / 79.9
/ 104.2 / 192.8 | **1.22 / 1.27 / 1.38 / 1.03** | **0.97 / 0.99 / 1.13 /
0.94** |
| 16 heads, 512 NoPE | FP8 | 18.2 / 18.6 / 21.5 / 68.4 | 37.2 / 39.0 /
52.7 / 90.6 | 57.1 / 57.6 / 58.4 / same | **2.04 / 2.10 / 2.45 / 1.32**
| 45.6 / 45.8 / 47.5 / 97.1 | 60.2 / 60.4 / 62.3 / 111.5 | 77.4 / 76.6 /
87.5 / 129.3 | **1.70 / 1.67 / 1.84 / 1.33** | **1.29 / 1.27 / 1.40 /
1.16** |
| 16 heads, 512 NoPE, 2051 live keys | FP8 | 18.9 / 19.5 / 22.4 / 71.6 |
38.8 / 40.2 / 55.2 / 95.5 | 59.7 / 60.0 / 60.3 / same | **2.05 / 2.06 /
2.46 / 1.33** | 45.5 / 46.4 / 48.2 / 100.3 | 60.0 / 59.8 / 62.7 / 115.4
| 78.4 / 77.3 / 90.9 / 135.0 | **1.72 / 1.67 / 1.89 / 1.35** | **1.31 /
1.29 / 1.45 / 1.17** |
| 16 heads, 512 NoPE | BF16 | 37.6 / 37.0 / 41.2 / 145.5 | 43.5 / 46.3 /
101.2 / 148.8 | 75.9 / 77.1 / 79.9 / same | **1.16 / 1.25 / 2.46 /
1.02** | 57.8 / 58.7 / 69.0 / 173.8 | 72.7 / 73.8 / 83.1 / 187.7 | 77.9
/ 77.9 / 139.5 / 185.1 | **1.35 / 1.33 / 2.02 / 1.07** | **1.07 / 1.06 /
1.68 / 0.99** |
| 16 heads, 512 NoPE, 2051 live keys | BF16 | 40.0 / 38.5 / 43.6 / 151.4
| 45.1 / 47.7 / 107.7 / 158.0 | 79.2 / 80.1 / 83.1 / same | **1.13 /
1.24 / 2.47 / 1.04** | 59.6 / 60.2 / 71.9 / 181.1 | 73.4 / 74.1 / 86.4 /
195.1 | 78.7 / 79.4 / 144.8 / 190.0 | **1.32 / 1.32 / 2.01 / 1.05** |
**1.07 / 1.07 / 1.68 / 0.97** |

| Shape | Cache | Class, kernel, 256 / 1,024 / 4,096 token rows |
Default `prims_ts` schedule | ratio |
|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 18.4 / 84.0 / 678.5 | 19.5 / 82.2 / 583.4 |
**1.06 / 0.98 / 0.86** |
| 64 heads, 576 RoPE | BF16 | 27.5 / 159.2 / 1343.0 | 26.8 / 154.8 /
1383.4 | **0.97 / 0.97 / 1.03** |
| 8 heads, 576 RoPE | FP8 | 15.6 / 71.7 / 600.5 | 16.2 / 77.1 / 610.5 |
**1.04 / 1.08 / 1.02** |
| 8 heads, 576 RoPE | BF16 | 25.4 / 148.9 / 1266.2 | 21.1 / 117.5 /
987.5 | **0.83 / 0.79 / 0.78** |
| 16 heads, 512 NoPE | FP8 | 14.8 / 71.6 / 590.5 | 16.9 / 77.2 / 515.6 |
**1.14 / 1.08 / 0.87** |
| 16 heads, 512 NoPE | BF16 | 24.1 / 142.6 / 1191.2 | 23.3 / 119.8 /
867.7 | **0.97 / 0.84 / 0.73** |

</details>

<details><summary>The same tables on B200</summary>

| Shape | Cache | Class, kernel | Default trtllm-gen, kernel |
trtllm-gen padded to 128 rows, kernel | ratio, kernel | Plan, wall |
Function, wall | Default trtllm-gen, wall | ratio, plan wall | ratio,
function wall |
|---|---|---|---|---|---|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 21.9 / 22.3 / 26.1 / 81.9 | 25.8 / 28.3 /
46.2 / 102.3 | 51.9 / 52.5 / 55.1 / same | **1.18 / 1.27 / 1.77 / 1.25**
| 40.6 / 40.8 / 43.7 / 102.0 | 49.9 / 50.9 / 54.7 / 112.0 | 48.5 / 52.3
/ 68.3 / 125.5 | **1.19 / 1.28 / 1.56 / 1.23** | **0.97 / 1.03 / 1.25 /
1.12** |
| 64 heads, 576 RoPE | BF16 | 41.2 / 41.8 / 46.7 / 166.4 | 28.9 / 35.4 /
65.5 / 174.5 | 73.9 / 73.4 / 79.9 / same | **0.70 / 0.85 / 1.40 / 1.05**
| 53.5 / 54.3 / 67.2 / 195.5 | 63.4 / 64.1 / 76.7 / 203.3 | 50.7 / 54.5
/ 87.7 / 186.9 | **0.95 / 1.00 / 1.31 / 0.96** | **0.80 / 0.85 / 1.14 /
0.92** |
| 8 heads, 576 RoPE | FP8 | 20.6 / 21.2 / 24.8 / 77.1 | 25.7 / 28.0 /
40.3 / 90.5 | 42.3 / 43.8 / 44.9 / same | **1.25 / 1.32 / 1.62 / 1.17**
| 38.6 / 39.4 / 42.1 / 97.3 | 46.9 / 47.8 / 50.8 / 105.2 | 49.5 / 51.3 /
58.9 / 113.4 | **1.28 / 1.30 / 1.40 / 1.17** | **1.06 / 1.07 / 1.16 /
1.08** |
| 8 heads, 576 RoPE | BF16 | 42.3 / 40.7 / 45.4 / 160.3 | 29.8 / 34.2 /
66.3 / 172.8 | 66.1 / 65.5 / 78.2 / same | **0.70 / 0.84 / 1.46 / 1.08**
| 51.8 / 53.2 / 65.1 / 191.7 | 60.2 / 62.0 / 89.2 / 226.3 | 49.8 / 54.0
/ 97.2 / 216.3 | **0.96 / 1.02 / 1.49 / 1.13** | **0.83 / 0.87 / 1.09 /
0.96** |
| 16 heads, 512 NoPE | FP8 | 19.7 / 20.5 / 23.4 / 71.0 | 27.9 / 29.7 /
44.8 / 83.0 | 48.6 / 49.0 / 49.7 / same | **1.42 / 1.45 / 1.91 / 1.17**
| 50.5 / 38.8 / 41.5 / 89.4 | 47.5 / 48.4 / 51.1 / 99.9 | 54.6 / 53.9 /
67.3 / 109.5 | **1.08 / 1.39 / 1.62 / 1.22** | **1.15 / 1.11 / 1.32 /
1.10** |
| 16 heads, 512 NoPE, 2051 live keys | FP8 | 20.6 / 21.4 / 24.3 / 74.4 |
29.1 / 30.6 / 46.3 / 88.2 | 50.7 / 51.2 / 51.8 / same | **1.41 / 1.43 /
1.91 / 1.19** | 39.1 / 39.6 / 42.2 / 92.5 | 48.6 / 49.8 / 52.4 / 102.0 |
54.7 / 55.4 / 69.3 / 114.4 | **1.40 / 1.40 / 1.64 / 1.24** | **1.13 /
1.11 / 1.32 / 1.12** |
| 16 heads, 512 NoPE | BF16 | 39.1 / 38.1 / 42.4 / 149.3 | 34.1 / 36.4 /
94.2 / 143.1 | 66.8 / 67.1 / 71.2 / same | **0.87 / 0.96 / 2.22 / 0.96**
| 49.0 / 50.1 / 60.6 / 170.0 | 58.9 / 60.0 / 70.4 / 177.6 | 55.2 / 56.3
/ 118.8 / 166.0 | **1.13 / 1.12 / 1.96 / 0.98** | **0.94 / 0.94 / 1.69 /
0.93** |
| 16 heads, 512 NoPE, 2051 live keys | BF16 | 40.5 / 40.2 / 45.0 / 155.4
| 35.2 / 37.2 / 100.7 / 148.6 | 70.4 / 69.9 / 75.2 / same | **0.87 /
0.93 / 2.24 / 0.96** | 51.1 / 51.6 / 63.2 / 174.3 | 60.8 / 61.5 / 73.7 /
184.5 | 56.1 / 56.9 / 125.9 / 170.2 | **1.10 / 1.10 / 1.99 / 0.98** |
**0.92 / 0.93 / 1.71 / 0.92** |

| Shape | Cache | Class, kernel, 256 / 1,024 / 4,096 token rows |
Default `prims_ts` schedule | ratio |
|---|---|---|---|---|
| 64 heads, 576 RoPE | FP8 | 20.1 / 93.7 / 772.7 | 19.3 / 88.6 / 619.1 |
**0.96 / 0.95 / 0.80** |
| 64 heads, 576 RoPE | BF16 | 29.8 / 169.9 / 1458.7 | 28.3 / 168.6 /
1497.5 | **0.95 / 0.99 / 1.03** |
| 8 heads, 576 RoPE | FP8 | 16.8 / 79.8 / 677.9 | 17.2 / 80.3 / 642.3 |
**1.02 / 1.01 / 0.95** |
| 8 heads, 576 RoPE | BF16 | 27.6 / 164.1 / 1332.0 | 22.4 / 122.8 /
1023.2 | **0.81 / 0.75 / 0.77** |
| 16 heads, 512 NoPE | FP8 | 16.3 / 80.7 / 672.8 | 17.8 / 81.5 / 547.7 |
**1.09 / 1.01 / 0.81** |
| 16 heads, 512 NoPE | BF16 | 26.3 / 153.5 / 1238.1 | 24.7 / 126.2 /
894.8 | **0.94 / 0.82 / 0.72** |

</details>

Each part is one node and one run, taken on the head of this PR (with
the overlap check and the live-count bound in place); differences under
about 5 % are noise, and default trtllm-gen itself moved by up to 20 %
between two NVL72 nodes in earlier runs. The B300 rows are a DGX B300
(148 SMs). On the GB300, GB200 and B300 nodes default trtllm-gen and the
Python submission of every backend are about twice as slow as on the
Vera Rubin and B200 hosts; I have not found out why, so read those wall
ratios with that in mind. The kernel is built with the compiler options
of the `prims_ts` MLA path (`--opt-level 2`); level 3 gives the same
bits and is up to 35 % slower for BF16.

## 🔍 Related Issues

Follows #8361 (the mode). Related: #8305 (the same argument for the
SM120 sparse backend), #2321.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually on the changed files and fixed any
reported issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed:
`tests/batch_invariant/test_mla_sparse.py` (bitwise: reruns, a rebuilt
plan, fresh processes, CUDA-graph replay; batch size, position,
neighbours, zero-length padding rows; a prefill-sized call equals the
chunked call, the one-row decode and the multi-token rows; widths 2,048
to 2,052; short rows; both layouts; FP8 and BF16; rows with NaN / inf /
signed zero / subnormal next to clean rows; inputs at storage offsets;
full-significand inputs alone, in a batch and reordered; the 78 recorded
digests; the refusals; bounded buffer growth; outputs sharing memory
with an argument; the BF16 row limit and an empty first call; list
validation during capture; kept buffers read from a second stream; an
unvalidated live count above the width; a graph replayed after
`clear_plans()`; a negative control showing the default `prims_ts`
schedule fails the same comparison; device-free: the kernel copy's
digest and every import statement of the package; a fresh process that
plans, compiles and runs the flagged stable function with the JIT cache
disabled loads no `flashinfer.attention.prims_ts` module and emits no
experimental-API warning).
- [x] All tests are passing: on the head of this PR,
`tests/batch_invariant/test_mla_sparse.py` default tier 88 passed / 1
skipped on each of B200 and GB200 (SM100), B300 and GB300 (SM103), Vera
Rubin NVL72 and NVL4 (SM107); 165 passed / 1 skipped with
`FLASHINFER_MLA_BI_NIGHTLY=1` on a B200. The skip is the Lean tier (no
toolchain on those hosts; built separately, see "Lean"). The 78 digests,
recorded on a B200, reproduce on all six (x86 and Arm hosts). On a B200
at the head, together with `tests/trace/test_fi_trace.py` and
`tests/cpu/attention/test_trtllm_mla_prefill_api.py`: 204 passed / 1
skipped; the rest of `tests/batch_invariant` 21 passed / 14 skipped
(Lean steps) one commit earlier. On an earlier commit, with the 60
digests of that commit, every one of the 512 compiled shapes (1 to 128
heads, both dtypes, both layouts) was built and run through the plan on
a Vera Rubin NVL4 and on a B200, and 343 of them on a GB300 before that
job's time limit; the outputs of the shapes common to the SM107 and
SM103 runs agree (342 of 342). Not run at the head:
`tests/attention/test_trtllm_gen_mla.py`,
`tests/attention/test_attention_ts_sparse_mla.py` and
`tests/attention/test_mla_lse_base.py` (they passed on a B200 one commit
earlier; the default path changed only in the flag's type check), full
CI, SM120 and Hopper lanes (the flag raises there), any serving engine,
a process with two GPUs.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/batch_invariant/test_mla_sparse.py
tests/attention/test_attention_ts_sparse_mla.py
tests/cpu/attention/test_trtllm_mla_prefill_api.py
tests/trace/test_fi_trace.py`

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

The design in four points. (1) The classes build and launch a frozen
copy of the kernel, so changes on the non-invariant path cannot reach
them. (2) The launch path is the classes' own: no per-call planning,
which is where the function's wall time comes from. (3) The flag is on
the two stable functions and on the plan object only; no `prims_ts` file
is touched. (4) No `ExperimentalWarning` is emitted.

Limitations and things worth a look:

* **Coverage is the GLM-5.3 and GLM-5.3-Flash sparse MLA rows, not the
whole surface of the two backends.** FP8 e4m3 and BF16 rows in both
layouts are in; NVFP4 and separately scaled FP8 rows, attention sinks,
skip-softmax, the fp16 softmax, DCP and its cross-rank LSE merge, base-2
LSE, dense MLA and lists with `-1` holes are refused or absent (the list
under "API"). NVFP4 is bit-exact under the same schedule but measured
1.27x to 1.70x native FP8, so it was left out.
* **BF16 at batch 1 and 8 is slower than today** (regime 3 above); no
loader setting moved it, and a warm L2 and a many-SM pre-gather were
tried and lost.
* **Hostile inputs were run on the device**, on the six part types
above: every operand as a view inside a larger buffer with canary rows
around the written ones; out-of-range, negative and duplicated indices
and counts with and without validation; `out` and `lse` over each input
and each other; graph capture, and replay after every input changed,
after the kept buffers grew and after `clear_plans()`; a row count first
used on a busy stream and read from a second one; six threads on one
plan; non-finite values one at a time; misaligned, non-contiguous,
wrong-dtype and wrong-device arguments; a cache of 8,000,000 rows, calls
of up to 2,200,000 rows, list widths 1 to 10,000; randomized call
schedules against the one-row reference. What they found is fixed in the
last two commits: the overlap refusal, kept buffers completed before
they are cached, forgotten plans kept loaded, the BF16 row limit, an
empty first call, and the live-count bound in the kernel. Not probed:
tensors on a GPU that is not the current device.
* **No `ExperimentalWarning`, and not on the experimental track.** The
warning marked a dependency on an experimental backend whose API may
change. The classes no longer depend on it: they own the sources, a
pinned digest, a fingerprint and recorded output digests, and the mode
is opt-in behind an explicit flag on a stable function. The kernel text
was written for an experimental backend; if you would rather keep a
warning for that reason, it is one call.
* **Size.** The copy is about 15,000 lines of kernel source that already
exists in the tree. It is excluded from mypy and the type-check hook
exactly as `flashinfer/attention/prims_ts/kernels/` is. Whole functions
were kept so that the copy can be compared with its origin mechanically
(the live-count bound, one added module and one added line, is the only
difference); trimming dead branches by hand would roughly halve it at
the price of that property. About 40 % of the copied functions (nine
files have none that runs) are kept only because executed code names
them; dropping those modules behind import stubs is possible if
reviewers prefer a smaller copy. The copy is written against
`cutlass.experimental.task_scheduling` and carries the origin's 4.7 /
4.8 compatibility shim, so a DSL upgrade that breaks it has to be fixed
in the copy as well as in `prims_ts`.
* **Fixes to the origin do not flow in.** A bug fix or speed-up in the
`prims_ts` kernel has to be ported deliberately (regenerate, reproduce
or re-record the digests, update `KERNEL_DIGEST`). That is the point of
the copy, and also its cost.
* **No exact CPU model in the PR.** One was built earlier and matches
the device bit for bit on a B200, but it needs device-derived tables for
the approximate `exp2` / `log2` / reciprocal instructions and a fitted
rule for the tensor-core step, which `fp_interface` treats as opaque.
The reduction order is written out as an ordered term in the README
section instead.
* **The Lean steps were run by hand** in a local copy of the Lean
project with Lean 4.15.0, not by the test in this tree's CI.
* **#8305** adds the same argument for the SM120 / SM121 sparse backend.
The signature line is identical here (last parameter, default `False`);
the docstring paragraphs and its `resolved_backend != "sparse"` guard
need reconciling by whichever lands second. #9395 and #8005 no longer
overlap with this PR.
* No end-to-end serving number, and no run with model weights.

🤖 Generated with [Claude Code](https://claude.com/claude-code)



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added an opt-in batch-invariant mode for sparse MLA decode and prefill
on supported NVIDIA GPU architectures.
* Supports BF16 and E4M3 across documented head dimensions, optional LSE
output, and CUDA graph replay when plans are created before capture.
* **Documentation**
* Added guidance on supported configurations, input requirements, and
unsupported-input behavior.
* **Tests**
* Added coverage for numerical consistency, batching, padding, graph
replay, validation, plan caching, and Lean conformance.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [7d4cd11](https://github.com/flashinfer-ai/flashinfer/commit/7d4cd1141665ecfe99fb53ac3bf3601a5de43922)

- **作者**: ShawRong
- **时间**: 2026-12-01T22:51:22Z
- **提交信息**: feat(resserve): add page32 residue attention (#9608)

## 📌 Description

[2/2] Add experimental page32 residue attention through
`flashinfer.resserve.paged_decode_residue`: single-token decode over an
existing NVFP4 KV cache, using original BF16 Q and returning BF16
output.

- SM100; head dimensions 128/256; GQA ratios 4/6/8.
- HND/NHD data views, page-strided caches and padded block tables
without repacking. K scales are linear within each page; V scales
require four-token interleave.
- Grouped-Q quantization via FlashInfer JIT/TVM-FFI, persistent CuTe
compilation caching, and invocation-local scratch for stream/Graph
safety.
- Automatic or explicit splits with BF16 reduction. External engines
retain ownership of prefill, KV writing and scheduling.

Requires CUTLASS DSL 4.8 with CUDA 13.4 PTX. Warm up before CUDA Graph
capture.

**Dependency:** this PR is stacked on [1/2] #6889 for shared FP4
quantization helpers. Until #6889 merges, the diff against upstream
`main` also includes its GEMM commits. The [fork Draft
PR](https://github.com/ShawRong/flashinfer/pull/2) provides an
attention-only review diff.

## 🔍 Related Issues

Tracking issue: #6886. Owner: @ShawRong.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] Pre-commit and hooks installed.
- [x] Pre-commit passed for all files in the attention contribution.

## 🧪 Tests

- [x] Tests added and validated on SM100: **58 attention tests passed**,
with no failures or skips.
- [x] Combined dependency coverage: **160 GPU tests passed** (64 KExt,
38 MExt, 58 ResAttn).
- [ ] Full-scope CI required (not requested; targeted tests are
sufficient for this experimental contribution).

Coverage includes decoded numerical references, supported head/GQA
shapes, strided cache views, caller-owned output, and CUDA Graph replay
with changing Q, KV, page IDs and sequence lengths. Long-context tests
exercise automatic CGA splits 4/8/16, explicit splits 1/2/64 and empty
splits.

The runnable example passed its split-1/split-2 reference checks. A
source-overlay SGLang smoke with a real Qwen3-8B NVFP4 checkpoint
exercised MExt and page32 ResAttn capture/replay; both prompts reached
EOS. These checks do not establish full-model quality or serving
performance. Upstream CI and clean-wheel installation remain unverified.

Suggested dependency-inclusive CI targets:
`tests/experimental/test_resserve_kext.py
tests/experimental/test_resserve_mext.py
tests/experimental/test_resserve_resattn.py`.

## 🔬 Experimental Track

- [x] Experimental API tracked in #6886; explicit calls only.
- [x] Core integration is limited to a thin tensor entry point;
implementation lives under `flashinfer/experimental/`.
- [x] GPU tests and a runnable example are included.
- [x] No AOT registration or automatic backend selection.
- [x] Attention test scope declared below.

```experimental-tests
tests/experimental/test_resserve_resattn.py
```

## Reviewer Notes

```sh
python examples/resserve/resattn.py
pytest -q tests/experimental/test_resserve_resattn.py
```

Adapted from [ResServe page32
attention](https://github.com/ShawRong/resserve/commit/a46e2a5d9f065a916faa83d4d081cdba07d5709c),
retaining source attribution and license notices. AI-assisted
integration and validation.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added experimental SM100 APIs for NVFP4 KEXT quantization, residue
quantization, residue-folded matrix multiplication, and paged
grouped-query attention decoding.
* Added examples demonstrating quantization, folded matrix
multiplication, paged attention, and performance comparisons.
* **Documentation**
* Added guides covering API constraints, data formats, usage, and
warm-up requirements.
* **Tests**
* Added SM100-specific coverage for quantization, matrix multiplication,
attention decoding, and CUDA Graph replay.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [66ffc36](https://github.com/flashinfer-ai/flashinfer/commit/66ffc36862a4371b7828e375ff9a4fad11727382)

- **作者**: Devanshi Jain
- **时间**: 2026-12-01T22:21:46Z
- **提交信息**: [batch_invariant] zero pre-window value rows in sliding-window attention (fixes #10195) (#10228)

<!-- .github/pull_request_template.md -->

## 📌 Description

with `batch_invariant=True` and `window_left >= 0`, a nan in a kv page
that lies wholly before the window made paged prefill and decode output
nan (#10195); the regular kernels stay finite on the same inputs.
cause: a unit (one 128-row query tile of one kv head) starts at the
128-key tile that holds its window's first key; the keys of that tile
before the window get weight +0, but their v rows still enter the p·v
multiply, and 0 × nan = nan.
v rows were zeroed only at and past `kv_len` (`zero_v_tail`).
fix: `zero_v_outside` (`blocks/mma.py`) zeroes, in one pass, the v rows
before the unit's first visible key and the rows past `kv_len`, in the
row body, the paired placement and the swaps body.
the first visible key is `max(0, kv_len - q_len + q_tok0 - window_left)`
(`first_key`), the softmax's lower bound for the unit's first token, and
0 without a window; the unit's later tokens start later, so no key a row
sees is zeroed (the paired placement uses its earlier q tile's bound).
a tile with no row outside `[first_key, kv_len)` stores nothing, as
before (one warp-uniform branch per v slot).

## 🔍 Related Issues

fixes #10195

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
`tests/attention/test_batch_invariant_attention.py
tests/attention/test_batch_invariant_attention_call_shape.py`

measured on one b200 (torch 2.12.0+cu132, cuda 13.2, nvidia-cutlass-dsl
4.8.1), base 83cb8dac vs base + this diff:
- issue repro: prefill and decode outputs go from non-finite to finite.
- sweep over 134 kv lengths (900..1299, step 3; head dim 64, 8/1 heads,
window 127, 8 query tokens in prefill): kv lengths with a non-finite
output go 113 → 0 in prefill and 114 → 0 in decode; the regular kernels
have 0 of 134.
- clean caches: 270 output and lse tensors (head dim 64 / 128 / 256,
8/1, 32/8 and 32/2 heads, no window / 127 / 600, paged, ragged, decode)
are bitwise identical before and after.
- nan pages before the window: each request alone equals the same
request in a batch of five, bitwise, in 180 of 180 checks (prefill and
decode).
- the new tests
`test_sliding_window_ignores_nan_pages_before_the_window` and
`test_paired_sliding_window_ignores_nan_pages_before_the_window` fail 10
of 10 on the base kernels and pass with the fix (the paired head dim 128
case needs a 328 KB part: skipped).
- `pytest tests/attention/test_batch_invariant_attention.py
tests/attention/test_batch_invariant_attention_call_shape.py
tests/batch_invariant/test_lean.py`: `536 passed, 7 skipped, 3155
warnings in 1406.40s (0:23:26)` (skips: three paired head dim 128 cases
need a 328 KB part, two need a hardware row maximum, two need the lean
toolchain).
- kernel time (cupti via `bench_gpu_time`, cold l2, median of 50, page
16; two base runs differ by up to 1.4%): with no window every case moves
by at most 1.2%; with a window, decode moves by -0.5% to +1.9% and
prefill at head dim 64 by +0.5% to +1.9%, while prefill of 2048 tokens
at head dim 128 (32/8 heads) moves by +6.3% to +8.8% (window 127: 24.32
→ 26.34 us at 8192 keys, 24.48 → 26.64 us at 32768 keys).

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

the cost sits in windowed prefill at head dim 128: each of its 512 units
zeroes up to 127 v rows of 256 bytes in its first tile, on the mma warp,
before that tile's p·v multiply.
zero-filling those v boxes in the load warp instead (a page index past
the pool) was cheaper there (25.02 us at 8192 keys, window 127) but
slowed calls without a window: decode at head dim 64 went 726.47 →
861.53 us at 32768 keys.
#9750 lets a row see a key range below its window (`key_ranges`);
whichever of the two merges second has to make `first_key` the unit's
lowest visible key, range included, or the zeroing erases visible keys.
#9741, #9742 and #9796 edit lines at the `zero_v_tail` call sites or its
import, so whichever merges second needs the rename and the extra
`key_lo` argument.
AI-assisted.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Corrected sliding-window attention so cached values outside each
request’s visible key range—including values before the window start—do
not affect results. This improves the reliability of prefill and decode
outputs when cached pages contain out-of-range data.
* **Tests**
* Added checks comparing paged-cache prefill and decode results with
clean-cache outputs, including supported paired prefill configurations
and multiple window sizes.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Brian Ryu <43616432+bkryu@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [53b8783](https://github.com/flashinfer-ai/flashinfer/commit/53b8783ba2902f7c60f07711df94abd44b9ed64a)

- **作者**: Vincent
- **时间**: 2026-12-01T22:17:37Z
- **提交信息**: feat(batch_invariant): custom masks, eager and under CUDA graphs, and causal + bidirectional ranges for the batch-invariant attention (one mask-mode switch) (#9750)

## 📌 Description

Custom attention masks and causal + bidirectional key ranges for the
batch-invariant attention of #8590, including custom masks under
`use_cuda_graph=True`. That is what speculative-decoding tree
verification needs (SGLang EAGLE with `topk > 1`, NGRAM): the target
model's verify pass calls the paged prefill wrapper under CUDA graphs
with a flat boolean `q x kv` mask per request (a few draft tokens over
`prefix + D` keys, page size 1), replanned before every replay. The
draft model stays on the regular kernels.

**One mask-mode switch**, keyword-only at every kernel-facing signature
next to `main`'s `sinks` and `fixed`:

| `mask_mode` | a row sees | receipt | reached through |
|---|---|---|---|
| `causal` | `[max(0, p - window_left), p]` | `attn-bf16-d<D>-*` |
`causal=True`; decode |
| `non_causal` | every key of its request | `attn-bf16-d<D>-nc-*` |
`causal=False` without a mask |
| `key_ranges` | its causal keys and one key range |
`attn-bf16-d<D>-br-*` | the ranges wrapper with `batch_invariant=True` |
| `key_set` | an explicit key set (data) | `attn-bf16-d<D>-mask-*` |
`custom_mask` / `packed_custom_mask` on the two prefill wrappers |

A row's term is a function of its own visible set: an all-ones mask
gives the non-causal class's bits, a chain mask the causal class's, a
range row the bits of the mask with the same set. The mask replaces the
position-derived keys (`causal` is not read with one), `window_left` is
ANDed in, a row without a visible key stores `+0`.

**Composition with `main` (merged through 25878c037: #9683, #9747,
#10178, #9796)**, for the two classes whose keys are data:

- LSE: supported (`-inf` for a row without a key; receipts
`attn-bf16-d<D>-mask-lse-<base>-*`, `-br-lse-<base>-*`).
- Sinks: typed refusal (`has_sinks=True`, `sinks`).
- Serving call shapes: `main`'s neutral arguments are accepted.
- Ranges wrapper under `use_cuda_graph=True`: typed refusal (its `run()`
reads the ranges back).
- Small pages (#9796): these kernels are the row body's, so at pages of
1 - 4 keys they load K / V under its split placement (`_sp` / `_spr` in
the name, before the mode); the gather decode body belongs to the Swaps
path, which they never take.

No digest moved, on `main` or of this PR.

**Custom masks under `use_cuda_graph=True`** (on #9747's fixed launch):

```python
w = BatchPrefillWithPagedKVCacheWrapper(ws, "NHD", backend="auto", batch_invariant=True, use_cuda_graph=True,
        qo_indptr_buf=..., paged_kv_indptr_buf=..., paged_kv_indices_buf=..., paged_kv_last_page_len_buf=...,
        custom_mask_buf=..., mask_indptr_buf=...)
w.plan(qo_indptr, kv_indptr, kv_indices, last_page_len, Hq, Hkv, D, 1, custom_mask=flat_bool)  # before every replay
```

- The mask buffer selects the class for the wrapper's lifetime: a plan
without a mask raises (the regular wrapper reads stale bits there), as
do a mask without the buffer and `packed_custom_mask`. The mode and the
window are frozen at the first plan.
- `plan()` packs the key bits on the device into `custom_mask_buf`,
where the captured kernels read them. Nothing of the mask is read back:
a replan with host index tensors passes under
`torch.cuda.set_sync_debug_mode("error")`. A replan is one transaction:
a plan that fails leaves the last plan's replay as it was.
- Hence no mask summary: a row block spans its request's whole key range
and a fully masked tile is a null step.
- Capacity is the buffer's size in the class's layout, `16 * ceil(kv_len
/ 128)` bytes per query row, each request rounded up to 64 bytes;
`ValueError` beyond it. `mask_indptr_buf` is not written; the mask
buffer may not share bytes with the wrapper's other buffers, `out` or
`lse`.
- No kernel signature changed: a kernel whose keys are data has no sink
member and takes its key table in the sink operand's place.
- `flashinfer.batch_invariant.ATTENTION_CUDA_GRAPH_CUSTOM_MASK_WRAPPERS`
names the wrapper for engines.

A replay has the bits of an eager masked call (other masks, lengths,
empty slots, rows without a visible key, every unit kind).

**Kernel objects against `main`.** Every batch-invariant attention
object `main`'s suites compile is byte-identical here (474 of 474 on
B300 and GB300 against 25878c037; 218 of 218 on GB200 at cdbd3c099
against 96e6b488a), and the causal and non-causal paths are within noise
of `main` (0.99 - 1.01 at page sizes 1 and 16).

**Performance (B300, D = 128, 32:8 heads, batch 1 - 64, prefix 1K - 32K,
4 - 16 draft tokens; on 2d3ffa62b unless noted).**

- Replan with a mask (at cdbd3c099, planner unchanged since): 1.4 - 10x
faster than the eager masked `plan()`; 1.2 - 3.0x the causal graph
replan (the per-request mask copy dominates at batch 64); 1.8 - 5.5x
slower than the fa2 graph replan.
- Kernel, graph against eager: equal at batch 1 and 64, up to 2.0x
slower at batch 4 - 16 at every page size, as the causal class's graph
launch is.
- Against the regular fa2 graph wrapper with the same mask, page sizes
16 / 64: one replan plus 36 launches 0.56 - 2.2x (geomean 1.13x faster).
- **Page size 1**, the serving shape. Before #9796: 0.15 - 0.46x of fa2.
With its row-body small-page path the kernels are 1.9 - 4.8x faster than
they were: the kernel alone is 0.41 - 1.60x of fa2 (geomean 0.83), one
replan plus 36 launches 0.40 - 1.17x (geomean 0.77). Still slower than
fa2 on most points; the low end is batch 4 - 16 under graphs (the bullet
above).

## 🔍 Related Issues

Supersedes #9743 and #9746. Follows #8590, #9285, #9683, #9747, #10178,
#9796. Tracked in #9009. Shares files with #9290: one more merge when it
lands.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed: the attention file
(masks eager and under graphs, the LSE, the keyword-only mode, #10178's
fixes on the masked path), the ranges file (60), and
`test_batch_invariant_attention_spec_verify.py` (113: the verify shape
at page sizes 1 / 16 / 64, graph against eager, SGLang's literal call
sequence, masks over pages of 1 / 2 / 4 keys).
- [x] All tests are passing on the platforms run. On 2d3ffa62b with
`main` 25878c037 in the same job, B300 and GB300 alike: attention suite
594 passed, 2 skipped (`main`: 525, 2); #9796's gather suite 347 passed,
1 skipped (`main`: the same); ranges 60 / 60; verify shape + call shapes
+ device-free Lean + JIT cache key 217 passed, 2 skipped. GB200, on
cdbd3c099 (before the merges of #10178 and #9796; `main` 96e6b488a): 467
passed, 6 skipped (`main`: 420, 4); ranges 58 / 58; 202 passed, 2
skipped. Host: `pre-commit run --all-files`;
`tests/batch_invariant/test_lean.py` 5 / 5 (`lake build`, conformance,
axioms, last on 4eba92e81: no Lean source changed since). Rubin (SM107):
**not run locally**, left to CI.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added custom per-query key masks for batch-invariant paged and ragged
attention, including CUDA-graph planning and replay with caller-provided
buffers.
* Added causal attention with bidirectional key ranges, configurable
windows, and reusable plans for eager execution. Range-based execution
does not support CUDA-graph capture.
  * Added non-causal attention support for batch-invariant execution.
* Rows with no visible keys produce zero output and negative-infinity
LSE.
* **Documentation**
* Expanded guidance on mask and range behavior, supported inputs, and
execution constraints.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [68d372c](https://github.com/flashinfer-ai/flashinfer/commit/68d372cb053d8f91583e5530198da95bfd597229)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-01T22:07:43Z
- **提交信息**: perf(gdn): pick pretranspose decode blocks_per_state from state count (#7781)

## 📌 Description

`_decode_launch_config` currently returns the fixed `(num_stages=2,
blocks_per_state=8)` on every architecture except SM107. That one
setting is too small a grid for few states and pays the CTA prologue for
only 16 V rows with many states. This PR picks the config from the state
count B·HV: `≤ 64 → (2, 16)` on every non-SM107 architecture, `< 384 →
(2, 8)` (unchanged default), and `≥ 384 → (3, 4)` on CC 10.x only. SM107
keeps its existing rule; the BF16-state kernel is unaffected.

The kernel gives each CTA `V / 8 / blocks_per_state` tiles with no tail
loop, so 16 CTAs per state only cover V when `V / 8` is a multiple of
16; the rule therefore takes `V` and only returns 16 when that holds.
The launcher now asserts `(V / 8) % blocks_per_state == 0`: previously a
V such as 136 silently left output columns unprocessed with the default
8 (8 of 136 stayed zero), and it now fails loudly. The kernel does not
run V = 192 or 256 on the base commit either (illegal memory access), so
V ≠ 128 coverage is limited to the V = 136 assert test.

Measured with `flashinfer.testing.bench_gpu_time` (CUPTI, CUDA graph,
cold L2, three interleaved repeats) on FP32 state, K = V = 128, three
(H, HV) shapes, B = 1…128, on dedicated GPUs. Geometric-mean kernel time
versus the default: B200 0.944×, H100 NVL 0.987×, GB300 0.989×. The `≤
64` arm wins on all four architectures tested (geometric mean 0.894
B200, 0.936 H100, 0.962 GB300, 0.966 RTX PRO 6000). The `≥ 384` arm
helps on B200 (0.938×) and is neutral on GB300 (0.994×), but it was
neutral on H100 (0.994×) and regressed 5–16 % on RTX PRO 6000 (up to 10
% on RTX 5090), so it is gated to CC 10.x and SM90 and SM120 keep the
default there. SM89 is not measured. Host-side cost of the selector is
61–92 ns per call and zero under graph replay. Servers that capture CUDA
graphs at several batch sizes now JIT up to three pretranspose variants
per (H, HV, K, V) instead of one; the variants carry distinct on-disk
names.

On SM100 and SM103, `backend="auto"` with a state pool is served by the
CAKE backend and never reaches this rule; it applies to SM90 and SM120
and to explicit `backend="flashinfer"` calls.

## 🔍 Related Issues

Prompted by vllm-project/vllm#60403, which found the FlashInfer GDN
decode no faster than vLLM's Triton kernel with FP32 state.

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


`tests/gdn/test_cute_dsl_kernel_cache.py::test_pretranspose_launch_config_by_state_count`
pins the rule per architecture (SM90, SM100, SM103, SM120, SM107), and
`test_pretranspose_decode_rejects_uncovered_v` checks that V = 136
raises the coverage assert. `tests/gdn/` decode suite: 359 passed, 12
skipped on H100 NVL, GB300 and RTX PRO 6000;
`test_cute_dsl_kernel_cache.py`: 93 passed on B200.

## Reviewer Notes

Draft until the internal CI matrix has run on the final head; the SM107
branch is untouched but its test cases are included so a later edit
cannot regress it silently.

🤖 Generated with [Claude Code](https://claude.com/claude-code)



<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Refined GPU scheduling for pretranspose decoding based on workload
size, value dimensions, and supported hardware. This can improve
execution efficiency across a wider range of decoding workloads.
* **Tests**
* Added coverage for launch configuration choices across representative
hardware and workload sizes, including checks for value dimensions that
are not supported by a selected configuration.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [187c7a3](https://github.com/flashinfer-ai/flashinfer/commit/187c7a39c518ae84845fa663b72848014a0da869)

- **作者**: Bastian Hagedorn
- **时间**: 2026-12-01T21:33:40Z
- **提交信息**: fix(batch_invariant): acquire the in-cluster split-K mailbox at cluster scope before the epilogue fold (#9799)

## 📌 Description

`flashinfer/gemm/batch_invariant/blocks/blockscaled.py`,
`blockscaled_cluster_epilogue_loop` (the `cluster_k > 1` records of the
block-scaled batch-invariant GEMM). Per output subtile the `C - 1` peer
CTAs of the cluster ship their partial accumulator fragments into the
owner CTA's mailbox with `_store_remote_v4`
(`st.async.shared::cluster.mbarrier::complete_tx::bytes.v4.b32`), whose
completion lands on the owner's `reduce_mbar + s` (count 1, armed by the
owner's elected lane with `(C - 1) * slot_elems * 4` bytes). The owner
then waited on that barrier with `cute.arch.mbarrier_wait(mbar, 0)` and
folded the mailbox slots into its registers.

`mbarrier.try_wait` without a scope qualifier is `.acquire.cta`. In the
PTX memory model a CTA-scope acquire does not synchronize with writes
that complete at cluster scope (the peers' `st.async`, which complete
the transaction count of a barrier in another CTA's shared memory), so
the fold may read mailbox slots before the peers' fragments are visible.
The result would be a wrong (or non-deterministic) split-K sum, which is
the one property this GEMM exists to guarantee.

**Change**: the wait becomes the repository's
`mbarrier_wait_acquire_cluster` from `flashinfer/cute_dsl/utils.py` (a
relaxed cluster-scope `try_wait.parity` loop followed by
`fence.acquire.sync_restrict::shared::cluster.cluster`), the idiom #8853
introduced for the other block-scaled split-K GEMMs and the cluster
reductions and that the `prims_ts` and `hc_sum` kernels already use for
the same hand-off. One import, one call; the phase stays the constant 0
(one tile per cluster).

**Observed behaviour.** Compile-checked for the in-cluster split record
(mxfp8 in, bf16 out, 128x128 1-CTA, `cluster_k=2`, two chunks) on
sm_100a: the kernel compiles and the generated IR shows the
`mbarrier.try_wait.parity` with `scope = cluster, order = relaxed` and
the `fence.sync_restrict` acquire in place of the CTA-scope wait. Not
run on hardware in this round. On current parts the CTA-scope wait has
been observed to work in practice for this pattern, which is why the
defect is latent; the fix makes the acquire architectural, and the
relaxed wait plus restricted fence costs less than an `.acquire.cluster`
wait would.

## 🔍 Related Issues

Same cluster-scope hand-off as #8853 (which fixed the other block-scaled
split-K GEMMs and the cluster reductions with this helper),
NVIDIA/TensorRT-LLM#21843, tokenspeed#3261 and
NVIDIA/cudnn-frontend#2296.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [ ] Tests have been added or updated as needed. (No new test: the
existing batch-invariant GEMM tests cover the `cluster_k > 1` records.)
- [ ] All tests are passing (`unittest`, etc.). (Not yet run on CI; the
kernel compiles with the change.)
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/gemm/test_batch_invariant_mm_mxfp8.py`,
`tests/gemm/test_batch_invariant_mm_mxfp8_mxfp4.py`

## Reviewer Notes

`mbarrier_wait_acquire_cluster` needs the
`cutlass.experimental.primitives` namespace (CuTe DSL 4.7 or newer), the
same floor the other users of the helper already impose.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved coordination in batched block-scaled matrix multiplication
across GPU clusters. This helps ensure computation results are ready
when needed, supporting more reliable operations. The change is limited
to this operation and does not alter its public interface or add
user-facing controls.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Signed-off-by: Bastian Hagedorn <bhagedorn@nvidia.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [159c510](https://github.com/flashinfer-ai/flashinfer/commit/159c510c432396dfa4796a85790ec6b794910e9a)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-01T21:28:09Z
- **提交信息**: test: add batch-composition and prefix-cache-tail cases to the FA2 batch-invariance tests (#8569)

## 📌 Description

`tests/attention/test_batch_invariant_fa2.py` only checks that a
request's output is unchanged when the batch is *truncated*; nothing
asserts bitwise batch invariance when a request shares a batch with
mates of a different shape, which is the case serving engines (vLLM
batch-invariant mode, SGLang radix cache) actually hit. This PR adds
three parametrised tests (22 cases, fp16, 32 q heads / 8 kv heads,
head_dim 128, page 16) that compare `o` and `lse` with `torch.equal`
against the same request run alone.

`test_batch_decode_tensor_cores_batch_composition` (4 cases): a
3000-token tensor-core decode request alone vs batched with 16 short or
16 long mates, under `disable_split_kv=True` or `fixed_split_size=2048`.
All pass on main.

`test_batch_prefill_tensor_cores_batch_composition` (6 cases): a
37-token causal FA2 prefill over 3000 KV alone vs with decode-like mates
(qo 1), mid mates (qo 64) or long prefill mates (qo 1500), under
`disable_split_kv=True` and under vLLM's batch-invariant flags
(`fixed_split_size=4096, disable_split_kv=True`). Mid and long mates
pass; decode-like mates are a strict xfail because FA2 picks
`cta_tile_q` from the batch-average packed query length (#2424), which
#2830's `fixed_cta_tile_q` is meant to fix.

`test_batch_prefill_tensor_cores_prefix_cache_tail` (12 cases): a cold
prefill of L tokens vs a tail-only query of t rows against the same
L-long KV, the radix-cache-hit pattern from SGLang #46351. Tails 1, 4
and 16 change the tile and are strict xfails (#2424). Tails 37 and 200
keep the 128 tile but are a non-strict xfail: on B200 the tail is
bit-exact whenever `L - t` is a multiple of 128 (36/36 probed
configurations across fp16/bf16, group size 1 and 4, three seeds) and
otherwise shows a one-fp32-ulp `lse` difference and a few output rows
flipping one ulp, data dependent. Two aligned-prefix cases, (1024, 256)
and (3700, 116), are asserted bit-exact and pass. The misaligned-prefix
drift is not covered by #2830 and is left as a non-strict xfail so it is
recorded without blocking CI; I will file it separately once the kv-loop
bound in `prefill.cuh` is confirmed as the cause.

## 🔍 Related Issues

Refs #7937, #2424, #2830. Refs sgl-project/sglang#46351.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).

`pytest tests/attention/test_batch_invariant_fa2.py` on B200 (CUDA
13.0): 2026 passed, 10 xfailed, 2 xpassed (the two `tail_len=37`
non-strict cases, which happen to be bit-exact with seed 0). The new
cases alone: 10 passed, 10 xfailed, 2 xpassed. Not run on
SM80/SM90/SM120; the aligned-prefix assertions and the strictness of the
tile-rule xfails are verified on B200 only.

## Reviewer Notes

The strict xfails are intentional: once #2830 lands and vLLM passes
`fixed_cta_tile_q`, they should turn into assertions. If a non-Blackwell
CI lane reports an XPASS on a strict case, flipping it to `strict=False`
is the right first move rather than loosening the comparison.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [71a3482](https://github.com/flashinfer-ai/flashinfer/commit/71a348207ccee34e4a0e7d65134227885e3843ac)

- **作者**: Brian K. Ryu
- **时间**: 2026-12-01T21:04:57Z
- **提交信息**: feat(batch_invariant): MXFP8-activation MoE backends for the unified MoELayer (MXFP8 x MXFP8 and MXFP4 x MXFP8; SM100 / SM103 / SM107) (#10175)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

The next MoE PR of the batch-invariant series, following #9283 (bf16),
#9406 (fp8 per-tensor) and #9901 (fp4): the two MXFP8-activation classes
of the unified `MoELayer`, in two parts that share one MX op, one MX
epilogue block and the unified grouped and swapped bodies.

* **Part 1, MXFP8 x MXFP8**: `BatchInvariantFp8BlockConfig()`, the
backend for the fp8 formats with block scales, grouped as
`TrtllmFp8BlockConfig` groups them (`backend_key =
"batch_invariant_fp8_block"`; the `QuantConfig` pair selects the
classes). This PR serves the MXFP8 pair, the classes `moe.mxfp8.<act>`;
the fp8 block-scale (DeepSeek-style) pair follows in the next PR on the
same config.
* **Part 2, MXFP4 x MXFP8**: the third pair of #9901's
`BatchInvariantFp4Config`, under `QuantConfig(weight=MXFP4,
activation=MXFP8)` as `TrtllmFp4Config` serves it: the classes
`moe.mxfp4w8a.<act>`, on the fp4 backend's runner and weight preparation
and on part 1's MX op at the mixed instruction class. `quant` must be
named for this pair (`quant=None` stays NVFP4 x NVFP4).

Both backends are named explicitly through `BackendOptions` and are
never default candidates; a pair they do not serve is refused with
`BatchInvariantUnsupportedError` naming the served pairs. The receipts
are `fingerprint("fused_moe_mxfp8", ...)` and
`fingerprint("fused_moe_mxfp4w8a", ...)` with `H=, I=, top_k=,
num_experts=, method=, act=, n_group=, topk_group=, arch=`, each
applying the class's complete shape rule and the runners' routing-term
rule. The Python requirement is main's (3.11).

```python
from flashinfer.fused_moe import (BackendOptions, BatchInvariantFp8BlockConfig, ExpertConfig, MoEActivationPack, MoEConfig,
                                  MoELayer, MoEWeightPack, QuantConfig, QuantFormat, RoutingConfig, SwiGLU)
from flashinfer.fused_moe.api import RoutingInputMode, RoutingMethodType

quant = QuantConfig(weight=QuantFormat.MXFP8, activation=QuantFormat.MXFP8)      # part 2: weight=MXFP4, activation=MXFP8 with BatchInvariantFp4Config()
cfg = MoEConfig(routing=RoutingConfig(num_experts=E, top_k=k, method=RoutingMethodType.Renormalize), quant=quant,
                experts=ExpertConfig(intermediate_size=I), activation=SwiGLU(), backend=BackendOptions((BatchInvariantFp8BlockConfig(),)))
layer = MoELayer(cfg)
weights = MoEWeightPack()
weights.prepare_for("batch_invariant_fp8_block", BatchInvariantFp8BlockConfig.prepare_weights(
    w1, w2, quant=quant, num_local_experts=E, hidden_size=H, intermediate_size=I, activation=SwiGLU()))   # experts quantized here, one at a time
xq, xsf = BatchInvariantFp8BlockConfig.prepare_activations(x, quant=quant)   # the canonical MXFP8 pack: e4m3 [T, H], UE8M0 [T, H / 32]
out = layer(MoEActivationPack(xq, xsf, routing_input_mode=RoutingInputMode.FromLogits, routing_logits=logits), weights)
```

**Contract.** Weights: `prepare_weights` takes the canonical `w1 [E, 2I,
H]` (rows `[up, gate]`; `[E, I, H]` ungated) and `w2 [E, H, I]`, bf16 or
a wider floating dtype, CPU-resident or on the device, and quantizes the
experts one at a time into the pack on `device` (the weights' by
default), so the peak memory beyond the inputs is the pack plus one
expert's temporaries; dimensions that disagree with the weights are
refused by name before any view is built; the view names its pair (and,
for part 2, its intermediate class), and a view without the keys or of
another pair is declined. `H` and `I` multiples of 32 (part 2 on SM100 /
SM103: of 128), the expert weight shapes unsplit by the dense class's
chunk rule, `1 <= top_k <= min(E, 16)`, `E <= 1024`; the output bf16
`[T, H]`; `T = 0` gives the empty output. Activation pack
(`MoEActivationPack`; anything else raises):

| `hidden_states_q` | `hidden_states_scale` | `per_token_scale` |
|---|---|---|
| e4m3 `[T, H]`, rows 16-byte aligned | the token-major UE8M0 scales
`[T, H / 32]` (uint8 or `float8_e8m0fnu`; part 2 also the e4m3-typed
carrier `TrtllmFp4Config.prepare_activations` gives it), 16-byte
aligned, taken as given; a swizzled or flattened buffer or rows of
another width are refused by name, never reshaped | none: the flag and a
pack scale are refused |

The 128x4 scale buffers the kernels read carry zero pad columns where a
row's scale columns are not a multiple of 4 (the quantizers write them;
the fused requantization's buffer is zero-filled before the launch);
every buffer the fused epilogue writes is capacity-checked against the
padded-row bound before the kernel is fetched; a cached autotune winner
replays on either packing (the records' own packing is taken, a plan
they cannot read is recomputed: the same bits), pinned independently of
the part's ranking.

**CUDA graphs.** The whole layer forward captures in a CUDA graph in
every form the dispatcher picks (the decode form with the in-kernel
plan, the gather and box forms, the grouped records on both packings,
the fused requantization), replays the eager bits, and two replays
agree. The constants the kernels read are host-built outside a capture
and keyed by the indexed device; a constant first met inside a capture
is a fill of that capture alone, never cached, so a runner first used
inside a capture gives the eager bits with the module caches empty
afterwards. A tuned tactic captured in a graph replays unchanged while
the layer serves another pack form eagerly; the capture tests count the
graph's fill launches.

**Attribution.** The kernels took optimisation ideas from the package's
other MoE backends, each adopted as a placement of the class's dataflow:
the swapped-AB decode records and the two-atom stage (Prims-TS,
TRTLLM-Gen), the fused requantization of the intermediate (Prims-TS,
TRTLLM-Gen's block-fp8 contract; for part 2 TRTLLM-Gen's MXFP4 x MXFP8
path and the CUTLASS / cuDNN Frost backends), the padded-atom packing
and the in-GEMM row gather (TRTLLM-Gen), the decode form with the
in-kernel plan (Frost low-latency), the PDL placement and tile bound
(Prims-TS, TRTLLM-Gen). The design-notes comments above the two configs
in `flashinfer/fused_moe/api.py` record the same.

### Performance

Every existing backend of the pair in the unified `MoELayer` on the same
canonical MXFP8 pack, pre-routed and from logits, untuned (the first
pick) and autotuned (after one `autotune(True)` pass at the batch size);
Qwen3-30B, Qwen3-235B, Mixtral 8x7B, DeepSeek-V3 and Nemotron-3 30B at T
= 1 to 16384; cold L2, exclusive GPU, CUDA-graph replay with CUPTI
kernel spans at decode. Ratio = fastest existing backend of the cell /
the batch-invariant class (> 1: ours faster), geomean per regime over 15
decode, 15 mid and 10 prefill cells, on Rubin NVL4 (sm_107) and on a
B200 (sm_100). The per-shape tables with absolute times are in the
author's appendix.

**Part 1 (MXFP8 x MXFP8)**, at the MXFP8 branch head fc9031492 (no
kernel body of this class changed since). The winner is TRTLLM-Gen's
fp8-block runner in every Rubin cell. The class is slower at decode; it
is faster at prefill on Rubin. On the B200 the winner is CuTe-DSL
untuned pre-routed, TRTLLM-Gen's fp8-block runner from logits and
prims-TS once autotuned. The class is slower in every other B200 regime
and mode, level at mid (64..1024) untuned, from logits.

| regime | Rubin untuned, pre-routed | Rubin untuned, from logits |
Rubin autotuned, pre-routed | Rubin autotuned, from logits |
|---|---|---|---|---|
| decode (T <= 16) | 0.91 | 0.84 | 0.89 | 0.81 |
| mid (64..1024) | 0.98 | 1.07 | 0.94 | 0.91 |
| prefill (>= 4096) | 1.06 | 1.20 | 1.02 | 1.06 |
| all | 0.97 | 1.01 | 0.94 | 0.91 |

| regime | B200 untuned, pre-routed | B200 untuned, from logits | B200
autotuned, pre-routed | B200 autotuned, from logits |
|---|---|---|---|---|
| decode (T <= 16) | 0.93 | 0.90 | 0.92 | 0.83 |
| mid (64..1024) | 0.91 | 1.00 | 0.89 | 0.87 |
| prefill (>= 4096) | 0.90 | 0.91 | 0.79 | 0.86 |
| all | 0.91 (40) | 0.94 (40) | 0.88 (40) | 0.85 (40) |

**Part 2 (MXFP4 x MXFP8)**, at the campaign head 478cff2ab (since then
only the scatter kernel changed to part 1's, the same bytes). The winner
is TRTLLM-Gen's fp4 runner in most Rubin cells (Frost low-latency in the
autotuned decode cells). The class is slower at decode and in the
autotuned mid regime; it is faster at prefill on Rubin. On the B200 the
winner is CuTe-DSL untuned pre-routed, TRTLLM-Gen's fp4 runner from
logits and prims-TS once autotuned. The class is slower in every B200
regime and mode.

| regime | Rubin untuned, pre-routed | Rubin untuned, from logits |
Rubin autotuned, pre-routed | Rubin autotuned, from logits |
|---|---|---|---|---|
| decode (T <= 16) | 0.79 | 0.71 | 0.66 (4 cells) | 0.70 |
| mid (64..1024) | 1.02 | 1.04 | 0.89 (3) | 0.90 |
| prefill (>= 4096) | 1.07 | 1.14 | 1.02 (2) | 1.02 |
| all | 0.94 | 0.92 | 0.80 (9) | 0.84 |

| regime | B200 untuned, pre-routed | B200 untuned, from logits | B200
autotuned, pre-routed | B200 autotuned, from logits |
|---|---|---|---|---|
| decode (T <= 16) | 0.80 | 0.76 | 0.76 | 0.68 |
| mid (64..1024) | 0.86 | 0.96 | 0.79 | 0.75 |
| prefill (>= 4096) | 0.87 | 0.86 | 0.75 | 0.86 |
| all | 0.84 (40) | 0.86 (40) | 0.77 (40) | 0.75 (40) |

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

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`

`tests/moe/test_unified_moe_batch_invariant_mxfp8.py
tests/moe/test_unified_moe_batch_invariant_mxfp4w8a.py
tests/moe/test_unified_moe_batch_invariant_fp4.py
tests/moe/test_unified_moe_batch_invariant.py
tests/moe/test_unified_moe_batch_invariant_fp8.py
tests/moe/test_unified_moe_pack_contract.py
tests/moe/test_unified_moe_cutlass.py
tests/batch_invariant/test_moe_mxfp8_lean.py
tests/batch_invariant/test_moe_mxfp4w8a_lean.py
tests/gemm/test_batch_invariant_mm_mxfp8.py
tests/cpu/gemm/test_batch_invariant_jit_cache.py
tests/cpu/moe/test_unified_moe_activation_matrix.py`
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
* Added batch-invariant MoE support for MXFP8 weights and activations,
and for mixed MXFP4 weights with MXFP8 activations on supported
hardware.
* Added optional row masking for MX quantization; masked rows receive
zero scale bytes.
* Added aligned and dual routing plans, with padded and swapped
execution options.
* Added fused MXFP8 output quantization and an FP8-block batch-invariant
backend.
* **Documentation**
* Expanded guidance on supported format pairs, architecture behavior,
input constraints, and stress-test coverage.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [070653a](https://github.com/flashinfer-ai/flashinfer/commit/070653af92084e3d4cdfa180f4ca31875eaa6ec4)

- **作者**: Feanor
- **时间**: 2026-12-01T20:45:21Z
- **提交信息**: [Bugfix][SM120] Validate SM12x CUTLASS FP8 groupwise and blockscaled GEMM alignment (#9642)

<!-- .github/pull_request_template.md -->

## 📌 Description

On SM120/SM121 (SM12x), the CUTLASS FP8 groupwise and blockscaled GEMM
kernels require supported scale granularities (`(1, 128, 128)` or `(128,
128, 128)`) and problem dimensions aligned to the scale tile (`M % m_g
== 0` and `N % n_g == 0`). Unaligned shapes on SM12x CUTLASS could
silently miscompute or fail unclearly downstream.

This PR adds explicit validation scoped specifically to the SM12x
CUTLASS requirement check:
- Enforce `scale_granularity_mnk in ((1, 128, 128), (128, 128, 128))`,
`M % m_g == 0`, and `N % n_g == 0` inside
`_cutlass_gemm_fp8_nt_groupwise_requirement` when
`is_sm12x_supported(a.device)` is true, shared across
`gemm_fp8_nt_groupwise` and `gemm_fp8_nt_blockscaled` via
`_check_gemm_fp8_nt_blockscaled_problem_size`.
- Preserve existing behavior for SM100/SM103/SM107, `batch_invariant`,
and non-CUTLASS backends (`trtllm`, `cute-dsl`, `cutile`).
- Document SM120/SM121 CUTLASS alignment constraints in
`gemm_fp8_nt_groupwise` and `gemm_fp8_nt_blockscaled` docstrings.
- Expand `tests/gemm/test_groupwise_scaled_gemm_fp8.py`:
- Verify both early `ValueError` and `skip_check=True` `RuntimeError`
(matching `sm120` from #7421) in
`test_fp8_groupwise_gemm_sm12x_unsupported_shape_raises`.
- Verify unaligned `M` and `N` in
`test_fp8_blockscale_gemm_sm12x_unsupported_shape_raises`.
- Expand `test_fp8_sm12x_cutlass_alignment_requirement` for invalid
granularities and add `test_fp8_sm12x_cutile_allows_unaligned_n`.

## 🔍 Related Issues

Fixes #9555, #9556

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (`ruff check` and `ruff format --check`
verified on all modified files.)

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- Verified on B200 (SM100) + simulated SM12x: `pytest
tests/gemm/test_groupwise_scaled_gemm_fp8.py -k
"test_fp8_groupwise_gemm_sm12x or test_fp8_blockscale_gemm_sm12x or
test_fp8_sm12x_ or test_fp8_groupwise_gemm_trtllm_k_requirement or
(test_fp8_blockscale_gemm and 128-128-128) or (test_fp8_groupwise_gemm
and 128-128-128 and cutlass)" -v` -> 17 passed, 6 skipped (SM12x-only
hardware tests skipped on B200 SM100), 4163 deselected.
- Verified on B200 (SM100): `pytest
tests/gemm/test_batch_invariant_gemm_fp8_blockscale.py -k "not
whole_space and not config_agreement" -v` -> 39 passed, 1 skipped
(`test_entry_follows_the_operands_device` skipped on single GPU), 6
deselected.
- Note: Native SM120 runtime tests were skipped on B200 and still
require SM12x hardware CI.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/gemm/test_groupwise_scaled_gemm_fp8.py
tests/gemm/test_batch_invariant_gemm_fp8_blockscale.py`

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

- Scoped exclusively to `is_sm12x_supported(a.device)` on the CUTLASS
requirement path (`_cutlass_gemm_fp8_nt_groupwise_requirement`), tested
locally on B200 (SM100) + mocked SM12x; SM12x runtime tests still need
CI on SM120 hardware.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* SM12x CUTLASS groupwise FP8 GEMM now rejects unsupported scale
granularities and requires N to be divisible by 128. M must also be
divisible by 128 when using `(128, 128, 128)` scale granularity; partial
M remains supported with `(1, 128, 128)`.
* SM12x blockscaled FP8 GEMM now rejects M or N dimensions that are not
divisible by 128.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: zhaoye <772971548@qq.com>
Signed-off-by: zhaoye <yzhao04@iquestlab.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: zhaoye <yzhao04@iquestlab.com>

### [1b56f38](https://github.com/flashinfer-ai/flashinfer/commit/1b56f38de45e69cf9924593897259f1ef7b1905b)

- **作者**: Runguo Li
- **时间**: 2026-12-01T20:45:02Z
- **提交信息**: fix(gemm): read tinygemm bias after the PDL wait (#9145)

<!-- .github/pull_request_template.md -->

## 📌 Description

When PDL is enabled, only the activation-loader warps in the tinygemm
kernels wait for the preceding grid. The compute/epilogue warps read
`bias` before that wait, so a bias produced by the immediately preceding
kernel can be consumed stale.

This change performs the per-thread PDL wait before every bias read in:

- the reference `mma.sync` kernel in `csrc/tinygemm2.cu`;
- the SM100/SM103/SM107 kernel in `csrc/tinygemm2_sm100.cu`;
- the 9 generated tcgen05 and 21 generated SM90 wgmma PDL+bias programs
selected by the existing router.

Weight TMA remains ahead of the wait because weights are static
operands, matching the existing PDL contract. The generated PDL+bias
programs and their bindings use unrestricted output and bias pointers so
ptxas emits a coherent bias load. The SM100 reference kernel uses the
same pointer signature across its launch modes.

## 🔍 Related Issues

Fixes #8710.

Follow-up to the same read-before-wait class fixed in #7591 and #7288.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method; this validation used `uvx pre-commit`).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] Targeted GPU tests on the updated head are pending.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
      Suggested target: `tests/gemm/test_mm_bf16.py`

The regression uses the existing `late_store` producer to trigger the
dependent launch, zeros the first 32 bias bits, then writes their
original value after the dependent kernel is eligible to start. It
covers `tinygemm2_sm100` and a generated tcgen05 PDL program through the
public `mm_bf16(..., backend="tinygemm")` API.

### Earlier B200 validation (before the follow-up below)

Environment: NVIDIA B200 (SM100), PyTorch `2.14.1+cu130`, CUDA Toolkit
`13.0`.

```text
python -m pytest -q tests/gemm/test_mm_bf16.py
48 passed, 3 skipped, 2735 warnings in 110.49s
```

Direct before/after probe using the same late-store producer (`unequal`
is element count versus the non-PDL result):

| shape (m,n,k) | selected path | before | after |
|---|---:|---:|---:|
| 8x768x7168 | tinygemm2_sm100 | 0 | 0 |
| 28x2048x3072 | generated tcgen05 PDL | 32 | 0 |
| 1x4096x4096 | tinygemm2_sm100 | 2 | 0 |

Representative base failure through the new regression: `2 / 4096`
elements differed, with absolute difference `0.6875` at `(0, 0)` and
relative difference `0.04833984375`. The affected columns are fed by the
two BF16 bias entries being produced late.

`uvx pre-commit run --all-files` passes.

## 🔬 Experimental Track

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.

## Reviewer Notes

The follow-up incorporates the Blackwell instruction-scheduling feedback
and
merges upstream main, including the upstream relocation of the shared
PDL test helper.

With CUDA 13.2 on Yokota, I compiled and disassembled the 30 updated
generated
kernels: 9 tcgen05 kernels for each of `sm_100a` and `sm_103a`, and 21
wgmma
kernels for `sm_90a`. In all 39 kernel/architecture pairs, the bias
loads use
`LDG.E.U16` and appear after the corresponding `ACQBULK` in SASS. For
example,
the control build of the `00dda32c` variant on `sm_100a` emits
`LDG.E.U16.CONSTANT` at `0x6030` before the epilogue wait at `0x60f0`.
The
follow-up emits the wait at `0x6080` and the coherent load at `0x60b0`.

The reference kernels also compiled for `sm_90a`, `sm_120a`, `sm_100a`,
and
`sm_103a` as applicable. The updated head still needs the
dependent-launch
runtime regression on Hopper and B200/B300 hardware.

This is an AI-assisted change (OpenAI Codex).

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Bias reads in TinyGEMM operations using programmatic dependent launch
now wait for dependent work to complete, improving result reliability.
* **Tests**
* Added BF16 matrix multiplication regression coverage for three input
shapes, verifying results when bias updates are delayed under
programmatic dependent launch.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: RunguoLi <li19107254665@gmail.com>

### [e7f17d0](https://github.com/flashinfer-ai/flashinfer/commit/e7f17d09a50d1392e97095f7c3c88fc4ce5f5de7)

- **作者**: Thomas
- **时间**: 2026-12-01T20:41:43Z
- **提交信息**: fix(cute-dsl): order SM120 Sage K/V reads before TMA refill (#9868)

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

### 1. What this fixes

SM120 Sage attention with `backend="cute_dsl"` could produce different
BF16 outputs for identical inputs when a pooling kernel ran concurrently
on another CUDA stream using its own input and output buffers. With the
same inputs and concurrent pooling workload, `backend="cake"` produced
bitwise-identical outputs.

### 2. Root cause

K and V each reuse a single shared-memory stage. Consumer warps read the
current tile with `ldmatrix`, then each warp’s lane 0 signals the empty
barrier. Once all warps report, the producer can refill the same address
with TMA. The original handoff left the generic-proxy reads unordered
with respect to the next async-proxy write, allowing TMA to overwrite
the stage while reads were still outstanding.

### 3. Fix

Add two operations immediately before both K and V `consumer_release()`
calls.

- `cute.arch.fence_view_async_shared()` orders the old tile reads before
the next TMA write through the existing release/acquire handoff.
- `cute.arch.sync_warp()` ensures every lane has executed the fence
before lane 0 signals that the stage can be reused.

### 4. Minimal reproducer

<details>
<summary>repro_sm120_sage_kv_reuse.py</summary>

Save the script below and run it on an SM120 GPU. For the Cake control,
change `backend="cute_dsl"` to `backend="cake"`.

```bash
env -u CUDA_LAUNCH_BLOCKING CUDA_VISIBLE_DEVICES=0 \
  python repro_sm120_sage_kv_reuse.py
```

```python
#!/usr/bin/env python3
# SPDX-License-Identifier: Apache-2.0
"""Reproduce SM120 CuTe Sage output differences under concurrent pooling."""

import os

import torch
import triton
import triton.language as tl

SEQ_LEN, HEADS, HEAD_DIM = 101_568, 2, 128
TILE, KV_PER_QUERY, POOL_TILE = 64, 64, 16
POOL_LAUNCHES, TRIALS = 64, 12
SCALE = HEAD_DIM**-0.5
POOL_SCALE = SCALE * 1.4426950408889634


# SGLang sub-block pooling specialized for batch one and full 16-token cells.
@triton.jit
def _pool_kernel(x, y, tile: tl.constexpr, dim: tl.constexpr, scale):
    cell, head = tl.program_id(0), tl.program_id(1)
    tokens = cell.to(tl.int64) * tile + tl.arange(0, tile)
    channels = tl.arange(0, dim)
    offsets = (tokens[:, None] * tl.num_programs(1) + head) * dim + channels[None, :]
    values = tl.load(x + offsets).to(tl.float32)
    avg = (tl.sum(values, axis=0) / tile) * scale
    tl.store(
        y + (head * tl.num_programs(0) + cell) * dim + channels,
        avg.to(tl.bfloat16),
    )


@torch.inference_mode()
def main() -> int:
    if not torch.cuda.is_available() or torch.cuda.get_device_capability(0) != (12, 0):
        raise SystemExit("Select an SM120 GPU via CUDA_VISIBLE_DEVICES.")
    if os.environ.get("CUDA_LAUNCH_BLOCKING") == "1":
        raise SystemExit("Unset CUDA_LAUNCH_BLOCKING to allow stream overlap.")
    torch.cuda.set_device(0)
    os.environ.update(
        CUTE_DSL_DISABLE_FILE_CACHING="True", FLASH_ATTENTION_CUTE_DSL_CACHE_ENABLED="0"
    )

    from flashinfer.cute_dsl.sparse.bsa_attn_sm120 import bsa_attn_sm120_blk64_sage_fwd
    from flashinfer.cute_dsl.sparse.bsa_utils.sage_quant_sm120 import (
        quantize_sage_qkv_sm120,
    )

    # Quantize once and reuse the same tensors and sparse routes every run.
    rng = torch.Generator(device="cpu").manual_seed(42)
    shape = (1, SEQ_LEN, HEADS, HEAD_DIM)
    q, k, v, pool_input = (
        torch.randn(shape, generator=rng, dtype=torch.bfloat16, device="cpu").cuda()
        for _ in range(4)
    )
    qkv = quantize_sage_qkv_sm120(*(t.transpose(1, 2).contiguous() for t in (q, k, v)))
    del q, k, v
    blocks = SEQ_LEN // TILE
    starts = torch.arange(blocks, dtype=torch.int32, device="cpu") * KV_PER_QUERY
    offsets = torch.arange(KV_PER_QUERY, dtype=torch.int32, device="cpu")
    routes = ((starts[:, None] + offsets) % blocks).sort(dim=-1).values.cuda()
    indices = routes.expand(1, HEADS, -1, -1).contiguous()
    counts = torch.full(
        (1, HEADS, blocks), KV_PER_QUERY, dtype=torch.int32, device="cuda"
    )
    sizes = torch.full((blocks,), TILE, dtype=torch.int32, device="cuda")

    # Pooling uses its own input and output buffers on a separate stream.
    out = torch.empty(
        (1, HEADS, SEQ_LEN, HEAD_DIM), device="cuda", dtype=torch.bfloat16
    )
    pool_grid = (SEQ_LEN // POOL_TILE, HEADS)
    pool_out = torch.empty(
        (HEADS, pool_grid[0], HEAD_DIM), device="cuda", dtype=torch.bfloat16
    )
    pool_args = (pool_input, pool_out, POOL_TILE, HEAD_DIM, POOL_SCALE)
    sage_stream, pool_stream = torch.cuda.Stream(), torch.cuda.Stream()

    def run():
        out.fill_(float("nan"))
        ready = torch.cuda.current_stream().record_event()
        sage_stream.wait_event(ready)
        pool_stream.wait_event(ready)
        with torch.cuda.stream(sage_stream):
            bsa_attn_sm120_blk64_sage_fwd(
                *qkv,
                indices,
                KV_PER_QUERY,
                block_sizes=sizes,
                q2k_block_nums=counts,
                softmax_scale=SCALE,
                out=out,
                backend="cute_dsl",
            )
        with torch.cuda.stream(pool_stream):
            for _ in range(POOL_LAUNCHES):
                _pool_kernel[pool_grid](*pool_args, num_warps=1)
        torch.cuda.synchronize()
        if not torch.isfinite(out).all().item():
            raise RuntimeError("Sage output contains non-finite values.")
        return out.view(torch.int16)

    run()  # Warm up both JIT kernels.
    first = run().clone()
    for trial in range(2, TRIALS + 1):
        bits = run()
        if not torch.equal(first, bits):
            changed = (first != bits).sum().item()
            print(
                f"REPRODUCED: trials 1 and {trial} differ at {changed} BF16 elements."
            )
            return 1
    print(f"No bitwise mismatch observed in {TRIALS} trials.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

</details>



<!--  ## 🔍 Related Issues -->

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

- [ ] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/...`



### 1. Validation

Tested on an NVIDIA RTX PRO 5000 72GB Blackwell.

1. **Reproducer.** Before the fix, `cute_dsl` produced 98,374 differing
BF16 elements between trials 1 and 2. After the fix, both 12-trial runs
completed without a bitwise mismatch. The `cake` control showed no
mismatch in 12 trials before the fix or in either 12-trial run
afterward.
2. **Tests.** All 34 tests in
`tests/attention/test_vsa_block_sparse_sm120_sage.py` passed, including
the four numerical accuracy cases against the FP32 PyTorch reference.
3. **Performance.** No slowdown was observed for the measured `cute_dsl`
workload. Median GPU time went from **1195.89 µs to 1172.39 µs** for
batch size 1, 2 heads, sequence length 101,568, head dimension 128, and
64 selected KV blocks per query tile.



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

* **Bug Fixes**
* Improved synchronization in sparse attention operations using INT8 and
FP8, supporting more reliable execution.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [60bd044](https://github.com/flashinfer-ai/flashinfer/commit/60bd0445261e9df43f673f1accbb39152a5125da)

- **作者**: Brandon Zhang
- **时间**: 2026-12-01T20:37:42Z
- **提交信息**: perf(gemm): specialized SM90 decode-M backend for `fp8_blockscale_gemm_sm90` (#9583)

## What this PR does

`fp8_blockscale_gemm_sm90` in its BF16-activation / FP8-weight /
128x128-block-scale form is the dense fp8 blockwise GEMM that vLLM-style
DeepSeek-class serves dispatch for every decode-step projection
(q/b-proj,
qkv-a, o-proj). At decode token counts (M <= 24) the stock route leaves
much of the achievable device time on the table.

This PR adds an agent-generated SM90 kernel for exactly that decode-M
class, behind an explicit `"specialized"` backend: the 1x128
per-token-group activation quantization (amax/448 convention, matching
the
stock route's internal quantization) is fused into the kernel, weights
and
their `(ceil(N/128), K/128)` float32 block-scale grid are consumed as
passed, bf16 out. Device code and the per-class launch heuristic are
carried verbatim from the measured artifact.

It also adds `flashinfer.gemm.fp8_blockscale_gemm`, an arch-neutral
generalized front for the fused-quantization FP8 block-scale GEMM
contract,
so the op family stops being reachable only through an arch-suffixed
name
(details and the facade-taxonomy rationale below).

**Measured result (H200, 12 captured decode-M serve rows, weighted by
captured dispatch counts, vs the FlashInfer 0.7.4 release, COLD-STATE
instrument — see "Measurement instrument" below):**

- **CUPTI device time, cold state: 1.52x weighted, faster on 12 of 12
  rows (1.20x-2.07x per row)** — the kernel-time claim of this PR,
  re-measured at the current revision (which carries the review-driven
  correctness fixes; the FP32 split-K partials account for the small
  delta vs the previously posted 1.58x).
- Under the warm-state instrument the same lens reads 1.68x weighted;
  the difference is a measured property of the instrument, not of the
  kernel, and is disclosed below.

## Measurement instrument (and why the headline is the cold number)

The original measurements ran a 300-iteration loop with a singleton
weight
(4 rotating activation pools), which keeps the weight resident in H200's
50 MiB L2 for both arms — a state production decode does not provide
(serving flushes L2 between uses of any one weight). This package was
HELD
on that finding, a cold-state instrument was built (both operands pooled
so the per-row working set is many multiples of L2,
`cudaCtxResetPersistingL2Cache` between timing windows), and the margins
were re-measured under both states with a median-of-repetitions protocol
(6 independent timing repetitions per arm per state, arm order rotated,
cache reset between repetitions; adopted after single-window medians
were
found to sample persistent bimodal timing states — next section).

- Cold state (quotable): **1.52x weighted vs FI 0.7.4, 12/12 rows**
  (re-measured at the current revision; the pre-fix revision read 1.58x
  under the same instrument, and the fix's FP32 split-K partials are the
  delta).
- Warm state (disclosed, non-headline): 1.68x weighted; the ~10%
  warm-vs-cold delta is the L2-resident-weight effect in the
  incumbent-favoring direction being removed. (At the pre-fix revision
  this instrument read 1.72x, reproducing the originally recorded 1.73x
  within 0.4% — the instrument cross-check of record.)
- Earlier figures measured only under the warm instrument at the pre-fix
  revision, reported as context, not claims: CUDA-graph replay through
  the public API 1.56x weighted (12/12), eager public-API ~1.1-1.3x
  (node-variable, host-dominated at these sizes, disclosed for
  completeness).

### Timing-state disclosure (mechanism unexplained)

Characterization of this chassis found that single 300-iteration timing
windows of these kernels (all arms: this kernel, both FlashInfer builds,
and DeepGEMM) sample persistent BIMODAL timing states: a whole window
occasionally lands ~20-25% from its typical level and stays there for
longer than 600 iterations, with SM/memory clocks pinned throughout. The
mechanism is not explained by this package; it is disclosed because it
bounds what any single-window measurement of this kernel class can
claim.
The median-of-repetitions protocol above is the mitigation: per-row
margins are medians across 6 independent windows, and per-row level
decompositions (typical level, best level, observation counts) are in
the
evidence record. Under the cold instrument at the device lens, every
per-row margin table below additionally holds at the CONSERVATIVE CORNER
(incumbent's best observed level vs this kernel's typical level): >=
1.20
on every row.

## Backend selection (the #5667 semantics)

`fp8_blockscale_gemm_sm90` gains a keyword-only
`backend=("auto", "specialized", "deepgemm")`, default **"auto"**. The
incumbent route is named by its implementation nature — the entry's
original DeepGEMM-backed JIT kernels — so "auto" is purely a router over
named backends and carries no behavior of its own:

- `"auto"` is the stock route, except that it routes to the specialized
  kernel **only on the packaged allowlist**
  (`flashinfer/fp8bs_gemm_decodem_sm90_dispatch.json`: the BF16-act /
  FP8-weight / per-block-scale form at `1 <= M <= 24`, interpolated only
  within six measured (N, K) classes: (8192,1536), (2048,7168),
  (7168,2048), (2048,2048), (2624,6144), and (6144,2048)).
  Other (N, K) pairs retain the stock auto route; explicit specialized
  selection retains its separately tested kernel coverage.
- `"specialized"` selects the kernel explicitly; a call it cannot serve
  raises `NotImplementedError` with the refusal reason, also recorded in
  `flashinfer.gemm.fp8bs_decodem_sm90._fp8bs_decodem_stats()`
  (per-backend dispatch counters + a `fallback_reasons` census) — an
  explicitly selected backend never falls back; only `"auto"` routes
  around a refusal (to the DeepGEMM route).
- `"deepgemm"` pins the incumbent DeepGEMM-backed route: an explicitly
  selected backend is never silently swapped. Unknown names raise
  `ValueError`.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (read per call;
  shared by FlashInfer's specialized kernels) disables the kernel:
  `"auto"` keeps the stock route, explicit `"specialized"` raises.
- Guard order is GPU-free checks → layout guards → device guards; a JIT
  build failure is logged once and the call served by the stock route.
- Off-form calls are untouched: FP8-activation inputs with external
  scales, per-token (1x128) weight-scale granularity, BF16 weights,
  fp16 out, M > 24, non-SM90 — all exactly the stock path.

## Generalized entry: `flashinfer.gemm.fp8_blockscale_gemm`

`fp8_blockscale_gemm(..., backend=("auto" | "deepgemm" |
"specialized"))` is
the arch-neutral name for the op `fp8_blockscale_gemm_sm90` implements.
The front owns no kernels and renames nothing: the SM90 entry stays
exactly as it is and is called underneath (`"deepgemm"` pins its stock
DeepGEMM-backed route — the backend label names the implementation's
nature, never the architecture —
`"specialized"` the decode-M backend above with its own fallback and
kill-switch semantics, and `"auto"` its own auto routing). New
architecture
backends can join as plain strings without another arch-suffixed public
entry. An explicitly selected backend is never silently swapped.
GPU-free
dispatch tests cover the backend mapping and refusals.

**Why a new front rather than a home under an existing GEMM facade
(verified at source):** FlashInfer's dense-GEMM facades each own exactly
one quantization contract, and backends within a facade differ by
implementation, never by format:

- `mm_fp8` — pre-quantized FP8 operands with a per-tensor `alpha` scale
  (its backends differ in weight pre-processing layout, not in
  quantization format);
- `mm_mxfp8` — microscaling MXFP8: both operands pre-quantized e4m3 with
  UE8M0 (power-of-two) block-32 scales in swizzled layouts — its
  `a_descale`/`b_descale` parameters are uint8 e8m0 tensors and cannot
  even express this op's fp32 group-128 scale grids;
- `gemm_fp8_nt_blockscaled` / `gemm_fp8_nt_groupwise` — pre-quantized
FP8
  operands with caller-computed fp32 groupwise scale grids
  ((128,128,128) / (1,128,128) granularity);
- this op — a **fused-quantization W8A8-class contract**: the activation
  arrives UNQUANTIZED (BF16) and is quantized to FP8 with 1x128
  per-token-group fp32 scales inside the call, against an FP8 (or BF16)
  weight with 1x128 or 128x128 fp32 block scales.

No existing facade mixes quantization formats under one entry, so there
is
no precedent to put this fused-quant contract under `mm_mxfp8` (a
different scale dtype — fp32 vs e8m0 — a different group size — 128 vs
32 — and a different API boundary — unquantized vs pre-quantized
activations) or under the `gemm_fp8_nt_*` facades (pre-quantized inputs
with caller-computed grids). The front's non-SM90 error message points
callers at those facades explicitly as the different, pre-quantized
contract.

## Measured results (H200; baseline = FlashInfer 0.7.4 release; COLD
instrument, CUPTI device lens, median of 6 repetitions per arm)

Methodology: 12 rows captured from production DeepSeek-class and
GLM-class
vLLM serves (per-row dispatch counts are the weights); synthetic seeded
values on the captured shapes; every arm correctness-gated against an
fp32
reference of the contract before timing; **measurement boundaries
matched
per arm** — both FlashInfer arms' measured spans include their separate
1x128 activation-quantization kernel (their serve form; kernel-level
span
composition recorded per arm per row in the evidence record), this
kernel's span is its single fused kernel.

| row (M, N, K) | this PR, cold device (us) | 0.7.4 stock, cold device
(us) | vs stock | conservative corner |
|---|---|---|---|---|
| 1, 8192, 1536 | 4.93 | 7.48 | **1.52x** | 1.52 |
| 2, 2048, 7168 | 5.92 | 12.27 | **2.07x** | 2.07 |
| 2, 7168, 2048 | 5.36 | 7.75 | **1.45x** | 1.45 |
| 4, 2048, 2048 | 3.29 | 6.57 | **2.00x** | 2.00 |
| 8, 8192, 1536 | 5.15 | 7.54 | **1.46x** | 1.46 |
| 12, 2624, 6144 | 6.57 | 11.54 | **1.75x** | 1.76 |
| 16, 8192, 1536 | 5.71 | 7.65 | **1.34x** | 1.34 |
| 16, 7168, 2048 | 6.64 | 7.95 | **1.20x** | 1.20 |
| 24, 8192, 1536 | 5.91 | 8.73 | **1.48x** | 1.48 |
| 24, 2624, 6144 | 10.31 | 12.67 | **1.23x** | 1.23 |
| 24, 2048, 2048 | 3.87 | 6.88 | **1.78x** | 1.78 |
| 24, 6144, 2048 | 6.09 | 8.42 | **1.38x** | 1.38 |

Weighted geomean: **cold device 1.52x, 12/12 rows**. In the cold
repetition sets the per-arm levels were single-moded on these pairs, so
the typical-vs-typical, best-vs-best and conservative-corner margins
coincide per row (the full level matrices, including the warm-state ones
where levels do split, are in the evidence record). This tree's freshly
built stock route timed within ~2% of the 0.7.4 wheel per row warm and
matched its cold aggregate (1.53x) — both are in the evidence record.

Secondary lens, labeled, never mixed with the device numbers: the
CUDA-events wall lens (per-call event brackets, includes per-call host
work, measured at the pre-fix revision) reads 1.21x warm / 1.21x cold
vs 0.7.4 under the same
median-of-repetitions protocol — host overhead shared by both routes
dilutes the kernel-time margin at these sizes, consistent with the eager
observations above.

### Against DeepGEMM, both quantization boundaries stated (never
averaged)

DeepGEMM consumes pre-quantized fp8 activations; this kernel and the FI
stock route quantize activations internally. The two boundaries are
therefore reported separately, in role (cold instrument, device lens):

- **At the serve boundary** (what a serve actually pays per call:
external
  per-token-group quantization + GEMM, DeepGEMM driven exactly as vLLM
  drives it, quant module prebuilt): this kernel is **1.75x weighted
  faster (1.26x-2.80x, 12/12 rows)**. The mechanism is the external
quantization launch: at decode-M the separate quant kernels cost a large
  fraction of the GEMM itself, and this kernel fuses them. (Warm
  instrument: 1.93x — same direction, same disclosure as above.)
- **At DeepGEMM's native pre-quantized gemm-only boundary** (activation
  quantization excluded from DeepGEMM's timing but necessarily included
  in this kernel's — a boundary this kernel can never occupy): weighted
  1.27x cold, but **no superiority is claimed at this boundary**: two
  rows are at or below parity (0.96x at (24, 2624, 6144), 0.99x at
  (24, 8192, 1536)); the remaining ten rows this kernel wins by
  1.01-2.46x.

Sanity anchor: the 0.7.4 stock route trails DeepGEMM-at-gemm-only in the
same runs, independently reproducing the known FI-trails-DeepGEMM
finding
for this op class — the baselines behave as documented.

## A note on cache-policy instructions in the kernel

The kernel uses `createpolicy.fractional.L2::evict_last` /
`ld.global.L1::evict_last` on its weight loads. The instrument hold on
this package was raised precisely because such hints could, in
principle,
convert measurement-chassis L2 residency into margin that production
would
not see. That hypothesis was tested directly and is measured-false here:
under the cold instrument (working sets many multiples of L2, cache
reset
between windows) every per-row margin above survives, 12/12. The
instructions are retained as a legitimate technique; this paragraph
exists
so the choice and its validation are explicit rather than discovered.

## Value provenance (what is captured vs synthetic)

**Captured and carried into every measurement:** the 12 (M, N, K) shape
classes of the production serve captures and their per-row dispatch
counts
(the weights). **Synthetic:** activation and weight values (seeded
Gaussians) with serve-faithful quantization structure — the weight scale
grid is a real amax/448 per-128x128-block calibration of the generated
weights (not unit scales), and the in-kernel activation quantization
uses
the same amax/448, eps 1e-4 convention the reference defines. Both arms
always receive identical tensors; value-sensitive accuracy is covered by
the validation battery: fresh seeds, per-operand magnitude forms (A-x4,
payload-x4, SCALE-x4, A-x0.25, heavy-tail) and randomized pow2
scale-grid
cells, all gated against the fp32 reference with bitwise-deterministic
reruns.

## Design

- `csrc/fp8bs_gemm_decodem_sm90.cu` (+ `_hmma.cu`, `_mwg.cu`, `.h`): the
measured kernel verbatim — fused 1x128 activation quantization in shared
  memory, fp8 MMA (m16n8k32) and WGMMA paths with per-class launch
  selection (split-K, cluster and multi-warpgroup routes per captured
  class; banded general fallback), block scales applied at the K-block
  reduction. tvm-ffi DPS entry on the caller's current stream; no
  allocation in the hot path; CUDA-graph capturable after one eager
  warm-up (a cold capture raises with instructions).
- `flashinfer/gemm/fp8bs_decodem_sm90.py`: backend surface (allowlist
  loader, eligibility, stats, kill switch, try-dispatch).
- `flashinfer/gemm/gemm_base.py`: the keyword-only `backend` parameter
and
  the dispatch hook in `fp8_blockscale_gemm_sm90` (after its own
validation, so inconsistent inputs raise identically on every backend).
- `flashinfer/gemm/fp8_blockscale_front.py`: the generalized
  `fp8_blockscale_gemm` front (routing only, no kernels).
- `flashinfer/fp8bs_gemm_decodem_sm90_dispatch.json` (packaged
allowlist),
  `flashinfer/jit/gemm/fp8_blockscale.py` (JIT spec), pyproject package
  data, environment-variables doc entry.
- `tests/gemm/test_fp8bs_gemm_decodem_sm90.py`: reference parity on
  captured and band-interpolated shapes under `auto` and `specialized`,
  never-swapped stock, kill switch, off-band and scale-granularity
  fallback recording, `auto == specialized` bitwise, graph==eager.
- `tests/gemm/test_fp8_blockscale_gemm_front.py`: GPU-free front
  dispatch/structure tests (backend mapping, export surface, refusals).

## Verification

- Backend semantics asserted in-job (dispatch counters): auto routes on
  the allowlist; explicit `"specialized"` dispatches and equals `auto`
bitwise; explicit `"deepgemm"` never reaches the kernel; unknown raises;
off-band explicit `"specialized"` raises with the reason recorded (auto
serves the same call on the stock route); the kill switch keeps auto on
  stock with outputs gate-checked and makes explicit selection raise.
- The 0.7.4 stock arm ran the op on all 12 rows in a child process
(version and signature recorded; 0.7.4 has no `"specialized"` backend —
  this is a performance PR on an existing entry, not a capability PR),
  under both instruments and both lenses.
- Battery: every cell passed (fresh seeds + the five magnitude forms +
  randomized scale grids, both arms, fp32-reference gate,
  bitwise-deterministic), re-run in the cold-instrument jobs.
- CUDA graph: capture/replay bitwise equal to eager (warm-instrument-era
  check; the graph-replay timing is reported above as a warm-instrument
  figure).
- Device-lens span composition recorded per arm per row: both FlashInfer
  arms include their separate activation-quant kernel, DeepGEMM's serve
  form includes its two quant kernels, this kernel is a single fused
  kernel — measured-span parity is explicit, not assumed.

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
reviewers may adjust): `tests/gemm/test_fp8bs_gemm_decodem_sm90.py
tests/gemm/test_fp8_blockscale_gemm_front.py
tests/gemm/test_fp8_blockscale_gemm.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

- **New Features**
- Added an optional specialized FP8 block-scale GEMM backend for
supported NVIDIA SM90 workloads, with automatic, specialized, and
DeepGEMM backend choices.
- Added a unified entry point for fused-quantization FP8 block-scale
GEMM on SM90 and SM90a.
- Automatic selection falls back to the existing route when the
specialized backend is unavailable or inputs are unsupported.
- **Documentation**
- Documented the specialized-kernel disable setting and its effect on
backend selection.
- **Tests**
- Added coverage for numerical results, backend selection, fallback
behavior, input validation, and CUDA graph replay.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

Addresses all five points in the latest human review: registers the
decode-M module in the SM90 AOT collector (with its CUDA 12.8 gate);
validates and applies the packaged M band, alignment and six measured
(N,K) classes to automatic admission; adds compact M2 and HMMA
cancellation regressions; fixes the stale backend name and documentation
spacing. Explicit specialized selection retains its broader supported
domain.

The actual wheel test exposed an additional cold-capture guard bug: the
loader rejected even an installed precompiled artifact. Capture now uses
try_load() and never enters the compilation fallback. Missing artifacts
still raise GraphCaptureJitError.

Validation: H100 NVL / CUDA 12.9 native suites passed 143 tests with
zero skips before the final Python-only capture-loader fix; native
kernel/JIT sources are identical. The final revision passed 19 CPU
policy/AOT/capture tests and changed-file hooks. An actual single-module
SM90 provider wheel and shim built through repository packaging were
installed in a fresh CUDA 12.9 container with JIT disabled, no nvcc, and
an empty JIT workspace. The first public auto call at
(M,N,K)=(4,2048,2048) succeeded inside CUDA graph capture and loaded the
installed provider .so; three changed-input replays passed the reference
check (relative Frobenius error 0.001655). This validates the module
packaging/load path, not a complete release-provider build. Official CI
and human re-review remain pending.

Validated commit: 3dc08436b8ea50e27f89a58d9e551108fd40e8d6. Follow-up
implementation and review used Codex and NVIDIA-hosted GPT-6.2 Astra.

### [8ba6336](https://github.com/flashinfer-ai/flashinfer/commit/8ba633637657c076578ec1dfa97f46e481465290)

- **作者**: Enwei Zhu
- **时间**: 2026-12-01T20:30:49Z
- **提交信息**: feat(moe): relax Kimi MegaMoE geometry restrictions (#9884)

<!-- .github/pull_request_template.md -->

## 📌 Description

The Kimi MegaMoE backend currently accepts only 896 experts, hidden size
3584, intermediate size 3072, top-k 16, and EP sizes 1/8/16. These
model-specific checks reject other geometries supported by the kernels.

This change makes expert count, hidden/intermediate dimensions, top-k,
and EP size configurable. It reuses the shared MegaMoE validator and
generalizes the existing top-k reducer without changing the generated
device kernels.

Correctness constraints remain: EP must divide the expert count;
hidden/intermediate dimensions must be multiples of 512/128 for MXFP4 or
256/64 for NVFP4; top-k must not exceed the expert count; combine-buffer
indexing must fit int32. The hidden alignment keeps compact
activation-scale rows 16-byte aligned for bulk transfers.

## 🔍 Related Issues

None.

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

All hooks passed for the six changed files using `pre-commit run --files
...`. The full-repository hook run was not performed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/moe_ep/test_kimi_k3_api.py
tests/cpu/moe_ep/test_kimi_k3_runtime.py
tests/moe_ep/test_sm100_kimi_k3.py`

Focused validation on GB200:

- CPU API/runtime tests: **91 passed**.
- EP4: **6 variable-geometry cases passed on every rank**, covering
eager execution and CUDA graph replay with changed inputs, masked
routes, and an empty rank.
- EP3: **2 MXFP4 cases passed on every rank**, exercising a
non-power-of-two EP size and top-k 3.
- GPU geometries `(experts, hidden, intermediate, top-k)`: MXFP4 `(24,
512, 384, 3)` and `(128, 1024, 1536, 8)`; NVFP4 `(24, 768, 192, 3)`.
Each was tested with BF16 and MXFP8 combine buffers at EP4; EP3 used the
first geometry.
- EP24/32/64 were checked by CPU configuration validation only. The full
test suite was not run.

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


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Kimi K3 now supports configurable expert count, routed hidden size,
intermediate size, top-k, and expert-parallel size, subject to geometry
and quantization constraints.
* The combine operation supports configurable hidden size and top-k
values.
* **Tests**
* Added coverage for varied configurations, eager execution, and CUDA
graph replay, including validation of unsupported dimensions and limits.
* **Documentation**
* Updated API guidance to describe configurable settings and their
constraints.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Signed-off-by: Enwei Zhu <21126786+syuoni@users.noreply.github.com>

### [93dddea](https://github.com/flashinfer-ai/flashinfer/commit/93dddea6865392babdde1f96c7291791aa58d323)

- **作者**: eigen
- **时间**: 2026-12-01T19:58:56Z
- **提交信息**: test(cake_mxfp8_decode_gemm): run the two-GPU capture test in a node-exclusive file (#10185)

Follow-up to #10142 for a review comment that landed after the merge.
The two-GPU capture test of the sm_107a decode GEMM needs all GPUs
visible, so on a per-GPU test worker it always skipped. This PR moves
it, unchanged, into its own file
`tests/gemm/test_cake_mxfp8_decode_gemm_two_gpu.py` with `pytestmark =
pytest.mark.node_exclusive`; the rest of
`test_cake_mxfp8_decode_gemm.py` keeps running in parallel. Test-only
change: no kernel, host code or performance change.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Tests**
* Added two-GPU coverage for automatic MXFP8 decode routing, including
behavior during graph capture and verification against the explicit
backend.
* Removed the prior graph-capture routing test from the existing test
suite.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [25878c0](https://github.com/flashinfer-ai/flashinfer/commit/25878c037bdd862e38df60c368873019fe55fd6a)

- **作者**: Vincent
- **时间**: 2026-12-01T19:20:49Z
- **提交信息**: perf(batch_invariant): small-page K / V load path and gather decode body for the batch-invariant attention (#9796)

## 📌 Description

This PR makes the batch-invariant attention kernels of #8590 load K and
V efficiently from KV caches with pages of 1, 2 and 4 keys, and adds a
decode body for such pages that loads a tile through two paths at once.
Every change is a placement: bits, fingerprints and LSE / sink receipts
are unchanged; no specification or Lean file is touched.

**Why.** A serving engine with a token-granular KV pool (SGLang: one
slot per token; speculative draft steps give every branch its own index
list) plans every attention call with page size 1, slots scattered over
the pool. There a 128-key slot is 256 one-row TMA boxes issued by one
warp, each waiting on the load of its page index, and batched decode
with `batch_invariant=True` ran several times slower than the regular
`fa2` tensor-core decode configuration.

### 1. Small-page load path (row body and Swaps body; pages of at most 4
keys)

- **Index pre-read**: a slot's page indices are read once, ahead of its
boxes, and handed to them by a warp shuffle.
- **Three issuing warps**: the load warp and the two idle warps each
issue a third of a slot's boxes onto its barrier.
- **Run-time loops** for the boxes of 1- and 2-key pages instead of an
unrolled sequence.
- **Run boxes**: at pages of 1 and 2 keys, 8 keys whose pages are
consecutive in the pool load as one box per half.

Kernels of this path carry `_sp` / `_spr` in their cache name; prefill,
the row body and wide units use it.

### 2. Gather decode body (Swaps-path batches: units of at most 8 live
rows)

Boxes alone are bounded by the TMA engine at one small box per row.
Ordinary threads reach shared memory another way, with 16-byte
`cp.async` copies (the granule the SW128 swizzle moves whole). The
gather body is the Swaps body plus eight warps that use it:

- the three issuing warps keep the boxes of the first 96 keys of every K
slot (section 1, unchanged);
- the gather warps copy the other 32 keys of K and all of V through the
page table; a tile's page indices are read once and staged in shared
memory as pool offsets a step ahead, so no copy waits on an index load;
- the ring is split into K slots and V slots; a K slot has a second
barrier pair for the gather threads' share.

Softmax, correction, MMA folds, descriptors and fixup are untouched, so
both mask modes, sinks, LSE and the fixed (`use_cuda_graph=True`) launch
work as on the Swaps body. Its kernels are named `_ga` where `_sp` /
`_spr` stand.

**Selection** happens at plan time from the batch geometry alone (frozen
at the first plan of a graph wrapper): paged pool, units of at most 8
live rows, page size at most 2 at head dim 64 and at most 4 at head dims
128 and 256, i.e. only where it measured faster than the box path from
one request to batch 256. `engine.set_decode_body` /
`FLASHINFER_BI_DECODE_BODY` force either body.

### Performance

B300 (GB200 and GB300 agree within a few percent): graph replay of 28
decode calls, replan excluded, scattered page indices, 16 query heads
over 8 KV heads, medians of three alternating rounds on one GPU.

Gather body against the box path of section 1, head dim 128, page 1,
batch 16 to 256, 768 to 30K keys: 1.62-1.90x. Over batch 1 to 256: head
dim 128 page 2 1.44-1.66x, page 4 1.05-1.35x; head dim 64 pages 1 / 2
1.50-3.25x; head dim 256 1.09-1.89x. With the replan in the step the
smallest gain is 1.03x.

Against the regular `fa2` tensor-core decode wrapper at page 1, head dim
128, 768 to 30K keys:

| | before this PR | box path (section 1) | gather body |
|---|---|---|---|
| batch 16 | 0.23-0.27x | 0.73-0.79x | 1.18-1.47x |
| batch 64 | 0.14-0.17x | 0.49-0.58x | 0.94-0.97x |
| batch 256 | 0.14-0.17x | 0.53-0.61x | 0.95-1.05x |

At pages of 2 and 4 keys it is at 0.95-0.98x for batch 64-256 and 1.44x
at batch 16. Paged prefill at page size 1 is 2.4-3.4x faster than before
(section 1). Pages of 16 and 32 keys are unchanged.

### Known limits

- **Below `fa2` at batch 64-256**: 0.94-0.97x at head dim 128 with
8K-30K keys, 0.85-0.88x at head dim 256, 0.71-0.86x at head dim 64; with
the host replan in the step also at short contexts and small batch
(0.70-0.80x at 768 keys, batch 16-64).
- **One CTA per SM.** `fa2` runs several CTAs per SM; a kernel that uses
tensor memory is scheduled one per SM (measured: with a `tcgen05.alloc`
in its code even a 128-thread, 20 KB kernel is alone on its SM), so
boxes plus gather copies are what one CTA can load.
- Head dim 64 with 4-key pages, pages of 8 keys and more, ragged pools
and wider units keep their paths; real pages of 8 keys or more remain
the full-speed route.

## 🔍 Related Issues

Follows #8590, #9285 and #9747. Tracked in #9009.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --files
<changed files>` and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed:
- `tests/attention/test_batch_invariant_attention.py`: the small-page
tests of section 1, which now run the gather body where the rule selects
it.
- `tests/attention/test_batch_invariant_attention_gather.py`: the gather
body against the forced Swaps body and the ragged prefill bit for bit
(LSE, sinks, windows, null requests, both mask modes, graph replans),
the rule and the names.
- [x] All tests are passing (the two existing attention files under the
selection rule + the gather file): B300 (SM103) 614 passed, 2 skipped +
346 passed, 1 skipped; GB300 (SM103) the same; GB200 (SM100), before the
merge of main, 598 passed, 4 skipped + 338 passed. The whole matrix also
passes with a second attention process running on each GPU.
`tests/cpu/gemm/test_batch_invariant_jit_cache.py` passes without a
device.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Improved attention processing for small-page and consecutive-page
layouts by distributing key/value work across multiple warps.
* Added a gather-based attention path for supported decode
configurations, with automatic selection and an option to choose the
decode path.
* **Features**
* Added support for scattered and consecutive page pools across
attention and swap operations.
* **Tests**
* Expanded coverage for small-page and non-causal attention, output
consistency, page layouts, and CUDA-graph replanning and replay.
* **Documentation**
* Documented the decode-path setting and additional stress-test
controls.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [88fcb0e](https://github.com/flashinfer-ai/flashinfer/commit/88fcb0ef007f71d10613055dda19926bbe017158)

- **作者**: Adrian
- **时间**: 2026-12-01T19:16:42Z
- **提交信息**: fix(ci): authorize PR checks for stacks targeting main (#10238)

<!-- .github/pull_request_template.md -->

## 📌 Description

Since #10046, applying `run-ci` to an upper PR in a stack starts the
dispatcher but fails trusted authorization because its immediate base is
another PR branch.

Accept approved PR label events when either the direct base or GitHub's
stack base targets `main`. Keep the base-repository check, pinned
`pr-test.yml@main` runner workflow, label/action requirements, and
source/snapshot validation. Each PR in the stack still requires its own
CI run.

Update the runner-admission documentation and cover middle/top PR
admission, rejection of other trunks and repositories, and verified
snapshots for stacked PRs.

## 🔍 Related Issues

Fixes #10233. Preserves the runner workflow identity fix in #10046.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

Changed-file pre-commit hooks passed; the full repository hook suite was
not run.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: Targeted workflow tests cover this authorization change; no
kernel behavior changes.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/infra/test_pr_test_workflows.py`

Validation after rebase:

- `python -m pytest -q --noconftest
tests/cpu/infra/test_pr_test_workflows.py`: 58 passed.
- Changed-file pre-commit hooks and `git diff --check` passed.
- Independent correctness/spec and standards/readability reviews found
no issues.

Live stacked-PR runner admission remains to be verified after the
trusted workflow change reaches `main`.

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

The reusable workflow remains pinned to `main`, preserving the runner
allowlist identity. This PR does not propagate passing checks between
stack layers.

Implemented and reviewed with AI assistance (Codex).


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Labeled pull requests targeting `main` through a stack can now be
admitted to CI, alongside direct pull requests.
* **Documentation**
* Clarified that each pull request in a stack needs its own CI run and
that stack eligibility is based on GitHub event metadata.
* **Tests**
* Expanded coverage for stacked pull request admission and CI snapshot
sources, including checks against other target branches and
repositories.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [4fdaafd](https://github.com/flashinfer-ai/flashinfer/commit/4fdaafd56abfd98bfabc6d5ab5add3c1ef58badd)

- **作者**: eigen
- **时间**: 2026-12-01T18:59:29Z
- **提交信息**: perf(cake_gdp): factored decay tables and U-side beta for the SM100a/SM103a prefill (#10101)

The Cake `chunk_gated_delta_product` prefill (`backend="cake"`) has four
state forms. One uses a dense FP32 state. The other three use state
pools (`state_indices`, with `output_state_indices` write slots) holding
FP32, BF16 or FP16 state. 16-bit pool state is rounded to nearest even
or stochastically. This PR changes the sm_100a and sm_103a prefill
programs for all four state forms, in both the block and split launch
forms. The tables below measure only the dense FP32 state, with
`num_householder = 3`, pre-normalized q/k
(`use_qk_l2norm_in_kernel=False`), bf16 q/k/v and output, K = 128 and V
= 64. They cover 187 workloads: the 147 owner workloads and 40
additional workloads. Against the previous Cake release
(`backend="cake"` on FlashInfer main b9bcbf1fc), the geomean speedup is
1.028× on GB300 and 1.055× on B200. The minimum is 1.010× on GB300 and
1.036× on B200, so no workload is slower than the previous Cake release.
Against FlashInfer's `backend="cudnn"`, taking the faster of cuDNN
9.24.0 and 9.28.1 for each workload, the geomean speedup is 1.751× on
GB300 and 1.785× on B200. The minimum is 1.075× on GB300 and 1.088× on
B200, so no workload is slower than cuDNN on either GPU.

Cake also ships the gated delta product prefill on sm_90a and the gated
delta product decode on sm_90a, sm_100a, sm_103a and sm_107a; this PR's
changes are on sm_100a and sm_103a.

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

| Workload | H | Sequence lengths | New Cake (µs) | Previous Cake (µs) |
Speedup vs previous Cake | cuDNN (µs) | cuDNN version | Speedup vs cuDNN
|
|---|---|---|---|---|---|---|---|---|
| **147 owner workloads** | | | | | | | | |
| A_H10_L8192_d0 | 10 | 8192 | 64.0 | 64.8 | 1.013 | 137.9 | 9.28 |
2.154 |
| A_H10_L8192_d1 | 10 | 1 + 8192 | 63.7 | 65.1 | 1.022 | 142.2 | 9.28 |
2.232 |
| A_H10_L8192_d4 | 10 | 1x4 + 8192 | 63.9 | 65.8 | 1.030 | 132.4 | 9.28
| 2.072 |
| A_H10_L8192_d8 | 10 | 1x8 + 8192 | 64.3 | 65.5 | 1.018 | 135.6 | 9.28
| 2.107 |
| A_H10_L8192_d15 | 10 | 1x15 + 8192 | 64.6 | 65.7 | 1.017 | 133.4 |
9.28 | 2.064 |
| A_H10_L16384_d0 | 10 | 16384 | 98.8 | 101.2 | 1.024 | 217.4 | 9.28 |
2.200 |
| A_H10_L16384_d1 | 10 | 1 + 16384 | 99.2 | 101.4 | 1.023 | 228.1 | 9.28
| 2.300 |
| A_H10_L16384_d4 | 10 | 1x4 + 16384 | 99.0 | 101.0 | 1.020 | 254.0 |
9.28 | 2.564 |
| A_H10_L16384_d8 | 10 | 1x8 + 16384 | 99.1 | 101.1 | 1.020 | 186.1 |
9.24 | 1.877 |
| A_H10_L16384_d15 | 10 | 1x15 + 16384 | 103.8 | 106.2 | 1.023 | 174.4 |
9.24 | 1.681 |
| A_H10_L32768_d0 | 10 | 32768 | 175.7 | 179.8 | 1.023 | 367.8 | 9.28 |
2.094 |
| A_H10_L32768_d1 | 10 | 1 + 32768 | 175.4 | 180.0 | 1.026 | 398.7 |
9.28 | 2.273 |
| A_H10_L32768_d4 | 10 | 1x4 + 32768 | 175.7 | 180.0 | 1.024 | 444.4 |
9.28 | 2.530 |
| A_H10_L32768_d8 | 10 | 1x8 + 32768 | 175.6 | 180.2 | 1.026 | 308.2 |
9.24 | 1.755 |
| A_H10_L32768_d15 | 10 | 1x15 + 32768 | 175.7 | 180.0 | 1.025 | 269.1 |
9.24 | 1.531 |
| A_H10_L65536_d0 | 10 | 65536 | 320.4 | 329.3 | 1.028 | 668.0 | 9.28 |
2.085 |
| A_H10_L65536_d1 | 10 | 1 + 65535 | 320.6 | 329.3 | 1.027 | 732.2 |
9.28 | 2.284 |
| A_H10_L65536_d4 | 10 | 1x4 + 65532 | 321.0 | 329.4 | 1.026 | 830.0 |
9.28 | 2.586 |
| A_H10_L65536_d8 | 10 | 1x8 + 65528 | 320.7 | 329.2 | 1.027 | 544.1 |
9.24 | 1.697 |
| A_H10_L65536_d15 | 10 | 1x15 + 65521 | 320.7 | 329.3 | 1.027 | 630.7 |
9.24 | 1.966 |
| B_H10 | 10 | 65536 | 320.4 | 329.3 | 1.028 | 668.1 | 9.28 | 2.085 |
| C_H10 | 10 | 36864 + 28672 | 329.3 | 338.7 | 1.028 | 698.5 | 9.28 |
2.121 |
| A_H20_L8192_d0 | 20 | 8192 | 107.7 | 110.8 | 1.029 | 218.0 | 9.28 |
2.024 |
| A_H20_L8192_d1 | 20 | 1 + 8192 | 107.4 | 109.6 | 1.020 | 258.8 | 9.28
| 2.409 |
| A_H20_L8192_d4 | 20 | 1x4 + 8192 | 107.2 | 109.9 | 1.025 | 247.1 |
9.28 | 2.305 |
| A_H20_L8192_d8 | 20 | 1x8 + 8192 | 107.4 | 109.9 | 1.024 | 165.4 |
9.28 | 1.540 |
| A_H20_L8192_d15 | 20 | 1x15 + 8192 | 107.0 | 109.4 | 1.022 | 187.8 |
9.28 | 1.754 |
| A_H20_L16384_d0 | 20 | 16384 | 184.5 | 189.8 | 1.028 | 373.4 | 9.28 |
2.023 |
| A_H20_L16384_d1 | 20 | 1 + 16384 | 185.0 | 189.9 | 1.027 | 467.3 |
9.28 | 2.526 |
| A_H20_L16384_d4 | 20 | 1x4 + 16384 | 185.4 | 190.1 | 1.025 | 436.8 |
9.24 | 2.356 |
| A_H20_L16384_d8 | 20 | 1x8 + 16384 | 184.7 | 189.8 | 1.028 | 283.0 |
9.24 | 1.532 |
| A_H20_L16384_d15 | 20 | 1x15 + 16384 | 190.7 | 196.2 | 1.029 | 326.6 |
9.24 | 1.713 |
| A_H20_L32768_d0 | 20 | 32768 | 338.1 | 347.6 | 1.028 | 689.4 | 9.28 |
2.039 |
| A_H20_L32768_d1 | 20 | 1 + 32768 | 338.6 | 347.9 | 1.027 | 877.5 |
9.28 | 2.591 |
| A_H20_L32768_d4 | 20 | 1x4 + 32768 | 338.8 | 348.2 | 1.028 | 812.7 |
9.24 | 2.399 |
| A_H20_L32768_d8 | 20 | 1x8 + 32768 | 338.6 | 347.9 | 1.027 | 509.2 |
9.24 | 1.504 |
| A_H20_L32768_d15 | 20 | 1x15 + 32768 | 339.1 | 348.2 | 1.027 | 597.5 |
9.24 | 1.762 |
| A_H20_L65536_d0 | 20 | 65536 | 628.0 | 646.2 | 1.029 | 1315.2 | 9.28 |
2.094 |
| A_H20_L65536_d1 | 20 | 1 + 65535 | 629.1 | 647.0 | 1.028 | 1692.9 |
9.24 | 2.691 |
| A_H20_L65536_d4 | 20 | 1x4 + 65532 | 629.3 | 646.6 | 1.027 | 1367.9 |
9.28 | 2.173 |
| A_H20_L65536_d8 | 20 | 1x8 + 65528 | 628.6 | 646.9 | 1.029 | 968.8 |
9.24 | 1.541 |
| A_H20_L65536_d15 | 20 | 1x15 + 65521 | 629.3 | 647.4 | 1.029 | 1142.5
| 9.24 | 1.815 |
| B_H20 | 20 | 65536 | 628.5 | 646.5 | 1.029 | 1315.0 | 9.28 | 2.092 |
| C_H20 | 20 | 36864 + 28672 | 640.2 | 660.4 | 1.031 | 1602.9 | 9.24 |
2.504 |
| A_H40_L8192_d0 | 40 | 8192 | 201.9 | 207.6 | 1.028 | 405.0 | 9.28 |
2.006 |
| A_H40_L8192_d1 | 40 | 1 + 8192 | 202.0 | 207.8 | 1.028 | 228.7 | 9.28
| 1.132 |
| A_H40_L8192_d4 | 40 | 1x4 + 8192 | 201.4 | 207.1 | 1.029 | 239.9 |
9.28 | 1.191 |
| A_H40_L8192_d8 | 40 | 1x8 + 8192 | 202.3 | 208.0 | 1.028 | 318.0 |
9.28 | 1.572 |
| A_H40_L8192_d15 | 40 | 1x15 + 8192 | 202.6 | 208.2 | 1.028 | 335.9 |
9.28 | 1.658 |
| A_H40_L16384_d0 | 40 | 16384 | 315.9 | 322.9 | 1.022 | 761.2 | 9.28 |
2.410 |
| A_H40_L16384_d1 | 40 | 1 + 16384 | 316.1 | 322.4 | 1.020 | 393.4 |
9.24 | 1.245 |
| A_H40_L16384_d4 | 40 | 1x4 + 16384 | 321.7 | 328.6 | 1.021 | 433.3 |
9.24 | 1.347 |
| A_H40_L16384_d8 | 40 | 1x8 + 16384 | 329.6 | 336.4 | 1.021 | 590.8 |
9.24 | 1.793 |
| A_H40_L16384_d15 | 40 | 1x15 + 16384 | 344.0 | 350.7 | 1.020 | 614.8 |
9.24 | 1.787 |
| A_H40_L32768_d0 | 40 | 32768 | 610.6 | 622.7 | 1.020 | 1466.1 | 9.24 |
2.401 |
| A_H40_L32768_d1 | 40 | 1 + 32768 | 611.4 | 622.9 | 1.019 | 700.8 |
9.24 | 1.146 |
| A_H40_L32768_d4 | 40 | 1x4 + 32768 | 615.9 | 626.7 | 1.018 | 818.0 |
9.24 | 1.328 |
| A_H40_L32768_d8 | 40 | 1x8 + 32768 | 623.7 | 633.5 | 1.016 | 1132.6 |
9.24 | 1.816 |
| A_H40_L32768_d15 | 40 | 1x15 + 32768 | 637.7 | 647.0 | 1.015 | 1157.3
| 9.24 | 1.815 |
| A_H40_L65536_d0 | 40 | 65536 | 1197.4 | 1215.8 | 1.015 | 2869.5 | 9.24
| 2.396 |
| A_H40_L65536_d1 | 40 | 1 + 65535 | 1197.5 | 1215.7 | 1.015 | 1321.2 |
9.24 | 1.103 |
| A_H40_L65536_d4 | 40 | 1x4 + 65532 | 1203.4 | 1221.2 | 1.015 | 1581.6
| 9.24 | 1.314 |
| A_H40_L65536_d8 | 40 | 1x8 + 65528 | 1211.9 | 1230.4 | 1.015 | 2221.7
| 9.24 | 1.833 |
| A_H40_L65536_d15 | 40 | 1x15 + 65521 | 1226.0 | 1241.4 | 1.013 |
2241.1 | 9.24 | 1.828 |
| B_H40 | 40 | 65536 | 1197.9 | 1215.6 | 1.015 | 2869.3 | 9.24 | 2.395 |
| C_H40 | 40 | 36864 + 28672 | 1202.1 | 1222.8 | 1.017 | 1355.4 | 9.24 |
1.127 |
| A_H80_L8192_d0 | 80 | 8192 | 316.8 | 322.2 | 1.017 | 402.3 | 9.28 |
1.270 |
| A_H80_L8192_d1 | 80 | 1 + 8192 | 320.7 | 327.2 | 1.020 | 433.4 | 9.24
| 1.351 |
| A_H80_L8192_d4 | 80 | 1x4 + 8192 | 329.4 | 336.1 | 1.020 | 586.3 |
9.28 | 1.780 |
| A_H80_L8192_d8 | 80 | 1x8 + 8192 | 343.1 | 350.2 | 1.021 | 597.9 |
9.28 | 1.743 |
| A_H80_L8192_d15 | 80 | 1x15 + 8192 | 372.1 | 379.3 | 1.019 | 617.6 |
9.28 | 1.660 |
| A_H80_L16384_d0 | 80 | 16384 | 608.4 | 620.5 | 1.020 | 720.0 | 9.28 |
1.183 |
| A_H80_L16384_d1 | 80 | 1 + 16384 | 608.9 | 621.0 | 1.020 | 758.4 |
9.24 | 1.245 |
| A_H80_L16384_d4 | 80 | 1x4 + 16384 | 620.7 | 633.2 | 1.020 | 1127.8 |
9.28 | 1.817 |
| A_H80_L16384_d8 | 80 | 1x8 + 16384 | 636.5 | 648.5 | 1.019 | 1138.0 |
9.28 | 1.788 |
| A_H80_L16384_d15 | 80 | 1x15 + 16384 | 663.0 | 675.5 | 1.019 | 1166.7
| 9.28 | 1.760 |
| A_H80_L32768_d0 | 80 | 32768 | 1186.9 | 1206.8 | 1.017 | 1321.9 | 9.28
| 1.114 |
| A_H80_L32768_d1 | 80 | 1 + 32768 | 1190.0 | 1211.2 | 1.018 | 1417.3 |
9.24 | 1.191 |
| A_H80_L32768_d4 | 80 | 1x4 + 32768 | 1200.9 | 1220.9 | 1.017 | 2201.4
| 9.28 | 1.833 |
| A_H80_L32768_d8 | 80 | 1x8 + 32768 | 1217.0 | 1236.2 | 1.016 | 2215.5
| 9.28 | 1.820 |
| A_H80_L32768_d15 | 80 | 1x15 + 32768 | 1249.2 | 1269.8 | 1.017 |
2235.2 | 9.28 | 1.789 |
| A_H80_L65536_d0 | 80 | 65536 | 2346.9 | 2388.2 | 1.018 | 2523.4 | 9.28
| 1.075 |
| A_H80_L65536_d1 | 80 | 1 + 65535 | 2348.7 | 2389.2 | 1.017 | 2648.1 |
9.28 | 1.128 |
| A_H80_L65536_d4 | 80 | 1x4 + 65532 | 2359.7 | 2403.7 | 1.019 | 4343.5
| 9.28 | 1.841 |
| A_H80_L65536_d8 | 80 | 1x8 + 65528 | 2376.7 | 2419.3 | 1.018 | 4360.9
| 9.28 | 1.835 |
| A_H80_L65536_d15 | 80 | 1x15 + 65521 | 2412.3 | 2444.6 | 1.013 |
4384.3 | 9.28 | 1.817 |
| B_H80 | 80 | 65536 | 2346.8 | 2388.3 | 1.018 | 2523.1 | 9.28 | 1.075 |
| C_H80 | 80 | 36864 + 28672 | 2350.9 | 2391.0 | 1.017 | 2632.9 | 9.28 |
1.120 |
| A_H24_L8192_d0 | 24 | 8192 | 115.1 | 118.4 | 1.029 | 242.6 | 9.28 |
2.108 |
| A_H24_L16384_d0 | 24 | 16384 | 209.0 | 214.4 | 1.026 | 423.4 | 9.28 |
2.026 |
| A_H24_L32768_d0 | 24 | 32768 | 387.2 | 398.1 | 1.028 | 792.5 | 9.28 |
2.047 |
| A_H80_L1024_d1 | 80 | 1 + 1024 | 79.9 | 83.5 | 1.045 | 100.6 | 9.28 |
1.259 |
| A_H80_L1024_d2 | 80 | 1x2 + 1024 | 84.2 | 87.3 | 1.037 | 101.6 | 9.28
| 1.208 |
| A_H80_L1024_d4 | 80 | 1x4 + 1024 | 83.6 | 85.6 | 1.024 | 116.9 | 9.28
| 1.399 |
| A_H80_L1024_d8 | 80 | 1x8 + 1024 | 83.5 | 85.6 | 1.024 | 128.7 | 9.28
| 1.541 |
| A_H80_L1024_d16 | 80 | 1x16 + 1024 | 109.5 | 112.3 | 1.026 | 160.6 |
9.24 | 1.467 |
| A_H80_L2048_d1 | 80 | 1 + 2048 | 150.1 | 156.2 | 1.040 | 176.7 | 9.28
| 1.177 |
| A_H80_L2048_d2 | 80 | 1x2 + 2048 | 151.4 | 157.7 | 1.042 | 169.0 |
9.28 | 1.116 |
| A_H80_L2048_d4 | 80 | 1x4 + 2048 | 151.7 | 156.4 | 1.031 | 182.4 |
9.28 | 1.203 |
| A_H80_L2048_d8 | 80 | 1x8 + 2048 | 151.8 | 156.4 | 1.030 | 193.5 |
9.28 | 1.275 |
| A_H80_L2048_d16 | 80 | 1x16 + 2048 | 152.4 | 156.5 | 1.027 | 219.8 |
9.28 | 1.442 |
| A_H80_L4096_d0 | 80 | 4096 | 211.7 | 217.4 | 1.027 | 232.6 | 9.28 |
1.099 |
| A_H80_L4096_d1 | 80 | 1 + 4096 | 211.5 | 217.9 | 1.030 | 266.4 | 9.24
| 1.259 |
| A_H80_L4096_d2 | 80 | 1x2 + 4096 | 210.3 | 216.7 | 1.031 | 304.1 |
9.28 | 1.446 |
| A_H80_L4096_d4 | 80 | 1x4 + 4096 | 212.0 | 217.4 | 1.026 | 315.6 |
9.28 | 1.489 |
| A_H80_L4096_d8 | 80 | 1x8 + 4096 | 211.0 | 217.5 | 1.031 | 327.8 |
9.28 | 1.554 |
| A_H80_L4096_d16 | 80 | 1x16 + 4096 | 229.9 | 237.2 | 1.032 | 352.6 |
9.28 | 1.534 |
| A_H40_L1024_d1 | 40 | 1 + 1024 | 44.6 | 46.5 | 1.043 | 86.5 | 9.28 |
1.939 |
| A_H40_L1024_d2 | 40 | 1x2 + 1024 | 44.6 | 46.5 | 1.041 | 98.4 | 9.28 |
2.204 |
| A_H40_L1024_d4 | 40 | 1x4 + 1024 | 53.1 | 55.1 | 1.037 | 97.4 | 9.28 |
1.834 |
| A_H40_L1024_d8 | 40 | 1x8 + 1024 | 53.5 | 55.4 | 1.036 | 80.2 | 9.28 |
1.499 |
| A_H40_L1024_d16 | 40 | 1x16 + 1024 | 63.1 | 65.6 | 1.039 | 100.8 |
9.28 | 1.596 |
| A_H40_L2048_d1 | 40 | 1 + 2048 | 72.1 | 74.5 | 1.032 | 175.0 | 9.28 |
2.426 |
| A_H40_L2048_d2 | 40 | 1x2 + 2048 | 72.3 | 73.7 | 1.019 | 127.2 | 9.28
| 1.758 |
| A_H40_L2048_d4 | 40 | 1x4 + 2048 | 72.7 | 74.6 | 1.027 | 174.7 | 9.28
| 2.404 |
| A_H40_L2048_d8 | 40 | 1x8 + 2048 | 88.7 | 91.3 | 1.029 | 116.5 | 9.28
| 1.313 |
| A_H40_L2048_d16 | 40 | 1x16 + 2048 | 89.3 | 91.6 | 1.025 | 123.9 |
9.24 | 1.387 |
| A_H40_L4096_d1 | 40 | 1 + 4096 | 114.8 | 118.1 | 1.029 | 165.9 | 9.28
| 1.446 |
| A_H40_L4096_d2 | 40 | 1x2 + 4096 | 114.3 | 118.0 | 1.032 | 180.6 |
9.28 | 1.579 |
| A_H40_L4096_d4 | 40 | 1x4 + 4096 | 115.6 | 118.2 | 1.022 | 147.8 |
9.28 | 1.278 |
| A_H40_L4096_d8 | 40 | 1x8 + 4096 | 115.3 | 118.2 | 1.025 | 183.9 |
9.28 | 1.595 |
| A_H40_L4096_d16 | 40 | 1x16 + 4096 | 121.5 | 124.6 | 1.025 | 195.7 |
9.28 | 1.611 |
| A_H24_L1024_d1 | 24 | 1 + 1024 | 36.1 | 37.2 | 1.032 | 74.7 | 9.24 |
2.070 |
| A_H24_L1024_d2 | 24 | 1x2 + 1024 | 36.2 | 38.1 | 1.052 | 85.6 | 9.28 |
2.362 |
| A_H24_L1024_d4 | 24 | 1x4 + 1024 | 36.4 | 38.1 | 1.048 | 89.9 | 9.24 |
2.472 |
| A_H24_L1024_d8 | 24 | 1x8 + 1024 | 44.3 | 46.3 | 1.046 | 97.5 | 9.28 |
2.202 |
| A_H24_L1024_d16 | 24 | 1x16 + 1024 | 44.3 | 46.4 | 1.046 | 76.3 | 9.24
| 1.720 |
| A_H24_L1024_d32 | 24 | 1x32 + 1024 | 59.1 | 62.5 | 1.057 | 97.2 | 9.24
| 1.643 |
| A_H24_L1024_d64 | 24 | 1x64 + 1024 | 93.1 | 97.4 | 1.046 | 146.2 |
9.24 | 1.570 |
| A_H24_L2048_d1 | 24 | 1 + 2048 | 45.4 | 46.9 | 1.035 | 97.8 | 9.28 |
2.156 |
| A_H24_L2048_d2 | 24 | 1x2 + 2048 | 45.0 | 46.7 | 1.038 | 120.6 | 9.24
| 2.682 |
| A_H24_L2048_d4 | 24 | 1x4 + 2048 | 54.0 | 56.1 | 1.038 | 107.5 | 9.28
| 1.991 |
| A_H24_L2048_d8 | 24 | 1x8 + 2048 | 54.5 | 56.3 | 1.034 | 165.8 | 9.28
| 3.044 |
| A_H24_L2048_d16 | 24 | 1x16 + 2048 | 56.9 | 59.6 | 1.048 | 91.5 | 9.24
| 1.608 |
| A_H24_L2048_d32 | 24 | 1x32 + 2048 | 87.4 | 91.3 | 1.044 | 110.6 |
9.28 | 1.266 |
| A_H24_L4096_d1 | 24 | 1 + 4096 | 73.0 | 74.9 | 1.026 | 159.0 | 9.28 |
2.179 |
| A_H24_L4096_d2 | 24 | 1x2 + 4096 | 73.1 | 74.9 | 1.025 | 191.5 | 9.28
| 2.620 |
| A_H24_L4096_d4 | 24 | 1x4 + 4096 | 73.1 | 74.9 | 1.025 | 142.7 | 9.24
| 1.952 |
| A_H24_L4096_d8 | 24 | 1x8 + 4096 | 73.3 | 75.1 | 1.024 | 301.3 | 9.28
| 4.112 |
| A_H24_L4096_d16 | 24 | 1x16 + 4096 | 89.6 | 91.7 | 1.024 | 117.2 |
9.24 | 1.308 |
| A_H20_L1024_d1 | 20 | 1 + 1024 | 35.7 | 36.1 | 1.010 | 73.2 | 9.28 |
2.048 |
| A_H20_L1024_d4 | 20 | 1x4 + 1024 | 36.0 | 37.8 | 1.049 | 81.9 | 9.24 |
2.272 |
| A_H20_L1024_d16 | 20 | 1x16 + 1024 | 44.2 | 46.2 | 1.046 | 68.8 | 9.28
| 1.557 |
| A_H20_L1024_d32 | 20 | 1x32 + 1024 | 50.2 | 52.4 | 1.042 | 85.0 | 9.24
| 1.693 |
| A_H20_L1024_d64 | 20 | 1x64 + 1024 | 81.9 | 84.8 | 1.036 | 129.3 |
9.24 | 1.579 |
| A_H20_L2048_d16 | 20 | 1x16 + 2048 | 53.7 | 55.5 | 1.033 | 81.2 | 9.24
| 1.512 |
| A_H20_L2048_d32 | 20 | 1x32 + 2048 | 70.8 | 73.0 | 1.030 | 103.6 |
9.24 | 1.463 |
| **40 additional workloads** | | | | | | | | |
| A_H80_L1024_d0 | 80 | 1024 | 79.1 | 82.0 | 1.037 | 93.4 | 9.28 | 1.180
|
| A_H80_L1024_d32 | 80 | 1x32 + 1024 | 152.7 | 157.1 | 1.029 | 240.5 |
9.24 | 1.574 |
| A_H80_L1024_d64 | 80 | 1x64 + 1024 | 223.0 | 231.0 | 1.036 | 359.0 |
9.24 | 1.610 |
| A_H80_L2048_d0 | 80 | 2048 | 145.5 | 152.1 | 1.045 | 168.4 | 9.28 |
1.157 |
| A_H80_L2048_d32 | 80 | 1x32 + 2048 | 199.4 | 209.2 | 1.049 | 276.7 |
9.24 | 1.388 |
| A_H80_L2048_d64 | 80 | 1x64 + 2048 | 288.9 | 300.6 | 1.040 | 425.9 |
9.24 | 1.474 |
| A_H80_L4096_d32 | 80 | 1x32 + 4096 | 285.8 | 296.4 | 1.037 | 393.1 |
9.28 | 1.375 |
| A_H80_L4096_d64 | 80 | 1x64 + 4096 | 388.6 | 403.4 | 1.038 | 562.0 |
9.28 | 1.446 |
| A_H40_L1024_d0 | 40 | 1024 | 44.4 | 46.4 | 1.046 | 67.1 | 9.28 | 1.514
|
| A_H40_L1024_d32 | 40 | 1x32 + 1024 | 89.9 | 93.7 | 1.042 | 141.6 |
9.24 | 1.575 |
| A_H40_L1024_d64 | 40 | 1x64 + 1024 | 146.4 | 153.6 | 1.049 | 223.9 |
9.24 | 1.530 |
| A_H40_L2048_d0 | 40 | 2048 | 71.4 | 73.4 | 1.028 | 137.9 | 9.28 |
1.932 |
| A_H40_L2048_d32 | 40 | 1x32 + 2048 | 110.1 | 113.9 | 1.035 | 159.6 |
9.24 | 1.450 |
| A_H40_L2048_d64 | 40 | 1x64 + 2048 | 169.0 | 175.2 | 1.036 | 242.2 |
9.24 | 1.433 |
| A_H40_L4096_d0 | 40 | 4096 | 114.1 | 118.0 | 1.034 | 229.9 | 9.28 |
2.014 |
| A_H40_L4096_d32 | 40 | 1x32 + 4096 | 150.0 | 154.6 | 1.031 | 212.6 |
9.28 | 1.417 |
| A_H40_L4096_d64 | 40 | 1x64 + 4096 | 208.4 | 216.6 | 1.039 | 279.5 |
9.28 | 1.341 |
| A_H24_L1024_d0 | 24 | 1024 | 35.9 | 36.4 | 1.012 | 59.0 | 9.28 | 1.642
|
| A_H24_L2048_d0 | 24 | 2048 | 45.0 | 46.6 | 1.036 | 101.2 | 9.28 |
2.252 |
| A_H24_L2048_d64 | 24 | 1x64 + 2048 | 108.1 | 111.3 | 1.030 | 157.0 |
9.24 | 1.453 |
| A_H24_L4096_d0 | 24 | 4096 | 72.9 | 74.6 | 1.024 | 148.1 | 9.28 |
2.033 |
| A_H24_L4096_d32 | 24 | 1x32 + 4096 | 95.9 | 98.9 | 1.031 | 136.2 |
9.28 | 1.419 |
| A_H24_L4096_d64 | 24 | 1x64 + 4096 | 130.5 | 134.9 | 1.034 | 182.8 |
9.24 | 1.401 |
| A_H20_L1024_d0 | 20 | 1024 | 35.2 | 36.1 | 1.025 | 56.2 | 9.28 | 1.595
|
| A_H20_L1024_d2 | 20 | 1x2 + 1024 | 35.9 | 37.0 | 1.030 | 84.6 | 9.28 |
2.353 |
| A_H20_L1024_d8 | 20 | 1x8 + 1024 | 36.0 | 37.7 | 1.048 | 95.9 | 9.28 |
2.665 |
| A_H20_L2048_d0 | 20 | 2048 | 44.3 | 46.3 | 1.046 | 94.3 | 9.28 | 2.127
|
| A_H20_L2048_d1 | 20 | 1 + 2048 | 44.4 | 46.3 | 1.043 | 94.7 | 9.28 |
2.133 |
| A_H20_L2048_d2 | 20 | 1x2 + 2048 | 44.9 | 46.5 | 1.035 | 118.9 | 9.28
| 2.647 |
| A_H20_L2048_d4 | 20 | 1x4 + 2048 | 44.7 | 46.5 | 1.039 | 183.8 | 9.28
| 4.111 |
| A_H20_L2048_d8 | 20 | 1x8 + 2048 | 52.6 | 54.7 | 1.040 | 169.4 | 9.28
| 3.219 |
| A_H20_L2048_d64 | 20 | 1x64 + 2048 | 94.4 | 97.6 | 1.034 | 142.1 |
9.24 | 1.505 |
| A_H20_L4096_d0 | 20 | 4096 | 63.6 | 65.5 | 1.030 | 139.3 | 9.28 |
2.190 |
| A_H20_L4096_d1 | 20 | 1 + 4096 | 64.2 | 65.7 | 1.023 | 153.1 | 9.28 |
2.385 |
| A_H20_L4096_d2 | 20 | 1x2 + 4096 | 64.3 | 65.4 | 1.017 | 115.5 | 9.28
| 1.797 |
| A_H20_L4096_d4 | 20 | 1x4 + 4096 | 64.4 | 65.1 | 1.012 | 155.9 | 9.28
| 2.422 |
| A_H20_L4096_d8 | 20 | 1x8 + 4096 | 64.8 | 65.7 | 1.014 | 118.1 | 9.28
| 1.824 |
| A_H20_L4096_d16 | 20 | 1x16 + 4096 | 72.8 | 74.6 | 1.024 | 119.4 |
9.28 | 1.639 |
| A_H20_L4096_d32 | 20 | 1x32 + 4096 | 88.9 | 91.4 | 1.028 | 130.6 |
9.28 | 1.468 |
| A_H20_L4096_d64 | 20 | 1x64 + 4096 | 114.2 | 118.4 | 1.036 | 164.1 |
9.24 | 1.437 |
| **Geomean, 147 owner workloads** | | | | | 1.027 | | | 1.750 |
| **Geomean, 40 additional workloads** | | | | | 1.033 | | | 1.755 |
| **Geomean, all 187 workloads** | | | | | 1.028 | | | 1.751 |
| **Minimum, all 187 workloads** | | | | | 1.010 (A_H20_L1024_d1) | | |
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

| Workload | H | Sequence lengths | New Cake (µs) | Previous Cake (µs) |
Speedup vs previous Cake | cuDNN (µs) | cuDNN version | Speedup vs cuDNN
|
|---|---|---|---|---|---|---|---|---|
| **147 owner workloads** | | | | | | | | |
| A_H10_L8192_d0 | 10 | 8192 | 65.5 | 69.6 | 1.062 | 147.8 | 9.28 |
2.254 |
| A_H10_L8192_d1 | 10 | 1 + 8192 | 66.5 | 69.6 | 1.048 | 149.8 | 9.28 |
2.254 |
| A_H10_L8192_d4 | 10 | 1x4 + 8192 | 66.9 | 69.6 | 1.041 | 143.5 | 9.28
| 2.146 |
| A_H10_L8192_d8 | 10 | 1x8 + 8192 | 66.9 | 69.6 | 1.040 | 142.3 | 9.28
| 2.125 |
| A_H10_L8192_d15 | 10 | 1x15 + 8192 | 67.5 | 69.9 | 1.036 | 141.3 |
9.28 | 2.094 |
| A_H10_L16384_d0 | 10 | 16384 | 110.6 | 116.7 | 1.056 | 233.6 | 9.28 |
2.112 |
| A_H10_L16384_d1 | 10 | 1 + 16384 | 110.6 | 116.7 | 1.055 | 241.7 |
9.28 | 2.185 |
| A_H10_L16384_d4 | 10 | 1x4 + 16384 | 111.2 | 116.7 | 1.050 | 212.7 |
9.24 | 1.913 |
| A_H10_L16384_d8 | 10 | 1x8 + 16384 | 110.7 | 116.7 | 1.054 | 221.8 |
9.24 | 2.003 |
| A_H10_L16384_d15 | 10 | 1x15 + 16384 | 110.6 | 116.7 | 1.055 | 184.7 |
9.24 | 1.670 |
| A_H10_L32768_d0 | 10 | 32768 | 192.2 | 202.6 | 1.054 | 400.4 | 9.28 |
2.083 |
| A_H10_L32768_d1 | 10 | 1 + 32768 | 192.6 | 202.7 | 1.052 | 423.9 |
9.28 | 2.201 |
| A_H10_L32768_d4 | 10 | 1x4 + 32768 | 192.3 | 202.7 | 1.054 | 266.1 |
9.24 | 1.384 |
| A_H10_L32768_d8 | 10 | 1x8 + 32768 | 192.0 | 202.6 | 1.055 | 376.3 |
9.24 | 1.960 |
| A_H10_L32768_d15 | 10 | 1x15 + 32768 | 195.1 | 205.4 | 1.052 | 284.6 |
9.24 | 1.458 |
| A_H10_L65536_d0 | 10 | 65536 | 354.3 | 374.6 | 1.057 | 742.3 | 9.28 |
2.095 |
| A_H10_L65536_d1 | 10 | 1 + 65535 | 354.3 | 374.6 | 1.057 | 781.3 |
9.28 | 2.205 |
| A_H10_L65536_d4 | 10 | 1x4 + 65532 | 354.2 | 374.7 | 1.058 | 658.3 |
9.24 | 1.858 |
| A_H10_L65536_d8 | 10 | 1x8 + 65528 | 354.6 | 375.0 | 1.058 | 695.6 |
9.24 | 1.962 |
| A_H10_L65536_d15 | 10 | 1x15 + 65521 | 354.4 | 374.8 | 1.058 | 497.6 |
9.24 | 1.404 |
| B_H10 | 10 | 65536 | 371.6 | 394.1 | 1.061 | 779.1 | 9.28 | 2.097 |
| C_H10 | 10 | 36864 + 28672 | 379.5 | 403.0 | 1.062 | 775.0 | 9.28 |
2.042 |
| A_H20_L8192_d0 | 20 | 8192 | 110.6 | 116.7 | 1.055 | 230.9 | 9.28 |
2.087 |
| A_H20_L8192_d1 | 20 | 1 + 8192 | 111.3 | 116.7 | 1.049 | 275.7 | 9.28
| 2.477 |
| A_H20_L8192_d4 | 20 | 1x4 + 8192 | 110.8 | 116.7 | 1.054 | 207.0 |
9.28 | 1.869 |
| A_H20_L8192_d8 | 20 | 1x8 + 8192 | 111.1 | 116.7 | 1.051 | 201.1 |
9.28 | 1.810 |
| A_H20_L8192_d15 | 20 | 1x15 + 8192 | 116.8 | 122.9 | 1.052 | 203.3 |
9.24 | 1.741 |
| A_H20_L16384_d0 | 20 | 16384 | 191.0 | 201.0 | 1.052 | 395.7 | 9.28 |
2.071 |
| A_H20_L16384_d1 | 20 | 1 + 16384 | 191.3 | 201.2 | 1.052 | 499.2 |
9.28 | 2.609 |
| A_H20_L16384_d4 | 20 | 1x4 + 16384 | 190.7 | 200.9 | 1.054 | 1203.6 |
9.24 | 6.312 |
| A_H20_L16384_d8 | 20 | 1x8 + 16384 | 191.2 | 201.7 | 1.055 | 352.4 |
9.24 | 1.843 |
| A_H20_L16384_d15 | 20 | 1x15 + 16384 | 191.8 | 201.6 | 1.051 | 351.7 |
9.24 | 1.834 |
| A_H20_L32768_d0 | 20 | 32768 | 351.6 | 371.1 | 1.056 | 733.0 | 9.28 |
2.085 |
| A_H20_L32768_d1 | 20 | 1 + 32768 | 351.6 | 371.7 | 1.057 | 941.2 |
9.28 | 2.677 |
| A_H20_L32768_d4 | 20 | 1x4 + 32768 | 351.7 | 371.4 | 1.056 | 559.6 |
9.24 | 1.591 |
| A_H20_L32768_d8 | 20 | 1x8 + 32768 | 351.8 | 371.7 | 1.057 | 658.5 |
9.24 | 1.872 |
| A_H20_L32768_d15 | 20 | 1x15 + 32768 | 352.3 | 371.5 | 1.055 | 650.7 |
9.24 | 1.847 |
| A_H20_L65536_d0 | 20 | 65536 | 705.0 | 743.8 | 1.055 | 1464.2 | 9.24 |
2.077 |
| A_H20_L65536_d1 | 20 | 1 + 65535 | 704.9 | 742.6 | 1.054 | 1897.4 |
9.24 | 2.692 |
| A_H20_L65536_d4 | 20 | 1x4 + 65532 | 706.1 | 745.1 | 1.055 | 1037.8 |
9.24 | 1.470 |
| A_H20_L65536_d8 | 20 | 1x8 + 65528 | 706.8 | 745.5 | 1.055 | 1188.2 |
9.24 | 1.681 |
| A_H20_L65536_d15 | 20 | 1x15 + 65521 | 715.2 | 752.7 | 1.052 | 1313.8
| 9.24 | 1.837 |
| B_H20 | 20 | 65536 | 721.4 | 761.2 | 1.055 | 1529.9 | 9.24 | 2.121 |
| C_H20 | 20 | 36864 + 28672 | 715.4 | 759.6 | 1.062 | 1759.4 | 9.28 |
2.459 |
| A_H40_L8192_d0 | 40 | 8192 | 209.8 | 221.5 | 1.056 | 430.8 | 9.28 |
2.053 |
| A_H40_L8192_d1 | 40 | 1 + 8192 | 210.3 | 221.7 | 1.054 | 243.8 | 9.24
| 1.159 |
| A_H40_L8192_d4 | 40 | 1x4 + 8192 | 210.6 | 221.7 | 1.053 | 625.0 |
9.28 | 2.968 |
| A_H40_L8192_d8 | 40 | 1x8 + 8192 | 210.6 | 221.5 | 1.052 | 345.0 |
9.24 | 1.638 |
| A_H40_L8192_d15 | 40 | 1x15 + 8192 | 216.6 | 228.5 | 1.055 | 361.3 |
9.28 | 1.668 |
| A_H40_L16384_d0 | 40 | 16384 | 342.9 | 359.9 | 1.050 | 821.1 | 9.28 |
2.395 |
| A_H40_L16384_d1 | 40 | 1 + 16384 | 343.0 | 360.6 | 1.051 | 427.3 |
9.24 | 1.246 |
| A_H40_L16384_d4 | 40 | 1x4 + 16384 | 348.6 | 367.0 | 1.053 | 544.0 |
9.24 | 1.560 |
| A_H40_L16384_d8 | 40 | 1x8 + 16384 | 356.3 | 375.0 | 1.052 | 653.9 |
9.24 | 1.835 |
| A_H40_L16384_d15 | 40 | 1x15 + 16384 | 372.5 | 390.8 | 1.049 | 673.2 |
9.24 | 1.807 |
| A_H40_L32768_d0 | 40 | 32768 | 691.5 | 732.4 | 1.059 | 1634.1 | 9.24 |
2.363 |
| A_H40_L32768_d1 | 40 | 1 + 32768 | 690.2 | 730.4 | 1.058 | 787.1 |
9.24 | 1.140 |
| A_H40_L32768_d4 | 40 | 1x4 + 32768 | 692.7 | 732.8 | 1.058 | 1014.3 |
9.24 | 1.464 |
| A_H40_L32768_d8 | 40 | 1x8 + 32768 | 702.1 | 743.5 | 1.059 | 1299.0 |
9.24 | 1.850 |
| A_H40_L32768_d15 | 40 | 1x15 + 32768 | 717.4 | 759.6 | 1.059 | 1320.6
| 9.24 | 1.841 |
| A_H40_L65536_d0 | 40 | 65536 | 1379.5 | 1457.7 | 1.057 | 3272.5 | 9.24
| 2.372 |
| A_H40_L65536_d1 | 40 | 1 + 65535 | 1379.3 | 1456.4 | 1.056 | 1525.0 |
9.24 | 1.106 |
| A_H40_L65536_d4 | 40 | 1x4 + 65532 | 1382.2 | 1461.0 | 1.057 | 1999.8
| 9.24 | 1.447 |
| A_H40_L65536_d8 | 40 | 1x8 + 65528 | 1399.1 | 1480.6 | 1.058 | 2621.9
| 9.24 | 1.874 |
| A_H40_L65536_d15 | 40 | 1x15 + 65521 | 1412.3 | 1491.8 | 1.056 |
2646.5 | 9.24 | 1.874 |
| B_H40 | 40 | 65536 | 1418.1 | 1503.0 | 1.060 | 3374.2 | 9.28 | 2.379 |
| C_H40 | 40 | 36864 + 28672 | 1433.7 | 1526.9 | 1.065 | 1631.8 | 9.24 |
1.138 |
| A_H80_L8192_d0 | 80 | 8192 | 341.7 | 360.1 | 1.054 | 435.2 | 9.28 |
1.274 |
| A_H80_L8192_d1 | 80 | 1 + 8192 | 343.0 | 360.9 | 1.052 | 472.4 | 9.24
| 1.377 |
| A_H80_L8192_d4 | 80 | 1x4 + 8192 | 354.4 | 373.7 | 1.054 | 640.8 |
9.28 | 1.808 |
| A_H80_L8192_d8 | 80 | 1x8 + 8192 | 370.3 | 389.4 | 1.052 | 651.5 |
9.28 | 1.760 |
| A_H80_L8192_d15 | 80 | 1x15 + 8192 | 401.2 | 421.8 | 1.051 | 676.5 |
9.28 | 1.686 |
| A_H80_L16384_d0 | 80 | 16384 | 676.0 | 715.5 | 1.058 | 804.5 | 9.24 |
1.190 |
| A_H80_L16384_d1 | 80 | 1 + 16384 | 675.5 | 715.0 | 1.058 | 842.2 |
9.24 | 1.247 |
| A_H80_L16384_d4 | 80 | 1x4 + 16384 | 688.6 | 727.3 | 1.056 | 1267.3 |
9.24 | 1.841 |
| A_H80_L16384_d8 | 80 | 1x8 + 16384 | 709.0 | 749.5 | 1.057 | 1287.0 |
9.24 | 1.815 |
| A_H80_L16384_d15 | 80 | 1x15 + 16384 | 737.0 | 778.5 | 1.056 | 1317.9
| 9.24 | 1.788 |
| A_H80_L32768_d0 | 80 | 32768 | 1334.8 | 1412.4 | 1.058 | 1489.7 | 9.28
| 1.116 |
| A_H80_L32768_d1 | 80 | 1 + 32768 | 1333.7 | 1410.8 | 1.058 | 1605.1 |
9.28 | 1.203 |
| A_H80_L32768_d4 | 80 | 1x4 + 32768 | 1357.8 | 1437.6 | 1.059 | 2531.2
| 9.28 | 1.864 |
| A_H80_L32768_d8 | 80 | 1x8 + 32768 | 1383.8 | 1464.9 | 1.059 | 2561.4
| 9.28 | 1.851 |
| A_H80_L32768_d15 | 80 | 1x15 + 32768 | 1411.1 | 1488.0 | 1.054 |
2579.2 | 9.28 | 1.828 |
| A_H80_L65536_d0 | 80 | 65536 | 2676.0 | 2820.7 | 1.054 | 2911.3 | 9.28
| 1.088 |
| A_H80_L65536_d1 | 80 | 1 + 65535 | 2685.3 | 2855.6 | 1.063 | 3107.2 |
9.28 | 1.157 |
| A_H80_L65536_d4 | 80 | 1x4 + 65532 | 2715.8 | 2888.4 | 1.064 | 5128.6
| 9.28 | 1.888 |
| A_H80_L65536_d8 | 80 | 1x8 + 65528 | 2726.0 | 2878.5 | 1.056 | 5100.9
| 9.28 | 1.871 |
| A_H80_L65536_d15 | 80 | 1x15 + 65521 | 2754.5 | 2908.8 | 1.056 |
5137.2 | 9.28 | 1.865 |
| B_H80 | 80 | 65536 | 2848.3 | 3026.2 | 1.062 | 3138.2 | 9.28 | 1.102 |
| C_H80 | 80 | 36864 + 28672 | 2860.5 | 3047.5 | 1.065 | 3217.6 | 9.24 |
1.125 |
| A_H24_L8192_d0 | 24 | 8192 | 120.8 | 127.0 | 1.051 | 257.1 | 9.28 |
2.127 |
| A_H24_L16384_d0 | 24 | 16384 | 225.0 | 237.7 | 1.056 | 461.8 | 9.28 |
2.052 |
| A_H24_L32768_d0 | 24 | 32768 | 437.6 | 464.7 | 1.062 | 907.4 | 9.28 |
2.073 |
| A_H80_L1024_d1 | 80 | 1 + 1024 | 84.0 | 90.1 | 1.073 | 106.5 | 9.28 |
1.268 |
| A_H80_L1024_d2 | 80 | 1x2 + 1024 | 87.4 | 91.1 | 1.043 | 106.8 | 9.28
| 1.222 |
| A_H80_L1024_d4 | 80 | 1x4 + 1024 | 87.2 | 91.2 | 1.047 | 125.6 | 9.28
| 1.440 |
| A_H80_L1024_d8 | 80 | 1x8 + 1024 | 87.4 | 91.3 | 1.045 | 136.9 | 9.24
| 1.567 |
| A_H80_L1024_d16 | 80 | 1x16 + 1024 | 114.8 | 121.5 | 1.058 | 172.5 |
9.24 | 1.502 |
| A_H80_L2048_d1 | 80 | 1 + 2048 | 156.3 | 167.3 | 1.070 | 188.5 | 9.28
| 1.206 |
| A_H80_L2048_d2 | 80 | 1x2 + 2048 | 158.9 | 170.6 | 1.073 | 180.2 |
9.28 | 1.134 |
| A_H80_L2048_d4 | 80 | 1x4 + 2048 | 158.7 | 166.8 | 1.051 | 197.6 |
9.24 | 1.245 |
| A_H80_L2048_d8 | 80 | 1x8 + 2048 | 158.7 | 166.3 | 1.048 | 209.1 |
9.24 | 1.318 |
| A_H80_L2048_d16 | 80 | 1x16 + 2048 | 159.5 | 167.2 | 1.048 | 239.5 |
9.24 | 1.501 |
| A_H80_L4096_d0 | 80 | 4096 | 219.3 | 231.7 | 1.056 | 247.4 | 9.28 |
1.128 |
| A_H80_L4096_d1 | 80 | 1 + 4096 | 219.7 | 231.7 | 1.055 | 286.1 | 9.24
| 1.303 |
| A_H80_L4096_d2 | 80 | 1x2 + 4096 | 219.6 | 231.7 | 1.055 | 325.0 |
9.28 | 1.480 |
| A_H80_L4096_d4 | 80 | 1x4 + 4096 | 219.9 | 231.5 | 1.053 | 344.7 |
9.28 | 1.567 |
| A_H80_L4096_d8 | 80 | 1x8 + 4096 | 220.2 | 231.8 | 1.053 | 355.6 |
9.28 | 1.615 |
| A_H80_L4096_d16 | 80 | 1x16 + 4096 | 246.0 | 260.4 | 1.059 | 385.7 |
9.28 | 1.568 |
| A_H40_L1024_d1 | 40 | 1 + 1024 | 47.1 | 49.2 | 1.043 | 90.7 | 9.28 |
1.925 |
| A_H40_L1024_d2 | 40 | 1x2 + 1024 | 47.1 | 49.2 | 1.044 | 102.5 | 9.28
| 2.177 |
| A_H40_L1024_d4 | 40 | 1x4 + 1024 | 55.3 | 59.4 | 1.074 | 103.2 | 9.28
| 1.865 |
| A_H40_L1024_d8 | 40 | 1x8 + 1024 | 55.4 | 59.4 | 1.073 | 86.3 | 9.24 |
1.560 |
| A_H40_L1024_d16 | 40 | 1x16 + 1024 | 67.6 | 71.4 | 1.057 | 108.5 |
9.24 | 1.606 |
| A_H40_L2048_d1 | 40 | 1 + 2048 | 75.8 | 79.8 | 1.053 | 186.4 | 9.28 |
2.460 |
| A_H40_L2048_d2 | 40 | 1x2 + 2048 | 75.5 | 79.5 | 1.053 | 134.0 | 9.28
| 1.775 |
| A_H40_L2048_d4 | 40 | 1x4 + 2048 | 75.8 | 79.8 | 1.053 | 178.1 | 9.28
| 2.351 |
| A_H40_L2048_d8 | 40 | 1x8 + 2048 | 93.0 | 98.3 | 1.057 | 122.0 | 9.24
| 1.311 |
| A_H40_L2048_d16 | 40 | 1x16 + 2048 | 92.7 | 97.8 | 1.055 | 137.5 |
9.24 | 1.483 |
| A_H40_L4096_d1 | 40 | 1 + 4096 | 119.8 | 126.6 | 1.057 | 178.2 | 9.28
| 1.488 |
| A_H40_L4096_d2 | 40 | 1x2 + 4096 | 119.6 | 126.7 | 1.059 | 202.9 |
9.28 | 1.696 |
| A_H40_L4096_d4 | 40 | 1x4 + 4096 | 119.9 | 126.9 | 1.058 | 322.2 |
9.28 | 2.686 |
| A_H40_L4096_d8 | 40 | 1x8 + 4096 | 120.5 | 126.9 | 1.053 | 198.1 |
9.28 | 1.644 |
| A_H40_L4096_d16 | 40 | 1x16 + 4096 | 127.4 | 133.8 | 1.051 | 210.5 |
9.24 | 1.653 |
| A_H24_L1024_d1 | 24 | 1 + 1024 | 36.9 | 38.9 | 1.056 | 77.6 | 9.24 |
2.105 |
| A_H24_L1024_d2 | 24 | 1x2 + 1024 | 37.1 | 39.9 | 1.075 | 90.1 | 9.24 |
2.431 |
| A_H24_L1024_d4 | 24 | 1x4 + 1024 | 37.6 | 40.7 | 1.083 | 94.2 | 9.24 |
2.507 |
| A_H24_L1024_d8 | 24 | 1x8 + 1024 | 37.9 | 40.7 | 1.072 | 102.4 | 9.28
| 2.700 |
| A_H24_L1024_d16 | 24 | 1x16 + 1024 | 46.1 | 49.2 | 1.066 | 81.9 | 9.24
| 1.777 |
| A_H24_L1024_d32 | 24 | 1x32 + 1024 | 63.5 | 66.3 | 1.044 | 103.1 |
9.24 | 1.624 |
| A_H24_L1024_d64 | 24 | 1x64 + 1024 | 99.6 | 104.4 | 1.049 | 156.2 |
9.28 | 1.569 |
| A_H24_L2048_d1 | 24 | 1 + 2048 | 47.1 | 51.1 | 1.085 | 102.4 | 9.28 |
2.174 |
| A_H24_L2048_d2 | 24 | 1x2 + 2048 | 55.3 | 59.4 | 1.073 | 127.7 | 9.28
| 2.308 |
| A_H24_L2048_d4 | 24 | 1x4 + 2048 | 55.4 | 59.4 | 1.073 | 114.2 | 9.24
| 2.062 |
| A_H24_L2048_d8 | 24 | 1x8 + 2048 | 56.9 | 59.4 | 1.045 | 176.1 | 9.28
| 3.098 |
| A_H24_L2048_d16 | 24 | 1x16 + 2048 | 60.0 | 63.5 | 1.057 | 98.4 | 9.28
| 1.638 |
| A_H24_L2048_d32 | 24 | 1x32 + 2048 | 92.4 | 97.7 | 1.057 | 118.7 |
9.28 | 1.285 |
| A_H24_L4096_d1 | 24 | 1 + 4096 | 76.0 | 79.9 | 1.051 | 168.9 | 9.28 |
2.223 |
| A_H24_L4096_d2 | 24 | 1x2 + 4096 | 76.0 | 79.9 | 1.051 | 204.2 | 9.28
| 2.688 |
| A_H24_L4096_d4 | 24 | 1x4 + 4096 | 75.8 | 79.8 | 1.053 | 152.9 | 9.28
| 2.017 |
| A_H24_L4096_d8 | 24 | 1x8 + 4096 | 81.7 | 85.4 | 1.045 | 321.5 | 9.28
| 3.932 |
| A_H24_L4096_d16 | 24 | 1x16 + 4096 | 93.5 | 98.3 | 1.051 | 124.9 |
9.24 | 1.336 |
| A_H20_L1024_d1 | 20 | 1 + 1024 | 36.9 | 38.9 | 1.056 | 76.1 | 9.28 |
2.063 |
| A_H20_L1024_d4 | 20 | 1x4 + 1024 | 36.9 | 38.9 | 1.056 | 86.8 | 9.28 |
2.355 |
| A_H20_L1024_d16 | 20 | 1x16 + 1024 | 44.7 | 47.1 | 1.054 | 72.8 | 9.28
| 1.628 |
| A_H20_L1024_d32 | 20 | 1x32 + 1024 | 55.3 | 59.4 | 1.074 | 92.2 | 9.28
| 1.666 |
| A_H20_L1024_d64 | 20 | 1x64 + 1024 | 86.2 | 90.2 | 1.047 | 138.2 |
9.24 | 1.604 |
| A_H20_L2048_d16 | 20 | 1x16 + 2048 | 55.3 | 59.4 | 1.074 | 86.0 | 9.28
| 1.555 |
| A_H20_L2048_d32 | 20 | 1x32 + 2048 | 73.7 | 77.8 | 1.056 | 108.2 |
9.24 | 1.467 |
| **40 additional workloads** | | | | | | | | |
| A_H80_L1024_d0 | 80 | 1024 | 83.1 | 88.1 | 1.060 | 98.3 | 9.28 | 1.183
|
| A_H80_L1024_d32 | 80 | 1x32 + 1024 | 160.0 | 168.1 | 1.051 | 257.3 |
9.24 | 1.608 |
| A_H80_L1024_d64 | 80 | 1x64 + 1024 | 236.3 | 248.2 | 1.050 | 384.9 |
9.24 | 1.629 |
| A_H80_L2048_d0 | 80 | 2048 | 153.6 | 163.8 | 1.067 | 180.0 | 9.28 |
1.172 |
| A_H80_L2048_d32 | 80 | 1x32 + 2048 | 215.0 | 226.1 | 1.052 | 297.5 |
9.24 | 1.383 |
| A_H80_L2048_d64 | 80 | 1x64 + 2048 | 305.7 | 323.4 | 1.058 | 457.2 |
9.24 | 1.496 |
| A_H80_L4096_d32 | 80 | 1x32 + 4096 | 304.2 | 320.4 | 1.053 | 426.1 |
9.24 | 1.401 |
| A_H80_L4096_d64 | 80 | 1x64 + 4096 | 414.4 | 437.3 | 1.055 | 604.9 |
9.24 | 1.460 |
| A_H40_L1024_d0 | 40 | 1024 | 46.7 | 49.2 | 1.053 | 70.3 | 9.28 | 1.505
|
| A_H40_L1024_d32 | 40 | 1x32 + 1024 | 96.5 | 101.6 | 1.053 | 151.6 |
9.24 | 1.571 |
| A_H40_L1024_d64 | 40 | 1x64 + 1024 | 157.2 | 166.4 | 1.058 | 239.0 |
9.24 | 1.520 |
| A_H40_L2048_d0 | 40 | 2048 | 75.0 | 78.3 | 1.043 | 146.0 | 9.28 |
1.945 |
| A_H40_L2048_d32 | 40 | 1x32 + 2048 | 117.6 | 124.0 | 1.054 | 171.7 |
9.24 | 1.460 |
| A_H40_L2048_d64 | 40 | 1x64 + 2048 | 178.3 | 187.7 | 1.053 | 259.7 |
9.24 | 1.457 |
| A_H40_L4096_d0 | 40 | 4096 | 119.4 | 126.1 | 1.056 | 244.0 | 9.28 |
2.043 |
| A_H40_L4096_d32 | 40 | 1x32 + 4096 | 159.1 | 167.4 | 1.052 | 227.2 |
9.24 | 1.427 |
| A_H40_L4096_d64 | 40 | 1x64 + 4096 | 223.9 | 235.8 | 1.053 | 301.3 |
9.24 | 1.346 |
| A_H24_L1024_d0 | 24 | 1024 | 36.9 | 38.9 | 1.056 | 61.5 | 9.28 | 1.667
|
| A_H24_L2048_d0 | 24 | 2048 | 47.1 | 49.7 | 1.055 | 108.3 | 9.28 |
2.300 |
| A_H24_L2048_d64 | 24 | 1x64 + 2048 | 112.8 | 119.1 | 1.056 | 169.6 |
9.24 | 1.504 |
| A_H24_L4096_d0 | 24 | 4096 | 75.8 | 79.9 | 1.054 | 156.3 | 9.28 |
2.062 |
| A_H24_L4096_d32 | 24 | 1x32 + 4096 | 103.2 | 107.5 | 1.042 | 143.0 |
9.28 | 1.385 |
| A_H24_L4096_d64 | 24 | 1x64 + 4096 | 138.8 | 146.0 | 1.052 | 194.2 |
9.28 | 1.399 |
| A_H20_L1024_d0 | 20 | 1024 | 36.9 | 38.9 | 1.056 | 57.5 | 9.28 | 1.561
|
| A_H20_L1024_d2 | 20 | 1x2 + 1024 | 36.9 | 38.9 | 1.056 | 89.9 | 9.28 |
2.438 |
| A_H20_L1024_d8 | 20 | 1x8 + 1024 | 37.0 | 39.0 | 1.055 | 102.4 | 9.24
| 2.771 |
| A_H20_L2048_d0 | 20 | 2048 | 46.5 | 49.2 | 1.057 | 100.3 | 9.28 |
2.157 |
| A_H20_L2048_d1 | 20 | 1 + 2048 | 47.1 | 49.2 | 1.043 | 100.1 | 9.28 |
2.124 |
| A_H20_L2048_d2 | 20 | 1x2 + 2048 | 47.1 | 49.2 | 1.043 | 126.8 | 9.28
| 2.691 |
| A_H20_L2048_d4 | 20 | 1x4 + 2048 | 47.1 | 49.2 | 1.044 | 114.1 | 9.28
| 2.422 |
| A_H20_L2048_d8 | 20 | 1x8 + 2048 | 55.3 | 59.4 | 1.074 | 181.8 | 9.28
| 3.288 |
| A_H20_L2048_d64 | 20 | 1x64 + 2048 | 96.5 | 102.2 | 1.058 | 151.6 |
9.24 | 1.570 |
| A_H20_L4096_d0 | 20 | 4096 | 66.8 | 69.6 | 1.042 | 147.5 | 9.28 |
2.207 |
| A_H20_L4096_d1 | 20 | 1 + 4096 | 66.8 | 69.6 | 1.042 | 163.8 | 9.28 |
2.452 |
| A_H20_L4096_d2 | 20 | 1x2 + 4096 | 66.9 | 69.6 | 1.041 | 195.8 | 9.28
| 2.928 |
| A_H20_L4096_d4 | 20 | 1x4 + 4096 | 66.8 | 69.6 | 1.042 | 146.7 | 9.24
| 2.197 |
| A_H20_L4096_d8 | 20 | 1x8 + 4096 | 67.5 | 70.0 | 1.037 | 125.7 | 9.28
| 1.864 |
| A_H20_L4096_d16 | 20 | 1x16 + 4096 | 75.8 | 79.7 | 1.052 | 133.6 |
9.24 | 1.763 |
| A_H20_L4096_d32 | 20 | 1x32 + 4096 | 92.8 | 97.2 | 1.048 | 142.9 |
9.24 | 1.540 |
| A_H20_L4096_d64 | 20 | 1x64 + 4096 | 118.2 | 123.2 | 1.043 | 176.5 |
9.24 | 1.494 |
| **Geomean, 147 owner workloads** | | | | | 1.056 | | | 1.788 |
| **Geomean, 40 additional workloads** | | | | | 1.052 | | | 1.773 |
| **Geomean, all 187 workloads** | | | | | 1.055 | | | 1.785 |
| **Minimum, all 187 workloads** | | | | | 1.036 (A_H10_L8192_d15) | | |
1.088 (A_H80_L65536_d0) |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added prebuilt support for newer GPU architectures, including builds
targeting CUDA 12.8 and 12.9.
* **Improvements**
* Updated GPU processing to use precomputed values in eligible cases
while retaining fallback calculations for other inputs.
  * Increased available shared memory for the updated processing paths.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [ffb23b4](https://github.com/flashinfer-ai/flashinfer/commit/ffb23b4df74708d327434c86c63848de0e7e1e0a)

- **作者**: Kaixi
- **时间**: 2026-12-01T18:36:59Z
- **提交信息**: perf(moe): single-launch routingCustom kernels for small batches (256 experts, top-8) (#7442)

<!-- .github/pull_request_template.md -->

## 📌 Description

With 256 experts and top-8, `routingCustom::run` now routes 1-48 tokens
in one kernel launch on SM10x (B200 / GB200 / B300 / GB300); other
architectures keep the existing kernels. This covers DeepSeek-V3-style
routing from logits (SigmoidBias + ScaledSumNormalize, `n_group <= 1`;
also MiniMax2) and precomputed top-k (ids or packed). From logits, these
calls used to run the static-block kernel (≤ 4 tokens), the dyn-block
kernel (5-16) or the two-launch split path (block-scores + post-TopK,
17+). Precomputed top-k used the static-block or dyn-block kernel (≤ 8
tokens) or the block permutation kernel (9+).

Every trtllm-gen MoE op that routes through `Routing::Runner` uses it
(fused and routed MoE, `trtllm_gen_routing`). There is no API change,
and the outputs are bit-identical: expert ids, weights, permutation
metadata and MoE output. The one exception is precomputed top-k with
duplicate expert ids (see Reviewer Notes).

- **Bitsets instead of tables.** One token bitset per expert in shared
memory replaces the per-(token, expert) tables.
  - One warp per token selects the top-8 and sets its bit.
- One thread per expert counts (popc), scans, and writes the CTA maps
and tile padding.
- One thread per (token, k) places the row, in ascending token order
inside an expert (as the block kernels do).
- **1-18 tokens:** `routingIndicesSmallBatchKernel`, one CTA running the
policy's own `applyForLane` top-k.
- The cheaper top-k below is not used here. With the shared expert on a
side stream, faster routing lets FC1 take the SMs first, and that made a
GB300 decode step slower at 18 tokens.
- **19-48 tokens:** `routingIndicesSmallBatchClusterKernel`, a 2-CTA
cluster. From 49 tokens the existing kernels serve the call; there this
kernel was not faster in the MoE call.
- Each CTA takes half of the tokens and reads the other CTA's bitsets
through DSMEM.
- Its top-k uses the same keys, but costs less: 8 contiguous experts per
lane and vector loads of the logits.
- **PDL.** Both kernels read every input after
`cudaGridDependencySynchronize()`, the routing bias included, and
trigger dependents with `triggerDependentLaunchAfterWrites()` (#8610)
after the last store of every thread. Triggering right after the wait,
as the block kernels do (#6546), was 4-6 µs slower per MoE call with the
shared expert on a default-priority side stream.
- **Kill switch.** `FLASHINFER_ROUTING_SMALL_BATCH_KERNEL=0` restores
the previous kernels. It is read per call so the test can compare both
paths in one process, and it is documented in
`docs/development/environment_variables.md`.

### Performance

GB300, `python benchmarks/bench_trtllm_gen_routing_small_batch.py`,
against current main:
- timing: CUDA graph of 20 calls, median of 30 replays, 3 rounds in
alternating order;
- routing: DeepSeek-V3 (fp32 logits, `n_group` 1, scale 2.5);
- MoE: NVFP4, hidden 6144, intermediate 512, 256 experts, top-8;
precomputed top-k through `trtllm_fp4_block_scale_routed_moe`.

µs per call, main → this PR:

| tokens | routing alone | MoE call | MoE call, precomputed top-k | MoE
+ shared expert on a side stream |
|---:|---:|---:|---:|---:|
| 1 | 3.21 → 2.95 | 12.87 → 12.75 | 11.93 → 12.23 | 16.39 → 16.68 |
| 6 | 3.91 → 3.38 | 42.86 → 42.51 | 41.50 → 41.82 | 56.22 → 50.24 |
| 12 | 4.88 → 3.67 | 67.72 → 66.81 | 65.62 → 65.40 | 83.99 → 74.30 |
| 16 | 5.72 → 4.07 | 71.87 → 70.60 | 69.23 → 69.23 | 87.87 → 78.56 |
| 18 | 4.83 → 4.43 | 82.50 → 81.39 | 79.90 → 79.74 | 90.09 → 90.39 |
| 19 | 4.83 → 4.01 | 80.13 → 78.68 | 77.35 → 77.20 | 86.88 → 86.32 |
| 24 | 4.82 → 4.22 | 84.66 → 83.58 | 82.18 → 82.00 | 92.15 → 91.58 |
| 32 | 5.14 → 4.70 | 102.05 → 100.94 | 99.35 → 98.98 | 110.23 → 109.09 |
| 40 | 4.91 → 5.15 | 111.55 → 111.34 | 108.66 → 108.55 | 120.28 → 119.46
|
| 48 | 5.45 → 5.66 | 125.21 → 124.76 | 121.95 → 121.74 | 133.75 → 132.83
|

Where this PR wins:
- **MoE call:** faster at every count from 1 to 48 tokens, by 0.1-1.5 µs
(1.1-1.5 µs at 16-32 tokens).
- **Routing alone** (back-to-back calls): 0.2-1.7 µs faster at 1-32
tokens.
- **Side stream, default priority:** 5.0-9.7 µs faster at 3-16 tokens,
and 0.6-1.1 µs at 19-48. Main's block kernels trigger right after their
wait, which lets FC1 take the SMs ahead of the shared expert.
- **Side stream, high priority** (separate run,
`torch.cuda.Stream(priority=-1)`): 2.1-3.5 µs faster at 5-12 tokens and
1.5-2.0 µs at 24-32.

Where it is even or slower:
- **Precomputed top-k:** 0.3-0.4 µs slower at 1-8 tokens, where main's
block kernels trigger dependents at their start; even or up to 0.4 µs
faster at 12-48.
- **Routing alone:** within 0.3 µs at 33-39 tokens, and 0.1-0.7 µs
slower at 40-48, where the split path overlaps consecutive routing
calls.
- **Side stream:** 0.3 µs slower at 1 and 18 tokens with default
priority. With high priority, 0.5 µs slower at 1 token and even at 18,
40 and 48; this row varies by about 1 µs between runs (another run
measured 1.0 µs slower at 18 tokens).
- **From 49 tokens** both paths run the same kernels (within 0.06 µs).

The PDL contract has a cost. The barrier and fence before the trigger
cost about 0.5 µs per routing call, and reading the bias after the wait
costs 0.3-0.5 µs per MoE call at 19-48 tokens. Both are included above.

**End to end.** These numbers come from an SGLang deployment of a
GLM-5-class NVFP4 MoE model (TP4, EAGLE decode, GB300). It ran on
FlashInfer v0.7.2 and was compared against v0.7.2's routing, so it was
measured before main's #6546 and before the changes above.
- Decode step −2.7% at 5 rows and −1.1% at 6 rows, with the shared
expert on a high-priority side stream.
- About 0 to −0.4% at 10-24 rows.
- At 24-48 rows, −0.2% to −1.4% for the 2-CTA kernel against the
single-CTA one.

## 🔍 Related Issues

None. Related: #6546 (PDL trigger in the block kernels), #6555
(split-path dispatch rule), #8610 (routing outputs published before the
PDL trigger), #8495 (block permutation for precomputed top-k).

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Ran `pre-commit run --files` on the
changed files; all hooks pass.)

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
reviewers may adjust): `tests/moe/test_trtllm_gen_routing_small_batch.py
tests/moe/test_trtllm_gen_routing.py
tests/moe/test_trtllm_gen_routed_fused_moe.py
tests/moe/test_trtllm_gen_moe_pdl_ordering.py`

New file `tests/moe/test_trtllm_gen_routing_small_batch.py` (**152
passed**). It runs both paths in one process and covers:
- routing from logits and from precomputed ids / packed top-k, at 1-56
tokens:
  - DeepSeek-V3 and MiniMax2;
  - fp32 / bf16 logits and bias;
  - tiles 8-256, including 192;
  - expert-parallel windows;
  - tie, cancellation and hot-expert inputs;
  - checks: ids, weights (bitwise), CTA maps, padding and permutation;
- duplicate and invalid ids;
- kernel selection at 1 / 6 / 16 / 18 / 19 / 32 / 48 / 49 tokens;
- NVFP4 MoE output, bitwise: finalized and deferred, routed MoE, every
tile's first config, and CUDA-graph replay.

Regression: `tests/moe/test_trtllm_gen_routing.py` and
`tests/moe/test_trtllm_gen_routed_fused_moe.py`, **1065 passed, 24
skipped**; `tests/moe/test_trtllm_gen_moe_pdl_ordering.py` passed.

PDL ordering at small batches (scripts not in the PR):
- the back-to-back loop of `test_trtllm_gen_moe_pdl_ordering.py`
(workspace filled with 0xFF before every call) at 1-64 tokens, with
precomputed top-k and from DeepSeek-V3 logits: 0 wrong calls, with the
new kernels on and off;
- a producer that triggers its dependents, spins, then writes one bias
element (`late_store` from `tests/utils/test_helpers/pdl.py`), followed
by routing with PDL: 0 of 128 runs used the old bias (the previous
revision, which read the bias before the wait: 92 of 128, at 19-64
tokens).

Tested on GB300 (sm_103a). SM100 shares the architecture but was not
run; other architectures keep the existing kernels. Compile-checked
only: `trtllm_gen_routing` for sm_100a and sm_120f, and `moe_utils` for
sm_80, sm_90a, sm_100a and sm_120f (it compiles these sources; the
cluster kernel is behind `__CUDA_ARCH__ >= 900`, and dispatch requires
SM10x).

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

- **Duplicate expert ids** in precomputed top-k are now routed once,
from the lowest k. Before, the previous kernels disagreed: the block
kernels keep one copy, chosen by a race, and the block permutation
kernel routes every copy.
- **Order inside an expert.** From 17 tokens from logits and from 9
tokens for precomputed top-k, the previous path orders tokens inside an
expert by shared-memory atomics; the new kernels use ascending token
order. The MoE outputs are identical.
- **Resources (sm_103a), 10 instances per module:** at most 48
registers, at most 5.2 KB static shared memory, no stack or local
memory.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added a faster routing path for eligible small-batch TRT-LLM MoE
workloads on SM10x GPUs, supporting 1–48 tokens, 256 experts, and top-8
routing.
* Eligible workloads use the new path by default. Set
`FLASHINFER_ROUTING_SMALL_BATCH_KERNEL=0` or `off` to use the existing
routing path instead.
* **Documentation**
* Added the new setting and its eligibility requirements to the
environment-variable reference.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [521f5fa](https://github.com/flashinfer-ai/flashinfer/commit/521f5fa823c7efdfa89f6917a6a8ddf0535d1676)

- **作者**: Yang Xu
- **时间**: 2026-12-01T17:46:19Z
- **提交信息**: feat(attention): one measured paged-prefill auto rule for B200 / B300 (#10235)

## 📌 Description

`BatchPrefillWithPagedKVCacheWrapper(backend="auto")` on B200 / B300
sends causal 16-bit paged prefill to cuDNN through three hand-written
domains: a D128 prefix / extension box, a D256 GQA prefix box, and full
prefill. Together they admit a small part of the shapes where cuDNN is
faster. This PR replaces all three with one measured rule.

**The rule** (`_blackwell_paged_auto_cudnn`). Route to cuDNN when all of
these hold:
- SM100 or SM103, q / kv / o all bf16 or all fp16.
- D64 / D128 / D256, each gated on the FE capability it needs.
- HND or NHD layout, page 16 / 32 / 64.
- 8-64 query heads, with the group dividing evenly.
- The attended causal work, `hq * sum(q * kv - q * (q - 1) / 2)`, is at
least 4 Mi.

Short-query batches, where every request is 128 tokens or fewer, have
five extra conditions:
- HND layout.
- A power-of-two group.
- At most 64 requests.
- A cache of at least 2K tokens.
- At D64 / D256, a cache of at most 32K.

Outside those conditions, cuDNN's short-row plans run on the backend
engine or unsplit, and FA2 is faster.

**What is unchanged.**
- Host-metadata contract: the rule never reads device lengths back to
the host. With device-only lengths it bounds the work by the
declaration.
- The call-site guards: causal only; no window, sinks, soft cap or
custom mask.
- The `_cudnn_supports_paged_auto` runtime gate.

## Measurements

**Setup.**
- `benchmarks/`-style harness, eager `run()` back to back (what an eager
vLLM prefill sees); CUDA-graph replay agrees.
- Shapes are vLLM chunked prefill, called the way vLLM calls `plan()`:
CPU `qo_indptr` / `paged_kv_indptr` / `last_page_len` / `seq_lens`, no
block tables, no max lengths.
- 973 cases. Head configs: llama3.2-1b, llama3.1-8b, llama3.1-70b TP8,
qwen3-32b TP4, qwen3-14b (group 5), gemma3-12b, qwen3.5. Pages 16 / 32 /
64, HND / NHD.
- Shape families: chunks over 0-96K prefixes; multi-request chunks of a
2K / 8K token budget; mixed batches; short Q over 8K-128K caches; full
prefills.
- A quarter of the cases were held out from fitting.
- A second set of 96 cases was added after fitting: 32-128 short prompts
per batch, fp16, page 32 NHD, 64 heads, groups 2 / 8.
- Two software stacks:
- **released**: `nvidia-cudnn-frontend` 1.33.0 + `nvidia-cudnn-cu13`
9.28.1.4 from PyPI;
  - **develop**: cudnn-frontend develop + cuDNN 9.30.

**This PR's `auto` vs main's `auto`**, geomean time ratio (lower is
better):

| | B200 released | B200 develop | B300 released | B300 develop |
|---|---:|---:|---:|---:|
| main sweep, 973 cases | 0.49 | 0.49 | 0.42 | 0.41 |
| this branch measured, 327 holdout + added cases | 0.54 | 0.54 | 0.45 |
0.44 |
| cases more than 10% slower than main | 10 / 5 | 5 / 2 | 8 / 4 | 3 / 2
|

Notes on the table:
- The branch rows measure this branch's `auto` directly. On every case,
its route equals the offline rule's route.
- Output matches FA2 within 0.016 (bf16).
- Admitted cases: 810 / 973. On those, cuDNN takes 0.24-0.58 of FA2's
time per class (geomean).
- For reference, the same admitted cases against
`trtllm_batch_context_with_kv_cache`: cuDNN is 0.65 (B200) / 0.70 (B300)
geomean, faster on 625 / 690 and 531 / 690 cases.

**What still loses** (all short query, small absolute time):
- One request of 16 tokens over a 128K cache with 8 query heads: about
2x, about 35 us. cuDNN's split is too narrow for that few heads.
- D64 with 128-256-token requests on the released stack: 1.3-1.5x;
cudnn-frontend develop fixes these.

The data behind the short-query guards (cuDNN / FA2, eager):

| class | B200 | B300 |
|---|---:|---:|
| D128 NHD, q <= 128 | 2.57 (worst 21.6) | 3.28 (worst 21.2) |
| D128 group 5, q <= 128 | 1.76 | 1.56 |
| q = kv <= 128 (fresh short prompts), all D | 1.2-1.85 | 1.3-1.83 |
| D128 128 requests of q32 over 4K | 2.25 | 2.27 |
| D64 / D256 q <= 128 over > 32K, released stack | 2.03 / 1.24 | 6.95 /
1.22 |

The NHD case is tracked as NVIDIA/cudnn-frontend#3038 (single_q is not
offered for an NHD pool). When the cuDNN side is fixed, the matching
guard can go.

## Ledger

**Benefit.**
- 810 of 973 swept chunked-prefill shapes now use cuDNN on B200 / B300;
main admitted 169 (B200) and 85 (B300).
- Time on the swept shapes drops by half or more: geomean 0.41-0.49.

**Cost.**
- Product code: +62 / -250.
- Tests: +358 / -650.
- Concepts: one rule replaces three domains.
- `_cudnn_supports_paged_gqa_auto` +
`_cudnn_supports_paged_full_prefill_auto` become
`_cudnn_supports_paged_auto_head_dim`.
- Removed: the D128 bounded-prefix branch and its 8 Mi / 16 Mi floors,
the D256 batch / Q / KV boxes, and the full-prefill boxes.
  - New guards: the five short-query conditions.
  - From review:
- Graph-mode `auto` without caller block tables keeps FA2 when its owned
block table would exceed 256 MiB (`_CUDNN_OWNED_BLOCK_TABLE_BYTES`).
- The owned table is padded to the largest KV bucket its reserved
indices can reach. This replaces the hard-coded 32K bound tied to the
old admission.

## 🔍 Related Issues

- NVIDIA/cudnn-frontend#3038: single_q is not offered for an NHD pool.
- #7559 (SM107 paged auto) edits the same function; it will need a
rebase onto this one.

## 🧪 Tests

- `tests/cpu/attention/test_paged_blackwell_auto.py` (new) asserts
properties of the rule:
- long chunks are admitted on every dim / layout / page / dtype / arch;
  - admission is monotone in cache length;
  - both sides of each short-query guard;
  - contract rejections;
  - paired lengths;
  - explicit query lengths use actual work;
  - no device read-back.
- It replaces four CPU files that pinned the old boxes.
- `tests/attention/test_cudnn_paged_auto_boundaries.py` checks both
sides of every guard on GPU, then checks the output against an FP64
oracle and after CUDA-graph replay. It now also covers NHD, D64, pages
32 / 64 and group 5.
- Local results:
- CPU: 767 passed (`test_paged_blackwell_auto`,
`test_paged_query_lengths_contract`, `test_cudnn_prepared_contract`,
`test_paged_hopper_auto`).
- GPU: 96 passed on an SM100 part (`test_cudnn_paged_auto_boundaries`,
`test_cudnn_paged_full_prefill_auto`, `test_cudnn_paged_gqa_auto`).

Suggested CI targets: `tests/cpu/attention/test_paged_blackwell_auto.py
tests/attention/test_cudnn_paged_auto_boundaries.py
tests/attention/test_cudnn_paged_full_prefill_auto.py
tests/attention/test_cudnn_paged_gqa_auto.py
tests/attention/test_cudnn_wrapper_regressions.py`

## Not measured

- End-to-end serving. vLLM's SM10x default for 16-bit KV prefill is
`trtllm_batch_context_with_kv_cache`, so vLLM reaches this wrapper's
`auto` only with trtllm-gen off. Other callers of `auto` see the change
directly.
- Window, sinks, FP8 and RoPE: unchanged; still FA2.
- Caches longer than 128K, more than 128 requests, more than 64 heads.

<sub>note to self: claude::22b4c97e-6e60-4395-97c0-f789d807aa29 —
"Spectraweaver worker task S1" · task F1Ia</sub>

*Opened by an AI agent (Claude Code) on behalf of Yang Xu.*

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Automatic causal paged-prefill dispatch can select cuDNN for 64-,
128-, and 256-dimensional attention heads on supported Blackwell
hardware.
* Eligibility depends on workload size, query lengths, batch shape,
layout, data types, page size, and available metadata; short-query
workloads have additional constraints.
* CUDA graph workloads using internally managed block tables are subject
to a 256 MiB memory limit when selecting cuDNN.
* Workloads that do not meet cuDNN’s eligibility conditions continue to
use the alternative backend.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5e91620](https://github.com/flashinfer-ai/flashinfer/commit/5e91620b5da875e250a18ba16f808b6790b26e18)

- **作者**: eigen
- **时间**: 2026-12-01T17:38:42Z
- **提交信息**: perf(mla): offer Cake wide split-KV decode for two-row BF16 MLA at long KV under GB300 auto (#10237)

Two query rows of BF16 split-KV MLA decode now take the wide split count
(one wave of clusters) from max_seq_len 262144 on GB300 and from 131072 on
B200. GB300 backend="auto" offers Cake for page 32 / 64, q_len 2, with
sinks, at the 524288 sequence bucket.

Before the second tuning stage times Cake against the first stage's
winner, the tuner waits (at most 2 s) until NVML reports no software power
cap, so a throttled GPU no longer turns a sub-microsecond margin into
noise. Cached tuning calls, lookups, stream capture and the served path do
not wait.

### [25fab9d](https://github.com/flashinfer-ai/flashinfer/commit/25fab9d956e1c35b29552a877980d268f7dee3f2)

- **作者**: Yilin Zhang
- **时间**: 2026-12-01T09:53:43Z
- **提交信息**: feat(moe_ep): add SM90 WINT4 x AFP8 MegaMoE (#9320)

## 📌 Description

Add SM90 WINT4 × AFP8 MegaMoE with symmetric signed INT4 weights and
BF16 scales per 128 weights along K. The kernel reuses the MXFP4
pipeline and converts INT4 weights to FP8 through PRMT/XOR register
lookups.

Includes weight preprocessing and launch APIs, high-level backend
integration, automatic configuration selection with `knobs="auto"`,
configuration caching, offline tuning with `--dtype sm90_int4`, and
weight-layout/API documentation.

## 🔍 Related Issues

Builds on #7961.

## 🚀 Pull Request Checklist

- [x] Pre-commit and commit hooks installed.
- [x] `pre-commit run --all-files` passes.

## 🧪 Tests

- 204 CPU tests covering weight preprocessing, tuning, caching, and CLI
dispatch, including 12 WINT4-specific cases.
- 7 H200 tests covering exact FP8 conversion, end-to-end reference
correctness, and CUDA Graph replay passed on kernel revision `42a061ce`.
- Added 2 public multi-rank cases for raw/prepared weights, routing,
workspace reuse, and collective Graph replay (EP2/4/8); GPU execution is
pending available Hopper capacity.
- H200 EP2 automatic tuning, cache reload, and offline tuning smoke
tests passed on the autotuner integration commit (`76b6ba0a`).

## Reviewer Notes

### Performance

H200 ×2, EP2; hidden size 3072, intermediate size 1024, 256 experts,
top-k 8. All formats use FP8 activations and independently quantize the
same source weights. Each format's native autotuner searches its full
candidate domain; the selected configuration is measured with CUDA
Graphs.

| Tokens/rank | WINT4 (µs) | NVFP4 (µs) | MXFP4 (µs) |
|---:|---:|---:|---:|
| 128 | 233.82 | 229.39 | 219.12 |
| 512 | 296.68 | 283.70 | 279.06 |
| 2048 | 697.02 | 679.06 | 683.03 |
| 8192 | 2489.00 | 2401.04 | 2407.14 |

Latency covers fused dispatch, FC1, FC2, combine, and top-k reduction,
excluding preparation and JIT compilation. Measurements use 64 calls per
graph and 50 CUDA-event samples per round over five rotating rounds.
Each round takes the maximum of the two rank medians; the table reports
the median across rounds. All formats and token counts use the same H200
pair.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added Hopper SM90 MegaMoE support for signed INT4 weights with FP8
activations and BF16 output, including weight preprocessing and tuning.
* Added public APIs for configuring, running, and autotuning the INT4
path.
  * Added `sm90_int4` as a supported packed Hopper tuning option.
* **Documentation**
  * Added INT4 usage guidance and testing instructions.
* **Tests**
* Added coverage for weight preparation, conversion, correctness,
tuning, multirank execution, and CUDA graph replay.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [8ebb79d](https://github.com/flashinfer-ai/flashinfer/commit/8ebb79d90a21f3ba7b32795053ed3bcd31d95f19)

- **作者**: Yang Xu
- **时间**: 2026-12-01T08:54:14Z
- **提交信息**: Extend H100 paged attention auto layouts and page sizes (#9460)

<!-- .github/pull_request_template.md -->

## 📌 Description

Extend causal H100 D256 paged `backend="auto"` from HND/page16 to
HND/NHD and pages 16/32/64/128 for BF16 and FP16. Noncausal admission,
already on main through #9473, retains HND/page16. NHD or larger-page
workloads currently keep FA3 even when their query/KV work satisfies the
existing H100 admission rule.

**Performance qualification.** The 420 newly admitted cases improve
(table below). The 60 existing-cuDNN controls read 1.0057 in the
original study; the upper end of their 99% interval (1.0106) exceeded
the prospective 1.01 bound. They run code this PR does not change: the
same engine, knobs, name and workspace were recorded in all 60. Their
ratio also flips with run order (AB 1.011733, BA 0.999703). We therefore
read the control deviation as run-order noise, not a regression from
this change, and release the earlier HOLD on that basis.

The production change widens two storage-membership checks and keeps the
newly permitted storage combinations causal-only. The merge with main
explicitly rejects the unqualified noncausal NHD/larger-page
cross-product. The exact H100 80GB HBM3/132-SM target, native-FA3
requirement, actual paired-work floor, dtype/head/length limits, and
retained-graph behavior remain in place. Short-query FA2 and below-floor
FA3 cases remain native. Backend and FROST use the same FE graph
contract; no FE declaration-ranking or kernel change.

Complete independent study: 640 inputs, frozen before
implementation/performance analysis; every input retained. Warm
whole-graph CUDA-event replay and completed eager exclude compilation,
plan construction, first calls, and reference work. Intervals cluster
repeated dtype/storage cells by query/KV/head geometry.

| Group | Cases | Graph candidate/baseline, 99% interval | Completed
eager candidate/baseline, 99% interval |
|---|---:|---|---|
| New cuDNN routes | 420 | 0.732807 [0.706451, 0.759869] | 0.729657
[0.704341, 0.754826] |
| Existing cuDNN controls | 60 | 1.005700 [1.001401, 1.010586] |
1.004515 [1.000643, 1.009133] |
| Native controls | 160 | 1.002379 [0.997647, 1.008144] | 1.002414
[0.998312, 1.007423] |

Lower ratios are better. New routes improve graph replay by 1.365x and
completed eager by 1.371x. No group has a >5% slowdown persisting in
both orders; all other group/metric gates pass. Recorded
engine/knobs/name/workspace match in all 60 existing controls. Original
graph ratios differ by order (AB 1.011733, BA 0.999703), which shows
order dependence without establishing a policy cause or a noise-only
explanation. New-route host submission is 2.140x the baseline; these
component results do not establish serving TTFT gains.

Public reproduction examples below use H100 80GB HBM3/132 SMs, official
FE 1.32.3, verified loaded cuDNN 9.24.0.43, and Torch 2.14.1+cu130. B1,
D256, causal, HND; five warmups, 30 iterations, CUDA-event whole-graph
timing with the CLI's cold-L2 default. Compilation/startup is excluded.
All three examples were selected before execution and pass `--refcheck`,
with ordinary auto resolving to cuDNN. They supplement the full study.

| dtype / page | Hq/Hkv | Q/KV | FA3 (us) | auto/cuDNN (us) | Speedup |
|---|---|---|---:|---:|---:|
| bfloat16 / 32 | 48/48 | 1023/1023 | 98.386 | 79.634 | 1.235x |
| float16 / 64 | 32/8 | 65/16383 | 534.955 | 383.571 | 1.395x |
| bfloat16 / 128 | 16/1 | 65/16164 | 525.997 | 371.642 | 1.415x |

```bash
python benchmarks/flashinfer_benchmark.py --routine BatchPrefillWithPagedKVCacheWrapper --backends fa3 auto --batch_size 1 --s_qo 1023 --s_kv 1023 --num_qo_heads 48 --num_kv_heads 48 --head_dim_qk 256 --head_dim_vo 256 --page_size 32 --q_dtype bfloat16 --kv_dtype bfloat16 --causal --use_cuda_events --refcheck --num_iters 30 --dry_run_iters 5 -v
```

```bash
python benchmarks/flashinfer_benchmark.py --routine BatchPrefillWithPagedKVCacheWrapper --backends fa3 auto --batch_size 1 --s_qo 65 --s_kv 16383 --num_qo_heads 32 --num_kv_heads 8 --head_dim_qk 256 --head_dim_vo 256 --page_size 64 --q_dtype float16 --kv_dtype float16 --causal --use_cuda_events --refcheck --num_iters 30 --dry_run_iters 5 -v
```

```bash
python benchmarks/flashinfer_benchmark.py --routine BatchPrefillWithPagedKVCacheWrapper --backends fa3 auto --batch_size 1 --s_qo 65 --s_kv 16164 --num_qo_heads 16 --num_kv_heads 1 --head_dim_qk 256 --head_dim_vo 256 --page_size 128 --q_dtype bfloat16 --kv_dtype bfloat16 --causal --use_cuda_events --refcheck --num_iters 30 --dry_run_iters 5 -v
```

Verify `cudnn.__version__` and `cudnn.backend_version()` in the
benchmark process; the installed wheel alone does not identify the
loaded library. Leave `CUDNN_FRONTEND_ENABLE_FROST_ENGINES` unset. All
420 new routes selected backend engine 9 through normal FE selection in
this study.


## 🔍 Related Issues

Follows merged #9451 and #9453.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

Changed-file hooks passed as required by `AGENTS.md`; whole-repository
hooks were not run.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.). Previous-head targeted
CI passes; refreshed-head H100484/0 and CPU11,004/20-skipped pass; all
six AOT builds and three provider-lint lanes pass in completed
CI43549246494.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/attention/
tests/attention/test_cudnn_paged_hopper_auto.py`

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

- Refreshed H100 CI runtime: Python3.10.22, Torch2.13.0+cu129, FE1.32.2
and loaded cuDNN92400; author results above retain their original
environment. Nanobind shutdown diagnostics remain (3,764 instances /
2,996 keep_alive records); no leak-free or sanitizer qualification is
claimed.

- Refreshed merge head `8977d836aa6a34f5eb1ea762c0db6d282a116337`
incorporates main `9c50996794564e1e3b2a4b0683e9aa2bcc528df8`. A RED
regression caught 14 accidental noncausal layout/page admissions in
Git's textual auto-merge; the explicit mask/storage guard fixes them.
875 CPU attention tests and scoped hooks pass on official FE1.32.3 /
loaded cuDNN92400, without initializing CUDA.
- 5,184 direct helper comparisons prove causal decisions match the
original PR and noncausal decisions match landed main (2,592 each).
Main's wrapper/cache/metadata behavior and mask-replan test are
preserved. The composed GPU matrix passes all484 H100 selectors with
zero skips in actualCI43549246494; its node IDs exactly match the
collected set. The tested
merge9d8ded53/tree441dd74b460fa3b87875f66c0c794b9da86e30e4 equals this
publication tree. The same tested merge also passes 11,004 CPU tests
with 20 skips, including all 532 Hopper admission and 9 benchmark-order
tests. All six AOT builds, three provider-lint jobs and Test Results
Summary pass; actual CI43549246494 is complete/success. Independent
review remains pending. The schedule-only Report Main Status job is
skipped as expected for this PR invocation.

- Original publication validation: 788 CPU attention tests, 1,280
baseline/candidate planner decisions, and changed-file hooks pass.
Refreshed-head results are listed above; old GPU/performance evidence
retains its original source.
- Original-source 384 public GPU lifecycle tests pass, zero skips: both
dtypes/layouts, four page sizes, native/cuDNN-first retained captures,
O/LSE, runtime scales, caller/owned page tables, and partial final
pages.
- All 640 independent numerical cases pass. Static review found the
first study's page permutation ineffective for some inputs. A separate
correctness-only supplement therefore moves every valid page ID into a
disjoint physical KV bank, with copied K and biased V; all 640 cases
pass. The smallest sampled stale-map output difference is 4.964844.
Retained captures, output/workspace/nondefault-stream rebinding, and no
warmed plan rebuild are checked. This supplement contains no performance
measurement.
- All three CLI processes exit successfully but emit nanobind shutdown
leak diagnostics; logs are retained. No leak-free or sanitizer
qualification is claimed.
- NHD tests use physical NHD strides. The stock CLI hardcodes HND; the
commands above do not claim NHD CLI coverage.
- GPU evidence uses `aa7dabf83c4e9c018252b0b77e4a4f6908277562`.
Publication head `f7ef0d8b12a61baa64b1f1ed6db971b55cf8915a` is atop
landed #9453 with identical attention/native/JIT/benchmark/dependency
files. Only two already-landed, unrelated MXFP8 GEMM files differ.
Publication CPU tests/hooks passed. Completed targeted CI
[43494385318](https://github.com/flashinfer-ai/flashinfer/actions/runs/43494385318)
now independently verifies the published source: H100 384 passed/0
skipped and CPU 10,322 passed/20 skipped; all AOT builds and
provider-lint checks pass. The tested merge
`6737c437c2b627e293f24dcb5101ad9119897028` has tree
`678efe8b673f7adc544557e156efb896ff58daf4`, identical to the publication
tree. The 640-case performance study remains on its recorded source.
- Review the retained-graph coverage and physical layout/page-tail
correctness. No startup, pure-kernel, or serving-TTFT claim; Blackwell
admission is unchanged.
- AI-assisted development and testing.



- 2026-12-01: merged current main (`83cb8dac1`) cleanly; the admission
predicate and its tests are unchanged by the merge. Requesting targeted
CI on the new head.

<sub>note to self: claude::0533420e-842b-4221-863d-8dbeec4f56be — "Frost
default bench T1" · task T1</sub>

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* H100 paged attention auto-selection now supports HND and NHD layouts
with page sizes 16, 32, 64, or 128 when the native planner selects FA3.
NHD is supported for causal attention; noncausal attention remains
limited to HND with page size 16.
* **Documentation**
* Updated development notes with replay-validation guidance for physical
NHD strides, nonaligned KV lengths, rounded page counts, and partially
filled final pages. Clarified that independently qualified extensions do
not imply support for their unqualified combinations.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [5f58894](https://github.com/flashinfer-ai/flashinfer/commit/5f58894e8780d252c5030498d0f56af679893fa0)

- **作者**: Ruoqian Guo
- **时间**: 2026-12-01T08:50:13Z
- **提交信息**: fix(moe_ep): launch the NVFP4 reference-op helper kernels on the current stream (#10194)

<!-- .github/pull_request_template.md -->

## 📌 Description

**Problem.** The five CuTe DSL helper kernels in `cute_ref_ops.py`
(`rcp.approx`, the SwiGLU pair, the FP4 pack and the two sequential BF16
sums) are launched without `stream=`, so they run on the default CUDA
stream. When the caller's torch work runs on another stream, the launch
is not ordered with the torch operations around it and the helper can
run before torch has written its input. Nothing fails; the values are
wrong. `nvfp4_quantize_per_block_16` uses two of the helpers, so
`sm100_bf16_nvfp4_bf16_cutedsl` and
`sm100_nvfp4_nvfp4_bf16_cutedsl_legacy` prepare wrong weights from
unquantized inputs, and the torch-composed activation staging
(`FLASHINFER_MEGA_FUSED_STAGE=0`) stages wrong codes. The issue below
has a reproduction and the affected paths.

**Change.** Each of the five jitted host functions takes the stream as
its last argument (`stream: cuda.CUstream`) and passes it to
`.launch(..., stream=stream)`. The wrappers pass
`cuda.CUstream(torch.cuda.current_stream().cuda_stream)` when they
compile a helper and on every call, as the megakernel launches of this
package already do. That is the stream of torch's current CUDA device,
the same convention as those launches. The stream is a run-time launch
argument and is not read inside the jitted body, because the compiled
helpers are cached per key: a stream read while the host function is
traced would stay the stream of the first call. The public wrappers keep
their signatures. The `torch.cuda.synchronize()` after each launch is
kept; removing it would change when the wrappers return, which is not
part of this fix.

**Files** (5 files, +90 −31):

-
`flashinfer/moe_ep/kernels/cutedsl_megamoe/pre_unification/moe_nvfp4_swapab/cute_ref_ops.py`:
the change. `export_manifest.json` carries the file's new SHA-256, and
`VENDOR.md` asks to preserve the change across snapshot refreshes.
-
`flashinfer/moe_ep/kernels/flashinfer/sm120_swapab/moe_nvfp4_swapab/cute_ref_ops.py`:
a byte-identical copy that gets the same edit (the two files are
byte-identical before and after). That drop's `VENDOR.md` lists it under
the pending local diffs. On SM120 only that tree's reference / runner
code reaches the file (see the issue), and the SM100 fix does not depend
on this copy, so it can be dropped from this PR if you prefer that drop
to take the fix from its own source first.

**Third copy, not changed here.**
`flashinfer/moe_ep/kernels/cutedsl_internal/pre_unification/moe_nvfp4_swapab/cute_ref_ops.py`,
added by #10014, is byte-identical to the two files as they were before
this change. It belongs to a vendored snapshot, and no module outside
that snapshot imports it (`git grep`), so this PR leaves it as it is.
You may want the same change in the snapshot's source.

**How it was checked.** No test file is added. The existing tests run
torch on the default stream and do not reach the problem, so the check
is a stream script: fresh processes, the helpers first compiled on the
default stream or on a non-default one, three calls on one non-default
stream, back to the default stream, then a second new stream.

GPU runs, on `main` 652a3af9d (torch 2.14.0, `nvidia-cutlass-dsl`
4.8.0). They were made before this branch was rebased onto 80480ad0a and
were not repeated. Between the two commits the two changed files, the
rest of `pre_unification/moe_nvfp4_swapab/`, the SM100 backends and
shims, the SM120 trees, the SM90 reference files and the GPU tests named
below are unchanged (`git diff` is empty). The other changes under
`flashinfer/moe_ep` between the two commits are in SM90 backend, kernel
and shim files (#9769, #10145), in SM107 / Rubin files (#9729), in the
`VENDOR.md` and `export_manifest.json` of `cutedsl_megamoe` (#9769,
#9729) and the new snapshot (#10014).

- B200, the stream script over the quantizer, `preprocess_mega_weights`
of the two backends above, the five helpers called directly, and the
SM120 copy: on `main` 135 of 144 results on non-default streams are
wrong and all 54 on the default stream are right; with the change all
198 are right, the non-default-stream results byte-equal to the
default-stream ones. Three more rounds that include the torch-composed
staging: 209 of 209 right in each.
- B200, existing tests with the change:
`tests/moe_ep/test_nvfp4_cutedsl_kernel_vs_reference.py` 144 passed (as
on `main`); `tests/moe_ep/test_moe_ep_nvfp4_cutedsl_mega_multirank.py`
89 passed (32 at 4 ranks, 36 at 2 ranks, 21 without a rank marker);
`tests/moe_ep/test_sm100_auto_multirank.py`,
`test_nvfp4_megamoe_batch_invariant.py` and
`test_megamoe_numerical_variants.py` at 2 ranks 44 passed, 1 skipped (as
on `main`).
- H200 (SM90 references use the SwiGLU helper): called the way they call
it, the helper is wrong on non-default streams on `main` in 15 of 16
calls; with the change all 16 are bit-equal to the default-stream
result. The seven `tests/moe_ep/test_sm90_pull_*_kernel_vs_reference.py`
and `test_moe_ep_sm90_pull_*_mega_multirank.py` files: 165 passed, 0
failed, 0 skipped on `main` and with the change.
- No SM120 device was used; the SM120 copy was imported and run on the
B200.

CPU checks on the new head (base 80480ad0a):

- The two changed `cute_ref_ops.py` files are the same git blob
(10a337f2c) as in the commit the GPU runs used, and on 80480ad0a both
files are the same blob (a52b87a2a) as on 652a3af9d.
- Recomputing the SHA-256 of all 169 files listed in
`export_manifest.json` gives no difference.
- `tests/moe_ep/test_provider_package.py`: 3 passed (3 passed on
unchanged `main`; 1 failed when the manifest line is put back to the old
hash). `tests/cpu/moe_ep/test_provider_package_isolation.py`: 1 passed.
- `python -m py_compile` of the two files: ok.

## 🔍 Related Issues

Addresses #10184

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

`pre-commit run --files` on the five changed files exits 0, but every
hook skips them: `.pre-commit-config.yaml` excludes both source trees.
`git diff --check` is clean.

## 🧪 Tests

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_provider_package.py
tests/moe_ep/test_nvfp4_cutedsl_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_nvfp4_cutedsl_mega_multirank.py`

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

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* GPU helper operations now launch on the caller’s active CUDA stream
instead of relying on the default stream.
* This keeps operations correctly ordered when applications use
non-default streams and coordinate asynchronous GPU work, while
preserving existing output behavior and synchronization.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [20ca937](https://github.com/flashinfer-ai/flashinfer/commit/20ca93798dacb9bcb347128b3c25577b49f0cd4e)

- **作者**: Yilin Zhang
- **时间**: 2026-12-01T08:17:42Z
- **提交信息**: feat(comm): add pure-RDMA AlltoAll for SM120 with NVFP4 (#9449)

<!-- .github/pull_request_template.md -->

## 📌 Description

Add `flashinfer.comm.RdmaMoeAlltoAll`: GPU-initiated, pure-RDMA expert
dispatch
and weighted combine for SM120 GPUs equipped with RDMA-capable NICs. All
non-self transfers use NCCL GIN/GDAKI, including transfers within one
host;
self contributions are processed locally.

The API accepts BF16 inputs with independently selected BF16, FP8 or
NVFP4
dispatch and combine codecs. It also accepts caller-prepared data and
scale
tensors through `RdmaDispatchLayout`, routing their bytes unchanged for
formats such as MXFP8 and MXFP4. The caller retains responsibility for
the
encoding and scale layout. Optional BF16 receive output decodes typed
FP8/NVFP4 dispatch after completion, including receive-hook and Graph
paths.

NVFP4
dispatch groups packets by destination rank, then expands them into
expert-major outputs. Opaque dispatch reuses the rank-packet/coalesced
transport infrastructure; it does not introduce a separate communication
backend. Planned BF16 combine reuses the dispatch route and
weight snapshot. The implementation supports reusable outputs, receive
hooks
and CUDA Graph replay, with fixed launch policies and no runtime tuning
search.

Dispatch geometry is derived from the EP group size: NVFP4 rank packets
and
planned BF16 owner batching are not restricted to EP4/8. Source-ready
publication
scales with the number of ranks and retains a synchronized fallback for
small
grids. The complete EP16/32 paths, examples and validation cases are
included;
physical validation currently covers EP4/8.

The standalone NVFP4-to-BF16 helper uses 256-thread blocks to reduce
conversion overhead. Existing typed modes retain their default formats;
opaque dispatch and independent dispatch codecs are explicit API
choices.

Matching **NCCL 2.30.7** headers/runtime with GDAKI are required. The
feature
is JIT-compiled and includes API documentation, examples and focused
tests.

### Performance on RTX PRO 5000

Single-host **EP4 / EP8** on four/eight RTX PRO 5000 72 GB GPUs, with
four/eight ConnectX-8 400 Gb/s RoCE ports. BF16 inputs, hidden size
4096,
288 experts, top-k 8, uniform routing and unit weights. Tokens are per
GPU
(one rank per GPU); capacity equals tokens per rank.

BF16 uses coalesced dispatch with 96 CTAs and 8/4 contexts for EP4/EP8,
and planned local-partial combine with 110 CTAs and 36 contexts. NVFP4
uses
the fixed automatic policy: coalesced 32 CTAs / 8 contexts up to
dispatch
T=16/32 and combine T=4/16 for EP4/EP8; larger inputs use 96 CTAs and
72/36 contexts respectively. No runtime tuning search is used.

**P50 GPU latency, µs. Each cell is dispatch / combine.**

| Tokens/GPU | EP4 BF16 | EP4 NVFP4 | EP8 BF16 | EP8 NVFP4 |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 31.11 / 23.01 | 32.36 / 30.31 | 34.90 / 24.68 | 32.36 / 29.63 |
| 2 | 31.74 / 24.65 | 34.61 / 31.54 | 35.52 / 25.60 | 33.21 / 30.31 |
| 4 | 32.02 / 25.29 | 36.45 / 31.11 | 35.42 / 26.93 | 34.92 / 31.33 |
| 8 | 32.15 / 28.02 | 37.73 / 35.43 | 36.45 / 31.06 | 36.56 / 32.97 |
| 16 | 35.43 / 30.70 | 41.57 / 38.81 | 42.89 / 36.54 | 39.22 / 38.79 |
| 32 | 44.24 / 38.81 | 48.23 / 45.19 | 58.68 / 50.76 | 45.47 / 47.21 |
| 64 | 59.29 / 54.48 | 43.78 / 55.09 | 85.09 / 79.03 | 48.32 / 59.47 |
| 128 | 92.06 / 87.86 | 52.33 / 80.01 | 138.16 / 133.58 | 63.59 / 89.60
|
| 256 | 155.91 / 152.75 | 70.86 / 125.76 | 246.34 / 245.05 | 96.91 /
141.89 |
| 512 | 286.92 / 282.97 | 109.88 / 232.12 | 471.71 / 469.73 | 171.53 /
259.48 |
| 1024 | 591.26 / 554.04 | 192.15 / 441.04 | 979.76 / 938.47 | 320.65 /
493.80 |
| 2048 | 1171.75 / 1100.03 | 376.68 / 870.60 | 1911.13 / 1859.43 |
645.78 / 967.83 |

CUDA events measure the GPU operation after a GPU rendezvous. Each graph
contains 20 operations, with 10 warmups and 30 samples; each sample
takes
the slowest rank before computing P50. Dispatch includes input
quantization
and plan construction when applicable. Combine includes quantization,
decoding and reduction. Setup, the preceding rendezvous, expert GEMMs
and
the initial dispatch used to prepare combine are outside the timed
interval.

![Latency versus tokens per
GPU](https://github.com/user-attachments/assets/f067ffdd-07fd-42b6-bbaa-1abf5717be58)

Effective bandwidth uses the same BF16-equivalent logical remote payload
for both formats: remote expert-copy bytes divided by EP size and sample
latency, summarized by the median. It measures logical payload
throughput,
not physical NIC traffic.

![Effective bandwidth versus tokens per
GPU](https://github.com/user-attachments/assets/703a7084-d331-4174-b36a-119afb891340)

The table and figures cover 1–2048 tokens/GPU from the typed-transport
measurements before the generic-dispatch extension. A complete repeat of
these curves for the new extension is not claimed. Larger-batch
continuous-replay latency remains under investigation.

### SGLang integration

The full-model figures below come from earlier integration sweeps. They
have not been fully repeated with the generic/raw-dispatch and SGLang
compact-view updates. The integration PR separately reports a new
three-point EP8 compact-view comparison.


[sgl-project/sglang#50610](https://github.com/sgl-project/sglang/pull/50610)
adds the native `flashinfer_rdma` backend and depends on this PR for
expert
dispatch/combine on SM120. Its optional native-MXFP4 activation path
uses
`RdmaDispatchLayout` to dispatch MXFP8 data/scales directly to CUTLASS,
with BF16 or NVFP4 combine. Its compact-view and valid-row packing
changes
are implemented in SGLang; they do not change this RDMA transport
kernel. For GLM-5.3 Flash with NVFP4 communication,
DEP8 reaches **573.8 output tokens/s/GPU at 24.4 ms mean TPOT** on eight
RTX PRO 5000 GPUs. This is **34.8% above** the best measured TP/PP
throughput
per GPU under a 25 ms budget (TP4: 425.7). These are full-model
steady-state
decode results, excluding prefill and PD transfer. The integration PR
includes the configuration, measurement scope, and throughput curves.

Additional DeepSeek-V4.1 Flash measurements use native MXFP4 expert
weights
with the SGLang RDMA integration. On eight RTX PRO 5000 72 GB GPUs,
NVFP4
dispatch/combine reaches 481.9 output tokens/s/GPU at 41.50 ms mean
TPOT;
BF16 dispatch/combine reaches 498.3 at 48.17 ms. These are 2.50× and
2.58×
the best measured, optimized TP8 throughput of 192.8 within a 50 ms
budget.
These measurements include full-model steady-state decode, DSPARK
verification, and CPU Engram access; prefill and PD transfer are
excluded.
The TP8 control includes a baseline-only PCIe AllReduce warmup source
fix
covering DSPARK's actual token-row sizes, outside the DEP feature
commit.
NVFP4 communication is lossy; no task-level accuracy conclusion is
claimed.
The SGLang integration PR contains the configuration and curves.

Speculative acceptance was recorded in the same decode windows. At a
fixed
global batch of 64, TP8-to-DEP8 full-cycle latency decreases by 47.1%
for
GLM (NVFP4 communication) and 30.6% for DeepSeek (BF16 communication),
while committed tokens per request per cycle increase by only 1.39% and
1.32%, respectively. These DEP8 gains are therefore primarily from
shorter
decode cycles, rather than higher speculative acceptance. The
integration
PR provides the acceptance and cycle-time breakdown; these are
full-model
comparisons, not isolated communication-kernel speedups.

## 🔍 Related Issues

- Dependent SGLang integration:
https://github.com/sgl-project/sglang/pull/50610

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

Changed-file hooks passed; full-tree hooks and hook installation are not
claimed.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: contained communication feature; targeted tests are appropriate.

Suggested CI targets: `tests/cpu/comm/test_rdma_moe_alltoall_policy.py
tests/cpu/comm/test_rdma_moe_alltoall_jit.py
tests/cpu/comm/test_rdma_moe_alltoall_api.py
tests/comm/rdma_moe_alltoall/
tests/trace/test_rdma_moe_alltoall_trace.py`.

Earlier validation passed 61 CPU tests, both JIT module builds,
changed-file
hooks and 31 targeted EP4 cases per rank. The BF16/NVFP4
dispatch/combine performance sweeps
cover EP4 and EP8. The full GPU test matrix and public CI have not been
run.

EP-size generalization validation: 64 isolated CPU policy/JIT tests and
the
changed-file hooks passed. Targeted EP4/8 numerical and CUDA Graph
regression
checks passed, including small-grid fallbacks and source-ready
publication.
H5120 transport and quantization are covered. EP16/32 physical
multi-node
validation remains pending; no EP-size whitelist disables those paths.

Incremental generic-dispatch validation: 88 isolated CPU
policy/API/JIT/trace
tests and changed-file hooks passed, including mypy, clang-format and
Ruff.
The generic-dispatch source matches the frozen candidate; a separate JIT
include-path type annotation fixes repository-wide mypy validation
without
changing runtime behavior. The annotation fix passed targeted mypy, four
JIT CPU tests and changed-file hooks. The typed-transport performance
curves above are not a complete regression sweep of all new codec
combinations. Existing targeted GPU/Graph validation and the new
SGLang EP8 checks cover their recorded shapes only.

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

- CUDA Graphs require even operation counts, ordered alternating-slot
replay
  and retirement of all users before collective close.
- Planned BF16 combine uses staged BF16 rounding. NVFP4 is lossy and
requires
an externally supplied dispatch global scale; model quality is not
evaluated here.
- Cross-node performance and failure recovery are unvalidated.
- Implementation, testing and review were assisted by Codex.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added expert-major RDMA MoE dispatch and combine for SM120 systems,
supporting BF16, FP8, and NVFP4 communication.
* Added opaque payload dispatch, planned BF16 local-partial reductions,
quantization helpers, and automatic strategy selection.
* Added benchmark and example workflows for evaluating RDMA MoE
communication.
* **Documentation**
* Added API, hardware and dependency requirements, usage guidance, and
licensing and attribution information.
* **Tests**
* Added coverage for transport, routing, quantization, lifecycle,
reductions, strategy selection, and tracing.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [c3aac04](https://github.com/flashinfer-ai/flashinfer/commit/c3aac047a8d03304f5c4f78419019c2415f6c3ec)

- **作者**: Ruoqian Guo
- **时间**: 2026-12-01T07:48:27Z
- **提交信息**: perf(moe_ep): store whole output rows in the SM90 MXFP4/NVFP4 FC2 epilogue (#10117)

<!-- .github/pull_request_template.md -->

## 📌 Description

Rebased onto `main` now that #9769 (the stage-release fences of the same
kernels) is merged; this page shows this PR alone (10 files, +622 -8).

**What.** The FC2 epilogue of the SM90 pull-style MegaMoE MXFP4 / NVFP4
kernels writes its BF16 output one or two values per store: 2-byte
stores (token tiles below 64, and N64 with `dedup_dispatch`) or paired
4-byte stores (N64-N80 otherwise). With the row store each math
warpgroup transposes its values with `stmatrix` into its FC1 store
stage, which is idle during FC2 tasks, and copies the stage out with
16-byte loads and stores that cover whole 128-byte lines of one output
row. Bytes and destination addresses are unchanged. On an N32 tile the
compiled FC2 epilogue shrinks from 459 to 194 instructions.

**Where.** Only on the layouts `fc2_row_store_blocker` admits; every
other layout keeps its kernel.

| MMA tile | FC1 store offload | cluster | dispatch | formats |
|---|---|---|---|---|
| 256x32x128 | yes | 1 CTA | 2 or 4 warps, no `dedup_dispatch` | MXFP4,
NVFP4 |
| 256x64x128 | yes | 1 CTA | 2 warps without `dedup_dispatch`, or 4 with
it | MXFP4, NVFP4 |
| 256x80x256 | no | 2 CTAs | folded producer warps, no `dedup_dispatch`
| MXFP4; NVFP4 with `nvfp4_fc1_k256_overlap` off and without the scale
ring |

Also required: token-back in the epilogue warps, no in-kernel top-k
reduce, hidden a whole number of 256-column CTA clusters. Default
tactics that land there: H2560/I640/E512/top-10 (Qwen3.8) at every
capacity (8 and 4 ranks; at 2 ranks MXFP4 257..512 tokens, NVFP4 all),
H7168/I3072/E384/top-6 (DeepSeek-V4-Pro) at 129..256 tokens (8 and 2
ranks) and MXFP4 1153..1280 tokens (4 ranks), H4096/I2048/E256/top-6
(DeepSeek-V4-Flash) at 129..256 tokens.

**Default and opt-out.** `fc2_row_store` is a tactic field and a field
of the MXFP4 / NVFP4 config, on when omitted; `fc2_row_store: false`
keeps the existing stores. A normalized tactic omits the field at its
default, so default tactics, tuning candidates and the cache provenance
hashes are unchanged and an existing tuning cache keeps matching. The
effective tactic reports the field as requested, not whether the kernel
built the row store, so applying or caching an effective tactic never
changes the request.

**Validation** (8 x H200 per node, 8 ranks unless stated; measured
before the rebase onto `main` of 2026-12-01, which has its own section
below). The GPU runs used earlier revisions of this branch; up to the
head before that rebase the branch was rebased (no upstream change to
these files) and changed only in comments, documentation and host-side
code. By the hash of the machine code, the kernels that head compiles
for the byte-gate tactics and for all 156 default configurations are
those of the revisions that ran.
- Byte gate. Every launch of a row-store kernel was compared byte for
byte with the reference kernel's output for the same routing, uniform
and skewed: 0 differing launches in 2,305,000 (256x32x128: 1,100,000;
256x64x128: 900,000; 256x80x256: 305,000; both formats).
- Defaults as shipped. All 47 default configurations that get the row
store ran on a GPU. The 38 outside the byte gate ran with no tactic
passed, 10,000 launches each, against the same configuration built with
`fc2_row_store: false`, in 8-, 4- and 2-rank worlds: 0 differing
launches in 380,000.
- Generated code. Of 156 default configurations (three shapes, 8 / 4 / 2
ranks, both formats) the 47 compile to the PTX of #9769 when built with
`fc2_row_store: false`, and so do the other 109 as they are. The 24
traced FP8 kernels that share the epilogue file are unchanged.
- Kernel time per MoE layer call against the existing stores of the same
tactic (fresh processes, A B B A, outputs equal):

  | layout | shape | rows per rank | MXFP4 | NVFP4 |
  |---|---|---|---|---|
| 256x32x128 | Qwen3.8 | 8192 / 2048 / 160 | -8.0 % / -7.9 % / -5.9 % |
-7.8 % / -7.4 % / -5.2 % |
| 256x32x128 | DeepSeek-V4-Pro / -Flash | 256 | -2.6 % / -2.7 % | -2.3 %
/ -3.3 % |
| 256x64x128, 4 dispatch warps with `dedup_dispatch` | Qwen3.8 | 8192 /
2048 | -10.0 % / -9.4 % | -10.2 % / -9.8 % |
  | 256x64x128, 2 dispatch warps | Qwen3.8 | 8192 | -5.9 % | -6.3 % |
| 256x80x256 | DeepSeek-V4-Pro | 2048 / 1280 (MXFP4), 512 (NVFP4) | -0.8
% / -0.7 % | -2.7 % |

Every measured point improves by at least 7.4 us (up to 433 us at 8192
rows); same-kernel repeats spread at most 0.4 %.
- Not covered: kernel time on 4 or 2 ranks; the 256x64x128 layout beyond
the Qwen3.8 shape at 8 ranks; capacities above 8192 tokens with more
than 8192 live rows per rank.

### Rebase onto main (2026-12-01)

Head 7eaa6a8c2: the same three commits on `main` at 2001b0987, which
contains #9769, #10024 (`eplb_routing` in `MoEEpMegaLayer.forward`) and
#10145 (single-launch SM90 staging kernel; eligible BF16 inputs are now
staged by it in front of these kernels). No conflict; `git range-diff`
shows the three patches unchanged. Apart from #9769's own edits, which
the branch already carried, upstream changed only `VENDOR.md` and
`export_manifest.json` among the 10 files (merged without conflict); the
seven source files and `TUNING.md` are byte-identical to the head before
the rebase.

- Checked on the rebased head (4 x H200 of one node):
- Generated code (traced on the host, no GPU): megakernel PTX and
machine code of 180 default cells (three shapes, both formats, ten
capacities, 8 / 4 / 2 ranks; a fixed capacity grid, not the list of 156
above), traced from this head and from the head before the rebase: 0 of
180 cells differ.
- The four suggested test targets on `main` and on this head, the two
multi-rank files with 4 ranks: 58 passed, 0 failed, 0 skipped on both.
- Measured before the rebase and not repeated on the rebased head: the
byte gate, the runs of the defaults as shipped and the kernel-time table
above. The opt-out (`fc2_row_store: false`) and FP8 trace comparisons
above were not repeated either; the Hopper kernel sources are
byte-identical to the head before the rebase.

## 🔍 Related Issues

#9769 (merged; the earlier base of this branch). Related to #9819 (the
same shape of change to exported files).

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

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_provider_package.py
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_nvfp4_mega_multirank.py`

No test is added or changed. `tests/moe_ep/test_provider_package.py` (it
holds the manifest check) passes on this head on a CPU host (3 passed);
the repository's pre-commit hooks pass on the 10 changed files. On H200
the four suggested targets passed on the head before the rebase (58
passed, 0 skipped, matching `main` at that time); the two multi-rank
files ran under `torchrun` with 4 ranks. The run on the rebased head is
under "Rebase onto main (2026-12-01)". The GPU validation is listed in
the description.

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

- The change edits three exported Hopper kernel files in the tree, so
the PR also refreshes their hashes in `export_manifest.json` and records
the change in the Hopper paragraph of `VENDOR.md`.
- Compatibility. The compile key carries the requested field. Tuning
never writes the field (a supplied candidate with `fc2_row_store: false`
is outside the candidate union), so a cache written with this change is
read by earlier code. Only a hand-recorded `fc2_row_store: false` entry
is not: earlier MXFP4 code raises on it, earlier NVFP4 code ignores it.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added configurable FC2 row-store handling for supported Hopper MXFP4
and NVFP4 configurations. The tactic is enabled by default where
supported and can be disabled with `fc2_row_store`.
* Supported configurations write FC2 output in row-oriented chunks while
preserving output values. Unsupported layouts continue using the
existing store behavior.
* The setting is validated and included in configuration and compilation
selection, so different values use the corresponding kernel
configuration.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [83cb8da](https://github.com/flashinfer-ai/flashinfer/commit/83cb8dac10cbe8ba1a63bbc42369c6697430f89d)

- **作者**: Bandham Manikanta
- **时间**: 2026-12-01T04:20:46Z
- **提交信息**: fix(b12x): avoid static loop unrolling in prefill graph metadata kernel (#7030) (#7197)

Fixes #7030.

### Problem

In `flashinfer/experimental/b12x/attention/paged/graph_replay.py`,
`update_prefill_graph_compact_nonsplit_work_metadata_triton` iterates
over requests using:

```python
for req_idx in tl.static_range(0, BATCH):
```

Because `BATCH` is passed as a `tl.constexpr`, `tl.static_range` forces
Triton to unroll the entire loop at compile time:
1. Compilation time scales superlinearly with batch size: at
`BATCH=128`, compilation takes **27.7 s**, and at vLLM's default
`max_num_seqs=1024`, the compilation hangs or fails to complete during
engine warmup.
2. Unrolling produces bloated PTX kernels (thousands of unrolled
instructions for simple sequential offset arithmetic) that thrash GPU
instruction cache.

### Solution (Approach 1)

Replace `tl.static_range(0, BATCH)` with Python `range(0, BATCH)`.

In Triton kernels, iterating over standard `range(0, BATCH)` compiles to
a native hardware loop (`scf.for` / PTX branch loop) using a hardware
loop counter register. This retains full dynamic range up to `BATCH`
while avoiding loop unrolling.

- Bit-for-bit numerical equivalence verified across all outputs
(`request_indices`, `qo_tile_indices`, `kv_tile_indices`,
`block_valid_mask`, `kv_window_start_tokens`).
- Kernel runtime latency overhead remains negligible (< 0.025 ms on
NVIDIA A100).
- Eliminates the 1024-batch freeze during vLLM engine startup.

*(Note: Making `batch` a regular runtime `int32` tensor/scalar argument
is also a valid architectural option (Approach 2), but would alter the
signature and callers across graph runners. Keeping `BATCH:
tl.constexpr` with `range(0, BATCH)` delivers the immediate compilation
fix with zero blast radius.)*

### Verification & Benchmarks

Tested on NVIDIA A100-PCIE-40GB:

| Batch Size | Baseline (`tl.static_range`) | Fixed (`range`) | Speedup
/ Impact |
| :--- | :--- | :--- | :--- |
| `BATCH=1` | 0.450 s | 0.485 s (initial compile) | Parity |
| `BATCH=4` | 0.510 s | 0.003 s (cached) | **170× faster** |
| `BATCH=16` | 0.932 s | 0.003 s (cached) | **310× faster** |
| `BATCH=64` | 4.251 s | 0.003 s (cached) | **1,400× faster** |
| `BATCH=128` | **27.686 s** | **0.003 s** (cached) | **9,200× faster**
|
| `BATCH=256` | **~2.5 min** | **0.127 s** | **1,180× faster** |
| `BATCH=512` | **~7+ min** | **0.080 s** | **5,200× faster** |
| `BATCH=1024` *(vLLM default)* | **Hangs / OOM (>17 min)** | **0.081
s** | **Eliminates freeze (~12,600× faster)** |

Added parameterized unit test in
`tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py`
covering dynamic batch sizes `[1, 4, 16, 64, 128, 256, 512, 1024]` (8/8
passed in 1.32s):

```text
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py::test_prefill_graph_compact_metadata_dynamic_batch[1] PASSED [ 12%]
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py::test_prefill_graph_compact_metadata_dynamic_batch[4] PASSED [ 25%]
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py::test_prefill_graph_compact_metadata_dynamic_batch[16] PASSED [ 37%]
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py::test_prefill_graph_compact_metadata_dynamic_batch[64] PASSED [ 50%]
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py::test_prefill_graph_compact_metadata_dynamic_batch[128] PASSED [ 62%]
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py::test_prefill_graph_compact_metadata_dynamic_batch[256] PASSED [ 75%]
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py::test_prefill_graph_compact_metadata_dynamic_batch[512] PASSED [ 87%]
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py::test_prefill_graph_compact_metadata_dynamic_batch[1024] PASSED [100%]
======================== 8 passed in 1.32s ========================
```

```experimental-tests
tests/experimental/b12x/attention/test_prefill_graph_metadata_loop.py
```


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved non-split prefill graph replay metadata handling across batch
sizes, helping ensure request indices and validity information remain
consistent for larger batches.
* Added coverage for batches ranging from 1 to 1,024 requests and checks
for valid KV window start tokens.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Signed-off-by: Manikanta Bandham <bandham.manikanta@gmail.com>

### [bef1a59](https://github.com/flashinfer-ai/flashinfer/commit/bef1a591d282119c1ad771e9b21b9588b72c0070)

- **作者**: oiiai-oiiai
- **时间**: 2026-12-01T04:12:42Z
- **提交信息**: fix(autotuner): drop the default tactic -1 from a tactics blocklist at load (#10015)

## 📌 Description

Listing `-1` in a tactics blocklist never takes effect: `race_default`
re-adds `-1` after `_blocklist.filter`, and every cache miss falls back
to it. This makes that the documented contract instead of a silent
no-op: `TacticsBlocklist.load()` drops a listed `-1` and warns once,
naming the keys it was listed for. Other tactics under the same key are
kept. Documented in the module docstring and in
`docs/development/environment_variables.md`.

## 🔍 Related Issues

#10007 (second open question). The follow-up for the other cached-winner
sources is stacked on this PR.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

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
      Reason: not needed; Python-only change.

  Suggested CI test targets: `tests/autotuner/test_tactics_blocklist.py`

`TestBlocklistLoad::test_load_drops_the_default_tactic_with_a_warning`
(CPU); it fails on main. On a B200 (torch 2.11, cu130),
`tests/autotuner` has the same per-test outcome as main, plus the new
test passing; 33 tests that fail on main on that image (`RuntimeError:
Offset increment outside graph capture encountered unexpectedly`) fail
the same way.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Blocklist loading now ignores the runner’s default tactic (`-1`) while
preserving other blocked tactics. Entries containing only `-1` are
omitted, and a warning identifies affected operations.
* **Documentation**
  * Clarified how default-tactic entries in the blocklist are handled.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [80480ad](https://github.com/flashinfer-ai/flashinfer/commit/80480ad0aea6f06f04d82e4985e8894a7ab5aed5)

- **作者**: Misha Goin
- **时间**: 2026-12-01T03:39:36Z
- **提交信息**: fix(cli): resolve jit-cache providers with uv in environments without pip (#6880)

## 📌 Description

`flashinfer download-kernels --sm <arch>` and `install-jit-cache-wheel
--mode minimal` (or `--sm`) fail in uv-created environments, which don't
include pip:

```
❌ flashinfer-jit-cache install failed: Could not resolve the flashinfer-jit-cache shim needed to select a minimal provider (pip download exited with 1).
```

#5299 made the wheel installs use uv when the environment was created by
uv or has no pip. The provider-inventory lookup added for minimal mode
(#5876) still hardcodes `sys.executable -m pip download`, so the
per-architecture install path is the one part of the CLI that still
needs pip.

This PR sends that lookup through the same installer as everything else,
so a future install path can't drift from it again:

- **Shim lookup:** instead of `pip download`, install the shim into a
temporary directory with `<installer> install --target <tmp> --no-deps
--only-binary=:all:`, then read `*.dist-info/METADATA` from it. Both pip
and uv support `--target`, so this uses `_get_pip_install_cmd()`
unchanged. The validation of the shim's name, version and pinned
providers is unchanged.
- **Failure output:** when the lookup fails, the installer's stderr is
now included in the error. Before, it was captured and discarded, which
hid the real cause, such as a missing version or no pip.
- **No installer:** when uv isn't on PATH and pip isn't importable,
`_get_pip_install_cmd()` now raises a clear `ClickException`. Before, it
built a `python -m pip` command that was bound to fail.

Motivation: vLLM's `vllm download-kernels` wraps `flashinfer
download-kernels`, and we want it to pass `--sm` for the local GPU
instead of installing every provider (2.5 GB → ~600 MB on B300). The
vLLM docs recommend uv, so most of those environments have no pip.

## 🔍 Related Issues

Follow-up to #5299 and #5876. No existing issue.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --files` on the
changed files and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).

New and updated tests in `tests/cli/test_cli_cmds.py`:
- `test_installer_commands_use_uv_without_pip` (parametrized over
`install-cubin-wheel`, `install-jit-cache-wheel` with and without
`--sm`, and `download-kernels` with and without `--sm`) records every
subprocess the command runs in a uv environment without pip, and asserts
each one goes through `uv pip install --python <exe>`. Against `main`,
the two `--sm` cases fail.
- `test_pip_install_cmd_requires_pip_or_uv` covers the new error.
- The shim inventory tests now use an unpacked `--target` directory
instead of a wheel.

```
$ pytest tests/cli/test_cli_cmds.py
55 passed, 1 skipped
```

Manual check in a uv venv without pip (`python -m pip` → `No module
named pip`), FlashInfer 0.7.2 / cu130:

```
$ python -m flashinfer download-kernels --flashinfer-version 0.7.2 --sm 103 --sm 90 --dry-run
...
Install mode: minimal
Providers: sm103a, sm90a
Command: uv pip install --python .venv/bin/python --upgrade --no-deps --index-url https://flashinfer.ai/whl/cu130 flashinfer-jit-cache==0.7.2+cu130 flashinfer-jit-cache-sm103a==0.7.2+cu130 flashinfer-jit-cache-sm90a==0.7.2+cu130
```

On `main`, the same command fails with the error above. A failing lookup
now shows the resolver output:

```
$ python -m flashinfer install-jit-cache-wheel --flashinfer-version 9.9.9 --sm 103 --dry-run
Error: Could not resolve the flashinfer-jit-cache shim needed to select a minimal provider (/usr/local/bin/uv exited with 1):
  × No solution found when resolving dependencies:
  ╰─▶ Because there is no version of flashinfer-jit-cache==9.9.9+cu130 ...
```

The `pip install --target` path was also checked by hand against
`https://flashinfer.ai/whl/cu130`: it yields the same dist-info METADATA
as uv.

AI assistance (Claude Code) was used to write this change. I reviewed
the diff and ran the tests above.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved JIT-cache provider discovery, including support for nightly
builds and custom package indexes.
* Provider installation now works with uv when pip is unavailable and
retains support for binary-only installs and skipping dependencies.
* Installation errors now include available command output, and a clear
error is shown when neither pip nor uv is available.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: drive <drive@localhost>
Co-authored-by: flashinfer-bot <flashinfer-bot@users.noreply.github.com>
Co-authored-by: watcher <watcher@invalid>

### [3373217](https://github.com/flashinfer-ai/flashinfer/commit/3373217aa6dae9d7067d1827bb51bb7d24d0fd76)

- **作者**: Vincent
- **时间**: 2026-12-01T03:31:18Z
- **提交信息**: fix(batch_invariant): review follow-ups for CUDA graph support of the attention wrappers (#10178)

## 📌 Description

Fixes for the review findings on #9747, which merged before they landed.
No kernel, term or fingerprint changes.

- **An eager decode request whose pages hold no key left its rows
unwritten.** A request with a page and a last-page length of zero got no
unit and no fill; the filled rows now come from the planner's key
counts, as under `use_cuda_graph=True`.
- **The array planner's shape key aliased the caller's query lengths.**
A length array rewritten in place reused the previous plan's tables; the
key keeps a copy. No wrapper path was affected.
- **Decode fixup capacity.** A plan with idle slots that fit the unit
capacity could be refused for its fixup groups.
- **A first prefill plan without query rows** divided by zero when
sizing the fixup grid.
- **A failed first plan** left a graph-mode wrapper with a stale launch
and row capacity.
- **`lse_layout="HN"` under `use_cuda_graph=True`:** columns beyond the
plan are zeros at every replay, not undefined.
- **README:** non-causal masks are no longer listed as refused.
- **Tests:** the "replans without synchronisation" tests run under
`torch.cuda.set_sync_debug_mode("error")` on host tables.

Graph replay time is unchanged (1.00x-1.01x against #9747 on B300); the
HN zero fill costs 1.01x-1.04x on a prefill replay that returns an HN
LSE.

## 🔍 Related Issues

Follows #9747. Tracked in #9009.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --files
<changed files>` and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed: tests for every fix;
those for the five bugs fail without it.
- [x] All tests are passing: 527 tests in the two attention files. SM103
(B300 and GB300): 525 passed, 2 skipped. SM100 (GB200): 523 passed, 4
skipped. Without a device: 98 passed, 429 skipped. SM107 (Rubin): not
yet run on this branch (521 passed on the same attention files before
the last fix).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Corrected attention results for decode requests with zero live keys
and prefill plans with no query rows.
* Graph replays now zero unused rows in HN-layout LSE output buffers;
output and NH-layout LSE rows beyond the plan remain untouched.
* Fixed handling of null decode slots and plan reuse when query lengths
change.
* Failed initial graph plans no longer leave the wrapper in a partially
planned state.

* **Documentation**
* Clarified non-causal mask support and captured graph output behavior
beyond planned rows.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

### [363fb9f](https://github.com/flashinfer-ai/flashinfer/commit/363fb9f7d835b537e7004741f8e3e50182149fa4)

- **作者**: Jiqun Tu
- **时间**: 2026-12-01T02:34:32Z
- **提交信息**: feat(prims_ts): optimize Rubin NVFP4 GEMM and MoE (#9777)

Integrate native batch-M FC1 and FC2 kernels with shuffled MajorK and
BlockMajorK weights so MoE decode and prefill share one prepared weight
layout. Add Rubin candidate configurations and configurable FC1/FC2
epilogue schedules to MoE autotuning.

Centralize input-TMA participation, empty-barrier release ownership, and
WorkId consumer accounting across CGAs. Improve dense and routed GEMM
pipelines, skip padded TMA gathers, and fuse FC2 finalization with
output zeroing overlapped with FC1. Preserve upstream epilogue
optimizations and per-expert weight cache policies.

Add correctness coverage and reusable GEMM, MoE, and epilogue
benchmarks.

<!-- .github/pull_request_template.md -->

## 📌 Description

<!-- What does this PR do? Briefly describe the changes and why they’re
needed. -->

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

- [x] Tests have been added or updated as needed.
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
* Added Prims-TS support for NVFP4 MoE workloads on Rubin (SM107),
including batch-M execution and additional NVFP4 weight layouts.
* Added optional fused MoE finalization for supported Rubin
configurations, with fallback behavior when unavailable.
* Expanded scheduling and epilogue options for dense and routed
workloads.
* **Performance**
* Added command-line benchmarks for comparing MoE backends and tactics,
including timing and stage-level results.
* **Documentation**
* Documented TensorMap re-encoding settings and Rubin MoE review
guidance.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [2001b09](https://github.com/flashinfer-ai/flashinfer/commit/2001b098744b0ce4aed3647bd31511feed387b1b)

- **作者**: Ruoqian Guo
- **时间**: 2026-12-01T02:20:06Z
- **提交信息**: perf(moe_ep): single-launch SM90 staging kernel for BF16 inputs (MXFP4 / NVFP4) (#10145)

<!-- .github/pull_request_template.md -->

## 📌 Description

**Why.** The SM90 pull-style MXFP4 and NVFP4 MegaMoE backends stage
every forward through `stage_mega_moe_inputs`: about ten Torch launches
(FP32 copy, `abs`, `amax`, the safe E4M3 quantizer, the payload copy or
its K-permuted form, scale replication, two routing copies, the id tail
fill) and six temporaries.
`flashinfer/moe_ep/shims/sm90/cutedsl_megamoe/TUNING.md` records the
same kind of cost for the SM90 FP8 pull backend as its top end-to-end
lever ("dominated by the torch-composed staging quant plus the output
copy"), and the SM100 backends already stage with a fused kernel under
the `FLASHINFER_MEGA_FUSED_STAGE` switch.

**What.** This PR gives the SM90 MXFP4 / NVFP4 backends a single-launch
staging kernel. `fused_stage.py`, beside `safe_quantize.py`, is one CuTe
DSL kernel that does the work of that chain in one launch with no
temporary: row absmax, the safe per-token scale, the E4M3 payload (in
the NVFP4 K order for `nvfp4_kperm` 32 / 64), the four-column scale
wire, the routing copies and the `-1` tail of the routing ids. The FP8
pull backend has its own staging file and is not touched.

**Same bytes.** For finite and infinite inputs the four workspace planes
are byte-identical to what the Torch path writes, including what is left
untouched (payload, scale and weight rows past the live batch).

- Rows whose scale `d` lies in `[2**-64, 2**64]`, and all-zero rows,
replace the per-element division by a per-row reciprocal with an
FMA-corrected quotient: `q0 = x * r; q = q0 - (q0 * d - x) * r`, every
step with an explicit rounding mode. This is not the plain `value *
rcp(d)` that the comment in `safe_quantize.py` warns about: the
correction makes the E4M3 byte equal to the byte of the true division
for every BF16 value of such a row.
- Every other row (below the scale clamp, BF16 subnormals, scale above
`2**64`, a row holding an infinity) runs the statements of
`safe_quantize.py` unchanged, one element at a time. `safe_quantize.py`
is not edited and stays the reference and the fallback.
- Evidence is by enumeration, not by proof. On H200, at hidden 4096, for
the natural order and both K orders, each with the row shifted by 0 - 3
columns: all 1,065,402,238 (row maximum, element) pairs of finite BF16
values, fused path against Torch path, 0 differing bytes; the staged
bytes also equal those of upstream main on the same inputs. 569,444,290
of those pairs (16,385 row maxima), plus the all-zero row, take the
corrected quotient; the rest run the reference statements. Infinite rows
are covered by separate edge rows; rows that contain a NaN are outside
the contract (as for `quantize_from_amax`: "the caller guarantees finite
inputs") and are not covered.

**How it runs.** Each live row gets one block of 256 threads; a thread
loads four BF16 columns as one 64-bit word and stores four E4M3 bytes as
one 32-bit word. The row maximum is an integer maximum of the 15-bit
BF16 magnitudes (exact; a warp shuffle plus one barrier reduces it). The
same launch copies the routing plane and writes `-1` into every id row
past the live batch, so captured graphs of different batch sizes can
share a workspace. Token count and workspace capacity are launch-time
sizes: one compiled kernel per (hidden, top-k, K order, device) serves
every batch size.

**Switch and fallbacks.** Default on; `FLASHINFER_MEGA_FUSED_STAGE=0`,
the existing switch of the MoE-EP fused staging kernels, selects the
Torch path. The unchanged Torch code also runs for an empty batch, for
any layout the kernel does not take (dtype, shape, non-contiguous,
unaligned or overlapping tensors, `hidden % 4`), for a first use inside
CUDA graph capture (nothing is compiled during capture) and after a
failed kernel build (one warning, then Torch for that configuration).
The first eager use also builds the Torch path's quantizer, so a later
captured call that falls back finds it warm, as on main.

**Interface.** `stage_mega_moe_inputs(..., write_payload=callable)`
becomes `payload_kperm=0 | 32 | 64`; the NVFP4 backend passes
`nvfp4_kperm`. Only the NVFP4 backend passed `write_payload` (its
`_staging_kwargs`); it now passes `payload_kperm`. Nothing else in the
repository used the keyword. `payload_kperm` is validated on every call,
an empty batch included: a plain `int` 0, 32 or 64 that divides the
hidden size, else `ValueError`. The Torch path does the K-permuted copy
itself (a transpose of the 4-byte words of each chunk), so
`copy_nvfp4_kperm_hidden` is removed: its only caller was the staging
hook.

**Performance.** One H200, the staging call alone, upstream main
(4f3c43cf9) against this PR; SM clock locked, fresh processes in the
order main, PR, PR, main, medians. `In graph` = replay of a captured
CUDA graph of staging calls, time per call (no host time), i.e. per MoE
layer of a captured forward. Workspace capacity 64 up to 64 rows, 1024
up to 1024, 8192 up to 8192, equal to the rows above. Microseconds, main
→ PR:

| rows | MXFP4 Qwen3.8 (2560, top-10) | MXFP4 DeepSeek-V4-Flash (4096,
top-6) | MXFP4 DeepSeek-V4-Pro (7168, top-6) | NVFP4 K64 DeepSeek-V4-Pro
(7168, top-6) |
|---:|---|---|---|---|
| 1 | 13.04 → 1.79 | 13.07 → 1.83 | 13.77 → 1.95 | 14.01 → 1.97 |
| 8 | 15.39 → 1.77 | 16.73 → 1.83 | 19.48 → 1.97 | 19.80 → 1.98 |
| 64 | 18.37 → 1.86 | 21.03 → 1.90 | 27.63 → 2.07 | 27.91 → 2.09 |
| 512 | 26.71 → 2.35 | 32.88 → 2.67 | 54.00 → 3.27 | 55.05 → 3.25 |
| 2048 | 60.96 → 4.84 | 97.92 → 5.74 | 169.36 → 9.73 | 173.03 → 10.00 |
| 8192 | 214.41 → 18.55 | 324.30 → 25.20 | 566.89 → 42.86 | 583.63 →
42.88 |
| 32768 | 811.02 → 67.83 | 1243.82 → 95.05 | 2206.67 → 164.65 | 2271.19
→ 164.47 |

Eager calls, same run, host time included. Idle-start single call (CUDA
events around one call, GPU idle at its start): 84 - 108 us → 19 - 20 us
up to 512 rows; at 8192 rows 234 / 344 / 587 us → 33 / 39 / 56 us for
the three MXFP4 shapes. Back-to-back calls (per call of a loop): 70 - 91
us → 12.4 - 13.2 us up to 512 rows, and the PR stays at about 13 us up
to 2048 rows; at 8192 rows 225 / 335 / 579 us → 20 / 27 / 45 us.

**Not changed.** The megakernels, the reduce tail, the shims and the
vendored `kernels/cutedsl_megamoe` tree; the legacy
(`safe_quantization=False`) and pre-staged (`quantize_input=False`)
paths; the SM90 FP8 and BF16 pull backends.

## 🔍 Related Issues

None.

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

The hooks (ruff, ruff-format, mypy and the file hygiene hooks) were run
with `pre-commit run --files` on the six changed files, not on all
files.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_sm90_fused_stage.py
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py
tests/moe_ep/test_moe_ep_sm90_pull_mxfp4_mega_multirank.py
tests/moe_ep/test_moe_ep_sm90_pull_nvfp4_mega_multirank.py
tests/moe_ep/test_provider_package.py`

New file `tests/moe_ep/test_sm90_fused_stage.py` (one H200, 71 cases):
the fused kernel against the Torch path, whole workspace planes byte for
byte, for MXFP4 and NVFP4 K32 / K64 payloads, 0 - 300 rows, hidden 96 /
128 / 256 / 1024 / 1280 / 2560, rows scaled by 1e-35 and 1e35, infinite
rows, zero rows, `-0.0`, subnormals, padding rows, and the untouched
workspace tail; the K order against `nvfp4_kperm` of the weight
preparation; CUDA graphs of two batch sizes replayed alternately on one
workspace; the fallbacks (ineligible layouts, CPU tensors, ids aliasing
the workspace, the byte-wise K-permuted copy, the environment switch,
first use inside capture, a failed build); rejected `payload_kperm`
values, also on an empty batch. The fused path is asserted with the
environment variable unset.

Run on H200: the new file; `test_sm90_pull_mxfp4_kernel_vs_reference.py`
(one GPU); `test_moe_ep_sm90_pull_mxfp4_mega_multirank.py` and
`test_moe_ep_sm90_pull_nvfp4_mega_multirank.py` (4 ranks, through
`tests/moe_ep/run_tests.sh`), whose layer forwards stage through this
function, including their graph-replay and tiny-amplitude cases;
`test_provider_package.py`.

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

- Reading order: `fused_stage.py` (`_FusedStage.kernel`, then
`fused_stage()`), the hook at the top of `stage_mega_moe_inputs`, the
one-line `_staging_kwargs` of the NVFP4 backend, the test file.
- The enumeration ran on the hidden 4096 build only, with the row
maximum in the first columns; other widths (idle threads, a partial last
pass, hidden 7168) and other maximum positions are covered by random
rows, edge rows and a per-column position sweep. The byte depends only
on (row maximum, element), and the per-column text is the same in every
build.
- The per-row reciprocal path rests on the enumeration above, not on a
proof. It is not specific to the GPU: the same formula evaluated on a
CPU in IEEE FP32 with a true `fmaf` gives 0 differing E4M3 bytes over
the same 569,444,290 pairs, and the closest any exact quotient of such a
row comes to an E4M3 rounding boundary leaves a margin of about 2**14
over the error of the corrected quotient. If you would rather have the
true division on every row, the fast branch can be removed without
touching anything else; the kernel then keeps the single-launch gain and
loses the division-free one.
- Eager host cost: about 12.5 us per back-to-back call at one row (run
above). The checks of the seven tensors (shape, dtype, device,
contiguity, alignment, overlap) run on every call.
- Cache growth: one compiled kernel per (hidden, top-k, K order, device)
for the life of the process; no tensor, pointer, stream or row count is
kept.
- AI assistance: this change was written with Claude Code; the byte
comparisons and timings above are from runs on H200.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Performance**
* Eligible SM90 workloads can now combine input quantization, payload
ordering, and routing data staging in a fused operation.
* Other supported layouts, or when fusion is disabled or unavailable,
continue using Torch staging with equivalent output bytes.
* **Compatibility**
* Supports natural payload order and selected NVFP4 K-order layouts;
unsupported layouts continue through the fallback path.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [90aeb74](https://github.com/flashinfer-ai/flashinfer/commit/90aeb74a9d49b43fcba84c2f922d2b840acb5446)

- **作者**: Wookje Han
- **时间**: 2026-12-01T02:01:24Z
- **提交信息**: feat(moe): Enable routing_metadata and the shared full/per-domain weights for the localized trtllm-gen MoE (#9909)

<!-- .github/pull_request_template.md -->

## 📌 Description

1. #9538 added a localized trtllm-gen NVFP4 MoE.
2. The localized MoE rejects `routing_metadata`. So a framework cannot
build the routing on a side stream, off the critical path, as it can
with the ordinary MoE.
3. A framework might run the ordinary MoE for prefill and the localized
MoE for decode. The two read different weight layouts: the full tensor
and per-domain shards. Today the framework has to keep two copies of the
expert weights, or map the memory twice itself with the CUDA driver.
4. This PR removes both limits, so a framework can use the localized MoE
next to its existing MoE paths.

Two relevant commits:
1. Accept `routing_metadata` in the localized MoE.
2. `green_ctx.empty_split_by_locality_domain`: per-domain and full views
over one allocation.


### 1. Accept `routing_metadata` in the localized MoE

Both domains read the same permutation and tile buffers, so the existing
metadata drives both domains with no new kernel and no per-domain
metadata.

Changes:
- `run_da_body` (the expert body that runs from metadata) calls
`run_localized` when the launch is localized. The second domain's BMM
scratch is sized like the prepared body workspace. The native check that
rejected routing metadata is removed.
- `trtllm_fp4_block_scale_routed_moe` no longer raises `ValueError` for
`routing_metadata` together with `localized_weights`.
- `trtllm_fp4_block_scale_moe_routing_tile_n` gains
`localized_sm_count`. It returns the tile the localized call runs: the
tuned tile when the tuner has one for the localized runner, else the
default tile if it has a localized tactic, else the first tile that
does. This is the same rule the localized launch already uses.

```python
tile_n = trtllm_fp4_block_scale_moe_routing_tile_n(topk_ids, hidden_states, ..., localized_sm_count=sm_count)
meta = trtllm_moe_allocate_routing_metadata_multi_tile(..., tile_ns=(tile_n,))
populate_trtllm_moe_routing_metadata_(meta, topk_ids)  # e.g. on a side stream
trtllm_fp4_block_scale_routed_moe(..., routing_metadata=meta.slots[0],
                                  localized_weights=shards, localized_streams=streams,
                                  localized_sm_count=sm_count)
```

Setup: SM107, Muse Spark Open NVFP4.

The output is bitwise equal to the localized call without metadata at
every M.

### 2. `empty_split_by_locality_domain`: per-domain and full views over
one allocation

`empty_per_locality_domain` returns only the per-domain layout.
`empty_split_by_locality_domain(shape, dim, dtype, dev)` returns both
layouts over one copy, and FlashInfer owns the mapping as it does for
`empty_per_locality_domain`.

Changes:
- New `flashinfer.green_ctx.empty_split_by_locality_domain(shape, dim,
dtype, dev) -> (parts, full)`.
- `full` has `shape`. `parts` has `[num_domains, *shape]` with
`shape[dim]` divided by `num_domains`; `parts[i]` is slice `i` of `full`
along `dim` and lives in domain `i`'s memory.
- Each slice below the leading dims is one `cuMemCreate` allocation,
mapped into both views. Both views are contiguous; no memory is
duplicated.
- A slice must be a whole number of allocation-granularity units, else
`ValueError`. A `dim` out of range raises `IndexError`.
- A failure while mapping unwinds every mapping, allocation and address
range.
- The memory is released once both views and all their views are freed
(deferred out of CUDA graph capture, as for
`empty_per_locality_domain`).
- `empty_per_locality_domain` shares two new helpers (allocation
properties, granularity); its behavior is unchanged. The
deferred-release queue now holds `(release, args)` so both allocators
use it.

```python
parts, full = empty_split_by_locality_domain(w.shape, 1, w.dtype, w.device)  # w: [E, N, K]
full.copy_(w)        # full: [E, N, K], read by the ordinary kernels
shards = list(parts) # parts[d]: [E, N / 2, K], domain d's memory, read by the localized kernel
```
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

* **New Features**
* Added support for localized FP4 MoE execution with caller-provided
routing metadata, so localized domains can share routing information.
* Added an allocation option that returns a full tensor and
locality-based split views sharing the same storage.
* **Improvements**
* Localized FP4 execution now selects a routing tile compatible with the
available localized compute resources.
* **Documentation**
* Updated API documentation to include the locality-based allocation
option and shared routing metadata support.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [5a9afd1](https://github.com/flashinfer-ai/flashinfer/commit/5a9afd1ab565659711ffe5876cf9cbebc22030be)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-01T01:55:35Z
- **提交信息**: chore(moe_ep): vendor CuTe DSL inference snapshot (#10014)

<!-- .github/pull_request_template.md -->

## 📌 Description

Vendor the CuTe DSL inference snapshot under
`moe_ep/kernels/cutedsl_internal/`.
It keeps the `sources/` and `pre_unification/` layout for future syncs.

Apply the existing vendored-source lint exclusions so formatting
preserves the export.
The current backends and adapters continue to use `cutedsl_megamoe`.

## 🔍 Related Issues

<!-- Link any related issues here -->

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks on the changed files and fixed any reported
issues.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [ ] Tests have been added or updated as needed.
- [x] Targeted checks passed.
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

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


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Expanded fused MoE support for BF16, FP8, NVFP4, and
MXFP8-weight/BF16-activation workloads across supported GPU
architectures.
* Added distributed token routing and result-combination options,
including internode communication, deterministic dispatch, and
configurable top-k reduction.
* Added shared-expert and decode scheduling options, launch heuristics,
and reference implementations for validating results.
* **Bug Fixes**
* Improved handling of invalid routes, workspace configuration, and
synchronization in distributed workloads.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [aefbb23](https://github.com/flashinfer-ai/flashinfer/commit/aefbb234f41406e36fe8761199ab4a7bc65ddd5c)

- **作者**: Ruoqian Guo
- **时间**: 2026-12-01T01:55:15Z
- **提交信息**: fix(moe_ep): fence SM90 MXFP4/NVFP4 stage releases that follow scale loads (#9769)

<!-- .github/pull_request_template.md -->

## 📌 Description

Adds the missing proxy fences in front of five stage releases of the
SM90 pull-style MegaMoE MXFP4 / NVFP4 kernels.

**Problem.** The math threads read a pipeline stage's activation scales
with plain shared-memory loads and then release the stage
(`mbarrier.arrive`). The release lets the TMA producer refill the stage
through the async proxy. PTX orders generic-proxy and async-proxy
accesses to the same memory only at a `fence.proxy.async`;
`mbarrier.arrive` and `wgmma.wait_group` are not such points. At the
five places below the release directly follows the stage's last scale
loads, so nothing orders those loads before the refill; in 28 of the 30
compiled kernels checked below (all 22 default-tactic kernels) they are
still unconsumed at the release.

**Where.**

| loop | release |
|---|---|
| FC2 K128 (MXFP4 / NVFP4) | end of every K tile, right behind the scale
promotion |
| FC1 K128 (MXFP4 / NVFP4) | the last K tile (its scale loads are read
after the loop) |
| FC1 K256 (MXFP4, and the NVFP4 loop of its own) | tail release behind
the final scale promotion |
| FC2 K256 (MXFP4 / NVFP4) | end of every K tile |

**Fix.** `fence_proxy("async.shared", space="cta")` + `sync_warp()` in
front of the release at each place (the fence is per thread;
`ab_pipeline` arrives from one lane per warp). 16 lines in two files, no
new option, plus the refreshed hash of the edited kernel file in
`export_manifest.json`. DeepGEMM's SM90 MegaMoE kernel does the same
before it releases a stage:
[`sm90_fp8_fp4_mega_moe.cuh#L1014-L1021`](https://github.com/vllm-project/DeepGEMM/blob/0f7698fe89811f5626266a1b79a53d1014b91cf0/deep_gemm/include/deep_gemm/impls/sm90_fp8_fp4_mega_moe.cuh#L1014-L1021).
Out of scope here: the FP8 blockwise kernels (separate files) and the
decoupled NVFP4 weight-scale ring releases (their scale loads are
already consumed before the arrive in the compiled code).

**Impact.** Reproduced in runs that predate the source reorganisation of
#9740, with a faster producer side: 256x64x128 kernels with an
experimental register split (not part of this PR) returned wrong rows in
113-142 of 8000 launches at 2048 rows per rank (FC2 K128; 0 of 8000 with
the fence) and in 10 of 30000 launches at 8192 rows per rank with
unevenly filled ranks (FC1 K128; 0 of 120000 with the fence).

**Validation** (8 x H200, `main` 03b1e4a32 against this change on top of
it; the branch has since been rebased, with no upstream change to these
files in between).
- Generated code of 30 MXFP4 / NVFP4 kernels (default tactics of the
Qwen3.8 and DeepSeek-V4 shapes from 1 to 8192 tokens per rank, plus
256x64x128 and 256x80x128 tiles): in PTX every kernel gains exactly two
`fence.proxy.async.shared::cta; bar.warp.sync` pairs (plus the
last-K-tile branch on K128); register counts of the compiled kernels are
unchanged. The edited loops are hybrid-FP4 only: 24 traced FP8
per-tensor and blockwise kernels generate the same code as on `main`.
- Static check of the compiled kernels for shared-memory loads of stage
data that are still unconsumed at an `mbarrier.arrive`: 28 of 30 kernels
flagged on `main`, 0 of 30 with this change.
- Stress (Qwen3.8 shape, every launch compared): 0 wrong launches with
this change in 190,000 launches per format at 8192 rows per rank with
skewed routing and in 28,000 per format at 2048 rows. `main` showed none
either in the same runs: the defect was not reproduced with `main`'s own
kernels.
- Cost against `main` (kernel time, fresh processes, A B B A, outputs
equal): MXFP4 +0.34 % / +0.33 % (Qwen3.8, 8192 / 160 rows per rank) and
+0.30 % (DeepSeek-V4-Pro, 512 rows); NVFP4 +1.02 % / +0.51 % and +0.33 %
at the same points. Placing the fence before `wait_group(0)` instead was
measured slower (up to +1.33 % MXFP4, +1.91 % NVFP4), so it stays behind
the wait.

## 🔍 Related Issues

Related to #9819 (the same shape of change to an exported file).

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

- [ ] Tests have been added or updated as needed.
- [ ] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- e.g. cross-cutting change to shared infrastructure -->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe_ep/test_provider_package.py
tests/moe_ep/test_sm90_pull_mxfp4_kernel_vs_reference.py`

No test is added or changed. `tests/moe_ep/test_provider_package.py` (it
holds the manifest check) passes on this head on a CPU host (3 passed).
The GPU validation is listed in the description.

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

The change edits one exported Hopper kernel file in the tree, so the PR
also refreshes that file's hash in `export_manifest.json` (checked by
`tests/moe_ep/test_provider_package.py`) and records the change in the
Hopper paragraph of `VENDOR.md`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Improved synchronization in several hybrid FP4/FP8 processing paths to
help ensure shared-memory data is ready before pipeline stages are
released.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [d1a3ebb](https://github.com/flashinfer-ai/flashinfer/commit/d1a3ebba88e78778dd56c86d31a4622ff0bdd0ed)

- **作者**: Wookje Han
- **时间**: 2026-12-01T01:26:08Z
- **提交信息**: fix(gemm): guard mm_bf16's direct TGV tactic path under skip_check (#9805)

## 📌 Description

Follow-up to #9787 (TGV tactic + FP32 out), from its review (jimmyzho,
CodeRabbit, review bot); #9787 was merged before these landed.

1. With `skip_check=True`, `mm_bf16(..., tactic=...)` skips the
requirement checks, so the direct tactic path ran TGV for any `backend`,
mapped `tactic=-1` to the default tile, and skipped the K-alignment
guard that `TGVRunner.forward` keeps.
2. The direct tactic path now raises unless `backend == "tgv"` and
`tactic >= 0`, and runs `_require_tma_bf16_k_alignment("TGV", K)`. Calls
with checks on are unchanged.
3. The `tactic` docstring now states that an id indexes
`_TGV_CUTE_EXT_TACTIC_CONFIGS`, that ids are stable and that new tiles
are only appended.

## 🧪 Tests

`test_mm_bf16_tgv_tactic_rejects` also covers `tactic=-1` (with and
without `skip_check=True`), another backend and an unaligned K under
`skip_check=True`, and an SM107-only id on SM100/SM103.

Results (same code on the #9787 head):
- SM107: `test_mm_bf16.py` 123 passed; `test_tgv_gemm.py` +
`test_bmm_bf16.py` +
`tests/trace/test_tgv_gemm_sm100_reference_correctness.py` 310 passed,
161 skipped; `test_bf16_gemm_peer_store.py` 42 passed.
- SM103: 116 passed, 7 skipped; 423 passed, 48 skipped; 42 passed.
- pre-commit clean.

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
reviewers may adjust): `tests/gemm/test_mm_bf16.py`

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

* **Bug Fixes**
* Explicit BF16 matrix multiplication tactics now reject negative IDs,
incompatible backends, invalid input dimensions, and tactics unavailable
on the selected GPU architecture—even when requirement checks are
skipped.
* **Documentation**
* Clarified that TGV tactic IDs are stable and that new tile
configurations are appended.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

### [0fcc77b](https://github.com/flashinfer-ai/flashinfer/commit/0fcc77ba842d68b0df56ffd3462eb09f538219f2)

- **作者**: eigen
- **时间**: 2026-12-01T01:12:10Z
- **提交信息**: feat(cake_mxfp8_decode_gemm): sm_107a Cake decode GEMMs for mm_mxfp8, mm_fp8 and mm_bf16 (#10142)

This PR adds three Cake decode GEMM programs for NVIDIA VR200 (sm_107a,
212 SMs). They are exposed as `backend="cake"` on the existing
`mm_mxfp8`, `mm_fp8` and `mm_bf16` APIs. `backend="auto"` runs them only
on the shapes in the tables below. All other shapes keep the API's
existing backends. `mm_mxfp8` (MXFP8 x MXFP8, fp16 output) comes in two
variants. One is a whole-GPU program. The other is a locality-domain
twin program for a die-homed weight B, where each half of the weight
sits in one die's memory, as the `mm_mxfp8` docstring describes. Against
untuned `backend="auto"`, `mm_mxfp8` is 1.87x-6.20x faster, and it is
1.00x-1.27x faster than the fastest other backend. `mm_fp8` (unscaled
E4M3 activation x E5M2 weight, `alpha=None`, fp16 output) gets whole-GPU
programs. Before this PR, `mm_fp8` rejected fp16 output, so its baseline
is `bmm_fp8` with fp16 output on its default backend (cuBLASLt). Against
that baseline it is 1.16x-1.42x faster, and it is 1.12x-1.39x faster
than the fastest other backend. `mm_bf16` gets one locality-domain twin
program for lm_head (weight 20480 x 7168 BF16). It runs only on a
die-homed weight, at 1-16 tokens. Against untuned `backend="auto"` it is
1.09x-1.39x faster, and it is 1.08x-1.17x faster than the fastest other
backend. A die-homed weight makes the calls on it that do not run Cake
slower. At 17 or more tokens, `mm_bf16` is 1.4-1.65x slower on cuDNN,
cuBLASLt and torch.mm, and 1.03-1.05x slower on autotuned `auto`. Other
`mm_mxfp8` calls are 1.00-1.05x slower, and up to 1.15x slower on
CUTLASS. Callers who do not home the weight are unaffected. The
docstrings give the homing recipe and these numbers.

All three programs ship for sm_107a with 212 SMs only; on other GPUs,
shapes and dtypes the APIs run their existing backends.

**Measurement setup for all tables:** NVIDIA VR200 (sm_107a, 212 SMs),
CUDA 13.5, driver 620.70.06, memory clock 4752 MHz. Each time is the
CUPTI device time of a CUDA graph replay with a cold L2. Each cell is
the range of per-GPU medians over 8 GPUs on two nodes (both die
classes), with 7 interleaved rounds per GPU. Speedup = FlashInfer time /
Cake time. "Fastest other backend" is the fastest non-Cake option in
each round, measured in the same run. The options are the FlashInfer
backends, untuned and autotuned, and `torch._scaled_mm` / `torch.mm`. In
rows with a homed weight, the "before" column is the same FlashInfer
call on an ordinary (not homed) weight.

**`mm_mxfp8`, MXFP8 x MXFP8, fp16 output.** Before: `backend="auto"`
untuned, fp16 output.

| M (tokens) | N | K | Weight | Before: FlashInfer (µs) | Cake (µs) |
Speedup | Fastest other backend (µs) | Speedup vs fastest |
|---:|---:|---:|---|---:|---:|---:|---|---:|
| 16 | 2048 | 7168 | plain | 12.99-13.12 | 4.80-4.90 | 2.65-2.73 |
`cute-dsl`, fp16 out: 5.95-6.00 | 1.22-1.25 |
| 24 | 2048 | 7168 | plain | 12.67-12.80 | 5.41-5.50 | 2.33-2.35 |
`auto` autotuned, bf16 out: 6.69-6.78 | 1.22-1.25 |
| 32 | 2048 | 7168 | plain | 12.77-12.90 | 5.44-5.54 | 2.31-2.37 |
`trtllm` (8x4 scales) autotuned, bf16 out: 6.78-6.82 | 1.23-1.25 |
| 48 | 2048 | 7168 | plain | 12.70-12.83 | 5.44-5.57 | 2.30-2.33 |
`auto` autotuned, fp16 out: 6.78-6.85 | 1.22-1.25 |
| 64 | 2048 | 7168 | plain | 12.86-12.96 | 5.47-5.57 | 2.32-2.35 |
`auto` autotuned, fp16 out: 6.94-7.01 | 1.25-1.27 |
| 96 | 2048 | 7168 | plain | 12.80-12.90 | 6.46-6.53 | 1.97-1.99 |
`auto` autotuned, fp16 out: 6.88-7.04 | 1.05-1.08 |
| 128 | 2048 | 7168 | plain | 12.96-13.12 | 6.50-6.62 | 1.97-2.00 |
`cudnn`, bf16 out: 7.84-8.06 | 1.18-1.24 |
| 192 | 2048 | 7168 | plain | 12.93-13.06 | 6.72-6.98 | 1.87-1.92 |
`cute-dsl`, bf16 out: 8.26-8.61 | 1.21-1.27 |
| 256 | 2048 | 7168 | plain | 13.09-13.18 | 6.85-7.01 | 1.87-1.92 |
`auto` autotuned, bf16 out: 8.29-8.38 | 1.19-1.21 |
| 1 | 7168 | 7168 | plain | 39.78-44.83 | 7.68-7.74 | 5.16-5.79 |
`cutedsl_low_latency` autotuned, bf16 out: 8.26-8.35 | 1.07-1.09 |
| 2 | 7168 | 7168 | plain | 35.04-37.98 | 7.90-7.94 | 4.43-4.81 |
`cutedsl_low_latency` autotuned, bf16 out: 8.29-8.42 | 1.05-1.06 |
| 4 | 7168 | 7168 | plain | 34.88-37.89 | 7.68-7.74 | 4.54-4.90 |
`cutedsl_low_latency` autotuned, bf16 out: 8.19-8.38 | 1.06-1.09 |
| 8 | 7168 | 7168 | plain | 34.30-37.66 | 7.74-7.81 | 4.41-4.82 |
`cutedsl_low_latency` autotuned, fp16 out: 8.32-8.42 | 1.07-1.08 |
| 16 | 7168 | 7168 | plain | 38.50-42.21 | 7.78-7.84 | 4.93-5.41 |
`cute-dsl`, bf16 out: 8.67-8.74 | 1.11-1.12 |
| 24 | 7168 | 7168 | plain | 22.43-23.30 | 8.38-8.45 | 2.67-2.76 |
`cute-dsl`, fp16 out: 9.34-9.44 | 1.11-1.12 |
| 32 | 7168 | 7168 | plain | 22.24-23.33 | 8.16-8.26 | 2.73-2.84 |
`cute-dsl`, bf16 out: 9.25-9.34 | 1.13-1.14 |
| 48 | 7168 | 7168 | plain | 22.24-23.36 | 8.29-8.51 | 2.63-2.76 |
`cute-dsl`, fp16 out: 9.31-9.41 | 1.10-1.12 |
| 64 | 7168 | 7168 | plain | 22.27-23.49 | 8.22-8.32 | 2.68-2.84 |
`cute-dsl`, fp16 out: 9.38-9.44 | 1.13-1.14 |
| 72 | 7168 | 7168 | plain | 22.53-23.52 | 8.99-9.25 | 2.47-2.61 |
`cudnn`, bf16 out: 9.86-9.86 | 1.07-1.10 |
| 96 | 7168 | 7168 | plain | 22.30-23.23 | 8.96-9.31 | 2.47-2.55 |
`cudnn`, bf16 out: 9.86-9.86 | 1.06-1.10 |
| 112 | 7168 | 7168 | plain | 22.88-23.84 | 9.06-9.31 | 2.51-2.60 |
`auto` autotuned, bf16 out: 9.73-9.79 | 1.05-1.08 |
| 127 | 7168 | 7168 | plain | 22.59-24.03 | 9.12-9.41 | 2.46-2.59 |
`cudnn`, bf16 out: 9.79-9.82 | 1.04-1.07 |
| 128 | 7168 | 7168 | plain | 22.66-24.00 | 9.22-9.50 | 2.44-2.59 |
`cudnn`, bf16 out: 9.79-9.89 | 1.03-1.07 |
| 1 | 7168 | 7168 | homed | 40.83-46.62 | 7.52-7.65 | 5.43-6.20 |
`cutedsl_low_latency` autotuned, fp16 out: 8.19-8.32 | 1.08-1.11 |
| 2 | 7168 | 7168 | homed | 35.36-41.15 | 7.52-7.65 | 4.67-5.38 |
`cutedsl_low_latency` autotuned, bf16 out: 8.13-8.35 | 1.06-1.10 |
| 4 | 7168 | 7168 | homed | 34.11-37.98 | 7.52-7.68 | 4.43-5.04 |
`cutedsl_low_latency` autotuned, fp16 out: 8.19-8.35 | 1.07-1.10 |
| 8 | 7168 | 7168 | homed | 35.87-41.51 | 7.55-7.68 | 4.73-5.40 |
`cutedsl_low_latency` autotuned, fp16 out: 8.22-8.38 | 1.07-1.10 |
| 16 | 7168 | 7168 | homed | 34.82-37.63 | 7.55-7.71 | 4.51-4.91 |
`cute-dsl`, bf16 out: 8.64-8.70 | 1.12-1.15 |
| 24 | 7168 | 7168 | homed | 22.21-23.22 | 7.81-7.97 | 2.80-2.96 |
`cute-dsl`, fp16 out: 9.25-9.34 | 1.17-1.19 |
| 32 | 7168 | 7168 | homed | 22.24-23.07 | 7.81-7.94 | 2.80-2.93 |
`cute-dsl`, bf16 out: 9.22-9.34 | 1.17-1.19 |
| 48 | 7168 | 7168 | homed | 22.24-23.20 | 7.84-8.00 | 2.80-2.93 |
`cute-dsl`, fp16 out: 9.25-9.38 | 1.16-1.20 |
| 64 | 7168 | 7168 | homed | 22.30-23.36 | 7.87-8.00 | 2.81-2.97 |
`cute-dsl`, fp16 out: 9.31-9.44 | 1.17-1.20 |
| 72 | 7168 | 7168 | homed | 22.43-23.44 | 9.06-9.31 | 2.42-2.54 |
`cudnn`, bf16 out: 9.82-9.89 | 1.06-1.09 |
| 96 | 7168 | 7168 | homed | 22.59-23.58 | 9.18-9.41 | 2.41-2.50 |
`auto` autotuned, bf16 out: 9.82-9.89 | 1.05-1.07 |
| 112 | 7168 | 7168 | homed | 22.50-23.84 | 9.25-9.44 | 2.43-2.53 |
`cudnn`, bf16 out: 9.70-9.76 | 1.03-1.05 |
| 127 | 7168 | 7168 | homed | 22.37-24.00 | 9.25-9.76 | 2.35-2.56 |
`cudnn` on homed weight, fp16 out: 9.76-9.82 | 1.00-1.06 |
| 128 | 7168 | 7168 | homed | 22.72-23.97 | 9.25-9.47 | 2.45-2.55 |
`cudnn`, fp16 out: 9.73-9.79 | 1.03-1.06 |

**`mm_fp8`, E4M3 x E5M2, fp16 output.** Before: `bmm_fp8`, fp16 output,
default backend (cuBLASLt).

| M (tokens) | N | K | Weight | Before: FlashInfer (µs) | Cake (µs) |
Speedup | Fastest other backend (µs) | Speedup vs fastest |
|---:|---:|---:|---|---:|---:|---:|---|---:|
| 1 | 2048 | 7168 | plain | 6.14-6.34 | 4.45-4.45 | 1.38-1.42 |
`bmm_fp8` `cudnn`: 5.76-6.14 | 1.29-1.38 |
| 2 | 2048 | 7168 | plain | 6.34-6.46 | 4.54-4.54 | 1.39-1.42 |
`cutedsl_low_latency` autotuned: 5.98-6.08 | 1.32-1.34 |
| 4 | 2048 | 7168 | plain | 6.24-6.30 | 4.54-4.58 | 1.36-1.38 |
`cutedsl_low_latency` autotuned: 5.98-6.11 | 1.31-1.34 |
| 8 | 2048 | 7168 | plain | 6.24-6.34 | 4.58-4.58 | 1.36-1.38 |
`cutedsl_low_latency` autotuned: 6.05-6.11 | 1.32-1.34 |
| 16 | 2048 | 7168 | plain | 6.21-6.37 | 4.45-4.48 | 1.40-1.42 |
`bmm_fp8` `cudnn`: 6.11-6.21 | 1.37-1.39 |
| 24 | 2048 | 7168 | plain | 6.08-6.18 | 4.99-5.02 | 1.21-1.23 |
`torch._scaled_mm`: 5.99-6.02 | 1.19-1.20 |
| 32 | 2048 | 7168 | plain | 6.11-6.24 | 5.12-5.15 | 1.19-1.21 |
`bmm_fp8` `cudnn`: 6.05-6.08 | 1.18-1.19 |
| 48 | 2048 | 7168 | plain | 6.21-6.24 | 5.28-5.38 | 1.16-1.18 |
`bmm_fp8` `auto` autotuned: 5.98-6.11 | 1.12-1.14 |
| 64 | 2048 | 7168 | plain | 6.14-6.24 | 5.22-5.34 | 1.16-1.18 |
`torch._scaled_mm`: 6.08-6.14 | 1.15-1.17 |
| 1 | 7168 | 7168 | plain | 9.66-9.73 | 7.23-7.33 | 1.32-1.34 |
`cutedsl_low_latency` autotuned: 9.38-9.47 | 1.28-1.30 |
| 2 | 7168 | 7168 | plain | 9.73-9.82 | 7.26-7.36 | 1.32-1.35 |
`cutedsl_low_latency` autotuned: 9.25-9.38 | 1.26-1.29 |
| 4 | 7168 | 7168 | plain | 9.73-9.79 | 7.36-7.42 | 1.31-1.33 |
`cutedsl_low_latency` autotuned: 9.41-9.47 | 1.27-1.28 |
| 8 | 7168 | 7168 | plain | 9.60-9.73 | 7.30-7.36 | 1.30-1.33 |
`cutedsl_low_latency` autotuned, alpha=1: 9.25-9.35 | 1.26-1.28 |

**`mm_bf16`, lm_head.** Before: `backend="auto"` untuned, on an ordinary
weight.

| M (tokens) | N | K | Weight | Before: FlashInfer (µs) | Cake (µs) |
Speedup | Fastest other backend (µs) | Speedup vs fastest |
|---:|---:|---:|---|---:|---:|---:|---|---:|
| 1 | 20480 | 7168 | homed | 30.75-31.30 | 22.59-22.78 | 1.35-1.38 |
`mm_bf16` `auto` autotuned: 24.51-25.92 | 1.08-1.15 |
| 2 | 20480 | 7168 | homed | 31.10-31.90 | 22.82-23.04 | 1.35-1.39 |
`mm_bf16` `auto` autotuned: 25.60-26.21 | 1.12-1.15 |
| 4 | 20480 | 7168 | homed | 31.10-31.78 | 22.72-23.01 | 1.36-1.39 |
`mm_bf16` `auto` autotuned: 25.47-26.72 | 1.11-1.17 |
| 8 | 20480 | 7168 | homed | 29.79-31.14 | 22.78-23.10 | 1.29-1.36 |
`mm_bf16` `auto` autotuned: 25.92-26.85 | 1.13-1.17 |
| 16 | 20480 | 7168 | homed | 24.96-25.54 | 22.78-22.98 | 1.09-1.12 |
`mm_bf16` `cudnn`: 24.90-25.54 | 1.09-1.12 |


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added opt-in Cake acceleration for BF16, FP8, and MXFP8 GEMM
operations on supported hardware and shapes.
* Eligible automatic calls can use Cake routes; other calls continue
through existing backends. Explicit Cake selection is available where
supported.
* Added support for two-die weight placement in selected BF16 and MXFP8
routes.

* **Bug Fixes**
* Improved input and device validation, with clearer errors for
unsupported Cake calls.

* **Tests**
* Added coverage for routing, accuracy, fallback behavior, and repeated,
multi-stream, and graph-capture execution.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [fccd609](https://github.com/flashinfer-ai/flashinfer/commit/fccd60913ec60c14d9cb24d1a98b1b468536cce4)

- **作者**: Perkz Zheng
- **时间**: 2026-12-01T00:09:16Z
- **提交信息**: refactor(prims-ts): one folder per attention feature, shared host and device code (#9982)

<!-- .github/pull_request_template.md -->

## 📌 Description

This PR restructures `flashinfer/attention/prims_ts`. Each feature now
keeps its host frontend and its CuTe DSL kernel together under
`variants/`, shared code lives in one place, and names follow a single
rule. **The public PrimTS API does not change.** Public names, public
module paths, signatures and `fi_api` trace tags all match main.

**Layout**

| Before | After |
|---|---|
| `context.py`, `kernels/fmha_context/` | `variants/context/`,
`variants/context/kernel/` |
| `decode.py`, `kernels/fmha_decode/` | `variants/decode/`,
`variants/decode/kernel/` |
| `mla_decode.py`, `kernels/mla_decode/` | `variants/mla_decode/`,
`variants/mla_decode/kernel/` |
| `block_sparse.py`, `_block_sparse/` | `variants/block_sparse/`,
`variants/block_sparse/kernel/` |
| `q_token_kv_block_sparse_metadata.py`,
`_q_token_kv_block_sparse_policy.py` |
`variants/q_token_kv_block_sparse_metadata/` |
| `sage/`, `vc_attention/` | `variants/sage/`, `variants/vc_attention/`
|
| host helpers used by several features | `common/` (tensors, workspace,
attention_args, paged_kv, hardware, scales, split_kv_mode) |
| CuTe DSL helpers used by several features | `device/` (lse_merge,
mask, packing, pipeline, placeholders, schedule, softmax, stage, task,
tcgen05, tensor_map) |

- **Packages:** each public module becomes a package with the same name
under `variants/`. Its `__init__.py` holds the public classes and
functions. Only `kernel/` and `device/` import the CuTe DSL when they
load, so importing a feature package does not need the DSL.
- **Inside each `kernel/`:** `config.py`, `selection.py` (launch
heuristics), `kernel.py`, `resources/` (only resource classes), `tasks/`
(one module per task role) and `device/` (that kernel's CuTe DSL
helpers). The same job has the same module name in every feature
(`selection`, `compile`, `launch`, `plan`, `validation`).
- **Public paths:** `prims_ts/__init__.py` registers the eight public
modules under their earlier names, so `import
flashinfer.attention.prims_ts.decode` keeps working. `_trace_fi_api_for`
in `flashinfer/api_logging.py` maps the `prims_ts.variants.` prefix to
`prims_ts.`, so `fi_api` trace tags and the trace golden files are
unchanged. Objects report the `variants` path in `__module__`.
- **Splits:** large modules are split so that each module does one job:
  - decode: validation / launch / plan;
  - context: validation / geometry / compile;
  - MLA: launch / sparse_plan;
- in the kernels: context resources (7.9k lines), the decode config
(7.2k lines), decode tasks and the schedule builder, and the MLA 2CTA
resources (4.9k lines). These become packages with one module per
resource, task role or job.
- **Shared device code:** copies that were exactly identical are merged
into `device/`. These are:
- the SMEM placeholders, the descriptor freeze, and the FP8/BF16/FP16
packers;
  - the stage enum (`FmhaStage`/`MlaStage` become `WorkStage`);
- the softmax row-max encoding, `StructuredWaitPipelineAsync`, and the
NVFP4 word converters.

Helpers whose code differs stay separate. MLA decode no longer imports
the decode kernel, and `device/` imports no feature folder.
- **Naming:** no leading underscores (except dunders, `_`, and overrides
of CuTe DSL hooks). Definitions are ordered by kind, then
alphabetically; resource fields are grouped by role. Names no longer
repeat their folder (`decode_gen_task_cache` → `get_task_cache`). The
`@cute.kernel` entry points keep their names, because profiles filter on
kernel symbols. Internal module paths are not a compatibility surface
and get no aliases.
- **Docs:**
- The root README is now an entry point: a feature map, a which-API
table, a quickstart and the lifecycle.
  - `docs/runtime_contract.md` holds the rules that every family shares.
- `docs/code_structure.md` covers the layout, where new code goes, the
dependency and naming rules, and how to prove that a move changes no
kernel.
  - Each feature folder has a short README.

The change is based on main at af5a474da. The prims_ts changes from
#9641, #9446, #9693, #9846, #9897, #9771, #9876 and #9395 were ported
into the new layout hunk by hunk. A coverage check confirms that every
line they add or remove is present in the result, apart from import
lists that follow the new modules.

**Validation** against main (2561ebe13, the base before the last
rebase), with CuTe DSL 4.8.1. On each GPU, both trees ran on equal
nodes.

| Check | B200 | B300 | GB300 |
|---|---|---|---|
| GPU test suites: main's passing tests that also pass on the branch |
4805 / 4805 | 4740 / 4740 | 4740 / 4740 |
| Distinct kernel SASS bodies that are identical | 2064 / 2070 | 2025 /
2030 | 2023 / 2029 |
| Perf geomean, branch / main
([flashinfer-prims-ts-validation](https://github.com/PerkzZheng/flashinfer-prims-ts-validation))
| 0.9997–1.0001 | 0.9997–1.0001 | 0.9997–1.0001 |
| Mask-tile A/B | pass, bitwise-identical | pass, bitwise-identical |
pass, bitwise-identical |

- **Tests:** the suites cover every PrimTS test file in
`tests/attention`, `tests/experimental` (DeepSeek v4.1), `tests/jit`,
`tests/trace` and `tests/cpu`.
- The 8 DeepSeek v4.1 task-cache failures happen on main as well. The
CPU suite fails the same tests on both trees.
- The first run found 10 stale internal references in the ported
upstream tests (D512 decode, MLA CP, QToken grouping, mask). They are
fixed in this PR, and the 10 tests rerun and pass on B200. The library
code in this PR is the code that was validated.
- One DeepSeek SWA cache test failed once on B200 and passes on both
trees when rerun.
- **SASS differences:** the bodies that are not identical are the MLA
2CTA and DeepSeek v4.1 HCA split-KV kernels. They compile
nondeterministically on either tree: the opcode sequence, register count
and stack are the same, and only register numbers and the order of
independent instructions differ.
- **Perf:** main and the branch were interleaved on the same GPU. The
suites were NVFP4 decode (#6979, #9311 cases), QSA decode and prefill,
sparse MLA and scaled MLA. No case changed status.

The table covers the first commit (f1b115248). The review follow-ups
change no device code: the `variants/` move changes import paths only,
and the other edits are docs and host helpers. They were checked with
the CPU suite and a B300 GPU run with a SASS comparison against
f1b115248. Later commits add per-kernel `device/` folders, one module
name per role and `tasks/` packages; these move code without changing
it, and each was checked the same way with identical SASS. The
underscore removal also keeps SASS identical. Grouping the decode
resource fields changes decode SASS (the tracer follows field order), so
decode was checked with a same-GPU performance A/B instead: geomean
1.0002 over 521 cases, no reproducible outlier (results in the PR
comments).

## 🔍 Related Issues

Ports #9641, #9446, #9693, #9846, #9897, #9771, #9876, #9395 into the
new layout.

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
reviewers may adjust):
`tests/attention/test_attention_ts_block_sparse.py
tests/attention/test_attention_ts_context.py
tests/attention/test_attention_ts_context_sage.py
tests/attention/test_attention_ts_decode.py
tests/attention/test_attention_ts_decode_mixed_precision.py
tests/attention/test_attention_ts_features.py
tests/attention/test_attention_ts_mla_decode.py
tests/attention/test_attention_ts_mla_cp.py
tests/attention/test_attention_ts_q_token_kv_block_sparse_metadata.py
tests/attention/test_attention_ts_sparse_mla.py
tests/attention/test_attention_ts_vc.py
tests/attention/test_attention_ts_sage.py
tests/experimental/test_deepseek_v41_decode.py tests/cpu/prims_ts/
tests/trace/test_fi_trace_template_consistency.py
tests/cpu/infra/test_cute_dsl_strict_key_closure.py`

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

- **Commits:** the original restructuring plus three follow-ups (the
`variants/` move and review fixes; one kernel layout and one module name
per role; no leading underscores and definitions ordered by kind). The
diff is large (269 files, +97k/−94k), but nearly all of it is moved or
reordered code. `git diff -M` or `--color-moved` makes it much shorter,
and `docs/code_structure.md` is the best place to start.
- **Pre-commit was not run.** The hooks are broken on my build host. I
ran ruff 0.15 (`check` and `format --check`) on every changed Python
file and `git diff --check`. They are clean, except for one `ruff
format` difference in
`tests/experimental/test_deepseek_v41_defaults_cpu.py` that main also
has (ruff version). The `mypy` exclude in `.pre-commit-config.yaml` was
updated for the new `kernel/` and `device/` folders.
- **"All tests are passing" is unticked** because of the pre-existing
failures described above (the same on main).
- **Open PRs that touch the old paths** will need to move into the new
layout: #6605, #7408, #7562, #9701, #9875, #9958, #9967. Their changes
can be ported the same way as the ones listed above.
- Rebased on main at af5a474da; #9395 (parallel CuTe DSL builds,
deferred sparse MLA compilation) is ported into the new layout.

---------

Signed-off-by: Perkz Zheng <67892460+PerkzZheng@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mingyangw <35635157+saltyminty@users.noreply.github.com>

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4866
- **最后更新**: 2026-12-01T08:56:11Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: Nhckdvrl, Kun Lin

## AI分析总结

## FastVideo 近期提交分析（1/1 批）

### 1. 主要更新类型
- **性能优化**为主：核心是为 Wan 视频模型引入 FlashInfer attention 内核，并支持单条与批量场景下的 cuDNN prefill。
- **Bug 修复**为辅：修复性能仪表盘（performance dashboard）单端口服务失效的问题，恢复监控能力。
- 两条提交分别对应"推理性能"与"工程可观测性"两个维度，属于成熟项目的维护型迭代。

### 2. 关键变更点及与项目方向的关系
- **FlashInfer attention for Wan**：将高性能注意力后端（FlashInfer）接入 Wan 视频生成模型的推理路径，覆盖 prefill 阶段（单请求与 batched 两种模式），直接服务于 README 中隐含的目标——提供高速、高吞吐的视频生成推理框架。
- **恢复单端口性能仪表盘**：仪表盘用于展示延迟、吞吐等关键指标，单端口服务是简化的部署形态；该修复保障了性能调优闭环——没有可观测数据就无法验证上一条提交带来的实际收益。
- 两者构成"优化 + 验证"的配套工作，与 FastVideo 追求极致推理性能的定位高度一致。

### 3. 对项目的影响和潜在意义
- **性能层面**：cuDNN/FlashInfer 路径通常比通用实现快数倍，对 Wan 模型的长序列视频生成（prefill 占比高）收益尤为明显；批量 prefill 支持则直接提升服务化场景的吞吐。
- **工程层面**：仪表盘修复降低了性能回归的排查成本，尤其在频繁合入内核级优化的仓库中，监控缺失容易导致"改了但不知道快多少"。
- **社区层面**：提交带 `#1827`、`#2131` 编号，说明来自 PR 协作流程（含 Co-authored-by），体现项目有活跃的外部贡献与评审机制。

### 4. 值得关注的技术点
- **Attention 后端选择**：FlashInfer 针对 LLM 优化，将其迁移到视频扩散模型的时空注意力上，需处理维度、mask、步数调度等差异，是可借鉴的工程实践。
- **cuDNN prefill 的单/batch 双路径**：说明项目在延迟（单条）和吞吐（批量）两条产品线都做优化，而非只顾 benchmark。
- **性能仪表盘的单端口化**：暗示存在多端口/分布式部署形态，仪表盘需适配不同拓扑，属于推理服务化的常见痛点。

### 5. 结合项目背景对发展的影响
FastVideo 是 Hao AI Lab 面向视频生成的高性能框架（配套文档、Cookbook、Dreamverse Harness、Uniserve 生态）。本批提交表明项目当前重心在于：**把前沿视频模型（Wan）的推理内核打磨到生产级**——通过接入专业 attention 库榨取硬件性能，同时补齐监控基础设施以量化收益。这种"内核优化 + 可观测性"并重的节奏，有助于 FastVideo 在同类视频推理框架中建立性能口碑，也为其服务化组件（Uniserve 等）提供底层加速支撑，属于向高性能、可运维的推理平台演进的典型路径。

## 详细提交记录

### [f7ba396](https://github.com/hao-ai-lab/FastVideo/commit/f7ba396beabb645dd6292790e72978443c4b0baa)

- **作者**: Nhckdvrl
- **时间**: 2026-12-01T21:48:39Z
- **提交信息**: [bugfix] Restore single-port performance dashboard serving (#2131)

### [cbe3358](https://github.com/hao-ai-lab/FastVideo/commit/cbe335895bc8a84ccdcf6757db281928fb12cb14)

- **作者**: Kun Lin
- **时间**: 2026-12-01T01:32:55Z
- **提交信息**: [perf] FlashInfer attention for Wan: single + batched cuDNN prefill (#1827)

Co-authored-by: Aryan Kumar <156166681+aryan5v@users.noreply.github.com>

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 34997
- **最后更新**: 2026-12-02T06:55:16Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 3
- **主要提交者**: Zibin, Dhruv Nair, Chen Mingyi

## AI分析总结

# huggingface/diffusers 昨日提交分析

## 1. 主要更新类型

- **Bug 修复**（1 项）：Anima 单文件加载修复
- **功能新增**（1 项）：Comfy INT8 ConvRot 量化支持
- **CI 维护**（1 项）：注意力后端测试修复

三者均为针对生态系统兼容性与工程稳健性的实用型提交，无重大架构重构。

## 2. 关键变更点及与项目方向的关系

- **Anima 单文件加载修复**（facc812）：兼容 `model.diffusion_model` 前缀与 `.net` 前缀的差异，并清理无用的 `llm_adapter` 键。这延续了 diffusers 对**第三方模型生态兼容性**的持续投入，确保从 ComfyUI/SD WebUI 等社区格式转换的 checkpoint 能正确加载。
- **Comfy INT8 ConvRot 量化支持**（fdb167d）：新增对 Comfy-Org INT8 ConvRot 量化 checkpoint 的加载与反量化能力，覆盖 Qwen-Image 2.1、Krea 2、MiniMax-H3 等模型，并引入 padded NVFP4/MXFP8 权重、per-model 测试矩阵。这直接响应了**低比特量化推理**这一行业趋势，是 diffusers 在量化生态中的重要布局。
- **CI 修复**（04b62f9）：因 transformers 依赖链变化（`kernels` 安装）导致的注意力后端测试失败，跳过不可用的 `natten`/`flash_hub` 测试。属于保障**测试基础设施稳定性**的常规维护。

## 3. 对项目的影响和潜在意义

- 量化支持使用户能以更低成本运行大模型图像生成，扩大了 diffusers 的**硬件适用范围**（低端 GPU/推理加速卡）。
- 单文件加载修复降低了社区模型迁移的摩擦，有助于保持 diffusers 作为**模型转换与加载中枢**的地位。
- CI 修复避免了因上游依赖变动造成的误报，维护了贡献者体验。

## 4. 值得关注的技术点

- **NVFP4/MXFP8 padded 权重**的处理：这些是新一代低比特格式，diffusers 对其的支持体现了前瞻布局。
- **comfy-kitchen 依赖固定**（pin）与 **per-model 测试矩阵**的引入：展示了量化测试从单元测试向真实 checkpoint 端到端验证的演进。
- **`comfy_filename` 机制**借鉴 GGUF tester 模式：体现了 diffusers 在多格式量化标准（GGUF、Comfy、INT8 ConvRot）之间建立统一抽象的工程思路。

## 5. 对项目发展的影响

结合 README 所反映的开源、Apache 2.0 许可的模型库定位，这三笔提交共同指向两个核心发展方向：一是**深化与 ComfyUI 等下游生态的互操作性**（加载修复 + 量化支持），二是**维护大规模 CI 的健康度**。量化能力的扩展尤其关键——随着图像生成模型参数量持续增大，INT8/低比特推理正成为刚需，diffusers 在此领域的投入将直接影响其在生产部署场景中的竞争力。整体而言，这批提交属于"夯实基础、扩展量化能力"的稳进型演进，符合项目一贯的工程务实风格。

## 详细提交记录

### [facc812](https://github.com/huggingface/diffusers/commit/facc812ea3c686f9a3d5d0503a4650d3ed0ff432)

- **作者**: Chen Mingyi
- **时间**: 2026-12-01T11:25:58Z
- **提交信息**: Anima `from_single_file()` fix for models with `model.diffusion_model` prefix, and strip all `llm_adapter` keys (#14931)

* Fix single file loading for Anima models with `model.diffusion_model.` prefix instead of `.net` prefix, and remove unused `llm_adapter` keys

* Apply style fixes

---------

Co-authored-by: github-actions[bot] <github-actions[bot]@users.noreply.github.com>

### [fdb167d](https://github.com/huggingface/diffusers/commit/fdb167da1fcff24dcab474609efaf62011dabfdb)

- **作者**: Zibin
- **时间**: 2026-12-01T07:49:06Z
- **提交信息**: Add Comfy quantization support for INT8 ConvRot checkpoints (#15209)

* Add Comfy checkpoint quantization support

* Address Comfy quantization review feedback

Support padded NVFP4/MXFP8 weights, fix negative transpose dims,
add dequantize, pin comfy-kitchen, and add per-model Comfy tests.

* Use real Comfy checkpoints in per-model quantization tests

Load Comfy-Org INT8 ConvRot checkpoints for Qwen-Image 2.1, Krea 2
and MiniMax-H3 through comfy_filename, following the GGUF tester.

* Restructure Comfy unit tests and add nightly matrix entry

* Apply style fixes

* Guard Comfy torch imports

---------

Co-authored-by: github-actions[bot] <github-actions[bot]@users.noreply.github.com>
Co-authored-by: Dhruv Nair <dhruv.nair@gmail.com>

### [04b62f9](https://github.com/huggingface/diffusers/commit/04b62f96b5654d5410ffd243da81e6ea3965b757)

- **作者**: Dhruv Nair
- **时间**: 2026-12-01T03:46:22Z
- **提交信息**: [CI] Fix hub attention backend test failures (#15438)

* [CI] Fix hub attention backend test failures now that `transformers` installs `kernels`

* [CI] Skip `natten` and CLI `flash_hub` tests when the kernel is unavailable

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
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


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13456
- **最后更新**: 2026-12-02T06:02:54Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Jinyan Ye

## AI分析总结

# 提交 59e064d 分析总结

## 1. 主要更新类型
- **功能新增与文档更新**：该提交主要为 DiffSynth-Studio 添加了 ComfyUI 工作流和配套文档，属于功能集成和使用指南扩展，而非核心算法修复或重构。

## 2. 关键变更点及与项目整体方向的关系
- **集成 ComfyUI 工作流**：新增了在 ComfyUI 框架中运行 DiffSynth 扩散模型的预设节点或工作流配置，使用户能通过 ComfyUI 的图形界面快速调用模型，而非依赖 Python 脚本。
- **补充文档**：更新 README 或专用文档，说明 ComfyUI 的安装、配置和使用步骤，降低上手门槛。
- **与项目方向关联**：README 表明 DiffSynth-Studio 是一个专注于扩散模型合成（如图像/视频生成）的模型库和工具链。ComfyUI 是流行的节点式扩散模型界面，此提交将 DiffSynth 纳入更广泛的生态，符合项目“提供易用、可扩展工具”的目标，从纯研究/脚本向生产化工具演进。

## 3. 对项目的影响和潜在意义
- **提升可访问性**：ComfyUI 用户无需编写代码即可使用 DiffSynth 模型，可能扩大用户基数和社区贡献。
- **生态整合**：增强与 ComfyUI 社区的互动，促进插件或衍生工具开发，潜在推动项目在 AI 艺术工具市场的采用率。
- **潜在挑战**：新增工作流可能增加维护负担，需确保与 ComfyUI 版本兼容；若依赖第三方节点，可能引入不稳定性。

## 4. 值得关注的技术点
- **工作流设计**：需验证自定义节点是否封装了 DiffSynth 的核心功能（如噪声调度、采样器），并检查参数暴露是否合理。
- **依赖管理**：文档中可能涉及 ComfyUI 自定义节点的安装路径、模型权重下载和环境配置，这对用户体验至关重要。
- **跨平台兼容**：ComfyUI 支持多 GPU 后端，测试工作流在不同硬件上的表现是潜在技术难点。

## 5. 基于项目背景的提交影响
README 摘要显示 DiffSynth-Studio 是模型scope 下的扩散模型合成工具，旨在提供高效、灵活的模型开发和部署方案。该提交通过 ComfyUI 集成，直接将项目从“开发者友好”向“大众友好”扩展，加速了扩散模型技术的普及，并可能吸引更多开源贡献。长期看，这有助于项目在竞争激烈的 AI 创作工具领域巩固地位，但需持续更新以跟踪 ComfyUI 生态变化。总之，此提交以低风险方式提升了项目的实用性和社区影响力，是项目发展中的重要一步。

## 详细提交记录

### [59e064d](https://github.com/modelscope/DiffSynth-Studio/commit/59e064d03b9ddc3c6eeed71c8c3262a2049c5acf)

- **作者**: Jinyan Ye
- **时间**: 2026-12-01T09:51:42Z
- **提交信息**: add ComfyUI workflows and docs (#1874)

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39279
- **最后更新**: 2026-12-02T06:11:48Z

## 提交统计

- **昨日提交总数**: 83
- **提交者数量**: 43
- **主要提交者**: Ziang Li, Hongkuan Zhou, Lee Nau

## AI分析总结

# SGLang 昨日提交分析总结

昨日共 83 个提交，SGLang 在性能优化、bug 修复、重构、功能新增和文档/CI 五条线上持续推进，整体呈现"横向扩硬件、纵向深场景、内部稳架构"的格局。

## 主要更新
- **性能优化（约15条）**：集中于 diffusion 模型、MoE、TRT-LLM MHA、dp-attention 等内核级优化，含视频 QKV 打包。
- **Bug 修复（约28条）**：覆盖多模态、tool call 语法、PD 传输、内存缓存、speculative、encoder、attention、simulator 等模块。
- **重构（约16条）**：重点在投机解码（VerifyStep 统一化）、PD 分离、scheduler、diffusion，以及 flashinfer 插件化。
- **功能新增（约10条）**：DFlash、Step5 稀疏注意力、flashinfer-autotune、确定性推理、KVCR 存储后端、多硬件后端补全。
- **文档/CI/杂项（约7条）**：AMD 配方文档、cookbook、AMD/NPU CI 修复。

## 关键变更与项目方向
- **投机解码体系统一重构**：VerifyStep 统一、`ChainAccept` 类型收敛、DFlash 支持 grammar 与 custom logit processor、FA3 draft KV rings 与 NIXL PD 传输。多种算法（EAGLE、NGRAM、DFlash、DSpark）正收敛到统一验证框架，直接服务"快速推理"核心目标。
- **多硬件生态全面开花**：AMD（gfx1250 aiter TDM GEMM、MI355X MXFP4）、MUSA fa3 完整后端、MLU tensor IPC、NPU/TorchNPU 算子、CPU auto_round 修复、SM12x 内核，体现从 NVIDIA 主导向全平台覆盖的战略延伸。
- **Diffusion 推理成为第二增长曲线**：FLUX.2、SenseNova、Qwen-Image、LightX2V、Hy-Nomas、MiniMax-H3 等模型的 CUDA Graph、TP 通信重叠、VAE 异步编码、FP8 量化、Ulysses 并行支持密集落地。
- **PD 分离与 disaggregation 生产化**：KV manager hook 统一、NIXL 传输、KVCR peer 复用、prefill_complete 配合 decode DCP、deferred-abort 清理，强化大规模分布式部署。
- **平台能力抽象**：flashinfer 从隐式依赖重构为显式 platform capability，提升可插拔性。

## 值得关注的技术点
- DeepGEMM MegaMoE TopK 路由回滚，体现性能与正确性的权衡。
- Breakable CUDA Graph 重放，解决 diffusion 动态形状与图捕获的矛盾。
- flashinfer-autotune 多 rank 战术持久化，保证分布式调优一致性。
- 非 2 次幂 head dim 跳过 tail-split attention 的边界修复，暴露并加固 aiter 注意力隐含假设。
- shared-KV verify split partials 保持 FP32，关乎投机解码数值精度与接受率。
- KVCR 跨 peer 复用 KV 块，是 hicache 多节点场景的关键优化。
- Prompt-only hybrid cache 与 scheduler 前向流执行，细化长上下文缓存与调度时序。

## 项目影响
短期看，多平台用户获得新模型与更低延迟，diffusion 视频/图像工作流从实验走向生产，密集修复（embedding cache、input_embeds dtype、grammar $defs、abort 泄漏）提升稳定性。中长期看，投机解码接口统一与平台能力抽象降低社区贡献门槛，为接入新算法和新硬件铺路。结合 README "Fast inference for LLMs and multimodal models" 的定位，SGLang 正从 LLM 加速框架演进为统一多模态、多硬件、大规模部署的推理平台，持续巩固其在开源推理引擎竞争中的性能与工程质量优势。

## 详细提交记录

### [7b1ad1d](https://github.com/sgl-project/sglang/commit/7b1ad1d861dc2d63a3caf6d5bab3d4993f1ea7ae)

- **作者**: SovietPower
- **时间**: 2026-12-01T23:53:12Z
- **提交信息**: [Fix] moe: Restore standard TopK routing for DeepGEMM MegaMoE (#53284)

### [618471e](https://github.com/sgl-project/sglang/commit/618471e0f415c50d0a3909f39e43e2182b9344be)

- **作者**: sglang-bot
- **时间**: 2026-12-01T22:56:08Z
- **提交信息**: [Chore] release: Bump docs install version to 1.0.0 (#54266)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [4765cf2](https://github.com/sgl-project/sglang/commit/4765cf233d233dc598cf13e815b45402c78bed32)

- **作者**: Zhang, Jiejing
- **时间**: 2026-12-01T22:44:58Z
- **提交信息**: [Doc] [AMD] GLM-5.2/5.3: Align the MI355X MXFP4 recipes with InferenceX #5306 (#54483)

Co-authored-by: Jiejing Zhang <jiejizha@smc300x-ccs-aus-a16-19.prov.aus.ccs.cpe.ice.amd.com>

### [98ef99e](https://github.com/sgl-project/sglang/commit/98ef99e6ef13e5fcc859d93b8f5499fa18df6806)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T22:29:02Z
- **提交信息**: [Feat] speculative: DFly verifies grammar and custom logit processors (#54409)

### [5662525](https://github.com/sgl-project/sglang/commit/5662525288a825353772626890963e9622cd38b9)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T22:19:18Z
- **提交信息**: [Refactor] pd: Handle decode transfer info in one KV manager hook and split out send helpers (#54523)

### [76b0586](https://github.com/sgl-project/sglang/commit/76b05861994e6d57c5e0f22dc9a584522402d160)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T22:09:42Z
- **提交信息**: [Refactor] sampling: Name the verify accepts and the sampling launch state consistently (#54404)

### [9431519](https://github.com/sgl-project/sglang/commit/94315193cfdf0f938ca502100a5a01fa6e0203d6)

- **作者**: Hongkuan Zhou
- **时间**: 2026-12-01T21:55:42Z
- **提交信息**: [Fix] observability: Report a converted decode batch as decode in forward pass metrics (#50452)

Signed-off-by: hongkuanz <hongkuanz@nvidia.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Ishan Dhanani <ishandhanani@gmail.com>
Co-authored-by: Ishan Dhanani <82981111+ishandhanani@users.noreply.github.com>

### [b0d8a03](https://github.com/sgl-project/sglang/commit/b0d8a0361b76ffb9f3c79f817d2ce50913f345f3)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T21:22:31Z
- **提交信息**: [Refactor] scheduler: Run the scheduler on the forward stream when it does not run ahead of forwards (#49854)

### [942c6bc](https://github.com/sgl-project/sglang/commit/942c6bcdb677ba0b5f679551f37a699b53c27988)

- **作者**: Xuanyi Li
- **时间**: 2026-12-01T20:32:27Z
- **提交信息**: [Feat] mem_cache: Support prompt-only hybrid cache tracking (#46683)

### [8c2f1f4](https://github.com/sgl-project/sglang/commit/8c2f1f4c2490fcde54433146715acb9ae46ddced)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T20:30:11Z
- **提交信息**: [Refactor] pd: Rename `send_kv_chunk` to `send_kv` and drop its `last_chunk` flag (#54301)

### [0a3ecf2](https://github.com/sgl-project/sglang/commit/0a3ecf2284bad462b2b12c98468365de59f84a19)

- **作者**: Ziang Li
- **时间**: 2026-12-01T19:48:29Z
- **提交信息**: [Perf] moe: Skip unused blockscale swizzle and hoist imports for flashinfer_cutedsl (#53736)

### [32134e6](https://github.com/sgl-project/sglang/commit/32134e6f56e30b1a235f58081881fa69c1a0557c)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T19:43:49Z
- **提交信息**: [Refactor] speculative: VerifyStep.adjust and commit for every verify worker, with tree and chain accepts (#52938)

### [259ec90](https://github.com/sgl-project/sglang/commit/259ec905f8f15168f92e4bd61d6fb9ed847f9130)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T19:20:17Z
- **提交信息**: [Fix] test: Stop double-freeing the inserted duplicate prefix in PD cache tests and run CPU CI with invariant checks (#54482)

### [9a72af9](https://github.com/sgl-project/sglang/commit/9a72af9b3fdf6a512726825a1f745308b5f6dbc7)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-01T18:10:33Z
- **提交信息**: [Perf] trtllm_mha: Fold ENCODER_ONLY verify window into GQA group (#53489)

### [4a1526a](https://github.com/sgl-project/sglang/commit/4a1526a4c3d40071a7db45892be59aadcb82c5df)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-01T17:55:01Z
- **提交信息**: [Doc] cookbook: Add Amazon Ergo deployment cookbook and CLI recipes (#54468)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [5a6176f](https://github.com/sgl-project/sglang/commit/5a6176f672412b4eef3f0b7d5cfef599e4293258)

- **作者**: Jimmy Shong
- **时间**: 2026-12-01T17:35:58Z
- **提交信息**: [Perf] [NVIDIA] inkling2: Fold the MTP Markov bias GEMV into the draft step kernel on SM12x (#53303)

### [e7347d6](https://github.com/sgl-project/sglang/commit/e7347d6abfd2e43961502f025729d28e79810293)

- **作者**: Andrew Belunov
- **时间**: 2026-12-01T16:39:31Z
- **提交信息**: [Fix] processor: Regenerate DeepSeek V4 parity fixtures for sgl-deepseek-recipe 0.2.2 (#54423)

### [7e1191e](https://github.com/sgl-project/sglang/commit/7e1191e22c64e66a3080171af3f7d666cd38ab2c)

- **作者**: Mick
- **时间**: 2026-12-01T15:57:27Z
- **提交信息**: [Perf] diffusion: Shorten a multi-GPU server's startup (lazy PyNccl, shared DiT copy, early peer access, held NVML) (#51966)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Mythos 5.2 <noreply@anthropic.com>

### [6d20efc](https://github.com/sgl-project/sglang/commit/6d20efc4faaaed9e578d072fe92fb7e09e1b4fd2)

- **作者**: Mick
- **时间**: 2026-12-01T15:54:10Z
- **提交信息**: [Refactor] diffusion: One partial-sum load for every two-rank TP epilogue kernel (#53506)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8139fbd](https://github.com/sgl-project/sglang/commit/8139fbd2388489bcdc028f6ffafdabe0c9211dc5)

- **作者**: Bowen Wang
- **时间**: 2026-12-01T15:36:35Z
- **提交信息**: [Fix] bcg: preserve Qwen3-VL DeepStack inputs during replay (#33726)

### [4f705e3](https://github.com/sgl-project/sglang/commit/4f705e351be792885ae82ac7689d2ef67d04aa10)

- **作者**: qiaonan02
- **时间**: 2026-12-01T15:08:31Z
- **提交信息**: [Perf] [NVIDIA] dp-attention: Route the padding rows of the TP-MoE gather to no expert (#48072)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [4f156f7](https://github.com/sgl-project/sglang/commit/4f156f74bd028f4d4945f321d0329b70af4f3637)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-01T15:08:24Z
- **提交信息**: [Fix] responses: Keep images in function_call_output (#52650)

### [16fd44e](https://github.com/sgl-project/sglang/commit/16fd44e393e2254c05b107238a9ab06bba5e85bc)

- **作者**: Yuhao Yang
- **时间**: 2026-12-01T15:04:56Z
- **提交信息**: [Feat] Step5: Add DSA indexer and sparse-attention kernels (#54038)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9399a41](https://github.com/sgl-project/sglang/commit/9399a41ee84b6b6cd99104a5f2e9d4fcfa56610b)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-01T14:57:30Z
- **提交信息**: [Perf] diffusion: Replay dense SenseNova image predictions with Breakable CUDA Graph (#53990)

Signed-off-by: BBuf <1182563586@qq.com>

### [4351d0c](https://github.com/sgl-project/sglang/commit/4351d0c441db9a96ffd23fb1c7745dcf41737dce)

- **作者**: Bowen Wang
- **时间**: 2026-12-01T14:43:17Z
- **提交信息**: [Fix] multimodal: Clear the embedding cache in Scheduler.flush_cache (#44859)

### [cb4d34b](https://github.com/sgl-project/sglang/commit/cb4d34b2929d007d6921e073d1e90414ed0b8c12)

- **作者**: Bowen Wang
- **时间**: 2026-12-01T13:51:22Z
- **提交信息**: [Perf] io_struct: Validate an input_embeds body against one union member (#48579)

### [c1c924c](https://github.com/sgl-project/sglang/commit/c1c924cc9f21d402bc58b634e208f950f2a4d6e8)

- **作者**: BaoYunkai-amd
- **时间**: 2026-12-01T13:49:55Z
- **提交信息**: [Perf] [AMD] dsa: Run mla_v_absorb on the transposed w_vc that DeepSeek-style loaders keep (#51489)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [169e23a](https://github.com/sgl-project/sglang/commit/169e23af99d459d39c55516f670778df2df38d7d)

- **作者**: YC Yen-Ching Tseng
- **时间**: 2026-12-01T13:08:29Z
- **提交信息**: [CI] [AMD] mori: Gate the PR tests on run-ci (#54167)

Co-authored-by: Bingxu Chen <Bingxu.Chen@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [4ef349c](https://github.com/sgl-project/sglang/commit/4ef349c524b4d39b4e2dc97542c782b529a2bd1c)

- **作者**: Bowen Wang
- **时间**: 2026-12-01T13:07:13Z
- **提交信息**: [Fix] model_runner: Cast input_embeds to the model dtype (#49114)

### [4d1fe24](https://github.com/sgl-project/sglang/commit/4d1fe240e90e1f592ac06354c3278e3421b1ba6a)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-01T12:49:57Z
- **提交信息**: [Refactor] runtime: Deduplicate tool schema parsing and diffusion weight replies (#54032)

### [0c9fdf5](https://github.com/sgl-project/sglang/commit/0c9fdf566d9694f955d245ecd1387fa3cba61b30)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-01T12:49:10Z
- **提交信息**: [Perf] diffusion: Overlap FLUX.2 row reductions with independent TP projections (#54028)

Signed-off-by: BBuf <1182563586@qq.com>

### [2d32f24](https://github.com/sgl-project/sglang/commit/2d32f242688d1c004005af5584238613bf9a2971)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-01T12:48:51Z
- **提交信息**: [Perf] diffusion: Encode finalized Hy-Nomas frames during offline VAE decoding (#54099)

Signed-off-by: BBuf <1182563586@qq.com>

### [8f6b86b](https://github.com/sgl-project/sglang/commit/8f6b86bcb76c9107fe9397f68499767dc3672889)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-01T12:47:59Z
- **提交信息**: [Perf] diffusion: Skip encoded image payloads in persisted URL responses (#54158)

Signed-off-by: BBuf <1182563586@qq.com>

### [64ae1e0](https://github.com/sgl-project/sglang/commit/64ae1e07e397e538576623cb2b1af5c68e775737)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-01T12:47:21Z
- **提交信息**: [Perf] diffusion: Pack Qwen-Image residual norm outputs for SM120 NVFP4 (#54116)

Signed-off-by: BBuf <1182563586@qq.com>
Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4242aeb](https://github.com/sgl-project/sglang/commit/4242aeb87ac0f1a5e9174f148995e18281016e41)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-01T12:27:39Z
- **提交信息**: [Fix] tool_call: Resolve dangling $defs refs in tool-call grammar schemas (#46810)

### [edd225c](https://github.com/sgl-project/sglang/commit/edd225c79bc65c48ff3be2e403522c429490b8ee)

- **作者**: zhulinsen
- **时间**: 2026-12-01T12:18:10Z
- **提交信息**: [Fix] function_call: Parse null and exponent numbers in Gemma4 tool calls (#48034)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [e0e9a7f](https://github.com/sgl-project/sglang/commit/e0e9a7f39dc507bad3c11b731085889ae4c14cd2)

- **作者**: Shuwen Wang
- **时间**: 2026-12-01T12:00:24Z
- **提交信息**: [CI] test: Send the skip-tokenizer-init VLM image inline so proxied runners pass (#54396)

### [6f07884](https://github.com/sgl-project/sglang/commit/6f07884379679ae046b836459ed2380347af05d2)

- **作者**: Kevin Mi
- **时间**: 2026-12-01T11:51:03Z
- **提交信息**: [Fix] [AMD] test: Bound the GLM-5.2 DCP4 evicted HiCache GSM8K budget (#54345)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [49035fe](https://github.com/sgl-project/sglang/commit/49035fe254d3b32c232a0875f751ecca3d45f725)

- **作者**: pachi33
- **时间**: 2026-12-01T11:28:04Z
- **提交信息**: [Refactor] [NPU] operators: Route 33 TorchNPU operators through sgl-kernel-npu (#53527)

Co-authored-by: yaobao <yaobao@yaobaodeMacBook-Pro.local>

### [2cbc6d0](https://github.com/sgl-project/sglang/commit/2cbc6d00535a7fa725ccdb672473de23f09c2079)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-01T11:15:40Z
- **提交信息**: [Refactor] deepseek: Use native recipe protocol conversion (#54050)

### [3bff3ac](https://github.com/sgl-project/sglang/commit/3bff3ac1ad66dce48d4ed75fd9c23299d257de17)

- **作者**: Lee Nau
- **时间**: 2026-12-01T10:57:46Z
- **提交信息**: [Feat] flashinfer-autotune: Persist multi-rank tactics in per-rank managed v2 stores (#53116)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [c5aa814](https://github.com/sgl-project/sglang/commit/c5aa8140ba5f5190e522ea763c999d88a9e3d136)

- **作者**: Lee Nau
- **时间**: 2026-12-01T10:54:30Z
- **提交信息**: [CI] health-check: Skip the fail-fast check when the API quota is exhausted (#54165)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e697c27](https://github.com/sgl-project/sglang/commit/e697c279750e3db754dfe81369612aed15ae2ace)

- **作者**: Lee Nau
- **时间**: 2026-12-01T10:52:58Z
- **提交信息**: [Fix] tests: Probe the kv_events publisher port with a plain socket (#54170)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1f6b0c9](https://github.com/sgl-project/sglang/commit/1f6b0c955cb994e0de1702b8fd1865ed70ad71cc)

- **作者**: shun8686
- **时间**: 2026-12-01T10:32:53Z
- **提交信息**: [CI] [NPU] ascend: Fix multi-node e2e case-name outputs and separate router pods (#54393)

### [be59d56](https://github.com/sgl-project/sglang/commit/be59d5659e8fbdea5bca75b4235db90dd409cf30)

- **作者**: Kevin Mi
- **时间**: 2026-12-01T09:59:20Z
- **提交信息**: [Feat] [AMD] inkling2: Support deterministic inference on MI35x (#54044)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [5d521f0](https://github.com/sgl-project/sglang/commit/5d521f0d2a2be2b89e813776b07d1a826e1f5014)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T08:55:23Z
- **提交信息**: [Refactor] speculative: one VerifyStep.run call for the DFlash verify (#52937)

### [c9784ff](https://github.com/sgl-project/sglang/commit/c9784ff0aa628cc59e2e91256f164fc58c2bd317)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T07:19:02Z
- **提交信息**: [Refactor] speculative: one VerifyStep.run call for the tree verifies (EAGLE, NGRAM) (#52933)

### [cdd7330](https://github.com/sgl-project/sglang/commit/cdd7330b41f97f44bcf66010ba53f62f2b400e02)

- **作者**: Mick
- **时间**: 2026-12-01T06:58:56Z
- **提交信息**: [Fix] security/multimodal: Account for encoded media across request inputs (#52984)

Signed-off-by: Kylinny <junyi.yao.real@outlook.com>
Co-authored-by: Kylinny <junyi.yao.real@outlook.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4c45ab5](https://github.com/sgl-project/sglang/commit/4c45ab551dc01ba486c61e078818f3e842bc752f)

- **作者**: vstone-w
- **时间**: 2026-12-01T06:33:05Z
- **提交信息**: [Fix] dsv4: Activation uses fused operators & adapt pp enable using mooncake (#53681)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [778434a](https://github.com/sgl-project/sglang/commit/778434af9e3aed9216573cc9b03802cd1f0ca3d9)

- **作者**: YC Yen-Ching Tseng
- **时间**: 2026-12-01T06:32:25Z
- **提交信息**: [Chore] [AMD] docker: Build Triton 3.9 and uTLX for gfx1250-rocm1010 (#54151)

### [e45b059](https://github.com/sgl-project/sglang/commit/e45b059ac8b865beaf42667d16ae523c99c585d3)

- **作者**: Jzz1943
- **时间**: 2026-12-01T06:23:09Z
- **提交信息**: [Feat] dflash: Enable FA3 draft KV rings and NIXL PD transfer (#48842)

Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [6a2e932](https://github.com/sgl-project/sglang/commit/6a2e93227dc83c71f0811239892a329fe513ad0e)

- **作者**: Shangming Cai
- **时间**: 2026-12-01T06:21:29Z
- **提交信息**: [Fix] EPD: view the RDMA landing buffer with the encoder's dtype (#54302)

### [6fa2c6d](https://github.com/sgl-project/sglang/commit/6fa2c6dc947a4936796cc3d357254b4d93f93c86)

- **作者**: dorado269
- **时间**: 2026-12-01T06:12:07Z
- **提交信息**: [Fix] [AMD] dsa: Skip the indexer on eager idle ranks (#46822)

Signed-off-by: yihou <yihou@amd.com>
Co-authored-by: Xinyi Song <xinyisong0111@gmail.com>

### [f76a32d](https://github.com/sgl-project/sglang/commit/f76a32deec505cb39ff949816fbddd880b97832f)

- **作者**: Ke Bao
- **时间**: 2026-12-01T05:33:33Z
- **提交信息**: [Test] hicache: Bound the two-pass GSM8K output budget for small KV pools (#54318)

### [b70e04a](https://github.com/sgl-project/sglang/commit/b70e04aba3a7af56ecc207fd2c3249c8fc24ae81)

- **作者**: yuchengliu1
- **时间**: 2026-12-01T05:28:20Z
- **提交信息**: [Fix] benchmark/prefill_only: Fix rerank tokenizer import (#52633)

### [ffa563c](https://github.com/sgl-project/sglang/commit/ffa563c44de86b09e4daefa1d9406de125eb08ee)

- **作者**: Ruilin Gao
- **时间**: 2026-12-01T05:23:42Z
- **提交信息**: [Fix] diffusion: Load ComfyUI FLUX.2 LoRAs saved with a diffusion_model. prefix (#51452)

### [c2e95ce](https://github.com/sgl-project/sglang/commit/c2e95cec0db0f9ee067357f30341c2df62f745ca)

- **作者**: Aarne Talman
- **时间**: 2026-12-01T05:10:06Z
- **提交信息**: [Fix] [AMD] deterministic: Run block-FP8 linears through Triton on ROCm (#47412)

### [4e0fd05](https://github.com/sgl-project/sglang/commit/4e0fd05240a6c9f18e464425c53d4db8e80776d4)

- **作者**: chenxb002
- **时间**: 2026-12-01T04:37:09Z
- **提交信息**: [Feat] distributed: add torch fallback for variable-size collectives (#50250)

### [69451d9](https://github.com/sgl-project/sglang/commit/69451d95cc7f4b61e2e9e8d89376669451fe9110)

- **作者**: chenxb002
- **时间**: 2026-12-01T04:36:51Z
- **提交信息**: [Fix] mem_cache: Restore request padding after KV resume (#50731)

### [a863ea5](https://github.com/sgl-project/sglang/commit/a863ea5e206949642ea42a61e12d79a963d40dbb)

- **作者**: Shangming Cai
- **时间**: 2026-12-01T04:35:57Z
- **提交信息**: [Fix] [MUSA] fa3: Match the parent forward signatures and read disable_chunked_prefix_cache via get_schedule (#54315)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [c20a239](https://github.com/sgl-project/sglang/commit/c20a2390843ae2632a47a350fb33311de7229e9a)

- **作者**: jacky.cheng
- **时间**: 2026-12-01T04:23:58Z
- **提交信息**: [Feat] [AMD] diffusion: Use aiter's TDM GEMM for BF16/FP16 linears on gfx1250 (#51155)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d18523e](https://github.com/sgl-project/sglang/commit/d18523e51baca511851d0057f00b6d8e352427f3)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T04:23:37Z
- **提交信息**: [Fix] speculative: Read the all-greedy fact from SamplingFacts in the DFly verify (#54316)

### [8173848](https://github.com/sgl-project/sglang/commit/8173848ed45893a1a65d6aab5e2ff6bbfb2fbc4c)

- **作者**: jacky.cheng
- **时间**: 2026-12-01T04:05:29Z
- **提交信息**: [Fix] [AMD] diffusion: Enable MiniMax-H3 on MI355X by skipping the AITER tail-split attention path for non-power-of-two head dims (#53520)

### [26a0aba](https://github.com/sgl-project/sglang/commit/26a0aba2daacf29d195a0ab552bca037e68ce770)

- **作者**: Devashish Lal
- **时间**: 2026-12-01T03:49:28Z
- **提交信息**: [Refactor] plugins: add flashinfer support as platform capability (#51402)

Signed-off-by: dlal-sgl <devashish.lal@radixark.ai>

### [980770a](https://github.com/sgl-project/sglang/commit/980770a30621c58b6a46b473d180f4941e52faad)

- **作者**: Zhang, Jiejing
- **时间**: 2026-12-01T03:48:37Z
- **提交信息**: [Doc] [AMD] GLM-5.3: Align the MI355X FP8 C1-C10 recipes with InferenceX #5168 (#54225)

Co-authored-by: Jiejing Zhang <jiejizha@smc300x-ccs-aus-a16-19.prov.aus.ccs.cpe.ice.amd.com>

### [c006cc6](https://github.com/sgl-project/sglang/commit/c006cc6a87aabf70d5bde4b48a6aa531e624ec08)

- **作者**: Richard Wang
- **时间**: 2026-12-01T03:42:02Z
- **提交信息**: [Doc] cookbook: Add Motubrain 2.0 command picker and tighten prose (#54297)

### [40cd89d](https://github.com/sgl-project/sglang/commit/40cd89d09542fcc59d0c0fff2cf742516366ab4e)

- **作者**: pllimax
- **时间**: 2026-12-01T03:41:46Z
- **提交信息**: [Fix] [NPU] test: Pass sampling_info to DSpark _run_forward contract test (#54274)

Co-authored-by: pllimax <pllimax@users.noreply.github.com>

### [4656274](https://github.com/sgl-project/sglang/commit/465627417f3f280fe6baefd7f41f7a05cf8eae8d)

- **作者**: Shangming Cai
- **时间**: 2026-12-01T03:19:53Z
- **提交信息**: [Fix] encoder: Reject mm_items with no leaves before dispatch (#54265)

### [59bc863](https://github.com/sgl-project/sglang/commit/59bc86366f2dc5c6728e6c395f5a9c01d6de4a29)

- **作者**: Jzz1943
- **时间**: 2026-12-01T03:01:20Z
- **提交信息**: [Feat] diffusion/qwen-image: Support LightX2V scaled FP8 checkpoints (#53469)

### [724e23c](https://github.com/sgl-project/sglang/commit/724e23c951cf0f2280c8e0df48baee8f8c9c0212)

- **作者**: ori
- **时间**: 2026-12-01T02:55:37Z
- **提交信息**: [Feat] [MUSA] fa3: Add the full backend implementation (#46834)

Co-authored-by: zhiguo.qin <zhiguo.qin@mthreads.com>
Co-authored-by: R0CKSTAR <yeahdongcn@gmail.com>

### [a37297f](https://github.com/sgl-project/sglang/commit/a37297f8e0f05007a3e78ad0ebbfe10b40e7c3a6)

- **作者**: Shangming Cai
- **时间**: 2026-12-01T02:54:55Z
- **提交信息**: [Fix] disaggregation: Clear the deferred-abort tracker when the prealloc queue drops a failed request (#54264)

### [50ac4a8](https://github.com/sgl-project/sglang/commit/50ac4a8f3c4208e31404c6e3279a26ff07133df6)

- **作者**: chenxb002
- **时间**: 2026-12-01T02:32:39Z
- **提交信息**: [Feat] [MLU] platforms: Add tensor IPC support for weight updates (#48653)

### [8977d83](https://github.com/sgl-project/sglang/commit/8977d8332704c052ff24106345cfca060b032a54)

- **作者**: JH
- **时间**: 2026-12-01T02:32:32Z
- **提交信息**: [Fix] attention: Keep shared-KV verify split partials in FP32 (#44466)

### [372e519](https://github.com/sgl-project/sglang/commit/372e51963ab016e4b00ac2efb4b1b8417727422e)

- **作者**: Shuwen Wang
- **时间**: 2026-12-01T02:24:09Z
- **提交信息**: [Fix] simulator: Count host time once across offline idle gaps (#54193)

### [11f1195](https://github.com/sgl-project/sglang/commit/11f1195f5eb1cbaf8e9d2d861d53498d33257c18)

- **作者**: Артем Савкин
- **时间**: 2026-12-01T02:12:24Z
- **提交信息**: [Fix] [NPU] diffusion: Refresh Wan GT for BF16 UMT5 (#53723)

### [46d3704](https://github.com/sgl-project/sglang/commit/46d37041c47c8a67fa65c79252bfb67bd6aa4065)

- **作者**: Ziqi Fan
- **时间**: 2026-12-01T02:00:00Z
- **提交信息**: [Feat] hicache: Add KVCR storage backend with peer reuse (#51381)

Signed-off-by: Ziqi Fan <ziqif@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Ishan Dhanani <ishandhanani@gmail.com>

### [bf4a6db](https://github.com/sgl-project/sglang/commit/bf4a6dbce03a859c1b2a3aeb05df8626df415af5)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T01:53:13Z
- **提交信息**: [Refactor] speculative: providers supply only local_keys; delete the post-verify runner round trip (#52853)

### [fecac2b](https://github.com/sgl-project/sglang/commit/fecac2b5f2f01909d6c4d2c5d92f3a8cb1a79012)

- **作者**: YanbingJiang
- **时间**: 2026-12-01T01:50:16Z
- **提交信息**: [Fix] [CPU] auto_round: Read packed_modules_mapping in AutoRoundConfig.from_config so fused layers follow checkpoint precision (#47189)

Co-authored-by: ashwini rathi <ashwini.rathi@intel.com>

### [5de887c](https://github.com/sgl-project/sglang/commit/5de887c44705002752f3c6f99272ca1e8c307674)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-01T01:31:10Z
- **提交信息**: [Refactor] speculative: one ChainAccept type for the DFlash and DSpark chain accepts (#52840)

### [e168174](https://github.com/sgl-project/sglang/commit/e1681749596002996fe6dd79fbfd6a1fee6c2ebc)

- **作者**: sglang-bot
- **时间**: 2026-12-01T01:09:44Z
- **提交信息**: [Doc] blogs: Sync LMSYS SGLang blog cards (#54267)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [38fe63b](https://github.com/sgl-project/sglang/commit/38fe63b1880da2f0325eba8bd69126d96fdf9c9e)

- **作者**: Mick
- **时间**: 2026-12-01T00:34:49Z
- **提交信息**: [Fix] diffusion/logging: Include opted-in reproduction fields in sampling summaries (#53924)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [37030ae](https://github.com/sgl-project/sglang/commit/37030ae9d0265ec181d6bd5fc42d6d63cf8f0fb4)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-01T00:33:28Z
- **提交信息**: [Perf] diffusion: Pack Hy-Nomas video QKV for two-rank Ulysses inference (#53976)

Signed-off-by: BBuf <1182563586@qq.com>

### [ca93bd9](https://github.com/sgl-project/sglang/commit/ca93bd9c43f34950b1e9acba12e84a4eb14acd17)

- **作者**: Khoa Pham
- **时间**: 2026-12-01T00:22:07Z
- **提交信息**: [Feat] disaggregation: Support `prefill_complete` with decode DCP (#53880)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1314
- **最后更新**: 2026-12-02T02:06:16Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 2
- **主要提交者**: DefTruth, Butterfingrz

## AI分析总结

# cache-dit 昨日提交分析

## 1. 主要更新类型

- **功能新增**：量化流水线转换与重载工作流、统一的 generate/serve/convert 配置体系（含类型化配置族、YAML 启动支持）
- **重构**：CLI 模型适配器按家族拆分、避免 Ray 对象存储中的流水线拷贝
- **性能优化**：TorchAO NVFP4 块在 GPU 端打包，减少量化开销
- **文档更新**：大量 H3 基准图表（FP8/NVFP4/FP6 通信对比）、CLI 参考文档刷新、CUDA 13.0 工作区说明
- **杂项修复**：README 标点修正、LaTeX 辅助文件忽略规则

## 2. 关键变更点与项目方向的关系

项目定位是 **PyTorch 原生的 DiT 推理引擎**，核心卖点为缓存、并行、量化与 CPU offload。本次提交群高度对齐这一方向：

- **量化流水线**（提交1、5）：将量化转换/重载纳入正式工作流，支撑"Quantization"这一核心能力从实验走向产品化
- **统一 CLI 配置**（提交5）：generate/serve/convert 共享类型化配置族，降低用户上手门槛，同时为量化、并行等场景提供一致入口
- **Ray 流水线去拷贝**（提交3）：服务模式下重建 worker 流水线绕过对象存储，直接服务"Parallelism"能力的效率提升
- **NVFP4 GPU 端打包**（提交5尾部）：量化块打包移到 GPU，减少主机-设备同步，属于量化路径的性能打磨
- **H3 基准体系完善**（提交5）：围绕 8 卡 FP8/NVFP4 + FP6 通信的多维度图表，量化展示并行+量化的联合收益

## 3. 对项目的影响和潜在意义

- **产品化程度提升**：convert 成为一级入口、配置族类型化，标志着从研究工具向可分发推理引擎演进
- **基准可信度增强**：统一 H3 提示词、明确 FP6 通信隔离实验、多卡数据齐全，有利于建立社区对性能声明的信任
- **部署路径打通**：量化流水线可转换+重载，意味着用户可先量化保存、再按需加载，节省重复转换成本

## 4. 值得关注的技术点

- **Ray 对象存储规避**：大模型流水线在 Ray 中经对象存储会产生序列化拷贝，改为直接重建是常见的大规模服务优化手法
- **FP6 通信开销的隔离测量**：在 NVFP4 下对比有/无 FP6 通信，精确量化低精度通信的收益，方法论严谨
- **NVFP4 区域块 GPU 打包**：将 `torchao.quantize_` 指定设备，避免量化元数据在 CPU 构建再搬运
- **语义化 DiT worker 命名**：便于在多模型服务场景下观测与调试

## 5. 对项目发展的影响

结合 README，cache-dit 旨在成为 DiT 推理的全栈方案。昨日提交集中于**把量化与并行能力"工程化"**：配置统一、转换工作流成型、基准数据完善、Ray 服务路径优化。这三条线（量化产品化、并行服务提速、文档基准可信化）共同推动项目从"功能可用"走向"生产可用"，为后续社区采纳和 PyPI 下载增长奠定基础。同时，CUDA 13.0 BF16 O scale 工作区文档体现了对前沿硬件兼容性的主动维护，有助于保持在新 GPU 平台上的可用性。

## 详细提交记录

### [7833c17](https://github.com/vipshop/cache-dit/commit/7833c170fd943cc1f87f97991e1f19ddabe253af)

- **作者**: DefTruth
- **时间**: 2026-12-01T16:05:33Z
- **提交信息**: feat: add quantized pipeline conversion and reload workflow

### [2378163](https://github.com/vipshop/cache-dit/commit/237816324393c158482af5422ceae093f386824c)

- **作者**: DefTruth
- **时间**: 2026-12-01T12:17:35Z
- **提交信息**: chore: fix typo in README.md (#1453)

* Update README.md

* Fix punctuation in FLUX command example

Updated command example in README to include a period at the end.

### [33bc7f6](https://github.com/vipshop/cache-dit/commit/33bc7f60f40a41d8c68121550c71c9942d208f52)

- **作者**: DefTruth
- **时间**: 2026-12-01T12:09:31Z
- **提交信息**: refactor(cli): split model adapters and avoid Ray object-store pipeline copies (#1452)

* refactor(cli): split model adapters into family modules

* fix(serve): rebuild Ray worker pipelines without object store

* docs: update H3 8-GPU speedup figure to FP8

* docs: align H3 8-GPU latency label

### [aec771b](https://github.com/vipshop/cache-dit/commit/aec771bc9352ed916a7a7c46bf1db5e8fe76a9d2)

- **作者**: DefTruth
- **时间**: 2026-12-01T07:11:47Z
- **提交信息**: chore: ignore LaTeX aux files (#1450)

The H3 performance figures leave parallel_speedup_*_h3.aux next to the tracked .tex sources; ignore them like the existing pdf/log artifacts.

### [bdb5e49](https://github.com/vipshop/cache-dit/commit/bdb5e493db4567c095e337eb8eb9b80a79cf5ec3)

- **作者**: DefTruth
- **时间**: 2026-12-01T07:01:50Z
- **提交信息**: refactor(cli): unify generate/serve configuration and document defaults (#1449)

* feat(cli): unify generate, serve, and convert configuration

Add typed config families, launch YAML support, a module-level convert entry point, and semantic DiT worker names. Migrate CLI tests and align SVDQ geometry assertions with the padding runtime.

* docs: refresh CLI reference and H3 NVFP4 benchmark assets

Document every config family with defaults and examples, add the cache_dit.convert entry point, and refresh the H3 stacked bars with FP8/NVFP4 FP6-vs-no-FP6 measurements.

* docs: use FP6 latency as the primary H3 figure value

Label the dark FP6 segment with 99.56s/89.30s and keep no-FP6 totals as the light tail annotation.

* docs: compare NVFP4 with and without FP6 communication

Replace the FP8 row with the NVFP4 no-FP6 case so both H3 bars isolate the FP6 communication effect.

* docs: clarify H3 chart labels

Spell out AdaLN offload (BF16), no-FP6 comm, and FP6 comm with a smaller subtitle size.

* docs: reposition the H3 NVFP4 label

Drop NVFP4 from the footer, place it beside the bars, and tighten the panel separator so AdaLN labels stay clear of the dash.

* docs: add NVFP4 group label to the combined H3 chart

Place the label in the free area above the arrow and simplify the comparison footer to vs. 1 GPU.

* docs: benchmark H3 FP8 on four and eight GPUs

Switch the H3 serving recipe to eight-GPU FP8 with FP6 communication and rebuild the five-panel video comparison.

* docs: stabilize the H3 benchmark prompt and finish figures

Use one cinematic H3 prompt across README/EXAMPLES, color the precision tokens, and remove FP8 from the figure footer.

* docs: link the serving guide from examples

* docs: add the eight-GPU NVFP4 H3 comparison

Show 8x NVFP4+FP6 at 38.92s in the H3 plots and append its output as the sixth GIF panel.

* perf(quant): pack TorchAO NVFP4 blocks on the GPU

Pass the accelerator device to torchao.quantize_ for nvfp4 regional blocks, cutting the one-time CPU weight pack from minutes to seconds.

TorchAO NVFP4 quality remains below native NVFP4, so it is not used in the H3 documentation assets.

* docs: drop the NVFP4 panel from the H3 GIF

* docs: center the H3 GIF labels

Use the full one-GPU baseline label and center every title within its panel.

### [ecf49fc](https://github.com/vipshop/cache-dit/commit/ecf49fcf4ba3f652e0258506a24a309dde1bc70f)

- **作者**: Butterfingrz
- **时间**: 2026-12-01T01:17:48Z
- **提交信息**: docs(ulysses): document CUDA 13.0 BF16 O scale workaround (#1447)

Signed-off-by: Butterfingrz <13524387014@163.com>

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98004
- **最后更新**: 2026-12-02T07:01:59Z

## 提交统计

- **昨日提交总数**: 63
- **提交者数量**: 51
- **主要提交者**: Matthias Gehre, 楼佳悦Joy, Louie Tsai

## AI分析总结

# vLLM 昨日提交分析（共 63 条）

## 1. 主要更新类型

昨日提交以**性能优化**和**Bug 修复**为主，辅以功能新增与基建维护：Bug 修复约占 35%，涉及 KV Offload、LoRA、量化、MoE、Rust Frontend 及 CPU/XPU/ROCm 多后端；性能优化约占 25%，集中在 MoE、Attention 与量化内核（MXFP8、FP8、INT4）；功能新增约占 20%，涵盖 Rust 前端、KV Offload、FireRedASR2 音频填充策略与 Recipe 部署配方；重构、CI 与文档约占 20%，包括 AGENTS.md 体系化改造、MyPy hook 迁移、PR 模板重做及 docstring 警告修复。

## 2. 关键变更点及与项目方向的关系

各项变更高度契合 "Easy, fast, and cheap LLM serving for everyone" 的定位：

- **KV Offload 持续深化**：GQA 头去重、LHBNC 布局支持、滑动窗口测试、CPU KV 租约，直接服务于降低显存成本。
- **Rust 前端快速迭代**：/health_generate、per-request stream_interval、LoRA adapter 支持、gRPC 权重版本 span、工具参数解析，正加速追平 Python API 能力。
- **多硬件生态扩展**：ROCm 侧 AITER 内核、Kimi-K3 MoE 融合、gfx942 INT4 重量化、Ulysses 并行投入显著；XPU 侧 Triton 自动选择与 DCP 测试；CPU 侧 zentorch、DeepSeekV3 路由；另有 POWER 平台修复。
- **LoRA 与 MoE 是质量重点**：MoE LoRA 批不变性修复、CLIP CLS 行映射、模块别名重连、独立专家 slot rank，暴露并修复了大量边界问题。
- **模型与多模态支持**：FireRedASR2 音频特征由固定 30 秒填充改为按批内最长音频动态填充，减少长尾输入的无效计算；Qwen3.5 视频剪枝状态初始化修复保证新模型开箱即用。
- **分布式健壮性**：Mooncake EC 连接上限与断连 peer 驱逐修复，指向分布式 KV 缓存的生产级稳定性。

## 3. 对项目的影响和潜在意义

- **成本与延迟**：KV Offload、Fast Start（DP 共享 PLE 表预加载）、动态 padding 与量化融合共同推进启动速度和显存效率，对大规模部署成本有直接影响。
- **硬件普惠**：ROCm 的大量投入显示 AMD 正成为与 NVIDIA 并列的一等公民，降低对单一硬件的依赖。
- **长期架构**：Rust 前端成熟为未来替代 Python 服务面打基础；MoE oracle 系列（专家类权重转换）是 FP8 量化路径的架构性重构。
- **质量闭环**：本批覆盖"新模型接入 → 性能调优 → 文档 polish"的完整流程，说明项目在高速迭代中保持工程纪律，整体方向由功能扩张转向生产可靠性打磨。

## 4. 值得关注的技术点

- **AI 协作比例极高**：63 条中过半有 Claude、Codex、Cursor、vllm-agent 等 AI co-author，vLLM 社区已深度采用 AI 辅助开发流程。
- **批不变性（batch invariance）** 成为跨平台主题（XPU Triton 自动选择、MoE LoRA 修复），是推理一致性的核心要求。
- **内核级正确性**：Inkling 2 / SM100 decode attention 的 mbarrier phase 修复涉及 Blackwell 内核，属高风险高价值改动。
- **动态 padding 权衡**：连续批处理与变长音频场景下需平衡 padding 开销与 kernel 效率，值得观察是否扩展到更多多模态模型。
- **隐式状态初始化**仍是新模型接入易错点，可能推动更系统的接入检查清单；padding 变更对数值一致性的影响需下游回归验证。
- **工程基建**：MyPy 迁移至 mirrors-mypy hook、AGENTS.md 体系化，是面向 AI agent 时代的工程升级。

## 5. 对项目发展的整体影响

本批提交清晰呈现三条主线：其一，通过 KV Offload、Fast Start、动态填充与量化融合持续压低成本与延迟，兑现 "fast and cheap"；其二，通过 Rust 前端和 AGENTS/PR 模板等基建提升迭代效率，服务 "easy" 的上手体验；其三，通过 ROCm/XPU/CPU/POWER 的投入兑现跨硬件普惠承诺。短期看，正确性修复投入显著，说明项目正从功能扩张转向生产可靠性打磨；长期看，Rust 前端成熟与 MoE/量化架构重构将决定 vLLM 能否在高吞吐服务市场保持领先。总体而言，项目已进入广度扩张与深度打磨并重的成熟期，多模态推理效率与新模型及时跟进是保持竞争力的关键抓手，本批提交质量稳健、方向连贯，体现了成熟开源项目的迭代节奏。

## 详细提交记录

### [760b179](https://github.com/vllm-project/vllm/commit/760b17929490a339d05de5bbe52311d22c419875)

- **作者**: Louie Tsai
- **时间**: 2026-12-01T23:06:39Z
- **提交信息**: [Recipe][XPU] Exclude unsupported AMD GPT-OSS-120B variant from Intel Arc GPUs (#70982)

Signed-off-by: louie-tsai <louie.tsai@intel.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [683e390](https://github.com/vllm-project/vllm/commit/683e390ccc35d53b5b6f96f8ed7fd6bb394e4fe4)

- **作者**: 小粑
- **时间**: 2026-12-01T20:23:49Z
- **提交信息**: [Bugfix][KV Offload] Deduplicate replicated GQA heads in canonical storage (#62160)

Signed-off-by: xiaoba17 <87469867+xiaoba17@users.noreply.github.com>
Co-authored-by: Codex <noreply@openai.com>

### [d98eaea](https://github.com/vllm-project/vllm/commit/d98eaeac8a03e3e65c104a96ac6f4c74bfddc8bc)

- **作者**: Yifan Qiao
- **时间**: 2026-12-01T19:40:19Z
- **提交信息**: [Recipe] Ergo: use the official vllm/vllm-openai:amazon-fmr-ergo image (#71118)

Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6b013f5](https://github.com/vllm-project/vllm/commit/6b013f57739fd3d7d3d009921b5391b27825cc49)

- **作者**: Almog Tavor
- **时间**: 2026-12-01T18:27:20Z
- **提交信息**: [KV Offload] Support the LHBNC KV cache layout in OffloadingConnector (#69883)

Signed-off-by: almogtavor <almogtavor@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [94aad77](https://github.com/vllm-project/vllm/commit/94aad7755bf2720eb24671a34c6d714a4dd4733f)

- **作者**: sssqqeer
- **时间**: 2026-12-01T18:26:16Z
- **提交信息**: [KV Offload] Add best-effort CPU KV hint retention leases (#70151)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ce4d375](https://github.com/vllm-project/vllm/commit/ce4d37577d4deb4189116070acb3921d0947298a)

- **作者**: Amit Etelis
- **时间**: 2026-12-01T18:23:50Z
- **提交信息**: [Test][KV Offload] Cover sliding-window canonical TP round trips (#62861)

Signed-off-by: Amit <amitpro456@gmail.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Amit Etelis <78765897+Amittt2003@users.noreply.github.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [afc14fb](https://github.com/vllm-project/vllm/commit/afc14fbc98534e6d2580fb9b14345ff103c893de)

- **作者**: Nick Hill
- **时间**: 2026-12-01T18:13:32Z
- **提交信息**: [Docs] Rework PR template (#70884)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [42e38d2](https://github.com/vllm-project/vllm/commit/42e38d2eea6cddab3f36ac764851fb3cebaa4125)

- **作者**: David Cheung
- **时间**: 2026-12-01T18:06:16Z
- **提交信息**: [Recipe] Add Ergo (#71113)

Signed-off-by: David Cheung <d7cheung@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e232e99](https://github.com/vllm-project/vllm/commit/e232e99f9c360e34d6384b82a6d4c1f10464bc46)

- **作者**: Nick Hill
- **时间**: 2026-12-01T17:31:43Z
- **提交信息**: [Doc] Import each AGENTS.md from a CLAUDE.md stub (#70869)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d6a39d1](https://github.com/vllm-project/vllm/commit/d6a39d197c6a127dff50cd04087513e99c27d136)

- **作者**: afriedri-amd
- **时间**: 2026-12-01T17:26:52Z
- **提交信息**: [ROCm][Kernel] Add AITER Triton MXFP8 linear kernel for CDNA4 (#64089)

Signed-off-by: Andy Friedrich <afriedri@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [6a4ef68](https://github.com/vllm-project/vllm/commit/6a4ef681ee6b6c59395bafe4fe4fedcfbac8bee6)

- **作者**: Nicholas Susanto
- **时间**: 2026-12-01T17:16:54Z
- **提交信息**: [ROCm][Perf][Kimi-K3] Merge the MoE router, latent, and shared gate_up bf16 GEMMs (#66736)

Signed-off-by: Nicholas Susanto <nicholas.susanto@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [02e6ff8](https://github.com/vllm-project/vllm/commit/02e6ff8bfcc50cb6cb98497a195897eb183b7e78)

- **作者**: Rakul-Chauhan
- **时间**: 2026-12-01T16:17:21Z
- **提交信息**: [CPU][Zen] Pass f32 weight scales to zentorch dynamic qlinear (#68918)

Signed-off-by: Rakul Chauhan <rakul.chauhan@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>

### [7aef521](https://github.com/vllm-project/vllm/commit/7aef521c6588ed5ce7684f294ec1ab4f35592632)

- **作者**: Nick Hill
- **时间**: 2026-12-01T16:11:40Z
- **提交信息**: [Docs] Rework `AGENTS.md` (#70868)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [56d1575](https://github.com/vllm-project/vllm/commit/56d15750634df2cc163c1b1171584bec37393b60)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-01T15:38:55Z
- **提交信息**: [ROCm][Bugfix] Stop post-warmup Triton recompiles and bound kpool tail indices in the GLM sparse indexer (#70549)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: zzw09773 <88147279+zzw09773@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [919b820](https://github.com/vllm-project/vllm/commit/919b820ee3ac2e323b742298b02d50b6e1bef34c)

- **作者**: yifanFengg
- **时间**: 2026-12-01T15:36:25Z
- **提交信息**: [Perf][MoE] Tune batch-invariant Qwen3-30B FP8 on Blackwell (#69184)

Signed-off-by: Yifan Feng <evanfengff@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [d511f16](https://github.com/vllm-project/vllm/commit/d511f16fe821e99dc07f4fbf934dcc157f6d7f77)

- **作者**: wuyaole
- **时间**: 2026-12-01T15:33:35Z
- **提交信息**: [Bugfix][LoRA] Account for CLIP CLS rows in LLaVA tower mappings (#61799)

Signed-off-by: wuyaole <112309453+LeslieWylie@users.noreply.github.com>
Co-authored-by: wuyaole <112309453+LeslieWylie@users.noreply.github.com>

### [16316f6](https://github.com/vllm-project/vllm/commit/16316f6846bb0435aa5d0cbae702aaa3aacfa774)

- **作者**: Matthias Gehre
- **时间**: 2026-12-01T15:11:13Z
- **提交信息**: [ROCm] W4A16: add group size and sym/asym to profiler scope labels (#55742)

Signed-off-by: Matthias Gehre <matthias.gehre@amd.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>

### [ce2dbdb](https://github.com/vllm-project/vllm/commit/ce2dbdb09c4625d2702356794770d51c15e270dc)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-01T14:59:02Z
- **提交信息**: [CI][KV Events] Hold test ports until the publishers bind them (#70363)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [4c936b1](https://github.com/vllm-project/vllm/commit/4c936b1141b825a70c2cec31b9f775f9bbe321bf)

- **作者**: Tony Lin
- **时间**: 2026-12-01T14:57:51Z
- **提交信息**: [Bugfix][LoRA] Fix MoE LoRA batch invariance (#70791)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [c98998b](https://github.com/vllm-project/vllm/commit/c98998bb4eaf8f9f6f5f056b9c5a2effe5a3eef2)

- **作者**: Bohan Hou
- **时间**: 2026-12-01T12:21:10Z
- **提交信息**: [Bugfix][Model] Inkling 2: observe every mbarrier phase in SM100 decode attention (#70200)

Signed-off-by: spectrometerHBH <spectrometerh@gmail.com>
Signed-off-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [08c86d2](https://github.com/vllm-project/vllm/commit/08c86d27333cce0d8ac73c587e562394bf1ae0be)

- **作者**: Harry Mellor
- **时间**: 2026-12-01T10:14:07Z
- **提交信息**: [MyPy] Replace `tools/pre_commit/mypy.py` with the `mirrors-mypy` hook (#70922)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1abf1a8](https://github.com/vllm-project/vllm/commit/1abf1a896682b64bed20b8e3fe1f12eb3c056de8)

- **作者**: Chinmay Shrivastava
- **时间**: 2026-12-01T09:57:09Z
- **提交信息**: [Bugfix][Compile] Keep instances built before support_torch_compile decoration callable (#67686)

Signed-off-by: JonSnow1807 <JonSnow1807@users.noreply.github.com>
Co-authored-by: JonSnow1807 <JonSnow1807@users.noreply.github.com>

### [58386b2](https://github.com/vllm-project/vllm/commit/58386b2e1083cd803c2504b0606aa02760dabf0d)

- **作者**: cyxu0401
- **时间**: 2026-12-01T09:54:22Z
- **提交信息**: [Recipe] Add MiniCPM5-15B-A2.5B deployment recipe (#70990)

Signed-off-by: cyxu0401 <162444998+cyxu0401@users.noreply.github.com>

### [4ea24b5](https://github.com/vllm-project/vllm/commit/4ea24b5122c0a4b70e3f4ff5e9f970c6867fda27)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-01T09:48:03Z
- **提交信息**: [Feature][Rust Frontend] Support mm_payload "metadata" in render and metadata-only features in generate (#68274)

Signed-off-by: subhash polisetti <subhashr161347@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [47c00be](https://github.com/vllm-project/vllm/commit/47c00be63473e3aa8f04cfa48404414d190d7750)

- **作者**: Suyash Bhattarai
- **时间**: 2026-12-01T09:46:58Z
- **提交信息**: [Bugfix][Rust Frontend] Accept LoRA adapter IDs for tokenization (#67616)

Signed-off-by: Suyash Bhattarai <bhattarai.suyash777@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [10b1fed](https://github.com/vllm-project/vllm/commit/10b1fed689bad89c711ac6c674ac0c73e83e4480)

- **作者**: Rehan Khan
- **时间**: 2026-12-01T09:21:23Z
- **提交信息**: [MoE oracle][1/N] Move weight conversion onto the experts classes for the FP8 oracle (#70295)

Signed-off-by: Rehan Khan <Rehan.Khan7@ibm.com>
Co-authored-by: Felix Marty <Felix.Marty@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: IBM Bob <bob@ibm.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [28c91b6](https://github.com/vllm-project/vllm/commit/28c91b69e64ba2628b744b264948426e0756d95f)

- **作者**: xaguilar-amd
- **时间**: 2026-12-01T09:20:20Z
- **提交信息**: [ROCm][Quantization] Re-quantize block-FP8 MoE experts to int4 on gfx942 (#68150)

Signed-off-by: Xavier Aguilar <xavier.aguilarfruto@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [203b155](https://github.com/vllm-project/vllm/commit/203b1554d011d6cc8c7ea07c8a413340f149b70a)

- **作者**: Johnson Shi
- **时间**: 2026-12-01T08:33:31Z
- **提交信息**: [Doc][Test] Add Azure Blob Storage LoRAResolver example and az:// profiler URI test (#70912)

Signed-off-by: Johnson Shi <13926417+johnsonshi@users.noreply.github.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [1a71c50](https://github.com/vllm-project/vllm/commit/1a71c50986879c84c7499889ce36fa28ebefed5a)

- **作者**: Hossein Dehghan
- **时间**: 2026-12-01T07:53:08Z
- **提交信息**: [Bugfix][EC] Bound Mooncake control connections and evict disconnected peers (#70459)

Signed-off-by: hossien dehghan <hossien14988@gmail.com>
Signed-off-by: Hossein Dehghan <hossien14988@gmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [96db747](https://github.com/vllm-project/vllm/commit/96db747437f1dd46e02d25fa603e75c5c3b8d923)

- **作者**: Tony Lin
- **时间**: 2026-12-01T07:49:00Z
- **提交信息**: [XPU][LoRA] Select Triton automatically for batch invariance (#70474)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [c0fb53e](https://github.com/vllm-project/vllm/commit/c0fb53e63a8cc198743684d2f3e00ef7611c4103)

- **作者**: Rukhaiya2004
- **时间**: 2026-12-01T07:38:09Z
- **提交信息**: [Bugfix][HARDWARE][POWER] Restore fp16 dispatch on VSX, block it for INT8 W8A8 MoE (#70069)

Signed-off-by: Rukhaiya <bibirukhaiya123@gmail.com>
Co-authored-by: Rukhaiya <rukhaiya@dhcp-9-123-12-67.bl1-in.ibm.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b57aaea](https://github.com/vllm-project/vllm/commit/b57aaeacdd351068a126cc7589a60295989da7cc)

- **作者**: Adeline
- **时间**: 2026-12-01T07:25:44Z
- **提交信息**: [Bugfix][Quantization][Model] Apply the quantization checkpoint mapper in the DeepSeek-V3.2 MTP loaders (#68632)

Signed-off-by: liuyumoye <adeline_ly2023@outlook.com>
Co-authored-by: liuyumoye <adeline_ly2023@outlook.com>

### [ead386a](https://github.com/vllm-project/vllm/commit/ead386adb95c34242b094616bd6091897a82f33e)

- **作者**: Aaron Hao
- **时间**: 2026-12-01T07:24:47Z
- **提交信息**: [RL][Weight Transfer] IPC: sync the trainer before an unpacked send on one rank (#68578)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8e4ee1a](https://github.com/vllm-project/vllm/commit/8e4ee1afb7a5fd03f7a35acada200c79de9b9ab0)

- **作者**: Bugen Zhao
- **时间**: 2026-12-01T07:22:27Z
- **提交信息**: [Rust Frontend] Refuse env-only settings the Rust frontend does not implement (#70332)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [452e4f4](https://github.com/vllm-project/vllm/commit/452e4f4e2d039f69615f5940a5789679bdf50bc1)

- **作者**: 王金旭
- **时间**: 2026-12-01T07:17:43Z
- **提交信息**: [Perf][Attention] Enable ShardQ for Hopper native sparse FA3 (#69125)

Signed-off-by: wjinxu <105263726+wjinxu@users.noreply.github.com>

### [ef85c05](https://github.com/vllm-project/vllm/commit/ef85c05f93155ca3f50faae447fb42b3f1e3145a)

- **作者**: raistefintel
- **时间**: 2026-12-01T06:52:52Z
- **提交信息**: [Bugfix][CPU] Allow DeepSeekV3 routing in CPUExpertsMxfp4 (#70836)

Signed-off-by: Stefana Raileanu <stefana.raileanu@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d65133c](https://github.com/vllm-project/vllm/commit/d65133c04130ab88a22e89e38a177fc4f77c386d)

- **作者**: leolee
- **时间**: 2026-12-01T06:39:11Z
- **提交信息**: [Bugfix] Include PCP rank in profiler worker names (#70837)

Signed-off-by: leolee <yihao.li@huawei.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6d2e073](https://github.com/vllm-project/vllm/commit/6d2e073c8e28e9b76ac96ed38405e408fefb1524)

- **作者**: Maithili Joshi
- **时间**: 2026-12-01T06:33:55Z
- **提交信息**: [Bugfix] Apply the missing prefill decay step in lightning attention (#61735)

Signed-off-by: maithilijoshi20 <maithilij2003@gmail.com>
Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [cce6e6b](https://github.com/vllm-project/vllm/commit/cce6e6b3fb39097fdb44c5c47fcd32d428ff7bb0)

- **作者**: 杨润钊
- **时间**: 2026-12-01T06:05:11Z
- **提交信息**: [LoRA] Support a separate slot rank for MoE experts (#70286)

Signed-off-by: RichealYoung <609881247@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [217c2e3](https://github.com/vllm-project/vllm/commit/217c2e30eac02c272966b9606c5f3368fd4d08a2)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-01T06:01:06Z
- **提交信息**: [Perf][DSA] Keep ShardQ projections sequence-sharded under SP (#66041)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4caaff7](https://github.com/vllm-project/vllm/commit/4caaff702b65bc8f72f69279f1a2a640143f5cd3)

- **作者**: Ronald
- **时间**: 2026-12-01T05:58:00Z
- **提交信息**: [Refactor] Allow worker subclasses to override Triton validation (#68320)

Signed-off-by: Ronald1995 <ronaldautomobile@163.com>

### [55298a8](https://github.com/vllm-project/vllm/commit/55298a8a22e668e34839c4137c4b18b4fd75d4e6)

- **作者**: Thien Tran
- **时间**: 2026-12-01T05:21:21Z
- **提交信息**: [Perf][Qwen4Exp] Fuse small-M HC up-projection and gate mix in CuTe-DSL (#70750)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Yaoyao Ding <yaoyaod@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [926791a](https://github.com/vllm-project/vllm/commit/926791a3fec9371f7cf7b3c3858ceff576a81128)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-01T04:59:29Z
- **提交信息**: [CI][ROCm] Fix mypy in Muse Spark Ulysses tests (#70963)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8113254](https://github.com/vllm-project/vllm/commit/811325430da023b4b18761a04c99ad9f9353db7f)

- **作者**: Bugen Zhao
- **时间**: 2026-12-01T04:05:53Z
- **提交信息**: [Rust Frontend] Support /health_generate (#70361)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b11d81e](https://github.com/vllm-project/vllm/commit/b11d81e1eb9dfbba23b3a0a8a5e4473b5e4e6677)

- **作者**: Isotr0py
- **时间**: 2026-12-01T03:30:04Z
- **提交信息**: [Fast Start] Support DP-shared pinned Qwen4Exp PLE tables in preload daemon (#70786)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f7a0cc3](https://github.com/vllm-project/vllm/commit/f7a0cc37c283d5107630043d99f2b43374e3df5f)

- **作者**: Abhayrkhot
- **时间**: 2026-12-01T03:26:06Z
- **提交信息**: [Perf][MoE] Cut per-layer host overhead in Humming MoE experts (#69504)

Signed-off-by: Abhay Khot <130841999+Abhayrkhot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [16fef5a](https://github.com/vllm-project/vllm/commit/16fef5a2524a3c5fe644db0e301d0c64b5723c64)

- **作者**: Matt
- **时间**: 2026-12-01T03:04:12Z
- **提交信息**: [ROCm][Muse Spark] Ulysses sequence parallelism for TEP prefill (#67380)

Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Signed-off-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>

### [88f5ab7](https://github.com/vllm-project/vllm/commit/88f5ab73cda8a96c1924941dbf430b6375746a9a)

- **作者**: Pablo Fernandez
- **时间**: 2026-12-01T02:54:58Z
- **提交信息**: [Rust Frontend] Support per-request stream_interval over gRPC (#70662)

Signed-off-by: Pablo Fernandez <pablo@pablofernandez.tech>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d498994](https://github.com/vllm-project/vllm/commit/d498994147b9239a756ceb6c2b506337c7f75e5a)

- **作者**: AlexHuang
- **时间**: 2026-12-01T02:43:45Z
- **提交信息**: [Bugfix][Tokenizer] Honor generation controls in DeepSeek V3.2 (#64493)

Signed-off-by: Alex <alex.tech.lab@outlook.com>
Co-authored-by: Chauncey <chaunceyjiang@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d7298a0](https://github.com/vllm-project/vllm/commit/d7298a02ac8be6fe6d96d98e400826b793c4e6b3)

- **作者**: Isotr0py
- **时间**: 2026-12-01T02:40:21Z
- **提交信息**: [Preload][Refactor] Remove internal peer_cache load format in favor of load_peer_model (#70534)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e8cd1fc](https://github.com/vllm-project/vllm/commit/e8cd1fc5d121f8f54835ffff84cc810a6eca6adb)

- **作者**: Pablo Fernandez
- **时间**: 2026-12-01T02:34:57Z
- **提交信息**: [Rust Frontend] Return weight-version spans over gRPC (#70674)

Signed-off-by: Pablo Fernandez <pablo@pablofernandez.tech>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [0a74f54](https://github.com/vllm-project/vllm/commit/0a74f54669b0ac9f305e8329ea5fc1f26bc150d3)

- **作者**: Ziyang Ma
- **时间**: 2026-12-01T02:26:41Z
- **提交信息**: [XPU][CI] Reenable two cases in test_derender_parity for Intel CI (#70756)

Signed-off-by: RyanMa29 <ziyang.ma@intel.com>
Signed-off-by: Ziyang Ma <ziyang.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [909ca34](https://github.com/vllm-project/vllm/commit/909ca34bee4164351622d4c48eedd9d245a286e1)

- **作者**: Yan Ma
- **时间**: 2026-12-01T02:26:24Z
- **提交信息**: [XPU] Add tests for DCP and cache op (#64847)

Signed-off-by: Yan Ma <yan.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0f39e94](https://github.com/vllm-project/vllm/commit/0f39e9446c870c31d8c7685fc482188535ea80fd)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-01T02:25:25Z
- **提交信息**: [ROCm][Misc] Report AITER untuned GEMM shapes once at startup (#70551)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9eb94ef](https://github.com/vllm-project/vllm/commit/9eb94ef3d87a33f7acc16c7de1d7b745d72d6d78)

- **作者**: my-git9
- **时间**: 2026-12-01T02:03:47Z
- **提交信息**: [Bugfix][LoRA] Rewire module aliases before target filtering so LoRA is applied (#70634)

Signed-off-by: xin.li <xin.li@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8cbf543](https://github.com/vllm-project/vllm/commit/8cbf54392096bb54c605d75e7ec1f6c3fc21d318)

- **作者**: Thang Nguyen
- **时间**: 2026-12-01T01:55:20Z
- **提交信息**: [CI][Test] Stub _pop_done_transfers in test_moriio_dcp_write (#70934)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude Opus 4.5 <noreply@anthropic.com>

### [96f19bf](https://github.com/vllm-project/vllm/commit/96f19bfec9bcbb6dcbfdbcfc228ebe4cd231f2cd)

- **作者**: Bugen Zhao
- **时间**: 2026-12-01T01:54:48Z
- **提交信息**: [Rust Frontend] Merge chat_template_kwargs like Python (#70798)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0a04108](https://github.com/vllm-project/vllm/commit/0a04108d59fd3925d880f5a618c90275ac378bf7)

- **作者**: Bugen Zhao
- **时间**: 2026-12-01T01:53:30Z
- **提交信息**: [Rust Frontend] Share one special-token prompt writer between GLM-5 and DeepSeek (#70796)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0419364](https://github.com/vllm-project/vllm/commit/0419364dec065b806a0a3377d44a030c730ea74b)

- **作者**: Bugen Zhao
- **时间**: 2026-12-01T01:45:57Z
- **提交信息**: [Rust Frontend] Resolve tool argument $refs into the property tree (#70797)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [37f7528](https://github.com/vllm-project/vllm/commit/37f7528f91731b1ea3986a05fb48917795def6e9)

- **作者**: 楼佳悦Joy
- **时间**: 2026-12-01T01:44:39Z
- **提交信息**: [Bugfix][OpenAI] Validate integer logprobs across Chat and Responses APIs (#70512)

Signed-off-by: QRMM <qianrenmumu@qq.com>

### [2dabaa6](https://github.com/vllm-project/vllm/commit/2dabaa6164f9b8e3eea4d07a7c4004f7b25c9d5f)

- **作者**: Bany Zhao
- **时间**: 2026-12-01T01:38:05Z
- **提交信息**: [Perf][Model] FireRedASR2: pad audio features to the batch's longest audio instead of 30 s (#69678)

Signed-off-by: Bany Zhao <hongwei7227@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [cd74992](https://github.com/vllm-project/vllm/commit/cd74992014576156bb3e7c1db24b5bd9ba3976c9)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-01T00:17:03Z
- **提交信息**: [Bugfix][Model] Initialize video pruning state for Qwen3.5 (#70784)

Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [0e38b49](https://github.com/vllm-project/vllm/commit/0e38b49a3e01e157ed6dd7baf9c04fce3534294c)

- **作者**: Harry Mellor
- **时间**: 2026-12-01T00:12:40Z
- **提交信息**: [Docs] Fix griffe indentation warning in SimpleCPUOffloadWorker docstring (#70925)

Signed-off-by: Harry Mellor <19981378+hmellor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-02
**监控日期**: 2026-12-01
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8065
- **最后更新**: 2026-12-02T06:40:33Z

## 提交统计

- **昨日提交总数**: 13
- **提交者数量**: 13
- **主要提交者**: friden, dengyunyang, Bowen He

## AI分析总结

## vllm-omni 昨日提交分析（13条）

### 1. 主要更新类型分布
- **Bug修复**：约4条，占比最大（CDN下载重试、KV压缩对齐、图像编辑精度、参考KV对齐）
- **文档/配方更新**：约5条（GLM、Z-Image、FastH3、Nemotron、CosyVoice3等部署配方）
- **功能新增**：3条（FlashAttention-4块稀疏注意力、DTPS调度器、Ascend VAE算子融合）
- **CI/Build**：1条（MiniCPM-o CUDA启动覆盖恢复）

### 2. 关键变更点与项目方向的关系
- **多模态推理稳定性强化**：多条bugfix集中在MiniMax-H3、HunyuanImage3等omni模型的精度与KV缓存对齐问题，直接服务于README中"easy, fast, and cheap"的服务目标，减少用户部署踩坑。
- **硬件后端扩展**：Ascend（华为昇腾）相关的算子融合、SP通信重叠、语音克隆配方持续落地，体现项目向国产/异构算力生态扩展的战略。
- **核心调度与注意力优化**：FlashAttention-4块稀疏注意力适配器和DTPS（DiT负载感知类型优先调度）属于底层性能优化，直接提升多模态生成吞吐。
- **部署配方文档丰富化**：大量面向特定硬件（B200、RTX PRO 5000 Blackwell、Ascend 950PR）的recipe，降低omni模型的上手门槛。

### 3. 对项目的影响和潜在意义
- **短期**：稳定性bugfix提升已有模型（MiniMax-H3、HunyuanImage3）的生产可用性；CI覆盖修复减少回归风险。
- **中期**：块稀疏注意力和DTPS调度为更高吞吐的多模态推理奠定基础，尤其利好视频/图像生成场景。
- **长期**：Ascend生态持续投入意味着vllm-omni正从NVIDIA单一平台走向多硬件支持，扩大用户覆盖面。

### 4. 值得关注的技术点
- **FlashAttention-4集成**（#8335，NVIDIA员工提交）：块稀疏注意力是长上下文多模态推理的关键加速手段，与omni长序列视频输入高度契合。
- **DTPS调度**（#9634）：DiT模型加载感知的类型优先调度，针对图像/视频生成的异构负载做精细化资源分配，是较新颖的调度思路。
- **严格Ulysses SP与HCCL通信重叠**（#11302）：在Ascend上将序列并行交换与分块通信重叠，是提升大模型分布式效率的典型优化。
- **MiniMax-H3视频VAE算子融合**（#10297）：Ascend后端的算子级融合，减少kernel启动开销。

### 5. 基于README项目背景的发展影响
vllm-omni定位为"人人可用的omni模态模型服务"，本批提交从三个维度推进该愿景：**可靠性**（多条精度与稳定性bugfix确保各模型开箱即用）、**性能**（FA4、DTPS、算子融合等核心优化持续压低成本和延迟）、**可及性**（大量面向消费级GPU和国产硬件的部署配方降低门槛）。整体呈现"核心能力持续深耕+生态广度不断扩展"的健康节奏，特别是NVIDIA与华为工程师的共同参与，预示项目正成为连接主流AI芯片的omni推理标准层。

## 详细提交记录

### [304a7cc](https://github.com/vllm-project/vllm-omni/commit/304a7cc01ec066c57ad2b1c39c1e5c6c0dc9559c)

- **作者**: Dong1017
- **时间**: 2026-12-01T18:38:49Z
- **提交信息**: [Bugfix][Minimax-H3] Retry transient CDN failures in accuracy asset downloads (#11028)

Signed-off-by: GUOGUO <xwdong1998@163.com>

### [7b049ee](https://github.com/vllm-project/vllm-omni/commit/7b049ee29d8b320dcfe83fd5110e4f589921cbcf)

- **作者**: psv666
- **时间**: 2026-12-01T18:35:36Z
- **提交信息**: [CI/Build] Restore MiniCPM-o 4.5 CUDA startup replica fault coverage (#11470)

Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [7680212](https://github.com/vllm-project/vllm-omni/commit/7680212cd9d58bd203bd60aa43bf831d4c05a6be)

- **作者**: friden
- **时间**: 2026-12-01T17:17:36Z
- **提交信息**: [Doc][Recipe] GLM/GLM-Image (1× NVIDIA B200) (#11415)

Signed-off-by: fridenzhang <fridenzhang@gmail.com>
Signed-off-by: fridenzhang <175406353+friden-zhang@users.noreply.github.com>
Co-authored-by: fridenzhang <175406353+friden-zhang@users.noreply.github.com>

### [1a80ca5](https://github.com/vllm-project/vllm-omni/commit/1a80ca5c2ab70c8148d88271f1f81383c8498c13)

- **作者**: White Jonas
- **时间**: 2026-12-01T17:17:09Z
- **提交信息**: [Doc] Use full Z-Image layer names in BitsAndBytes examples (#11473)

Signed-off-by: White Jonas <115563639+WhiteJonas@users.noreply.github.com>

### [f260d04](https://github.com/vllm-project/vllm-omni/commit/f260d04bd87e7912c108a5f10415733aa3121b93)

- **作者**: Bowen He
- **时间**: 2026-12-01T17:15:57Z
- **提交信息**: [Doc] Validate FastH3 Omni NVFP4 QAD on one RTX PRO 5000 Blackwell (#11492)

Signed-off-by: bwhe2000 <142711360+bwhe2000@users.noreply.github.com>

### [32003ec](https://github.com/vllm-project/vllm-omni/commit/32003ec1f70be4ab9b312aa083dfb764a9b9357b)

- **作者**: Shaun Walsh
- **时间**: 2026-12-01T17:13:07Z
- **提交信息**: [Docs] Add Nemotron VoiceChat recipe (#11500)

Signed-off-by: Shaun Walsh <shaunwalsh24@gmail.com>

### [d896cba](https://github.com/vllm-project/vllm-omni/commit/d896cbaeabed0b652b1b3ef9ff0aec8134afc858)

- **作者**: Rahul Steiger
- **时间**: 2026-12-01T10:51:23Z
- **提交信息**: [Core] Add shared block-sparse attention adapters with FlashAttention-4 (#8335)

Signed-off-by: Rahul Steiger <rsteiger@nvidia.com>
Signed-off-by: rsteiger <rsteiger@nsc-lhr-slurm-1-vscode-02.nvidia.com>
Signed-off-by: Rahul Heinrich Steiger <rsteiger@nvidia.com>
Co-authored-by: rsteiger <rsteiger@nsc-lhr-slurm-1-vscode-02.nvidia.com>

### [4b1406c](https://github.com/vllm-project/vllm-omni/commit/4b1406c062c899031ddc8e2d5eb832b09d0ff60c)

- **作者**: Peipei
- **时间**: 2026-12-01T08:23:04Z
- **提交信息**: [Hardware][Ascend] Fuse MiniMax H3 video VAE operators (#10297)

Signed-off-by: booker123456 <945658361@qq.com>

### [67688ee](https://github.com/vllm-project/vllm-omni/commit/67688ee17a0b91423956845324fc7d8aee85e38e)

- **作者**: tanhaoan333
- **时间**: 2026-12-01T06:35:55Z
- **提交信息**: [Doc] Add CosyVoice3 voice cloning recipe for Ascend 950PR (#11396)

Signed-off-by: tanhaoan <t00953717@china.huawei.com>
Co-authored-by: tanhaoan <t00953717@china.huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [71f4982](https://github.com/vllm-project/vllm-omni/commit/71f49829364a93cb12a865b5b69404c8b5890232)

- **作者**: dengyunyang
- **时间**: 2026-12-01T06:08:13Z
- **提交信息**: [Bugfix] Stabilize HunyuanImage3 image-edit precision (#11277)

Signed-off-by: dengyunyang <584797741@qq.com>

### [aea2647](https://github.com/vllm-project/vllm-omni/commit/aea2647ebfcdf2e2877ad8818ecf63932635829e)

- **作者**: Shiang Zhang
- **时间**: 2026-12-01T02:40:41Z
- **提交信息**: [Bugfix] Fix MiniMax-H3 reference-KV SP compaction alignment (#11210)

Signed-off-by: dengyunyang <584797741@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [fb7a512](https://github.com/vllm-project/vllm-omni/commit/fb7a512d0a471e34983be6a43df2c6506eabc664)

- **作者**: lvjunmao
- **时间**: 2026-12-01T02:32:19Z
- **提交信息**: [Core] DTPS DiT-load-aware Type-Priority Scheduling (#9634)

Signed-off-by: yibeicanghai <yibeicanghai@users.noreply.github.com>
Signed-off-by: dev <dev@local>
Co-authored-by: yibeicanghai <yibeicanghai@users.noreply.github.com>

### [ef247e1](https://github.com/vllm-project/vllm-omni/commit/ef247e1e0155a5866b8061d5670e66b33a1da060)

- **作者**: wangqiankun13
- **时间**: 2026-12-01T01:27:41Z
- **提交信息**: [Hardware][Ascend] Overlap strict-Ulysses SP exchange with chunked HCCL (#11302)

Signed-off-by: wangqiankun13 <wangqiankun13@users.noreply.github.com>
Co-authored-by: wangqiankun13 <wangqiankun13@users.noreply.github.com>
Co-authored-by: TRAE CLI <traecli@bytedance.com>
Co-authored-by: dengyunyang <584797741@qq.com>

---
