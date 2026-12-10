# 🎬 Short Video Motion Kit

> **[中文](README.md) | [English](README_EN.md)**

A **zero-video-API-cost motion graphics & style-remake toolkit** for short-form video creators and AI Agents (OpenClaw / Codex / Antigravity / Claude Code).

Includes two tightly integrated Agent Skills:
1. **`skills/broll-and-overlay`**: Production-ready B-Roll & transparent kinetic overlay toolkit with 4 editable HTML/GSAP/Three.js templates and hardware-accelerated local rendering commands.
2. **`skills/video-style-remake`**: Quantitative reference video deconstruction (`hyperframes measure`) and local HTML/GSAP style remake workflow outputting 1080p MP4 or alpha-channel WebM.

---

## ✨ Highlights

- **Zero Video Generation API Costs**: Render crisp, pixel-accurate 1080p motion graphics, UI demos, 2.5D spotlight cards, and transparent overlays locally using HTML/CSS/GSAP/Three.js + HyperFrames.
- **Built for Talking-Head Editing**: Clean separation between full-screen B-Roll cutaways and transparent A-Roll overlays.
- **Quantitative Style Remake**: Measure cut points, pacing, composition, and color palettes from reference clips before rebuilding with your own script and brand tokens.

---

## 🚀 Quick Start

### Prerequisites
- **Node.js 18+** & **HyperFrames CLI**
- **FFmpeg** (for alpha WebM compositing & audio mixing)

### Install as Agent Skills
```bash
git clone https://github.com/ksiyuna-claw/short-video-motion-kit.git
cp -r short-video-motion-kit/skills/broll-and-overlay ~/.agents/skills/
cp -r short-video-motion-kit/skills/video-style-remake ~/.agents/skills/
```

---

## 👤 Author

Maintained by **Kuang Siyu**.
- 📺 Douyin: **[匡思禹聊IP](https://www.douyin.com/user/MS4wLjABAAAAUfMmi-qPvPHyMp74QJRtrBR0QF5lkExKPctqvzhFf0k)** (ID: `1757785169`)
- 🌐 Website: **[kuangsiyu.com](https://kuangsiyu.com)**
- 🦐 More projects: **[github.com/ksiyuna-claw](https://github.com/ksiyuna-claw)**

## 📄 License

[MIT License](LICENSE)
