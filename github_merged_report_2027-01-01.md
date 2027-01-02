# GitHub Stars 合并报告 - 2027-01-01

**合并日期**: 2027-01-02
**监控日期**: 2027-01-01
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


**报告日期**: 2027-01-02
**监控日期**: 2027-01-01
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2366
- **最后更新**: 2027-01-01T17:17:12Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2027-01-02
**监控日期**: 2027-01-01
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3137
- **最后更新**: 2026-12-31T08:58:48Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2027-01-02
**监控日期**: 2027-01-01
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35226
- **最后更新**: 2027-01-02T01:26:18Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: dg845

## AI分析总结

## 1. 主要更新类型
**重构（核心）**，附带轻微的行为变更与测试新增。该提交统一了离散（token 空间）扩散的调度器契约，属于架构层面的规范化改造，而非新功能或 Bug 修复。

## 2. 关键变更点及与项目方向的关系
- 引入统一的 `DiscreteSchedulerOutput`，取代各调度器私有的输出类型，使 `prev_sample`、`pred_original_sample`、`sampled_probs`、`committed_mask` 等字段标准化。
- 所有离散调度器共享同一时间步网格、`step_index`/`begin_index` 记账机制，以及 `step(model_output, timestep, sample)` 的固定参数顺序，从而可用同一段去噪循环驱动任意调度器。
- 采样超参（temperature、top-k、top-p、阈值）从 pipeline 的 `__call__` 迁移到调度器配置中，旧参数标记为 1.0.0 弃用但暂仍生效。
- 将 `BlockRefinementScheduler` 中的均匀腐蚀过程拆分为独立的 `UniformRefinementScheduler`，供 `DiffusionGemmaPipeline` 使用。
- 移除基于 `inspect.signature` 的动态分发，改为显式去噪循环。
- 新增 `tests/schedulers/test_discrete_scheduler_contract.py`，以参数化方式对所有离散调度器执行契约测试。

这些改动与项目方向高度一致：diffusers 追求统一的 Scheduler/Pipeline 抽象（与连续扩散的 `SchedulerMixin` 对齐），让新增模型只需添加调度器即可复用既有管线。

## 3. 影响与潜在意义
- 显著提升离散扩散组件的可组合性与可复用性：调度器不再被绑定到唯一管线，第三方或新模型接入成本大幅降低。
- 统一采样超参的归属地，使配置更易持久化与复现，符合库的 `from_pretrained`/`save_pretrained` 惯例。
- 两项有意的行为变更：`sampled_probs` 一律取自未修改的去噪器分布，使置信度阈值在不同调度器与温度下含义一致；编辑逻辑也改为显式门控。这提升了语义一致性，但可能影响依赖旧语义的下游代码。
- 弃用窗口为 1.0.0，给了社区迁移时间，体现了库对向后兼容的谨慎态度。

## 4. 值得关注的技术点
- 用**参数化契约测试**而非逐个用例来保证接口一致性，是防止重构回归的有效手段，可作为其他组件重构的范本。
- 通过移除 `inspect.signature` 分发改为显式循环，牺牲了少量灵活性换取可读性、可调试性和性能。
- 输出对象字段设计覆盖了离散扩散特有的 `committed_mask`、`edited_mask`，说明抽象层充分考虑了掩码式/编辑式生成场景。
- 将行为变更（`sampled_probs` 语义）与重构合并提交，需在 release note 中明确标注。

## 5. 对项目发展的影响
README 表明 diffusers 是 Apache 2.0 许可的 HuggingFace 扩散模型库，目标是提供通用、可组合的扩散构建块。此次重构强化了"统一契约"这一长期主线，把原本零散的离散扩散实现纳入与连续扩散同等的规范化体系，降低了未来支持更多 token 空间模型（如 Gemma 系列）的边际成本。它同时向 1.0.0 的 API 稳定化迈出一步，有助于在正式大版本发布前收敛接口、减少技术债，从而让库在保持灵活的同时具备更可靠的向后兼容承诺，推动项目走向成熟期。

## 详细提交记录

### [360dfa0](https://github.com/huggingface/diffusers/commit/360dfa0a2bbb7407fe7aaa6a7c4d9df50d8e7a1a)

- **作者**: dg845
- **时间**: 2027-01-01T00:15:29Z
- **提交信息**: Refactor Discrete Diffusion Pipelines and Schedulers to use Common Conventions (#14741)

* Refactor discrete diffusion schedulers around a shared contract

Discrete (token-space) diffusion had grown three schedulers with three
different step signatures, three different return types, and pipelines that
reached into scheduler internals or dispatched on `inspect.signature`. That
made a scheduler unusable outside the one pipeline it shipped with.

This gives them one contract, so that a single denoising loop drives any of
them and a new discrete model only has to add a scheduler:

    scheduler.set_timesteps(num_inference_steps, device=device)
    for t in scheduler.timesteps:
        sample = scheduler.step(logits, t, sample).prev_sample

- Add `DiscreteSchedulerOutput` in `scheduling_utils`, replacing the
  per-scheduler `DiscreteDDIMSchedulerOutput` / `EntropyBoundSchedulerOutput`.
  It carries `prev_sample`, `pred_original_sample`, `sampled_probs`,
  `pred_logits`, `committed_mask` and the optional `edited_mask`.
- Give every discrete scheduler the same timestep grid, `step_index` /
  `begin_index` bookkeeping, and `step(model_output, timestep, sample)` order.
- Move sampling knobs (temperature, top-k, top-p, thresholds) out of pipeline
  `__call__` and into the scheduler config, where they belong; the pipeline
  arguments are deprecated for 1.0.0 and still honored meanwhile.
- Split the uniform-corruption process out of `BlockRefinementScheduler` into
  `UniformRefinementScheduler`, which is what `DiffusionGemmaPipeline` uses.
- Drop the `inspect.signature` dispatch from both pipelines and make the
  denoising loops explicit.
- Add `tests/schedulers/test_discrete_scheduler_contract.py`, which
  parameterizes the contract over every discrete scheduler.

Two intended behavior changes: `sampled_probs` is now always taken from the
unmodified denoiser distribution (so a confidence threshold means the same
thing across schedulers and temperatures), and editing is gated on
`editing_threshold` being set rather than on the pipeline's arguments.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

* Fix EntropyBound final step commit and discrete scheduler edge cases

* Fix LLaDA2 scheduler config restore and legacy DiffusionGemma scheduler loading

* Refactor discrete schedulers to use explicit step indices and pipeline-controlled sampling

* Apply repository docstring formatting

* Clarify discrete scheduler APIs and sampling examples

* Respect sampling devices and restore per-block masking in LLaDA2 examples

* Apply suggestion from @yiyixuxu

Co-authored-by: YiYi Xu <yixu310@gmail.com>

* Apply suggestion from @yiyixuxu

Co-authored-by: YiYi Xu <yixu310@gmail.com>

* Simplify LLaDA2 callback handling to keep existing tensor key names

* Keep minimal_topk in LLaDA2Pipeline without deprecation

* Inline _update_finished and drop UniformRefinementScheduler from LLaDA2Pipeline

* Inline _resolve_transfer and move sampling helpers into pipelines

* Remove DiscreteSchedulerMixin and expose EntropyBoundScheduler.temperatures

* Deprecate sampling_method in LLaDA2Pipeline in favor of temperature

* Use noise-level timesteps and flatten DiscreteDDIM corrector schedule

* Use prepare_extra_step_kwargs and flat denoising loop in discrete pipelines

* Update discrete diffusion docs and sample_llada2 example to match current API

* Update discrete diffusion docstrings and pass step_index=0 in test

---------

Co-authored-by: Claude Opus 5 (1M context) <noreply@anthropic.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>
Co-authored-by: Kashif Rasul <kashif.rasul@gmail.com>
Co-authored-by: YiYi Xu <yixu310@gmail.com>

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2027-01-02
**监控日期**: 2027-01-01
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40382
- **最后更新**: 2027-01-02T02:37:59Z

## 提交统计

- **昨日提交总数**: 81
- **提交者数量**: 41
- **主要提交者**: albert, Mick, zijiexia

## AI分析总结

# SGLang 昨日提交分析总结

## 1. 主要更新类型

昨日共 81 个提交，以**性能优化**为最大类，覆盖扩散模型与硬件特定内核调优；**Bug 修复**次之，涉及入口脚本、各模型后端与边界条件；其余为**功能新增、CI 基础设施、测试、文档与重构**。其中 AMD 相关条目超过 20 条，是当日最大单一主题。

## 2. 关键变更点与项目方向的关系

- **扩散模型推理全面提速**：围绕 Qwen-Image、MAGI-2、Anima、Wan 等模型，启用 Hopper FA3、CUDA Graph、BCG 位精确融合、NVLink 专家并行、分页 GEMM，以及 SP 序列分片、FSDP-over-SP×TP 正交并行、CFG→SP 折叠、3D QK-Norm+RoPE 融合 kernel 等，表明项目正将分布式调度能力系统性迁移到生成式模型，把扩散/多模态生成提升为与 LLM 推理并列的一等公民。
- **多硬件生态持续扩张**：AMD 上新增 DeepSeek-V4.1-Flash、Muse Spark MXFP4、Qwen3.8 等 1P1D 分离式配方，修复 gfx942/gfx1250 镜像与 AITER 内核构建；NVIDIA 覆盖 SM90/SM10x/SM103 子块注意力与 ragged KV tile 边缘情况；华为 Ascend A2 NPU 亦有更新。
- **分离式推理（PD disaggregation）健壮性提升**：调度器死亡时入口非零退出、失败 decode 传输延迟释放逻辑抽取、基准缓存刷新时序修复，增强生产部署可靠性。
- **量化生态深化**：Bailing V3 混合 FP8/MXFP4 全链路支持（从 runner 自动选择、CUTLASS 路由到 32 通道对齐 TP 分区）、Humming W4A8 自动选择、MXFP4 稀疏 decode、CSA 稀疏配置，体现对新型混合精度 checkpoint 的快速适配。
- **调度与内存精细化**：LPM 等待队列前缀匹配可配置、驻留规划器新增快照卸载前沿与重叠评分、专家缓存适配主机页大小。

## 3. 对项目的影响与潜在意义

- **降低多硬件部署门槛**：大量 CI 配方与 cookbook 文档持续更新，使用户可在 AMD 数据中心卡、NVIDIA 新架构及 NPU 上开箱部署最新模型，扩大生态覆盖面并保证配置可复现。
- **投机解码稳定性与性能双提升**：回收死 Triton graph buffer、限制默认 max_running_requests，减少长运行内存泄漏；Ling-3.3-flash H200 基准显示 MXFP4+Humming W4A8 带来 17.9%~33.5% 吞吐提升，DSpark 投机下最高达 107%，增强生产说服力。
- **工程质量加固**：入口与基准测试可靠性修复提升自动化流水线信号可信度，间接加快迭代速度。

## 4. 值得关注的技术点

- **位精确（bit-exact）融合策略**：在启用 FA3/BCG 优化同时强调数值等价，性能与正确性并重。
- **底层内核正确性深度把控**：Helion KDA 对角块在陡峭门控下的精确性修复、Blackwell mbarrier acquire 修复、Hicache 零长度 kernel 跳过等防御性修复。
- **AI 辅助开发痕迹明显**：多个提交的 Co-authored-by 包含 Claude、Grok Build 等，反映 AI 代理已深度参与开发流程。
- **可扩展特性**：snapshot-offload 驻留规划、可配置 LPM 前缀匹配，为后续调优预留空间。

## 5. 对项目整体发展的意义

SGLang 正沿三条主线演进：**扩散模型等多模态生成的性能突破**、**AMD/NVIDIA/NPU 多硬件后端的生产级成熟**、**分离式推理部署的可靠性加固**。昨日更新在广度（新硬件、新模型、新量化格式）与深度（并行策略、kernel 融合、内存安全）上同时推进，与 README 所述 "Fast inference for LLMs and multimodal models" 的目标高度一致，为其在混合精度大模型与生成式视觉模型生产部署中的竞争力奠定坚实基础。

## 详细提交记录

### [139fc50](https://github.com/sgl-project/sglang/commit/139fc500f8fe11ef40c0a19b97292aa991e479f1)

- **作者**: metamergebot
- **时间**: 2027-01-01T23:41:05Z
- **提交信息**: [Fix] entrypoints: Exit non-zero when a scheduler dies while the launcher waits (#63416)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: jihuiyang <jihuiyang@users.noreply.github.com>

### [169e0eb](https://github.com/sgl-project/sglang/commit/169e0eb164f20854389e8ea3546b62887a92d382)

- **作者**: metamergebot
- **时间**: 2027-01-01T23:40:57Z
- **提交信息**: [Fix] benchmark: Let server_batch wait for the engine to go idle before flushing the cache (#63869)

Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>

### [664350e](https://github.com/sgl-project/sglang/commit/664350eeef796248a27e48e214871cf06b0b87c1)

- **作者**: metamergebot
- **时间**: 2027-01-01T23:40:52Z
- **提交信息**: [Refactor] disaggregation: Extract the deferred-release decision for failed decode transfers (#63561)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: 842974287 <842974287@users.noreply.github.com>

### [e24c26f](https://github.com/sgl-project/sglang/commit/e24c26f428eb734857d062c0c17585e7031397b2)

- **作者**: Yu-Yun Chang
- **时间**: 2027-01-01T23:09:19Z
- **提交信息**: [Fix] [AMD] mla: Support non-DSA and DCP-replicated monokernel handoffs (#63218)

### [ed4b1b0](https://github.com/sgl-project/sglang/commit/ed4b1b0f04ed72c32ba48faaa0ad51e26e939b8a)

- **作者**: Michael
- **时间**: 2027-01-01T23:07:24Z
- **提交信息**: [CI] [AMD] miles: Keep /root/models and /root/datasets on /sgl-data (#49578)

### [6f4c581](https://github.com/sgl-project/sglang/commit/6f4c5817754e2fec045f3a469f4373669138e450)

- **作者**: Bingxu Chen
- **时间**: 2027-01-01T23:03:56Z
- **提交信息**: [CI] [AMD] aiter: Pre-build AITER JIT kernels after a forced AITER rebuild (#34586)

### [67ca0a7](https://github.com/sgl-project/sglang/commit/67ca0a75c9b9ecdf4d5c13d109115f55c6701be9)

- **作者**: dorado269
- **时间**: 2027-01-01T23:01:56Z
- **提交信息**: [Doc] [AMD] cookbook: Add DeepSeek-V4.1-Flash release PD on MI355X (#54695)

Co-authored-by: HaiShaw <hixiao@gmail.com>

### [3554034](https://github.com/sgl-project/sglang/commit/355403410e554f4c06c0abe0b748a17ec1ebc6d2)

- **作者**: Zhaoyi Li
- **时间**: 2027-01-01T23:00:12Z
- **提交信息**: [CI] [AMD] DI: 10.5/N Add DeepSeek-R1-0528 FP8 HiCache 1P1D nightly recipe (#36236)

### [c642561](https://github.com/sgl-project/sglang/commit/c6425616b3af6098272e165c2b05bbd5842e272d)

- **作者**: em-dreyer
- **时间**: 2027-01-01T22:00:55Z
- **提交信息**: [CI] diffusion: Default unit tests to two OpenMP threads (#59486)

### [ace039d](https://github.com/sgl-project/sglang/commit/ace039df4c5dbd2945312b202c8d5ea41d6e2264)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T21:27:05Z
- **提交信息**: [Perf] diffusion: Keep Qwen-Image FA3 in one Hopper graph and batch timestep modulation (#61617)

Signed-off-by: BBuf <1182563586@qq.com>

### [617aa63](https://github.com/sgl-project/sglang/commit/617aa6367cd091644a6acee74c774508e29646ed)

- **作者**: Michael
- **时间**: 2027-01-01T20:41:28Z
- **提交信息**: [CI] [AMD] nightly-disagg: Add a basic Muse Spark MXFP4 1P1D test to the MI355X disaggregation nightly (#51405)

Co-authored-by: HaiShaw <hixiao@gmail.com>

### [a9df6c5](https://github.com/sgl-project/sglang/commit/a9df6c50db348d5564cda63d2ec51cfb296c83e7)

- **作者**: Michael
- **时间**: 2027-01-01T20:39:35Z
- **提交信息**: [CI] [AMD] test: Drop internal dashboard references from GLM-5.3 test docstrings (#59186)

Co-authored-by: HaiShaw <hixiao@gmail.com>

### [ca96d88](https://github.com/sgl-project/sglang/commit/ca96d88bc889863cdb6f5fb4c766d3008fe0671a)

- **作者**: Bingxu Chen
- **时间**: 2027-01-01T20:38:07Z
- **提交信息**: [Test] [AMD] ci: Make the AMD suites run or skip correctly on gfx1250 (#62300)

### [c4fa5ab](https://github.com/sgl-project/sglang/commit/c4fa5abb817d5ffc5ad1b5eec52ed05fc1483c8f)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T20:26:38Z
- **提交信息**: [Perf] diffusion: enable Hopper FA3 BCG, bit-exact QKV norm+RoPE+pack, and SP>=2 packed QKV A2A for Nomas (#61808)

Signed-off-by: BBuf <1182563586@qq.com>

### [6e3d27b](https://github.com/sgl-project/sglang/commit/6e3d27b1ddb1dcc17c31452563088231b30d7a73)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T19:28:18Z
- **提交信息**: [Perf] diffusion/qwen-image-layered: Hopper SM90 FA3 multimodal caption CUDA graph decode (#61655)

Signed-off-by: BBuf <1182563586@qq.com>

### [551bbef](https://github.com/sgl-project/sglang/commit/551bbef5622400436266d8a547841008879eebc6)

- **作者**: Mick
- **时间**: 2027-01-01T18:38:23Z
- **提交信息**: [Feat] diffusion: Add snapshot-offload frontier and overlap scoring to residency planner (#63789)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [f1a68ec](https://github.com/sgl-project/sglang/commit/f1a68ec7ddaf2b59bdff09340f4a5261ef6cda8d)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T18:18:15Z
- **提交信息**: [Perf] diffusion: Skip temporal caches in single-frame tiled Anima and Qwen VAE decoding (#61576)

Signed-off-by: BBuf <1182563586@qq.com>

### [840f253](https://github.com/sgl-project/sglang/commit/840f25387ccf6702bd768ec6b4d1e2bb9d5c9652)

- **作者**: Chen Cheng
- **时间**: 2027-01-01T18:01:11Z
- **提交信息**: [Fix] minimax: Let the M3.1 DSpark draft load with dummy and sharded_state weights (#58656)

### [71bc6e3](https://github.com/sgl-project/sglang/commit/71bc6e346ec7cd3418ca70c17edb88d6cddd98d1)

- **作者**: desmond-intel
- **时间**: 2027-01-01T18:01:00Z
- **提交信息**: [Fix] hunyuan: Restore q/k shape after per-head qk_norm (#41160)

### [410c106](https://github.com/sgl-project/sglang/commit/410c106cac8cca551e60d05d2bd0706c83d7fd5e)

- **作者**: Audrey Mao
- **时间**: 2027-01-01T18:00:49Z
- **提交信息**: [Fix] test: Propagate deterministic prefix logprob failures (#48744)

Co-authored-by: Audrey Mao <23287116+mynotwo@users.noreply.github.com>

### [cfd06d9](https://github.com/sgl-project/sglang/commit/cfd06d93bfb9a1445ac811b571ca9893134fc563)

- **作者**: Asaf Gardin
- **时间**: 2027-01-01T18:00:38Z
- **提交信息**: [Fix] qwen3.5: Honor --speculative-token-map in tied MTP drafts (#57719)

### [2de7452](https://github.com/sgl-project/sglang/commit/2de7452556312429bb3973f2538ac1f4255d54da)

- **作者**: em-dreyer
- **时间**: 2027-01-01T18:00:05Z
- **提交信息**: [CI] vlm: Cache image fixtures for VLM input and Nemotron 3.5 rerank tests (#62598)

### [81eea3b](https://github.com/sgl-project/sglang/commit/81eea3b415f87b40bda1f61b64c00750ab8e2b72)

- **作者**: Leizhen Zhang
- **时间**: 2027-01-01T17:52:36Z
- **提交信息**: [Fix] rust-server: Reject whitespace inside a stop_regex repeat count (#46346)

### [e5920dd](https://github.com/sgl-project/sglang/commit/e5920ddcb90c6a767fe4e6920234573154deaf67)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T17:47:36Z
- **提交信息**: [Perf] diffusion: optimize Hy-Nomas 8B PixelUMM VAE with bit-exact RMSNorm/MRoPE and paged FA3 on SM90 (#61821)

Signed-off-by: BBuf <1182563586@qq.com>

### [76baff3](https://github.com/sgl-project/sglang/commit/76baff3ad4ced427d946199f1e9eda4fc69051a1)

- **作者**: WenhaoZhang
- **时间**: 2027-01-01T16:42:23Z
- **提交信息**: [Perf] diffusion: Accelerate MAGI-2 refiner attention with paged FA4 on B300 (#63853)

### [5f8e3c2](https://github.com/sgl-project/sglang/commit/5f8e3c2141333730b143fb0b43f2c6d200d41e74)

- **作者**: LIU PING
- **时间**: 2027-01-01T16:31:49Z
- **提交信息**: [Fix] diffusion/platforms: Use logger.warning in is_full_nvlink fallback (#63776)

### [43b427a](https://github.com/sgl-project/sglang/commit/43b427a21ce74caacdd15fbb10d7f5b75522a863)

- **作者**: LIU PING
- **时间**: 2027-01-01T16:26:30Z
- **提交信息**: [Fix] models: Fix reversed add_prefix arguments in Step3-VL and Kimi-K2.5 (#63775)

### [0c95cd7](https://github.com/sgl-project/sglang/commit/0c95cd701be2dad6f39dfa0e2ee54909b2622287)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T16:23:22Z
- **提交信息**: [Perf] diffusion/anima: Enable SM100+ BCG bit-exact fusions, cross-block resnorm, and modular checkpoint residency (#61566)

Signed-off-by: BBuf <1182563586@qq.com>

### [9c23eaf](https://github.com/sgl-project/sglang/commit/9c23eafd6e4e0921dce64ff0c6f64933ef53e8fb)

- **作者**: albert
- **时间**: 2027-01-01T16:20:39Z
- **提交信息**: [Test] paged-experts: Size expert cache test rows for the host page size (#63843)

### [b85842a](https://github.com/sgl-project/sglang/commit/b85842a8d6cfa78f787247c4383f7327ca56412c)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T16:16:31Z
- **提交信息**: [Perf] diffusion/magi2: Direct NVLink EP2/4/8, MoE workspace reuse, asymmetric Split-KV, and Blackwell Refiner/VAE fast paths (#63622)

### [fdcc10c](https://github.com/sgl-project/sglang/commit/fdcc10c123002d529252840d190e0f2f3b0f255a)

- **作者**: Ilyas Mallah
- **时间**: 2027-01-01T12:46:01Z
- **提交信息**: [Perf] gpt-oss: Default to FA4 attention on SM120 for BF16 KV caches (#54203)

### [56376b2](https://github.com/sgl-project/sglang/commit/56376b2421aec003dc08754f1247837916a5b5fb)

- **作者**: Jermaine Hua
- **时间**: 2027-01-01T12:44:18Z
- **提交信息**: [Perf] diffusion: Avoid unused full-sequence logits in image edit encoders (#63819)

### [3cc4792](https://github.com/sgl-project/sglang/commit/3cc47920c5a418356ebf00e3741bbe9c89c1aab4)

- **作者**: Shuwen Wang
- **时间**: 2027-01-01T12:34:11Z
- **提交信息**: [Fix] hisparse: Guard speculative verify and commit hooks on spec_swap.enabled (#63609)

### [99ea7bf](https://github.com/sgl-project/sglang/commit/99ea7bf2a3cd48868074849d74173d0b2d3d611b)

- **作者**: Chaitya Shah
- **时间**: 2027-01-01T12:27:24Z
- **提交信息**: [Test] [Apple] mlx: Set execution_config in the runner contract test (#63749)

Co-authored-by: Chaitya Shah <shah.cha@northeastern.edu>

### [0a246ba](https://github.com/sgl-project/sglang/commit/0a246baf2258ac3a85a004185ec3d835070d76ce)

- **作者**: amazing
- **时间**: 2027-01-01T12:27:19Z
- **提交信息**: [Fix] attention: Keep Helion KDA diagonal blocks exact under steep unbounded gates (#62387)

Signed-off-by: amazingljd <167693391+amazingljd@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [27a2149](https://github.com/sgl-project/sglang/commit/27a214997db027b0e67fb51375c41d86aec29186)

- **作者**: xuebwang
- **时间**: 2027-01-01T12:27:14Z
- **提交信息**: [Fix] MoE: Map per-rank fused shared slots in the standard dispatcher (#63533)

### [5f63577](https://github.com/sgl-project/sglang/commit/5f6357761978a7f360e9be156cd1b360c320dfec)

- **作者**: Butterfingrz
- **时间**: 2027-01-01T11:56:45Z
- **提交信息**: [Fix] diffusion: Fix FP8 Ulysses exchange entry, step_precision gating, and kernel guardrails (#55917)

Signed-off-by: 13524387014@163.com
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b185d99](https://github.com/sgl-project/sglang/commit/b185d99da8d4276411df32a449c740fb9af422ea)

- **作者**: Mick
- **时间**: 2027-01-01T11:45:50Z
- **提交信息**: [Doc] cookbook: Fix diffusion picker mode label and omit redundant default flags (#63731)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [972a1b3](https://github.com/sgl-project/sglang/commit/972a1b357ef1bdbc249a86551bbf1c505c447f42)

- **作者**: Mick
- **时间**: 2027-01-01T11:44:54Z
- **提交信息**: [Feat] diffusion/magi2: Resolve HF checkpoints and companion codecs automatically (#63736)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [ba08c1f](https://github.com/sgl-project/sglang/commit/ba08c1f99c257da4010daf1f7dbfacb942fed2ff)

- **作者**: David Xu
- **时间**: 2027-01-01T09:36:13Z
- **提交信息**: [Perf] inkling2: Pass the relative bias as rel_bias with an MXFP8 KV cache (#63369)

Co-authored-by: b8zhong <184021590+b8zhong@users.noreply.github.com>

### [fe23787](https://github.com/sgl-project/sglang/commit/fe237874a94cdd8635a6b12407dbcc7c5e6bd03e)

- **作者**: Tuan Nguyen Gia
- **时间**: 2027-01-01T08:59:30Z
- **提交信息**: [Fix] [AMD] docker: Install triton_kernels in the gfx942 ROCm 10 image (#60565)

Co-authored-by: tuan.nguyengia@amd.com <tuan.nguyengia@amd.com@tus1-p15-g43.tus.tensorwave.lan>

### [72c253c](https://github.com/sgl-project/sglang/commit/72c253c3c1ac1f0dbcddba04028d11fc66bcf8fb)

- **作者**: billishyahao
- **时间**: 2027-01-01T08:43:41Z
- **提交信息**: [Perf] scheduler: make the LPM waiting queue prefix match configurable (#51281)

Co-authored-by: HaiShaw <hixiao@gmail.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [b5a699c](https://github.com/sgl-project/sglang/commit/b5a699c864beb9abacad4a8d79a7ccd8a718ef59)

- **作者**: vorapolsiloai
- **时间**: 2027-01-01T08:36:28Z
- **提交信息**: [Fix] benchmark: Keep the image placeholder token out of random image prompts for processor-less checkpoints (#49605)

### [d701c8d](https://github.com/sgl-project/sglang/commit/d701c8d986b9ae9981e9c55534a82df1302777ce)

- **作者**: vorapolsiloai
- **时间**: 2027-01-01T08:25:33Z
- **提交信息**: [Perf] [AMD] qwen3_5: One wavefront per head and an in-place gate for the fused Q/K norm + RoPE + gate kernel (#47779)

Co-authored-by: Hung <Emmanuel0612@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [26dd8fd](https://github.com/sgl-project/sglang/commit/26dd8fdef3a45cc12e2984f0f8de3bf0959ab764)

- **作者**: Mick
- **时间**: 2027-01-01T08:22:47Z
- **提交信息**: [Perf] diffusion: Add SM120 CuTe-DSL persistent BF16 GEMM and Linear+GELU for Wan (#63734)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [25062e7](https://github.com/sgl-project/sglang/commit/25062e73d97d2350621d4ed3a4e074312ee0cb01)

- **作者**: vorapolsiloai
- **时间**: 2027-01-01T08:22:12Z
- **提交信息**: [Doc] [AMD] cookbook: Add an MI355X MXFP4 recipe for Qwen3.8-27B (#44728)

### [85be2c6](https://github.com/sgl-project/sglang/commit/85be2c67090cd0df44740e0386bcb384992a7bf0)

- **作者**: Yihong Wang
- **时间**: 2027-01-01T08:05:54Z
- **提交信息**: [Fix] rotary: Refresh FoPE cache after direct weight updates (#63777)

### [43088e3](https://github.com/sgl-project/sglang/commit/43088e3b81d9d26fc2d8c18344574853b62f6731)

- **作者**: Chunan Zeng
- **时间**: 2027-01-01T08:05:06Z
- **提交信息**: [Perf] diffusion: Use a half-spectrum inverse FFT for progressive resolution (#63582)

### [6ddfb56](https://github.com/sgl-project/sglang/commit/6ddfb568dc2c0cdf33ec02995d9fd661ac671fa5)

- **作者**: Chunan Zeng
- **时间**: 2027-01-01T08:04:56Z
- **提交信息**: [Fix] gguf: Support FakeTensor tracing of linear and MoE operators (#63594)

### [806c37e](https://github.com/sgl-project/sglang/commit/806c37e25a0116730809cda8d5c121a0f3ad0c4c)

- **作者**: zijiexia
- **时间**: 2027-01-01T08:04:46Z
- **提交信息**: [Perf] [NVIDIA] gemm: Add SM90 small-M W8A8 block-32 FP8 GEMV and enable K=5120 in block-128 GEMV (#63350)

### [fe06b2e](https://github.com/sgl-project/sglang/commit/fe06b2ec58dc49e69aaa55957bbf05e7e83be788)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T08:01:19Z
- **提交信息**: [Refactor] kernels: Remove unused mxfp8_quant_dual kernel (#63798)

### [e165db6](https://github.com/sgl-project/sglang/commit/e165db6b3f0740625637b5a253cc0f2bc5c1cba8)

- **作者**: Chunan Zeng
- **时间**: 2027-01-01T07:59:20Z
- **提交信息**: [Perf] [NVIDIA] sampling: Split wide CUDA verify rows and fuse shard argmax (#63602)

### [bcbdf8b](https://github.com/sgl-project/sglang/commit/bcbdf8bcb9a06fab2cb23827d53b142f24ba5bbd)

- **作者**: ZHENNING LIU
- **时间**: 2027-01-01T07:57:36Z
- **提交信息**: [Fix] diffusion: Call is_pinned() when parking and restoring layerwise offload weights (#62704)

### [39bb1ac](https://github.com/sgl-project/sglang/commit/39bb1ac0f5b1913081d27a2d7933e8956ef0ec52)

- **作者**: xsh123123
- **时间**: 2027-01-01T07:54:37Z
- **提交信息**: [Perf] paged-experts: Use HC-aware pre-copy for Qwen4 single-row decode (#59402)

### [8750c53](https://github.com/sgl-project/sglang/commit/8750c536915154e8a2543ef097d935b0324594d0)

- **作者**: James Zhao
- **时间**: 2027-01-01T07:53:35Z
- **提交信息**: [Perf] [NVIDIA] qwen4: Run the SM120 small-batch kernels for up to 16 rows (#62891)

### [a2fc9f6](https://github.com/sgl-project/sglang/commit/a2fc9f635bfd3a8aaf2bd2d68ea013564baf0d58)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T07:53:28Z
- **提交信息**: [Fix] [NVIDIA] gemm: Use cluster-scope mbarrier acquire in blackwell_fp8_block_gemv (#63677)

### [c6f4f04](https://github.com/sgl-project/sglang/commit/c6f4f044f130381ebe8a95df9d7abccc298555bb)

- **作者**: Opher Lieber
- **时间**: 2027-01-01T07:51:51Z
- **提交信息**: [Fix] lora: Exclude DSA indexer modules from auto-detected targets (#59510)

Co-authored-by: Yanbin Jiang <jybsuper@gmail.com>

### [b4e689e](https://github.com/sgl-project/sglang/commit/b4e689e361da93202702e2e100804db8b5af0ab2)

- **作者**: zijie
- **时间**: 2027-01-01T07:51:17Z
- **提交信息**: [Perf] [AMD] dflash: Increase split-KV occupancy and parallelize stage-2 combine for long-window draft SWA (#58863)

Co-authored-by: Zijie Chen <300606707+zijiecode@users.noreply.github.com>
Co-authored-by: Thomas Wang <thomawan@amd.com>
Co-authored-by: HaiShaw <hixiao@gmail.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [d19b732](https://github.com/sgl-project/sglang/commit/d19b732711607cf0479c96e89a977703f8a7a42b)

- **作者**: vorapolsiloai
- **时间**: 2027-01-01T07:43:30Z
- **提交信息**: [Perf] [AMD] inkling2: Add opt-in BF16 expert-parallel combine (#58964)

Signed-off-by: sahirema <santosh.hiremath@amd.com>
Signed-off-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: sahirema <santosh.hiremath@amd.com>
Co-authored-by: Nico Holmberg <Nico.Holmberg@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [73ddb20](https://github.com/sgl-project/sglang/commit/73ddb20b0b255cd8504c2773c4ea830c7e6e5c65)

- **作者**: vorapolsiloai
- **时间**: 2027-01-01T07:40:31Z
- **提交信息**: [Perf] [AMD] inkling2: Tune the 1024-row fused MoE rows at block_m 64 on gfx950 (#60162)

Co-authored-by: HaiShaw <hixiao@gmail.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [5cbb67d](https://github.com/sgl-project/sglang/commit/5cbb67d2e51204e8477a1342b409a103d9e86326)

- **作者**: vorapolsiloai
- **时间**: 2027-01-01T07:30:18Z
- **提交信息**: [Perf] [AMD] inkling2: Tune the 512-token gfx950 MoE table entries (#58965)

### [e7b429b](https://github.com/sgl-project/sglang/commit/e7b429b2fbb9f8073becee18d9bcc3ac04f8946f)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T07:03:49Z
- **提交信息**: [Fix] [NVIDIA] diffusion: Enable SM103 SubBlock attention and handle ragged KV tiles safely (#61740)

Signed-off-by: BBuf <1182563586@qq.com>

### [ca0a11b](https://github.com/sgl-project/sglang/commit/ca0a11b986558268b9de1c47a43e243f98b7e969)

- **作者**: Bingxu Chen
- **时间**: 2027-01-01T06:39:23Z
- **提交信息**: [Fix] [AMD] attention: Decode DeepSeek-V4 with the Triton kernel on gfx1250 (#62299)

Co-authored-by: HAI <hixiao@gmail.com>

### [5f6fe1c](https://github.com/sgl-project/sglang/commit/5f6fe1cf419365ce0dd58fd2263beaea0b0c4d11)

- **作者**: Stanley Winata
- **时间**: 2027-01-01T06:21:51Z
- **提交信息**: [Perf] [AMD] qsa: Run FP8 sparse decode on a gfx950 Gluon kernel (#63040)

Signed-off-by: Stanley Winata <68087699+raikonenfnu@users.noreply.github.com>
Co-authored-by: jacky.cheng <yichiche@amd.com>
Co-authored-by: chuyeh <298092489+chuyeh@users.noreply.github.com>

### [91f07da](https://github.com/sgl-project/sglang/commit/91f07da244874a8eefcf7947ddc65c8d79d84e02)

- **作者**: Mick
- **时间**: 2027-01-01T06:07:21Z
- **提交信息**: [Fix] speculative: Reclaim dead Triton graph buffers and bound default max_running_requests (#63432)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [5ec301c](https://github.com/sgl-project/sglang/commit/5ec301c50dabaea1e3f8e0af0a9e375b3676c330)

- **作者**: Shuwen Wang
- **时间**: 2027-01-01T05:33:20Z
- **提交信息**: [Fix] hicache: Skip zero-length kvcacheio kernel launches (#63608)

### [1fac03e](https://github.com/sgl-project/sglang/commit/1fac03e1959d81da17559f92f9417d9afb7be441)

- **作者**: Jensen
- **时间**: 2027-01-01T04:55:57Z
- **提交信息**: [Perf] [NPU] deepseek-v4.1: Shard prefill indexer rows across TP on Ascend A2 (#58800)

Co-authored-by: Yuhan Liu <30294295+liuyuhanalex@users.noreply.github.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [17d6b5a](https://github.com/sgl-project/sglang/commit/17d6b5a64d0c83711915d8e2b8f70fa4854bb82b)

- **作者**: Mick
- **时间**: 2027-01-01T04:54:21Z
- **提交信息**: [Perf] diffusion/ideogram: Add SP sequence sharding and 4/8-GPU SP cookbook options (#63662)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [b123fe7](https://github.com/sgl-project/sglang/commit/b123fe77eedd27f040b5c6fc8674a23f159f4ede)

- **作者**: Xinyuan Tong
- **时间**: 2027-01-01T04:47:10Z
- **提交信息**: [Fix] quant: support Bailing V3 CSA with mixed FP8/MXFP4 and SM10x clamped CUTLASS MoE (#63559)

Support mixed FP8/MXFP4 BailingMoeV3 checkpoints with CSA (ling_sparse_config) and post-SiLU MoE clamping (gemm1_clamp_limit) under default sglang serve on Hopper (SM90) and Blackwell (SM10x):
- Preserve CSA overrides while composing automatic MXFP4 runner selection in bailing_moe_v3.py; auto-select Humming W4A8 on compatible Hopper SM90 setups when humming is installed (falling back to flashinfer_mxfp4 otherwise and keeping Blackwell on flashinfer_mxfp4).
- Route SM10x post-SiLU-clamped MXFP4 layers (gemm1_clamp_limit without gemm1_alpha) to FlashInfer CUTLASS W4A8 and normalize explicit fp8 precision on TRT-LLM MXFP4.
- Accept 32-channel-aligned TP partitions (e.g., 320 at TP4, 160 at TP8) with 128-aligned buffer pre-allocation in both FlashInfer CUTLASS and Humming MXFP4 methods.
- Enforce post-SiLU gemm1_clamp_limit in HummingRunnerCore via deep_gemm._silu_and_mul_clamp and default auto-selected Hopper MXFP4 Humming to E4M3 group-32 W4A8 without extra env vars.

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

### [abbcf57](https://github.com/sgl-project/sglang/commit/abbcf5762ee10c11da9638f923966f2fe22978ed)

- **作者**: Weiyan Lin
- **时间**: 2027-01-01T03:37:34Z
- **提交信息**: [Fix] diffusion/loader: Keep direct GPU loading from running out of memory on fp32 DiT checkpoints (#62016)

### [0b18163](https://github.com/sgl-project/sglang/commit/0b1816356201e150beb24e0b855894f23c7d8b5c)

- **作者**: Shuwen Wang
- **时间**: 2027-01-01T03:15:08Z
- **提交信息**: [Perf] cuda-graph: Run one warmup on subsequent capture shapes by default (#63068)

### [b13cdcc](https://github.com/sgl-project/sglang/commit/b13cdcc996116e24937ed7d73a30d79d1271b7c7)

- **作者**: WenhaoZhang
- **时间**: 2027-01-01T03:12:46Z
- **提交信息**: [Feat] diffusion: Add opt-in Sol-Attn2 for MAGI-2 and MiniMax-H3 on Blackwell (#63541)

Signed-off-by: niehen6174 <42087078+niehen6174@users.noreply.github.com>

### [357bac8](https://github.com/sgl-project/sglang/commit/357bac8c2649502134d6b2bc5dff2667aba37464)

- **作者**: Mick
- **时间**: 2027-01-01T02:50:19Z
- **提交信息**: [Doc] cookbook: Update diffusion cookbooks for 2D Ulysses x K/V-Gather SP (#63652)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7cb5988](https://github.com/sgl-project/sglang/commit/7cb598859cf5ee862d65ad2faf12072e9c653fb8)

- **作者**: Mick
- **时间**: 2027-01-01T02:49:59Z
- **提交信息**: [Feat] diffusion: Add shared sequence collectives, orthogonal FSDP-over-SP x TP and generalized CFG->SP folding (#63241)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [070ef07](https://github.com/sgl-project/sglang/commit/070ef07acc4d2fb23363d92f77cc004e886e1379)

- **作者**: Xinyuan Tong
- **时间**: 2027-01-01T02:13:24Z
- **提交信息**: [Doc] cookbook: update Ling-3.3-flash MXFP4 H200 benchmarks with automatic Humming W4A8 (#63690)

Update 4x H200 TP4 MXFP4 benchmarks in the Ling-3.3-flash Cookbook to the verified zero-flag / zero-env automatic Humming W4A8 results from lmsysorg/sglang:ling-3.3-flash (PR #63559):
- Standard TP4: 8/8 matched output throughput points improved (+17.9% to +33.5%; GSM8K 95.91%).
- DSpark TP4 (block_size=4, num_draft_tokens=5): 8/8 matched output throughput points improved (+0.5% to +107.2%; GSM8K 96.21%, verify-weighted AL 4.44).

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

### [5f7ea8f](https://github.com/sgl-project/sglang/commit/5f7ea8fef5ffa742cdc1cf4dbe923c8c4ec6a769)

- **作者**: kk
- **时间**: 2027-01-01T01:45:41Z
- **提交信息**: [Fix] [AMD] deepseek_v4: Serve DeepSeek-V4.1-Flash on gfx1250 (#63442)

Co-authored-by: billishyahao <bill.he@amd.com>

### [ba6e8bf](https://github.com/sgl-project/sglang/commit/ba6e8bf73d16ab9ced50b048ce0d6cf17f5dfc2a)

- **作者**: zijiexia
- **时间**: 2027-01-01T00:29:05Z
- **提交信息**: [Doc] cookbook: Add river-decider-v0 (#63713)

### [c537161](https://github.com/sgl-project/sglang/commit/c537161e872d8d8f8dd914d8848d8a0b1976e4e7)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T00:21:41Z
- **提交信息**: [Fix] kernels/quant: Follow-up fixes for #63409, #63405, #58639, and #63253 (#63681)

### [47d7e91](https://github.com/sgl-project/sglang/commit/47d7e9109ba5896b0b8f855f87d814bec32ab60a)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T00:21:36Z
- **提交信息**: [Refactor] multimodal_gen: Fix SM103 HIP guard, MAGI-2 CUDA Graph .item() sync, and hot-path checks (#63680)

### [1f83be1](https://github.com/sgl-project/sglang/commit/1f83be1985f4c9604fd56aac0ebcb447240ac7da)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T00:21:31Z
- **提交信息**: [Perf] diffusion: Fused 3D QK-Norm+RoPE CUDA kernel, BNSD GQA SDPA, and add+RMSNorm for SenseNova-U1 (#63682)

### [c34c9b0](https://github.com/sgl-project/sglang/commit/c34c9b0ad152aaefb70412ef7394f8d7a11c7c26)

- **作者**: Xiaoyu Zhang
- **时间**: 2027-01-01T00:15:24Z
- **提交信息**: [Perf] vlm/unlimited-ocr: Keep spatial crop shapes on host and directly assemble page vision features (#61047)

Signed-off-by: BBuf <1182563586@qq.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2027-01-02
**监控日期**: 2027-01-01
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1333
- **最后更新**: 2026-12-31T05:25:36Z

## 提交统计

- **昨日提交总数**: 36
- **提交者数量**: 4
- **主要提交者**: DefTruth, R0CKSTAR, youssefsf

## AI分析总结

# vipshop/cache-dit 昨日提交分析

## 1. 主要更新类型
- **功能新增**（约 12 条）：MUSA/MAGI-2 平台适配、TP2/TP4 NVFP4 通信重叠、4o6 残差缩放搜索、auto-precision 诊断与 explain 报告、glob/regex 精度计划模式等。
- **Bug 修复**（约 15 条）：多栈 finish() 原子性、量化配置严格校验、TP 重分片后过期元数据清理、PSNR 指标修正等。
- **性能优化**（约 4 条）：FP8 逐块激活量化加速、FP4 单遍生产者、offload 传输清理优化。
- **测试/CI/文档**（约 6 条）：CPU 工作流、GEMM 尾奏对齐测试、load_configs 文档修正。

## 2. 关键变更点与项目方向的关系
- **平台与架构扩展**（#1764）：加固 MUSA 后端和 MAGI-2 兼容性，体现项目在多硬件平台（CUDA/MUSA）上的可移植性承诺。
- **量化生态深化**：auto-precision 计划成为重心——新增诊断、explain 报告、冲突校验、checkpoint 快照绑定、replay 校验等，形成完整的量化计划生命周期管理。
- **分布式与通信优化**（#1772、#1758、#1769）：NVFP4 reduce-scatter/all-gather/AllReduce 重叠，直接对应 README 中"Parallelism + Quantization"的核心定位。
- **cache-v2 可靠性**（#1732）：多栈 coordinator 的原子回滚，保证并行/双栈 CFG 推理下缓存行为的确定性。

## 3. 对项目的影响和潜在意义
- **正确性保障**：配置 fail-closed（未知键报错）、量化残差差异可解释、TP 重分片元数据清理，显著降低静默错误风险，提升生产可用性。
- **性能天花板**：NVFP4 与通信重叠、FP8/FP4 量化生产者优化，直接提升 DiT 推理吞吐。
- **开发者体验**：explain 报告、glob/regex 模式、文档修正，降低量化配置门槛。
- **生态兼容**：MUSA 支持和 torchada fallback 保持，扩大硬件覆盖。

## 4. 值得关注的技术点
- **cache-v2 finish() 原子性**：通过延迟释放 `_pass_snapshot`、引入 `abort_pass(rollback_committed=True)` 实现跨栈一致回滚，并附 bit-for-bit 回归测试，是精细并发状态管理的范例。
- **NVFP4 TP 重叠**：arena 行数对齐到 128 的细节处理，体现低比特张量与 NCCL 通信的深度耦合。
- **meta 常量流式转换**（#1748）：共享 meta-candidate helper、原子写 sidecar，权衡默认行为与 opt-in 精度。
- **auto-precision provenance 管理**：checkpoint 与 tp_plan 的一致性校验链路。

## 5. 对项目发展的整体影响
结合 README 中"带缓存、并行、量化与 CPU offload 的 PyTorch 原生 DiT 推理引擎"定位，这批提交呈现两条主线：一是**把量化（尤其 auto-precision 和 NVFP4/FP8）从功能推向可运维的成熟体系**——校验、诊断、报告、checkpoint 一致性一应俱全；二是**在分布式通信与多硬件平台上持续做性能与兼容性加固**。cache-v2 修复则巩固了缓存这一差异化核心的正确性。整体上，项目正从"功能可用"向"生产级可靠 + 高性能"演进，为大规模 DiT 推理部署奠定基础。

## 详细提交记录

### [4f7adfd](https://github.com/vipshop/cache-dit/commit/4f7adfd8478a64532fb0e43c27621288eef44fe7)

- **作者**: R0CKSTAR
- **时间**: 2027-01-01T20:02:13Z
- **提交信息**: feat: harden MUSA platform and MAGI-2 compatibility (#1764)

* feat: harden cache-dit MUSA and MAGI-2 platform routing

* fix: route MAGI-2 SDPA backend through platform

* docs: clarify platform capability boundary

* fix: make MAGI-2 rotary autocast device aware

* fix: preserve torchada fallback during platform resolution

* fix: avoid eager torchada patching during cache import

* fix: keep MUSA on safe MAGI-2 mixed-dtype matmul path

* fix: keep MAGI-2 SDPA backend device scoped

* fix(musa): guard out_dtype mm by rows.is_cuda and add CI capability tests

---------

Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [8175a87](https://github.com/vipshop/cache-dit/commit/8175a8735e275804a38d27ae8930bea2af80d671)

- **作者**: ErnestW2019
- **时间**: 2027-01-01T20:01:08Z
- **提交信息**: fix(cache-v2): make multi-stack finish() atomic across sibling coordinators (#1732)

* fix(cache-v2): make multi-stack finish() atomic across sibling coordinators

In BlockDispatchInstaller._post_forward, coordinators finish() in a loop.
Each BlockCoordinator.finish() cleared its own _pass_snapshot and set
cursor.active=False immediately on completion, while installer only called
abort_pass() on exception. abort_pass() only resets CFG cadence state when
cursor.active was True and rolls back context state via _pass_snapshot.

If stack 0 finished and stack 1's finish() raised (e.g. a cache hit whose
control flow broke early so no remaining block injected the reconstructed
Mn output, or a skip-signature mismatch), stack 0 kept the failed pass's
committed step counters, cached-step history, residual buffers and
calibrator state while stack 1 rolled back. Subsequent passes then diverged
permanently: with enable_separate_cfg=True the two stacks disagreed on
is_separate_cfg_step() on every subsequent pass, applying cached residuals
and calibrator branches for the wrong CFG condition (max |out-ref| up to
5.33 over 12 clean passes in a TaylorSeer dual-stack repro).

Keep _pass_snapshot open at the end of finish() and release it in the
installer only once every stack's finish() succeeds. On exception call
abort_pass(rollback_committed=True), which also rolls back already-closed
cursors (including CFG cadence and KV commit fields captured at begin())
so every stack returns to the same pre-pass state. Normal completion and
the next begin() release the leftover snapshot without rolling back
committed work, preserving behavior for direct coordinator.finish()
callers.

Add a CPU regression test where stack 2 exits after the Fn probe on a
cache-hit pass and raises in finish(): before the fix stack 1 recorded
step 10 while stack 2 recorded 9; after the fix both roll back and all
subsequent CFG outputs match a clean reference bit-for-bit.

* fix(cache-v2): roll back geometry and skip state on sibling finish error

---------

Signed-off-by: ErnestW2019 <954712327@qq.com>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>
Co-authored-by: DefTruth <qiustudent_r@163.com>

### [2dbf489](https://github.com/vipshop/cache-dit/commit/2dbf489abf8385ef64588d6e5724a48954ce8f2a)

- **作者**: youssefsf
- **时间**: 2027-01-01T19:58:57Z
- **提交信息**: fix(caching): reject v1 early for FLUX.2 Klein KV with auto=True (#1749)

Co-authored-by: Youssef Farag <youssefas.farag@tum.de>
Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>

### [d2da12a](https://github.com/vipshop/cache-dit/commit/d2da12ac3c88af10548404a750e2ab3013694899)

- **作者**: DefTruth
- **时间**: 2027-01-01T17:18:10Z
- **提交信息**: ci: add CPU workflow for pure-Python quantization tests (#1776)

### [46de0b7](https://github.com/vipshop/cache-dit/commit/46de0b730796bb4688d739792d8ef61088de5c5e)

- **作者**: DefTruth
- **时间**: 2027-01-01T17:05:07Z
- **提交信息**: test(fp4): add GEMM epilogue parity tests and residual-add pre-screen (#1774)

* test(fp4): add GEMM epilogue parity coverage and residual-add prescreen note

* test(fp4): add discriminating gelu epilogue scale test

### [5e02cc1](https://github.com/vipshop/cache-dit/commit/5e02cc16e292cdc9a8238a8592e035254d7956ef)

- **作者**: DefTruth
- **时间**: 2027-01-01T16:51:58Z
- **提交信息**: feat(gc_tp): support TP2 NVFP4 reduce-scatter and all-gather overlap (#1772)

* feat(gc_tp): support TP2 NVFP4 reduce-scatter and all-gather overlap

* fix(gc_tp): floor nvfp4 reduce-scatter arena rows to 128

### [8553521](https://github.com/vipshop/cache-dit/commit/8553521fa420494ed3a17cbc4416815fa0202080)

- **作者**: DefTruth
- **时间**: 2027-01-01T16:42:51Z
- **提交信息**: feat(svdq): add opt-in 4o6 residual scale packing search (#1770)

### [bf3c524](https://github.com/vipshop/cache-dit/commit/bf3c5246eda38c2711178322c40aee85e1513183)

- **作者**: DefTruth
- **时间**: 2027-01-01T16:16:48Z
- **提交信息**: fix(quant): slice native FP8/NVFP4 packed buffers for TP resharding (#1769)

### [97e0414](https://github.com/vipshop/cache-dit/commit/97e0414d8bbca6a553f06ec440b04ba2ae083e4b)

- **作者**: DefTruth
- **时间**: 2027-01-01T15:55:10Z
- **提交信息**: perf(fp8): speed up per-block activation quantization producer (#1766)

### [b526fb8](https://github.com/vipshop/cache-dit/commit/b526fb8e9d81b6d216ebe4acdb8bfeb06f526e13)

- **作者**: DefTruth
- **时间**: 2027-01-01T15:16:20Z
- **提交信息**: perf(offload): reap only pending layerwise transfers (#1763)

### [39e7ecb](https://github.com/vipshop/cache-dit/commit/39e7ecba2d2380e82db5bd2d0c11ae08bf4d72b1)

- **作者**: DefTruth
- **时间**: 2027-01-01T15:14:13Z
- **提交信息**: fix(dist): warn on tp_overlap skipped quantized layers (#1761)

* fix(dist): aggregate tp_overlap skipped quantized-layer warning

* fix(dist): include zero-match groups in tp_overlap coverage warning

### [d1d21a0](https://github.com/vipshop/cache-dit/commit/d1d21a0131a20643135a43bc7111668f54a8b3b8)

- **作者**: DefTruth
- **时间**: 2027-01-01T15:11:36Z
- **提交信息**: perf(fp4): generalize single-pass NVFP4 producer and drop scale memset (#1760)

### [6acb9a4](https://github.com/vipshop/cache-dit/commit/6acb9a499fbe10f9b4143f1a95f7c3accdf2d759)

- **作者**: DefTruth
- **时间**: 2027-01-01T14:31:24Z
- **提交信息**: feat(gc_tp): enable TP4 NVFP4 AllReduce overlap (#1758)

### [2bcfa56](https://github.com/vipshop/cache-dit/commit/2bcfa56ccf9c4a8c2aa769cde2f9ade1e1567d43)

- **作者**: DefTruth
- **时间**: 2027-01-01T14:11:33Z
- **提交信息**: test(ray): fix quantize-config preflight mock and lock it in CPU CI (#1756)

### [b324c16](https://github.com/vipshop/cache-dit/commit/b324c162d376579d5726953b4fa0332c46e08504)

- **作者**: DefTruth
- **时间**: 2027-01-01T13:30:43Z
- **提交信息**: fix(cache): explain quantized residual diffs in zero-hit warnings (#1753)

### [cc7508f](https://github.com/vipshop/cache-dit/commit/cc7508f25c61675decb4a087d264f960be292a23)

- **作者**: DefTruth
- **时间**: 2027-01-01T13:27:50Z
- **提交信息**: build(metrics): declare opencv-python-headless in metrics extra (#1751)

### [339f248](https://github.com/vipshop/cache-dit/commit/339f248b795e6602848adec2d45687deb3dfbec2)

- **作者**: DefTruth
- **时间**: 2027-01-01T07:29:57Z
- **提交信息**: feat(quantization): add streaming opt-in for constructor meta constants (#1748)

* fix(quantization): opt in to constructor constants in streaming conversion

* fix(quantization): gate only meta non-persistent state in streaming

Concrete CPU constructor values (for example MAGI-2 pre_adapter.rope.bands) are already materialized on the meta shell, so they need no allowlist entry and must not fail the default streaming preflight. Share one meta-candidate helper between build_binding and _prepare_component, write safetensors sidecars atomically, and keep default behavior equivalent to BASE.

### [7512e1d](https://github.com/vipshop/cache-dit/commit/7512e1d2cc0abf7165b56ede1ebec7b401497fd9)

- **作者**: DefTruth
- **时间**: 2027-01-01T07:01:43Z
- **提交信息**: fix(quantization): mark zero-layer auto-precision modules unquantized (#1746)

### [c356344](https://github.com/vipshop/cache-dit/commit/c3563441eafb773374a36cc5474ceb48ec80da31)

- **作者**: DefTruth
- **时间**: 2027-01-01T06:41:10Z
- **提交信息**: fix(config): fail closed on unknown quantize_config keys and parse string plans (#1744)

* fix(config): fail closed on unknown quantize_config keys and parse string plans

load_quantize_config silently dropped keys that are not QuantizeConfig fields, so a typo such as precision_plans or exclude_layer was ignored and the default config ran instead. It also fed string precision_plan/auto_precision values straight into QuantizeConfig, raising a raw ValueError/TypeError even though the CLI and launch YAML accept the string forms.

Validate the quantize_config keys against the public QuantizeConfig dataclass fields and raise ValueError listing the unknown keys and valid key set; treat a null quantize_config section as unset and reject non-mapping sections with a clear ValueError while keeping the existing v is not None filtering for null optional keys. Parse string precision_plan/auto_precision values with the existing config_specs casters via a lazy relative import, leaving mapping values untouched and config_specs.py unchanged. load_configs keeps its fixed five-key return contract for cache-only and mixed YAML files.

Update LOAD_CONFIGS.md: fix the float8_blockwise typo to float8_per_block and document strict keys, null handling, and the string precision_plan/auto_precision forms. Tests cover the unknown-key matrix, legal field acceptance, null fallbacks, string-vs-mapping equality, caster isolation, cache-only YAML contract and the YAML -> load_configs -> enable_cache(**cfg) chain. The existing private-key assertion at tests/quantization/test_quantize_config.py:1062 is updated to expect the new fail-closed error (Lead-approved, pre-commit).

* docs(config): clarify load_configs plan_path cwd and null semantics

Document that a relative auto_precision plan_path is stored unchanged by load_configs and resolved by replay against the process working directory instead of the YAML file directory, and distinguish a single null field (falls back to QuantizeConfig defaults) from a null or missing quantize_config section (returns quantize_config=None).

### [b0ca199](https://github.com/vipshop/cache-dit/commit/b0ca199b6c1e52aceb235068db532f4196d46af5)

- **作者**: DefTruth
- **时间**: 2027-01-01T06:27:33Z
- **提交信息**: feat(quantization): accept budget_ratio=0 as an explicit all-low auto-precision plan (#1742)

### [5c42022](https://github.com/vipshop/cache-dit/commit/5c42022d349b83d143540384a94c21c81ad97c6e)

- **作者**: DefTruth
- **时间**: 2027-01-01T05:47:01Z
- **提交信息**: feat(quantization): add offline velocity-error diagnostics for auto-precision plans (#1740)

### [9670a54](https://github.com/vipshop/cache-dit/commit/9670a54e86944177437cd88afc20bbf92620b32c)

- **作者**: DefTruth
- **时间**: 2027-01-01T05:17:25Z
- **提交信息**: fix(quantization): drop stale auto-precision provenance after runtime TP re-shard (#1738)

Runtime TP re-sharding dequantizes native FP8/NVFP4 layers, shards them for the new topology and re-quantizes each rank's local shards. The exact auto-precision plan snapshot captured before sharding (topology, per-layer shard mode and TP degree) is no longer valid afterwards, yet it stayed on the transformer. A later save therefore wrote an outdated auto_precision manifest next to the new tp_plan, and reloading that checkpoint was rejected by the plan/tp_plan consistency checks.

Drop _auto_precision_plan and its paired _auto_precision_result right after the native re-quantization in both the native zero-DTensor branch and the legacy DTensor branch of TensorParallelismPlanner, logging once when provenance was present. Non auto-precision modules and empty re-shards stay untouched, and the plan validation/serialization guards remain unchanged.

### [214b98f](https://github.com/vipshop/cache-dit/commit/214b98f2ad2973e5dd9c308759d9ebd57ec01f7e)

- **作者**: DefTruth
- **时间**: 2027-01-01T05:14:13Z
- **提交信息**: feat(quantization): add read-only quantization plan explain report and CLI flag (#1737)

* feat(quantization): add read-only quantization plan explain report and CLI flag

* fix(quantization): harden explain report rank write and attribution warnings

### [44912e4](https://github.com/vipshop/cache-dit/commit/44912e4ad4ca59119892c41a3358ed0b625fad5e)

- **作者**: DefTruth
- **时间**: 2027-01-01T04:50:48Z
- **提交信息**: fix(quantization): throttle observer dumps and harden exit flush (#1734)

### [92373fb](https://github.com/vipshop/cache-dit/commit/92373fbd091ee563b4e54d85a37cbe3d763ead7f)

- **作者**: DefTruth
- **时间**: 2027-01-01T04:13:18Z
- **提交信息**: fix(quantization): reject missing quantize components under -O (#1730)

### [72303a2](https://github.com/vipshop/cache-dit/commit/72303a23f5de9fe69e3da139497f553208a286b2)

- **作者**: DefTruth
- **时间**: 2027-01-01T04:05:20Z
- **提交信息**: fix(quantization): bind fused-MLP execution flags in exact auto-precision plans (#1731)

* fix(quantization): bind fused-MLP execution flags in exact auto-precision plans

* fix(quantization): record streaming execution flags in exact checkpoint plans

### [1838e32](https://github.com/vipshop/cache-dit/commit/1838e32e7697beb3b30db41ebd5b4cd13cf380f6)

- **作者**: DefTruth
- **时间**: 2027-01-01T03:55:04Z
- **提交信息**: docs(cli): document auto_precision help/docs and clarify streaming rejection (#1727)

* docs(cli): document auto_precision help/docs and clarify streaming rejection

* fix(docs): remove unsupported single-GPU restriction from auto_precision docs

### [ce27e9a](https://github.com/vipshop/cache-dit/commit/ce27e9a8b2e7f76d250746e2adc05ad94b2af0e2)

- **作者**: DefTruth
- **时间**: 2027-01-01T03:37:19Z
- **提交信息**: feat(quantization): add @glob and =regex precision plan patterns (#1726)

### [238c802](https://github.com/vipshop/cache-dit/commit/238c80282c073f750b3d55bb5411e71781020eee)

- **作者**: DefTruth
- **时间**: 2027-01-01T02:49:45Z
- **提交信息**: fix(quantization): fix fixed_role block ordering, attn_out role and w1/w2/w3 grouping (#1723)

### [29bd98c](https://github.com/vipshop/cache-dit/commit/29bd98ca8ebfa03a7f7c3813219771ab5b71e5d7)

- **作者**: DefTruth
- **时间**: 2027-01-01T02:42:54Z
- **提交信息**: fix(quantization): reject conflicting precision plans and warn on excluded patterns (#1721)

### [84cfa64](https://github.com/vipshop/cache-dit/commit/84cfa6415ea5ca058d2ec0df68c71f3554226244)

- **作者**: DefTruth
- **时间**: 2027-01-01T02:13:25Z
- **提交信息**: fix(metrics): correct PSNR data_range, directory pairing and lazy optional imports (#1719)

### [6e017a2](https://github.com/vipshop/cache-dit/commit/6e017a24f8e874be60831f8a50bd67b12e60272d)

- **作者**: DefTruth
- **时间**: 2027-01-01T02:01:53Z
- **提交信息**: fix(launch): resolve YAML plan_path relative to launch dir and hint awkward CLI paths (#1717)

### [f9a5b14](https://github.com/vipshop/cache-dit/commit/f9a5b14c0391b9f029a7f43b8d89e03681cccf84)

- **作者**: DefTruth
- **时间**: 2027-01-01T01:32:32Z
- **提交信息**: fix(quantization): validate embedded auto-precision report on replay paths (#1715)

### [fad215a](https://github.com/vipshop/cache-dit/commit/fad215a6d3ae55437bc75511beb92a065600fbb7)

- **作者**: DefTruth
- **时间**: 2027-01-01T01:22:51Z
- **提交信息**: fix(quantization): align CLI/YAML exclude_layers empty set and replay inheritance (#1713)

### [59e39c4](https://github.com/vipshop/cache-dit/commit/59e39c446c5b0335549986ce85ca908439c8da81)

- **作者**: DefTruth
- **时间**: 2027-01-01T01:16:01Z
- **提交信息**: fix(quantization): tighten auto-precision checkpoint plan snapshot binding (#1711)

### [e1a38b5](https://github.com/vipshop/cache-dit/commit/e1a38b5169c42683c49fad4afbaa6fa287ca522d)

- **作者**: DefTruth
- **时间**: 2027-01-01T00:56:42Z
- **提交信息**: fix(quantization): isolate expanded component quantize configs (#1709)

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2027-01-02
**监控日期**: 2027-01-01
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 100046
- **最后更新**: 2027-01-02T02:26:07Z

## 提交统计

- **昨日提交总数**: 20
- **提交者数量**: 17
- **主要提交者**: idemetriss, Giancarlo Delfin, Alex Brooks

## AI分析总结

# vLLM 昨日提交批次分析（第1/1批，共20条）

## 1. 主要更新类型
- **KV Offload/KVConnector 相关**占比最高（约 9 条），涵盖 Bug 修复、性能优化、重构与文档。
- 其余为性能优化（约 4 条）、重构（MRV2 等，2 条）、功能新增（2 条）、依赖升级、安全修复、测试改进各 1 条。

## 2. 关键变更点及与项目方向的关系
- **KV 缓存分层卸载是当前核心工程重点**：涉及背压默认值继承、乱序 MultiConnector 加载保护、直接传输提交固定（commit pins）、跳过空闲写候选跟踪等，直指 vLLM「低成本大规模 LLM 服务」的目标——通过 CPU/分层卸载降低显存成本。
- **投机解码（Spec Decode）引入树状草稿钩子**，为后续 tree-based 投机解码铺路，契合「fast serving」定位。
- **硬件生态扩展**：Admit sm_110（NVIDIA Thor）进入 SM100 构建门控；ROCm 增加 group-aligned int4 W4A16 快速路径，延续跨平台（CUDA/ROCm）支持战略。
- **依赖与安全**：FlashInfer 升级至 0.7.8.post1；在线评分媒体异步化解析修复安全问题。
- **MRV2 重构**：CUDA Graph 捕获前匹配 batch shape、各组件自行释放 CUDA graph，提升核心调度路径的可维护性。

## 3. 对项目的影响和潜在意义
- KV Offload 的密集迭代表明该模块已进入生产化打磨阶段，稳定性与性能同步提升，有利于大规模分布式部署。
- 投机解码树钩子为未来更高吞吐的解码路径预留扩展点。
- Thor 支持和 int4 路径增强边缘/新型硬件覆盖，扩大部署场景。

## 4. 值得关注的技术点
- WeightCacheKey 结构化为按配置子键（Fast Start），可提升权重缓存命中粒度与启动速度。
- NixlConnector 新增 KV 传输准备延迟指标，强化可观测性。
- 非 ROCm 平台冻结 GC 以实现干净关闭，解决进程退出残留问题。
- DeepSeek v4.1 测试中 `VLLM_GPU_SYNC_CHECK` 下允许 host 读，体现对新模型的持续适配。
- 多条提交由 Claude、Codex、vllm-agent 等 AI 代理共同署名，反映 AI 辅助开发已深度融入该项目的日常流程。

## 5. 对项目发展的整体影响
基于 README 中「Easy, fast, and cheap LLM serving for everyone」的定位，本批提交在**低成本**（KV Offload 成熟化、int4 量化）、**高吞吐**（Spec Decode 树钩子、MRV2 重构、CUDA Graph 优化）、**广覆盖**（Thor/ROCm、FlashInfer 升级）三个维度同步推进，并通过安全修复与测试加固保障生产可用性，总体上推动 vLLM 从功能快速扩张期转向大规模生产环境的性能与稳定性深耕期，巩固其作为主流 LLM 推理引擎的竞争力。

## 详细提交记录

### [d31d8c2](https://github.com/vllm-project/vllm/commit/d31d8c2f648a02a90bc8da8be385dc414a5713d4)

- **作者**: Giancarlo Delfin
- **时间**: 2027-01-01T23:29:56Z
- **提交信息**: [Spec Decode] Hooks for speculators that draft trees (#71940)

Signed-off-by: Giancarlo Delfin <gdelfin@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [795905e](https://github.com/vllm-project/vllm/commit/795905ed58d32a30e6093b97ca54a2ffe9f542ca)

- **作者**: Juan Pérez de Algaba
- **时间**: 2027-01-01T22:31:46Z
- **提交信息**: [Security] Resolve online scoring media asynchronously (#74624)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [deac4a4](https://github.com/vllm-project/vllm/commit/deac4a4f50e71fe4e80bd55021f483d49e33aa2a)

- **作者**: feih-nv
- **时间**: 2027-01-01T17:58:09Z
- **提交信息**: [Dependency] Upgrade FlashInfer to 0.7.8.post1 (#78717)

Signed-off-by: feih <feih@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [1e4a4a2](https://github.com/vllm-project/vllm/commit/1e4a4a2119039e2777d9b7270c13c2d98f6f7813)

- **作者**: Jinhwan Suk (석진환)
- **时间**: 2027-01-01T17:24:42Z
- **提交信息**: [Bugfix][Core] Skip the decode step in admission when prefill ends the request (#77406)

Signed-off-by: rebel-jinhwan <jinhwan.suk@rebellions.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>

### [9420694](https://github.com/vllm-project/vllm/commit/94206942ffc5a18c8c9d1c70d37badf6cb050d65)

- **作者**: aoshen02
- **时间**: 2027-01-01T17:23:39Z
- **提交信息**: [Bugfix][KVConnector] Let keep pauses drop the KV cache while KV loads are pending (#77969)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [ed14e31](https://github.com/vllm-project/vllm/commit/ed14e319937c569a7806760792547334e661b66a)

- **作者**: Alex Brooks
- **时间**: 2027-01-01T16:02:09Z
- **提交信息**: [Perf] Refreeze GC on non-rocm Platforms for Clean Shutdown (#74717)

Signed-off-by: Alex Brooks <albrooks@redhat.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>

### [025f09c](https://github.com/vllm-project/vllm/commit/025f09c99445b966ece85537938199e56268f4b4)

- **作者**: kxyk99
- **时间**: 2027-01-01T14:46:17Z
- **提交信息**: [ROCm][Perf] Add group-aligned int4 W4A16 fast path in fused_moe_kernel_gptq_awq (#74496)

Signed-off-by: 盯着一个问题想辙 <2264983696@qq.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Copilot-Session: ffe137cb-44b4-4ebd-946f-73de448ebf05
Copilot-Session: 2d010807-c5f1-4fa1-a327-17b9b2a27ed7

### [537c0cb](https://github.com/vllm-project/vllm/commit/537c0cbd2dfb611dcb7841b1380139688450a2fd)

- **作者**: Yizhou
- **时间**: 2027-01-01T10:00:14Z
- **提交信息**: [Refactor][MRV2] Match batch shapes before CUDA graph capture (#78041)

Signed-off-by: Yizhou Liu <liu_yizhou@outlook.com>

### [2bd4b40](https://github.com/vllm-project/vllm/commit/2bd4b40edc0d99aff90c8cb5eb1e98f8824eab68)

- **作者**: idemetriss
- **时间**: 2027-01-01T08:11:45Z
- **提交信息**: [Hardware] Admit sm_110 (Thor) into SM100-family build and runtime gates (#76913)

Signed-off-by: Sophie Andreikina <idemetriss@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Shengqi Chen <harry-chen@outlook.com>

### [c125c40](https://github.com/vllm-project/vllm/commit/c125c4055fccec87d4de4b8cc93a364bfeadae89)

- **作者**: Yizhou
- **时间**: 2027-01-01T07:48:21Z
- **提交信息**: [Refactor][MRV2] Let each component release its own CUDA graphs (#76697)

Signed-off-by: Yizhou Liu <liu_yizhou@outlook.com>

### [06d9cb8](https://github.com/vllm-project/vllm/commit/06d9cb878957df063b8d6b2c21452fa47e630fa3)

- **作者**: aoshen02
- **时间**: 2027-01-01T07:42:59Z
- **提交信息**: [Bugfix][AuxOutput] Keep whole-prompt KV loads for windows past the prompt (#78789)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [04eaaa3](https://github.com/vllm-project/vllm/commit/04eaaa35cab637a65c5d659ab188c4c0a61fe6c7)

- **作者**: mizu
- **时间**: 2027-01-01T06:29:22Z
- **提交信息**: [Perf][KV Offload] Transfer commit pins directly and batch first-demand metrics in prepare_load (#79362)

Signed-off-by: mizu <3203235490@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3b00722](https://github.com/vllm-project/vllm/commit/3b007229bd8881d90e838c639b96edf70099245c)

- **作者**: Luca Yu
- **时间**: 2027-01-01T06:25:15Z
- **提交信息**: [Bugfix][KV Offload] Protect pending stores from unordered MultiConnector loads (#78797)

Signed-off-by: Kong-To <62915360+1ucayu@users.noreply.github.com>
Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7fc8550](https://github.com/vllm-project/vllm/commit/7fc8550e6e7c3f0f25706f1f0572f350a3fb6ff1)

- **作者**: Jun Li
- **时间**: 2027-01-01T06:22:00Z
- **提交信息**: [Bugfix][KV Offload] Inherit backpressure defaults in secondary tier subclasses (#78591)

Signed-off-by: Jun Li <junli1026@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [81bbbf2](https://github.com/vllm-project/vllm/commit/81bbbf20617a0de269266b99bf06a8685af13c17)

- **作者**: Isotr0py
- **时间**: 2027-01-01T06:08:20Z
- **提交信息**: [Fast Start][Refactor] Structure WeightCacheKey into per-config sub-keys (#79145)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [05aa931](https://github.com/vllm-project/vllm/commit/05aa931de1e7e56bccccb4e2290082c42f35f098)

- **作者**: Jad
- **时间**: 2027-01-01T05:20:53Z
- **提交信息**: [Perf][KV Offload] Skip idle write-candidate tracking and preemption scans (#78508)

Signed-off-by: Jad Yehya <jadyehya@hotmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2c464bc](https://github.com/vllm-project/vllm/commit/2c464bc9ffe2e3772c8d2d059e3575fc436c28b5)

- **作者**: mizu
- **时间**: 2027-01-01T05:14:11Z
- **提交信息**: [Refactor][KV Offload] Use public accessors across internal kv_offload boundaries (#79361)

Signed-off-by: mizu <3203235490@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ee344ac](https://github.com/vllm-project/vllm/commit/ee344acaa436a32837ca8703c023827330302f10)

- **作者**: Yuhan Zhou
- **时间**: 2027-01-01T04:36:55Z
- **提交信息**: [Metrics][NixlConnector] Track KV transfer request preparation latency (#78983)

Signed-off-by: Yuhan Zhou <zhouyuhan_@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e2009d6](https://github.com/vllm-project/vllm/commit/e2009d6db7f152022e04792a9bb743fe9aac6a63)

- **作者**: Sohom chakraborty
- **时间**: 2027-01-01T04:15:35Z
- **提交信息**: [Docs][KV Offload] Say when to send the CPU cache hints (#77932)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Philip Pesic <116986036+philippesic@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [40cde77](https://github.com/vllm-project/vllm/commit/40cde7737043e9e16458767694db5280c7a6b874)

- **作者**: hlin99
- **时间**: 2027-01-01T03:41:06Z
- **提交信息**: [Test][DSv4.1] Allow host reads in StepRecorder._record under VLLM_GPU_SYNC_CHECK (#79471)

Signed-off-by: Tony Lin <hlin99@163.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2027-01-02
**监控日期**: 2027-01-01
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8783
- **最后更新**: 2027-01-02T01:17:05Z

## 提交统计

- **昨日提交总数**: 23
- **提交者数量**: 20
- **主要提交者**: Anjie Hou, Junqi Yang, hllqkb

## AI分析总结

# vllm-omni 昨日提交分析（第1/1批，23条）

## 1. 主要更新类型

- **性能优化**：约6条，集中在 ROCm/ITER attention、NPU 单卡 duplex 服务、大图 PNG 并行编码、CUDA graph 输入上传等。
- **Bug 修复**：约7条，覆盖数值参数校验、HF Hub 下载行为、guidance_scale 忽略、缓存步数计数、恢复 prefill 处理等。
- **功能新增**：约4条，包括 Step-Audio R1.1 单轮流式语音、Matrix-Game 4.0 分块渲染、MAGI-2 混合量化路由专家等。
- **CI/构建**：约5条，涉及 NPU 镜像门控、环境变量清单强制校验、Diffusers 精度校准、实时水印端到端测试。
- **文档更新**：3条，涉及 Ascend 部署配方、平台 PR 验证证据规范。

## 2. 关键变更点与项目方向的关系

项目目标是"人人可用的易、快、廉全模态模型服务"。本批提交高度呼应这一主线：

- **"全模态"广度扩展**：新增视频游戏渲染（Matrix-Game 4.0）、实时水印测试、语音流式支持，强化多模态覆盖。
- **"快"与"廉"**：MAGI-2 的 ITER attention + Triton kernel、混合 NVFP4/W4A16 量化、单卡 MiniCPM-o 4.5 duplex 加速，直接降低推理成本与延迟。
- **多硬件生态**：ROCm、NPU（Ascend）、CUDA 三平台均有针对性优化与 CI 门控，符合"cheap serving"需覆盖多样化硬件的诉求。
- **工程稳健性**：pre-commit 强制环境变量清单、silent 异常处理检查、平台 PR 验证规范，为快速迭代提供质量护栏。

## 3. 对项目的影响与潜在意义

- **生产可用性提升**：eager 参数校验、异常静默检查、恢复 prefill 修复，减少线上静默失败风险。
- **端到端流式体验**：Step-Audio 流式 + Talker K-step 守卫修复 + 事件驱动输出调度（admission burst 下保持响应），共同改善实时对话体验。
- **CI 治理成熟**：NPU 镜像仅在 main/release 门控、环境变量 inventory 强制化，说明项目进入多硬件大规模协作的规范化阶段。
- **量化路线明确**：MAGI-2 混合精度专家路由表明项目在探索极致成本优化的 MoE 服务路径。

## 4. 值得关注的技术点

- **MAGI-2 全栈优化链**：attention kernel → 量化专家 → 环境变量治理 → Ascend 八卡配方，形成完整的性能-部署闭环，是本批最集中的主题。
- **CUDA graph 深度集成**：MiniCPM-o 5.5 直接将相机帧上传至 graph 输入、设备端复用语音重复 ID，减少 host-device 往返，是低延迟多模态服务的典型手法。
- **单遍行对齐并行 PNG 编码**（>8 MiB 图像）：针对大图场景的针对性 I/O 优化，思路清晰。
- **Codex 参与水印端到端测试**：出现 AI 协作签名（Co-authored-by: Codex），值得关注其在 CI 测试中的角色。

## 5. 对项目发展的影响

结合 README 的"Easy, fast, cheap omni-modality serving"定位，这批提交呈现出**三线并进**的格局：一是以 MAGI-2、MiniCPM-o、Step-Audio 为锚点深化主流全模态模型的服务性能；二是以 ROCm/NPU/CUDA 三平台并行优化兑现"cheap"的跨硬件承诺；三是以 CI 治理和文档规范夯实"Easy"的开发者体验。特别地，视频/水印/游戏渲染类提交暗示项目正从"语音+视觉对话"向更广泛的生成式全模态服务外延。整体上，这批提交将推动项目从功能覆盖期迈向**高性能、多硬件、可治理**的成熟服务框架阶段。

## 详细提交记录

### [a623d2a](https://github.com/vllm-project/vllm-omni/commit/a623d2a2e6e5c21a82e6349de2a92a5c599b722d)

- **作者**: zhengjia
- **时间**: 2027-01-01T14:01:31Z
- **提交信息**: [Perf][ROCm] MAGI-2: AITER attention and Triton kernels for the released model (#13317)

Signed-off-by: zjli2013 <leezhengjiang@126.com>
Co-authored-by: Hongsheng Liu <liuhongsheng4@huawei.com>

### [02f4962](https://github.com/vllm-project/vllm-omni/commit/02f4962e9a0a236814cf7ad362824b468bd7b243)

- **作者**: wangyu
- **时间**: 2027-01-01T13:57:32Z
- **提交信息**: [CI/Build] Check eager debug arguments and silent exception handlers in runtime code (#13363)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>
Co-authored-by: Hongsheng Liu <liuhongsheng4@huawei.com>

### [a994cc0](https://github.com/vllm-project/vllm-omni/commit/a994cc0ab761fba03f9e8a1c5b98d9022115af7e)

- **作者**: wangyu
- **时间**: 2027-01-01T11:35:21Z
- **提交信息**: [CI/Build] Gate NPU test images on main and release branches (#13426)

Signed-off-by: wangyu (FD) <w00613184@china.huawei.com>
Co-authored-by: wangyu (FD) <w00613184@china.huawei.com>

### [b36f503](https://github.com/vllm-project/vllm-omni/commit/b36f503e4b97d31e3605ef66301eb0d4b36f1e2d)

- **作者**: y-null
- **时间**: 2027-01-01T11:14:29Z
- **提交信息**: [Perf][NPU] Accelerate single-card MiniCPM-o 4.5 duplex serving (#12000)

Signed-off-by: y_null <y_null@qq.com>
Signed-off-by: null y <ynull007@gmail.com>
Co-authored-by: null y <ynull007@gmail.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [ee5a961](https://github.com/vllm-project/vllm-omni/commit/ee5a9612749df377fb7398dc651bd0751583324f)

- **作者**: Hongsheng Liu
- **时间**: 2027-01-01T09:20:24Z
- **提交信息**: [CI/Build][Bugfix] Classify #13530 MAGI-2 env vars and enforce inventory in pre-commit (#13573)

Signed-off-by: hsliu_ustc <hsliu_ustc@noreply.gitcode.com>
Co-authored-by: hsliu_ustc <hsliu_ustc@noreply.gitcode.com>

### [4d1c76e](https://github.com/vllm-project/vllm-omni/commit/4d1c76e68ed73b578feb1c0239ff59d7b9054679)

- **作者**: Regina Huang
- **时间**: 2027-01-01T07:26:39Z
- **提交信息**: [Model] Support Step-Audio R1.1 single-turn speech streaming (#11643)

Signed-off-by: regina <huang.rong@northeastern.edu>

### [140b05d](https://github.com/vllm-project/vllm-omni/commit/140b05df42d1d767e90993a7edad8be7b10d34e5)

- **作者**: dongbo910220
- **时间**: 2027-01-01T07:26:05Z
- **提交信息**: [Bugfix] Validate AuK numeric speech parameters before dispatch (#11818)

Signed-off-by: dongbo910220 <1275604947@qq.com>

### [81d7639](https://github.com/vllm-project/vllm-omni/commit/81d763977f4ce8688107fcbe49873ed576053cc5)

- **作者**: JulienDarve
- **时间**: 2027-01-01T07:25:43Z
- **提交信息**: [Bugfix] Disable HF Hub kernel downloads by default in Transformers from_pretrained calls (#12011)

Signed-off-by: Julien Darve <jdarve@NVIDIA.com>

### [5fcc108](https://github.com/vllm-project/vllm-omni/commit/5fcc1080f496f459e297ffcab3850c1e9bee0b1e)

- **作者**: z2z23n0
- **时间**: 2027-01-01T07:25:21Z
- **提交信息**: [Bugfix][Diffusion] Honor guidance_scale_provided in MOSS-Image (#12261)

Signed-off-by: z2z23n0 <51999056+z2z23n0@users.noreply.github.com>

### [fe18c11](https://github.com/vllm-project/vllm-omni/commit/fe18c114af26c9ae29170173a7b62b05f5bd025b)

- **作者**: hllqkb
- **时间**: 2027-01-01T07:23:51Z
- **提交信息**: [Doc][Hardware][Ascend] Say that the H3-Image NPU recipe's eager serving disables the VAE graph options (#11987)

Signed-off-by: hllqkb <172704097+hllqkb@users.noreply.github.com>
Co-authored-by: hllqkb <172704097+hllqkb@users.noreply.github.com>

### [fb2cb02](https://github.com/vllm-project/vllm-omni/commit/fb2cb027e7d3a01494e0d0e852b28ff5f298f18d)

- **作者**: alex7092
- **时间**: 2027-01-01T07:23:36Z
- **提交信息**: [Doc] Define the validation evidence a platform PR has to ship (#12238)

Signed-off-by: 刘星 <15105576+alex7092@users.noreply.github.com>

### [cfca751](https://github.com/vllm-project/vllm-omni/commit/cfca751d3ff78a5b948ffa3ea8ba978580969aa0)

- **作者**: Anjie Hou
- **时间**: 2027-01-01T07:21:55Z
- **提交信息**: [Misc][Diffusion] Add @specture724 to CODEOWNERS for unified weight management (#13487)

Signed-off-by: specture724 <specture724@gmail.com>

### [aa37912](https://github.com/vllm-project/vllm-omni/commit/aa379122c3059a1d22c367aca1d822c8a3af6bc7)

- **作者**: Jinxi Li
- **时间**: 2027-01-01T06:23:26Z
- **提交信息**: [Bugfix][Core] Handle resumed prefills in the Talker K-step guard (#12807)

Signed-off-by: LJX-xixi <180848189+LJX-xixi@users.noreply.github.com>

### [83522cf](https://github.com/vllm-project/vllm-omni/commit/83522cf65ddf8426638484bc42535efe476c0acb)

- **作者**: Mingqin Hou
- **时间**: 2027-01-01T05:40:22Z
- **提交信息**: [Model] Upload MiniCPM-o 5.5 camera frames directly into CUDA graph inputs (#13469)

Signed-off-by: Alec-xdu <105954365+Alec-xdu@users.noreply.github.com>
Co-authored-by: Alec-xdu <105954365+Alec-xdu@users.noreply.github.com>

### [55714c2](https://github.com/vllm-project/vllm-omni/commit/55714c299b40d11e37b4de2bf196a6414bef9113)

- **作者**: Mingqin Hou
- **时间**: 2027-01-01T05:40:07Z
- **提交信息**: [Model] Reuse MiniCPM-o 5.5 spoken repetition IDs on device (#13471)

Signed-off-by: Alec-xdu <105954365+Alec-xdu@users.noreply.github.com>
Co-authored-by: Alec-xdu <105954365+Alec-xdu@users.noreply.github.com>

### [477bcce](https://github.com/vllm-project/vllm-omni/commit/477bcce8d40c11525fd063209dd80a3820aedf9b)

- **作者**: SYLAR
- **时间**: 2027-01-01T05:39:12Z
- **提交信息**: [Model] Add native Matrix-Game 4.0 chunked rendering (#8973)

Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>

### [cae8e43](https://github.com/vllm-project/vllm-omni/commit/cae8e43be398d8dc32cc0001cf46ad862f1ab5c4)

- **作者**: Dominic Cabansay
- **时间**: 2027-01-01T05:12:35Z
- **提交信息**: [CI/Build] Add P-Image-OSS Diffusers accuracy calibration to CUDA nightly (#13554)

Signed-off-by: dominicddl <181409119+dominicddl@users.noreply.github.com>
Co-authored-by: dominicddl <181409119+dominicddl@users.noreply.github.com>

### [3697976](https://github.com/vllm-project/vllm-omni/commit/3697976d0677e751ba67acae49dad2e0bb191d4c)

- **作者**: Yan Wang
- **时间**: 2027-01-01T03:21:06Z
- **提交信息**: [Model] Support mixed NVFP4 and W4A16 routed experts for MAGI-2 (#13530)

Signed-off-by: tiffany940107 <10848873+tiffany940107@users.noreply.github.com>
Co-authored-by: tiffany940107 <10848873+tiffany940107@users.noreply.github.com>

### [988fd0d](https://github.com/vllm-project/vllm-omni/commit/988fd0d986a03cef800f85d28f768824c781265b)

- **作者**: Nick Cao
- **时间**: 2027-01-01T01:45:01Z
- **提交信息**: [CI/Build] Test realtime watermarking end to end (#11694)

Signed-off-by: Nick Cao <ncao@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [9c44e95](https://github.com/vllm-project/vllm-omni/commit/9c44e9504f046b1dac8b9771d43f794873f083ed)

- **作者**: Junqi Yang
- **时间**: 2027-01-01T01:44:30Z
- **提交信息**: [Bugfix] Count HunyuanVideo-1.5 I2V Cache-DiT steps per request (#12121)

Signed-off-by: LyrineYang <u202410239@hust.edu.cn>

### [f052b33](https://github.com/vllm-project/vllm-omni/commit/f052b330e0a286cc751b054e425631a0d03a5956)

- **作者**: Aiminer
- **时间**: 2027-01-01T01:42:30Z
- **提交信息**: [Perf][Serving] Use single-pass row-aligned parallel PNG encoding for >8 MiB images (#12431)

Signed-off-by: pop-aiminer <majinge1762401198@foxmail.com>

### [7d63070](https://github.com/vllm-project/vllm-omni/commit/7d63070f88c8956e164d9966fb339e38d7e87e1e)

- **作者**: Weiming Liao
- **时间**: 2027-01-01T01:41:57Z
- **提交信息**: [Doc] Add an eight-device Ascend A3 BF16 serving recipe for MAGI-2 Base (#13253)

Signed-off-by: Weiming Liao <liaowm5@gmail.com>

### [2f801c7](https://github.com/vllm-project/vllm-omni/commit/2f801c70e11e13c9ba2b3cfeba881ef6da38df9d)

- **作者**: y-null
- **时间**: 2027-01-01T00:43:30Z
- **提交信息**: [Core] Keep event-driven output dispatch responsive during admission bursts (#13343)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

---
