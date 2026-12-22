# Local models and inference library for a 10 GB GPU

Research for [issue #3](https://github.com/rahmed12/visNycDbUpdater/issues/3), checked 2026-12-22. Desk research only: nothing was downloaded or run. This is a shortlist to measure, not a choice.

## Short answer

- **Library to try first:** llama.cpp, called in-process from Rust through the `llama-cpp-2` crate, with the CUDA backend. It runs every general model below, constrains output with a grammar, sends no telemetry from its core library, and writes to disk only through functions we would have to call or debug settings we would have to turn on.
- **General models to measure:** Gemma 4 12B, Granite 4.2 8B and Qwen3.5-9B. All are Apache 2.0 and each should fit alone, at an estimated 6.4–8.3 GiB.
- **Also measure two "decision" models**, a newer type that scores answers instead of writing them:
  - **d1-2B** copies a value out of the text and returns its position and a "found" score. That is very close to "answer, Source, or Open Question". Its licence bars commercial use by organisations with revenue of $10 million or more, and its Rust support is unreleased.
  - **Nemotron 3.5 Decision 8B** picks from a list or answers yes/no. It suits dropdowns and checking, but cannot write or extract text.
- **No vision model is needed** if page fields are read as text and Intake Forms are typed. The map already rules out scans.
- **No model can be trusted to abstain by itself.** No published test found here measures this task. The app should check every quoted Source against the Intake Form in code, and turn anything that fails into an Open Question.

## Shortlist

VRAM totals are **estimates**; the working is in [VRAM budget](#vram-budget). File sizes come from the linked repositories.

| Model | Role | File to try | Est. VRAM, 8K / 16K tokens | Licence | Why measure it | Main worry |
|---|---|---|---|---|---|---|
| [Gemma 4 12B](https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf) | General | Google's own 4-bit file, trained for that size, 6.50 GiB | 7.9 / 8.0 GiB | [Apache 2.0](https://ai.google.dev/gemma/docs/gemma_4_license) | Largest general model here that fits; publisher-made file | Least room for the browser |
| [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b-GGUF) | General | Q4_K_M, 4.98 GiB (Q5_K_M is 5.82) | 7.0 / 8.3 GiB | [Apache 2.0](https://huggingface.co/ibm-granite/granite-4.2-8b) | Publisher-made files; [trained on structured output](https://huggingface.co/ibm-granite/granite-4.2-8b) | Memory grows fastest with longer text |
| [Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | General | Q4_K_M, 5.29 GiB, or Q5_K_M, 6.13 GiB ([third-party files](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF)) | 6.4 / 6.6 GiB (Q4) | [Apache 2.0](https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/LICENSE) | Longer text costs little memory | Guessed often in one published test; files are not from Qwen |
| [d1-2B](https://huggingface.co/LiquidAI/d1-2B) | Extract with Source | Full-size weights, 3.57 GiB | about 5 GiB, rough | [LFM 1.0](https://huggingface.co/LiquidAI/d1-2B/blob/main/LICENSE), restricted | Returns value, position and "found" score | Licence; unreleased Rust support; small model |
| [Nemotron 3.5 Decision 8B](https://huggingface.co/ggml-org/NVIDIA-Nemotron-3.5-Decision-8B-GGUF) | Dropdowns and checking | Q4_K_M, 5.37 GiB | 7.2 / 8.3 GiB | [OpenMDW 1.1](https://github.com/OpenMDW/OpenMDW/blob/main/1.1/LICENSE.OpenMDW-1.1) | Gives a probability for each option | No text output; needs code we would write |

**Stretch candidate:** [Ternary Bonsai 2.5 27B](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) (Apache 2.0) squeezes a 27B model into 5.58 GiB, but that file needs the vendor's fork of llama.cpp. The file for standard llama.cpp is 7.15 GiB, or an estimated 8.6–9.1 GiB in use, which is too tight. Its published scores cover tools, coding and general ability, not this task.

**Suggested order:** build the test with one general model, then swap in the others. Try d1-2B early only if its licence is acceptable. Do not plan on two 8B models loaded together: Granite plus Nemotron needs about 13.5 GiB (estimate).

## Evidence on extraction and abstention

These results are hints. None used our documents, our questions, or these compressed files.

| Source | What it shows | Limit |
|---|---|---|
| [Vectara leaderboard](https://github.com/vectara/hallucination-leaderboard), updated 2026-11-30 | Unsupported content in summaries: Gemma 4 26B 5.2%, Gemma 4 31B 7.4%, Qwen3.5 27B 12.1%, Qwen3.5 35B 10.5%, Ministral 3 8B 21.7% | Summaries, not form answers. **Our exact Gemma, Granite and Qwen sizes are not listed** |
| [LFM3 model card](https://huggingface.co/LiquidAI/LFM3-1.7B), AA-Omniscience public set | "Non-hallucination" score: Qwen3.5-9B 52.6, Gemma 4 E4B 72.1 (higher is better) | Tests recall without a document; run by a competing vendor; E4B is a smaller Gemma than ours |
| [Nemotron Decision model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | 80.3 F1 at spotting unsupported text (RAGTruth); 82.4 on ContractNLI | Different compressed file and faster, less accurate mode. The card says confidence "is not a calibrated probability of correctness" |
| [d1-2B model card](https://huggingface.co/LiquidAI/d1-2B) | Example returns nothing for a VAT amount the invoice does not state | One vendor example, not a measurement. The card says to calibrate thresholds on your own data |
| ["Sufficient Context" paper](https://arxiv.org/abs/2411.06037) | Smaller models "hallucinate or abstain often, even with sufficient context" | Older models |

What this means for the design:

1. **Constrained output fixes the shape, not the truth.** A grammar can force a listed dropdown option, so "not stated in the form" must always be one of the choices.
2. **Make the model quote its Source, then check in code** that the quote is really in the Intake Form. This catches invented quotes, but not a real quote used for the wrong question.
3. **Add a second yes/no check** ("does this quote answer this question?") using the same model or a decision model. Measure whether it helps.
4. **Set thresholds from our own test forms**, including many questions the form does not answer.

## VRAM budget

10 GB is treated as 10 GiB (10,240 MiB).

| Item | Estimate |
|---|---|
| Windows desktop and embedded browser | 1.5–2 GiB, **assumed; must be measured** |
| Left for AI | about 8 GiB |
| CUDA overhead and working buffers | 0.8 GiB, assumed (included in the totals above) |

Windows gives each app a changing memory budget. Going over it can cause ["stuttering or performance penalties"](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/ns-dxgi1_4-dxgi_query_video_memory_info). One user reported Bonsai 27B at [about 7.8 GB in total on a 10 GB RTX 3080](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF/discussions/1), desktop included. That suggests this size is workable, but it is one report.

**Working.** Total = file size + context memory + 0.8 GiB. Context memory per token = 2 (keys and values) × layers × KV heads × head size × 2 bytes. Layer figures are from each model's `config.json`.

| Model | Calculation | 8K | 16K |
|---|---|---|---|
| [Gemma 4 12B](https://huggingface.co/google/gemma-4-12B-it/blob/main/config.json) | 8 full layers × 1 head × 512, plus 40 sliding layers × 8 × 256 capped at 1,536 tokens | 0.59 GiB | 0.72 GiB |
| [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b/blob/main/config.json) | 40 layers × 8 × 128 | 1.25 GiB | 2.50 GiB |
| [Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/config.json) | 8 full layers × 4 × 256, plus about 0.05 GiB fixed state | 0.30 GiB | 0.55 GiB |
| [Nemotron Decision 8B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4/blob/main/config.json) | 34 layers × 8 × 128 (upper limit) | 1.06 GiB | 2.13 GiB |
| [Bonsai 27B](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json) | 16 full layers × 4 × 256, plus about 0.14 GiB fixed state | 0.64 GiB | 1.14 GiB |

- Nemotron must read its whole input [in one batch](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/src/llama-context.cpp#L2473-L2476), so its working buffers may exceed 0.8 GiB.
- The d1-2B figure is its file size plus about 1.4 GiB, a looser guess.
- 8K tokens should hold a form of a few pages plus one Section, but nobody has seen the real form yet ([#5](https://github.com/rahmed12/visNycDbUpdater/issues/5)).

## Libraries

| Library | Fit | Verdict |
|---|---|---|
| **llama.cpp + [`llama-cpp-2`](https://crates.io/crates/llama-cpp-2)** | Every general model here; CUDA or Vulkan; grammar support | **Try first** |
| **[mistral.rs](https://github.com/EricLBuehler/mistral.rs)** | Written in Rust; JSON-schema output; the only Rust route found for d1-2B's extraction answers | **Second; needed for d1-2B** |
| [ONNX Runtime GenAI](https://github.com/microsoft/onnxruntime-genai) | Runs on Windows with CUDA or DirectML and supports constrained output | Fallback. No official Rust binding, and [official packages have telemetry on by default](https://github.com/microsoft/onnxruntime-genai/blob/main/docs/Privacy.md) |
| [candle](https://github.com/huggingface/candle) | Rust building blocks | Not recommended: we would have to write the constrained output, and it has [no ready-made compressed version](https://github.com/huggingface/candle/tree/main/candle-transformers/src/models) of the three general models |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | Not researched in depth | Not assessed |

### llama.cpp from Rust

**Maturity**

- The crate is active: version 0.1.161 came out on 2026-11-03, with about 1.1 million recent downloads ([crates.io](https://crates.io/crates/llama-cpp-2)).
- Its README says it stays close to the raw C interface and ["does not follow semver meaningfully"](https://github.com/dialai-ca/llama-cpp-rs#readme). Pin an exact version.
- That release bundles llama.cpp from 2026-10-05, which includes the Gemma 4, Granite, Qwen3.5 and Mistral 3 architectures. It predates [b11556](https://github.com/ggml-org/llama.cpp/releases/tag/b11556), which Bonsai needs. The main branch bundles v1.1.1; the latest llama.cpp is [v1.2.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0).

**GPU backend**

- CUDA: on Windows the crate [links dynamically to NVIDIA's libraries](https://github.com/dialai-ca/llama-cpp-rs/blob/fb453e222eb4be31d09e9908af2e3124495bcc3e/llama-cpp-sys-2/build.rs#L1060-L1073), so the installer must include them. llama.cpp's own [zip of those files](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) is about 0.4 GB. NVIDIA's [licence](https://docs.nvidia.com/cuda/eula/index.html) lists them as redistributable, with conditions.
- Vulkan: a much smaller download (31 MB against 241–410 MB for llama.cpp's own Windows builds, before NVIDIA's files). Keep it as a fallback and compare speed.

**Constrained output**

- The crate offers [grammars, JSON schema conversion](https://github.com/dialai-ca/llama-cpp-rs/blob/fb453e222eb4be31d09e9908af2e3124495bcc3e/llama-cpp-2/src/lib.rs#L335) and an optional `llguidance` engine.
- The schema converter [skips unsupported features silently](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/grammars/README.md), so test each generated grammar.

**Turning off logs, caches and disk writes**

| Concern | What to do |
|---|---|
| Logs | By default they go to [stderr](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/include/llama.h#L1700-L1704), not a file. Call [`void_logs()`](https://github.com/dialai-ca/llama-cpp-rs/blob/fb453e222eb4be31d09e9908af2e3124495bcc3e/llama-cpp-2/src/llama_backend.rs#L90) before loading. Do not use `send_logs_to_tracing` |
| Error messages | Some grammar errors [contain generated text](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/src/llama-grammar.cpp#L1857). Never log or display raw errors |
| Prompt cache | The core library has no automatic disk cache. Past text stays in GPU memory until cleared. `clear_kv_cache()` [clears the data as well as the index](https://github.com/dialai-ca/llama-cpp-rs/blob/fb453e222eb4be31d09e9908af2e3124495bcc3e/llama-cpp-2/src/context/kv_cache.rs#L102-L107). Call it, then drop the context, on New Patient |
| Session files | Written only by functions such as [`llama_state_save_file`](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/include/llama.h#L884). Never call the crate's `save_session_file`, `state_save_file` or `state_seq_save_file` |
| Debug trace | [`LLAMA_MOE_CACHE_TRACE`](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/src/llama-moe-cache.cpp#L1261) can write a file. The shortlisted general models do not use that feature; clear `LLAMA_*` and `GGML_*` variables at startup anyway |
| CUDA cache | NVIDIA's driver can store compiled GPU code in [`%APPDATA%\NVIDIA\ComputeCache`](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html). This is program code, not prompts. Set `CUDA_CACHE_DISABLE=1` before CUDA starts |
| Extra parts | Leave out `mtmd` (images), the server, and RPC. RPC has its own [file cache](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/ggml/src/ggml-rpc/ggml-rpc.cpp#L2121) |

This comes from reading the source of llama.cpp v1.2.0, not from watching a running app. Confirm it with a file-write trace on Windows. Clearing buffers does not cover every working buffer or driver copy; [#4](https://github.com/rahmed12/visNycDbUpdater/issues/4) covers that.

**Nemotron needs extra work.** Its support was added on [2026-12-12](https://github.com/ggml-org/llama.cpp/pull/33620), and the prompt building and scoring live in the [server program](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/tools/server/server-decision.cpp#L1359), not the core library. We would have to rebuild that step in Rust. The core functions look sufficient, but this is untested.

### mistral.rs

- d1 support was [added on 2026-11-01](https://github.com/EricLBuehler/mistral.rs/commit/881bfb99e), after the latest release (v0.9.5, 2026-10-19). The newest version on [crates.io](https://crates.io/crates/mistralrs) is 0.8.1, from April. We would have to pin a git commit.
- Its d1 answers include the [copied text, its character span and a `found` probability](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/docs/src/content/docs/reference/decisions.md). llama.cpp's decision code accepts only choice, score and yes/no questions, so it has [no text extraction](https://github.com/ggml-org/llama.cpp/blob/7b923e60af99239b876f33c192b736623ab573cf/tools/server/server-decision.cpp#L318-L359).
- NVIDIA support on Windows [has no prebuilt version](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/docs/src/content/docs/reference/hardware-support.md), and native Windows builds [lack "some experimental features"](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/docs/src/content/docs/developer/from-source.md).
- To keep it quiet:
  - Load from a local folder and set `HF_HUB_OFFLINE=1`.
  - Do not call `with_logging()`; it is off by default in the Rust builders checked.
  - Leave `RUST_LOG` and `MISTRALRS_DEBUG` unset.
  - Turn off [prefix caching](https://github.com/EricLBuehler/mistral.rs/blob/3de766de0d2742f8362eef532d76f2be354bf9aa/docs/src/content/docs/guides/perf/throughput-tuning.mdx), which is on by default.
  - Leave out the agent, code-execution and server parts, which do write files.
- Its disk behaviour was checked less thoroughly than llama.cpp's.

## Licences for the installer

This is a reading of the texts, not legal advice.

| Licence | Applies to | Can we ship it? |
|---|---|---|
| Apache 2.0 | Gemma 4, Granite 4.2, Qwen3.5, Bonsai | Yes, with the licence and notices |
| [OpenMDW 1.1](https://github.com/OpenMDW/OpenMDW/blob/main/1.1/LICENSE.OpenMDW-1.1) | Nemotron Decision | Yes, with the licence and origin notices. The llama.cpp conversion is labelled Apache 2.0, but [NVIDIA's own notice](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16/blob/main/NOTICE) says OpenMDW 1.1; follow NVIDIA's |
| [LFM Open License 1.0](https://huggingface.co/LiquidAI/d1-2B/blob/main/LICENSE) | d1-2B | Conditional: no commercial use by an organisation with annual revenue of $10 million or more. Non-profits are exempt only for non-commercial or research use |
| MIT, or MIT/Apache 2.0 | llama.cpp, mistral.rs, `llama-cpp-2` | Yes, with notices |

## Looked at and left out

| Model | Reason |
|---|---|
| [Qwen4-35B-A3B](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | About 33 GiB at Q4_K_M; would rely on large system RAM |
| [MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF) | 8.49 GiB at Q4_K_M before any context |
| [Phi-4](https://huggingface.co/microsoft/phi-4-gguf) | 3.7% on Vectara, but 7.9–8.4 GiB at 4 bits before any context |
| [Ministral 3 8B](https://huggingface.co/mistralai/Ministral-3-8B-Instruct-2512-GGUF) | 21.7% unsupported content on Vectara |
| [Loyal 6GB](https://huggingface.co/LoyalAI/loyal-6gb) | Needs a patched llama.cpp; its maker calls it a first checkpoint still in training |

Other 2–4B general models were not reviewed in depth. They are worth a look if speed or memory becomes the problem.

## Open risks

1. **Abstention is unproven.** Zero unsupported answers is the pass mark, and no source shows that any of these models meets it.
2. **Memory is tight.** The desktop and browser figure is assumed. Gemma 4 12B could fail on a real 10 GB card even if it runs on the 24 GB development machine.
3. **Compression may change behaviour.** Published scores mostly use full-size weights.
4. **The best-matching model has the hardest licence** and the least mature Rust support (d1-2B).
5. **Fast-moving libraries.** Pin versions and test every upgrade.

## Questions for later tickets

- Will the organisation using or distributing this have revenue of $10 million or more? That decides whether d1-2B is allowed. ([#8](https://github.com/rahmed12/visNycDbUpdater/issues/8))
- How long is the Intake Form, and how many questions and dropdown options does a Section have? ([#5](https://github.com/rahmed12/visNycDbUpdater/issues/5))
- Which NVIDIA cards must work? The model's own [NVFP4 file targets Blackwell cards](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4), and older cards may need different CUDA files. ([#8](https://github.com/rahmed12/visNycDbUpdater/issues/8))
- Is an installer of roughly 6–8 GB acceptable? (estimate: model plus CUDA files)
- How much VRAM does the chosen browser use, and can it run without the GPU? ([#2](https://github.com/rahmed12/visNycDbUpdater/issues/2), [#7](https://github.com/rahmed12/visNycDbUpdater/issues/7))

## What to measure

Use made-up forms on the mock portal, with total GPU use limited to 10 GB. For each model record:

- Wrong answers and unsupported answers, counted separately
- Open Questions raised when the form did have the answer
- Whether each Source quote exists, and whether it backs the answer
- Dropdown accuracy, including "not stated"
- Peak VRAM with the browser open, and time per Section
- Any file written during a run
