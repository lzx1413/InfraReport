# GitHub Stars 合并报告 - 2026-12-31

**合并日期**: 2027-01-01
**监控日期**: 2026-12-31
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


**报告日期**: 2027-01-01
**监控日期**: 2026-12-31
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2365
- **最后更新**: 2026-12-31T19:13:01Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: wcj99

## AI分析总结

## 提交分析：VeOmni 昨日提交记录（第 1/1 批）

### 1. 主要更新类型
- **性能优化 + 功能增强**（feat/perf 混合型）：针对 Ascend（昇腾）硬件平台上的 Qwen4-Exp 模型训练进行优化，主要涉及算子（ops）与模型（model）两个层面的协同改进。

### 2. 关键变更点及与项目方向的关系
- **昇腾硬件适配**：作为模型中心化分布式训练配方库，VeOmni 的核心目标是"Scaling Any Modality Model Training"，覆盖多种硬件后端是其横向扩展能力的关键。本次提交强化了对国产 AI 芯片（Ascend）的支持，与项目"跨平台、跨模态扩展"的整体方向高度一致。
- **packed 训练优化**：packed（打包）训练是一种提升数据吞吐与 GPU/NPU 利用率的常见技术（将多条短序列打包为一个 batch）。针对 packed 场景优化 Qwen4-Exp，说明项目正在细化到具体训练策略层面的性能调优，而非仅停留在框架层面。
- **Qwen4-Exp 实验模型支持**：表明项目持续跟进最新一代 Qwen 系列模型的实验性（Exp）变体，保持配方库的时效性和前沿性。
- **协作模式**：提交包含 AI 辅助工具（Grok Build / Cursor Agent）的共同署名，反映项目已采用 AI 辅助开发流程，这在大型开源项目中具有一定的流程参考意义。

### 3. 对项目的影响和潜在意义
- **扩大硬件生态覆盖**：提升 Ascend 平台上的训练效率，有利于在国内企业级部署场景中吸引更多用户，降低对 NVIDIA 生态的依赖。
- **训练吞吐提升**：packed 训练优化直接转化为训练成本的降低，对大规模多模态模型预训练/微调具有实际经济价值。
- **为后续多模态扩展铺路**：算子与模型层的解耦优化，使后续在 Ascend 上支持更多模态（视觉、语音等）时可复用已有基础设施。

### 4. 值得关注的技术点
- **算子层与模型层的联动优化**：ops 与 model 同时修改，暗示可能涉及 Ascend 专有算子（如 Cube/Vector 单元调度）与 Qwen4-Exp 模型结构（如 GQA、MoE 路由等）的深度适配。
- **packed 序列在 NPU 上的处理**：NPU 对变长序列、attention mask 的处理往往与 GPU 不同，packed 场景下的显存管理与 kernel 调度是潜在的技术难点。
- **Qwen4-Exp 的结构特性**：作为实验版本，其架构可能包含尚未公开的新设计（如新的注意力变体或激活函数），优化工作具有前瞻性。

### 5. 对项目发展的整体影响
结合 README，VeOmni 的定位是"模型中心化的分布式训练配方库"（Model-Centric Distributed Recipe Zoo），其长期价值在于**让任意模态、任意硬件的训练变得高效且可复现**。本次提交虽然规模可能不大，但它是项目构建跨硬件训练能力拼图中的一块：
- **短期**：直接改善 Ascend 用户在 Qwen4-Exp 上的训练体验，可能伴随相关的配置脚本或文档更新（如有）。
- **中期**：强化"国产硬件 + 最新模型"的组合能力，契合国内 AI 基础设施自主可控的趋势，有助于项目在昇腾生态中建立影响力。
- **长期**：持续的硬件后端优化积累，将使 VeOmni 的"Recipe Zoo"真正具备异构硬件上的可移植性，支撑其论文（arXiv:2508.02317）所宣称的规模化训练愿景。

总体而言，这条提交是项目在**硬件多样化**和**训练效率精细化**两个战略方向上的稳步推进，虽为单点优化，但与项目"全模态、全平台高效训练"的宏观目标紧密呼应，值得后续关注其在 Ascend 生态中的进一步展开。

## 详细提交记录

### [92bdad5](https://github.com/ByteDance-Seed/VeOmni/commit/92bdad5d5b1f166c11d4dd311474853418ae4018)

- **作者**: wcj99
- **时间**: 2026-12-31T08:46:22Z
- **提交信息**: [ops, model] feat: optimize packed Qwen4-Exp training on Ascend (#1703)

Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2027-01-01
**监控日期**: 2026-12-31
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3137
- **最后更新**: 2026-12-31T08:58:48Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 1
- **主要提交者**: Bilang ZHANG

## AI分析总结

## LightX2V 仓库昨日提交分析（第1/1批，共3条）

### 1. 主要更新类型
- **Bug修复**：1项（MLU硬件兼容性修复）
- **功能新增**：2项（请求级NAG控制、Magi2 FP8支持）

### 2. 关键变更点及与项目方向的关系

- **MLU平台修复**：对fused GELU算子复用共享libdevice导入，修复了在Meta MLU硬件上的运行问题。这反映了LightX2V作为轻量级视频生成推理框架，持续拓展多硬件平台适配（NVIDIA/MLU等）的战略方向，确保在国产AI芯片上也能稳定运行。

- **请求级NAG控制**：NAG（Next Attention Guidance）是一种注意力引导技术，此前可能是全局配置。现在支持**逐请求**级别的NAG控制，意味着在serving场景下，不同用户/请求可以独立调节生成质量与速度的平衡。这是面向**生产级部署**的重要能力，与README中LightX2V定位为高效视频生成推理引擎的目标高度契合。

- **Magi2 FP8支持**：为Magi2模型添加了FP8精度的转换与推理示例。FP8是当前低比特量化推理的主流方向，能显著降低显存占用并提升推理吞吐，这延续了LightX2V"轻量高效"的核心理念，也表明项目正在跟进最新的量化推理技术趋势。

### 3. 对项目的影响和潜在意义
- MLU修复降低了国产硬件用户的使用门槛，扩大生态覆盖
- 请求级NAG控制使框架更适合多租户serving场景，提升商业化可用性
- Magi2 FP8示例降低了用户采用低精度推理的上手成本，推动FP8在视频生成领域的落地

### 4. 值得关注的技术点
- **多硬件平台兼容性维护**：MLU作为非NVIDIA平台，其libdevice导入差异处理体现了框架的跨平台工程复杂度
- **细粒度推理参数控制**：从全局配置到per-request控制的演进，是推理框架成熟化的标志
- **FP8量化实践**：视频生成模型的FP8转换涉及精度校准和算子支持，技术门槛较高，示例的提供有较大参考价值

### 5. 对项目发展的影响

基于README可知，LightX2V是一个轻量级视频生成推理框架，目标是提供高效、低成本的视频生成解决方案。这批提交从**三个维度**推进了这一目标：硬件兼容性修复扩大了部署覆盖面，请求级NAG控制增强了生产环境的灵活性，FP8支持进一步压缩了推理成本。三者共同强化了LightX2V在"轻量"与"高效"上的竞争力，使其在开源视频生成推理领域保持技术领先。

## 详细提交记录

### [70da275](https://github.com/ModelTC/LightX2V/commit/70da275e613f3e8224a295db28e83d81a00c1e1b)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-31T09:31:27Z
- **提交信息**: fix(mlu): reuse shared libdevice import in fused GELU (#1946)

### [925a6f4](https://github.com/ModelTC/LightX2V/commit/925a6f43897d7ec1e54ed922158541774e7e53fb)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-31T08:52:48Z
- **提交信息**: feat: support per-request NAG control (#1943)

### [3fd68ab](https://github.com/ModelTC/LightX2V/commit/3fd68abfb5ae5dfdc86b0485a0cbe8e52d2dd893)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-31T08:37:18Z
- **提交信息**: feat(magi2): add FP8 conversion and inference examples (#1942)

Co-authored-by: zhangbilang <2045966653@qq.com>

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2027-01-01
**监控日期**: 2026-12-31
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35216
- **最后更新**: 2026-12-31T22:06:08Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2027-01-01
**监控日期**: 2026-12-31
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40357
- **最后更新**: 2027-01-01T00:41:58Z

## 提交统计

- **昨日提交总数**: 200
- **提交者数量**: 108
- **主要提交者**: Cao-Xing-Yu, Mick, li yingxuan

## AI分析总结

# SGLang 昨日提交分析（共 200 条）

## 1. 主要更新类型
- **性能优化（约 40–45%）**：NVIDIA Blackwell/SM100+ 的 MoE、GEMM、量化与通信内核调优，AMD gfx942/gfx950/gfx1250 调优，Ascend NPU 与 Intel/CPU 后端优化，diffusion 算子融合。
- **Bug 修复（约 30–40%）**：量化对齐、MoE padding、CPU 并行死锁、hicache、diffusion 分布式挂起、调度器与状态一致性等。
- **功能新增（约 12–15%）**：扩散模型跨节点并行、PD 分离策略与 gRPC 事件、OpenTelemetry 追踪、hicache Mamba 池、WeightCache 等。
- **文档/CI/测试/重构（约 10–13%）**：Cookbook 补充 B300/MI355X/MAGI-2 配方、CI 权限与 lint 规则、投机解码状态管理重构。

## 2. 关键变更与项目方向
- **多硬件全代际深耕**：NVIDIA 覆盖 SM89→SM90→SM100/SM103(Blackwell B300)→SM120，B300 首发适配（DeepEP 80-SM dispatch、NVFP4 SwiGLU GEMM）；AMD、Ascend NPU、Intel XPU、MLU、Apple MLX 持续调优，体现跨平台推理引擎定位。
- **扩散/多模态成第二增长曲线**：MAGI-2、Qwen-Image、Wan、LTX-2 等模型的内核融合、Ring×Ulysses 跨节点序列并行、异步流式编码、PyAV 视频编码与运行时显存管理，多模态生成从"能跑"走向生产可用。
- **PD 分离与缓存体系化**：SWA 窗口释放批量化、decode_allocation_policy、PrefillStarted gRPC 事件、hicache/Mooncake 统一 L3 键、direct_kernel IO 后端，服务大规模部署。
- **工程化与安全**：禁用 CORS credentials、调试服务器仅绑定 localhost、去除运行时 print()、OTLP 追踪，生产可用性提升。

## 3. 对项目的影响
- 吞吐与延迟持续改善（MAGI-2 提交声称 -20.66% E2E），强化竞争力；NVLS 通信与注意力融合等优化直接提升大规模 TP/EP 部署上限。
- 量化对齐修复（Triton MXFP8 与 CUDA/flashinfer 行为一致）避免多后端混合部署的静默数值偏差；MoE 共享专家缩放等修复提升分布式正确性。
- 两轮 Revert-重提交表明激进内核优化需经回归验证，质量门槛提高，项目趋于成熟。

## 4. 值得关注的技术点
- **投机采样**：EAGLE 检索初始化融合进树构建、seedless EAGLE CUDA graph、pool-indexed relay table 状态池化。
- **KV Cache 极致优化**：256-bit 向量化 NVFP4 KV-index、fused_fp8_qkv 打包、NVFP4 KV 缓存。
- **内核工程**：地址无关 Triton GEMM、硬件 e2m1x2 PTX 量化、NVLS pull AR+AttnRes 融合、VerifyMetadataRunner 图捕获与元数据预取重叠。
- **MoE 专项**：post_reorder_deepgemm 网格优化、TopKSplit、EPLB 路由掩码跳过零计数。
- **工具链**：live_update 接口重构；大量提交由 Claude/Cursor/Copilot/Codex 协作生成，AI 辅助开发常态化。

## 5. 总体影响
SGLang 正沿三条轴扩张：**硬件广度**（B300 首发、全平台均衡支持）、**模型宽度**（LLM 延伸到视频/图像扩散与多模态生成）、**工程深度**（PD 分离、可观测性、安全加固、缓存体系）。性能优化仍是核心竞争力，扩散模型的密集投入预示其将成为与 LLM 推理并重的第二增长曲线；项目整体从"快"向"快且可运维、跨平台"的生产级推理基础设施演进。

## 详细提交记录

### [2e17320](https://github.com/sgl-project/sglang/commit/2e17320e18093edbbc6f501ae5afb0f4637410de)

- **作者**: ashwini rathi
- **时间**: 2026-12-31T22:54:12Z
- **提交信息**: [Fix] entrypoints: Disable CORS credentials for wildcard origins and drop shell=True subprocess calls (#62827)

### [81186cb](https://github.com/sgl-project/sglang/commit/81186cbc5ba348df9d9449ad80d756f7babddf02)

- **作者**: zijie
- **时间**: 2026-12-31T22:41:38Z
- **提交信息**: [Fix] [AMD] muse-spark: Keep aiter's tuned grouped MoE tables for the other models on gfx1250 (#52420)

Co-authored-by: Zijie Chen <300606707+zijiecode@users.noreply.github.com>

### [bece3a1](https://github.com/sgl-project/sglang/commit/bece3a1a30cae399ff75e75e6177989adf44bfd8)

- **作者**: kangwangamd
- **时间**: 2026-12-31T22:34:54Z
- **提交信息**: [Chore] [AMD] aiter: Bump the gfx1250 pin to 8a8d7bc6a (#63553)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [11e0461](https://github.com/sgl-project/sglang/commit/11e0461376f61759e45c2602623620bf1006d375)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T21:32:44Z
- **提交信息**: [Perf] engram: Locate peer shard directly by hash column when evenly sharded (#61065)

Signed-off-by: BBuf <1182563586@qq.com>

### [93baa0d](https://github.com/sgl-project/sglang/commit/93baa0d901e9669120cba31e0d69c6ed0954d151)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T20:49:21Z
- **提交信息**: [Perf] kernels: Pipeline small-batch BF16 GQA decode on Blackwell (#61058)

Signed-off-by: BBuf <1182563586@qq.com>

### [2405045](https://github.com/sgl-project/sglang/commit/2405045ad70e69e1eec292ba8635d35e2a484ff8)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T20:04:13Z
- **提交信息**: [Perf] [SM103] kernels: Reduce partial waves in fused NVFP4 SwiGLU GEMM (#61747)

### [bddc76c](https://github.com/sgl-project/sglang/commit/bddc76c2af401a7b18745da3f744b44cb686e2a7)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-31T19:17:47Z
- **提交信息**: [Perf] [AMD] gpt-oss: Add tuned gfx950 BF16 GEMM rows for TP4 (#63671)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [ca40a76](https://github.com/sgl-project/sglang/commit/ca40a76f0a9288e25e5ceaba2eb8d41b899a732f)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T19:17:35Z
- **提交信息**: [Perf] diffusion/vidu-s3: Accelerate exact W4A8 projections and fuse GELU on SM103 (#61725)

Signed-off-by: BBuf <1182563586@qq.com>

### [b0f1fc6](https://github.com/sgl-project/sglang/commit/b0f1fc62070668b1b29509ceae060807cb26c54f)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-31T19:17:03Z
- **提交信息**: [Perf] [AMD] muse-spark: Add tuned gfx950 BF16 GEMM rows for TP2 (#63664)

### [045862b](https://github.com/sgl-project/sglang/commit/045862bc8da761be3ba2269fa627f1614010cb0c)

- **作者**: Tianle Wang
- **时间**: 2026-12-31T19:15:41Z
- **提交信息**: [Doc] [AMD] cookbook/DeepSeek-V4: Document the span-launch monokernel on the MI355X DSpark recipe (#58948)

### [59d352c](https://github.com/sgl-project/sglang/commit/59d352c8f45f7dbe1ce26663219679e6038f7486)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T18:38:13Z
- **提交信息**: [Perf] kernels: Enable TopKSplit path on non-cluster CUDA GPUs in DeepSeek-V4 topk_v2 (#61060)

Signed-off-by: BBuf <1182563586@qq.com>

### [37a2fb6](https://github.com/sgl-project/sglang/commit/37a2fb644647eb5817c8600410ff5759cd82ab92)

- **作者**: ashwini rathi
- **时间**: 2026-12-31T18:37:27Z
- **提交信息**: [Fix] debug_utils: Bind the standalone dumper control server to localhost by default (#62835)

### [bc691a1](https://github.com/sgl-project/sglang/commit/bc691a162a208c8157c53f81b743e987d311cc98)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T18:15:30Z
- **提交信息**: [Perf] [SM103] deepep: Enable 80-SM intranode normal dispatch and combine on single-host B300 (#61136)

### [cec9693](https://github.com/sgl-project/sglang/commit/cec9693794527e8c6bf25337371ab43f87bf8802)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T18:00:57Z
- **提交信息**: [Perf] diffusion: Fix Hopper SM90 strided LTX-2 QK-Norm+RoPE and enable dense FA3 BCG capture (#61618)

### [80f09ba](https://github.com/sgl-project/sglang/commit/80f09ba6987c6cee7232c555bb24d1e76aebda4b)

- **作者**: Mick
- **时间**: 2026-12-31T17:28:07Z
- **提交信息**: [Feat] diffusion: Add non-expert LoRA support for MAGI-2 (#63132)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7f91c0e](https://github.com/sgl-project/sglang/commit/7f91c0ef46aa76644ae00de6f0369b9ff2ddb9fa)

- **作者**: Mick
- **时间**: 2026-12-31T17:27:06Z
- **提交信息**: [Doc] cookbook: Add 2×8 MI355X HTTP /v1/videos benchmarks for MAGI-2 (#63654)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [32f3e19](https://github.com/sgl-project/sglang/commit/32f3e19361c94a3d47c30b0d5d19a0198eb3f369)

- **作者**: Shuwen Wang
- **时间**: 2026-12-31T17:21:18Z
- **提交信息**: [Feat] hicache: Store hybrid SWA models under unified L3 keys on Mooncake (#55543)

### [f4a562a](https://github.com/sgl-project/sglang/commit/f4a562ac22a17d24305af44ce337639b88f39f16)

- **作者**: DarkSharpness
- **时间**: 2026-12-31T16:47:28Z
- **提交信息**: [Fix] test: Add mm_enable_dp_encoder to TestDeepseekV4HybridNvfp4MoeRunner (#63646)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [6b899ed](https://github.com/sgl-project/sglang/commit/6b899eda1d1636fc85171527ea4b271ef92c6b92)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T16:37:16Z
- **提交信息**: Revert "[Perf] diffusion: Bit-exact BNSD GQA SDPA, fused 3D QK-Norm+RoPE CUDA kernel, and add+RMSNorm for SenseNova-U1 (#61621)" (#63675)

### [c16e259](https://github.com/sgl-project/sglang/commit/c16e259fdbef07ef85465d0fdfc0aab6e052364a)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T16:37:10Z
- **提交信息**: Revert "[Perf] diffusion: Dispatch SM100 large-M per-tensor FP8 GEMMs to cuBLASLt torch._scaled_mm (#61717)" (#63674)

### [8a5cc3c](https://github.com/sgl-project/sglang/commit/8a5cc3c8d9e00dbf653618e098e959392230947d)

- **作者**: Bowen Wang
- **时间**: 2026-12-31T16:08:32Z
- **提交信息**: [Perf] mm: Compose Qwen3.5 and later Qwen-VL image requests from media artifacts without the cache (#58216)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [87bd20a](https://github.com/sgl-project/sglang/commit/87bd20ad88e249c6ea34b3e1fc262e8bc0777389)

- **作者**: Shunkangz
- **时间**: 2026-12-31T15:44:09Z
- **提交信息**: [CI] codeowners: Add owners for the live update tool (#63660)

### [186f509](https://github.com/sgl-project/sglang/commit/186f509a4b3765d8b5bf25ccabbd7da8c9ca5862)

- **作者**: zanes-ops
- **时间**: 2026-12-31T15:09:13Z
- **提交信息**: [Feat] live_update: Define tool interfaces for checking edits and reporting coverage (#63424)

Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>
Co-authored-by: hzh0425 <hzh0425@apache.org>

### [01c6153](https://github.com/sgl-project/sglang/commit/01c61532d2dc12ad94bb79b562a106b856f62e81)

- **作者**: zanes-ops
- **时间**: 2026-12-31T14:55:12Z
- **提交信息**: [Refactor] live_update: Declare all stage markers at function definitions (#63452)

Co-authored-by: Shunkangz <182541032+Shunkangz@users.noreply.github.com>

### [6eb7692](https://github.com/sgl-project/sglang/commit/6eb7692295cbff2a1a0beb192a92cd5b6dee51c1)

- **作者**: Shunkangz
- **时间**: 2026-12-31T14:50:00Z
- **提交信息**: [Feat] WeightCache: Support Qwen3 MoE VMM snapshots with static EP and dense FP16 (#63205)

Signed-off-by: shunkangz <182541032+Shunkangz@users.noreply.github.com>

### [5aeaa11](https://github.com/sgl-project/sglang/commit/5aeaa1116e2dc743178753903152dc8f06071f1e)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T14:43:28Z
- **提交信息**: [Perf] diffusion/minimax-h3: Split Ulysses SP final logits gather by modality (#61050)

Signed-off-by: BBuf <1182563586@qq.com>

### [7ad7ed6](https://github.com/sgl-project/sglang/commit/7ad7ed6fcabb7419d34558895023fa33fb5faa6e)

- **作者**: Lewis
- **时间**: 2026-12-31T14:39:16Z
- **提交信息**: [Perf] mhc: Tune SM120 bf16x3 projection tiles (#53261)

Co-authored-by: 百麒 <yaozhong.lyz@alibaba-inc.com>

### [147e6e3](https://github.com/sgl-project/sglang/commit/147e6e30e594eab8965a50aca475449a64e4d608)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T14:39:09Z
- **提交信息**: [Perf] [NVIDIA] kvcache: Vectorize MiniMax NVFP4 KV-index store with 256-bit loads and packed scale stores (#63407)

### [139be33](https://github.com/sgl-project/sglang/commit/139be336cceba286ed469836367ddffb88252b99)

- **作者**: Kaitzu
- **时间**: 2026-12-31T14:35:23Z
- **提交信息**: [Perf] fp8: Enable block-wise FP8 GEMV and Triton Split-K/SWAP_AB on SM89 (#58639)

Signed-off-by: Kaitzu <kaitzu868@gmail.com>

### [d29ebbe](https://github.com/sgl-project/sglang/commit/d29ebbebb6760bbbcb68d92a94530e6905cf889f)

- **作者**: NovusVale
- **时间**: 2026-12-31T14:34:42Z
- **提交信息**: [Fix] gguf: Guard trailing sub-blocks and empty inputs in dequantize_block_iq4_nl (#63289)

Co-authored-by: NovusVale <NovusVale@users.noreply.github.com>

### [6cd2a11](https://github.com/sgl-project/sglang/commit/6cd2a11c74c6d1ae765c7f13da9d6e691f8464b3)

- **作者**: 小晨幽
- **时间**: 2026-12-31T14:34:35Z
- **提交信息**: [Perf] [NPU] multimodal_gen: increase idle allocator cache release delay on NPU (#63125)

Signed-off-by: chengyaoxue64-lab <249693748+chengyaoxue64-lab@users.noreply.github.com>
Co-authored-by: chengyaoxue64-lab <249693748+chengyaoxue64-lab@users.noreply.github.com>

### [b06c3b3](https://github.com/sgl-project/sglang/commit/b06c3b3a7eeb85b45614755556957ebd2909920b)

- **作者**: lizhliang
- **时间**: 2026-12-31T14:33:46Z
- **提交信息**: [Fix] [NVIDIA] diffusion: Enable SM103 (B300) support and fast paths (#60613)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [d609c16](https://github.com/sgl-project/sglang/commit/d609c16150af506b5ca9f3108abf30efd07e346c)

- **作者**: WangJiahua
- **时间**: 2026-12-31T14:33:21Z
- **提交信息**: [Perf] [NVIDIA] inkling2: Full-K Marlin tile for SM90 speculative-verify expert GEMMs (#54307)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e261856](https://github.com/sgl-project/sglang/commit/e261856342c33c468845f452a0907ee38a087be4)

- **作者**: Ivancheng7
- **时间**: 2026-12-31T14:33:15Z
- **提交信息**: [Fix] moe: Guard SM120 nvfp4_moe_lowm fast path, sync fake op, and fix zero-slot SMEM UB (#60357)

Co-authored-by: Ivancheng7 <Ivancheng7@users.noreply.github.com>

### [466bba4](https://github.com/sgl-project/sglang/commit/466bba4fcad8990f871b1c20ff8553bd2a20a1c4)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-31T14:31:59Z
- **提交信息**: [Doc] cookbook: add MXFP4 precision and B300 recipes for Ling-3.3-flash (#63625)

Add MXFP4 precision (`inclusionAI/Ling-3.3-flash-mxfp4`) to the existing Ling-3.3-flash Cookbook (`docs/cookbook/autoregressive/InclusionAI/Ling-3.3-flash.mdx`, `docs/src/snippets/configs/inclusionAI/ling-3.3-flash.jsx`, `ling-3.3-flash-benchmarks.jsx`), update the Docker image tag to `lmsysorg/sglang:ling-3.3-flash` (`nightly-dev-20261231-53c6433b` + #63559), backfill real-weight B300 (TP2/TP4) and H200 (TP4) GSM8K, DSpark AL, and throughput benchmarks, and regenerate the Cookbook index and CLI command files.

Co-authored-by: 然少 <panghaoran.phr@antgroup.com>
Co-authored-by: 文贤 <luoyuan.luo@antgroup.com>
Co-authored-by: 宝文 <dengbowen.dbw@antgroup.com>
Co-authored-by: 体伟 <tiwei.btw@antgroup.com>
Co-authored-by: 焕先 <yz262713@antgroup.com>
Co-authored-by: 悠扬 <youyang.zmy@antgroup.com>
Co-authored-by: 文赋 <zibin.zb@antgroup.com>
Co-authored-by: 皓圣 <qiudayu.qdy@antgroup.com>
Co-authored-by: 浩也 <henry.tjf@antgroup.com>
Co-authored-by: 翎悦 <vito.yy@antgroup.com>

### [789c037](https://github.com/sgl-project/sglang/commit/789c0374cb7893132116e02f4310cf4f73fa4f6b)

- **作者**: dharaghodasara
- **时间**: 2026-12-31T14:29:07Z
- **提交信息**: [Fix] AITER: Check K alignment before selecting FP8 preshuffle (#59381)

Co-authored-by: dharaghodasara <3896925+dharaghodasara@users.noreply.github.com>
Co-authored-by: dharag <dharag@devgpu024.maz5.facebook.com>
Co-authored-by: Mick <mickjagger19@icloud.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [e522c55](https://github.com/sgl-project/sglang/commit/e522c559e6a3610f70794369a46fb7168b308c36)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T14:24:23Z
- **提交信息**: [Perf] [NVIDIA] gemm: Add Blackwell 256-bit row-coalesced path for mxfp8_quant_dual (#63403)

### [5acffa5](https://github.com/sgl-project/sglang/commit/5acffa5d76c9ef516c68dfef090ca37f1b382c53)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-31T14:23:31Z
- **提交信息**: [Fix] moe: MoE finalize push plane follows --disable-custom-all-reduce and deterministic inference (#57004)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [2c4db60](https://github.com/sgl-project/sglang/commit/2c4db600ac7916d6b9531ca4b4763d072362fb2e)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T14:23:25Z
- **提交信息**: [CI] diffusion: Add h100-sfcc runner override for qwen_image cache-dit E2E baseline (#63525)

### [e28e89e](https://github.com/sgl-project/sglang/commit/e28e89e2ef66793dbc8303fa8be2ace1b5f6a077)

- **作者**: gcgarychen25
- **时间**: 2026-12-31T14:23:19Z
- **提交信息**: [Perf] [NVIDIA] moe: Add A100-SXM4 Triton 3.8.0 MoE configs for Qwen4-35B-A3B (BF16 TP1/2/4) (#57186)

Signed-off-by: gcgarychen25 <131705062+gcgarychen25@users.noreply.github.com>

### [53c8865](https://github.com/sgl-project/sglang/commit/53c88651d1f968eb2d9e76ecece161decb1b8297)

- **作者**: Mick
- **时间**: 2026-12-31T14:15:40Z
- **提交信息**: [Feat] diffusion: support 2D Ulysses x K/V-Gather SP (#63236)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [f84cea9](https://github.com/sgl-project/sglang/commit/f84cea990d17d4bfad52b850e55f2da04c767809)

- **作者**: Cheng Xin
- **时间**: 2026-12-31T14:09:40Z
- **提交信息**: [Fix] [NPU] diffusion: Refresh Ascend consistency GT after P2P ring attention (#63212) (#63635)

### [cdd0349](https://github.com/sgl-project/sglang/commit/cdd0349d0aa61e7c3dd82a289d0523d3938bd4a6)

- **作者**: Chaitya Shah
- **时间**: 2026-12-31T12:54:22Z
- **提交信息**: [Test] [Apple] mlx: Stub the device namespace in the Metal profiler manager tests (#58468)

Co-authored-by: Chaitya Shah <shah.cha@northeastern.edu>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [ab127a7](https://github.com/sgl-project/sglang/commit/ab127a74de48c4076235a4be1e8a2bde14a48d22)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T12:51:16Z
- **提交信息**: [Perf] diffusion: Dispatch SM100 large-M per-tensor FP8 GEMMs to cuBLASLt torch._scaled_mm (#61717)

Signed-off-by: BBuf <1182563586@qq.com>

### [4cbcd90](https://github.com/sgl-project/sglang/commit/4cbcd90e894edbdcb17be4d31d4618819bc04343)

- **作者**: Julian
- **时间**: 2026-12-31T12:08:24Z
- **提交信息**: [Perf] speculative: Fuse EAGLE retrieval initialization into tree construction (#62900)

### [7bf552f](https://github.com/sgl-project/sglang/commit/7bf552f479a4886cc990b3732e13d1956fb31556)

- **作者**: Mick
- **时间**: 2026-12-31T12:08:03Z
- **提交信息**: [Feat] VLM: Enable multi-turn video preprocess caching via MediaArtifactCacheMixin (#62831)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [66a34c6](https://github.com/sgl-project/sglang/commit/66a34c637ac6caf6c6a38229c2aca2ac390d32fe)

- **作者**: Mick
- **时间**: 2026-12-31T12:07:05Z
- **提交信息**: [Feat] diffusion: Add startup auto-residency orchestration and two-point black-box probes (#63265)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [cfce56d](https://github.com/sgl-project/sglang/commit/cfce56dab22b9c7e8039343497825b53568926b8)

- **作者**: Mick
- **时间**: 2026-12-31T11:57:36Z
- **提交信息**: [Perf] VLM: add default-on DP vision encoder, deferred IPC/VMM leases and zero-sync spans for deepseek-v4.1 (#62815)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [104b462](https://github.com/sgl-project/sglang/commit/104b462bd385029a7e7ccb6a25c11e1099994b47)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T11:31:55Z
- **提交信息**: [Perf] diffusion: Bit-exact BNSD GQA SDPA, fused 3D QK-Norm+RoPE CUDA kernel, and add+RMSNorm for SenseNova-U1 (#61621)

### [6d26872](https://github.com/sgl-project/sglang/commit/6d2687286bc534a8ad12d86f8761127c9175712b)

- **作者**: Mick
- **时间**: 2026-12-31T11:22:46Z
- **提交信息**: [Doc] cookbook: Add MAGI-2 cross-node Ring x Ulysses recipes and benchmarks (#63422)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d1c2d2c](https://github.com/sgl-project/sglang/commit/d1c2d2cfc52093ef0722be72c477ca1bdab8f709)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T11:19:11Z
- **提交信息**: [Perf] diffusion: delegate symmetric spatial zero-padding to native F.conv3d in WanCausalConv3d (#61769)

### [e5abd90](https://github.com/sgl-project/sglang/commit/e5abd907908e3403f908e25e944bd96c26122cc0)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T11:15:21Z
- **提交信息**: [Perf] diffusion/vae: Restrict Qwen-Image spatial-parallel mid-block attention Q rows to local rank (#61045)

### [205a2b8](https://github.com/sgl-project/sglang/commit/205a2b87295e8b4ad5de8e5d9a284c895e59130d)

- **作者**: Shuwen Wang
- **时间**: 2026-12-31T10:38:27Z
- **提交信息**: [Perf] linker: Support staged layer groups for Mooncake reads (#63558)

### [fd35699](https://github.com/sgl-project/sglang/commit/fd35699af362ae7af01d51781aa38c99a7040985)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T10:31:21Z
- **提交信息**: [Perf] diffusion: Add fused Triton mHC, Sinkhorn-Knopp, ModalityRMSNorm, QKNorm+PartialRoPE, AttnGate & SwiGLU7 kernels for MAGI-2-preview (-20.66% E2E) (#61857)

### [0c2947d](https://github.com/sgl-project/sglang/commit/0c2947d894f3b9689a306c8816aedf48f920ca5f)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T10:15:36Z
- **提交信息**: [Feat] qwen4_exp: Support packed NVFP4 PLE ngram_embedding with fused Triton lookup (#63253)

Co-authored-by: Youzhen Li <184539312+1iyouzhen@users.noreply.github.com>

### [9c584f9](https://github.com/sgl-project/sglang/commit/9c584f946413089590957e5075171e3874b35fca)

- **作者**: triple-mu
- **时间**: 2026-12-31T10:03:27Z
- **提交信息**: [Perf] [NVIDIA] diffusion/magi2: Enable ordered Base fusions on SM120 (#63386)

### [0db5be2](https://github.com/sgl-project/sglang/commit/0db5be25994c3465635267b3782471647d658262)

- **作者**: Shri Rajamanikandan Vasudevan
- **时间**: 2026-12-31T10:03:16Z
- **提交信息**: [Perf] qwen3_5: Cache GemmaRMSNorm CuTe-DSL dispatch and add plain-eager EXTEND path (#62320)

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>

### [fa96521](https://github.com/sgl-project/sglang/commit/fa96521e6219e3455cdcd9b62360bd2dec6b2522)

- **作者**: Zheng Dayu
- **时间**: 2026-12-31T10:03:02Z
- **提交信息**: [Fix] multimodal_gen: fix FP32LayerNorm stale cache and inference-mode crash (#63417)

### [a75dad7](https://github.com/sgl-project/sglang/commit/a75dad71df129f0294247524035be33c935f8bdf)

- **作者**: XL
- **时间**: 2026-12-31T10:02:50Z
- **提交信息**: [Fix] rotary_embedding: Invalidate FoPE cache after load_state_dict (#62417)

Signed-off-by: nzqq008 <nzqqlxl@gmail.com>

### [6e5a250](https://github.com/sgl-project/sglang/commit/6e5a250de89a4248eb2c8aee3b7416e6bdb99a3b)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T10:02:38Z
- **提交信息**: [Perf] [NVIDIA] attention: Add Blackwell flat 256-bit vectorized path for fused_fp8_qkv_kv_cache (#63409)

### [4c7b803](https://github.com/sgl-project/sglang/commit/4c7b8033284ce989134f94c2bd990bdf581b9266)

- **作者**: andyluo7
- **时间**: 2026-12-31T09:50:19Z
- **提交信息**: [Fix] [AMD] diffusion: Fall back for strided Triton LayerNorm weights and biases (#63435)

### [ac231ab](https://github.com/sgl-project/sglang/commit/ac231abcc3758631e6cdc0b69f29fb3a3f9022d4)

- **作者**: 周奇安
- **时间**: 2026-12-31T09:50:06Z
- **提交信息**: [Feat] diffusion: extend prepared Sage for MiniMax H3 (#62857)

### [d124e69](https://github.com/sgl-project/sglang/commit/d124e693eef73701a8c9f980c28061f27154392c)

- **作者**: XL
- **时间**: 2026-12-31T09:49:54Z
- **提交信息**: [Fix] rotary_embedding: Apply the scaling factor in Gemma 4 proportional RoPE (#63427)

### [3bb3a2e](https://github.com/sgl-project/sglang/commit/3bb3a2ef428f76aa2d53c61f468f0dc56bc39cc9)

- **作者**: LIU PING
- **时间**: 2026-12-31T09:30:53Z
- **提交信息**: [Perf] multimodal_gen: Resolve OpenAI request extra fields in one pass (#63527)

### [5eed990](https://github.com/sgl-project/sglang/commit/5eed9907078ea7847eb6ade4b61d0948bb3db33b)

- **作者**: LIU PING
- **时间**: 2026-12-31T09:30:42Z
- **提交信息**: [Fix] multimodal_gen: preserve media budget errors and allow relative upload paths (#63468)

### [ad1c15c](https://github.com/sgl-project/sglang/commit/ad1c15cda32c96936c1f053405d19ee680c1314a)

- **作者**: LIU PING
- **时间**: 2026-12-31T09:30:32Z
- **提交信息**: [Fix] multimodal_gen: report partial order in RankGenerator error (#63498)

### [abda6ca](https://github.com/sgl-project/sglang/commit/abda6cac135e09e9f4a3f37e037dcabbc67fe2af)

- **作者**: LIU PING
- **时间**: 2026-12-31T09:30:21Z
- **提交信息**: [Perf] multimodal_gen: skip rank checks when the log level is disabled (#63479)

### [cc957c9](https://github.com/sgl-project/sglang/commit/cc957c91fda0b2745b937264d6f9260e12007ecd)

- **作者**: Sohail Shaikh
- **时间**: 2026-12-31T09:30:11Z
- **提交信息**: [Fix] diffusion/scheduler: Apply --flow-shift to the DPM-Solver++ scheduler of SANA (#63459)

### [0dda7da](https://github.com/sgl-project/sglang/commit/0dda7dae544909e74a8e4c9d2fe26ff7f67eecb4)

- **作者**: li yingxuan
- **时间**: 2026-12-31T09:29:58Z
- **提交信息**: [Fix] dwdp: Wait for GPU work before unmapping expert weights (#63319)

### [b1efe66](https://github.com/sgl-project/sglang/commit/b1efe6681f72e15ce7415e12565161e6a9e4d213)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T09:29:47Z
- **提交信息**: [Perf] [NVIDIA] quantization: Add Blackwell 256-bit coalesced v16 path for mxfp8_quantize_swizzled (#63401)

### [7dc1ca0](https://github.com/sgl-project/sglang/commit/7dc1ca0cef68611e27c4082e552b496ba02ae39d)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T09:29:35Z
- **提交信息**: [Perf] [NVIDIA] quantization: Accelerate MXFP4 dequant on Blackwell with hardware e2m1x2 PTX and coalesced 256-bit stores (#63408)

### [f3784e4](https://github.com/sgl-project/sglang/commit/f3784e486f5a3628d6821450a9ec7152784e85e5)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T09:28:43Z
- **提交信息**: [Perf] [NVIDIA] quantization: Add Blackwell 256-bit persistent path for per_token_group_quant_8bit_v2 (#63405)

### [8ece82c](https://github.com/sgl-project/sglang/commit/8ece82ce76293b3407d505913729fdce4a44adb8)

- **作者**: Woody-Hu
- **时间**: 2026-12-31T09:28:31Z
- **提交信息**: [Perf] gemm: Launch the M > 128 triton_scaled_mm tile with 8 warps (#63496)

### [1388368](https://github.com/sgl-project/sglang/commit/1388368b83d4215cd6b443668f5ee1614e2217af)

- **作者**: Jermaine Hua
- **时间**: 2026-12-31T09:28:20Z
- **提交信息**: [Perf] diffusion/vae: Preallocate the spatial tile merge output (#63506)

### [4f2dc2e](https://github.com/sgl-project/sglang/commit/4f2dc2e724869cbb8ed9ad825269c187df996512)

- **作者**: Ziqi Yin
- **时间**: 2026-12-31T09:28:09Z
- **提交信息**: [Perf] EPLB: Mask invalid routes and skip zero-count histogram updates (#63524)

### [e284144](https://github.com/sgl-project/sglang/commit/e284144f8dd3738cecbeb1be14f7585bf57c88fb)

- **作者**: Benjamin Truong
- **时间**: 2026-12-31T09:27:57Z
- **提交信息**: [Perf] [NVIDIA] attention/dsv4: Vectorize token-major inverse RoPE for 64 heads (#63542)

### [e166c92](https://github.com/sgl-project/sglang/commit/e166c92b4d16ff6f910041ed211e030efe764ecf)

- **作者**: BESzbing
- **时间**: 2026-12-31T09:27:45Z
- **提交信息**: [Fix] kernels: Align Triton MXFP8 producer with CUDA/flashinfer on underflow and non-finite inputs (#63532)

### [3c415b1](https://github.com/sgl-project/sglang/commit/3c415b13bcce398262dc1400acdd7d5030757428)

- **作者**: BESzbing
- **时间**: 2026-12-31T09:27:33Z
- **提交信息**: [Fix] kernels: Align silu_mul_mxfp8_cuda with Triton MXFP8 producer (#63530)

### [9127c1e](https://github.com/sgl-project/sglang/commit/9127c1ed232de580b62a30deda46b130f011f6c8)

- **作者**: xiong kai
- **时间**: 2026-12-31T09:21:04Z
- **提交信息**: [Fix] [NVIDIA] dsa: Zero masked KV loads in single-pass BF16 TileLang attention (#59099)

### [be8e9f2](https://github.com/sgl-project/sglang/commit/be8e9f2f4fbea913a93e857028c4321058bc5800)

- **作者**: Cao-Xing-Yu
- **时间**: 2026-12-31T09:20:54Z
- **提交信息**: [Perf] dsa: Retune the SM90 per-token sparse-MLA prefill tile for Triton 3.9 (#63089)

Co-authored-by: caoxingyu-cmi <caoxingyu@cmi.chinamobile.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [bd23ec8](https://github.com/sgl-project/sglang/commit/bd23ec826e07ac1a347efd4e4200b45b3578d498)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T09:14:42Z
- **提交信息**: [Perf] [NVIDIA] gemm: Optimize Blackwell FP8 block GEMV cluster reduction and M>8 warp config (#63400)

### [7ea45bc](https://github.com/sgl-project/sglang/commit/7ea45bc4fe807276b7729af2cd73d3f72151521f)

- **作者**: LIU PING
- **时间**: 2026-12-31T09:03:20Z
- **提交信息**: [Fix] kernels: unescape \# and $$ in depfile prerequisites (#63494)

### [88aa392](https://github.com/sgl-project/sglang/commit/88aa39237da0b50ce34ae3e7ec3191b7ed5c48d9)

- **作者**: Xingchen Li
- **时间**: 2026-12-31T09:03:11Z
- **提交信息**: [Fix] models: Scale fused shared experts by inverse EP size in GLM-4 MoE and MiniCPM5 (#62221)

### [5f9709c](https://github.com/sgl-project/sglang/commit/5f9709c4e20812bfd6515f351e3a016e957503e5)

- **作者**: Alexandr
- **时间**: 2026-12-31T09:02:56Z
- **提交信息**: [Perf] diffusion: Add opt-in PyAV video encoding (#58466)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>
Co-authored-by: OrangeRedeng <sae.20@bk.ru>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [9e2daa7](https://github.com/sgl-project/sglang/commit/9e2daa7c2592d432964ba826b3d510505da68cd8)

- **作者**: Mick
- **时间**: 2026-12-31T08:59:17Z
- **提交信息**: [Feat] diffusion/magi2: Add cross-node Ring x Ulysses support for NVIDIA and AMD (#62745)

Co-authored-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: BBuf <35585791+BBuf@users.noreply.github.com>
Co-authored-by: ping1jing2 <32810407+ping1jing2@users.noreply.github.com>
Co-authored-by: niehen6174 <1639206518@qq.com>

### [f1f2f20](https://github.com/sgl-project/sglang/commit/f1f2f206be5f61816846ab546a7dd2762b8a7ea5)

- **作者**: Mick
- **时间**: 2026-12-31T08:54:42Z
- **提交信息**: [Fix] diffusion: Broadcast component load order across distributed ranks (#63420)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [a6623d3](https://github.com/sgl-project/sglang/commit/a6623d3dfb81ca2fb4da18782df896292ac6d9ca)

- **作者**: Bingxu Chen
- **时间**: 2026-12-31T08:54:29Z
- **提交信息**: [Fix] [AMD] kernels: Build sgl-kernel and JIT kernels for wave32 on gfx1250 (#62297)

### [28659db](https://github.com/sgl-project/sglang/commit/28659dbc779bae5f17eeec9808c3023c6e586968)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-31T08:35:05Z
- **提交信息**: [Refactor] spec: Store cross-step `spec_info` state in pool-indexed relay tables (#63372)

### [abfbe0c](https://github.com/sgl-project/sglang/commit/abfbe0ca76357505d9da8e6630bb3a7a4bf5d267)

- **作者**: amd-zhaoan
- **时间**: 2026-12-31T08:30:13Z
- **提交信息**: [Perf] [AMD] GLM-5.x: One-launch MoE front and striped shared-expert fusion under EP on gfx950 (#61415)

Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: zhaoan12-prc <202579772+zhaoan12-prc@users.noreply.github.com>

### [e072fbb](https://github.com/sgl-project/sglang/commit/e072fbbf375df48db00aa2a2e4dd429e60fde46c)

- **作者**: Raiden Makoto
- **时间**: 2026-12-31T08:21:38Z
- **提交信息**: [Perf] [AMD] GLM5: Use Triton sparse attention for GLM-5.3 on gfx950 (#41615)

Signed-off-by: Raiden-Makoto <Raiden-Makoto@users.noreply.github.com>
Co-authored-by: Raiden-Makoto <Raiden-Makoto@users.noreply.github.com>
Co-authored-by: Thomas Wang <thomawan@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [144028d](https://github.com/sgl-project/sglang/commit/144028daed02ac62810978dbfc4f120f58097644)

- **作者**: Alan Kao
- **时间**: 2026-12-31T08:14:50Z
- **提交信息**: [Fix] [AMD] moe: Restore int4 W4A16 Triton MoE speed on gfx950 with Triton 3.9 (Kimi-K2.5/K2.6) (#56005)

Signed-off-by: Alan Kao <akao@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: YC Yen-Ching Tseng <yctseng@amd.com>

### [a941435](https://github.com/sgl-project/sglang/commit/a9414352e4a9fac24b0b9247648c435ce63d3781)

- **作者**: lming2001
- **时间**: 2026-12-31T08:12:55Z
- **提交信息**: [Refactor] speculative: Allow platforms to override DFlash device validation (#38134)

Signed-off-by: Ming Lei <lming@meta.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [901720a](https://github.com/sgl-project/sglang/commit/901720a650b2df064b1679406cd36747b2db0705)

- **作者**: HeYao
- **时间**: 2026-12-31T08:11:32Z
- **提交信息**: [Test] [NPU] test: Add multimodal asset path constants to test_ascend_utils.py (#63528)

Co-authored-by: HeYao <heyao@example.com>

### [5a10a7f](https://github.com/sgl-project/sglang/commit/5a10a7f20ce5d5c94cdc033d25a88f292245c903)

- **作者**: Vinsmoke86
- **时间**: 2026-12-31T08:06:33Z
- **提交信息**: [Feat] sail: support MegaMoE fused MoE and MegaGate routing [6/N] (#53316)

### [b2c4924](https://github.com/sgl-project/sglang/commit/b2c4924cea18b4af9effe6706e7a342459aa44b8)

- **作者**: qiuhong
- **时间**: 2026-12-31T08:06:20Z
- **提交信息**: [Perf] [NPU] dsa: Eliminate seq_lens D2H sync and simplify AscendDSAAttnBackend metadata (#58695)

Signed-off-by: IceShip <chenqiuhong45@gmail.com>

### [bc8b359](https://github.com/sgl-project/sglang/commit/bc8b359b970879d15b617e99e4ddcdbafa8cf7c9)

- **作者**: Julian
- **时间**: 2026-12-31T08:00:55Z
- **提交信息**: [Perf] gguf: Fuse top-8 MoE route weighting and reduction on CUDA (#62904)

### [dbf34c5](https://github.com/sgl-project/sglang/commit/dbf34c5cfd4855937575718b81c8e3e4c8ee6511)

- **作者**: WangX
- **时间**: 2026-12-31T07:57:25Z
- **提交信息**: [Feat] [Ascend] MiniMax-M3: Enable official MXFP8 weights on A5 (#62455)

Signed-off-by: WangX <111967294+WangX0111@users.noreply.github.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [e981236](https://github.com/sgl-project/sglang/commit/e9812368650a88a52d7576b3cf41c03588266261)

- **作者**: metamergebot
- **时间**: 2026-12-31T07:56:32Z
- **提交信息**: [Perf] [AMD] attention: Opt-in pipelined Triton GQA decode on gfx950 (#63322)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: shub-garg <shub-garg@users.noreply.github.com>

### [bec84e3](https://github.com/sgl-project/sglang/commit/bec84e3341d9511813822834ce029e1ca627f7da)

- **作者**: metamergebot
- **时间**: 2026-12-31T07:56:27Z
- **提交信息**: [Feat] rust-server: Packed base64 JSON for extension prompt columns (#63328)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: jianyuh <jianyuh@users.noreply.github.com>

### [0769663](https://github.com/sgl-project/sglang/commit/07696639aa54810947fd5016de67585bca47af6a)

- **作者**: metamergebot
- **时间**: 2026-12-31T07:55:49Z
- **提交信息**: [Perf] disagg: Batch SWA window-retirement frees and read only the needed metadata scalars on decode commit (#63330)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: fei-xx <135589532+fei-xx@users.noreply.github.com>

### [376a420](https://github.com/sgl-project/sglang/commit/376a4206ee245adbca6b6d5c744a16b88d98bdd8)

- **作者**: metamergebot
- **时间**: 2026-12-31T07:55:43Z
- **提交信息**: [Perf] disagg: Non-blocking pinned metadata readback for SWA state and deferred decode publish (#62908)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: fei-xx <fei-xx@users.noreply.github.com>

### [0d459ca](https://github.com/sgl-project/sglang/commit/0d459cac2274b6a90ace77860a2efbe1cf7e4ec1)

- **作者**: metamergebot
- **时间**: 2026-12-31T07:55:38Z
- **提交信息**: [Fix] disaggregation: Hold back each request's full window when decode has no retraction backup (#62898)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: xiezhq-hermann <xiezhq-hermann@users.noreply.github.com>
Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>

### [2eda9bf](https://github.com/sgl-project/sglang/commit/2eda9bf5a2a2279506820f5c6c4abf2f72a7f721)

- **作者**: metamergebot
- **时间**: 2026-12-31T07:54:31Z
- **提交信息**: [Fix] utils/process: Preserve failure exit status when PID 1 ignores self-SIGKILL (#63331)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: jihuiyang <jihuiyang@users.noreply.github.com>
Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>

### [0232698](https://github.com/sgl-project/sglang/commit/0232698fba8272c959ae9633232ca8ce87c1d379)

- **作者**: metamergebot
- **时间**: 2026-12-31T07:54:27Z
- **提交信息**: [Fix] scheduler: Count the prompt before a confirmed storage span's end as cached in the waiting prefill load (#63127)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>
Co-authored-by: cctry <cctry@users.noreply.github.com>

### [d6a7d16](https://github.com/sgl-project/sglang/commit/d6a7d16bd89176e03a29690286305f4ebc5c7857)

- **作者**: metamergebot
- **时间**: 2026-12-31T07:54:21Z
- **提交信息**: [Feat] rust-server: A u8 multimodal feature tensor (TensorData::U8) (#63111)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: angelayi <angelayi@users.noreply.github.com>

### [999108a](https://github.com/sgl-project/sglang/commit/999108af83c090d81d9028826dac5aee6bc9d439)

- **作者**: dryu-nv
- **时间**: 2026-12-31T07:44:17Z
- **提交信息**: [Fix] ergo: Trim stop strings across reasoning boundaries (#62065)

Co-authored-by: Donghan Ryu <196259677+dryu-nv@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [589cb95](https://github.com/sgl-project/sglang/commit/589cb9573539898674f8a8e0b5d0e83908365327)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-31T07:43:20Z
- **提交信息**: [Fix] hicache: Reject incomplete NIXL cache files (#55296)

Co-authored-by: AEGO-WRJ <2739274113@qq.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [62de876](https://github.com/sgl-project/sglang/commit/62de8762ad2b3c47401e1f917cfc24ed58da9143)

- **作者**: kang0857
- **时间**: 2026-12-31T07:43:03Z
- **提交信息**: [Fix] dflash: Load attention sinks in FP32 for TRT-LLM MHA drafts (#59331)

Co-authored-by: kang0857 <219266925+kang0857@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [bc9197b](https://github.com/sgl-project/sglang/commit/bc9197b1a5953afb372c384e1969f03e5b2878e0)

- **作者**: chaijiacheng888
- **时间**: 2026-12-31T07:41:58Z
- **提交信息**: [Feat] [NPU] Unlimited-OCR-2: Support Unlimited-OCR-2 on Ascend NPU (#58735)

### [b4360da](https://github.com/sgl-project/sglang/commit/b4360da652daa28ef0331aabb9e40e3e7bd78eef)

- **作者**: dryu-nv
- **时间**: 2026-12-31T07:41:31Z
- **提交信息**: [Fix] processor: Preserve inline reasoning for minimax-append-think (#63230)

Co-authored-by: Donghan Ryu <196259677+dryu-nv@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [595e027](https://github.com/sgl-project/sglang/commit/595e0272e7d5e369c2f8a12829c415398e512683)

- **作者**: nvsamlu
- **时间**: 2026-12-31T07:40:51Z
- **提交信息**: [Fix] disaggregation/decode: Admit long prompts under unified memory (#61526)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [fe1d884](https://github.com/sgl-project/sglang/commit/fe1d884c64e9b16545717210c98e7de08c17a39f)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-31T07:40:17Z
- **提交信息**: [Fix] deepseek-v4.1: Accept thinking content parts in assistant history (#60190)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [b26cd40](https://github.com/sgl-project/sglang/commit/b26cd40dd8b841f03178ba616f406fae71111408)

- **作者**: Mick
- **时间**: 2026-12-31T07:28:55Z
- **提交信息**: [Feat] diffusion: Follow free VRAM at runtime with OOM fallback (#63264)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7db4ad3](https://github.com/sgl-project/sglang/commit/7db4ad38f3441b5b76a797ed7fc47ca36ea09b5a)

- **作者**: Zeji Luo
- **时间**: 2026-12-31T07:25:38Z
- **提交信息**: [Chore] [NPU] kernel: Migrate remaining legacy sgl-kernel-npu imports and update Ascend docs (#57982)

### [7097e20](https://github.com/sgl-project/sglang/commit/7097e20d9fc8931a970189063abcb7010a6be82d)

- **作者**: em-dreyer
- **时间**: 2026-12-31T06:59:24Z
- **提交信息**: [Test] mooncake: Keep MooncakeTestServices ports distinct (#56506)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8a753d6](https://github.com/sgl-project/sglang/commit/8a753d6c6080d2e73be601c8b970b652ba60b35a)

- **作者**: nvjullin
- **时间**: 2026-12-31T06:57:10Z
- **提交信息**: [Feat] hicache: Add a direct_kernel IO backend on page_row for MLA/DSA pools (#48340)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [5a773a8](https://github.com/sgl-project/sglang/commit/5a773a873c66151eb17e45c070fdc9bf788d4756)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-31T06:48:08Z
- **提交信息**: [Fix] deepseek-v4.1: Use committed lengths to select compact verify graphs (#58101)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [3af4edb](https://github.com/sgl-project/sglang/commit/3af4edbf53988b71236b94197ca6f2514511061e)

- **作者**: Артем Савкин
- **时间**: 2026-12-31T06:47:36Z
- **提交信息**: [Perf] [NPU] diffusion: Optimize MAGI-2 on Ascend 950 (#62576)

Signed-off-by: OrangeRedeng <sae.20@bk.ru>
Signed-off-by: niehen6174 <1639206518@qq.com>
Co-authored-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: BBuf <35585791+BBuf@users.noreply.github.com>
Co-authored-by: ping1jing2 <32810407+ping1jing2@users.noreply.github.com>
Co-authored-by: niehen6174 <1639206518@qq.com>

### [d2c4095](https://github.com/sgl-project/sglang/commit/d2c4095d47eb02ba0a4d8f6336bbe620e0607d71)

- **作者**: ABan12
- **时间**: 2026-12-31T06:47:22Z
- **提交信息**: [Perf] [NVIDIA] moe: Add A800 BF16 fused MoE config for E=256, N=512 (#52326)

### [cd99f6d](https://github.com/sgl-project/sglang/commit/cd99f6d30bff9a8b17967b7fbbd541011e12d283)

- **作者**: chenxb002
- **时间**: 2026-12-31T06:44:35Z
- **提交信息**: [Feat] [MLU] attention: Support speculative decoding for DSA (#62045)

### [fed7f70](https://github.com/sgl-project/sglang/commit/fed7f70ce3a876d2ab3fb62715de7bb7ca74051d)

- **作者**: titouan_lb
- **时间**: 2026-12-31T06:40:50Z
- **提交信息**: [Doc] server_args: Replace the removed --enable-dp-attention with --attn-dp-size (#61924)

### [cd81b20](https://github.com/sgl-project/sglang/commit/cd81b20cddcdb15094ed4f0d1041f82637a295eb)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-31T06:29:45Z
- **提交信息**: [Fix] dspark: Fit STS temperatures from observed draft acceptance (#57240)

Co-authored-by: ormandj <118061+ormandj@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [fb81322](https://github.com/sgl-project/sglang/commit/fb81322ceae42c27ff269ed9744f57b39a68c541)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-31T06:27:25Z
- **提交信息**: [Perf] [AMD] quark: Add gfx942 W4A16 MoE tiles for GLM-5.4 MXFP4 at TP4 and TP8 (#63239)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [d4fbb17](https://github.com/sgl-project/sglang/commit/d4fbb173a4cd9de072cdb5fa7eacb938212c6fe9)

- **作者**: DarkSharpness
- **时间**: 2026-12-31T06:27:11Z
- **提交信息**: [Fix] mem_cache: Update PrefillAdder calls in test_hybrid_cache_checkpoints_level.py (#63438)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [1c4b857](https://github.com/sgl-project/sglang/commit/1c4b8578011042488be90f4bc720e8227418d831)

- **作者**: Mick
- **时间**: 2026-12-31T06:01:10Z
- **提交信息**: [Fix] diffusion: Fix zero-flag residency auto-tuning (#63278)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [801246f](https://github.com/sgl-project/sglang/commit/801246fec7f0fcafc6c8105554d4ac8dcc4642c4)

- **作者**: sglang-bot
- **时间**: 2026-12-31T05:56:42Z
- **提交信息**: [Chore] [AMD] monokernels: Pin sgl-amd-mono at 3c3d6343 (#63495)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [284d987](https://github.com/sgl-project/sglang/commit/284d98728f4f6c53eea96ce8836c254d12191a41)

- **作者**: Mick
- **时间**: 2026-12-31T05:53:37Z
- **提交信息**: [Doc] diffusion: Keep MAGI-2 launch settings in the cookbook (#63399)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [6c72b02](https://github.com/sgl-project/sglang/commit/6c72b02e581f7a0fa975baadfb2323b413ec9b89)

- **作者**: Kaixi
- **时间**: 2026-12-31T05:31:08Z
- **提交信息**: [Perf] speculative: Enable seedless EAGLE draft CUDA graph for disaggregated decode (#54816)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [4390404](https://github.com/sgl-project/sglang/commit/43904046f32cdd5ffc2be6b7f35062143e647db8)

- **作者**: Yucheng Hu
- **时间**: 2026-12-31T05:25:14Z
- **提交信息**: [Fix] deepseek_ocr: Encode local tiles in the vision tower's dtype (#62034)

### [7befe72](https://github.com/sgl-project/sglang/commit/7befe72e72b80bbbe2234f69f6f1f59832cf24fe)

- **作者**: YAMY
- **时间**: 2026-12-31T05:16:29Z
- **提交信息**: [Feat] hicache: Add --hicache-mamba-size for the host Mamba-state pool (#50956)

`--hicache-mamba-size` sets the size of the host Mamba-state pool in GB per rank, separately from the KV pool. Before, its size followed the device pool ratio or the byte split of `--hicache-size`, so a hybrid model could run out of host state slots while host KV space was still free.

The option is unset by default, and the pools are then sized as before.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [c898767](https://github.com/sgl-project/sglang/commit/c8987673f35d14e2443f47199c15f2d55ac423ee)

- **作者**: Mick
- **时间**: 2026-12-31T05:09:45Z
- **提交信息**: [Fix] diffusion: Omit image response format from nightly video requests (#63389)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [86b8cb2](https://github.com/sgl-project/sglang/commit/86b8cb2bf53254a1f20efed8e894bf68bed7bde5)

- **作者**: syang-genai
- **时间**: 2026-12-31T05:06:05Z
- **提交信息**: [Feat] [SM80] gemm: Add an address-invariant Triton backend for BF16 x BF16 -> FP32 GEMMs (#53591)

Co-authored-by: BruceXcluding <brucexue8853@gmail.com>

### [5ab0f88](https://github.com/sgl-project/sglang/commit/5ab0f883fee05ea346aba7a09f2e1859d3513a7c)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T05:05:54Z
- **提交信息**: [Perf] [NVIDIA] quantization: Add Blackwell 256-bit persistent path for mxfp8_group_quant (#63404)

### [a6f0cf8](https://github.com/sgl-project/sglang/commit/a6f0cf8570033f06e1224db1492085c2bfef8f3c)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-31T05:05:41Z
- **提交信息**: [Fix] compressed-tensors: Pad WNA16 MoE shards so Marlin can run them at tp 2 (#63436)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [cc850c4](https://github.com/sgl-project/sglang/commit/cc850c401af5f97bf43e6db960035c49f0845519)

- **作者**: sam
- **时间**: 2026-12-31T05:02:33Z
- **提交信息**: [Perf] attention: Extend the fused MLA FP8 cast to zero RoPE width (#62675)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [9603b96](https://github.com/sgl-project/sglang/commit/9603b964224f31299fbf5925e56b9a518c8208e3)

- **作者**: Sheng Qiang
- **时间**: 2026-12-31T05:02:20Z
- **提交信息**: [Fix] rotary: Honor per-token cache offsets in CUDA RoPE (#62429)

### [1ba1aed](https://github.com/sgl-project/sglang/commit/1ba1aede2178644edafcad820f354a2dfce4127e)

- **作者**: John
- **时间**: 2026-12-31T05:01:11Z
- **提交信息**: [Perf] [NVIDIA] moe: Tune Triton down projection for E=512, N=80 on H100 (#63418)

### [0323d64](https://github.com/sgl-project/sglang/commit/0323d6453592d975b566cc07ca41728054919ba8)

- **作者**: hachimitu-6221
- **时间**: 2026-12-31T05:00:58Z
- **提交信息**: [Perf] [NVIDIA] moe: Add Blackwell 256-bit v16 path for per_token_quant_ue8m0_scatter (#63406)

### [285c3f9](https://github.com/sgl-project/sglang/commit/285c3f9fe85c6f94d7580b2752dff7982d7830d0)

- **作者**: lizhliang
- **时间**: 2026-12-31T05:00:38Z
- **提交信息**: [Perf] [NVIDIA] moe: Generalize Blackwell MXFP4 prefill MoE to TP/EP shapes and extend decode MoE to M=512 (#61652)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [d93c587](https://github.com/sgl-project/sglang/commit/d93c587f56cf8ac937121edcdb50d3def1940bae)

- **作者**: lizhliang
- **时间**: 2026-12-31T05:00:23Z
- **提交信息**: [Perf] [NVIDIA] comm: Add SM-partitioned macro-wave NVLS pull AR + AttnRes fusion for SM100/SM103 (#61653)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [58f2817](https://github.com/sgl-project/sglang/commit/58f281768e2f66db65f543f0ff9a5d4925013cad)

- **作者**: XL
- **时间**: 2026-12-31T04:59:59Z
- **提交信息**: [Fix] activation: Preserve NaNs in CUDA ReLU2 (#63426)

### [f882207](https://github.com/sgl-project/sglang/commit/f8822070046a0ccfcbe8fd8adfc93458a1df4c1e)

- **作者**: Wookje Han
- **时间**: 2026-12-31T04:55:29Z
- **提交信息**: [Perf] [NVIDIA] muse-spark: Switch fused QK-norm Triton kernel to 1-CTA-per-token (#63117)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [362db32](https://github.com/sgl-project/sglang/commit/362db3213a0a306728923e15a9105a68a6cb0b59)

- **作者**: em-dreyer
- **时间**: 2026-12-31T04:47:11Z
- **提交信息**: [CI] cuda: Add lightweight checkout setup for ephemeral runners (#63016)

### [c4e09c3](https://github.com/sgl-project/sglang/commit/c4e09c36a407d6cfa2450ce470127975b9913d68)

- **作者**: Mick
- **时间**: 2026-12-31T04:47:01Z
- **提交信息**: [Fix] diffusion: Warn once for MAGI-2 mixed-input MXFP8 fallback (#63398)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b4764e8](https://github.com/sgl-project/sglang/commit/b4764e828dcce0c86c2dadd4a347d445ca0d537d)

- **作者**: Ma Mingfei
- **时间**: 2026-12-31T04:46:51Z
- **提交信息**: Revert "[Perf] [CPU] moe: Optimize INT4/MXFP4/FP8 quantized MoE prefill scheduling, Stage 2 pre-unpack, and epilogue (#62369)" (#63440)

### [0a8b631](https://github.com/sgl-project/sglang/commit/0a8b6315cdc4df739ae142e47b43bbba541eda6b)

- **作者**: Mick
- **时间**: 2026-12-31T04:40:21Z
- **提交信息**: [Perf] diffusion: Fuse MAGI-2 single-rank attention sink, pad, perm, and head gate (#62989)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b57aaa8](https://github.com/sgl-project/sglang/commit/b57aaa8a164e55cb1c982896d6b3d7ac356f7f20)

- **作者**: Jermaine Hua
- **时间**: 2026-12-31T03:52:20Z
- **提交信息**: [Perf] diffusion/vae: Balance spatial decode tiles by clipped area (#63257)

### [64d3050](https://github.com/sgl-project/sglang/commit/64d3050a1b2e45695ea2f20803e0c7b68d9317ef)

- **作者**: Simon Yu
- **时间**: 2026-12-31T03:52:08Z
- **提交信息**: [Perf] [NVIDIA] diffusion/minimax-h3: Overlap image encoding with the next request (#63073)

### [0cbf5e9](https://github.com/sgl-project/sglang/commit/0cbf5e9dedd9a968ae90f686385c8f7efaad1024)

- **作者**: WenhaoZhang
- **时间**: 2026-12-31T03:51:56Z
- **提交信息**: [CI] diffusion: Register MAGI-2 Base video and audio tests on four B200s (#63188)

### [05c9ba2](https://github.com/sgl-project/sglang/commit/05c9ba284731532edbdd8307dec072d0e9d05792)

- **作者**: zijiexia
- **时间**: 2026-12-31T03:51:44Z
- **提交信息**: [Perf] [NVIDIA] moe: Tune SM90 short-K Humming W4A8 w2 and fuse swiglu_limit quant (#63349)

### [4124f28](https://github.com/sgl-project/sglang/commit/4124f28aa59dce02263e7cf00f7385489b98dc79)

- **作者**: zijiexia
- **时间**: 2026-12-31T03:51:32Z
- **提交信息**: [Perf] [NVIDIA] layernorm: Enable SM103 TMA mHC Sinkhorn kernel and small-M decode grid on SM90 (#63351)

### [e538f7d](https://github.com/sgl-project/sglang/commit/e538f7db140cf39139aad1fab24b3d8fe227922c)

- **作者**: zijiexia
- **时间**: 2026-12-31T03:51:19Z
- **提交信息**: [Fix] [NVIDIA] moe: Align MXFP4 Humming activation groups with padded expert weights (#63355)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6b7ae60](https://github.com/sgl-project/sglang/commit/6b7ae6084b2ee0aad7b9dcca612c95aa15b83d72)

- **作者**: Daniel Tseng
- **时间**: 2026-12-31T03:47:20Z
- **提交信息**: [Perf] rust-server: Bound queued compressed-body memory in request decompression (#49934)

### [342e64d](https://github.com/sgl-project/sglang/commit/342e64dd6261b3ca732464b5835f2ce370881fa4)

- **作者**: ZhengXR-L
- **时间**: 2026-12-31T03:41:47Z
- **提交信息**: [Feat] [NPU] sampling: Enable Gumbel and SynthID watermarking on Ascend via PyTorch (#61381)

### [2d33cc0](https://github.com/sgl-project/sglang/commit/2d33cc06a7c80a27c8d6bd34e9d51518d54b90aa)

- **作者**: amote-i
- **时间**: 2026-12-31T03:38:49Z
- **提交信息**: [Doc] [NPU] docs: refresh best practices (#63229)

### [42a188d](https://github.com/sgl-project/sglang/commit/42a188d6acf950c7495b587db0f492b2b9ff2548)

- **作者**: iridiumine
- **时间**: 2026-12-31T03:34:49Z
- **提交信息**: [Perf] [NPU] dsv4: allow the device seq_lens path on A3 for V4.1 (#63153)

### [13501c9](https://github.com/sgl-project/sglang/commit/13501c9a912f52485718974a77873becdd7cb940)

- **作者**: Butterfingrz
- **时间**: 2026-12-31T03:27:23Z
- **提交信息**: [Perf] [NVIDIA] diffusion/fp8_fa_sm120: Optimize Ulysses FP8 quantize-pack and accept packed QKV views (#63318)

Signed-off-by: 13524387014@163.com

### [58f8575](https://github.com/sgl-project/sglang/commit/58f8575094d329ba058c1f1b23cd34bbccca4fb9)

- **作者**: zijiexia
- **时间**: 2026-12-31T03:25:45Z
- **提交信息**: [Perf] [NVIDIA] quantization: Emit TMA-aligned col-major FP32 scales directly on SM90 (#63348)

### [2d3711d](https://github.com/sgl-project/sglang/commit/2d3711d1de03b3d687030e083dcf1a447d58e7ee)

- **作者**: hanwlax
- **时间**: 2026-12-31T03:24:07Z
- **提交信息**: [Fix] [NPU] dspark: Fix attribute typo in DSpark target-verify graph capture (#63375)

### [6fa9e83](https://github.com/sgl-project/sglang/commit/6fa9e832c1de3877d8f75a408cb5c20f3b5c8977)

- **作者**: sam0532
- **时间**: 2026-12-31T03:04:45Z
- **提交信息**: [Fix] moe: Mask padded rows across fused shared-expert columns (#63315)

Signed-off-by: sam0532 <19176223762@163.com>

### [db08305](https://github.com/sgl-project/sglang/commit/db083055f1f6f7220ef0b279314b98c31f68fe62)

- **作者**: zijiexia
- **时间**: 2026-12-31T03:04:37Z
- **提交信息**: [Perf] [NVIDIA] distributed: Enable SM90 fused AR-mHC post-combine for TP MoE with 2-shot/multicast dispatch (#63352)

### [b23d0b5](https://github.com/sgl-project/sglang/commit/b23d0b5c3aa24cbb543344e516116b5810f2e8af)

- **作者**: Shri Rajamanikandan Vasudevan
- **时间**: 2026-12-31T03:04:29Z
- **提交信息**: [Perf] [NVIDIA] qwen3: Relax prefill QK-norm/RoPE gates and clamp negative positions (#62317)

Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>

### [15ba55d](https://github.com/sgl-project/sglang/commit/15ba55d1a9a0584f270b478935a4e367f442c366)

- **作者**: Chunan Zeng
- **时间**: 2026-12-31T03:04:20Z
- **提交信息**: [Perf] [NVIDIA] mamba: Skip SSD chunk scan autotune tiles that exceed shared memory (#63356)

### [eea4692](https://github.com/sgl-project/sglang/commit/eea469271c3e677347dd8b82fba3346e8109f06b)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-31T03:00:00Z
- **提交信息**: [Doc] cookbook: Update Ling-3.3-flash image to lmsysorg/sglang-nightly:dev (#63383)

Use `lmsysorg/sglang-nightly:dev` in the Ling-3.3-flash installation examples and Docker commands for GB300, B300, B200 and H200, and update the installation support link to merged #62981.

Co-authored-by: 然少 <panghaoran.phr@antgroup.com>
Co-authored-by: 文贤 <luoyuan.luo@antgroup.com>
Co-authored-by: 宝文 <dengbowen.dbw@antgroup.com>
Co-authored-by: 体伟 <tiwei.btw@antgroup.com>
Co-authored-by: 焕先 <yz262713@antgroup.com>
Co-authored-by: 悠扬 <youyang.zmy@antgroup.com>
Co-authored-by: 文赋 <zibin.zb@antgroup.com>
Co-authored-by: 皓圣 <qiudayu.qdy@antgroup.com>
Co-authored-by: 浩也 <henry.tjf@antgroup.com>
Co-authored-by: 翎悦 <vito.yy@antgroup.com>

### [f836499](https://github.com/sgl-project/sglang/commit/f8364994b32b43634beb8d8f77085285e44a3d01)

- **作者**: pllimax
- **时间**: 2026-12-31T02:58:05Z
- **提交信息**: [Test] [NPU] glm5.3: Widen PD accuracy case startup timeouts (#63388)

### [83ae3cb](https://github.com/sgl-project/sglang/commit/83ae3cb681fcac88b53b04ec0f3018958eec87c3)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-31T02:53:58Z
- **提交信息**: [CI] permissions: Grant xiedeyantu CI permissions (#63393)

### [e742a72](https://github.com/sgl-project/sglang/commit/e742a7225fc377f656c6c7b762b468518b40b1de)

- **作者**: ashwini rathi
- **时间**: 2026-12-31T02:52:18Z
- **提交信息**: [CI] [Intel] ci/xpu: Skip building the unused Rust server extension in XPU CI (#63149)

### [88ad7f0](https://github.com/sgl-project/sglang/commit/88ad7f0821effec2515674613d1519dc79fae9ae)

- **作者**: pengyanai
- **时间**: 2026-12-31T02:48:54Z
- **提交信息**: [Perf] [NVIDIA] gemm: Add tuned NVIDIA RTX 6000D [32, 32] block-FP8 GEMM configs (#62446)

### [c1e7b39](https://github.com/sgl-project/sglang/commit/c1e7b3947665a0a3ad3ad8f7c6a1eab5a80efd87)

- **作者**: Shuwen Wang
- **时间**: 2026-12-31T02:44:31Z
- **提交信息**: [Fix] linker: Preserve restored checkpoints across short extends (#59267)

### [a7360de](https://github.com/sgl-project/sglang/commit/a7360de5cbc5a092e4e8cdf546c332a9903edb0b)

- **作者**: Ziru
- **时间**: 2026-12-31T02:44:12Z
- **提交信息**: [Fix] [CPU] PP: Fix deadlock when using Pipeline Parallelism on the CPU. (#58687)

Co-authored-by: Niu Ziru <niuziru@a4bf018d3341.jf.intel.com>

### [48fe42e](https://github.com/sgl-project/sglang/commit/48fe42ec2dcc0bc119a30bf27ef07158071f9e68)

- **作者**: Sheng Qiang
- **时间**: 2026-12-31T02:43:41Z
- **提交信息**: [Fix] rotary: Fix off-by-one long-table threshold in Phi3LongRoPEScaledRotaryEmbedding (#59674)

Signed-off-by: Thysrael <thysrael@163.com>

### [35961a9](https://github.com/sgl-project/sglang/commit/35961a96bd46e3ebd5b97042e7414b4911648f47)

- **作者**: Wookje Han
- **时间**: 2026-12-31T02:43:32Z
- **提交信息**: [Perf] [NVIDIA] muse-spark: Enable TP8 unpooler GEMM+AG on SM107 (#63309)

### [5263cfa](https://github.com/sgl-project/sglang/commit/5263cfa5794b1562c2e6b37d633a231977032e38)

- **作者**: ashwini rathi
- **时间**: 2026-12-31T02:41:55Z
- **提交信息**: [Fix] [Intel] distributed: Keep oneCCL's Arc all-reduce off with attention DP (#62858)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [73af286](https://github.com/sgl-project/sglang/commit/73af2863ebf18273684378a66ae0a70f123bb1ff)

- **作者**: Soetdit
- **时间**: 2026-12-31T02:37:35Z
- **提交信息**: [Feat] hicache: Store attention TP pages with Mooncake PiecePut (#58785)

Co-authored-by: OpenAI Codex <codex@openai.com>

### [07f371d](https://github.com/sgl-project/sglang/commit/07f371da6ed60f93109217603ab9a71949f4177e)

- **作者**: Ma Mingfei
- **时间**: 2026-12-31T02:37:14Z
- **提交信息**: [Perf] [Intel] gemm: Unify weight_packed_linear with Split-K/arbitrary OC and add linear_bf16_fp32_cpu (#63118)

### [e074dbe](https://github.com/sgl-project/sglang/commit/e074dbe47cad15618ff8774c21f10dbba608f3bd)

- **作者**: Ma Mingfei
- **时间**: 2026-12-31T02:30:57Z
- **提交信息**: [Perf] [CPU] shm: Optimize x86_64 shm_allreduce with per-thread sync and AVX-512 (#62929)

### [6bc93d1](https://github.com/sgl-project/sglang/commit/6bc93d1926f6df8b8c1ab0802ba66f6823c04bcb)

- **作者**: Mick
- **时间**: 2026-12-31T02:28:37Z
- **提交信息**: [Feat] diffusion: Add heterogeneous async/streaming stage execution and MediaEncodeStage (#61031)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1a2aede](https://github.com/sgl-project/sglang/commit/1a2aede72951529063e3f5aff4540892108dbd1b)

- **作者**: Sheng Qiang
- **时间**: 2026-12-31T02:28:27Z
- **提交信息**: [Fix] rotary: Support mrope_interleaved_glm in MRotaryEmbedding native path and Triton kernel (#59680)

Signed-off-by: Thysrael <thysrael@163.com>

### [b5a4d74](https://github.com/sgl-project/sglang/commit/b5a4d74dd17543e0a357dddf4089f5ee35f103ad)

- **作者**: Chunan Zeng
- **时间**: 2026-12-31T02:28:17Z
- **提交信息**: [Perf] moe: Enable FlashInfer sentinel dispatch for small batches with BF16 or FP16 routing weights (#62142)

### [29a7c88](https://github.com/sgl-project/sglang/commit/29a7c88025725ae0472d5d69abf70eeef9b138fa)

- **作者**: Chunan Zeng
- **时间**: 2026-12-31T02:28:07Z
- **提交信息**: [Perf] DFlash: Reduce Triton recompilation for Mamba commit preparation (#62075)

### [e909456](https://github.com/sgl-project/sglang/commit/e909456472c0f60129cfd9a3f0ed54d8f935a966)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-31T02:27:57Z
- **提交信息**: [Perf] kernels/moe: Optimize post_reorder_deepgemm launch grid and TOPK specialization (#63336)

### [b18fb00](https://github.com/sgl-project/sglang/commit/b18fb003d8788abbe21900977c66433145b97c30)

- **作者**: Richard Wang
- **时间**: 2026-12-31T02:27:47Z
- **提交信息**: [Fix] diffusion: Avoid a TP2 hang when one rank fails peer setup (#63104)

### [8674100](https://github.com/sgl-project/sglang/commit/86741003298a5de9fe0e38a045159f28a94206b5)

- **作者**: Ge Zhang
- **时间**: 2026-12-31T02:26:48Z
- **提交信息**: [Perf] nemotron_decision: Serialize shared state once per request (#61720)

Signed-off-by: Ge Zhang <65587120+Gwatermelon@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [c52bca3](https://github.com/sgl-project/sglang/commit/c52bca3aa73d158e6242b20202874c11e4e1ee05)

- **作者**: Weiliang Liu
- **时间**: 2026-12-31T02:25:52Z
- **提交信息**: [Feat] pd-disaggregation: Support decode_allocation_policy and emit gRPC PrefillStarted event in Rust server (#58704)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [35f0dd7](https://github.com/sgl-project/sglang/commit/35f0dd7cbedfb161ebaa78cf72bc8f1b9cc947e7)

- **作者**: Jungjun Hur
- **时间**: 2026-12-31T02:24:48Z
- **提交信息**: [Fix] [SM100] flashinfer-autotune: Skip solo warmup forward on elastic-EP joiners (#56728)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [825dab8](https://github.com/sgl-project/sglang/commit/825dab85238ab379cbcd6eeeca981ddb95bad3ae)

- **作者**: DeepSleep
- **时间**: 2026-12-31T02:24:22Z
- **提交信息**: [Feat] [NPU] moe: Support Ascend DWDP with composite VMM weights (#40998)

### [f6b6967](https://github.com/sgl-project/sglang/commit/f6b69677aea3dde4f58cb7fa0ff1176a9be60d4b)

- **作者**: Jinyan Yi
- **时间**: 2026-12-31T02:19:24Z
- **提交信息**: [Fix] [NPU] attention: Support long FP8 sparse KV tables and share PD decode capacity (#61820)

### [0457ac3](https://github.com/sgl-project/sglang/commit/0457ac3d91a299bc9e15ebfd415d5185816ce532)

- **作者**: Brayden Zhong
- **时间**: 2026-12-31T02:17:43Z
- **提交信息**: [Fix] diffusion: Patch the lazy RoPE import in the HiDream dispatch test (#63294)

### [186cbe2](https://github.com/sgl-project/sglang/commit/186cbe26dcf3de10f97a86a8295cd824ae2ce2d1)

- **作者**: Mick
- **时间**: 2026-12-31T02:16:12Z
- **提交信息**: [Fix] diffusion: Fix TP/GQA auto-SP & FSDP mesh checks and unify P2P ring attention (#63212)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [13017fa](https://github.com/sgl-project/sglang/commit/13017fa037262d9a7b8400ca438781f657b956e4)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-31T02:02:06Z
- **提交信息**: [Refactor] model_runner: Own per-runner execution_config (#62381)

### [62d066b](https://github.com/sgl-project/sglang/commit/62d066b87697753d184b24b0790d3c9ed3e1719d)

- **作者**: elvischenv
- **时间**: 2026-12-31T01:46:26Z
- **提交信息**: [Feat] nemotron_shortcut: Serve SDSA with NVFP4 KV cache and index keys (#57869)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [b582027](https://github.com/sgl-project/sglang/commit/b5820279c2c9a9369267bd3cfa53ce9ebe56a801)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-31T01:24:37Z
- **提交信息**: [Fix] dsv4: Fix test_topk_v2_plan_b200 import of jit_cuda_version after #61882 (#63376)

Co-authored-by: Claude <noreply@anthropic.com>

### [fadba32](https://github.com/sgl-project/sglang/commit/fadba3274166037c9af1e2683ea2274bda65405d)

- **作者**: Lee Nau
- **时间**: 2026-12-31T00:52:04Z
- **提交信息**: [Chore] [NVIDIA] deps: Bump MSA to 6cf1665 for SM107 decode (#60576)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [812439d](https://github.com/sgl-project/sglang/commit/812439d563daaf45379f5db6fd5f85552bd77106)

- **作者**: dryu-nv
- **时间**: 2026-12-31T00:51:31Z
- **提交信息**: [Fix] rust: Split Muse Glimmer recipient channels in native chat responses (#63023)

Co-authored-by: Donghan Ryu <196259677+dryu-nv@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [907eab4](https://github.com/sgl-project/sglang/commit/907eab4df0cf1507d11df214226b3f63f91b4439)

- **作者**: Vico Chu
- **时间**: 2026-12-31T00:42:00Z
- **提交信息**: [Feat] router: Add opt-in OpenTelemetry tracing over OTLP (#56947)

Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [d4f7560](https://github.com/sgl-project/sglang/commit/d4f7560486d5768454cf348db4d33988517b90c7)

- **作者**: Alan Tang
- **时间**: 2026-12-31T00:39:44Z
- **提交信息**: [Perf] processor: Avoid cloning GenerateMetaInfo on every chat streaming frame (#62826)

Signed-off-by: Alan Tang <jmtangcs@gmail.com>

### [a43c263](https://github.com/sgl-project/sglang/commit/a43c263eb265d9ffa94fe3e754fd51dab75ff639)

- **作者**: Terence Fan
- **时间**: 2026-12-31T00:38:37Z
- **提交信息**: [Fix] sgl-router: Accept Anthropic thinking display updates (#54428)

Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [e51de44](https://github.com/sgl-project/sglang/commit/e51de448abec7d12ccafb7024fb7347a9db61275)

- **作者**: Yuwei An
- **时间**: 2026-12-31T00:30:16Z
- **提交信息**: [Perf] model_executor: Add VerifyMetadataRunner to overlap graph-captured target-verify metadata prep (#53966)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e825041](https://github.com/sgl-project/sglang/commit/e825041ab493797a57d859945fac6920783c4519)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-31T00:28:12Z
- **提交信息**: [Chore] lint: Remove DeepEP v2 trace flags and block runtime print() calls (#63364)

### [f552f1b](https://github.com/sgl-project/sglang/commit/f552f1bdeea017d624c0c4d12e46e119e5bc2bb2)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-31T00:14:59Z
- **提交信息**: [Perf] [AMD] mistral-large-4: Add tuned gfx942 GEMM rows for TP8 (#62943)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2027-01-01
**监控日期**: 2026-12-31
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1333
- **最后更新**: 2026-12-31T05:25:36Z

## 提交统计

- **昨日提交总数**: 94
- **提交者数量**: 2
- **主要提交者**: ErnestW2019, DefTruth

## AI分析总结

# vipshop/cache-dit 昨日提交分析总结

## 一、主要更新类型

昨日共 94 个提交，以**功能新增**和**Bug修复**为主，辅以测试加固、文档更新、重构与 CI 修复。核心围绕四条主线：SVDQ 量化全链路、分布式并行健壮性、新模型适配、生产就绪度提升。

## 二、关键变更点

**SVDQ 量化链路成为重心**。流式后训练量化（PTQ）与动态量化（DQ）整条打通：校准侧车保存每层激活 span，转换时永不运行校准前向、不物化浮点模型，仅处理 O(K) 的 span 向量与有界权重切片，并可从 meta 设备推导缓冲布局。侧车路径与 calibrate_fn 路径位级一致，manifest 携带拓扑与 SHA-256 digest 绑定，resume 不匹配即 fail-closed。运行时张量并行为所有 SVDQ 家族实现 legacy DTensor 与 native zero-DTensor 双路径 TP，配合 colwise 权重跨度预归约，使量化转换与推理同时受内存约束并可跨卡扩展。配套修复包括 rowwise bias 归属、K padding 输入轴补齐、跨 rank 故障传播、auto-precision 记录自洽性等边界问题。

**自动精度（AP）产品化**：新增 AP-6 梯度归因策略（S0-S5 管线接入）、分布式 AP-2、字节级篡改检测的计划报告校验、设备峰值差额计费（`_DevicePeakTracker`），以及缓存 v2 校准挂起契约。

**并行与缓存健壮性**：Ring attention 后端 LSE 校验、CP 与 CPU/layerwise offload 组合、vae_world_size 递归修复、版本比较改用 PEP 440；`restore_parallelism` 语义保证外部并行状态不被引擎改写；steps_mask 支持 1/3/5/7 步短调度且 `python -O` 行为一致；cache v2 对 Fn_compute_blocks 覆盖 fail-closed，核心保证"缓存后输出要么 bit-identical 要么显式报错"。

**新模型适配**：Wan2.2-TI2V-5B、Ideogram 4.6、FLUX.2 Klein KV-cache、GLM-Image CP、Qwen2.5-Omni TE-P、FluxPipeline CFG 并行、MAGI-2 482B 基模型（TP8 打包 NVFP4 专家流式处理）等，`formal_*` 重命名为 `base_*`（未发布符号，无版本影响）。SGLang MAGI-2 缓存兼容探针拓展了生态集成。

**服务端与 CI**：serve 有界关闭/历史、launcher SIGKILL 升级、Ray shutdown 异常恢复、serve CPU lane、DMD 精度守卫、planner 前缀顺序守卫、TP 测试工程化（`fork_rng` 隔离、NCCL 端口重试、跨 rank 失败同步）。

## 三、项目影响

- **量化从可实验走向可生产**：侧车机制使 PTQ 与校准解耦，长时任务可恢复、可审计；流式逐层量化显著降低 DiT 权重量化的显存门槛。
- **失败模式收紧**：多处从静默降级/死锁改为带指引的 ValueError，SVDQ PTQ、tp_overlap 缺 spec、设备无 CUDA 等场景显式拒绝而非静默跳过。
- **兼容面扩大**：新模型的 TE-P/VAE-P/CP/TP/CFG 组合均有实测加速记录（FLUX.1 cfg=2 达 1.98x、Wan TI2V 1.59x vs 1.94x）；允许 diffusers 惰性布局提示，降低集成摩擦。

## 四、值得关注的技术点

契约式并行适配（按 pipeline 类名 dispatch、sequential CFG 契约）、bit-exact 验证方法论（PSNR=inf/SSIM=1.0、analytic 参考值）、"grace period → 强制终止"的统一有界关停模式、侧车 mmap 克隆防污染、种子确定性与测量裕度阈值等，均体现了对确定性与严谨性的高要求。

## 五、整体发展影响

cache-dit 正同时推进**模型覆盖面**、**生产就绪度**、**语义正确性**三条主线，集中补齐了"量化 × 并行 × 有界内存"的交叉地带，推动项目从推理加速库演进为具有严格契约、广泛模型支持和完整 CI 守护的生产级 DiT 推理基础设施。后续缺口包括 SVDQ PTQ 校准跨度支持（当前 fail-closed）及 AP 策略在更广 TP/CP 拓扑上的放开。

## 详细提交记录

### [55e8f75](https://github.com/vipshop/cache-dit/commit/55e8f75f640c10d8ea3534e22c0c20d675e9d6b9)

- **作者**: DefTruth
- **时间**: 2026-12-31T23:20:26Z
- **提交信息**: fix(distributed): fix vae_world_size recursion and deduplicate text encoder lookup (#1656)

* fix(distributed): fix vae_world_size recursion and deduplicate text encoder lookup

* test(distributed): tighten vae_world_size guard and clarify TE heuristic docs

### [69e5a80](https://github.com/vipshop/cache-dit/commit/69e5a80bf593fc2b28dd8f945ee9e9acd4153dbc)

- **作者**: DefTruth
- **时间**: 2026-12-31T20:14:15Z
- **提交信息**: fix(stability): repair post-merge Distributed and Serve CPU lane regressions (#1706)

* fix(distributed): import rearrange inside FLUX.2 restore closure

* test(serve): yield and use ASGI 2.4 in pin release failure test

### [293aba6](https://github.com/vipshop/cache-dit/commit/293aba635cb9c6a44a94ed99961284532e554823)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:46:28Z
- **提交信息**: feat(cli): add Wan2.2-TI2V-5B (T2V/I2V) generate selectors (#1704)

Register wan2_2_ti2v_5b (WanPipeline, T2V) and wan2_2_ti2v_5b_i2v
(WanImageToVideoPipeline, I2V) for the single-transformer TI2V-5B
checkpoint: lazy float32 AutoencoderKLWan loader, 24 fps native
writer, official 704x1280x121f/50-step defaults, and the
WAN_2_2_TI2V_DIR env mapping. No shared adapter/planner changes
(the Wan adapter already covers the single-transformer
expand_timesteps layout with has_separate_cfg=True and 2D
per-token timesteps).

Answers #358 with a default-size measured breakdown: the
user-observed 23/50 cached steps reproduce exactly; v1 Fn=4/Bn=0
keeps 60.1% block volume and cache only touches the 93.8%
transformer share (121-frame VAE decode + text encode are fixed
~6.2%), giving 1.59x (36.9%) vs 1.94x (236.2s) for the recommended
DBCache v2 fn=1 row. Controls: mc=0 bitwise identical (121/121
frames), rdt=1e9 strong-hit (45/45). All non-bit-exact rows land
below the acceptance bands (bf16 50-step chaotic sensitivity,
single-GPU compile drifts equally) - reported as findings, no
threshold lowered.

Tests: base-venv test_cache_v1_models.py 17 passed (14 existing +
3 new covering selector metadata / adapter defaults /
single-transformer CFG with 2D timesteps, no einops/accelerate);
docs README + NVIDIA_GPU rows; mkdocs strict; workflows untouched.

### [a8fc7a3](https://github.com/vipshop/cache-dit/commit/a8fc7a36c26f3ceadb535eae550e8a7d0021dca7)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:46:16Z
- **提交信息**: Add TE-P planner for the Qwen2.5-Omni thinker and verify Kandinsky S2V VAE-P (#1703)

- Register Qwen2_5OmniTensorParallelismPlanner under the exact class-name prefix so the
  17GB Qwen2.5-Omni thinker (Kandinsky S2V main text encoder) shards under
  --parallel-config 'tp=2,text=true'; the per-layer plan is shared with the Qwen2.5-VL
  planner (identical decoder layout) and the Qwen2_5_VL* planners are untouched.
- Activate the planner via one safe import in text_encoders/planners.py.
- Append CPU tests to the Kandinsky S2V adapter file: registry matching without
  intercepting Qwen2_5_VL, real tiny Omni decoder-layer plan keys, and a two-rank gloo
  TP2 parity test on a tiny real thinker with DTensor placement assertions.
- Record the verified TE-P / VAE-P rows (selector default 768x512x125f, 50 steps) in
  the support matrix and the RFC tracker.

### [ec6c500](https://github.com/vipshop/cache-dit/commit/ec6c50062a8414efef660c1c051dccdedf355606)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:46:04Z
- **提交信息**: feat(distributed): add FluxPipeline to the CFG parallel adapter whitelist (#1701)

FluxPipeline runs its two classifier-free-guidance branches as two
sequential transformer calls in the denoising loop (cond first, then
uncond under diffusers' do_true_cfg), which matches the audited
sequential CFG contract. Register an explicit flux adapter and extend
the sequential contract with flux-specific branches: encode_prompt
returns three values (embeds, pooled projections, positional ids) and
the uncond replay replaces all three text conditions
(encoder_hidden_states, pooled_projections, txt_ids). The activation
check mirrors diffusers' do_true_cfg condition (true_cfg_scale > 1
with a negative prompt or a full negative embeddings pair). All
previously registered adapters are unchanged, dispatch still matches
the exact pipeline class name, and sequential callbacks stay rejected.

Verified on FLUX.1-dev 1024x1024/28 steps: cfg=2 via torchrun doubles
the single-GPU double-branch throughput (1.98x) with bit-identical
outputs (PSNR=inf, SSIM=1.0) against the single-GPU reference on both
seeds; a forward-counting spy proves each rank executes exactly one
native transformer forward per step with branch inputs matching the
reference call order; DBCache v1 composes with cfg=2 (real cache
hits recorded by Cache Steps).

### [347e5da](https://github.com/vipshop/cache-dit/commit/347e5daa28859e676bef343479a4b241e02eb1cb)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:45:51Z
- **提交信息**: fix(cli): bound local launcher shutdown with SIGKILL escalation (#1698)

* fix(cli): bound local launcher shutdown with SIGKILL escalation

The local parallel launcher's finally block terminated the workers that had
not exited yet and then waited on them without a timeout, so a single worker
that ignores SIGTERM -- one stuck in NCCL or DataLoader teardown, for example
-- hung the launcher's shutdown forever, including on Ctrl-C and rank
failures that must exit.

Terminate the pending workers, wait for each one for a bounded grace period,
and SIGKILL the ones that are still alive afterwards. The success path (all
ranks exit 0) is unchanged, and the helper reads the grace period from a
module constant at call time.

* test(cli): assert launcher grace constant is forwarded

Pin the shutdown grace period plumbing with a spy instead of relying on
wall-clock margins: the end-to-end launcher test now records the
grace_seconds its shutdown helper receives and asserts it equals the
monkeypatched module constant, so hard-coding the grace period inside
_run_local fails the suite deterministically. Also rename the test-local
ready-file environment variable to a neutral name.

### [90d841b](https://github.com/vipshop/cache-dit/commit/90d841bff3618e6eec67779155456906e2136171)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:45:38Z
- **提交信息**: test(distributed): guard planner prefix order and Wan VACE CP plan (#1696)

### [08fb1db](https://github.com/vipshop/cache-dit/commit/08fb1db63398aaeb6eff639053f2bfec4c5cb98d)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:45:25Z
- **提交信息**: fix(auto): restore explicit generators around eager probes (#1695)

Eager probes driven by `probe_fn` or a callable `probe_inputs` run caller
code that may sample tensors from an explicit `torch.Generator`, which
`torch.random.fork_rng` does not cover, so every later same-seed generation
differed from a run without auto. The deferred probe already restored such
generators; the eager paths did not.

- Add an optional trailing `probe_generators` field to `AutoBlockAdapter`.
  With the default `None` every path keeps the previous behavior; when
  passed, the listed generators (plus any generator found inside the
  resolved `probe_inputs` container) are snapshotted around the probe and
  restored before the real inference.
- Share the generator collection and snapshot logic between the eager and
  deferred probes by moving `_explicit_generators` into
  `auto_block_adapters.py` and adding a `preserve_generator_states` context
  manager; the deferred capture now uses the same helper with identical
  semantics.
- Document the deferred probe's extra first-inference front-half cost
  (scheduler timesteps are set twice) and the new eager opt-in in
  `docs/user_guide/CACHE_API.md`.

### [b69ff70](https://github.com/vipshop/cache-dit/commit/b69ff700af1d960d9b68a97882330bd9ae467f3d)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:45:06Z
- **提交信息**: fix(compat): relative skip-dir filtering in scan_refs and vLLM-Omni probe (#1693)

- scan_refs.py: skip only directory segments relative to the scan root so a
  downstream checkout living under .tmp/ is no longer scanned as empty
- add scripts/probe_vllm_omni.py: CPU contract probe for vLLM-Omni's private
  cache-dit surface (import face, call-face kwargs, lifecycle private state,
  CachedAdapter.apply path, pipe-class marker dance, --repo binding resolution)
- add references/vllm-omni-compatibility.md and wire it into SKILL.md (Step 4c)
- append CI gate tests to tests/api/test_unified_params.py (three-state
  scan_refs test, probe positive and fault-injection tests)

### [75ecdd2](https://github.com/vipshop/cache-dit/commit/75ecdd24591b3d4f9c7f89c5ebd4cf0b8d729184)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:44:54Z
- **提交信息**: fix(distributed): compose CP with CPU offload and layerwise offload (#1689)

* fix(distributed): compose CP with CPU offload and layerwise offload

Add diffusers ParallelConfig duck-typing for context-parallel models so enable_model_cpu_offload's tensor-parallel guard no longer crashes with AttributeError; hybrid CP+TP records its TP config and stays rejected. Cover CP x layerwise/CPU offload hook composition with CPU-only contract tests and document the verified combinations (#316).

* test(distributed): cover hybrid CP TP offload guard wiring

### [2e757dc](https://github.com/vipshop/cache-dit/commit/2e757dc1b92337d95e1c468dfac573595392016f)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:44:42Z
- **提交信息**: ci: add serve CPU workflow and declare serving httpx dependency (#1686)

* ci: add serve CPU workflow and declare serving httpx dependency

Add .github/workflows/serve-cpu-tests.yml, a CPU-only lane for tests/serve
(FastAPI TestClient, OpenAI-compatible image/video protocol, request mapping,
response encoding) plus eight CLI suites none of the five shared CPU lanes
collect: test_model_path_cli, test_parallel_launcher, test_attn_params,
test_set_attn_backend, test_env, test_cuda_alike, test_package_metadata and
test_adaln_plan. The lane installs CPU-index torch, the serving extra, the
OpenAI SDK and ffmpeg (for ffprobe) because tests/serve/test_video.py parses
the served payload with openai types and probes the real mp4 output, verifies
torch.version.cuda is None, and gates every pytest step on the install and
verify outcomes.

Declare httpx>=0.23.0 in the serving extra, add the structural contract
tests/serve/test_ci_lane_contract.py for the new lane, and sync the
cache-dit-ci-workflows skill to 13 workflows and 325 test files.

* test(ci): freeze serve CPU lane file list in contract check

Add FROZEN_EXTRA_FILES with the eight api test paths the serve lane
collects and assert the workflow-derived targets still include every one
of them, with an inline negative control, so dropping a file from the
workflow can no longer pass through the derived set alone. Also assert
the dedicated pytest serve step exists and that each TEST_FILES loop step
captures pytest failures and exits non-zero.

Update the ci-workflows skill to the measured 326 test files (325 before
this PR's contract test).

### [376018f](https://github.com/vipshop/cache-dit/commit/376018ff2ea357b842d71a6e3ec55082769d7767)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:44:29Z
- **提交信息**: test(cache): guard DMD precision assertions in CI (#1685)

* test(cache): guard DMD precision assertions in CI

- migrate deterministic CPU numeric precision tests for DMD from the uncollected tests/api/test_dmd_svd_precision.py into the collected tests/api/test_dmd_config.py (low-rank SVD RNG isolation/determinism, Taylor anchor ladder, shape reset, hand-derived least-squares amplitude, fractional-horizon oscillatory batch, parameter/precision validation)
- strengthen weak BeziCast assertions with exact numeric invariants (low-precision linear ramp, per-stream independence, post-shape-change float64 twin comparison)
- three single-point semantic mutations in dmd.py (horizon exponent scale, propagator operand shift, history reconstruction slice) are each caught by the new assertions; src tree unchanged

* test(cache): use analytic Bezicast reference in guard tests

- replace the same-source float64 twin expectation in test_shape_and_dtype_change_clear_fifo_only with the independent analytic reference 3.8719907760998735 (b^T (A^T A + 0.5 I)^-1 A^T Z); it now fails under a query-scaling mutation (B1) that the twin could not catch
- wrap the low-rank SVD caller-RNG test in fork_rng so it does not leak global RNG state (still catches the missing-isolation mutation)

### [73fb436](https://github.com/vipshop/cache-dit/commit/73fb436214d13cd3625e7742a69f0dd1a64b768d)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:44:16Z
- **提交信息**: feat(caching): support FLUX.2 Klein KV-cache model in cache v2 (#1683)

- Add an explicit KV-mode contract for FLUX.2-Klein-KV transformers (detected by their
  Flux2KV attention processors): extract is forced to compute every block without
  recording ref-token residuals, cached passes reuse the prefix state, and the KV model
  requires cache v2 so explicit v1 fails closed instead of silently producing wrong images.
- Add an optional BlockAdapter.required_cache_mode field (default None, not part of
  strify) that resolves an unspecified mode to the required mode and rejects conflicts,
  including the auto=True inheritance path.
- Prefer checkout-local example images in the FLUX.2-Klein-KV CLI default entry, with the
  existing CACHE_DIT_DIR override and URL fallback kept.
- Reject context parallelism for the FLUX.2-KV transformer in the Flux2 CP planner with a
  clear ValueError (its KV attention path does not participate in CP all-to-all); defer the
  einops import so the planner module stays importable in the CPU CI lane.
- Add FLUX.2-Klein-KV CPU contract tests and mark the KV row Hybrid Cache as supported in
  the NVIDIA GPU matrix (CP remains unsupported).

### [3535318](https://github.com/vipshop/cache-dit/commit/353531800699ad7f477f3aafce97c1b20c2390be)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:44:03Z
- **提交信息**: fix(serve): bound shutdown and history, harden CLI env parsing (#1680)

* fix(serve): bound shutdown and history, harden CLI env parsing

VideoJobManager.close waits a bounded grace period, then cancels stuck
jobs and returns; interrupted jobs are marked failed with code cancelled,
and the app lifespan always closes the engine even if videos.close fails.

Terminal video jobs and image records are bounded by max_history (default
256) with download pinning so in-flight reads keep their files, and output
record ids reuse the uuid in their file names.

New opt-in serve flags, disabled by default: --max-queue-depth (HTTP 429),
--request-timeout (HTTP 504, execution-slot wait only),
--shutdown-grace-timeout (5.0) and --max-history (256).

CACHE_DIT_ENABLE_LOGGERS_SUPPRESS accepts 1/true/yes and 0/false without
raising at import; generate keeps its unset-default suppression.

* fix(serve): guard store concurrency and always release image pins

OutputStore now serializes index updates, pin counts, eviction and unlink
under a threading.RLock because save runs in worker threads, release_content
in Starlette's thread pool and acquire/drop on the event loop.

Video jobs cancelled during the save phase are marked failed/cancelled
instead of staying in_progress, image content responses release their
pinned record in a finally block so failed or cancelled sends cannot leak
active_downloads (construction failures release too), and the CLI import
subprocess tests use a 60s timeout. The shutdown warning wording and the
SERVING.md uvicorn graceful-timeout note are clarified.

### [2b57f0a](https://github.com/vipshop/cache-dit/commit/2b57f0a252675822765e152de9e569a6a9318046)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:43:51Z
- **提交信息**: fix(distributed): fail fast when Ring attention selects a backend without LSE (#1678)

- track supports_return_lse per attention backend (default True) and mark the backends whose return_lse=True is rejected unconditionally\n- validate parallel_config.attention_backend for ring_degree > 1 before CP planners or hooks run\n- validate explicit backends on the CP target's attention modules only, keeping VAE/TE siblings and unknown backend names untouched

### [7044557](https://github.com/vipshop/cache-dit/commit/70445576c044b79851ca9dbbf34efc52c3c37cbe)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:43:30Z
- **提交信息**: fix(cache): fail closed on Fn_compute_blocks overrides in cache v2 (#1676)

Cache v2 dispatches blocks from cache_config.Fn_compute_blocks and never calls context_manager.Fn_compute_blocks(), so a downstream instance override (for example a PipeFusion static Fn bypass that logs F0) was silently ignored and the cached plan did not match the logged behavior.

Check the context manager instance dict once per pass in BlockCoordinator.begin() (called from the disabled Python pre-forward hook, before any block dispatch) and raise an actionable ValueError pointing to mode='v1'. Cache v1 and normal cache v2 behavior stay unchanged.

Tests cover the downstream override timeline, guard-before-dispatch, the v1 override contract (dynamic and static masks), normal v2 hits and zero-cache bit exactness, and regional/whole-module compile paths.

### [f17bd33](https://github.com/vipshop/cache-dit/commit/f17bd3335818649231d29ae0f5d34b243ec72901)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:43:16Z
- **提交信息**: Add Ideogram 4.6 dev model support (#1675)

- register the Ideogram46 block adapter ahead of Ideogram4 with a single-stream
  Pattern_3 contract (V2Contract encoder_name=None) and guidance-derived CFG setup
- add Ideogram 4.6 CP (prefix-aligned conditioning slicing, segment mask kept
  whole) and TP planners, registered before the Ideogram 4 planners
- add ideogram46 (T2I) and ideogram46_edit (IE2I) CLI model adapters with
  dynamic separate-CFG selection from guidance_scale
- document the model in docs/README.md, the supported GPU matrix and the RFC
- extend Ideogram adapter tests with prefix ordering, cache, sequential CFG,
  planner contracts and a two-rank CP parity case

### [c8bc191](https://github.com/vipshop/cache-dit/commit/c8bc191dc9a4499c0747142edc959a136908f36a)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:43:04Z
- **提交信息**: feat(distributed): add GLM-Image context parallelism planner (#1671)

Add a hook-based CP planner for GlmImageTransformer2DModel: split image tokens at transformer_blocks.0, output-split the RoPE tables, gather at proj_out, and shard the glyph text stream per CP rank so it appears once in the joint attention sequence. Uneven glyph splits require ulysses_anything=true and fail closed otherwise; KV-cache edit modes are rejected under CP. Add CPU contract tests and mark GLM-Image T2I CP as supported.

### [ba75b7f](https://github.com/vipshop/cache-dit/commit/ba75b7f0cd96600fd1aec1b0cfebaf5e02972e6d)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:42:51Z
- **提交信息**: fix(compile,distributed): compare torch/diffusers versions with packaging Version (#1666)

String ordering treated torch 2.8/2.9 as newer than 2.10.0 and diffusers
0.36.0.dev0 as newer than 0.36.0. Use PEP 440 Version for the
capture_scalar_outputs gate in set_compile_configs and the Qwen-Image
context-parallel plan gate; thresholds stay unchanged.

Add parametrized guards in tests/api/test_compile_configs.py covering
torch 2.8.0/2.9.0+cu128/2.10.0rc1/2.10.0/2.10.0+cu132/2.12.0/2.15.0+cu132
and diffusers 0.36.0/0.36.0.dev0/0.36.1/0.37.0/0.40.0.

### [0ead19e](https://github.com/vipshop/cache-dit/commit/0ead19ea18f87b5ea17e25d621c4cdbeecc28930)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:42:39Z
- **提交信息**: fix(ray): restore wrapper state and clean up workers when engine shutdown fails (#1665)

* fix(ray): restore wrapper state when engine shutdown fails

RayParallelEngine.shutdown now mirrors RayPipelineEngine: it honors
ray_shutdown_timeout_s, kills leftover actors in a finally block, and
resets engine state even when actor shutdown raises.

disable_ray_module_parallelism and disable_ray_pipeline_parallelism always
restore local wrapper state. Exception-path behavior change: an engine
shutdown error is logged as a warning and no longer propagates, so
disable_cache and ModelAdapter.close finish cleanup and the object can be
enabled again. The success path is unchanged.

* fix(ray): restore to before engine shutdown and harden teardown

disable_ray_module_parallelism now restores the transformer original to
method before calling engine.shutdown, keeping the original order: shutdown
restores the main-process device through that same method, so the proxied
stub would silently swallow the move.

RayParallelEngine.shutdown logs and survives a failing ray.shutdown() so
the source device restore and transfer directory cleanup still run and an
original actor error is not masked. The test fixture detects a real Ray
package by ray.get because a tests/ray namespace package can shadow it
under python -m pytest.

### [2c9af13](https://github.com/vipshop/cache-dit/commit/2c9af13a68a9431e37e7b4cc723080c3c020eb2c)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:42:26Z
- **提交信息**: fix(cache): support short schedules in steps_mask and add config mask policy (#1660)

* fix(cache): support short schedules in steps_mask and add config mask policy

- steps_mask: cover total_steps 1-3/5/7 with conservative per-count masks and replace bare asserts with explicit ValueError so python -O behaves identically
- DBCacheConfig: add optional steps_computation_mask_policy that derives the mask with the same generator as the CLI mask_policy key; default None keeps strify and runtime behavior unchanged; policy-derived masks regenerate on policy or num_inference_steps changes while explicit masks always win
- docs: document the policy field, CLI key name and short-schedule masks
- tests: pin existing masks, add short-schedule, CLI equivalence, merge lifecycle and -O subprocess parity coverage

* fix(cache): preserve mask provenance across enable replace and merge

- restore the non-field steps-mask provenance marker around the two dataclasses.replace calls in enable_cache (CFG parallelism copy and enable_separate_cfg=False for a CFG rank) via a small helper
- when a merged fragment carries a policy-derived mask, also clear the target config's mask and marker so the merged policy and step count regenerate the mask instead of keeping a stale explicit one
- document that only a caller's own dataclasses.replace drops the marker
- tests: helper lifecycle, merge over explicit target mask, check_context_kwargs and enable_cache early rejection without num_inference_steps

### [6fbaec6](https://github.com/vipshop/cache-dit/commit/6fbaec681ebba6944cc0b5cb97d442588a7bb18a)

- **作者**: DefTruth
- **时间**: 2026-12-31T19:42:13Z
- **提交信息**: fix(distributed): restore TP weight layouts and parallel state on teardown (#1658)

- record bit-exact inverse closures for the FLUX-family in-place TP weight layouts and guard repeated rearrangements\n- unshard legacy DTensor TP weights, detach distribute_module hooks and restore shard_div_attr divisors on remove_parallelism_stats\n- add restore_parallelism keyword (disable_cache keeps the legacy bookkeeping-only cleanup) and a cache-dit session marker so external parallelism is never rewritten\n- skip weight restore for quantized modules, clear stale parallel attrs and make CP re-enable detach previous CP hooks

### [daac0d9](https://github.com/vipshop/cache-dit/commit/daac0d91ec4cb58ffd9c00d3f17735a0ce655312)

- **作者**: DefTruth
- **时间**: 2026-12-31T18:30:55Z
- **提交信息**: Merge pull request #1694 from vipshop/team/svdq/stream-ptq

feat(quantization): support SVDQ streaming post-training quantization from calibration sidecars

### [2e3f76b](https://github.com/vipshop/cache-dit/commit/2e3f76b19d95ad55ddb238360168517777c3d818)

- **作者**: DefTruth
- **时间**: 2026-12-31T17:23:07Z
- **提交信息**: fix(quantization): decouple streaming SVDQ quantized_layers list order from dict key order

Emit quantized_layers in canonical sorted order to match svdq.layers keys after sort_keys=True JSON serialization, and validate loader quantized_layers by exact layer set and count so existing traversal-ordered checkpoints also load.

### [507e922](https://github.com/vipshop/cache-dit/commit/507e9223c62b717e410dd230cdf3d0c6052cb36e)

- **作者**: DefTruth
- **时间**: 2026-12-31T15:50:23Z
- **提交信息**: fix(quantization): own sidecar span copies and omit path key in snapshots

Clone verified sidecar spans off the safetensors mmap so in-place rank-file rewrites cannot mutate warmed or online spans, validate caller-supplied manifests structurally, and omit calibration_spans_path from quant_config.json unconditionally so older strict loaders accept non-sidecar checkpoints.

### [c24f4a3](https://github.com/vipshop/cache-dit/commit/c24f4a32687bf65ef93c87547204046a14f28a5f)

- **作者**: DefTruth
- **时间**: 2026-12-31T15:19:12Z
- **提交信息**: fix(quantization): bind sidecar spans to manifest and fix GPU test worker

### [5a29db5](https://github.com/vipshop/cache-dit/commit/5a29db5de6bfef4f1d914dca14f987d7cb16dbc6)

- **作者**: DefTruth
- **时间**: 2026-12-31T14:53:55Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/svdq/stream-ptq

### [e80cc2f](https://github.com/vipshop/cache-dit/commit/e80cc2fd060c1391c5a4c5fce0e5ca3391af557c)

- **作者**: DefTruth
- **时间**: 2026-12-31T14:50:13Z
- **提交信息**: Fix SVDQ streaming PTQ review findings and sync sidecar docs

- Synchronize both sidecar preflight steps with _sync_phase, assert single
  provider manifest/digest consistency, and check cross-rank digest consensus.
- Normalize tp=1 sidecar topology to tp_path=none and cover converter CLI gates
  for transformer component count and non-streaming/PTQ error messages.
- Match W4A4 span dtype to math_dtype for medium/high and non-W4A4 span dtype to
  model activation dtype, rejecting cross-dtype sidecar consumption.
- Record per-rank span widths/dtypes from gathered payloads and fail closed on
  DP x TP producer topology before any collective with explicit group arguments.
- Restore W4A4 sidecar eval-mode guard and missing-source ValueError, and enable
  non-streaming SVDQ PTQ checkpoint loads after sidecar removal.
- Fail fast on generate/serve for SVDQ PTQ quant types before model load and add
  CPU unit, two-rank Gloo, and redesigned TP2 resume/swap tests.

### [ac6e839](https://github.com/vipshop/cache-dit/commit/ac6e839bf89ed9fde03801d6ce419e9468b83e9b)

- **作者**: DefTruth
- **时间**: 2026-12-31T14:39:20Z
- **提交信息**: Merge pull request #1659 from vipshop/feat/auto-precision-ap9-ap10

docs(quantization): document auto-precision semantics and AP-9 gate outcome

### [63949a1](https://github.com/vipshop/cache-dit/commit/63949a1db871ecc8e3e79da5b25571f9fe68f5e5)

- **作者**: DefTruth
- **时间**: 2026-12-31T14:33:00Z
- **提交信息**: docs(quantization): polish AP-9 report wording after review

### [dcc3fb6](https://github.com/vipshop/cache-dit/commit/dcc3fb650d781dab7151d6d8e5701395b2a8f6a7)

- **作者**: DefTruth
- **时间**: 2026-12-31T14:20:22Z
- **提交信息**: docs(quantization): record AP-9 gate outcome and sync auto-precision semantics

### [adc71a2](https://github.com/vipshop/cache-dit/commit/adc71a210efd01a7eae70c0a275363114a15dc6e)

- **作者**: DefTruth
- **时间**: 2026-12-31T14:09:52Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into feat/auto-precision-ap9-ap10

### [8274ad9](https://github.com/vipshop/cache-dit/commit/8274ad96f6f184331c95b901f8628f455441f42a)

- **作者**: DefTruth
- **时间**: 2026-12-31T13:44:05Z
- **提交信息**: docs(quantization): document SVDQ calibration-span sidecars and streaming PTQ

QUANTIZATION.md gains the calibration-sidecar contract for online PTQ and the streaming
PTQ flow (producer, topology rules, resume behaviour, exit codes), and the quantization
skill records the new module, the per-rank manifest schema and the updated CLI gates.

### [a2cd0b9](https://github.com/vipshop/cache-dit/commit/a2cd0b9a4f63ddbc25d7b12f483bc5b6e0d07513)

- **作者**: DefTruth
- **时间**: 2026-12-31T13:44:02Z
- **提交信息**: feat(quantization): stream SVDQ post-training quantization from a calibration sidecar

Streaming conversion never runs a calibration forward pass, so a streamed PTQ run reads
its per-layer activation spans from a calibration-span sidecar and quantizes one bounded
weight slice per layer, keeping the dynamic-quantization memory envelope.

- streaming/support.py: svdq_streaming_ptq_supported accepts a PTQ config with a sidecar,
  activation smoothing, no calibrate_fn and no serialize_to; the shared predicate, the
  converter gates and the runner gate keep agreeing.
- streaming/svdq.py: SidecarSpanProvider serves verified 1-D spans (span keys only),
  SvdqJobContext.activation_span feeds quantize_svdq_local_linear, and the per-layer /
  manifest records stay free of the machine-local sidecar directory.
- streaming/runner.py: the sidecar is opened and validated against the conversion
  topology before any artifact exists, then every target layer is width-checked before
  Phase E0; the journal and the svdq manifest block record the sidecar content digest so
  resume against another sidecar raises Resume sidecar mismatch before recomputation.
- converter.py: a streaming PTQ request without a sidecar fails through parser.error with
  the calibration-span contract; the sidecar is validated against the requested family and
  topology at the same gate, and non-streaming SVDQ PTQ stays rejected.
- tests: CPU conversion parity for all eight families, sidecar tamper/portability and
  resume matrix, plus GPU TP1/TP2 parity and opt-in TP4/TP8 workers that skip by default.

### [623e814](https://github.com/vipshop/cache-dit/commit/623e814df7e3fd955a043ff3932125e2434d1556)

- **作者**: DefTruth
- **时间**: 2026-12-31T13:43:54Z
- **提交信息**: feat(quantization): add SVDQ calibration-span sidecar producer, loader and online consumption

SVDQ post-training quantization needs per-layer activation spans. A calibration-span
sidecar stores them as their own artifact, so quantization can later run with no
calibration data at all: streaming conversion reads one O(K) span vector per layer and
reduces a bounded weight slice, without materializing a float model or running a forward
pass.

- svdquant/calibration_spans.py: build_svdq_calibration_spans (reusing the online span
  collectors so a sidecar and a calibrate_fn run are bitwise identical),
  load_svdq_calibration_span, load_svdq_sidecar_spans, sidecar_manifest_digest and the
  provenance/topology validators. The manifest binds per-rank span widths, dtypes and
  SHA-256 digests plus the topology and calibration provenance.
- config.py/config_specs.py: svdq_kwargs['calibration_spans_path'] with a PTQ-only
  calibration-source XOR, serialize_to relaxation for in-memory PTQ, and sidecar
  validation before any output directory is created. SVDQ PTQ quant types join the CLI
  parameter table so the dedicated gates can report their contract.
- quantizer.compute_svdq_activation_span: the shared upcast-only span formula;
  wNaN.collect_svdq_activation_spans: the shared hook collector used by both the online
  path and the producer.
- wNa4/wNaN: a sidecar replaces the calibration callback; the quantization loop itself is
  unchanged, so the sidecar path reproduces the calibrate_fn path bitwise. The W4A4 save
  guard now keyed on serialize_to, so in-memory PTQ works for every family.
- ptq/serialization: checkpoint snapshots strip the machine-local sidecar path and record
  calibration_spans_sha256 instead; loading restores such a config through an internal
  inference-load flag that is never accepted from a snapshot.
- cli/quantize.py: the CLI defaults SVDQ PTQ to activation smoothing.

### [fc623fa](https://github.com/vipshop/cache-dit/commit/fc623fa056377587ecfb78f875681087b1d9e436)

- **作者**: DefTruth
- **时间**: 2026-12-31T12:26:12Z
- **提交信息**: Merge pull request #1652 from vipshop/team/svdq/stream-dq

feat(quantization): stream SVDQ dynamic quantization with native TP

### [1efccdf](https://github.com/vipshop/cache-dit/commit/1efccdf0ee49c5a9d6a08e31458d8273984a25f8)

- **作者**: DefTruth
- **时间**: 2026-12-31T12:01:19Z
- **提交信息**: fix(quantization): close streaming SVDQ review polish items

Report the source plan topology separately from the checkpoint conversion
world size in auto-precision provenance, document the partial-group K
padding contract on the W4A4 smooth-scale entry points, and tighten the
partial-group and rowwise bias tests so the low-rank rank=32 case and the
non-aligned output padding tail are checked against explicit references.

### [24d719f](https://github.com/vipshop/cache-dit/commit/24d719fcd861a50978e5e0b0a412a17964849f75)

- **作者**: DefTruth
- **时间**: 2026-12-31T11:42:59Z
- **提交信息**: docs(skill): update cache-dit-ci-workflows to cover all 12 workflows (#1654)

Co-authored-by: DefTruth <deftruth@users.noreply.github.com>

### [a04f6f4](https://github.com/vipshop/cache-dit/commit/a04f6f4f7c28150a17bb14aba131aa5bc9ddf759)

- **作者**: DefTruth
- **时间**: 2026-12-31T11:20:54Z
- **提交信息**: test(quantization): cut the asymmetric SVDQ resume inside one job's buffers

The acceptance test truncated the rank-1 journal at the alphabetically first layer's
qweight, which the shard writer stores in the very first shard file: the cut emptied
the whole journal, so the rank rewrote every shard and never recomputed a partially
present job, and the consumer of that scenario observed no partial recompute.

Pick the first shard boundary that splits one layer's buffer set instead, and assert
that the resumed rank kept a non-empty journal prefix, so the partial recompute is
really exercised.

### [0983bfa](https://github.com/vipshop/cache-dit/commit/0983bfa50f893c6347f5a781bae186a26bd4e31a)

- **作者**: DefTruth
- **时间**: 2026-12-31T11:10:54Z
- **提交信息**: test(quantization): report SVDQ streaming parity before the forward tolerance check

The acceptance worker recorded its parity payload after the forward tolerance check,
so any forward mismatch raised before the state-dict comparison that explains it
reached the result file. Write the parity payload - including the state-dict
mismatch list and its count - first, then run the tolerance check, and draw the
replicated activations from a fixed seed so every rank replays the same inputs and a
rerun stays comparable.

Also drop a noqa marker the import convention does not need and an unused helper
parameter of the geometry assertion.

### [0d4440b](https://github.com/vipshop/cache-dit/commit/0d4440ba88f5119fb2a85cbdd18a52ca016eb782)

- **作者**: DefTruth
- **时间**: 2026-12-31T11:10:50Z
- **提交信息**: fix(quantization): record the wrapper bias of a rowwise streaming SVDQ layer

A rowwise TP wrapper owns the layer bias and its inner linear carries none, so the
online quantizer quantizes a bias-less local linear and keeps the logical bias on the
wrapper. Streaming conversion emitted the runtime module's own bias instead, which the
W4A4 packers permute into the warp scale layout. The loader hands the recorded vector
to the rowwise wrapper and the wrapper reads its logical prefix, so every W4A4 rowwise
layer loaded a permuted bias and only the families whose packed bias happens to keep
the logical prefix passed.

Record the logical local bias of a rowwise layer zero padded to the padded output
width, which is the layout the baked-checkpoint gather writes and the loader expects,
and keep the packed family layout for every other shard mode. Add a CPU conversion
test for the rowwise record of each W4A4 family and a unit test of the helper.

### [396aa13](https://github.com/vipshop/cache-dit/commit/396aa13aa2c372752b9833dd684e62d0d06f6ff4)

- **作者**: DefTruth
- **时间**: 2026-12-31T11:10:46Z
- **提交信息**: fix(quantization): quantize a partial weight group through the runtime K padding

The W4A4 quantizer derived its weight group scales from the rank-local input width
directly, so a width that ends inside a weight group - a TP shard of a width that is
not a multiple of the family group size, for instance the 32-wide row shard an int4
layer owns under TP2 - raised a group-divisibility error on both the online and the
streaming path, while the geometry validator and the packed runtime accept exactly
that width.

Pad the input axis up to a whole number of groups before smoothing, low-rank split
and group scale computation: zeros for the weight and ones for the smooth vectors,
which is the padding the runtime already applies to the activations and the stored
smooth factor. Every later padding step then starts from the group-aligned width, so
the group scale padding stays exact, and geometries whose width is group aligned are
bit-identical to before.

### [d31cf06](https://github.com/vipshop/cache-dit/commit/d31cf0682b07477bd0f5d5a9c5d7ed23c943c114)

- **作者**: DefTruth
- **时间**: 2026-12-31T10:48:24Z
- **提交信息**: fix(quantization): inject the test planner allowlist in the SVDQ worker

The streaming runner only runs verified pure-geometry TP planners from the
production allowlist, so the SVDQ TP2 acceptance worker failed on the toy
planner. Pass the production entries plus the toy planner class reference the
way the other streaming worker does, leaving the production default and the
planner mutation guards untouched.

### [190941e](https://github.com/vipshop/cache-dit/commit/190941e2158ac511dca96f9169d3b55cc279051d)

- **作者**: DefTruth
- **时间**: 2026-12-31T10:48:16Z
- **提交信息**: fix(quantization): predict SVDQ streaming geometry on every TP rank

ComponentBinding.expected_geometry rebuilt every non-BF16 job through the native
FP8/NVFP4 meta modules, so SVDQ jobs raised an unsupported quant_type error and
the per-rank geometry check could never pass for an SVDQ family.

Rebuild SVDQ job buffers from the recorded family layout entry, which already
carries the resolved family kwargs, for the rank-local widths of each predicted
rank. The native FP8/NVFP4 and BF16 paths stay unchanged.

### [b95ed79](https://github.com/vipshop/cache-dit/commit/b95ed7911aac2d394635f1785ae0062ad9b9d342)

- **作者**: DefTruth
- **时间**: 2026-12-31T10:48:06Z
- **提交信息**: fix(quantization): record the checkpoint auto-precision plan in streaming manifests

Streaming exact-plan conversion recorded the source replay plan verbatim in
manifest['auto_precision']. That plan may omit layer_metadata and describes the
source topology, so the public loader rejected the checkpoint it had just
written: strict AP-4 schema validation requires complete layer_metadata and the
snapshot check binds it to the checkpoint geometry and topology.

Record the strict AP-4 plan of the written checkpoint instead: its topology is
the conversion topology, its layer metadata comes from the planned shell and
its candidate fingerprint is the canonical one over that metadata. The source
replay plan is still validated against the shell before any target is chosen,
and the recorded plan keeps the allocation, report and FP4 recipe unchanged.

Add a CPU unit test for the recorded plan and its fail-closed geometry, shard
mode and topology guards, plus a TP2 worker tamper step proving a load of an
edited manifest still fails closed.

### [5f5fc1d](https://github.com/vipshop/cache-dit/commit/5f5fc1d762d624241dd323a3c7b6bb3a1bb7f07e)

- **作者**: ErnestW2019
- **时间**: 2026-12-31T09:57:02Z
- **提交信息**: fix(quantization): replay FP4 fused passes in eval mode (#1647)

### [41b9fd5](https://github.com/vipshop/cache-dit/commit/41b9fd54347b8ca5c64844e66fcde8869520a3e6)

- **作者**: ErnestW2019
- **时间**: 2026-12-31T09:56:30Z
- **提交信息**: test(quantization): cover rowwise SVDQ-FP8 smooth-factor sharding (#1646)

### [a173d9e](https://github.com/vipshop/cache-dit/commit/a173d9e1e0759db52161c11905246d2a61521ec4)

- **作者**: DefTruth
- **时间**: 2026-12-31T08:26:19Z
- **提交信息**: fix(quantization): close streaming SVDQ review polish items

Loader and manifest provenance:
- re-validate the merged SVDQ kwargs against the streaming support predicate on load,
  rejecting `fused_mlp=True`, `few_shot` and bogus `quantize_device` values before the
  shell is touched, and record the component's resolved kwargs on every layer
- reject a layer record whose `resolved_svdq_kwargs` differs from the component block
- reject non-runtime `svdq_overrides` keys on streaming load instead of ignoring them
- report missing per-layer manifest fields by name instead of a bare `KeyError`
- only require the component TP degree to match a TP-sharded pipeline component, so an
  unsharded component beside a sharded one is not false-rejected

Streaming span phase:
- keep the original exception on the single-rank path instead of wrapping it
- share the streaming kwargs predicate between the conversion gate and the loader
- drop the unused `streaming_svdq_supported` helper and `SUPPORTED_NATIVE_QUANT_TYPES`
- warn when regional SVDQ scoping falls back to whole-module selection, and unify the
  empty-candidate error wording with online selection
- make the converter's unsupported-streaming error accurate for SVDQ configs

Docs, skill and tests:
- describe the real streaming PTQ CLI failure (parameter-parsing exit 1), the span digest
  formula, the loader kwargs contract and the pre-resume colwise read cost
- cover non-uniform MAX reduction, late/different-layer/prepare faults, `_sync_phase`
  wrapping and colwise-free components in the Gloo collectives suite
- add a two-rank Gloo test for `apply_tp_plan` over TP2 streaming SVDQ local shards,
  including the `exclude_layers` BF16-shard mix

### [de1e295](https://github.com/vipshop/cache-dit/commit/de1e29545637290dac64e9bdc777d06b5c907bba)

- **作者**: DefTruth
- **时间**: 2026-12-31T07:32:38Z
- **提交信息**: fix(quantization): address streaming SVDQ TP load and review findings

- exchange each colwise layer's span-read status across the TP group before
  any span all_reduce, so a rank-local failure raises on every rank instead
  of leaving its peers blocked in a collective
- load replicate SVDQ layers (no tp_plan entry) at full width, keep the
  hard error for a sharded layer whose plan entry is missing, and record the
  per-layer shard mode that makes the distinction verifiable
- honour svdq_overrides on streaming load and re-run the runtime-kwarg
  cross-checks that load_svdq shares, so an override cannot bypass them
- validate the manifest provenance the loader would otherwise recompute,
  reject quantize_device=cpu, attach _quantize_config to the loaded module
  and cross-check a component's TP degree against the pipeline manifest
- fail closed on a declared repeated_blocks class that does not exist, run
  the colwise span digest comparison only when resuming, and drop the
  rank-local global_in_features field from the layer entry
- add CPU coverage for mixed sharded/replicate TP geometry, runtime
  overrides, provenance tampering, resume ordering, and a two-rank Gloo
  fault-injection case for the colwise span phase

### [d0d18a7](https://github.com/vipshop/cache-dit/commit/d0d18a713d2e2d088d56dce94feab2d9b9064336)

- **作者**: DefTruth
- **时间**: 2026-12-31T07:05:59Z
- **提交信息**: docs(skills): add SGLang MAGI-2 cache compatibility probe and matrix (#1651)

Add magi2_cache.py to cache-dit-downstream-compat with a reproducible CPU
probe (11 checks against real cache-dit and SGLang magi2_cache), private
touch-surface reference, compatibility matrix across v1.3.0, v1.5.1,
v1.5.14 and main (32901aea), risk taxonomy R9, and PR #62745 boundary.

https://github.com/sgl-project/sglang/pull/62745

### [d0b5bd0](https://github.com/vipshop/cache-dit/commit/d0b5bd07c9570588583f7c6cb6b64643bb058946)

- **作者**: DefTruth
- **时间**: 2026-12-31T06:28:56Z
- **提交信息**: feat(quantization): stream SVDQ dynamic quantization for every family

Adds SVDQ support to the bounded-memory streaming converter so an SVDQ
checkpoint can be produced and reloaded without ever materializing a float
transformer.

- streaming/support.py owns the single streaming support predicate used by
  the converter gates and the runner validation.
- streaming/svdq.py derives each family's target buffer layout from a
  device="meta" runtime module, dispatches single-layer quantization to the
  same per-family entry online quantization calls, and pre-reduces colwise
  weight spans before the collective-free conversion phase.
- streaming/binding.py selects SVDQ layers through the shared candidate
  predicate, emits one record per runtime buffer and binds the layer entry
  into the jobs digest.
- streaming/runner.py adds the SVDQ weight-span phase, threads the SVDQ job
  context into the conversion and resume recomputation paths, records the
  colwise span digest, and reports SVDQ payload bytes.
- journal.py carries optional sidecar/colwise_spans digests with dedicated
  resume mismatch messages.
- serialization.py loads streaming SVDQ components tensor by tensor with
  index sha256 verification and no densify/requantize step.
- converter.py gates streaming SVDQ to dynamic quantization and rejects
  streaming PTQ cleanly before any QuantizeConfig is built.
- svdquant/quantizer.py exposes the shared SVDQ candidate predicate.

Streaming SVDQ PTQ stays fail-closed until calibration-spans support lands.

### [1be00f7](https://github.com/vipshop/cache-dit/commit/1be00f7cc270d9f689210ca900242399269ab894)

- **作者**: DefTruth
- **时间**: 2026-12-31T05:57:10Z
- **提交信息**: docs(quantization): document AP-1 to AP-4 exact-plan and manifest binding semantics

Move the AP-1~AP-4 auto_precision clarification out of the workspace-root
skill symlink into this task's branch and reconcile it with current main:
exact plan fields, replay recipe/topology checks, and manifest binding.

### [32901ae](https://github.com/vipshop/cache-dit/commit/32901aea284f92fc767fc34a164de202667722c2)

- **作者**: DefTruth
- **时间**: 2026-12-31T05:44:10Z
- **提交信息**: Merge pull request #1650 from vipshop/team/svdq/runtime-tp

feat(quantization): support full SVDQ runtime TP and local per-rank TP checkpoints

### [cf8f785](https://github.com/vipshop/cache-dit/commit/cf8f785c8c58fcc62475a17742801f395ac4de60)

- **作者**: DefTruth
- **时间**: 2026-12-31T05:34:54Z
- **提交信息**: test(quantization): tighten SVDQ root TP test gates and seed assertions

- Hoist root/chain manual_seed above branch in the TP worker builder and
  isolate the CPU root-helper probe with torch.random.fork_rng, adding
  distinct-seed and default-seed coverage.
- Assert complete rank result coverage in _assert_case and replace the
  loose TP1 root gate with measured-margin per-family thresholds.

### [ec81e26](https://github.com/vipshop/cache-dit/commit/ec81e2603517d54bc6800571099c8456ed958083)

- **作者**: DefTruth
- **时间**: 2026-12-31T05:23:43Z
- **提交信息**: test(quantization): seed bare root linear construction in SVDQ TP worker

- Call torch.manual_seed in the root branch of _build_float before creating
  nn.Linear so every TP rank starts from identical replicated root weights
  instead of each process's ambient RNG state. Previously the first root TP2
  case had divergent per-rank weights and failed numerical comparison on rank 1
  (later cases only passed because input seeding reset the shared RNG state).
- Tighten legacy root gates to rel_l2<=0.15 / cosine>=0.98 and assert colwise
  root smooth_equal across ranks, plus add a CPU unit test covering root
  _build_float RNG determinism, _layer_plan_key and _inner_linear.

### [565b472](https://github.com/vipshop/cache-dit/commit/565b472022ed0162e2a5e606e516744fd46d797e)

- **作者**: DefTruth
- **时间**: 2026-12-31T05:01:43Z
- **提交信息**: fix(quantization): fix SVDQ root smooth lookup and span precision defaults

- Use _layer_plan_key when resolving inner linears for colwise smooth evidence
  so a bare root linear (plan key "") no longer looks up a non-existent "proj"
  child module on the quantized root module.
- Make _compute_weight_span and _resolve_svdq_smooth_scale take required
  keyword-only precision and pass context.precision / family precision from
  internal callers (few_shot and smooth-scale resolution), so non-W4A4 families
  keep float32 span reductions instead of silently defaulting to W4A4 rules.
- Reject zero-numel slabs of any zero dimension in compute_local_weight_span.
- Use _svdq_shard_family in SVDQW4A4ShardLinear.gather_for_save and add EADDRINUSE
  retries to _launch_worker_failure for world > 1.
- Add online TP2 W4A8 rank-32 coverage across native/legacy, col/row and
  identity/weight/weight_inv/PTQ smooth with strict save/load parity.

### [b5b7eea](https://github.com/vipshop/cache-dit/commit/b5b7eeac0484b6d7b9c7cd7626e327ee2550cf50)

- **作者**: DefTruth
- **时间**: 2026-12-31T05:00:04Z
- **提交信息**: Merge pull request #1649 from vipshop/fix/ap-grad-refs-tp-meta

fix(quantization): allow diffusers TP hints and release gradient phase refs

### [1481536](https://github.com/vipshop/cache-dit/commit/14815366c3382c6f3d5e42b7b92f599a1c0b3923)

- **作者**: DefTruth
- **时间**: 2026-12-31T04:55:06Z
- **提交信息**: fix(quantization): allow diffusers TP hints and free gradient phase refs

- Allow _tp_packed_col_blocks/_tp_packed_row_blocks in AutoPrecisionTransaction
  plain-Linear instance attribute checks and snapshot/restore them (with list
  copies) so rollback and high-precision BF16 shells preserve them. Recent
  diffusers sets these inert layout hints on FLUX/FLUX.2 Linear modules and
  previously failed stock FLUX auto_precision preflight with extra state error.
- Clear _PhaseCapture.replayed_refs after check_replayed_digests and
  source_refs once their last check_versions call finishes (after phase-end
  check for reference/quantized, after pre-backward check for reference_grad)
  so dead phase activations are not pinned on device through reference_grad
  and backward. In-phase and pre-backward mutation checks are unchanged.
- Add CPU and real SM120 regression tests; all three fail on pre-fix code.

### [e512063](https://github.com/vipshop/cache-dit/commit/e5120637eac3d702fd67b2553bcde1aee0cd605f)

- **作者**: DefTruth
- **时间**: 2026-12-31T04:40:13Z
- **提交信息**: fix(quantization): close PR-1 review gaps in SVDQ TP rules, docs and tests

- delegate every padded SVDQ checkpoint shard rule to
  `dtensor._SVDQ_PADDED_FAMILY_RULES` and carry the family on `SVDQShardSpec`
- reject TP degree mismatches and fused `packed_blocks` in the TP save/load paths
- make `compute_local_weight_span` require an explicit precision and guard empty shards
- harden the runtime TP harness: alias copy race, NCCL timeout, killpg on timeout,
  port retries, cross-rank failure sync and stale result cleanup
- align the TP2 parity gate with plan 7.3 and print the measured parity table
- add CPU coverage for the rule table, TP degree guard, weight span and exports

### [4c3aa8b](https://github.com/vipshop/cache-dit/commit/4c3aa8b893d1de22f5277dd66e48d58b1a88e7cd)

- **作者**: DefTruth
- **时间**: 2026-12-31T04:26:39Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/svdq/runtime-tp

# Conflicts:
#	src/cache_dit/quantization/converter.py

### [cceb1ff](https://github.com/vipshop/cache-dit/commit/cceb1ff6b16ca0a500466175324c8192465a7a2e)

- **作者**: DefTruth
- **时间**: 2026-12-31T04:22:00Z
- **提交信息**: Merge pull request #1644 from vipshop/team/35/stream-acceptance

feat(quantization): add formal MAGI-2 TP8 pipeline and exact-plan streaming replay

### [67d609b](https://github.com/vipshop/cache-dit/commit/67d609bd4dfb2dc3bc2d2ade89feb43a6b4eb2e9)

- **作者**: DefTruth
- **时间**: 2026-12-31T04:14:05Z
- **提交信息**: refactor(magi2): rename unreleased formal_* naming to base

Rename MAGI-2 482B base variant files, classes, helpers, constants, CLI model aliases (magi2_base_t2va / magi2_base_i2va) and test env opt-ins from formal_* to base_*, aligning with SGLang magi2_base/magi2_preview and the existing Magi2Preview* suffix convention. Keeps vLLM-Omni adaptation attribution header in base_pipeline.py.

This is a breaking rename of the not-yet-released MAGI-2 base API (latest release tag predates all formal_* symbols). Previously generated local MAGI-2 converted manifests/journals reference old module/class refs and tp_plan_digest domain tags and must be regenerated before reuse.

### [51bf942](https://github.com/vipshop/cache-dit/commit/51bf942ac680a9f6e2552338a03a40cf5ad98fa3)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:57:38Z
- **提交信息**: chore(magi2): add vLLM-Omni adaptation attribution to formal pipeline

### [06578c0](https://github.com/vipshop/cache-dit/commit/06578c0f7b2ce0391e010a7c2ce8843cf9d7f7b0)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:55:22Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/35/stream-acceptance

### [0446440](https://github.com/vipshop/cache-dit/commit/04464406d034d51c2f475017a89f7bf0c42a5cd0)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:54:01Z
- **提交信息**: Merge pull request #1641 from vipshop/team/34/stream-tp8

feat(magi2): stream TP8 packed NVFP4 experts

### [a4c36a0](https://github.com/vipshop/cache-dit/commit/a4c36a0600b83701fc2c27d4f22cf11604699a32)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:51:09Z
- **提交信息**: Merge pull request #1645 from vipshop/team/47/ap6-integration

feat(quantization): add gradient attribution auto precision policy

### [c726ca0](https://github.com/vipshop/cache-dit/commit/c726ca07e32043c20c282631b9881987d98ce9ed)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:50:41Z
- **提交信息**: Merge pull request #1643 from vipshop/team/46/ap2-integration

feat(quantization): add distributed auto precision and cache-v2 calibration suspension

### [22dee8d](https://github.com/vipshop/cache-dit/commit/22dee8d36c794b0e1c394b38b5deb5ca68bd2f4c)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:48:59Z
- **提交信息**: style: apply yapf formatting across merged tree

### [969b532](https://github.com/vipshop/cache-dit/commit/969b53213c4a24fac17834fbeb0f8ccc43752a50)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:48:47Z
- **提交信息**: style: apply yapf formatting across merged tree

### [f3905c1](https://github.com/vipshop/cache-dit/commit/f3905c155c1f4f9bd429cda70ba2546af65d1116)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:42:22Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/35/stream-acceptance

# Conflicts:
#	tests/quantization/test_serialization.py

### [81098f8](https://github.com/vipshop/cache-dit/commit/81098f81c6c5671835a9bf2eb27747ea61639c5f)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:42:22Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/34/stream-tp8

# Conflicts:
#	tests/quantization/test_serialization.py

### [b781a04](https://github.com/vipshop/cache-dit/commit/b781a045ccd54f6ca7f03d98300666ec5e0f93b1)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:39:51Z
- **提交信息**: Merge pull request #1640 from vipshop/team/33/stream-linear

feat(quantization): add bounded-memory streaming checkpoints

### [dbf817e](https://github.com/vipshop/cache-dit/commit/dbf817e1f0b0b622de3eff17eaf18773adc0ae23)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:35:01Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/35/stream-acceptance

# Conflicts:
#	tests/quantization/test_serialization.py

### [57bf265](https://github.com/vipshop/cache-dit/commit/57bf265ff53408bd032e2bb99cd02a92cbb49d24)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:34:52Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/34/stream-tp8

# Conflicts:
#	tests/quantization/test_serialization.py

### [17ef013](https://github.com/vipshop/cache-dit/commit/17ef013ab80418b46858f6bb30204ebae7cc9da6)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:34:09Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/47/ap6-integration

### [0efa7eb](https://github.com/vipshop/cache-dit/commit/0efa7ebc3277edce336f99f1b817137099e102b1)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:34:09Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/46/ap2-integration

### [245664c](https://github.com/vipshop/cache-dit/commit/245664c4a4e4c80d54fd7f540fe646ea4b446675)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:25:31Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/33/stream-linear

### [ede2701](https://github.com/vipshop/cache-dit/commit/ede27017246c0b39189c22e87d98c632ab37eb09)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:25:31Z
- **提交信息**: Merge remote-tracking branch 'origin/main' into team/33/stream-linear

# Conflicts:
#	tests/quantization/test_serialization.py

### [fb4779c](https://github.com/vipshop/cache-dit/commit/fb4779cfd6abb6960da699044427e7e8b23d1ddf)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:24:51Z
- **提交信息**: Merge pull request #1648 from vipshop/fix/cpu-ci-install-pytest-entrypoint

fix(ci): force-reinstall pytest on prefix cache restores to rebuild bin/pytest

### [dd13397](https://github.com/vipshop/cache-dit/commit/dd133972b8c029844595286aebe8280cb54aba65)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:16:54Z
- **提交信息**: fix(ci): force-reinstall pytest on prefix restores to rebuild bin/pytest

### [1ab92fe](https://github.com/vipshop/cache-dit/commit/1ab92fe666ea949e6aa04a85e36fdb8747aa0cf6)

- **作者**: DefTruth
- **时间**: 2026-12-31T03:05:36Z
- **提交信息**: Merge pull request #1639 from vipshop/feat/auto-precision-v11

feat(quantization): productize auto precision planning and replay

### [431c5db](https://github.com/vipshop/cache-dit/commit/431c5dbaf038929779e5ab87e694533da28d7aa8)

- **作者**: DefTruth
- **时间**: 2026-12-31T02:14:15Z
- **提交信息**: test(svdquant): correct the TP1 accuracy reference note in the parity test

The previous comment listed TP2 values as TP1 measurements; cite the actual measured rank-32 TP1 reference and the in-test parity comparison instead.

### [26208f9](https://github.com/vipshop/cache-dit/commit/26208f98165046adf1611b7c824d8659f6cb177e)

- **作者**: DefTruth
- **时间**: 2026-12-31T02:13:17Z
- **提交信息**: docs(quantization): document SVDQ runtime tensor parallelism and fail-closed overlap

Describe the shared runtime TP path, rank authority, alias cross-loading, colwise smooth sharing, baked per-rank checkpoints and the tp_overlap fail-closed behavior for SVDQ layers, replacing the older per-family no-TP claims.

### [a4d18b8](https://github.com/vipshop/cache-dit/commit/a4d18b8c6d0e36c4280fa4ed01dde88ff9808db5)

- **作者**: DefTruth
- **时间**: 2026-12-31T02:13:12Z
- **提交信息**: test(svdquant): cover the SVDQ runtime TP matrix across families and TP paths

Add the CPU config/format oracle and the SM120 TP1/TP2 hardware matrix (native zero-DTensor and legacy DTensor, colwise and rowwise, aliases, padding, root layers, exclude_layers/filter_fn, baked per-rank checkpoints), and extend the converter component roundtrip and CLI guards to every offline-TP-enabled SVDQ family.

### [a52cecf](https://github.com/vipshop/cache-dit/commit/a52cecf1c36264af353af9e82230fbf4442d727f)

- **作者**: DefTruth
- **时间**: 2026-12-31T02:13:07Z
- **提交信息**: feat(svdquant): add runtime tensor parallelism for every SVDQ family

Implement legacy DTensor and native zero-DTensor runtime TP for all SVDQ families: shared colwise weight-span MAX reduction, per-family shard rule tables and shard linear classes, per-rank baked local checkpoints, canonical (precision, rank, is_dq) checkpoint comparison, and the packed W3A4 stage forwarding fix. Reload legacy TP checkpoints through the same per-family rules and remove the fp8-only family gates.

### [be594e3](https://github.com/vipshop/cache-dit/commit/be594e33b46024d143afa09041e84b512c184760)

- **作者**: DefTruth
- **时间**: 2026-12-31T02:13:00Z
- **提交信息**: feat(quantization): unify SVDQ family ranks, aliases and TP gates

Add one SVDQ_FAMILY_RANKS authority shared by QuantizeConfig (validated before serialize_to creates directories), validate_linear_geometry and the manifest helpers, plus w8a8/fp6 alias canonicalization and the single offline SVDQ DQ TP whitelist used by the converter. Add require_non_empty_local_chunk beside local_chunk_bounds and make slice_rowwise_input reject empty local shards. Fail closed in tp_overlap for SVDQ layers without an overlap spec instead of silently skipping them, and carry the layer name into the entry builder.

### [c07f5e3](https://github.com/vipshop/cache-dit/commit/c07f5e3b8a77005494758644bc288e79d2a28232)

- **作者**: DefTruth
- **时间**: 2026-12-31T01:31:59Z
- **提交信息**: style(quantization): fix PR-AP-3 yapf formatting and clarify device cap docs

### [5d86aff](https://github.com/vipshop/cache-dit/commit/5d86aff56e1d153cb53a33f86c51928344ad6b75)

- **作者**: DefTruth
- **时间**: 2026-12-31T01:16:47Z
- **提交信息**: Merge branch 'team/46/ap2-integration' into team/47/ap6-integration

### [aea5a38](https://github.com/vipshop/cache-dit/commit/aea5a38331a8138b049b5af1610daa47798f973d)

- **作者**: DefTruth
- **时间**: 2026-12-31T01:11:09Z
- **提交信息**: fix(quantization): close AP-6b review findings for gradient replay and caps

- Validate the embedded gradient report on every replay/load path: a new
  `_validate_plan_report_for_replay` (plus `_validate_replay_plan_data` for the
  S0 broadcast) is enforced in `prepare_auto_precision_replay`,
  `execute_auto_precision_plan`, `_replay_plan` and the component-manifest
  `_validate_plan_binding`. A tampered gradient report (phase_forwards,
  consistency, extra matrix, per-step list length, group flags, layer maps) is
  rejected before any mutation instead of being copied into the result.
- Tighten the bounded gradient report schema: exact top-level key set,
  `consistency` must equal the mean of `consistency_per_step`,
  `groups[].selected` must agree with the plan `high_layers` and at least one
  gradient step must be signaled.
- Charge the device cap to the per-phase allocated delta: `_DevicePeakTracker`
  records each device's `memory_allocated` baseline in `begin`, computes
  `max(0, peak - baseline)` per device in `end` and compares only that delta
  against `gradient_max_device_bytes`, so resident weights and allocator
  reserved blocks cached before the phase no longer trip the cap. Raw
  `allocated`/`reserved` peaks and the new `allocated_delta` stay in the report.
  A device cap on a module without any CUDA device fails closed up front.
- Emit the additive magnitude `benefit` on every gradient group row for both
  allocators, include both gradient memory caps in the run-config fingerprint,
  and drop the stale "reserved for AP-6" wording from the callback preflight
  and its policy-specific phase hint.
- Tests: negative consistency is warned with the signed value and rejected by
  `gradient_consistency="error"`, 7 tampered gradient plans are rejected on all
  four replay paths with byte-identical modules, device-cap delta accounting is
  unit tested with sticky reserved blocks, a real SM120 case proves a 200 MiB
  cap passes behind 1 GiB of cached allocator blocks while a tiny cap rejects
  and rolls back cleanly, and the run fingerprint covers both caps.

### [5e05e8c](https://github.com/vipshop/cache-dit/commit/5e05e8cabe6a886c72546c1091cc2f131405216f)

- **作者**: DefTruth
- **时间**: 2026-12-31T01:04:22Z
- **提交信息**: Merge base team/base/stream1-ap-config into team/46/ap2-integration

### [1110ef1](https://github.com/vipshop/cache-dit/commit/1110ef135c10807e5e86b9fe12b83dc07c91e40c)

- **作者**: DefTruth
- **时间**: 2026-12-31T00:29:30Z
- **提交信息**: Merge commit 'a0edc7d4' into team/47/ap6-integration

### [a23d8ee](https://github.com/vipshop/cache-dit/commit/a23d8eedb67598f8466cc1b5845531e68f457daa)

- **作者**: DefTruth
- **时间**: 2026-12-31T00:28:07Z
- **提交信息**: feat(quantization): integrate gradient auto precision into S0-S5

Wire the AP-6 gradient attribution core into the AP-5 S0-S5 pipeline
and the AP-8 cache-v2 suspension contract.

- auto_precision.py: gradient policy is accepted by S0 before any
  mutation (`_preflight_gradient_tp_surface`, `_preflight_gradient_candidates`
  reject world_size != 1, native/legacy TP, context-parallel gathers,
  the pre-quantized all-gather path, TP overlap, fused MLP passes,
  candidate HookRegistry surfaces and dirty `.grad`); S1 runs
  `run_gradient_calibration` inside `run_symmetric`; `_publish_plan`
  gains a gradient factory reusing `_plan_payload` and the single FP4
  recipe rule; `_finish_observer` is generalized to
  `_finish_live_calibration` and logs the real policy; `_PLAN_POLICIES`
  accepts gradient and `_validate_plan_payload` validates a bounded,
  JSON-safe gradient report schema.
- auto_precision_gradient.py: reuse the shared AP-5/AP-8 detectors
  instead of private copies, resolve `_cache_dit_v2_installer_ref`, keep
  the per-phase suspension, and check the pending installers after
  calibration (releasing them on failure without masking the primary
  error).
- docs/user_guide/QUANTIZATION.md and the quantization skill document
  the gradient policy: Python-only, three phases, gradient_steps versus
  phase_forwards, magnitude scores with diagnostic signed benefits,
  consistency window (real SM120 runs measure ~0.57-0.69 and warn),
  unobserved groups, host/device caps versus user allocations, host stash
  versus RSS, and the AP-9 experimental gate.
- tests: public entry point, allocator selection re-derived from the
  report, bounded report schema, save/replay bitexactness without any
  callback, S0 guards, injected rollback failures, cross-thread
  suspension release, pending cache-v2 positive case, two-rank Gloo
  rejection and topology-checked replay, and real SM120 score/density
  runs for native FP8 and NVFP4.

### [cc65bf5](https://github.com/vipshop/cache-dit/commit/cc65bf51bef75628f8c72b9816465445cd02b5b2)

- **作者**: DefTruth
- **时间**: 2026-12-31T00:13:18Z
- **提交信息**: feat(magi2): add formal 482B NVFP4 TP8 pipeline and CLI entry points

Add Magi2FormalPipeline separate from Preview with fixed 16-step shifted Euler
sampling, formal sequence/coordinate packing, Qwen3.5 formal text features,
reference preprocessing, 44.1 kHz EAR and TurboVAED decoders, and explicit
magi2_formal_t2va / magi2_formal_i2va CLI registrations with fail-closed guards.

### [a0edc7d](https://github.com/vipshop/cache-dit/commit/a0edc7d4277c1188ab7566be7ebd0a9a584e7e95)

- **作者**: DefTruth
- **时间**: 2026-12-31T00:09:11Z
- **提交信息**: fix(quantization): clean released v2 markers and validate report group flags

- Remove only the released transformer's own v2 cache-mode markers and context names while preserving sibling contexts and the pipeline anchor.
- Validate report groups[].selected as a bool and sort reported group members order-independently.
- Cover the S2 callback exception release path, re-enable after release and sibling context preservation.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2027-01-01
**监控日期**: 2026-12-31
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99974
- **最后更新**: 2027-01-01T02:42:26Z

## 提交统计

- **昨日提交总数**: 63
- **提交者数量**: 52
- **主要提交者**: Wooseok Shin, stormchasingg, Calvin Chen

## AI分析总结

# vLLM 昨日提交综合分析（63 条）

## 1. 主要更新类型

- **Bug 修复**（约 26 条）：占最大比重，集中在 KV Offload、Spec Decode、MoE、EPD 架构、模型后端等模块。
- **性能优化**（约 16 条）：KV Offload 传输路径、MoE 共享专家流、Nemotron 通信重叠、分布式 all-reduce、前缀缓存并行哈希等。
- **功能新增**（约 10 条）：FSOffloadingSpec 新触发策略、混合范围加载、ViT CUDA Graph、LoRA 下载改进等。
- **重构与 CI**（约 11 条）：热路径简化、CI 任务调度调整、测试断言清理与依赖整理。

## 2. 关键变更点及与项目方向的关系

- **KV Offload 成为绝对主线**：63 条中约 20 条与 KV 卸载相关，涵盖租约管理、BlockStored 合并、文件系统并发写入、租约释放、滑动窗口存储边界、关闭安全性等，直接服务于项目"cheap serving"目标——通过分层存储降低 GPU 内存成本。
- **Spec Decode 持续打磨**：修复草稿解码填充 ID、metrics 保留、DSv4.1 自适应验证等，呼应"fast serving"的低延迟解码路线。
- **前缀缓存并行化（#68244）**：将 prompt 嵌入块的哈希计算由串行改为并行，降低长 prompt、高并发场景下的 CPU 开销，是可量化的吞吐收益。
- **EPD 架构稳定性加固（#78955）**：修复剖析请求与工作进程重复停止的问题，保障前缀分解、预填充与解码分离部署下 profiling 数据准确性和生命周期管理正确性。
- **MoE 性能调优**：共享专家 aux 流、Qwen3 FP8 批量不变性调优、设备中立流，针对主流模型的吞吐优化。
- **模型覆盖扩展**：Nemotron Shortcut、Mistral5 GDP conv、Granite Docling、Molmo3、Cohere2Vision 等多模态与新架构适配。
- **CI 与测试健康**：清理 `test_engine_core_tp` 中过期断言（#78961）、调整任务调度，降低假阳性，提升 CI 信号可信度。

## 3. 对项目的影响和潜在意义

- KV Offload 大量收敛性修复（并发写、租约、关闭时序）表明该子系统正从功能落地走向生产就绪，是分层推理架构成熟的关键信号。
- 性能提交多为细粒度优化（合并传输事件、跳过不必要的触发评估、并行哈希、直接文件操作），说明项目已进入"压榨每微秒"的精细化阶段。
- 平台中立改动（VMM 驱动统一、设备中立流、ROCm/XPU CI）体现 vLLM 对多硬件生态的承诺，降低 OOT 插件与非 NVIDIA 平台的接入成本。
- EPD 相关修复提升了剖析工具链可靠性，有助于开发者准确调优分离式部署，推动该架构从实验走向生产。

## 4. 值得关注的技术点

- **AI 智能体深度参与开发**：绝大多数提交由 vllm-agent、Claude、Codex、Copilot 等 AI 协同完成，反映 vLLM 工作流已高度 agent 化，也是大型开源项目协作方式演变的观察点。
- **租约（lease）生命周期管理**：多条提交围绕 retain/promotion/drop 租约，是并发正确性的核心抽象。
- **滑动窗口一致性**：KV Offload 与 KV Connector 中滑动窗口的存储/交接修复，对 Mistral 类模型的分层与 PD 分离场景至关重要。
- **并行哈希的粒度与安全性**：哈希块并行需保证块边界确定性与跨请求一致性，否则可能破坏缓存键正确性，值得审查其实现方式。
- **EPD 中 profiling 与 worker 停止的竞态**：涉及异步生命周期管理，修复模式可作为类似分布式组件的参考。
- **快照与 PID 命名空间隔离**：便携恢复的隔离设计，对弹性伸缩场景有前瞻价值。

## 5. 结合 README 项目背景的发展影响

README 定位 vLLM 为"人人可用的快速低成本 LLM 服务"。本日提交显示项目正沿三条主线推进：**降低成本**（KV Offload 生产化）、**提升速度**（Spec Decode、前缀缓存并行化与 MoE 热路径优化）、**扩大兼容**（多模型、多硬件、多模态）。KV Offload 的密集修复与性能提交预示分层卸载将成为下一版的核心卖点；EPD 修复则巩固了面向复杂部署场景的可靠性；测试与 CI 维护保障了高频迭代下的工程质量。整体而言，vLLM 在核心性能、前沿架构和工程健康三个层面同步推进，显示出"深挖核心、稳扎外围"的成熟节奏，正稳步向更稳定、更经济的生产级推理平台演进。

## 详细提交记录

### [3a5cc38](https://github.com/vllm-project/vllm/commit/3a5cc38a7b0b9ef7c17dc670ca186c3c651c1373)

- **作者**: Aaravos
- **时间**: 2026-12-31T20:41:27Z
- **提交信息**: [Bugfix][Spec Decode] Clear padded input IDs before standalone draft decode (#76906)

Signed-off-by: tgghzyh <430211065@qq.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [362c923](https://github.com/vllm-project/vllm/commit/362c923f3a48dcd3f3b6312e13326ef18b737149)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-31T19:28:32Z
- **提交信息**: [Perf][KV Offload] Grant the retain leases of a request in one pass (#77936)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c2f61f1](https://github.com/vllm-project/vllm/commit/c2f61f1e9894f2917ce34b7e5154afa421394a7b)

- **作者**: AlexHuang
- **时间**: 2026-12-31T19:26:28Z
- **提交信息**: [Test][KV Offload] Keep CPU rows alive after store-handler shutdown (#57506)

Signed-off-by: Alex <alex.tech.lab@outlook.com>
Signed-off-by: AlexHuang <alex.tech.lab@outlook.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7aa615d](https://github.com/vllm-project/vllm/commit/7aa615db27a40ecf94b9fb9e6e9c82759bc898cb)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-31T19:24:00Z
- **提交信息**: [Perf][KV Offload] Send one BlockStored for chunks that follow each other (#78940)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1f942d1](https://github.com/vllm-project/vllm/commit/1f942d1ff6e9fc6e980f50a272de5549b578f12e)

- **作者**: xiandan-erizo
- **时间**: 2026-12-31T19:21:01Z
- **提交信息**: [Perf][KV Offload] Skip store trigger evaluation until the next chunk boundary (#79021)

Signed-off-by: xiandan-erizo <xiandan.erizo@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [217461b](https://github.com/vllm-project/vllm/commit/217461bfb6db2c0a9d3d7c23183f108d80fa2d2f)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-31T19:17:23Z
- **提交信息**: [Bugfix][KV Offload] Count requests with a failed promotion by reason (#77393)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8f311e9](https://github.com/vllm-project/vllm/commit/8f311e92bda951921fcee9edf0e80a8287e80893)

- **作者**: HerronWonder
- **时间**: 2026-12-31T19:12:29Z
- **提交信息**: [KV Offload] Record transfer metrics directly in OffloadingStats (#79317)

Signed-off-by: wangheran <heran@bupt.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [08177c8](https://github.com/vllm-project/vllm/commit/08177c8bd2ca1429f10e7949bd27e0e98275dde3)

- **作者**: yourskenny
- **时间**: 2026-12-31T19:08:34Z
- **提交信息**: [Bugfix][KV Offload] Remove is_landing and claim demanded keys directly in _claim_fetch (#79155)

Signed-off-by: yourskenny <1439294008@qq.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [051b29b](https://github.com/vllm-project/vllm/commit/051b29b9ed79ed25ddad64805c4afecc90df9502)

- **作者**: tomeras91
- **时间**: 2026-12-31T18:06:16Z
- **提交信息**: [Perf][Model] Nemotron Shortcut: overlap the one-sided all-to-all and fuse the GDP prefill conv (#77301)

Signed-off-by: Tomer Asida <57313761+tomeras91@users.noreply.github.com>
Co-authored-by: amitz-nv <203509407+amitz-nv@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ac49322](https://github.com/vllm-project/vllm/commit/ac49322b66197d383517c1dc9d0288fa330b8b02)

- **作者**: AlexHuang
- **时间**: 2026-12-31T18:01:11Z
- **提交信息**: [Bugfix][KV Offload] Publish replicated FS files from one writer (#74824)

Signed-off-by: AlexHuang <alex.tech.lab@outlook.com>
Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [80f6b93](https://github.com/vllm-project/vllm/commit/80f6b93738b5f754eb3062d62e62eb48a226be47)

- **作者**: JimmyMeng
- **时间**: 2026-12-31T17:48:25Z
- **提交信息**: [KV Offload] Support store_trigger="on_preemption" in FSOffloadingSpec (#79158)

Signed-off-by: Mengmj <34678846+Mengmj@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [11fe4db](https://github.com/vllm-project/vllm/commit/11fe4dba2a474999d16fd6f4c34a28e2e89c80b3)

- **作者**: Yu-Cheng Chang (Andrew)
- **时间**: 2026-12-31T17:38:59Z
- **提交信息**: [Bugfix][KV Offload] Fix wrong output when a Mamba state is loaded past the hit (#79134)

Signed-off-by: Andrushika <69671930+Andrushika@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a3c6130](https://github.com/vllm-project/vllm/commit/a3c6130ef17c3458f5e6acd8120332836bcc2f9d)

- **作者**: mizu
- **时间**: 2026-12-31T17:22:07Z
- **提交信息**: [Refactor][KV Offload] Simplify CPU offloading hot paths from #77818 (#79286)

Signed-off-by: mizu <3203235490@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3c0ca6f](https://github.com/vllm-project/vllm/commit/3c0ca6fc30728a5168744f7d31ab8122bca8de4f)

- **作者**: Mikhail Kostryukov
- **时间**: 2026-12-31T17:18:50Z
- **提交信息**: [Bugfix][KV Offload] Store the sliding window at the last aligned decode boundary (#78273)

Signed-off-by: Mikhail Kostryukov <mike@triptrack.net>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [01fe3ae](https://github.com/vllm-project/vllm/commit/01fe3ae220e709c1c660004db061da1f2089d5d5)

- **作者**: stefankoncarevic
- **时间**: 2026-12-31T16:58:37Z
- **提交信息**: [Bugfix][MoE] Keep current_stream() in step around the shared-expert aux stream (#79359)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [5e068f6](https://github.com/vllm-project/vllm/commit/5e068f6543b1c72edfa67a6c2ea0518e3fdc9c7e)

- **作者**: Netanel Haber
- **时间**: 2026-12-31T15:59:29Z
- **提交信息**: [Model] Reuse Nemotron Shortcut checkpoints after prompt edits (#79072)

Signed-off-by: Netanel Haber <58652339+netanel-haber@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [471a75d](https://github.com/vllm-project/vllm/commit/471a75da991d85a0beef836836b3bd62e3cb162c)

- **作者**: stefankoncarevic
- **时间**: 2026-12-31T14:44:55Z
- **提交信息**: [CI][ROCm] Mirror Weight Reload Refit on AMD (#79049)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [41b9644](https://github.com/vllm-project/vllm/commit/41b9644671d95f869385230a5af7e06a5a4a8caf)

- **作者**: Wooseok Shin
- **时间**: 2026-12-31T13:26:50Z
- **提交信息**: [Bugfix][Transformers backend] Fix the engine crash on Granite Docling's fine route (#74308)

Signed-off-by: wooseok-shin <wsshin95@gmail.com>

### [a117150](https://github.com/vllm-project/vllm/commit/a1171507b8dcefa02f6d624dcf9aad34252d2b81)

- **作者**: liuzhenwei
- **时间**: 2026-12-31T12:35:27Z
- **提交信息**: [XPU][CI] Schedule V1 Executor + Worker job on 24 GiB+ (B60/B70) GPUs (#79334)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [e6830e1](https://github.com/vllm-project/vllm/commit/e6830e1a2f56ef2b52d3385d98c00598032a00a0)

- **作者**: Nikhil Suryawanshi
- **时间**: 2026-12-31T12:30:54Z
- **提交信息**: [Bugfix] FP8: keep layers inside modules_to_not_convert modules unquantized (#70395)

Signed-off-by: nikheal2 <suryawanshin74@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c598889](https://github.com/vllm-project/vllm/commit/c59888916aa64b177dce4c85593938e05574315a)

- **作者**: Yarikama
- **时间**: 2026-12-31T11:23:12Z
- **提交信息**: [MM] Support mm_device_do_normalize for Molmo3 (#75927)

Signed-off-by: yarikama <amaki30226@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7a9a188](https://github.com/vllm-project/vllm/commit/7a9a188badefb7ba70ca70c45627dd1ef235ace4)

- **作者**: Anton Peganov
- **时间**: 2026-12-31T11:07:05Z
- **提交信息**: [Misc] Align EVS license notice with Apache-2.0 (#79130)

Signed-off-by: Anton Peganov <apeganov@nvidia.com>

### [20ead72](https://github.com/vllm-project/vllm/commit/20ead72c7f19a0247b33ed062f943e063600c632)

- **作者**: Yiming Huang
- **时间**: 2026-12-31T11:00:39Z
- **提交信息**: [Bugfix][KV Offload] Keep KVCR shutdown safe after progress failure (#77533)

Signed-off-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>
Co-authored-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [50d868f](https://github.com/vllm-project/vllm/commit/50d868fc9ddf54a4141afc628eb9c8c5cb45e492)

- **作者**: amazing
- **时间**: 2026-12-31T10:44:13Z
- **提交信息**: [Perf][MoE] Tune batch-invariant Qwen3-30B FP8 on Hopper (#78510)

Signed-off-by: amazingljd <167693391+amazingljd@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c43b558](https://github.com/vllm-project/vllm/commit/c43b5581f8613304eccd389e6c80a8fab0e639e7)

- **作者**: Kaitzu
- **时间**: 2026-12-31T10:41:04Z
- **提交信息**: [Bugfix][KV Offload] Drop retention lease when refresh prunes all keys (#79217)

Signed-off-by: Kaitzu <kaitzu868@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9d63e1a](https://github.com/vllm-project/vllm/commit/9d63e1a5c4216c4f4eddfacec29d8f6e174a3b89)

- **作者**: Yufeng He
- **时间**: 2026-12-31T10:25:41Z
- **提交信息**: [Bugfix][Mistral5] Pad indexer heads when DeepGEMM scoring is active (#78788)

Signed-off-by: Yufeng He <40085740+he-yufeng@users.noreply.github.com>

### [2a22417](https://github.com/vllm-project/vllm/commit/2a224176815a58b759e066660d561aed13f860e5)

- **作者**: Mugennnnnn
- **时间**: 2026-12-31T10:03:05Z
- **提交信息**: [Bugfix][KV Offload] Finish pending drains when the manager goes idle (#77336)

Signed-off-by: Mugennnnnn <220760370+clud32@users.noreply.github.com>
Co-authored-by: Mugennnnnn <220760370+clud32@users.noreply.github.com>

### [59bea53](https://github.com/vllm-project/vllm/commit/59bea53bf715bd61667f7d7de1cbc3fafb353021)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-31T09:59:10Z
- **提交信息**: [Bugfix][Mistral5][PD] Override get_kv_cache_spec for GDP conv state TP slicing (#79004)

Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: Mistral Vibe <vibe@mistral.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1801a06](https://github.com/vllm-project/vllm/commit/1801a0663e828727026cede88c1238f07a8477cd)

- **作者**: amazing
- **时间**: 2026-12-31T09:59:00Z
- **提交信息**: [Bugfix][Kernel] Fix Triton GDN prefill crash when sequences x value heads reaches 65536 (#78248)

Signed-off-by: amazingljd <167693391+amazingljd@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8d729de](https://github.com/vllm-project/vllm/commit/8d729de02b20b6b8d7c5c70933fd0fb85e592925)

- **作者**: mizu
- **时间**: 2026-12-31T09:54:21Z
- **提交信息**: [Refactor][KV Offload] Remove canonical_mapping import from FileMapper (#79235)

Signed-off-by: mizu <3203235490@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b778334](https://github.com/vllm-project/vllm/commit/b7783348c094acb34152600131532b47a1ebd066)

- **作者**: sssqqeer
- **时间**: 2026-12-31T09:50:02Z
- **提交信息**: [Perf][KV Offload] Build direct FS file ops without per-element numpy reads (#78816)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: GPT-6.3 Astra <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5924803](https://github.com/vllm-project/vllm/commit/592480305b50f9354fe501802e911bf9b7b46cb7)

- **作者**: SmartVisionLLM
- **时间**: 2026-12-31T09:48:32Z
- **提交信息**: [HY4 Flash] Enable iHC sequence parallelism for HY4 / HY4.1 Flash (#78947)

Signed-off-by: Smart V <smartvllm@126.com>
Signed-off-by: hlin99 <2343425@qq.com>
Signed-off-by: SmartVisionLLM <smartvllm@126.com>
Co-authored-by: hlin99 <2343425@qq.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [e251b8d](https://github.com/vllm-project/vllm/commit/e251b8d380b9ce95c9ea452e7eaeda4f55a2c4ea)

- **作者**: feifei
- **时间**: 2026-12-31T09:16:34Z
- **提交信息**: [Model Loader][Preload] Support in-place weight reload for model_share (#78411)

Signed-off-by: Yunong He <25118657+fuhefei@users.noreply.github.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [7b2f3c0](https://github.com/vllm-project/vllm/commit/7b2f3c0d4228abda042f301df4eba22fd891168f)

- **作者**: Yaodong Shen (buduoqiu)
- **时间**: 2026-12-31T09:09:04Z
- **提交信息**: [MM][CG] Support ViT encoder CUDA Graph for Cohere2Vision (#78069)

Signed-off-by: buduoqiu <shenyaodong@hhu.edu.cn>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [f3ba3b6](https://github.com/vllm-project/vllm/commit/f3ba3b66c9cff7056f991d8f5a30d751419930b1)

- **作者**: Haoyang Ping
- **时间**: 2026-12-31T09:02:56Z
- **提交信息**: [Bugfix][Spec Decode] Preserve per-request metrics for frontend stop strings (#70292)

Signed-off-by: Haoyang Ping <pinghaoyang0324@163.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [23e1868](https://github.com/vllm-project/vllm/commit/23e1868704b1413fc98b38ec265bd94c30f10965)

- **作者**: jiuyueQ
- **时间**: 2026-12-31T09:02:36Z
- **提交信息**: [Bugfix][KV Offload] Recheck stop event under manager lock in _tier_poll_loop() (#78409)

Signed-off-by: jiuyueQ <631905507@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [33e7ce7](https://github.com/vllm-project/vllm/commit/33e7ce744cee2aa5603aa451550c5b8e8d8067f1)

- **作者**: Abdul Aziz Mohammed
- **时间**: 2026-12-31T08:35:05Z
- **提交信息**: [Bugfix][LoRA] Download only the adapter from a LoRA repository (#78144)

Signed-off-by: Abdul Aziz Mohammed <188533195+axm0@users.noreply.github.com>
Co-authored-by: Abdul Aziz Mohammed <188533195+axm0@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [09601dc](https://github.com/vllm-project/vllm/commit/09601dcd04a1f2489a92a18db54674a3ae0f03ab)

- **作者**: ai-jz
- **时间**: 2026-12-31T08:08:59Z
- **提交信息**: [Spec Decode][DSv4.1] Support adaptive verification in the specialized decode (#77326)

Signed-off-by: ai-jz <156989844+ai-jz@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8be30d1](https://github.com/vllm-project/vllm/commit/8be30d1f2e5f0fed7a144186d26306c1eaf4b0e9)

- **作者**: Sheng Qiang
- **时间**: 2026-12-31T07:54:13Z
- **提交信息**: [Bugfix][Pooling] Preserve cross-encoder token_type_ids during CUDA graph replay (#78379)

Signed-off-by: Thysrael <thysrael@163.com>
Co-authored-by: GPT-6.3 Astra <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [67984f1](https://github.com/vllm-project/vllm/commit/67984f11fcb851af104f67a1382d759c176c7a6a)

- **作者**: feifei
- **时间**: 2026-12-31T07:22:49Z
- **提交信息**: [Frontend] Restore initialized snapshots onto another GPU (#71446)

Signed-off-by: Yunong He <ali_yuno@linux.alibaba.com>
Signed-off-by: Yunong He <25118657+fuhefei@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [dabe2a5](https://github.com/vllm-project/vllm/commit/dabe2a512f5d57022c129a61c67e48a7ddb8c6ad)

- **作者**: Hemant Kumar
- **时间**: 2026-12-31T06:59:22Z
- **提交信息**: [KV Offload] Validate remaining offload options at startup (#77359)

Signed-off-by: Hemant <heman10x@gmail.com>
Co-authored-by: Gemini 4 Neon <noreply@google.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d1277e2](https://github.com/vllm-project/vllm/commit/d1277e2e7e5d9c132dca3d1b1098126b6746f98c)

- **作者**: Lantao Jin
- **时间**: 2026-12-31T06:44:42Z
- **提交信息**: [Bugfix][Spec Decode] Count only real drafts of lookup speculators as draft tokens (#74924)

Signed-off-by: Lantao Jin <ltjin@amazon.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [554b675](https://github.com/vllm-project/vllm/commit/554b67566cd2e880869fcde0a3c09371254db41f)

- **作者**: JimmyMeng
- **时间**: 2026-12-31T06:41:55Z
- **提交信息**: [KV Offload] Support hybrid range loads in OffloadingConnector (#78827)

Signed-off-by: Mengmj <34678846+Mengmj@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a2fdb5d](https://github.com/vllm-project/vllm/commit/a2fdb5d52eebb7bad5be1e4ab6ef0ff4c64ba629)

- **作者**: liuzhenwei
- **时间**: 2026-12-31T06:41:07Z
- **提交信息**: [XPU][CI] Move test_llava_onevision2_5 to B70 multimodal job (#79200)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [fd2d787](https://github.com/vllm-project/vllm/commit/fd2d787a09a06e20ca91f8bde53df750c022c33b)

- **作者**: Tryambak Kaushik
- **时间**: 2026-12-31T06:36:16Z
- **提交信息**: [Model][Multimodal] Support device normalization for Nemotron Parse 3.5 (#77295)

Signed-off-by: tryambak2019 <8782252+tryambak2019@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [223d492](https://github.com/vllm-project/vllm/commit/223d4926046fe2fd8b2d808e85079bdb91d7120e)

- **作者**: sungsoo ha
- **时间**: 2026-12-31T06:22:11Z
- **提交信息**: [Perf][Distributed] Set FlashInfer all-reduce limits for Rubin (#79186)

Signed-off-by: Sungsoo Ha <sungsooh@nvidia.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [306309b](https://github.com/vllm-project/vllm/commit/306309b334368d11e05670c05e36544134546267)

- **作者**: yingnazhang880-cloud
- **时间**: 2026-12-31T06:14:02Z
- **提交信息**: [Bugfix][Profiler] Fix short Nsight traces and vectorize kernel time attribution (#78436)

Signed-off-by: yingnazhang880-cloud <368228085+yingnazhang880-cloud@users.noreply.github.com>
Co-authored-by: yingnazhang880-cloud <368228085+yingnazhang880-cloud@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [efadc5a](https://github.com/vllm-project/vllm/commit/efadc5a9cee77f6f3017d7770e8973b3566bdfad)

- **作者**: stormchasingg
- **时间**: 2026-12-31T06:05:18Z
- **提交信息**: [Feature][MoE] Use device-neutral streams for shared-expert overlap (#79058)

Signed-off-by: stormchasingg <24808860+stormchasingg@users.noreply.github.com>
Co-authored-by: stormchasingg <24808860+stormchasingg@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c314ea5](https://github.com/vllm-project/vllm/commit/c314ea5e6cf09bdc389a86412c08f918126a1fa3)

- **作者**: feifei
- **时间**: 2026-12-31T04:41:27Z
- **提交信息**: [Snapshot] Isolate portable restores in a dedicated PID namespace (#75604)

Signed-off-by: Yunong He <ali_yuno@linux.alibaba.com>
Signed-off-by: Yunong He <25118657+fuhefei@users.noreply.github.com>
Co-authored-by: Song Liu <13608003927@163.com>

### [2419ebe](https://github.com/vllm-project/vllm/commit/2419ebe45407478a3587ae39a061ccea4ebc03aa)

- **作者**: Xin Yang
- **时间**: 2026-12-31T04:36:14Z
- **提交信息**: Add xyang16 to CODEOWNERS (#79244)

Signed-off-by: Xin Yang <xyangx@amazon.com>

### [cb2d107](https://github.com/vllm-project/vllm/commit/cb2d1077be85664a552fce40cf3d74bcd1820731)

- **作者**: Vito Lin
- **时间**: 2026-12-31T04:33:16Z
- **提交信息**: [Bugfix][ROCm] Do not treat gfx1201 as SM120 in get_paged_mqa_page_sizes (#78515)

Signed-off-by: vito-lin-dev <ac1246897@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [b4f8b0a](https://github.com/vllm-project/vllm/commit/b4f8b0a09e55dc2f794e8a72f1d5e08901718894)

- **作者**: Jee Jee Li
- **时间**: 2026-12-31T04:12:51Z
- **提交信息**: [Perf][LoRA] Fork MoE LoRA onto the aux stream right after routing (#75307)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [6b1a2be](https://github.com/vllm-project/vllm/commit/6b1a2be6c28b269fa94ba27576a5c79717cbfa2a)

- **作者**: Yifan Qiao
- **时间**: 2026-12-31T03:58:44Z
- **提交信息**: [Bugfix][KV Connector] Preserve the sliding window at P/D handoff (#59330)

Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b00d379](https://github.com/vllm-project/vllm/commit/b00d37929c50a7f5980ac3c97cce493a4cdf6992)

- **作者**: sssqqeer
- **时间**: 2026-12-31T03:46:31Z
- **提交信息**: [EC][Mooncake] Reclaim receive slots and track shared pushes on ec_both (#78966)

Signed-off-by: shibin <306219114@qq.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7c6c9af](https://github.com/vllm-project/vllm/commit/7c6c9af4a54a5f0070ae90f0c29279da562d6aee)

- **作者**: Jungjun Hur
- **时间**: 2026-12-31T03:46:06Z
- **提交信息**: [Bugfix][EC] Account for temporary cleanup bytes during filesystem tier eviction (#79110)

Signed-off-by: jjhur <soss3264@gmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1b7078e](https://github.com/vllm-project/vllm/commit/1b7078e2df4e1a9f4859602863fb51f6c60e7e1a)

- **作者**: wang.yuqi
- **时间**: 2026-12-31T03:35:32Z
- **提交信息**: [Frontend] Remove deprecated entrypoint modules. (#79202)

Signed-off-by: wang.yuqi <noooop@126.com>

### [6575555](https://github.com/vllm-project/vllm/commit/6575555764e8f5de27237a14c039ad0fd5f44a3c)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-31T03:29:34Z
- **提交信息**: [CI][CP] Refactor nightly context parallel tests and remove dead coverage (#75250)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Antigravity <noreply@google.com>

### [a985b0b](https://github.com/vllm-project/vllm/commit/a985b0b8acc7710c82f6fb6d045c96829b1d3fd2)

- **作者**: AkazaSatsuki
- **时间**: 2026-12-31T03:26:58Z
- **提交信息**: [KV Connector][Mooncake] Use KVCacheMemory for registration for MooncakeStore (#78892)

Signed-off-by: AkazaSatsuki <368836698+AkazaSatsuki@users.noreply.github.com>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: AkazaSatsuki <368836698+AkazaSatsuki@users.noreply.github.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>

### [b923a4f](https://github.com/vllm-project/vllm/commit/b923a4fc25d95cab6e05ef895d439924e512ee72)

- **作者**: Angazenn
- **时间**: 2026-12-31T03:20:18Z
- **提交信息**: [Core][Platform] Unify VMM driver dispatch via Platform.get_vmm_driver_cls to support OOT plugins (#78970)

Signed-off-by: Angazenn <supperccell@163.com>
Co-authored-by: JIACHENG XU <56331162+Spicy-Stick@users.noreply.github.com>
Co-authored-by: wzrd <floatlibai@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [afd85c2](https://github.com/vllm-project/vllm/commit/afd85c20444aa718cbe81e6161d54b2bce15e656)

- **作者**: Hexiang Wang
- **时间**: 2026-12-31T02:09:34Z
- **提交信息**: [Frontend][DeepSeek-V4.1] Use the prefix token cache in the DeepSeek-V4.1 renderer (#71502)

Signed-off-by: Taoyu Zhu <zhutaoyu97@gmail.com>
Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Signed-off-by: AlexMa616 <hantingma616@gmail.com>
Co-authored-by: Taoyu Zhu <zhutaoyu97@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: AlexMa616 <hantingma616@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b45766d](https://github.com/vllm-project/vllm/commit/b45766d680b3d0c6f32510ffcb754279ca70b06c)

- **作者**: Luis 🚀
- **时间**: 2026-12-31T01:14:19Z
- **提交信息**: [Perf][Core] Hash prompt-embeds blocks in parallel for prefix caching (#68244)

Signed-off-by: Luis Robaina <luis@protopia.ai>
Signed-off-by: Jennifer Cwagenberg <candiedcode@gmail.com>
Signed-off-by: Luis 🚀 <luisfabian1545@gmail.com>
Co-authored-by: Jennifer Cwagenberg <candiedcode@gmail.com>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>

### [30d11c5](https://github.com/vllm-project/vllm/commit/30d11c57b8f83843d5e272e0aa38209fd7caa321)

- **作者**: Calvin Chen
- **时间**: 2026-12-31T01:05:52Z
- **提交信息**: [Bugfix][EPD] Fix profiling requests and stop the same workers (#78955)

Signed-off-by: calvin chen <calvinchen0327@gmail.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [734362c](https://github.com/vllm-project/vllm/commit/734362c024f417480da954205bce5262212f9cce)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-31T00:47:33Z
- **提交信息**: [CI][Test] Drop stale num_cpu_blocks assertion from test_engine_core_tp (#78961)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2027-01-01
**监控日期**: 2026-12-31
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8768
- **最后更新**: 2027-01-01T01:42:48Z

## 提交统计

- **昨日提交总数**: 31
- **提交者数量**: 30
- **主要提交者**: htydecode, Elivis.AI, Maithili Joshi

## AI分析总结

# vllm-omni 昨日提交分析（第 1/1 批，共 31 条）

## 1. 主要更新类型
- **Bug 修复占比最高**（约 11 条）：覆盖流式 TTS、音频采样率、双工会话、FP16 溢出等
- **功能新增**（约 8 条）：新增 Wan VSA 稀疏执行、Hy-SimulMT 批量语音翻译、DM1-Flash、MAGI-2 量化内核等
- **性能优化**（约 6 条）：Qwen3-Omni 残差码预测加速、MiniCPM-o 提示注意力共享、分布式 VAE、QKV RoPE 融合
- **文档/CI 更新**（约 6 条）：v0.36.0 发布文档、双工配方、CODEOWNERS 精简

## 2. 关键变更点与项目方向的关系
- **多模态推理的硬件适配深化**：Ascend、Intel XPU、CUDA 三线并进，新增 W8A16 FP8 MoE 内核、MXFP8 量化、稀疏执行，体现了 README 中"fast and cheap omni-modality model serving"的低成本高效目标
- **双工（duplex）语音交互趋于成熟**：多个 MiniCPM-o 双工相关提交（上下文缓存、force_listen、A100/RTX PRO 配方）说明实时语音对话是核心发力点
- **模型矩阵扩张**：MAGI-2、Vidu S3 Pro、PiperX、IndexTTS-2、MiMo-Audio、Step-Audio2 等新模型接入，强化"omni-modality"覆盖

## 3. 对项目的影响和潜在意义
- 修复集中在流式输出与采样率边界情况，提升生产环境稳定性
- 自定义管线启动契约校验、非有限参数拒绝等防御性改动，增强 API 健壮性
- 发布文档更新暗示 v0.36.0 版本收尾，项目进入新的发布周期

## 4. 值得关注的技术点
- **MoE 量化内核融合**：CUDA Triton 实现 W8A16 FP8，配合 Ascend MXFP8，跨硬件统一量化路径
- **跨会话提示注意力共享**：MiniCPM-o 复用 KV 缓存降低多轮双工延迟
- **扩散模型主机权重协调**：本地/共享/分片三种权重管理策略统一，对大模型内存管理有借鉴价值
- **Qwen3-Omni FP16 溢出修复**：Talker 投影 dtype 不匹配是实际部署常见坑

## 5. 对项目发展的影响
README 强调"Easy, fast, and cheap"的全模态模型服务。本批提交通过：(a) 多硬件后端（XPU/Ascend/CUDA）性能内核补齐，降低部署成本；(b) 双工语音配方与文档完善，降低上手门槛；(c) 大量边界 Bug 修复，提升易用性与可靠性。整体呈现从功能铺开转向**生产就绪化**的趋势，尤其在实时双工交互和跨硬件量化两个方向建立了较强的技术壁垒。

## 详细提交记录

### [5fc612b](https://github.com/vllm-project/vllm-omni/commit/5fc612b97b3325c03ff626e102e6ac5719c8427a)

- **作者**: Yi Liu
- **时间**: 2026-12-31T22:17:45Z
- **提交信息**: [Feature][XPU] Add Wan VSA sparse execution (#10988)

Signed-off-by: yiliu30 <yi4.liu@intel.com>
Co-authored-by: Chendi.Xue <chendi.xue@intel.com>

### [369b278](https://github.com/vllm-project/vllm-omni/commit/369b2784b3e421c7b80cc353d418709aa7ad1637)

- **作者**: Maithili Joshi
- **时间**: 2026-12-31T16:30:15Z
- **提交信息**: [Model] Add Hy-SimulMT batch speech translation (#12827)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [812916a](https://github.com/vllm-project/vllm-omni/commit/812916a74531ed08e16f2326f78c650434ec91ef)

- **作者**: Hongsheng Liu
- **时间**: 2026-12-31T14:53:09Z
- **提交信息**: [Doc] Update release and upgrade docs for v0.36.0 (#13539)

Signed-off-by: hsliu_ustc <hsliu_ustc@noreply.gitcode.com>
Co-authored-by: hsliu_ustc <hsliu_ustc@noreply.gitcode.com>

### [44996bd](https://github.com/vllm-project/vllm-omni/commit/44996bd33fab2a52f6176e1cb9535e7e8f1155f7)

- **作者**: Inference_
- **时间**: 2026-12-31T13:25:05Z
- **提交信息**: [Core] Validate custom pipeline startup contract before worker initialization (#10017)

Signed-off-by: Inference1 <3617237115@qq.com>

### [04e65ff](https://github.com/vllm-project/vllm-omni/commit/04e65ff07d60d47724294460e8a8561fd7cfe96f)

- **作者**: y-null
- **时间**: 2026-12-31T11:00:01Z
- **提交信息**: [Perf][Ascend] Use native aligned prefill graphs for MiniCPM-o 4.5 Turn (#13357)

Signed-off-by: y_null <y_null@qq.com>

### [72c4d8e](https://github.com/vllm-project/vllm-omni/commit/72c4d8ef9eacc7ebd89d41d661ece9f929fd2517)

- **作者**: JiangJie Zhang
- **时间**: 2026-12-31T10:41:37Z
- **提交信息**: [Model][Kernel] Add fused CUDA Triton W8A16 FP8 MoE kernels for MAGI-2 (#13400)

Signed-off-by: Jader <yjader@foxmail.com>

### [9ed8099](https://github.com/vllm-project/vllm-omni/commit/9ed8099d4a19262fe5521a21cd9e40012267f87f)

- **作者**: Oliver7th
- **时间**: 2026-12-31T10:21:34Z
- **提交信息**: [Hardware][Ascend] Enable online MXFP8 and mixed MX quantization for MAGI-2 (#13429)

Signed-off-by: fangzhengyi <f00971670@china.huawei.com>
Co-authored-by: fangzhengyi <f00971670@china.huawei.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [5fee238](https://github.com/vllm-project/vllm-omni/commit/5fee238cd9e8e6708efd22a0995475c544b760e1)

- **作者**: Hongsheng Liu
- **时间**: 2026-12-31T10:07:18Z
- **提交信息**: [CI/Build][Doc] Slim CODEOWNERS to active on-duty module reviewers (#13450)

Signed-off-by: hsliu_ustc <hsliu_ustc@noreply.gitcode.com>
Co-authored-by: hsliu_ustc <hsliu_ustc@noreply.gitcode.com>

### [7d99a7a](https://github.com/vllm-project/vllm-omni/commit/7d99a7ad17892a4e1f44dff9af8a46c718346041)

- **作者**: psv666
- **时间**: 2026-12-31T09:57:40Z
- **提交信息**: [Kernel][Model] Speed up Qwen3-Omni residual code prediction on CUDA (#13096)

Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: NATURE <wzliu@connect.hku.hk>

### [4656420](https://github.com/vllm-project/vllm-omni/commit/4656420e65304e8233fd6333edc2edab473adc8b)

- **作者**: yezhi0312
- **时间**: 2026-12-31T09:22:30Z
- **提交信息**: [Bugfix][Core] Release duplex runner slots before request readmission (#13475)

Signed-off-by: yezhi0312 <liuyue199903@icloud.com>
Co-authored-by: yezhi0312 <liuyue199903@icloud.com>

### [d70257c](https://github.com/vllm-project/vllm-omni/commit/d70257c771a0e9a540c51c3828a3b99dc9250b42)

- **作者**: htydecode
- **时间**: 2026-12-31T08:19:47Z
- **提交信息**: [Bugfix][MOSS-TTS] Break owner-level reference cycles for graph cleanup (#12899)

Signed-off-by: htydecode <409919778@qq.com>

### [cfda87e](https://github.com/vllm-project/vllm-omni/commit/cfda87e85366792a2872baaa39ff563ea003b7fb)

- **作者**: Haoyang Ping
- **时间**: 2026-12-31T07:03:46Z
- **提交信息**: [Model] Avoid repeated CA loading for Qwen3-Omni HTTP history calibration (#13430)

Signed-off-by: Haoyang Ping <pinghaoyang0324@163.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [6382b18](https://github.com/vllm-project/vllm-omni/commit/6382b18b8869eef36702df2b9bdf98dcc630df63)

- **作者**: Yash Pratap Singh
- **时间**: 2026-12-31T06:59:20Z
- **提交信息**: [Docs] Qwen3-Omni: Thinker speculation needs prefix caching off (#12917)

Signed-off-by: pratapyash <yashsingh20001@gmail.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [242c800](https://github.com/vllm-project/vllm-omni/commit/242c800633f3d683d5ac30b5fd47f825e4869e7b)

- **作者**: Zhenqiang Xu
- **时间**: 2026-12-31T06:49:44Z
- **提交信息**: [Hardware][Ascend] Fuse QKV RoPE in Vidu S3 Pro Avatar and the shared refiner (#12888)

Signed-off-by: zqxu <xuzhenqiang3@huawei.com>
Signed-off-by: jasper <810949802@qq.com>
Co-authored-by: zqxu <xuzhenqiang3@huawei.com>

### [363fdf0](https://github.com/vllm-project/vllm-omni/commit/363fdf0b94d5847bb441e077b7373c61e7b663f1)

- **作者**: Lingwei1943
- **时间**: 2026-12-31T06:16:28Z
- **提交信息**: [Bench][Speech] document per-backend audio_ttfp scope; keep the first-packet header scope-neutral (#11884)

Signed-off-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: Lingwei1943 <lingwei1943@users.noreply.github.com>

### [96a1361](https://github.com/vllm-project/vllm-omni/commit/96a1361db026f7e2d2ff65bd0ee0f8b22947f863)

- **作者**: amy-why-3459
- **时间**: 2026-12-31T06:06:35Z
- **提交信息**: [Bugfix] Hold per-turn force_listen in MiniCPM-o 5.5 video duplex test (#13489)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [7b4e26c](https://github.com/vllm-project/vllm-omni/commit/7b4e26c50b5b4267acdb0e3d7c42cf93d4bbc427)

- **作者**: Elivis.AI
- **时间**: 2026-12-31T06:02:04Z
- **提交信息**: [Doc] Add MiniCPM-o 5.5 A100 duplex recipe (#13466)

Signed-off-by: Elivis <elivis.ai@outlook.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [5fa99db](https://github.com/vllm-project/vllm-omni/commit/5fa99dbdc1d79f4258392b3336c6361e197d6eca)

- **作者**: izowie
- **时间**: 2026-12-31T05:43:29Z
- **提交信息**: [Bugfix] Accept the native 22050 Hz sample rate in IndexTTS-2 adapters (#12115)

Signed-off-by: izowie <zowie_chen@163.com>

### [5ed6a85](https://github.com/vllm-project/vllm-omni/commit/5ed6a85d66c1ed978e6ff6b7b090e7c49dccc9cd)

- **作者**: Usama Aslam
- **时间**: 2026-12-31T05:41:58Z
- **提交信息**: [Bugfix] Split streamed TTS text on the Urdu full stop (#11915)

Signed-off-by: theusamaaslam <usamaaslam081@gmail.com>

### [276133b](https://github.com/vllm-project/vllm-omni/commit/276133bd0d76fa279541fb2715c135a074a916fe)

- **作者**: Audrey Mao
- **时间**: 2026-12-31T05:39:10Z
- **提交信息**: [Bugfix] Apply 20ms raised-cosine tail fade in IndexTTS2/2.5 S2Mel decoder (#12538)

Signed-off-by: Audrey Mao <mynotwo@126.com>

### [5996f22](https://github.com/vllm-project/vllm-omni/commit/5996f225422fda318ff5b1d9f45b1af53e9e8601)

- **作者**: Jicheng Li
- **时间**: 2026-12-31T05:38:01Z
- **提交信息**: [Bugfix] MiMo-Audio: do not resend the final codec chunk on flush (#12946)

Signed-off-by: Li-Jicheng <17228089+Li-Jicheng@users.noreply.github.com>
Co-authored-by: Li-Jicheng <17228089+Li-Jicheng@users.noreply.github.com>

### [d0c2efb](https://github.com/vllm-project/vllm-omni/commit/d0c2efbc92107ab1e332388c362dbfd8c4c98947)

- **作者**: fbqqz
- **时间**: 2026-12-31T05:10:31Z
- **提交信息**: [Bugfix] Reject non-finite audio generation timing parameters (#9935)

Signed-off-by: fbqqz <36816313+ProvenceLavanda@users.noreply.github.com>

### [b86660c](https://github.com/vllm-project/vllm-omni/commit/b86660c3c0e60bd058f4079d92ea6c08f1de6e01)

- **作者**: Dominic Cabansay
- **时间**: 2026-12-31T05:08:11Z
- **提交信息**: [Bugfix] P-Image-OSS: return 400 for prompts over 4096 tokens (#13464)

Signed-off-by: dominicddl <181409119+dominicddl@users.noreply.github.com>
Co-authored-by: dominicddl <181409119+dominicddl@users.noreply.github.com>

### [9712840](https://github.com/vllm-project/vllm-omni/commit/9712840ffdc66a8f06f642c193381b5d20dc822c)

- **作者**: async
- **时间**: 2026-12-31T05:05:57Z
- **提交信息**: [Bugfix] Fix Step-Audio2 audio embedding merge with vLLM 0.36 (#13421)

Signed-off-by: async <719939143@qq.com>

### [08801b7](https://github.com/vllm-project/vllm-omni/commit/08801b7198d614b3a2d00f17207320ca2960dd7f)

- **作者**: YuXuanZhou
- **时间**: 2026-12-31T05:05:30Z
- **提交信息**: [Bugfix][Qwen3-Omni] Fix FP16 overflow and Talker projection dtype mismatches (#13059)

Signed-off-by: Qiuzhi Developer <198601147+YZYY95K@users.noreply.github.com>
Co-authored-by: Qiuzhi Developer <198601147+YZYY95K@users.noreply.github.com>

### [b29ddda](https://github.com/vllm-project/vllm-omni/commit/b29dddaef71dc88b7f4a1b00a0cd0294b53735ec)

- **作者**: 汪志鹏
- **时间**: 2026-12-31T04:30:47Z
- **提交信息**: [Model] Add native DM1-Flash support for PiperX (#13195)

Signed-off-by: Wang Zhipeng <wangzhipeng628@gmail.com>

### [9fe4bc3](https://github.com/vllm-project/vllm-omni/commit/9fe4bc3d10a7c6fdb4ba5c3ebb24e654d837e399)

- **作者**: BeatSeat
- **时间**: 2026-12-31T03:17:35Z
- **提交信息**: [Perf][MiniCPM-o] Cross-session prompt attention sharing and duplex context caching (#9164)

Signed-off-by: BeatSeat <wendavid552@gmail.com>

### [d1b3597](https://github.com/vllm-project/vllm-omni/commit/d1b359790dac783447b5f66ff571d2bc9fefc2cb)

- **作者**: Anjie Hou
- **时间**: 2026-12-31T02:57:00Z
- **提交信息**: [Core][Diffusion] Coordinate local, shared and sharded host weights (#13263)

Signed-off-by: specture724 <specture724@gmail.com>

### [2abb482](https://github.com/vllm-project/vllm-omni/commit/2abb4828d141ddca997d3b46dbde9cae81ffe4bd)

- **作者**: Chendi.Xue
- **时间**: 2026-12-31T02:25:42Z
- **提交信息**: [Perf][Hardware][Intel] Distributed VAE: gather tiles with all-gather on XPU (xccl) (#11639)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>

### [a344c85](https://github.com/vllm-project/vllm-omni/commit/a344c852ff00a1ec6ca8c302b2333948fa3b704b)

- **作者**: Li Ningke
- **时间**: 2026-12-31T02:24:20Z
- **提交信息**: [Recipe] Add MiniCPM-o 5.5 duplex speech on one RTX PRO 6000 (#13455)

Signed-off-by: Ningke-Li <lnk_01@126.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [737c448](https://github.com/vllm-project/vllm-omni/commit/737c4482a5bdd4dd79b146424f46ea1b55512f00)

- **作者**: wuli666
- **时间**: 2026-12-31T01:00:01Z
- **提交信息**: [Doc] Add @wuli666 to committers and CODEOWNERS (#13445)

Signed-off-by: wuli666 <421774554@qq.com>

---
