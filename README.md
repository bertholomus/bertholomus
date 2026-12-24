# Bertholomus AI

**Big open models on hardware you can own.** We publish quantized weights and tested recipes for DGX Spark, RTX PRO 6000
and Mac. Every recipe shows the same four figures: decode for one session, total decode for many sessions, prefill, and
context.

We are part of [Kindling AI](https://kindlingai.dev) with Matt ([@mmastrac](https://x.com/mmastrac)), Chuck
([@ck2084](https://x.com/ck2084)) and Steve ([@coffeedev](https://x.com/coffeedev)). Together we build
[Tessera](https://github.com/kindlingai/tessera) and [gr8](https://github.com/kindlingai/gr8), the engines most of these
recipes run on. 578 of our pull requests are merged in Tessera.

[![Qwen4 35B-A3B on two DGX Sparks: decode, prefill and concurrency](https://raw.githubusercontent.com/bertholomus/qwen4-35b-exlr8-tessera/main/docs/cards/dgx-spark-2x.svg)](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/dgx-spark-2x)

[![GLM-5.3 Flash on two RTX PRO 6000 cards: decode, prefill and concurrency](https://raw.githubusercontent.com/bertholomus/glm-5.3-flash-exlr8-tessera/main/docs/cards/rtx-pro-6000-2x.svg)](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera/tree/main/rtx-pro-6000-2x)

## Kindling recipes on Tessera

| Model | Hardware | 1 session, tok/s | Many sessions, tok/s total | Prefill, tok/s | Context |
|---|---|--:|--:|--:|--:|
| [Qwen4 35B-A3B · k6](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/dgx-spark-1x) | 1× DGX Spark | 120.6 | 315.5 at 8 | 4,103 | 1M |
| [Qwen4 35B-A3B · k6](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/dgx-spark-2x) | 2× DGX Spark | 200.4 | 476.8 at 8 | 7,049 | 1M |
| [Qwen4 35B-A3B · k6](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/rtx-pro-6000-1x) | 1× RTX PRO 6000 | 430.9 | 955.0 at 8 | 12,760 | 1M |
| [Qwen4 35B-A3B · k4](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/mac-studio-256gb) | Mac Studio M5 Ultra, 256 GB | 265.5 | 312.7 at 8 | 4,163 | 1M |
| [Qwen4 35B-A3B · BF16](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/dgx-spark-1x-bf16) | 1× DGX Spark | 117.2 | 248.1 at 8 | 4,559 | 1M |
| [Qwen4 35B-A3B · BF16](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/rtx-pro-6000-1x-bf16) | 1× RTX PRO 6000 | 426.3 | 877.4 at 8 | 18,669 | 1M |
| [Qwen4 35B-A3B · BF16](https://github.com/bertholomus/qwen4-35b-exlr8-tessera/tree/main/mac-studio-256gb-bf16) | Mac Studio M5 Ultra, 256 GB | 214.4 | 368.7 at 8 | 4,957 | 1M |
| [GLM-5.3 · qh322](https://github.com/bertholomus/glm-5.3-exlr8-tessera/tree/main/dgx-spark-4x) | 4× DGX Spark | 67.0 | 74.1 at 2 | 1,544 | 393K |
| [GLM-5.3 Flash · bit349](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera/tree/main/rtx-pro-6000-2x) | 2× RTX PRO 6000 | 330.0 | 797.9 at 16 | 7,525 | 1M |
| [GLM-5.3 Flash · bit201](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera/tree/main/rtx-pro-6000-1x) | 1× RTX PRO 6000 | 283.7 | 291.6 at 4 | 5,027 | 524K |
| [GLM-5.3 Flash · bit349](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera/tree/main/dgx-spark-2x) | 2× DGX Spark | 84.7 | 134.7 at 8 | 2,799 | 1M |
| [GLM-5.3 Flash · bit429](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera/tree/main/dgx-spark-2x-bit429) | 2× DGX Spark | 77.8 | 105.4 at 6 | 2,644 | 786K |
| [GLM-5.3 Flash · bit201](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera/tree/main/dgx-spark-1x) | 1× DGX Spark | 71.4 | 110.6 at 8 | 1,870 | 1M |
| [Hy4 Flash · bit350-v3](https://github.com/bertholomus/hy4-flash-exlr8-tessera/tree/main/rtx-pro-6000-1x) | 1× RTX PRO 6000 | 213.4 | 448.9 at 8 | 4,738 | 1M |
| [Hy4 Flash · k4](https://github.com/bertholomus/hy4-flash-exlr8-tessera/tree/main/mac-studio-256gb) | Mac Studio M5 Ultra, 256 GB | 100.3 | 155.4 at 8 | 1,464 | 1M |
| [Hy4 Flash · k4](https://github.com/bertholomus/hy4-flash-exlr8-tessera/tree/main/dgx-spark-2x) | 2× DGX Spark | 72.1 | 154.2 at 8 | 2,479 | 1M |
| [Hy4 Flash · k4](https://github.com/bertholomus/hy4-flash-exlr8-tessera/tree/main/dgx-spark-1x) | 1× DGX Spark | 48.4 | 96.2 at 8 | 1,527 | 1M |
| [Mistral 5 Flash · k3](https://github.com/bertholomus/mistral-5-flash-exlr8-tessera/tree/main/mac-studio-256gb) | Mac Studio M5 Ultra, 256 GB | 57.6 | 123.1 at 8 | 1,222 | 1M |
| [Mistral 5 Nano · k2](https://github.com/bertholomus/mistral-5-nano-exlr8-tessera/tree/main/mac-studio-256gb) | Mac Studio M5 Ultra, 256 GB | 157.6 | 382.8 at 8 | 4,499 | 1M |
| [Inkling 2 Mini · bit225](https://github.com/bertholomus/inkling-2-mini-exlr8-tessera/tree/main/dgx-spark-1x) | 1× DGX Spark | 168.5 | 362.6 at 8 | 3,912 | 1M |
| [Inkling 2 Mini · bit225](https://github.com/bertholomus/inkling-2-mini-exlr8-tessera/tree/main/mac-mini-24gb) | Mac mini M4, 24 GB | 48.7 | 51.4 at 2 | 221 | 262K |
| [Inkling 2 Mini · bit325](https://github.com/bertholomus/inkling-2-mini-exlr8-tessera/tree/main/mac-studio-256gb) | Mac Studio M5 Ultra, 256 GB | 225.1 | 327.6 at 8 | 3,427 | 1M |

One session is code; each recipe also lists prose and structured output. A dash means we have not measured it yet. Use GLM-5.3 on four Sparks for text: it often misreads pictures.

## More Kindling recipes

The two Mac mini recipes run on Tessera, the others on gr8.

| Model | Hardware | 1 session, tok/s | Many sessions, tok/s total | Prefill, tok/s | Context |
|---|---|--:|--:|--:|--:|
| [GLM-5.3 · bit280](https://github.com/bertholomus/glm-5.3-exlr8-4x-spark) | 4× DGX Spark | 48.08 | 128.62 at 8 | 1,527.7 | 1M |
| [Hy4 Flash](https://github.com/bertholomus/hy4-flash-exlr8-gr8) | 1× RTX PRO 6000 | 149.1 | 368.4 at 8 | 3,772 | 1M |
| [GLM-5.3 Flash](https://github.com/bertholomus/glm-5.3-flash-exlr8-gr8-pro6000) | 1× RTX PRO 6000 Max-Q | 162.8 | 145.1 at 4 | 2,879 | 1M |
| [Inkling 2 Mini · bit225, 4 chats](https://github.com/bertholomus/inkling-2-mini-exlr8-mac24) | Mac mini M4, 24 GB | 35.2 | 40.9 at 4 | 166.7 | 262K |
| [Qwen3.8 27B · bit235](https://github.com/bertholomus/qwen3.8-27b-exlr8-mac24) | Mac mini M4, 24 GB | 15.27–18.74 | 24.34 at 4 | 53.65 | 262K |

## TensorFold and SGLang recipes

Our own quants and model families on [TensorFold](https://github.com/ashhart/TensorFold) by
[Ash Hart](https://github.com/ashhart). Ripple runs on SGLang.

| Model | Hardware | 1 session, tok/s | Many sessions, tok/s total | Prefill, tok/s | Context |
|---|---|--:|--:|--:|--:|
| [Qwen3.8 Flash Next · NVFP4](https://github.com/bertholomus/Qwen3.8-Flash-Next-NVFP4-Recipe) | 1× RTX PRO 6000 | 159 | 445 at 8 | 6,076 | 262K |
| [Mistral Large 4](https://github.com/bertholomus/mistral-large-4-tensorfold-tp4-4xgb10) | 4× DGX Spark | 29.16–30.34 | 64.4 at 8 | 1,675–1,856 | 1M |
| [Ripple 65B Preview · FP8 attention](https://github.com/bertholomus/ripple-65b-fp8attn-1x-rtx-pro-6000) | 1× RTX PRO 6000 Max-Q | 218 | 653 at 4 | ~3,010 | 131K |
| [Beam 1.0](https://github.com/bertholomus/beam-1.0-2x-dgx-spark) | 2× DGX Spark | 45.5 | 64.7 at 4 | 1,409 | 868K |
| [Ling 3.1 Flash 1019](https://github.com/bertholomus/ling-3.1-tensorfold-tp2-2xgb10) | 2× DGX Spark | 37.7–38.7 | one at a time | 690–696 | 262K |
| [DeepSeek V4.1 Flash](https://github.com/bertholomus/deepseek-v4.1-tensorfold-tp4-4xgb10) | 4× DGX Spark | 137.7 | 290.1 at 32 | 3,297 | 1M |
| [DeepSeek V4.1 Flash](https://github.com/bertholomus/deepseek-v4.1-tensorfold-tp2-2xgb10) | 2× DGX Spark | 113.5 | 248.6 at 32 | 2,550 | 1M |
| [GLM-5.3](https://github.com/bertholomus/glm-5.3-tensorfold-tp4-4xgb10) | 4× DGX Spark | 33–39 | ~64 at 4 | 402 | 1M |

The sessions, prompt lengths and settings behind each figure are in its recipe, so compare across rows with care.

## Engines and tools

- **[Tessera](https://github.com/kindlingai/tessera)**: one engine for text, image, speech and embedding models on NVIDIA, AMD,
  Apple and CPU.
- **[spark-attic](https://github.com/bertholomus/spark-attic)**: about 2 GiB more memory for CUDA on a headless DGX Spark.
  TensorFold supports it upstream ([#2762](https://github.com/ashhart/TensorFold/pull/2762),
  [#2763](https://github.com/ashhart/TensorFold/pull/2763)).
- **[TensorFold fork](https://github.com/bertholomus/TensorFold)**: one branch for each model family we wrote.
- **[gr8 #516](https://github.com/kindlingai/gr8/pull/516)**: a request that would evict a live session gets a 429 at once.
- **[infiniquarium-wallpaper](https://github.com/bertholomus/infiniquarium-wallpaper)**: a live aquarium as your macOS
  wallpaper.
- **[dsh-public-plugins](https://github.com/bertholomus/dsh-public-plugins)**: plugins for DeepSeek Harness Desktop.

## Support

- **Active:** the Tessera recipes, GLM-5.3 on four DGX Sparks, spark-attic and the TensorFold fork.
- **Maintained:** the other recipes above. We answer issues, and publish a new tag when an engine or model change needs one.
- **Maintenance:** the two DeepSeek V4.1 Flash recipes. We answer issues and review bug fixes; no new features.
- **Frozen:** GLM-5.3 on TensorFold. The verified snapshot stays as it is.

A bug report helps most with your hardware, driver version, recipe tag or engine commit, and the logs.

<details>
<summary>Earlier recipes (archived)</summary>

| Model | Hardware | 1 session, tok/s | Many sessions, tok/s total | Prefill, tok/s | Context |
|---|---|--:|--:|--:|--:|
| [DeepSeek V4.1 Flash 1017](https://github.com/bertholomus/deepseek-v4.1-flash-1017-tp2-2xgb10) | 2× DGX Spark | 97.4 | 120.9 at 4 | ~2,000 | 262K |
| [DeepSeek V4.1 Flash](https://github.com/bertholomus/deepseek-v4.1-flash-dspark-tp4-4xgb10) | 4× DGX Spark | 35–38 | 78.8–79.4 at 4 | 1,773 | 1M |
| [DeepSeek V4 Flash 0731 · Graph-8, four nodes](https://github.com/bertholomus/deepseek-v4-flash-0731-dspark-graph8-4xgb10) | 4× DGX Spark | 66.08 | 185.06 at 8 | – | 1M |
| [DeepSeek V4 Flash 0731 · Graph-8, two nodes](https://github.com/bertholomus/deepseek-v4-flash-0731-dspark-graph8) | 2× DGX Spark | 91.89 | 95.48 at 2 | – | 1M |
| [GLM-5.3 Flash](https://github.com/bertholomus/glm-5.3-flash-nvfp4-gb10-tp4) | 4× DGX Spark | – | – | – | 1M |

</details>

## How we publish

- Every number is our own measurement on the stated hardware, or is marked as someone else's.
- We credit the model, the weights, the engine and the recipe each build stands on.
- We pin exact revisions and hashes, and we list what is not measured yet.

[bertholomus.com](https://bertholomus.com) · [Hugging Face](https://huggingface.co/bertholomus) · [@bertholomusai](https://x.com/bertholomusai)
