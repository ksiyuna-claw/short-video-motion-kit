---
name: video-style-remake
description: 对标参考视频的动效扒皮与同款复刻：用 hyperframes measure 量化拆解参考视频的切点、节奏、构图、配色与运动曲线，再结合用户文案与品牌视觉规范，在本地零视频 API 成本下重建为可编辑的 HTML/GSAP 工程并渲染出 1080p MP4 或透明 WebM。用户说“照着这条视频的动效/片头/排版做一个”“扒一下这条视频的节奏做成我们的”“复刻这个视觉风格”时使用。
---

# video-style-remake：参考视频视觉扒皮与同款复刻

本 Skill 汲取自 `OpenMotion`（`openmotion-recreate` 参考拆解与重建方法论）与 `HyperFrames`（`hyperframes measure` 视频量化测量 + 本地 HTML→MP4/WebM 确定性渲染），解决“看到一条很高级的动效/片头/讲解视频，但很难用嘴描述给 AI”的问题。

- **零外部视频 API**：拆解、重建、渲染全在本机完成（`hyperframes` + FFmpeg）。
- **先量后写，不靠猜**：用 `hyperframes measure` 拿到精确到毫秒的切点、事件、主色调与关键帧，再按真实节拍写代码复刻。
- **代码与实拍分层**：文字、UI、图表、转场、镜头运动全部用原生代码重建（可随时改字秒重渲）；若参考视频包含真人实拍/照片/录音，则用用户提供的实拍素材或占位素材接入，不强行用代码硬画写实人物。

---

## 标准 4 步工作流

### 第 1 步：量化测量参考视频（Measure）
将本次复刻工作目录建在所属项目 `tmp/<任务>/`。对本地参考视频执行 `hyperframes measure`（具体参数见 [references/measure命令速查.md](references/measure命令速查.md)）：
1. `hyperframes measure probe <ref.mp4>` — 核对分辨率、帧率、时长与音轨；
2. `hyperframes measure cuts <ref.mp4>` — 提取真实硬切点与镜头时长（区分硬切与闪白/甩镜）；
3. `hyperframes measure events <ref.mp4>` — 定位画面出现、消失、大变化与停顿窗口；
4. `hyperframes measure look <ref.mp4>` — 提取主色调、对比度、暗角与视觉基调；
5. `hyperframes measure frames <ref.mp4>` — 输出关键节点抽帧图，并用视觉能力逐帧读懂排版层次、字重大小关系、进出场缓动方向。

### 第 2 步：结构拆解与替换确认
先检查当前工作区是否已有品牌视觉规范与现成文案（如 `AGENTS.md`、台本、定位书）；拆出一张极简对照表：
- **保留的骨架**：总时长、镜头切点时间戳、运镜方向、缓动节奏、视觉主次；
- **替换的内容**：文字、品牌色板/字体、实拍帧/截图/Logo；
- 若用户未给齐替换文案或关键素材，**一次性集中问清**（最多问一轮）；若已齐备，直接开工不反复请示。

### 第 3 步：确定性代码重建（Rebuild）
使用 `hyperframes` 构建可编辑 HTML/CSS/GSAP 工程，严格遵守公共 Skill [`broll-and-overlay/references/动效品味与避坑.md`](../broll-and-overlay/references/动效品味与避坑.md) 中的避坑铁律：
- 整屏只用 **1 个** 顶层 `#stage`（`data-start="0"`）承载布局，`padding` 写在 `#stage` 内部，时间轴全由 `window.__timelines["main"] = gsap.timeline({ paused: true })` 驱动；
- 禁用 `letterSpacing` 等触发重排的属性动画，全部走 `transform`（`x/y/scale/rotate`）+ `opacity` + `filter`；
- 中文字体显式声明 Google Fonts `Noto Sans SC` / `Noto Serif SC` 或本地 `@font-face`；
- 如需过渡音效，可直接调用 `../broll-and-overlay/assets/sfx/`。

### 第 4 步：对照核验与交付（Verify）
1. 执行 `hyperframes lint`（必须 0 error）→ `nice -n 15 hyperframes render --gpu -o remake.mp4`（透明叠层走 `nice -n 15 hyperframes render --format webm -o remake.webm`，统一本地后台降优防卡前台）；
2. 用 ffmpeg 抽 3–4 个关键节点拼图（或 `hyperframes snapshot --at ...`）并目视核对：检查**节拍对齐、无文字溢出/重叠、字体正确、风格还原度**；
3. 如发现明显瑕疵，集中修一轮重渲；验收通过后交付成片与可编辑 HTML 工程路径。

---

## 配套参考
- 测量命令与参数速查：[references/measure命令速查.md](references/measure命令速查.md)
- 动效品味与渲染避坑：[`broll-and-overlay/references/动效品味与避坑.md`](../broll-and-overlay/references/动效品味与避坑.md)
- 透明叠层合成与音效混音：[`broll-and-overlay/references/渲染与合成命令.md`](../broll-and-overlay/references/渲染与合成命令.md)
