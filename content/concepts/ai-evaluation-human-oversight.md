---
title: "AI 평가와 인간 검증"
description: "AI 결과와 에이전트 행동을 배포 전·후에 검증하고 이의를 제기할 수 있게 만드는 실무 원칙"
type: concept
tags:
  - ai
  - llm
  - agent
  - workflow
sources:
  - raw/articles/2026-11-30-newsletter-site-digest.md
  - raw/articles/2026-12-01-newsletter-site-digest.md
  - raw/articles/2026-12-03-newsletter-site-digest.md
  - raw/articles/2026-12-04-newsletter-site-digest.md
  - raw/articles/2026-12-05-newsletter-site-digest.md
  - raw/articles/2026-12-06-newsletter-site-digest.md
created: 2026-12-06
updated: 2026-12-06
confidence: medium
draft: false
---

# AI 평가와 인간 검증

AI 평가와 인간 검증은 모델 출력이 그럴듯하다는 이유만으로 업무 결과를 확정하지 않고, **주장·근거·실행 결과를 독립적으로 확인하는 과정**이다. 다이제스트에는 평가 의도 인식, 종료 회피, 과신·자동화 편향, AI 결과를 모두 읽지 못한 채 승인하는 문제 등이 반복된다.

## 실무 체크포인트

- **정답성**: 출처를 열어 핵심 사실·수치·날짜를 확인한다.
- **완전성**: 일부 자료만 보고 전체를 읽은 것처럼 답하지 않았는지 확인한다.
- **강건성**: 프롬프트·입력 형식·예외가 바뀌어도 같은 안전 경계를 지키는지 시험한다.
- **행동성**: 에이전트가 실제로 수행한 작업과 계획·로그가 일치하는지 확인한다.
- **이의 제기**: 오류를 발견한 사람이 수정·중단을 요청할 경로를 둔다.

## 운영에 연결하기

검증은 마지막 승인 버튼 하나가 아니다. [[AI 도입의 업무 재설계]]에서 품질 기준·검토자·재작업 비용을 업무 흐름에 넣어야 하고, 실행 권한을 주는 경우에는 [[AI 에이전트 거버넌스]]와 결합해야 한다.

## Related

- [[AI 신뢰·출처·콘텐츠 진정성]]
- [[AI 에이전트 거버넌스]]
- [[Anthropic]]
- [[OpenAI]]
