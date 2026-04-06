# JWT 인증

Node.js 버전에는 인증이 없었습니다. Spring Boot 마이그레이션의 핵심 목표 중 하나가 **Spring Security + JWT 기반 인증/인가** 구현이었습니다.

---

## 인증 흐름

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant F as JwtAuthFilter
    participant DB as UserRepository
    participant SC as SecurityContext
    participant Ctrl as Controller

    C->>F: 요청 (Authorization: Bearer {token})
    F->>F: 토큰에서 이메일 추출
    F->>DB: 이메일로 사용자 조회
    DB-->>F: UserDetails
    F->>F: 서명 검증 + 만료 확인
    F->>SC: 인증 정보 저장
    SC->>Ctrl: 인증된 요청 전달
    Ctrl-->>C: 응답
```

---

## 엔드포인트 권한 설계

| 엔드포인트 | 인증 |
|---|---|
| `GET /api/books/**` | 공개 |
| `POST /api/auth/**` | 공개 |
| `/images/**` | 공개 |
| `POST /api/books/generate*` | 인증 필요 |
| `DELETE /api/books/**` | 인증 필요 |
| `POST /api/books/*/like` | 인증 필요 |

---

## 핵심 컴포넌트

**JwtUtil** — 토큰 생성/검증
- 이메일을 subject로 HS256 서명, 24시간 만료
- 검증: 이메일 일치 + 만료 여부 확인

**JwtAuthFilter** (`OncePerRequestFilter`) — 매 요청 토큰 검증
- Authorization 헤더에서 토큰 추출
- 검증 성공 시 SecurityContext에 인증 정보 저장
- `OncePerRequestFilter`: 포워드/에러 디스패치 등 내부 처리에서 중복 실행 방지

**SecurityConfig** — 세션리스 설정
- `SessionCreationPolicy.STATELESS`: 세션 생성 없음, 매 요청마다 JWT 검증

**BCrypt** — 비밀번호 해시
- 단방향, Salt 자동 생성 (같은 비밀번호도 매번 다른 해시)
- Rainbow Table 공격 방어

---

## 북카드 소유자 확인

삭제 버튼을 내 카드에만 표시하기 위해 API 응답에 작성자 이메일을 포함합니다.

```java
@JsonIgnore
private User creator;  // User 전체는 직렬화 차단

public String getCreatedBy() {
    return creator != null ? creator.getEmail() : null;
}
// → JSON: { "createdBy": "user@example.com" }
```

프론트에서는 JWT payload를 디코딩해 현재 사용자와 비교합니다.

```js
const payload = JSON.parse(atob(token.split('.')[1]));
// book.createdBy === payload.sub 이면 삭제 버튼 표시
```

---

## 순환 참조 해결

```
SecurityConfig → JwtAuthFilter → AuthService → PasswordEncoder → SecurityConfig
```

`PasswordEncoder`를 별도 `@Configuration` 클래스(`PasswordEncoderConfig`)로 분리해 순환을 끊었습니다.
