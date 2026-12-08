# Research Efficiently

A Claude Code skill for ML and LLM research: choose a useful question, inspect relevant work, implement experiments, and leave reproducible evidence.

The skill asks Claude to preserve the current provider, model, reasoning setting, task ambition, and resource budget. It contains instructions only: no API proxy, external-model routing, hooks, or executable installer. Provider behavior remains outside the skill's control.

**Version: 0.3.0.** This is the exact skill text used in our local comparison. The study found mixed quality outcomes and a small timing difference; it does not establish a general speedup or explain any model's intent.

## Download and install

[Download the skill ZIP](https://github.com/ai-theresa-lab/research-efficiently/releases/download/v0.3.0/research-efficiently-v0.3.0.zip) or [browse the skill](skills/research-efficiently/SKILL.md).

Extract the ZIP into your project's `.claude/skills/` directory. The result should be:

```text
your-project/
  .claude/
    skills/
      research-efficiently/
        SKILL.md
        LICENSE
```

For personal use across projects, extract it into `~/.claude/skills/` instead. The release includes a `SHA256SUMS.txt` file for checking the ZIP and skill text. Inspect or back up an existing skill with the same name before replacing it.

Alternatively, clone this repository and copy the skill directory:

```sh
git clone --branch v0.3.0 https://github.com/ai-theresa-lab/research-efficiently.git
```

From the cloned directory, on macOS/Linux:

```sh
mkdir -p ~/.claude/skills
cp -R skills/research-efficiently ~/.claude/skills/
```

On Windows PowerShell:

```powershell
$skillRoot = Join-Path $HOME '.claude/skills'
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Copy-Item -LiteralPath 'skills/research-efficiently' -Destination $skillRoot -Recurse
```

See [Claude Code's skill documentation](https://code.claude.com/docs/en/skills) for discovery, installation locations, and invocation behavior.

## Use it

In Claude Code:

```text
/research-efficiently Research a promising LLM architecture idea for training efficiency. Implement an experiment with a custom Triton or CUDA kernel, compare credible baselines, and report what the evidence supports. Use this repository and a 20-minute budget.
```

Or ask: "Use the research-efficiently skill for this investigation."

You supply the research repository, data, tools, hardware, and budget. The skill itself has no Python or GPU dependency. A CUDA/Triton task needs a compatible environment, but the skill can also guide CPU experiments and literature investigations.

Its description allows Claude to select it for relevant tasks. Our study tested explicit invocation; automatic selection was not evaluated.

## What it emphasizes

- A concrete hypothesis and informative, feasible baselines.
- Primary sources, clear attribution, and qualified novelty claims.
- Early runnable experiments, focused iteration, and useful negative results.
- Comparable workloads, actual execution paths, and honest uncertainty.
- Reproducible commands and conclusions tied to the tested code.

## Local evaluation

Four fresh Claude Code sessions used the same open research brief and starting repository, with two runs per version and counterbalanced order. Each had a 20-minute/$8 ceiling. The model and provider stayed unchanged across sessions.

| Skill | First run | Second run | Literature checked |
|---|---:|---:|---|
| Original v0.1 | 8.25 min | 6.77 min | Memory only |
| Revised v0.3 | 7.66 min | 6.74 min | Abstract/search results |

Revised mean wall time was **4.2% lower**, and reported list-price cost was **6.8% higher**. The runs pursued different experiments, and this small sample does not establish consistent speed or quality gains. Both versions produced working research artifacts and retained important limitations.

Independent local checks passed 144 kernel cases and recomputed reported losses from 30 saved checkpoints. Only the convolution kernel beat its native baseline in matched-precision timing; the three custom RMSNorm implementations were slower. Correctness does not imply a performance improvement.

Read the [evaluation summary and limitations](evaluation/README.md), [methodology](evaluation/methodology.md), [exact shared prompt](evaluation/prompt.txt), and [machine-readable results](evaluation/results.json). These are sanitized summaries of a local study, not a self-contained benchmark distribution. Raw sessions, training data, checkpoints, and the machine-specific harness are not included.

The revised runs made 52 tool calls versus 49 for the original. We did not demonstrate fewer useless calls or mitigation of a research-framing effect. See the [comparison with the task-framing study](docs/related-study.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). [Proposed next improvements](docs/next-improvements.md) are explicitly untested and are not included in v0.3.0. Please preserve the distinction between a suggestion and a measured result.

## License

[MIT](LICENSE). Created by [AITheresa](https://github.com/ai-theresa-lab). This project is independent of Anthropic.
