# `hyperframes measure` 量化拆解命令速查

> 工具路径：`hyperframes`（v0.10.23+）。所有命令默认输出结构化 JSON，适合 Agent 直接读取并精确复刻时间轴。

## 1. 基础体检（分辨率 / 帧率 / 时长 / 音轨）
```bash
hyperframes measure probe ref.mp4
```

## 2. 镜头硬切点检测（精确识别切点与非切点甩镜/闪白）
```bash
hyperframes measure cuts ref.mp4
```

## 3. 画面变化事件（出现 / 消失 / 停顿窗口）
```bash
hyperframes measure events ref.mp4
# 加上 --map 可同时标出声音节拍与最值得看的关键窗口
hyperframes measure events ref.mp4 --map
```

## 4. 视觉基调与色板分析（色温 / 亮度 / 对比度 / 主色）
```bash
hyperframes measure look ref.mp4
```

## 5. 导出关键帧拼图供视觉读图
```bash
# 按指定时间点抽帧
hyperframes measure frames ref.mp4 --at 0.5,1.8,3.2,4.8 -o ./ref-frames/

# 或快速用 ffmpeg 抽 4 帧横排对照图
ffmpeg -y -i ref.mp4 -vf "fps=4/6,scale=640:-1,tile=4x1" -frames:v 1 ref-overview.jpg
```

## 6. 裁剪参考视频中的某一段/某区域作为素材
```bash
hyperframes measure extract ref.mp4 --from 1.2 --to 4.5 -o ./clip.mp4
```

## 7. 复刻后对照自检
```bash
# 渲染复刻工程并按同样时间点抽帧对照（MP4 启用 --gpu 硬编，统一 nice -n 15 后台降优）
hyperframes lint
nice -n 15 hyperframes render --gpu -o remake.mp4
hyperframes snapshot --at 0.5,1.8,3.2,4.8 -o ./remake-frames/
```
