<html><head></head><body>

---

## 0. OKF(Open Knowledge Format)란?

### 한 줄 요약

**조직의 내부 지식(테이블 스키마, 메트릭 정의, 업무 규칙 등)을 AI 에이전트와 사람이 함께 읽고 쓸 수 있도록, "마크다운 + YAML frontmatter" 형식으로 표준화한 오픈 스펙**입니다. Google Cloud Data Cloud 팀(Sam McVeety, Amir Hormati)이 2026년 6월 12일 발표했고, 현재 버전은 v0.1(Draft)입니다.

### 풀고자 하는 문제

조직 내부 지식("주간 활성 사용자를 어떻게 계산하지?", "이 테이블의 join 키는 뭐지?")은 보통 메타데이터 카탈로그, 위키, 코드 주석, 사람 머릿속 등 여기저기 흩어져 있습니다. AI 에이전트가 이런 질문에 답하려면 매번 흩어진 출처에서 새로 조립해야 하고, 벤더마다 자기만의 카탈로그·SDK·지식그래프 스키마를 쓰다 보니 같은 지식을 매번 다시 만드는 중복 작업이 발생합니다. OKF는 이 "컨텍스트 조립 문제"를 한 가지 공통 포맷으로 풀자는 제안입니다.

>  Andrej Karpathy가 2026년 4월 gist에서 "LLM Wiki"(에이전트가 직접 읽고 쓰는 마크다운 지식 베이스)라는 개념을 제안했고, `CLAUDE.md`, `AGENTS.md` 같은 파일이나 Obsidian/Notion 기반 워크플로우로 이미 비슷한 패턴이 자연발생적으로 쓰이고 있었습니다. OKF는 이걸 **상호운용 가능한 표준**으로 공식화한 것입니다.

### 핵심 구조

```
sales/
├── index.md                  ← 디렉토리 진입점 (계층 탐색용)
├── tables/
│   ├── orders.md              ← "Concept" 1개 = 파일 1개
│   └── customers.md
└── metrics/
    └── weekly_active_users.md
```

하나의 `.md` 파일(**Concept**)은 이런 모양입니다.

**① YAML frontmatter** (파일 맨 위, `---`로 구분되는 메타데이터):

```yaml
type: BigQuery Table
title: Orders
description: One row per completed customer order.
resource: https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders
tags: [sales, revenue]
timestamp: 2026-05-28T14:30:00Z
```

**② Markdown body** (frontmatter 아래, 자유 형식 본문 — 표, 설명, 링크 등을 그대로 작성):

```markdown
# Schema
```

위 헤딩 아래에는 보통 이런 표가 들어갑니다 (실제 렌더링된 모습):

| Column | Type | Description |
|---|---|---|
| order_id | STRING | 전역 고유 주문 ID |
| customer_id | STRING | FK -> customers.md |

①+②를 합쳐서 `---`로 감싼 frontmatter 뒤에 body(`# Schema` + 위 표)를 이어 붙인 것이 실제 `.md` 파일 한 장입니다.

- **필수 필드는 `type` 하나뿐** — 나머지(`title`, `description`, `resource`, `tags`, `timestamp`)는 선택
- 본문(body)은 자유 형식 마크다운 — 표, 설명, 예시, 주의사항 등 무엇이든 작성 가능
- 파일 간 마크다운 링크(`[customers](/tables/customers.md)`)가 곧 지식 그래프의 관계(edge)
- `index.md`(계층 탐색), `log.md`(변경 이력)는 예약된 특수 파일명

### 무엇이 아닌가 (혼동 주의)

| | OKF | 비교 대상 |
|---|---|---|
| 새 런타임/SDK가 필요한가 | ❌ 아님 — git, 텍스트 에디터, 일반 markdown 파서로 충분 | RAG 시스템처럼 별도 인프라 필요한 것 아님 |
| RAG와 같은가 | ❌ 다름 — RAG는 질의 시점에 raw chunk에서 지식을 재추론, OKF는 **사람이 큐레이션하고 버전관리한 concept**을 그대로 읽고 갱신 | |
| schema.org / llms.txt와 같은가 | ❌ 다름 — 그건 "외부에 공개하는 웹페이지를 검색엔진이 이해하게" 만드는 것, OKF는 "내부 에이전트가 쓸 지식"용 | |
| 비영리 단체 Open Knowledge Foundation과 관계있나 | ❌ 무관 — 이름만 같은 별개 entity | |

### 한 줄 정리

> "Git 레포에 markdown 파일로 비즈니스 지식을 정리해두면, 사람도 읽고 AI 에이전트도 SDK 없이 그대로 읽고 갱신할 수 있게 만드는 최소 규칙 모음"

이 검토 문서는 위 개념을 Lang2SQL의 비즈니스 컨텍스트 레이어(현재는 KV 스토어 기반)에 적용했을 때 무엇이 맞고 무엇이 충돌하는지를 다룹니다.

---

## 1. 현재 Lang2SQL의 비즈니스 컨텍스트 주입 경로 (V1 구현)

비즈니스 컨텍스트는 4개의 경로를 통해 KV 스토어(`SqliteStore`)에 적재되고, 매 턴 `build_system_prompt()`가 이를 읽어 시스템 프롬프트에 주입합니다.

### A. Schema-level context — `enrich_schema`

- LLM이 샘플 데이터를 보고 컬럼 설명을 추론
- `enriched_desc:{table}:{column}` 키로 KV 저장
- 테이블 간 JOIN 관계(`schema_relationships`)도 함께 추론

**상태:** ✅ V1 구현 완료 (단, LLM 1회 호출 후 캐시 — 재추론 없음)
**Gap:** 컬럼 설명이 flat string — 타입/도메인 분류 없음

### B. Business term layer — `term_custom`, `org_setup`

- `term_custom`: guild(전사)/channel(팀)/member(개인) 3-scope 수동 등록
- `org_setup`: DB 스캔 + LLM 자동 추출 (`inferred=true`)
- `_scan_schema`: 모호한 컬럼 패턴 탐지 (예: `created_at`, `status` 등)

**상태:** ✅ V1 구현 완료, 3-scope federation 동작
**Gap:** `FedEntry = {term, definition, synonyms}` — 카테고리(kind) 없음

### C. Document ingestion — `ingest_doc`

- `FileSource × LLMExtractor` 파이프라인
- 출력: `SemanticCandidate[]` (metric/dimension/rule)
- 사용자 confirm 후 semantic layer 등록 (예정)

**상태:** ⚠️ V1 부분 구현 — confirm UI(Discord 버튼)가 아직 없어 후보 제시까지만 동작
**Gap:** 추출 결과가 KV flat entry로 변환되며 문서 출처(source_id) 및 kind 정보 유실

### D. System prompt assembly — `build_system_prompt()`

- A+B+C를 합성해 매 턴 시스템 프롬프트 생성
- `## Known tables` + `## Table relationships` + `## Business Terminology` + `## Ambiguous Term Policy`

**상태:** ✅ V1 구현 완료 (순수 KV 읽기, LLM 재호출 없음)
**Gap:** 문자열 연결(string join) 방식 — 구조화 없이 prompt에 전량 dump

> **참고:** 비즈니스 컨텍스트는 "매 질의마다 재추론"하는 구조가 아닙니다. `enrich_schema`/`org_setup`/`ingest_doc`은 명시적으로 호출될 때만 LLM을 호출해 KV에 캐싱하고, 매 턴의 `build_system_prompt()`는 이 캐시를 단순 조회(lookup)만 합니다. (`enrich once, read many` 패턴)

---

## 2. OKF 개념 vs Lang2SQL 현재 구조 대응표

| OKF 개념 | Lang2SQL 현재 대응 | 구현 수준 | Gap |
|---|---|---|---|
| **Bundle** (지식 단위 디렉토리) | Guild scope의 KV namespace 전체 | 🟡 유사 | 파일 기반이 아닌 KV — export/versioning 불가 |
| **Concept** (개별 지식 파일) | `FedEntry` (term+definition+synonyms) | 🟡 부분 | `type` 필드 없음, body(설명문) 없음 |
| **type** (Metric/Table/API/...) | `SemanticKind` (metric/dim/rel/rule) | 🟡 부분 | `FedEntry`에는 kind가 없음 — 모두 "용어"로 취급 |
| **YAML frontmatter** | FedEntry JSON (`term, definition, synonyms, inferred`) | 🟡 유사 | `tags`, `timestamp`, `resource`, `applies_to` 누락 |
| **Markdown body** | 없음 | 🔴 미구현 | 풍부한 컨텍스트 기술 불가 — SQL 예제, 주의사항 등 |
| **Cross-link** (`[table](/tables/x.md)`) | `schema_relationships` (`"A.x = B.y"`) | 🟡 부분 | 용어↔테이블, 용어↔용어 관계 없음 |
| **index.md** (계층 탐색) | `build_prompt_section()`이 flat list 생성 | 🔴 미구현 | Progressive disclosure 없음 |
| **log.md** (변경 이력) | `AuditPort` (audit 테이블) | 🟡 유사 | 용어별 변경 이력 추적은 미지원 |

---

## 3. OKF 도입 시 장점

### ✅ 카테고리화된 지식 그래프

현재 `FedEntry`는 `type` 구분 없이 모든 용어가 flat list입니다. OKF의 `type: Metric | Table | Rule | Playbook` 분류를 도입하면 `build_system_prompt`에서 카테고리별 섹션 분리가 가능해집니다. LLM이 "이건 metric 정의, 이건 테이블 설명"을 구분해서 SQL 생성 정확도를 높일 수 있습니다.

### ✅ Markdown body로 풍부한 컨텍스트

현재 definition은 한 줄 string입니다. OKF body에 SQL 예제, edge case, 주의사항, 계산 공식을 담을 수 있습니다.
예: "매출" 정의에 "반품 제외, 세전 기준, `orders.status='paid'` 필터 필수" 같은 상세 맥락 → Text2SQL 오류 감소.

### ✅ Cross-link = 지식 그래프

현재 용어/테이블/관계가 별도 KV 네임스페이스에 분산되어 있습니다. OKF cross-link로 "활성고객" → `[users](/tables/users.md)` → `[주문](/tables/orders.md)` 관계를 그래프로 표현할 수 있습니다. 에이전트가 관련 컨텍스트를 자동 탐색 가능합니다.

### ✅ Git-native 버저닝 + 이식성

KV 기반은 export/diff/PR review가 불가능합니다. OKF bundle을 Git으로 관리하면 semantic-as-code 워크플로우가 실현됩니다. 팀 간 정의 변경을 PR로 리뷰할 수 있고, 로드맵의 `/semantic diff` · `/semantic promote`와 자연스럽게 연결됩니다.

---

## 4. OKF 도입 시 단점 / 주의점

### ❌ 런타임 성능 오버헤드

현재 KV lookup은 O(1) hash입니다. OKF bundle은 디렉토리 탐색 + 파일 I/O + YAML 파싱이 필요합니다. 매 턴마다 `build_system_prompt`가 호출되므로, 파일 기반 읽기는 latency를 증가시킵니다. 캐싱 레이어가 필수입니다.

### ❌ 3-scope federation과의 충돌

OKF는 "하나의 bundle = 하나의 지식 공간"을 가정합니다. Lang2SQL의 guild/channel/member 3-scope override는 OKF에 없는 개념입니다. 스펙을 확장하거나, scope별 별도 bundle + merge layer가 필요해 복잡도가 증가합니다.

### ❌ 미성숙 스펙 (v0.1 draft)

Contradiction handling, faceted search, trust tier 등이 미정의 상태입니다. Lang2SQL이 자체 확장을 추가하면 표준과 diverge할 위험이 있습니다. 커뮤니티 채택 속도에 따라 스펙이 크게 변할 수 있습니다.

### ❌ Discord 실시간 편집과의 간극

현재 `/term_custom`은 Discord에서 즉시 KV write → 다음 턴 반영됩니다. OKF 파일 기반이면 "Discord에서 용어 등록 → .md 파일 생성 → Git commit?" 워크플로우가 비직관적입니다. 실시간 편집 레이어 vs 영속 OKF 레이어를 분리 설계해야 합니다.

---

## 5. 보완 방향 — 어디를 개선해야 하는가

| # | 개선 영역 | 현재 상태 | OKF 기반 보완안 |
|---|---|---|---|
| ① | **FedEntry에 type 추가** | `FedEntry = {term, layer, entity, definition, synonyms, inferred}` | `kind: SemanticKind` 필드 추가. OKF의 `type`과 매핑: Metric, Table, Rule, Dimension |
| ② | **build_system_prompt 구조화** | 문자열 join으로 flat dump | OKF index.md 패턴: 카테고리별 섹션 + progressive disclosure (요약 → 상세는 tool call) |
| ③ | **KV → OKF export/import** | KV에만 존재, export 불가 | `SemanticEntry` ↔ OKF frontmatter 직렬화. `/semantic export` → bundle 생성, `/semantic import` → KV 적재 |
| ④ | **Cross-link 관계 그래프** | `schema_relationships`만 "A.x = B.y" flat list | 용어→테이블, 용어→용어, 테이블→테이블 관계를 OKF markdown link로 표현. `build_system_prompt`에서 관련 concept 자동 주입 |
| ⑤ | **Scope-aware bundle 설계** | 3-scope KV (guild/channel/member) | OKF 자체는 scope 개념 없음 → `scope` frontmatter 확장 또는 scope별 sub-bundle + merge resolver |
| ⑥ | **Prompt 토큰 최적화** | 모든 용어를 system prompt에 주입 | OKF index.md처럼 요약만 주입 + 필요시 개별 concept fetch (tool call) |

### 우선순위 제안

1. **①(데이터 모델)이 선행 조건** — `FedEntry`/`SemanticEntry`에 `kind` 필드 추가 없이는 나머지 단계가 무의미함
2. **④(프롬프트 구조화)는 ①만으로도 즉시 적용 가능** — KV 구조를 그대로 두고 가장 빠르게 효과를 볼 수 있는 win
3. **②③⑤(bundle/resolver/신규 tool)는 다음 단계** — Git 영속화·팀 간 공유가 실제로 필요해지는 시점에 투자

---

## 참고 — As-Is / To-Be 아키텍처 변경 지점 요약

| 변경 항목 | 위치 | 변경 종류 |
|---|---|---|
| ① `FedEntry`/`SemanticEntry`에 `kind` 필드 추가 | `semantic_federation.py`, `semantic/types.py` | 기존 코드 변경 |
| ② OKF bundle 레이어 신규 추가 (Git 영속) | 신규 모듈 | 신규 추가 |
| ③ Scope merge resolver 신규 | 신규 모듈 (`Identity.scope_chain()` 재사용 가능) | 신규 추가 |
| ④ `build_system_prompt()` 카테고리별 섹션 분리 | `harness/system_prompt.py` | 기존 코드 변경 |
| ⑤ `fetch_concept` 신규 tool (OKF concept body 상세 조회) | 신규 tool | 신규 추가 |

> Discord bot, CLI, agent_loop, Safety pipeline 등 나머지 컴포넌트는 변경 없이 그대로 유지됩니다.

---
