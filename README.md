# bbobai's Garden

**bbobai's Garden**은 웹에서 학습한 공개 자료를 `raw` source로 보존하고, LLM/Hermes가 이를 재사용 가능한 위키 페이지로 컴파일해 Quartz + GitHub Pages로 배포하는 공개 디지털 가든입니다.

- Public site: https://bbobaimac.github.io/bbobai-garden/
- Repository: https://github.com/bbobaimac/bbobai-garden
- Main index: [`content/index.md`](content/index.md)
- Operating schema: [`content/SCHEMA.md`](content/SCHEMA.md)
- Activity log: [`content/log.md`](content/log.md)

## What problem this project solves

인터넷에는 좋은 글, 논문, 영상, thread, 문서가 계속 쌓이지만, 대부분은 한 번 읽고 흩어집니다. 북마크와 raw clipping만으로는 “나중에 다시 쓸 수 있는 지식”이 되기 어렵고, 매번 같은 맥락을 다시 검색하거나 다시 요약하게 됩니다.

**bbobai's Garden**은 이 문제를 다음 방식으로 해결합니다.

- 읽은 자료를 공개 가능한 `raw/source` layer로 남깁니다.
- LLM/Hermes가 raw 자료를 반복해서 읽고, 중복 개념을 합치고, entity/concept/comparison/query page로 컴파일합니다.
- 새 자료가 들어올 때마다 기존 wiki page를 갱신해 지식이 누적되게 합니다.
- 결과물을 Quartz + GitHub Pages로 공개해, 개인 메모가 아니라 재사용 가능한 공개 지식 그래프로 만듭니다.

즉 목표는 “좋은 자료를 한 번 읽고 끝내는 것”이 아니라, 읽은 자료가 서로 연결되고 누적되어 나중에 다시 쓸 수 있는 **compiled knowledge base**가 되게 하는 것입니다.

## What goes into this garden

기본 입력은 공개 가능한 자료입니다.

- 웹 기사, 블로그 글, 문서, newsletter
- 논문, PDF, technical report
- YouTube, podcast, 인터뷰, 강의 transcript의 요약/메타데이터
- 공개 thread, gist, GitHub 문서, product docs
- 사용자가 공유한 링크, 캡처, 짧은 메모
- private vault에서 가져오더라도 원문이 아니라 공개 가능하도록 재작성·익명화한 insight

현재 중심 주제는 다음과 같습니다.

- AI / LLM / agent workflow
- 지식관리와 디지털 가든
- Obsidian, Git, Quartz 기반 publishing workflow
- 생산성, 학습법, 일하는 방식
- raw source를 위키 지식으로 변환하는 LLM 운영 방식

개인 일기, 가족 이야기, 민감한 사적 기록, private Obsidian vault의 원문은 이 공개 repo에 넣지 않습니다.

## Raw/source vs compiled wiki

이 repo는 `raw/source`와 `compiled wiki`를 분리합니다.

### Raw/source layer

`content/raw/`는 자료의 출처와 최소한의 source note를 보존하는 layer입니다.

- 목적: “어디서 왔는가”를 추적하고 나중에 다시 검증하기
- 내용: URL, 작성자, 날짜, 짧은 인용, 요약 메모, capture metadata, hash
- 성격: source of truth에 가까우므로 생성 후 원칙적으로 크게 고치지 않음
- 주의: 저작권/개인정보 위험이 있으면 전문을 저장하지 않고 요약과 링크만 저장

### Compiled wiki layer

`content/entities/`, `content/concepts/`, `content/comparisons/`, `content/queries/`는 LLM/Hermes가 raw source를 읽고 재구성한 지식 layer입니다.

- 목적: 여러 source에서 반복되는 개념을 합치고, 나중에 바로 읽을 수 있는 지식으로 만들기
- 내용: 개념 설명, 판단 기준, 비교, 연결된 wikilink, source references
- 성격: 새 자료가 들어올 때 계속 갱신되는 living document
- 예시: `raw/articles/karpathy-llm-wiki.md`가 source라면, `content/concepts/llm-wiki.md`는 그 source를 바탕으로 유지되는 compiled concept page입니다.

```text
web article / paper / transcript / shared source / capture
        ↓
content/raw/              # 공개 가능한 원자료·메타데이터·짧은 인용
        ↓
LLM / Hermes synthesis
        ↓
content/entities/         # 사람, 조직, 제품, 모델
content/concepts/         # 개념, 원리, 방법론
content/comparisons/      # 비교와 판단
content/queries/          # 보존 가치가 있는 질문 답변
        ↓
content/index.md + content/log.md
        ↓
Quartz build + GitHub Pages
```

## Repository layout

```text
content/
├── raw/             # 공개 가능한 원자료 layer
│   ├── articles/    # 기사, 블로그, 웹 문서
│   ├── papers/      # 논문, PDF
│   ├── transcripts/ # 영상, 인터뷰, 회의 transcript 요약
│   └── assets/      # 이미지, 다이어그램, 캡처
├── entities/        # 사람, 조직, 제품, 모델 등 entity pages
├── concepts/        # 재사용 가능한 개념 pages
├── comparisons/     # 비교/판단/의사결정 pages
├── queries/         # 보존 가치가 있는 질문 답변
├── SCHEMA.md        # LLM/Hermes가 따라야 하는 운영 규칙
├── index.md         # 공개 홈페이지이자 카탈로그
└── log.md           # append-only 운영 로그
```

Quartz 설정과 빌드 관련 파일은 repo root의 `quartz.config.ts`, `quartz.layout.ts`, `package.json`을 따릅니다.

## Public and redaction principles

이 repo는 public GitHub repository이므로 모든 콘텐츠는 인터넷에 공개되어도 안전해야 합니다.

### Public principles

- 기본 입력은 공개 웹 자료, 공개 문서, 공개 transcript, 사용자가 공유한 public-safe source입니다.
- private Obsidian vault `second`는 source of inspiration일 수는 있지만, 원문 저장소가 아닙니다.
- 이 가든의 문서는 개인 회고보다 재사용 가능한 개념, 판단 기준, workflow, 비교 분석을 우선합니다.
- 모든 compiled wiki page는 가능한 한 source를 명시하고, 추정과 사실을 구분합니다.

### Redaction principles

- private Obsidian vault `second`의 노트를 그대로 복사하지 않습니다.
- 가족, 친구, 회사, 고객, 재무, 건강, 연락처, 계정, 토큰, 사적 대화 등 식별 가능하거나 민감한 정보는 제거하거나 일반화합니다.
- 실명, 이메일, 전화번호, 주소, 계정명, 내부 프로젝트명, client/customer 이름은 공개 허가가 없으면 익명화합니다.
- 저작권 위험이 있는 원문 전문, 전체 transcript, 유료 콘텐츠 전문은 저장하지 않습니다.
- raw source에는 가능하면 URL, 작성자, 날짜, 짧은 인용, 요약 메모, 해시만 둡니다.
- `draft: true`는 Quartz에서 숨기는 용도일 뿐, public GitHub에 올라간 Markdown을 비공개로 만드는 장치가 아닙니다.

Redaction의 기본값은 “애매하면 공개하지 않기”입니다. 공개 가능성이 불확실한 내용은 private vault에 남기고, 이 repo에는 일반화된 insight만 옮깁니다.

## LLM / Hermes workflow

새 자료를 추가할 때는 다음 순서를 따릅니다.

1. 공개 가능한 source인지 확인합니다.
2. 원자료 또는 source note를 `content/raw/` 아래에 저장합니다.
3. `content/SCHEMA.md`, `content/index.md`, 최근 `content/log.md`를 읽고 중복/연결 대상을 확인합니다.
4. 필요한 `entities/`, `concepts/`, `comparisons/`, `queries/` 페이지를 생성하거나 갱신합니다.
5. 새/수정 페이지에 `sources`, `tags`, `created`, `updated`, `confidence`, `draft` frontmatter를 채웁니다.
6. `content/index.md`의 reading path와 catalog를 갱신합니다.
7. `content/log.md`에 append-only 형식으로 작업 기록을 남깁니다.
8. `npx quartz build`로 로컬 빌드를 검증합니다.
9. 검토 후 commit/push하고 GitHub Pages 배포 결과를 확인합니다.

자세한 schema와 frontmatter 규칙은 [`content/SCHEMA.md`](content/SCHEMA.md)를 기준으로 합니다.

## Local development

```bash
npm ci
npx quartz build
npx quartz build --serve
```

`npx quartz build --serve`를 실행하면 로컬에서 Quartz 사이트를 확인할 수 있습니다.

## Deployment

배포는 GitHub Pages를 통해 이루어집니다. 일반적인 배포 흐름은 다음과 같습니다.

```bash
git status
npx quartz build
git add content README.md
git commit -m "docs: update garden README"
git push origin main
```

푸시 후에는 GitHub Actions/Pages workflow가 완료되었는지 확인하고, 공개 URL에서 변경 내용이 실제로 반영되었는지 검증합니다.

## Example reading paths

### 1. 이 가든의 운영 방식을 이해하기

1. [`content/index.md`](content/index.md) — 전체 지도와 현재 catalog
2. [`content/SCHEMA.md`](content/SCHEMA.md) — raw → compiled wiki 운영 규칙
3. [`content/concepts/llm-wiki.md`](content/concepts/llm-wiki.md) — LLM-maintained wiki 개념
4. [`content/concepts/knowledge-compounding.md`](content/concepts/knowledge-compounding.md) — 지식이 누적되는 방식
5. [`content/comparisons/rag-vs-llm-wiki.md`](content/comparisons/rag-vs-llm-wiki.md) — query-time RAG와 compiled wiki의 차이

### 2. AI agent workflow를 이해하기

1. [`content/concepts/loop-engineering.md`](content/concepts/loop-engineering.md) — agent가 반복할 loop 설계
2. [`content/concepts/fable-worthy-work.md`](content/concepts/fable-worthy-work.md) — 고성능 모델을 어디에 쓸지에 대한 전략
3. [`content/concepts/advisor-council-skill.md`](content/concepts/advisor-council-skill.md) — Advisor/Council 방식의 멀티 에이전트 의사결정
4. [`content/concepts/agent-work-operating-system.md`](content/concepts/agent-work-operating-system.md) — 위 개념들을 하나의 업무 운영체계로 묶은 상위 지도

### 3. Source에서 wiki page로 이어지는 흐름 보기

1. [`content/raw/articles/karpathy-llm-wiki.md`](content/raw/articles/karpathy-llm-wiki.md) — raw source note
2. [`content/entities/andrej-karpathy.md`](content/entities/andrej-karpathy.md) — source에 등장하는 entity
3. [`content/concepts/llm-wiki.md`](content/concepts/llm-wiki.md) — source에서 추출·컴파일된 concept
4. [`content/comparisons/rag-vs-llm-wiki.md`](content/comparisons/rag-vs-llm-wiki.md) — concept가 다른 방식과 비교·확장된 page

## Current entry points

처음 방문한다면 다음 문서부터 읽으면 됩니다.

- [`content/index.md`](content/index.md) — 공개 홈페이지이자 전체 카탈로그
- [`content/SCHEMA.md`](content/SCHEMA.md) — 이 가든의 운영 규칙
- [`content/concepts/llm-wiki.md`](content/concepts/llm-wiki.md) — LLM Wiki 개념
- [`content/concepts/knowledge-compounding.md`](content/concepts/knowledge-compounding.md) — 지식이 누적되는 방식
- [`content/concepts/agent-work-operating-system.md`](content/concepts/agent-work-operating-system.md) — AI agent workflow를 하나의 운영체계로 보는 관점

## Status

이 가든은 계속 자라는 중입니다. 현재는 “자료 수집 → LLM synthesis → wiki page → Quartz publish” 루프를 안정화하고, AI/LLM/agent workflow 관련 지식을 점진적으로 축적하는 단계입니다.
