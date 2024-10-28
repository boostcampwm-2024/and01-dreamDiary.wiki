## 1. 브랜치 종류와 네이밍 규칙

### 메인 브랜치
| 브랜치 이름 | 설명                                    |
|-------------|---------------------------------------|
| `main`      | 최종 배포 버전 코드가 포함된 메인 브랜치 |
| `develop`   | 다음 배포를 준비하는 브랜치로, `feature`와 `hotfix`가 병합됨 |

### 기능별 브랜치
| 브랜치 유형 | 네이밍 규칙                    | 설명                               |
|-------------|--------------------------------|------------------------------------|
| `feature`   | `feature/{기능이름}`           | 새로운 기능 추가 작업 시 사용      |
| `fix`       | `fix/{버그이름}`               | 버그 수정 작업 시 사용             |
| `hotfix`    | `hotfix/{긴급버그이름}`        | 배포 버전에 발생한 긴급 수정 시 사용 |
| `chore`     | `chore/{업무이름}`             | 설정 파일 수정, 환경 설정 등 기타 작업 시 사용 |
| `refactor`  | `refactor/{리팩토링내용}`      | 리팩토링 작업 시 사용              |
| `test`      | `test/{테스트내용}`            | 테스트 코드 추가 또는 수정 시 사용 |

> **예시**: `feature/login`, `fix/ui-bug`, `hotfix/payment-issue`

## 2. 브랜치 규칙

### 기본 규칙
- **소문자 및 하이픈(-)**: 네이밍은 소문자와 하이픈을 사용하여 단어를 구분합니다.
- **명확한 이름**: 기능이나 버그의 핵심 내용을 담아 한눈에 이해 가능하도록 합니다.
- **짧고 간결하게**: 너무 길지 않게 하며, 한 가지 작업이나 목적에 집중합니다.

### 병합 규칙
- `main` 브랜치는 **직접 커밋하지 않으며** PR(Pull Request)을 통해서만 변경이 이루어집니다.
- 모든 기능은 `develop` 브랜치로 병합하며, 병합 전 코드 리뷰를 반드시 완료합니다.
- **긴급 수정 사항(hotfix)**만 `main` 브랜치로 직접 병합 가능하며, 병합 후 `develop`에도 반영합니다.

### 기타 규칙
- **작업 완료 시점**: 모든 작업이 끝난 브랜치는 삭제하여 브랜치 관리를 간소화합니다.
- **PR 메시지**: PR 메시지는 해당 커밋 메시지 규칙을 준수하고, 작업 목적과 변경 사항을 간단히 설명합니다.

## 브랜치 전략

- Github Flow 전략을 기반으로 dev 브랜치를 추가하여 사용합니다.


```mermaid
gitGraph
   commit id: "Initial Commit" tag: "main"
   branch dev
   checkout dev
   commit id: "Set up project structure" tag: "dev"

   branch feature/login
   checkout feature/login
   commit id: "Add login form UI"
   commit id: "Implement login functionality"
   checkout dev
   merge feature/login tag: "Merge feature/login into dev"
   commit id: "Integrate Login Feature"

   branch feature/user-profile
   checkout feature/user-profile
   commit id: "Add user profile UI"
   commit id: "Connect profile with backend"
   checkout dev
   merge feature/user-profile tag: "Merge feature/user-profile into dev"
   commit id: "Integrate User Profile Feature"

   branch fix/navbar
   checkout fix/navbar
   commit id: "Fix navbar responsiveness"
   checkout dev
   merge fix/navbar tag: "Merge fix/navbar into dev"
   commit id: "Integrate Navbar Fix"

   checkout main
   merge dev tag: "Release to main"
   commit id: "Deploy Latest Changes"
```
