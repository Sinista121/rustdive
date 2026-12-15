<div align="center">

![Rustdive Banner](/assets/banner.jpg)

# 🪂 Rustdive

**A blazingly fast, cross-platform, local-first desktop vision & voice agent written in Rust. Inspired by ChatGPT's Skydive.**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Rust](https://img.shields.io/badge/rust-1.85%2B-orange.svg?logo=rust)](https://www.rust-lang.org)
[![UI](https://img.shields.io/badge/UI-Iced-purple.svg)](https://github.com/iced-rs/iced)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)](#)

*Single-binary distribution. Real-time screen perception locally.
</div>

---

## 🚧 Coming Soon

**Rustdive** is currently in active early development. Star and watch this repository to follow progress toward the `v0.1` release!

---

## ✨ Features

* **⚡ Blazingly Fast Native Core:** Written in pure Rust for sub-millisecond frame capture, perceptual frame diffing, and zero garbage-collection stutters.
* **🔒 Local-First by Design:** Built to run 100% offline out of the box with Ollama, LM Studio, `llama.cpp`, and local Whisper models.
* **🔑 Optional BYOK (Bring Your Own Key):** Seamlessly connect to any OpenAI-compatible cloud endpoint when you want frontier-model speed.
* **🪟 Click-Through HUD Overlay:** Hardware-accelerated, transparent `always-on-top` overlay powered by **Iced**, rendering live bounding boxes, cursor targets, and agent status.
* **🛑 Hardware Kill-Switch:** Global OS input listener immediately halts execution the moment you press `Esc` or physically move your mouse.
* **📦 Single Binary, All OSes:** Cross-platform support for Windows, macOS, and Linux with no Electron wrappers, Python virtual environments, or dependency bloat.

---

## 🗺️ Roadmap

- [x] Project concept & architecture design
- [ ] Cross-platform screen capture loop with frame diffing (`xcap`)
- [ ] OpenAI-compatible VLM client with structured JSON action parsing
- [ ] OS input execution (`enigo`) + global `Esc`/mouse kill-switch (`rdev`)
- [ ] Transparent click-through HUD overlay (`iced`)
- [ ] Offline voice-to-action pipeline (`cpal` + `whisper-rs`)
- [ ] Prebuilt binaries for Windows, macOS, and Linux

---

## 📄 License

Distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [`LICENSE`](LICENSE) for more information.
