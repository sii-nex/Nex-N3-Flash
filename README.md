<p align="center">
  <img src="./assets/nex-logo.svg" alt="Nex-AGI" height="56" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./assets/logo-sii.png" alt="Shanghai Innovation Institute" height="56" />
</p>

<h1 align="center">Nex N3-Flash</h1>

<p align="center">
  <strong><a href="https://nex.sii.edu.cn/"><strong>Website</strong></a> · 266B total parameters · 13B active parameters · 1M-token context</strong>
</p>


<p align="center">
  <img src="./assets/artificial-analysis-intelligence-index.jpeg" alt="Artificial Analysis Intelligence Index v5.0.2 with parameter annotations, highlighting the 266B-parameter Nex N3-Flash-Preview" width="100%" />
</p>

## Introducing Nex N3-Flash

We present **Nex N3-Flash-Preview**, a Mixture-of-Experts (MoE) model developed by Nex-AGI at the **Shanghai Innovation Institute (SII)** for complex, long-horizon agentic tasks. Building on [Nex N3-266B-Base](https://github.com/sii-nex/Nex-N3-266B-Base), we combine agentic post-training with a co-designed training and inference stack to advance planning, tool use, and sustained task execution. The model has **266B total parameters**, **13B active parameters per token**, and a **native 1M-token context window**. On the **Artificial Analysis Intelligence Index v5.0.2**, Nex N3-Flash-Preview scores **30.32**, achieving leading performance among models in the **300B parameter class** and surpassing GLM-5.3 Flash (**28**) and Mistral Large 4 (**26**).

## Performance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/benchmark-panels-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/benchmark-panels-light.png" />
  <img src="./assets/benchmark-panels-light.png" alt="Benchmark panels comparing Nex N3-Flash-Preview with selected models on AA-Omniscience, AA-LCR, AutomationBench-AA, AA-Briefcase, OfficeQA Pro, and CWE-Bench-AA" width="100%" />
</picture>

### Benchmark Results

| Benchmark / specification | Nex N3-Flash-Preview | Hy4 Flash | GLM 5.3 Flash | DS V4.1<br>Flash 1017 | Inkling 2 Small | Mistral Large 4 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Parameters (total / active) | 266B / 13B | 220B / 12B | 320B / 18B | 552B / 16B† | 594B / 17B | 1050B / 52B |
| AA Intelligence Index v5.0.2 | 30.32 | 24.30 | 27.74 | 32.40 | 30.68 | 26.12 |
| AA-Briefcase v1.1 | 1437.97 | 1326.40 | 1446.36 | 1570.42 | 1526.86 | 1345.47 |
| AutomationBench-AA | 64.79 | 60.97 | 60.37 | 66.64 | 45.62 | 57.83 |
| Terminal-Bench 4.1 | 29.29 | 17.17 | 32.83 | 32.32 | 13.64 | 24.75 |
| FrontierCode-AA 2.0 | 22.50 | 19.96 | 17.20 | 28.24 | 25.35 | 14.96 |
| AA-Omniscience v1.1 — Net Score | 29.50 | -24.67 | 0.67 | 0.90 | 16.10 | 5.13 |
| AA-Omniscience v1.1 — Accuracy | 52.40 | 35.20 | 28.20 | 39.60 | 33.77 | 26.00 |
| AA-Omniscience v1.1 — Non-hallucination Rate | 51.89 | 7.61 | 61.65 | 35.93 | 73.33 | 71.80 |
| GDP.pdf | 14.20 | 17.80 | 15.40 | 17.20 | 25.20 | 17.60 |
| HLE-Diamond | 19.20 | 17.90 | 18.20 | 25.30 | 28.70 | 17.30 |
| CritPt v2 (Hard Subset) | 23.50 | 31.00 | 24.50 | 25.00 | 35.00 | 27.00 |
| Terminal-Bench-Science 0.1 | 6.19 | 4.29 | 4.76 | 12.86 | 5.71 | 4.29 |

† DeepSeek V4.1 Flash activates 8B parameters during prefill and 16B during decode.

## Model–System Co-design

Nex N3-Flash-Preview is supported by the Nex team's training and inference systems, designed to address the communication and memory demands of agentic post-training and long-context inference:

- **AvaTrain** is a fully asynchronous reinforcement learning framework. In the reported comparison with synchronous training, it delivers approximately **2.7× response-token throughput per inference GPU** and reduces the training-side wait share from **96.5% to 51.8%**.
- **AvaServe** is an inference acceleration engine. On the reported workloads, it provides **3× inference throughput** and **6× KV cache capacity** relative to the baseline. Combined with DFlash2 MTP, inference throughput reaches **4.8×** the baseline.
