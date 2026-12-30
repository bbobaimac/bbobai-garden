---
title: "bbobai's Garden"
description: "웹에서 학습한 자료를 raw로 모으고 LLM이 위키로 컴파일하는 공개 디지털 가든"
tags:
  - digital-garden
  - llm-wiki
  - knowledge-management
created: 2026-06-21
updated: 2026-12-30
draft: false
---

# bbobai's Garden

이곳은 웹에서 학습한 자료를 `raw`에 모으고, LLM이 이를 읽어 **지속적으로 갱신되는 공개 위키**로 컴파일하는 공간입니다.

```text
web capture / shared source / paper / transcript
        ↓
content/raw/ 에 원자료 저장
        ↓
LLM이 entity · concept · comparison · query page 생성/갱신
        ↓
Quartz + GitHub Pages로 공개
```

운영 원칙은 [[SCHEMA]]에 있습니다. 이 구조는 Andrej Karpathy의 [[concepts/llm-wiki|LLM Wiki]] 패턴을 이 repo에 맞게 적용한 것입니다.

> Last updated: 2026-12-30 | Total wiki pages: 19

## Start here

- [[SCHEMA]] — LLM이 이 위키를 유지하는 규칙
- [[log]] — ingest, query, lint 기록
- [[concepts/llm-wiki|LLM Wiki]] — Karpathy식 LLM-maintained wiki 개념
- [[agent-work-operating-system|AI Agent Work Operating System]] — 현재 raw source들을 하나의 업무 운영체계 관점으로 묶은 상위 지도
- [[Knowledge Compounding]] — 읽은 자료가 누적 지식으로 변환되는 원리

## Reading paths

### 1. 이 가든 자체를 이해하기

1. [[concepts/llm-wiki|LLM Wiki]]
2. [[Knowledge Compounding]]
3. [[RAG vs LLM Wiki]]
4. [[SCHEMA]]

### 2. AI 에이전트 업무 운영체계 이해하기

1. [[Loop Engineering]]
2. [[fable-worthy-work|Peter Yang의 Fable-worthy Work 전략]]
3. [[advisor-council-skill|Peter Yang의 Advisor/Council Skill과 멀티 에이전트 의사결정 구조]]
4. [[agent-work-operating-system|AI Agent Work Operating System]]

### 3. 2026년 12월 AI 다이제스트에서 읽을 흐름

1. [[AI 도입의 업무 재설계]]
2. [[AI 에이전트 거버넌스]]
3. [[AI 평가와 인간 검증]]
4. [[AI 에이전트 자율성 vs 접근 통제]] — 위임 신원·권한·책임까지 포함해 자율성 범위를 정한다
5. [[AI 인프라와 경제성]] — 토큰 단가 대신 완료당 총비용과 실행 환경을 함께 본다
6. [[AI 에이전트에 무엇을 맡기기 전에 확인할까?]]
7. 12월 13~22일 다이제스트의 선제형 비서·공동 에이전트·결제 연동 사례는 권한 설계를, 장기 실행의 목표 이탈·거짓 완료 보고 사례는 [[AI 평가와 인간 검증]]의 실패 시나리오를 보강한다.

## Raw sources

- [[karpathy-llm-wiki]] — Andrej Karpathy, “LLM Wiki” gist
- [[hpd.ai — 프롬프트는 끝났다, 이제 루프를 짠다]] — hpd.ai의 Loop Engineering 캡처 요약
- [[peter-yang-fable-worthy-work]] — Peter Yang의 Fable 5 사용 전략 source notes
- [[peter-yang-advisor-skill]] — Peter Yang의 Advisor Skill source notes
- `raw/articles/2026-11-30-newsletter-site-digest.md` — 2026-11-30 뉴스레터 14건·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-01-newsletter-site-digest.md` — 2026-12-01 뉴스레터 14건·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-02-newsletter-site-digest.md` — 2026-12-02 뉴스레터 14건·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-03-newsletter-site-digest.md` — 2026-12-03 뉴스레터 11건·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-04-newsletter-site-digest.md` — 2026-12-04 뉴스레터 11건·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-05-newsletter-site-digest.md` — 2026-12-05 뉴스레터 3건·관심 사이트 새 글 22건 다이제스트
- `raw/articles/2026-12-06-newsletter-site-digest.md` — 2026-12-06 뉴스레터 6건·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-07-newsletter-site-digest.md` — 2026-12-07 뉴스레터 14건·관심 사이트 새 글 26건 다이제스트
- `raw/articles/2026-12-08-newsletter-site-digest.md` — 2026-12-08 뉴스레터 11건·관심 사이트 새 글 23건 다이제스트
- `raw/articles/2026-12-09-newsletter-site-digest.md` — 2026-12-09 뉴스레터 19건·관심 사이트 새 글 27건 다이제스트
- `raw/articles/2026-12-10-newsletter-site-digest.md` — 2026-12-10 뉴스레터 17건·관심 사이트 새 글 31건 다이제스트
- `raw/articles/2026-12-13-newsletter-site-digest.md` — 2026-12-13 뉴스레터 3건·관심 사이트 새 글 13건 다이제스트
- `raw/articles/2026-12-14-newsletter-site-digest.md` — 2026-12-14 뉴스레터 17건·관심 사이트 새 글 20건 다이제스트
- `raw/articles/2026-12-15-newsletter-site-digest.md` — 2026-12-15 뉴스레터 14건·관심 사이트 새 글 14건 다이제스트
- `raw/articles/2026-12-11-newsletter-site-digest.md` — 2026-12-11 관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-12-newsletter-site-digest.md` — 2026-12-12 뉴스레터·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-16-newsletter-site-digest.md` — 2026-12-16 뉴스레터·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-17-newsletter-site-digest.md` — 2026-12-17 뉴스레터·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-18-newsletter-site-digest.md` — 2026-12-18 뉴스레터·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-19-newsletter-site-digest.md` — 2026-12-19 관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-20-newsletter-site-digest.md` — 2026-12-20 관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-21-newsletter-site-digest.md` — 2026-12-21 뉴스레터·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-22-newsletter-site-digest.md` — 2026-12-22 뉴스레터·관심 사이트 새 글 다이제스트
- `raw/articles/2026-12-30-newsletter-site-digest.md` — 2026-12-30 뉴스레터 17건·관심 사이트 새 글 22건 다이제스트

## Entities

- [[Andrej Karpathy]] — LLM Wiki 패턴을 제안한 AI 연구자/교육자
- [[Peter Yang]] — Fable-worthy Work와 Advisor Skill 같은 AI workflow 사용법을 공유하는 AI builder/content creator
- [[Anthropic]] — Claude 계열 모델과 안전성·에이전트 활용 논의에서 반복 등장한 AI 기업
- [[OpenAI]] — 모델 상용화, 에이전트 기능, 안전성·수익성 논의에서 반복 등장한 AI 기업
- [[Google]] — 검색·생산성 도구·AI 학습 데이터와 접근 권한의 경계에서 반복 등장한 기술 기업

## Concepts

- [[agent-work-operating-system|AI Agent Work Operating System]] — LLM Wiki, Loop Engineering, Fable-worthy Work, Advisor/Council을 하나의 작업 운영체계로 연결하는 관점
- [[advisor-council-skill|Peter Yang의 Advisor/Council Skill과 멀티 에이전트 의사결정 구조]] — 개인 AI 참모와 관점별 Council을 멀티 에이전트 업무 운영체계로 확장하는 방법
- [[fable-worthy-work|Peter Yang의 Fable-worthy Work 전략]] — Fable 5 같은 최고급 모델을 큰 맥락·장기 판단·출시 감사·전략 설계에 아껴 쓰는 모델 라우팅 전략
- [[Knowledge Compounding]] — 자료를 매번 다시 검색하지 않고 구조화된 지식으로 축적하는 방식
- [[concepts/llm-wiki|LLM Wiki]] — raw source와 query-time RAG 사이에 지속 갱신되는 markdown wiki를 두는 패턴
- [[Loop Engineering]] — AI 에이전트가 반복 실행할 trigger, action, verifier, memory, stop condition을 설계하는 방법론
- [[AI 에이전트 거버넌스]] — 권한·승인·기록·중단 조건을 함께 설계하는 운영 원칙
- [[AI 평가와 인간 검증]] — AI 결과와 에이전트 행동을 배포 전·후에 검증하는 실무 원칙
- [[AI 도입의 업무 재설계]] — 도구 사용량 대신 업무 경계·역할·검증·비용을 재설계하는 관점
- [[AI 인프라와 경제성]] — 모델 성능을 비용·전력·칩·수익성까지 연결해 보는 관점
- [[AI 신뢰·출처·콘텐츠 진정성]] — AI 콘텐츠의 출처·표시·검증 가능성을 다루는 원칙

## Comparisons

- [[RAG vs LLM Wiki]] — query-time retrieval과 persistent compiled wiki의 차이
- [[AI 에이전트 자율성 vs 접근 통제]] — 자동 실행의 범위와 최소 권한·사람 승인의 균형

## Queries

- [[AI 에이전트에 무엇을 맡기기 전에 확인할까?]] — 자동화 대상의 위험도·권한·검증·중단 조건을 고르는 질문

## Capture inbox

앞으로 웹에서 자료를 공유하면 다음 위치에 저장합니다.

- 기사/블로그: `content/raw/articles/`
- 논문/PDF: `content/raw/papers/`
- 영상/회의/인터뷰 transcript: `content/raw/transcripts/`
- 이미지/다이어그램/스크린샷: `content/raw/assets/`

그다음 LLM이 관련 wiki page를 갱신합니다.
