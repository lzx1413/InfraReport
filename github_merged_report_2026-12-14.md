# GitHub Stars 合并报告 - 2026-12-14

**合并日期**: 2026-12-15
**监控日期**: 2026-12-14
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


**报告日期**: 2026-12-15
**监控日期**: 2026-12-14
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2345
- **最后更新**: 2026-12-14T03:12:40Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 3
- **主要提交者**: 帅喆, Coach257, Juncheng Wan

## AI分析总结

## VeOmni 昨日提交分析（3 条记录）

### 1. 主要更新类型
- **功能新增**：引入 dLLM（扩散大语言模型）技术栈，覆盖 LLaDA 系列与 DiffusionGemma
- **重构/性能优化**：DSA attention 与 indexer 的调用方式优化
- **工程加固**：Agent skill 合同（contract）的健壮性提升

### 2. 关键变更点及与项目方向的关系
- **dLLM 栈集成（#1446）** 是本次最重要的变更。它横跨 omni/model/trainer/ops/config/docs 多个模块，将 LLaDA 家族和 DiffusionGemma 作为 SeedOmni 模块接入。这直接呼应了 README 中"Scaling Any Modality Model Training"的核心目标——即通过模型中心化的分布式训练配方支持任意模态/任意模型架构的扩展，把扩散式语言模型也纳入统一训练框架。
- **DSA attention 单次 TND 调用重构（#1556）** 将 DSA attention 和 indexer 合并为每个 CP（context parallel）分片一次调用，属于算子层面的性能优化，减少通信/调用开销，与 VeOmni 强调分布式训练效率的定位一致。
- **Skill 合同加固（#1580）** 针对新模型家族强化了 veomni-seed-omni 的接口契约，是支撑模型多样性扩展的配套工程治理。

### 3. 对项目的影响和潜在意义
- 扩大了可训练模型的**架构覆盖面**，从传统 attention 架构延伸到扩散式 LLM，使 VeOmni 在 dLLM 这一新兴方向上具备先发的统一训练能力。
- CP 分片下的算子调用优化将直接改善大规模训练的吞吐，尤其对长上下文/大模型场景有收益。
- 接口合同加固降低了后续持续接入新模型家族时的回归风险，提升了框架的可维护性。

### 4. 值得关注的技术点
- **dLLM 与现有 trainer/ops 的融合方式**：扩散式 LLM 的训练循环（多步去噪）如何与现有分布式配方（CP、重计算等）协同，是技术上最值得深挖的部分。
- **TND 调用合并**：attention 与 indexer 从多次调用收敛为单次，需关注其对精度和显存峰值的影响。
- 提交带有 Cursor AI 协作签名，反映出团队已在用 AI 辅助完成跨模块的大型特性开发。

### 5. 对项目发展的整体影响
结合 README，VeOmni 的定位是"模型中心化的分布式训练配方动物园"。这批提交从两个方向强化了该定位：**横向扩展**——通过 dLLM 栈把新的模型家族纳入动物园；**纵向加深**——通过算子重构和合同加固提升底层效率与稳定性。这表明项目正从"支持多模态"走向"支持多架构范式"（attention 之外加入 diffusion），对抢占 dLLM 训练基础设施生态具有战略意义，也为其论文（arXiv:2508.02317）所主张的通用可扩展性提供了实际支撑。

## 详细提交记录

### [68d112c](https://github.com/ByteDance-Seed/VeOmni/commit/68d112c419dbae941a7bc510d46877ba834bfc27)

- **作者**: 帅喆
- **时间**: 2026-12-14T08:21:32Z
- **提交信息**: [ops] refactor: run DSA attention and indexer as one TND call per CP shard (#1556)

### [1b0cdcd](https://github.com/ByteDance-Seed/VeOmni/commit/1b0cdcd9c7a37f7bb34e5ff371326ccb9682dd1d)

- **作者**: Juncheng Wan
- **时间**: 2026-12-14T07:22:58Z
- **提交信息**: [omni, model, trainer, ops, config, docs] feat: add dLLM stack (LLaDA family & DiffusionGemma) as SeedOmni modules (#1446)

Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [16290e6](https://github.com/ByteDance-Seed/VeOmni/commit/16290e66f45da4a61faed5707c4aa4227ceb279d)

- **作者**: Coach257
- **时间**: 2026-12-14T06:45:58Z
- **提交信息**: [agent, omni] chore: harden veomni-seed-omni skill contracts for new model families (#1580)

Co-authored-by: Cursor <cursoragent@cursor.com>

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-15
**监控日期**: 2026-12-14
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3094
- **最后更新**: 2026-12-15T03:28:22Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 4
- **主要提交者**: LuFengqing, Musisoul, GaoYuYang

## AI分析总结

# LightX2V 昨日提交分析（第 1/1 批，共 5 条）

## 1. 主要更新类型
以**性能优化**和**Bug修复**为主，辅以**平台适配重构**与**功能新增**（新模型推理支持）。

## 2. 关键变更点及与项目方向的关系
- **Intel XPU 平台重构**：清理 `lightx2v_platform` 中无引用的遗留 MM 权重类、去重 `GET_DTYPE`、迁移 TP RMSNorm 到标准目录，属于低风险代码整理，为后续 Intel 数据中心 GPU（DCG）优化铺路——这正是 Intel PyTorch 团队计划分批上游其内部 XPU 优化的第一步。
- **FP8 量化内核优化**：`fp8_quantize_triton` 直接将 e4m3 写入输出张量，省去 FP32 临时缓冲与二次 kernel 启动，单元素内存流量从 11 B 降至 3 B。
- **MiniMax-H3 模型增强**：新增 base/sft 推理支持，并修复参考图切换时的延迟问题。
- **ROCm 兼容性修复**：音频 VAE 内核改用可移植的 `triton.language.extra.libdevice`，修复 AMD GPU 上的编译失败。

## 3. 对项目的影响和潜在意义
- FP8 量化优化带来实测收益：单次量化提速 **2.9–3.7×**，端到端去噪步减少约 1 秒、整体提速 2.3%，并消除最高 5.8 GiB 的 FP32 临时内存占用，直接提升低显存场景可用性。
- ROCm 修复使 MiniMax-H3 音频解码在 AMD GPU 上**从完全不可用变为可用**，且融合内核相比 PyTorch 模块提速 2.3–4×，显著扩展了项目的硬件覆盖面。
- Intel XPU 清理与上游计划表明项目正吸引**芯片厂商级投入**，有利于生态扩展和平台支持深度。

## 4. 值得关注的技术点
- FP8 直写技巧与 `fp8_quantize_range_triton` 的一致性设计，且经位级一致性验证，输出不变、风险低。
- `libdevice` 的后端可移植导入方式与 `rcp_rn` → `tl.math.div_rn` 的替换，是 Triton 跨 CUDA/ROCm 移植的典型范例。
- Intel 团队"先清理、后优化"的分步上游策略，为大型厂商贡献开源项目的协作模式提供了参考。

## 5. 对项目发展的影响
结合 README（LightX2V 是高效的视频生成与扩散推理框架，具备中英文文档和 Docker 支持），这批提交从三个维度推动项目：**硬件广度**上补齐 AMD 与 Intel 平台支持，**性能深度**上在 FP8 路径持续榨取效率，**模型覆盖**上扩展 MiniMax-H3 能力。这些均契合项目"高效推理"的核心目标，尤其性能与兼容性优化降低了用户在多样化硬件上的部署门槛，而厂商级贡献的涌入则增强了项目的长期维护与生态竞争力。

## 详细提交记录

### [20701d4](https://github.com/ModelTC/LightX2V/commit/20701d4ad68fcb884fe42f37deda70b8bdf33215)

- **作者**: Musisoul
- **时间**: 2026-12-14T11:42:16Z
- **提交信息**: Support moss-image base/sft inference (#1818)

### [9f181e7](https://github.com/ModelTC/LightX2V/commit/9f181e773cf93779e4d9c2fc449489ad518c912b)

- **作者**: LuFengqing
- **时间**: 2026-12-14T10:22:12Z
- **提交信息**: refactor(intel-xpu): clean up legacy platform ops and standardize naming (#1794)

Hi LightX2V maintainers! 👋
  
### Background & Motivation

First of all, a huge shout-out to the LightX2V maintainers! 🙌 You’ve
built an amazing and highly efficient framework for video generation and
diffusion inference.

Inside the **Intel PyTorch Team**, we have seen growing interest and
active demand for LightX2V from our **Data Center Group (DCG)**
customers. To better support their production workloads on Intel GPU
platforms, we have been maintaining an internal branch with targeted XPU
optimizations, model enablement, and kernel improvements.

We believe these optimizations will bring immense value to the broader
open-source community. Therefore, we plan to upstream these enhancements
in a structured, step-by-step manner for not only client GPUs but data
center GPUs.

As our first PR, we'd like to start with a small, low-risk cleanup of
the `lightx2v_platform` Intel XPU code to remove dead legacy code and
tidy up module organization before introducing new optimizations.

### Summary of Changes

- **Remove unused legacy MM weight classes**
(`lightx2v_platform/ops/mm/intel_xpu/mm_weight.py`):
- Removed `IntelXpuMmWeight` (`"intel_xpu_mm"`) and
`IntelXpuFp8MmWeight` (`"intel_xpu_fp8"`), which have no remaining
references across the repository and have been superseded by `"Default"`
and `"fp8-intel-xpu"` (`MMWeightFp8IntelXpu`).
- Cleaned up unused imports/constants left behind (`safe_open`,
`AI_DEVICE`, `MMWeightTemplate`, `IS_INTEL_XPU`, `os`,
  `PLATFORM_RMS_WEIGHT_REGISTER`).
- **Deduplicate `GET_DTYPE`**
(`lightx2v_platform/ops/mm/intel_xpu/mm_weight.py`):
- Reused `GET_DTYPE` from `lightx2v.utils.envs` instead of maintaining a
local copy of `DTYPE_MAP` / `GET_DTYPE()`.
- **Move TP RMSNorm to `norm/intel_xpu`**
(`lightx2v_platform/ops/mm/intel_xpu/mm_weight.py` →
`lightx2v_platform/ops/norm/intel_xpu/xpu_rms_norm.py`):
- Relocated `IntelTensorParallelRMSWeight` (`"IntelTensorParallelFP32"`)
to `xpu_rms_norm.py` where RMSNorm operators
  live. The registry key and import order remain unchanged.
- **Standardize platform naming**
(`lightx2v_platform/base/intel_xpu.py`, `lightx2v_platform/README.md`,
`lightx2v_platform/README_zh.md`):
- Removed the unused/incomplete `"xpu"` alias in
`PLATFORM_DEVICE_REGISTER` so platform selection consistently uses
  `PLATFORM=intel_xpu` (matching `lightx2v_platform/ops/__init__.py`).
- Updated the backend list in the READMEs from `Intel AIPC PTL` to
`Intel XPU`.

---------

Co-authored-by: zhangbilang <2045966653@qq.com>

### [5cd8301](https://github.com/ModelTC/LightX2V/commit/5cd83015f06805ef02fc24bf7ed48df5203d2e9e)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-14T09:13:41Z
- **提交信息**: minimax-h3-causal: reduce latency when switching reference images (#1817)

### [9f94b3d](https://github.com/ModelTC/LightX2V/commit/9f94b3d2261969eb916b9fb65bbd465303377582)

- **作者**: GaoYuYang
- **时间**: 2026-12-14T07:45:12Z
- **提交信息**: perf(fp8): store e4m3 directly in fp8_quantize_triton instead of an FP32 temporary plus a cast (#1774)

## Summary

`fp8_quantize_triton` runs `fp8_quantize_kernel` into an FP32 temporary
and then casts it with `.to(torch.float8_e4m3fn)`. Per element that is a
BF16 read (2 B) + FP32 write (4 B) + FP32 read (4 B) + FP8 write (1 B) =
11 B, a second kernel launch, and an M x K FP32 temporary. The kernel
can store e4m3 directly (as `fp8_quantize_range_triton` already does),
which is 3 B per element.

This PR passes the e4m3 output tensor to the kernel and drops the
temporary and the cast. Scales stay BF16, so the function's outputs are
unchanged.

Callers: the `fp8-triton` MM weight, the `fp8-q8f` fallback, and the
text-encoder `q_linear` FP8 path.

## Results

AMD Radeon AI PRO R9700 (gfx1201), ROCm 7.2.4, torch 2.10.0, triton
3.6.0. MiniMax-H3 DiT activation shapes, M = 37869 tokens
(768x1344x124); mean of 10 calls after 3 warmup calls, outputs compared
with the unpatched function on the same inputs.

| Input [M, K] | before | after | speedup | quantized bytes / scales |
| --- | --- | --- | --- | --- |
| [37869, 5376] (q/k/v, FFN in) | 3.74 ms | 1.28 ms | 2.9x | bitwise
identical |
| [37869, 7168] (attention out) | 4.99 ms | 1.35 ms | 3.7x | bitwise
identical |
| [37869, 14336] (FFN out) | 10.02 ms | 2.71 ms | 3.7x | bitwise
identical |

`fp8_gemm_triton` outputs fed by the new quantization are bitwise
identical as well.

End to end (MiniMax-H3 t2av, 768x1344x124, 4-step LoRA, `fp8-triton`
DiT, block offload, same GPU, sequential runs; measured on e8ddf40,
where `triton_kernels.py` is identical to main):

| | before | after |
| --- | --- | --- |
| Activation quantization per denoising step (50 blocks x 6 FP8 linears,
kernel times above) | 1.50 s | 0.46 s |
| Denoising step | 39.72 s | 38.71 s (-1.0 s) |
| End to end | 201.4 s | 196.6 s (-2.3%) |

The FP32 temporary is gone as well (4 x M x K bytes per call: 2.0 GiB
for the FFN output projection at 37.9k tokens and 5.8 GiB at 109k
tokens), which lowers the peak in long videos.

## NVIDIA

GeForce RTX 5090 (sm_120), torch 2.11.0+cu130, Triton 3.6.0; same shapes
and method. Quantized bytes, scales and the `fp8_gemm_triton` outputs
are bitwise identical here as well.

| Input [M, K] | before | after | speedup |
| --- | --- | --- | --- |
| [37869, 5376] (q/k/v, FFN in) | 1.47 ms | 0.39 ms | 3.7x |
| [37869, 7168] (attention out) | 1.95 ms | 0.52 ms | 3.8x |
| [37869, 14336] (FFN out) | 3.90 ms | 1.04 ms | 3.8x |

Activation quantization per denoising step (50 blocks x 6 FP8 linears):
0.59 -> 0.16 s.

### [f2c0a34](https://github.com/ModelTC/LightX2V/commit/f2c0a3477d790c848a9c004807810ea3bc8759c5)

- **作者**: GaoYuYang
- **时间**: 2026-12-14T07:40:24Z
- **提交信息**: fix(minimax_h3): use the portable Triton libdevice in the audio VAE kernel so it compiles on ROCm (#1771)

## Summary

`lightx2v/models/audio_encoders/hf/minimax_h3/triton_ops.py` (added in
#1721) imports `triton.language.extra.cuda.libdevice`. On ROCm the
kernel fails to compile:

```
RuntimeError: Implicit conversion of CUDA __nv_expf device function has been dropped; please, update your source
program to use triton.language.extra.<op> to replace triton.language.extra.cuda.<op>
```

so every MiniMax-H3 request that decodes audio fails on AMD GPUs. This
PR imports `triton.language.extra.libdevice` (dispatched per backend)
and replaces `libdevice.rcp_rn(x)`, which the HIP libdevice does not
provide, with `tl.math.div_rn(1.0, x)` (the same correctly rounded
reciprocal).

## Results

AMD Radeon AI PRO R9700 (gfx1201), ROCm 7.2.4, torch 2.10.0, triton
3.6.0: MiniMax-H3 t2av at 768x1344x124 fails in the audio decoder on
main and completes with this patch (the output has a non-silent audio
track without clipping).

The audio decoder now runs the fused kernels from #1721 on AMD as well.
Compared with its PyTorch modules (the path before #1721; on ROCm
LightX2V disables cuDNN/MIOpen, so the grouped transposed convolution
runs one GEMM + col2im per batch item and channel group):

| | PyTorch modules | fused kernels |
| --- | --- | --- |
| Audio VAE decode, 124 frames (207 latent frames), weights on the GPU |
0.83 s | 0.21 s (4.0x) |
| Audio VAE decode, 362 frames (603 latent frames), weights on the GPU |
1.42 s | 0.63 s (2.3x) |
| Audio decode in a full 124-frame request (`vae_cpu_offload`: weights
moved in and out) | 1.28 s | 0.40 s |
| Full 124-frame request | 200.0 s | 199.3 s |

Decodes are medians of 5, alternating the two paths in one process; the
output matches the PyTorch modules to 100 dB SNR (max abs diff 9e-5).
Full requests: `fp8-triton` DiT, 4-step LoRA, one request per path after
a warmup, back to back on the same GPU, with the PyTorch modules forced
by patching `MiniMaxH3AudioActivation1d.forward`.

## NVIDIA

No change. GeForce RTX 5090 (sm_120), torch 2.11.0+cu130, Triton 3.6.0:
the H3 audio VAE decoder with the released checkpoint and random latents
of 207 and 603 frames (124- and 362-frame videos), before and after this
patch:

| | 207 frames | 603 frames |
| --- | --- | --- |
| All 127 fused activations, both kernels on the same real inputs |
bitwise identical | bitwise identical |
| Decoded waveform | bitwise identical | bitwise identical |
| Audio decode, median of 5 (before -> after) | 17.5 -> 17.1 ms | 41.8
-> 41.7 ms |
| Per-activation kernel time, after / before | 0.99-1.00 | 0.98-1.00 |

Why: compiled for sm_80, sm_90 and sm_120, `exp` and `sin` resolve to
the same `__nv_expf` / `__nv_sinf` (`triton.language.extra.libdevice`
dispatches to the CUDA libdevice on NVIDIA, since Triton 3.0; it is also
what Inductor imports). The reciprocal changes from `rcp.rn.ftz.f32` to
`div.rn.f32`; both are correctly rounded and differ only for subnormal
values, while the input is `exp(beta) + 1e-9` (0.29-5.62 over the
checkpoint). The main path gains one SASS instruction; the rest of the
added code is the division's out-of-line slow path for special values.

## Notes

Other kernels import `triton.language.extra.cuda.libdevice` too
(`common/ops/norm/l2_normalize.py`,
`common/ops/mm/fused_gelu_linear.py`,
`common/ops/attn/kernels/ulysses_layout.py`,
`models/video_encoders/hf/minimax_h3_causal/rgb.py`,
`common/kvcache/attn/kernels/sage_*.py`); they are not on the H3 t2av
path and are left for a follow-up.

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-15
**监控日期**: 2026-12-14
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35106
- **最后更新**: 2026-12-14T23:20:31Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 2
- **主要提交者**: Ziyu Lin, Sayak Paul

## AI分析总结

# huggingface/diffusers 昨日提交分析（第1/1批，共3条）

## 1. 主要更新类型
- **Bug修复**：修复 LoRA 适配器元数据处理问题（#15412）
- **重构/清理**：移除废弃的 `use_peftbackend` 检查和测试中的 `xfail` 标记（#15595、#15596）

## 2. 关键变更点及与项目方向的关系

- **LoRA 元数据过滤（#15412）**：`_create_lora_config` 此前会将检查点的 `lora_adapter_metadata` 原样传给 peft 的 `LoraConfig`，其中可能包含 `megatron_config` 和 `megatron_core` 字段，导致 peft 尝试导入 Megatron 模块并构建张量并行层——而 Diffusers 的模型从不使用这些层。修复方案是过滤这两个字段，并在检查点请求 Megatron 时发出警告。
- **测试重构**：相关测试从私有方法 `_create_lora_config` 迁移到 `LoraTesterMixin`，通过公开的 `save_lora_adapter` / `load_lora_adapter` 流程验证，并检查加载后模型上的 `peft_config`，提升了测试的覆盖面和可维护性。
- **PEFT 后端统一清理（#15595、#15596）**：移除残留的 `use_peftbackend` 条件判断和过期的 `xfail` 标记，表明项目正将 PEFT 作为 LoRA 的默认/唯一后端，简化代码路径。

## 3. 对项目的影响和潜在意义

- **提升兼容性与健壮性**：用户从 Megatron 训练的 LoRA 检查点加载到 Diffusers 时不再触发意外的模块导入错误，降低了跨框架生态的使用门槛。
- **代码库瘦身**：连续清理 `use_peftbackend` 分支说明项目正在完成 PEFT 后端的统一迁移，减少双路径维护成本。
- **测试质量提升**：通过公共 API 路径测试使回归检测更贴近真实使用场景。

## 4. 值得关注的技术点

- `LoraConfig.to_dict()` 默认包含 `megatron_config` / `megatron_core`（值为默认），因此警告仅在 `megatron_config` 被实际设置时触发——这种精确的条件设计避免了误报。
- 私有方法测试迁移到 Mixin 模式，使所有使用 `LoraTesterMixin` 的模型自动获得该测试覆盖，体现了测试复用的工程实践。
- 修复采用"过滤+警告"而非硬性报错，兼顾了兼容性与用户提示。

## 5. 基于项目背景对发展方向的影响

Diffusers 作为 HuggingFace 的扩散模型核心库，其目标是提供统一、易用的模型加载与推理接口。这批提交体现了项目在 **LoRA/PEFT 生态整合上的持续打磨**：一方面通过过滤 Megatron 专属字段来扩展对第三方训练框架产出物的兼容，另一方面通过清理遗留的后端开关来收敛代码路径，为后续更稳定的 LoRA 支持奠定基础。这类"防御性修复+技术债清理"的组合是库进入成熟期的典型信号，有助于提升用户从训练到推理全链路的可靠性。

## 详细提交记录

### [53daeb5](https://github.com/huggingface/diffusers/commit/53daeb594cfd53bc3ed709a1ef1ae8c8ac0d506d)

- **作者**: Sayak Paul
- **时间**: 2026-12-14T11:51:40Z
- **提交信息**: [tests] remove xfail from test_lora_fuse_nan. (#15596)

remove xfail from test_lora_fuse_nan.

### [aaec5a8](https://github.com/huggingface/diffusers/commit/aaec5a8386092bd90d347513329c550b4e2e26c2)

- **作者**: Sayak Paul
- **时间**: 2026-12-14T10:41:49Z
- **提交信息**: [lora] remove more use_peftbackend checks. (#15595)

remove more use_peftbackend checks.

### [9909db3](https://github.com/huggingface/diffusers/commit/9909db35e813ad2cef352dbd80caea7bdade6533)

- **作者**: Ziyu Lin
- **时间**: 2026-12-14T03:09:51Z
- **提交信息**: [LoRA] Ignore Megatron fields in LoRA adapter metadata (#15412)

* [LoRA] Ignore Megatron fields in LoRA adapter metadata

`_create_lora_config` passed a checkpoint's `lora_adapter_metadata` to
`LoraConfig` as-is. That metadata can set `megatron_config` and
`megatron_core`, which make peft build Megatron tensor-parallel layers by
importing the module named in `megatron_core`. Diffusers models never use
these layers, so drop both fields from the metadata and warn when a
checkpoint requests Megatron.

Regularly saved adapters always carry the two fields with their default
values (`LoraConfig.to_dict()` includes them), so the warning only fires
when `megatron_config` is set.

* [LoRA] Test Megatron metadata filtering through load_lora_adapter

Move the tests off the private `_create_lora_config` and into
`LoraTesterMixin`, so they go through `save_lora_adapter` /
`load_lora_adapter` for every model using the mixin. Also check the
`peft_config` stored on the model after loading.

---------

Co-authored-by: LinZiyu <221020063@fzu.edu.cn>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-15
**监控日期**: 2026-12-14
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39850
- **最后更新**: 2026-12-15T03:29:25Z

## 提交统计

- **昨日提交总数**: 95
- **提交者数量**: 50
- **主要提交者**: Jensen, nvsamlu, EdwardXuy

## AI分析总结

# SGLang 昨日提交总结（共 95 条）

## 一、主要更新分布
- **性能优化（约 37 条）**：集中在扩散模型、MoE、AMD/NVIDIA/Intel 后端、内核调度与内存传输。
- **Bug 修复（约 28 条）**：调度器稳定性、mem_cache 资源核算、采样参数、LoRA、多模态与 NPU。
- **功能新增（约 19 条）**：DMTP 投机解码、DeepGEMM 适配器、HiCache GPU 页面暂存、运行时可调调度策略、新模型/格式支持。
- **重构、文档与测试（约 11 条）**：mem_cache/dspark 整改、Cookbook 文档、CI 精简与依赖升级。

## 二、关键变更与项目方向
- **扩散模型与多模态深度优化**：针对 Qwen-Image、SensiNova、Vidu-S3、MiniMax 等图像/视频生成模型，通过 CFG 分支共享、KV 复用、GEMM 融合、流水线与联合序列并行降低显存与延迟，标志项目从纯 LLM 推理向多模态统一推理平台扩展。
- **PD 分离与分布式能力强化**：tokenizer_manager 裁剪多模态张量、Mooncake 分片传输、hicache 写穿批处理、Ergo 显式 all-reduce EP、MLA 的 PP prefill 提前发送、可中断 prefill CUDA 图，均服务于大规模高吞吐部署。
- **mem_cache 系统性整改**：窗口退役定价统一为"单一所有者"、流式请求额度记账、并发度量统一、fused draft 布局、disagg 失败请求 KV 及时释放、验证 scratch 池隔离，系统梳理了缓存与投机解码的资源核算逻辑。
- **调度策略演进**：新增运行时可调的运行中请求上限与最短 prefill 优先调度，提升服务灵活性与公平性。
- **硬件后端多元化**：AMD（gfx950、Muse-Spark、MXFP4）、NVIDIA（SM103/SM120 优先 FA4、H20-3e）、Intel XPU/Xeon CI、Ascend NPU、FlashInfer 升级至 0.7.7，多后端治理与依赖解耦并行。
- **稳定性优先**：LoRA 加载、采样参数校验等将"崩溃调度器"改为"干净报错"，线性注意力内核 grid 修正、Triton constexpr 包装修复等消除长期运行风险。

## 三、值得关注的技术点
- **DMTP 投机解码**：原生 MTP T1 结合双锚点 DFlash2，是推测解码路线的重要进展。
- **DeepEP v2 图断点与 CUDA 图联动校验**：将图捕获、dispatch 预算与 NVLink UUID 感知的设备解析串成安全链。
- **BF16 路由 GEMM + FP32 输出**：MoE 路由上兼顾吞吐与数值稳定。
- **HiCache 分层缓存体系**：GPU 页面暂存、IPC 映射保留、写穿批处理、WeightCache 快照/加载接口，为多模型热切换与弹性扩缩容铺路。
- **Grouped GEMM 优化 RoboTwin MoE**：VLA 机器人模型端到端调优。
- **AI 辅助开发深度采用**：大量提交带 Claude/GPT/Gemini/Devin 共同署名，开发节奏显著加快。

## 四、对项目发展的整体影响
这些提交表明 SGLang 正从"快速 LLM 推理引擎"演进为覆盖 LLM、VLM、扩散模型、VLA 的**统一多模态推理平台**。性能层面继续榨取多硬件潜力；架构层面通过 mem_cache 核算统一、调度器运行时可调、PD 分离容错强化了大规模服务可靠性；生态层面以新模型、新格式（NVFP4、Ergo、Zaya1.5 等）与广泛后端适配扩大覆盖面。功能扩张与工程成熟并行的高速发展，也对 CI 效率与代码审查提出更高要求。

## 详细提交记录

### [2e64d25](https://github.com/sgl-project/sglang/commit/2e64d25d1312e677ba40503748eb44f7bddc7e52)

- **作者**: torpedo_leaf
- **时间**: 2026-12-14T23:59:36Z
- **提交信息**: [Perf] tokenizer_manager: Strip unused multimodal pixel tensors on PD decode dispatch (#54560)

Co-authored-by: GPT-6.2 Sol <noreply@openai.com>
Co-authored-by: Gemini 4 Neon <google@noreply.invalid>

### [b7f7e98](https://github.com/sgl-project/sglang/commit/b7f7e98cfdd64927278407feff21f1aa633709f6)

- **作者**: HEJIAN SANG
- **时间**: 2026-12-14T23:28:24Z
- **提交信息**: [Fix] weight_checker: Skip MRotaryEmbedding's axis_map buffer (#54805)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8858d86](https://github.com/sgl-project/sglang/commit/8858d86a86b65b93bb4059236ab9a9942ff24485)

- **作者**: Yihao Wang
- **时间**: 2026-12-14T23:13:13Z
- **提交信息**: [CI] pr-test: Skip remaining hardware CI workflows for Cookbook command JSON changes (#55486)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [29e515d](https://github.com/sgl-project/sglang/commit/29e515d875b231c84ff3f7901f2591a3855dd992)

- **作者**: Yihao Wang
- **时间**: 2026-12-14T23:11:30Z
- **提交信息**: [CI] xing4_0: Move test_xing4_0_model from base-b to nightly (#53620)

### [a9e0d98](https://github.com/sgl-project/sglang/commit/a9e0d98acd8625bab4ca0732028885be444903f4)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-14T23:00:24Z
- **提交信息**: [Fix] lora: Spell out `--max-running-requests` in the LoRA update test (#58155)

### [bd72dcf](https://github.com/sgl-project/sglang/commit/bd72dcf7eabb5587b78c580366eccfd086d1e06e)

- **作者**: zanes-ops
- **时间**: 2026-12-14T22:47:19Z
- **提交信息**: [Fix] weight_cache: Keep IPC mappings once imported and check the served spec (#56540)

Co-authored-by: shunkangz <182541032+Shunkangz@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [6d3b39e](https://github.com/sgl-project/sglang/commit/6d3b39e41e6f0407e2e9f22c54f6130bfe18b447)

- **作者**: Pinjie Xu
- **时间**: 2026-12-14T22:33:01Z
- **提交信息**: [Perf] diffusion/LingBot-VLA-2.0: Enable per-request quality control and optimize RoboTwin MoE with grouped GEMM (#57952)

Signed-off-by: pinjie <pinjiex@nvidia.com>

### [7b66697](https://github.com/sgl-project/sglang/commit/7b666974bec69b2d3089ae26c8b061d7ef344ac5)

- **作者**: Qiaolin Yu
- **时间**: 2026-12-14T22:28:22Z
- **提交信息**: [Feat] spec: DMTP (native MTP T1 + dual-anchor DFlash2) for Qwen4 (#55468)

### [6edb8e0](https://github.com/sgl-project/sglang/commit/6edb8e0787a6082b36e38fb5bbae98fc6a7d4e88)

- **作者**: Aarne Talman
- **时间**: 2026-12-14T21:30:45Z
- **提交信息**: [Perf] [AMD] deterministic: Faster Triton MoE config above 64 tokens on gfx950 (#46323)

### [0286995](https://github.com/sgl-project/sglang/commit/028699542e74174480762d37088365431f914ae8)

- **作者**: Bowen Wang
- **时间**: 2026-12-14T21:20:16Z
- **提交信息**: [Doc] cookbook: Add CUDA IPC transport to GLM-5.3-Flash with its measured TTFT and KV cost (#57916)

### [704c330](https://github.com/sgl-project/sglang/commit/704c3301f339bfd59b1de07b7303eaae9bb2b511)

- **作者**: HAI
- **时间**: 2026-12-14T21:19:45Z
- **提交信息**: Revert "[Perf] [AMD] muse-spark: Faster dense GEMMs and less per-layer overhead in the decode / verify step" (#58147)

### [bbeaf48](https://github.com/sgl-project/sglang/commit/bbeaf48112aec7ba3fa5de5862d4bf0bb80696dd)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-14T21:12:58Z
- **提交信息**: [Test] hicache: Give the PP sync batching test's fake cache a backup queue after #40363 (#58084)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f789399](https://github.com/sgl-project/sglang/commit/f78939950d2be702b4bd312e61a76643cd28b25a)

- **作者**: Bishwo Adhikari
- **时间**: 2026-12-14T20:27:17Z
- **提交信息**: [Perf] [AMD] MiniMax-M3: Run the vision tower's unquantized linear with F.linear (#54128)

Signed-off-by: Bishwo Adhikari <bishwo.adhikari@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [ffa9da9](https://github.com/sgl-project/sglang/commit/ffa9da935590880b3e5c60b9309f18b3ed20f6cd)

- **作者**: Bishwo Adhikari
- **时间**: 2026-12-14T20:26:41Z
- **提交信息**: [Fix] [AMD] minimax: Stop the qk-norm/RoPE cache kernel from compiling per batch shape (#54200)

Signed-off-by: Bishwo Adhikari <bishwo.adhikari@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [e644b3e](https://github.com/sgl-project/sglang/commit/e644b3ed3969590410faaba2daf1df7c85af0b7b)

- **作者**: Mick
- **时间**: 2026-12-14T19:37:39Z
- **提交信息**: [Doc] diffusion: Consolidate model discovery in the Cookbook (#58128)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [4aeca41](https://github.com/sgl-project/sglang/commit/4aeca41a547d94c9972da7011f835f07fb0b1044)

- **作者**: Mick
- **时间**: 2026-12-14T19:30:25Z
- **提交信息**: [Fix] VLM: Warm every DP replica and every data-parallel encoder rank at startup (#57317)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [0f3830f](https://github.com/sgl-project/sglang/commit/0f3830f544542d0e44179bdbb6c1cec7a26b33f8)

- **作者**: Mick
- **时间**: 2026-12-14T18:30:41Z
- **提交信息**: [Perf] multimodal: Reuse the fast-processor CUDA pool and release it when idle (#55516)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [87dc239](https://github.com/sgl-project/sglang/commit/87dc239990fe60440654d289bcc9a8d2b4ae251c)

- **作者**: Mick
- **时间**: 2026-12-14T18:20:25Z
- **提交信息**: [Feat] diffusion/action: Commit Praxis sessions only after successful inference (#57572)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [3babbdb](https://github.com/sgl-project/sglang/commit/3babbdb3af8470f493a55ae2033abcde8aa0f999)

- **作者**: Mick
- **时间**: 2026-12-14T18:19:07Z
- **提交信息**: [Doc] cookbook: Link recipe and directory tags to matching models (#57938)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [ff34db9](https://github.com/sgl-project/sglang/commit/ff34db9057651186a748828d3efade81ddbeeab3)

- **作者**: Mick
- **时间**: 2026-12-14T18:18:35Z
- **提交信息**: [Fix] diffusion/vidu_s3: Keep the folded text encoder resident when its shard fits (#57968)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [951b587](https://github.com/sgl-project/sglang/commit/951b58708b97ee67b4ef2a93a4088b8bae1c5d66)

- **作者**: Ke Bao
- **时间**: 2026-12-14T17:57:42Z
- **提交信息**: [Doc] cookbook: Add DeepSeek V4.1 Flash 1214 variant (#58108)

### [eb6e9b0](https://github.com/sgl-project/sglang/commit/eb6e9b06eb63b77c6acf7c5cb750cecf227c8d19)

- **作者**: Yiqi Yang
- **时间**: 2026-12-14T15:06:58Z
- **提交信息**: [Fix] openai: Align native Qwen4 tool-result media with prompt order (#55562)

Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>
Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [db37836](https://github.com/sgl-project/sglang/commit/db37836dec4e275a6da4c36eaadc08d7f07aeb6e)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T15:06:02Z
- **提交信息**: [Perf] diffusion/sensenova: Replay both CFG branches for a single high-quality image (#57594)

Signed-off-by: BBuf <1182563586@qq.com>

### [37b34be](https://github.com/sgl-project/sglang/commit/37b34bee50ed714fae7cd419b68051ba65c4c335)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T14:54:20Z
- **提交信息**: [Perf] [NVIDIA] gemm: Reuse small-M W8A16 for Qwen3.6 block-FP8 projections on SM103 (#57971)

### [c160755](https://github.com/sgl-project/sglang/commit/c160755a3cd24e2d88081249fb37d025122cf62e)

- **作者**: Shuwen Wang
- **时间**: 2026-12-14T13:59:39Z
- **提交信息**: [Perf] hicache: Queue and batch write-through backups off the request-finish path (#40363)

### [efb1220](https://github.com/sgl-project/sglang/commit/efb1220eb45f39bc2b6530d3f50ca03bf370ae4c)

- **作者**: Marina Ma
- **时间**: 2026-12-14T13:53:40Z
- **提交信息**: [Fix] diffusion/ltx2: Round num_frames to 8k+1 so the audio matches the decoded video (#51418)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [b577853](https://github.com/sgl-project/sglang/commit/b5778536c5bd57e6175a6b72b9131fd76ef5cf79)

- **作者**: labAxiaoming
- **时间**: 2026-12-14T13:53:27Z
- **提交信息**: [Fix] triton: Add constexpr wrapping for next_power_of_2 and avoid double wrapping (#52061)

### [47b8640](https://github.com/sgl-project/sglang/commit/47b86404aeb69960312fe3f3ee7230019c1d5c38)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T13:27:26Z
- **提交信息**: [Perf] diffusion: Overlap Qwen-Image 2.1 projections with two-rank Ulysses exchanges on SM120 (#57555)

Signed-off-by: BBuf <1182563586@qq.com>

### [4006e9c](https://github.com/sgl-project/sglang/commit/4006e9cbb8c871af8e976a4447c78cf2bbc77d0b)

- **作者**: nvsamlu
- **时间**: 2026-12-14T12:45:24Z
- **提交信息**: [Perf] [NVIDIA] kimi-k3: Autotune the routed MoE at the PD-prefill token ceiling (#56011)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c91a64d](https://github.com/sgl-project/sglang/commit/c91a64dc3a4fb5903b8ee02509fc3d6441969304)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T12:41:14Z
- **提交信息**: [Perf] diffusion: Share the MOSS-Image FFN across CFG branches (#57665)

Signed-off-by: BBuf <1182563586@qq.com>

### [e3397d9](https://github.com/sgl-project/sglang/commit/e3397d9b9d394f5ce3f48bc57af86db5cd8f8045)

- **作者**: Akshat Anand
- **时间**: 2026-12-14T12:36:34Z
- **提交信息**: [Fix] diffusion: Index the caller's modulation tensors in select01 and drop the zero scale-shift fast path (#56285)

Co-authored-by: cipheraxat <cipheraxat@users.noreply.github.com>
Co-authored-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>

### [4ab3db3](https://github.com/sgl-project/sglang/commit/4ab3db3b570f1eaaff2910297dcd109fd0a6b03b)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-14T11:31:02Z
- **提交信息**: [Feat] model: Add DeepGEMM MegaMoE adapter for Amazon Ergo (#55074)

Co-authored-by: Liqiang Lu <liqiangl@nvidia.com>

### [22cc4c0](https://github.com/sgl-project/sglang/commit/22cc4c02cbada07bfffd1ef1b979d838f786352e)

- **作者**: Yiqi Yang
- **时间**: 2026-12-14T10:43:05Z
- **提交信息**: [Fix] hicache: Guard stale superseded prefetch operations in hit-alloc drain (#56626)

### [6f79e0f](https://github.com/sgl-project/sglang/commit/6f79e0f5d02085cef1bc316003c72f68b97ed99e)

- **作者**: Duyi-Wang
- **时间**: 2026-12-14T10:26:36Z
- **提交信息**: [Perf] [AMD] muse-spark: Faster dense GEMMs and less per-layer overhead in the decode / verify step (#52816)

### [39b7ca9](https://github.com/sgl-project/sglang/commit/39b7ca9f005f17af9b34b3864fe2d5e3596aa06f)

- **作者**: Duyi-Wang
- **时间**: 2026-12-14T10:15:56Z
- **提交信息**: [Perf] [AMD] muse-spark: Faster prefill-width QKV/O, pooler/unpooler and BF16 expert GEMMs (#52812)

Co-authored-by: HAI <hixiao@gmail.com>

### [2f6d461](https://github.com/sgl-project/sglang/commit/2f6d46189c7d982290b9a22faabdef8e717b7b84)

- **作者**: Duyi-Wang
- **时间**: 2026-12-14T10:11:44Z
- **提交信息**: [Perf] [AMD] muse-spark: Expert placement for the gfx950 MXFP4 experts (#52811)

### [19ce722](https://github.com/sgl-project/sglang/commit/19ce72251038fc0ffba7db7953228ef0618d4d32)

- **作者**: Chenye Charlie Zhu
- **时间**: 2026-12-14T09:59:43Z
- **提交信息**: [Perf] SANA-Video: Compact Masked Cross Attention tokens with Dual Width BCG capture (#49469)

Co-authored-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>

### [c7d7af6](https://github.com/sgl-project/sglang/commit/c7d7af6295b680816126451eca159a4196632557)

- **作者**: Zhangheng
- **时间**: 2026-12-14T09:39:50Z
- **提交信息**: [CI] simulator: Auto-discover simulator tests by pytest marker (#57974)

### [0c636b6](https://github.com/sgl-project/sglang/commit/0c636b6d7e05a23d18636812826bfb2c5c0884c2)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T09:35:24Z
- **提交信息**: [Perf] diffusion: Reuse Qwen-Image 2.1 prefix K/V across cached graph steps (#57570)

Signed-off-by: BBuf <1182563586@qq.com>

### [6f663bc](https://github.com/sgl-project/sglang/commit/6f663bc29647fc1586a128cf368535399cdcd8da)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T09:35:11Z
- **提交信息**: [Perf] diffusion/sensenova: Replay text prefill for single-image generation (#57637)

Signed-off-by: BBuf <1182563586@qq.com>

### [4dfbb35](https://github.com/sgl-project/sglang/commit/4dfbb353d57dfbfda7620279acbfc8e05ee59e16)

- **作者**: Yizhi
- **时间**: 2026-12-14T09:34:04Z
- **提交信息**: [Perf] [NVIDIA] moe: Add H20-3e Triton 3.8.0 MoE configs for Qwen4-35B-A3B (FP8 TP1/2/4, BF16 TP2/4) (#56981)

Co-authored-by: Yizhi <11884509+taoyizhi68@users.noreply.github.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [ec787df](https://github.com/sgl-project/sglang/commit/ec787dfbcc8d814f7835c2f3e19a330bf518c703)

- **作者**: Aarne Talman
- **时间**: 2026-12-14T09:24:04Z
- **提交信息**: [Fix] [AMD] deterministic: Keep the causal conv1d prefill on Triton in batch-invariant mode (#57054)

### [fee3b42](https://github.com/sgl-project/sglang/commit/fee3b42f557ecb3ce7d87ea59e3aa63dea0cc778)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-14T09:22:08Z
- **提交信息**: [Fix] rust-server: Restore add_bos_token as the Python tokenizer does (#49530)

Signed-off-by: Phạm Phú Lợi <127595669+phphlio1@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [d63f94d](https://github.com/sgl-project/sglang/commit/d63f94d40f1b6c743aafe80a4ed571ac26bcbd72)

- **作者**: Shunkangz
- **时间**: 2026-12-14T09:17:10Z
- **提交信息**: [Feat] hicache: Add GPU page staging for page-unified direct-linker (#56252)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [a08d82b](https://github.com/sgl-project/sglang/commit/a08d82ba766b6a6a42278ee221b613674252f520)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-14T09:15:53Z
- **提交信息**: [Fix] cookbook: Omit HiCache from DeepSeek V4.1 PD decode commands (#56186)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [5e8689c](https://github.com/sgl-project/sglang/commit/5e8689c982d32da22eec6500a7cbf7c47fff19fe)

- **作者**: YAMY
- **时间**: 2026-12-14T09:15:20Z
- **提交信息**: [Perf] disaggregation: Shard Mooncake transfers by bootstrap room (#42163)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e0464a3](https://github.com/sgl-project/sglang/commit/e0464a3eac5dd2ac61f7be6912d022ccb16e02da)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-14T09:07:43Z
- **提交信息**: [Test] spec: Give the post-verify commit test's fakes a request table after #57830 (#57921)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1845313](https://github.com/sgl-project/sglang/commit/18453132a0f99bcb3806792bff83d3712a9c1205)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-14T08:59:21Z
- **提交信息**: [Test] inkling: Fix the request-unit verify commit test after #57830 (#57882)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1b2eb5b](https://github.com/sgl-project/sglang/commit/1b2eb5b1519dc8be2aeb6e54f79215657e22ae52)

- **作者**: Yuhao Yang
- **时间**: 2026-12-14T08:55:41Z
- **提交信息**: [Feat] sglang-processor: Render MiniMax-M3 image chats with one placeholder per image (#54194)

### [43e0de9](https://github.com/sgl-project/sglang/commit/43e0de9b045534d96a34d8787f50f1185c297542)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T08:49:19Z
- **提交信息**: [Perf] diffusion/anima: Fuse BF16 Q/K RMSNorm with FP32 RoPE on SM103 (#57511)

Signed-off-by: BBuf <1182563586@qq.com>

### [e64bd2a](https://github.com/sgl-project/sglang/commit/e64bd2a5ffefaef081d5736e72bb7e14446261cd)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T08:49:06Z
- **提交信息**: [Perf] diffusion/sensenova: Replay image generation for paired requests (#57536)

Signed-off-by: BBuf <1182563586@qq.com>

### [8e4fe8b](https://github.com/sgl-project/sglang/commit/8e4fe8b74c086b008f5a5e6afead15d9fc5268b0)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-14T08:48:51Z
- **提交信息**: [Perf] diffusion: Skip Vidu-S3 Editing Mini source upsampling on VAE cache hits (#57565)

Signed-off-by: BBuf <1182563586@qq.com>

### [86c273e](https://github.com/sgl-project/sglang/commit/86c273e292fe0ba18ba50cfd6d1ebc67c316685a)

- **作者**: Zhangheng
- **时间**: 2026-12-14T08:47:50Z
- **提交信息**: [Perf] simulator: Vectorize CPU paged alloc_extend at page level (#57967)

### [cc20197](https://github.com/sgl-project/sglang/commit/cc20197854889b72a765c306aa35051bbd3c9a00)

- **作者**: Ruiyan Ma
- **时间**: 2026-12-14T08:47:00Z
- **提交信息**: [Fix] simulator: Fix HiCache L2 load-back overhead, layer-wise pipelining, and physical hooks (#57867)

### [f53985e](https://github.com/sgl-project/sglang/commit/f53985e2104607b3d14040114992aaf4334ed4c9)

- **作者**: Butterfingrz
- **时间**: 2026-12-14T08:42:59Z
- **提交信息**: [Perf] [NVIDIA] diffusion: Pipeline TP2 PCIe peer partials via copy-engine push (MiniMax-H3,Qwen-Image-2.1, Z-Image) (#55589)

Signed-off-by: 13524387014@163.com

### [d706676](https://github.com/sgl-project/sglang/commit/d70667680c6958adcd34da64802bc776baf6761d)

- **作者**: yuchengliu1
- **时间**: 2026-12-14T08:34:36Z
- **提交信息**: [Feat] [Intel] xpu_kernel: update sglang-kernel-xpu to 0.8.0 (#57970)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [e62d50a](https://github.com/sgl-project/sglang/commit/e62d50aa8023113c4b64bf4b2822b956178222db)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-14T08:19:20Z
- **提交信息**: [Fix] lora: Fail runtime adapter loads and unloads cleanly instead of crashing the scheduler (#57918)

### [9d4fa7f](https://github.com/sgl-project/sglang/commit/9d4fa7f06c4b90b8c73a524cdb473134062d9cfb)

- **作者**: ybyang
- **时间**: 2026-12-14T08:19:08Z
- **提交信息**: [Fix] sampling: Reject bad top_k / reserved custom_params per request instead of crashing the scheduler (#57920)

Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [40ed760](https://github.com/sgl-project/sglang/commit/40ed760b140fdd70c9438becbd7f3d14a3f4519f)

- **作者**: Shunkangz
- **时间**: 2026-12-14T08:04:58Z
- **提交信息**: [Perf] kv-shard: Free tree-held KV pages by their rotation phase (#55935)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [935e115](https://github.com/sgl-project/sglang/commit/935e115ea1bd7bb8b68e700f1eb65c6366494711)

- **作者**: Jagdish Singh Samant
- **时间**: 2026-12-14T07:47:17Z
- **提交信息**: [Fix] [Intel] deps: Pin compressed-tensors to 0.18.0 for XPU (#56910)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [900b5d7](https://github.com/sgl-project/sglang/commit/900b5d7b00284a8bb0ee23983a1f5883935cd283)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-14T07:33:38Z
- **提交信息**: [Feat] model/ergo: Add explicit all-reduce EP, BF16 router GEMM, and breakable prefill CUDA graphs (#54787)

Honor explicit all-reduce expert parallelism, reject unsupported flashinfer_mxfp4 for Ergo configs with routed MoE layers at startup, finalize indexed expert rows directly from src2dst, and pack shared and routed reductions during decode and verification while within the custom all-reduce buffer limit. Compute router logits with BF16 GEMM and FP32 output. Gate DeepEP v2 eager graph breaks on breakable prefill CUDA graph execution, include capturable breakable prefill buckets in the DeepEP v2 dispatch budget check, and verify NVLink domain membership with UUID-aware CUDA_VISIBLE_DEVICES resolution before constructing a direct-mode ElasticBuffer.

Co-authored-by: Jhao-Ting Chen <jhaotingc@nvidia.com>

### [f268bb8](https://github.com/sgl-project/sglang/commit/f268bb8803f4b27a314b83a97d54352db9bf0930)

- **作者**: EdwardXuy
- **时间**: 2026-12-14T07:28:28Z
- **提交信息**: [Test] [NPU] kimi_k3: remove deprecated SGLANG_DSPARK_FOLDED_SAMPLING env from decode prefix case (#57907)

### [004827c](https://github.com/sgl-project/sglang/commit/004827c913031eaffed9b171439adcbff7a495cc)

- **作者**: Yiqi Yang
- **时间**: 2026-12-14T07:24:11Z
- **提交信息**: [Fix] multimodal: Remove unnecessary pin_memory() in CPU video decoding and preprocessing (#52205)

### [0023321](https://github.com/sgl-project/sglang/commit/00233218d063a7cca0dd3be26baab418ac1ff4ae)

- **作者**: Jensen
- **时间**: 2026-12-14T07:15:28Z
- **提交信息**: [Perf] [Ascend] dsv4: Reduce memory use when building RoPE tables (#57701)

### [68aa558](https://github.com/sgl-project/sglang/commit/68aa558e6e57f93a3cc73d1332d3cee48f73d28f)

- **作者**: Cheng Wan
- **时间**: 2026-12-14T06:38:08Z
- **提交信息**: [Fix] mem_cache: Price the prefill window lag only where retirement applies it (#57692)

### [7130e12](https://github.com/sgl-project/sglang/commit/7130e121bb8a740011b88f435be064eee65f254a)

- **作者**: Cheng Wan
- **时间**: 2026-12-14T06:37:39Z
- **提交信息**: [Refactor] mem_cache: Give window retirement and its price one owner (#57655)

### [3a51898](https://github.com/sgl-project/sglang/commit/3a518980183b1d6918d773afa9e84fb928b17f22)

- **作者**: Cheng Wan
- **时间**: 2026-12-14T06:37:10Z
- **提交信息**: [Fix] mem_cache: Credit a streaming turn only with its record's window rows (#57687)

### [e7a6c7f](https://github.com/sgl-project/sglang/commit/e7a6c7ff81d157da87289f0ccbe0d9a52aafca38)

- **作者**: Cheng Wan
- **时间**: 2026-12-14T06:36:42Z
- **提交信息**: [Fix] mem_cache: Count a running request's held window rows in its decode cap (#57686)

### [739cd53](https://github.com/sgl-project/sglang/commit/739cd531e47df42ca3dac8ab0c341dbe165f5e3e)

- **作者**: Cheng Wan
- **时间**: 2026-12-14T06:36:13Z
- **提交信息**: [Refactor] mem_cache: Lay out fused drafts from their declared parts (#57621)

### [2313152](https://github.com/sgl-project/sglang/commit/2313152b740f01d0d0bec51f80e34103130e12a9)

- **作者**: Cheng Wan
- **时间**: 2026-12-14T06:35:44Z
- **提交信息**: [Refactor] mem_cache: Size unified concurrency as for a plan without state (#57654)

### [b7d2241](https://github.com/sgl-project/sglang/commit/b7d2241eebdc4707eac3ffa518654ba63f82ec2d)

- **作者**: Cheng Wan
- **时间**: 2026-12-14T06:34:55Z
- **提交信息**: [Fix] attention: Launch linear-attention kernels with sequence-heads on grid axis 0 (#57653)

### [f5d107c](https://github.com/sgl-project/sglang/commit/f5d107c81df11a43517575dd5c1690508bbea7e1)

- **作者**: Ziyou Si
- **时间**: 2026-12-14T06:27:34Z
- **提交信息**: [Perf] vision: Prefer FA4 over the fused kernel on consumer Blackwell (SM120) (#53989)

### [366a593](https://github.com/sgl-project/sglang/commit/366a593e089431f6def282786a45ded313cdfcbd)

- **作者**: Shunkangz
- **时间**: 2026-12-14T06:19:26Z
- **提交信息**: [Feat] WeightCache: snapshot/loader interface (#51486)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: zanes <zanes@nsc-svg-slurm-1-login-01.nvidia.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Shunkang <182541032+Shunkangz@users.noreply.github.co>

### [dd2767d](https://github.com/sgl-project/sglang/commit/dd2767d939b72105c8966f465015c20a50ab1df7)

- **作者**: YAMY
- **时间**: 2026-12-14T06:07:34Z
- **提交信息**: [Feat] disagg: Free a failed or aborted prefill request's KV after its transfer drains (#56602)

Co-authored-by: Claude <noreply@anthropic.com>

### [a9ba3b3](https://github.com/sgl-project/sglang/commit/a9ba3b301421d5808ec7f3d4a66b56db5ff5e591)

- **作者**: YAMY
- **时间**: 2026-12-14T05:53:47Z
- **提交信息**: [Perf] disagg: Allow PP prefill early last-chunk send on MLA models (#53821)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [59fb092](https://github.com/sgl-project/sglang/commit/59fb092ce8801232c99e40ed08129bb0ad3fd421)

- **作者**: MingxuZh
- **时间**: 2026-12-14T05:52:19Z
- **提交信息**: [Fix] [Intel] xeon: Run PR CI containers with HF_HUB_OFFLINE=1 (#57925)

### [d5e3232](https://github.com/sgl-project/sglang/commit/d5e3232126eb741c1125121642ae4f87e08b21b2)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-14T05:43:30Z
- **提交信息**: [Fix] function_call: Keep whitespace in DeepSeek DSML string arguments (#53065)

### [fa236d1](https://github.com/sgl-project/sglang/commit/fa236d1292925b0a847bfd7599442ed393d2204e)

- **作者**: Mick
- **时间**: 2026-12-14T05:24:47Z
- **提交信息**: [Perf] VLM: Stage shared-memory features through pinned memory on their way to the GPU (#57375)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [b048bac](https://github.com/sgl-project/sglang/commit/b048bac1e118cf31a3bba41da520ae4cd99907f8)

- **作者**: Richard Wang
- **时间**: 2026-12-14T05:16:58Z
- **提交信息**: [Feat] model: Add Zaya1.5 AR support, zyphra_xml parser, and cookbook (#57496)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1bbbc0f](https://github.com/sgl-project/sglang/commit/1bbbc0f215a90eea26a6b3be968c0d20516f8457)

- **作者**: Tanish Malekar
- **时间**: 2026-12-14T04:35:54Z
- **提交信息**: [Feat] diffusion/pi05: Schedule segmented actions by deadline (#53459)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4b6833d](https://github.com/sgl-project/sglang/commit/4b6833dca6e56c5cdbe6a0daaf75674f4a70614b)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-14T04:30:45Z
- **提交信息**: [Feat] scheduler: Add a running-request cap adjustable at runtime (#57834)

### [1953fac](https://github.com/sgl-project/sglang/commit/1953facf84808c0da83b14f5d7a0294874d94c6f)

- **作者**: Jensen
- **时间**: 2026-12-14T04:03:08Z
- **提交信息**: [Fix] [NPU] moe: Avoid full-stack NZ allocations per MegaMoE expert (#57021)

### [802d54c](https://github.com/sgl-project/sglang/commit/802d54ca3cf48146039ea57330b734984d430115)

- **作者**: Haizhu Zhou
- **时间**: 2026-12-14T03:51:37Z
- **提交信息**: [Feat] simulator: Support BLOCKING prefill/decode serving with sgl-router (#57252)

Co-authored-by: Zhangheng <hzh0425@apache.org>

### [b3197c9](https://github.com/sgl-project/sglang/commit/b3197c99ef4707d0703e16f82ea2fa9cf3b8727d)

- **作者**: Chengzhang Ernest Wu
- **时间**: 2026-12-14T03:39:53Z
- **提交信息**: [Feat] zimage: Add opt-in joint sequence parallelism (#51222)

### [4e7e837](https://github.com/sgl-project/sglang/commit/4e7e83770612c3f595ad3a7da3aca26837c5a2c4)

- **作者**: wutao
- **时间**: 2026-12-14T02:53:19Z
- **提交信息**: [Test] [NPU] disaggregation: Cover configurable top-logprobs capacity (#52586)

### [fa915bb](https://github.com/sgl-project/sglang/commit/fa915bb12a5cf79524753dded4772796fe8b11f3)

- **作者**: wutao
- **时间**: 2026-12-14T02:53:05Z
- **提交信息**: [Test] [NPU] dsv4.1: Cover SWA prefix tails (#43794)

### [1699a93](https://github.com/sgl-project/sglang/commit/1699a939fa427f08918049880234d02b673264fc)

- **作者**: Lee Nau
- **时间**: 2026-12-14T02:27:32Z
- **提交信息**: [Chore] deps: Bump FlashInfer to 0.7.7 (#56906)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [09277da](https://github.com/sgl-project/sglang/commit/09277dadfbabbf5ff1a58c6ab7f8f4c76094c379)

- **作者**: Jingshan Shi
- **时间**: 2026-12-14T02:10:19Z
- **提交信息**: [Doc] [NPU] moe: document ascend_ops and moe-ascend-ops-config (#57259)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [f6828b4](https://github.com/sgl-project/sglang/commit/f6828b43ce48da73ede67729160b076183aaa088)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-14T02:08:29Z
- **提交信息**: [Feat] dflash: Support Bolt E4B NVFP4 DFlash checkpoints (#46906)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [cae31f1](https://github.com/sgl-project/sglang/commit/cae31f16a15f659ddd19a9795b7fe126725fd430)

- **作者**: amote-i
- **时间**: 2026-12-14T02:06:28Z
- **提交信息**: [Doc] [NPU] docs: torch.compile not supported on npu at all (#57837)

### [25753c4](https://github.com/sgl-project/sglang/commit/25753c48f45bfd74203298810548c068a5f255b5)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-14T02:05:58Z
- **提交信息**: [Feat] scheduler: Support priority scheduling with the shortest-prefill-first policy (#54313)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [901c9c6](https://github.com/sgl-project/sglang/commit/901c9c6bc26125af9316057c679d673fdf6804cb)

- **作者**: Dmitrii Sergeev
- **时间**: 2026-12-14T01:59:04Z
- **提交信息**: [Perf] multimodal: Vectorize the placeholder-token scan in pad_mm_token_pairs (#49933)

### [efdd36d](https://github.com/sgl-project/sglang/commit/efdd36da64e6f8e75e5d51b1dd73eb889a31b05f)

- **作者**: Cheng Wan
- **时间**: 2026-12-14T01:42:12Z
- **提交信息**: [Fix] mem_cache: Keep padded verify scratch off the other sub-pools' sink rows (#57830)

### [26628be](https://github.com/sgl-project/sglang/commit/26628be03e1063f6b8a39584144fb67c31e07522)

- **作者**: YAMY
- **时间**: 2026-12-14T01:33:45Z
- **提交信息**: [Refactor] dspark: Remove optimizations owned by the NVIDIA megakernel (#54381)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Oasis-Git <ayw.sirius19@gmail.com>

### [833eee7](https://github.com/sgl-project/sglang/commit/833eee79c3ae58b9b5e750ee172465e22e05445f)

- **作者**: Mick
- **时间**: 2026-12-14T00:53:42Z
- **提交信息**: [Fix] VLM: Decode on the serving GPU in legacy io threads (#55504)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-15
**监控日期**: 2026-12-14
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1317
- **最后更新**: 2026-12-13T08:13:05Z

## 提交统计

- **昨日提交总数**: 12
- **提交者数量**: 1
- **主要提交者**: DefTruth

## AI分析总结

## 1. 主要更新类型

- **功能新增**：新增基于评论触发的 PR 自动审查机器人（maintainer-triggered review bot），支持自定义发布身份、fork PR 管理等。
- **Bug 修复**：审查机器人在运行中修复了多项问题——`set -e` 导致脚本中止、workflow env 泄漏敏感路径、artifact 上传超时、head 移动导致误报失败等。
- **性能优化**：审查流程从全量克隆改为 blobless sparse checkout，利用本地 mirror 热启动，自动清理过期临时资源以回收数十 GB 磁盘。
- **安全性加固**：模型配置和本地路径从公开 workflow env 迁移到 runner `.env`，避免公开仓库中泄露信息。
- **功能增强（核心库）**：`AutoBlockAdapter` 新增 6 项安装时静态检查 + 1 项运行时守卫，防止 per-layer 状态被 wrapper 丢弃导致静默产生错误图像。
- **CI 覆盖**：将 auto denoiser 和 zero-cache 测试套件纳入 CPU CI 工作流。

## 2. 关键变更点与项目方向的关系

cache-dit 是 PyTorch 原生的 DiT 推理引擎，核心关注缓存、并行、量化和 CPU offload。本批次提交的主线是**建立自动化的 PR 代码审查基础设施**（约 10/12 条提交），这是项目从个人/小团队开发走向规范化协作的关键一步。另一条主线是 **`AutoBlockAdapter` 的安全性加固**——它负责推断并缓存 DiT block 的前向模式，一旦推断错误将静默产出错误结果，这直接关系到项目"缓存"这一核心功能的正确性。

## 3. 对项目的影响和潜在意义

- **审查机器人**使 PR 审查流程标准化、可复现，减少人工审查负担，但引入了自托管 runner 的安全边界和维护成本。
- **敏感信息从公开日志中移除**消除了安全隐患，符合开源项目的合规要求。
- **`AutoBlockAdapter` 的静态+运行时守卫**解决了"缓存错误结果"这一对推理引擎而言致命的问题，显著提升了缓存机制的可靠性。
- **资源回收和 mirror 热启动**大幅降低审查运行的时间和存储开销，使自动审查可持续运行。
- **CI 测试补全**为多去噪器探测和零命中缓存报告提供了回归保护。

## 4. 值得关注的技术点

- **审查机器人的安全设计**：以"触发者即信任锚"为基础，allowlist + repository admin 双重门禁；fork PR 仅对管理员开放；bot 永不发布 APPROVE，将合并决定留给人类。
- **`AutoBlockAdapter` 的六项检查（D1-D6）**：通过一次 probe forward 的参数/流指纹比对，静态拦截 per-index 张量、循环体状态累积、流断裂等危险模式，这是对"推断式缓存正确性"问题的系统性解决方案。
- **网络性能调优**：实测 ghfast git smart HTTP（80 KB/s）与 tarball（2.7 MB/s）的差异，据此选择 sparse checkout 策略——体现了对基础设施细节的深入把控。
- **`set -e` 的经典陷阱**：`[ cond ] && action` 模式在条件为假时返回 1 导致脚本中止，是 shell 脚本中常见的隐蔽 bug。

## 5. 对项目发展的影响

这些提交表明项目正在从"核心引擎开发"阶段扩展到"工程化协作"阶段。审查机器人的建立预示着未来将有更多外部贡献者参与，而 `AutoBlockAdapter` 的安全加固则直接守护了项目核心的缓存正确性——对一个以缓存为卖点的推理引擎来说，"宁可拒绝缓存也不能产出错误结果"是正确的工程取向。整体上，这批提交在保障质量的同时也提升了开发效率，为项目的可持续发展奠定了基础。

## 详细提交记录

### [232b772](https://github.com/vipshop/cache-dit/commit/232b772c12352a79135eb32f9d24871250feaeb7)

- **作者**: DefTruth
- **时间**: 2026-12-14T14:07:16Z
- **提交信息**: fix(review-bot): treat a moved PR head as a skipped run, not a failure (#1528)

When the PR head moves while a review is queued, the agent now returns a
structured no-op result instead of stopping without output. run-review.sh
maps that case to a warning plus a skipped status: the run stays green, no
incomplete notice is posted, and the reviewer re-triggers once the PR is
stable. The decision is made from the live PR head rather than from what the
agent claims, so a genuinely missing review still fails the job.

### [66c8c60](https://github.com/vipshop/cache-dit/commit/66c8c60ecd5a41fac31ee62e90abd95815ea039f)

- **作者**: DefTruth
- **时间**: 2026-12-14T14:01:29Z
- **提交信息**: docs(review-bot): fix the authorization hint and record the GPU CI plan (#1523)

- Troubleshooting said any actor with `write` can trigger; the gate now
  requires an allowlisted login that is also a repository admin, and
  documents the "env still printed" symptom.
- Add a GPU CI section to the automation template: label-gated triggers,
  a separate runner instance and label, per-PR concurrency, and cleanup,
  plus why CPU jobs should stay on hosted runners. Recorded as a plan,
  not implemented.

### [c99a632](https://github.com/vipshop/cache-dit/commit/c99a632d4ca0879b680fd3c555c987d1d6426cf0)

- **作者**: DefTruth
- **时间**: 2026-12-14T13:54:50Z
- **提交信息**: fix(review-bot): move the model out of workflow env and drop routine logs (#1527)

`MODEL` appeared in every step's env block, and the runner printed
messages such as "linked N skills into codebuddy home" that carry no
value in a public log. The model now comes from the runner `.env`, and
the routine messages are removed so the log keeps only setup facts, the
card set, and the published review.

### [2e6d297](https://github.com/vipshop/cache-dit/commit/2e6d2979d0c17e19d961214bbef7e5b38d11ad88)

- **作者**: DefTruth
- **时间**: 2026-12-14T13:48:14Z
- **提交信息**: fix(review-bot): keep runner-local paths out of the job log (#1526)

GitHub prints every workflow-defined env var at the start of a step, so
`HF_MODELS`, `SOURCE_ENV`, `MIRROR_REPO`, `CUDA_VISIBLE_DEVICES` and
`TRUSTED_ROOT` were published in a public repository.

Those values now come from the runner's `.env` file, `TRUSTED_ROOT`
falls back to `GITHUB_WORKSPACE`, and the scripts no longer echo
absolute paths in their own messages or in `job-status.md`.

### [6e25f1c](https://github.com/vipshop/cache-dit/commit/6e25f1c2af58a6c877335e8d0cc041b41cf6cd0a)

- **作者**: DefTruth
- **时间**: 2026-12-14T13:39:46Z
- **提交信息**: fix(review-bot): stop `set -e` from aborting the run step (#1525)

`[ "$dir" = ... ] && continue` and `[ -f ... ] && tail_text=...` return 1
when the condition is false, which aborts the whole script under
`set -e`. The run step therefore exited 1 right after preflight without
printing anything.

Rewrite both as `if` blocks, create `REVIEW_ROOT` before `df`, and
tolerate a failing `df`.

### [c92db05](https://github.com/vipshop/cache-dit/commit/c92db052c943d97076333769d6a18db4e7be94c5)

- **作者**: DefTruth
- **时间**: 2026-12-14T13:36:26Z
- **提交信息**: fix(review-bot): drop the artifact upload step (#1524)

The runner downloads `uses:` actions directly from `codeload.github.com`,
which measures about 34 KB/s here, so preparing
`actions/upload-artifact@v4` timed out after 100 s and kept retrying
before any review step could run.

Print the job status and the agent summary into the job log instead, and
keep only the already-cached checkout action.

### [759f7c5](https://github.com/vipshop/cache-dit/commit/759f7c5513ac1999ca7c22d6cdb8af98f0818eb6)

- **作者**: DefTruth
- **时间**: 2026-12-14T13:29:45Z
- **提交信息**: perf(review-bot): warm-start from a local mirror and reclaim temporary assets (#1522)

* perf(review-bot): warm-start from a local mirror and reclaim temporary assets

A blobless clone of the full history still pulled 236 MB before being
cancelled, so prefer an existing complete clone when the runner shares a
machine with a development checkout: `PR_REVIEW_MIRROR_REPO` is cloned
with `--shared` and only needs a small incremental fetch afterwards.

Reviews also leave tens of GB behind. Reap workspaces and
`cache-dit-pr-*` envs older than three days before a run, drop
everything below 40 GB free, and delete the head/base trees, outputs and
temporary env in finalize. Logs, review body and status files are kept.

* perf(review-bot): refresh the dedicated mirror and keep weights read-only

- Detect the mirror with `rev-parse --git-dir`, since a bare mirror has no
  `.git` directory, and refresh only `main`/`dev` before sharing objects.
- Document that `PR_REVIEW_MIRROR_REPO` is the dedicated bare mirror under
  `cdit-team/pr-review/cache-dit`, and that model weights are referenced by
  path only: never copied into the runner workspace or into an artifact.

### [ef3c0cb](https://github.com/vipshop/cache-dit/commit/ef3c0cbf7b38f6a321fa5959da11bf563d4f4ca3)

- **作者**: DefTruth
- **时间**: 2026-12-14T13:15:14Z
- **提交信息**: perf(review-bot): fetch only the trusted scripts instead of the full tree (#1521)

`ghfast` serves git smart HTTP at about 80 KB/s while its tarballs come
at 2.7 MB/s, so checking out the full 94 MB tree stalled for minutes.

Use `filter: blob:none` with a sparse checkout limited to
`.github/scripts` and `.agents/skills` (measured: 3 s, 480 KB) and add
`--filter=blob:none` to the runner-side base clone.

### [7cc1fcb](https://github.com/vipshop/cache-dit/commit/7cc1fcbedb67f80b6462f45173b567dd89ae645e)

- **作者**: DefTruth
- **时间**: 2026-12-14T12:59:45Z
- **提交信息**: docs(review): add automation bot template (#1520)

* docs(review): add automation bot template to the review skill

Document how to expose the review flow as a comment-triggered bot:
components, gate rules, workflow skeleton, runner setup, the headless
CLI contract, structured verdict publishing, security boundaries, and
the pitfalls hit while wiring it for cache-dit.

The template records two decisions made during implementation: the bot
never publishes an Approve event, and fork pull requests are rejected
before any code runs on the self-hosted runner.

* fix(review-bot): allow fork PRs for admins and raise the turn budget

Fork pull requests are now accepted when an allowlisted repository admin
starts the run. Rejecting every fork PR made the bot unusable for most
external contributions; the trust anchor is the admin who triggers it,
so the self-hosted runner must still be treated as an untrusted
environment.

Also raise `--max-turns` from 200 to 1000 so long reviews are not cut
off mid-investigation.

* docs(review): state that triggering the bot authorizes PR execution

The template still claimed that external PR execution must be blocked.
With fork PRs allowed for allowlisted admins, the trust anchor is the
trigger itself, so say that explicitly.

* feat(review-bot): allow a custom publishing identity

Read `secrets.PR_REVIEW_TOKEN` when present and fall back to
`GITHUB_TOKEN`. A GitHub App or dedicated account token gives the bot a
custom avatar, which `github-actions[bot]` can never have; the dedupe
login stays configurable through `PR_REVIEW_BOT_LOGIN`.

### [825a620](https://github.com/vipshop/cache-dit/commit/825a620d3e51838bb67d397240d677ca6930c851)

- **作者**: DefTruth
- **时间**: 2026-12-14T12:45:24Z
- **提交信息**: ci: add maintainer-triggered PR review bot (#1519)

Allow a repository admin to start a full review of a pull request by
commenting `/cache-dit-review`, `/cache-dit-bot` or
`/cache-dit-code-review`.

- The gate runs on GitHub-hosted runners and only parses, authorizes,
  deduplicates by head SHA and acknowledges the comment.
- The review job runs on the self-hosted `cache-dit-review` runner and
  drives the review skill through a headless CodeBuddy session.
- Only allowlisted logins that are also repository admins can trigger a
  review, and fork pull requests are rejected before any code runs.
- The bot never publishes an APPROVE event: a mergeable conclusion is
  posted as COMMENT with an explicit verdict line, leaving the approval
  decision to a maintainer.

### [5430a7d](https://github.com/vipshop/cache-dit/commit/5430a7d3549e5a3944f76c8e467c5d56d5d6cb26)

- **作者**: DefTruth
- **时间**: 2026-12-14T07:05:02Z
- **提交信息**: fix(auto): reject block loops whose per-layer state the wrapper would drop (#1517)

Closes #1516

## Problem

`AutoBlockAdapter` infers a stack's `ForwardPattern` from one probe forward, but the cached-blocks wrapper replaces the block list with a single element. The upstream `for block in blocks:` therefore runs **once**, and every per-layer effect in its body -- per-layer arguments, state accumulated between blocks, a layer skipped by index -- happens once instead of once per block. Such a stack does not fail loudly: every block receives the first layer's value and the image is silently wrong.

## What this PR adds

Six install-time checks plus one runtime guard, so a stack like that is rejected instead of cached into a wrong result.

| ID | Check | Catches |
|---|---|---|
| D1 | non-stream tensor arguments keep the same id across block calls | per-index tensors (`kv_cache.get_layer(i)`) |
| D2 | scalar arguments (positional included) keep the same value | per-index flags, `None` / tensor alternation |
| D3 | any other argument keeps the same structure-plus-leaf-id fingerprint | per-layer KV cache objects, a dict rewritten inside the loop |
| D4 | every stream flows straight from one block to the next | a stream rebuilt between two blocks, including a single-output stack's hidden states |
| D5 | the loop body does not accumulate state, skip a layer or call a second module unconditionally | `skips.append(...)`, a per-index write, a top-level `continue` |
| D6 | an evolving stream lands on a slot the wrapper actually threads | a second evolving stream outside the wrapper's two slots |

A single-output stack whose encoder slot would land on another parameter is now inferred as `Pattern_3` rather than rejected, which is what `StableAudioDiTBlock` needs.

The probe runs once, so a per-layer switch the probe never took would still freeze silently. A runtime guard refuses a forward that turns such an argument on (SD3's `skip_layers`, FLUX.2's KV cache, Qwen-Image-2.1's `layer_cache`), naming the argument instead of producing a wrong image. Its watch list is settled while `forward` is still the model's own, so releasing and re-wiring the cache replays the same names; a `PatchFunctor`-patched transformer gets no guard, since the functor already moved the per-layer work into the block.

## Verification

- `tests/api/test_auto_block_adapter.py` grows by 37 cases covering each check's positive and negative shape; the file is not part of any workflow, so run it by hand:
  `conda run -n cdit python -m pytest tests/api/test_auto_block_adapter.py -q`
- `conda run -n cdit python -m pytest tests/api -q` -> `2035 passed, 8 skipped`
- `pre-commit` clean on every touched file

## Known gaps

- A loop inside a closure or a `@staticmethod`-wrapped method is not read by D5.
- A loop iterating a local alias (`blocks = self.transformer_blocks`) is not recognised.
- In-place mutation (`hidden_states *= s`, `x.add_()`) keeps the object id, so D3/D4 cannot see it.
- The fingerprint compares container structure and leaf identity, not leaf contents.

The cache v2 design notes are added to the caching skill under `references/cache_design_v2.md`.

### [6cda58d](https://github.com/vipshop/cache-dit/commit/6cda58d1d55cfd9b9ccd47485b30a35d83136544)

- **作者**: DefTruth
- **时间**: 2026-12-14T01:45:06Z
- **提交信息**: ci: run the auto denoiser and zero-cache suites on CPU (#1514)

The two suites added with #1510 ran in no workflow, so the multi-denoiser
probing and the zero-hit cache reporting had no regression protection. Both
are CPU-only and finish in seconds, and the header of
cache-stability-tests.yml asks for further caching stability files to be
listed there, so they are added as steps and the header is kept in sync.

The probe's RNG fork no longer pins the device type to "cuda" when no
accelerator is present: fork_rng infers the type itself, which is what a
CPU-only install needs and what the other three call sites already do.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-15
**监控日期**: 2026-12-14
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98835
- **最后更新**: 2026-12-15T03:40:28Z

## 提交统计

- **昨日提交总数**: 86
- **提交者数量**: 65
- **主要提交者**: Darsh Patel, BBAAAWWWEEK, llying-001

## AI分析总结

# vLLM 昨日 86 条提交综合分析

## 一、主要更新类型

昨日共 86 条提交，以 **Bug 修复为主（约 41 条）**，其次是性能优化（约 17 条）、功能新增（约 16 条），其余为 CI/测试加固、构建配置、文档与小规模重构。提交集中在 ROCm 适配、KV Offload、Rust 前端、MoE 与量化、多硬件生态五个活跃方向。

## 二、关键变更点及与项目方向的关系

- **ROCm/AMD 平台持续深化（8 条）**：替换废弃的 `__hip_atomic_load`、适配 Triton 3.9 与 ROCm 10.2 下的 LDS 布局、修复 RDNA gfx115x 上的 W4A16 混合 MoE 后端、为 RoPE 输出加旋转边界以稳定 CI、补全 kernel map 溯源信息，并修复 DP+EP 共享专家问题。这直接服务于 README 所强调的"低成本、人人可用"，通过扩大硬件覆盖面降低部署门槛。
- **KV Offload 与分布式传输走向成熟**：将 CPU offload worker 拆分为独立 endpoint、把 promotion 逻辑移入 `commit_hits` 并使 lookup 仅做发现、新增抢占触发的存储 opt-in、收紧配置项校验；同时新增 MooncakePullConnector（解码侧读取）、PP 流水线跨 stage 统一规划 KV 配置、块校验文档澄清。该子系统正从功能堆叠转向架构清晰化与可观测性。
- **Rust 前端推进**：新增多模态 SHM 缓存基准测试、支持禁用处理器缓存、修正模型自动识别（不再因 ID 含 "nano" 误选 nemotron_v3）、在引擎死亡前回应 in-flight `/health_generate`、支持 `/v1/responses` 的客户端工具搜索与 `tool_reference` schema 写出，并修复 SHM 句柄泄漏、工具名流式 JSON 等问题，正走向生产可用。
- **数值正确性与批次不变性**：在所有路径上以 FP32 logits 求和 logprobs、修正 proportional RoPE 的缩放因子、按 M 尺寸而非 `M % 4` 选择 SM90 block-FP8 CUTLASS kernel、P/D prefill 下对齐 bitmask stride。
- **多硬件生态扩展**：XPU CI 加固、Hygon BW1100 SlimQuant 支持、NCCL 升至 2.32.3 以解决多段 VMM IPC。
- **模型与配方扩展**：新增 RedHat NVFP4 Qwen4 配方、SigLIP2 NaFlex 嵌入模型、Molmo3 多模态、Amazon-FMR Ergo、Mamba2 分片 in_proj 量化，以及 Kimi-K3.1-Pro、DeepSeek-V4.1-Flash 的部署配方更新。

## 三、对项目的影响和潜在意义

这批提交表明 vLLM 在保持高速迭代的同时，正把重心从"能跑"转向"跑得稳、跑得准"：KV Offload 的接口重构降低了后续扩展成本，批次不变性修复提升了生产环境结果的可复现性，ROCm 的持续打磨则削弱了对单一 NVIDIA 生态的依赖，符合其普惠定位。多模态可靠性（视频解码设置入哈希、2-D 音频波形解析、embedding 直连 CPU offload）与一批小而精准的修复共同降低生产事故率。

## 四、值得关注的技术点

- **量化精度链路**：ModelOpt FP8_PB_WO 块尺度在 `DequantLinearMethod` 中的正确反量化、Muse Spark 单内核中 FP8 权重与 e4m3 KV cache 的组合，体现低比特推理已进入细节调优阶段。
- **并行与通信**：scale-down 后释放陈旧 NCCL communicator、PCP 下保持 DSpark 草稿 logits 复制、replicated-PCP 生产者排名不再清空 `finished_sending`，均针对大规模并行下的边界竞态。
- **内核级性能优化**：MoE-LoRA 按桶配置、SM103 skinny FP8 GEMM、CuTe DSL FP8 GEMM 与 Ergo TEP 融合，直接扩展小 batch/低延迟场景吞吐。
- **架构演进方向**：engine-to-engine 模型共享（"Fast Start" 系列首篇）预示未来免重启与热迁移能力，是值得跟踪的长期方向。
- **工程实践观察**：超过半数提交带有 Claude、Codex、vllm-agent 等 AI 协作者署名，说明该项目已将 AI 辅助开发深度嵌入贡献流程。

## 五、对项目发展方向的影响

结合 README"简单、快速、低成本的 LLM 服务"这一目标，Bug 修复支撑 **Easy**（可靠易用），CuTe/融合/LoRA 优化支撑 **Fast**，NCCL 与 CI 加固支撑规模化下的 **Cheap**（降低运维成本）。硬件生态扩张、内存卸载架构化、数值一致性加固和多模态/新模型快速接入，共同强化了 vLLM 作为通用推理引擎的稳定性与覆盖面，整体呈"横向铺生态、纵向挖性能"的健康节奏，为后续更大规模的并行与量化特性奠定了基础。

## 详细提交记录

### [5770143](https://github.com/vllm-project/vllm/commit/57701430bf09068fec8bba117adce20082d024b3)

- **作者**: Robert Esclapez
- **时间**: 2026-12-14T23:51:17Z
- **提交信息**: [ROCm] Replace deprecated __hip_atomic_load with __scoped_atomic_load_n (#69919)

Signed-off-by: Robert Esclapez Garcia <robert.garcia@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>

### [0a3d6f7](https://github.com/vllm-project/vllm/commit/0a3d6f7038a75956a3feb00bade14a1ad862dfc3)

- **作者**: rasmith
- **时间**: 2026-12-14T23:45:11Z
- **提交信息**: [ROCm] Fit the Muse Spark router's 257-1024 token tile in LDS on Triton 3.9 for ROCm 10.2 (#71458)

Signed-off-by: Randall Smith <Randall.Smith@amd.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [bac5848](https://github.com/vllm-project/vllm/commit/bac5848f5a1d5b275b1477363d2ed4a6db17df53)

- **作者**: Aaron Hao
- **时间**: 2026-12-14T23:32:46Z
- **提交信息**: [Spec Decode] Reload in-checkpoint draft weights on reload_weights (#69111)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [082951b](https://github.com/vllm-project/vllm/commit/082951b789551a85f4469b2785137b9daea7c6a8)

- **作者**: HDCharles
- **时间**: 2026-12-14T21:22:24Z
- **提交信息**: [Model] Add RedHat NVFP4 Qwen4 recipe (#74366)

Signed-off-by: HDCharles <charlesdavidhernandez@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [7a2304d](https://github.com/vllm-project/vllm/commit/7a2304db7dc751449684034cb4cf943aafeead9b)

- **作者**: rasmith
- **时间**: 2026-12-14T20:47:57Z
- **提交信息**: [ROCm][CI] Fix test_rotary_embedding and test_fused_indexer_q_rope_quant on ROCm 10.2 by bounding RoPE outputs by the exact rotation (#72103)

Signed-off-by: Randall Smith <Randall.Smith@amd.com>
Co-authored-by: Matt <156021403+mawong-amd@users.noreply.github.com>

### [ccb6264](https://github.com/vllm-project/vllm/commit/ccb6264321ee6f0d40dc0b4d8f3e648c26fc2369)

- **作者**: Stan
- **时间**: 2026-12-14T20:46:21Z
- **提交信息**: [Frontend] Serve PelaAI/KnowLine-35B-A3B-Gen1.5 on /v1/systemone (#66157)

Signed-off-by: Stan <github@rooty.name>
Signed-off-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: Simon Veitner <sveitner@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Lucas Wilkinson <LucasWilkinson@users.noreply.github.com>

### [ea9301b](https://github.com/vllm-project/vllm/commit/ea9301bd52672495520b98737221372a7764cc4f)

- **作者**: Devanshi Jain
- **时间**: 2026-12-14T20:44:38Z
- **提交信息**: [Bugfix][Batch Invariance] Sum logprobs over FP32 logits on every path (#70920)

Signed-off-by: Devanshi Jain <devanshijain@meta.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [2415be7](https://github.com/vllm-project/vllm/commit/2415be71ad345f72589e3ba2ae60e6462274175b)

- **作者**: Stephan Toivonen
- **时间**: 2026-12-14T20:27:44Z
- **提交信息**: [ROCm][RDNA][MoE] Add hybrid W4A16 MoE backend for gfx115x (HIP decode + Triton prefill) (#65754)

Signed-off-by: Stephan Toivonen <Stephan.Toivonen@amd.com>
Co-authored-by: Matthias Gehre <matthias.gehre@amd.com>
Co-authored-by: Robert Esclapez Garcia <robert.garcia@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [98589eb](https://github.com/vllm-project/vllm/commit/98589ebf58be6ab9d39e620cffeb2cce00ee307a)

- **作者**: Bo Xu
- **时间**: 2026-12-14T19:57:02Z
- **提交信息**: [KV Offload] Add an opt-in store trigger for preemption (#74021)

Signed-off-by: baichui2 <2276967920@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4579663](https://github.com/vllm-project/vllm/commit/4579663d4f86be10613af4375f07e3c04f57d8f0)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-14T19:50:14Z
- **提交信息**: [CI][ROCm] Give the generated RDNA attention units provenance in the kernel map (#72915)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6047817](https://github.com/vllm-project/vllm/commit/60478174fa419eb8868d6380a09fcc7301f131ee)

- **作者**: Or Ozeri
- **时间**: 2026-12-14T19:33:20Z
- **提交信息**: [KV Offload] Split the CPU offload worker's CPU side into an endpoint (#72818)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6b299dc](https://github.com/vllm-project/vllm/commit/6b299dc001099ba13d3fb82d71cd2a4fa9a4c412)

- **作者**: Serge Panev
- **时间**: 2026-12-14T19:27:39Z
- **提交信息**: [Bugfix][Quantization] Dequantize ModelOpt FP8_PB_WO block scales in DequantLinearMethod (#68299)

Signed-off-by: Serge Panev <spanev@nvidia.com>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>

### [dd91c4b](https://github.com/vllm-project/vllm/commit/dd91c4bab7ac2b8fe1902c37e73d5df3432a64ed)

- **作者**: Ilyas Mallah
- **时间**: 2026-12-14T19:20:20Z
- **提交信息**: [Perf] Pick the SM90 block-FP8 CUTLASS kernel by M size, not M % 4 (#60464)

Signed-off-by: Ilyas Mallah <github@ilyasm.dev>

### [5ebc203](https://github.com/vllm-project/vllm/commit/5ebc2038b252942fcd2a7c50f688deedf48dea31)

- **作者**: TomerBN-Nvidia
- **时间**: 2026-12-14T18:32:37Z
- **提交信息**: [Feature][AuxOutput] Return routed experts of MoE layers only with compact_layers (#74255)

Signed-off-by: tbarnatan <tbarnatan@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1dc003e](https://github.com/vllm-project/vllm/commit/1dc003ebdd3ee1451385d95d86aef6a7dafbe3b4)

- **作者**: mispa-ms
- **时间**: 2026-12-14T18:23:46Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: correct the vLLM version in the GB300 c46 preset note (#74349)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [39bd8d5](https://github.com/vllm-project/vllm/commit/39bd8d5612c40aa3fdee8ce854aa563893b4cc3a)

- **作者**: haic0
- **时间**: 2026-12-14T17:55:21Z
- **提交信息**: [ROCm][Model] Add Amazon-FMR Ergo (#71245)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>
Signed-off-by: simondanielsson <simon.danielsson99@hotmail.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: simondanielsson <simon.danielsson99@hotmail.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d7725f2](https://github.com/vllm-project/vllm/commit/d7725f2bfc35ef8f1eecd985dcfbe82d2f68735c)

- **作者**: Yossi Eliaz
- **时间**: 2026-12-14T17:33:35Z
- **提交信息**: [Bugfix][Structured Output] Match bitmask stride to worker on P/D prefill (#73889)

Signed-off-by: Yossi Eliaz <553010+zozo123@users.noreply.github.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Yossi Eliaz <553010+zozo123@users.noreply.github.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [98a38a3](https://github.com/vllm-project/vllm/commit/98a38a32ae3c89c8720eb1b8a551efade5a7cc05)

- **作者**: Misha Goin
- **时间**: 2026-12-14T17:23:18Z
- **提交信息**: [MoE] Make expert-bias support an opt-in kernel capability (#73188)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Pranav Kumar <61365721+PRANAV16181@users.noreply.github.com>

### [1276872](https://github.com/vllm-project/vllm/commit/1276872d861e438512a8f5395d6bdfee1d0fb29a)

- **作者**: mispa-ms
- **时间**: 2026-12-14T17:17:58Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: move the GB300 AgentX presets to kimi-k31-mc-cu132-d72a8848 (#74330)

Signed-off-by: Mi Sun Park <misunp@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [4a9da59](https://github.com/vllm-project/vllm/commit/4a9da59fc7ab241db6ceb3ad4b447e507c1cc102)

- **作者**: Seokmo Yoo
- **时间**: 2026-12-14T16:54:13Z
- **提交信息**: [Model] Support SigLIP2 NaFlex embedding models (#72034)

Signed-off-by: Seokmo Yoo <seokmo.yoo@navercorp.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d07cc57](https://github.com/vllm-project/vllm/commit/d07cc57c9fe490a79bf9814273184088529e55f7)

- **作者**: sssqqeer
- **时间**: 2026-12-14T16:30:07Z
- **提交信息**: [CI][KV Offload] Fix the FS/obj eviction and restart promotion tests after #73187 (#74295)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [437f8a3](https://github.com/vllm-project/vllm/commit/437f8a35215ef433e9faf8ddca951da3dfb97f78)

- **作者**: Matt
- **时间**: 2026-12-14T16:22:38Z
- **提交信息**: [ROCm][Muse Spark] Monokernel: FP8 dense weights and FP8 (e4m3) KV cache for the decoder and the DSpark drafter (#71788)

### [d047f0b](https://github.com/vllm-project/vllm/commit/d047f0bda177e384a74aed41c9b4bf4091ff49bc)

- **作者**: Isotr0py
- **时间**: 2026-12-14T16:20:27Z
- **提交信息**: [4/4][Rust Frontend] Add multimodal SHM cache hit benchmark to vllm-bench (#73144)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>

### [d454273](https://github.com/vllm-project/vllm/commit/d45427311f4621719f122e6bb68c932301383c16)

- **作者**: nien hui
- **时间**: 2026-12-14T16:06:37Z
- **提交信息**: [Bugfix][Core] Clip computed block ids by the DCP-scaled block size (#73972)

Signed-off-by: paul <paulqwer.cs13@nycu.edu.tw>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [459c48f](https://github.com/vllm-project/vllm/commit/459c48f01b5a303b9d90ca1cb49a3bdaa9665b3b)

- **作者**: fangyuchu
- **时间**: 2026-12-14T16:01:10Z
- **提交信息**: [Bugfix][FT] Release stale NCCL communicators after scale-down (#68132)

Signed-off-by: lqh-hh <liuqihang6@huawei.com>
Signed-off-by: fangyuchu <fangyuchu@qq.com>
Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: lqh-hh <liuqihang6@huawei.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [2a67510](https://github.com/vllm-project/vllm/commit/2a675107f64e47bc8e95c0f6e6040da0e7166747)

- **作者**: milesial
- **时间**: 2026-12-14T14:11:08Z
- **提交信息**: [Perf][MoE] Skip nonlocal Nemotron Shortcut expert projections (#73933)

Signed-off-by: Alexandre Milesi <milesial@users.noreply.github.com>
Signed-off-by: milesial <milesial@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ef810e5](https://github.com/vllm-project/vllm/commit/ef810e574bc02a7f05e7f6244548903cd9aa0f20)

- **作者**: 王金旭
- **时间**: 2026-12-14T13:46:16Z
- **提交信息**: [Bugfix][PCP][Spec Decode] Keep DSpark draft logits replicated and reset dummy block tables under PCP (#72644)

Signed-off-by: wjinxu <105263726+wjinxu@users.noreply.github.com>
Co-authored-by: Jungjun Hur <44944445+shangrilar@users.noreply.github.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [71116a2](https://github.com/vllm-project/vllm/commit/71116a26288abbe1dcc2dd46535d8c144b7f7b97)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-14T13:45:24Z
- **提交信息**: [Bugfix][NIXL] Stop clearing finished_sending for replicated-PCP producer ranks (#59325)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [d95f493](https://github.com/vllm-project/vllm/commit/d95f493fb7e5234bd6c30db11b58e4946055fe71)

- **作者**: TomerBN-Nvidia
- **时间**: 2026-12-14T13:19:56Z
- **提交信息**: [Bugfix][AuxOutput][R3] Size the default routed-experts store for local CPU offload tiers (#71296)

Signed-off-by: tbarnatan <tbarnatan@nvidia.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e9afc4c](https://github.com/vllm-project/vllm/commit/e9afc4c5d506eab02f05e5e25c1188f1d3ceede6)

- **作者**: TomerBN-Nvidia
- **时间**: 2026-12-14T13:19:19Z
- **提交信息**: [Build] Override nvidia-cublas to 13.8.2.12 in CUDA 13 Docker images (#73986)

Signed-off-by: Tomer Barnatan <tbarnatan@nvidia.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3c1f1a8](https://github.com/vllm-project/vllm/commit/3c1f1a8afc11d9c6029734740b7a623ad78208dd)

- **作者**: Roy Wang
- **时间**: 2026-12-14T12:55:32Z
- **提交信息**: [Recipe] DeepSeek-V4.1-Flash: add the 1214 checkpoint as an opt-in variant (#74276)

Signed-off-by: esmeetu <jasonailu87@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [253ff04](https://github.com/vllm-project/vllm/commit/253ff04922b95c88e208c124dd1527ca0af1e8f8)

- **作者**: Darsh Patel
- **时间**: 2026-12-14T12:47:53Z
- **提交信息**: [Rust Frontend] Allow disabling the multimodal processor cache without SHM (#73885)

Signed-off-by: darshpatel1052 <b23ee1052@iitj.ac.in>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a0a8dcc](https://github.com/vllm-project/vllm/commit/a0a8dcc733c644adb1130c5469e03bace2a7ed48)

- **作者**: Tristan Timblin
- **时间**: 2026-12-14T12:47:14Z
- **提交信息**: [Bugfix][Rust Frontend] Stop auto-selecting nemotron_v3 for any model ID containing "nano" (#73696)

Signed-off-by: Tristan Timblin <tatimblin@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ea0952a](https://github.com/vllm-project/vllm/commit/ea0952ab12fb3aa65109304f437c51e6bfe8eb36)

- **作者**: Dan Saunders
- **时间**: 2026-12-14T12:45:53Z
- **提交信息**: [Perf][Kernel] Vectorize BF16/FP16 load_state4/store_state4 to 64-bit uint2 in GDN decode (#72290)

Signed-off-by: Dan Saunders <danjsaund@gmail.com>

### [b57554f](https://github.com/vllm-project/vllm/commit/b57554f3f2200b09ac5a00859cbe6499ae58d7bf)

- **作者**: Ge Zhang
- **时间**: 2026-12-14T12:19:29Z
- **提交信息**: [Tests][KV Offload] Add cross-TP isolation and eviction/restart promotion tests for FS and obj tiers (#74190)

Signed-off-by: Ge Zhang <65587120+Gwatermelon@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [433cf31](https://github.com/vllm-project/vllm/commit/433cf319179f3d2303ed5d17391d3059d092b943)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-14T12:16:11Z
- **提交信息**: [Security] Validate decoded scale-out multimodal features (#66237)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [1a0bdf9](https://github.com/vllm-project/vllm/commit/1a0bdf95aff34ed500ffa13b714f09c967aee664)

- **作者**: Andrii Skliar
- **时间**: 2026-12-14T12:05:43Z
- **提交信息**: [Model] Mamba2: per-slice in_proj quantization, one fused linear per format (#68464)

Signed-off-by: Andrii Skliar <askliar@nvidia.com>
Signed-off-by: Rishi Puri <riship@nvidia.com>
Co-authored-by: Andrii Skliar <askliar@nvidia.com>
Co-authored-by: Rishi Puri <riship@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [59f5c16](https://github.com/vllm-project/vllm/commit/59f5c165c97f7e18ebae3ae011d60f5d81e0633a)

- **作者**: Xin Xu
- **时间**: 2026-12-14T11:54:38Z
- **提交信息**: [Bugfix][Frontend] Hold back one output token when offline generation truncates prompts (#72320)

Signed-off-by: Xin Xu <127476761+xinxuxin@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2ad1e95](https://github.com/vllm-project/vllm/commit/2ad1e9531b9111cd80851aef39a1e47a6092e4b5)

- **作者**: Or Ozeri
- **时间**: 2026-12-14T11:40:08Z
- **提交信息**: [KV Offload] Move promotion into commit_hits and make lookup discovery-only (#73187)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>

### [e70e2c1](https://github.com/vllm-project/vllm/commit/e70e2c1516f115f1b44549fdafa560e92dafdeaa)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-14T11:34:11Z
- **提交信息**: [Bugfix][Multimodal] Size multimodal profiling from the processor's effective kwargs (#67111)

Signed-off-by: subhash polisetti <subhashr161347@gmail.com>
Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>

### [8e42421](https://github.com/vllm-project/vllm/commit/8e424216892a7e441d47a0b2e524aa2481f55cf0)

- **作者**: Mason
- **时间**: 2026-12-14T11:20:15Z
- **提交信息**: [Bugfix][Benchmark] Pace bench serve probes from each probe's start (#74170)

Signed-off-by: Mason <105682693+xe69iqjU5D@users.noreply.github.com>

### [281ab61](https://github.com/vllm-project/vllm/commit/281ab61ab724e3f592289da34942517306bfdf53)

- **作者**: Bugen Zhao
- **时间**: 2026-12-14T11:12:30Z
- **提交信息**: [Bugfix][Rust Frontend] Answer in-flight `/health_generate` requests before exiting on engine death (#73778)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [888a1e1](https://github.com/vllm-project/vllm/commit/888a1e1ea84a712458257b6b0030c8da2655f563)

- **作者**: Ronald
- **时间**: 2026-12-14T11:07:13Z
- **提交信息**: [Refactor][Weight Transfer] Use torch.accelerator.current_stream directly (#73834)

Signed-off-by: Ronald1995 <ronaldautomobile@163.com>
Co-authored-by: Antigravity <noreply@google.com>

### [fdba215](https://github.com/vllm-project/vllm/commit/fdba215d14b9292130a2b6f9639d0e37febea6cd)

- **作者**: Juyoung Lee
- **时间**: 2026-12-14T11:02:28Z
- **提交信息**: [Doc] Describe Kanana-2-v-decide as its model card does (#74141)

Signed-off-by: Juyoung Lee <zealota11@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [6d9e828](https://github.com/vllm-project/vllm/commit/6d9e82864bad645876a8382de16f66cd5f5927d3)

- **作者**: Bugen Zhao
- **时间**: 2026-12-14T10:51:35Z
- **提交信息**: [Bugfix][Rust Frontend] Read `process_resident_memory_bytes` from `/proc/self/statm` (#73847)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [68345b4](https://github.com/vllm-project/vllm/commit/68345b4bbfebef55f22c795d2e8798b863a634ce)

- **作者**: Wang Kunpeng
- **时间**: 2026-12-14T10:31:47Z
- **提交信息**: [Test] Make LLM repr contract test tolerate HF_HUB_OFFLINE=1 (#72632)

Signed-off-by: Wang Kunpeng <196032337+kunpengW-code@users.noreply.github.com>
Co-authored-by: Wang Kunpeng <196032337+kunpengW-code@users.noreply.github.com>

### [366f7b8](https://github.com/vllm-project/vllm/commit/366f7b8a39e0e0dd2d555457f73afd641cabc2ee)

- **作者**: Bugen Zhao
- **时间**: 2026-12-14T10:31:09Z
- **提交信息**: [Rust Frontend] Support client-executed tool search on `/v1/responses` (#73782)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [964bec1](https://github.com/vllm-project/vllm/commit/964bec16b1914a278e1ee05b51dfe9b6a72e6e9a)

- **作者**: Bugen Zhao
- **时间**: 2026-12-14T10:31:09Z
- **提交信息**: [Rust Frontend] Write `tool_reference` as schema lines where the model has no native form (#73781)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9dc7277](https://github.com/vllm-project/vllm/commit/9dc72775a5a7e07460d930daf474799d96d07d19)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-14T09:54:18Z
- **提交信息**: [Security] Bound nested checkpoint name matching (#72188)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: Codex <codex@openai.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7917ef8](https://github.com/vllm-project/vllm/commit/7917ef88ad987bf07bf5630bf7502a5463d6c6f8)

- **作者**: milesial
- **时间**: 2026-12-14T09:35:19Z
- **提交信息**: [Perf][Model] Nemotron Shortcut: build image prompt token IDs from the patch grid (#71738)

Signed-off-by: milesial <milesial@users.noreply.github.com>

### [eb8aff0](https://github.com/vllm-project/vllm/commit/eb8aff0a4b31940066b8fab26c8a489dcdd1a571)

- **作者**: Or Ozeri
- **时间**: 2026-12-14T09:18:49Z
- **提交信息**: [KV Offload] Contain fatal copy-engine errors in the worker (#73139)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>

### [d0f3b60](https://github.com/vllm-project/vllm/commit/d0f3b60b922e3dc54bdc4c532481159716e9b63b)

- **作者**: CharlesWu
- **时间**: 2026-12-14T09:18:32Z
- **提交信息**: [Perf][UMBP] Avoid quadratic request ID lookups in build_connector_meta (#74171)

Signed-off-by: CharlesWu <Charles.Wu@amd.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [28a900f](https://github.com/vllm-project/vllm/commit/28a900f3f5c31a887c317ea23b7f65299fca891c)

- **作者**: Runguo Li
- **时间**: 2026-12-14T09:18:21Z
- **提交信息**: [ROCm][Perf] Handle missing memory-side cache in skinny GEMM guard (#73256)

Signed-off-by: LiRunGuo <LiRunGuo@users.noreply.github.com>
Signed-off-by: LiRunGuo <li19107254665@gmail.com>
Co-authored-by: LiRunGuo <LiRunGuo@users.noreply.github.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [4e2e45f](https://github.com/vllm-project/vllm/commit/4e2e45ff4fb6e99394d2206c4c4a41995263830a)

- **作者**: danielafrimi
- **时间**: 2026-12-14T09:08:20Z
- **提交信息**: [Perf][Nemotron Shortcut] Speed up NVFP4 serving (#72056)

Signed-off-by: Daniel Afrimi <dafrimi@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [23e48cf](https://github.com/vllm-project/vllm/commit/23e48cfeca394e063688a093053e6e2d0dfb8f6c)

- **作者**: Isotr0py
- **时间**: 2026-12-14T08:39:19Z
- **提交信息**: [Model] Add Molmo3 multimodal model support (#73788)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7ca9ce3](https://github.com/vllm-project/vllm/commit/7ca9ce39b1e93e2072ccf026b0e592078a369e49)

- **作者**: Ondre
- **时间**: 2026-12-14T08:26:29Z
- **提交信息**: [Bugfix][KV Offload] Reject unknown config keys in OffloadingConnector (#63747)

Signed-off-by: huangwanjun <huangwanjun@shizhuang-inc.com>
Co-authored-by: huangwanjun <huangwanjun@shizhuang-inc.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [cf0b43a](https://github.com/vllm-project/vllm/commit/cf0b43a3c2d5a4602d8c89bc8e4fd12e21526a1c)

- **作者**: BBAAAWWWEEK
- **时间**: 2026-12-14T08:00:31Z
- **提交信息**: [Bugfix][EC] Prevent stale filesystem encoder cache hits after reset (#74150)

Signed-off-by: BBAAAWWWEEK <247950653+BBAAAWWWEEK@users.noreply.github.com>
Co-authored-by: BBAAAWWWEEK <247950653+BBAAAWWWEEK@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b8bba18](https://github.com/vllm-project/vllm/commit/b8bba18ce28201c1c9fdeeb9f04b29512e58f698)

- **作者**: Bojiang Li
- **时间**: 2026-12-14T07:59:01Z
- **提交信息**: [Bugfix][DSv4] Size the SM120 FlashInfer workspace for split-K decode (#72901)

Signed-off-by: bojiang-li <327132355+bojiang-li@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c18472f](https://github.com/vllm-project/vllm/commit/c18472ff5ad9c00958cb12bca913243269266fe7)

- **作者**: Bojiang Li
- **时间**: 2026-12-14T07:55:56Z
- **提交信息**: [Bugfix][KV Offload] Assert on wrong async lookup result counts (#72682)

Signed-off-by: bojiang-li <327132355+bojiang-li@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c4c965a](https://github.com/vllm-project/vllm/commit/c4c965a46504f71201084c4001657582f43a0e6c)

- **作者**: Luca Motz
- **时间**: 2026-12-14T07:51:03Z
- **提交信息**: [Bugfix] Apply the RoPE scaling factor in proportional RoPE (#73930)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a3bcabe](https://github.com/vllm-project/vllm/commit/a3bcabec712c1d59a32553ccc94ceceab432105e)

- **作者**: Luca Motz
- **时间**: 2026-12-14T07:47:40Z
- **提交信息**: [Bugfix] Don't scale max_model_len by the factor of proportional RoPE (#73977)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8d44186](https://github.com/vllm-project/vllm/commit/8d441869e8f948d3c72c9d12890a3471944e73fe)

- **作者**: Thien Tran
- **时间**: 2026-12-14T07:23:59Z
- **提交信息**: [Docker][Bugfix] Bump NCCL_VERSION to 2.32.3 for multi-segment VMM IPC fix (NCCL #2362) (#73672)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6a7917e](https://github.com/vllm-project/vllm/commit/6a7917ef076c0f766c9db9963a120fb7bc1f82c6)

- **作者**: Tiến Dương
- **时间**: 2026-12-14T07:23:11Z
- **提交信息**: [Recipe] Qwen4-35B-A3B: note the NVFP4 draft lm_head for RTX PRO 6000 (#73784)

Signed-off-by: littlebeanhp <beanmother.hp@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [562b8b3](https://github.com/vllm-project/vllm/commit/562b8b37a009ec6062cb0de38ff5856af980c5cd)

- **作者**: Ylean
- **时间**: 2026-12-14T06:49:11Z
- **提交信息**: [Bugfix] Hash video decode settings in MediaWithBytes.io_config (#73763)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [562f87f](https://github.com/vllm-project/vllm/commit/562f87f1a516b52c5fbf74b93012a32f9170897c)

- **作者**: Crane
- **时间**: 2026-12-14T06:47:41Z
- **提交信息**: [Recipe] Add Qwen4 SlimQuant W8A8 support on Hygon BW1100 (#73519)

Signed-off-by: liuwenchao <liuwenchao@TJ-0001937.Hygon.cn>
Co-authored-by: liuwenchao <liuwenchao@TJ-0001937.Hygon.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8fde87b](https://github.com/vllm-project/vllm/commit/8fde87b954a4e18ce852744cc88ed2632009082c)

- **作者**: Jee Jee Li
- **时间**: 2026-12-14T06:43:38Z
- **提交信息**: [Perf][LoRA][MoE] Size MoE-LoRA kernel configs to the (lora, expert) buckets (#73980)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Ao Shen <aoshen524@gmail.com>
Co-authored-by: Joan Velja <joan.velja22@gmail.com>

### [ff878d9](https://github.com/vllm-project/vllm/commit/ff878d99075e4dd34e17e3f1bfdd450bf3578773)

- **作者**: Ylean
- **时间**: 2026-12-14T06:41:49Z
- **提交信息**: [Bugfix] Parse 2-D audio waveforms as one item (#73775)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [f0bbc81](https://github.com/vllm-project/vllm/commit/f0bbc81eca236b8fe9b7218f1a76b0d117cf530b)

- **作者**: Isotr0py
- **时间**: 2026-12-14T06:31:00Z
- **提交信息**: [Bugfix][Rust Frontend] Release unsent SHM mm cache handles on request failure (#72617)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fde3f86](https://github.com/vllm-project/vllm/commit/fde3f866816e994dc11fda44a608a5ad1aa4beb0)

- **作者**: xiangdong
- **时间**: 2026-12-14T06:29:48Z
- **提交信息**: [XPU][CI] Increase hybrid model timeout and remove redundant installs (#73054)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [18deedb](https://github.com/vllm-project/vllm/commit/18deedb990e7978c6234ab4ef3836c3b5a199c03)

- **作者**: Hongyang Li
- **时间**: 2026-12-14T06:29:16Z
- **提交信息**: [Docs][KV Transfer] Clarify the block checksum formula and its detection limits (#74148)

Signed-off-by: Hongyang Li <hylipeace@gmail.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5a57e68](https://github.com/vllm-project/vllm/commit/5a57e6854063c46e88103fe26f5d89fe596da1fd)

- **作者**: Yichao Zhu
- **时间**: 2026-12-14T06:21:14Z
- **提交信息**: [Rust Frontend] Stream JSON tool names before the arguments key (#74122)

Signed-off-by: Yichao Zhu <Yichao.Zhu@amd.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f177bf1](https://github.com/vllm-project/vllm/commit/f177bf1fc446ccdcb5251c32edc2b18cd50bbb2d)

- **作者**: Xuwei Yang
- **时间**: 2026-12-14T06:07:20Z
- **提交信息**: [Feature][KV Connector][Mooncake] Add MooncakePullConnector for decode-side reads (#61974)

Signed-off-by: CAICAIIs <3360776475@qq.com>
Co-authored-by: wangxiyuan <wangxiyuan1007@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [44d15cc](https://github.com/vllm-project/vllm/commit/44d15cc43dd72c1ef9eca8e37ff08704897eb7b8)

- **作者**: waizuichougou
- **时间**: 2026-12-14T05:55:19Z
- **提交信息**: [Bugfix] Route directly constructed embeddings through CPU offload (#53981)

Signed-off-by: waizuichougou <2082431897@qq.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5a7d937](https://github.com/vllm-project/vllm/commit/5a7d9370292783505a50a55129d5b96f6ff933fc)

- **作者**: Johnson
- **时间**: 2026-12-14T05:11:13Z
- **提交信息**: [Perf] Add a CuTe DSL skinny block-FP8 GEMM to the small-M dispatch on SM103 (#70205)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [641ff04](https://github.com/vllm-project/vllm/commit/641ff0456f4fabcd75459b2e97b0f08bad4436b4)

- **作者**: Thien Tran
- **时间**: 2026-12-14T05:10:12Z
- **提交信息**: [Bugfix][Model] Inkling 2: back test_bmm operands like production (#74131)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bded28a](https://github.com/vllm-project/vllm/commit/bded28aa0650f16a05562736c4be4169a804b146)

- **作者**: Jee Jee Li
- **时间**: 2026-12-14T03:43:43Z
- **提交信息**: [Perf][Model] Ergo: fuse the TEP decode all-reduce with its boundary norms and MXFP8 quant (#72158)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [2aed44e](https://github.com/vllm-project/vllm/commit/2aed44e6b38919a82c3260760cf12c87655f649e)

- **作者**: Isotr0py
- **时间**: 2026-12-14T03:39:51Z
- **提交信息**: [Fast Start][1/N] Support direct engine-to-engine model share (#73272)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: liusy58 <mg21330037@smail.nju.edu.cn>

### [ed26676](https://github.com/vllm-project/vllm/commit/ed26676ef0312751865bcd96d9cc5319eb161c99)

- **作者**: Martin Hickey
- **时间**: 2026-12-14T03:32:12Z
- **提交信息**: [Bugfix][CI][Rust Frontend] Fix flaky remote_llm_http_routes_match_local (#73844)

Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a5fa251](https://github.com/vllm-project/vllm/commit/a5fa25151a9916ccd3ef71701d0d5835a4574e91)

- **作者**: Yifei Wang
- **时间**: 2026-12-14T03:20:54Z
- **提交信息**: [Core][PP] Plan the KV cache config across all pipeline stages (#71176)

Signed-off-by: Yifei Wang <yifei.w@inferact.ai>
Signed-off-by: Yifei Wang <yifeiw203@gmail.com>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [42dfe1d](https://github.com/vllm-project/vllm/commit/42dfe1d2f5c77d81d1d85f36690f6712cb4bc22a)

- **作者**: llying-001
- **时间**: 2026-12-14T02:33:54Z
- **提交信息**: [ROCm][Bugfix][MoE] Keep fused shared experts computed once per token under DP + EP with AG/RS dispatch (#69616)

Signed-off-by: liyingli <liyingli@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Fangzhou Ai <31551580+Fangzhou-Ai@users.noreply.github.com>

### [5de44da](https://github.com/vllm-project/vllm/commit/5de44da7208c1c14d9da3283feeabdf82b18d53a)

- **作者**: Thien Tran
- **时间**: 2026-12-14T02:33:42Z
- **提交信息**: [CI] Release libgomp workers before forking test processes (#74108)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [edc3932](https://github.com/vllm-project/vllm/commit/edc3932443b02b44420c700cd88c646385d1b83b)

- **作者**: aoshen02
- **时间**: 2026-12-14T02:31:00Z
- **提交信息**: [RL][Perf] Speed up compute_tensor_digests with threaded pinned chunked copies (#70719)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [2af61a3](https://github.com/vllm-project/vllm/commit/2af61a3e5aab07ec7accbe0d9da658c463123647)

- **作者**: Hongyang Li
- **时间**: 2026-12-14T02:28:16Z
- **提交信息**: [Bugfix][Mooncake] Preserve lookup hits after a late reply (#74104)

Signed-off-by: Hongyang Li <hylipeace@gmail.com>
Co-authored-by: Codex <noreply@openai.com>

### [7dbd4e0](https://github.com/vllm-project/vllm/commit/7dbd4e0748c479dc6b6d4f9f16d96e1a9064a8ea)

- **作者**: TorinLi
- **时间**: 2026-12-14T02:19:14Z
- **提交信息**: [Bugfix][MiniMax-M3] Match NVFP4 indexer reference to SM107 decode precision (#68284)

Signed-off-by: Torin Li <zitongl@nvidia.com>
Co-authored-by: Yongye Zhu <zyy1102000@gmail.com>

### [84987bf](https://github.com/vllm-project/vllm/commit/84987bf9e7e2b787ff52b9021da0cdd0e42952b7)

- **作者**: Tony Lin
- **时间**: 2026-12-14T02:10:33Z
- **提交信息**: [CI][Bugfix] Preserve unsigned KV checksum layer addresses (#73558)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b64e9a4](https://github.com/vllm-project/vllm/commit/b64e9a442eae57c53ee030f319c3a38b8aeb0d5b)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-14T02:08:55Z
- **提交信息**: [CI][XPU][kv offload] Add Intel jobs for Extract Hidden States and EC Filesystem Tiering (#71208)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-15
**监控日期**: 2026-12-14
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8401
- **最后更新**: 2026-12-15T03:31:30Z

## 提交统计

- **昨日提交总数**: 33
- **提交者数量**: 21
- **主要提交者**: ZacheryAU, Zeng Chuang, Maithili Joshi

## AI分析总结

## vllm-omni 昨日提交（33条）分析总结

### 1. 主要更新类型

- **功能新增/模型支持**：约8条，包括 Step-Audio-2-mini-Think 服务、Vidu S3 相关增强、Cosmos3 并行注意力等。
- **性能优化**：约9条，涉及 MiniCPM-o 音频 RTF、Vidu S3 backbone、NPU FP16 CFM、HSDP 权重加载等。
- **Bug修复**：约6条，包括 GLM-TTS 声音克隆、MiniCPM-o 测试、内存释放、ROCm PCM16 等。
- **CI/构建**：约7条，主要围绕 ROCm MI300 夜测、CI 分层上传、pre-commit 扩展。
- **硬件适配**：Ascend NPU 与 AMD ROCm 各有专项优化，合计约6条。
- **文档/基准测试**：AMD MI325X 配方文档、连续会话 OVO/Video-MME 评测等。

### 2. 关键变更点与项目方向的关系

- **多模态模型覆盖扩展**：新增 Step-Audio-2-mini-Think、完善 Vidu S3（视频生成）Avatar 与 codec 加载，直接呼应 README 中"omni-modality model serving"的定位，扩展语音+视频生成能力。
- **分布式与并行推理**：Cosmos3 支持 Ring/Tensor 并行、HSDP 预分片权重加载、稠密 Ulysses attention 保持，体现了项目对大规模集群高效服务的追求（"fast and cheap"）。
- **跨硬件生态**：AMD MI300/MI325X、华为 Ascend NPU、NVIDIA GPU 三线并进，说明项目致力于"for everyone"的广泛硬件可用性。
- **MiniCPM-o 4.5 是当前重点打磨对象**：语音流式 RTF 优化、NPU 单卡优化、CFM 加速、测试修复等多条提交集中于此，显示该模型是近期旗舰支持目标。

### 3. 对项目的影响和潜在意义

- 提升了语音（TTS/对话）、视频生成（Vidu S3）、世界模型（Cosmos3）三大方向的服务成熟度。
- ROCm 夜间 CI 覆盖扩展到 LingBot、WBench、VBench 精度评分及 Talker DSpark 等场景，增强了 AMD 平台的回归保障，降低硬件碎片化风险。
- GLM-TTS 声音克隆、Step-Audio2 流式 FINAL_ONLY 等修复直接改善终端用户体验。
- 内存管理修复（inline diffusion 引擎关闭时释放 pinned host memory）提升长时间运行的稳定性。

### 4. 值得关注的技术点

- **Cosmos3 注意力配方化**：从部署配方中选择 transfer attention、FlashInfer 混合注意力配置，体现了"recipe-driven"的灵活架构设计思路。
- **Vidu S3 Avatar DAC 按可用显存动态放置**：自适应 GPU 内存的模型分片策略，对消费级/异构显存环境有实用价值。
- **Wan VAE fast paths 复用**：Vidu S3 codec 加载复用已有优化路径，是代码复用与性能工程的良好实践。
- **NPU 侧 Gate/Up 投影与 SwiGLU 融合、FP16 CFM**：针对 Ascend 的算子融合深度优化，值得其他硬件移植参考。
- **AI 辅助开发痕迹明显**：多条提交 Co-authored-by Claude/Cursor 等，反映项目已常态化采用 AI 辅助编程。

### 5. 对项目发展的整体影响

这批提交表明 vllm-omni 正处于**多模型并行推进、多硬件同步适配的高速迭代期**。项目在保持"易用、快速、低成本"核心目标的同时，通过 CI 分层、回归基准（chunk queue、连续会话评测）和跨平台夜测构建工程质量护城河。Cosmos3 并行化与 Vidu S3 性能优化指向更大规模部署场景，而 MiniCPM-o/Step-Audio/GLM-TTS 的持续打磨则巩固了语音交互这一差异化能力，整体朝着"全模态、全硬件覆盖的统一服务引擎"稳步演进。

## 详细提交记录

### [8c3e995](https://github.com/vllm-project/vllm-omni/commit/8c3e9953306e43025b1c23835399425ae8debdc0)

- **作者**: lm10-arg
- **时间**: 2026-12-14T23:40:55Z
- **提交信息**: [CI/Build][ROCm] Score LingBot World precision, WBench and VBench on MI300 nightly (#12291)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [a75379b](https://github.com/vllm-project/vllm-omni/commit/a75379b6f503711a11d10897450b1c963da524f3)

- **作者**: Hniii98
- **时间**: 2026-12-14T19:28:05Z
- **提交信息**: [Model][Step-Audio2] Support Step-Audio-2-mini-Think serving (#11299)

Signed-off-by: Hniii98 <752608928@qq.com>

### [244b5fb](https://github.com/vllm-project/vllm-omni/commit/244b5fb75ecf2c75db1dc6ae05de8c4b7589a89c)

- **作者**: BruceLoveDecimal
- **时间**: 2026-12-14T18:18:57Z
- **提交信息**: [Perf][Vidu-S3] Speed up the Pro backbone (#12113)

Signed-off-by: BruceLoveDecimal <liuqihao970610@gmail.com>
Signed-off-by: liuqihao <liuqihao970610@gmail.com>

### [4faafa4](https://github.com/vllm-project/vllm-omni/commit/4faafa4dbcd829fab9d61dc23cf46490e4cc6058)

- **作者**: R0CKSTAR
- **时间**: 2026-12-14T16:54:04Z
- **提交信息**: [Model] Adapt Vidu S3 Avatar DAC placement to available GPU memory (#12226)

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>

### [d4e8026](https://github.com/vllm-project/vllm-omni/commit/d4e80269e25f79a5208750bfbd012171dbc13c5c)

- **作者**: Ding Zuhao
- **时间**: 2026-12-14T16:40:06Z
- **提交信息**: [Model][MiniMax-H3] Decode Ref2VA reference videos straight to RGB frames (#10930)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5cd315b](https://github.com/vllm-project/vllm-omni/commit/5cd315b82d96868e41cc4356cebe789d30b6167f)

- **作者**: y-null
- **时间**: 2026-12-14T16:30:53Z
- **提交信息**: [Hardware][Ascend] Verify MiniCPM-o Talker blacklist installation in NPU Ready (#12120)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [77bc8d9](https://github.com/vllm-project/vllm-omni/commit/77bc8d9ffbb80b6d34cffb48228cf701b81f61cc)

- **作者**: Rahul Steiger
- **时间**: 2026-12-14T16:17:41Z
- **提交信息**: [Perf] Keep padded Cosmos3 generation on dense Ulysses attention (#11285)

Signed-off-by: Rahul Heinrich Steiger <rsteiger@nvidia.com>

### [18ace7b](https://github.com/vllm-project/vllm-omni/commit/18ace7b5382f8aaa3224e0b0bb382d94171cea20)

- **作者**: Rahul Steiger
- **时间**: 2026-12-14T16:12:05Z
- **提交信息**: [Core] Select Cosmos3 transfer attention from the deployment recipe (#12049)

Signed-off-by: Rahul Steiger <278916832+rahul-steiger-nv@users.noreply.github.com>
Co-authored-by: Rahul Steiger <278916832+rahul-steiger-nv@users.noreply.github.com>

### [8324799](https://github.com/vllm-project/vllm-omni/commit/83247992b1d8058c42fe55e75e6809cbcf2489ea)

- **作者**: Rahul Steiger
- **时间**: 2026-12-14T16:11:48Z
- **提交信息**: [Model] Support Ring and tensor parallelism in Cosmos3 attention recipes (#12070)

Signed-off-by: Rahul Steiger <rsteiger@nvidia.com>

### [eda4f4c](https://github.com/vllm-project/vllm-omni/commit/eda4f4c923662a91448e2718fbd889c0932049e7)

- **作者**: Yueqian Lin
- **时间**: 2026-12-14T16:08:26Z
- **提交信息**: [Bugfix] Restore the Talker DSpark draft on CUDA in the MiniCPM-o 4.5 test (#12250)

Signed-off-by: Yueqian Lin <linyueqian@outlook.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [061b70d](https://github.com/vllm-project/vllm-omni/commit/061b70d415d7fa78c5a4b94bdd9c9d78bd58c5ea)

- **作者**: Zeng Chuang
- **时间**: 2026-12-14T16:01:28Z
- **提交信息**: [Bugfix][GLM-TTS] Restore voice cloning on Model Runner V2 (#11962)

Signed-off-by: zengchuang <zengchuang3@huawei.com>
Co-authored-by: Claude Opus 4.8 <noreply@anthropic.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [aa7a023](https://github.com/vllm-project/vllm-omni/commit/aa7a023637660e57a7636c78e93d7e18900332d8)

- **作者**: wuli666
- **时间**: 2026-12-14T15:54:56Z
- **提交信息**: [Model] Apply Wan VAE fast paths when loading Vidu S3 codec (#12172)

Signed-off-by: wuli666 <421774554@qq.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [494ee4f](https://github.com/vllm-project/vllm-omni/commit/494ee4fcf109d634a4f596f8c70e21efb27d7f2a)

- **作者**: Rahul Steiger
- **时间**: 2026-12-14T15:51:39Z
- **提交信息**: [Diffusion] Use ordinary FlashInfer settings in mixed attention recipes (#12066)

Signed-off-by: Rahul Steiger <rsteiger@nvidia.com>

### [a240676](https://github.com/vllm-project/vllm-omni/commit/a240676343d1c55e47164fa890ab7a95b43cc9bd)

- **作者**: bastefaniak
- **时间**: 2026-12-14T15:50:12Z
- **提交信息**: [feature] Improve HSDP pre-sharded weight loading (#9654)

Signed-off-by: Bartosz Stefaniak <bstefaniak@nvidia.com>
Signed-off-by: Dominik Farhan <dfarhan@nvidia.com>
Signed-off-by: HowardYangAI <13777842855@163.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Dominik Farhan <dfarhan@nvidia.com>
Co-authored-by: 汪志鹏 <wangzhipeng628@gmail.com>
Co-authored-by: HowardYangAI <13777842855@163.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: MaciejBalaNV <mbala@nvidia.com>

### [0f4942f](https://github.com/vllm-project/vllm-omni/commit/0f4942faead2873238c02f97fd2f8e19a2ee07fb)

- **作者**: psv666
- **时间**: 2026-12-14T11:43:37Z
- **提交信息**: [CI/Build] Preserve model evaluations for shared runtime changes (#10258)

Signed-off-by: psv666 <2693925048@qq.com>

### [442dfd8](https://github.com/vllm-project/vllm-omni/commit/442dfd8a3b32e060bb7e944906ffd942cf1a419a)

- **作者**: yanbao1217
- **时间**: 2026-12-14T09:44:33Z
- **提交信息**: [Recipe] Validate Vidu S3 Mini offline on RTX PRO 6000 Blackwell (#11999)

Signed-off-by: yanbao1217 <1611150171@qq.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [4c5109f](https://github.com/vllm-project/vllm-omni/commit/4c5109f88d4b79baf2470347b7e2599b22167549)

- **作者**: lm10-arg
- **时间**: 2026-12-14T08:49:21Z
- **提交信息**: [Bugfix] Release pinned host memory when an inline diffusion engine shuts down (#12236)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [85d5d31](https://github.com/vllm-project/vllm-omni/commit/85d5d3107ee2c1395e6e82d971fb652511b2637b)

- **作者**: y-null
- **时间**: 2026-12-14T08:26:10Z
- **提交信息**: [Hardware][Ascend] Share MiniCPM-o 4.5 single-card speech optimizations (#11550)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: verify <verify@local>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [cc2dd52](https://github.com/vllm-project/vllm-omni/commit/cc2dd52ec34aeaacbaceaae0514ee25326a2b6ef)

- **作者**: Oliver7th
- **时间**: 2026-12-14T07:51:36Z
- **提交信息**: [Hardware][Ascend] Fuse Cosmos3 gate/up projections and SwiGLU on NPU (#11664)

Signed-off-by: Oliver7th <1105319308@qq.com>

### [e4e622c](https://github.com/vllm-project/vllm-omni/commit/e4e622cce2afa3e0821f7b794f62ee14575198f1)

- **作者**: Hniii98
- **时间**: 2026-12-14T07:18:24Z
- **提交信息**: [Bugfix][Step-Audio2] Keep FINAL_ONLY for streaming requests when asy… (#11869)

Signed-off-by: Hniii98 <752608928@qq.com>

### [a58953a](https://github.com/vllm-project/vllm-omni/commit/a58953abfdac504571ebecbce01f07b764beb2f9)

- **作者**: lm10-arg
- **时间**: 2026-12-14T06:50:33Z
- **提交信息**: [CI/Build][ROCm] Run the Talker DSpark and long-audio thinking cases on MI300 (#12235)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [dc43418](https://github.com/vllm-project/vllm-omni/commit/dc43418e84147d93c57b07670cbba2cfa799c37c)

- **作者**: wangyu
- **时间**: 2026-12-14T06:18:01Z
- **提交信息**: [CI/Build] Comment /ci-cuda|/ci-npu tier names to upload whole CI (#11970)

Signed-off-by: wangyu <410167048@qq.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [c45f6fd](https://github.com/vllm-project/vllm-omni/commit/c45f6fd3b862dcd6dbf39d3f7181e8c1c762dbdd)

- **作者**: amy-why-3459
- **时间**: 2026-12-14T04:57:29Z
- **提交信息**: [Model] Reduce MiniCPM-o 4.5 streaming audio RTF on CUDA (#12148)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Signed-off-by: wuhaiyan <wuhaiyan@wuhaiyandeMacBook-Air.local>
Co-authored-by: wuhaiyan <wuhaiyan@wuhaiyandeMacBook-Air.local>

### [9ca49bc](https://github.com/vllm-project/vllm-omni/commit/9ca49bcf22d7b9c77691ce817d5e1f4d26177338)

- **作者**: wangyu
- **时间**: 2026-12-14T04:50:03Z
- **提交信息**: [CI/Build] Expand pre-commit checks and scope PR lint to changed files (#11464)

Signed-off-by: yenuo26 <53896905+yenuo26@users.noreply.github.com>

### [b6c93d4](https://github.com/vllm-project/vllm-omni/commit/b6c93d40136bac38ef755b47c320d23c06ba7dc9)

- **作者**: ZacheryAU
- **时间**: 2026-12-14T04:22:03Z
- **提交信息**: [Duplex][Benchmark] Remove client_ttft (#12037)

### [5189926](https://github.com/vllm-project/vllm-omni/commit/518992623d6da07b026250b8d896a883d95bf554)

- **作者**: NATURE
- **时间**: 2026-12-14T04:19:33Z
- **提交信息**: [Benchmark] Add continuous-session OVO and Video-MME evaluation (#10397)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [809c0d7](https://github.com/vllm-project/vllm-omni/commit/809c0d715c82d47517ed55c6ed96a7ea3796e6fd)

- **作者**: zhengjia
- **时间**: 2026-12-14T04:08:10Z
- **提交信息**: [Doc][Hardware][AMD] Add SenseNova-U1.5 recipe for MI325X (#12033)

Signed-off-by: zjli2013 <leezhengjiang@126.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [7277f71](https://github.com/vllm-project/vllm-omni/commit/7277f71ab7eaca45ae58c316977f6a65996bab88)

- **作者**: zhengjia
- **时间**: 2026-12-14T04:06:32Z
- **提交信息**: [Doc][Hardware][AMD] Add Pi0.5 recipe for MI325X (#12028)

Signed-off-by: zjli2013 <leezhengjiang@126.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [6b1b94e](https://github.com/vllm-project/vllm-omni/commit/6b1b94eb996eac774b117a457399ded1637be0fa)

- **作者**: yezhi0312
- **时间**: 2026-12-14T02:46:17Z
- **提交信息**: [Perf][NPU] Enable FP16 CFM for MiniCPM-o 4.5 (#11282)

Signed-off-by: yezhi0312 <liuyue199903@icloud.com>
Signed-off-by: yezhi0312 <jsffn464ny@privaterelay.appleid.com>
Co-authored-by: yezhi0312 <liuyue199903@icloud.com>

### [7b750f2](https://github.com/vllm-project/vllm-omni/commit/7b750f2e1a152a780f96cd788508a14fd1b29965)

- **作者**: R0CKSTAR
- **时间**: 2026-12-14T02:12:10Z
- **提交信息**: [Model] Optimize Vidu S3 stage kernels and Avatar audio conditioning (#11900)

Signed-off-by: Xiaodong Ye <xiaodong.ye@mthreads.com>

### [2b4804e](https://github.com/vllm-project/vllm-omni/commit/2b4804e06cab6518579d5a841563ccf7d68b850f)

- **作者**: lm10-arg
- **时间**: 2026-12-14T01:18:22Z
- **提交信息**: [Bugfix][ROCm] Fix Haru PCM16 and process memory reporting on ROCm (#12212)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [1f880ae](https://github.com/vllm-project/vllm-omni/commit/1f880ae6ad052b67db8f9d5e58d3c6d956ade0a1)

- **作者**: Maithili Joshi
- **时间**: 2026-12-14T00:26:52Z
- **提交信息**: [Core] Add chunk queue partition regression coverage and benchmark (#8809)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [0cad050](https://github.com/vllm-project/vllm-omni/commit/0cad050fd0e16be30b0fda6fb4c1c0c28f67df6c)

- **作者**: lm10-arg
- **时间**: 2026-12-14T00:21:33Z
- **提交信息**: [CI/Build][ROCm] Run the remaining portable READY/NIGHTLY GPU tests on MI300 (#12210)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

---
