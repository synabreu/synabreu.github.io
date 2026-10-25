---
title: "[도서] Claude Architect 자격증 준비"
date: 2026-10-15
tags: [anthropic, claudecode, claude, claudearchitect]
typora-root-url: ../
toc: true
categories: [anthropic]
---
# Claude Architect 자격증 준비, 실습 코드로 설계 원리 이해하기

Claude Architect 자격증을 준비한다면 API 사용법과 함께 에이전트의 실행 흐름, 도구 설계, 업무 규칙 적용 방식을 살펴볼 필요가 있다. 기술적으로는 Claude API, Agent Architecture, MCP, Claude Code, 출력 검증과 운영 신뢰성을 함께 공부해야 한다. 

[Claude Certified Architect — Foundations 시험을](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) 기준으로 설명하면, Claude로 실제 운영용 애플리케이션을 설계하는 역량이 중심이 된다. Anthropic도 이 자격증을 해당 업무를 수행하는 솔루션 아키텍트를 위한 기술 시험으로 소개한다. [anthropic.com](https://www.anthropic.com/news/claude-partner-network)

# 1. 학습을 위한 권장 구성

| 공부할 영역 | 핵심 학습 내용 | 직접 해볼 실습 |
|---|---|---|
| **1. Claude API 기본** | 메시지 구조, 시스템 지시, 토큰, 응답 블록, `stop_reason` | Python으로 질문을 보내고 응답과 종료 사유 확인 |
| **2. 에이전트 설계와 오케스트레이션** | 도구 호출 루프, 순차 처리와 병렬 처리, 코디네이터와 서브에이전트, 컨텍스트 전달 | 고객 문의를 조회하고 처리하는 에이전트 구현 |
| **3. 도구 설계와 MCP** | 도구 설명, 입력 스키마, 도구별 역할 구분, 오류 응답, 외부 시스템 연결 | 조회 도구와 변경 도구를 분리하고 MCP로 연결 |
| **4. Claude Code 설정과 개발 흐름** | `CLAUDE.md`, Rules, Skills, Hooks, 권한, Plan Mode, 세션 관리, CI/CD | 저장소에 개발 규칙을 설정하고 수정·테스트·리뷰 수행 |
| **5. 프롬프트와 구조화된 출력** | 명확한 판단 기준, Few-shot 예제, JSON Schema, 누락값 처리, 검증과 재시도 | 문서에서 데이터를 추출하고 잘못된 값을 검출 |
| **6. 컨텍스트 관리와 신뢰성** | 필요한 정보 선택, 요약과 출처 보존, 실패 복구, 사람에게 이관, 비용·지연 관리 | 긴 작업 중 정보를 유지하고 실패 상황에서 복구 |

특히 **“어떤 상황에서 어떤 구조를 선택하는가”를 설명하는 연습**이 필요하다. Anthropic은 정해진 절차를 따르는 워크플로우와 모델이 다음 행동을 결정하는 에이전트를 구분하고, 요구사항을 만족하는 가장 단순한 구조부터 시작하도록 권장한다. 

- 처리 순서가 정해져 있다면 에이전트의 자율 판단이 필요한가?
- 여러 에이전트로 나눌 때 각자에게 어떤 정보와 도구를 전달할 것인가?
- 환불 한도 같은 업무 규칙은 어느 코드에서 강제할 것인가?
- 도구 호출이 실패했을 때 재시도할 것인가, 입력을 고칠 것인가, 사람에게 넘길 것인가?
- JSON 형식은 맞지만 금액이나 날짜가 틀리면 어떻게 검출할 것인가?

# 2. Claude Code는 별도로 충분히 실습하는 것이 좋다.

프로젝트 지침 작성, MCP 연결, Hooks와 Skills 설정, 조사 후 계획 수립, 테스트를 통한 확인까지 한 흐름으로 익히세요. 공식 문서도 구체적인 검증 수단과 컨텍스트 관리를 주요 실무 원칙으로 다룹니다. 

진호 님처럼 MCP와 인프라 경험이 있다면, **API로 도구 호출 루프 구현 → Claude Code 설정과 Hooks → 구조화된 출력 검증 → 실패 복구와 사람에게 이관** 순서로 부족한 부분을 확인하는 것을 권합니다. 하나의 고객 지원 예제에 이 기능들을 차례로 추가하면 각 영역을 연결해서 공부할 수 있습니다.

참고할 자료는 [Anthropic의 에이전트 설계 원칙](https://www.anthropic.com/research/building-effective-agents), [Claude Code 공식 실무 가이드](https://code.claude.com/docs/en/best-practices), 그리고 앞서 공유하신 [위키독스 실습 코드 모음](https://wikidocs.net/339160)입니다.

학습할 때는 다음 예제가 어떤 설계 문제를 다루는지 짚어보면 좋다.

- **에이전틱 루프:** 도구 호출 결과를 모델에 전달하고 작업을 이어가는 흐름
- **업무 규칙 적용:** 고객 확인과 환불 한도를 코드로 통제하는 방식
- **구조화된 데이터 추출:** 스키마에 따라 필요한 정보를 받는 방법
- **병렬 실행과 MCP:** 작업을 나누고 외부 도구를 연결하는 구조
- **CI/CD 연계:** 개발 과정에 Claude를 활용하는 예시

각 코드를 읽으며 “왜 이 단계에서 검증하는가?”, “도구 실행이 실패하면 어떻게 처리할 것인가?”를 스스로 설명해 보는 것을 권한다. 조건을 바꾸거나 실패 상황을 추가해 보면 설계 선택의 이유를 더 구체적으로 이해할 수 있다.

일부 함수는 직접 구현해야 하므로 완성된 애플리케이션보다는 학습용 뼈대로 활용하는 편이 적절하다. 실제 출제 범위는 공식 시험 안내와 별도로 대조하면서, 이 자료를 코드 실습과 개념 복습에 활용하면 좋겠다.

# 3. 참고 자료

* [Claude Architect 자격증 준비 가이드 — 실습 코드 모음](https://wikidocs.net/339160)
* [Claude Code Docs](https://www.anthropic.com/engineering/claude-code-best-practices?utm_source=chatgpt.com)












오늘 새벽에 드디어 메타 슈퍼인텔리전스 랩이 최첨단 AI 모델 두 종인 [뮤즈 원더(Muse Wonder)와 뮤즈 원더 풀(Muse Wonder Full)을](https://research.meta.ai/blog/muse-wonder) 공개했다. 메타가 업계 최고 수준의 성능을 겨냥한 프런티어 모델에 처음 도전하게 되었는 데 이에 정리해 보았다.

뮤즈 원더와 뮤즈 원더 풀은 사용자의 상황을 기억하면서 복잡한 실생활·업무 작업을 끝까지 수행하는 AI 에이전트형 모델이다. 보험금 청구 절차, 임대차 계약 이해, 재무 정보 분석 등 법률·금융·건강 분야의 작업과 게임·앱 개발 등 실제 문제 해결에 초점에 맞추었다.

뮤즈 스파크가 응답 지연이 짧은 경량 모델을 지향했다면, 원더 모델들은 규모가 더 크고 성능도 더 뛰어나다는 설명이다. 벤치마크 점수가 더 높고 코딩처럼 복잡한 작업에서도 더 좋은 결과를 낸다고 한다. 메타가 [모델 카드](https://research.meta.ai/static/muse-wonder-model-card)에 공개한 자체 테스트에 따르면, 원더와 원더 풀 모델은 Fable 5.1 및 GPT-6 Astra에 견줄 만한 벤치마크 점수를 기록했다.

![그림 1. Intelligence Index]({{ '/images/2026-10/muse-wonder-01.png' | relative_url }}){: style="width: 70%; height: auto;"}

Artificial Analysis의 ‘지능 지수(Intelligence Index)’인 그래프에서 뮤즈 원더 풀은 56점으로, 표시된 모델 가운데 클로드 오퍼스 5.5의 58점에 이어 두 번째로 높은 점수를 기록했다. 뮤즈 원더는 52점으로 GPT-6.1 Sol과 같은 점수를 보였다. 또한 메타가 모델 카드에 공개한 자체 테스트에 따르면, 원더와 원더 풀은 페이블 5.1 및 GPT-6 아스트라에 견줄 만한 벤치마크 점수를 기록했다.

메타는 모델을 소개한 블로그 글에서 “두 모델은 모델 규모를 확장해 나가는 과정의 다음 단계이자 개인용 초지능을 향한 큰 도약”이라고 밝혔다. 커진 규모는 가격에도 반영되었다. 메타 모델 API를 통해 원더를 이용할 경우, 입력 토큰 100만 개당 4달러, 출력 토큰 100만 개당 20달러가 부과된다. GPT-6 Sol이나 Opus 5.5와 대체로 비슷한 비용이다. 또한, 원더 풀은 뮤즈 코드(Muse Code) 구독자에게만 제공되며, API로는 제공되지 않는다. 두 모델 모두 뮤즈 에이전트에도 사용될 예정이다.

![그림 2. Automation Index]({{ '/images/2026-10/muse-wonder-02.png' | relative_url }}){: style="width: 70%; height: auto;"}

메타는 오랜 시간에 걸쳐 작업을 수행하는 개인 비서 개발에 관심을 기울여 왔다. 이번에도 사용자가 제공한 정보를 기억하고 종합하는 능력을 특히 강조했다. 메타는 이 기능을 ‘능동적 기억(active memory)’이라고 부른다.

메타는 기억 능력의 개선을 보여주기 위해 [메모리벤치(MemoryBench)를](https://arxiv.org/abs/2510.17281) 제시했다. 메모리벤치는 지속 학습과 기억 구축 체계를 평가하는 벤치마크다. 메타의 자체 테스트에 따르면, 뮤즈 원더는 이 평가에서 Fable, Opus, Astra 보다 보다 높은 점수를 기록했다.

![그림 3. Memory Bench]({{ '/images/2026-10/muse-wonder-03.png' | relative_url }}){: style="width: 70%; height: auto;"}

연구원 카비아 코파라푸는 출시와 함께 공개된 영상에서 “모델이 사용자에게 중요한 것을 며칠, 몇 주, 몇 달, 그리고 그보다 더 오랫동안 기억할 수 있도록 만드는 데 엄청난 노력을 들였다”고 말했다. 아직 이 능동적 기억 논문을 읽어 보지 안했지만 요즘 Astra 도 그렇고 장기 기간 메모리 개선이 확실히 눈에 띈다.

여러 대화에 걸쳐 사용자에게 중요한 정보를 유지하고, 현재 작업에 필요한 내용을 다시 찾아 활용하는 능동적 메모리와 어려운 작업에서도 다른 접근법을 시도하고 오류를 복구하며 목표를 향해 작업을 이어간다. 필요하면 질문하고, 중요한 행동에 앞서 사용자에게 확인하는 능동적 집중이 핵심이다.

이번 모델들은 스케일 AI 창업자 알렉산더 왕이 [지난해 8월 메타의 AI 조직을 재편한](https://www.nytimes.com/2025/08/19/technology/mark-zuckerberg-meta-ai.html) 이후 처음으로 출시한 프런티어 모델이다. 메타는 그동안 경량 모델인 뮤즈 스파크와 [뮤즈 에이전트를](https://techcrunch.com/2026/09/23/everything-new-coming-to-metas-ai-agent-muse/) 공개했지만, 오픈AI와 앤트로픽이 주로 선보여 온 최고 성능급 모델 출시는 하지 않았다.

메타의 발표에 따르면, 두 모델은 올해 초 가동을 시작한 [오하이오주 중부의 프로메테우스 데이터센터에서](https://www.nbc4i.com/news/local-news/new-albany/meet-prometheus-worlds-highest-capacity-data-center-slated-to-open-in-ohio-in-2026/) 학습됐다.

# 참고자료

- [MemoryBench: A Benchmark for Memory and Continual Learning in LLM Systems](https://arxiv.org/abs/2510.17281)
- [Introducing Muse Wonder and Muse Wonder Full: Frontier Models for Agents](https://about.fb.com/news/2026/10/introducing-muse-wonder-models/)
- [Muse Wonder: A Frontier Model For Personal &amp; Professional AI Agents](https://research.meta.ai/blog/muse-wonder)
- [Muse Code](https://developer.meta.com/ai/lp/muse-code/)
