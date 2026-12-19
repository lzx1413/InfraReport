# GitHub Stars 合并报告 - 2026-12-18

**合并日期**: 2026-12-19
**监控日期**: 2026-12-18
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


**报告日期**: 2026-12-19
**监控日期**: 2026-12-18
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2350
- **最后更新**: 2026-12-19T00:11:09Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 4
- **主要提交者**: Coach257, Ziqi Yu, ZhentaoFan

## AI分析总结

## VeOmni 昨日提交分析总结（第1/1批）

### 1. 主要更新类型

本次提交以 **Bug修复** 为主，辅以 **功能新增** 和 **性能优化**。四项提交中两项为修复（`#1644`、`#1645`），两项为增强功能（`#151`、`#1112`），整体属于常规迭代维护。

### 2. 关键变更点与项目方向的关系

- **`[logging] tflops/mfu 日志增强`**：为训练过程增加吞吐量与算力利用率指标，直接服务于项目"大规模分布式训练"的核心定位，便于用户量化不同分布式策略的效率表现。
- **`[model] ForCausalLMLoss 使用 reshape 替代 view`**：修复非连续切片场景下的潜在崩溃，提升模型训练的鲁棒性。
- **`[DeepseekV41 / attn_sink / FSDP2修复`**：暴露 `get_decoder` 接口、对齐 attention sink 数据类型、解决 FSDP2 CPU offload 的设备问题，涉及多模态模型、分布式训练、文档三大模块，体现了项目"以模型为中心的分布式配方库"的多维协同特性。
- **`[Qwen3.5 MoE EP 负载均衡`**：为专家并行（Expert Parallelism）新增负载均衡支持，扩展了项目对 MoE 架构和新一代模型（Qwen3.5）的适配能力。

### 3. 对项目的影响与潜在意义

- **稳定性提升**：两处修复分别覆盖损失计算的边界情况和 FSDP2 offload 的设备分配问题，降低了多模态大模型在复杂分布式配置下的出错概率。
- **可观测性增强**：tflops/mfu 日志使用户能直观评估训练效率，有助于推动分布式配方的调优与对比。
- **生态扩展**：Qwen3.5 MoE EP 支持表明项目正在持续跟进最新开源模型生态，DeepseekV41 的接口暴露则降低了下游定制难度。

### 4. 值得关注的技术点

- **reshape 与 view 的语义差异**：`view` 要求张量内存连续，非连续切片（如索引/切片操作后）会报错；`reshape` 内部必要时会拷贝数据，是更安全的通用选择——这类修复在处理序列变长或动态批次时尤为关键。
- **FSDP2 CPU offload 设备问题**：FSDP2 是 PyTorch 新一代全分片数据并行，offload 到 CPU 时参数需迁移到 `meta` 或 CPU 设备，设备不匹配会导致 OOM 或设备冲突，修复涉及 `accelerate` 等生态库的交互细节。
- **MoE EP 负载均衡**：Expert Parallelism 下专家路由不均会导致某些 GPU 计算空闲，负载均衡策略（如 token 调度）直接决定 MoE 训练的扩展效率。

### 5. 基于项目背景的发展影响

VeOmni 的目标是"以模型为中心的分布式配方库"，覆盖任意模态的大规模训练。本次提交从三个维度推进了这一目标：一是通过日志增强强化了"配方"的可度量性；二是通过模型与分布式修复夯实了"任意模态"的兼容性底座；三是通过 MoE EP 与新模型适配拓展了"大规模训练"的前沿覆盖。这些提交虽多为中小规模改动，但共同指向项目在工程稳健性、可观测性和模型生态广度上的持续投入，为后续发布更完善的分布式训练方案奠定基础。

## 详细提交记录

### [85623c8](https://github.com/ByteDance-Seed/VeOmni/commit/85623c83b717e3526a8186dd41ebade8f79e9c08)

- **作者**: Ziqi Yu
- **时间**: 2026-12-18T08:08:38Z
- **提交信息**: [logging] feat: enhance logs with tflops/mfu (#151)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [60d38c0](https://github.com/ByteDance-Seed/VeOmni/commit/60d38c07111df504e14e702f94cad683acdb8827)

- **作者**: AWA
- **时间**: 2026-12-18T07:45:51Z
- **提交信息**: [model] fix: use reshape instead of view in ForCausalLMLoss for non-contiguous slices (#1644)

Signed-off-by: bc15575202581 <bc15575202581@gmail.com>

### [af7903e](https://github.com/ByteDance-Seed/VeOmni/commit/af7903e2d65891d7c28564b37b63b8d6f5b3ffe5)

- **作者**: Coach257
- **时间**: 2026-12-18T06:52:33Z
- **提交信息**: [omni, model, dist, docs] fix: expose DeepseekV41 get_decoder, align attn_sink dtype, and resolve FSDP2 CPU-offload device (#1645)

### [abfbaa4](https://github.com/ByteDance-Seed/VeOmni/commit/abfbaa4e00b92af8712e622de4cdc423daed1914)

- **作者**: ZhentaoFan
- **时间**: 2026-12-18T02:56:01Z
- **提交信息**: [dist, ops] feat: add Qwen3.5 MoE EP load balancing (#1112)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-19
**监控日期**: 2026-12-18
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3103
- **最后更新**: 2026-12-18T02:52:53Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 2
- **主要提交者**: Musisoul, Yang Yong (雍洋)

## AI分析总结

# ModelTC/LightX2V 昨日提交分析

## 1. 主要更新类型

本次提交涵盖**功能增强**（4090 离线推理支持）、**文档更新**（README 维护）和**代码维护**（移除冗余测试）三类，以轻量级性能优化为主，辅以工程清理。

## 2. 关键变更点及与项目方向的关系

- **Relayvsr 支持 4090 offload（a013679）**：这是本次最重要的功能性变更。它使 Relayvsr 推理流程能够在消费级 RTX 4090 显卡上通过 offload（显存卸载）策略运行。LightX2V 的核心定位是"轻量、高效、面向消费级硬件的视频生成框架"，此项更新直接强化了这一愿景——将原本可能需要多卡或高端 GPU 的推理任务下沉到单张 4090 上即可完成，显著降低了用户门槛。

- **README 更新（ce748eb）**：文档层面的常规维护，确保项目说明与最新功能保持同步，有助于新用户快速上手。

- **移除测试（cba8179）**：清理不再需要的测试代码，属于工程瘦身，减少仓库体积和维护负担。对于一个迭代迅速的项目而言，及时移除过期或冗余测试是保持代码库健康的合理做法。

## 3. 对项目的影响和潜在意义

- **硬件普惠**：4090 offload 支持使单卡用户也能运行 Relayvsr 相关的视频推理，与项目"lightweight"的命名高度契合，有望扩大用户群体（个人研究者、小型团队、学生等）。
- **工程精简**：测试移除虽然降低了覆盖率，但若相关测试对应的功能已重构或废弃，这种清理是有益的。
- **文档及时性**：README 同步更新降低了信息滞后风险。

## 4. 值得关注的技术点

- **Offload 策略的具体实现**：如何在 Relayvsr 推理中平衡显存占用与计算速度（例如将中间张量在 CPU/GPU 间动态搬移），是衡量该功能实用性的关键。
- **对推理延迟的影响**：offload 通常以牺牲一定速度换取显存节省，需关注在 4090 上的实际端到端耗时是否仍在可接受范围。
- **测试移除的范围**：需确认移除的是单元测试、集成测试还是回归测试，以及是否有其他测试仍覆盖关键路径。

## 5. 对项目发展的影响

从 README 可知 LightX2V 致力于轻量化视频扩散模型的推理与部署。本次提交中 4090 offload 支持是该项目"降低硬件门槛"战略的直接体现，使得更多消费级用户能够体验和使用视频生成能力，有利于社区扩大和生态建设。README 更新与测试清理则表明团队在积极维护项目质量。总体而言，这一批次提交以"普惠单卡用户"为核心方向，持续推进轻量视频推理的技术下沉，符合项目长期愿景。

## 详细提交记录

### [a013679](https://github.com/ModelTC/LightX2V/commit/a013679eae617b47e5db207b253d8f018297e172)

- **作者**: Musisoul
- **时间**: 2026-12-18T09:09:05Z
- **提交信息**: Support 4090 offload in Relayvsr (#1839)

### [ce748eb](https://github.com/ModelTC/LightX2V/commit/ce748eb37c99e2fd6c74c623633fdeaad4d069b9)

- **作者**: Musisoul
- **时间**: 2026-12-18T08:06:14Z
- **提交信息**: Update README (#1837)

### [cba8179](https://github.com/ModelTC/LightX2V/commit/cba8179105c86e5c6ac9a47ee75d51b743723a93)

- **作者**: Yang Yong (雍洋)
- **时间**: 2026-12-18T02:50:46Z
- **提交信息**: remove tests (#1835)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-19
**监控日期**: 2026-12-18
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35137
- **最后更新**: 2026-12-19T00:45:37Z

## 提交统计

- **昨日提交总数**: 7
- **提交者数量**: 7
- **主要提交者**: Steven Liu, Álvaro Somoza, Krishna Garg

## AI分析总结

# huggingface/diffusers 昨日提交分析

## 1. 主要更新类型
- **功能新增**：单文件加载新模型支持、并行策略组合
- **性能优化**：张量并行+上下文并行组合、编译可追踪性
- **Bug修复**：测试失败修复、精度保持问题
- **CI/文档**：Docker迁移到HF容器、移除远程推理文档

## 2. 关键变更点及与项目方向的关系

- **#15647 单文件加载精度修复**：`from_single_file` 现在保持 RoPE 缓冲区和 `_keep_in_fp32_modules` 的 fp32 精度。这延续了 diffusers 作为"模型转换与加载枢纽"的核心定位，确保社区模型（如 ComfyUI 格式）迁移时数值正确，直接影响模型加载质量。

- **#14725 并行化突破**（最重要的提交）：允许 TP 和 CP 在同一 `ParallelConfig` 中共存。此前 `__post_init__` 互斥拒绝导致 MiniMax-H3 这类大模型在 64 加速器上只能利用 8 个，其余闲置。现在通过共享 mesh 拆分维度，实测 TP=8×ulysses=4 达到 3.941 s/step，比单 TP=8（9.285 s/step）快 2.36 倍。这标志着 diffusers 开始认真支持多节点/多加速器大规模推理场景，向生产级训练推理框架迈进。

- **#15663 CogVideoX 编译支持**：使 PatchEmbed 可被 `torch.export` 追踪并添加编译测试，配合 #15607 新增 Ideogram 4.6 ComfyUI 单文件加载，体现对新模型格式和推理加速（torch.compile）的持续跟进。

## 3. 对项目的影响和潜在意义

- **性能可扩展性**：并行化组合直接决定了项目能否在大模型、大算力环境下保持竞争力，是从"研究代码库"向"生产级框架"演进的关键一步。
- **生态兼容性**：单文件加载精度修复和 ComfyUI 支持降低了社区模型迁移门槛，巩固 diffusers 作为生态枢纽的地位。
- **工程质量**：编译测试、CI 容器化、测试修复反映项目在工程规范化上的持续投入。

## 4. 值得关注的技术点

- **共享 mesh 设计**：CP 拿整个 mesh（自行选 ring/ulysses），TP 只取 "tp" 维度——通过维度切分而非复制解决共存问题，设计优雅。
- **Neuron 后端修复**：原先用全局 rank 作分片索引，共享 mesh 后越界，改用 mesh 坐标——暴露了自定义后端对并行拓扑的隐式假设。
- **torch.export 可追踪性**：`traceable` 要求是 torch.compile/export 生态的重要门槛，值得其他模型借鉴。

## 5. 对项目发展的综合影响

这些提交共同强化了 diffusers 的两大发展方向：一是**大规模高效推理**（并行组合、编译加速），二是**生态兼容性**（单文件加载精度、新模型支持）。在 README 所定义的开源扩散模型框架定位下，这些改动让项目在保持研究灵活性的同时，逐步具备服务大规模部署的能力，对吸引生产环境用户和硬件厂商（如 AWS Neuron）生态合作具有积极意义。

## 详细提交记录

### [3a37ebf](https://github.com/huggingface/diffusers/commit/3a37ebf233d96432fbc3b56217059329255f3b06)

- **作者**: Krishna Garg
- **时间**: 2026-12-18T08:59:51Z
- **提交信息**: Make CogVideoXPatchEmbed traceable by torch.export and add CogVideoX compile tests (#15663)

Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [a811be1](https://github.com/huggingface/diffusers/commit/a811be19553b1b1594dab75ea86fba23bd784f39)

- **作者**: Sayak Paul
- **时间**: 2026-12-18T08:15:53Z
- **提交信息**: ci: move docker stuff to use hf containers. (#15665)

* move docker stuff to use hf containers.

* remove the main trigger restriction

### [425127b](https://github.com/huggingface/diffusers/commit/425127b36f63574a259a2099f66400cae821c37c)

- **作者**: Dhruv Nair
- **时间**: 2026-12-18T06:53:22Z
- **提交信息**: [Single File] Keep RoPE buffers and `_keep_in_fp32_modules` in fp32 in single file loading (#15647)

* [Single File] Keep RoPE buffers and `_keep_in_fp32_modules` in fp32 in `from_single_file`

* [Single File] Test that non-persistent buffers keep their dtype in `from_single_file`

### [e871e10](https://github.com/huggingface/diffusers/commit/e871e10f6171bdfa67e0c274e28e87826e404799)

- **作者**: 王鹤男
- **时间**: 2026-12-18T06:41:01Z
- **提交信息**: Allow tensor parallelism and context parallelism in one ParallelConfig (#14725)

* Allow tensor parallelism and context parallelism in one ParallelConfig

`ParallelConfig.__post_init__` rejects a config carrying both a
`context_parallel_config` and a `tensor_parallel_config`, so a model can only
use one form of parallelism at a time. That caps some models well below the
hardware they run on: MiniMax-H3 has 56 attention heads, so `tp_degree` cannot
exceed 8, and on a 64-accelerator host tensor parallelism alone leaves 56 of
them idle even though the model already ships a `_cp_plan`.

Both configs already accept a caller-supplied `mesh`, documented as being for
"combining CP with other parallelism strategies that share the same mesh", so
the intent was there; what was missing was building that shared mesh and
splitting it between the two.

  * `__post_init__` now only rejects a config that carries neither.
  * `ParallelConfig.setup` hands each config its own dimensions: CP keeps the
    whole mesh, since its own `setup` selects "ring" and "ulysses" out of it,
    while TP gets the "tp" dimension alone because it reads its degree from
    `mesh.size()`.
  * `enable_parallelism` builds one ("tp", "ring", "ulysses") mesh when both
    are requested, with the context-parallel dimensions varying fastest. That
    order is a default rather than a universal optimum, and the comment says
    so: pass `mesh=` on either config to choose the layout yourself.
  * The Neuron tensor-parallel backend used the global rank as its shard index.
    That equals the rank's coordinate on the TP mesh only while that mesh spans
    the whole world, so sharing a mesh made it index past the end of the
    weight; the generic backend beside it already reads the coordinate.

Measured on a trn2.48xlarge (MiniMax-H3, 1344x768x124f, 30 steps): TP=8 alone
is 9.285 s/step on 8 cores, TP=4 x ulysses=4 is 5.66 s/step on 16, and
TP=8 x ulysses=4 is 3.941 s/step on 32 -- 2.36x faster than the widest
configuration reachable before this change, with output that is visually
equivalent to the tensor-parallel-only run.

Tests: a `HybridParallelTesterMixin` next to the existing TP and CP mixins,
wired into the Flux transformer tests, plus a Neuron `torchrun` worker
following the `_neuron_tp_worker.py` convention already in the tree. The Neuron
test runs at tp_degree=2 x ulysses_degree=4 and passes on a trn2.48xlarge
(max_abs_diff 4.2e-05 against the single-device reference).

Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>

* Apply the context-parallel hooks on the sharded-load path too

`from_pretrained(..., parallel_config=...)` shards weights while reading the
checkpoint, so `enable_parallelism` cannot be called afterwards -- it raises by
design -- and the loader applies the parallelism itself. It applies tensor
parallelism but never the context-parallel hooks, so a `ParallelConfig` that
carries both is silently reduced to tensor parallelism alone: no error, correct
numbers, and every rank redundantly computing the whole sequence.

The context-parallel half of `enable_parallelism` moves into
`_apply_context_parallel`, split out for the same reason `_resolve_parallel_config`
was, and both sharded-load paths (safetensors and DCP) call it before applying
tensor parallelism -- the same order `enable_parallelism` uses.

This matters for models that need both: MiniMax-H3 has 56 attention heads, so
`tp_degree` caps at 8, and at 33B parameters the `enable_parallelism` route is
not an option because every rank would first have to hold the full checkpoint.
The sharded-load path is the only way such a model can reach beyond 8
accelerators.

Reachable once `ParallelConfig` accepts both configs (huggingface/diffusers#14725).

Tests: a Neuron `torchrun` worker following the `_neuron_tp_worker.py`
convention, run at tp_degree=2 x ulysses_degree=4 on a trn2.48xlarge. It asserts
that the hooks are registered and that the attention processors received the
config -- neither of which output values can detect, since a model that skips
them still returns the right answer -- and that the output still matches a
single-device reference read back from the same checkpoint.

Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>

* fix: pad uneven all-gathers on Neuron and TPU in _all_gather_anything

* Validate TP+CP degrees up front and add tests for the combined mesh

Before any hooks are applied, check that ring x ulysses x tp fits the
world size, that the shared mesh has "tp", "ring" and "ulysses"
dimensions, and that the attention heads divide tp x ulysses. Add
ContextAndTensorParallelTesterMixin, CPU/gloo tests for the mesh
layout, and a Qwen-Image TP+CP test.

Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

* docs: combining context and tensor parallelism

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* Document and test TP+CP loading via from_pretrained; fix distributed inference snippet

* Refactor TP+CP tests to share coverage across CUDA, TPU, and Neuron

* Test TP+CP inference on all transformers that define both plans

* docs: address Steven's review on combining TP and CP

* refactor(parallel): check combined mesh dims in __post_init__

Validate a user-supplied mesh for combined TP and CP when the
ParallelConfig is created instead of in setup().

* refactor(parallel): check combined world size in __post_init__

Raise when tp_degree * ring_degree * ulysses_degree exceeds the
world size as soon as the ParallelConfig is created, if
torch.distributed is initialized. Drop the check in
_resolve_parallel_config, which init_device_mesh preempted.

* refactor(parallel): drop redundant guards in _apply_context_parallel

The helper returns early when there is no context parallel
config, so the two later checks were always true.

* docs: address Steven's review on combining TP and CP

Move the combined section into the tensor parallelism guide and link
to it from the distributed inference overview and the context
parallelism guide.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* tests: launch TPU workers with set_tpu_launch_env from torch_tpu 0.3

* docs: add CUDA benchmarks for combining TP and CP

* docs: update the TorchTPU launch command for torch_tpu 0.3

* review: Share one device mesh between TP and CP configs

* add more results.

* Share one _set_mesh between the TP and CP configs

Both configs now inherit _set_mesh from _MeshConfigMixin and only declare
which mesh dimensions they use. A degree left at 1 is read from the mesh,
and any other degree must match it.

* Add FLUX.2-dev results to the tensor parallelism docs

* Rewrap a docstring for doc-builder style

---------

Co-authored-by: whn09 <whn09@users.noreply.github.com>
Co-authored-by: Claude Opus 5 <noreply@anthropic.com>
Co-authored-by: Jingya HUANG <44135271+JingyaHuang@users.noreply.github.com>
Co-authored-by: JingyaHuang <huang_jingya@outlook.com>
Co-authored-by: JingyaHuang <jingya@huggingface.co>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [06cb896](https://github.com/huggingface/diffusers/commit/06cb8967e7d084a919a67a5811df73d6b234c404)

- **作者**: Steven Liu
- **时间**: 2026-12-18T05:38:49Z
- **提交信息**: [docs] Remove remote inference (#15535)

remove remote inference

### [8c080c5](https://github.com/huggingface/diffusers/commit/8c080c561f737a800cbb31a9d21f88b859d2203e)

- **作者**: Álvaro Somoza
- **时间**: 2026-12-18T05:31:31Z
- **提交信息**: [Ideogram 4.6] Load ComfyUI checkpoints with `from_single_file` (#15607)

* load code

* add review suggestion

---------

Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [72a5e37](https://github.com/huggingface/diffusers/commit/72a5e37ede38ced380a743c452b6b1ddf54e654e)

- **作者**: Wang, Yi
- **时间**: 2026-12-18T03:29:02Z
- **提交信息**: fix failure in tests/pipelines/audioldm2/test_audioldm2.py::TestAudio… (#15649)

fix failure in tests/pipelines/audioldm2/test_audioldm2.py::TestAudioLDM2PipelineIntegration

Signed-off-by: Wang, Yi A <yi.a.wang@intel.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-19
**监控日期**: 2026-12-18
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40003
- **最后更新**: 2026-12-19T01:10:58Z

## 提交统计

- **昨日提交总数**: 112
- **提交者数量**: 57
- **主要提交者**: Po-Han Huang (NVIDIA), lihaoming45, Michael Wu

## AI分析总结

# SGLang 昨日提交分析（共 112 条提交）

## 一、主要更新类型
- **性能优化**占比最高（约 38 条）：涉及 CUDA kernel 融合、KV cache、MoE、投机解码、mem_cache 统一内存与网络传输同步栅栏、多模态编码器与哈希计算、流水线缓冲区等。
- **Bug 修复**约 37 条：覆盖 sgl-router、AMD/NPU/CPU 后端、diffusion、调度器、断连重组、layernorm 内核导入等。
- **功能新增**约 28 条：包括插件快速失败机制、web_search 工具、WeightCache 协调、Step5 稀疏注意力 FP8 KV、Ascend NPU Paged Experts、Iris 内容安全模型、Prometheus 独立 metrics 端口、Rust 服务器多模态处理等。
- **重构/CI/文档**约 9 条：disaggregation 预算统一、cookbook 文档刷新、AMD/MI325 与 Torch 2.15 试验后的 CI 恢复等。

## 二、关键变更与项目方向
- **RDMA/PD 分离与内存栅栏精细化**：多条提交围绕"只同步被网络传输或流读取器持有的内存页"展开（unified-memory 端打包 + off-stream reader event 的细粒度同步模型），直接服务高吞吐 Prefill-Decode 分离部署，减少不必要的 host 同步开销，是一套值得跟踪的体系化设计。
- **多路由与负载均衡深化**：sgl-router 涉及多节点 DP 发现、PD decode worker 优化、Kubernetes selector 校验、zlib 解压限界，补上多个健壮性与安全漏洞。
- **Diffusion 与多模态持续迭代**：常驻规划器、H2D 实测带宽驻留决策、Wan LoRA/Hunyuan3D 去噪开销降低等，图像/视频生成推理成为重要增长方向。
- **多硬件全面铺开**：NVIDIA、AMD（MI35x dflash、gfx950 融合、aiter 内核）、昇腾 NPU、Intel CPU、MUSA、SM107 均有专门修复优化，延续跨平台全栈加速路线。
- **Rust 服务器成熟化**：radix-tree 公开 Rust API、异步多模态卸载，Rust 组件正从辅助走向核心路径。
- **可观测性增强**：调度器空闲事件时间戳、Prefill bootstrap 上报、独立 metrics 端口、tracing 跳过健康检查，提升生产可监控性。

## 三、对项目的影响
- **性能收益明确**：pinned memory 优化 logprob、SM90 FP8 稀疏 prefill、Qwen3 系列 FP8 decode 提速约 4%、EAGLE 图池预分配、内存栅栏异步化均直接改善关键路径延迟与抖动。
- **稳定性与生产就绪度提升**：RL sleep mode 内存解映射前 drain、host token tables 投机分配、FlashInfer SWA 专用写缓冲、调度器 LoRA 计数与 parked 存储命中分类修复，减少长时运行中的竞态，改善多租户与缓存复用正确性。
- **生态与覆盖面扩展**：Mistral 5 部署 cookbook、SemiAnalysis 文档刷新、`SGLANG_REQUIRED_PLUGINS` 快速失败、Step5/Iris/DeepSeek-V4 等新模型能力接入，降低接入与运维成本。

## 四、值得关注的技术点
- **Breakable prefill CUDA graph**：可中断的 prefill 图持久化，减少长 prompt 场景图重编译开销，后续或推广至更多模型。
- **WeightCache 跨 rank 协调与权重缓存守护进程**：快照选择、加载验证与发布的多 rank 一致性，分布式权重缓存正进入稳定期。
- **Residency planner 实测 H2D 带宽**：以运行时测量替代静态假设做显存驻留决策，是长序列 diffusion 稳定性的关键。
- **安全修复**：trace ID 改用 OS 熵源、zlib 解压限界、PD selector 饿死拒绝，体现对生产安全的重视。
- **AI 协作研发**：大量 Claude/Devin 等 AI 协作者参与，项目已深度采用人机协作流程；测试基建仍处快速迭代（如 `eventually()` 辅助函数先加后删）。

## 五、总结
结合 README 中"LLM 与多模态模型快速推理"的定位，昨日 112 条提交在**推理性能、大规模部署（router/PD 分离/内存栅栏）、多硬件支持、多模态与 diffusion 扩展、生产级可观测性**五条主线密集推进。项目正从单点加速走向全栈可生产化，既巩固了核心引擎的性能与正确性，也为 Rust 化、breakable graph 普及和 WeightCache 完善等长期架构演进奠定了基础，进一步强化了 SGLang 作为高性能、多后端、可扩展推理引擎的竞争地位。

## 详细提交记录

### [65c616d](https://github.com/sgl-project/sglang/commit/65c616dda8456961fb2e4b1a15ab27922056f61a)

- **作者**: Shangming Cai
- **时间**: 2026-12-18T23:18:20Z
- **提交信息**: [Feat] sgl-router: Consume per-rank concrete KV-event endpoints for multi-node DP discovery (#59488)

Co-authored-by: Claude Fable 5 <noreply@anthropic.com>

### [bebab04](https://github.com/sgl-project/sglang/commit/bebab049c92cc081f75ba128efeb2ec8656823fd)

- **作者**: Yanbin Jiang
- **时间**: 2026-12-18T23:18:04Z
- **提交信息**: [Fix] [NVIDIA] mHC: Prevent a shared memory race in Hopper BF16x3 projections (#58862)

Signed-off-by: Yanbin Jiang <jybsuper@gmail.com>

### [3ccc080](https://github.com/sgl-project/sglang/commit/3ccc080c2af4b250239c45607e72f7799e316f9a)

- **作者**: metamergebot
- **时间**: 2026-12-18T23:10:59Z
- **提交信息**: [Perf] logprob: Stage the token-id index through pinned memory (#59491)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: alecsolder <alecsolder@users.noreply.github.com>

### [aac935c](https://github.com/sgl-project/sglang/commit/aac935ceb27cae4af33617bb48f0229f141f7a16)

- **作者**: Shangming Cai
- **时间**: 2026-12-18T21:30:02Z
- **提交信息**: [Fix] sgl-router: Skip BlockSizeOracle and KV subscriptions for PD decode workers (#59484)

Co-authored-by: Claude Fable 5 <noreply@anthropic.com>

### [a7fc87a](https://github.com/sgl-project/sglang/commit/a7fc87acedb246a507c4180ba891151b2249d8ea)

- **作者**: Shangming Cai
- **时间**: 2026-12-18T21:29:52Z
- **提交信息**: [Fix] sgl-router: Apply cache-affinity hit thresholds to DP-rank prefix pinning (#59483)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Claude Fable 5 <noreply@anthropic.com>

### [9b78206](https://github.com/sgl-project/sglang/commit/9b782066ee270ca9841579346d99d228d05277ea)

- **作者**: SeaAsters
- **时间**: 2026-12-18T20:57:48Z
- **提交信息**: [Fix] RL: drain the device before sleep mode unmaps memory (#51679)

Signed-off-by: SeaAsters <keine214@qq.com>
Co-authored-by: Jiajun Li <guapisolo@gmail.com>

### [e588da5](https://github.com/sgl-project/sglang/commit/e588da5fd37927266d0427c63491d06218a6dd4a)

- **作者**: Michael
- **时间**: 2026-12-18T20:53:28Z
- **提交信息**: [CI] [AMD] agentx: Declare the DRAM pool of the GLM-5.2 TP4 HiCache points (#58969)

### [b92f448](https://github.com/sgl-project/sglang/commit/b92f4482691c370d2d9f0a9fd1d75ff4d97b431e)

- **作者**: Mick
- **时间**: 2026-12-18T19:52:58Z
- **提交信息**: [CI] diffusion: Reduce single-H100 load on SRT metrics PRs and cap retries (#58855)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [44c2f12](https://github.com/sgl-project/sglang/commit/44c2f12005a9995a2d1c0d45b57439d25d8d53b6)

- **作者**: sglang-bot
- **时间**: 2026-12-18T19:22:06Z
- **提交信息**: [Chore] [AMD] monokernels: Pin sgl-amd-mono at 37ea81e8 (#59323)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [bccb72e](https://github.com/sgl-project/sglang/commit/bccb72ee1647160ff8b14958eaaa91b667773e69)

- **作者**: Mick
- **时间**: 2026-12-18T18:46:31Z
- **提交信息**: [Fix] VLM: Bound token-space Qwen3-VL video GPU preprocessing by time chunks (#57288)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: enternal111 <48542794+enternal111@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0b94cf7](https://github.com/sgl-project/sglang/commit/0b94cf75c00d132d76dcf49b8f18009cf97d1d25)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-18T18:44:42Z
- **提交信息**: [Doc] cookbook: Add Mistral 5 (Nano and Flash) deployment cookbook (#59462)

### [49ec63e](https://github.com/sgl-project/sglang/commit/49ec63e7cd64bfa106c163f792d286f0b4273197)

- **作者**: Mick
- **时间**: 2026-12-18T18:43:12Z
- **提交信息**: [Perf] vision: Pick the fastest attention kernel per shape by timing it (#57371)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0bc841a](https://github.com/sgl-project/sglang/commit/0bc841af99d2a4d603d7049ae85811603c1ef755)

- **作者**: metamergebot
- **时间**: 2026-12-18T18:43:09Z
- **提交信息**: [Refactor] hicache: Factor buffer-mode backup capacity, coverage and ready-count hooks (#59334)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: anobra <11453888+anobra@users.noreply.github.com>

### [d140bb7](https://github.com/sgl-project/sglang/commit/d140bb7b790a36c06ae5fe1a03edc92bcf6c073d)

- **作者**: Mick
- **时间**: 2026-12-18T18:34:45Z
- **提交信息**: [Fix] diffusion: Pin the mark rules around a failed device move, and correct its comment (#59203)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5 <noreply@anthropic.com>

### [fae5d9f](https://github.com/sgl-project/sglang/commit/fae5d9f1f6fcee2e051c8ac3700b646039281596)

- **作者**: KANG-HAO HSIEH
- **时间**: 2026-12-18T18:33:16Z
- **提交信息**: [Feat] plugins: Add SGLANG_REQUIRED_PLUGINS for fail-fast loading (#44444)

Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>

### [2bac5cc](https://github.com/sgl-project/sglang/commit/2bac5cc2834aba5299f7408a418af13a7ccfc093)

- **作者**: Mick
- **时间**: 2026-12-18T18:32:38Z
- **提交信息**: [Feat] diffusion: Add allocation limits, a step-count fit, and measured H2D bandwidth to the residency planner (#58535)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1d69675](https://github.com/sgl-project/sglang/commit/1d69675ac2a9a15758eb86befe889cf5708f0821)

- **作者**: Mick
- **时间**: 2026-12-18T18:31:14Z
- **提交信息**: [Fix] diffusion: Align the profiling presets with NVIDIA nightly cases (#59139)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [85364a5](https://github.com/sgl-project/sglang/commit/85364a5356794c753078b0f42063cdb2e1d8f495)

- **作者**: Mick
- **时间**: 2026-12-18T18:23:21Z
- **提交信息**: [Perf] diffusion: Reduce Wan LoRA, Hunyuan3D and LTX-2 denoising overhead (#59178)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5 <noreply@anthropic.com>

### [769143f](https://github.com/sgl-project/sglang/commit/769143f2ac843d9736fb3253cdc702a80861b19a)

- **作者**: Jimmy Shong
- **时间**: 2026-12-18T18:20:25Z
- **提交信息**: [Fix] attention: Allocate dedicated FlashInfer SWA full-CG prefill write buffer (#57821)

### [ff4cb6c](https://github.com/sgl-project/sglang/commit/ff4cb6c932e137e31fa4ad925bb167f421827eae)

- **作者**: Shangming Cai
- **时间**: 2026-12-18T18:03:54Z
- **提交信息**: [Fix] sgl-router: Reject PD selectors that provably starve a pool (#59363)

### [7d0a323](https://github.com/sgl-project/sglang/commit/7d0a32314eab156d0edd8493f992b96423972e78)

- **作者**: Guodong Liao
- **时间**: 2026-12-18T18:03:37Z
- **提交信息**: [Fix] sgl-router: Bound zlib decompression in /v1/responses decode_reasoning_state (#56970)

Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [59b0bdd](https://github.com/sgl-project/sglang/commit/59b0bdd2070e24eee6862559fd4a785e8861975e)

- **作者**: Bingxu Chen
- **时间**: 2026-12-18T17:13:26Z
- **提交信息**: [Chore] [AMD] aiter: Bump the gfx942/gfx950 pin to 620fdaac5, keeping rocm720 on 285579b62 (#59386)

### [257487d](https://github.com/sgl-project/sglang/commit/257487d0668424b8d85aa802b4c7c262ab529d58)

- **作者**: Bingxu Chen
- **时间**: 2026-12-18T17:12:17Z
- **提交信息**: [Fix] [AMD] dsa: Round the prefill filter's head sum as the installed FlyDSL does (#59173)

### [68b9a08](https://github.com/sgl-project/sglang/commit/68b9a08c69208d0688c0116051f471cb57ab5bf0)

- **作者**: Bingxu Chen
- **时间**: 2026-12-18T17:10:24Z
- **提交信息**: [Fix] [AMD] dsv4: Keep the FlyDSL decode's AGPR budget under flydsl 0.5.5 (#59167)

### [776e026](https://github.com/sgl-project/sglang/commit/776e02684ee57608a105dd4d81ac7f6bf15677b9)

- **作者**: Xueshen Liu
- **时间**: 2026-12-18T17:02:24Z
- **提交信息**: [Feat] cuda-graph: Persist breakable prefill graphs (#54256)

Signed-off-by: Xueshen Liu <liuxs@umich.edu>
Co-authored-by: nsd9696 <nsd26534613@gmail.com>

### [e555245](https://github.com/sgl-project/sglang/commit/e555245e1972090c58ad6779e9319182acb87cde)

- **作者**: Bowen Wang
- **时间**: 2026-12-18T15:28:55Z
- **提交信息**: [Fix] mm: Split Intern-S2-preview video grids per frame in get_rope_index (#58223)

Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [5a035f7](https://github.com/sgl-project/sglang/commit/5a035f770d05384acb2df7b29459a6479859d50f)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-18T14:05:48Z
- **提交信息**: [Fix] test: Return SimpleNamespace from serving_chat_class stub in test_metrics_server (#59406)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [67ea398](https://github.com/sgl-project/sglang/commit/67ea39829bbda3402639845b8765d10962896b03)

- **作者**: tzh-xs
- **时间**: 2026-12-18T13:58:09Z
- **提交信息**: [Perf] [NPU] dsa: Fuse indexer Q/K preprocessing with early TP query sharding (#57840)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [2ec2a9f](https://github.com/sgl-project/sglang/commit/2ec2a9f7383f2a72a5caa749a1a64f041a8b035e)

- **作者**: Dan Jiang
- **时间**: 2026-12-18T13:53:23Z
- **提交信息**: [Perf] [NVIDIA] minimax-m3: SM90 FP8-KV sparse prefill attention, dense paths (#55236)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [be4b223](https://github.com/sgl-project/sglang/commit/be4b223a7f1118ae1234e176463fedb1d1319fbe)

- **作者**: Michael Wu
- **时间**: 2026-12-18T13:53:12Z
- **提交信息**: [Perf] paged-experts: fuse copying missing experts with MoE kernels (Triton and Marlin) (#51471)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [7cd5ccd](https://github.com/sgl-project/sglang/commit/7cd5ccd2d596002b42818d8202f621cc29298949)

- **作者**: Yucheng Hu
- **时间**: 2026-12-18T13:52:24Z
- **提交信息**: [Perf] [NVIDIA] deepseek_ocr: Fuse the SAM global-block relative-position attention (#56176)

### [1b5f5ed](https://github.com/sgl-project/sglang/commit/1b5f5ede5872faee09f8cc1dba4938322f381d34)

- **作者**: ericligit05
- **时间**: 2026-12-18T13:52:15Z
- **提交信息**: [Perf] [NVIDIA] moe: Speed up Qwen3-30B-A3B and Qwen3.6-35B-A3B FP8 decode on H100 by 4% (#57302)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [4c991be](https://github.com/sgl-project/sglang/commit/4c991be81c836b6b326e46a2f3a2b901a2d3c3b5)

- **作者**: liujiang
- **时间**: 2026-12-18T13:45:43Z
- **提交信息**: [Fix] kimi_linear: Pass native block_sparse_moe and shared_experts prefixes for quantization matching (#55920)

Co-authored-by: Antigravity <antigravity@google.com>

### [31c6a70](https://github.com/sgl-project/sglang/commit/31c6a70e10483ab517b29c68cfa82a74009202be)

- **作者**: Cheng Wan
- **时间**: 2026-12-18T13:06:59Z
- **提交信息**: [Refactor] disaggregation: Unify PD decode preallocation budgets (#59392)

### [d9b9622](https://github.com/sgl-project/sglang/commit/d9b9622b938a1b076760b0d0b6e23637a0b898a9)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-18T12:26:28Z
- **提交信息**: [Perf] [SM107] model/ergo: Add persistent experts and split-K GEMM table (#57731)

Co-authored-by: Liqiang Lu <liqiangl@nvidia.com>

### [27a13de](https://github.com/sgl-project/sglang/commit/27a13de4f37a31caf0f960e2582ea06b7a48c79c)

- **作者**: Jiajun Li
- **时间**: 2026-12-18T11:42:54Z
- **提交信息**: [Feat] model/ergo: Support Hopper (SM90) MXFP4 Marlin W4A16 and DP attention all-reduce EP (#58158)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [9bc1c8d](https://github.com/sgl-project/sglang/commit/9bc1c8d17a6abc4617c854dcd818123d806ba502)

- **作者**: Brian
- **时间**: 2026-12-18T11:31:01Z
- **提交信息**: [Feat] entrypoints: Enable native web_search and web_fetch for /v1/chat/completions (#57386)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [70dae2b](https://github.com/sgl-project/sglang/commit/70dae2b0a60d93d4a1d76022d7a0fffe22b09ca9)

- **作者**: Alan Tang
- **时间**: 2026-12-18T10:02:05Z
- **提交信息**: [Fix] sgl-router: Reject equivalent Kubernetes PD selectors with repeated terms (#57703)

Signed-off-by: Alan Tang <jmtangcs@gmail.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5 <noreply@anthropic.com>

### [99420f1](https://github.com/sgl-project/sglang/commit/99420f1ad6be9c46c4b953b60d09c37ba66c63a8)

- **作者**: Mick
- **时间**: 2026-12-18T09:21:15Z
- **提交信息**: [Fix] server-args: Reserve VLM memory for DeepSeek-V4.1's vision tower (#58561)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [21ca13c](https://github.com/sgl-project/sglang/commit/21ca13c05483cad6c23d54a2276705f845b16507)

- **作者**: ashwini rathi
- **时间**: 2026-12-18T09:20:02Z
- **提交信息**: [CI] auto-bisect: Blame the only commit that changes the identifier named in the error (#59130)

### [1b00805](https://github.com/sgl-project/sglang/commit/1b00805329400164b158b20371dc7a962aabded5)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-18T09:15:48Z
- **提交信息**: [Doc] cookbook: Recommend fastokens for long Kimi K3 and K3.1 Pro prompts (#59313)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [5c9fe93](https://github.com/sgl-project/sglang/commit/5c9fe937312fb19af0b6dad49ebb855e4504abfb)

- **作者**: Richard Wang
- **时间**: 2026-12-18T09:14:17Z
- **提交信息**: [Doc] docs: Polish site-wide layout, accessibility, icons, and configs (#59225)

Co-authored-by: Zijie Xia <zijie.xia@radixark.ai>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [99092dd](https://github.com/sgl-project/sglang/commit/99092dd9cb88c3b6bb8dc288ea2e31ce6e0ee6d3)

- **作者**: 黄孝君
- **时间**: 2026-12-18T08:39:15Z
- **提交信息**: [CI] [NPU] docker: Update NPU dependencies and fix installation order (#59076)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [07dc270](https://github.com/sgl-project/sglang/commit/07dc270445bbab3e4ebe514476ad28f4eee50cfb)

- **作者**: Devashish Lal
- **时间**: 2026-12-18T07:46:57Z
- **提交信息**: [Fix] mem_cache: Support host token tables in speculative KV allocation (#58012)

### [0a3a8b3](https://github.com/sgl-project/sglang/commit/0a3a8b386d0f1950a945e154b0cf727660161db8)

- **作者**: Kevin Mi
- **时间**: 2026-12-18T07:41:24Z
- **提交信息**: [Perf] [AMD] dflash: Kimi-K3.1 MI35x runtime master with draft KV and conv fusions (#56178)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8fb10fd](https://github.com/sgl-project/sglang/commit/8fb10fdede8a17f340423ebf39a7f51e970c20af)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-18T07:35:38Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches with InferenceX main and 10 open PRs (#59297)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [7186d90](https://github.com/sgl-project/sglang/commit/7186d906a983d35efa2e65f0e41d80ab0f33a8fc)

- **作者**: Bingxu Chen
- **时间**: 2026-12-18T07:31:52Z
- **提交信息**: [Fix] [AMD] aiter: DeepSeek-V4 TP4's shared-expert down_proj at M=177..192 takes a CK kernel that accepts a column-major x_scale (#56663)

Co-authored-by: kk <43161300+kkHuang-amd@users.noreply.github.com>

### [423f14d](https://github.com/sgl-project/sglang/commit/423f14de0540394e5188a1d29de1123f7ece46c8)

- **作者**: YAMY
- **时间**: 2026-12-18T07:24:57Z
- **提交信息**: [Perf] spec: presize the EAGLE post-verify graph pool for the largest batch (#51067)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ddd804d](https://github.com/sgl-project/sglang/commit/ddd804d4672a6a698f290d28d3d68869c85dd53c)

- **作者**: Bowen Wang
- **时间**: 2026-12-18T07:13:04Z
- **提交信息**: [Perf] mm: Tokenize the GLM-V image prompt while the images are prepared (#57905)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [3bbde8f](https://github.com/sgl-project/sglang/commit/3bbde8f18bced06a74fc4654444cc713063d44f9)

- **作者**: Shunkangz
- **时间**: 2026-12-18T07:10:37Z
- **提交信息**: [Feat] WeightCache: Coordinate snapshot selection, load validation, and publication across ranks (#57978)

### [fbffa44](https://github.com/sgl-project/sglang/commit/fbffa4487bef97e50a5657ff475794935f86007c)

- **作者**: Wzy
- **时间**: 2026-12-18T07:05:28Z
- **提交信息**: [Test] [NPU] granite-4.2: Add NPU manual test and weight path (#54341)

### [4bf185b](https://github.com/sgl-project/sglang/commit/4bf185b658e2767917478ddd934a29bf824c9da1)

- **作者**: Ritik Dhiranan
- **时间**: 2026-12-18T06:48:56Z
- **提交信息**: [Fix] CPU: Group CPUs by CBB only when lscpu lists an L3 (#57083)

Signed-off-by: coderfornow <RitikDhiranan@icloud.com>

### [adda3ca](https://github.com/sgl-project/sglang/commit/adda3cac780823613a2cc06d548063242a81ca63)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-18T06:14:13Z
- **提交信息**: [Fix] dflash: Guard split TRT-LLM MHA draft KV pages (#56204)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [29db6cf](https://github.com/sgl-project/sglang/commit/29db6cf7d1c8c5e87c8e334bac90daa2f1b27846)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-18T06:12:41Z
- **提交信息**: [Fix] deepseek-v4.1: Recompute MoE shard counts for eager SWA tails (#56529)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [1b763b3](https://github.com/sgl-project/sglang/commit/1b763b34c3c2f9ead0a2ea32bd509a63d1506048)

- **作者**: NVShreyas
- **时间**: 2026-12-18T06:11:39Z
- **提交信息**: [Feat] nemotron_shortcut: Support the breakable prefill CUDA graph (#58105)

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [ed76b4e](https://github.com/sgl-project/sglang/commit/ed76b4ef376879f2e0b61d8078761549f29eb865)

- **作者**: Ma Mingfei
- **时间**: 2026-12-18T06:09:09Z
- **提交信息**: [Feat] [Intel] GLM-5.3-Flash: [1/N] Support KDA decode and target verify on CPU (#54628)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [1f44afc](https://github.com/sgl-project/sglang/commit/1f44afc8c9f3fb44a487fb647fda3bbd9534aeda)

- **作者**: team-ai-agent
- **时间**: 2026-12-18T05:55:36Z
- **提交信息**: [Fix] [CPU] kernels: Add 160/192-expert specializations to CPU MoE TopK kernels (#56310)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Xinguo Zhu <xinguo.zhu@intel.com>
Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [9c4a6bf](https://github.com/sgl-project/sglang/commit/9c4a6bff7d16db966b6715c5ffdc3ca4a83ddbca)

- **作者**: Neil Gollapudi
- **时间**: 2026-12-18T05:36:13Z
- **提交信息**: [Feat] disaggregation: Preserve watermark state across prefill and decode (#56416)

Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [79ffdba](https://github.com/sgl-project/sglang/commit/79ffdba249a1ce1a06fb40518ab3c994e0666239)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-18T05:35:32Z
- **提交信息**: [Refactor] mm: Remove defensive getattr calls from #55855 (#58830)

### [353db6c](https://github.com/sgl-project/sglang/commit/353db6c6f017a5742c8367c52cdce7c8d21ee7ea)

- **作者**: ryanguoRGBB
- **时间**: 2026-12-18T05:26:43Z
- **提交信息**: [Fix] tracing: Generate 128-bit trace IDs from the OS entropy pool (#54797)

Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [704670c](https://github.com/sgl-project/sglang/commit/704670cdc9e60c13772bfc50020ec3e349715444)

- **作者**: Yuxingwang-intel
- **时间**: 2026-12-18T05:09:05Z
- **提交信息**: [Fix] [Intel] gemma4: Fix router RMSNorm scaling on CPU (#55186)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [c5799f2](https://github.com/sgl-project/sglang/commit/c5799f2979c36bb56b49514fa07c742ba20801e8)

- **作者**: wuyaole
- **时间**: 2026-12-18T05:00:56Z
- **提交信息**: [Feat] hicache: Trace L3 token reuse at prefill admission (#54682)

Signed-off-by: wuyaole <112309453+LeslieWylie@users.noreply.github.com>
Co-authored-by: wuyaole <112309453+LeslieWylie@users.noreply.github.com>

### [347e5af](https://github.com/sgl-project/sglang/commit/347e5af45bb3bccf7c3a6a902ea586b7715e86c1)

- **作者**: ryanguoRGBB
- **时间**: 2026-12-18T05:00:29Z
- **提交信息**: [Feat] tracing: Don't trace health checks (#54795)

Co-authored-by: Claude Opus 5.5 (1M context) <noreply@anthropic.com>

### [b48a7e5](https://github.com/sgl-project/sglang/commit/b48a7e5f90ead517bc78f48514902adfbcb85b11)

- **作者**: Rishi Vinodkumar
- **时间**: 2026-12-18T05:00:10Z
- **提交信息**: [Fix] weight_cache: Honor all-reduce settings in the daemon (#58570)

Signed-off-by: Rishi Vinodkumar <rvinodkumar@nvidia.com>

### [4d7bc44](https://github.com/sgl-project/sglang/commit/4d7bc443e1a53ed2e24e74f3107656550d1c8adf)

- **作者**: Weiliang Liu
- **时间**: 2026-12-18T04:53:12Z
- **提交信息**: [Fix] layernorm: Allow one BF16 rounding step in the grouped Gemma RMSNorm test (#59255)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>

### [8ccc881](https://github.com/sgl-project/sglang/commit/8ccc88111f685ffd3412eb4e380abf812b613804)

- **作者**: metamergebot
- **时间**: 2026-12-18T03:59:55Z
- **提交信息**: [Perf] mem_cache: Fence only the pages a stream reader holds when packing unified-memory ends (#59233)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: minosfuture <minosfuture@users.noreply.github.com>

### [f0baa10](https://github.com/sgl-project/sglang/commit/f0baa10cc9bc4c31fe9bb5ad641ac3b158920134)

- **作者**: metamergebot
- **时间**: 2026-12-18T03:47:53Z
- **提交信息**: [Test] test: Drop the eventually() unit test (#59226)

Co-authored-by: hanming-lu <hanming-lu@users.noreply.github.com>
Co-authored-by: cctry <cctry@users.noreply.github.com>

### [c64c95c](https://github.com/sgl-project/sglang/commit/c64c95c1c902f389e13066a9c8d5023e134e6116)

- **作者**: Michael
- **时间**: 2026-12-18T03:47:16Z
- **提交信息**: [CI] [AMD] ci: Mount the persistent CI data cache on MI325 runners (#58893)

### [20cb393](https://github.com/sgl-project/sglang/commit/20cb393cd01d1ced43258cd196cf0c78c21d54a0)

- **作者**: Yuhao Yang
- **时间**: 2026-12-18T03:41:21Z
- **提交信息**: [Feat] step5: Support fp8_e4m3 KV cache for Step5 sparse attention (#59163)

### [7de03ee](https://github.com/sgl-project/sglang/commit/7de03ee1d9df6fbc1c8d7a7f71dc064db094a679)

- **作者**: Yuhao Yang
- **时间**: 2026-12-18T03:39:45Z
- **提交信息**: [Feat] step5: Add Vision Encoder support for Step5ForConditionalGeneration (#59162)

### [984129b](https://github.com/sgl-project/sglang/commit/984129bcd448f47d8d62961369c58f053489166c)

- **作者**: Kulikov Artem
- **时间**: 2026-12-18T03:31:38Z
- **提交信息**: [Feat] [NPU] moe: Add eager Paged Experts support on Ascend (#51878)

Co-authored-by: TamirBaydasov <mr.jeijy@gmail.com>
Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [fffc450](https://github.com/sgl-project/sglang/commit/fffc4505ff82ff5d6e221854ee78591147460cdb)

- **作者**: Hsiu-Chun, Hung
- **时间**: 2026-12-18T03:30:41Z
- **提交信息**: [Perf] [AMD] qwen3.5: Fuse self-attn prepare on gfx950 (norm+RoPE+gate) (#45529)

Co-authored-by: Hung <Emmanuel0612@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Nikolai Protasov <Nikolai.Protasov@amd.com>
Co-authored-by: Nikolai Protasov <nprotaso@amd.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Bingxu Chen <bingxche@amd.com>

### [627ebb2](https://github.com/sgl-project/sglang/commit/627ebb25dd1a91fe8bb1f57a540e543ed2a89569)

- **作者**: lihaoming45
- **时间**: 2026-12-18T03:30:33Z
- **提交信息**: [Doc] [NPU] cookbook: Document Ascend Docker setup for DeepSeek-V4.1 Flash-1214 (#58925)

Signed-off-by: Haoming Li <lihao.ming@163.com>

### [02f1f80](https://github.com/sgl-project/sglang/commit/02f1f80b6a85f2b7f58dbaa91d488eaae3182bc5)

- **作者**: Jianliang Qi
- **时间**: 2026-12-18T02:36:25Z
- **提交信息**: [Fix] disaggregation: Bound the connect phase of the retract rebootstrap POST (#49445)

Signed-off-by: Jianliang Qi <jianliang5669@gmail.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5 <noreply@anthropic.com>

### [fa00170](https://github.com/sgl-project/sglang/commit/fa00170c806287785a0d2c579caf2e2a5d05e447)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-18T02:35:21Z
- **提交信息**: Revert "[Fix] kernels: Import register_kernel and KernelSpec in the layernorm…" (#59248)

### [d0292ad](https://github.com/sgl-project/sglang/commit/d0292adbdb40a673434a27843c95563a3bbddd33)

- **作者**: Jimmy Shong
- **时间**: 2026-12-18T02:34:54Z
- **提交信息**: [Feat] models: Add BeamForTokenClassification for Iris Content Guard (#57823)

### [6246a2e](https://github.com/sgl-project/sglang/commit/6246a2e634a321cc941a03e8751b36c960f55751)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-18T02:30:05Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches with InferenceX main and 10 open PRs (#59246)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [fdbe2e9](https://github.com/sgl-project/sglang/commit/fdbe2e91d8bba884f7473c7ce777fce79fd279d7)

- **作者**: hansthetwo
- **时间**: 2026-12-18T02:25:08Z
- **提交信息**: [Fix] kernels: Import register_kernel and KernelSpec in the layernorm… (#59124)

Co-authored-by: hansthetwo <1850039829@qq.com>

### [6d7d888](https://github.com/sgl-project/sglang/commit/6d7d88809523f1d9a438c8da8b5442bfdb517e60)

- **作者**: Ying_Zhou
- **时间**: 2026-12-18T02:23:52Z
- **提交信息**: [Fix] [MUSA] diffusion: Restore explicit FSDP inference (#58940)

Co-authored-by: R0CKSTAR <yeahdongcn@gmail.com>

### [3da2d87](https://github.com/sgl-project/sglang/commit/3da2d87be35676379992655c058729317adeadf9)

- **作者**: Ying_Zhou
- **时间**: 2026-12-18T02:23:32Z
- **提交信息**: [Refactor] [MUSA] attention: Move the FP32 FA3 helper into the kernel layer (#58921)

Co-authored-by: yingzhou-bjtu <yingzhou-bjtu@users.noreply.github.com>
Co-authored-by: R0CKSTAR <yeahdongcn@gmail.com>

### [4435b08](https://github.com/sgl-project/sglang/commit/4435b081360afb23e59dc34b15a37ff3b006c976)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-18T02:01:02Z
- **提交信息**: [CI] Restore persistent runner environments after the Torch 2.15 trial (#59223)

Revert the temporary per-job USE_VENV setting in eight CUDA workflows so persistent runners can reuse installed dependencies.

### [dda0747](https://github.com/sgl-project/sglang/commit/dda074702d4a14fb2952c5975d2c7d6353f4d8d5)

- **作者**: amote-i
- **时间**: 2026-12-18T01:27:45Z
- **提交信息**: [Doc] [NPU] docs: fix issues found by aidd (#59063)

### [405192e](https://github.com/sgl-project/sglang/commit/405192e3fd0ecdc1c429e72d3ace0754a690e306)

- **作者**: Nirava
- **时间**: 2026-12-18T01:27:21Z
- **提交信息**: [Test] [NPU] models: Add Cosmos3-Nano Reasoner NPU test case (#54305)

### [74e8b1e](https://github.com/sgl-project/sglang/commit/74e8b1e41907998ea309bad9a38775ce3aabc4aa)

- **作者**: Shunkangz
- **时间**: 2026-12-18T01:26:35Z
- **提交信息**: [CI] WeightCache: Expand the weight-cache-daemon rerun group (#59048)

### [c812bad](https://github.com/sgl-project/sglang/commit/c812badcfb2b5c36d1675cd6a59c3c4005d0cb04)

- **作者**: qwegugugaga
- **时间**: 2026-12-18T01:26:03Z
- **提交信息**: [Doc] [NPU] docs: Add FAQ entries for libhccl import failure and missing python3-dev headers (#54880)

### [9126ea6](https://github.com/sgl-project/sglang/commit/9126ea6caa9b1e4fd344dc4856f88dcc7b345235)

- **作者**: Shangming Cai
- **时间**: 2026-12-18T01:18:42Z
- **提交信息**: [Doc] sgl-router: Update EXAMPLES.md for the affinity-load-factor default of 4 (#59228)

Co-authored-by: Claude Fable 5 <noreply@anthropic.com>

### [7959978](https://github.com/sgl-project/sglang/commit/795997887236586f965c1422fc89622acbc207fb)

- **作者**: Andrew Belunov
- **时间**: 2026-12-18T01:14:35Z
- **提交信息**: [Feat] processor: Lower DeepSeek-V4/V4.1 forced tool calls and strict tools to their xgrammar model tags (#56831)

### [b7b7727](https://github.com/sgl-project/sglang/commit/b7b7727686cbabff55741a970831ab6f140542b9)

- **作者**: Shangming Cai
- **时间**: 2026-12-18T01:03:39Z
- **提交信息**: [Perf] sgl-router: Raise the default --affinity-load-factor to 4 and document tuning (#59195)

### [0f8c095](https://github.com/sgl-project/sglang/commit/0f8c09569d4af7c39c17c4b7a2fcc7f6ac1b72c1)

- **作者**: shyeh25
- **时间**: 2026-12-18T01:02:14Z
- **提交信息**: [Feat] disaggregation/mooncake: Gather SWA and draft-ring head slices on GPU for TP-up (#58299)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [2645356](https://github.com/sgl-project/sglang/commit/26453563b21348f951f08fe8cd621a5b528874ed)

- **作者**: Mick
- **时间**: 2026-12-18T00:30:27Z
- **提交信息**: [Chore] diffusion: Retire the deprecated eager benchmark flag (#59135)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [acf6329](https://github.com/sgl-project/sglang/commit/acf6329a6856fce753368b2b9a0ec461f7a83a73)

- **作者**: Mick
- **时间**: 2026-12-18T00:29:28Z
- **提交信息**: [Fix] diffusion: Log per-shard direct I/O retries at debug level (#59138)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [112f65a](https://github.com/sgl-project/sglang/commit/112f65abe65fe2d3a293687777d5b40880b0d601)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:28:53Z
- **提交信息**: [Feat] model-runner: Fence shared graph-pool memory behind off-stream reader events (#59170)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: minosfuture <minosfuture@users.noreply.github.com>

### [36ccdeb](https://github.com/sgl-project/sglang/commit/36ccdebdb9a5a2c795bba6fcb860f80632e826ba)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:28:41Z
- **提交信息**: [Fix] entrypoints: Surface the refused request field as param on /generate errors (#59084)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: raedle <raedle@users.noreply.github.com>

### [ed432db](https://github.com/sgl-project/sglang/commit/ed432dbb0998f16e877afdcfe6de1b9b89f50080)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:28:30Z
- **提交信息**: [Fix] scheduler: Count a LoRA as running only once its request is admitted; classify parked storage hits by bootstrap state (#59068)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: 842974287 <842974287@users.noreply.github.com>

### [6961b62](https://github.com/sgl-project/sglang/commit/6961b628320e9ff8d0e8f52198f64e0a4e87c6dd)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:28:20Z
- **提交信息**: [Feat] scheduler: Accept an event timestamp in record_scheduler_idle (#59184)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: minosfuture <minosfuture@users.noreply.github.com>

### [eb24774](https://github.com/sgl-project/sglang/commit/eb24774cc09ff6e2ed6e2a2016e75063a9429405)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:28:04Z
- **提交信息**: [Fix] mem_cache: Keep a leaf's Full host copy when finding host room for its SWA copy (#59194)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [f5b87b1](https://github.com/sgl-project/sglang/commit/f5b87b1cf8ec69119dff357cf172d50e5acd50f6)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:27:19Z
- **提交信息**: [Refactor] pp: Overridable hooks for the output-exchange order and copy-stream fence (#59188)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: minosfuture <minosfuture@users.noreply.github.com>

### [cfd22ce](https://github.com/sgl-project/sglang/commit/cfd22ceac02353df34f05421fc46cf2d20892c93)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:24:41Z
- **提交信息**: [Feat] rust-server: Process a request's multimodal input without a /generate (#58887)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [bce8dd4](https://github.com/sgl-project/sglang/commit/bce8dd44ed6a217c3fe6bae6dafc267585ecc166)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:23:51Z
- **提交信息**: [Perf] multimodal: Skip the encoder-dtype cast for media that lies outside the current extend (#58980)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: charlotte12l <charlotte12l@users.noreply.github.com>

### [4ce8543](https://github.com/sgl-project/sglang/commit/4ce85433bc41628335b75bca9e5df45fc1e99e6c)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:23:43Z
- **提交信息**: [Perf] pd: Queue a last KV send's host index copies before its forward launches (#58966)

Co-authored-by: Hanming Lu <69857889+hanming-lu@users.noreply.github.com>
Co-authored-by: charlotte12l <38244988+charlotte12l@users.noreply.github.com>

### [65b60ac](https://github.com/sgl-project/sglang/commit/65b60ac381f9583dcff721f91976899651581741)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:22:59Z
- **提交信息**: [Feat] rust-server: Async multimodal offload, ingress context and status-carrying media/abort errors (#58880)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: 842974287 <842974287@users.noreply.github.com>

### [4940e06](https://github.com/sgl-project/sglang/commit/4940e066a7200a4bf3f98430c63eb26227ff3150)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:20:40Z
- **提交信息**: [Feat] disaggregation: Report prefill bootstrap requests that decode has reserved KV for (#58949)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: ByronHsu <ByronHsu@users.noreply.github.com>
Co-authored-by: hanming-lu <hanming-lu@users.noreply.github.com>

### [ef2f9ef](https://github.com/sgl-project/sglang/commit/ef2f9ef57e1f03090611da07eabb45e95e98a671)

- **作者**: Mick
- **时间**: 2026-12-18T00:20:13Z
- **提交信息**: [Doc] cookbook: Unify diffusion action policy quick starts (#59204)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1fc1c9e](https://github.com/sgl-project/sglang/commit/1fc1c9e7f4352007bb0089f5ff75a26ef3919013)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:18:55Z
- **提交信息**: [Feat] metrics: Add --metrics-server-port to serve Prometheus /metrics on a dedicated port (#58549)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: jihuiyang <jihuiyang@users.noreply.github.com>

### [4ac54be](https://github.com/sgl-project/sglang/commit/4ac54be4b6d32f02e71da86e44b3e85468cca445)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:18:47Z
- **提交信息**: [Perf] multimodal: Cap the parallel BLAKE3 digest at 4 threads above 2 MiB (#58961)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: hl475 <hl475@users.noreply.github.com>
Co-authored-by: luccafong <luccafong@users.noreply.github.com>

### [7b00995](https://github.com/sgl-project/sglang/commit/7b009959d085ed3be447b7e99e9cbd6ae7386dd5)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:18:36Z
- **提交信息**: [Feat] radix-tree: Public Rust API for extending the tree core from another crate (#58878)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [a3b72fd](https://github.com/sgl-project/sglang/commit/a3b72fd10077708d1db90f154606f34e06002aae)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:18:26Z
- **提交信息**: [Perf] mem_cache: Back up and restore a retracted request's unified KV without a host sync (#58896)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>

### [c3597d6](https://github.com/sgl-project/sglang/commit/c3597d6200bcdd8e70d8f1697bd6d4ff669979f7)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:18:15Z
- **提交信息**: [Perf] mem_cache: Pack unified-memory ends on the device around rows a network transfer still holds (#58889)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>

### [f1b3cc7](https://github.com/sgl-project/sglang/commit/f1b3cc7fec6ae12f2ca62530e0ceb8c85db42108)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:18:05Z
- **提交信息**: [Perf] pp: Size non-first-stage prefill graph proxy buffers to per-rank rows (#58879)

Co-authored-by: Hanming Lu <69857889+hanming-lu@users.noreply.github.com>
Co-authored-by: minosfuture <minosfuture@users.noreply.github.com>

### [84e7f08](https://github.com/sgl-project/sglang/commit/84e7f08d766a5977d80b936480af8a99a489f186)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:17:54Z
- **提交信息**: [Test] test: Add an eventually() helper and poll instead of sleeping in five tests (#58874)

Co-authored-by: Hanming Lu <hanming-lu@users.noreply.github.com>
Co-authored-by: cctry <cctry@users.noreply.github.com>

### [3607cdc](https://github.com/sgl-project/sglang/commit/3607cdcc4322bc88d98150ee6b5e2e93069b9693)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:17:43Z
- **提交信息**: [Feat] spec: Keep decode rounds without draft proposals out of the draft acceptance statistics (#58884)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: qandrew <qandrew@users.noreply.github.com>

### [0b17595](https://github.com/sgl-project/sglang/commit/0b17595787ff0c033923fba6d39c38b233d1c9cf)

- **作者**: metamergebot
- **时间**: 2026-12-18T00:17:35Z
- **提交信息**: [Fix] dp-attention: Fill the idle rank's dummy extend on device instead of from host lists (#58876)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: oulgen <oulgen@users.noreply.github.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-19
**监控日期**: 2026-12-18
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


**报告日期**: 2026-12-19
**监控日期**: 2026-12-18
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99117
- **最后更新**: 2026-12-19T00:05:45Z

## 提交统计

- **昨日提交总数**: 74
- **提交者数量**: 61
- **主要提交者**: big_yellow_duck, Robert Shaw, Mikko Tukiainen

## AI分析总结

# vLLM 昨日提交分析（共 74 条）

## 1. 主要更新类型

- **Bug 修复**约占三分之一到近半，集中在投机解码、多模态、KV 缓存/外推内存连接器、Kernel 与 CI 等模块；
- **性能优化**占比显著，涉及 GPU 算子、稀疏注意力、MXFP8/MXFP4 量化、ROCm/XPU 后端及硬件专属调优；
- **功能新增**包括新模型（Mistral 5 NemoChonk、ERNIE 4.5 VL、Qwen4Exp）、EPLB 负载均衡、pooling 支持、RL 辅助输出 top-k logprobs 等；
- **重构与工程化**涉及 CUDA 架构选择重构、KV 连接器代码拆分、KVCache 布局委托、Docker 分层构建等。

## 2. 关键变更点与项目方向的关系

- **投机解码（Spec Decode）持续深化**：Gemma4 MTP 配置修复、早退出 draft 计数避免 GPU 同步、LiLiCorr 配置格式、Qwen4Exp 的 DSpark/DFlash 启用、draft_early_exit 文档化，直接服务"快速低成本"目标。
- **Rust 前端密集迭代**：logprobs 输出、DeepSeek V4 模板渲染、pooling 支持、错误信息改进、静态 DP LoRA 对齐，以及单节点 DP1 直接运行 EngineCore 的实验，表明 Python 与 Rust 前端功能对齐是当前重点。
- **KV 缓存与外推内存连接器（MoRIIO/UMBP/Mooncake/EC NIXL）**大量修复与重构——Mooncake 预留失败隔离、NIXL 遥测容错、读取校验、null block 写入约定的连续加固，支撑长上下文与 PD 分离部署，也说明该功能近期使用量上升、正处快速迭代期。
- **多硬件生态**：AMD ROCm（AITER v0.1.32）、Intel XPU、NVIDIA 多代架构（SM107、MI300X/MI350、gfx950）、H20 FP8 MoE 融合配置均有专属优化，体现多平台战略。

## 3. 对项目的影响和潜在意义

- 流式引擎 draining 可重试错误、EngineCore 致命关机传播等修复提升生产环境鲁棒性；构建系统要求 CUDA 12.8+ 并重构架构选择，换取长期可维护性但提高环境门槛。
- 安全性方面 EC NIXL 读取校验、embedding 损坏防护、fused_add_rms_norm 形状校验强化了分布式连接与融合算子的可信性。
- CI 镜像分层优化（-1.7G/10.9G）直接改善开发迭代速度；大量 AI 协作者参与反映自动化辅助开发已成常态。

## 4. 值得关注的技术点

- **GLM-5.3 Hopper 专用 decode** 带来 15.3% 端到端吞吐提升；
- **H20 block-FP8 fused MoE** 针对 Qwen3.5-397B 达 2.0x 加速，展示大规模 MoE 部署支持；
- split-K batch-invariant matmul、FP8 查询稀疏 MLA prefill、fused SwiGLU FP8 部分 batch 支持等算子级优化；
- FlashInfer tuning 跨 launch 参数复用，避免重复调优开销；
- int32 行偏移溢出修复（MiniMax-M3）是典型隐性精度陷阱；
- top-k logprobs 的 vocab-parallel 传递补齐 RL 后训练并行语义；
- 非 MLA 滑窗组前缀命中与 range_aware MultiConnector 展示混合模型 KV 路由复杂性。

## 5. 对项目发展的整体影响

这批提交印证 vLLM 正沿 README"易用、快速、低成本服务"路线推进：以投机解码与算子优化压低推理成本，以 Rust 前端与多硬件后端扩大覆盖面，以 KV 连接器与安全修复夯实分布式长上下文基础设施。整体看，项目正从功能扩张期转向"新功能 + 快速修复"并行的成熟运营模式，性能前沿与生产级稳定性同步加强，外推内存与 Rust 前端是下阶段最值得关注的两个方向。

## 详细提交记录

### [60ff48e](https://github.com/vllm-project/vllm/commit/60ff48ebfcb87e258daf392c6ca78916e521dcc6)

- **作者**: Xuwei Yang
- **时间**: 2026-12-18T23:14:34Z
- **提交信息**: [Bugfix][Test][Mooncake] Remove redundant @patch shadowing monkeypatch in unit tests (#73718)

Signed-off-by: CAICAIIs <3360776475@qq.com>

### [a3b7c24](https://github.com/vllm-project/vllm/commit/a3b7c249ee8923e2c1382d20953c7dcead7d295e)

- **作者**: Hoang Nguyen
- **时间**: 2026-12-18T22:33:33Z
- **提交信息**: [Bugfix][Spec Decode] Don't swap the Gemma4 MTP draft into the target's VllmConfig (#56936)

Signed-off-by: Hoang Nguyen Tien <hoang.nguyentien.2601@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e96f2ae](https://github.com/vllm-project/vllm/commit/e96f2ae050dd4411eab193f44fc6db4610b0ed89)

- **作者**: Sherif Waly
- **时间**: 2026-12-18T22:08:39Z
- **提交信息**: [KV Offload] Store finish-time checkpoints with eager SimpleCPUOffload (#70835)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5cfce14](https://github.com/vllm-project/vllm/commit/5cfce1479f577eb689ae05ee850be5a26627b04f)

- **作者**: mispa-ms
- **时间**: 2026-12-18T21:57:02Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: restore the B300 PD preset to SemiAnalysisAI/InferenceX#5108 (#75066)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1bd35fc](https://github.com/vllm-project/vllm/commit/1bd35fc709ccf89ba182748e3ab71e194d4b774d)

- **作者**: djramic
- **时间**: 2026-12-18T20:21:05Z
- **提交信息**: [CI][ROCm][DSv4.1] Fix flaky merged-launch check on MI355 with a reproducible top-k (#75666)

Signed-off-by: Djordje Ramic <djoramic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [69b0920](https://github.com/vllm-project/vllm/commit/69b09202c53e1e57da4d99a5b755eb3d51c81380)

- **作者**: LeiYang
- **时间**: 2026-12-18T19:32:27Z
- **提交信息**: [Bugfix][Spec Decode] Avoid a GPU sync when recording early-exit draft counts (#75613)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [d49ef3b](https://github.com/vllm-project/vllm/commit/d49ef3b98ddafe8477e8c084160f97823c92e6d8)

- **作者**: Liuchenbing-2026
- **时间**: 2026-12-18T19:14:51Z
- **提交信息**: [Model][SpecDecode] Enable auxiliary hidden states and DSpark/DFlash speculative decoding for Qwen4Exp (#72364)

Signed-off-by: liuchenbing <chenliumail@163.com>
Signed-off-by: Tomas Ruiz <tomas.ruiz.te@gmail.com>
Co-authored-by: liuchenbing <chenliumail@163.com>
Co-authored-by: Manuel Stehle <338640100+mercant1982@users.noreply.github.com>
Co-authored-by: Jinghan Zhang <181008962+Harry-2546@users.noreply.github.com>
Co-authored-by: Lucky Lodhi <luckysinghlodhi31@gmail.com>
Co-authored-by: TensorRaya <tensorraya@users.noreply.github.com>
Co-authored-by: Tomas Ruiz <tomas.ruiz.te@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e794603](https://github.com/vllm-project/vllm/commit/e7946033fb50508cf8c5132b6e70725944874552)

- **作者**: Robert Shaw
- **时间**: 2026-12-18T19:06:19Z
- **提交信息**: [Bugfix][Core] Return a retryable error for requests that reach a draining engine (#75328)

Signed-off-by: Robert Shaw <robertgshaw2@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [32a658c](https://github.com/vllm-project/vllm/commit/32a658c4edc16052baf21a3df22c5d34be56ce64)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-18T18:05:12Z
- **提交信息**: [MoE] Enable EPLB for FlashInfer MegaMoE on SM107 (#71844)

Signed-off-by: Akaash Parthasarathy <akaashp@nvidia.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>

### [8b445af](https://github.com/vllm-project/vllm/commit/8b445af6ffb72c3b124093108ead341952107bdf)

- **作者**: wang.yuqi
- **时间**: 2026-12-18T17:38:39Z
- **提交信息**: [Renderer][Entrypoint] Separate RawChatParams from ChatParams (#75523)

Signed-off-by: wang.yuqi <noooop@126.com>

### [ca8a384](https://github.com/vllm-project/vllm/commit/ca8a384c54e9f6dd680e9c79d8026667dd28de05)

- **作者**: Misha Goin
- **时间**: 2026-12-18T17:29:53Z
- **提交信息**: [Model] Add Mistral 5 NemoChonk (Nano and Flash) (#75326)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1c7db6c](https://github.com/vllm-project/vllm/commit/1c7db6cc9273d157300a82ebbec3234b850def08)

- **作者**: Concurrensee
- **时间**: 2026-12-18T17:25:03Z
- **提交信息**: [Bugfix][RL] Resume generation after caller-initiated weight updates in async RLHF example (#75338)

Signed-off-by: Yida Wu <yida.wu@amd.com>

### [955e8a3](https://github.com/vllm-project/vllm/commit/955e8a33cfa8a478f9af149878bbac5791a8bb76)

- **作者**: Wentao Ye
- **时间**: 2026-12-18T17:08:21Z
- **提交信息**: [Perf][GLM-5.3] Enable specialized decode on Hopper, 15.3% E2E Throughput Improvement (#74799)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ec27f39](https://github.com/vllm-project/vllm/commit/ec27f39d8e7778c1416379269bc194737e35c397)

- **作者**: YueshenZ
- **时间**: 2026-12-18T17:04:17Z
- **提交信息**: [Bugfix][Model] Fix ERNIE 4.5 VL pipeline startup and visual routing (#67057)

Signed-off-by: Shen <312058264+YueshenZ@users.noreply.github.com>
Co-authored-by: Shen <312058264+YueshenZ@users.noreply.github.com>

### [cc01988](https://github.com/vllm-project/vllm/commit/cc01988944dbec6988acfec397c471eac2ab24ad)

- **作者**: Fynn Schmitt-Ulms
- **时间**: 2026-12-18T16:19:05Z
- **提交信息**: [Feature][Spec Decode] Add short-form launch support for LiLiCorr Speculators config-format (#75008)

Signed-off-by: Fynn Schmitt-Ulms <fschmitt@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e35ab41](https://github.com/vllm-project/vllm/commit/e35ab41175cb6e8d11b00fa041bc8e0118a00a04)

- **作者**: Shengqi Chen
- **时间**: 2026-12-18T15:47:53Z
- **提交信息**: [Build] Refactor CUDA architecture selection and require CUDA 12.8+ for source builds (#75285)

Signed-off-by: Shengqi Chen <harry-chen@outlook.com>
Co-authored-by: Mohamed Ali <73722917+moalimu@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4dbe934](https://github.com/vllm-project/vllm/commit/4dbe93475803b425ffe13c73eba395571152ee62)

- **作者**: Sahithi Chigurupati
- **时间**: 2026-12-18T15:21:13Z
- **提交信息**: [Bugfix][RL] Update callers missed by the trainer-managed pause change (#75543)

### [9d96fcd](https://github.com/vllm-project/vllm/commit/9d96fcd5760a4a0074caddcc058838662ade2de9)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-18T12:56:38Z
- **提交信息**: [Perf][Qwen 3.5][XPU]  MXFP8 AG+GEMM for residual SP (#74115)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6038f08](https://github.com/vllm-project/vllm/commit/6038f08e0638d82c2cacae8eea5c5bf228dce829)

- **作者**: Bugen Zhao
- **时间**: 2026-12-18T12:48:33Z
- **提交信息**: [Rust Frontend] Report `output_text` logprobs on the Responses API (#74875)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vyomakesh0728 <dvyomkesh.vishwakarma@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4204673](https://github.com/vllm-project/vllm/commit/420467313d5d66b4f5fc8695ae63439c5c95d9c5)

- **作者**: Bugen Zhao
- **时间**: 2026-12-18T12:48:32Z
- **提交信息**: [Rust Frontend] Attach sampled logprobs to the chat blocks that show each token (#74874)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vyomakesh0728 <dvyomkesh.vishwakarma@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6fb37ae](https://github.com/vllm-project/vllm/commit/6fb37ae06061fcf2975a9171ca596b4c5c6d09f3)

- **作者**: Bugen Zhao
- **时间**: 2026-12-18T12:48:32Z
- **提交信息**: [Rust Frontend] Carry `DecodedText` through the tool and unified parsers (#74873)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vyomakesh0728 <dvyomkesh.vishwakarma@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8a9111d](https://github.com/vllm-project/vllm/commit/8a9111d6605a942aedfa42d2b800e9de67063067)

- **作者**: Bugen Zhao
- **时间**: 2026-12-18T12:41:25Z
- **提交信息**: [Bugfix][Rust Frontend] Write no turn for a tools-only developer message in renderers that list tools up front (#75521)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [27b1b91](https://github.com/vllm-project/vllm/commit/27b1b91617c96d4169f361c5f4947f9ccf40bda8)

- **作者**: Bugen Zhao
- **时间**: 2026-12-18T12:32:19Z
- **提交信息**: [Rust Frontend] Name failing sockets and files in startup and loading errors (#75480)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4bbd036](https://github.com/vllm-project/vllm/commit/4bbd036282fb1cb127e85f9fcb28bc37030e14c2)

- **作者**: Bugen Zhao
- **时间**: 2026-12-18T12:15:32Z
- **提交信息**: [Rust Frontend] Render DeepSeek V4 and V4.1 developer messages as deepseek-recipe does (#75493)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cee56ba](https://github.com/vllm-project/vllm/commit/cee56ba572d3b66b38f1dd4ae4ecc04d363e94b9)

- **作者**: EZ
- **时间**: 2026-12-18T11:11:47Z
- **提交信息**: [MM] Support mm_device_do_normalize for InternS1 and InternVLForConditionalGeneration (#72993)

Signed-off-by: E6B3BD <2677652756@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [956def4](https://github.com/vllm-project/vllm/commit/956def4013b0de4a83f2075b11287d35a3119870)

- **作者**: hachimitu-6221
- **时间**: 2026-12-18T10:15:48Z
- **提交信息**: [Bugfix] Avoid int32 row-offset overflow in MiniMax-M3 swiglu_oai kernel (#74801)

Signed-off-by: hachimitu-6221 <245833544+hachimitu-6221@users.noreply.github.com>
Signed-off-by: hachimitu-6221 <1344025998@qq.com>

### [2a8742f](https://github.com/vllm-project/vllm/commit/2a8742f771640810e3f24a5eb8e1ef73ccdd96e3)

- **作者**: ChengYM
- **时间**: 2026-12-18T10:06:29Z
- **提交信息**: [KV Connector] MoRIIO WRITE: non-MLA sliding-window groups and D's prefix hit on hybrid models (#74884)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [bf26f0d](https://github.com/vllm-project/vllm/commit/bf26f0df638cf15049e49a2115f03dff87508cfb)

- **作者**: Tianle Wang
- **时间**: 2026-12-18T09:28:07Z
- **提交信息**: [ROCm][Perf][DSv4.1] Mono: faster TP8 decode layer on gfx942 (MI300X) (#74922)

Signed-off-by: Tianle Wang <tianlwan@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [314684e](https://github.com/vllm-project/vllm/commit/314684e7ec721d57e73d860185b84dd602703d87)

- **作者**: ChengYM
- **时间**: 2026-12-18T09:16:59Z
- **提交信息**: [KV Connector] MoRIIO WRITE and UMBP: load an assigned prompt range for range_aware MultiConnector (#74161)

Signed-off-by: ChengYM5685 <Yueming.Cheng@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d38ccb1](https://github.com/vllm-project/vllm/commit/d38ccb1d6155b331419cab05d31ef1028a550087)

- **作者**: jackLei
- **时间**: 2026-12-18T08:56:03Z
- **提交信息**: [Bugfix] Propagate fatal EngineCore shutdown (#52178)

Signed-off-by: jackLei0901 <42642542+jackLei0901@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7b554c0](https://github.com/vllm-project/vllm/commit/7b554c02b64f8fa30ea0c8311e09c9b193778a6b)

- **作者**: Xuwei Yang
- **时间**: 2026-12-18T08:54:51Z
- **提交信息**: [Refactor][KV Connector][Mooncake] Extract metadata, config helpers, and push wire structs (#62255)

Signed-off-by: CAICAIIs <3360776475@qq.com>

### [ddb9b45](https://github.com/vllm-project/vllm/commit/ddb9b45ced1fe156126dcdd8ddf1ff690a03ecb4)

- **作者**: Yuhan Zhou
- **时间**: 2026-12-18T08:51:55Z
- **提交信息**: [Benchmark][MooncakeConnector] Support transfer backends and workload profiles for MooncakeConnector bench script (#74606)

Signed-off-by: Yuhan Zhou <zhouyuhan_@outlook.com>

### [b689245](https://github.com/vllm-project/vllm/commit/b689245e237033f4e6a6d0798e45b7533ec36996)

- **作者**: Tony Lin
- **时间**: 2026-12-18T08:33:16Z
- **提交信息**: [Rust Frontend] Align static DP LoRA handling with Python frontend (#74563)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3cf77f0](https://github.com/vllm-project/vllm/commit/3cf77f0e966aa93de6a40ec1a2e89cec69ab38d7)

- **作者**: big_yellow_duck
- **时间**: 2026-12-18T08:16:15Z
- **提交信息**: [ROCm] Add a FlyDSL MXFP4 linear backend for RDNA4 (#66130)

Signed-off-by: big-yellow-duck <jeffaw99@hotmail.com>
Signed-off-by: Codex <noreply@openai.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Codex <codex@openai.com>

### [08628f8](https://github.com/vllm-project/vllm/commit/08628f8631864b88562e5df6816f07884c05691a)

- **作者**: schopde-nvidia
- **时间**: 2026-12-18T07:59:36Z
- **提交信息**: [Kernel] Support partial batches in fused SwiGLU FP8 quantization (#73453)

Signed-off-by: schopde-nvidia <schopde@nvidia.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c9bfc27](https://github.com/vllm-project/vllm/commit/c9bfc2731f9eabbb3594c31aa43f5100c0884e2e)

- **作者**: Mikko Tukiainen
- **时间**: 2026-12-18T07:55:42Z
- **提交信息**: [ROCm][Perf][Qwen4Exp] QSA: FP8 K/V sparse attention launch table for 128-CU gfx950 (MI350P) (#70126)

Signed-off-by: Mikko Tukiainen <Mikko.Tukiainen@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [1a183c9](https://github.com/vllm-project/vllm/commit/1a183c90e455653c58c45b25d4c6c8baf73681b6)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-18T07:54:47Z
- **提交信息**: [CI][XPU] Skip the mxfp4 MLA Triton-route test without a CUDA device (#75401)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3555160](https://github.com/vllm-project/vllm/commit/3555160adb5f0935c765a48379b08858b0d6c86e)

- **作者**: Yiliu Dong
- **时间**: 2026-12-18T07:28:54Z
- **提交信息**: [Attention] Support FP8 queries for sparse MLA prefill (#72447)

Signed-off-by: Yiliu Dong <91178480+qianlihuang@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fa1dc3a](https://github.com/vllm-project/vllm/commit/fa1dc3a8b50a104af27b25043c4f3e9bbc8a8a7b)

- **作者**: Dylan
- **时间**: 2026-12-18T07:20:08Z
- **提交信息**: [Rust Frontend] Add pooling support to engine core client and LLM (#74549)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Mason Pitt <bradley.b.pitt@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [45af717](https://github.com/vllm-project/vllm/commit/45af717578d75b1aea40c3d4eefc48c6a225c476)

- **作者**: Angazenn
- **时间**: 2026-12-18T07:12:22Z
- **提交信息**: [Core][KV Cache] Delegate placement layout constraints to KVCacheConfigBuilder (#74986)

Signed-off-by: Angazenn <supperccell@163.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [afee139](https://github.com/vllm-project/vllm/commit/afee139e11ffa76a02bb426246aa46fb190eca6f)

- **作者**: Misha Goin
- **时间**: 2026-12-18T06:18:29Z
- **提交信息**: [Rust][Metrics] Decode the CUDA graph runtime mode into an enum (#75333)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bbeefbd](https://github.com/vllm-project/vllm/commit/bbeefbde4d0914d96e92674cce4458e0bcce4b22)

- **作者**: Omer Paz
- **时间**: 2026-12-18T05:36:58Z
- **提交信息**: [EC Connector][CPU EC Connector] Add Metrics Collection (#57333)

Signed-off-by: omerpaz95 <omerpaz95@gmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a11cca8](https://github.com/vllm-project/vllm/commit/a11cca801775561934ce5fa0857d7d2e3eccdd33)

- **作者**: Sheng Qiang
- **时间**: 2026-12-18T05:22:34Z
- **提交信息**: [Bugfix][Model] Load ColQwen3 projection bias instead of dropping it (#73808)

Signed-off-by: Thysrael <thysrael@163.com>
Signed-off-by: wang.yuqi <noooop@126.com>
Co-authored-by: wang.yuqi <noooop@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fdda72d](https://github.com/vllm-project/vllm/commit/fdda72d654a865f0200a27b9bc11bf780159333e)

- **作者**: aoshen02
- **时间**: 2026-12-18T05:16:05Z
- **提交信息**: [Bugfix][Spec Decode][AuxOutput] Disable aux_output_config for draft runner in VllmConfig (#74617)

Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>

### [e4196ba](https://github.com/vllm-project/vllm/commit/e4196baa0f4ae0ae1c9be11614ed82c785345594)

- **作者**: Chao-Ju Chen
- **时间**: 2026-12-18T05:00:56Z
- **提交信息**: [MM] Support mm_device_do_normalize for Cohere Compass (#75194)

Signed-off-by: RickyChen / 陳昭儒 <ricky.chen@infinirc.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [33d70b8](https://github.com/vllm-project/vllm/commit/33d70b87596bade081f4d6465b08adf187aa1f70)

- **作者**: trueoneplusone
- **时间**: 2026-12-18T04:23:48Z
- **提交信息**: [Model][Perf] Add LLaVA-OneVision encoder CUDA graph support (#57379)

Signed-off-by: trueoneplusone <78432179+trueoneplusone@users.noreply.github.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [a795f1e](https://github.com/vllm-project/vllm/commit/a795f1efb23331d635263662e78efcd2e26899ed)

- **作者**: Hangrui Cao
- **时间**: 2026-12-18T04:19:59Z
- **提交信息**: [Perf][Kernel] Fixed split-K batch-invariant matmul for decode down/o_proj (#75082)

Signed-off-by: HangruiCao2000 <caohangrui2000@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9a36bb3](https://github.com/vllm-project/vllm/commit/9a36bb3be166e1bda7ee159f654f61c2c8a3afe3)

- **作者**: Rakhimov Marat
- **时间**: 2026-12-18T04:13:58Z
- **提交信息**: [Model Loader] Skip target-only checkpoint shards for Qwen4Exp MTP (#74647)

Signed-off-by: klamas1 <klamas1@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [8cd590c](https://github.com/vllm-project/vllm/commit/8cd590cd4a107f95f9737bd04e67b448c405119f)

- **作者**: Xinyu Chen
- **时间**: 2026-12-18T04:08:02Z
- **提交信息**: [XPU][Quantization] Support QuantizedActivation in XPUMxFp8LinearKernel (#75209)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c9d9a12](https://github.com/vllm-project/vllm/commit/c9d9a1274f3fdcf92c4dbc6347d010047e778481)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-18T03:40:49Z
- **提交信息**: [Security] Fail EC NIXL reads when the ack block count mismatches (#58853)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ea0d43f](https://github.com/vllm-project/vllm/commit/ea0d43f55cb50174d71ea19af3ae2f11a2116942)

- **作者**: Aneesh Gidda
- **时间**: 2026-12-18T03:40:21Z
- **提交信息**: [MM] Support mm_device_do_normalize for LLaVA-OneVision-2, Bee and R-4B (#73127)

Signed-off-by: Aneesh Gidda <aneeshgidda@gmail.com>

### [cafb6df](https://github.com/vllm-project/vllm/commit/cafb6df31cb0a278cedb2bf68172bf97bd38799c)

- **作者**: Guoqiong Song
- **时间**: 2026-12-18T03:37:08Z
- **提交信息**: [XPU] Accept FLEX_ATTENTION as an explicit attention backend (#69044)

Signed-off-by: Guoqiong Song <guoqiong.song@intel.com>
Signed-off-by: guoqiong song <guoqiong.song@intel.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9c57e68](https://github.com/vllm-project/vllm/commit/9c57e68c97abd6e5432533c9e3b5a623fd5d74c2)

- **作者**: Misha Goin
- **时间**: 2026-12-18T02:55:55Z
- **提交信息**: [Rust Frontend] Match Python's periodic stats log line (#75327)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4d19cc3](https://github.com/vllm-project/vllm/commit/4d19cc342c51cafe4d9a79029ec6b6929e51cab1)

- **作者**: Jee Jee Li
- **时间**: 2026-12-18T02:37:18Z
- **提交信息**: [Bugfix][Quantization] Honor modules_to_not_convert for MXFP4 MoE layers (#75403)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [56a1b96](https://github.com/vllm-project/vllm/commit/56a1b96eef93f21d323869daface18591f3276bd)

- **作者**: Ylean
- **时间**: 2026-12-18T02:17:48Z
- **提交信息**: [Bugfix][Multimodal] Raise ValueError on invalid sampling inputs in dynamic and Clef-Omni video backends (#74273)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a612b6c](https://github.com/vllm-project/vllm/commit/a612b6ced55cf8d6a149fbf8de80332e11c9ec40)

- **作者**: Omar
- **时间**: 2026-12-18T02:17:34Z
- **提交信息**: [Bugfix][EC Connector] Prevent late notifs/ACKs and NIXL releases from corrupting embeddings (#71675)

Signed-off-by: Omar <76748259+omar7550@users.noreply.github.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [324d14d](https://github.com/vllm-project/vllm/commit/324d14dd3d6292bfeffeb6e955b38fc1a4cc5389)

- **作者**: Brandon Pelfrey
- **时间**: 2026-12-18T02:05:31Z
- **提交信息**: [Multimodal] Default PyNvVideoCodec hw_decoders to the GPU's NVDEC count (#74522)

Signed-off-by: Brandon Pelfrey <bpelfrey@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2f2c206](https://github.com/vllm-project/vllm/commit/2f2c206f2527b4eb2e968ea6c6e063ee45a4b95d)

- **作者**: YiSheng5
- **时间**: 2026-12-18T01:54:09Z
- **提交信息**: [Bugfix][PP][XPU] Fix PP hang on XPU by posting the sampled-token recv right away (#75165)

Signed-off-by: yisheng <yi.sheng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4097c3d](https://github.com/vllm-project/vllm/commit/4097c3df4d641cd9aecb4ec47ec0d26494634460)

- **作者**: Chun Fang
- **时间**: 2026-12-18T01:52:39Z
- **提交信息**: [Recipe][ROCm] Pin Ergo MI355X AgentX to the FP32 ReduceScatter image (#75407)

Signed-off-by: Chun Fang <chun.fang@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [d3014f5](https://github.com/vllm-project/vllm/commit/d3014f5d569cb2dbd3e85b703fc3610fc7fc65a4)

- **作者**: amd-weisun
- **时间**: 2026-12-18T01:51:09Z
- **提交信息**: [ROCm][MORI IO] Moriio hybrid load failure (#65923)

Signed-off-by: amd-weisun <Wei.Sun@amd.com>
Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ad008d2](https://github.com/vllm-project/vllm/commit/ad008d2a7b4bfb18aa24344bd6007083f0419968)

- **作者**: Haojie Song
- **时间**: 2026-12-18T01:48:33Z
- **提交信息**: [Bugfix][Kernel] Validate residual and weight shapes in fused_add_rms_norm (#75306)

Signed-off-by: Vegetog <110553275+Vegetog@users.noreply.github.com>
Signed-off-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [a661883](https://github.com/vllm-project/vllm/commit/a6618833b99b76d4bcdf7dfffe96faa8286825cf)

- **作者**: stefankoncarevic
- **时间**: 2026-12-18T01:31:41Z
- **提交信息**: [Bugfix][CI] Re-pin h2ovl-mississippi-800m PPL reference after #70270 (#75318)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [ec85050](https://github.com/vllm-project/vllm/commit/ec85050fe384615ac965d692873979a88e913be1)

- **作者**: afriedri-amd
- **时间**: 2026-12-18T01:31:15Z
- **提交信息**: [ROCm] Bump AITER to v0.1.32 (#74328)

Signed-off-by: Andy Friedrich <afriedri@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [50583bf](https://github.com/vllm-project/vllm/commit/50583bfc721d0a8076a1514db25a146ea7c4ff62)

- **作者**: aoshen02
- **时间**: 2026-12-18T01:29:50Z
- **提交信息**: [RL][AuxOutput] Add vocab-parallel top-k logprobs object delivery (return_topk_logprobs) (#75289)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [9500aa3](https://github.com/vllm-project/vllm/commit/9500aa3438fdbb1131604cc51126b50d0fa5a442)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-18T01:16:06Z
- **提交信息**: [Bugfix][EC] Keep a failed Mooncake reservation from failing the rest of its batch (#75336)

Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b9fb4ce](https://github.com/vllm-project/vllm/commit/b9fb4cef40ed2aeb82aea4142289aafb61c8e78f)

- **作者**: Nils Matteson
- **时间**: 2026-12-18T01:13:08Z
- **提交信息**: [Bugfix] Reuse FlashInfer tuning across launch settings (#72860)

Signed-off-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: Hanxi Fang <hanxif@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5731bb1](https://github.com/vllm-project/vllm/commit/5731bb19fdff750350acb0fd1e3ed955db2ce764)

- **作者**: sivenfuu
- **时间**: 2026-12-18T01:03:10Z
- **提交信息**: [Kernel][Perf] Add H20 block-FP8 fused MoE config for E=512,N=128 (Qwen3.5-397B-A17B-FP8 TP8, up to 2.0x) (#62148)

Signed-off-by: Yibo Liu <yibol9768@gmail.com>
Signed-off-by: Yibo Liu <240359763+yibol9768-alt@users.noreply.github.com>
Signed-off-by: 刘弈博 <liuyibo@sivenfuuliu-mc1.tencent.com>
Co-authored-by: Yibo Liu <240359763+yibol9768-alt@users.noreply.github.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: MapX3D <MapX3D@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: 刘弈博 <liuyibo@sivenfuuliu-mc1.tencent.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [5d3e67d](https://github.com/vllm-project/vllm/commit/5d3e67d5f2f52808c5f42c7b0c4b22bd0c1ad5be)

- **作者**: Nils Matteson
- **时间**: 2026-12-18T00:46:02Z
- **提交信息**: [Frontend] Run EngineCore directly in run_headless for single-node DP1 under vllm-rs (#71158)

Signed-off-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5b18329](https://github.com/vllm-project/vllm/commit/5b1832957be3aa6a0404d40db3238c95075d60b4)

- **作者**: Sahithi Chigurupati
- **时间**: 2026-12-18T00:45:49Z
- **提交信息**: [Bugfix][KV Cache] Write the KV cache sizing warmup's KV to the null block (#72725)

Signed-off-by: Sahithi Chigurupati <chigurupati.sahithi@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Nick Hill <nickhill123@gmail.com>

### [e4ea001](https://github.com/vllm-project/vllm/commit/e4ea001a6e71a23a6525966d4fa562d72d642157)

- **作者**: Nick Hill
- **时间**: 2026-12-18T00:43:47Z
- **提交信息**: [Bugfix][Qwen4Exp] Don't read the QSA ring from the null block (#75342)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [56286a7](https://github.com/vllm-project/vllm/commit/56286a7eb876f255aea6ccb26f15faaecdf62b34)

- **作者**: Tomas Ruiz
- **时间**: 2026-12-18T00:31:55Z
- **提交信息**: [Spec Decode] Log the mean draft length and document draft_early_exit (#75330)

Signed-off-by: Tomas Ruiz <tomas.ruiz.te@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c1d8822](https://github.com/vllm-project/vllm/commit/c1d882256da45fbfd96e56129f7c23c33e7511f7)

- **作者**: 王金旭
- **时间**: 2026-12-18T00:29:17Z
- **提交信息**: [Bugfix][EC] Wake ECMooncake ControlClient poller on warm connections (#74832)

Signed-off-by: wjinxu <105263726+wjinxu@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [c3257e9](https://github.com/vllm-project/vllm/commit/c3257e9c57641cbfab7ff1d329326baf5576b3dd)

- **作者**: Thang Nguyen
- **时间**: 2026-12-18T00:16:35Z
- **提交信息**: [4/6][-1.7G/10.9G CI test image][CI/Build][Docker] Layer PyTorch, FlashInfer, and runtime deps in vllm-runtime-base (#69985)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>

### [56e10aa](https://github.com/vllm-project/vllm/commit/56e10aa69c977e32ac0895077ed9cc51ff78a1c9)

- **作者**: sungsoo ha
- **时间**: 2026-12-18T00:04:29Z
- **提交信息**: [Bugfix][NIXL] Don't fail a completed KV transfer when telemetry is unavailable (#63787)

Signed-off-by: Sungsoo Ha <sungsooh@nvidia.com>
Co-authored-by: Claude Opus 5 (1M context) <noreply@anthropic.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-19
**监控日期**: 2026-12-18
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8377
- **最后更新**: 2026-12-19T01:01:25Z

## 提交统计

- **昨日提交总数**: 39
- **提交者数量**: 24
- **主要提交者**: wangzhao-11a, Hikari, psv666

## AI分析总结

## vllm-omni 昨日提交分析（39 笔）

### 1. 主要更新类型
- **Bug 修复**：约 10 笔，覆盖 Duplex、Diffusion、LoRA、ROCm 内核等
- **CI/构建（ROCm）**：约 12 笔，占比最高
- **硬件适配（Ascend/NPU）**：约 7 笔
- **模型支持**：约 7 笔（新增模型、性能配置）
- **核心/平台重构与性能优化**：约 5 笔

### 2. 关键变更点与项目方向的关系
- **ROCm CI 大规模补强**：为 MiniCPM-o、Qwen-Image 2.1、Wan2.2、MiniMax-H3 等多模态模型补充性能基线、延迟采集与正确性校验（如 BF16 解包位精确性、SwiGLU Triton 编译覆盖），直接服务 README 中"快速、低成本的全模态推理"目标，确保 AMD GPU 上的回归可被及时发现。
- **Ascend NPU 深化适配**：Ulysses overlap 显式 head 宽度、MindIE-SD FusedMoE、MAGI-2 TurboVAE 融合、Vidu S3 DAC 转 NPU 等，体现跨硬件生态扩展的多后端战略。
- **全双工与实时对话能力**：新增 RightNowAI/duplex-v0 流式编码器与轮次控制器、MiniCPM-o duplex 时延测量、工具结果跨历史压缩保留修复，强化实时语音对话这一核心场景。
- **Diffusion 管线成熟**：统一权重后端边界（RFC 01-7）、DP pass 计划对齐、abort 语义修正，标志着扩散模态服务走向规范化。

### 3. 对项目的影响与潜在意义
- CI 覆盖的密集投入降低多硬件回归风险，提升发布可信度；Ascend 与 ROCm 双线推进扩大了可部署硬件范围；实时双工与新增模型（Taomate-R1、duplex-v0）直接扩充了可用模态与场景，增强项目对社区贡献者的吸引力。

### 4. 值得关注的技术点
- **MRv2 数据平面资源泄漏修复**（SHM 释放、StagePool 陈旧调用）：涉及底层共享内存生命周期管理。
- **LoRA GEMM 行数不变性**：保证动态 LoRA 在变长 batch 下的数值正确。
- **ROCm 原生 AdaLayerNorm 大偏移 FP16/BF16 稳定性**：典型的低层精度边界问题。
- **设备事件记录上收到 OmniPlatform**：平台层统一可观测性，避免按后端重复开销。

### 5. 对项目发展的整体影响
结合 README"人人可用的全模态模型服务"愿景，昨日提交呈现"三线并进"格局：以 ROCm CI 巩固 AMD 后端质量，以 Ascend 适配拓宽国产硬件版图，以双工/扩散/新模型持续丰富服务能力。这些变更共同推动 vllm-omni 从功能堆叠走向工程质量与多硬件可移植性并重的成熟阶段，为后续稳定版本发布奠定了基础。

## 详细提交记录

### [cd8e04e](https://github.com/vllm-project/vllm-omni/commit/cd8e04ebe5da7bce9113536ccd406e62798ef27a)

- **作者**: haic0
- **时间**: 2026-12-18T22:09:34Z
- **提交信息**: [CI/Build][ROCm] Check bit-exact BF16 unpacking in the Ready offloader suite (#12554)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [37b83fa](https://github.com/vllm-project/vllm-omni/commit/37b83fac489601d3382cdc2f0d9767c040af35e7)

- **作者**: haic0
- **时间**: 2026-12-18T21:57:15Z
- **提交信息**: [CI/Build][ROCm] Cover SwiGLU7 Triton launches and compilation in Ready (#12531)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [2e28aeb](https://github.com/vllm-project/vllm-omni/commit/2e28aeb50e27163ff0cb5e564017580b519a18d9)

- **作者**: haic0
- **时间**: 2026-12-18T21:52:22Z
- **提交信息**: [CI/Build][ROCm] Cover overlapping MiniCPM-o paged KV relocation in Ready (#12532)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [7eda003](https://github.com/vllm-project/vllm-omni/commit/7eda00329446c95eb00d9cac4903007c35958172)

- **作者**: lm10-arg
- **时间**: 2026-12-18T21:03:39Z
- **提交信息**: [Bug] Fix the stale uses_native_mrv2_data_plane call in StagePool (#12577)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [2959219](https://github.com/vllm-project/vllm-omni/commit/2959219b05e7add64aa3936d57cf8ff899c6b1db)

- **作者**: haic0
- **时间**: 2026-12-18T21:03:22Z
- **提交信息**: [CI/Build][ROCm] Check Qwen-Image 2.1 decode placement and RGBA output (#12555)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [43d2c6a](https://github.com/vllm-project/vllm-omni/commit/43d2c6a4a10216a9d576052011d276e0a16c5b8f)

- **作者**: Hikari
- **时间**: 2026-12-18T15:28:04Z
- **提交信息**: [Model] Add RightNowAI/duplex-v0 causal streaming encoder and turn controller (#11705)

Signed-off-by: altale <extsuioku@gmail.com>

### [43161d7](https://github.com/vllm-project/vllm-omni/commit/43161d7e9b5c892d29043af24d8ed687ff22df9d)

- **作者**: NingLee
- **时间**: 2026-12-18T15:27:38Z
- **提交信息**: [Bugfix] Release SHM transfer resources on the native MRv2 data plane without async chunk (#11642)

Signed-off-by: NingLee <ning.lee@outlook.com>

### [c938982](https://github.com/vllm-project/vllm-omni/commit/c9389821083b9ae76cdd68a4881f3555ff91ff16)

- **作者**: searlion
- **时间**: 2026-12-18T15:27:27Z
- **提交信息**: [Bugfix] Qwen3-TTS: reject plain updates that set speaker-cache fields (#11562)

Signed-off-by: Lewis Won <lewis.won@gmail.com>

### [0f1bb74](https://github.com/vllm-project/vllm-omni/commit/0f1bb7427b19b0d74c240f1aea2e6265a688bf88)

- **作者**: step-out
- **时间**: 2026-12-18T15:27:09Z
- **提交信息**: [Misc][Doc] Add C3 spoken-dialogue benchmark to vllm bench (Qwen3-Omni / MiniCPM-o 4.5) (#11343)

Signed-off-by: Chengqian Ma <machengqian25@stu.pku.edu.cn>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [93dd2a0](https://github.com/vllm-project/vllm-omni/commit/93dd2a0d07c50db0696b6a13983dd429e621b8b4)

- **作者**: Maithili Joshi
- **时间**: 2026-12-18T15:26:22Z
- **提交信息**: [Core] Agree on diffusion DP pass plans (#11677)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [5b4685d](https://github.com/vllm-project/vllm-omni/commit/5b4685dcf6880e1525385fe9d799378b1fa715d1)

- **作者**: HAAZZZEEEE
- **时间**: 2026-12-18T11:26:28Z
- **提交信息**: [Hardware][Ascend] Support explicit head widths in Ulysses overlap (#11825)

Signed-off-by: HAAZZZEEEE <wang-taicheng@qq.com>
Signed-off-by: HAAZZZEEEE <HAAZZZEEEE@noreply.gitcode.com>
Co-authored-by: HAAZZZEEEE <HAAZZZEEEE@noreply.gitcode.com>

### [c254b62](https://github.com/vllm-project/vllm-omni/commit/c254b625e4e56e4034e56aae44fda7a55b851573)

- **作者**: NATURE
- **时间**: 2026-12-18T11:14:18Z
- **提交信息**: [Core] Measure MiniCPM-o duplex unit deadlines on the default clock (#12560)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [e8cffda](https://github.com/vllm-project/vllm-omni/commit/e8cffdae81bc826de857b37446229242bd2120f9)

- **作者**: Anjie Hou
- **时间**: 2026-12-18T10:14:52Z
- **提交信息**: [Core][Diffusion] Guard legacy and unified weight backend boundaries (RFC 01-7) (#12363)

### [65a67c9](https://github.com/vllm-project/vllm-omni/commit/65a67c984bf33b780016f937693efeec5b7e0037)

- **作者**: y-null
- **时间**: 2026-12-18T10:13:51Z
- **提交信息**: [Bugfix][Duplex] Preserve completed tool results across history compression (#12311)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [39decef](https://github.com/vllm-project/vllm-omni/commit/39decef35e46f367e68d72b68e180ec9d0be0a83)

- **作者**: Liuchenbing-2026
- **时间**: 2026-12-18T10:03:34Z
- **提交信息**: fix(coordinator): use vLLM mp context and widen spawn ready timeout (#11529)

Signed-off-by: liuchenbing <chenliumail@163.com>
Signed-off-by: SamitHuang <285365963@qq.com>
Co-authored-by: liuchenbing <chenliumail@163.com>
Co-authored-by: Samit <285365963@qq.com>

### [1ccb1fa](https://github.com/vllm-project/vllm-omni/commit/1ccb1fa913365f1d3192ae6d6de1d5901b261052)

- **作者**: Yufeng He
- **时间**: 2026-12-18T09:39:30Z
- **提交信息**: [Bugfix][Diffusion] Honor queued aborts before batch dispatch (#11853)

Signed-off-by: Yufeng He <40085740+he-yufeng@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [7ca5f8c](https://github.com/vllm-project/vllm-omni/commit/7ca5f8cc88613e26df5b297ea4c5c8fcb2de58c0)

- **作者**: Oliver7th
- **时间**: 2026-12-18T09:36:02Z
- **提交信息**: [Hardware][Ascend] Skip MiniMax-H3 QKV packing for standard and chunked Ulysses (#12352)

Signed-off-by: Oliver7th <1105319308@qq.com>

### [2a9492a](https://github.com/vllm-project/vllm-omni/commit/2a9492a57aae50b9c343a9a4bfb3084e9fab132d)

- **作者**: psv666
- **时间**: 2026-12-18T09:20:56Z
- **提交信息**: [Model] Configure Qwen3-Omni CUDA allocator and Ascend HCCL in stage environments (#12483)

Signed-off-by: psv666 <2693925048@qq.com>

### [6af58c2](https://github.com/vllm-project/vllm-omni/commit/6af58c2090ef2da8154772fb3dbf334a70918f71)

- **作者**: wangzhao-11a
- **时间**: 2026-12-18T09:19:24Z
- **提交信息**: [Platform] Record device events once in OmniPlatform, not per backend (#11289)

Signed-off-by: wangzhao-11a <2865713811@qq.com>
Co-authored-by: wangzhao-11a <2865713811@qq.com>
Co-authored-by: R0CKSTAR <xiaodong.ye@mthreads.com>

### [38eea5e](https://github.com/vllm-project/vllm-omni/commit/38eea5ed82f2e195c346d11adb41457e408929d4)

- **作者**: Zhou Taichang
- **时间**: 2026-12-18T09:01:03Z
- **提交信息**: [CI/Benchmark][LingBot-World] Match optimized 2x and 4x H100 clean KV cases and add 8x910B USP8 (#11842)

Signed-off-by: Zhou Taichang <78459970+tzhouam@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [7909950](https://github.com/vllm-project/vllm-omni/commit/790995042f6c0cc61ba087bc72abd78607467e76)

- **作者**: chenyining03
- **时间**: 2026-12-18T08:39:59Z
- **提交信息**: [Model][NPU] Support MiniMax-H3 reference sparsity with Ulysses overlap (#11945)

Signed-off-by: Yg <948906969@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [defbb89](https://github.com/vllm-project/vllm-omni/commit/defbb89510780fa2c3ea0641b8271730d44ac136)

- **作者**: Peipei
- **时间**: 2026-12-18T08:38:11Z
- **提交信息**: [Hardware][Ascend] Convert Vidu S3 DAC encoding to NPU (#12362)

Signed-off-by: booker123456 <51022443+booker123456@users.noreply.github.com>

### [92b01f8](https://github.com/vllm-project/vllm-omni/commit/92b01f82965dc5bf1ca25fe94d21d72ed1549c38)

- **作者**: Wang Qiankun
- **时间**: 2026-12-18T08:11:28Z
- **提交信息**: [Model] Reuse immutable CPU weights for Qwen-Image 2.1 model offload on CUDA and NPU (#12494)

Signed-off-by: wangqiankun13 <wangqiankun13@huawei.com>
Co-authored-by: yenuo26 <53896905+yenuo26@users.noreply.github.com>

### [5cbeb8a](https://github.com/vllm-project/vllm-omni/commit/5cbeb8a02ccf3ec922d675ceb33f0f5c9b022c01)

- **作者**: Y. Fisher
- **时间**: 2026-12-18T07:33:28Z
- **提交信息**: [Hardware][Ascend] Support MindIE-SD FusedMoE for diffusion on Ascend NPU (#11867)

Signed-off-by: fishermanykx <yukexiong1@huawei.com>
Signed-off-by: KexiongYu <yukexiong1@huawei.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [77b52a7](https://github.com/vllm-project/vllm-omni/commit/77b52a7fd8d969b993b88699fa9f6f922972c2db)

- **作者**: BruceLoveDecimal
- **时间**: 2026-12-18T06:50:14Z
- **提交信息**: [Model][Hy-Nomas] Faster multi-rank PixelUMM decoding and SP setup (#11722)

Signed-off-by: BruceLoveDecimal <liuqihao970610@gmail.com>
Signed-off-by: liuqihao <liuqihao970610@gmail.com>
Signed-off-by: BruceLoveDecimal <39156883+BruceLoveDecimal@users.noreply.github.com>

### [ab20005](https://github.com/vllm-project/vllm-omni/commit/ab20005da230cc6bd73bc1b11dc3e8a96dc891c5)

- **作者**: Raghav Goyal
- **时间**: 2026-12-18T05:11:44Z
- **提交信息**: [Bugfix][LTX-2.5] DiffVAE: fall back to diffusion_decoder/ weights when the Native checkpoint is unavailable (#11748)

Signed-off-by: Raghav Goyal <rgoyal@amd.com>
Co-authored-by: Raghav Goyal <rgoyal@amd.com>
Co-authored-by: YidaWeng <84164537+YidaWeng@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [9697ddd](https://github.com/vllm-project/vllm-omni/commit/9697ddd0becf76133f51977f70068af5df3ef25b)

- **作者**: BruceLoveDecimal
- **时间**: 2026-12-18T04:07:29Z
- **提交信息**: [Model] Add Taomate-R1 realtime serving (#11840)

Signed-off-by: BruceLoveDecimal <liuqihao970610@gmail.com>

### [81a9097](https://github.com/vllm-project/vllm-omni/commit/81a90978274310440f0f84f0c23127c73a1b3ea2)

- **作者**: BruceLoveDecimal
- **时间**: 2026-12-18T04:00:02Z
- **提交信息**: [Bugfix][LoRA] Make dynamic LoRA GEMMs row-count invariant (#12322)

Signed-off-by: BruceLoveDecimal <liuqihao970610@gmail.com>

### [eda1423](https://github.com/vllm-project/vllm-omni/commit/eda1423645e2385b6f1a8620bd3a2723727ac614)

- **作者**: yezhi0312
- **时间**: 2026-12-18T03:56:47Z
- **提交信息**: [Hardware][Ascend] Batch MiniCPM-o 4.5 Flow Encoder tails and continuations (#12509)

Signed-off-by: yezhi0312 <liuyue199903@icloud.com>
Co-authored-by: yezhi0312 <liuyue199903@icloud.com>

### [d46c756](https://github.com/vllm-project/vllm-omni/commit/d46c7564caa7269705a1512483533feb6c6d7728)

- **作者**: haic0
- **时间**: 2026-12-18T03:48:05Z
- **提交信息**: [CI/Build][ROCm] Fix MiniCPM-o 4.5 nightly collection after Seed-TTS consolidation (#12522)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [bb93ff4](https://github.com/vllm-project/vllm-omni/commit/bb93ff4f6caf1fadb2d1b76eeee6466c3bad349e)

- **作者**: haic0
- **时间**: 2026-12-18T03:43:14Z
- **提交信息**: [CI/Build][ROCm] Collect Qwen3-TTS Base C1 latency on one GPU (#12523)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [db5d6e5](https://github.com/vllm-project/vllm-omni/commit/db5d6e5a173f14fcc01a602c313ebadede7cb705)

- **作者**: haic0
- **时间**: 2026-12-18T03:42:45Z
- **提交信息**: [CI/Build][ROCm] Restore Qwen2.5-Omni mixed-input coverage in weekly CI (#12529)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [ef0119f](https://github.com/vllm-project/vllm-omni/commit/ef0119f622126aac2e1a7a8f78ae9c6d2983f36c)

- **作者**: haic0
- **时间**: 2026-12-18T03:12:36Z
- **提交信息**: [CI/Build][ROCm] Exercise MiniMax-H3 50-step generation on four GPUs (#12528)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [dc45b80](https://github.com/vllm-project/vllm-omni/commit/dc45b80fba96f08c241e7ead10a419fad8121ab0)

- **作者**: haic0
- **时间**: 2026-12-18T03:08:15Z
- **提交信息**: [CI/Build][ROCm] Enforce calibrated Wan2.2 I2V perf thresholds on MI300 (#12525)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [9872d65](https://github.com/vllm-project/vllm-omni/commit/9872d6520f186215ba2a9b24ae553b0e4b81e832)

- **作者**: haic0
- **时间**: 2026-12-18T02:46:40Z
- **提交信息**: [CI/Build][ROCm] Bound and trace Qwen-Image 2.1 Ulysses4 warmup on MI300 (#12530)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [4ba2830](https://github.com/vllm-project/vllm-omni/commit/4ba2830aeddbd94263e5c256fd73fd51ca18ddb7)

- **作者**: haic0
- **时间**: 2026-12-18T02:32:16Z
- **提交信息**: [CI/Build][ROCm] Collect single-GPU Wan2.2 TI2V-5B performance (#12527)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [9ac9630](https://github.com/vllm-project/vllm-omni/commit/9ac9630d7d7fe6bb158f17acc3cd22b1ebc91af1)

- **作者**: haic0
- **时间**: 2026-12-18T02:31:51Z
- **提交信息**: [Bugfix][ROCm] Stabilize native AdaLayerNorm on large-offset FP16 and BF16 rows (#12526)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [67b2549](https://github.com/vllm-project/vllm-omni/commit/67b2549094baf8a2937cff9aefb00807e0db5c5b)

- **作者**: haic0
- **时间**: 2026-12-18T02:31:00Z
- **提交信息**: [CI/Build][ROCm] Measure MiniCPM-o DuplexEval C1 separately from the C8 guard (#12524)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [6d88ba7](https://github.com/vllm-project/vllm-omni/commit/6d88ba7eefda34c0251d502d97677e2159eaa0e1)

- **作者**: Oliver7th
- **时间**: 2026-12-18T01:41:13Z
- **提交信息**: [Hardware][Ascend] Fuse MAGI-2 TurboVAE channel RMSNorm and activation (#12359)

Signed-off-by: OliverFang <97155135+Oliver7th@users.noreply.github.com>

---
