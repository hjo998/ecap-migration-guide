# ECAP Migration Guide

> BESS Sizing Tool Phase A 마이그레이션 사례를 기반으로 정리한 ECAP 플랫폼 기술스택 및 마이그레이션 가이드.
> 다른 개발 프로젝트가 ECAP에 올릴 때 참고용.

**기준 프로젝트**: [01_BESS_SizingTool](https://github.com/hjo998/01_BESS_SizingTool)
**Phase A 완료일**: 2026-04-16
**작성일**: 2026-04-26

---

## 1. ECAP 플랫폼 개요

ECAP은 LG Energy Solution 내부 엔터프라이즈 애플리케이션 플랫폼으로, 개별 도구들을 통합 인증/권한/UI 테마 아래 하나의 플랫폼으로 운영하는 것을 목표로 한다.

**ECAP이 제공하는 것**:
- 통합 인증 (SSO/OAuth/LDAP 등)
- 공통 UI 테마 (MUI 기반 디자인 토큰)
- 권한 모델 (fine-grained RBAC)
- 배포 파이프라인 (Docker 기반)

---

## 2. ECAP 기술스택 요약

| 영역 | ECAP 기준 스택 | 비고 |
|------|---------------|------|
| **Frontend** | React 18+ / TypeScript / MUI (Material-UI) | ECAP 공통 테마 적용 필수 |
| **상태관리** | Zustand 또는 Jotai | |
| **API 통신** | TanStack Query | |
| **차트** | Recharts | |
| **폼 관리** | react-hook-form + Zod | |
| **Backend** | Python (Flask or FastAPI) | FastAPI 권장 (async, 타입) |
| **ORM** | SQLAlchemy Core + Alembic | raw SQL 지양 |
| **API 스키마** | Pydantic v2 + OpenAPI/Swagger | |
| **인증** | ECAP 플랫폼 토큰 (JWT/Session) | 자체 로그인 구현 X |
| **권한** | ECAP 권한 모델 연동 | 단순 admin/user 넘어서는 구조 |
| **DB** | SQLite (소규모) / PostgreSQL (확장 시) | |
| **배포** | Docker + docker-compose | ECAP CI/CD 파이프라인 연동 |
| **모니터링** | Sentry + 구조화 JSON 로깅 | |

---

## 3. 마이그레이션 단계 (Phase 모델)

BESS Sizing Tool 사례에서 도출한 단계별 접근법.

### Phase A: 엔진 추출 (서버 배포 우선)

> 기능 변경 없이 서버 배포만 우선 진행

- [ ] 핵심 비즈니스 로직을 프레임워크(Flask 등)에서 분리
- [ ] 순수 Python 함수로 추출 (`run_xxx(body: dict) -> dict`)
- [ ] 스레드 안전성 확보 (`dataclasses.replace()` 등 불변 패턴)
- [ ] null/에러 핸들링 버그 수정
- [ ] 하드코딩 제거 → 데이터 파일 참조
- [ ] `__version__` 추가 (버전 핀닝)

**산출물**: 프레임워크 의존성 없는 독립 계산/비즈니스 엔진

### Phase B: ECAP 인증 연동

- [ ] 자체 로그인/회원가입 제거
- [ ] ECAP 토큰 검증 미들웨어 추가
- [ ] `@login_required`, `@admin_required` → ECAP 인증 데코레이터로 교체
- [ ] `/auth/me` → ECAP 유저 컨텍스트 반환
- [ ] 환경변수: `ECAP_AUTH_URL`, `ECAP_PERMISSION_API`

### Phase C: 데이터/API 정비

- [ ] raw SQL → SQLAlchemy ORM 전환
- [ ] Alembic으로 DB 마이그레이션 관리
- [ ] Pydantic v2 request/response 모델 정의
- [ ] OpenAPI 문서 자동 생성

### Phase D: 프론트엔드 현대화

- [ ] Jinja2/Vanilla JS → React 18 + TypeScript
- [ ] MUI 컴포넌트 + **ECAP 공통 테마 토큰** 적용
- [ ] 점진적 전환: Jinja2 라우트 유지하면서 React SPA 병행 가능
- [ ] 기존 계산 결과와 동일한지 교차검증 필수

### Phase E: 운영 품질

- [ ] Sentry 연동
- [ ] 구조화 JSON 로깅 (`X-Request-ID` 추적)
- [ ] 비동기 작업 큐 (Celery + Redis, 필요 시)
- [ ] ECAP 권한 모델과 서비스 경계 정렬

---

## 4. 마이그레이션 체크리스트 (공통)

어떤 프로젝트든 ECAP에 올리기 전 확인할 항목.

### 필수 (Phase A 전)

| 항목 | 설명 |
|------|------|
| 엔진 분리 | 비즈니스 로직이 웹 프레임워크와 독립적으로 호출 가능한가? |
| 하드코딩 제거 | 설정값이 코드에 박혀있지 않고 환경변수/데이터 파일로 분리되었는가? |
| SECRET_KEY | 하드코딩 → 환경변수 (`FLASK_SECRET_KEY` 등) |
| 스레드 안전성 | 상태 변이(mutation) 없이 동시 호출 가능한가? |
| 테스트 기준값 | 마이그레이션 전후 결과 비교를 위한 테스트 케이스가 있는가? |
| 구조화 로깅 | JSON 포맷 로그 출력이 가능한가? |

### 필수 (ECAP 연동 시)

| 항목 | 설명 |
|------|------|
| 자체 인증 제거 | 로컬 login/register 엔드포인트 비활성화 |
| ECAP 인증 미들웨어 | 토큰 검증 로직 추가 |
| 권한 매핑 | 기존 role → ECAP 권한 모델로 매핑 |
| UI 테마 교체 | 커스텀 CSS → ECAP MUI 테마 토큰 |
| 환경변수 정리 | ECAP 관련 env vars 문서화 |

---

## 5. 환경변수 목록

| 변수명 | 용도 | Phase |
|--------|------|-------|
| `FLASK_SECRET_KEY` | Flask 세션 암호화 | A |
| `FLASK_ENV` | production / development | A |
| `ECAP_AUTH_URL` | ECAP OAuth/OIDC 엔드포인트 | B |
| `ECAP_PERMISSION_API` | ECAP 권한 검증 API | B |
| `ECAP_THEME_ENDPOINT` | ECAP 테마/브랜딩 토큰 | D |
| `SENTRY_DSN` | 에러 트래킹 | E |
| `CELERY_BROKER_URL` | 비동기 작업 큐 (필요 시) | E |

---

## 6. 디렉토리 구조 권장안

```
project-root/
├── backend/
│   ├── app/               # 웹 프레임워크 레이어 (Flask/FastAPI)
│   │   ├── main.py        # App factory
│   │   ├── routes.py      # API 엔드포인트 (thin wrapper)
│   │   ├── auth.py        # → Phase B에서 ECAP으로 교체
│   │   ├── decorators.py  # @login_required 등
│   │   └── models.py      # DB 모델 (→ SQLAlchemy)
│   ├── calculators/       # 순수 비즈니스 로직 (프레임워크 무관)
│   │   ├── engine.py      # 진입점: run_xxx(body) -> dict
│   │   └── ...            # 개별 계산 모듈
│   └── data/              # 정적 데이터 (JSON, CSV 등)
├── frontend/
│   ├── src/               # React (Phase D)
│   └── templates/         # Jinja2 (Phase A~C 유지)
├── tests/
├── docs/
│   └── FUTURE_IMPROVEMENTS.md
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 7. BESS Sizing Tool Phase A 요약 (실제 사례)

**커밋**: `0b3af18` (2026-04-16), PR #1 `feat/ecap-migration-phase-a`

| 지표 | 값 |
|------|-----|
| 변경 파일 | 7개 |
| 추가/삭제 | +758 / -516 lines |
| 엔진 추출 | `routes.py` 1400줄 → 900줄 (engine.py 541줄 신규) |
| 버그 수정 | 3건 (null 크래시, 하드코딩, 스레드 안전성) |
| 버전 | 2.0.0 |

**핵심 판단**: 기능 변경 없이 서버 배포를 우선하고, 인증/UI/ORM은 이후 Phase에서 점진적으로 전환.

---

## 8. 주의사항

- **교차검증 필수**: 마이그레이션 전후 계산 결과가 동일한지 테스트 케이스로 확인 (±0.1% 허용)
- **점진적 전환**: Big Bang 전환 금지. Phase별로 하나씩 교체
- **자체 인증 공존 기간**: ECAP 인증 전환 시 기존 인증과 병행 운영 기간 필요할 수 있음
- **데이터 품질**: 엔진 추출 전에 입력 데이터(JSON 등) 정합성 먼저 확인

---

*이 문서는 BESS Sizing Tool ECAP 마이그레이션 경험을 기반으로 작성되었으며, ECAP 플랫폼 공식 스펙이 확정되면 업데이트 필요.*
