# LLM Streaming Speed Simulator

Made this so I can visualise recorded model speed data on different hardware for personal window shopping.

## Features

- **Realistic tokenization** — text is split into BPE-style chunks: whole words,
  partial words split mid-syllable, punctuation, and short 2–3 character
  fragments, instead of just splitting on spaces.
- **1–1000 tok/s slider** with a logarithmic feel, applied *live* mid-stream.
- **Presets**:
  - Slow local CPU — 5 tok/s
  - Laptop LLM — 15 tok/s
  - Old GPT-3.5 API — 50 tok/s
  - Modern flagship — 150 tok/s
  - Turbo / batched — 400 tok/s
- **Realistic timing** — Poisson-style ±30% jitter, occasional micro-pauses, and
  "breaths" after sentence and paragraph boundaries. Toggle off for perfectly
  constant speed.
- **Chat-style reader** with a blinking block cursor and auto-scroll that follows
  the stream (and pauses when you scroll up).
- **Live stats** — tokens streamed, remaining, elapsed, *measured* tok/s (actual,
  not the slider value), words/sec, ETA, and a progress bar.
- **Throughput sparkline** drawn on a canvas, with a dashed line showing your
  target speed.
- **tok/s ↔ words/sec helper** (assumes ~0.75 words per token) so you know what
  20 tok/s means in reading terms.
- **Finished summary** with total time and average throughput.

## Usage

```
git clone https://github.com/HughLyell/llm-stream-simulator.git
cd llm-stream-simulator
# open index.html in your browser
```

Or just open the raw file directly: `file:///…/index.html`.

## License

MIT
