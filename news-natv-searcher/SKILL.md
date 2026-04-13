---
name: news-natv-searcher
description: 네이버TV 영상 검색 + yt-dlp 다운로드 + 장면 추출
user-invocable: false
paths: short-video-maker/src/YTB-news-project/natv/**
---

## 용도
네이버TV에서 뉴스/스포츠/연예 영상을 검색하고 yt-dlp로 다운로드 후 장면을 추출하는 파이프라인.

## 핵심 파일
- `src/YTB-news-project/natv/NatvVideoSearcher.ts` — 네이버TV 검색 + 다운로드
- `src/YTB-news-project/natv/utils.ts` — HTML 파싱 유틸
- `src/YTB-news-project/natv/types.ts` — NatvVideo, NatvSearchResult 인터페이스

## 의존성
- axios — HTTP 요청
- cheerio — HTML 파싱 (서버사이드 DOM)
- yt-dlp — 영상 다운로드 (시스템 바이너리)

## API / 인터페이스
```typescript
// NatvVideoSearcher
search(query: string): Promise<NatvSearchResult[]>
download(videoUrl: string, outputDir: string): Promise<string>
getClipForScene(keywords: string[], sceneIndex: number): Promise<{ videoPath: string; title: string }>
```

## 검색 방식
- **URL**: `m.search.naver.com` (모바일 SSR 필수)
- **PC 불가**: PC 버전은 CSR(JavaScript 렌더링)이라 cheerio로 파싱 불가
- **configurable searchPrefix**: "뉴스", "스포츠", "연예" 등으로 카테고리 필터링

## 다른 프로젝트에 이식하기
1. `natv/` 폴더 전체 복사
2. `npm install axios cheerio`
3. `yt-dlp` 설치
4. import 경로 조정
5. searchPrefix를 용도에 맞게 변경

## 주의사항
- **반드시 모바일 URL 사용** (`m.search.naver.com`). PC URL은 빈 결과 반환
- User-Agent를 모바일로 설정해야 정상 응답
- 네이버 크롤링 정책 변경 시 파싱 셀렉터 업데이트 필요
- yt-dlp는 네이버TV HLS 스트림 직접 다운로드 지원
- rate limit: 연속 요청 시 1-2초 딜레이 권장
