# mv-pipeline (`mv-studio`)

[English](README.md) | 简体中文

**mv-studio** 是一个通用的 Agent Skill（`SKILL.md`），用于将歌曲音频和歌词制作为完整 MV（16:9 / 9:16），兼容 Claude Code、Codex、Gemini CLI 等所有支持 `SKILL.md` 规范的 Agent。

默认按歌曲独立设计视觉风格（`--style own`），也可按需选用三套内置风格预设。

## 使用方式

### 1. 安装

将本仓库克隆到你的 Agent 技能目录并命名为 `mv-studio`，例如：

```bash
# 通用 Agent 技能目录
git clone https://github.com/shxiao-archive/mv-pipeline.git ~/.agents/skills/mv-studio

# 或 Claude Code
git clone https://github.com/shxiao-archive/mv-pipeline.git ~/.claude/skills/mv-studio
```

依赖：**Node.js 20+**、**Python 3.10+**、**FFmpeg**、**Edge / Chrome**、**Git**。  
可选：NVIDIA GPU（NVENC，不可用时自动回退 x264）、图像生成工具（`codex`、`grok` 或通过 `NOVELAI_API_KEY` 使用 `novelai`）、Blender 5.x。

检查本机环境：

```bash
python <skill-dir>/scripts/check_env.py
```

> Windows（GBK 环境）下运行 Python / Node 命令请加 `PYTHONUTF8=1`。

### 2. 通过 Agent 制作

将音频（`.wav`/`.mp3` 等）与歌词（`.lrc` 或纯文本）交给 Agent 即可，例如：

> “用 `song.wav` 和 `lyrics.lrc` 做一版 MV。”  
> “给 `song.wav` 做一个 `magazine` 风格的 MV。”

流程按 `setup → listen → direct → plan → art → build → render → review → deliver` 推进，并在 **概念定调（Direct）**、**美术审图（Art）**、**主渲染（Render）** 处暂停等待确认。

### 3. 常用 CLI 命令

```bash
# 手动初始化影片项目（--setup 会安装依赖、拉取 Google Fonts 并构建 JIZURA）
python scripts/new_project.py <dir> \
  --song song.wav --lyrics lyrics.lrc \
  --title "标题" --credit "Music / Lyrics / Movie：作者" \
  [--style own|vocaloid|interface|magazine] [--art codex|grok|novelai] --setup

# 升级已有项目的框架文件（不覆盖作品自有配置与时间轴）
python scripts/new_project.py <dir> --upgrade --apply
```

在项目目录 `<dir>` 内：

```bash
npm run preview                        # 浏览器实时预览
node tools/verify.mjs --quick          # 静态检查、分镜与逐镜头校验
node tools/render_final.mjs --name mv  # 渲染成片（已有主成片后局部重渲用 --patch <shot_ids>）
node tools/verify.mjs render/mv.mp4    # 光敏安全、音画同步与清单校验
```

## 三套可选风格预设

仅在明确指定时启用；未指定时默认根据歌曲设计原创视觉体系。

| 预设 | 风格简介 |
|---|---|
| `vocaloid` | **ボカロPV**：以动态歌词为视觉核心（JIZURA / 动态图形），强节奏切镜、有限动画，以符号意象表达情绪而非直白叙事。 |
| `interface` | **数字科技 / 技术图版**：融合 AI 对话屏歌词界面与高精度技术说明书图版、网格与雕版着色质感。 |
| `magazine` | **日系实验印刷杂志**：三色孔版印刷（Riso）、竖排文字、随节拍跳动的裁切/套准标记与纸页磨损变化。 |

## 许可证

MIT 许可证（[`LICENSE`](LICENSE)）。基于 [vocaloid-style-mv-pipeline](https://github.com/EGSECDA/vocaloid-style-mv-pipeline)（MIT）衍生开发；上游归属与运行时拉取的第三方依赖详见 [`NOTICE.md`](NOTICE.md) 和 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
