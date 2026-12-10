# 🎬 Short Video Motion Kit（短视频动效与风格复刻工具箱）

> **[中文](README.md) | [English](README_EN.md)**

一套面向 AI Agent 与短视频创作者的 **本地零视频 API 成本短视频动效生产工具箱**，由两个高度协同的 Agent Skill 组成：
1. **`skills/broll-and-overlay`**：按剪辑工序分区的 **B-Roll 独立画面 + 透明底动态花字/图形叠层**工具库，内置 4 套可直接二次开发的 HTML/GSAP/Three.js 动效模板与 macOS 硬件加速渲染规范。
2. **`skills/video-style-remake`**：对标参考视频的**量化动效扒皮与同款复刻**工作流（`hyperframes measure` 拆解切点/节奏/构图/配色 → 本地 HTML/GSAP 重建 → 渲染 1080p MP4 或透明底 WebM）。

---

## ✨ 为什么做这套工具？

- **零视频生成 API 费用**：用 HTML + CSS + GSAP + Three.js + HyperFrames 在本机直接渲染高帧率、像素级可控的动态信息图、UI 演示、2.5D 聚光灯卡片和透明底花字叠层。
- **真正贴合口播剪辑工序**：严格区分「切走真人的 B-Roll 独立画面」与「叠在 A-Roll 上的透明底 Overlay 重点卡」，避免审美廉价、遮挡人物或节奏拖沓。
- **可量化复刻爆款节奏**：不再靠肉眼猜“这个片头几秒切一次”，直接用 `hyperframes measure` 量化提取参考视频的节奏与色彩，再用你的文案与品牌视觉重建。

---

## 📦 仓库结构

```text
short-video-motion-kit/
└── skills/
    ├── broll-and-overlay/                 # B-Roll 与透明花字叠层工具库
    │   ├── SKILL.md                       # 核心路由与两区生产规范
    │   ├── references/
    │   │   ├── 动效品味与避坑.md            # 动效审美与常见渲染避坑
    │   │   ├── 渲染与合成命令.md            # HyperFrames --gpu 硬编 + FFmpeg 合成命令
    │   │   ├── 真实案例采集与预处理.md      # 真实录屏/案例素材预处理
    │   │   └── AIGC动画B-Roll路线.md       # AIGC 风格化插画/动画分镜路线
    │   ├── templates/                     # 4 套开箱即用的 HTML/GSAP 模板
    │   │   ├── transparent-overlay/       # 透明底动态重点卡 / 花字叠层
    │   │   ├── spotlight-2.5d/            # 2.5D 聚光灯卡片展示
    │   │   ├── real-ui-feed/              # 真实信息流 / 手机 UI 动效演示
    │   │   └── threejs-3d/                # Three.js 3D 场景动效模板
    │   └── assets/sfx/README.md           # 音效目录说明
    └── video-style-remake/                # 参考视频动效扒皮与同款复刻
        ├── SKILL.md                       # 测量 → 重建 → 渲染全流程
        └── references/
            └── measure命令速查.md          # hyperframes measure 参数速查
```

---

## 🚀 快速开始

### 1. 环境依赖
- **Node.js 18+** 与 **HyperFrames CLI**（`npm i -g hyperframes` 或按官方文档安装）
- **FFmpeg**（用于透明 WebM 叠层合成与音效混音）

### 2. 安装为 Agent Skill
将 `skills/` 下两个目录复制到你的 Agent Skills 目录（支持 OpenClaw / Codex / Antigravity / Claude Code）：
```bash
git clone https://github.com/ksiyuna-claw/short-video-motion-kit.git
cp -r short-video-motion-kit/skills/broll-and-overlay ~/.agents/skills/
cp -r short-video-motion-kit/skills/video-style-remake ~/.agents/skills/
```

### 3. 直接对 Agent 这样说
- 「帮我用 `transparent-overlay` 模板做一个 3 秒的透明底重点卡，文案是『三个核心指标』，导出透明 WebM」
- 「照着这条参考视频的节奏和片头排版，用我的文案复刻一版 1080p MP4」

---

## 👤 关于作者

由 **匡思禹** 维护与开源。
- 📺 抖音：**[匡思禹聊IP](https://www.douyin.com/user/MS4wLjABAAAAUfMmi-qPvPHyMp74QJRtrBR0QF5lkExKPctqvzhFf0k)**（抖音号 `1757785169`）
- 🌐 个人主页：**[kuangsiyu.com](https://kuangsiyu.com)**
- 🦐 更多开源项目：**[github.com/ksiyuna-claw](https://github.com/ksiyuna-claw)**

## 📄 License

[MIT License](LICENSE)
