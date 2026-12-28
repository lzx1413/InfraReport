# GitHub Stars 合并报告 - 2026-12-27

**合并日期**: 2026-12-28
**监控日期**: 2026-12-27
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


**报告日期**: 2026-12-28
**监控日期**: 2026-12-27
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2358
- **最后更新**: 2026-12-27T16:08:45Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-28
**监控日期**: 2026-12-27
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3120
- **最后更新**: 2026-12-28T00:56:52Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-28
**监控日期**: 2026-12-27
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35204
- **最后更新**: 2026-12-27T22:46:58Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-28
**监控日期**: 2026-12-27
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40250
- **最后更新**: 2026-12-28T02:09:44Z

## 提交统计

- **昨日提交总数**: 92
- **提交者数量**: 47
- **主要提交者**: Yi (Vincent) Zhong, torpedo_leaf, Jensen

## AI分析总结

# SGLang 昨日提交分析（共 92 个提交）

## 1. 主要更新类型

本次更新以**性能优化**为主（约占六成），其次为 **Bug 修复**，并包含一定量的**功能新增、重构与代码清理**。性能优化集中在三大方向：扩散模型（diffusion）内核与 CUDA Graph 加速、AMD GPU（gfx942/gfx950/MI355X）与多硬件后端优化、GEMM/MoE/注意力内核融合。Bug 修复涉及量化精度、调度器、Triton 内核边界情况等；重构则主要是 mem_cache 与 scheduler 的结构梳理。

## 2. 关键变更点及与项目方向的关系

- **流水线传输后端重构**：PP 阶段间隐藏状态改走 copy engine 而非 NCCL，自动模式仅在 NVLink 的 PD prefill 场景启用，牺牲约 0.6%–0.8% KV 容量换取更高吞吐（GB300 长 prompt 提升 0.4%–2.2%），契合项目"极致推理性能"定位。
- **量化正确性修复链**：`routed_scaling_factor` 只应用一次、GLM-5.3-Flash-NVFP4 的 ignore 映射与 shared-experts 融合门控、Blackwell block-FP8 改用 FlashInfer CUTLASS 等，GSM8K 分数从约 100 恢复到 176+，直接支撑压缩模型在 CUDA 上可用。
- **扩散模型持续加速**：VAE 平铺解码（1.95x 且字节精确）、FA4 ring attention 融合、多模型 SwiGLU/NVFP4 融合；Z-Image、MiniMax-H3、Anima、FLUX.2 等 dense/打包式注意力的 cuDNN 注意力统一捕获进单个 CUDA Graph，并消除 bitsandbytes 4-bit 单分片线性层冗余拷贝，表明扩散推理正成为项目重要方向。
- **AMD 平台深度优化**：围绕 inkling2、minimax、quark、gdn、dsa 等模型做长 KV 注意力流水线、W4A16 MoE 的 FlyDSL/Triton 融合内核、顶点打分加速，系统性补齐 ROCm 后端性能，与 CUDA 后端对等。
- **新硬件与多后端覆盖**：新增 SM103 支持、MLU MoE runner 与 all-to-all 后端、CPU INT4 W4A8 GEMM、AMX flash-attn 3.30x、DeepSeek-V4.1 数据并行图像编码开关，延续全平台策略。
- **mem_cache 大规模重构**：KV 初始化迁出 ModelRunner 到 KVCacheBuilder、拆分 resize、统一 draft plan 与 retraction，为内存管理演进铺路。
- **基础设施加固**：weight_cache 进程内 scratch 共享、hicache direct linker page-unified 布局、NIXL 传输改同步语义、IPC 移除 PickleWrapper、调度器携带 leader 单调时钟，强化分布式通信层稳定性。

## 3. 对项目的影响与潜在意义

- **吞吐与延迟提升**：MoE 融合内核、顶点路由单内核化、单分片量化层省拷贝、CUDA Graph 单图捕获等直接降低推理开销，尤其利好大 MoE 模型 decode 阶段与扩散模型服务。
- **量化生态夯实**：NVFP4、FP8、MXFP4 等压缩格式在多平台既快又正确，"只应用一次"式修复显著降低数值错误导致的静默输出劣化，生产价值高。
- **生态广度增强**：AMD、MLU、SM103 多后端并进，降低用户跨硬件部署迁移成本，项目正从"以 NVIDIA 为中心的 LLM 服务器"演进为"多硬件、多模态统一推理引擎"。
- **稳定性收益**：function_call 尾随文本保留、VLM 动态显存增长上界、音频请求批处理、ReplaySSM 特性守卫等修复，减少生产边界场景故障。
- **可维护性与 API 收缩**：废弃 CLI 与 `/get_*_info` 端点退役、deprecated 代码清理、CUDA Graph 使用情况从活跃 runner 推导，表明项目在为稳定版本做准备。

## 4. 值得关注的技术点

- **CUDA Graph 捕获策略演进**：从"推断 CUDA graph 使用"重构到"单图捕获多模型注意力"，是延迟优化的架构级手段。
- **stream memory operations 替代 NCCL 阻塞接收**，释放 SM 资源的思路具有通用借鉴意义；`routed_scaling_factor` 的 fold-into-topk 标志优雅统一多后端缩放语义。
- **copy-engine IPC 传递变长 seq_lens、多行打包 CTA 的 Triton 内核**，体现细粒度硬件利用能力。
- **分布式时序正确性**：NIXL 与 Mooncake 对齐的同步传输、leader 单调时钟随请求头传递，涉及 PD 分离部署关键路径。
- **部分修复明确标注未覆盖路径**（KT、GGUF 端到端未跑、MUSA 未测），提示集成测试仍有盲区。
- 多条提交含 Cursor、Claude、GPT、Gemini 等共同署名，反映项目已大规模采用 AI 辅助开发流程。

## 5. 结合 README 的项目发展影响

README 强调 SGLang 是面向 LLM 与多模态模型的快速推理引擎。这批提交显示项目正沿三条主线发展：**一是深挖硬件极限**（NVLink copy engine、Blackwell/SM103/AMD 内核融合、CUDA Graph 架构优化）；**二是夯实量化生态**，让压缩格式在多平台上既快又正确；**三是扩张多模态与扩散模型版图**，同时通过 mem_cache 与 scheduler 重构提升核心代码可维护性。性能提交普遍附带严格基准与字节级校验（GSM8K 双跑、median of six loads），提升可信度并降低回归风险。这些工作共同强化了 SGLang 作为高性能、多硬件、全模态推理引擎的竞争地位，并为后续支撑 DeepSeek-V4.1、MiniMax、扩散模型等更复杂模型的大规模部署奠定了性能与稳定性基础。

## 详细提交记录

### [c39c230](https://github.com/sgl-project/sglang/commit/c39c230492361e73a0a77850ba0bbad8907b58dd)

- **作者**: vorapolsiloai
- **时间**: 2026-12-27T23:56:26Z
- **提交信息**: [Fix] [AMD] inkling2: Use num_layer_steps in the ROCm expert-order test (#62088)

### [e69ff80](https://github.com/sgl-project/sglang/commit/e69ff8041f97d607832ad63efb5d7f01dfd1c20b)

- **作者**: DarkSharpness
- **时间**: 2026-12-27T23:54:28Z
- **提交信息**: [CI] vlm: List test_qwen3_vl_large_image.py in main_package of _pr-test-detect-changes.yml (#62214)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [b03c3f0](https://github.com/sgl-project/sglang/commit/b03c3f0ed3b59ea064f2bbe5fadde40304a25d4d)

- **作者**: Chengze Fan
- **时间**: 2026-12-27T23:36:19Z
- **提交信息**: [Test] [AMD] quark: Match the gfx942 tile test to the W4A16 dispatch signature (#62117)

### [0b67bd8](https://github.com/sgl-project/sglang/commit/0b67bd88402b683536c08267abd378da46d01c51)

- **作者**: Chengze Fan
- **时间**: 2026-12-27T23:35:33Z
- **提交信息**: [Fix] [AMD] quick-reduce: Check peer layouts before exporting HIP handles (#62115)

### [db23cb2](https://github.com/sgl-project/sglang/commit/db23cb252c19806593468a468267a5479463cd28)

- **作者**: Chengze Fan
- **时间**: 2026-12-27T23:35:00Z
- **提交信息**: [Fix] diffusion: Apply the stage graph timeout on Python 3.10 (#62114)

### [340c81f](https://github.com/sgl-project/sglang/commit/340c81ff2c752e1646d7f42bbadc98bd6782feeb)

- **作者**: Chengze Fan
- **时间**: 2026-12-27T23:34:14Z
- **提交信息**: [Test] [AMD] diffusion: Limit ERNIE graph tests to NVIDIA Hopper (#62112)

### [1733892](https://github.com/sgl-project/sglang/commit/1733892fe65423e2709a18ae842477c1f0e78e30)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T23:08:33Z
- **提交信息**: [Refactor] scheduler: Flatten KV startup stages and rename `tree_cache_builder` (#62145)

### [6297337](https://github.com/sgl-project/sglang/commit/629733741f3434b38ef3deb4fbaf87f2d1577816)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T22:45:43Z
- **提交信息**: [Refactor] mem_cache: Split post-capture KV resize out of `kv_pool_setup` (#62144)

### [b12e564](https://github.com/sgl-project/sglang/commit/b12e564a58f3148edc671f78a926a1946b13e85a)

- **作者**: nvjullin
- **时间**: 2026-12-27T21:39:27Z
- **提交信息**: [Perf] pp: Send PP tensor messages over copy engines instead of NCCL (#56649)

A pipeline stage now sends its hidden states to the next one with copy engines
instead of an NCCL send / receive. An NCCL receive kernel posted early waits on
SMs while the stage's forward runs; the copy-engine path waits with stream memory
operations, so it holds none. The small sampled outputs stay on NCCL.

--pp-transport-backend auto, the default, selects it on a PD prefill server on
NVIDIA CUDA with attention TP size 1 when every pipeline rank reaches the others
over NVLink. Every other case stays on NCCL, --enable-memory-saver and
--enable-pd-role-switch included, and `nccl` turns it off. The server logs its
choice as "PP transport: ...".

Each rank reserves a staging buffer the size of the largest prefill chunk's stage
message before the KV cache is sized: 0.6% (Qwen4) to 0.8% (GLM-5.3) fewer KV
tokens.

Prefill throughput against main's default on GB300, median of six loads over two
boots each: GLM-5.3 +0.4% at 16K and +2.2% at 110K prompts; Qwen4 +0.5% at 16K,
no slowdown at 4K. GSM8K stays within 2 of 200 questions of NCCL. Speed was
measured on GB300 only; auto also selects the copy engine on other NVLink GPUs.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [91077d1](https://github.com/sgl-project/sglang/commit/91077d19bd4c1bfe7afce2a3df6984d34ac2eb5b)

- **作者**: Ma1oneZhang
- **时间**: 2026-12-27T20:30:28Z
- **提交信息**: [Fix] glm5_next: fix compressed-tensors ignore mapping and shared-experts fusion gate (#53086)

RedHatAI/GLM-5.3-Flash-NVFP4 (compressed-tensors, mixed precision) now serves on
CUDA.

The checkpoint's ignore list names f_a_proj / f_b_proj under `.forget_gate.`, and
that mapping only applied on NPU, so startup failed. It now applies on every
platform. The CUDA fusion gate also reads can_fuse_shared_expert(), as the other
MoE models do, so shared experts kept at a higher precision are no longer fused
into the quantized routed-expert path, which dropped their weights and produced
garbage output.

GSM8K on that checkpoint, 200 questions, two runs: 175 and 182.

Fixes #53085

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [2bbf9d0](https://github.com/sgl-project/sglang/commit/2bbf9d09163367f91fe5bd6786093f71871f2f84)

- **作者**: Benjamin Truong
- **时间**: 2026-12-27T20:14:14Z
- **提交信息**: [Fix] moe: Apply routed_scaling_factor once under KT and on NVFP4/MXFP4 paths that skipped it (#54309)

KTEPWrapperMethod now scales the CPU experts' sum by routed_scaling_factor unless
top-k already folded it, so the factor is applied once under KT and models need
no KT special case.

Paths that never applied the factor, with or without KT, now fold it into top-k:
compressed-tensors NVFP4 on FlashInfer CUTLASS, Mxfp4MoEMethod on
flashinfer_mxfp4 (SM90/SM120), and GGUFMoEMethod. The non-CUDA multiplies in
MiniCPM5 and GLM-4 Lite check the fold flag, as GLM-4 does. HashTopK accepts the
fold with fused shared experts.

GSM8K on RedHatAI/GLM-5.3-Flash-NVFP4, 200 questions, two runs each, both sides
with #53086 applied: 99 and 104 before, 176 and 177 after.

Not covered: KT, GGUF and MiniCPM5 were not run end to end, and nothing ran on
MUSA hardware. MXFP4 on SM100 with in-kernel routing stays unscaled, as before;
that kernel call also fixes the routing method.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [bc47ea1](https://github.com/sgl-project/sglang/commit/bc47ea1aa125e400342095b3cf0e6f550b9614f2)

- **作者**: Johnson
- **时间**: 2026-12-27T16:47:41Z
- **提交信息**: [Fix] [NVIDIA] quant: Use FlashInfer CUTLASS for Blackwell block-FP8 GEMMs where TRT-LLM fails or is slow (#55703)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>

### [699b344](https://github.com/sgl-project/sglang/commit/699b344fc796b024ac3a96d2e6a167d23645d96d)

- **作者**: Michael
- **时间**: 2026-12-27T14:11:24Z
- **提交信息**: [Test] [AMD] gemm: Compare the gfx942 FP8 block-scale kernel with the CK GEMM (#61974)

### [54dca9f](https://github.com/sgl-project/sglang/commit/54dca9fe5f52789ab43abc731a20c0f8a23e3b0c)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T14:07:33Z
- **提交信息**: [Perf] diffusion/ulysses: Pipeline variable-length seq_lens over copy-engine IPC and add 6-group auto plan (#61606)

### [b961483](https://github.com/sgl-project/sglang/commit/b961483ad1119c28e42286d526ab5b724104b208)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T14:07:16Z
- **提交信息**: [Perf] kernels: Fuse tanh-GeGLU and NVFP4 input quantization for Gemma 3/4 dense MLP (#61066)

### [ea47c52](https://github.com/sgl-project/sglang/commit/ea47c522827b49a938ba2bd3ec9f5387fcccf746)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T14:06:58Z
- **提交信息**: [Perf] batch-invariant: Fuse strided input read and post-rounding BF16 bias add in small-K GEMM (#61105)

### [fa54fee](https://github.com/sgl-project/sglang/commit/fa54feead9b734c70ba9a9fedfbf9af005ad1b79)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T14:06:41Z
- **提交信息**: [Perf] [SM103] diffusion: Accelerate the SANA-Video exact path on SM103 (#61751)

### [1a0049a](https://github.com/sgl-project/sglang/commit/1a0049a2ae08626302a22919f1f6b76f6b8706b6)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T14:06:24Z
- **提交信息**: [Perf] diffusion: Fuse FA4 ring attention output and LSE updates on Blackwell (#61727)

### [04dcad8](https://github.com/sgl-project/sglang/commit/04dcad83d5a24cf8c04949113a1478e7615f0e43)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T14:06:07Z
- **提交信息**: [Perf] qwen3-vl: Reduce vision scratch memory for large images (#61739)

### [e8eaadc](https://github.com/sgl-project/sglang/commit/e8eaadcaf86c593f795da0a24a961994d07f46bd)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T14:05:52Z
- **提交信息**: [Perf] diffusion: Fuse MiniMax-H3 SwiGLU with per-token NVFP4 quantization (#61734)

### [861cbab](https://github.com/sgl-project/sglang/commit/861cbabe11d5d1a9a9864525ccb459808d7b49b7)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T14:05:32Z
- **提交信息**: [Perf] [NVIDIA] moe: Add NVIDIA GB300 block-FP8 Triton 3.9.0 MoE configs (E=256, N=512) (#61766)

### [72f7dd1](https://github.com/sgl-project/sglang/commit/72f7dd19de9962ffbfeea8e6f27b1d063d9df26c)

- **作者**: Ma Mingfei
- **时间**: 2026-12-27T13:40:53Z
- **提交信息**: [Perf] [CPU] gemm_int4: Optimize INT4 W4A8 Dense GEMM (int4_scaled_mm_cpu) for prefill and decode (#62121)

### [d102711](https://github.com/sgl-project/sglang/commit/d10271148bde617b9a9d863ce60238702c07ff6b)

- **作者**: Mick
- **时间**: 2026-12-27T13:26:17Z
- **提交信息**: [CI] flashinfer: Restore missing TVM-FFI headers in the shared JIT cache (#58173)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [ab3324c](https://github.com/sgl-project/sglang/commit/ab3324c8de2acdbcec033403e97830a899a03c28)

- **作者**: Junlin Wu
- **时间**: 2026-12-27T13:24:59Z
- **提交信息**: [Feat] diffusion/loader: Quantize online weights on logical parameter completion (#55912)

### [283b26c](https://github.com/sgl-project/sglang/commit/283b26ca2913e68db7fea39c20ffadd7d571f746)

- **作者**: dengyx21
- **时间**: 2026-12-27T12:11:49Z
- **提交信息**: [Feat] sglang-processor: Drop obsolete dynamo-renderer guards and unlock 18 parity cases (#62091)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [dfecde0](https://github.com/sgl-project/sglang/commit/dfecde0ace66c6ef9d8b92f5b374b92c538ca69c)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T11:30:51Z
- **提交信息**: [Refactor] mem_cache: Move KV setup out of `ModelRunner` to `KVCacheBuilder` (#62109)

### [486d0b4](https://github.com/sgl-project/sglang/commit/486d0b45cd6ce635bb70a881a9c82084e93ccb0d)

- **作者**: zanes-ops
- **时间**: 2026-12-27T10:38:17Z
- **提交信息**: [Perf] weight_cache: Honor the worker P2P check policy during daemon startup (#62092)

Co-authored-by: Codex <codex@localhost>

### [e418809](https://github.com/sgl-project/sglang/commit/e418809382b6f952d713c2d7c282e764578889ac)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-27T10:30:11Z
- **提交信息**: [CI] permissions: Grant phphlio1 CI permissions (#60617)

Co-authored-by: Khoa Pham <khoa.pham@radixark.ai>

### [22a4d92](https://github.com/sgl-project/sglang/commit/22a4d92580d9542db8469c8895b9218d6dc0de2f)

- **作者**: dengyx21
- **时间**: 2026-12-27T10:15:47Z
- **提交信息**: [Feat] sglang-processor: Add case-sensitive HF Jinja thinking-default AST detection (#59021)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [2eb41d5](https://github.com/sgl-project/sglang/commit/2eb41d5c2dac1334d0069b7b1050a20cc421f9bf)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T09:42:47Z
- **提交信息**: [Perf] diffusion: Account for FP8 safetensors dtypes in auto-residency sizing (#61609)

### [7b9c0e7](https://github.com/sgl-project/sglang/commit/7b9c0e7ba3de5f1f77d0155c5c2517fe27f8ddfa)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T09:42:20Z
- **提交信息**: [Perf] diffusion/vae: Align ParallelTiledVAE tiled/patch decode with _VAE_DECODE group (1.95x decode, 100% byte-exact) (#61660)

### [e4e48ba](https://github.com/sgl-project/sglang/commit/e4e48ba12ead54ad00be4862816d2a9ed3956f93)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T09:41:21Z
- **提交信息**: [Perf] diffusion: keep components GPU-resident in auto mode for online quantization (#61774)

### [4b15537](https://github.com/sgl-project/sglang/commit/4b15537a615cf0a3d87fcb5f33393142081f85e5)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T09:40:49Z
- **提交信息**: [Perf] diffusion: Batch MiniMax-H3 4K image tiles and parallelize stored PNG checksums (#61750)

### [8ff6a7c](https://github.com/sgl-project/sglang/commit/8ff6a7cc5b869e0e805f65c40a49ccc01a5a2cfa)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T09:40:32Z
- **提交信息**: [Perf] diffusion/qwen-image: Pack ModelOpt NVFP4 QKV projections with zero-copy strided varlen pack (#61578)

### [dbdfcfe](https://github.com/sgl-project/sglang/commit/dbdfcfec9632af1610d0fa526092790b0c000553)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T09:39:41Z
- **提交信息**: [Refactor] mem_cache: Reuse PPSyncSendWindow in UnifiedRadixCache (#62123)

### [05de8d7](https://github.com/sgl-project/sglang/commit/05de8d791e7003f5f82592558d93defe93814a5e)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T09:26:57Z
- **提交信息**: [Refactor] mem_cache: Move draft pools to `HiCacheDraftPlan`; unify retraction (#61990)

### [c19eb5a](https://github.com/sgl-project/sglang/commit/c19eb5a94c714e12f3701f3986c339a50231a3ed)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T09:23:32Z
- **提交信息**: [Refactor] server: Remove the deprecated `/get_*_info` HTTP endpoints (#62110)

### [011d112](https://github.com/sgl-project/sglang/commit/011d11295d677221221455cc8cf9fca9b03f7047)

- **作者**: Chunan Zeng
- **时间**: 2026-12-27T09:17:56Z
- **提交信息**: [Fix] dsv4: Import late-layer tail helpers directly to fix lint (#62111)

### [b39ad82](https://github.com/sgl-project/sglang/commit/b39ad8204138c29cbcc60678799049c604642c59)

- **作者**: Aarne Talman
- **时间**: 2026-12-27T09:06:39Z
- **提交信息**: [Test] [AMD] deterministic: Check AITER paged decode batch invariance on gfx950 (#46790)

### [399cf01](https://github.com/sgl-project/sglang/commit/399cf01aa2bb486ea9d051e5d4f9aad699807075)

- **作者**: Bingxu Chen
- **时间**: 2026-12-27T09:00:43Z
- **提交信息**: [Test] [AMD] wan: Compute the FP8 QKV fusion test GEMMs in float64 (#61507)

Co-authored-by: bingxche <195740905+bingxche@users.noreply.github.com>

### [5e1cb8e](https://github.com/sgl-project/sglang/commit/5e1cb8ec6a6d069745cb3f706c5a3ca58c5b57ee)

- **作者**: Wei-Cheng (Wayne) Chiu
- **时间**: 2026-12-27T08:54:27Z
- **提交信息**: [Fix] [NVIDIA] nvfp4: Pad gated MoE shards to a multiple of 64 for Marlin (#52795)

Signed-off-by: WEI CHENG CHIU <waynehacking8@gmail.com>
Co-authored-by: BBuf <1182563586@qq.com>

### [b6a8035](https://github.com/sgl-project/sglang/commit/b6a8035297249069fcf7840ca3ef769dc1059c6e)

- **作者**: Butterfingrz
- **时间**: 2026-12-27T08:53:12Z
- **提交信息**: [Perf] [SM120] diffusion: Route static per-tensor FP8 linears via direct FlashInfer bmm_fp8 dispatch (#60979)

Signed-off-by: 13524387014@163.com
Co-authored-by: Butterfingrz <13524387014>
Co-authored-by: BBuf <1182563586@qq.com>

### [ee997ee](https://github.com/sgl-project/sglang/commit/ee997eeec2aa26aaa5b78cfc53f910c25967730f)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T08:36:03Z
- **提交信息**: [Fix] scheduler: Support graceful shutdown in PP event loops (#62082)

### [41fef80](https://github.com/sgl-project/sglang/commit/41fef804426dff5190b361ebb41a7deb5ec7844b)

- **作者**: Butterfingrz
- **时间**: 2026-12-27T08:17:55Z
- **提交信息**: [Fix] diffusion/quantization: Preserve per-shard FP8 weight scales in ModelOptFp8LinearMethod (#60916)

Signed-off-by: 13524387014@163.com
Co-authored-by: Butterfingrz <13524387014>

### [a12d15e](https://github.com/sgl-project/sglang/commit/a12d15efb3f92e80dc48ce1a02dfb0acbada4500)

- **作者**: Shunkangz
- **时间**: 2026-12-27T08:01:15Z
- **提交信息**: [Test] SuperNodeL1: Add supernode l1 sharing test (#61890)

### [dce7d11](https://github.com/sgl-project/sglang/commit/dce7d11ff7638b62551a0adc62c8622ad0344a51)

- **作者**: Jensen
- **时间**: 2026-12-27T07:52:42Z
- **提交信息**: [Perf] [NPU] attention: Overlap DeepSeek V4.1 attention preparation during target verification (#59149)

### [0e7df02](https://github.com/sgl-project/sglang/commit/0e7df02227af0cd1f54427ddbb4583a6178f6bc1)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-27T07:52:33Z
- **提交信息**: [Perf] DSA: shard TRT-LLM sparse prefill queries across attention ranks for Mistral Large 4 (#59285)

Signed-off-by: vincentzed <207368749+vincentzed@users.noreply.github.com>

### [36dba79](https://github.com/sgl-project/sglang/commit/36dba794f39c9c0173e6b41d17781f0acb7fdefb)

- **作者**: yzk1989
- **时间**: 2026-12-27T07:52:26Z
- **提交信息**: [Perf] kda: Fuse QKV preparation and QK L2 normalization (#45992)

### [223f124](https://github.com/sgl-project/sglang/commit/223f124b028f816962749fadfe6823630be14118)

- **作者**: Noridom1
- **时间**: 2026-12-27T07:52:19Z
- **提交信息**: [Fix] flashattention: Resolve window KV pool for frozen-KV MTP draft (illegal memory access on Gemma-4) (#48594)

Signed-off-by: Noridom1 <phucnlt2@greennode.ai>
Co-authored-by: Noridom1 <noreply@github.com>

### [82e470d](https://github.com/sgl-project/sglang/commit/82e470d86b5d05441c5c47c081a7021ad7d39870)

- **作者**: colman08
- **时间**: 2026-12-27T07:52:13Z
- **提交信息**: [Fix] mamba: Zero padded output rows in Triton causal_conv1d kernels (#60557)

Co-authored-by: colman08 <365821916+colman08@users.noreply.github.com>

### [8aa5393](https://github.com/sgl-project/sglang/commit/8aa53939c8c4e451a6083bef5938231cfb837ee1)

- **作者**: Yizhi
- **时间**: 2026-12-27T07:52:06Z
- **提交信息**: [Fix] qsa: Guard empty and all-masked tiles from NaN in Triton sparse GQA (#56346)

Co-authored-by: Yizhi <11884509+taoyizhi68@users.noreply.github.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [17943f8](https://github.com/sgl-project/sglang/commit/17943f81a684720e64695ee8d278388cdd07da95)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T07:52:02Z
- **提交信息**: [Refactor] scheduler: Extract MultimodalRequestProcessor from request receiver (#61976)

### [6ed5f55](https://github.com/sgl-project/sglang/commit/6ed5f55907b7e8f5b23b4623056c5b52935a55e7)

- **作者**: Wei-Cheng (Wayne) Chiu
- **时间**: 2026-12-27T07:51:59Z
- **提交信息**: [Fix] [NVIDIA] modelopt-nvfp4: Keep w3's global scale on FlashInfer CUTLASS and CuTe DSL (#52796)

Signed-off-by: WEI CHENG CHIU <waynehacking8@gmail.com>

### [de4a40a](https://github.com/sgl-project/sglang/commit/de4a40aa1e373b90f2f9b03a02816d43a1f6a5f5)

- **作者**: Dan Jiang
- **时间**: 2026-12-27T07:51:53Z
- **提交信息**: [Fix] [NVIDIA] gdn: Run the bf16-state FlashInfer MTP verify on SM90 bf16 pools (#55411)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e10de41](https://github.com/sgl-project/sglang/commit/e10de41f2db93c3d571962c32c1b7d89ca8604e8)

- **作者**: 王金旭
- **时间**: 2026-12-27T07:51:46Z
- **提交信息**: [Perf] kernel: Pack multiple rows per CTA in silu_mul_clamp_kernel for small out_dim (#53011)

### [dcf9365](https://github.com/sgl-project/sglang/commit/dcf9365f0ba1939e608f68c946b4863dde52aad3)

- **作者**: Ziyang Zhao
- **时间**: 2026-12-27T07:51:38Z
- **提交信息**: [Fix] moe: Validate hidden size and layout in the zero-expert identity kernel (#56646)

### [c71f7a0](https://github.com/sgl-project/sglang/commit/c71f7a0af9399039a245c3263be7901bcfc8ca30)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-27T07:51:29Z
- **提交信息**: [Feat] speculative: Accept optional caller-supplied uniform samples and target probs in AcceptSampling (#57503)

### [65af15c](https://github.com/sgl-project/sglang/commit/65af15c8608c52ba72ceeb9cfb2e590bd038a98f)

- **作者**: Ma Mingfei
- **时间**: 2026-12-27T06:57:15Z
- **提交信息**: [Perf] [CPU] flash-attn: Optimize AMX flash_attn_varlen_func (3.30x geomean) and align FA2/FA3 API (#61366)

### [d8ee227](https://github.com/sgl-project/sglang/commit/d8ee227bddec9147f3b52253c59439686012906a)

- **作者**: Mick
- **时间**: 2026-12-27T06:56:53Z
- **提交信息**: [Fix] [AMD] diffusion: Guard NVIDIA CUDA-only diffusion unit tests on ROCm (#61595)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4d0ac22](https://github.com/sgl-project/sglang/commit/4d0ac2222839a5f60eb1f14f326eab0acf1e4d20)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T06:33:36Z
- **提交信息**: [Perf] [SM103] kernels: Use bit-exact BV=4 tiling for Triton GDN verify on B300 (#61140)

### [4576145](https://github.com/sgl-project/sglang/commit/4576145f83c2eaac25a4e361683a567b3225f4df)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T06:33:14Z
- **提交信息**: [Perf] diffusion: Capture dense Z-Image cuDNN attention in one CUDA graph on SM103 (#61726)

### [38d206d](https://github.com/sgl-project/sglang/commit/38d206d4f8d38387b89974829a8e605aba9f07b9)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T06:32:31Z
- **提交信息**: [Perf] diffusion: Use two-CTA FA4 for packed MiniMax-H3 image graphs on SM103 (#61765)

### [874a6bc](https://github.com/sgl-project/sglang/commit/874a6bcfc7429366374848872b727a22d9b03d9e)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T06:31:23Z
- **提交信息**: [Perf] diffusion/quant: Eliminate redundant output copy on single-shard bitsandbytes 4-bit linear (#61685)

### [7277adc](https://github.com/sgl-project/sglang/commit/7277adc2ff86e0577d19f1616fae27d2eedc392b)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-27T06:23:19Z
- **提交信息**: [Perf] diffusion: Capture dense Anima and FLUX.2 cuDNN attention on SM103 (#61754)

Signed-off-by: BBuf <1182563586@qq.com>

### [7d89c9b](https://github.com/sgl-project/sglang/commit/7d89c9bc2eeda4c31b578d7cc5852c4d85b09716)

- **作者**: zanes-ops
- **时间**: 2026-12-27T05:56:13Z
- **提交信息**: [Feat] weight_cache: Rebuild allowlisted NamedTuples and share process-local scratch storage (#53729)

Signed-off-by: Zane <zanes@nvidia.com>
Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>

### [4e180b2](https://github.com/sgl-project/sglang/commit/4e180b29227a69e9a267ad96b4b31b4dc46e0b11)

- **作者**: vorapolsiloai
- **时间**: 2026-12-27T05:45:58Z
- **提交信息**: [Perf] [AMD] inkling2: Deepen the long-KV verify attention load pipeline on gfx950 (#59339)

Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [8747c81](https://github.com/sgl-project/sglang/commit/8747c81ba9e76911403f2a36b4884d7cbc5e3e94)

- **作者**: Shunkangz
- **时间**: 2026-12-27T05:14:18Z
- **提交信息**: [Feat] hicache: Support the page-unified layout in direct linkers (#39815)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [7bd6e41](https://github.com/sgl-project/sglang/commit/7bd6e41f5159172b98731d652110aee32ccfb879)

- **作者**: Jermaine Hua
- **时间**: 2026-12-27T04:37:47Z
- **提交信息**: [Fix] function_call: Preserve trailing text after Llama 3.2 tool calls (#55091)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [f35b48d](https://github.com/sgl-project/sglang/commit/f35b48d5f98b9e366157c08c569b3a116922eca2)

- **作者**: Banruo Liu
- **时间**: 2026-12-27T03:31:35Z
- **提交信息**: [Fix] pd: Make NIXL transfers synchronous like Mooncake (#61363)

Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: GPT-6.3 Astra <codex@openai.com>

### [6e20a59](https://github.com/sgl-project/sglang/commit/6e20a5956ed2de8900547baac0fa1e2b362f4448)

- **作者**: Tianle Wang
- **时间**: 2026-12-27T03:15:00Z
- **提交信息**: [Perf] [AMD] minimax: Speed up index scoring and capture the DSpark draft graph on gfx942 (#59596)

### [2408b70](https://github.com/sgl-project/sglang/commit/2408b7048b956db744636317e407a4885259976f)

- **作者**: Tianle Wang
- **时间**: 2026-12-27T03:13:19Z
- **提交信息**: [Perf] [AMD] quark: Run gfx942 W4A16 MoE batches of up to 64 rows in a FlyDSL kernel (#59788)

### [3c85c70](https://github.com/sgl-project/sglang/commit/3c85c707d12bf072af337a42e319af438ec2b9ce)

- **作者**: chuyeh
- **时间**: 2026-12-27T03:06:02Z
- **提交信息**: [Perf] [AMD] gdn: Speed up Qwen3.8-Flash-Next GDN prefill kernels on MI355X (#38806)

Co-authored-by: chuyeh <chuyeh@users.noreply.github.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: jacky.cheng <yichiche@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [17ca050](https://github.com/sgl-project/sglang/commit/17ca05074e16ab2540d00dc42689120f82128a2a)

- **作者**: vorapolsiloai
- **时间**: 2026-12-27T02:17:29Z
- **提交信息**: [Perf] [AMD] inkling2: Balance long-KV verify attention on gfx950 (#58953)

Co-authored-by: HAI <hixiao@gmail.com>

### [09cf032](https://github.com/sgl-project/sglang/commit/09cf032f9e61f704c4691f90bcb16c27112e2472)

- **作者**: Mick
- **时间**: 2026-12-27T01:44:51Z
- **提交信息**: [Fix] test: Use encode_ipc_fields/decode_ipc_fields in test_paired_shm_cache (#61991)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [2723d52](https://github.com/sgl-project/sglang/commit/2723d52ae70610ab650f32620bcddf3a088fb090)

- **作者**: sahirema
- **时间**: 2026-12-27T01:20:33Z
- **提交信息**: [Perf] [AMD] inkling2: Run NVFP4 and MXFP8 experts on AITER's fused MoE, with a fused decode front (#55901)

Signed-off-by: sahirema <santosh.hiremath@amd.com>
Signed-off-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: Nico Holmberg <Nico.Holmberg@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [a890235](https://github.com/sgl-project/sglang/commit/a8902353cbb2f6ffd3b2caf42753df9e4fa89ac1)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-27T01:07:41Z
- **提交信息**: [Perf] [AMD] quark: Build the W4A16 MoE expert routing in one Triton kernel (#56348)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [7bd9373](https://github.com/sgl-project/sglang/commit/7bd937310db55772332e1703d92ce068a698401e)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T01:00:44Z
- **提交信息**: [Refactor] model_executor: Derive CUDA graph usage from live graph runners (#61951)

### [5436378](https://github.com/sgl-project/sglang/commit/5436378d63753911fea870213d49dbe41e078cf4)

- **作者**: David Xu
- **时间**: 2026-12-27T00:51:31Z
- **提交信息**: [Perf] deepseek-v4.1: Enable --mm-enable-dp-encoder for data-parallel image encoding (#60534)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [5529ae6](https://github.com/sgl-project/sglang/commit/5529ae6b164522aff273e41c064a53b1aa9d9095)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-27T00:49:51Z
- **提交信息**: [Perf] scheduler: Carry leader monotonic clock in RequestReceiver headers (#61966)

### [516f22d](https://github.com/sgl-project/sglang/commit/516f22d182dc6613efe934c4b558fd1a9176f5e6)

- **作者**: chenxb002
- **时间**: 2026-12-27T00:38:57Z
- **提交信息**: [Feat] [MLU] moe: Add runner and all-to-all backends (#61552)

Co-authored-by: Rocky <zhengrockman@gmail.com>

### [a9e478c](https://github.com/sgl-project/sglang/commit/a9e478cfa3f2fb887f58c5f55ce6fc3f5e6c5af2)

- **作者**: hachimitu-6221
- **时间**: 2026-12-27T00:38:50Z
- **提交信息**: [Fix] cli: Honor model_path from --config in generate dispatch (#59355)

Co-authored-by: hachimitu-6221 <245833544+hachimitu-6221@users.noreply.github.com>

### [2c2d6ca](https://github.com/sgl-project/sglang/commit/2c2d6caaa3006e6703c457cc0c9a2ae41edb2f46)

- **作者**: torpedo_leaf
- **时间**: 2026-12-27T00:37:47Z
- **提交信息**: [Fix] kda: Guard FlashInfer and tree/NGRAM verify under ReplaySSM spec (#58389)

Co-authored-by: Gemini 4 Neon (High) <google@noreply.invalid>
Co-authored-by: GPT-6.3 Astra <noreply@openai.com>

### [2e1b9a3](https://github.com/sgl-project/sglang/commit/2e1b9a32288a73be94e38a94e1fe94ceabe45132)

- **作者**: Yunwei Li
- **时间**: 2026-12-27T00:37:34Z
- **提交信息**: [Fix] attention: Let torch_native and flex_attention start on CUDA GPUs (#55690)

Signed-off-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>
Co-authored-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [8e6f9b5](https://github.com/sgl-project/sglang/commit/8e6f9b51457203201c903acd9afcfd4878b6252d)

- **作者**: Bishwo Adhikari
- **时间**: 2026-12-27T00:31:05Z
- **提交信息**: [Fix] [AMD] minimax: Enable plain TP8 for MiniMax-M3.1 Quark export (#54126)

Signed-off-by: Bishwo Adhikari <bishwo.adhikari@amd.com>

### [efbefa0](https://github.com/sgl-project/sglang/commit/efbefa05fd7235ec763ef7da017abf8da6ee70ab)

- **作者**: dorado269
- **时间**: 2026-12-27T00:28:38Z
- **提交信息**: [Perf] [AMD] dsa: Opt-in single-pass Triton top-k for long-context decode rows (#47872)

Signed-off-by: yihou <yihou@amd.com>
Co-authored-by: Kevin Mi <mikevin920@yahoo.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [00e4396](https://github.com/sgl-project/sglang/commit/00e43967c6ea4ea811ba8b19e7ca332c7e75474d)

- **作者**: dorado269
- **时间**: 2026-12-27T00:21:16Z
- **提交信息**: [Perf] [AMD] dsa: Faster gfx950 fused indexer logits and top-k for MTP verify rows (#47276)

Signed-off-by: yihou <yihou@amd.com>

### [0e83d62](https://github.com/sgl-project/sglang/commit/0e83d62976cfe841557e1ee336405fb1f810436f)

- **作者**: Mick
- **时间**: 2026-12-27T00:20:01Z
- **提交信息**: [Refactor] VLM: Remove PickleWrapper from scheduler MessagePack IPC (#59215)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [3adbb53](https://github.com/sgl-project/sglang/commit/3adbb5313ce3e264f271a803cadb40e8d80be1d2)

- **作者**: Mick
- **时间**: 2026-12-27T00:18:55Z
- **提交信息**: [Chore] diffusion: Retire three deprecated no-op CLI flags (#61320)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [06fff34](https://github.com/sgl-project/sglang/commit/06fff34d19daa9939f8b117b86a6d71448892ac3)

- **作者**: dengyx21
- **时间**: 2026-12-27T00:17:17Z
- **提交信息**: [Fix] sglang-processor: Guard split_continuation and promote reasoning alias across model Jinja renderers (#59024)

### [9f995fd](https://github.com/sgl-project/sglang/commit/9f995fd902b2cd48a345bed85b832e145259c9e4)

- **作者**: Jin Xu
- **时间**: 2026-12-27T00:15:43Z
- **提交信息**: [Fix] nano_nemotron_vl: Batch audio requests with different frame counts (#61138)

Signed-off-by: Jin Xu <jinx@nvidia.com>
Signed-off-by: Jin Xu <11371678+imxj@users.noreply.github.com>
Co-authored-by: Jin Xu <11371678+imxj@users.noreply.github.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>
Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [27d4cdf](https://github.com/sgl-project/sglang/commit/27d4cdf427def69c9c51be0fc0970a1596510a3b)

- **作者**: Mick
- **时间**: 2026-12-27T00:13:18Z
- **提交信息**: [Fix] VLM: Bound VLM dynamic VRAM growth under high concurrency (#61148)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [9b8a34e](https://github.com/sgl-project/sglang/commit/9b8a34ea3b8ec78f2e2ea22e98c2ce869027f9ac)

- **作者**: jarvaini
- **时间**: 2026-12-27T00:08:00Z
- **提交信息**: [Perf] [AMD] kimi-k3.1: Enable top-k v2 by default on HIP (#57950)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: HAI <hixiao@gmail.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-28
**监控日期**: 2026-12-27
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1327
- **最后更新**: 2026-12-28T02:04:44Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-28
**监控日期**: 2026-12-27
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99722
- **最后更新**: 2026-12-28T02:01:36Z

## 提交统计

- **昨日提交总数**: 16
- **提交者数量**: 13
- **主要提交者**: Sidhardh S, Raghav Sharma, Jonny Li

## AI分析总结

# vLLM 昨日提交分析（第 1/1 批，共 16 条）

## 1. 主要更新类型

- **性能优化**：约 4 条，集中在 AuxOutput 序列化、Model Runner V2 等热点路径。
- **Bug 修复**：约 7 条，覆盖注意力后端、流式前端、Pooling、多模态、KV Offload 等。
- **功能新增**：约 3 条，包括 per-layer 并行组、辅助输出采集窗口、跨并行策略预填充。
- **构建/CI/工程化**：约 2 条，涉及 kernel 版本升级与 Intel E2E 测试跳过。

## 2. 关键变更点与项目方向的关系

- **并行策略精细化**：新增 per-layer 的 TP/PCP/DCP 并行组配置，配合 MoRIIO 跨 TP1→TP8+DCP8 的写入路径，延续 vLLM "支持多样化分布式部署" 的核心方向，降低大规模部署的配置门槛。
- **辅助输出（AuxOutput）体系完善**：并行化大写入序列化、按精确副本大小打包读 MR、新增 per-request 采集窗口。这是一条完整的功能线，表明项目正在把隐藏层/辅助输出采集从实验特性推向生产可用，服务于评测、投机解码等场景。
- **前端与流式体验对齐**：流式恢复提示与调度器对齐、Rust 前端日志匹配 Python 版本，体现对 API 一致性和多前端（Python/Rust）统一的重视。

## 3. 对项目的影响和潜在意义

- 性能类提交直接减少序列化与写刷开销，有助于降低长上下文、高并发场景的时延。
- 一批 bugfix（FlashInfer fp8 KV 回退、Dots3 前向崩溃、mkldnn 全局状态污染）提升了关键后端的稳定性，减少用户升级时的回归风险。
- KV Offload 在抢占恢复后保留解码检查点、批次不变性（batch invariant）的修正，强化了正确性保证，对可复现性和弹性推理有重要意义。

## 4. 值得关注的技术点

- **多 AI 协作开发常态化**：多数提交由 Claude、Codex、Grok 等 AI 代理共同署名，反映 vLLM 已大规模采用 AI 辅助编程流程。
- **VLLM_BATCH_INVARIANT 环境变量**：embedding 归一化的批次不变性修复，说明项目在为确定性执行提供正式支持。
- **MR（Memory Region）所有权与槽位管理**：AuxOutput 相关修复涉及底层共享内存管理，是分布式 KV/输出传输的实现细节，值得深入 review。
- **humming-kernels 升级到 0.1.22**：kernel 层独立演进，与 vLLM 主体解耦。

## 5. 基于 README 背景对项目发展的影响

README 明确 vLLM 的目标是 "Easy, fast, and cheap LLM serving for everyone"（人人可用的简单、快速、低成本 LLM 服务）。本批提交从三个维度呼应这一愿景：**Easy** —— 前端日志统一、流式行为对齐、并行配置灵活化降低使用门槛；**Fast** —— 序列化并行化、免操作写刷跳过等持续微优化；**cheap/correct** —— 大量稳定性修复和批次不变性保障，减少生产事故成本。辅助输出采集窗口与跨并行写入能力则为高级用例（评测、投机解码、异构部署）铺路，表明 vLLM 在稳固核心服务能力的同时，正向更复杂的生产工作负载扩展。

总体而言，这批提交体现了项目进入"精细化打磨"阶段：功能主线（AuxOutput、灵活并行）持续推进，同时以密集的 bugfix 和性能微调巩固"快速可靠"的口碑，与项目长期定位高度一致。

## 详细提交记录

### [cfafcf1](https://github.com/vllm-project/vllm/commit/cfafcf14164b6e54868c8fe9164c90e72509705d)

- **作者**: Misha Goin
- **时间**: 2026-12-27T23:57:08Z
- **提交信息**: [Build] Bump humming-kernels to 0.1.22 (#77648)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [96f243f](https://github.com/vllm-project/vllm/commit/96f243f7f58e699c4436ebfd12fb717364585951)

- **作者**: Lucas Wilkinson
- **时间**: 2026-12-27T22:03:27Z
- **提交信息**: [Core] Add parallelism groups for per-layer TP, PCP and DCP sizes (#71466)

Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [b0179fb](https://github.com/vllm-project/vllm/commit/b0179fb8760c6740c312e9069b8b45794bb1ce70)

- **作者**: Lucas Wilkinson
- **时间**: 2026-12-27T21:02:21Z
- **提交信息**: [Bugfix][Model] Fix Dots3 NOTE crash on every forward pass (#78311)

### [15ed2a4](https://github.com/vllm-project/vllm/commit/15ed2a49b51113cbb94e5f10b1c2ad35ef31a034)

- **作者**: Raghav Sharma
- **时间**: 2026-12-27T15:38:06Z
- **提交信息**: [Bugfix][Frontend] Keep resumed streaming prompts aligned with the scheduler (#76094)

Signed-off-by: Raghav Sharma <45533330+raghav103@users.noreply.github.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Grok 4.7 <noreply@x.ai>
Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [27ea8d3](https://github.com/vllm-project/vllm/commit/27ea8d3607910e4b88ee8e4b5d604dfd9c234d9e)

- **作者**: Jeremiah Hu
- **时间**: 2026-12-27T14:38:11Z
- **提交信息**: [Bugfix][Attention] Fall back to native FlashInfer decode for an fp8_e5m2 KV cache (#71013)

Signed-off-by: Jeremiah-HL <1963569247@qq.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [1b8931f](https://github.com/vllm-project/vllm/commit/1b8931f42b9eee8724353b63d6f236df15248129)

- **作者**: aoshen02
- **时间**: 2026-12-27T14:14:39Z
- **提交信息**: [Perf][AuxOutput] Parallelize large write serialization and fix MR slot ownership (#78176)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [a2e99a6](https://github.com/vllm-project/vllm/commit/a2e99a6467ae81a30dfd50f7980245d4ec022a79)

- **作者**: Sidhardh S
- **时间**: 2026-12-27T14:04:26Z
- **提交信息**: [Bugfix][Pooling] Make embedding normalization batch invariant under VLLM_BATCH_INVARIANT (#72091)

Signed-off-by: Sidhardh S <sidhardh215@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [31c70da](https://github.com/vllm-project/vllm/commit/31c70dae27ac50a665637b86f00c3c3f14529679)

- **作者**: Jonny Li
- **时间**: 2026-12-27T13:44:07Z
- **提交信息**: [Bugfix][Multimodal] Stop disabling process-global mkldnn in resample_audio_torchaudio (#74808)

Signed-off-by: Jiehong Li <jonny.li@cohere.com>
Signed-off-by: Isotr0py <2037008807@qq.com>
Co-authored-by: North Code <noreply@cohere.com>
Co-authored-by: Isotr0py <2037008807@qq.com>

### [4f8e11f](https://github.com/vllm-project/vllm/commit/4f8e11f011db240f35d09487fb83563682c4a9e9)

- **作者**: vx120
- **时间**: 2026-12-27T13:34:04Z
- **提交信息**: [Feature] Add per-request auxiliary output collection windows (#57736)

Signed-off-by: vx120 <57470515+vx120@users.noreply.github.com>
Signed-off-by: vx120 <893600387@qq.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [7a3b1e3](https://github.com/vllm-project/vllm/commit/7a3b1e3bcacfafc7167a6320e49773f79ba59180)

- **作者**: frankie
- **时间**: 2026-12-27T13:29:38Z
- **提交信息**: [Perf][Model Runner V2] Skip no-op staged-write flush of BlockTables.num_blocks (#65880)

Signed-off-by: frankie <wangyongsheng686@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5c81396](https://github.com/vllm-project/vllm/commit/5c813964f5b4ae3af9e400d179b79ffe219f0afe)

- **作者**: aoshen02
- **时间**: 2026-12-27T09:35:13Z
- **提交信息**: [Perf][AuxOutput] Pack Read MR by exact replica sizes (#78175)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [f709689](https://github.com/vllm-project/vllm/commit/f7096899436ed16da368e23166aa175aab414acc)

- **作者**: Nick Hill
- **时间**: 2026-12-27T08:07:25Z
- **提交信息**: [Bugfix][Test] Isolate batch-invariant aux hidden export test (#78146)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [145e89d](https://github.com/vllm-project/vllm/commit/145e89dc1f975bc133fafb413bda1ffcea8caf44)

- **作者**: waizuichougou
- **时间**: 2026-12-27T05:20:54Z
- **提交信息**: [KV Offload] Preserve decode checkpoints after preemption recovery (#77526)

Signed-off-by: waizuichougou <2082431897@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8760532](https://github.com/vllm-project/vllm/commit/876053251e7975543fc3351feb03ab3f447cf9b9)

- **作者**: TJian
- **时间**: 2026-12-27T03:55:16Z
- **提交信息**: [MoRIIO] WRITE from a pipeline-parallel TP1 prefill into a TP8+DCP8 decode (#75239)

Signed-off-by: tjtanaa <tunjian.tan@embeddedllm.com>

### [424e88f](https://github.com/vllm-project/vllm/commit/424e88f0f5a071e36713381c4f0addf935f0bdf5)

- **作者**: Misha Goin
- **时间**: 2026-12-27T00:03:52Z
- **提交信息**: [Rust Frontend] Match Python's log stream, colors and startup warnings (#76448)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5913328](https://github.com/vllm-project/vllm/commit/59133285536a9e89338441a23e342e973bdd7b3a)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-27T00:02:02Z
- **提交信息**: [XPU][CI] Skip MRV2 mamba prefix cache tests in Intel E2E Core (#77844)

Signed-off-by: chaojun-zhang <chaojun.zhang@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-28
**监控日期**: 2026-12-27
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8640
- **最后更新**: 2026-12-28T02:09:24Z

## 提交统计

- **昨日提交总数**: 8
- **提交者数量**: 5
- **主要提交者**: amy-why-3459, vcdlk, Zhou Taichang

## AI分析总结

# vllm-omni 昨日提交分析

## 1. 主要更新类型

这批提交涵盖**功能新增、Bug修复、CI优化**三大类型，其中功能新增占比最高（约50%），其次是Bug修复（约37.5%）。

## 2. 关键变更点及其与项目方向的关系

| 类别 | 提交 | 说明 |
|------|------|------|
| **模型支持** | MiniMax-H3 (2个) | 扩展Pika H3 Flex的适配器和采样器支持 |
| **Bug修复** | ACE-Music-V1-Flash | 修复GDN kernels问题 |
| **Bug修复** | MOSS-Image | 修复PyTorch 2.14兼容性 |
| **Bug修复** | NPU支持 | 修复Ascend平台token收集问题 |
| **前端增强** | 异步图像任务 | 与视频任务共享生命周期管理 |
| **前端增强** | 基准测试 | 支持Full-Duplex-Bench多版本评估 |
| **CI优化** | 测试精简 | 优化nightly e2e测试策略 |

这些变更直接响应项目核心目标："Easy, fast, and cheap omni-modality model serving for everyone"，通过**扩展模型支持**、**提升平台兼容性**、**优化CI效率**来增强服务的易用性和性能。

## 3. 对项目的影响和潜在意义

**积极影响：**
- **扩展模型生态**：MiniMax-H3支持的增加，表明项目在多模态模型覆盖上持续投入
- **提升平台兼容性**：修复PyTorch 2.14、Ascend NPU、不同模型的兼容问题，增强跨平台服务能力
- **优化开发效率**：CI测试精简将加速开发迭代，降低维护成本
- **增强前端体验**：异步图像任务和基准测试提升用户交互体验

**潜在意义：**
这些提交共同构建了一个**更健壮、更易用的多模态模型服务平台**，为后续大规模部署和社区采用奠定基础。

## 4. 值得关注的技术点

1. **采样器设计**：MiniMax-H3的Pika H3 Flex采样器实现，展示了灵活的推理策略
2. **跨平台NPU支持**：Ascend平台的token处理优化，体现了对国产硬件的重视
3. **异步任务管理**：图像与视频任务的生命周期共享，展示了高效的资源管理架构
4. **PyTorch版本适配**：对PyTorch 2.14的兼容性修复，反映了技术栈的快速演进
5. **基准测试集成**：Full-Duplex-Bench的集成，为性能评估提供了标准化工具

## 5. 项目发展影响

基于README描述，这些提交直接推动了项目实现其核心承诺：

- **"Easy"**：通过简化测试流程和增强前端体验
- **"Fast"**：通过CI优化和性能修复提升服务速度
- **"Cheap"**：通过高效资源管理降低运营成本

特别是**MiniMax-H3支持的增加**和**NPU平台优化**，表明项目正朝着**更广泛模型支持**和**更多硬件平台兼容**的方向发展，这与"omni-modality model serving"的愿景高度契合。

总体而言，这批提交展现了项目在**稳定性、兼容性、可扩展性**上的持续改进，为构建一个更完善的多模态模型服务平台奠定了坚实基础。

## 详细提交记录

### [1e05acb](https://github.com/vllm-project/vllm-omni/commit/1e05acbfd6048191cfbb8e135302a798a09850fe)

- **作者**: amy-why-3459
- **时间**: 2026-12-27T15:23:57Z
- **提交信息**: [CI/Build] Prune redundant Omni nightly e2e cases and demote slow cases to weekly (#13103)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [e084111](https://github.com/vllm-project/vllm-omni/commit/e0841113be5cff57e77a968ec6f64247b1de8a0e)

- **作者**: Ding Zuhao
- **时间**: 2026-12-27T13:50:59Z
- **提交信息**: [Model][MiniMax-H3] Serve the Pika H3 Flex fl2va adapter for T2VA requests (#12734)

Signed-off-by: Ding Zuhao <zuhao.ding@bitdeer.com>

### [a42ea47](https://github.com/vllm-project/vllm-omni/commit/a42ea47c8054a0789be5f2a35bbcac15d5cb6ba8)

- **作者**: boatman
- **时间**: 2026-12-27T11:34:35Z
- **提交信息**: [Bugfix] Resolve bundled vLLM GDN kernels for ACE-Music-V1-Flash (#12319)

Signed-off-by: boatman <109857087+sphinxkkkbc@users.noreply.github.com>

### [097f3b7](https://github.com/vllm-project/vllm-omni/commit/097f3b7f5d79d17090d97fa5c7834ff7bc9d5ba7)

- **作者**: Ding Zuhao
- **时间**: 2026-12-27T10:46:14Z
- **提交信息**: [Model][MiniMax-H3] Run continue_from and continue_into under the Pika H3 Flex sampler (#12627)

Signed-off-by: Ding Zuhao <zuhao.ding@bitdeer.com>

### [8e71d44](https://github.com/vllm-project/vllm-omni/commit/8e71d4464f6d8cb24e685d45efeca79566f4ad9b)

- **作者**: vcdlk
- **时间**: 2026-12-27T08:18:20Z
- **提交信息**: [Bugfix] Restore fused RMSNorm and Q/K RMSNorm + RoPE for MOSS-Image on PyTorch 2.14 (#13141)

Signed-off-by: vcdlk <476041181@qq.com>

### [9dae478](https://github.com/vllm-project/vllm-omni/commit/9dae4780cada309387e9584efa87f6cff3f4aae7)

- **作者**: Zhou Taichang
- **时间**: 2026-12-27T07:15:59Z
- **提交信息**: [Bugfix][NPU] Gather LingBot World tokens before the output head on Ascend (#12550)

Signed-off-by: Zhou Taichang <78459970+tzhouam@users.noreply.github.com>

### [8654b21](https://github.com/vllm-project/vllm-omni/commit/8654b210c732c42db4557cc60a8871783ddbaa8f)

- **作者**: vcdlk
- **时间**: 2026-12-27T05:58:34Z
- **提交信息**: [Frontend] Add asynchronous image jobs and share lifecycle handling with video (#12269)

Signed-off-by: vcdlk <476041181@qq.com>

### [cd5f535](https://github.com/vllm-project/vllm-omni/commit/cd5f5354fe4cdda988f4a86d0c0673054aafd341)

- **作者**: amy-why-3459
- **时间**: 2026-12-27T04:43:25Z
- **提交信息**: [Frontend] Evaluate Full-Duplex-Bench v1.0, v1.5 and v2 realtime conversations (#13087)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

---
