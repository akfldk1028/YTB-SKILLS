---
name: tts-elevenlabs
description: ElevenLabs TTS — 고품질 다국어 음성, Sarah/Matilda/Adam 등 프리셋
user-invocable: false
paths: short-video-maker/src/YTB-tts/providers/tts/ElevenLabsTTS.ts
---

## 용도

ElevenLabs API를 사용한 고품질 TTS. Poetry Shorts에서 Sarah voice 0.5x 속도로 사용.
Kokoro voice ID 호환 매핑, 타임스탬프 기반 정확한 duration 계산.

## 핵심 파일

- `src/YTB-tts/providers/tts/ElevenLabsTTS.ts` — 메인 클래스
- `src/YTB-tts/interfaces.ts` — `ITTSProvider`, `TTSVoice`, `TTSOptions`, `TTSResult`

## 의존성

- **npm**: `@elevenlabs/elevenlabs-js`
- **env**: `ELEVENLABS_API_KEY`

## API/인터페이스

```typescript
interface TTSResult {
  path: string;           // 출력 파일 경로
  duration: number;       // 오디오 길이 (초)
  text: string;
  voiceId: string;
  model?: string;
  processingTime: number; // ms
}

class ElevenLabsTTS implements ITTSProvider {
  constructor(options?: { apiKey?: string; defaultVoiceId?: string; defaultModel?: string })

  async synthesize(text: string, outputPath: string, options?: TTSOptions): Promise<TTSResult>
  async synthesizeBatch(texts: string[], outputDir: string, options?: TTSOptions): Promise<TTSResult[]>
  async isAvailable(): Promise<boolean>
  async getVoices(): Promise<TTSVoice[]>
}

// Voice 프리셋: Sarah(친근 여성), Matilda(따뜻 여성), Arfa(활기 여성)
//              Axl(역동 남성), Adam(안정 남성), George(신뢰 남성)
//              Shimmer(감성), River(차분)
// 모델: eleven_multilingual_v2 (기본)
```

## 다른 프로젝트에 이식하기

1. `ElevenLabsTTS.ts` + `interfaces.ts` 복사
2. `npm install @elevenlabs/elevenlabs-js`
3. `ELEVENLABS_API_KEY` 환경변수 설정

```typescript
import { ElevenLabsTTS } from './ElevenLabsTTS';
const tts = new ElevenLabsTTS();
const result = await tts.synthesize('Hello world', '/tmp/output.mp3', {
  voiceId: 'sarah',    // 프리셋 이름 또는 ElevenLabs voice ID
  speed: 0.5,          // Poetry Shorts용 느린 속도
});
// result.path → MP3 파일, result.duration → 초
```

## 주의사항

- 출력은 MP3 (Gemini와 달리 변환 불필요)
- `convertWithTimestamps` API로 정확한 duration 계산 (alignment 데이터)
- Kokoro voice ID(`af_heart` 등)를 ElevenLabs voice ID로 자동 매핑
- Poetry Shorts: Sarah voice + 0.5x speed가 최적 조합
- 프리셋 이름(`sarah`, `adam`)으로도 지정 가능 (내부 ID 매핑)
