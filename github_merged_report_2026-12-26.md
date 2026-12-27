# GitHub Stars 合并报告 - 2026-12-26

**合并日期**: 2026-12-27
**监控日期**: 2026-12-26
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


**报告日期**: 2026-12-27
**监控日期**: 2026-12-26
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2357
- **最后更新**: 2026-12-24T06:04:51Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-27
**监控日期**: 2026-12-26
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3117
- **最后更新**: 2026-12-25T14:12:26Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 1
- **主要提交者**: Bilang ZHANG

## AI分析总结

# LightX2V 昨日提交分析（第 1/1 批）

## 1. 主要更新类型

本次提交全部为**重构（Refactoring）**，无功能性新增、Bug修复或性能优化。三条提交均属于代码结构优化和工程整洁度提升。

## 2. 关键变更点及其与项目整体方向的关系

- **Skill 发现与组织的精简（#1899）**：梳理了技能（Skill）的注册与查找机制，使框架中各组件（如模型加载、推理管道等）的插件化调度更加清晰。这与项目作为**轻量级视频推理框架**的模块化定位高度一致，有助于后续快速接入新模型或新后端。
- **量化与流式工具的合并（#1897）**：将分散在多处的量化（quantization）和流式（streaming）处理逻辑收敛到统一模块。量化是 LightX2V 的核心卖点之一（低显存、低延迟），合并后代码路径更短、维护成本更低。
- **权重转换与检查点加载的精简（#1896）**：优化了权重格式转换（如 safetensors、checkpoint 等）和加载流程。对于一个需要兼容多种模型格式的推理框架，这一重构直接降低了出错风险并提升了加载效率。

三者共同指向一个主题：**减少代码重复、统一公共工具、降低模块间耦合**。

## 3. 对项目的影响和潜在意义

- **短期**：不影响任何对外行为或 API，用户和下游集成方无需做任何适配，属于"零破坏"重构。
- **中期**：为即将到来的新功能或模型支持（如新的视频模型架构、新的量化算法）铺路——更集中的工具模块意味着新功能只需在一处扩展。
- **长期**：提升了仓库的可维护性，降低新贡献者的上手门槛，使社区协作更高效。

## 4. 值得关注的技术点

- **量化工具收敛**：关注 #1897 后量化相关代码的公共 API 是否更简洁，是否为后续支持新的量化格式（如 INT4/FP8）留出了扩展点。
- **权重加载流程**：#1896 中对 checkpoint 加载路径的精简，可能影响多卡、分布式场景下的加载性能，值得在实际部署中验证。
- **Skill/插件机制**：#1899 涉及的发现机制是框架扩展性的根基，后续若有新增模型支持，大概率会依赖此机制。

## 5. 基于 README 背景对项目发展的影响

LightX2V 作为轻量级视频推理框架，README 强调多后端支持（Docker、多设备）、多语言文档和社区协作。本次三条重构提交表明项目正处于**工程质量打磨期**——在功能趋于稳定后主动清理技术债务。这种策略有助于：

- 为后续版本引入更复杂的模型和推理特性做准备；
- 吸引更多外部贡献者，因为清晰的模块结构降低了贡献门槛；
- 维护 Apache 2.0 开源项目的长期可持续性，减少后期因代码腐化导致的维护成本上升。

总体而言，这是一组低风险、高价值的工程质量提升，标志着 LightX2V 正从功能快速迭代阶段稳步过渡到架构稳健阶段。

## 详细提交记录

### [f6682c1](https://github.com/ModelTC/LightX2V/commit/f6682c1384a131681ee961df50ee0f6982fc9831)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-26T12:07:08Z
- **提交信息**: refactor: streamline LightX2V skill discovery and organization (#1899)

### [5dacf65](https://github.com/ModelTC/LightX2V/commit/5dacf6507453c5d4dd54db8f3c900fe98b4a4201)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-26T10:43:07Z
- **提交信息**: refactor: consolidate quantization and streaming utilities (#1897)

### [e108e16](https://github.com/ModelTC/LightX2V/commit/e108e16172f232c8ad7b3fb5a5c20c043dceb9fa)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-26T10:20:50Z
- **提交信息**: refactor: streamline weight conversion and checkpoint loading (#1896)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-27
**监控日期**: 2026-12-26
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35199
- **最后更新**: 2026-12-27T00:41:29Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-27
**监控日期**: 2026-12-26
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40230
- **最后更新**: 2026-12-27T01:25:27Z

## 提交统计

- **昨日提交总数**: 83
- **提交者数量**: 57
- **主要提交者**: SSH, dengyx21, Tanmoy Sarkar

## AI分析总结

# SGLang 昨日提交合并分析（共 83 项）

## 1. 主要更新类型

- **Bug 修复**占比最高（约 30 项），覆盖内存缓存、模型加载、quantization、服务端参数，以及 DeepSeek-V4 RoPE、beam-search 日志和、权重同步 IPC、Triton 动态步长、约束解码队列轮询等核心推理路径。
- **性能优化**约 20 项，集中在 AMD ROCm 内核、调度器与量化重排。
- **功能新增**约 19 项，涉及 SWA 缓存策略、rust-server TLS、diffusion VAE 加速、多后端 KV 传输。
- **重构**约 6 项，主要是投机解码（spec）与调度器结构整理；其余为文档、测试与 CI 更新，其中文档集中在 Ascend NPU 使用/调优指引与贡献规则整理。

## 2. 关键变更点与项目方向的关系

- **多硬件后端持续扩张**：大量 `[AMD]` 提交（DSA 内核、MoE 修复、ROCm 7.0 编译、aiter 升级）之外，XPU 默认启用完整解码图并支持 PD 增量 KV 传输，NPU 支持 KDA DWDP 预填充与序列长度设备驻留，MLU 新增 int8 KV cache。三线并行直接呼应 SGLang 跨平台高性能推理的定位，降低对单一 CUDA 生态的依赖。
- **内存缓存体系演进**：SWA 窗口设备端驻留（L1/L3 分层）、KV 槽位保护、Supernode 对等读重试、HiCache 预取恢复，强化长上下文与分层缓存能力。
- **投机解码收敛**：移除 `EagleDraftWorkerBase`、统一 decoder 循环、迁移 `HiCacheDraftPlan`，为 DSpark/Eagle/NGRAM 多草稿方案提供统一基础设施。
- **rust-server 成熟化**：TLS 端口、客户端证书认证、证书热重载与指标导出，补齐生产级部署能力。
- **前沿模型适配**：围绕 DeepSeek-V4/V2-Lite、DSA 稀疏注意力、ERNIE-Image 扩散模型的修复与调优，保证旗舰模型在最新硬件上的正确性与吞吐。

## 3. 项目的影响与潜在意义

- **调度与吞吐**：最短预填充优先、prefill chunk 共享、最长 KV 优先排序等策略提升混合负载吞吐；gated-norm 统计跳过、diffusion 静态 KV-cache CUDA Graph 解码减少 host-device 往返。
- **量化门槛降低**：新增 W4A8 FP8 与 Marlin MoE 就地重排，量化权重加载峰值显存由 1.56 降至 0.39 GiB/层（约 4 倍），对显存受限部署意义重大。
- **生产可靠性**：beam-search 日志和跨 compact 分块保留、设备端 beam 历史扁平化经 IPC 打包、CUDA IPC 权重同步保留非 CUDA 归约、grammar 队列保证每 tick 至少轮询一次，修复分布式与约束解码的隐性边界问题。
- **工程治理**：rerun-test、write-sglang-test、agent skills 等文档与规则收紧，降低贡献门槛、统一测试准入，项目正从功能快速迭代转向工程化与社区治理并重。

## 4. 值得关注的技术点

- **Marlin MoE 就地重排**与 **MLU int8 KV cache、fused sparse KV offload 设备级测试**，标志量化/稀疏技术在受限硬件上的落地。
- **/dev/shm 特征缓存**：VLM 多模态预处理结果走共享内存，避免重复 IPC 开销。
- **Triton 内核陷阱规避**：避免对动态 runtime 步长/token 数使用 `tl.constexpr`，体现编译期常量与运行期动态值边界的成熟处理。
- **Ascend VMM**：利用 CANN 虚拟内存管理实现 KDA DWDP 预填充，是 NPU 后端较深度的算子级集成。
- **diffusion VAE CUDA 快速路径**（SANA、Vidu-S3/Wan）：SGLang 向视频/图像生成推理扩展的信号。
- 多条提交由 Claude/Codex/Grok 等 AI 协作完成，体现 AI 辅助开发在该仓库的规模化应用。

## 5. 对项目发展的整体影响

这批提交表明 SGLang 在保持"LLM 与多模态快速推理"核心定位的同时，沿三条主线推进：一是**硬件多元化**，以 AMD/NPU/XPU/MLU 内核与 CI 投入拓宽运行平台；二是**系统工程深化**，以分层内存缓存、调度策略和投机解码重构榨取吞吐；三是**生产就绪化**，rust-server 的 TLS 能力、可观测指标、模型加载健壮性与贡献规则同步补齐。整体而言，这些变更在不引入大范围架构调整的前提下，显著巩固了 SGLang 作为高性能、多后端、可生产部署推理引擎的地位，并为后续多模态与超长上下文场景的持续演进奠定了坚实基础。

## 详细提交记录

### [fa4acb8](https://github.com/sgl-project/sglang/commit/fa4acb859f1f79f4b2e7b807bd302ad08d1f64d5)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-26T23:52:46Z
- **提交信息**: [Refactor] model_runner: Borrow target KV pool natively in draft runners (#61950)

### [b0ddf66](https://github.com/sgl-project/sglang/commit/b0ddf6608fa344e564f93575eac0479f3645febf)

- **作者**: Bingxu Chen
- **时间**: 2026-12-26T23:33:19Z
- **提交信息**: [Test] [AMD] quark: Import the token dispatcher before the test stubs aiter modules (#61788)

Co-authored-by: Michael <13900043+michaelzhang-ai@users.noreply.github.com>

### [9522505](https://github.com/sgl-project/sglang/commit/952250508804cc1f99ac65b8d6e52b5f037f3162)

- **作者**: Chushi C.
- **时间**: 2026-12-26T23:16:25Z
- **提交信息**: [Perf] [AMD] dsa: Read a DCP local top-k row once and finish the select in LDS (#55954)

Co-authored-by: chushic <chushic@users.noreply.github.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [f40cdd9](https://github.com/sgl-project/sglang/commit/f40cdd99eb14733b0b65590749e1bb29c13fdd84)

- **作者**: amd-danli103
- **时间**: 2026-12-26T23:02:13Z
- **提交信息**: [Fix] [AMD] moe: Fix wrong output of GLM Gluon EP>1 MoE on 32K prefill (#51015)

### [eb99549](https://github.com/sgl-project/sglang/commit/eb99549ffff8ff551501d4755ca20bf324f7b87f)

- **作者**: jakki-amd
- **时间**: 2026-12-26T22:54:19Z
- **提交信息**: [Fix] MMMU: Fail when a subject fails to load; parse options without eval (#50333)

Co-authored-by: eppaneamd <rleppane@amd.com>

### [7a449f7](https://github.com/sgl-project/sglang/commit/7a449f7e6d852a0308b689a9945c0808fdf17784)

- **作者**: inkcherry
- **时间**: 2026-12-26T22:52:26Z
- **提交信息**: [Perf] [AMD] dsv4: Cut HIP prefill and verify host overhead (#48093)

Co-authored-by: Duyi-Wang <duyi.wang@amd.com>

### [c039403](https://github.com/sgl-project/sglang/commit/c0394033a3451cc1ae16fc2bf108514527a093fc)

- **作者**: Duyi-Wang
- **时间**: 2026-12-26T22:44:48Z
- **提交信息**: [Fix] [AMD] kernels: Fix ROCm 7.0 mHC compilation and FP32 GEMM (#47719)

### [77e06aa](https://github.com/sgl-project/sglang/commit/77e06aadf777de676be7cc2769d6c3c0ba623552)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-26T22:32:05Z
- **提交信息**: [Feat] scheduler: Prefill chunk sharing, and a small class and age caps for shortest-prefill-first (#54949)

Co-authored-by: Haolin <fhl555666@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [b6d3af7](https://github.com/sgl-project/sglang/commit/b6d3af7c5f3e3b32adb388ced051d791e7ee3716)

- **作者**: dengyx21
- **时间**: 2026-12-26T22:29:06Z
- **提交信息**: [Refactor] sglang-processor: Extract shared chat protocol and model-Jinja render helpers (#59018)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [2ebf803](https://github.com/sgl-project/sglang/commit/2ebf8036bc3804ea1adaca3f5a32bd83b8a5321d)

- **作者**: Yuankai Chen
- **时间**: 2026-12-26T22:28:45Z
- **提交信息**: [Fix] [AMD] tilelang: Zero masked KV loads in the BF16 sparse MLA decode kernel (#44541)

Co-authored-by: Yuankai Chen <yuankai.chen@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [761b193](https://github.com/sgl-project/sglang/commit/761b19348f6dac59070ef961d126497c2da3ef66)

- **作者**: Zhaoyi Li
- **时间**: 2026-12-26T22:22:43Z
- **提交信息**: [Fix] [AMD] mooncake: Cap free GPU memory to guard against KFD PeerDirect accounting corruption (#34641)

Co-authored-by: HaiShaw <hixiao@gmail.com>

### [75665ba](https://github.com/sgl-project/sglang/commit/75665bacb0fb32edba2e6a48ffc103b55a0b5402)

- **作者**: metamergebot
- **时间**: 2026-12-26T21:16:03Z
- **提交信息**: [Feat] mem_cache: Keep mid-prompt chunk checkpoints' SWA windows device-only under L1-only interior points (#60828)

Co-authored-by: cctry <cctry@users.noreply.github.com>

### [c6abc06](https://github.com/sgl-project/sglang/commit/c6abc067b8fd24b7cc98830796e0c45d539c2139)

- **作者**: metamergebot
- **时间**: 2026-12-26T21:15:30Z
- **提交信息**: [Feat] mem_cache: Keep SWA interior resume points device-only (L1) during L3 backups (#60653)

Co-authored-by: cctry <cctry@users.noreply.github.com>

### [7f8bebf](https://github.com/sgl-project/sglang/commit/7f8bebf0ea9da10adfd508ef1934f1d855c271a3)

- **作者**: metamergebot
- **时间**: 2026-12-26T21:14:56Z
- **提交信息**: [Feat] mem_cache: Keep SWA interior resume points across chunks and optimistic prefill (#60652)

Co-authored-by: cctry <cctry@users.noreply.github.com>
Co-authored-by: Hanming Lu <69857889+hanming-lu@users.noreply.github.com>

### [f8c38fe](https://github.com/sgl-project/sglang/commit/f8c38fe550a31c15e00e35242bfedafbce18edc1)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-26T20:41:52Z
- **提交信息**: [Refactor] spec: Remove `EagleDraftWorkerBase` and unify draft runner metrics (#61825)

### [f8a0332](https://github.com/sgl-project/sglang/commit/f8a0332b81c4d92ecf07fe5b6fbfe40a1fff12ae)

- **作者**: metamergebot
- **时间**: 2026-12-26T18:11:04Z
- **提交信息**: [Feat] rust-server: Apply /configure_logging at runtime and write replayable request dumps that keep their media (#61698)

Co-authored-by: merrymercy <merrymercy@users.noreply.github.com>

### [814d04f](https://github.com/sgl-project/sglang/commit/814d04f2be9a7ab45f93ef62596cda8022ff748b)

- **作者**: YAMY
- **时间**: 2026-12-26T17:41:12Z
- **提交信息**: [Perf] scheduler: Order the merged decode batch longest KV first on SM103 trtllm_mha (#37208)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a06289d](https://github.com/sgl-project/sglang/commit/a06289d766289a73499e1fb1a20f574d7c23fc1b)

- **作者**: YAMY
- **时间**: 2026-12-26T17:18:24Z
- **提交信息**: [Feat] attention: Support DCP decode in TRTLLM MHA (#32795)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [29e2d6e](https://github.com/sgl-project/sglang/commit/29e2d6e5890cea8c204652514aa95d871b261d7f)

- **作者**: YAMY
- **时间**: 2026-12-26T17:18:10Z
- **提交信息**: [Fix] spec: DSpark simulated acceptance corrects the stop token for the forced draft tokens (#51752)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0f4cc0e](https://github.com/sgl-project/sglang/commit/0f4cc0e74e5465f4e8b4def071c5fbd2e00fcd12)

- **作者**: YAMY
- **时间**: 2026-12-26T17:17:56Z
- **提交信息**: [Fix] disaggregation: Slice appended hybrid draft KV across heterogeneous TP (#41992)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [46040a3](https://github.com/sgl-project/sglang/commit/46040a311cb2975fd32dbc29e646e957911b3cbb)

- **作者**: Andrew Belunov
- **时间**: 2026-12-26T16:25:37Z
- **提交信息**: [Test] processor: Cover DeepSeek-V4-Flash-0731 forced and strict tool calls in its OpenAI parity fixture (#58072)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5e7e60e](https://github.com/sgl-project/sglang/commit/5e7e60ed1ad2eb6bd01f959ffd6b85239544dac3)

- **作者**: Cheng Wan
- **时间**: 2026-12-26T15:43:58Z
- **提交信息**: [Refactor] layers: Unify native and training-free decoder loop execution (#61879)

### [18d1810](https://github.com/sgl-project/sglang/commit/18d1810b87b183902d357d70e200fa4756aca8c8)

- **作者**: Shunkangz
- **时间**: 2026-12-26T14:33:23Z
- **提交信息**: [Fix] mem_cache: Protect pinned KV slots across partial evictions (#61539)

Co-authored-by: zhengd-nv <200704041+zhengd-nv@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [2204775](https://github.com/sgl-project/sglang/commit/2204775cbaa9e60b37b3967085b54dd9a9ef4901)

- **作者**: Mick
- **时间**: 2026-12-26T14:29:57Z
- **提交信息**: [Fix] server_args: Avoid literal percent sign crash in mm_preprocess_cache_size_mb help (#61850)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [11d3270](https://github.com/sgl-project/sglang/commit/11d32700a86cf36bbd2726e8351a787731430002)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-26T14:13:37Z
- **提交信息**: [Feat] quantization: Add compressed-tensors W4A8 FP8 and mixed-precision MoE schemes (#61214)

### [ef6a219](https://github.com/sgl-project/sglang/commit/ef6a219974b686f464cc6bc7dbbada1064bdb487)

- **作者**: Catherinecttt
- **时间**: 2026-12-26T14:09:28Z
- **提交信息**: [Fix] [NPU] qwen4: Use fused FP4 fake quantization for compressed KV (#60812)

### [02dc91b](https://github.com/sgl-project/sglang/commit/02dc91bd6976e178a299283159dce9eea724d549)

- **作者**: Michael
- **时间**: 2026-12-26T14:05:08Z
- **提交信息**: [CI] [AMD] agentx: Add Qwen3.8-Flash-Next to the nightly, retire Qwen3.5 (#61239)

Co-authored-by: Bingxu Chen <bingxche@amd.com>

### [b49e3ea](https://github.com/sgl-project/sglang/commit/b49e3ea8726e57b6f43c70af1c134a4324ca8312)

- **作者**: Zach Zhu
- **时间**: 2026-12-26T13:52:56Z
- **提交信息**: [Perf] bailing: Run trtllm_mla MLA layers as eager breaks in breakable prefill graphs (#59116)

Signed-off-by: Zach Zhu <zzqshu@126.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [8b1eb0a](https://github.com/sgl-project/sglang/commit/8b1eb0a0cc04a87bf41ac3e92accb72cf7ef3f10)

- **作者**: Shunkangz
- **时间**: 2026-12-26T13:43:41Z
- **提交信息**: [Fix] weight_cache: Prepare the model config the same way on the daem… (#56508)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [65b8874](https://github.com/sgl-project/sglang/commit/65b8874bf6734a47d4ed65ec07584057f59d59cd)

- **作者**: metamergebot
- **时间**: 2026-12-26T13:11:12Z
- **提交信息**: [Feat] rust-server: Export the TLS certificate's expiry and reload outcomes as metrics (#60895)

Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [87eb172](https://github.com/sgl-project/sglang/commit/87eb17274aceb99784fdffacff15c1b3284a55e5)

- **作者**: metamergebot
- **时间**: 2026-12-26T13:09:50Z
- **提交信息**: [Fix] rust-server: Reload the TLS certificate by content on a background task (#60863)

Co-authored-by: shodoco <shodoco@users.noreply.github.com>
Co-authored-by: mxz297 <mxz297@users.noreply.github.com>

### [a143c7e](https://github.com/sgl-project/sglang/commit/a143c7e669ef7af21f267c5a9b646082936bf0a0)

- **作者**: metamergebot
- **时间**: 2026-12-26T12:17:26Z
- **提交信息**: [Feat] rust-server: Serve TLS on --ssl-port with client-certificate auth and a probe-only plaintext mode (#60832)

Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [607ec25](https://github.com/sgl-project/sglang/commit/607ec2575359ded10e44387b74d92d24b9368f5f)

- **作者**: metamergebot
- **时间**: 2026-12-26T11:23:55Z
- **提交信息**: [Fix] disaggregation: Resume prefill batch creation when a polled HiCache prefetch finishes (#61694)

Co-authored-by: libertyeagle <libertyeagle@users.noreply.github.com>

### [0276795](https://github.com/sgl-project/sglang/commit/02767951e25037f6a8118c9884389c4c6308af9c)

- **作者**: Tanmoy Sarkar
- **时间**: 2026-12-26T10:46:11Z
- **提交信息**: [Fix] w4afp8: Read ignored_layers in from_config (#39250)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [8de978a](https://github.com/sgl-project/sglang/commit/8de978aae4c4e323fb97fca1ab6bb164957cf08d)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-26T10:41:50Z
- **提交信息**: [Perf] diffusion/vae: Add quality-gated CUDA fast paths for AutoencoderDC (SANA/SANA1.5) (#61669)

### [98b284a](https://github.com/sgl-project/sglang/commit/98b284ac79075e19f5a31b6f224e71c6de7b7cf2)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-26T10:41:37Z
- **提交信息**: [Perf] diffusion: Accelerate Vidu-S3 VAE encode/decode with Wan VAE fast paths and batched graphed tiles (#61612)

### [63e5355](https://github.com/sgl-project/sglang/commit/63e5355382eaf92b4f9361ae25ed38ca60e9f99a)

- **作者**: Mick
- **时间**: 2026-12-26T10:41:17Z
- **提交信息**: [Perf] VLM: Add paired read-only /dev/shm feature cache for colocated IPC (#61144)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [c7cb00f](https://github.com/sgl-project/sglang/commit/c7cb00f0f8c7ac79bc0455caef803d4bb15dd286)

- **作者**: dengyx21
- **时间**: 2026-12-26T09:55:12Z
- **提交信息**: [Fix] parser: Preserve trailing text and strip partial markers in KimiK3Detector.finish() (#59017)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [a5a5e3a](https://github.com/sgl-project/sglang/commit/a5a5e3a71d9805be8b2037fcaf12f564832e3487)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-26T09:23:01Z
- **提交信息**: [Perf] [AMD] dsa: Fuse the MLA KV store into the gfx950 FP4 indexer front (#57953)

Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [c822580](https://github.com/sgl-project/sglang/commit/c822580584ce05ae31a89c54155ba5248209f5bb)

- **作者**: Yuhao Yang
- **时间**: 2026-12-26T09:21:36Z
- **提交信息**: [Fix] quant: Guard cutedsl_bf16_gemm on contiguous inputs and make PerceptionEncoder output contiguous (#59577)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [273de63](https://github.com/sgl-project/sglang/commit/273de639b6d4d7cc6bf54d2ca7b7d58557358e4f)

- **作者**: LDD19
- **时间**: 2026-12-26T09:21:18Z
- **提交信息**: [Fix] server_args: Fix launch_server --help crash from a literal percent sign (#59550)

Signed-off-by: LDD19 <contact@liquidateme.me>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [fc37c1a](https://github.com/sgl-project/sglang/commit/fc37c1ac19d93d54da8f9f3f9e53cc209749777d)

- **作者**: AndyLi429
- **时间**: 2026-12-26T09:13:43Z
- **提交信息**: [Fix] engram: Handle unset global_dp_buffer_len under MAX_LEN DP padding (#61368)

Co-authored-by: AndyLi429 <AndyLi429@noreply.gitcode.com>

### [e11a5d4](https://github.com/sgl-project/sglang/commit/e11a5d400ee8dd55d30b4d292d2c68fb1efb0f60)

- **作者**: Alan Kao
- **时间**: 2026-12-26T09:09:24Z
- **提交信息**: [Perf] [AMD] attention: Opt-in static FP8 Q for AITER unified prefill (#53787)

Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [f400b34](https://github.com/sgl-project/sglang/commit/f400b3402600e7ffd37642a45f4b55fde6136f13)

- **作者**: pllimax
- **时间**: 2026-12-26T09:05:35Z
- **提交信息**: [Fix] [NPU] tests: Keep evalscope's default dataset_dir to reuse the prebuilt read-only cache (#61787)

### [341c186](https://github.com/sgl-project/sglang/commit/341c1864472b393efd8f44f3a41711ca3fd63d45)

- **作者**: 渺如星辰
- **时间**: 2026-12-26T08:47:52Z
- **提交信息**: [Fix] jit: Build four JIT kernels with CUDA 13.5 and 12.x nvcc (#49887)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: DarkSharpness <76582120+DarkSharpness@users.noreply.github.com>
Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [89cc193](https://github.com/sgl-project/sglang/commit/89cc193fdd537e2b2ddbe41880a72fdb01091b59)

- **作者**: Opher Lieber
- **时间**: 2026-12-26T08:34:38Z
- **提交信息**: [Fix] qwen4: Support LoRA adapters on Qwen4ExpForConditionalGeneration (#59505)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [da6c1e8](https://github.com/sgl-project/sglang/commit/da6c1e8124f7453a7b58aa8d13e0e463d461a36a)

- **作者**: 王鹤男
- **时间**: 2026-12-26T08:31:17Z
- **提交信息**: [Feat] deepep_v2: validate Qwen4-Exp (Qwen3.8-Flash-Next) for --moe-a2a-backend deepep_v2 (#40426)

Co-authored-by: Claude Opus 5 <noreply@anthropic.com>
Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [171b778](https://github.com/sgl-project/sglang/commit/171b7782d769e71bde5ca1c932ffdb7af48e48f0)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-26T08:30:13Z
- **提交信息**: [Refactor] spec: Move HiCacheDraftPlan to mem_cache and slim BaseSpecWorker (#61465)

### [52e80c5](https://github.com/sgl-project/sglang/commit/52e80c5b30ef5501101eef1fb0b5fe15e702e6fe)

- **作者**: Shunkangz
- **时间**: 2026-12-26T08:29:39Z
- **提交信息**: [Feat] mem_cache: Retry failed Supernode peer reads from storage (#61540)

Co-authored-by: zhengd-nv <200704041+zhengd-nv@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [b89bd48](https://github.com/sgl-project/sglang/commit/b89bd48654c10ada73086535f18834ae94b247a9)

- **作者**: kangwangamd
- **时间**: 2026-12-26T08:28:11Z
- **提交信息**: [Chore] [AMD] aiter: Bump the gfx942/gfx950 pin to a889e0668 (#61177)

### [bd8608e](https://github.com/sgl-project/sglang/commit/bd8608e0a83d95f3a116149b7e9cc778e49acb93)

- **作者**: Muqi Li
- **时间**: 2026-12-26T08:18:07Z
- **提交信息**: [Fix] model-loader: Probe DeepSeek-V4 routed-expert dtype via RunAI remote header (#54991)

Signed-off-by: Muqi Li <muqi1029@gmail.com>
Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [ca049d4](https://github.com/sgl-project/sglang/commit/ca049d4f12e1cfce034a3d2b55ca903834f5d181)

- **作者**: SloptimistPrime
- **时间**: 2026-12-26T08:15:52Z
- **提交信息**: [Fix] model-loader: Release fastsafetensors file buffers after each shard (#40065)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [5bdda37](https://github.com/sgl-project/sglang/commit/5bdda3762d1c850546dc3e486aa3462685d59961)

- **作者**: Siju Samuel
- **时间**: 2026-12-26T08:11:43Z
- **提交信息**: [Feat] [Intel] paged-experts: Serve paged experts on Intel XPU (#55740)

### [17598a3](https://github.com/sgl-project/sglang/commit/17598a3416bf1ba99e4c58a16089b8e86b53751d)

- **作者**: metamergebot
- **时间**: 2026-12-26T08:02:55Z
- **提交信息**: [Feat] scheduler: Count prefill attention pairs and attention-DP gang decode moments in the load snapshot (#61327)

Co-authored-by: shodoco <shodoco@users.noreply.github.com>
Co-authored-by: mxz297 <mxz297@users.noreply.github.com>

### [9881caf](https://github.com/sgl-project/sglang/commit/9881caf6e9e354a2ca7165f0a97604a90e0ac99e)

- **作者**: PikachuHy
- **时间**: 2026-12-26T08:01:52Z
- **提交信息**: [Fix] qwen4-exp: Pass token counts to Qwen4Exp LayerNorm SP checks (#50926)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [163e959](https://github.com/sgl-project/sglang/commit/163e959f8807ad04955c51ec79a1b46af8e26fc2)

- **作者**: Yihao Wang
- **时间**: 2026-12-26T07:53:17Z
- **提交信息**: [Fix] gc: Avoid ReferenceError on dead weakref.proxy in refreeze_gc (#57423)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [154b63f](https://github.com/sgl-project/sglang/commit/154b63fe8a693904608da2d860ea70fff443101f)

- **作者**: Praneth Paruchuri
- **时间**: 2026-12-26T07:45:18Z
- **提交信息**: fix(nvtx): skip NVTX hooks during torch.compile tracing to fix piecewise CUDA graph warmup (#23872) (#24122)

### [587e6c5](https://github.com/sgl-project/sglang/commit/587e6c5c6837958c6fd17267ebc945d0ed936198)

- **作者**: McZyWu
- **时间**: 2026-12-26T07:36:58Z
- **提交信息**: [Test] [NPU] speculative: Stabilize the NGRAM MLA greedy comparison (#61479)

### [763b6dc](https://github.com/sgl-project/sglang/commit/763b6dc748865fa3c4a84a26bcf8f6d164d62a07)

- **作者**: SSH
- **时间**: 2026-12-26T07:36:53Z
- **提交信息**: [Perf] quantization: Repack NVFP4/MXFP4 Marlin MoE experts in place (peak load memory 1.56 -> 0.39 GiB per layer) (#43419)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [acdd459](https://github.com/sgl-project/sglang/commit/acdd459769ff56efdf663836657d6b1c4ed5b80d)

- **作者**: Nicolás
- **时间**: 2026-12-26T06:55:55Z
- **提交信息**: [Fix] compressed-tensors: Skip catch-all weight-mapper prefix for bare names and regexes (#58984)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [e96350a](https://github.com/sgl-project/sglang/commit/e96350a26ef1e63c4c5a809c79c8b62d12f3533c)

- **作者**: ybyang
- **时间**: 2026-12-26T06:48:43Z
- **提交信息**: [Fix] deepseek-v4: Size the RoPE tables like the req_to_token row (#55349)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [da5fd3a](https://github.com/sgl-project/sglang/commit/da5fd3a4f881c8e3f7f787036171f155e07ae5b9)

- **作者**: Franklin
- **时间**: 2026-12-26T06:46:00Z
- **提交信息**: [Fix] beam-search: Preserve log-sums across compact SID chunks (#57354)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [39f9b2b](https://github.com/sgl-project/sglang/commit/39f9b2b268e767c33ff5f88dc6c23fff0f1c452c)

- **作者**: Chenye Charlie Zhu
- **时间**: 2026-12-26T06:38:24Z
- **提交信息**: [Fix] weight-sync: Preserve non-CUDA tensor reductions in CUDA IPC patch (#59624)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [6cc37d3](https://github.com/sgl-project/sglang/commit/6cc37d3088e270287cea5b26c1f345f571514e66)

- **作者**: amote-i
- **时间**: 2026-12-26T06:31:38Z
- **提交信息**: [Doc] [NPU] docs: update Ascend NPU docs (#61274)

### [3dff048](https://github.com/sgl-project/sglang/commit/3dff0484696c588eb2c1abec1dcacd59e4f81c90)

- **作者**: McZyWu
- **时间**: 2026-12-26T06:20:22Z
- **提交信息**: [Doc] [NPU] docs: Show how to profile and tune Ascend operators (#61201)

### [8690b26](https://github.com/sgl-project/sglang/commit/8690b269f23fa9c1b4689d534b17920ce8894053)

- **作者**: Cao E
- **时间**: 2026-12-26T04:32:08Z
- **提交信息**: [Feat] [XPU] graph: Enable full decode graph by default and harden compatibility (#56936)

### [d946116](https://github.com/sgl-project/sglang/commit/d946116600cc6d727c2f3f5729eba48e7c7cc2da)

- **作者**: kpjeeja
- **时间**: 2026-12-26T04:16:14Z
- **提交信息**: [Feat] [Intel] disaggregation: Support PD incremental KV transfer on XPU (#50829)

Co-authored-by: mingfeima <mingfei.ma@intel.com>

### [36884cc](https://github.com/sgl-project/sglang/commit/36884cc0771b664215456af3f134fa96563f078e)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-26T04:15:40Z
- **提交信息**: [Doc] agents: Slim and reorganize repo-native agent context, rules, and skills (#61722)

### [f0c5bd8](https://github.com/sgl-project/sglang/commit/f0c5bd848a4d478e26a03e722cd53e1e25e71918)

- **作者**: gjsheu
- **时间**: 2026-12-26T03:51:15Z
- **提交信息**: [Feat] [NPU] kimi-k3: support KDA DWDP prefill with CANN VMM (#55067)

### [0e2c1d0](https://github.com/sgl-project/sglang/commit/0e2c1d078baa06188c7609ffd5347d61cd7d6eb7)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-26T03:43:19Z
- **提交信息**: [Perf] diffusion: Accelerate ERNIE-Image Ministral-3 PE with SM90 FA3 and static KV-cache CUDA Graph decode (#61628)

### [5c7b970](https://github.com/sgl-project/sglang/commit/5c7b970d928116796985ff1ef37cc28f38b93e22)

- **作者**: chenxb002
- **时间**: 2026-12-26T02:43:21Z
- **提交信息**: [Feat] [MLU] attention: Add int8 kv cache support (#60550)

### [5c48fbc](https://github.com/sgl-project/sglang/commit/5c48fbc6932321934c546aa0f292c31ce10346d0)

- **作者**: Johnson
- **时间**: 2026-12-26T02:39:49Z
- **提交信息**: [Perf] [NVIDIA] moe: Add H100 Triton MoE config for DeepSeek-V2-Lite (E=64, N=1408) (#60028)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>

### [a05d19b](https://github.com/sgl-project/sglang/commit/a05d19bbd0a1478c1c3816721fd775b7c1a7213d)

- **作者**: Johnson
- **时间**: 2026-12-26T02:39:44Z
- **提交信息**: [Fix] [NVIDIA] dsa: Use 32-row KV tiles for BF16 TileLang sparse attention on SM10x above 32 heads (#59477)

Signed-off-by: Johnsonms <email>
Co-authored-by: Johnsonms <email>

### [d91b726](https://github.com/sgl-project/sglang/commit/d91b72631b4536d44828dcf46d240b61026a9a2d)

- **作者**: Benjamin Truong
- **时间**: 2026-12-26T02:39:39Z
- **提交信息**: [Perf] fla: Skip unused gated-norm statistics in the Triton kernel (#60278)

### [92aa3b9](https://github.com/sgl-project/sglang/commit/92aa3b9af400ea7c9bb1cdc3668f16085b1f97fb)

- **作者**: potato9898
- **时间**: 2026-12-26T02:39:34Z
- **提交信息**: [Fix] dsa: Avoid tl.constexpr for dynamic runtime strides and token counts in Triton kernels (#59676)

### [db735a3](https://github.com/sgl-project/sglang/commit/db735a34e7cb337d2feddf2d69ef8944f633cd26)

- **作者**: AndyLi429
- **时间**: 2026-12-26T02:13:50Z
- **提交信息**: [Perf] [NPU] attention: Keep DeepSeek V4.1 replay sequence lengths on device (#60182)

Co-authored-by: AndyLi429 <AndyLi429@noreply.gitcode.com>

### [53336f0](https://github.com/sgl-project/sglang/commit/53336f0fbcf1ec1613040d36700bc14f4a8e64db)

- **作者**: SeaAsters
- **时间**: 2026-12-26T02:09:11Z
- **提交信息**: [Feat] sampling: Support bounded top-p-only masks and align prefill rows (#53405)

Signed-off-by: SeaAsters <keine214@qq.com>
Co-authored-by: Jiajun Li <guapisolo@gmail.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [b715226](https://github.com/sgl-project/sglang/commit/b715226f73a8ea3a15e7430a89b624638fc62317)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-26T01:55:38Z
- **提交信息**: [Doc] skills: Tighten rerun-test, write-sglang-test, and unit-test-admission rules (#61699)

### [9d8a164](https://github.com/sgl-project/sglang/commit/9d8a164d88e85f2a8052e956be6fa121bbd9713f)

- **作者**: Mayank Agarwal
- **时间**: 2026-12-26T01:40:30Z
- **提交信息**: [Perf] beam_search: Pack device-history beam output as flat bytes over IPC (#58013)

Co-authored-by: mayaagar_LinkedIn <mayaagarwal@linkedin.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [e674af6](https://github.com/sgl-project/sglang/commit/e674af6c308121593a67ae9da0c28a8ccb29a37f)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-26T01:39:57Z
- **提交信息**: [Fix] constrained: Always poll grammar queue at least once per tick (#61508)

### [e968fad](https://github.com/sgl-project/sglang/commit/e968fada53009ab47e08345298be37e35e10c46c)

- **作者**: pllimax
- **时间**: 2026-12-26T01:23:11Z
- **提交信息**: [Fix] [NPU] tests: Derive the test server port without assuming numeric device IDs (#59360)

### [15875e0](https://github.com/sgl-project/sglang/commit/15875e035f63387ba17d02f4787c601e7b837506)

- **作者**: vstone-w
- **时间**: 2026-12-26T01:17:17Z
- **提交信息**: [Fix] [Ascend] dspark: dspark accept folded into graph on npu (#53224)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [890d7f3](https://github.com/sgl-project/sglang/commit/890d7f36c073dc9979f865571c9ecefb3cc291bf)

- **作者**: shun8686
- **时间**: 2026-12-26T01:15:49Z
- **提交信息**: [Test] [NPU] sparse-kv: Add device-level tests for fused sparse KV offload (#61175)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-27
**监控日期**: 2026-12-26
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1326
- **最后更新**: 2026-12-26T12:56:04Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-27
**监控日期**: 2026-12-26
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99664
- **最后更新**: 2026-12-27T00:45:17Z

## 提交统计

- **昨日提交总数**: 20
- **提交者数量**: 16
- **主要提交者**: yiminghub2024, Misha Goin, zhaomingyu13

## AI分析总结

## vLLM 昨日提交分析（第1/1批，共20条）

### 1. 主要更新类型
- **Bug修复**：约10条，占比最高，集中在RL/权重重载、ROCm、Mamba、多模态缓存等领域。
- **性能优化**：约5条，涉及注意力核、去token化文本追加、Rust前端图像处理等。
- **功能新增**：约4条，包括KV事件状态快照、中间隐藏状态导出、LoRA版本化前缀缓存等。
- **文档/配方**：约2条（Mooncake P/D兼容矩阵、GLM-5.3-Flash量化配方）。

### 2. 关键变更点与项目方向的关系
- **RL与权重热重载健壮性**：多条提交修复RL场景下权重重载（weight reload）时的常量、张量、分片记录问题，表明vLLM正深化对强化学习训练循环中"原地重载"场景的支持，契合其"低成本LLM服务"目标——训练与推理一体化是降低整体成本的关键路径。
- **ROCm/AMD生态持续投入**：约4条涉及ROCm的MoE路由、FP8、Ergo内核优化，说明项目在扩大硬件覆盖面，服务更多GPU厂商用户。
- **可观测性与可扩展性**：KV事件状态快照、中间隐藏状态导出为上层框架提供钩子，支撑LLM应用的监控与流水线集成。
- **前缀缓存正确性**：LoRA版本纳入缓存键，防止不同LoRA适配器之间缓存污染，对多租户服务至关重要。

### 3. 对项目的影响与潜在意义
- 修复类提交提升了生产环境稳定性，尤其在RL微调、多模态、跨硬件场景下的可靠性。
- 性能优化直接改善吞吐与延迟，强化vLLM作为"快"的LLM服务引擎的核心竞争力。
- 功能扩展增强了生态集成能力（RL框架、监控、解码中间产物），有利于扩大开发者社区。

### 4. 值得关注的技术点
- **FA2混合prefill/decode批拆分**：将混合批拆为两次调用，是注意力调度层面的典型优化。
- **CuTe-DSL ReLU2 MoE常量保持**：涉及编译图与权重重载的交互，属于较深的底层正确性问题。
- **CuMem wake_up主机备份重试**：针对GPU内存管理失败路径的容错设计。
- **多模态编码器输出克隆**：共享存储被缓存后被修改的隐式别名bug，典型的所有权陷阱。
- 提交中大量出现AI代理（Claude、Codex、vllm-agent）作为合作者，反映项目已规模化采用AI辅助开发流程。

### 5. 对项目发展的意义
结合README中"Easy, fast, and cheap LLM serving for everyone"的定位，这批提交呈现"稳中求进"的节奏：以大量bug修复夯实多硬件、多场景（RL、多模态、投机解码）的生产可用性，同时通过性能优化守住速度优势、通过导出接口与文档增强易用性。硬件多元化（ROCm、Hygon、华为等签名方可见）与RL训练闭环支持的持续投入，将推动vLLM从单一推理引擎演进为覆盖训练-推理全链路的统一服务平台，这与其降低整体使用成本的长期愿景高度一致。

## 详细提交记录

### [99bbe6c](https://github.com/vllm-project/vllm/commit/99bbe6c20fd51def4c9b34f288e5a0961b5368cc)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-26T23:32:24Z
- **提交信息**: [Perf][Core] Append each step's detokenized text once (#69638)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>

### [dec5d47](https://github.com/vllm-project/vllm/commit/dec5d4727d327bc84daf1327de4417b1e27ddc59)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-26T22:38:20Z
- **提交信息**: [Feature][KVEvents] Add state snapshots support (#57789)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: Robert Shaw <114415538+robertgshaw2-redhat@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [60d7908](https://github.com/vllm-project/vllm/commit/60d790863c710ca0b44a0630a876e14a30db8caf)

- **作者**: simon-veitner-redhat
- **时间**: 2026-12-26T20:21:59Z
- **提交信息**: [Bugfix][Mamba] Zero ReplaySSM trackers on detached prefill checkpoints (#72843)

Signed-off-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>

### [6b99048](https://github.com/vllm-project/vllm/commit/6b9904885c0cde4547f3b005db0d92d92fb9ef41)

- **作者**: Misha Goin
- **时间**: 2026-12-26T17:15:57Z
- **提交信息**: [Bugfix][RL] Keep CuTe-DSL clamped ReLU2 MoE constants in place across weight reloads (#77285)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d5b6899](https://github.com/vllm-project/vllm/commit/d5b689926ede9ee06dcc98456497366bae0a7242)

- **作者**: Kevin Wang
- **时间**: 2026-12-26T17:15:42Z
- **提交信息**: [Bugfix][ROCm][MoE] Keep expert 0's output when a token also selects a zero expert (#76867)

### [a2bf3a1](https://github.com/vllm-project/vllm/commit/a2bf3a188a584643c9e5ef558afa33badbae3959)

- **作者**: gwokhou
- **时间**: 2026-12-26T16:20:11Z
- **提交信息**: [Bugfix][ROCm] Keep HIPBMM FP8 eligible with --linear-backend aiter (#72178)

Signed-off-by: Guohao Zhang <akidezhang@outlook.com>
Signed-off-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [d5f8dfa](https://github.com/vllm-project/vllm/commit/d5f8dfa76b43fabf828eb378aba7abd44c483115)

- **作者**: vx120
- **时间**: 2026-12-26T15:55:48Z
- **提交信息**: [Feature] Export intermediate hidden states through auxiliary objects (#77771)

Signed-off-by: vx120 <893600387@qq.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [8a24dab](https://github.com/vllm-project/vllm/commit/8a24dabe22883c1640cc81b5e1f8a55b7b558cbf)

- **作者**: Runguo Li
- **时间**: 2026-12-26T15:42:13Z
- **提交信息**: [Perf][Attention] FA2: split mixed prefill/decode batches into two calls (#58013)

Signed-off-by: RunguoLi <li19107254665@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [e110b3b](https://github.com/vllm-project/vllm/commit/e110b3b0156d0a50f1e49b9e40722e900a775f62)

- **作者**: wangx700
- **时间**: 2026-12-26T15:31:27Z
- **提交信息**: [Bugfix][RL] Respect host pinning support in auxiliary output copies (#77535)

Signed-off-by: wangx700 <wangxin700@huawei.com>

### [77359d1](https://github.com/vllm-project/vllm/commit/77359d180e3602a6ac00c4a08cb5decdb5cfca89)

- **作者**: aoshen02
- **时间**: 2026-12-26T14:56:13Z
- **提交信息**: [Bugfix][RL][DSv4] Only record loaded_params when EP rank writes expert shard (#78001)

Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>

### [cabf100](https://github.com/vllm-project/vllm/commit/cabf1007a8ca79994d5b9e252d255e5324414705)

- **作者**: aoshen02
- **时间**: 2026-12-26T14:34:22Z
- **提交信息**: [Bugfix][RL][ROCm] Refill amd_kernels handles and derived tensors in place on direct reload (#77968)

Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>

### [31f9bd0](https://github.com/vllm-project/vllm/commit/31f9bd03b1e86ecfeaf42666074b59aa8f779931)

- **作者**: Matt
- **时间**: 2026-12-26T13:04:30Z
- **提交信息**: [ROCm][Ergo] moe_router without the expert sort; router and boundary routes up to the amd_kernels entry's rows (#75261)

Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9fb640b](https://github.com/vllm-project/vllm/commit/9fb640bc298a2de929050e03f66fcab1603ddc5b)

- **作者**: Matt
- **时间**: 2026-12-26T12:37:51Z
- **提交信息**: [ROCm][Ergo] Pass the strided q to amd_kernels verify_fp8kv; warm up the 32-64-request combine (#75274)

Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [8215411](https://github.com/vllm-project/vllm/commit/8215411643d993d06e1fbcc9b0806f58b68cdfef)

- **作者**: Jee Jee Li
- **时间**: 2026-12-26T10:03:21Z
- **提交信息**: [Core][LoRA] Add lora_version to prefix-cache keys (#77789)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9d49a78](https://github.com/vllm-project/vllm/commit/9d49a78b231fb8d2a278f59806f1d506927d3a46)

- **作者**: zhaomingyu13
- **时间**: 2026-12-26T08:33:12Z
- **提交信息**: [Spec Decode] Allow platform-provided draft_lm_head_quantization formats (#67908)

Signed-off-by: zhaomingyu13 <zhaomingyu13@h-partners.com>

### [6786b9c](https://github.com/vllm-project/vllm/commit/6786b9c974ff095886eeeef97f28dfa667cea14a)

- **作者**: Ylean
- **时间**: 2026-12-26T08:32:38Z
- **提交信息**: [Bugfix][Multimodal] Clone shared-storage encoder outputs before caching (#77549)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3e9433c](https://github.com/vllm-project/vllm/commit/3e9433c5c4168e9d7b0772d3d1e7ff9cff3e8a0a)

- **作者**: Yizhou
- **时间**: 2026-12-26T07:31:14Z
- **提交信息**: [Docs][KV Connector] Add a Mooncake P/D compatibility matrix (#76812)

Signed-off-by: Yizhou Liu <liu_yizhou@outlook.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9eb61b7](https://github.com/vllm-project/vllm/commit/9eb61b757553a0823ccc1ddb46b26a1ab7812898)

- **作者**: yiminghub2024
- **时间**: 2026-12-26T07:23:23Z
- **提交信息**: [Recipes] GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (#77814)

### [20a55df](https://github.com/vllm-project/vllm/commit/20a55dfe0f4bf30a7a519990d9515922264f5772)

- **作者**: Ylean
- **时间**: 2026-12-26T05:22:50Z
- **提交信息**: [Rust Frontend] Avoid cloning decoded images before Rust preprocessing (#77964)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [89353a3](https://github.com/vllm-project/vllm/commit/89353a379f439ce2ea8daa0c12ed00c741290b37)

- **作者**: feifei
- **时间**: 2026-12-26T03:14:41Z
- **提交信息**: [Bugfix][CuMem] Retry the host backup copy in wake_up (#64465)

Signed-off-by: Yunong He <ali_yuno@linux.alibaba.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-27
**监控日期**: 2026-12-26
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8611
- **最后更新**: 2026-12-27T00:56:49Z

## 提交统计

- **昨日提交总数**: 20
- **提交者数量**: 16
- **主要提交者**: Jintao Xu, HAAZZZEEEE, Dong1017

## AI分析总结

# vllm-project/vllm-omni 昨日提交分析（第 1/1 批，共 20 条）

## 1. 主要更新类型

- **Bug 修复占主导**（8 条，40%）：涵盖连接器异步输出、ABot-World 相机采样、双工模式投机语音、MiniMax-H3 组件 offload、扩散区域编译复用与 SANA/OmniGen2 数值校验等。
- **功能新增**（7 条）：包括 MAGI-2 的 Ascend BF16 RMSNorm 与 Ulysses overlap、MiniMax-H3 Flex 采样器与链式重生成、Qwen3-Omni 增量历史压缩策略、vLLM v0.36.0 对齐、Full-Duplex-Bench 回放支持。
- **硬件适配与性能验证**（4 条）：Ascend A5/A3 上的 Qwen3-Omni 菜谱与 MiniMax-H3 原生 INT4/INT8、NVIDIA A800 与 RTX 5090 的 Vidu S3 Mini 实时流验证。
- **CI/文档**：30 天性能基线刷新及两份硬件验证报告。

## 2. 关键变更点与项目方向的关系

README 明确项目目标是"Easy, fast, and cheap omni-modality model serving"。昨日提交高度契合三大主线：**多模态模型覆盖面**（MiniMax-H3、Qwen3-Omni、Vidu、SANA、OmniGen2 多点开花）、**全双工实时交互**（投机语音对齐、Full-Duplex-Bench、异步输出修复）、**多硬件加速**（Ascend 与 NVIDIA 双线并进）。同时通过上游 vLLM v0.36.0 对齐确保核心引擎不掉队。

## 3. 对项目的影响与潜在意义

- **稳定性提升**：扩散图热重放与替换的语义区分、空闲缓存释放、区域编译复用恢复等修复，直接降低长时运行的内存泄漏与重复编译风险。
- **推理质量可控**：Qwen3-Omni 默认改为 token 级压缩、OmniGen2 图像引导默认值保留、SANA-WM 零值校验，保障输出一致性。
- **生产可用性**：MiniMax-H3 在 Ascend A3 的原生量化执行与三阶段组件 offload 修复，为其在资源受限环境的落地铺路。
- **生态互信**：CI 性能基线 30 天滚动刷新，使性能回归检测自动化、可度量。

## 4. 值得关注的技术点

- **MAGI-2 Ulysses overlap + BF16 RMSNorm**：序列并行通信与计算重叠是长上下文 Omni 服务的关键优化路径。
- **MiniMax-H3 Flex 六步采样器与 continue_into**：面向视频生成的链式裁剪原地重生成，是较新颖的服务化抽象。
- **双工模式下 MiniCPM-o / Qwen3-Omni 投机语音对齐**：投机解码与语音流的耦合修复，直接影响端到端延迟。
- **diffusion worker 阶段末释放缓存**：对多任务混部的显存周转意义显著。
- **Cursor Agent 参与 CI 基线刷新**：体现 AI 辅助工具已进入项目维护流程。

## 5. 对项目发展的影响总结

这批提交显示 vllm-omni 正从"能跑"迈向"稳定、多硬件、可度量"的成熟阶段：核心架构对齐上游 vLLM v0.36.0 保证长期可维护性，Ascend 与 NVIDIA 双硬件验证扩展了部署边界，全双工基准与大量交互类 Bug 修复巩固了实时语音这一差异化能力，而 MiniMax-H3 与扩散模型的持续打磨则丰富了 Omni 模态服务矩阵。整体而言，昨日的变更以巩固质量和扩大硬件/模型覆盖面为主，为后续性能冲刺与 1.0 级稳定发布奠定了扎实基础。

## 详细提交记录

### [99214df](https://github.com/vllm-project/vllm-omni/commit/99214dfcfe1a280762f4753ac4cfaa8d80b43e79)

- **作者**: qwq889
- **时间**: 2026-12-26T15:54:06Z
- **提交信息**: [Hardware][Ascend] Add optional BF16 RMSNorm and Ulysses overlap for MAGI-2 Preview (#12347)

Signed-off-by: guoxu7 <guoxu48@huawei.com>
Signed-off-by: jiaoyaolong <jiaoyaolong@huawei.com>
Co-authored-by: guoxu7 <guoxu48@huawei.com>
Co-authored-by: jiaoyaolong <jiaoyaolong@huawei.com>
Co-authored-by: wenxuan625 <wenxuan_hit@qq.com>
Co-authored-by: xli839 <lixyemail@163.com>
Co-authored-by: Vivian-wang-maker <wzl-co@sjtu.edu.cn>
Co-authored-by: relaxfish <1145833390@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [54e238b](https://github.com/vllm-project/vllm-omni/commit/54e238b33dfd998160fbaec7d78dfec468ce67be)

- **作者**: Ding Zuhao
- **时间**: 2026-12-26T14:40:26Z
- **提交信息**: [Model][MiniMax-H3] Serve the Pika H3 Flex six-step adapter with its own sampler (#12626)

Signed-off-by: Ding Zuhao <zuhao.ding@bitdeer.com>

### [ee383cf](https://github.com/vllm-project/vllm-omni/commit/ee383cf4b8eb5e09ae2f1d70eb845fc08383a5b7)

- **作者**: wangyu
- **时间**: 2026-12-26T12:29:32Z
- **提交信息**: [CI/Build] Refresh performance baselines from the 30-day window (#12950)

Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [a67cd8b](https://github.com/vllm-project/vllm-omni/commit/a67cd8b8451a41dfcbe2536b225c0ea5eb6a2766)

- **作者**: psv666
- **时间**: 2026-12-26T12:24:24Z
- **提交信息**: [Model] Default Qwen3-Omni incremental history to token-based compression (#12892)

Signed-off-by: psv666 <2693925048@qq.com>

### [de8cf30](https://github.com/vllm-project/vllm-omni/commit/de8cf30755ae6e766709d66e2c35c9698f99f565)

- **作者**: Ding Zuhao
- **时间**: 2026-12-26T11:06:12Z
- **提交信息**: [Model][MiniMax-H3] Add continue_into to regenerate one clip of a chain in place (#12562)

Signed-off-by: Ding Zuhao <zuhao.ding@bitdeer.com>

### [41a7bb9](https://github.com/vllm-project/vllm-omni/commit/41a7bb9b387121555e34ec764d1bdcc6474eab35)

- **作者**: Zhou Taichang
- **时间**: 2026-12-26T07:25:27Z
- **提交信息**: [Core] Align vLLM-Omni with vLLM v0.36.0 (GPU + NPU) (#12418)

Signed-off-by: Weiming Liao <liaowm5@gmail.com>
Signed-off-by: Zhou Taichang <tzhouam@connect.ust.hk>
Signed-off-by: Zhou Taichang <zhoutaichang@users.noreply.github.com>
Co-authored-by: Codex <codex@localhost>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Zhou Taichang <zhoutaichang@users.noreply.github.com>
Co-authored-by: Gao Han <hgaoaf@connect.ust.hk>

### [7696ef5](https://github.com/vllm-project/vllm-omni/commit/7696ef5851212d0923b0c5d4ec7d9ebacabb50f6)

- **作者**: Dong1017
- **时间**: 2026-12-26T06:41:08Z
- **提交信息**: [Core][Diffusion] Distinguish warm replay from replacement of a denoise graph entry (#12663)

Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [c887de2](https://github.com/vllm-project/vllm-omni/commit/c887de2b199c59ec0de2f313e0b73274ab755d63)

- **作者**: psv666
- **时间**: 2026-12-26T04:38:13Z
- **提交信息**: [Bugfix] Suppress redundant async outputs from middle connector stages (#12810)

Signed-off-by: psv666 <2693925048@qq.com>

### [0fa56ee](https://github.com/vllm-project/vllm-omni/commit/0fa56eec5db90ae31381e66846b2b97e93421ab1)

- **作者**: Wenbai Tang
- **时间**: 2026-12-26T03:50:49Z
- **提交信息**: [Bugfix] Preserve short ABot-World camera taps while moving (#13051)

Signed-off-by: sdaAlbert <119034793+sdaAlbert@users.noreply.github.com>

### [fe3885b](https://github.com/vllm-project/vllm-omni/commit/fe3885bfbe6700e733d4a256e0d222434d4fe461)

- **作者**: tanhaoan333
- **时间**: 2026-12-26T03:40:13Z
- **提交信息**: [Doc][Hardware][Ascend] Add a Qwen3-Omni serving recipe for A5 (950DT) (#13018)

Signed-off-by: tanhaoan333 <tanhaoan@huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [d005328](https://github.com/vllm-project/vllm-omni/commit/d0053288d6cb07c98dc354f2efdf0bca9b40d6e4)

- **作者**: Zhanshenzhui
- **时间**: 2026-12-26T03:38:39Z
- **提交信息**: [Hardware][NVIDIA] Validate Vidu S3 Mini realtime streaming on A800 (SM80) (#12567)

Signed-off-by: zyforsure <zyforsure@users.noreply.github.com>
Co-authored-by: zyforsure <zyforsure@users.noreply.github.com>

### [1c0a270](https://github.com/vllm-project/vllm-omni/commit/1c0a2708e9bf6bc799b9c22d365d7035acaa8f44)

- **作者**: y-null
- **时间**: 2026-12-26T03:11:03Z
- **提交信息**: [Bugfix] Align MiniCPM-o and Qwen3-Omni speculative speech in duplex mode (#12849)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [c4606e5](https://github.com/vllm-project/vllm-omni/commit/c4606e560783bc93f24ab5b342bac481d5ead178)

- **作者**: Sirius
- **时间**: 2026-12-26T02:55:22Z
- **提交信息**: [Hardware][Ascend] Support MiniMax-H3 offline native INT4/INT8 execution on A3 (#11991)

Signed-off-by: sirius2alpha <sirius1y@outlook.com>
Co-authored-by: number1roy <liangbowen.roy@gmail.com>

### [14f6447](https://github.com/vllm-project/vllm-omni/commit/14f644778e79565cd26671c222c0bc28b3760e2e)

- **作者**: HAAZZZEEEE
- **时间**: 2026-12-26T02:48:17Z
- **提交信息**: [Bugfix] Restore component offload in three-stage MiniMax-H3 (#11618)

Signed-off-by: HAAZZZEEEE <wang-taicheng@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [e88c804](https://github.com/vllm-project/vllm-omni/commit/e88c804d78b9448d1404a2d60c72e006dff43bd4)

- **作者**: zzh
- **时间**: 2026-12-26T02:37:47Z
- **提交信息**: [Bugfix][Diffusion] Restore regional compile reuse for Qwen-Image-2.1 (#13053)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>
Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: Chendi Xue <chendi.xue@intel.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [b4cb4d8](https://github.com/vllm-project/vllm-omni/commit/b4cb4d8ceb64c057c8d84dfdbf5c3f8e8c4d31e9)

- **作者**: Lorenzo Lyx
- **时间**: 2026-12-26T02:03:22Z
- **提交信息**: [Frontend] Add Full-Duplex-Bench v1 and v1.5 replay support (#10041)

Signed-off-by: Lorenzo Lyx <xxxxlyx0208@gmail.com>
Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [137bac0](https://github.com/vllm-project/vllm-omni/commit/137bac076ac7a0495bbeed6e0fbb6bc8dc916cfa)

- **作者**: HAAZZZEEEE
- **时间**: 2026-12-26T01:40:33Z
- **提交信息**: [Bugfix] Allow diffusion workers to release idle cache at stage end (#11001)

Signed-off-by: HAAZZZEEEE <wang-taicheng@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [163b2fb](https://github.com/vllm-project/vllm-omni/commit/163b2fbf7df8084ebe222671d10628dd6f43a1bf)

- **作者**: Jintao Xu
- **时间**: 2026-12-26T01:40:07Z
- **提交信息**: [Doc] Add single-GPU RTX 5090 validation and perf report for Vidu-S3 Mini (#12991)

Signed-off-by: xujintao <2199272090@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [354cc35](https://github.com/vllm-project/vllm-omni/commit/354cc356c6761fd37d5d75b39331dd567f75813d)

- **作者**: Jim Ban
- **时间**: 2026-12-26T01:32:09Z
- **提交信息**: [Bugfix][Diffusion] Validate SANA-WM zero values (#6958)

Signed-off-by: BANANASJIM <bananasjim1@gmail.com>

### [3f75927](https://github.com/vllm-project/vllm-omni/commit/3f75927bd8271041930a48505e9c9f4334591e20)

- **作者**: Jim Ban
- **时间**: 2026-12-26T01:31:12Z
- **提交信息**: [Bugfix][Diffusion] Preserve OmniGen2 image guidance default (#6954)

Signed-off-by: BANANASJIM <bananasjim1@gmail.com>

---
