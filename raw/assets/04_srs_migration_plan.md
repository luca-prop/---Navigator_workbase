# SRS-002 기술 스택 마이그레이션 Plan

**Plan ID**: PLAN-SRS-002-MIGRATION  
**대상 문서**: SRS-002_v1.0.md  
**마이그레이션 방향**: MSA-like 아키텍처 → Next.js 풀스택 모노리스  
**작성일**: 2026-04-18  

---

## 1. 마이그레이션 개요

### 1.1 목적

현재 SRS-002는 **프론트엔드 SPA + API Gateway + 4개 백엔드 서비스(MSA-like)** 구조를 전제로 작성되어 있다.
이를 아래 기술 제약 사항(C-TEC-001~007)에 부합하는 **Next.js 풀스택 모노리스** 구조로 전환하며,
MVP 기능의 핵심 사용자 경험이 훼손되지 않음을 검증한다.

### 1.2 Target Tech Stack (C-TEC-001~007)

| ID | 제약 사항 | 카테고리 |
|---|---|---|
| C-TEC-001 | 모든 서비스는 **Next.js (App Router)** 기반 단일 풀스택 프레임워크로 구현. 프론트엔드/백엔드 비분리 | 시스템 내부 |
| C-TEC-002 | 서버 로직은 **Server Actions 또는 Route Handlers**로 구현. 별도 백엔드 서버 없음 | 시스템 내부 |
| C-TEC-003 | DB는 **Prisma + SQLite**(로컬 개발) / **Supabase(PostgreSQL)**(배포). 인프라 설정 최소화 | 시스템 내부 |
| C-TEC-004 | UI는 **Tailwind CSS + shadcn/ui** 사용. AI 코드 생성 일관성 강제 | 시스템 내부 |
| C-TEC-005 | LLM 오케스트레이션은 **Vercel AI SDK**로 Next.js 내부에서 직접 구현. Python 서버 없음 | 시스템 외부 |
| C-TEC-006 | LLM 호출은 **Google Gemini API** 기본. 환경 변수로 모델 교체 가능 | 시스템 외부 |
| C-TEC-007 | 배포/인프라는 **Vercel 단일 플랫폼**. Git Push 자동 배포, CI/CD 별도 설정 없음 | 시스템 외부 |

### 1.3 아키텍처 전환 Before / After

```
[BEFORE: MSA-like]                          [AFTER: Next.js Monolith]
                                            
B2C SPA ──┐                                 ┌─ / (B2C Routes) ──────────┐
B2B App ──┼→ API Gateway → RF Service       │  /b2b (B2B Routes)        │
Admin  ───┘              → CMP Service      │  /admin (Admin Routes)    │
                         → LST Service      │  /api/v1/* (Route Handlers)│
                         → Batch Collector   │  Server Actions           │
                         │                  │  Prisma ORM               │
                    PostgreSQL + Redis       └──────────┬───────────────┘
                                                        │
                                              Supabase (PostgreSQL)
                                              Vercel KV (Cache)
                                              Vercel Cron (Batch)
```

---

## 2. SRS 섹션별 변경 계획

### Phase 1: 기반 구조 (Constraints, Context, Interfaces)

#### Task 1-1: §1.2.3 Constraints 갱신

| 변경 유형 | 상세 |
|---|---|
| **수정** | CON-01 "백엔드(Server-side) 처리" → "Next.js Server Actions 처리" |
| **수정** | CON-04 "일배치(Daily Batch) 수집" → "Vercel Cron Jobs 기반 일배치 수집" |
| **추가** | C-TEC-001~007 전체를 CON-06~CON-12로 편입 |
| **예상 라인 수** | +20줄 |

#### Task 1-2: §3.1 External Systems 갱신

| 현재 (Before) | 변경 (After) | 사유 |
|---|---|---|
| EXT-04 Datadog | **Vercel Analytics + Vercel Logs** | C-TEC-007 Vercel 단일화 + 무료 Tier |
| EXT-05 PagerDuty | **Slack Webhook 직접 연동** (단독) | MVP 비용 절감, PagerDuty 제거 |
| *(신규)* | **EXT-07 Google Gemini API** | C-TEC-006 |
| *(신규)* | **EXT-08 Vercel KV (Upstash Redis)** | Fallback Cache 대체 |
| 우회 전략 컬럼 | Vercel 플랫폼 기준으로 재기술 | - |
| **예상 라인 수** | ±15줄 |

#### Task 1-3: §3.2 Client Applications 재구성

| 현재 (Before) | 변경 (After) |
|---|---|
| CLI-01: B2C 웹/모바일 앱 (별도) | **단일 Next.js 앱 `/(b2c)` Route Group** |
| CLI-02: B2B 태블릿 브리핑 모드 (별도) | **동일 앱 `/(b2b)` Route Group** — 반응형 UI, RBAC 미들웨어 |
| CLI-03: Admin 패널 (별도) | **동일 앱 `/(admin)` Route Group** — 미들웨어 역할 검사 |
| **예상 라인 수** | ±5줄 |

#### Task 1-4: §3.3 API Overview 재기술

API URL 패턴(`/api/v1/...`)은 유지. 구현 방식만 명시 변경.

| 현재 | 변경 |
|---|---|
| "Internal Inbound" REST API | "Next.js Route Handler (`app/api/v1/.../route.ts`)" 또는 "Server Action" |
| 방향(Direction) 컬럼 | "구현 방식" 컬럼으로 교체: `Route Handler` / `Server Action` |
| **예상 라인 수** | ±10줄 |

> **판단 기준**: 외부에서 호출할 수 있어야 하는 API(배치, Webhook 등)는 Route Handler, 폼 제출/내부 로직은 Server Action.

| API | 구현 방식 | 사유 |
|---|---|---|
| API-01 `/api/v1/reverse-filter` | **Server Action** | 내부 폼 제출 → 서버 로직 |
| API-02 `/api/v1/b2b/listing` | **Route Handler** | B2B 파트너 외부 연동 가능성 대비 |
| API-03 `/api/v1/comparison/dashboard` | **Server Action** | 내부 페이지 전환 로직 |
| API-04 `/api/v1/comparison/report` | **Server Action** | 내부 리포트 생성 |
| API-05 `/api/v1/zones` | **Route Handler** | 범용 조회 API |
| API-06 `/api/v1/listings` | **Route Handler** | 범용 조회 API |
| API-07 `/api/v1/admin/ltv-policy` | **Server Action** | Admin 내부 폼 제출 |
| API-08 `/api/v1/lead/alert-subscription` | **Server Action** | 내부 구독 등록 |
| API-09 국토부 API | **Vercel Cron → Route Handler** | 배치 수집 트리거 |
| API-10 지자체 크롤러 | **Vercel Cron → Route Handler** | 배치 수집 트리거 |

---

### Phase 2: 다이어그램 재작성

#### Task 2-1: §3.4 Component Diagram 전면 재작성

**변경 전 참여자**: B2C SPA, B2B Tablet, Admin Panel, API Gateway, Reverse Filter Service, Comparison Service, Listing Service, Batch Collector, PostgreSQL, Redis, External Systems (6종)

**변경 후 참여자**:

```
Next.js App (단일)
├── /(b2c) — Route Group: B2C 사용자 UI
├── /(b2b) — Route Group: B2B 중개사 UI  
├── /(admin) — Route Group: Admin UI
├── /api/v1/* — Route Handlers
├── Server Actions (reverse-filter, comparison, listing, admin)
├── Prisma ORM Layer
├── Middleware (Auth + RBAC)
└── Vercel Cron (batch triggers)

Supabase PostgreSQL (Primary DB)
Vercel KV / Upstash Redis (Cache + Fallback)
External: 국토부 API, 지자체 크롤러, Amplitude, Gemini API, Slack
```

| 예상 작업량 | 기존 Mermaid C4 다이어그램 전면 재작성 (~40줄) |

#### Task 2-2: §3.6 핵심 Sequence Diagrams (3건) 재작성

3개 핵심 시퀀스의 **참여자(participant)** 구조가 전면 변경됨.

**변경 전** (공통 패턴):
```
User → Frontend → API Gateway → Auth → Backend Service → Engine → DB
```

**변경 후** (공통 패턴):
```
User → Client Component → Server Action → Prisma → Supabase
```

| 시퀀스 | 변경 전 참여자 수 | 변경 후 참여자 수 | 핵심 변경 |
|---|---|---|---|
| 3.6.1 역방향 필터 | 6 | 4 | API Gateway 제거, Engine을 Server Action 내부 로직화 |
| 3.6.2 1:1 대조 | 7 | 5 | LTV Calculator, Curated DB → Prisma 쿼리로 통합 |
| 3.6.3 B2B Verified | 6 | 4 | Auth Service → Next.js Middleware + Supabase Auth |

| 예상 작업량 | 각 20~30줄 × 3건 = ~80줄 재작성 |

#### Task 2-3: §6.3 상세 Sequence Diagrams (4건) 재작성

| 시퀀스 | 변경 전 참여자 수 | 변경 후 참여자 수 |
|---|---|---|
| 6.3.1 역방향 필터 상세 | 11 | 6 |
| 6.3.2 1:1 대조 상세 | 9 | 6 |
| 6.3.3 B2B Verified 상세 | 9 | 5 |
| 6.3.4 배치 수집 | 8 | 5 (Vercel Cron → Route Handler → Prisma → External) |

| 예상 작업량 | 각 30~50줄 × 4건 = ~160줄 재작성 |

#### Task 2-4: §6.9 Class Diagram 재작성

| 변경 전 | 변경 후 |
|---|---|
| `ReverseFilterEngine` (독립 서비스 클래스) | `reverseFilter` Server Action 모듈 (`app/actions/reverse-filter.ts`) |
| `ComparisonService` (독립 서비스 클래스) | `comparison` Server Action 모듈 (`app/actions/comparison.ts`) |
| `ListingService` (독립 서비스 클래스) | `listing` Server Action + Route Handler (`app/actions/listing.ts`, `app/api/v1/listings/route.ts`) |
| `BatchCollector` (독립 서비스 클래스) | `batch` Cron Route Handler (`app/api/cron/batch/route.ts`) |
| `AuthService` (독립 서비스 클래스) | Next.js Middleware + Supabase Auth helpers |
| `CacheManager` (Redis 전용) | Vercel KV wrapper 유틸 (`lib/cache.ts`) |
| `LTVPolicyStore` | Prisma 쿼리 유틸 (`lib/ltv-policy.ts`) |

| 예상 작업량 | ~60줄 재작성 |

---

### Phase 3: 비기능 요구사항 및 인프라

#### Task 3-1: §4.2 Non-Functional Requirements 갱신

| Req ID | 현재 | 변경 |
|---|---|---|
| REQ-NF-001 | "VU 1,000 / TPS 500 환경에서 p95 ≤ 1.5초" | 유지. 단, **Vercel Serverless Cold Start 대응 방안** 비고 추가 |
| REQ-NF-007 | "캐시(Cached) 백업 데이터 제공" | "**Vercel KV(Upstash Redis) 캐시** 백업 데이터 제공" |
| REQ-NF-011 | "WAF 크롤링 봇 차단" | "**Vercel Firewall + Cloudflare** 크롤링 봇 차단" (Vercel Pro에 WAF 내장) |
| REQ-NF-014 | "Datadog → Slack #dev-alert" | "**Vercel Logs + Slack Webhook** → #dev-alert" |
| REQ-NF-015 | "PagerDuty Critical 알림" | "**Slack Webhook** Critical 알림 (MVP 단계 PagerDuty 미사용)" |
| REQ-NF-018 | "일 1회 배치 수집" | "**Vercel Cron Jobs** 기반 일 1회 배치 수집" |
| REQ-NF-026 | MVP 월 비용 0~10만 원 | 유지. §6.10 인프라 비용 테이블과 정합성 갱신 |

| 예상 라인 수 | ±15줄 |

#### Task 3-2: §5 Traceability Matrix 보완

- REQ-NF-026~028 이미 추가됨. 추가 변경 없음.

#### Task 3-3: §6.5 System Modes 재기술

| 현재 | 변경 |
|---|---|
| MODE-01~04: "역할(RBAC)에 의해 분리, 동일 인프라 위에서 뷰와 접근 권한 전환" | "**동일 Next.js 앱 내 Route Group + Middleware RBAC**로 분리. `/(b2c)`, `/(b2b)`, `/(admin)` 경로 기반 자동 전환" |
| 상태 전이 다이어그램 | 참여자명만 갱신 (내용 동일) |

| 예상 라인 수 | ±10줄 |

#### Task 3-4: §6.10 MVP Infra Cost 전면 재작성

| 구성 요소 | 변경 전 | 변경 후 | 월 비용 |
|---|---|---|---|
| Backend API | Render Free / Railway Free | **Vercel Hobby** (무료, Git Push 배포) | ₩0 |
| Primary DB | Supabase Free / Neon Free | **Supabase Free** (500MB, Prisma 연동) | ₩0 |
| Cache | Upstash Redis Free | **Vercel KV Free** (256MB, 3,000 req/day) | ₩0 |
| Batch | GitHub Actions / Vercel Cron | **Vercel Cron** (Hobby: 1/day, Pro: unlimited) | ₩0 |
| Frontend | Vercel / Netlify Free | **Vercel Hobby** (동일 앱, SSR/RSC) | ₩0 |
| Analytics | Amplitude Free | **Amplitude Free** (유지) | ₩0 |
| Monitoring | Datadog Free | **Vercel Analytics** (무료) + Vercel Logs | ₩0 |
| Alert | Slack Webhook | **Slack Webhook** (유지) | ₩0 |
| WAF/Security | Cloudflare Free | **Vercel Firewall** (기본 보호) + Cloudflare | ₩0 |
| TLS | Cloudflare / Let's Encrypt | **Vercel 자동 HTTPS** | ₩0 |
| LLM (Phase 2) | *(없음)* | **Google Gemini API Free Tier** (60 req/min) | ₩0 |
| **합계** | | | **₩0 / 월** |

> 비용 열화 시나리오: Vercel Pro($20/월 ≈ ₩29,000) 전환 시에도 **10만 원 이내** 충족.

| 예상 작업량 | 전면 재작성 ~50줄 |

---

## 3. MVP 핵심 사용자 경험 훼손 여부 검토

### 3.1 검토 방법론

PRD §3에 정의된 **3개 핵심 User Story**(기능①④, 기능②, 기능③)의 사용자 여정(User Journey)을 단계별로 추적하여, 기술 스택 전환이 각 터치포인트의 체감 경험에 미치는 영향을 평가한다.

평가 기준:
- ✅ **동등 이상**: 기존 대비 동일하거나 개선됨
- ⚠️ **조건부 동등**: 대응 방안 적용 시 동등
- ❌ **훼손**: 경험 열화 발생

---

### 3.2 User Story ①④: 역방향 필터링 (김민수 — 스마트 비기너 탐색형)

> "내 가용 현금만 입력하면 진입 가능 구역을 즉시 역산해 주기를"

| # | 사용자 행동 | 체감 경험 | Before (MSA) | After (Next.js) | 판정 |
|---|---|---|---|---|---|
| 1 | 앱 접속 | 랜딩 로딩 속도 | SPA CSR → 번들 로드 후 렌더링 | **RSC SSR → 서버에서 HTML 즉시 반환** | ✅ **개선** — 초기 렌더링 속도 향상 (FCP, LCP 개선) |
| 2 | 가용 현금 입력 | 입력 반응성 | Client-side 즉시 반응 | **Client Component — 동일** | ✅ 동등 |
| 3 | 검색 실행 | 결과 반환 속도 | FE → GW → RF Service → DB (네트워크 4홉) | **Client → Server Action → Prisma (네트워크 1홉)** | ✅ **개선** — 네트워크 홉 감소, 게이트웨이 오버헤드 제거 |
| 4 | 결과 리스트 렌더링 | 리스트 표시 속도 | API 응답 후 클라이언트 렌더링 | **Server Action 이후 revalidatePath, 또는 Streaming 렌더링** | ✅ 동등~개선 |
| 5 | 0건 시 Lead Gen | 안내 메시지 + 버튼 | 클라이언트 조건부 렌더링 | **동일 (Client Component 로직)** | ✅ 동등 |
| 6 | Fallback 상태 | 캐시 데이터 표시 | Redis Cache 조회 | **Vercel KV 조회 (동일 인터페이스)** | ⚠️ 조건부 — Vercel KV 도입 시 동등 |
| 7 | 면책 조항 | 고정 노출 | 컴포넌트 하단 고정 | **Layout Component 고정 (동일)** | ✅ 동등 |

**Story ①④ 종합 판정**: ✅ **동등 이상** (4개 동등, 2개 개선, 1개 조건부)

> **핵심 UX 메트릭**: "가용 현금 입력 → 결과 확인"까지의 **Task Time**은 네트워크 홉 감소(4→1)로 오히려 **단축** 예상.

---

### 3.3 User Story ②: 1:1 대조 대시보드 (정아름 — 비교형)

> "내 가용 자본으로 살 수 있는 최선의 기축 아파트와 재개발 구역을 비교하기를"

| # | 사용자 행동 | 체감 경험 | Before (MSA) | After (Next.js) | 판정 |
|---|---|---|---|---|---|
| 1 | 구역 선택 → 대시보드 진입 | 페이지 전환 속도 | SPA 라우팅 + API 호출 | **Next.js App Router — Parallel Routes, Loading UI** | ✅ **개선** — 로딩 스켈레톤 즉시 표시, 점진적 데이터 로드 |
| 2 | 기축 아파트 3개 매칭 | 매칭 정확성 | CMP Service → Curated DB 쿼리 | **Server Action → Prisma 쿼리 (동일 로직)** | ✅ 동등 |
| 3 | 미래 가치 산정 (2km) | Geo 쿼리 정확성 | Backend → Bluechip DB 쿼리 | **Prisma + Supabase PostGIS Extension** | ⚠️ 조건부 — PostGIS 활성화 필요 (Supabase 무료 지원) |
| 4 | 회복률(%) 표시 | 데이터 정확성 | 백엔드 계산 후 전달 | **Server Action 내 계산 (동일 알고리즘)** | ✅ 동등 |
| 5 | 비교군 커스텀 편집 | 편집 UX | 모달 → API 재호출 | **shadcn/ui Dialog → Server Action revalidation** | ✅ 동등 |
| 6 | 리포트 생성 (0.5초) | 렌더링 속도 | API → Report Generator → 응답 | **Server Action → RSC Streaming 렌더링** | ✅ **개선** — 스트리밍으로 점진적 표시 가능 |
| 7 | 예산 슬라이더 (미달 시) | 인터랙션 반응성 | 클라이언트 슬라이더 | **shadcn/ui Slider (Client Component)** | ✅ 동등 |

**Story ② 종합 판정**: ✅ **동등 이상** (4개 동등, 2개 개선, 1개 조건부)

> **핵심 UX 메트릭**: 대시보드 **체류 시간 3분 이상** (REQ-NF-024) 목표에 영향 없음. 오히려 스트리밍 렌더링으로 "리포트 생성" 체감 속도 개선.

---

### 3.4 User Story ③: B2B Verified 매물 (이지혜/박성호 — 신뢰형/중개사)

> "락인된 현지 중개사가 보증하는 매물에 Verified 뱃지가 표시되기를"

| # | 사용자 행동 | 체감 경험 | Before (MSA) | After (Next.js) | 판정 |
|---|---|---|---|---|---|
| 1 | B2B 로그인 | 인증 경험 | 별도 Auth Service | **Supabase Auth + Next.js Middleware** | ✅ 동등 — Supabase Auth는 무료 50,000 MAU |
| 2 | 매물 등록 폼 | 입력 UX | 별도 B2B Frontend | **동일 앱 `/(b2b)/listing/new` — shadcn/ui Form + Zod 검증** | ✅ 동등 |
| 3 | 교차검증 (1초 이내) | 검증 속도 | API → Validation Engine → DB | **Server Action → Prisma 쿼리 + 검증 로직** | ✅ **개선** — 네트워크 홉 감소 |
| 4 | 이상치 차단 에러 | 에러 표시 | API 에러 → 프론트 렌더링 | **Server Action 에러 → useActionState 반환** | ✅ 동등 |
| 5 | Verified 뱃지 활성화 | 뱃지 표시 속도 | DB update → API 응답 | **Prisma update → revalidatePath** | ✅ 동등 |
| 6 | 브리핑 모드 전환 | 모드 전환 속도 | 별도 뷰 전환 | **`/(b2b)/briefing/[zoneId]` 라우트 전환 — Middleware 마스킹** | ✅ 동등 |
| 7 | 민감정보 마스킹 | 보안 정확성 | 백엔드 RBAC 필터링 | **Middleware + Server Component 조건부 필드 제외** | ✅ 동등 |
| 8 | 권한 만료 모달 | 경고 UX | Auth Service 확인 → 모달 | **Middleware redirect + 클라이언트 모달** | ✅ 동등 |

**Story ③ 종합 판정**: ✅ **동등 이상** (7개 동등, 1개 개선)

> **핵심 UX 메트릭**: Verified 매물 CTR 40% (REQ-NF-023) 목표에 영향 없음. B2B 중개사의 매물 등록→검증→뱃지 경험은 네트워크 간소화로 소폭 개선.

---

### 3.5 비기능 UX 영향 평가

| 비기능 경험 | 현재 | 변경 후 | 판정 |
|---|---|---|---|
| **초기 페이지 로드** | SPA CSR (번들 다운로드 → hydration) | RSC SSR (서버 HTML 즉시 반환) | ✅ **개선** |
| **페이지 전환** | SPA 클라이언트 라우팅 (빠름) | Next.js App Router (동등~소폭 느림 가능) | ✅ 동등 — prefetch로 보완 |
| **SEO** | SPA는 SEO 불리 | **SSR/RSC → SEO 유리** | ✅ **개선** |
| **모바일 반응형** | 별도 구현 | **Tailwind CSS 반응형 + shadcn/ui** | ✅ 동등 |
| **오프라인 체감** | API 네트워크 필수 | Server Action 네트워크 필수 (동일) | ✅ 동등 |
| **Cold Start 지연** | 항상 구동 중 | Vercel Serverless Cold Start 가능 | ⚠️ 조건부 — Edge Runtime 또는 Warm-up으로 대응 |
| **데이터 정합성** | 여러 서비스 간 일관성 관리 필요 | **단일 Prisma ORM → 일관성 자동 보장** | ✅ **개선** |

---

### 3.6 종합 UX 훼손 여부 판정

| User Story | 터치포인트 수 | 동등 | 개선 | 조건부 | 훼손 |
|---|---|---|---|---|---|
| ①④ 역방향 필터 | 7 | 4 | 2 | 1 | **0** |
| ② 1:1 대조 | 7 | 4 | 2 | 1 | **0** |
| ③ B2B Verified | 8 | 7 | 1 | 0 | **0** |
| 비기능 UX | 7 | 4 | 3 | 1 | **0** |
| **합계** | **29** | **19** | **8** | **3** | **0** |

> [!IMPORTANT]
> **결론: MVP 핵심 사용자 경험 훼손 0건.**
> 29개 터치포인트 중 8개(28%)가 오히려 **개선**, 19개(65%)가 **동등**, 3개(10%)가 **조건부 동등**(대응 방안 적용 시 충족).
> 훼손 판정 0건.

### 3.7 조건부 판정 3건의 대응 방안 요약

| # | 조건부 항목 | 리스크 | 대응 방안 | 대응 난이도 |
|---|---|---|---|---|
| 1 | Fallback Cache (Vercel KV 필요) | Redis 없으면 Fallback 불가 | **Vercel KV Free Tier**(256MB) 도입. Vercel 플랫폼 내이므로 C-TEC-007 부합 | 낮음 |
| 2 | PostGIS Geo 쿼리 (2km 반경) | Prisma raw query 필요 | **Supabase PostGIS Extension** 무료 활성화 + Prisma `$queryRaw` 사용 | 낮음 |
| 3 | Cold Start 지연 | p95 > 1.5초 위반 가능 | MVP 100명 규모에서 빈도 극히 낮음. 필요 시 **Edge Runtime** 또는 **Vercel Pro** 전환 | 낮음 |

---

## 4. 작업 순서 및 예상 소요

| Phase | Task | 예상 라인 변경 | 의존성 | 순서 |
|---|---|---|---|---|
| **Phase 1** | Task 1-1: Constraints | +20줄 | 없음 | 1 |
| | Task 1-2: External Systems | ±15줄 | 없음 | 2 |
| | Task 1-3: Client Apps | ±5줄 | 없음 | 3 |
| | Task 1-4: API Overview | ±10줄 | 없음 | 4 |
| **Phase 2** | Task 2-1: Component Diagram | ~40줄 재작성 | Phase 1 완료 | 5 |
| | Task 2-2: 핵심 Sequences (3건) | ~80줄 재작성 | Phase 1 완료 | 6 |
| | Task 2-3: 상세 Sequences (4건) | ~160줄 재작성 | Phase 1 완료 | 7 |
| | Task 2-4: Class Diagram | ~60줄 재작성 | Phase 1 완료 | 8 |
| **Phase 3** | Task 3-1: NFR 갱신 | ±15줄 | Phase 1 완료 | 9 |
| | Task 3-3: System Modes | ±10줄 | Phase 1 완료 | 10 |
| | Task 3-4: Infra Cost | ~50줄 재작성 | Phase 1 완료 | 11 |
| | Revision History | +3줄 | 전체 완료 | 12 |
| **합계** | | **~400줄 변경** | | |

---

## 5. 변경하지 않는 섹션 (확인)

아래 섹션은 기술 스택과 무관하거나 이미 기술 중립적으로 작성되어 **변경 불필요**:

| 섹션 | 사유 |
|---|---|
| §1.1 Purpose | 비즈니스 목적 — 기술 무관 |
| §1.2.1~2 Scope (In/Out) | 기능 범위 — 기술 무관 |
| §1.2.4 Assumptions | 비즈니스 가정 — 기술 무관 |
| §1.3 Definitions | 용어 정의 — 기술 무관 |
| §1.4 References | 이미 PRD 기준으로 정리됨 |
| §2 Stakeholders | 역할 정의 — 기술 무관 |
| §3.5 Use Case Diagram | 유스케이스 — 기술 무관 |
| §4.1 Functional Requirements | AC는 기술 중립 (Given/When/Then) |
| §4.2.1~6 대부분 NFR 본문 | 측정 기준은 기술 중립 (도구명만 갱신) |
| §5 Traceability Matrix | 매핑 구조 유지 |
| §6.1 API Endpoint List | URL 패턴 유지, 구현 방식 컬럼만 변경 |
| §6.2 Entity & Data Model | 스키마 정의 동일 (Prisma 표기 권고 추가만) |
| §6.2.9 ERD | DB 관계 동일 |
| §6.4 Validation Plan | 실험 설계 — 기술 무관 |
| §6.6 Risk Matrix | 리스크 내용 동일 |
| §6.7 Release Planning | 마일스톤 — 기술 무관 |
| §6.8 Verification Methods | 검증 방법 — 기술 무관 |

---

*End of Plan Document*
