# GitHub Stars 合并报告 - 2026-12-05

**合并日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库数量**: 12

## 目录

1. [ByteDance-Seed/VeOmni](#ByteDance-Seed-VeOmni)
2. [ModelTC/LightX2V](#ModelTC-LightX2V)
3. [aigc-apps/VideoX-Fun](#aigc-apps-VideoX-Fun)
4. [flashinfer-ai/flashinfer](#flashinfer-ai-flashinfer)
5. [hao-ai-lab/FastVideo](#hao-ai-lab-FastVideo)
6. [huggingface/diffusers](#huggingface-diffusers)
7. [modelscope/DiffSynth-Engine](#modelscope-DiffSynth-Engine)
8. [modelscope/DiffSynth-Studio](#modelscope-DiffSynth-Studio)
9. [sgl-project/sglang](#sgl-project-sglang)
10. [vipshop/cache-dit](#vipshop-cache-dit)
11. [vllm-project/vllm](#vllm-project-vllm)
12. [vllm-project/vllm-omni](#vllm-project-vllm-omni)

---

<a id="ByteDance-Seed-VeOmni"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [ByteDance-Seed/VeOmni](https://github.com/ByteDance-Seed/VeOmni)

## 仓库信息

- **描述**: VeOmni: Scaling Any Modality Model Training with Model-Centric Distributed Recipe Zoo
- **语言**: Python
- **星标数**: 2326
- **最后更新**: 2026-12-04T22:18:27Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="ModelTC-LightX2V"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [ModelTC/LightX2V](https://github.com/ModelTC/LightX2V)

## 仓库信息

- **描述**: Lightweight Image Video Action Generation Inference Framework
- **语言**: Python
- **星标数**: 3057
- **最后更新**: 2026-12-05T06:42:23Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="aigc-apps-VideoX-Fun"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [aigc-apps/VideoX-Fun](https://github.com/aigc-apps/VideoX-Fun)

## 仓库信息

- **描述**: 📹 A more flexible framework that can generate videos at any resolution and creates videos from images. 
- **语言**: Python
- **星标数**: 2354
- **最后更新**: 2026-12-04T11:31:37Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="flashinfer-ai-flashinfer"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)

## 仓库信息

- **描述**: FlashInfer: Kernel Library for LLM Serving
- **语言**: Cuda
- **星标数**: 7066
- **最后更新**: 2026-12-06T00:44:11Z

## 提交统计

- **昨日提交总数**: 6
- **提交者数量**: 4
- **主要提交者**: Liang Yue, Ka-Hyun Nam, Brandon Zhang

## AI分析总结

## 1. 主要更新类型
- **性能优化**：MLA 后端自动路由扩展（#10434）、RMSNorm 新增 SM90 specialized 后端（#9578）、AutoTuner 缓存修复带来的间接性能收益（#10197）。
- **重构**：KDA batch-invariant 类的 C++ 解码/settle 内核全面替换为 CuTe-DSL 内核（#10371、#10378）。
- **功能新增**：TRT-LLM-gen 融合 MoE 的 logit 空间 bias 路由（#10342）。
- **Bug 修复**：autotuner 在 rank_tactics 缓存胜者时丢失 tactic 池覆盖元数据的问题（#10197）。

## 2. 关键变更点与项目方向的关系
- FlashInfer 以"高性能 GPU 推理内核"为核心目标，本次提交高度契合两条主线：**内核实现统一到 CuTe-DSL**（KDA 解码与 settle 内核完成收尾迁移，消除 nvcc C++ 依赖与双实现分支），以及**自动调优/后端路由精细化**（MLA auto 路由新增 GB300 BF16 sink decode 桶、RMSNorm 引入 `"specialized"` 后端选择语义）。
- MoE 的 logit-bias 路由对齐 vLLM 上游行为，扩展 TRT-LLM-gen 生态兼容性；autotuner 修复则保障调优缓存在内存、v1 JSON、v2 托管存储三处一致。

## 3. 对项目的影响和潜在意义
- **性能**：KDA DSL 内核在 GB300/GB200/Vera Rubin 上 settle 时间降 3–17%、解码步降 3–8%，且无输出位级变化，降低维护成本的同时保持正确性。
- **路由收益**：MLA 新增桶通过严格 offer 规则（中位数比 ≤0.98 等）验证，确保 GB300 长序列 sink decode 场景自动选中 Cake 后端。
- **稳定性**：autotuner 修复避免了 CUDA Graph 捕获期间因缓存未命中触发的 RuntimeError，提升在线调优可靠性。

## 4. 值得关注的技术点
- DSL 内核采用**内联 PTX**（ldmatrix、mma.sync、cp.async）而非 CuTe tensor 抽象，以复用 prefill 的 tensor-core 操作数顺序并避免寄存器溢出；浮点操作全部钉死（`add.rn` 等），不再依赖 `-fmad=false`。
- `KdaF32.ex2` 刻意使用非 FTZ 版本以匹配 prefill 语义——体现了对位级一致性的严格追求。
- 新测试覆盖 CLC 单元与 FP64 参考对照，调优表本身也受测试保护。
- MoE 新路由方法通过 preprocess/postprocess policy 插入，覆盖所有既有 `routingCustom` 路径。

## 5. 对项目发展的综合影响
这些提交共同强化了 FlashInfer 作为高性能推理内核库的三个发展方向：**实现语言向 CuTe-DSL 统一**（可移植、可维护、性能持平或更优）、**自动调优与后端选择体系持续精细化**（更细粒度的设备/桶/后端覆盖与更可靠的缓存语义）、以及**对上游推理框架生态的功能对齐**（vLLM、TRT-LLM）。它们使项目在 Blackwell/Rubin 新硬件上保持调优优势，同时为后续全面移除 C++ 内核路径奠定基础。

## 详细提交记录

### [cd9c6c9](https://github.com/flashinfer-ai/flashinfer/commit/cd9c6c9fa90aba0ee2efbe1ce8193b75ef2c3ea7)

- **作者**: eigen
- **时间**: 2026-12-05T22:32:20Z
- **提交信息**: perf(mla): backend="auto" offers Cake for more BF16 sink decode buckets on GB300 (#10434)

Add _CAKE_MLA_AUTO_OFFERS rows for BF16 MLA decode with one query
token, on the devices and buckets listed below.

Split-KV rows with attention sinks (page 32 / 64), GB300:
  GB300, page 32, max_seq_len bucket 16384: batches 4-7
  GB300, page 32, max_seq_len bucket 65536: batch 1
  GB300, page 32, max_seq_len bucket 262144: batch 1
  GB300, page 64, max_seq_len bucket 8192: batches 4-7
  GB300, page 64, max_seq_len bucket 32768: batches 1-3 (was batch 1)
  GB300, page 64, max_seq_len bucket 65536: batch 1
  GB300, page 64, max_seq_len bucket 131072: batch 1
  GB300, page 64, max_seq_len bucket 262144: batch 1

Each row passed the offer rule on every planned cell of its tuning
bucket: median Cake / best other backend <= 0.98, every round <= 1.00,
and <= 1 - max(0.02, noise) in at least 5 of 6 rounds. Existing rows
are unchanged except where a new adjacent bucket extends them.

A new test checks, on the committed table, the CLC unit of batches
512-767 at max_seq_len bucket 1024 where a device lists it, and
explicit Cake at 513, 767 and 1023 rows of page-32 decode against an
FP64 reference.

### [0ad3ea0](https://github.com/flashinfer-ai/flashinfer/commit/0ad3ea0ad171d0706d38163b215e104d40594553)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-05T07:11:15Z
- **提交信息**: refactor(batch_invariant): CuTe-DSL kernel replaces the C++ settle kernel of the KDA verify (#10378)

<!-- .github/pull_request_template.md -->

## 📌 Description

The settle kernel of the multi-token verify (speculative decode, MTP) of
the batch-invariant KDA class `kda.bf16.c16` becomes a CuTe-DSL kernel.
It was the class's last nvcc C++ kernel (added by #9782), and it
restated the step kernel's layout: the head dimension, chunk size, stamp
width, thread count, the count-word format and the test for a replaced
state. The C++ kernel is replaced, not duplicated:
`include/flashinfer/kda/batch_invariant_verify.cuh`,
`csrc/kda_batch_invariant_verify.cu`,
`flashinfer/jit/kda_batch_invariant_verify.py` and the AOT entry are
removed, and there is no switch between two implementations. No output
bit changes. The DSL kernel is as fast as the C++ one or faster: settle
kernel time is 3 to 17 % lower on GB300, GB200 and Vera Rubin NVL72 at
every measured point.

This PR builds on #10371 (CuTe-DSL decode kernels of the same class,
merged), whose `flashinfer/batch_invariant/kda/step_kernel.py` the
settle kernel shares its layout with. The branch carries #10371's
commits and a merge of `main`, so the diff against `main` is this PR's
11 files only.

**What changes**

- `flashinfer/batch_invariant/kda/settle_kernel.py` (new): the record
and settlement kernel, one block per (sequence, head), 256 threads, no
shared memory. It moves bytes and counts only. Its one floating-point
instruction is the `cvt.rn.bf16x2.f32` that rebuilds the bf16 copy of a
boundary state a settlement puts back. Constants, the count word
(`_next_count`), the test for a replaced state and the bf16 conversion
are imported from the step kernel's module, so the layout has one
source. Like the step kernels, it is built per device architecture
(`--gpu-arch` of the pool's device).
- `flashinfer/batch_invariant/kda/step_kernel.py`: the test for a
replaced state and the conversion of eight state values to four words of
bf16 pairs become named helpers (`_stamp_diff`, `_bf16_words`) that the
step, begin and settle kernels share. The generated PTX of the step,
span and begin kernels is byte-identical before and after.
- `flashinfer/batch_invariant/kda/pool.py`: `ExactPool.settle` launches
the DSL kernel and makes the checks the removed binding made on every
call (slot ids and counts, the pool's extent and alignment, at least one
slot, at most one chunk of rows), raising the class's typed error before
anything changes. It also refuses slot-id and count tensors that do not
start at a 4-byte boundary, which the binding passed on to the kernel,
and the pool check refuses a state pool on another device than its side
state. The kernel is compiled for the pool's device when the verify
record is allocated, which is always an eager call, so a settlement
inside a CUDA-graph capture never compiles.
- `flashinfer/batch_invariant/jit.py`: the kernel has its own cache
module (`batch_invariant_kda_verify`), keyed on its source closure,
which includes the step kernel's files.
- The class's fingerprint source list is unchanged: the settle kernel
holds no row arithmetic and is not a source of the term, as before. The
value of `fingerprint("recurrent_kda")` differs from #10371's because
`step_kernel.py`, a digested source, gains the two helpers; the bits do
not change.
- `tests/kda/test_batch_invariant_kda_verify.py`: two added tests,
`test_direct_settlement_checks_its_arguments` and
`test_settle_kernel_arch_names_agree_on_this_device`. No existing test
is edited.
- `tests/cpu/gemm/test_batch_invariant_jit_cache.py`: the settle
kernel's cache module joins the key-closure tests (its key is exactly
its ten source files), and a device-free test pins what the cache
directory relies on, since the kernel's name carries no architecture:
the build runs with the pool's device current, compiles for that
device's architecture, and happens once per architecture.

**Verify == decode == chunked prefill == prefill stays enforced
bitwise.** The class's tests and recorded hashes are the gate: hashes
recorded on the base commit (C++ settle kernel) are asserted on this
branch in a second process, with no test weakened, skipped or
re-recorded.

**Results**

Each cell is the kernel time on this branch divided by the kernel time
on the base commit (#10371's head), so a value below 1.00 means this
branch is faster. Measured with CUPTI and a cold L2, one process per
tree interleaved over three passes, same image for both trees (CUDA
13.4, CuTe-DSL 4.8.0). A round is one
`recurrent_kda_batch_invariant_verify` call of 4 tokens per sequence
with `num_accepted_tokens`, head dim 128: the settle launch (settles the
previous verify, records for this one) and the span launch.

| Verify round of 4 tokens (branch / base, lower is better; batch 1 / 8
/ 64 / 256) | GB300 | GB200 | Vera Rubin NVL72 |
|---|---|---|---|
| Settle kernel, 12 heads, all rows kept | 0.85 / 0.89 / 0.89 / 0.88 |
0.83 / 0.87 / 0.87 / 0.87 | 0.91 / 0.93 / 0.89 / 0.87 |
| Settle kernel, 12 heads, 2 of 4 rows kept | 0.89 / 0.88 / 0.88 / 0.86
| 0.87 / 0.87 / 0.87 / 0.86 | 0.92 / 0.91 / 0.89 / 0.86 |
| Settle kernel, 12 heads, all kept, the verify crosses a 16-token
boundary | 0.89 / 0.89 / 0.91 / 0.91 | 0.92 / 0.87 / 0.90 / 0.92 | 0.92
/ 0.92 / 0.94 / 0.92 |
| Settle kernel, 12 heads, 1 of 4 kept after a crossing (boundary state
restored) | 0.86 / 0.88 / 0.88 / 0.88 | 0.85 / 0.88 / 0.88 / 0.88 | 0.89
/ 0.88 / 0.90 / 0.91 |
| Settle kernel, 96 heads, all rows kept | 0.97 / 0.91 / 0.87 / 0.87 |
0.96 / 0.92 / 0.87 / 0.86 | 0.90 / 0.89 / 0.87 / 0.86 |
| Settle kernel, 96 heads, 2 of 4 rows kept | 0.90 / 0.90 / 0.86 / 0.85
| 0.85 / 0.89 / 0.85 / 0.85 | 0.90 / 0.88 / 0.85 / 0.85 |
| Settle kernel, 96 heads, all kept, the verify crosses a 16-token
boundary | 0.89 / 0.91 / 0.91 / 0.90 | 0.87 / 0.91 / 0.91 / 0.91 | 0.92
/ 0.94 / 0.92 / 0.91 |
| Settle kernel, 96 heads, 1 of 4 kept after a crossing (boundary state
restored) | 0.84 / 0.88 / 0.88 / 0.88 | 0.84 / 0.88 / 0.88 / 0.88 | 0.88
/ 0.91 / 0.90 / 0.89 |

The whole round (settle and span kernels together) is 0.93 to 0.98 of
the base on GB300, 0.93 to 0.99 on GB200 and 0.94 to 0.98 on Vera Rubin
NVL72 over the same 32 points per device; the span kernel is unchanged.

The settle kernel compiles without register spills (0 bytes of spill
frame, 128 registers). At every timed point the outputs, the pool, the
class's side state (count words included) and the verify record are
equal between the two trees.

## 🔍 Related Issues

Builds on #10371 (merged). Follows #9294 (the class) and #9782
(multi-token verify). Draft #10349 changes the C++ settle kernel this PR
removes; it would need to be redone on the DSL kernel or closed.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets: `tests/kda/test_batch_invariant_kda_verify.py
tests/kda/test_batch_invariant_recurrent_kda.py
tests/kda/test_batch_invariant_kda_stateless.py
tests/batch_invariant/test_kda_lean.py
tests/cpu/gemm/test_batch_invariant_jit_cache.py`

What was run:

- Recorded-hash gate (`FLASHINFER_KDA_BI_HASH_DIR`; hashes recorded on
the base commit, asserted on this branch in a second process, fresh JIT
cache) over the four files above: 320 passed, 1 skipped on this branch
(319 passed, 1 skipped on the base commit, which lacks the added test),
101 hashes unchanged, on GB300, GB200 and Vera Rubin NVL72 (CUDA 13.4,
CuTe-DSL 4.8.0). That run precedes the last, test-only commit; with it,
the four files and the cache-key file give 335 passed, 1 skipped on
B200, and the cache-key file passes with no GPU visible.
- Generated PTX of the step, span and begin kernels compared with
#10371's head, and of the settle kernel before and after the move to the
`cute_ext` layout: identical.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100, SM103 or SM107 (the class's tests skip
elsewhere)
- CUDA Toolkit: any the CI images carry (CuTe-DSL kernels; no nvcc build
is involved any more)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: `nvidia-cutlass-dsl`

## Reviewer Notes

The kernel keeps the C++ kernel's structure on purpose (same reads
before the first barrier, same order of writes), so the two can be
compared side by side against the removed header. Block-uniform
conditions (a rollback that restores a boundary state, a verify that
crosses a boundary, settle-only calls) are `cutlass.if_generate`
regions; per-thread conditions are predicated instructions.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* KDA settlement now uses a device-specific kernel. Settlement accepts
contiguous slot and accepted-count tensors in different shapes when they
contain the expected number of entries.
* **Bug Fixes**
* Pool operations now reject mismatched devices and invalid settlement
inputs. Verification still requires slot IDs to be a vector.
* **Documentation**
* Updated KDA documentation to describe the current settlement and
decode kernel implementations.
* **Compatibility**
  * Removed the legacy exported KDA settlement interface.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [6f4b504](https://github.com/flashinfer-ai/flashinfer/commit/6f4b50454a93f6da939e0d302fd6e06fba464bdf)

- **作者**: Ka-Hyun Nam
- **时间**: 2026-12-05T04:34:36Z
- **提交信息**: refactor(batch_invariant): CuTe-DSL kernels replace the C++ decode kernels of the KDA class (#10371)

<!-- .github/pull_request_template.md -->

## 📌 Description

The decode kernels of the batch-invariant KDA class `kda.bf16.c16`
(`recurrent_kda(batch_invariant=True)`) become CuTe-DSL kernels, in line
with the other batch-invariant classes. The C++ decode kernel is
replaced, not duplicated:
`include/flashinfer/kda/batch_invariant_decode.cuh`,
`csrc/kda_batch_invariant.cu`, `flashinfer/jit/kda_batch_invariant.py`
and the AOT entry are removed, and there is no switch between two
implementations. No output bit changes. The DSL kernels are as fast as
the C++ ones or faster: decode-step kernel time is 3 to 8 % lower than
main on GB300 and GB200 and 0 to 7 % lower on Vera Rubin NVL4, and
multi-token appends range from 17 % lower to 4 % higher.

**What changes**

- `flashinfer/batch_invariant/kda/step_kernel.py`, `cute_ext.py` and
`ptx.py`: the step, span (several rows per slot in one launch) and begin
kernels. Every floating-point operation is pinned. The scalar chain goes
through `KdaF32` in `cute_ext.py`, the class's extension of the shared
`CuteF32`: the shared `add.rn` / `mul.rn` / `fma.rn` and
`rcp.approx.ftz`, plus `sub.rn`, the other approximate functions and the
conversions, each one documented inline-PTX primitive. Every tensor-core
product is an `mma.sync` from registers in the prefill's operand order.
No build flag (`-fmad=false`) is involved any more.
- Two deliberate departures from the other batch-invariant DSL kernels.
Memory access, `ldmatrix`, `mma.sync` and `cp.async` are inline PTX
(`ptx.py`) instead of CuTe tensors, because the kernels issue the
prefill's tensor-core operand order from registers and because addresses
assembled inside the instruction avoid the register spills described
under Results. And `KdaF32.ex2` is `ex2.approx.f32` without
flush-to-zero, not the shared interface's `ex2.approx.ftz.f32`, because
that is the instruction the prefill kernel's `exp2` already is; the
class's bits would change otherwise.
- `flashinfer/kda_kernels/kda_chunked_bt16.py`: the prefill's gate
increment `tanh_value * half_scale + half_scale` is written as an
explicit `fma.rn`. It was the one scalar site on the class's prefill
route whose fusion was the backend's choice; the decode step already
reproduced it with an explicit fused multiply-add. Pinning it unfused
fails the class tests, pinning it fused keeps every recorded hash.
- `flashinfer/batch_invariant/kda/pool.py`: the pool calls the DSL
kernels. The deleted C++ launcher checked element counts, contiguity,
dtype and device; the DSL entry checks rank and dtype only, so
`ExactPool.step`, `span` and `begin` now refuse shapes and layouts the
kernels cannot address with the class's typed error. `api.py` has
validated its own arguments and skips the duplicate checks. A direct
ragged `ExactPool.span` also refuses `starts` / `lens` whose rows leave
the packed rows (main's C++ kernel wrote out of bounds there); that
check reads the bounds on the host, so it is refused inside a CUDA-graph
capture unless `checked=False`. The kernels are compiled with the
architecture of the pool's device named to the DSL, which otherwise
targets device 0, and cached per architecture.
- `include/flashinfer/kda/batch_invariant_verify.cuh`: the multi-token
verify's settle kernel (byte copies and counters, no row arithmetic)
stays C++ and no longer includes the deleted header; it carries its
three constants and two helpers itself.
- `flashinfer/batch_invariant/kda/spec.py`: the class fingerprint
digests the DSL kernel sources instead of the C++ ones.
`fingerprint("recurrent_kda")` therefore changes while the bits do not.
- `tests/kda/test_batch_invariant_kda_verify.py`:
`test_verify_adds_no_fingerprint_source` asserts the literal list of the
class's source files; the list is updated.
`tests/kda/test_batch_invariant_recurrent_kda.py` gains one test for the
ragged-span refusal. No existing test changes otherwise.

**Decode == prefill stays enforced bitwise.** The class's tests and
recorded hashes are the gate: hashes recorded on main are asserted on
this branch in a second process, with no test weakened, skipped or
re-recorded.

**Results**

Each cell is the kernel time on this branch divided by the kernel time
on main, so a value below 1.00 means this branch is faster (0.93 is 7 %
less kernel time) and a value above 1.00 means it is slower. Measured
with CUPTI and a cold L2, one process per tree interleaved over three
passes, same image for both trees (CUDA 13.4). Decode: CUDA-graph replay
of one decode step, head dim 128. Append:
`recurrent_kda_batch_invariant_extend` on slots holding 5 open rows.

| Shape (branch / main, lower is better) | GB300 | GB200 | Vera Rubin
NVL4 |
|---|---|---|---|
| Decode step, 12 heads, one row, batch 1 / 8 / 16 / 64 / 128 / 256 |
0.93 / 0.94 / 0.97 / 0.94 / 0.93 / 0.94 | 0.95 / 0.93 / 0.95 / 0.95 /
0.93 / 0.94 | 0.95 / 0.93 / 0.98 / 1.00 / 0.98 / 0.94 |
| Decode step, 12 heads, mean over a 16-token chunk, batch 1 / 8 / 16 /
64 / 128 / 256 | 0.97 / 0.95 / 0.96 / 0.95 / 0.94 / 0.95 | 0.97 / 0.92 /
0.94 / 0.95 / 0.94 / 0.95 | 0.95 / 0.95 / 0.96 / 1.00 / 0.99 / 0.95 |
| Decode step, 96 heads, one row, batch 1 / 8 / 16 / 64 / 128 / 256 |
0.93 / 0.94 / 0.93 / 0.95 / 0.95 / 0.95 | 0.94 / 0.93 / 0.92 / 0.93 /
0.95 / 0.95 | 0.94 / 0.99 / 0.98 / 0.95 / 0.94 / 0.96 |
| Decode step, 96 heads, mean over a 16-token chunk, batch 1 / 8 / 16 /
64 / 128 / 256 | 0.95 / 0.94 / 0.93 / 0.95 / 0.96 / 0.96 | 0.94 / 0.94 /
0.94 / 0.94 / 0.96 / 0.96 | 0.94 / 0.99 / 0.97 / 0.95 / 0.95 / 0.98 |
| Append of 4 tokens, 12 heads, batch 1 / 16 / 64 | 0.83 / 0.93 / 0.98 |
0.88 / 0.97 / 1.02 | 0.83 / 0.84 / 1.00 |
| Append of 24 tokens, 12 heads, batch 1 / 16 / 64 | 0.86 / 0.94 / 0.98
| 0.85 / 0.94 / 1.00 | 0.84 / 0.85 / 1.01 |
| Append of 4 tokens, 96 heads, batch 1 / 16 / 64 | 0.86 / 0.98 / 1.00 |
0.89 / 1.04 / 1.03 | 0.86 / 0.97 / 0.95 |
| Append of 24 tokens, 96 heads, batch 1 / 16 / 64 | 0.91 / 1.02 / 1.03
| 0.90 / 1.03 / 1.04 | 0.88 / 1.01 / 0.99 |

The eager decode call end to end (operator call to the end of
`synchronize`) is within noise of main: median difference over the 24
decode points -1.9 us on GB300, -1.2 us on GB200, +0.1 us on Vera Rubin
NVL4. Cold build of the decode kernels drops from about 12 s (nvcc) to
about 1.3 s. The multi-token verify was not timed; its span kernel is
the append kernel above and its settle kernel is unchanged. Prefill is
unchanged apart from the pinned line and was not re-timed.

A note for other DSL kernels written as inline PTX: the first version of
the span kernel was 1.2 to 1.7 times slower than the C++ one because of
register spills (688 bytes of spill frame per thread against 40). The
causes were a predicated load written `@!p mov r, 0; @p ld r` (the
register then counts as live from kernel entry and around loops; `mov r,
0; @p ld r` does not), loop-invariant address arithmetic hoisted out of
the row loop, per-tensor pointers held in registers, and token values
held across barriers. The kernels here assemble each address inside the
memory instruction and re-read thread coordinates per phase.

## 🔍 Related Issues

Follows #9294 (the class) and #9782 (multi-token verify). Draft #10349
changes the C++ step kernel this PR removes; it would need to be redone
on the DSL kernel or closed.

## 🚀 Pull Request Checklist

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [x] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets:
`tests/kda/test_batch_invariant_recurrent_kda.py
tests/kda/test_batch_invariant_kda_verify.py
tests/kda/test_batch_invariant_kda_stateless.py
tests/batch_invariant/test_kda_lean.py`

What was run:

- Recorded-hash gate (`FLASHINFER_KDA_BI_HASH_DIR`; hashes recorded on
main, asserted on this branch in a second process) over the four files
above: 316 passed, 1 skipped on main and 319 passed, 1 skipped on this
branch (the three extra are the new test), 101 hashes unchanged, on
GB300, GB200 and Vera Rubin NVL4 (CUDA 13.4, CuTe-DSL 4.8.0) and on B200
(CUDA 13.0, CuTe-DSL 4.7.0).
- The timing above was taken one commit earlier; the generated PTX of
the step, span and begin kernels is byte-identical between that commit
and this head.
- At each of the 36 timed points per device, outputs, the pool and the
class's side state (count words included) are equal between the two
trees.
- Before the C++ kernels were removed, the DSL step, begin and span
kernels were compared with them byte for byte on every tensor they touch
(outputs, pool, all nine side tensors): 1 to 96 heads, runs crossing
several chunk commits, ragged and fixed-stride spans of 0 to 50 rows,
states replaced mid-run, slots outside the pool.
- Hostile-input probes on B200, each run on this branch and on main:
pools, outputs and inputs as windows of larger buffers with guard values
on both sides; slot ids out of range, negative and duplicated on every
call shape; first use inside a CUDA-graph capture and replays after the
state was replaced; two streams and two threads; non-finite values in
each input and in a neighbour sequence; misaligned, strided,
inference-mode and requires-grad tensors; a pool of 9000 slots (byte
offsets above 2^32) and 2^21 sequences in one call; randomized schedules
of steps, appends, prefills, verifies with every accepted count, and
resets. Results equal main's bit for bit on valid input; malformed calls
are refused with the class's typed error.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100, SM103 or SM107 (the class's architectures;
the tests skip elsewhere).

## Not covered

- The hostile-input probes ran on SM100 only; SM103 and SM107 have the
class tests and the two-tree comparison, not the probes.
- Behaviours that main has and this PR leaves as they are: a decode
`output=` that overlaps an input is not refused; a captured step graph
replayed after its pool was freed writes through stale addresses; a
non-finite token changes earlier rows of its own chunk in prefill but
not in decode; a direct `ExactPool` call on a device that is not the
current one launches on the current device's stream.
- No node with two GPU architectures was available, so the
per-architecture compile ran only where every device has one
architecture.
- The approximate functions of the prefill kernel (`tanh`, `exp2`,
`rsqrt`, `rcp`) still go through the DSL's lowering; the decode kernels
name the instructions they become today, so the fingerprint keeps the
DSL version.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [e858357](https://github.com/flashinfer-ai/flashinfer/commit/e8583571b4c865498529905ab4f830c6df06e561)

- **作者**: Brandon Zhang
- **时间**: 2026-12-05T03:06:46Z
- **提交信息**: norm: SM90 serve-shape RMSNorm behind rmsnorm's "specialized" backend (#9578)

## Summary

Adds an SM90 (H100/H200) serve-shape fast path for
`flashinfer.norm.rmsnorm`
at the launch-bound decode-serve envelope (small-to-mid token counts at
serve hidden sizes, 2D bf16), served through a new **`"specialized"`
backend** on the public function (#5667 pattern). The kernel is a CuTe
DSL
kernel with one row per CTA staged in registers, generic over H a
multiple
of 8 in [512, 6144]. **Its output is bitwise equal to the incumbent CuTe
DSL
kernel's** (same order of the sum of squares, same expressions), so the
default call returns the same bits whichever of the two serves a row, at
any
batch size. It is launched with programmatic dependent launch (PDL)
under
the same `enable_pdl` switch as the incumbent kernels.

Earlier revisions carried a second, CUDA C++ kernel variant behind an
environment selector. It has been removed from this PR at the
maintainer's
request and will be proposed separately; what it gave is stated under
"What the removed CUDA variant gave" below.

## Backend selection (the #5667 semantics)

`rmsnorm()` gains a keyword-only `backend: str = "auto"` with
`RMSNORM_BACKENDS = ("auto", "specialized", "cuda", "cute-dsl")`. The
incumbent rmsnorm dispatch is two implementations, and both are exposed
as
named backends; auto is purely a router over named backends:

- `"specialized"` selects the fast path explicitly; a call it cannot
serve
raises `ValueError` with the refusal reason (also recorded in the
dispatch
  stats). An explicitly selected backend never falls back; only `"auto"`
  routes around a refusal (to the incumbent `"cuda"` / `"cute-dsl"`
  dispatch).
- `"cuda"` pins the legacy CUDA JIT norm kernel; `"cute-dsl"` pins the
CuTe
DSL kernels and raises `ValueError` when the installed DSL cannot serve
the
  device. Unknown names raise `ValueError`.
- `"auto"` (the default) routes to `"specialized"` only on the dispatch
allowlist (`flashinfer/rmsnorm_serve_sm90_dispatch.json`), a token cap
per
measured hidden size: **T <= 64 at H = 512; T <= 256 at H = 2056, 3080,
  3840, 4608, 5888, 6136; T <= 512 at H = 2048, 2560, 2816, 3072, 3584,
4352, 4864, 5120, 6144**. A cell is admitted only where `auto` measured
not slower than main in three lenses: eager wall time, eager device time
  and CUDA-graph replay (sweep below).
  Hidden sizes that were not measured are not admitted. The compiled-in
  table stays authoritative and the file can only narrow it. Otherwise
`auto` routes between `"cuda"` and `"cute-dsl"` by device/runtime
support
  (the pre-existing norm routing).
- Numerics: the specialized kernel returns the `"cute-dsl"` kernel's
bits.
`auto` switches between those two on the token count, so a row's default
output is the same on both sides of every cap and does not depend on the
batch size (tests and counts under "Accuracy"). The legacy `"cuda"`
kernel
differs from the CuTe DSL kernel in the last bit on some rows, on main
as
well; `auto` never switches between it and the specialized kernel,
because
  every condition that routes `auto` to `"cuda"` also declines the
  specialized kernel.
- `enable_pdl` means the same on every backend: `None` (default) and
`True`
  launch with PDL where the device supports it, `False` without. The
specialized kernel waits on the previous kernel before its first read
and
  releases its dependents after its last store, as the incumbent kernels
  do. `enable_pdl` does not change which backend `auto` selects, and the
  specialized kernel's output is bitwise identical with PDL on and off.
- Kill switch: `FLASHINFER_SPECIALIZED_KERNEL_DISABLE=1` (read per call;
  shared by FlashInfer's specialized kernels) disables the specialized
  kernel: `"auto"` keeps the incumbent path, explicit `"specialized"`
raises. `FLASHINFER_SM90_SERVE_RMSNORM=0` is a deprecated kill alias
kept
  for one release; that variable no longer selects a kernel variant.
- Every backend serves inside `autotune(True)`: rmsnorm has no tactics,
so
  there is no autotuner decline.
- Introspection: per-backend dispatch counts plus a `fallback_reasons`
census; incumbent-served calls are attributed to the implementation that
actually ran, so `calls == specialized + cuda + cute-dsl` plus explicit
  refusals over surface calls.

## Host cost of the default call

Everything that cannot change between calls is resolved once: the
process-level `{hidden: max tokens}` table `auto` routes by (first CUDA
call
of the process; it is empty when no visible device is SM90, and such a
process then tests one flag before reading any tensor attribute),
whether a
device is SM90 (first call per device) and whether the DSL's compile
target
can run on SM90 (first consulted call). The kill switch is read on every
call with `os.environ.get` (both names, about 1 us together when unset),
so
its documented contract is unchanged. A warm admitted call pays that
read
and the tensor checks. A call whose hidden size is not on the table
leaves
after one dictionary lookup on `input.shape[-1]`, before any other
tensor
attribute is read.

Per-call eager wall time of the default `rmsnorm(x, w)` (output
allocated
by the call), one process, the builds interleaved, `perf_counter_ns`
around
each call with `torch.cuda.synchronize()` after it outside the timed
region,
median of at least 3000 calls per build after warmup:

| GPU | shape (T x H) | main | previous push | this head |
|---|---|---:|---:|---:|
| H100 (auto admits) | 1 x 2048 | 13.17 | 9.97 | 9.95 |
| H100 (auto admits) | 4 x 2048 | 13.29 | 10.05 | 10.06 |
| H100 (auto admits) | 512 x 2048 | 13.18 | 10.12 | 10.12 |
| H100 (auto admits) | 64 x 6144 | 13.27 | 10.07 | 10.05 |
| H100 (auto admits) | 4 x 512 | 13.07 | 9.96 | 9.96 |
| H100 (width not on the table) | 64 x 8192 | 13.34 | 13.59 | 13.47 |
| H100 (width not on the table) | 1 x 8192 | 13.36 | 13.55 | 13.44 |
| H100 (width not on the table) | 4 x 7168 | 13.26 | 13.52 | 13.40 |
| H100 (width not on the table) | 4 x 516 | 13.22 | 13.50 | 13.41 |
| H100 (width measured, not admitted) | 4 x 4096 | 13.23 | 10.16 | 13.38
|
| H100 (width measured, not admitted) | 4 x 768 | 13.18 | 13.45 | 13.34
|
| H100 (above the width's cap) | 1024 x 2048 | 13.26 | 13.57 | 13.49 |
| H100 (above the width's cap) | 128 x 512 | 13.14 | 13.45 | 13.34 |
| SM120 GPU (never admitted) | 4 x 6144 | 12.65 | - | 12.67 |
| SM120 GPU (never admitted) | 1 x 2048 | 12.54 | - | 12.58 |
| SM120 GPU (never admitted) | 1 x 4096 | 12.54 | - | 12.53 |
| SM120 GPU (never admitted) | 4 x 2048 | 12.45 | - | 12.44 |
| SM120 GPU (never admitted) | 64 x 6144 | 12.46 | - | 12.47 |

Microseconds per call. On the H100 a call that `auto` does not admit now
costs +0.08 to +0.24 us against main (previous push +0.19 to
+0.32 on the shapes it did not admit either; main against a second copy
of itself in the same run differs by up to 0.03 us). H=4096 was admitted
at
the previous push and is not now (sweep below), so its callers are back
at
main's cost. The head before the host-cost work measured 17.1-17.7
us on the admitted shapes. The SM120 rows were measured at an earlier
push; the code a process without an SM90 device runs has not changed
since (two further runs there put it at +0.01 to +0.08 us against main,
inside the spread of main itself).

## Performance at this head: the original 12 serve rows, H100

The 12 rows are the captured decode-serve rmsnorm classes of one
production
serve (hidden sizes 512/2048/6144 at token counts 1/2/4/8, bf16, weights
=
captured dispatch counts). Measured on an H100 NVL at this head against
main, in one process with the arms interleaved; "main (repeat)" is the
same
main function in a second interleaved slot and gives the noise floor.
Three
lenses:

- **Graph replay**: per arm, a CUDA graph of 32 calls back to back
  (preallocated output, warm input), 16 replays timed between two CUDA
events, us per call = elapsed / (16 x 32); 11 interleaved rounds, and 9
  independent captures per arm (median over captures of the median over
  rounds).
- **Device time**: the original method of this PR (CUDA-activity
profiler,
sum of device kernel durations per call, 20 calls per round, median of
60
  rounds, 4 seeded input pools, preallocated output), eager.
- **Eager wall time**: what a default caller sees, measured as in the
host
  cost section (median of 3000 calls).

| H | T | weight | graph replay us: main | main (repeat) | auto |
main/auto | device us: main | main (repeat) | auto | main/auto | eager
wall us: main | main (repeat) | auto | main/auto |

|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 6144 | 4 | 491566 | 2.434 | 2.436 | 1.685 | 1.445 | 2.836 | 2.835 |
1.975 | 1.436 | 14.13 | 14.14 | 10.69 | 1.321 |
| 2048 | 4 | 491566 | 1.864 | 1.865 | 1.333 | 1.398 | 2.236 | 2.236 |
1.577 | 1.418 | 13.78 | 13.77 | 10.57 | 1.303 |
| 512 | 4 | 491566 | 1.244 | 1.244 | 1.113 | 1.117 | 1.468 | 1.468 |
1.351 | 1.087 | 13.82 | 13.79 | 10.65 | 1.297 |
| 6144 | 8 | 228916 | 2.439 | 2.438 | 1.732 | 1.408 | 2.833 | 2.830 |
2.006 | 1.413 | 13.94 | 13.90 | 10.66 | 1.307 |
| 2048 | 8 | 228916 | 1.861 | 1.862 | 1.401 | 1.329 | 2.241 | 2.239 |
1.578 | 1.420 | 13.88 | 13.87 | 10.59 | 1.311 |
| 512 | 8 | 228916 | 1.252 | 1.251 | 1.165 | 1.075 | 1.476 | 1.476 |
1.348 | 1.095 | 13.47 | 13.47 | 10.41 | 1.293 |
| 6144 | 1 | 159036 | 2.304 | 2.305 | 1.682 | 1.370 | 2.564 | 2.561 |
1.982 | 1.294 | 13.89 | 13.88 | 10.60 | 1.311 |
| 2048 | 1 | 159036 | 1.598 | 1.600 | 1.378 | 1.160 | 1.987 | 1.988 |
1.586 | 1.252 | 13.87 | 13.85 | 10.59 | 1.310 |
| 512 | 1 | 159036 | 1.177 | 1.180 | 1.135 | 1.037 | 1.441 | 1.442 |
1.357 | 1.061 | 13.63 | 13.60 | 10.49 | 1.298 |
| 6144 | 2 | 120482 | 2.429 | 2.428 | 1.694 | 1.434 | 2.828 | 2.827 |
1.982 | 1.427 | 13.76 | 13.73 | 10.48 | 1.312 |
| 2048 | 2 | 120482 | 1.861 | 1.840 | 1.335 | 1.394 | 2.026 | 2.025 |
1.582 | 1.280 | 13.85 | 13.83 | 10.54 | 1.313 |
| 512 | 2 | 120482 | 1.176 | 1.174 | 1.117 | 1.053 | 1.457 | 1.454 |
1.352 | 1.078 | 13.66 | 13.65 | 10.59 | 1.290 |

Weighted geomeans (weights = the dispatch counts above, sum 3,000,000;
`exp(sum(w * ln(main / arm)) / sum(w))`):

| lens | main/auto, all 12 rows | H=512 rows | H=2048 rows | H=6144 rows
| lowest row | main/main (noise floor; worst row) |
|---|---:|---:|---:|---:|---:|---|
| graph replay, back to back | 1.275 | 1.087 | 1.341 | 1.423 | 1.037 |
1.000; 1.1% |
| graph replay, PDL off both sides | 1.227 | 1.075 | 1.385 | 1.241 |
1.058 | 1.000; 1.1% |
| device time | 1.279 | 1.083 | 1.374 | 1.406 | 1.061 | 1.000; 0.2% |
| eager wall time | 1.306 | 1.295 | 1.307 | 1.315 | 1.290 | 1.001; 0.3%
|

`auto` selects the specialized kernel on all 12 rows (100% of the
weight)
and is faster than main on every one in all three lenses. The smallest
margin is graph replay at H=512, T=1 (1.04x here; 1.00x in the sweep
below, i.e. within noise of main). With a non-PDL kernel (`torch.add` or
`torch.matmul`) between the rmsnorm calls in the graph, `auto` is faster
than main on all 12 rows by 0.09-0.92 us per call.

Matching the incumbent's bits costs part of the kernel's earlier margin:
the
incumbent sums each row in serial chains of up to 96 fused multiply-adds
per thread, and a chain cannot be spread over more threads without
changing
the rounding. Before that change the same 12 rows measured 1.407 (graph
replay), 1.389 (device time) and 1.303 (eager wall time).

### How the `auto` envelope was set: three lenses over width x token,
H100

27 hidden sizes (512, 520, 576, 640, 768, 896, 1024, 1032, 1280, 1536,
1792, 2048, 2056, 2560, 2816, 3072, 3080, 3584, 3840, 4096, 4352, 4608,
4864, 5120, 5888, 6136, 6144) at T = 1 to 512 in powers of two, 270
cells,
re-measured with the bitwise-equal kernel. Per cell: graph
replay with the calls back to back (two passes, the second in reversed
cell
order), graph replay with `torch.add` and with `torch.matmul` between
the
calls, eager device time and eager wall time; each with `enable_pdl`
left
at its default and set to `False` on both sides.

A cell is admitted only if `auto` is not slower than main in every one
of
these: back-to-back replay not below 0.98x in the lower of the two
passes
and not below 0.99x in their mean (main against its own repeat: median
0.11%, 95th percentile 0.5%; pass to pass 1.9% at the 95th percentile),
replay with a neighbour kernel not more
than 0.03 us slower per call (main against itself: 0.03 us at the 95th
percentile), device time not below 0.99x (noise 0.3% at the 95th
percentile), eager wall time faster. A width gets the largest T up to
which
every sampled T passes; a T at that edge that only ties (below 1.03x in
replay or 1.01x in device time) is left out, and a width that fails at
T=1
is left out entirely. The sweep was run three times with this kernel and
each cap is the lowest the three runs give; the tables are the last run
(in it H=3840 at T=512 only ties in device time, 1.01x).

Graph replay, back to back, main / specialized (lower of two passes;
above
1 = the specialized kernel is faster; bold = admitted by `auto`):

| H \ T | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 512 | **1.00** | **1.03** | **1.11** | **1.07** | **1.02** | **1.05**
| **1.08** | 1.02 | 0.95 | 0.83 |
| 520 | 0.98 | 0.99 | 1.12 | 1.09 | 1.05 | 1.09 | 1.10 | 1.03 | 0.97 |
0.83 |
| 576 | 0.97 | 0.97 | 1.12 | 1.08 | 1.05 | 1.09 | 1.09 | 1.03 | 0.95 |
0.84 |
| 640 | 0.97 | 0.98 | 1.12 | 1.08 | 1.07 | 1.09 | 1.09 | 1.03 | 0.96 |
0.84 |
| 768 | 0.92 | 0.96 | 1.13 | 1.09 | 1.08 | 1.10 | 1.11 | 1.06 | 1.01 |
0.87 |
| 896 | 0.98 | 0.99 | 1.17 | 1.14 | 1.10 | 1.16 | 1.14 | 1.08 | 1.01 |
0.87 |
| 1024 | 0.96 | 0.97 | 1.18 | 1.14 | 1.12 | 1.15 | 1.15 | 1.09 | 1.04 |
0.92 |
| 1032 | 0.96 | 0.96 | 1.17 | 1.15 | 1.12 | 1.16 | 1.16 | 1.10 | 1.03 |
0.90 |
| 1280 | 0.94 | 0.98 | 1.19 | 1.17 | 1.11 | 1.17 | 1.16 | 1.10 | 1.05 |
0.94 |
| 1536 | 0.95 | 0.98 | 1.16 | 1.14 | 1.13 | 1.17 | 1.15 | 1.11 | 1.06 |
0.96 |
| 1792 | 0.95 | 0.99 | 1.18 | 1.16 | 1.14 | 1.18 | 1.18 | 1.13 | 1.08 |
1.03 |
| 2048 | **1.17** | **1.37** | **1.37** | **1.33** | **1.28** | **1.36**
| **1.32** | **1.26** | **1.18** | **1.11** |
| 2056 | **0.99** | **1.01** | **1.24** | **1.22** | **1.19** | **1.24**
| **1.21** | **1.14** | **1.07** | 0.96 |
| 2560 | **1.22** | **1.37** | **1.34** | **1.33** | **1.30** | **1.34**
| **1.34** | **1.29** | **1.20** | **1.13** |
| 2816 | **1.18** | **1.36** | **1.34** | **1.30** | **1.28** | **1.32**
| **1.31** | **1.25** | **1.14** | **1.12** |
| 3072 | **1.27** | **1.41** | **1.38** | **1.36** | **1.33** | **1.38**
| **1.37** | **1.33** | **1.22** | **1.16** |
| 3080 | **1.03** | **1.22** | **1.22** | **1.21** | **1.22** | **1.22**
| **1.21** | **1.14** | **1.10** | 1.03 |
| 3584 | **1.07** | **1.28** | **1.28** | **1.25** | **1.28** | **1.29**
| **1.26** | **1.21** | **1.14** | **1.09** |
| 3840 | **1.00** | **1.20** | **1.20** | **1.17** | **1.21** | **1.21**
| **1.17** | **1.13** | **1.07** | 1.04 |
| 4096 | 0.98 | 1.15 | 1.16 | 1.13 | 1.15 | 1.14 | 1.15 | 1.10 | 1.03 |
0.99 |
| 4352 | **1.00** | **1.21** | **1.22** | **1.18** | **1.21** | **1.21**
| **1.18** | **1.13** | **1.06** | **1.06** |
| 4608 | **1.05** | **1.22** | **1.24** | **1.19** | **1.23** | **1.22**
| **1.21** | **1.15** | **1.06** | 1.03 |
| 4864 | **1.06** | **1.26** | **1.27** | **1.22** | **1.25** | **1.26**
| **1.23** | **1.16** | **1.10** | **1.09** |
| 5120 | **1.08** | **1.24** | **1.24** | **1.21** | **1.25** | **1.24**
| **1.24** | **1.15** | **1.05** | **1.03** |
| 5888 | **1.03** | **1.23** | **1.23** | **1.22** | **1.25** | **1.26**
| **1.22** | **1.20** | **1.10** | 1.05 |
| 6136 | **1.02** | **1.23** | **1.24** | **1.22** | **1.24** | **1.24**
| **1.22** | **1.18** | **1.09** | 1.02 |
| 6144 | **1.36** | **1.43** | **1.45** | **1.39** | **1.44** | **1.44**
| **1.44** | **1.34** | **1.23** | **1.14** |

Eager device time, main / specialized:

| H \ T | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 512 | **1.06** | **1.06** | **1.10** | **1.10** | **1.09** | **1.09**
| **1.10** | 1.07 | 0.94 | 0.83 |
| 520 | 1.05 | 1.07 | 1.09 | 1.09 | 1.08 | 1.09 | 1.09 | 1.06 | 0.95 |
0.83 |
| 576 | 1.04 | 1.05 | 1.08 | 1.08 | 1.08 | 1.08 | 1.08 | 1.05 | 0.95 |
0.83 |
| 640 | 1.04 | 1.05 | 1.09 | 1.09 | 1.07 | 1.09 | 1.09 | 1.06 | 0.95 |
0.83 |
| 768 | 1.07 | 1.08 | 1.13 | 1.14 | 1.12 | 1.13 | 1.14 | 1.10 | 0.99 |
0.87 |
| 896 | 1.10 | 1.11 | 1.14 | 1.14 | 1.14 | 1.14 | 1.15 | 1.12 | 1.01 |
0.88 |
| 1024 | 1.12 | 1.11 | 1.15 | 1.15 | 1.15 | 1.15 | 1.15 | 1.13 | 1.02 |
0.90 |
| 1032 | 1.08 | 1.09 | 1.16 | 1.15 | 1.15 | 1.16 | 1.16 | 1.13 | 1.04 |
0.89 |
| 1280 | 1.12 | 1.12 | 1.22 | 1.23 | 1.21 | 1.23 | 1.23 | 1.20 | 1.09 |
0.95 |
| 1536 | 1.10 | 1.10 | 1.21 | 1.22 | 1.20 | 1.22 | 1.23 | 1.20 | 1.10 |
0.96 |
| 1792 | 1.10 | 1.11 | 1.23 | 1.24 | 1.24 | 1.26 | 1.26 | 1.24 | 1.13 |
1.00 |
| 2048 | **1.25** | **1.28** | **1.41** | **1.41** | **1.41** | **1.43**
| **1.43** | **1.37** | **1.24** | **1.10** |
| 2056 | **1.11** | **1.10** | **1.22** | **1.21** | **1.20** | **1.21**
| **1.20** | **1.14** | **1.03** | 0.95 |
| 2560 | **1.16** | **1.20** | **1.36** | **1.36** | **1.34** | **1.36**
| **1.35** | **1.28** | **1.19** | **1.10** |
| 2816 | **1.14** | **1.19** | **1.36** | **1.35** | **1.34** | **1.36**
| **1.35** | **1.28** | **1.19** | **1.06** |
| 3072 | **1.16** | **1.22** | **1.39** | **1.39** | **1.37** | **1.40**
| **1.39** | **1.31** | **1.20** | **1.10** |
| 3080 | **1.25** | **1.23** | **1.23** | **1.22** | **1.23** | **1.21**
| **1.21** | **1.18** | **1.06** | 1.03 |
| 3584 | **1.30** | **1.25** | **1.26** | **1.25** | **1.26** | **1.26**
| **1.26** | **1.22** | **1.12** | **1.07** |
| 3840 | **1.22** | **1.18** | **1.19** | **1.17** | **1.19** | **1.18**
| **1.18** | **1.14** | **1.02** | 1.01 |
| 4096 | 1.09 | 1.17 | 1.17 | 1.17 | 1.18 | 1.18 | 1.19 | 1.13 | 1.05 |
1.01 |
| 4352 | **1.23** | **1.21** | **1.22** | **1.20** | **1.21** | **1.21**
| **1.21** | **1.16** | **1.04** | **1.03** |
| 4608 | **1.23** | **1.22** | **1.23** | **1.22** | **1.24** | **1.23**
| **1.23** | **1.18** | **1.08** | 1.05 |
| 4864 | **1.17** | **1.25** | **1.25** | **1.24** | **1.26** | **1.26**
| **1.25** | **1.19** | **1.06** | **1.06** |
| 5120 | **1.23** | **1.22** | **1.23** | **1.22** | **1.24** | **1.23**
| **1.22** | **1.18** | **1.07** | **1.05** |
| 5888 | **1.20** | **1.24** | **1.24** | **1.22** | **1.24** | **1.24**
| **1.25** | **1.19** | **1.08** | 1.01 |
| 6136 | **1.20** | **1.26** | **1.26** | **1.24** | **1.26** | **1.24**
| **1.24** | **1.20** | **1.07** | 1.02 |
| 6144 | **1.37** | **1.43** | **1.44** | **1.42** | **1.44** | **1.43**
| **1.43** | **1.36** | **1.25** | **1.17** |

- All 151 admitted sampled cells pass every lens, with PDL on and off.
  Eager wall time is 2.8-3.5 us lower than main in every admitted cell.
  With a neighbour kernel in the graph `auto` is at least 0.04 us per
  call faster than main in every admitted cell.
- H = 520 to 1792 and H = 4096 are slower than main at T=1 in
back-to-back
replay (0.92-0.98x; most of them at T=2 as well), so those widths are
not
  admitted. Before the kernel was made bitwise equal to the incumbent,
  eight of them were (520, 576, 640, 896, 1024, 1032, 1536 and 4096).
- T = 512 is slower at H = 2056 and has no margin at H = 3080, 3840,
4608,
5888 and 6136 (the sweep was run three times; a cap follows the lowest
of the
  three), and T = 128 only ties at H=512; the caps follow.
- H = 4352, 4864 and 5888 are new in the sweep. The earlier plan gave
them
  one warp with 17 to 23 vectors per thread; the kernel now takes the
incumbent's threads per row (two warps, 9 to 12 vectors per thread) and
they are faster than main at every sampled T (5888 only ties at T=512).
- Hidden sizes outside the 27 are not admitted.

On an SM90 GPU a call that `auto` does not admit costs +0.08 to +0.24 us
more than main in eager wall time (host cost table above): one
dictionary
lookup on the hidden size. On a GPU that is not SM90 the cost is within
noise (table above).

These are H100 measurements. Earlier revisions of this description
carried
H200 development measurements against the 0.7.4 release and a serving
framework's C++ op; those were taken at an earlier head with a different
baseline and are superseded by the tables above. H200 was not
re-measured
at this head, in any lens.

### What the removed CUDA variant gave

Measured before the variant was removed, device time only, when neither
kernel had to match the incumbent's bits: at H=6144 the CUDA variant ran
1.42-1.47 us
against 1.69-1.73 us for the CuTe DSL kernel at T = 1, 2, 4, 8 (1.18x
weighted over those four rows); at H=2048 and H=512 the two were within
4%.
A variant proposed separately would have to meet the same bitwise
requirement, so that margin is not a prediction for it.

### Caveats

- Launch-bound regime: these are 1.1-2.8 us kernels on the 12 serve
rows.
  Explicit `backend="specialized"` retains the correctness-validated
T <= 8192 envelope, without a speedup claim outside the `auto` envelope.
- About 3 us of the eager wall gain is host time: the specialized path
skips
the incumbent's per-call architecture routing. That part would shrink if
the routing became cheaper on main; the device-time and graph-replay
gains
  would not.
- Graph replay was measured for three graph shapes (rmsnorm calls back
to
back, and with one `torch.add` or `torch.matmul` between them), not for
a
  full serving graph.
- The envelope is set from H100 data only; H200 was not measured.
- Bitwise equality is with the CuTe DSL kernel as it is today. The plan
takes the threads per row from the incumbent's own kernel class and the
tests compare bits on every `auto` width, so a change to the incumbent's
  summation order fails the tests instead of silently breaking batch
  invariance.
- The dispatch weights are the captured per-class call counts of one
  production serve; other serves weight these shapes differently.

## Benchmark input provenance (what is captured vs synthetic)

Benchmark tensor **values are randomized/synthetic** (seeded uniform
[-2, 2] activations, [0.5, 1.5] weights). **Captured from the real
serve**:
the (H, T) class set, the per-class dispatch weights above, the 2D bf16
layout, and eps. RMSNorm device time at fixed (H, T) has no
value-dependent
control flow and all arms receive identical tensors. This op consumes no
scale/descale tensors.

## Accuracy at this head

Bitwise against the incumbent: on an H100, for every one of the 16
`auto`
widths, the default call was run on the first T rows of one batch for
every
T from 1 to the width's cap plus 2 (so every admitted (H, T) cell, the
switch point and the two T beyond it) and compared with `torch.equal`
(on the raw 16-bit patterns) against the `"cute-dsl"` kernel's output
for
the whole batch: 424,320 calls over 6,208 admitted cells, 17 input
distributions (normal at three scales, the benchmark's uniform [-2, 2],
activations with a few dominant channels, constant and alternating-sign
rows, one large outlier, the bf16 subnormal range, squares that
underflow
and overflow fp32, products next to bf16 rounding ties, mixed exponents,
zeros, sparse rows, inf and NaN), two weight sets (one with +0 and -0
entries), PDL on and off: **0 mismatches**. The dispatch counters
confirm
the specialized kernel served exactly T <= cap. Main's default call
gives
the same bits as the `"cute-dsl"` kernel on every one of those batches.
The
default call captured in a CUDA graph (behind another kernel and back to
back, both sides of each cap): 4,352 replays, 0 mismatches. Explicit
`"specialized"` against `"cute-dsl"` on those 16 widths and 40 further
widths of the band: 31,552 comparisons, 0 mismatches.

Vs an fp32 reference at rtol 0.02 / atol 0.02 / matched_ratio 0.99:
every
one of the 12 rows passed for `auto` and for explicit `"specialized"`
before
it was timed. The unit tests cover bitwise equality with the
`"cute-dsl"`
kernel on every `auto` width and eight other widths (12 input classes,
whole
batches and single rows), the default call on both sides of every token
cap
with PDL on and off, graph replay on both sides of a cap, the plan's
launch
regimes (H = 512, 520, 2048, 6144 at small and large T) against the
reference, bitwise determinism on identical input, bitwise equality of
the
PDL and non-PDL launch modes, exact in-place calls, and the declined
layouts
(partial overlap, weight overlapping the output). CUDA-graph replays are
checked bitwise against eager execution for chains in which each call
reads
the previous call's output: eight specialized calls back to back, the
same
in place, and the specialized call between two PDL-launched incumbent
rmsnorm calls or two plain `torch` kernels, with PDL on and off.

## Dispatch guard (allowlist scope)

2D bf16 input/weight/output, contiguous, 16-byte aligned. Automatic
routing
requires the hidden size to be on the measured list with 0 < T <= its
cap (64 at H=512, 256 or 512 from H=2048; list above); explicit
`backend="specialized"` permits 0 < T <= 8192
with H a multiple of 8 in [512, 6144]. Compute capability (9, 0), no JIT
under CUDA-graph capture. Everything else is served by the incumbent
dispatch under `"auto"` with the reason recorded; explicit
`"specialized"`
raises `ValueError` on those calls.

## CUDA-graph requirements

The compiled kernel takes the caller's current stream re-queried per
call;
nothing is JIT-compiled under capture (a cold (H, dtype, PDL mode) under
capture is declined: `"auto"` serves the call on the incumbent path,
explicit `"specialized"` raises); warm the (H, dtype) class eagerly,
with
the `enable_pdl` value the graph will use, before capturing. Capture
does
not change routing: the same envelope applies eagerly and under capture.

## Verification

- Unit tests (`tests/norm/test_rmsnorm_serve_sm90.py`), 211 tests, all
passed
on an H100: bitwise equality with the `"cute-dsl"` kernel on every
`auto`
width, batch invariance of the default call across every token cap, the
  plan following the incumbent's row plan,
  backend names and `ValueError` on every explicit refusal,
never-swapped named incumbents, the `auto` envelope on both sides of
each
  token cap and for widths left out, the launch mode selected by each
`enable_pdl` value under `auto` and the explicit pin, PDL on/off bitwise
equality, the PDL launch itself (the programmatic edge a captured launch
leaves, the wait and trigger in the emitted PTX, a producer still
writing
the input), the CUDA-graph chains above, capture following the envelope,
both kill-switch names set and cleared mid-process on a warm path, every
backend inside `autotune(True)`, decisions resolved once (no capability
query or captured-target probe on a warm admitted call; the kill switch
is the only per-call read), the process-level table (an empty table
keeps
every `enable_pdl` value off the dispatch, a populated one reaches it, a
  width miss reads only the shape), a process holding an
SM90 device and another architecture, census attribution, build
cooldown,
  dispatch-table/guard consistency.
- `tests/norm/test_norm_mixed_arch_dispatch.py` (12 passed) and
`tests/utils/test_norm.py` give the same outcomes as on main on the same
  machine.

---

AI assistance was used in developing this change (the kernels are
agent-generated; the integration, tests and validation were built and
run
with AI assistance and human review).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## CI

- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: <!-- not needed: targeted change behind an allowlist/new surface
-->

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/norm/test_rmsnorm_serve_sm90.py
tests/utils/test_norm.py tests/norm/test_norm_mixed_arch_dispatch.py`


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added specialized RMSNorm support for eligible BF16 workloads on SM90
GPUs, with automatic or explicit backend selection and fallback to
existing implementations when automatic routing declines.
* Added options to disable specialized kernels or explicitly select the
CUDA or CuTe DSL backend.
* **Documentation**
* Updated guidance on backend selection and disable settings, including
the deprecated SM90-specific setting.
* **Tests**
* Added coverage for backend routing, numerical results, eligibility
limits, and configuration behavior.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

<!-- codex-consolidated-validation -->
## Follow-up validation

The lazy `flashinfer.norm.kernels` exports and the type-only import
split that earlier follow-ups added existed to keep the CUDA variant
importable without the CuTe DSL. With that variant removed,
`flashinfer/norm/kernels/__init__.py` and the gated-norm and FP4 imports
in `flashinfer/norm/__init__.py` are identical to main again, so the
callable-export regression those follow-ups fixed cannot occur and its
CPU test file (`tests/cpu/norm/test_kernel_exports.py`) is removed with
the code it covered. All repository pre-commit hooks, including the type
check, pass on the changed files.

---------

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>

### [203038c](https://github.com/flashinfer-ai/flashinfer/commit/203038c30d04fda56e9f895925803e52c17512d1)

- **作者**: eigen
- **时间**: 2026-12-05T00:59:33Z
- **提交信息**: feat(moe): logit-space bias routing for the TRT-LLM-gen fused MoE (#10342)

## 📌 Description

This PR adds logit-space bias routing to the TRT-LLM-gen MoE, as
requested in #9895. It matches `route_logit_space` from
vllm-project/vllm#68198. The bias only changes which experts are
selected. The weights are the sigmoid of the logits without the bias:

```
ids = topk(logits.float() + bias)
w   = sigmoid(logits)[ids]
w  /= w.sum() + 1e-20        # LogitBiasSigmoidRenorm only
w  *= routed_scaling_factor
```

**API**
- New `RoutingMethodType` values: `LogitBiasSigmoidRenorm = 11` and
`LogitBiasSigmoid = 12`. They come after `Unspecified`, and existing
values are unchanged. They are defined in C++ (`runner.h`,
`RoutingKernel.h`) and Python (`flashinfer/tllm_enums.py`).
- Both methods require `routing_bias` (fp32 or bf16). Logits can be fp32
or bf16. Without a bias, `trtllm_gen_routing` raises `ValueError`, and
the C++ runner checks it too.
- The standalone routing op and the fused-MoE launchers' routing-method
allowlist both accept the new methods. They run on SM100 and SM103, the
TRT-LLM-gen MoE targets.
- `benchmarks/routines/moe.py` gains `logit_bias_sigmoid_renorm` and
`logit_bias_sigmoid`. Both need `--use_routing_bias`.

**Implementation**
- `routingCustom` gets a `LogitBias` preprocess policy. Experts are
selected on logit + bias. On warp-per-token paths, the sigmoid without
the bias is computed only for the selected experts. The policy is paired
with `LogitBiasScaledSumPostprocess`, which reads `mNormTopkProb` at run
time to decide whether to renormalize.
- The new methods run on every `routingCustom` path that `SigmoidBias`
uses:
  - static/dyn block
  - cluster
  - the 256-expert/top-8 small-batch kernel (≤48 tokens, SM10x)
  - block-per-token scores
  - histogram scores + permutation

**Shared routing-kernel changes (existing methods use these too)**
- **Histogram-scores kernel, 256 or more experts:** a per-lane-maximum
prefilter runs before the exact top-K. At exactly 256 experts, 16-bit
scores keep the old selection because it measured faster.
- **Histogram-scores kernel launch:** it launches 4x the resident CTAs,
capped by the token count.
- **Cooperative permutation:** a 1024-thread kernel is used when the
narrow kernel would hold more than 4 routes per thread.
- **Bias policies above 256 experts:** they use the split
block-per-token path instead of dyn-block when `tokens * experts >
4096`.
- **`SigmoidBias`:** it keeps a compile-time renormalization, so
DeepSeek and MiniMax2 have no run-time branch.

### Performance

**Method**
- Standalone routing op (`trtllm_gen_routing` with preallocated
outputs), timed by CUDA-graph replay.
- Logits are rotated across enough copies to exceed 2x L2, so they are
read from HBM.
- Tile 8, `routed_scaling_factor` 2.5, fp32 bias.
- Each result is the median of 3 rounds. Each round runs in a separate
process with a different device-memory offset.
- PyTorch reference: eager `topk(logits.float() + bias)` → sigmoid
gather → renormalize → scale (vLLM `route_logit_space`), on the same
GPU.
- GPUs: NVIDIA GB300 (SM103, 152 SMs) and NVIDIA B200 (SM100, 148 SMs).
Kernels are JIT-compiled with CUDA 13.4; PyTorch 2.14.1+cu130.
- Measured device copy bandwidth: GB300 6.898 TB/s, B200 6.653 TB/s.

**LogitBiasSigmoidRenorm vs PyTorch, bf16 logits (us)**

| experts/top-k | tokens | GB300 this PR | GB300 PyTorch | GB300 speedup
| B200 this PR | B200 PyTorch | B200 speedup |
|---|---|---|---|---|---|---|---|
| 128/8 | 64 | 5.0 | 21.2 | 4.3x | 5.1 | 23.0 | 4.5x |
| 128/8 | 1024 | 6.3 | 28.1 | 4.5x | 6.5 | 29.3 | 4.5x |
| 128/8 | 16384 | 15.3 | 107.2 | 7.0x | 16.3 | 117.6 | 7.2x |
| 128/8 | 65536 | 41.1 | 398.0 | 9.7x | 43.9 | 436.6 | 9.9x |
| 256/8 | 64 | 5.6 | 20.3 | 3.6x | 6.0 | 22.1 | 3.7x |
| 256/8 | 1024 | 6.8 | 32.2 | 4.7x | 7.1 | 35.3 | 4.9x |
| 256/8 | 16384 | 18.1 | 203.6 | 11.3x | 19.1 | 224.6 | 11.8x |
| 256/8 | 65536 | 47.8 | 788.6 | 16.5x | 51.4 | 872.3 | 17.0x |
| 384/8 | 64 | 5.9 | 21.6 | 3.7x | 6.3 | 23.0 | 3.6x |
| 384/8 | 1024 | 7.9 | 39.8 | 5.0x | 8.1 | 43.5 | 5.4x |
| 384/8 | 16384 | 20.9 | 316.5 | 15.2x | 21.8 | 351.2 | 16.1x |
| 384/8 | 65536 | 62.2 | 1266.6 | 20.4x | 66.6 | 1404.9 | 21.1x |
| 512/8 | 64 | 6.2 | 22.2 | 3.6x | 6.8 | 24.8 | 3.7x |
| 512/8 | 1024 | 11.4 | 48.5 | 4.3x | 12.1 | 53.1 | 4.4x |
| 512/8 | 16384 | 23.0 | 351.3 | 15.3x | 24.3 | 374.4 | 15.4x |
| 512/8 | 65536 | 65.8 | 1750.0 | 26.6x | 71.0 | 1853.6 | 26.1x |
| 512/22 | 64 | 8.1 | 25.5 | 3.2x | 8.9 | 27.1 | 3.0x |
| 512/22 | 1024 | 13.9 | 50.2 | 3.6x | 14.5 | 54.7 | 3.8x |
| 512/22 | 16384 | 27.2 | 353.1 | 13.0x | 28.5 | 376.7 | 13.2x |
| 512/22 | 65536 | 82.6 | 1767.8 | 21.4x | 89.4 | 1873.6 | 21.0x |

**LogitBiasSigmoidRenorm vs PyTorch, fp32 logits, 65536 tokens (us)**

| experts/top-k | GB300 this PR | GB300 PyTorch | GB300 speedup | GB300
% of copy BW | B200 this PR | B200 PyTorch | B200 speedup | B200 % of
copy BW |
|---|---|---|---|---|---|---|---|---|
| 128/8 | 41.0 | 378.9 | 9.2x | 14.5 | 44.0 | 417.4 | 9.5x | 14.0 |
| 256/8 | 47.0 | 746.9 | 15.9x | 22.9 | 51.1 | 828.0 | 16.2x | 21.9 |
| 384/8 | 61.8 | 1203.3 | 19.5x | 25.3 | 65.5 | 1338.0 | 20.4x | 24.8 |
| 512/8 | 65.6 | 1663.9 | 25.4x | 31.3 | 69.9 | 1764.8 | 25.3x | 30.5 |
| 512/22 | 81.3 | 1684.9 | 20.7x | 27.5 | 87.9 | 1785.4 | 20.3x | 26.4 |

**Memory bandwidth:** at 65536 tokens the op reaches at most about 31%
of measured copy bandwidth (fp32 logits, 512/8: GB300 31.3%, B200
30.5%). With bf16 logits it reaches about 8-16%. The op is not memory
bound. Profiling shows the top-K selection kernel is instruction-issue
bound, at about 1050 warp instructions per token at 512 experts /
top-22.

**Existing methods (Renormalize, MiniMax2), main vs this PR, 120 cells
per GPU**
- GB300: 68 cells faster by >5%, 51 within 5%, 1 slower by >5% (max
PR/main 1.074, min 0.449).
- B200: 64 cells faster by >5%, 55 within 5%, 1 slower by >5% (max
PR/main 1.062, min 0.459).

<details>
<summary>Representative cells: bf16 and fp32 at 1024 and 65536 tokens
(us; main/PR > 1 means this PR is faster)</summary>

| method | experts/top-k | logits | tokens | GB300 main | GB300 this PR
| GB300 main/PR | B200 main | B200 this PR | B200 main/PR |
|---|---|---|---|---|---|---|---|---|---|
| Renormalize | 128/8 | bf16 | 1024 | 5.9 | 6.1 | 0.98x | 6.1 | 6.4 |
0.96x |
| Renormalize | 128/8 | bf16 | 65536 | 48.4 | 34.0 | 1.42x | 51.2 | 36.3
| 1.41x |
| Renormalize | 128/8 | fp32 | 1024 | 6.2 | 6.2 | 1.00x | 6.6 | 6.5 |
1.01x |
| Renormalize | 128/8 | fp32 | 65536 | 54.7 | 40.2 | 1.36x | 57.7 | 43.0
| 1.34x |
| Renormalize | 256/8 | bf16 | 1024 | 7.7 | 7.3 | 1.06x | 7.8 | 7.3 |
1.08x |
| Renormalize | 256/8 | bf16 | 65536 | 48.6 | 43.5 | 1.12x | 51.1 | 46.9
| 1.09x |
| Renormalize | 256/8 | fp32 | 1024 | 7.2 | 7.1 | 1.01x | 7.4 | 7.4 |
1.00x |
| Renormalize | 256/8 | fp32 | 65536 | 71.1 | 48.7 | 1.46x | 75.3 | 53.2
| 1.42x |
| Renormalize | 384/8 | bf16 | 1024 | 9.3 | 9.0 | 1.03x | 9.5 | 9.1 |
1.04x |
| Renormalize | 384/8 | bf16 | 65536 | 71.6 | 61.0 | 1.17x | 75.6 | 65.1
| 1.16x |
| Renormalize | 384/8 | fp32 | 1024 | 12.8 | 12.1 | 1.06x | 13.2 | 12.6
| 1.05x |
| Renormalize | 384/8 | fp32 | 65536 | 137.6 | 66.8 | 2.06x | 145.0 |
70.9 | 2.04x |
| Renormalize | 512/8 | bf16 | 1024 | 10.0 | 9.8 | 1.02x | 10.2 | 10.2 |
1.00x |
| Renormalize | 512/8 | bf16 | 65536 | 70.7 | 60.6 | 1.17x | 74.8 | 65.0
| 1.15x |
| Renormalize | 512/8 | fp32 | 1024 | 13.9 | 13.4 | 1.04x | 14.8 | 14.0
| 1.06x |
| Renormalize | 512/8 | fp32 | 65536 | 137.2 | 66.6 | 2.06x | 144.8 |
71.5 | 2.03x |
| Renormalize | 512/22 | bf16 | 1024 | 11.6 | 11.9 | 0.97x | 12.5 | 12.5
| 1.00x |
| Renormalize | 512/22 | bf16 | 65536 | 122.0 | 88.0 | 1.39x | 128.9 |
94.6 | 1.36x |
| Renormalize | 512/22 | fp32 | 1024 | 15.3 | 15.5 | 0.98x | 16.3 | 16.1
| 1.01x |
| Renormalize | 512/22 | fp32 | 65536 | 218.5 | 98.2 | 2.23x | 229.6 |
105.5 | 2.18x |
| MiniMax2 | 128/8 | bf16 | 1024 | 6.0 | 6.4 | 0.93x | 6.3 | 6.6 | 0.96x
|
| MiniMax2 | 128/8 | bf16 | 65536 | 58.3 | 43.0 | 1.35x | 61.7 | 45.9 |
1.34x |
| MiniMax2 | 128/8 | fp32 | 1024 | 6.5 | 6.3 | 1.02x | 6.7 | 6.6 | 1.02x
|
| MiniMax2 | 128/8 | fp32 | 65536 | 58.5 | 43.3 | 1.35x | 62.3 | 46.3 |
1.34x |
| MiniMax2 | 256/8 | bf16 | 1024 | 7.5 | 7.1 | 1.05x | 7.8 | 7.3 | 1.06x
|
| MiniMax2 | 256/8 | bf16 | 65536 | 79.8 | 58.0 | 1.38x | 84.1 | 62.6 |
1.34x |
| MiniMax2 | 256/8 | fp32 | 1024 | 7.5 | 7.1 | 1.05x | 7.7 | 7.4 | 1.05x
|
| MiniMax2 | 256/8 | fp32 | 65536 | 79.6 | 57.4 | 1.38x | 84.0 | 62.4 |
1.35x |
| MiniMax2 | 384/8 | bf16 | 1024 | 7.9 | 7.9 | 1.00x | 8.3 | 8.0 | 1.04x
|
| MiniMax2 | 384/8 | bf16 | 65536 | 100.7 | 77.2 | 1.30x | 106.3 | 82.5
| 1.29x |
| MiniMax2 | 384/8 | fp32 | 1024 | 9.5 | 8.7 | 1.09x | 9.5 | 8.8 | 1.07x
|
| MiniMax2 | 384/8 | fp32 | 65536 | 101.2 | 79.3 | 1.28x | 107.1 | 85.2
| 1.26x |
| MiniMax2 | 512/8 | bf16 | 1024 | 11.3 | 11.3 | 1.00x | 11.7 | 11.9 |
0.99x |
| MiniMax2 | 512/8 | bf16 | 65536 | 152.1 | 84.6 | 1.80x | 160.9 | 91.2
| 1.76x |
| MiniMax2 | 512/8 | fp32 | 1024 | 13.8 | 13.1 | 1.05x | 14.5 | 13.8 |
1.05x |
| MiniMax2 | 512/8 | fp32 | 65536 | 152.5 | 88.9 | 1.72x | 161.1 | 95.0
| 1.70x |
| MiniMax2 | 512/22 | bf16 | 1024 | 13.4 | 13.5 | 0.99x | 14.2 | 14.3 |
1.00x |
| MiniMax2 | 512/22 | bf16 | 65536 | 231.1 | 105.5 | 2.19x | 243.2 |
113.7 | 2.14x |
| MiniMax2 | 512/22 | fp32 | 1024 | 14.9 | 15.1 | 0.99x | 15.7 | 15.6 |
1.00x |
| MiniMax2 | 512/22 | fp32 | 65536 | 231.5 | 110.9 | 2.09x | 244.2 |
119.4 | 2.05x |

</details>

**Slowest PR/main cells (us, median and the three per-process rounds)**

| GPU | method | experts/top-k | logits | tokens | main | this PR |
PR/main | main rounds | PR rounds |
|---|---|---|---|---|---|---|---|---|---|
| GB300 | MiniMax2 | 128/8 | bf16 | 1024 | 5.96 | 6.40 | 1.074 | 6.133,
5.956, 5.96 | 6.402, 6.363, 6.402 |
| GB300 | Renormalize | 512/22 | bf16 | 1024 | 11.56 | 11.86 | 1.026 |
11.552, 11.641, 11.559 | 11.636, 11.888, 11.863 |
| GB300 | Renormalize | 128/8 | bf16 | 1024 | 5.93 | 6.07 | 1.024 |
5.928, 6.053, 5.873 | 6.338, 6.03, 6.069 |
| GB300 | MiniMax2 | 128/8 | bf16 | 64 | 4.77 | 4.86 | 1.020 | 4.767,
4.765, 4.771 | 4.547, 4.862, 4.876 |
| GB300 | Renormalize | 512/22 | fp32 | 1024 | 15.28 | 15.52 | 1.016 |
15.277, 15.281, 15.29 | 15.531, 15.519, 15.333 |
| B200 | Renormalize | 128/8 | fp32 | 64 | 4.73 | 5.02 | 1.062 | 4.73,
4.723, 5.073 | 4.751, 5.024, 5.075 |
| B200 | Renormalize | 128/8 | bf16 | 1024 | 6.11 | 6.39 | 1.047 |
6.038, 6.173, 6.107 | 6.394, 6.173, 6.529 |
| B200 | MiniMax2 | 128/8 | bf16 | 1024 | 6.30 | 6.58 | 1.045 | 6.299,
6.262, 6.3 | 6.33, 6.584, 6.616 |
| B200 | MiniMax2 | 384/8 | bf16 | 4096 | 13.18 | 13.70 | 1.040 |
12.996, 13.177, 13.346 | 13.778, 13.702, 13.682 |
| B200 | Renormalize | 512/22 | fp32 | 64 | 9.18 | 9.54 | 1.039 | 9.17,
9.179, 9.554 | 9.523, 9.535, 9.538 |

All of the slowest cells use small token counts (64 to 4096). In several
of them, the main and PR round ranges overlap. At these sizes,
per-process timing varies by up to about 5-10%.

On GB300, a CUPTI per-kernel comparison covered 4 to 16384 tokens. In
every measured cell, the sum of routing kernel times was within +0.4% of
main. Only one kernel was slower: the cooperative permutation kernel for
MiniMax2 at 16384 tokens, by about +0.2 us (~+2%). In the same calls,
the top-K kernel was at least 2.7 us faster.

## 🔍 Related Issues

Resolves #9895 (logit-space bias routing as in vllm-project/vllm#68198
`route_logit_space`).

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [ ] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [ ] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues.

`pre-commit run --all-files` was not run. clang-format 19.1.1 and ruff
0.12.8 (format + check) pass on the changed files.

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/moe/test_trtllm_gen_routing.py
tests/moe/test_trtllm_gen_fused_moe.py`

**Added or updated tests**
- `tests/moe/test_trtllm_gen_routing.py`:
  - LogitBias reference checks
  - Ties select the lower expert index
  - Experts masked with `-inf`
  - Hot-lane inputs
  - PDL off
- Shared bias-policy paths at 12/16/2048/4096 tokens for
72/96/160/384/512/576 experts
  - Wide cooperative permutation at 16384/24576 tokens
  - Rejection of invalid methods
- `tests/moe/test_trtllm_gen_fused_moe.py`: LogitBias fused cases.
- Test utils: `routing_reference_logit_bias_sigmoid` reference;
workspace test updated.

**Results**

| run | B200 (SM100) | GB300 (SM103) |
|---|---|---|
| `tests/moe/test_trtllm_gen_routing.py` | 1181 passed, 24 skipped |
1181 passed, 24 skipped |
| fused subset¹ | 73 passed, 28 skipped | 69 passed, 28 skipped, 4
xfailed² |

¹ `-k "test_logit_bias_sigmoid_routing or LogitBias or MiniMax2_256e or
fused_shared_experts_reject_non_deepseek or
test_routing_dtype_flexibility"`
² The existing MxFP4xBf16-on-SM103 xfail, applied to the new LogitBias
cases.

These runs used the head before the last commit. That commit changes
only comments, docstrings and `benchmarks/README.md`.

### 🧾 Test Coverage Requirements (self-report)

- GPU architecture: SM100 or SM103
- CUDA Toolkit: any supported by the TRT-LLM-gen MoE (tested with CUDA
13.4 JIT, PyTorch 2.14.1+cu130)
- Environment variables: none
- Optional packages that must be installed for the tests to run rather
than skip: none

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

Not applicable: this is not an experimental-track PR.

## Reviewer Notes

The shared routing-kernel changes also run for existing methods: the
histogram-scores top-K prefilter and launch sizing, the wide cooperative
permutation, and the >256-expert bias-policy path choice. The main-vs-PR
numbers above cover Renormalize and MiniMax2.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
* Added two logit-bias sigmoid routing options. Both select experts
using bias-adjusted logits and calculate weights from sigmoid scores;
one normalizes the selected weights, while the other does not.
* Both options support routed scaling and require a routing bias in
supported fused MoE routing paths.
* **Performance**
* Improved routing execution for select small- and large-batch
workloads.
* **Documentation**
* Updated routing guides and API descriptions to cover the new options
and their requirements.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---------

Co-authored-by: Yingyi Huang <averyh@nvidia.com>

### [43463d3](https://github.com/flashinfer-ai/flashinfer/commit/43463d3a4be1d44934148ea14cd8c3439c33f2ba)

- **作者**: Liang Yue
- **时间**: 2026-12-05T00:03:32Z
- **提交信息**: fix(autotuner): record tactic-pool coverage when rank_tactics caches a winner (#10197)

<!-- .github/pull_request_template.md -->

## 📌 Description

Follow-up to #9289, #9790, and #9318.

#9790 wired `TunableRunner.get_tactic_cache_key(inputs)` into
`AutoTuner.rank_tactics(k > 1)`'s shortlist identity, but
`rank_tactics()` still called `self._cache_profile_result(...)` without
`profiling_candidates`. As a result, when a runner overrides
`get_tactic_cache_key()`, the winner published by `rank_tactics(k > 1)`
carried no candidate-coverage metadata in memory, in v1 JSON configs, or
in the managed v2 store:

- A subsequent `choose_one()` or `rank_tactics(..., k=1)` inside
`autotune(True)` (or inside `autotune_v2()` when tactic `-1` was ranked)
missed the cache and re-synthesized, re-enumerated, and re-profiled
every tactic even when the tactic pool was unchanged (both in memory and
after save/load or managed-store reload).
- If that subsequent `choose_one()` ran inside an active CUDA Graph
capture during `autotune(True)`, the spurious miss raised `RuntimeError:
AutoTuner profiling cannot begin during an active outer CUDA Graph
capture`.

### Change
- In `AutoTuner.rank_tactics()` (`flashinfer/autotuner/autotuner.py`),
publish `_ProfilingCandidates.from_runners(runners, inputs,
[tactic_key], race_default=-1 in valid_tactics)` after preparation
(prepared runner hash + pre-enumeration tactic signature + whether
default tactic `-1` participated), reusing #9318's `race_default`
coverage keys across memory, saved v1 JSON, and managed v2 caches with
no schema changes.
- Outside `autotune_v2()`, `choose_one()` requests `race_default=False`
and reuses the cached winner warm and during CUDA Graph capture while
the pool is unchanged. Inside `autotune_v2()`, `choose_one()` requests
`race_default=True`, so a winner ranked with `-1` is reused warm while
one ranked without `-1` still races `-1` (in memory, after v1 JSON
reload, and after managed cache reload).
- Document the winner-coverage behavior and cross-mode `-1` guard
alongside shortlist reuse in `docs/autotuning.rst`.
- Add CPU unit tests in
`tests/cpu/autotuner/test_autotuner_tactic_coverage.py` covering
`v1`/`v2`/`managed` (in-memory and reloaded), `autotune_v2()`
omitted-default racing and included-default reuse with `-1` fastest,
mixed-mode `v1 -> v2` `rank_tactics()` and `choose_one()` (with and
without `-1`, in-memory and reloaded v1 JSON), CUDA Graph capture reuse
vs. changed-pool failure, post-preparation runner hash updates,
preparation-time pool growth, and single-runner vs. multi-runner
non-coverage.

*AI assistance note: drafted and verified with AI coding assistance;
root cause, edge cases, and tests were reviewed and verified locally.*

## 🔍 Related Issues

Follows #9289, #9790, and #9318.

## 🚀 Pull Request Checklist

Thank you for contributing to FlashInfer! Before we review your pull
request, please make sure the following items are complete.

### ✅ Pre-commit Checks

- [x] I have installed `pre-commit` by running `pip install pre-commit`
(or used your preferred method).
- [ ] I have installed the hooks with `pre-commit install`.
- [x] I have run the hooks manually with `pre-commit run --all-files`
and fixed any reported issues. (Ran `uvx pre-commit run --files
flashinfer/autotuner/autotuner.py
tests/cpu/autotuner/test_autotuner_tactic_coverage.py
docs/autotuning.rst` on `59e0a885` — all applicable hooks passed,
including whitespace/EOF/CRLF/tabs, `ruff check`, `ruff format`, `mypy`,
and `guardwords`.)

> If you are unsure about how to set up `pre-commit`, see [the
pre-commit documentation](https://pre-commit.com/).

## 🧪 Tests

- [x] Tests have been added or updated as needed.
- [x] All tests are passing (`unittest`, etc.).
- [ ] This PR requires **full-scope** CI, not targeted tests (expensive;
justify below).
Reason: Python-only autotuner change covered by CPU and autotuner tests.

Suggested CI test targets (optional; paths under `tests/`,
whitespace-separated — a starting
point for `@flashinfer-bot run <targets>` / `/bot run <targets>`,
reviewers may adjust): `tests/cpu/autotuner
tests/autotuner/test_autotuner_core.py
tests/autotuner/test_autotune_cache_v2.py`

Local validation on CPU (macOS arm64, Python 3.11.16, commit `59e0a885`
rebased onto `c4aa4891`):
- Revert verification on `origin/main` (`c4aa4891`): `pytest
tests/cpu/autotuner/test_autotuner_tactic_coverage.py` -> **12 failed,
38 passed** (all `rank_tactics(k > 1)` -> `choose_one()` warm-reuse and
capture-reuse cases fail).
- With fix (`59e0a885`):
- `pytest tests/cpu/autotuner/test_autotuner_tactic_coverage.py` -> **50
passed**
  - `pytest tests/cpu/autotuner/` -> **203 passed**
- `uvx pre-commit run --files flashinfer/autotuner/autotuner.py
tests/cpu/autotuner/test_autotuner_tactic_coverage.py
docs/autotuning.rst` -> **all applicable hooks passed**
- Not run locally: GPU CI and `cuda-python`-dependent tests under
`tests/autotuner/` (no CUDA device / `cuda-python` on local machine).

## 🔬 Experimental Track

<!-- Only for PRs submitted under the experimental policy
(CONTRIBUTING.md → "Experimental APIs and Backends").
     Leave this section untouched for normal PRs. -->

- [ ] This PR is **experimental**: it adds or changes code under
`flashinfer/experimental/` and/or an `@flashinfer_experimental_api`.
Tracking issue: #
- [ ] The tracking issue names an owner, the reason for the experimental
path, and a graduation plan with a target release.
- [ ] Core changes are limited to a thin entry point (signature, shared
validation, feature-gate check, backend selection, handoff).
- [ ] Tests live in `tests/experimental/` and were validated on the
intended hardware; a runnable example is included.
- [ ] Nothing is registered in `flashinfer/aot.py`, and no experimental
backend is reachable from `backend="auto"` without
`FLASHINFER_ALLOW_EXPERIMENTAL_AUTO_BACKENDS=1`. (Calling an
`@flashinfer_experimental_api` or naming a backend explicitly is itself
the opt-in and needs no environment variable.)
- [ ] **Test scope declared below.** The experimental CI lane runs
exactly these targets, so keep them as narrow as the change allows.

```experimental-tests
# One target per line: a directory or a file. (A pytest ::selector is not
# supported -- the sharding runner cannot consume one.) Must be under
# tests/experimental/ and must exist. Delete these comment lines and add yours, e.g.
#
#   tests/experimental/test_my_backend.py
#   tests/experimental/my_backend/
#
# Declaring the whole tree (tests/experimental/) is allowed but means every
# experimental PR pays for every other feature's tests, in every matrix cell.
```

## Reviewer Notes

- Mirrors `choose_one()`'s coverage publication
(`_ProfilingCandidates.from_runners(..., race_default=...)` computed
after `do_preparation=True` using the pre-enumeration `tactic_key`),
passing `race_default=-1 in valid_tactics` so v1-to-v1 warm/capture
reuse is preserved while `autotune_v2()` enforces `choose_one()`'s
default-tactic `-1` racing invariant via #9318's existing coverage keys.


<!-- This is an auto-generated comment: release notes by coderabbit.ai
-->
<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **Bug Fixes**
* Cached ranked tactic results can be reused after cache reloads when
the tactic pool and selection context remain unchanged.
* The tuner retunes when the tactic pool, runner signatures or order, or
preparation state changes, or when cached coverage is insufficient.
* In v2 tuning, a cached winner is reused only if the default tactic was
covered; otherwise, the default is compared first.
* Single-runner results retain their existing reuse behavior, without
candidate-coverage checks.
* Coverage from multi-runner rankings does not satisfy single-runner
selection requirements, or vice versa.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

Signed-off-by: tututu366 <liangyue3666@gmail.com>

---

<a id="hao-ai-lab-FastVideo"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [hao-ai-lab/FastVideo](https://github.com/hao-ai-lab/FastVideo)

## 仓库信息

- **描述**: A unified inference and post-training framework for accelerated video generation.
- **语言**: Python
- **星标数**: 4873
- **最后更新**: 2026-12-05T12:41:06Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="huggingface-diffusers"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [huggingface/diffusers](https://github.com/huggingface/diffusers)

## 仓库信息

- **描述**: 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch.
- **语言**: Python
- **星标数**: 35034
- **最后更新**: 2026-12-06T00:42:48Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Engine"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [modelscope/DiffSynth-Engine](https://github.com/modelscope/DiffSynth-Engine)

## 仓库信息

- **描述**: None
- **语言**: Python
- **星标数**: 430
- **最后更新**: 2026-11-25T20:48:06Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="modelscope-DiffSynth-Studio"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)

## 仓库信息

- **描述**: Enjoy the magic of Diffusion models!
- **语言**: Python
- **星标数**: 13468
- **最后更新**: 2026-12-05T20:12:29Z

## 提交统计

- **昨日提交总数**: 0

## AI分析总结

昨日无提交

---

<a id="sgl-project-sglang"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [sgl-project/sglang](https://github.com/sgl-project/sglang)

## 仓库信息

- **描述**: SGLang is a high-performance serving framework for large language models and multimodal models.
- **语言**: Python
- **星标数**: 39447
- **最后更新**: 2026-12-06T03:10:23Z

## 提交统计

- **昨日提交总数**: 51
- **提交者数量**: 24
- **主要提交者**: Tokha233, 王金旭, Chengze Fan

## AI分析总结

# SGLang 昨日提交分析（共51条）

## 1. 主要更新类型分布
- **功能新增（Feat）**：约18条，占比最高，集中在 disaggregation（PD分离）、NPU适配、diffusion模型支持、rust-server等方向
- **性能优化（Perf）**：约15条，涉及KV cache、MoE、scheduler、VAE解码等
- **Bug修复（Fix）**：约12条，覆盖 hicache、multimodal、diffusion、kernel校验等
- **测试（Test）/重构（Refactor）/CI/文档**：约6条，持续完善测试与文档质量

## 2. 关键变更点及与项目方向的关系
- **PD分离（disaggregation）是绝对重心**：包括KV校验优化（#55544）、后缀块缩放与decode radix缓存（#55452）、异步KV发送（#55455）、解码辅助输出顺序修复（#55545）、overlap decode追踪（#55446）等，直接服务于SGLang"大模型快速推理"的核心目标，提升Prefill/Decode分离部署的吞吐与稳定性。
- **多模态与Diffusion模型扩展**：新增LingBot-VLA-2.0、Nemotron 3.5 Rerank、ComfyUI量化格式加载、Wan2.2/Cosmos3 Winograd加速、LTX VAE快速路径等，体现项目从纯LLM向多模态/生成模型推理平台演进。
- **硬件生态拓展**：NPU（Ascend A2 mHC融合、DeepSeek V4 KV预算）、AMD（gfx950 JIT、MI35x基准）、NVIDIA SM120 NVFP4 Beam等，强化跨硬件推理支持。
- **rust-server成熟化**：panic恢复、请求ID长度、媒体字节预算配置、多模态布局修复，说明Rust推理服务端逐步走向生产可用。
- **可观测性提升**：/v1/loads新增未接收请求报告、retraction 503计数、PD prefill busy计数修复，为大规模集群调度提供数据支撑。

## 3. 对项目的影响与潜在意义
- PD分离链路的密集修复与优化意味着**分拆式推理架构正在进入收敛稳定期**，为生产部署铺路。
- scheduler侧的投机解码流式化（#55540）和retraction指标可显著降低**高负载下的尾延迟**并提升可观测性。
- 多模态fallback、内存预算匹配等修复提升了**端到端鲁棒性**，减少OOM与静默错误。

## 4. 值得关注的技术点
- **adler32 KV校验**的item表复用与内核输入校验，体现校验机制从正确性到性能的迭代。
- **投机解码结果从采样屏障流式传出**，是scheduler并发模型的深度优化。
- **suffix-only块缩放 + prompt-only decode radix缓存**，是对KV缓存键设计的精细重构。
- 大量Co-authored-by AI agent记录（Claude/Gemini等），反映项目已大规模采用AI辅助开发流程。

## 5. 结合README的项目发展影响
SGLang以"Fast inference for LLMs and multimodal models"为使命，本批提交从三个维度推进该目标：**性能上**通过PD分离、radix缓存、投机解码持续压榨吞吐；**广度上**覆盖diffusion/VLM/rerank与多硬件后端；**工程品质上**强化测试、CI、指标与Rust服务稳定性。整体呈现"核心推理链路精耕 + 生态边界扩张"并行的健康态势，为下一阶段生产级大规模推理服务奠定基础。

## 详细提交记录

### [291fbfc](https://github.com/sgl-project/sglang/commit/291fbfccf25aa22cf2237de75536bd8eb658bb38)

- **作者**: McZyWu
- **时间**: 2026-12-05T21:11:50Z
- **提交信息**: [Feat] [NPU] attention: Add native LIM and CopySFA KV offload (#47383)

### [6860abb](https://github.com/sgl-project/sglang/commit/6860abbd749612bdbbf4bd59a48463af6294c168)

- **作者**: Shangming Cai
- **时间**: 2026-12-05T21:00:11Z
- **提交信息**: [Feat] sgl-router: Default --chat-routing to reorg (#55467)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>

### [c3809b1](https://github.com/sgl-project/sglang/commit/c3809b1ec19fcbff0ac403f0df3fa40450e5a8cb)

- **作者**: Banruo Liu
- **时间**: 2026-12-05T20:59:57Z
- **提交信息**: [Refactor] pd: Parse Mooncake and shared legacy control messages into typed structs (#53826)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Gemini 4 Neon <176961590+gemini-code-assist[bot]@users.noreply.github.com>

### [89a07b0](https://github.com/sgl-project/sglang/commit/89a07b04d1685c6f59951e90f3d34ee10e20b25a)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:47:31Z
- **提交信息**: [Perf] scheduler: Stream a queued speculative decode result from the sampling barrier (#55540)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: fei-xx <135589532+fei-xx@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>
Co-authored-by: merrymercy <merrymercy@users.noreply.github.com>
Co-authored-by: kingsmad <kingsmad@users.noreply.github.com>
Co-authored-by: qandrew <qandrew@users.noreply.github.com>

### [7448d1b](https://github.com/sgl-project/sglang/commit/7448d1b6d056c827aacada36e0d25b2e1face296)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:47:10Z
- **提交信息**: [Fix] rust-server: Accept client request IDs up to 4096 bytes (#55546)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: fei-xx <135589532+fei-xx@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>
Co-authored-by: merrymercy <merrymercy@users.noreply.github.com>
Co-authored-by: kingsmad <kingsmad@users.noreply.github.com>

### [6fc73c7](https://github.com/sgl-project/sglang/commit/6fc73c741679196cc0f35907d6e1a2d20cccb1cb)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:46:48Z
- **提交信息**: [Test] load-snapshot: Re-send the final snapshot while polling in test_read_returns_latest (#55527)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: fei-xx <135589532+fei-xx@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>
Co-authored-by: merrymercy <merrymercy@users.noreply.github.com>

### [9cc6ce9](https://github.com/sgl-project/sglang/commit/9cc6ce946713a78f56a12569ea832c7c35c0a210)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:46:26Z
- **提交信息**: [Feat] load-report: Report requests pushed to a rank's scheduler but not yet received, in /v1/loads (#55518)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: fei-xx <135589532+fei-xx@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>
Co-authored-by: merrymercy <merrymercy@users.noreply.github.com>

### [6b76558](https://github.com/sgl-project/sglang/commit/6b76558eba2b814ebf9c7b9793eb9c09cbd58757)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:46:04Z
- **提交信息**: [Fix] scheduler: Report step time as the PD prefill busy counter again (#55487)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: fei-xx <135589532+fei-xx@users.noreply.github.com>

### [cd86fe3](https://github.com/sgl-project/sglang/commit/cd86fe36e513e05520164cf3467403fe9f27a913)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:45:42Z
- **提交信息**: [Feat] metrics: Count the requests a retraction aborts with HTTP 503 (#55460)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: fei-xx <135589532+fei-xx@users.noreply.github.com>

### [d1d8733](https://github.com/sgl-project/sglang/commit/d1d8733fb26096f6f537a43230506e5bcacf0149)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:45:21Z
- **提交信息**: [Test] [AMD] mem_cache: Skip the second-backup timing assertion on HIP (#55536)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [1860f7d](https://github.com/sgl-project/sglang/commit/1860f7d6efe2906914aea682aaffc3322cf65b0f)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:45:06Z
- **提交信息**: [Fix] kernels: Refuse adler32_items_checksum inputs its kernel would misread (#55547)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [5e3ce43](https://github.com/sgl-project/sglang/commit/5e3ce43bb44bda11f0680460ad2c1b2b7d0336a4)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:43:17Z
- **提交信息**: [Perf] disaggregation: Build the KV checksum's item tables once and read items in pieces (#55544)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Lu Fang <30275821+houseroad@users.noreply.github.com>
Co-authored-by: Shiyan Deng <20773414+842974287@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>
Co-authored-by: qandrew <qandrew@users.noreply.github.com>
Co-authored-by: smitkadvani <smitkadvani@users.noreply.github.com>

### [4ce5e71](https://github.com/sgl-project/sglang/commit/4ce5e7140638a63ecc7ac095d7e9b3c64147bce3)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:41:41Z
- **提交信息**: [Feat] disaggregation: Suffix-only block scales and a prompt-only decode radix cache (#55452)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Lu Fang <30275821+houseroad@users.noreply.github.com>
Co-authored-by: Shiyan Deng <20773414+842974287@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>
Co-authored-by: qandrew <qandrew@users.noreply.github.com>
Co-authored-by: smitkadvani <smitkadvani@users.noreply.github.com>

### [4969643](https://github.com/sgl-project/sglang/commit/49696439c3584f87f421f8ae8810ec894aa99b54)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:41:20Z
- **提交信息**: [Fix] pd: Send the last KV after the step's auxiliary output, and write each decode aux row from one prefill rank (#55545)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Lu Fang <30275821+houseroad@users.noreply.github.com>
Co-authored-by: Shiyan Deng <20773414+842974287@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>
Co-authored-by: qandrew <qandrew@users.noreply.github.com>

### [347fcc0](https://github.com/sgl-project/sglang/commit/347fcc0a890afbb5de711da2b40f31371fb8656b)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:41:00Z
- **提交信息**: [Perf] pd: Let a sharded KV sender take prefill send indices asynchronously (#55455)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Lu Fang <30275821+houseroad@users.noreply.github.com>
Co-authored-by: Shiyan Deng <20773414+842974287@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>
Co-authored-by: metamergebot <324680979+metamergebot@users.noreply.github.com>
Co-authored-by: ZYHowell <ZYHowell@users.noreply.github.com>

### [d186253](https://github.com/sgl-project/sglang/commit/d18625315039bd086b5a3d2db31d7ce56ae92e99)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:40:38Z
- **提交信息**: [Perf] mem_cache: Hand a capped radix key to the Rust tree core as a view (#55450)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Lu Fang <30275821+houseroad@users.noreply.github.com>
Co-authored-by: Shiyan Deng <20773414+842974287@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [fa5b80b](https://github.com/sgl-project/sglang/commit/fa5b80b278e39ecc7d71b9b48fa26dbf47949d18)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:40:17Z
- **提交信息**: [Feat] mem_cache: Name the pool config class a KVCacheConfigurator builds (#55447)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Lu Fang <30275821+houseroad@users.noreply.github.com>
Co-authored-by: Shiyan Deng <20773414+842974287@users.noreply.github.com>

### [ee13813](https://github.com/sgl-project/sglang/commit/ee138137bf085c8ce7e1c2b033ff80c47bc12932)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:39:53Z
- **提交信息**: [Fix] hicache: Order frees that act at once behind write-back copies (#54292)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [158debe](https://github.com/sgl-project/sglang/commit/158debeb659c4e6c76f34011afb27720e7b69de6)

- **作者**: metamergebot
- **时间**: 2026-12-05T20:39:38Z
- **提交信息**: [Fix] mem_cache: Copy a retraction backup's in-flight page after the forward, without a host wait (#54289)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: Jialin <Jialin@users.noreply.github.com>

### [79969d1](https://github.com/sgl-project/sglang/commit/79969d18d0ea672f82401a5d13bba7d676a584d6)

- **作者**: rystewart-nvidia
- **时间**: 2026-12-05T18:30:33Z
- **提交信息**: [Feat] VLM/model: Support Nemotron 3.5 Rerank multimodal reranking (#47340)

Signed-off-by: Ryan Stewart <rystewart@nvidia.com>
Co-authored-by: Po-Han Huang (NVIDIA) <53919306+nvpohanh@users.noreply.github.com>
Co-authored-by: Po-Han Huang <pohanh@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [efd297e](https://github.com/sgl-project/sglang/commit/efd297e9017499404db5a1ced1e00d439a76057d)

- **作者**: Mick
- **时间**: 2026-12-05T18:29:32Z
- **提交信息**: [Fix] hicache: Isolate the media hash extension from token-only builds (#55598)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [a74e5cf](https://github.com/sgl-project/sglang/commit/a74e5cf9b1859e3a5f03a1da5c13f9333e954231)

- **作者**: Mick
- **时间**: 2026-12-05T18:27:28Z
- **提交信息**: [Fix] diffusion: Pass a single generate prompt to sampling params as a string (#55627)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [cac0ddf](https://github.com/sgl-project/sglang/commit/cac0ddf0487496f9e3c558b8d243e5524e588294)

- **作者**: yuyu5333
- **时间**: 2026-12-05T18:13:13Z
- **提交信息**: [Feat] diffusion/model: Support LingBot-VLA-2.0 (#55265)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [dcf67c0](https://github.com/sgl-project/sglang/commit/dcf67c0a34db213ac76c1e9ed4183c4a0bfb1db6)

- **作者**: Mick
- **时间**: 2026-12-05T18:10:03Z
- **提交信息**: [Perf] [NVIDIA] diffusion: Exchange Ulysses Q/K/V in the attention backend's own format (#55143)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [8f3013b](https://github.com/sgl-project/sglang/commit/8f3013bd34d996f1a51c30816cce637768c26abb)

- **作者**: Mick
- **时间**: 2026-12-05T18:08:59Z
- **提交信息**: [Perf] VLM: Hash large feature leaves on all cores (#55539)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [59920e7](https://github.com/sgl-project/sglang/commit/59920e742c9af24fb88b413c12577d882e5c4a8a)

- **作者**: sieuchuoi
- **时间**: 2026-12-05T18:07:28Z
- **提交信息**: [Fix] multimodal: Fall back to CPU reliably when image preprocessing runs out of GPU memory (#52230)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4d2b0ae](https://github.com/sgl-project/sglang/commit/4d2b0aea4af1b3d2b7e90c10a46c6e07382c3a4d)

- **作者**: Bingxu Chen
- **时间**: 2026-12-05T13:52:50Z
- **提交信息**: [CI] [AMD] nightly-benchmark: Add a daily fixed-length serving benchmark for Qwen3.5 on MI35x (#54380)

Co-authored-by: Michael <13900043+michaelzhang-ai@users.noreply.github.com>
Co-authored-by: Claude <noreply@anthropic.com>

### [2b71d22](https://github.com/sgl-project/sglang/commit/2b71d22d6a0acd96b045d87c8e71de2c1cc9a4a7)

- **作者**: Kaixing Wu
- **时间**: 2026-12-05T11:15:39Z
- **提交信息**: [Feat] [NVIDIA] beam: Serve NVFP4 Beam on RTX PRO 6000 (SM120) (#52910)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Jimmy Shong <69131491+Jiminator@users.noreply.github.com>
Co-authored-by: root <oss-tog-usc8-a@reflectionai-gpu-platform.iam.gserviceaccount.com>

### [3571abd](https://github.com/sgl-project/sglang/commit/3571abd8b2465977759348b441e0fcc896209b06)

- **作者**: Xiaoyu Zhang
- **时间**: 2026-12-05T09:52:20Z
- **提交信息**: [Test] gemma4: Give the AR fusion final-site check the ld_reduce rounding bound (#55519)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [22a8bda](https://github.com/sgl-project/sglang/commit/22a8bda2c80b847d6b142f38333ee7be4d7779da)

- **作者**: sglang-bot
- **时间**: 2026-12-05T09:25:46Z
- **提交信息**: [Chore] ci: Update test est_time values (#53957)

Co-authored-by: sglang-bot <sglang-bot@users.noreply.github.com>
Co-authored-by: sglang-bot <232288953+sglang-bot@users.noreply.github.com>

### [f05567e](https://github.com/sgl-project/sglang/commit/f05567e4cf5a655aa3b903432426b3534eadc524)

- **作者**: Xinyuan Tong
- **时间**: 2026-12-05T07:41:39Z
- **提交信息**: [Doc] cookbook: Use --reasoning-parser auto and --tool-call-parser auto for Qwen4-35B-A3B (#55222)

### [5726ab3](https://github.com/sgl-project/sglang/commit/5726ab3906cd8eb4afdf826631aee36f008b99e7)

- **作者**: metamergebot
- **时间**: 2026-12-05T06:09:49Z
- **提交信息**: [Feat] disaggregation: Trace the phases of the overlap decode loop under detailed annotations (#55446)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: qandrew <qandrew@users.noreply.github.com>

### [48b2a5a](https://github.com/sgl-project/sglang/commit/48b2a5adf633d0f84c4fcc1481f5c8e001d25623)

- **作者**: Aleksi Vesanto
- **时间**: 2026-12-05T05:57:43Z
- **提交信息**: [Feat] quantization: Route named layers to a second online quantization format (#48900)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [67c0344](https://github.com/sgl-project/sglang/commit/67c03441fd1d2d4adccb6c4c1a2f427751997d14)

- **作者**: Mick
- **时间**: 2026-12-05T05:52:05Z
- **提交信息**: [Fix] Diffusion: avoid unnecessary communication setup on single-GPU workers (#55433)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

### [d41c75c](https://github.com/sgl-project/sglang/commit/d41c75c4ea15a2b3b8afa2653f3c8dace6d373cc)

- **作者**: LeNeLeNeWo
- **时间**: 2026-12-05T05:22:42Z
- **提交信息**: [Perf] [SM90] gpt_oss: Use Marlin MXFP4 MoE runner and support block-sharded TP (#54712)

Signed-off-by: LeNeLeNeWo <131520790+LeNeLeNeWo@users.noreply.github.com>

### [4769b52](https://github.com/sgl-project/sglang/commit/4769b52701b5b3b2546f1fd8ea777a35724574e0)

- **作者**: Chunan Zeng
- **时间**: 2026-12-05T05:19:49Z
- **提交信息**: [Doc] cookbook: Pin MiniMax-M3.1 MSA install to the Dockerfile's MSA_COMMIT (#55451)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e2819c2](https://github.com/sgl-project/sglang/commit/e2819c2a2ff7654db760035904a91df8b121ba4c)

- **作者**: metamergebot
- **时间**: 2026-12-05T04:50:00Z
- **提交信息**: [Perf] scheduler: Skip the multimodal materialization-error gather on a one-rank group (#55445)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>

### [fd42f76](https://github.com/sgl-project/sglang/commit/fd42f76c3dddea5387e58e8045846c8fd6304980)

- **作者**: Shuwen Wang
- **时间**: 2026-12-05T03:37:51Z
- **提交信息**: [Fix] test: Stub the ShardQ bounds helper in the DSA eager metadata test (#55431)

### [4010566](https://github.com/sgl-project/sglang/commit/4010566f99d497b5815d6ca862da52e92461657e)

- **作者**: Shuwen Wang
- **时间**: 2026-12-05T03:34:55Z
- **提交信息**: [Refactor] hisparse: Share the allocator extend, last-loc and free paths in the base class (#53505)

### [5c750e6](https://github.com/sgl-project/sglang/commit/5c750e673206fad8a324f62dd540ee899c1c5739)

- **作者**: lilDss
- **时间**: 2026-12-05T02:30:52Z
- **提交信息**: [Fix] [NPU] kvcache: Match DeepSeek V4 pool budget to physical allocations (#52991)

Co-authored-by: xiang <xiang@xiangdeMacBook-Pro.local>

### [77a05c7](https://github.com/sgl-project/sglang/commit/77a05c70cf7c3ba34d9ddf29439d6718624fbf15)

- **作者**: Jensen
- **时间**: 2026-12-05T02:10:54Z
- **提交信息**: [Feat] [NPU] mHC: Use the fused mHC post kernel for DeepSeek V4.1 on Ascend A2 (#55393)

### [e44c7a1](https://github.com/sgl-project/sglang/commit/e44c7a11b75e87618b56f12b4c25f69f85bddab9)

- **作者**: 王金旭
- **时间**: 2026-12-05T02:05:15Z
- **提交信息**: [Perf] moe: Add H200 block-FP8 MoE configs for GLM-5.3-Flash TP8 (#52739)

### [b23aed1](https://github.com/sgl-project/sglang/commit/b23aed173d7ec64dde6d42449f1ac52e848e3bcc)

- **作者**: Pinjie Xu
- **时间**: 2026-12-05T01:59:40Z
- **提交信息**: [Perf] diffusion: Accelerate Wan2.2 and Cosmos3 VAE decoding with Winograd Conv3D (#52310)

### [9e4452e](https://github.com/sgl-project/sglang/commit/9e4452e2c9e26cda92054cbe019ab059f307e19d)

- **作者**: Chengze Fan
- **时间**: 2026-12-05T01:33:51Z
- **提交信息**: [Refactor] [AMD] kda: Use the native SGLang JIT loader on gfx950 (#54953)

Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Alex Nails <alex.nails@radixark.ai>

### [a0a22b9](https://github.com/sgl-project/sglang/commit/a0a22b90a196a3d0b6b3bd048a7cf55f48bff2c1)

- **作者**: Ruilin Gao
- **时间**: 2026-12-05T01:27:25Z
- **提交信息**: [Perf] diffusion/ltx: Bit-exact LTX video VAE decode fast paths (#52595)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Xiaoyu Zhang <1182563586@qq.com>
Co-authored-by: Mick <mickjagger19@icloud.com>

### [e6c8666](https://github.com/sgl-project/sglang/commit/e6c86665c8ab52bda185d86c2bc6458d4e2b92c3)

- **作者**: Chunan Zeng
- **时间**: 2026-12-05T00:29:35Z
- **提交信息**: [Perf] minimax-m3: Leave SMs for the shared experts forked beside MegaMoE (#51606)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4dde9db](https://github.com/sgl-project/sglang/commit/4dde9dbac16f99947a4e62a719192b4056a2b5d1)

- **作者**: metamergebot
- **时间**: 2026-12-05T00:25:00Z
- **提交信息**: [Feat] rust-server: Catch runtime thread panics: 503 health on a thread death, teardown on a singleton stage, 500 on a caught request panic (#55453)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [257ac68](https://github.com/sgl-project/sglang/commit/257ac68a601bf59fb306e0147e159827aef2f3d3)

- **作者**: metamergebot
- **时间**: 2026-12-05T00:24:45Z
- **提交信息**: [Fix] rust-server: Lay out unpublished multimodal features as the worker would (#55448)

Co-authored-by: Lianmin Zheng <lianminzheng@gmail.com>
Co-authored-by: shodoco <shodoco@users.noreply.github.com>

### [6aa105e](https://github.com/sgl-project/sglang/commit/6aa105e4119e2dec493f334597bd9c7485c3109a)

- **作者**: metamergebot
- **时间**: 2026-12-05T00:24:33Z
- **提交信息**: [Feat] rust-server: Make the per-request media byte budget configurable (#54580)

Co-authored-by: metamergebot <metamergebot@users.noreply.github.com>
Co-authored-by: kingsmad <kingsmad@users.noreply.github.com>

### [fffbd14](https://github.com/sgl-project/sglang/commit/fffbd1455525cac67e030dca42217b00e83fdf56)

- **作者**: Mick
- **时间**: 2026-12-05T00:22:25Z
- **提交信息**: [Feat] diffusion: Load ComfyUI fp8_scaled and fp8_e4m3fn transformer files (#55208)

Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [e51b5a2](https://github.com/sgl-project/sglang/commit/e51b5a2783bb1fddbdd89ac41c8202807be6ad27)

- **作者**: Tokha233
- **时间**: 2026-12-05T00:16:47Z
- **提交信息**: [Fix] diffusion: Load only the requested quantization backend (#42249)

Signed-off-by: Tokha233 <61346912+Tokha233@users.noreply.github.com>
Co-authored-by: Mick Qian <mickqian@users.noreply.github.com>

---

<a id="vipshop-cache-dit"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [vipshop/cache-dit](https://github.com/vipshop/cache-dit)

## 仓库信息

- **描述**: A PyTorch-native inference engine with cache, parallelism, quantization and cpu offload for DiTs.
- **语言**: Python
- **星标数**: 1316
- **最后更新**: 2026-12-03T17:46:31Z

## 提交统计

- **昨日提交总数**: 3
- **提交者数量**: 2
- **主要提交者**: Butterfingrz, DefTruth

## AI分析总结

## 提交分析总结

### 1. 主要更新类型
本次提交为**代码格式修复（style）**，属于工具链/规范维护类变更，不涉及功能、性能或文档层面的实质改动。

### 2. 关键变更点及与项目方向的关系
- 对 `src/cache_dit/distributed/communicate/head_chunk.py` 中 `wait_o()` 的槽位赋值三元表达式进行重新格式化，以满足 `yapf==0.40.2` 的 pre-commit 检查。
- 该修复直接跟进前一批提交（#1476，修复 head-chunk 显存泄漏并强制执行旁路守卫），说明分布式通信模块近期正经历密集迭代。
- 格式修复本身不改变逻辑，但确保了 CI/代码质量门禁的通过，属于 cache-dit 作为**PyTorch 原生 DiT 推理引擎**在分布式并行能力上持续打磨的配套工程动作。

### 3. 对项目的影响和潜在意义
- **正面影响**：保持 pre-commit 钩子和 CI 绿灯，避免格式问题阻塞后续合并，降低维护成本。
- **潜在意义**：与 #1476 合并来看，团队对 head-chunk 通信路径的**正确性（显存泄漏）和安全性（bypass 守卫）**关注度显著提升，这正是项目 README 强调的"Cache + 并行 + 量化 + CPU 卸载"中**并行（Parallelism）**能力的核心链路。格式跟进说明该模块仍在活跃维护期，短期内可能还会有配套优化。

### 4. 值得关注的技术点
- **head-chunk 通信机制**：作为分布式注意力分块通信的关键实现，其显存管理（NCCL pack）和守卫逻辑的修复意味着该路径此前存在资源浪费风险，对长序列/大模型推理场景尤为重要。
- **yapf 版本锁定**：项目明确使用 `yapf==0.40.2`，版本差异会直接导致格式检查失败，说明团队对代码风格一致性有严格约束。
- **提交链结构**：一次 bug 修复（#1476）紧跟一次格式修复（#1477），反映出新贡献者在大型分布式代码库中协作时的典型工作流。

### 5. 对项目发展的整体影响
cache-dit 的目标是提供功能完备的 DiT 推理引擎，分布式通信模块的稳定性和显存效率直接决定引擎在多卡环境下的可用性。本次提交虽然只是格式层面，但它所在的提交链表明：项目正通过**社区贡献（外部 PR）+ 严格 CI 规范**的模式，逐步加固 head-chunk 并行路径的工程质量。这类"小步快跑"的维护型提交有助于在不引入回归风险的前提下，为后续更重大的性能或功能演进打下干净的代码基础，符合项目持续推进推理效率与易用性的发展方向。

## 详细提交记录

### [f2a8ecd](https://github.com/vipshop/cache-dit/commit/f2a8ecd5fe886a27455bfb4dc77bde53af021700)

- **作者**: DefTruth
- **时间**: 2026-12-05T08:39:51Z
- **提交信息**: Merge pull request #1477 from Butterfingrz/fix/head-chunk-pre-commit

style(distributed): fix yapf formatting in head_chunk.py

### [37cb69f](https://github.com/vipshop/cache-dit/commit/37cb69fc631daaef693b340d26834420aecc9537)

- **作者**: Butterfingrz
- **时间**: 2026-12-05T07:50:47Z
- **提交信息**: style(distributed): fix yapf formatting in head_chunk.py

Reformat the wait_o() slot assignment ternary in src/cache_dit/distributed/communicate/head_chunk.py to satisfy the yapf==0.40.2 pre-commit check after #1476 (ae0a759e).

Signed-off-by: Butterfingrz <13524387014@163.com>

### [ae0a759](https://github.com/vipshop/cache-dit/commit/ae0a759e504d864197662dac0f7901d51a41b532)

- **作者**: DefTruth
- **时间**: 2026-12-05T03:28:00Z
- **提交信息**: Merge pull request #1476 from Butterfingrz/fix/head-chunk-nccl-pack-and-guards

fix(distributed): fix head-chunk VRAM leak and enforce bypass guards

---

<a id="vllm-project-vllm"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [vllm-project/vllm](https://github.com/vllm-project/vllm)

## 仓库信息

- **描述**: A high-throughput and memory-efficient inference and serving engine for LLMs
- **语言**: Python
- **星标数**: 98276
- **最后更新**: 2026-12-06T02:09:54Z

## 提交统计

- **昨日提交总数**: 48
- **提交者数量**: 41
- **主要提交者**: Johnson, Jason, Tim002

## AI分析总结

# vLLM 昨日提交分析（48条）

## 1. 主要更新类型
- **性能优化**：约 14 条（30%），占比最高，涉及 Qwen4/HiSparse/Kim i等模型内核与调度优化
- **Bug修复**：约 16 条（35%），涵盖核心调度、多模态、RL、Sleep Mode、编译告警等
- **功能新增/支持**：约 12 条（25%），如 Qwen4 MoE on XPU、ReplaySSM、RL权重传输后端、HY4配方等
- **重构与CI**：约 6 条，包括清理死代码、CI稳定性修复、ROCm测试扩容
- 文档更新类提交为零

## 2. 关键变更点及与项目方向的关系
- **多硬件生态持续扩张**：ROCm/AMD（约10条）、Intel XPU（3条）、CPU、RDNA GPU 等提交密集，体现"cheap LLM serving for everyone"的普惠目标，降低对单一NVIDIA平台的依赖。
- **新模型与新架构落地**：Qwen4系列（MoE、MTP、量化、Triton/WMMA内核）、Kimi K3 序列并行、HY4 Flash、Nemotron-3.5-Transcribe、DeepSeek MoE 等，直接扩展 vLLM 支持的前沿模型面。
- **投机解码与并行能力深化**：MRV2 drafter同步、HiSparse 稀疏MLA的TP分片、HY4自适应验证、序列并行+流水并行组合，服务于降低推理延迟的主线。
- **调度与内存健壮性**：KV connector 的 TP切分规格化、MultiprocExecutor RPC 过期响应丢弃、外部编码器缓存准入、跨DP预填充成本调度，强化 serving 平台的稳定性与吞吐。

## 3. 对项目的影响和潜在意义
- **性能天花板持续抬升**：如 block-FP8 量化与 RMSNorm 融合、HC组合归一化 kernel、直接权重重载默认开启，均能降低端到端延迟与重载开销，契合"fast"承诺。
- **平台可靠性提升**：Sleep Mode 的 cudaHostAlloc、stale RPC 丢弃、prompt截断保留等修复，减少生产环境的隐蔽故障。
- **硬件多元化降低了部署门槛**，有助于 vLLM 在数据中心（B200/MI355/DGX Spark）与边缘（RDNA3、XPU）同时扩展用户群。
- 大量 CI flaky 修复说明项目正为更严格的持续集成做准备，保障高频合入下的质量。

## 4. 值得关注的技术点
- **NIXL/多级KV抽象**：drafter等待机制、单 NIXL agent 跨弹性EP复用、spec-driven TP切分，指向统一的分布式KV/传输层设计。
- **量化谱系扩展**：NVFP4、MXFP4、int8 lm_head、fp8_per_channel 等覆盖多厂商，显示量化正成为默认路径而非特例。
- **AI辅助开发痕迹明显**：近半数提交含 Claude/Cursor/Codex 等 co-author，反映 vLLM 已大规模采用 agent 辅助开发流程，也提示社区治理需关注此类贡献的审核。
- **Mamba/SSM 路径**：ReplaySSM 支持与 prefix_cache 限制说明混合架构推理正在收敛接口。

## 5. 结合README背景的项目发展影响
README 定位 vLLM 为"人人可用的简单、快速、廉价的 LLM 服务"。本批提交从三个维度强化这一愿景：**速度**（内核融合、投机解码、HiSparse、并行扩展）、**廉价**（量化、权重直载、CPU/ROCm/XPU低成本硬件路径）、**简单/可靠**（调度修复、CI稳定、Sleep Mode健壮性）。整体看，项目正从"功能覆盖竞赛"转向"多硬件性能调优 + 核心调度正确性"的双轨深耕，同时通过配方（Recipe）类提交降低用户部署复杂模型的门槛，进一步兑现普惠服务的承诺。这些变更共同推动 vLLM 在保持模型覆盖面的同时，向生产级 serving 平台成熟化迈进。

## 详细提交记录

### [eebc075](https://github.com/vllm-project/vllm/commit/eebc0751f7486942ff769b51d7a6acdb30ad851c)

- **作者**: Alberto Massidda
- **时间**: 2026-12-05T22:40:56Z
- **提交信息**: [Core][MRV2] Make the step output wait for the drafter on KV producers and receivers (#69905)

Signed-off-by: Alberto Massidda <amassidda@nvidia.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Alberto Massidda <amassidda@nvidia.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>

### [9f26a45](https://github.com/vllm-project/vllm/commit/9f26a453e4e7ff2df3809611e01c27b01978b6c7)

- **作者**: Jason
- **时间**: 2026-12-05T22:39:48Z
- **提交信息**: [Bugfix] Fix DeepSeek MoE sequence-parallel layout tracking (#50691)

Signed-off-by: wsyjh8 <wsyjh8@gmail.com>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [4de1ead](https://github.com/vllm-project/vllm/commit/4de1ead663faacfcc66182298a3edb68b678f785)

- **作者**: Dongji Gao
- **时间**: 2026-12-05T22:07:11Z
- **提交信息**: [Model] Nemotron-3.5-Transcribe: support ReplaySSM (#65520)

Signed-off-by: Dongji Gao <dongjig@nvidia.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>

### [5d2b854](https://github.com/vllm-project/vllm/commit/5d2b8545e8124be901a15d9944712e072b087175)

- **作者**: stefankoncarevic
- **时间**: 2026-12-05T21:44:16Z
- **提交信息**: [Bugfix][EPLB] Share one NIXL agent per worker across elastic EP reconfigurations, enable MI355 scaling test (#63134)

Signed-off-by: Stefan Koncarevic <Stefan.Koncarevic@amd.com>
Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: Cursor <cursoragent@cursor.com>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [16d57e9](https://github.com/vllm-project/vllm/commit/16d57e9e7d2d5457a5b29bacac00e422a5ed405c)

- **作者**: afriedri-amd
- **时间**: 2026-12-05T21:33:18Z
- **提交信息**: [ROCm][Bugfix] Stop probing Mooncake EP on ROCm and shorten optional-import warnings (#71398)

Signed-off-by: Andy Friedrich <afriedri@amd.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [a8dd4f5](https://github.com/vllm-project/vllm/commit/a8dd4f53748aefbb15bed9feea07d015ae097224)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-05T21:21:30Z
- **提交信息**: [Bugfix][Hy4] Fix out-of-bounds M-RoPE read while capturing breakable CUDA graphs (#70926)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [ed4d5bd](https://github.com/vllm-project/vllm/commit/ed4d5bd3b6b6de0611adafb27a251a0eeed5e641)

- **作者**: djramic
- **时间**: 2026-12-05T21:15:54Z
- **提交信息**: [CI] Fix flaky test_add_lora on ROCm by measuring the preloaded run more than once (#71941)

Signed-off-by: Djordje Ramic <djoramic@amd.com>
Signed-off-by: Andreas Karatzas <andreas.karatzas@protonmail.com>
Co-authored-by: Andreas Karatzas <andreas.karatzas@protonmail.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Andreas Karatzas <akaratza@amd.com>

### [82a7402](https://github.com/vllm-project/vllm/commit/82a7402f3417611283db1d3cbb8b06e8e55b71e3)

- **作者**: Mirza Halilčević
- **时间**: 2026-12-05T21:13:47Z
- **提交信息**: [Bugfix][CI] Exclude Pixtral image layout tokens from the multimodal PPL (#71915)

Signed-off-by: Mirza Halilcevic <mirza.halilcevic@amd.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [fa5edca](https://github.com/vllm-project/vllm/commit/fa5edca2ecbfb6358c1548713c8c9704d44a5943)

- **作者**: Andreas Karatzas
- **时间**: 2026-12-05T20:49:58Z
- **提交信息**: [CI][ROCm] Spawn the HiSparse E2E tests on ROCm (#71949)

Signed-off-by: Andreas Karatzas <akaratza@amd.com>
Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2dffb15](https://github.com/vllm-project/vllm/commit/2dffb15734dbb4cc53090790da9d0536f346e02e)

- **作者**: JartX
- **时间**: 2026-12-05T20:09:11Z
- **提交信息**: [Perf][ROCm] RDNA3 W4A16 MoE: WMMA path for prefill (#72089)

Signed-off-by: JartX <sagformas@epdcenter.es>

### [281bfa5](https://github.com/vllm-project/vllm/commit/281bfa5e317d9d821582b712efc3c2cb8959caaa)

- **作者**: zhanqiuhu
- **时间**: 2026-12-05T16:51:40Z
- **提交信息**: [KV Connector] Spec-driven TP slicing for NIXL (#67559)

Signed-off-by: Zhanqiu Hu <zhu@redhat.com>
Signed-off-by: Lucas Wilkinson <lwilkins@redhat.com>
Signed-off-by: NickLucche <nicolo.lucchesi@mistral.ai>
Signed-off-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: Lucas Wilkinson <lwilkins@redhat.com>
Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
Co-authored-by: NickLucche <nicolo.lucchesi@mistral.ai>
Co-authored-by: Lucas Wilkinson <lwilkinson@neuralmagic.com>
Co-authored-by: Lucas Wilkinson <LucasWilkinson@users.noreply.github.com>

### [a6e8799](https://github.com/vllm-project/vllm/commit/a6e87997b5ae45214ec82fc8809ea1ed859579a3)

- **作者**: Zohaib Moti
- **时间**: 2026-12-05T15:57:49Z
- **提交信息**: [ROCm][Quantization] Add int8 lm_head quantization (per-channel and per-group-32) for RDNA (gfx11/gfx12) (#63402)

Signed-off-by: Zohaib Moti <zohaib.moti@amd.com>
Co-authored-by: Douglas Lehr <91553416+dllehr-amd@users.noreply.github.com>

### [43dbbf4](https://github.com/vllm-project/vllm/commit/43dbbf4cd56b09ace2358cd6e41d59af17696f39)

- **作者**: Nils Matteson
- **时间**: 2026-12-05T15:25:50Z
- **提交信息**: [Bugfix][SleepMode] Allocate CPU backups with cudaHostAlloc (#72037)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Signed-off-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f3698f2](https://github.com/vllm-project/vllm/commit/f3698f2ce752070a6d31f771201b669003eed128)

- **作者**: Tony Lin
- **时间**: 2026-12-05T14:38:32Z
- **提交信息**: [Qwen4][XPU] Enable Qwen4 MoE (#71866)

Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Kaloyan Naumov <knaumov@gmail.com>
Co-authored-by: zhaohb <hongbo.zhao@intel.com>

### [a577756](https://github.com/vllm-project/vllm/commit/a5777563e98fe4d2684d9e088d97866af3d9a35b)

- **作者**: Jiangyun Zhu
- **时间**: 2026-12-05T14:37:02Z
- **提交信息**: [Core][Mamba] Restrict prefix_cache_retention_interval to 0 or None for Mamba models (#72081)

Signed-off-by: zjy0516 <riverclouds.zhu@qq.com>
Co-authored-by: Antigravity <noreply@google.com>

### [17a3cc0](https://github.com/vllm-project/vllm/commit/17a3cc0d67c5a38a2b4ab642bcbe02c18fc26203)

- **作者**: yeshihai
- **时间**: 2026-12-05T14:25:34Z
- **提交信息**: [Perf][HiSparse] Token-sharded sparse-MLA prefill under TP (#67510)

Signed-off-by: yeshihai <71063616+yeshihai@users.noreply.github.com>
Signed-off-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Matthew Bonanni <mbonanni@redhat.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d71eef0](https://github.com/vllm-project/vllm/commit/d71eef0cbbb80b219e62ebf96f2dbb398f8a507c)

- **作者**: Ata
- **时间**: 2026-12-05T14:24:31Z
- **提交信息**: [HY4 Flash] Capability 12 (DGX Spark) attention and ModelOpt NVFP4 experts (#68387)

Signed-off-by: atakann <17346304+atakann@users.noreply.github.com>
Signed-off-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: atakann <17346304+atakann@users.noreply.github.com>
Co-authored-by: hcl <7755017+hclsys@users.noreply.github.com>
Co-authored-by: Tony Lin <tony.lin@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [2503f10](https://github.com/vllm-project/vllm/commit/2503f10dbfcebf17e3234bab4c2928d9655344f2)

- **作者**: Wentao Ye
- **时间**: 2026-12-05T14:12:43Z
- **提交信息**: [Refactor] Remove dead code in models (#71884)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f279912](https://github.com/vllm-project/vllm/commit/f2799125246c7680bbb0a32a95b64c074f77148f)

- **作者**: Thien Tran
- **时间**: 2026-12-05T13:40:31Z
- **提交信息**: [Perf][Qwen4Exp] One tile per stream and scalar injection in hc_combine_norm (#72079)

Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: RunguoLi <li19107254665@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0905896](https://github.com/vllm-project/vllm/commit/0905896b6656eb0669771b5ef999c44a6e74a77b)

- **作者**: Aaron Hao
- **时间**: 2026-12-05T12:13:48Z
- **提交信息**: [RL] Add an inproc weight transfer backend for in-process trainers (#71809)

Signed-off-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Aaron Hao <hao-aaron@users.noreply.github.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: aoshen02 <aoshen@inferact.ai>

### [9bd76c4](https://github.com/vllm-project/vllm/commit/9bd76c462acfcf2dae767a5f6c5121126ecbb9d6)

- **作者**: Wentao Ye
- **时间**: 2026-12-05T11:54:45Z
- **提交信息**: [Compile] Fix compile warning `csrc/hy_v4_ihc_kernels.cu` (#70894)

Signed-off-by: yewentao256 <zhyanwentao@126.com>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [d02d1cd](https://github.com/vllm-project/vllm/commit/d02d1cd7856b927d843f856dda35bfe533914c08)

- **作者**: Sherif Waly
- **时间**: 2026-12-05T11:37:56Z
- **提交信息**: [Feature][AuxOutput] Allow routed experts with decode context parallelism (#70954)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>
Co-authored-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [943e6dd](https://github.com/vllm-project/vllm/commit/943e6dd49315e5d4329ef7e8df555a1f57af3633)

- **作者**: LDD19
- **时间**: 2026-12-05T11:02:11Z
- **提交信息**: [Perf][Qwen4Exp] Use the Triton HC up+gate-mix kernel on SM8x from 32 tokens (#71906)

Signed-off-by: LDD19 <contact@liquidateme.me>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>

### [68a112a](https://github.com/vllm-project/vllm/commit/68a112a427a1fce0dfd9448b6ace7e43ba76e5d2)

- **作者**: LinG
- **时间**: 2026-12-05T11:01:19Z
- **提交信息**: [Recipe] Qwen4-35B-A3B: verify B200 (#72007)

Signed-off-by: LinG <notch5370@gmail.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [f065fb6](https://github.com/vllm-project/vllm/commit/f065fb601f2c29f7e8257b85334f11a819f4cbb4)

- **作者**: Johnson
- **时间**: 2026-12-05T10:44:43Z
- **提交信息**: [Perf] Qwen3.5: fuse block-FP8 (group-128) input quant into the input RMSNorm (#70028)

Signed-off-by: Johnsonms <lizhaofu@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [c5228f7](https://github.com/vllm-project/vllm/commit/c5228f79c1589eeca6e6b7f2ca90ac8fa4067d3d)

- **作者**: Ylean
- **时间**: 2026-12-05T10:38:18Z
- **提交信息**: [Bugfix][Multimodal] Normalize direct image inputs consistently (#72025)

Signed-off-by: Ylean <61880605+Woolgathererer@users.noreply.github.com>

### [f5a4f7d](https://github.com/vllm-project/vllm/commit/f5a4f7dd22f8dffb19d42c4c47365b21b886e2b0)

- **作者**: Nils Matteson
- **时间**: 2026-12-05T09:47:20Z
- **提交信息**: [Bugfix] Honor --disable-custom-all-reduce in MiniMax fused MoE finalize (#71959)

Signed-off-by: Nils Matteson <nils@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [8eb329d](https://github.com/vllm-project/vllm/commit/8eb329d25d5c33af3a7438f5b367b77cba58f54f)

- **作者**: aoshen02
- **时间**: 2026-12-05T09:36:00Z
- **提交信息**: [Perf][Model Loader] Enable direct weight reload by default in VLLM_RELOAD_MODE=auto (#71565)

Signed-off-by: aoshen02 <aoshen@inferact.ai>

### [ab24654](https://github.com/vllm-project/vllm/commit/ab246542c1d5d56376ac2d13c158279b8fd8b412)

- **作者**: David Cheung
- **时间**: 2026-12-05T09:26:43Z
- **提交信息**: [Kernel] Update DeepGEMM commit (#71810)

Signed-off-by: David Cheung <d7cheung@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: yifanFengg <evanfengff@gmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1c6a23c](https://github.com/vllm-project/vllm/commit/1c6a23c270ec8278efe23a0bdec04487c4718e5a)

- **作者**: Sahil Kadadekar
- **时间**: 2026-12-05T09:06:14Z
- **提交信息**: [Perf][CPU] Save Gated DeltaNet checkpoints during BF16 prefill (#70714)

Signed-off-by: Sahil Kadadekar <sahilkadadekar@gmail.com>
Co-authored-by: OpenAI Codex <noreply@openai.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a7b9358](https://github.com/vllm-project/vllm/commit/a7b9358da09ea2006237f08fe40ff229dc4d95ec)

- **作者**: aoshen02
- **时间**: 2026-12-05T08:54:03Z
- **提交信息**: [Bugfix][Core] Tag MultiprocExecutor RPCs with call_id to discard stale worker replies (#70454)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: norma blue <867562646@qq.com>
Co-authored-by: Taneem Ibrahim <taneem.ibrahim@gmail.com>

### [49906af](https://github.com/vllm-project/vllm/commit/49906af33c3aad007a901b8c422883dd08631593)

- **作者**: Jee Jee Li
- **时间**: 2026-12-05T08:45:34Z
- **提交信息**: [Recipe] Add HY4 MXFP4 deployment recipe (#71822)

Signed-off-by: Jee Jee Li <jeejeelee@inferact.ai>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [a12e661](https://github.com/vllm-project/vllm/commit/a12e661afbf633b804cdc81f69f11801eed71c94)

- **作者**: aoshen02
- **时间**: 2026-12-05T08:32:45Z
- **提交信息**: [Bugfix][RL] Lift and restore extensible KV cache allocator cap in release_physical/recommit (#71851)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Ranjeet Dhumal <ranjeetrdhumal@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [438a55e](https://github.com/vllm-project/vllm/commit/438a55e584baa6e86181eff3ecc97b53a959a091)

- **作者**: Chaojun Zhang
- **时间**: 2026-12-05T08:20:52Z
- **提交信息**: [XPU][CI] Patch only get_device_capability in MLA FA4 prefill warmup test (#71993)

Signed-off-by: Chaojun Zhang <chaojun.zhang@intel.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [1bd0ced](https://github.com/vllm-project/vllm/commit/1bd0ced15683e85d05b3792d2f98a4718ff41d78)

- **作者**: Hung Hoang (黄兴）
- **时间**: 2026-12-05T06:56:12Z
- **提交信息**: [Bugfix] Resolve --max-model-len auto when the config has no length key (#71852)

Signed-off-by: hungh <hungh@nvidia.com>
Co-authored-by: Cursor Agent <cursoragent@cursor.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [814b169](https://github.com/vllm-project/vllm/commit/814b169e4451dac69548c31ff87e206596d46b87)

- **作者**: bzsuni
- **时间**: 2026-12-05T06:48:20Z
- **提交信息**: [Bugfix] Preserve caller prompts during truncation (#68125)

Signed-off-by: bzsuni <bingzhe.sun@daocloud.io>

### [e7aed83](https://github.com/vllm-project/vllm/commit/e7aed8301aa60b6027389325ff270b89b07b4592)

- **作者**: Subhash Polisetti
- **时间**: 2026-12-05T06:35:06Z
- **提交信息**: [Bugfix][Multimodal] Count encoder profiling items from the processed dummy (#67353)

Signed-off-by: subhash polisetti <subhashr161347@gmail.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [f6731bf](https://github.com/vllm-project/vllm/commit/f6731bff0797b14b3ecc5e0df15d817046faf054)

- **作者**: Aaravos
- **时间**: 2026-12-05T06:26:24Z
- **提交信息**: [Bugfix][Scheduler] Admit external encoder cache hits after local compute is exhausted (#68866)

Signed-off-by: tgghzyh <430211065@qq.com>
Signed-off-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: Tianyu Guo <guoty9@mail2.sysu.edu.cn>
Co-authored-by: vllm-agent <claw@inferact.ai>
Co-authored-by: Tianyu Guo <guoty@inferact.ai>

### [f8d3513](https://github.com/vllm-project/vllm/commit/f8d35134050854e7f3fabae9d16a070d98132e05)

- **作者**: Matt
- **时间**: 2026-12-05T05:22:16Z
- **提交信息**: [ROCm][Muse Spark] Online fp8_per_channel dense linears on gfx950 (#67381)

### [fb913c6](https://github.com/vllm-project/vllm/commit/fb913c6e1854be2a6cc0f865a18506e027398275)

- **作者**: wang.yuqi
- **时间**: 2026-12-05T05:10:08Z
- **提交信息**: [Renderer][Entrypoint] Move merging chat_params defaults into renderer. (#70979)

Signed-off-by: wang.yuqi <noooop@126.com>
Signed-off-by: wang.yuqi <yuqi.wang@daocloud.io>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [0b4382c](https://github.com/vllm-project/vllm/commit/0b4382cd0162d252e7cd3a74c7dca7762b942790)

- **作者**: Sherif Waly
- **时间**: 2026-12-05T04:08:16Z
- **提交信息**: [Perf][DP] Skip the DP coordinator address wait for IPC sockets (#71341)

Signed-off-by: Sherif Waly <sherif.waly@mistral.ai>
Signed-off-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Nick Hill <nickhill123@gmail.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [c5d66f1](https://github.com/vllm-project/vllm/commit/c5d66f10adaba91a420ffc3ce999d65285cb4376)

- **作者**: aoshen02
- **时间**: 2026-12-05T03:56:06Z
- **提交信息**: [Core] Release the CUDA graph pool on sleep instead of backing it up (#59909)

Signed-off-by: aoshen02 <aoshen@inferact.ai>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [3d9fde2](https://github.com/vllm-project/vllm/commit/3d9fde2d97e5bc78674c8abdbcc55522870c6366)

- **作者**: Canlin Guo
- **时间**: 2026-12-05T03:49:20Z
- **提交信息**: [Kimi K3] Support sequence parallelism with pipeline parallelism (#54347)

Signed-off-by: Canlin Guo <canlinguosdu@gmail.com>
Signed-off-by: Canlin <canlinguosdu@gmail.com>
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

### [5fc22b6](https://github.com/vllm-project/vllm/commit/5fc22b6b6bee85ad159fc6d760948651d77573f2)

- **作者**: Yiran (Andrew) Wu
- **时间**: 2026-12-05T03:23:19Z
- **提交信息**: [Core][DP] Add a cost-based cross-DP prefill hold (#66927)

### [f10d8e4](https://github.com/vllm-project/vllm/commit/f10d8e4c45d2d0d4fbbdb071491e5a23ee28a4aa)

- **作者**: Kirill Bilchenko
- **时间**: 2026-12-05T02:46:27Z
- **提交信息**: [Bugfix][Qwen4Exp] Pass quant_config to the MTP lm_head (#71999)

Signed-off-by: Kirill Bilchenko <kirillbilchenko@users.noreply.github.com>
Signed-off-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Thien Tran <gau.nernst@yahoo.com.sg>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### [d4d5313](https://github.com/vllm-project/vllm/commit/d4d5313884d22fa94973c61919dcda97b8a75084)

- **作者**: Akaash Parthasarathy
- **时间**: 2026-12-05T01:35:51Z
- **提交信息**: [Refactor][MoE] Use FlashInfer's public expert-weight accessor (#71431)

Signed-off-by: Akaash Parthasarathy <akaashp@nvidia.com>
Co-authored-by: Tyler Michael Smith <tlrmchlsmth@gmail.com>

### [a93eab7](https://github.com/vllm-project/vllm/commit/a93eab708bd8265abb3bc644dd18dea0c2e2b14e)

- **作者**: Chauncey
- **时间**: 2026-12-05T01:10:28Z
- **提交信息**: [Spec Decode] Enable adaptive verification for HY4 Flash DFly (#71287)

Signed-off-by: chaunceyjiang <chaunceyjiang@gmail.com>
Co-authored-by: mergify[bot] <37929162+mergify[bot]@users.noreply.github.com>

### [0ee888d](https://github.com/vllm-project/vllm/commit/0ee888df366c92838d7a71dc504fb9ae97459f3a)

- **作者**: Tim002
- **时间**: 2026-12-05T00:59:36Z
- **提交信息**: [Perf][Qwen4Exp] Add SM121 TP=1 and TP=2 skinny GEMM plans for Qwen4-35B-A3B (#71974)

Signed-off-by: TimRen01 <HolaTim@hotmail.com>
Co-authored-by: vllm-agent <claw@inferact.ai>

---

<a id="vllm-project-vllm-omni"></a>


**报告日期**: 2026-12-06
**监控日期**: 2026-12-05
**仓库地址**: [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)

## 仓库信息

- **描述**: A framework for efficient model inference with omni-modality models
- **语言**: Python
- **星标数**: 8150
- **最后更新**: 2026-12-06T02:48:52Z

## 提交统计

- **昨日提交总数**: 14
- **提交者数量**: 12
- **主要提交者**: y-null, psv666, haic0

## AI分析总结

## vllm-omni 昨日提交分析（共14条）

### 1. 主要更新类型
- **CI/构建测试**：8条（占比最高），涵盖 Ascend NPU、AMD GPU、A5/MoE、性能基准测试等多平台
- **Bug修复**：2条（Helios CPU 覆盖测试、环境诊断收集）
- **功能新增/性能优化**：3条（FlashInfer 注意力适配器、DreamZero FP8、QKV 融合）
- **模型支持与文档**：1条（Haru-122B-A10B 模型 + 双工运行时优化）

### 2. 关键变更点与项目方向的关系
- **多硬件平台持续扩展**：新增 Ascend NPU 依赖安装顺序修复、AMD 实验性融合 QKV、A5 MoE CANN 初始化——直接支撑 README 中"easy, fast, cheap"的多模态推理目标，覆盖华为、AMD、NVIDIA 三条硬件线。
- **基准测试体系强化**：新增 MiniCPM-o 4.5 Omni-DuplexEval、MiniMax H3 VAE、Qwen3-Omni 语音、HunyuanImage 等多项基准——体现项目正在系统化构建 omni 模型（语音/图像/多模态双工）的性能度量标准。
- **新模型接入**：Haru-122B-A10B（MoE 混合专家）与 DreamZero FP8 量化，表明项目在持续吸纳前沿 omni/生成模型并优化其在线推理成本。

### 3. 对项目的影响与潜在意义
- CI 覆盖率提升将显著降低多平台回归风险，为生产环境部署提供保障；环境诊断修复提升了故障排查能力。
- FlashInfer selected-block attention 与融合 QKV 属于内核级优化，可能带来双工语音/长上下文场景的吞吐提升。
- DreamZero 在线 FP8 直接降低显存占用与推理成本，契合"cheap"定位。

### 4. 值得关注的技术点
- **FlashInfer selected-block attention 适配器**（#8336）：为动态/块稀疏注意力场景提供高效实现，对双工对话类工作负载尤其重要。
- **全双工 GPU 运行时优化**（Haru-122B）：全双工语音交互是 omni 模型的核心差异点，该优化可能成为实时交互质量的关键。
- **Ulysses 序列并行 + 融合 QKV staging**：针对长序列多模态输入的显存与通信优化，实验性但方向明确。
- **AMD 泄漏检查使用稳定进程标识**：提升 CI 可靠性，反映团队对测试基建质量的重视。

### 5. 基于 README 背景对项目发展的整体影响
README 明确项目定位是"为所有人提供简单、快速、低成本的全模态模型服务"。本批提交高度集中在**多硬件 CI 基建（约 57%）**，说明项目正处于从"功能可用"向"生产级稳定"过渡的关键阶段——通过系统化基准测试（语音、图像、双工评测）和多平台测试可靠性提升，为 omni 模型的大规模落地铺路。同时，内核级性能优化（FlashInfer、FP8、融合 QKV）和新模型（Haru、DreamZero）接入表明项目在**性能与模型覆盖**两条线并行推进，与 README 的"fast and cheap"愿景高度一致。综合来看，这批提交标志着 vllm-omni 在工程成熟度与生态广度上均迈出扎实一步，值得持续关注其多模态基准体系与双工推理能力的后续演进。

## 详细提交记录

### [3b40ae1](https://github.com/vllm-project/vllm-omni/commit/3b40ae1a289d82d4564a3173daa7a132b4f66f80)

- **作者**: Y. Fisher
- **时间**: 2026-12-05T17:34:28Z
- **提交信息**: [CI/Build] Initialize CANN before A5 online MoE tests (#11652)

Signed-off-by: KexiongYu <yukexiong1@huawei.com>
Co-authored-by: Weiming Liao <liaowm5@gmail.com>

### [053b115](https://github.com/vllm-project/vllm-omni/commit/053b115d0a92fa746b44a6b97308c5a50c4d7b02)

- **作者**: y-null
- **时间**: 2026-12-05T17:17:11Z
- **提交信息**: [CI/Build] Add MiniCPM-o 4.5 Omni-DuplexEval C1 benchmark (#11553)

Signed-off-by: y_null <y_null@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [d43726f](https://github.com/vllm-project/vllm-omni/commit/d43726f65bb95a1fe82186534314b05d396612a3)

- **作者**: wangyu
- **时间**: 2026-12-05T16:50:42Z
- **提交信息**: [Bugfix] Force Helios CPU coverage tests onto TORCH_SDPA (#11728)

Signed-off-by: wangyu <53896905+yenuo26@users.noreply.github.com>
Co-authored-by: wangyu <yenuo26@users.noreply.github.com>

### [193c94d](https://github.com/vllm-project/vllm-omni/commit/193c94d7b2071850c7cf5cedb1a1c22d8f97e406)

- **作者**: Litao Chen
- **时间**: 2026-12-05T15:07:02Z
- **提交信息**: [Bugfix] Keep collecting environment diagnostics when the package inventory is unavailable (#11590)

Signed-off-by: Chen12413 <18898662113@163.com>

### [bca5ca6](https://github.com/vllm-project/vllm-omni/commit/bca5ca68d3bc5db62bcfcf46047129faf363e071)

- **作者**: haic0
- **时间**: 2026-12-05T15:00:35Z
- **提交信息**: [Hardware][AMD] Add experimental fused QKV staging for Ulysses (#10216)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [ccb7348](https://github.com/vllm-project/vllm-omni/commit/ccb7348271dfa0e5de0b4a7c85e00c5ec0abaad9)

- **作者**: haic0
- **时间**: 2026-12-05T14:59:49Z
- **提交信息**: [CI/Build] Select MiniMax H3 VAE graph tests in AMD READY (#11512)

Signed-off-by: haic0 <149741444+haic0@users.noreply.github.com>

### [b28d80c](https://github.com/vllm-project/vllm-omni/commit/b28d80c4ed521faa2d02fd57f1653bb9df754637)

- **作者**: haic0
- **时间**: 2026-12-05T14:59:26Z
- **提交信息**: [CI/Build] Use stable process identities for AMD leak checks (#11511)

Signed-off-by: hac17 <29197483+hacZ17@users.noreply.github.com>
Co-authored-by: hac17 <29197483+hacZ17@users.noreply.github.com>

### [6e60b01](https://github.com/vllm-project/vllm-omni/commit/6e60b01c28fc1a6a46fad1c38e5c09399aafe863)

- **作者**: dengyunyang
- **时间**: 2026-12-05T12:53:20Z
- **提交信息**: [CI/Build] Align HunyuanImage A3 performance tests with GPU benchmarks (#11661)

Signed-off-by: dengyunyang <584797741@qq.com>

### [cbfdef6](https://github.com/vllm-project/vllm-omni/commit/cbfdef6a469394636caf2afd0e587f62740f24c4)

- **作者**: Rahul Steiger
- **时间**: 2026-12-05T12:13:42Z
- **提交信息**: [Kernel] Add FlashInfer selected-block attention adapter (#8336)

Signed-off-by: Rahul Steiger <rsteiger@nvidia.com>
Co-authored-by: Zhengyuan Su (苏政渊) <su.zhengyuan@u.nus.edu>

### [585c03e](https://github.com/vllm-project/vllm-omni/commit/585c03eeb3f8fbdc983f2a4baa7000ba57015f90)

- **作者**: Weiming Liao
- **时间**: 2026-12-05T10:15:10Z
- **提交信息**: [CI/Build][Ascend] Install shared NPU dependencies before source (#11665)

Signed-off-by: Weiming Liao <liaowm5@gmail.com>

### [234397a](https://github.com/vllm-project/vllm-omni/commit/234397a8b02e7436708c848095a6806ff8fdba84)

- **作者**: psv666
- **时间**: 2026-12-05T10:04:51Z
- **提交信息**: [CI/Build] Expand Qwen3-Omni speech benchmark coverage (#11559)

Signed-off-by: psv666 <2693925048@qq.com>
Co-authored-by: wangyu <53896905+yenuo26@users.noreply.github.com>

### [9dce8c0](https://github.com/vllm-project/vllm-omni/commit/9dce8c0df340a2a0ecdb239a96108bd4189ed65b)

- **作者**: zhengjia
- **时间**: 2026-12-05T08:46:28Z
- **提交信息**: [Perf][DreamZero] Add DreamZero online FP8 support (#6203)

Signed-off-by: zjli2013 <leezhengjiang@126.com>
Co-authored-by: Cursor <cursoragent@cursor.com>

### [ec4b3cb](https://github.com/vllm-project/vllm-omni/commit/ec4b3cb5021a84a44b9f28757136262b78b43d4f)

- **作者**: vcdlk
- **时间**: 2026-12-05T04:11:51Z
- **提交信息**: [Doc] Add MOSS-Image-Base recipe for Apple M4 Pro (#11683)

Signed-off-by: vcdlk <476041181@qq.com>

### [f2fd25e](https://github.com/vllm-project/vllm-omni/commit/f2fd25ed47e3fff321b753a221d4f2cf4ba28965)

- **作者**: Sy03
- **时间**: 2026-12-05T04:05:01Z
- **提交信息**: [Model] Add Haru-122B-A10B support and optimize full-duplex GPU runtime (#11685)

Signed-off-by: Sy03 <1370724210@qq.com>

---
