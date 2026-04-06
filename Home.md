# BookCard Wiki

> **Node.js/Express → Spring Boot 마이그레이션 프로젝트**
> AI가 책을 분석해 감성적인 북카드(표지 이미지 + 마케팅 문구)를 자동 생성하는 서비스

---

## 마이그레이션 개요

팀 프로젝트로 Node.js/Express 기반으로 구현한 서비스를 **혼자** Spring Boot로 재구현했습니다.
단순 기능 이식이 아니라, 엔터프라이즈 수준의 아키텍처(JWT 인증, 전역 예외처리, 동시성 처리, 테스트 코드)를 적용하는 것을 목표로 했습니다.

| 구분 | Before (Node.js) | After (Spring Boot) |
|---|---|---|
| 런타임 | Node.js 18 | Java 17 |
| 프레임워크 | Express | Spring Boot 3.5.9 |
| 인증 | 없음 | JWT (jjwt 0.12.6) |
| DB | 없음 (메모리) | MySQL + JPA/Hibernate |
| 예외처리 | 분산 try-catch | GlobalExceptionHandler |
| 동시성 | 미처리 | 원자적 UPDATE, ThreadPoolExecutor |
| 테스트 | 없음 | JUnit5 + Mockito (17개) |

---

## 목차

### 1. 배경 & 목적
- [마이그레이션 배경](마이그레이션-배경)

### 2. 설계
- [기술 스택 비교](기술-스택-비교)
- [시스템 아키텍처](시스템-아키텍처)

### 3. 구현
- [단계별 구현 과정](구현-과정)
- [JWT 인증](핵심기능-JWT-인증)
- [AI 프롬프트 체이닝 & SSE](핵심기능-AI-프롬프트-체이닝-SSE)
- [동시성 처리](핵심기능-동시성-처리)

### 4. 품질
- [트러블슈팅](트러블슈팅)
- [테스트 & 성능](테스트-성능)
