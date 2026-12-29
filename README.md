# Sound Lab Playground (Research4Humans)

An interactive, browser-local playground exploring vocal affect estimation, acoustic prosody, signal-quality gates, and interpretation limits, designed in the warm bold-stick-figure style of Research4Humans Cognition Lab and BCI Lab.

## What is inside (`public/`)

- **`index.html`**: Sound Lab hub with bold stick-figure hero stage (with `Pause motion` and `prefers-reduced-motion` support), `Explain it like I'm 5` toggle, light/dark theme toggle, and 4 interactive demos.
- **`affect-dial.html`** (**01 / Flagship Exhibit: Vocal Affect Dial**):
  - 2D Valence-Arousal map with live moving marker, fading trail, non-color geometric state indicators, and synchronized accessible coordinate readout + timeline table.
  - 6 freshly generated, cleared Apache-2.0 Kokoro-82M speech clips (matched-phrase contrasting deliveries + intentional silence-gate check clip), with verbatim transcripts and SHA-256 provenance in `public/assets/clips/clips-manifest.json`.
  - Three truthful analysis modes:
    1. **Sample trace**: Precomputed from real `onnx-community/Speech-Emotion-Classification-ONNX` (`model_int8.onnx`) runs on the cleared clips (zero download, instant, Raspberry Pi / offline friendly).
    2. **Reduced acoustic**: Instant live browser DSP in a Web Worker measuring RMS activation and pitch movement only. Explicitly switches axes to `Acoustic Activation` x `Pitch Movement` and hides valence rather than fabricating valence from pitch or loudness.
    3. **Live browser model**: Loads `onnx-community/Speech-Emotion-Classification-ONNX` (Apache-2.0) on demand in a dedicated ES module Web Worker (`public/assets/affect-worker.js`) using WebGPU when available (`q4f16` if `shader-f16` is supported, else `q4`) with automatic WASM/CPU (`q8`) fallback and browser Cache API storage.
  - **V2 Local Audio File support**: Select or drop any browser-playable local audio file up to **5:00** and **300 MB**, validated locally with explicit error messages, processed via a bounded rolling buffer, with zero network upload and automatic object-URL cleanup on removal or page close.
- **`same-words.html`** (**02 / Same words, different weight**): 1-minute blind matched-phrase listening contrast demo using the cleared clips.
- **`silence-or-signal.html`** (**03 / Silence or signal?**): 1-minute signal-quality gate demo showing why silence, low level, hum, and clipping must emit a no-estimate state.
- **`cues-vs-labels.html`** (**04 / Acoustic cues vs. emotion labels**): 1-minute interpretation-limits demo showing why loudness and pitch track activation well while leaving valence ambiguous.

## Privacy and ethics guardrails

- No microphone capture.
- No audio upload, transcript generation, or server-side feature extraction for local files.
- No persistent storage of visitor responses, clip choices, or filenames.
- **Network transparency:** `Sample trace` and `Reduced acoustic` modes make zero third-party network requests. Only if a visitor explicitly switches to `Live browser model` does the background Web Worker fetch the Transformers.js runtime from `cdn.jsdelivr.net` and quantized Apache-2.0 ONNX weights from `huggingface.co` (download-only, cached locally in the browser Cache API; zero audio leaves the browser).
- Persistent plain-language caveat visible on the main screen: model estimates reflect audible vocal expression, not true internal feelings, honesty, intent, or mental health.

## Local preview & static export

Run locally with Node.js (zero npm dependencies required):

```sh
npm run check
npm start
```

Everything inside `public/` is 100% static and ready to sync into `research4humans/dist/` whenever you are ready to link it from `research4humans.com`.
