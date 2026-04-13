---
name: tech-dailymotion-searcher
description: Dailymotion 영상 검색 + yt-dlp 다운로드 — API 키 불필요, 무료
user-invocable: false
paths: short-video-maker/src/YTB-tech-project/services/video-searcher/**
---

## 용도
Dailymotion에서 키워드로 영상 검색 후 yt-dlp로 다운로드 + FFmpeg 트리밍/리사이즈. API 키 불필요.

## 핵심 파일
- `src/YTB-tech-project/services/video-searcher/DailymotionSearcher.ts` — 검색 엔진
- `src/YTB-tech-project/services/video-searcher/VideoTrimmer.ts` — FFmpeg trim + resize
- `src/YTB-tech-project/services/video-searcher/types.ts` — DailymotionVideo 인터페이스

## 의존성
- yt-dlp (시스템 바이너리)
- FFmpeg (시스템 바이너리, Docker에서는 /usr/bin/ffmpeg 사용)

## API / 인터페이스
```typescript
// DailymotionSearcher
search(query: string): Promise<DailymotionVideo[]>
getClipForScene(keywords: string[], sceneIndex: number): Promise<{ videoPath: string; title: string }>

// VideoTrimmer
trimAndResize(inputPath: string, outputPath: string, start: number, duration: number): Promise<void>
```

## Smart Search 전략
1. 전체 키워드로 검색
2. 실패 시 → 앞 3단어로 재시도
3. 실패 시 → 앞 2단어로 재시도
4. 최종 fallback → 첫 단어 + "news"

## yt-dlp 설정
- 포맷: `hls-380/hls-480/best`
- 다운로드 구간: `--download-sections "*0-30"` (첫 30초만)
- 키프레임: `--force-keyframes-at-cuts`

## 다른 프로젝트에 이식하기
1. `video-searcher/` 폴더 전체 복사
2. `yt-dlp` 설치 (pip install yt-dlp 또는 바이너리)
3. FFmpeg 설치
4. import 경로 조정

## 주의사항
- **Docker**: `--impersonate chrome` 사용 금지 (curl_cffi 미설치). 제거해야 동작
- **Docker FFmpeg**: npm ffmpeg-static은 segfault 발생 → `/usr/bin/ffmpeg` 직접 사용
- Dailymotion API는 rate limit 느슨하지만, 대량 요청 시 IP 차단 가능
- 30초 클립 기준 다운로드 ~3-5초
