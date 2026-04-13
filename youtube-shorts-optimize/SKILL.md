---
name: youtube-shorts-optimize
description: YouTube Shorts 알고리즘 최적화 — 루프, 훅, 리텐션, 메타데이터 전략
user-invocable: false
paths: short-video-maker/src/YTB-tech-project/**, short-video-maker/src/YTB-news-project/**
---

# Shorts 알고리즘 최적화

## 핵심 알고리즘 요소 (2026)
1. **첫 3초 리텐션** — 스크롤 멈추게 하는 훅 (텍스트 오버레이, 강한 비주얼)
2. **완시율** — 끝까지 보는 비율, 루프 영상이 유리
3. **재시청률** — 루프 구조 + 궁금증 유발
4. **공유율** — 공감/놀라움/유용함

## 영상 구조 패턴
```
[0-3초] 훅 — 강렬한 텍스트 + 충격적 비주얼
[3-15초] 본문 — 핵심 정보 전달
[15-20초] 클로저 — CTA 또는 루프 연결
```

## 우리 파이프라인 적용
- **text_overlay** (scene 0) = 훅 텍스트 → 큰 글씨 멘탈훈련소 스타일
- **narration** 첫 문장 = 호기심 유발 질문
- **마지막 scene** = 다음 영상 유도 또는 루프

## Shorts 메타데이터 체크리스트
- [ ] 세로 9:16 (1080x1920)
- [ ] 60초 이하
- [ ] 제목에 키워드 (40자 이내)
- [ ] 설명 첫 줄에 핵심
- [ ] #Shorts 해시태그
- [ ] 카테고리 태그 3개

## 다국어 Shorts 전략
| 언어 | 시청 피크 | 해시태그 전략 |
|------|----------|-------------|
| en | UTC 14:00-22:00 | #tech #AI #shorts |
| ko | KST 18:00-23:00 | #테크 #AI #shorts |
| ja | JST 19:00-24:00 | #テック #AI #shorts |
| es | UTC-5 17:00-23:00 | #tecnología #IA #shorts |
