# Claude 활용 가이드 정리

> 정리일: 2026-12-09

## 참고 사이트

1. [claude-code-tips (GitHub)](https://github.com/ykdojo/claude-code-tips#tip-0-customize-your-status-line)
2. [claude-code-tips 한국어 정리](https://discuss.pytorch.kr/t/30-claude-code-feat-ykdojo-claude-code-tips/8368)
3. [claude fable 가이드 (Anthropic 공식)](https://claude.com/ko/resources/articles/a-field-guide-to-claude-fable-finding-your-unknowns)
4. [claude academy 활용 사례](https://academy.claude.com/use-cases)
5. [기초 팁 모음](https://news.hada.io/topic?id=26330)

## AI 활용 4가지 Best Practice

1. **Blindspot Pass** — 모르는 걸 먼저 물어보며 대화 속에서 배우기
2. **Brainstorms and Prototypes** — 목표/목적을 구체적으로 설정하기 (가장 중요, 구체적일수록 정확)
3. **Interviews** — AI에게 역으로 질문(인터뷰)을 요청하기
4. **Quizzes** — 이해도 점검을 위해 퀴즈를 요청하기

## AI 사용 가이드 4가지 원칙

1. 교차검증
2. 프롬프트 엔지니어링 기법
3. AI 시대의 리서치(자료조사) 방법
4. Human-in-the-loop (계획 문서를 사람이 검토하며 진행)

## 실전 팁

- **검색 트리거 단어**: "~에 대해 알려줘"는 검색을 작동시키지 않을 수 있음. "리서치해줘", "찾아봐줘", "최근 사례를 찾아줘", "최신"처럼 명시적인 단어를 써야 웹 검색이 확실히 작동함
- **컨텍스트 엔지니어링**: 프롬프트를 정교하게 쓰는 것보다, 시스템 프롬프트·파일·메모리·예시·역할 설정 등 "맥락 전체"를 구조화하는 것이 결과물 품질을 더 좌우함 (2026년 업계 트렌드)
- **애매하거나 큰 작업**: 바로 결과물을 요청하기보다, AI에게 먼저 질문(인터뷰)하게 시키는 방식이 더 나은 결과를 만듦
- **출력 형식 명시**: 형식을 지정하지 않으면 AI가 JSON, HTML, 불릿 리스트 등 제멋대로 고를 수 있으므로 원하는 형식을 명확히 지시

## Skill(스킬) 설명과 예시

**스킬이란?** 특정 작업을 한 번 잘 수행하도록 다듬은 뒤, 그 과정(방법·형식·체크리스트 등)을 저장해두면 AI가 비슷한 상황에서 자동으로 그 절차를 적용하는 기능. "매번 처음부터 설명하지 않아도 되는 저장된 작업 매뉴얼"이라고 생각하면 됨.

**예시 (일반)**

- 이력서 피드백을 특정 기준(가독성, 임팩트 있는 문장, 수치화)으로 보는 방식을 한 번 정립 → "이력서 리뷰" 스킬로 저장 → 다음부터 이력서를 올리면 자동으로 같은 기준으로 리뷰

**예시 (업무 맞춤)**

- "program 버그 기록" 스킬: 버그 발생 시 [카테고리 / 증상 / 원인 / 해결방법 / 재발방지] 형식으로 정리하는 방식을 한 번 정해두면, 이후 "오늘 발생한 버그 정리해줘"라고만 해도 같은 포맷으로 자동 정리됨
