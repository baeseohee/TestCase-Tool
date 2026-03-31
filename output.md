# TestCase-Tool 코드베이스 분석 보고서

> 작성일: 2026-03-31 | 분석자: Senior Software Architect

---

## 1. 프로젝트 개요

**서비스명**: TCMS (Test Case Management System)

TMS(Test Management System)와 유사한 **QA 테스트 케이스 관리 플랫폼**이다. 소프트웨어 개발팀의 QA 엔지니어가 테스트 케이스를 작성·관리하고, 테스트 실행 결과를 추적하며, 이슈를 칸반 보드로 관리할 수 있는 웹 애플리케이션이다.

**특징적인 기능**: AI 기반 테스트 케이스 자동 생성 (PRD 입력 → GPT 모델로 테스트 케이스 생성), 이메일 알림, Excel 가져오기/내보내기.

**배포 현황**:
- Frontend: https://testcase-e27a4.web.app (Firebase Hosting)
- Backend: https://testcase-tool.onrender.com (Render.com, Free Tier)
- Database: Supabase (PostgreSQL, Free Tier)
- **비용: $0/월**

---

## 2. 핵심 기능 목록

| # | 기능 | 설명 |
|---|------|------|
| 1 | 사용자 인증 | JWT 기반 로그인/회원가입, 계정 잠금(5회 실패→30분 잠금) |
| 2 | 역할 기반 접근 제어 | admin / viewer 2단계 권한 (실제 코드에서 확인) |
| 3 | 프로젝트 관리 | 프로젝트 CRUD, 자동 키 생성 (이름 앞글자 조합) |
| 4 | 테스트 케이스 관리 | CRUD + 폴더 계층 구조 + 버전 히스토리 |
| 5 | AI 테스트 케이스 생성 | PRD 입력 → OpenRouter API (gpt-oss-120b) → 테스트 케이스 자동 생성 |
| 6 | Excel 가져오기/내보내기 | 테스트 케이스 일괄 처리 |
| 7 | 테스트 실행 관리 | 테스트 런 생성, 테스트 케이스 할당, 결과 기록 |
| 8 | 이슈 관리 | 칸반 보드 (Todo→In Progress→In Review→Done), 파일 첨부 |
| 9 | 대시보드 & 통계 | 합격률, 우선순위 분포, 최근 활동, 추세 분석 |
| 10 | 이메일 알림 | 이슈/테스트 런 할당 및 완료 시 Brevo API로 발송 |

---

## 3. 전체 아키텍처 구조

```
┌─────────────────────────────────────────────────────────┐
│                      클라이언트                           │
│  React 18 + TypeScript + Tailwind CSS (Firebase Hosting) │
│  ┌─────────┐  ┌──────────┐  ┌──────────────────────┐   │
│  │ AuthCtx │  │ ToastCtx │  │ React Query (Cache)  │   │
│  └─────────┘  └──────────┘  └──────────────────────┘   │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Axios Instance (JWT 자동 첨부 / 401→로그인 리다이렉트) │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────┬───────────────────────────────┘
                          │ HTTPS REST API (/api/v1)
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    백엔드 (Render.com)                    │
│              FastAPI 0.95.2 + Uvicorn                    │
│  ┌──────────────────────────────────────────────────┐   │
│  │ Security Middleware (CORS, Rate Limit, Headers)  │   │
│  ├──────────────────────────────────────────────────┤   │
│  │ Routers: auth / users / projects / folders /     │   │
│  │          testcases / testruns / testresults /    │   │
│  │          issues / statistics                     │   │
│  ├──────────────────────────────────────────────────┤   │
│  │ Core: JWT(security.py) / RBAC(permissions.py)   │   │
│  ├──────────────────────────────────────────────────┤   │
│  │ Services: AI Generator / Email Notifications    │   │
│  ├──────────────────────────────────────────────────┤   │
│  │ DB Layer: SupabaseCollection (Firestore-like API)│   │
│  └──────────────────────────────────────────────────┘   │
└───────────┬────────────────────────┬────────────────────┘
            │ Supabase Client SDK    │ HTTP
            ▼                        ▼
┌──────────────────┐      ┌─────────────────────┐
│  Supabase (PG)   │      │  외부 API            │
│  PostgreSQL 15   │      │  - Brevo (이메일)    │
│  11개 테이블     │      │  - OpenRouter (AI)   │
└──────────────────┘      └─────────────────────┘
```

---

## 4. 주요 폴더/파일 역할 설명

### Backend

```
backend/
├── app/
│   ├── main.py                    # FastAPI 앱 초기화, CORS, Rate Limit, 라우터 등록
│   ├── api/v1/
│   │   ├── auth.py                # 로그인, 회원가입, 비밀번호 변경, 계정 잠금 처리
│   │   ├── projects.py            # 프로젝트 CRUD (admin 전용 쓰기)
│   │   ├── folders.py             # 폴더 계층 구조 CRUD
│   │   ├── testcases.py           # 테스트 케이스 CRUD + 버전 히스토리 + AI생성 + Excel
│   │   ├── testruns.py            # 테스트 런 생성, 테스트 케이스 할당, 상태 관리
│   │   ├── testresults.py         # 테스트 결과 기록 (passed/failed/blocked/skipped)
│   │   ├── issues.py              # 이슈 CRUD + 칸반 상태 전환 + 파일 첨부
│   │   ├── users.py               # 사용자 조회, 잠금 해제, 알림 설정
│   │   └── statistics.py          # 대시보드 통계, 추세 분석
│   ├── core/
│   │   ├── config.py              # 환경변수 로드, JWT 설정 (30분 만료, HS256)
│   │   ├── security.py            # JWT 생성/검증, pbkdf2_sha256 해싱, 현재 사용자 추출
│   │   └── permissions.py         # RBAC 체크 함수 (admin/resource owner 검증)
│   ├── db/
│   │   ├── supabase.py            # SupabaseCollection 클래스 - Firestore 스타일 CRUD API
│   │   └── firestore.py           # 레거시 (Firebase→Supabase 마이그레이션 잔재, 미사용)
│   ├── middleware/
│   │   └── security_headers.py    # X-Frame-Options, CSP, HSTS 등 보안 헤더
│   ├── schemas/
│   │   ├── user.py                # User 모델 + UserRole enum (admin/viewer)
│   │   ├── project.py             # Project 모델, 키 자동 생성 로직
│   │   ├── testcase.py            # TestCase + TestPriority + TestType enum
│   │   ├── testrun.py             # TestRun + TestRunStatus + TestResultStatus enum
│   │   ├── issue.py               # Issue + IssueStatus + IssuePriority + IssueType enum
│   │   ├── statistics.py          # 대시보드 응답 스키마
│   │   └── testcase_history.py    # 버전 히스토리 스키마
│   └── services/
│       ├── ai_testcase_generator.py  # PRD → OpenRouter API → 테스트 케이스 JSON
│       └── notifications.py          # Brevo API 이메일 발송 래퍼
├── create_admin.py                # 최초 admin 계정 생성 스크립트 (대화형)
├── requirements.txt               # 순수 Python 의존성 (Rust 컴파일 제외)
└── render.yaml                    # Render.com 배포 설정
```

### Frontend

```
frontend/src/
├── App.tsx                        # React Router 라우트 정의, ProtectedRoute 적용
├── main.tsx                       # React 앱 진입점
├── lib/
│   └── axios.ts                   # Axios 인스턴스 (JWT 자동 첨부, 401→로그인 리다이렉트)
├── contexts/
│   ├── AuthContext.tsx             # 전역 인증 상태 (user, token, login/logout)
│   └── ToastContext.tsx            # 전역 토스트 알림 시스템
├── services/
│   ├── folders.ts                 # 폴더 API 클라이언트
│   └── issues.ts                  # 이슈 API 클라이언트 + 파일 업로드
├── pages/
│   ├── Login.tsx                  # 로그인 폼
│   ├── Register.tsx               # 회원가입 폼
│   ├── ForgotCredentials.tsx      # 이메일 찾기 / 비밀번호 재설정
│   ├── DashboardEnhanced.tsx      # 메인 대시보드 (통계 카드, 추세, 최근 활동)
│   ├── Projects.tsx               # 프로젝트 목록
│   ├── ProjectDetail.tsx          # 프로젝트 상세 (수정/삭제, 통계)
│   ├── TestCases.tsx              # 테스트 케이스 목록 (폴더 트리, 필터, AI 생성)
│   ├── TestCaseDetail.tsx         # 테스트 케이스 상세 + 버전 히스토리
│   ├── TestRuns.tsx               # 테스트 런 목록 + 생성
│   ├── TestRunDetail.tsx          # 테스트 런 실행 화면 (결과 기록, PDF 내보내기)
│   ├── IssueTracker.tsx           # 이슈 목록/칸반 보드 + 파일 첨부
│   ├── IssueBoard.tsx             # (추정) 칸반 보드 전용 뷰
│   ├── MyAccount.tsx              # 내 계정 설정 + 알림 설정
│   └── Settings.tsx               # 시스템 설정 (admin 전용)
└── components/
    ├── Layout.tsx                 # 사이드바 네비게이션, 사용자 메뉴
    ├── ErrorModal.tsx             # 범용 에러 모달
    ├── ChangePasswordModal.tsx    # 비밀번호 변경 모달
    └── ResizablePanel.tsx         # 리사이즈 가능한 패널 컴포넌트
```

### Supabase 테이블 구조 (추정 - 코드 기반)

```
users                  # 사용자 계정 (역할, 잠금 상태)
projects               # 프로젝트
folders                # 폴더 계층 (parent_id로 트리 구조)
testcases              # 테스트 케이스
testcase_history       # 테스트 케이스 버전 히스토리
testruns               # 테스트 런
testrun_testcases      # 테스트 런 ↔ 테스트 케이스 연결 (Junction Table)
testresults            # 테스트 실행 결과
testresult_history     # 결과 변경 히스토리
issues                 # 이슈
issue_history          # 이슈 변경 히스토리
```

---

## 5. 핵심 비즈니스 로직 흐름

### 5-1. 사용자 인증 흐름

```
[로그인]
1. POST /api/v1/auth/login (email + password)
2. Supabase에서 이메일로 사용자 조회
3. pbkdf2_sha256으로 비밀번호 검증
4. 실패 횟수 확인 → 5회 초과 시 30분 계정 잠금
5. 성공 시 JWT 토큰 생성 (30분 만료, HS256)
6. 프론트엔드: localStorage에 토큰 저장
7. 이후 모든 요청: Authorization: Bearer {token} 헤더 포함

[보호된 라우트]
1. 프론트엔드: ProtectedRoute 컴포넌트가 토큰 존재 여부 확인
2. 백엔드: get_current_user_firestore() Dependency로 토큰 검증
3. 401 응답 시 Axios 인터셉터가 토큰 삭제 후 /login 리다이렉트
```

### 5-2. 테스트 케이스 생성 → 실행 → 이슈 흐름

```
Step 1: 프로젝트 생성
  - admin이 POST /api/v1/projects
  - 프로젝트 키 자동 생성 (e.g., "My Project" → "MP")

Step 2: 테스트 케이스 작성
  Option A: 수동 작성
    - admin이 POST /api/v1/testcases (title, steps, expected_result, priority 등)
  Option B: AI 생성
    - admin이 PRD 텍스트 입력
    - POST /api/v1/testcases/generate-ai
    - 백엔드 → OpenRouter API (gpt-oss-120b) 호출
    - JSON 배열로 테스트 케이스 반환
    - 사용자 검토 후 일괄 가져오기
  Option C: Excel 가져오기
    - POST /api/v1/testcases/import (XLSX 파일)

Step 3: 테스트 런 생성
  - admin이 POST /api/v1/testruns (name, project_id, environment 등)
  - 테스트 케이스 선택 → testrun_testcases 테이블에 연결
  - 담당자 지정 → 이메일 알림 발송 (Brevo API)

Step 4: 테스트 실행
  - 담당자가 TestRunDetail 페이지 접속
  - 각 테스트 케이스별 결과 기록: PUT /api/v1/testresults/{id}
  - 상태: untested / passed / failed / blocked / skipped
  - actual_result, comment 입력

Step 5: 이슈 생성 (실패 케이스)
  - 실패 케이스에서 "Create Issue" 버튼
  - POST /api/v1/issues (testcase_id, testrun_id 연결)
  - 스크린샷 첨부: POST /api/v1/issues/{id}/attach (multipart)
  - 파일은 Supabase Storage에 저장

Step 6: 이슈 추적
  - IssueTracker 페이지에서 칸반 보드 뷰
  - 상태 드래그: todo → in_progress → in_review → done
  - 상태 변경 시 담당자에게 이메일 알림

Step 7: 통계 확인
  - GET /api/v1/statistics/dashboard
  - 합격률, 우선순위 분포, 추세 그래프 대시보드 표시
```

### 5-3. 권한 체크 흐름

```
모든 쓰기 요청:
  1. JWT 토큰에서 user 정보 추출
  2. user.role == 'admin' 여부 확인
  3. viewer이면 403 Forbidden 반환
  4. 프론트엔드도 role 확인 후 버튼 렌더링 여부 결정
```

---

## 6. 사용된 기술 스택

### Backend

| 분류 | 기술 | 버전 |
|------|------|------|
| 언어 | Python | 3.13 |
| 웹 프레임워크 | FastAPI | 0.95.2 |
| ASGI 서버 | Uvicorn | 0.22.0 |
| 데이터 검증 | Pydantic | 1.10.18 (v1, not v2) |
| 데이터베이스 | Supabase (PostgreSQL 15) | 2.10.0 |
| 인증 | python-jose (JWT, HS256) | 3.3.0 |
| 비밀번호 해싱 | passlib (pbkdf2_sha256) | 1.7.4 |
| 레이트 리밋 | slowapi | 0.1.9 |
| 이메일 | Brevo(SendinBlue) SDK | 7.6.0 |
| AI API | OpenRouter (HTTP) | - |
| Excel | openpyxl | 3.1.5 |
| 환경변수 | python-dotenv | 1.0.0 |

### Frontend

| 분류 | 기술 | 버전 |
|------|------|------|
| 언어 | TypeScript | 5.3.3 |
| UI 프레임워크 | React | 18.2.0 |
| 라우팅 | React Router | 6.20.0 |
| 서버 상태 | React Query | 3.39.3 |
| HTTP 클라이언트 | Axios | 1.6.2 |
| CSS | Tailwind CSS | 4.1.14 |
| 아이콘 | Lucide React | 0.544.0 |
| PDF 생성 | jsPDF + html2canvas | 3.0.3 / 1.4.1 |
| Excel 처리 | xlsx | 0.18.5 |
| 빌드 도구 | Vite | - |

### Infrastructure

| 분류 | 서비스 |
|------|--------|
| Backend 호스팅 | Render.com (Free Tier) |
| Frontend 호스팅 | Firebase Hosting (Free Tier) |
| 데이터베이스 | Supabase (PostgreSQL, Free Tier) |
| 파일 스토리지 | Supabase Storage |
| 이메일 서비스 | Brevo (SendinBlue) |
| AI 추론 | OpenRouter API |

---

## 7. 코드 품질 평가

### 좋은 점

**아키텍처 설계**
- FastAPI의 Dependency Injection을 적극 활용한 인증/권한 분리
- Pydantic 스키마로 입출력 검증 일관성 확보
- `SupabaseCollection` 추상화 클래스로 DB 레이어 분리 (Firestore → Supabase 마이그레이션 이력 반영)

**보안**
- 계정 잠금 (5회 실패 → 30분) 구현
- 보안 헤더 미들웨어 (CSP, HSTS, X-Frame-Options 등) 적용
- Rate Limiting 전역 + 엔드포인트별 세분화
- CORS 화이트리스트 운영

**운영성**
- Render.com `render.yaml`로 IaC(Infrastructure as Code) 관리
- 순수 Python 의존성 유지 (Rust 컴파일 패키지 제외) → 배포 안정성
- React Query로 API 캐싱 및 낙관적 업데이트 패턴 적용

**기능 완성도**
- AI 테스트 케이스 자동 생성 기능 (차별화 포인트)
- 이슈 변경 히스토리 추적 구현
- 테스트 케이스 버전 관리 구현

---

### 개선점

**1. 역할 체계의 단순화**
- `backend/app/schemas/user.py`에 UserRole이 `admin / viewer` 2단계만 존재
- `CLAUDE.md`에는 `qa_manager / qa_engineer / developer / viewer` 5단계가 문서화되어 있으나 **실제 코드에서 미구현** (추정: Phase 3 계획)
- 현재 권한 체계가 너무 단순해 실제 QA 팀 운영에 제약 발생 가능

**2. 레거시 파일 잔존**
- `backend/app/db/firestore.py` - Firebase에서 Supabase로 마이그레이션 이후 미사용 파일이 그대로 남아 있음
- `CLAUDE.md`의 "레거시 Firestore helper (deprecated)" 표기로 확인

**3. 인증 시스템 불완전**
- 비밀번호 찾기가 임시 비밀번호를 **API 응답으로 직접 반환** (이메일 발송 없음)
- CLAUDE.md 자체에서 "not production-ready"로 인정
- JWT 리프레시 토큰 미구현 → 30분마다 재로그인 필요

**4. 에러 처리 불균일**
- 일부 엔드포인트는 상세한 에러 메시지, 일부는 단순 500 응답 (추정)
- 프론트엔드 Axios 인터셉터가 모든 에러를 일괄 처리 → 세분화된 사용자 피드백 부족

**5. 테스트 코드 부재**
- `backend/` 전체에 테스트 파일 없음 (Unit Test, Integration Test 미확인)
- 배포 전 자동 검증 파이프라인 부재

**6. 타입 안전성**
- 프론트엔드 `services/` 폴더에 `folders.ts`, `issues.ts`만 존재
- 나머지 API 호출은 페이지 컴포넌트 내부에서 직접 Axios 호출 (추정) → 타입 중앙 관리 부재

**7. 파일 스토리지 내구성**
- 이슈 첨부 파일이 Supabase Storage에 저장되나, Free Tier 제약으로 서버 재시작 시 소멸 가능성 존재 (CLAUDE.md에서 인정)

---

## 8. 리팩토링 제안

### 우선순위 HIGH

**① 역할 체계 완성**
```python
# backend/app/schemas/user.py
class UserRole(str, Enum):
    admin = "admin"
    qa_manager = "qa_manager"    # 추가 필요
    qa_engineer = "qa_engineer"  # 추가 필요
    developer = "developer"      # 추가 필요
    viewer = "viewer"
```
- `permissions.py`에 역할별 세분화된 권한 체크 함수 추가
- 프로젝트 단위 멤버십 테이블 추가 (현재는 전체 공개 구조)

**② JWT 리프레시 토큰 구현**
```
현재: Access Token 1개 (30분 만료) → 만료 시 재로그인
개선: Access Token (15분) + Refresh Token (7일) 구조
     → 자동 갱신으로 UX 개선
```

**③ 레거시 파일 정리**
```bash
# 삭제
backend/app/db/firestore.py
# CLAUDE.md의 firestore 참조 내용 업데이트
```

---

### 우선순위 MEDIUM

**④ 서비스 레이어 분리 (백엔드)**
```
현재: 라우터(API 엔드포인트) → DB 직접 호출
개선: Router → Service → Repository 3계층 구조

backend/app/
├── api/v1/testcases.py      # HTTP 처리만
├── services/testcase_service.py  # 비즈니스 로직
└── repositories/testcase_repo.py # DB 쿼리
```

**⑤ 프론트엔드 API 서비스 중앙화**
```typescript
// 현재: 각 페이지에서 직접 axios 호출 (추정)
// 개선: services/ 폴더에 모든 API 클라이언트 통합

frontend/src/services/
├── auth.ts
├── projects.ts
├── testcases.ts
├── testruns.ts
├── testresults.ts
├── issues.ts      ← 이미 존재
├── folders.ts     ← 이미 존재
└── statistics.ts
```

**⑥ 비밀번호 재설정 이메일 구현**
```
현재: 임시 비밀번호를 API 응답으로 반환
개선: 이미 Brevo SDK가 도입되어 있으므로
     notifications.py에 send_password_reset_email() 추가
     → 보안 토큰 포함 재설정 링크 이메일 발송
```

---

### 우선순위 LOW

**⑦ 백엔드 테스트 추가**
```python
# tests/
├── test_auth.py         # 로그인, 계정 잠금 테스트
├── test_testcases.py    # CRUD + 권한 테스트
├── test_permissions.py  # RBAC 테스트
└── conftest.py          # Supabase 테스트 DB fixture
```

**⑧ Pydantic v2 마이그레이션**
```python
# 현재: Pydantic 1.10.18 (.dict() 사용)
# 개선: Pydantic 2.x (.model_dump() 사용)
# 주의: 전체 스키마 파일 일괄 수정 필요
```

**⑨ 환경별 설정 분리**
```python
# 현재: config.py 단일 파일
# 개선:
class DevelopmentSettings(Settings):
    debug: bool = True

class ProductionSettings(Settings):
    debug: bool = False
    # 추가 보안 설정
```

---

*이 문서는 실제 코드베이스 정적 분석 기반으로 작성되었습니다. "추정"으로 표기된 항목은 파일 미확인 또는 코드와 문서 불일치 항목입니다.*
