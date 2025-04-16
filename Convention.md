# 📘 GitHub 협업 컨벤션 A to Z

> Looper 프로젝트의 협업 흐름을 정리한 문서입니다.

## 1. 브랜치 전

### 📌 기본 브랜치 구조

```
main          ← 운영 배포용 브랜치 (prod)
└── develop   ← 개발 통합 브랜치 (default)
    ├── feature/xxx
    ├── fix/xxx
    ├── refactor/xxx
    ├── chore/xxx
```

### 📌 브랜치 네이밍

```
<type>/<#issue-number>-<short-description>
```

> 브랜치명은 간결하고, 이슈 번호를 포함하도록 한다.

### 📌 브랜치 prefix

| prefix      | 설명               |
|-------------|--------------------|
| `feature/`  | 기능 개발          |
| `fix/`      | 버그 수정          |
| `refactor/` | 구조 개선          |
| `chore/`    | 설정, 환경 등 잡일 |
| `hotfix/`   | 운영 중 긴급 수정  |

예: `feature/#13-login-api`

<br>

## 2. 브랜치 보호 정책

- 보호 브랜치 설정 (`main`, `develop`)

| 브랜치    | 규칙                                                                 |
|-----------|----------------------------------------------------------------------|
| `main`    | ✅ PR 없이 직접 push 금지<br>✅ Force push 금지<br>✅ Merge 시 1인 이상 Reviewer Approve 필수 |
| `develop` | ✅ PR 없이 직접 push 금지<br>✅ 리뷰 필수<br>✅ Merge 시 1인 이상 Reviewer Approve 필수 (프런트, 백의 경우 제거) |

<br>


## 3. Commit Message Convention

### 📌 커밋 메시지 형식

```bash
<type>: <subject> (#Issue Number)
```

> 가능한 기능별로 적절히 나누어 커밋하도록 한다. [Issue 번호 필수]

### 📌 커밋 타입 (+이모지)

| 타입       | 설명                                                   |
|------------|--------------------------------------------------------|
| `feat`     | 새로운 기능 추가 (기획된 기능 or 핵심 로직 개발)       |
| `fix`      | 버그 수정 (기능 오작동, QA 중 발견 등)                 |
| `docs`     | 문서 변경 (README, Wiki 등)                            |
| `refactor` | 코드 리팩토링 (기능 변화 없이 구조/가독성 개선)        |
| `style`    | 코드 스타일만 변경 (포맷팅, 세미콜론, lint fix 등)     |
| `test`     | 테스트 코드 추가, 테스트 로직 리팩토링                |
| `chore`    | 설정 변경                                               |
| `hotfix`   | 운영 배포 중 급한 수정                                  |
| `perf`     | 성능 최적화                                             |
| `ci`       | CI/CD 자동화, 워크플로우 변경 (chore와 구분 시 사용)   |

Gitmoji 참고:  
[https://velog.io/@heejin-k/협업을-위한-컨벤션-Gitmoji-사용하기](https://velog.io/@heejin-k/%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%BB%A8%EB%B2%A4%EC%85%98-Gitmoji-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)

<br>


## 4. Issue Guide

### 📌 이슈 작성 규칙

> New issue 선택 후 4가지 템플릿 중 하나를 반드시 사용하도록 한다.

### 📌 템플릿 - 라벨 기준

| 템플릿 이름    | 라벨 매칭                                 |
|----------------|--------------------------------------------|
| ✨ Feature      | `feat`, `test`                             |
| 🐛 Fix         | `fix`, `hotfix`, `perf` (운영 중 문제)     |
| ♻️ Refactor    | `refactor`, `style`, `perf` (내부 개선)    |
| 🛠 Maintenance | `ci`, `chore`, `docs`                      |

> 해당되는 라벨 중 하나를 선택합니다.

### ⚠️ 주의 사항

- `perf`는 문제 성격이면 `fix`, 개선 성격이면 `refactor`
- `docs`는 이슈만 생성하고 브라우저에서 직접 `develop` 브랜치 수정 (브랜치/PR 생략 가능)
- `hotfix`는 `main`에 바로 머지 가능

<br>


## 5. PR Guide

### 📌 PR 작성 방법

> `develop` 브랜치에 Merge하면 “Compare & pull request” 버튼이 뜹니다.  
제공된 템플릿에 맞춰 작성해주세요.

<img width="1651" alt="스크린샷 2025-04-16 오후 3 50 50" src="https://github.com/user-attachments/assets/3ebe00c3-c0b1-4f3c-a62e-953e4ff2f38b" />

```markdown
## ☝️Issue Number
- resolve #

## 📍 PR 타입 (하나 이상 선택)
- [ ] 기능 추가
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트
- [ ] 기타 사소한 수정

## 📌 개요
- 개요 작성

## 🔎 Key Changes
- commit 과 함께 첨부해주세요

## 💌 To Reviewers
- 리뷰어가 참고해야 하는 내용

## 📸 스크린샷
- 선택사항 입니다.

## ✅ 체크 리스트
- [ ] 코드가 정상적으로 컴파일되는지 확인했습니다.
- [ ] PR이 관련 이슈를 정확히 참조하고, 적절한 라벨을 선택했습니다.
- [ ] 모든 테스트가 성공적으로 통과했습니다.
- [ ] 관련 문서를 WIKI에 업데이트했습니다.
- [ ] 코드 스타일 가이드라인을 준수했습니다.
- [ ] 코드 리뷰어를 지정했습니다.
```

- Issue 번호를 적어주세요. (PR을 보내면 해당 Issue는 자동 close 됩니다.)
- 이후 템플릿에 맞게 꼼꼼히 작성해주세요.

### ⚠️ 주의 사항

- 리뷰어 지정: 같은 파트 최소 1명에게 지정해주세요.
    - 프런트는 Reviewer 1명 Approve 규칙 제거됨

<br>

## 6. 태그(라벨) 시스템

> Issue와 PR에서 적절한 라벨을 골라주세요.

| 라벨       | 설명              | 색상   |
|------------|-------------------|--------|
| `feat`     | 기능 추가         | 🟨 노랑 |
| `fix`      | 버그 수정         | 🟥 빨강 |
| `refactor` | 구조 개선         | 🟩 초록 |
| `perf`     | 성능 개선         | 🟦 청록 |
| `style`    | 포맷팅            | 🟦 파랑 |
| `test`     | 테스트 코드 추가  | 🟧 연분홍 |
| `chore`    | 설정, 자동화 작업 | ⚙️ 회색 |
| `ci`       | CI/CD 설정        | 🟧 주황 |
| `hotfix`   | 긴급 수정         | 🟥 다홍 |
| `docs`     | 문서 변경         | 📘 회색 |

<br>

## 7. Merge 정책

### 📌 브랜치 병합 규칙

- 모든 작업은 PR로 `develop`에 병합
- `main`은 `hotfix` 외 직접 머지 금지
- PR 제목이 최종 커밋 메시지가 된다  
  → 예: `[#13] 로그인 API 구현`

### 📌 브랜치 병합 방식

- ✅ **Merge Commit** (`Create a merge commit`)  
  → 이력 추적에 명확하고, 브랜치별 작업 히스토리를 보존 가능

---
