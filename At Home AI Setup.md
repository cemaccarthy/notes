# Local LLM Coding Rig — Build Guide & Model Comparison
**Target use:** running open-weight models (Qwen, DeepSeek, gpt-oss, GLM, etc.) locally for coding — mainly single-file HTML/CSS/JS PWAs, Web Audio, IndexedDB/localStorage work.
**Written:** December 2026 · Prices in CAD, before 12% BC tax (GST+PST).

> [!warning] **Two honesty notes before you spend money:**
> 1. **Prices are estimates.** RAM and NAND prices spiked hard during 2026 because of AI datacentre demand. DDR5 kits and NVMe drives can swing 50%+ month to month. Re-price everything the week you buy.
> 2. **Model names age fast.** I can't verify the exact configs of the newest releases (e.g. Qwen3.6, any DeepSeek-V4 / GLM-5 generation). The *sizing math* in §2 is version-proof — use it on whatever model card you're looking at instead of trusting a name or a table row.

---

## 1. What actually matters (in order)

| Priority | Component | Why |
|---|---|---|
| 1 | **VRAM capacity (GB)** | If the model + context doesn't fit, speed is irrelevant. Hard wall. |
| 2 | **Memory bandwidth (GB/s)** | Token generation is bandwidth-bound, not compute-bound. |
| 3 | **System RAM (64–128 GB)** | Lets you offload MoE experts to CPU and still get usable speed. |
| 4 | **Prompt-processing compute** | Agentic coding sends 5k–30k token prompts. Weak prefill = 40s wait before every answer. |
| 5 | CPU single-core, NVMe speed, aesthetics | Mostly irrelevant. Don't overspend here. |

**Dense vs MoE — the single most important concept:**
- **Dense** (e.g. 32B): every parameter is read per token. Slow unless it's fully in VRAM.
- **MoE** (e.g. 30B total / 3B active): only a few billion params are read per token. You can keep attention + shared weights on the GPU and push the expert tensors into system RAM, and still get **15–30 tok/s**. This is why a cheap 24 GB card + 64 GB RAM punches way above its weight in 2026.

**Quantization:** Q4_K_M (or MXFP4 / AWQ 4-bit) is the default sweet spot. Q5/Q6 if you have spare VRAM. Below Q3, coding accuracy degrades noticeably — broken syntax, hallucinated APIs. Prefer "dynamic"/imatrix quants (e.g. Unsloth UD-*) which keep sensitive layers at higher precision.

---

## 2. Sizing math (works for any model, any year)

**Weights:**
```
VRAM_GB ≈ params_in_billions × (bits_per_weight / 8) × 1.10
Q4 ≈ 0.60 GB per billion params   |   Q5 ≈ 0.72   |   Q8 ≈ 1.10
```

**KV cache (context):**
```
bytes/token = 2 × layers × kv_heads × head_dim × bytes_per_element
```
Worked example, a 48-layer / 4-KV-head / 128-head_dim model at FP16: ≈ 98 KB per token →
**32k context ≈ 3.1 GB**, or ≈ 1.6 GB with `q8_0` KV quantization. Always enable flash attention + `q8_0` KV cache; the quality cost is negligible.

**Quick reference:**

| Model size | Q4 weights | +32k ctx (q8 KV) | Comfortable on |
|---|---|---|---|
| 8B dense | ~5 GB | ~6 GB | 8–12 GB VRAM |
| 14B dense | ~9 GB | ~11 GB | 16 GB |
| 24–32B dense | ~14–20 GB | ~17–24 GB | 24 GB (tight at 32B) |
| 30B-A3B MoE | ~18 GB | ~20 GB | 24 GB, or 16 GB + offload |
| 70B dense | ~41 GB | ~45 GB | 48 GB (2×24) |
| ~110B-A12B MoE | ~63 GB | ~67 GB | 48 GB + 64 GB RAM offload |
| ~235B-A22B MoE | ~135 GB | ~140 GB | 128 GB unified, or 96 GB+ offload (slow) |
| 671B-A37B MoE | ~380 GB | — | Not a desktop project. See §4.2 |

---

## 3. Build tiers

### Tier A — "16 GB Starter" · ~$1,900–2,300
Runs 8–14B dense fast, gpt-oss-20b-class MoE fast, 30B-A3B-class with offload.

| Part | Pick | Est. CAD |
|---|---|---|
| CPU | Ryzen 5 7600 / Ryzen 7 7700 (AM5) | $240–400 |
| Board | B650 (one PCIe 4.0/5.0 x16 slot) | $180–230 |
| RAM | 32 GB DDR5-6000 CL30 (2×16) | $300–450 |
| GPU | RTX 5060 Ti **16 GB** (never the 8 GB version) | $600–720 |
| SSD | 1 TB Gen4 NVMe | $160–260 |
| PSU | 750 W Gold, ATX 3.x | $140–180 |
| Case + cooler | Airflow mesh + Thermalright Peerless Assassin | $170–220 |

**Expected:** 14B Q4 ≈ 25–35 tok/s · 20B-A3.6B MoE ≈ 45–60 tok/s · 30B-A3B Q4 w/ offload ≈ 12–20 tok/s.
**Weakness:** 32 GB RAM caps your offload ceiling. Buy 2×16 so you can add 2×16 later (4 DIMMs run slower on AM5 — 5600 or less).

---

### Tier B — [!sparkle] "Used 3090, 24 GB" · ~$2,700–3,300 — **my recommendation for you**
Same as Tier A but: **64 GB DDR5 (2×32)** and a **used RTX 3090 24 GB** (~$900–1,300 used), 850 W PSU.

Why it wins for your use case:
- 936 GB/s bandwidth — roughly 2× a 5060 Ti.
- 24 GB fits a 30B-A3B Coder-class MoE **entirely in VRAM at Q4 + 32k context** → ~90–130 tok/s. That's faster than you can read, which is exactly what you want for iterative UI tweaking.
- 64 GB RAM means 110B-class MoE models run via expert offload at ~10–20 tok/s as a "big brain" fallback.
- NVLink is *not* needed; ignore it.

**Expected:** 14B Q4 ≈ 40–50 · 32B dense Q4 ≈ 25–30 · 30B-A3B Q4 ≈ 90–130 · 110B-A12B Q4 offload ≈ 12–20 tok/s.

---

### Tier C — "Dual 3090, 48 GB" · ~$4,600–5,600
For 70B dense and 110–120B MoE at good speed.

- CPU: Ryzen 9 7900/9900X · Board: **X670/X870 with x8/x8 PCIe bifurcation** (verify in the manual — most B-series boards give you x16 + x4 and will bottleneck card #2)
- 96–128 GB DDR5 · 2× used 3090 · **1200 W Gold/Platinum** · full-size case with 3-slot spacing between cards
- Power-limit each card to 260–280 W: you lose ~5% speed and drop ~100 W of heat. Blower-style or hybrid cards preferred; two open-air 3090s stacked = thermal throttling.
- **Circuit check:** a standard 15 A / 120 V bedroom circuit tops out near 1,500 W continuous. This rig under full load plus a monitor is close to that. Don't share the circuit with a space heater.

**Expected:** 70B Q4 ≈ 15–20 · 117B-A5B MoE ≈ 25–40 tok/s. Prompt processing stays strong (unified-memory boxes can't say that).

---

### Tier D — Single RTX 5090 32 GB · ~$4,300–5,200
1,792 GB/s, one card, one slot, ~575 W, warranty, no used-market gamble. 32 GB fits 32B dense at Q4 with real context and 30B-A3B at Q6/Q8. **But:** ~2.5–3× the price of a used 3090 for +8 GB. Only worth it if you also game/render, or refuse to buy used.

### Tier E — Not a build, but compare before you commit: unified memory
| Option | Memory / bandwidth | Est. CAD | Trade-off |
|---|---|---|---|
| Ryzen AI Max+ 395 mini PC (Strix Halo) | 128 GB / ~256 GB/s | $2,800–3,600 | Fits 120–235B MoE; **slow prefill** — painful for 20k-token agent prompts |
| Mac Studio (M4 Max, 128 GB) | 128 GB / ~546 GB/s | $4,500+ | Fast, silent, great prefill; MLX ecosystem; not upgradeable |
| Mac Mini M4 Pro 64 GB | 64 GB / ~273 GB/s | ~$2,600 | Silent 30–70B MoE box |

These are "run huge models slowly" machines. For **coding agents**, Tier B/C's fast prompt processing usually beats them in real wall-clock time.

---

## 4. Model comparison

### 4.1 The table
Ratings are qualitative reputational tiers for **code generation**, not benchmark numbers — verify against current Aider polyglot / SWE-bench Verified / LiveCodeBench results.

| Model | Total / active | Type | Q4 footprint | Code | Context | License | Verdict |
|---|---|---|---|---|---|---|---|
| **Qwen3-Coder-30B-A3B** | 30B / 3B | MoE | ~18 GB | **A−** | 256k (native) | Apache 2.0 | 🏆 Best all-round pick for a 24 GB card. Fast, agentic, strong JS/HTML |
| Qwen3-30B-A3B (Instruct/Thinking) | 30B / 3B | MoE | ~18 GB | B+ | 128k+ | Apache 2.0 | General reasoning + chat; Thinking mode for logic |
| Qwen3-32B | 32B | Dense | ~20 GB | B+ | 128k | Apache 2.0 | Solid, but slower than the MoE at equal quality |
| Qwen3-14B | 14B | Dense | ~9 GB | B | 128k | Apache 2.0 | Best 16 GB-card dense option |
| Qwen3-8B / 4B | 8B / 4B | Dense | ~5 / 3 GB | C+ / C | 32–128k | Apache 2.0 | Autocomplete, quick edits, low-end hardware |
| Qwen3-235B-A22B | 235B / 22B | MoE | ~135 GB | A | 256k | Apache 2.0 | Frontier-ish. Needs 128 GB unified or heavy offload |
| Qwen3-Coder-480B-A35B | 480B / 35B | MoE | ~270 GB | A+ | 256k–1M | Apache 2.0 | Not a home rig. Rent it |
| Qwen2.5-Coder-7B/14B **base** | 7–14B | Dense | 4–9 GB | B (FIM) | 32k | Apache 2.0 | Still the best cheap **fill-in-middle autocomplete** |
| **gpt-oss-20b** | 21B / 3.6B | MoE | ~13 GB (MXFP4) | B+ | 128k | Apache 2.0 | 🏆 Best model that fits a 16 GB card. Great reasoning/size ratio |
| **gpt-oss-120b** | 117B / 5.1B | MoE | ~63 GB (MXFP4) | A− | 128k | Apache 2.0 | 🏆 Best quality-per-GB for a 48 GB + RAM rig |
| **GLM-4.5-Air / 4.6-Air** | 106B / 12B | MoE | ~62 GB | A− | 128k | MIT | Excellent agentic/tool-calling; strong frontend output |
| GLM-4.5 / 4.6 (full) | 355B / 32B | MoE | ~200 GB | A | 128k+ | MIT | Cloud tier |
| **DeepSeek-V3.x / R1** | 671B / 37B | MoE | ~380 GB | A / A (reason) | 128k | MIT-ish model licence | ❌ See §4.2 |
| DeepSeek-R1-Distill-Qwen-14B/32B | 14/32B | Dense | 9 / 20 GB | B / B+ | 128k | MIT | Reasoning traces, verbose; weaker at code than Qwen3-Coder |
| DeepSeek-Coder-V2-Lite | 16B / 2.4B | MoE | ~10 GB | B− | 128k | DeepSeek licence | Lightweight, dated |
| Devstral Small (24B) | 24B | Dense | ~14 GB | B+ | 128k | Apache 2.0 | Purpose-built for agent scaffolds; good on 24 GB |
| Mistral Small 3.x 24B | 24B | Dense | ~14 GB | B | 128k | Apache 2.0 | Clean prose, low latency, multimodal variants |
| Gemma 3 27B / 12B | 27/12B | Dense | ~16 / 8 GB | B− / C+ | 128k | Gemma terms | Vision + long context; weaker code than Qwen |
| **Qwen3-VL-30B-A3B** | 30B / 3B | MoE | ~19 GB | B+ | 256k | Apache 2.0 | 🏆 **Screenshot → code.** Very relevant for your UI work |
| Llama 3.3 70B | 70B | Dense | ~41 GB | B | 128k | Llama licence | Good prose; eclipsed by MoEs for coding |
| Llama 4 Scout | 109B / 17B | MoE | ~62 GB | B− | Huge (10M) | Llama licence | Context gimmick, mediocre code |
| MiniMax-M2 | 230B / 10B | MoE | ~130 GB | A− | 128k+ | MIT | Strong agent/coding; 128 GB unified territory |
| Kimi K2 | 1T / 32B | MoE | ~550 GB | A | 128k+ | Modified MIT | Datacentre only |
| Granite 4.0 / Seed-OSS / EXAONE / Phi-4 | 4–36B | Mixed | 3–22 GB | C+–B | varies | mostly Apache | Worth a look for niche/edge use; not first picks |

### 4.2 DeepSeek reality check
The models people mean by "DeepSeek" (V3.x, R1) are **671B-parameter MoEs**. Even at aggressive 2-bit quants you're at ~180–220 GB, needing a server-class EPYC box with 256–512 GB RAM, and you'd get single-digit tokens/sec. **Do not build around DeepSeek.** Your options:
1. Run the **R1 distills** (14B/32B) locally for reasoning-style output.
2. Use DeepSeek via API — it's cheap — and keep Qwen/gpt-oss local for everything private or offline.
3. If you want DeepSeek-grade quality *locally*, the realistic substitutes are **gpt-oss-120b** or **GLM-Air** at Q4 with expert offload.

### 4.3 About Qwen3.6 specifically
Qwen's ladders have been stable across generations: roughly **4 / 8 / 14 / 32B dense**, plus **30B-A3B** and **235B-A22B** MoE, plus a **-Coder** variant. If Qwen3.6 follows that pattern, **the 30B-A3B-Coder-class release is your target** and Tier B runs it fully in VRAM at Q4. Before downloading, check the model card for: total params, active params, layer count, KV heads, native context. Plug those into §2 — that tells you what fits, regardless of what the version number says.

### 4.4 Picks by VRAM
| Your VRAM | Daily driver | Big-brain fallback | Autocomplete |
|---|---|---|---|
| 12 GB | Qwen3-8B Q5 | — | Qwen2.5-Coder-1.5B base |
| 16 GB | **gpt-oss-20b** | Qwen3-30B-A3B Q4 + offload | Qwen2.5-Coder-3B base |
| 24 GB | **Qwen3-Coder-30B-A3B Q4/Q5** | GLM-Air / gpt-oss-120b + offload | Qwen2.5-Coder-7B base |
| 32 GB | Qwen3-Coder-30B-A3B Q6 | Qwen3-32B Q5 | same |
| 48 GB | **gpt-oss-120b MXFP4** or GLM-Air Q4 | Llama 3.3 70B Q4 | same |
| 128 GB unified | MiniMax-M2 / Qwen3-235B Q3–Q4 | — | same |

---

## 5. Recommended stack for your projects

**Inference:** `llama.cpp` (`llama-server`) or **LM Studio** if you want a GUI. Ollama is convenient but hides the offload flags you'll want. For MoE-on-CPU offload, `ik_llama.cpp` is often faster than mainline.

```bash
# 24 GB GPU, 30B-A3B MoE, fully on GPU
llama-server -m qwen3-coder-30b-a3b-Q4_K_M.gguf \
  -ngl 99 -c 32768 -fa --cache-type-k q8_0 --cache-type-v q8_0 \
  --host 127.0.0.1 --port 8080

# 24 GB GPU + 64 GB RAM, 110B-class MoE: keep attention on GPU, experts on CPU
llama-server -m glm-air-Q4_K_M.gguf \
  -ngl 99 --n-cpu-moe 28 -c 16384 -fa \
  --cache-type-k q8_0 --cache-type-v q8_0 --port 8080
```
Tune `--n-cpu-moe` down until you're at ~22 GB VRAM used. That number is your speed dial.

**Editor:** VS Code + **Cline/Roo Code** (agentic, edits files) or **Continue.dev** (chat + autocomplete), pointed at `http://localhost:8080/v1`. Load a small base coder model separately for FIM autocomplete.

**Frontend:** Open WebUI for general chat and model swapping.

**Practical settings for JS/PWA work:**
- Temp 0.2–0.6, top_p 0.9, repeat penalty ~1.05. Reasoning models: keep thinking **on** for logic bugs, **off** for boilerplate.
- Context: 32k is plenty for a single-file app. Don't set 256k "because it's supported" — you'll burn VRAM for nothing.
- Feed the model your **actual file**, not a description. Local models are much better at editing existing code than architecting from scratch.
- **Known local-model weak spots:** iOS Safari quirks (audio autoplay unlock, `apple-touch-icon` behaviour, IndexedDB eviction, PWA standalone-mode gotchas), and precise Web Audio scheduling. Expect to correct these. A 30B local model is a fast junior dev, not a senior one.
- **Hybrid is the sane workflow:** local for iteration, refactors, autocomplete, and offline work; a frontier cloud model for the genuinely stuck 20 minutes.

---

## 6. Setup checklist

- [ ] BIOS: enable **Above 4G Decoding** + **Resizable BAR**; set PCIe to Gen4 if Gen5 is flaky; enable EXPO/XMP.
- [ ] OS: **Ubuntu LTS** (24.04 or newer) — CUDA/ROCm tooling is far less friction than Windows. Windows + WSL2 works but loses a little VRAM to the desktop.
- [ ] Install NVIDIA driver + CUDA runtime; verify `nvidia-smi`.
- [ ] `watch -n1 nvidia-smi` while loading — confirm you're not spilling into shared/system memory (that's the silent 10× slowdown).
- [ ] Benchmark before/after every flag change: `llama-bench -m model.gguf -ngl 99`. Record **pp** (prompt) and **tg** (generation) separately.
- [ ] Storage: budget ~1 GB per 2B params per quant. A 2 TB drive fills faster than you think. Keep 2–3 quants max per model.

## 7. Used 3090 buying checklist
- Test in person: 20-minute inference loop + `memtest_vulkan` for VRAM errors.
- Ask about mining history; ex-mining cards are often fine but check for **replaced thermal pads** and fan noise.
- 3090s have **VRAM on the back of the PCB** — it cooks. Repadding (~$30) is a normal maintenance job.
- Prefer 2-slot / blower / hybrid designs if you might add a second card.
- Power-limit to 270 W and undervolt: ~5% perf loss, much cooler and quieter.
- Private sale: no warranty. Price it accordingly vs. a new 5060 Ti/5070 Ti.

## 8. Running cost & comfort (Aldergrove)
- BC Hydro ≈ **$0.11–0.14/kWh**. A 500 W rig, 4 h/day ≈ 60 kWh/month ≈ **$7–9/month**. Electricity is not your cost problem; hardware is.
- 500–900 W of GPU heat in a bedroom is noticeable in summer. Undervolt, and put the tower under the desk, not beside your head.
- Two 3090s under load are loud. If you're in a shared space, Tier B (one card) or a Mac is the more livable choice.

## 9. What NOT to spend money on
- [!cross] Threadripper/EPYC, 8-channel RAM — only justified for 400B+ models, which you shouldn't target.
- [!cross] 8 GB GPUs, or SLI/NVLink for inference.
- [!cross] Gen5 NVMe, 360 mm AIOs, RGB, 1600 W PSUs on a single-card build.
- [!cross] AMD/Intel GPUs *for a first build* — Vulkan/ROCm/SYCL work and the R9700 32 GB / Arc B60 24 GB are interesting value, but CUDA is still the path of least resistance. Revisit once you're comfortable.
- [!cross] Buying 128 GB of DDR5 at 2026 prices "just in case." Start at 64 GB.

## 10. Upgrade path
Tier A → swap GPU to a used 3090/5090 later (keep PSU ≥850 W) → add RAM → add a second GPU only if the board does x8/x8. Buy the case, PSU, and board once, properly.

## 11. Verify before buying
- Model cards on Hugging Face (params, active params, layers, KV heads, licence).
- r/LocalLLaMA hardware/benchmark threads for real tok/s on *your* exact GPU + quant.
- Aider polyglot, SWE-bench Verified, LiveCodeBench for current coding rankings.
- Canada Computers / Memory Express (Metro Vancouver pickup), Newegg.ca, Amazon.ca for live pricing; Facebook Marketplace / Craigslist Vancouver for used 3090s.

---

### TL;DR
**Build Tier B**: AM5 Ryzen 7 + 64 GB DDR5 + **used RTX 3090 24 GB** + 2 TB NVMe + 850 W, Ubuntu LTS, ~**$2,700–3,300 CAD**.
**Run Qwen3-Coder-30B-A3B at Q4_K_M** as your daily driver (~100 tok/s), **gpt-oss-120b or GLM-Air** with expert offload when you need more brain, and a **Qwen2.5-Coder base** model for autocomplete.
**Skip DeepSeek locally** — it's a 671B datacentre model; use the distills or the API.
