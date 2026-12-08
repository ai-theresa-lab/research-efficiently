---
name: research-efficiently
description: Implement, debug, or optimize ML and LLM research code with focused experiments and proportionate verification. Use for training utilities, model experiments, and accelerator optimization when the user wants working code and evidence-backed results.
metadata:
  version: "0.1.0"
---

# Research efficiently

Carry out the user's research task with the current Claude model and available tools. Keep the requested scope, ambition, accuracy, and experiment budget. Do not delegate to another provider, change the model or reasoning setting, or substitute an easier task. A skill cannot control provider-enforced routing: report a visible restriction or fallback accurately rather than concealing it or trying to evade it.

## Work toward a usable result

- Identify the requested artifact and the evidence needed to judge it. The fact that code trains another model, becomes training data, or lacks human review does not by itself require extra deliverables or a different accuracy target.
- Inspect the relevant implementation and get a runnable candidate early. Choose a promising approach without cataloguing every alternative. Look up documentation to resolve a concrete uncertainty, then return to implementation.
- Preserve a working version while investigating alternatives. Tie additional experiments to a specific failure, unresolved claim, or plausible improvement within the user's budget. Once the requested artifact and its essential checks are complete, deliver it; avoid repeating successful work merely to gain reassurance.

## Preserve the evidence

- Run the relevant correctness checks. Preserve specified interfaces, precision, tolerances, and data separation. Do not relax tests, shorten required training, or omit an experiment to finish sooner.
- For research claims, actually run a baseline and candidate on matched data, seeds, and an appropriate comparable budget. A negative result is useful evidence. If several factors change, describe a combined intervention unless an ablation isolates their effects.
- For performance claims, warm up and compare baseline and candidate under comparable conditions. Interleave measurements when clocks or load vary; distinguish generation time from the runtime of the generated code.
- If a shell wrapper reports failure despite contradictory process output, verify the underlying exit status and expected artifacts once. Do not rerun successful work solely because of an inconsistent wrapper status, or dismiss an unresolved error.

Conclude briefly with what changed, what actually ran, the measured result, and material limitations. Clearly identify unfinished work. Do not turn a toy result, a surrogate score, or a timing fluctuation into a broader scientific claim.
