# GitHub Stars 合并报告 - 2026-12-29

**合并日期**: 2026-12-30
**监控日期**: 2026-12-29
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


**报告日期**: 2026-12-30
**监控日期**: 2026-12-29
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2361
- **最后更新**: 2026-12-29T12:08:56Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 6
- **主要提交者**: cheehook, Zhu Zhenhua, mokeke

## AI分析总结

# VeOmni 昨日提交分析

## 1. 主要更新类型

- **Bug 修复**（占主导）：构建/CI 脚本、Blackwell 确定性、XPU 段错误、LoRA 配置路径校验、Ascend RMSNorm 混合精度
- **性能优化**：Ascend MiniMax attention 中 KV 分组批量折叠、Gemma 4 tanh-GELU MoE 算子融合
- **基础设施/重构**：构建与 lint 脚本修复、CI 稳定性改进

## 2. 关键变更点与项目方向的关系

- **多硬件后端适配持续深化**：涉及 Ascend、XPU（Intel GPU）、NVIDIA Blackwell 三类硬件，直接服务于 VeOmni「跨模态/跨平台分布式训练」的核心目标。
- **算子层优化推进**：KV 分组折叠与 MoE 算子融合属于性能调优，呼应 README 中「Model-Centric Distributed Recipe Zoo」的高性能训练愿景。
- **工程健壮性提升**：修复构建脚本、CI 段错误、LoRA 路径校验，降低开发与持续集成的摩擦。

## 3. 对项目的影响和潜在意义

- **更稳定的多平台支持**：Blackwell 确定性 FLA 要求和 XPU 段错误修复减少了特定硬件上的训练不确定性与崩溃风险，对大模型训练的可复现性至关重要。
- **LoRA 安全性增强**：写入前校验 adapter config 路径，避免静默失败或写坏权重，提升了下游微调工作流的可靠性。
- **Ascend 生态优化**：MiniMax attention 批量化和 Gemma 4 MoE 融合表明项目对国产/异构硬件的投入在加深。

## 4. 值得关注的技术点

- **确定性 FLA on Blackwell**：Blackwell 架构上要求确定性 Flash Linear Attention，涉及浮点运算顺序与非确定性 kernel 的权衡。
- **KV 分组折叠进 batch**：通过内存布局重构减少 attention 计算的开销，是典型的性能工程手段。
- **Gemma 4 tanh-GELU MoE 融合**：针对新模型架构的算子级优化，体现了项目对前沿模型的快速跟进能力。
- **XPU Level Zero 段错误**：涉及 Intel GPU Level Zero 驱动在 CPU 回退路径上的已知问题，反映了 CI 多硬件矩阵的复杂性。

## 5. 对项目发展的整体影响

这批提交集中在**工程稳定性、跨硬件兼容性和算子性能**三个维度，说明 VeOmni 正从「功能可用」向「生产级可靠」演进。对于一个面向多模态大模型训练的分布式框架而言，多后端（NVIDIA/Ascend/XPU）的持续打磨是其差异化竞争力的关键。同时，构建与 CI 的修复降低了社区贡献门槛，有利于生态扩展。总体上，这些变更虽多为修复与优化，但共同支撑了 README 所承诺的「规模化、跨模态、跨平台」训练能力，为后续功能迭代打下坚实基础。

## 详细提交记录

### [a0fa6fe](https://github.com/ByteDance-Seed/VeOmni/commit/a0fa6fea13244a4946732e79905d0c83269840ab)

- **作者**: Bin Jia
- **时间**: 2026-12-29T08:52:46Z
- **提交信息**: [misc, ci, docs] fix: repair make build and lint scripts/ (#1149)

Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [1e39bfc](https://github.com/ByteDance-Seed/VeOmni/commit/1e39bfca4b32f13684cfd4412e1df41ddfeab03e)

- **作者**: mokeke
- **时间**: 2026-12-29T04:25:21Z
- **提交信息**: [misc] fix: require deterministic FLA on Blackwell (#1101)

Signed-off-by: mokeke <103873176+mo-ke-ke@users.noreply.github.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>

### [53c12f3](https://github.com/ByteDance-Seed/VeOmni/commit/53c12f32dac0c22ad6f2bee7e632be32bac0b41e)

- **作者**: Rio Yu
- **时间**: 2026-12-29T04:19:22Z
- **提交信息**: [ops, perf] refactor: fold KV groups into batch in Ascend MiniMax attention (#1702)

### [1ea7bfd](https://github.com/ByteDance-Seed/VeOmni/commit/1ea7bfdf9d544a6a08e72843b97544ab48a9a290)

- **作者**: cheehook
- **时间**: 2026-12-29T04:19:17Z
- **提交信息**: [ci] fix: avoid the Level Zero segfault in CPU launches on XPU runners (#1701)

### [3ae6feb](https://github.com/ByteDance-Seed/VeOmni/commit/3ae6feb5899b76a72118e86f355e1ba91a8e1ea3)

- **作者**: JunlinChen2002
- **时间**: 2026-12-29T03:03:02Z
- **提交信息**: [ckpt, lora] fix: check the adapter config path before writing LoRA weights (#1709)

### [3cee1e9](https://github.com/ByteDance-Seed/VeOmni/commit/3cee1e91c9c30ade1ff6dd77038eeb0fc6946825)

- **作者**: Zhu Zhenhua
- **时间**: 2026-12-29T02:58:56Z
- **提交信息**: [ops] feat: fuse Gemma 4 tanh-GELU MoE and fix Ascend weighted RMSNorm mixed precision (#1710)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-30
**监控日期**: 2026-12-29
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3132
- **最后更新**: 2026-12-29T13:55:14Z

## 提交统计

- **昨日提交总数**: 5
- **提交者数量**: 5
- **主要提交者**: GaoYuYang, Bilang ZHANG, hslstan

## AI分析总结

## 1. 主要更新类型

本次提交以**跨硬件平台性能优化**和**Bug修复**为主，辅以轻量重构：
- 性能优化：XPU 融合 Triton 内核启用、ROCm FP8 GEMM 修复与恢复、MUSA 解码提速
- 功能新增：Ascend NPU 的 MAGI-2 W8A8 + RainFusion 混合配置预设
- 重构：性能工具精简

## 2. 关键变更点及与项目方向的关系

LightX2V 的核心目标是轻量、高效的视频生成推理，需要覆盖多硬件后端。本次提交直接服务于这一方向：

- **统一多后端融合算子路径**：将 `silu_mul` 和 `indexed_affine` 两个 Triton 融合内核的入口守卫从硬编码 CUDA 放宽为"非 CPU 设备"，使 Intel XPU 免于静默回退到 eager 路径，与 CUDA 共享同一套优化代码，体现了项目"设备无关"的算子设计思路。
- **国产/异构硬件深度适配**：为 Ascend 950DT 提供 MAGI-2 在线 W8A8 量化 + 稀疏注意力 + CPU offload 的生产级预设；修复 Moore Threads MUSA 上 TurboVAE 的 Conv3d 索引越界和显存溢出问题。这些都扩展了项目在国产 AI 芯片生态的可用性。
- **修复回归并超越**：ROCm 上修复 #1891 引入的 FP8 权重布局错误（AITER 期望 [N,K] 却收到 [K,N]），并在 RDNA4 上恢复 Triton FP8 GEMM，性能反超 AITER 约 20–24%。

## 3. 对项目的影响和潜在意义

- **性能显著提升**：XPU 上 `indexed_affine` 提速 4.84 倍、`silu_mul` 提速 1.61 倍；MUSA 720p 30s 解码提速 3.2 倍且消除花屏；RDNA4 完整请求耗时降低约 20%、峰值显存节省约 3.6–4 GiB。
- **稳定性与正确性增强**：消除 MUSA 长视频/1080p 的确定性画面损坏与显存尖峰，修复 ROCm FP8 首层即崩溃的回归，降低多平台用户的踩坑成本。
- **生态扩展价值**：Ascend 与 MUSA 预设/修复让 LightX2V 在国产算力集群上具备可验证的生产能力（950DT 8 卡 720p 请求 154 秒完成），有利于项目在多元硬件市场的落地。

## 4. 值得关注的技术点

- **设备抽象的渐进式改造**：用 `torch.get_device_module()` 替代 `torch.cuda.*`，以最小改动实现 CUDA/XPU 代码共享，是多后端项目值得借鉴的模式。
- **数值一致性验证方法**：PR 中明确报告 bit-exact 或 bf16 1-ULP 级误差，为融合算子替换提供严谨的验收标准。
- **在线量化减少部署负担**：W8A8 与 MXFP8 权重在加载时在线生成，用户仅需基础权重，简化了模型分发。
- **窗口化解码规避硬件限制**：通过钳制 MUSA 窗口帧数规避 Conv3d int32 索引上限，以及用逐窗口 CPU 拷贝替代全片 `torch.cat`，展示了对硬件约束的针对性优化。

## 5. 对项目整体发展的意义

结合 README 可知 LightX2V 是一个面向多后端的轻量视频推理框架。这批提交表明项目正从"以 CUDA 为中心"向"CUDA、XPU、ROCm、Ascend、MUSA 等多后端均衡优化"演进：既通过回归修复维护已有平台质量，又通过融合算子、在线量化、混合精度配置持续压低各平台的延迟与显存开销。这种"广覆盖 + 深优化"的路线将巩固其在轻量视频生成推理领域的差异化优势，并吸引更多异构算力用户贡献与使用。总体而言，这是一批高质量、可量化验证的平台适配工作，对项目长期发展具有积极的推动作用。

## 详细提交记录

### [5b5d8f8](https://github.com/ModelTC/LightX2V/commit/5b5d8f83f60f6d1237dcc2dd058d7a6e40b74627)

- **作者**: chunhuanMeng
- **时间**: 2026-12-29T08:22:31Z
- **提交信息**: Enable fused SiLU-Mul and AdaLN modulation Triton kernels on XPU (#1857)

## Summary

Two fused Triton kernels in `lightx2v/common/ops` are already written in
a device-agnostic way (they use `torch.get_device_module(...)`
internally), but their entry-point guards were hard-coded to CUDA. As a
result Intel XPU silently fell back to the unfused eager path.

This PR widens both guards to "any non-CPU device", so XPU takes the
same fused Triton path that CUDA uses. CPU keeps the original eager
fallback.

### `common/ops/silu_mul.py`
- `if gate.is_cuda and ...` -> `if gate.device.type != "cpu" and ...`

### `common/ops/indexed_modulation.py`
- `@torch.library.custom_op("lightx2v::indexed_affine", mutates_args=(),
device_types="cuda")` -> `device_types=("cuda", "xpu")`
- `with torch.cuda.device(x.device):` -> `with
torch.get_device_module(x.device).device(x.device)`
- `if x.is_cuda and ...` -> `if x.device.type != "cpu" and ...`

## Benchmarks (Intel Arc Pro B70, bf16, `torch 2.17.0.dev20261228+xpu` /
`triton_xpu 3.9.1`)

Measured with MiniMax-H3 shapes (M = 15434), warm, XPU eager fallback vs
fused kernel:

| kernel | eager (XPU fallback) | fused | speedup |
|---|---|---|---|
| `silu_mul` (H = 14336) | 4.74 ms | **2.95 ms** | 1.61x |
| `indexed_affine` (H = 5376) | 6.29 ms | **1.30 ms** | 4.84x |

- `indexed_affine`: bit-exact vs eager (max abs diff `0.0`).
- `silu_mul`: bf16 rounding-order difference only (max rel diff 0.78% =
2^-7, i.e. 1 bf16 ULP; 72.5% elements bit-identical). The Triton kernel
accumulates in fp32 and rounds once, eager rounds SiLU to bf16 before
the multiply. This is the existing shared kernel body — this PR only
enables it on XPU, same as CUDA.

## Testing

- micro-benchmark on the two kernels (XPU fused path vs eager fallback,
numerical diff check)
- full `lightx2v.infer --model_cls minimax_h3 --task t2av` on Intel XPU

## XPU workload impact (measured)

Measured on Intel Arc Pro B70 (32 Xe-cores), `torch
2.17.0.dev20261228+xpu`, `triton_xpu 3.9.1`, `PLATFORM=intel_xpu`,
single card, bf16. Baseline = upstream `main` in the same environment,
PR applied alone; steady step = mean of non-first steps.

- **Path-hit trace** (dynamic `sys.setprofile` over the tree with all
XPU PRs applied):
- MiniMax-H3 T2AV 10-step (480x864, 15906 tokens): `indexed_affine` 2000
runtime calls, `silu_mul` 500 calls.
- MiniMax-H3 FL2AV Turbo-SLA 4-step (768x1344, 41773 tokens):
`indexed_affine` 800 calls, `silu_mul` 200 calls.
- **Isolated contribution** (MiniMax-H3 T2AV 10-step, 480x864):

| metric | baseline (main) | + this PR | change |
|---|---|---|---|
| steady step | 10.30 s | **10.00 s** | -0.30 s (-2.9%, 1.03x) |
| DiT total | 128.64 s | 127.54 s | -1.10 s (-0.9%) |

DiT total is dominated by the compile/warmup first step (12.15 s
baseline vs 13.77 s here), so the steady step is the reliable signal.

---------

Co-authored-by: Bilang ZHANG <82599384+zhangbilang@users.noreply.github.com>

### [0d43d19](https://github.com/ModelTC/LightX2V/commit/0d43d190e72605c6c705ed9b593aaf52488430cb)

- **作者**: hslstan
- **时间**: 2026-12-29T07:33:25Z
- **提交信息**: Add MAGI-2 Ascend NPU W8A8 and RainFusion mixed config (#1917)

Adds an Ascend NPU preset for MAGI-2 that combines online MoE W8A8
quantization (`mindie_fused_w8a8`) with RainFusion mixed-precision
sparse attention (`bsa_backend=eagle`, `attn_quant_scheme=mxfp8-npu`),
block-level CPU offload and pinned CPU weights.

- Only the base `MAGI-2-Dev` weights are required; W8A8 and MXFP8
weights are produced online during loading.
- Uses SP8 + EP8 (`seq_p_size=8`, `ep_size=8`, `overlap_ep=true`) with
720p / 10 s / 16-step defaults.
- Validated on Ascend 950DT (8 cards, SP8 + EP8) with the MindIE-SD
v3.4.0 image: a 720p / 10 s / 16-step T2VA request completes with RUN
154.05 s (warmup 31.87 s, load including online quantization 1056.81 s).

### [23a489c](https://github.com/ModelTC/LightX2V/commit/23a489cc754ba834a9c19a90fa28692e0d296101)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-29T05:44:25Z
- **提交信息**: refactor: streamline performance tools (#1918)

### [4b872cf](https://github.com/ModelTC/LightX2V/commit/4b872cf824f23f37d205782bfd41bf16da65a8da)

- **作者**: GaoYuYang
- **时间**: 2026-12-29T05:15:17Z
- **提交信息**: fix(rocm): make fp8-triton work again and restore its Triton GEMM on RDNA4 (#1907)

## Summary

Since #1891, `fp8-triton` fails on ROCm in the first FP8 linear layer.
#1891 replaced the Triton GEMM with AITER's CK
GEMM there. AITER expects the weight as [N, K], but gets it as [K, N].
MiniMax-H3 with an FP8 DiT stops in its first
block:

```
RuntimeError: shape '[37869, 21504]' is invalid for input of size 203583744
```

This PR fixes the weight layout. On RDNA4 (`gfx1200` and `gfx1201`) it
also restores the Triton path for FP8, with the
configuration from #1775. On a Radeon AI PRO R9700, that path takes 20%
to 24% less time for a full request than AITER
with the correct layout.

## Changes

- `lightx2v_platform/ops/mm/amd_rocm/rdna4_fp8.py` (new): the FP8
quantizer and GEMM in Triton. For the same inputs, both
  give the same bits as before #1891.
- `lightx2v_platform/ops/mm/amd_rocm/w8a8.py`: on RDNA4, FP8 uses these
two and no longer needs AITER. Everything else
still uses AITER: INT8 on RDNA4, and FP8 and INT8 on other AMD GPUs.
AITER now gets the weight as [N, K], as it
expects. This applies to all AMD GPUs, but was tested only on the R9700.

## Results

Radeon AI PRO R9700 (`gfx1201`), ROCm 7.2.4, PyTorch 2.10.0, AITER
0.1.21. main fails, so the "AITER" column is main with
only the weight layout fixed.

Full t2av requests on one GPU, 768 × 1344 and 124 frames. Both sides ran
alternately on the same card:

| Setup | AITER | This PR | Change |
| --- | --- | --- | --- |
| FP8 DiT, 4-step Turbo LoRA, median of 3 prompts | 195.4 s | 156.5 s |
−19.9% |
| FP8 DiT, 29 steps, 1 prompt | 1187.2 s | 903.8 s | −23.9% |

Peak allocated GPU memory drops from 19.5 to 15.9 GiB with 4 steps, and
from 21.4 to 17.7 GiB with 29 steps.

One FP8 linear call at this video size (37,869 tokens), including the
quantization of its input:

| Layer (N × K) | AITER | This PR |
| --- | --- | --- |
| q, k, v: 7168 × 5376 | 33.7 ms | 14.0 ms |
| Attention out: 5376 × 7168 | 38.1 ms | 14.0 ms |
| FFN in: 28672 × 5376 | 107.5 ms | 50.0 ms |
| FFN out: 5376 × 14336 | 88.1 ms | 28.2 ms |

- Both paths have the same error against an exact FP32 product.
- With the layout fixed, INT8 and FP8 through AITER also give correct
results for these layers on the R9700.
- `torch.compile` traces the new path without graph breaks.

### [2aa2068](https://github.com/ModelTC/LightX2V/commit/2aa206895fcf53523d0a3ac026d58d8440d0d6da)

- **作者**: zhengxinwei
- **时间**: 2026-12-29T05:14:40Z
- **提交信息**: fix(magi2): clamp MUSA TurboVAE window size to 4 and avoid full-clip device concat (#1916)

## Summary
Fixes two deterministic Moore Threads S5000 (MUSA) `Magi2TurboVAE`
decoding defects observed on long (20s / 30s) and 1080p videos:

1. **Clamp MUSA `Magi2TurboVAE` window size to `4`
(`resolve_window_sizes` extension)**:
- On MUSA, the default `first_chunk_size=7, step_size=7` decodes 9
latent frames (36 RGB frames) per middle window, which crosses MUSA
Conv3d `int32` indexing limits at 1080p (`1920x1088`), causing severe
purple/white blowup (`40.6%` pixels `>=250`) and a `+12.7 GiB` VRAM
spike, and causes deterministic horizontal scanline corruption + `3.2x`
slower parallel decode on 20s/30s 720p videos.
- Clamping both `first_chunk_size` and `step_size` to
`MAX_MUSA_WINDOW_FRAMES = 4` via
`lightx2v_platform.ops.magi2.mthreads_musa.turbo_vae.resolve_window_sizes`
keeps all windows within safe MUSA Conv3d bounds without changing
non-MUSA platforms.

2. **Eliminate full-clip GPU `torch.cat` in
`Magi2TurboVAE._collect_frames`**:
- For 30s 1080p (`749 x 1088 x 1920 x 3` uint8 = `4.69 GB > 4 GiB`),
concatenating all decoded chunks on device before host copy triggers
deterministic tail-segment corruption around `t=27.1s–27.7s` (frames
`678–692`) on MUSA and wastes ~4.7 GB of peak VRAM on all platforms.
- Copying each decoded window directly into preallocated CPU
`host_frames` removes the full-clip device allocation entirely while
preserving both `owned_output` and `repeat_last_frame` semantics.

## Empirical Verification (8x Moore Threads S5000, MUSA)
- **720p 30s (`c09_bookstore_30s`, 750 frames, 25 fps full-frame
scan)**:
- Before (`step_size=7, parallel=True`): **31 glitch frames**, `15.9s`
decode
- After (`step_size=4, parallel=True`): **0 glitch frames**, `4.9s`
decode (`3.2x` faster)
- **1080p 5s middle window (`1920x1088`)**:
  - Before (`step_size=7`): `40.6%` pixels `>=250`, peak `68.5 GiB`
- After (`step_size=4`): `0.04%` pixels `>=250`, peak `55.8 GiB` (`-12.7
GiB`)
- **1080p 30s (`c10_watchmaker_30s`, `c09_bookstore_30s`, 750 frames, 25
fps full-frame scan)**:
- Before: severe horizontal scanlines + purple corruption at
`t=27.1s–27.7s`
- After: **0 / 750 glitch frames** verified across all 21 re-rendered
20s/30s 720p & 1080p videos.
- Unit-tested `resolve_window_sizes` and `_collect_frames` across
`owned_output in (True, False)` x `repeat_last_frame in (False, True)`.

---------

Co-authored-by: ZhengXinwei-F <ZhengXinwei-F@users.noreply.github.com>
Co-authored-by: helloyongyang <yongyang1030@163.com>

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-30
**监控日期**: 2026-12-29
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35212
- **最后更新**: 2026-12-30T01:50:55Z

## 提交统计

- **昨日提交总数**: 1
- **提交者数量**: 1
- **主要提交者**: Sayak Paul

## AI分析总结

# huggingface/diffusers 昨日提交分析（第 1/1 批）

## 1. 主要更新类型
- **基础设施/维护类修复**：本次仅有一条提交 `a3159a1`（fix post-release workflow, PR #15751），属于发布流程（release workflow）的修复，归类为 CI/CD 配置的 Bug 修复，而非库功能变更。

## 2. 关键变更点及与项目整体方向的关系
- 该提交修复的是"发布后工作流"（post-release workflow），即版本发布完成后自动执行的流程——通常包括：发布后清理（如删除 release 分支）、自动创建下一个开发版本、触发文档构建、同步 changelog、发布验证等环节。
- 修复点意味着此前发布后自动化流程存在缺陷（可能是 GitHub Actions 配置错误、脚本 bug 或权限问题），可能导致发布后步骤未正确执行，如分支未删除、版本号未更新或通知缺失。
- 与项目整体方向的关系：diffusers 作为 HuggingFace 生态中核心的扩散模型库，频繁迭代（新模型、新调度器、新管道），稳定且自动化的发布流程是支撑高频次版本交付的基础设施，此类修复属于"保障交付流水线健康"的必要维护工作。

## 3. 对项目的影响和潜在意义
- **直接影响有限**：不影响库的运行时行为、模型能力或用户 API，普通使用者无感知。
- **间接影响显著**：确保下一次及后续版本发布流程顺畅，避免发布后遗留脏状态（如未清理的分支、错误的版本元数据），降低维护者手工干预成本和出错概率。
- **体现项目成熟度**：对发布基础设施的持续修复说明项目维护团队重视工程规范和自动化，符合大型开源项目长期运营的最佳实践。

## 4. 值得关注的技术点
- **GitHub Actions 工作流结构**：可关注 diffusers 的 `.github/workflows/` 中 release 相关 YAML，了解其如何编排 tag 触发、PyPI 发布、文档部署、分支管理等多步骤流程。
- **发布策略**：修复后可能揭示项目的版本管理约定（语义化版本、pre-release 处理、release 分支命名等）。
- **PR 编号 #15751**：可追溯具体的 diff 查看修复细节，判断是权限、触发条件还是脚本逻辑层面的问题。

## 5. 基于 README 背景的项目发展影响
- README 明确项目采用 Apache 2.0 许可、由 HuggingFace 团队维护，是一个许可证友好、社区驱动的深度学习库。此类发布流程修复虽小，但直接服务于"持续稳定地向开源社区交付新功能"这一目标。
- 对项目发展的意义在于：一个可靠的发布机制是社区贡献者信心的保障——贡献者希望自己的 PR 能随定期版本顺利上线。修复 post-release workflow 强化了这一承诺，间接促进了生态的健康增长。
- 总体而言，本次提交是低风险、高必要性的维护性修复，对项目功能无实质改变，但对保持发布管道的可靠性具有持续价值，属于大型开源项目日常健康运营的典型例证，无需过度关注但值得在下一次发布时验证其效果。

## 详细提交记录

### [a3159a1](https://github.com/huggingface/diffusers/commit/a3159a156ea2e7de15ec981de18517ead8ba8a36)

- **作者**: Sayak Paul
- **时间**: 2026-12-29T17:26:23Z
- **提交信息**: fix post-release workflow. (#15751)

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-30
**监控日期**: 2026-12-29
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40317
- **最后更新**: 2026-12-30T01:40:12Z

## 提交统计

- **昨日提交总数**: 121
- **提交者数量**: 72
- **主要提交者**: Rahul Kumar, HEX1A0A, Xuemin Chi

## AI分析总结

# SGLang 昨日 121 个提交分析总结

## 1. 主要更新类型
- **Bug 修复（约 40%）**：集中于工具调用、量化（MXFP4/NVFP4/FP8）、多模态与 diffusion、KV 缓存（mem_cache/hicache）、mrope/lora 及 PD 分离传输。
- **功能新增（约 25%）**：MAGI-2 diffusion 支持、Ling 稀疏注意力、elastic EP 在线扩缩容、Intel XPU 长上下文流水线并行、/model_info 视频能力广播、sglang-processor 宿主 API。
- **性能优化（约 20%）**：Qwen4 预编译 prefill kernel、LiteTopK、FP4/FP8 GEMV、FA4、QSA 稀疏 prefill、AMD gfx950 MegaMoE、MoE 与 DSA/sampler 加速。
- **重构与 CI/文档（约 15%）**：DecodeTokenEstimator 提取、hicache 设备池镜像、NPU/Intel/XPU 测试流水线修复与 cookbook 扩充。

## 2. 关键变更与项目方向
- **推理正确性**：Qwen、GLM、DeepSeek、Nemotron、Inkling 等大批 tool-call 修复，配合 PreparedChat/ValidatedChat 统一 chat/tokenize 端点与 reasoning_effort 处理，保障结构化输出与流式参数精确性，直接服务 agent 场景可靠性。
- **启动与延迟**：Qwen4 预编译 prefill kernel 将首请求延迟从 1.4–7 秒降至 0.07–0.18 秒，冷启动体验大幅提升。
- **稀疏与低比特前沿**：Ling 压缩稀疏注意力、FP4 LiteTopK、W4AFP8 MoE、MXFP4/SM12x Marlin 覆盖新量化格式与稀疏架构。
- **多模态与 diffusion 扩张**：MAGI-2、视频能力广播、diffusion HTTP 媒体准入，以及 diffusion IPC 由 pickle 改为 MessagePack，兼顾安全与性能。
- **PD 分离稳定性**：修复 `INTRA_NODE_NVLINK` 内存池下 KV 传输竞态——最后一次发送原仅等待页号拷贝，早于元数据行写入，导致解码端永久阻塞；改为等待元数据写入后的 event 建立正确依赖序。人为放大竞态窗口验证，修复前 2/2 卡死、修复后 0/2，且对默认主机内存路径零影响。
- **多硬件矩阵**：NVIDIA（FlashInfer fused indexer、NVFP4、muse-spark TP16）、NPU（MegaMoE、FlashKDA、W8A8）、Intel（CPU sparse MLA、量化 MoE）、AMD（AITER attention、gfx1250）全栈投入，巩固异构后端。
- **分层缓存与弹性**：hicache L3 查询锚点、Mamba int8 时间状态、DSV3.2 与 SWA 检查点对齐，elastic EP 扩缩容配合 CUDA graph 复用，支撑大规模生产 serving。

## 3. 对项目的影响
工具调用修复群显著降低 agent 解析失败率；启动延迟改善利好交互式与弹性部署；PD 分离竞态修复消除特定配置下的死锁风险，降低运维成本；多后端修复减少平台碎片化；CI 分层与限流保障高提交频率下的持续交付。整体上，项目正从"单点加速"走向"系统性工程化"，夯实多模型、多芯片、生产级推理底座。

## 4. 值得关注的技术点
- FP8 shared expert 权重与 scale 在锁内配对的并发正确性。
- TMA ring 加 32 位合并直方图的 top-k 加速手法。
- Triton 避免按 batch 相关整数重复编译的通用 kernel 模式。
- masked KV 行中性化、partial-rotary OOB、EAGLE int64 索引边界等数值与内存安全修复。
- CuTe 对象缓存孤儿头文件清理、trtllm-gen workspace 复用等 JIT 技巧。
- GPU 显存内用 event 建立"写入→读取" happens-before 关系的同步原语时序语义。
- WeightCache/WeightSnapshotLoader 权重加载架构演进。

## 5. 基于 README 背景的整体评估
README 强调 SGLang 是"LLM 与多模态模型的快速推理引擎"。本日提交双线并进：以内核级优化、预编译与量化支持夯实 "Fast" 承诺，以 MAGI-2、视频理解与 tool-call 修复夯实多模态与 agent 可用性；重构与 CI 清理为长期高频迭代铺路。这些变更共同推动 SGLang 向更稳定、更可扩展的生产级 LLM 推理基础设施演进，巩固其在推理引擎生态中的性能与可靠性口碑。

## 详细提交记录

### [6af44a3](https://github.com/sgl-project/sglang/commit/6af44a321b9abc1199461f1805ef71d3927eb194)

- **作者**: Chengze Fan
- **时间**: 2026-12-29T23:24:25Z
- **提交信息**: [Fix] moe: Pair an FP8 shared expert's weight and scale under a lock (#62795)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [493fe05](https://github.com/sgl-project/sglang/commit/493fe054b13d73c28676514464d13b9da01ffef5)

- **作者**: Shangming Cai
- **时间**: 2026-12-29T22:41:57Z
- **提交信息**: [Feat] router: Reject video input a model cannot read via /model_info verdicts (#62816)

### [85a4806](https://github.com/sgl-project/sglang/commit/85a4806ea7a831c58c6bec35a8f129ea1585f3a2)

- **作者**: Jimmy Shong
- **时间**: 2026-12-29T22:34:21Z
- **提交信息**: [Fix] flashinfer-autotune: Isolate autotune cache keys by PD disaggregation mode (#62647)

### [4775d56](https://github.com/sgl-project/sglang/commit/4775d5672993396156efed5e87f1d007e8715b3a)

- **作者**: dengyx21
- **时间**: 2026-12-29T19:57:32Z
- **提交信息**: [Feat] sgl-router: Cut over chat rendering and tokenization onto shared sglang-processor pipeline (#60388)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [0381826](https://github.com/sgl-project/sglang/commit/0381826c9baec120e79a287f23e0effe6e458613)

- **作者**: em-dreyer
- **时间**: 2026-12-29T19:53:51Z
- **提交信息**: [Fix] ci: Preserve the CUTLASS DSL cu12 runtime in CUDA 13 jobs (#62708)

CUTLASS DSL requires both runtimes in separate directories. Exempt its cu12 package from stale wheel cleanup so a clean CUDA 13 environment avoids reinstalling the NVIDIA stack.

### [60d23a1](https://github.com/sgl-project/sglang/commit/60d23a1ef6c6791cfe9a70d26666fe45c3f03a03)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-29T16:46:24Z
- **提交信息**: [Feat] attention: add Ling compressed sparse attention and DSpark verification (#62363)

Co-authored-by: JustinTong0323 <JustinTong0323@users.noreply.github.com>

### [3790cd2](https://github.com/sgl-project/sglang/commit/3790cd2c354c7076b1607ba96a41ac9dc57f7c99)

- **作者**: Ying_Zhou
- **时间**: 2026-12-29T15:47:53Z
- **提交信息**: [Fix] tool-call: Stream continued Qwen and Inkling arguments (#56033)

Signed-off-by: yingzhou-bjtu <yingzhou-bjtu@users.noreply.github.com>
Co-authored-by: yingzhou-bjtu <yingzhou-bjtu@users.noreply.github.com>

### [8da3f07](https://github.com/sgl-project/sglang/commit/8da3f07a005ddc58d405bfb7d053bb7661d063eb)

- **作者**: Mick
- **时间**: 2026-12-29T15:47:15Z
- **提交信息**: [Feat] diffusion: support declarative HTTP media admission, localization, and strict request field validation (#62430)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [c7e9d28](https://github.com/sgl-project/sglang/commit/c7e9d28236f462355d06ee33284ff9189a1c1357)

- **作者**: DarkSharpness
- **时间**: 2026-12-29T15:16:51Z
- **提交信息**: [Perf] [NVIDIA] attention: Faster FP4 LiteTopK prefill indexer with two groups per SM and banked candidate emission (#58154)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [0714c42](https://github.com/sgl-project/sglang/commit/0714c42f1fb1213dba92e17a20cfe3c64ef69b56)

- **作者**: DarkSharpness
- **时间**: 2026-12-29T14:42:27Z
- **提交信息**: [Perf] [NVIDIA] attention: Faster FP32 LiteTopK prefill candidate top-k with 3x2048 TMA ring and 32-bit merging histogram (#62202)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [0bcaed9](https://github.com/sgl-project/sglang/commit/0bcaed99456df5bdaf9a7036ca66eac81d91e4a1)

- **作者**: Mick
- **时间**: 2026-12-29T14:23:59Z
- **提交信息**: [Doc] cookbook: Add diffusion benchmark & quality comparison card for MAGI-2 (#62844)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [a856b04](https://github.com/sgl-project/sglang/commit/a856b04998a8a085227ed0a445e4fd41d1253480)

- **作者**: Benjamin Truong
- **时间**: 2026-12-29T13:06:53Z
- **提交信息**: [Feat] [NVIDIA] moe: FlashInfer CUTLASS MoE for W4AFP8 on SM90 (#40538)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [426bb86](https://github.com/sgl-project/sglang/commit/426bb86536f2a10e64df671cc4ba81a1e1a72c8e)

- **作者**: Shaojun Liu
- **时间**: 2026-12-29T13:03:51Z
- **提交信息**: [Fix] gguf: Serve the text model of a multimodal sidecar config (#60767)

### [281051c](https://github.com/sgl-project/sglang/commit/281051cee0cd898530686b0a2cc8ee1b15f18885)

- **作者**: Mick
- **时间**: 2026-12-29T12:41:30Z
- **提交信息**: [Doc] cookbook: Add MAGI-2 derivative checkpoints (INT4/NVFP4) and RTX recipes to command picker (#62866)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [8115cab](https://github.com/sgl-project/sglang/commit/8115cabcc74571b450820d477c9c48fdb2913ce2)

- **作者**: ashwini rathi
- **时间**: 2026-12-29T12:38:41Z
- **提交信息**: [CI] [Intel] ci/xpu: Retry apt-get update without the oneAPI repo when its index is malformed (#62714)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [18a0a6e](https://github.com/sgl-project/sglang/commit/18a0a6e41dc0f4f5e0ed90247131d6655c363497)

- **作者**: WenhaoZhang
- **时间**: 2026-12-29T11:58:00Z
- **提交信息**: [Doc] cookbook: Add MAGI-2 Base tensor parallelism and 4-bit expert recipes (#62758)

Signed-off-by: niehen6174 <1639206518@qq.com>

### [52ce819](https://github.com/sgl-project/sglang/commit/52ce81907df276f58031b07eb2b6c98d599bc1ca)

- **作者**: shun8686
- **时间**: 2026-12-29T11:53:17Z
- **提交信息**: [CI] [NPU] nightly: fix empty matrix that breaks nightly and full-test workflows (#62850)

### [7bb375c](https://github.com/sgl-project/sglang/commit/7bb375ca6141e818b6a9cc8a40554f8fc868917b)

- **作者**: Yihong Wang
- **时间**: 2026-12-29T11:39:10Z
- **提交信息**: [Fix] benchmark: Isolate LoRA sampling from dataset and timing RNGs (#59232)

Co-authored-by: Jimmy Shong <jimmy.shong@radixark.ai>

### [7de2e36](https://github.com/sgl-project/sglang/commit/7de2e36d7599ed47c53cd6d96e015db2e2d90408)

- **作者**: shun8686
- **时间**: 2026-12-29T11:24:08Z
- **提交信息**: [CI] [NPU] full-test: stage jobs to limit concurrency and improve reliability (#62836)

### [9171f20](https://github.com/sgl-project/sglang/commit/9171f20d73bc94951d3f729debce8cce75226a4f)

- **作者**: EdwardXuy
- **时间**: 2026-12-29T11:23:38Z
- **提交信息**: [CI] [NPU] test: Temporarily disable Kimi-K3 32P multi-node nightly suites (perf + gpqa accuracy) (#62322)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [74f837a](https://github.com/sgl-project/sglang/commit/74f837ad3689fcee089470b3113fae33b60730c5)

- **作者**: WenhaoZhang
- **时间**: 2026-12-29T10:27:17Z
- **提交信息**: [Feat] diffusion/model: support MAGI-2 (#62561)

Signed-off-by: niehen6174 <1639206518@qq.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: BBuf <35585791+BBuf@users.noreply.github.com>
Co-authored-by: ping1jing2 <32810407+ping1jing2@users.noreply.github.com>

### [b65e8aa](https://github.com/sgl-project/sglang/commit/b65e8aa8d5a5ceb0d5c90a77297426ab99fec147)

- **作者**: Shangming Cai
- **时间**: 2026-12-29T10:01:38Z
- **提交信息**: [Feat] multimodal: Advertise has_video_understanding on /model_info (#62720)

### [e2d4cba](https://github.com/sgl-project/sglang/commit/e2d4cbad129882a6d967a565ac0378404fe404d8)

- **作者**: Brayden Zhong
- **时间**: 2026-12-29T09:45:06Z
- **提交信息**: [Refactor] kernels: Remove native CUTLASS SM10x MoE, duplicate AOT kernels, and CUDA 12 branches (#61563)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [ae9d695](https://github.com/sgl-project/sglang/commit/ae9d6953d8b3eff9466ea49267f71ee8e8680cd2)

- **作者**: Brayden Zhong
- **时间**: 2026-12-29T09:44:55Z
- **提交信息**: [Refactor] dsa: Replace CuTe DSL fp8_paged_mqa_logits with FlashInfer (#61564)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [e96d64a](https://github.com/sgl-project/sglang/commit/e96d64af66cff051c9e7cd7efa18b3f35a191056)

- **作者**: Brayden Zhong
- **时间**: 2026-12-29T09:44:45Z
- **提交信息**: [Fix] dsv4: Pool padded query buffers, keep LPM past 128 waiting requests, and avoid JIT loader GC crash (#62551)

### [dd2b86e](https://github.com/sgl-project/sglang/commit/dd2b86e287852d63fa9f418fd3a9147f5e33dd7b)

- **作者**: Han-Yin Chang
- **时间**: 2026-12-29T09:44:00Z
- **提交信息**: [Fix] mxfp4: Pad the CPU MoE buffer to the whole-block shard (#57006)

Signed-off-by: Han-Yin Chang <nick20350@gmail.com>

### [7dcf34f](https://github.com/sgl-project/sglang/commit/7dcf34f048daf991c1fcfef2795f4cbd6db03d0e)

- **作者**: pllimax
- **时间**: 2026-12-29T09:43:23Z
- **提交信息**: [CI] [NPU] nightly: Split the multi-node HiCache cases across odd and even days (#62744)

### [5c47a79](https://github.com/sgl-project/sglang/commit/5c47a79fe655017b264334d4d5f38b76beeb25da)

- **作者**: Jae B.
- **时间**: 2026-12-29T09:40:49Z
- **提交信息**: [Fix] quantization: Quantize NVFP4 KV in PyTorch on SM90 (#57589)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [57a9898](https://github.com/sgl-project/sglang/commit/57a989829686eed647390bf60bb53d23f3b6cfb6)

- **作者**: lizhliang
- **时间**: 2026-12-29T09:40:42Z
- **提交信息**: [Perf] [NVIDIA] gemm: Add Blackwell SM10x small-M W8A8 UE8M0 block-FP8 GEMV and expand dense W8A16 support (#61344)

Co-authored-by: lizhongliang1031 <lizhongliang1031@users.noreply.github.com>

### [30a8993](https://github.com/sgl-project/sglang/commit/30a8993f9143be71da7e41b5a9812ec8cb3f34d5)

- **作者**: Benjamin Truong
- **时间**: 2026-12-29T09:40:34Z
- **提交信息**: [Perf] [NVIDIA] flash-attn: FA4 SM90 FP8 WGMMA for the head_dim-512 FP8 KV cache (Gemma-4) (#50570)

### [e2a37b8](https://github.com/sgl-project/sglang/commit/e2a37b8276503d1be10ffdb1b8d2f2c79983a77c)

- **作者**: CHANG-NING TSAI
- **时间**: 2026-12-29T09:40:28Z
- **提交信息**: [Fix] vision: Prevent int32 offset overflow in fused complex RoPE (#54239)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [71b3c7c](https://github.com/sgl-project/sglang/commit/71b3c7c661621bc497c044a069a5c85b558e8884)

- **作者**: ankitgala007
- **时间**: 2026-12-29T09:40:21Z
- **提交信息**: [Fix] moe: Return the top-k shape from the fused MoE fake impls with no_combine (#55823)

Co-authored-by: Ankit Gala <204639277+ankitgala007@users.noreply.github.com>

### [f7c1fbf](https://github.com/sgl-project/sglang/commit/f7c1fbf3b90ee91adbf940533686b6a0ef77ee15)

- **作者**: eatingDream
- **时间**: 2026-12-29T09:40:14Z
- **提交信息**: [Fix] paged-experts: skip zero-order precopy on hyper-connection layers (#55514)

### [6573cd8](https://github.com/sgl-project/sglang/commit/6573cd8ad43d38e647e3412f8ab73c830c98ab68)

- **作者**: Dan Jiang
- **时间**: 2026-12-29T09:40:06Z
- **提交信息**: [Perf] [NVIDIA] qsa: Add an SM90 tile-union sparse prefill kernel for Qwen4-35B-A3B (#55526)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [55e1811](https://github.com/sgl-project/sglang/commit/55e18117742ef629a8e2de9a009c9371ee1e6e84)

- **作者**: Mick
- **时间**: 2026-12-29T09:37:21Z
- **提交信息**: [Fix] diffusion: Replace pickle with MessagePack in Diffusion IPC (#59220)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [51e977b](https://github.com/sgl-project/sglang/commit/51e977b07120bd257e499559d1b69f7b9d519cd6)

- **作者**: dryu-nv
- **时间**: 2026-12-29T09:20:00Z
- **提交信息**: [Fix] multimodal: Preserve short-edge padding for Step image tensor crops (#62484)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [c323fe2](https://github.com/sgl-project/sglang/commit/c323fe2e1c9149682ac656ac3d6200d416f63d58)

- **作者**: Siju Samuel
- **时间**: 2026-12-29T09:19:58Z
- **提交信息**: [Feat] [Intel] pp: Support long-context pipeline parallelism on Intel XPU (#51202)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [b208cce](https://github.com/sgl-project/sglang/commit/b208cce3dab65e67bb8fccfd183d69ff6d14e37a)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T09:18:22Z
- **提交信息**: [Fix] qwen4: Preserve exact integer tool arguments written as decimals (#58910)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [5777d6a](https://github.com/sgl-project/sglang/commit/5777d6a0a242a1a6cd479b8c0331eef4577475ad)

- **作者**: Serge Panev
- **时间**: 2026-12-29T09:16:56Z
- **提交信息**: [Fix] attention: Honor the Torch logits fallback in packed sparse MQA prefill (#61952)

Signed-off-by: Serge Panev <spanev@nvidia.com>

### [3457d86](https://github.com/sgl-project/sglang/commit/3457d864dc1f1784f8aba9d1ebc2021015dfc9e7)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T09:14:45Z
- **提交信息**: [Fix] cookbook: Derive the DSpark verify window in the Ascend recipes (#59279)

### [0d0a62b](https://github.com/sgl-project/sglang/commit/0d0a62bfc62c204a5c79a17b943e3526b98c6905)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T09:12:51Z
- **提交信息**: [Fix] cookbook: Share the Ascend Flash-1214 port between launch and cURL (#58818)

### [d47bda7](https://github.com/sgl-project/sglang/commit/d47bda7fda0359d5801c7c86486960edcbcb5ff6)

- **作者**: dengyx21
- **时间**: 2026-12-29T09:04:11Z
- **提交信息**: [Feat] sglang-server: Unify /v1/chat/completions, /v1/tokenize, and reasoning start-state on PreparedChat (#59034)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [a81c4f6](https://github.com/sgl-project/sglang/commit/a81c4f6698799a4e255351e5b27cfe0bb8cee485)

- **作者**: Bingxu Chen
- **时间**: 2026-12-29T08:57:27Z
- **提交信息**: [Fix] [AMD] attention: Verify GDN drafts on Triton when aiter is requested on gfx1250 (#62290)

### [a1bd4a9](https://github.com/sgl-project/sglang/commit/a1bd4a9ce3a477efc920806ba64f3d6802a5f940)

- **作者**: Bingxu Chen
- **时间**: 2026-12-29T08:57:09Z
- **提交信息**: [Fix] [AMD] diffusion: Keep the input dtype in the gfx1250 scale-shift fallback (#62285)

### [c353067](https://github.com/sgl-project/sglang/commit/c353067e7feda484905cf8c2b46b5135f86354d8)

- **作者**: Bingxu Chen
- **时间**: 2026-12-29T08:56:52Z
- **提交信息**: [Fix] [AMD] kernels: Fix the float to FP8 conversion on gfx1250 (#62284)

### [fcf2b00](https://github.com/sgl-project/sglang/commit/fcf2b00a1760194485662088d9b0bfcbae0e0891)

- **作者**: Bingxu Chen
- **时间**: 2026-12-29T08:56:34Z
- **提交信息**: [Fix] [AMD] triton: Wait for the GPU before a serving-time kernel load on gfx1250 (#62283)

### [ead3da4](https://github.com/sgl-project/sglang/commit/ead3da436f5a4e357ba84202834954d4e97b230d)

- **作者**: lilDss
- **时间**: 2026-12-29T08:49:13Z
- **提交信息**: [Fix] [NPU] model_loader: Avoid per-module cache flushes during weight repacking (#62440)

Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [79a430b](https://github.com/sgl-project/sglang/commit/79a430bdfe3c0162461a160e3e4d2ca0763c0919)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T08:36:06Z
- **提交信息**: [Fix] qwen4: Preserve CRLF inside tool arguments (#59280)

### [6eaeeb6](https://github.com/sgl-project/sglang/commit/6eaeeb6d457acc258439de7228b1b424c5c44ba3)

- **作者**: dryu-nv
- **时间**: 2026-12-29T08:34:12Z
- **提交信息**: [Fix] [NVIDIA] dspark: Honor deterministic request seeds during verification (#62230)

Co-authored-by: dryu-nv <196259677+dryu-nv@users.noreply.github.com>

### [36272c1](https://github.com/sgl-project/sglang/commit/36272c14d3e4ba11d56727b601fd8555b48cda64)

- **作者**: Serge Panev
- **时间**: 2026-12-29T08:33:17Z
- **提交信息**: [Fix] [NVIDIA] moe: Support soft-clamped Mistral 5 MXFP4 experts with Marlin on SM12x (#61983)

Signed-off-by: Serge Panev <spanev@nvidia.com>

### [2c06b7e](https://github.com/sgl-project/sglang/commit/2c06b7ed98ed190ca9c20a1cee89b39705d5599a)

- **作者**: dryu-nv
- **时间**: 2026-12-29T08:21:34Z
- **提交信息**: [Fix] parser: Preserve answer text and literal think tags in GLM, Qwen3 and Nemotron3 tool calls (#62371)

### [4b6f8c1](https://github.com/sgl-project/sglang/commit/4b6f8c13ea8d578fb1810106da9019397b87aa89)

- **作者**: Richard Wang
- **时间**: 2026-12-29T08:20:51Z
- **提交信息**: [Doc] docs: Polish cookbook directory, widgets, typography, and HIG (#62617)

Co-authored-by: Zijie Xia <zijie.xia@radixark.ai>

### [3a5489e](https://github.com/sgl-project/sglang/commit/3a5489ea7ab39fb23a5980fd95592ae0d511734e)

- **作者**: Shunkangz
- **时间**: 2026-12-29T08:18:13Z
- **提交信息**: [Feat] WeightCache: Migrate local Qwen3 VMM loading to WeightSnapshotLoader (#60007)

Signed-off-by: Zane <zanes@nvidia.com>
Signed-off-by: shunkangz <182541032+Shunkangz@users.noreply.github.com>
Co-authored-by: Zane <zanes@nvidia.com>

### [f40eda2](https://github.com/sgl-project/sglang/commit/f40eda203bcbbd58e77eada84a4f897b8b954ed7)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T07:47:02Z
- **提交信息**: [Fix] function_call: Preserve Python-only GLM tool arguments as text (#58102)

### [489ab0e](https://github.com/sgl-project/sglang/commit/489ab0e8dcabbb45d8c2dce05b955d8a851f951a)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T07:42:24Z
- **提交信息**: [Fix] deepseek-v4.1: Honor unknown tool forwarding in the standalone parser (#58821)

### [56d1c42](https://github.com/sgl-project/sglang/commit/56d1c424d0b8f044459f0febc3bd9e4102b1b93f)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T07:41:08Z
- **提交信息**: [Fix] deepseek-v4.1: Suppress DSML when declared tools are disabled (#58826)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [1cdfef5](https://github.com/sgl-project/sglang/commit/1cdfef56cbbac4c46e0618c7c9845cc593a665aa)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T07:37:57Z
- **提交信息**: [Fix] qwen4: Resolve tool parameters from root schema references (#59281)

### [bb889df](https://github.com/sgl-project/sglang/commit/bb889df5539d06223c582f13072dd7e4894c6c92)

- **作者**: amd-zhaoan
- **时间**: 2026-12-29T07:35:10Z
- **提交信息**: [Perf] [AMD] dsv4: Fused MegaMoE router front for DP-attention EP on gfx950 (#60068)

Co-authored-by: zhaoan12-prc <202579772+zhaoan12-prc@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [6bc5e06](https://github.com/sgl-project/sglang/commit/6bc5e06d4f5cf6319cb865a345aa6de22bccda04)

- **作者**: Yigit Kucuk
- **时间**: 2026-12-29T07:34:37Z
- **提交信息**: [Fix] function_call: Handle non-JSON literals in Glm47MoeDetector _json_type (#59671)

Signed-off-by: yigitkucuk <yigitkxk@gmail.com>

### [9adc312](https://github.com/sgl-project/sglang/commit/9adc3120b8801bd0ccaa83c3aafc86777abe1df6)

- **作者**: Shunkangz
- **时间**: 2026-12-29T07:27:02Z
- **提交信息**: [Feat] WeightCache: Validate live storage once and streamline model walks (#62539)

### [a9d7723](https://github.com/sgl-project/sglang/commit/a9d77231fb070930aa5d2f421ac623a5c4a3f802)

- **作者**: Shunkangz
- **时间**: 2026-12-29T07:05:50Z
- **提交信息**: [Fix] mem_cache: Agree on KV and Mamba capacity before prefetch eviction (#61541)

Co-authored-by: zhengd-nv <200704041+zhengd-nv@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [a675759](https://github.com/sgl-project/sglang/commit/a675759413f322da78b0ec5b641f167d179210e8)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T06:36:23Z
- **提交信息**: [Fix] cookbook: Select the V4.1 reasoning parser in the Ascend Flash recipes (#59278)

### [30dfcf9](https://github.com/sgl-project/sglang/commit/30dfcf90c616fe03de5ef4058203229c419e82b0)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T06:35:48Z
- **提交信息**: [Fix] serving_chat: Drop message-level tools from the DSV3.2 prompt under tool_choice=none (#53073)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [9d91aa7](https://github.com/sgl-project/sglang/commit/9d91aa7eeddbaabf8d451179347ca1a3b90368cd)

- **作者**: Yoray Zack
- **时间**: 2026-12-29T06:22:55Z
- **提交信息**: [Feat] elastic-ep: Support live serving and CUDA graph reuse during elastic EP scale-up (#45560)

Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [e1bff8e](https://github.com/sgl-project/sglang/commit/e1bff8e9f1773e4d8ef4faec3571e9da4a3fe037)

- **作者**: andyluo7
- **时间**: 2026-12-29T06:03:12Z
- **提交信息**: [Fix] [AMD] diffusion: Honor the softmax scale in dense AITER attention (#61310)

### [e0e9c60](https://github.com/sgl-project/sglang/commit/e0e9c60683fce2f05ad4154b60da2f8a552c710e)

- **作者**: YAMY
- **时间**: 2026-12-29T05:41:11Z
- **提交信息**: [Perf] qwen4: Precompile prefill kernels before serving (#62699)

On an empty kernel cache a Qwen4 server compiled prefill kernels while serving, and every request waited: 1.4 s at the first 1,025-token prompt and 7 s at the first 12,098-token prompt on one GB300.

Start-up now launches the index scorer at each of its 7 key-split levels and the paged prefill at each tile config. Four Triton kernels no longer compile per batch-dependent integer, and the hybrid-state convolution uses the packed output pitch for one token too. The same first requests now take 0.07 s and 0.18 s.

Servers that capture no prefill graph still compile some GEMM kernels, and the convolution once more, at first use.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

### [1879cd6](https://github.com/sgl-project/sglang/commit/1879cd65031c54073cd91599d5ea804fca346eab)

- **作者**: Ke Bao
- **时间**: 2026-12-29T05:32:05Z
- **提交信息**: [Test] radix_cache: Set checkpoint level 3 in GLM-5.3 BCG test (#62713)

### [a6206cc](https://github.com/sgl-project/sglang/commit/a6206ccbdb314a7aba53d537ff6afa7e13f7de2c)

- **作者**: Ma Mingfei
- **时间**: 2026-12-29T05:23:16Z
- **提交信息**: [Feat] [Intel] GLM-5.3-Flash: [7/N] Add CPU sparse MLA and paged FP8 DSA KV dequant kernels (#62400)

### [6cd345e](https://github.com/sgl-project/sglang/commit/6cd345edd2b360914ee9c88772e27e35e3c48790)

- **作者**: Ma Mingfei
- **时间**: 2026-12-29T05:22:18Z
- **提交信息**: [Perf] [CPU] moe: Optimize INT4/MXFP4/FP8 quantized MoE prefill scheduling, Stage 2 pre-unpack, and epilogue (#62369)

### [6506d01](https://github.com/sgl-project/sglang/commit/6506d01f242fcfdd25015c1214ab93be5ccd2af1)

- **作者**: Henry Richter
- **时间**: 2026-12-29T05:14:26Z
- **提交信息**: [Fix] deps: Fix /v1/responses 500 on CPU/NPU/XPU images (#50168)

Signed-off-by: henrichter <h.richter@sap.com>

### [0af75c1](https://github.com/sgl-project/sglang/commit/0af75c1deb3e6e0d9b4df60a5c47face6016920b)

- **作者**: dengyx21
- **时间**: 2026-12-29T04:52:24Z
- **提交信息**: [Feat] sglang-processor: Add Hunyuan and Nemotron reasoning_effort normalization rules (#59032)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [6904057](https://github.com/sgl-project/sglang/commit/690405782184d92d0ed5338cc2fe62fe86dd9d1b)

- **作者**: dengyx21
- **时间**: 2026-12-29T04:52:14Z
- **提交信息**: [Fix] sglang-processor: Align Kimi-K3/K3.1 rendering, effort emission, and Serde Visitor argument validation (#59031)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [a4eab18](https://github.com/sgl-project/sglang/commit/a4eab1816afddf3266a11671311d75ef6b800bf3)

- **作者**: dengyx21
- **时间**: 2026-12-29T04:51:59Z
- **提交信息**: [Fix] sglang-processor: Validate DeepSeek-V4/V4.1 message tools before tool_choice filtering (#59030)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [cffc606](https://github.com/sgl-project/sglang/commit/cffc60687f18e0fe0fd942fbf5d37344d4b00886)

- **作者**: Gabriel Wu
- **时间**: 2026-12-29T04:24:49Z
- **提交信息**: [Perf] [NVIDIA] dsa: Run FlashInfer's fused SM120 indexer for DSA top-k (#49098)

Signed-off-by: Zihua Wu <13583761+lucifer1004@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Baizhou Zhang <sobereddiezhang@gmail.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [d220950](https://github.com/sgl-project/sglang/commit/d220950a76532e7a116dd59f5fc1c1e6023dbfb1)

- **作者**: ninjazwen
- **时间**: 2026-12-29T04:14:19Z
- **提交信息**: [Refactor] hicache: Let a device pool declare its host mirror wrapper (#55285)

Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: ninjazwen <ninjazwen@users.noreply.github.com>

### [abab49d](https://github.com/sgl-project/sglang/commit/abab49dedddb8482ccf81fcd9eb65994fb87bc26)

- **作者**: Jermaine Hua
- **时间**: 2026-12-29T04:09:36Z
- **提交信息**: [Fix] diffusion: Retry Vidu S3 test asset downloads (#62170)

### [458567a](https://github.com/sgl-project/sglang/commit/458567aeb4baea752dce22c94fe99f5d5203b9ac)

- **作者**: lijiayu0627
- **时间**: 2026-12-29T04:09:28Z
- **提交信息**: [Fix] mrope: Fix partial-rotary OOB in triton_mrope_fused and unify with axis_map (#60458)

### [34fa65c](https://github.com/sgl-project/sglang/commit/34fa65cafacad674b9831ce31fc1c8eb382883d7)

- **作者**: colman08
- **时间**: 2026-12-29T04:09:18Z
- **提交信息**: [Perf] sampler: Skip unused log_softmax in RL on-policy filtered sampling (#61688)

Co-authored-by: colman08 <365821916+colman08@users.noreply.github.com>

### [8c4e02d](https://github.com/sgl-project/sglang/commit/8c4e02db6ae196a0302ccbc7a13ca7ccde74735e)

- **作者**: Benjamin Truong
- **时间**: 2026-12-29T04:09:10Z
- **提交信息**: [Perf] [NVIDIA] dsv4: write fp8 q directly from the norm+RoPE kernel (#56948)

### [34753d0](https://github.com/sgl-project/sglang/commit/34753d07e23b279b77ad6dd3df464843086ede3b)

- **作者**: Peng Xingchen
- **时间**: 2026-12-29T03:46:13Z
- **提交信息**: [Feat] [NPU] megamoe: Fuse shared experts and optimize GLM-5.3-Flash prefill with FlashKDA (#60361)

### [1233c84](https://github.com/sgl-project/sglang/commit/1233c848a21f3bc5fbae8fcd277060c06b5bc0b8)

- **作者**: Peng Wu
- **时间**: 2026-12-29T03:44:41Z
- **提交信息**: [Fix] hicache: Look up L3 below a device-only anchor under write-back (#46935)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Ke Bao <ispobaoke@gmail.com>

### [938ad79](https://github.com/sgl-project/sglang/commit/938ad790edf068e41786b9e37b05b964b8f26e6e)

- **作者**: Bingxu Chen
- **时间**: 2026-12-29T03:34:05Z
- **提交信息**: [CI] [AMD] nightly-disagg: Stage the MI355X checkout without .git to stay within the runner home quota (#58701)

### [29de461](https://github.com/sgl-project/sglang/commit/29de461332110f1e14f8dec9ff9b7bf3be0cb3bd)

- **作者**: Opher Lieber
- **时间**: 2026-12-29T03:03:10Z
- **提交信息**: [Fix] lora: Use the lm_head quant method in ParallelLMHeadWithLoRA (#59504)

### [2c38b13](https://github.com/sgl-project/sglang/commit/2c38b13c80931804c166c8008908f257ed25950a)

- **作者**: Shangming Cai
- **时间**: 2026-12-29T02:47:47Z
- **提交信息**: [Fix] mem_cache: type the DSA request-tail provider and tighten the index page guard (#62621)

### [c342ead](https://github.com/sgl-project/sglang/commit/c342eade1f134cc51f8832f98fcc7d7db2a6722e)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-29T02:46:41Z
- **提交信息**: [Refactor] scheduler: Merge `NewTokenRatioTracker` into `DecodeTokenEstimator` (#62669)

### [cb75f1f](https://github.com/sgl-project/sglang/commit/cb75f1f54cc72e55f73ac265771d30adfb3aca88)

- **作者**: Jun Liu
- **时间**: 2026-12-29T02:43:22Z
- **提交信息**: [Fix] moe: Convert fc2_input_scale for per-token NVFP4 activation in CuTe DSL W4A4 (#61910)

Co-authored-by: Jun Liu <7328584+StarDuster@users.noreply.github.com>
Co-authored-by: BBuf <1182563586@qq.com>

### [166b59c](https://github.com/sgl-project/sglang/commit/166b59ca9ba84a26da35726f8136bbc8fc084e29)

- **作者**: Eric.Chin.AMD
- **时间**: 2026-12-29T02:42:04Z
- **提交信息**: [Doc] [AMD] cookbook: GLM-5.3 MXFP4 MI355X TP4 HiCache arm on the monokernel (#62571)

Co-authored-by: thomawan <thomawan@amd.com>

### [95ad0d4](https://github.com/sgl-project/sglang/commit/95ad0d415f000f51cbb0bafcc1d2dbafd72dd6f1)

- **作者**: Wentao Li
- **时间**: 2026-12-29T02:31:24Z
- **提交信息**: [Feat] simulator: Preserve native SGLang execution args across CPU fo… (#60798)

### [28d3176](https://github.com/sgl-project/sglang/commit/28d3176b7aa170b5b5aa7574d61b773178897740)

- **作者**: HEX1A0A
- **时间**: 2026-12-29T02:27:31Z
- **提交信息**: [Doc] [Ascend] skills: establish NPU development workflows (#56272)

### [773269d](https://github.com/sgl-project/sglang/commit/773269d110f6188cfb9456217be01f280e2ebe64)

- **作者**: dengyx21
- **时间**: 2026-12-29T02:17:36Z
- **提交信息**: [Feat] sglang-processor: Introduce PreparedChat/ValidatedChat host API, compat fallback, and hot-path borrowing (#59029)

Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [1fbae99](https://github.com/sgl-project/sglang/commit/1fbae99095a4057b3db20e50f0273fd2d9bc8c27)

- **作者**: dryu-nv
- **时间**: 2026-12-29T02:10:21Z
- **提交信息**: [Fix] utils: Normalize JSON decoder errors on msgspec 0.20 (#62329)

### [5fa1cf4](https://github.com/sgl-project/sglang/commit/5fa1cf49e080d5a050d5d0e94921c8b9a3ba66c0)

- **作者**: iridiumine
- **时间**: 2026-12-29T02:03:44Z
- **提交信息**: [Perf] [NPU] MiMo: Fix MegaMoE fused_op weight postprocess and enable breakable prefill graph (#56288)

Co-authored-by: iridiumine <iridiumine@users.noreply.github.com>

### [48b4a90](https://github.com/sgl-project/sglang/commit/48b4a907120fe46180e9f62e9e4433b9ea0f371d)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T01:50:14Z
- **提交信息**: [Fix] dsa: Neutralize masked KV rows in FP8 TileLang attention (#58103)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [6d608dc](https://github.com/sgl-project/sglang/commit/6d608dc231648c2fec45fff1b0613f0f261e09a0)

- **作者**: Serge Panev
- **时间**: 2026-12-29T01:46:09Z
- **提交信息**: [Feat] hicache: Add int8 temporal state storage for MambaPoolHost (#55896)

Signed-off-by: Serge Panev <spanev@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [ed69b45](https://github.com/sgl-project/sglang/commit/ed69b457e70fad5b813cbaf38773b6b4c16b8f34)

- **作者**: shyeh25
- **时间**: 2026-12-29T01:44:16Z
- **提交信息**: [Feat] [NVIDIA] muse-spark: GEMM + all-gather and fused finalize all-reduce at TP16 on GB300 (#58321)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>

### [e7a955b](https://github.com/sgl-project/sglang/commit/e7a955b3a2cfb38823570a9aebe2a78996d53244)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T01:43:31Z
- **提交信息**: [Fix] deepseek-v4.1: Preserve split Unicode characters before string stops (#58690)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [c3dbdce](https://github.com/sgl-project/sglang/commit/c3dbdceb2d75de41d4116cc7f4958b9652f33a57)

- **作者**: Artur
- **时间**: 2026-12-29T01:42:39Z
- **提交信息**: [CI] diffusion: add a per-case disabled option to reduce CI load (#59319)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [d973728](https://github.com/sgl-project/sglang/commit/d973728adafeddcf992159559cf6c4142957299d)

- **作者**: Jin Xu
- **时间**: 2026-12-29T01:42:07Z
- **提交信息**: [Fix] mamba: Align radix cache checkpoints with the text model's snapshot grid (#61116)

Signed-off-by: Jin Xu <jinx@nvidia.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [b234f74](https://github.com/sgl-project/sglang/commit/b234f744ec390f54f3cb85d0729c4e01c710b8ea)

- **作者**: Shuwen Wang
- **时间**: 2026-12-29T01:41:48Z
- **提交信息**: [Test] mem_cache: Guard bounded-replay SWA prefix hits across checkpoint and host eviction (#61452)

### [e859b7a](https://github.com/sgl-project/sglang/commit/e859b7a410241a3015fdfdfc5ef0a4d3f5bb98c8)

- **作者**: akhilg-nv
- **时间**: 2026-12-29T01:41:23Z
- **提交信息**: [Fix] jit: Avoid orphan headers when caching CuTe objects (#59385)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [8bc43e4](https://github.com/sgl-project/sglang/commit/8bc43e446261116a06ea48c3166077900600c637)

- **作者**: Elton Chen-Yu Ho
- **时间**: 2026-12-29T01:40:05Z
- **提交信息**: [Perf] disaggregation: Pack aligned PD DCP KV rows in 8-byte words (#60994)

### [d6654da](https://github.com/sgl-project/sglang/commit/d6654da2e79036f4fe63aa060edf145fe4a80f1d)

- **作者**: Rahul Kumar
- **时间**: 2026-12-29T01:39:19Z
- **提交信息**: [Perf] [NVIDIA] moe: Add Triton 3.9.0 MoE configs for RTX PRO 6000 Blackwell Workstation (E=256, N=512) (#55407)

### [f0e2678](https://github.com/sgl-project/sglang/commit/f0e2678c96acd9a2c851c35497b7bce69048eda8)

- **作者**: EddieTzy
- **时间**: 2026-12-29T01:39:08Z
- **提交信息**: [Fix] diffusion/praxis: Avoid retaining discarded frames in session history (#60524)

### [47cbc7a](https://github.com/sgl-project/sglang/commit/47cbc7abbf8c41f259fdb784ad27c4679f96a668)

- **作者**: Leo Liu
- **时间**: 2026-12-29T01:38:58Z
- **提交信息**: [Perf] [NVIDIA] moe: Parallelize tail index writes in compact DeepGEMM EP scatter (#61779)

Co-authored-by: leoliujunlin <25323443+leoliujunlin@users.noreply.github.com>

### [4fc35a9](https://github.com/sgl-project/sglang/commit/4fc35a979fe04f8ffd17c3422dafb79a61fe93ed)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-29T01:38:49Z
- **提交信息**: [Fix] deepseek-v4.1: Parse a continuation of text parts as the answer (#60191)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [757e655](https://github.com/sgl-project/sglang/commit/757e655c1fc6a5cfcb29d3805dcb3a909d7e997e)

- **作者**: Mamadou Wane
- **时间**: 2026-12-29T01:38:33Z
- **提交信息**: [Fix] kda: Give the k1_body pTt load its own mbarrier (#62155)

### [0e6c767](https://github.com/sgl-project/sglang/commit/0e6c76743f0ac6a731591ba38f9cb41447845116)

- **作者**: EddieTzy
- **时间**: 2026-12-29T01:38:22Z
- **提交信息**: [Perf] attention: Skip redundant tile-mask reductions in causal Triton SWA extend (#61782)

### [2c6bdf5](https://github.com/sgl-project/sglang/commit/2c6bdf557ea3fe4cc734d48ead33693e75795e83)

- **作者**: sam
- **时间**: 2026-12-29T01:38:12Z
- **提交信息**: [Perf] moe: Use relaxed atomics for the ep_scatter slot counters (#60231)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [d85c08d](https://github.com/sgl-project/sglang/commit/d85c08d33b2a6e50c81ce9981ac22b4286411e08)

- **作者**: Mick
- **时间**: 2026-12-29T01:38:02Z
- **提交信息**: [Fix] diffusion: Avoid duplicate FastAPI OpenAPI operation IDs for profile routes (#62406)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [badc5d4](https://github.com/sgl-project/sglang/commit/badc5d4f625972385679395fe5376671bef22f94)

- **作者**: CrazyCoder
- **时间**: 2026-12-29T01:37:52Z
- **提交信息**: [Fix] kernels: Bound EAGLE tree-build scans and widen indexing to int64 (#59154)

Co-authored-by: sglang-bot <sglangbot@gmail.com>

### [3d4a711](https://github.com/sgl-project/sglang/commit/3d4a7117238dcbe01c33cc54e33f5e549d770e5f)

- **作者**: Benjamin Truong
- **时间**: 2026-12-29T01:37:49Z
- **提交信息**: [Fix] http_server: Announce the close after an unhandled 500 (#60819)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [7908c9d](https://github.com/sgl-project/sglang/commit/7908c9dc49446d3dc6d8a0955a98694127675bb6)

- **作者**: Xuemin Chi
- **时间**: 2026-12-29T01:37:43Z
- **提交信息**: [Fix] moe: Pad gated FlashInfer TRT-LLM MoE W13 weights and scales per half (#57011)

Co-authored-by: Lee Nau <lnau@nvidia.com>

### [c0529bd](https://github.com/sgl-project/sglang/commit/c0529bd2bcee2004cf1e89601a42cbb78a1ece5e)

- **作者**: Brayden Zhong
- **时间**: 2026-12-29T01:37:34Z
- **提交信息**: [Perf] moe: Reuse one pre-allocated trtllm-gen workspace across NVFP4, FP8, and BF16 (#62552)

### [5c78434](https://github.com/sgl-project/sglang/commit/5c78434e094ce5d0b687b23c4f81dc36fe4786bb)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-29T01:36:59Z
- **提交信息**: [Refactor] scheduler: Extract `DecodeTokenEstimator` and seal running budget (#62616)

### [7cfd5cf](https://github.com/sgl-project/sglang/commit/7cfd5cf1635718714f9480ceba1a53ca7fb21d14)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-29T01:34:21Z
- **提交信息**: [Doc] cookbook: Keep the Dynamo-only --freeze-gc-after-init off SGLang-router workers (#62545)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [903652d](https://github.com/sgl-project/sglang/commit/903652d507a16e5196236ac674d0bdeb0097c8a7)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-29T01:33:48Z
- **提交信息**: [Refactor] mem_cache: Size draft KV directly from live draft ModelRunners (#62390)

### [edc2b7e](https://github.com/sgl-project/sglang/commit/edc2b7eaf1e090c380c925dbe25b21ebb5a1685a)

- **作者**: qiuhongchen
- **时间**: 2026-12-29T01:31:57Z
- **提交信息**: [Perf] [NPU] glm5_next: Support online W8A8 INT8 quantization for KDA projections (#58809)

### [52942e5](https://github.com/sgl-project/sglang/commit/52942e53144199a3fd47c9f7f6e24d4876e9b167)

- **作者**: Ziru
- **时间**: 2026-12-29T01:31:39Z
- **提交信息**: [CI] [CPU] UT: Add Nightly Test (Xeon) for Deepseek-OCR-2 model accuracy (#55899)

Co-authored-by: Niu Ziru <niuziru@a4bf018d3341.jf.intel.com>

### [234fce5](https://github.com/sgl-project/sglang/commit/234fce5648a79a34d839a834a40f88d31747ddfc)

- **作者**: ashwini rathi
- **时间**: 2026-12-29T01:19:55Z
- **提交信息**: [CI] [Intel] ci/xpu: Run the 10 slowest XPU test files only in scheduled runs (#62215)

### [88f7038](https://github.com/sgl-project/sglang/commit/88f70381d283187c530020ef47294870759ecf6a)

- **作者**: Yichi Zhang
- **时间**: 2026-12-29T01:11:15Z
- **提交信息**: [Fix] swa: Add concurrency-aware SWA pool floor for default hybrid splits (#60183)

### [56e7e12](https://github.com/sgl-project/sglang/commit/56e7e12fe74f03d840904d208dbe522534e148ac)

- **作者**: YAMY
- **时间**: 2026-12-29T01:00:04Z
- **提交信息**: [Fix] pd: Make the last KV send wait for the first-token metadata row (#62631)

With SGLANG_CUSTOM_MEM_POOL=INTRA_NODE_NVLINK the metadata row (first token, bootstrap room) is in GPU memory. The last KV send waited only for the copy of its page numbers, which is recorded before the row is written, so the transfer engine could read the row too early and decode then waited forever. The last send now waits for an event recorded after the row is written.

With SGLANG_DISAGG_PREFILL_POLL_TRANSFERS_WHILE_WAITING=1 (off by default) every start of main stalled. With it off the gap also exists but is short: with 8 ms of extra GPU work before the row write main stalled in 2 of 2 starts and this change in 0 of 2. A row in host memory, the default, takes the same path as before.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-30
**监控日期**: 2026-12-29
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1331
- **最后更新**: 2026-12-29T11:39:36Z

## 提交统计

- **昨日提交总数**: 14
- **提交者数量**: 3
- **主要提交者**: DefTruth, ErnestW2019, Rio Yu

## AI分析总结

# cache-dit 昨日提交分析

## 1. 主要更新类型
- **Bug修复**（约7项）：残差基线保护、NPU FIA 路径返回值、CFG 并行归约、死代码清理。
- **功能新增**（约3项）：FLUX.2 原生 FP8 融合 MLP 支持、跨框架轻量基准测试工具（cache-dit-mini-bench）。
- **CI/测试强化**（约5项）：新增47个测试套件、拆分并行矩阵、共享 CPU 依赖安装 action、解除11个跳过的测试。
- **文档/数据订正**：修正 SeaCache 编译指标的基线归因错误。

## 2. 关键变更点与项目方向的关系
项目目标是打造 PyTorch 原生的 DiT 推理引擎（Cache + 并行 + 量化 + CPU Offload）。本批提交紧密围绕这一目标：
- **FP8 融合与 FLUX.2 适配**（#1623）直接扩展量化能力，覆盖 gate-first、SwiGLU 等 MLP 结构与并行注意力层，带源码指纹守卫与扩展符号预检。
- **残差/原地（in-place）安全**（#1612、#1609、#1616）通过张量 `_version` 检查、快照回滚与预复制流，防止原地算子破坏缓存基线——这是缓存正确性的根基。
- **SeaCache 并行归约**（#1613）修复了 CFG×模型并行混合场景下指标统计落到 WORLD 组的问题，提升并行缓存的准确性。
- **CI 基建重构**（#1611、#1617、#1622）共享依赖 action、矩阵分片、数值断言替换打印测试，使大规模 CPU 回归成为常态。

## 3. 对项目的影响和潜在意义
- 缓存正确性从"依赖约定"升级为"运行时强制检查"，大幅降低静默数据损坏风险。
- 测试覆盖从少数核心套件扩展到54个文件/1007个用例（约6.4分钟），显著提升回归发现能力。
- FLUX.2 FP8 支持使引擎在新模型结构上保持量化优势，增强竞争力。

## 4. 值得关注的技术点
- **Tensor `_version` 守卫 + always_call 快照回滚**：轻量级的原地篡改检测方案。
- **上游源码指纹守卫**：防止 diffusers 等上游变更导致 FP8 融合内核静默失效。
- **基线归因纠偏**：发现 28.289 dB 指标实际对比错误基线，同基线下缓存误差与 eager 一致，且 `mc=0` 编译下位级精确——体现了严谨的基准方法论。
- **共享 composite action 与 base site-packages 复用**：加速 CI、消除工作流漂移。

## 5. 对项目发展的意义
结合 README，cache-dit 主打 Cache、并行、量化、CPU Offload 四大能力。昨日提交呈现出"正确性加固 + 测试基建 + 新模型/量化扩展"三线并进的态势：缓存与 offload 的残差安全体系趋于成熟，CI 覆盖率与可信度大幅提升，FP8 对 FLUX.2 的支持延续了量化路线。这些工作共同为引擎从功能可用走向生产可靠奠定了基础，也反映出项目正通过严格测试与运行时防护建立长期维护的工程护城河。

## 详细提交记录

### [d734674](https://github.com/vipshop/cache-dit/commit/d7346744f7efd9988b452ea22ff407e545119f27)

- **作者**: Rio Yu
- **时间**: 2026-12-29T14:49:36Z
- **提交信息**: fix(attention): return a tensor from the direct NPU FIA path (#1624)

Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>

### [727915d](https://github.com/vipshop/cache-dit/commit/727915defaa5eee11b8b30a362763667eaf3f1a2)

- **作者**: DefTruth
- **时间**: 2026-12-29T14:15:56Z
- **提交信息**: feat(fp8): support FLUX.2 MLP structures in native FP8 fused MLP (#1623)

Add zero-copy gate-first and SwiGLU+concat FP8 producers and FLUX.2 structural passes for plain non-TP Flux2FeedForward and stock-processor Flux2ParallelSelfAttention layers, with upstream source fingerprint guards and atomic preflight on extension symbols.

Closes #1619

### [07e671e](https://github.com/vipshop/cache-dit/commit/07e671ef2ba158863c7e4f2d70302b375ad2b7ad)

- **作者**: DefTruth
- **时间**: 2026-12-29T13:02:26Z
- **提交信息**: fix(cache): guard inferred v2 separate-CFG cadence and share CPU CI install deps (#1622)

- Add v2 inferred enable_separate_cfg cadence guard with explicit provenance tracking and immediate pass/full-stack abort on finish errors.
- Replace print-only TaylorSeer tests with numeric/lifecycle assertions and add CI DMD numeric extrapolation tests (R28).
- Split cache-stability-tests.yml into 3 balanced parallel matrix shards with failure-continuing per-file loops.
- Extract shared composite action .github/actions/install-cpu-deps with base site-packages reuse and einops/accelerate switches, and adopt it across all five CPU test workflows.

### [0779db4](https://github.com/vipshop/cache-dit/commit/0779db44d8eddaccb97b40cbbc92cc78d9764b8b)

- **作者**: DefTruth
- **时间**: 2026-12-29T11:27:47Z
- **提交信息**: docs(skill): add cache-dit-mini-bench for lightweight cross-framework benchmarks (#1621)

Closes #1620

Co-authored-by: DefTruth <qiustudent_r@163.com>

### [6f657cc](https://github.com/vipshop/cache-dit/commit/6f657cc85bf92246449034f8c24d72fd79eb9414)

- **作者**: DefTruth
- **时间**: 2026-12-29T10:50:14Z
- **提交信息**: fix(cache): drop dead offload_utils and ignore empty ModuleLists in find_match_blocks (#1618)

Removes the unused cache_blocks/offload_utils.py dead helper and skips empty ModuleLists in find_match_blocks (R32), with CPU regression tests in test_cache_lifecycle.py and ledger corrections.

### [412bc2d](https://github.com/vipshop/cache-dit/commit/412bc2d9b84fa33afcdef82a7e491a60f46a2efd)

- **作者**: DefTruth
- **时间**: 2026-12-29T10:32:16Z
- **提交信息**: ci(cache): install accelerate in v2 and stability CPU lanes to unskip 11 tests (#1617)

Installs accelerate>=1.0 in cache-v2-tests.yml and cache-stability-tests.yml with a CPU-torch assertion, unlocking 11 previously skipped CPU tests.

### [d375565](https://github.com/vipshop/cache-dit/commit/d3755656987bf57b97a6f55efc1d1d4eb0205827)

- **作者**: DefTruth
- **时间**: 2026-12-29T09:22:05Z
- **提交信息**: fix(cache): address S1/S2 robustness and contract items (R05, R12, R14, R20, R26, R27) (#1616)

Related: #1595

### [f0533ed](https://github.com/vipshop/cache-dit/commit/f0533ed8e5e495b12a722bb1c1fb9aa61fc9414d)

- **作者**: DefTruth
- **时间**: 2026-12-29T05:20:56Z
- **提交信息**: fix(cache): reduce SeaCache indicators over CFG branch MP subgroups (#1613)

Add seacache_cfg_parallel_similarity so hybrid cfg x MP runs on an initialized _flat_mesh (size > 1) reduce SEA indicator statistics over each branch process_group via cfg_parallel_similarity instead of falling back to similarity/comm_group (WORLD when unset). can_cache is mode-agnostic for non-None process_group; seacache_similarity and similarity signatures and non-subgroup paths are unchanged, and separate-CFG reuse steps issue no similarity all_reduce. Flip the R31 SeaCache WORLD pin and add unit plus 4-rank/2-rank Gloo tests in existing CI files without touching workflows.

### [cbf0366](https://github.com/vipshop/cache-dit/commit/cbf036660384b463cf53a245a97ba152538c54bb)

- **作者**: DefTruth
- **时间**: 2026-12-29T05:11:59Z
- **提交信息**: test(ci): count layer executions instead of bitwise output drift in magi2 cache test (#1614)

### [239496e](https://github.com/vipshop/cache-dit/commit/239496eb68591dc5d1944eefda1cb3b8a1940638)

- **作者**: DefTruth
- **时间**: 2026-12-29T04:50:28Z
- **提交信息**: fix(cache): fail closed on block-internal in-place residual baselines in v2 (#1612)

Guard saved V2 residual baselines with tensor _version checks on compute passes that record and preserve history: original_hidden before the Fn residual subtraction (before mark_step_begin/can_cache), and fn_hidden/fn_encoder across each Mn block dispatch window until bn_stored. Raise a clear RuntimeError before consuming corrupted baselines and roll back via the pass snapshot through the always_call hook. Skip inference tensors via torch.is_inference before reading _version; loop-level between-block updates keep existing replay-transport checks. Tests are in test_cache_v2.py (already in CI); no workflow changes.

### [7dfed7d](https://github.com/vipshop/cache-dit/commit/7dfed7d91c0e09b7f4e6c3f9d9fe846268bd8486)

- **作者**: DefTruth
- **时间**: 2026-12-29T04:37:59Z
- **提交信息**: ci(cache): add 47 verified suites to cache-stability-tests.yml (#1611)

Add 47 previously uncovered cache, calibrator, config and block-adapter suites to cache-stability-tests.yml as explicit one-file steps alongside the 7 already on main (including test_cache_v1_inplace.py), install einops>=0.8.1 for adapter suites, and sync the workflow header, CACHE_API_V2 CI notes and skill ledgers. All 54 test files pass in an isolated Python 3.12 venv matching GitHub CI dependencies (torch 2.16.0+cpu, diffusers 0.43.0, transformers 5.27.1, pytest 9.2.0): 1007 passed, 5 conditional skips, ~6.4 min sequential.

### [4024f2e](https://github.com/vipshop/cache-dit/commit/4024f2e9c0d9c3c2b9e8e878ea1b80080780767a)

- **作者**: ErnestW2019
- **时间**: 2026-12-29T03:47:39Z
- **提交信息**: fix(cache): preserve V1 residuals for in-place blocks (#1609)

* fix(cache): preserve V1 residuals for in-place blocks

Clone the pre-Fn and pre-Mn streams before invoking V1 block groups so
in-place blocks cannot mutate the residual baseline through an alias.

Add CPU coverage for all six forward patterns, including real cache hits
and cached-output parity with repeated stock in-place execution.

Closes #1608

* test(cache): cover residual-gated in-place caching

Use slightly varying inputs and a realistic residual threshold to verify
actual cache hits and parity with out-of-place twins for all V1 patterns.
Snapshot the Pattern 4/5 pre-Mn encoder view and register the regression
in the cache-stability CPU workflow.

---------

Co-authored-by: DefTruth <31974251+DefTruth@users.noreply.github.com>

### [c107d09](https://github.com/vipshop/cache-dit/commit/c107d09dcfadaaa40f4db07a8828d6b2d200ed4d)

- **作者**: DefTruth
- **时间**: 2026-12-29T02:50:04Z
- **提交信息**: test(cache): pin SeaCache compile invariants and correct baseline attribution (#1610)

The 28.289 dB FLUX SeaCache compile figure in CACHE_API_V2.md compared against
uncached eager stock, while pure regional compile without cache already differs
from eager stock by 28.316-35.013 dB. Same-baseline measurements show SeaCache's
compile cache error (38.558-41.698 dB) matches eager (38.615-41.994 dB), and
mc=0 under compile is bit-exact with uncached compile, so no runtime change is
needed. Correct the attribution, add compile invariant tests (20 functions /
29 cases) and update the skill coverage ledger.

### [a700842](https://github.com/vipshop/cache-dit/commit/a70084285ab1f028a3bad05ba1395adcf6dd2b41)

- **作者**: DefTruth
- **时间**: 2026-12-29T00:46:13Z
- **提交信息**: ci(cache-v2): run test_normalization_qwen21 in CPU CI and document GPU CI coverage (#1607)

- Add tests/api/test_normalization_qwen21.py as a standalone step in
  cache-v2-tests.yml and sync the header test list.
- Document CPU CI file ownership, the 14-cell manual GPU CI matrix, cache-config
  base-string handling, anti-false-green gates, and PR Check Run / sticky comment
  behavior in CACHE_API_V2.md.
- Refresh the cache v2 coverage matrix CI notes for the new CPU step and the
  14-cell GPU CI / Check Run setup.

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-30
**监控日期**: 2026-12-29
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99844
- **最后更新**: 2026-12-30T02:23:31Z

## 提交统计

- **昨日提交总数**: 119
- **提交者数量**: 80
- **主要提交者**: Haoyang Ping, njh1205, Ritaban Mitra

## AI分析总结

# vLLM 昨日提交分析（共 119 条）

## 一、主要更新类型

- **Bug 修复占比最高（约 45%）**：集中在 KV Offload/Connector、多平台后端（ROCm/XPU/CPU）、Benchmark、多模态与前端领域
- **性能优化（约 25%）**：涉及 MoE、采样、投机解码、Mamba/GB300、多模态预处理与 KV 卸载路径
- **功能新增与模型支持（约 15%）**：KV Connector、Checkpoint 生命周期端点、token 评分模式、Qwen4 原生 tokenizer、PaddleOCR-VL 部署配方、AuxOutput 路由专家返回
- **Rust 前端迭代（约 15%）**：CLI 职责分组、多模态渲染、server 参数共享、依赖治理与工具链升级
- **CI/构建、重构与文档**：KV Offload 模块重组、调度器包迁移、测试稳定性与安全策略修复

## 二、关键变更与项目方向

vLLM 以 "Easy, fast, cheap" 为目标，本批提交高度契合：

- **"Cheap"**：KV Offload 相关提交超过 15 条，涵盖 P2P 同步、DCP 布局、ARC 缓存策略、PP 兼容的文件命名与 canonical 映射、负索引钳位、同步预算拒绝等，表明该子系统正从功能实现迈向生产级健壮性，通过分层存储直接降低显存与部署成本。
- **"Fast"**：多模态 SHM 并行预处理、encoder cache 命中跳过广播、Mamba GDN 原位读取（GB300）、CPU attention kernel 免重建、DeepGEMM JIT 缓存目录预设等，持续压低推理延迟；投机解码（fused multi-step draft、TRTLLM-gen NVFP4 KV、SWA replay 裁剪）进一步提升吞吐。
- **"Easy"**：Rust 前端 /metrics 格式对齐、多模型配置统一、Qwen4 免 trust-remote-code 原生 tokenizer、安全修复（拒绝空多模态标识符、prompt token ID 校验），降低使用门槛并增强生产健壮性。
- **平台广度**：ROCm（MegaMoE MXFP4、hipBLASLt FP8、AITER 权重重排、DSpark gfx942）、XPU（torch 2.16、Triton tile 共享内存、INT4 布局、DeepSymm）、CPU（logits processor）均有更新，延续跨硬件覆盖战略。

## 三、对项目的影响与潜在意义

KV Offload 密集修复与重构表明该模块已进入成熟期，长上下文、多卡流水线（PP）与大规模部署可靠性将显著增强，直接支撑低成本推理承诺。Mamba 混合架构的状态保留与 GDN 门控优化显示 SSM 路线持续深化。Benchmark 修复（流式延迟、HF 吞吐 token 计数）提升性能评估可信度，反哺优化闭环。Rust 前端在 Tokenomics、Kimi K3/Inkling/Phi-3.5-V 多模态兼容等方面持续推进，已成为核心推理之外最活跃的开发面，项目正从推理引擎向包含缓存分层、多前端、多硬件的完整 LLM 服务栈演进。

## 四、值得关注的技术点

- **零 CUDA WeightVault L1 缓存**：替代重型守护进程，优化快速启动路径。
- **FlashInfer batch-invariant MoE 后端与 softmax top-k/p 采样**：批不变性对 RL 训练复现至关重要。
- **mHC pre+RMSNorm 共享内存竞态修复**：GPU 内核正确性隐患，影响面广。
- **KV Offload 与 PP 交互**：跨层/流水线场景下缓存文件布局是易错区，canonical 映射（packed cross-layer KV）设计值得跟进。
- **Mamba 状态一致性**：replay 拒绝 KV 加载时保留本地 Mamba 状态，是混合架构容错的关键边界。
- **供应链安全**：Cargo 新依赖版本要求至少 7 天成熟期，是少见的依赖治理实践。
- **辅助输出正确性**：partial first block 行保留与 CP 下返回路由专家，涉及 AuxOutput 在并行/分块下的语义。
- **设备端预处理**：Kimi-VL 设备端图像归一化、encoder cache 命中跳过广播，体现多模态管线向 GPU 侧下沉。

## 五、对项目发展的整体影响

本批提交映射出 vLLM 三大主线：**KV Offload/Connector 的生产化**、**Rust 前端的独立产品化**、**多硬件平台与混合架构的深度适配**。项目处于典型的"打磨期"——以正确性、平台兼容性和部署友好性为主，激进特性为辅，系统性提升稳定性与性能上限。大量 AI 协作署名（Claude、Codex、vllm-agent）显示开发流程已高度自动化，将加快反馈循环。总体而言，这些提交在不引入颠覆性架构的前提下，为大规模多模态与 RL 训练负载铺路，符合"人人可用的高效 LLM 服务"的长期愿景。

## 详细提交记录

### [0389dcf](https://github.com/vllm-project/vllm/commit/0389dcf6aa53a359538b4a282632cda9d862079f)

- **作者**: Robert Shaw
- **时间**: 2026-12-29T23:37:18Z
- **提交信息**: [Bugfix][Core] Return a retryable error for requests cut off at the shutdown deadline (#75362)

Signed-off-by: Robert Shaw <robertgshaw2@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Nick Hill <nickhill123@gmail.com>

### [3673536](https://github.com/vllm-project/vllm/commit/36735366b89758f294b650bb263e6812f3c41a6b)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-29T22:03:15Z
- **提交信息**: [Core][KV Events] Build BlockStored events from request block ranges (#78662)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [37b2451](https://github.com/vllm-project/vllm/commit/37b2451dfbb028753125338cc8659343f488a291)

- **作者**: aditya27
- **时间**: 2026-12-29T21:23:15Z
- **提交信息**: [Bugfix][Frontend] Count reasoning tokens off the event loop (#70670)

Signed-off-by: Edgeshot@27 <adityakudale2712@gmail.com>

### [a072c12](https://github.com/vllm-project/vllm/commit/a072c124bf6ad490609466d358139f2653c2b32b)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-29T19:19:37Z
- **提交信息**: [ROCm][Perf] Skip the seq_lens D2H sync in the AITER sparse MLA metadata key (#58710)

Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [906ca8b](https://github.com/vllm-project/vllm/commit/906ca8b5d96d600c1d65cbfd2fb1b2640095899b)

- **作者**: Paolo Perrone
- **时间**: 2026-12-29T18:45:07Z
- **提交信息**: [Bugfix][Frontend] Decode each streaming-input chunk after its own prompt (#65269)

Signed-off-by: paoloap <58889145+paoloap-py@users.noreply.github.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: paoloap <58889145+paoloap-py@users.noreply.github.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [da6485b](https://github.com/vllm-project/vllm/commit/da6485b3785bc70bb527b022a890a8a9f6bb58d2)

- **作者**: Tong Liu (刘通)
- **时间**: 2026-12-29T18:44:59Z
- **提交信息**: [Bugfix][KV Offload][P2P] Flush pending server store results on close and abort drain (#73298)

Signed-off-by: Tong Liu <lt20@tsinghua.org.cn>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a73f78e](https://github.com/vllm-project/vllm/commit/a73f78e7e2f522986ebdff2e6b8b20d9344d5c03)

- **作者**: jimmy
- **时间**: 2026-12-29T18:36:58Z
- **提交信息**: [KV Offload] Batch tier lookups for commit and claim (#77736)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Signed-off-by: Jimmyywang <jimmyywang@tencent.com>
Co-authored-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Jimmyywang <jimmyywang@tencent.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [ff5779b](https://github.com/vllm-project/vllm/commit/ff5779bc5714b5fddee841320838712ca873dfdd)

- **作者**: Nicolò Lucchesi
- **时间**: 2026-12-29T18:25:37Z
- **提交信息**: [Perf][Mistral5][DCP] SparseMQA DCP ShardQ, fused multi-step draft CUDA graphs, and sparse_utils alignment fix (#77292)

Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>

### [e90da88](https://github.com/vllm-project/vllm/commit/e90da88736a17a7ad2598c7f494e4778dbfd7de9)

- **作者**: ai-jz
- **时间**: 2026-12-29T18:22:40Z
- **提交信息**: [Bugfix] Set DeepGEMM's JIT cache directory before its first call (#78326)

Signed-off-by: ai-jz <156989844+ai-jz@users.noreply.github.com>

### [131f838](https://github.com/vllm-project/vllm/commit/131f83859807ae90f2cb7aa46f1c9f0d470a85da)

- **作者**: Netanel Haber
- **时间**: 2026-12-29T17:58:09Z
- **提交信息**: [Perf][Model] Overlap expert work with attention and tune Nemotron Shortcut kernels (#77512)

Signed-off-by: Netanel Haber <58652339+netanel-haber@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b416eee](https://github.com/vllm-project/vllm/commit/b416eee25db293d14c6db7d5529fc85420dac1e8)

- **作者**: Nick Hill
- **时间**: 2026-12-29T17:19:51Z
- **提交信息**: [CI][Test] Fix parallel MM SHM renderer tests after token ID validation (#78812)

Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [61a780d](https://github.com/vllm-project/vllm/commit/61a780da7105ca6720080773c1aa3f5762691549)

- **作者**: Juan Pérez de Algaba
- **时间**: 2026-12-29T16:14:20Z
- **提交信息**: [Security] Reject empty multimodal identifiers before scale-out generation (#78702)

Signed-off-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: Codex <noreply@openai.com>

### [ea86506](https://github.com/vllm-project/vllm/commit/ea86506ef9303bb0819624e19d8224cde7035610)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-29T16:11:11Z
- **提交信息**: [KV Offload] Let a cpu.retain lease cover chunks that are stored later (#78550)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [37a335e](https://github.com/vllm-project/vllm/commit/37a335e1d328aa0dc63e008e5a1716dd37a4ed39)

- **作者**: Isotr0py
- **时间**: 2026-12-29T16:03:09Z
- **提交信息**: [Fast Start][Refactor] Replace heavy daemon with zero-CUDA WeightVault L1 cache and rewrite fast start doc (#76924)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Antigravity <noreply@google.com>
Co-authored-by: liusy58 <mg21330037@smail.nju.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8aa32d4](https://github.com/vllm-project/vllm/commit/8aa32d4821aa98f8e441346430c4390f4544e652)

- **作者**: Jade Zheng
- **时间**: 2026-12-29T15:46:34Z
- **提交信息**: [Bugfix][Offloader] Keep host-resident parameters on CPU during weight offloading (#75485)

Signed-off-by: Zheng Shoujian <zheng.shoujian@outlook.com>

### [06d3f12](https://github.com/vllm-project/vllm/commit/06d3f1292bf7e46dffa53b935ea64bf1951c9cf0)

- **作者**: ANKIT KUMAR JHA
- **时间**: 2026-12-29T15:36:50Z
- **提交信息**: [Bugfix][DeepSeek-V4.1] Retain full compressor ring tail under KV transfer with PCP (#78697)

Signed-off-by: ANKIT KUMAR JHA <ankit.k.jha2005@gmail.com>
Co-authored-by: ANKIT KUMAR JHA <ankit.k.jha2005@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Artem Perevedentsev <aperevedents@nvidia.com>

### [dcad9dd](https://github.com/vllm-project/vllm/commit/dcad9dd6f2feb34375bce5709d76b5ac44a5dce8)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-29T15:31:34Z
- **提交信息**: [Bugfix][KV Offload] Move ARC ghost hits to T2 (#78393)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [475170c](https://github.com/vllm-project/vllm/commit/475170c3bae5142c9f96642b96f06955c992961a)

- **作者**: Voss
- **时间**: 2026-12-29T15:28:06Z
- **提交信息**: [Bugfix][KV Offload] Release the last async lookup batch before the worker waits (#78183)

Signed-off-by: jaymedcx <295411800+jaymedcx@users.noreply.github.com>
Co-authored-by: jaymedcx <295411800+jaymedcx@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3693d37](https://github.com/vllm-project/vllm/commit/3693d3723a07f96fa74073d69de5e3d505ca1606)

- **作者**: Ge Zhang
- **时间**: 2026-12-29T15:25:34Z
- **提交信息**: [Tests][KV Offload] Add TP2/TP4 DCP2 canonical mapping byte coverage (#74191)

Signed-off-by: Ge Zhang <65587120+Gwatermelon@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [43e5cb2](https://github.com/vllm-project/vllm/commit/43e5cb2dd93cc00c4a157e15af7d8652a49dd56e)

- **作者**: Bach Nguyen
- **时间**: 2026-12-29T15:20:00Z
- **提交信息**: [CPU] Support custom logits processors in the non-Triton CPU model runner (#70612)

Signed-off-by: Bach Nguyen <nguyentatbach605@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [fe4146a](https://github.com/vllm-project/vllm/commit/fe4146a734ea6233159488d3fb370c71157fb6e8)

- **作者**: Xiaoshuang Wang
- **时间**: 2026-12-29T15:08:48Z
- **提交信息**: [Refactor][ReplaySSM] Share decode planning across Mamba2 and GDN and isolate SSU backend logic (#77955)

Signed-off-by: Icey <1790571317@qq.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Jiangyun Zhu <riverclouds.zhu@qq.com>

### [57f41cb](https://github.com/vllm-project/vllm/commit/57f41cbaf170abb94b41268761cdd2c4d3afddf0)

- **作者**: Hexiang Wang
- **时间**: 2026-12-29T15:07:10Z
- **提交信息**: [ROCm][Perf][DSv4] MegaMoE: MXFP4 activations (A4W4) via --quantization-config.moe.activation (#74869)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5eeeb05](https://github.com/vllm-project/vllm/commit/5eeeb05cf30b3909fd5e66d4575a14ec86f59ce7)

- **作者**: aoshen02
- **时间**: 2026-12-29T15:06:54Z
- **提交信息**: [ROCm][Bugfix][RL] Re-shuffle AITER MegaMoE weights in place and follow live EPLB placement on reload (#78586)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Rohan Potdar <rohan.potdar@amd.com>

### [12ef63c](https://github.com/vllm-project/vllm/commit/12ef63c50aaa58aac1b6bc26b4449e1e33b2afd4)

- **作者**: Hexiang Wang
- **时间**: 2026-12-29T15:01:28Z
- **提交信息**: [DSv4.1][Spec Decode] Skip the SWA-replay-trimmed rows in the final norm and the drafter context K/V (#78197)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [172f93a](https://github.com/vllm-project/vllm/commit/172f93ab8f461ce534e14dac5becb8abc41705a0)

- **作者**: danielafrimi
- **时间**: 2026-12-29T14:47:30Z
- **提交信息**: [Attention][Spec Decode] Use TRTLLM-gen context for non-causal NVFP4 KV (#78783)

Signed-off-by: danielafrimi <45691845+danielafrimi@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2cf11e0](https://github.com/vllm-project/vllm/commit/2cf11e0663cfc6df76b5d6023ff3fbb4adee3fc0)

- **作者**: Or Ozeri
- **时间**: 2026-12-29T14:39:22Z
- **提交信息**: [KV Offload] Move scheduler-side offloading modules into a scheduler package (#77539)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [193a348](https://github.com/vllm-project/vllm/commit/193a348230d423a513942646e74bd935c592954c)

- **作者**: Xinyu Chen
- **时间**: 2026-12-29T14:38:28Z
- **提交信息**: [XPU] Install DeepSymm in Dockerfile.xpu and add has_deepsymm (#78374)

Signed-off-by: Xinyu Chen <xinyu1.chen@intel.com>
Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>

### [bd4e4d9](https://github.com/vllm-project/vllm/commit/bd4e4d992acd791152bcc16e0a1b464947b3b959)

- **作者**: Nova
- **时间**: 2026-12-29T14:24:54Z
- **提交信息**: [Bugfix][Rust Frontend] Match the Python frontend's /metrics format (#78390)

Signed-off-by: novaleolin <136974666+novaleolin@users.noreply.github.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [762cb8c](https://github.com/vllm-project/vllm/commit/762cb8ca5e9d285112acf5d3dab5e6e9fe1d9f97)

- **作者**: stefankoncarevic
- **时间**: 2026-12-29T14:10:18Z
- **提交信息**: [CI][ROCm] Run the EC filesystem tiering tests on ROCm and mirror EC Filesystem Tiering (#78739)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [bb72d6a](https://github.com/vllm-project/vllm/commit/bb72d6a3799ef3e720a10cac108632c1c2959892)

- **作者**: Jinhang Choi
- **时间**: 2026-12-29T13:56:16Z
- **提交信息**: [Bugfix][Quantization] Allow a bare string for NVFP4 KV cache in ModelOpt (#76765)

Signed-off-by: Jinhang Choi <jinhangc@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [ff595ac](https://github.com/vllm-project/vllm/commit/ff595acadf72f8c64e1b7355431aab25bb09d2fc)

- **作者**: Haoyang Ping
- **时间**: 2026-12-29T13:19:34Z
- **提交信息**: [Bugfix][MRV2] Exclude vocabulary padding from sampled-token ranks (#71124)

Signed-off-by: Haoyang Ping <pinghaoyang0324@163.com>
Signed-off-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>
Co-authored-by: Wentao Ye <44945378+yewentao256@users.noreply.github.com>

### [0b7b826](https://github.com/vllm-project/vllm/commit/0b7b826982861f87b93e644d647febc9a176c7d4)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-29T13:09:01Z
- **提交信息**: [Core][KV Cache] Decouple connectors and tests from KV cache internals (#78601)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [3a6e000](https://github.com/vllm-project/vllm/commit/3a6e000943f321ca37ec0ee8d8ebf20bd6b601e0)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-29T12:42:42Z
- **提交信息**: [3/9][byog] Add auto-discovered catalog and single-job spec resolver (#69647)

Signed-off-by: khluu <khluu000@gmail.com>

### [d048060](https://github.com/vllm-project/vllm/commit/d04806072cda19ae37c1dfb2650ad14e48633cbc)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-29T12:42:19Z
- **提交信息**: [2/9][byog] Add result, eval record, and manifest schemas (#69646)

Signed-off-by: khluu <khluu000@gmail.com>

### [e14fc1d](https://github.com/vllm-project/vllm/commit/e14fc1d83988bb88810af62f858af533fbdf05ba)

- **作者**: Tim002
- **时间**: 2026-12-29T12:41:51Z
- **提交信息**: [Spec Decode][Attention] Enable fused multi-step draft decode for FlashInfer XQA (#68196)

Signed-off-by: TimRen01 <HolaTim@hotmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b364579](https://github.com/vllm-project/vllm/commit/b364579afcb3ab38eea0d52110f714cc323d5c89)

- **作者**: Bugen Zhao
- **时间**: 2026-12-29T12:36:19Z
- **提交信息**: [Recipe] Leave the frontend choice to the selector and fix two Rust-refused defaults (#78712)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d01cec9](https://github.com/vllm-project/vllm/commit/d01cec9ce24ef309dcf388f7c9091f404b2c049c)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-29T12:31:36Z
- **提交信息**: [CI][Test] Fix test_render multi-prompt hoist test after P/D prompt-count check (#78751)

Signed-off-by: chaojun-zhang <chaojun.zhang@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [6e31d3f](https://github.com/vllm-project/vllm/commit/6e31d3f7eaac3a3a842136f01cf645d57757d6d2)

- **作者**: Hexiang Wang
- **时间**: 2026-12-29T12:09:30Z
- **提交信息**: [KV Connector][UMBP] Store a prefix hit only where the pool lost it (#78188)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [457c06d](https://github.com/vllm-project/vllm/commit/457c06d8f53ff53c5c1510083d843e119b2da4a1)

- **作者**: Luca Motz
- **时间**: 2026-12-29T11:42:39Z
- **提交信息**: [Bugfix][KV Offload] Write direct-FS files in the CPU row layout (#71981)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [29ccaf3](https://github.com/vllm-project/vllm/commit/29ccaf38bc18c8828a0d61c101b08ecb4562fe0d)

- **作者**: Zhengxu Chen
- **时间**: 2026-12-29T11:38:45Z
- **提交信息**: [RL] Report the weight update state in /weight_info (#71917)

Signed-off-by: Zhengxu Chen <zhxchen17@outlook.com>
Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [7a7489f](https://github.com/vllm-project/vllm/commit/7a7489f1ce64a8ad907985a3709e4cce5b394ce4)

- **作者**: Dylan
- **时间**: 2026-12-29T11:36:13Z
- **提交信息**: [Rust Frontend][Multimodal] Keep the per-model settings in one table (#78721)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [921a86a](https://github.com/vllm-project/vllm/commit/921a86a02bbd555d9cb08439bd23fbcf57205d40)

- **作者**: Hexiang Wang
- **时间**: 2026-12-29T11:33:10Z
- **提交信息**: [Bugfix][EPLB] Keep a speculative draft in its default placement under initial_placement (#78204)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [84f02bc](https://github.com/vllm-project/vllm/commit/84f02bc313f5528b6157fb9cb807b95eb8f8ce2c)

- **作者**: Ge Zhang
- **时间**: 2026-12-29T11:30:24Z
- **提交信息**: [KV Offload] Enable canonical layout portability for DCP (#74558)

Signed-off-by: Ge Zhang <65587120+Gwatermelon@users.noreply.github.com>
Signed-off-by: Andy-swag <andytxcai@gmail.com>
Co-authored-by: Andy-swag <andytxcai@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7718b6c](https://github.com/vllm-project/vllm/commit/7718b6cd7d24bf63973a28d33de0787ca8f8251c)

- **作者**: Zhu Lei
- **时间**: 2026-12-29T11:28:09Z
- **提交信息**: [Bugfix][Renderer] Validate prompt token IDs in BaseRenderer._process_tokens (#77459)8

Signed-off-by: Zhu Lei <woicyou@gmail.com>
Signed-off-by: kabishou11 <123629497+kabishou11@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ff3deb0](https://github.com/vllm-project/vllm/commit/ff3deb0f37d841db27fe0977c7f6059db62d2d71)

- **作者**: Lucas Wilkinson
- **时间**: 2026-12-29T11:26:21Z
- **提交信息**: [Bugfix][Kernel] Fix a shared-memory race in the mHC pre + RMSNorm kernel (#77412)

Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [e4c648f](https://github.com/vllm-project/vllm/commit/e4c648fdd06d86946a1c1280384c6f3536e86387)

- **作者**: Amit Etelis
- **时间**: 2026-12-29T11:21:53Z
- **提交信息**: [KV Connector] Support range loads in the native CPU OffloadingConnector (#77456)

Signed-off-by: Amit Etelis <78765897+AmitEtelis@users.noreply.github.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d43e204](https://github.com/vllm-project/vllm/commit/d43e20445614e7675f5e4bd720e1323d61aded30)

- **作者**: Yuhan Zhou
- **时间**: 2026-12-29T11:09:03Z
- **提交信息**: [MooncakeConnector][Config] Report and validate Mooncake settings per worker (#78209)

Signed-off-by: Yuhan Zhou <zhouyuhan_@outlook.com>
Co-authored-by: Codex <noreply@openai.com>

### [c03654c](https://github.com/vllm-project/vllm/commit/c03654c001a1a5fd15600c34a30de7fbc14f4112)

- **作者**: njh1205
- **时间**: 2026-12-29T11:00:56Z
- **提交信息**: [Feature][Frontend] Mount checkpoint lifecycle endpoints for pooling engines (#75054)

Signed-off-by: njh1205 <122897575+njh1205@users.noreply.github.com>

### [e99e178](https://github.com/vllm-project/vllm/commit/e99e178e39d7bc35d128203ba0e3b86b96458a76)

- **作者**: feih-nv
- **时间**: 2026-12-29T10:45:23Z
- **提交信息**: [Kernel][Batch Invariance] Add FlashInfer batch-invariant bf16 MoE backend (#73632)

Signed-off-by: feih <feih@nvidia.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [f3068dd](https://github.com/vllm-project/vllm/commit/f3068dd7bc7eb2628c27b719caae32db0ee792d3)

- **作者**: Dylan
- **时间**: 2026-12-29T10:19:18Z
- **提交信息**: [Rust Frontend][gRPC] Send encoded images to a remote worker (#73098)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f7066de](https://github.com/vllm-project/vllm/commit/f7066dee6f35f837377e03a86d4567a06f3a90c1)

- **作者**: Robert Shaw
- **时间**: 2026-12-29T10:07:28Z
- **提交信息**: [Bugfix][KV Transfer] Free prefill blocks when /inference/v1/generate rejects a request (#78543)

Signed-off-by: Robert Shaw <robertgshaw2@gmail.com>

### [82001fd](https://github.com/vllm-project/vllm/commit/82001fda81914c4208944a4c839a1ef8909f2841)

- **作者**: Ylean
- **时间**: 2026-12-29T10:06:30Z
- **提交信息**: [Perf][Multimodal] Batch LFM3 audio encoding for stacked input features (#78695)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>

### [8c0310e](https://github.com/vllm-project/vllm/commit/8c0310e5b47e3f817a4bb873bd8540bf503c3c5d)

- **作者**: ygr9237
- **时间**: 2026-12-29T09:54:14Z
- **提交信息**: [Feature][Frontend] Allow token-only generative scoring with --skip-tokenizer-init (#74512)

Signed-off-by: ygr9237 <152075046+ygr9237@users.noreply.github.com>

### [201dd9c](https://github.com/vllm-project/vllm/commit/201dd9cbe0cbb72a39ef249b040061f28c0efb1c)

- **作者**: LeiYang
- **时间**: 2026-12-29T09:28:57Z
- **提交信息**: [Bugfix][Frontend] Preserve single-chat input in embeddings (#72674)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [ba7111d](https://github.com/vllm-project/vllm/commit/ba7111d197ad2dfc9ddf0a490cb0b887050b0a70)

- **作者**: Thien Tran
- **时间**: 2026-12-29T09:27:52Z
- **提交信息**: [Perf][Ergo] TP8 specialized decode (#78632)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: David Cheung <d7cheung@gmail.com>

### [0869bed](https://github.com/vllm-project/vllm/commit/0869bedb11a78c3ed48ec958da4add33de6dfa96)

- **作者**: Runguo Li
- **时间**: 2026-12-29T09:25:44Z
- **提交信息**: [Bugfix][Multimodal] Fix narrow CHW tensor image sizing (#73266)

Signed-off-by: LiRunGuo <li19107254665@gmail.com>
Signed-off-by: RunguoLi <li19107254665@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [4c94922](https://github.com/vllm-project/vllm/commit/4c94922c45a14bfb8235553e3daa4c3dc9193176)

- **作者**: Yan Ma
- **时间**: 2026-12-29T09:21:27Z
- **提交信息**: [XPU] upgrade to torch 2.16 (#72317)

Signed-off-by: Yan Ma <yan.ma@intel.com>
Signed-off-by: Kunshang Ji <jikunshang95@gmail.com>
Signed-off-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: Kunshang Ji <jikunshang95@gmail.com>
Co-authored-by: Kunshang Ji <kunshang.ji@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ab12574](https://github.com/vllm-project/vllm/commit/ab125749d0468c5740511d194cc8fe69324a2caa)

- **作者**: Hexiang Wang
- **时间**: 2026-12-29T09:20:00Z
- **提交信息**: [ROCm][DSv4.1] Engram HIP VMM host table: find the GPU's NUMA node from its PCI address (#78201)

Signed-off-by: whx-sjtu <xiaowang990929@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [366eafb](https://github.com/vllm-project/vllm/commit/366eafba30bd46244b1a04f0437f3bbe3323cd7d)

- **作者**: Xin Yang
- **时间**: 2026-12-29T09:17:10Z
- **提交信息**: [Perf][MoE] Skip num_tokens_post_padded tensor with naive block assignment (#78579)

Signed-off-by: Xin Yang <xyangx@amazon.com>

### [392f134](https://github.com/vllm-project/vllm/commit/392f1343b91cab2ac0710255432f8f64cb547de5)

- **作者**: Xin Yang
- **时间**: 2026-12-29T09:05:28Z
- **提交信息**: [Perf] Use FlashInfer softmax for top-k/top-p sampling (#76942)

Signed-off-by: Xin Yang <xyangx@amazon.com>

### [b867a75](https://github.com/vllm-project/vllm/commit/b867a75798479016ca90b81676f889564fe37e37)

- **作者**: Yutong Du
- **时间**: 2026-12-29T08:48:10Z
- **提交信息**: [Bugfix][Multimodal] Profile the full image token budget for PaddleOCR-VL (#77363)

Signed-off-by: Yutong Du <xduyuitown@gmail.com>

### [9867e78](https://github.com/vllm-project/vllm/commit/9867e784a8c82b82797b3915410214b01ecc33c1)

- **作者**: LingYi
- **时间**: 2026-12-29T08:42:54Z
- **提交信息**: [Bugfix][Benchmark] Fix standalone dataset statistics plotting (#62292)

Signed-off-by: LingYi <lingyi01525@gmail.com>

### [82ae741](https://github.com/vllm-project/vllm/commit/82ae74116eda6316650df25c4f485f11255a61f0)

- **作者**: ygr9237
- **时间**: 2026-12-29T08:37:21Z
- **提交信息**: [Bugfix][Benchmark] Report streaming latencies with --skip-tokenizer-init (#73951)

Signed-off-by: ygr9237 <152075046+ygr9237@users.noreply.github.com>
Signed-off-by: gzj <gzjsir@outlook.com>
Co-authored-by: gzj <gzjsir@outlook.com>

### [c7e411b](https://github.com/vllm-project/vllm/commit/c7e411ba9cfcca30667c8fa1f0e063d2009c044c)

- **作者**: Sherif Waly
- **时间**: 2026-12-29T08:36:09Z
- **提交信息**: [Bugfix][Core] Preserve local Mamba state when replay rejects a KV load (#73491)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [6874bfb](https://github.com/vllm-project/vllm/commit/6874bfb4e0a7afbf19d3dccd6d8f34c15277c7b9)

- **作者**: lidoraz
- **时间**: 2026-12-29T08:33:44Z
- **提交信息**: [Model] Qwen4: native Python tokenizer, no trust-remote-code (#71879)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Signed-off-by: Isotr0py <2037008807@qq.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: lidoraz <24415274+lidoraz@users.noreply.github.com>
Co-authored-by: Isotr0py <2037008807@qq.com>

### [c802440](https://github.com/vllm-project/vllm/commit/c8024402eeaa2f2798cf0148af2b6a84f1f653a9)

- **作者**: Artem Perevedentsev
- **时间**: 2026-12-29T08:32:48Z
- **提交信息**: [Perf][Mamba] Read the GDN output gate in place in fla_rms_norm_gated (GB300) (#78136)

Signed-off-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: GPT-6.3 Astra <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [56bf42e](https://github.com/vllm-project/vllm/commit/56bf42efc42148560f113db0abf16eb746c536b2)

- **作者**: Maroon Ayoub
- **时间**: 2026-12-29T08:30:53Z
- **提交信息**: [Bugfix][P/D] Reject P/D kv_transfer_params with several prompts (#65063)

Signed-off-by: Maroon Ayoub <mayoub@redhat.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [61d066b](https://github.com/vllm-project/vllm/commit/61d066b94816fce6cce15f50bdbf6537d492fb4c)

- **作者**: Anuj Kakkad
- **时间**: 2026-12-29T08:26:54Z
- **提交信息**: [Bugfix][Benchmark] Count generated tokens in Hugging Face throughput runs (#70739)

Signed-off-by: Anuj Kakkad <anujkkakkad@gmail.com>

### [5259aa0](https://github.com/vllm-project/vllm/commit/5259aa0aff8e73ccce547c7593114587bc0e1727)

- **作者**: Hexiang Wang
- **时间**: 2026-12-29T08:22:03Z
- **提交信息**: [ROCm][Perf] Run fp8 DCP cprr MLA verify at 96 native heads when AITER supports it (#64969)

### [b6e47bc](https://github.com/vllm-project/vllm/commit/b6e47bcd5bded11498d8edc812df5aa8600d1529)

- **作者**: Ritaban Mitra
- **时间**: 2026-12-29T08:21:29Z
- **提交信息**: [Bugfix][API] Materialize tool_calls in TokenizeChatRequest to fix unpicklable ValidatorIterator (#57738) (#57814)

Signed-off-by: Ritaban Mitra <ritabanmitra99@gmail.com>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>

### [f282d18](https://github.com/vllm-project/vllm/commit/f282d18616a32554275a26774ba8f38fbf221e38)

- **作者**: Kira
- **时间**: 2026-12-29T08:18:27Z
- **提交信息**: [Platform][Sleep Mode] Expose sleep-mode allocator lookup on Platform (#78082)

Signed-off-by: Kira Yamato <floatlibai@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bf8bc15](https://github.com/vllm-project/vllm/commit/bf8bc156b93698592ab45f13631b4b5d478700e9)

- **作者**: lzglzglzg-stack
- **时间**: 2026-12-29T08:12:45Z
- **提交信息**: [Perf][CPU][Kernel] Avoid unnecessary rebuilds of CPU attention kernels (#75684)

Signed-off-by: Zhigang Li <zgli4002@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d4d63d6](https://github.com/vllm-project/vllm/commit/d4d63d6ed69306619adcbe93dd72eb596b4e2312)

- **作者**: wangyu-dev
- **时间**: 2026-12-29T07:55:33Z
- **提交信息**: [Perf][MM] Parallelize online multimodal preprocessing with thread-safe SHM sender cache (#75195)

Signed-off-by: wangyu.cole <wangyu.cole@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Codex <noreply@openai.com>

### [e53b9dc](https://github.com/vllm-project/vllm/commit/e53b9dc8b8d8af6b38601e4e096b653bacf783d0)

- **作者**: xiangdong
- **时间**: 2026-12-29T07:51:55Z
- **提交信息**: [XPU][CI] Fix test collection failures caused by AMD-specific Kimi K3 imports (#78614)

Signed-off-by: zengxian <xiangdong.zeng@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c7de313](https://github.com/vllm-project/vllm/commit/c7de313f739d6addeb097b166a2aa6928c6478fe)

- **作者**: Thien Tran
- **时间**: 2026-12-29T07:51:43Z
- **提交信息**: [CI/Build] Fix flaky top-k logprob comparison in the aux output window test (#78676)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [4a2c723](https://github.com/vllm-project/vllm/commit/4a2c723e0c5d83b5d08f5632f4e572add4d4c86a)

- **作者**: Ankit Raj
- **时间**: 2026-12-29T07:34:06Z
- **提交信息**: [Bugfix][KV Offload] Direct FS: name files by the whole model's layers so the scheduler finds them under PP (#76503)

Signed-off-by: Ankit1478 <119005879+Ankit1478@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b4b289f](https://github.com/vllm-project/vllm/commit/b4b289ff647c7c404febd86d65b79a701c7a28d5)

- **作者**: renndong
- **时间**: 2026-12-29T07:13:33Z
- **提交信息**: [Rust Frontend][Perf] Decode multiple images in parallel (#78524)

Signed-off-by: Mingliang Liu <liumingliang.dev@bytedance.com>
Co-authored-by: TRAE CLI <traecli@bytedance.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [80d1086](https://github.com/vllm-project/vllm/commit/80d108615ac22b9d12c4d9b6ef932ca818ab703c)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-29T07:11:08Z
- **提交信息**: [XPU] Fit Triton prefill attention tile into XPU shared memory (#78545)

Signed-off-by: chaojun-zhang <chaojun.zhang@intel.com>
Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a53184d](https://github.com/vllm-project/vllm/commit/a53184d84132082def855e4723b051e38253f4ac)

- **作者**: Zhengxu Chen
- **时间**: 2026-12-29T07:04:43Z
- **提交信息**: [RL] Let trainers retry start_weight_update and finish_weight_update by weight_version (#71902)

Signed-off-by: Zhengxu Chen <zhxchen17@outlook.com>
Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Signed-off-by: nataliekung <4054699+nataliekung@users.noreply.github.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: nataliekung <4054699+nataliekung@users.noreply.github.com>

### [e516606](https://github.com/vllm-project/vllm/commit/e5166063234ba0b71e9d6bec8bafd9a89ad9e627)

- **作者**: Jee Jee Li
- **时间**: 2026-12-29T07:01:23Z
- **提交信息**: [CI/Build] Isolate dtype in K2 RoPE and AITER warmup tests (#78651)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [5221f63](https://github.com/vllm-project/vllm/commit/5221f63fc755e4f0760dfbd7d597de9b72479d26)

- **作者**: Bugen Zhao
- **时间**: 2026-12-29T06:57:53Z
- **提交信息**: [Rust Frontend] Require a 7-day minimum age for new Cargo dependency versions (#77628)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Sonnet 5.6 <noreply@anthropic.com>

### [2b46463](https://github.com/vllm-project/vllm/commit/2b464631ec4847f718bdd103425e5669e9c0c360)

- **作者**: Bugen Zhao
- **时间**: 2026-12-29T06:47:19Z
- **提交信息**: [Rust Frontend] Group `vllm-rs` commands by responsibility (#77174)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [00b5499](https://github.com/vllm-project/vllm/commit/00b54999ad9d25f01b000db4793d20f0c3022ed0)

- **作者**: Bugen Zhao
- **时间**: 2026-12-29T06:47:19Z
- **提交信息**: [Rust Frontend] Share `vllm-cmd` server arguments with applications that supply an `Llm` (#77173)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [dcc6023](https://github.com/vllm-project/vllm/commit/dcc602301eef42d086ba6b37409d8c904cb6f977)

- **作者**: sssqqeer
- **时间**: 2026-12-29T06:41:04Z
- **提交信息**: [KV Offload] Make StepResult decodable from msgpack (#77237)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [82b1863](https://github.com/vllm-project/vllm/commit/82b186332050086d6d5abc711168eef352d83d9a)

- **作者**: Xun Sun
- **时间**: 2026-12-29T06:21:23Z
- **提交信息**: [KV Connector][HF3FS] Move per-operation logs to DEBUG (#78659)

Signed-off-by: Xun Sun <UNIDY2002@outlook.com>

### [ddea90d](https://github.com/vllm-project/vllm/commit/ddea90d775392ef69844606a0f16a1df1dbc43c8)

- **作者**: ygr9237
- **时间**: 2026-12-29T06:14:05Z
- **提交信息**: [Perf][KV Offload] Skip pending probes on async lookup shutdown (#78382)

Signed-off-by: gzj <gzjsir@outlook.com>
Co-authored-by: gzj <gzjsir@outlook.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bcea28b](https://github.com/vllm-project/vllm/commit/bcea28bb061a370b5b10f3d0a47c11a9ee8ea29f)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-29T06:10:46Z
- **提交信息**: [KV Offload] Recommit a waiting load plan without rechecking pinned keys (#77510)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Guan-Ming Chiu <105915352+guan404ming@users.noreply.github.com>
Co-authored-by: Or Ozeri <or@ozery.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e48a631](https://github.com/vllm-project/vllm/commit/e48a6315fb225a65fdf0c48f84c0754207944c97)

- **作者**: zhanglt
- **时间**: 2026-12-29T05:38:22Z
- **提交信息**: [Bugfix][KV Offload] Clamp recorded offload hit to Core-adopted tokens (#77624)

Signed-off-by: Zolento <70933672+Zolento@users.noreply.github.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bae96c0](https://github.com/vllm-project/vllm/commit/bae96c0435d85d4ed271a42720a19b2ffd0db1c8)

- **作者**: ErinYin
- **时间**: 2026-12-29T05:34:49Z
- **提交信息**: [Bugfix][Rust Frontend] Support Kimi K3 continue_final_message (#76168)

Signed-off-by: ErinYin <liang.yin@daocloud.io>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [046b39d](https://github.com/vllm-project/vllm/commit/046b39df756f85813907351f3ecfdb2d64c95c2a)

- **作者**: JimmyMeng
- **时间**: 2026-12-29T05:34:26Z
- **提交信息**: [KV Offload] Support canonical mappings for packed cross-layer KV caches (#77424)

Signed-off-by: Mengmj <34678846+Mengmj@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3558890](https://github.com/vllm-project/vllm/commit/35588900ab838d2bddbf2fa991cb3ca32a96eb61)

- **作者**: Jungjun Hur
- **时间**: 2026-12-29T05:28:25Z
- **提交信息**: [Bugfix][KV Offload] Clamp negative start index in _sliding_window_keys (#78286)

Signed-off-by: jjhur <soss3264@gmail.com>
Co-authored-by: Antigravity <antigravity@google.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8ee006d](https://github.com/vllm-project/vllm/commit/8ee006d55e5d74eff0147cd3990e08391dd17998)

- **作者**: zjq6
- **时间**: 2026-12-29T05:24:45Z
- **提交信息**: [Bugfix][KV Offload] Fail closed on custom head-slot layouts in canonical mapping (#76733)

Signed-off-by: mlk <1046174559@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [490dce9](https://github.com/vllm-project/vllm/commit/490dce9d0f0276adfda61273a196adba7b66fe49)

- **作者**: Bugen Zhao
- **时间**: 2026-12-29T05:22:37Z
- **提交信息**: [Rust Frontend] Update Cargo dependencies 2026-12-21 (#77776)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: Yiming Huang <180679470+Viror-Huang@users.noreply.github.com>
Co-authored-by: Juan Pérez de Algaba <jperezde@redhat.com>
Co-authored-by: samuelMathewCyriac <345770171+samuelMathewCyriac@users.noreply.github.com>

### [9bfc444](https://github.com/vllm-project/vllm/commit/9bfc4447cc21b7bfcf8bb8c7758fc4d3806e333b)

- **作者**: Bugen Zhao
- **时间**: 2026-12-29T05:22:37Z
- **提交信息**: [Rust Frontend] Print the actual value when test assertions fail (#77629)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Sonnet 5.6 <noreply@anthropic.com>

### [587d756](https://github.com/vllm-project/vllm/commit/587d756614d4b2be5c5c1233267e6b193d8d1bf0)

- **作者**: Bugen Zhao
- **时间**: 2026-12-29T05:22:37Z
- **提交信息**: [Rust Frontend] Bump the Rust toolchain to 1.101 (#77627)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [efa1d3b](https://github.com/vllm-project/vllm/commit/efa1d3bab0a351dfc4af8a68c53d1b30f5b54656)

- **作者**: Jiahui Deng
- **时间**: 2026-12-29T05:18:14Z
- **提交信息**: Make test_metrics_counts deterministic with ignore_eos (#77113)

Signed-off-by: djh95 <dengjiahui95@gmail.com>

### [cb71fc1](https://github.com/vllm-project/vllm/commit/cb71fc1bbe006e8f3608a0b2be956bb9deb9a0ac)

- **作者**: cjackal
- **时间**: 2026-12-29T05:17:12Z
- **提交信息**: [Frontend][Rust Frontend] Tokenomics - return thinking tokens in Anthropic Messages usage (#77281)

Signed-off-by: cjackal <44624812+cjackal@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [843e190](https://github.com/vllm-project/vllm/commit/843e190d120e3c42dd22be00370284cbdc710cb1)

- **作者**: Dylan
- **时间**: 2026-12-29T05:05:44Z
- **提交信息**: [Rust Frontend][Multimodal] Keep Inkling 2's transparent pixels off white (#78085)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [938f41e](https://github.com/vllm-project/vllm/commit/938f41eaa1931e00b4fc2dbc68a78973e89060b0)

- **作者**: Dylan
- **时间**: 2026-12-29T05:05:21Z
- **提交信息**: [Rust Frontend][Multimodal] Tokenize Phi-3.5-V text around images like HF (#78086)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c8bbeed](https://github.com/vllm-project/vllm/commit/c8bbeed6eb411cfc4407e806ba36c539db4bb6aa)

- **作者**: Sergeev Vladislav
- **时间**: 2026-12-29T05:02:13Z
- **提交信息**: [Perf][KV Offload] Skip store selection when no group can advance (#77496)

Signed-off-by: vsergeev <sergeev.vladislav2000@yandex.ru>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bad9164](https://github.com/vllm-project/vllm/commit/bad91646bd9ceabc486e4596db9fc5e82f590155)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-29T04:56:50Z
- **提交信息**: [Bugfix][KV Offload] Reject sync_load_budget_bytes for FSOffloadingSpec (#77973)

Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [36859f7](https://github.com/vllm-project/vllm/commit/36859f7df5f12b31faca26340ded292d4b49725c)

- **作者**: ai-jz
- **时间**: 2026-12-29T04:49:59Z
- **提交信息**: [Bugfix][Parser] Fix where Kimi K3 reasoning ends with stop strings and quoted markers (#60655)

Signed-off-by: ai-jz <ai-jz@users.noreply.github.com>
Signed-off-by: ai-jz <156989844+ai-jz@users.noreply.github.com>
Co-authored-by: ai-jz <ai-jz@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7b09444](https://github.com/vllm-project/vllm/commit/7b0944402a97b1381f3bc3e7b12c4e76a346b8eb)

- **作者**: Bugen Zhao
- **时间**: 2026-12-29T04:44:03Z
- **提交信息**: [Rust Frontend] Spell floats as Python does in native renderers (#77784)

Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [26a57d9](https://github.com/vllm-project/vllm/commit/26a57d98e4e088ec5ccba0d55e5ca7d187d60bf6)

- **作者**: Guan-Ming Chiu
- **时间**: 2026-12-29T04:34:54Z
- **提交信息**: [Perf][MM] Skip broadcasting inputs on encoder cache hits (#74693)

Signed-off-by: Guan-Ming (Wesley) Chiu <105915352+guan404ming@users.noreply.github.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e0612ac](https://github.com/vllm-project/vllm/commit/e0612acea4b8f8e2d0eb33c6a23dfd8a6f7c36a5)

- **作者**: sssqqeer
- **时间**: 2026-12-29T04:34:34Z
- **提交信息**: [Bugfix][EC] Stop leaking the CPU encoder cache region with Ray (#78499)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7dcee5c](https://github.com/vllm-project/vllm/commit/7dcee5ca350969fcb5b0a634d3008a5db080e0ed)

- **作者**: Luca Motz
- **时间**: 2026-12-29T04:29:52Z
- **提交信息**: [Bugfix][KV Offload] Name stored files by the pipeline layer split (#77660)

Signed-off-by: Luca Motz <luca.motz@icloud.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [10049ef](https://github.com/vllm-project/vllm/commit/10049ef6849e9e4cd05f35bd2d2734df532aba8b)

- **作者**: Jee Jee Li
- **时间**: 2026-12-29T04:20:13Z
- **提交信息**: [Bugfix][MoE] Run MXFP4 experts as stored in FlashInfer CuTeDSL MegaMoE and support SiTU (#78472)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [30d694b](https://github.com/vllm-project/vllm/commit/30d694bdba1249f035631b2d3694852f47e0a21f)

- **作者**: aoshen02
- **时间**: 2026-12-29T03:28:57Z
- **提交信息**: [Bugfix][AuxOutput] Keep the rows of a partial first block until they are emitted (#78596)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [435d0b6](https://github.com/vllm-project/vllm/commit/435d0b6e032d4b4f36589b93774c0b8d806c1bef)

- **作者**: Yutong Du
- **时间**: 2026-12-29T02:32:33Z
- **提交信息**: [Recipe] Fix full-page parsing setup for PaddleOCR-VL 1.5 and 1.6 (#78430)

Signed-off-by: Yutong Du <xduyuitown@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fff51e8](https://github.com/vllm-project/vllm/commit/fff51e869145969291116a4972e393ad7cfb08bb)

- **作者**: Yutong Du
- **时间**: 2026-12-29T02:32:18Z
- **提交信息**: [Recipe] Add a deployment recipe for PaddleOCR-VL-1.8 (#78189)

Signed-off-by: Yutong Du <xduyuitown@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4dafedf](https://github.com/vllm-project/vllm/commit/4dafedfdf2a146b946500bb99a07ae3b3d65bab1)

- **作者**: Jasper Jiapeng Pei
- **时间**: 2026-12-29T02:21:32Z
- **提交信息**: [Doc] Fix register_oot examples that raise TypeError (#75775)

Signed-off-by: Jiapeng Pei <jiapeng.pei22@gmail.com>
Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>

### [001a766](https://github.com/vllm-project/vllm/commit/001a766dfad3a9e17c48e2ec32db34a4ca198455)

- **作者**: frida-andersson
- **时间**: 2026-12-29T02:07:41Z
- **提交信息**: [Bugfix][ROCm] Pad K to 64 in the hipBLASLt per-token FP8 linear kernel (#69501)

Signed-off-by: Frida Andersson <fanderss@amd.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>

### [9e75549](https://github.com/vllm-project/vllm/commit/9e755498934071aca9a85bec6e66616e000c5186)

- **作者**: sssqqeer
- **时间**: 2026-12-29T02:02:33Z
- **提交信息**: [CI] Fix render local file test on the Rust frontend after #75470 (#78542)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [5520801](https://github.com/vllm-project/vllm/commit/5520801f0f03eb20cfc756946d179c37d4ab5453)

- **作者**: Tiantian Qiao
- **时间**: 2026-12-29T01:57:01Z
- **提交信息**: [Bugfix][XPU] Respect packed zero-point layout in the Torch INT4 linear kernel (#76268)

Signed-off-by: Tiantian Qiao <220252156@seu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [72e72a4](https://github.com/vllm-project/vllm/commit/72e72a4bfb9ab2ed5d6dffca296517380bb93f6a)

- **作者**: xaguilar-amd
- **时间**: 2026-12-29T01:51:54Z
- **提交信息**: [ROCm][Bugfix][Kimi-K3.1] Let the DSpark draft start on gfx942 (label fused MLA fp8 outputs as e4m3fnuz) (#67507)

Signed-off-by: Xavier Aguilar <xavier.aguilarfruto@amd.com>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Simon Danielsson <70206058+simondanielsson@users.noreply.github.com>
Co-authored-by: akii96 <aakif.nawaz@amd.com>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7b01715](https://github.com/vllm-project/vllm/commit/7b01715d52355c32f2d13d0e758206c8f777b773)

- **作者**: aoshen02
- **时间**: 2026-12-29T01:44:50Z
- **提交信息**: [KV Connector][MooncakeStore] Add opt-in canonical_kv for only_restores_canonical_kv (#78584)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [bf69380](https://github.com/vllm-project/vllm/commit/bf69380b3c5b0439741231c61ebb547e59727bea)

- **作者**: Milk Feng
- **时间**: 2026-12-29T01:31:14Z
- **提交信息**: [MM] Support device-side image normalization for Kimi-VL (#73301)

Signed-off-by: MilkFeng <milkfeng666@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [afef606](https://github.com/vllm-project/vllm/commit/afef60639ded2f70969809d9d745e26d6392e138)

- **作者**: Artem Perevedentsev
- **时间**: 2026-12-29T01:24:46Z
- **提交信息**: [Bugfix][KV Connector] Avoid unbounded padding and scan in KV checksum chunking (#78564)

Signed-off-by: Artem Perevedentsev <aperevedents@nvidia.com>
Co-authored-by: Vadim Gimpelson <156319763+vadiklyutiy@users.noreply.github.com>

### [76c1b65](https://github.com/vllm-project/vllm/commit/76c1b658fd48bfc76ebb2e4e9919658d7173d52e)

- **作者**: Sherif Waly
- **时间**: 2026-12-29T00:29:20Z
- **提交信息**: [Feature][AuxOutput] Return routed experts with prefill context parallelism (#71836)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>
Signed-off-by: QiuChunshuo <chunshuoq@gmail.com>
Signed-off-by: Qiu Chunshuo <chunshuoq@gmail.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: QiuChunshuo <chunshuoq@gmail.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-30
**监控日期**: 2026-12-29
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8700
- **最后更新**: 2026-12-30T02:23:29Z

## 提交统计

- **昨日提交总数**: 43
- **提交者数量**: 31
- **主要提交者**: Vates, Xinghao Huang, Lisa W.

## AI分析总结

## vllm-omni 昨日提交分析（43 条）

### 1. 主要更新类型
- **Bug 修复占绝对主体**（约 28 条），覆盖实时对话、语音、视频流、Diffusion、内存回收等
- **模型新增与适配**（约 8 条）：MAGI-2、MiniCPM-o 5.5/4.5
- **CI/构建优化**（约 7 条）
- **文档更新**（约 5 条）：README 公告、recipe YAML、硬件 profile

### 2. 关键变更点及与项目方向的关系
- **MiniCPM-o 5.5 day-0 支持**：从 README 公告、recipe 配置到 Ascend 启动修复、KV cache 预算、CUDA graph 默认开启形成完整闭环，体现项目"day-0 支持新模型"的核心卖点。
- **MAGI-2 模型落地**：新增模型实现、XPU/MUSA 硬件 profile、验证覆盖文档与配方，扩展多模态模型矩阵。
- **实时双工（Realtime/Duplex）稳定性**：修复 cancel 与响应生命周期竞争、工具调用失败后会话恢复、前序 item 删除解析等问题，直接服务于"omni 模型在线服务"的可靠性目标。
- **资源泄漏治理**：释放 NIXL/Mooncake 未读传输 buffer、Mori sender 查询，属于服务端长稳运行的关键。
- **Diffusion 统一加载重构**：组件目录与 tensor manifest、checkpoint 读取保护，为多组件模型加载打基础。
- **多硬件覆盖**：Ascend 910B/950DT、NPU mindiesd 升级、双 RTX 6000D、XPU/MUSA，契合"cheap serving for everyone"的普惠定位。

### 3. 对项目的影响和潜在意义
- 大量 cancel/中断/工具调用边界修复显著提升生产级长会话可靠性，减少会话卡死与资源耗尽。
- day-0 模型支持节奏强化了社区对该项目跟进速度的信任，利于生态采用。
- CI 去抖、按测试类型路由 GPU、精简无效基准，降低维护成本、加快合并速度。
- 内存与传输 buffer 回收将直接改善高并发下的 OOM 风险与吞吐稳定性。

### 4. 值得关注的技术点
- **并发状态机竞态**：`awaiting_response` 清理、response.done 时序、软中断后的 completion/history 提交跳过，展示了实时流式协议实现的复杂度。
- **KV cache 预算管理**：MiniCPM-o 5.5 双卡 KV 分配、Ascend K-step cache 布局测试。
- **CUDA graph + pipelined speech** 默认启用，是 duplex 性能优化的信号。
- **分布式 Diffusion**：多 rank 分组 chunk 步调与失败请求状态回收。
- **异步 worker 去忙等**、浮点帧 float32 转换、Python 3.13 audioop 兼容等细节质量提升。

### 5. 对项目发展的整体影响
结合 README"人人可用的易、快、便宜 omni 模型服务"愿景，这批提交表明项目正从功能扩张期转向**生产就绪期**：一边保持 day-0 模型与多硬件（Ascend/NPU/XPU/MUSA）的广度，一边集中攻坚实时双工会话、内存回收与 Diffusion 加载的深度稳定性。这种"广度 + 稳定性"并进的节奏，将增强其作为开源 omni 服务引擎在多模态推理市场的竞争力，也为后续更大规模的并发与更多模态（视频流、语音对话）商用场景奠定基础。

## 详细提交记录

### [1588450](https://github.com/vllm-project/vllm-omni/commit/1588450c5eb89ad5d6827d4c22f6a9ae36e339a9)

- **作者**: Hongsheng Liu
- **时间**: 2026-12-29T19:40:22Z
- **提交信息**: [Doc] Add MiniCPM-o 5.5 day-0 support announcement to README (#13329)

Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>

### [6c3f633](https://github.com/vllm-project/vllm-omni/commit/6c3f6331e040aa671ebccfebe75180690f1b8b59)

- **作者**: Zhongyu Yang
- **时间**: 2026-12-29T17:39:53Z
- **提交信息**: [Bugfix] Keep a finished response's item when response.cancel lands during the closing events (#13056)

Signed-off-by: yangzhongyu <yangzhongyu@modelbest.cn>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: yangzhongyu <yangzhongyu@modelbest.cn>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [e9bff3b](https://github.com/vllm-project/vllm-omni/commit/e9bff3bbe1213cc35a8365a66753c62be6206e45)

- **作者**: 我叫不路
- **时间**: 2026-12-29T16:48:50Z
- **提交信息**: [Bugfix] Clear awaiting_response on correlated response.create error in DuplexToolRunner (#12712)

Signed-off-by: bulu <wojiaobulu@gmail.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [d96979e](https://github.com/vllm-project/vllm-omni/commit/d96979e661d4b6ff55d608e3203b6163aed4dcaa)

- **作者**: Zhang Rui
- **时间**: 2026-12-29T16:29:41Z
- **提交信息**: [Bugfix] Check QKV shard completeness when loading LingBot-World weights (#13118)

Signed-off-by: 2003ZhangR <287350313+2003ZhangR@users.noreply.github.com>
Co-authored-by: 2003ZhangR <287350313+2003ZhangR@users.noreply.github.com>

### [2c6e52b](https://github.com/vllm-project/vllm-omni/commit/2c6e52be5359b7aa66f1744244cb7e62e4622b4d)

- **作者**: Yufeng He
- **时间**: 2026-12-29T16:12:34Z
- **提交信息**: [Bugfix] Release unread NIXL payloads when a request finishes (#13106)

Signed-off-by: Yufeng He <40085740+he-yufeng@users.noreply.github.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [bcfe120](https://github.com/vllm-project/vllm-omni/commit/bcfe120936500e4052b6be278ad0142b4f626439)

- **作者**: jackgogo360
- **时间**: 2026-12-29T16:05:24Z
- **提交信息**: [Bugfix][Realtime] Resolve live predecessor item when previous_item_id is deleted during tool calls (#12824)

Signed-off-by: jackgogo360 <273587865+jackgogo360@users.noreply.github.com>
Signed-off-by: natureofnature <wzliu@connect.hku.hk>
Co-authored-by: jackgogo360 <273587865+jackgogo360@users.noreply.github.com>
Co-authored-by: natureofnature <wzliu@connect.hku.hk>

### [2c157f8](https://github.com/vllm-project/vllm-omni/commit/2c157f8094c69a18c67fe081deb266a9b6bd844c)

- **作者**: Lisa W.
- **时间**: 2026-12-29T15:52:17Z
- **提交信息**: [Bugfix][Duplex] Keep chat pictures from breaking live sessions (#12962)

Signed-off-by: Lisa W. <44722468+lisawocado@users.noreply.github.com>

### [2bd0c5b](https://github.com/vllm-project/vllm-omni/commit/2bd0c5b4a87b4959456b92277a202e94048cf37a)

- **作者**: Arun Khatua
- **时间**: 2026-12-29T15:49:57Z
- **提交信息**: [Bugfix][Speech] Avoid resetting emitted_samples on sparse empty chunks in cumulative_audio mode (#12551)

Signed-off-by: arun-khatua <khatua462@gmail.com>

### [b8a226e](https://github.com/vllm-project/vllm-omni/commit/b8a226ed9315a3bceda07293efdbaa154bc8a8db)

- **作者**: Jicheng Li
- **时间**: 2026-12-29T15:25:46Z
- **提交信息**: [Bugfix] Query the per-request Mori sender when transfer size is missing (#12473)

Signed-off-by: Jicheng Li <17228089+Li-Jicheng@users.noreply.github.com>
Signed-off-by: Li-Jicheng <17228089+Li-Jicheng@users.noreply.github.com>
Co-authored-by: Jicheng Li <17228089+Li-Jicheng@users.noreply.github.com>
Co-authored-by: NATURE <wzliu@connect.hku.hk>

### [fabb58a](https://github.com/vllm-project/vllm-omni/commit/fabb58a28aed6c5b9ccb044dccc6ba2ebf2b2a5d)

- **作者**: Vates
- **时间**: 2026-12-29T15:10:39Z
- **提交信息**: [Bugfix][Duplex] Let AURA continue after a tool call fails or is cancelled (#13156)

Signed-off-by: hsrxr <92035162+hsrxr@users.noreply.github.com>

### [70ee89d](https://github.com/vllm-project/vllm-omni/commit/70ee89db2c11b5a8e50754bb00e10de8b6bf45c9)

- **作者**: Isotr0py
- **时间**: 2026-12-29T14:57:04Z
- **提交信息**: [Doc] Add MiniCPM-o 5.5 recipe YAML (#13315)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>
Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [ddabdd2](https://github.com/vllm-project/vllm-omni/commit/ddabdd2c998f0046b61f7eaf74b3c7de308681d1)

- **作者**: amy-why-3459
- **时间**: 2026-12-29T14:56:59Z
- **提交信息**: [Hardware][Ascend] Fix MiniCPM-o 5.5 Thinker startup and enable optional Flow replay (#13228)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [5cf4759](https://github.com/vllm-project/vllm-omni/commit/5cf4759ef1c5e43ff29b6c1edbf2faf8c1368624)

- **作者**: amy-why-3459
- **时间**: 2026-12-29T14:01:14Z
- **提交信息**: [Bugfix] Give the MiniCPM-o 5.5 turn Thinker room for KV cache on two RTX 6000D GPUs (#13260)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [bd1c72c](https://github.com/vllm-project/vllm-omni/commit/bd1c72c6e32aa6c847f14bc0e49ea618d194a61a)

- **作者**: zzh
- **时间**: 2026-12-29T12:44:15Z
- **提交信息**: [Bugfix][Diffusion] Avoid busy-waiting after async worker results (#13188)

Signed-off-by: zzh <67720593+BLANKETusers@users.noreply.github.com>
Co-authored-by: HowYoung0202 <zhy2212764914@163.com>

### [092f0f1](https://github.com/vllm-project/vllm-omni/commit/092f0f1a3e1ea9778abd463743e37dea266722ef)

- **作者**: Xingchen Li
- **时间**: 2026-12-29T12:20:53Z
- **提交信息**: [Bugfix][Diffusion] Coordinate multi-rank grouped chunk steps and retire failed request state (#12870)

Signed-off-by: 李星辰 <lixingchen@lixingchendeMac-Mini.local>
Signed-off-by: bupt-lxc <lxc983@bupt.edu.cn>
Co-authored-by: 李星辰 <lixingchen@lixingchendeMac-Mini.local>

### [e745d7a](https://github.com/vllm-project/vllm-omni/commit/e745d7a27141b8db346d801284b3fc82623b39a3)

- **作者**: amy-why-3459
- **时间**: 2026-12-29T12:10:34Z
- **提交信息**: [CI/Build] Fix the MiniCPM-o Ascend K-step cache layout test (#13294)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [a3ed4cf](https://github.com/vllm-project/vllm-omni/commit/a3ed4cfb2207c9fcdad644c178794d48ef4ed38d)

- **作者**: tanhaoan333
- **时间**: 2026-12-29T12:08:12Z
- **提交信息**: [CI/Build] Wait for the Qwen3-Omni duplex visual capture submission (#12976)

Signed-off-by: tanhaoan333 <tanhaoan@huawei.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [2608cce](https://github.com/vllm-project/vllm-omni/commit/2608ccead2959664447545f81990fd91b6eb9be4)

- **作者**: HEAVYWOOD
- **时间**: 2026-12-29T12:04:57Z
- **提交信息**: [Bugfix][Core] Reclaim unread Mooncake transfer buffers on request release (#13098)

Signed-off-by: heavywood <124867707+HEAVY-WOOD@users.noreply.github.com>
Co-authored-by: NATURE <wzliu@connect.hku.hk>

### [e8e6c1d](https://github.com/vllm-project/vllm-omni/commit/e8e6c1ddff5a16315bfd924283ffa7b0e0d3e6a8)

- **作者**: Keyichen
- **时间**: 2026-12-29T10:05:38Z
- **提交信息**: [Bugfix][Video Stream] Skip completion and history commit after soft interrupt (#12452)

Signed-off-by: KeBbboy <1328142689@qq.com>
Co-authored-by: Claude Code <noreply@anthropic.com>

### [03fc5b5](https://github.com/vllm-project/vllm-omni/commit/03fc5b510e571e8d39646fd071e219aad431ffb5)

- **作者**: wangyu
- **时间**: 2026-12-29T09:39:59Z
- **提交信息**: [CI/Build] Retire Qwen3-Omni random benchmarks from NPU and AMD nightly CI (#13256)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [a87664f](https://github.com/vllm-project/vllm-omni/commit/a87664fb5a2617a58fc3a4d14073ab93f052e7ec)

- **作者**: NingLee
- **时间**: 2026-12-29T09:38:40Z
- **提交信息**: [Bugfix][Realtime] Emit response.done when cancel lands before response task starts (#12987) (#13013)

Signed-off-by: NingLee <ning.lee@outlook.com>

### [18be9bc](https://github.com/vllm-project/vllm-omni/commit/18be9bc1f3d082e1babb4f6ac796b75782c34d6b)

- **作者**: LinQi
- **时间**: 2026-12-29T09:25:01Z
- **提交信息**: [CI/Build] Deflake cancelled server worker exit guard test (#13077)

Signed-off-by: linqi <wkw4399xs@gmail.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [7dfd356](https://github.com/vllm-project/vllm-omni/commit/7dfd356af749a5795c3065c869c212c34383e93a)

- **作者**: Krishna Bairagi
- **时间**: 2026-12-29T09:13:32Z
- **提交信息**: [BugFix] Cast floating tensor frames to float32 before .numpy() in _normalize_frames (#12792)

Signed-off-by: Krishna Bairagi <krishnabairagi2001@gmail.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [3337182](https://github.com/vllm-project/vllm-omni/commit/333718286ecb36263a1c7ffa0e6025b67a9cdf5c)

- **作者**: Yufeng He
- **时间**: 2026-12-29T08:39:44Z
- **提交信息**: [Bugfix] Match audioop G.711 fallback encoding on Python 3.13+ (#12585)

Signed-off-by: Yufeng He <40085740+he-yufeng@users.noreply.github.com>

### [5637f71](https://github.com/vllm-project/vllm-omni/commit/5637f71e44cb1d3514065507da66488c6fa20339)

- **作者**: amy-why-3459
- **时间**: 2026-12-29T07:37:26Z
- **提交信息**: [Hardware][Ascend] Fix MiniCPM-o 4.5 serving on a single Ascend 950DT (#13116)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [85bf73b](https://github.com/vllm-project/vllm-omni/commit/85bf73ba1c9cd428ebe640201781e17fb92f39c1)

- **作者**: DarkMatter
- **时间**: 2026-12-29T06:58:44Z
- **提交信息**: [NPU] Bump mindiesd from 3.3.4 to 3.4.0 in NPU requirements (#13245)

Signed-off-by: DarkMatter9527 <1376576122@qq.com>

### [e79e9fb](https://github.com/vllm-project/vllm-omni/commit/e79e9fb4e1a8324a539e5209cf14c2aee934e1f0)

- **作者**: SYLAR
- **时间**: 2026-12-29T06:50:16Z
- **提交信息**: [Doc] Add XPU and MUSA profiles and show MAGI-2 validation coverage (#13239)

Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Signed-off-by: WeiQing Chen <40507679+david6666666@users.noreply.github.com>
Co-authored-by: WeiQing Chen <40507679+david6666666@users.noreply.github.com>

### [8d3ae24](https://github.com/vllm-project/vllm-omni/commit/8d3ae24786bcd361f5105adc456742bb107628d1)

- **作者**: cui
- **时间**: 2026-12-29T06:04:54Z
- **提交信息**: [Bugfix][Nemotron VoiceChat] Preserve prewarmed speaker-prompt length for duplex native talker (#12835)

Signed-off-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [27899ec](https://github.com/vllm-project/vllm-omni/commit/27899ec33bc062f4adc0e55ef938af5401edeca4)

- **作者**: WeiQing Chen
- **时间**: 2026-12-29T05:13:00Z
- **提交信息**: [Doc] Align MAGI-2 Ascend launch settings and surface XPU and MUSA guides (#13251)

Signed-off-by: WeiQing Chen <40507679+david6666666@users.noreply.github.com>

### [61f3260](https://github.com/vllm-project/vllm-omni/commit/61f3260a663daf849b1f28e69a9f91404d0b3e3f)

- **作者**: Isotr0py
- **时间**: 2026-12-29T04:57:23Z
- **提交信息**: [Doc] Fix model name typo in MAGI-2 recipes (#13262)

Signed-off-by: Isotr0py <Isotr0py@outlook.com>

### [447f51b](https://github.com/vllm-project/vllm-omni/commit/447f51b325db30e8a15c3a1bb3ad25005248242a)

- **作者**: Hongsheng Liu
- **时间**: 2026-12-29T04:33:36Z
- **提交信息**: docs(README): add MAGI-2 day-0 support announcement to Latest News (#13268)

Signed-off-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>

### [3c4fb11](https://github.com/vllm-project/vllm-omni/commit/3c4fb1174fb6e513456490064950cd21e5889210)

- **作者**: wangyu
- **时间**: 2026-12-29T04:17:51Z
- **提交信息**: [CI/Build] Keep weekly CUDA Ready E2E jobs running when another job fails (#13252)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [e345bb2](https://github.com/vllm-project/vllm-omni/commit/e345bb2b435c6e1a974dbcb9cbc636009bf69d3c)

- **作者**: Anjie Hou
- **时间**: 2026-12-29T03:36:23Z
- **提交信息**: [Core][Diffusion] Guard checkpoint reads during model structure construction (#12797)

Signed-off-by: specture724 <specture724@gmail.com>

### [f184658](https://github.com/vllm-project/vllm-omni/commit/f184658962af3137378930010b1e0d13b630ee35)

- **作者**: amy-why-3459
- **时间**: 2026-12-29T03:16:41Z
- **提交信息**: [Model] Default to CUDA graphs and pipelined speech for MiniCPM-o 5.5 duplex (#13183)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [5f2666b](https://github.com/vllm-project/vllm-omni/commit/5f2666b580a6a7dbc9f6b9732b69e8ec96660977)

- **作者**: kunkun
- **时间**: 2026-12-29T03:15:15Z
- **提交信息**: [Model] Keep SparkStreamer-H3 audio and video KV history aligned (2/5) (#13207)

Signed-off-by: kunkunblueberry <kunkunblueberry@gmail.com>

### [73e5242](https://github.com/vllm-project/vllm-omni/commit/73e5242395ee3fac207e39b51bef78c4217b023e)

- **作者**: wangyu
- **时间**: 2026-12-29T03:13:09Z
- **提交信息**: [CI/Build] Skip default Buildkite CI for recipe images and model YAML (#13247)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [1da27be](https://github.com/vllm-project/vllm-omni/commit/1da27be4e9b461165f9c1a7f9ca8a13cb1a23d7f)

- **作者**: Jintao Xu
- **时间**: 2026-12-29T03:10:10Z
- **提交信息**: [Bugfix] Trigger SequentialOffloadHook in MiniMaxH3ImagePipeline._encode_text() (#12380)

Signed-off-by: xujintao <2199272090@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [42c3859](https://github.com/vllm-project/vllm-omni/commit/42c38596fd97a100f2e8fca6d74bf2b48a2c3bb0)

- **作者**: wangyu
- **时间**: 2026-12-29T03:09:17Z
- **提交信息**: [CI/Build] Move CPU-safe Ready tests off GPUs and route small diffusion tests to L4 (#13100)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [7a23451](https://github.com/vllm-project/vllm-omni/commit/7a23451f537f92b8f3f7005377de4c081d9f4c86)

- **作者**: Nishant Upadhyay
- **时间**: 2026-12-29T02:58:11Z
- **提交信息**: [Bugfix] Decode the Qwen3-Omni DFlash speech stream as one WAV (#13175)

Signed-off-by: ChandraDvitiyah <181839458+ChandraDvitiyah@users.noreply.github.com>
Co-authored-by: ChandraDvitiyah <181839458+ChandraDvitiyah@users.noreply.github.com>

### [c4ae66d](https://github.com/vllm-project/vllm-omni/commit/c4ae66d61b79359426bee4c1d8afcbedf36d836a)

- **作者**: SYLAR
- **时间**: 2026-12-29T02:28:37Z
- **提交信息**: [Model] Add MAGI-2  (#13235)

Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Co-authored-by: Jiangyangzi <jiangyangzi@mthreads.com>
Co-authored-by: princepride <wangzhipeng628@gmail.com>

### [5fdc1f0](https://github.com/vllm-project/vllm-omni/commit/5fdc1f0eea532bc38558758b32196cfc325227c8)

- **作者**: Anjie Hou
- **时间**: 2026-12-29T02:18:46Z
- **提交信息**: [Core][Diffusion] Build component catalogs and tensor manifests for unified loading (#12796)

Signed-off-by: specture724 <specture724@gmail.com>

### [1a1507a](https://github.com/vllm-project/vllm-omni/commit/1a1507ae92b1c9655242978b50d95244d676ec63)

- **作者**: Xinghao Huang
- **时间**: 2026-12-29T01:21:24Z
- **提交信息**: [Bugfix] Chat: return only the function named in tool_choice (#13034)

Signed-off-by: jacobhuang <33238333+JacobHuang91@users.noreply.github.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [6c2e8f3](https://github.com/vllm-project/vllm-omni/commit/6c2e8f33066693880377822e3c290903005432e4)

- **作者**: Peipei
- **时间**: 2026-12-29T01:16:05Z
- **提交信息**: [Hardware][Ascend] Integrate MindIE-SD FusedMoE for Vidu S3 Pro (#12716)

Signed-off-by: booker123456 <51022443+booker123456@users.noreply.github.com>
Signed-off-by: Peipei <51022443+booker123456@users.noreply.github.com>

---
