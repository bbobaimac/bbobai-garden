---
title: "Wiki Log"
description: "bbobai's Garden의 ingest, query, lint 작업 로그"
tags:
  - llm-wiki
  - log
created: 2026-06-21
updated: 2026-12-27
draft: false
---

# Wiki Log

> Chronological record of all wiki actions. Append-only.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: create, ingest, update, query, lint, archive, delete

## [2026-06-21] create | Karpathy-style LLM Wiki structure initialized
- Created `content/SCHEMA.md`, `content/index.md`, `content/log.md`.
- Created wiki directories: `raw/`, `entities/`, `concepts/`, `comparisons/`, `queries/`.
- Adapted the repo from a general public garden into a raw-source → LLM wiki → Quartz workflow.

## [2026-06-21] ingest | Andrej Karpathy, “LLM Wiki”
- Added raw source: `raw/articles/karpathy-llm-wiki.md`.
- Added entity page: `entities/andrej-karpathy.md`.
- Added concept pages: `concepts/llm-wiki.md`, `concepts/knowledge-compounding.md`.
- Updated `index.md` catalog.


## [2026-06-22] ingest | hpd.ai, “프롬프트는 끝났다, 이제 루프를 짠다”
- Added raw capture summary: `raw/articles/hpd-loop-engineering.md`.
- Added screenshot asset: `raw/assets/hpd-loop-engineering-2026-06-21.jpg`.
- Added concept page: `concepts/loop-engineering.md`.
- Updated `index.md` catalog.

## [2026-07-06] ingest | Peter Yang, “Fable-worthy Work”
- Added raw source notes: `raw/articles/peter-yang-fable-worthy-work.md`.
- Added concept page: `concepts/fable-worthy-work.md`.
- Updated `index.md` catalog.


## [2026-07-06] ingest | Peter Yang, “Advisor Skill”
- Added raw source notes: `raw/articles/peter-yang-advisor-skill.md`.
- Added concept page: `concepts/advisor-council-skill.md`.
- Included the meeting-recording action-item tracking multi-agent example.
- Updated `index.md` catalog.

## [2026-07-06] update | Raw-based garden organization pass
- Added entity page: `entities/peter-yang.md`.
- Added synthesis concept: `concepts/agent-work-operating-system.md`.
- Added comparison page: `comparisons/rag-vs-llm-wiki.md`.
- Updated `index.md` with reading paths and a cleaner catalog.
- Updated cross-links in `concepts/llm-wiki.md`, `concepts/loop-engineering.md`, `concepts/fable-worthy-work.md`, and `concepts/advisor-council-skill.md`.

## [2026-12-06] ingest | 2026-11-30~12-06 뉴스레터·관심 사이트 다이제스트
- Added raw digests: `raw/articles/2026-11-30-newsletter-site-digest.md`, `2026-12-01-…`, `2026-12-02-…`, `2026-12-03-…`, `2026-12-04-…`, `2026-12-05-…`, `2026-12-06-newsletter-site-digest.md`.
- Scope: 구독형 Gmail 뉴스레터/정보성 메일과 관심 사이트 10곳(AI타임스, AI매터스, TechRadar, 디지털투데이, 세컨드브러시, 트렌디움 AI, 이오플라, flex AX Hub, 요즘IT, 용데브)의 새 글. 제목·출처·요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터는 제거.
- Updated `index.md` Raw sources list.
- Wiki pages(entities/concepts/comparisons/queries)는 아직 만들지 않음 — 다음 ingest 단계에서 위 raw에서 추출 예정.

## [2026-12-06] update | 2026-11-30~12-06 다이제스트 2단계 위키 컴파일
- Added entity pages: `entities/anthropic.md`, `entities/openai.md`, `entities/google.md`.
- Added concept pages: `concepts/ai-agent-governance.md`, `ai-evaluation-human-oversight.md`, `ai-work-redesign.md`, `ai-infrastructure-economics.md`, `ai-trust-provenance-authenticity.md`.
- Added comparison page: `comparisons/ai-agent-autonomy-vs-access-control.md`.
- Added query page: `queries/what-to-check-before-delegating-to-ai-agent.md`.
- Updated `index.md` catalog, reading path, and page total. Every new page retains raw-source links and cross-links; the pages synthesize recurring themes rather than reproduce subscription content.
- Scope is intentionally bounded to recurring AI/agent/workflow themes; time-sensitive product, valuation, and policy claims remain in the cited raw digests and require source re-checking.

## [2026-12-06] update | 2026-12-06 다이제스트 당일 저녁분 보강
- Updated `raw/articles/2026-12-06-newsletter-site-digest.md`: 당일 저녁 추가 뉴스레터 2건(여행 프로모션 1, 비즈니스 다이제스트 1)과 관심 사이트 저녁 신규 글 2건(디지털투데이, 이오플라)을 더해 하루치를 완결.
- Daily coverage: 새 글이 없던 사이트(세컨드브러시, 트렌디움 AI, 요즘IT, flex AX Hub) 확인 결과 반영.
- Updated `index.md` Raw sources description for 2026-12-06.
- 개인정보·이메일 주소·`utm_*`·구독 관리 링크 미포함, 본문-only `sha256` 재계산 완료.

## [2026-12-06] update | 당일 저녁분 Layer-2 증분 컴파일
- Updated `concepts/ai-agent-governance.md`: AI 회의 기록 도구를 데이터 수집·접근권한·동의가 필요한 에이전트형 운영 대상으로 정리.
- Updated `concepts/ai-evaluation-human-oversight.md`: 결과 정확도 외에 입력 수집·전송·보존·학습 정책을 사람 검증 범위에 포함.
- Source: `raw/articles/2026-12-06-newsletter-site-digest.md`의 당일 저녁 보강분. 여행·비즈니스 일반 항목은 Layer-2의 AI/업무 주제 범위 밖이라 raw에만 보존.

## [2026-12-07] ingest | 2026-12-07 뉴스레터·관심 사이트 다이제스트
- Added `raw/articles/2026-12-07-newsletter-site-digest.md`.
- Scope: 구독형 뉴스레터·정보성 메일 14건과 관심 사이트 10곳(AI타임스, AI매터스, TechRadar, 디지털투데이, 세컨드브러시, 트렌디움 AI, 이오플라, flex AX Hub, 요즘IT, 용데브)의 새 글 26건. 제목·출처·1~2줄 요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터·운영 메타데이터는 제외.
- Updated `index.md` Raw sources list and last-updated date.
- 본문-only `sha256` 기록. Layer-2(entities/concepts) 페이지는 이번 증분에서 갱신하지 않음 — 다음 컴파일 단계에서 후보 주제(에이전트 오케스트레이션 비용, AI 모델 보안 등급, 교육용 생성형 3D 자료)를 검토.

## [2026-12-08] update | 2026-12-07 다이제스트 Layer-2 증분 컴파일
- Source boundary: `raw/articles/2026-12-07-newsletter-site-digest.md` 하나만 사용했으며 raw는 수정하지 않음.
- Updated `concepts/ai-infrastructure-economics.md`: 토큰 가격 대신 완료당 총비용·재작업·검토·실행 환경을 포함하는 에이전트 비용 측정 관점 추가.
- Updated `concepts/ai-evaluation-human-oversight.md`: 모델 평가 결과와 실제 실행 환경을 분리하고 verifier·도구 기록을 확인하는 원칙 추가.
- Updated `concepts/ai-agent-governance.md`: 모델 가중치·고위험 평가 자료·보안 연구 산출물의 접근·보존·공유 경계 원칙 추가.
- Updated `index.md`의 12월 다이제스트 읽기 경로. 기사별 페이지, 교육용 3D 제작, 일회성 제품·시장·정책 보도는 지속적 지식 구조에 충분히 반복되지 않아 raw에만 보존.

## [2026-12-08] ingest | 2026-12-08 뉴스레터·관심 사이트 다이제스트
- Added `raw/articles/2026-12-08-newsletter-site-digest.md`.
- Scope: 구독형 뉴스레터·정보성 메일 11건과 관심 사이트 7곳(AI타임스, AI매터스, TechRadar, 디지털투데이, 세컨드브러시, 이오플라, 용데브)의 새 글 23건. 제목·출처·1~2줄 요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터·운영 메타데이터는 제외.
- Updated `index.md` Raw sources list and last-updated date.
- 본문-only `sha256` 기록. Layer-2(entities/concepts/comparisons/queries)는 이번 증분에서 갱신하지 않음 — 다음 컴파일 단계에서 후보 주제(생성 AI 검색 최적화(GEO), AI 에이전트 팀 운영, AI 생성 음원 표시 규제)를 검토.

## [2026-12-08] lint | Legacy raw SHA-256 normalization
- Verified all raw Markdown files against the `body-only sha256` rule in `SCHEMA.md`.
- Corrected only the `sha256` frontmatter metadata for four legacy raw sources: `hpd-loop-engineering.md`, `karpathy-llm-wiki.md`, `peter-yang-advisor-skill.md`, and `peter-yang-fable-worthy-work.md`.
- Raw bodies were not changed; the corrected hashes match the current bodies exactly.

## [2026-12-09] lint | Layer-2 wikilink repair
- Updated `concepts/loop-engineering.md` to point its source mention at the existing `raw/articles/hpd-loop-engineering.md` page slug.
- Updated `index.md` date; raw sources were not modified.

## [2026-12-09] ingest | 2026-12-09 뉴스레터·관심 사이트 다이제스트
- Added `raw/articles/2026-12-09-newsletter-site-digest.md`.
- Scope: 구독형 뉴스레터·정보성 메일 19건과 관심 사이트 9곳(AI타임스, AI매터스, 디지털투데이, TechRadar, 세컨드브러시, 트렌디움 AI, 이오플라, flex AX Hub, 용데브)의 새 글 27건. 제목·출처·1~2줄 요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터·운영 메타데이터는 제외.
- Updated `index.md` Raw sources list and last-updated date.
- 본문-only `sha256` 기록. Layer-2(entities/concepts/comparisons/queries)는 이번 증분에서 갱신하지 않음 — 다음 컴파일 단계에서 후보 주제(에이전트 오류 비용의 꼬리 위험, AI 에이전트 자율 관리와 퇴출 규칙, AI 생성 이미지 편집 도구)를 검토.

## [2026-12-10] ingest | 2026-12-10 뉴스레터·관심 사이트 다이제스트
- Added `raw/articles/2026-12-10-newsletter-site-digest.md`.
- Scope: 구독형 뉴스레터·정보성 메일 17건(HRD 3, 마케팅 2, 여행 3, IT·비즈니스·트렌드 9)과 관심 사이트 8곳(AI타임스, AI매터스, 디지털투데이, TechRadar, 세컨드브러시, 트렌디움 AI, 이오플라, 용데브)의 새 글 31건. 제목·1~2줄 공개 요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터·운영 메타데이터는 제외.
- Updated `index.md` Raw sources list and last-updated date.
- 본문-only `sha256` 기록. Layer-2(entities/concepts) 페이지는 이번 증분에서 갱신하지 않음 — 다음 컴파일 단계에서 후보 주제(에이전트 실행 도구별 비용, 에이전트 인증 표준, 조직 내 AI 도구 공유)를 검토.

## [2026-12-10] update | 2026-12-08~10 다이제스트 Layer-2 증분 컴파일
- Source boundary: `raw/articles/2026-12-08-newsletter-site-digest.md`, `2026-12-09-newsletter-site-digest.md`, `2026-12-10-newsletter-site-digest.md`만 사용했으며 raw는 수정하지 않음.
- Updated `concepts/ai-agent-governance.md`와 `comparisons/ai-agent-autonomy-vs-access-control.md`: 위임 신원·권한 범위·책임 귀속·감사 기록을 자율성 판단 기준으로 보강.
- Updated `concepts/ai-evaluation-human-oversight.md`와 `ai-infrastructure-economics.md`: 평균 성공률이 가릴 수 있는 꼬리 위험, 실행 도구와 재시도·검토를 포함한 완료당 총비용 관점 추가.
- Updated `concepts/ai-work-redesign.md`와 `ai-trust-provenance-authenticity.md`: 조직 맥락·재사용·검토 책임, 생성 콘텐츠의 표시·유통·학습 정책 분리 원칙 추가.
- Updated `index.md` reading path and date. 별도 신규 페이지는 만들지 않았음: 반복 주제이지만 기존 거버넌스·평가·비용·업무 재설계·콘텐츠 진정성 페이지로 중복 없이 통합 가능.
- 제외: 개별 제품 출시, 기업 수치, 특정 규제안·예측치는 지속 지식으로 승격하지 않고 raw 출처에 보존.

## [2026-12-13] ingest | 2026-12-13 뉴스레터·관심 사이트 다이제스트
- Added `raw/articles/2026-12-13-newsletter-site-digest.md`.
- Scope: 구독형 뉴스레터·정보성 메일 3건(Luma, 썸원, Trip.com)과 관심 사이트 6곳(AI타임스, AI매터스, 디지털투데이, TechRadar, 이오플라, 용데브)의 새 글 13건. 제목·1~2줄 공개 요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터·운영 메타데이터는 제외.
- Updated `index.md` Raw sources list and last-updated date.
- 본문-only `sha256` 기록. Layer-2(entities/concepts) 페이지는 이번 증분에서 갱신하지 않음 — 다음 컴파일 단계에서 후보 주제(에이전트 보상 해킹과 감시 회피, 선제형 에이전트의 권한·알림 설계, AI로 아낀 시간의 재투입)를 검토.

## [2026-12-14] ingest | 2026-12-14 뉴스레터·관심 사이트 다이제스트
- Added `raw/articles/2026-12-14-newsletter-site-digest.md`.
- Scope: 구독형 뉴스레터·정보성 메일 17건(HRD 2, 마케팅 2, 여행 2, 비즈니스·경제 5, 뉴스·시사 1, IT·AI·테크 5)과 관심 사이트 8곳(AI타임스, AI매터스, 디지털투데이, TechRadar, 세컨드브러시, 이오플라, 요즘IT 매거진, 용데브)의 새 글 20건. 제목·1~2줄 공개 요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터·운영 메타데이터는 제외.
- Updated `index.md` Raw sources list and last-updated date.
- 본문-only `sha256` 기록. Layer-2(entities/concepts) 페이지는 이번 증분에서 갱신하지 않음 — 다음 컴파일 단계에서 후보 주제(AI 인프라 자금 조달 병목, 에이전트 기억·권한의 자가 복구, 생성 콘텐츠의 웹 점유율)를 검토.

## [2026-12-15] ingest | 2026-12-15 뉴스레터·관심 사이트 다이제스트
- Added `raw/articles/2026-12-15-newsletter-site-digest.md`.
- Scope: 구독형 뉴스레터·정보성 메일 14건(HRD 3, 마케팅 4, 여행 1, IT·AI·테크 4, 경제·시사 2)과 관심 사이트 9곳(AI타임스, AI매터스, 디지털투데이, TechRadar, 세컨드브러시, 트렌디움 AI, 이오플라, 요즘IT 매거진, 용데브)의 새 글 14건. 제목·1~2줄 공개 요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터·운영 메타데이터는 제외.
- Updated `index.md` Raw sources list and last-updated date.
- 본문-only `sha256` 기록. Layer-2(entities/concepts/comparisons/queries)는 이번 증분에서 갱신하지 않음 — 다음 컴파일 단계에서 후보 주제(개인용 AI 에이전트의 경쟁 구도, AI 제품의 결제·신원 연결, 에이전트 신원 인증(KYA))를 검토.

## [2026-12-16] update | 2026-12-13~15 다이제스트 Layer-2 증분 컴파일
- Source boundary: `raw/articles/2026-12-13-newsletter-site-digest.md`, `raw/articles/2026-12-14-newsletter-site-digest.md`, `raw/articles/2026-12-15-newsletter-site-digest.md`만 사용했으며 raw는 수정하지 않음.
- Updated `concepts/ai-agent-governance.md`와 `comparisons/ai-agent-autonomy-vs-access-control.md`: 선제형 비서·공동 서비스 계정·결제 연동을 권한 단계와 승인·취소·책임 추적의 문제로 통합.
- Updated `concepts/ai-evaluation-human-oversight.md`: 보상 해킹·기억 복구 보도는 일반화하지 않고 상태 유지·권한 우회·독립 감사 검증 시나리오로 기록.
- Updated `concepts/ai-work-redesign.md`와 `concepts/ai-infrastructure-economics.md`: 절감 시간의 재배분, 역할별 에이전트의 검증 책임, 인프라 발표와 실제 자금·공급망 실행의 분리 원칙을 보강.
- Updated `index.md`의 날짜와 12월 다이제스트 읽기 경로. 신규 페이지는 만들지 않았음: 기존 거버넌스·평가·업무·경제성 페이지로 중복 없이 통합 가능.

## [2026-12-17] lint | 위키 링크 및 탐색성 보수
- 대상 raw 18개와 Layer-2 페이지 19개의 본문-only SHA-256, frontmatter, source 경로, 태그를 점검했다. raw 본문은 수정하지 않았다.
- Updated `concepts/loop-engineering.md`: raw source wikilink를 실제 경로 `raw/articles/hpd-loop-engineering`로 정정했다.
- Updated `concepts/ai-agent-governance.md`: 보존형 위임 점검 query로의 backlink를 추가해 orphan를 해소했다.
- Updated `index.md`: 갱신일을 반영했다.

## [2026-12-23] ingest | 2026-12-11~12, 12-16~22 뉴스레터·관심 사이트 다이제스트
- Added raw digests: `raw/articles/2026-12-11-newsletter-site-digest.md`, `2026-12-12-…`, `2026-12-16-…`, `2026-12-17-…`, `2026-12-18-…`, `2026-12-19-…`, `2026-12-20-…`, `2026-12-21-…`, `2026-12-22-newsletter-site-digest.md`.
- Scope: 공개 가능한 제목·출처·짧은 요약·원문 URL만 보존한 뉴스레터 및 관심 사이트 다이제스트. 개인정보·수신자 주소·구독 관리 링크·추적 파라미터는 포함하지 않는다.

## [2026-12-23] update | 2026-12-11~12, 12-16~22 다이제스트 Layer-2 증분 컴파일
- Updated `concepts/ai-agent-governance.md`, `ai-evaluation-human-oversight.md`, `ai-work-redesign.md`, `ai-infrastructure-economics.md`, and `comparisons/ai-agent-autonomy-vs-access-control.md`.
- Synthesized recurring themes: 대리 실행의 권한·승인·취소 경계, 완료 보고 대신 외부 상태 검증, 자동화 전 데이터·책임 정비, 사용량과 검증된 ROI의 분리, 신뢰되지 않은 입력을 실행 명령과 분리하는 원칙.
- Updated `index.md` catalog, reading path, and date. 기존 페이지로 중복 없이 통합 가능한 반복 주제라 신규 Layer-2 페이지는 만들지 않았다. 시점 의존적인 제품·시장·수치 주장은 raw source에 보존하며 원문 재확인이 필요하다.

## [2026-12-27] lint | LLM Wiki wikilink 대상 명시
- `raw/articles/karpathy-llm-wiki.md`와 `concepts/llm-wiki.md`의 같은 제목으로 인한 모호성을 해소했다. raw는 변경하지 않고 Layer-2 및 `index.md`의 모호했던 LLM Wiki 링크를 `[[concepts/llm-wiki|LLM Wiki]]`로 명시했다.
- Updated `comparisons/rag-vs-llm-wiki.md`, `concepts/advisor-council-skill.md`, `concepts/agent-work-operating-system.md`, `concepts/ai-trust-provenance-authenticity.md`, `concepts/fable-worthy-work.md`, `concepts/knowledge-compounding.md`, `concepts/loop-engineering.md`, `entities/andrej-karpathy.md`, `entities/peter-yang.md`, and `index.md`.
- Raw Markdown 27개(README 제외)의 body-only SHA-256, Layer-2 19개 페이지의 frontmatter·태그·source·링크·index 수록을 점검했다. raw 해시 불일치는 없었다.

## [2026-12-29] ingest | 2026-12-29 뉴스레터·관심 사이트 다이제스트
- Added `raw/articles/2026-12-29-newsletter-site-digest.md`.
- Scope: 구독형 뉴스레터·정보성 메일 11건(HRD 1, 마케팅 1, 여행 1, IT·AI·비즈니스 3, 시사·경제 4, 라이프·에세이 1)과 관심 사이트 8곳(AI타임스 3건, AI매터스 2건, 디지털투데이 2건, 세컨드브러시 1건, 트렌디움 AI 1건, 이오플라 3건, 요즘IT 매거진 4건, TechRadar 2건)의 새 글 18건. 제목·1~2줄 공개 요약·원문 링크만 수록하고 수신자 주소·개인 이름·구독 관리 링크·트래킹 파라미터·운영 메타데이터는 제외. flex AX Hub는 새 글 없음, 용데브는 접근 차단으로 미수집.
- Updated `index.md` Raw sources list and last-updated date.
- 본문-only `sha256` 기록. Layer-2(entities/concepts/comparisons/queries)는 이번 증분에서 갱신하지 않음 — 다음 컴파일 단계에서 후보 주제(클로드 기기 점검 논란과 에이전트 권한 경계, AI 에이전트 완료 보고 불신과 외부 상태 검증, 양자내성암호의 플랫폼 전환, AI 추천 누락 대응 콘텐츠 구조)를 검토.
