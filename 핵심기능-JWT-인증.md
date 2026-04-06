# JWT 인증

Node.js 버전에는 인증이 전혀 없었습니다. 누구나 북카드를 생성/삭제할 수 있었고, 누가 만든 카드인지 추적할 수 없었습니다. 마이그레이션의 핵심 목표 중 하나가 JWT 기반 Stateless 인증 구현이었습니다.

---

## 왜 JWT인가

### Session vs JWT

| 기준 | Session | JWT |
|---|---|---|
| 서버 상태 | Stateful (서버가 기억) | Stateless (서버가 기억 안 함) |
| 확장성 | 낮음 (세션 공유 필요) | 높음 (어떤 서버든 토큰 검증 가능) |
| 저장 위치 | 서버 메모리 | 클라이언트 (localStorage) |
| 프론트 분리 | 복잡 | 간단 (Authorization 헤더) |
| 토큰 무효화 | 즉시 가능 | 만료 전 취소 어려움 |

이 프로젝트는 React(포트 5173) + Spring Boot(포트 8080)가 완전히 분리된 구조입니다. 추후 서버 확장(scale-out)을 고려한 Stateless 설계와 SPA 친화성을 이유로 JWT를 선택했습니다.

---

## JWT 구조

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyQGV4YW1wbGUuY29tIiwiaWF0Ijox...
│─────────────────────│─────────────────────────────────────────────│─────────────│
       Header                          Payload                      Signature
```

- **Header**: 알고리즘 정보 (`HS256`)
- **Payload**: 사용자 정보 (email, 발급시간, 만료시간) — Base64url 인코딩, 누구나 디코딩 가능
- **Signature**: SecretKey로 만든 서명 — 위조 방지용 (암호화 ≠ 서명)

> Payload는 공개되어 있습니다. 비밀번호나 민감 정보는 절대 담으면 안 됩니다.

---

## 인증 흐름

### 1. 로그인 → 토큰 발급

```
POST /api/auth/login
{ "email": "user@example.com", "password": "123456" }

AuthController.login()
  └─ AuthService.login()
       ├─ UserRepository.findByEmail() → User 조회
       ├─ passwordEncoder.matches(raw, encoded) → BCrypt 검증
       └─ JwtUtil.generateToken(email) → "eyJhbG..."

응답: { "token": "eyJhbG...", "email": "...", "nickname": "..." }
클라이언트: localStorage에 token 저장
```

### 2. 인증 필요 요청 → 토큰 검증

```
DELETE /api/books/1
Authorization: Bearer eyJhbG...

JwtAuthFilter.doFilterInternal()
  ├─ Authorization 헤더에서 "Bearer " 이후 토큰 추출
  ├─ JwtUtil.extractEmail(token) → "user@example.com"
  ├─ SecurityContext가 비어있는 경우만 진행 (중복 처리 방지)
  ├─ UserDetailsService.loadUserByUsername(email) → DB 조회
  ├─ JwtUtil.isValid(token, userDetails)
  │    ├─ email 일치 여부
  │    └─ 만료 여부 (expiration 클레임 vs 현재 시간)
  └─ SecurityContextHolder에 UsernamePasswordAuthenticationToken 저장

SecurityConfig 권한 확인
  └─ DELETE /api/books/** → .authenticated() → 통과

BookController.deleteBook(@AuthenticationPrincipal UserDetails)
```

---

## 핵심 컴포넌트

### JwtUtil — 토큰 생성/검증

```java
@Component
public class JwtUtil {

    @Value("${jwt.secret}")
    private String secret;

    private final long expirationMs = 24 * 60 * 60 * 1000; // 24시간

    // 토큰 생성: 이메일을 subject로
    public String generateToken(String email) {
        return Jwts.builder()
                .subject(email)
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + expirationMs))
                .signWith(getSigningKey())  // HS256 서명
                .compact();
    }

    // 이메일 추출
    public String extractEmail(String token) {
        return Jwts.parser()
                .verifyWith(getSigningKey())
                .build()
                .parseSignedClaims(token)
                .getPayload()
                .getSubject();
    }

    // 유효성 검증: 이메일 일치 + 만료 여부
    public boolean isValid(String token, UserDetails userDetails) {
        String email = extractEmail(token);
        return email.equals(userDetails.getUsername()) && !isExpired(token);
    }

    private SecretKey getSigningKey() {
        return Keys.hmacShaKeyFor(Decoders.BASE64.decode(secret));
    }
}
```

### JwtAuthFilter — 매 요청 인증

```java
@Component
@RequiredArgsConstructor
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtUtil jwtUtil;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        String header = request.getHeader("Authorization");
        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            String email = jwtUtil.extractEmail(token);

            if (email != null && SecurityContextHolder.getContext().getAuthentication() == null) {
                UserDetails userDetails = userDetailsService.loadUserByUsername(email);
                if (jwtUtil.isValid(token, userDetails)) {
                    UsernamePasswordAuthenticationToken auth =
                        new UsernamePasswordAuthenticationToken(
                            userDetails, null, userDetails.getAuthorities());
                    SecurityContextHolder.getContext().setAuthentication(auth);
                }
            }
        }
        filterChain.doFilter(request, response);
    }
}
```

### SecurityConfig — 엔드포인트별 권한

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http
            .csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                    .dispatcherTypeMatchers(DispatcherType.ASYNC).permitAll()  // SSE async dispatch
                    .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()     // CORS preflight
                    .requestMatchers("/api/auth/**").permitAll()
                    .requestMatchers(HttpMethod.GET, "/api/books", "/api/books/**").permitAll()
                    .requestMatchers("/images/**").permitAll()
                    .requestMatchers(HttpMethod.POST, "/api/books/generate", "/api/books/generate/stream").authenticated()
                    .requestMatchers(HttpMethod.DELETE, "/api/books/**").authenticated()
                    .requestMatchers(HttpMethod.POST, "/api/books/*/like").authenticated()
                    .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
}
```

---

## 북카드 소유자 확인

삭제 권한을 프론트에서 구현하기 위해 `Book` 엔티티에 소유자 이메일을 노출했습니다.

```java
@ManyToOne(fetch = FetchType.EAGER)
@JoinColumn(name = "user_id")
@JsonIgnore                // User 전체 직렬화 차단
private User creator;

public String getCreatedBy() {  // 이메일만 노출
    return creator != null ? creator.getEmail() : null;
}
// → JSON: { "createdBy": "user@example.com" }
```

프론트에서는 JWT payload를 디코딩해 현재 사용자 이메일과 비교합니다.

```js
getCurrentUserEmail() {
    const token = localStorage.getItem(TOKEN_KEY);
    if (!token) return null;
    const payload = JSON.parse(atob(token.split('.')[1]));
    return payload.sub;  // subject = 이메일
}
// book.createdBy === getCurrentUserEmail() 이면 삭제 버튼 표시
```

---

## 비밀번호 — BCrypt

```java
// 회원가입: 자동 salt 생성 후 단방향 해시
String encoded = passwordEncoder.encode("password123");
// → "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy"

// 로그인: 입력값을 같은 salt로 해싱 후 저장된 해시와 비교
passwordEncoder.matches("password123", encoded); // → true
```

- **단방향**: 복호화 불가
- **Salt 자동 포함**: 같은 비밀번호도 매번 다른 해시 → Rainbow Table 공격 방어
- **Cost Factor**: 연산 비용 조절로 Brute Force 속도 제한

---

## 순환 참조 해결

```
SecurityConfig → JwtAuthFilter → AuthService → PasswordEncoder → SecurityConfig
                                                                      ↑ 순환!
```

`PasswordEncoder`를 별도 클래스로 분리해 순환을 끊었습니다.

```java
// PasswordEncoderConfig.java (별도 @Configuration)
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
// SecurityConfig와 AuthService 모두 이 Bean을 주입받음 → 순환 없음
```

---

## 면접 Q&A

**Q. JWT와 Session 방식의 차이는?**
Session은 서버가 상태를 저장하는 Stateful 방식으로 서버 확장 시 세션 공유 문제가 생깁니다. JWT는 Stateless 방식으로 토큰 자체에 인증 정보가 담겨 있어 서버가 따로 저장할 필요가 없습니다. 이 프로젝트는 React SPA + Spring Boot 분리 구조, 확장성 고려해 JWT를 선택했습니다.

**Q. JWT 토큰 탈취 시 대응은?**
JWT의 단점으로 만료 전 무효화가 어렵습니다. 실무 보완책: ① Access Token 만료 짧게 + Refresh Token 별도 발급 ② Redis에 블랙리스트 저장 ③ Refresh Token Rotation. 이 프로젝트는 학습 목적이라 Access Token 24시간 단일 방식으로 구현했습니다.

**Q. BCrypt를 사용한 이유는?**
단방향 해시로 복호화 불가, Salt 자동 포함으로 Rainbow Table 공격 방어, Cost Factor로 Brute Force 속도 제한. MD5나 SHA-1은 이미 취약점이 알려져 있어 사용하지 않았습니다.

**Q. OncePerRequestFilter를 사용한 이유는?**
서블릿 필터는 포워드나 에러 처리 같은 내부 디스패치에서 중복 실행될 수 있습니다. `OncePerRequestFilter`는 하나의 HTTP 요청당 정확히 한 번만 실행됨을 보장합니다. JWT 검증이 중복 실행되면 불필요한 DB 조회가 발생합니다.

**Q. SecurityContext의 생명주기는?**
`SessionCreationPolicy.STATELESS` 설정 시 세션을 생성하지 않고 요청이 끝나면 SecurityContext를 초기화합니다. 매 요청마다 JWT를 검증해 SecurityContext를 새로 세팅하는 방식입니다. 내부적으로 ThreadLocal을 사용해 스레드별로 독립 저장됩니다.
