# mv-pipeline (`mv-studio`)

English | [简体中文](README.zh-CN.md)

**mv-studio** is an Agent Skill (`SKILL.md`) for turning a song (audio + lyrics) into a rendered music video (16:9 / 9:16). Works with any `SKILL.md`-compatible coding agent (Claude Code, Codex, Gemini CLI, etc.).

By default each film designs its own style from the song (`--style own`); three presets are available on request.

## Usage

### 1. Install

Clone into your agent's skills directory as `mv-studio`, for example:

```bash
# Universal agent skills dir
git clone https://github.com/shxiao-archive/mv-pipeline.git ~/.agents/skills/mv-studio

# Or Claude Code
git clone https://github.com/shxiao-archive/mv-pipeline.git ~/.claude/skills/mv-studio
```

Requirements: **Node.js 20+**, **Python 3.10+**, **FFmpeg**, **Edge / Chrome**, **Git**.  
Optional: NVIDIA GPU (NVENC; falls back to x264), image generator (`codex`, `grok`, or `novelai` via `NOVELAI_API_KEY`), Blender 5.x.

Check your environment:

```bash
python <skill-dir>/scripts/check_env.py
```

> On Windows (GBK locale), run Python/Node commands with `PYTHONUTF8=1`.

### 2. Run with Your Agent

Provide your audio file (`.wav`/`.mp3`/etc.) and lyrics (`.lrc` or plain text):

> "Make an MV for `song.wav` with `lyrics.lrc`."  
> "Make a `magazine`-style MV for `song.wav`."

The workflow progresses through `setup → listen → direct → plan → art → build → render → review → deliver`, pausing for your go at **Direct**, **Art**, and **Render**.

### 3. CLI Quick Reference

```bash
# Scaffold a project manually (--setup installs deps, Google Fonts, and JIZURA)
python scripts/new_project.py <dir> \
  --song song.wav --lyrics lyrics.lrc \
  --title "Title" --credit "Music / Lyrics / Movie：Artist" \
  [--style own|vocaloid|interface|magazine] [--art codex|grok|novelai] --setup

# Upgrade framework files in an existing project
python scripts/new_project.py <dir> --upgrade --apply
```

Inside `<dir>`:

```bash
npm run preview                        # live browser preview
node tools/verify.mjs --quick          # lint, storyboard, shot checks
node tools/render_final.mjs --name mv  # render (--patch <shot_ids> after first master)
node tools/verify.mjs render/mv.mp4    # flash safety, sync, manifest checks
```

## Style Presets (Optional)

Used only when requested; otherwise the film builds its own visual identity from the song.

| Preset | Description |
|---|---|
| `vocaloid` | **ボカロPV**: kinetic lyrics as the lead subject (JIZURA / motion graphics), rhythm-driven cutting, limited animation, symbols over literal plot. |
| `interface` | **Digital / Technical**: combines an AI chat-screen lyric UI with high-precision technical treatise plates, grids, and engraving shaders. |
| `magazine` | **Experimental Print Magazine**: three-ink riso press, vertical Japanese typography, crop/registration marks that keep time, and physical page deterioration. |

## License

MIT ([`LICENSE`](LICENSE)). Built on [vocaloid-style-mv-pipeline](https://github.com/EGSECDA/vocaloid-style-mv-pipeline) (MIT); see [`NOTICE.md`](NOTICE.md) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for upstream credits and runtime dependencies.
