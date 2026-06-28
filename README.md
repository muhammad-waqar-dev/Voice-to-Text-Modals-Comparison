# 🎙️ Voice to Text — Free & Open-Source STT Models Comparison (2026)

A single-page, self-contained reference that compares **free**, **open-source / open-weights**
voice-to-text (Automatic Speech Recognition, ASR) models you can run with **no credit card** —
either self-hosted on your own CPU/GPU or via a free, no-card host (Hugging Face, Groq).

The catalog covers the latest 2025–2026 frontier audio models alongside established and
lightweight/edge options, and rates each one on the dimensions that matter when you actually
have to ship: parameters, context window, speed, latency, accuracy, limitations, license,
free run path, and how it fits into different tech stacks.

## 🔗 Live demo

**▶️ [Open the live demo](https://voice-to-text-modals-comparison.muhammad-waqar-dev.workers.dev/)** — hosted on Cloudflare Workers, nothing to install.

[![App screenshot — Voice to Text STT models comparison](app.png)](https://voice-to-text-modals-comparison-muhammad-waqar-dev.workers.dev/)

> ⚠️ **For educational purposes only.** Data is current as of **June 2026** and gathered from
> public model cards, papers, and leaderboards. This is the fastest-moving area in AI — specs,
> quotas, and rankings drift weekly. Re-verify against official sources before committing.

---

## 📄 What's in here

| File | Description |
| --- | --- |
| [`models-comparison.html`](models-comparison.html) | The interactive comparison page — open it in any browser. |
| [`styles.css`](styles.css) | All page styling (linked by the HTML). |
| [`app.png`](app.png) | Screenshot of the page (used in this README). |
| `README.md` | This file. |

The page has **no build step, no dependencies, and no network calls** — the JavaScript is inline
and the styling lives in `styles.css`. Keep the two files together in the same folder and just open
`models-comparison.html`.

---

## 🚀 How to use

1. Download or clone this folder.
2. Double-click **`models-comparison.html`** (or open it in any modern browser).

That's it — no server, no install, no internet connection required.

### Interacting with the table

- **🔎 Search box** — live-filters rows by model name, language, feature, or any text in the table.
- **Category chips** — quick filters:
  - 🆕 **Frontier 2025–26** — newest large audio/omni models
  - 🌍 **Multilingual** — broad language coverage
  - 📱 **Lightweight / Edge** — runs on-device / low resource
  - 🇨🇳🇯🇵 **CN / JP** — strong Chinese / Japanese specialists
  - ☁️ **Free hosted (no card)** — usable via a free API without a credit card

---

## 📊 What the comparison covers

Each model is rated across these columns:

- **Type** — ASR-only, ASR + translate, audio foundation model, omni-modal, hosted API, etc.
- **Params / Size** — model size (and on-disk footprint where relevant)
- **Languages (CN/JP)** — coverage, with Chinese/Japanese strength flagged
- **Window size** — max audio per pass (e.g. Whisper's 30 s vs. VibeVoice's 60 min single-pass)
- **Speed** — throughput (e.g. RTFx = ×-faster-than-realtime)
- **Response rate / latency** — TTFT (time-to-first-token) and real-time suitability
- **Accuracy** — benchmark WER / leaderboard standing where available
- **Key limitations** — the practical gotchas
- **License** — MIT, Apache-2.0, CC-BY, CC-BY-NC, custom, etc.
- **Free run path (no card)** — self-host vs. free hosted access
- **Stack fit** — how it plugs into Python, Java, React Native, Flutter, or the web

### Models included

**Frontier (2025–2026):** VibeVoice-ASR · Qwen3-ASR · Voxtral (Mini/Small/Realtime) ·
Kimi-Audio-7B · GLM-4-Voice-9B · Qwen3-Omni-30B-A3B

**Established multilingual:** Whisper (tiny→large-v3/turbo) · NVIDIA Canary-Qwen 2.5B ·
NVIDIA Parakeet TDT 0.6B · IBM Granite Speech · Meta MMS · Meta SeamlessM4T v2 ·
Wav2Vec 2.0 / HuBERT

**Lightweight / edge / offline:** Vosk · Moonshine · Silero STT

**CN / JP specialists:** SenseVoice · Paraformer · FunASR · Kotoba-Whisper · ReazonSpeech

**Free hosted (no card):** Groq (Whisper large-v3/turbo) · Hugging Face Inference · Web Speech API

---

## 🧭 Quick recommendations

- **MVP, free, no card:** Groq Whisper large-v3 — fast, generous free tier, 99+ languages, just an HTTP call.
- **Self-host / privacy:** `faster-whisper` (large-v3-turbo on GPU, INT8 on CPU) — no quota, free forever.
- **Best new multilingual + CN/JP:** Qwen3-ASR or VibeVoice-ASR.
- **CN / JP specialists:** SenseVoice (CN+JP) · Paraformer (Mandarin) · Kotoba-Whisper (JP).
- **Offline mobile:** Vosk (~50 MB, Android+iOS) or Moonshine (<200 ms edge).
- **Most accurate open-weights:** Voxtral Small (2.9% AA-WER) · IBM Granite 4.1 2B (5.33% WER).

---

## 🔒 Privacy

This page is a fully static, client-side document. It collects no personal data, sets no cookies,
loads no analytics or trackers, and sends nothing to any server — everything runs locally in your
browser.

Note: some **services** listed in the table (e.g. Groq, Hugging Face, and the browser Web Speech
API) process audio on **their own** servers under **their own** privacy policies. Review those
policies before sending any sensitive or personal audio.

---

## ⚖️ Disclaimer

This comparison is provided **for educational and informational purposes only**, **"as is"**,
without warranty of any kind. Model parameters, quotas, benchmarks, and licenses change frequently
and may be inaccurate or out of date. Always verify against each project's official source before
any production or commercial use, and respect each model's individual license terms.

---

## 👤 Author

**Created by Muhammad Waqar**
🔗 [LinkedIn](https://www.linkedin.com/in/muhammad-waqar-dev/)

The page itself also carries a "Made with ❤ by Muhammad Waqar" badge in the top-right of the
header (and a credit in the footer), both linking to the LinkedIn profile above.
