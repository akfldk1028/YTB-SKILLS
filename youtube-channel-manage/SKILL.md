---
name: youtube-channel-manage
description: YouTube 채널 관리 — 멀티채널 토큰, Secret Manager, 채널 생성 가이드
disable-model-invocation: true
allowed-tools: Bash(*/gcloud *) Bash(gcloud *) Bash(curl *)
argument-hint: [action=list|add|check] [channel=<name>]
---

# /youtube:channel-manage

YouTube 멀티채널 관리.

## 현재 등록된 채널
| channelName | YouTube 채널 | 용도 |
|-------------|-------------|------|
| main-channel | MainChannel | 메인 |
| sub-channel-1 | SubChannel1 | 서브 |
| news-channel-1 | NewsChannel1 | 뉴스 1 |
| news-channel-2 | NewsChannel2 | 뉴스 2 |
| poetry-channel | PoetryChannel | 시 |
| (미등록) | 테크 채널 | IT/테크 |

## 액션

### list — 채널 토큰 상태 확인
```bash
curl -s {BASE_URL}/api/youtube/auth/health-check
```

### add — 새 채널 추가
1. Google OAuth 인증 (브라우저에서 로그인)
2. `youtube-{channelName}.json` 토큰 파일 생성
3. `/deploy:youtube-token`으로 Secret Manager 업로드

### check — 특정 채널 인증 상태
```bash
curl -s {BASE_URL}/api/youtube/channels
```

## 핵심 파일
- `src/youtube-upload/services/YouTubeUploader.ts` — 멀티채널 OAuth
- `src/youtube-upload/services/YouTubeSecretManager.ts` — Secret Manager 통합
- `src/youtube-upload/services/YouTubeChannelManager.ts` — 채널 설정

## 토큰 파일 위치
- 마스터: `./temp-yt/youtube-*.json`
- Cloud Run: Secret Manager `YOUTUBE_DATA` (base64 tar.gz)
