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

# 📗 GitHub 협업 GuideBook

> 실제 파트별로 Github를 어떻게 사용해야 하는지 순서대로 정리해놓은 문서입니다.

## 1단계: Issue 생성

1. Repo > Issues > New issue 클릭
2. 나오는 템플릿 중에서 **적절한 것 선택**
    - `✨ Feature`: 새로운 기능
    - `🐛 Fix`: 버그
    - `♻️ Refactor`: 코드 구조 개선
    - `🛠 Maintenance`: 설정, 문서 등
3. 이슈 내용 작성

<img width="961" alt="스크린샷 2025-04-16 오후 3 59 36" src="https://github.com/user-attachments/assets/6b99d53f-472c-4b14-882e-459770323d69" />

4. 우측 사이드바 설정 (혹은 하단)
    - **Assignees**
        - 본인이 작업할 경우 본인 할당
        - 다른 팀원에게 부탁하는 경우 해당 팀원 할당
    - **Labels**: 템플릿에 맞게 `feat`, `fix` 등 체크
5. **Submit new issue**

<br>

## 2단계: 브랜치 생성

1. 생성된 Issue 페이지의 우측에서 ‘Create a branch’ 선택
<img width="1512" alt="스크린샷 2025-04-16 오후 4 00 06" src="https://github.com/user-attachments/assets/b5c30cbd-e670-454e-b256-b5f95faa6dc1" />

2. 브랜치 네이밍 규칙에 따라 브랜치명 작성
    - **⚠️ Branch Source가 ‘develop’인지 다시 한 번 확인**
3. ‘Create branch’

<img width="697" alt="스크린샷 2025-04-16 오후 4 00 18" src="https://github.com/user-attachments/assets/1d831f48-78d2-42f7-9160-0f6245f609ed" />

4. Checkout in your local repository
    - 아래 코드 복사

<img width="1131" alt="스크린샷 2025-04-16 오후 4 00 32" src="https://github.com/user-attachments/assets/78a7e983-9d69-4fa7-9280-fd225883ea31" />

<br>

## 3단계: 본인 로컬 IDE 터미널에서 브랜치 이동

- **⚠️ branch를 파기 전 develop인지 확인합니다.**
- **⚠️ branch를 파기 전 develop에서 pull을 땡겨옵니다.**
    - 타 팀원이 merge한 것을 최신화하기 위함입니다.
    - pull 안하면 분기 꼬여서 나중에 힘들어집니다…

```bash
# 1. 최신 develop 받아오기
git checkout develop
git pull origin develop

# 2. 방금 만든 브랜치로 이동
git fetch origin
git checkout feature/#2-login-api

# 3. 확인
git branch  # 현재 브랜치가 feature/#2-login-api인지 확인
```

- **⚠️ 브랜치 변경 후 작업 전 IDE UI 상으로나 ‘git branch’를 통해 브랜치가 잘 변경됐는지 확인해주세요.**

<br>

## 4단계: 작업 후 Commit & Push

1. 자잘한 기능 단위로 커밋을 나눠서 작성
2. 원격 브랜치로 Push

```bash
# 변경된 파일 스테이징
git add {file}

# 커밋 메시지 작성
git commit -m "✨ feat: 로그인 API 구현 (#2)"

# 원격 브랜치로 푸시 [브랜치 주의]
git push origin feature/#2-login-api
```

- **⚠️  Commit 메시지에 꼭 이슈 번호 붙여주세요**
- **⚠️ `.gitignore`에 반드시 불필요한 파일과 민감한 정보가 포함된 파일을 등록합니다.**
    - 예: 로그 파일(`*.log`), IDE 설정 파일(`.vscode/`, `.idea/`), 빌드 결과물(`dist/`, `build/`) 등
    - `.env`, `.application.yml` 등 **민감 정보** 파일도 반드시 제외
- **⚠️ main이나 develop에 직접 push 하지 않도록 주의하세요!**
    - 본인 브랜치에 push 후 → pr → merge의 과정을 거쳐야 합니다.

<br>

## 5단계: PR(Pull Request) 생성

1. GitHub에서 "Compare & pull request" 버튼 클릭

<img width="925" alt="스크린샷 2025-04-16 오후 4 00 58" src="https://github.com/user-attachments/assets/30a31211-18f1-4c82-bd05-46cb55964f10" />

2. PR 템플릿에 맞게 작성
    - **⚠️  PR 제목이 곧 메인 화면에 보이는 최종 commit이 되므로, 꼭 규칙에 준수해서 작성해주세요.**
3. 사이드바 설정
    - Reviewers: 같은 파트 팀원 지정
    - **Labels**: `feat`, `fix` 등 선택
    - **Assignees**: 본인

<img width="1930" alt="스크린샷 2025-04-16 오후 4 01 59" src="https://github.com/user-attachments/assets/51d09ee4-8ed3-4ba3-9f34-5bebf0e920ec" />

<br>

## 6단계: PR 확인 & Merge

1. 1명의 팀원이 리뷰 → `Approve` 줄 때까지 대기
2. **No conflicts with base branch** (초록불) 확인
3. `Merge pull request` 클릭

<img width="1759" alt="스크린샷 2025-04-16 오후 4 02 12" src="https://github.com/user-attachments/assets/a051379a-3be8-4a95-acad-586a7df246ba" />

4. **Confirm merge** 클릭
    - **⚠️  클릭 전 Title 확인**
    - **⚠️ 제목은 최종 Commit으로 남음 → 중요!! 한 번더 확인**

<img width="922" alt="스크린샷 2025-04-16 오후 4 02 25" src="https://github.com/user-attachments/assets/6d0356f3-d9d9-47ba-86e4-99a71c38ac87" />

- **⚠️ PR이 Merge된 후에는 해당 브랜치를 반드시 삭제한다.**
    - 브랜치를 정리하지 않으면 불필요한 브랜치가 쌓여 협업 시 혼란을 줄 수 있습니다.
    - Merge 완료 후 GitHub에서 제공하는 `Delete branch` 버튼을 클릭해 브랜치를 정리한다.

<img width="1453" alt="스크린샷 2025-04-16 오후 4 02 37" src="https://github.com/user-attachments/assets/e2de3e14-7896-4047-93b9-88357574ae05" />

<br>

## 7단계: 로컬 브랜치 develop 동기화

- **⚠️ PR이 Merge된 후, 반드시 본인의 로컬에서도 develop 브랜치를 최신 상태로 동기화해야 합니다!!**

```bash
git checkout develop
git pull origin develop
```

## 수동 빅뱅 배포 (CI/CD 연동 전)

### Frontend [Next.js]

1. **개발 환경에서 확인**
   - 로컬에서 최종 변경사항 테스트 완료
   - PR 리뷰 및 승인 후 `develop` 브랜치에 머지

2. **배포 서버 접속**
   ```bash
   ssh dev@<instance-ip>
   ```

3. **소스코드 최신화**
   ```bash
   cd /home/looper/frontend
   git pull origin develop
   ```

4. **의존성 설치 및 빌드**
   ```bash
   npm install
   npm run build
   ```

5. **상태 확인**
   ```bash
   # 빌드 결과 확인
   ls -la .next/
   
   # 정적 파일 정상 생성 확인
   ls -la public/
   ```

6. **배포 완료 확인**
   - 브라우저에서 서비스 페이지 접속하여 동작 확인
   - 개발자 도구로 네트워크 요청 및 리소스 로딩 확인

### Backend [SpringBoot]

1. **개발 환경에서 확인**
   - 로컬에서 통합 테스트 완료
   - PR 리뷰 및 승인 후 `develop` 브랜치에 머지

2. **배포 서버 접속**
   ```bash
   ssh dev@<instance-ip>
   ```

3. **소스코드 최신화**
   ```bash
   cd /home/looper/backend
   git pull origin develop
   ```

4. **서비스 중지 및 빌드**
   ```bash
   # 현재 실행 중인 서비스 중지
   sudo systemctl stop backend
   
   # Gradle 빌드 실행
   ./gradlew clean build -x test
   ```

5. **서비스 재시작**
   ```bash
   sudo systemctl start backend
   
   # 로그 확인
   sudo journalctl -u backend -f
   ```

6. **배포 완료 확인**
   ```bash
   # 상태 확인
   sudo systemctl status backend
   
   # API 엔드포인트 테스트
   curl -I http://localhost:8080/api/health
   ```

### AI [FastAPI]

1. **개발 환경에서 확인**
   - 로컬에서 추론 성능 및 정확도 테스트 완료
   - PR 리뷰 및 승인 후 `develop` 브랜치에 머지

2. **배포 서버 접속**
   ```bash
   ssh dev@<instance-ip>
   ```

3. **소스코드 최신화**
   ```bash
   cd /home/looper/ai
   git pull origin develop
   ```

4. **서비스 재시작**
   ```bash
   # 현재 실행 중인 FastAPI 서비스 중지
   sudo systemctl stop ai-server
   
   # 서비스 재시작
   sudo systemctl start ai-server
   
   # 로그 확인
   sudo journalctl -u ai-server -f
   ```

5. **모델 상태 확인**
   ```bash
   # Ollama 프로세스 확인
   ps aux | grep ollama
   
   # API 엔드포인트 동작 확인
   curl -I http://localhost:8000/health
   ```

6. **추론 기능 테스트**
   - 간단한 테스트 요청으로 추론 결과 확인
   - 로그에서 오류 메시지 없는지 확인

> **주의사항**: 모델 자체를 변경하는 경우 약 5-10분의 추가 시간이 소요될 수 있음

---
🎯 이 문서는 지속 업데이트될 예정입니다. 새로운 컨벤션이나 정책이 추가될 경우 반드시 이 문서도 함께 수정해주세요!