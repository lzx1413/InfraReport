# GitHub Stars 合并报告 - 2026-12-13

**合并日期**: 2026-12-14
**监控日期**: 2026-12-13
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


**报告日期**: 2026-12-14
**监控日期**: 2026-12-13
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2345
- **最后更新**: 2026-12-14T03:12:40Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-14
**监控日期**: 2026-12-13
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3093
- **最后更新**: 2026-12-14T08:51:09Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-14
**监控日期**: 2026-12-13
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35107
- **最后更新**: 2026-12-14T08:40:30Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-14
**监控日期**: 2026-12-13
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39819
- **最后更新**: 2026-12-14T09:23:53Z

## 提交统计

- **昨日提交总数**: 70
- **提交者数量**: 39
- **主要提交者**: metamergebot, Xinyuan Tong, Matthew Yeung

## AI分析总结

# SGLang 昨日提交合并分析

## 一、主要更新类型
昨日共 70 个提交，整体呈现**性能优化为主（约 30 条）、Bug 修复次之（约 26 条）**的格局，另有功能新增约 8 条、文档与重构约 6 条。性能优化覆盖投机解码、HiCache、CUDA Graph、MoE、分布式通信等核心路径；修复集中在扩散模型、HiCache/PP 流水线、NPU/ROCm 兼容性、量化与 CI 稳定性等领域。

## 二、关键变更点与项目方向
- **投机解码深度优化**：EAGLE 验证树多 CTA 采样、top-p bound 拆分、GDN 压缩提交等，直接强化"Fast inference"核心目标。
- **KV 缓存与显存管理重构**：MLA prefill 图捕获与 post-capture KV sizing 系列落地，以及基于实测最差形状重放动态设定 KV headroom（系列 1/6）、线性注意力 scratch 迁移，体现系统性内存优化。
- **HiCache 与 PD 分离**：CTA 配额化 KV 加载、Mamba 状态预取、PD DCP Mooncake 描述符构建，强化长上下文与预填充/解码分离服务能力。
- **MoE 并行扩展**：允许 FlashInfer CuTe DSL 下混合 EP+TP 标准 dispatch，提升专家并行与张量并行组合的灵活性。
- **多硬件平台**：NVIDIA（Blackwell/SM120/NVFP4）、AMD（MI355X、ROCm profiler 支持 rocprofv3 区域化采样与 ROCTx Resume/Pause）、NPU（Ascend MXFP4 稀疏 MLA）全面覆盖。
- **功能新增**：Mori 控制面版本化协议、pi05 RTC 指导、radix-tree 构建为 Rust rlib、DeepSeek-V4 压缩插件。
- **安全与重构**：orjson RCE 替换为 meteorjson；引入统一 LogitsLayout 契约、benchmark 下传 options 并清理死代码、AMD/NDP 部署文档与 cookbook 重组。

## 三、值得关注的技术点
- **Rust 化趋势**：radix-tree 核心向 Rust 迁移，兼顾性能与安全性。
- **基于 worst-shape replay 的动态内存预算**：以实测重放替代静态估算分配 KV 缓存，是较新颖的资源管理思路。
- **混合 EP+TP dispatch**：在底层同时利用两种并行策略，对 MoE 推理性能有潜在显著影响。
- **多 CTA / stream-ordered copy** 等 GPU 编程模式频繁出现，调度粒度持续细化。
- **AI 辅助开发显著**：大量提交带 Claude/Copilot/Cursor 系列 Co-authored-by 签名，AI 编程助手已深度融入内核级开发流程。

## 四、对项目发展的影响
结合 README 中"Fast inference for LLMs and multimodal models"的定位，昨日提交呈现**三线并进**格局：一是通过投机解码、MoE 融合、CUDA Graph 压榨单机推理性能；二是通过 HiCache、PD 分离、Mori 协议强化大规模分布式服务；三是通过多硬件后端与扩散模型支持拓宽生态。修复类提交减少运行时崩溃、增强生产可靠性，接口重构降低后续开发耦合成本，标注 "(1/6)" 的系列提交也预示持续的改进节奏。总体而言，这批工作为 SGLang 从单一推理引擎演进为覆盖多硬件、多模态的高性能推理基础设施，同时提供了性能护城河与平台广度的实质支撑。

## 详细提交记录

### [42783e2](https://github.com/sgl-project/sglang/commit/42783e2dfaafb7f53327d5e7b8edc7368d38147f)

- **作者**: Chunan Zeng
- **时间**: 2026-12-13T22:36:58Z
- **提交信息**: [Perf] dspark: Split the eager verify accept over a TP2 group, keep verify logits as vocab shards (#51604)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Tri Dao <daominhtri0503@gmail.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [578933c](https://github.com/sgl-project/sglang/commit/578933c1fc99c60b74955dd2c1fa47a1274c2c01)

- **作者**: Zhang, Jiejing
- **时间**: 2026-12-13T22:15:41Z
- **提交信息**: [Doc] [AMD] glm-5.2: PD disaggregation on MI355X with the SGLang router (#57359)

Signed-off-by: Jiejing Zhang <jiejizha@smc300x-ccs-aus-a16-19.prov.aus.ccs.cpe.ice.amd.com>
Co-authored-by: Jiejing Zhang <jiejizha@smc300x-ccs-aus-a16-19.prov.aus.ccs.cpe.ice.amd.com>

### [75fada6](https://github.com/sgl-project/sglang/commit/75fada637fd9141390a92472be39bcf2640ad312)

- **作者**: YAMY
- **时间**: 2026-12-13T20:03:54Z
- **提交信息**: [Perf] disagg: Build PD DCP Mooncake descriptors from NumPy runs (#50953)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8dfdf30](https://github.com/sgl-project/sglang/commit/8dfdf30cb32ba4903ada30d64a888fe5b6345ca3)

- **作者**: YAMY
- **时间**: 2026-12-13T19:56:30Z
- **提交信息**: [Perf] [NVIDIA] qwen3.8: Fuse MoE finalize with the shared-expert gate (#46632)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [ff653c0](https://github.com/sgl-project/sglang/commit/ff653c03d7b5d60839b632cef92fac8493cfd2c9)

- **作者**: YAMY
- **时间**: 2026-12-13T19:55:04Z
- **提交信息**: [Perf] spec: compute the compact verify support's top-p bound in two split-row launches (#51054)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [19d076e](https://github.com/sgl-project/sglang/commit/19d076e8fc57fdf138d901d13e3769e618084bab)

- **作者**: YAMY
- **时间**: 2026-12-13T19:54:58Z
- **提交信息**: [Perf] graph: stage graph inputs through a copy plan cached per destination (#51055)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [3bf34c4](https://github.com/sgl-project/sglang/commit/3bf34c4c2a318029ed1e4d940c99ee4315b3a89f)

- **作者**: YAMY
- **时间**: 2026-12-13T19:54:51Z
- **提交信息**: [Perf] spec: add a tiled GDN ReplaySSM compact commit (#51053)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [4e27c75](https://github.com/sgl-project/sglang/commit/4e27c7564d3a91cc79457fe2543508ebfd1eb3c9)

- **作者**: YAMY
- **时间**: 2026-12-13T19:54:45Z
- **提交信息**: [Perf] hicache: run the per-layer HiCache KV load on a configurable CTA quota (#51062)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [06a69db](https://github.com/sgl-project/sglang/commit/06a69dbac101ab1c6cd48adb90e726bd86800cca)

- **作者**: YAMY
- **时间**: 2026-12-13T19:54:39Z
- **提交信息**: [Perf] hicache: fetch a host-only Mamba state beside its anchor's in-flight load (#51058)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9c3ce47](https://github.com/sgl-project/sglang/commit/9c3ce47fae9ba3d739ecbfe88ff3c62a799bc3d7)

- **作者**: YAMY
- **时间**: 2026-12-13T19:54:32Z
- **提交信息**: [Perf] forward: build a text-only extend batch's mrope rows on the device (#51056)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [571bb5b](https://github.com/sgl-project/sglang/commit/571bb5b1329adfe60f19be39a52314d3f083d4fb)

- **作者**: YAMY
- **时间**: 2026-12-13T19:54:26Z
- **提交信息**: [Perf] spec: sample the EAGLE verify tree over multiple CTAs (#51051)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [c6bc55a](https://github.com/sgl-project/sglang/commit/c6bc55aca97376442cfcc36c8189650d5f6eb666)

- **作者**: YAMY
- **时间**: 2026-12-13T19:54:20Z
- **提交信息**: [Perf] hicache: back Mamba side-state rows up with a stream-ordered copy (#51059)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [9b03b25](https://github.com/sgl-project/sglang/commit/9b03b2505d44fa9fffd3fd67312e69d20a105394)

- **作者**: Wenbo Jiang
- **时间**: 2026-12-13T19:52:20Z
- **提交信息**: [Feat] pd: Speak a versioned control-plane wire format on Mori (#55921)

### [5e96e20](https://github.com/sgl-project/sglang/commit/5e96e20bba01a6c3b1bd19b821b1d7f785c2d69c)

- **作者**: YAMY
- **时间**: 2026-12-13T19:50:48Z
- **提交信息**: [Fix] hicache: Drain cache-mode PP storage queues only up to what every stage has received (#52890)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d11d491](https://github.com/sgl-project/sglang/commit/d11d4916496b0fa9807c00076c6e9dc99dce7779)

- **作者**: YAMY
- **时间**: 2026-12-13T19:50:41Z
- **提交信息**: [Fix] disaggregation: Stage a PP prefill's KV by position when the peers report no layer ids (#52741)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d306bf3](https://github.com/sgl-project/sglang/commit/d306bf356fc7a0b872e4676d54717d3b815f6211)

- **作者**: YAMY
- **时间**: 2026-12-13T19:50:32Z
- **提交信息**: [Fix] pp: Send async host messages with RecordFunctions off so a profiler stop has nothing to wait (AsyncPP 2/9) (#52197)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [91d36ad](https://github.com/sgl-project/sglang/commit/91d36adc14569a29f756ab86a733e15ef7bf1f42)

- **作者**: Shubham Garg
- **时间**: 2026-12-13T19:13:41Z
- **提交信息**: [Fix] realtime: Preserve omitted transcription settings in partial updates (#49824)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [e01f043](https://github.com/sgl-project/sglang/commit/e01f043a54f0aed1fbfe0f55f8eed352ef6f0774)

- **作者**: labAxiaoming
- **时间**: 2026-12-13T19:08:23Z
- **提交信息**: [Fix] quantization: Skip FP8 requantization for identical scales (#54703)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [8c1079d](https://github.com/sgl-project/sglang/commit/8c1079ddd3a019992ddaafb9f3d9d317b7b85565)

- **作者**: zijiexia
- **时间**: 2026-12-13T18:41:24Z
- **提交信息**: [Perf] torch_symm_mem: Per-device all-reduce cutoff and size-based kernel choice (#56148)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [ee864f1](https://github.com/sgl-project/sglang/commit/ee864f1505004e4e79c765a008f57052fd410a30)

- **作者**: ChihTsungLu
- **时间**: 2026-12-13T17:47:42Z
- **提交信息**: [Feat] diffusion/pi05: Accept RTC guidance in action requests (#54704)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [151b85d](https://github.com/sgl-project/sglang/commit/151b85ded4c3f940c9599452f9b38c9645066b88)

- **作者**: Shuwen Wang
- **时间**: 2026-12-13T17:35:32Z
- **提交信息**: [Fix] server-args: Preserve eager prefill headroom with DP attention (#57689)

### [c6f81ca](https://github.com/sgl-project/sglang/commit/c6f81ca05f7b9206508f0852ced55e63a1875575)

- **作者**: Shuwen Wang
- **时间**: 2026-12-13T17:31:46Z
- **提交信息**: [Fix] mamba: Preserve prompt-tail checkpoints after prefix forks (#54989)

### [868c44b](https://github.com/sgl-project/sglang/commit/868c44b4615d42a6037ac34746fbd6212762101d)

- **作者**: Mick
- **时间**: 2026-12-13T17:28:47Z
- **提交信息**: [Fix] Diffusion: Keep auto residency consistent on cold Hub caches (#55145)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2625ee0](https://github.com/sgl-project/sglang/commit/2625ee05a9f6a08deca157e253d96fd62b0e3ee9)

- **作者**: CrazyCoder
- **时间**: 2026-12-13T15:56:59Z
- **提交信息**: [Fix] kvcache: Skip reserved slot 0 writes in fused_fp8_qkv_kv_cache (#57045)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [4629df2](https://github.com/sgl-project/sglang/commit/4629df29925d11b4aed97e41f2eaaa82d917cebe)

- **作者**: Richard Wang
- **时间**: 2026-12-13T15:43:32Z
- **提交信息**: [Doc] cookbook: Reorganize sidebar and add interactive model directory (#54831)

Co-authored-by: Mick <mickjagger19@icloud.com>
Co-authored-by: Yihao Wang <42559837+AgainstEntropy@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1701a43](https://github.com/sgl-project/sglang/commit/1701a43de02ab1263f40779a5cf6f3182c1628bf)

- **作者**: Mick
- **时间**: 2026-12-13T15:29:40Z
- **提交信息**: [Fix] diffusion: Enforce local media paths and action image budgets (#57139)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Codex <codex@localhost>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [f72400b](https://github.com/sgl-project/sglang/commit/f72400b109d31d7c79241ca1c27b264b8f46fd9c)

- **作者**: Mick
- **时间**: 2026-12-13T15:29:01Z
- **提交信息**: [Fix] diffusion: Run mixed-dtype component uses on dtype copies (#57424)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f1509bb](https://github.com/sgl-project/sglang/commit/f1509bb953d283334a9470b377a6689e2a1abadd)

- **作者**: Mick
- **时间**: 2026-12-13T15:27:10Z
- **提交信息**: [Fix] diffusion: Keep permanent layerwise layers on the device when parking (#57558)

Co-authored-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d9d4eab](https://github.com/sgl-project/sglang/commit/d9d4eabbdbb0270af17645baf64e4d9d80f0391e)

- **作者**: Mick
- **时间**: 2026-12-13T15:25:30Z
- **提交信息**: [Fix] diffusion: Gate the Ulysses copy-engine transport on a delivered peer write (#57586)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1b5b534](https://github.com/sgl-project/sglang/commit/1b5b534b96e781445383baf7dbeebfb4e1bcefa9)

- **作者**: lihaoming45
- **时间**: 2026-12-13T14:20:35Z
- **提交信息**: [Doc] [NPU] deepseek-v4-flash/v4.1-flash: Document DSpark Compact and HiCache deployment (#45554)

Co-authored-by: unclezhou486 <1543130456@qq.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [ab05fea](https://github.com/sgl-project/sglang/commit/ab05fea25404536bca1ccf261797c613a36f9fa9)

- **作者**: zijiexia
- **时间**: 2026-12-13T13:16:01Z
- **提交信息**: [Perf] [NVIDIA] minimax_m3: Route and stage the NVFP4 MegaMoE inputs in one launch (#56354)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [4a2dd7d](https://github.com/sgl-project/sglang/commit/4a2dd7dff57c66dd9834d7f2e566fae315d12025)

- **作者**: yz-wqf
- **时间**: 2026-12-13T13:05:12Z
- **提交信息**: [Fix] quant: Serve the DSpark draft's MXFP4 experts of NVFP4 DeepSeek-V4.1 on SM90 and SM120 (#55712)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: BBuf <1182563586@qq.com>

### [5fea990](https://github.com/sgl-project/sglang/commit/5fea9905dae27222d9e315c5e5724c758f0db6f3)

- **作者**: Jimmy Shong
- **时间**: 2026-12-13T12:48:20Z
- **提交信息**: [Chore] codeowners: Add Jiminator for parsing, function calls, and the Anthropic API (#57685)

Co-authored-by: Jimmy Shong <jimmy.shong@mac.attlocal.net>

### [64c4399](https://github.com/sgl-project/sglang/commit/64c4399b1bad2de25af0dab6c047cf09118896d6)

- **作者**: Phạm Phú Lợi
- **时间**: 2026-12-13T12:28:54Z
- **提交信息**: [Fix] deepseek-v4.1: Bind the mHC Sinkhorn residual for torch.compile (#56413)

Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [552113f](https://github.com/sgl-project/sglang/commit/552113fe296b50ec0855d2b2d4ac76287523f6c5)

- **作者**: jwojciechows
- **时间**: 2026-12-13T12:28:11Z
- **提交信息**: [Perf] attention: Use constant split-loop bounds in Triton grouped decode when the loop runs once (#56818)

Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a381ae1](https://github.com/sgl-project/sglang/commit/a381ae1897263f39112ee406876969a39fa45f9b)

- **作者**: Weiliang Liu
- **时间**: 2026-12-13T12:27:16Z
- **提交信息**: [Feat] deepseek-v4: Add compressor_ops plugin binding to low-ratio compression (#56899)

Co-authored-by: weireweire <20922698+weireweire@users.noreply.github.com>
Co-authored-by: Oasis-Git <ayw.sirius19@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [91375a4](https://github.com/sgl-project/sglang/commit/91375a40bad297c9d15158ff90e2659456a401df)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-13T12:23:53Z
- **提交信息**: [Fix] simulator: Install transport hooks before init-pipe schedulers import Scheduler (#57549)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1ced854](https://github.com/sgl-project/sglang/commit/1ced85459bc836f9b0ef7d31f54e4e8d9158d61f)

- **作者**: Jensen
- **时间**: 2026-12-13T10:34:28Z
- **提交信息**: [Fix] [NPU] Mooncake: Set the Ascend device in the Mooncake initialization thread (#55560)

### [261b6a9](https://github.com/sgl-project/sglang/commit/261b6a97384e4a377791fb3477a5f2afb8c94d6b)

- **作者**: Mick
- **时间**: 2026-12-13T09:40:34Z
- **提交信息**: [Fix] VLM: Keep Kimi-K2.5/K3 image preprocessing on the GPU on ROCm (#56165)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [87d1dfe](https://github.com/sgl-project/sglang/commit/87d1dfe05223626f0df3f40b01045fedd2e7b1dc)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-13T09:40:22Z
- **提交信息**: [Fix] tokenizer: Ensure handle loop starts before routed pause/continue control requests (#57502)

### [5cabdac](https://github.com/sgl-project/sglang/commit/5cabdacefb787f4f75c397f57a725df1c3527b44)

- **作者**: Matthew Yeung
- **时间**: 2026-12-13T09:32:32Z
- **提交信息**: [Feat] [AMD] dsa: Add MXFP4 latent KV encoder and Triton sparse MLA readers (#54178)

Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [d4aac9d](https://github.com/sgl-project/sglang/commit/d4aac9d9d2ffb5d01ef2714e90a20ba571493460)

- **作者**: Po-Han Huang (NVIDIA)
- **时间**: 2026-12-13T09:16:53Z
- **提交信息**: [Perf] kimi-k3: Add --shared-experts-dwdp-size for shared-expert DWDP on pure-TP prefill (#54663)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>

### [a01b39a](https://github.com/sgl-project/sglang/commit/a01b39a4334fa4056d83922da6143483445165b7)

- **作者**: Khoa Pham
- **时间**: 2026-12-13T09:05:27Z
- **提交信息**: [Refactor] server-args: Deprecate --enable-shared-experts-attn-tp in favor of --shared-experts-tp-size (#57640)

### [c203e39](https://github.com/sgl-project/sglang/commit/c203e3963ce21f0b73a8d5c492cbc48800e6be5e)

- **作者**: chx96642264
- **时间**: 2026-12-13T08:26:00Z
- **提交信息**: [Fix] [NPU] deterministic: Align flash attention import with renamed operator package (#57484)

### [42735b8](https://github.com/sgl-project/sglang/commit/42735b8442a769dad4c023dfc22d596fa5156911)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-13T08:21:58Z
- **提交信息**: [Refactor] benchmark: Print results from row tables, read /server_info through one helper, and share the stream parsing (#57598)

### [073f64c](https://github.com/sgl-project/sglang/commit/073f64c31893185b23eb86c9aeb626e7bb816409)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-13T08:10:17Z
- **提交信息**: [Perf] [NVIDIA] nemotron_decision: Speed up packed reads on Blackwell (#52625)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Richard Wang <wangrichard08@gmail.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a8b7e35](https://github.com/sgl-project/sglang/commit/a8b7e350163c2bbc3dc731cc8bdeadc84eda74c7)

- **作者**: Pedram Ghazi
- **时间**: 2026-12-13T07:45:48Z
- **提交信息**: [Perf] [AMD] deepseek-v4.1: Run the closed mHC seams through Mega-mHC in prefill (#49283)

Co-authored-by: Sara Tähtinen <sara.tahtinen@silo.ai>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Sara Tähtinen <sara.tahtinen@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>

### [bc7a52b](https://github.com/sgl-project/sglang/commit/bc7a52bfd9575ea49b26d8026576dbdf4c9dd37d)

- **作者**: Sun lnke
- **时间**: 2026-12-13T07:09:33Z
- **提交信息**: [Fix] gemma4: Scope FA4 image masks to sliding-window layers (#51884)

### [fd7ccc0](https://github.com/sgl-project/sglang/commit/fd7ccc000596f907a84eb9b3f038c9101978c482)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-13T06:49:30Z
- **提交信息**: [Feat] mistral-large-4: Model fast paths, tiled SSMax, KV-sharing PP stages and mixed NVFP4/FP8 experts (#56874)

Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [34561f7](https://github.com/sgl-project/sglang/commit/34561f72e25a120deeffc9d973660937e776f8c3)

- **作者**: Mick
- **时间**: 2026-12-13T06:49:15Z
- **提交信息**: [Fix] multimodal: Release a deferred CUDA IPC feature on data-parallel encoder ranks that do not encode it (#57334)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f66768f](https://github.com/sgl-project/sglang/commit/f66768fc428379bbda3324a72c81210062161701)

- **作者**: SeanWeiSean
- **时间**: 2026-12-13T06:23:48Z
- **提交信息**: [Perf] [NVIDIA] moe: Add H20 Triton 3.8.0 MoE configs for Qwen4-35B-A3B (FP8 TP1/2/4, BF16 TP2/4) (#56573)

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### [23e9a9b](https://github.com/sgl-project/sglang/commit/23e9a9b865754b31292ddfaa1c775f2fcadf4b5f)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-13T06:18:24Z
- **提交信息**: [Fix] cuda-graph: Initialize full-backend forward metadata inside prefill CUDA graph capture (#57501)

### [f036414](https://github.com/sgl-project/sglang/commit/f036414a4ee8a8890738b8629e19edb7fedcc0a0)

- **作者**: swh
- **时间**: 2026-12-13T06:18:11Z
- **提交信息**: [Refactor] multimodal_gen: Move Qwen-Image 2.1 onto the shared request-size alignment (#51353)

### [af6ffb8](https://github.com/sgl-project/sglang/commit/af6ffb87aad8a2a79ab0f9cd9d85c359b5143b33)

- **作者**: Yuwei An
- **时间**: 2026-12-13T06:04:49Z
- **提交信息**: [Feat] cuda_graph: Capture MLA prefill graphs up to chunked_prefill_size under post-capture KV sizing (3/6) (#55304)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [62220e5](https://github.com/sgl-project/sglang/commit/62220e5d2852e2ce2c10f02d0e05cb5741a8b411)

- **作者**: metamergebot
- **时间**: 2026-12-13T06:04:27Z
- **提交信息**: [Feat] radix-tree: Build an rlib so other crates can link the tree core (#57490)

Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: Jialin Ouyang <2042962+Jialin@users.noreply.github.com>

### [61ad57d](https://github.com/sgl-project/sglang/commit/61ad57d8f53ec4d51298a2f261eee42ff81346ee)

- **作者**: Cheng Wan
- **时间**: 2026-12-13T05:53:22Z
- **提交信息**: [Refactor] mem_cache: Declare fused-draft layers as draft parts (#57585)

### [3be05b0](https://github.com/sgl-project/sglang/commit/3be05b0654801ffb454fc9b5ac72112ce0d3c0df)

- **作者**: Yuwei An
- **时间**: 2026-12-13T05:46:31Z
- **提交信息**: [Feat] mem_cache: Support post-capture KV sizing for MLA and DSA KV pools (2/6) (#55303)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [51cfbe1](https://github.com/sgl-project/sglang/commit/51cfbe19aa9101d4edbb15d48331b8796481f4d6)

- **作者**: Mick
- **时间**: 2026-12-13T05:14:31Z
- **提交信息**: [Fix] diffusion: Stop the head-group pipeline's output waits from holding an SM while later groups attend (#57176)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [40bb7c2](https://github.com/sgl-project/sglang/commit/40bb7c23fda82de886ad720cfc8607f6cb0ad47d)

- **作者**: caihuali95
- **时间**: 2026-12-13T05:13:57Z
- **提交信息**: [Fix] deps: Replace orjson with meteorjson to avoid its unpatched RCE (#57401)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: hnyls2002 <lsyincs@gmail.com>

### [3b2d857](https://github.com/sgl-project/sglang/commit/3b2d8574ec83c87d7941f3800537fb62a7b12966)

- **作者**: Yuwei An
- **时间**: 2026-12-13T05:11:10Z
- **提交信息**: [Fix] cuda_graph: Keep each breakable-graph output leaf on its own rows (#57408)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a864ac7](https://github.com/sgl-project/sglang/commit/a864ac7985d0b2b06b52d1be769aeb266e332bb2)

- **作者**: Mick
- **时间**: 2026-12-13T05:10:57Z
- **提交信息**: [Fix] diffusion: Release both experts when Cache-DiT is disabled on a dual-transformer model (#57559)

Co-authored-by: WenhaoZhang <42087078+niehen6174@users.noreply.github.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [5f3577b](https://github.com/sgl-project/sglang/commit/5f3577bc4736c8aa73b1a244f0d7fc546162ba41)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-13T05:02:28Z
- **提交信息**: [Fix] profiler: Update the ROCTx test to the `latency_test_run_once` options API (#57600)

### [937059a](https://github.com/sgl-project/sglang/commit/937059aa242df4e75bd17ccc0747f19f3eb4acb1)

- **作者**: Chengze Fan
- **时间**: 2026-12-13T03:52:27Z
- **提交信息**: [Feat] [AMD] profiler: Support rocprofv3 --selected-regions via roctxProfilerResume/Pause (#57451)

### [dd8b593](https://github.com/sgl-project/sglang/commit/dd8b5932d58e054dd7e24fc98e12f1fc9101de36)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-13T03:47:47Z
- **提交信息**: [Refactor] benchmark: Pass the options objects down and remove dead paths (#57475)

### [50334f1](https://github.com/sgl-project/sglang/commit/50334f152d42e91f9c7900ac146635d5d751b5c0)

- **作者**: Yuwei An
- **时间**: 2026-12-13T03:18:30Z
- **提交信息**: [Feat] mem_cache: Size post-capture KV headroom from a measured worst-shape replay (1/6) (#55301)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [fc621a0](https://github.com/sgl-project/sglang/commit/fc621a0fe9f591e086dddfdd796d882539cd4d93)

- **作者**: Ziang Li
- **时间**: 2026-12-13T02:39:19Z
- **提交信息**: [Fix] moe: Allow hybrid EP and TP for FlashInfer CuTe DSL with standard dispatch (#57493)

### [2b868ee](https://github.com/sgl-project/sglang/commit/2b868ee86357662f51d3aeec9efa1f28e52fbca4)

- **作者**: Cheng Wan
- **时间**: 2026-12-13T02:22:58Z
- **提交信息**: [Refactor] kvcache: Keep linear-attention verify scratch in request entries (#57182)

### [798fd91](https://github.com/sgl-project/sglang/commit/798fd914dd0062ed162a8b42511c81fdd9c67b53)

- **作者**: Mick
- **时间**: 2026-12-13T01:16:30Z
- **提交信息**: [Fix] diffusion: Cast layerwise components to their declared use dtype (#57398)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [1cb57d9](https://github.com/sgl-project/sglang/commit/1cb57d96816e68218b067183b8088ad8f672414b)

- **作者**: Tri Dao
- **时间**: 2026-12-13T00:45:20Z
- **提交信息**: [Refactor] logits: Introduce unified LogitsLayout contract (#56903)

Co-authored-by: kpham-sgl <khoa.pham@radixark.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8a785ff](https://github.com/sgl-project/sglang/commit/8a785ff4e12a885f50812b2a69763fa2fa756c95)

- **作者**: em-dreyer
- **时间**: 2026-12-13T00:24:59Z
- **提交信息**: [Fix] ci: Keep the diffusion cache on the shared model-cache mount (#57384)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-14
**监控日期**: 2026-12-13
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1317
- **最后更新**: 2026-12-13T08:13:05Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-14
**监控日期**: 2026-12-13
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98851
- **最后更新**: 2026-12-14T09:01:03Z

## 提交统计

- **昨日提交总数**: 27
- **提交者数量**: 24
- **主要提交者**: Ge Zhang, Mike-AI-Agent, evan7ang

## AI分析总结

## vLLM 昨日提交分析（27 条）

### 1. 主要更新类型
- **Bug 修复**：占比最高（约 14 条），集中在 KV Offload、多模态、编码器缓存（EC）等模块。
- **性能优化**：KV 卸载关键路径优化、ROCm Monokernel 改进、HiSparse 配置化。
- **功能新增/增强**：KV 连接器分段前缀加载、Qwen GDN 层批不变性、HiSparse 内存配置。
- **CI/测试改进**：约 6 条，涉及 GPU 显存峰值控制、ROCm/CPU 平台测试稳定性。
- **回退**：1 条，回退多页大小混合布局的实验性改动。

### 2. 关键变更点与项目方向的关系
- **KV Offload 成为绝对焦点**（12 条以上）：涵盖锁管理、dtype 推导、HiSparse 布局匹配、统计计数、关键路径解耦、安全回退等。这直接服务于 README 的核心目标——"Easy, fast, and cheap LLM serving"，即通过 KV 缓存分层卸载降低大模型推理的显存成本。
- **多模态健壮性**：Molmo2 层前缀传递、图像解码选项哈希、OOV logprobs 测试显存限制，体现对多模态推理正确性的持续加固。
- **EC（Encoder Cache）容错**：KeyError 修复、Ray rank 汇报、远程编码回退，强化分布式场景下的编码器缓存可靠性。
- **硬件平台覆盖**：ROCm（Strix Halo、R9700、Qwen4Exp PLE 表）、CPU（Intel PP 广播死锁）、NVIDIA（MLA 内核测试），展现跨平台兼容承诺。

### 3. 对项目的影响和潜在意义
- KV Offload 的集中打磨表明该功能正从"可用"走向"生产就绪"：修复并发死锁、路径时序等隐蔽问题，是为大规模部署扫清障碍。
- 多个性能提交将卸载操作移出主机关键路径，直接提升吞吐，契合"fast"的项目定位。
- CI 显存治理（70 GiB 峰值削减、测试显存限额）降低社区贡献和 CI 运行成本，符合"cheap"和开放协作理念。

### 4. 值得关注的技术点
- **HiSparse 深度集成**：新增 `auto_total_host_mem_gib` 配置，并修复其 KV 布局在 OffloadingConnector 中对非 MLA 模型的匹配问题，稀疏索引 + 卸载的组合值得关注。
- **批不变性（Batch Invariance）**：Qwen GDN 层的批不变性支持对投机解码、并行采样等场景的正确性至关重要。
- **Confidential Computing 感知**：在机密计算环境下不计时 CPU 卸载传输，体现对安全推理场景的细分支持。
- **AI 协作痕迹**：大量提交含 Claude/vllm-agent 共同署名，反映项目已深度采用 AI 辅助开发流程。

### 5. 对项目发展的整体意义
结合 README 的定位，这批提交呈现清晰的"夯实底座"特征：围绕 KV 缓存分层这一降本核心持续修复与优化，同时扩展多模态与分布式编码器的稳定性，并在多硬件平台上维持 CI 健康度。项目正从功能扩张期转向以稳定性、性能与可运维性为主的成熟期，这将增强用户在生产环境使用 vLLM 的信心，推动"为所有人提供简易、快速、低成本 LLM 服务"这一愿景的落地。

## 详细提交记录

### [349acd6](https://github.com/vllm-project/vllm/commit/349acd674cd14ca3e41774ebf9e6b134bb35bd07)

- **作者**: Matthew Bonanni
- **时间**: 2026-12-13T23:25:39Z
- **提交信息**: [HiSparse] Add hisparse_config.auto_total_host_mem_gib to configure HiSparse with indexer offloading (#68771)

Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d3c9882](https://github.com/vllm-project/vllm/commit/d3c988236e7a4e8b6be44151677605925a79d65f)

- **作者**: Aarushi Jain
- **时间**: 2026-12-13T22:53:25Z
- **提交信息**: [ROCm][CI] Add non-eager GPT-OSS GSM8K steps for Strix Halo and R9700 (#73172)

Signed-off-by: aarushjain29 <aarushi.jain2@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [02b583b](https://github.com/vllm-project/vllm/commit/02b583b271eac9d6be28caf7eeaf79b593fe2b7a)

- **作者**: Ge Zhang
- **时间**: 2026-12-13T20:05:25Z
- **提交信息**: [Bugfix][Multimodal] Pass layer prefixes to Molmo2 text model and lm_head (#72380)

Signed-off-by: Ge Zhang <65587120+Gwatermelon@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [bb17cb2](https://github.com/vllm-project/vllm/commit/bb17cb24be76a84586f55c9536f8cd290a6fae0c)

- **作者**: Yuma Ochi
- **时间**: 2026-12-13T18:01:49Z
- **提交信息**: [KV offload] Don't time CPU offload transfers under Confidential Computing (#71308)

Signed-off-by: Yuma Ochi <ochiyuma.ochi@gmail.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>

### [807e9d0](https://github.com/vllm-project/vllm/commit/807e9d0be300ded3a7f648eed0f603242e075d9f)

- **作者**: W. Jones
- **时间**: 2026-12-13T17:08:26Z
- **提交信息**: [Bugfix][KV Offload] Don't leave the manager locked after a deferred async load (#73862)

Signed-off-by: waldo <135853487+javascript-jones@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ebf0f0c](https://github.com/vllm-project/vllm/commit/ebf0f0c00ceaff5d77d097b8aedd73dfe8d06c71)

- **作者**: aoshen02
- **时间**: 2026-12-13T15:31:43Z
- **提交信息**: [Bugfix][SleepMode] Isolate post-load runtime state from 'weights' memory pool (#73765)

Signed-off-by: aoshen02 <aoshen02@users.noreply.github.com>
Co-authored-by: aoshen02 <aoshen02@users.noreply.github.com>

### [136978a](https://github.com/vllm-project/vllm/commit/136978ab226d468d064725ee4bb5ae63072b0c9b)

- **作者**: roigarnettNvidia
- **时间**: 2026-12-13T14:05:30Z
- **提交信息**: [Test] Check that hybrid models' packed block size hook is used (#74028)

Signed-off-by: Roi Garnett <rgarnett@nvidia.com>

### [5827892](https://github.com/vllm-project/vllm/commit/58278924a4cff1ab6389818995d9d6c6c8d87fe5)

- **作者**: deavgprime
- **时间**: 2026-12-13T13:25:26Z
- **提交信息**: [Bugfix][Multimodal] Hash image decode options for video/jpeg frames (#67561)

Signed-off-by: deavgprime <131144462+deavgprime@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [267e91f](https://github.com/vllm-project/vllm/commit/267e91ff61835844f255723c0b0d01224fd941df)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-13T11:51:38Z
- **提交信息**: [CI][Kernel] Avoid ~70 GiB peak VRAM spike in test_cutlass_mla_decode ref_mla (#73758)

Signed-off-by: khluu <khluu000@gmail.com>

### [ef08cc2](https://github.com/vllm-project/vllm/commit/ef08cc2642269e223b87a2629d9d35a788cfd102)

- **作者**: sssqqeer
- **时间**: 2026-12-13T11:48:59Z
- **提交信息**: [KV Offload] Count CPU-tier KV hint key outcomes (#73835)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [800233c](https://github.com/vllm-project/vllm/commit/800233cb6f227afa8f9a61bf0d920c2377135b29)

- **作者**: Seng-Wei Chieh
- **时间**: 2026-12-13T10:38:36Z
- **提交信息**: [Bugfix][KV Offload] Size a drain's partial store by the chunks it may evict (#73777)

Signed-off-by: Seng-Wei Chieh <schieh710@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [b052dcd](https://github.com/vllm-project/vllm/commit/b052dcda175ed3cd9c912dce9ee367c4a54db757)

- **作者**: Tan Pin Siang
- **时间**: 2026-12-13T10:30:24Z
- **提交信息**: [Bugfix][ROCm][Qwen4Exp] Pin the PLE table at its exact size instead of the next power of two (#72527)

Signed-off-by: Tan Pin Siang <tanpinsiang@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fcdb8dd](https://github.com/vllm-project/vllm/commit/fcdb8ddb8c0ef6007ed7740611302387bde3d7c6)

- **作者**: evan7ang
- **时间**: 2026-12-13T09:00:22Z
- **提交信息**: [KV Offload] Count CPU-tier KV hint action outcomes (#73369)

Signed-off-by: evan7ang <the404notrain@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [936e536](https://github.com/vllm-project/vllm/commit/936e5366cd1d5141fad07a70022599cb453dcd41)

- **作者**: Amir Friedman
- **时间**: 2026-12-13T09:00:03Z
- **提交信息**: [Perf][KV Offload] Take store copies off the host critical path (#71301)

Signed-off-by: Amir Friedman <Amir.Friedman1@ibm.com>
Co-authored-by: Maki <noreply@maki.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8ea9c78](https://github.com/vllm-project/vllm/commit/8ea9c78e117213ed0a5c7edd59c751291de88fc5)

- **作者**: Yufeng He
- **时间**: 2026-12-13T08:40:50Z
- **提交信息**: [Bugfix][KV Offload] Derive the namespace cache dtype from the KV cache specs (#56928)

Signed-off-by: Yufeng He <40085740+he-yufeng@users.noreply.github.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>

### [59c7a68](https://github.com/vllm-project/vllm/commit/59c7a68fb86d3b6fd268992d82fd9a803f2e0dae)

- **作者**: W. Jones
- **时间**: 2026-12-13T08:40:27Z
- **提交信息**: [Bugfix][KV Offload] Match HiSparse's KV layout for non-MLA models in OffloadingConnector (#73213)

Signed-off-by: waldo <135853487+javascript-jones@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Itay Etelis <92247226+Etelis@users.noreply.github.com>

### [fbf80a6](https://github.com/vllm-project/vllm/commit/fbf80a62a7d38b3a2537fd7d78ddcb74909a0dd3)

- **作者**: TongLiu678
- **时间**: 2026-12-13T08:04:56Z
- **提交信息**: [Bugfix][KV Offload] Release prior pending commit when lookup returns zero hits (#73351)

Signed-off-by: Tong Liu <tongliu6556@gmail.com>
Co-authored-by: Tong Liu <tongliu6556@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [e2b8fd7](https://github.com/vllm-project/vllm/commit/e2b8fd7e4fca7019f1bb2bfe7ec3e1c4e8a2ec0e)

- **作者**: roigarnettNvidia
- **时间**: 2026-12-13T07:47:37Z
- **提交信息**: [KV Cache] Revert #67941: refuse mixed page sizes in a multi-group layer-compact layout (#73321)

Signed-off-by: Roi Garnett <rgarnett@nvidia.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [916f7b0](https://github.com/vllm-project/vllm/commit/916f7b0c41981f80fc833d8005d9fff3a6d7f88c)

- **作者**: 周峥
- **时间**: 2026-12-13T07:34:34Z
- **提交信息**: [KV Connector] Support piecewise prefix loading in MultiConnector (#54240)

Signed-off-by: z-zanez <zhouzh93@mail2.sysu.edu.cn>
Co-authored-by: Guanyi Chen <84722528+chengy-sysu@users.noreply.github.com>

### [5ce024b](https://github.com/vllm-project/vllm/commit/5ce024b7295dfa4fa721d60e7fd8e4adcbc432e0)

- **作者**: Wesley Hong
- **时间**: 2026-12-13T06:57:24Z
- **提交信息**: [Bugfix][EC] Fix KeyError when a filesystem read lands after an encoder cache reset (#73919)

Signed-off-by: WesleyHong <hdingkun602@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a68008c](https://github.com/vllm-project/vllm/commit/a68008c2756f9f587e20101d0089f8c30638f9d2)

- **作者**: Matt
- **时间**: 2026-12-13T06:39:41Z
- **提交信息**: [ROCm][Muse Spark] Monokernel: compile launchers once, fail-stop on peer timeouts, lower HM / HA fixed costs (#71778)

Signed-off-by: Matthew Wong <Matthew.Wong2@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [2e8a03d](https://github.com/vllm-project/vllm/commit/2e8a03db49157f9cb344fce8d8c533393cfb46b7)

- **作者**: dev
- **时间**: 2026-12-13T06:21:12Z
- **提交信息**: [Bugfix][Model] Skip unbuilt indexer weights in DeepseekV32Model loaders (#68970)

Signed-off-by: DEV TYAGI <devtyagi3909@gmail.com>
Co-authored-by: yhcheong (vllmellm) <vllm.ellm@embeddedllm.com>

### [5a571ad](https://github.com/vllm-project/vllm/commit/5a571ad7f7cbdfbd64085ec3302778e4de522409)

- **作者**: Tony Lin
- **时间**: 2026-12-13T05:35:19Z
- **提交信息**: [CI][CPU] Avoid deferred PP sampled-token broadcast deadlocks (#73381)

Signed-off-by: Tony Lin <tony.lin@intel.com>

### [b859e6d](https://github.com/vllm-project/vllm/commit/b859e6d01b3101ced422c1fa5de7059c3beb8f3e)

- **作者**: Thien Tran
- **时间**: 2026-12-13T04:42:04Z
- **提交信息**: [CI] Limit GPU memory requested by the multimodal OOV logprobs test (#73945)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [35cb101](https://github.com/vllm-project/vllm/commit/35cb101afab2876fbcf701ed46e7a1b055a9fc66)

- **作者**: Bertrand
- **时间**: 2026-12-13T04:27:15Z
- **提交信息**: [Feature] Batch invariance for the Qwen GatedDeltaNet (GDN_ATTN) layers (#69488)

Signed-off-by: bfoing <40759640+bfoing@users.noreply.github.com>
Co-authored-by: Yuval Luria <yluria@redhat.com>
Co-authored-by: Devanshi Jain <83631744+devanshi-code18@users.noreply.github.com>

### [e188104](https://github.com/vllm-project/vllm/commit/e1881041a3a65e75c8cb91dc41b02172564462cd)

- **作者**: Mike-AI-Agent
- **时间**: 2026-12-13T02:46:48Z
- **提交信息**: [Bugfix][EC] Count load completion reports from every Ray rank (#71547)

Signed-off-by: Alex_CHEN_AI <asyj4sFCaC6ZNv0B.Alex_CHEN_AI@noreply.gitcode.com>
Co-authored-by: Alex_CHEN_AI <asyj4sFCaC6ZNv0B.Alex_CHEN_AI@noreply.gitcode.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [7b5cc6c](https://github.com/vllm-project/vllm/commit/7b5cc6c50aee16aa2dc696c48c60ec1672ef9171)

- **作者**: Mike-AI-Agent
- **时间**: 2026-12-13T02:44:38Z
- **提交信息**: [Bugfix][EC] Fall back when a remote encoding exceeds the CPU region (#71548)

Signed-off-by: Alex_CHEN_AI <asyj4sFCaC6ZNv0B.Alex_CHEN_AI@noreply.gitcode.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Alex_CHEN_AI <asyj4sFCaC6ZNv0B.Alex_CHEN_AI@noreply.gitcode.com>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-14
**监控日期**: 2026-12-13
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8380
- **最后更新**: 2026-12-14T09:18:14Z

## 提交统计

- **昨日提交总数**: 17
- **提交者数量**: 7
- **主要提交者**: Zhang Ziyu, y-null, Chendi.Xue

## AI分析总结

# vllm-omni 昨日提交分析（17笔）

## 1. 主要更新类型

- **CI/构建基础设施（8笔，约47%）**：全部聚焦 ROCm/AMD 平台，占比最高
- **模型功能新增（3笔）**：Magenta RealTime 3 双工服务、Ascend MiniMax-H3 推理与量化支持、Qwen3-Omni 张量并行
- **Bug修复（4笔）**：ROCm Triton 内核精度、MiniMax-H3 VAE 解码、MiniCPM-o 流式重计算
- **性能优化（1笔）**：MetaX 平台 Q/K RMSNorm 与 RoPE 融合
- **可观测性（1笔）**：Diffusion VAE 解码计时

## 2. 关键变更点及与项目方向的关系

- **ROCm 生态成熟化**：从内核精度修复、/dev/shm 容器配置、AITER 模块预编译到 MI300 上 E2E 测试全量铺开，体现项目正将 AMD GPU 从"可运行"推进到"生产级可靠"阶段
- **MiniMax-H3 成为多硬件焦点模型**：Ascend（MindIE-SD SLA 推理、merged transformer 加载、W4A4 量化）、MetaX（算子融合）、ROCm（VAE 修复）、Diffusion（分块 MP4 路径）均有投入，说明该模型是当前跨硬件验证的旗舰用例
- **实时全双工能力**：Magenta RealTime 3 原生双工服务的加入，呼应项目"omni-modality serving"的核心定位，强化实时多模态交互能力

## 3. 对项目的影响和潜在意义

- ROCm CI 覆盖面大幅扩展（READY GPU 单测、MERGE/WEEKLY E2E、perf 预热、音频输出上传），显著降低 AMD 平台回归风险，为多硬件民主化目标夯实基础
- Ascend 侧 MindIE-SD SLA 推理意味着开始关注服务等级指标，从"能跑"转向"可承诺延迟"
- Qwen3-Omni thinker 支持张量并行提升了大 thinker 模型的可扩展性

## 4. 值得关注的技术点

- **ROCm Triton 内核精确性**：split/shared QK norm 与 RoPE 内核在 AMD 上的数值精确性修复，涉及底层算子正确性
- **Ascend W4A4 原生量化**与 merged transformer 加载的组合，对边缘/成本敏感场景有意义
- **MetaX 上 Q/K RMSNorm + 部分 RoPE 融合**是典型的计算图优化，减少 kernel launch 开销
- **MiniCPM-o K 步流式 prompt 重计算的 codec ledger 机制**，解决了流式场景下状态一致性的难题
- 多个提交出现 `Co-authored-by: Claude`，反映 AI 辅助开发在 CI/基础设施类工作流中已常态化

## 5. 对项目发展的影响

结合 README 中"Easy, fast, and cheap omni-modality model serving for everyone"的愿景，这批提交呈现清晰的三条主线：**硬件多元化**（ROCm/Ascend/MetaX 三线并进）、**模型服务深化**（从单向推理到全双工实时交互、从精度到 SLA）、**工程可靠性提升**（大规模 CI 矩阵与内核级正确性保障）。项目正处于从功能验证向生产就绪过渡的关键期，AMD 与 Ascend 的投入尤其表明其多硬件承诺正在从口号落地为可测试、可阻塞回归的质量基线，这对吸引硬件厂商生态合作和企业用户采用具有直接推动作用。

## 详细提交记录

### [678fb45](https://github.com/vllm-project/vllm-omni/commit/678fb4574e67454455f8b465e76ed126414fcfd5)

- **作者**: lm10-arg
- **时间**: 2026-12-13T23:41:51Z
- **提交信息**: [Bugfix][ROCm] Make the split and shared QK norm/RoPE Triton kernels exact on ROCm (#12211)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [4f0c911](https://github.com/vllm-project/vllm-omni/commit/4f0c91167f5743571a9380ff98ce6f436037e429)

- **作者**: Sy03
- **时间**: 2026-12-13T22:12:51Z
- **提交信息**: [Model] Add Magenta RealTime 3 native duplex serving (#12178)

Signed-off-by: Sy03 <1370724210@qq.com>
Signed-off-by: Yueqian Lin <linyueqian@outlook.com>
Co-authored-by: Yueqian Lin <linyueqian@outlook.com>

### [76e7b1f](https://github.com/vllm-project/vllm-omni/commit/76e7b1faf163f408dc08e752e56cec805115b635)

- **作者**: lm10-arg
- **时间**: 2026-12-13T19:13:51Z
- **提交信息**: [CI/Build][ROCm] Run the remaining portable MERGE and WEEKLY E2E cases on MI300 (#12207)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [b813189](https://github.com/vllm-project/vllm-omni/commit/b813189c192e2c515fa287a401adb22b47fa3d01)

- **作者**: lm10-arg
- **时间**: 2026-12-13T19:02:17Z
- **提交信息**: [CI/Build][ROCm] Run the remaining portable READY GPU unit cases on MI300 (#12206)

Signed-off-by: lm10-arg <linluo@icloud.com>
Signed-off-by: andyluo7 <andy.luo@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: andyluo7 <andy.luo@amd.com>

### [4a705d4](https://github.com/vllm-project/vllm-omni/commit/4a705d4231bb9a6fc4772ab8c2153c431b3660d0)

- **作者**: Zhang Ziyu
- **时间**: 2026-12-13T16:16:38Z
- **提交信息**: [Hardware][Ascend] Add MindIE-SD SLA inference for MiniMax-H3 (#11089)

Signed-off-by: zhangziyu <448424548@qq.com>
Signed-off-by: Zhang Ziyu <448424548@qq.com>

### [679f2c7](https://github.com/vllm-project/vllm-omni/commit/679f2c71958c0988f610b3aa2f137d2341b175b7)

- **作者**: lm10-arg
- **时间**: 2026-12-13T09:20:10Z
- **提交信息**: [CI/Build][ROCm] Size the AMD pods' /dev/shm by GPU count (#12171)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [dd39515](https://github.com/vllm-project/vllm-omni/commit/dd39515d34f141128a73c81ba5cef691fcd803d9)

- **作者**: Zhang Ziyu
- **时间**: 2026-12-13T08:48:30Z
- **提交信息**: [Hardware][Ascend] Add MiniMax-H3 merged transformer loading and native C7 W4A4 (#11137)

Signed-off-by: Zhang Ziyu <106640553+supergodkitty@users.noreply.github.com>
Signed-off-by: zhangziyu <448424548@qq.com>
Signed-off-by: Zhang Ziyu <448424548@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [b3edd22](https://github.com/vllm-project/vllm-omni/commit/b3edd2272cd906dc23f50c0df68247f8b6256b9e)

- **作者**: lm10-arg
- **时间**: 2026-12-13T08:00:36Z
- **提交信息**: [CI/Build][ROCm] Restore the cached AITER MHA module before the perf prewarms (#12165)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [883c8dc](https://github.com/vllm-project/vllm-omni/commit/883c8dcc7784553c6ed808c144f88a7441b2a33f)

- **作者**: lm10-arg
- **时间**: 2026-12-13T05:33:00Z
- **提交信息**: [Bugfix][ROCm] Decode MiniMax-H3-Image VAE tiles eagerly on ROCm and restore its one-GPU MI300 perf run (#12161)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [a0bb8b9](https://github.com/vllm-project/vllm-omni/commit/a0bb8b9e74b5ebe7a2f81dfdaa132c48df2b952d)

- **作者**: Chendi.Xue
- **时间**: 2026-12-13T04:03:39Z
- **提交信息**: [Bugfix][Diffusion] MiniMax-H3: time the video VAE decode of the chunked MP4 path (#12006)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>

### [eef7d94](https://github.com/vllm-project/vllm-omni/commit/eef7d940686ffe42edab3ae37a880652e393ac89)

- **作者**: frankliee
- **时间**: 2026-12-13T03:59:12Z
- **提交信息**: [Perf][MetaX] Fuse MiniMax H3 Q/K RMSNorm and partial RoPE (#10445)

Signed-off-by: zhifangli <zhifangli@sii.edu.cn>

### [1729151](https://github.com/vllm-project/vllm-omni/commit/1729151118ce95b3afc69bbd3cee8d4f0759d5b9)

- **作者**: vOv
- **时间**: 2026-12-13T02:55:31Z
- **提交信息**: [Model] Allow tensor parallelism in the Qwen3-Omni thinker HF-numerics mode (#11051)

Signed-off-by: cr-gao <gaochenrui@sjtu.edu.cn>

### [fa6a536](https://github.com/vllm-project/vllm-omni/commit/fa6a536e79193226e21ba430c3db72205e800870)

- **作者**: lm10-arg
- **时间**: 2026-12-13T02:37:27Z
- **提交信息**: [CI/Build][ROCm] Run the LingBot World realtime perf recipe on MI300 (#12158)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [3b60b3c](https://github.com/vllm-project/vllm-omni/commit/3b60b3ca83eba723c29fde84b6bb8f2c3c5c03fe)

- **作者**: y-null
- **时间**: 2026-12-13T02:14:12Z
- **提交信息**: [Bugfix][MiniCPM-o] Keep the confirmed codec ledger for K-step streaming prompt recompute (#12054)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [f24dc8b](https://github.com/vllm-project/vllm-omni/commit/f24dc8ba6d2d873b1b4c3b797d6df73a7c424c81)

- **作者**: lm10-arg
- **时间**: 2026-12-13T01:15:56Z
- **提交信息**: [CI/Build][ROCm] Upload the LTX accuracy audio outputs from the AMD runs (#12155)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [3627c69](https://github.com/vllm-project/vllm-omni/commit/3627c6931755cd5132d98204377b00221ccfcc82)

- **作者**: lm10-arg
- **时间**: 2026-12-13T00:53:22Z
- **提交信息**: [CI/Build][ROCm] Promote the MiniMax-H3 DLO DP2 READY and MERGE jobs to Blocking (#12154)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [6b97932](https://github.com/vllm-project/vllm-omni/commit/6b9793203944523cec3096a60e0211f466ce1689)

- **作者**: lm10-arg
- **时间**: 2026-12-13T00:53:07Z
- **提交信息**: [CI/Build][ROCm] Prebuild the AITER MHA modules for the HunyuanImage3 FP8 and Qwen-Image-2.1-Turbo perf runs (#12153)

Signed-off-by: lm10-arg <linluo@icloud.com>
Co-authored-by: Claude <noreply@anthropic.com>

---
