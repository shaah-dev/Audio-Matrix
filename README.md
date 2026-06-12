# ⚡ AUDIO_MATRIX // FREQUENCY_MODULATOR

An advanced, high-performance **Audio-Reactive Matrix Visualizer** built with HTML5, Tailwind CSS, and vanilla JavaScript.
This application leverages the **Web Audio API** to extract real-time frequency data (Bass, Mid, Treble) and maps it to a dynamic particle ecosystem and responsive neon visualizer bars.

---

## 🚀 Live Demo & Preview
> **Experience the Matrix:** Drop any audio file (`.mp3`, `.wav`, `.m4a`) directly into the interface and watch the core-pulse architecture adapt to the BPM and sub-bass frequencies.

### Key Visual Elements:
* **CORE_PULSE Node:** Scales and glows dynamically based on real-time sub-bass calculation.
* **AMBIENT PARTICLE DRIFT:** Background canvas particles accelerate and change opacity according to low-end audio frequencies.
* **THEME MATRIX SWITCHER:** Instantaneous UI shift with 4 premium custom profiles.

---

## ⌨️ Cybernetic Control Engine (Keyboard Shortcuts)

Navigate and control the visualizer like a pro. The application features a lightweight shortcut infrastructure designed for efficiency:

| Shortcut | Action | Description |
| :--- | :--- | :--- |
| `Spacebar` | **PLAY / PAUSE** | Instant audio stream toggle state. |
| `Arrow Up` | **VOLUME UP** | Increments audio volume safely by `5%`. |
| `Arrow Down`| **VOLUME DOWN** | Decrements audio volume safely by `5%`. |
| `Arrow Right`| **SKIP FORWARD** | Jumps `5 seconds` ahead in the audio timeline. |
| `Arrow Left` | **SKIP BACKWARD**| Rewinds `5 seconds` back in the audio timeline. |
| `Key M` | **MUTE / UNMUTE**| Toggles absolute silence with memory stack retention. |

---

## 🎨 Available Matrix Profiles

Easily adapt the system aesthetics using the built-in profile modules:
1. **01 // CYBER_PULSE:** Neon cyan and deep indigo frequencies.
2. **02 // MATRIX_BREACH:** Classic terminal emerald and dark green digital theme.
3. **03 // TOKYO_DRIFT:** Vibrant pink, purple, and orange synthwave style.
4. **04 // AMBER_GLITCH:** High-visibility industrial amber and yellow matrix.

---

## 🔧 Technical Stack & Architecture

* **Frontend Framework:** [Tailwind CSS via CDN](https://tailwindcss.com) (Utility-first styling grid)
* **Audio Engine:** HTML5 `AudioContext` & `AnalyserNode` (Fast Fourier Transform - FFT size: 256)
* **Graphics Pipeline:** HTML5 Canvas API with high-frequency rendering loop (`requestAnimationFrame`)
* **Optimization:** Optimized CSS properties utilizing `will-change` to offload rendering pressure onto the GPU.

---

## 💻 How to Run Locally

1. Clone or download this repository.
2. Ensure you have the `index.html` file in your directory.
3. Simply open `index.html` in any modern web browser (Chrome, Edge, Brave, Firefox).
4. Drag & Drop your favorite track, or click on **📂 LOAD_TRACK** to begin modulation.

---
