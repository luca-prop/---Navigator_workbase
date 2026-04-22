---
title: TASK 목록 명세서
type: source
tags: [WBS, 개발, 마일스톤, 태스크]
last_updated: 2026-04-22
---
# TASK 목록 명세서

**원본 문서**: `raw/assets/09_TASK_목록_명세서.md`

`[[07-srs-v1-0]]` 기반 바이브코딩 최적화 MVP 구현을 위해 Contract-First, CQRS 방식으로 로직을 도출하고 89개의 세부 Task로 쪼갠 작업 명세서(WBS)입니다.

## 구성 현황 (16 Epics, 89 Tasks)
1. **Step 1. 계약/데이터 명세**: DB 스키마, API 인터페이스, 초기 Seed Mock 작성.
2. **Step 2. 로직/상태 변경**: 공통 모듈, B2C/B2B UI, 역산 필터링, 대조 대시보드, 관리자 패널 관련.
3. **Step 3. 테스트**: 단위 및 통합(E2E) 테스트.
4. **Step 4. 비기능(NFR)/인프라**: 성능 최적화, 보안, 클라우드 모니터링, 비용 상한 제어 등.

## 마일스톤 주요 분기(Critical Path)
* **Sprint 1**: INIT ➡️ DB ➡️ MOCK ➡️ Shared Lib ➡️ 역산 Server Action ➡️ Landing UI ➡️ 역산 Test
* **Sprint 2**: Dashboard ➡️ B2B/Admin ➡️ 통합 E2E 테스트 ➡️ NFR/Deploy
