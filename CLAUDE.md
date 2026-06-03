# SalesKit_agent — 상조·보험 영업자 도구

상조·보험 영업자가 쓰는 AI 어시스턴트 + 고객 제안 도구.
"영업하러 나가기 전 5분 브리핑 + 고객 앞에서 바로 꺼내는 제안 카드"

## GITHUB_TARGET
GITHUB_TARGET=github.com/9484am/SalesKit_agent / SalesKit_agent/

---

## 현재 상태
- UI 목업 미착수
- 상품 DB 미착수
- Next.js 실개발 미착수

## 기술스택
Next.js + Supabase · Claude API (RAG) · Tailwind CSS

---

## 2가지 핵심 모드

| 모드 | 대상 | 형태 |
|-----|------|------|
| 탐색 모드 | 영업자 | 챗봇 / 검색 — 상품 정보 자유 질문 |
| 제안 모드 | 영업자 → 고객 | 조건 입력 → 비교 카드 생성 → 카톡 공유 |

---

## 단계별 계획

### Phase 0 — 목업 (HTML)
- 메인 홈 (두 모드 진입)
- 탐색 모드 UI (챗봇)
- 제안 모드 UI (조건 입력 → 카드)
- 생성된 고객용 카드 페이지

### Phase 1 — 실개발 (Next.js)
- 상품 DB (Supabase) 구축
- RAG 파이프라인 (Claude + pgvector)
- 카드 생성 + 공유 링크

### Phase 2 — 확장
- 보험 상품 추가
- 영업자 커뮤니티
- B2B (상조사 광고/노출)

---

## 초기 커버 상조사 (Phase 0 데이터)
프리드라이프 / 교원라이프 / 보람상조 / 현대상조 / 좋은라이프

## 핵심 문서
- `docs/01_service_overview.md` — 전략 상세
- `data/` — 상조사 상품 JSON DB
- `ui_mockup/` — HTML 목업
