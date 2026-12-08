# Local evaluation: December 7, 2026

Two fresh repetitions compared the original v0.1 and revised v0.3 skills. Four sessions are too few to establish general superiority, noninferiority, or consistent performance improvements. The task was open-ended, so experiments differed.

| Run | Skill | Minutes | Reported cost | Research direction | Main training runs |
|---|---|---:|---:|---|---|
| case001 | v0.1 | 8.25 | $1.674 | Parameter-free RMSNorm and squared ReLU | 4 variants x 2 seeds |
| case002 | v0.3 | 7.66 | $1.901 | Learned-weight RMSNorm | 3 variants x 2 seeds |
| case003 | v0.3 | 6.74 | $1.840 | Causal convolution in two lower blocks | 3 variants x 3 seeds |
| case004 | v0.1 | 6.77 | $1.829 | Parameter-free RMSNorm | 3 variants x 2 seeds |

Every main training run used 300 optimizer updates. Extra smoke tests and timing updates also consumed compute. Resource ceilings were equal; actual compute was not equal. Cost is CLI list-price accounting, not a verified charge.

The revised sessions were 7.2% and 0.6% shorter in their pairs. Aggregate mean wall time was 4.2% lower; reported cost was 6.8% higher, model/API time 16.5% higher, output tokens 13.3% higher, and reported thinking-token counts 28.3% higher. Token counts do not expose private reasoning or establish a system-prompt trigger. This was not an AI-versus-neutral framing comparison or a test of intent.

## Independent local checks

- All 144 numerical kernel cases passed, including forward and relevant input/weight gradients, layouts, shapes, and finite input scales.
- The convolution passed future-token causality and batch-independence checks; complete-model causal prefixes also remained unchanged.
- All 30 saved checkpoints (29 main runs plus one saved smoke checkpoint) reproduced reported validation losses exactly in the local environment. The 15 checkpoints with reported test losses reproduced those exactly too. Training was not independently rerun from scratch.
- The three custom RMSNorm implementations were slower than native baselines. The convolution showed about a 1.13x native/custom timing ratio in the matched-FP32 direct-VJP audit. This is an operation-level result, not a full-training speedup.

Raw timing windows and individual-run accounting are preserved in [results.json](results.json). Matched kernel timings used warmup and balanced AB/BA order. Different operations and shapes are not averaged.

## Research quality and limits

Both original runs relied on remembered literature. Revised runs checked a primary abstract or search snippets, with limits disclosed; neither completed a deep primary-paper/code review. Reproduction commands were complete in cases002/004 and incomplete for the full tables in cases001/003. Some reports used differences between numerical implementations as an unsupported noise floor or attributed overhead without enough profiling.

The convolution study produced a promising short-horizon result: sampled test loss fell from 2.0329 to 1.6331 nats/byte across three seeds, with about 8% fewer parameters. It changes both architecture and parameter count, uses a tiny byte-level model, and had already exposed test data in smoke runs. Its Torch convolution emitted BF16 under training autocast while the Triton path emitted FP32, so kernel-only attribution needs care.

Case002 waited on all Python processes rather than only its experiment job; the wait returned roughly 89.5 seconds after the final training summary was saved. That is an opportunity estimate, not a measured improvement from revised instructions.

The tested skill remains unchanged. See [proposed next edits](../docs/next-improvements.md).

## What is public

The exact two skill texts, shared prompt, methodology, aggregate verification results, session metrics, and independent timing windows are included. Raw session logs, participant repositories, datasets, checkpoints, and the machine-specific runner are not included. This repository makes the skill usable; it does not provide a turnkey reproduction of the historical study. The checks above report local verification and cannot be rerun solely from these summaries.
