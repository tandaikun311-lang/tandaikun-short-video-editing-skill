# Tandaikun Short Video Editing Skill

一个给 AI Agent 使用的短视频自动剪辑技能模板。

这个仓库基于 MIT 开源项目 `ai-video-editing-skill` 改造，原项目偏旅行 Vlog，本改造版更适合口播短视频、门店日常、客户案例、课程片段和素材混剪。

## 能做什么

- 分析素材文件夹
- 识别画面、语音、音量和问题片段
- 生成剪辑方案
- 生成预览 Dashboard
- 用 ffmpeg 渲染成片

## 适合什么内容

- 口播短视频
- 门店日常记录
- 客户反馈素材
- 课程花絮
- 活动现场回顾
- 品牌方项目片段

## 快速使用

把这段话发给你的 AI Agent：

```text
请从 https://github.com/tandaikun311-lang/tandaikun-short-video-editing-skill 克隆仓库，
阅读 SKILL.md，然后帮我把 footage/ 目录里的素材剪成一个 60 秒以内的竖屏短视频。
```

## 推荐剪辑规格

- 竖屏：1080x1920
- 帧率：29.97fps 或 30fps
- 时长：30-90 秒
- 字幕：大字、宽间距、软阴影
- 节奏：先观点，再证据，再行动

## 交付边界

这个技能负责剪辑流程，不承诺平台流量，也不替代人工最终审片。发布前仍建议人工检查：

- 字幕是否准确
- 是否有隐私画面
- 是否有违规表达
- 是否有客户未授权内容

## 上游来源

本项目基于以下 MIT 开源项目改造：

- https://github.com/znyupup/ai-video-editing-skill

原始 README 保留在：

- `UPSTREAM_README.md`

## License

MIT. See `LICENSE`.

