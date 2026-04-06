# AI 프롬프트 체이닝 & SSE

---

## 프롬프트 체이닝

단일 프롬프트로는 책 분석 → 요약 → 이미지를 한 번에 처리하기 어렵고 품질이 불안정합니다. 각 단계의 결과가 다음 단계의 입력이 되는 **4단계 체이닝** 방식을 사용합니다.

```mermaid
flowchart TD
    INPUT(["📥 사용자 입력\ntitle · author · description"])

    subgraph CHAIN["🔗 4단계 프롬프트 체이닝"]
        direction TB
        S1["**1단계** · analyzeBook\n🤖 GPT-4o\n───────────────\n장르 · 분위기 · 테마 · 시각스타일"]
        S2["**2단계** · generateSummary\n🤖 GPT-4o\n───────────────\n마케팅 문구 5개"]
        S3["**3단계** · generateImagePrompt\n🤖 GPT-4o\n───────────────\n영문 이미지 프롬프트"]
        S4["**4단계** · generateImage\n✨ Gemini\n───────────────\nBase64 이미지"]

        S1 --> S2
        S2 --> S3
        S1 -.->|"분석 결과 재활용"| S3
        S3 --> S4
    end

    SAVE(["💾 로컬 저장  /images/UUID.png"])

    INPUT --> S1
    S4    --> SAVE
```

| 단계 | 모델 | 출력 |
|---|---|---|
| 1. 책 분석 | GPT-4o | 장르, 분위기, 테마, 시각 스타일 |
| 2. 한글 요약 | GPT-4o | 마케팅 문구 5개 |
| 3. 이미지 프롬프트 | GPT-4o | 영문 이미지 생성 프롬프트 |
| 4. 이미지 생성 | Gemini | Base64 이미지 |

### 이미지 모델 교체 — DALL-E → Gemini

Spring AI에서 Gemini 이미지 생성을 공식 지원하지 않아 Google GenAI SDK를 직접 연동했습니다. Gemini는 한국 서적 감성(수묵화, 수채화 스타일)이 DALL-E보다 잘 반영됩니다.

텍스트가 이미지에 삽입되는 문제를 막기 위해 프롬프트 끝에 no-text 지시를 강제 추가합니다.

```java
String safePrompt = imagePrompt +
    " No text, no letters, no words, no writing, no characters, no glyphs of any kind.";
```

---

## SSE (Server-Sent Events)

4단계 체이닝 특성상 생성에 30초~1분 소요됩니다. SSE로 단계별 진행 상황을 실시간 전송해 사용자 이탈을 방지합니다.

```mermaid
sequenceDiagram
    participant C  as 클라이언트
    participant T  as Tomcat 워커
    participant E  as ExecutorService
    participant AI as GPT-4o · Gemini

    C->>+T: POST /generate/stream
    Note over T: SseEmitter 생성<br/>SecurityContext 캡처
    T->>E: AI 작업 제출 (비동기)
    T-->>-C: SseEmitter 반환 ← 워커 즉시 해제

    loop 4단계 체이닝
        E->>AI: API 호출
        AI-->>E: 결과 반환
        E->>C: step 이벤트 (1 → 2 → 3 → 4)
    end

    E->>C: complete 이벤트 (북카드 데이터)
```

Servlet 3.0 async API 덕분에 워커 스레드는 AI 작업이 완료될 때까지 점유되지 않습니다. 실제 AI 작업은 `ExecutorService` 별도 스레드에서 처리됩니다.

---

## Spring Security + SSE 충돌

### 문제 1: SecurityContext 스레드 전파

`SecurityContextHolder`는 ThreadLocal 기반이라 `ExecutorService` 스레드에는 인증 정보가 자동 전파되지 않습니다. 요청 스레드에서 컨텍스트를 캡처해 자식 스레드에 명시적으로 전달합니다.

```java
SecurityContext ctx = SecurityContextHolder.getContext();
executor.execute(() -> {
    SecurityContextHolder.setContext(ctx);
    try { /* AI 작업 */ }
    finally { SecurityContextHolder.clearContext(); }
});
```

### 문제 2: async dispatch Access Denied

SSE 완료 후 Tomcat이 `DispatcherType.ASYNC` dispatch를 발생시키는데, Spring Security 6가 이를 차단해 Access Denied 로그가 출력됩니다.

```java
.dispatcherTypeMatchers(DispatcherType.ASYNC).permitAll()
```
