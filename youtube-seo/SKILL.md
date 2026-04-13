---
name: youtube-seo
description: YouTube SEO 최적화 — 제목/설명/태그/해시태그 자동 생성. Shorts 알고리즘 최적화 포함.
user-invocable: false
paths: short-video-maker/src/youtube-upload/**
---

# YouTube SEO 최적화

## 용도
YouTube 영상 업로드 시 제목/설명/태그를 알고리즘에 최적화.
Shorts와 일반 영상의 SEO 전략이 다름.

## Shorts SEO 규칙
- **제목**: 40자 이내, 호기심 유발, 숫자/이모지 사용
- **설명**: 첫 2줄에 핵심 (접힌 상태에서 보임), 해시태그 3-5개
- **태그**: 관련 키워드 5-15개, 롱테일 포함
- **해시태그**: #Shorts 필수, 카테고리 태그 2-3개
- **썸네일**: Shorts Feed에선 안 보이지만 검색 결과에선 보임

## 다국어 SEO
- **영어**: 글로벌 키워드 + 영어 해시태그
- **한국어**: 네이버 검색 트렌드 반영, 한글 태그
- **일본어**: Yahoo Japan 키워드, 일본어 해시태그

## 메타데이터 생성 패턴
```typescript
// TechProjectService에서 YouTube 메타데이터 생성
const metadata = {
  title: video.youtube?.finalTitle || video.title,
  description: `${narrationSummary}\n\n${hashtags.map(t => '#'+t).join(' ')}`,
  tags: [...defaultTags, ...video.hashtags],
  privacyStatus: 'public',
};
```

## 핵심 파일
- `src/youtube-upload/services/YouTubeUploader.ts` — 업로드 + 메타데이터 전달
- `src/YTB-tech-project/services/TechProjectService.ts:477` — 메타데이터 구성
- `src/YTB-news-project/NewsProjectService.ts:780` — 뉴스 메타데이터

## 참고
- [claude-youtube seo.md](https://github.com/AgriciDaniel/claude-youtube) — 14개 서브스킬 중 seo/metadata/shorts
- YouTube Algorithm 2026: Shorts는 첫 3초 retention이 핵심
