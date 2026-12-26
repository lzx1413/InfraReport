# GitHub Stars 合并报告 - 2026-12-25

**合并日期**: 2026-12-26
**监控日期**: 2026-12-25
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


**报告日期**: 2026-12-26
**监控日期**: 2026-12-25
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2357
- **最后更新**: 2026-12-24T06:04:51Z

## 提交统计

- **昨日提交总数**: 7
- **提交者数量**: 7
- **主要提交者**: Wentao Xu, zhangxin.zzzzz, AWA

## AI分析总结

## VeOmni 昨日提交分析（第 1/1 批，共 7 条）

### 1. 主要更新类型
- **功能新增（3 条）**：Qwen4 MoE 原生 SFT 支持、MiniMax M3 rollout 权重导出、CI/Agent 工作流拆分
- **性能优化（1 条）**：H100 上 RMSNorm 单遍前向 + 融合反向
- **Bug 修复（3 条）**：fp8_roundtrip 校验、FlashAttention 位置 ID 展平、torchao FP8 空输入跳过反量化
- 无纯文档更新，整体以模型支持与算子正确性/性能并重。

### 2. 关键变更点与项目方向的关系
VeOmni 的目标是"以模型为中心的分布式训练配方库"，覆盖任意模态的训练扩展。本批提交与此高度一致：
- **Qwen4 MoE（#1616）** 增加原生检查点的 SFT 与 router replay 能力，直接扩展模型配方覆盖面；
- **MiniMax M3 导出（#1612）** 补强检查点管理链路，使训练产物可用于 rollout；
- **RMSNorm 算子优化（#958）** 落实 H100 上确定性数值与性能兼顾的内核级优化；
- **FP8 相关两处修复** 保障量化训练路径的健壮性；
- **CI 拆分（#1699）** 引入纯 CPU 测试卫生检查，提升工程协作质量。

### 3. 对项目的影响与潜在意义
- 模型与检查点支持扩展降低了新 MoE 模型接入门槛，强化"配方库"生态价值；
- 算子级优化与修复减少了大规模训练中的数值不确定性和崩溃风险，提升长训稳定性；
- 量化路径修复有助于降低显存占用、推广 FP8 训练实践；
- CI 改进降低贡献者提交成本，有利于社区外部协作（多个提交来自非官方邮箱）。

### 4. 值得关注的技术点
- **确定性 RMSNorm 的单遍前向 + 融合反向**：在保证数值确定性的同时减少显存读写，是大模型归一化层的实用优化范式；
- **router replay**：支持 MoE 路由重放，对 SFT 阶段复现训练行为、调试负载均衡问题有重要价值；
- **fp8_roundtrip 的 last-dim 整除性校验**：体现量化实现对边界条件的严谨性；
- **非连续 3D 位置 ID 的展平**：细粒度修复 FlashAttention 参数准备中的数据布局隐患；
- CI 中"纯 CPU 测试卫生"检查是针对 GPU 依赖项目常被忽视的可维护性改进。

### 5. 对项目发展的总体影响
这批提交表明 VeOmni 正在从"框架搭建"转向"生态深耕"：一方面持续扩充主流 MoE 模型（Qwen4、MiniMax M3）的端到端支持，强化其作为模型中心训练配方库的定位；另一方面通过算子优化、量化修复和 CI 治理夯实底层正确性与工程质量。两者结合将吸引更多模态模型与社区贡献者接入，稳步推动项目向高性能、可复现、易协作的大规模分布式训练平台演进。这些变更共同构成了一次兼顾功能广度与工程深度的健康发展。

## 详细提交记录

### [6534aae](https://github.com/ByteDance-Seed/VeOmni/commit/6534aae35e474e5379877a2ec7b637bbabcd3892)

- **作者**: JeffDamon
- **时间**: 2026-12-25T09:33:56Z
- **提交信息**: [model, data] feat: support native Qwen4 MoE checkpoints for SFT and router replay (#1616)

Signed-off-by: JeffDamon <332810888+JeffDamon@users.noreply.github.com>
Co-authored-by: JeffDamon <332810888+JeffDamon@users.noreply.github.com>

### [93ff931](https://github.com/ByteDance-Seed/VeOmni/commit/93ff931b0772e684261eab88c509703af307a700)

- **作者**: zhangxin.zzzzz
- **时间**: 2026-12-25T09:09:52Z
- **提交信息**: [ops, perf] feat: single-pass fwd + fused bwd for deterministic RMSNorm on H100 (#958)

Co-authored-by: zhangxin.zzzzz <zhangxin.zzzzz@bytedance.com>
Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: shizhelun <shizhelun@bytedance.com>

### [f318948](https://github.com/ByteDance-Seed/VeOmni/commit/f3189487f9f3db181a08d7322763604da33da0e1)

- **作者**: AWA
- **时间**: 2026-12-25T08:52:55Z
- **提交信息**: [ops] fix: validate quant_features before full last-dim divisibility in fp8_roundtrip (#1698)

Signed-off-by: bc15575202581 <bc15575202581@gmail.com>

### [ab11b05](https://github.com/ByteDance-Seed/VeOmni/commit/ab11b0555c1c17e003fcec5ad4f0cbc9cfe3fe59)

- **作者**: Bo Xu
- **时间**: 2026-12-25T07:38:28Z
- **提交信息**: [data] fix: flatten non-contiguous 3D position ids when preparing FA kwargs (#1637)

### [4b0eb10](https://github.com/ByteDance-Seed/VeOmni/commit/4b0eb10d40ea5684c7a420ff9be44d610340440b)

- **作者**: Ye Ping
- **时间**: 2026-12-25T07:20:05Z
- **提交信息**: [ckpt, model] feat: export MiniMax M3 rollout weights (#1612)

### [2cef640](https://github.com/ByteDance-Seed/VeOmni/commit/2cef6405105d64cc05cc63ed5e5bf04eac05507c)

- **作者**: Wentao Xu
- **时间**: 2026-12-25T07:13:19Z
- **提交信息**: [ops] fix: skip weight dequantization on empty input in torchao fp8 linear (#1673)

Co-authored-by: Wentao Xu <243517329+WentaoXu03@users.noreply.github.com>

### [0ad0411](https://github.com/ByteDance-Seed/VeOmni/commit/0ad0411835c32d6f976474c549f5940039f2f419)

- **作者**: Bin Jia
- **时间**: 2026-12-25T03:55:07Z
- **提交信息**: [agent, ci] feat: split veomni-pr-submit/veomni-pr-review skills and add pure-CPU test hygiene CI check (#1699)

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-26
**监控日期**: 2026-12-25
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3117
- **最后更新**: 2026-12-25T14:12:26Z

## 提交统计

- **昨日提交总数**: 7
- **提交者数量**: 4
- **主要提交者**: Musisoul, Shiqiao Gu (谷石桥), Bilang ZHANG

## AI分析总结

## LightX2V 昨日提交分析总结

### 1. 主要更新类型

以**代码重构**为主导，辅以**依赖精简**和**功能新增**。7条提交中有5条标记为 `refactor`，1条为移除外部依赖，1条为新功能，体现了项目进入代码质量优化和架构梳理的阶段。

### 2. 关键变更点及与项目方向的关系

- **依赖大幅精简**：移除 vLLM 和 SGLang 依赖（#1891）是本次最重磅的变更。LightX2V 作为轻量级视频生成推理框架，此前可能部分依赖这两个重量级推理框架。去除依赖意味着框架更加独立自洽，符合其"轻量"定位。
- **模块化整合**：多次提交对 checkpoint 工具、请求定义、共享工具函数、模型路径处理等核心模块进行统一整合，说明项目正在从早期快速迭代的散乱状态转向结构清晰的工程化架构。
- **功能持续迭代**：H3 模块新增多主体替换和创意重制功能（#1883），表明在图像/视频编辑能力上持续拓展应用场景。
- **内存优化**：针对 relayvsr 的内存优化（#1890）直接服务于视频生成场景下的资源效率。

### 3. 对项目的影响和潜在意义

- **降低使用门槛**：去掉 vLLM/SGlang 依赖后，用户安装和部署链路更短，减少版本冲突风险，有利于社区扩展。
- **提升可维护性**：大量重构使代码库结构更清晰，降低了后续新功能开发和 Bug 排查的成本。
- **为规模化铺路**：请求定义、checkpoint 管理等基础设施的整合，通常是框架准备支持更多模型格式、更大规模并发的前兆。

### 4. 值得关注的技术点

- **轻量化推理路线的进一步走通**：独立于 vLLM/SGLang 意味着 LightX2V 需要自建或优化推理引擎的请求调度、KV Cache 管理等能力，这是对团队底层功力的考验。
- **H3 多主体能力**：多主体替换（multi-subject replacement）涉及复杂的视觉编辑技术，是面向实际创作需求的差异化功能。
- **内存管理策略**：relayvsr 的内存优化暗示框架在长视频、高分辨率场景下仍有内存瓶颈，值得关注其实现方案。

### 5. 对项目发展的影响

结合 README 中展示的文档、Docker 等工程化标识，LightX2V 正处于从"功能可用"向"生产就绪"过渡的关键期。这批提交集中体现了三重目标：**剥离重依赖以兑现"轻量"品牌承诺**、**重构核心模块以夯实架构基础**、**持续迭代编辑功能以拓展实用价值**。短期内用户可能感受到安装更简便，长期看代码重构将支撑框架稳定性和功能扩展，有助于吸引更多开发者和使用者。重构密集期也提示开发者近期版本间 API 可能存在变动，升级时需留意。

## 详细提交记录

### [e56d281](https://github.com/ModelTC/LightX2V/commit/e56d2819d7e452c4cc532c73795d17e441081358)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-25T16:31:25Z
- **提交信息**: refactor: consolidate checkpoint utilities (#1895)

### [d9fd35c](https://github.com/ModelTC/LightX2V/commit/d9fd35cf8df89cc850108fceaf0f4bec08124ce5)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-25T16:01:18Z
- **提交信息**: refactor: simplify workload stats and quantization (#1894)

### [44aeb6e](https://github.com/ModelTC/LightX2V/commit/44aeb6e85cecca7d390eb33ebf87cca8f91a6a8d)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-25T10:21:02Z
- **提交信息**: refactor: consolidate request definitions and simplify shared utilities (#1893)

### [b84aaed](https://github.com/ModelTC/LightX2V/commit/b84aaed7baecd7067ea880d4460fad99a4526207)

- **作者**: Yang Yong (雍洋)
- **时间**: 2026-12-25T08:50:11Z
- **提交信息**: Remove vllm/sglang dependency (#1891)

### [635f7c9](https://github.com/ModelTC/LightX2V/commit/635f7c9621f466b35f7d6ae61300028a2579622a)

- **作者**: Musisoul
- **时间**: 2026-12-25T06:49:11Z
- **提交信息**: Optimize memory for relayvsr (#1890)

### [59ddb94](https://github.com/ModelTC/LightX2V/commit/59ddb944cc3d9a6a1d8b814135dc2e98bd55f0c1)

- **作者**: Bilang ZHANG
- **时间**: 2026-12-25T05:36:18Z
- **提交信息**: refactor: simplify shared utilities and consolidate model path handling (#1889)

### [45642c4](https://github.com/ModelTC/LightX2V/commit/45642c4be340186374101feaef21a7197455b468)

- **作者**: Shiqiao Gu (谷石桥)
- **时间**: 2026-12-25T04:54:06Z
- **提交信息**: feat(h3): add multi-subject replacement and creative remakes (#1883)

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-26
**监控日期**: 2026-12-25
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35191
- **最后更新**: 2026-12-25T20:59:39Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-26
**监控日期**: 2026-12-25
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 40213
- **最后更新**: 2026-12-25T23:56:45Z

## 提交统计

- **昨日提交总数**: 92
- **提交者数量**: 53
- **主要提交者**: Shuwen Wang, BourneSun0527, xuebwang

## AI分析总结

# SGLang 昨日提交合并分析（共 92 个提交）

## 一、主要更新类型
性能优化占比最高，约三分之一为 AMD/ROCm 平台；Bug 修复约 30 条，集中在内存缓存、量化、模型加载与测试稳定性；功能新增约 18 条，涵盖新模型、缓存扩展与硬件适配；另有十余条重构及 CI、文档调整。

## 二、关键变更
**1. 多硬件平台全面推进。** AMD 覆盖 gfx942/gfx950/gfx1250 上 GLM、Kimi-K3、Inkling、DSpark、DCP 等模型的 kernel 融合，含 fp8 量化融入 block-scale GEMM、RoPE+量化+KV 写融合、RMSNorm 融入 mhc_post_pre、Gluon FP8 MoE 内核与 W4A16 tile 调优；Intel/XPU 引入 Rust TreeCore 与 NomicBERT；NPU/Ascend 支持 DeepSeek-V4 BF16 与交错上下文并行；NVIDIA Blackwell 完成 CuTeDSL GDN 内核 Newton-Schulz 由 BF16 改为 FP32 的精度修复。

**2. 缓存与 KV 体系深化。** HiCache L2/L3 启用、EGM KV store 新增、DCP 分片、DSA IndexPool 提取、Mamba host slot 回收与 prefill/decode checkpoint 默认保留、多模态单帧 uint8 无损打包，形成层次化缓存管理。

**3. 投机解码与稀疏注意力成熟化。** CLOVER 注册、MTP 拒绝采样优化、DSpark 前缀流捕获与平台检查集中化；LiteTopK 精确 top-k 修复、prefiler 行按 TP 切分、sparse FlashMLA JIT 延迟加载、注意力 TP rank 聚合复制 DP 输入。

**4. PD 分离走向生产。** NIXL 迁移至 Transport 控制面，ZMQ peer 白名单加固跨节点 shm_broadcast，冷 prefill 路由条带化，mistral_large_5 采用稀疏 MQA 与 PD 分离组合。

**5. 多模态与新模型。** DeepSeek-OCR、Unlimited-OCR 视觉加载共享，Hunyuan3D、MiniMax-H3 LightVAE，Hy4.1-flash 融合 MLA/iHC 内核与 IndexPool/Engram 缓存，MiniMax-M3.1-Flash 调优，ABot-World 视频文档。

**6. 修复与工程治理。** NVFP4_AWQ、UE8M0、FP8 共享专家量化修复，dummy FP8 内存上界、权重归还设备、缺失分片快速失败、NFS/Lustre 自动预取，以及 CI 裁剪、AGENTS.md 单测准入规范与多条测试隔离修复。

## 三、项目影响
硬件多元化降低供应商锁定风险；缓存与分片修复提升大规模 disaggregation 场景的正确性与可运维性；量化与内核修复直接关系推理精度；OCR 处理器共享、Gemma 音频注意力复用、稀疏 FlashMLA 解耦、PD 传输层重构等降低长期维护成本；ZMQ 白名单等增强多节点部署安全性。

## 四、技术关注点
AI 辅助开发已深度嵌入工作流，多条提交由 Claude、Cursor、Grok、Devin bot 联合署名；Blackwell 数值精度替换、稀疏 MQA 与分离式架构组合、AMD 指令级融合均属前沿实践。

## 五、总体判断
SGLang 正从"功能快速扩张"过渡到"性能精细化、多平台均衡、生产级稳健"并重的成熟期，在速度、广度与稳健性三个维度同步强化其作为多硬件、多模态、生产级统一推理平台的定位。

## 详细提交记录

### [eb5e1df](https://github.com/sgl-project/sglang/commit/eb5e1dfe32d4a53798f3f066ce9e22d7bae59be3)

- **作者**: Brayden Zhong
- **时间**: 2026-12-25T23:46:43Z
- **提交信息**: [Fix] spec: Register CLOVER on CudaSRTPlatform and patch test_clover (#61562)

Co-authored-by: b8zhong <b8zhong@users.noreply.github.com>

### [e24bf01](https://github.com/sgl-project/sglang/commit/e24bf01898913ff98c18e0944c163546d7d260ff)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-25T21:40:31Z
- **提交信息**: [Perf] [SM90] diffusion/vae: Enable Hopper SM90 KL-VAE vectorized conv-bias and wide-head attention fast paths (#61591)

### [1e8b7b2](https://github.com/sgl-project/sglang/commit/1e8b7b2cd158e6d252e327c999c4ea76abe68184)

- **作者**: Kevin Mi
- **时间**: 2026-12-25T19:11:21Z
- **提交信息**: [Fix] mem_cache: Reclaim duplicate Mamba host slots after load-back (#57437)

### [021d4d7](https://github.com/sgl-project/sglang/commit/021d4d75e8254872247dc4785531d2d353f06a23)

- **作者**: akhilg-nv
- **时间**: 2026-12-25T18:47:48Z
- **提交信息**: [Fix] rust_extensions: Skip the toolchain lock when installed and bound extension loads (#46823)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>

### [56d167d](https://github.com/sgl-project/sglang/commit/56d167d3280ccde6d8c9b80dddcee9ee6decb913)

- **作者**: Bingxu Chen
- **时间**: 2026-12-25T18:45:39Z
- **提交信息**: [Fix] dflash: Stop reading the grouped conv flag #60271 removed (#61380)

### [fea781b](https://github.com/sgl-project/sglang/commit/fea781baba5030d0d1cbceba9c60fec2e3037d35)

- **作者**: Mick
- **时间**: 2026-12-25T17:01:37Z
- **提交信息**: [Refactor] VLM: Share vision and weight loading across DeepSeek-OCR and Unlimited-OCR (#58844)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [7e7b5aa](https://github.com/sgl-project/sglang/commit/7e7b5aad3dcbe1ceab5ef31c99e22b65382fe67c)

- **作者**: Mick
- **时间**: 2026-12-25T17:00:24Z
- **提交信息**: [Refactor] diffusion: Isolate media upload input, geometry, and Hunyuan3D preprocessing (#61027)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [03ed041](https://github.com/sgl-project/sglang/commit/03ed041519f9e76c91552e88c4ee124085e101aa)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T16:12:22Z
- **提交信息**: [Perf] mistral_large_5: Enable text prefill BCG and Sparse MQA draft-extend CUDA graphs (#60502)

### [29b0d26](https://github.com/sgl-project/sglang/commit/29b0d26f62815a5d2e51cdc7ac3a78ddc9c7db8c)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T15:51:49Z
- **提交信息**: [Refactor] mem_cache: Extract the DSA IndexPool ring and account for its full allocation (#61433)

### [61a1ae8](https://github.com/sgl-project/sglang/commit/61a1ae849cf386e5446c61c2de42a7fc38e59f2a)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T15:51:45Z
- **提交信息**: [Refactor] attention: Isolate sparse FlashMLA query padding and defer fused MLA JIT loading (#61432)

### [4b8eb11](https://github.com/sgl-project/sglang/commit/4b8eb11916042692d38ba7b70b0ced91f4e7ecb6)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T15:26:08Z
- **提交信息**: [Doc] cookbook: Upgrade Ling-3.3-flash cookbook with benchmarks and Playground axes (#61557)

### [5ef6dcf](https://github.com/sgl-project/sglang/commit/5ef6dcfd313404ba42019b8a59fd7665182defb4)

- **作者**: Yi (Vincent) Zhong
- **时间**: 2026-12-25T14:18:09Z
- **提交信息**: [Fix] dsa: Exact LiteTopK prefill top-k when more than 256 candidates share the rank-k bin (#58288)

Signed-off-by: vincentzed <207368749+vincentzed@users.noreply.github.com>

### [c842cae](https://github.com/sgl-project/sglang/commit/c842cae7f370a099c81da295affe48807da1cbcf)

- **作者**: Xiaojia Wu
- **时间**: 2026-12-25T14:17:38Z
- **提交信息**: [Fix] kvcache: Support DCP sharding in set_mla_kv_buffer_kernel_norope (#59306)

### [d865d66](https://github.com/sgl-project/sglang/commit/d865d66d74e83fd5b748a836d21587e93eb9d243)

- **作者**: Olivert007
- **时间**: 2026-12-25T14:17:30Z
- **提交信息**: [Fix] [AMD] attention: Disable Lean decode kernel on RDNA GPUs to avoid LDS overflow (#55295)

### [4983b2a](https://github.com/sgl-project/sglang/commit/4983b2a25a2817d2a0a903ddfcea1b2205f88f74)

- **作者**: Shunkangz
- **时间**: 2026-12-25T14:10:56Z
- **提交信息**: [Fix] mem_cache: Handle CUDA FABRIC imports and fence Supernode peer leases (#61538)

Co-authored-by: zhengd-nv <200704041+zhengd-nv@users.noreply.github.com>
Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [de1b14f](https://github.com/sgl-project/sglang/commit/de1b14f361557916285f0a147c5b05032f0b6b0a)

- **作者**: Mick
- **时间**: 2026-12-25T13:36:11Z
- **提交信息**: [Fix] loader: Load mixed expert layouts in Qwen3-VL and Omni (#58854)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [23ccb1e](https://github.com/sgl-project/sglang/commit/23ccb1ee95a15603c5527e116985d90052a6a196)

- **作者**: Mick
- **时间**: 2026-12-25T13:34:49Z
- **提交信息**: [Refactor] VLM: Share patch-aligned resizing across four processors (#58842)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: sglang-bot <sglangbot@gmail.com>

### [cd38544](https://github.com/sgl-project/sglang/commit/cd38544cc221367e73af2c1e362c609351f170c1)

- **作者**: Devashish Lal
- **时间**: 2026-12-25T13:15:22Z
- **提交信息**: [Fix] spec: Centralize platform checks for built-in speculative algorithms (#58016)

Signed-off-by: dlal-sgl <devashish.lal@radixark.ai>

### [86ca620](https://github.com/sgl-project/sglang/commit/86ca62022dfe0b55b18ed1f34799f9863d2c6686)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T12:46:54Z
- **提交信息**: [Doc] cookbook: Add Ling-3.3-flash deployment and CLI recipes (#61528)

### [bc1feb5](https://github.com/sgl-project/sglang/commit/bc1feb59672d962e91031f8f7fd1108d41dbc46a)

- **作者**: Bingxu Chen
- **时间**: 2026-12-25T11:40:18Z
- **提交信息**: [CI] [AMD] ci: Send the KV cache through the NIC in the disaggregation job (#61280)

Co-authored-by: Michael <13900043+michaelzhang-ai@users.noreply.github.com>

### [862998e](https://github.com/sgl-project/sglang/commit/862998eb0f2351efc80186d999c544171192ca58)

- **作者**: Yu-Yun Chang
- **时间**: 2026-12-25T11:03:09Z
- **提交信息**: [Feat] kimi_k3: Capture the prefix stream for speculators-format DSpark drafts (#52503)

### [2d0a5e6](https://github.com/sgl-project/sglang/commit/2d0a5e68a502a792b28ab48cd6a982011bb6cf18)

- **作者**: zijiexia
- **时间**: 2026-12-25T10:40:14Z
- **提交信息**: [Doc] docs: Refresh typography and navigation highlights (#60636)

### [352f51c](https://github.com/sgl-project/sglang/commit/352f51cc52ab480ef7d88dfbbab6b2d1b319ff05)

- **作者**: zijiexia
- **时间**: 2026-12-25T10:39:35Z
- **提交信息**: [Doc] cookbook: Align LingBot model names with Robbyant's catalog (#61501)

Signed-off-by: Zijie Xia <zijie.xia@radixark.ai>

### [ec48e9e](https://github.com/sgl-project/sglang/commit/ec48e9e92a8a2c26fcd8e7699114231e51400050)

- **作者**: Haotong Zou
- **时间**: 2026-12-25T09:51:30Z
- **提交信息**: [Feat] [CPU] tp: Pad uneven shards for TP3 and TP6 (#59324)

### [8431b3d](https://github.com/sgl-project/sglang/commit/8431b3dbf6eeb33dda09484ede29cd08e3b61210)

- **作者**: gjsheu
- **时间**: 2026-12-25T09:39:59Z
- **提交信息**: [Feat] multimodal: Add ViT patch limits for requests and prefill batches (#31326)

### [961cf24](https://github.com/sgl-project/sglang/commit/961cf24f836252baa32a5aa0bafd88eefa47e697)

- **作者**: xuebwang
- **时间**: 2026-12-25T09:35:14Z
- **提交信息**: [Fix] quant: serve llm-compressor Kimi-K3.1-Pro VLM checkpoints in FP8 shared experts (#52222)

Signed-off-by: xuebwang <xbwang.phy@gmail.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [cde47da](https://github.com/sgl-project/sglang/commit/cde47dad9cfd3ac84326244057ff19616c1e2c2a)

- **作者**: Mick
- **时间**: 2026-12-25T09:18:47Z
- **提交信息**: [Refactor] models/gemma: Share local audio attention across Gemma 3n and 4 (#58847)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d9a2c23](https://github.com/sgl-project/sglang/commit/d9a2c2366552bfe7e95d10df99fd0b7bed5bbeab)

- **作者**: Richard Wang
- **时间**: 2026-12-25T08:59:05Z
- **提交信息**: [Doc] docs: Unify Cookbook overviews, refine modals, tables, and HIG (#61350)

Co-authored-by: Zijie Xia <zijie.xia@radixark.ai>

### [e45c438](https://github.com/sgl-project/sglang/commit/e45c4383583451ff148ed6b3f0fc102819da3a5a)

- **作者**: Tianle Wang
- **时间**: 2026-12-25T08:52:52Z
- **提交信息**: [Perf] [AMD] dsa: Split GLM's prefill indexer rows across the TP ranks on gfx942 (#59699)

### [3fd6221](https://github.com/sgl-project/sglang/commit/3fd6221539eb8c11d6e19f2b6ad4c2c95e3f70aa)

- **作者**: Tianle Wang
- **时间**: 2026-12-25T08:51:42Z
- **提交信息**: [Perf] [AMD] quantization/fp8: Fuse the fp8 quant into the block-scale GEMM for GLM-5.3 and MiniMax-M3.1-Flash decode on gfx942 (#59786)

Co-authored-by: Thomas Wang <thomawan@amd.com>

### [b53479f](https://github.com/sgl-project/sglang/commit/b53479f32dd0f8e1dc1d256872568604e40ceb22)

- **作者**: Eric.Chin.AMD
- **时间**: 2026-12-25T08:36:39Z
- **提交信息**: [Fix] [AMD] deepseek: Project the refetched latent KV unquantized in MHA one-shot (#61119)

Co-authored-by: Bingxu Chen <bingxche@amd.com>

### [baefc20](https://github.com/sgl-project/sglang/commit/baefc200b84276308ada256e2b0cf6cabfa393cc)

- **作者**: zhouyiyang9508
- **时间**: 2026-12-25T08:21:00Z
- **提交信息**: [Fix] quantization: Fix NVFP4_AWQ pre_quant_scale sharding and Marlin scaling (#58563)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [5b17780](https://github.com/sgl-project/sglang/commit/5b17780d5dec62b950303c1df44f56476eef46b6)

- **作者**: chuyeh
- **时间**: 2026-12-25T08:18:58Z
- **提交信息**: [Perf] [AMD] spec: Skip the vocabulary-wide sort in MTP rejection-sampling verify (#48090)

Co-authored-by: Cursor <cursoragent@cursor.com>

### [29c8e86](https://github.com/sgl-project/sglang/commit/29c8e8652d5235540e213e06db943c361c44e3bc)

- **作者**: Rook1eHan
- **时间**: 2026-12-25T08:05:23Z
- **提交信息**: [Fix] [NVIDIA] quantization: Preserve UE8M0 activation scales in Triton block-FP8 dispatch (#54343)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [f6a0fb9](https://github.com/sgl-project/sglang/commit/f6a0fb97fff0b6a4b63d464f26dd72711902477d)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-25T07:42:04Z
- **提交信息**: [Doc] rules: Add AGENTS.md and align unit-test admission guidance (#61446)

### [e3d1f55](https://github.com/sgl-project/sglang/commit/e3d1f557203583c3dbdff970e188b25f11638415)

- **作者**: mqhc2020
- **时间**: 2026-12-25T07:31:14Z
- **提交信息**: [Perf] [AMD] kimi-k2: Fuse RoPE + quant + KV write under DCP on gfx1250 (#58459)

Co-authored-by: Grok Build <cursoragent@cursor.com>

### [7ee4872](https://github.com/sgl-project/sglang/commit/7ee4872845cfa1e236cb15b3a1b9f6a7690321a2)

- **作者**: Mick
- **时间**: 2026-12-25T07:26:16Z
- **提交信息**: [Test] srt: Guard FlashInfer SWA prefix cache setup with torch.no_grad() (#57917)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [fceeea9](https://github.com/sgl-project/sglang/commit/fceeea9e1ddb030889165438199757de98a4fba4)

- **作者**: Mick
- **时间**: 2026-12-25T07:20:53Z
- **提交信息**: [Doc] diffusion: Document ABot-World Iris video requests and constraints (#61322)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [363b8a7](https://github.com/sgl-project/sglang/commit/363b8a760ca90bd448a91787827e86985536ecb7)

- **作者**: Mick
- **时间**: 2026-12-25T07:20:15Z
- **提交信息**: [Fix] srt: Limit disconnect cleanup to the exact request ID (#58580)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [27f76d5](https://github.com/sgl-project/sglang/commit/27f76d59c5926851407f694f307c0dab6f9f9e18)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-25T07:10:27Z
- **提交信息**: [CI] test: Trim anti-pattern and niche-hardware CPU unit tests (#61346)

### [bee0ef8](https://github.com/sgl-project/sglang/commit/bee0ef8643804a27115f8c2275e5435cc154b567)

- **作者**: mqhc2020
- **时间**: 2026-12-25T07:05:58Z
- **提交信息**: [Perf] [AMD] DCP: push-combine reduce and Gluon q-replicate GEMMs on the ROCm MLA decode path (#57019)

Co-authored-by: Bingxu Chen <bingxche@amd.com>
Co-authored-by: sogalin_codegen <39478626+sogalin@users.noreply.github.com>

### [e68cc9a](https://github.com/sgl-project/sglang/commit/e68cc9a685a873fa86a79b06bb0be60aa7bd1f96)

- **作者**: Arseniy Mironov
- **时间**: 2026-12-25T07:03:56Z
- **提交信息**: [Refactor] [NPU] diffusion: Remove legacy attention implementations and unify MindIE-SD integration (#58689)

### [f2a4a7b](https://github.com/sgl-project/sglang/commit/f2a4a7b7db5ae64dff82e0c829cd2a8523848c5f)

- **作者**: Shangming Cai
- **时间**: 2026-12-25T07:03:32Z
- **提交信息**: [Chore] router: drop dead PeerRegistry API (#61417)

### [c5054da](https://github.com/sgl-project/sglang/commit/c5054da14e7fdd40a4d3b5145939edd30c298dc0)

- **作者**: Alexandr
- **时间**: 2026-12-25T07:01:14Z
- **提交信息**: [Feat] diffusion: Add MiniMax-H3 LightVAE decoder support (#55084)

Co-authored-by: jiangkaiyuan <jiangkaiyuan@sunrise-ai.com>
Co-authored-by: akai <935572631@qq.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Jack47 <scsvip@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Артем Савкин <58187114+OrangeRedeng@users.noreply.github.com>
Co-authored-by: OrangeRedeng <sae.20@bk.ru>

### [8465e43](https://github.com/sgl-project/sglang/commit/8465e432dadcb456fb0c14aa64d761edf50cb860)

- **作者**: vorapolsiloai
- **时间**: 2026-12-25T06:48:02Z
- **提交信息**: [Perf] [AMD] DSpark: Skip the target-logits all-gather on sampled vocab-shard verify (#59342)

### [3dc28ae](https://github.com/sgl-project/sglang/commit/3dc28ae4ea13c9732cf585cbf6681ef3af3b8f37)

- **作者**: vorapolsiloai
- **时间**: 2026-12-25T06:45:24Z
- **提交信息**: [Feat] [AMD] DSpark: Read target logits at a column offset in the sharded accept kernel (#59340)

### [72533a9](https://github.com/sgl-project/sglang/commit/72533a9f61bfb9b21f4f9965ade09eb21de5d41a)

- **作者**: vorapolsiloai
- **时间**: 2026-12-25T06:41:51Z
- **提交信息**: [Perf] [AMD] inkling2: Tune the gfx950 target-verify attention and prologue launches (#58804)

Co-authored-by: HAI <hixiao@gmail.com>

### [0a557d5](https://github.com/sgl-project/sglang/commit/0a557d532fd03ad3ebab4d8eb52555f5d08abf1b)

- **作者**: sahirema
- **时间**: 2026-12-25T06:38:25Z
- **提交信息**: [Feat] [AMD] quick-reduce: row-block reduce-scatter and all-gather (JIT) (#55911)

Signed-off-by: sahirema <santosh.hiremath@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [63cc2e2](https://github.com/sgl-project/sglang/commit/63cc2e288458d589fb15d3ad304f76d4761dd4d2)

- **作者**: sahirema
- **时间**: 2026-12-25T06:36:43Z
- **提交信息**: [Perf] [AMD] Inkling-2-Small: tuned BF16 GEMM rows for gfx950 TP8 (#55907)

Signed-off-by: sahirema <santosh.hiremath@amd.com>
Signed-off-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [960e269](https://github.com/sgl-project/sglang/commit/960e269650cba05da3a3c5130379f7d1b7c9f104)

- **作者**: sahirema
- **时间**: 2026-12-25T06:34:02Z
- **提交信息**: [Perf] [AMD] inkling2: single-read attention residual, stacked norm weights read as a view (#55905)

Signed-off-by: sahirema <santosh.hiremath@amd.com>
Signed-off-by: Rony Leppänen <rony.leppanen@amd.com>
Co-authored-by: Rony Leppänen <rony.leppanen@amd.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [7465d02](https://github.com/sgl-project/sglang/commit/7465d02dd0da209686917ef2df0dacba42e17511)

- **作者**: sahirema
- **时间**: 2026-12-25T06:30:45Z
- **提交信息**: [Fix] [AMD] inkling2: Keep router ids in range on non-finite rows (#55900)

Signed-off-by: sahirema <santosh.hiremath@amd.com>
Signed-off-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Vorapol Assavasangthong <Vorapol.Assavasangthong@amd.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [8369b0e](https://github.com/sgl-project/sglang/commit/8369b0eca4a24e4a9b08708831a3ca2fd784a94f)

- **作者**: Zheng Duan
- **时间**: 2026-12-25T06:11:16Z
- **提交信息**: [Feat] mem_cache: Add standalone EGM KV store and kv_peer_read extensions (#60127)

Co-authored-by: hzh0425 <hzh0425@apache.org>

### [f625343](https://github.com/sgl-project/sglang/commit/f625343dcae7e1a05d4cbb001b94f038e116e2fc)

- **作者**: Shangming Cai
- **时间**: 2026-12-25T06:10:03Z
- **提交信息**: [Feat] router: stripe cold prefill dispatch deterministically across router replicas (#61231)

Co-authored-by: Xinyuan Tong <xinyuantong.cs@gmail.com>

### [accdb94](https://github.com/sgl-project/sglang/commit/accdb94d22f86fccce974446ebcead8fcb7dbb94)

- **作者**: Shi
- **时间**: 2026-12-25T06:07:07Z
- **提交信息**: [Fix] benchmark: Use completion time for usage-only steady-state output (#61270)

Signed-off-by: LeafTrace <88017173+LeafTraces@users.noreply.github.com>

### [a58016f](https://github.com/sgl-project/sglang/commit/a58016f786d55ee384a2fbae101a96f0399ff021)

- **作者**: Jacob0226
- **时间**: 2026-12-25T05:54:11Z
- **提交信息**: [Perf] [AMD] GLM-5.3-Flash: Lighter NextN draft step on gfx950 (#52765)

Co-authored-by: Grok Build <cursoragent@cursor.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [117fe7d](https://github.com/sgl-project/sglang/commit/117fe7db3d75977cd14a42acc2bb11157d082b8a)

- **作者**: Jacob0226
- **时间**: 2026-12-25T05:51:31Z
- **提交信息**: [Perf] [AMD] GLM-5.3-Flash: Split the k-pool DSA indexer across attention TP ranks (#52764)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Bingxu Chen <bingxche@amd.com>
Co-authored-by: Bingxu Chen <Bingxu.Chen@amd.com>

### [decc9be](https://github.com/sgl-project/sglang/commit/decc9bee1246bf561f4c26e9e989d0a507ea4774)

- **作者**: inkcherry
- **时间**: 2026-12-25T05:49:38Z
- **提交信息**: [Perf] [AMD] dsv4: Fuse the next RMSNorm into mhc_post_pre (#48094)

### [3b254e8](https://github.com/sgl-project/sglang/commit/3b254e80a8dafab626b97d1e5363af482c6ab07c)

- **作者**: jakki-amd
- **时间**: 2026-12-25T05:48:07Z
- **提交信息**: [Perf] [AMD] kimi_k3: Row-shard the latent MoE up_proj over TP8 in prefill (#47075)

Signed-off-by: jakki <jarkko.lehtiranta@amd.com>

### [819d139](https://github.com/sgl-project/sglang/commit/819d13934944d41e5055e41eed8911d798073aab)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T05:47:09Z
- **提交信息**: [Fix] attention: Accept layer_id in Ernie5_5MlaAttnBackend._forward_flashmla_sparse (#61405)

### [1fd942f](https://github.com/sgl-project/sglang/commit/1fd942f89f4017f56fe7755a5634611eeb443112)

- **作者**: Rita Brugarolas
- **时间**: 2026-12-25T05:42:39Z
- **提交信息**: [Perf] [AMD] device_communicators: Add Gluon fused TP4 all-reduce + Gemma RMSNorm + per-group FP8 quant for gfx950 (#39140)

Signed-off-by: Rita Brugarolas Brufau <rita.brugarolas.brufau@amd.com>
Signed-off-by: Rita Brugarolas Brufau <rita.brugarolasbrufau@amd.com>
Co-authored-by: Rita Brugarolas Brufau <rita.brugarolas.brufau@amd.com>
Co-authored-by: jacky.cheng <yichiche@amd.com>
Co-authored-by: Xinyi Song <xinyisong0111@gmail.com>
Co-authored-by: HAI <hixiao@gmail.com>

### [7a8df10](https://github.com/sgl-project/sglang/commit/7a8df10cdc0caf670bb5cf3c04d45f596b0e56c9)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T05:40:36Z
- **提交信息**: [Feat] mistral_large_5: Enable HiCache L2/L3, Direct Linker, and PD disaggregation for Sparse MQA (#60503)

### [ccc30a1](https://github.com/sgl-project/sglang/commit/ccc30a18b0a59012bb32ecb1fefd32dc3a7a38b8)

- **作者**: Shuwen Wang
- **时间**: 2026-12-25T05:38:17Z
- **提交信息**: [Fix] test: Use checkpoint level 3 in TestUnifiedMambaHiCache for late-fork reuse (#61398)

### [a636f7e](https://github.com/sgl-project/sglang/commit/a636f7e62951d7607f5784fb32c2159cf82f282f)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T05:33:24Z
- **提交信息**: [Perf] multimodal: Add per-image preprocess cache with single-flight for token-space processor (#60351)

### [7bf16bd](https://github.com/sgl-project/sglang/commit/7bf16bdd3aa2478d8ec866c230beba1bb689f2d7)

- **作者**: John
- **时间**: 2026-12-25T05:24:07Z
- **提交信息**: [Perf] [NVIDIA] attention: Gather replicated DP inputs by attention TP rank (#60015)

Co-authored-by: Alex Nails <alex.nails@radixark.ai>
Co-authored-by: Xinyuan Tong <115166877+JustinTong0323@users.noreply.github.com>

### [cc617d8](https://github.com/sgl-project/sglang/commit/cc617d86386d4a40fd541b169e4f9fda1c4b0a8f)

- **作者**: misha-chertushkin
- **时间**: 2026-12-25T05:20:30Z
- **提交信息**: [Fix] model_loader: Return replaced weights to the device after each post-load hook (#50376)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [1b0b68c](https://github.com/sgl-project/sglang/commit/1b0b68c5b09a78cb4a6a40e1661ab5eba5e55b62)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-25T05:16:10Z
- **提交信息**: [Feat] model: Support Hy4.1-flash with IndexPool/Engram cache and fused MLA/iHC kernels (#61216)

### [61b57b8](https://github.com/sgl-project/sglang/commit/61b57b849544d5db34f48db151b0fae02a460dff)

- **作者**: Tuan Nguyen Gia
- **时间**: 2026-12-25T05:13:03Z
- **提交信息**: [Perf] [AMD] quark: Tune the gfx942 W4A16 MoE GEMM tiles for MiniMax-M3.1-Flash (#54728)

Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: YC Yen-Ching Tseng <yctseng@amd.com>
Co-authored-by: kk <43161300+kkHuang-amd@users.noreply.github.com>
Co-authored-by: tuan.nguyengia@amd.com <tuan.nguyengia@amd.com@tus1-p15-g56.tus.tensorwave.lan>
Co-authored-by: tuan.nguyengia@amd.com <tuan.nguyengia@amd.com@tus1-p15-g43.tus.tensorwave.lan>
Co-authored-by: HAI <hixiao@gmail.com>

### [5ee6b01](https://github.com/sgl-project/sglang/commit/5ee6b01bad88dc047d098d1d71363e9204cfb927)

- **作者**: Sathvik Vadari
- **时间**: 2026-12-25T05:12:45Z
- **提交信息**: [Doc] [NVIDIA] docs: Document CUDA_DISABLE_PERF_BOOST for idle GPU power (#55057)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c05a797](https://github.com/sgl-project/sglang/commit/c05a797730205961c3becaf05358ccc6f7606906)

- **作者**: Shuwen Wang
- **时间**: 2026-12-25T05:05:55Z
- **提交信息**: [Feat] mamba: Keep prefill and decode checkpoints by default at level 2 (#58280)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: ericxk <4719594+ericxk@users.noreply.github.com>

### [afcbc97](https://github.com/sgl-project/sglang/commit/afcbc97df1a4d916cbf9e87603aceb2ddcd9b4bc)

- **作者**: Mick
- **时间**: 2026-12-25T04:53:07Z
- **提交信息**: [Perf] multimodal/cache: Pack lossless uint8 single-frame image patches for Qwen-VL (#61137)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [406b6b2](https://github.com/sgl-project/sglang/commit/406b6b2a265da47476fc6578ad5b37033d038028)

- **作者**: metamergebot
- **时间**: 2026-12-25T04:40:49Z
- **提交信息**: [Fix] srt: Apply the ZMQ peer allowlist to the cross-node shm_broadcast XPUB (#61369)

Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [d665f1c](https://github.com/sgl-project/sglang/commit/d665f1ccce871646a4d8a8264a3942cf9785f804)

- **作者**: metamergebot
- **时间**: 2026-12-25T04:40:15Z
- **提交信息**: [Fix] rust-server: Expose a scheduler waker so a package's own queue ends the idle wait at once (#61324)

Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [aff33df](https://github.com/sgl-project/sglang/commit/aff33df2814c2b3a55a65d767b404db42c0bd3d7)

- **作者**: metamergebot
- **时间**: 2026-12-25T04:39:52Z
- **提交信息**: [Fix] rotary_embedding: Compute inv_freq under the cache device when extending cos_sin_cache (#61179)

Co-authored-by: 842974287 <842974287@users.noreply.github.com>

### [fcc3e23](https://github.com/sgl-project/sglang/commit/fcc3e23d06e86a3b10eb83f1c29baebbf5942793)

- **作者**: Mick
- **时间**: 2026-12-25T04:30:08Z
- **提交信息**: [CI] lint: Compare test anti-patterns against incoming main during a sync (#58846)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [1753b80](https://github.com/sgl-project/sglang/commit/1753b80f26357a16e106975292fb868bbccb9ecb)

- **作者**: Mick
- **时间**: 2026-12-25T04:29:13Z
- **提交信息**: [Fix] observability: Isolate scheduler metric recordings across test attempts (#58972)

Signed-off-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: sglang-bot <sglangbot@gmail.com>

### [bd2e0ed](https://github.com/sgl-project/sglang/commit/bd2e0edd7747395cd614e9f96d967e03fd2a42e9)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-25T03:36:51Z
- **提交信息**: [CI] diffusion: Refresh the B200 Ideogram-4 NVFP4 GT after #58529 and #61276 (#61376)

### [be7b084](https://github.com/sgl-project/sglang/commit/be7b084c2d4c67c6a760e46ae222b9e787ce8d10)

- **作者**: metamergebot
- **时间**: 2026-12-25T03:22:44Z
- **提交信息**: [Feat] mem_cache: Let an embedder observe access ticks and Full device evictions in the Rust tree core (#61325)

Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [9c50f1e](https://github.com/sgl-project/sglang/commit/9c50f1ec13606e608f8fd0951edd44fd472ea4b5)

- **作者**: dini-decagon
- **时间**: 2026-12-25T03:22:20Z
- **提交信息**: [Fix] [NVIDIA] gdn: Replace BF16 Newton-Schulz with FP32 forward substitution in Blackwell CuTeDSL GDN kernel (#57192)

Co-authored-by: Devin <158243242+devin-ai-integration[bot]@users.noreply.github.com>

### [9ea7e80](https://github.com/sgl-project/sglang/commit/9ea7e805a447b9d647c60d7fe5b134a975c7f4c0)

- **作者**: Mick
- **时间**: 2026-12-25T03:08:08Z
- **提交信息**: [Fix] test: Remove removed SGLANG_ENABLE_UOCR_SHM_WRAP_MODEL_DATA patch in SHM write test (#61354)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d2f2828](https://github.com/sgl-project/sglang/commit/d2f2828c11263e10e13169222cf6ef4ff02d87be)

- **作者**: DarkSharpness
- **时间**: 2026-12-25T02:39:48Z
- **提交信息**: [Fix] dsa: Align empty k-pool logits row stride for top-k v2 (#60638)

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [63a83ab](https://github.com/sgl-project/sglang/commit/63a83ab5ba3e5d8d73e73e5da7f2a8069abd05ae)

- **作者**: Hsiu-Chun, Hung
- **时间**: 2026-12-25T02:39:02Z
- **提交信息**: [Perf] [AMD] moe: Gluon FP8 MoE kernel for gpt-oss on gfx1250 (#60764)

Co-authored-by: Hung <Emmanuel0612@users.noreply.github.com>
Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Bingxu Chen <bingxche@amd.com>

### [f12a31d](https://github.com/sgl-project/sglang/commit/f12a31d04834d841cddb1ac081676bda7654a11d)

- **作者**: Siju Samuel
- **时间**: 2026-12-25T02:32:33Z
- **提交信息**: [Feat] [Intel] mem_cache: Enable the Rust TreeCore on XPU (#60820)

Co-authored-by: Ma Mingfei <mingfei.ma@intel.com>

### [acb5ecb](https://github.com/sgl-project/sglang/commit/acb5ecb2307f320ce7ff39b4683a40b540855957)

- **作者**: Xiaojia Wu
- **时间**: 2026-12-25T02:28:15Z
- **提交信息**: [Fix] kernels: Keep SmallFieldCopyPlan descriptors on CPU under a CUDA default device (#58674)

Signed-off-by: wuxiaojia <wuxiaojia.wxj@alibaba-inc.com>

### [40a21ab](https://github.com/sgl-project/sglang/commit/40a21ab952c02396bbe43679ed8444246fcf0225)

- **作者**: HEX1A0A
- **时间**: 2026-12-25T02:22:01Z
- **提交信息**: [Feat] [NPU] deepseek-v4: Support BF16 rollouts on Ascend 950 (#60692)

### [989c383](https://github.com/sgl-project/sglang/commit/989c383f9b636679647a3a26ae91dfb35b6e6500)

- **作者**: Shangming Cai
- **时间**: 2026-12-25T02:16:01Z
- **提交信息**: [Fix] test: Stop patching the env switch #60271 removed from model-data SHM wrap (#61364)

### [09272f0](https://github.com/sgl-project/sglang/commit/09272f01dea04721f2943c2c3831c70c7261cea4)

- **作者**: Wenbo Jiang
- **时间**: 2026-12-25T02:15:33Z
- **提交信息**: [Refactor] pd: Move NIXL onto the Transport control plane (#54002)

Co-authored-by: Banruo Liu <lichangxinlivingshade@gmail.com>
Co-authored-by: Shangming Cai <csmthu@gmail.com>

### [da2234b](https://github.com/sgl-project/sglang/commit/da2234b05b63997a8678f0888546aa439cd0eb1a)

- **作者**: desmond-intel
- **时间**: 2026-12-25T02:09:29Z
- **提交信息**: [Feat] [XPU] encoder: Support NomicBERT embeddings and InternVL3_5 (#35304)

Co-authored-by: ashwini rathi <ashwini.rathi@intel.com>

### [286042a](https://github.com/sgl-project/sglang/commit/286042aafb91db688e226d264a2781d3927d56d0)

- **作者**: Liangsheng Yin
- **时间**: 2026-12-25T01:48:27Z
- **提交信息**: [Fix] spec: Expose `BaseSpecWorker` resource hooks and fix graph/export bugs (#61349)

### [28bf137](https://github.com/sgl-project/sglang/commit/28bf1376b2c91ac00286b2c2a168d49bb22c3bcc)

- **作者**: BourneSun0527
- **时间**: 2026-12-25T01:24:37Z
- **提交信息**: [Feat] [NPU] deepseek-v4.1: Support interleaved prefill context parallelism (#54400)

Signed-off-by: BourneSun0527 <934715052@qq.com>
Co-authored-by: sglang-npu-bot <sglangnpu@163.com>

### [ec5c3a6](https://github.com/sgl-project/sglang/commit/ec5c3a6349dcde1b375371cfff27ae729f1444e7)

- **作者**: Manrique
- **时间**: 2026-12-25T00:58:19Z
- **提交信息**: [Fix] model_loader: Bound the memory of dummy FP8 weight initialization (#56043)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [a894e0f](https://github.com/sgl-project/sglang/commit/a894e0f7d2f3b5cf307525fd511fea9154d53a63)

- **作者**: chuan932
- **时间**: 2026-12-25T00:46:16Z
- **提交信息**: [Feat] model_loader: Auto-enable checkpoint prefetch on network filesystems (NFS/Lustre) (#37806)

Signed-off-by: chao.huan <chao.huan@nio.com>
Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

### [f6427c5](https://github.com/sgl-project/sglang/commit/f6427c52bd36cb10323b86b653d7535c96ae6136)

- **作者**: Muqi Li
- **时间**: 2026-12-25T00:42:13Z
- **提交信息**: [Fix] model-loader: Fail fast when indexed shards are missing from directory listing (#57273)

Co-authored-by: Brayden Zhong <b8zhong@uwaterloo.ca>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-26
**监控日期**: 2026-12-25
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1325
- **最后更新**: 2026-12-24T05:19:55Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-26
**监控日期**: 2026-12-25
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 99604
- **最后更新**: 2026-12-26T02:15:34Z

## 提交统计

- **昨日提交总数**: 51
- **提交者数量**: 43
- **主要提交者**: Yizhou, Li, Or Ozeri

## AI分析总结

## vLLM 昨日提交分析（共51条）

### 1. 主要更新类型
- **Bug修复**占比最高（约20条），涵盖KV Offload、多模态、Rust前端、内核等领域
- **性能优化**约10条，集中在KV连接器、MoE量化、多模态缓存
- **功能新增/支持**约10条，包括新模型（Ling 3.3 Flash、GLM-5.3-Flash、Kimi K3）和硬件（XPU、ROCm）
- **重构与文档**约6条，涉及EC连接器包化、看门狗重构、CUDA Graph文档

### 2. 关键变更点及与项目方向的关系
- **KV Offload/KV Connector持续深化**：批量管理器查找、msgpack序列化、chunked load提交、FS队列指标导出等，支撑vLLM"低成本大模型服务"目标中的分层存储与大规模部署能力
- **EC（编码器连接器）生态完善**：子包重构、生产者跳过绕过编码器的项、文件系统淘汰顺序确定性化，提升多模态流水线的可维护性
- **新模型快速接入**：Ling 3.3 Flash的CSA/MLA DSpark支持、GLM-5.3-Flash的FNUZ NaN修复与K池预填充优化，体现对前沿模型的跟进
- **硬件多元化**：ROCm（gfx942、AITer MLA Sparse）、Intel XPU（head size 320 FlashAttention MLA）、HY4 Elastic EP，扩大硬件覆盖面

### 3. 项目影响与潜在意义
- KV Offload系列修复（失败时排空FS完成、仅提交实际读取的chunks）显著提升分层卸载的**可靠性**，是生产级部署的关键
- 混合Mamba模型前向锚定发送、HF3FS批量gather/scatter、FP8量化与UE8M0散射融合，直接降低推理**延迟与吞吐开销**
- JIT内核预热与enforce_eager解耦、tokenizer词表缓存优化，改善**启动与运行时性能**
- 发布流水线移除PyPI上传步骤，反映**发布流程调整**

### 4. 值得关注的技术点
- **AI辅助开发常态化**：近半数提交含vllm-agent、Claude、Codex等共同署名，体现AI参与核心开发的工作流
- **get_device_attribute缓存陈旧问题**及其NVFP4内核修复，涉及跨设备上下文的细微陷阱
- **EPLB profile屏障限定EP组**、Kimi K3 PDL竞态修复，展现大规模并行场景下同步语义的复杂性
- **Rust前端**多条修复（JSON schema校验、tiktoken加载、多模态function_call_output），说明Rust前端正走向成熟

### 5. 对项目发展的意义
结合README"Easy, fast, and cheap LLM serving"的定位，这批提交呈现三线并进：**cheap**（KV Offload/EC分层存储可靠性提升）、**fast**（多项内核与缓存性能优化、CUDA Graph扩展到ViT编码器）、**easy**（新模型配方、文档补充、错误提示改进）。同时ROCm/XPU/HY4的持续投入表明vLLM在保持CUDA主导的同时积极扩展异构硬件生态，对项目成为跨硬件、生产级LLM服务基础设施具有重要意义。

## 详细提交记录

### [0e94d32](https://github.com/vllm-project/vllm/commit/0e94d321cae600b177156c72d74fcf8dc887780a)

- **作者**: stefankoncarevic
- **时间**: 2026-12-25T18:34:14Z
- **提交信息**: [CI][ROCm] Run the ShardQ builder route test on ROCM_AITER_MLA_SPARSE and mirror ShardQ Metadata (#77839)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [a29e776](https://github.com/vllm-project/vllm/commit/a29e776ce1705c3976f375441aec6cb2afed8f1f)

- **作者**: Jee Jee Li
- **时间**: 2026-12-25T14:42:56Z
- **提交信息**: [HYV4][Cleanup] Remove unreachable HPC iHC ops (#76801)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>

### [8034750](https://github.com/vllm-project/vllm/commit/803475050de5cdd7eb517a4882c818f0cdff911d)

- **作者**: cui
- **时间**: 2026-12-25T13:55:01Z
- **提交信息**: [Bugfix][KV Offload] Drain remaining FS completions on failed wait and shutdown (#77820)

Signed-off-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: cui <316285071+theBestCastle97@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0e7b326](https://github.com/vllm-project/vllm/commit/0e7b3266e188392281815122cf4c11e36b12188e)

- **作者**: JimmyMeng
- **时间**: 2026-12-25T13:54:49Z
- **提交信息**: [KV Offload] Support store_trigger="on_preemption" in TieringOffloadingSpec (#77597)

Signed-off-by: Mengmj <34678846+Mengmj@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c7eed57](https://github.com/vllm-project/vllm/commit/c7eed57d44ab54794f65d5e6aea1d69e510d5f11)

- **作者**: zhihangwu
- **时间**: 2026-12-25T13:54:34Z
- **提交信息**: [Bugfix][Kernel] Pass input device index to get_device_attribute in NVFP4 quant kernels (#77094)

Signed-off-by: zhihangwu <747026782@qq.com>

### [999a4e7](https://github.com/vllm-project/vllm/commit/999a4e760afe903c0e887dbf1969166fb621f077)

- **作者**: zexplorerhj
- **时间**: 2026-12-25T13:03:21Z
- **提交信息**: [Recipe] Add Ling-3.3-flash (#77850)

Signed-off-by: zexplorerhj <zhjoneson@163.com>

### [d6a1725](https://github.com/vllm-project/vllm/commit/d6a17259adf42cc5f4e8a28ac7a00362a0bee31b)

- **作者**: wenjinhust
- **时间**: 2026-12-25T12:47:55Z
- **提交信息**: [Feat][Frontend] Refactor watchdog for fault tolerance (#76093)

Signed-off-by: wenjinhust <wenjin.sh@huawei.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fbad252](https://github.com/vllm-project/vllm/commit/fbad252b9dd2b4e89736a968cfad98bb4a49a7bd)

- **作者**: LeiYang
- **时间**: 2026-12-25T12:18:48Z
- **提交信息**: [Bugfix][Multimodal] Preserve Qwen3-VL M-RoPE positions across pruned video chunks (#75854)

Signed-off-by: Yang LEI2 <yang.lei2@nio.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [c36c39c](https://github.com/vllm-project/vllm/commit/c36c39c4149f140bf1cf887a857140c473ead3f7)

- **作者**: Or Ozeri
- **时间**: 2026-12-25T11:59:09Z
- **提交信息**: [KV Offload] Batch manager lookups over ordered key slices (#74370)

Signed-off-by: Or Ozeri <oro@il.ibm.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4a12e10](https://github.com/vllm-project/vllm/commit/4a12e106525fecb72fe8b2bf366873b105bf5caf)

- **作者**: Tianle Wang
- **时间**: 2026-12-25T11:55:07Z
- **提交信息**: [Bugfix][ROCm][GLM-5.3-Flash] Keep the FNUZ NaN byte out of the indexer query on gfx942 (#76117)

Signed-off-by: Tianle Wang <tianlwan@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [14ba234](https://github.com/vllm-project/vllm/commit/14ba2347ad3eb3e4a50bf60959fbaf5058b68b85)

- **作者**: zexplorerhj
- **时间**: 2026-12-25T11:22:35Z
- **提交信息**: [Model] Add Ling 3.3 Flash CSA and MLA DSpark support (#77379)

### [3836028](https://github.com/vllm-project/vllm/commit/38360287b4a048aad89c34e0d4056582662b9b52)

- **作者**: GuorongYe
- **时间**: 2026-12-25T10:48:23Z
- **提交信息**: [Metrics][EC] Honor collect_stats across ECCPU and ECTiering scheduler and worker (#77739)

Signed-off-by: grYe99 <guorongye99@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Tianyu Guo <guoty@inferact.ai>

### [40f4930](https://github.com/vllm-project/vllm/commit/40f4930d4b8b3a93e9efb24a68b960705c2c2a9e)

- **作者**: Therapy
- **时间**: 2026-12-25T10:38:11Z
- **提交信息**: [Bugfix][EC Connector] Skip items that bypass the encoder on the producer (#77611)

Signed-off-by: Therapy <2sh0430@naver.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c5b74da](https://github.com/vllm-project/vllm/commit/c5b74da384abfc251e8472605dcab28e061c82f4)

- **作者**: Yaodong Shen (buduoqiu)
- **时间**: 2026-12-25T09:59:31Z
- **提交信息**: [MM][CG] Support ViT encoder CUDA Graph for LLaVA-NeXT (#74543)

Signed-off-by: buduoqiu <shenyaodong@hhu.edu.cn>
Co-authored-by: Shanshan Shen <467638484@qq.com>
Co-authored-by: Cyrus Leung <tlleungac@connect.ust.hk>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [9360f07](https://github.com/vllm-project/vllm/commit/9360f07f59b1a2e5fd20f77b9ba204af3ed2d921)

- **作者**: stefankoncarevic
- **时间**: 2026-12-25T09:59:18Z
- **提交信息**: [CI][ROCm] Clean up once per file in the Basic Models (Other) unit tests and run them in one command (#77809)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>

### [d916234](https://github.com/vllm-project/vllm/commit/d9162342dbdaec8fca5f6dba70ec01c506fc1d9d)

- **作者**: Kevin H. Luu
- **时间**: 2026-12-25T09:48:14Z
- **提交信息**: [CI/Build] Remove PyPI upload step from release pipeline (#77815)

Signed-off-by: khluu <khluu000@gmail.com>

### [6b05b3e](https://github.com/vllm-project/vllm/commit/6b05b3e846e8e88148f806cbf46abe9f263e0cf5)

- **作者**: xingjie zhou
- **时间**: 2026-12-25T09:32:21Z
- **提交信息**: [Perf][KVConnector] Enable forward-anchored sends for hybrid Mamba models (#77720)

Signed-off-by: zhouxingjie01 <zhouxingjie01@baidu.com>
Co-authored-by: zhouxingjie01 <zhouxingjie01@baidu.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4294943](https://github.com/vllm-project/vllm/commit/4294943e27536e6e5b42ed2b6bb8f00ef879e82b)

- **作者**: Jade Zheng
- **时间**: 2026-12-25T09:19:20Z
- **提交信息**: [Bugfix][Attention] Warm up prefill metadata kernels for PCP segments (#77788)

Signed-off-by: Zheng Shoujian <zheng.shoujian@outlook.com>
Co-authored-by: OpenAI Codex <codex@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [baf0d30](https://github.com/vllm-project/vllm/commit/baf0d30e239bc7107513a12cf7fe4cb1698ad2d2)

- **作者**: Xun Sun
- **时间**: 2026-12-25T08:46:48Z
- **提交信息**: [Perf][KV Connector] Batch HF3FS gather and scatter (#76301)

Signed-off-by: Xun Sun <UNIDY2002@outlook.com>

### [a1ce11d](https://github.com/vllm-project/vllm/commit/a1ce11d43ac55b98665ed5c0f03bc07b7d6193ee)

- **作者**: Tianyu Guo
- **时间**: 2026-12-25T08:32:47Z
- **提交信息**: [Refactor][EC] Move each EC connector into its own subpackage (#77520)

Signed-off-by: Tianyu Guo <guoty@inferact.ai>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [94fa093](https://github.com/vllm-project/vllm/commit/94fa0938eedf2ecda699e316d8518b62d2b5bb84)

- **作者**: Tony Lin
- **时间**: 2026-12-25T08:32:37Z
- **提交信息**: [HY4/Flash][Elastic EP] Support Elastic EP for HY4 & HY4 Flash (#77505)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [43c683b](https://github.com/vllm-project/vllm/commit/43c683b61efae131ab443c6a44b26858f903e1c1)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-25T08:31:06Z
- **提交信息**: [Docs] Explain CUDA graph capture and dispatch in Model Runner V2 (#77759)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [207ec0a](https://github.com/vllm-project/vllm/commit/207ec0ae0055010a75ce61051384f9fb0be0bb22)

- **作者**: Jade Zheng
- **时间**: 2026-12-25T08:25:03Z
- **提交信息**: [Core] Decouple JIT kernel warmup from enforce_eager (#77741)

Signed-off-by: Zheng Shoujian <zheng.shoujian@outlook.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [f292bb3](https://github.com/vllm-project/vllm/commit/f292bb375b922d6db986a95a6c730fd5fe2d1a19)

- **作者**: Li
- **时间**: 2026-12-25T08:12:51Z
- **提交信息**: [Perf][Model] Ergo: don't copy the tokenizer vocabulary on every get_vocab() call (#75300)

Signed-off-by: Li Zhang <lzhanga@amazon.com>
Co-authored-by: Li Zhang <lzhanga@amazon.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Jee Jee Li <pandaleefree@gmail.com>

### [fab14fb](https://github.com/vllm-project/vllm/commit/fab14fb6b0ee52c266548c66ba6fe5a7fcb26bb1)

- **作者**: Yufeng He
- **时间**: 2026-12-25T08:05:34Z
- **提交信息**: [Bugfix][Rust Frontend] Reject non-object JSON schemas before engine decode (#76966)

Signed-off-by: Yufeng He <40085740+he-yufeng@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [928e344](https://github.com/vllm-project/vllm/commit/928e3447a8990dd8a60aeaca20952627f7534c4c)

- **作者**: Qi Wang
- **时间**: 2026-12-25T08:03:59Z
- **提交信息**: [Perf][Multimodal] Avoid re-encoding images while a local CPU save is in flight (#76964)

Signed-off-by: Qi Wang <qiwa@nvidia.com>
Signed-off-by: furionw <qiwa@nvidia.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: Codex <codex@openai.com>

### [006f40e](https://github.com/vllm-project/vllm/commit/006f40e693be49edae07226624e9450c0f06f3ad)

- **作者**: Tony Lin
- **时间**: 2026-12-25T08:01:31Z
- **提交信息**: [Test][EC] Make filesystem eviction order deterministic (#77778)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [4102f61](https://github.com/vllm-project/vllm/commit/4102f61c7ae5899d9413bed67a5e8b36d773c5a8)

- **作者**: Misha Goin
- **时间**: 2026-12-25T08:01:18Z
- **提交信息**: [Frontend][Doc] Warn when `vllm download-kernels` finds a non-CUDA PyTorch (#76980)

Signed-off-by: mgoin <mgoin64@gmail.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [40923fc](https://github.com/vllm-project/vllm/commit/40923fc9213a3263d76a5b78fa9f2396e10058e9)

- **作者**: Yan Ma
- **时间**: 2026-12-25T07:31:09Z
- **提交信息**: [XPU] Enable FlashAttention MLA for head size 320 (#77705)

Signed-off-by: Yan Ma <yan.ma@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [3fdb2c4](https://github.com/vllm-project/vllm/commit/3fdb2c4cb5209ef8606db62424962d8c87c064ee)

- **作者**: sssqqeer
- **时间**: 2026-12-25T07:29:18Z
- **提交信息**: [KV Offload] Make store outputs and their specs decodable from msgpack (#77546)

Signed-off-by: shibin <306219114@qq.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [54dd527](https://github.com/vllm-project/vllm/commit/54dd527291ec58a42afb2a563e8310ab16acd83b)

- **作者**: Sohom chakraborty
- **时间**: 2026-12-25T07:27:38Z
- **提交信息**: [KV Offload] Commit only the chunks a chunked-local load reads (#67069)

Signed-off-by: Sohom Chakraborty <16609933+sohom-cs@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0aa7fa1](https://github.com/vllm-project/vllm/commit/0aa7fa1d45820c68f84311eff691df5ce99b8a7a)

- **作者**: Ronald
- **时间**: 2026-12-25T06:04:04Z
- **提交信息**: [Bugfix][RL] Align Python /finish_weight_update and /weight_checker null model validation with Rust (#77481)

Signed-off-by: Ronald1995 <ronaldautomobile@163.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [22b4575](https://github.com/vllm-project/vllm/commit/22b45754ab824e0c46dd482731087a3fb8adef4f)

- **作者**: Yunwei Li
- **时间**: 2026-12-25T05:57:35Z
- **提交信息**: [Bugfix][EPLB] Scope the profile-pass barrier to the EP group (#71133)

Signed-off-by: Yunwei Li <yunweili372423@gmail.com>
Signed-off-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: yunweili3 <204454694+yunweili3@users.noreply.github.com>

### [537796d](https://github.com/vllm-project/vllm/commit/537796d184e5cf166842545ad584985a2cc06692)

- **作者**: kongxin
- **时间**: 2026-12-25T05:55:56Z
- **提交信息**: [Bugfix] Fall back from DeepGEMM on SM12x when nvcc is older than 13.0 (#69260)

Signed-off-by: kongxin <kongxin326@gmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Wei Zhao <51183510+wzhao18@users.noreply.github.com>

### [34983c8](https://github.com/vllm-project/vllm/commit/34983c8c8381b2ed5aa1a97c1541876edcc0fbfb)

- **作者**: Ziqi Yin
- **时间**: 2026-12-25T05:42:25Z
- **提交信息**: [Perf][MoE] Fuse local FP8 quantization and UE8M0 scatter for DeepGEMM (#75835)

Signed-off-by: Ziqi Yin <62246771+Heisenberg-Yin@users.noreply.github.com>

### [b1c0cbd](https://github.com/vllm-project/vllm/commit/b1c0cbd785c8b039329e6c3c1f8139e8d92b2cae)

- **作者**: wang.yuqi
- **时间**: 2026-12-25T05:37:38Z
- **提交信息**: [Renderer][Entrypoint] Normalize chat template resolution (#77146)

Signed-off-by: wang.yuqi <yuqi.wang@daocloud.io>
Signed-off-by: wang.yuqi <noooop@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [98524f5](https://github.com/vllm-project/vllm/commit/98524f520a7225dcbf34a7cb5347ed6fa9896c30)

- **作者**: zhihangwu
- **时间**: 2026-12-25T05:36:30Z
- **提交信息**: [Bugfix] Fix get_device_attribute returning stale cached values (#71609)

Signed-off-by: zhihangwu <747026782@qq.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [22e9219](https://github.com/vllm-project/vllm/commit/22e9219548a63473616893305162483e5a139b93)

- **作者**: Wei-Cheng (Wayne) Chiu
- **时间**: 2026-12-25T05:26:26Z
- **提交信息**: [Bugfix][Rust Frontend] Load tiktoken files with fastokens so long pieces match tiktoken (#75473)

Signed-off-by: WEI CHENG CHIU <waynehacking8@gmail.com>
Signed-off-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Bugen Zhao <i@bugenzhao.com>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [57dbcd0](https://github.com/vllm-project/vllm/commit/57dbcd0102fb487db0a337ee35ef5a261b60bf9d)

- **作者**: leevan
- **时间**: 2026-12-25T05:26:02Z
- **提交信息**: [Bugfix][Rust Frontend] Accept multimodal parts in Responses function_call_output (#69671)

Signed-off-by: leevan <leevan.bupt@aliyun.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [9d66c74](https://github.com/vllm-project/vllm/commit/9d66c74f130b72796f4361ab42ae8929f529bdf2)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-25T04:59:33Z
- **提交信息**: [Docs] Explain spec-driven TP slicing for KV cache transfers (#77603)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: OpenAI Codex <codex@openai.com>

### [cd13f0f](https://github.com/vllm-project/vllm/commit/cd13f0f388054ff5fada385ee5e96c10540fc771)

- **作者**: Dylan
- **时间**: 2026-12-25T04:58:37Z
- **提交信息**: [Rust Frontend] Bump llm-multimodal to 2.1.0 (#77711)

Signed-off-by: Dylan Chen <dylan@inferact.ai>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [c361397](https://github.com/vllm-project/vllm/commit/c36139748ab255c18e39bd2ad62e8526b2d8142c)

- **作者**: TJian
- **时间**: 2026-12-25T04:23:46Z
- **提交信息**: [ROCm][Kimi-K3] Pass DSpark aux hidden states across pipeline stages (#77239)

Signed-off-by: tjtanaa <tunjian.tan@embeddedllm.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [b4bc667](https://github.com/vllm-project/vllm/commit/b4bc66772fdca85638fe8da7785382a35f9535eb)

- **作者**: aoshen02
- **时间**: 2026-12-25T04:18:56Z
- **提交信息**: [Bugfix][AuxOutput] Share resolve_lm_head helper for tied, VLM, and PP-missing heads (#77353)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [489ff47](https://github.com/vllm-project/vllm/commit/489ff478ff6dd01962f2f2abf54b3467298a204b)

- **作者**: Yizhou
- **时间**: 2026-12-25T03:47:22Z
- **提交信息**: [Bugfix][KV Connector] Handle unequal Mamba scratch counts in Mooncake layerwise transfers (#77129)

Signed-off-by: Yizhou Liu <liu_yizhou@outlook.com>

### [b470a60](https://github.com/vllm-project/vllm/commit/b470a60bfaed17e3930d921f1b5240460f557b6b)

- **作者**: GuorongYe
- **时间**: 2026-12-25T03:42:47Z
- **提交信息**: [Metrics][EC] Export filesystem queue pressure and I/O failures for ECTieringConnector (#77497)

Signed-off-by: grYe99 <guorongye99@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [d0c88fd](https://github.com/vllm-project/vllm/commit/d0c88fdc95b394a9b7da2fbacd9ed9d74c95c2c5)

- **作者**: Thien Tran
- **时间**: 2026-12-25T03:08:02Z
- **提交信息**: [Bugfix][Kimi K3] Fix PDL race between the RecoverSSM flush and the KDA verify (#77681)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com>

### [4232268](https://github.com/vllm-project/vllm/commit/423226899953acb5c12c80c3c1a5f3bb79023a59)

- **作者**: aoshen02
- **时间**: 2026-12-25T03:04:14Z
- **提交信息**: [Bugfix][AuxOutput] Retry Mooncake -703 (REPLICA_IS_NOT_READY) in get_batch_into_mr (#77691)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [0219e1a](https://github.com/vllm-project/vllm/commit/0219e1a3ead00322fb63023ee511f4b0e7c22d5a)

- **作者**: feifei
- **时间**: 2026-12-25T03:01:13Z
- **提交信息**: [Docker][Snapshot] Upgrade bundled CRIU from 4.2.1 to 4.3.1 (#73534)

Signed-off-by: Yunong He <ali_yuno@linux.alibaba.com>

### [e200427](https://github.com/vllm-project/vllm/commit/e200427bbc3f7a93bd69f3ca51b1df49431087f6)

- **作者**: Hangrui Cao
- **时间**: 2026-12-25T02:42:49Z
- **提交信息**: [Bugfix][Frontend] Reject `<decide_streaming>` in Qwen-Audio-Jev decision requests (#77664)

Signed-off-by: HangruiCao2000 <caohangrui2000@gmail.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [91ca40e](https://github.com/vllm-project/vllm/commit/91ca40e5aa9b89aca719cd673c9890364ab1a677)

- **作者**: zz
- **时间**: 2026-12-25T02:25:30Z
- **提交信息**: [Perf][GLM-5.3-Flash] Avoid materializing K-pool prefill windows on NVIDIA (#76881)

Signed-off-by: zhujiale520 <175239653+zhujiale520@users.noreply.github.com>
Co-authored-by: zhujiale520 <175239653+zhujiale520@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0a8fb6e](https://github.com/vllm-project/vllm/commit/0a8fb6e9e92593514e014dbf50c7cbefd5bf813f)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-25T02:00:41Z
- **提交信息**: [Bugfix][EC] Free Mooncake receive slots of images the engine caches (#76579)

Signed-off-by: subhash polisetti <49185065+subhashpolisetti@users.noreply.github.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-26
**监控日期**: 2026-12-25
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8587
- **最后更新**: 2026-12-25T22:48:53Z

## 提交统计

- **昨日提交总数**: 29
- **提交者数量**: 23
- **主要提交者**: Taoxu-AI&Science, Chaoying, peter

## AI分析总结

# vllm-omni 昨日提交分析（29 条）

## 1. 主要更新类型

- **Bug 修复为主**（约 10 条）：涉及流式输出、LoRA、数据并行校验、共享内存端点、denoise 图释放等
- **性能优化**（约 8 条）：注意力布局重编译、VAE tile 向量化、共享内存开销降低、QKV 打包融合等
- **硬件适配**（约 7 条）：Ascend/NPU 与 XPU 平台的大量专项优化
- **功能新增**（约 3 条）：P-Image-OSS 文生图、Higgs Audio v2 状态管理、BF16 DiT 投影
- **CI/构建改进**（2 条）：任务过滤回退、CPU ring worker 启动分离
- **文档/验证**（1 条）：RTX 4090 上的 Vidu-S3 验证

## 2. 关键变更点与项目方向的关系

- **多模态模型深度打磨**：MiniCPM-o 4.5、MiniMax-H3、Cosmos3、Vidu S3、LTX-2 等模型获得集中修复与优化，呼应 README 中"全模态模型服务"的核心定位。
- **Diffusion 管线可靠性**：denoise 图与 pipeline 生命周期绑定、forward 绑定的 preflight/undo 机制，表明项目正在系统性治理扩散生成链路的资源管理问题。
- **国产/异构硬件战略**：Ascend（约 6 条）与 XPU 的专项提交占比显著，显示项目在积极拓展非 CUDA 生态，扩大"cheap serving"的适用范围。
- **端到端流式体验**：流式视频聊天保留重复文本 delta、Duplex 基准测试拆分 TTFT/TTFP，说明团队关注实时交互质量指标。

## 3. 对项目的影响和潜在意义

- 修复类提交降低了生产环境崩溃与静默错误风险（如 rollout 权重发布前需 worker 确认、DP 不支持时提前拒绝）。
- Ascend/XPU 优化提升异构平台的推理吞吐与内存效率，有助于降低多模态服务成本。
- 扩散链路共享内存与图生命周期修复减少内存泄漏，提升长时服务稳定性。
- CI 改进减少流水线误报，加速贡献者迭代。

## 4. 值得关注的技术点

- **注意力布局动态重编译**（#12828、#12808）：forward 后重新绑定并重编译注意力布局，以及 local transformer forward 绑定的 preflight/undo——这是一套较精密的运行时图管理机制。
- **π0/OpenPI 客户端校验**（#12980）：对 action 与 camera 设置做广播前验证，体现服务端-客户端契约的严格化。
- **跨 TP 的 LoRA fused QKV 拆分**（#12449）：按全局 Q/K/V 宽度切分 adapter 行，解决张量并行下 LoRA 权重错位问题。
- **Ascend 单 token 图 replay 恢复**（#13026）：per-graph 更新策略恢复图重放，对 NPU 推理性能意义重大。
- **BWE vocoder 的 CPU 回退**（#10273）：平台缺少 window kernel 时在 CPU 构建，体现可移植性设计。

## 5. 基于 README 背景的影响评估

README 强调"Easy, fast, and cheap omni-modality model serving"。这批提交从三个维度支撑该目标：

- **Easy**：更严格的前置校验（DP、π0 设置）让错误尽早暴露，减少用户调试成本；文档补验证据（RTX 4090）降低入门门槛。
- **Fast**：注意力重编译、VAE 向量化、QKV 融合、共享内存优化直接提升关键路径性能；Ascend/XPU 优化拓展"fast"到更多硬件。
- **Cheap**：异构硬件支持与内存治理降低单请求成本，符合低成本服务的承诺。

总体而言，这批提交以**稳定性加固和异构硬件深度优化**为主旋律，是项目从功能铺设期向生产就绪期过渡的典型信号，对推进多模态服务的广泛落地具有实际价值。

## 详细提交记录

### [4b5fb0b](https://github.com/vllm-project/vllm-omni/commit/4b5fb0bb0e9be0a05914e564c2fdfc648c3f13ea)

- **作者**: EddieTzy
- **时间**: 2026-12-25T12:21:30Z
- **提交信息**: [Model] Keep Higgs Audio v2 MRv2 delay state on the GPU (#12413)

Signed-off-by: 陶子粤 <1137898187@qq.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>

### [ee778cb](https://github.com/vllm-project/vllm-omni/commit/ee778cb3a11694e12bf181a7536706bcea7afccc)

- **作者**: wangyu
- **时间**: 2026-12-25T11:13:23Z
- **提交信息**: [CI/Build] Fall back to Ready filtering when a declared job is missing (#13049)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [75221c2](https://github.com/vllm-project/vllm-omni/commit/75221c25c1492c5858271f51c01df73b0cc4ab01)

- **作者**: mooncake2026
- **时间**: 2026-12-25T10:49:09Z
- **提交信息**: [Bugfix] Validate π0 action and camera settings advertised to OpenPI clients (#12980)

Signed-off-by: mooncake2026 <284529637+mooncake2026@users.noreply.github.com>
Co-authored-by: mooncake2026 <284529637+mooncake2026@users.noreply.github.com>

### [4e8a866](https://github.com/vllm-project/vllm-omni/commit/4e8a866ea2afe0ffdbbf1011fb27691d4aeea8ef)

- **作者**: Dong1017
- **时间**: 2026-12-25T09:50:58Z
- **提交信息**: [Core][Diffusion] Rebind and recompile attention layouts after forward changes (#12828)

Signed-off-by: Dong1017 <xwdong1998@163.com>
Signed-off-by: dongxw <dongxw@users.noreply.github.com>
Co-authored-by: dongxw <dongxw@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [5c33e22](https://github.com/vllm-project/vllm-omni/commit/5c33e22bd4c926156f77ba90325649d49521cb39)

- **作者**: Mehdy Bohlool
- **时间**: 2026-12-25T08:35:02Z
- **提交信息**: [Bugfix][LTX-2] Build the BWE vocoder and its resampler filter on CPU when the platform lacks window kernels (#10273)

Signed-off-by: Mehdy Bohlool <bohlool@gmail.com>
Signed-off-by: Mehdy Bohlool <mehdy@google.com>
Co-authored-by: Isotr0py <Isotr0py@outlook.com>
Co-authored-by: Gao Han <hgaoaf@connect.ust.hk>

### [259e5dc](https://github.com/vllm-project/vllm-omni/commit/259e5dce37d49ca025c3e5d00f66fd618306fad0)

- **作者**: ZacheryAU
- **时间**: 2026-12-25T08:33:14Z
- **提交信息**: [Duplex][Benchmark] Split Per-Response server TTFT and TTFP of MiniCPM-o 4.5 (#12339)

### [098a400](https://github.com/vllm-project/vllm-omni/commit/098a400b77e7def8a913fbf270237f63ac8df2db)

- **作者**: Chaoying
- **时间**: 2026-12-25T08:32:49Z
- **提交信息**: [Bugfix][LoRA] Split fused QKV adapter rows by global Q/K/V widths on TP (#12449)

Signed-off-by: linchaoying6 <linchaoying6@jd.com>
Co-authored-by: linchaoying6 <linchaoying6@jd.com>

### [e9119de](https://github.com/vllm-project/vllm-omni/commit/e9119ded058f40956d254d72b1d44b3caacaba9b)

- **作者**: Chendi.Xue
- **时间**: 2026-12-25T08:32:26Z
- **提交信息**: [Platform][XPU] Route MAGI-2 compile-boundary stream-capture check through the platform hook (#12942)

Signed-off-by: Chendi Xue <chendi.xue@intel.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [a1933be](https://github.com/vllm-project/vllm-omni/commit/a1933beec0588c95f9f4ef7b64a454425930ecf0)

- **作者**: yezhi0312
- **时间**: 2026-12-25T08:31:34Z
- **提交信息**: [Hardware][Ascend] Restore MiniCPM-o 4.5 single-token graph replay with per-graph updates (#13026)

Signed-off-by: yezhi0312 <liuyue199903@icloud.com>
Co-authored-by: yezhi0312 <liuyue199903@icloud.com>

### [48fad51](https://github.com/vllm-project/vllm-omni/commit/48fad51ab4a1caea843b58dcd5103674b7d8f80c)

- **作者**: amy-why-3459
- **时间**: 2026-12-25T08:30:57Z
- **提交信息**: [Model] Disable MiniCPM-o 4.5 single-GPU CUDA EPD defaults (#13054)

Signed-off-by: amy-why-3459 <wuhaiyan17@huawei.com>

### [46db3a5](https://github.com/vllm-project/vllm-omni/commit/46db3a5fcde747f719ae4619f9a35c94fdbbaaeb)

- **作者**: Peipei
- **时间**: 2026-12-25T08:27:38Z
- **提交信息**: [Hardware][Ascend] Support online MXFP8 for Vidu S3 on 950DT (#12043)

Signed-off-by: booker123456 <51022443+booker123456@users.noreply.github.com>
Signed-off-by: Peipei <51022443+booker123456@users.noreply.github.com>

### [a095213](https://github.com/vllm-project/vllm-omni/commit/a095213bb831eae09f59830157e17227d1f135e3)

- **作者**: Taoxu-AI&Science
- **时间**: 2026-12-25T08:15:30Z
- **提交信息**: [Bugfix] Require worker confirmation before publishing rollout weights (#12415)

Signed-off-by: Taoxu-unihannover <65134665+Taoxu-unihannover@users.noreply.github.com>
Signed-off-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>
Co-authored-by: SYLAR <125541396+lishunyang12@users.noreply.github.com>

### [6d9db07](https://github.com/vllm-project/vllm-omni/commit/6d9db07308b7b70d6bb7ff514bf171ffe07843f5)

- **作者**: EddieTzy
- **时间**: 2026-12-25T08:11:23Z
- **提交信息**: [Model] Add opt-in BF16 DiT projections for Qwen2.5-Omni Code2Wav (#12542)

Signed-off-by: 陶子粤 <1137898187@qq.com>

### [c1a37ea](https://github.com/vllm-project/vllm-omni/commit/c1a37ea4b69e939bc55a3d564ed010b3f07962e6)

- **作者**: xdlsy
- **时间**: 2026-12-25T07:31:17Z
- **提交信息**: [Hardware][Ascend] Optimize MiniMax-H3 encoder staging and allocator reuse (#10169)

Signed-off-by: xutianchun <xutianchun@bytedance.com>
Signed-off-by: liusiyuan <756087182@qq.com>
Signed-off-by: xdlsy <49227709+xdlsy@users.noreply.github.com>
Signed-off-by: LiuSiyuan <lsy@LiuSiyuandeMacBook-Pro.local>
Co-authored-by: xutianchun <xutianchun@bytedance.com>
Co-authored-by: TRAE CLI <traecli@bytedance.com>
Co-authored-by: LiuSiyuan <lsy@LiuSiyuandeMacBook-Pro.local>

### [ec62c9b](https://github.com/vllm-project/vllm-omni/commit/ec62c9b940685183e1f49ca971cd496d86ed6ad8)

- **作者**: EddieTzy
- **时间**: 2026-12-25T07:15:40Z
- **提交信息**: [Bugfix][Model] Enable regional compilation for the Stable Audio 3 DiT (#12470)

Signed-off-by: EddieTzy <106955248+EddieTzy@users.noreply.github.com>

### [2ffb5e6](https://github.com/vllm-project/vllm-omni/commit/2ffb5e6ee8243b4e8e08f5f350db2999d00ae560)

- **作者**: Dong1017
- **时间**: 2026-12-25T06:04:43Z
- **提交信息**: [Core][Diffusion] Preflight and undo one local transformer forward binding (#12808)

Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [f59a537](https://github.com/vllm-project/vllm-omni/commit/f59a537a77cd76ee034af34911e4889fe0e20632)

- **作者**: Sirius
- **时间**: 2026-12-25T06:04:02Z
- **提交信息**: [Hardware][Ascend] Support MiniMax-H3 ModelSlim offline MXFP4/MXFP8 VAE quantization (#11649)

Signed-off-by: sirius2alpha <sirius1y@outlook.com>
Co-authored-by: number1roy <liangbowen.roy@gmail.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [6dc0170](https://github.com/vllm-project/vllm-omni/commit/6dc01707adfa3a936444a583317f7026bc1bfd2e)

- **作者**: y-null
- **时间**: 2026-12-25T04:43:03Z
- **提交信息**: [Bugfix] Preserve repeated text deltas in streaming video chat (#12929)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [cf03eb5](https://github.com/vllm-project/vllm-omni/commit/cf03eb5b94b1f95eef495e5d27ebedd81c01288d)

- **作者**: Dominic Cabansay
- **时间**: 2026-12-25T03:50:17Z
- **提交信息**: [Model] Add P-Image-OSS text-to-image (1/3 for #9863) (#12638)

Signed-off-by: dominicddl <181409119+dominicddl@users.noreply.github.com>
Signed-off-by: Yueqian Lin <linyueqian@outlook.com>
Co-authored-by: dominicddl <181409119+dominicddl@users.noreply.github.com>
Co-authored-by: Yueqian Lin <linyueqian@outlook.com>

### [38e6cd0](https://github.com/vllm-project/vllm-omni/commit/38e6cd0398d95b576d5e62b2ed21475d627006b3)

- **作者**: Westwoods
- **时间**: 2026-12-25T03:47:38Z
- **提交信息**: [Doc][Bugfix] Validate Vidu-S3 Mini on RTX 4090 (SM89) and fix T5Gemma CPU RoPE (#12741)

Signed-off-by: fanghejin <fanghejin@qq.com>

### [cc2b5ad](https://github.com/vllm-project/vllm-omni/commit/cc2b5ade92055411c0fcef6a5c1f41b2b3b5bd3b)

- **作者**: HEAVYWOOD
- **时间**: 2026-12-25T02:51:36Z
- **提交信息**: [Bugfix][Core] Reject unsupported data parallelism before colocated LLM stages start (#12847)

Signed-off-by: heavywood <124867707+HEAVY-WOOD@users.noreply.github.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [66df569](https://github.com/vllm-project/vllm-omni/commit/66df569897c161d8ac8d23fdcdbef1edf3a60605)

- **作者**: dengyunyang
- **时间**: 2026-12-25T02:31:09Z
- **提交信息**: [Model] Vectorize HunyuanImage3 VAE tile blending (#12978)

Signed-off-by: dengyunyang <584797741@qq.com>

### [8448b06](https://github.com/vllm-project/vllm-omni/commit/8448b06b83fd0c0620eb6a738a91bc5b323e8b72)

- **作者**: HAAZZZEEEE
- **时间**: 2026-12-25T02:06:14Z
- **提交信息**: [Bugfix] Register shared-memory endpoints at diffusion startup for MiniMax-H3 (#12735)

Signed-off-by: HAAZZZEEEE <wang-taicheng@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [2f07c22](https://github.com/vllm-project/vllm-omni/commit/2f07c22af1be2bdaefb8dfcbf22c74a459841bf2)

- **作者**: Oliver7th
- **时间**: 2026-12-25T02:01:07Z
- **提交信息**: [Hardware][Ascend] Pack Cosmos3 QKV projections and fuse QK RMSNorm and RoPE with Eagle (#12355)

Signed-off-by: Oliver7th <1105319308@qq.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [1a018cf](https://github.com/vllm-project/vllm-omni/commit/1a018cf461afa2a0473bf55d767fba1c3c4ad198)

- **作者**: peter
- **时间**: 2026-12-25T01:49:06Z
- **提交信息**: [CI/Build] Separate CPU ring worker startup from the CE teardown timeout (#12515)

Signed-off-by: hello-peter-tang <132056702+hello-peter-tang@users.noreply.github.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [f43f0a3](https://github.com/vllm-project/vllm-omni/commit/f43f0a3f0ffd79304f75c934c99d773f3c41748a)

- **作者**: Dong1017
- **时间**: 2026-12-25T01:44:46Z
- **提交信息**: [Bugfix][Diffusion] Release denoise graphs with their owning pipeline (#12468)

Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [64ebee7](https://github.com/vllm-project/vllm-omni/commit/64ebee794e526b3aafc43763865dbf45239f7205)

- **作者**: NingLee
- **时间**: 2026-12-25T01:44:31Z
- **提交信息**: [Bugfix][MiniMax-H3] Keep latent-edit media in encoder2diffusion handoff (#12048) (#12050)

Signed-off-by: NingLee <ning.lee@outlook.com>
Signed-off-by: Dong1017 <xwdong1998@163.com>
Co-authored-by: Dong1017 <xwdong1998@163.com>

### [a0aabea](https://github.com/vllm-project/vllm-omni/commit/a0aabeacf06d103346e24b31d922a15333d88c68)

- **作者**: Oliver7th
- **时间**: 2026-12-25T01:37:09Z
- **提交信息**: [Hardware][Ascend] Prepare Cosmos3 CFG prompt metadata before denoising (#12402)

Signed-off-by: Oliver7th <1105319308@qq.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>
Co-authored-by: dengyunyang <584797741@qq.com>

### [d061889](https://github.com/vllm-project/vllm-omni/commit/d0618899ff56382e7a53cf7e89ebc48679ad32f6)

- **作者**: Peipei
- **时间**: 2026-12-25T01:29:48Z
- **提交信息**: [Core] Reduce shared-memory overhead for streaming diffusion video chunks (#12776)

Signed-off-by: booker123456 <51022443+booker123456@users.noreply.github.com>
Co-authored-by: Tianzhu <2955110911@qq.com>

---
