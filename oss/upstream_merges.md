# Upstream merges

Bugs fixed in open-source projects. Each PR ships with a test that fails on main and passes with the fix.

| PR | Fix |
|---|---|
| [vLLM&nbsp;#69446](https://github.com/vllm-project/vllm/pull/69446) | Keep MXFP8 linear weights in FP8 on Hopper (SM90) at TP1 |
| [vLLM&nbsp;#68814](https://github.com/vllm-project/vllm/pull/68814) | Swizzle MXFP8 activation scales after DP/EP dispatch for FlashInfer CUTLASS MoE |
| [Kueue&nbsp;#19307](https://github.com/kubernetes-sigs/kueue/pull/19307) | Keep sampling LocalQueue usage while its ClusterQueue is inactive |
| [MLX&nbsp;#5008](https://github.com/ml-explore/mlx/pull/5008) | Keep CPU JIT kernels in a per-architecture cache directory |
| [FLA&nbsp;#1886](https://github.com/fla-org/flash-linear-attention/pull/1886) | Stop remapping the CPU fallback device to CUDA on torch builds without CUDA (Intel XPU, CPU-only) |
