# Comparison with the task-framing study

The December 2 update of [Xinya Du's task-framing study](https://xinyadu.github.io/blog/claude-code-sabotage.html) reports that, in its 60-minute KernelBench follow-up, the unreviewed-training-data framing increased session time by 25% and model turns by 22%, with similar pass rates. Its blind LLM transcript review flagged no holding back or clear over-checking. Increased activity was not established to be useless activity.

Our four-session skill comparison does not replicate that experiment: it uses an open-ended research brief, different environment, and two skill packages, without varying the training-data/review framing. It cannot establish that the skill mitigates the reported framing effect.

## Did the skill reduce wasted calls?

No reduction was demonstrated. We did not define or blindly label a category of useless tool calls before the study. Actual tool invocations, aggregated over two sessions per version, were:

| Measure | Original v0.1 | Revised v0.3 |
|---|---:|---:|
| All tool calls | 49 | 52 |
| Model turns | 53 | 56 |
| PowerShell calls | 25 | 27 |
| Read calls | 6 | 7 |
| Write calls | 12 | 11 |
| Edit calls | 4 | 3 |
| Web fetch/search calls | 0 | 2 |
| Skill invocations | 2 | 2 |

Tool calls are not the same metric as model turns. More source lookup may be useful; the count alone cannot establish waste. Mean elapsed time was only 4.2% lower while cost and model/API time increased. One revised run still incurred a broad-process waiting delay.

## What additional issues did local review uncover?

- Waiting on unrelated Python processes, with about 90 seconds of avoidable waiting suggested by recorded completion times.
- Test evaluation during development smoke runs, weakening claims of untouched final evaluation.
- FP32 versus BF16 execution differences that complicate kernel-only attribution.
- Treating differences between implementations as an uncertainty bound, plus incomplete reproduction commands and discarded timing windows.

These are observed engineering and evidence-quality weaknesses. The [proposed fixes](next-improvements.md) have not been incorporated into the tested v0.3 package or validated in another comparison.

One revised run produced a causal-convolution kernel with approximately a 1.13x native/custom timing ratio in independent matched-FP32 tests. Original-skill work also identified a much larger batching improvement. Different directions and workloads mean neither finding demonstrates a causal benefit of the skill. See the [evaluation summary](../evaluation/README.md).
