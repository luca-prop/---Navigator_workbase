# Software Requirements Specification (SRS)

**Document ID**: SRS-004  
**Revision**: 1.0  
**Date**: 2026-04-18  
**Standard**: ISO/IEC/IEEE 29148:2018  
**Migration Baseline**: SRS-003 v1.0 → 바이브코딩 MVP 효율화(Spec-Down) 적용

---

## 1. Introduction

### 1.1 Purpose

본 SRS 문서는 **"재개발 의사결정 Navigator"** 시스템의 소프트웨어 요구사항을 정의한다. 본 문서의 목적은 다음과 같다:

1. 재개발 예비 투자자가 방대한 구역 정보를 수작업(엑셀)으로 정리하는 데 소요하는 **주당 15시간 이상의 탐색 시간**을 자동화된 역방향 필터링 시스템으로 제거한다.
2. **60% 이상의 오프라인 헛걸음 비율**(허위 매물·정보 비대칭 기인)을 B2B 검증(Verified) 매물 시스템으로 원천 차단한다.
3. **80% 이상의 의사결정 지연율**(비정형 리스크 비교 불가 기인)을 기축 아파트 vs 재개발 1:1 대조 대시보드로 해소한다.
4. B2B 공인중개사의 **2030 세대 진성 리드 전환율 10% 미만** 문제를 디지털 브리핑 도구로 개선한다.

본 문서는 SRS-003을 기반으로 하되, **1개월 차 비개발자가 주 16시간 × 남은 8주(총 약 130시간) 내에 바이브코딩(AI 프롬프팅 기반 코드 생성)으로 MVP를 완주**할 수 있도록 아래 6가지 과도한 엔지니어링 요소를 제거(Spec-Down)한 **개발 효율성 최적화 명세서**이다:

| # | Spec-Down 항목 | SRS-003 (Before) | SRS-004 (After) | 변경 근거 |
|---|---|---|---|---|
| ① | 지자체 고시 크롤러 | Vercel Cron + Headless 크롤링 | **제거 → 운영자 수동 엑셀(CSV) 업로드** | 서버리스 Headless 브라우저 타임아웃·DOM 변경 대응 불가 |
| ② | 공간 쿼리 (반경 매칭) | PostGIS `ST_DWithin` 반경 2km | **동일 행정구(district) 텍스트 매칭** | Prisma Raw SQL 에러율 급증, PostGIS 확장 세팅 난이도 |
| ③ | 인증/권한 | Supabase Auth + Next.js Middleware RBAC 3중 | **B2C 비로그인 개방 + B2B/Admin 시크릿 패스코드** | Cookie 세션 교환 오류·무한 리다이렉트 디버깅 지옥 |
| ④ | 인메모리 캐시 | Vercel KV (Upstash Redis) | **제거 → Supabase DB 직접 조회** | 100명 MVP에서 Redis 관리 로직은 복잡성만 증가 |
| ⑤ | 민감 데이터 암호화 | AES-256 백엔드 암호화/복호화 | **UI 마스킹 렌더링 + Supabase RLS** | Key 관리 실수 시 데이터 유실·복호화 에러 위험 |
| ⑥ | 국토부 API 배치 | Vercel Cron 일배치 (필수) | **시도하되 실패 시 수동 업로드 Plan B** | Vercel Hobby 10초 타임아웃 제약 |

### 1.2 Scope

#### 1.2.1 In-Scope (Phase 1 MVP)

| ID | 기능 | 설명 |
|---|---|---|
| SCOPE-IN-01 | ① 역방향 필터 알고리즘 | 가용 현금 입력 시 취득세·대출을 고려한 역산으로 진입 가능 구역 자동 산출 (LTV 레버리지 반영) |
| SCOPE-IN-02 | ② 1:1 대조 대시보드 | 기축 아파트 vs 재개발 구역의 투자 구조·현금 흐름·미래 가치 심층 비교 (**동일 행정구 실거래가 기반 매칭**) |
| SCOPE-IN-03 | ③ B2B Verified 매물 연동 | 시크릿 패스코드로 인증된 현지 중개사(5곳 이내) 보증 매물에 Verified 뱃지 부여, 교차검증 파이프라인 |
| SCOPE-IN-04 | ④ 단일 검색창 랜딩 UX | 복잡한 지도 탐색 대신 '가용 현금' 단일 입력창 중심 초기 화면 구성 |

#### 1.2.2 Out-of-Scope (Phase 2 이후)

| ID | 기능 | 사유 |
|---|---|---|
| SCOPE-OUT-01 | ⑤ 구역별 다중 비교 스캐터 차트 | Phase 2에서 Premium vs 사업단계 시각화 예정 |
| SCOPE-OUT-02 | 커뮤니티 및 소유주 전용 행정 서비스 | 전자투표 등 별도 Phase에서 검토 |
| SCOPE-OUT-03 | 지자체 정비사업 고시 자동 크롤러 | **Spec-Down ①**: 서버리스 Headless 크롤링 난이도 비개발자 통제 불가. 운영자 수동 CSV 업로드로 대체 |
| SCOPE-OUT-04 | PostGIS 반경 2km 공간 쿼리 | **Spec-Down ②**: Prisma Raw SQL 에러율 급증. 동일 행정구 텍스트 매칭으로 대체 |
| SCOPE-OUT-05 | Supabase Auth + Middleware RBAC | **Spec-Down ③**: Cookie 세션 교환 디버깅 불가. 시크릿 패스코드로 대체 |
| SCOPE-OUT-06 | Vercel KV (Upstash Redis) 캐싱 | **Spec-Down ④**: 100명 MVP에서 불필요. DB 직접 조회로 대체 |
| SCOPE-OUT-07 | AES-256 백엔드 암호화 | **Spec-Down ⑤**: Key 관리 실수 위험. UI 마스킹 + Supabase RLS로 대체 |

#### 1.2.3 Constraints (제약사항)

##### 비즈니스 제약

| ID | 제약사항 | 상세 |
|---|---|---|
| CON-01 | 역산 처리 위치 | 역산(취득세, 대출 산정) 로직은 **Next.js Server Actions**에서 처리한다. 세법·대출 규제 변동 시 클라이언트 업데이트 없이 서버 배포만으로 즉각 반영하기 위함이다. (ADR-01) |
| CON-02 | 비교군 DB 관리 방식 | 기축 아파트 비교군 데이터 및 구역 정보는 **운영자 수동 CSV 업로드 + Supabase 대시보드 Import** 방식으로 관리한다. 크롤링의 법적 리스크 원천 제거 및 바이브코딩 효율화를 위함이다. (ADR-02) |
| CON-03 | LTV 정책 파라미터화 | LTV/DSR 산출 로직을 하드코딩하지 않고 어드민 패널에서 전역 변수로 관리자가 즉시 수정·배포할 수 있는 Parameterization 구조로 설계한다. |
| CON-04 | 외부 API 의존성 | 국토부 실거래 API의 정상 호출에 의존하되, **Vercel Hobby 10초 타임아웃 제약**을 고려하여 배치 수집 시도 후 실패 시 즉각 수동 업로드 방식(Plan B)으로 전환한다. |
| CON-05 | 데이터 면책 조항 | 결과 화면에 "본 데이터는 국토부 실거래가 및 동일 행정구 기준이며, 현장 호가와 다를 수 있습니다" 면책 조항(Disclaimer)을 고정 노출해야 한다. |

##### 기술 제약 (C-TEC: Technology Constraints)

| ID | 제약사항 | 카테고리 |
|---|---|---|
| C-TEC-001 | 모든 서비스는 **Next.js (App Router)** 기반 단일 풀스택 프레임워크로 구현한다. 프론트엔드와 백엔드를 별도 분리하지 않는다. | 시스템 내부 |
| C-TEC-002 | 서버 측 로직(DB 접근, API 호출 등)은 Next.js의 **Server Actions 또는 Route Handlers**를 사용하여 별도의 백엔드 서버 없이 구현한다. | 시스템 내부 |
| C-TEC-003 | 데이터베이스는 **Prisma + 로컬 SQLite**(개발환경) / **Supabase(PostgreSQL)**(배포환경)를 사용한다. **PostGIS 확장은 사용하지 않는다.** | 시스템 내부 |
| C-TEC-004 | UI 및 스타일링은 **Tailwind CSS와 shadcn/ui**를 사용하여 AI가 일관된 디자인 코드를 생성하도록 강제한다. | 시스템 내부 |
| C-TEC-005 | LLM 오케스트레이션은 별도의 Python 서버 없이 **Vercel AI SDK**를 사용하여 Next.js 내부에서 직접 구현한다. (Phase 2 대비) | 시스템 외부 |
| C-TEC-006 | LLM 호출은 **Google Gemini API**를 기본으로 사용하며, 환경 변수 설정만으로 모델 교체가 가능하도록 SDK의 표준 인터페이스를 준수한다. (Phase 2 대비) | 시스템 외부 |
| C-TEC-007 | 배포 및 인프라 관리는 **Vercel 플랫폼**으로 단일화하며, CI/CD 설정 없이 Git Push만으로 배포를 자동화한다. | 시스템 외부 |
| C-TEC-008 | **(New)** 인메모리 캐시(Vercel KV/Redis)는 MVP에서 사용하지 않는다. 모든 데이터는 **Supabase DB 직접 조회**로 처리한다. | 아키텍처 단순화 |
| C-TEC-009 | **(New)** B2B/Admin 접근 제어는 Supabase Auth + Middleware RBAC 대신 **환경 변수 기반 시크릿 패스코드** 방식으로 구현한다. B2C는 비로그인 전면 개방한다. | 인증 단순화 |
| C-TEC-010 | **(New)** 민감 데이터(소유주 연락처, 동호수)는 AES-256 암호화 대신 **프론트엔드 UI 마스킹 렌더링 + Supabase RLS(Row Level Security)** 조합으로 보호한다. | 보안 단순화 |

#### 1.2.4 Assumptions (가정)

| ID | 가정 |
|---|---|
| ASM-01 | 스마트 비기너 유저는 네이버 매물 크롤링 호가보다, 운영팀이 검증하여 주 단위로 업데이트하는 구별 대표 아파트 실거래가 리스트를 더 신뢰한다. |
| ASM-02 | 재개발 초기 구역의 불확실성을 '주변 신축 시세'라는 구체적 실체로 치환하면 유저의 의사결정 확신이 향상된다. |
| ASM-03 | 국토부 실거래 API가 정상적으로 호출 가능한 상태를 유지한다. 불가 시 운영자 수동 CSV 업로드로 대체 가능하다. |
| ASM-04 | **(New)** MVP 기간(Closed Beta 100명) 동안 B2B 파트너 중개사는 5곳 이내로 한정되므로, 시크릿 패스코드 방식의 접근 제어로 충분하다. |

### 1.3 Definitions, Acronyms, Abbreviations

| 용어 | 정의 |
|---|---|
| **역방향 필터링 (Reverse Filtering)** | 사용자의 가용 현금을 입력값으로 받아, 취득세·대출 가능액을 역산하여 진입 가능한 재개발 구역을 자동 산출하는 알고리즘 |
| **LTV (Loan-To-Value)** | 담보인정비율. 주택 가격 대비 대출 가능 최대 금액의 비율 |
| **DSR (Debt Service Ratio)** | 총부채원리금상환비율 |
| **Verified 뱃지** | B2B 파트너 중개사가 등록하고 플랫폼 교차검증 로직을 통과한 매물에 부여되는 신뢰성 인증 표시 |
| **Curated DB** | 운영팀이 수동/반자동으로 검증하여 관리하는 구별·금액대별 대표 아파트 실거래가 데이터베이스 |
| **Bluechip Reference** | 각 재개발 구역과 **동일 행정구** 내 신축 대장주의 평형별 실거래가 데이터 |
| **P (Premium)** | 재개발 매물의 프리미엄. 권리가액 대비 추가 지불 금액 |
| **권리가액** | 재개발 구역에서 조합원의 기존 부동산에 대해 산정된 가치(감정평가 기준) |
| **비례율** | 재개발 사업에서 종전 자산 가치 대비 종후 자산 가치의 비율 |
| **뚜껑** | 재개발 구역 내 빌라·다세대 등 기존 건축물의 구어적 표현 |
| **Jobs to be Done (JTBD)** | 사용자가 특정 제품·서비스를 통해 완수하고자 하는 핵심 과업 |
| **O2O (Online-to-Offline)** | 온라인 플랫폼에서 오프라인 거래로 연결되는 비즈니스 모델 |
| **CTR (Click-Through Rate)** | 노출 대비 클릭 비율 |
| **WTP (Willingness to Pay)** | 지불 의사. 유저가 서비스에 비용을 지불할 의향 |
| **MoSCoW** | 우선순위 분류 체계: Must / Should / Could / Won't |
| **WAF (Web Application Firewall)** | 웹 애플리케이션 방화벽 |
| **TPS (Transactions Per Second)** | 초당 트랜잭션 처리 수 |
| **VU (Virtual User)** | 부하 테스트 시 시뮬레이션되는 가상 동시접속자 |
| **RPO (Recovery Point Objective)** | 장애 발생 시 허용 가능한 최대 데이터 손실 시점 |
| **RTO (Recovery Time Objective)** | 장애 발생 후 서비스 복구까지 허용 가능한 최대 시간 |
| **RLS (Row Level Security)** | Supabase/PostgreSQL의 행 단위 접근 제어 정책 |
| **RSC (React Server Component)** | Next.js App Router에서 서버 측에서 렌더링되는 React 컴포넌트 |
| **Server Action** | Next.js에서 서버 측에서 실행되는 비동기 함수. 폼 제출 및 데이터 변경에 사용 |
| **Route Handler** | Next.js App Router에서 `/app/api/` 경로에 정의되는 서버 측 HTTP 엔드포인트 |
| **시크릿 패스코드** | 환경 변수(`process.env`)에 하드코딩된 접근 제어용 비밀번호. B2B/Admin 페이지 진입 시 검증 |

### 1.4 References

| ID | 문서/자료 | 설명 | PRD 근거 |
|---|---|---|---|
| REF-01 | 재개발 의사결정 Navigator PRD v0.3 | 본 SRS의 유일한 원천 비즈니스·기능 요구사항 문서 (Date: 2026-04-12) | 전체 |
| REF-02 | ISO/IEC/IEEE 29148:2018 | 본 SRS가 준수하는 요구사항 엔지니어링 표준 | 문서 형식 기준 |
| REF-03 | 국토교통부 실거래가 공공데이터 API | PRD §6에 명시된 외부 인바운드 API. Rate Limit 제약 및 최대 30일 시차 존재. **Vercel Hobby 10초 타임아웃 위험으로 수동 업로드 Plan B 병행** | PRD §6, §7.2 |
| REF-04 | MVP 개발목표 적절성 종합 검토 보고서 | 본 SRS-004의 Spec-Down 근거 문서. 바이브코딩 난이도·비용·효율성 관점 분석 | Spec-Down 근거 |
| REF-05 | Amplitude / Mixpanel / GA4 | PRD §1에 KPI 측정 경로로 명시된 분석 도구 | PRD §1 |
| REF-06 | Vercel Analytics / Slack | Vercel 플랫폼 단일화(C-TEC-007)에 따른 모니터링·알림 도구 | PRD §5 |
| REF-07 | 기획 근거 리서치 (PRD §9 요약본) | PRD §9에 직접 수록된 근거(Proof) 요약 | PRD §9 |

---

## 2. Stakeholders

| Role | 대표 페르소나 | Responsibility | Interest (관심사) |
|---|---|---|---|
| **B2C 코어 유저 - 스마트 비기너 (탐색형)** | 김민수 (38세) | 가용 현금을 입력하여 진입 가능 구역을 탐색하고, 최적 투자처를 선별한다. | 엑셀 수작업 제거, 시간 절약 (주 15시간 → 1.5시간), 역방향 필터링 정확성 |
| **B2C 코어 유저 - 스마트 비기너 (신뢰형)** | 이지혜 (34세) | Verified 뱃지 매물을 확인하고, 실투자금 정합성이 검증된 매물에 한해 오프라인 임장을 진행한다. | 허위 매물 차단, 실투자금 오차율 ±5% 이내, 오프라인 헛걸음 제로화 |
| **B2C 코어 유저 - 스마트 비기너 (비교형)** | 정아름 (32세) | 기축 아파트와 재개발 구역의 ROI·분담금 리스크를 1:1 대조 대시보드로 비교하여 투자 결정을 내린다. | 비정형 리스크의 정량화, 기회비용 시각화, 의사결정 마비 해소 |
| **B2B 파트너 - 공인중개사** | 박성호 (52세) | **시크릿 패스코드로 인증 후** Verified 매물을 등록하고, 브리핑 모드를 통해 2030 세대 고객에게 정량적 데이터 기반 브리핑을 수행한다. | 젊은 세대 리드 전환율 3배 향상, 디지털 브리핑 도구, 플랫폼 주도권 확보 |
| **시스템 관리자 (Admin)** | - | **Admin 패스코드로 인증 후** LTV/DSR 정책 변수, Curated DB 업데이트, B2B 파트너 관리를 수행한다. 운영자 수동 CSV 업로드도 담당. | 정책 변수 즉시 반영, 데이터 무결성 유지, 파트너 관리 |
| **Product Owner** | Product Team | 북극성 KPI 및 보조 KPI를 추적하고, 기능 우선순위를 결정한다. | 가용 현금 쿼리 검색 완료율 65% 달성, 시장 검증 |

---

## 3. System Context and Interfaces

### 3.1 External Systems

> Spec-Down ①④⑤에 따라 EXT-02(지자체 크롤러), EXT-06(Supabase Auth), EXT-08(Vercel KV)이 제거됨.

| ID | 시스템 | 연동 방식 | 설명 | 외부 서비스 불가 시 우회 전략 |
|---|---|---|---|---|
| EXT-01 | 국토교통부 실거래가 오픈 API | Vercel Cron → Route Handler (일배치 시도) | 아파트·다세대 실거래가 데이터. Rate Limit 제약으로 일 1회 배치 수집 시도. **최대 30일 시차** 존재 (PRD §7.2 리스크 2). Vercel Hobby 10초 타임아웃 위험 있음. | **Plan A**: Vercel Cron 배치 수집 시도 → 성공 시 Supabase DB 적재. **Plan B**: 타임아웃·에러 반복 시 즉각 수동 업로드 전환. 운영자가 국토부 포털에서 엑셀 다운로드 후 Supabase 대시보드에서 CSV Import. |
| EXT-03 | Amplitude / Mixpanel / GA4 | SDK / Event Tracking | 사용자 행동 추적 및 KPI 측정 (퍼널 분석, CTR 등) (PRD §1 측정 경로에 직접 명시) | **비차단 방식**: 분석 SDK는 비필수 의존성. SDK 로드 실패 시 서비스 정상 유지, 이벤트만 누락. |
| EXT-04 | Vercel Analytics | Vercel 내장 (자동 수집) | 시스템 성능 모니터링, Web Vitals 추적. C-TEC-007 Vercel 플랫폼 단일화에 따라 Datadog 대체 | **비차단 방식**: 장애 시 서비스 정상 유지. Vercel Logs를 통한 수동 확인 가능 |
| EXT-05 | Slack | Webhook (직접 연동) | #dev-alert 채널로 시스템 경고 발송 | **비차단 방식**: Slack Webhook URL 실패 시 Vercel Logs 수동 확인으로 대체 |
| EXT-07 | Google Gemini API | Vercel AI SDK (C-TEC-005/006) | Phase 2 대비 LLM 오케스트레이션 인터페이스. MVP 단계에서는 직접 사용하지 않음 | **비차단 방식**: Phase 2 대비 예약. MVP 기능에 영향 없음 |

### 3.2 Client Applications

> C-TEC-001에 따라 모든 클라이언트는 **단일 Next.js 앱** 내 Route Group으로 구현된다.
> C-TEC-009에 따라 B2C는 비로그인 개방, B2B/Admin은 시크릿 패스코드로 보호된다.

| ID | Route Group | 대상 | 설명 |
|---|---|---|---|
| CLI-01 | `/(b2c)/*` | 스마트 비기너 (B2C) | 가용 현금 입력, 역방향 필터 결과 조회, 1:1 대조 대시보드 사용, Verified 매물 확인. **비로그인 전면 개방. RSC 기반 SSR 렌더링** |
| CLI-02 | `/(b2b)/*` | 공인중개사 (B2B) | 매물 등록/수정, 고객 브리핑용 UI (민감 정보 UI 마스킹), Verified 뱃지 관리. **시크릿 패스코드 입력 후 접근** |
| CLI-03 | `/(admin)/*` | 시스템 관리자 | LTV/DSR 정책 변수 관리, Curated DB 업데이트, B2B 파트너 관리. **Admin 패스코드 입력 후 접근** |

### 3.3 API Overview

> C-TEC-002에 따라 내부 API는 **Server Action** 또는 **Route Handler**로 구현한다.
> API-10(지자체 크롤링 배치)은 Spec-Down ①에 따라 제거됨.

| ID | Endpoint / 모듈 | Method | 설명 | 구현 방식 |
|---|---|---|---|---|
| API-01 | `app/actions/reverse-filter.ts` | - | 가용 현금 입력 기반 역산 필터링. 매칭 매물 ID 배열 반환 | **Server Action** |
| API-02 | `/api/v1/b2b/listing` | POST/PUT | B2B 중개사 매물 등록·수정 (교차검증 로직 포함). **패스코드 검증 후 처리** | **Route Handler** |
| API-03 | `app/actions/comparison.ts` | - | 1:1 대조 대시보드 데이터 생성 요청. **동일 행정구 기반 매칭** | **Server Action** |
| API-04 | `app/actions/comparison.ts` | - | 심층 분석 리포트 생성 (투자 구조·현금 흐름·미래 가치) | **Server Action** |
| API-05 | `/api/v1/zones` | GET | 구역 정보 목록 조회 (사업 단계, 비례율, 권리가액 등) | **Route Handler** |
| API-06 | `/api/v1/listings` | GET | 매물 목록 조회 (Verified 우선 정렬 포함) | **Route Handler** |
| API-07 | `app/actions/admin.ts` | - | LTV/DSR 정책 변수 수정. **Admin 패스코드 검증 후 처리** | **Server Action** |
| API-08 | `app/actions/lead.ts` | - | 예산 내 매물 출현 시 알림 구독 등록 (Lead Gen) | **Server Action** |
| API-09 | `/api/cron/batch-molit` | GET | 국토부 실거래가 데이터 배치 수집 시도 (Vercel Cron 트리거). **실패 시 수동 업로드 Plan B** | **Route Handler** (Vercel Cron) |

### 3.4 System Component Architecture (시스템 컴포넌트 아키텍처)

> C-TEC-001~010에 따라 단일 Next.js 앱으로 통합된 아키텍처. KV, 크롤러, Supabase Auth가 제거됨.

```mermaid
C4Context
    title 재개발 의사결정 Navigator - Vibe-Coding Optimized Monolith

    Person(b2c, "B2C User", "스마트 비기너 투자자 (비로그인)")
    Person(b2b, "B2B Agent", "공인중개사 (패스코드 인증)")
    Person(admin, "Admin", "시스템 관리자 (패스코드 인증)")

    System_Boundary(nav, "Next.js App (Vercel)") {
        Container(routes_b2c, "/(b2c) Routes", "RSC + Client Components", "가용 현금 입력, 역산 결과, 1:1 대시보드, Verified 매물 리스트. 비로그인 개방")
        Container(routes_b2b, "/(b2b) Routes", "RSC + shadcn/ui Forms", "매물 등록/수정, 브리핑 모드(UI 마스킹). 패스코드 인증")
        Container(routes_admin, "/(admin) Routes", "RSC + shadcn/ui", "LTV 정책 변수, Curated DB 관리, CSV 업로드. 패스코드 인증")
        Container(passcode, "Passcode Guard", "Client Component", "환경 변수 기반 시크릿 패스코드 검증. B2B/Admin 접근 제어")
        Container(actions, "Server Actions", "TypeScript", "역산 알고리즘, 대조 대시보드, 리포트 생성, LTV 정책 관리")
        Container(handlers, "Route Handlers", "/api/v1/*, /api/cron/*", "범용 조회 API, B2B 매물 CRUD, Vercel Cron 배치 트리거")
        Container(prisma, "Prisma ORM", "TypeScript", "DB 스키마 관리, 쿼리 빌더, 마이그레이션")
        ContainerDb(db, "Supabase", "PostgreSQL + RLS", "Zone, Listing, User, LTV_Policy 등. RLS 행 단위 보안 적용")
    }

    System_Ext(molit, "국토부 실거래가 API", "REST API - Cron 배치 시도 + 수동 업로드 Plan B")
    System_Ext(analytics, "Amplitude/GA4", "이벤트 트래킹, 퍼널 분석")
    System_Ext(slack, "Slack", "Webhook - #dev-alert 경고")

    Rel(b2c, routes_b2c, "가용 현금 입력, 결과 조회 (비로그인)")
    Rel(b2b, routes_b2b, "패스코드 입력 후 매물 등록, 브리핑")
    Rel(admin, routes_admin, "패스코드 입력 후 정책 관리, CSV 업로드")
    Rel(routes_b2b, passcode, "패스코드 검증")
    Rel(routes_admin, passcode, "패스코드 검증")
    Rel(routes_b2c, actions, "Server Action 호출")
    Rel(routes_b2b, handlers, "Route Handler 호출")
    Rel(routes_admin, actions, "Server Action 호출")
    Rel(actions, prisma, "Prisma 쿼리")
    Rel(handlers, prisma, "Prisma 쿼리")
    Rel(prisma, db, "SQL")
    Rel(handlers, molit, "Cron: GET 실거래 데이터 (Plan A)")
    Rel(routes_b2c, analytics, "이벤트 전송")
    Rel(handlers, slack, "경고 Webhook")
```

### 3.5 Use Case Overview (유스케이스 다이어그램)

> Spec-Down ①에 따라 LOCAL(지자체 고시) 액터가 제거됨. UC-13은 국토부 API 배치만 포함.

```mermaid
flowchart LR
    subgraph Actors
        B2C["👤 B2C User<br/>(스마트 비기너)<br/>비로그인"]
        B2B["👤 B2B Agent<br/>(공인중개사)<br/>패스코드"]
        ADM["👤 Admin<br/>(시스템 관리자)<br/>패스코드"]
        MOLIT["🏛️ 국토부 API<br/>(External)"]
    end

    subgraph UC ["재개발 의사결정 Navigator"]
        UC1(["UC-01: 가용 현금<br/>역방향 필터 검색"])
        UC2(["UC-02: 구역/매물<br/>상세 조회"])
        UC3(["UC-03: 1:1 대조<br/>대시보드 조회"])
        UC4(["UC-04: 심층 분석<br/>리포트 생성"])
        UC5(["UC-05: 비교군<br/>커스텀 편집"])
        UC6(["UC-06: 예산 내 매물<br/>알림 구독(Lead Gen)"])
        UC7(["UC-07: Verified 매물<br/>등록/수정"])
        UC8(["UC-08: 매물 교차검증<br/>(Verified 뱃지)"])
        UC9(["UC-09: 고객 브리핑<br/>모드 전환"])
        UC10(["UC-10: LTV/DSR<br/>정책 변수 관리"])
        UC11(["UC-11: Curated DB<br/>주간 업데이트"])
        UC12(["UC-12: B2B 파트너<br/>패스코드 관리"])
        UC13(["UC-13: 국토부 API<br/>배치 수집(Plan A)"])
        UC14(["UC-14: CSV 수동<br/>업로드(Plan B)"])
    end

    B2C --- UC1
    B2C --- UC2
    B2C --- UC3
    B2C --- UC4
    B2C --- UC5
    B2C --- UC6

    B2B --- UC7
    B2B --- UC9
    UC7 --- UC8

    ADM --- UC10
    ADM --- UC11
    ADM --- UC12
    ADM --- UC14

    MOLIT --- UC13
    UC13 --- UC1
    UC14 --- UC1
```

| UC ID | Use Case | 주요 액터 | 관련 요구사항 |
|---|---|---|---|
| UC-01 | 가용 현금 역방향 필터 검색 | B2C User | REQ-FUNC-001~005 |
| UC-02 | 구역/매물 상세 조회 | B2C User | REQ-FUNC-002, 003, 016 |
| UC-03 | 1:1 대조 대시보드 조회 | B2C User | REQ-FUNC-008~010, 012 |
| UC-04 | 심층 분석 리포트 생성 | B2C User | REQ-FUNC-011 |
| UC-05 | 비교군 커스텀 편집 | B2C User | REQ-FUNC-014 |
| UC-06 | 예산 내 매물 알림 구독 (Lead Gen) | B2C User | REQ-FUNC-004, 007 |
| UC-07 | Verified 매물 등록/수정 | B2B Agent | REQ-FUNC-015, 018 |
| UC-08 | 매물 교차검증 (Verified 뱃지) | System (Auto) | REQ-FUNC-015, 018 |
| UC-09 | 고객 브리핑 모드 전환 | B2B Agent | REQ-FUNC-017 |
| UC-10 | LTV/DSR 정책 변수 관리 | Admin | REQ-FUNC-006, REQ-NF-016 |
| UC-11 | Curated DB 주간 업데이트 | Admin | REQ-NF-017 |
| UC-12 | B2B 파트너 패스코드 관리 | Admin | REQ-FUNC-019 |
| UC-13 | 국토부 API 배치 수집 (Plan A) | Vercel Cron | REQ-NF-018 |
| UC-14 | **(New)** CSV 수동 업로드 (Plan B) | Admin | CON-02, CON-04 |

### 3.6 Interaction Sequences (핵심 시퀀스 다이어그램)

#### 3.6.1 가용 현금 역방향 필터링 핵심 흐름

> Vercel KV 제거 → Supabase DB 직접 조회. Fallback은 DB 내 마지막 동기화 데이터 사용.

```mermaid
sequenceDiagram
    participant U as B2C User (비로그인)
    participant CC as Client Component
    participant SA as Server Action<br/>(reverse-filter.ts)
    participant DB as Supabase (Prisma)

    U->>CC: 가용 현금 입력 (예: 3억)
    CC->>SA: reverseFilter({cash: 300000000})
    SA->>DB: Prisma: LTV 정책 조회
    DB-->>SA: 정책 반환 {tier_1: 600000000, ...}
    SA->>SA: 취득세·LTV 대출 역산 처리
    SA->>DB: Prisma: Zone/Listing 필터링 쿼리
    DB-->>SA: 매칭 구역/매물 데이터
    SA-->>CC: 역산 결과 리스트 (p95 ≤ 1.5초)
    CC-->>U: 예산 맞춤형 타겟 구역 리스트 렌더링

    alt DB 내 데이터가 오래된 경우 (last_synced_at 30일 초과)
        CC-->>U: "이전 동기화 데이터 기준" 안내 배너 표시
    end

    alt 매칭 결과 0건
        CC-->>U: "진입 가능 구역 없음" 안내 + Lead Gen 버튼 노출
    end
```

#### 3.6.2 기축 아파트 vs 재개발 1:1 대조 핵심 흐름

> PostGIS 반경 쿼리 제거 → **동일 행정구(district) 텍스트 매칭**.

```mermaid
sequenceDiagram
    participant U as B2C User
    participant CC as Client Component
    participant SA as Server Action<br/>(comparison.ts)
    participant DB as Supabase (Prisma)

    U->>CC: 특정 재개발 구역 선택 → 1:1 대조 진입
    CC->>SA: generateDashboard({zone_id, cash})

    par 기축 아파트 매칭
        SA->>DB: Prisma: LTV 정책 + Curated DB 쿼리
        DB-->>SA: 기축 아파트 후보 3개 이상 + 회복률 데이터
    and 재개발 미래 가치 산정
        SA->>DB: Prisma: WHERE district = zone.district (동일 행정구 텍스트 매칭)
        DB-->>SA: Bluechip Reference 데이터
    end

    SA-->>CC: 대조 대시보드 데이터 반환
    CC-->>U: 기축 vs 재개발 1:1 대시보드 렌더링

    alt 동일 행정구 내 대장 단지 부재
        SA->>DB: Prisma: WHERE district IN (인접 행정구 목록)
        DB-->>SA: 확장 매칭 결과
        CC-->>U: 툴팁 "동일 행정구 내 데이터 부재, 인접 행정구 기준 산정" 표시
    end

    U->>CC: "리포트 생성" 클릭
    CC->>SA: generateReport({zone_id, apt_ids, cash})
    SA->>SA: 투자 구조·주거 비용·현금 흐름·미래 가치 분석
    SA-->>CC: 리포트 데이터 (0.5초 이내)
    CC-->>U: 비교표 렌더링 (Streaming)
```

#### 3.6.3 B2B Verified 매물 등록 핵심 흐름

> Supabase Auth + Middleware RBAC 제거 → **시크릿 패스코드 인증**. AES-256 제거 → **평문 저장 + RLS 보호**.

```mermaid
sequenceDiagram
    participant B as B2B 중개사
    participant CC as Client Component
    participant PG as Passcode Guard<br/>(Client Component)
    participant RH as Route Handler<br/>(/api/v1/b2b/listing)
    participant DB as Supabase (Prisma)

    B->>CC: 매물 등록 화면 접속
    CC->>PG: 패스코드 입력 요구
    B->>PG: 시크릿 패스코드 입력

    alt 패스코드 불일치
        PG-->>CC: 접근 거부
        CC-->>B: "유효하지 않은 접근 코드입니다" 안내
    else 패스코드 일치 (process.env.SECRET_B2B)
        PG-->>CC: 통과 → 매물 등록 폼 활성화
        B->>CC: 매물 정보 입력 (권리가액, P 등) + Zod 검증
        CC->>RH: POST /api/v1/b2b/listing
        RH->>DB: Prisma: 주변 실거래가 조회 (교차검증)
        DB-->>RH: 주변 시세 데이터

        alt 이상치 감지 (오차율 ±30% 초과)
            RH-->>CC: 400 검증 실패
            CC-->>B: 입력 필드 하단 붉은색 에러
        else 검증 통과
            RH->>DB: Prisma: 매물 저장 (is_verified = true, 평문 저장 + RLS 보호)
            DB-->>RH: 저장 완료
            RH-->>CC: 201 Created (Verified 뱃지 활성화, 1초 이내)
            CC-->>B: 등록 완료 + Verified 뱃지 표시
        end
    end
```

---

## 4. Specific Requirements

### 4.1 Functional Requirements

#### 4.1.1 기능 ① & ④: 가용 현금 단일 검색 랜딩 및 역방향 필터

**Source**: PRD §3 기능 ①&④ User Story (김민수 타겟)  
**User Story**: "As a 바쁜 스마트 비기너, I want 내 가용 현금만 입력하면 진입 가능한 구역을 즉시 역산해 주기를, so that 엑셀 노가다 없이 최적의 투자처를 바로 확정할 수 있다."

| Req ID | 요구사항 | Acceptance Criteria (Given/When/Then) | Priority | Source |
|---|---|---|---|---|
| REQ-FUNC-001 | 앱 초기 랜딩 화면은 복잡한 지도가 아닌 **단일 '가용 현금 입력창'**을 화면 중앙에 배치해야 한다. | **Given** 앱 초기 랜딩 화면에 접속했을 때, **When** 로딩이 완료되면, **Then** 단일 '가용 현금 입력창'이 화면 중앙에 **1초 이내**로 렌더링되어야 한다. | Must | PRD §3 기능①④ AC1 |
| REQ-FUNC-002 | 사용자가 가용 현금을 입력하고 검색을 실행하면, 시스템은 **취득세 및 이주비 대출을 고려한 역산 알고리즘**을 Server Action에서 실행하여 진입 가능한 구역 리스트를 반환해야 한다. | **Given** 사용자가 현금 '3억'을 입력하고 검색을 눌렀을 때, **When** 역산 알고리즘이 실행되면, **Then** 취득세 및 대출을 고려한 역산 결과 리스트가 **p95 1.5초 이내**에 노출되어야 한다. | Must | PRD §3 기능①④ AC2 |
| REQ-FUNC-003 | 역산 결과 리스트의 구역별 상세 보기에서 **예상 실투자금 범위의 오차율**은 공시/호가 데이터 대비 ±5% 이내로 표기해야 한다. | **Given** 역산된 리스트를 확인할 때, **When** 구역별 상세 보기 영역을 보면, **Then** 예상 실투자금 범위의 오차율이 실제 공시/호가 데이터 대비 **±5% 이내**로 표기되어야 한다. | Must | PRD §3 기능①④ AC3 |
| REQ-FUNC-004 | 역산 필터링 결과 매칭 구역이 0건일 경우, 시스템은 **"진입 가능 구역 없음" 안내 메시지**와 **'예산 내 매물 출현 시 알림 받기' (Lead Gen) 버튼**을 노출해야 한다. | **Given** 사용자가 비현실적으로 낮은 금액(5,000만 원 이하)을 입력했을 때, **When** 역산 필터링 결과 매칭 구역이 0건이면, **Then** "해당 예산으로 진입 가능한 구역이 현재 없습니다" 안내와 함께 'Lead Gen 버튼'이 노출되어야 한다. | Must | PRD §3 기능①④ AC4 |
| REQ-FUNC-005 | 데이터 동기화 지연 시, 시스템은 **마지막 동기화 시점 안내 배너**를 노출하고 **Supabase DB 내 최종 성공 적재 데이터**를 표시해야 한다. | **Given** 사용자가 검색을 실행했을 때, **When** DB 내 데이터의 `last_synced_at`이 30일 이상 경과한 경우, **Then** "이전 동기화 데이터 기준 (YYYY-MM-DD 기준)" 안내 배너를 상단에 노출해야 한다. | Must | PRD §3 기능①④ AC5 |
| REQ-FUNC-006 | 역산 알고리즘은 **LTV 대출 가능액**을 정부 정책 가이드라인(15억 이하 → 최대 6억, 15~25억 → 최대 4억, 25억 초과 → 최대 2억)에 따라 산출하고, 해당 파라미터는 **어드민 패널에서 즉시 변경 가능**해야 한다. | **Given** LTV 정책이 어드민 패널에서 수정되었을 때, **When** 사용자가 역산 검색을 실행하면, **Then** 변경된 LTV 정책이 즉시 역산 결과에 반영되어야 한다. | Must | PRD §6 계산 엔진 |
| REQ-FUNC-007 | Lead Gen 알림 구독 기능: 사용자가 '예산 내 매물 출현 시 알림 받기' 버튼을 클릭하면, **알림 구독이 등록**되어야 한다. | **Given** 매칭 결과 0건으로 Lead Gen 버튼이 노출된 상태에서, **When** 사용자가 해당 버튼을 클릭하면, **Then** 시스템은 Server Action으로 구독 등록을 완료하고 "알림 등록 완료" 확인 피드백을 표시해야 한다. | Should | PRD §3 기능①④ AC4 |

#### 4.1.2 기능 ②: 기축 아파트 vs 재개발 1:1 대조 대시보드

**Source**: PRD §3 기능② User Story (정아름 타겟)  
**User Story**: "As a 리스크를 두려워하는 투자자, I want 내 가용 자본으로 살 수 있는 최선의 기축 아파트와 재개발 구역을 비교하기를, so that 실거주 가치와 투자 수익성 사이의 기회비용을 명확히 판단할 수 있다."

| Req ID | 요구사항 | Acceptance Criteria (Given/When/Then) | Priority | Source |
|---|---|---|---|---|
| REQ-FUNC-008 | 사용자의 가용 현금에 **LTV 기반 최대 대출액을 합산**하여, 해당 금액대의 기축 아파트를 **구별 최신 실거래가 DB**에서 우선순위에 따라 **3개 이상 자동 추천**해야 한다. | **Given** 사용자의 가용 현금이 '3억'일 때, **When** 1:1 대조 기능을 실행하면, **Then** '3억 + LTV 기반 최대 대출액(예: 6억)'인 9억 원대 아파트를 구별 최신 실거래가 DB에서 우선순위에 따라 **3개 이상** 자동 추천해야 한다. | Must | PRD §3 기능② AC1 |
| REQ-FUNC-009 | 재개발 구역의 미래 가치 산정 시, 시스템은 **동일 행정구(district) 내 신축 대장 단지**의 시세를 미래 Potential 가격으로 상정해야 한다. | **Given** 재개발 구역의 사업 단계가 초기일 때, **When** 수익성을 시뮬레이션하면, **Then** **동일 행정구(district) 내** 신축 대장 단지의 시세를 미래 Potential 가격으로 상정해야 한다. Prisma `where: { district: zone.district }` 텍스트 매칭으로 구현. | Must | PRD §3 기능② AC2 |
| REQ-FUNC-010 | 기축 아파트 비교 시, **21-22년 전고점 대비 현 실거래가 회복률(%)** 지표를 필수 표시해야 한다. | **Given** 기축 아파트가 비교군으로 선택되었을 때, **When** 대시보드에 표시되면, **Then** 21-22년 전고점 대비 현 실거래가 **회복률(%)** 지표가 반드시 표시되어야 한다. | Must | PRD §3 기능② AC2 |
| REQ-FUNC-011 | '리포트 생성' 버튼 클릭 시, **투자 구조, 주거 비용, 현금 흐름, 미래 가치** 항목을 포함한 심층 분석 비교표를 **0.5초 이내**로 렌더링해야 한다. | **Given** 비교 대상이 확정되었을 때, **When** '리포트 생성' 버튼을 누르면, **Then** 투자 구조, 주거 비용, 현금 흐름, 미래 가치 항목을 포함한 비교표가 **0.5초 이내**로 렌더링되어야 한다. | Must | PRD §3 기능② AC3 |
| REQ-FUNC-012 | 동일 행정구 내에 신축 대장 단지 데이터가 부재할 경우, 시스템은 **인접 행정구**로 자동 확장하여 매칭하고, 대시보드 UI 상단에 **확장 사유 툴팁**을 표시해야 한다. | **Given** 선택 구역의 동일 행정구 내에 신축 대장 단지 데이터가 없을 때, **When** 미래 잠재 가격을 산정하려 하면, **Then** 시스템은 **인접 행정구**로 자동 확장 매칭하고, 툴팁 *"동일 행정구 내 데이터 부재로 인접 행정구의 대장 단지를 기준으로 산정했습니다"*를 명시해야 한다. | Must | PRD §3 기능② AC4 |
| REQ-FUNC-013 | LTV 합산 금액으로도 최소 기축 아파트 매수가 불가능한 경우, **안내 메시지**와 **예산 슬라이더 UI**를 제공해야 한다. | **Given** 가용 현금 + LTV 합산 금액이 최저가 기축 아파트 매수에 미달할 경우, **When** 1:1 대조를 실행하면, **Then** "현재 예산으로는 비교 가능한 기축 아파트가 없습니다. 목표 예산을 상향해 시뮬레이션 해보세요"와 함께 **예산 슬라이더 UI**를 노출해야 한다. | Must | PRD §3 기능② AC5 |
| REQ-FUNC-014 | 사용자는 시스템 자동 추천 외에 **비교 대상 신축 아파트를 직접 검색·변경**할 수 있는 '비교군 커스텀 편집 기능'을 대시보드 내에서 사용할 수 있어야 한다. | **Given** 대시보드에 자동 추천된 비교군이 표시된 상태에서, **When** 사용자가 '비교군 편집' 버튼을 클릭하면, **Then** 신축 아파트를 직접 검색하여 비교 대상을 변경할 수 있는 편집 UI가 노출되어야 한다. | Should | PRD §7.2 리스크 대응책 3 |

#### 4.1.3 기능 ③: B2B 검증 매물 연동 - O2O Verified

**Source**: PRD §3 기능③ User Story (이지혜/박성호 타겟)  
**User Story**: "As a 정보 신뢰를 중시하는 매수자(및 중개사), I want 락인된 현지 중개사가 보증하는 매물에 Verified 뱃지가 표시되기를, so that 허위 매물 여부를 의심하지 않고 거래(브리핑)할 수 있다."

| Req ID | 요구사항 | Acceptance Criteria (Given/When/Then) | Priority | Source |
|---|---|---|---|---|
| REQ-FUNC-015 | B2B 중개사가 매물 정보(권리가액, P)를 입력하면, **플랫폼 교차검증 로직**을 통과한 매물에 **1초 이내에 Verified 뱃지**를 활성화해야 한다. | **Given** B2B 중개사가 **시크릿 패스코드 인증 후** 매물 정보를 입력/수정할 때, **When** 권리가액과 P 데이터를 기입하면, **Then** 교차검증 로직을 통과한 매물에 **1초 이내** Verified 뱃지 DB 상태값이 활성화되어야 한다. | Must | PRD §3 기능③ AC1 |
| REQ-FUNC-016 | B2C 유저 매물 리스트에서 **Verified 뱃지 매물을 일반 매물보다 상단에 우선 고정 노출**해야 한다. | **Given** B2C 유저가 매물 리스트를 스크롤할 때, **When** Verified 뱃지가 달린 매물이 존재하면, **Then** 해당 매물은 일반 매물보다 **상단에 우선 고정 노출**되어야 한다. | Must | PRD §3 기능③ AC2 |
| REQ-FUNC-017 | B2B 브리핑 모드에서 **민감한 공급자 정보(소유주 연락처 등)를 UI 마스킹** 처리하고, 고객향 시뮬레이션 데이터만 100% 가시성으로 노출해야 한다. | **Given** 중개사가 `/(b2b)/briefing/[zoneId]` 경로로 접속할 때, **When** 고객 브리핑용 UI를 활성화하면, **Then** 민감한 공급자 정보는 **프론트엔드 UI에서 `010-****-1234` 형태로 마스킹 렌더링** 처리되고 고객향 시뮬레이션 데이터만 **100% 가시성**으로 노출되어야 한다. | Must | PRD §3 기능③ AC3 |
| REQ-FUNC-018 | 매물 호가가 주변 실거래가 대비 **±30% 범위를 벗어나는 이상치**일 경우, **DB 저장을 즉각 차단**하고 에러 메시지를 표시해야 한다. | **Given** B2B 중개사가 매물 정보를 입력할 때, **When** 주변 실거래가 대비 오차율이 ±30% 범위를 벗어난 이상치를 입력하고 저장을 시도하면, **Then** DB 저장이 **즉각 차단**되고, 입력 필드 하단에 붉은색 *"정상 범위를 벗어난 호가입니다. 오타를 확인해 주세요."* 에러 메시지가 렌더링되어야 한다. | Must | PRD §3 기능③ AC4 |
| REQ-FUNC-019 | **시크릿 패스코드 불일치** 상태에서 매물 등록 시도 시, **입력 폼을 비활성화(Disabled)**하고 **접근 거부 안내**를 노출해야 한다. | **Given** B2B 중개사가 매물 등록을 시도할 때, **When** 시크릿 패스코드가 환경 변수(`process.env.SECRET_B2B`)와 불일치하면, **Then** 입력 폼이 **Disabled** 처리되고 "유효하지 않은 접근 코드입니다. 관리자에게 문의하세요" **안내 메시지**가 노출되어야 한다. | Must | PRD §3 기능③ AC5 |
| REQ-FUNC-020 | 데이터 면책 조항 표시: 역산 결과 화면에 **"본 데이터는 국토부 실거래가 및 동일 행정구 기준이며, 현장 호가와 다를 수 있습니다"** 면책 조항을 고정 노출해야 한다. | **Given** 사용자가 역산 결과 화면 또는 대시보드를 조회할 때, **When** 데이터가 화면에 렌더링되면, **Then** 면책 조항이 **Layout Component 하단에 고정 노출**되어야 한다. | Must | PRD §7.2 리스크 대응책 2 |

### 4.2 Non-Functional Requirements

#### 4.2.1 Performance (성능)

| Req ID | 요구사항 | 측정 기준 | Priority | Source |
|---|---|---|---|---|
| REQ-NF-001 | 역산 알고리즘 API 응답 시간 | 동시 접속자(VU) 1,000명, 초당 트랜잭션(TPS) 500 부하 환경에서 **p95 응답 속도 ≤ 1.5초**. Vercel Serverless Cold Start 발생 시 Edge Runtime 또는 Warm-up 요청으로 대응 | Must | PRD §5 성능 |
| REQ-NF-002 | 대규모 구역 데이터 로딩 최적화 | 1,000개 이상 구역 데이터 맵/리스트 교차 로딩 시 **Pagination 또는 Lazy Loading 적용**하여 초기 로딩 메모리 부하 최소화 | Must | PRD §5 성능 |
| REQ-NF-003 | 단일 검색창 랜딩 렌더링 속도 | 앱 초기 랜딩 화면의 단일 가용 현금 입력창이 **RSC SSR로 1초 이내** 렌더링 완료 | Must | PRD §3 기능①④ AC1 |
| REQ-NF-004 | 심층 분석 리포트 렌더링 속도 | 1:1 대조 비교표가 **RSC Streaming으로 0.5초 이내**로 렌더링 | Must | PRD §3 기능② AC3 |
| REQ-NF-005 | Verified 뱃지 활성화 속도 | 교차검증 통과 후 Verified 뱃지 DB 상태값 활성화 **1초 이내** 완료 | Must | PRD §3 기능③ AC1 |

#### 4.2.2 Availability & Reliability (가용성 및 신뢰성)

| Req ID | 요구사항 | 측정 기준 | Priority | Source |
|---|---|---|---|---|
| REQ-NF-006 | 시스템 월 가용성 | **SLA ≥ 99.9%** (월간 다운타임 ≤ 43.2분). Vercel 플랫폼 기본 가용성으로 충족 | Must | PRD §5 신뢰성 |
| REQ-NF-007 | 외부 API 장애 시 Fallback | 국토부 API 연동 실패 시, **Supabase DB 내 마지막 성공 적재 데이터**를 화면에 제공하고 'Fallback' 상태를 UI에 명시. **수동 CSV 업로드(Plan B)로 데이터 갱신 가능** | Must | PRD §5 신뢰성 |
| REQ-NF-008 | RPO (Recovery Point Objective) | 장애 발생 시 데이터 손실 허용 범위: **RPO ≤ 1시간** | Should | PRD §5 신뢰성 |
| REQ-NF-009 | RTO (Recovery Time Objective) | 장애 발생 후 서비스 복구 시간: **RTO ≤ 30분** | Should | PRD §5 신뢰성 |

#### 4.2.3 Security (보안)

> Spec-Down ③⑤에 따라 AES-256 및 Middleware RBAC가 제거되고, UI 마스킹 + RLS + 패스코드로 대체됨.

| Req ID | 요구사항 | 측정 기준 | Priority | Source |
|---|---|---|---|---|
| REQ-NF-010 | B2B 민감 데이터 보호 | 현장 매물 데이터(소유주 정보, 동호수 등)를 **Supabase RLS(Row Level Security)** 정책으로 보호. 프론트엔드에서는 **UI 마스킹 렌더링(`010-****-1234`)** 처리 | Must | PRD §5 보안 |
| REQ-NF-011 | 외부 크롤링 봇 차단 | **Vercel Firewall + Cloudflare** 설정으로 외부 크롤링 봇 접근 차단 | Must | PRD §5 보안 |
| REQ-NF-012 | 패스코드 기반 접근 제어 | B2C 유저는 비로그인 전면 개방. B2B 중개사와 Admin은 **환경 변수 기반 시크릿 패스코드** 검증으로 접근 제어. B2B 브리핑 모드에서 민감 정보 UI 마스킹 | Must | PRD §3 기능③ AC3 |
| REQ-NF-013 | 전송 구간 암호화 | 모든 클라이언트-서버 간 통신에 **Vercel 자동 HTTPS (TLS 1.2 이상)** 적용 | Must | PRD §5 보안 |

#### 4.2.4 Monitoring & Alerting (모니터링 및 알림)

| Req ID | 요구사항 | 측정 기준 | Priority | Source |
|---|---|---|---|---|
| REQ-NF-014 | 역산 엔진 API Latency 모니터링 | **p90 Latency가 5분 이상 연속으로 2.0초를 초과**할 경우, Vercel Logs 기반 모니터링 + **Slack Webhook → #dev-alert** 채널로 경고 발송 | Must | PRD §5 모니터링 |
| REQ-NF-015 | 퍼널 드롭률 알림 | `Input_Cash_Amount` → `View_Filtered_Result` 단계의 드롭률이 이전 7일 평균 대비 **15%p 이상 급증(Spike)**할 경우, **Slack Webhook**을 통해 담당 PM·엔지니어에게 Critical 알림 발송 | Must | PRD §5 모니터링 |

#### 4.2.5 Scalability & Maintainability (확장성 및 유지보수성)

| Req ID | 요구사항 | 측정 기준 | Priority | Source |
|---|---|---|---|---|
| REQ-NF-016 | LTV/DSR 정책 파라미터화 | LTV/DSR 산출 로직을 하드코딩하지 않고 **어드민 패널(`/(admin)/ltv-policy`)에서 Server Action으로 즉시 수정·배포 가능**한 구조. **Admin 패스코드 인증 후 접근** | Must | PRD §7.2 리스크 대응책 1 |
| REQ-NF-017 | Curated DB 주간 업데이트 운영 | 구별·금액대별 대표 아파트 실거래가 데이터를 운영팀이 `/(admin)/curated-db` 경로에서 **주 1회 수동/반자동 업데이트** 가능한 관리 인터페이스 제공. **Supabase 대시보드 CSV Import 병행 가능** | Must | PRD §6 데이터 |
| REQ-NF-018 | 외부 API 배치 수집 안정성 | 국토부 실거래가 API Rate Limit을 고려한 **Vercel Cron Jobs(`/api/cron/batch-molit`) 기반 일 1회 배치 수집 시도**. 배치 실패 시 재시도 로직 포함. **3회 재시도 후에도 실패 시 Slack 경고 + 운영자 수동 CSV 업로드(Plan B)로 전환** | Must | PRD §6 API |

#### 4.2.6 KPI 기반 비기능 요구사항 (Desired Outcome)

| Req ID | 요구사항 | 측정 기준 | Priority | Source |
|---|---|---|---|---|
| REQ-NF-019 | 정보 탐색 시간 단축 | 사용자의 타겟 구역 탐색 시간을 기존 주 15시간에서 **1.5시간 이내**로 단축 (90% 단축) | Must | PRD §1 목표 |
| REQ-NF-020 | 허위매물 오프라인 헛걸음 제로화 | Verified 매물 기반으로 허위매물 기인 오프라인 헛걸음 비율 **0%** 달성 | Must | PRD §1 목표 |
| REQ-NF-021 | B2B 브리핑 성공률 향상 | B2B 중개사의 진성 매수자 브리핑 성공률 **기존 대비 3배** 상승 | Should | PRD §1 목표 |
| REQ-NF-022 | 북극성 KPI: 가용 현금 쿼리 검색 완료율 | `View_Landing_Page` → `Input_Cash_Amount` → `View_Filtered_Result_List` 퍼널 도달률 **65%** 달성 (주간 측정, Amplitude) | Must | PRD §1 북극성 KPI |
| REQ-NF-023 | 보조 KPI 1: Verified 뱃지 매물 CTR | `Click_Verified_Listing` / `Impression_All_Listings` = **40%** 달성 (주간 측정, Mixpanel/GA4) | Should | PRD §1 보조 KPI 1 |
| REQ-NF-024 | 보조 KPI 2: 1:1 대조 대시보드 체류 시간 | `Enter_1vs1_Dashboard` ~ `Leave_1vs1_Dashboard` Time on Page = **평균 3분 이상** (월간 측정) | Should | PRD §1 보조 KPI 2 |
| REQ-NF-025 | 실투자금 오차율 통제 | 분담금 산출 오차율 **±5% 이내**로 통제 | Must | PRD §4 차별 가치 |

#### 4.2.7 MVP 인프라 비용 제약 (Infrastructure Cost Constraint)

> Spec-Down ④에 따라 Vercel KV 제거로 무료 한도 초과 위험을 원천 차단.

| Req ID | 요구사항 | 제약 기준 | Priority | Source |
|---|---|---|---|---|
| REQ-NF-026 | MVP 월 인프라 비용 상한 | Closed Beta(100명) 기준 월 인프라 총비용 **0원~최대 100,000원** 이내 운영 | Must | PRD §8.1 롤아웃 |
| REQ-NF-027 | 무료 Tier 우선 활용 | DB, 모니터링, 분석 도구는 **무료 Tier 우선 선택**. 무료 한도 초과 예상 시에만 최소 유료 Tier 채택 | Must | PRD §8.1 롤아웃 |
| REQ-NF-028 | Vercel 플랫폼 단일화 | C-TEC-007에 따라 **배포, 호스팅, Cron, Analytics를 Vercel 플랫폼으로 단일 관리**하여 운영 복잡도와 비용 최소화 | Should | PRD §8.1, C-TEC-007 |

---

## 5. Traceability Matrix

| Story / Feature Source | Req ID | 요구사항 요약 | Test Case ID |
|---|---|---|---|
| PRD §3 기능①④ Story | REQ-FUNC-001 | 단일 가용 현금 입력창 랜딩 (1초 이내 렌더링) | TC-FUNC-001 |
| PRD §3 기능①④ AC2 | REQ-FUNC-002 | 역산 알고리즘 실행 및 결과 리스트 반환 (p95 ≤ 1.5초) | TC-FUNC-002 |
| PRD §3 기능①④ AC3 | REQ-FUNC-003 | 실투자금 오차율 ±5% 이내 표기 | TC-FUNC-003 |
| PRD §3 기능①④ AC4 | REQ-FUNC-004 | 매칭 0건 시 안내 + Lead Gen 버튼 | TC-FUNC-004 |
| PRD §3 기능①④ AC5 | REQ-FUNC-005 | 데이터 동기화 지연 시 안내 배너 + DB 최종 데이터 표시 | TC-FUNC-005 |
| PRD §6 계산 엔진 | REQ-FUNC-006 | LTV 정책 파라미터 변경 즉시 반영 | TC-FUNC-006 |
| PRD §3 기능①④ AC4 | REQ-FUNC-007 | Lead Gen 알림 구독 등록 | TC-FUNC-007 |
| PRD §3 기능② AC1 | REQ-FUNC-008 | LTV 기반 기축 아파트 3개 이상 자동 추천 | TC-FUNC-008 |
| PRD §3 기능② AC2 | REQ-FUNC-009 | **동일 행정구 텍스트 매칭** 신축 대장 단지 미래 가치 산정 | TC-FUNC-009 |
| PRD §3 기능② AC2 | REQ-FUNC-010 | 전고점 대비 회복률(%) 지표 표시 | TC-FUNC-010 |
| PRD §3 기능② AC3 | REQ-FUNC-011 | 심층 분석 비교표 0.5초 이내 렌더링 | TC-FUNC-011 |
| PRD §3 기능② AC4 | REQ-FUNC-012 | **동일 행정구 → 인접 행정구** 자동 확장 매칭 + 툴팁 | TC-FUNC-012 |
| PRD §3 기능② AC5 | REQ-FUNC-013 | LTV 미달 시 안내 + 예산 슬라이더 UI | TC-FUNC-013 |
| PRD §7.2 리스크 대응책 3 | REQ-FUNC-014 | 비교군 커스텀 편집 기능 | TC-FUNC-014 |
| PRD §3 기능③ AC1 | REQ-FUNC-015 | Verified 뱃지 교차검증 1초 이내 활성화 | TC-FUNC-015 |
| PRD §3 기능③ AC2 | REQ-FUNC-016 | Verified 매물 상단 우선 고정 노출 | TC-FUNC-016 |
| PRD §3 기능③ AC3 | REQ-FUNC-017 | 브리핑 모드 민감 정보 **UI 마스킹 렌더링** | TC-FUNC-017 |
| PRD §3 기능③ AC4 | REQ-FUNC-018 | 이상치 호가 DB 저장 차단 + 에러 메시지 | TC-FUNC-018 |
| PRD §3 기능③ AC5 | REQ-FUNC-019 | **패스코드 불일치** 시 입력 폼 Disabled + 안내 | TC-FUNC-019 |
| PRD §7.2 리스크 대응책 2 | REQ-FUNC-020 | 면책 조항 고정 노출 | TC-FUNC-020 |
| PRD §5 성능 | REQ-NF-001 | VU 1,000 / TPS 500에서 p95 ≤ 1.5초 | TC-NF-001 |
| PRD §5 성능 | REQ-NF-002 | 1,000개 이상 구역 Pagination/Lazy Loading | TC-NF-002 |
| PRD §3 기능①④ AC1 | REQ-NF-003 | RSC SSR 랜딩 렌더링 1초 이내 | TC-NF-003 |
| PRD §3 기능② AC3 | REQ-NF-004 | RSC Streaming 리포트 렌더링 0.5초 이내 | TC-NF-004 |
| PRD §3 기능③ AC1 | REQ-NF-005 | Verified 뱃지 1초 이내 활성화 | TC-NF-005 |
| PRD §5 신뢰성 | REQ-NF-006 | SLA ≥ 99.9% (Vercel) | TC-NF-006 |
| PRD §5 신뢰성 | REQ-NF-007 | 외부 API 장애 **DB Fallback + 수동 업로드 Plan B** | TC-NF-007 |
| PRD §5 신뢰성 | REQ-NF-008 | RPO ≤ 1시간 | TC-NF-008 |
| PRD §5 신뢰성 | REQ-NF-009 | RTO ≤ 30분 | TC-NF-009 |
| PRD §5 보안 | REQ-NF-010 | **RLS + UI 마스킹** 민감 데이터 보호 | TC-NF-010 |
| PRD §5 보안 | REQ-NF-011 | Vercel Firewall + Cloudflare 봇 차단 | TC-NF-011 |
| PRD §3 기능③ AC3 | REQ-NF-012 | **패스코드 기반** 접근 제어 | TC-NF-012 |
| PRD §5 보안 | REQ-NF-013 | Vercel 자동 HTTPS (TLS 1.2+) | TC-NF-013 |
| PRD §5 모니터링 | REQ-NF-014 | p90 Latency 경고 (Vercel Logs + Slack) | TC-NF-014 |
| PRD §5 모니터링 | REQ-NF-015 | 퍼널 드롭률 Critical 알림 (Slack Webhook) | TC-NF-015 |
| PRD §7.2 리스크 대응책 1 | REQ-NF-016 | LTV/DSR 파라미터화 (Admin Server Action + 패스코드) | TC-NF-016 |
| PRD §6 데이터 | REQ-NF-017 | Curated DB 주간 업데이트 인터페이스 + CSV Import | TC-NF-017 |
| PRD §6 API | REQ-NF-018 | Vercel Cron 배치 시도 + 수동 업로드 Plan B | TC-NF-018 |
| PRD §1 목표 | REQ-NF-019 | 탐색 시간 90% 단축 | TC-NF-019 |
| PRD §1 목표 | REQ-NF-020 | 헛걸음 비율 0% | TC-NF-020 |
| PRD §1 목표 | REQ-NF-021 | 브리핑 성공률 3배 향상 | TC-NF-021 |
| PRD §1 북극성 KPI | REQ-NF-022 | 쿼리 검색 완료율 65% | TC-NF-022 |
| PRD §1 보조 KPI 1 | REQ-NF-023 | Verified 매물 CTR 40% | TC-NF-023 |
| PRD §1 보조 KPI 2 | REQ-NF-024 | 대시보드 체류 3분 이상 | TC-NF-024 |
| PRD §4 차별 가치 | REQ-NF-025 | 오차율 ±5% 이내 | TC-NF-025 |
| PRD §8.1 롤아웃 | REQ-NF-026 | MVP 월 비용 0~10만 원 | TC-NF-026 |
| PRD §8.1 롤아웃 | REQ-NF-027 | 무료 Tier 우선 활용 | TC-NF-027 |
| PRD §8.1, C-TEC-007 | REQ-NF-028 | Vercel 플랫폼 단일 관리 | TC-NF-028 |

---

## 6. Appendix

### 6.1 API Endpoint List

> API-10(지자체 크롤링 배치)은 Spec-Down ①에 따라 제거됨.

| API ID | Endpoint / 모듈 | Method | Request Body (주요 필드) | Response Body (주요 필드) | 설명 | 구현 방식 |
|---|---|---|---|---|---|---|
| API-01 | `app/actions/reverse-filter.ts` | Server Action | `{ cash: number, options?: { include_tax: boolean, loan_preference: string } }` | `{ zones: [{ zone_id, zone_name, estimated_investment_range, match_score }], total_count: number, data_synced_at: datetime }` | 가용 현금 기반 역산 필터링. DB 직접 조회 | Server Action |
| API-02 | `/api/v1/b2b/listing` | POST | `{ zone_id: string, property_type: string, asking_price: number, premium: number, rights_value: number, passcode: string }` | `{ listing_id: string, is_verified: boolean, created_at: datetime }` | B2B 중개사 매물 등록. **패스코드 검증 후 처리** | Route Handler |
| API-02 | `/api/v1/b2b/listing/[id]` | PUT | `{ asking_price?: number, premium?: number, status?: string, passcode: string }` | `{ listing_id: string, is_verified: boolean, updated_at: datetime }` | B2B 중개사 매물 수정. **패스코드 검증 후 처리** | Route Handler |
| API-03 | `app/actions/comparison.ts` | Server Action | `{ zone_id: string, cash: number }` | `{ redevelopment: { zone_detail, potential_price, bluechip_ref }, existing_apartments: [{ apt_name, price, recovery_rate, ltv_amount }], district_expanded: boolean }` | 1:1 대조 대시보드. **동일 행정구 텍스트 매칭** | Server Action |
| API-04 | `app/actions/comparison.ts` | Server Action | `{ zone_id: string, apt_ids: string[], cash: number }` | `{ report: { investment_structure, housing_cost, cash_flow, future_value }, generated_at: datetime }` | 심층 분석 리포트 생성 | Server Action |
| API-05 | `/api/v1/zones` | GET | Query: `?page=1&size=20&stage=*` | `{ zones: [{ zone_id, name, stage, total_units, ratio, avg_rights_value }], pagination: {} }` | 구역 정보 목록 조회 | Route Handler |
| API-06 | `/api/v1/listings` | GET | Query: `?zone_id=xxx&verified_first=true&page=1` | `{ listings: [{ listing_id, type, investment_amount, premium, is_verified }], pagination: {} }` | 매물 목록 조회 (Verified 우선 정렬) | Route Handler |
| API-07 | `app/actions/admin.ts` | Server Action | `{ tier_1_max: number, tier_2_max: number, tier_3_max: number, thresholds: {}, passcode: string }` | `{ updated: boolean, effective_at: datetime }` | LTV/DSR 정책 변수 수정. **Admin 패스코드 검증** | Server Action |
| API-08 | `app/actions/lead.ts` | Server Action | `{ user_id: string, budget: number, regions?: string[] }` | `{ subscription_id: string, status: "active" }` | 예산 내 매물 출현 알림 구독 | Server Action |
| API-09 | `/api/cron/batch-molit` | GET | Vercel Cron 트리거 (Query: `district_code, contract_ym`) | `{ items: [{ apt_name, price, area, contract_date }] }` | 실거래가 데이터 배치 수집 시도. **실패 시 수동 업로드 Plan B** | Route Handler (Cron) |

### 6.2 Entity & Data Model

> C-TEC-003에 따라 Prisma ORM으로 스키마를 관리한다. 로컬 개발: SQLite, 배포: Supabase(PostgreSQL).
> Spec-Down ②⑤에 따라 PostGIS 확장 미사용, AES-256 암호화 필드가 평문 + RLS 보호로 변경됨.

#### 6.2.1 User (사용자)

| Field | Type | Constraints | Description |
|---|---|---|---|
| `user_id` | UUID | PK, NOT NULL | 사용자 고유 식별자 |
| `role` | ENUM | NOT NULL, {'B2C', 'B2B', 'ADMIN'} | 역할 (패스코드 검증 기반 구분) |
| `available_cash` | BIGINT | NULL | 가용 예산 (KRW) |
| `interested_regions` | TEXT[] | NULL | 관심 지역 목록 |
| `loan_preference` | BOOLEAN | DEFAULT false | 대출 선호 여부 |
| `created_at` | TIMESTAMP | NOT NULL | 생성일시 |
| `updated_at` | TIMESTAMP | NOT NULL | 수정일시 |

#### 6.2.2 Zone (구역)

| Field | Type | Constraints | Description |
|---|---|---|---|
| `zone_id` | UUID | PK, NOT NULL | 구역 고유 식별자 |
| `name` | VARCHAR(200) | NOT NULL | 구역명 |
| `district` | VARCHAR(100) | NOT NULL | **행정구 (텍스트 매칭 기준 필드)** |
| `stage` | ENUM | NOT NULL, 8단계 | 사업 단계 (기본계획수립→관리처분인가 등 8단계) |
| `total_units` | INTEGER | NULL | 총 세대수 |
| `estimated_ratio` | DECIMAL(5,2) | NULL | 예상 비례율 (%) |
| `avg_rights_value` | BIGINT | NULL | 평균 권리가액 예상치 (KRW) |
| `latitude` | DECIMAL(10,7) | NULL | 위도 (참고용 저장, 공간 쿼리 미사용) |
| `longitude` | DECIMAL(10,7) | NULL | 경도 (참고용 저장, 공간 쿼리 미사용) |
| `data_source` | VARCHAR(50) | NOT NULL | 데이터 출처 (수동업로드/국토부API/B2B) |
| `last_synced_at` | TIMESTAMP | NOT NULL | 최종 동기화 일시 |
| `created_at` | TIMESTAMP | NOT NULL | 생성일시 |
| `updated_at` | TIMESTAMP | NOT NULL | 수정일시 |

#### 6.2.3 Listing (매물)

> Spec-Down ⑤: `owner_contact`, `unit_number` 필드에서 AES-256 암호화 제거. **평문 저장 + Supabase RLS 정책으로 B2B 등록자 본인과 Admin만 원본 조회 가능**. 프론트엔드에서는 UI 마스킹 렌더링.

| Field | Type | Constraints | Description |
|---|---|---|---|
| `listing_id` | UUID | PK, NOT NULL | 매물 고유 식별자 |
| `zone_id` | UUID | FK → Zone, NOT NULL | 소속 구역 |
| `agent_id` | UUID | FK → User (B2B), NULL | 등록 중개사 |
| `property_type` | ENUM | NOT NULL, {'뚜껑', '다세대', '빌라', '기타'} | 물건 유형 |
| `asking_price` | BIGINT | NOT NULL | 호가 (KRW) |
| `actual_investment` | BIGINT | NULL | 실투자금 (호가 - 대출 등) |
| `premium` | BIGINT | NULL | P (프리미엄, KRW) |
| `rights_value` | BIGINT | NULL | 권리가액 (KRW) |
| `is_verified` | BOOLEAN | DEFAULT false | Verified 뱃지 여부 |
| `verified_at` | TIMESTAMP | NULL | Verified 인증 일시 |
| `owner_contact` | VARCHAR(200) | NULL, **RLS 보호** | 소유주 연락처 (평문 저장, RLS로 접근 제어) |
| `unit_number` | VARCHAR(50) | NULL, **RLS 보호** | 동호수 (평문 저장, RLS로 접근 제어) |
| `status` | ENUM | DEFAULT 'active', {'active', 'sold', 'withdrawn'} | 매물 상태 |
| `created_at` | TIMESTAMP | NOT NULL | 생성일시 |
| `updated_at` | TIMESTAMP | NOT NULL | 수정일시 |

#### 6.2.4 Curated_Actual_Price_DB (구별 실거래가 큐레이션)

| Field | Type | Constraints | Description |
|---|---|---|---|
| `curated_id` | UUID | PK, NOT NULL | 큐레이션 항목 고유 식별자 |
| `district` | VARCHAR(100) | NOT NULL | 행정구 |
| `price_tier` | VARCHAR(50) | NOT NULL | 금액대 (예: "9억대", "12억대") |
| `apartment_name` | VARCHAR(200) | NOT NULL | 대표 아파트명 |
| `latest_actual_price` | BIGINT | NOT NULL | 최신 실거래가 (KRW) |
| `peak_price_2122` | BIGINT | NULL | 21-22년 전고점 (KRW) |
| `recovery_rate` | DECIMAL(5,2) | NULL | 전고점 대비 회복률 (%) |
| `area_sqm` | DECIMAL(7,2) | NOT NULL | 전용면적 (㎡) |
| `last_updated_by` | UUID | FK → User (ADMIN) | 최종 업데이트 관리자 |
| `updated_at` | TIMESTAMP | NOT NULL | 최종 업데이트 일시 |

#### 6.2.5 Bluechip_Reference_Price (신축 대장 단지 기준가)

> Spec-Down ②: `distance_km` 필드는 참고용으로 유지하되, 매칭 기준은 **`district` 텍스트 일치**로 변경.

| Field | Type | Constraints | Description |
|---|---|---|---|
| `bluechip_id` | UUID | PK, NOT NULL | 기준가 항목 고유 식별자 |
| `zone_id` | UUID | FK → Zone | 연관 재개발 구역 |
| `apartment_name` | VARCHAR(200) | NOT NULL | 신축 대장 아파트명 |
| `district` | VARCHAR(100) | NOT NULL | **행정구 (텍스트 매칭 기준 필드)** |
| `distance_km` | DECIMAL(4,1) | NULL | 구역 중심부로부터 거리 (km, 참고용) |
| `area_sqm` | DECIMAL(7,2) | NOT NULL | 평형별 전용면적 (㎡) |
| `actual_price` | BIGINT | NOT NULL | 최신 실거래가 (KRW) |
| `updated_at` | TIMESTAMP | NOT NULL | 최종 업데이트 일시 |

#### 6.2.6 LTV_Policy (LTV 정책 변수)

| Field | Type | Constraints | Description |
|---|---|---|---|
| `policy_id` | UUID | PK, NOT NULL | 정책 고유 식별자 |
| `tier_label` | VARCHAR(50) | NOT NULL | 구간 명칭 (예: "15억 이하") |
| `price_threshold_min` | BIGINT | NOT NULL | 가격 하한 (KRW) |
| `price_threshold_max` | BIGINT | NOT NULL | 가격 상한 (KRW) |
| `max_loan_amount` | BIGINT | NOT NULL | 최대 대출 가능액 (KRW) |
| `effective_from` | TIMESTAMP | NOT NULL | 정책 적용 시작일 |
| `updated_by` | UUID | FK → User (ADMIN) | 수정 관리자 |
| `updated_at` | TIMESTAMP | NOT NULL | 수정일시 |

#### 6.2.7 Lead_Alert_Subscription (매물 출현 알림 구독)

| Field | Type | Constraints | Description |
|---|---|---|---|
| `subscription_id` | UUID | PK, NOT NULL | 구독 고유 식별자 |
| `user_id` | UUID | FK → User, NOT NULL | 구독 사용자 |
| `budget` | BIGINT | NOT NULL | 알림 기준 예산 (KRW) |
| `target_regions` | TEXT[] | NULL | 알림 대상 지역 |
| `status` | ENUM | DEFAULT 'active', {'active', 'paused', 'cancelled'} | 구독 상태 |
| `created_at` | TIMESTAMP | NOT NULL | 구독 등록일시 |

#### 6.2.8 B2B_Partner (B2B 파트너 중개사)

> Spec-Down ③: 복잡한 인증 만료 관리 대신, **시크릿 패스코드 + 기본 파트너 정보 관리**로 단순화.

| Field | Type | Constraints | Description |
|---|---|---|---|
| `partner_id` | UUID | PK, NOT NULL | 파트너 고유 식별자 |
| `user_id` | UUID | FK → User, NOT NULL | 연결 사용자 계정 |
| `business_license_no` | VARCHAR(50) | NOT NULL, UNIQUE | 사업자등록번호 |
| `partner_name` | VARCHAR(100) | NOT NULL | 중개사 상호명 |
| `coverage_zones` | TEXT[] | NULL | 담당 거점 구역 |
| `is_active` | BOOLEAN | DEFAULT true | 활성 상태 (Admin이 수동 관리) |
| `created_at` | TIMESTAMP | NOT NULL | 등록일시 |
| `updated_at` | TIMESTAMP | NOT NULL | 수정일시 |

#### 6.2.9 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    User ||--o{ Listing : "registers (B2B agent)"
    User ||--o| B2B_Partner : "has partner profile"
    User ||--o{ Lead_Alert_Subscription : "subscribes"
    User ||--o{ Curated_Actual_Price_DB : "updates (Admin)"
    User ||--o{ LTV_Policy : "modifies (Admin)"

    Zone ||--o{ Listing : "contains"
    Zone ||--o{ Bluechip_Reference_Price : "has nearby bluechip (same district)"

    User {
        UUID user_id PK
        ENUM role "B2C, B2B, ADMIN"
        BIGINT available_cash
        BOOLEAN loan_preference
    }

    Zone {
        UUID zone_id PK
        VARCHAR name
        VARCHAR district "텍스트 매칭 기준"
        ENUM stage "8 stages"
        INTEGER total_units
        DECIMAL estimated_ratio
        BIGINT avg_rights_value
        DECIMAL latitude "참고용"
        DECIMAL longitude "참고용"
    }

    Listing {
        UUID listing_id PK
        UUID zone_id FK
        UUID agent_id FK
        ENUM property_type
        BIGINT asking_price
        BIGINT premium
        BIGINT rights_value
        BOOLEAN is_verified
        VARCHAR owner_contact "RLS 보호"
        VARCHAR unit_number "RLS 보호"
        ENUM status
    }

    Curated_Actual_Price_DB {
        UUID curated_id PK
        VARCHAR district
        VARCHAR price_tier
        VARCHAR apartment_name
        BIGINT latest_actual_price
        BIGINT peak_price_2122
        DECIMAL recovery_rate
    }

    Bluechip_Reference_Price {
        UUID bluechip_id PK
        UUID zone_id FK
        VARCHAR apartment_name
        VARCHAR district "텍스트 매칭 기준"
        DECIMAL distance_km "참고용"
        BIGINT actual_price
    }

    LTV_Policy {
        UUID policy_id PK
        VARCHAR tier_label
        BIGINT price_threshold_min
        BIGINT price_threshold_max
        BIGINT max_loan_amount
        UUID updated_by FK
    }

    Lead_Alert_Subscription {
        UUID subscription_id PK
        UUID user_id FK
        BIGINT budget
        ENUM status
    }

    B2B_Partner {
        UUID partner_id PK
        UUID user_id FK
        VARCHAR business_license_no "UNIQUE"
        VARCHAR partner_name
        BOOLEAN is_active
    }
```

### 6.3 Detailed Interaction Models (상세 시퀀스 다이어그램)

#### 6.3.1 역방향 필터링 전체 흐름 (상세)

> Vercel KV 제거 → Supabase DB 직접 조회. `last_synced_at` 기반 데이터 신선도 안내.

```mermaid
sequenceDiagram
    participant U as B2C User (비로그인)
    participant RSC as RSC Page<br/>/(b2c)/search
    participant CC as Client Component<br/>(CashInput + ResultList)
    participant SA as Server Action<br/>(reverse-filter.ts)
    participant DB as Supabase (Prisma)
    participant AMP as Amplitude
    
    U->>RSC: 앱 접속 (초기 랜딩)
    RSC->>RSC: SSR 렌더링 (≤ 1초)
    RSC-->>U: 단일 가용 현금 입력창 HTML 반환
    CC->>AMP: Event: View_Landing_Page
    
    U->>CC: 가용 현금 입력 (예: 300,000,000 KRW)
    CC->>AMP: Event: Input_Cash_Amount {amount: 300000000}
    CC->>SA: reverseFilter({cash: 300000000})
    
    SA->>DB: Prisma: LTV 정책 변수 조회
    DB-->>SA: 정책 반환 {tier_1: 600000000, ...}
    
    SA->>SA: 취득세 산출
    SA->>SA: 이주비 대출 역산
    SA->>SA: 필요 총투자금 계산
    
    SA->>DB: Prisma: Zone/Listing 필터링 쿼리
    DB-->>SA: 구역·매물 데이터 반환 + last_synced_at
    
    SA->>SA: 필요 총투자금 ≤ 가용 현금 필터링
    
    alt 매칭 결과 존재
        SA-->>CC: 매칭 구역/매물 데이터 (p95 ≤ 1.5초)
        CC->>CC: 예산 맞춤형 타겟 구역 리스트 렌더링
        CC->>CC: Layout 하단 면책 조항 고정 노출
        CC->>AMP: Event: View_Filtered_Result_List {count: N}
        
        alt last_synced_at 30일 초과
            CC->>CC: "이전 동기화 데이터 기준" 안내 배너 표시
        end
        
        CC-->>U: 결과 화면 표시
    else 매칭 결과 0건
        SA-->>CC: 빈 배열 반환
        CC->>CC: 진입 가능 구역 없음 안내 렌더링
        CC->>CC: Lead Gen 버튼 노출
        CC-->>U: 안내 화면 + Lead Gen 버튼
        
        opt 사용자가 Lead Gen 버튼 클릭
            U->>CC: Lead Gen 버튼 클릭
            CC->>SA: subscribeLeadAlert({budget, regions})
            SA->>DB: Prisma: 알림 구독 레코드 생성
            DB-->>SA: 등록 완료
            SA-->>CC: 구독 확인
            CC-->>U: 알림 등록 완료 피드백
        end
    end
```

#### 6.3.2 1:1 대조 대시보드 전체 흐름 (상세)

> PostGIS 반경 쿼리 제거 → **동일 행정구(district) Prisma Where 텍스트 매칭**.

```mermaid
sequenceDiagram
    participant U as B2C User
    participant RSC as RSC Page<br/>/(b2c)/comparison/[zoneId]
    participant CC as Client Component
    participant SA as Server Action<br/>(comparison.ts)
    participant DB as Supabase (Prisma)
    participant AMP as Amplitude
    
    U->>RSC: 역산 결과에서 특정 구역 선택
    RSC->>RSC: Parallel Route Loading UI 표시
    CC->>AMP: Event: Enter_1vs1_Dashboard {zone_id}
    CC->>SA: generateDashboard({zone_id, cash: 300000000})

    par 기축 아파트 비교군 매칭
        SA->>DB: Prisma: LTV 정책 조회 + 최대 매수 가능 금액 산출
        DB-->>SA: 최대 매수 가능 금액 (예: 900000000)
        SA->>DB: Prisma: Curated DB 구별 실거래가 매칭
        alt 매수 가능 기축 아파트 존재
            DB-->>SA: 기축 아파트 후보 3개 이상 반환
            SA->>SA: 전고점 대비 회복률 산출
        else 매수 불가 LTV 합산 미달
            DB-->>SA: 매칭 결과 0건
            SA-->>CC: 에러 Response
            CC->>CC: 비교 가능 기축 아파트 없음 안내
            CC->>CC: shadcn/ui Slider 예산 슬라이더 UI 노출
            CC-->>U: 안내 + 예산 슬라이더
        end
    and 재개발 미래 가치 산정
        SA->>DB: Prisma: WHERE district = zone.district (동일 행정구 텍스트 매칭)
        alt 동일 행정구 내 데이터 존재
            DB-->>SA: Bluechip Reference 데이터 반환
        else 동일 행정구 내 데이터 부재
            DB-->>SA: 빈 결과
            SA->>DB: Prisma: WHERE district IN (인접 행정구 목록)
            DB-->>SA: 확장 매칭 결과 반환
            SA->>SA: district_expanded 플래그 설정
        end
        SA->>SA: 예상 준공 시점 Potential 가격 확정
    end
    
    SA-->>CC: 대조 대시보드 데이터 반환
    CC->>CC: 기축 vs 재개발 1:1 대시보드 렌더링
    CC->>CC: Layout 하단 면책 조항 고정 노출
    
    alt district_expanded
        CC->>CC: 툴팁 "동일 행정구 내 데이터 부재, 인접 행정구 기준 산정" 표시
    end
    
    CC-->>U: 대시보드 화면 표시
    
    opt 비교군 커스텀 편집
        U->>CC: 비교군 편집 버튼 클릭
        CC->>CC: shadcn/ui Dialog 검색 편집 UI 노출
        U->>CC: 비교 대상 변경
        CC->>SA: generateDashboard({zone_id, cash, custom_apt_ids})
        Note over SA,DB: 위 플로우 반복
    end
    
    U->>CC: 리포트 생성 클릭
    CC->>SA: generateReport({zone_id, apt_ids, cash})
    SA->>SA: 투자 구조 분석
    SA->>SA: 주거 비용 산출
    SA->>SA: 현금 흐름 시뮬레이션
    SA->>SA: 미래 가치 비교
    SA-->>CC: 리포트 데이터 (RSC Streaming)
    CC->>CC: 비교표 렌더링 (0.5초 이내)
    CC-->>U: 심층 분석 비교표 화면 표시
    
    U->>CC: 대시보드 이탈
    CC->>AMP: Event: Leave_1vs1_Dashboard {duration_sec}
```

#### 6.3.3 B2B Verified 매물 등록 전체 흐름 (상세)

> Supabase Auth + Middleware RBAC 제거 → **시크릿 패스코드 검증**. AES-256 제거 → **평문 저장 + RLS 보호**.

```mermaid
sequenceDiagram
    participant B as B2B 중개사
    participant PG as Passcode Guard<br/>(Client Component)
    participant RSC as RSC Page<br/>/(b2b)/listing/new
    participant CC as Client Component<br/>(shadcn/ui Form + Zod)
    participant RH as Route Handler<br/>(/api/v1/b2b/listing)
    participant DB as Supabase (Prisma)
    
    B->>PG: /(b2b)/listing/new 접속
    PG->>PG: 시크릿 패스코드 입력 요구
    B->>PG: 패스코드 입력
    
    alt 패스코드 불일치 (process.env.SECRET_B2B)
        PG-->>B: "유효하지 않은 접근 코드입니다" 안내
        PG->>PG: 입력 폼 전체 Disabled 렌더링
    else 패스코드 일치
        PG-->>RSC: 통과
        RSC-->>CC: 매물 등록 입력 폼 활성화 렌더링
        
        B->>CC: 매물 정보 입력 (Zod 클라이언트 검증)
        B->>CC: 저장 클릭
        CC->>RH: POST /api/v1/b2b/listing
        
        RH->>DB: Prisma: 해당 구역 주변 실거래가 조회
        DB-->>RH: 주변 실거래가 데이터
        RH->>RH: 입력 호가 vs 주변 실거래가 오차율 계산
        
        alt 오차율 초과 이상치 (±30%)
            RH-->>CC: 400 Bad Request (검증 실패)
            CC->>CC: DB 저장 차단
            CC->>CC: 붉은색 에러 텍스트 렌더링
            CC-->>B: 정상 범위 벗어난 호가 안내
        else 오차율 정상 범위
            RH->>DB: Prisma: 매물 저장 (is_verified = true, 평문 저장 + RLS 보호)
            DB-->>RH: 저장 완료
            RH-->>CC: 201 Created
            CC-->>B: Verified 뱃지 활성화 확인 (1초 이내)
        end
    end
    
    opt 고객 브리핑 모드 전환
        B->>PG: /(b2b)/briefing/[zoneId] 접속
        PG->>PG: 패스코드 확인 (세션 유지)
        RSC->>RSC: Server Component에서 민감 정보 UI 마스킹 처리
        CC->>CC: 고객향 시뮬레이션 데이터 100% 가시성 렌더링
        CC-->>B: 브리핑 전용 화면
    end
```

#### 6.3.4 외부 데이터 배치 수집 흐름

> 지자체 크롤러 제거 → **국토부 API 배치 수집만 시도**. 실패 시 수동 업로드 Plan B.

```mermaid
sequenceDiagram
    participant CRON as Vercel Cron
    participant RH as Route Handler<br/>(/api/cron/batch-molit)
    participant MOLIT as 국토부 실거래가 API
    participant DB as Supabase (Prisma)
    participant SLK as Slack

    CRON->>RH: Cron 트리거 (일 1회)
    
    RH->>MOLIT: GET 실거래 데이터
    alt API 정상 응답 (10초 이내)
        MOLIT-->>RH: 실거래 데이터 반환
        RH->>DB: Prisma: 데이터 적재 Upsert + last_synced_at 갱신
        DB-->>RH: 적재 완료
        RH->>SLK: Webhook: 배치 수집 완료 메트릭 발송
    else API 호출 실패 또는 10초 타임아웃
        MOLIT-->>RH: Error / Timeout
        RH->>RH: 재시도 로직 최대 3회
        alt 재시도 성공
            MOLIT-->>RH: 데이터 반환
            RH->>DB: Prisma: 데이터 적재
        else 재시도 실패 (3회 모두)
            RH->>SLK: Webhook: "국토부 API 배치 수집 실패 - Plan B 수동 업로드 필요" 경고
            Note over DB: 기존 DB 데이터 유지 (last_synced_at 변경 없음)
            Note over SLK: Admin이 국토부 포털에서 엑셀 다운로드 후 Supabase CSV Import
        end
    end
```

### 6.4 Validation Plan (검증 계획)

#### 6.4.1 실험 1: 역방향 필터링 탐색 효율성 검증

| 항목 | 상세 |
|---|---|
| **가설** | 가용 현금 역방향 랜딩(B안)이 복잡한 지도 탐색(A안)보다 사용자 목적 달성 시간을 90% 단축시키고, 검색 완료율이 20%p 향상된다. |
| **실험 방법** | A/B 테스트 (n=100) + 벤치마크 사용성 테스트(UT). A그룹: 아실/호갱노노 앱 사용, B그룹: Navigator 앱 사용 |
| **태스크** | "내 예산(3억)에 맞는 타겟 구역 3곳 도출" |
| **성공 기준** | B그룹이 A그룹 평균 시간(약 3시간) 대비 **1.5분 이내** 도달 (**99% 단축**) |
| **측정 도구** | Amplitude 퍼널 분석, Task Time 측정 |
| **비즈니스 연결** | 태스크 시간 단축 검증 → 멀티호밍 유저 락인(Lock-in) 근거 → 핵심 WTP 유효성 입증 |

#### 6.4.2 실험 2: O2O Verified 매물 신뢰도 검증

| 항목 | 상세 |
|---|---|
| **가설** | Verified 뱃지 매물이 일반 매물 대비 사용자 CTR 및 오프라인 문의 전환율이 압도적으로 높다. |
| **실험 방법** | 앱 내 리스트 노출 대비 클릭 이벤트 비율(CTR) 로깅 분석 |
| **성공 기준** | 동일 구역 내 일반 매물 CTR(통상 5~10%) 대비, Verified 매물 CTR이 **40% 이상** 도달 |
| **측정 도구** | Mixpanel / GA4 (Click_Verified_Listing / Impression_All_Listings) |
| **비즈니스 연결** | Verified 매물 높은 CTR → B2B 디지털 브리핑 툴 채택 근거 → 공급자 스위칭 코스트 상승 → 데이터 무결성 방어 해자(Moat) 입증 |

### 6.5 System Modes and States (시스템 운영 모드 및 상태)

> Spec-Down ③에 따라 Supabase Auth + Middleware RBAC가 시크릿 패스코드로 변경됨.

| Mode ID | 모드명 | Route Group | 대상 역할 | 진입 조건 | 주요 기능 | 데이터 가시성 |
|---|---|---|---|---|---|---|
| MODE-01 | B2C 일반 모드 | `/(b2c)/*` | B2C 유저 | 앱 접속 **(비로그인, 인증 불필요)** | 가용 현금 역방향 필터, 매물 리스트 조회, 1:1 대조 대시보드, 리포트 생성 | Verified 매물 우선 노출, 민감 정보(소유주 연락처, 동호수) 비노출 |
| MODE-02 | B2B 매물 관리 모드 | `/(b2b)/*` | B2B 중개사 | **시크릿 패스코드(`process.env.SECRET_B2B`) 입력 일치** | 매물 등록/수정, 교차검증 결과 확인, Verified 뱃지 상태 관리 | 소유주 정보·동호수 등 민감 데이터 평문 접근 가능 (RLS 허용 범위) |
| MODE-03 | B2B 고객 브리핑 모드 | `/(b2b)/briefing/*` | B2B 중개사 → 고객 대면 시 | MODE-02에서 브리핑 경로 전환 | 고객향 시뮬레이션 데이터 100% 가시성 렌더링, **UI 마스킹으로 민감 정보 가림** | 소유주 연락처·동호수 마스킹(`010-****-1234`), 시뮬레이션/비교 데이터만 표시 |
| MODE-04 | Admin 관리 모드 | `/(admin)/*` | 시스템 관리자 | **Admin 패스코드(`process.env.SECRET_ADMIN`) 입력 일치** | LTV/DSR 정책 변수 수정 (Server Action), Curated DB 업데이트, B2B 파트너 관리, **CSV 수동 업로드** | 전체 데이터 접근 가능 |

#### 시스템 상태 전이 다이어그램

```mermaid
stateDiagram-v2
    [*] --> B2C_일반_모드: 앱 접속 (비로그인 즉시 진입)

    [*] --> 패스코드_입력: /(b2b) 또는 /(admin) 접속
    패스코드_입력 --> B2B_매물_관리_모드: SECRET_B2B 일치
    패스코드_입력 --> Admin_관리_모드: SECRET_ADMIN 일치
    패스코드_입력 --> 접근_거부: 패스코드 불일치

    접근_거부 --> 패스코드_입력: 재시도

    B2B_매물_관리_모드 --> B2B_고객_브리핑_모드: /(b2b)/briefing/* 경로 전환
    B2B_고객_브리핑_모드 --> B2B_매물_관리_모드: /(b2b)/* 경로 복귀

    B2C_일반_모드 --> [*]: 앱 종료
    B2B_매물_관리_모드 --> [*]: 앱 종료
    Admin_관리_모드 --> [*]: 앱 종료
```

#### 시스템 데이터 상태

| State ID | 상태명 | 설명 | 전이 조건 |
|---|---|---|---|
| STATE-DATA-01 | 실시간 (Live) | Vercel Cron 배치 수집이 정상 완료되어 최신 데이터가 Supabase DB에 반영된 상태 | Cron 배치 수집 성공 또는 수동 CSV 업로드 완료 시 |
| STATE-DATA-02 | Fallback (기존 데이터) | 외부 API 호출 실패로 **Supabase DB 내 마지막 성공 적재 데이터**를 사용하는 상태. UI에 'last_synced_at' 기반 안내 배너 표시 | API 배치 재시도 3회 실패 시. 운영자 수동 업로드(Plan B)로 Live 복귀 가능 |
| STATE-DATA-03 | Stale (지연) | 국토부 실거래가 최대 30일 시차로 현장 호가와 갭이 존재하는 상태. 면책 조항 상시 노출 | 상시 (국토부 실거래가 데이터 특성) |

### 6.6 Risk Matrix (리스크 매트릭스)

| Risk ID | 리스크 | 발생 확률 | 영향도 | 리스크 등급 | 대응책 (Mitigation) | 관련 요구사항 |
|---|---|---|---|---|---|---|
| RISK-01 | **정책 및 금융 규제 리스크**: LTV/DSR 규제 등 정부 대출 정책 급변 시 시스템 매칭 로직 신뢰도 하락 | 높음 | 높음 | Critical | LTV/DSR 산출 로직을 어드민 패널(`/(admin)/ltv-policy`)에서 Server Action으로 관리자가 즉시 수정·배포 가능한 Parameterization 구조로 설계 | REQ-FUNC-006, REQ-NF-016 |
| RISK-02 | **데이터 적시성(Lag) 리스크**: 국토부 실거래가 최대 30일 시차 + 수동 업로드 시 추가 갭 발생 가능 | 높음 | 중간 | High | 결과 화면에 면책 조항 + `last_synced_at` 기반 안내 배너 노출. 향후 B2B 중개사 데이터 통한 호가 갭 축소 | REQ-FUNC-020, REQ-NF-007 |
| RISK-03 | **미래 가치 산정 주관성**: 동일 행정구 매칭이 유저 기대 비교군과 불일치 시 결과 불신 | 중간 | 중간 | Medium | 시스템 자동 추천 + 사용자 직접 검색/변경 가능한 '비교군 커스텀 편집 기능' (shadcn/ui Dialog) 제공 | REQ-FUNC-014, REQ-FUNC-012 |
| RISK-04 | **B2B 공급망 확보 리스크**: 초기 B2B 파트너 확보 부진 시 Verified 매물 풀 부족 | 중간 | 높음 | High | 초기 핵심 권역 선도 중개사 5곳에 디지털 브리핑 툴 프리미엄 기능 무상 선제공 | REQ-FUNC-015, REQ-FUNC-017 |
| RISK-05 | **Vercel Serverless Cold Start 리스크**: Hobby 플랜에서 Cold Start 발생 시 초기 응답 1~3초 소요 가능 | 중간 | 중간 | Medium | MVP 100명 규모에서 빈도 극히 낮음. 필요 시 Edge Runtime 또는 Vercel Pro($20/월) 전환 | REQ-NF-001 |
| RISK-06 | **(New) 패스코드 유출 리스크**: 시크릿 패스코드가 유출될 경우 B2B/Admin 페이지 무단 접근 가능 | 낮음 | 중간 | Medium | 패스코드는 환경 변수로만 관리. Phase 2에서 Supabase Auth 도입 시 정식 인증으로 교체 예정 | REQ-NF-012 |

### 6.7 Release Planning (릴리스 계획)

#### 6.7.1 마일스톤 및 Sprint 계획

| Milestone | Sprint | 포함 기능 | 핵심 목표 | 관련 요구사항 |
|---|---|---|---|---|
| **Milestone 1** (B2C 코어 가치 검증) | Sprint 1 | ① 역방향 필터 알고리즘, ④ 단일 검색창 랜딩 UX, **초기 데이터 CSV Seeding** | 핵심 가치(가용 현금 기반 역산) 개발 집중. 북극성 KPI 측정 기반 마련 | REQ-FUNC-001~007, REQ-NF-001~003 |
| **Milestone 2** (B2B 파이프라인 및 시뮬레이션) | Sprint 2 | ② 1:1 대조 대시보드, ③ B2B Verified 매물 연동 (패스코드 인증), **브리핑 모드 (UI 마스킹)** | 기축 vs 재개발 비교 기능 + B2B 검증 매물 파이프라인 구축 | REQ-FUNC-008~020, REQ-NF-004~005 |
| **Phase 2** (MVP 이후) | 미정 | Supabase Auth 정식 도입, PostGIS 공간 쿼리, 지자체 크롤러, Vercel KV 캐싱, AES-256 암호화, LLM 분석 | MVP 검증 결과 기반 확장 기능 개발 | SCOPE-OUT-01~07 |

#### 6.7.2 Rollout 계획

| 항목 | 상세 |
|---|---|
| **베타 채널 대상** | 스마트 비기너 100명 + 핵심 지역(장위, 노량진 등) 선도 중개사 5곳 |
| **베타 목적** | 역방향 필터링 탐색 효율성 검증 (실험 1) + O2O Verified 매물 신뢰도 검증 (실험 2) |
| **초기 데이터 투입** | 운영자가 서울 주요 50개 구역 데이터를 엑셀로 가공 후 **Supabase 대시보드 CSV Import**로 Seeding |
| **데이터 무결성 운영** | 9억대, 12억대 등 금액대별 비교 대상 아파트를 구별 실거래가 기반으로 운영팀이 `/(admin)/curated-db`에서 **주 1회 수동/반자동 업데이트** |
| **배포 방식** | C-TEC-007: Vercel 플랫폼 단일 배포. Git Push → Vercel 자동 빌드/배포. Preview 환경으로 사전 검증 |
| **성공 판정 기준** | 북극성 KPI(가용 현금 쿼리 검색 완료율) 65% 도달, Verified 매물 CTR 40% 이상 도달 |

#### 6.7.3 차별 가치 벤치마크 (Differential Value)

| 지표 | 기존 (아실/리치고) | Navigator (목표) | 개선 배수 |
|---|---|---|---|
| 타겟 구역 탐색 속도 | 약 3시간 (수작업) | 1.5초 (역산 필터) | **10배 향상** |
| 분담금 산출 오차율 | 수작업 엑셀 비교 (비정형) | ±5% 이내 통제 | 정량화 달성 |
| 허위 매물 노출률 | 통제 불가 | 0% (Verified 정책 기반) | 완전 차단 |

### 6.8 Requirements Verification Methods (요구사항 검증 방법)

#### 6.8.1 기능 요구사항 검증 방법

| Req ID | 요구사항 요약 | 검증 방법 | 검증 상세 |
|---|---|---|---|
| REQ-FUNC-001 | 단일 가용 현금 입력창 1초 이내 렌더링 | **Test** | 자동화 UI 테스트: RSC SSR 랜딩 화면 접속 후 입력창 렌더링 완료까지 시간 측정 (기준: ≤ 1초) |
| REQ-FUNC-002 | 역산 결과 리스트 p95 1.5초 이내 반환 | **Test** | 부하 테스트(k6/JMeter): VU 1,000 / TPS 500 환경에서 Server Action 응답 시간 p95 측정 |
| REQ-FUNC-003 | 실투자금 오차율 ±5% 이내 | **Analysis** | 역산 결과의 예상 실투자금을 공시/호가 데이터와 교차 대조하여 오차율 산출 (샘플 50건 이상) |
| REQ-FUNC-004 | 매칭 0건 시 안내 + Lead Gen 버튼 | **Demonstration** | 5,000만 원 이하 금액 입력 → 안내 메시지 및 Lead Gen 버튼 UI 노출 확인 |
| REQ-FUNC-005 | 데이터 동기화 지연 시 안내 배너 | **Test** | DB 내 `last_synced_at`을 30일 이전으로 Mock 설정 → 안내 배너 노출 확인 |
| REQ-FUNC-006 | LTV 정책 변경 즉시 반영 | **Demonstration** | Admin 패널(`/(admin)/ltv-policy`)에서 LTV 변수 수정 → 수정 후 역산 검색 실행 → 변경된 정책 반영 여부 확인 |
| REQ-FUNC-007 | Lead Gen 알림 구독 등록 | **Test** | Lead Gen 버튼 클릭 → Server Action 호출 성공 및 Prisma DB 레코드 생성 확인 |
| REQ-FUNC-008 | LTV 기반 기축 아파트 3개 이상 자동 추천 | **Test** | 가용 현금 3억 입력 → Server Action 실행 → Prisma Curated DB에서 9억대 아파트 3개 이상 반환 확인 |
| REQ-FUNC-009 | **동일 행정구** 신축 대장 단지 미래 가치 산정 | **Analysis** | 특정 구역의 `district` 값을 기준으로 Prisma `where: { district }` 텍스트 매칭 쿼리 결과의 정확도 검증 |
| REQ-FUNC-010 | 전고점 대비 회복률(%) 표시 | **Inspection** | 대시보드 UI에서 기축 아파트 카드에 회복률(%) 지표 필드 존재 여부 확인 |
| REQ-FUNC-011 | 리포트 0.5초 이내 렌더링 | **Test** | '리포트 생성' 클릭 → RSC Streaming 비교표 DOM 렌더링 완료까지 시간 측정 (기준: ≤ 0.5초) |
| REQ-FUNC-012 | 동일 행정구 → 인접 행정구 자동 확장 + 툴팁 | **Test** | 동일 행정구 내 Bluechip 데이터 없는 구역 선택 → `WHERE district IN (...)` 확장 매칭 결과 및 툴팁 렌더링 확인 |
| REQ-FUNC-013 | LTV 미달 시 안내 + 예산 슬라이더 | **Demonstration** | LTV 합산 불가 수준의 현금 입력 → 안내 메시지 + shadcn/ui Slider UI 노출 확인 |
| REQ-FUNC-014 | 비교군 커스텀 편집 기능 | **Demonstration** | 대시보드에서 '비교군 편집' 버튼 클릭 → shadcn/ui Dialog 검색 UI 노출 → 비교 대상 변경 후 Server Action 재호출 확인 |
| REQ-FUNC-015 | Verified 뱃지 교차검증 1초 이내 활성화 | **Test** | 정상 범위 매물 데이터 입력 → Route Handler 교차검증 통과 후 Prisma `is_verified = true` DB 반영 시간 측정 (기준: ≤ 1초) |
| REQ-FUNC-016 | Verified 매물 상단 우선 고정 노출 | **Test** | Route Handler `/api/v1/listings` 호출 → Prisma `orderBy: [{ is_verified: 'desc' }]` 확인 |
| REQ-FUNC-017 | 브리핑 모드 민감 정보 **UI 마스킹** | **Demonstration** | `/(b2b)/briefing/[zoneId]` 접속 → 소유주 연락처가 `010-****-1234` 형태로 마스킹 렌더링 확인 |
| REQ-FUNC-018 | 이상치 호가 DB 저장 차단 + 에러 | **Test** | ±30% 초과 이상치 호가 입력 → Route Handler DB 저장 차단 확인 + shadcn/ui 에러 메시지 렌더링 확인 |
| REQ-FUNC-019 | **패스코드 불일치** 시 폼 Disabled + 안내 | **Demonstration** | 잘못된 패스코드 입력 → 입력 폼 Disabled + "유효하지 않은 접근 코드입니다" 안내 확인 |
| REQ-FUNC-020 | 면책 조항 고정 노출 | **Inspection** | 역산 결과 화면 및 대시보드에서 Layout Component 하단 면책 조항 텍스트 상시 노출 여부 확인 |

#### 6.8.2 비기능 요구사항 검증 방법

| Req ID | 요구사항 요약 | 검증 방법 | 검증 상세 |
|---|---|---|---|
| REQ-NF-001 | p95 ≤ 1.5초 (VU 1,000 / TPS 500) | **Test** | k6/JMeter 부하 테스트: Vercel Serverless Function 시나리오 실행 후 p95 Latency 리포트 확인 |
| REQ-NF-002 | 1,000개 이상 구역 Pagination/Lazy Loading | **Test** | 1,000건 이상 구역 데이터 로딩 시 Pagination 동작 및 메모리 사용량 프로파일링 |
| REQ-NF-003 | RSC SSR 랜딩 렌더링 1초 이내 | **Test** | Lighthouse 또는 자동화 도구로 LCP(Largest Contentful Paint) 측정 |
| REQ-NF-004 | RSC Streaming 리포트 렌더링 0.5초 이내 | **Test** | 자동화 UI 테스트: TTFB + Streaming 완료 타이밍 측정 |
| REQ-NF-005 | Verified 뱃지 1초 이내 활성화 | **Test** | Route Handler 응답 시간 측정 (요청 → Prisma `is_verified` 상태 전환 완료) |
| REQ-NF-006 | SLA ≥ 99.9% | **Analysis** | Vercel Analytics 월간 가용성 리포트 분석 (다운타임 ≤ 43.2분/월) |
| REQ-NF-007 | 외부 API 장애 **DB Fallback + 수동 업로드 Plan B** | **Test** | 외부 API Mock 장애 주입 → DB 내 마지막 성공 데이터 서빙 + UI 안내 배너 표시 + Slack 경고 확인 |
| REQ-NF-008 | RPO ≤ 1시간 | **Analysis** | Supabase 자동 백업 정책 문서 검토 + 장애 시뮬레이션 후 데이터 손실 범위 분석 |
| REQ-NF-009 | RTO ≤ 30분 | **Test** | Vercel 재배포(Git Push) 시간 측정 + Supabase 복구 시간 측정 |
| REQ-NF-010 | **RLS + UI 마스킹** 민감 데이터 보호 | **Inspection** | Supabase RLS 정책 설정 검토: `owner_contact`, `unit_number` 필드 접근이 B2B 등록자 및 Admin 역할로만 제한되는지 확인. 프론트엔드 마스킹 렌더링 확인 |
| REQ-NF-011 | Vercel Firewall + Cloudflare 봇 차단 | **Test** | 외부 크롤링 봇 시뮬레이션 요청 → Vercel Firewall + Cloudflare 차단 룰 동작 확인 |
| REQ-NF-012 | **패스코드 기반** 접근 제어 | **Test** | B2B/Admin Route Group에 패스코드 없이 접근 시도 → 폼 Disabled 확인. 올바른 패스코드 입력 시 통과 확인 |
| REQ-NF-013 | Vercel 자동 HTTPS (TLS 1.2+) | **Inspection** | Vercel 도메인 SSL/TLS 설정 확인 (자동 HTTPS, TLS 1.2 미만 비활성화) |
| REQ-NF-014 | p90 Latency 경고 (Vercel Logs + Slack) | **Demonstration** | Vercel Logs 기반 모니터링 + Slack Webhook 테스트 알림 트리거 → #dev-alert 수신 확인 |
| REQ-NF-015 | 퍼널 드롭률 Critical 알림 (Slack) | **Demonstration** | Amplitude 퍼널 드롭률 스파이크 감지 → Slack Webhook Critical 알림 → 담당자 수신 확인 |
| REQ-NF-016 | LTV/DSR 파라미터화 | **Demonstration** | Admin 패널에서 Server Action으로 LTV 변수 수정 → 역산 결과 반영 확인 (클라이언트 재배포 없이) |
| REQ-NF-017 | Curated DB 주간 업데이트 인터페이스 | **Demonstration** | Admin 패널에서 구별 대표 아파트 데이터 수동 업데이트 → Prisma DB 반영 확인. **Supabase 대시보드 CSV Import** 확인 |
| REQ-NF-018 | Vercel Cron 배치 시도 + 수동 업로드 Plan B | **Test** | Vercel Cron 트리거 실행 + API 장애 Mock 주입 → 재시도 3회 동작 및 실패 시 Slack 경고 확인. **수동 CSV 업로드 후 DB 반영 확인** |
| REQ-NF-019 | 탐색 시간 90% 단축 | **Analysis** | A/B 테스트(n=100) 결과: B그룹(Navigator) Task Time vs A그룹(아실/호갱노노) 비교 분석 |
| REQ-NF-020 | 헛걸음 비율 0% | **Analysis** | Verified 매물 사용자의 오프라인 임장 후 매물 실재 확인률 추적 조사 |
| REQ-NF-021 | 브리핑 성공률 3배 향상 | **Analysis** | B2B 중개사 브리핑 후 계약 진행률을 기존 방식 대비 비교 분석 |
| REQ-NF-022 | 쿼리 검색 완료율 65% | **Analysis** | Amplitude 퍼널 분석: `View_Landing_Page` → `Input_Cash_Amount` → `View_Filtered_Result_List` 도달률 |
| REQ-NF-023 | Verified 매물 CTR 40% | **Analysis** | Mixpanel/GA4: `Click_Verified_Listing` / `Impression_All_Listings` 비율 산출 |
| REQ-NF-024 | 대시보드 체류 3분 이상 | **Analysis** | 클라이언트 세션 타이머: `Enter_1vs1_Dashboard` ~ `Leave_1vs1_Dashboard` Time on Page 평균치 |
| REQ-NF-025 | 오차율 ±5% 이내 | **Analysis** | 역산 결과 샘플(50건 이상)의 예상 실투자금 vs 공시/호가 데이터 교차 검증 |

### 6.9 Domain Module Diagram (도메인 모듈 다이어그램)

> CacheLib(Vercel KV) 제거, AuthMiddleware를 PasscodeGuard로 변경.

```mermaid
classDiagram
    class ReverseFilterAction {
        <<Server Action>>
        +reverseFilter(cash: number) FilterResult
        -calculateAcquisitionTax(price: number) number
        -calculateMigrationLoan(zone: Zone) number
        -computeRequiredInvestment(zone: Zone) number
    }

    class ComparisonAction {
        <<Server Action>>
        +generateDashboard(zoneId: string, cash: number) DashboardData
        +generateReport(zoneId: string, aptIds: string[], cash: number) Report
        -matchExistingApartments(maxBudget: number) Apartment[]
        -calculateRecoveryRate(apt: Apartment) number
        -matchBluechipByDistrict(district: string) BluechipRef[]
    }

    class AdminAction {
        <<Server Action>>
        +updateLtvPolicy(policy: LTV_Policy, passcode: string) boolean
        +updateCuratedDb(data: CuratedInput, passcode: string) boolean
        +managePartner(partnerId: string, status: string, passcode: string) boolean
    }

    class LeadAction {
        <<Server Action>>
        +subscribeLeadAlert(budget: number, regions: string[]) Subscription
    }

    class ListingRouteHandler {
        <<Route Handler>>
        +POST(request: Request) Response
        +PUT(request: Request) Response
        -verifyPasscode(passcode: string) boolean
        -crossValidatePrice(askingPrice: number, zoneId: string) ValidationResult
        -calculateDeviationRate(asking: number, marketAvg: number) number
    }

    class ZonesRouteHandler {
        <<Route Handler>>
        +GET(request: Request) Response
    }

    class ListingsRouteHandler {
        <<Route Handler>>
        +GET(request: Request) Response
    }

    class BatchCronHandler {
        <<Route Handler - Cron>>
        +GET(request: Request) Response
        -collectRealTransactions() TransactionData[]
        -retryOnFailure(maxRetries: number) boolean
        -notifyPlanB() void
    }

    class LtvPolicyLib {
        <<lib/ltv-policy.ts>>
        +getPolicies() LTV_Policy[]
        +getMaxLoanAmount(price: number) number
    }

    class TaxCalcLib {
        <<lib/tax-calculator.ts>>
        +calculateAcquisitionTax(price: number, isRedevelopment: boolean) number
    }

    class PasscodeGuard {
        <<components/passcode-guard.tsx>>
        +verifyPasscode(input: string, envKey: string) boolean
        +renderGate(children: ReactNode) ReactNode
    }

    class MaskingUtil {
        <<lib/masking.ts>>
        +maskPhoneNumber(phone: string) string
        +maskUnitNumber(unit: string) string
    }

    ReverseFilterAction --> LtvPolicyLib : uses
    ReverseFilterAction --> TaxCalcLib : uses
    ComparisonAction --> LtvPolicyLib : uses
    ListingRouteHandler --> TaxCalcLib : validates
    ListingRouteHandler --> PasscodeGuard : verifies
    AdminAction --> PasscodeGuard : verifies
    ComparisonAction --> MaskingUtil : briefing mode
```

### 6.10 MVP 인프라 비용 설계 (Infrastructure Cost Design)

> Spec-Down ④에 따라 **Vercel KV 제거**. C-TEC-007에 따라 Vercel 플랫폼 단일화 유지.

#### 6.10.1 MVP 기술 스택별 인프라 비용 계획

| 구성 요소 | 채택 서비스 | 무료 한도 | 예상 월 비용 | 비고 |
|---|---|---|---|---|
| **Full-stack App (SSR/API)** | **Vercel Hobby** | 무료 (Git Push 자동 배포, Serverless Functions) | **₩0** | C-TEC-007: 단일 플랫폼. Next.js RSC + Server Actions + Route Handlers 통합 호스팅 |
| **Primary DB (PostgreSQL)** | **Supabase Free** | 500MB DB, 무료 | **₩0** | C-TEC-003: Prisma 연동. 8개 엔터티 초기 데이터 100MB 이하 예상. **RLS 보안 기본 탑재** |
| **배치 수집 (Cron)** | **Vercel Cron** | Hobby: 1/day | **₩0** | 국토부 API 배치 시도. **실패 시 수동 CSV 업로드(Plan B)** |
| **분석 도구** | **Amplitude Starter** | 10만 이벤트/월 무료 | **₩0** | Closed Beta 100명 기준 무료 한도 내 충분 |
| **모니터링** | **Vercel Analytics** | 무료 (Web Vitals 자동 수집) | **₩0** | C-TEC-007: Datadog 대체. Vercel Logs 무료 |
| **알림** | **Slack Webhook** | 무료 | **₩0** | PagerDuty 대체. #dev-alert 직접 경고 |
| **WAF / 보안** | **Vercel Firewall + Cloudflare Free** | 무료 | **₩0** | DDoS 방어 + 봇 차단 |
| **TLS 인증서** | **Vercel 자동 HTTPS** | 무료 자동 갱신 | **₩0** | TLS 1.2 이상 자동 적용 |
| **LLM (Phase 2 대비)** | **Google Gemini API Free Tier** | 60 req/min 무료 | **₩0** | C-TEC-005/006: MVP에서 직접 사용하지 않음 |
| **합계 (기본 구성)** | - | - | **₩0 / 월** | Vercel KV 제거로 무료 한도 초과 위험 원천 차단 |

> 비용 열화 시나리오: Vercel Pro($20/월 ≈ ₩29,000) 전환 시에도 **10만 원 이내** 충족.

#### 6.10.2 비용 제약 부합 확인 매트릭스

| PRD 요구사항 | 대응 서비스 | 무료 충족 여부 | 한도 초과 대안 (10만 원 이내) |
|---|---|---|---|
| 역산 p95 ≤ 1.5초 (PRD §5) | Vercel Serverless Functions | ✅ (Cold Start 주의) | Vercel Pro ~₩29,000 (Cold Start 개선) |
| SLA ≥ 99.9% (PRD §5) | Vercel Hobby (99.99% 실적) | ✅ | - |
| Fallback 데이터 (PRD §5) | **Supabase DB 직접 조회** (KV 제거) | ✅ | - |
| 민감 데이터 보호 (PRD §5) | **Supabase RLS + UI 마스킹** (AES-256 제거) | ✅ | - |
| WAF (PRD §5) | Vercel Firewall + Cloudflare Free | ✅ | - |
| KPI 측정 (PRD §1) | Amplitude Free (10만 이벤트/월) | ✅ | Mixpanel Free 병행 |
| 배치 수집 (PRD §6) | Vercel Cron (Hobby: 1/day) + **수동 업로드 Plan B** | ✅ | - |
| Curated DB 관리 (PRD §6) | Supabase Dashboard CSV Import + Admin Panel | ✅ | - |
| **MVP 총 예상 비용** | | **₩0 / 월** | **₩100,000 이내 상한 충족** |

#### 6.10.3 비용 임계점 모니터링 조건

| 트리거 조건 | 기준 지표 | 조치 |
|---|---|---|
| Cold Start 빈번 | p95 > 2.0초 연속 발생 | Vercel Pro ($20/월 ≈ ₩29,000) 전환 |
| DB 용량 400MB 초과 | Supabase 500MB 한도 80% 도달 | Supabase Pro ($25/월 ≈ ₩36,000) 전환 |
| Cron 복수 실행 필요 | 일 1회 이상 배치 수집 필요 | Vercel Pro (Cron 무제한) 전환 |
| DAU 50명 초과 | Amplitude 이벤트 8만/월 이상 도달 | Amplitude Starter 유지 또는 Mixpanel Free 병행 |

---

## 7. Revision History (문서 이력)

| Rev | Date | Author | Description |
|---|---|---|---|
| 1.0 | 2026-04-18 | Requirements Engineering Team | 초판 작성 (SRS-001). PRD v0.3 (2026-04-12) 기반 전체 SRS 생성. ISO/IEC/IEEE 29148:2018 준수. |
| 1.0 | 2026-04-18 | Requirements Engineering Team | 검토결과서 반영판 (SRS-002). Component Diagram, Use Case Diagram, ERD, Class Diagram 4종 추가. §6.1 외부 API 명세 보강. §3.6 시퀀스 다이어그램 넘버링 정비. |
| 1.1 | 2026-04-18 | Requirements Engineering Team | 운영 보완판 (SRS-002 v1.1). (1) References PRD 직접 근거 명시. (2) §3.1 외부 시스템 우회 전략 추가. (3) §4.2.7 MVP 인프라 비용 제약 추가. (4) §6.10 MVP 인프라 비용 설계 섹션 신설. |
| 2.0 | 2026-04-18 | Requirements Engineering Team | 기술 스택 마이그레이션판 (SRS-003 v1.0). C-TEC-001~007 (Next.js App Router 풀스택 모노리스) 전면 적용. |
| **3.0** | **2026-04-18** | **Requirements Engineering Team** | **바이브코딩 MVP 효율화판 (SRS-004 v1.0)**. "MVP 개발목표 적절성 종합 검토 보고서" 기반 6대 Spec-Down 적용: (1) 지자체 크롤러(EXT-02) 제거 → 운영자 수동 CSV 업로드. (2) PostGIS 반경 2km 공간 쿼리 제거 → 동일 행정구(district) 텍스트 매칭 전환. (3) Supabase Auth + Next.js Middleware RBAC 제거 → 환경 변수 기반 시크릿 패스코드 인증. B2C 비로그인 전면 개방. (4) Vercel KV(Upstash Redis) 캐싱 제거 → Supabase DB 직접 조회. (5) AES-256 백엔드 암호화 제거 → 프론트엔드 UI 마스킹 렌더링 + Supabase RLS. (6) 국토부 API 배치 수집을 Plan A/B 구조(시도 + 수동 업로드 전환)로 변경. C-TEC-008~010 신규 추가. RISK-06(패스코드 유출) 추가. UC-14(CSV 수동 업로드) 추가. |

---

*End of Document*

**Document ID**: SRS-004  
**Revision**: 1.0  
**Prepared by**: Requirements Engineering Team  
**Approved by**: ___________________ (Date: ___________)  
**Standard Compliance**: ISO/IEC/IEEE 29148:2018  
**Tech Stack Baseline**: C-TEC-001~010 (Next.js App Router + Prisma + Supabase + Vercel, Vibe-Coding Optimized)
