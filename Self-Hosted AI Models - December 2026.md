# Self-Hosted AI Models: Comparison by Purpose (December 2026)

> Compiled 20 December 2026 from public benchmark roundups and model cards. Open-weight releases move fast, so re-check before buying hardware. Memory figures are approximate and assume 4-bit quantization unless noted; leave a few GB extra for context (KV cache).

---

## TL;DR: what to run on what you have

| Your hardware | Best general pick | Best coding pick | Notes |
|---|---|---|---|
| Phone / 8 GB laptop | Gemma 4 E2B / E4B | — | Tiny on-device models; fine for summaries and simple chat |
| 8–12 GB GPU (e.g. RTX 3060/4070) | Gemma 4 12B (~8 GB) | Gemma 4 12B | Autocomplete, single-file edits; not for long agent runs |
| 16 GB GPU / 16 GB Mac | gpt-oss-20b (~16 GB) | gpt-oss-20b or Devstral Small 2 (~15 GB) | gpt-oss-20b is efficient MoE (3.6B active) |
| 16–20 GB | Gemma 4 26B A4B (~18 GB) | Qwen3.8-27B (tight fit) | |
| **24 GB GPU (RTX 3090/4090) or 32 GB Mac** | **Qwen3.8-27B (~17–18 GB)** | **Qwen3.8-27B** or Qwen4-35B-A3B (3–4 bit, short context) | The sweet spot for home self-hosting |
| 32–48 GB (RTX 5090, dual GPU, 48–64 GB Mac) | Qwen4-35B-A3B (~37 GB) | Qwen4-35B-A3B | Long agentic sessions, 1M context |
| 64–128 GB unified memory (Mac Studio, Strix Halo) | gpt-oss-120b | Qwen3-Coder-Next (80B/3B, ~44 GB) | Big MoE models with small active params run well here |
| ~180 GB+ (multi-GPU workstation, 192 GB+ Mac) | GLM-5.3-Flash (320B/18B, ~176 GB) | GLM-5.3-Flash | MIT license |
| Server node (8× H100/H200/B200) | DeepSeek V4.1 Flash (~510 GB) | DeepSeek V4.1 Flash / GLM-5.3 | Near-frontier, MIT |
| Multi-node datacenter | Kimi K3.1 Pro (~1.56 TB) | Kimi K3.1 Pro | Best open model overall, but not realistic at home |

---

## 1. General chat, writing & reasoning

| Model | Maker | Size (total / active) | Context | License | Approx. memory | Strengths |
|---|---|---|---|---|---|---|
| **Kimi K3.1 Pro** | Moonshot AI | 2.8T / 104B | 1M | Custom (Kimi) | ~1.56 TB | Tops most open-weight leaderboards as of Dec 2026 |
| **DeepSeek V4.1 Flash** | DeepSeek | 552B MoE | 1M | MIT | ~510 GB | Best permissively licensed large model |
| **DeepSeek V4 Pro** | DeepSeek | 1.6T / 49B | 1M | MIT | Very large | Strong generalist, long context |
| **Mistral Large 4** | Mistral | ~1T | 1M | Check checkpoint | 8-GPU node | European option; Mistral pitches it for coding |
| **Tencent Hy4** | Tencent | Large | — | Custom | Server | #2 on some independent indexes |
| **gpt-oss-120b** | OpenAI | 117B / 5.1B | 128K | Apache 2.0 | ~65 GB | Fast reasoning and tool use; runs on a big Mac or 80 GB GPU |
| **Qwen3.8-27B** | Alibaba | 27B dense | 262K (→1M) | Apache 2.0 | ~17–18 GB | Best all-rounder for a single 24 GB GPU; multimodal |
| **Gemma 4 31B** | Google | 30.7B dense | 256K | Apache 2.0 | ~20 GB | Many languages, image input, native function calling |
| **gpt-oss-20b** | OpenAI | 21B / 3.6B | 128K | Apache 2.0 | ~16 GB | Best for 16 GB machines |

**Pick:** Qwen3.8-27B for a single consumer GPU; gpt-oss-120b if you have 64–128 GB of unified memory; DeepSeek V4.1 Flash if you have server hardware and want MIT terms.

---

## 2. Coding & agentic coding

| Model | Size | License | Memory (4-bit) | Notes |
|---|---|---|---|---|
| **Qwen4-35B-A3B** (Dec 4, 2026) | 35B / 3B active (+20B n-gram table) | Apache 2.0 | 37 GB (runs on 24 GB at 3–4 bit with short context) | Newest strong local coder; very verbose thinking, so turn reasoning off for quick edits |
| **Qwen3.8-27B** | 27B dense | Apache 2.0 | ~18 GB | 61.7% SWE-bench Pro on one GPU; widely recommended all-round local coder |
| **Qwen3-Coder-Next** | 80B / 3B | Apache 2.0 | ~44 GB | Built for agent tools (Claude Code, Cline, Qwen Code, Kilo) |
| **Qwen3-Coder 30B-A3B** | 30.5B / 3.3B | Apache 2.0 | ~19 GB | Very fast on a 24 GB card |
| **Devstral Small 2** | 24B dense | Apache 2.0 | ~15 GB | Agentic multi-file edits, 256K context |
| **Gemma 4 12B** | 12B | Apache 2.0 | ~8 GB | Autocomplete/tab-completion on small GPUs |
| **GLM-5.3-Flash** | 320B / 18B | MIT | ~176 GB | Workstation-class; strong terminal/agent performance |
| **DeepSeek V4.1 Flash 1214** | 552B | MIT | ~510 GB | Leading permissive agentic coder (77.0 DeepSWE) |
| **Kimi K3.1 Pro / GLM-5.3** | 2.8T / 753B | Custom | 0.75–1.5 TB | Top of open coding benchmarks; datacenter only |

**Pick:** Qwen3.8-27B on 24 GB; Qwen4-35B-A3B on 32 GB+; Devstral Small 2 or gpt-oss-20b on 16 GB.

---

## 3. Vision / multimodal (images, documents, screenshots)

| Model | Inputs | Size | License | Fit |
|---|---|---|---|---|
| **Qwen3.8-27B** | Text + image | 27B | Apache 2.0 | Single 24 GB GPU; top pick for general multimodal |
| **Gemma 4 (E2B → 31B)** | Text + image | 2B–31B | Apache 2.0 | Widest range of sizes, phone to workstation |
| **Muse Spark Open** (Meta) | Text, image, audio, video | 816B / 42B | Muse Model License | Single B200 node (NVFP4); best open omni-modal |
| **GLM-5.3-Flash** | Multimodal | 320B / 18B | MIT | Workstation |

---

## 4. Image generation

| Model | Maker | VRAM | License | Best for |
|---|---|---|---|---|
| **Ming-Image-0.2-Design** | Ant Group | 24 GB (INT8) | MIT | Highest-rated open image model; design work, correct text |
| **MiniMax H3-Image** | MiniMax | 24 GB (GGUF, 1 MP) / 80 GB+ at 2K | Restricted (under $1M revenue; excludes US/EU/UK/KR) | Photorealistic people, hands, editing |
| **Qwen-Image-2.1** | Alibaba | 16 GB | Research only | Portraits, English/Chinese text |
| **FLUX 3 Image Klein** | Black Forest Labs | 8 GB (INT8) | Free under $5M revenue | Illustration and game art on a normal gaming GPU |
| **Fibo 2.0 Dev** | Bria | ~32 GB | Non-commercial | Product shots with structured JSON prompts |
| **Ideogram 4.0 / 4.6** | Ideogram | 24 GB (NF4) | 4.0 non-commercial; 4.6 under $1M | Posters, logos, precise text layout |
| **FLUX.1 schnell / SDXL** | BFL / Stability | 8–24 GB | Apache 2.0 / OpenRAIL++ | Older but fully commercial; huge LoRA/plugin ecosystem |

**Pick:** Ming-Image-0.2-Design on 24 GB (and its MIT license is the cleanest); FLUX 3 Klein for 8–12 GB cards. **Check licenses carefully** — many top image models restrict commercial use.

---

## 5. Speech-to-text (transcription)

| Model | Size | Strengths |
|---|---|---|
| **NVIDIA Nemotron 3.5 Transcribe** (Oct 2026) | — | Most accurate open model on the Open ASR Leaderboard (5.33% avg WER) |
| **NVIDIA Parakeet TDT 0.6B v3** | 0.6B | Beats Whisper large-v3 at a quarter the size; fast even on CPU |
| **NVIDIA Canary-Qwen 2.5B** | 2.5B | Very high English accuracy |
| **Whisper large-v3** (+ whisper.cpp) | 1.5B | Still the most versatile and multilingual; runs anywhere |
| **Nemotron streaming models** | Small | Live, as-you-speak transcription |

---

## 6. Text-to-speech

| Model | Size | License | Strengths |
|---|---|---|---|
| **Kokoro** | 82M | Apache 2.0 | Tiny, natural-sounding, runs without a GPU |
| **Breeze TTS 2** | ~3B | Non-commercial | Tops blind listening boards (beats ElevenLabs v3) |
| **Chatterbox** (Resemble AI) | — | MIT | Voice cloning with a permissive license |
| **Qwen3-TTS** | — | Open | Streaming, expressive, free-form voice design |
| **Fish Audio S2 Pro** | 8B / 1.7B | Check | Emotion and pronunciation control, zero-shot cloning |
| **Piper** | Tiny | MIT | Home Assistant / Raspberry Pi voice |
| **KittenTTS** | 15M | Open | <25 MB, CPU-only |

---

## 7. Fully open (data + code + weights)

**Olmo 3.1** (Ai2) is the go-to when you need training data, code and intermediate checkpoints, e.g. for research, auditing or compliance. **Apertus** (Swiss AI, Apache 2.0) is a transparent multilingual alternative.

---

## Licenses at a glance

| Most permissive (Apache 2.0 / MIT) | Custom / restricted — read before commercial use |
|---|---|
| Qwen3.x small/medium, Qwen4-35B-A3B, Gemma 4, gpt-oss, Devstral Small 2, DeepSeek V4/V4.1, GLM-5.2, GLM-5.3-Flash, Ming-Image | Kimi K3/K3.1, GLM-5.3, Muse Spark Open, MiniMax (non-commercial default), Nemotron (NVIDIA/OpenMDW), Qwen3.8-Max, most top image models |

---

## How to run them

| Tool | Best for |
|---|---|
| **Ollama** | Easiest start; CLI + GUI + local API; plugs into Claude Code, Continue, Cline (`localhost:11434`) |
| **LM Studio** | Desktop GUI; OpenAI- and Anthropic-compatible local endpoints |
| **llama.cpp** | Maximum control over GGUF quantization; CPU/GPU/Mac |
| **vLLM / SGLang** | Multi-user serving on real GPUs; high throughput |
| **MLX** | Fastest option on Apple Silicon |
| **ComfyUI** | Image (and video) generation workflows |
| **Unsloth GGUF builds** | Smart quantizations that squeeze bigger models into less memory |

**Rules of thumb**
- 4-bit (Q4) is the usual sweet spot of quality vs. size; Q5/Q6 if memory allows.
- MoE models (e.g. "35B-A3B") need memory for *all* parameters but run at the speed of the *active* ones — ideal for Macs and unified-memory PCs.
- Long contexts cost a lot of extra memory; budget for it on agentic coding.
- Benchmark claims vary widely between sources (independent indexes disagree by 3× on the open-vs-closed gap). Test on your own tasks.

---

## Sources

- Morph — Best Open Source LLMs (Dec 2026): https://www.morphllm.com/best-open-source-llm
- Vals.ai — Best Open Source LLMs: https://www.vals.ai/content/best-open-source-llm
- Thunder Compute — Best Open Source LLMs (Dec 2026): https://www.thundercompute.com/blog/best-open-source-llms
- Unite.AI — 10 Best Open-Weight LLMs: https://www.unite.ai/best-open-source-llms/
- BenchLeader — Best open-weights LLM: https://www.benchleader.com/best/open-weights-llm
- AgentsPulse — Best Open Weight Models: https://agentspulse.github.io/tutorials/best-open-weight-models/
- Projedefteri — Best Local LLM for Coding (By VRAM): https://projedefteri.com/en/blog/best-local-llm-for-coding/
- Layer3 Labs — Best Local LLM for Coding: https://www.layer3labs.io/guides/best-local-llm-for-coding
- VDF.ai — 10 Local Coding Models Compared: https://vdf.ai/blog/best-local-llm-for-coding/
- Gramosoft — Best Local LLMs in 2026: https://blog.gramosoft.tech/best-local-llms/
- Pinggy — Best Open-Weight Image Models: https://pinggy.io/blog/best_free_open_source_ai_image_generators_to_self_host/
- Apidog — Best Open-Source Speech-to-Text: https://apidog.com/blog/best-open-source-speech-to-text-models/
- OpenWhispr — Parakeet vs Whisper vs Nemotron: https://openwhispr.com/blog/parakeet-vs-whisper-vs-nemotron
- Pinggy — Best Self-Hosted TTS Models: https://pinggy.io/blog/best_open_source_self_hosted_text_to_speech_models/
- Wikipedia — Qwen, Ollama: https://en.wikipedia.org/wiki/Qwen , https://en.wikipedia.org/wiki/Ollama
