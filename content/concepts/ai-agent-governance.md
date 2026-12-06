---
title: "AI 에이전트 거버넌스"
description: "AI 에이전트에 일을 맡길 때 권한, 승인, 기록, 중단 조건을 함께 설계하는 운영 원칙"
type: concept
tags:
  - ai
  - agent
  - workflow
  - tooling
sources:
  - raw/articles/2026-11-30-newsletter-site-digest.md
  - raw/articles/2026-12-03-newsletter-site-digest.md
  - raw/articles/2026-12-04-newsletter-site-digest.md
  - raw/articles/2026-12-05-newsletter-site-digest.md
  - raw/articles/2026-12-06-newsletter-site-digest.md
created: 2026-12-06
updated: 2026-12-06
confidence: medium
draft: false
---

# AI 에이전트 거버넌스

AI 에이전트 거버넌스는 모델의 능력보다 먼저, **무엇을 할 수 있고 누가 언제 확인하며 어떻게 멈추는가**를 정하는 운영 설계다. 다이제스트에는 외부 서비스의 에이전트 제한, 공공 API·계정·인증 장벽, 자동화 전 사전 합의의 필요성이 반복된다.

## 최소 운영 단위

1. **업무 경계**: 허용 업무와 금지 업무를 구분한다. 검색·초안·분류와 결제·권한 변경·외부 게시를 같은 수준으로 취급하지 않는다.
2. **권한 경계**: 전용 계정·최소 권한·읽기/쓰기 분리·민감정보 비노출을 기본값으로 둔다.
3. **확인 지점**: 되돌리기 어려운 실행, 대외 발신, 금전·계정·개인정보 처리는 사람 승인을 요구한다.
4. **기록과 중단**: 실행 근거·입력·결과를 남기고, 이상 행동·오류·비용 한도를 감지하면 중단할 수 있어야 한다.

이 구조는 [[Loop Engineering]]의 trigger/action/verifier/memory/stop condition을 실제 서비스 접근 권한까지 확장한 것이다.

## 왜 필요한가

에이전트가 웹·계정·API에 닿는 순간, 모델 오류뿐 아니라 인증 실패, 서비스 정책 변경, 오작동, 의도하지 않은 외부 실행이 운영 위험이 된다. 따라서 [[AI 에이전트 자율성 vs 접근 통제]]에서 자율성은 권한을 넓히는 말이 아니라 검증 가능한 범위 안에서만 부여되는 속성이다.

## Related

- [[AI 평가와 인간 검증]]
- [[AI 도입의 업무 재설계]]
- [[Anthropic]]
- [[OpenAI]]
