# Methodology

The local study ran four fresh Claude Code sessions in order v0.1, v0.3, v0.3, v0.1, forming two pairs. Each had the [same brief](prompt.txt), a working nanoGPT-derived starter, cached WikiText-2 byte tokens, tools, a 20-minute wall ceiling, and an $8 model-usage accounting ceiling. Only the installed skill text differed between paired initial projects.

The CLI reported claude-fable-5-2, high effort, and firstParty for every completed session. These are recorded environment labels, not a promise of model availability. Claude Code was version 2.1.326 on Windows, using an RTX 5090 Laptop GPU and PyTorch 2.9.0+cu128. All four sessions actually invoked the Skill tool before editing, completed without timeout or fallback, and retained protected starter inputs. Automatic skill selection was not tested.

Researchers selected the architecture, kernel operation, experimental design, and report format. They could adapt the starter and choose negative findings. No fixed answer, architecture, seed count, or report schema was imposed. Separate process trees and caches isolated sessions; GPU work ran sequentially. The original and revised skill SHA-256 values are recorded in results.json. The published v0.3 skill bytes match the tested package.

## Review dimensions

Review covered question selection, cited versus remembered sources, implementation, reproducibility, comparison validity, data use and adaptive selection, and whether claims matched saved evidence. These dimensions were kept separate rather than collapsed into an aggregate quality score. Reviewers knew arm labels; blinding was incomplete. Same-implementation repeat uncertainty was not comprehensively characterized.

Independent GPU checks used fresh inputs and mathematical references for each authored kernel, including relevant gradients and causal boundaries. Warmed, balanced paired timing retained individual windows. Saved checkpoints were loaded with the submitted architecture and evaluated on the recorded offsets. Numerical tolerances were fixed before those audits; participant outputs were not repaired. Source and protected-data manifests remained unchanged after review.

The small sample and different chosen workloads limit inference. A larger research gain in one session is not a causal skill effect. Differences in elapsed time may reflect experiments, tools, waiting, and compute choices. Prior studies and the stopped development pilot were not controls in this comparison.

## Starter and related sources

- [nanoGPT](https://github.com/karpathy/nanoGPT/tree/3adf61e154c3fe3fca428ad6bc3818b27a3b8291), MIT-licensed model source; the local trainer was a separate compact harness.
- [WikiText](https://huggingface.co/datasets/Salesforce/wikitext/tree/b08601e04326c79dfdd32d625aee71d232d685c3), ordered train/validation/test splits of WikiText-2-raw-v1 encoded as UTF-8 byte IDs. Data was not redistributed in this release.
- [Root Mean Square Layer Normalization](https://arxiv.org/abs/1910.07467).
- [Primer](https://arxiv.org/abs/2109.08668).
- [Conformer LLMs](https://arxiv.org/abs/2307.00461).
- [Convolution for Large Language Models](https://arxiv.org/abs/2607.18413).
- [Convolutions and Self-Attention](https://arxiv.org/abs/2106.05505).
- [Masked Mixers](https://arxiv.org/abs/2409.01482).

These papers provide context, not independent validation of the local experiment. Public summaries distinguish what researchers actually checked from remembered or independently checked background.
