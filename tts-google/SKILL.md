---
name: tts-google
description: Google Cloud TTS — Neural2/Studio Voice, 다국어 fallback 프로바이더
user-invocable: false
paths: short-video-maker/src/YTB-tts/providers/tts/GoogleTTS.ts
---

## 용도

Google Cloud Text-to-Speech API를 사용한 TTS. Gemini TTS 또는 ElevenLabs 사용 불가 시
fallback 프로바이더. Neural2/Studio 음성, 7개 언어 지원.

## 핵심 파일

- `src/YTB-tts/providers/tts/GoogleTTS.ts` — 메인 클래스
- `src/YTB-tts/interfaces.ts` — `ITTSProvider`, `TTSVoice`, `TTSOptions`, `TTSResult`

## 의존성

- **npm**: `@google-cloud/text-to-speech`
- **env**: GCP 서비스 계정 (GOOGLE_APPLICATION_CREDENTIALS 또는 default credentials)
- **GCP**: Cloud Text-to-Speech API 활성화 필요

## API/인터페이스

```typescript
class GoogleTTS implements ITTSProvider {
  constructor(options?: { defaultLanguage?: string; defaultVoice?: string })

  async synthesize(text: string, outputPath: string, options?: TTSOptions): Promise<TTSResult>
  async synthesizeBatch(texts: string[], outputDir: string, options?: TTSOptions): Promise<TTSResult[]>
  async isAvailable(): Promise<boolean>
  async getVoices(languageCode?: string): Promise<TTSVoice[]>
}

// Voice 프리셋:
// 한국어: ko-KR-Neural2-A(여), ko-KR-Neural2-B(여), ko-KR-Neural2-C(남)
//         ko-KR-Studio-A(여), ko-KR-Studio-B(남)
// 영어:   en-US-Neural2-C(여), en-US-Neural2-D(남), en-US-Neural2-E(여)
// 일본어: ja-JP-Neural2-B(여), ja-JP-Neural2-C(남)
// 지원 언어: ko, en, ja, zh, es, fr, de
```

## 다른 프로젝트에 이식하기

1. `GoogleTTS.ts` + `interfaces.ts` 복사
2. `npm install @google-cloud/text-to-speech`
3. GCP 서비스 계정 설정 (JSON 키파일 또는 ADC)
4. Cloud TTS API 활성화

```typescript
import { GoogleTTS } from './GoogleTTS';
const tts = new GoogleTTS({ defaultLanguage: 'ko-KR' });
const result = await tts.synthesize('안녕하세요', '/tmp/output.mp3', {
  voiceId: 'ko-KR-Studio-A',
  speed: 1.0,
  pitch: 0,
});
// result.path → MP3, result.duration → 초
```

## 주의사항

- 출력은 MP3 (직접 사용 가능, 변환 불필요)
- Studio 음성이 Neural2보다 품질 우수하나 비용 높음
- `effectsProfileId: ['small-bluetooth-speaker-class-device']` 기본 적용 (모바일 최적화)
- 언어 코드 자동 매핑: `'ko'` → `'ko-KR'`, `'en'` → `'en-US'`
- GCP 프로젝트에 TTS API가 활성화되어 있어야 함
- Gemini TTS 대비 장점: 안정성, Studio 품질 / 단점: 감정 표현 제한적
