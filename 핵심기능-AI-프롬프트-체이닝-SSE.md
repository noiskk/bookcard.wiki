# AI 프롬프트 체이닝 & SSE

## 개요

북카드 생성은 이 서비스의 핵심 기능입니다. 단순히 "책 요약해줘"라는 단일 프롬프트로는 품질이 불안정했기 때문에, **4단계 프롬프트 체이닝** 방식을 도입했습니다. 각 단계의 결과가 다음 단계의 입력이 되어 점진적으로 품질을 높입니다.

생성에 30초~1분이 걸리기 때문에 사용자 이탈을 방지하기 위해 **SSE(Server-Sent Events)** 로 실시간 진행 상황을 전송합니다.

---

## 4단계 프롬프트 체이닝

```
사용자 입력
(isbn, title, author, description)
        │
        ▼
┌─────────────────────────────────────────────────┐
│ [1단계] analyzeBook() — GPT-4o                  │
│  입력: 제목, 저자, 설명                            │
│  출력: BookAnalysis                              │
│    - genre (장르: 소설/에세이/자기계발 등)          │
│    - mood (분위기: 따뜻한/날카로운 등)              │
│    - themes (핵심 테마 목록)                      │
│    - visualStyle (시각 스타일)                    │
└───────────────────────┬─────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│ [2단계] generateSummary() — GPT-4o              │
│  입력: 1단계 분석 결과 + 원본 설명                  │
│  출력: List<String> — 5개 마케팅 문구              │
│  (독자 감성을 자극하는 한국어 짧은 문장들)            │
└───────────────────────┬─────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│ [3단계] generateImagePrompt() — GPT-4o          │
│  입력: 1단계 분석 + 2단계 요약                     │
│  출력: 영문 이미지 생성 프롬프트 (DALL-E/Gemini용)  │
│  (한국 서적 감성, 텍스트 금지 조건 포함)             │
└───────────────────────┬─────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│ [4단계] generateImage() — Gemini                │
│  입력: 3단계 이미지 프롬프트                        │
│  출력: Base64 이미지 바이너리                       │
│  → ImageStorageService로 로컬 파일 저장           │
└─────────────────────────────────────────────────┘
```

### 체이닝이 필요한 이유

단일 프롬프트("책 요약하고 이미지 생성해줘")의 문제:
- 역할이 너무 많아 각 부분의 품질이 낮음
- 책 분석이 충분하지 않으면 요약도, 이미지도 엉뚱하게 나옴
- 단계별로 출력 형식(JSON, 리스트, 영문 프롬프트)이 달라 한 번에 처리하기 어려움

체이닝의 장점:
- 각 단계가 단일 책임 → 프롬프트 최적화 용이
- 1단계 분석 결과를 2단계, 3단계에 재활용 → 일관성 향상
- 단계별 품질 검증 가능

---

## 이미지 품질 개선 — 한국 서적 감성

국내 서적인데도 서양풍 이미지가 생성되는 문제를 개선했습니다.

```java
// 3단계 프롬프트 생성 시 명시
"This is a Korean book. Apply Korean aesthetic sensibilities:
 traditional ink wash painting (수묵화), watercolor, East Asian motifs,
 or contemporary Korean minimalist design.
 No text, no letters, no words, no writing, no characters, no glyphs."

// 4단계 Gemini 호출 직전 — GPT가 텍스트 금지를 빠뜨려도 이중 차단
String safePrompt = imagePrompt +
    " No text, no letters, no words, no writing, no characters, no glyphs of any kind in the image.";
```

---

## Spring AI vs 직접 구현

| | Spring AI (OpenAI) | Gemini SDK 직접 |
|---|---|---|
| 사용 모델 | GPT-4o (1~3단계) | Gemini 이미지 생성 (4단계) |
| 이유 | Spring AI 추상화 레이어 제공 | Spring AI에서 Gemini 이미지 생성 미지원 |
| 코드 | `chatClient.prompt().call()` | `client.models.generateContent()` |

Spring AI의 장점: 모델 공급자가 바뀌어도 코드 변경 최소화. 단, 최신 Gemini 이미지 생성 모델은 아직 미지원이라 Google GenAI SDK를 직접 사용했습니다.

---

## SSE (Server-Sent Events)

### SSE가 필요한 이유

4단계 체이닝의 총 소요시간은 30초~1분. 단순히 응답을 기다리게 하면 사용자가 진행 중인지, 에러가 났는지 알 수 없어 이탈률이 높아집니다.

### SSE vs WebSocket

| | SSE | WebSocket |
|---|---|---|
| 방향 | 서버 → 클라이언트 (단방향) | 양방향 |
| 프로토콜 | HTTP | WS |
| 복잡도 | 낮음 | 높음 |
| 적합한 경우 | 진행 상황, 알림 | 채팅, 실시간 협업 |

북카드 생성 진행 상황은 서버 → 클라이언트 단방향만 필요하므로 SSE가 적합합니다.

### 백엔드 구현

```java
@PostMapping(value = "/generate/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter generateBookWithProgress(
        @RequestBody @Valid BookGenerateRequest request,
        @AuthenticationPrincipal UserDetails currentUser) {

    SseEmitter emitter = new SseEmitter(5 * 60 * 1000L); // 타임아웃 5분

    // SSE 핵심: SecurityContext는 ThreadLocal → 새 스레드에 전파 안 됨
    // 부모 스레드에서 캡처 후 자식 스레드에 명시적으로 주입
    SecurityContext securityContext = SecurityContextHolder.getContext();

    executor.execute(() -> {
        SecurityContextHolder.setContext(securityContext);
        try {
            // 진행 상황 콜백
            Consumer<Integer> progressCallback = step -> {
                try {
                    emitter.send(SseEmitter.event()
                            .name("progress")
                            .data(Map.of("step", step, "totalSteps", 5)));
                } catch (IOException e) {
                    emitter.completeWithError(e);
                }
            };

            Book book = bookService.generateBook(request, currentUser, progressCallback);
            emitter.send(SseEmitter.event().name("complete").data(book));
            emitter.complete();
        } catch (Exception e) {
            emitter.completeWithError(e);
        } finally {
            SecurityContextHolder.clearContext(); // 스레드풀 오염 방지
        }
    });

    return emitter; // Tomcat이 비동기로 연결 유지
}
```

### Servlet 3.0 비동기 처리 원리

```
Client ──── POST /generate/stream ────▶ Tomcat 워커 스레드
                                              │
                                    SseEmitter 생성 후 즉시 반환
                                    (워커 스레드 해제됨)
                                              │
                                    Tomcat이 비동기 API로
                                    연결을 계속 유지
                                              │
                             ExecutorService 스레드 ──▶ AI 작업 수행
                                              │
                                    emitter.send() ──▶ 클라이언트에 데이터 전송
                                              │
                                    emitter.complete() ──▶ 연결 종료
```

워커 스레드가 AI 작업 내내 점유되면 Tomcat이 감당할 수 있는 동시 연결 수가 급감합니다. Servlet 3.0 async API 덕분에 워커 스레드는 즉시 반환되고, 실제 AI 작업은 별도 스레드풀에서 처리됩니다.

### 프론트엔드 연결

```js
const response = await fetch(`${BACKEND_URL}/api/books/generate/stream`, {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${authApi.getToken()}`
    },
    body: JSON.stringify(bookData)
});

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    const text = decoder.decode(value);
    const lines = text.split('\n');

    for (const line of lines) {
        if (line.startsWith('data:')) {
            const data = JSON.parse(line.substring(5));
            if (data.step) {
                setProgress((data.step / data.totalSteps) * 100);
            }
        }
    }
}
```

---

## SSE + Spring Security 충돌 해결

### 문제 1: SecurityContext 스레드 전파

`SecurityContextHolder`는 기본적으로 `ThreadLocal` 기반입니다. `ExecutorService`의 별도 스레드에서 실행되면 인증 정보가 사라져 `getCurrentUser()` 호출 시 NPE가 발생했습니다.

**해결**: 부모 스레드(요청 스레드)에서 컨텍스트를 캡처해 자식 스레드에 명시적으로 전달합니다. `finally` 블록에서 `clearContext()`로 스레드풀 오염을 방지합니다.

### 문제 2: async dispatch Access Denied

SSE 응답이 완료되면 Tomcat이 `DispatcherType.ASYNC` 타입의 내부 dispatch를 발생시킵니다. Spring Security 6는 이 dispatch에도 필터 체인을 재실행하는데, 이 시점에 SecurityContext가 비어있어 `anyRequest().authenticated()` 룰에 걸려 `Access Denied` 에러 로그가 출력됐습니다.

**해결**: SecurityConfig에 async dispatch를 명시적으로 허용합니다.

```java
.dispatcherTypeMatchers(DispatcherType.ASYNC).permitAll()
```

---

## 이미지 영속화

Node.js 버전의 가장 큰 문제: OpenAI DALL-E에서 반환하는 이미지 URL이 1~2시간 후 만료됩니다.

```java
@Service
public class ImageStorageService {

    public String saveBase64Image(String base64Data) throws IOException {
        byte[] imageBytes = Base64.getDecoder().decode(base64Data);
        String fileName = UUID.randomUUID() + ".png";
        Path uploadPath = Paths.get("uploads").toAbsolutePath();
        Files.createDirectories(uploadPath);
        Files.write(uploadPath.resolve(fileName), imageBytes);
        return "/images/" + fileName;  // DB에 저장하는 경로
    }
}
```

```java
// WebConfig.java — /images/** 요청을 로컬 파일 시스템으로 매핑
registry.addResourceHandler("/images/**")
        .addResourceLocations("file:" + uploadPath.toAbsolutePath() + "/");
```

---

## 단계별 소요시간 로깅

```java
public BookResult generateWithChaining(String title, String author, String description,
                                        Consumer<Integer> progressCallback) {
    long total = System.currentTimeMillis();

    long t1 = System.currentTimeMillis();
    BookAnalysis analysis = analyzeBook(title, author, description);
    log.info("[Chain 1/4] 책 분석 완료: {}ms", System.currentTimeMillis() - t1);
    progressCallback.accept(1);

    long t2 = System.currentTimeMillis();
    List<String> summaries = generateSummary(title, author, analysis);
    log.info("[Chain 2/4] 요약 완료: {}ms", System.currentTimeMillis() - t2);
    progressCallback.accept(2);

    long t3 = System.currentTimeMillis();
    String imagePrompt = generateImagePrompt(title, author, analysis, summaries);
    log.info("[Chain 3/4] 이미지 프롬프트 완료: {}ms", System.currentTimeMillis() - t3);
    progressCallback.accept(3);

    long t4 = System.currentTimeMillis();
    String imageBase64 = generateImage(imagePrompt);
    log.info("[Chain 4/4] 이미지 생성 완료: {}ms", System.currentTimeMillis() - t4);
    progressCallback.accept(4);

    log.info("[Chain Total] 전체 소요시간: {}ms", System.currentTimeMillis() - total);

    return new BookResult(analysis, summaries, imageBase64);
}
```

---

## 면접 Q&A

**Q. 프롬프트 체이닝을 사용한 이유는?**
단일 프롬프트로는 책 분석, 요약 생성, 이미지 프롬프트 생성, 이미지 생성을 한 번에 처리하기 어렵습니다. 각 단계를 분리하면 역할이 명확해지고, 앞 단계 결과를 다음 단계 컨텍스트로 활용해 일관성이 높아집니다.

**Q. SSE와 WebSocket의 차이는?**
SSE는 서버 → 클라이언트 단방향, HTTP 기반, 구현이 단순합니다. WebSocket은 양방향, 별도 프로토콜이 필요하고 복잡합니다. 북카드 생성 진행 상황 전달은 단방향으로 충분해서 SSE를 선택했습니다.

**Q. Spring Security에서 SSE가 동작 안 한 이유는?**
두 가지 문제였습니다. ① `SecurityContextHolder`가 ThreadLocal 기반이라 `ExecutorService` 스레드에 인증 정보가 전파되지 않아 DB 저장 시 NPE 발생 → 컨텍스트를 명시적으로 자식 스레드에 전달해 해결. ② SSE 완료 후 Tomcat이 `DispatcherType.ASYNC` dispatch를 발생시키는데 Spring Security 6가 이를 차단 → `dispatcherTypeMatchers(DispatcherType.ASYNC).permitAll()` 추가로 해결.
