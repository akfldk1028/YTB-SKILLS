# YTB Skills — Claude Code Agent Skills for Video Automation

> Modular Claude Code skills for automated YouTube Shorts generation pipeline.
> Copy any skill folder to your project's `.claude/skills/` — Claude Code auto-discovers it.

## Install

```bash
# Clone this repo
git clone https://github.com/akfldk1028/ytb-skills.git

# Copy ALL skills to your project
cp -r ytb-skills/*/ /path/to/your-project/.claude/skills/

# Or copy individual modules
cp -r ytb-skills/ffmpeg-subtitle-filter/ /your-project/.claude/skills/
cp -r ytb-skills/tts-gemini/ /your-project/.claude/skills/
```

## Structure (26 skills, 10 categories)

Each skill follows the `<skill-name>/SKILL.md` pattern.

```
├── tech-create-video/SKILL.md         ⚡ Tech news video (9 languages)
├── tech-test-multilingual/SKILL.md    ⚡ Multilingual test runner
├── tech-dailymotion-searcher/SKILL.md 📖 Dailymotion search + yt-dlp download
├── news-create-video/SKILL.md         ⚡ News video (multi-channel)
├── news-natv-searcher/SKILL.md        📖 Naver TV search + download
├── books-create-episode/SKILL.md      ⚡ Book episode E2E pipeline
├── books-neo4j-graphrag/SKILL.md      📖 Neo4j curriculum + scene management
├── books-math-formula/SKILL.md        📖 MathJax LaTeX rendering
├── poetry-create-shorts/SKILL.md      ⚡ Poetry Shorts 7-step pipeline
├── youtube-seo/SKILL.md               📖 YouTube SEO optimization
├── youtube-shorts-optimize/SKILL.md   📖 Shorts algorithm optimization
├── youtube-channel-manage/SKILL.md    ⚡ Multi-channel token management
├── deploy-cloud-run/SKILL.md          ⚡ GCP Cloud Run deployment
├── deploy-font-upload/SKILL.md        ⚡ GCS font upload
├── deploy-youtube-token/SKILL.md      ⚡ Secret Manager token management
├── ffmpeg-subtitle-filter/SKILL.md    📖 Subtitles (TikTok style + multilingual)
├── ffmpeg-video-editor/SKILL.md       📖 Video compositing
├── ffmpeg-audio-processor/SKILL.md    📖 Audio processing (PCM→MP3, crossfade)
├── ffmpeg-video-concat/SKILL.md       📖 Video concatenation (xfade)
├── tts-gemini/SKILL.md                📖 Gemini TTS REST API
├── tts-elevenlabs/SKILL.md            📖 ElevenLabs TTS
├── tts-google/SKILL.md                📖 Google Cloud TTS
├── image-nanobanana/SKILL.md          📖 Gemini NanoBanana image gen
├── image-seedance/SKILL.md            📖 Seedance image-to-video
├── storage-gcs/SKILL.md               📖 Google Cloud Storage
└── storage-youtube-upload/SKILL.md    📖 YouTube upload + comments
```

⚡ = Manual invoke only (`/skill-name`)
📖 = Auto-reference (loads when editing related files)

## Harness Design

| Pattern | Frontmatter | Behavior |
|---------|-------------|----------|
| Manual ⚡ | `disable-model-invocation: true` + `allowed-tools` | User types `/skill-name` to trigger |
| Auto 📖 | `user-invocable: false` + `paths` | Loads automatically when editing matched files |

## Setup for your project

1. Copy skill folders to `.claude/skills/`
2. Update `paths` field in each SKILL.md to match YOUR source code structure
3. Set required environment variables (documented in each skill)

## Each skill contains

- **Purpose** — what the module does
- **Key files** — source code paths
- **Dependencies** — npm packages, env vars, other modules
- **API / Interface** — method signatures
- **Porting guide** — files to copy, packages to install, example code
- **Gotchas** — Docker compat, known issues

## Dependency Map

```
tech-create-video
├── ffmpeg-video-editor
├── ffmpeg-subtitle-filter
├── ffmpeg-audio-processor
├── tts-gemini (fallback: tts-elevenlabs → tts-google)
├── tech-dailymotion-searcher (fallback: image-nanobanana)
├── storage-gcs
└── storage-youtube-upload
```

## License

MIT
