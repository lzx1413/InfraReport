# GitHub Stars 合并报告 - 2026-12-16

**合并日期**: 2026-12-17
**监控日期**: 2026-12-16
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


**报告日期**: 2026-12-17
**监控日期**: 2026-12-16
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2348
- **最后更新**: 2026-12-15T14:09:41Z

## 提交统计

- **昨日提交总数**: 4
- **提交者数量**: 4
- **主要提交者**: hswei88, Coach257, Bo Xu

## AI分析总结

# VeOmni 近期提交分析

## 1. 主要更新类型
- **性能优化**（2 项）：MoE 分发路径的 NPU 算子修复、SDPA 免 padding 掩码跳过
- **功能新增**（2 项）：GLM-5.3-Flash 新模型支持、DeepSeek-V4.1 的 Ascend NPU 适配
- 伴随大量配套改动：文档、CI、配置与分布式通信层同步更新

## 2. 关键变更点及与项目方向的关系
- **torch_npu MoE EP token permute/unpermute 修复**：在共享 dispatch 路径上恢复 NPU 专用算子，直接呼应 README 中"Model-Centric Distributed Recipe Zoo"的定位——分布式并行训练的底层算子正确性是配方库可用的前提。
- **padding-free SDPA 跳过 dense packed causal mask**：利用免填充序列打包方式消除不必要的因果掩码计算，是典型的"训练效率"优化，契合项目"Scaling Any Modality Model Training"的目标。
- **GLM-5.3-Flash（glm5_next）eager 模式**：新增模型架构入口，体现 Recipe Zoo 的"Any Modality/Model"扩展能力，先以 eager 保证正确性再逐步上编译优化。
- **DeepSeek-V4.1 on Ascend NPU**：打通国产算力后端，是 VeOmni 多硬件后端（CUDA/NPU）战略的重要一环，与前一条 NPU 修复形成组合拳。

## 3. 对项目的影响与潜在意义
- 提升了 NPU 硬件路径的**成熟度与可信度**，降低昇腾用户踩坑概率。
- 优化项带来**显存与算力双重收益**，对大规模长序列训练尤为关键。
- 新模型接入增强社区与企业采用的**覆盖广度**，强化 VeOmni 作为"通用训练框架"的生态位。

## 4. 值得关注的技术点
- **共享 dispatch 路径的算子一致性**：多后端并行时算子分发易产生路径遗漏，此类修复提示框架存在抽象层泄漏风险。
- **padding-free 与 causal mask 的交互**：跳过 mask 需保证序列打包严格有序，否则静默产生错误注意力，值得代码审查关注。
- **eager → graph/编译的演进路径**：新模型先 eager 落地是稳妥策略，后续性能兑现需观察编译支持节奏。

## 5. 结合项目背景对发展的影响
这批提交显示 VeOmni 正从"功能可用"迈向"多后端高性能可用"：一方面夯实 NPU 生态（DeepSeek-V4.1、MoE 算子），另一方面持续挖掘训练性能天花板（SDPA 掩码优化），并不断扩充模型配方库（GLM-5.3-Flash）。这与 README 宣称的"规模化多模态训练 + 分布式配方库"愿景高度一致，表明项目在硬件多元性、模型覆盖面和训练效率三条主线上同步推进，为其在国产算力与大模型训练场景中的落地提供了更扎实的基础。

## 详细提交记录

### [963ca2b](https://github.com/ByteDance-Seed/VeOmni/commit/963ca2bfdd6ca46db36f6640b040baba6bce2400)

- **作者**: Coach257
- **时间**: 2026-12-16T08:30:31Z
- **提交信息**: [ops, dist, perf] fix: restore torch_npu MoE EP token permute/unpermute on shared dispatch path (#1626)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [e0b149d](https://github.com/ByteDance-Seed/VeOmni/commit/e0b149d827da83b357435199e4dbacf416b2159e)

- **作者**: Bo Xu
- **时间**: 2026-12-16T07:54:25Z
- **提交信息**: [model, perf] feat: skip dense packed causal mask for padding-free SDPA (#1592)

### [b0d50ec](https://github.com/ByteDance-Seed/VeOmni/commit/b0d50ec430e4af4a98e0eeed5859c8efed2f0bca)

- **作者**: hswei88
- **时间**: 2026-12-16T06:35:33Z
- **提交信息**: [model, config, docs, ci] feat: add GLM-5.3-Flash (glm5_next) eager support (#1493)

### [99b464c](https://github.com/ByteDance-Seed/VeOmni/commit/99b464c6613b40b9a1dc3a31d2a84939470dddfb)

- **作者**: luoxiaoming01
- **时间**: 2026-12-16T05:08:02Z
- **提交信息**: [omni, model, ops, dist, docs] feat: enable DeepSeek-V4.1 on Ascend NPU (#1602)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-17
**监控日期**: 2026-12-16
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3101
- **最后更新**: 2026-12-17T02:19:39Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 3
- **主要提交者**: Shiqiao Gu (谷石桥), GaoYuYang, Bilang ZHANG

## AI分析总结

## LightX2V 昨日提交分析总结

### 1. 主要更新类型
- **性能优化**为主（4/5 条），涵盖 Triton FP8 GEMM、注意力内核、VAE 解码链路；
- **功能新增** 1 条（MiniMax-H3 新推理模式）；
- **Bug/健壮性修复**穿插其中（64 位溢出、越界加载）。

### 2. 关键变更点及与项目方向的关系
- **RDNA4 (gfx1200/1201) 专用 FP8 GEMM 配置**：绕过 Triton autotune，消除每次新序列长度 1-2 秒启动开销与 ~8.3 GiB 额外显存；同时修复 int32 行偏移溢出（M>74898 时崩溃）和未掩码的 scale/bias 越界读取。这延续了项目"极致推理加速 + 跨平台（含 AMD ROCm）支持"的核心目标。
- **aiter_attn 在 RDNA4 上改用 bhsd 视图**：使 CK FMHA 按 head-major 调度，将 K/V 访问模式与 64 MB L2 匹配，避免 1.09 GB 的随机 K/V 读取。
- **VAE 解码支持 aiter_attn**：比默认 torch_sdpa 快 2.0-2.2x，端到端提速约 1.1%。
- **MiniMax-H3 新增 remake、head swap、person removal 模式**：扩展视频生成的编辑能力。

### 3. 影响与潜在意义
- 系统性消除 AMD RDNA4 平台上的性能与稳定性短板，使 Radeon AI PRO R9700 上的 MiniMax-H3 推理更实用；
- 各项优化均附带详实的量化基准（TFLOPS、耗时、显存），体现成熟的性能工程实践；
- 新推理模式增强了 LightX2V 在视频编辑场景的产品竞争力。

### 4. 值得关注的技术点
- 通过 `lightx2v_platform` 钩子注入平台特定 GEMM 配置，兼顾可移植性与极致性能；
- 64 位偏移与掩码加载修复揭示了大规模形状下 Triton kernel 的隐蔽陷阱；
- bhsd/bshd 布局转换只改视图不改数据流，配合内存预算做降级回退（仅拷 q），设计严谨。

### 5. 对项目发展的意义
README 显示 LightX2V 是面向高效视频生成推理的开源框架。这批提交表明项目正从"支持多平台"走向"在每个平台上都经过深度调优"，同时扩展 MiniMax-H3 的功能性用例，巩固其在轻量级视频生成推理领域的工程标杆地位。

## 详细提交记录

### [01073aa](https://github.com/ModelTC/LightX2V/commit/01073aa1add8d1fb12c8dd51ea10c78f716da231)

- **作者**: GaoYuYang
- **时间**: 2026-12-16T11:18:47Z
- **提交信息**: perf(fp8): use one tuned fp8-triton GEMM config on RDNA4 and fix int32 row offsets and unmasked scale/bias loads (#1775)

## Summary

Three changes to `fp8_gemm_kernel` / `fp8_gemm_bias_kernel`
(`lightx2v/common/ops/mm/triton_kernels.py`); the RDNA4 config is
declared in `lightx2v_platform`.

1. **One config on RDNA4 (gfx1200, gfx1201).** These targets have 64 KB
of LDS. With AMD's stream pipeliner an FP8 candidate needs `(BLOCK_M +
BLOCK_N) * BLOCK_K * (num_stages - 1)` bytes of LDS; the four defaults
need 48-96 KB, so only `256x128x64, 3 stages` compiles, yet the
autotuner still runs the whole list for every new M. That costs ~1-2 s
and, in a full MiniMax-H3 request, ~8.3 GiB of extra VRAM on the first
request at each sequence length. On the first call (no device query at
import) the kernels now ask the platform for launch configs through
`lightx2v_platform.ops.mm.get_fp8_gemm_triton_configs`.
`AmdRocmDevice.fp8_gemm_triton_configs` returns `128x256x64, 2 stages, 8
warps` on gfx1200/gfx1201 (matched by exact name), the fastest of 40
candidates swept on gfx1201 over the H3 DiT shapes (within 0.9% of the
per-shape best); with a single candidate Triton skips autotuning. Other
AMD targets, and platforms that do not declare the hook (CUDA included),
keep the default candidates and autotuning.
2. **64-bit row offsets.** `rm * stride_cm` (and `ram * stride_am`) are
int32. Once M x N > 2^31 the output offset wraps and the kernel faults
(`Memory access fault ... Page not present`). With the fused FFN input
projection (N = 28672) this happens for M > 74898, i.e. 768x1344 videos
of 260 frames and longer.
3. **Masked scale/bias loads.** `A_SCALES` is loaded for BLOCK_M rows
without a mask (and `B_SCALES`/`BIAS` for BLOCK_N columns), reading past
the allocation when M is not a multiple of BLOCK_M. With the caching
allocator disabled (`PYTORCH_NO_CUDA_MEMORY_CACHING=1`) and the scales
at the end of an allocation this faults.

## Results

AMD Radeon AI PRO R9700 (gfx1201), ROCm 7.2.4, torch 2.10.0, triton
3.6.0. M = 37869 (MiniMax-H3 768x1344x124); mean of 10 calls after 3
warmup calls.

| GEMM (N x K) | before | after | speedup | output |
| --- | --- | --- | --- | --- |
| q/k/v 7168 x 5376 | 14.37 ms | 12.14 ms | 1.18x | bitwise identical |
| attention out 5376 x 7168 | 14.45 ms | 12.08 ms | 1.20x | bitwise
identical |
| FFN in 28672 x 5376 | 53.80 ms | 48.23 ms | 1.12x | bitwise identical
|
| FFN out 5376 x 14336 | 28.68 ms | 24.22 ms | 1.18x | bitwise identical
|

Per DiT block 140.0 -> 120.9 ms (six FP8 GEMMs), i.e. -0.95 s per
denoising step over 50 blocks in isolation; -0.73 s measured end to end
below.

| Check | before | after |
| --- | --- | --- |
| M = 83740, N = 28672, K = 5376 (M x N > 2^31), random inputs | GPU
memory fault | runs; rel. err 0.0017 against an FP32 matmul of the same
FP8 operands (96 sampled rows) |
| M = 37633 (256 x 147 + 1), activation scales at the very end of their
allocation, `PYTORCH_NO_CUDA_MEMORY_CACHING=1` | GPU memory fault | runs
|

End to end (MiniMax-H3 t2av, 768x1344x124, 4-step LoRA, `fp8-triton`
DiT, same GPU, sequential runs; measured on e8ddf40, where
`triton_kernels.py` is identical to main):

| | before | after |
| --- | --- | --- |
| Denoising step | 39.72 s | 38.99 s (-0.73 s) |
| End to end | 201.4 s | 198.0 s (-1.7%) |
| VRAM peak, first request at a new sequence length | 28,771 MiB |
20,227 MiB |

## NVIDIA

GeForce RTX 5090 (sm_120), torch 2.11.0+cu130, Triton 3.6.0; same shapes
and method. NVIDIA keeps the default candidates, and autotuning picks
the same `256x128x128, 3 stages, 8 warps` config for all four shapes
before and after, so only the int64 cast and the masks change there: the
six FP8 GEMMs of a DiT block take 69.3 ms against 68.8 ms in each of two
baseline runs (within run-to-run spread), and the outputs are bitwise
identical. Both faults reproduce on NVIDIA and are fixed:

| Check | before | after |
| --- | --- | --- |
| M = 83740, N = 28672, K = 5376 (M x N > 2^31) | `CUDA error: an
illegal memory access was encountered` | runs; rel. err 0.0017 |
| M = 37633, activation scales at the very end of their allocation,
`PYTORCH_NO_CUDA_MEMORY_CACHING=1` | `CUDA error: an illegal memory
access was encountered` | runs |

---------

Co-authored-by: zhangbilang <2045966653@qq.com>

### [a6bb028](https://github.com/ModelTC/LightX2V/commit/a6bb02809848d2ba1ea4c29b227fbb3762cbde0d)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-16T08:21:52Z
- **提交信息**: perf(minimax-h3): reduce reference image encoding latency (#1828)

### [24bef8b](https://github.com/ModelTC/LightX2V/commit/24bef8b800c4809c80d73d47373c17cf8676fd5f)

- **作者**: GaoYuYang
- **时间**: 2026-12-16T08:05:57Z
- **提交信息**: aiter_attn: bhsd views on RDNA4 (gfx1200/gfx1201) so CK FMHA schedules workgroups head-major (#1798)

## Summary

`AiterAttnWeight` passes q/k/v to aiter's CK FMHA forward in bshd layout
(`[S, H, D]`). CK builds the gfx11/gfx12 forward kernel with
`CK_TILE_FMHA_FORCE_HEAD_MAJOR`, but `FmhaFwdKernel::GetTileIndex` takes
the head-major workgroup order only when q is bhsd in memory (sequence
stride == head dim). For bshd input the grid is `[heads, Q tiles]` with
the head index varying fastest, so the workgroups resident at a time
read the K/V of every head. For one MiniMax-H3 DiT sequence (37,869
tokens, 56 heads x 128) that is 1.09 GB of K/V against an 8 MB L2 and a
64 MB last-level cache on gfx1201, and the call runs at 80 TFLOPS.

On gfx1200/gfx1201 (matched by exact name), for a single sequence whose
K/V exceed 64 MiB, `apply` now copies q, k and v to `[H, S, D]` memory
and passes them as `[S, H, D]` views. CK then runs one head's Q tiles
together and reuses that head's K/V from the cache. aiter's varlen path
keeps the strides (only the last dimension has to be contiguous) and
allocates the output as contiguous bshd, so nothing is copied back.

- The copies need `3 x S x H x D x 2` bytes for the duration of the call
(1.5 GiB for the sequence above). If free plus cached device memory
cannot hold them and the output, only q is copied (the head-major order
still applies and K/V are read strided); below that the call is
unchanged.
- Calls with several sequences, or with K/V under 64 MiB (e.g. the
MiniMax-H3 video VAE tiles, about 22 MB), are unchanged: below the cache
size the current order already hits it.
- Other AMD targets and CUDA are unchanged. CK uses the same order on
gfx11, but only gfx1201 was measured.

## Results

AMD Radeon AI PRO R9700 (gfx1201), ROCm 7.2.4, torch 2.10.0, aiter
0.1.21. One sequence of 37,869 tokens, 56 heads x 128, BF16 (MiniMax-H3
768x1344x124); the unchanged call and the new `AiterAttnWeight.apply`
timed in one process, median of 5 calls after 2 warmup calls.

| Path | before | after | speedup | extra VRAM during the call | output
|
| --- | --- | --- | --- | --- | --- |
| q, k, v copied to bhsd (default) | 511.5 ms | 422.3 ms | 1.21x | 1,554
MiB | bitwise identical |
| only q copied (low memory) | 511.9 ms | 431.3 ms | 1.19x | 518 MiB |
bitwise identical |

Without the copies (bhsd inputs prepared beforehand) the kernel itself
takes 410.7 ms (100 TFLOPS), against 511.7 ms (80 TFLOPS) for the same
tensors in bshd.

End to end (MiniMax-H3 t2av, 768x1344x124, block offload). Both columns
are LightX2V main 196db6b7 with the ROCm audio VAE fix (#1771), which
main needs to decode audio on ROCm. Medians over 3 prompts x 3 repeats
after one warmup request, with GPU queue-eviction time subtracted and
requests disturbed by other jobs on the shared machine excluded. Same
GPU, back to back, except the 29-step BF16 pair (two R9700s, a few hours
apart).

| DiT | before | after | change | denoising step |
| --- | --- | --- | --- | --- |
| BF16, 29 steps | 1187.6 s | 1068.2 s | -10.1% | 39.61 -> 35.48 s |
| `fp8-triton`, 29 steps | 1093.8 s | 981.8 s | -10.2% | 36.33 -> 32.48
s |
| BF16, 4-step LoRA | 209.3 s | 194.4 s | -7.1% | 42.21 -> 38.56 s |
| `fp8-triton`, 4-step LoRA | 196.5 s | 181.3 s | -7.7% | 39.06 -> 35.23
s |

- Video VAE decode time is unchanged. Peak VRAM of the 4-step BF16 run
rose from 25,631 to 26,813 MiB; the other runs did not peak higher.
- The DiT output latents and the decoded video and audio of a 4-step
BF16 request are bitwise identical before and after.

Co-authored-by: zhangbilang <2045966653@qq.com>

### [ee8f191](https://github.com/ModelTC/LightX2V/commit/ee8f191acadafbe0b91a0bb9ac7921a0036042dd)

- **作者**: Shiqiao Gu (谷石桥)
- **时间**: 2026-12-16T06:40:23Z
- **提交信息**: feat(minimax-h3): add remake, head swap, and person removal modes (#1778)

### [c595ee8](https://github.com/ModelTC/LightX2V/commit/c595ee8d52613dc7df92365aaccc086ed4c4f1ac)

- **作者**: GaoYuYang
- **时间**: 2026-12-16T06:28:19Z
- **提交信息**: perf(minimax_h3): allow aiter_attn in the video VAE and accept dense 4-D input in aiter_attn (#1776)

## Summary

The MiniMax-H3 video VAE decoder runs attention per tile (1.8k-2.7k
tokens, 32 heads x 64) and only accepts `torch_sdpa`, `sage_attn2`,
`flash_attn3` and `minimax_h3_xpu_cute`. On ROCm the default
`torch_sdpa` (aotriton) reaches ~40 TFLOPS on these shapes, while
aiter's CK FMHA (`aiter_attn`) is 2.0-2.2x faster.

- `video_vae.py`: add `aiter_attn` to the allowed VAE attention types.
- `AiterAttnWeight.apply`: a 4-D `[B, S, H, D]` input without
`cu_seqlens` is a dense batch of equal-length sequences; build the
uniform `cu_seqlens` instead of passing `None` (which failed with
`'NoneType' object has no attribute 'numel'`). Calls that pass
`cu_seqlens` are unchanged.

Enable with `"vae_attn_type": "aiter_attn"`.

## Results

AMD Radeon AI PRO R9700 (gfx1201), ROCm 7.2.4, torch 2.10.0, aiter
0.1.21, LightX2V main 83a424ac. Batch 4, 32 heads x 64, FP16; both
backends timed back to back in one process, mean of 10 calls after 3
warmup calls.

| Tile tokens | torch_sdpa | aiter_attn | speedup | rel. diff vs SDPA |
| --- | --- | --- | --- | --- |
| 1797 (default 256x256 tiles at 768x1344) | 2.50 ms | 1.24 ms | 2.0x |
3.7e-4 |
| 2665 (304x320 tiles) | 5.49 ms | 2.55 ms | 2.2x | 3.7e-4 |

End to end (MiniMax-H3 t2av, 768x1344x124, 4-step LoRA, default tiles,
same GPU, sequential runs; measured on e8ddf40, where both files are
identical to main):

| | before | after |
| --- | --- | --- |
| Video VAE decode, BF16 DiT | 38.04 s | 35.91 s |
| End to end, BF16 DiT | 213.7 s | 211.3 s (-1.1%) |

---------

Co-authored-by: zhangbilang <2045966653@qq.com>

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-17
**监控日期**: 2026-12-16
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35117
- **最后更新**: 2026-12-17T01:01:36Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 5
- **主要提交者**: Wang, Yi, Sayak Paul, kaixuanliu

## AI分析总结

## huggingface/diffusers 昨日提交分析（第 1/1 批，共 5 条）

### 1. 主要更新类型
- **性能优化**：Ideogram 4.6 推理路径的序列长度与注意力掩码处理优化（#15623）
- **Bug 修复**：示例代码可复制性问题（#15631）、CUDA 设备硬编码问题（#15539）
- **测试扩展**：调度器系数放置测试扩展至 CUDA/XPU（#15485）
- **基础设施/运维**：发布机器人通知渠道调整（#15632）
- 整体以**性能与兼容性改进**为主，无大型新功能。

### 2. 关键变更点与项目方向的关系
- Ideogram 4.6 的优化将文本特征与参考 latent 的构建截断在图像位置之前，由 transformer 补零回填；`segment_ids` 与注意力掩码的决策下沉到 modular prepare blocks，消除了循环去噪器每步与 GPU 的同步读取。这与 diffusers 持续**完善模块化（modular）架构、追求高效推理**的方向一致。
- 中途一次修改（prepare blocks 返回 `None`）破坏了 LoRA trainer，随后改为返回张量 + 新增 `has_padding` 输出——体现了模块化重构中**跨组件接口兼容性**的典型权衡。
- 测试扩展与去硬编码 CUDA 属于 **Intel XPU 等多后端支持**的持续投入，符合项目拥抱异构加速器的趋势。

### 3. 对项目的影响与潜在意义
- 性能上减少了 GPU 同步开销与无效计算，长序列/批量推理场景收益明显。
- 文档示例修复降低了新用户上手门槛，直接影响 README 所强调的"易用性"。
- XPU 支持拓宽了硬件生态，有利于在非 NVIDIA 平台的采用。
- 发布机器人配置属于常规运维，影响较小。

### 4. 值得关注的技术点
- **Packed sequence 与图像位置的填充策略**：把 padding 推迟到 attention 阶段是现代多模态 transformer 的常见优化手法。
- **将 GPU 状态探测从热路径移出**：用 token 计数推断 padding，避免每步同步，是性能优化的教科书式做法。
- **`has_padding` 标志的引入**：为兼容 LoRA trainer 保留张量输出，说明模块化接口设计需顾及下游消费者。
- **多后端 RNG 状态处理**：CPU/CUDA/XPU 随机数行为对齐，保证调度器随机性可复现。
- 提交中出现 Claude 协作署名，反映 AI 辅助开发已融入该项目工作流。

### 5. 基于 README 背景对项目发展的整体影响
README 表明 diffusers 是 HuggingFace 团队维护的开源扩散模型库，以 Apache 2.0 授权，核心价值在于提供高质量、易用且可扩展的扩散模型组件。本批提交虽无新模型管线，但通过**推理性能优化、示例可用性修复、多硬件后端测试加固**，持续夯实了库的稳定性与跨平台能力；Ideogram 4.6 相关改进表明项目正跟进最新多模态生成模型并将其高效落地。总体而言，这些提交属于**成熟期的精细化打磨**，有助于巩固 diffusers 作为扩散模型事实标准基础设施的地位。

## 详细提交记录

### [6b4903d](https://github.com/huggingface/diffusers/commit/6b4903d8c72a52b2aaea18f1a82a144b6a31b2d6)

- **作者**: YiYi Xu
- **时间**: 2026-12-16T18:22:50Z
- **提交信息**: [Ideogram 4.6] a few improvements  (#15623)

* [Ideogram 4.6] Skip the image positions in the text and reference inputs

The text features and reference latents were built at the full length of
the packed sequence, with zeros at the image positions, and projected at
that length inside the transformer. They now stop before the image
positions, and the transformer pads the projected result back.

The attention mask is only passed when the batch has padding.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* [Ideogram 4.6] Decide the attention mask in the modular prepare blocks

The loop denoiser checked `segment_ids` for padding on every step, which
synced with the GPU each time. The prepare blocks now set `segment_ids`
to `None` when the batch has no padding, from the token counts they
already have.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* [Ideogram 4.6] Keep `segment_ids` in the modular prepare blocks

The prepare blocks returned `None` for `segment_ids` when the batch had
no padding, which broke the LoRA trainer: it reads that output and pads
it. They return the tensor again, with a new `has_padding` output that
the loop denoiser uses to decide whether to pass the mask.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [1a6f135](https://github.com/huggingface/diffusers/commit/1a6f135c20f4a207376fd88cbf3419793f3baaed)

- **作者**: yyu-260
- **时间**: 2026-12-16T16:58:11Z
- **提交信息**: [docs] Fix three examples that fail when copied (#15631)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [0219aee](https://github.com/huggingface/diffusers/commit/0219aeedad73d07c381652975579b327836fc77f)

- **作者**: Sayak Paul
- **时间**: 2026-12-16T08:44:30Z
- **提交信息**: chore: change notification channel for the release bot. (#15632)

change notification channel for the release bot.

### [ecb54da](https://github.com/huggingface/diffusers/commit/ecb54da03fbb13625b3463193526ed81d69ad251)

- **作者**: Wang, Yi
- **时间**: 2026-12-16T06:12:40Z
- **提交信息**: - Extend the scheduler coefficient-placement test to cover CUDA and XPU. (#15485)

* - Extend the scheduler coefficient-placement test to cover CUDA and XPU.
- Test that stochastic steps using the default generator match steps using an explicit generator on CPU, CUDA, and XPU.
- Use backend-specific RNG state handling for accelerator cases.

Signed-off-by: Wang, Yi A <yi.a.wang@intel.com>

* update

Signed-off-by: Wang, Yi A <yi.a.wang@intel.com>

* update

Signed-off-by: Wang, Yi A <yi.a.wang@intel.com>

---------

Signed-off-by: Wang, Yi A <yi.a.wang@intel.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

### [a9d7c94](https://github.com/huggingface/diffusers/commit/a9d7c94ed4f94bce1c8da9d790d8c437449035de)

- **作者**: kaixuanliu
- **时间**: 2026-12-16T04:42:01Z
- **提交信息**: Fix #15548: avoid hard code cuda device (#15539)

* sweep docs: avoid hard code cuda device

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>

* update

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>

* fix diffusers-cli env issue for xpu

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>

* avoid hard code in src folder

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>

* update

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>

* keep only necessary update

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>

* update

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>

---------

Signed-off-by: kaixuanliu <kaixuan.liu@intel.com>
Co-authored-by: Sayak Paul <spsayakpaul@gmail.com>

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-17
**监控日期**: 2026-12-16
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39920
- **最后更新**: 2026-12-17T01:55:45Z

## 提交统计

- **昨日提交总数**: 99
- **提交者数量**: 65
- **主要提交者**: Olga Miroshnichenko, Ruilin Gao, Richard Wang

## AI分析总结

# SGLang 昨日提交分析总结（共 99 个提交）

## 1. 主要更新类型
性能优化占比最高，其次为 Bug 修复，另有功能新增、测试补充、文档更新和少量重构。性能优化集中在 AMD ROCm、NVIDIA 新架构（SM103a/SM120）、NPU Ascend 内核融合、DSA/投机解码、MoE 内核、CUDA Graph 及 TRT-LLM 多头注意力等推理关键路径。Bug 修复覆盖 PD 分离、diffusion 服务、MoE 路由、调度器等核心路径。测试与 CI 包括 GB300 非阻塞流水线、EAGLE 测试分层及多硬件精度验证。

## 2. 关键变更点及与项目方向的关系
SGLang 的核心目标是"大模型与多模态模型的高速推理"，本批提交与之高度契合：

- **多硬件支持持续深化**：AMD muse-spark/ergo 内核融合（unpooler split-K、FP8 量化、专家 RMSNorm、hipBLASLt QKV）、NPU Ascend A3/A5 启动配方与 DSA token sharding、GLM-5.3 测试与 deepseek-v4 布局解耦、NVIDIA DeepGEMM/Blackwell FP8 与 persistent multi-CTA KV counter，三大后端全面铺开，直接服务跨平台高速推理目标。
- **投机解码生态扩展**：Step5 多层 MTP、DFlash draft QKV 确定性修复、dflash 支持更窄草稿、LiLiCorr GGUF 草稿检查点、DSA 草稿步骤共享图元数据、稀疏 MLA 直接写入调用方缓冲区，共同推进投机解码的多样性与效率。
- **PD 分离成熟化**：HiSparse 混合 DSA KV 池、CPU 回退时保留 draft KV、拒绝不兼容的 `--allow-auto-truncate`、传输字节按项长度计算，提升大规模分布式推理可靠性。
- **调度与服务化**：uniboost 优先级调度、跳过未完成 chunked prefill、无需 enable_metrics 即输出每请求耗时统计，增强多租户服务能力。
- **Diffusion 服务工程化**：层外 offload API 与运行时布局、RPC 反序列化与监听器安全加固、warmup 归因、VAE JIT 模块预构建，显示扩散模型服务正从"可用"走向"可运维、可诊断、安全"。
- **gRPC/Rust 服务扩展**：proto 版本上报、KV cache 事件流式推送，为外部生态集成铺路。
- **量化与内存正确性**：FP8 MoE 回退 Triton、block-FP8 测试覆盖、KV cache 偏移扩展至 int64（修复超 2 GiB 池溢出风险）、MoE 融合专家张量单次拷贝加载、在线 MXFP4 仅作用于量化 checkpoint。
- **多模态与 CPU 协处理**：允许 CPU 图像预处理以释放 GPU 显存，直接服务多模态推理场景。
- **内核注册重构**：共享 lazy 注册、W4A16 分发、MoE 分阶段 dispatch，降低新硬件适配成本。

## 3. 对项目的影响和潜在意义
内核级优化与投机解码将直接降低 TTFT/TPOT，巩固 SGLang 在高吞吐推理市场的竞争力。PD 分离与层外 offload 的健壮性修复降低大规模生产部署故障面，利好长上下文与资源受限场景。调度统计、CPU 预处理与草稿灵活性增强生产可用性；CUDA Graph 对 FlashInfer 策略持久化捕获、linear attention 全量 prefill 图捕获进一步压缩图重建开销。安全加固（RPC 限制、池监听器约束）响应服务暴露面扩大的风险，对多租户部署意义明显。CI 分层与非阻塞 GB300 lane 有助于硬件矩阵快速扩张时保持主干稳定。

## 4. 值得关注的技术点
- **确定性与边界条件**：1–16 行 draft GEMM 确定性、padding-only TopK 边界 FP8 路由保持、非确定性 decode logprobs 改用 F.log_softmax，这类"小数据量退化"与数值一致性问题常是生产隐患。
- **CUDA Graph 与动态元数据的平衡**：静态 forward metadata、持久图下策略存储、动态 SMLA 缓冲区尺寸，反映图形捕获机制持续演进；层外 offload 下保持图捕获、设备移动失败时恢复主机张量是内存分层管理典型难题。
- **量化兼容性兜底**：FP8 MoE 继承 Marlin 时回退 Triton，是量化内核碎片化的务实解法。
- **内核级微优化**：CuTe DSL GDN 解码向量化、MoE clamped SwiGLU 融合、单次拷贝加载专家张量，均针对启动与数据搬运瓶颈。
- **gRPC KV cache 事件流**：为可观测性和外部调度器提供实时信号。

## 5. 对项目发展的整体影响
这些提交共同推动 SGLang 从单一推理引擎演进为多硬件、多模态、多部署形态（单机/PD 分离/diffusion 服务）的统一高性能推理平台。性能侧靠内核融合与投机解码持续压低延迟，生态侧靠 gRPC/Cookbook/NPU 配方扩大适配面，工程侧靠测试分层与安全修复保障大规模落地。整体节奏显示项目正处于功能快速扩张与生产级可靠性并重的阶段，正沿"更快推理 + 更广模型/硬件覆盖 + 更强服务能力"三条主线发展，为后续版本在企业级部署中的采用打下基础。

## 详细提交记录

### [3e68fef](https://github.com/sgl-project/sglang/commit/3e68fefa1829513bce7388ae65f8165e75fe034b)

- **作者**: Xinyi Song
- **时间**: 2026-12-16T23:56:07Z
- **提交信息**: [Perf] [AMD] muse-spark: Fold the unpooler split-K sum into the residual boundary (#55137)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [1ebbcd5](https://github.com/sgl-project/sglang/commit/1ebbcd5bc30962985ecdd2081a57f0ff628edd44)

- **作者**: Xinyi Song
- **时间**: 2026-12-16T23:24:40Z
- **提交信息**: [Fix] [AMD] muse-spark: Make the DFlash draft QKV GEMM deterministic at 1-16 rows (#55132)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [282b967](https://github.com/sgl-project/sglang/commit/282b967c58c264fc9da12152c11e0c58bbcdae8a)

- **作者**: Xinyi Song
- **时间**: 2026-12-16T23:01:05Z
- **提交信息**: [Perf] [AMD] muse-spark: Fuse the Ulysses norm-gate with its FP8 row quant (#55138)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [e8bf49b](https://github.com/sgl-project/sglang/commit/e8bf49b985c3c713abcb4b6fa9bd51e4f92c8813)

- **作者**: Mick
- **时间**: 2026-12-16T22:18:18Z
- **提交信息**: [Fix] diffusion/vidu_s3: Offload the folded text encoder in memory mode when its shard does not fit (#58547)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [fabfcf9](https://github.com/sgl-project/sglang/commit/fabfcf97c847ffde35231747248352323e37765e)

- **作者**: Cheng Wan
- **时间**: 2026-12-16T21:40:29Z
- **提交信息**: [Test] ci: Move EAGLE tests to extra tier (#58688)

### [d470851](https://github.com/sgl-project/sglang/commit/d470851ee754346973536b9ce58a489baf59714a)

- **作者**: Olga Miroshnichenko
- **时间**: 2026-12-16T21:26:20Z
- **提交信息**: [Fix] [AMD] qwen3_5: Apply online MXFP4 GDN only to quantized checkpoints (#56410)

### [17e1daa](https://github.com/sgl-project/sglang/commit/17e1daa17610f14090c9008a68eea90c970b9f88)

- **作者**: jain-ria
- **时间**: 2026-12-16T19:47:40Z
- **提交信息**: [Feat] grpc: Report the api.v1 proto version in GetServerInfo (#56837)

Signed-off-by: jain-ria <riajain@NVIDIA.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e9298a1](https://github.com/sgl-project/sglang/commit/e9298a18f9ed4044729b736e62c0875b46aea7c8)

- **作者**: jain-ria
- **时间**: 2026-12-16T19:47:23Z
- **提交信息**: [Feat] rust-server: Stream KV cache events over gRPC (#54472)

Signed-off-by: jain-ria <riajain@NVIDIA.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Ishan Dhanani <82981111+ishandhanani@users.noreply.github.com>

### [0ea9544](https://github.com/sgl-project/sglang/commit/0ea95444617de1bf7fd1992234096e1c8860f4ce)

- **作者**: em-dreyer
- **时间**: 2026-12-16T19:38:39Z
- **提交信息**: [CI] [NVIDIA] nv-oss-ci-hub: Run the GB300 lane on a non-blocking schedule (#58542)

Run the standalone GB300 suite twice daily on main and allow manual dispatch.

### [047c3ef](https://github.com/sgl-project/sglang/commit/047c3efc0a088d5c33d157e65f6036b4410973b1)

- **作者**: Richard Wang
- **时间**: 2026-12-16T18:54:11Z
- **提交信息**: [Doc] cookbook: Polish Cookbook configurator, directory, and bash UI (#58635)

### [002735c](https://github.com/sgl-project/sglang/commit/002735cb4dd8e961c84de065d691ad6c37ef84fc)

- **作者**: Mick
- **时间**: 2026-12-16T18:20:12Z
- **提交信息**: [Perf] multimodal: Encode a long Qwen3-VL video by frame group when the cache cannot hold it (#57313)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f42d1c8](https://github.com/sgl-project/sglang/commit/f42d1c8ff2dfebf64839176e83bc7889cc07e1a9)

- **作者**: Mick
- **时间**: 2026-12-16T18:15:25Z
- **提交信息**: [Fix] http_server: Raise the default HTTP keep-alive from 5 s to 75 s (#58545)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d2c634b](https://github.com/sgl-project/sglang/commit/d2c634b62fca692091aa5b8b9e409fb6a927d740)

- **作者**: Mick
- **时间**: 2026-12-16T17:58:51Z
- **提交信息**: [Fix] diffusion: Validate encoder requests and restrict pool listeners (#58581)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7aac72f](https://github.com/sgl-project/sglang/commit/7aac72f54961cb26a0ed2c95566c9ee552cc9856)

- **作者**: Mick
- **时间**: 2026-12-16T17:58:18Z
- **提交信息**: [Fix] diffusion: Restrict deserialization of stage RPC requests and replies (#58582)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [545e83b](https://github.com/sgl-project/sglang/commit/545e83b2ed72cc4779927fd8e5fafc711f79f5fe)

- **作者**: Mick
- **时间**: 2026-12-16T17:57:12Z
- **提交信息**: [Feat] diffusion: Add layerwise offload size accessors, pin tiers and runtime layout API (#58169)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7863207](https://github.com/sgl-project/sglang/commit/7863207599c4b570baf04c8a8fb8240eb3fcf659)

- **作者**: Mick
- **时间**: 2026-12-16T17:53:32Z
- **提交信息**: [Fix] diffusion: Restore a component's host tensors when moving it to the device fails (#58560)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [fb193ec](https://github.com/sgl-project/sglang/commit/fb193ec062122f5e94069f386ab70f2e2715aa9e)

- **作者**: Haojie Cao
- **时间**: 2026-12-16T17:45:04Z
- **提交信息**: [Perf] multimodal/glm4v: Skip redundant tokenization and unused mRoPE (#55855)

### [bb4c995](https://github.com/sgl-project/sglang/commit/bb4c995827a0fdc7afe3ccd646d2c98aa106ccd7)

- **作者**: ashwini rathi
- **时间**: 2026-12-16T16:55:40Z
- **提交信息**: [Fix] transformers-backend: Accept the transformers>=5 colwise_gather_output and rowwise_split_input TP styles (#58616)

### [db6c8bc](https://github.com/sgl-project/sglang/commit/db6c8bcba292a037511da02ed281e2787436d4c6)

- **作者**: Jzz1943
- **时间**: 2026-12-16T16:52:34Z
- **提交信息**: [Fix] disaggregation: Initialize dtype in the NPU MLA pool test fixture (#58787)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [bca6811](https://github.com/sgl-project/sglang/commit/bca6811d0cdd50993a85d7993bdbb4cd2aed1f9b)

- **作者**: Yuhao Yang
- **时间**: 2026-12-16T16:45:53Z
- **提交信息**: [Feat] Step5: Add multi-layer MTP speculative decoding (#56992)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: yp19961009 <yp19961009@gmail.com>
Co-authored-by: Qiaolin Yu <liin1211@outlook.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Shuwen Wang <47200617+alphabetc1@users.noreply.github.com>
Co-authored-by: Thanhhao <31717833+thanhhao98@users.noreply.github.com>
Co-authored-by: Ke Bao <ispobaoke@gmail.com>
Co-authored-by: Hejian Sang <sanghj0923@gmail.com>
Co-authored-by: ybyang <10629930+whybeyoung@users.noreply.github.com>
Co-authored-by: ZhenWZ <zhenw064@gmail.com>
Co-authored-by: HZY-Wade <19858181030@163.com>
Co-authored-by: hzh0425 <hzh0425@apache.org>

### [55d1b2b](https://github.com/sgl-project/sglang/commit/55d1b2b3a2e3dc508ff3b9cdfb89de201a096a55)

- **作者**: Cheng Wan
- **时间**: 2026-12-16T16:32:44Z
- **提交信息**: [Fix] hicache: Wake prefetch sync after IO stops (#58790)

### [b81170f](https://github.com/sgl-project/sglang/commit/b81170f8728ea04486f4d4fe2b654b9fa85fc0e1)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-16T15:00:22Z
- **提交信息**: [Doc] skills: Verify behavior-preserving cleanup and kernel registration changes (#58798)

### [a24f64d](https://github.com/sgl-project/sglang/commit/a24f64d7e9b676c21028c1872f27081e8d61d2e4)

- **作者**: Jiayi Ding
- **时间**: 2026-12-16T14:07:51Z
- **提交信息**: [Fix] kernels: Restore sglang.kernels imports after SM120 registrations (#58782)

Co-authored-by: Miya-315 <190505428+Miya-315@users.noreply.github.com>

### [a9f821e](https://github.com/sgl-project/sglang/commit/a9f821e2f5ccacf3675aca1befdada47223c60eb)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-16T13:40:05Z
- **提交信息**: [Refactor] kernels: Share W4A16 dispatch and consolidate registrations and test fixtures (#58757)

### [cce6c72](https://github.com/sgl-project/sglang/commit/cce6c72b7396f2fc7153000ae42ae41a3a8f653b)

- **作者**: lihaoming45
- **时间**: 2026-12-16T13:12:37Z
- **提交信息**: [Doc] [NPU] cookbook: Add Ascend A3 and A5 launch recipes for DeepSeek-V4.1-Flash-1214 (#58774)

Signed-off-by: Haoming Li <lihao.ming@163.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [5d2d0b1](https://github.com/sgl-project/sglang/commit/5d2d0b1fbe2baf409948eae1a9b0eae0a788e8b4)

- **作者**: yz-wqf
- **时间**: 2026-12-16T13:08:57Z
- **提交信息**: [Perf] [NVIDIA] qwen4: Port the SM120 single-request stack from the qwen4 branch (#58344)

Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: Manuel Stehle <338640100+mercant1982@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [534a5ca](https://github.com/sgl-project/sglang/commit/534a5ca9ce08939dac607fd8cd0dc43e94a2ffd3)

- **作者**: Shuwen Wang
- **时间**: 2026-12-16T12:33:09Z
- **提交信息**: [Fix] pd: Size each state component's transfer bytes by its own item lengths (#55984)

Co-authored-by: Denji-kk <51020465+Denji-kk@users.noreply.github.com>

### [2abe3d0](https://github.com/sgl-project/sglang/commit/2abe3d0679338ca2ce81f722ad8ec0580c2093c2)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-16T11:43:04Z
- **提交信息**: [Feat] model/ergo: Enable guarded Prims-TS attention and probability kernels (#54807)

Co-authored-by: Liqiang Lu <liqiangl@nvidia.com>

### [2fa25c6](https://github.com/sgl-project/sglang/commit/2fa25c65c3b360d1173db75e892a72c543a28d63)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-16T11:42:21Z
- **提交信息**: [Feat] model/ergo: Add host-backed routed experts for single-node serving (#54788)

Co-authored-by: Serge Panev <spanev@nvidia.com>

### [9b0ad08](https://github.com/sgl-project/sglang/commit/9b0ad089062627f263a7148faf3ed223973baab3)

- **作者**: Ruilin Gao
- **时间**: 2026-12-16T11:27:31Z
- **提交信息**: [Perf] diffusion/qwen-image-2.1: Build the VAE decoder's JIT modules together at mount (#52638)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [20a5630](https://github.com/sgl-project/sglang/commit/20a5630cce424802df6782b755bdf38e684f8cf7)

- **作者**: xwzheng
- **时间**: 2026-12-16T11:27:23Z
- **提交信息**: [Perf] [NVIDIA] dsv41-flash: Decode paged Indexer fp4 keys to bf16 with packed PTX (#53503)

Co-authored-by: syang-genai <syangoffical@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e7ff651](https://github.com/sgl-project/sglang/commit/e7ff651c693ba4dcad6fb39dea157f1bbfaf5886)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-16T11:14:29Z
- **提交信息**: [Test] dspark_mla: Build the draft reload test's module through its own constructor (#58666)

Use an nn.Module fixture with the original MistralDSparkMLADraftModel.load_weights method. Remove the constructor bypass while preserving both reload tests and their assertions.

### [95b9842](https://github.com/sgl-project/sglang/commit/95b98424e6b79dc33105433651f3ac52eabb346c)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-16T10:47:24Z
- **提交信息**: [Test] [AMD] diffusion: Allow for cold AITER builds in the GLM-Image AR test (#58643)

Give the ROCm test server a 300-second encoder read timeout for the first prefill compilation. Keep the production defaults, connection timeout and image size assertion unchanged.

### [a0646f1](https://github.com/sgl-project/sglang/commit/a0646f11defb9e35cd83bf072816c5f31861e5ba)

- **作者**: Zhaoyi Li
- **时间**: 2026-12-16T10:10:14Z
- **提交信息**: [CI] [AMD] mi355x: Restore DeepSeek V4 Pro FP8 EP16 accuracy (#58733)

Signed-off-by: Zhaoyi Li <36555117+Lzy17@users.noreply.github.com>

### [e1eea10](https://github.com/sgl-project/sglang/commit/e1eea10b07ce58c9be4e2c8ec719e744d481de9b)

- **作者**: Jzz1943
- **时间**: 2026-12-16T09:39:49Z
- **提交信息**: [Feat] PD/HiSparse: Support hybrid DSA KV pools in PD serving (#43533)

### [dd5a8db](https://github.com/sgl-project/sglang/commit/dd5a8db3349bca9fd465a3ec220c4bba90f7a616)

- **作者**: Yuhao Yang
- **时间**: 2026-12-16T09:38:53Z
- **提交信息**: [Refactor] sglang-processor: Generalize render_request_with_images to render_request_with_media (#58660)

### [2d5d116](https://github.com/sgl-project/sglang/commit/2d5d116989725e3e92f921a1e092d870a90b75f9)

- **作者**: Thomas Wang
- **时间**: 2026-12-16T09:31:50Z
- **提交信息**: [Perf] [AMD] ergo: Fuse routed expert RMSNorm and weighted top-k sum (#58696)

### [368d32a](https://github.com/sgl-project/sglang/commit/368d32a66c2405082b94ba60e3d875afe97c6d31)

- **作者**: Thomas Wang
- **时间**: 2026-12-16T09:20:45Z
- **提交信息**: [Perf] [AMD] ergo: Fuse shared expert rmsnorm and routed output addition (#58633)

### [5fbef7a](https://github.com/sgl-project/sglang/commit/5fbef7a56df7b5de96e1e4c93edca3367a7e0ecc)

- **作者**: amote-i
- **时间**: 2026-12-16T09:17:52Z
- **提交信息**: [Test] [NPU] weight-versions: Add e2e test on npu (#53667)

### [082b0cf](https://github.com/sgl-project/sglang/commit/082b0cfaaeb5d321ecbe589900294ebcd2ba6b63)

- **作者**: Bingxu Chen
- **时间**: 2026-12-16T09:10:57Z
- **提交信息**: [Fix] [AMD] qsa: Run the prefill indexer kernels with one pipeline stage on ROCm (#58076)

### [cb4f3ce](https://github.com/sgl-project/sglang/commit/cb4f3ce0d99c1fca3fde51c94d8bb0168df92566)

- **作者**: march7th-26
- **时间**: 2026-12-16T09:04:15Z
- **提交信息**: [CI] [NPU] diffusion: Install MindIE-SD and switch the MiniMax-H3 T2VA test to RainFusion (#50330)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>
Co-authored-by: ronnie_zheng <zl19940307@163.com>

### [adafc63](https://github.com/sgl-project/sglang/commit/adafc63d8943b4e080b4c7a821b53c8588b0f8cc)

- **作者**: pllimax
- **时间**: 2026-12-16T08:52:52Z
- **提交信息**: [Test] [NPU] glm5.3: align the 32P 128k perf case with ascend_ops and mooncake (#58680)

### [1833d3f](https://github.com/sgl-project/sglang/commit/1833d3f6c1437923927505557e10dc2a1ee01231)

- **作者**: Makcum888e
- **时间**: 2026-12-16T08:50:52Z
- **提交信息**: [CI] diffusion: update codeowners (#33381)

### [944ac4e](https://github.com/sgl-project/sglang/commit/944ac4e132050e81240548eb50fa8ddc54ef9de5)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-16T08:43:20Z
- **提交信息**: [Refactor] kernels: Share lazy registration, staged MoE dispatch and test helpers (#58453)

Share kernel registration and fused backend metadata while preserving explicit import targets and architecture constraints. Reuse staged dispatch across MoE transports and consolidate attention cases and AMD test helpers.

### [8457f1b](https://github.com/sgl-project/sglang/commit/8457f1b3bd02e32b6ff41371c77c70a63e3d1855)

- **作者**: Shangming Cai
- **时间**: 2026-12-16T08:16:39Z
- **提交信息**: [Fix] sgl-router: Make the prefill load comparator a total order (#58642)

### [223a3a3](https://github.com/sgl-project/sglang/commit/223a3a35ca6bf295b5e436a8dc02b79df6604542)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-16T08:09:51Z
- **提交信息**: [Fix] moe: Keep FP8 TRT-LLM in-kernel routing for padding-only TopK bounds (#47502)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f427939](https://github.com/sgl-project/sglang/commit/f427939291063c99a8f754fd9f87a37c4132bfb5)

- **作者**: Zhangheng
- **时间**: 2026-12-16T07:16:34Z
- **提交信息**: [Fix] simulator: Support PP>1 BLOCKING PD and CP/DCP folding with attention-DP (#58623)

### [4598ca9](https://github.com/sgl-project/sglang/commit/4598ca96ecd29daee78387030f14aa10c8ad5075)

- **作者**: Mick
- **时间**: 2026-12-16T06:41:35Z
- **提交信息**: [CI] diffusion: Run the diffusion lanes when an srt model they import changes (#56065)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [66935fd](https://github.com/sgl-project/sglang/commit/66935fd0a41d203f9d7ea9abff21d829782c4998)

- **作者**: kangwangamd
- **时间**: 2026-12-16T06:19:01Z
- **提交信息**: [Chore] [AMD] aiter: bump gfx1250 pin to e279372e (#57854)

### [fbe6085](https://github.com/sgl-project/sglang/commit/fbe60855fa29403a06e8e27f51536acc2871d81c)

- **作者**: Tamir Baydasov
- **时间**: 2026-12-16T06:12:51Z
- **提交信息**: [Perf] [NPU] DSA: Enable token sharding with DCP KV gathering (#44321)

Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Kimi <noreply@moonshot.cn>
Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>
Co-authored-by: Liangsheng Yin <hnyls2002@gmail.com>

### [0975d1d](https://github.com/sgl-project/sglang/commit/0975d1db9a91c103094d697b4dccb6f92374fd8b)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-16T06:11:05Z
- **提交信息**: [Fix] scheduler: Call next_chunk_tokens in the uniboost priority chunk test (#58634)

### [9e0ad7a](https://github.com/sgl-project/sglang/commit/9e0ad7ae8de53eb595e9e4102beb12b3ba5404a2)

- **作者**: Lý Quang Thắng
- **时间**: 2026-12-16T06:02:20Z
- **提交信息**: [Perf] kda-replayssm: Commit a one-token verify in place (#50966)

Signed-off-by: Ly Quang Thang <thanglq5@greennode.ai>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [cc73ce9](https://github.com/sgl-project/sglang/commit/cc73ce933e5f0f39ccad0dd5ec8aedf93052d090)

- **作者**: Weiliang Liu
- **时间**: 2026-12-16T05:58:35Z
- **提交信息**: [Perf] [NVIDIA] mhc: Add SM103a early-PDL post-combine-norm decode kernel (#56632)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [6593535](https://github.com/sgl-project/sglang/commit/6593535dffd3a77f5fb0d2a7ec163772c6561378)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-16T05:53:25Z
- **提交信息**: [Doc] cookbook: Refresh SemiAnalysis AgentX launches with InferenceX main and 12 open PRs (#58607)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [9374a46](https://github.com/sgl-project/sglang/commit/9374a4691c1eb668bf13a332294f5c6576df933b)

- **作者**: Tan Trinh
- **时间**: 2026-12-16T05:30:29Z
- **提交信息**: [Fix] disaggregation: Preserve EAGLE/MTP draft KV during CPU retraction (#44899)

Signed-off-by: tanth47 <trinhtan339@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>
Co-authored-by: zhongyu <zhongyu@minimaxi.com>

### [f69be8d](https://github.com/sgl-project/sglang/commit/f69be8d1d73d25d36a3c2ec497a96da7aafd1608)

- **作者**: Shangming Cai
- **时间**: 2026-12-16T05:30:03Z
- **提交信息**: [Fix] disaggregation: Reject --allow-auto-truncate in PD mode (#58585)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [ae320d3](https://github.com/sgl-project/sglang/commit/ae320d33ece3e9df38b74895810b3fc8642cabc8)

- **作者**: Kevin Mi
- **时间**: 2026-12-16T05:09:07Z
- **提交信息**: [Fix] [AMD] diffusion: Preserve graph capture with layerwise offload (#49940)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick <mickjagger19@icloud.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [f5dec2b](https://github.com/sgl-project/sglang/commit/f5dec2b023845706eb8537996ce9df3f0b7f97ef)

- **作者**: Junlin Wu
- **时间**: 2026-12-16T05:08:24Z
- **提交信息**: [Refactor] [NPU] quantization: :recycle: Share online/offline W4A8 execution (#44363)

Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>

### [d08f970](https://github.com/sgl-project/sglang/commit/d08f97095d0aab0ee1e6a559d53a584a9661580a)

- **作者**: Mick
- **时间**: 2026-12-16T05:07:45Z
- **提交信息**: [Feat] diffusion: Attribute warmup measurements to the running stage (#58171)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7aa2dd5](https://github.com/sgl-project/sglang/commit/7aa2dd559b2eb3ad7e8657dc705a5f4237e3339c)

- **作者**: Chen Cheng
- **时间**: 2026-12-16T04:55:53Z
- **提交信息**: [Test] [NVIDIA] inkling2: Cover the 32-row MXFP8 verify on SM90 and note the WIDE tiles and register cap (#57624)

### [e6b96e8](https://github.com/sgl-project/sglang/commit/e6b96e81130e27163d85abd5d9d03573016498aa)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-16T04:55:38Z
- **提交信息**: [Fix] [NVIDIA] test: Load the block-FP8 layer in the compressed-tensors apply_into test so DeepGEMM runs on Blackwell (#56877)

### [c722a39](https://github.com/sgl-project/sglang/commit/c722a39329c2b95e936d1237282e798f16c071e9)

- **作者**: Mick
- **时间**: 2026-12-16T04:55:30Z
- **提交信息**: [Test] Diffusion: Guard Z-Image positions on spatial shards (#55129)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [dbdd268](https://github.com/sgl-project/sglang/commit/dbdd26855217611810493485d329b6b8e9f12bc4)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-16T04:55:21Z
- **提交信息**: [Fix] mistral-large-4: Reload the DSpark draft with the target's embedding and LM head attached (#56957)

### [930e772](https://github.com/sgl-project/sglang/commit/930e77278fbeaa413e9bf01e4e5d56eafa27d55d)

- **作者**: sglang-bot
- **时间**: 2026-12-16T04:54:07Z
- **提交信息**: [Doc] blogs: Sync LMSYS SGLang blog cards (#54847)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>

### [8f01a00](https://github.com/sgl-project/sglang/commit/8f01a006c11f7348fa80a6f0c7ada0437841c73f)

- **作者**: Retr0
- **时间**: 2026-12-16T04:52:38Z
- **提交信息**: [Fix] diffusion/magi2: Avoid large concatenations in TurboVAE temporal padding (#58332)

Signed-off-by: B1fang <99550467+B1fang@users.noreply.github.com>

### [d818f04](https://github.com/sgl-project/sglang/commit/d818f048ed302d0b2f0cc34a8e9e6b5058dd3e3e)

- **作者**: Mook
- **时间**: 2026-12-16T04:52:30Z
- **提交信息**: [Fix] EXAONE: Use the config epsilon for the query/key norms (#58367)

### [1497fb2](https://github.com/sgl-project/sglang/commit/1497fb2d3360948962db4064be9d5f789cea9740)

- **作者**: desmond-intel
- **时间**: 2026-12-16T04:52:14Z
- **提交信息**: [Fix] models: Load Qwen3.5 text checkpoints with a VL prefix and skip RoPE-free layers in the Transformers backend (#50772)

### [0ca374b](https://github.com/sgl-project/sglang/commit/0ca374b100e869066ec52e67e6101c0b7e489a8d)

- **作者**: Jan Bernlöhr
- **时间**: 2026-12-16T04:45:44Z
- **提交信息**: [Fix] quantization: Fall back to Triton for FP8 MoE inheriting Marlin (#54656)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f556069](https://github.com/sgl-project/sglang/commit/f556069cea1e4a0f0b89149ee38e0dbb130d7c3f)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-16T04:44:50Z
- **提交信息**: [Fix] gemma4: Preserve tool strings with a missing opening delimiter (#56534)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7ebf234](https://github.com/sgl-project/sglang/commit/7ebf23445de6f157ae075ad764f251eeeaa13682)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-16T04:43:58Z
- **提交信息**: [Feat] multimodal: Allow CPU image preprocessing to preserve serving GPU memory (#54679)

Co-authored-by: David Orman <ormandj@corenode.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Yuhao Yang <47235274+yhyang201@users.noreply.github.com>

### [53750fa](https://github.com/sgl-project/sglang/commit/53750faf3b717709c7d8edb60bb138f37a577c49)

- **作者**: nvjullin
- **时间**: 2026-12-16T04:43:12Z
- **提交信息**: [Perf] dsa: Draft steps share one graph metadata object per batch size (#56653)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [32c8023](https://github.com/sgl-project/sglang/commit/32c80236c0cfd3312a186e092da97bd239ae3005)

- **作者**: nvjullin
- **时间**: 2026-12-16T04:42:35Z
- **提交信息**: [Perf] dsa: Prefill sparse MLA writes into the caller's attention output buffer (#56661)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [17bfc1e](https://github.com/sgl-project/sglang/commit/17bfc1e5d8147f8d01a637c820165f2d227e3355)

- **作者**: Lee Nau
- **时间**: 2026-12-16T04:41:52Z
- **提交信息**: [Fix] moe: Keep the in-order finalize workaround only for top_k > 8 (#58079)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [36d5829](https://github.com/sgl-project/sglang/commit/36d5829695f5b0ede9419da82bf7e195720b93e4)

- **作者**: shyeh25
- **时间**: 2026-12-16T04:40:55Z
- **提交信息**: [Perf] trtllm_mha: Reuse the persistent multi-CTA KV counter in prefill (#58225)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [8dbd857](https://github.com/sgl-project/sglang/commit/8dbd857be16991d08e798d5db04029d2a4be45d7)

- **作者**: avalliappan-nvidia
- **时间**: 2026-12-16T04:39:46Z
- **提交信息**: [Feat] dflash: Serve drafts narrower than the target (#54229)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [557f8f2](https://github.com/sgl-project/sglang/commit/557f8f23e1df1051c3338178d5a2476a83df4855)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-16T04:37:42Z
- **提交信息**: [Feat] scheduler: Support priority scheduling with the uniboost policy (#54314)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [f93c543](https://github.com/sgl-project/sglang/commit/f93c5430a883adee88aa0ccc8b6811a0cbc8ee44)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-16T04:37:02Z
- **提交信息**: [Feat] rust-server: Honor --tokenizer-backend fastokens (#50647)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [76f7277](https://github.com/sgl-project/sglang/commit/76f7277b8489c367fef6a04818e285d197472075)

- **作者**: caihuali95
- **时间**: 2026-12-16T04:31:09Z
- **提交信息**: [Doc] security: Add security policy (#58603)

### [c1afbba](https://github.com/sgl-project/sglang/commit/c1afbba7d9a2711c2327c6a013842196f9ed14dd)

- **作者**: pllimax
- **时间**: 2026-12-16T03:50:15Z
- **提交信息**: [Test] [NPU] glm5.3: update the GLM-5.3 and GLM-5.3-Flash NPU test cases (#57271)

### [2f0861a](https://github.com/sgl-project/sglang/commit/2f0861ab7f28ae36f089e7af469ad0be39d93030)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-16T03:34:07Z
- **提交信息**: [Feat] scheduler: Skip the unfinished chunked prefill for a pass while other requests are admitted (#57119)

### [0b35e1c](https://github.com/sgl-project/sglang/commit/0b35e1ce134449279cea2d647ee9aec4f72f0e9d)

- **作者**: HEX1A0A
- **时间**: 2026-12-16T03:33:21Z
- **提交信息**: [Refactor] [Ascend] deepseek-v4: Separate device layout and checkpoint handling from the shared model (#53221)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [c6e55fd](https://github.com/sgl-project/sglang/commit/c6e55fd03b8f4b11f4c014fce1d910adcb853bbe)

- **作者**: Haojie Song
- **时间**: 2026-12-16T03:19:59Z
- **提交信息**: [Fix] kvcache: widen KV move kernel offsets to int64 past 2 GiB pools (#57331)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7d8e061](https://github.com/sgl-project/sglang/commit/7d8e061e5ee1440110d148bae0ac2fd39eeaccd6)

- **作者**: Brian Woods
- **时间**: 2026-12-16T03:19:47Z
- **提交信息**: [Fix] sampling: Compute non-deterministic decode logprobs via F.log_softmax (#53941)

### [025d7e9](https://github.com/sgl-project/sglang/commit/025d7e90dd3f555b7baab4b2be15b113d3b41ddf)

- **作者**: Paul Emmerich
- **时间**: 2026-12-16T03:12:59Z
- **提交信息**: [Perf] moe: Load fused expert tensors in one copy (#51581)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [a2e6355](https://github.com/sgl-project/sglang/commit/a2e6355fd763203b178591681990871974f594d9)

- **作者**: axx-ty911
- **时间**: 2026-12-16T02:55:31Z
- **提交信息**: [Doc] docs: fix documentation formatting and consistency issues (#57003)

### [72ed9ca](https://github.com/sgl-project/sglang/commit/72ed9cafb7de0f756f99bb47636690238b77f9d8)

- **作者**: Wookje Han
- **时间**: 2026-12-16T02:38:04Z
- **提交信息**: [Perf] [NVIDIA] muse-spark: TF32 cluster split-K GEMM for the decode router logits (#47636)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3ce73a9](https://github.com/sgl-project/sglang/commit/3ce73a98181b62c8b35d8a963c97cf27a56191b6)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-16T02:34:47Z
- **提交信息**: [Feat] LiLiCorr: Support GGUF draft checkpoints (#45229)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Signed-off-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [dc5de96](https://github.com/sgl-project/sglang/commit/dc5de9605c5ba1fbf796f97e93947472cd4e251c)

- **作者**: zijiexia
- **时间**: 2026-12-16T02:34:43Z
- **提交信息**: [Doc] cookbook: Add the NVIDIA NVFP4 checkpoint to Qwen4-35B-A3B (#58546)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e0f348c](https://github.com/sgl-project/sglang/commit/e0f348c8ab4c9683e08a4f1e0ef365c4290d7bcc)

- **作者**: Xueshen Liu
- **时间**: 2026-12-16T02:24:37Z
- **提交信息**: [Feat] cuda-graph: Capture with stored FlashInfer tactics under graph persistence (#54255)

Signed-off-by: Xueshen Liu <liuxs@umich.edu>

### [fbef281](https://github.com/sgl-project/sglang/commit/fbef281c7d2d05a461918b28ab39b76088e98530)

- **作者**: Sun lnke
- **时间**: 2026-12-16T02:19:49Z
- **提交信息**: [Perf] kernels: Vectorize CuTe DSL GDN decode kernel and support BF16/FP16 state pools (#52095)

### [f90e095](https://github.com/sgl-project/sglang/commit/f90e095de51bcf80e9626ee8b0f0119d32dfc8c3)

- **作者**: kabigoon
- **时间**: 2026-12-16T02:16:10Z
- **提交信息**: [Fix] [NPU] dsv41: Size A3 graph SMLA metadata buffers dynamically from producer output (#58247)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [88a22f5](https://github.com/sgl-project/sglang/commit/88a22f5d6634b1bfea808781168c830721349f9e)

- **作者**: Chen Cheng
- **时间**: 2026-12-16T02:13:45Z
- **提交信息**: [Doc] cookbook: Offer DSpark for MiniMax-M3.1-Flash on H200 (#58369)

### [47a7e2e](https://github.com/sgl-project/sglang/commit/47a7e2e0a1c646e92c9e5efec4982c70f0e3c984)

- **作者**: Tarrun Pitta
- **时间**: 2026-12-16T01:40:01Z
- **提交信息**: [Feat] scheduler: Include per-request time stats in scheduler outputs without enable_metrics (#48679)

### [12d5c67](https://github.com/sgl-project/sglang/commit/12d5c674b130956a66b87b0eb7fc9b52c3972532)

- **作者**: xiayehui
- **时间**: 2026-12-16T01:34:31Z
- **提交信息**: [Perf] [NPU] moe/glm5: Fuse clamped SwiGLU with npu_clipped_swiglu in MoE and fix NPU ViT compile crash (#56222)

### [f36848b](https://github.com/sgl-project/sglang/commit/f36848b6e75436b7360b580b3cbab7027c94e837)

- **作者**: Jessica Zhong
- **时间**: 2026-12-16T01:25:34Z
- **提交信息**: [Feat] linear-attn: Public extra_buffer hooks and docs for registered linear attention backends (#50991)

### [1779c22](https://github.com/sgl-project/sglang/commit/1779c2220a0d96f4a38656ef56c0f05d627b2c07)

- **作者**: Jinyan Yi
- **时间**: 2026-12-16T01:25:29Z
- **提交信息**: [Feat] [NPU] attention: Support FP8 sparse KV offload on arch35 (#55892)

### [c4cd451](https://github.com/sgl-project/sglang/commit/c4cd45164ef84eb7333b7fe15f734917b615b5aa)

- **作者**: Jessica Zhong
- **时间**: 2026-12-16T01:20:43Z
- **提交信息**: [Fix] cuda_graph: Capture full prefill CUDA graphs of linear attention backends on static forward metadata (#51225)

### [2cf8a1f](https://github.com/sgl-project/sglang/commit/2cf8a1f43f6b9d971c5bed6e7c08a2c946dc5381)

- **作者**: Xinyi Song
- **时间**: 2026-12-16T00:23:42Z
- **提交信息**: [Perf] [AMD] muse-spark: Run the target QKV projection at 129-256 verify rows on hipBLASLt BF16 (#56302)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [b7dd2d4](https://github.com/sgl-project/sglang/commit/b7dd2d4ac541aeaa79d871371e124f48da602dfd)

- **作者**: Kevin Mi
- **时间**: 2026-12-16T00:08:13Z
- **提交信息**: [Perf] [AMD] kda: Fold the ReplaySSM checkpoint with a V-major tile on HIP (#56548)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-17
**监控日期**: 2026-12-16
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1318
- **最后更新**: 2026-12-16T07:32:48Z

## 提交统计

- **昨日提交总数**: 2
- **提交者数量**: 2
- **主要提交者**: DefTruth, Butterfingrz

## AI分析总结

## 昨日提交分析总结（vipshop/cache-dit）

### 1. 主要更新类型
- **提交1（c63874a）**：以 Bug 修复为主，辅以文档更新和审计工具新增。
- **提交2（4fdce64）**：以功能新增（分布式性能优化）为主，伴随大规模重构，包含破坏性 API 变更。

### 2. 关键变更点及与项目方向的关系
- **提交1** 修复了 `auto=True` 绕过适配器注册表导致的静默错误缓存问题：已注册的 `v2_contract`/`v2_normalization` 无法生效，加上 v2 缺少 v1 的循环体检查，使得"逐层累积、循环后读取"的模式被错误缓存（跳过的块按恒等式重放，整个集合塌缩到同一值，但 `cached_steps > 0` 等指标仍看似正常）。修复包括：流名匹配时继承注册契约、矛盾时按名拒绝；拒绝循环后读取的逐层累积（覆盖 `append`、索引赋值、`+=`、`self.` 路径）；拒绝已用 `fullgraph=True` 编译的 transformer；`reject_parallel` 检查补上 `ring_degree`；启用时即拒绝已并行的 transformer。同时补充了已验证组合的文档和 `tools/v2_adapter_audit.py` 审计工具（81 个注册前缀中仅 20 个通过）。
- **提交2** 将 PyTorch DTensor TP 替换为纯本地原生 TP-SP 运行时，实现 SM120 上 GEMM 与 PCIe AR/RS/AG 重叠；DTensor 仍是默认路径，原生运行时通过 `tp_overlap`/`tp_sequence_parallel` 显式启用。同时完成目录与命名重构（`distributed/parallel` → `context_parallel`、`distributed/tp` → `tensor_parallel`、`overlap` → `gc_tp`），`quantize()` 改为重绑定活跃的 overlap 会话而非抛异常，并新增跨 rank 协商所有行调度输入。这是破坏性变更，需重建 CUDA 扩展。
- **与项目方向的关系**：README 表明项目核心是"带 Cache、并行、量化、CPU Offload 的 DiT 推理引擎"。提交1直接加固了 Cache V2 的正确性护栏——缓存是项目招牌能力，静默缓存错误张量会破坏推理质量；提交2 则强化了 Parallelism 维度，向更高吞吐的原生并行演进，同时保留 DTensor 兼容层以降低迁移风险。

### 3. 对项目的影响和潜在意义
- **提交1**：显著提升缓存子系统的可信度，防止用户在不知情的情况下得到错误输出，是面向 v2 稳定化的质量关口；审计工具量化了契约覆盖缺口（仅约 25% 前缀通过），为后续补齐提供了路线图；文档明确记录了量化的/卸载/TP2/CP2 组合实测数据，提升可用性透明度。
- **提交2**：为 SM120 硬件提供更高性能的原生 TP-SP 路径，为未来以原生运行时替代 DTensor 铺路；破坏性重命名清理了模块语义（`context_parallel`/`tensor_parallel` 分离），长期利于维护，但短期会给下游用户带来迁移成本。
- **整体**：两者分别在"正确性底线"和"性能上限"两端推进，体现项目正从功能堆叠期进入成熟化、可验证化阶段。

### 4. 值得关注的技术点
- v2 契约继承的"流名匹配/矛盾拒绝"语义，以及调用方显式契约永不被覆盖的优先级设计。
- 循环体累积分析区分"累积后被读取"（拒绝）与"无人读取仍可缓存"——这正是 v2 与 v1 的能力分界。
- `ring_degree` 遗漏导致 ring-only 配置穿透 `reject_parallel`，是并行配置校验的典型盲区。
- `fullgraph=True` 与 `enable_cache` 的冲突从 tracing 期晦涩报错前移到启用期显式拒绝。
- SM120 GEMM 与 PCIe AR/RS/AG 重叠调度的跨 rank 输入协商，以及 `quantize()` 对活跃 overlap 会话的热重绑定。

### 5. 对项目发展的影响
结合 README 的定位，cache-dit 正同时推进其四大支柱：提交1 为 Cache V2 建立了"宁可拒绝也不静默出错"的防御原则，配合契约审计和实测文档，使缓存能力从"能用"走向"可验证地正确"；提交2 则在 Parallelism 支柱上迈出关键一步，用原生 TP-SP + 硬件级通信重叠瞄准性能天花板，同时以默认 DTensor 保障兼容。两者共同表明项目在保持 PyTorch 原生风格的同时，正系统性地收敛 API、补齐校验、记录实测数据，为面向生产环境的 DiT 推理部署打下可信基础。后续值得关注的是审计工具揭示的 61 个未通过前缀的修复进度，以及原生 TP-SP 路径何时从 opt-in 转为默认。

## 详细提交记录

### [c63874a](https://github.com/vipshop/cache-dit/commit/c63874a1f1db8547cfca384a9871b128756f53f5)

- **作者**: DefTruth
- **时间**: 2026-12-16T12:28:20Z
- **提交信息**: fix(cache): stop auto from silently caching a wrong v2 surface (#1550)

* fix(cache): stop auto from silently caching a wrong v2 surface

`auto=True` bypasses the adapter registry, so a registered `v2_contract` /
`v2_normalization` never reached it, and v2 runs none of v1's loop-body checks.
Together they let a loop that accumulates per-layer values and consumes them
afterwards cache silently: a skipped block replays the reconstructed tensor by
identity, so every slot of the collection collapses onto one value while
`cached_steps > 0` and `compute < dispatch` still hold.

- inherit the registered v2 contract when its stream names match what the probe
  observed, and refuse it by name when they contradict; a contract the caller
  passed, or `from_legacy` carried, is never overwritten
- reject a v2 loop whose per-layer accumulation is read after the loop, covering
  `append`, index assignment, `+=`, `self.` paths and guarded statements; an
  accumulation nobody reads stays cacheable, which is what separates v2 from v1
- refuse a transformer already compiled with `fullgraph=True` while
  `enable_cache` runs, instead of failing during tracing as `Unsupported: Skip
  calling torch.compiler.disable()d function` after the dispatchers are in
- read `ring_degree` in the `reject_parallel` check, which only looked at
  `ulysses_degree` and let a ring-only config through; report an unidentifiable
  parallel axis once
- refuse a `reject_parallel` contract at enable time when the transformer is
  already parallel, keeping the forward-time refusal as the fallback

* docs(cache): record the verified v2 combinations and audit the contracts

- document the measured quantization / offload / TP2 / CP2 combinations with their
  `Cache V2 Stats` and PSNR, and say plainly which combinations stay unverified
- describe what AutoBlockAdapter does with a registered contract under v2, and
  which loop-body accumulation v2 refuses
- add tools/v2_adapter_audit.py: 20 of 81 registered prefixes declare a v2
  contract, the other 61 run on the default one
- run the new auto-guard suite in the cache-v2 CPU workflow

* fix(cache): make the v2 parallel refusal fire on every path that can see the contract

Review of the previous commit found the enable-time refusal unreachable on the
paths that matter:

- `enable_cache(pipe, ...)` hands its variable back as the pipeline, so gating on
  that variable being an adapter never passed. The contract is read from the
  installer the cache created on each transformer instead, falling back to the
  adapter a deferred auto probe has just inherited.
- a deferred auto adapter carries no contract until its probe has run, so the
  refusal is repeated in `AutoCacheAdapter` before `CachedAdapter.apply`, where
  the contract is known and no dispatcher exists yet.
- refusing after the cache is already pending left `_is_cached` behind, so a
  caller retrying with mode=v1 hit a transformer that still claimed to be cached.
  The installers are released before the error propagates.

The refusal now reads the same axes the coordinator does (`_cp_config` degrees,
`tp_size`, the marker, an initialized process group) rather than the marker alone.

Also correct the documentation: the CP2 eager figure was a Qwen-Image 2.1 number,
and the per-rank agreement check ran on a toy stack rather than FLUX.

* feat(cache): let a v2 contract refuse parallel axes by name

`reject_parallel` was all-or-nothing, so a model whose CP planner rewrites the
block contract also lost the TP planner that only shards submodules inside a
block. Qwen-Image 2.1 was refused under both: its CP planner installs the
split/gather through a normalization pass the stock contract does not describe,
while its TP planner leaves the block contract alone, so v2's per-block dispatch
runs on top of it.

`rejected_parallel_axes` narrows the refusal to named axes; a contract that
names none keeps refusing parallel use outright. Qwen-Image 2.1 now refuses
`cp_ulysses` / `cp_ring` on its stock surface and runs TP2. Both the enable-time
and the forward-time checks read the axes the same way.

Measured at 1024²×40, seed=0, stats identical to single-card v2 eager
(6400 / 2370 / 200 / 130 / 10):

- TP2 eager 4.72 s, TP2 + compile 4.30 s (PSNR 30.94 / 30.92 dB vs the no-cache
  baseline, against 31.01 dB for single-card v2)
- Ulysses2 through the normalized surface (`CACHE_DIT_NORMALIZED_V2=1`) 4.15 s,
  31.01 dB
- Ulysses2 on the stock surface still refused, naming `cp_ulysses`

* feat(cache): remove v2 parallel refusal and select normalized surfaces from requested axes

- drop V2Contract.reject_parallel / rejected_parallel_axes and every refusal path
- remove the v2 installer's _is_patched refusal so parallelized models cache
- publish requested parallel axes via a contextvar, dropping CACHE_DIT_NORMALIZED_V2
- allow TP on the qwen_image21.cp surface; only axes naming a pass require one
- update docs, tests and the coverage matrix with verified CP/TP/hybrid results

* docs(cache): explain forced_compute_passes and record FLUX CP4/Ring/USP results

- document forced_compute_passes as a per-pass counter in CACHE_API/CACHE_API_V2 and coordinator.py
- record FLUX.1-dev Ulysses4, Ring2/Ring4 and USP2x2 v2 eager/compile results
- note Qwen-Image 2.1 normalized surface has no ring support

* fix(cache): harden v2 auto guards and deferred parallel surface selection

* fix(cache): harden v2 auto stream guard aliases and deferred normalization

### [4fdce64](https://github.com/vipshop/cache-dit/commit/4fdce642f0ca763ab957b35ed6700a78189f4ccd)

- **作者**: Butterfingrz
- **时间**: 2026-12-16T06:45:11Z
- **提交信息**: feat(distributed): refactor DTensor TP to native TP-SP with SM120 RS/AG overlap (#1512)

Replace PyTorch DTensor TP with a pure-local native TP-SP runtime and SM120 GEMM + PCIe AR/RS/AG overlap. DTensor stays the default path; the native runtime is an explicit opt-in through tp_overlap / tp_sequence_parallel.

Follow-ups landed in the same PR: gc_tp naming, distributed/parallel -> distributed/context_parallel, distributed/tp -> distributed/tensor_parallel, quantize() detaching and rebinding a live overlap session, and cross-rank negotiation of every row-schedule input.

Breaking: cache_dit.kernels.overlap -> cache_dit.kernels.gc_tp, overlap_* kernels and pybind exports -> gc_tp_* (rebuild the CUDA extension), cache_dit.distributed.parallel -> context_parallel, cache_dit.distributed.tp -> tensor_parallel, and quantize() now rebinds a live TP overlap session instead of raising.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-17
**监控日期**: 2026-12-16
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98970
- **最后更新**: 2026-12-17T02:16:53Z

## 提交统计

- **昨日提交总数**: 114
- **提交者数量**: 84
- **主要提交者**: Carl Persson, Jiangyun Zhu, Alvaro Moran

## AI分析总结

# vLLM 昨日 114 次提交综合分析

## 一、主要更新类型

昨日提交以**Bug修复**（约45条）与**性能优化**（约22条）为主，辅以功能新增（约10条）、Rust前端工程化（约9条）、CI/测试治理与文档（约20条）、依赖升级及2条安全修复。

## 二、关键变更与项目方向

- **核心调度与KV缓存修复**：前缀全命中时的prefill-hold标志、0-token步骤的KV连接器事件排水、优先级抢占时未计算缓存块的逐出等，夯实调度正确性，直接服务"fast and easy"的核心目标。
- **分层卸载与外部缓存（EC）体系完善**：KV卸载按张量步幅寻址、SleepMode的CPU备份锁、缓存布局防串用、P2P查找移出调度热路径、Mooncake控制端口分配。项目正大力投入**异构内存分层卸载**，以低成本服务更大模型，扩展"cheap"目标。
- **RL训练基础设施**：共享引擎+NIXL传输的分片权重传输（sharded_nixl）、RDMA MR管道AuxOutput模块化，体现vLLM向**RLHF/后训练场景**的战略扩展。
- **Rust前端走向生产就绪**：Harmony解析、logprobs字节与token解码、流式token边界释放、gRPC响应包装与metadata透传、导出mm_cache与kv_offload指标，补齐协议能力与可观测性。
- **多硬件与新模型适配**：ROCm/AMD深度投入（gfx1250 RIXL、GatedDeltaNet调优、Ergo monokernel）、Intel XPU、Blackwell SM121、H100/H200原生FlashMLA、Ascend CI重启；DeepSeek-V4.1、Kimi-K3、Qwen4Exp、GLM-5.3等新模型适配，践行"for everyone"。

## 三、性能优化亮点

- 模型加载与profiling/CUDA graph重叠，冷启动与吞吐双线改善；
- EPLB的lpt-2d双目标增量迁移、FlashInfer fused DCP A2A、DP单rank all-reduce重叠，提升大规模EP吞吐；
- 投机解码走向精细化：按位置接受率统计、接受估计器饱和约束、可选置信头；
- CUDA graph覆盖率按日志区间汇总，便于诊断图捕获不完整导致的性能退化；
- Batch Invariance下移除采样器冗余FP32拷贝，兼顾正确性与性能。

## 四、影响与技术关注点

**稳定性与生产成熟度**：大量边缘案例修复（0-token步骤、抢占预算退款、同步CUDA graph流序）表明项目处于稳定性加固期；两项安全修复（媒体重定向越界、Rust模板strftime注入）标志安全审查进入日常流程。CI镜像瘦身（-178M）、启动阶段计时、测试显存降低与超时上调保障高频合入节奏。

**技术风险与趋势**：LoRA与融合内核的交互（Qwen4Exp hc_down_silu守卫）暴露融合kernel在LoRA场景的通用性风险；EC缓存与KV布局耦合提示多布局时代需版本化缓存键；GDN内核冷缓存autotune保护防止隐蔽回归。此外，大量提交由AI辅助完成，反映工程工作流的深刻变化。

## 五、整体判断

结合README"Easy, fast, and cheap LLM serving for everyone"的定位，昨日提交体现三条主线：通过密集修复夯实**fast and easy**的可靠性基础，通过EC分层卸载、NIXL与RL分片传输扩展**cheap**——以更低成本服务更大模型，通过ROCm/XPU/Ascend深度优化与Rust前端完善践行**for everyone**。项目正从功能扩张期转向生产成熟期，同时在RL后训练与分层内存两个战略方向持续加码，巩固其开源LLM服务事实标准的地位。

## 详细提交记录

### [7654d89](https://github.com/vllm-project/vllm/commit/7654d89645938ff3bc47814c1c595e4a85a1199e)

- **作者**: Hemant Kumar
- **时间**: 2026-12-16T23:45:14Z
- **提交信息**: [Bugfix][Core] Clear prefill-hold work flag for full prefix hits (#72943)

Signed-off-by: Hemant <heman10x@gmail.com>
Co-authored-by: Gemini <noreply@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7e16e11](https://github.com/vllm-project/vllm/commit/7e16e113aecaca252f3124d6a3cc19fc29841f76)

- **作者**: LXC01
- **时间**: 2026-12-16T23:23:31Z
- **提交信息**: [Bugfix][Core] Drain scheduler-side KVConnector completions on 0-token steps (#72823)

Signed-off-by: Carrilog <70895081+Carrilog@users.noreply.github.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Signed-off-by: LXC01 <70895081+Carrilog@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [31f6cca](https://github.com/vllm-project/vllm/commit/31f6cca0db4f053bbdcfb021bad2f180fbccc3ca)

- **作者**: GalMeiromN
- **时间**: 2026-12-16T23:00:18Z
- **提交信息**: [RL] Sharded weight transfer: a shared engine and a NIXL transport (`sharded_nixl`) (#72465)

Signed-off-by: gmeirom <gmeirom@nvidia.com>
Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [6e97768](https://github.com/vllm-project/vllm/commit/6e977682e37a9eedd96ae36b93fbd7ec1ecf45f1)

- **作者**: Misha Goin
- **时间**: 2026-12-16T22:58:19Z
- **提交信息**: [Misc] Record startup phases with kernel compile and autotune time (#74339)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0017e99](https://github.com/vllm-project/vllm/commit/0017e990a1307a05fdaa2b2e2e9d976c7d5f2bfd)

- **作者**: Misha Goin
- **时间**: 2026-12-16T22:55:11Z
- **提交信息**: [Metrics] Summarize CUDA graph coverage per logging interval (#74715)

Signed-off-by: mgoin <mgoin64@gmail.com>
Signed-off-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [0c9147e](https://github.com/vllm-project/vllm/commit/0c9147e16f686dc6c2e12f8635143bc9c095a0ee)

- **作者**: Thang Nguyen
- **时间**: 2026-12-16T22:55:04Z
- **提交信息**: [2/6][-178M/11G CI test image][CI/Build][Docker] Extract KV connector, EFA, and CUDA uv install scripts (#69760)

Signed-off-by: Thang Nguyen <thangnguyenvn647@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [2dfbac4](https://github.com/vllm-project/vllm/commit/2dfbac46ba149f3341c51ef029bc68f7ef9c9ede)

- **作者**: hshrivastava-droid
- **时间**: 2026-12-16T22:00:29Z
- **提交信息**: [Recipe] Kimi-K3.1-Pro: add B300 AgentX 1P5D points and aggregated Mooncake preset (#75060)

Signed-off-by: hshrivastava-droid <hshrivastava@nvidia.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>

### [d61fe4e](https://github.com/vllm-project/vllm/commit/d61fe4ec6515811f8f970929294318cff5bbb3ef)

- **作者**: Killer Queue
- **时间**: 2026-12-16T21:57:20Z
- **提交信息**: [Bugfix][Qwen3-Omni] Pass prefix to thinker lm_head so quant configs match it (#62043)

Signed-off-by: Killer-Queue <Killer-Queue@users.noreply.github.com>
Signed-off-by: Isotr0py <2037008807@qq.com>
Co-authored-by: Killer-Queue <Killer-Queue@users.noreply.github.com>
Co-authored-by: Isotr0py <2037008807@qq.com>

### [150ddcc](https://github.com/vllm-project/vllm/commit/150ddcc9d3d60fd9607abe7150d5cd4c79e464bb)

- **作者**: Lantao Jin
- **时间**: 2026-12-16T21:51:08Z
- **提交信息**: [Spec Decode] Per-position acceptance rate over the drafts that reached each position (#67610)

Signed-off-by: Lantao Jin <ltjin@amazon.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [6f42d97](https://github.com/vllm-project/vllm/commit/6f42d974cfd3df2871dcdf549a601b6a6a03d782)

- **作者**: Devanshi Jain
- **时间**: 2026-12-16T21:31:35Z
- **提交信息**: [Bugfix][Batch Invariance] Drop redundant sampler FP32 copy and tighten logprob docs and tests (#74398)

Signed-off-by: Devanshi Jain <devanshijain@meta.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

### [78136fd](https://github.com/vllm-project/vllm/commit/78136fd157eb2d0cbdabc84dc33876efdc39865c)

- **作者**: Misha Goin
- **时间**: 2026-12-16T21:24:44Z
- **提交信息**: [Build] Warn about missing FlashInfer kernels on Ampere and Ada, and list them in collect_env (#72524)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [bf3c0e8](https://github.com/vllm-project/vllm/commit/bf3c0e8acb253f12db816d8d0b73ee3555664e47)

- **作者**: Jaden Mathias
- **时间**: 2026-12-16T20:33:47Z
- **提交信息**: [ROCm][gfx1250] Pass --python-version to RIXL build-wheel.sh (#73183)

Signed-off-by: Jaden Mathias <jaden.mathias@amd.com>
Co-authored-by: Micah Williamson <micah.williamson@amd.com>

### [baafbd3](https://github.com/vllm-project/vllm/commit/baafbd3d6ce70a3fe010524219befc58f9e490a3)

- **作者**: Micah Williamson
- **时间**: 2026-12-16T20:25:27Z
- **提交信息**: [ROCm][Build] Compress the octave_rdna4 offload bundles so the release arch check sees every arch (#74733)

Signed-off-by: Micah Williamson <micah.williamson@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [a565e25](https://github.com/vllm-project/vllm/commit/a565e25552ad80872dd41e9aeea7efe459541c46)

- **作者**: danisereb
- **时间**: 2026-12-16T20:14:17Z
- **提交信息**: [Model] Nemotron Shortcut: support LoRA with BF16 experts (language model only) (#74298)

Signed-off-by: Daniel Serebrenik <daserebrenik@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [13ea5d2](https://github.com/vllm-project/vllm/commit/13ea5d2b13ec5b3da64dbebebdc1d85ffc036530)

- **作者**: Oxana Korzh
- **时间**: 2026-12-16T20:08:48Z
- **提交信息**: [ROCm][Perf][DSv4.1] Fold the consumer remap into top-512 (#67366)

Signed-off-by: Oxana Korzh <okorzh@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [90cf253](https://github.com/vllm-project/vllm/commit/90cf2537c60df73837d0cfe3d74ebd08fb60476f)

- **作者**: Oxana Korzh
- **时间**: 2026-12-16T20:08:15Z
- **提交信息**: [ROCm][Perf][DSv4.1] Mono: merge K2(l) + K1(l+1) at TP2 (#73132)

Signed-off-by: Oxana Korzh <okorzh@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0317852](https://github.com/vllm-project/vllm/commit/03178523c648439ee58723005f3dd98f9a6b4391)

- **作者**: W. Jones
- **时间**: 2026-12-16T19:53:34Z
- **提交信息**: [Bugfix][KV Offload] Address every layer's blocks by its tensor stride (#74055)

Signed-off-by: waldo <135853487+javascript-jones@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fce3dd6](https://github.com/vllm-project/vllm/commit/fce3dd61904896d99985efb3ab626273975c4ad0)

- **作者**: aoshen02
- **时间**: 2026-12-16T19:46:10Z
- **提交信息**: [Bugfix][SleepMode] Lock CPU backups where the GPU uses host page tables (#72093)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7076582](https://github.com/vllm-project/vllm/commit/70765823b92f641203a1ec4d6cbf340127dd44ab)

- **作者**: Nils Matteson
- **时间**: 2026-12-16T19:42:44Z
- **提交信息**: [CI] Raise H200 LM Eval Watermarking timeout to 30 min (#74888)

Signed-off-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8b5120f](https://github.com/vllm-project/vllm/commit/8b5120ff50d4f2170bb6f7a4c65d90f3933525e6)

- **作者**: Bugen Zhao
- **时间**: 2026-12-16T19:34:27Z
- **提交信息**: [Frontend][Rust Frontend] No default engine startup deadline (#72438)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [03db166](https://github.com/vllm-project/vllm/commit/03db166dc0e9185680a67f5360d6e7647ec3b1d4)

- **作者**: TongLiu678
- **时间**: 2026-12-16T19:17:47Z
- **提交信息**: [Bugfix][Core] Evict uncomputed cached blocks on same-step priority preemption (#73405)

Signed-off-by: Tong Liu <tongliu6556@gmail.com>
Signed-off-by: Tong Liu <lt20@tsinghua.org.cn>

### [3389b9a](https://github.com/vllm-project/vllm/commit/3389b9afb6ccad8e1de3a5a759be4693b94a9bea)

- **作者**: djramic
- **时间**: 2026-12-16T19:15:17Z
- **提交信息**: [Bugfix][Multimodal] Disable device normalization for Clipstral (#75014)

Signed-off-by: Djordje Ramic <djoramic@amd.com>

### [de4a72d](https://github.com/vllm-project/vllm/commit/de4a72d11d3f835da2de83b08242d86588477efa)

- **作者**: Tony Lin
- **时间**: 2026-12-16T19:14:31Z
- **提交信息**: [Bugfix][Rust Frontend] Enable native Harmony parsing for GPT-OSS (#74954)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: Mirza Halilčević <mhalilce@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [49f3795](https://github.com/vllm-project/vllm/commit/49f3795c9c3b9c757cc7294e44ddf84c0f4061b3)

- **作者**: Ylean
- **时间**: 2026-12-16T19:08:24Z
- **提交信息**: [Bugfix][Multimodal] Restore video metadata on processor cache misses (#74448)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [fe1d8bf](https://github.com/vllm-project/vllm/commit/fe1d8bfb8bbebb099613812fa31672af69aa37b4)

- **作者**: Amit
- **时间**: 2026-12-16T19:04:10Z
- **提交信息**: [Bugfix][KV Connector] Include model revision in NIXL compatibility hash (#70676)

Signed-off-by: Amit Rajula <amit.rajula@gmail.com>
Signed-off-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Yifan Qiao <yifanqiao@inferact.ai>
Co-authored-by: Antigravity <noreply@google.com>

### [c82d469](https://github.com/vllm-project/vllm/commit/c82d469f9a0393b1368a467754830e180631c982)

- **作者**: Rachel Tzoref-Brill
- **时间**: 2026-12-16T19:03:51Z
- **提交信息**: [Fault Tolerance] Warn about conflicting timeouts and unsafe EPLB settings (#67293)

Signed-off-by: Rachel Brill <rachelt@il.ibm.com>

### [2f3c6f9](https://github.com/vllm-project/vllm/commit/2f3c6f99a184d45f34225a62bdb4c326b2c9790b)

- **作者**: matti-palomaki-amd
- **时间**: 2026-12-16T18:39:17Z
- **提交信息**: [Perf][ROCm] Skip KV tiles before the sliding window in paged decode (#71151)

Signed-off-by: Matti Palomäki <matti.palomaki@amd.com>
Co-authored-by: Hector Oviedo <hector.ernesto.oviedo@gmail.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>

### [2588e02](https://github.com/vllm-project/vllm/commit/2588e0210c7ed47c9fb827d40ab44838ff9a07fc)

- **作者**: stefankoncarevic
- **时间**: 2026-12-16T18:32:40Z
- **提交信息**: [CI][ROCm] Clean up once per file instead of after every test in v1/attention (#74949)

### [ed70c63](https://github.com/vllm-project/vllm/commit/ed70c634b7200a13da63218a92239a25b1c3e402)

- **作者**: Mirza Halilčević
- **时间**: 2026-12-16T18:30:30Z
- **提交信息**: [ROCm][CI] Cut redundant cases from the RoPE + KV-cache fusion tests (#74979)

Signed-off-by: Mirza Halilcevic <mirza.halilcevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1746a14](https://github.com/vllm-project/vllm/commit/1746a14a54eada4c15400e34e41c70032df36c58)

- **作者**: Alvaro Moran
- **时间**: 2026-12-16T18:11:18Z
- **提交信息**: [Bugfix][Transformers backend] Replicate multimodal towers under tensor parallelism (#73126)

Signed-off-by: Alvaro Moran <alvaro.moran@huggingface.co>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [84117a0](https://github.com/vllm-project/vllm/commit/84117a02ea36650773107dd202fe8269e71c4e2a)

- **作者**: Francesco Fusco
- **时间**: 2026-12-16T18:02:35Z
- **提交信息**: [Spec Decode] Bound the acceptance estimator's refit step on saturated predictions (#68980)

### [d85892a](https://github.com/vllm-project/vllm/commit/d85892a64f90a9df1c03af975ee7010fee535c6d)

- **作者**: bogdan-petkovic
- **时间**: 2026-12-16T16:53:54Z
- **提交信息**: [Bugfix][MLA] Run the MLA memory profile hooks for DeepSeek-V3.2 (#74935)

Signed-off-by: bogdan-petkovic <bpetkovi@amd.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [ceb8a3f](https://github.com/vllm-project/vllm/commit/ceb8a3f65f3e32ac73c751219ee510cf26ad233c)

- **作者**: aoshen02
- **时间**: 2026-12-16T16:51:50Z
- **提交信息**: [RL][AuxOutput] Modularize object store with RDMA MR pipeline, row verification, CP range reads, and metrics (#73413)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [9b75e66](https://github.com/vllm-project/vllm/commit/9b75e66e899e476d95ebec03f9595a6837637ae2)

- **作者**: Pham Binh
- **时间**: 2026-12-16T16:42:07Z
- **提交信息**: [ROCm][Kernel] Tune the GatedDeltaNet Triton prefill kernels on gfx942 (#62909)

Signed-off-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: zobinHuang <zobin1999@gmail.com>
Co-authored-by: BoruiXu <valixbr@foxmail.com>
Co-authored-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [ce92dca](https://github.com/vllm-project/vllm/commit/ce92dca8aeb86bd2928fad4069f2f31879afe15b)

- **作者**: S.J. Lee
- **时间**: 2026-12-16T16:24:45Z
- **提交信息**: [Bugfix][Kernel] Skip spilling GDN prefill autotune configs that shrink the KV cache on a cold cache (#74616)

Signed-off-by: lesj0610 <lesj0610@gmail.com>

### [e619e29](https://github.com/vllm-project/vllm/commit/e619e29185daf75b3ceb5376ae5bf84088f650fa)

- **作者**: Carl Persson
- **时间**: 2026-12-16T16:05:55Z
- **提交信息**: [ROCm][DSv4.1] Warm up the MXFP4 indexer's MQA-logits launches at startup (#71572)

Signed-off-by: Carl Persson <carl.persson@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [b2e5c42](https://github.com/vllm-project/vllm/commit/b2e5c4203953332520d6e1a33c07e0d9af45ad47)

- **作者**: Pham Binh
- **时间**: 2026-12-16T15:32:52Z
- **提交信息**: [Bugfix][ROCm] MoE benchmarks: use the platform fp8 dtype in the quant config (#72285)

Signed-off-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: Pham Binh <194774975+phambinhfin@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7073e5d](https://github.com/vllm-project/vllm/commit/7073e5d3acdf6e73afadfe4544db7167cc8a8d99)

- **作者**: ovidiusm
- **时间**: 2026-12-16T15:24:41Z
- **提交信息**: [NIXL] Bump NIXL version to 1.6.0 (#73741)

Signed-off-by: Ovidiu Mara <ovidium@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Itay Alroy <ialroy@nvidia.com>

### [62ff14d](https://github.com/vllm-project/vllm/commit/62ff14d72015883b4718576dce9025cb34f6223a)

- **作者**: Wentao Ye
- **时间**: 2026-12-16T14:54:50Z
- **提交信息**: [Refactor] Refactor dupulicate functions (#74657)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5807f69](https://github.com/vllm-project/vllm/commit/5807f6957abfeab3efa868fea10a3a79c44d0bee)

- **作者**: Tony Lin
- **时间**: 2026-12-16T14:45:50Z
- **提交信息**: [Test] Fix RecoverSSM CUDA graph warmup stream ordering (#74953)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [53f60c9](https://github.com/vllm-project/vllm/commit/53f60c99ff11c67131922b8b091d66851dd76771)

- **作者**: Francesco Fusco
- **时间**: 2026-12-16T14:36:40Z
- **提交信息**: [Spec Decode] Add use_confidence_head to opt out of the confidence head (#73818)

Signed-off-by: Francesco Fusco <ffu@zurich.ibm.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [46630d5](https://github.com/vllm-project/vllm/commit/46630d51e95ea6ddbb3067e24d34ab8daf9214db)

- **作者**: Brandon Pelfrey
- **时间**: 2026-12-16T14:36:22Z
- **提交信息**: [Multimodal] Reserve PyNvVideoCodec decoder memory for its retained frame batches (#74714)

Signed-off-by: Brandon Pelfrey <bpelfrey@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e39054a](https://github.com/vllm-project/vllm/commit/e39054a1e868a5287f2d87cfe7ed9ddde51c474d)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-16T14:26:17Z
- **提交信息**: [Bugfix][EC] Fix keep-mode pause hang while a queued request holds a CPU entry (#74203)

Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4c75f11](https://github.com/vllm-project/vllm/commit/4c75f11c510a1980d2700400d7d57c9f0157e545)

- **作者**: Prateekshit Jaiswal
- **时间**: 2026-12-16T14:07:58Z
- **提交信息**: [Frontend] Replace `VLLM_SKIP_MODEL_NAME_VALIDATION` with `--skip-model-name-validation` (#71501)

Signed-off-by: Prateekshit Jaiswal <prateekshitjaiswal73@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4ff8aac](https://github.com/vllm-project/vllm/commit/4ff8aac1e93757c41acced0b0b8ad3967678718a)

- **作者**: Simon Danielsson
- **时间**: 2026-12-16T14:03:57Z
- **提交信息**: [ROCm] ShardQ in ROCM_AITER_MLA_SPARSE (#70230)

Signed-off-by: simondanielsson <simon.danielsson99@hotmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [15ebc12](https://github.com/vllm-project/vllm/commit/15ebc12932ba4d7fd69791030c3a43c7bb00fe0a)

- **作者**: Jee Jee Li
- **时间**: 2026-12-16T14:02:24Z
- **提交信息**: [Bugfix][LoRA] Reject load_inplace on generation requests (#74908)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Baiiiiiiiiii <2002paipai@gmail.com>

### [01d1981](https://github.com/vllm-project/vllm/commit/01d19815b15f6e5891b86877df4e1036ca571a1c)

- **作者**: efanzz
- **时间**: 2026-12-16T13:59:22Z
- **提交信息**: [Bugfix][Frontend] Preserve ec_transfer_params in non-streaming derender responses (#73802)

Signed-off-by: efanzz <129838721+jfffyy@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [85c6dc2](https://github.com/vllm-project/vllm/commit/85c6dc2c81f063129bac99a2e478ecaa86c7452e)

- **作者**: bzsuni
- **时间**: 2026-12-16T13:58:29Z
- **提交信息**: [Bugfix] Score explicit labels without requesting top-k logprobs (#74204)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>

### [f1d78f9](https://github.com/vllm-project/vllm/commit/f1d78f980dfdf314084b7ef23513a699abeb49be)

- **作者**: namgyu-yun
- **时间**: 2026-12-16T13:19:54Z
- **提交信息**: [Doc][Recipe] Ring-1T-FP8: replace removed use_inductor with backend (#64587)

Signed-off-by: namgyu-yun <namgyu.dev@gmail.com>

### [bc6586a](https://github.com/vllm-project/vllm/commit/bc6586a33a722fbd8f6cf0d4cfa9c0cc8ffe0a86)

- **作者**: Hank Han
- **时间**: 2026-12-16T13:18:57Z
- **提交信息**: [Bugfix][EC] Assign distinct ECMooncake control ports to PCP shards (#73439)

Signed-off-by: Hank Han <hanhan7630@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d67cdd8](https://github.com/vllm-project/vllm/commit/d67cdd868dafd778c2eec4b1462bec27a10a0a3e)

- **作者**: Wang, Chang
- **时间**: 2026-12-16T13:17:54Z
- **提交信息**: [Bugfix] Honor per-layer INC datatype and packing overrides (#63991)

Signed-off-by: changwangss <chang1.wang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [88223d5](https://github.com/vllm-project/vllm/commit/88223d5a470c053b7ab73b6cb1bfc619bb254ce8)

- **作者**: Ylean
- **时间**: 2026-12-16T13:16:34Z
- **提交信息**: [Bugfix][Multimodal] Hash video loader metadata for raw-frame items (#74474)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [a7d648a](https://github.com/vllm-project/vllm/commit/a7d648a66e947ec7354590cba4271c6d65525b4b)

- **作者**: Yijing Wang
- **时间**: 2026-12-16T13:15:45Z
- **提交信息**: [Bugfix][Scheduler] Preserve encoder budget refunds on preemption (#73393)

Signed-off-by: Yijing Wang <lodfrost@sjtu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [badb265](https://github.com/vllm-project/vllm/commit/badb265cf8ba634cfda5ffb848801488ce47fe67)

- **作者**: danielafrimi
- **时间**: 2026-12-16T12:35:51Z
- **提交信息**: [Bugfix][Nemotron Shortcut] Never return the split MoE finish's input (#74692)

Signed-off-by: Daniel Afrimi <dafrimi@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [40b893c](https://github.com/vllm-project/vllm/commit/40b893c314a9e60fc06a5d6e0e1d1b35a8ddfef7)

- **作者**: Bugen Zhao
- **时间**: 2026-12-16T12:33:58Z
- **提交信息**: [Bugfix][Rust Frontend] Report raw token bytes in chat logprobs (#74579)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [5059872](https://github.com/vllm-project/vllm/commit/505987227434e651524b30ef86b74a97517f5622)

- **作者**: Bugen Zhao
- **时间**: 2026-12-16T12:33:57Z
- **提交信息**: [Bugfix][Rust Frontend] Decode logprob tokens on the chosen history (#74286)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: MarinaMackay <2428877264@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [ce3cdf2](https://github.com/vllm-project/vllm/commit/ce3cdf2630d92400b5bffcd3000b59683b26790e)

- **作者**: Bugen Zhao
- **时间**: 2026-12-16T12:33:57Z
- **提交信息**: [Bugfix][Rust Frontend] Release each character a straddling token completes (#74285)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [39507ff](https://github.com/vllm-project/vllm/commit/39507ffb479aedcf22969054ac34ab4a63722d37)

- **作者**: camianunez
- **时间**: 2026-12-16T11:59:08Z
- **提交信息**: [Test] Support single-GPU hosts in KV offload and EC tiering tests (#74560)

Signed-off-by: camianunez <cami45713@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2bb0055](https://github.com/vllm-project/vllm/commit/2bb0055ea8eb580baa5d77daab5cf565b9c191c7)

- **作者**: Varun Sundar Rabindranath
- **时间**: 2026-12-16T11:20:13Z
- **提交信息**: [TieriedOffloading][FS] : Cleanup - Consolidate state   (#73467)

Signed-off-by: Varun Sundar Rabindranath <vsundarr@redhat.com>

### [4461e0b](https://github.com/vllm-project/vllm/commit/4461e0bf156817229b6ac5559b7b43a23c2c1bc0)

- **作者**: Ifta khairul Alam Adil
- **时间**: 2026-12-16T11:01:28Z
- **提交信息**: [Bugfix][Kimi-K3] Keep dynamic tools declared on system messages (#74088)

Signed-off-by: ikaadil <ikaadil007@gmail.com>

### [9e87a1f](https://github.com/vllm-project/vllm/commit/9e87a1f623be24a43fddc17b9387437f324cfd49)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-16T10:50:17Z
- **提交信息**: [Security] Bound synchronous media redirect reads (#71563)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [f16fc98](https://github.com/vllm-project/vllm/commit/f16fc986d9b34942cb6d2b6a019f1a25bdbd9f91)

- **作者**: Isotr0py
- **时间**: 2026-12-16T10:17:48Z
- **提交信息**: [2/N][Fast Start][Perf] Overlap model share weight loading with profiling and CUDA graph capture (#74149)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [de5288c](https://github.com/vllm-project/vllm/commit/de5288c690f70872de0bf3be58e6498661351c51)

- **作者**: stefankoncarevic
- **时间**: 2026-12-16T09:31:31Z
- **提交信息**: [Bugfix][CI] Give the MNNVL reduce-scatter test fixtures the symm_mem_group attribute (#74912)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [366fffe](https://github.com/vllm-project/vllm/commit/366fffe9d733d4084c90978402617babf7ebb39c)

- **作者**: Jungjun Hur
- **时间**: 2026-12-16T09:30:10Z
- **提交信息**: [Bugfix][Qwen4Exp][LoRA] Guard fused hc_down_silu path against LoRA-wrapped linear (#71918)

Signed-off-by: jjhur <soss3264@gmail.com>

### [49eeb3f](https://github.com/vllm-project/vllm/commit/49eeb3fb418fe81c378442f588d8cbe75135032d)

- **作者**: Paweł Mańczak
- **时间**: 2026-12-16T09:26:02Z
- **提交信息**: [Bugfix][XPU][MoE] Fix missing GROUP_SIZE_M and re-tune Intel Arc Pro B60/B70 fused-MoE configs (#73080)

Signed-off-by: pmanczak <pawel.manczak@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [902cecd](https://github.com/vllm-project/vllm/commit/902cecd52c206b7d4bc4d1ba7d96f5e8d060ac2d)

- **作者**: Bugen Zhao
- **时间**: 2026-12-16T09:23:16Z
- **提交信息**: [Rust Frontend] Export `vllm:mm_cache_queries` and `vllm:mm_cache_hits` (#74264)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d312d2c](https://github.com/vllm-project/vllm/commit/d312d2c351fffd3a9bf7f1869a95f5c3bae23198)

- **作者**: Or Ozeri
- **时间**: 2026-12-16T09:22:56Z
- **提交信息**: [KV Offload] Refresh deferred P2P lookups off the scheduler step (#74382)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [942b680](https://github.com/vllm-project/vllm/commit/942b680fdf2f4660af6e6d282534e6049aadf661)

- **作者**: Bugen Zhao
- **时间**: 2026-12-16T09:22:28Z
- **提交信息**: [Rust Frontend] Export `vllm:kv_offload_hint_actions` (#74263)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7918d71](https://github.com/vllm-project/vllm/commit/7918d71537db240db5d006b74778d4b58eaf9725)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-16T08:55:15Z
- **提交信息**: [Core] Remove evict_first and reuse BlockPool.deprioritize_blocks (#74537)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>

### [f0e05ad](https://github.com/vllm-project/vllm/commit/f0e05adc6fa359643ebf0be040ee7958447804da)

- **作者**: lazymio
- **时间**: 2026-12-16T08:52:53Z
- **提交信息**: [Model][DSv4.1] Restore the stock path on SM90 (#74658)

Signed-off-by: lazymio <mio@lazym.io>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e6722ee](https://github.com/vllm-project/vllm/commit/e6722ee298fe73ea2328737dc92056d0c9112480)

- **作者**: Hexiang Wang
- **时间**: 2026-12-16T08:38:54Z
- **提交信息**: [Recipe][ROCm] DeepSeek-V4.1-Flash: MI355X AgentX presets on the main nightly (InferenceX #5603) (#74797)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [2920db4](https://github.com/vllm-project/vllm/commit/2920db497a7a918bab8e3896547c9371e176ccf4)

- **作者**: EZ
- **时间**: 2026-12-16T08:32:27Z
- **提交信息**: [MM] Support mm_device_do_normalize for DeepSeek-VL2 (#72717)

Signed-off-by: E6B3BD <2677652756@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [96ef87f](https://github.com/vllm-project/vllm/commit/96ef87facbcee83b8f4699f6f52e9298ceb06cdb)

- **作者**: BBAAAWWWEEK
- **时间**: 2026-12-16T08:20:24Z
- **提交信息**: [Bugfix][EC] Preserve republished filesystem entries after a read miss (#74540)

Signed-off-by: BBAAAWWWEEK <247950653+BBAAAWWWEEK@users.noreply.github.com>
Co-authored-by: BBAAAWWWEEK <247950653+BBAAAWWWEEK@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8bbca5e](https://github.com/vllm-project/vllm/commit/8bbca5e11191454609db31314878ebbd1bf6c61f)

- **作者**: LeiYang
- **时间**: 2026-12-16T07:44:39Z
- **提交信息**: [MM] Support mm_device_do_normalize for Step-VL family (#73383)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1735c38](https://github.com/vllm-project/vllm/commit/1735c38a4deec609eecf6b2609f72340ce7124ce)

- **作者**: Dylan
- **时间**: 2026-12-16T07:42:00Z
- **提交信息**: [Rust Frontend][gRPC] Wrap SubscribeKvEvents batches in a response message (#74864)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [677bc80](https://github.com/vllm-project/vllm/commit/677bc807557bcaebfa5cc79fae8e1456c5239ab1)

- **作者**: Tony Lin
- **时间**: 2026-12-16T07:35:57Z
- **提交信息**: [CI][XPU] Spawn the CUDA Event shim test process (#73560)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2fdeb25](https://github.com/vllm-project/vllm/commit/2fdeb2533b240bfac6883b5a5efd3d5024e9acd8)

- **作者**: Tony Lin
- **时间**: 2026-12-16T07:35:13Z
- **提交信息**: [CI][XPU] Run EC filesystem tiering with Qwen3-VL-2B (#74265)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b304f64](https://github.com/vllm-project/vllm/commit/b304f64bc40c85c80dae085e88bdf59812607346)

- **作者**: Yicong Wang
- **时间**: 2026-12-16T07:33:35Z
- **提交信息**: [Feature][DSv4.1] Enable PCP with Mooncake P/D on CUDA (#74478)

Signed-off-by: wangyicong <wangyicong@bytedance.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [76c4596](https://github.com/vllm-project/vllm/commit/76c4596a267d87716a17a04f8cdfcf1e1dd80f5a)

- **作者**: Fangzhou Ai
- **时间**: 2026-12-16T07:23:41Z
- **提交信息**: [ROCm][Ergo] amd_kernels routes for the Ergo TP8/EP8 serving path (draft) (#74450)

Signed-off-by: Fangzhou Ai <fangzhou.ai@amd.com>
Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Matthew Wong <Matthew.Wong2@amd.com>

### [d1fcf9b](https://github.com/vllm-project/vllm/commit/d1fcf9bb7ccf6289841e5856cba50f2de4961b25)

- **作者**: Shanshan Shen
- **时间**: 2026-12-16T07:10:50Z
- **提交信息**: [Perf][EPLB] Build the EPLB group's device communicator only for the pynccl EPLB communicator (#74259)

### [735ca33](https://github.com/vllm-project/vllm/commit/735ca337713ca8ba88cf8652590dd0e092fd15be)

- **作者**: Uki1206
- **时间**: 2026-12-16T07:07:07Z
- **提交信息**: [Bugfix][KV Offload] Allow sparse Mamba decode checkpoint offload with speculative decoding (#74672)

Signed-off-by: ikun1206 <1766045640@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9440e27](https://github.com/vllm-project/vllm/commit/9440e27bcb0f3c9327e98c16baf53f289f0eb80d)

- **作者**: Chipmunk
- **时间**: 2026-12-16T06:55:17Z
- **提交信息**: [Bugfix][KV Offload] Prevent cache reuse across KV cache layouts (#55907)

Signed-off-by: Chipmunk <101038159+CHIPMUNK-T0T@users.noreply.github.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [19cbdaf](https://github.com/vllm-project/vllm/commit/19cbdaf052c7c0942e9f426b8eeba3b3bd0f0cc9)

- **作者**: lkhun9311
- **时间**: 2026-12-16T06:52:13Z
- **提交信息**: [Perf][Quantization] Skip GPTQ MoE layout copies before Marlin repack (#68819)

Signed-off-by: lkhun9311 <96328441+lkhun9311@users.noreply.github.com>
Signed-off-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [7265b44](https://github.com/vllm-project/vllm/commit/7265b4434549666ee776a16d9de303edc47cee74)

- **作者**: Martin Hickey
- **时间**: 2026-12-16T06:52:09Z
- **提交信息**: [Rust Frontend] Test how GrpcLlm maps worker errors to HTTP (#72499)

Signed-off-by: Martin Hickey <martin.hickey@ie.ibm.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>

### [6cf3898](https://github.com/vllm-project/vllm/commit/6cf3898dfe257df41eac062f0aaa0a7ffb350c29)

- **作者**: Tim002
- **时间**: 2026-12-16T06:51:24Z
- **提交信息**: [Perf][Qwen4Exp] Enable Blackwell FP8 QSA sparse attention and tune Split-K on SM121 (#74416)

Signed-off-by: TimRen01 <HolaTim@hotmail.com>

### [b922cd8](https://github.com/vllm-project/vllm/commit/b922cd8e6f04f12cbcfb98d45bf2ba5bf9e7e9e7)

- **作者**: Shanshan Shen
- **时间**: 2026-12-16T06:34:04Z
- **提交信息**: [Perf][EPLB] Add an lpt-2d policy: decode/prefill two-objective placement with incremental moves (#74254)

### [d3ae03f](https://github.com/vllm-project/vllm/commit/d3ae03fa6a514d1115ec93f0910528bdd413a633)

- **作者**: Scout Wu
- **时间**: 2026-12-16T06:11:15Z
- **提交信息**: [Rust Frontend][Perf] Decode byte-level tokens from a per-ID byte table (#71766)

Signed-off-by: Scout Wu <100024009+Exusiai101@users.noreply.github.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [31db555](https://github.com/vllm-project/vllm/commit/31db5557f4be68c90f743c277fe57b7319cbf883)

- **作者**: Scout Wu
- **时间**: 2026-12-16T06:10:34Z
- **提交信息**: [Rust Frontend][Perf] Pass a single choice's chunk stream through unmerged (#74520)

Signed-off-by: Scout Wu <100024009+Exusiai101@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [5a6706e](https://github.com/vllm-project/vllm/commit/5a6706eb7264f6906bc32e39863abf7625d59605)

- **作者**: Xin He
- **时间**: 2026-12-16T05:52:14Z
- **提交信息**: [fix] fix GLM5Next KV-scale name remapping for checkpoint compatibility (#68855)

Signed-off-by: Xin He <xin3.he@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7cf7f0a](https://github.com/vllm-project/vllm/commit/7cf7f0a2a1f69451ca86ac9237c25911e26156c2)

- **作者**: Dylan
- **时间**: 2026-12-16T05:47:54Z
- **提交信息**: [Rust Frontend] Send data_parallel_rank from GrpcLlm as gRPC metadata (#74667)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a5f630a](https://github.com/vllm-project/vllm/commit/a5f630aad68edefed6a7dce97082cf7482e5bda8)

- **作者**: Pablo Fernandez
- **时间**: 2026-12-16T05:47:01Z
- **提交信息**: [Rust Frontend] Forward extra_args over gRPC (#71961)

Signed-off-by: Pablo Fernandez <pablo@pablofernandez.tech>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [33717ad](https://github.com/vllm-project/vllm/commit/33717ad8b784b4c4805eae0804d33dffc747158f)

- **作者**: David Cheung
- **时间**: 2026-12-16T05:35:20Z
- **提交信息**: [Recipe] Ergo: add GB300 AgentX TP8/EP8 c1 and Dynamo PD presets (#74768)

Signed-off-by: David Cheung <d7cheung@gmail.com>
Co-authored-by: Antigravity <noreply@google.com>

### [74f2756](https://github.com/vllm-project/vllm/commit/74f2756f9af5b458824c8ae74a26788688943b7d)

- **作者**: liuzhenwei
- **时间**: 2026-12-16T05:29:13Z
- **提交信息**: [CI] Increase default VLLM_IMAGE_FETCH_TIMEOUT for offline examples (#74438)

Signed-off-by: zhenwei-intel <zhenwei.liu@intel.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [84edfd7](https://github.com/vllm-project/vllm/commit/84edfd786b88221a6c8f5cbb52812c4672a6a5ed)

- **作者**: Ifta khairul Alam Adil
- **时间**: 2026-12-16T05:25:17Z
- **提交信息**: [Bugfix][Kimi-K3] Drop None fields from tools before the checkpoint encoder (#74089)

Signed-off-by: ikaadil <ikaadil007@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Chauncey <chaunceyjiang@gmail.com>

### [88919db](https://github.com/vllm-project/vllm/commit/88919db139198f34c43fc858ae1753e0b3b256a6)

- **作者**: Dylan
- **时间**: 2026-12-16T05:17:22Z
- **提交信息**: [Rust Frontend] Drop file_serial locks from HF-backed tests (#74521)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b66b8ef](https://github.com/vllm-project/vllm/commit/b66b8efad5f0020a9df0249ab1fff420c6dfc2a9)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-16T04:09:20Z
- **提交信息**: [Security] Handle invalid strftime formats in Rust chat templates (#69270)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [23144e1](https://github.com/vllm-project/vllm/commit/23144e1165af1f7bf2b4c3f7ba39ebc402d0100a)

- **作者**: zhangxin.zzzzz
- **时间**: 2026-12-16T04:03:05Z
- **提交信息**: [Perf][Attention] Use native small-head FlashMLA on H20, H100 and H200 (#72393)

Signed-off-by: zhangxin.zzzzz <115389973+zhangxin81@users.noreply.github.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>

### [eb3d405](https://github.com/vllm-project/vllm/commit/eb3d405e0683d98d8676c427de227873943afad6)

- **作者**: Hao Wang
- **时间**: 2026-12-16T03:54:46Z
- **提交信息**: [Bugfix][Kimi K3] Allocate all 12 mbarrier slots in warp-specialized KDA (#74769)

Signed-off-by: Hao Wang <haowan@nvidia.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [b85b9a3](https://github.com/vllm-project/vllm/commit/b85b9a354f10fc43287152a924befa03cb1fd180)

- **作者**: Simon Danielsson
- **时间**: 2026-12-16T03:09:23Z
- **提交信息**: [ROCm][Test] Cleanup and rename local argmax test (#71978)

Signed-off-by: simondanielsson <simon.danielsson99@hotmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [56fd4fe](https://github.com/vllm-project/vllm/commit/56fd4fe27ba2c5f14df354b9c731fc9978b4fc00)

- **作者**: Ylean
- **时间**: 2026-12-16T02:45:21Z
- **提交信息**: [Bugfix][Multimodal] Keep the video loader's fps when the processor does not resample (#74611)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e871157](https://github.com/vllm-project/vllm/commit/e871157ce04b2c15276c12f5678fc910ed8fdfe2)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-16T02:44:29Z
- **提交信息**: [Test] Reduce GPU memory pressure in FlexAttention and MXFP4 MoE tests (#74633)

Signed-off-by: khluu <khluu000@gmail.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [702659c](https://github.com/vllm-project/vllm/commit/702659c9617aef2118d64fee485463db32361b70)

- **作者**: Tony Lin
- **时间**: 2026-12-16T02:25:02Z
- **提交信息**: [CI][XPU] Fix device selection in greedy watermark rejection test (#74765)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [741eb6c](https://github.com/vllm-project/vllm/commit/741eb6ca3ffcd9747047eff13b232d8f6cf534ec)

- **作者**: Shern Shiou Tan
- **时间**: 2026-12-16T02:13:26Z
- **提交信息**: [watermarking] Add DFlash2 support to dual-key gumbel-max watermarking (#68688)

Signed-off-by: Shern Shiou Tan <shernshiou@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: simon-veitner-redhat <298638342+simon-veitner-redhat@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: simon-veitner-redhat <sveitner@redhat.com>
Co-authored-by: Lucas Wilkinson <LucasWilkinson@users.noreply.github.com>

### [2dfd091](https://github.com/vllm-project/vllm/commit/2dfd091369ec1269de37ebe340b2e09888296859)

- **作者**: Isotr0py
- **时间**: 2026-12-16T01:56:15Z
- **提交信息**: [Performance][Multimodal] Fuse Triton kernel for `InterpolatedPosEmbedCache` and cleanup  (#70768)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <antigravity@google.com>

### [a1683c8](https://github.com/vllm-project/vllm/commit/a1683c88cb8e8cc9b7746c72c15c85654ca6b2bd)

- **作者**: Isotr0py
- **时间**: 2026-12-16T01:56:12Z
- **提交信息**: [Bugfix][Multimodal] Fix GLM-5.3 incorrect video token budgets for encoder cache profiling (#74551)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c1429b8](https://github.com/vllm-project/vllm/commit/c1429b883edf633e8ef14ae1a6cf5c9e0e56b0f6)

- **作者**: Jee Jee Li
- **时间**: 2026-12-16T01:54:42Z
- **提交信息**: [LoRA][Model Loader] Reload LoRA-wrapped models by checkpoint names (#74234)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [e25b5ff](https://github.com/vllm-project/vllm/commit/e25b5ff17fe55e6085938cca59529b736ca0a07b)

- **作者**: wangxiyuan
- **时间**: 2026-12-16T01:47:43Z
- **提交信息**: [CI] Re-enable Ascend CI (#65633)

Signed-off-by: wangxiyuan <wangxiyuan1007@gmail.com>

### [822541b](https://github.com/vllm-project/vllm/commit/822541b737af7c7726d18a02ed17117faa1126b2)

- **作者**: Fangzhou Ai
- **时间**: 2026-12-16T01:17:17Z
- **提交信息**: [ROCm][Ergo] Mono decode megakernel for Ergo on ROCm (--monokernel; by Andy Luo, optimized by Matt Wong) (#74493)

Signed-off-by: Fangzhou Ai <fangzhou.ai@amd.com>
Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Andy Luo <andy.luo@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Matthew Wong <Matthew.Wong2@amd.com>

### [77a7e54](https://github.com/vllm-project/vllm/commit/77a7e5479aa41e0fb121d7df998af23459a9d755)

- **作者**: akshaver
- **时间**: 2026-12-16T01:08:17Z
- **提交信息**: [Dependency] Upgrade FlashInfer to 0.7.7 (#73425)

Signed-off-by: Adam Shaver <ashaver@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [e0dd887](https://github.com/vllm-project/vllm/commit/e0dd8876616070fd2408a10a98a0e5fe02953ae7)

- **作者**: 00CC
- **时间**: 2026-12-16T01:07:56Z
- **提交信息**: [ROCm] Enable Octave KV on gfx1150 (#72214)

Signed-off-by: tangzzycc <3081129260@qq.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5a88f15](https://github.com/vllm-project/vllm/commit/5a88f1559010fc4529cb187246e0f9a90c81bba2)

- **作者**: Dongha
- **时间**: 2026-12-16T01:01:09Z
- **提交信息**: [Attention][DCP] Add opt-in FlashInfer fused DCP A2A + LSE combine for MLA (#69006)

Signed-off-by: Dongha Yoon <dyoon@nvidia.com>
Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Qiu Chunshuo <chunshuoq@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [58aa791](https://github.com/vllm-project/vllm/commit/58aa791b50db83e43a760cffa51672d5b9fa55fa)

- **作者**: andyluo7
- **时间**: 2026-12-16T00:48:18Z
- **提交信息**: [DBO] All-reduce overlap with expert parallelism on one DP rank (#73156)

Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Gemini <noreply@google.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [578202e](https://github.com/vllm-project/vllm/commit/578202e8f07de1bd36d80a48c68dd68568ec3328)

- **作者**: Fangzhou Ai
- **时间**: 2026-12-16T00:23:49Z
- **提交信息**: [Recipe][ROCm] Ergo MI355X AgentX: amd_kernels routes + monokernel image (#74750)

Signed-off-by: Fangzhou Ai <fangzhou.ai@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7047e27](https://github.com/vllm-project/vllm/commit/7047e27a5e2827824501e8e26c2f363c3f0d79f6)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-16T00:18:33Z
- **提交信息**: [Bugfix][Parser] Record quotes as the argument scan's last character (#73813)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: Flora Feng <4florafeng@gmail.com>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-17
**监控日期**: 2026-12-16
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8419
- **最后更新**: 2026-12-17T01:56:15Z

## 提交统计

- **昨日提交总数**: 40
- **提交者数量**: 29
- **主要提交者**: Sheng GAO, Zhongyu Yang, Maithili Joshi

## AI分析总结

## vllm-omni 昨日提交分析（第 1/1 批，40 条）

### 1. 主要更新类型

- **功能新增/模型支持（约 15 条）**：新增 LongCat-AudioDiT2、ABot-World、LingBot-Video DMD 调度器、多图 FLUX.3、Per-request Ref2VA resize 等模型能力。
- **性能优化（约 12 条）**：Kernel 融合（QKV、SiLU、RoPE 批处理）、ACL Graph 捕获、MXFP8、Prefix Caching、图重放等。
- **硬件适配（约 6 条）**：Ascend NPU 是重点，包括 MiniCPM-o 融合、VDN-H3 混合注意力、MindIE-SD 路由、Atlas A3 性能刷新。
- **Bug 修复（约 7 条）**：KV 预留、广播 group 参数、codebook 对齐、LoRA 开关化等。
- **CI/测试/文档（约 6 条）**：ROCm 周测、超时调整、非优先用例迁移至 weekly、环境变量文档补充。

### 2. 关键变更点与项目方向的关系

项目定位是"**Easy, fast, cheap omni-modality model serving**"，这批提交高度吻合三条主线：

- **多模态广度**：语音（MiniCPM-o、Higgs Audio、CosyVoice3、Qwen3-TTS）、图像/视频（FLUX.3、HunyuanImage、MiniMax-H3、Vidu-S3、Stable Audio）持续扩面，体现"omni"愿景。
- **推理加速与成本**：大量 kernel 融合、图捕获、offload 缓存、prefix caching 直接服务"fast and cheap"。
- **硬件可移植性**：Ascend NPU 与 ROCm 双线并进，降低单一硬件依赖。

### 3. 对项目的影响和潜在意义

- **MiniMax-H3 成为近期重心**：十余条提交围绕其 VAE 融合、Ref2VA、Ulysses 测试、NPU 优化与文档，说明该模型是当前旗舰场景。
- **生产就绪度提升**：Talker kernel 预热、DLO 启动日志、KV 增长预留、超时上调等细节修复，显示项目正从功能堆叠转向**服务稳定性**。
- **推理成本下降**：DiT 权重自适应缓存、激活检查点跳过、广播参考视频留在 device 等减少内存与传输开销。

### 4. 值得关注的技术点

- **Mooncake 本地 GPU prefix caching**（#10491）：引入分布式 KV 复用生态，是核心架构级能力。
- **HunyuanImage AR decode 全 ACL Graph 捕获** + **FLUX.3 去噪图重放与在线 MXFP8**：代表"整图捕获 + 量化"的激进性能路线。
- **Vidu-S3 扩展 Mini Ulysses 至 8 卡并接入 VAE 并行**：多卡并行能力显著增强。
- **Diffusion MoE LoRA 改为 `--enable-moe-lora` 显式开启**：性能与稳定性权衡的产品化决策。
- **Hy-SimulMT 流式会话控制器与 PersonaPlex 字幕**：双工/流式前端体验补强。
- 多条提交由 **Claude/Cursor 等 AI 代理共同署名**，反映 AI 辅助开发已在该项目常态化。

### 5. 对项目发展的总体影响

这批提交表明 vllm-omni 正在三方向同时推进：**模型覆盖持续扩大**（音视频图像文全模态）、**推理链路深度优化**（kernel/图/量化/缓存层层叠加）、**多硬件平台落地**（Ascend、ROCm 与 NVIDIA 并行验证）。CI 策略上将非优先用例转 weekly、提高优先用例稳定性，说明项目规模增长后开始**精细化管理研发资源**。整体上，项目正从"能跑多模态"向"**在多种硬件上高效、稳定、低成本地服务多模态模型**"演进，与其 README 宣称的目标高度一致，长期有望成为 omni-modality serving 领域的事实标准基础设施。

## 详细提交记录

### [cbe49b2](https://github.com/vllm-project/vllm-omni/commit/cbe49b2dcf810bad4100fa66e560f95ea84b2a5d)

- **作者**: yezhi0312
- **时间**: 2026-12-16T23:59:24Z
- **提交信息**: [Hardware][Ascend] Fuse batched MiniCPM-o 4.5 MRv2 Talker K16 decode (#11711)

Signed-off-by: yezhi0312 <liuyue199903@icloud.com>
Signed-off-by: Yueqian Lin <linyueqian@outlook.com>
Co-authored-by: yezhi0312 <liuyue199903@icloud.com>
Co-authored-by: Yueqian Lin <linyueqian@outlook.com>

### [53c3c40](https://github.com/vllm-project/vllm-omni/commit/53c3c40b1575b59122ffaa7b645276b4b7ecbf79)

- **作者**: Maithili Joshi
- **时间**: 2026-12-16T20:39:30Z
- **提交信息**: [Frontend] Add the Hy-SimulMT streaming session controller (#11886)

Signed-off-by: maithilijoshi20 <97733343+maithilijoshi20@users.noreply.github.com>

### [e41c77b](https://github.com/vllm-project/vllm-omni/commit/e41c77be787140105031d3c9b34494a7a53247f1)

- **作者**: fangfangssj
- **时间**: 2026-12-16T20:29:50Z
- **提交信息**: [Hardware][Ascend] Support VDN-H3 hybrid attention on NPU (#12056)

Signed-off-by: qq_62078295 <1135470306@qq.com>
Signed-off-by: fangfangssj <99968055+fangfangssj@users.noreply.github.com>
Signed-off-by: fangfangssj <1135470306@qq.com>

### [ce6901b](https://github.com/vllm-project/vllm-omni/commit/ce6901b5a9cc07d130be2c989cec47e70b92d729)

- **作者**: lm10-arg
- **时间**: 2026-12-16T18:00:01Z
- **提交信息**: [CI/Build][ROCm] Run the Kandinsky 6 TI2VA smokes on MI300 weekly (#12228)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [b238947](https://github.com/vllm-project/vllm-omni/commit/b238947f164eefcd39aaf4ba12c624e2e0736f93)

- **作者**: lailoo
- **时间**: 2026-12-16T17:40:26Z
- **提交信息**: [Model] Add LongCat-AudioDiT2-AR-2.5B support on A3 (#12091)

Signed-off-by: damaozi <1811866786@qq.com>
Signed-off-by: lailoo <20536249+lailoo@users.noreply.github.com>
Co-authored-by: lailoo <20536249+lailoo@users.noreply.github.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [96f1191](https://github.com/vllm-project/vllm-omni/commit/96f11915b524ad21c8739ba90e6087cbc8ac9455)

- **作者**: EddieTzy
- **时间**: 2026-12-16T16:34:35Z
- **提交信息**: [Bugfix] Align delayed Higgs Audio v2 codebooks before streaming to Code2Wav (#12340)

Signed-off-by: 陶子粤 <1137898187@qq.com>

### [4eaa7d2](https://github.com/vllm-project/vllm-omni/commit/4eaa7d244cc5e4b0ad03f502e88e61fc44dc5025)

- **作者**: Ding Zuhao
- **时间**: 2026-12-16T15:53:25Z
- **提交信息**: [Model][MiniMax-H3] Keep broadcast reference videos on the device on non-zero DiT ranks (#10933)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Signed-off-by: Ding Zuhao <zuhao.ding@bitdeer.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [49b453d](https://github.com/vllm-project/vllm-omni/commit/49b453de91ae3ba966149bcc5c34db1977da0ebf)

- **作者**: Zhang Rui
- **时间**: 2026-12-16T15:39:34Z
- **提交信息**: [Model] Add adaptive DiT weight caching to MiniMax-H3 file-backed offload (#12407)

Signed-off-by: 2003ZhangR <287350313+2003ZhangR@users.noreply.github.com>
Co-authored-by: 2003ZhangR <287350313+2003ZhangR@users.noreply.github.com>

### [b9fcf68](https://github.com/vllm-project/vllm-omni/commit/b9fcf6834bd478147e7f27dc0ed8e36d56486fab)

- **作者**: DarkMatter
- **时间**: 2026-12-16T14:46:23Z
- **提交信息**: [Doc][NPU] Refresh the Atlas 800I A3 performance for MiniMax-H3 (#11791)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>
Signed-off-by: Weiming Liao <fayespica@outlook.com>
Co-authored-by: Weiming Liao <fayespica@outlook.com>

### [87aadef](https://github.com/vllm-project/vllm-omni/commit/87aadefd32fd7de846d23d03341256ab92c23296)

- **作者**: Rahul Steiger
- **时间**: 2026-12-16T14:23:44Z
- **提交信息**: [Model] Fuse Cosmos3 QKV projections with scale-aware loading (#11558)

Signed-off-by: Rahul Steiger <278916832+rahul-steiger-nv@users.noreply.github.com>
Signed-off-by: Rahul Heinrich Steiger <rsteiger@nvidia.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Rahul Steiger <278916832+rahul-steiger-nv@users.noreply.github.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1cf3236](https://github.com/vllm-project/vllm-omni/commit/1cf3236a6728268fbe16de830b17f4eee8a8f723)

- **作者**: schopde-nvidia
- **时间**: 2026-12-16T13:47:50Z
- **提交信息**: [Model] Add FLUX.3 denoising graph replay (#12209)

Signed-off-by: schopde-nvidia <schopde@nvidia.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e13c46e](https://github.com/vllm-project/vllm-omni/commit/e13c46e5f8f5a1c22927a04556e4264e1caff6e4)

- **作者**: zzh
- **时间**: 2026-12-16T13:29:39Z
- **提交信息**: [Bugfix] Make diffusion MoE LoRA opt-in via --enable-moe-lora (#10920)

Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>
Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Signed-off-by: Zhiheng Zhang <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: zzh <BLANKETusers@users.noreply.github.com>

### [1a96ced](https://github.com/vllm-project/vllm-omni/commit/1a96cedfd9cff77843e825fa0827c7d71c7612f6)

- **作者**: chenyining03
- **时间**: 2026-12-16T13:04:40Z
- **提交信息**: [Hardware][Ascend] Route FastH3 Ref2VA VSA through MindIE SD (#11859)

Signed-off-by: ccbethebest <948906969@qq.com>
Signed-off-by: Yg <948906969@qq.com>

### [e4ee532](https://github.com/vllm-project/vllm-omni/commit/e4ee532f06c5ab6b8938a20d6e56af993c945aa3)

- **作者**: y-null
- **时间**: 2026-12-16T12:00:05Z
- **提交信息**: [Perf][MiniCPM-o] Tune CUDA Turn scheduling and consolidate Seed-TTS Nightly coverage (#12305)

Signed-off-by: y-null <y-null@users.noreply.github.com>
Co-authored-by: y-null <y-null@users.noreply.github.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [eda43c0](https://github.com/vllm-project/vllm-omni/commit/eda43c0bdbb12ea562d399e6c113f176a86851a0)

- **作者**: amy-why-3459
- **时间**: 2026-12-16T11:52:16Z
- **提交信息**: [Model] Bound MiniCPM-o 4.5 duplex silence lookahead and roll back unplayed tail KV on interruption (#12023)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [64e581c](https://github.com/vllm-project/vllm-omni/commit/64e581c0f75912b270c0dccb2d76c71574c1d59e)

- **作者**: Rahul Steiger
- **时间**: 2026-12-16T11:47:58Z
- **提交信息**: [Test] Initialize RoPE frequencies in MiniMax H3 Ulysses strategy parity test (#12383)

Signed-off-by: Rahul Heinrich Steiger <rsteiger@nvidia.com>

### [fc9f0d9](https://github.com/vllm-project/vllm-omni/commit/fc9f0d95aa42b688a19d2fceffe1168410cc1d91)

- **作者**: psv666
- **时间**: 2026-12-16T11:26:44Z
- **提交信息**: [Bugfix] Warm the Talker settled-frame kernel before serving (#12411)

Signed-off-by: psv666 <2693925048@qq.com>

### [fbdea37](https://github.com/vllm-project/vllm-omni/commit/fbdea372e3405e74d3b60548e7cd3f571c0d7b72)

- **作者**: Dong1017
- **时间**: 2026-12-16T11:18:35Z
- **提交信息**: [Core] Log DLO startup phases and ring packing progress (#11745)

Signed-off-by: GUOGUO <xwdong1998@163.com>
Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [5413505](https://github.com/vllm-project/vllm-omni/commit/5413505b71a2d1a18d05f03b999f92d7a92b04d3)

- **作者**: wangyu
- **时间**: 2026-12-16T10:34:11Z
- **提交信息**: [CI/Build] Move remaining non-priority Ready/Merge cases to weekly (#12245)

Signed-off-by: wangyu <410167048@qq.com>

### [ecd1858](https://github.com/vllm-project/vllm-omni/commit/ecd1858ffc52e41e354b978da60d52da1ad5fcbd)

- **作者**: EddieTzy
- **时间**: 2026-12-16T10:31:41Z
- **提交信息**: [Model] Skip activation checkpointing during Stable Audio 3 inference (#11544)

Signed-off-by: 陶子粤 <1137898187@qq.com>

### [2a12bbe](https://github.com/vllm-project/vllm-omni/commit/2a12bbe29e7c6f5145b722b50e72a8fe8795e5b2)

- **作者**: Tianzhu
- **时间**: 2026-12-16T10:05:33Z
- **提交信息**: [Perf][Vidu-S3] Extend Mini Ulysses to 8 GPUs and wire VAE parallelism (#12230)

Signed-off-by: wtz2333 <2955110911@qq.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9649e82](https://github.com/vllm-project/vllm-omni/commit/9649e82e8c5fa4b5ab5d8b6a940609c8d7b55280)

- **作者**: schopde-nvidia
- **时间**: 2026-12-16T09:50:09Z
- **提交信息**: [Model] Enable online MXFP8 for FLUX.3 (#12145)

Signed-off-by: schopde-nvidia <schopde@nvidia.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9bc74fa](https://github.com/vllm-project/vllm-omni/commit/9bc74fa7cefc9906f60e7393319a6841ce3105c3)

- **作者**: Sheng GAO
- **时间**: 2026-12-16T09:37:49Z
- **提交信息**: [CI/Build] Raise the MiniMax-H3-Image A3 init timeout to 2400s (#12412)

Signed-off-by: Sheng GAO <sheng.gao.dev@gmail.com>

### [a45ad6a](https://github.com/vllm-project/vllm-omni/commit/a45ad6af96b1f99d05311bb118de1b68eb91d0fa)

- **作者**: Zhenqiang Xu
- **时间**: 2026-12-16T09:36:52Z
- **提交信息**: [Model] Support per-request MiniMax-H3 Ref2VA image resize modes (#12405)

Signed-off-by: zqxu <xuzhenqiang3@huawei.com>
Co-authored-by: zqxu <xuzhenqiang3@huawei.com>

### [367dd1f](https://github.com/vllm-project/vllm-omni/commit/367dd1f2ad82220b9eb8a943e818485ed384dc9d)

- **作者**: tx-queyu
- **时间**: 2026-12-16T08:27:28Z
- **提交信息**: [Bugfix] Honor group arguments in diffusion broadcasts (#11253)

Signed-off-by: tx-queyu <306678132+tx-queyu@users.noreply.github.com>
Co-authored-by: tx-queyu <306678132+tx-queyu@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [71859a2](https://github.com/vllm-project/vllm-omni/commit/71859a242205ca64a85f894be8c78d68c7858904)

- **作者**: EddieTzy
- **时间**: 2026-12-16T08:26:36Z
- **提交信息**: [Model] Reuse Higgs Audio v2 routing indices across decoder layers (#12335)

Signed-off-by: 陶子粤 <1137898187@qq.com>

### [f9f4020](https://github.com/vllm-project/vllm-omni/commit/f9f402038c9eb0f029c32c3457cb78921bac214a)

- **作者**: NATURE
- **时间**: 2026-12-16T07:26:00Z
- **提交信息**: [Frontend][Duplex] Add PersonaPlex WebUI assistant captions (#8761)

Signed-off-by: natureofnature <wzliu@connect.hku.hk>

### [697f16c](https://github.com/vllm-project/vllm-omni/commit/697f16cd3f7ab0a58920b0d353ed70b6c4d03cf7)

- **作者**: EddieTzy
- **时间**: 2026-12-16T06:58:46Z
- **提交信息**: [Model] Enable optional BF16 attention fusion for CosyVoice3 TensorRT flow estimator (#12349)

Signed-off-by: 陶子粤 <1137898187@qq.com>

### [608da02](https://github.com/vllm-project/vllm-omni/commit/608da02ed0ddb6d28fb640fd4603034b8751bb87)

- **作者**: Ziang Tang
- **时间**: 2026-12-16T06:38:18Z
- **提交信息**: [Core] Support local GPU prefix caching with Mooncake (#10491)

Signed-off-by: Ziang Tang <ztang2370@gmail.com>
Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: psv666 <2693925048@qq.com>

### [608aa16](https://github.com/vllm-project/vllm-omni/commit/608aa16ffea57ecafd71a9081cc95a5643bcd4b2)

- **作者**: psv666
- **时间**: 2026-12-16T06:19:35Z
- **提交信息**: [Bugfix][Core] Reserve KV growth when admitting requests on stages that cannot replay preemption (#12365)

Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: Hang Zhengyang <hang.zhengyang1010@gmail.com>

### [84933ea](https://github.com/vllm-project/vllm-omni/commit/84933ea181a57d973236e60a5d96236893164d6c)

- **作者**: Lingwei1943
- **时间**: 2026-12-16T03:48:36Z
- **提交信息**: [Docs] add sizing guidance to the INITIAL_BURST env row (#11057)

Signed-off-by: Lingwei1943 <lingwei1943@users.noreply.github.com>
Co-authored-by: Lingwei1943 <lingwei1943@users.noreply.github.com>

### [da387ad](https://github.com/vllm-project/vllm-omni/commit/da387adca08cf70ec1422bbae23d8f625d59d50b)

- **作者**: zzh
- **时间**: 2026-12-16T02:52:00Z
- **提交信息**: [Perf] Batch packed Q/K rotary work in HunyuanImage-3.0 AR (#11309)

Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [cca2a92](https://github.com/vllm-project/vllm-omni/commit/cca2a9287b2bf361f48c8557c2009d702e7b95ab)

- **作者**: zzh
- **时间**: 2026-12-16T02:48:54Z
- **提交信息**: [Perf] Capture the HunyuanImage AR decode step as a full ACL graph (#11390)

Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>
Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Signed-off-by: Zhiheng Zhang <67720593+BLANKETusers@users.noreply.github.com>
Signed-off-by: BLANKETusers <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: zzh <BLANKETusers@users.noreply.github.com>

### [96ad5cc](https://github.com/vllm-project/vllm-omni/commit/96ad5cc8969db2bc11b12a170f605fb7e75ca773)

- **作者**: Zhenqiang Xu
- **时间**: 2026-12-16T02:43:02Z
- **提交信息**: [Hardware][Ascend] Use MindIE-SD indexed modulation for MiniMax-H3 (#10263)

Signed-off-by: zqxu <xuzhenqiang3@huawei.com>
Signed-off-by: Zhenqiang Xu <56525831+De-cs@users.noreply.github.com>
Co-authored-by: zqxu <xuzhenqiang3@huawei.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [ed05bce](https://github.com/vllm-project/vllm-omni/commit/ed05bce809565d7db8b2caa1046aa425f8fdaf0c)

- **作者**: Inesh Reddy Chappidi
- **时间**: 2026-12-16T02:35:43Z
- **提交信息**: [CI/Build] Escalate ASR check in OmniVoice English instruction test (#9541)

Signed-off-by: Inesh Reddy <ineshreddy249@gmail.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [21b1ecc](https://github.com/vllm-project/vllm-omni/commit/21b1ecc0826c3927f5376ab62a9a0863d0c44fa0)

- **作者**: Aiminer
- **时间**: 2026-12-16T02:07:23Z
- **提交信息**: [Hardware][Ascend] Enable and validate ABot-World 0.5 Iris-5B on Ascend NPU (#11335)

Signed-off-by: pop-aiminer <134584385+pop-aiminer@users.noreply.github.com>

### [1d834e8](https://github.com/vllm-project/vllm-omni/commit/1d834e8e961039e82dd6725aaa022c1c71afdb6b)

- **作者**: Weiming Liao
- **时间**: 2026-12-16T02:00:34Z
- **提交信息**: [CI/Build] Add Qwen3-TTS Base single-card C1 benchmarks (#11778)

Signed-off-by: Weiming Liao <liaowm5@gmail.com>

### [d007164](https://github.com/vllm-project/vllm-omni/commit/d007164157decf032319731bea18c24991f127ed)

- **作者**: Zhongyu Yang
- **时间**: 2026-12-16T01:29:39Z
- **提交信息**: [Model][LingBot] Add the DMD student scheduler for LingBot-Video dense checkpoints (#11296)

Signed-off-by: yangzhongyu <yangzhongyu@modelbest.cn>
Co-authored-by: yangzhongyu <yangzhongyu@modelbest.cn>

### [b4a42f6](https://github.com/vllm-project/vllm-omni/commit/b4a42f6fe25081b508871d49714bf8f8bb5fe4e8)

- **作者**: Ding Zuhao
- **时间**: 2026-12-16T00:21:22Z
- **提交信息**: [Kernel][MiniMax-H3] Fuse the video VAE encoder's SiLU, layout and causal padding on SM90 (#10932)

Signed-off-by: Ding Zuhao <e1583181@u.nus.edu>
Signed-off-by: Ding Zuhao <zuhao.ding@bitdeer.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>

### [729e74a](https://github.com/vllm-project/vllm-omni/commit/729e74abe849ac8b422b91ee504fa46216bc54cd)

- **作者**: schopde-nvidia
- **时间**: 2026-12-16T00:05:09Z
- **提交信息**: [Model] Support multiple FLUX.3 images per prompt (#12150)

Signed-off-by: schopde-nvidia <schopde@nvidia.com>
Signed-off-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

---
