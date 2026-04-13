---
name: tts-gemini
description: Gemini TTS — REST API 직접 호출, 다국어 30개 Voice, PCM 출력
user-invocable: false
paths: short-video-maker/src/YTB-tts/providers/tts/GeminiTTS.ts
---

## 용도

Google Gemini 2.5 Flash/Pro TTS로 고품질 음성 합성. 한국어/영어 최적화,
Voice 성별/스타일 자동 선택, 뉴스 전용 Voice 추천. SDK 404 버그 회피를 위해 REST API 직접 호출.

## 핵심 파일

- `src/YTB-tts/providers/tts/GeminiTTS.ts` — 메인 클래스

## 의존성

- **npm**: 없음 (fetch API만 사용)
- **env**: `GOOGLE_GEMINI_API_KEY` (또는 `GEMINI_API_KEY`)

## API/인터페이스

```typescript
interface GeminiTTSResult {
  audio: ArrayBuffer;      // raw PCM (24kHz, 16bit, mono)
  audioLength: number;     // 바이트 수
  voice: string;           // 사용된 Voice 이름
  gender: string;          // 'female' | 'male'
}

class GeminiTTS {
  constructor(config?: { apiKey?: string; model?: string; defaultGender?: 'female'|'male'|'random' })

  // 메인 TTS 생성
  async generate(text: string, voice?: string, options?: {
    language?: 'ko' | 'en';
    gender?: 'female' | 'male' | 'random';
    useNewsVoice?: boolean;
    stylePrompt?: string;
  }): Promise<GeminiTTSResult>

  getRandomVoice(gender?): { name: string; gender: string }
  getDefaultVoice(language?, gender?): { name: string; gender: string }
  getNewsVoice(gender?): { name: string; gender: string }
}

// 주요 Voice: Kore(여/뉴스), Charon(남/뉴스), Leda(여/따뜻), Puck(남/활기)
// 모델: gemini-2.5-flash-preview-tts (기본), gemini-2.5-pro-preview-tts (고품질)
```

## 다른 프로젝트에 이식하기

1. `GeminiTTS.ts` 복사
2. `GOOGLE_GEMINI_API_KEY` 환경변수 설정
3. 출력은 raw PCM → `AudioProcessor.savePcmToMp3()`로 MP3 변환 필요

```typescript
import { GeminiTTS } from './GeminiTTS';
const tts = new GeminiTTS();
const result = await tts.generate('안녕하세요', 'Charon', { language: 'ko' });
// result.audio → ArrayBuffer (PCM 24kHz 16bit mono)
```

## 주의사항

- SDK(`@google/generative-ai`)는 TTS 엔드포인트에서 404 에러 발생 → REST API 직접 호출 필수
- 출력은 raw PCM (MP3/WAV 아님) → FFmpeg로 변환 필요
- Voice 30개, 24개 언어 지원 (같은 Voice가 여러 언어 처리)
- Flash 모델이 기본 (낮은 latency), Pro는 고품질 필요시
- 잘못된 voice 이름은 자동 fallback (언어별 기본 voice)
