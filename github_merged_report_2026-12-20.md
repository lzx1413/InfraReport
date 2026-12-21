# GitHub Stars 合并报告 - 2026-12-20

**合并日期**: 2026-12-21
**监控日期**: 2026-12-20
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


**报告日期**: 2026-12-21
**监控日期**: 2026-12-20
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2350
- **最后更新**: 2026-12-19T00:11:09Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-21
**监控日期**: 2026-12-20
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3106
- **最后更新**: 2026-12-20T05:36:45Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-21
**监控日期**: 2026-12-20
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35148
- **最后更新**: 2026-12-20T23:12:34Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-21
**监控日期**: 2026-12-20
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40050
- **最后更新**: 2026-12-21T01:09:49Z

## 提交统计

- **昨日提交总数**: 46
- **提交者数量**: 19
- **主要提交者**: Jinwei, eppaneamd, Xiaoyu Zhang

## AI分析总结

## sgl-project/sglang 昨日提交分析（1/1 批，共 46 条）

### 1. 主要更新类型
- **性能优化**：占比最高（约 18 条），集中在 diffusion（扩散模型）和 VLM（视觉语言模型）的算子融合、零拷贝、内核调优。
- **Bug 修复**：约 15 条，覆盖调度器、PD 分离（disaggregation）、内存缓存、XPU/AMD 后端等。
- **功能新增**：约 8 条，新增模型支持（Hy4、qwen4_exp）、投机解码、DP attention 下的 KV 尺寸调整。
- **重构**：约 6 条，主要在 diffusion 模块的代码组织与共享内核。
- **测试/杂项**：少量测试夹具更新与 Rust 依赖升级。

### 2. 关键变更点与项目方向的关系
- **Diffusion 模块大幅投入**：约半数提交涉及 diffusion，包括 MiniMax-H3、Wan、Qwen-Image、Flux2、Sensenova 等生成模型的性能优化与架构重构（如调度器分组、warmup/日志整合）。这表明 SGLang 正从纯 LLM 推理扩展为**多模态/生成式推理平台**，与其 README 中"LLM 和多模态模型的快速推理"定位一致。
- **内存管理深化**：mamba 状态池、DP attention 与解码上下文并行下的 post-capture KV sizing、IPC/VMM 租约回收等，持续优化长上下文与混合架构（Mamba/线性注意力）的显存效率。
- **调度与 PD 分离健壮性**：请求回退（retraction）时保留输出历史、清理孤儿传输信息、结算待处理解码结果，提升大规模分布式服务的稳定性。
- **硬件后端多元化**：NVIDIA SM103/SM120、Intel XPU、AMD（qwen4_exp、PLE 卷积分块）均有优化，延续项目跨硬件部署的目标。

### 3. 对项目的影响和潜在意义
- Diffusion 重构 + 性能优化并行推进，说明该子系统正走向**成熟化**：先整理代码结构，再压榨性能，有利于后续社区协作。
- 调度器和 PD 分离的系列修复降低了生产环境中的内存泄漏和数据丢失风险，增强**服务级可靠性**。
- 新增模型（Hy4、qwen4_exp、MiniMax-H3）与投机解码支持，扩大生态覆盖面。

### 4. 值得关注的技术点
- **零拷贝 CUDA VAE tile 组装**与 ffmpeg stdin 管道扩容至 1 MiB——视频生成链路的 I/O 优化。
- **在线 AdaLN + 安全护栏**默认启用、FP8/MXFP8 QKV 权重在线融合——量化训练/推理结合的工程实践。
- **Triton 融合 NeoX ViT RoPE** 并缓存不变网格几何——VLM 前向延迟削减。
- **消息传递从 pickle 换为 MessagePack**——多模态 IPC 安全性与性能改进。
- **共享 CUDA graph 池生命周期管理**与 FULL/BREAKABLE 图热重载重捕获——动态批处理下的图复用机制。
- CuteDSL GDN prefill 返回中间块状态，支撑 Mamba 前缀追踪。

### 5. 对项目发展的整体影响
这批提交显示 SGLang 在保持 LLM 推理核心竞争力的同时，正**大力布局扩散模型与多模态推理**，并同步强化分布式服务的稳定性和跨硬件适配。重构与性能优化交织的节奏，意味着项目正从功能扩张期过渡到**工程质量与效率并重**的阶段，有利于吸引更多模型开发者和生产用户，巩固其作为高性能统一推理引擎的定位。

## 详细提交记录

### [1e2c6b6](https://github.com/sgl-project/sglang/commit/1e2c6b6e7cde9fee2bc3d4e4b55ba46d0b83db08)

- **作者**: Mick
- **时间**: 2026-12-20T23:24:34Z
- **提交信息**: [Refactor] diffusion: Group scheduler components under managers (#59784)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [c11b4e7](https://github.com/sgl-project/sglang/commit/c11b4e73d710debef2309f9bae764fe73b2240a4)

- **作者**: Yuwei An
- **时间**: 2026-12-20T22:39:24Z
- **提交信息**: [Feat] mem_cache: Size the mamba state pool after capture with CUDA VMM (#59961)

### [8e83192](https://github.com/sgl-project/sglang/commit/8e831928e628315bb781be6201460f5ee4de26ef)

- **作者**: Avaya
- **时间**: 2026-12-20T22:23:35Z
- **提交信息**: [Fix] diffusion: NDRotaryEmbedding theta_rescale_factor and repeat_interleave_real grid path (#46117)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick <mickjagger19@icloud.com>

### [175b082](https://github.com/sgl-project/sglang/commit/175b0824e53370a158f54ce6544a2a2e6f77dbfa)

- **作者**: Lance Woodson
- **时间**: 2026-12-20T22:22:33Z
- **提交信息**: [Fix] diffusion: Skip grouped QKV reorder for single-file MiniMax-H3 transformer overrides (#56467)

Co-authored-by: Mick <mickjagger19@icloud.com>

### [589e974](https://github.com/sgl-project/sglang/commit/589e974453922bb4505e9788a170e4dde842b558)

- **作者**: Mick
- **时间**: 2026-12-20T22:21:27Z
- **提交信息**: [Perf] diffusion: Enable zero-copy CUDA H3 VAE tile assembly and enlarge ffmpeg stdin pipe to 1 MiB (#59782)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b7f28f5](https://github.com/sgl-project/sglang/commit/b7f28f53cf13b9e4ad884a6052a1cfe2a61c52ed)

- **作者**: Mick
- **时间**: 2026-12-20T22:19:03Z
- **提交信息**: [Perf] diffusion: Enable MiniMax-H3 online AdaLN by default with safety guards (#59951)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [f2315f3](https://github.com/sgl-project/sglang/commit/f2315f3c96c35c0f8c17234639afc22f9cc3b2a7)

- **作者**: Mick
- **时间**: 2026-12-20T22:15:16Z
- **提交信息**: [Perf] VLM: Fuse NeoX ViT RoPE in Triton and cache invariant grid geometry (#59854)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [dc717a9](https://github.com/sgl-project/sglang/commit/dc717a9b2fd59e50e1f6f03ea82f7e3caa6892e8)

- **作者**: Mick
- **时间**: 2026-12-20T22:11:15Z
- **提交信息**: [Perf] VLM: Cut VLM pre-forward host latency across token expansion, feature hashing, and IPC/VMM lease recycling (#59853)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [38aa6c3](https://github.com/sgl-project/sglang/commit/38aa6c343b0eda48a6c08d3e06f644802df9a897)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T21:59:38Z
- **提交信息**: [Refactor] kernels: Share SM120 MLA dispatch and speculative verification setup (#59086)

### [0f4e0eb](https://github.com/sgl-project/sglang/commit/0f4e0ebe8a7277b052e07812850515306bf21149)

- **作者**: eppaneamd
- **时间**: 2026-12-20T20:43:39Z
- **提交信息**: [Feat] qwen4_exp: Support --language-model-only (#51663)

Signed-off-by: Rony Leppänen <rony.leppanen@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [14bd516](https://github.com/sgl-project/sglang/commit/14bd51687802f10283954416686e03af2aa5b285)

- **作者**: eppaneamd
- **时间**: 2026-12-20T20:42:48Z
- **提交信息**: [Fix] [AMD] qwen4_exp: Split the PLE prefill short conv under the int32 limit (#46421)

Signed-off-by: Rony Leppänen <rony.leppanen@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [6e5b490](https://github.com/sgl-project/sglang/commit/6e5b49084f8768ed051a10e6102321055d529752)

- **作者**: Mick
- **时间**: 2026-12-20T20:32:09Z
- **提交信息**: [Refactor] diffusion: Group server entrypoints and diagnostic logging (#59783)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [0481d50](https://github.com/sgl-project/sglang/commit/0481d502a258ce868212ea5f0575e3b51a77c614)

- **作者**: Banruo Liu
- **时间**: 2026-12-20T20:24:49Z
- **提交信息**: [Refactor] pd: Share the tv1 TRANSFER index parse with Mori (#59521)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Gemini 4 Carbon <176961590+gemini-code-assist[bot]@users.noreply.github.com>

### [754bf0f](https://github.com/sgl-project/sglang/commit/754bf0f4da736aae0bc9aebeed7bb14442c283d6)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T19:59:57Z
- **提交信息**: [Perf] diffusion/anima: Use a BF16 lookup kernel for large erf GELU inputs on SM103 (#59403)

### [876c8e6](https://github.com/sgl-project/sglang/commit/876c8e6e3343a0ecde94e53c6e00b3c43a798f45)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-20T19:59:42Z
- **提交信息**: [Fix] xpu: Complete the XPU prefill graph runner stub for DFly (#59963)

### [cff9c74](https://github.com/sgl-project/sglang/commit/cff9c74e318fb9aae3d87035597bb6e7aedf2620)

- **作者**: Mick
- **时间**: 2026-12-20T19:48:42Z
- **提交信息**: [Fix] linear_attn: Return intermediate chunk states from CuteDSL GDN prefill for Mamba prefix tracking (#59856)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4b15ab8](https://github.com/sgl-project/sglang/commit/4b15ab83a0d41f9b80f667c54410311072d95e91)

- **作者**: Jinwei
- **时间**: 2026-12-20T19:10:23Z
- **提交信息**: [Feat] plugins: Recapture FULL/BREAKABLE prefill graphs in forward hot reload (#56484)

Co-authored-by: Yikai Zhang <74315354+Arist12@users.noreply.github.com>
Co-authored-by: Jin Pan <47354855+jhinpan@users.noreply.github.com>
Co-authored-by: Jin Pan <jin.pan@amd.com>
Co-authored-by: Xiao Sun <126995791+sunxxuns@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [fe1bcbf](https://github.com/sgl-project/sglang/commit/fe1bcbf6d51207eb88aab0ba95188124acfe2517)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T18:58:10Z
- **提交信息**: [Perf] [NVIDIA] dsv41-flash: Speed up verification and MXFP4 serving on Hopper (#59930)

### [d0c65f7](https://github.com/sgl-project/sglang/commit/d0c65f742dd6853ff502fb8a76aeafe83be12f9f)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T18:43:19Z
- **提交信息**: [Perf] diffusion/wan: Tile the bias add for large NVFP4 projections on SM103 (#59229)

### [8d98d62](https://github.com/sgl-project/sglang/commit/8d98d626531d34711d48d99155d4765844fc6336)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T18:35:22Z
- **提交信息**: [Perf] diffusion/qwen-image: Keep single-row text prefill capturable (#59907)

### [6328505](https://github.com/sgl-project/sglang/commit/6328505dbad419e2be5fddcce0c272e39321dc10)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-20T18:27:55Z
- **提交信息**: [Feat] Hy4: Add model and DFly speculative decoding support (#51672)

Co-authored-by: Ruilin Gao <ruiling@andrew.cmu.edu>

### [84c40c8](https://github.com/sgl-project/sglang/commit/84c40c878ea457a64945eb42c76310d9256304ad)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T18:02:05Z
- **提交信息**: [Perf] diffusion/flux2: Share RoPE loads across packed Q and K heads on SM103 (#59376)

### [0a5eace](https://github.com/sgl-project/sglang/commit/0a5eace835d4f2af115a717e2bb5076938960d1f)

- **作者**: Weiyan Lin
- **时间**: 2026-12-20T17:15:01Z
- **提交信息**: [Perf] diffusion: Import only the native pipeline a server serves (#57483)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [396a338](https://github.com/sgl-project/sglang/commit/396a338d5b93aef9fa6873050ec44209713f8fab)

- **作者**: Mick
- **时间**: 2026-12-20T17:10:36Z
- **提交信息**: [Perf] diffusion: Fuse online FP8/MXFP8 QKV weights in Wan2.2 and harden MXFP8 bias/ignored_layers (#59828)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [10127d2](https://github.com/sgl-project/sglang/commit/10127d2c0aa86ee8dbaf7039972b983e63a6e255)

- **作者**: DAI0818
- **时间**: 2026-12-20T17:04:24Z
- **提交信息**: [Perf] diffusion/magi2: Optimize the MAGI-2 Refiner on Hopper (#56061)

Co-authored-by: Mick <mickjagger19@icloud.com>

### [c332a7b](https://github.com/sgl-project/sglang/commit/c332a7b23354258b20abc2f995f0aa7a879786f8)

- **作者**: Mick
- **时间**: 2026-12-20T17:03:45Z
- **提交信息**: [Refactor] diffusion: Group warmup and observability helpers (#59724)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [43b4948](https://github.com/sgl-project/sglang/commit/43b494894de07c5f44f224c538b0e49b55816cf6)

- **作者**: Mick
- **时间**: 2026-12-20T17:02:55Z
- **提交信息**: [Fix]VLM: Use shared vision attention backend selection and auto support for kimi-k3 (#59812)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [8f0fdc3](https://github.com/sgl-project/sglang/commit/8f0fdc37b6376a6589531a79a8031a6cf0a74717)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T16:31:20Z
- **提交信息**: [Perf] diffusion/sensenova: Write paired CFG projections directly into the output (#59895)

### [4dff7b9](https://github.com/sgl-project/sglang/commit/4dff7b90bf21f3c5923264537322fa82aaefcc68)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T15:55:54Z
- **提交信息**: [Perf] diffusion/zimage: Reuse refined captions during eager denoising (#59827)

### [49c6b97](https://github.com/sgl-project/sglang/commit/49c6b97157e00b3bdef9d3847ea1e08fda886795)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-20T15:53:48Z
- **提交信息**: [Perf] diffusion/sensenova: Replay guided high quality request pairs (#59897)

### [862486f](https://github.com/sgl-project/sglang/commit/862486f4604d6fcb2094a87ea50cd789860c04fa)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-20T15:12:44Z
- **提交信息**: [Chore] rust: Upgrade Dynamo frontend crates (#57453)

Signed-off-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [a0867fb](https://github.com/sgl-project/sglang/commit/a0867fb9345935d141825d72d2d30ad6a05ef960)

- **作者**: Cheng Wan
- **时间**: 2026-12-20T14:22:18Z
- **提交信息**: [Fix] disaggregation: Settle pending decode results before PD retraction (#59736)

Co-authored-by: James Liu <jamesl@modal.com>

### [a879a02](https://github.com/sgl-project/sglang/commit/a879a021659c207322927dc82c505f5f8d6e9274)

- **作者**: Cheng Wan
- **时间**: 2026-12-20T13:06:38Z
- **提交信息**: [Fix] scheduler: Preserve output history when resuming retracted requests (#59641)

Preserve generated history for decode snapshots and rebootstrap. Restart unpublished embedding generation with fresh per-token state and safe grammar restoration.

Co-authored-by: Jay <304924582+kpm6n88gdh-beep@users.noreply.github.com>

### [c8ccada](https://github.com/sgl-project/sglang/commit/c8ccada0ce6aa16987f46e67586a0919b922dff0)

- **作者**: GitHubAlterd
- **时间**: 2026-12-20T12:20:27Z
- **提交信息**: [Fix] scheduler: Restore getattr fallback for selectable think-end sequences (#59848)

### [a4965bb](https://github.com/sgl-project/sglang/commit/a4965bb0cb14fa6fd625df5e6538a440f4355937)

- **作者**: Mark Ma
- **时间**: 2026-12-20T11:20:59Z
- **提交信息**: [Perf] [NVIDIA] attention: Load the SM120 FA4 relative bias with ldmatrix (#55118)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8ab5cee](https://github.com/sgl-project/sglang/commit/8ab5cee51a846b66bf58ab1b380265f729d095ae)

- **作者**: Mick
- **时间**: 2026-12-20T08:20:46Z
- **提交信息**: [Fix] test: Update Nemotron and LoRA fixtures for prompt logprob scoring (#59792)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [dbcd43e](https://github.com/sgl-project/sglang/commit/dbcd43ea551d36163bc271cda47e3d4b85946a74)

- **作者**: ANSHUMAN TRIPATHY
- **时间**: 2026-12-20T06:39:41Z
- **提交信息**: [Feat] [XPU] attention: Support topk > 1 speculative decoding with paged KV and XPU graphs on intel_xpu (#52498)

### [2e7470d](https://github.com/sgl-project/sglang/commit/2e7470db7031958a0eaab8570a83556eb81df846)

- **作者**: Rohit Kumar Singh
- **时间**: 2026-12-20T06:38:13Z
- **提交信息**: [Fix] [XPU] moe: Send FP8 MoE layers with an alpha-free SwiGLU clamp to Triton (#58375)

### [f9ebb45](https://github.com/sgl-project/sglang/commit/f9ebb45c2f3f685e866b7f31dda9ed1cca77cf6d)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-20T05:50:14Z
- **提交信息**: [Feat] scheduler: Add opt-in ignore_stop_in_reasoning (Anthropic default) with exact stop trim (#59451)

### [65effa6](https://github.com/sgl-project/sglang/commit/65effa66b64548659ace4df4251c02e0e9720e8d)

- **作者**: Yuwei An
- **时间**: 2026-12-20T05:13:33Z
- **提交信息**: [Feat] mem_cache: Support post-capture KV sizing under DP attention (6/6) (#55307)

### [0cb2165](https://github.com/sgl-project/sglang/commit/0cb2165c92f15e9bcbc1749ad066d3590ad5c6df)

- **作者**: Bingxu Chen
- **时间**: 2026-12-20T03:37:50Z
- **提交信息**: [Test] diffusion: Keep the checkpoint-sizer test off the host's attention backends (#59078)

### [d39c704](https://github.com/sgl-project/sglang/commit/d39c704679e2fe1e2802b45fc427aa47e6fb4c07)

- **作者**: Guodong Zeng
- **时间**: 2026-12-20T03:37:20Z
- **提交信息**: [Feat] diffusion: Load original Wan-layout weights into the Qwen-Image VAE (#59347)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Mick <mickjagger19@icloud.com>

### [1121f20](https://github.com/sgl-project/sglang/commit/1121f20ffe620e8729939374b095c0a40e282fbb)

- **作者**: Yuwei An
- **时间**: 2026-12-20T02:14:17Z
- **提交信息**: [Feat] mem_cache: Support post-capture KV sizing under decode context parallelism (5/6) (#55306)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [867aedc](https://github.com/sgl-project/sglang/commit/867aedc9a395a8e7a9c4a0ffb668ad43d1e8b65b)

- **作者**: Mick
- **时间**: 2026-12-20T01:27:21Z
- **提交信息**: [Fix] multimodal: Replace pickle with MessagePack in MLLM IPC (#58838)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7426a5d](https://github.com/sgl-project/sglang/commit/7426a5df5d8c196ae01bf743b7cdeb84cd044709)

- **作者**: Yuan.
- **时间**: 2026-12-20T01:08:00Z
- **提交信息**: [Fix] disaggregation: drop late TransferInfo for cleared rooms to prevent orphan leaks (#58401)

### [d5afc5d](https://github.com/sgl-project/sglang/commit/d5afc5d2477cb22fd7ed7d74a6df04c55c6c396e)

- **作者**: Jinwei
- **时间**: 2026-12-20T01:02:22Z
- **提交信息**: [Fix] cuda-graph: Reset breakable graphs on cleanup and release the shared graph pool after its last holder (#56483)

Signed-off-by: DEV TYAGI <devtyagi3909@gmail.com>
Co-authored-by: DEV TYAGI <devtyagi3909@gmail.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-21
**监控日期**: 2026-12-20
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1320
- **最后更新**: 2026-12-20T11:51:11Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-21
**监控日期**: 2026-12-20
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99211
- **最后更新**: 2026-12-21T00:49:15Z

## 提交统计

- **昨日提交总数**: 36
- **提交者数量**: 30
- **主要提交者**: liuzhenwei, roigarnettNvidia, JimmyMeng

## AI分析总结

# vLLM 昨日提交分析（36 条）

## 1. 主要更新类型
- **Bug 修复**：占比最高，约 15 条，集中在 KV Offload、投机解码（MTP）与多模态模块。
- **性能优化**：约 8 条，涉及 MoE 量化内核选择、CUDA graph、Beam Search、FlashMLA 编译等。
- **功能新增**：约 6 条，包括 XPU 主机内存锁定、混合 Mamba 模型抢占式卸载、编码器数据并行等。
- **安全加固**：2 条（Qwen 音频预处理内存限制、M-RoPE 位置校验）。
- **其他**：少量重构（ROCm ABI 迁移）、CI 测试与 Recipe 配方更新。

## 2. 关键变更点与项目方向的关系
- **KV Offload 成为绝对焦点**（约 12 条），围绕缓存层级联排空、文件缓存重置、P2P 取块固定、统计清理等，直接服务于 README 所承诺的"快速、低成本"LLM 服务——通过分层卸载降低显存压力与成本。
- **量化内核择优**：多条提交让 gpt-oss MXFP4、int4、NVFP4 在 SM12x/SM121 上优先选用 Humming 而非 Marlin，属于持续的推理吞吐打磨。
- **多模态与模型覆盖面扩展**：Moondream3、MiniCPM-V 4.6/4.7、Pixtral/Mistral 3+、Intern-S1 ViT 全图捕获、Voxtral Realtime 等，扩大"for everyone"的服务对象。
- **前端与配置改进**：`--keep-alive-on-engine-death` 环境变量转 CLI 参数、headless 模式参数校验，提升易用性与规范性。

## 3. 对项目的影响和潜在意义
- KV Offload 的密集修复表明该子系统正快速成熟并进入生产硬化阶段，多级（GPU→CPU→文件系统）KV 管理将成为 vLLM 大上下文、低成本服务的核心竞争力。
- 大量 SM12x（Blackwell 消费级/RTX）相关优化与 RTX 4090/5090 NVFP4 Recipe，显示项目积极下沉到消费级硬件市场。
- 安全类提交体现项目对多租户、不可信输入场景的重视，有利于企业级采用。

## 4. 值得关注的技术点
- **投机解码稳定性**：MTP draft-input shift 内核加入 barrier，提示异步内核同步是易错点。
- **量化路线之争**：Humming 在多个量化格式上系统性取代 Marlin，值得关注其后续是否成为默认路径。
- **内存语义细节**：如"仅在 fetch 时 pin peer chunks"、"重置后 fence 待决传输"等，反映卸载路径上竞态条件的复杂性。
- **AI 代理协作显著**：多数提交带有 vllm-agent、Codex、Claude 等合著者，体现 AI 辅助开发已深度融入 vLLM 的贡献流程。

## 5. 基于 README 背景的项目发展影响
vLLM 的目标是"人人可用的轻松、快速、廉价 LLM 服务"。昨日提交从三个维度推进该目标：**廉价**——KV Offload 与量化优化降低显存和硬件成本；**快速**——内核、图捕获与前端性能优化提升吞吐；**人人可用**——多模态模型、消费级 GPU 与新硬件后端（XPU、ROCm）的持续扩展。整体而言，这批提交使 vLLM 在分层存储、消费级硬件支持和工程质量上更接近其普惠性服务愿景，为后续大规模上下文与低成本推理场景奠定了基础。

## 详细提交记录

### [b7ea27e](https://github.com/vllm-project/vllm/commit/b7ea27e9813d1e0e63ca8918268dd2a13e8398ec)

- **作者**: liuzhenwei
- **时间**: 2026-12-20T23:21:40Z
- **提交信息**: [XPU][EC] Enable host memory pinning on XPU (#74931)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [dd32042](https://github.com/vllm-project/vllm/commit/dd32042a1eaee37a59056c49033ba84fb7de9552)

- **作者**: roigarnettNvidia
- **时间**: 2026-12-20T21:06:44Z
- **提交信息**: [Model] SDSA: indexer cache follows the KV cache dtype; MTP head field (#74061)

Signed-off-by: Netanel Haber <nhaber@nvidia.com>
Signed-off-by: Roi Garnett <rgarnett@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9cd47f5](https://github.com/vllm-project/vllm/commit/9cd47f570248f5dcf3d61c6c0ba80e62ef72ea86)

- **作者**: Ganto12
- **时间**: 2026-12-20T20:31:32Z
- **提交信息**: [Bugfix][Spec Decode] Add barrier to in-place MTP draft-input shift kernels (#70439)

Signed-off-by: Ganto12 <20272171+Ganto12@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [140918c](https://github.com/vllm-project/vllm/commit/140918cf399d4e2d2b8df6dd403cf905ea954912)

- **作者**: amirkl94
- **时间**: 2026-12-20T20:10:34Z
- **提交信息**: [Bugfix][Inkling2] Rename SM107 expert GEMM kernel keys to the FlashI… (#73119)

Signed-off-by: Amir Klein <203507526+amirkl94@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4d3f036](https://github.com/vllm-project/vllm/commit/4d3f03659c0646f923e3dd68edf72817cd533298)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-20T19:15:05Z
- **提交信息**: [Security] Bound Qwen audio preprocessing memory per prompt (#69236)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [735eaf5](https://github.com/vllm-project/vllm/commit/735eaf56fdf6bf46c6685cd5c923f41ecba4433d)

- **作者**: lidoraz
- **时间**: 2026-12-20T18:39:26Z
- **提交信息**: [Frontend] Replace VLLM_KEEP_ALIVE_ON_ENGINE_DEATH with --keep-alive-on-engine-death (#70669)

Signed-off-by: lidoraz <24415274+lidoraz@users.noreply.github.com>
Co-authored-by: lidoraz <24415274+lidoraz@users.noreply.github.com>
Co-authored-by: OpenCode Agent <noreply@opencode.ai>

### [f990bbe](https://github.com/vllm-project/vllm/commit/f990bbe307ffeeecf9cdcde976cbbed038ed6cf1)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-20T16:52:49Z
- **提交信息**: [KV Offload][FS] Publish KV events from direct storage (#75986)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6f7fdb9](https://github.com/vllm-project/vllm/commit/6f7fdb9bac2bfd912c6b5e4856250a19ca114d39)

- **作者**: Yiming Huang
- **时间**: 2026-12-20T16:39:48Z
- **提交信息**: [Bugfix][KV Offload] Keep draining after prefixes cascade to secondary tiers (#75630)

Signed-off-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>
Co-authored-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [82ff366](https://github.com/vllm-project/vllm/commit/82ff36623d62340cf534b4618781bd98492c0536)

- **作者**: cui
- **时间**: 2026-12-20T14:31:57Z
- **提交信息**: [Model][Multimodal] Add mm_device_do_normalize support for Moondream3 (#75516)

Signed-off-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [210f14d](https://github.com/vllm-project/vllm/commit/210f14df57910ee2f11efe778d95327ef5f372b2)

- **作者**: Adam Zhao
- **时间**: 2026-12-20T13:48:39Z
- **提交信息**: [Recipe] Add RTX 4090 to NVFP4 for Muse-Glimmer-1.5-30B (#75957)

Signed-off-by: Adam Zhao <adam@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ae86799](https://github.com/vllm-project/vllm/commit/ae867996f758adf6da4ecfd4e3bcacca590fd0f7)

- **作者**: hcl
- **时间**: 2026-12-20T13:48:19Z
- **提交信息**: [Perf][MoE] Prefer Humming over Marlin for gpt-oss MXFP4 MoE on SM12x (#71093)

Signed-off-by: hcl <7755017+hclsys@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [42c5c58](https://github.com/vllm-project/vllm/commit/42c5c580c7faeb5b047055389ba32fcd54f8f4dd)

- **作者**: Xiang Li
- **时间**: 2026-12-20T13:23:58Z
- **提交信息**: [Bugfix][KV Offload] Clear stale async lookups on file cache reset (#75972)

Signed-off-by: Xiang Li <172001217+mikessslx@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [ecf22de](https://github.com/vllm-project/vllm/commit/ecf22de82cda5a58ca66a0881f8ed9740a7e98a8)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-20T13:12:21Z
- **提交信息**: [Model][Perf] Support encoder data parallel for Pixtral and Mistral 3+ (#71968)

Signed-off-by: subhash polisetti <subhashr161347@gmail.com>
Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>

### [4bb0c6e](https://github.com/vllm-project/vllm/commit/4bb0c6e9e1b9cae4a3ed2f87d05b1e7f80b0bd11)

- **作者**: Ganesh R
- **时间**: 2026-12-20T13:09:20Z
- **提交信息**: [Bugfix][Model] Voxtral Realtime: place audio embeddings by is_multimodal (#72689)

Signed-off-by: Ganesh R <Ganesh.R@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [aeed514](https://github.com/vllm-project/vllm/commit/aeed514c39d20790e692a806070a109fc6f871e0)

- **作者**: Totoro
- **时间**: 2026-12-20T12:47:19Z
- **提交信息**: [Quantization] Prefer Humming over Marlin for int4 g128 on SM12x (#65676)

Signed-off-by: Totoro <msy626836554@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [092897f](https://github.com/vllm-project/vllm/commit/092897fb71a5f4d434a94e940c4572d49dbcb943)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-20T12:44:24Z
- **提交信息**: [Bugfix][KV Offload] Finish stalled KV offload drains (#75956)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [84e0442](https://github.com/vllm-project/vllm/commit/84e0442960179128f871a082c2b11187e61144fe)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-20T12:43:18Z
- **提交信息**: [Feature][KV Offload] Support preemption offload for hybrid Mamba models (#75456)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [18981e4](https://github.com/vllm-project/vllm/commit/18981e48e0f2783641a888026e5630e7065dcaf7)

- **作者**: Haoyang Ping
- **时间**: 2026-12-20T12:34:09Z
- **提交信息**: [Perf][Frontend] Reduce history copies and retention in offline beam search (#70110)

Signed-off-by: Haoyang Ping <pinghaoyang0324@163.com>

### [682e6b3](https://github.com/vllm-project/vllm/commit/682e6b3151ef76a477faf4ca3dc2ad4f5cf8b0c9)

- **作者**: hcl
- **时间**: 2026-12-20T12:08:38Z
- **提交信息**: [Perf][Quantization] Prefer Humming over Marlin for NVFP4 W4A16 on SM121 (#70823)

Signed-off-by: hcl <7755017+hclsys@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [4940aac](https://github.com/vllm-project/vllm/commit/4940aaca67f4cc162a1d11280f0561ca2e35aef0)

- **作者**: JimmyMeng
- **时间**: 2026-12-20T10:59:59Z
- **提交信息**: [Bugfix][KV Offload] Clear retention tracking and exclude quarantined chunks from CPU stats (#75308)

Signed-off-by: Mengmj <34678846+Mengmj@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6d99129](https://github.com/vllm-project/vllm/commit/6d9912907bbaaa50103bbeb63730d724833fe618)

- **作者**: Bo Xu
- **时间**: 2026-12-20T10:35:28Z
- **提交信息**: [Bugfix][KV Offload] Fence pending transfers before reusing CPU chunks after reset (#75519)

Signed-off-by: baichui2 <2276967920@qq.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [015aef9](https://github.com/vllm-project/vllm/commit/015aef92774da74b2d95cd581eced1e6ee0590fa)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-20T10:35:17Z
- **提交信息**: [Bugfix][KV Offload] Protect pending shared prefixes during CPU cache drains (#75430)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8efc49d](https://github.com/vllm-project/vllm/commit/8efc49d6189fd310334e8f2fd21c3d1511b9f4e6)

- **作者**: waizuichougou
- **时间**: 2026-12-20T09:48:25Z
- **提交信息**: [Bugfix][KV Offload] Report failed filesystem stores after a flush (#70282)

Signed-off-by: waizuichougou <2082431897@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [85dbfa1](https://github.com/vllm-project/vllm/commit/85dbfa17888fdef7e47f8a20d42cf1bd7b52cf4c)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-20T09:46:06Z
- **提交信息**: [CI][Test] Add kv_cache_dtype to sparse MLA PCP preallocation test mock (#75858)

Signed-off-by: chaojun-zhang <chaojun.zhang@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [27f0e3b](https://github.com/vllm-project/vllm/commit/27f0e3bbcb0464a597c5ffed5de6d0d7b803a04d)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-20T08:55:27Z
- **提交信息**: [KV Offload][P2P] Pin peer chunks only at fetch (#74689)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4ff5618](https://github.com/vllm-project/vllm/commit/4ff5618742550655e6a3e1fba2ca062eca4757fe)

- **作者**: Bruce-Yii
- **时间**: 2026-12-20T08:25:30Z
- **提交信息**: [Bugfix] Validate headless mode args before building the engine config (#59626)

Signed-off-by: Bruce-Yii <298228875+Bruce-Yii@users.noreply.github.com>
Signed-off-by: Bruce-Yii <yuyi64906@gmail.com>
Co-authored-by: Bruce-Yii <298228875+Bruce-Yii@users.noreply.github.com>
Co-authored-by: OpenCode (space-bunny-free) <noreply@opencode.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7393c3d](https://github.com/vllm-project/vllm/commit/7393c3df79c60baf381675bb1f75557dd7142ca2)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-20T08:11:15Z
- **提交信息**: [Security] Validate transferred M-RoPE positions (#70082)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c298681](https://github.com/vllm-project/vllm/commit/c29868172b4c123f699758933fc152aad7712084)

- **作者**: Jee Jee Li
- **时间**: 2026-12-20T06:56:07Z
- **提交信息**: [Bugfix][LoRA] Fix MoE LoRA on mxfp4 triton and WNA16 triton experts (#75922)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [1e47b6f](https://github.com/vllm-project/vllm/commit/1e47b6fcfa288b61a135f8886400702b5c4e3cc8)

- **作者**: Feiyang Huang
- **时间**: 2026-12-20T06:50:49Z
- **提交信息**: [Bugfix][KV Offload] Preserve per-request counted_keys across CPUOffloadingManager.reset_cache (#75075)

Signed-off-by: Feiyang Huang <huangfeiyang1231@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6ca1689](https://github.com/vllm-project/vllm/commit/6ca1689775ec27c2bbc0341aabc3e939feb2e56c)

- **作者**: S.J. Lee
- **时间**: 2026-12-20T06:13:10Z
- **提交信息**: [Bugfix][Mistral] Avoid mutating or dumping messages tool_calls in Mistral serving (#75904)

Signed-off-by: lesj0610 <lesj0610@gmail.com>

### [4e761c0](https://github.com/vllm-project/vllm/commit/4e761c0cd4808bab23b1ff8a0b8c426bbc94b1f0)

- **作者**: Jie-Kai Chang
- **时间**: 2026-12-20T05:13:05Z
- **提交信息**: [MM] Support mm_device_do_normalize for MiniCPM-V 4.6, 4.7 and MiniCPM-OCR (#75585)

Signed-off-by: Jie-Kai Chang <jiekaichang@apache.org>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [3cb6484](https://github.com/vllm-project/vllm/commit/3cb6484ce4434cf0a4eb713be5f132f8dc4d49b0)

- **作者**: Thien Tran
- **时间**: 2026-12-20T04:51:54Z
- **提交信息**: [Recipe] Add RTX 5090 / RTX Pro 6000 and default DGX Spark to NVFP4 for Muse-Glimmer-1.5-30B (#75925)

### [233c585](https://github.com/vllm-project/vllm/commit/233c585d4f52d7494397e38700c7c4642857d217)

- **作者**: Giuseppe Grossi
- **时间**: 2026-12-20T03:15:38Z
- **提交信息**: [ROCm] Refactor and cleanup of torch stable abi migration (#75325)

Signed-off-by: Giuseppe Grossi <ggrossi@amd.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [5ca083c](https://github.com/vllm-project/vllm/commit/5ca083ce18620c2be54bce9c3be9f3558025cf35)

- **作者**: Yu-Chi (Maggie) Pai
- **时间**: 2026-12-20T03:05:33Z
- **提交信息**: [MM][CG] Support ViT full CUDA graph for Intern-S1 (#64634)

Signed-off-by: Baiiiiiiiiii <2002paipai@gmail.com>
Signed-off-by: Baiiiiiiiiii <94792611+Baiiiiiiiiii@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [632a43f](https://github.com/vllm-project/vllm/commit/632a43f680884de8777b8f5096853e1c6b9c6b40)

- **作者**: cjackal
- **时间**: 2026-12-20T02:49:58Z
- **提交信息**: [Build][Perf] Compile FlashMLA kernels with `--use_fast_math` (#75355)

### [c3554a3](https://github.com/vllm-project/vllm/commit/c3554a3333480ed896bbe3541a5f5c27e15604c1)

- **作者**: Chris Johnston
- **时间**: 2026-12-20T02:37:57Z
- **提交信息**: [Bugfix][MoE] Normalize Native B12X W13 weights on each checkpoint load (#74860)

Signed-off-by: Chris Johnston <chris@chrisjohnston.org>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-21
**监控日期**: 2026-12-20
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8432
- **最后更新**: 2026-12-21T01:00:29Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 6
- **主要提交者**: zzh, Zhongyu Yang, zhengjia

## AI分析总结

## vllm-omni 昨日提交分析

### 1. 主要更新类型

- **Bug修复**：2 项（异步输出流处理、Qwen3-Omni 工具调用协议）
- **性能优化**：2 项（Ming-Image 分块解码、Chatterbox BF16 变长注意力）
- **功能新增/基础设施**：2 项（VAE 图捕获与回放、SOVBench-O 基准测试支持）

### 2. 关键变更点及与项目方向的关系

- **异步输出流正确性修复**：OmniAsyncOutput 改用 `torch.Event` 和 `torch.accelerator.set_stream`，这是对项目"全模态模型服务"中流式输出路径的底层正确性保障，直接影响多模态并发推理的可靠性。
- **VAE 图捕获与回放（2/3）**：这是 Torch 加速器上 VAE 图优化系列的第二部分，表明项目正在系统性地为视频/图像生成类模态构建图优化基础设施，直接服务于 README 中"fast and cheap"的目标。
- **SOVBench-O 基准测试**：扩展 `vllm bench serve --omni` 支持 SOVBench-O，说明项目在完善全模态服务的评测体系，与 OmniBench 等一起构成可量化的性能对比框架。
- **Qwen3-Omni 工具调用修复**：解决 duplex 模式下 `</tool_call>` 永不到达导致工具调用悬挂的问题，这是实际部署中会阻塞 agent 流程的严重协议 bug。
- **两项性能优化**：Ming-Image 的 tiled + spatial-shard 解码针对图像生成的大分辨率场景；Chatterbox stage 1 流程改为 BF16 权重副本配合变长注意力，针对语音合成的吞吐提升。

### 3. 对项目的影响和潜在意义

- 提交集中在**推理正确性、性能瓶颈和评测能力**三个维度，说明项目已从功能搭建期进入生产级打磨期。
- VAE 图优化系列（2/3）意味着后续还有第三部分，项目正在为图像/视频模态建立完整的加速管线。
- 基准测试扩展提升了对外可验证性，有助于吸引社区贡献者和企业用户。
- 多项 bugfix 指向全模态特有路径（duplex、异步输出），这些是通用 vLLM 不覆盖的领域，强化了 vllm-omni 的差异化价值。

### 4. 值得关注的技术点

- **`torch.accelerator.set_stream` 的使用**：项目在跟进 PyTorch 新的加速器抽象层，而非硬编码 CUDA，体现跨加速器（NPU/GPU）兼容的设计取向。
- **图捕获（graph capture/replay）用于 VAE**：将静态图优化扩展到扩散模型组件，是较前沿的服务端优化实践。
- **BF16 权重副本 + varlen attention 组合**：通过内存布局调整规避精度回退，同时利用变长注意力减少 padding 浪费。
- **spatial-shard 解码**：空间分片策略对高分辨率生成的显存和延迟都有显著影响，值得关注其与现有并行策略的协同。

### 5. 对项目发展的整体影响

结合 README"人人可用的简单、快速、低成本全模态模型服务"这一愿景，这批提交体现了三层推进：**底层正确性**（流同步、工具调用协议）保证服务可用，**性能优化**（图回放、分块解码、BF16 变长注意力）压低成本与延迟，**评测扩展**（SOVBench-O）让改进可度量。三者共同推动项目从"能跑"走向"生产可信、性能可比"，为 OmniBench 类全模态评测和多加速器部署奠定基础，是项目走向成熟的重要一步。

## 详细提交记录

### [997f088](https://github.com/vllm-project/vllm-omni/commit/997f08881a5786baa3b78131c74e2c556378a72d)

- **作者**: Hongsheng Liu
- **时间**: 2026-12-20T22:40:37Z
- **提交信息**: [Bugfix] Use torch.Event and torch.accelerator.set_stream in OmniAsyncOutput (#12667)

Signed-off-by: hsliu_ustc <hsliu_ustc@noreply.gitcode.com>
Co-authored-by: hsliu_ustc <hsliu_ustc@noreply.gitcode.com>

### [9946268](https://github.com/vllm-project/vllm-omni/commit/99462688089bd489a7016c823a3f564690062f93)

- **作者**: Zhongyu Yang
- **时间**: 2026-12-20T17:57:26Z
- **提交信息**: [Benchmark] Add SOVBench-O support to vllm bench serve --omni (#10970)

Signed-off-by: yangzhongyu <yangzhongyu@modelbest.cn>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: yangzhongyu <yangzhongyu@modelbest.cn>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: NATURE <wzliu@connect.hku.hk>

### [1f40690](https://github.com/vllm-project/vllm-omni/commit/1f40690aa411ebf8aa9a84cbadc04b87c9c7676f)

- **作者**: zzh
- **时间**: 2026-12-20T14:47:14Z
- **提交信息**: [Platform] Implement VAE graph capture and replay on Torch accelerators (2/3) (#12514)

Signed-off-by: Zhiheng Zhang <67720593+BLANKETusers@users.noreply.github.com>
Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: dengyunyang <14822271+Bounty-hunter@users.noreply.github.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: zzh <BLANKETusers@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [31d67cd](https://github.com/vllm-project/vllm-omni/commit/31d67cd01e51d8012c01a3888c245018df82df3a)

- **作者**: zhengjia
- **时间**: 2026-12-20T14:36:43Z
- **提交信息**: [Bugfix] Qwen3-Omni duplex: emit a tool call whose </tool_call> never arrives (#12490)

Signed-off-by: zjli2013 <leezhengjiang@126.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [ff3d0bf](https://github.com/vllm-project/vllm-omni/commit/ff3d0bffb9f29b27c63aa83e77fd2417316a1874)

- **作者**: hurukawa
- **时间**: 2026-12-20T12:24:40Z
- **提交信息**: [Perf] Ming-Image tiled and spatial-shard decode (#8397)

Signed-off-by: nagisa-kun <1434936049@qq.com>
Signed-off-by: nagisa <1434936049@qq.com>

### [8a0acdb](https://github.com/vllm-project/vllm-omni/commit/8a0acdb26cb001a01437ca2099be771b25f47dd3)

- **作者**: Hikari
- **时间**: 2026-12-20T09:41:16Z
- **提交信息**: [Perf][Chatterbox] Run the stage 1 flow on a BF16 weight copy with varlen attention (#11533)

Signed-off-by: altale <extsuioku@gmail.com>

---
