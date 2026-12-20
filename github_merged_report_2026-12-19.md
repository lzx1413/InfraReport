# GitHub Stars 合并报告 - 2026-12-19

**合并日期**: 2026-12-20
**监控日期**: 2026-12-19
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


**报告日期**: 2026-12-20
**监控日期**: 2026-12-19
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


**报告日期**: 2026-12-20
**监控日期**: 2026-12-19
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3104
- **最后更新**: 2026-12-19T05:15:59Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-20
**监控日期**: 2026-12-19
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35140
- **最后更新**: 2026-12-20T00:19:08Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Sayak Paul

## AI分析总结

# huggingface/diffusers 昨日提交分析（第 1/1 批）

---

## 1. 主要更新类型

**测试维护与兼容性修复**。该提交不涉及核心功能新增，而是对 MPS（Apple Silicon GPU）相关的流式处理（streaming）测试进行适配，以兼容最新版 PyTorch 的行为变化。属于典型的测试基础设施维护，是项目持续健康运作所必需的"隐性"工作。

---

## 2. 关键变更点及其与项目整体方向的关系

- **MPS 后端测试适配**：随着 PyTorch 版本迭代，MPS 流式处理相关测试出现了与新版本不兼容的情况，此提交修复了这些测试，确保在 Apple Silicon 设备上的测试套件能正常通过。
- **与项目方向的关系**：diffusers 项目一直致力于跨平台支持（CUDA、MPS、CPU 等），保证所有后端的测试稳定性是其持续集成（CI）策略的核心部分。这个提交直接服务于项目的**跨平台兼容性承诺**，确保开发者在 macOS/M 系列芯片上的开发体验不因 PyTorch 升级而退化。

---

## 3. 对项目的影响和潜在意义

- **短期影响**：修复了 CI 流程中的潜在失败，避免测试红灯阻塞其他 PR 的合并。
- **长期意义**：在开源生态中，依赖链（PyTorch → diffusers）的版本联动是常见痛点。此类维护性提交虽然不引人注目，但对**降低维护成本、保持贡献者信心**至关重要。它也体现了项目团队对最新 PyTorch 版本的快速响应能力，避免技术债累积。

---

## 4. 值得关注的技术点

- **MPS 后端的特殊性**：Apple Silicon 的 MPS 后端相比 CUDA 在流式处理（streaming）等操作上存在行为差异，PyTorch 对 MPS 的支持仍在快速演进中，这类测试适配可能反映底层算子或调度策略的变化。
- **版本敏感性**：测试代码中可能涉及对 PyTorch 版本号的条件判断，这提示项目需要在多个 PyTorch 版本间保持兼容矩阵，是维护性的持续负担。
- **单一提交的粒度**：该提交仅包含一行描述，说明变更范围精准且聚焦，符合良好的开源提交实践。

---

## 5. 对项目发展的整体影响

基于 README 所述，diffusers 是一个 Apache 2.0 许可的开源扩散模型库，由 HuggingFace 团队维护。这个提交虽小，但体现了项目的成熟度——**持续投入于测试基础设施的维护**，确保跨平台（尤其是 Apple Silicon）用户体验的稳定性。在一个快速迭代的深度学习项目中，这类"看不见的贡献"与功能开发同等重要，它们保障了项目长期可维护性，降低了新贡献者的入门门槛，是项目能够持续吸引社区参与的基石。总体而言，这是一次标准的、积极的维护性提交，对项目发展起到稳健的支撑作用。

## 详细提交记录

### [0a0bdb3](https://github.com/huggingface/diffusers/commit/0a0bdb377aa7716a1f5033faaa370c088f6903a8)

- **作者**: Sayak Paul
- **时间**: 2026-12-19T05:24:51Z
- **提交信息**: [tests] handle mps streaming tests for latest pytorch versions. (#15487)

handle mps streaming tests for latest pytorch versions.

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-20
**监控日期**: 2026-12-19
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40028
- **最后更新**: 2026-12-20T00:46:14Z

## 提交统计

- **昨日提交总数**: 74
- **提交者数量**: 38
- **主要提交者**: Yuwei An, Yichi Zhang, YAMY

## AI分析总结

# SGLang 昨日提交合并总结（共 74 个提交）

## 一、主要更新类型
- **性能优化占比最高（约 25 条）**：CUDA graph、logprob 批量拷贝、dp-attention、量化内核、PD 分离架构（异步 D2H 传输、PP prefill 本地结果优化）、KV 缓存管理（KVShard 消除 host sync、统一 KV 大小决策模块）等。
- **Bug 修复约 22 条**：覆盖 logprob 读取位置、scheduler、cuda_graph、diffusion、多模态、Mamba COW 槽释放、AMD inkling2 LDS、PCP NoPE、docker/CI 等。
- **功能新增约 14 条**：web_search/web_fetch 原生支持、JSON Schema 结构化输出、OrFormat 结构化标签、混合 SWA 模型 KV 缓存配置，以及 Mistral Large 4、JinaOCR 等新模型和 FlashInfer MegaMoE（Rubin）支持。
- **重构/文档/CI/测试约 13 条**：diffusion 测试按子系统归组、DCP 代码归并、CI 分流与 fail-fast、KV 自动大小分配决策收敛、NPU DeepEP FAQ 与 cookbook 文档。

## 二、关键变更与项目方向
1. **多模态与 Diffusion 平台化**：residency apply/commit/rollback、分层卸载、Qwen3-VL 文本编码器统一到 srt 实现等，表明项目正将扩散模型推理打造为与 LLM 同级的一等公民，复用 srt 核心基础设施。
2. **Agent 与结构化输出能力增强**：`/v1/messages` 与 `/v1/responses` 全模型启用原生工具调用，直接对标 Anthropic/OpenAI 生态，推动 SGLang 从纯推理引擎向"推理 + Agent 服务"扩展。
3. **PD 分离深度优化**：异步 D2H（EAGLE/MTP draft 输入、DSA/Mamba 状态索引传输异步化）、重试钩子等，直接支撑大规模生产部署的吞吐与延迟表现。
4. **多硬件适配**：NPU、Ascend、AMD、XPU、ARM64、NVIDIA Rubin 相关修复与优化持续投入，强化通用推理引擎定位。

## 三、对项目的影响
正确性修复（logprob 位置、NaN hang、槽释放）提升生产可信度；性能优化（Triton 批量内核、CUDA group-quant、NIXL 拷贝范围、异步传输）降低推理成本；CI 重构加速迭代节奏。Mistral Large 4 的 DSA indexer 融合、KV-sharing 分离传输等大型综合提交体现对前沿模型的快速适配能力。429 替代 503、CLI 提示优化等改善开发者体验。多位贡献者活跃参与且出现 Claude/GPT 系列 AI co-author，显示 AI 辅助开发已深度融入项目流程。

## 四、值得关注的技术点
- **CUDA graph 深水区**：预填满图重放读取选定 prompt 位置、捕获状态从 attention break 推导，体现图捕获与动态形状间的精细权衡。
- **CPU-GPU overlap 调度泛化**到 dllm 多算法，logprob 张量随批次整体拷贝到 host 的延迟隐藏策略。
- **in-batch 前缀缓存用哈希集替代模拟 RadixCache**，是调度路径的轻量化重构。
- **统一 KV 大小决策模块**：将分散逻辑收敛到单一带白名单验证的模块，是架构治理的典型实践。
- **profiler 每请求长度标注**：EXTEND 步骤中列出 per-request extend 与 prefix 长度，为调试 prefix caching 提供精细可观测性。

## 五、总体影响
本批提交呈现三条主线：**夯实 LLM 推理正确性与性能内核**、**将 diffusion/VLM 整合进统一基础设施**、**补齐 Agent 工具调用与结构化输出**，同时以 PD 分离、KV 管理、异步传输推进性能极限，以 Mistral、JinaOCR、Rubin、AMD、NPU 拓展硬件与模型生态，以错误码语义、可观测性提升生产可用性。三者共同推动 SGLang 从高性能推理引擎演进为覆盖多模态、多硬件、Agent 场景的全栈推理平台，正处于从功能覆盖向深度性能调优和生产级稳定性过渡的成熟期，为其在竞争激烈的推理框架市场中巩固技术护城河、扩大生态边界奠定了基础。

## 详细提交记录

### [edb6422](https://github.com/sgl-project/sglang/commit/edb64224ccf51ba0a46b0b17201ba19e1638cc17)

- **作者**: Mick
- **时间**: 2026-12-19T23:46:45Z
- **提交信息**: [Fix] test: Add __main__ entry to test_step_span_seq_lens.py (#59773)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [15b4d46](https://github.com/sgl-project/sglang/commit/15b4d46777f11fb6a716cf44af330aa6580e77e8)

- **作者**: Khoa Pham
- **时间**: 2026-12-19T23:43:30Z
- **提交信息**: [Refactor] disagg: Group DCP planning and packing under common/dcp (#59721)

### [e63a8a9](https://github.com/sgl-project/sglang/commit/e63a8a9db2497c7aec4307bc702c00f78da9952c)

- **作者**: Yichi Zhang
- **时间**: 2026-12-19T22:38:27Z
- **提交信息**: [Feat] cli: Find Cookbook models by short names (#58982)

### [4dce738](https://github.com/sgl-project/sglang/commit/4dce738efa779d568a2434ac6c8007aaf2ee4a8f)

- **作者**: ashwini rathi
- **时间**: 2026-12-19T22:29:31Z
- **提交信息**: [Fix] [XPU] models: Fix MiniMax-M2 qk-norm, Llama-4 vision detection, LTX-2 vocoder and diffusers video task type (#56300)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7b5583a](https://github.com/sgl-project/sglang/commit/7b5583a1fa532db7f2d00805291865212f2cdd75)

- **作者**: Rabinovich
- **时间**: 2026-12-19T22:24:26Z
- **提交信息**: [Fix] diffusion: Fix per-request cache-dit remount and reconfiguration (#55760)

Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>

### [3719ecf](https://github.com/sgl-project/sglang/commit/3719ecfb358a89dde22c9a1747592bb8aa026b78)

- **作者**: Mick
- **时间**: 2026-12-19T22:18:32Z
- **提交信息**: [Refactor] diffusion: Group unit tests by subsystem without changing CI coverage (#59723)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [e6411b2](https://github.com/sgl-project/sglang/commit/e6411b2e73f27c8d6ac789d230ddb4abb3dddac0)

- **作者**: metamergebot
- **时间**: 2026-12-19T22:03:52Z
- **提交信息**: [Feat] profiler: Emit step_lens spans for generation steps without a host copy of seq_lens (#59761)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>

### [347aefb](https://github.com/sgl-project/sglang/commit/347aefb1b519c824e5e23079420cb43c15b5c65f)

- **作者**: metamergebot
- **时间**: 2026-12-19T22:03:44Z
- **提交信息**: [Perf] logprob: Copy per-request selected-token logprob tensors to the host with their batch (#59760)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: alecsolder <alecsolder@users.noreply.github.com>

### [f6e4037](https://github.com/sgl-project/sglang/commit/f6e40379b04f098d27617352130eb2aef3bf80be)

- **作者**: metamergebot
- **时间**: 2026-12-19T21:51:06Z
- **提交信息**: [Perf] dp-attention: Materialize MLP-sync GPU token counts lazily, off decode graph replay (#59755)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: jasonjk-park <jasonjk-park@users.noreply.github.com>

### [e4484dc](https://github.com/sgl-project/sglang/commit/e4484dcd2ad0de4c96a83398a644cf1bbc24bb5e)

- **作者**: metamergebot
- **时间**: 2026-12-19T21:51:00Z
- **提交信息**: [Fix] logprob: Reject booleans in token_ids_logprob (#59757)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: alecsolder <alecsolder@users.noreply.github.com>
Co-authored-by: hanminglu <hanminglu@users.noreply.github.com>

### [a8122c0](https://github.com/sgl-project/sglang/commit/a8122c0cbcdceba79e20967b6977607539649328)

- **作者**: metamergebot
- **时间**: 2026-12-19T21:50:57Z
- **提交信息**: [Perf] cuda_graph: Replay the full prefill graph for reads at selected prompt positions (#59756)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: alecsolder <alecsolder@users.noreply.github.com>

### [31c219f](https://github.com/sgl-project/sglang/commit/31c219fe7d9d4f9dda7348639ca8ba7895c6bb2c)

- **作者**: metamergebot
- **时间**: 2026-12-19T21:50:49Z
- **提交信息**: [Fix] logprobs: Read the requested prompt positions after a prefix-cache hit or chunked prefill (#59753)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: alecsolder <alecsolder@users.noreply.github.com>

### [028ec84](https://github.com/sgl-project/sglang/commit/028ec8478e0ba3eb182e42eed344bd239dba4730)

- **作者**: metamergebot
- **时间**: 2026-12-19T21:31:45Z
- **提交信息**: [Fix] scheduler: Clear prompt positions on abort and keep multi-item rows in their own prefill batch (#59560)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: alecsolder <alecsolder@users.noreply.github.com>

### [e84dae9](https://github.com/sgl-project/sglang/commit/e84dae9c0e2ceda20dbe510db2954c7fb5c70e80)

- **作者**: metamergebot
- **时间**: 2026-12-19T21:31:41Z
- **提交信息**: [Fix] logits_processor: Read the device from hidden_states in compute_logprobs_at_positions (#59559)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: alecsolder <alecsolder@users.noreply.github.com>

### [a3483a6](https://github.com/sgl-project/sglang/commit/a3483a6877e6b54593b89e33e2353babf29c7d15)

- **作者**: metamergebot
- **时间**: 2026-12-19T21:31:37Z
- **提交信息**: [Fix] cuda_graph: Stage each replay's engram history rows in full prefill graphs (#59605)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>

### [6bd1d45](https://github.com/sgl-project/sglang/commit/6bd1d4550d26a3da82c37c4a44cdaa8db326ea4e)

- **作者**: metamergebot
- **时间**: 2026-12-19T21:30:58Z
- **提交信息**: [Perf] small_copy: Compile one Triton kernel for every batch size (#59533)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: hl475 <hl475@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [e9fdeed](https://github.com/sgl-project/sglang/commit/e9fdeed256ed4e1e73c4783c3b7abb16becd6b83)

- **作者**: Mick
- **时间**: 2026-12-19T20:50:45Z
- **提交信息**: [Refactor] diffusion: let Qwen3-VL text encoders keep only srt's implementation (#53493)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [51db2dd](https://github.com/sgl-project/sglang/commit/51db2dd8a1adf89ca8dae52d7b7a7bb9417c1c2d)

- **作者**: Jinwei
- **时间**: 2026-12-19T20:43:49Z
- **提交信息**: [Perf] dllm: Generalize CPU-GPU overlap scheduling to LowConfidence, JointThreshold, Gemma4Renoise and new dllm algorithms (#58734)

Signed-off-by: Jinwei <55192557+Monstertail@users.noreply.github.com>
Co-authored-by: wuxiaojia <64074449+Betelgeu@users.noreply.github.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>

### [910046c](https://github.com/sgl-project/sglang/commit/910046c28aeadec4a4e9dd348f286fff0f484fa2)

- **作者**: Mick
- **时间**: 2026-12-19T20:38:13Z
- **提交信息**: [CI] vlm: Scope SRT/diffusion routing, add vlm-test-cpu, trim unused builds (#59527)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [91caef1](https://github.com/sgl-project/sglang/commit/91caef185ef109352ade7f2a02662c79d349f6ca)

- **作者**: Mick
- **时间**: 2026-12-19T20:36:29Z
- **提交信息**: [Perf] VLM: Preprocess Qwen-VL videos on one thread off the event loop (#57928)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [562a6d4](https://github.com/sgl-project/sglang/commit/562a6d4f44a852a83045406f0807cd6f63c9b9e9)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-19T20:05:28Z
- **提交信息**: [Fix] web_search: Enforce Harmony constraints, parallel_tool_calls dispatch cap, and Exa cleanup (#59667)

### [c07ecda](https://github.com/sgl-project/sglang/commit/c07ecda02d0306e99fdf7b28393a9b4121e95c41)

- **作者**: yeyida
- **时间**: 2026-12-19T19:59:42Z
- **提交信息**: [Doc] kernels: fix diffusion RoPE table columns (#56113)

Co-authored-by: ronnie_zheng <zl19940307@163.com>

### [d998ea7](https://github.com/sgl-project/sglang/commit/d998ea71c1093b37f2c303ef37929428ef178d90)

- **作者**: yeyida
- **时间**: 2026-12-19T19:58:40Z
- **提交信息**: [Doc] skills: Fix stale skill links after migration (#56120)

Co-authored-by: ronnie_zheng <zl19940307@163.com>

### [dcabb66](https://github.com/sgl-project/sglang/commit/dcabb66b5c61fd879d2e650894d2864c01c251f5)

- **作者**: Bowen Wang
- **时间**: 2026-12-19T19:45:57Z
- **提交信息**: [Fix] mm: encode a multimodal item once per request in chunked prefill (#44129)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Yang Liu <windscoper@gmail.com>

### [05d95f5](https://github.com/sgl-project/sglang/commit/05d95f563872c0bf1a89fa8a6661b40508d36a05)

- **作者**: Khoa Pham
- **时间**: 2026-12-19T19:16:43Z
- **提交信息**: [Perf] disagg: Build NIXL copy ranges from NumPy runs (#59704)

### [f62aa5b](https://github.com/sgl-project/sglang/commit/f62aa5b144746ccc7f2cd416c4492724f9d581a3)

- **作者**: Mick
- **时间**: 2026-12-19T19:16:16Z
- **提交信息**: [Perf] diffusion: Reduce eager dispatch, Triton launch and Anima LoRA overhead (#59183)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [e0a9f8f](https://github.com/sgl-project/sglang/commit/e0a9f8f71412a8f282153da2e3914bbb978eeadb)

- **作者**: Mick
- **时间**: 2026-12-19T18:04:14Z
- **提交信息**: [Refactor] diffusion: let Qwen3-VL text encoders run on srt's Qwen3LLMModel (#53169)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [090e94d](https://github.com/sgl-project/sglang/commit/090e94d66cdda16bc20602c18f82a8c29ca9879d)

- **作者**: Mick
- **时间**: 2026-12-19T17:52:19Z
- **提交信息**: [Feat] diffusion: Add residency apply/commit/rollback and layerwise teardown (#58534)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bfcd4a8](https://github.com/sgl-project/sglang/commit/bfcd4a87da45dceed3bc3682914ba8bce80a6c40)

- **作者**: Mick
- **时间**: 2026-12-19T17:49:46Z
- **提交信息**: [CI] vlm: Offload small-VRAM, non-VLM, and non-per-commit tests off 1-gpu-large (#59526)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [91e7d7e](https://github.com/sgl-project/sglang/commit/91e7d7ebcb88fb5df3faa81b785bd2b8a24db09b)

- **作者**: Mick
- **时间**: 2026-12-19T17:49:12Z
- **提交信息**: [CI] diffusion: Stagger H100 and B200 server starts and split component checks (#59471)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [5bb3da4](https://github.com/sgl-project/sglang/commit/5bb3da4a0aa8706bdd252fb32541e42a3f15b9d0)

- **作者**: Mick
- **时间**: 2026-12-19T17:45:57Z
- **提交信息**: [CI] perf: Fail-fast before HF prefetch, auto-cancel early failures, and throttle diffusion shards (#59525)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b40b17a](https://github.com/sgl-project/sglang/commit/b40b17a012af5238d7d3712cbaecddd18e9e3c57)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-19T16:05:26Z
- **提交信息**: [Feat] function_call: Support tools + response_format=json_schema via generic OrFormat structural tag (#59436)

Co-authored-by: Divakant Pandey <divakant01@gmail.com>

### [32d8486](https://github.com/sgl-project/sglang/commit/32d8486197eada4442025dd763742e60ef16fae9)

- **作者**: Tamir Baydasov
- **时间**: 2026-12-19T15:58:30Z
- **提交信息**: [Perf] [NPU] dcp: packed rank-major KV read, gather prime, and chunked context gathers (#52616)

Co-authored-by: TamirBaydasov <sae.20@bk.ru>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Kimi <noreply@moonshot.cn>
Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [60a06b8](https://github.com/sgl-project/sglang/commit/60a06b8855899596122b46a8d017ee055f0348d0)

- **作者**: Alexandr
- **时间**: 2026-12-19T15:57:19Z
- **提交信息**: [Perf] [NPU] MiniMax-H3: Optimize video VAE normalization and RoPE (#55070)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [6f5a239](https://github.com/sgl-project/sglang/commit/6f5a2390cf26712e579c2307e1b5bf6735e1db29)

- **作者**: Chun Cai
- **时间**: 2026-12-19T15:30:59Z
- **提交信息**: [Feat] kda: support a bf16 recurrent state in fused decode (#54885)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [2d6bfa1](https://github.com/sgl-project/sglang/commit/2d6bfa1b6d4fea87fa7d06907d6085760f78238a)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-19T15:29:08Z
- **提交信息**: [Fix] kimi-k3: Fix named tool_choice repeat loops, response escapes, and unbounded index regex (#54070)

### [fc969a6](https://github.com/sgl-project/sglang/commit/fc969a676cf88e76881a5c946bf4f62471d730d4)

- **作者**: Brian
- **时间**: 2026-12-19T13:49:19Z
- **提交信息**: [Feat] entrypoints: Enable native web_search and web_fetch on /v1/messages (#57388)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [3891794](https://github.com/sgl-project/sglang/commit/38917943e0f85a7be496611072ba0676109a9b3c)

- **作者**: Yuan.
- **时间**: 2026-12-19T13:33:54Z
- **提交信息**: [Fix] sgl-router: fix decode hot-spotting and starvation under zero median load (#58592)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [fa619a5](https://github.com/sgl-project/sglang/commit/fa619a50c82e1dcf96d8b04f3648f6be14a50945)

- **作者**: Yuan.
- **时间**: 2026-12-19T13:28:55Z
- **提交信息**: [Perf] schedule_policies: replace simulated RadixCache with hash set for in-batch prefix caching (#57508)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [5d767c3](https://github.com/sgl-project/sglang/commit/5d767c3335ea4b8cca8d37eda85613ff3bf29158)

- **作者**: WenhaoZhang
- **时间**: 2026-12-19T13:23:35Z
- **提交信息**: [Test] diffusion: add Vidu S3 Mini Avatar and Editing server e2e test (#56317)

### [0251eb1](https://github.com/sgl-project/sglang/commit/0251eb136177705155aec75e029a7dc7c9507f3d)

- **作者**: Mick
- **时间**: 2026-12-19T13:23:27Z
- **提交信息**: [Feat] diffusion: Fill the residency warmup record with phases, layer uses and stage timings (#58536)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e9b985f](https://github.com/sgl-project/sglang/commit/e9b985f047f3e344579364be2de3134f05180bf8)

- **作者**: CrazyCoder
- **时间**: 2026-12-19T13:23:18Z
- **提交信息**: [Perf] quantization: use CUDA group-quant fast path and fuse bias in block INT8 linear (#55880)

### [8e23353](https://github.com/sgl-project/sglang/commit/8e2335388cc764825bff76526e30adb69f4a23e1)

- **作者**: aditya27
- **时间**: 2026-12-19T13:16:54Z
- **提交信息**: [Fix] logsumexp: Prevent row_logsumexp_topk NaN hang and propagate NaN normalizers (#57561)

### [baffaef](https://github.com/sgl-project/sglang/commit/baffaeffdfe57a89eac307708a09294333dfc16d)

- **作者**: Alexandr
- **时间**: 2026-12-19T12:22:07Z
- **提交信息**: [Perf] [NPU] MiniMax-H3: optimize MiniMax-H3 audio VAE decoding (#58724)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [ba3f1e9](https://github.com/sgl-project/sglang/commit/ba3f1e93271cf554d1ea73f6a259dfe6f68d4d35)

- **作者**: Jensen
- **时间**: 2026-12-19T11:47:43Z
- **提交信息**: [Perf] [Ascend] hicache: Reuse DeepSeek V4 page slot indices across H2D layers (#58442)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [df5d8bf](https://github.com/sgl-project/sglang/commit/df5d8bfae29ee38345101daf3cf9a3802c1cafc4)

- **作者**: Ethan Piper
- **时间**: 2026-12-19T11:45:41Z
- **提交信息**: [Perf] mem_cache: Pin Band page IDs on supported accelerators (#55480)

Co-authored-by: Ethan Piper <epiper7@fb.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [ba4267c](https://github.com/sgl-project/sglang/commit/ba4267cc3412f19a339c21270c508dc6d18bc1ae)

- **作者**: Rumit Desai
- **时间**: 2026-12-19T11:44:07Z
- **提交信息**: [Fix] cuda_graph/breakable: Derive MHA capture state from recorded attention breaks (#51186)

### [7e34f2a](https://github.com/sgl-project/sglang/commit/7e34f2a55dc7e05b647b13ed9483e769a7ed6aed)

- **作者**: Rumit Desai
- **时间**: 2026-12-19T11:42:42Z
- **提交信息**: [Fix] cuda_graph: Release captured graphs before tearing down distributed state (#52717)

### [babd606](https://github.com/sgl-project/sglang/commit/babd606c70b1964bd17721d893f27566b71bcb0e)

- **作者**: march7th-26
- **时间**: 2026-12-19T11:39:09Z
- **提交信息**: [Fix] [NPU] diffusion: Register MindIE-SD operators before NPU initialization (#58589)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [f59a2ac](https://github.com/sgl-project/sglang/commit/f59a2acd91f96bb14f9012778069b1b86379ae4b)

- **作者**: Matthew Yeung
- **时间**: 2026-12-19T11:24:03Z
- **提交信息**: [Fix] [AMD] hicache: Honor UMBP anchor key namespaces (#49882)

Co-authored-by: Matthew Yeung <8476763+matthewygf@users.noreply.github.com>
Co-authored-by: matthewygf <matthewygf@users.noreply.github.com>
Co-authored-by: Duyi-Wang <duyi.wang@amd.com>

### [349256a](https://github.com/sgl-project/sglang/commit/349256ab63a73f95b9fc8667638009f4065f7b01)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-19T10:44:12Z
- **提交信息**: [Doc] cookbook: Tune Hy4 High-Throughput concurrency (#52327)

### [e80ab22](https://github.com/sgl-project/sglang/commit/e80ab22ff351664cd683513c9b57e0f50b905190)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-19T09:55:01Z
- **提交信息**: [Fix] diffusion/flux: Default FLUX.1-schnell to its 4-step recipe (#57351)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [5353895](https://github.com/sgl-project/sglang/commit/53538955140d0881adf7a0a17f34c36da4380b4c)

- **作者**: Mick
- **时间**: 2026-12-19T09:54:53Z
- **提交信息**: [Fix] diffusion: Read free GPU memory without a CUDA context in auto mode (#59237)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [44f4444](https://github.com/sgl-project/sglang/commit/44f44446775b119912c0b1f2cc75c130afb2af23)

- **作者**: Yiqi Yang
- **时间**: 2026-12-19T09:54:45Z
- **提交信息**: [Fix] bench: Weight peak output throughput by tokens instead of chunks (#58026)

### [2e1168d](https://github.com/sgl-project/sglang/commit/2e1168dbfe765d16ea30ac8bc3868fda9ccdbf33)

- **作者**: Jae B.
- **时间**: 2026-12-19T09:54:38Z
- **提交信息**: [Test] kv-cache: Check exact recall at long context for quantized KV formats (#56387)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [7ee124b](https://github.com/sgl-project/sglang/commit/7ee124b5277c5a00aac6666d5918b586317b8642)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-19T08:51:35Z
- **提交信息**: [Doc] docker: Point docs at the per-family lmsysorg Docker Hub repos (#58324)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4006193](https://github.com/sgl-project/sglang/commit/4006193503d5e9d01185fe5bd318f70eaa5b4384)

- **作者**: Yiqi Yang
- **时间**: 2026-12-19T08:40:59Z
- **提交信息**: [Fix] scheduler: Release Mamba COW slot when prefill admission defers early (#56696)

### [ea6c013](https://github.com/sgl-project/sglang/commit/ea6c013a340301d02c04e3a0689916b56dbc6c41)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-19T08:31:43Z
- **提交信息**: [Feat] kv-cache: Add --kv-cache-dtype-skip-layers for hybrid SWA models (#58432)

Co-authored-by: Oseltamivir <58582368+Oseltamivir@users.noreply.github.com>
Co-authored-by: Jun Wan <8323392+junwan01@users.noreply.github.com>
Co-authored-by: Yangmin Li <yangminl@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d25c265](https://github.com/sgl-project/sglang/commit/d25c265ebb8af8d0437bffe356a0f65319a8f8c4)

- **作者**: Baizhou Zhang
- **时间**: 2026-12-19T08:31:41Z
- **提交信息**: [Fix] docker: Fix the ARM64 runtime image EFA check (#59613)

### [538585b](https://github.com/sgl-project/sglang/commit/538585b4182d0d637cc608bdadfaca09a1603708)

- **作者**: Brian
- **时间**: 2026-12-19T08:01:58Z
- **提交信息**: [Feat] entrypoints: Enable native web_search and web_fetch for all models on /v1/responses (#57387)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [b3f6330](https://github.com/sgl-project/sglang/commit/b3f63304b396324e3cd0d93e88776fbc3b3acd1c)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-19T07:46:47Z
- **提交信息**: [Feat] mistral-large-4: DSA indexer fusions, elided KV-sharing disagg transfer, unified pool host, and PCP NoPE fix (#58069)

Signed-off-by: vincentzed <207368749+vincentzed@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [bbde050](https://github.com/sgl-project/sglang/commit/bbde050c71fe437d540bb215e93653d4ad3c61a0)

- **作者**: Rachit Sharma
- **时间**: 2026-12-19T07:38:37Z
- **提交信息**: [Feat] jinaocr: Add model support (#49952)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [758f380](https://github.com/sgl-project/sglang/commit/758f380d5817d53dc4747345613bf1b9268cc1d7)

- **作者**: xchencehn
- **时间**: 2026-12-19T07:20:00Z
- **提交信息**: [Doc] [NPU] moe: Add DeepEP FAQ from MoE TP vs EP benchmarking (#39603)

### [17682c4](https://github.com/sgl-project/sglang/commit/17682c446e5fc56beeacf317f2f71f70f1e80628)

- **作者**: zijiexia
- **时间**: 2026-12-19T04:48:37Z
- **提交信息**: [Doc] cookbook: Add Muse Glimmer 1.5 cookbook (#59497)

### [a93a840](https://github.com/sgl-project/sglang/commit/a93a840b1b0ea8d99341a40310591f167a25edfc)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-19T04:14:57Z
- **提交信息**: [Feat] moe: Enable FlashInfer MegaMoE on Rubin (#57345)

### [4719299](https://github.com/sgl-project/sglang/commit/4719299cab15377652c12d62253484f5166aa4e0)

- **作者**: 王金旭
- **时间**: 2026-12-19T04:08:04Z
- **提交信息**: [Perf] pd: Async D2H for prefill EAGLE/MTP draft inputs and DSA/Mamba state indices (#54891)

Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [f37ce25](https://github.com/sgl-project/sglang/commit/f37ce257de4ff81968e1f7d58d63f378f8a18c75)

- **作者**: metamergebot
- **时间**: 2026-12-19T02:40:22Z
- **提交信息**: [Feat] rust-server: Opt-in 429 instead of 503 when the multimodal queue is full (#59518)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: jcwchen <jcwchen@users.noreply.github.com>
Co-authored-by: mickqian <mickqian@users.noreply.github.com>

### [541f186](https://github.com/sgl-project/sglang/commit/541f1864cc19046b6da8ec7308c9e3650af6e3c0)

- **作者**: metamergebot
- **时间**: 2026-12-19T02:40:15Z
- **提交信息**: [Refactor] disaggregation: Add a retry hook for time-deferred batches in the prefill overlap loop (#59507)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: 842974287 <20773414+842974287@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [ccf5411](https://github.com/sgl-project/sglang/commit/ccf54115ce3a1c1766d53402d42b489d7d42903e)

- **作者**: metamergebot
- **时间**: 2026-12-19T02:40:11Z
- **提交信息**: [Feat] profiler: List per-request extend and prefix lengths in detailed EXTEND step labels (#59495)

Co-authored-by: Hanming Lu <hanminglu@users.noreply.github.com>
Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>
Co-authored-by: mickqian <mickqian@users.noreply.github.com>

### [75b1acb](https://github.com/sgl-project/sglang/commit/75b1acbc8f1d3fc3b172d49210b9d6d755049db6)

- **作者**: Vignesh Sethuraman
- **时间**: 2026-12-19T02:09:41Z
- **提交信息**: [Fix] [AMD] inkling2: Fit the split-K partials' pipeline stages to the device LDS (#54493)

### [e780803](https://github.com/sgl-project/sglang/commit/e7808030a7a561f228cd2ff562e980348c7ffbbe)

- **作者**: YAMY
- **时间**: 2026-12-19T01:49:21Z
- **提交信息**: [Perf] disagg: PP PD prefill local result without the output ring, on by default (AsyncPP 4/9) (#56605)

Co-authored-by: Claude <noreply@anthropic.com>

### [cb7f715](https://github.com/sgl-project/sglang/commit/cb7f715babc15175a67bc99d96bca2e3819e2de3)

- **作者**: Yuwei An
- **时间**: 2026-12-19T01:24:54Z
- **提交信息**: [Feat] server_args: Decide automatic KV sizing in one module with a validated allowlist (4/6) (#55305)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c4d8b79](https://github.com/sgl-project/sglang/commit/c4d8b7912bccf5eae55e3b81032edcd993980498)

- **作者**: Shunkangz
- **时间**: 2026-12-19T00:37:54Z
- **提交信息**: [Perf] KVShard: Eliminate host syncs in extend and KV write planning (#57942)

### [fa1f045](https://github.com/sgl-project/sglang/commit/fa1f045f05daf383351ea2d61f2158b0f1249ef5)

- **作者**: Yichi Zhang
- **时间**: 2026-12-19T00:10:49Z
- **提交信息**: [Fix] cli: Clarify when sglang serve has no bundled Cookbook recipe (#59077)

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-20
**监控日期**: 2026-12-19
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1319
- **最后更新**: 2026-12-18T09:00:23Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-20
**监控日期**: 2026-12-19
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99158
- **最后更新**: 2026-12-20T00:39:15Z

## 提交统计

- **昨日提交总数**: 30
- **提交者数量**: 25
- **主要提交者**: Christopher Swenor, jimmy, Juan Pérez de Algaba

## AI分析总结

## 1. 主要更新类型

- **Bug修复**占比最高（约10条），涉及前缀缓存、KV传输、多模态、PCP、EC编码器等核心模块。
- **性能优化**次之（约7条），集中在ROCm/AMD、Blackwell、FP8量化、稀疏注意力等方向。
- **功能新增/模型支持**（约8条）：新模型接入（Mistral 5、Cloudflare clef-2、Nemotron等）、配方（Recipe）扩充、多模态归一化支持。
- **文档与重构**：新增上下文并行（CP）架构设计文档、PP分层说明；清理死代码、合并旧版V1模块、回退有问题的worker工具拆分。
- **CI/基础设施**：修复full-CI镜像构建、跳过XPU NUMA测试、升级AMD内核镜像标签。

## 2. 关键变更点与项目方向的关系

- **上下文并行（Context Parallel）是当前重点**：架构文档（#75268）+ PCP相关Bug修复（SparseMLA传播pcp_partitioned、Kimi-VL前缀复用测试）形成"文档—修复—测试"闭环，呼应vLLM"Easy, fast, cheap serving"中对大规模并行推理的追求。
- **KV缓存生态持续完善**：前缀缓存混合淘汰修复、Mooncake连接器改用KVCacheMemory注册、NIXL拒绝不兼容的双向传输、HPC/TurboQuant尊重填充KV页——这些直接关系到长上下文服务的正确性与吞吐。
- **多硬件后端并行推进**：ROCm（Ulysses attention、FP8 LM head、QSA稀疏注意力）、Blackwell（GLM 5.3 Flash TP8专属decode kernel，E2E吞吐提升32.2%）、XPU/DGX Spark均有投入，体现vLLM"for everyone"的跨平台定位。
- **模型覆盖持续扩张**：从Mistral 5更名与部署、PrimeIntellect/INTELLECT-4配方，到BLIP-2、DeepSeek-OCR-2的多模态归一化支持，保持对新模型的快速跟进。

## 3. 对项目的影响和潜在意义

- 一批安全与正确性修复（如DeepStack scratch清理、Ministral3查询缩放修复、混合图像与prompt embeddings修复）降低了生产环境的潜在风险。
- 性能提交（GLM 5.3 Flash、DSv4.1 FP8、QSA稀疏注意力）强化了vLLM在高性价比推理上的竞争力。
- 文档建设有助于降低CP/PP等复杂分布式特性的使用门槛，间接促进社区采纳。
- 值得注意的是多条提交出现AI代理共同署名（Claude、Codex、vllm-agent），反映出该项目已高度拥抱AI辅助开发流程。

## 4. 值得关注的技术点

- **Token分片残差流上的Ulysses attention**（ROCm/Ergo）：将序列并行与残差流结合，是长序列训练/推理的前沿探索。
- **专用decode kernel + 共享FP8 LM head**：针对特定模型（GLM 5.3、DSv4.1）做深度定制优化，说明vLLM在通用引擎之上开始沉淀模型级优化路径。
- **前缀缓存跨KV cache group的混合淘汰**（#63851）：解决混合注意力架构下缓存命中一致性的深层问题。
- **MRV2旧模块清理与worker工具回退**（#75728、#75727）：显示V2重构仍在进行且采取谨慎的增量策略。

## 5. 结合README背景对项目发展的总体评价

这批提交整体呈现出"**稳固基础 + 深化并行 + 多硬件多模型扩张**"的健康节奏：在核心KV缓存、注意力与分布式并行路径上持续修复与文档化，保证"fast"与"cheap"；通过跨硬件（AMD/Intel/NVIDIA Blackwell）与新模型的快速接入兑现"for everyone"；同时借助AI辅助开发加速了从社区到生产级特性的迭代。可以预见，上下文并行与模型专属优化会是下一阶段的重点，而频繁的Bug修复也提示相关模块仍在快速演进中，升级时需关注兼容性。

## 详细提交记录

### [4ad0b86](https://github.com/vllm-project/vllm/commit/4ad0b8659f1b8583722b5b0ca9e1d2fc05e669af)

- **作者**: qizixi
- **时间**: 2026-12-19T23:16:37Z
- **提交信息**: [Recipe] Add meta-models/Muse-Glimmer-1.5-30B (#75897)

Signed-off-by: zixi-qi <zixi@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f943c94](https://github.com/vllm-project/vllm/commit/f943c94721223f4f11613370a8c01f832943f471)

- **作者**: Carl Persson
- **时间**: 2026-12-19T18:24:05Z
- **提交信息**: [ROCm][Ergo] Ulysses attention on the token-sharded residual stream (#74744)

Signed-off-by: Carl Persson <carl.persson@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Fangzhou Ai <fangzhou.ai@amd.com>
Co-authored-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3af0e73](https://github.com/vllm-project/vllm/commit/3af0e73ca639945b7541d63de41e4beb8b889eb8)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-19T17:47:56Z
- **提交信息**: [Security] Clear DeepStack scratch before preparing each batch (#70083)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cde8b75](https://github.com/vllm-project/vllm/commit/cde8b75cbcdb2f8b434468b9b739845c24c6863a)

- **作者**: jimmy
- **时间**: 2026-12-19T15:18:12Z
- **提交信息**: [Test][PCP] Verify Kimi-VL image prefix reuse with APC (#74959)

Signed-off-by: Jimmyywang <48462172+JimmyWang6@users.noreply.github.com>
Signed-off-by: Jimmyywang <jimmyywang@tencent.com>
Co-authored-by: Jimmyywang <jimmyywang@tencent.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [47a33e8](https://github.com/vllm-project/vllm/commit/47a33e8c50957d80a3f6d9a7a1b86151f0ded6d7)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-19T15:17:46Z
- **提交信息**: [Bugfix][SparseMLA] Propagate pcp_partitioned and size _context_lens_cpu for PCP (#75409)

Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1f7906c](https://github.com/vllm-project/vllm/commit/1f7906ccf5aea40c7ee3f18fffd947dfe4ceb9d7)

- **作者**: Qiu Chunshuo
- **时间**: 2026-12-19T15:17:19Z
- **提交信息**: [Docs] Add context parallel architecture design document (#75268)

Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Signed-off-by: SKobalt <sk@macmini-qnetd.lan>
Co-authored-by: SKobalt <sk@macmini-qnetd.lan>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a6768a2](https://github.com/vllm-project/vllm/commit/a6768a2ac6de2f22e2f4e48140feda967ecb6cac)

- **作者**: Misha Goin
- **时间**: 2026-12-19T14:15:18Z
- **提交信息**: [Model] Mistral 5 NemoChonk Nano on DGX Spark and RTX Blackwell (#75682)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e57cd7a](https://github.com/vllm-project/vllm/commit/e57cd7a03415ef27e5d8728ee89682550d66e970)

- **作者**: nien hui
- **时间**: 2026-12-19T13:35:20Z
- **提交信息**: [Feature][Multimodal] Support mm_device_do_normalize for BLIP-2 (#75731)

Signed-off-by: nien-hui <paulqwer.cs13@nycu.edu.tw>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1d65a26](https://github.com/vllm-project/vllm/commit/1d65a268ae975eaa583ec3c38eeb482ffff75247)

- **作者**: Thang Nguyen
- **时间**: 2026-12-19T11:04:02Z
- **提交信息**: [CI] Fix full-CI image builds with the kernel symbol map on (#75689)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [185ea34](https://github.com/vllm-project/vllm/commit/185ea34ad6fd8828f78063b9422ff9c90f7c1de5)

- **作者**: Stu Cao
- **时间**: 2026-12-19T10:55:56Z
- **提交信息**: [Recipe] Add PrimeIntellect/INTELLECT-4 (#75484)

### [db6f004](https://github.com/vllm-project/vllm/commit/db6f004d7f6b3438aae17f4b006af7d11aa0d8e3)

- **作者**: Christopher Swenor
- **时间**: 2026-12-19T09:27:40Z
- **提交信息**: [Model] Support Cloudflare/clef-2 on /v1/systemone (#74504)

Signed-off-by: cswenor <647451+cswenor@users.noreply.github.com>
Co-authored-by: cswenor <647451+cswenor@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6ddf095](https://github.com/vllm-project/vllm/commit/6ddf09533610343abc106d27cc8370e9705d6737)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-19T08:55:45Z
- **提交信息**: [Refactor][Attention] Remove dead code in attention and compilation (#75768)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [f2c429d](https://github.com/vllm-project/vllm/commit/f2c429d88c5938fe0cf1c19725635ae278a9e5f3)

- **作者**: EZ
- **时间**: 2026-12-19T08:53:42Z
- **提交信息**: [MM] Support mm_device_do_normalize for DeepSeek-OCR-2 (#72680)

Signed-off-by: E6B3BD <2677652756@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [04e8db9](https://github.com/vllm-project/vllm/commit/04e8db9785eae944486557d9db59b48d317b63f0)

- **作者**: BBAAAWWWEEK
- **时间**: 2026-12-19T08:53:10Z
- **提交信息**: [Bugfix][EC] Skip prompt embeddings in CPU encoder cache saves (#75536)

Signed-off-by: BBAAAWWWEEK <247950653+BBAAAWWWEEK@users.noreply.github.com>
Co-authored-by: BBAAAWWWEEK <247950653+BBAAAWWWEEK@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2634c87](https://github.com/vllm-project/vllm/commit/2634c87e8d5e3f6d3d53c082b19e4bf36dedd15a)

- **作者**: Oliver Holworthy
- **时间**: 2026-12-19T08:37:44Z
- **提交信息**: [Bugfix][Model] Fix missing Ministral3 query scaling with Transformers configs (#48629)

Signed-off-by: Oliver Holworthy <1216955+oliverholworthy@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [0de17f4](https://github.com/vllm-project/vllm/commit/0de17f47d85b047f4180db3d5ef06b12ae884fb5)

- **作者**: Tianyu Guo
- **时间**: 2026-12-19T06:48:24Z
- **提交信息**: [Bugfix][Model] Fix mixed images and prompt embeddings in Qwen3-VL and Cohere Compass (#75729)

Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4450f8c](https://github.com/vllm-project/vllm/commit/4450f8c4c93dee252fdf7ddc701972e89ca1e15a)

- **作者**: Taoyu Zhu
- **时间**: 2026-12-19T06:41:56Z
- **提交信息**: [ROCm][Docker] Bump AMD_KERNELS_TAG to v20261219.04+092b402 (#75747)

Signed-off-by: Taoyu Zhu <zhutaoyu97@gmail.com>

### [9192bb2](https://github.com/vllm-project/vllm/commit/9192bb291ca9f67c264152a46458a9dbf97daf48)

- **作者**: Sheng Qiang
- **时间**: 2026-12-19T05:51:33Z
- **提交信息**: [Bugfix][Model] Run Nemotron Colembed with bidirectional attention (#73801)

Signed-off-by: Thysrael <thysrael@163.com>

### [2881352](https://github.com/vllm-project/vllm/commit/28813522cd95f1b49abcffa2d9a47616b507893e)

- **作者**: Nick Hill
- **时间**: 2026-12-19T04:08:44Z
- **提交信息**: [Refactor] Consolidate leftover pre-MRV2 v1 modules (sample, spec_decode, worker/cp_utils) (#75728)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [337d72e](https://github.com/vllm-project/vllm/commit/337d72efe5d8fb6862c3e3ced61d1d54c4d7d0dc)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-19T03:18:22Z
- **提交信息**: [XPU][CI] Skip NUMA direct-launch test on XPU (#75427)

Signed-off-by: chaojun-zhang <chaojun.zhang@intel.com>
Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f29d4b8](https://github.com/vllm-project/vllm/commit/f29d4b85cbd206a23d36fe7f145f739351011f82)

- **作者**: Misha Goin
- **时间**: 2026-12-19T02:53:30Z
- **提交信息**: [Model] Rename Mistral Large 5 to Mistral 5 (#75716)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c44f881](https://github.com/vllm-project/vllm/commit/c44f88106587f898862f2faf67d62082c67c5de7)

- **作者**: Oxana Korzh
- **时间**: 2026-12-19T02:31:49Z
- **提交信息**: [ROCm][Perf][DSv4.1] Opt-in FP8 target LM head shared with the DSpark (#73133)

Signed-off-by: Oxana Korzh <okorzh@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [561f672](https://github.com/vllm-project/vllm/commit/561f672f37291aba63730ca5a997852747b9693b)

- **作者**: Wentao Ye
- **时间**: 2026-12-19T02:15:12Z
- **提交信息**: [GLM 5.3 Flash Perf] TP 8 support for specialized decode kernel on Blackwell, 32.2% E2E Throughput Improvement (#69443)

Signed-off-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [2d37e34](https://github.com/vllm-project/vllm/commit/2d37e344e75c799c7f2e56258c40b6a4089574a1)

- **作者**: Nick Hill
- **时间**: 2026-12-19T02:08:46Z
- **提交信息**: [Revert] Restore separate GPU/CPU worker utils from #74657 (#75727)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [63c71ef](https://github.com/vllm-project/vllm/commit/63c71efccda38578a7587af42603bfe780aac050)

- **作者**: Yifei Wang
- **时间**: 2026-12-19T01:39:44Z
- **提交信息**: [KV Connector][Mooncake] Use KVCacheMemory for registration (follow-up to #73203) (#75166)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Antigravity <antigravity@google.com>

### [59cacad](https://github.com/vllm-project/vllm/commit/59cacad5b57f0922c9856f49dac01e43aba4aea1)

- **作者**: Yifan Qiao
- **时间**: 2026-12-19T01:38:48Z
- **提交信息**: [Bugfix][Attention] Respect padded KV pages in HPC and TurboQuant (#75522)

Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f7046cc](https://github.com/vllm-project/vllm/commit/f7046ccf5e80bb798fe3ade452c116109e0ba8a1)

- **作者**: Arun Khatua
- **时间**: 2026-12-19T01:28:27Z
- **提交信息**: [Bugfix][NIXL] Reject bidirectional KV transfer when use_host_buffer is enabled (#75323)

Signed-off-by: Arun Khatua <khatua462@gmail.com>
Signed-off-by: arun-khatua <khatua462@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8ed3d74](https://github.com/vllm-project/vllm/commit/8ed3d748fb90d0b07d95bc55e99167490ef9c0e2)

- **作者**: Yifei Wang
- **时间**: 2026-12-19T00:43:35Z
- **提交信息**: [Docs][Distributed] Explain how PP splits layers and sizes prefill chunks (#75703)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ca0459e](https://github.com/vllm-project/vllm/commit/ca0459e04287ce3ee8be3c4332249aca53c7f140)

- **作者**: Yifan Qiao
- **时间**: 2026-12-19T00:14:51Z
- **提交信息**: [Bugfix][Prefix Caching] Keep hybrid evictions on a prefix every KV cache group can hit (#63851)

Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>

### [63ccf81](https://github.com/vllm-project/vllm/commit/63ccf8103bda838e2fbc03659f192569d4e46a98)

- **作者**: Alberto Ferrer
- **时间**: 2026-12-19T00:02:25Z
- **提交信息**: [ROCm][Perf][Qwen4Exp] QSA sparse attention: stop at the last selected index (#73048)

Signed-off-by: Alberto Ferrer <albertof@barrahome.org>
Signed-off-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-20
**监控日期**: 2026-12-19
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8411
- **最后更新**: 2026-12-20T00:02:16Z

## 提交统计

- **昨日提交总数**: 9
- **提交者数量**: 4
- **主要提交者**: biuxs, lm10-arg, Inesh Reddy Chappidi

## AI分析总结

## vllm-omni 昨日提交分析（第1/1批，共9条）

### 1. 主要更新类型

- **Bug修复为主**（6/9条），涉及显存管理、缓存生命周期、随机种子处理等核心问题
- **性能优化**（1条）：Diffusion VAE 按设备显存预算规划 tile 批次
- **CI/构建维护**（2条）：ROCm 平台上的测试用例稳定性修复
- 整体无重大功能新增，属于高质量的**稳定性打磨期**

### 2. 关键变更点及与项目方向的关系

**显存管理是核心主题**：3条提交集中解决显存分配/释放问题——VAE tile 批次按显存预算规划、Ulysses overlap workspace 扩容前释放缓存显存、对称 workspace 分配前释放缓存。这与项目"fast and cheap serving"的目标直接相关：高效显存利用意味着更低的硬件成本和更高的吞吐量。

**Diffusion 支持深化**：VAE 特征缓存按 forward 调用作用域隔离、VAE tile 批次规划，表明项目正在系统性地打磨扩散模型（图像/视频生成）的推理管线，这是"omni-modality"多模态定位的关键组成。

**正确性保障**：Qwen-Image-Layered 返回 latent 输出、Lance 每次未设种子请求采样新种子，确保生成结果符合用户预期。

**ROCm 硬件生态**：2条 CI 修复针对 AMD ROCm 平台，配合第3条 AITER MHA 模块恢复，显示项目持续投入 **AMD GPU 后端** 的兼容性与稳定性。

### 3. 对项目的影响和潜在意义

- **稳定性提升**：显存相关修复直接减少 OOM（内存溢出）崩溃概率，对长序列/大批次推理场景尤为重要
- **并发安全**：VAE 缓存按 forward 隔离可防止并发请求间的缓存污染，为多用户服务场景铺路
- **硬件多样性**：ROCm 修复维持了 AMD 平台 CI 通过率，避免平台退化
- **模型覆盖度**：Qwen-Image-Layered 等新模型的 bugfix 表明支持矩阵在持续扩大

### 4. 值得关注的技术点

- **显存预算驱动的调度策略**（#12513）：1/3 部分暗示后续还有跟进提交，这是将显存感知调度引入 Diffusion 管线的系统性改进
- **VAE 特征缓存的 forward 作用域隔离**（#12512）：经典的并发安全模式，值得关注其缓存命中率与隔离开销的权衡
- **Ulysses 长序列并行**（#11890, #12596）：两条提交修复同类问题，说明 Ulysses overlap workspace 的显存管理是反复出现的薄弱点
- **AI 代码工具参与度**：多条提交标注 Claude Code 为共同作者，反映 AI 辅助开发在 CI/构建维护中的实际应用

### 5. 对项目发展的整体影响

结合 README 中"Easy, fast, and cheap omni-modality model serving"的愿景，这批提交处于项目从**功能构建转向生产就绪**的阶段：通过密集的显存管理修复和并发安全加固，提升推理服务的可靠性；通过 Diffusion VAE 管线优化，降低图像/视频生成的硬件门槛；通过 ROCm 持续维护，扩大硬件生态覆盖面。这些"不显眼"的修复对实际用户体验至关重要——它们直接决定服务能否在真实生产环境中稳定运行，而非仅在演示中可用。

## 详细提交记录

### [b839226](https://github.com/vllm-project/vllm-omni/commit/b839226cdc4ac480124551552978cebe446741f1)

- **作者**: zzh
- **时间**: 2026-12-19T08:38:29Z
- **提交信息**: [Diffusion] Plan VAE tile batches under a device memory budget (1/3) (#12513)

Signed-off-by: Zhiheng Zhang <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: dengyunyang <14822271+Bounty-hunter@users.noreply.github.com>

### [3890106](https://github.com/vllm-project/vllm-omni/commit/3890106f4524eb44739594f18844a1df0a7acadb)

- **作者**: zzh
- **时间**: 2026-12-19T07:24:03Z
- **提交信息**: [Bugfix] Release cached GPU memory before growing Ulysses overlap workspaces (#12596)

Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: jay23606 <4602056+jay23606@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [520e23c](https://github.com/vllm-project/vllm-omni/commit/520e23c4e30498ffa72e99d98161fd8ffa891662)

- **作者**: zzh
- **时间**: 2026-12-19T06:41:33Z
- **提交信息**: [Bugfix] Let Lance sample a fresh seed for each unseeded request (#12595)

Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: NingLee <ning.lee@outlook.com>

### [2062e01](https://github.com/vllm-project/vllm-omni/commit/2062e01369105be506383b952608a638ccc23dd0)

- **作者**: Inesh Reddy Chappidi
- **时间**: 2026-12-19T06:17:33Z
- **提交信息**: [Bugfix] Free cached memory before allocating the Ulysses symmetric workspace (#11890)

Signed-off-by: Inesh Reddy <ineshreddy249@gmail.com>
Co-authored-by: dengyunyang <584797741@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [6ca06f2](https://github.com/vllm-project/vllm-omni/commit/6ca06f24c88e05ef55718f2d7407e31c7fbc8f04)

- **作者**: biuxs
- **时间**: 2026-12-19T02:54:00Z
- **提交信息**: [Bugfix] Return latent outputs from Qwen-Image-Layered (#11817)

Signed-off-by: biuxs <595711149@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [0512507](https://github.com/vllm-project/vllm-omni/commit/051250786940060c9380487fb9bfcb8ee6ad1d90)

- **作者**: zzh
- **时间**: 2026-12-19T02:51:39Z
- **提交信息**: [Bugfix][Diffusion] Scope VAE feature cache indices to each forward call (#12512)

Signed-off-by: Zhiheng Zhang <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: dengyunyang <14822271+Bounty-hunter@users.noreply.github.com>

### [21e847b](https://github.com/vllm-project/vllm-omni/commit/21e847b75a8c1ec4969920f6e0d20e495b93270d)

- **作者**: lm10-arg
- **时间**: 2026-12-19T01:44:28Z
- **提交信息**: [CI/Build][ROCm] Give the BAGEL multi-replica weekly case cold-load startup headroom (#12594)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [f279fb7](https://github.com/vllm-project/vllm-omni/commit/f279fb73fbbc2dbb702aafb8437522e873ce59ff)

- **作者**: lm10-arg
- **时间**: 2026-12-19T01:34:04Z
- **提交信息**: [Bug][CI/Build] Pin the LTX audio VAE conv solver for the official-vs-Omni check on ROCm (#12575)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [494ea7c](https://github.com/vllm-project/vllm-omni/commit/494ea7ca862da27a3d404afb32a010392419a468)

- **作者**: lm10-arg
- **时间**: 2026-12-19T01:08:50Z
- **提交信息**: [CI/Build][ROCm] Restore the AITER MHA module in the Pause-Keep READY step (#12576)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

---
