---
name: tech-test-multilingual
description: 테크 영상 다국어 테스트 — 지정 언어로 로컬/Cloud Run 영상 생성 후 결과 확인
disable-model-invocation: true
allowed-tools: Bash(curl *) Bash(start *)
argument-hint: language=<lang> [env=local|prod]
---

# /tech:test-multilingual

다국어 테크 영상 생성을 테스트한다.

## 파라미터
- `language` — 테스트할 언어 (필수). en/ko/ja/zh/es/fr/de/pt/hi
- `env` — local/prod (기본: local)

## 실행 단계

1. `temp/test-{language}-payload.json` 존재 확인. 없으면 `temp/test-ja-payload.json` 기반으로 생성 (narration/text_overlay를 해당 언어로)
2. 서버 health 확인: `curl {BASE}/api/tech/health`
3. 영상 생성 요청 → videoId 추출
4. 상태 폴링 (10초 간격) → completed/error
5. 영상 파일 열기

## 검증 포인트
- [ ] TTS가 해당 언어로 나레이션하는지
- [ ] 제목 오버레이에 해당 언어 문자가 정상 렌더링되는지 (☒ 아님)
- [ ] 자막에 해당 언어 문자가 정상 표시되는지
- [ ] Dailymotion 검색이 해당 언어로 되는지

## 예시
```
/tech:test-multilingual language=ja
/tech:test-multilingual language=es env=prod
```
